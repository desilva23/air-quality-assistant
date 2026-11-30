# Problem statement alignment

How each part of the brief, and each ask from the challenge's subject-matter expert, maps to code and to the tests that prove it.

## The brief

> Create a GenAI-powered assistant that helps families and communities navigate severe winter smog and urban air pollution. It should suggest low-emission daily routines, indoor air quality hacks and sustainable alternatives tailored to their location and lifestyle, and clearly explain the direct impact of their choices.

**Persona:** an Indian household on a high-AQI winter day, such as parents of young children in Delhi, a scooter commuter in Mumbai, or an older couple in Kolkata where one has asthma.

## Requirements traceability

### From the brief

| ID | Requirement | How it's met | Implementation | Tests |
| --- | --- | --- | --- | --- |
| B1 | GenAI-powered assistant | Groq writes the day's plan and answers free-text questions from the live data and the household profile | `src/lib/ai/llm.ts`, `src/lib/ai/groq.ts`, `src/lib/ai/prompts.ts`, `src/app/api/plan/route.ts`, `src/app/api/ask/route.ts` | `tests/ai/llm.test.ts`, `tests/ai/groq.test.ts`, `tests/ai/prompts.test.ts`, `tests/server/ai-route.test.ts` |
| B2 | Families and communities | A household profile with children, older adults, health conditions and pregnancy. Every plan ends with a message to copy into a family or housing-society group | `src/lib/domain/household.ts`, `src/components/HouseholdFieldsets.tsx`, `shareText` in `src/lib/ai/contracts.ts` | `tests/domain/household.test.ts`, `tests/ui/household.test.tsx`, `tests/ui/panels.test.tsx` |
| B3 | Severe winter smog and urban air pollution | Live PM2.5 and PM10, India's AQI bands with CPCB's health notes, the WHO comparison and a 24-hour forecast | `src/lib/domain/aqi.ts`, `src/lib/air/report.ts`, `src/components/AirNow.tsx`, `src/components/OutlookChart.tsx` | `tests/domain/aqi.test.ts`, `tests/air/report.test.ts`, `tests/ui/air.test.tsx` |
| B4 | Low-emission daily routines | A morning, afternoon and evening plan that moves outdoor time to the cleaner hours and favours metro, bus and fewer trips | `src/lib/domain/timing.ts`, `routine` in `src/lib/ai/contracts.ts`, `src/lib/ai/fallbacks/plan.ts`, `src/components/PlanPanel.tsx` | `tests/domain/timing.test.ts`, `tests/ai/contracts.test.ts`, `tests/ai/fallbacks.test.ts`, `tests/ui/panels.test.tsx` |
| B5 | Indoor air quality hacks | Purifier use and placement, airing the home only at the cleanest hour, wet mopping, no incense or coils, cooking fuel and smoking advice | `indoor` in `src/lib/ai/contracts.ts`, `src/lib/ai/fallbacks/plan-items.ts`, `src/lib/domain/impacts.ts` | `tests/ai/fallbacks.test.ts`, `tests/domain/impacts.test.ts` |
| B6 | Sustainable alternatives | Metro or bus instead of car, scooter or auto; carpooling; a work-from-home day; a table of every way to commute | `src/lib/domain/emissions.ts`, `src/lib/domain/choices.ts`, `src/components/CommutePanel.tsx` | `tests/domain/exposure-emissions.test.ts`, `tests/domain/choices.test.ts`, `tests/ui/panels-extra.test.tsx` |
| B7 | Tailored to location | Search any town in India, or use the device's location. Data comes from the nearest fresh station or the model at that point, and a map shows nearby stations | `src/lib/air/open-meteo.ts`, `src/lib/client/geolocation.ts`, `src/lib/air/openaq.ts`, `src/components/StationMap.tsx` | `tests/air/open-meteo.test.ts`, `tests/client/geolocation.test.tsx`, `tests/air/openaq.test.ts`, `tests/ui/station-map.test.tsx` |
| B8 | Tailored to lifestyle | Commute mode, distance and days; main outdoor activity, its time and length; purifier, cooking fuel, smoking; usual mask | `src/lib/domain/household.ts`, `src/lib/domain/situation.ts`, `src/lib/ai/prompts.ts` | `tests/domain/household.test.ts`, `tests/ai/prompts.test.ts`, `e2e/journey.spec.ts` (two households in one city get different plans) |
| B9 | Clearly explain the direct impact of choices | Eight computed impacts (dose cut, CO₂ and ₹ saved, indoor PM2.5, cleanest hour), shown as large figures with a sentence each. A what-if panel turns time outdoors, mask and purifier into the day's dose | `src/lib/domain/impacts.ts`, `src/lib/domain/impact-text.ts`, `src/lib/domain/exposure.ts`, `src/components/ChoicesPanel.tsx` | `tests/domain/impacts.test.ts`, `tests/domain/impact-text.test.ts`, `tests/ui/panels-extra.test.tsx` |

