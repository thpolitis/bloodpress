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
2. The router serves static mounts, asks the `Redirects` hook, then resolves the path against the site's permalink settings into a `bloodpress.core.View` (front page, single, page, category, tag, author, search, not found), issuing 301s to canonical URLs where WordPress would.
3. The provided `Theme` layer renders the view, reading anything else it needs (menus, related posts) through `bloodpress.core` store functions, calling `HeadTags.head` inside `<head>` and `ContentFilter.content` on post bodies.

## Themes and plugins

A theme is a layer over `bloodpress.core.Theme`. A plugin is a forwarding layer over a hook service that calls the outer service and adds to its result:

```blood
pub layer Seo.Head: bloodpress.core.HeadTags needs { bloodpress.core.HeadTags, sql.Db } {
    fn head(ctx: bloodpress.core.PageContext) -> str fails { sql.Error } {
        let base = bloodpress.core.HeadTags.head(ctx)?
        "$base<meta name=\"description\" content=\"...\">"
    }
}
```

Blood binds a layer's dependencies where the layer is provided, so the program's `main` is the composition root, the equivalent of `wp-config.php` plus the list of active plugins. It opens the database and provides the theme and plugin layers, then hands over to `bloodpress.server.serve` (see `app/main.blood`).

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
