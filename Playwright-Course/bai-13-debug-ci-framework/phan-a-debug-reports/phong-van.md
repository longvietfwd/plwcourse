# 6. Kiểm tra kiến thức / Knowledge check — Bài 13 (Phần A): Debug & Reports

> Quay lại bài học / Back to lesson: [README.md](./README.md) · Bài tập / Practice: [bai-tap.md](./bai-tap.md)

---

## Phần 1 — Câu hỏi phỏng vấn / Interview questions

### Q1 (Junior). Khi một test fail, em làm gì đầu tiên? / What do you do first when a test fails?

**Trả lời / Answer:** Đọc output trên Terminal theo thứ tự:
1. **Tên test + project + file:dòng** → biết test nào, trình duyệt nào.
2. **Dòng `Error:`** → hành động/assertion nào lỗi, loại lỗi (timeout, strict mode, mismatch).
3. **Call log** → Playwright đã chờ gì, có tìm thấy phần tử không (`resolved to`), có retry không.
4. **Code frame** (`>` và `^`) + các dòng `at` → vị trí trong test/Page Object.
5. **Attachments** → screenshot, trace để đào sâu.

Chỉ khi chưa đủ thông tin mới mở Trace Viewer/UI Mode. *Read error → call log → code frame → attachments; escalate to the trace only if needed.*

---

### Q2 (Junior). Strict mode violation là gì? Sửa thế nào? / What is a strict mode violation?

**Trả lời:** Locator dùng cho hành động (click, fill…) hoặc assertion trên một phần tử khớp **nhiều hơn một** phần tử. Playwright không đoán mà báo lỗi ngay, liệt kê các phần tử và gợi ý locator duy nhất (`aka ...`).
Cách sửa ưu tiên: (1) `exact: true`; (2) thu hẹp phạm vi (`page.locator('#side-menu').getByRole(...)`); (3) `filter({ hasText })`/`filter({ has })`; (4) dùng gợi ý `aka`. Chỉ dùng `.first()`/`.nth()` khi **có chủ đích** (ví dụ danh sách có thứ tự cố định) — không dùng để "né" lỗi.
*Playwright refuses ambiguous locators; make them unique instead of using `.first()` blindly.*

---

### Q3 (Junior+). Phân biệt test timeout, expect timeout, action timeout.

**Trả lời:**

| | Mặc định | Phạm vi |
|---|---|---|
| Test timeout | 30 s | Toàn bộ test (+ `beforeEach`/`afterEach` và fixture) |
| Expect timeout | 5 s | Mỗi web-first assertion |
| Action timeout | 0 (không giới hạn riêng) | Mỗi action; khi 0 thì bị chặn bởi test timeout |

Hệ quả: click vào locator sai chờ đến 30 s → output `Test timeout of 30000ms exceeded`; assertion sai báo sau 5 s. Đặt `actionTimeout` (ví dụ 10 s) giúp lỗi xuất hiện sớm và rõ hơn.

---

### Q4 (Junior+). Các chế độ trace? Nên dùng chế độ nào trên CI?

**Trả lời:** `off`, `on`, `retain-on-failure`, `on-first-retry`, `on-all-retries`, `retain-on-first-failure`. Trên CI có `retries` → `on-first-retry` (khuyến nghị chính thức: chỉ tốn chi phí khi test có vấn đề). Nếu CI không retry → `retain-on-failure`. Tránh `on` cho cả suite (chậm, nặng). Lỗi thường gặp: `on-first-retry` + `retries: 0` → không bao giờ có trace.

---

### Q5 (Middle). Trace Viewer khác Video và UI Mode thế nào? Khi nào dùng cái nào?

