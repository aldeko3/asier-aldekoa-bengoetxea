## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

## Design system

`DESIGN.md` is the source of truth for colour, typography, spacing, motion and
accessibility. Read it before touching UI and keep tokens in
`src/styles/global.css` (`@theme`) aligned with it. Never add a colour outside
the token set; check contrast against the values documented there.

## Skills

Installed under `.agents/skills/` (versioned with the project, see
`skills-lock.json`):

- `design-taste-frontend` — art direction and page-level review.
- `web-design-guidelines` — UI audit (a11y, focus, forms, motion, typography).
- `playwright-cli` — real browser checks.

## Browser checks

This machine runs macOS 12, so Playwright's own `install-browser` is not
supported. Use the Chromium 131 build installed at
`~/Library/Caches/ms-playwright/chromium-1148/chrome-mac/Chromium.app` through
`.playwright/cli.config.json` (gitignored, machine-specific). Start from
`docs/playwright-cli.config.example.json`:

```sh
mkdir -p .playwright
cp docs/playwright-cli.config.example.json .playwright/cli.config.json
```

```sh
pnpm astro dev --background
playwright-cli open http://localhost:4321
playwright-cli resize 390 844
playwright-cli screenshot --full-page --filename=shot-390.png
playwright-cli console --all
playwright-cli requests --all
```

Playwright's Chromium does not ship the H.264 codec, so the hero `.mp4` files
show a flat ground there. Check the video visually in Safari/Firefox.

Copy check (no browser needed) on the built page:

```sh
pnpm build
node .agents/skills/design-taste-frontend/scripts/copy-lint.mjs dist/index.html --kind software
```

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
