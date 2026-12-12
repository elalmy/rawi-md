# Changelog

## 1.3.0

- New dashboard: tokens saved against the real HTML page, period-over-period changes, timeline by agent, heatmap, company and agent-type breakdowns, coverage, broken links, live feed, health checks and a live end-to-end test.
- New request log tab with filters and CSV export, a WordPress dashboard widget, and a box in the post editor with per-post statistics and a "do not serve" switch.
- New: visitors sent by AI assistants, counted with a tiny cache-proof script and shown against crawler reads per page.
- New: AI readiness score for every page, in the dashboard and the post editor.
- New: Markdown is prepared in the background when a post is published or updated.
- New: `/llms.txt` index of every page served as Markdown.
- New: crawler verification with forward-confirmed reverse DNS, and optional official IP lists.
- New: `ETag`, `Last-Modified` and `304 Not Modified` on every Markdown response.
- New: WP-CLI commands `warm`, `flush`, `render`, `stats`, `test` and `refresh-ip-lists`.
- New frontmatter fields: language, featured image and word count. Product prices of variable products, and numbers and booleans written as real YAML types.
- Fixed: a backslash in a title or description produced invalid YAML.
- Fixed: unexpanded SEO templates such as `%%title%% %%sep%% %%sitename%%` appeared as the description.
- Fixed: with the content filters, the removal list deleted `<header>`, `<aside>` and `<form>` blocks the author wrote. The content mode now has its own short list.
- Fixed: spaces around bold, italic and links were lost ("foo**bar**").
- Fixed: `bdi`, `bdo`, `kbd`, `ins` and other inline tags split sentences into separate paragraphs — common in Arabic text.
- Fixed: YouTube and other embeds disappeared; they are now links. Definition lists, video, audio and nested tables are handled.
- Fixed: a `.md` address could resolve to a different post with the same slug. Hierarchical pages now match by full path, and other matches redirect to the real address.
- Fixed: the cache was not cleared when a review was approved, a variation changed, a category was renamed or an author changed their name; files left by older versions are now cleaned up.
- Fixed: the cache folder's protection now works on Apache 2.4 too.
- Fixed: the noindex check now also follows the post-type defaults of Yoast SEO and Rank Math, AIOSEO 4's own table, and the site-wide "Discourage search engines" option.
- Fixed: conflicting `Expires` and `Cache-Control` headers on `.md` responses.
- Logging and verification now run after the response has been sent, so agents never wait for them.
- Updating is safe: settings are only extended, the log table only gains columns, and nothing is deleted.


## 1.2.0

- Renamed to Rawi MD. The previous name overlapped with an existing third-party feature name.
- Every function, class, constant, option, hook and database table now uses the RAWI_ prefix.

## 1.1.1

- Uninstall now removes cached files through WP_Filesystem rather than direct PHP calls.
- Every database query passes the table name through a prepared identifier placeholder.
- Minimum WordPress raised to 6.2, which is where identifier placeholders arrived.

## 1.1.0

- Full Arabic translation, with a right-to-left admin layout.
- Moved to its own top-level menu instead of sitting under Settings.
- Rebuilt the Reports screen: headline figures, a 30-day activity chart, and proportional breakdowns by agent, page and route.

## 1.0.3

- Product frontmatter now carries the main image URL, read from meta so it survives either content source.

## 1.0.2

- Themes that print the title more than once no longer produce repeated H1 headings.
- Default removal list now covers WooCommerce price, meta, tabs and related-product blocks.

## 1.0.1

- Fixed a parse error that stopped the plugin activating.
- The plugin now stays out of the way, and says so in the admin, when PHP is built without the DOM extension.
- Conversion failures fall back to the normal HTML page instead of serving an empty document.

## 1.0.0

- First release.
