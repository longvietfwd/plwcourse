# 5. Thực hành / Practice — Bài 8 (Phần A)

> Quay lại bài giảng / Back to lesson: [README.md](./README.md) · Phỏng vấn / Interview: [phong-van.md](./phong-van.md)

**Chuẩn bị chung / Common setup** (giả định như trong bài giảng):
- `playwright.config.ts` có `import 'dotenv/config'`, `baseURL: process.env.CRM_URL ?? 'https://crm.anhtester.com'`, reporter `[['list'], ['html', { open: 'never' }]]`.
- File `.env` có `CRM_USER`, `CRM_PASSWORD` (không commit). **Không** viết email/mật khẩu thật vào code.
- POM `pages/LoginPage.ts` như Mục 3.3 của bài giảng (có `heading`, `emailInput`, `passwordInput`, `loginButton`, `forgotPasswordLink`, `goto()`, `login()`).

| # | Cấp độ / Level | Chủ đề / Topic |
|---|---|---|
| 1 | Junior | File test đầu tiên + `describe` + `beforeEach` |
| 2 | Junior+ | `test.step` có trả giá trị, đọc lỗi |
| 3 | Middle | Annotations `skip` / `fixme` / `fail` / `slow` + dự đoán kết quả |
| 4 | Middle+ | `afterEach` thu bằng chứng + Tags + npm scripts + `--list` |
| 5 | Senior | Bộ test CRM an toàn khi chạy song song: `beforeAll` theo worker, dữ liệu duy nhất, dọn dẹp |

---

## Bài 1 — Junior: File test đăng nhập đầu tiên / First login test file

**Đề bài / Task:** Tạo `tests/crm/login-basic.spec.ts` gồm một `test.describe('CRM › Trang đăng nhập')` với 3 test:
1. Trang có heading "Login", ô "Email Address", ô "Password", nút "Login".
2. Đăng nhập hợp lệ → tiêu đề trang chứa "Dashboard".
3. Bấm "Forgot Password?" → URL chứa `forgot_password`.

`page.goto` chỉ được viết **một lần** (trong `beforeEach`).

**Gợi ý / Hint:** `test.beforeEach(async ({ page }) => ...)` đặt **bên trong** describe; dùng `getByRole` / `getByLabel`; `toHaveTitle(/Dashboard/)`.

**Tiêu chí đạt / Acceptance criteria:**
- [ ] File tên `*.spec.ts`, có `import { test, expect } from '@playwright/test'`.
- [ ] Chỉ 1 lần `page.goto`, nằm trong `beforeEach`.
- [ ] Không có `waitForTimeout`, không hardcode tài khoản.
- [ ] Chạy `npx playwright test tests/crm/login-basic.spec.ts --project=chromium` → `3 passed`.

---

## Bài 2 — Junior+: Chia bước với `test.step` và đọc lỗi / Steps & reading errors

**Đề bài / Task:**
1. Viết test "đăng nhập rồi mở Customers" chia 4 step: *Mở trang đăng nhập*, *Đăng nhập*, *Mở Customers* (qua menu trái `#side-menu`), *Kiểm tra bảng khách hàng*.
2. Step *Kiểm tra bảng khách hàng* **trả về** số dòng (`tbody tr`) của bảng `#clients`; ngoài step, assert số dòng ≥ 1.
3. Cố tình đổi tên nút thành `'Sign in'`, chạy lại, chép lỗi vào comment và trả lời: lỗi loại gì, ở step nào, dòng nào?

**Gợi ý / Hint:** `const rows = await test.step('...', async () => { ...; return await locator.count(); })`. Bảng DataTables có thể tải dữ liệu bất đồng bộ — chờ dòng đầu tiên hiển thị trước khi `count()`.

**Tiêu chí đạt:**
- [ ] HTML report hiện đúng 4 step với tên tiếng Việt.
- [ ] Giá trị trả về từ step được dùng ở ngoài.
- [ ] Giải thích được lỗi `Test timeout of 30000ms exceeded` + `waiting for getByRole('button', { name: 'Sign in' })`.

