# Security

## Reporting a vulnerability

Please report security problems privately rather than in a public issue: use **Report a vulnerability** on this repository's **Security** tab. Include what you found, how to reproduce it, and what an attacker could do with it.

## Supported versions

Fixes go to `main`, which is what the live app (https://air-quality-assistant-three.vercel.app) runs. Older commits aren't patched.

## Results

Measured on 30 November 2026.

| Check | Result | What enforces it |
| --- | --- | --- |
| Vulnerable runtime dependencies (`npm audit --omit=dev`) | **0** | CI fails on any high-severity finding |
| CodeQL alerts | **0** | CodeQL scans every push (`.github/workflows/codeql.yml`) |
| Secrets in the repository or in browser code | **0** | `tests/quality/hygiene.test.ts` scans for key patterns and server-only variable names |
| HTML injection sinks (`dangerouslySetInnerHTML`, `innerHTML`, `eval`, `new Function`) | **0** | Hygiene test |
| User text in logs | **None** | Hygiene test: the browser never logs, and the server logs only errors. `tests/server/ai-route.test.ts` checks that failures log only the provider status or error name |

## How the app is protected

| Threat | Control | Tested in |
| --- | --- | --- |
| Leaked API keys | Groq, OpenAQ and Upstash keys are read only in `src/lib/server/config.ts`. The 12 server modules are marked `server-only`, so browser code can't import them. The browser talks only to this app (`connect-src 'self'`) | `tests/quality/hygiene.test.ts`, `tests/server/config.test.ts` |
| Cross-site requests | Every API route refuses another origin with 403 | `tests/server/request.test.ts`, `tests/server/ai-route.test.ts`, `e2e/quality.spec.ts` |
| Abuse and cost | Rate limits per client: 10 AI requests and 30 data requests a minute, shared across instances through Upstash Redis, with 429 and `Retry-After`. The AI runs only when a user presses a button | `tests/server/request.test.ts`, `tests/server/stores.test.ts` |
| Oversized or malformed input | Wrong content type gets 415. Bodies are capped at 32,000 bytes while they are read, so a lying `Content-Length` doesn't help (413). Every input is validated with a Zod schema with length limits (400) | `tests/server/ai-route.test.ts`, `tests/server/data-route.test.ts` |
| Leaking internals | Errors leave the server as codes from `src/lib/api-errors.ts`, never as messages or stack traces | `tests/server/ai-route.test.ts`, `tests/client/api.test.tsx` |
| Script injection | A Content-Security-Policy with a fresh nonce per request and `strict-dynamic` (`src/proxy.ts`). No `unsafe-inline` or `unsafe-eval` for scripts, and Zod runs without eval (`jitless`) | `tests/server/csp-proxy.test.ts`, `e2e/quality.spec.ts` (injected markup doesn't run) |
| Clickjacking, sniffing, referrer leaks | HSTS, `X-Frame-Options: DENY`, `nosniff`, `strict-origin-when-cross-origin`, and a Permissions-Policy that allows only this site's own location request (`next.config.ts`) | `e2e/quality.spec.ts` checks pages and API responses |
| Prompt injection | Text people type goes through `fence()` in `src/lib/ai/prompts.ts`, which wraps it in a data tag and strips `<` and `>`. Replies must match a strict schema, and may cite only impact facts the server computed | `tests/ai/prompts.test.ts`, `tests/ai/contracts.test.ts` |
| Personal data | No accounts. The household profile stays in the browser's localStorage and is sent only with a plan or question request. It is never logged, and the server keeps no copy: AI replies are cached for 10 minutes under a SHA-256 hash of the request, not the request itself | `tests/client/saved.test.tsx`, `tests/server/ai-route.test.ts` |

## Repository settings

- One branch, `main`. Dependabot alerts are on, and CodeQL runs on every push.
- `.env` and `.env*.local` are ignored by git, and `.env.example` lists variable names only.
