# 5. Thực hành / Practice — Bài 13 (Phần A): Debug & Reports

> Quay lại bài học / Back to lesson: [README.md](./README.md) · Phỏng vấn / Interview: [phong-van.md](./phong-van.md)

Quy ước / Conventions:
- Credentials chỉ lấy từ `process.env.CRM_USER`, `process.env.CRM_PASSWORD` (file `.env` không commit).
- Dữ liệu tạo trên site demo dùng chung phải **duy nhất** (`Date.now()`) và **được dọn** sau test.
- Không dùng `waitForTimeout` (trừ ví dụ ❌).

---

## Bài 1 — Junior: Đọc lỗi Terminal / Reading terminal errors

**Đề bài / Task:** Cho 3 đoạn output dưới đây. Với mỗi đoạn, hãy trả lời: (a) loại lỗi, (b) dòng nào trong output cho em biết điều đó, (c) nguyên nhân khả dĩ, (d) code sửa.

```text
// Output A
Error: locator.click: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('link', { name: 'New Customers' })

// Output B
Error: locator.fill: Error: strict mode violation: getByRole('textbox') resolved to 3 elements:
    1) <input id="email" type="email" name="email" …/> aka getByLabel('Email Address')
    2) <input id="password" type="password" name="password" …/> aka getByLabel('Password')
    3) <input …/> aka …

// Output C
Error: expect(page).toHaveTitle(expected) failed

Expected: "Dashboard"
Received: "Login"
Timeout:  5000ms
```

**Gợi ý / Hint:** Nhìn Call log có `resolved to` hay không; `aka` là gợi ý locator; Received cho biết trang hiện tại đang ở đâu.

**Tiêu chí đạt / Acceptance criteria:**
- Gọi đúng tên 3 loại lỗi: locator timeout, strict mode violation, assertion mismatch.
- Chỉ ra được dòng bằng chứng trong mỗi output.
- Code sửa dùng `getByRole`/`getByLabel`, không dùng `.first()` để né strict mode.

---

## Bài 2 — Junior+: Cấu hình trace/screenshot/video và đọc trace

**Đề bài / Task:**
1. Viết đoạn cấu hình `use` sao cho: local giữ trace khi fail; CI ghi trace ở lần retry đầu; screenshot chỉ khi fail; video giữ khi fail; CI retry 2 lần.
2. Viết một test **cố tình fail** trên trang đăng nhập CRM: kiểm tra heading tên `"Sign in"` (thật ra là `"Login"`).
3. Viết các lệnh để chạy test đó và mở trace. Liệt kê 4 tab trong Trace Viewer em sẽ xem và em mong thấy gì ở mỗi tab.

**Gợi ý / Hint:** `trace: process.env.CI ? ... : ...`; `npx playwright show-trace`; tab Errors, Log, Before/After snapshot, Network.

**Tiêu chí đạt:**
- Config không bị lỗi "on-first-retry với retries 0".
- Test fail ở assertion, không phải lỗi cú pháp.
- Mô tả đúng nội dung mong đợi của ≥ 4 khu vực trong Trace Viewer.

---

## Bài 3 — Middle: Screenshot có che dữ liệu + đính kèm report trong POM

**Đề bài / Task:** Tạo Page Object `NewCustomerPage` cho form `/admin/clients/client` của CRM với:
- method `fillBasicInfo(company, phone)`;
- method `captureForm(testInfo)` chụp **riêng vùng form**, **che** ô Phone và VAT Number, đính kèm vào report bằng `testInfo.attach` (không ghi file cố định).
Viết test dùng POM này (đã đăng nhập bằng `storageState`), tên công ty duy nhất, có `test.step`, lưu khách hàng và **dọn dữ liệu** sau test.

**Gợi ý / Hint:** `locator.screenshot({ mask: [...] })` trả về Buffer; `test.afterEach` để xóa; dùng UI Mode + Pick locator để tìm locator nút xóa trong danh sách khách hàng.

**Tiêu chí đạt:**
- Ảnh đính kèm xuất hiện trong HTML report với tên có ý nghĩa.
- Ô Phone/VAT bị che màu.
- Không có `waitForTimeout`, không có `page.pause()`.
- Có bước cleanup (best-effort) cho dữ liệu đã tạo.