---

## Bài 3 — Middle: Annotations và dự đoán kết quả / Annotations & predicting results

**Đề bài / Task:** Config có 2 project `chromium` và `firefox`. Viết file `tests/crm/annotations.spec.ts` gồm:
1. Test A — chỉ chạy trên Chromium (skip có lý do trên trình duyệt khác).
2. Test B — `fixme` với annotation `issue` trỏ tới một ticket giả định.
3. Test C — "bug đã biết": khẳng định checkbox "Remember me" **được tick sẵn** (thực tế không tick) → đánh dấu `test.fail`.
4. Test D — đăng nhập + mở Customers, đánh dấu `test.slow()`; in ra `testInfo.timeout` để chứng minh timeout ×3.

Trước khi chạy, **viết dự đoán** vào bảng: mỗi test × mỗi project → passed / skipped / failed. Sau đó chạy và so sánh.

**Gợi ý / Hint:** `test.skip(browserName !== 'chromium', '...')`; `test.fixme(true, '...')` hoặc `test.fixme('title', body)`; `toBeChecked({ timeout: 2_000 })` để test C fail nhanh.

**Tiêu chí đạt:**
- [ ] Mọi `skip`/`fixme`/`fail` đều có **lý do**.
- [ ] Bảng dự đoán khớp kết quả thực tế: `3 skipped`, `5 passed`, không có failed (xem đáp án).
- [ ] Giải thích được: nếu app sửa bug ở test C thì chuyện gì xảy ra?

---

## Bài 4 — Middle+: Bằng chứng khi lỗi + Tags + npm scripts / Evidence, tags & scripts

**Đề bài / Task:**
1. Tạo file `tests/crm/login-tags.spec.ts`:
   - `describe` gắn tag `@crm`.
   - `afterEach` có tiêu đề "Thu thập bằng chứng khi lỗi": nếu `status !== expectedStatus` → attach screenshot toàn trang (`image/png`) + JSON `{ titlePath, status, retry, url }`.
   - 4 test: *đăng nhập hợp lệ* (`@smoke`, `@regression`), *mật khẩu sai* (`@regression`), *quên mật khẩu* (`@regression`), *checklist UI đầy đủ* (`@regression`, `@slow`).
2. Thêm npm scripts: `test:smoke`, `test:regression` (bỏ `@slow`), `test:crm-or-book` (regex OR `@crm|@book`), `test:list`.
3. Dùng `--list` chứng minh mỗi script chọn đúng số test.
4. Cố tình làm fail test *đăng nhập hợp lệ* (đổi regex title) và mở HTML report, lọc `@smoke s:failed`, chỉ ra 2 attachment.

**Gợi ý / Hint:** Mảng tag `{ tag: ['@smoke', '@regression'] }`; trong JSON của `package.json`, nháy kép phải escape `\"`; truyền thêm tham số: `npm run test:smoke -- --list`.

**Tiêu chí đạt:**
- [ ] `npm run test:smoke -- --list` → `Total: 1 test`; `npm run test:regression -- --list` → `Total: 3 tests`.
- [ ] Khi pass: không có attachment tự thêm. Khi fail: có `screenshot-khi-loi` và `thong-tin-loi`.
- [ ] Không attach mật khẩu/token.

---

## Bài 5 — Senior: Bộ test CRM an toàn khi chạy song song / Parallel-safe CRM suite

