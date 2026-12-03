# Haandol Blog Project Guide

This file acts as a living wiki for the repository.
Use it to quickly understand the project layout, common tasks and key documentation.

## Overview

Haandol is a Korean tech blog built on Jekyll and hosted via GitHub Pages.
Topics include AI/ML, AWS, software engineering, startup/lean startup, and more.

- **Site URL**: https://haandol.github.io
- **Author**: DongGyun Lee (haandol)
- **Theme**: Custom (token-based; see DESIGN.md). Light/dark toggle.

## Repository Structure

### Core Directories

- **`_posts/`** – Blog posts (Markdown)
  - Filename convention: `YYYY-MM-DD-slug-title.md`
  - Must include front matter (layout, title, excerpt, author, email, tags, publish)
- **`_drafts/`** – Work-in-progress drafts (pre-publish)
- **`_layouts/`** – HTML layout templates
  - `default.html` – Base layout (Google Analytics, sidebar)
  - `post.html` – Post layout (tags, date, related posts)
  - `page.html` – Generic page layout
- **`_includes/`** – Reusable HTML components
  - `head.html` – HTML head tag
  - `sidebar.html` – Sidebar navigation
  - `outline.html` – Per-post table of contents (built from the rendered DOM)
  - `post-nav.html` – Previous/next post links (skips `publish: false` posts)
  - `keys.html` – Keyboard layer: shortcut catalog, `Cmd/Ctrl+K` palette, `?` help
  - `comments.html` – Comment system
- **`public/css/`** – Stylesheets. Every value comes from `tokens.css`; see
  [DESIGN.md](./DESIGN.md) for the design system and its rationale.
  - `tokens.css` – Single source of truth for color/type/space (light + dark sets)
  - `base.css` – Document defaults and body typography
  - `layout.css` – Sidebar shell, content column, toggle states
  - `components.scss` – Post list, post header, tags, pagination, post nav, related posts
  - `keys.css` – Keyboard overlays (nav palette, shortcut help) and keycaps
  - `syntax.css` – Code highlighting (light + dark sets)
- **`assets/img/`** – Image assets
  - Directory convention: `assets/img/YYYY/MMDD/` (e.g., `assets/img/2026/0205/`)
  - Older posts may use `assets/img/YYYYMMDD/` format
- **`_site/`** – Jekyll build output (should not be tracked by git)

### Configuration Files

- **`_config.yml`** – Jekyll site configuration
- **`Gemfile`** – Ruby dependencies (github-pages, jekyll-sitemap, jekyll-feed, jekyll-paginate)
- **`about.md`** – About page

## Development Commands

### Local Server

```bash
bundle install
bundle exec jekyll serve --watch
```

### Post Lint

Deterministic checks that need no judgment (no em dashes or trailing question marks in titles, TL;DR bullet cap, Mermaid `{% raw %}` wrapping,
fence balance, internal link form, footnote refs vs definitions, front matter, image existence):

```bash
.agents/scripts/post-lint.sh                       # all posts and drafts
.agents/scripts/post-lint.sh _posts/2026-07-25-*.md   # one file
```

A `PostToolUse` hook (`.claude/settings.json`) runs this automatically on every
`_posts/`/`_drafts/` edit, so these rules cannot silently drift. When you change a rule
below, change the script too — the prose and the check must agree.

### Serve with Drafts

```bash
bundle exec jekyll serve --watch --drafts
```

## Technology Stack

- **Static Site Generator**: Jekyll (GitHub Pages)
- **Theme**: Custom (token-based; see DESIGN.md). Light/dark toggle.
- **Markdown Engine**: kramdown
- **Syntax Highlighter**: rouge
- **Plugins**: jekyll-sitemap, jekyll-feed, jekyll-paginate
- **Language**: HTML (ko-kr), Markdown, CSS/SCSS, Liquid

## Blog Post Conventions

For drafting, revising, or reviewing blog posts, use the project skill at
`.agents/skills/haandol-blog-writing/SKILL.md`. It contains the editorial
workflow for logical structure, personal-opinion tone, terminology, diagrams,
citations, and validation.

Before editing blog copy, read its saved intent in `.agents/writing-intents/` and
state the whole article's intent to the user, followed by the scope of this edit.
Do this for every revision request and review-fix pass, including small changes
and steering during an active turn. Follow the writing skill's intent-first procedure; do not replace
the article's purpose with the latest local editing request.