---

## Bài 4 — Middle+: Tích hợp Allure cho test API Book

**Đề bài / Task:**
1. Viết lệnh cài đặt `allure-playwright`, `allure-js-commons` và **Allure 3** CLI; viết cấu hình reporter (list + html + allure).
2. Viết test API cho `GET https://book.anhtester.com/api/book` và `GET /api/category-book` với:
   - epic `Book Store`, feature `Book API`, story `Xem danh sách`, severity `critical`;
   - ít nhất 2 `allure.step`, mỗi step có parameter;
   - đính kèm response JSON (cắt còn tối đa 3 phần tử).
3. Viết lệnh generate & open report bằng Allure 3, và lệnh tương đương bằng Allure 2.

**Gợi ý / Hint:** `allure.step(name, async (ctx) => { await ctx.parameter(...) })`; `ContentType.JSON`; Allure 2 cần `--clean -o`.

**Tiêu chí đạt:**
- Test xuất hiện trong **Behaviors › Book Store › Book API › Xem danh sách**.
- Steps và attachments hiển thị đúng.
- Giải thích được khác biệt `allure-results` vs `allure-report` và Allure 3 vs 2.

---

## Bài 5 — Senior: Pipeline report sạch & an toàn / Clean and secure reporting

**Đề bài / Task:** Thiết kế (bằng code trong tài liệu) cho team một bộ cấu hình đảm bảo:
1. Mỗi lần chạy bắt đầu với `allure-results` sạch, **nhưng vẫn giữ trend/history** của Allure 3.
2. Mật khẩu CRM **không bao giờ** xuất hiện trong trace, video, screenshot, stdout, Allure parameters.
3. Có một **custom fixture** `evidence` giúp test đính kèm JSON vào report mà **tự động che** các trường nhạy cảm (`password`, `token`, `accessToken`, `authorization`).
4. Workflow CI (GitHub Actions) chạy test, generate Allure, upload `playwright-report` và `allure-report` làm artifact 7 ngày, kể cả khi test fail.

**Gợi ý / Hint:** setup project + `setup.use({ trace: 'off' ... })`; `globalSetup` với `rmSync`; `historyPath`; fixture với `test.extend`; `if: ${{ !cancelled() }}`.

**Tiêu chí đạt:**
- Chỉ ra được ≥ 5 nơi secret có thể lọt và cách chặn từng nơi.
- Fixture có hàm redact đệ quy (object lồng nhau, mảng).
- Workflow dùng secrets của CI, không echo secret.

---

# Đáp án / Solutions

## Đáp án Bài 1

| Output | (a) Loại lỗi | (b) Bằng chứng | (c) Nguyên nhân | 
|---|---|---|---|
| A | Locator timeout | `Test timeout of 30000ms exceeded` + Call log chỉ có `waiting for` | Không phần tử nào tên "New Customers"; link thật là **"New Customer"** (số ít). `getByRole` với `name` khớp chuỗi con, nhưng "New Customers" dài hơn "New Customer" nên không khớp. |
| B | Strict mode violation | `strict mode violation ... resolved to 3 elements` | `getByRole('textbox')` quá chung chung. |
| C | Assertion mismatch | `Expected: "Dashboard"` / `Received: "Login"` | Vẫn ở trang đăng nhập → đăng nhập thất bại (sai credentials, biến môi trường rỗng, hoặc chưa bấm Login). |

**(d) Code sửa / Fixes:**

```ts
import { test, expect } from '@playwright/test';

test('sửa lỗi A, B, C / fixed', async ({ page }) => {
  // B: dùng locator theo label — duy nhất
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();

  // C: kiểm tra URL trước để lỗi rõ hơn nếu đăng nhập thất bại
  await expect(page, 'Đăng nhập thất bại — kiểm tra CRM_USER/CRM_PASSWORD').toHaveURL(/\/admin\/?$/);
  await expect(page).toHaveTitle('Dashboard');

  // A: đúng tên link
  await page.goto('/admin/clients');
  await page.getByRole('link', { name: 'New Customer' }).click();
  await expect(page).toHaveURL(/\/admin\/clients\/client/);
});
```

