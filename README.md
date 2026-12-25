<a href="https://ahmed-abdelhamed.com/en/rawi-md/"><img src=".wordpress-org/banner-1544x500.png" alt="Rawi MD — Markdown for AI Crawlers"></a>

# Rawi MD — Markdown for AI Crawlers

[![WordPress.org version](https://img.shields.io/wordpress/plugin/v/rawi-md?label=WordPress.org&logo=wordpress)](https://wordpress.org/plugins/rawi-md/)
[![CI](https://github.com/elalmy/rawi-md/actions/workflows/ci.yml/badge.svg)](https://github.com/elalmy/rawi-md/actions/workflows/ci.yml)
![WordPress 6.2+](https://img.shields.io/badge/WordPress-6.2%2B-21759b)
![PHP 7.4+](https://img.shields.io/badge/PHP-7.4%2B-777bb4)
[![License: GPL v2 or later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)](LICENSE)

Serves a clean Markdown copy of your WordPress posts, pages and products to ChatGPT, Claude and other AI agents, at the same URL your visitors already use.

**[Product page](https://ahmed-abdelhamed.com/en/rawi-md/)** · **[All my products](https://ahmed-abdelhamed.com/en/products/)** · **[About the author](https://ahmed-abdelhamed.com/en/about/)**

## Why this plugin

AI assistants read WordPress pages badly: the content arrives wrapped in markup, scripts, menus and cookie banners. Rawi MD answers `Accept: text/markdown` with just the content, while browsers keep getting the normal page. It also handles page caches such as LiteSpeed and WP Rocket, which would otherwise return HTML before WordPress even loads.

## Features

- **Three ways in:** real HTTP content negotiation, a `.md` suffix on any URL, or `?format=md`.
- **`/llms.txt`** generated automatically from every eligible page.
- **WooCommerce frontmatter:** SKU, price, currency, stock status and rating.
- **Analytics dashboard:** requests by agent, tokens saved against the HTML page, and visitors sent by AI assistants.
- **Crawler verification** through forward-confirmed reverse DNS, so fake crawlers are flagged.
- **AI readiness score** per page, with what to fix first.
- **`ETag` / `304 Not Modified`** support and background generation on publish.

## Screenshots

| Dashboard | Visitors sent by AI |
| --- | --- |
| ![Dashboard](.wordpress-org/screenshot-1.png) | ![Visitors sent by AI](.wordpress-org/screenshot-2.png) |
| **Most requested pages and readiness score** | **What an agent receives** |
| ![Most requested pages and readiness score](.wordpress-org/screenshot-4.png) | ![What an agent receives](.wordpress-org/screenshot-5.png) |

## Installation

**From WordPress.org:** in your dashboard open **Plugins → Add New**, search for **Rawi MD**, then install and activate it. You can also use WP-CLI:

```bash
wp plugin install rawi-md --activate
```

**From GitHub:** download `rawi-md.zip` from the [latest release](https://github.com/elalmy/rawi-md/releases/latest) and upload it under **Plugins → Add New → Upload Plugin**.

Requires WordPress 6.2+ and PHP 7.4+.

## For developers

Check that it works:

```bash
curl -sI -H "Accept: text/markdown" "https://example.com/your-post/"
```

You want `content-type: text/markdown` and an `x-markdown-tokens` header.

| Command | What it does |
| --- | --- |
| `wp rawi warm` | Generate Markdown ahead of time |
| `wp rawi flush` | Clear the Markdown cache |
| `wp rawi render <id>` | Print the Markdown for one post |
| `wp rawi stats` | Show request statistics |
| `wp rawi test` | Run the end-to-end check |

Filters: `rawi_is_eligible`, `rawi_markdown_document`, `rawi_frontmatter_data`, `rawi_strip_selectors`, `rawi_llms_txt`, `rawi_agent_catalog`, `rawi_post_types`, `rawi_setting`, `rawi_readiness_checks`, `rawi_referral_hosts`, `rawi_client_ip`.

## Privacy and external services

Request logs stay in your own database and IP addresses are stored only as one-way hashes. The plugin contacts no outside service by default; downloading the official crawler IP lists is opt-in.

## بالعربي

<div dir="rtl">

إضافة ووردبريس مجانية بتدّي ChatGPT وClaude وأدوات الذكاء الاصطناعي نسخة Markdown نظيفة من محتوى موقعك على نفس الرابط، من غير ما يتغيّر حاجة عند زوّارك. معاها ملف `llms.txt` تلقائي ولوحة بتوضح مين بيقرا موقعك.

- [الصفحة الرسمية والشرح: Rawi MD](https://ahmed-abdelhamed.com/rawi-md/)
- [كل المنتجات والإضافات اللي بنيتها](https://ahmed-abdelhamed.com/products/)
- [عن أحمد عبد الحميد](https://ahmed-abdelhamed.com/about/)

</div>

## Author

Built by **[Ahmed Abdelhamed](https://ahmed-abdelhamed.com/en/about/)**, a media buyer and WordPress developer. This plugin is one of the [products and free tools](https://ahmed-abdelhamed.com/en/products/) I build from problems I meet in client work.

Found a bug or have an idea? [Open an issue](https://github.com/elalmy/rawi-md/issues). For guides and details, see the [Rawi MD page](https://ahmed-abdelhamed.com/en/rawi-md/).

## License

[GPL-2.0-or-later](LICENSE). Changes are listed in [CHANGELOG.md](CHANGELOG.md).
