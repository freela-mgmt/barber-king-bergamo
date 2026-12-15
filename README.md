# Barber King Bergamo — independent preview

Italian T0 static website and documentation. Public preview: https://freela-mgmt.github.io/barber-king-bergamo/ . Source repository is public under freela-mgmt. Not commissioned or endorsed by the establishment. Existing official booking apps and direct published contact links are preserved; no form, payment or simulated booking is submitted.

## Build and architecture

`pnpm install --frozen-lockfile`, `pnpm changelog`, `pnpm build`, then `node scripts/assemble-pages.mjs`. Serve the assembled artifact under `/barber-king-bergamo`. Web and docs use build-time JSON CMS adapters, CmsPort/ContentFactory/ConfigManager, Zod schemas and separate Tailwind theme/design-system packages. Shift keys: infra.config.provider=json and infra.cms.provider=json; unknown providers fail explicitly. Native DOM/CSS/RAF supplies reference motion without an external animation SDK.

## Content and media

Primary public Instagram/app-store facts, one actual Bergamo address, ordinary hours and dated holiday announcement. No invented prices, team, credentials or reviews. App support email has a limited support scope. Pexels assets are illustrative; generated room is an illustration, not a photograph of the establishment. Own files remain research-only; relevant original videos are embedded through Instagram. Original reference media is excluded. Details and source links appear in the CMS/documentation and local research outside this repository.

## Verification and limits

Required build/export, desktop/mobile visual/function/media/motion/fidelity review and published mobile Lighthouse. No automated test suites, lint, coverage or Storybook enabled. No Firebase. Preview intentionally noindex. Instagram embeds depend on third-party availability; original-post links remain accessible. Current prices/holiday availability require establishment confirmation.