**Trả lời:**
- **Trace**: file `trace.zip`, DOM snapshot tương tác được (Before/Action/After), network, console, source, call log. Dùng để **phân tích sau** — đặc biệt lỗi trên CI.
- **Video**: chỉ hình ảnh `.webm`, không inspect được; hữu ích cho người không kỹ thuật, hoặc lỗi liên quan animation/chuyển động.
- **UI Mode**: trình chạy tương tác **local**, có watch mode, pick locator, trải nghiệm trace ngay sau mỗi lần chạy — dùng khi **viết/sửa** test.
- `--debug`/`page.pause()`: dừng **trong lúc chạy** để thao tác từng bước.

---

### Q6 (Middle). HTML Report và Allure Report khác nhau thế nào? Có nên dùng cả hai?

**Trả lời:**

| | HTML Report | Allure |
|---|---|---|
| Cài đặt | Có sẵn | Adapter `allure-playwright` + CLI (Allure 3 Node hoặc Allure 2 Java) |
| Phạm vi | Một lần chạy | Một lần chạy + **history/trend** |
| Phân loại | Tag, project, file | Epic/Feature/Story, Severity, Categories, Owner |
| Trace viewer tích hợp | ✅ | Trace là attachment (tải về mở) |
| Đối tượng | Dev/QA debug | QA lead, PM, cả team |

Nên dùng cả hai: HTML cho debug nhanh (trace tích hợp), Allure cho báo cáo và theo dõi xu hướng.

---

### Q7 (Middle). `allure-results` và `allure-report` khác nhau ra sao? Vì sao double-click `index.html` thì report trắng?

**Trả lời:** `allure-results` là JSON thô + attachment do adapter ghi **khi test chạy**; `allure-report` là website do CLI `allure generate` sinh ra. Report trắng/“Loading…” vì trình duyệt chặn đọc file JSON qua giao thức `file://` (CORS) → phải mở bằng `npx allure open ./allure-report` (Allure 2 còn có `allure serve ./allure-results`). Allure 2 có tuỳ chọn single-file, Allure 3 plugin awesome có `singleFile` để tạo file HTML độc lập.

---

### Q8 (Middle+). Allure 3 và Allure 2 khác nhau gì? Chọn cái nào?

**Trả lời:**
- **Allure 3**: viết bằng TypeScript, cài `npm i -D allure`, không cần Java; config `allurerc.mjs` (`name`, `output`, `historyPath`, `plugins`); có `allure run -- <lệnh test>`; giao diện "Awesome" mới.
- **Allure 2**: Java, cài `allure-commandline` (cần Java 8+ / `JAVA_HOME`), lệnh `generate --clean -o`, `open`, `serve`; history bằng cách copy thư mục `history`; nhiều plugin CI (Jenkins/TeamCity) hỗ trợ sẵn.
- Cả hai đều có binary `allure` → chỉ cài một. Dự án mới, CI Node thuần → Allure 3. Hạ tầng sẵn có Jenkins Allure plugin → Allure 2.
- Adapter `allure-playwright` + `allure-js-commons` **dùng chung** cho cả hai; chỉ khâu generate khác nhau.

---

### Q9 (Middle+). Phân biệt Failed và Broken trong Allure.

**Trả lời:** **Failed** (đỏ) = assertion thất bại → thường là bug sản phẩm hoặc expected sai. **Broken** (vàng) = lỗi khác (exception, timeout, lỗi code test, môi trường) → thường là vấn đề của test/hạ tầng. Không nên chỉ nhìn màu: đọc message, dùng **Categories** (regex trên message) để phân loại chính xác hơn cho team.

---

### Q10 (Senior). Làm sao đảm bảo mật khẩu/token không lọt vào trace và report?

