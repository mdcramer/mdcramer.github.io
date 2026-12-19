# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About This Collection

The `_rank-dynamics` collection is an archive of blog posts from Surf Canyon, a search personalization startup. Posts cover product announcements, press coverage, academic research citations, tutorials, and technical essays — primarily from 2007–2011.

See the root `CLAUDE.md` for build commands, branch workflow, and site-wide architecture.

## Front Matter Convention

Every post uses this structure:

```yaml
---
title: "Post Title Here"
date: "YYYY-MM-DD"
tags: [tag-one, tag-two]
---
```

Tags use the compact inline YAML list form, the same across all blogs. If a title contains non-ASCII characters, add an explicit `permalink` field (see root CLAUDE.md).

## Established Tags

Tags are shared across all blogs on the site (each tag has one page at `/tags/<tag>/`). Every Rank Dynamics post gets at least one post-type tag, plus any topic tags that apply. `tag-proposals.csv` in the repo root records the tagging decisions and notes from December 2026.

| Tag | Used for |
|---|---|
| `release` | Product releases and new features (vX.X.X posts, feature and product launches) |
| `announcement` | Company news that isn't a release (funding, awards, hires, office moves) |
| `press-release` | Our own official press releases |
| `press` | Media coverage: news stories, interviews, mentions |
| `reviews` | Opinions of the product from users or reviewers (a press review gets both `press` and `reviews`) |
| `research` | Papers, citations, A/B tests, academic work |
| `events` | Talks, panels, conferences, webinars, demos |
| `commentary` | Essays and opinion pieces on search |
| `tutorial` | How-tos and code |
| `partnership` | Work with another organization where someone on their side actually did something (not unilateral API use or compatibility) |
| `machine-learning` | Posts about the technology itself (shared with other blogs) |
| `personalization` | Topic tag (shared with the LLM Personalization blog) |
| `fun` | Posts whose content is playful, not just a playful headline |