Giải thích:
1. Lỗi B: `getByLabel('Email Address')` — chính là gợi ý `aka` trong output.
2. Lỗi C: thêm assertion URL với custom message → lần sau lỗi tự nói nguyên nhân. Nên kiểm tra `.env` có biến không (không in giá trị!).
3. Lỗi A: đọc kỹ text thật bằng Pick locator trong UI Mode.

---

## Đáp án Bài 2

**1. Cấu hình:**

```ts
// playwright.config.ts (trích)
import { defineConfig } from '@playwright/test';

export default defineConfig({
  retries: process.env.CI ? 2 : 0,
  use: {
    baseURL: 'https://crm.anhtester.com',
    trace: process.env.CI ? 'on-first-retry' : 'retain-on-failure',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
});
```

- Local: `retries = 0` nên dùng `retain-on-failure` (nếu dùng `on-first-retry` sẽ không bao giờ có trace).
- CI: có retries → `on-first-retry` tiết kiệm dung lượng.

**2. Test cố tình fail:**

```ts
// tests/crm/trace-demo.spec.ts
import { test, expect } from '@playwright/test';

test('demo trace: heading sai / wrong heading', async ({ page }) => {
  await page.goto('/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Sign in' })).toBeVisible(); // cố tình sai
});
```

Output Terminal mong đợi (rút gọn):

```text
Error: expect(locator).toBeVisible() failed

Locator:  getByRole('heading', { name: 'Sign in' })
Expected: visible
Received: <element(s) not found>
Timeout:  5000ms
...
attachment #2: trace (application/zip)
test-results\crm-trace-demo-demo-trace-heading-sai-wrong-heading\trace.zip
```

**3. Lệnh:**

```powershell
npx playwright test tests/crm/trace-demo.spec.ts --project=chromium
npx playwright show-trace "test-results\crm-trace-demo-demo-trace-heading-sai-wrong-heading\trace.zip"
# hoặc / or
npx playwright show-report
```

(Tên thư mục chính xác lấy từ dòng `attachment` trên Terminal.)

**Đọc trace:**

| Khu vực | Mong thấy |
|---|---|
| **Errors** | `expect(locator).toBeVisible() failed`, Received `<element(s) not found>`. |
| **Actions** | `goto` xanh, `expect toBeVisible` đỏ, kéo dài ~5 s. |
| **Before/After snapshot** của `expect` | Trang hiển thị heading **"Login"** → biết ngay tên thật. Dùng **Pick locator** click heading → `getByRole('heading', { name: 'Login' })`. |
| **Log** | Nhiều lần `waiting for getByRole('heading', { name: 'Sign in' })` không resolve. |
| **Network** | `GET /admin/authentication` 200 → trang tải bình thường, không phải lỗi server. |
| **Console** | Không có lỗi JS liên quan. |

Kết luận: sửa thành `{ name: 'Login' }`.

---

## Đáp án Bài 3

```ts
// pages/NewCustomerPage.ts
import { type Page, type Locator, type TestInfo, expect } from '@playwright/test';

export class NewCustomerPage {
  readonly company: Locator;
  readonly phone: Locator;
  readonly vat: Locator;
  readonly form: Locator;
  readonly saveButton: Locator;

  constructor(private readonly page: Page) {
    this.company = page.locator('#company');            // label "Company"
    this.phone = page.locator('#phonenumber');          // label "Phone"
    this.vat = page.locator('#vat');                    // label "VAT Number"
    this.form = page.locator('form').filter({ has: this.company });
    this.saveButton = this.form.getByRole('button', { name: 'Save' }).first();
  }

  async goto() {
    await this.page.goto('/admin/clients/client');
    await expect(this.company).toBeVisible();
  }

  async fillBasicInfo(company: string, phone: string) {
    await this.company.fill(company);
    await this.phone.fill(phone);
  }

  async captureForm(testInfo: TestInfo, name = 'new-customer-form') {
    const image = await this.form.screenshot({
      mask: [this.phone, this.vat],
      maskColor: '#FF00FF',
      animations: 'disabled',
    });
    await testInfo.attach(name, { body: image, contentType: 'image/png' });
  }

  async save() {
    await this.saveButton.click();
    await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
  }
}
```