**Đề bài / Task:** Viết `tests/crm/customers-parallel.spec.ts` chạy được với `fullyParallel: true` và `--workers=4` **mà không flaky**:
1. `beforeAll` (theo worker): dùng `playwright.request.newContext()` kiểm tra trang đăng nhập CRM trả HTTP 200; log `workerIndex`. **Không** dùng `page` trong `beforeAll`.
2. `beforeEach`: đăng nhập qua `LoginPage` (POM, `login()` bọc `test.step(..., { box: true })`).
3. 3 test, mỗi test **tự tạo** một khách hàng có tên duy nhất (`PW-A8-w{workerIndex}-{Date.now()}`), kiểm tra:
   - (a) sau khi Save, URL có dạng `/admin/clients/client/{id}`;
   - (b) tìm theo tên trong ô Search của danh sách → thấy đúng 1 dòng chứa tên đó;
   - (c) tên công ty hiển thị trong ô `#company` khi mở lại trang chi tiết.
4. `afterEach`: **luôn dọn dẹp** khách hàng đã tạo (kể cả khi test fail) + attach bằng chứng khi lỗi.
5. Viết đoạn giải thích (comment đầu file): vì sao không chia sẻ `page`/khách hàng giữa các test, và `beforeAll` chạy mấy lần với 4 worker.

**Gợi ý / Hint:**
- Lưu `customerId` vào biến `let` trong describe, **reset về `undefined` trong `beforeEach`**.
- Lấy id từ URL: `/\/admin\/clients\/client\/(\d+)/`.
- Perfex CRM có route xoá khách hàng `/admin/clients/delete/{id}` (GET, cần đã đăng nhập). ⚠️ Hãy **kiểm tra DOM/route thực tế** trên demo trước khi dựa vào — nếu khác, xoá qua UI (link Delete trong hàng, xác nhận dialog bằng `page.once('dialog', d => d.accept())`).
- Ô tìm kiếm: `input[type=search][aria-controls="clients"]`.

**Tiêu chí đạt:**
- [ ] `npx playwright test tests/crm/customers-parallel.spec.ts --workers=4 --repeat-each=2` → toàn bộ passed.
- [ ] Mỗi test chạy riêng bằng `file:line` cũng pass.
- [ ] Sau khi chạy, tìm `PW-A8-` trên CRM không còn khách hàng nào do mình tạo.
- [ ] Không có biến dùng chung giữa test ngoài những biến được gán lại trong `beforeEach`.

---

# Đáp án / Solutions

## Đáp án Bài 1

```ts
// tests/crm/login-basic.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/LoginPage';

test.describe('CRM › Trang đăng nhập', () => {
  let loginPage: LoginPage;

  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page);
    await loginPage.goto();                                    // page.goto duy nhất (nằm trong POM)
  });

  test('hiển thị đủ thành phần form', async () => {
    await expect(loginPage.heading).toBeVisible();
    await expect(loginPage.emailInput).toBeVisible();
    await expect(loginPage.passwordInput).toBeVisible();
    await expect(loginPage.loginButton).toBeEnabled();
  });

  test('đăng nhập hợp lệ vào Dashboard', async ({ page }) => {
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
  });

  test('link quên mật khẩu mở đúng trang', async ({ page }) => {
    await loginPage.forgotPasswordLink.click();
    await expect(page).toHaveURL(/forgot_password/);
  });
});
```

**Giải thích / Explanation:**
1. `let loginPage` khai báo ở describe, **gán mới** trong `beforeEach` → mỗi test có object riêng gắn với `page` riêng.
2. `loginPage.goto()` gọi `page.goto('/admin/authentication')` và chờ heading — đáp ứng "chỉ 1 lần goto".
3. Test 1 không cần fixture `page` vì dùng locator trong POM (`async () =>`).
4. Kết quả mong đợi:

```text
  ✓  1 [chromium] › tests\crm\login-basic.spec.ts:12:7 › CRM › Trang đăng nhập › hiển thị đủ thành phần form (1.6s)
  ✓  2 [chromium] › tests\crm\login-basic.spec.ts:19:7 › CRM › Trang đăng nhập › đăng nhập hợp lệ vào Dashboard (3.2s)
  ✓  3 [chromium] › tests\crm\login-basic.spec.ts:24:7 › CRM › Trang đăng nhập › link quên mật khẩu mở đúng trang (1.9s)

  3 passed (4.0s)
```

