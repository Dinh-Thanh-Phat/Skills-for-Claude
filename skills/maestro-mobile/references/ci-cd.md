# Maestro CI/CD Integration

## GitHub Actions — Maestro Cloud

```yaml
# .github/workflows/maestro-cloud.yml
name: Maestro Cloud Tests
on: [push, pull_request]

jobs:
  test-android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build APK
        run: ./gradlew assembleDebug

      - name: Run Maestro Tests on Cloud
        uses: mobile-dev-inc/maestro-github-action@v1
        with:
          api-key: ${{ secrets.MAESTRO_CLOUD_API_KEY }}
          app-file: app/build/outputs/apk/debug/app-debug.apk
          flows-dir: maestro/flows/
          async: false                    # wait for results

  test-ios:
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v4

      - name: Build IPA
        run: |
          xcodebuild archive \
            -scheme MyApp \
            -destination 'generic/platform=iOS Simulator' \
            -archivePath MyApp.xcarchive
          xcodebuild -exportArchive \
            -archivePath MyApp.xcarchive \
            -exportPath ./build \
            -exportOptionsPlist ExportOptions.plist

      - name: Run Maestro Tests on Cloud
        uses: mobile-dev-inc/maestro-github-action@v1
        with:
          api-key: ${{ secrets.MAESTRO_CLOUD_API_KEY }}
          app-file: build/MyApp.ipa
          flows-dir: maestro/flows/
```

## GitHub Actions — Local (No Cloud, Android Emulator)

```yaml
# .github/workflows/maestro-local.yml
name: Maestro Local Tests
on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Enable KVM
        run: |
          echo 'KERNEL=="kvm", GROUP="kvm", MODE="0666"' | sudo tee /etc/udev/rules.d/99-kvm4all.rules
          sudo udevadm control --reload-rules
          sudo udevadm trigger --name-match=kvm

      - name: Install Maestro
        run: curl -Ls "https://get.maestro.mobile.dev" | bash

      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          java-version: 17
          distribution: temurin

      - name: Build APK
        run: ./gradlew assembleDebug

      - name: Start Emulator & Run Tests
        uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 33
          target: google_apis
          arch: x86_64
          profile: pixel_6
          disable-animations: true
          script: |
            ~/.maestro/bin/maestro test \
              --format junit \
              --output test-results.xml \
              maestro/flows/

      - name: Publish Test Results
        uses: mikepenz/action-junit-report@v4
        if: always()
        with:
          report_paths: test-results.xml

      - name: Upload Artifacts
        uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: maestro-artifacts
          path: test-artifacts/
```

## GitHub Actions — Local (macOS iOS Simulator)

```yaml
# .github/workflows/maestro-ios.yml
name: Maestro iOS Tests
on: [push]

jobs:
  test-ios:
    runs-on: macos-14

    steps:
      - uses: actions/checkout@v4

      - name: Select Xcode
        run: sudo xcode-select -s /Applications/Xcode_15.4.app

      - name: Install Maestro
        run: curl -Ls "https://get.maestro.mobile.dev" | bash

      - name: Create iOS Simulator
        run: |
          UDID=$(xcrun simctl create "CI-iPhone" "iPhone 15" "iOS-17-4")
          xcrun simctl boot $UDID
          xcrun simctl bootstatus $UDID -b
          echo "SIM_UDID=$UDID" >> $GITHUB_ENV

      - name: Build & Install App
        run: |
          xcodebuild \
            -scheme MyApp \
            -destination "id=$SIM_UDID" \
            -derivedDataPath DerivedData \
            build
          xcrun simctl install $SIM_UDID \
            DerivedData/Build/Products/Debug-iphonesimulator/MyApp.app

      - name: Run Maestro Tests
        run: |
          ~/.maestro/bin/maestro test \
            --format junit \
            --output test-results.xml \
            --env SIM_UDID=$SIM_UDID \
            maestro/flows/

      - name: Upload Results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: maestro-results
          path: |
            test-results.xml
            test-artifacts/
```

## GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - test

maestro-android:
  stage: test
  image: ubuntu:22.04
  services:
    - name: budtmo/docker-android:emulator_14.0
      alias: android-emulator
  variables:
    ANDROID_SERIAL: "emulator-5554"
  before_script:
    - apt-get update && apt-get install -y curl
    - curl -Ls "https://get.maestro.mobile.dev" | bash
    - export PATH="$HOME/.maestro/bin:$PATH"
  script:
    - adb wait-for-device
    - adb install app-debug.apk
    - maestro test --format junit --output results.xml maestro/flows/
  artifacts:
    reports:
      junit: results.xml
    paths:
      - test-artifacts/
    when: always
```

## Maestro Cloud CLI (Direct)

```bash
# Upload and run on Maestro Cloud
maestro cloud \
  --apiKey $MAESTRO_CLOUD_API_KEY \
  --app app.apk \
  maestro/flows/

# Run on specific devices
maestro cloud \
  --apiKey $MAESTRO_CLOUD_API_KEY \
  --device-locale en_US \
  --app app.apk \
  maestro/flows/

# Get results as JUnit XML
maestro cloud \
  --apiKey $MAESTRO_CLOUD_API_KEY \
  --format junit \
  --output results.xml \
  --app app.apk \
  maestro/flows/
```

## Retry Strategy for Flaky Tests

```yaml
# maestro test with retries
maestro test --retry-on-failure 2 flows/    # retry each failing test up to 2x