```ts
// tests/crm/new-customer.spec.ts
import { test, expect } from '@playwright/test';
import { NewCustomerPage } from '../../pages/NewCustomerPage';

test.use({ storageState: '.auth/crm-user.json' });

let createdCompany: string | undefined;

test.afterEach(async ({ page }) => {
  if (!createdCompany) return;
  // Best-effort cleanup: tìm khách hàng và xoá qua UI danh sách.
  await page.goto('/admin/clients');
  await page.locator('input[type="search"][aria-controls="clients"]').fill(createdCompany);
  const row = page.locator('#clients').getByRole('row').filter({ hasText: createdCompany });
  await expect(row).toBeVisible();
  await row.hover();                                   // link Delete hiện khi hover dòng
  page.once('dialog', (dialog) => dialog.accept());    // xác nhận "Are you sure?" nếu là native confirm
  await row.getByRole('link', { name: 'Delete' }).click();
  await expect(row).toBeHidden();
  createdCompany = undefined;
});

test('tạo khách hàng và chụp form có che dữ liệu / create customer with masked capture', async ({ page }, testInfo) => {
  const company = `Auto Company ${Date.now()}`;
  const form = new NewCustomerPage(page);

  await test.step('Mở form New Customer', async () => {
    await form.goto();
  });

  await test.step('Điền thông tin cơ bản', async () => {
    await form.fillBasicInfo(company, '0900000000');
    await form.captureForm(testInfo, 'form-truoc-khi-luu (đã che Phone/VAT)');
  });

  await test.step('Lưu khách hàng', async () => {
    await form.save();
    createdCompany = company;
  });
});
```

Giải thích:
1. Locator dùng id đã xác minh (`#company`, `#phonenumber`, `#vat`); có thể thay bằng `getByLabel('Company')`… nếu label gắn đúng `for`.
2. `captureForm` chụp **vùng form** (`locator.screenshot`), `mask` 2 ô, trả Buffer → `testInfo.attach` → có trong HTML report và Allure.
3. `createdCompany` chỉ được gán **sau khi lưu thành công** → `afterEach` chỉ dọn khi thật sự đã tạo.
4. Phần xoá: CRM hiển thị link "Delete" khi hover dòng và hỏi xác nhận; cách hiển thị (native confirm hay modal) cần kiểm tra bằng UI Mode/Trace trước khi tin tưởng — đây là lý do ghi chú "best-effort".
5. Kết quả mong đợi: HTML report → test → Attachments → ảnh form, 2 ô bị phủ hồng; khách hàng không còn trong danh sách sau test.

---

## Đáp án Bài 4

**1. Cài đặt & cấu hình:**

```powershell
npm i -D allure-playwright allure-js-commons allure
```

```ts
// playwright.config.ts (trích)
reporter: [
  ['list'],
  ['html', { open: 'never' }],
  ['allure-playwright', { resultsDir: 'allure-results', suiteTitle: true }],
],
```

**2. Test:**