---

## Đáp án Bài 2

```ts
// tests/crm/login-steps.spec.ts
import { test, expect } from '@playwright/test';

test('đăng nhập rồi mở Customers', async ({ page }) => {
  await test.step('Mở trang đăng nhập', async () => {
    await page.goto('/admin/authentication');
    await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
  });

  await test.step('Đăng nhập', async () => {
    await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
    await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
    await page.getByRole('button', { name: 'Login' }).click();
    await expect(page).toHaveTitle(/Dashboard/);
  });

  await test.step('Mở Customers', async () => {
    await page.locator('#side-menu').getByRole('link', { name: 'Customers', exact: true }).click();
    await expect(page).toHaveURL(/\/admin\/clients/);
  });

  const rowCount = await test.step('Kiểm tra bảng khách hàng', async () => {
    const rows = page.locator('#clients tbody tr');
    await expect(rows.first()).toBeVisible();            // chờ DataTables tải xong dòng đầu
    return await rows.count();
  });

  expect(rowCount).toBeGreaterThanOrEqual(1);
});
```

**Giải thích:**
- Mỗi step có `expect` "chốt" cuối bước → khi lỗi, report đánh dấu đỏ đúng bước nghiệp vụ.
- `rows.first().toBeVisible()` là web-first → chờ bảng render; sau đó `count()` (không tự chờ) mới đáng tin.
- `rowCount` là `number` — giá trị trả về của step.

**Phần 3 — lỗi khi đổi tên nút thành `'Sign in'`:**

```text
  1) [chromium] › tests\crm\login-steps.spec.ts:3:5 › đăng nhập rồi mở Customers ─────────────

    Test timeout of 30000ms exceeded.

    Error: locator.click: Test timeout of 30000ms exceeded.
    Call log:
      - waiting for getByRole('button', { name: 'Sign in' })

      11 |     await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
    > 12 |     await page.getByRole('button', { name: 'Sign in' }).click();
         |                                                          ^
```

- **Loại lỗi:** timeout khi chờ phần tử (locator không khớp gì).
- **Step:** "Đăng nhập" (report hiện bước này màu đỏ, 2 bước sau không chạy).
- **Dòng:** 12. **Nguyên nhân:** nút trên CRM tên "Login". Không phải tăng timeout — phải sửa locator.

---

## Đáp án Bài 3

```ts
// tests/crm/annotations.spec.ts
import { test, expect } from '@playwright/test';

test.describe('CRM › Annotations', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/admin/authentication');
  });

  test('A - chỉ chạy trên Chromium', async ({ page, browserName }) => {
    test.skip(browserName !== 'chromium', 'Baseline UI chỉ duy trì cho Chromium');
    await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
  });

  test('B - đăng nhập bằng SSO', {
    annotation: { type: 'issue', description: 'https://jira.example.com/browse/CRM-SSO-1' },
  }, async () => {
    test.fixme(true, 'Chưa có môi trường SSO — CRM-SSO-1');
  });

  test('C - Remember me được tick sẵn (bug đã biết DEMO-1)', async ({ page }) => {
    test.fail(true, 'DEMO-1: yêu cầu nghiệp vụ là tick sẵn, app chưa làm');
    await expect(page.getByRole('checkbox', { name: 'Remember me' })).toBeChecked({ timeout: 2_000 });
  });

  test('D - đăng nhập và mở Customers (chậm)', async ({ page }, testInfo) => {
    test.slow();
    console.log(`timeout hiện tại: ${testInfo.timeout}ms`);   // 90000 nếu config timeout = 30000
    await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
    await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
    await page.getByRole('button', { name: 'Login' }).click();
    await expect(page).toHaveTitle(/Dashboard/);              // chờ đăng nhập xong rồi mới chuyển trang
    await page.goto('/admin/clients');
    await expect(page.locator('#clients')).toBeVisible();
  });
});
```