**Trả lời (theo lớp / defense in depth):**
1. **Nguồn secret**: chỉ từ biến môi trường/CI secrets; `.env` và `.auth/` trong `.gitignore`.
2. **Giảm số lần gõ secret**: đăng nhập 1 lần trong setup project, `setup.use({ trace: 'off', video: 'off', screenshot: 'off' })`, lưu `storageState`; test khác không thấy password.
3. **Những gì mình tự ghi**: không `console.log` secret; không `allure.parameter` secret (nếu bắt buộc dùng mode `masked`/`hidden`); redact JSON trước khi attach; không để secret trong `environmentInfo`.
4. **Ảnh/video**: `mask` các ô nhạy cảm.
5. **Phân phối artifact**: hosting có xác thực, `retention-days` ngắn, trace chỉ `on-first-retry`.
6. **Tài khoản test** quyền thấp, có quy trình **rotate** khi lộ.
Lưu ý Playwright không tự che giá trị trong trace (tab Call/Network), cookie trong `storageState` cũng là secret.

---

### Q11 (Senior). Allure report luôn hiện các test fail từ hôm qua dù hôm nay đã pass. Vì sao, xử lý thế nào mà vẫn giữ trend?

**Trả lời:** `allure-playwright` **không tự xoá** `allure-results`; kết quả cũ và mới bị trộn (cùng `historyId` → xuất hiện như retries). Xử lý: dọn `allure-results` trước mỗi lần chạy (`globalSetup` với `rmSync`, hoặc script `clean`/bước CI). Để giữ trend: Allure 3 dùng `historyPath` (file `.jsonl` nằm ngoài `allure-results`) và lưu file này giữa các lần chạy CI; Allure 2 copy `allure-report/history` sang `allure-results/history` sau khi dọn, trước khi generate.

---

## Phần 2 — Tình huống thực tế / Real scenarios

### Tình huống 1: Test pass local nhưng fail trên CI / Passes locally, fails on CI

**Bối cảnh:** Test "tìm khách hàng" trên CRM pass ở máy em, fail trên CI với:

```text
Error: expect(locator).toBeVisible() failed
Locator:  locator('#clients').getByRole('row').filter({ hasText: 'Auto Company 1764183600412' })
Expected: visible
Received: <element(s) not found>
Timeout:  5000ms
```

**Giải quyết từng bước / Step by step:**
1. **Terminal**: `element(s) not found` sau 5 s → không phải strict mode; có thể dữ liệu chưa có hoặc load chậm.
2. **Đảm bảo có trace**: config CI `retries: 2`, `trace: 'on-first-retry'`. Tải artifact `playwright-report` → mở test → Traces.
3. **Trace → Network**: request lọc bảng (DataTables) mất ~7 s trên CI (máy CI xa server, server demo chậm).
4. **Trace → Before/After**: bảng hiển thị "Processing..." tại thời điểm assertion hết hạn.
5. **Sửa** đúng chỗ, không `waitForTimeout`:

```ts
// pages/CustomersPage.ts (trích)
async search(company: string) {
  await this.searchBox.fill(company);
  await expect(
    this.table.getByRole('row').filter({ hasText: company }),
    `Không thấy "${company}" trong bảng khách hàng`,
  ).toBeVisible({ timeout: 15_000 });
}
```

6. **Kiểm chứng**: chạy lại trên CI nhiều lần (`npx playwright test customers.spec.ts --repeat-each=5`) để chắc chắn hết flaky.
7. **Ghi nhận**: nếu nhiều test cùng chậm → cân nhắc tăng `expect.timeout` trong config cho project CI thay vì vá từng chỗ.

---

### Tình huống 2: Report Allure bị gửi cho khách hàng có chứa token / Allure report shared externally contains a token

**Bối cảnh:** Quản lý gửi link Allure report cho khách hàng. Khách phát hiện attachment `login-response` chứa `token` và trace có header `Authorization`.

**Giải quyết:**
1. **Khoanh vùng ngay**: gỡ report khỏi nơi chia sẻ, xoá artifact CI liên quan.
2. **Rotate**: đổi mật khẩu tài khoản test, vô hiệu token (đăng xuất `DELETE /api/logout` / thu hồi phía server).
3. **Tìm nguồn lọt**: grep code tìm `attachment(`, `attach(`, `console.log(`, `parameter(` có dữ liệu login.
4. **Sửa code** — redact trước khi đính kèm:

