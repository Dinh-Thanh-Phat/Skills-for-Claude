---
name: maestro-network-mocking
description: >-
  Control API responses during Maestro mobile E2E flows to test UI behavior in isolation — error
  states, edge cases, slow networks — without a live backend. Use when Maestro flows depend on
  real API responses that are hard to control (loading skeletons, empty states, 5xx errors, slow
  responses), when you want deterministic Maestro tests on CI, or when the backend isn't available
  yet. Triggers on: "mock API in Maestro", "WireMock Maestro", "Maestro network stub",
  "Maestro offline test", "Mockoon mobile", "Requestly Maestro", "mock server mobile test",
  "test without real API Maestro".
---

# Maestro Network Mocking

Maestro tests the UI layer. But if the app talks to a real API, tests can fail because of backend
flakiness, data mutations, or unavailability. Network mocking isolates the UI from the backend:
the app calls the mock server, gets predictable JSON, and Maestro asserts the UI result.

## Decision table — pick an approach

| Approach | App code change needed | Best for | Tool |
|---|---|---|---|
| **WireMock** | Change base URL via env/build flag | CI pipelines, Java/Spring backends, record-replay | WireMock standalone / Docker |
| **Mockoon** | Change base URL | Quick setup, visual editing, small teams | Mockoon CLI |
| **json-server** | Change base URL | Simple REST; zero-config | json-server |
| **Requestly proxy** | None (device/sim proxy setting) | Real devices, no source access, HTTPS intercept | Requestly Desktop |
| **App mock mode** | Already built-in | Teams that control the app codebase | Internal flag |

---

## Approach 1: WireMock (recommended for CI)

WireMock runs as an HTTP server. The app is pointed to WireMock instead of the real API via a
base URL environment variable. WireMock responds with pre-defined JSON stubs.

### Start WireMock

```bash
# Docker (recommended — no Java install needed)
docker run --rm -d \
  --name wiremock \
  -p 8080:8080 \
  -v $(pwd)/wiremock/__files:/home/wiremock/__files \
  -v $(pwd)/wiremock/mappings:/home/wiremock/mappings \
  wiremock/wiremock:latest

# Or standalone JAR
java -jar wiremock-standalone-3.x.x.jar --port 8080
```

### JSON stub mapping structure

```
project/
└── wiremock/
    ├── mappings/           # request→response rules (one JSON per endpoint/scenario)
    │   ├── products-list.json
    │   ├── products-empty.json   # test empty state
    │   └── server-error.json
    └── __files/            # response body files (large responses live here)
        └── products-response.json
```

```json
// wiremock/mappings/products-list.json — happy path
{
  "request": {
    "method": "GET",
    "urlPattern": "/api/v1/products.*"
  },
  "response": {
    "status": 200,
    "headers": { "Content-Type": "application/json" },
    "bodyFileName": "products-response.json"
  }
}
```

```json
// wiremock/mappings/server-error.json — error state test
// priority 1 beats products-list.json, whose pattern also matches this URL
{
  "priority": 1,
  "request": {
    "method": "GET",
    "urlPattern": "/api/v1/products/99999"
  },
  "response": {
    "status": 500,
    "body": "{\"error\": \"Internal Server Error\"}"
  }
}
```

```json
// wiremock/mappings/slow-response.json — slow network simulation
{
  "request": {
    "method": "GET",
    "urlPattern": "/api/v1/search.*"
  },
  "response": {
    "status": 200,
    "bodyFileName": "search-response.json",
    "fixedDelayMilliseconds": 2000
  }
}
```

### Configure the app to use WireMock

```bash
# Android emulator: 10.0.2.2 → host machine localhost
# iOS simulator: 127.0.0.1 works (shares host network)

# Pass base URL at BUILD time (read by your build script / bundler)
export API_BASE_URL=http://10.0.2.2:8080   # Android emulator
export API_BASE_URL=http://127.0.0.1:8080  # iOS simulator

# OR: use a debug/test build flavor that reads BASE_URL from BuildConfig
# OR: use ADB to set a system property the app reads
adb shell setprop debug.app.api_url http://10.0.2.2:8080
```

### Maestro flow using mocked API

```yaml
# flows/product-list-empty-state.yaml
appId: com.example.app
---
- launchApp:
    clearState: true
    arguments:                         # delivered to the app: intent extras on Android, launch arguments on iOS
      apiBaseUrl: http://10.0.2.2:8080 # WireMock address; the app must read this value in its test build
- assertVisible:
    text: "No products found"    # rendered from the empty-state JSON stub
```

