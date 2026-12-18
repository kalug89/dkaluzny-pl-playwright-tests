# dkaluzny-pl-playwright-tests

Automated tests (E2E and HTTP) for my photography website, [dkaluzny.pl](https://dkaluzny.pl), built with Playwright and TypeScript.

## Tech stack

- [Playwright](https://playwright.dev) (`@playwright/test`)
- TypeScript
- Node.js

## Getting started

```bash
npm ci
npx playwright install
npx playwright test
```

Run a single browser:

```bash
npx playwright test --project=chromium
```

## Safety rules

The tests run against the live (production) website, so:

- tests only **read** the site, they never change anything
- no real form is ever submitted (contact, booking, voucher): requests are intercepted with `page.route`
- Google Analytics and Meta Pixel requests are blocked, so statistics and ads stay clean

## What is covered

- Home page opens and has the expected title (Chromium, Firefox, WebKit)

## Roadmap

- [x] Project setup, `baseURL`, first test
- [ ] UI tests: navigation, menu categories, cookie banner
- [ ] Page Object Model
- [ ] Fixtures: closed cookie banner (`storageState`), blocked analytics, test data file
- [ ] Forms with mocked submit (contact, booking, voucher)
- [ ] HTTP tests: status codes, `sitemap.xml`, `robots.txt`, redirects, external links
- [ ] CI: GitHub Actions on push and daily, HTML report, traces
- [ ] Mobile viewports (Pixel, iPhone), visual check, ESLint and Prettier
