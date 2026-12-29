---
name: web-vitals-ux
description: >-
  Measure performance AS a UX dimension — Core Web Vitals (LCP, INP, CLS) plus TTFB — on a live
  web page, and judge them against Google's research-backed thresholds. Use whenever evaluating
  whether a page/flow "feels slow", when complementing a UX evaluation, or when the user asks
  about "performance", "Core Web Vitals", "LCP/INP/CLS", "page speed", "tải chậm", "trang chậm",
  "đo hiệu năng web", "lighthouse". Produces measured numbers + good/needs-improvement/poor verdict
  per metric. Complements ux-heuristic-evaluation (slow load is real friction). Measurements are
  OBSERVED; do NOT guess numbers — run the measurement.
---

# Web Vitals as UX

Slow is a usability defect. **53% of mobile visits are abandoned if load takes >3s**; a 0.1s mobile
speed-up lifted retail conversions ~8.4% (Google/Deloitte). So performance is a UX dimension, not a
separate concern — this skill makes it measurable. Companion to [[ux-heuristic-evaluation]].

## Thresholds (Google, 75th percentile; judge mobile & desktop separately)
Source: https://web.dev/articles/defining-core-web-vitals-thresholds , https://web.dev/articles/inp

| Metric | What it captures | Good | Needs work | Poor |
|---|---|---|---|---|
| **LCP** Largest Contentful Paint | loading — when main content appears | ≤ 2.5 s | ≤ 4.0 s | > 4.0 s |
| **INP** Interaction to Next Paint (replaced FID 2024-03) | responsiveness to input | ≤ 200 ms | ≤ 500 ms | > 500 ms |
| **CLS** Cumulative Layout Shift | visual stability | ≤ 0.1 | ≤ 0.25 | > 0.25 |
| TTFB (diagnostic) | server response | ≤ 0.8 s | ≤ 1.8 s | > 1.8 s |

These four bands are **hard, citable** — assert them. Don't invent other absolute speed thresholds.

## How to measure (no Lighthouse install needed)
Run against a real page with Playwright; capture is OBSERVED evidence.

1. **PRIMARY: inject the `web-vitals` library with `addInitScript`.** The page's Content Security Policy
   does not apply to init scripts, so no CDN is needed (`addScriptTag` from a CDN does get blocked by CSP).
   `npm i -D web-vitals @playwright/test`, then:
   ```ts
   // web-vitals.ts
   import { readFileSync } from 'node:fs';
   import type { Page } from '@playwright/test';

   type Vital = { name: string; value: number; rating: string; navigationType: string; navigationURL?: string };

   export async function trackVitals(page: Page) {   // call BEFORE page.goto()
     const lib = readFileSync('node_modules/web-vitals/dist/web-vitals.iife.js', 'utf8');
     await page.addInitScript({ content: `${lib}
       window.__vitals = [];
       for (const fn of ['onLCP', 'onINP', 'onCLS', 'onTTFB'])
         webVitals[fn](({ name, value, rating, navigationType, navigationURL }) =>
           window.__vitals.push({ name, value, rating, navigationType, navigationURL }),
           { reportAllChanges: true });
     ` });
   }

   // Latest value per metric; a missing key means "not measured", never 0
   export async function readVitals(page: Page): Promise<Record<string, Vital>> {
     const all = await page.evaluate(() => (window as any).__vitals as Vital[]);
     return Object.fromEntries(all.map(v => [v.name, v]));
   }
   ```
   Three traps, all reproduced on web-vitals 6.2.3:
   - **Library and callbacks must share one init script.** Each init script has its own scope, so
     `addInitScript({ path: '...iife.js' })` followed by a second script fails with
     `webVitals is not defined`. The page still loads; you just get no data.
   - **Without `reportAllChanges: true`**, LCP, CLS and INP are missing after load. They are held back
     until the page is hidden (LCP also on the first interaction).
   - **A missing metric must fail the check.** `expect(undefined ?? 0).toBeLessThan(2500)` passes.
2. **INP needs a real interaction, and arrives late.** Click or type something that runs JS, then poll.
   In the local check it was still absent 400 ms after a 300 ms handler:
   ```ts
   await page.getByRole('button', { name: 'Search' }).click();
   await expect.poll(async () => (await readVitals(page)).INP?.value, { timeout: 5_000 }).toBeDefined();
   expect((await readVitals(page)).INP.value).toBeLessThanOrEqual(200);
   ```
   If it never arrives, say **"n/a (no measurable interaction)"**, never 0.
3. **Fallback: native `PerformanceObserver`** if you cannot add the package. LCP is the `startTime` of the last
   `largest-contentful-paint` entry; TTFB is `performance.getEntriesByType('navigation')[0].responseStart`.
   **Do not add up every `layout-shift` for CLS.** CLS is the worst *session window* (shifts less than 1 s
   apart, 5 s maximum). Two shifts 1.6 s apart summed to 0.045 when the real CLS was 0.023, so a plain sum
   can fail a good page:
   ```js
   await page.addInitScript(() => {
     window.__cls = 0; let win = 0, first = 0, last = 0;
     new PerformanceObserver(l => { for (const e of l.getEntries()) {
       if (e.hadRecentInput) continue;
       if (win && e.startTime - last < 1000 && e.startTime - first < 5000) win += e.value;
       else { win = e.value; first = e.startTime; }
       last = e.startTime; window.__cls = Math.max(window.__cls, win);
     } }).observe({ type: 'layout-shift', buffered: true });
   });
   ```
4. **If `lighthouse` / `playwright-lighthouse` IS installed**, prefer it for a full lab run
   (`lhr.audits['largest-contentful-paint'].numericValue`).

### SPA route changes (soft navigations, Chromium 151+)
By default everything counts towards the first URL, so a slow second screen is hidden. Add
`reportSoftNavs: true` next to `reportAllChanges` to get separate values per route:
- Entries carry `navigationType: 'soft-navigation'` and `navigationURL`. Key results by URL **and** name;
  the `readVitals` helper above keeps only the last value per name.
- A soft navigation needs a user interaction, a URL change and a paint. `page.goto()` is not one: click the link.
- TTFB is always 0 for a soft navigation. Do not assert on it.
- Other browsers ignore the option. Skip these checks there instead of letting them pass empty.

Measure on a representative cold load; note throttle (Lighthouse defaults to mobile slow-4G). Run 3×
and report the median — single runs are noisy.

## Report
```
# Web Vitals — [page]  (device: mobile/desktop · runs: N median)
| Metric | Value | Verdict |
| LCP | 3.1 s | Needs work |
| INP | 180 ms | Good (after click on X) |
| CLS | 0.32 | Poor — content jumps |
| TTFB | 0.6 s | Good |
Worst offender: [metric] → [likely cause: big hero image / late font / no width-height on imgs].
```
Tie findings back to UX: a Poor CLS = "content jumps under the user's tap"; a Poor LCP = "blank/slow
first paint" (this is the OBSERVED backing for a heuristic 'visibility of system status' note).

## Limits
- Lab numbers ≠ field (real-user) numbers. Say "lab". Real field data needs CrUX/RUM.
- INP without interaction is unmeasurable — don't fabricate it.
- CLS is Chromium-only. In Firefox and WebKit projects report it as n/a.

## Sources
- https://web.dev/articles/defining-core-web-vitals-thresholds
- https://web.dev/articles/inp
- web-vitals 6.2.3 README (reportAllChanges, soft navigations, browser support): https://unpkg.com/web-vitals@6.2.3/README.md
