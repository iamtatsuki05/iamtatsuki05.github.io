---
title: I Let AI Handle Almost the Entire Migration from Next.js to Astro
summary: Notes on letting Codex handle almost all of this site's migration from Next.js to Astro, from implementation through verification.
headerAlt: A screen showing code
legacyAnchors:
  'numbers': 'numbers-before-and-after'
---

## Introduction

I moved this site from Next.js to Astro.

The site only has a blog, links, a publications list, language switching, and dark mode, making it almost entirely static. Carrying Next.js App Router, static export, image optimization, and Cloudflare Pages configuration felt oversized for what the site actually does. Everything worked, yet the setup carried more machinery than it needed.

Instead of rewriting it piece by piece myself, I handed almost the entire migration to Codex as one continuous task: implementation, before-and-after measurements, testing, fixing failures, and addressing reviewer feedback. The title says I handed it off, though my actual role was specifying what must not break and seeing the work through to the end.

## What I wanted to change

Most pages on this site are fixed at build time, with no login system and almost no need to assemble pages dynamically on a server. While the UI uses React components, the browser does not need to run client-side JavaScript across the entire page at all times. Treating a static site as a static site is simply easier.

With Astro, pages live under `src/pages/**` and Astro handles the shared layout. The site outputs static HTML overall while embedding only the React components that need interactive browser behavior, such as click handling, as isolated parts. Astro calls this pattern islands, and it fit this site well.

Even so, migrating a framework requires preserving more than visual appearance. URLs, SEO, OGP metadata, sitemap, RSS, Cloudflare Pages configuration, accessibility, language switching, and the theme toggle are all easy to overlook.

## How I asked Codex

Rather than asking Codex simply to "migrate to Astro," I gave it a full set of requirements up front:

- Preserve existing appearance, URLs, SEO, accessibility, and the Cloudflare Pages deployment path
- Compare build time, output size, and Lighthouse scores before and after migration
- Pass lint, typecheck, Vitest, E2E tests, and verification in a preview environment
- Have a separate read-only reviewer inspect only the diff at the end without editing code

When delegating a migration to AI, sharing only an implementation direction is risky. Pages can render fine while the sitemap is broken, OGP meta tags are missing, or Cloudflare cache headers still point to old paths. Defining the acceptance criteria first mattered more than dictating step-by-step implementation details.

## Taking a baseline first

Before touching the migration, I had Codex measure the existing Next.js site as a baseline (a reference snapshot for comparison). It recorded `bun run build`, output size, key HTML file sizes, lint, Vitest, Playwright E2E tests, and Lighthouse results for mobile and desktop.

It was unglamorous work, yet in hindsight it may have been the most useful step. Because a migration replaces something that already works, you cannot tell without a reference point whether the new version actually improved, broke something quietly, or only appears to work by luck. Seeing build time and output size drop clearly made taking that baseline worthwhile.

## What actually changed

Next.js App Router under `src/app/**` was removed and replaced by Astro pages under `src/pages/**`. The shared layout moved to `BaseLayout.astro`, and existing React components stayed only as Astro islands where interactivity is required. I kept the UI components intact as much as possible and swapped only the boundary touching the framework.

Small local wrappers replaced `next/link`, `next/image`, and `next/navigation`. I also removed `next-themes` (used for theme switching) and `nuqs` (a library that manages URL query parameters as state), replacing them with minimal local code covering only what this site needs. RSS, sitemap, robots, metadata, OGP, and JSON-LD now generate on the Astro side, and the Cloudflare Pages workflow builds with Astro.

Each change was straightforward on its own; peeling away framework assumptions one by one mostly came down to replacements like these.

## Where it got stuck

The biggest snag was hydration, the step that attaches browser-side JavaScript to static HTML so interactive controls respond. Components that ran automatically as client components in Next.js stay inert in Astro unless given an explicit directive such as `client:load` to hydrate on page load. As a result, the first E2E test run failed outright.

Every failure was the kind of bug easy to miss with a quick visual check:

- The language switch active state was wrong on English pages
- The theme toggle stayed stuck as a placeholder
- The Publications filter did not respond
- Opening a blog detail page from an English page formatted the date in Japanese

Reading the E2E failure logs, Codex worked through each issue one by one: passing the current pathname from Astro into the Header, moving the theme provider inside the Header island, and hydrating the Publications page itself. The debugging steps matched what I would have done by hand, except the loop ran much faster as it read logs, formed a hypothesis, patched the code, and re-ran tests.

## What the reviewer caught

Once everything appeared to work, a separate read-only reviewer inspected the diff and caught several gaps. The sitemap still listed publication detail URLs that do not exist, blog articles were missing OGP metadata such as `article:published_time`, and Cloudflare headers still targeted `/_next/static/*` instead of Astro's `/_astro/*`.

All of these are easy to miss while clicking around the site, since pages render and links work even while SEO and deployment details are quietly broken.

Following the review, Codex fixed the sitemap, article metadata, cache headers, and base path handling, then opened the generated HTML directly to confirm the meta tags were actually present. When an AI reviews code it wrote itself, it can share the same blind spots; bringing in a second perspective surfaced a different class of issues.

## Numbers before and after

In the final run, every check passed:

- TypeScript
- lint
- Vitest: 42 files / 152 tests
- Chromium E2E: 50 tests
- Storybook build
- Astro build
- Visual smoke checks with Playwright

Here are the build time and output size comparisons before and after migration:

| Item | Next.js | Astro |
| --- | ---: | ---: |
| build time | 26.74s | 3.41s |
| static output | 11M | 5.5M |
| framework cache/output | `.next` 184M | `.astro` 12K |

Build time fell to one-eighth of the original, and static output shrank by half.

Lighthouse scores improved on every measured desktop route and on nearly every mobile route. The blog detail performance score dipped by one point (`72 -> 71`), while LCP (Largest Contentful Paint, how long the main page content takes to render) improved from `11040ms -> 8836ms` and TBT (Total Blocking Time, total time the page is too busy to respond to input) improved from `65ms -> 28ms`. For a personal site of this scale, that is a solid outcome.

## Closing

The main takeaway from this migration is that the wider the scope you hand to AI, the more carefully you should write the completion criteria. Asking simply to "migrate to Astro" will likely get pages rendering, yet keeping URLs, SEO, deployment config, performance, E2E tests, and review intact depends on spelling out those conditions up front.

My main job as the human was deciding what must not break, and I wrote almost no code myself. For a personal site with working builds and tests, an AI-led framework migration is practical. Without clear human criteria for what "done" means, however, it is easy to end up with a migration that only looks fine on the surface.

Next time I run a migration like this, I will add snapshot tests for SEO metadata and sitemap URLs before starting. Those were the exact gaps the reviewer caught, and I want automated checks guarding them from day one.
