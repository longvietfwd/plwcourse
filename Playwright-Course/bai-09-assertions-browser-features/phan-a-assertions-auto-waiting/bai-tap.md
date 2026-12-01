# 5. Thực hành / Practice — Bài 9 (Phần A): Assertion và Auto-Waiting

> Quy ước chung / Conventions:
> - Thông tin đăng nhập CRM đọc từ `process.env.CRM_USER` / `process.env.CRM_PASSWORD`.
> - Dữ liệu tạo trên demo dùng chung phải **duy nhất** (`Date.now()`) và được **dọn dẹp**.
> - **Không** dùng `waitForTimeout` trong lời giải.
> - Trước khi dùng một câu chữ (thông báo lỗi, tên nút) chưa có trong bài học, hãy mở DevTools (F12) kiểm tra trên trang thật.

Quay lại bài học / Back to lesson: [README.md](./README.md)

---

## Bài 1 — Junior: Kiểm tra giao diện trang đăng nhập / Login page UI checks

**Đề bài / Task:** Viết test mở `https://crm.anhtester.com/admin/authentication` và khẳng định:
1. Title tab **không** chứa "Dashboard"; heading "Login" hiển thị.
2. Ô "Email Address" và "Password" có thể nhập (editable); ô Password có `type="password"`.
3. Checkbox "Remember me" chưa được chọn; sau khi check thì đã chọn.
4. Link "Forgot Password?" có `href` chứa `forgot_password`.

**Gợi ý / Hint:** Dùng `getByRole`, `getByLabel`, và các matcher `toBeVisible`, `toBeEditable`, `toHaveAttribute`, `toBeChecked`, `.not`.

**Tiêu chí đạt / Acceptance criteria:**
- 100% là web-first assertion (`await expect(locator|page)`), không có `isVisible()`/`textContent()` + generic.
- Không có CSS selector dài.
- Test pass 10/10 lần với `--repeat-each=10`.

---

## Bài 2 — Junior+: Đăng nhập hợp lệ và không hợp lệ (POM) / Valid & invalid login with POM

**Đề bài / Task:**
1. Tạo `LoginPage` (POM) có `goto()`, `login(email, password)`, `expectError(message)`.
2. Viết 2 test:
   - Valid: đăng nhập bằng biến môi trường → URL **chính xác** `https://crm.anhtester.com/admin/`, title chứa "Dashboard", menu "Customers" hiển thị trong `#side-menu`.
   - Invalid: email giả duy nhất + mật khẩu sai → thông báo lỗi hiển thị, URL vẫn chứa `/admin/authentication`.

**Gợi ý / Hint:** `toHaveURL(string)` khớp chính xác; `toHaveURL(regex)` khớp một phần. Thông báo lỗi dùng regex `/i`.

**Tiêu chí đạt / Acceptance criteria:**
- Locator chỉ khai báo trong POM; assertion kết quả nằm trong test (hoặc phương thức `expect...` có tên nghiệp vụ trong POM).
- Không hard-code thông tin đăng nhập.
- Dùng `test.describe` gom 2 test.

---

## Bài 3 — Middle: Data-driven negative tests + Soft assertion

**Đề bài / Task:**
1. Từ một mảng dữ liệu, sinh ≥ 3 test login thất bại (email trống, password trống, sai mật khẩu). Mỗi test có tên riêng.
2. Viết thêm 1 test "UI checklist" dùng **`expect.soft`** kiểm tra ≥ 5 điểm của trang login; cuối test dừng nếu đã có lỗi soft.

**Gợi ý / Hint:** `for (const c of cases) test(\`...${c.name}\`, ...)`; `test.info().errors`.
Lưu ý: nếu trường có `required`, lỗi là tooltip của trình duyệt (không có trong DOM) → kiểm tra `validity.valueMissing`.

