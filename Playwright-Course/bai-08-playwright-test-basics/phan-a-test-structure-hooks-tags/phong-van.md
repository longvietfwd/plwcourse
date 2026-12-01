# 6. Kiểm tra kiến thức / Knowledge check — Bài 8 (Phần A)

> Quay lại / Back: [README.md](./README.md) · Bài tập / Practice: [bai-tap.md](./bai-tap.md)

## 6.1 Câu hỏi phỏng vấn / Interview questions

### Q1 (Junior) — `playwright` và `@playwright/test` khác nhau thế nào? / Library vs test runner?

**Trả lời / Answer:** `playwright` là **thư viện** điều khiển trình duyệt (launch browser, page, click...) — không có khái niệm test, assertion, report. `@playwright/test` là **test runner** xây trên thư viện đó, cung cấp `test`, `expect` (web-first), fixtures (`page`, `context`, `request`), chạy song song bằng worker, retry, projects, reporter (list/html/junit...), trace. Viết test tự động thì dùng `@playwright/test`; viết script crawl/bot thì dùng thư viện.
*The library automates browsers; the runner adds test structure, fixtures, assertions, parallelism and reporting.*

### Q2 (Junior) — Giải thích các dòng `forbidOnly`, `retries`, `workers` trong config mặc định.

**Trả lời:**
- `forbidOnly: !!process.env.CI` — trên CI, nếu còn sót `test.only` thì runner **báo lỗi** thay vì chỉ chạy một test (tránh "CI xanh" giả).
- `retries: process.env.CI ? 2 : 0` — chỉ retry trên CI (giảm nhiễu do hạ tầng); local không retry để em thấy ngay test flaky.
- `workers: process.env.CI ? 1 : undefined` — CI thường ít tài nguyên nên chạy 1 worker; local để Playwright tự chọn (≈ ½ số nhân CPU).
Test retry rồi pass được báo **flaky** trong report — vẫn cần điều tra.

### Q3 (Junior) — Web-first assertion là gì? Vì sao `expect(await locator.isVisible()).toBe(true)` không tốt?

**Trả lời:** Web-first assertion (`await expect(locator).toBeVisible()`, `toHaveText`, `toHaveURL`...) **tự động thử lại** tới khi điều kiện đúng hoặc hết `expect.timeout` (mặc định 5 s). `isVisible()` trả kết quả **tức thời**; nếu phần tử xuất hiện chậm 200 ms, giá trị là `false` → test fail ngẫu nhiên (flaky). Ngoài ra thông điệp lỗi của web-first rõ hơn (có `Expected`/`Received`, call log).

### Q4 (Junior+) — Thứ tự chạy hooks khi có describe lồng nhau? `afterEach` có chạy khi test fail không?

**Trả lời:** `beforeAll` (1 lần/worker) → với mỗi test: fixtures test-scoped → `beforeEach` **từ ngoài vào trong** → test → `afterEach` **từ trong ra ngoài** → teardown fixtures → sau test cuối: `afterAll`. `afterEach` **luôn chạy**, kể cả khi test hoặc `beforeEach` fail — vì vậy dọn dẹp dữ liệu và thu bằng chứng nên đặt ở `afterEach`. Nếu `beforeAll` fail, các test trong nhóm không chạy.

### Q5 (Middle) — Phân biệt `test.skip`, `test.fixme`, `test.fail`. Khi nào dùng `test.fail`?

**Trả lời:**

| | Chạy test? | Dùng khi | Báo cáo |
|---|---|---|---|
| `skip` | Không | Test không áp dụng cho hoàn cảnh (browser, môi trường, feature flag) | skipped |
| `fixme` | Không | Test đang hỏng/flaky, cần sửa | skipped (nhãn fixme) |
| `fail` | **Có** | App có **bug đã biết**; test đúng, app sai | passed nếu test fail đúng dự đoán; **failed** ("Expected to fail, but passed") nếu test pass |

`test.fail` có lợi thế: test vẫn chạy, và khi dev sửa bug, runner **tự báo** để em gỡ annotation — không bị "quên" như skip. Luôn kèm lý do + link ticket.

### Q6 (Middle) — `test.describe` và `test.step` khác nhau thế nào?

**Trả lời:** `describe` gom **nhiều test** thành nhóm (ảnh hưởng tiêu đề, hooks, tags, config `describe.configure`, `test.use`). `step` chia **các hành động bên trong một test** thành bước có tên, hiện trong HTML report/trace, có thể trả về giá trị, lồng nhau, `box: true` để lỗi trỏ về dòng gọi. Thân `describe` chạy lúc **thu thập test** (không async, không có `page`); thân `step` chạy lúc **thực thi** test và phải `await`.

### Q7 (Middle+) — Vì sao `beforeAll` có thể chạy nhiều lần? Tại sao không dùng `page` trong `beforeAll`?

