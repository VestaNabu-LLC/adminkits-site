# Read this first (every Claude session in this repo)

**adminkits.monaidea.com**: Monaidea's Admin Kits, workbooks sold from their
own pages. One product today: the Permission Audit Workbook for Jira Cloud
($19, sold through a Creem payment link; Creem delivers the files).

**This site is temporary.** The owner's plan (step P3 in
`claude/plan-owner-projects.md`, in his claude.ai Project "StandAloneHarnessed")
moves Admin Kits into the platform as one of its shop categories, at the same
addresses; then this repo is retired. Until then it is written like Monaidea's
other hand-built sites.

## How it is written

The same way as `VestaNabu-LLC/atlapps-site`; its `CLAUDE.md` has the rules in
full, and they bind here:

- A page under `pages/` is content only: a `<title>`, a description, then
  `<main>…</main>`. The look, header, footer, fonts and scripts are the
  Monaidea brand's (`brand/` in `VestaNabu-LLC/monaidea`): never write them by
  hand, and never edit a finished file (any `.html` outside `pages/`,
  `style.css`, `site.js`, `contact.js`, `fonts/`, `sitemap.xml`, `robots.txt`,
  `_config.yml`).
- After any change, and after any change to the brand:
  `node ../monaidea/brand/stamp.mjs .`, commit the page and what the stamper
  wrote together, push, and check the `check` run. GitHub Pages serves `main`
  as it is: what is committed is what is live.
- Pictures sit at the paths they are published at
  (`jira-permission-audit/og.png`, `page-4.webp`).

## Rules

- The price, the refund terms (14 days) and what the buyer receives are the
  owner's decisions; a page must say what is true of the product.
- "Atlassian and Jira are trademarks of Atlassian. Not affiliated with
  Atlassian." stays in the footer (`site.json`).
- No other company on a page but the payment link: no fonts, scripts,
  analytics or embeds from elsewhere.
- Never commit secrets or personal data. Commit messages end with the
  attribution lines the session provides.
