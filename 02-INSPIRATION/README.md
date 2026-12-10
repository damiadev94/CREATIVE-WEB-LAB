# Inspiration Library

Save references with a URL, source, capture date, screenshots where useful, and a `reference.md` based on `00-SYSTEM/templates/reference-template.md`.

Prefer curated references over bulk collections. Analyze principles; do not copy designs or reuse protected assets without permission.

## Directory structure

### sources/
Discovery platforms and curated directories used to find references. Each subdirectory represents one platform:

- `sources/awwwards/` — Awwwards site-of-the-day and collection picks.
- `sources/codrops/` — Codrops articles, demos, and experiments.
- `sources/godly/` — Godly curated collection.
- `sources/land-book/` — Land-book landing page collection.
- `sources/siteinspire/` — Siteinspire curated web design showcase.

Use these directories to track interesting finds from each platform before deciding whether to document them as full references. A note or URL list is sufficient here.

### websites/
Individual websites selected for in-depth analysis and documented as references. Each entry should have its own subfolder containing a `reference.md` and screenshots.

```
02-INSPIRATION/websites/
└── studio-xyz/
    ├── reference.md   ← based on reference-template.md
    └── screenshots/
```

A website moves from a `sources/` note into `websites/` when it warrants full analysis — when it demonstrates principles, patterns, or interactions worth studying in depth.

### components/, interactions/, motion-design/, typography/, visual-styles/
Thematic collections of specific elements, independent of their source website. Useful when a component or technique is worth capturing separately from the full site.
