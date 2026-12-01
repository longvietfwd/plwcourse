# Bài 10 (Phần B) — Bài tập / Practice

← [Quay lại bài giảng / Back to lesson](./README.md)

## 5. Thực hành / Practice

> Quy ước chung / Conventions:
> - Page Object dùng lại từ [README mục 0](./README.md#0-chuẩn-bị-cấu-trúc-thư-mục-và-page-object-dùng-trong-bài--setup-folder-layout-and-page-objects): `LoginPage`, `DashboardPage`, `CustomersPage`, `CustomerFormPage`.
> - `playwright.config.ts` có `use.baseURL = 'https://crm.anhtester.com'`.
> - Thông tin đăng nhập **chỉ** qua `process.env.CRM_USER` / `process.env.CRM_PASSWORD`.
> - Site là demo dùng chung: dữ liệu tạo ra phải **duy nhất** và **được xoá**.

| # | Cấp độ / Level | Chủ đề / Topic |
|---|---|---|
| 1 | Junior | Fixture giá trị + Page Object fixture `loginPage` |
| 2 | Junior+ | Setup/teardown với `use`: fixture `guestPage` |
| 3 | Middle | Fixture Chaining: `loginPage → loggedInPage → dashboardPage` |
| 4 | Middle+ | Worker scope + fixture `customer` tạo/xoá dữ liệu CRM |
| 5 | Senior | `mergeTests` + `mergeExpects` + `auto` + `option` thành một framework nhỏ |

---

### Bài 1 — Junior: Fixture đầu tiên / Your first fixtures

**Đề bài / Task.** Tạo file `fixtures/ex1.fixtures.ts` có 2 fixture:
1. `wrongPassword: string` — trả về một mật khẩu sai, duy nhất, dạng `wrong-<timestamp>`.
2. `loginPage: LoginPage` — tạo `LoginPage` từ `page`.

Viết test `tests/ex1.spec.ts`: mở trang login, đăng nhập với `CRM_USER` + `wrongPassword`, kiểm tra **vẫn ở** trang `/admin/authentication` và heading "Login" vẫn hiển thị.

**Gợi ý / Hint.** `base.extend<{ wrongPassword: string; loginPage: LoginPage }>`; fixture không phụ thuộc gì viết `async ({}, use)`. Nhớ import `test` từ file fixture.

**Tiêu chí đạt / Acceptance criteria.**
- [ ] Không có `new LoginPage(...)` trong file test.
- [ ] Không có `waitForTimeout`; dùng web-first assertion.
- [ ] Có kiểu TypeScript cho cả hai fixture (gợi ý tự động hoạt động).
- [ ] Test pass.

---

### Bài 2 — Junior+: Setup và dọn dẹp với `use` / Setup & teardown

**Đề bài / Task.** Tạo fixture `guestPage: Page` — một trang thuộc **context mới, chưa đăng nhập**, có `baseURL` CRM. Fixture phải:
- In `[guestPage] open` khi setup, `[guestPage] closed` khi teardown.
- **Luôn** đóng context, kể cả khi test fail.

Viết 2 test:
1. `guestPage` vào `/admin/clients` → bị chuyển về trang có heading "Login".
2. Một test cố ý fail (`test.fail()` đánh dấu là "mong đợi fail") để chứng minh teardown vẫn chạy.

**Gợi ý / Hint.** Dùng fixture có sẵn `browser`. Teardown là code sau `await use(...)`. `test.fail()` ở đầu test → test fail được tính là "đúng mong đợi".

**Tiêu chí đạt / Acceptance criteria.**
- [ ] Log hiển thị đúng thứ tự `open` → (test) → `closed` cho **cả hai** test.
- [ ] Không gọi `close()` trong test.
- [ ] Không quên `await` trước `use`.

---

### Bài 3 — Middle: Fixture Chaining

**Đề bài / Task.** Tạo `fixtures/ex3.fixtures.ts` với chuỗi:

```text
page → loginPage → loggedInPage → dashboardPage
```

- `loggedInPage` đăng nhập bằng `loginPage` và xác nhận title chứa "Dashboard" trước khi `use`.
- `dashboardPage` tạo `DashboardPage` từ `loggedInPage`.

Viết test dạng **data-driven**: với mỗi menu `Customers → /admin/clients`, `Support → /admin/tickets`, dùng `dashboardPage.openMenu(...)` rồi kiểm tra URL.

**Gợi ý / Hint.** Lặp `for (const item of menus) test(...)` bên ngoài; tham số fixture `({ dashboardPage, loggedInPage })`. Trong cùng một test, `loggedInPage` và page bên trong `dashboardPage` là **một**.

**Tiêu chí đạt / Acceptance criteria.**
- [ ] Logic đăng nhập chỉ xuất hiện **1 lần** trong toàn bộ code.
- [ ] Test không xin `loginPage` mà vẫn được đăng nhập (nhờ chaining).
- [ ] Tên test rõ ràng, sinh ra 2 test.

---

### Bài 4 — Middle+: Worker scope + fixture dữ liệu `customer`

**Đề bài / Task.**
1. Tạo worker fixture `workerStorageState` đăng nhập CRM **một lần mỗi worker** và ghi đè option `storageState`.
2. Tạo test fixture `customer: { id: string; company: string }`:
   - Setup: tạo khách hàng tên duy nhất `PW Ex4 <timestamp>-<random>` với City = "Hue".
   - Teardown: xoá khách hàng **chỉ khi nó còn tồn tại** (idempotent) và kiểm chứng đã xoá.
   - `timeout` riêng 60 giây.
3. Viết 2 test:
   - "Khách hàng hiển thị trong danh sách" (tìm kiếm → thấy dòng).
   - "Test tự xoá khách hàng" — test tự xoá bằng `customersPage.deleteCustomer`, teardown **không được lỗi**.

**Gợi ý / Hint.** Xem README mục 6.3 và 7.3. Kiểm tra tồn tại: `goto` + `search` + `row(company).count()`. Khi chạy với `--workers=1`, log trong worker fixture chỉ in **một** lần.

**Tiêu chí đạt / Acceptance criteria.**
- [ ] Đăng nhập UI chạy 1 lần / worker (chứng minh bằng log).
- [ ] Cả 2 test pass; không để lại khách hàng `PW Ex4` nào trên hệ thống.
- [ ] Worker fixture không phụ thuộc fixture test (`page`...).

---

### Bài 5 — Senior: Framework fixture nhỏ với `mergeTests` / `mergeExpects`

**Đề bài / Task.** Xây dựng:

| File | Nội dung |
|---|---|
| `fixtures/crm.fixtures.ts` | option `crmUser`, `crmPassword` (`{ option: true }`, mặc định từ env); `loginPage`, `loggedInPage`, `customersPage`, `customer`; `expect` mở rộng với `toHaveCustomerRow(company)` |
| `fixtures/api.fixtures.ts` | **worker** fixture `bookApi` (APIRequestContext tới `https://book.anhtester.com`, `dispose` khi worker tắt); `expect` mở rộng với `toHaveStatusCode(code)` |
| `fixtures/diagnostics.fixtures.ts` | `auto` fixture `consoleErrors` gom lỗi console của `page` và đính kèm vào report nếu có |
| `fixtures/index.ts` | `mergeTests` 3 bộ + `mergeExpects` 2 bộ expect |

Viết `tests/ex5.spec.ts` với 2 test:
1. API: `POST /api/status { code: 418 }` → `toHaveStatusCode(418)`; `GET /api/book?limit=3` → status 200 và `list` có tối đa 3 phần tử.
2. Cross-system: dùng `customer` + `customersPage` + `bookApi` trong **một** test; kiểm tra bằng **cả hai** custom matcher.

**Gợi ý / Hint.** Worker fixture khai báo ở generic thứ 2; fixture `playwright` là worker-scoped nên dùng được. `mergeExpects` nhận các `expect` đã `.extend`. Matcher async → `await expect(...)`.

**Tiêu chí đạt / Acceptance criteria.**
- [ ] Test chỉ import từ `../fixtures/index` (một điểm vào).
- [ ] Không trùng tên fixture giữa các bộ.
- [ ] `bookApi` được tạo tối đa 1 lần / worker.
- [ ] Custom matcher có message lỗi rõ ràng, hỗ trợ `.not`.
- [ ] Đổi user bằng `use: { crmUser: ... }` trong config mà không sửa code fixture.

---

## Đáp án / Solutions

> Thầy khuyên em tự làm trước, rồi mới xem đáp án. *Try first, then compare.*

### Đáp án Bài 1 — Junior

```ts
// fixtures/ex1.fixtures.ts
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

type Ex1Fixtures = {
  wrongPassword: string;
  loginPage: LoginPage;
};

export const test = base.extend<Ex1Fixtures>({
  wrongPassword: async ({}, use) => {
    await use(`wrong-${Date.now()}`);
  },
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
});
export { expect } from '@playwright/test';
```

```ts
// tests/ex1.spec.ts
import { test, expect } from '../fixtures/ex1.fixtures';

test('sai mật khẩu -> vẫn ở trang login', async ({ loginPage, wrongPassword, page }) => {
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, wrongPassword);

  await expect(page).toHaveURL(/\/admin\/authentication/);
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
});
```

**Giải thích / Explanation.**
1. `type Ex1Fixtures` cho TypeScript biết hai fixture mới → gõ `({ log` sẽ được gợi ý `loginPage`.
2. `wrongPassword` không cần fixture nào → `({}, use)`; giá trị duy nhất nhờ `Date.now()`.
3. `loginPage` xin `page` → Page Object dùng **cùng** page với test.
4. Test import `test`/`expect` từ file fixture; xin 3 fixture; assertion web-first tự chờ.

**Kết quả mong đợi / Expected:** `1 passed`.

---

### Đáp án Bài 2 — Junior+

```ts
// fixtures/ex2.fixtures.ts
import { test as base, type Page } from '@playwright/test';

export const test = base.extend<{ guestPage: Page }>({
  guestPage: async ({ browser }, use) => {
    const context = await browser.newContext({ baseURL: 'https://crm.anhtester.com' });
    const page = await context.newPage();
    console.log('[guestPage] open');

    await use(page);

    await context.close();
    console.log('[guestPage] closed');
  },
});
export { expect } from '@playwright/test';
```

```ts
// tests/ex2.spec.ts
import { test, expect } from '../fixtures/ex2.fixtures';

test('khách chưa đăng nhập bị chuyển về Login', async ({ guestPage }) => {
  await guestPage.goto('/admin/clients');
  await expect(guestPage.getByRole('heading', { name: 'Login' })).toBeVisible();
});

test('teardown vẫn chạy khi test fail', async ({ guestPage }) => {
  test.fail();                                   // mong đợi test này fail
  await guestPage.goto('/admin/authentication');
  await expect(guestPage.getByRole('heading', { name: 'Không tồn tại' })).toBeVisible({ timeout: 2_000 });
});
```

**Giải thích.**
1. `browser` (worker-scoped) dùng để tạo context **riêng** — trống cookie → "khách".
2. Truyền `baseURL` rõ ràng cho context tự tạo.
3. `await use(page)` "đứng chờ" test xong; code sau đó là teardown, **luôn** chạy.
4. Test 2 dùng `test.fail()`: assertion fail → Playwright tính là *expected failure* (pass về mặt báo cáo). Log vẫn in `closed`.

**Kết quả / Output:**

```text
[guestPage] open
[guestPage] closed
  ✓  1 › khách chưa đăng nhập bị chuyển về Login
[guestPage] open
[guestPage] closed
  ✓  2 › teardown vẫn chạy khi test fail
  2 passed
```

---

### Đáp án Bài 3 — Middle

```ts
// fixtures/ex3.fixtures.ts
import { test as base, expect, type Page } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { DashboardPage } from '../pages/DashboardPage';

type Ex3Fixtures = {
  loginPage: LoginPage;
  loggedInPage: Page;
  dashboardPage: DashboardPage;
};

export const test = base.extend<Ex3Fixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },

  loggedInPage: async ({ loginPage, page }, use) => {
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
    await use(page);
  },

  dashboardPage: async ({ loggedInPage }, use) => {
    await use(new DashboardPage(loggedInPage));
  },
});
export { expect };
```

```ts
// tests/ex3.spec.ts
import { test, expect } from '../fixtures/ex3.fixtures';

const menus = [
  { name: 'Customers', url: /\/admin\/clients/ },
  { name: 'Support', url: /\/admin\/tickets/ },
] as const;

for (const item of menus) {
  test(`menu ${item.name} mở đúng trang`, async ({ dashboardPage, loggedInPage }) => {
    await dashboardPage.openMenu(item.name);
    await expect(loggedInPage).toHaveURL(item.url);
  });
}
```

**Giải thích.**
1. Chuỗi phụ thuộc: test xin `dashboardPage` → cần `loggedInPage` → cần `loginPage` + `page`. Playwright tự setup theo thứ tự `page → loginPage → loggedInPage → dashboardPage`.
2. Đăng nhập chỉ viết **1 lần** trong `loggedInPage`.
3. `as const` giúp `item.name` có kiểu literal `'Customers' | 'Support'` — khớp tham số `openMenu`.
4. Vòng `for` sinh 2 test có tên khác nhau.

**Kết quả:** `2 passed` (`menu Customers mở đúng trang`, `menu Support mở đúng trang`).

---

### Đáp án Bài 4 — Middle+

```ts
// fixtures/ex4.fixtures.ts
import { test as base, expect } from '@playwright/test';
import fs from 'node:fs';
import path from 'node:path';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';
import { CustomerFormPage } from '../pages/CustomerFormPage';

type Customer = { id: string; company: string };

type TestFixtures = {
  customersPage: CustomersPage;
  customer: Customer;
};
type WorkerFixtures = {
  workerStorageState: string;
};

export const test = base.extend<TestFixtures, WorkerFixtures>({
  // 1) Ghi đè option storageState bằng file của worker
  storageState: ({ workerStorageState }, use) => use(workerStorageState),

  // 2) Đăng nhập 1 lần / worker
  workerStorageState: [async ({ browser }, use, workerInfo) => {
    const fileName = path.resolve(workerInfo.project.outputDir, `.auth/ex4-${workerInfo.parallelIndex}.json`);
    if (!fs.existsSync(fileName)) {
      console.log(`[auth] worker ${workerInfo.parallelIndex}: logging in via UI`);
      const page = await browser.newPage({ storageState: undefined, baseURL: 'https://crm.anhtester.com' });
      const loginPage = new LoginPage(page);
      await loginPage.goto();
      await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
      await expect(page).toHaveTitle(/Dashboard/);
      await page.context().storageState({ path: fileName });
      await page.close();
    }
    await use(fileName);
  }, { scope: 'worker' }],

  customersPage: async ({ page }, use) => {
    await use(new CustomersPage(page));
  },

  // 3) Dữ liệu tạm: tạo -> giao -> xoá (idempotent)
  customer: [async ({ page, customersPage }, use) => {
    const company = `PW Ex4 ${Date.now()}-${Math.floor(Math.random() * 1000)}`;
    const form = new CustomerFormPage(page);
    await form.goto();
    await form.create({ company, city: 'Hue' });
    await expect(page).toHaveURL(/\/admin\/clients\/client\/\d+/);
    const id = page.url().match(/\/client\/(\d+)/)![1];

    await use({ id, company });

    await customersPage.goto();
    await customersPage.search(company);
    // Chờ bảng lọc xong: hoặc thấy dòng, hoặc bảng không còn dòng đó
    const stillExists = await customersPage.row(company)
      .waitFor({ state: 'visible', timeout: 5_000 })
      .then(() => true, () => false);
    if (stillExists) {
      await customersPage.deleteCustomer(company);
    }
    await expect(customersPage.row(company)).toHaveCount(0);
  }, { timeout: 60_000 }],
});
export { expect };
```

```ts
// tests/ex4.spec.ts
import { test, expect } from '../fixtures/ex4.fixtures';

test('khách hàng hiển thị trong danh sách', async ({ customersPage, customer }) => {
  await customersPage.goto();
  await customersPage.search(customer.company);
  await expect(customersPage.row(customer.company)).toBeVisible();
});

test('test tự xoá khách hàng, teardown không lỗi', async ({ customersPage, customer }) => {
  await customersPage.deleteCustomer(customer.company);
  await expect(customersPage.row(customer.company)).toHaveCount(0);
});
```

**Giải thích.**
1. `base.extend<TestFixtures, WorkerFixtures>` — generic thứ 2 cho worker fixture.
2. `storageState` (option có sẵn) bị ghi đè → **mọi** context test trong worker đã đăng nhập; vì vậy `page` mặc định dùng được luôn, không cần `loggedInPage`.
3. `workerStorageState` chỉ phụ thuộc `browser` (worker) — hợp lệ. Log `[auth]` in đúng 1 lần / worker (nếu file chưa có).
4. `customer` tên duy nhất (timestamp + random, an toàn khi chạy song song).
5. Teardown **idempotent**: chờ tối đa 5 giây xem dòng còn không (`waitFor(...).then(ok, fail)` biến kết quả thành boolean, không ném lỗi); chỉ xoá khi còn; cuối cùng kiểm chứng `toHaveCount(0)`.
6. `{ timeout: 60_000 }` vì tạo + xoá qua UI chậm.

**Kết quả / Output** (`--workers=1`):

```text
[auth] worker 0: logging in via UI
  ✓  1 › khách hàng hiển thị trong danh sách
  ✓  2 › test tự xoá khách hàng, teardown không lỗi
  2 passed
```

> Lưu ý: luồng xoá (link "Delete" + confirm) cần xác minh DOM thực tế như README mục 0 đã nhắc.

---

### Đáp án Bài 5 — Senior

```ts
// fixtures/crm.fixtures.ts
import { test as base, expect as baseExpect, type Page, type Locator } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';
import { CustomerFormPage } from '../pages/CustomerFormPage';

export type Customer = { id: string; company: string };

type CrmOptions = { crmUser: string; crmPassword: string };
type CrmFixtures = {
  loginPage: LoginPage;
  loggedInPage: Page;
  customersPage: CustomersPage;
  customer: Customer;
};

export const test = base.extend<CrmOptions & CrmFixtures>({
  crmUser: [process.env.CRM_USER ?? '', { option: true }],
  crmPassword: [process.env.CRM_PASSWORD ?? '', { option: true }],

  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },

  loggedInPage: async ({ loginPage, page, crmUser, crmPassword }, use) => {
    if (!crmUser || !crmPassword) throw new Error('Thiếu CRM_USER / CRM_PASSWORD (missing credentials)');
    await loginPage.goto();
    await loginPage.login(crmUser, crmPassword);
    await baseExpect(page).toHaveTitle(/Dashboard/);
    await use(page);
  },

  customersPage: async ({ loggedInPage }, use) => {
    await use(new CustomersPage(loggedInPage));
  },

  customer: [async ({ loggedInPage, customersPage }, use) => {
    const company = `PW Ex5 ${Date.now()}-${Math.floor(Math.random() * 1000)}`;
    const form = new CustomerFormPage(loggedInPage);
    await form.goto();
    await form.create({ company });
    await baseExpect(loggedInPage).toHaveURL(/\/admin\/clients\/client\/\d+/);
    const id = loggedInPage.url().match(/\/client\/(\d+)/)![1];

    await use({ id, company });

    await customersPage.deleteCustomer(company);
    await baseExpect(customersPage.row(company)).toHaveCount(0);
  }, { timeout: 60_000 }],
});

export const expect = baseExpect.extend({
  async toHaveCustomerRow(table: Locator, company: string, options?: { timeout?: number }) {
    let pass: boolean;
    try {
      await baseExpect(table.getByRole('row').filter({ hasText: company })).toHaveCount(1, options);
      pass = true;
    } catch {
      pass = false;
    }
    return {
      pass,
      name: 'toHaveCustomerRow',
      message: () => `Expected customers table ${pass ? 'NOT ' : ''}to contain exactly one row for "${company}"`,
    };
  },
});
```

```ts
// fixtures/api.fixtures.ts
import { test as base, expect as baseExpect, type APIRequestContext, type APIResponse } from '@playwright/test';

export const test = base.extend<{}, { bookApi: APIRequestContext }>({
  bookApi: [async ({ playwright }, use) => {
    const ctx = await playwright.request.newContext({
      baseURL: 'https://book.anhtester.com',
      extraHTTPHeaders: { Accept: 'application/json' },
    });
    await use(ctx);
    await ctx.dispose();
  }, { scope: 'worker' }],
});

export const expect = baseExpect.extend({
  toHaveStatusCode(response: APIResponse, expected: number) {
    const actual = response.status();
    const pass = actual === expected;
    return {
      pass,
      name: 'toHaveStatusCode',
      expected,
      actual,
      message: () => pass
        ? `Expected ${response.url()} NOT to return ${expected}`
        : `Expected ${response.url()} to return ${expected}, but got ${actual}`,
    };
  },
});
```

```ts
// fixtures/diagnostics.fixtures.ts
import { test as base } from '@playwright/test';

export const test = base.extend<{ consoleErrors: string[] }>({
  consoleErrors: [async ({ page }, use, testInfo) => {
    const errors: string[] = [];
    page.on('console', (msg) => {
      if (msg.type() === 'error') errors.push(msg.text());
    });
    await use(errors);
    if (errors.length > 0) {
      await testInfo.attach('console-errors.txt', {
        body: errors.join('\n'),
        contentType: 'text/plain',
      });
    }
  }, { auto: true }],
});
```

```ts
// fixtures/index.ts
import { mergeTests, mergeExpects } from '@playwright/test';
import { test as crmTest, expect as crmExpect } from './crm.fixtures';
import { test as apiTest, expect as apiExpect } from './api.fixtures';
import { test as diagnosticsTest } from './diagnostics.fixtures';

export const test = mergeTests(crmTest, apiTest, diagnosticsTest);
export const expect = mergeExpects(crmExpect, apiExpect);
export type { Customer } from './crm.fixtures';
```

```ts
// tests/ex5.spec.ts
import { test, expect } from '../fixtures/index';

test('API Book: status và danh sách sách', async ({ bookApi }) => {
  const teapot = await bookApi.post('/api/status', { data: { code: 418 } });
  expect(teapot).toHaveStatusCode(418);

  const res = await bookApi.get('/api/book', { params: { limit: 3 } });
  expect(res).toHaveStatusCode(200);
  const body = await res.json();
  expect(Array.isArray(body.list)).toBe(true);
  expect(body.list.length).toBeLessThanOrEqual(3);
});

test('cross-system: khách hàng CRM + Book API', async ({ customer, customersPage, bookApi }) => {
  const res = await bookApi.get('/api/category-book');
  expect(res).toHaveStatusCode(200);
  expect(res).not.toHaveStatusCode(500);

  await customersPage.goto();
  await customersPage.search(customer.company);
  await expect(customersPage.table).toHaveCustomerRow(customer.company);
});
```

Ghi đè option trong config (không sửa code fixture):

```ts
// playwright.config.ts (trích)
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: { baseURL: 'https://crm.anhtester.com' },
  projects: [
    { name: 'admin', use: { crmUser: process.env.CRM_USER, crmPassword: process.env.CRM_PASSWORD } },
    // { name: 'staff', use: { crmUser: process.env.CRM_STAFF_USER, crmPassword: process.env.CRM_STAFF_PASSWORD } },
  ],
});
```

> Để `defineConfig` hiểu các option tuỳ chỉnh có kiểu, có thể viết `defineConfig<CrmOptions>({...})` sau khi export kiểu `CrmOptions` từ `crm.fixtures.ts`.

**Giải thích.**
1. **Option fixture** `crmUser`/`crmPassword` (`{ option: true }`) có mặc định từ env, ghi đè theo project → đổi user không cần sửa fixture. `loggedInPage` xin chúng như fixture thường (chaining).
2. Trong `crm.fixtures.ts` thầy import `expect as baseExpect` để tên `expect` dành cho bản mở rộng; mọi fixture dùng `baseExpect`.
3. `toHaveCustomerRow` là matcher **async** (gọi assertion có auto-wait bên trong) → test phải `await`. Trả `pass` thô; `.not` do Playwright đảo.
4. `bookApi` là **worker** fixture (generic 2, `scope: 'worker'`), phụ thuộc `playwright` (worker) → 1 context API / worker, `dispose` khi worker tắt. Phù hợp vì chỉ gọi API **công khai, không trạng thái**.
5. `consoleErrors` là `auto` → chạy cho mọi test, kể cả test API. *Lưu ý tinh tế:* vì nó phụ thuộc `page`, test API thuần cũng sẽ phải tạo `page`. Bản tối ưu hơn: chỉ bật `auto` cho dự án UI, hoặc bỏ `auto` và để test UI tự xin.
6. `mergeTests(crmTest, apiTest, diagnosticsTest)` + `mergeExpects(crmExpect, apiExpect)` → một điểm vào; tên fixture không trùng nhau.
7. `toHaveStatusCode` đồng bộ → không cần `await`; vẫn hỗ trợ `.not` (`not.toHaveStatusCode(500)`).

**Kết quả / Output:**

```text
  ✓  1 [admin] › tests/ex5.spec.ts › API Book: status và danh sách sách
  ✓  2 [admin] › tests/ex5.spec.ts › cross-system: khách hàng CRM + Book API
  2 passed
```

---

← [Quay lại bài giảng / Back to lesson](./README.md) · [Phỏng vấn / Interview →](./phong-van.md)
