---
name: maestro-element-harvest
description: Lấy TOÀN BỘ selector (testID/text) của app mobile NHANH trong 1 lần, cache vĩnh viễn — hết cảnh dò element chậm mỗi lần build flow. Use when "lấy element chậm", "dò selector lâu", trước khi build nhiều Maestro flow, hoặc app chưa có element map.
triggers:
  - "lấy element chậm"
  - "dò selector lâu"
  - "harvest element"
  - "element map"
  - "lấy toàn bộ element trước khi chạy"
  - "build nhiều flow maestro"
scope: mobile-automation, maestro, android, ios, element-discovery
---

# Maestro Element Harvest — Lấy Hết Selector 1 Lần, Cache Vĩnh Viễn

## Nguyên tắc gốc (đọc kỹ dòng này)

**Element discovery là chi phí MỘT LẦN.** Cái làm bạn thấy "chậm" là **trả chi phí đó lặp lại**:
re-login mỗi flow, re-dump mỗi màn, re-parse blob JSON vào context. Cách đúng: **harvest 1 lần →
cache ra `ELEMENT_MAP.md` → không bao giờ dump lại.** Từ đó build flow = chi phí dump 0.

> Nếu bạn đang dò element *trong lúc* build flow thứ N → SAI. Harvest hết TRƯỚC, rồi build từ map.

---

## 4 nút thắt tốc độ (đo thực tế, The Client Book / RN Expo)

| Nút thắt | Vì sao chậm | Fix |
|---|---|---|
| **Dump 300–620KB/màn** | `maestro hierarchy` serialize cả a11y tree RN; đọc cả blob vào context = tốn giây + token | Dump ra **file**, `grep` testID trên đĩa — KHÔNG đọc blob vào context |
| **Re-login mỗi lần dò** | `clearState`/login = 30–40s | 1 WARM session: login 1 lần, các dump sau **không launchApp/clearState** |
| **Tap lại nav mỗi màn** | đi Home→tab→sub-screen lặp lại | **Deep link** nhảy thẳng, hoặc chain nhiều dump trong 1 flow |
| **waitForAnimationToEnd × N** | screenshot-loop 200ms+/call | disable animation ADB trước; dùng `assertVisible` thay chờ |

---

## Quy trình harvest (1 warm session → cả app)

### Bước 0 — Chuẩn bị 1 lần
```bash
adb shell settings put global window_animation_scale 0
adb shell settings put global transition_animation_scale 0
adb shell settings put global animator_duration_scale 0
adb shell settings put secure autofill_service null   # tắt Samsung Pass/autofill chèn dialog
```
⚠️ USB, không wireless — Maestro gọi adb hàng trăm lần/dump, wireless ~2× trễ. Xem `[[maestro-speed-optimization]]`.

### Bước 1 — Login MỘT lần (flow có launchApp)
Chạy `_setup/login.yaml` tới Home. Để app **parked** — đừng kill.

### Bước 2 — Nav + dump NHIỀU màn bằng script, KHÔNG relaunch
Flow nav không có `launchApp`/`clearState` → bám session đang chạy. Cần `jq`.

```bash
#!/usr/bin/env bash
# App already logged in and parked on Home. Args: <tap id>=<screen name>=<id that proves the screen>
set -uo pipefail
: "${APP_ID:?set APP_ID}"
mkdir -p dumps
for spec in "$@"; do
  IFS='=' read -r tap screen anchor <<<"$spec"
  [ -n "$tap" ] && [ -n "$screen" ] && [ -n "$anchor" ] || { echo "BAD SPEC: $spec" >&2; exit 2; }
  out="dumps/$screen.json"; rm -f "$out"
  flow=$(mktemp --suffix=.yaml 2>/dev/null || echo "${TMPDIR:-/tmp}/nav-$$.yaml")
  printf 'appId: %s\n---\n- tapOn: { id: "%s" }\n- assertVisible: { id: "%s" }\n' "$APP_ID" "$tap" "$anchor" >"$flow"
  maestro test --no-reinstall-driver "$flow" </dev/null >"dumps/$screen.log" 2>&1
  rc=$?; rm -f "$flow"
  [ $rc -eq 0 ] || { echo "NAV FAILED: $screen (see dumps/$screen.log)" >&2; exit 1; }
  maestro hierarchy --no-reinstall-driver </dev/null >"$out.tmp" \
    && jq -e --arg a "$anchor" '[.. | objects | ."resource-id"? // empty] | any(. == $a or endswith("/" + $a))' "$out.tmp" >/dev/null 2>&1 \
    || { echo "BAD DUMP: $screen ($out.tmp is not JSON, or has no id $anchor)" >&2; exit 1; }
  mv "$out.tmp" "$out"; echo "ok $screen"
done
```
```bash
APP_ID=com.olivia.mobile.staging bash harvest.sh \
  tab-crm=crm=clients-search  clients-add=crm-create=client-name  tab-forms=forms=forms-list
```
Mỗi `tap id` phải thấy được từ màn **trước đó** trong danh sách. Nhiều thiết bị: thêm `--device <id>` ngay sau `maestro`.

Script dừng (exit 1) thay vì lưu map sai khi: nav fail, không có thiết bị, dump không phải JSON, hoặc vẫn đang ở màn cũ.
Vòng lặp không kiểm tra sẽ dump **màn cũ dưới tên màn mới** mà không báo gì.

