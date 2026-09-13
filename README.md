# SajtStudio marketing and demo website

A Next.js marketing website with landing pages and demo entry points for the website-building product. This repository owns the marketing and demo presentation; the website generator has its own repository.

## Start here

- [`docs/README.md`](docs/README.md): documentation index.
- [`docs/SITE_STRUCTURE.md`](docs/SITE_STRUCTURE.md): site structure.
- [`docs/CONTENT_CMS.md`](docs/CONTENT_CMS.md): content workflow.
- [`sajtmaskin-briefing.txt`](sajtmaskin-briefing.txt): integration briefing, including proposed audit and token handoffs. Planned behavior in that briefing is not a verification of deployed functionality.

## Local development

Use the Node.js and npm versions recorded in `package.json`. Run `npm ci`, then `npm run dev`; the development server uses port **1337**. Build with `npm run build`.

Keep the marketing site separate from the generation engine so each repository has a clear responsibility.
