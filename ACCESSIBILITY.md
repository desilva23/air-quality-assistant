# Accessibility

Who can use the app, and how that is checked. The target is WCAG 2.2 AA. Need-by-need detail is in [docs/ACCESSIBILITY.md](docs/ACCESSIBILITY.md).

## Results

| Check | Result | Where |
| --- | --- | --- |
| axe in component tests (jsdom) | **0 violations** in 11 checks covering every panel | `tests/ui` |
| axe in real Chromium, every rule including colour contrast | **0 violations** in the light theme, the dark theme, the English journey and the Tamil journey | `e2e/quality.spec.ts`, `e2e/journey.spec.ts`, `e2e/tamil.spec.ts` |
| Lighthouse accessibility, live site | **100** on mobile and desktop | |
| Reflow at 320 px wide | **No sideways scroll** | `e2e/quality.spec.ts` |
| Skip link | **First tab stop**, moves focus to the main content | `e2e/quality.spec.ts` |
| Touch targets | Buttons, chips and inputs **at least 44 px** tall, and the language buttons 38 by 44 px. All are above WCAG 2.2's 24 px minimum | `src/app/styles/forms.css`, `src/app/styles/base.css` |

## Who it works for

| People | What the app does |
| --- | --- |
| Screen reader users | Landmarks, one `h1` and ordered headings. Results, answers and copy confirmations are announced through `role="status"`, and failures through `role="alert"`. Focus moves to a new plan's heading. The chart has a text summary and a table, every station on the map is also in a table, and the time-outdoors slider announces its value in words |
| Keyboard users | Everything is reachable and operable, with a visible focus ring and no traps |
| People with low vision or colour blindness | AQI bands are always named in text, never shown by colour alone. Contrast meets AA in light and dark, checked by axe on every sky colour the tests produce. `prefers-contrast: more` turns soft text and borders to full ink |
| People using Windows High Contrast | `forced-colors` support outlines buttons and notes, and keeps the chart bars, the cleanest hour and the chosen language visible |
| People sensitive to motion | `prefers-reduced-motion` turns off animation, transitions and smooth scrolling |
| Tamil readers | The whole app, including the AI's plan, works in Tamil. The app's root carries `lang="ta"`, so screen readers switch voice, and each language button carries its own `lang` |
| Phone users | Works from 320 px wide, with large touch targets |

## Where to look

- `src/app/styles/preferences.css`: colour scheme, reduced motion, more contrast, forced colours
- `src/components/OutlookChart.tsx`, `src/components/StationsPanel.tsx`: chart and map alternatives
- `src/components/ChoicesPanel.tsx`: the slider's `aria-valuetext`
- `tests/support/axe.ts` and `e2e/fixtures.ts`: how axe runs in each suite
