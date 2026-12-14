# AGENTS.md

## Project and commands

- Small static Astro 7 personal site deployed to GitHub Pages via `.github/workflows/deploy.yml` on pushes to `main`. Uses npm with `package-lock.json`.
- There are no test, lint, or typecheck scripts. Verify changes with `npm run build`.
- `npm run dev` serves locally at `http://localhost:4321`; `npm run preview` serves the built site; `npm run build` writes `dist/`.
- Do not edit `dist/` or `.astro/`; both are generated and gitignored.

## URLs and assets

- `astro.config.mjs` sets `site: https://ldgaetano.github.io` with `base` commented out. If `base` is enabled for a project repo, route internal links and public asset URLs through `withBase()` from `src/site.ts`; do not hardcode root-relative paths.
- Static assets belong in `public/` and are referenced as `withBase('file.ext')` (e.g. `favicon.svg`, `cv.pdf`). Processed images belong in `src/assets/` and are imported and rendered with `<Image>` from `astro:assets` (sharp is installed).

## Content and data

- Blog posts are Markdown files in `src/content/blog/`; the filename becomes the post URL. Schema is in `src/content.config.ts`: required `title` and `pubDate`; optional `description` and `image`; `draft` defaults to `false`.
- Draft filtering is duplicated in four files: `src/pages/index.astro`, `src/pages/blog/index.astro`, `src/pages/blog/[...slug].astro` (`getStaticPaths`), and `src/pages/rss.xml.ts`. Keep all four filtering drafts when changing visibility, or posts leak via listings, direct routes, or RSS.
- Blog `image` frontmatter uses Astro's `image()` schema helper; paths are relative to the Markdown file (e.g. `../../assets/foo.jpg`). These images render as thumbnails in the home page's Recent posts list.
- The home page hides Recent posts when there are no published posts and shows `public/blog-placeholder.jpeg` instead; the blog index shows the same placeholder when empty. The home portrait is imported from `src/assets/generic_face_pic.jpg`.
- Publications live in `src/data/publications.yaml` (loaded by `@rollup/plugin-yaml` configured in `astro.config.mjs`). CV data arrays live inline in `src/pages/cv.astro`.
- Site title, description, email, GitHub, and Google Scholar URLs are centralized in `src/site.ts`; update them there rather than duplicating values in pages/components.

## Styling and layout

- Shared layout, global CSS variables, and dark-mode colors live in `src/layouts/BaseLayout.astro`; header and footer live in `src/components/`. Page-specific styles are scoped in each `.astro` page.
