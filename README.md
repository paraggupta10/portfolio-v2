# portfolio-v2

Personal portfolio site for Parag Gupta (DevOps Engineer / Site Reliability
Engineer), built with [Astro](https://astro.build). Single-page homepage
(intro, experience, skills, projects, achievements, blog teaser, contact)
plus a full blog section backed by Astro content collections.

## Tech stack

- Astro (content collections, `@astrojs/sitemap`, `@astrojs/mdx`, `@astrojs/rss`)
- Plain scoped/global CSS — no CSS framework
- Deployed as a GitHub Pages **project site** at
  `https://paraggupta10.github.io/portfolio-v2/`

## Local development

```sh
npm install
npm run dev       # http://localhost:4321/portfolio-v2/
npm run build     # outputs to ./dist
npm run preview   # preview the production build
```

## Project structure

```text
/
├── public/                  static assets served as-is
│   ├── llms.txt              agent/LLM-friendly site summary
│   ├── robots.txt             explicitly allows GPTBot/ClaudeBot/PerplexityBot/etc.
│   ├── resume.json            JSON Resume (jsonresume.org) structured data
│   └── profile.jpg             placeholder hero photo — REPLACE with a real photo
├── src/
│   ├── content/blog/         blog posts (Markdown + frontmatter)
│   ├── content.config.ts      content collection schema
│   ├── components/            homepage section components
│   ├── layouts/BaseLayout.astro  shared <head>, SEO tags, Person JSON-LD
│   └── pages/
│       ├── index.astro        homepage (single scrolling page)
│       ├── blog/index.astro   full post listing
│       ├── blog/[slug].astro  individual post page
│       └── rss.xml.js          RSS feed
└── .github/workflows/deploy.yml  GitHub Pages deploy workflow
```

## TODO before going live

Two placeholders are wired up but intentionally left for the site owner to
fill in with real files (not fabricated by this build):

1. **`public/profile.jpg`** — currently a 1x1 placeholder pixel so the `<img>`
   tag has something valid to point at. Replace with a real, single static
   photo (no crossfade/slideshow — the hero is deliberately a single `<img>`).
2. **`public/resume.pdf`** — referenced by the "Resume" button on the
   homepage but not present in this repo. Add an actual resume PDF at that
   path.

## Deployment

GitHub Pages project-site deployment is preconfigured in
`.github/workflows/deploy.yml` using `actions/deploy-pages`. `astro.config.mjs`
sets `site: 'https://paraggupta10.github.io'` and `base: '/portfolio-v2/'` to
match. To enable it once this repo has a remote:

1. Push to a GitHub repo.
2. In the repo's Settings → Pages, set the source to "GitHub Actions".
3. Push to `main` (or run the workflow manually) to trigger a deploy.

No remote has been added and nothing has been pushed as part of this build —
this repository only has local commits.

## License

MIT — see [LICENSE](./LICENSE).
