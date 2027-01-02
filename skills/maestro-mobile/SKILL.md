---
name: maestro-mobile
description: |
  Complete Maestro mobile test automation skill for iOS and Android. Use this skill when:
  writing Maestro YAML test flows, debugging flaky Maestro tests, setting up Maestro on CI/CD
  (GitHub Actions, GitLab CI), integrating with Maestro Cloud or BrowserStack, handling timing/
  animation issues, composing flows with runFlow, using conditional logic, writing cross-platform
  tests, or any mobile E2E automation task with Maestro.

  Trigger on: "maestro test", "write mobile test", "maestro flow", "maestro yaml", "mobile E2E",
  "maestro cloud", "flaky mobile test", "maestro CI", "test iOS and Android", maestro run,
  maestro record, or when someone needs to automate mobile app interactions.
---

# Maestro Mobile Testing

Maestro is a declarative YAML framework for mobile E2E testing — no WebDriver, no complex setup.
One YAML file runs on both iOS and Android. Built-in retry tolerance makes it far less flaky than
Appium for most use cases.

## Quick Start

```bash
# Install
curl -Ls "https://get.maestro.mobile.dev" | bash

# Run a flow
maestro test flow.yaml

# Run with environment variables (for cross-platform)
maestro test --env APP_ID=com.example.app login-flow.yaml

# Run entire folder
maestro test flows/

# Record a new flow interactively
maestro record flow.yaml          # 2.13.0+: always renders locally (on ≤ 2.12.1 add --local)
```

## YAML Anatomy

```yaml
# flows/login.yaml
appId: com.example.app          # required — bundle ID (iOS) or package (Android)
---
- launchApp                     # fresh launch, clears state
- tapOn: "Email"                # tap element by text or accessibility ID
- inputText: "user@example.com"
- tapOn: "Password"
- inputText: "secret123"
- tapOn: "Login"
- assertVisible: "Welcome"      # hard assertion — fails immediately if not found
```

## Element Selection (Priority Order)

Use the most stable selector available, in this order:

| Selector | Example | Notes |
|----------|---------|-------|
| `id:` | `id: login-btn` | Best — accessibility ID, survives text changes |
| `text:` | `text: Login` | OK for unique text, breaks with i18n |
| `label:` | `label: "Submit form"` | iOS accessibilityLabel / Android contentDescription |
| `contains:` | `contains: "Welcome"` | Partial text match |
| Below/above/leftOf/rightOf | `below: "Email"` | Relative positioning |

```yaml
# Prefer accessibility IDs for stability
- tapOn:
    id: "login-button"

# Use contains for dynamic text
- assertVisible:
    text: "Order #"
    contains: true

# Relative positioning for unlabeled elements
- tapOn:
    below: "Email"
    above: "Login"
```

## Full Command Reference

See [references/commands.md](references/commands.md) for the complete command list.
Key commands: `tapOn`, `inputText`, `scrollUntilVisible`, `swipe`, `assertVisible`,
`assertNotVisible`, `waitForAnimationToEnd`, `runFlow`, `condition`, `repeat`, `takeScreenshot`.

## Handling Flakiness (Most Common Pain Points)

### 1. Animations — Always the Culprit

```yaml
# ❌ Bad: taps during animation
- tapOn: "Confirm"

# ✓ Good: wait for UI to settle
- waitForAnimationToEnd
- tapOn: "Confirm"

# ✓ Also good: waitForAnimationToEnd with timeout (ms)
- waitForAnimationToEnd:
    timeout: 3000
```

### 2. Smart Retry Logic cho Network Flakiness

Maestro auto-retry ~5s mặc định. Mạng chậm hoặc staging API không ổn định cần chiến lược rõ ràng hơn.

**Tầng 1 — CLI retry (đơn giản nhất, áp dụng cả flow)**

```bash
# Retry toàn bộ flow khi thất bại (tối đa 2 lần)
maestro test --retry-on-failure 2 flows/

# Hoặc trong CI script
maestro test --retry-on-failure 2 --format junit --output results.xml flows/
```

**Tầng 2 — Assertion timeout (chờ API response cụ thể)**

```yaml
# Tăng timeout cho màn hình cần API call chậm
- assertVisible:
    id: "dashboard__content"
    timeout: 20000          # 20s cho slow staging API

# Chờ loading indicator BIẾN MẤT trước khi tương tác
- assertNotVisible:
    id: "loading-spinner"
    timeout: 15000
- tapOn:
    id: "checkout__confirm-button"
```

**Tầng 3 — Conditional retry pattern (retry từng bước)**

```yaml
# Pattern: thử tap, nếu thất bại thì refresh và thử lại
- repeat:
    while:
      notVisible:
        id: "orders__list-item"
    maxRepeat: 3
    commands:
      - tapOn:
          id: "orders__refresh-button"
      - waitForAnimationToEnd
      - assertVisible:
          id: "loading-spinner"
          visible: false
          timeout: 8000
```

**Tầng 4 — Network error recovery (xử lý "No connection" dialog)**

