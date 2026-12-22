# Three Things in My Pockets

A small personal website built using Eleventy (11ty). It presents three everyday objects — a thermal cup, tablet, and earbuds — through a home page and individual detail pages.

## Stack

Eleventy, Liquid templates, Markdown, HTML, and CSS. The site is based on an Eleventy starter and uses a shared layout.

## Run locally

```bash
npm install
npx @11ty/eleventy --serve
```

Open the local URL printed by Eleventy. The detail pages are defined in `thermal.liquid`, `tablet.liquid`, and `earbuds.liquid`; the shared layout is in `_includes/layout.liquid`.