**Bảng dự đoán / Prediction table:**

| Test | chromium | firefox |
|---|---|---|
| A | passed | skipped |
| B | skipped (fixme) | skipped (fixme) |
| C | passed (fail đúng dự đoán) | passed (fail đúng dự đoán) |
| D | passed | passed |

→ Tổng: `3 skipped`, `5 passed`. Lưu ý: test bị skip **bên trong** body (A trên firefox, B) vẫn chạy `beforeEach` trước khi gặp lệnh skip — muốn bỏ cả hook, dùng skip ở cấp describe: `test.skip(({ browserName }) => browserName !== 'chromium', '...')`.

**Nếu app sửa bug của test C:** assertion pass → runner báo **failed** với thông điệp `Expected to fail, but passed.` → đó là tín hiệu để gỡ `test.fail` và biến test C thành test bình thường. Đây là ưu điểm của `fail` so với `skip`: nó **tự nhắc** khi bug được sửa.

**`test.slow()`:** nhân 3 timeout của test (30 s → 90 s); in ra `timeout hiện tại: 90000ms`.

---

## Đáp án Bài 4

```ts
// tests/crm/login-tags.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/LoginPage';

test.describe('CRM › Đăng nhập', { tag: '@crm' }, () => {
  let loginPage: LoginPage;

  test.beforeEach('Mở trang đăng nhập', async ({ page }) => {
    loginPage = new LoginPage(page);
    await loginPage.goto();
  });

  test.afterEach('Thu thập bằng chứng khi lỗi', async ({ page }, testInfo) => {
    if (testInfo.status === testInfo.expectedStatus) return;

    await testInfo.attach('screenshot-khi-loi', {
      body: await page.screenshot({ fullPage: true }),
      contentType: 'image/png',
    });
    await testInfo.attach('thong-tin-loi', {
      body: JSON.stringify({
        titlePath: testInfo.titlePath,
        status: testInfo.status,
        retry: testInfo.retry,
        url: page.url(),
      }, null, 2),
      contentType: 'application/json',
    });
  });

  test('đăng nhập hợp lệ', { tag: ['@smoke', '@regression'] }, async ({ page }) => {
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
  });

  test('mật khẩu sai bị từ chối', { tag: '@regression' }, async ({ page }) => {
    await loginPage.login(process.env.CRM_USER!, `sai-${Date.now()}`);
    await expect(page).toHaveURL(/authentication/);
    await expect(loginPage.loginButton).toBeVisible();
  });

  test('quên mật khẩu', { tag: '@regression' }, async ({ page }) => {
    await loginPage.forgotPasswordLink.click();
    await expect(page).toHaveURL(/forgot_password/);
  });

  test('checklist UI đầy đủ', { tag: ['@regression', '@slow'] }, async ({ page }) => {
    await expect(loginPage.heading).toBeVisible();
    await expect(loginPage.emailInput).toBeEditable();
    await expect(loginPage.passwordInput).toHaveAttribute('type', 'password');
    await expect(page.getByRole('checkbox', { name: 'Remember me' })).not.toBeChecked();
    await expect(loginPage.forgotPasswordLink).toHaveAttribute('href', /forgot_password/);
  });
});
```

```json
{
  "scripts": {
    "test": "playwright test",
    "test:smoke": "playwright test --grep @smoke",
    "test:regression": "playwright test --grep @regression --grep-invert @slow",
    "test:crm-or-book": "playwright test --grep \"@crm|@book\"",
    "test:list": "playwright test --list",
    "report": "playwright show-report"
  }
}
```

**Kiểm tra bằng `--list` (1 project chromium):**