> A flow's `env:` block only sets variables for Maestro's own `${...}` expressions and scripts. The app never
> sees it, so `env: API_BASE_URL: ...` leaves the app on the real backend. Use a test build or `launchApp.arguments`,
> and prove the mock was used with `verify.js` below.

### Partial mocking — proxy pass-through

Mock only specific endpoints; let everything else hit the real API:

```json
// mappings/passthrough.json — catch-all proxy to real API
{
  "priority": 10,
  "request": {
    "urlPattern": ".*"
  },
  "response": {
    "proxyBaseUrl": "https://api.example.com"
  }
}
```

Always set `priority` (1 = highest, default 5) when patterns overlap. Do not rely on file order: on WireMock 3.13.3,
without priorities, `passthrough.json` won over `products-list.json` and `server-error.json`, so **every** request
went to the catch-all and no stub was used.

### WireMock scenario-based stateful mocking

Test flows that require different responses to the same endpoint:

Change state on the **write** (POST), not on the first GET. If the GET itself moves the state, any extra refresh
or retry by the app shows the item before the user has added it.

```json
// mappings/cart-empty.json
{
  "scenarioName": "Cart",
  "requiredScenarioState": "Started",
  "request": { "method": "GET", "url": "/api/v1/cart" },
  "response": { "status": 200, "jsonBody": { "items": [] } }
}
```

```json
// mappings/cart-add.json
{
  "scenarioName": "Cart",
  "requiredScenarioState": "Started",
  "newScenarioState": "ItemAdded",
  "request": { "method": "POST", "url": "/api/v1/cart" },
  "response": { "status": 201 }
}
```

```json
// mappings/cart-one.json
{
  "scenarioName": "Cart",
  "requiredScenarioState": "ItemAdded",
  "request": { "method": "GET", "url": "/api/v1/cart" },
  "response": { "status": 200, "jsonBody": { "items": [{ "id": 1, "name": "Widget" }] } }
}
```

### Reset, stub and verify from the flow

Scenario state and runtime stubs survive between flows, so reset them before each one. `runScript` runs on the
**host**, so its WireMock address is `127.0.0.1` even when the emulator app uses `10.0.2.2`.

```js
// scripts/reset.js
// Clears scenario state, runtime stubs and the request log. File-based stubs are reloaded.
const r1 = http.post(WIREMOCK + '/__admin/mappings/reset', { body: '' })
const r2 = http.post(WIREMOCK + '/__admin/scenarios/reset', { body: '' })
const r3 = http.request(WIREMOCK + '/__admin/requests', { method: 'DELETE' })
if (!r1.ok || !r2.ok || !r3.ok) throw new Error('WireMock reset failed')
```

```js
// scripts/stub.js — force one response for this flow only
const res = http.post(WIREMOCK + '/__admin/mappings', {
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    priority: 1,
    request: { method: 'GET', url: URL_PATH },
    response: { status: Number(STATUS) },
  }),
})
if (res.status !== 201) throw new Error('Stub not created: ' + res.status)
```

```js
// scripts/verify.js — fails if the app never reached the mock
const res = http.post(WIREMOCK + '/__admin/requests/count', {
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ method: METHOD, url: URL_PATH }),
})
const n = json(res.body).count
if (n < 1) throw new Error('App never called ' + METHOD + ' ' + URL_PATH + ' on the mock')
```

```yaml
# flows/cart-error.yaml
appId: com.example.app
env:
  WIREMOCK: http://127.0.0.1:8080
onFlowStart:
  - runScript: ../scripts/reset.js
  - runScript:
      file: ../scripts/stub.js
      env:
        URL_PATH: /api/v1/cart
        STATUS: "500"
---
- launchApp
- assertVisible: "Something went wrong"
- runScript:
    file: ../scripts/verify.js
    env:
      METHOD: GET
      URL_PATH: /api/v1/cart
```

One WireMock instance holds one shared state. When sharding across devices, start one instance per shard.

---

## Approach 2: Mockoon CLI (zero-config for small teams)

```bash
# Install
npm install -g @mockoon/cli

# Create a mock environment from Mockoon GUI, export mockoon-data.json
# Then start headlessly
mockoon-cli start --data mockoon-data.json --port 3001

# Point the app at http://10.0.2.2:3001 (test build or launchApp.arguments, as for WireMock)
```

