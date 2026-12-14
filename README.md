# Personal website — Astro + GitHub Pages

A small static site: CV, publications list, and a Markdown blog.
Built with [Astro](https://astro.build), hosted free on [GitHub Pages](https://pages.github.com/).

The header, footer, and page chrome live in one shared layout (`src/layouts/BaseLayout.astro`), so nothing is duplicated across pages.

## Run it locally

```bash
npm install
npm run dev
```

then open <http://localhost:4321>.

## Where to edit what

| What               | File                            |
| ------------------ | ------------------------------- |
| Your name & links  | `src/site.ts`                   |
| Home page text     | `src/pages/index.astro`         |
| CV                 | `src/pages/cv.astro`            |
| Papers             | `src/data/publications.yaml`    |
| Blog posts         | `src/content/blog/*.md`         |
| Shared look & feel | `src/layouts/BaseLayout.astro`  |

## Publish to GitHub Pages

1. Check `astro.config.mjs`:
   - Repo named `<username>.github.io` → leave `base` commented out.
   - Any other repo name → uncomment `base: '/<repo-name>/'`.
2. Create the repo and push:

   ```bash
   git add .
   git commit -m "Publish my site"
   gh repo create <repo-name> --public --source=. --push
   ```

3. On GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

From then on, every push to `main` rebuilds and redeploys the site automatically.

## Day-to-day

- **New blog post** — add `src/content/blog/my-post.md` with frontmatter like:

  ```markdown
  ---
  title: "My post title"
  description: "Optional summary shown in post listings."
  pubDate: 2026-12-14
  draft: false
  image: "../../assets/my-thumbnail.jpg"
  ---
  ```

  `title` and `pubDate` are required. `description` is optional. `draft: true`
  hides the post from the home page, blog index, and RSS feed and prevents its
  page from being generated (the default is `false`). `image` is optional; when
  set, it is shown as a thumbnail on the home page's Recent posts list. Image
  paths are relative to the Markdown file, so an image at
  `src/assets/my-thumbnail.jpg` uses `../../assets/my-thumbnail.jpg`, or place
  it beside the post and use `./my-thumbnail.jpg`. Astro optimizes the image
  automatically. The post URL is just the file name. Then `git push`.
- **New paper** — append an entry to `src/data/publications.yaml`.
- **CV PDF** — drop `cv.pdf` into `public/`; the download button on the CV page picks it up.
