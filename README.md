# SauceDemo Playwright QA framework

Existing Page Object Model and fixture-based UI scenarios for the intentionally public SauceDemo demonstration site. The included demo credentials are publicly provided for that site and must never be treated as production credentials. Do not configure this suite for a real account or service.

## Local verification

Use Node.js 24 and run `npm ci --ignore-scripts`, `npm run typecheck`, `npm run test:list`, then `npx --no-install playwright install chromium` and `npm test`. Existing tests use the public SauceDemo endpoint. External availability and browser installation are prerequisites; report blocked executions honestly. Allure results are written locally and ignored, with no automatic artifact publication. The actual existing coverage is UI-only; the previous missing API module reference was removed rather than inventing unsupported coverage.

CI runs the checked-in reproducible lock, type checks and browser tests with read-only repository permissions. It never deploys. The optional Docker image matches the pinned Playwright package and is for trusted demo tests only.
