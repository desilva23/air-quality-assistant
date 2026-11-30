# Efficiency

How the app avoids repeat work for the server, the data sources, the AI provider and the browser. Limits are quoted from the code, and the browser numbers are measurements on the live site.

## Results

| Measure | Result | Where |
| --- | --- | --- |
| Lighthouse performance, desktop | **100** | Live site |
| Lighthouse performance, mobile (simulated slow 4G) | **95–99** over five runs, median 98 | Live site |
| Main client chunk after moving to Zod Mini | 91 KB → **29 KB** gzipped | `src/lib/zod.ts` |
| Page JavaScript after moving to Zod Mini | 235 KiB → **168 KiB** | Lighthouse |
| Upstream calls for one place | **1 per 10 minutes**, however many people ask about it. Places are rounded to about 1 km | `src/app/api/air/route.ts`, `roundCoordinate` in `src/lib/domain/geo.ts` |
| AI calls | **Only on a button press**, and identical requests within 10 minutes reuse the reply | `src/lib/server/ai-route.ts` |
| Runtime dependencies | **6** | `package.json` |

## Server and data sources

- **Shared cache.** Each data route caches its reply in Upstash Redis, so every server instance shares it. Without Redis, each instance keeps a bounded in-memory cache instead (500 entries for data, 200 for AI). Cache hits are marked `X-Cache: HIT`.

  | Endpoint | Cached by | For |
  | --- | --- | --- |
  | `/api/air` | Coordinates rounded to 0.01° | 10 minutes |
  | `/api/stations` | Coordinates rounded to 0.01° | 10 minutes |
  | `/api/places` | The search text | 24 hours |
  | `/api/plan`, `/api/ask` | A SHA-256 hash of the whole request | 10 minutes |

- **Parallel calls with timeouts.** The station reading (OpenAQ) and the model forecast (Open-Meteo CAMS) are requested at the same time with `Promise.allSettled`, each with a 6-second timeout. If one fails, the other still answers. Redis calls time out after 1.5 seconds, and the request is then served without the shared cache rather than refused.
- **Region.** Functions run in `bom1` (Mumbai), close to the users (`vercel.json`).

## AI

- **The right model for the job.** Plans use `openai/gpt-oss-120b` with medium reasoning effort. Questions use the smaller `openai/gpt-oss-20b` with low effort.
- **Small replies.** Replies are capped at 4,096 tokens, and the model's reasoning isn't sent back (`include_reasoning: false`).
- **Bounded waits.** Plans time out after 30 seconds and questions after 20. Only a malformed reply is retried, once. Provider errors and timeouts go straight to the built-in guidance.
- **The model doesn't do arithmetic.** Every figure is computed in `src/lib/domain`, so prompts carry facts rather than asking the model to work them out.

## Browser

- **Load what's needed, when it's needed.** Four parts load on demand with `lazy()`: the plan panel, the ask panel, the stations map (Leaflet), and the what-if and commute panels. None of them loads before there's air to show, and the plan panel loads only once a plan arrives.
- **No wasted renders.** Derived values are memoised (`useMemo`, `useCallback`, `memo`), and number inputs commit on blur rather than on every keystroke.
- **Fewer bytes.** Schemas use Zod Mini, so the browser gets only the checks it runs. English pages load three self-hosted Latin font files, and the Tamil fonts load only when Tamil is on screen.
- **Requests that can be cancelled.** A new request cancels the one in flight, and so does removing the panel that made it, so a slow old answer never overwrites a new one. The client gives up after 15 seconds for data or 35 for AI (`src/lib/client/api.ts`).

## Where to look

- `src/lib/server/stores.ts`: the Redis and in-memory caches and rate limits
- `src/lib/air/report.ts` and `src/lib/air/fetch-json.ts`: parallel upstream calls and timeouts
- `src/lib/ai/groq.ts` and `src/lib/ai/features.ts`: model choice, token cap and timeouts
- `src/components/AssistantApp.tsx`, `src/components/PlanSection.tsx`, `src/components/AskSection.tsx`, `src/components/StationsPanel.tsx`: lazy loading