### From the expert session

| ID | Ask | How it's met | Implementation | Tests |
| --- | --- | --- | --- | --- |
| E1 | Real-time data from a reliable source. The AI must never produce AQI values | Readings come from OpenAQ stations (CPCB among them) and the Copernicus CAMS model. The AI may cite impacts only by an `impactId` from an enum of facts computed for that request | `src/lib/air/openaq.ts`, `src/lib/air/open-meteo.ts`, `src/lib/ai/contracts.ts` | `tests/air/openaq.test.ts`, `tests/air/open-meteo.test.ts`, `tests/ai/contracts.test.ts` |
| E2 | Show the source and its time | Every reading names its station and distance, or says it is the model's estimate, with the time it applies to | `src/components/SkyReading.tsx`, `src/components/AirNow.tsx` | `tests/ui/sky.test.tsx`, `tests/ui/air.test.tsx` |
| E3 | Cover all of India. A Mumbai user must not get Delhi data | A station counts only within 25 km and 3 hours. Otherwise the model estimate at that exact point is used and labelled | `src/lib/air/openaq.ts`, `src/lib/air/report.ts`, `src/lib/domain/geo.ts` | `tests/air/openaq.test.ts`, `tests/air/report.test.ts`, `tests/domain/geo-time.test.ts` |
| E4 | Personalise, and say why | Every plan item must have a `why` field. A commuter and a family in the same city get different plans | `src/lib/ai/contracts.ts`, `src/lib/ai/prompts.ts` | `tests/ai/contracts.test.ts`, `e2e/journey.spec.ts` |
| E5 | A morning, afternoon and evening planner | The plan's `routine` has exactly those three parts | `src/lib/ai/contracts.ts`, `src/components/PlanPanel.tsx` | `tests/ai/contracts.test.ts`, `tests/ui/panels.test.tsx` |
| E6 | Sample inputs for evaluators | Four one-tap households: Delhi family, Mumbai commuter, Kolkata seniors, Chennai family | `src/lib/samples.ts`, `src/components/SampleProfiles.tsx` | `tests/ui/assistant.test.tsx`, `e2e/journey.spec.ts` |
| E7 | Keep working after keys expire | Without a Groq key, or when Groq fails, built-in templates give a plan and answers under the same contract. Without an OpenAQ key, the CAMS model gives the reading. The browser tests run with AI off | `src/lib/ai/fallbacks/`, `src/lib/air/report.ts` | `tests/ai/fallbacks.test.ts`, `tests/server/ai-route.test.ts`, `tests/app/routes.test.ts`, `e2e/` |
| E8 | Multilingual output (optional) | The whole app in English or Tamil, including the computed impacts, the built-in guidance and the AI's plan | `src/lib/i18n/messages.ta.ts`, `src/lib/ai/fallbacks/copy.ta.ts` | `tests/i18n/labels-messages.test.ts`, `tests/ai/fallbacks-tamil.test.ts`, `e2e/tamil.spec.ts` |

## Kept out of scope on purpose

- **Medical advice.** The app gives general guidance and tells people to see a doctor for breathlessness or chest pain.
- **Accounts and server-side storage.** One household per browser, kept in localStorage.
- **Indoor sensors.** Indoor figures are estimates from the outdoor level, and say so.

## Try it

The two-minute walkthrough with the sample households is in the README, under [Try it in two minutes](README.md#try-it-in-two-minutes-sample-inputs).
