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
| `server/` | `bloodpress.server` | Command line (`serve`, `user-add`, `user-password`), HTTP listener, dispatch between the public site and the admin |
| `theme-default/` | `bloodpress.theme.default` | The default theme |
| `app/` | `bloodpress` | The `bloodpress` binary: the composition root |

`sites/` is reserved for private site packages (a site's theme port, its own composition root, data). It is git-ignored and matched by the workspace glob `sites/**`, so local sites build alongside the engine without ever being committed.

## Request flow

1. `bloodpress.server` accepts the connection. Paths under `/bp-admin` go to `bloodpress.admin.handle`, everything else to `bloodpress.web.handle`.
2. The router serves static mounts, then offers the request (any method) to the `Routes` hook; if no plugin answers, only GET and HEAD continue. It asks the `Redirects` hook, then resolves the path against the site's permalink settings into a `bloodpress.core.View` (front page, single, page, category, tag, author, search, not found; `Plugin` is reserved for themed plugin answers), issuing 301s to canonical URLs where WordPress would.
3. The provided `Theme` layer renders the view, reading anything else it needs (menus, related posts) through `bloodpress.core` store functions, calling `HeadTags.head` inside `<head>` and `ContentFilter.content` on post bodies.

## Themes and plugins

A theme is a layer over `bloodpress.core.Theme`. A plugin is a set of forwarding layers over the hook services in `core/hooks.blood` and `core/plugin.blood`. Each layer handles what it owns and forwards everything else to the outer service:

| Service | Called | A plugin layer |
|---|---|---|
| `HeadTags.head(ctx)` | by the theme inside `<head>` | appends meta tags, canonical links, structured data |
| `ContentFilter.content(post, html)` | by the theme on every post body | rewrites the rendered body |
| `Redirects.lookup(path)` | by the router before resolving a path | returns a 301/302/303/307/308 |
| `Routes.answer(req)` | by the router after static mounts, for every method | answers its own URLs (sitemaps, form endpoints, feeds) with a `PluginResponse`, raw or themed |
| `AdminPages.menu()` / `page(req)` | by the admin for its navigation and `/bp-admin/plugins/<slug>[/<subpath>]` | adds menu entries and renders its screens |
| `AdminPages.editor_fields(post)` / `save_editor_fields(id, fields)` | by the post and page editor | prints extra inputs inside the form and stores them after a save |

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
- **AdminPages**: menu entries need a `[a-z0-9-]+` slug (64 bytes at most) and the first entry wins a duplicate slug. Each entry is shown to the roles its `AdminCapability` allows (`ManageOptions`: administrators; `EditOthersPosts`: editors and up; `EditPosts`: authors and up). Screens are only called for a signed-in user with that capability, and a `POST` only with a valid CSRF token; print `req.csrf_input` inside every form. The title is escaped; `body_html` is trusted markup. A `redirect` must be an admin path (it answers `303`); anything else is refused with `500`. A page with a `content_type` is sent raw (`body_raw`, e.g. a CSV export) with the admin's no-store, nosniff and CSP headers; of its `headers` only `Content-Disposition` is kept.

Blood binds a layer's dependencies where the layer is provided, so the program's `main` is the composition root, the equivalent of `wp-config.php` plus the list of active plugins. It opens the database and provides the theme, the `.Base` layer of every hook service and each plugin's layers in one `provide`, then hands over to `bloodpress.server.serve` (see `app/main.blood`):

```blood
provide {
    bloodpress.core.HeadTags.Base,
    bloodpress.core.ContentFilter.Base,
    bloodpress.core.Redirects.Base,
    bloodpress.core.Routes.Base,
    bloodpress.core.AdminPages.Base,
    bloodpress.theme.default.DefaultTheme,
    Seo.Head,
    Seo.Routes,
} {
    bloodpress.server.serve(defaults, opts)
}
```

Layers of the same service stack in the order written, each wrapping the ones before it, so the last plugin listed is asked first.

## Data

The schema mirrors WordPress where it matters: `posts` (posts, pages, attachments, keyed by their WordPress IDs), `post_meta`, `terms` (categories, tags, any taxonomy) with `term_meta` and `post_terms`, `users` with `user_meta`, `options`, `menu_items` and `menu_locations`, plus `sessions`. Meta and option values that were PHP-serialized in WordPress are stored as JSON. The importer copies every table it does not map into `legacy_<table>` (all TEXT) so plugin ports can read their old data.

## Search

`post_search` (schema migration 3) is a contentless FTS5 table keyed by post ID. It holds `search_text` of each post's title, excerpt and content: tags, HTML comments (Gutenberg block delimiters too), `<script>`/`<style>` bodies and shortcode tags are removed, and entities are decoded. Every status and kind is indexed; the listing filters decide what a reader sees, so the public site never finds drafts while the admin searches every status.

- **Maintenance.** `save_post` and `delete_post` update the index in the same transaction as the row. SQL triggers can't strip markup or fold Greek, so they could only index raw HTML. Writes that bypass these functions must call `reindex_search()`, which is idempotent. `migrate()` runs it when posts exist but the index is empty, which covers sites upgrading to migration 3. The importer writes through `save_post`, so imports are indexed as they go.
- **Accents.** The `unicode61 remove_diacritics 2` tokenizer folds case and Latin accents but not Greek tonos or dialytika (`καφες` doesn't match `καφές`). `search_text` folds the Greek ones in Blood, for indexed text and queries alike. Polytonic Greek (U+1F00 to U+1FFF) is not folded.
- **Queries.** `search_match` splits input into words with the same rules, quotes each one and joins them with `AND`. The last word becomes a prefix when it has at least two characters, and only the first 8 words and 256 bytes count. User syntax never reaches FTS5, so `"`, `*`, `-`, `OR`, `NEAR` and parentheses are plain text. Input with no words (`%`, `—`) falls back to the old `LIKE` over title and content.
- **Ranking.** The bsqlite engine has no `bm25()` or `rank`, so results are grouped instead: all words in the title first, then all words in the excerpt, then the rest. Within each group, newest comes first. `posts` and `count_posts` read from the index hits joined to `posts`, so a selective search costs time in proportion to its hits, not to the size of the site.
- **Cost.** Measured on 4,000 synthetic posts of about 120 words each (in-memory, release build, count plus first page). A word found in nearly every post takes 6.6 ms against 25.6 ms for `LIKE`. Two such words: 8.9 ms against 94 ms. 500 hits: 3.9 ms against 58 ms. One hit or none: 0.2 ms against 63 to 70 ms. Keeping the index costs about 0.15 ms per `save_post` (0.03 ms without it), and reindexing 3,000 posts takes about 0.33 s.

## Working on bloodpress

- Blood is pre-alpha; the workspace pins the toolchain it was built with. Read the Blood skill docs for the matching release (`skills/blood/SKILL.md` in the Blood repository at that tag).
- `blood test <dir>` is the inner loop; `blood check` and `blood lint` are the finish gate.
- Tests live beside the code in `*_tests.blood` and cover edge cases and hostile input, not just the happy path. Treat request and imported data as untrusted.
