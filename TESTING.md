# Testing

What is tested, how much, and what fails the build. Measured on 30 November 2026 with `npm run check`. Suite-by-suite detail is in [docs/TESTING.md](docs/TESTING.md).

## Results

| Measure | Result | Enforced by |
| --- | --- | --- |
| Unit and integration tests | **255 passed**, 0 failed, in 43 files | `npm run test:coverage` in CI |
| Statement coverage | **100%** (1,426 of 1,426) | Vitest threshold `100: true` |
| Branch coverage | **100%** (766 of 766) | Same threshold |
| Function coverage | **100%** (493 of 493) | Same threshold |
| Line coverage | **100%** (1,268 of 1,268) | Same threshold |
| Source files counted | All 85 in `src/`, including any no test imports | `coverage.include` in `vitest.config.mts` |
| Browser tests on the production build | **14 passed** in Chromium | `npm run test:e2e` in CI |
| axe accessibility checks | 11 in component tests and 4 in Chromium, **0 violations** | Both suites |
| Real network calls in tests | **None** | Every data source and the model are stubbed at `fetch` |

## What each layer proves

| Layer | Folder | Tests | Examples |
| --- | --- | --- | --- |
| Domain rules | `tests/domain` | 76 | Every CPCB band edge for PM2.5 and PM10, the cleanest hour and window, all eight impact facts in English and Tamil, CO₂ and petrol cost for every way to commute |
| Air data | `tests/air` | 26 | Nearest fresh station, implausible readings such as -999 dropped, falling back to the model with the reason, both sources down |
| AI | `tests/ai` | 39 | Strict schema, one retry for a malformed reply and none for provider errors, citing only computed facts, prompt snapshot, fencing of user text, built-in fallbacks |
| Server | `tests/server` | 36 | 403, 413, 415, 400 and 429 with `Retry-After`, cache hits, Redis and in-memory stores, CSP, settings |
| API routes and shell | `tests/app` | 8 | Health without secrets, air and stations for rounded coordinates, place search, built-in plan and answer with AI off, the page's language and error screen |
| Browser client | `tests/client` | 15 | Reply validation, timeouts, cancellation, saved settings, device location |
| UI | `tests/ui` | 41 | Sample household to plan to answer, search, retry, form edits, language switch, map, what-if slider, commute table, axe on every panel |
| Wording | `tests/i18n` | 5 | Every English message has a Tamil twin |
| Project rules | `tests/quality` | 9 | No `any`, `@ts-ignore` or `eslint-disable`, no HTML injection, no secrets, files under 250 lines, settings read in one module |
| Browser, end to end | `e2e/` | 14 | Two households get different plans, the whole journey in Tamil, persistence across reload, a fresh CSP nonce per page, injected markup blocked, security headers, axe in light and dark, no sideways scroll at 320 px |

## How the tests are written

- **Behaviour, not implementation.** UI tests find elements by role, label or text, the way a user or screen reader does (152 such queries, no test IDs).
- **Stub at the edge.** Only `fetch` is stubbed (`tests/support/fetch.ts`), so the real parsing, validation and fallbacks run in every test.
- **Fixed fixtures.** Shared readings, forecasts and households are in `tests/support/fixtures.ts`, so results don't depend on today's air.
- **Tests outside `src/`.** The hygiene test fails if a test file appears in `src/`.

## Running

```bash
npm run check                 # format, lint, Knip, typecheck, then the 255 tests with coverage
npx playwright install chromium
npm run test:e2e              # production build, then the 14 browser tests
```