After every blog draft, prose revision, or translation, run
`.agents/skills/haandol-blog-review/SKILL.md` before reporting completion.
This applies to `_posts/`, `_drafts/`, `_en/`, and blog copy composed in the
conversation. Apply the
[newcomer reading checks](.agents/skills/haandol-blog-review/SKILL.md#read-the-opening-example-names-and-diagrams-as-a-newcomer)
to the reason for writing, the example system's introduction, first-use
terminology, and diagram coverage. Use the review skill's six axes: sentence
naturalness, flow, theme and composition, grounded explanation, AI slop, and
author voice.
Let the LLM judge details in context and ground style comparisons in older
author posts and current preferences. Classify concrete findings separately
as High, Medium, or Low. List findings, apply
supported fixes within the requested scope without another approval, and
re-review the whole result until High and Medium findings are both zero, using
the review skill's severity criteria. Do not stop at a fixed number of rounds
or mark unresolved findings as passed. Low findings alone do not block
completion; a real blocker must be reported with the remaining finding and
needed input. Explicit review-only requests remain report-only.
Keep this editorial review separate from `post-lint.sh`: a passing lint or zero
search matches does not establish that the writing passed review.

For drafting, revising, or reviewing LinkedIn posts based on a blog article or
firsthand engineering experience, use
`.agents/skills/haandol-linkedin-writing/SKILL.md`. It keeps the anecdote as a
short hook, states the insight without relying on link clicks, and places an
optional URL alone on the final line.

### Front Matter Format

```yaml
---
layout: post
title: "Post title in Korean"
excerpt: English excerpt for the post
author: haandol
email: ldg55d@gmail.com
tags: tag1 tag2 tag3
publish: true
---
```

### Title

- Consider SEO whenever choosing a Korean or English post title. Use familiar search terms to state the article's subject, finding, or concrete outcome as a noun phrase or a statement. Do not frame the title as a question, even without a question mark. Introduce author-coined acronyms in the body.
- **Do NOT end titles with the declarative "~이다" copula style.** Older posts avoided it; keep titles noun- or gerund-ending (e.g. "...하기", "...과정", "...정리") or a short phrase.
- Keep Korean and English titles concise and do not use em dashes (`—`). Put supporting detail in the excerpt or body instead of adding a long subtitle.
- In a walkthrough, include a product or project name in the title when readers would search for that specific product. Introduce an illustrative project in the article.

### Post Structure Pattern

1. **TL;DR** – Key takeaways as **short, single-clause** bullets. Prefer several short bullets over one long sentence; do not pack multiple ideas into one bullet. **Cap at 3 bullets max** — force the post down to its essential points. Enforced by `post-lint.sh`.
2. **시작하며 (Introduction)** – Background and personal experience leading to the topic
3. **Body sections** – Numbered sections (`## 1. Title`, `## 2. Title`); a `## 0.` 출발점/기준점 section is fine when you need to set up a framing before step 1
4. **마치며 (Conclusion)** – Wrap-up with personal opinion
5. **Footnotes** – Reference links using `[^1]` format; cross-link your own related posts liberally

### Internal Post Links

This site has **no `permalink` setting** in `_config.yml`, so Jekyll's default `date` permalink applies and every post URL ends in `.html`:

```
/YYYY/MM/DD/slug.html      ← correct, resolves 200
/YYYY/MM/DD/slug/          ← WRONG, returns 404
```

Always link internal posts with the trailing `.html`. The directory-with-slash form looks natural but 404s, and the failure is invisible locally because the site is normally not built before publishing.

Verify every internal link before finishing:

```bash
# must print 0 — any hit is a broken link
rg -oN --no-filename '\]\((/en)?/20[0-9]{2}/[0-9]{2}/[0-9]{2}/[a-z0-9-]+/\)' _posts/*.md _en/*.md | wc -l
```

Do not "fix" this by adding a `permalink` to `_config.yml`: 123 URLs are already indexed in `sitemap.xml` and the atom feed in `.html` form, and changing the permalink would break all of them.

### Korean and English Versions

- After completing or revising Korean blog copy, always create or update the full English version in the same task and review both before completion. Do not wait for a separate translation request. Explicit language restrictions and review-only requests take precedence.
- Validate the completed Korean file with `.agents/scripts/post-lint.sh --require-english <Korean-file>` and lint its English counterpart. This requirement applies to the current task, not a retroactive translation of every legacy post.
- Korean originals remain in `_posts/` at the existing `/YYYY/MM/DD/slug.html` URL.
- English translations live in `_en/` and use `/en/YYYY/MM/DD/slug.html`.
- Draft counterparts in `_en/` set both `publish: false` and `published: false` so the output collection does not expose them. Set both to true when publication is authorized. Translation alone does not authorize a commit, push, or deployment.
- A translated Korean post sets `lang: ko`, `translation_key`, and `english_url`.
- Its English counterpart sets the same `translation_key`, plus `lang: en`,
  `korean_url`, an explicit `date`, `last_modified_at`, and an explicit
  `/en/...html` `permalink`.
- English `date` preserves the Korean article's original publication date.
  `last_modified_at` records when the English URL was actually published or
  materially revised, using `YYYY-MM-DD HH:MM:SS +0900`. This is required because
  `jekyll-sitemap` otherwise emits the backdated `date` as `<lastmod>`.
- For Korean posts, add or update `last_modified_at` only after a meaningful
  content revision. Do not bump it for formatting-only or repository-wide
  mechanical edits.
- Home, sidebar, and keyboard navigation show English first when a translation
  exists. If it does not, they fall back to the Korean post.
- Translate text embedded in diagrams as well as prose. English image variants
  use the `-en` suffix before the extension.
- Keep Korean URLs stable for existing links and LinkedIn. Use the `/en/` URL
  when sharing the English version.

### Writing Style

- Written in Korean; technical terms remain in English
- Essay style with personal experience and opinions
- Omit obvious commentary and excessive elaboration. When `예를 들어` or a conditional already makes an example clear, do not add a sentence explaining that it is an example. Avoid repeated summaries and caveats; retain context and conditions that affect meaning.
- **Short paragraphs** — often one or two sentences per paragraph, separated by blank lines, rather than dense blocks. This is the current cadence; match it.
- Explanations use analogies and real-world examples
- **Bold** for key messages
- Code blocks and images used where appropriate
- Ground abstract steps in **real project examples** (e.g. EncBird/PixelBank actual AGENTS.md, hooks, skills) rather than staying purely conceptual

### Diagrams

- The site supports **Mermaid** (loaded in `_includes/head.html`). Prefer Mermaid over ASCII art for any diagram (flows, trees, relationships).
- Wrap every Mermaid block in `{% raw %}` / `{% endraw %}` so Liquid does not choke on `{{ }}`-like syntax. Strictly it only *breaks* when the diagram contains brace syntax, but wrap unconditionally — it is one rule instead of a judgment call, and `post-lint.sh` enforces it:

````markdown
{% raw %}
```mermaid
flowchart LR
    A["..."] --> B["..."]
```
{% endraw %}
````

- Keep genuine code/config (shell, JSON, YAML) as normal fenced code blocks — only convert ASCII *diagrams* to Mermaid.

### Image Insertion

```markdown
![description](/assets/img/YYYY/MMDD/filename.png)
```

## Agent-specific Instructions

### Keyboard Shortcuts

The site is fully keyboard-navigable. `_includes/keys.html` holds both the key handlers
and the `?` cheat-sheet table — **they live in one file on purpose**, so a key change
cannot silently skip the table. Rationale and the full key list are in
[DESIGN.md](./DESIGN.md#키보드-단축키).

When touching this file, keep two invariants:

- **Single-key shortcuts must stay guarded.** They are one character, so they are
  suppressed while an `input`/`textarea`/`select`/`contenteditable`/`iframe` has focus.
  Drop the guard and readers cannot type `s` into the comment box.
- **Never pick a button with `offsetParent`.** It is wrong in both directions here —
  `position: fixed` buttons read as hidden while visible, and the mobile sidebar reads
  as visible while translated off-screen. Use `getBoundingClientRect()`.

### Safe to Modify

- Post files in `_posts/`
- Draft files in `_drafts/`
- `about.md`
- `README.md`

### Approach with Caution

- `_config.yml` – Affects entire site configuration
- `_layouts/` – Affects all page rendering
- `_includes/` – Reusable components, site-wide impact
- `public/css/` – Affects entire site styling
- `Gemfile` – Build dependency changes

### Key Patterns to Follow

- Post filenames must follow `YYYY-MM-DD-slug.md` format
- All required front matter fields must be present
- Images go under `assets/img/YYYY/MMDD/`
- `excerpt` field is written in English
- Tags are space-separated (not comma-separated)
- Match tone and structure of existing posts for consistency