```ts
import { test, expect } from '@playwright/test';
import * as allure from 'allure-js-commons';
import { ContentType } from 'allure-js-commons';

test('login API — bằng chứng an toàn / safe evidence', async ({ request }) => {
  const res = await request.post('https://book.anhtester.com/api/login', {
    data: { email: process.env.BOOK_USER, password: process.env.BOOK_PASSWORD },
  });
  expect(res.status()).toBe(200);
  const body = await res.json();
  const safe = JSON.parse(JSON.stringify(body, (key, value) =>
    /token|password|authorization/i.test(key) ? '***REDACTED***' : value));
  await allure.attachment('login-response (redacted)', JSON.stringify(safe, null, 2), ContentType.JSON);
});
```

5. **Trace**: với test API có login, `test.use({ trace: 'off' })` cho file đó hoặc lấy token trong setup/fixture ngoài phạm vi trace; trace CI chỉ `on-first-retry`.
6. **Quy trình**: report bản cho khách = report riêng **không đính kèm trace**; hosting có xác thực; thêm checklist review "không đính kèm secret" vào PR template.

---

### Tình huống 3: Test chỉ fail thỉnh thoảng (flaky) khi click "Save" / Intermittent failure on Save

**Bối cảnh:** Test tạo khách hàng thỉnh thoảng fail:

```text
Error: locator.click: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('button', { name: 'Save' }).first()
  -   locator resolved to <button type="submit" …>Save</button>
  - attempting click action
  -   waiting for element to be visible, enabled and stable
  -   element is visible, enabled and stable
  -   scrolling into view if needed
  -   <div class="modal-backdrop fade in"></div> intercepts pointer events
  - retrying click action
```

**Giải quyết:**
1. **Đọc Call log**: phần tử được tìm thấy, sẵn sàng, nhưng `modal-backdrop ... intercepts pointer events` → một **lớp phủ modal** che nút.
2. **Trace → Before snapshot** của click: thấy dropdown bootstrap-select Country hoặc một modal thông báo còn mở.
3. **UI Mode** (`npx playwright test new-customer.spec.ts --ui`, bật watch) → tái hiện; Pick locator xác định phần tử che.
4. **Sửa**: đóng/chờ lớp phủ biến mất trước khi click, không dùng `force: true` (che giấu lỗi thật, người dùng thật cũng không bấm được):

```ts
// ❌ Bad
await page.getByRole('button', { name: 'Save' }).first().click({ force: true });

// ✅ Good
await page.keyboard.press('Escape');                                 // đóng dropdown nếu đang mở
await expect(page.locator('.modal-backdrop')).toHaveCount(0);       // chờ lớp phủ biến mất
await page.getByRole('button', { name: 'Save' }).first().click();
```

5. **Kiểm chứng**: `--repeat-each=10` local; theo dõi tab **Retries/Flaky** trong Allure vài ngày để xác nhận hết flaky.
6. **Bài học**: Đọc kỹ Call log trước khi "thử sửa"; `force: true` và `waitForTimeout` là dấu hiệu chữa triệu chứng, không chữa bệnh.

---

### Tình huống 4: `npx playwright test` không có trace dù đã cấu hình / No trace despite config

**Bối cảnh:** Config `trace: 'on-first-retry'`, chạy local test fail nhưng Terminal không có attachment trace.

**Giải quyết:**
1. Kiểm tra `retries` → local đang `0` → không có lần retry nào → không ghi trace.
2. Cách nhanh: `npx playwright test failing.spec.ts --trace on` (ghi đè cho lần chạy này).
3. Cách bền: `trace: process.env.CI ? 'on-first-retry' : 'retain-on-failure'`.
4. Mở: `npx playwright show-trace <đường dẫn trong dòng attachment>` hoặc `npx playwright show-report`.
