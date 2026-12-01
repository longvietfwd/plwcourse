# Bài 13 (Phần A) — Debug với UI Mode, Trace Viewer, Screenshot, Video; HTML Report và Allure Report
# Lesson 13 (Part A) — Debugging with UI Mode, Trace Viewer, Screenshots, Video; HTML Report and Allure Report

> 🎯 **Mục tiêu / Goal:** Khi một test bị đỏ, em biết **đọc lỗi theo thứ tự nào**, dùng **công cụ nào** để tìm ra nguyên nhân thật sự (chứ không đoán mò), và biết **trình bày kết quả** cho cả team qua HTML Report / Allure Report — mà không làm lộ mật khẩu.
> *When a test fails, you will know in which order to read the evidence, which tool finds the real root cause, and how to present results through HTML/Allure reports without leaking secrets.*

> ℹ️ Đây là tài liệu đọc (documentation-only). Mọi đoạn code nằm trong khối code để em đọc và tự gõ lại trong project của mình.
> *This is a reading document; code lives inside code blocks for you to type into your own project.*

---

## Mục lục / Table of contents

- [0. Bức tranh tổng thể / The big picture](#0-bức-tranh-tổng-thể--the-big-picture)
- [1. Đọc lỗi trên Terminal trước / Read the terminal error first](#1-đọc-lỗi-trên-terminal-trước--read-the-terminal-error-first)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Giải phẫu một báo lỗi / Anatomy of a failure](#12-giải-phẫu-một-báo-lỗi--anatomy-of-a-failure)
  - [1.3 Ba loại lỗi kinh điển / Three classic errors](#13-ba-loại-lỗi-kinh-điển--three-classic-errors)
  - [1.4 Ứng dụng thực tế / Real-world usage](#14-ứng-dụng-thực-tế--real-world-usage)
  - [1.5 Best Practices](#15-best-practices)
- [2. Đọc Trace Viewer để tìm nguyên nhân lỗi / Root-causing with Trace Viewer](#2-đọc-trace-viewer-để-tìm-nguyên-nhân-lỗi--root-causing-with-trace-viewer)
- [3. Chạy và xem lại test với UI Mode / Running and replaying tests in UI Mode](#3-chạy-và-xem-lại-test-với-ui-mode--running-and-replaying-tests-in-ui-mode)
- [4. Screenshot, Video và debug từng bước / Screenshots, video and step-by-step debugging](#4-screenshot-video-và-debug-từng-bước--screenshots-video-and-step-by-step-debugging)
- [5. HTML Report có sẵn của Playwright / Playwright's built-in HTML report](#5-html-report-có-sẵn-của-playwright--playwrights-built-in-html-report)
- [6. Cài đặt Allure Report / Installing Allure Report](#6-cài-đặt-allure-report--installing-allure-report)
- [7. Đọc Allure Report / Reading an Allure Report](#7-đọc-allure-report--reading-an-allure-report)
- [8. Dọn kết quả cũ và giữ bí mật trong report / Cleaning old results and keeping secrets out of reports](#8-dọn-kết-quả-cũ-và-giữ-bí-mật-trong-report--cleaning-old-results-and-keeping-secrets-out-of-reports)
- [9. Tổng kết & quy trình debug chuẩn / Summary & standard debug workflow](#9-tổng-kết--quy-trình-debug-chuẩn--summary--standard-debug-workflow)
- [Bài tập & Phỏng vấn / Practice & Interview](#bài-tập--phỏng-vấn--practice--interview)

---

## 0. Bức tranh tổng thể / The big picture

Hãy tưởng tượng em là **bác sĩ**. Bệnh nhân (test) báo "đau" (fail). Bác sĩ giỏi không mổ ngay, mà:

1. **Hỏi triệu chứng** → đọc lỗi trên Terminal (rẻ nhất, nhanh nhất).
2. **Chụp X-quang** → mở Trace Viewer (xem lại từng hành động, DOM, network).
3. **Theo dõi trực tiếp** → UI Mode / `--debug` / `page.pause()` (quan sát khi test đang chạy).
4. **Ảnh và video** → Screenshot / Video (bằng chứng trực quan).
5. **Viết bệnh án** → HTML Report / Allure Report (chia sẻ cho cả team, quản lý, lưu lịch sử).

*Think of yourself as a doctor: ask about symptoms (terminal), take an X-ray (trace), observe live (UI mode/debugger), take photos (screenshots/video), then write a medical record (reports).*

| Công cụ / Tool | Khi nào dùng / When | Chạy ở đâu / Where | Chi phí / Cost |
|---|---|---|---|
| Terminal output | Luôn luôn, đầu tiên / Always, first | Local + CI | 0 |
| Trace Viewer | Lỗi khó, lỗi chỉ xảy ra trên CI / Hard or CI-only failures | Local + CI (file `trace.zip`) | Trung bình (dung lượng file) |
| UI Mode | Viết/sửa test hằng ngày / Daily authoring & fixing | Chỉ local / Local only | Thấp |
| `--debug`, `page.pause()` | Muốn dừng lại từng bước / Step-by-step | Chỉ local / Local only | Thấp |
| Screenshot / Video | Bằng chứng trực quan / Visual evidence | Local + CI | Video tốn dung lượng nhất |
| HTML Report | Xem kết quả 1 lần chạy / One run's results | Local + CI artifact | Thấp |
| Allure Report | Báo cáo cho team/QA lead, phân loại, lịch sử / Team reporting, history | CI + hosting | Cần cài thêm |

---

## 1. Đọc lỗi trên Terminal trước / Read the terminal error first

### 1.1 Kiến thức nền tảng / Foundations

**Terminal output** là đoạn chữ Playwright in ra sau khi chạy `npx playwright test`. Với reporter mặc định khi chạy local (`list`), mỗi test fail sẽ có một khối báo lỗi gồm: tên test, thông điệp lỗi, *call log*, đoạn code bị lỗi và danh sách file đính kèm.
*Terminal output is the text Playwright prints after a run; each failed test gets a block with the title, error message, call log, code frame and attachments.*

**Tại sao phải đọc Terminal trước?** Vì 70–80% lỗi có thể hiểu ngay từ đây trong vài giây: sai locator, sai text mong đợi, timeout. Mở Trace Viewer hay UI Mode tốn thời gian hơn — chỉ dùng khi Terminal chưa đủ thông tin.
*Why first? Most failures are understandable from the terminal in seconds; heavier tools are for when it is not enough.*

Ví dụ đời thường: xe không nổ máy → em nhìn đồng hồ báo xăng trước, chứ không tháo động cơ ngay.

**Phân biệt các khái niệm dễ nhầm / Easily-confused concepts:**

| Khái niệm / Term | Nghĩa / Meaning | Mặc định / Default |
|---|---|---|
| **Test timeout** | Tổng thời gian cho *cả một test* (kể cả hooks `beforeEach`). *Total time for one test.* | 30 000 ms |
| **Expect timeout** | Thời gian một web-first assertion (`toHaveText`, `toBeVisible`…) được phép retry. *Retry budget for one assertion.* | 5 000 ms |
| **Action timeout** | Thời gian cho một hành động (`click`, `fill`…). *Time for one action.* | 0 = không giới hạn riêng, bị chặn bởi test timeout |
| **Navigation timeout** | Thời gian cho `page.goto`, `waitForURL`. | 0 = theo test timeout |

👉 Vì action timeout mặc định là 0, một `click` vào locator không tồn tại sẽ chờ **đến hết test timeout** (30 s) rồi mới báo lỗi. Đó là lý do em hay thấy dòng `Test timeout of 30000ms exceeded`.
*Because actionTimeout defaults to 0, a click on a missing element waits until the whole test times out.*

### 1.2 Giải phẫu một báo lỗi / Anatomy of a failure

Lệnh chạy / Command:

```powershell
npx playwright test tests/crm/login.spec.ts --project=chromium
```

Kết quả mẫu / Sample output:

```text
Running 3 tests using 2 workers

  ✓  1 [chromium] › tests/crm/login.spec.ts:8:7 › CRM Login › hiển thị form đăng nhập (1.4s)
  ✘  2 [chromium] › tests/crm/login.spec.ts:15:7 › CRM Login › đăng nhập thành công (30.0s)
  ✓  3 [chromium] › tests/crm/login.spec.ts:28:7 › CRM Login › link quên mật khẩu (1.1s)

  1) [chromium] › tests/crm/login.spec.ts:15:7 › CRM Login › đăng nhập thành công ──────────────────

    Test timeout of 30000ms exceeded.

    Error: locator.click: Test timeout of 30000ms exceeded.
    Call log:
      - waiting for getByRole('button', { name: 'Sign in' })


      18 |     await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
      19 |     await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
    > 20 |     await page.getByRole('button', { name: 'Sign in' }).click();
         |                                                         ^
      21 |     await expect(page).toHaveTitle('Dashboard');
      22 |   });
      23 |

        at D:\Playwright-Course\tests\crm\login.spec.ts:20:57

    attachment #1: screenshot (image/png) ──────────────────────────────────────────────────────────
    test-results\crm-login-CRM-Login-đăng-nhập-thành-công-chromium\test-failed-1.png
    ─────────────────────────────────────────────────────────────────────────────────────────────────

    attachment #2: trace (application/zip) ─────────────────────────────────────────────────────────
    test-results\crm-login-CRM-Login-đăng-nhập-thành-công-chromium\trace.zip
    Usage:

        npx playwright show-trace test-results\crm-login-CRM-Login-đăng-nhập-thành-công-chromium\trace.zip

    ─────────────────────────────────────────────────────────────────────────────────────────────────

  1 failed
    [chromium] › tests/crm/login.spec.ts:15:7 › CRM Login › đăng nhập thành công ───────────────────
  2 passed (33.2s)
```

**Đọc từng dòng / Line-by-line reading:**

| # | Dòng / Line | Ý nghĩa / Meaning |
|---|---|---|
| 1 | `Running 3 tests using 2 workers` | Số test và số process chạy song song. *Test count and parallel workers.* |
| 2 | `✓` / `✘` | Pass / Fail. Thời gian `(30.0s)` ≈ test timeout → dấu hiệu "chờ một thứ không bao giờ xuất hiện". *30.0s ≈ timeout → waiting for something that never appeared.* |
| 3 | `1) [chromium] › file:15:7 › describe › title` | Project (trình duyệt), file:dòng:cột, tên `describe` và tên test. *Project, file:line:col, describe and test title.* |
| 4 | `Error: locator.click: ...` | **Hành động nào** bị lỗi (`locator.click`) và **vì sao** (hết thời gian). *Which action failed and why.* |
| 5 | `Call log:` | Nhật ký những gì Playwright đã cố làm. Ở đây chỉ có `waiting for ...` → **không tìm thấy phần tử nào** khớp. *What Playwright tried; only "waiting for" means nothing ever matched.* |
| 6 | `> 20 \| ...` và `^` | Dòng code gây lỗi, dấu `^` chỉ đúng cột. *Code frame pointing at the failing call.* |
| 7 | `at ...login.spec.ts:20:57` | Stack trace — với Page Object, dòng này có thể trỏ vào file POM, đọc các dòng `at` tiếp theo để thấy test nào gọi. *With POM, follow the `at` lines up to the calling test.* |
| 8 | `attachment #1/#2` | Ảnh chụp và trace được lưu (nếu config bật). Copy lệnh `show-trace` để mở. *Saved evidence; copy the show-trace command.* |
| 9 | `1 failed / 2 passed` | Tổng kết. Trên CI còn có thể có `flaky` (fail rồi pass khi retry). *Summary; CI may also show "flaky".* |

✅ **Kết luận ca này / Diagnosis:** Nút thật trên trang CRM tên là **"Login"**, không phải "Sign in". Sửa: `getByRole('button', { name: 'Login' })`.

### 1.3 Ba loại lỗi kinh điển / Three classic errors

#### Ví dụ 1 (đơn giản) — Locator timeout / Locator never found

```text
Error: locator.fill: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByLabel('Email')
```

| Dấu hiệu / Clue | Suy luận / Reasoning |
|---|---|
| Chỉ có `waiting for` | Không có phần tử nào khớp locator. *Zero matches.* |
| `getByLabel('Email')` | `getByLabel` mặc định khớp **một phần, không phân biệt hoa thường**... vậy tại sao không thấy? → Có thể **sai trang** (chưa `goto`, bị redirect) hoặc label thật là thứ khác. *Substring match failed → maybe wrong page.* |

Các nguyên nhân phổ biến / Common causes: sai text, sai trang (URL), phần tử nằm trong iframe, phần tử bị ẩn, trang chưa đăng nhập nên bị chuyển về `/admin/authentication`.

Nếu Call log có thêm dòng như dưới đây thì **đã tìm thấy** phần tử nhưng nó **chưa sẵn sàng** (actionability):

```text
Call log:
  - waiting for getByRole('button', { name: 'Save' })
  -   locator resolved to <button disabled type="submit" class="btn btn-primary">Save</button>
  - attempting click action
  -   waiting for element to be visible, enabled and stable
  -   element is not enabled
  - retrying click action
```

→ Nút **Save** đang `disabled` (ví dụ form thiếu trường bắt buộc *Company*). Lỗi nằm ở dữ liệu nhập, không phải locator.
*The element was found but is disabled — the problem is the input data, not the locator.*

#### Ví dụ 2 (trung bình) — Strict mode violation

**Strict mode** = mỗi locator khi thực hiện hành động phải khớp **đúng 1 phần tử**. Nếu khớp 2+ phần tử, Playwright từ chối đoán và báo lỗi ngay (không chờ timeout).
*Strict mode: an action's locator must resolve to exactly one element; otherwise Playwright fails immediately instead of guessing.*

```text
Error: locator.click: Error: strict mode violation: getByRole('link', { name: 'Customers' }) resolved to 2 elements:
    1) <a href="https://crm.anhtester.com/admin/clients">…</a> aka getByRole('link', { name: 'Customers', exact: true })
    2) <a href="#" class="dropdown-toggle">…</a> aka getByRole('link', { name: 'Customers Groups' })

Call log:
  - waiting for getByRole('link', { name: 'Customers' })

  > 12 |   await page.getByRole('link', { name: 'Customers' }).click();
```

*(Ví dụ minh họa — số phần tử thực tế tùy trạng thái trang. / Illustrative; actual matches depend on the page.)*

| Phần / Part | Ý nghĩa / Meaning |
|---|---|
| `resolved to 2 elements` | Có 2 phần tử khớp → mơ hồ. *Ambiguous.* |
| `1) <a ...>` | HTML rút gọn của từng phần tử. *Shortened HTML of each match.* |
| `aka getByRole(...)` | **Gợi ý locator duy nhất** do Playwright đề xuất — thường copy được luôn. *Playwright's suggested unique locator — often copy-pasteable.* |

Cách sửa / Fixes (theo thứ tự ưu tiên):
1. `exact: true` → `getByRole('link', { name: 'Customers', exact: true })`.
2. Thu hẹp phạm vi → `page.locator('#side-menu').getByRole('link', { name: 'Customers', exact: true })`.
3. ❌ Tránh `.first()` / `.nth(0)` chỉ để "cho qua" — nó che giấu sự mơ hồ, mai sau thứ tự đổi là test click nhầm.

#### Ví dụ 3 (nâng cao) — Assertion mismatch

```text
Error: expect(locator).toHaveText(expected) failed

Locator:  locator('#clients tbody tr').first().locator('td').nth(1)
Expected: "Auto Company 1764183600412"
Received: "Auto Company 1764183598107"
Timeout:  5000ms

Call log:
  - Expect "toHaveText" with timeout 5000ms
  - waiting for locator('#clients tbody tr').first().locator('td').nth(1)
    9 × locator resolved to <td>…</td>
      - unexpected value "Auto Company 1764183598107"
```

| Phần / Part | Ý nghĩa / Meaning |
|---|---|
| `expect(locator).toHaveText(expected) failed` | Assertion nào fail. *Which matcher failed.* |
| `Expected` vs `Received` | So sánh từng ký tự. Ở đây **chỉ khác phần timestamp** → test đã gọi `Date.now()` **hai lần** (một lần khi điền form, một lần khi kiểm tra). Sửa: tạo tên **một lần**, lưu vào biến, dùng lại. (Lưu ý: `toHaveText` đã tự chuẩn hóa khoảng trắng, nên khác biệt thường là nội dung thật.) *Only the timestamp differs → `Date.now()` was called twice; generate once and reuse.* |
| `9 × locator resolved to` | Playwright đã **retry 9 lần** trong 5 s, lần nào cũng thấy phần tử nhưng text sai → không phải lỗi "chậm", mà là **giá trị thật sự khác**. *Retried 9 times, element always found but text always wrong → real mismatch, not slowness.* |
| `Timeout: 5000ms` | Expect timeout, không phải test timeout. |

Một biến thể hay gặp / A common variant:

```text
Error: expect(locator).toBeVisible() failed

Locator:  getByText('Customer added successfully')
Expected: visible
Received: <element(s) not found>
Timeout:  5000ms
```

`<element(s) not found>` → thông báo toast có thể đã biến mất trước khi kiểm tra, hoặc text thật khác (ví dụ "Customer added successfully." có dấu chấm — `getByText` mặc định khớp một phần nên chỗ này vẫn khớp; khi dùng `exact: true` thì không).

Với so sánh object/array (`toEqual`) Terminal in **diff** với `-` (Expected) và `+` (Received):

```text
Error: expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 1

  Object {
-   "status": 200,
+   "status": 401,
  }
```

### 1.4 Ứng dụng thực tế / Real-world usage

Trong POM, stack trace trỏ vào **file Page Object**, không phải file test. Hãy đọc tất cả dòng `at`:

```text
Error: locator.click: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('button', { name: 'Sign in' })

    at LoginPage.login (D:\Playwright-Course\pages\LoginPage.ts:17:43)
    at D:\Playwright-Course\tests\crm\customers.spec.ts:9:5
```

→ Dòng 1: lỗi trong `LoginPage.login` (file POM, dòng 17). Dòng 2: test gọi nó ở `customers.spec.ts:9`.

❌ **Code chưa tốt / Bad** — lỗi trả về vô nghĩa:

```ts
// ❌ Không có thông điệp, dùng isVisible() (không retry) rồi so true/false
const ok = await page.locator('.alert-success').isVisible();
expect(ok).toBe(true);
```

Terminal chỉ in: `Expected: true  Received: false` → không biết locator nào, không biết đã chờ bao lâu.

✅ **Code tốt / Good** — web-first assertion + thông điệp tùy chỉnh:

```ts
// ✅ Retry tự động, lỗi in rõ locator + custom message
await expect(
  page.getByText('Customer added successfully'),
  'Toast thành công phải hiện sau khi lưu khách hàng / success toast after save',
).toBeVisible();
```

Lỗi sẽ in `Error: Toast thành công phải hiện ... ` kèm Locator, Expected/Received và Call log.

Dùng `test.step` để Terminal (và report) cho biết **bước nghiệp vụ** nào fail:

```ts
import { test, expect } from '@playwright/test';

test('tạo khách hàng mới / create customer', async ({ page }) => {
  await test.step('Mở form New Customer', async () => {
    await page.goto('/admin/clients/client');
  });
  await test.step('Lưu khách hàng', async () => {
    await page.getByLabel('Company').fill(`Auto Company ${Date.now()}`);
    await page.getByRole('button', { name: 'Save' }).click();
  });
});
```

### 1.5 Best Practices

| ❌ Lỗi người mới / Beginner mistake | ✅ Cách đúng / Fix |
|---|---|
| Đọc mỗi dòng cuối `1 failed` rồi mở code sửa lung tung | Đọc theo thứ tự: **Error → Call log → code frame → attachments** |
| Thấy timeout là tăng `timeout: 120000` | Timeout là *triệu chứng*; tìm xem chờ cái gì (Call log) |
| Sửa strict mode bằng `.first()` | Dùng `exact: true` hoặc thu hẹp phạm vi (scope) |
| `expect(await locator.textContent()).toBe('x')` | `await expect(locator).toHaveText('x')` (có retry, lỗi rõ) |
| Chạy cả suite 200 test để thử lại 1 test | `npx playwright test login.spec.ts:15` hoặc `--last-failed` |

**Senior để ý / What Seniors watch for:**
- Thời gian test fail ≈ đúng 30.0 s → chờ vô hạn; fail sau 5 s → assertion; fail ngay lập tức → strict mode / lỗi JS.
- Lỗi chỉ xảy ra trên 1 project (`[webkit]`) → khác biệt trình duyệt, không phải logic.
- `flaky` trong summary → không được bỏ qua; đây là nợ kỹ thuật.
- Đặt `expect: { timeout }` và `actionTimeout` hợp lý trong config để lỗi xuất hiện sớm, rõ ràng (ví dụ `actionTimeout: 10_000`) thay vì luôn chờ hết 30 s.

Lệnh hữu ích / Handy commands:

```powershell
npx playwright test --last-failed          # chỉ chạy lại các test vừa fail / rerun last failures
npx playwright test tests/crm/login.spec.ts:15   # chạy 1 test theo dòng / one test by line
npx playwright test -g "đăng nhập"         # lọc theo tên / filter by title
npx playwright test -x                     # dừng ở lỗi đầu tiên / stop at first failure
npx playwright test --reporter=line        # output gọn hơn / more compact output
```

---

## 2. Đọc Trace Viewer để tìm nguyên nhân lỗi / Root-causing with Trace Viewer

### 2.1 Kiến thức nền tảng / Foundations

**Trace** là một file `trace.zip` ghi lại **toàn bộ diễn biến** của test: từng hành động, ảnh chụp DOM (snapshot) trước/trong/sau mỗi hành động, network, console, source code. **Trace Viewer** là ứng dụng để mở và "tua lại" file đó.
*A trace is a `trace.zip` recording every action, DOM snapshots before/after each action, network, console and source. The Trace Viewer replays it.*

Ví dụ đời thường: **hộp đen máy bay**. Máy bay gặp sự cố ở xa (CI server), mình không ngồi trên đó, nhưng hộp đen cho phép tái hiện từng giây.
*Like an airplane's black box: you were not on the CI machine, but you can replay every second.*

**Trace khác Video thế nào? / Trace vs Video:**

| | Trace | Video |
|---|---|---|
| Nội dung | DOM snapshot **tương tác được** (inspect được element), network, console, code | Chỉ là hình ảnh `.webm` |
| Pick locator trên snapshot | ✅ | ❌ |
| Xem request/response API | ✅ | ❌ |
| Thấy animation mượt | Không hẳn (snapshot rời rạc + filmstrip) | ✅ |
| Dung lượng | Trung bình | Lớn |

👉 Trace gần như luôn **mạnh hơn** video để tìm nguyên nhân. Video hữu ích để người không chuyên (BA, PM) xem.

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

**Các chế độ trace / Trace modes** (option `use.trace`):

| Giá trị / Value | Ý nghĩa / Meaning | Dùng khi / Use when |
|---|---|---|
| `'off'` | Không ghi. *No trace.* | Mặc định / Default |
| `'on'` | Ghi mọi test. *Every test.* | Debug local ngắn hạn (nặng!) |
| `'retain-on-failure'` | Ghi mọi test, **chỉ giữ file khi fail**. *Record all, keep only failures.* | Local / CI không retry |
| `'on-first-retry'` | Chỉ ghi ở **lần retry đầu tiên**. *Only on first retry.* | CI có `retries` (khuyến nghị của Playwright) |
| `'on-all-retries'` | Ghi ở mọi lần retry. | Lỗi flaky khó bắt |
| `'retain-on-first-failure'` | Ghi, chỉ giữ ở lần chạy đầu nếu fail. | CI muốn trace của lần fail đầu tiên |

#### Ví dụ 1 (đơn giản) — bật trace bằng dòng lệnh / Enable via CLI

```powershell
npx playwright test tests/crm/login.spec.ts --trace on
```

1. `--trace on` ghi đè giá trị `trace` trong config cho lần chạy này. *Overrides the config for this run.*
2. Kết quả / Result: mỗi test có file `test-results\<tên-test>\trace.zip`.

#### Ví dụ 2 (trung bình) — cấu hình trong `playwright.config.ts`

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  retries: process.env.CI ? 2 : 0,
  use: {
    baseURL: 'https://crm.anhtester.com',
    trace: process.env.CI ? 'on-first-retry' : 'retain-on-failure',
  },
});
```

| Dòng / Line | Giải thích / Explanation |
|---|---|
| `retries: process.env.CI ? 2 : 0` | Trên CI retry 2 lần; local không retry. *Retry twice on CI.* |
| `trace: process.env.CI ? ... : ...` | CI: chỉ ghi khi retry (tiết kiệm). Local: ghi mọi test nhưng chỉ giữ cái fail. |

Kết quả mong đợi: chạy local một test fail → Terminal in `attachment #N: trace (application/zip)` và lệnh `npx playwright show-trace ...`.

> ⚠️ Với `'on-first-retry'` mà `retries: 0` thì **không bao giờ có trace**. Đây là lỗi cấu hình rất hay gặp.
> *With `on-first-retry` and `retries: 0` you never get a trace.*

#### Ví dụ 3 (nâng cao) — mở trace / Opening a trace

```powershell
# Cách 1: mở bằng app local / local app
npx playwright show-trace "test-results\crm-login-CRM-Login-đăng-nhập-thành-công-chromium\trace.zip"

# Cách 2: mở từ HTML report → click test → mục "Traces" / from the HTML report
npx playwright show-report

# Cách 3: kéo thả file vào https://trace.playwright.dev
```

- **trace.playwright.dev** là trang web tĩnh, xử lý file **ngay trong trình duyệt của em** (không upload lên server theo tài liệu Playwright). Tuy vậy, với công ty có chính sách bảo mật chặt, hãy ưu tiên `show-trace` local.
  *trace.playwright.dev processes the file locally in your browser; still, prefer `show-trace` under strict corporate policies.*
- Có thể ghi trace thủ công cho script không dùng test runner:

```ts
import { chromium } from '@playwright/test';

const browser = await chromium.launch();
const context = await browser.newContext();
await context.tracing.start({ screenshots: true, snapshots: true, sources: true }); // bắt đầu ghi
const page = await context.newPage();
await page.goto('https://book.anhtester.com/');
await context.tracing.stop({ path: 'trace-manual.zip' }); // lưu file / save
await browser.close();
```

1. `tracing.start(...)`: `screenshots` = filmstrip, `snapshots` = DOM snapshot, `sources` = mã nguồn.
2. `tracing.stop({ path })`: dừng và ghi file zip.
3. Kết quả: `trace-manual.zip` mở được bằng `show-trace`.

### 2.3 Các khu vực trong Trace Viewer / Trace Viewer panes & tabs

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ Timeline (filmstrip ảnh chụp theo thời gian / screenshot strip)          │
├───────────────┬──────────────────────────────────────────────────────────┤
│ Actions       │  Snapshot:  [Action] [Before] [After]                    │
│ Metadata      │  (DOM có thể inspect bằng DevTools, có nút Pick locator) │
│               │                                                          │
│ • goto        │                                                          │
│ • fill        ├──────────────────────────────────────────────────────────┤
│ • click  ✘    │ Locator | Call | Log | Errors | Console | Network |      │
│               │ Source | Attachments                                     │
└───────────────┴──────────────────────────────────────────────────────────┘
```

| Khu vực / Area | Cho em biết gì / What it tells you |
|---|---|
| **Actions** | Danh sách hành động theo thứ tự, thời gian từng bước; action fail có màu đỏ. *Ordered actions with durations.* |
| **Metadata** | Trình duyệt, viewport, thời gian chạy, base URL. |
| **Timeline** | Filmstrip; rê chuột để xem màn hình tại thời điểm đó; kéo chọn khoảng để lọc. |
| **Snapshot: Before / Action / After** | DOM **trước**, **tại thời điểm** (có chấm đỏ chỗ click), **sau** hành động. |
| **Locator** (Pick locator) | Chọn phần tử trên snapshot → Playwright gợi ý locator; gõ locator để thử highlight. |
| **Call** | Tham số hành động: locator, giá trị `fill`, thời gian, strict… ⚠️ giá trị gõ vào (kể cả password) hiển thị ở đây. |
| **Log** | Call log chi tiết (giống Terminal): waiting, scrolling, retry… |
| **Errors** | Thông điệp lỗi và vị trí. |
| **Console** | `console.log` / lỗi JavaScript của trang và của test. |
| **Network** | Request/response: URL, status, header, body. Rất hữu ích để thấy API trả 500/401. |
| **Source** | Mã nguồn test với dòng đang chạy được highlight. |
| **Attachments** | Ảnh/file đính kèm (`testInfo.attach`, screenshot so sánh...). |

**Quy trình đọc trace 5 bước / 5-step trace reading routine:**
1. Mở tab **Errors** → biết lỗi gì.
2. Click action đỏ trong **Actions** → xem **Before / After** snapshot: phần tử có ở đó không? Có bị popup che không?
3. Mở **Log** → Playwright chờ gì, retry mấy lần.
4. Mở **Network** quanh thời điểm đó → API có lỗi không (4xx/5xx, chậm)?
5. Mở **Console** → trang có lỗi JS không?

### 2.4 Ứng dụng thực tế / Real-world usage

Tình huống: test "Tạo khách hàng" trên CRM pass ở local, fail trên CI với `expect(...).toBeVisible()` cho dòng khách hàng mới trong bảng.

```ts
// pages/CustomersPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class CustomersPage {
  readonly searchBox: Locator;
  readonly table: Locator;

  constructor(private readonly page: Page) {
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
    this.table = page.locator('#clients');
  }

  async goto() {
    await this.page.goto('/admin/clients');
  }

  async search(company: string) {
    await this.searchBox.fill(company);
    // DataTables gọi API lọc phía server → chờ bảng hiển thị dòng khớp
    await expect(this.table.getByRole('row').filter({ hasText: company })).toBeVisible();
  }
}
```

Mở trace của lần retry đầu tiên trên CI:
- **Network**: request `POST .../admin/clients/table` trả về **200** nhưng mất 6 s (server demo chậm).
- **Log**: `9 × locator resolved to 0 elements` → bảng chưa có dữ liệu khi hết 5 s expect timeout.
- **Kết luận**: không phải lỗi locator, mà là server chậm hơn expect timeout.

❌ **Code chưa tốt / Bad:**

```ts
await customers.searchBox.fill(company);
await page.waitForTimeout(8000); // ❌ đoán mò thời gian, luôn chậm 8 s dù server nhanh
```

✅ **Code tốt / Good:**

```ts
await customers.searchBox.fill(company);
await expect(
  customers.table.getByRole('row').filter({ hasText: company }),
).toBeVisible({ timeout: 15_000 }); // ✅ chờ "tối đa" 15 s cho riêng bước chậm này, xong sớm thì đi tiếp
```

Tại sao tốt: chỉ nới timeout đúng chỗ có bằng chứng (từ trace) là chậm; xong sớm thì đi tiếp ngay.

### 2.5 Best Practices

| ❌ Sai / Mistake | ✅ Đúng / Fix |
|---|---|
| `trace: 'on'` trên CI cho 500 test → artifact vài GB | `'on-first-retry'` hoặc `'retain-on-failure'` |
| `on-first-retry` nhưng `retries: 0` | Bật `retries` trên CI, hoặc dùng `retain-on-failure` |
| Chỉ nhìn snapshot "After" | So sánh **Before** và **After**; xem cả **Network/Console** |
| Upload trace có token lên ticket công khai | Trace chứa cookie, header, giá trị `fill` → coi trace là **dữ liệu nhạy cảm** (xem mục 8) |

**Senior để ý:** trace là bằng chứng chính cho lỗi chỉ-xảy-ra-trên-CI; luôn cấu hình CI upload thư mục `test-results/` (hoặc `playwright-report/`) làm artifact với thời hạn lưu ngắn (ví dụ 7–14 ngày).

---

## 3. Chạy và xem lại test với UI Mode / Running and replaying tests in UI Mode

### 3.1 Kiến thức nền tảng / Foundations

**UI Mode** là giao diện đồ họa của Playwright Test: danh sách test bên trái, bấm ▶ để chạy, và sau khi chạy em có **trải nghiệm giống Trace Viewer ngay lập tức** (timeline, snapshot, network, console) — cộng thêm **watch mode** và **Pick locator**.
*UI Mode is a graphical runner: list of tests, run buttons, a trace-viewer-like replay after each run, plus watch mode and a locator picker.*

Ví dụ đời thường: Trace Viewer là xem lại **băng ghi hình trận đấu**; UI Mode là ngồi **phòng điều khiển** — vừa ra lệnh đá lại, vừa xem replay.

| | UI Mode (`--ui`) | Debug mode (`--debug`) | Trace Viewer |
|---|---|---|---|
| Mục đích | Viết & chạy lại test nhanh | Dừng từng bước (breakpoint) | Phân tích sau khi chạy |
| Chạy test | ✅ | ✅ | ❌ (chỉ xem) |
| Watch mode | ✅ | ❌ | ❌ |
| Bước từng lệnh | ❌ (xem lại sau) | ✅ (Step over) | ❌ |
| Dùng trên CI | ❌ | ❌ | ✅ (mở file từ CI) |

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản)

```powershell
npx playwright test --ui
```

Kết quả: một cửa sổ mở ra, sidebar liệt kê file → describe → test. Bấm ▶ cạnh một test để chạy; ✓ xanh / ✘ đỏ hiện bên cạnh.

#### Ví dụ 2 (trung bình) — lọc và watch / Filter and watch

```powershell
npx playwright test tests/crm --ui --project=chromium
```

1. `tests/crm` → chỉ nạp test trong thư mục này.
2. `--project=chromium` → chỉ project chromium (có thể đổi trong mục **Projects** của UI).
3. Trong UI: ô **Filter** lọc theo tên/tag (`@smoke`), lọc theo trạng thái (passed/failed/skipped).
4. Bấm biểu tượng **👁 (Watch)** cạnh một test/file → mỗi lần em **lưu file** test, UI tự chạy lại test đó.
   *Click the eye icon: saving the file reruns the test automatically.*

Kết quả: sửa locator trong VS Code, Ctrl+S, test chạy lại trong vài giây.

#### Ví dụ 3 (nâng cao) — Pick locator, timeline, tab

Sau khi chạy test:
- **Timeline** phía trên: rê chuột để xem màn hình tại từng thời điểm; vùng màu tương ứng từng action.
- Click một action → xem **Before/After** snapshot như Trace Viewer; có các tab **Locator, Source, Call, Log, Errors, Console, Network, Attachments**.
- Bấm **Pick locator** (biểu tượng mục tiêu) → rê lên snapshot, click vào nút **Login** → ô locator hiện `getByRole('button', { name: 'Login' })` → copy vào code.
- Gõ thử locator vào ô đó (ví dụ `getByLabel('Password')`) → phần tử khớp được highlight trên snapshot. Đây là cách **thử locator mà không phải chạy lại test**.
- Nút **pop-out** mở snapshot ra cửa sổ riêng để dùng DevTools.

Các tuỳ chọn khác / Other options:

```powershell
npx playwright test --ui-port=0              # mở UI Mode trên trình duyệt (port ngẫu nhiên) / serve in a browser tab
npx playwright test --ui-host=0.0.0.0 --ui-port=8080   # cho máy khác truy cập (cẩn thận bảo mật!)
```

### 3.3 Ứng dụng thực tế / Real-world usage

Quy trình sửa test POM `LoginPage` trên CRM với UI Mode:

```ts
// pages/LoginPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly email: Locator;
  readonly password: Locator;
  readonly loginButton: Locator;

  constructor(private readonly page: Page) {
    this.email = page.getByLabel('Email Address');
    this.password = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('/admin/authentication');
    await expect(this.page.getByRole('heading', { name: 'Login' })).toBeVisible();
  }

  async login(user: string, pass: string) {
    await this.email.fill(user);
    await this.password.fill(pass);
    await this.loginButton.click();
  }
}
```

```ts
// tests/crm/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/LoginPage';

test('đăng nhập CRM thành công / CRM login succeeds @smoke', async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await expect(page).toHaveURL(/\/admin\/?$/);
  await expect(page).toHaveTitle('Dashboard');
});
```

1. `npx playwright test tests/crm --ui`, bật 👁 watch cho `login.spec.ts`.
2. Test fail ở `loginButton.click` → click action đỏ → **Before** snapshot cho thấy nút tên "Login".
3. Pick locator → copy `getByRole('button', { name: 'Login' })` → sửa trong `LoginPage.ts` → lưu → test tự chạy lại → xanh.

❌ **Code chưa tốt / Bad:** copy locator từ DevTools Chrome (`#wrapper > div > form > div:nth-child(5) > button`) — giòn, dễ gãy.
✅ **Code tốt / Good:** dùng locator Playwright gợi ý từ Pick locator (`getByRole`, `getByLabel`) và đặt **trong Page Object** để sửa một chỗ.

### 3.4 Best Practices

- ❌ Bật watch cho **cả thư mục 100 test** → mỗi lần lưu chạy lại hết. ✅ Watch đúng file/test đang sửa.
- ❌ Dùng UI Mode trên CI. ✅ UI Mode chỉ cho local; CI dùng reporter + trace.
- ❌ Mở `--ui-host=0.0.0.0` trên mạng công ty khi test có đăng nhập thật → người khác xem được snapshot chứa dữ liệu. ✅ Chỉ dùng localhost.
- Senior: nhớ rằng UI Mode chạy `globalSetup`/setup project; nếu test phụ thuộc setup project (đăng nhập), hãy bật project `setup` trong mục Projects hoặc dùng dependencies.

---

## 4. Screenshot, Video và debug từng bước / Screenshots, video and step-by-step debugging

### 4.1 Kiến thức nền tảng / Foundations

- **Screenshot (ảnh chụp màn hình)**: ảnh PNG/JPEG của trang hoặc một phần tử tại một thời điểm. *A still image of the page or an element.*
- **Video**: file `.webm` ghi lại toàn bộ phiên trình duyệt của test. *A recording of the whole browser session.*
- **Debug từng bước / Step-by-step debugging**: chạy test **có giao diện**, dừng lại ở từng lệnh trong **Playwright Inspector** để quan sát. *Run headed and pause at each action in the Playwright Inspector.*

Ví dụ đời thường: screenshot = **ảnh chụp hiện trường**, video = **camera an ninh**, `--debug` = **xem quay chậm từng khung hình khi đang diễn ra**.

| Khái niệm | Khác với | Điểm khác / Difference |
|---|---|---|
| `page.screenshot()` | `expect(page).toHaveScreenshot()` | Cái đầu chỉ **chụp lưu**; cái sau là **visual regression assertion** (so sánh với ảnh gốc) — sẽ học ở bài khác. |
| `screenshot: 'only-on-failure'` (config) | `page.screenshot()` (code) | Config chụp **tự động cuối test**; code chụp **tại bước em chọn**. |
| `--debug` | `page.pause()` | `--debug` dừng **từ đầu** mọi test; `page.pause()` dừng **tại đúng dòng** đó. |
| `--headed` | `--debug` | `--headed` chỉ hiện trình duyệt, chạy liền một mạch; `--debug` hiện + dừng + mở Inspector. |

### 4.2 Screenshot — Cú pháp / Syntax

#### Ví dụ 1 (đơn giản) — chụp toàn trang / Full page

```ts
import { test } from '@playwright/test';

test('chụp trang chủ Book / screenshot Book home', async ({ page }) => {
  await page.goto('https://book.anhtester.com/');
  await page.screenshot({ path: 'screenshots/book-home.png', fullPage: true });
});
```

1. `path`: nơi lưu file (thư mục tự tạo). *Output path.*
2. `fullPage: true`: chụp **cả trang cuộn được**, không chỉ phần nhìn thấy (viewport). *Whole scrollable page.*
3. Kết quả: `screenshots/book-home.png` — ảnh dài từ đầu đến cuối trang.

#### Ví dụ 2 (trung bình) — chụp một phần tử + che dữ liệu nhạy cảm / Element + masking

```ts
import { test, expect } from '@playwright/test';

test('chụp form đăng nhập và che password / mask password', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill('demo.user@example.com');
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);

  const form = page.locator('form').filter({ has: page.getByRole('button', { name: 'Login' }) });
  await form.screenshot({
    path: 'screenshots/login-form.png',
    mask: [page.getByLabel('Email Address'), page.getByLabel('Password')],
    maskColor: '#FF00FF',
    animations: 'disabled',
  });
});
```

| Dòng | Giải thích |
|---|---|
| `form = page.locator('form').filter({ has: ... })` | Chọn đúng form chứa nút Login. |
| `form.screenshot(...)` | **Locator screenshot**: chỉ chụp vùng của phần tử đó. *Only that element's box.* |
| `mask: [...]` | Danh sách locator sẽ bị **phủ hộp màu** trong ảnh. *Overlay boxes over these elements.* |
| `maskColor` | Màu hộp che (mặc định hồng `#FF00FF`). |
| `animations: 'disabled'` | Dừng animation CSS để ảnh ổn định. |

Kết quả: ảnh form với 2 ô input bị phủ màu hồng — không lộ email/mật khẩu (dù type=password vốn hiện dấu chấm, độ dài vẫn có thể lộ).

#### Ví dụ 3 (nâng cao) — đính kèm ảnh vào report / Attach to report

```ts
import { test } from '@playwright/test';

test('đính kèm ảnh danh sách sách / attach book list', async ({ page }, testInfo) => {
  await page.goto('https://book.anhtester.com/');
  const buffer = await page.screenshot({ fullPage: true }); // không có path → trả về Buffer
  await testInfo.attach('book-list', { body: buffer, contentType: 'image/png' });
});
```

1. Bỏ `path` → `screenshot()` trả về `Buffer`, không ghi file rác.
2. `testInfo.attach(name, { body, contentType })` → ảnh xuất hiện trong **HTML Report** và **Allure Report** (allure-playwright tự chuyển attachment).
3. Kết quả: report của test có mục Attachments → "book-list".

Cấu hình tự động / Automatic config:

```ts
// playwright.config.ts (trích / excerpt)
use: {
  screenshot: 'only-on-failure',        // 'off' | 'on' | 'only-on-failure'
  // hoặc dạng object (bản mới) / or object form:
  // screenshot: { mode: 'only-on-failure', fullPage: true },
},
```

### 4.3 Video — Cú pháp / Syntax

```ts
// playwright.config.ts (trích / excerpt)
use: {
  video: 'retain-on-failure',           // 'off' | 'on' | 'retain-on-failure' | 'on-first-retry'
  // video: { mode: 'retain-on-failure', size: { width: 1280, height: 720 } },
},
```

| Giá trị | Ý nghĩa |
|---|---|
| `'off'` | Không quay (mặc định). |
| `'on'` | Quay mọi test — tốn dung lượng. |
| `'retain-on-failure'` | Quay mọi test, xóa video của test pass. |
| `'on-first-retry'` | Chỉ quay lần retry đầu. |

Lấy đường dẫn video trong code / Video path in code:

```ts
test('video path', async ({ page }) => {
  await page.goto('https://book.anhtester.com/');
  const video = page.video();               // null nếu video tắt / null when disabled
  console.log(await video?.path());         // file chỉ hoàn chỉnh sau khi context đóng
});
```

> Video được ghi xong khi **browser context đóng** (cuối test). Đừng cố mở file trong lúc test đang chạy.
> *The video is finalized when the context closes.*

### 4.4 Debug từng bước / Step-by-step debugging

#### Ví dụ 1 (đơn giản) — `--debug`

```powershell
npx playwright test tests/crm/login.spec.ts:6 --debug
```

1. `:6` → chỉ debug test ở dòng 6 (nên luôn thu hẹp).
2. `--debug` → chạy **headed**, `timeout` = 0 (không bị timeout khi dừng lâu), mở **Playwright Inspector** và dừng trước action đầu tiên.
3. Trong Inspector: **Resume (F8)** chạy tiếp, **Step over (F10)** chạy từng lệnh, **Pick locator** chọn phần tử trên trang thật, xem **Call log** từng bước; phần tử sắp thao tác được highlight trên trình duyệt.

#### Ví dụ 2 (trung bình) — `page.pause()` dừng đúng chỗ

```ts
test('debug form khách hàng / debug customer form', async ({ page }) => {
  await page.goto('/admin/clients/client');
  await page.getByLabel('Company').fill(`Auto Company ${Date.now()}`);
  await page.pause(); // ⏸ dừng tại đây, mở Inspector / pause here
  await page.locator('button[data-id="country"]').click();
});
```

1. Chạy `npx playwright test --headed` (hoặc `--debug`). Theo tài liệu Playwright, `page.pause()` cần chế độ **có giao diện** (headed) mới mở Inspector. Dù vậy **đừng để quên trong code commit** — người khác chạy headed sẽ bị treo test.
2. Kết quả: trình duyệt dừng sau khi điền Company; em tự click thử dropdown Country, thử locator trong Inspector.

#### Ví dụ 3 (nâng cao) — biến môi trường PWDEBUG & VS Code

```powershell
# PowerShell
$env:PWDEBUG = "1"; npx playwright test tests/crm/login.spec.ts; Remove-Item Env:PWDEBUG

# Chế độ console: mở DevTools, có object `playwright` trong Console để thử locator
$env:PWDEBUG = "console"; npx playwright test tests/crm/login.spec.ts; Remove-Item Env:PWDEBUG
```

| Lệnh | Giải thích |
|---|---|
| `$env:PWDEBUG = "1"` | Tương đương `--debug` (Inspector, headed, không timeout). Cú pháp PowerShell; bash là `PWDEBUG=1 npx ...`. |
| `PWDEBUG=console` | Mở DevTools; gõ `playwright.$('text=Login')`, `playwright.inspect(...)`, `playwright.locator(...)` trong Console để thử. |
| `Remove-Item Env:PWDEBUG` | Xóa biến để lần chạy sau không bị debug. |

**VS Code extension "Playwright Test for VS Code"** (Microsoft):
- Tab **Testing** liệt kê test; nút ▶ chạy, nút 🐞 **Debug Test** dừng tại **breakpoint VS Code** (chấm đỏ cạnh số dòng) — xem được giá trị biến TypeScript.
- Tuỳ chọn **Show browser**, **Show trace viewer**, **Pick locator**, **Record new / Record at cursor** ngay trong sidebar.
- Lỗi hiển thị **inline** ngay dòng code fail.

| | `--debug` / Inspector | VS Code debugger |
|---|---|---|
| Dừng ở | Action Playwright | Mọi dòng TS (breakpoint) |
| Xem biến JS/TS | ❌ | ✅ |
| Pick locator | ✅ | ✅ (qua extension) |

### 4.5 Ứng dụng thực tế / Real-world usage

Tình huống: chọn Country bằng bootstrap-select trên form New Customer bị fail; muốn ảnh bằng chứng đúng lúc mở dropdown.

❌ **Code chưa tốt / Bad:**

```ts
await page.locator('button[data-id="country"]').click();
await page.screenshot({ path: 'debug.png' });           // ❌ tên cố định, bị ghi đè giữa các test/worker
await page.waitForTimeout(3000);                         // ❌ chờ cứng
await page.pause();                                      // ❌ quên xóa → test treo khi chạy headed
```

✅ **Code tốt / Good** (POM + attach + không chờ cứng):

```ts
// pages/NewCustomerPage.ts
import { type Page, type TestInfo, expect } from '@playwright/test';

export class NewCustomerPage {
  constructor(private readonly page: Page) {}

  async selectCountry(country: string, testInfo?: TestInfo) {
    await this.page.locator('button[data-id="country"]').click();
    const menu = this.page.locator('.dropdown-menu.open, .dropdown-menu.show').filter({ hasText: country });
    await expect(menu).toBeVisible();
    if (testInfo) {
      await testInfo.attach(`country-dropdown-${country}`, {
        body: await menu.screenshot(),
        contentType: 'image/png',
      });
    }
    await menu.getByText(country, { exact: true }).click();
  }
}
```

Tại sao tốt: chờ bằng assertion; ảnh đính kèm vào đúng test trong report (không tranh chấp file giữa các worker); không có `pause()` bị quên.

> ℹ️ Class CSS của menu bootstrap-select (`.dropdown-menu.open` / `.show`) tùy phiên bản — hãy dùng Pick locator kiểm tra DOM thật trước khi dùng.

### 4.6 Best Practices

- ❌ `video: 'on'` + `screenshot: 'on'` + `trace: 'on'` trên CI → chậm và tốn chỗ. ✅ `retain-on-failure` / `on-first-retry`.
- ❌ Lưu ảnh vào đường dẫn cố định. ✅ `testInfo.outputPath('name.png')` (thư mục riêng từng test) hoặc `testInfo.attach`.
- ❌ Commit `page.pause()`. ✅ Dùng ESLint rule / code review để bắt; hoặc chỉ dùng `--debug`.
- ❌ Chụp màn hình có thông tin khách hàng thật, mật khẩu. ✅ Dùng `mask`.
- Senior: ưu tiên **trace** hơn video; video chủ yếu để người ngoài kỹ thuật hiểu bug. Giữ `screenshot: 'only-on-failure'` gần như luôn bật vì rẻ.

---

## 5. HTML Report có sẵn của Playwright / Playwright's built-in HTML report

### 5.1 Kiến thức nền tảng / Foundations

**Reporter** là "người viết biên bản" kết quả test. Playwright có sẵn nhiều reporter: `list`, `line`, `dot`, `html`, `json`, `junit`, `blob`, `github`. **HTML Report** là một trang web tĩnh (thư mục `playwright-report/`) cho phép lọc, tìm, xem lỗi, ảnh, video, trace của **một lần chạy**.
*A reporter writes the run's results. The HTML reporter produces a static website for one run with filters, errors, screenshots, videos and traces.*

| Reporter | Đầu ra | Dùng khi |
|---|---|---|
| `list` | Mỗi test 1 dòng trên Terminal | Local (mặc định khi không chạy CI) |
| `dot` | Mỗi test 1 ký tự | CI (mặc định khi `CI` được set) |
| `line` | 1 dòng cập nhật liên tục | Suite lớn |
| `html` | Website `playwright-report/` | Xem chi tiết, chia sẻ artifact |
| `junit` | XML | Tích hợp Jenkins/Azure DevOps |
| `json` | JSON | Tự xử lý dữ liệu |
| `blob` | Zip để **merge** từ nhiều shard | CI chạy sharding |

**HTML Report vs Allure Report:** HTML report có sẵn, zero-config, rất tốt cho dev/QA xem lỗi; **không có lịch sử/xu hướng (trend)** qua nhiều lần chạy, không phân nhóm theo epic/feature. Allure mạnh về phân loại, lịch sử, dashboard cho quản lý.

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản)

```powershell
npx playwright test --reporter=html
npx playwright show-report
```

1. Chạy test với reporter html → tạo `playwright-report/index.html`.
2. `show-report` mở server local (mặc định `http://localhost:9323`) và mở trình duyệt.
   *Opening `index.html` directly by double-click may break trace viewing; use `show-report`.*

#### Ví dụ 2 (trung bình) — cấu hình nhiều reporter

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  reporter: [
    ['list'],
    ['html', { outputFolder: 'playwright-report', open: 'never' }],
    ['junit', { outputFile: 'results/junit.xml' }],
  ],
});
```

| Dòng | Giải thích |
|---|---|
| `['list']` | Vẫn thấy kết quả trên Terminal. |
| `outputFolder` | Thư mục HTML (mặc định `playwright-report`). ⚠️ Không được đặt trùng/trong `outputDir` (`test-results`) vì `test-results` bị xóa đầu mỗi lần chạy. |
| `open: 'never'` | `'always'` \| `'never'` \| `'on-failure'` (mặc định `on-failure` → tự mở browser khi có test fail; trên CI nên `never`). |
| `junit` | Thêm XML cho công cụ CI. |

Kết quả: Terminal in danh sách test; sau đó có `playwright-report/index.html` và `results/junit.xml`.

#### Ví dụ 3 (nâng cao) — làm report giàu thông tin / Rich report

```ts
import { test, expect } from '@playwright/test';

test.describe('Book API', () => {
  test('lấy danh sách sách / list books', {
    tag: ['@api', '@smoke'],
    annotation: { type: 'issue', description: 'https://jira.example.com/browse/BOOK-12' },
  }, async ({ request }, testInfo) => {
    const response = await test.step('GET /api/book?limit=5', async () => {
      return request.get('https://book.anhtester.com/api/book', { params: { limit: 5, page: 1 } });
    });

    await test.step('Kiểm tra status & dữ liệu', async () => {
      expect(response.status()).toBe(200);
      const body = await response.json();
      expect(Array.isArray(body.list)).toBe(true);
      await testInfo.attach('response.json', {
        body: JSON.stringify(body, null, 2),
        contentType: 'application/json',
      });
    });
  });
});
```

1. `tag` → report có nhãn `@api` `@smoke`, lọc được bằng ô search `@smoke`.
2. `annotation` → hiển thị dưới tên test (link issue).
3. `test.step` → report hiển thị cây bước có thời gian; bước fail được đánh dấu đỏ.
4. `testInfo.attach` → response JSON xem được trong report.

Trong HTML report em sẽ thấy: thanh lọc **All / Passed / Failed / Flaky / Skipped**, ô search (`@tag`, `p:chromium`, `s:failed`...), từng test có **Errors**, **Test Steps**, **Attachments**, **Screenshots**, **Videos**, **Traces** (bấm vào mở Trace Viewer ngay trong report).

Các lệnh khác:

```powershell
npx playwright show-report my-report-folder          # mở report ở thư mục khác
npx playwright show-report --port 9400               # đổi port
npx playwright merge-reports --reporter html ./all-blob-reports   # gộp blob từ nhiều shard (CI)
```

### 5.3 Ứng dụng thực tế / Real-world usage

Config "chuẩn công ty" cho suite CRM + Book:

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  outputDir: 'test-results',
  retries: process.env.CI ? 2 : 0,
  reporter: process.env.CI
    ? [['dot'], ['html', { open: 'never' }], ['junit', { outputFile: 'results/junit.xml' }]]
    : [['list'], ['html', { open: 'on-failure' }]],
  use: {
    baseURL: process.env.CRM_URL ?? 'https://crm.anhtester.com',
    trace: process.env.CI ? 'on-first-retry' : 'retain-on-failure',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
```

❌ **Bad:** `reporter: 'html'` duy nhất trên CI → log CI không có gì, phải tải artifact mới biết pass/fail; và `open` mặc định `on-failure` có thể làm job **treo chờ** mở trình duyệt... (Playwright tự không mở khi phát hiện CI, nhưng đừng phụ thuộc vào điều đó).
✅ **Good:** luôn kết hợp 1 reporter Terminal (`dot`/`list`) + `html` với `open: 'never'` trên CI.

### 5.4 Best Practices

- Không commit `playwright-report/`, `test-results/` vào git (thêm vào `.gitignore`).
- Upload `playwright-report/` làm artifact CI với `retention-days` ngắn.
- Đặt tên test & `test.step` bằng **ngôn ngữ nghiệp vụ** → report đọc được bởi người không code.
- Senior: dùng `blob` + `merge-reports` khi sharding; dùng `tag` để lọc report theo smoke/regression.

---

## 6. Cài đặt Allure Report / Installing Allure Report

### 6.1 Kiến thức nền tảng / Foundations

**Allure Report** là một framework báo cáo test mã nguồn mở, độc lập ngôn ngữ (Java, Python, JS...). Nó gồm **2 phần tách biệt**:

1. **Adapter (reporter)** — ở đây là package npm **`allure-playwright`**: trong lúc test chạy, ghi kết quả thô dạng file JSON + attachments vào thư mục **`allure-results/`**.
2. **Allure CLI (report generator)** — đọc `allure-results/` và **sinh ra website** `allure-report/`.

*Allure has two separate parts: the adapter (`allure-playwright`) writes raw JSON results to `allure-results/`; the Allure CLI turns those into an HTML site in `allure-report/`.*

Ví dụ đời thường: adapter là **thư ký ghi biên bản** trong cuộc họp; CLI là **người dàn trang** biên bản thành báo cáo đẹp.

```text
npx playwright test ──► allure-playwright ──► allure-results/*.json (+ png, zip, webm)
                                                    │
                                        allure generate / allure open
                                                    ▼
                                             allure-report/index.html
```

**Hai thế hệ Allure CLI / Two generations of the CLI:**

| | **Allure 3** (mới / new) | **Allure 2** (cũ, phổ biến / classic) |
|---|---|---|
| Viết bằng | TypeScript / Node.js | Java |
| Cài đặt | `npm i -D allure` | `npm i -D allure-commandline` (gói npm bọc file Java), hoặc Scoop/Homebrew/zip |
| Cần Java? | ❌ Không | ✅ Cần Java 8+ (`JAVA_HOME`) |
| Lệnh chính | `allure generate`, `allure open`, `allure run`, `allure watch` | `allure generate`, `allure open`, `allure serve` |
| Cấu hình | File `allurerc.mjs` / `allurerc.js` / JSON | `categories.json`, `environment.properties`, `executor.json` đặt trong `allure-results/` |
| Lịch sử (trend) | `historyPath` trong config (file `.jsonl`) | Copy thư mục `allure-report/history` vào `allure-results/` trước khi generate |
| Giao diện | Report "Awesome" mới, hỗ trợ plugin | Giao diện cổ điển quen thuộc |

> ⚠️ Cả hai package đều cung cấp lệnh tên **`allure`**. **Chỉ cài một trong hai** trong một project để tránh xung đột binary.
> *Both packages expose an `allure` binary; install only one per project.*

> ℹ️ Allure 3 đang phát triển nhanh — tên tùy chọn có thể thay đổi giữa các phiên bản. Khi có khác biệt, hãy tra `npx allure --help` và tài liệu chính thức allurereport.org.
> *Allure 3 evolves quickly; verify options with `npx allure --help` and the official docs.*

`allure-results` và `allure-report` khác nhau thế nào? / Results vs report:

| | `allure-results/` | `allure-report/` |
|---|---|---|
| Ai tạo | `allure-playwright` (lúc test chạy) | Allure CLI (`generate`) |
| Nội dung | Hàng trăm file `*-result.json`, `*-container.json`, attachment | Website tĩnh (`index.html`, JS, CSS, data) |
| Người đọc | Máy | Con người |
| Tự xóa mỗi lần chạy? | ❌ **Không** (phải tự dọn — mục 8) | Ghi đè khi generate (Allure 2 cần `--clean`) |

### 6.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — cài adapter và bật reporter

```powershell
npm i -D allure-playwright allure-js-commons
```

- `allure-playwright`: reporter cho Playwright Test.
- `allure-js-commons`: API để gắn nhãn epic/feature/step... (mục 7). (Thường đã là dependency của `allure-playwright`, nhưng cài trực tiếp để import rõ ràng.)

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  reporter: [
    ['list'],
    ['allure-playwright'],               // ghi vào ./allure-results (mặc định)
  ],
});
```

Chạy thử / Run:

```powershell
npx playwright test
Get-ChildItem allure-results | Select-Object -First 5 Name
```

Kết quả mong đợi / Expected:

```text
Name
----
0b6a6d2c-...-result.json
3f1e9a44-...-container.json
6c2b1e0f-...-attachment.png
...
```

#### Ví dụ 2 (trung bình) — sinh và mở report bằng Allure 3 (không cần Java)

```powershell
npm i -D allure                               # Allure 3 CLI
npx allure generate ./allure-results          # sinh report → ./allure-report (mặc định)
npx allure open ./allure-report               # mở report qua server local
```

| Lệnh | Giải thích |
|---|---|
| `npx allure generate ./allure-results` | Đọc kết quả thô, xuất website. Có thể đổi thư mục đầu ra bằng `-o`/`--output` (hoặc `output` trong `allurerc.mjs`). |
| `npx allure open ./allure-report` | Khởi động web server và mở trình duyệt. **Không mở `index.html` bằng double-click** — trình duyệt chặn load file JSON qua `file://` nên report trống/loading mãi. |
| `npx allure run -- npx playwright test` | Allure 3: chạy test **và** tự sinh report khi xong. |

Ví dụ file cấu hình Allure 3 (tuỳ chọn) / optional config:

```js
// allurerc.mjs
import { defineConfig } from 'allure';

export default defineConfig({
  name: 'CRM & Book — Regression',
  output: './allure-report',
  historyPath: './allure-history.jsonl',   // lưu lịch sử để có trend / keep history for trends
  plugins: {
    awesome: {
      options: { reportName: 'CRM & Book', singleFile: false, reportLanguage: 'en' },
    },
  },
});
```

#### Ví dụ 3 (nâng cao) — Allure 2 (Java) và cấu hình adapter chi tiết

```powershell
java -version                                    # phải có Java 8+ / Java 8+ required
npm i -D allure-commandline                      # Allure 2 CLI (bọc Java)
npx allure generate ./allure-results --clean -o ./allure-report
npx allure open ./allure-report
# hoặc: sinh vào thư mục tạm và mở ngay / or generate to a temp dir and serve
npx allure serve ./allure-results
```

| Lệnh | Giải thích |
|---|---|
| `generate ... --clean -o ./allure-report` | `--clean` xóa report cũ trước khi ghi; `-o` thư mục đầu ra. Thiếu `--clean` mà thư mục đã tồn tại → lỗi. |
| `open` | Server local mở report đã sinh. |
| `serve` | Sinh report vào thư mục tạm + mở luôn (nhanh khi xem local, không giữ lại report). |

Cấu hình adapter đầy đủ hơn:

```ts
// playwright.config.ts (trích)
import * as os from 'node:os';

reporter: [
  ['list'],
  ['html', { open: 'never' }],
  ['allure-playwright', {
    resultsDir: 'allure-results',          // thư mục kết quả thô
    detail: true,                          // ghi cả các bước nội bộ của Playwright (hooks, fixtures)
    suiteTitle: true,                      // dùng tên file/describe làm suite
    environmentInfo: {                     // tab "Environment" — KHÔNG đặt secret ở đây
      os_platform: os.platform(),
      node_version: process.version,
      base_url: process.env.CRM_URL ?? 'https://crm.anhtester.com',
    },
    categories: [                          // phân loại lỗi (Allure 2: categories.json)
      { name: 'Locator / Timeout', messageRegex: '.*(Timeout|waiting for).*' },
      { name: 'Assertion lệch giá trị', messageRegex: '.*expect\\(.*\\).*failed.*' },
    ],
  }],
],
```

| Tùy chọn | Giải thích |
|---|---|
| `resultsDir` | Nơi ghi kết quả thô. |
| `detail` | `true` → hiện cả các bước như `Before Hooks`, fixture; `false` → gọn hơn. |
| `suiteTitle` | Có dùng tên file/describe làm tên suite hay không. |
| `environmentInfo` | Hiện ở widget Environment. ⚠️ Đây là văn bản thuần trong report — tuyệt đối không đưa token/password. |
| `categories` | Nhóm các test fail theo regex thông điệp lỗi → tab **Categories**. |

Thêm script cho tiện / Handy npm scripts (trong `package.json` của em):

```json
{
  "scripts": {
    "test": "playwright test",
    "allure:generate": "allure generate ./allure-results",
    "allure:open": "allure open ./allure-report",
    "report": "npm run allure:generate && npm run allure:open"
  }
}
```

(Với Allure 2 đổi thành `allure generate ./allure-results --clean -o ./allure-report`.)

### 6.3 Ứng dụng thực tế / Real-world usage

❌ **Bad:**

```powershell
npm i -g allure-commandline     # ❌ cài global: máy mỗi người một version, CI không có
start allure-report\index.html  # ❌ mở file:// → report trắng, "Loading..."
```

✅ **Good:**

```powershell
npm i -D allure                 # ✅ version khoá trong package-lock, CI dùng `npm ci` là có
npx allure generate ./allure-results
npx allure open ./allure-report # ✅ mở qua HTTP server
```

Tại sao: phụ thuộc nằm trong `devDependencies` → tái lập được trên mọi máy; mở qua server đúng cách.

### 6.4 Best Practices

- Chỉ cài **một** CLI (Allure 3 *hoặc* Allure 2). Team mới → ưu tiên Allure 3 (không cần Java). Team đã có pipeline Allure 2/Jenkins plugin → giữ Allure 2 cho đồng bộ.
- `allure-results/`, `allure-report/` vào `.gitignore`.
- Dọn `allure-results/` trước mỗi lần chạy (mục 8), nếu không report sẽ trộn kết quả cũ.
- Vẫn giữ HTML reporter của Playwright song song: dev dùng HTML + trace để debug, quản lý xem Allure.

---

## 7. Đọc Allure Report / Reading an Allure Report

### 7.1 Kiến thức nền tảng / Foundations

Allure tổ chức test theo **nhiều chiều**:
- **Behaviors**: phân cấp nghiệp vụ **Epic → Feature → Story** (theo kiểu Agile).
  - *Epic*: mảng lớn (ví dụ "CRM — Quản lý khách hàng").
  - *Feature*: chức năng ("Tạo khách hàng").
  - *Story*: kịch bản người dùng ("Admin tạo khách hàng với Country").
- **Severity (mức độ nghiêm trọng)**: `blocker`, `critical`, `normal`, `minor`, `trivial`.
- **Steps (bước)**: cây các bước bên trong test.
- **Attachments (đính kèm)**: ảnh, JSON, log, video, trace.

*Allure organizes tests by behaviors (Epic → Feature → Story), severity, steps and attachments.*

**Trạng thái / Statuses** — rất hay bị nhầm:

| Trạng thái | Màu | Nghĩa |
|---|---|---|
| **Passed** | Xanh lá | Pass. |
| **Failed** | Đỏ | **Assertion** fail (`expect`) → nghi lỗi **sản phẩm**. *Assertion failure → likely product bug.* |
| **Broken** | Vàng | Lỗi **không phải assertion** (timeout, exception, lỗi code test) → nghi lỗi **test/môi trường**. *Non-assertion error → likely test/env issue.* |
| **Skipped** | Xám | Bị bỏ qua. |
| **Unknown** | Tím | Không xác định. |

> Lưu ý: cách allure-playwright phân loại failed/broken dựa trên loại lỗi; một số timeout của `expect` có thể vẫn tính là failed. Hãy đọc thông điệp lỗi thay vì chỉ nhìn màu.

**Các tab chính / Main sections** (Allure 2; Allure 3 "Awesome" bố cục khác nhưng cùng khái niệm):

| Tab | Xem gì |
|---|---|
| **Overview** | Tổng số, tỉ lệ pass, Environment, Trend (nếu có history), Categories tóm tắt. |
| **Categories** | Lỗi được nhóm theo loại (Product defects / Test defects / categories tự định nghĩa). |
| **Suites** | Theo file / describe. |
| **Graphs** | Biểu đồ trạng thái, severity, thời gian. |
| **Timeline** | Test nào chạy ở worker nào, lúc nào → phát hiện test chậm, song song. |
| **Behaviors** | Cây Epic → Feature → Story. |
| **Packages** | Theo cấu trúc thư mục. |

### 7.2 Cú pháp và cách sử dụng / Syntax & usage

API nằm trong **`allure-js-commons`** — mọi hàm đều **async**, phải `await`:

```ts
import * as allure from 'allure-js-commons';
```

#### Ví dụ 1 (đơn giản) — nhãn nghiệp vụ / Behavior labels

```ts
import { test, expect } from '@playwright/test';
import * as allure from 'allure-js-commons';

test('trang đăng nhập hiển thị đúng / login page renders', async ({ page }) => {
  await allure.epic('CRM');
  await allure.feature('Authentication');
  await allure.story('Hiển thị form đăng nhập');
  await allure.severity(allure.Severity.CRITICAL);
  await allure.owner('qa-team');
  await allure.tags('smoke', 'ui');

  await page.goto('https://crm.anhtester.com/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
});
```

| Dòng | Giải thích |
|---|---|
| `allure.epic/feature/story` | Đặt test vào cây **Behaviors**: CRM → Authentication → Hiển thị form đăng nhập. |
| `allure.severity(allure.Severity.CRITICAL)` | Mức độ; enum có `BLOCKER, CRITICAL, NORMAL, MINOR, TRIVIAL`. Hoặc truyền chuỗi `'critical'`. |
| `allure.owner` | Người phụ trách. |
| `allure.tags` | Nhãn tag (Playwright `tag: '@smoke'` cũng được chuyển sang Allure). |

Kết quả: trong tab Behaviors xuất hiện nhánh **CRM › Authentication › Hiển thị form đăng nhập**; trang chi tiết test hiển thị Severity: critical, Owner: qa-team.

#### Ví dụ 2 (trung bình) — step & parameter / Steps and parameters

```ts
import { test, expect } from '@playwright/test';
import * as allure from 'allure-js-commons';

test('API: tìm sách theo từ khoá / search books', async ({ request }) => {
  await allure.feature('Book API');
  await allure.parameter('search', 'a');

  const body = await allure.step('GET /api/book?search=a', async (ctx) => {
    await ctx.parameter('limit', '5');
    const res = await request.get('https://book.anhtester.com/api/book', {
      params: { search: 'a', limit: 5 },
    });
    expect(res.ok()).toBeTruthy();
    return res.json();
  });

  await allure.step('Kết quả là mảng / list is an array', async () => {
    expect(Array.isArray(body.list)).toBe(true);
  });
});
```

1. `allure.parameter(name, value)` → bảng Parameters của test (hữu ích cho data-driven).
2. `allure.step(name, async (ctx) => {...})` → tạo bước; **giá trị return** của callback được trả ra ngoài (`body`).
3. `ctx.parameter(...)` → tham số riêng của step.
4. `test.step` của Playwright **cũng** hiển thị là step trong Allure — chọn một kiểu và dùng nhất quán. Dùng `test.step` thì HTML report cũng thấy step; dùng `allure.step` thì có thêm `ctx.parameter`.

Kết quả trong Allure: test có 2 step, step 1 có parameter `limit = 5`, thời gian từng step.

#### Ví dụ 3 (nâng cao) — attachment / Attachments

```ts
import { test } from '@playwright/test';
import * as allure from 'allure-js-commons';
import { ContentType } from 'allure-js-commons';

test('đính kèm bằng chứng / attach evidence', async ({ page, request }) => {
  await page.goto('https://book.anhtester.com/');

  await allure.attachment('Trang chủ / Home', await page.screenshot(), ContentType.PNG);

  const res = await request.get('https://book.anhtester.com/api/category-book');
  await allure.attachment(
    'categories.json',
    JSON.stringify(await res.json(), null, 2),
    ContentType.JSON,
  );

  await allure.attachment('ghi-chu.txt', 'Chạy trên môi trường demo', { contentType: 'text/plain' });
});
```

| Dòng | Giải thích |
|---|---|
| `allure.attachment(name, content, type)` | `content` là `Buffer` hoặc `string`; tham số 3 là `ContentType` enum, chuỗi MIME, hoặc object `{ contentType }`. |
| `ContentType.PNG / JSON` | Allure hiển thị ảnh/JSON đẹp trong report. |
| `testInfo.attach(...)` | Cách của Playwright; allure-playwright **cũng** chuyển sang Allure. Screenshot/video/trace tự động từ config cũng xuất hiện. |

Kết quả: mục Attachments (hoặc trong step đang chạy) có ảnh, JSON, file text — click để xem.

Các API khác hay dùng / Other APIs: `allure.description('markdown...')`, `allure.displayName('...')`, `allure.link(url, name)`, `allure.issue(url, name)`, `allure.tms(url, name)`, `allure.label(name, value)`, `allure.suite(...)`, `allure.layer('ui' | 'api')`.

### 7.3 Ứng dụng thực tế / Real-world usage

Gắn Allure vào POM CRM — **tách metadata khỏi logic**.

❌ **Code chưa tốt / Bad:** lặp lại nhãn ở mọi test, sai chính tả là tạo ra nhánh Behaviors mới.

```ts
test('tạo khách hàng', async ({ page }) => {
  await allure.epic('crm');                 // ❌ chỗ thì 'crm', chỗ thì 'CRM'
  await allure.feature('customer');         // ❌ chỗ 'customer', chỗ 'Customers'
  // ... 40 dòng thao tác UI không có step nào → report là 1 khối không đọc được
});
```

✅ **Code tốt / Good:** hằng số nhãn + step trong Page Object + cleanup.

```ts
// support/allure-labels.ts
export const EPIC = { CRM: 'CRM', BOOK: 'Book Store' } as const;
export const FEATURE = { CUSTOMERS: 'Customers', AUTH: 'Authentication' } as const;
```

```ts
// pages/CustomersPage.ts
import { type Page, expect } from '@playwright/test';
import * as allure from 'allure-js-commons';

export class CustomersPage {
  constructor(private readonly page: Page) {}

  async createCustomer(company: string) {
    await allure.step(`Tạo khách hàng "${company}"`, async () => {
      await this.page.goto('/admin/clients/client');
      await this.page.getByLabel('Company').fill(company);
      await this.page.getByRole('button', { name: 'Save' }).first().click();
      await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
    });
  }

  async expectInList(company: string) {
    await allure.step(`Kiểm tra "${company}" có trong danh sách`, async () => {
      await this.page.goto('/admin/clients');
      await this.page.locator('input[type="search"][aria-controls="clients"]').fill(company);
      await expect(this.page.locator('#clients').getByRole('row').filter({ hasText: company })).toBeVisible();
    });
  }
}
```

```ts
// tests/crm/customers.spec.ts
import { test } from '@playwright/test';
import * as allure from 'allure-js-commons';
import { CustomersPage } from '../../pages/CustomersPage';
import { EPIC, FEATURE } from '../../support/allure-labels';

test.use({ storageState: '.auth/crm-user.json' }); // đã đăng nhập bởi setup project

test('Admin tạo khách hàng mới @regression', async ({ page }) => {
  await allure.epic(EPIC.CRM);
  await allure.feature(FEATURE.CUSTOMERS);
  await allure.story('Tạo khách hàng');
  await allure.severity(allure.Severity.CRITICAL);

  const company = `Auto Company ${Date.now()}`;
  const customers = new CustomersPage(page);
  await customers.createCustomer(company);
  await customers.expectInList(company);
  // Dọn dữ liệu: xoá khách hàng vừa tạo (qua UI hoặc API nội bộ) trong afterEach / cleanup step
});
```

> ℹ️ Nút "Save" trên form khách hàng CRM có thể xuất hiện hơn một lần (ví dụ thanh nút trên/dưới) → `.first()` ở đây là lựa chọn có chủ đích sau khi đã kiểm tra DOM; nếu chỉ có một nút, bỏ `.first()`.
> ℹ️ URL sau khi lưu (`/admin/clients/client/<id>`) cần được xác nhận trên DOM thật trước khi dùng.

Khi đọc report của test này: **Behaviors › CRM › Customers › Tạo khách hàng**, severity critical, 2 step có tên nghiệp vụ; nếu fail ở step 2 → biết ngay "tạo được nhưng không tìm thấy trong danh sách".

### 7.4 Best Practices

- Quên `await` trước `allure.epic(...)` → nhãn có thể không được ghi. ✅ Luôn `await`.
- Gọi API allure **ngoài** test (ở top-level file) → không có tác dụng. ✅ Gọi trong test/hook/step.
- Đặt secret vào `allure.parameter('password', ...)` → lộ trong report. ✅ Không bao giờ; nếu buộc phải có, dùng tuỳ chọn mode `masked`/`hidden` của parameter (`allure.parameter('token', value, { mode: 'masked' })`) — và tốt nhất vẫn là không đưa vào.
- Senior: thống nhất taxonomy Epic/Feature/Story với PO/BA; dùng **Categories** để tách "lỗi sản phẩm" và "lỗi môi trường"; theo dõi **Trend/Retries/Flaky** theo thời gian thay vì chỉ nhìn 1 lần chạy.

---

## 8. Dọn kết quả cũ và giữ bí mật trong report / Cleaning old results and keeping secrets out of reports

### 8.1 Kiến thức nền tảng / Foundations

**Vấn đề 1 — Kết quả cũ (stale results):**

| Thư mục | Ai tạo | Tự dọn? |
|---|---|---|
| `test-results/` (`outputDir`) | Playwright | ✅ Xóa sạch ở đầu mỗi lần chạy |
| `playwright-report/` | HTML reporter | ✅ Ghi đè mỗi lần chạy |
| `allure-results/` | allure-playwright | ❌ **Không** — file cũ cộng dồn |
| `allure-report/` | Allure CLI | Allure 2 cần `--clean`; Allure 3 ghi đè |

Hậu quả: hôm qua 10 test fail, hôm nay sửa xong chạy lại → Allure report vẫn hiện 10 test fail cũ (thành "retries" hoặc trùng lặp) → team hoảng loạn vô cớ.
*Stale `allure-results` mix yesterday's failures into today's report.*

Ví dụ đời thường: không đổ rác thùng cũ, hôm sau đếm rác sẽ ra số sai.

**Vấn đề 2 — Bí mật (secrets) lọt vào report:** Report và trace là **bản ghi rất chi tiết**. Những chỗ có thể chứa secret:

| Nơi | Lộ gì |
|---|---|
| Trace → tab **Call** | Giá trị `fill()` (password gõ vào). |
| Trace → tab **Network** | Header `Authorization: Bearer ...`, cookie, body request login. |
| Trace snapshot | DOM chứa dữ liệu nhạy cảm, token trong `localStorage` hiển thị trên trang. |
| HTML report → tên step tự động | Tên action có thể kèm giá trị điền vào. |
| Screenshot / video | Form có email, dữ liệu khách hàng thật. |
| `console.log` → stdout | Bị đính kèm vào report (Allure, HTML). |
| `allure.parameter`, `environmentInfo`, `testInfo.attach` | Mọi thứ em tự ghi vào. |
| `storageState` file (`.auth/*.json`) | Cookie phiên đăng nhập = tương đương mật khẩu. |

*Traces, reports, screenshots, videos, logs and storageState files can all contain secrets. Treat them as sensitive artifacts.*

> ⚠️ Playwright **không tự động che** mật khẩu trong trace. Trách nhiệm là của người viết test và người cấu hình CI.

### 8.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — dọn bằng PowerShell / Clean with PowerShell

```powershell
Remove-Item -Recurse -Force allure-results, allure-report, playwright-report, test-results -ErrorAction SilentlyContinue
npx playwright test
```

1. `-Recurse -Force` → xóa cả thư mục con, file chỉ đọc.
2. `-ErrorAction SilentlyContinue` → không báo lỗi nếu thư mục chưa tồn tại.
3. Kết quả: lần chạy mới chỉ có kết quả mới.

#### Ví dụ 2 (trung bình) — script đa nền tảng / Cross-platform npm script

```json
{
  "scripts": {
    "clean": "node -e \"for (const d of ['allure-results','allure-report','playwright-report','test-results']) require('fs').rmSync(d, { recursive: true, force: true })\"",
    "pretest": "npm run clean",
    "test": "playwright test"
  }
}
```

1. `fs.rmSync(d, { recursive: true, force: true })` → chạy được trên Windows/Linux/macOS, không cần cài `rimraf`.
2. `pretest` → npm tự chạy trước `npm test`. ⚠️ Chạy `npx playwright test` trực tiếp thì **không** kích hoạt `pretest`.
3. Kết quả: `npm test` luôn bắt đầu sạch.

Dọn trong code bằng `globalSetup` (chạy trước mọi test, kể cả khi gọi `npx playwright test`):

```ts
// global-setup.ts
import { rmSync } from 'node:fs';

export default function globalSetup() {
  rmSync('allure-results', { recursive: true, force: true });
}
```

```ts
// playwright.config.ts (trích)
globalSetup: './global-setup.ts',
```

> ⚠️ Nếu muốn **trend/history** của Allure, đừng xóa dữ liệu history: Allure 3 lưu ở `historyPath` (file riêng, không nằm trong `allure-results`); Allure 2 cần copy `allure-report/history` vào `allure-results/history` **sau khi dọn, trước khi generate**.

#### Ví dụ 3 (nâng cao) — giữ bí mật / Keeping secrets out

**a) Đăng nhập một lần trong setup project, tắt trace/video/screenshot cho riêng bước đó:**

```ts
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';

setup.use({ trace: 'off', video: 'off', screenshot: 'off' }); // không ghi lại bước có mật khẩu

setup('đăng nhập CRM / CRM login', async ({ page }) => {
  const user = process.env.CRM_USER;
  const pass = process.env.CRM_PASSWORD;
  if (!user || !pass) throw new Error('Thiếu CRM_USER / CRM_PASSWORD trong biến môi trường');

  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(user);
  await page.getByLabel('Password').fill(pass);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle('Dashboard');

  await page.context().storageState({ path: '.auth/crm-user.json' }); // ⚠️ file này cũng là bí mật
});
```

```ts
// playwright.config.ts (trích)
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  {
    name: 'chromium',
    dependencies: ['setup'],
    use: { storageState: '.auth/crm-user.json' },
  },
],
```

| Dòng | Giải thích |
|---|---|
| `setup.use({ trace: 'off', ... })` | Riêng file setup không ghi trace/video/ảnh → password gõ vào không nằm trong artifact. |
| Kiểm tra `!user \|\| !pass` | Báo lỗi rõ ràng **không in giá trị** khi thiếu biến môi trường. |
| `storageState({ path })` | Lưu cookie → các test sau không phải gõ mật khẩu nữa → trace của chúng không có password. |
| `dependencies: ['setup']` | Project chính chạy sau setup. |

**b) Che dữ liệu khi chụp ảnh và không log secret:**

```ts
// ❌ Bad
console.log('Login với', process.env.CRM_USER, process.env.CRM_PASSWORD);
await allure.parameter('password', process.env.CRM_PASSWORD!);

// ✅ Good
console.log('Login với user từ biến môi trường CRM_USER');
await page.screenshot({ path: testInfo.outputPath('profile.png'), mask: [page.getByLabel('Email Address')] });
```

**c) `.gitignore` và CI:**

```gitignore
# Kết quả test / Test outputs
test-results/
playwright-report/
blob-report/
allure-results/
allure-report/
# Bí mật / Secrets
.env
.auth/
```

```yaml
# GitHub Actions (trích) — artifact chỉ giữ 7 ngày, repo private
- uses: actions/upload-artifact@v4
  if: ${{ !cancelled() }}
  with:
    name: playwright-report
    path: playwright-report/
    retention-days: 7
```

### 8.3 Ứng dụng thực tế / Real-world usage

Tình huống: team publish Allure report lên GitHub Pages **public** để khách hàng xem. Một tester phát hiện tab Network của trace (đính kèm trong report) có header `Authorization: Bearer eyJ...` của tài khoản admin Book API.

❌ **Code chưa tốt / Bad:**

```ts
test('tạo sách', async ({ page, request }) => {
  const login = await request.post('https://book.anhtester.com/api/login', {
    data: { email: process.env.BOOK_USER, password: process.env.BOOK_PASSWORD },
  });
  const { accessToken } = await login.json();
  console.log('token', accessToken);                        // ❌ token vào stdout → report
  await allure.attachment('login', JSON.stringify(await login.json()), ContentType.JSON); // ❌ đính kèm token
});
```

✅ **Code tốt / Good:**

```ts
test('tạo sách', async ({ request }) => {
  const login = await request.post('https://book.anhtester.com/api/login', {
    data: { email: process.env.BOOK_USER, password: process.env.BOOK_PASSWORD },
  });
  expect(login.status()).toBe(200);
  const body = await login.json();
  const { token, ...safe } = body;                          // ✅ loại token khỏi dữ liệu đính kèm
  await allure.attachment('login (đã ẩn token)', JSON.stringify(safe, null, 2), ContentType.JSON);
  // Dùng token cho request sau, không log / Use the token, never log it
});
```

Kèm theo: report chỉ publish ở nơi **có xác thực** (repo private, server nội bộ), trace chỉ bật `on-first-retry`, artifact `retention-days` ngắn, và **rotate** (đổi) mật khẩu/token ngay nếu đã lỡ lộ.

> ℹ️ Tên field chứa token trong response `/api/login` của Book cần được kiểm tra thực tế (có thể là `token`, `accessToken` hoặc lồng trong `data`).

### 8.4 Best Practices

| ❌ Sai / Mistake | ✅ Đúng / Fix |
|---|---|
| Không dọn `allure-results` | `globalSetup` hoặc script `clean` trước mỗi lần chạy |
| Xóa luôn history → mất trend | Giữ `historyPath` (Allure 3) / copy `history` (Allure 2) |
| Hardcode mật khẩu trong test | `process.env.CRM_PASSWORD`, `.env` trong `.gitignore`, CI secrets |
| Đăng nhập UI ở mọi test với trace on | Setup project + `storageState`, trace off cho setup |
| Publish report public | Hosting có xác thực, retention ngắn |
| Commit `.auth/*.json` | `.gitignore` — nó chứa cookie phiên |

**Senior để ý:** coi mọi artifact (trace, video, report, storageState) là **dữ liệu nhạy cảm**; dùng **tài khoản test riêng quyền thấp**; có quy trình rotate secret khi lộ; review cấu hình reporter giống như review code.

---

## 9. Tổng kết & quy trình debug chuẩn / Summary & standard debug workflow

```text
Test đỏ / Red test
  │
  ├─1. Đọc Terminal: Error → Call log → code frame → attachments (30 giây)
  │      ├─ strict mode? → exact / scope locator
  │      ├─ timeout + chỉ "waiting for"? → sai locator / sai trang
  │      └─ Expected ≠ Received? → dữ liệu hoặc bug sản phẩm
  │
  ├─2. Chưa rõ? → show-trace: Errors → Before/After → Log → Network → Console
  │
  ├─3. Cần thử nghiệm? → --ui (watch + pick locator) hoặc --debug / page.pause()
  │
  ├─4. Bằng chứng → screenshot (mask) / video / testInfo.attach
  │
  └─5. Báo cáo → HTML report (dev) + Allure (team), đã dọn kết quả cũ, không lộ secret
```

Cấu hình tham khảo tổng hợp / Reference config:

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  outputDir: 'test-results',
  globalSetup: './global-setup.ts',                   // dọn allure-results
  retries: process.env.CI ? 2 : 0,
  reporter: [
    [process.env.CI ? 'dot' : 'list'],
    ['html', { outputFolder: 'playwright-report', open: process.env.CI ? 'never' : 'on-failure' }],
    ['allure-playwright', { resultsDir: 'allure-results', detail: false, suiteTitle: true }],
  ],
  use: {
    baseURL: process.env.CRM_URL ?? 'https://crm.anhtester.com',
    trace: process.env.CI ? 'on-first-retry' : 'retain-on-failure',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    actionTimeout: 10_000,
  },
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'chromium',
      dependencies: ['setup'],
      use: { ...devices['Desktop Chrome'], storageState: '.auth/crm-user.json' },
    },
  ],
});
```

---

## Bài tập & Phỏng vấn / Practice & Interview

- 👉 [Bài tập thực hành / Practice exercises](./bai-tap.md)
- 👉 [Câu hỏi phỏng vấn & tình huống / Interview questions & scenarios](./phong-van.md)