```yaml
# Xử lý lỗi mạng ngay trong flow — không để test fail vì dialog bất ngờ
- condition:
    visible: "No internet connection"
  if:
    - tapOn: "Retry"
    - waitForAnimationToEnd:
        timeout: 5000
  # Tiếp tục flow bình thường sau khi retry

# Pattern hoàn chỉnh cho flow quan trọng
- tapOn:
    id: "payment__submit-button"
- condition:
    visible: "Connection error"
  if:
    - takeScreenshot: "network-error-occurred"
    - tapOn: "Try Again"
    - assertVisible:
        id: "payment__success-confirmation"
        timeout: 20000
  else:
    - assertVisible:
        id: "payment__success-confirmation"
        timeout: 10000
```

**Tầng 5 — Flaky test detection (chạy nhiều lần để xác định)**

```bash
# Chạy 5 lần để phát hiện test flaky (pass rate < 100% = vấn đề)
for i in {1..5}; do
  maestro test flows/checkout.yaml --format junit \
    --output "results-run-$i.xml" && echo "Run $i: PASS" || echo "Run $i: FAIL"
done
```

**Config file cho retry mặc định**

```yaml
# .maestro/config.yaml — áp dụng cho tất cả flows trong project
env:
  APP_ID: com.example.app
  # Timeout mặc định cho assertion (ms) — tăng nếu staging API chậm
  MAESTRO_DRIVER_STARTUP_TIMEOUT: 60000
```

### 3. Keyboards Blocking Elements

```yaml
- tapOn: "Username"
- inputText: "user@test.com"
- hideKeyboard          # dismiss before tapping next element
- tapOn: "Next"
```

### 4. Conditional / Optional Elements (e.g., Permission Dialogs)

```yaml
- condition:
    visible: "Allow"    # iOS permission prompt
  if:
    - tapOn: "Allow"
  else:
    - takeScreenshot: "no-prompt-appeared"
```

## Expo / React Native: testID Cross-Platform

Expo và React Native dùng prop `testID` để gắn ID cho elements. Đây là cách duy nhất đảm bảo
selector nhất quán giữa iOS và Android trong Maestro.

### Cách testID hoạt động trên từng platform

| Platform | testID map sang | Maestro selector |
|----------|----------------|------------------|
| iOS | `accessibilityIdentifier` | `id: "my-button"` |
| Android | `resource-id` (dạng `com.example.app:id/my-button`) | `id: "my-button"` |

Maestro tự normalize resource-id — chỉ cần dùng phần cuối, không cần package prefix.

### Gắn testID đúng cách trong Expo

```tsx
// ✓ Đúng — testID trực tiếp trên native element
<TouchableOpacity testID="login-button" onPress={handleLogin}>
  <Text>Login</Text>
</TouchableOpacity>

// ✓ Đúng — trên Text, TextInput, View
<TextInput testID="email-input" placeholder="Email" />
<Text testID="welcome-message">Welcome!</Text>

// ❌ Sai — testID trên custom component không forward prop
<MyButton testID="login-button" />    // bị mất nếu MyButton không forward testID
```

```tsx
// Fix cho custom components — forward testID đến native element bên trong
interface MyButtonProps {
  testID?: string;
  onPress: () => void;
  label: string;
}

const MyButton = ({ testID, onPress, label }: MyButtonProps) => (
  <TouchableOpacity testID={testID} onPress={onPress}>
    <Text>{label}</Text>
  </TouchableOpacity>
);
```

### Naming Convention cho testID

Dùng kebab-case, mô tả vị trí + loại element:

```
screen-name__element-description
auth__login-button
auth__email-input
checkout__confirm-order-button
cart__item-count-badge
profile__avatar-image
```

### Dùng trong Maestro

```yaml
# ✓ Luôn dùng id: thay vì text: cho stability
- tapOn:
    id: "auth__login-button"

- assertVisible:
    id: "checkout__confirm-order-button"

- inputText: "user@test.com"
  element:
    id: "auth__email-input"
```

### Kiểm tra testID trên device

```bash
# iOS + Android — cây element mà Maestro dùng (`maestro studio` đã bị gỡ khỏi CLI từ 2.6.0, xem skill maestro-studio)
maestro hierarchy </dev/null > screen.json

# Android — dump UI hierarchy
adb shell uiautomator dump /sdcard/ui.xml && adb pull /sdcard/ui.xml
# Tìm resource-id trong file XML

# iOS — xem trong Accessibility Inspector (Xcode)
# Xcode → Open Developer Tool → Accessibility Inspector
```

> Xem chi tiết và troubleshooting tại [references/expo-testids.md](references/expo-testids.md)

---

## Cross-Platform Tests

Same YAML, different appId. Pass at runtime:

```bash
# iOS
maestro test --env APP_ID=com.example.app --env PLATFORM=ios flows/

# Android
maestro test --env APP_ID=com.example.app --env PLATFORM=android flows/
```

```yaml
# flows/login.yaml — uses env var for appId
appId: ${APP_ID}
---
- launchApp
- tapOn: "Login"
```

Platform-specific branches when needed:

```yaml
- condition:
    platform: iOS
  if:
    - tapOn: "Allow Notifications"   # iOS only dialog
```

## Flow Composition (Reusability)

Break flows into small, focused pieces. Each flow = one user intent.

```yaml
# flows/_setup/login.yaml — reusable login helper
appId: ${APP_ID}
---
- launchApp
- tapOn:
    id: email-input
- inputText: ${USER_EMAIL}
- tapOn:
    id: password-input
- inputText: ${USER_PASSWORD}
- tapOn:
    id: login-btn
- assertVisible: "Dashboard"
```

