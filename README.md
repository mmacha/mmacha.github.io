## Meghanath's website

Static Jekyll site for [mmacha.github.io](https://mmacha.github.io), deployed by GitHub Pages from `master`.

- `_layouts/default.html` — shared head (meta, GA4, JSON-LD), header with 3-state theme button, and footer with authorship and maintenance disclosure
- `css/site.css` — all styles for the homepage and Notes (cream paper, Newsreader serif, light/dark tokens)
- `fonts/newsreader-*.woff2` — self-hosted Newsreader (SIL OFL), latin subset
- `index.html` — homepage with two-column hero (bio + 3 latest Notes), Selected work, Research, About, Background, Investing, and Contact. Recent Notes are generated from `site.posts`.
- `notes/`, `_posts/`, `_layouts/note.html`, `_layouts/post.html` — the Notes section (publishing a note requires only adding one file under `_posts/`; sitemap, RSS feed, `llms.txt`, JSON-LD, and metadata update automatically)
- `investing.html` — personal angel investing page using the shared layout and `noindex`
- `lifestyle.html`, topic pages — older standalone pages using legacy assets
- `resources/` — papers, resume, and other PDFs

### Build locally

```bash
brew install ruby                      # once; system ruby 2.6 is too old
/opt/homebrew/opt/ruby/bin/gem install --user-install jekyll kramdown-parser-gfm webrick
export PATH="/opt/homebrew/opt/ruby/bin:$HOME/.gem/ruby/4.0.0/bin:$PATH"
jekyll build                           # or: jekyll serve
python3 -m http.server 4173 -d _site   # serve the built site
```

### Publishing a note

Add `_posts/YYYY-MM-DD-slug.md` with YAML front matter:

```yaml
---
layout: post
title: Note title
date: 2026-12-08
description: One-to-two sentence summary for meta description, OG/Twitter, and JSON-LD.
homepage_summary: Optional short thesis fallback when description is omitted.
last_modified_at: 2026-12-09 # optional
related:                     # optional; falls back to newer/older notes
  - /notes/2026/10/19/a-model-is-not-a-bidder/
citations:                   # optional; emitted in BlogPosting JSON-LD
  - name: Primary source title
    url: https://example.com/paper
---
```

The permalink (`/notes/:year/:month/:day/:title/`), canonical URL, OG/Twitter metadata, `BlogPosting` + `BreadcrumbList` JSON-LD, `sitemap.xml`, `/notes/feed.xml`, `llms.txt`, `/notes/`, and the homepage top-3 list all update automatically on build.

### Design checks

The [impeccable](https://github.com/pbakaus/impeccable) design detector is installed under `.claude/skills/impeccable` (ignored by git). To scan:

```bash
.claude/skills/impeccable/scripts/impeccable detect http://localhost:4173/
.claude/skills/impeccable/scripts/impeccable detect https://mmacha.github.io/ --viewport 390x844
```

All pages now use Liquid layouts; build with Jekyll before scanning (a plain file server on the repo root shows raw Liquid).