```text
PS> npm run test:smoke -- --list
Listing tests:
  [chromium] › crm\login-tags.spec.ts:28:7 › CRM › Đăng nhập › đăng nhập hợp lệ @crm @smoke @regression
Total: 1 test in 1 file

PS> npm run test:regression -- --list
Listing tests:
  [chromium] › crm\login-tags.spec.ts:28:7 › CRM › Đăng nhập › đăng nhập hợp lệ @crm @smoke @regression
  [chromium] › crm\login-tags.spec.ts:33:7 › CRM › Đăng nhập › mật khẩu sai bị từ chối @crm @regression
  [chromium] › crm\login-tags.spec.ts:39:7 › CRM › Đăng nhập › quên mật khẩu @crm @regression
Total: 3 tests in 1 file
```

**Giải thích:**
- `--grep @regression` chọn 4 test, `--grep-invert @slow` loại "checklist UI" → còn 3.
- `"\"@crm|@book\""`: trong JSON phải viết `\"`; khi npm chạy qua `cmd.exe`, dấu nháy kép giữ `|` không bị hiểu thành pipe.
- `npm run <script> -- <args>`: mọi thứ sau `--` được nối vào lệnh.
- Khi fail, terminal và HTML report liệt kê `screenshot-khi-loi` (ảnh) và `thong-tin-loi` (JSON). Lọc report bằng `@smoke s:failed` → chỉ còn test "đăng nhập hợp lệ".
- `titlePath` chỉ chứa đường dẫn file và tiêu đề — **không** có mật khẩu.

---

## Đáp án Bài 5

