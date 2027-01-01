# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

**Run locally:**
```bash
bundle exec jekyll serve
```

**Build:**
```bash
bundle exec jekyll build
```

## Branch Workflow

- `blog` — source/working branch (make all changes here)
- `master` — production branch (deployed to GitHub Pages)

Push changes to the `blog` branch; GitHub Actions builds the site and deploys it to `master`.

The user manually commits and pushes changes with GitHub Desktop, which triggers the Jekyll rebuild on GitHub. Leave changes local for that workflow; a local site build is not required unless requested.

## Architecture

This is a Jekyll site using the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme (v4.6.0, "dirt" skin). The site acts as a hub hosting multiple independent blogs.

### Adding a New Blog

Three files must be updated together:

1. **`_config.yml`** — register the collection under `collections:`, add a `defaults:` scope for it with a permalink pattern, and add it to the `feed: collections:` list and the `pagination: collection:` list (otherwise its posts won't appear on the `/tags/` pages)
2. **`_data/blogs.yml`** — add an entry under `internal_blogs` with `name` (lowercase), `path` (the collection name), `title` (properly capitalized; used in the browser tab, top bar and tag pages), `description`, and optionally `background`, `og_image` (link preview image; also set it in the blog's `_config.yml` defaults) and `repo_url` (GitHub link; falls back to the author's GitHub profile)
3. **Create `_<blog-name>/`** — directory to hold the blog's markdown post files

The `path` in `_data/blogs.yml` must match the collection name exactly. The `name` should be **lowercase** and can be anything as long as `path` is set (without `path`, it must match the collection name, with spaces instead of hyphens). The home page (`_layouts/home.html`) auto-generates blog cards from this data file, and the autopage layout (`_layouts/autopage_collection.html`) generates the collection index pages.

### Blog Header Styling

Blog collection headers pull their background color/image from `_data/blogs.yml`:
- `background: <css-color>` — uses a CSS color value (e.g., `darkgoldenrod`)
- `background: <scss-class-name>` — references a custom header rule in `assets/css/main.scss` that matches the name in the hero's inline style (used for image headers like `apple2header`, `rankdynamicsheader`, `llmpersonalizationheader`, `musingsheader`)

The `page__hero.html` include reads `site.data.blogs.internal_blogs` to look up the blog's background via `signature: collection` set in `autopage_collection.html`.

### Musings Blog (LinkedIn Articles)

Posts in `_musings/` are short summaries of LinkedIn articles. Each sets `link:` in its front matter, so titles on list pages go straight to LinkedIn and a "Read full article" button appears at the end of the summary (don't add a text link as well; the label is `ext_link_label` in `_data/ui-text.yml`). Keep `excerpt` under 400 characters (the list-page limit for this blog, set in `_includes/archive-single.html`; other blogs use 200). Comments are off.

### Images

Remove GPS location data from photos before adding them to `assets/images/`.

### Special Characters in Titles

If a post title or filename contains non-ASCII characters (e.g., **ñ**), explicitly set the `permalink` in the post's front matter to avoid broken auto-generated URLs.

### Key Files

| File | Purpose |
|---|---|
| `_data/blogs.yml` | Blog registry (names, descriptions, header styles) |
| `_config.yml` | Jekyll config, collections, pagination, defaults |
| `_layouts/home.html` | Homepage — renders blog cards from `_data/blogs.yml` |
| `_layouts/autopage_collection.html` | Auto-generated index page for each collection |
| `_includes/page__hero.html` | Hero header — resolves blog background color/image |
| `_sass/minimal-mistakes/_components.scss` | Custom `.blog_card` / `.blog_header` styles |
| `assets/css/main.scss` | Custom header image styles and other site-specific overrides |