Mockoon GUI (desktop app) lets you visually define routes and responses, then export the JSON for
CLI use in CI.

---

## Approach 3: Requestly — no app code change

Requestly runs a proxy on the desktop that the device routes through. No source code change needed.

```bash
# 1. Install Requestly Desktop (requestly.io)
# 2. Create HTTP rules (modify API responses, redirect URLs, inject delays)
# 3. Configure device proxy:
#    Android emulator: Settings → WiFi → Proxy → 10.0.2.2:8010
#    iOS simulator:    System Preferences → Network → Proxies → HTTP: 127.0.0.1:8010
# 4. Trust Requestly's SSL certificate on device (for HTTPS)
# 5. Run Maestro flows — requests intercepted transparently
```

Requestly also supports **Replay Mode**: record all network traffic from a real session, then replay
it deterministically in future Maestro runs.

---

## CI integration — Docker Compose

```yaml
# docker-compose.test.yml
services:
  wiremock:
    image: wiremock/wiremock:latest
    ports: ["8080:8080"]
    volumes:
      - ./wiremock/__files:/home/wiremock/__files
      - ./wiremock/mappings:/home/wiremock/mappings
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/__admin/health"]
      interval: 5s
      timeout: 3s
      retries: 5
```

```yaml
# .github/workflows/maestro-tests.yml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Start WireMock
        run: |
          docker compose -f docker-compose.test.yml up -d
          curl -sf --retry 30 --retry-delay 1 --retry-all-errors http://localhost:8080/__admin/health

      - name: Enable KVM
        run: |
          echo 'KERNEL=="kvm", GROUP="kvm", MODE="0666"' | sudo tee /etc/udev/rules.d/99-kvm4all.rules
          sudo udevadm control --reload-rules && sudo udevadm trigger --name-match=kvm

      - name: Run Maestro tests (with mock API)
        uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 33
          arch: x86_64
          script: |
            adb install -r build/app-debug.apk
            maestro test --format junit --output results.xml flows/

      - name: Stop WireMock
        if: always()
        run: docker compose -f docker-compose.test.yml down

      - name: Upload results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: maestro-results
          path: results.xml
```

---

## Scenarios to always test with mocking

| Scenario | Stub recipe |
|---|---|
| Empty list | `status: 200`, body `{ "items": [] }` |
| Server error | `status: 500` |
| Auth expired | `status: 401` |
| Rate limited | `status: 429` |
| Slow network | `fixedDelayMilliseconds: 3000` |
| Large payload | body with 100+ items |
| Partial failure | Mix of successful and failed items in one response |

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| App can't reach WireMock on emulator | Using `localhost` instead of `10.0.2.2` | Change base URL to `http://10.0.2.2:8080` in emulator |
| HTTPS requests not intercepted | App uses cert pinning or HTTPS without trust override | Use Requestly with cert installed, or configure app to allow test certs |
| WireMock returns 404 for all requests | Mapping files not loaded | Check `mappings/` volume mount; visit `localhost:8080/__admin/mappings` |
| Stub matched wrong request | Overlapping `urlPattern` | Set `priority` on both stubs; check WireMock logs at `/__admin/requests` |
| iOS simulator can't reach `10.0.2.2` | iOS uses `127.0.0.1` not `10.0.2.2` | Use `127.0.0.1` for iOS simulator; `10.0.2.2` for Android emulator |
| Flow passes but WireMock logs no requests | App still uses the real API (`env:` in the flow does not reach the app) | Use a test build or `launchApp.arguments`; add `verify.js` |

## Sources
- https://maestro.dev/blog/guide-to-maestro-ui-testing-with-api-mocking-using-wiremock
- https://github.com/edgarmiro/maestro-tests-with-mocks
- https://medium.com/trendyol-tech/building-scalable-android-tests-with-maestro-structure-mocking-and-authentication-4920b498c832
- https://yrkan.com/blog/mock-servers-mobile-dev/
- https://wiremock.org/docs/
- https://mockoon.com/cli/
- https://requestly.io/docs/
- WireMock 3.13.3, run locally for stub order, priority, scenarios and admin API: https://repo1.maven.org/maven2/org/wiremock/wiremock-standalone/3.13.3/
- Maestro 2.14.0 launch arguments (Android): https://github.com/mobile-dev-inc/maestro/blob/cli-2.14.0/maestro-client/src/main/java/maestro/drivers/AndroidDriver.kt