**Tiêu chí đạt / Acceptance criteria:**
- Báo cáo hiện 3 tên test khác nhau.
- Khi cố tình sửa 2 kỳ vọng soft cho sai, báo cáo liệt kê **cả 2** lỗi trong một lần chạy.
- Giải thích được vì sao **không** dùng soft cho bước đăng nhập ở bài 2.

---

## Bài 4 — Middle+: Chờ API trên Book SPA / Waiting for the Book SPA API

**Đề bài / Task:**
1. Mở `https://book.anhtester.com/` và **chờ response** `GET /api/book` (bất kể query, ví dụ `?limit=1`). Khẳng định status 2xx và `list` là mảng.
2. Ghi lại (log) danh sách URL các request `/api/...` mà SPA gọi khi khởi động; dùng `expect.poll` để khẳng định có ít nhất 1 request.
3. Dùng `page.route` làm **chậm** response `/api/book` 3 giây; chứng minh test vẫn pass mà **không** có `waitForTimeout` trong luồng test, và thời gian chờ ≥ 3s.
4. Dùng `request` fixture gọi `GET /api/book?limit=1` và dùng `expect(...).toPass()` (timeout 10s) để khẳng định status 200 và `list.length <= 1`.

**Gợi ý / Hint:** Tạo promise `waitForResponse` **trước** `goto`; so sánh `new URL(r.url()).pathname === '/api/book'`; `route.fetch()` + `route.fulfill({ response })`.

**Tiêu chí đạt / Acceptance criteria:**
- Không race condition (promise tạo trước hành động).
- `toPass` có `timeout` rõ ràng.
- Bộ lọc response đủ chặt (không bắt nhầm `/api/book/{id}` hay `/api/category-book`).

---

## Bài 5 — Senior: Sửa bộ test flaky + cấu hình timeout / Fix a flaky suite & configure timeouts

**Đề bài / Task:** Một đồng nghiệp viết test sau, chạy CI lúc pass lúc fail:

```ts
import { test, expect } from '@playwright/test';

test('customer search', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication', { waitUntil: 'networkidle' });
  await page.fill('#email', 'admin@xxx.com');
  await page.fill('#password', 'my-secret-pass');
  await page.click('button[type=submit]');
  await page.waitForTimeout(3000);
  expect(page.url()).toBe('https://crm.anhtester.com/admin/');
  await page.goto('https://crm.anhtester.com/admin/clients');
  await page.fill('input[type=search]', 'Acme');
  await page.waitForTimeout(2000);
  const rows = await page.locator('table#clients tbody tr').count();
  expect(rows).toBe(1);
  expect(page.locator('table#clients')).toContainText('Acme');
});
```

1. Liệt kê **tất cả** vấn đề (flaky, bảo mật, bảo trì).
2. Viết lại thành test ổn định: dùng POM (`LoginPage`, `CustomersPage`), tạo customer **của riêng test** (tên duy nhất), tìm kiếm, khẳng định đúng 1 dòng, dọn dẹp.
3. Viết `playwright.config.ts` phần timeout/retry/trace hợp lý cho CI và giải thích từng giá trị.
4. Mô tả quy trình phát hiện & xử lý flaky (lệnh chạy, đọc trace, quarantine).

**Gợi ý / Hint:** `--repeat-each`, `retries`, `trace: 'on-first-retry'`, `actionTimeout`, `navigationTimeout`, `expect.timeout`, `globalTimeout`.

**Tiêu chí đạt / Acceptance criteria:**
- Tìm được ≥ 8 vấn đề.
- Không còn `waitForTimeout`, `networkidle`, `page.url()` + generic, `count()` + generic, assertion thiếu `await`.
- Test chạy `--repeat-each=10 --workers=2` đều pass (dữ liệu không đụng nhau giữa các lần lặp).

---

# Đáp án / Solutions

> Các POM dùng chung đặt trong `pages/`. Đường dẫn import trong lời giải giả định file test nằm ở `tests/`.

## Đáp án Bài 1 — Junior