```ts
// tests/book/book-api.allure.spec.ts
import { test, expect } from '@playwright/test';
import * as allure from 'allure-js-commons';
import { ContentType } from 'allure-js-commons';

const BASE = 'https://book.anhtester.com';

test.describe('Book API — danh sách', () => {
  test.beforeEach(async () => {
    await allure.epic('Book Store');
    await allure.feature('Book API');
    await allure.story('Xem danh sách');
    await allure.severity(allure.Severity.CRITICAL);
    await allure.layer('api');
  });

  test('GET /api/book trả về danh sách / returns a list', async ({ request }) => {
    const body = await allure.step('Gọi GET /api/book', async (ctx) => {
      await ctx.parameter('limit', '5');
      await ctx.parameter('page', '1');
      const res = await request.get(`${BASE}/api/book`, { params: { limit: 5, page: 1 } });
      expect(res.status()).toBe(200);
      return res.json();
    });

    await allure.step('Kiểm tra cấu trúc dữ liệu', async (ctx) => {
      await ctx.parameter('field', 'list');
      expect(Array.isArray(body.list)).toBe(true);
      expect(body.list.length).toBeLessThanOrEqual(5);
    });

    await allure.attachment(
      'book-list (3 phần tử đầu)',
      JSON.stringify(body.list.slice(0, 3), null, 2),
      ContentType.JSON,
    );
  });

  test('GET /api/category-book trả về 200 / returns 200', async ({ request }) => {
    const data = await allure.step('Gọi GET /api/category-book', async (ctx) => {
      await ctx.parameter('auth', 'none');
      const res = await request.get(`${BASE}/api/category-book`);
      expect(res.ok()).toBeTruthy();
      return res.json();
    });

    await allure.step('Đính kèm dữ liệu', async (ctx) => {
      await ctx.parameter('max items', '3');
      const items = Array.isArray(data) ? data : (data.list ?? data.data ?? []);
      await allure.attachment('categories', JSON.stringify(items.slice(0, 3), null, 2), ContentType.JSON);
    });
  });
});
```

Giải thích:
1. Nhãn đặt trong `beforeEach` → áp dụng cho mọi test trong describe, không lặp code.
2. `allure.step` trả về giá trị → dùng ở step sau.
3. `ctx.parameter` → tham số của từng step.
4. Category: vì shape response chưa được xác minh trong bài, code xử lý cả mảng trực tiếp và object `{ list }` / `{ data }` — trong project thật hãy gọi API xem shape rồi viết assertion chặt hơn.
5. `slice(0, 3)` → attachment gọn, report nhẹ.

**3. Lệnh generate/open:**

```powershell
# Dọn kết quả cũ trước / clean first
Remove-Item -Recurse -Force allure-results, allure-report -ErrorAction SilentlyContinue
npx playwright test tests/book

# Allure 3 (Node, không cần Java)
npx allure generate ./allure-results
npx allure open ./allure-report

# Allure 2 (Java 8+; cài allure-commandline thay vì allure — không cài cả hai)
npx allure generate ./allure-results --clean -o ./allure-report
npx allure open ./allure-report
# hoặc xem nhanh / quick look
npx allure serve ./allure-results
```

**Khác biệt cần giải thích:**
- `allure-results` = JSON thô do adapter ghi khi test chạy; `allure-report` = website do CLI sinh ra.
- Allure 3: Node/TypeScript, `npm i -D allure`, config `allurerc.mjs`, có `allure run`. Allure 2: Java, `allure-commandline`, `--clean`, `serve`, cấu hình bằng file trong `allure-results`.

---

## Đáp án Bài 5

**(1) Dọn kết quả nhưng giữ history (Allure 3):**

```ts
// global-setup.ts
import { rmSync } from 'node:fs';

export default function globalSetup() {
  for (const dir of ['allure-results', 'allure-report']) {
    rmSync(dir, { recursive: true, force: true });
  }
  // KHÔNG xoá ./allure-history.jsonl → giữ trend
}
```

```js
// allurerc.mjs
import { defineConfig } from 'allure';

export default defineConfig({
  name: 'CRM & Book — CI',
  output: './allure-report',
  historyPath: './allure-history.jsonl',
});
```

Trên CI, `allure-history.jsonl` phải được **lưu giữa các lần chạy** (cache/artifact của lần trước hoặc nhánh `gh-pages`) — nếu không, mỗi job là máy mới và không có trend.

**(2) Chặn secret — bảng nơi lọt và cách chặn:**

| Nơi lọt | Cách chặn |
|---|---|
| Trace (Call/Network) của bước login | Setup project với `trace/video/screenshot: 'off'`, các test dùng `storageState` |
| Screenshot/video | `mask` các ô nhạy cảm; video chỉ `retain-on-failure` |
| stdout (`console.log`) | Không log secret; review code |
| Allure `parameter`, `environmentInfo`, attachment | Fixture `evidence` tự redact; không truyền secret vào parameter |
| File `.auth/*.json`, `.env` | `.gitignore`, không upload làm artifact |
| Report public | Hosting có xác thực, `retention-days` ngắn |

