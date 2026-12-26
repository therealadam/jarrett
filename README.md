# jarrett

A custom [micro.blog](https://micro.blog) theme, synced via GitHub.

## Structure

- `layouts/_default/baseof.html` — base HTML shell (head, header, footer, main block)
- `layouts/index.html` — home page post list
- `layouts/_default/list.html` — tag pages, the `/categories/` tag tree, and section archive pages; `layouts/partials/tags/` holds the tag rules (see Tags below)
- `layouts/index.json`, `layouts/_default/list.json.json`, `layouts/_default/rss.xml` — micro.blog's theme-blank feed templates, changed only so feeds follow the tag rules
- `layouts/_default/single.html` — generic pages (About, etc.)
- `layouts/post/single.html` — individual post page
- `layouts/list.archivehtml.html` — `/archive/`, rendered with the layout named in `params.archive_style`
- `layouts/list.photoshtml.html` — `/photos/`, a grid of every photo (not just the first of each post) linking back to its post; replaces micro.blog's built-in photos template. `layouts/partials/gallery-photos.html` picks the photos out of a post and skips non-image attachments
- `layouts/shortcodes/bookshelves.html` + `static/js/bookshelf.js` — `{{< bookshelves >}}` renders every bookshelf as a cover grid with a nav to switch shelves (`shelf="..."` for just one). Clicking a book pulls it onto its own row with a list of posts that link to its ISBN (micro.blog's `books` front matter). Shelf names come from `params.bookshelf_labels` (shelf key → name), else built-in defaults, else the key capitalized (`finished` → Finished). It isn't called `bookshelf` because the "Bookshelf shortcode" plug-in's `bookshelf` shortcode overrides the theme's. Replaces the bookshelf plug-in's shortcode
- `layouts/index.blygsource.json` — `/blyg/source.json`, the post export for publishing a blyg (see Blygger below)
- `layouts/list.archive<layout>.html` — a preview of every archive layout at `/archive/<layout>/`; their output formats are declared in `config.json`
- `layouts/partials/archive.html` and `layouts/partials/archive/` — the archive layouts (classic, ledger, rhythm, lanes, almanac, index, quilt, receipt) and shared pieces: post classification (titled, note, photo, photos), thumbnails, year links
- `layouts/partials/` — shared header, footer, head (including the font pairing and page layout), post preview, pagination
- `static/css/main.css` — all styling
- `theme.toml` / `config.json` — theme metadata and Hugo config. `config.json` repeats theme-blank's `outputFormats`/`outputs` so adding the archive formats can't drop micro.blog's feeds if it replaces those keys instead of merging them

## Archive layout

Pick the `/archive/` layout with `archive_style`: `classic`, `ledger`, `rhythm` (default), `lanes`, `almanac`, `index`, `quilt`, or `receipt`. Unknown values fall back to `rhythm`.

- **Theme settings:** `plugin.json` declares the field, so micro.blog shows it under the theme's settings.
- **Theme config:** change the default in `config.json` → `params.archive_style`.
- **A plug-in:** any plug-in that sets `params.archive_style` overrides the theme (micro.blog merges defaults, then theme, then plug-in params).

## Tags

Micro.blog categories are the theme's tags. There's one kind of tag, as in Ghost, and the first letter of its name says whether it shows:

- `Food` or `Travels/Japan` starts with a capital, so it's public.
- `things` or `cars/porsche` starts with a lowercase letter, so it's internal and never shows. A name that starts with a digit or symbol is public.
- A slash nests a tag, as in Bear, to any depth: `Travels/Japan` sits under `Travels`. Leave out Bear's leading `#` and the spaces around `/`.

Post pages show public tags as `Travels / Japan`, linking each level that has a page. A tag's page lists its posts and the posts of every tag under it, each once, and links to the tags one level down. `/categories/` shows every public tag as a tree with post counts. A parent that no post uses on its own, such as `Travels` when posts only use `Travels/Japan`, has no page because Hugo builds pages only for tags that posts use, so it shows as plain text.

Internal tags never show on pages, in CSS classes, or in `feed.json`'s `tags`. Hugo still builds a page and feeds for each one, so that page reads "Not found", is marked `noindex`, and its feeds list no posts.

Leave a nested tag's path in Micro.blog's category settings at its default (`Travels/Japan` gets `/categories/travelsjapan`). Hugo publishes the tag's real page at `/categories/travels/japan/` anyway, and Micro.blog adds an empty page at its own path. Setting the path to `/categories/travels/japan` makes Micro.blog's empty page replace Hugo's, so the tag's page and feed list no posts.

Hugo merges tags that differ only in case, so `Things` and `things` share one page. That page lists only the posts tagged `Things`. A tag's page and the tree use the spelling of the newest post with that tag, so spell each public tag one way.

## Fonts

Pick a font pairing with `font_style` (theme settings, or `config.json` → `params.font_style`): `instrument`, `charter` (system fonts), `geist`, `garamond`, `baskerville`, `mono`, `bricolage`, `paper` (self-hosted [Paper Mono](https://paper.design/mono)), or one of the newer classic (`playfair`, `merriweather`, `crimson`), trendy (`fraunces` (default), `dmserif`, `jakarta`), and weird (`typewriter`, `syne`, `blackletter`), and automotive (`highway`, `futura`, `dashboard`, `chrome`) pairings. The pairings live in `layouts/partials/fonts.html` (Google Fonts stylesheets) and the `[data-font]` blocks at the top of `static/css/main.css`.

Add `?font=<name>` to any page URL to preview a pairing; it sticks for that browser tab and `?font=` clears it.

## Page layout

Pick how the header, navigation, and footer are arranged with `layout_style` (theme settings, or `config.json` → `params.layout_style`). Unknown values fall back to `masthead`.

- `centered` — avatar, title, and nav stacked in the middle
- `masthead` (default) — avatar and title on the left, nav on the right, one row
- `nameplate` — a newspaper flag: big title, nav between a rule and a double rule
- `minimal` — title and nav as one plain line of text (`Title / About / Archive`)
- `sidebar` — a sticky left column with the title and a stacked nav, à la Daring Fireball (centered on narrow screens)
- `spine` — the header is a dark book spine down the left edge, title and nav set vertically (a band across the top on narrow screens)
- `palette` — the nav hides behind a "Go to…" button (or `/`) that opens a full-screen, filterable index of pages in big display type

Every layout uses the same markup; each is a `[data-layout]` block in `main.css`, and the list lives in `layouts/partials/site-layout.html`. The palette's button and dialog are built by `theme.js`, and the nav only hides once the button exists, so it still shows without JavaScript.

Add `?layout=<name>` to any page URL to preview one; like `?font=`, it sticks for the tab and `?layout=` clears it.

## Colors

Pick a color scheme with `color_style` (theme settings, or `config.json` → `params.color_style`). Each has a light and a dark palette, so the Day / Night / System switcher works with all of them. Unknown values fall back to `martini`.

- `flexoki` — warm paper and Flexoki accents; deep purple at night
- `solarized` — Solarized light and dark
- `nord` — Nord's cool blues: Snow Storm by day, Polar Night after dark
- `rosepine` — Rosé Pine Dawn by day, Rosé Pine at night
- `newsprint` — black ink on newsprint with red links and a red top rule
- `martini` (default) — off-white / deep black with the Martini Racing livery's red, light blue, and navy as accents
- `gulf` — off-white / deep black with the Gulf livery's orange and powder blue as accents

Flexoki is the `:root` palette at the top of `main.css`; the others are `[data-colors]` blocks right after it, and the list lives in `layouts/partials/colors.html`. Each scheme repeats its dark palette twice, once for the system setting and once for the Night button. Add `?colors=<name>` to any page URL to preview one; like `?font=`, it sticks for the tab and `?colors=` clears it.

## Tinker mode

A toolbar for trying the font pairings, page layouts, color schemes, and archive layouts without touching settings. Open it with the wrench next to the Day / Night / System buttons, with `?tinker` on any page, or by pressing `t` (ignored while typing or with a modifier held); close it with the wrench, `t`, `Esc`, the × button, or `?tinker=off`. It stays open for that browser tab.

- **Font** applies a pairing live (same as `?font=`).
- **Layout** applies a page layout live (same as `?layout=`).
- **Colors** applies a color scheme live (same as `?colors=`); the Day / Night / System switcher still picks light or dark.
- **Archive** swaps in the chosen layout on `/archive/` without reloading (it fetches `/archive/<layout>/`); elsewhere it jumps to that preview page. The pick sticks for the tab.
- **Reset** returns to the site's configured font, page layout, color scheme, and archive layout.

It's all in `static/js/theme.js` (toolbar built on demand) and the `.tinker` block in `main.css`. The fonts, page layouts, color schemes, and archive list reach the script through the `theme-options` JSON in `layouts/partials/head.html`; add a new archive layout to that list too.

## Blygger

The theme provides the Micro.blog half of publishing the site as a [blyg](https://blygger.org/spec/0.4/). Set `blyg_origin` in the theme settings, or in `config.json` → `params.blyg_origin`, to the blyg's address (such as `https://blyg.therealadam.com/`). It's empty, and so off, by default. When it's set:

- every page's `<head>` carries `<link rel="blyg" href="…">`, so a Blygger reader handed any page or post URL finds the blyg (spec §12.1 step 4)
- `/blyg/source.json` (`layouts/index.blygsource.json`) exports every post with its permalink, UTC dates, title, raw markdown, and rendered HTML with every URL made absolute

When it's off, `/blyg/source.json` says `"enabled": false` and lists no posts. That way a bridge can tell an export that's turned off from a site that deleted every post.

The theme can't publish the blyg itself. Blygger requires a random id for every post that never changes, a version number that goes up with each edit, and a "withdrawn" document that stays up after a post is deleted. Hugo keeps nothing between builds, so it can't remember any of that. The bridge, [therealadam/blyg-bridge](https://github.com/therealadam/blyg-bridge), reads `source.json` every hour, keeps those records, and publishes the blyg at `blyg_origin` on Cloudflare Pages. Micro.blog already serves every file with `Access-Control-Allow-Origin: *`.

## Buttondown

`buttondown/web.css` is the matching stylesheet for Buttondown newsletter archives. Copy it into **Settings → Archives → Custom CSS** (paid feature), or set the newsletter's `web_css` field via the Buttondown API. It overrides Buttondown's design tokens (`--color-action`, `--font-prose`, etc.) so it adapts to Buttondown's dark mode.

It matches the blog's defaults (fraunces fonts, masthead layout, martini colors) and shows one subscribe form per post: when an email embeds its own form, the archive's generic "Don't miss what's next" form is hidden.

## Updating the live site

1. Edit files in this repo, commit, push to `main`.
2. In the micro.blog dashboard: **Design → Edit Custom Themes → Jarrett → Update from GitHub**.
3. Check the live site.

There's no API for step 2 — it's a manual pull from the dashboard.

The pull never overwrites micro.blog's saved `config.json`. If a change touches `config.json` (a new default font, color scheme, layout, or archive), delete `config.json` in the theme editor first, then pull. That also resets anything picked in the theme settings to the repo's values.