# Or in CI, retry the whole step:
# GitHub Actions
- name: Run Maestro
  uses: nick-fields/retry@v3
  with:
    timeout_minutes: 10
    max_attempts: 2
    command: maestro test maestro/flows/
```

## Bitrise — Official `maestro-test` Step (Nov 2026)

Bitrise now ships an official **Maestro Test** Step (steplib `maestro-test`, tags up to 1.2.0) —
no custom script needed. It installs the CLI, installs the app, runs `maestro test` on an
**already-booted** device, and exports per-flow screenshots / `startRecording` videos / logs to the
Test Reports page plus a zipped output folder. Add `deploy-to-bitrise-io` after it.

```yaml
workflows:
  maestro-android:
    steps:
    - android-build: { inputs: [ { module: app }, { variant: debug } ] }
    - avd-manager:   { inputs: [ { api_level: 34 }, { tag: google_apis }, { abi: x86_64 } ] }
    - maestro-test:
        inputs:
        - app_path: $BITRISE_APK_PATH          # iOS: $BITRISE_APP_DIR_PATH after xcode-build-for-simulator
        - flow_path: .maestro                  # files or folders, one per line; folder config.yaml is honoured
        - include_tags: smoke
        - exclude_tags: flaky
        - maestro_version: 2.13.0              # pin explicitly — see gotchas
        - num_flaky_test_attempts: "1"         # 0–10, reruns ONLY failed flows
    - deploy-to-bitrise-io: {}
```

Sharding across VMs: Pipeline `parallel: N` + tag flows `shard0..shardN-1` and set
`include_tags: shard$BITRISE_IO_PARALLEL_INDEX` (and a per-shard `test_name`).

**Gotchas (from the Step's own docs):**

| Gotcha | What to do |
|---|---|
| Fails if **zero or more than one** device of the app's platform is running | One emulator/simulator per VM; parallelise with Pipeline workflows, not multiple AVDs |
| `.aab` cannot be installed on an emulator | Run **Export Universal APK** first, pass its `$BITRISE_APK_PATH` |
| Default `maestro_version` is the Step's *tested* version (2.11.0 at 1.2.0), behind CLI 2.13.0 | Pin the version you run locally; output handling is only guaranteed for the tested version — re-check reports after bumping |
| A flow that fails then passes on rerun is reported **flaky and does not fail the Step** | Treat flaky as a signal, not a pass: review the Test Reports flaky list every run (see `test-rerun-discipline`); keep `num_flaky_test_attempts` low (≤1) |
| Reruns need Maestro ≥2.6.0 and are **silently disabled** when `config.yaml` uses `executionOrder` | Don't combine ordered flows with flaky reattempts — make flows independent instead |
| Quarantine (`$BITRISE_QUARANTINED_TESTS_JSON`) skips folder-discovered flows only on Maestro ≥2.9.0 | Upgrade before relying on quarantine; quarantine is keyed by `<platform>:<flow path>` (e.g. `android:.maestro/login.yaml`), so quarantining on Android doesn't skip iOS |
| Only env vars prefixed `MAESTRO_` reach flows | Name secrets `MAESTRO_USERNAME` → `${MAESTRO_USERNAME}` in YAML |

Outputs: `$MAESTRO_JUNIT_PATH` (JUnit with **every** attempt of a retried flow — dedupe before
counting failures in custom dashboards) and `$MAESTRO_TEST_OUTPUT_ZIP_PATH` (one `attempt-N` folder per run).

Source: https://github.com/bitrise-steplib/bitrise-step-maestro-test (README + step.yml), https://bitrise.io/changelog/new-maestro-test-step/26570

## BrowserStack Integration

```bash
# Upload app
APP_URL=$(curl -u "$BS_USER:$BS_KEY" \
  -X POST "https://api-cloud.browserstack.com/app-automate/upload" \
  -F "file=@app.apk" | jq -r '.app_url')

# Run Maestro flows on BrowserStack
maestro cloud \
  --apiKey $MAESTRO_CLOUD_API_KEY \
  --app $APP_URL \
  maestro/flows/
```

## Flow Selection: Negation Globs (2.9.0+)

The `flows` key in `config.yaml` accepts glob patterns and, as of Maestro 2.9.0, a `!`-prefixed
pattern to exclude matching files — useful for running a broad CI sweep while carving out one
known-flaky or environment-specific flow without maintaining a separate tag:

```yaml
# .maestro/config.yaml
flows:
  - 'subFolder/*'
  - 'anotherSubfolder/**'
  - '!anotherSubfolder/helper.yaml'   # exclude — at least one non-'!' pattern is still required
includeTags:
  - smoke
excludeTags:
  - flaky
```

Negation and tags solve different problems: `!pattern` excludes by *file path* (a helper/shared
flow that shouldn't run standalone, a suite that lives in a subfolder but isn't ready for CI),
while `includeTags`/`excludeTags` excludes by *flow metadata* regardless of location. Prefer tags
for "skip this category everywhere"; prefer negation globs for "skip this specific file/folder".

## Environment Management

```bash
# .maestro/config.yaml — default environment
env:
  APP_ID: com.example.app
  API_URL: https://staging.api.example.com
  TEST_EMAIL: qa-${random}@test.com

# Override per environment
maestro test --env API_URL=https://prod.api.example.com flows/

# Multiple env files
maestro test --env-file .env.staging flows/
```