```yaml
# flows/checkout.yaml — imports login
appId: ${APP_ID}
---
- runFlow:
    file: _setup/login.yaml
    env:
      USER_EMAIL: test@example.com
      USER_PASSWORD: secret
- tapOn: "Shop"
- scrollUntilVisible:
    element:
      text: "Add to Cart"
- tapOn: "Add to Cart"
- assertVisible: "Cart (1)"
```

## Gestures

```yaml
# Swipe directions
- swipe:
    direction: UP        # UP / DOWN / LEFT / RIGHT
    duration: 500        # ms, default 400

# Precise swipe (coordinates)
- swipe:
    start: { x: 50%, y: 80% }
    end: { x: 50%, y: 20% }

# Long press
- longPressOn: "Delete"

# Double tap
- doubleTapOn: "Image"

# Scroll to bottom
- scroll:
    direction: DOWN

# Drag
- drag:
    start: { x: 100, y: 400 }
    end: { x: 300, y: 400 }

# Swipe from a point relative to an element (CLI 2.8.0+) — e.g. dragging a
# specific handle/thumb inside a matched element instead of its whole bounding box
- swipe:
    direction: LEFT
    from:
      text: "Card A"
      point: "50%, 85%"    # percentage within the element, or absolute px: "25, 75"
```

## Permissions (`setPermissions`)

`launchApp` sets permissions by default, but use `setPermissions` mid-flow when you need to
change them later — e.g. granting camera access right before a deep-link into the scanner
screen, instead of at launch:

```yaml
- setPermissions:
    permissions:
      camera: allow
      notifications: unset   # ⚠️ platform-dependent — see below
```

**`unset` does NOT mean "reset to the OS default prompt" on Android.** It is only a true reset on
iOS (`PermissionValue` has a real `unset` case). On Android, `AndroidDriver.translatePermissionValue`
maps `unset` → `revoke` for every runtime permission, i.e. the same as `deny` — so a flow that sets
`notifications: unset` and then asserts the system permission dialog appears will fail on Android.
The one exception is the `appops` path (`appOpsPermissions` currently contains only
`MANAGE_EXTERNAL_STORAGE`), where `unset` does map to `default`.

To test a first-launch permission prompt on Android, use `launchApp` with `clearState: true` and
don't name the permission at all, rather than setting it to `unset`. Also note Android silently
revokes on any unrecognised or empty value instead of erroring, while iOS validates and throws —
so a typo'd permission value fails loudly on iOS and quietly denies on Android.

