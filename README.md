# bloodpress

A WordPress-compatible CMS written in [Blood](https://blood-lang.org), a pre-alpha systems language with ownership, typed effects and no garbage collector.

bloodpress keeps WordPress's data model and URL semantics: import a WordPress database dump, and the site is served at the same URLs (permalink structures, category and tag bases, pagination, feeds, old-slug redirects) by a single native binary over a pure-Blood SQLite database. PHP themes and plugins become Blood packages composed at compile time.

> **Status: experimental.** Blood itself is pre-alpha with no compatibility promise before 1.0, and its TLS and cryptography are unaudited. bloodpress serves plain HTTP; run it behind a reverse proxy that terminates TLS. Do not put it in front of anything that matters yet.

## Features

- **Importer**: reads `mysqldump`/`mariadb-dump` files (`.sql` or `.sql.gz`) and maps posts, pages, attachments, meta, categories, tags, users, options and navigation menus. PHP-serialized values become JSON; every table it does not map is copied losslessly into `legacy_<table>` for plugin ports. A 21 MB dump imports in about half a second. Malformed dumps fail with a byte offset before anything is written.
- **Public site**: routing driven by `permalink_structure` (all WordPress rewrite tags), `category_base` and `tag_base`, with WordPress's canonical 301s (`?p=`, wrong slug or category, trailing slashes, `_wp_old_slug`, a previous permalink structure). Front page or latest posts, single posts, hierarchical pages, category, tag, author and search archives, RSS 2.0 feeds, robots.txt, static theme assets, uploads and plugin-generated media with traversal protection.
- **Admin** at `/bp-admin`: posts, pages, categories, tags, users, settings and a media library with uploads and permanent deletion (JPEG, PNG, GIF, WebP, AVIF, PDF, MP4, MP3; content checked against the extension, WordPress-style file names in `YYYY/MM` folders, image dimensions recorded). Argon2id passwords; imported WordPress hashes (phpass and WordPress 6.8 bcrypt) verify and are upgraded on first login. Hashed session tokens, CSRF tokens on every form, login throttling, roles (administrator, editor, author), strict security headers.
- **Default theme**: responsive, accessible, light and dark, with a faithful `wpautop` port, Gutenberg block delimiter stripping, featured images with `srcset`, menus and pagination.
- **Search**: a full-text index over titles, excerpts and post bodies as plain text, matching Greek and accented Latin with or without accents. Titles rank above excerpts above bodies, then newest first. On 4,000 posts a search takes 0.2 to 9 ms against 25 to 95 ms for a `LIKE` scan.
- **Plugins**: forwarding layers over hook services: `HeadTags`, `ContentFilter` and `Redirects` for rendering, `Routes` to answer their own URLs (any method), raw or as pages rendered inside the site theme, `AdminPages` for admin screens under `/bp-admin/plugins/` and extra post-editor fields that can refuse a save, `ContentEvents` to hear every change the admin stores, `PageCache` to cache whole public pages under rules the core enforces, `SearchEngine` to answer or rerank the site search, `ResponseFilter` to rewrite every public response (debug toolbars, timing headers), and `migrate_plugin` for their own tables. The core sanitises plugin headers and checks sessions, capabilities and CSRF before a plugin screen runs.

## Quick start

Install Blood (macOS 15+ on Apple Silicon, or Linux x86-64/arm64 with Clang 16+); see [blood-lang.org](https://blood-lang.org). Then:

```sh
git clone https://github.com/thpolitis/bloodpress && cd bloodpress
blood test                                     # run the test suite
blood build bloodpress.main -o bloodpress      # the server
blood build bloodpress.importer.main -o bloodpress-import

./bloodpress-import wordpress-dump.sql.gz site.sqlite
printf '%s\n' "$ADMIN_PASSWORD" | ./bloodpress user-add --db site.sqlite --login admin --email you@example.com
./bloodpress serve --db site.sqlite --uploads /path/to/wp-content/uploads
```

Open `http://127.0.0.1:8080/` for the site and `http://127.0.0.1:8080/bp-admin/` for the admin. `bloodpress --help` lists every option.

Admin uploads are written into the `--uploads` directory. When that directory belongs to another installation (for example a WordPress site still running against the same files), add `--uploads-read-only`: the public site keeps serving the files, while the admin shows uploads as disabled and refuses new ones. A site's `main` can make this the default with `Defaults { uploads_read_only: true }`. Media plugins write the sizes they generate to `--media-dir DIR`, served at `/media-out/`; leave it out when no plugin needs it. A site's `main` hands these to the plugins it composes as `serve` resolves them (flag, else `Defaults`, made absolute) with `opts.uploads_dir(defaults)`, `opts.media_dir(defaults)` and `opts.uploads_read_only(defaults)` on the `ServeArgs` that `start` returns.

### Upgrading to 0.5.1

A patch release with no API breaks:

- Saving a post without touching its publish date keeps the stored `post_date` and `post_date_gmt` exactly, seconds included, even for imported posts whose GMT date equals the local one. A non-empty `timezone_string` (including `UTC` and `Etc/GMT±N`) now wins over a stale `gmt_offset`, as in WordPress.
- The `bp_session` cookie covers the whole site (`Path=/`), so public pages see the signed-in viewer (`ResponseInfo.viewer_id`) and the page cache bypasses them. Login and logout also delete the old cookie at `/bp-admin`; other admin cookies stay there.
- `ServeArgs.uploads_dir`, `ServeArgs.media_dir` and `ServeArgs.uploads_read_only` give a site's `main` the directories `serve` uses.

### Upgrading to 0.5

Plugin editor fields can now refuse a save and keep what was typed. Both changes break plugins that implement `bloodpress.core.AdminPages`:

- `editor_fields(post: Post)` becomes `editor_fields(post: Post, submitted: Vec<(str, str)>)`. `submitted` holds the form fields when the editor is shown again after a refused save, and `[]` otherwise; forward it to the outer layer.
- The new `check_editor_fields(post: Post, fields: Vec<(str, str)>) -> Vec<str> fails { sql.Error }` runs before the save. Messages it returns are shown with the core's own errors and nothing is stored. A layer ending in `..` forwards it unchanged; one that implements it calls the outer layer and appends its own messages.

Media changes:

- `ContentChange.PostDeleted` gains `files: Vec<str> = []`: for an attachment deleted permanently, the absolute paths of its original and sizes inside the uploads or media directory. Existing code that constructs or matches `PostDeleted { id, post_type }` keeps compiling; read `files` to clean up.
- Editors (any attachment) and authors (their own uploads) can delete attachments from the media library. Attachments have no trash, as in WordPress.
- `--media-dir DIR` (`Defaults.media_dir`, `Defaults.media_prefix`; `bloodpress.web.Config.media_dir`, `media_prefix`) serves plugin-generated media at `/media-out/`, and `bloodpress.admin.Config` gains `media_dir` and `media_base`.
- The default theme reads `bp_sizes` from `_wp_attachment_metadata` next to `sizes`, with an optional `url` per size.

### Upgrading to 0.4

Four hook services join the plugin API: `ContentEvents` (the admin announces every stored change: posts, terms, uploads, settings, users, plugin screens), `PageCache` (whole-page caching of anonymous `GET` and `HEAD` requests, marked with `X-BP-Cache`), `SearchEngine` (the post IDs behind `?s=` and `/search/<query>/`) and `ResponseFilter` (the last step of every public response, after caching). [ARCHITECTURE.md](ARCHITECTURE.md) describes when each one runs and what it guarantees.

A site's `main` must provide their default layers next to the others, or a plugin's layers in their place:

```blood
bloodpress.core.ContentEvents.Base,
bloodpress.core.PageCache.Off,
bloodpress.core.SearchEngine.Fts,
bloodpress.core.ResponseFilter.Base,
```

With these defaults the site behaves as in 0.3: no cache, the same search results, unchanged responses. Code calling `bloodpress.admin.handle` or `handle_with` directly must also provide `bloodpress.core.ContentEvents` and `std.Log`, and code using `bloodpress.web.Site` or `bloodpress.web.handle` must provide `bloodpress.core.SearchEngine`. The server now resolves `--uploads` to an absolute path at startup.

### Upgrading to 0.3

Plugins can answer `Routes` requests with themed pages (`PluginResponse { themed: true, title, body }`), which the theme renders as the new `View.Plugin` with `PageKind.Plugin`. This is a breaking change for themes: a theme that matches `View` or `PageKind` exhaustively must add a `Plugin` arm. Render it like a simple page: the title in an `<h1>` and `body_html` as is.

## Layout

| Dir | Package |
|---|---|
| `core/` | Schema, store, permalinks, escaping, the theme contract and hook services |
| `importer/` | WordPress dump importer |
| `web/` | Public routing, feeds, static files |
| `admin/` | Authentication and admin screens |
| `server/` | Command line, HTTP listener, dispatch |
| `theme-default/` | The default theme |
| `app/` | The `bloodpress` binary (the composition root) |

[ARCHITECTURE.md](ARCHITECTURE.md) explains the request flow, how themes and plugins compose, and the data model.

### Your own site

Put a site's private packages (its theme port, its own `main`, its data) under `sites/<name>/`. The folder is git-ignored and picked up by the workspace glob `sites/**`, so it builds with the engine and never gets committed. A site's `main` composes the layers it needs, as in `app/main.blood`.

## Not there yet

Thumbnails and resized image sizes for uploads, comments, multisite, scheduled-post publishing, and ports of popular plugins.

## License

MIT, see [LICENSE](LICENSE).