**Trả lời:** Mỗi **worker** là một tiến trình riêng; `beforeAll` chạy một lần **cho mỗi worker** xử lý nhóm test đó. Với `fullyParallel`/`mode: 'parallel'`, test trong một file chia cho nhiều worker → `beforeAll` chạy nhiều lần. Ngoài ra khi một test fail, worker bị huỷ và worker mới lại chạy `beforeAll`.
`page`/`context` là fixture **test-scoped** — tạo mới cho mỗi test — nên Playwright cấm dùng trong `beforeAll` (lỗi: *"context" and "page" fixtures are not supported in "beforeAll"...*). Chia sẻ page tự tạo giữa các test làm mất **cô lập (isolation)**: test phụ thuộc thứ tự, không chạy song song, không retry riêng được. Cách đúng để "đăng nhập một lần": setup project + `storageState`.

### Q8 (Middle+) — `--grep` so khớp với chuỗi nào? Làm sao chạy test có **cả** `@crm` **và** `@smoke`?

**Trả lời:** `--grep` là regex so với chuỗi gồm *project + đường dẫn file + tiêu đề describe + tiêu đề test + tags*. Vì thế `--grep login` chọn cả mọi test trong `login.spec.ts`. OR: `--grep "@crm|@smoke"`. AND: dùng lookahead `--grep "(?=.*@crm)(?=.*@smoke)"`. Loại trừ: `--grep-invert @slow`. Luôn kiểm tra bằng `--list` trước khi chạy.

### Q9 (Senior) — Tag trong `{ tag }` hay trong tiêu đề? Thiết kế chiến lược tag cho 2000 test thế nào?

**Trả lời:** Ưu tiên `{ tag: [...] }` (v1.42+): tiêu đề sạch, tag kế thừa qua `describe`, `testInfo.tags` đọc được, runner kiểm tra tag phải bắt đầu bằng `@`. Tag trong tiêu đề vẫn hoạt động (tương thích ngược).
Chiến lược: (1) tập tag **nhỏ, có tài liệu**: mức độ (`@smoke`, `@regression`), hệ thống (`@crm`, `@book`), đặc tính (`@slow`, `@destructive`); (2) khai báo hằng số `TAG` dùng chung (`as const`) để tránh gõ sai; (3) npm scripts / projects (`grep`, `grepInvert`) cho từng pipeline; (4) giới hạn smoke < 5 phút, có review khi thêm `@smoke`; (5) dashboard đếm `@flaky`/`fixme` như nợ kỹ thuật; (6) tránh tag là tiền tố của nhau (`@smoke` vs `@smoke-extra`).

### Q10 (Senior) — Khi nào dùng `afterEach` + `testInfo.attach`, khi nào dùng option `screenshot`/`trace` trong config?

**Trả lời:** Config (`screenshot: 'only-on-failure'`, `trace: 'retain-on-failure'`, `video`) là **mặc định nên bật** — một dòng, áp mọi test. `afterEach` + `testInfo.attach` dành cho **bằng chứng tuỳ biến**: ảnh full page, URL, log console/network đã gom, dữ liệu test đã tạo (id khách hàng), response API cuối. Điều kiện dùng `testInfo.status !== testInfo.expectedStatus` (đúng cả với `test.fail`). Không attach bí mật; bọc thao tác trong hook bằng try/catch để lỗi của hook không che lỗi gốc. Khi logic dùng chung nhiều file → chuyển thành **auto fixture** (Bài 10).

---

## 6.2 Tình huống thực tế / Real scenarios

### Tình huống 1 — CI chỉ chạy 1 test, báo xanh / CI ran only one test and passed

**Bối cảnh:** Pipeline báo `1 passed` trong khi bộ có 300 test. Không ai để ý suốt 2 ngày.

**Phân tích & giải quyết từng bước / Step by step:**
1. Xem log: `Running 1 test using 1 worker` → nghi ngờ `test.only`.
2. Tìm trong code:
   ```powershell
   Get-ChildItem tests -Recurse -Filter *.ts | Select-String -Pattern '\.only\('
   ```
   → thấy `test.only('đăng nhập...')` ai đó commit khi debug.
3. Gỡ `.only`, chạy `npx playwright test --list` → `Total: 300 tests`.
4. Phòng ngừa:
   ```ts
   // playwright.config.ts
   forbidOnly: !!process.env.CI,
   ```
   GitHub Actions tự đặt `CI=true` → từ nay CI **fail** với thông báo `item focused with '.only' is not allowed...`.
5. Thêm ESLint `eslint-plugin-playwright` rule `playwright/no-focused-test` để chặn ngay khi commit/review.
6. Hướng dẫn team: debug một test bằng `npx playwright test file.spec.ts:20` hoặc `-g "tên"` thay vì sửa code.

### Tình huống 2 — Test dùng chung `page` trong `beforeAll` bị flaky khi bật song song / Shared page becomes flaky

**Bối cảnh:** Một bạn viết:

```ts
// ❌
let page: Page;
test.beforeAll(async ({ browser }) => {
  page = await browser.newPage();
  // đăng nhập CRM...
});
test('xem Customers', async () => { await page.goto('/admin/clients'); /* ... */ });
test('mở form New Customer', async () => { /* giả định đang ở /admin/clients */ });
```

Local chạy được; sau khi bật `fullyParallel: true`, test 2 lúc pass lúc fail; retry test 2 luôn fail.

