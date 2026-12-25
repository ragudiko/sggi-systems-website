# sggi-systems-website

The SGGI Systems company website: one page built with [Astro](https://docs.astro.build).

## Structure

```text
public/                 served as is: favicon, og-image.png (link previews), robots.txt
src/pages/index.astro   the page: content at the top, styles at the bottom
src/pages/sitemap.xml.ts  /sitemap.xml, built from `site` in astro.config.mjs
astro.config.mjs        `site`: the public address (canonical URL, link previews, sitemap)
```

## Commands

Run from the project root (Node 22 or later):

| Command           | Action                                        |
| :---------------- | :-------------------------------------------- |
| `npm install`     | Install dependencies                          |
| `npm run dev`     | Local dev server at `http://localhost:4321`   |
| `npm run build`   | Build the site to `./dist/`                   |
| `npm run preview` | Serve the built site locally before deploying |

## Before launch

- `site` in `astro.config.mjs` and the sitemap line in `public/robots.txt` must name the real address.
- `public/og-image.png` (1200×630) is the picture LinkedIn, WhatsApp and others show for a shared link.