```ts
import { test, expect } from '@playwright/test';

test('CRM login page UI', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');

  // 1. Title + heading
  await expect(page).not.toHaveTitle(/Dashboard/);
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();

  // 2. Inputs
  await expect(page.getByLabel('Email Address')).toBeEditable();
  const password = page.getByLabel('Password');
  await expect(password).toBeEditable();
  await expect(password).toHaveAttribute('type', 'password');

  // 3. Remember me
  const remember = page.getByLabel('Remember me');
  await expect(remember).not.toBeChecked();
  await remember.check();
  await expect(remember).toBeChecked();

  // 4. Forgot password link
  await expect(page.getByRole('link', { name: 'Forgot Password?' }))
    .toHaveAttribute('href', /forgot_password/);
});
```

**Giải thích / Explanation:**
- `not.toHaveTitle(/Dashboard/)` — web-first, cũng tự chờ (chờ cho đến khi title *không* khớp).
- `toBeEditable()` bao gồm enabled + không readonly.
- `getByLabel('Password')` dựa vào `<label for="password">` — bền hơn `#password` vì gắn với thứ người dùng thấy. (Nếu label "Password" khớp nhiều phần tử, thêm `{ exact: true }`.)
- `check()` tự chờ checkbox Visible/Stable/Enabled; sau đó assert trạng thái.
- Chạy kiểm tra ổn định: `npx playwright test --repeat-each=10`.

---

## Đáp án Bài 2 — Junior+

```ts
// pages/LoginPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;

  constructor(private readonly page: Page) {
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password', { exact: true });
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
    await expect(this.loginButton).toBeVisible();
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }

  async expectError(message: string | RegExp) {
    await expect(this.page.getByText(message)).toBeVisible();
    await expect(this.page).toHaveURL(/\/admin\/authentication/);
  }
}
```

```ts
// tests/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test.describe('CRM login', () => {
  test('valid credentials open the dashboard', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);

    await expect(page).toHaveURL('https://crm.anhtester.com/admin/');
    await expect(page).toHaveTitle(/Dashboard/);
    await expect(page.locator('#side-menu').getByRole('link', { name: 'Customers' })).toBeVisible();
  });

  test('invalid password shows an error', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(`nobody_${Date.now()}@example.com`, 'wrong-password');

    await loginPage.expectError(/invalid email or password/i); // xác nhận câu chữ thật trên trang
    await expect(page).not.toHaveTitle(/Dashboard/);
  });
});
```

**Giải thích / Explanation:**
- `goto()` kết thúc bằng một assertion "trang đã sẵn sàng" → các bước sau không phụ thuộc thời gian tải.
- `toHaveURL('https://crm.anhtester.com/admin/')` (chuỗi) khớp **chính xác**, đúng yêu cầu; nó tự chờ redirect sau khi bấm Login.
- `expectError` là assertion có tên nghiệp vụ, tái sử dụng cho nhiều test negative.
- `#side-menu` thu hẹp phạm vi để link "Customers" không trùng với chỗ khác trên Dashboard (tránh strict mode violation).

---

## Đáp án Bài 3 — Middle