**Giải quyết:**
1. **Chẩn đoán:** test 2 phụ thuộc trạng thái do test 1 để lại. Khi song song, test 2 có thể chạy ở worker khác (page vừa đăng nhập, đang ở Dashboard) → không thấy nút "New Customer". Khi retry, worker mới chạy `beforeAll` lại nhưng test 1 không chạy lại → vẫn fail.
2. **Sửa đúng:** mỗi test dùng fixture `page` riêng và **tự đi tới trang cần thiết**:
   ```ts
   // ✅
   test.beforeEach(async ({ page }) => {
     const loginPage = new LoginPage(page);
     await loginPage.goto();
     await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
     await expect(page).toHaveTitle(/Dashboard/);
   });

   test('xem Customers', async ({ page }) => {
     await page.goto('/admin/clients');
     await expect(page.locator('#clients')).toBeVisible();
   });

   test('mở form New Customer', async ({ page }) => {
     await page.goto('/admin/clients');
     await page.getByRole('link', { name: 'New Customer' }).click();
     await expect(page.getByLabel('Company')).toBeVisible();
   });
   ```
3. **Kiểm chứng:** `npx playwright test file.spec.ts --workers=4 --repeat-each=5` → tất cả pass; chạy riêng `file.spec.ts:<dòng test 2>` → pass.
4. **Tối ưu tốc độ** (thay cho page dùng chung): setup project lưu `storageState` sau 1 lần đăng nhập (Bài 11).
5. Nếu nghiệp vụ **thật sự** là một chuỗi phụ thuộc (wizard nhiều bước) → `test.describe.configure({ mode: 'serial' })` và chấp nhận đánh đổi, hoặc gộp thành **1 test với nhiều `test.step`** (thường tốt hơn).

### Tình huống 3 — Test fail lúc 2 giờ sáng, không có bằng chứng / Night failure without evidence

**Bối cảnh:** Báo cáo nightly: `CRM › Đăng nhập › đăng nhập hợp lệ` fail với `Expected pattern: /Dashboard/ Received string: "Login"`. Không có ảnh, không trace; chạy lại ở máy local thì pass.

**Giải quyết:**
1. **Đọc lỗi:** title vẫn là "Login" → đăng nhập không thành công. Khả năng: secrets CI sai/hết hạn, tài khoản demo bị đổi mật khẩu, trang chậm, captcha/thông báo lỗi.
2. **Bật bằng chứng mặc định** trong config:
   ```ts
   use: {
     screenshot: 'only-on-failure',
     trace: 'retain-on-failure',
     video: 'retain-on-failure',
   },
   reporter: [['list'], ['html', { open: 'never' }]],
   ```
3. **Thêm bằng chứng tuỳ biến** bằng hook:
   ```ts
   test.afterEach('Bằng chứng khi lỗi', async ({ page }, testInfo) => {
     if (testInfo.status === testInfo.expectedStatus) return;
     try {
       await testInfo.attach('url-khi-loi', { body: page.url(), contentType: 'text/plain' });
       await testInfo.attach('html-khi-loi', { body: await page.content(), contentType: 'text/html' });
     } catch (e) {
       console.warn('Không thu được bằng chứng:', e);  // không che lỗi gốc của test
     }
   });
   ```
4. **Upload report** làm artifact trên CI (Bài 13) để tải `playwright-report/` về xem.
5. Lần fail tiếp theo, mở HTML report → lọc `@smoke s:failed` → xem screenshot: hiển thị thông báo lỗi đăng nhập → kiểm tra secrets `CRM_USER`/`CRM_PASSWORD` trên CI → cập nhật. Trong `beforeAll` có thể thêm kiểm tra sớm:
   ```ts
   test.beforeAll(() => {
     if (!process.env.CRM_USER || !process.env.CRM_PASSWORD) {
       throw new Error('Thiếu CRM_USER/CRM_PASSWORD — kiểm tra .env hoặc CI secrets');
     }
   });
   ```
   → lỗi rõ ràng ngay đầu, thay vì timeout khó hiểu.

### Tình huống 4 — Lệnh `--grep "@smoke|@critical"` lỗi trên Windows / OR grep breaks on Windows

**Bối cảnh:** Trên PowerShell, `npx playwright test --grep "@smoke|@critical"` báo lỗi kiểu `'@critical' is not recognized as an internal or external command`.

**Giải quyết:**
1. **Nguyên nhân:** `npx` trên Windows là `npx.cmd`; PowerShell truyền đối số không có dấu cách mà **không giữ dấu nháy**, cmd.exe thấy `|` và hiểu là **pipe**.
2. **Cách 1 — stop-parsing:** `npx --% playwright test --grep "@smoke|@critical"`.
3. **Cách 2 (khuyến nghị) — npm script:** `"test:critical": "playwright test --grep \"@smoke|@critical\""` rồi `npm run test:critical`. Cùng một lệnh cho cả team và CI.
4. **Cách 3 — project trong config:** `{ name: 'critical', grep: /@smoke|@critical/ }` → `npx playwright test --project=critical` (regex là RegExp của JS, không qua shell).
5. Kiểm chứng: thêm `--list` và đếm `Total: N tests`.
