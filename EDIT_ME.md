# Editing this website

This is a static React site built for GitHub Pages (or any static host).

## To change content
- **Most-used content** (gallery items, contact info, footer credit name):
  edit `src/data/content.ts`.
- **English/Hindi translations** (hero text, About, Why JSA cards, Features,
  CTA, header/footer labels): edit `src/lib/i18n.tsx`.
- **The 10 curriculum levels** (subtitles, descriptions, course portions,
  register/whatsapp links): edit `src/data/curriculum.ts`.

## To rebuild after editing
```bash
npm install   # only the first time
npm run build
```

The fresh static site appears in the `dist/` folder.
Upload the **contents of `dist/`** to GitHub Pages.

## Notes about GitHub Pages
- This build uses **HashRouter** so URLs look like `your-site.github.io/#/about`.
  This is required for GitHub Pages — it has no server, so paths like `/about`
  would 404 on refresh. Hash routing dodges that entirely.
- `vite.config.ts` uses `base: "./"` so the site works under any subpath
  (e.g. `username.github.io/repo-name/`).