```ts
// tests/login-negative.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

type Case = { name: string; email: string; password: string; error: RegExp };

const cases: Case[] = [
  { name: 'empty email',    email: '',                                 password: 'abc123', error: /email address.*required/i },
  { name: 'empty password', email: 'someone@example.com',              password: '',       error: /password.*required/i },
  { name: 'wrong password', email: `nobody_${Date.now()}@example.com`, password: 'wrong',  error: /invalid email or password/i },
];

test.describe('CRM login - negative', () => {
  for (const c of cases) {
    test(`login fails: ${c.name}`, async ({ page }) => {
      const loginPage = new LoginPage(page);
      await loginPage.goto();
      await loginPage.login(c.email, c.password);

      const emptyField = c.email === '' ? loginPage.emailInput
                       : c.password === '' ? loginPage.passwordInput
                       : null;

      if (emptyField && (await emptyField.getAttribute('required')) !== null) {
        // Trình duyệt chặn submit: lỗi là tooltip gốc, không nằm trong DOM
        const missing = await emptyField.evaluate((el: HTMLInputElement) => el.validity.valueMissing);
        expect(missing).toBe(true);
        await expect(page).toHaveURL(/\/admin\/authentication/);
      } else {
        await loginPage.expectError(c.error);
      }
    });
  }

  test('login page UI checklist (soft)', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();

    await expect.soft(page.getByRole('heading', { name: 'Login' })).toBeVisible();
    await expect.soft(loginPage.emailInput).toBeEditable();
    await expect.soft(loginPage.passwordInput).toHaveAttribute('type', 'password');
    await expect.soft(page.getByLabel('Remember me')).not.toBeChecked();
    await expect.soft(page.getByRole('link', { name: 'Forgot Password?' })).toHaveAttribute('href', /forgot_password/);
    await expect.soft(loginPage.loginButton).toBeEnabled();

    expect(test.info().errors, 'UI checklist has failures').toHaveLength(0);
  });
});
```

**Giải thích / Explanation:**
- Vòng `for...of` ở cấp `describe` sinh 3 test có tên riêng → báo cáo rõ kịch bản nào hỏng.
- Nhánh `if` ở đây **không** thay assertion; nó chọn *loại* assertion phù hợp với cách trang hiển thị lỗi (tooltip trình duyệt vs thông báo server). Cả 2 nhánh đều có `expect`. Khi đã biết chắc hành vi thật của CRM, em nên xoá nhánh thừa để test đơn giản hơn.
- `expect.soft` cho 6 kiểm tra UI độc lập; thử sửa 2 kỳ vọng sai (ví dụ `type` = `'text'` và heading `'Sign in'`) → báo cáo liệt kê cả 2 lỗi + lỗi tổng ở dòng cuối.
- Vì sao bài 2 không dùng soft cho đăng nhập: các bước sau **phụ thuộc** vào việc đăng nhập thành công; soft sẽ để test chạy tiếp và sinh ra lỗi dây chuyền khó hiểu.

---

## Đáp án Bài 4 — Middle+

```ts
// tests/book-waiting.spec.ts
import { test, expect } from '@playwright/test';

const BOOK_URL = 'https://book.anhtester.com/';
const isBookList = (url: string) => new URL(url).pathname === '/api/book';

test.describe('Book SPA waiting', () => {
  test('waits for GET /api/book on load', async ({ page }) => {
    const apiCalls: string[] = [];
    page.on('request', (req) => {
      if (new URL(req.url()).pathname.startsWith('/api/')) apiCalls.push(req.url());
    });

    const booksLoaded = page.waitForResponse(
      (r) => isBookList(r.url()) && r.request().method() === 'GET',
    );
    await page.goto(BOOK_URL);

    const res = await booksLoaded;
    await expect(res).toBeOK();
    const body = await res.json();
    expect(Array.isArray(body.list)).toBe(true);

    await expect.poll(() => apiCalls.length, { message: 'SPA should call /api/*' }).toBeGreaterThan(0);
    console.log('API calls on start:', apiCalls);
  });

  test('UI flow tolerates a slow API (mocked 3s delay)', async ({ page }) => {
    await page.route((url) => isBookList(url.href), async (route) => {
      const real = await route.fetch();
      await new Promise((resolve) => setTimeout(resolve, 3_000)); // delay lives in the mock, not in the test flow
      await route.fulfill({ response: real });
    });

    const start = Date.now();
    const booksLoaded = page.waitForResponse((r) => isBookList(r.url()));
    await page.goto(BOOK_URL);
    await expect(await booksLoaded).toBeOK();

    expect(Date.now() - start).toBeGreaterThanOrEqual(3_000);
  });

  test('API with toPass', async ({ request }) => {
    await expect(async () => {
      const res = await request.get('https://book.anhtester.com/api/book', { params: { limit: 1 } });
      expect(res.status()).toBe(200);
      const body = await res.json();
      expect(body.list.length).toBeLessThanOrEqual(1);
    }).toPass({ timeout: 10_000, intervals: [1_000, 2_000] });
  });
});
```

