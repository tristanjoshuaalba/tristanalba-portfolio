# tristanalba.com

Personal website of **Tristan Alba** — data scientist, systems thinker, AI technologist.

Live at [www.tristanalba.com](https://www.tristanalba.com).

## Tech stack

- [Astro](https://astro.build/) — static site generator
- [Tailwind CSS](https://tailwindcss.com/) — utility-first styling
- [MDX](https://mdxjs.com/) — content authoring for the writings, thoughts, and ships collections
- [Biome](https://biomejs.dev/) — formatting and linting
- [GitHub Pages](https://pages.github.com/) — hosting, deployed via GitHub Actions

## Development

```bash
npm install
npm run dev      # start local dev server
npm run build    # type-check (astro check) and build to dist/
npm run preview  # preview the production build
npm run check    # biome check
npm run lint     # biome lint
npm run format   # biome format --write
```

## Content

Content lives in `src/content/` as MDX, organized into collections defined in `src/content/config.ts`:

- `writing/` — long-form posts
- `thought/` — short notes
- `ship/` — shipped work, changelog style
- `whoami/` — about page content

The writings/thoughts/ships sections are currently hidden from the nav (see `menuItems` in `src/data/index.ts`) until there's content to show.

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the site and deploys it to GitHub Pages. The custom domain is pinned by `public/CNAME`. Pull requests are checked by `.github/workflows/ci.yml` (Biome + `astro check` + build).

## Analytics (optional)

[Umami](https://umami.is/) and [Microsoft Clarity](https://clarity.microsoft.com/) are supported but off by default. To enable, set the environment variables at build time:

```plaintext
UMAMI_WEBSITE_ID=your_umami_website_id
UMAMI_TRACKING_URL=your_umami_tracking_url
CLARITY_TRACKING_ID=your_clarity_tracking_id
```

If unset, no analytics scripts are emitted.

## Credits

Based on the [sanju.sh](https://github.com/Spikeysanju/sanju.sh) template by [Spikeysanju](https://github.com/Spikeysanju), used under the Apache-2.0 license (see [LICENSE](LICENSE)).
