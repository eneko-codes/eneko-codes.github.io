# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Overview

Unbuilt is a public developer blog: hand-written HTML and CSS served as static files. No
framework, no build step, no package manager, no dependencies, no JavaScript.

### Repository layout

| Path | Contents |
|---|---|
| `index.html` | The home page: the site title, the post index, the footer. See [Home page](#home-page). |
| `posts/*.html` | One standalone HTML file per post. The folder exists only once there is a post. See [Post page](#post-page). |
| `404.html` | The page GitHub Pages serves for any address that does not exist. See [Not-found page](#not-found-page). |
| `style.css` | The single stylesheet shared by every page. |
| `feed.atom` | The Atom feed of every post. See [Atom feed](#atom-feed). |
| `robots.txt` | Crawler access control: the feed only. |
| `LICENSE.txt` | The copyright notice every page links to. |
| `README.md` | A short public description of the repository. |
| `CLAUDE.md` | This file: the specification the site is built to. |
| `.gitignore` | Keeps macOS Finder metadata and Claude Code's local settings out of the repository. |
| `.nojekyll` | An empty file that tells GitHub Pages the branch needs no build step, so it deploys every file as it is instead of running Jekyll. |
| `.github/workflows/check.yml` | The CI workflow: runs the automated [checks](#checking) on GitHub after every push and pull request. |

There are no other pages. There is no site generator and no frontmatter, and nothing
discovers posts automatically: a file in `posts/` that is not listed in both
`index.html` and `feed.atom` is unreachable from the home page and the feed.

### Internal links

- Every internal URL is relative and names a file (`index.html`, `../style.css`), never
  a directory or a root-relative path, so every page also works opened as a local file.
- Pages at the repository root link `style.css` and `index.html`; pages under `posts/`
  link `../style.css` and `../index.html`. Any new directory depth follows the same
  convention.
- `404.html` is the one exception. GitHub Pages serves it for a missing address at any
  depth, so its internal URLs are root-relative and still name a file (`/style.css`,
  `/index.html`), resolving the same from every path. Opened as a local file it shows
  unstyled, which does not matter: readers only ever reach it on the published site.

## Principles

### Minimalism

- Add nothing the content does not need: no framework, library, generator, build step,
  package manager or dependency of any kind.
- Every file in the repository is the file the browser receives. No compilation,
  transpilation, bundling or minification.

### Formal standards only

- Only formal standards published by standards organizations: WHATWG Living Standards,
  W3C Candidate Recommendations and Recommendations, IETF standards-track RFCs, Ecma
  (TC39) standards. Never Internet-Drafts, W3C Community Group reports, or
  specifications, conventions or extensions defined by companies.
- One exception, for CSS only: a feature defined in a W3C Working Draft is allowed once
  it is Baseline Widely available (see [Allowed features](#allowed-features)). Legacy
  browsers are not supported.
- No polyfills.
- Where WHATWG and W3C publish overlapping documents, the WHATWG Living Standard governs
  HTML and DOM.

### Standards used as intended

Each standard is used as its specification intends, and clients are assumed to comply
with it. No signal is added, widened or duplicated to anticipate clients that do not.

### Reader privacy

- No third-party requests: no CDNs, remote fonts, analytics, trackers or embeds.
- No storage of reader data, no tracking.

### Author privacy

The author appears on the site only as the GitHub username `eneko-codes`: in copyright
notices and as the feed's `author` `name`.

- No email address, the author's or anyone else's, in any file of the repository: pages,
  `feed.atom` (no `email` in any Person construct), `LICENSE.txt`, `README.md`, comments,
  and no `mailto:` link. Readers are not offered a contact channel.
- No other personal data: legal name, postal address, phone number, employer, location,
  or images that carry identifying metadata.

### Encoding

- UTF-8 everywhere.
- Plain-text files (`LICENSE.txt`, `robots.txt`) use ASCII only. They carry no encoding
  declaration, so a browser opening one locally may decode it with a legacy encoding;
  ASCII reads the same under any of them. Write "Copyright", not "©".

## Pages

The exact markup of every page. Paths are shown as they are written in a page at the
repository root, except in the post template, which lives under `posts/`.

### Every page

- `<head>` holds, in this order: `<meta charset="UTF-8">`, the viewport `<meta>`,
  `<meta name="color-scheme" content="light dark">`,
  `<meta name="referrer" content="no-referrer">`, the `<title>`, at most one
  `<meta name="description">`, then the stylesheet, licence and feed links:

  ```html
  <link rel="stylesheet" href="style.css">
  <link rel="license" href="LICENSE.txt">
  <link rel="alternate" type="application/atom+xml" href="feed.atom" title="Unbuilt">
  ```

- `<body>` holds exactly three regions: `header` with the site title, `main`, and
  `footer`.
- The site title reads "Unbuilt". On the home page it is the page's `h1`,
  `<h1 class="site-title">Unbuilt</h1>`; on every other page it is the link back to the
  home page, `<p class="site-title"><a href="index.html">Unbuilt</a></p>`. There is no
  other navigation.
- The footer has two lines: the feed subscription, then the copyright notice.

  ```html
  <footer>
  <p>Subscribe to the <a href="feed.atom">Atom feed</a>.</p>
  <p><small>© 2026 <a href="https://github.com/eneko-codes">eneko-codes</a>. All rights reserved under the <a href="LICENSE.txt">copyright notice</a>.</small></p>
  </footer>
  ```

### Home page

`index.html`: the site title, the post index, the footer, and nothing else: no
introduction, description or heading above the index. Its `<title>` is "Unbuilt".

- The post index is a `div class="post-index"`, the only content of `main`. It always
  begins with the empty-state message, followed by one entry per post, newest first.
- Each entry is the date and the title linking to the post, nothing else:

  ```html
  <article>
  <p><time datetime="2026-12-04">4 December 2026</time></p>
  <h2><a href="posts/slug.html">Post title</a></h2>
  </article>
  ```

- Empty state: `<p class="no-posts">There are no posts yet.</p>` stays in the markup
  permanently and is never edited by hand. CSS shows it only while the index holds no
  entry (see [Conditional states](#conditional-states)).

### Post page

`posts/<slug>.html`, written from this template. Its `<title>` is the post's title
followed by " — Unbuilt"; its `<meta name="description">` is one sentence that also
serves as the post's feed `summary`; its date appears in both forms of the `time`
element.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
<meta name="referrer" content="no-referrer">
<title>Post title — Unbuilt</title>
<meta name="description" content="One sentence that summarizes the post.">
<link rel="stylesheet" href="../style.css">
<link rel="license" href="../LICENSE.txt">
<link rel="alternate" type="application/atom+xml" href="../feed.atom" title="Unbuilt">
</head>
<body>
<header>
<p class="site-title"><a href="../index.html">Unbuilt</a></p>
</header>
<main>
<article class="post">
<header>
<h1>Post title</h1>
<p><time datetime="2026-12-04">4 December 2026</time></p>
</header>
<p>The body of the post.</p>
</article>
</main>
<footer>
<p>Subscribe to the <a href="../feed.atom">Atom feed</a>.</p>
<p><small>© 2026 <a href="https://github.com/eneko-codes">eneko-codes</a>. All rights reserved under the <a href="../LICENSE.txt">copyright notice</a>.</small></p>
</footer>
</body>
</html>
```

### Not-found page

`404.html`, with the root-relative URLs described under [Internal links](#internal-links).
Its `<title>` is "Page not found — Unbuilt", and `main` holds only an `h1` and one
sentence linking the home page; no post index and no search:

```html
<main>
<h1>Page not found</h1>
<p class="not-found">There is nothing at this address. Every post is listed on the <a href="/index.html">home page</a>.</p>
</main>
```

## Sources

### Authoritative sources

Every fact about a technology used here is taken only from the source listed for it,
read in full for the part in use. Never from MDN, W3Schools, Can I use, Stack Overflow,
blogs, tutorials, mirrors, copies, translations, search-result snippets or AI-generated
summaries. A source that cannot be read in full is not used; say so instead.

| Subject | Only source |
|---|---|
| HTML elements, attributes, metadata names, parsing | WHATWG HTML Living Standard, `https://html.spec.whatwg.org/` |
| DOM, URLs, fetching, encoding | WHATWG DOM, URL, Fetch and Encoding Standards, `https://*.spec.whatwg.org/` |
| CSS | CSS Working Group specifications published by the W3C, `https://www.w3.org/TR/`; the current CSS Snapshot, `https://www.w3.org/TR/css/`, says which modules are stable |
| JavaScript language | ECMA-262, the current edition published by Ecma International, `https://ecma-international.org/publications-and-standards/standards/ecma-262/` |
| Other web APIs | The WHATWG Living Standard or W3C specification that defines the API |
| Accessibility | WCAG 2.2, `https://www.w3.org/TR/WCAG22/`; its Understanding documents and Techniques, `https://www.w3.org/WAI/WCAG22/`; ARIA in HTML, `https://www.w3.org/TR/html-aria/`; WAI-ARIA, `https://www.w3.org/TR/wai-aria/` |
| Referrer policy | W3C Referrer Policy, `https://www.w3.org/TR/referrer-policy/` |
| Atom feed | RFC 4287, `https://www.rfc-editor.org/rfc/rfc4287` |
| Robots Exclusion Protocol and other IETF protocols | The RFC, `https://www.rfc-editor.org/`; its status, `https://datatracker.ietf.org/` |
| Browser availability (Baseline) | The `web-features` dataset of the W3C WebDX Community Group, `https://github.com/web-platform-dx/web-features`: `features/<id>.yml.dist` |
| HTML conformance checking | The Nu Html Checker's own documentation, `https://github.com/validator/validator` |
| EU law (copyright, text and data mining) | EUR-Lex, `https://eur-lex.europa.eu/` |
| GitHub Pages hosting behaviour | GitHub's documentation, `https://docs.github.com/en/pages` |
| GitHub Actions (the CI workflow) | GitHub's documentation, `https://docs.github.com/en/actions`; each action's own repository README, at the pinned commit |
| `container` command line | The tool's own help (`container --help`) and its repository, `https://github.com/apple/container` |

### Browser availability (Baseline)

Baseline (W3C WebDX Community Group) is the one non-standard source used, and only to
judge browser availability of features that published specifications define. It admits
a feature on its own only in one case: CSS defined in a W3C Working Draft, which is
allowed at `baseline: high` (see [Allowed features](#allowed-features)). Availability is judged by the feature's `status` in its
`features/<id>.yml.dist` in `web-features`, checked before the feature is used, across
the core browser set: Chrome (desktop, Android), Edge, Firefox (desktop, Android), Safari
(macOS, iOS).

| `status` | Baseline | Use |
|---|---|---|
| `baseline: high` | Widely available | Allowed. |
| `baseline: low` | Newly available | Allowed only where a browser without it still renders a complete, readable page. |
| `baseline: false` | Limited availability | Only as a progressive enhancement whose absence changes nothing essential (an extra entry in a font stack, a rule inside `@supports`). |
| — | Deprecated | Not allowed. |

## HTML

Every element is used only for what the WHATWG HTML Living Standard says it represents,
and meets every requirement the standard places on authors. Section numbers (§) refer to
that standard.

### Document

- `<!DOCTYPE html>` and `<html lang>`.
- `<head>` with `<meta charset="UTF-8">` as its first element, inside the first 1024
  bytes; a viewport `<meta>`; exactly one `<title>`, unique and identifying the page out
  of context; at most one `<meta name="description">`.
- `<meta name>` takes only the names the HTML standard defines (`application-name`,
  `author`, `description`, `generator`, `keywords`, `referrer`, `theme-color`,
  `color-scheme`) and `viewport` (CSS Viewport Module). No registered extensions or
  proprietary metadata (`robots`, `apple-mobile-web-app-*`, `apple-touch-icon`,
  `msapplication-*`, `format-detection`, `X-UA-Compatible`).
- No `<base>`, no `<meta name="generator">` (forbidden on hand-written pages), no
  `<meta http-equiv>` other than `content-security-policy`.
- Internal URLs follow [Internal links](#internal-links).

### Elements

#### Sections (§4.3)

- `article`: a self-contained composition: a post, a comment (nested inside the post's
  `article`).
- `section`: a thematic part of a page that has its own heading. Never a styling wrapper.
- `nav`: major navigation blocks only.
- `aside`: content tangential to its surroundings, never parentheticals.
- `header` / `footer`: introductory / closing content of their nearest sectioning
  ancestor or `body`. Neither contains the other.
- `address`: contact information for its nearest `article` or `body`, and nothing else;
  never a postal address that is not that contact information.
- `h1`–`h6`: exactly one `h1` per page; each heading is at most one level deeper than
  the one before it.
- `hgroup` for a heading with a subtitle or tagline (`p` elements); never `small` for a
  subtitle.

#### Grouping content (§4.4)

- `main`: exactly one per page.
- `p`: a paragraph, only when no more specific element fits.
- `div`: last resort, for grouping without meaning.
- `hr`: a thematic break between paragraphs, never decoration or a section divider.
- `pre`: preformatted text; code blocks are `<pre><code class="language-…">`, program
  output `<pre><samp>`.
- `blockquote`: only quoted content; attribution outside it (a following `p`, or
  `figure` with `figcaption`); `cite` attribute only with a valid URL.
- `ol` when order carries meaning, `ul` when it does not, `dl` for name–value groups (one
  `dt` per name), `menu` for a toolbar of commands.
- `figure` with at most one `figcaption` (first or last child) for a self-contained unit
  referred to from the text: code listings, images, tables.

#### Text-level semantics (§4.5)

- `a` with `href` for every link; no interactive content inside it.
- `em` for stress that changes meaning; `strong` for importance; `i` for an alternate
  voice (technical terms, foreign words with `lang`); `b` only as a last resort.
- `small` for side comments and small print: copyright, licensing, disclaimers.
- `s` for text no longer accurate; `del` / `ins` for edits, with `datetime`.
- `cite` for the title of a work, never a person's name.
- `q` only for an actual inline quotation.
- `abbr` with `title` holding the full expansion and nothing else, on first use of an
  unfamiliar abbreviation.
- `dfn` for the defining instance of a term, with its definition in the same paragraph or
  section.
- `time` with a valid `datetime` (`2026-12-04`, `2026-12-04T14:54Z`, `PT4H18M`) for every
  date, time or duration. `data` with `value` for other machine-readable values.
- `code` for code, file names and element names; `kbd` for user input (nested `kbd` for a
  key); `samp` for program output; `var` for variables and placeholders.
- `mark` for highlights added for reference, never for syntax highlighting.
- `sub` / `sup` only where the typographic convention carries meaning.
- `br` only for line breaks that belong to the content (poems, addresses); `wbr` for
  break opportunities in long strings.
- `span` only to carry `lang`, `dir` or `class`.
- `u` only for non-textual annotations such as marking misspellings.

#### Embedded content (§4.8)

- `img` with `src`, `width` and `height` matching the image's aspect ratio, and `alt` per
  §4.8.4.4: the text that replaces the image (never "image of" or the caption), `alt=""`
  when decorative or redundant with adjacent text, the destination when it is the only
  content of a link. Never a layout tool; decoration that is not content goes in CSS.
  `loading="lazy"` for images below the first screen.
- `picture` with `source` elements only when different files are needed; `srcset` /
  `sizes` per §4.8.4.2.
- `video` / `audio` with `controls`, `track` for captions or subtitles, and a transcript
  linked in the surrounding text. No `autoplay`.
- No `iframe`, `embed` or `object`.

#### Tables (§4.9)

- `table` only for data with more than one dimension, never for layout.
- `caption` as first child (or `figcaption` when the table is alone in a `figure`);
  `thead`, `tbody`, `tfoot`; `th` with `scope` for every header cell.

#### Forms (§4.10)

- None, unless a page needs one; then every control has a `label`.

#### Interactive elements and scripting (§4.11–4.12)

- `details` with `summary` as its first child for disclosure; not for footnotes, tabs or
  menus.
- `dialog` only for a real dialog.
- `script` only as described under [JavaScript](#javascript); no `type` on classic
  scripts; no `noscript`.

#### Obsolete features (§16)

- None of the obsolete elements (`acronym`, `big`, `center`, `font`, `strike`, `tt`,
  `frame`, `marquee`, …) or attributes (`align`, `bgcolor`, `border`, `cellpadding`,
  `summary` on `table`, `name` on `a`, `type` on `style`, …). No presentational markup.

### Global attributes (§3.2.6)

- `lang` on `<html>`, and for every change of language.
- `dir` instead of CSS for text direction.
- `id` only as a fragment-link target, unique per page.
- `class` names the nature of the content, not its look.
- `title` only where the element gives it a meaning (`abbr`, `dfn`), never as the only
  carrier of information.
- `translate="no"` for code and names that must not be translated.
- `hidden` never for content another presentation should show.

## CSS

### Allowed features

- A feature is allowed when its CSS module's `https://www.w3.org/TR/` page shows W3C
  Candidate Recommendation or Recommendation; when it is listed under "Safe to Release
  pre-CR Exceptions" in the current CSS Snapshot (`https://www.w3.org/TR/css/`); or when
  it is defined in a W3C Working Draft published at `https://www.w3.org/TR/` and its
  `web-features` status is `baseline: high`. A feature defined only in an Editor's Draft
  is not used.
- In use under the Working Draft rule: `light-dark()` (CSS Color 5), `text-wrap:
  balance` (CSS Text 4) and the `dvh` unit (CSS Values and Units 4).
- No vendor-prefixed properties, values, pseudo-classes, pseudo-elements or at-rules
  (`-webkit-`, `-moz-`, `-ms-`, `-o-`).
- No vendor font keywords such as `-apple-system` or `BlinkMacSystemFont`.
- No SVG-only properties on HTML content, such as `text-rendering`.
- No user-agent detection: branch on capabilities with `@supports`.
- Where a current standard form and a legacy form are both allowed and Baseline Widely
  available, use the current one: logical properties (`margin-inline`, `padding-block`,
  `max-inline-size`) over physical ones, custom properties over repeated literal values.

### Authoring

- One stylesheet, `style.css`. No `@import`, no `style` attributes, no `<style>`
  elements.
- Selectors: element and class selectors with the lowest specificity that targets the
  content. No ID selectors, no `!important` (reserved by the cascade for user style
  sheets).
- Elements are styled in context (`.post blockquote`, `.post-index h2`) when the style is
  not right for every instance of the element on every page.
- Design tokens: every design value (colours, typefaces, font sizes and weights, line
  heights, letter spacing, spacing, widths, borders, radii, durations) is a custom
  property in the token block on `:root` at the top of `style.css`, grouped by kind and
  named by role (`--colour-text-muted`, `--font-size-label`, `--space-group`), never by
  appearance. Rules refer only to tokens, through `var()`; no design literal appears
  outside `:root`.
- Colours are written in `oklch()` (CSS Color 4), so that tokens of one hue differ only
  in lightness. Every value is checked to lie inside the sRGB gamut, where the WCAG
  contrast formula applies.
- Colour schemes: `color-scheme: light dark` on `:root` and
  `<meta name="color-scheme" content="light dark">`; each colour token holds both of its
  values, `light-dark(<light>, <dark>)`, so the two schemes are defined side by side and
  follow the reader's preference without a media query.
- Font stacks list named fonts and end in a CSS Fonts 3 generic family (`serif`,
  `sans-serif`, `monospace`).
- Lengths: `rem` for font sizes and spacing, `em` for sizes relative to the element's own
  text, unitless `line-height`, `px` only for hairline borders, underline thickness and
  radii, `dvh` only for the page's minimum height. The root `font-size` is never set.
- `currentColor` where a value follows the text colour.
- Fallbacks through declaration order (an unsupported declaration is dropped) or
  `@supports`; no hacks.

### Conditional states

A message whose truth depends on the content, such as "There are no posts yet.", is
written once in the HTML and shown or hidden by CSS from the content itself, never by
editing the markup when the content changes and never by JavaScript. The condition is a
`:has()` selector over the elements it describes (Selectors Level 4, cleared for release
in the CSS Snapshot's "Safe to Release pre-CR Exceptions"):

```css
.post-index:has(article) .no-posts {
  display: none;
}
```

The site is written for browsers that apply its stylesheet. Read without it, the
message shows even when posts exist; that is accepted in exchange for state that can
never go stale.

## Design

`style.css` is the single source of truth for every design value. This section
describes the design's character and intent, so that new work fits it; it does not
restate values. [Pages](#pages) holds the markup.

### Character

A quiet, typographic, single-column reading page. The text is the design: hierarchy
comes from typeface, size, weight, colour and space, never from decoration.

### Principles

- Reading first: nothing competes with the body text for attention.
- Restraint: every visual element carries meaning. No ornament, icons, illustrations,
  gradients, shadows, background images or animation; interaction is shown by a change
  of colour.
- Consistency: new work reuses the existing tokens, spacing and type scale before
  introducing anything new; a new design value becomes a token first (see
  [Authoring](#authoring)).
- Both colour schemes are designed, not derived: each colour has a chosen value in each.

### Layout

- One centred column of comfortable reading width, shared by header, main and footer.
- The footer always rests at the bottom of the window when a page is shorter than it,
  by CSS alone: `body` is a flex column at least `100dvh` tall (the dynamic viewport,
  which follows mobile toolbars) and `main` grows to fill the spare space. No
  JavaScript.
- Generous vertical space, larger between regions than within them, with a consistent
  rhythm between paragraphs and between post index entries.
- Regions are separated by hairline rules, never by boxes or changes of background.

### Typography

- Two voices: a serif for everything that is read (titles, body, quotes), and a sans
  for wayfinding and metadata (site title, dates, footer, captions, table headers).
- One type scale of named sizes, from title to label. Title levels differ in size, all
  in bold serif in the strongest text colour, and are balanced over their lines
  (`text-wrap: balance`).
- Only weights that Charter and Avenir Next, the first fonts of the two stacks, really
  have, so neither is drawn with a synthesized weight: the serif in regular and bold;
  the sans in regular, medium (dates), and demibold (site title, table headers).
- A comfortable body size and line height; italic only where the HTML element calls for
  it; uppercase only through CSS, for small metadata, never in the source text.
- Code in a monospace stack, slightly smaller than body text.

### Colour

- A cool, low-saturation palette: every neutral shares one blue-grey hue. The dark
  scheme is a deep blue-black page; the light scheme a near-white page of the same hue.
  The two are mirrored ramps of that hue.
- Three surfaces: the page, a slightly raised surface for code, and a hairline colour
  for rules and table lines.
- Three text tiers, from most to least contrast: strong for titles, the site title and
  table header cells (pure white in the dark scheme), body for reading text, muted for metadata (dates,
  footer, captions, quotations, the empty state). Each tier is clearly apart from the
  next in both schemes.
- One blue accent hue, used only for interaction and the quotation bar, never for large
  areas or body text.
- Every colour pair meets the contrast minimums under [Accessibility](#accessibility) in
  both schemes.

### Components

- Links: in prose and in the footer, underlined; in the site title and the post index,
  not; on hover and focus, the accent colour.
- Site title: the sans in demibold and the strong text colour, the same on every page.
- Footer: the small sans in muted text.
- Post index entry: the date in small uppercase muted sans above the title, which is in
  the strong text colour; entries separated by consistent space.
- Empty state and not-found sentence: plain reading text; the empty state in muted text,
  shown only while the post index holds no entry.
- Table: hairline rules between rows, header cells in the small sans, no boxes or
  background fills.
- Blockquote: muted italic text with an accent bar on its inline-start side.
- Code block: a raised background that scrolls inside itself when too wide; inline code
  changes only the font.
- Transitions: colour only, brief, and only for readers who have not asked for reduced
  motion.

## Accessibility

WCAG 2.2 level AA, in both colour schemes, achieved with native HTML semantics. The HTML
rules above (headings, `lang`, `alt`, landmarks) are part of it.

### Semantics

- Native elements and attributes only, with no ARIA that duplicates or contradicts them.
  ARIA only where no native element or attribute expresses the semantics.
- No styling that removes native semantics. A `ul` or `ol` styled `list-style: none`
  outside `nav` loses its list semantics in Safari; content that is not shown as a list
  is marked up as something other than a list.
- All content inside landmarks: `header`, `nav`, `main`, `footer`.
- Link text names its destination on its own; no "click here" or bare "read more".
- DOM order is reading order. No CSS that reorders content visually.

### Perception

- Text contrast at least 4.5:1, and at least 3:1 for large text and for non-text
  indicators, against every background it appears on. Recheck when a colour changes.
- Colour is never the only cue. Links in running text are underlined.
- Nothing carries meaning through `box-shadow`, `text-shadow` or `background-image`,
  which forced-colors mode removes. `@media (forced-colors: active)` only for small
  legibility fixes, never a separate design.

### Interaction

- The browser's default focus indicator is kept. Never remove `outline` without an
  equally visible replacement.
- Pointer targets are at least 24×24 CSS px or spaced so that a 24 CSS px circle centred
  on each one touches no other target. Links in a sentence are exempt.

### Adaptation

- Zoom is never restricted: no `maximum-scale` or `user-scalable` in the viewport
  `<meta>`. Text containers have no fixed heights, so text resizes to 200% and user
  text-spacing overrides apply without loss.
- Content reflows at 320 CSS px width without horizontal scrolling, except code blocks.
  Long unbroken strings wrap (`overflow-wrap`).
- Motion and transitions run only under `prefers-reduced-motion: no-preference`.

## JavaScript

There is none today. If it is added:

- Only for behaviour: dynamic logic that HTML and CSS cannot express.
- Never for structure, styling or presentation; those belong to HTML and CSS alone. No
  setting inline styles, toggling classes or attributes to change appearance, injecting
  CSS, generating markup for static content, measuring layout to position elements,
  animating, or detecting the colour scheme or viewport to change how a page looks.
- Vanilla: hand-written ECMAScript and standard web APIs (WHATWG and W3C). No frameworks,
  libraries, npm, TypeScript, bundlers, transpilers or minifiers.
- Loaded as an external module: `<script type="module" src="…">`. No inline scripts, no
  inline event-handler attributes, no `eval`, no `document.write`.
- No user-agent detection: branch on feature detection.
- Progressive enhancement: every page is complete and usable with JavaScript disabled.
- No requests to other origins.

## Publishing

### Access policy

The pages are for people who have the site's address. Crawlers fetch nothing except the
Atom feed, which exists for the feed readers of subscribers.

- No sitemap, RSS feed, social-card metadata, structured data (JSON-LD, microdata,
  RDFa), or search-engine verification files.
- No link to the site from anywhere the repository controls.

### Crawler access control

Robots Exclusion Protocol (IETF RFC 9309, Proposed Standard): `/robots.txt` holds a
single group, `User-agent: *`, `Allow: /feed.atom`, `Disallow: /`.

### Referrer policy

`referrer` metadata name (WHATWG HTML) with the `no-referrer` token (W3C Referrer
Policy): `<meta name="referrer" content="no-referrer">` in every page, so a page's
address is not sent to the sites it links to.

### Copyright licence

- `license` link type (WHATWG HTML): `<link rel="license">` in every page, pointing to
  `LICENSE.txt` at the repository root, which states all rights reserved, including the
  text-and-data-mining reservation of Article 4(3) of Directive (EU) 2019/790.
- The copyright holder is named only by the GitHub username, `eneko-codes`, never by the
  blog's name or any other name, in every copyright notice: the first line of
  `LICENSE.txt` (`Copyright <year> eneko-codes. All rights reserved.`), the feed's
  `rights` (`© <year> eneko-codes. All rights reserved.`) and the footer of every page,
  where the username links to the GitHub profile (see [Every page](#every-page)).

### Atom feed

The one syndication format is the Atom Syndication Format (IETF RFC 4287, Proposed
Standard), in `feed.atom` at the site root.

- XML 1.0, UTF-8, root `<feed xmlns="http://www.w3.org/2005/Atom" xml:lang="en">`.
- The feed has exactly one `id` (`https://eneko-codes.github.io/`), `title` ("Unbuilt")
  and `updated`, one `author` with a `name` and no `email` (see
  [Author privacy](#author-privacy)), `link rel="self"` to `feed.atom`,
  `link rel="alternate" type="text/html"` to `index.html`, and `rights`.
- One `entry` per post, newest first, each with exactly one `id` (the post's absolute
  URL, never changed once published and never reused for another post), `title`,
  `published`, `updated`, `link rel="alternate" type="text/html"` to the post, and
  `summary` (the post's `<meta name="description">`, `type` text). No `content`.
- With no posts the feed has no `entry` at all, which RFC 4287 allows (`atomEntry*`); the
  feed still carries its own `author`.
- Dates are RFC 3339 `date-time` with uppercase `T` and `Z` (`2026-12-04T00:00:00Z`).
  The feed's `updated` equals the newest entry's `updated`; with no entries, it is the
  instant the feed was last changed.
- `href` values are relative, resolved against the feed's own URL; `id` values are
  absolute, as RFC 4287 requires.
- Every page links the feed twice (see [Every page](#every-page)): from `<head>` for
  feed autodiscovery (WHATWG HTML, `link rel="alternate"` with
  `type="application/atom+xml"`), and from the first line of its footer.

## Workflows

### Adding a post

1. Create `posts/<slug>.html` from the [post template](#post-page).
2. Add its entry to the post index in `index.html`, after the empty-state message and
   above the newest entry ([Home page](#home-page)).
3. Add its `entry` at the top of `feed.atom` and set the feed's `updated` to the new
   entry's ([Atom feed](#atom-feed)).

### Removing a post

1. Delete its file.
2. Delete its entry in `index.html`.
3. Delete its `entry` in `feed.atom` and set the feed's `updated` to the instant of the
   change.

### Previewing

Open `index.html` directly in a browser; no server. `404.html` is the exception: its
root-relative links resolve only when the folder is served, so preview it from a
throwaway web-server container that mounts the folder read-only, and remove the
container afterwards.

### Checking

Steps 1 to 5 are automated: the CI workflow runs them on GitHub after every push and
pull request (see [Continuous integration](#continuous-integration)), and the same
commands run locally before a push. Step 6 is manual.

1. Validate HTML and CSS with the Nu Html Checker in a throwaway container. List the
   files explicitly; given the repository root it also checks `.git/` and Markdown as
   HTML. `posts/` is listed only when it exists. It must report no errors or warnings:
   `--Werror` makes a warning fail the command, which otherwise exits zero on warnings.

   ```bash
   container run --rm --name personal-blog-validator -v "$PWD":/data:ro ghcr.io/validator/validator:latest vnu --Werror --also-check-css /data/index.html /data/404.html /data/style.css $(test -d posts && echo /data/posts)
   ```

2. The Nu Html Checker accepts vendor-prefixed CSS. This search must print nothing:

   ```bash
   grep -rnE --include='*.html' --include='*.css' --include='*.js' -e '-(webkit|moz|ms|o)-|BlinkMacSystemFont|text-rendering|apple-|msapplication' .
   ```

3. No file may hold an email address ([Author privacy](#author-privacy)). This search
   must print nothing:

   ```bash
   git grep -nIiE '[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]{2,}'
   ```

4. The feed must be well-formed XML:

   ```bash
   python3 -I -c "import xml.dom.minidom; xml.dom.minidom.parse('feed.atom')"
   ```

5. Plain-text files must be ASCII only ([Encoding](#encoding)). This search must print
   nothing:

   ```bash
   LC_ALL=C grep -nP '[^\x00-\x7F]' LICENSE.txt robots.txt
   ```

6. Review every changed page in light and dark mode, at 320 CSS px width, at 200% zoom,
   and by keyboard alone.

### Deployment

The repository is `eneko-codes/eneko-codes.github.io`, GitHub's reserved user-site name:
GitHub Pages publishes the root of `main` on every push, with no deploy workflow or
Pages configuration in the repository. Without the empty `.nojekyll` file at the root, Pages
would build the branch with Jekyll, a site generator with plugins that cannot be
disabled; with it, Pages treats the branch as needing no build step and deploys every
file as it is, as [Minimalism](#minimalism) requires. A push to `main` is live on the
user-site domain within about a minute.

- Changes are committed and pushed to `main` directly, without a branch or pull request.
- Everything committed is public immediately: nothing that
  [Author privacy](#author-privacy) excludes, and no drafts.

### Continuous integration

`.github/workflows/check.yml` runs checks 1 to 5 of [Checking](#checking) on GitHub after
every push to `main`, on every pull request, and on demand.

- It reports; it does not gate. Pages deploys a push on its own, so a failing run means
  the published site needs a fix, and GitHub notifies the author. The checks therefore
  also run locally before every push.
- Its commands are the ones in [Checking](#checking), word for word; a change to one is
  made in both places.
- The token is read-only (`permissions: contents: read`), and the checkout keeps no
  credentials (`persist-credentials: false`).
- Every external piece is pinned: `actions/checkout` to a full commit SHA, the Nu Html
  Checker image to a digest, the runner to `ubuntu-24.04`. Each is updated deliberately,
  after reading what changed.
- Steps run under `shell: bash`, which GitHub runs with `-eo pipefail`, so any failing
  command fails its step. A search that must print nothing fails the step when it finds
  something.