**Giải thích / Explanation:**
- `isBookList` so sánh **pathname chính xác** → không bắt nhầm `/api/book/{id}` hay `/api/category-book`; query `?limit=1` được bỏ qua.
- Promise `waitForResponse` được tạo **trước** `goto` → không race.
- `page.route` nhận một hàm `(url: URL) => boolean` để lọc; `route.fetch()` lấy response thật rồi trả lại sau 3s. Độ trễ nằm trong **mock** (mô phỏng mạng), không phải ngủ cứng trong luồng test.
- `expect.poll` dùng cho biến JS thay đổi theo thời gian (`apiCalls.length`).
- `toPass` lặp lại **cả request + assertion**; có `timeout` rõ ràng (mặc định của toPass là không giới hạn).
- Mở rộng: sau khi có `body.list`, em có thể assert UI hiển thị đúng tên sách đầu tiên bằng `await expect(page.getByText(body.list[0].<field>)).toBeVisible()` — kiểm tra tên trường thật trong response trước.

---

## Đáp án Bài 5 — Senior

### 1. Các vấn đề / Problems found

| # | Dòng | Vấn đề | Loại |
|---|---|---|---|
| 1 | `waitUntil: 'networkidle'` | Không đáng tin (polling/analytics), bị Playwright khuyên tránh | Flaky |
| 2 | `'admin@xxx.com'`, `'my-secret-pass'` | Hard-code thông tin đăng nhập | Bảo mật |
| 3 | `page.fill('#email')`, `page.click(...)` | API kiểu cũ trên `page` + CSS selector; nên dùng locator `getByLabel/getByRole` | Bảo trì |
| 4 | `waitForTimeout(3000)` | Ngủ cứng: chậm, vẫn có thể chưa đủ | Flaky |
| 5 | `expect(page.url()).toBe(...)` | Generic, không chờ | Flaky |
| 6 | Không có POM | Lặp code login ở mọi test | Bảo trì |
| 7 | `input[type=search]` | Có thể khớp nhiều ô search → strict mode; nên dùng `[aria-controls="clients"]` | Flaky/Bảo trì |
| 8 | `waitForTimeout(2000)` | Ngủ cứng chờ DataTables AJAX | Flaky |
| 9 | `count()` + `toBe(1)` | Không chờ | Flaky |
| 10 | Tìm "Acme" | Dữ liệu người khác trên demo dùng chung: có thể 0 hoặc nhiều dòng | Flaky (dữ liệu) |
| 11 | `expect(locator).toContainText` thiếu `await` | Promise bị bỏ rơi — assertion có thể không bao giờ được kiểm | Bug test |
| 12 | Không dọn dẹp | Rác dữ liệu trên demo | Vệ sinh dữ liệu |

### 2. Test viết lại / Rewritten test

```ts
// pages/CustomersPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class CustomersPage {
  readonly table: Locator;
  readonly searchBox: Locator;

  constructor(private readonly page: Page) {
    this.table = page.locator('table#clients');
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients');
    await expect(this.table).toBeVisible();
  }

  async search(text: string) {
    await this.searchBox.fill(text);
  }

  rowsWith(text: string): Locator {
    return this.table.locator('tbody tr').filter({ hasText: text });
  }
}
```

```ts
// pages/NewCustomerPage.ts
import { type Page, expect } from '@playwright/test';

export class NewCustomerPage {
  constructor(private readonly page: Page) {}

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients/client');
    await expect(this.page.locator('#company')).toBeEditable();
  }

  /** Creates a customer and returns its id parsed from the URL. */
  async create(company: string): Promise<string> {
    await this.page.locator('#company').fill(company);
    await this.page.getByRole('button', { name: 'Save' }).first().click(); // verify which Save button in DOM
    await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
    return this.page.url().match(/client\/(\d+)/)![1];
  }
}
```

