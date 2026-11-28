# Repository Guidelines

## Project Structure & Module Organization

This is a small Node.js and Express application. `server.js` configures the app and mounts routes. `routes/` contains API handlers; `lib/` contains pricing, tax, inventory, orders, Khata ledger, invoice, reports, date, coupon, and JSON storage logic. `public/` contains the browser UI (`index.html`, `js/`, and `css/`). `config.js` holds shop and business settings, while `data/db.json` stores the app's data. `docs/architecture.svg` diagrams the main components. There is no test directory in the repository.

## Build, Test, and Development Commands

- `npm start` runs `node server.js`; the app listens on port 3000 unless `PORT` is set.
- `npm test` is a placeholder that exits with an error; no test suite is configured.

There is no build, lint, or formatting script in `package.json`. Do not treat a successful build or test run as available until project scripts and tests are added.

## Coding Style & Naming Conventions

Match the existing CommonJS JavaScript style: use `var`, single quotes, semicolons, and two-space indentation. Use lower-case filenames such as `pricing.js`; route modules export an Express router, and library modules expose functions through `exports`. Keep route handlers focused on request validation and orchestration; put reusable business rules in `lib/`.

## Testing Guidelines

No test framework or test files are currently present. For changes to business logic, add focused tests when introducing a test framework, especially for pricing, GST rounding, coupons, stock checks, cancellation, and Khata balances. Until then, manually verify affected flows and state any checks performed.

## Commit & Pull Request Guidelines

Recent commits use short, descriptive, lower-case summaries (for example, `customer khata credit ledger and order cancellation`). Follow that pattern and describe the change's purpose. Pull requests should explain behavior changes, list verification performed, mention data or configuration impacts, and include screenshots for visible UI changes. Link related issues when available.

## Security & Data Handling

The JSON store is rewritten as a whole by `lib/store.js`; preserve valid JSON and take care with changes that affect existing records. Keep secrets out of source control. Review `config.js` and route access controls before exposing this app beyond a trusted local environment.
