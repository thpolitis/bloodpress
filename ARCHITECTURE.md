# Architecture

bloodpress is a WordPress-compatible CMS written in [Blood](https://blood-lang.org). It keeps WordPress's data model and URL semantics so a WordPress site can be imported and served at the same URLs, and replaces PHP plugins and themes with Blood packages composed at compile time.

## Packages

Every directory below is a member of one Blood workspace (`workspace.blood`).

| Dir | Package | Owns |
|---|---|---|
| `core/` | `bloodpress.core` | SQLite schema and migrations, row types, the typed store (`needs { sql.Db }`), WordPress permalinks, HTML escaping, the `Theme` service and `View` contract, and plugin hook services |
| `importer/` | `bloodpress.importer` | WordPress MySQL/MariaDB dump (`.sql` / `.sql.gz`) to a bloodpress database. Entry `bloodpress.importer.main` |
| `web/` | `bloodpress.web` | Public routing driven by `permalink_structure`, request to `View` resolution, feeds, redirects, robots.txt, static theme assets and uploads |
| `admin/` | `bloodpress.admin` | Authentication (argon2id; verifies imported phpass and bcrypt WordPress hashes), sessions, CSRF, throttling, roles, and the admin screens under `/bp-admin` |
| `server/` | `bloodpress.server` | Command line (`serve`, `user-add`, `user-password`), HTTP listener, dispatch between the public site and the admin, the page cache rules and the response filter |
| `theme-default/` | `bloodpress.theme.default` | The default theme |
| `app/` | `bloodpress` | The `bloodpress` binary: the composition root |

`sites/` is reserved for private site packages (a site's theme port, its own composition root, data). It is git-ignored and matched by the workspace glob `sites/**`, so local sites build alongside the engine without ever being committed.

## Request flow

1. `bloodpress.server` accepts the connection. Paths under `/bp-admin` go to the admin, which announces every stored change to `ContentEvents`. Static files (theme assets, uploads, generated media) go straight to `bloodpress.web.handle`. Every other request is looked up in the `PageCache` when the cache rules allow it; a hit is answered from there and skips steps 2 and 3.
2. The router serves static mounts, then offers the request (any method) to the `Routes` hook; if no plugin answers, only GET and HEAD continue. It asks the `Redirects` hook, then resolves the path against the site's permalink settings into a `bloodpress.core.View` (front page, single, page, category, tag, author, search, not found; `Plugin` is reserved for themed plugin answers), issuing 301s to canonical URLs where WordPress would. Searches ask the `SearchEngine` hook for the post IDs of the page.
3. The provided `Theme` layer renders the view, reading anything else it needs (menus, related posts) through `bloodpress.core` store functions, calling `HeadTags.head` inside `<head>` and `ContentFilter.content` on post bodies.
4. The server stores a cacheable answer in the `PageCache`, then passes the response, from the cache or freshly rendered, through `ResponseFilter` and sends it.

## Themes and plugins

A theme is a layer over `bloodpress.core.Theme`. A plugin is a set of forwarding layers over the hook services in `core/hooks.blood` and `core/plugin.blood`. Each layer handles what it owns and forwards everything else to the outer service:

| Service | Called | A plugin layer |
|---|---|---|
| `HeadTags.head(ctx)` | by the theme inside `<head>` | appends meta tags, canonical links, structured data |
| `ContentFilter.content(post, html)` | by the theme on every post body | rewrites the rendered body |
| `Redirects.lookup(path)` | by the router before resolving a path | returns a 301/302/303/307/308 |
| `Routes.answer(req)` | by the router after static mounts, for every method | answers its own URLs (sitemaps, form endpoints, feeds) with a `PluginResponse`, raw or themed |
| `AdminPages.menu()` / `page(req)` | by the admin for its navigation and `/bp-admin/plugins/<slug>[/<subpath>]` | adds menu entries and renders its screens |
| `AdminPages.editor_fields(post, submitted)` / `check_editor_fields(post, fields)` / `save_editor_fields(id, fields)` | by the post and page editor | prints extra inputs inside the form, validates them before the save and stores them after it |
| `ContentEvents.changed(change)` | by the admin after every stored change | purges caches, refreshes search indexes, processes uploads |
| `PageCache.enabled()` / `get(key)` / `put(key, page)` | by the server around public requests | stores whole pages (replaces `PageCache.Off` rather than forwarding) |
| `SearchEngine.search(req)` | by the router for `?s=` and `/search/<query>/` | returns the post IDs of one results page, reranked or filtered |
| `ResponseFilter.filter(info, body)` | by the server on every public response | rewrites the body and adds headers (toolbars, timing) |

`migrate_plugin(name, migrations)` versions a plugin's own tables apart from the core schema.

```blood
pub layer Seo.Head: bloodpress.core.HeadTags needs { bloodpress.core.HeadTags, sql.Db } {
    fn head(ctx: bloodpress.core.PageContext) -> str fails { sql.Error } {
        let base = bloodpress.core.HeadTags.head(ctx)?
        "$base<link rel=\"canonical\" href=\"${ctx.base_url}${ctx.path}\">"
    }
}

pub layer Seo.Routes: bloodpress.core.Routes needs { bloodpress.core.Routes, sql.Db } {
    fn answer(req: bloodpress.core.PluginRequest) -> Option<bloodpress.core.PluginResponse> fails { sql.Error } {
        if req.path == "/sitemap.xml" && req.method == "GET" {
            return .Some(bloodpress.core.PluginResponse { content_type: "application/xml", body: "..." })
        }
        bloodpress.core.Routes.answer(req)?
    }
}
```

A `PluginResponse` is sent raw by default: `body` with its `content_type`. With `themed: true` the router renders it inside the site theme instead: it builds a `PageContext { kind: .Plugin, path, title, base_url }`, calls `Theme.render(.Plugin { title, body_html: body }, ctx)` and sends the page as `text/html; charset=utf-8` with the plugin's `status` and allowed headers, ignoring `content_type`. The theme escapes `title` and prints `body_html` as trusted markup, so a form plugin's "sent" or error page gets the site's header, menus, footer and `HeadTags`. A theme failure answers `500`.

```blood
return .Some(bloodpress.core.PluginResponse { status: 422, themed: true, title: "Check the form", body: "<p>Please fill in your name.</p>" })
```

Themes that match `View` or `PageKind` exhaustively must handle `Plugin` (added in 0.3.0); the default theme renders it like a page, with the body class `view-plugin`.

The core enforces the boundaries around plugin output:

- **Routes**: the request body is capped at 1 MiB (`413` above it) and passed as UTF-8 text. Response headers whose name is not a token or whose value holds CR, LF or another control byte are dropped, as are hop-by-hop and framing headers, `Content-Type` (use the field), cookies named `bp_*` and cookies scoped to a path under the admin prefix. A status outside `200..=599` answers `500`, themed or not. Admin paths never reach `Routes`.
- **Editor fields** (0.5.0; breaking: `editor_fields` gained `submitted` and `check_editor_fields` is new): the editor calls `check_editor_fields(post, fields)` before anything is stored, with the post as it would be saved (`id` 0 for a new one) and every submitted field. Its messages join the core's own validation errors; any error re-shows the editor with `422` and stores nothing (no post, terms, meta, `save_editor_fields` or `ContentEvents`). Messages are plain text: the admin escapes them, cuts them to 500 bytes and shows a generic message for a blank one. On that re-show `editor_fields(post, submitted)` gets every submitted field so a plugin can keep what was typed; when the editor is opened, `submitted` is `[]`. Each op forwards to the outer `AdminPages` and adds its own part, so stacked plugins all check and all print.
- **AdminPages**: menu entries need a `[a-z0-9-]+` slug (64 bytes at most) and the first entry wins a duplicate slug. Each entry is shown to the roles its `AdminCapability` allows (`ManageOptions`: administrators; `EditOthersPosts`: editors and up; `EditPosts`: authors and up). Screens are only called for a signed-in user with that capability, and a `POST` only with a valid CSRF token; print `req.csrf_input` inside every form. The title is escaped; `body_html` is trusted markup. A `redirect` must be an admin path (it answers `303`); anything else is refused with `500`. A page with a `content_type` is sent raw (`body_raw`, e.g. a CSV export) with the admin's no-store, nosniff and CSP headers; of its `headers` only `Content-Disposition` is kept.

## Content events, page cache, search engine and response filter

These four hooks (0.4) let plugins react to changes and take over caching, search and the last step of every response.

### `ContentEvents`

```blood
pub enum ContentChange {
    PostSaved { id: i64, post_type: str }
    PostDeleted { id: i64, post_type: str, files: Vec<str> = [] }
    TermsChanged
    MediaUploaded { attachment_id: i64, path: str, url: str, mime: str }
    OptionsChanged
    UsersChanged
    PluginChanged { slug: str }
}
pub service ContentEvents default ContentEvents.Base { fn changed(change: ContentChange) fails { sql.Error }; }
```

The admin calls `changed` once a change is stored, never for a refused, invalid or failed request (`403`, `404`, `409`, `422`, a CSRF failure, a database error):

| Admin action | Change |
|---|---|
| Create or edit a post or page (fields, status, terms, meta, plugin editor fields) | `PostSaved`, preceded by `TermsChanged` when the save created tags |
| Restore from the trash | `PostSaved` |
| Move to the trash, delete permanently | `PostDeleted` (`files` empty) |
| Delete an attachment from the media library (0.5.0; attachments have no trash) | `PostDeleted { post_type: "attachment", files }` |
| Create, edit or delete a category or tag | `TermsChanged` |
| Upload a file | `MediaUploaded` with the attachment ID, the absolute file path (the server resolves `--uploads` against the working directory), the public URL (absolute when the `siteurl` or `home` option is set) and the media type |
| Save settings | `OptionsChanged` |
| Create a user, edit a profile or role, set a password | `UsersChanged` |
| A plugin screen answers a `POST` with a status below `400` (redirects included) | `PluginChanged { slug }` |

`files` (0.5.0) lists the absolute paths of a deleted attachment's original and of every size its `_wp_attachment_metadata` names in `sizes` and `bp_sizes` (see [Media](#media)), read before the rows are deleted. Only paths of plain segments inside the admin's writable uploads directory or the generated-media directory are listed, so metadata pointing elsewhere (`../`, absolute paths, encoded dot segments) never reaches a plugin; with `--uploads-read-only` nothing under the uploads directory is listed. The files stay on disk for a plugin to remove.

Each write commits before the event fires, so a handler reads the new state. A failing handler cannot undo the change or turn it into an error page: the admin logs the failure through `std.Log` and answers as if it had succeeded. Changes made outside the admin (the importer, `user-add`, plugin code writing the store directly) raise no event. A layer forwards every change, then handles the ones it cares about:

```blood
pub layer Purge.Events: bloodpress.core.ContentEvents needs { bloodpress.core.ContentEvents, sql.Db } {
    fn changed(change: bloodpress.core.ContentChange) fails { sql.Error } {
        bloodpress.core.ContentEvents.changed(change)?
        match change {
            .PostSaved { id, .. } => purge_entry(id)?,
            .PostDeleted { id, .. } => purge_entry(id)?,
            .MediaUploaded { .. } => {},
            _ => purge_everything()?,
        }
    }
}
```

### `PageCache`

```blood
pub struct CachedPage { status: u16, content_type: str, headers: Vec<(str, str)> = [], body: str = "" }
pub service PageCache default PageCache.Off {
    fn enabled() -> bool;
    fn get(key: str) -> Option<CachedPage>;
    fn put(key: str, page: CachedPage);
}
```

The server owns the rules; a cache layer only stores what it is given. While `enabled()` is false (`PageCache.Off`) the server never builds a key or calls `get` or `put`, so the site answers exactly as without a cache. When it is true:

- **Requests.** Only `GET` and `HEAD` outside the admin, without the `bp_session` cookie (so never for a signed-in user, whatever the session's state), whose path and query are UTF-8 within the router's limits and whose `Host` is a plain host name (letters, digits, `.-_:[]`, 255 bytes at most). Static files never reach the cache. Everything else bypasses it.
- **Keys.** `page_cache_key(host, path, raw_query)`: the host lowercased, the raw path, then `?` and the raw query when there is one (`example.com/news/?page=2`). Paths and queries keep their case and escapes.
- **Hits.** A hit is sent as stored (status, `Content-Type`, headers, body) without routing, the theme or plugins. `HEAD` is answered from the `GET` entry; as for every `HEAD`, the server sends the headers and `Content-Length` only.
- **Stores.** Only answers to `GET` are stored, and only with status `200`, `301`, `404` or `410`, no `Set-Cookie` and no `Cache-Control` naming `no-store`, `private` or `no-cache` (`forbids_storing`). Plugin `Routes` answers follow the same rules, so a plugin keeps a response out of the cache with `Cache-Control: no-store`.
- **Marking.** Responses carry `X-BP-Cache: hit`, `miss` (looked up, not found) or `bypass` (kept away by the rules). The header is the server's: a filter cannot set it.

The cache decides how long entries live; purging on `ContentEvents` keeps pages fresh. A cache layer replaces `PageCache.Off` in the composition root (one provider per service), so it does not forward:

```blood
pub layer MemCache.Store: bloodpress.core.PageCache {
    let pages: std.sync.Shared<std.sync.Mutex<Map<str, bloodpress.core.CachedPage>>> = std.sync.Shared.new_mutex<Map<str, bloodpress.core.CachedPage>>(Map.new())

    fn enabled() -> bool { true }

    fn get(key: str) -> Option<bloodpress.core.CachedPage> {
        std.sync.Shared.with_mutex(pages, { mut m => m.lookup(key) })
    }

    fn put(key: str, page: bloodpress.core.CachedPage) {
        std.sync.Shared.with_mutex(pages, { mut m => m.insert(key.clone(), page.clone()) })
    }
}
```

A layer's `let` state is its own, so a cache that its `ContentEvents` layer must purge keeps its entries where both layers reach them (a table through `sql.Db`, files).

### `SearchEngine`

```blood
pub struct SearchRequest { query: str, page: i64 = 1, per_page: i64 = 10, params: Vec<(str, str)> = [] }
pub struct SearchHits { total: i64 = 0, post_ids: Vec<i64> = [] }
pub service SearchEngine default SearchEngine.Fts { fn search(req: SearchRequest) -> SearchHits fails { sql.Error }; }
pub fn fts_search(req: SearchRequest) -> SearchHits needs { sql.Db } fails { sql.Error }
```

The router calls `search` for `?s=` and `/search/<query>/` after its own checks (query length `400`, page `0` and the canonical redirect of the pretty URL). `query` is the trimmed text, `page` the requested page, `per_page` the `posts_per_page` option (`1..=100`), and `params` the other decoded query-string fields in order, without `s` and `paged` (32 at most). The router paginates by `total` (`404` past the last page), loads `post_ids` in the order given and shows only published posts and pages among them, so an engine cannot leak drafts. `SearchEngine.Fts` calls `fts_search`, which is the search of 0.3: same matches, same ranking, same totals. An engine failure answers `500`. A layer handles the searches it owns and forwards the rest, or calls `fts_search` to start from the core results:

```blood
pub layer Lang.Search: bloodpress.core.SearchEngine needs { bloodpress.core.SearchEngine, sql.Db } {
    fn search(req: bloodpress.core.SearchRequest) -> bloodpress.core.SearchHits fails { sql.Error } {
        for param in req.params {
            if param.0 == "lang" && param.1 == "el" {
                let hits = bloodpress.core.fts_search(req)?
                return bloodpress.core.SearchHits { total: hits.total, post_ids: hits.post_ids.clone() }
            }
        }
        bloodpress.core.SearchEngine.search(req)?
    }
}
```

### `ResponseFilter`

```blood
pub struct ResponseInfo { method: str, path: str, raw_query: str = "", status: u16, content_type: str = "", elapsed_ns: u64 = 0, cache_hit: bool = false, viewer_id: i64 = 0, viewer_is_admin: bool = false }
pub struct FilteredBody { headers: Vec<(str, str)> = [], body: str = "" }
pub service ResponseFilter default ResponseFilter.Base { fn filter(info: ResponseInfo, body: str) -> FilteredBody fails { sql.Error }; }
```

The server calls `filter` for every public response with a text body, cache hit or miss, after the page was stored, so nothing a filter adds is ever cached. Static files and admin pages are not filtered. `elapsed_ns` is measured on the monotonic clock from the moment the server took the request. `viewer_id` comes from the admin's own session check (a live `bp_session` of a user with admin access; the cookie is site-wide, `Path=/`, like WordPress's logged-in cookie, so browsers send it to public pages; `0` otherwise, including subscribers and expired sessions) and `viewer_is_admin` says whether that user is an administrator. The server sends the filter's `body` and adds its `headers` under the rules for plugin route headers (`X-BP-Cache` is dropped too). A failing filter is logged and the unfiltered response is sent. A layer calls the outer filter first and changes its result:

```blood
pub layer Timing.Filter: bloodpress.core.ResponseFilter needs { bloodpress.core.ResponseFilter } {
    fn filter(info: bloodpress.core.ResponseInfo, body: str) -> bloodpress.core.FilteredBody fails { sql.Error } {
        let out = bloodpress.core.ResponseFilter.filter(info, body)?
        let headers = out.headers.clone()
        headers.push(("Server-Timing", "app;dur=${info.elapsed_ns / 1000000}"))
        if !info.viewer_is_admin || !info.content_type.starts_with("text/html") { return bloodpress.core.FilteredBody { headers, body: out.body.clone() } }
        bloodpress.core.FilteredBody { headers, body: out.body.replace("</body>", "<div id=\"devbar\">${info.elapsed_ns / 1000} µs</div></body>") }
    }
}
```

## Media

Uploads land in the `--uploads` directory as `YYYY/MM/<name>` attachments with WordPress's meta. A media plugin generates other sizes (or formats) and records them in the attachment's `_wp_attachment_metadata`:

- **`sizes`** is WordPress's map: each entry's `file` is a bare name next to the original under the uploads URL.
- **`bp_sizes`** (0.5.0) has the same shape plus an optional `url`. Plugins write it, for instance when the uploads directory is read-only and generated files go elsewhere. The default theme reads both maps; a `bp_sizes` entry replaces the `sizes` entry of the same name. A `url` that is a site path (`/…`, not `//…`) or an `http(s)://` URL without quotes, spaces, `<`, `>` or backslashes is printed as is; otherwise the entry's `file` next to the original is used. For `PostDeleted.files`, a `url` under the media or uploads URL prefix maps to that directory, anything else to `file` next to the original.
- **Generated media** (0.5.0) are served from `--media-dir DIR` (or `Defaults.media_dir`) at `/media-out/` (`Defaults.media_prefix`, `bloodpress.web.Config.media_prefix`), resolved to an absolute path at startup. The mount allows the upload file types, has the same traversal and symlink protections, sends the uploads cache lifetime, and is off while `media_dir` is empty. Like every static mount it bypasses the page cache and the response filter.

## Composition

Blood binds a layer's dependencies where the layer is provided, so the program's `main` is the composition root, the equivalent of `wp-config.php` plus the list of active plugins. It opens the database and provides the theme, the default layer of every hook service and each plugin's layers in one `provide`, then hands over to `bloodpress.server.serve` (see `app/main.blood`):

```blood
provide {
    bloodpress.core.HeadTags.Base,
    bloodpress.core.ContentFilter.Base,
    bloodpress.core.Redirects.Base,
    bloodpress.core.Routes.Base,
    bloodpress.core.AdminPages.Base,
    bloodpress.core.ContentEvents.Base,
    bloodpress.core.PageCache.Off,
    bloodpress.core.SearchEngine.Fts,
    bloodpress.core.ResponseFilter.Base,
    bloodpress.theme.default.DefaultTheme,
    Seo.Head,
    Seo.Routes,
} {
    bloodpress.server.serve(defaults, opts)
}
```

A plugin that works on the served files gets them from the same `ServeArgs`, resolved exactly as `serve` resolves them (the flag, else the `Defaults` value, made absolute): `opts.uploads_dir(defaults)` and `opts.media_dir(defaults)` return the directories (empty when not served) and `opts.uploads_read_only(defaults)` whether admin uploads are refused.

Layers of the same service stack in the order written, each wrapping the ones before it, so the last plugin listed is asked first. A page cache plugin's layer takes the place of `bloodpress.core.PageCache.Off` instead of stacking on it.

## Data

The schema mirrors WordPress where it matters: `posts` (posts, pages, attachments, keyed by their WordPress IDs), `post_meta`, `terms` (categories, tags, any taxonomy) with `term_meta` and `post_terms`, `users` with `user_meta`, `options`, `menu_items` and `menu_locations`, plus `sessions`. Meta and option values that were PHP-serialized in WordPress are stored as JSON. The importer copies every table it does not map into `legacy_<table>` (all TEXT) so plugin ports can read their old data.

## Search

`post_search` (schema migration 3) is a contentless FTS5 table keyed by post ID. It holds `search_text` of each post's title, excerpt and content: tags, HTML comments (Gutenberg block delimiters too), `<script>`/`<style>` bodies and shortcode tags are removed, and entities are decoded. Every status and kind is indexed; the listing filters decide what a reader sees, so the public site never finds drafts while the admin searches every status.

- **Maintenance.** `save_post` and `delete_post` update the index in the same transaction as the row. SQL triggers can't strip markup or fold Greek, so they could only index raw HTML. Writes that bypass these functions must call `reindex_search()`, which is idempotent. `migrate()` runs it when posts exist but the index is empty, which covers sites upgrading to migration 3. The importer writes through `save_post`, so imports are indexed as they go.
- **Accents.** The `unicode61 remove_diacritics 2` tokenizer folds case and Latin accents but not Greek tonos or dialytika (`καφες` doesn't match `καφές`). `search_text` folds the Greek ones in Blood, for indexed text and queries alike. Polytonic Greek (U+1F00 to U+1FFF) is not folded.
- **Queries.** `search_match` splits input into words with the same rules, quotes each one and joins them with `AND`. The last word becomes a prefix when it has at least two characters, and only the first 8 words and 256 bytes count. User syntax never reaches FTS5, so `"`, `*`, `-`, `OR`, `NEAR` and parentheses are plain text. Input with no words (`%`, `—`) falls back to the old `LIKE` over title and content.
- **Engine.** The public search pages ask the `SearchEngine` hook; its default, `SearchEngine.Fts`, runs `fts_search` over this index. The admin's post lists search the index directly.
- **Ranking.** The bsqlite engine has no `bm25()` or `rank`, so results are grouped instead: all words in the title first, then all words in the excerpt, then the rest. Within each group, newest comes first. `posts` and `count_posts` read from the index hits joined to `posts`, so a selective search costs time in proportion to its hits, not to the size of the site.
- **Cost.** Measured on 4,000 synthetic posts of about 120 words each (in-memory, release build, count plus first page). A word found in nearly every post takes 6.6 ms against 25.6 ms for `LIKE`. Two such words: 8.9 ms against 94 ms. 500 hits: 3.9 ms against 58 ms. One hit or none: 0.2 ms against 63 to 70 ms. Keeping the index costs about 0.15 ms per `save_post` (0.03 ms without it), and reindexing 3,000 posts takes about 0.33 s.

## Working on bloodpress

- Blood is pre-alpha; the workspace pins the toolchain it was built with. Read the Blood skill docs for the matching release (`skills/blood/SKILL.md` in the Blood repository at that tag).
- `blood test <dir>` is the inner loop; `blood check` and `blood lint` are the finish gate.
- Tests live beside the code in `*_tests.blood` and cover edge cases and hostile input, not just the happy path. Treat request and imported data as untrusted.
