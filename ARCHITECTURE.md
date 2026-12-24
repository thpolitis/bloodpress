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

## Working on bloodpress

- Blood is pre-alpha; the workspace pins the toolchain it was built with. Read the Blood skill docs for the matching release (`skills/blood/SKILL.md` in the Blood repository at that tag).
- `blood test <dir>` is the inner loop; `blood check` and `blood lint` are the finish gate.
- Tests live beside the code in `*_tests.blood` and cover edge cases and hostile input, not just the happy path. Treat request and imported data as untrusted.