```ts
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';

setup.use({ trace: 'off', video: 'off', screenshot: 'off' });

setup('CRM login', async ({ page }) => {
  const user = process.env.CRM_USER;
  const pass = process.env.CRM_PASSWORD;
  if (!user || !pass) throw new Error('Thiếu CRM_USER/CRM_PASSWORD (giá trị không được in ra)');
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(user);
  await page.getByLabel('Password').fill(pass);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle('Dashboard');
  await page.context().storageState({ path: '.auth/crm-user.json' });
});
```

**(3) Fixture `evidence` tự che dữ liệu nhạy cảm:**

```ts
// fixtures/evidence.ts
import { test as base } from '@playwright/test';

const SENSITIVE = /^(password|pass|token|accesstoken|refreshtoken|authorization|cookie|secret)$/i;

export function redact(value: unknown): unknown {
  if (Array.isArray(value)) return value.map(redact);
  if (value !== null && typeof value === 'object') {
    return Object.fromEntries(
      Object.entries(value as Record<string, unknown>).map(([k, v]) =>
        SENSITIVE.test(k) ? [k, '***REDACTED***'] : [k, redact(v)],
      ),
    );
  }
  return value;
}

type Evidence = { json: (name: string, data: unknown) => Promise<void> };

export const test = base.extend<{ evidence: Evidence }>({
  evidence: async ({}, use, testInfo) => {
    await use({
      json: async (name, data) => {
        await testInfo.attach(name, {
          body: JSON.stringify(redact(data), null, 2),
          contentType: 'application/json',
        });
      },
    });
  },
});
export { expect } from '@playwright/test';
```

Sử dụng / Usage:

```ts
// tests/book/login-evidence.spec.ts
import { test, expect } from '../../fixtures/evidence';

test('Book login — đính kèm response đã che / redacted evidence', async ({ request, evidence }) => {
  const email = `auto.${Date.now()}@example.com`;
  const password = `P@ss${Date.now()}`;

  const reg = await request.post('https://book.anhtester.com/api/register', {
    data: { name: 'Auto User', email, password },
  });
  expect(reg.status()).toBe(201);

  const login = await request.post('https://book.anhtester.com/api/login', { data: { email, password } });
  expect(login.status()).toBe(200);
  await evidence.json('login-response', await login.json()); // token → ***REDACTED***

  // Dọn dữ liệu: xoá user vừa tạo qua API /api/user (cần quyền phù hợp) — xác minh endpoint trước khi dùng
});
```

Giải thích:
1. `redact` đệ quy qua object và mảng, thay giá trị của key nhạy cảm.
2. Vì `testInfo.attach` được allure-playwright chuyển tiếp, attachment đã che xuất hiện ở **cả** HTML report và Allure.
3. Tài khoản test sinh ngẫu nhiên → mật khẩu này không phải secret thật, nhưng vẫn không log ra.
4. Nếu body đăng ký yêu cầu thêm trường, kiểm tra Swagger `/swagger` trước.

**(4) GitHub Actions:**

```yaml
# .github/workflows/e2e.yml
name: e2e
on: [push, workflow_dispatch]
jobs:
  test:
    runs-on: ubuntu-latest
    env:
      CI: 'true'
      CRM_URL: https://crm.anhtester.com
      CRM_USER: ${{ secrets.CRM_USER }}
      CRM_PASSWORD: ${{ secrets.CRM_PASSWORD }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test
      - name: Allure generate
        if: ${{ !cancelled() }}
        run: npx allure generate ./allure-results
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: allure-report
          path: allure-report/
          retention-days: 7
```

Giải thích:
1. Secrets lấy từ `secrets.*` — GitHub tự che (`***`) nếu lỡ in ra log, nhưng **không** che trong file trace/report → vẫn phải làm (2).
2. `if: ${{ !cancelled() }}` → vẫn generate và upload khi test fail (lúc cần report nhất).
3. Không upload `.auth/` hay `test-results/` công khai; `retention-days: 7`.
4. Muốn trend: thêm bước tải/lưu `allure-history.jsonl` giữa các lần chạy (cache hoặc artifact của run trước).