As of CLI 2.8.0, permission values accept a `${VAR}` env-var reference (same substitution
already supported by `assertScreenshot`'s `thresholdPercentage` — see `maestro-visual-testing`),
useful for a shared flow that needs a different permission state per environment/test-account
without duplicating the flow:

```yaml
env:
  CAMERA_PERMISSION: allow
---
- setPermissions:
    permissions:
      camera: ${CAMERA_PERMISSION}
```

## Scripts (JavaScript for Dynamic Logic)

```yaml
- runScript:
    file: scripts/generate-email.js
    env:
      PREFIX: "qa"
    outputVars:
      EMAIL: result.email
      TIMESTAMP: result.timestamp
- inputText: ${EMAIL}
```

```javascript
// scripts/generate-email.js
var timestamp = Date.now();
output.email = params.PREFIX + '-' + timestamp + '@test.com';
output.timestamp = timestamp;
```

## Repeat / Loops

```yaml
# Run 5 times
- repeat:
    times: 5
    commands:
      - tapOn: "Next"
      - waitForAnimationToEnd

# Repeat while condition
- repeat:
    while:
      notVisible: "End of List"
    commands:
      - scroll:
          direction: DOWN
```

## Screenshots & Artifacts

```yaml
- takeScreenshot: "before-checkout"    # saves to test-artifacts/
- startRecording
- tapOn: "Checkout"
- stopRecording                         # saves video
```

### Automatic Per-Step Screenshots + Failure Hierarchy (2.7.0)

You no longer need explicit `takeScreenshot` calls just to debug a failure: as of CLI 2.7.0,
Maestro captures a screenshot **before every step automatically**, and on a failing step it also
captures the full view hierarchy alongside that screenshot — so a CI failure gives you the exact
visual + element-tree state at the point of failure without adding instrumentation to the flow.
The output bundle itself was also revamped into a leaner, flat structure with a manifest
(`readable step names`, device logs, and crash/ANR reports all in one place) instead of the older
nested-per-flow layout — worth knowing if you have tooling that parses the artifacts directory
structure directly, since paths changed.

Android also gained **native (SIGSEGV) crash detection** in 2.7.0 — previously Maestro only
detected JVM-level crashes, so a native-library segfault (common in apps with native/NDK code,
e.g. video/camera/ML SDKs) could silently kill the app under test without Maestro surfacing it as
a crash in the report. Explicit `takeScreenshot`/`startRecording` calls are still worth keeping
for narrative bug-repro captures (e.g. a specific before/after pair to attach to a bug report) —
the automatic per-step capture is for *debugging why a step failed*, not for producing a curated
artifact set.

## CI/CD Integration

See [references/ci-cd.md](references/ci-cd.md) for full GitHub Actions and GitLab CI examples.

### GitHub Actions (minimal)

```yaml
- name: Run Maestro tests
  uses: mobile-dev-inc/maestro-github-action@v1
  with:
    api-key: ${{ secrets.MAESTRO_CLOUD_API_KEY }}
    app-file: app.apk          # or app.app for iOS
    flows-dir: flows/
```

### Local CI (no cloud)

```yaml
# .github/workflows/maestro.yml
- name: Install Maestro
  run: curl -Ls "https://get.maestro.mobile.dev" | bash

- name: Boot Android Emulator
  uses: reactivecircus/android-emulator-runner@v2
  with:
    api-level: 33
    script: maestro test flows/

- name: Run Tests
  run: |
    maestro test --format junit --output test-results.xml flows/
```

### Bitrise (official `maestro-test` Step, Nov 2026)

Bitrise has an official Maestro Test Step (Test Reports with per-flow screenshots/videos, tag
filters, flaky reattempts, quarantine, tag-based sharding). Key traps: exactly one booted device
per VM, `.aab` must be converted to a universal APK, default CLI pin lags (2.11.0) — set
`maestro_version`, and a flow that passes on reattempt is reported flaky **without failing the
Step**. Full example + gotcha table in [references/ci-cd.md](references/ci-cd.md#bitrise--official-maestro-test-step-nov-2026).

### JUnit/HTML Reports Linked Back to Maestro Cloud (CLI 2.8.0)

Local `maestro test --format junit`/HTML reports for a run uploaded to Maestro Cloud now carry
the cloud run's identity directly in the report — no more cross-referencing a local report
against the dashboard by timestamp. Per-flow `cloud.runId`/`cloud.runUrl` properties and a
suite-level `cloud.uploadId`/`cloud.url` are embedded automatically when the run uploads; useful
for a CI job summary step that links straight to the Cloud run from a failed local report.

Also in 2.8.0: JUnit report `timestamp` values are now truncated to whole seconds, since some
CI JUnit importers reject the sub-second precision Maestro previously emitted — worth knowing if
a CI dashboard was silently failing to ingest Maestro's JUnit output before this fix.

## Directory Structure (Recommended)

```
mobile-tests/
├── flows/
│   ├── _setup/
│   │   ├── login.yaml        # reusable helpers (prefix _ to exclude from direct run)
│   │   └── seed-data.yaml
│   ├── auth/
│   │   ├── login.yaml
│   │   └── forgot-password.yaml
│   ├── checkout/
│   │   └── full-checkout.yaml
│   └── smoke.yaml            # quick health check
├── scripts/
│   └── generate-data.js
└── .maestro/
    └── config.yaml           # default env vars
```

```yaml
# .maestro/config.yaml
env:
  APP_ID: com.example.app
  API_URL: https://staging.api.example.com
```

## Common Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `Element not found: "Login"` | Text changed or animation in progress | Add `waitForAnimationToEnd`, use `id:` selector |
| Tap hits wrong element | Multiple matches | Combine selectors: `text: + below:` |
| Test passes locally, fails CI | Emulator slower on CI | Increase `timeout:` on assertions |
| Keyboard covers element | Soft keyboard showing | Add `hideKeyboard` before next tap |
| App relaunches mid-flow | `launchApp` in runFlow resets | Use `clearState` instead of `launchApp` in sub-flows |
| Video recording empty | Stopped too early | Add `waitForAnimationToEnd` before `stopRecording` |
| `uiautomator dump` returns near-empty tree | Screen not settled, or no `testID` set (RN does use native views and exposes `testID` as `resource-id`) | Use `maestro hierarchy` (a11y tree, shows RN `testID`→`id`), not adb uiautomator |
| `assertVisible: "X"` fails though "X" is on screen | Maestro matches the element's **whole** text; node is e.g. "First Last" not "Last" | Use regex for substring: `assertVisible: ".*X.*"` |
| Assert/tap matches the search box, not the result | Typing into a search input makes the box **echo** your text → it matches your selector | Target the result relatively: `text: "X"` + `below: { id: search-input }` — never assert the bare typed text |
| `device offline` / `unauthorized` mid-run | USB drops when screen locks (esp. Samsung) | `adb reconnect && adb wait-for-device`; `stay_on_while_plugged_in 3`; keep phone unlocked |
| System autofill dialog (Samsung Pass / Google) blocks login | OS offers to save creds, steals focus after typing password | Disable before run: `adb shell settings put secure autofill_service null` (restore after) |

### ⚠️ Verify the OUTCOME, not just the tap (fail-loud)

A login flow that only types + taps Submit + `takeScreenshot` **passes even when login fails** —
the taps "complete" regardless, hiding broken auth (wrong creds, backend change). Assert the
post-action state was actually reached:

```yaml
- tapOn: { id: login-submit-button }
# ❌ shallow: just a screenshot → green even on "Invalid credentials"
# ✓ fail-loud: prove you reached Home
- assertVisible: "HELLO"      # a Home text / testID / tab
- assertVisible: "CRM"
```

Put this in the **shared login helper** so every flow that logs in fails loudly when auth breaks.
Same rule for create/edit/delete — assert the record actually appears/changes, don't trust that the
tap "worked". Cross-ref `outcome-verification`, `soft-assertion-ban`.

## Maestro AI Commands (`assertWithAI`, `extractTextWithAI`)

Maestro 1.40+ ships AI commands that read the screen with an LLM. Use when traditional
selectors can't reach the element (canvas, custom-drawn UI, dynamic text):

```yaml
- assertWithAI: "The order confirmation page is visible with order number"
- extractTextWithAI:
    query: "The order number shown on the confirmation"
    outputVariable: ORDER_NUMBER
    optional: false
```

⚠ On CLI 2.14.0, folder runs and `--format` runs never call the LLM, and the default `optional: true` turns that
into a pass. See `maestro-ai-assertions` before using these in CI.

**Use sparingly** — AI calls are slow (2-5s) and incur cost. Prefer testID/role first;
fall back to AI only when no stable selector exists.

## Speed Optimisation (vs `waitForAnimationToEnd`)

Per `reference_maestro-speed-optimization` memory — Maestro speeds up 3-5× when:
1. Disable animations via adb BEFORE launching tests (see `android-adb` script)
2. **Skip `waitForAnimationToEnd`** if animations are off (it does nothing then, but adds tiny overhead)
3. Use **`id:` selectors** (resource-id) over text — text-matching is slower
4. Skip `clearState` if not needed — uninstall/reinstall is overkill

Apply animation-disable globally: `adb shell settings put global window_animation_scale 0`.

## Deep-Link Verification

After `openLink:`, verify the destination — don't trust that the link "fired":
```yaml
- openLink: "myapp://product/123"
- assertVisible:
    id: "product__detail-screen"
    timeout: 10000
- assertVisible:
    text: "Product 123"
```

## Biometric / Fingerprint Mock

```bash
# Android — auth-success via adb broadcast
adb shell am broadcast -a com.android.internal.intent.action.FINGERPRINT_AUTH_SUCCEEDED

# iOS Simulator — simulate Face ID success
xcrun simctl spawn booted notifyutil -p com.apple.LocalAuthentication.evaluation.success
```

(Test infra setup — verify with the dev/SRE team for your actual app.)

## Validate Flow Syntax Before Running (`maestro check-syntax`)

Lint a flow's YAML without booting a device or app — catches typos/indentation errors in seconds, useful as a pre-commit hook or a fast first CI step before the slower device-backed `maestro test` run:

```bash
maestro check-syntax flows/checkout.yaml
maestro check-syntax flows/          # whole directory
```

```yaml
# .github/workflows/maestro.yml
- name: Lint Maestro flows
  run: maestro check-syntax flows/    # fails fast on bad YAML, before spinning up an emulator
- name: Run Maestro tests
  run: maestro test flows/
```

> **Shipped in CLI 2.13.0 (noted Unreleased 2026-11-26) — `check-syntax` is stricter, may break
> lint steps that passed on ≤ 2.12.1:**
> - Takes **any number of files** and reports *every* problem per file with file/line/column plus a
>   summary line; `--format json` prints one JSON document (parse it in CI instead of grepping).
> - **Exit codes:** `0` clean, `1` problems found, `2` usage/file error (a missing/unreadable file was
>   `1` before). Gate on `1` vs `2` if you need to tell "bad flow" from "bad invocation".
> - **Breaking:** a clean run prints the summary line instead of `OK` (fix any `grep OK` checks); a
>   file holding only a bare list of commands (no config section) is now an **error** (stdin still
>   accepts one); files a flow references via `runFlow`, `retry`, `runScript`, `addMedia` **must
>   exist**, so stale sub-flow paths that used to pass now fail; problems print to **stdout**, not
>   stderr (update `2>` redirections).
> Before bumping CI to 2.13.0, run it once locally over the whole `flows/` tree and fix dangling
> `runFlow`/`runScript` paths and config-less sub-flow files.

## More CLI Utility Commands & Flags (1.39–1.40)

Also uncovered by any existing Maestro skill:

> **Discontinued in 2.7.0:** `maestro chat` was removed — the CLI now points users at Maestro MCP
> (see the `maestro-viewer` skill) for the same "ask an agent about a failing flow" workflow,
> since an MCP-connected coding agent can inspect the live hierarchy and fix selectors directly
> instead of a terminal-only chat loop. Kept below for historical/pre-2.7.0 reference.

```bash
# Interactive AI chat for building/debugging a flow from the terminal, no editor round-trip
maestro chat
maestro chat --ask="why does this flow fail on the login step?"

# Reinstall the xctestrunner driver before this run — fixes stale-driver flakiness on iOS
# without a manual `maestro cleanup` + reinstall dance
maestro test --reinstall-driver flows/ios/

# Target a specific iOS minor version / device model instead of "whatever booted simulator"
maestro test --device-os "17.4" --device-model "iPhone 15" flows/

# Smaller output for an LLM/agent: CSV (element_num,depth,attributes,parent_num), NOT JSON, so jq fails on it
maestro hierarchy --compact
```

> **CLI 2.10.0:** on Android, `--device-os` also accepts a full system image path
> (`system-images;<os>;<tag>;<abi>`), not just a bare version like `android-34`. This overloads
> the same flag rather than adding a new one — Maestro detects whether the value is a version or
> a full path. Use it to pin the exact emulator image in CI instead of trusting whatever tag the
> version alias resolves to on the runner:
> ```bash
> maestro test --device-os "system-images;android-34;google_apis;x86_64" flows/
> ```
> Match the `abi` segment to the CI runner's host architecture (`x86_64` on Intel/AMD runners,
> `arm64-v8a` on Apple Silicon/ARM runners) — a mismatched ABI fails to boot the emulator.

### CLI 2.11.0 — Stricter Validation + Android 17 (July–Sept 2026)

- **Android 17 (API 37):** `start-device` now resolves the new *minor-versioned* 16 KB page-size
  system images, and when the image derived from `--device-os` isn't installed it names the exact
  `--device-os` value to use. Copy that value into CI rather than guessing the image tag.
- **Physical iOS devices are not supported:** Maestro stops listing physical iPhones as devices and
  fails an attempted run early with `Physical iOS devices are not yet supported` — a fast, explicit
  failure instead of a confusing mid-run one. Use simulators for iOS (see `maestro-real-ios-device`
  for the workaround options).
- **Stricter flow validation (may break previously "passing" flows):**
  - `start`/`end` in an element selector are now **rejected** — they belong to `swipe`, and were
    silently ignored for other actions. `tapOn: {start: ...}` was a no-op typo; it now errors.
  - `setDarkMode` and `setAirplaneMode` accept only `enabled`/`disabled`, and now honour
    `optional: true`.
  Run `maestro check-syntax` after upgrading to catch these before CI does.
- **Artifact manifest:** screen recordings record when they actually started
  (`metadata.startedAtEpochMs`), so video timestamps can be aligned with `commands.json` steps.
- **Windows:** `maestro cloud <flow.yaml>` no longer fails when the flow uses `runFlow` with complex paths.

```yaml
# MAESTRO_FILENAME — built-in env var exposing the current flow's filename inside the flow itself
# Useful for tagging screenshots/artifacts with the source file without hardcoding it per flow
- takeScreenshot: "${MAESTRO_FILENAME}-before-checkout"
```

### CLI 2.12.0 — Stricter Scroll Validation + Crash/Launch Fixes (Oct 2026)

- **Breaking — scroll `speed` must be 0–100:** out-of-range values now fail instead of silently
  falling back to the default. Invalid `index`/`point`/`speed` are reported as test *errors*, so Maestro
  Cloud no longer retries them pointlessly. Run `maestro check-syntax` after upgrading.
- **`assertScreenshot` diffs** are now written into the run's artifacts dir, not beside the reference
  image — collect them from artifacts in CI instead of the repo tree.
- **Android:** `pressKey: Tab` types the right key; type/tap no longer wait on window animations (fixes
  "Device server died" on slow splash-screen handoffs); `start-device` boot-wait and `sdkmanager` calls
  are bounded so CI can't hang forever.
- **iOS:** simulators start on Xcode 27 (no Simulator.app); crashes are detected from how the app process
  ended, even when no crash report is written.
- **Web:** `launchApp` waits for the opened page; Selenium 4.51.0 (Chrome 153-155).
- **CLI:** `maestro cloud --priority low|normal|high` (MCP `run_on_cloud` gets `priority`); over-long
  per-flow artifact dir names are shortened instead of failing; `appId` using `${...}` no longer breaks
  crash-report collection.

### CLI 2.12.1 — appId Interpolation Fix + OkHttp Security Bump (Nov 2026)

- **`tapOn` / `openLink` with `${...}` appId:** previously the literal `${...}` string was sent to the
  driver, which slowed element taps on Android. Fixed — if you parameterize `appId` via env, upgrade
  to 2.12.1 before chasing "slow tap" flakiness in your own flows.
- **CLI:** OkHttp updated to 4.12.1, which rejects eight compromised eMudhra intermediate CA
  certificates (relevant if your test backend chains to eMudhra).

### CLI 2.13.0 — iOS Hierarchy/Permission/Auth Fixes + Stricter `check-syntax` (Nov 2026)

Ships the previously "Unreleased" items below (`check-syntax` breaking changes, local-only
`maestro record`, Android record truncation fix, restored update notice). New in this release:

- **iOS deep hierarchies:** elements on screens nested **> 60 levels** (e.g. items of an open menu)
  were missing from the view hierarchy. If `tapOn` "can't find" an element you can see inside a
  menu/popover on ≤ 2.12.1, upgrade before rewriting selectors or adding coordinate taps.
- **iOS 26+ system photo pickers:** photos now appear in the hierarchy and can be tapped — drop
  coordinate-tap workarounds for picker flows after upgrading.
- **iOS notifications permission:** the auto-tap on the alert (when a flow sets `notifications:
  allow|deny`) no longer fires while the alert is still animating in — which could double-tap or
  tap the app underneath. Intermittent "random tap on first screen" flakes in permission flows
  on ≤ 2.12.1 are this bug.
- **iOS 27+ `clearState` + HTTPS-callback sign-in (`ASWebAuthenticationSession`):** previously
  failed with "not associated with domain". `clearState` now re-verifies associated domains by
  briefly opening a URL on each — **adds ~5 s per `clearState`** for such apps. Budget for it in
  timeouts and avoid gratuitous `clearState` in loops (see Speed tips).
- **Xcode 27.1 + physical devices:** the XCTest runner (and `maestro driver-setup`) now targets
  **iOS 15.0** (Xcode 27.1 rejected 14.0) — devices below iOS 15 can no longer run the driver.
- **`maestro record`:** creates the output folder if missing (before the flow runs); several
  times faster, smaller files; `--local` accepted but no-op.
- **`maestro cloud`:** prints upload warnings from Maestro Cloud (e.g. deprecated device); MCP
  `run_on_cloud` returns them as `warnings` — surface them in CI logs rather than ignoring.
- **Security:** log4j bumped to 2.25.5 (2.25.3 was flagged by vulnerability scanners).

### CLI 2.14.0 — `maestro login` Token Break, Android WebView 148+ Fix, Faster Web `css` (Dec 2026)

> Section added to the upstream CHANGELOG ~2026-12-14; `main` still reports `VERSION_NAME=2.13.0`
> and no `cli-2.14.0` tag was visible when checked 2026-12-15 — treat as **imminent**, re-check
> before pinning CI to it.

- **Breaking — `maestro login` no longer prints the Cloud API token.** Scripts like
  `TOKEN=$(maestro login)` silently get nothing. Use a `MAESTRO_CLOUD_API_KEY` secret for
  non-interactive/CI use (already the pattern in the Cloud CI examples here). Login's sign-in
  callback now listens on loopback only.
- **Android `androidWebViewHierarchy: devtools`:** fixed on **Android System WebView 148+**, where
  every capture failed with `Expected HTTP 101 response but was '500 Internal Server Error'`;
  also fixed stalls / wrong WebView when another app with a WebView was frozen in the background
  (only the on-screen app's sockets are queried now). If hybrid-app flows started failing to see
  web content after a WebView auto-update, upgrade before rewriting selectors.
- **Android driver listens on loopback only** — nothing else on the device's network can reach it.
  Don't build tooling that talks to the on-device driver over the LAN.
- **Web: `css` selectors** no longer slow down as the page grows (was minutes per command on large
  pages). Selenium 4.54.0 → supports Chrome 156–158; if web flows broke on a Chrome bump, upgrade.
- **Reports:** device-transport failures now give a one-line summary in JUnit/other reports instead
  of a full stacktrace — update any CI log parsers/triage rules that matched on stacktrace text.
- **Cloud `config.yaml`:** defaults removed for `disableAnimations` under `platform.ios` /
  `platform.android` — set it explicitly if your Cloud runs relied on the old default.
- **Other:** library modules no longer published to Maven Central (last: 2.12.1; CLI unaffected —
  only matters if you embed `maestro-*` JVM libs); screen/error report telemetry removed (no longer
  eats API rate limit); JDK 26 reflective-mutation warnings fixed; `maestro cloud` sends
  `MAESTRO_GH_ACTION_VERSION` (set by `action-maestro-cloud`).

### `maestro record` — Remote Renderer Offline (fixed in 2.13.0)

- Per the upstream CHANGELOG "Unreleased" section, the **remote video renderer that `maestro record`
  used by default is offline**. On ≤ 2.12.1, always pass `--local` (e.g. `maestro record --local
  flow.yaml`) or the recording step can fail/hang — don't misread that as a flow failure.
- 2.13.0: local rendering is the only path (`--local` still accepted, no effect),
  renders several times faster with smaller files, and no longer prints ANSI escape codes with
  `--no-ansi` or non-TTY output (clean CI logs).
- 2.13.0 (noted Unreleased 2026-11-27): Android `maestro record` videos no longer
  cut off before the last commands show as completed in the overlay — on ≤ 2.12.1 a truncated
  ending is a recorder bug, not evidence the final steps didn't run (check the JUnit/console result).

### CLI Update Notice — `MAESTRO_DISABLE_UPDATE_CHECK` (2.13.0)

- 2.13.0 restores the "new version available" notice; the CLI now reads the latest release
  from GitHub (same source as the install script). That is an extra outbound call to GitHub on
  every run.
- In CI / sandboxed runners (restricted egress, rate-limited GitHub, noisy logs), disable it:

```yaml
# GitHub Actions
env:
  MAESTRO_DISABLE_UPDATE_CHECK: "true"
```

- Pin the Maestro version you install in CI instead of relying on the notice to tell you to upgrade.

## Parallel Local iOS Simulator Runs (2.6.0)

Before CLI 2.6.0, running multiple `maestro test` processes against different iOS simulators
on the same machine was unreliable — concurrent local runs would intermittently collide on driver
ports and session state. 2.6.0 fixes this with per-device session tracking, cross-process file
locking, and a port-availability check, plus a new flag to pin the driver port explicitly when
you need deterministic port assignment (e.g. matching a CI matrix or a firewall rule):

```bash
# Run two local iOS suites in parallel without them fighting over the same xctestrunner driver port
maestro test --driver-host-port 9080 flows/ios/suite-a/ &
maestro test --driver-host-port 9081 flows/ios/suite-b/ &
wait
```

This is distinct from the `--shards` distribution model above — `--shards` splits one flow set
across N devices for a single `maestro test` invocation, while this fix targets running several
independent `maestro test` processes (e.g. different suites, different CI jobs) against local iOS
simulators at the same time.

## Anti-Patterns to Avoid

```yaml
# ❌ Don't use sleep — Maestro auto-waits
- sleep: 3000

# ✓ Instead — assert what you're waiting for
- assertVisible:
    text: "Loading..."
    visible: false    # wait for loading to disappear

# ❌ Don't select by index — fragile
- tapOn:
    text: "Button"
    index: 2

# ✓ Use unique IDs
- tapOn:
    id: "confirm-delete-btn"

# ❌ Don't hardcode test data in shared flows
- inputText: "real-user@company.com"

# ✓ Use environment variables
- inputText: ${TEST_EMAIL}
```

## Sources
- https://github.com/mobile-dev-inc/maestro/blob/main/CHANGELOG.md — `maestro check-syntax`, `maestro chat`, `--reinstall-driver`, `--device-os`/`--device-model`, `--compact`, `MAESTRO_FILENAME` (1.39.0–1.40.0); parallel local iOS simulator fix + `--driver-host-port` (2.6.0); automatic per-step screenshots + failure hierarchy, leaner artifact bundle, Android native SIGSEGV crash detection, `maestro chat` discontinued (2.7.0); element-relative swipe `point`, `setPermissions` variable support, JUnit/HTML Cloud-linking properties, JUnit timestamp truncation (2.8.0)
- https://raw.githubusercontent.com/mobile-dev-inc/maestro/main/maestro-orchestra/src/main/java/maestro/orchestra/yaml/YamlSwipe.kt plus the `030_swipe_from_point_percentage.yaml`/`030_swipe_from_point_absolute.yaml` fixtures in `maestro-orchestra/src/test/resources/YamlCommandReaderTest/` — verified exact `from.point` YAML syntax directly against source, since `docs.maestro.dev` 403'd the fetcher as usual for this domain
- https://raw.githubusercontent.com/mobile-dev-inc/maestro/main/maestro-client/src/main/java/maestro/drivers/AndroidDriver.kt — `translatePermissionValue` (`unset` → `revoke`), `appOpsPermissions`, and `translatePermissionName` (`notifications` → `POST_NOTIFICATIONS`, so it takes the `pm` path, not `appops`)
- https://raw.githubusercontent.com/mobile-dev-inc/maestro/main/maestro-ios-xctest-runner/MaestroDriverLib/Sources/MaestroDriverLib/Models/PermissionValue.swift — iOS has a real `unset` case, unlike Android
- https://raw.githubusercontent.com/mobile-dev-inc/maestro/main/e2e/demo_app/.maestro/permission_interpolation.yaml — permission-value variable interpolation fixture (issue #2416); also documents Android's silent revoke on unrecognised/empty values vs iOS throwing
- https://maestro.dev/blog/maestro-cli-v2-6-0 — Maestro CLI 2.6.0 release notes
- https://docs.maestro.dev/
- https://github.com/mobile-dev-inc/maestro/pull/3543 — `--device-os` accepts a full Android system image path (`system-images;<os>;<tag>;<abi>`), overloading the existing flag rather than adding a new one (2.10.0)
- https://github.com/mobile-dev-inc/maestro/blob/main/CHANGELOG.md (2.11.0 section) — Android 17 `start-device`, physical-iOS early failure, `start`/`end` selector rejection, `setDarkMode`/`setAirplaneMode` validation, `metadata.startedAtEpochMs`, Windows `maestro cloud` fix
- https://raw.githubusercontent.com/mobile-dev-inc/Maestro/main/CHANGELOG.md (2.12.1 section — appId interpolation fix, OkHttp 4.12.1)
- https://raw.githubusercontent.com/mobile-dev-inc/Maestro/main/CHANGELOG.md (2.12.0 section) — scroll `speed` 0–100 validation, `assertScreenshot` diff location, Android/iOS/Web fixes, `maestro cloud --priority`
- https://raw.githubusercontent.com/mobile-dev-inc/Maestro/main/CHANGELOG.md (Unreleased section, checked 2026-11-26) — `check-syntax` multi-file/`--format json`/exit codes 0-1-2 and breaking stdout/summary/referenced-file changes
- https://raw.githubusercontent.com/mobile-dev-inc/Maestro/main/CHANGELOG.md (Unreleased section, checked 2026-11-27) — restored new-version notice via GitHub releases + `MAESTRO_DISABLE_UPDATE_CHECK`; Android `maestro record` video truncation fix
- https://raw.githubusercontent.com/mobile-dev-inc/Maestro/main/CHANGELOG.md (2.13.0 section, checked 2026-11-28) — iOS >60-level hierarchy, iOS 26+ photo pickers, notifications-alert auto-tap timing, iOS 27 `clearState` associated-domains re-verify (+~5 s), Xcode 27.1 runner → iOS 15.0, `maestro record` folder creation, `maestro cloud` warnings, log4j 2.25.5
- https://raw.githubusercontent.com/mobile-dev-inc/Maestro/main/CHANGELOG.md (2.14.0 section, checked 2026-12-15; tag not yet published) — `maestro login` no longer prints token (use `MAESTRO_CLOUD_API_KEY`), WebView 148+ devtools hierarchy fix, loopback-only driver/login, web `css` perf + Selenium 4.54.0, one-line transport failures in JUnit, Cloud `disableAnimations` defaults removed
- https://github.com/bitrise-steplib/bitrise-step-maestro-test (README + step.yml, tags to 1.2.0, checked 2026-12-04) and https://bitrise.io/changelog/new-maestro-test-step/26570 — official Bitrise Maestro Test Step: inputs, flaky reattempts, quarantine, sharding, one-device constraint
