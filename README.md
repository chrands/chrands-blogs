# Chrands' Blog

**A Chinese-language personal blog built with Astro.** Markdown and MDX articles, quick local search, and a reading-first layout based on [LogFlow Theme](https://github.com/kevynf/logflow-theme).

![LogFlow theme preview](public/screenshots/overview.png)

## What’s inside

- **Writing:** Markdown and MDX, syntax highlighting, copyable code blocks, and optional cover images.
- **Browsing:** Collections, tags, year archives, friend links, and an About page.
- **Search:** A build-time index of titles, summaries, and tags. The browser loads it on demand; article bodies are not indexed.
- **Reading and discovery:** Light and dark themes, RSS, sitemap, and optional Giscus comments.

## Run locally

Requires **Node.js 22.12+** and npm.

```bash
git clone https://github.com/chrands/chrands-blogs.git
cd chrands-blogs
npm ci
npm run dev
```

Open [localhost:4321](http://localhost:4321). Run `npx astro check` to check the project, or `npm run build` followed by `npm run preview` to preview the production output.

## Make it yours

| What to edit | Where |
| --- | --- |
| Posts and series | `src/content/blog/` · Front matter requires `title`, `description`, and `pubDate` |
| About page | [`src/content/about/index.md`](src/content/about/index.md) |
| Site title, navigation, search and integrations | [`src/consts.ts`](src/consts.ts) |
| Friend links | [`src/config/friend-links.ts`](src/config/friend-links.ts) |
| Colors, spacing and typography | [`src/styles/global.css`](src/styles/global.css) |

The contribution graph uses `GITHUB_TOKEN` or `GH_TOKEN` at build time and falls back when data is unavailable. Giscus is off by default and requires a repository with Discussions enabled.

## Deploy

Enable **GitHub Actions** as the Pages source to use the [included workflow](.github/workflows/deploy-pages.yml). For another static host, run `npm run build` and publish `dist/`; configure `SITE_URL` and `BASE_PATH` for its URL.

## Credits

Adapted from [LogFlow Theme by kevynf](https://github.com/kevynf/logflow-theme). See the [MIT license](LICENSE) for the original copyright notice.