```ts
// tests/customer-search.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';
import { NewCustomerPage } from '../pages/NewCustomerPage';

test('search finds exactly the customer created by this test', async ({ page }) => {
  const company = `PW Search ${Date.now()}-${test.info().repeatEachIndex}`;

  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await expect(page).toHaveURL('https://crm.anhtester.com/admin/');

  const newCustomer = new NewCustomerPage(page);
  await newCustomer.goto();
  const customerId = await newCustomer.create(company);

  try {
    const customers = new CustomersPage(page);
    await customers.goto();
    await customers.search(company);
    await expect(customers.rowsWith(company)).toHaveCount(1);
    await expect(customers.table).toContainText(company);
  } finally {
    // Cleanup — Perfex delete link pattern; confirm in DevTools (UI may instead use a Delete button + confirm)
    await page.goto(`https://crm.anhtester.com/admin/clients/delete/${customerId}`);
  }
});
```

**Giải thích / Explanation:**
- Tên công ty gồm `Date.now()` + `repeatEachIndex` → mỗi lần lặp/worker có dữ liệu riêng.
- Mọi "chờ" đều qua tín hiệu: `toHaveURL` sau login/save, `toBeVisible` bảng, `toHaveCount` sau tìm kiếm (DataTables AJAX).
- `try/finally` đảm bảo dọn dẹp kể cả khi assertion fail.
- ⚠️ Cách xoá phụ thuộc Perfex (URL `/admin/clients/delete/{id}` hoặc nút Delete trong menu dòng + hộp xác nhận). Hãy kiểm tra trên trang thật và điều chỉnh; bài POM (Bài 10) sẽ đóng gói thành `deleteCustomer()`.
- Khi đã học `storageState` (Bài 11), bước login chuyển vào setup project để test nhanh hơn.

### 3. Cấu hình / Config

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  timeout: 30_000,                          // 1 test tối đa 30s
  globalTimeout: 30 * 60 * 1000,            // cả suite CI tối đa 30 phút, tránh treo pipeline
  retries: process.env.CI ? 2 : 0,          // CI: retry để PHÁT HIỆN flaky; local: thấy lỗi ngay
  expect: {
    timeout: 5_000,                         // web-first assertion
    toPass: { timeout: 15_000 },            // trần mặc định cho toPass
  },
  use: {
    actionTimeout: 10_000,                  // click/fill > 10s → lỗi rõ ràng thay vì đợi hết 30s
    navigationTimeout: 15_000,              // goto/waitForURL
    trace: 'on-first-retry',                // có trace để điều tra flaky
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
});
```

Thứ tự hợp lý: `expect (5s) < action (10s) < navigation (15s) < test (30s)` → lỗi cụ thể nhất xuất hiện trước khi cả test bị giết.

### 4. Quy trình xử lý flaky / Flaky workflow

1. **Tái hiện:** `npx playwright test tests/customer-search.spec.ts --repeat-each=20 --workers=4`.
2. **Thu thập bằng chứng:** `--trace on` (hoặc lấy trace từ CI) → `npx playwright show-trace trace.zip`; xem call log, DOM snapshot, tab Network.
3. **Phân loại nguyên nhân:** thời gian (ngủ cứng/không chờ), dữ liệu (dùng chung), selector, môi trường.
4. **Cách ly tạm thời:** `test.fixme('flaky - JIRA-123')` hoặc tag `@quarantine` chạy ở job riêng; có hạn chót sửa.
5. **Sửa gốc** theo checklist chống flaky; xác nhận lại bằng `--repeat-each`.
6. **Theo dõi:** báo cáo HTML/CI đánh dấu `flaky`; đo tỉ lệ theo thời gian, không chấp nhận "pass ở retry" là bình thường.