⚠ Các cách KHÔNG chạy được trên CLI 2.14.0:
- `maestro test - <<EOF` → `Flow path does not exist: …/-`. Phải ghi ra file tạm.
- `- maestro hierarchy > x.json` viết trong YAML → `Invalid Command`. Đây là lệnh shell, không phải lệnh flow.
- `maestro hierarchy` khi không có thiết bị: in menu chọn thiết bị **ra stdout (vào file JSON)** rồi chờ nhập. Luôn thêm `</dev/null`.
- `--compact` xuất **CSV**, không phải JSON; `jq` và lệnh grep JSON sẽ không ra gì.

`--no-reinstall-driver`: mặc định mỗi lần gọi `test`/`hierarchy` đều cài lại driver. Nếu driver lỗi, chạy 1 lần không có cờ này.

### Bước 3 — Trích selector TRÊN ĐĨA (không đọc blob vào context)
```bash
#!/usr/bin/env bash
# One line per selector: screen, count on that screen, id, text, hint
set -euo pipefail
for f in dumps/*.json; do
  jq -r --arg s "$(basename "$f" .json)" '
    [.. | objects | .attributes? // empty
      | {id: (."resource-id" // ""), text: (.text // ""), hint: (.hintText // ""), a11y: (.accessibilityText // "")}
      | select(.id + .text + .hint + .a11y != "")]
    | group_by(if .id != "" then ["id", .id] else ["other", .text, .hint, .a11y] end)[]
    | [$s, "x\(length)", .[0].id, .[0].text, .[0].hint, .[0].a11y] | @tsv' "$f"
done
```
Kết quả (cột: màn, số lần xuất hiện, id, text, hint, accessibilityText):
```
crm   x1  clients-search   Search
crm   x2  row              Nguyen "An"
```
- **`x2` trở lên** = id trùng trên cùng màn: `tapOn: { id }` không đủ, thêm `index:`, `text:` hoặc `below:`.
- `grep '"text"'` bị cắt ở dấu `"` bên trong text, và gộp mọi màn nên mất thông tin id thuộc màn nào/bị trùng.

Chỉ bảng này vào context, KHÔNG phải 600KB JSON.

### Bước 4 — Cache vào `ELEMENT_MAP.md` (artifact bền của project)
Ghi catalog: mỗi module → id chính, input không-testID → placeholder/`below:`, `<uuid>` dynamic →
match bằng `text:`+`below:`. Kèm ngày + build versionCode. **Đây là nguồn build flow — không dump lại.**

---

## Deep link — bỏ luôn bước nav (nhanh nhất)
Nếu app có scheme (vd `olivia://`), nhảy thẳng vào màn cần thay vì tap nav:
```yaml
appId: com.olivia.mobile.staging
---
- openLink: "olivia://clients/new"   # thẳng tới form, bỏ Home→tab→add
- assertVisible: { id: "client-name" }
```
Chạy flow này xong mới gọi `maestro hierarchy` ở shell (như Bước 2).
Xem `[[maestro-test-scaling]]` (deep-link bỏ nav ~70%).

---

## uiautomator KHÔNG dùng cho React Native
`adb shell uiautomator dump` có thể trả tree thiếu/rỗng với app RN/Expo. Không phải vì "render canvas": RN dùng native view và
đưa `testID` vào `resource-id`, nên tree rỗng thường là màn chưa load xong hoặc thiếu `testID`; kiểm tra hai điều này trước.
**Luôn `maestro hierarchy`** — đúng a11y tree Maestro dùng, testID hiện ra. Container rỗng cả trong
hierarchy (bug Maestro đã biết) → fallback `text:`/relative/screenshot.

---

## Khi nào HỎI thay vì dò
Capability không lộ trong 1–2 probe ("Delete ở đâu?", "flow đặt lịch thế nào?") → **hỏi người biết app**.
Dò mù N cách là nút thắt lớn nhất. Xem `[[ask-when-stuck]]`, `[[feedback_maestro-element-discovery-efficiency]]`.

---

## Checklist harvest (làm theo đúng thứ tự)
1. [ ] Disable animation + autofill (ADB), USB
2. [ ] Login 1 lần, để app parked
3. [ ] Chain nav+dump nhiều màn trong warm session, dump ra **file**
4. [ ] Deep link cho màn nào có scheme (bỏ nav)
5. [ ] `extract.sh` trên đĩa, xem dòng `x2`+ — không đọc blob vào context
6. [ ] Ghi `ELEMENT_MAP.md` (id + placeholder + uuid rule + build version)
7. [ ] Build flow TỪ map — không dump lại

## Anti-pattern (từng mắc → đừng lặp)
- ❌ Dò element ngay trước mỗi flow → login lại N lần
- ❌ Đọc cả `hierarchy` 600KB vào context để tìm 1 id
- ❌ `uiautomator dump` cho RN → tree rỗng, tưởng app hỏng
- ❌ Full-suite rerun để verify 1 selector — chạy canary 1 flow thôi

Liên quan: `[[maestro-studio]]` (§Element discovery), `[[maestro-speed-optimization]]`, `[[maestro-test-scaling]]`.

## Sources
- https://github.com/mobile-dev-inc/maestro/blob/cli-2.14.0/maestro-cli/src/main/java/maestro/cli/command/PrintHierarchyCommand.kt (`--compact` = CSV, cài lại driver mặc định)
- https://github.com/mobile-dev-inc/maestro/releases/tag/cli-2.14.0 — các lỗi lệnh ở trên đã chạy thử. Script được thử với cây hierarchy thật từ Chromium và một `maestro` giả lập; **chưa chạy trên thiết bị Android/iOS**.
- https://github.com/facebook/react-native/blob/main/packages/react-native/ReactAndroid/src/main/java/com/facebook/react/uimanager/ReactAccessibilityDelegate.kt (`testID` → `viewIdResourceName`)