```ts
// tests/crm/customers-parallel.spec.ts
/**
 * Vì sao không chia sẻ page/khách hàng giữa các test?
 * - fullyParallel + 4 worker: các test chạy ở các TIẾN TRÌNH khác nhau, không chung bộ nhớ.
 * - Page dùng chung => test phụ thuộc thứ tự, không retry riêng được, dễ flaky.
 * - beforeAll chạy 1 lần MỖI worker (tối đa 4 lần ở đây) và chạy lại khi worker bị thay sau một test fail.
 * => Mỗi test: page riêng (fixture), khách hàng riêng (tên duy nhất), tự dọn trong afterEach.
 */
import { test, expect, type Page } from '@playwright/test';
import { LoginPage } from '../../pages/LoginPage';

const CRM_URL = process.env.CRM_URL ?? 'https://crm.anhtester.com';

test.describe('CRM › Customers (song song)', { tag: ['@crm', '@regression'] }, () => {
  test.describe.configure({ mode: 'parallel' });

  let customerId: string | undefined;
  let companyName: string;

  test.beforeAll('Kiểm tra CRM sẵn sàng', async ({ playwright }, workerInfo) => {
    const api = await playwright.request.newContext({ baseURL: CRM_URL });
    const res = await api.get('/admin/authentication');
    expect(res.status(), 'Trang đăng nhập CRM phải trả 200').toBe(200);
    await api.dispose();
    console.log(`[beforeAll] worker #${workerInfo.workerIndex} sẵn sàng`);
  });

  test.beforeEach('Đăng nhập & chuẩn bị dữ liệu duy nhất', async ({ page }, testInfo) => {
    customerId = undefined;                                       // reset trạng thái mỗi test
    companyName = `PW-A8-w${testInfo.workerIndex}-${Date.now()}`;

    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
  });

  test.afterEach('Dọn dẹp & bằng chứng', async ({ page }, testInfo) => {
    if (testInfo.status !== testInfo.expectedStatus) {
      await testInfo.attach('screenshot-khi-loi', {
        body: await page.screenshot({ fullPage: true }),
        contentType: 'image/png',
      });
    }
    if (customerId) {
      // ⚠️ Route của Perfex CRM — kiểm tra lại trên demo trước khi dùng.
      await page.goto(`/admin/clients/delete/${customerId}`);
      await page.goto('/admin/clients');
      await page.locator('input[type=search][aria-controls="clients"]').fill(companyName);
      await expect(page.locator('#clients tbody')).not.toContainText(companyName);
    }
  });

  async function createCustomer(page: Page, name: string): Promise<string> {
    return await test.step(`Tạo khách hàng ${name}`, async () => {
      await page.goto('/admin/clients/client');
      await page.locator('#company').fill(name);
      await page.getByRole('button', { name: 'Save', exact: true }).click();
      await expect(page).toHaveURL(/\/admin\/clients\/client\/\d+/);
      const id = page.url().match(/\/admin\/clients\/client\/(\d+)/)?.[1];
      if (!id) throw new Error(`Không lấy được id khách hàng từ URL ${page.url()}`);
      return id;
    }, { box: true });
  }

  test('(a) Save tạo URL chi tiết có id', async ({ page }) => {
    customerId = await createCustomer(page, companyName);
    expect(customerId).toMatch(/^\d+$/);
  });

  test('(b) tìm thấy khách hàng trong danh sách', async ({ page }) => {
    customerId = await createCustomer(page, companyName);

    await test.step('Tìm theo tên', async () => {
      await page.goto('/admin/clients');
      await page.locator('input[type=search][aria-controls="clients"]').fill(companyName);
      const matched = page.locator('#clients tbody tr').filter({ hasText: companyName });
      await expect(matched).toHaveCount(1);
    });
  });

  test('(c) mở lại chi tiết thấy đúng tên công ty', async ({ page }) => {
    customerId = await createCustomer(page, companyName);

    await page.goto(`/admin/clients/client/${customerId}`);
    await expect(page.locator('#company')).toHaveValue(companyName);
  });
});
```

**Giải thích chi tiết / Detailed explanation:**

| Phần | Vì sao / Why |
|---|---|
| `mode: 'parallel'` | Các test trong describe chạy song song kể cả khi config không bật `fullyParallel`. |
| `beforeAll` + `playwright.request.newContext` | `playwright` là fixture worker-scoped → hợp lệ trong `beforeAll`. Chỉ kiểm tra "sức khoẻ" — không tạo trạng thái UI. |
| `customerId = undefined` trong `beforeEach` | Biến ở describe sống **trong một worker**; reset để test sau không xoá nhầm khách hàng của test trước. |
| Tên `PW-A8-w{worker}-{Date.now()}` | Duy nhất giữa các worker và các lần chạy trên demo dùng chung. |
| `createCustomer` dùng `test.step(..., { box: true })` | Report hiện bước nghiệp vụ "Tạo khách hàng ..."; lỗi trỏ về dòng gọi trong test. |
| `afterEach` dọn dẹp | Chạy cả khi test fail → không để rác trên demo. Kiểm tra lại bằng ô Search để chắc đã xoá. |
| `filter({ hasText })` + `toHaveCount(1)` | Web-first: chờ DataTables lọc xong, khẳng định đúng 1 dòng. |
| `toHaveValue(companyName)` | Ô `#company` là input → so sánh **value**, không phải text. |

**Kết quả mong đợi với `--workers=4 --repeat-each=2`:**

```text
Running 6 tests using 4 workers
[beforeAll] worker #0 sẵn sàng
[beforeAll] worker #1 sẵn sàng
[beforeAll] worker #2 sẵn sàng
[beforeAll] worker #3 sẵn sàng
  ✓  1 [chromium] › ... › (a) Save tạo URL chi tiết có id (5.8s)
  ...
  6 passed (14.2s)
```

→ `beforeAll` chạy **4 lần** (mỗi worker một lần), đúng như phân tích. Nếu xoá nhầm route hoặc route khác trên demo, bước kiểm tra `not.toContainText(companyName)` sẽ fail ngay — báo cho em biết dọn dẹp chưa thành công thay vì âm thầm để rác.

**Mở rộng Senior:** chuyển đăng nhập sang **setup project + `storageState`** (Bài 11) và chuyển `createCustomer` + cleanup thành **fixture** `customer` (Bài 10) để mọi file dùng lại, cleanup tự động sau `use()`.
