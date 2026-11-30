# Code quality

How this repository keeps its code readable, small and safe to change. Every number here was measured on 30 November 2026, and every limit is enforced: CI fails when one is broken.

## Results

| Measure | Result | Limit, and what enforces it |
| --- | --- | --- |
| Lint findings | **0** | 397 rules: typescript-eslint `strictTypeChecked` and `stylisticTypeChecked`, SonarJS `recommended` (SonarQube's JavaScript and TypeScript rules) and Next.js Core Web Vitals. `npm run lint` in CI |
| Type errors | **0** | `strict`, plus `noUncheckedIndexedAccess`, `noImplicitReturns`, `noImplicitOverride`, `noUnusedLocals`, `noUnusedParameters` and `noFallthroughCasesInSwitch`. `npm run typecheck` in CI |
| Type assertions in `src/` | **0** (only `as const`) | `consistent-type-assertions: never`. Outside data is parsed with Zod instead |
| `any`, `@ts-ignore`, `eslint-disable` | **0** | Lint, and `tests/quality/hygiene.test.ts` |
| Unused files, exports and dependencies | **0** | Knip in CI |
| Formatting differences | **0** | Prettier at 100 columns. `npm run format:check` in CI |
| Source files | 85 files, 6,036 lines | |
| Largest file | 219 lines (`src/lib/i18n/messages.ts`) | 250 lines: `max-lines`, and the hygiene test |
| Function length | 325 functions, median 6 lines | |
| Longest function | 75 lines (`AssistantApp`, the page layout) | 80 lines: `max-lines-per-function` |
| Cyclomatic complexity | Median 3, highest 10 | 10: `complexity` |
| Nesting depth, parameters, nested callbacks | At most 3, 4 and 3 | `max-depth`, `max-params`, `max-nested-callbacks` |
| Runtime dependencies | 6 | `leaflet`, `next`, `react`, `react-dom`, `server-only`, `zod` |
| Test coverage | 100% of statements, branches, functions and lines | Vitest thresholds in CI. See [TESTING.md](TESTING.md) |

To re-measure function length and complexity, set both limits to 1 and read the sizes ESLint reports:

```bash
npx eslint src --rule '{"max-lines-per-function":["error",{"max":1,"skipBlankLines":true,"skipComments":true}],"complexity":["error",1]}'
```

## Structure

Each folder has one job, and dependencies point one way.

| Folder | Job | May import |
| --- | --- | --- |
| `src/lib/domain` | Pure rules: India's AQI, forecast windows, exposure, emissions, the eight impact facts | Itself, the wording in `src/lib/i18n`, and Zod. No React, no `fetch`, no server code |
| `src/lib/air` | Server: OpenAQ stations, Open-Meteo forecast and geocoding, the air report with its fallback | Domain, settings |
| `src/lib/ai` | Shared contracts, prompts, the Groq client, built-in fallbacks | Domain, wording, settings |
| `src/lib/server` | Route factories, request guards, Redis or memory stores, CSP, settings | Contracts and error codes only |
| `src/lib/client` | The typed browser client: one function per endpoint, timeouts, cancellation, replies validated | Contracts, error codes, domain types, wording |
| `src/components` | UI only | Client, domain, wording and contracts. Never server modules |
| `src/app` | The page, the layout, and one thin route file per endpoint | Route factories, air, AI |

The 12 server modules are marked `server-only`, so importing one into browser code fails the build.

## Practices

- **One contract per endpoint.** Each request and reply is a Zod schema in `src/lib/ai/contracts.ts` or `src/lib/air/contracts.ts`. The server and the browser both validate against it.
- **Typed errors.** Routes return codes from `src/lib/api-errors.ts`, never free text, and the browser maps each code to a message.
- **One route factory per kind of endpoint.** `aiRoute` and `dataRoute` apply the same guards, rate limit and cache to every endpoint, so each route file is a few lines.
- **Settings in one place.** `src/lib/server/config.ts` is the only module that reads the environment, and a blank value means unset. The hygiene test enforces this.
- **Typed wording.** The Tamil message set is typed as the English one's `Messages`, so a missing key fails type checking.
- **Comments say why.** There are 227 doc comments in `src/`, on exported functions, components and the rules they encode.

## Where to look

- `eslint.config.mjs`, `tsconfig.json`, `.prettierrc.json`, and the `check` script in `package.json`
- `tests/quality/hygiene.test.ts`: the project's rules as tests
- `src/lib/server/ai-route.ts` and `src/lib/server/data-route.ts`: the route factories
- `src/lib/client/api.ts`: the typed browser client
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): how a request flows through the layers
