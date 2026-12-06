# iamtatsuki05.com

[English](README.md) | [日本語](README_JA.md)

This repository builds [iamtatsuki05.com](https://iamtatsuki05.com) with Astro, React islands (`@astrojs/react`), and Tailwind CSS (`@tailwindcss/vite`). Bun 1.4.4 runs the project scripts. Astro writes the static site to `out/`, and GitHub Actions deploys that directory to Cloudflare Pages.

## Setup

Install dependencies with Bun 1.4.4.

```shell
bun install
```

## Commands

Run these scripts from the repository root.

```shell
bun dev                                   # generate blog data and start the Astro dev server at http://localhost:3000
bun run build                             # generate blog data and images, build into out/, and write Markdown copies for AI agents
bun run start                             # serve out/ at http://localhost:3000
bun run lint                              # run biome check .
bun run vitest:run                        # run unit tests in tests/components and tests/lib
bun run e2e:run                           # run Playwright end-to-end tests in Chromium
bun run e2e:open                          # open Playwright UI mode
bun run test                              # run vitest:run and e2e:run
bun run storybook:build                   # build a static Storybook into storybook-static/
bun run translate:blogs:prompt -- --help  # print a prompt for translating blog posts with an AI agent
```

Set `STORYBOOK_DISABLE_TELEMETRY=1` to disable Storybook telemetry.

## Environment variables

All environment variables are optional. `src/lib/config/env.ts` reads these keys and fallbacks.

```shell
PUBLIC_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX  # fallback: NEXT_PUBLIC_GOOGLE_ANALYTICS_ID
SITE_URL=https://iamtatsuki05.com        # fallbacks: PUBLIC_SITE_URL, NEXT_PUBLIC_SITE_URL. Defaults to http://localhost:3000 in development and https://iamtatsuki05.com otherwise
PUBLIC_BASE_PATH=                        # fallback: NEXT_PUBLIC_BASE_PATH
INCLUDE_DRAFTS=true                      # include blog posts with draft: true
```

## Docker

Use Docker Compose to run the development server or preview a production build in a container.

```shell
docker compose up -d --build app      # start the dev server with hot reload at http://localhost:3000
docker compose up -d --build preview  # build and serve the production site at http://localhost:3001
docker compose exec app sh            # open a shell inside the app container
docker compose stop                   # stop running containers
docker compose start                  # restart stopped containers
```

## Content

Edit site content in these files and directories.

- Store Japanese blog posts in `src/content/blogs/*.md` and translations in `src/content/blog-translations/{en,zh,fr}/`.
- Store publication entries in `src/content/publications/*.md` using the `PublicationFrontmatter` schema in `src/lib/content/types.ts`. Entries with `type: paper` must set `venueType`, `region`, and `refereed` so the CV page groups papers under the right heading.
- Store education, grants, and awards in `src/data/cv.yaml`. The header comment lists the available fields.
- Store Links page entries in `src/data/links.yaml`.

## Directory structure

```text
.
├── .github/workflows   # CI, bundle size, Lighthouse, and Cloudflare Pages deploy
├── .storybook
├── e2e                 # Playwright tests
├── functions           # Cloudflare Pages Functions (serves .md when Accept requests text/markdown)
├── public
├── scripts             # build-time generators and the static server
├── src
│   ├── components
│   ├── content         # blogs, blog-translations, and publications
│   ├── data            # cv.yaml, links.yaml, and generated image metadata
│   ├── layouts
│   ├── lib
│   ├── locales         # ja, en, zh, and fr
│   ├── pages
│   ├── stories
│   └── styles
├── tests               # Vitest tests
├── astro.config.mjs
├── biome.json
├── compose.yml
├── Dockerfile
├── package.json
├── playwright.config.ts
└── vitest.config.mts
```

## Routing and feeds

Top-level pages are Home, Blog, Publications, CV, Hobbies, and Links. Root URLs serve Japanese, and locale-prefixed routes serve `ja`, `en`, `zh`, and `fr`.

The build writes `/llms.txt`, `/sitemap.xml`, `/robots.txt`, and `/rss.xml` into `out/`.

## Deployment

Merge changes into `develop`, then open a `Sync: Develop to Main` pull request to merge `develop` into `main`.

- `.github/workflows/deploy-cloudflare.yml` runs on every push to `main` and `develop`. It runs the pull request test workflow, builds the site and Storybook, and publishes `out/` to Cloudflare Pages under the pushed branch name. Cloudflare Pages serves Storybook at `/storybook`.
- On `main`, the same job verifies that [iamtatsuki05.com](https://iamtatsuki05.com) returns the Markdown `Link` header and checks the agent readiness level on [isitagentready.com](https://isitagentready.com). Cloudflare Access restricts preview deployments, so `develop` skips this check.
- `.github/workflows/deploy-github-redirect.yml` publishes a redirect-only site to [iamtatsuki05.github.io](https://iamtatsuki05.github.io) on every push to `main`. `scripts/build-github-redirect.ts` writes one page per sitemap URL that forwards to the same path on [iamtatsuki05.com](https://iamtatsuki05.com).
