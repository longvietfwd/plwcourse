# Bài 10 (Phần B) — Fixture riêng, vòng đời, Fixture Chaining và mergeTests
# Lesson 10 (Part B) — Custom fixtures, lifecycle, fixture chaining and mergeTests

> Phần A đã dạy em cách gói các thao tác của một trang vào **Page Object**. Phần B trả lời câu hỏi tiếp theo:
> *"Ai tạo Page Object, ai đăng nhập, ai tạo dữ liệu, ai dọn dẹp — mà test vẫn ngắn gọn?"* Câu trả lời là **Fixture**.
>
> *Part A taught you to wrap page actions into Page Objects. Part B answers: who creates them, who logs in, who creates and cleans up data — while keeping tests short? Answer: fixtures.*

## Mục lục / Table of contents

- [0. Chuẩn bị: cấu trúc thư mục và Page Object dùng trong bài / Setup: folder layout and Page Objects](#0-chuẩn-bị-cấu-trúc-thư-mục-và-page-object-dùng-trong-bài--setup-folder-layout-and-page-objects)
- [1. Fixture là gì và vì sao test viết `({ page })` / What a fixture is and why tests use `({ page })`](#1-fixture-là-gì-và-vì-sao-test-viết--page---what-a-fixture-is-and-why-tests-use--page-)
- [2. Các Fixture có sẵn: page, context, browser, browserName, request / Built-in fixtures](#2-các-fixture-có-sẵn-page-context-browser-browsername-request--built-in-fixtures)
- [3. Tạo Fixture riêng với `test.extend` / Creating custom fixtures with `test.extend`](#3-tạo-fixture-riêng-với-testextend--creating-custom-fixtures-with-testextend)
- [4. Chuẩn bị và dọn dẹp trong Fixture với `use` / Setup and teardown with `use`](#4-chuẩn-bị-và-dọn-dẹp-trong-fixture-với-use--setup-and-teardown-with-use)
- [5. Đưa Page Object vào Fixture / Page Objects as fixtures](#5-đưa-page-object-vào-fixture--page-objects-as-fixtures)
- [6. Vòng đời Fixture — phạm vi test và worker / Fixture lifecycle — test and worker scope](#6-vòng-đời-fixture--phạm-vi-test-và-worker--fixture-lifecycle--test-and-worker-scope)
- [7. Fixture Chaining — Fixture dùng Fixture khác / Fixture chaining](#7-fixture-chaining--fixture-dùng-fixture-khác--fixture-chaining)
- [8. Gộp nhiều bộ Fixture với `mergeTests` và `mergeExpects` / Merging fixtures and expects](#8-gộp-nhiều-bộ-fixture-với-mergetests-và-mergeexpects--merging-fixtures-and-expects)
- [9. Tổng kết / Summary](#9-tổng-kết--summary)
- [Bài tập và phỏng vấn / Practice and interview](#bài-tập-và-phỏng-vấn--practice-and-interview)

---

## 0. Chuẩn bị: cấu trúc thư mục và Page Object dùng trong bài / Setup: folder layout and Page Objects

Trong bài này, thầy giả sử dự án có cấu trúc như sau (em chỉ cần đọc, không cần tạo):

*Throughout this lesson we assume the following project layout (reference only):*

```text
Playwright-Course/
├─ .env                     # CRM_USER, CRM_PASSWORD (không commit / never commit)
├─ playwright.config.ts     # use.baseURL = 'https://crm.anhtester.com'
├─ pages/                   # Page Objects (Phần A / Part A)
│  ├─ LoginPage.ts
│  ├─ DashboardPage.ts
│  ├─ CustomersPage.ts
│  └─ CustomerFormPage.ts
├─ fixtures/                # Fixture (Phần B / Part B)
│  ├─ crm.fixtures.ts       # loginPage, loggedInPage, customer...
│  ├─ api.fixtures.ts       # bookApi + custom expect
│  └─ index.ts              # mergeTests + mergeExpects
└─ tests/
   └─ customers.spec.ts
```

Các Page Object rút gọn (đã học ở Phần A) — thầy viết ra một lần để các ví dụ sau dùng lại:

*Compact Page Objects from Part A, reused by every example below:*

```ts
// pages/LoginPage.ts
import { type Page, type Locator } from '@playwright/test';

export class LoginPage {
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;

  constructor(readonly page: Page) {
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password', { exact: true });
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('/admin/authentication');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}
```

```ts
// pages/DashboardPage.ts
import { type Page, type Locator } from '@playwright/test';

export class DashboardPage {
  readonly sideMenu: Locator;

  constructor(readonly page: Page) {
    this.sideMenu = page.locator('#side-menu');
  }

  async openMenu(name: 'Customers' | 'Projects' | 'Tasks' | 'Leads' | 'Support') {
    await this.sideMenu.getByRole('link', { name, exact: true }).first().click();
  }
}
```

```ts
// pages/CustomersPage.ts
import { type Page, type Locator } from '@playwright/test';

export class CustomersPage {
  readonly searchBox: Locator;
  readonly table: Locator;
  readonly newCustomerLink: Locator;

  constructor(readonly page: Page) {
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
    this.table = page.locator('table#clients');
    this.newCustomerLink = page.getByRole('link', { name: 'New Customer' });
  }

  async goto() {
    await this.page.goto('/admin/clients');
  }

  async search(text: string) {
    await this.searchBox.fill(text);
  }

  row(company: string): Locator {
    return this.table.getByRole('row').filter({ hasText: company });
  }

  // Xoá qua UI: hover dòng -> link "Delete" -> confirm() gốc của trình duyệt.
  // Delete via UI: hover row -> "Delete" link -> native confirm. Verify the real DOM first.
  async deleteCustomer(company: string) {
    await this.goto();
    await this.search(company);
    const row = this.row(company);
    await row.hover();
    this.page.once('dialog', (dialog) => dialog.accept());
    await row.getByRole('link', { name: 'Delete' }).click();
  }
}
```

```ts
// pages/CustomerFormPage.ts
import { type Page, type Locator } from '@playwright/test';

export class CustomerFormPage {
  readonly company: Locator;
  readonly phone: Locator;
  readonly city: Locator;
  readonly saveButton: Locator;

  constructor(readonly page: Page) {
    this.company = page.locator('#company');       // label "Company" có dấu * (bắt buộc / required)
    this.phone = page.locator('#phonenumber');
    this.city = page.locator('#city');
    this.saveButton = page.getByRole('button', { name: 'Save', exact: true });
  }

  async goto() {
    await this.page.goto('/admin/clients/client');
  }

  async create(data: { company: string; phone?: string; city?: string }) {
    await this.company.fill(data.company);
    if (data.phone) await this.phone.fill(data.phone);
    if (data.city) await this.city.fill(data.city);
    await this.saveButton.click();
  }
}
```

> ⚠️ Lưu ý / Note: selector `#side-menu`, `table#clients`, ô search và các ô của form khách hàng đã được xác minh. Riêng luồng **xoá khách hàng** (link "Delete" xuất hiện khi hover dòng + hộp thoại confirm) và việc **URL sau khi Save có dạng `/admin/clients/client/{id}`** là hành vi thường thấy của Perfex CRM — em hãy mở DevTools kiểm tra lại trước khi dùng thật.
> *The delete flow and the post-save URL pattern are typical Perfex behaviour — verify them in DevTools first.*

---

## 1. Fixture là gì và vì sao test viết `({ page })` / What a fixture is and why tests use `({ page })`

### 1.1 Kiến thức nền tảng / Foundations

**Ví dụ đời thường / Daily-life analogy.** Em đi ăn nhà hàng. Em chỉ *gọi món* ("cho tôi một tô phở"). Em **không** tự vào bếp nhóm lửa, mua thịt, rửa bát. Bếp chuẩn bị → mang ra → em ăn → nhân viên **dọn bàn** sau khi em ăn xong.

- Em = **test**.
- "Tô phở" = **fixture** (thứ test cần).
- Bếp chuẩn bị = **setup**; dọn bàn = **teardown**.
- Gọi món bằng tên = viết `{ page }` trong tham số của test.

**Định nghĩa / Definition.** *Fixture* là một "món đồ" mà Playwright Test **chuẩn bị sẵn** cho test (một trang web, một trình duyệt, một API client, một user đã đăng nhập, một bản ghi dữ liệu...), **đưa vào test** qua tham số, và **tự dọn dẹp** khi test xong.

*A fixture is a resource that Playwright Test prepares for a test, injects through the test's argument object, and tears down automatically afterwards.*

**Vì sao viết `({ page })`?** Đây là cú pháp **destructuring** (phân rã đối tượng) của JavaScript. Playwright gọi hàm test của em với **một đối tượng chứa các fixture**. Em chỉ "lấy ra" thứ mình cần:

```ts
test('ví dụ', async ({ page, browserName }) => { /* ... */ });
//                    ^^^^^^^^^^^^^^^^^^^^^ "tôi cần page và browserName"
```

Điều thú vị: Playwright **đọc tên** em viết trong `{ }` để biết cần chuẩn bị fixture nào. Fixture không được gọi tên thì **không được tạo** (lazy — "lười" có chủ đích), giúp test nhanh hơn.

*Playwright reads the destructured names to decide which fixtures to set up. Fixtures you don't ask for are never created (they are lazy).*

**Fixture giải quyết vấn đề gì trong Automation Testing? / What problem does it solve?**

| Vấn đề khi không có fixture / Problem without fixtures | Fixture giải quyết / How fixtures help |
|---|---|
| Mỗi test tự mở trình duyệt, tự đóng → lặp code | Playwright tự tạo/đóng `browser`, `context`, `page` |
| Quên đóng trình duyệt khi test lỗi → rò rỉ tài nguyên | Teardown **luôn chạy**, kể cả khi test fail |
| Các test dùng chung biến toàn cục → ảnh hưởng lẫn nhau | Mỗi test nhận `context`/`page` **mới, cô lập** |
| `beforeEach`/`afterEach` dài, khó tái sử dụng giữa các file | Fixture định nghĩa **một lần**, dùng ở mọi file |
| Phải đọc hết `beforeEach` mới biết test cần gì | Nhìn tham số `{ loggedInPage, customer }` là biết ngay |

**Phân biệt với khái niệm dễ nhầm / Distinguish from confusable concepts**

| Khái niệm / Concept | Bản chất / Nature | Khác fixture ở điểm nào / Difference |
|---|---|---|
| `beforeEach` / `afterEach` (hooks) | Hàm chạy trước/sau **mọi test trong file/describe** | Chạy cả cho test không cần; khó chia sẻ giữa file; truyền dữ liệu qua biến `let` bên ngoài |
| `beforeAll` / `afterAll` | Chạy 1 lần cho một **file/describe trong một worker** | Gần giống fixture `scope: 'worker'` nhưng gắn với file, không tái dùng được |
| Page Object | **Lớp** đóng gói thao tác của trang | Page Object là *món ăn*; fixture là *người bưng món* (tạo & giao Page Object) |
| Test data (JSON, faker) | **Dữ liệu** tĩnh / sinh ngẫu nhiên | Fixture có thể *tạo* dữ liệu thật trên hệ thống **và xoá** nó sau |
| Biến toàn cục / global variable | Chia sẻ trạng thái giữa test | Fixture tạo mới cho mỗi test → không "rò" trạng thái |

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — dùng `page` / Example 1 (simple) — using `page`**

```ts
import { test, expect } from '@playwright/test';

test('mở trang đăng nhập CRM', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
});
```

| Dòng / Line | Giải thích / Explanation |
|---|---|
| 1 | Nhập `test` (khai báo test) và `expect` (kiểm tra) / import runner & assertions |
| 3 | `async ({ page })` — xin fixture `page`. Playwright tạo context + page mới cho test này |
| 4 | Điều hướng tới trang login |
| 5 | Web-first assertion: tự chờ heading "Login" xuất hiện |
| 6 | Kết thúc test → Playwright tự đóng page & context (teardown) |

**Kết quả mong đợi / Expected result:**

```text
Running 1 test using 1 worker
  ✓  1 [chromium] › tests/fixture-intro.spec.ts:3:5 › mở trang đăng nhập CRM (1.8s)
  1 passed
```

**Ví dụ 2 (trung bình) — xin nhiều fixture một lúc / Example 2 — several fixtures at once**

```ts
import { test, expect } from '@playwright/test';

test('page và context là "cha – con"', async ({ page, context, browserName }) => {
  console.log('Trình duyệt / Browser:', browserName);
  expect(page.context()).toBe(context);          // page thuộc đúng context này
  expect(context.pages()).toHaveLength(1);       // context mới tinh chỉ có 1 tab
});
```

1. Dòng 3: xin 3 fixture `page`, `context`, `browserName`. Thứ tự trong `{ }` **không quan trọng**.
2. Dòng 4: in tên trình duyệt của project đang chạy.
3. Dòng 5: `page` mà Playwright đưa cho em nằm trong chính `context` nó đưa.
4. Dòng 6: mỗi test nhận một context mới nên chỉ có 1 trang.

**Kết quả / Output (project chromium):**

```text
Trình duyệt / Browser: chromium
  ✓  1 [chromium] › ... › page và context là "cha – con"
```

**Ví dụ 3 (nâng cao) — chứng minh mỗi test được cô lập / Example 3 — proving isolation**

```ts
import { test, expect } from '@playwright/test';

test('test A đặt cookie', async ({ context }) => {
  await context.addCookies([{ name: 'demo', value: 'A', url: 'https://crm.anhtester.com' }]);
  expect(await context.cookies()).toHaveLength(1);
});

test('test B không thấy cookie của A', async ({ context }) => {
  expect(await context.cookies()).toHaveLength(0);   // context mới -> sạch
});
```

- Test A thêm cookie vào context của nó.
- Test B nhận **context khác** → không có cookie nào. Đây là lý do test Playwright chạy song song an toàn.

*Each test gets a fresh `context`, so state never leaks between tests.*

**Kết quả / Output:** `2 passed`.

**Ví dụ 4 (lỗi thường gặp) — không destructuring / Example 4 — forgetting destructuring**

```ts
// ❌ Sai: tham số đầu tiên phải là object destructuring
test('sai', async (fixtures) => {
  await fixtures.page.goto('/');
});
```

Kết quả: Playwright báo lỗi dạng *"First argument must use the object destructuring pattern"*, vì nó cần **đọc tên** fixture từ mã nguồn hàm. ✅ Sửa: `async ({ page }) => { ... }`.

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Bài toán: 10 test CRM đều cần "đăng nhập rồi vào Customers".

❌ **Code chưa tốt / Bad** — mỗi test tự lo mọi thứ:

```ts
import { test, expect, chromium } from '@playwright/test';

test('tìm khách hàng', async () => {
  const browser = await chromium.launch();               // tự mở trình duyệt
  const page = await browser.newPage();
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.locator('#email').fill(process.env.CRM_USER!);
  await page.locator('#password').fill(process.env.CRM_PASSWORD!);
  await page.locator('button').click();
  await page.waitForTimeout(3000);                       // ❌ chờ cứng
  await page.goto('https://crm.anhtester.com/admin/clients');
  await expect(page.locator('table#clients')).toBeVisible();
  await browser.close();                                 // không chạy nếu expect ở trên fail!
});
```

Vì sao tệ / Why bad: tự launch browser (bỏ qua config, project, trace); chờ cứng; nếu `expect` fail thì `browser.close()` không bao giờ chạy; lặp lại 10 lần.

✅ **Code tốt / Good** — dùng fixture có sẵn + Page Object (fixture riêng sẽ học ở mục 3–7):

```ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

test('tìm khách hàng', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await expect(page).toHaveTitle(/Dashboard/);

  const customers = new CustomersPage(page);
  await customers.goto();
  await expect(customers.table).toBeVisible();
});
```

Vì sao tốt / Why good: `page` do Playwright quản lý (tôn trọng `baseURL`, headless, trace, video); dọn dẹp tự động kể cả khi fail; không chờ cứng. Vẫn còn lặp `new LoginPage` + login → mục 5 và 7 sẽ xoá nốt.

### 1.4 Best Practices

**Lỗi người mới / Beginner mistakes**

| ❌ Sai / Wrong | ✅ Sửa / Fix | Lý do / Why |
|---|---|---|
| `test('x', async (args) => ...)` | `async ({ page }) => ...` | Bắt buộc destructuring |
| `chromium.launch()` trong test | Dùng fixture `page` / `browser` | Fixture tôn trọng config & tự dọn |
| `let page;` toàn cục + gán trong `beforeAll` | Dùng `page` của từng test | Tránh rò trạng thái, chạy song song an toàn |
| Xin thừa `({ page, context, request })` khi chỉ dùng `page` | Chỉ xin cái cần | Fixture lazy — xin thừa là tạo thừa |

**Senior chú ý gì / What seniors watch for**
- Test có **tự mô tả** không? Nhìn tham số là biết test phụ thuộc vào gì.
- Không có tài nguyên nào được tạo **ngoài** cơ chế fixture (dễ rò rỉ khi fail).
- Test **độc lập** — chạy riêng lẻ, song song, hay đảo thứ tự đều pass.

**Tối ưu & bảo trì / Optimization & maintainability:** coi fixture là "hợp đồng" (contract) giữa hạ tầng test và người viết test — người viết test chỉ cần biết *tên* fixture, không cần biết *cách* nó được tạo.

---

## 2. Các Fixture có sẵn: page, context, browser, browserName, request / Built-in fixtures

### 2.1 Kiến thức nền tảng / Foundations

Playwright Test cung cấp sẵn nhiều fixture. Hãy tưởng tượng một **khu chung cư**:

- `browser` = **toà nhà** (một tiến trình trình duyệt). Xây tốn kém → dùng chung cho nhiều test trong cùng worker.
- `context` = **một căn hộ** (BrowserContext — như một hồ sơ ẩn danh riêng: cookie, localStorage riêng). Mỗi test một căn mới.
- `page` = **một căn phòng** (một tab) trong căn hộ.
- `browserName` = **tên toà nhà**: `'chromium' | 'firefox' | 'webkit'`.
- `request` = **điện thoại** gọi thẳng ra ngoài (API) mà không cần mở phòng nào (APIRequestContext).

| Fixture | Kiểu / Type | Phạm vi / Scope | Dùng khi / Use when |
|---|---|---|---|
| `page` | `Page` | test | Hầu hết test UI |
| `context` | `BrowserContext` | test | Cần cookie, permission, nhiều tab, route ở mức context |
| `browser` | `Browser` | **worker** | Cần tạo context **thứ hai** (2 user cùng lúc) |
| `browserName` | `string` | worker | Bỏ qua / điều chỉnh theo trình duyệt |
| `request` | `APIRequestContext` | test | Gọi API: tạo dữ liệu, kiểm tra backend |

*Built-in fixtures: `browser` (worker-scoped, shared), `context` (fresh per test), `page` (a tab in that context), `browserName` (engine name), `request` (API client, fresh per test).*

Ngoài ra còn có các fixture **tuỳ chọn (option)** như `baseURL`, `storageState`, `viewport`, `locale`... lấy từ `use: {}` trong `playwright.config.ts`, và fixture worker `playwright` (đối tượng thư viện, ví dụ `playwright.request.newContext()`).

**Phân biệt / Distinguish:**

| Nhầm lẫn / Confusion | Thực tế / Reality |
|---|---|
| "`request` dùng chung cookie với `page`" | ❌ `request` là context API **riêng**. Muốn chung cookie dùng `page.request` hoặc `context.request` |
| "`browser` mới cho mỗi test" | ❌ `browser` dùng chung trong worker; **context** mới cho mỗi test |
| "`browserName` là tên project" | ❌ Là tên engine. Tên project nằm ở `testInfo.project.name` |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 — `browserName` để bỏ qua test / skip by engine**

```ts
import { test, expect } from '@playwright/test';

test('chỉ chạy trên Chromium', async ({ page, browserName }) => {
  test.skip(browserName !== 'chromium', 'Tính năng chỉ hỗ trợ Chromium');
  await page.goto('https://book.anhtester.com/');
  await expect(page).toHaveURL(/book\.anhtester\.com/);
});
```

1. Dòng 3: xin `page` và `browserName`.
2. Dòng 4: `test.skip(điều kiện, lý do)` — nếu không phải chromium thì test được đánh dấu *skipped*.
3. Dòng 5–6: mở trang Book và kiểm tra URL.

**Kết quả** (chạy 3 project chromium/firefox/webkit): `1 passed, 2 skipped`.

**Ví dụ 2 — `request` gọi API công khai của Book / calling the public Book API**

```ts
import { test, expect } from '@playwright/test';

test('API: danh sách sách', async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/api/book', {
    params: { limit: 5, page: 1 },
  });
  expect(res.ok()).toBeTruthy();
  const body = await res.json();
  expect(Array.isArray(body.list)).toBe(true);
  console.log('Số sách trả về / books returned:', body.list.length);
});
```

| Dòng | Giải thích |
|---|---|
| 3 | Xin fixture `request` — không mở trình duyệt (nhanh) |
| 4–6 | GET `/api/book?limit=5&page=1`; `params` tự encode query string |
| 7 | `ok()` = status 200–299 |
| 8–9 | Body có dạng `{ "list": [...], ... }` |
| 10 | In số phần tử (tối đa 5) |

**Kết quả / Output:** `Số sách trả về / books returned: 5` (hoặc ít hơn nếu dữ liệu ít), `1 passed`.

> Vì `baseURL` trong config đang trỏ tới CRM, với Book API thầy dùng URL tuyệt đối. *Absolute URL because the config baseURL points to CRM.*

**Ví dụ 3 (nâng cao) — `browser` tạo 2 người dùng cùng lúc / two users at once**

```ts
import { test, expect } from '@playwright/test';

test('admin đăng nhập, khách chưa đăng nhập', async ({ page, browser }) => {
  // User 1: page mặc định -> đăng nhập
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password', { exact: true }).fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle(/Dashboard/);

  // User 2: context hoàn toàn mới -> chưa đăng nhập
  const guestContext = await browser.newContext({ baseURL: 'https://crm.anhtester.com' });
  const guestPage = await guestContext.newPage();
  await guestPage.goto('/admin/clients');
  await expect(guestPage.getByRole('heading', { name: 'Login' })).toBeVisible();

  await guestContext.close();   // tự tạo thì tự đóng / you created it, you close it
});
```

1. Phần 1 dùng `page` (context mặc định của test) để đăng nhập.
2. `browser.newContext()` tạo căn hộ thứ hai — cookie trống. Thầy truyền `baseURL` rõ ràng để không phụ thuộc vào việc context tự tạo có kế thừa option hay không.
3. Khách vào `/admin/clients` bị chuyển về trang Login.
4. **Bắt buộc** đóng `guestContext` — Playwright chỉ tự dọn những gì *nó* tạo.

**Kết quả:** `1 passed` — chứng minh hai context độc lập về phiên đăng nhập.

**Ví dụ 4 — `context` chặn request cho mọi tab / context-level routing**

```ts
test('chặn ảnh để tải trang nhanh hơn', async ({ context, page }) => {
  await context.route('**/*.{png,jpg,jpeg,svg}', (route) => route.abort());
  await page.goto('https://book.anhtester.com/');
  await expect(page.locator('body')).toBeVisible();
});
```

`context.route` áp dụng cho **mọi tab** trong context (khác `page.route` chỉ cho một tab). Kết quả: trang tải, ảnh bị chặn, test pass.

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Bài toán: lấy dữ liệu nhanh bằng API, rồi kiểm tra trên UI. Ở đây thầy minh hoạ phần **đọc** (an toàn trên site công cộng): lấy tên một cuốn sách từ API rồi tìm trên trang chủ Book.

❌ **Bad** — dùng `request` nhưng tưởng nó chung phiên với `page`:

```ts
test('bad', async ({ page, request }) => {
  await page.goto('/admin/authentication');
  // ...đăng nhập bằng page...
  const res = await request.get('/admin/clients');  // ❌ request KHÔNG có cookie của page
  expect(res.url()).toContain('/admin/clients');    // thực tế bị redirect về trang login
});
```

✅ **Good** — chọn đúng công cụ:

```ts
import { test, expect } from '@playwright/test';

test('sách từ API hiển thị trên trang chủ Book', async ({ page, request }) => {
  const res = await request.get('https://book.anhtester.com/api/book', { params: { limit: 1 } });
  expect(res.ok()).toBeTruthy();
  const [firstBook] = (await res.json()).list;
  test.skip(!firstBook, 'Không có dữ liệu sách');

  await page.goto('https://book.anhtester.com/');
  // Tên field "name" — hãy đối chiếu schema thực tế trên /swagger
  await expect(page.getByText(firstBook.name).first()).toBeVisible();
});
```

Nếu cần gọi API **cùng phiên** với trình duyệt → dùng `page.request` (chia sẻ cookie với context của page).

### 2.4 Best Practices

| ❌ Lỗi người mới | ✅ Sửa |
|---|---|
| `browser.newContext()` mà không `close()` | Luôn đóng, hoặc bọc trong fixture riêng (mục 4) |
| Dùng `browser.newPage()` thay cho `page` | Dùng `page` — config (viewport, trace...) được áp dụng đầy đủ |
| `if (browserName === 'webkit') return;` | `test.skip(browserName === 'webkit', 'lý do')` → báo cáo rõ ràng |
| Dùng `request` cho API cần cookie của UI | Dùng `page.request` / `context.request` |

**Senior chú ý:** `browser` là worker-scoped nên **đừng** thay đổi trạng thái toàn cục của nó; mọi thứ có trạng thái phải nằm ở `context`. Cấu hình chung (`baseURL`, `locale`, `storageState`) đặt ở `playwright.config.ts` thay vì truyền tay trong từng test.

---

## 3. Tạo Fixture riêng với `test.extend` / Creating custom fixtures with `test.extend`

### 3.1 Kiến thức nền tảng / Foundations

Fixture có sẵn chỉ biết về *trình duyệt*. Dự án của em có những thứ riêng: `loginPage`, `customersPage`, "khách hàng tạm", "API client của Book"... `test.extend` cho phép em **mở rộng thực đơn** của nhà hàng: thêm món mới và gọi món bằng tên như món có sẵn.

**Định nghĩa / Definition:** `test.extend<T>(definitions)` trả về **một hàm `test` mới** có thêm các fixture em định nghĩa. Hàm `test` gốc không bị thay đổi.

*`test.extend` returns a new `test` function that knows extra fixtures; the original `test` is untouched.*

| So sánh / Compare | `beforeEach` | Fixture (`test.extend`) |
|---|---|---|
| Chạy khi nào | Mọi test trong phạm vi | **Chỉ** test xin fixture đó |
| Chia sẻ giữa file | Phải copy | `import { test }` từ một file |
| Truyền giá trị | Biến `let` bên ngoài (dễ `undefined`) | Tham số có kiểu TypeScript |
| Dọn dẹp | `afterEach` riêng, dễ quên | Cùng một hàm, sau `use` |
| Phụ thuộc lẫn nhau | Thứ tự hook khó đoán | Khai báo tường minh `({ a }, use)` |

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

Cấu trúc tổng quát / General shape:

```ts
import { test as base } from '@playwright/test';

type MyFixtures = {                                     // (1) khai báo kiểu
  fixtureName: FixtureType;
};

export const test = base.extend<MyFixtures>({           // (2) mở rộng
  fixtureName: async ({ otherFixture }, use, testInfo) => {   // (3) hàm fixture
    const value = /* setup */;
    await use(value);                                   // (4) giao cho test
    /* teardown */                                      // (5) dọn dẹp
  },
});
export { expect } from '@playwright/test';              // (6) re-export expect
```

| Phần / Part | Ý nghĩa / Meaning |
|---|---|
| `test as base` | Đổi tên `test` gốc thành `base`, để tên `test` dành cho bản mở rộng |
| `type MyFixtures` | Cho TypeScript biết tên + kiểu → có gợi ý (autocomplete) trong test |
| `base.extend<MyFixtures>({...})` | Tạo `test` mới; object chứa định nghĩa từng fixture |
| `({ otherFixture }, ...)` | Tham số 1: fixture khác mà fixture này cần (có thể là `{}`) |
| `use` | Tham số 2: hàm "giao món" — gọi **đúng 1 lần** |
| `testInfo` | Tham số 3 (tuỳ chọn): thông tin test hiện tại (title, status, outputDir...) |
| `export { expect }` | Để file test chỉ cần import từ một chỗ |

**Ví dụ 1 (đơn giản) — fixture trả về giá trị / a value fixture**

```ts
// fixtures/simple.fixtures.ts
import { test as base } from '@playwright/test';

export const test = base.extend<{ uniqueCompany: string }>({
  uniqueCompany: async ({}, use) => {
    await use(`PW Company ${Date.now()}`);
  },
});
export { expect } from '@playwright/test';
```

```ts
// tests/simple.spec.ts
import { test, expect } from '../fixtures/simple.fixtures';

test('dùng fixture tự tạo', async ({ uniqueCompany }) => {
  console.log(uniqueCompany);
  expect(uniqueCompany).toMatch(/^PW Company \d+$/);
});
```

1. `uniqueCompany` không cần fixture nào khác → tham số đầu là `{}` (vẫn phải viết destructuring rỗng).
2. `use(...)` giao chuỗi cho test.
3. Test import `test` từ **file fixture** (không phải từ `@playwright/test`!) rồi xin `{ uniqueCompany }`.

**Kết quả / Output:**

```text
PW Company 1795720497968
  ✓  1 [chromium] › tests/simple.spec.ts:3:5 › dùng fixture tự tạo
```

**Ví dụ 2 (trung bình) — fixture dựa trên `page` / building on `page`**

```ts
import { test as base, type Page } from '@playwright/test';

export const test = base.extend<{ loginScreen: Page }>({
  loginScreen: async ({ page }, use) => {
    await page.goto('/admin/authentication');
    await use(page);
  },
});
export { expect } from '@playwright/test';
```

```ts
test('trang login có link quên mật khẩu', async ({ loginScreen }) => {
  await expect(loginScreen.getByRole('link', { name: 'Forgot Password?' })).toBeVisible();
});
```

- Fixture `loginScreen` xin `page`, mở sẵn trang login rồi giao chính `page` đó cho test.
- Test chỉ còn 1 dòng kiểm tra. **Kết quả:** `1 passed`.

**Ví dụ 3 (nâng cao) — `testInfo` + fixture "option" / testInfo and option fixtures**

```ts
import { test as base } from '@playwright/test';

type Options = { crmUser: string; crmPassword: string };
type Fixtures = { runTag: string };

export const test = base.extend<Options & Fixtures>({
  // Option: có giá trị mặc định, ghi đè được trong playwright.config.ts -> use: { crmUser: ... }
  crmUser: [process.env.CRM_USER ?? '', { option: true }],
  crmPassword: [process.env.CRM_PASSWORD ?? '', { option: true }],

  runTag: async ({}, use, testInfo) => {
    const tag = `${testInfo.project.name}-${testInfo.workerIndex}-${Date.now()}`;
    await use(tag);
    console.log(`[${tag}] "${testInfo.title}" kết thúc với trạng thái: ${testInfo.status}`);
  },
});
export { expect } from '@playwright/test';
```

| Đoạn | Giải thích |
|---|---|
| `[giá trị, { option: true }]` | Cú pháp **tuple**: phần tử 2 là cấu hình fixture. `option: true` → ghi đè được theo từng project trong config |
| `testInfo.project.name` | Tên project (`chromium`...) |
| `testInfo.workerIndex` | Số thứ tự worker đang chạy |
| Sau `use` | Đọc `testInfo.status` (`passed`/`failed`/`timedOut`/`skipped`) — chỉ biết được **sau** khi test chạy xong |

**Kết quả / Output:**

```text
[chromium-0-1795720497968] "ví dụ runTag" kết thúc với trạng thái: passed
```

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Bad** — dùng `beforeEach` + biến ngoài, copy sang mọi file:

```ts
import { test, expect } from '@playwright/test';
import { CustomersPage } from '../pages/CustomersPage';

let customersPage: CustomersPage;          // có thể undefined nếu hook lỗi

test.beforeEach(async ({ page }) => {
  customersPage = new CustomersPage(page);
  // ...10 dòng đăng nhập copy-paste...
  await customersPage.goto();
});

test('bảng khách hàng hiển thị', async () => {
  await expect(customersPage.table).toBeVisible();
});
```

✅ **Good** — một file fixture, mọi test dùng chung:

```ts
// fixtures/crm.fixtures.ts (bản đầu tiên — hoàn thiện ở mục 5–7)
import { test as base } from '@playwright/test';
import { CustomersPage } from '../pages/CustomersPage';

export const test = base.extend<{ customersPage: CustomersPage }>({
  customersPage: async ({ page }, use) => {
    await use(new CustomersPage(page));
  },
});
export { expect } from '@playwright/test';
```

```ts
import { test, expect } from '../fixtures/crm.fixtures';

test('bảng khách hàng hiển thị', async ({ customersPage }) => {
  await customersPage.goto();
  await expect(customersPage.table).toBeVisible();
});
```

Vì sao tốt: kiểu rõ ràng, không biến toàn cục, test không xin thì không tạo. (Phần đăng nhập sẽ được giải quyết bằng chaining ở mục 7.)

### 3.4 Best Practices

| ❌ Lỗi người mới | ✅ Sửa |
|---|---|
| Quên generic: `base.extend({ ... })` → test báo lỗi kiểu | `base.extend<{ customersPage: CustomersPage }>(...)` |
| Test vẫn `import { test } from '@playwright/test'` → fixture "không tồn tại" | Import từ file fixture của em |
| Gọi `test.extend` trong **file test** rồi copy sang file khác | Đặt trong `fixtures/` và export |
| Đặt tên trùng fixture có sẵn (`page`) mà không định ghi đè | Đặt tên khác; chỉ trùng tên khi **cố ý override** |
| `async (_, use) =>` | Phải là `async ({}, use) =>` |

**Senior chú ý:**
- **Tên fixture là API công khai** của bộ test — đặt tên theo *nghiệp vụ* (`loggedInPage`, `customer`), không theo *kỹ thuật* (`helper1`).
- Ghi đè fixture có sẵn có chủ đích, ví dụ log lỗi JavaScript của trang cho **mọi** test:

```ts
export const test = base.extend({
  page: async ({ page }, use) => {
    page.on('pageerror', (err) => console.error('[pageerror]', err.message));
    await use(page);
  },
});
```

- Dùng `{ option: true }` cho cấu hình (user, môi trường) để mỗi project trong config ghi đè được, thay vì đọc `process.env` rải rác khắp nơi.

---

## 4. Chuẩn bị và dọn dẹp trong Fixture với `use` / Setup and teardown with `use`

### 4.1 Kiến thức nền tảng / Foundations

Hàm `use` là **ranh giới** chia fixture làm hai nửa:

```text
┌──────── fixture function ─────────┐
│  SETUP   (chạy trước test)        │
│  await use(value)  ──► TEST CHẠY  │  ← use() "đứng chờ" tới khi test xong
│  TEARDOWN (chạy sau test)         │
└───────────────────────────────────┘
```

Ví dụ đời thường: em **mượn sách** ở thư viện. Thủ thư lấy sách (setup) → đưa em (`use`) → em đọc (test) → em trả, thủ thư **cất lại lên kệ** (teardown). Dù em đọc hết hay bỏ dở (test pass hay fail), sách **vẫn được cất lại**.

**Định nghĩa / Definition:** `use(value)` giao `value` cho test và trả về một Promise chỉ **hoàn tất khi test (và các fixture phụ thuộc) đã xong**. Code sau `await use(...)` là teardown và **luôn chạy**, kể cả khi test thất bại.

*`await use(value)` hands the value to the test and resolves only when the test is done; code after it is teardown and always runs, even on failure.*

| So sánh / Compare | `try/finally` trong test | `afterEach` | Teardown sau `use` |
|---|---|---|---|
| Chạy khi test fail? | Có | Có | Có |
| Gần code setup? | Có, nhưng làm test dài | Không — tách xa | **Có**, cùng một hàm |
| Dùng biến từ setup? | Có | Phải dùng biến ngoài | **Có** (closure) |
| Tái sử dụng | Không | Trong file | Mọi file |

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 — thấy rõ thứ tự / visible ordering**

```ts
import { test as base } from '@playwright/test';

const test = base.extend<{ trace: string }>({
  trace: async ({}, use) => {
    console.log('1. setup');
    await use('giá trị');
    console.log('3. teardown');
  },
});

test('thứ tự', async ({ trace }) => {
  console.log('2. test body nhận:', trace);
});
```

**Kết quả / Output:**

```text
1. setup
2. test body nhận: giá trị
3. teardown
```

**Ví dụ 2 — teardown vẫn chạy khi test fail / teardown runs on failure**

```ts
import { test as base, expect, type BrowserContext } from '@playwright/test';

const test = base.extend<{ tempContext: BrowserContext }>({
  tempContext: async ({ browser }, use) => {
    const ctx = await browser.newContext();
    console.log('mở context');
    await use(ctx);
    await ctx.close();
    console.log('đã đóng context (dù test fail)');
  },
});

test('cố tình fail', async ({ tempContext }) => {
  const p = await tempContext.newPage();
  await p.goto('https://book.anhtester.com/');
  expect(1).toBe(2);           // fail
});
```

1. Setup tạo context mới bằng `browser`.
2. Test fail ở `expect(1).toBe(2)`.
3. Playwright vẫn chạy tiếp phần sau `use` → đóng context.

**Kết quả / Output:**

```text
mở context
đã đóng context (dù test fail)
  ✘  1 [chromium] › ... › cố tình fail
     Error: expect(received).toBe(expected)
     Expected: 2
     Received: 1
```

**Ví dụ 3 (nâng cao) — teardown dựa vào kết quả test / result-aware teardown**

```ts
import { test as base } from '@playwright/test';

export const test = base.extend<{ screenshotOnFailure: void }>({
  screenshotOnFailure: [async ({ page }, use, testInfo) => {
    await use();
    if (testInfo.status !== testInfo.expectedStatus) {
      await testInfo.attach('màn hình lúc fail', {
        body: await page.screenshot({ fullPage: true }),
        contentType: 'image/png',
      });
    }
  }, { auto: true }],
});
```

| Đoạn | Giải thích |
|---|---|
| `void` | Fixture không giao giá trị → `await use()` |
| `{ auto: true }` | Tự chạy cho **mọi** test, kể cả test không xin (chi tiết mục 6) |
| `status !== expectedStatus` | Kết quả **khác mong đợi** (fail, timeout) — đúng cả với test đánh dấu `test.fail()` |
| `testInfo.attach` | Đính ảnh vào HTML report |

**Kết quả:** test fail → HTML report có ảnh "màn hình lúc fail"; test pass → không đính gì.
(Thực tế option `screenshot: 'only-on-failure'` trong config đã làm việc này — ví dụ chỉ để em hiểu cơ chế.)

### 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Bài toán: test sửa khách hàng cần **một khách hàng có sẵn**, mà site là demo **dùng chung** → phải tạo dữ liệu riêng, tên duy nhất, và **xoá sau khi xong**.

❌ **Bad** — dọn dẹp ở cuối test:

```ts
test('sửa thành phố khách hàng', async ({ page }) => {
  // ...đăng nhập...
  const form = new CustomerFormPage(page);
  await form.goto();
  await form.create({ company: 'Test Company' });      // tên cố định -> trùng với người khác
  // ...các bước sửa + expect...                       // nếu fail ở đây...
  await new CustomersPage(page).deleteCustomer('Test Company');   // ...dòng này không chạy -> rác
});
```

✅ **Good** — fixture tạo + xoá:

```ts
// trích fixtures/crm.fixtures.ts (bản đầy đủ ở mục 7)
customer: async ({ loggedInPage }, use) => {
  const company = `PW Customer ${Date.now()}`;                 // duy nhất
  const form = new CustomerFormPage(loggedInPage);
  await form.goto();
  await form.create({ company, city: 'Ho Chi Minh' });
  await expect(loggedInPage).toHaveURL(/\/admin\/clients\/client\/\d+/);

  await use({ company });                                      // ---- test chạy ----

  await new CustomersPage(loggedInPage).deleteCustomer(company);   // luôn chạy
},
```

Vì sao tốt: tên duy nhất → không đụng dữ liệu người khác; xoá trong teardown → luôn dọn kể cả khi test fail; test chỉ tập trung vào hành vi cần kiểm tra.

### 4.4 Best Practices

**Lỗi người mới / Beginner mistakes**

```ts
// ❌ 1. Quên await trước use -> teardown chạy NGAY, trước khi test dùng xong
myCtx: async ({ browser }, use) => {
  const ctx = await browser.newContext();
  use(ctx);                 // thiếu await!
  await ctx.close();        // đóng sớm -> test lỗi "Target page, context or browser has been closed"
},

// ❌ 2. Gọi use hai lần, hoặc không gọi lần nào -> Playwright báo lỗi fixture
// ❌ 3. return value thay vì use(value) -> test không nhận được giá trị
```

```ts
// ✅ Đúng
myCtx: async ({ browser }, use) => {
  const ctx = await browser.newContext();
  await use(ctx);
  await ctx.close();
},
```

**Senior chú ý / What seniors watch for**
- **Teardown phải bền (idempotent):** nếu test đã tự xoá dữ liệu, teardown xoá lần nữa sẽ lỗi. Kiểm tra tồn tại trước khi xoá, hoặc xoá qua API và chấp nhận 404.
- **Teardown nằm trong timeout của test.** Teardown chậm (xoá qua UI) có thể làm test timeout. Ưu tiên API để dọn, hoặc đặt `{ timeout: 60_000 }` riêng cho fixture.
- **Không nuốt lỗi teardown âm thầm** — dọn thất bại thì rác tích tụ. Ít nhất hãy log rõ / đính vào report.
- **Một fixture, một trách nhiệm:** fixture tạo khách hàng chỉ tạo & xoá khách hàng; đừng nhét thêm "mở trang Projects".

---

## 5. Đưa Page Object vào Fixture / Page Objects as fixtures

### 5.1 Kiến thức nền tảng / Foundations

Ở Phần A, mỗi test phải viết `const loginPage = new LoginPage(page)`. Khi có 5 trang, đầu mỗi test là 5 dòng `new ...` — nhàm và dễ quên. Đưa Page Object vào fixture nghĩa là: **fixture tạo Page Object và giao cho test**.

*Page Object fixtures instantiate POM classes for you, so tests just ask for `{ loginPage, customersPage }`.*

| | Tự `new` trong test | Page Object fixture |
|---|---|---|
| Số dòng lặp | 1 dòng / trang / test | 0 |
| Đổi constructor (thêm tham số) | Sửa **mọi** test | Sửa **1** chỗ |
| Chuẩn bị thêm (goto, login) | Viết lại ở từng test | Đặt trong fixture |
| Lazy | — | Chỉ tạo khi test xin |

Nhớ: **Page Object ≠ fixture.** Page Object là *lớp* chứa locator & hành động; fixture là *cơ chế* tạo và giao nó. Page Object fixture chỉ là "fixture trả về một instance của Page Object".

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 — một Page Object fixture / one POM fixture**

```ts
// fixtures/pages.fixtures.ts
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

export const test = base.extend<{ loginPage: LoginPage }>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
});
export { expect } from '@playwright/test';
```

```ts
import { test, expect } from '../fixtures/pages.fixtures';

test('sai mật khẩu thì vẫn ở trang login', async ({ loginPage, page }) => {
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, `wrong-${Date.now()}`);
  await expect(page).toHaveURL(/authentication/);
});
```

- `loginPage.page` và `page` trong test là **cùng một page** (fixture `loginPage` dùng chính `page` của test này).
- **Kết quả:** `1 passed`.

**Ví dụ 2 — nhiều Page Object một lúc / several POM fixtures**

```ts
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { DashboardPage } from '../pages/DashboardPage';
import { CustomersPage } from '../pages/CustomersPage';
import { CustomerFormPage } from '../pages/CustomerFormPage';

type PageFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
  customersPage: CustomersPage;
  customerFormPage: CustomerFormPage;
};

export const test = base.extend<PageFixtures>({
  loginPage: async ({ page }, use) => { await use(new LoginPage(page)); },
  dashboardPage: async ({ page }, use) => { await use(new DashboardPage(page)); },
  customersPage: async ({ page }, use) => { await use(new CustomersPage(page)); },
  customerFormPage: async ({ page }, use) => { await use(new CustomerFormPage(page)); },
});
export { expect } from '@playwright/test';
```

Test chỉ xin cái cần — `({ loginPage, dashboardPage })` thì `customersPage` **không** được tạo.

**Kết quả** (test đăng nhập rồi `dashboardPage.openMenu('Customers')` + `expect(page).toHaveURL(/admin\/clients/)`): `1 passed`.

**Ví dụ 3 (nâng cao) — Page Object fixture "đã sẵn sàng" / ready-to-use POM fixture**

```ts
import { test as base, expect } from '@playwright/test';
import { CustomersPage } from '../pages/CustomersPage';

export const test = base.extend<{ customersListPage: CustomersPage }>({
  customersListPage: async ({ page }, use) => {
    const customers = new CustomersPage(page);
    await customers.goto();
    await expect(customers.table).toBeVisible();   // đảm bảo trang sẵn sàng trước khi giao
    await use(customers);
  },
});
```

Fixture không chỉ `new` mà còn **đưa trang về trạng thái sẵn sàng** — test bắt đầu từ bảng khách hàng đã hiển thị. (Cần đăng nhập trước — mục 7 sẽ chain với `loggedInPage`.)

**Kết quả:** nếu chưa đăng nhập, fixture fail ở `toBeVisible` và lỗi được báo **trong fixture** → em biết ngay lỗi ở bước chuẩn bị, không phải ở test.

### 5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Bad** — Page Object fixture "làm quá nhiều" và giấu assertion nghiệp vụ:

```ts
customersPage: async ({ page }, use) => {
  const p = new CustomersPage(page);
  await p.goto();
  await p.search('Anh Tester');                              // test nào cũng bị search sẵn?!
  await expect(p.row('Anh Tester')).toBeVisible();           // assertion nghiệp vụ giấu trong fixture
  await use(p);
},
```

✅ **Good** — fixture chỉ *tạo & đưa về trạng thái chung*; nghiệp vụ nằm ở test:

```ts
import { test, expect } from '../fixtures/crm.fixtures';

test('tìm kiếm khách hàng theo tên', async ({ customersPage, customer }) => {
  await customersPage.goto();
  await customersPage.search(customer.company);
  await expect(customersPage.row(customer.company)).toBeVisible();
});
```

### 5.4 Best Practices

| ❌ Lỗi | ✅ Sửa |
|---|---|
| Page Object lấy `page` từ biến toàn cục | Luôn truyền `page` từ fixture vào constructor |
| Fixture `loginPage` tự tạo `browser.newPage()` riêng | Dùng `page` của test → mọi Page Object cùng một tab |
| Một fixture `pages` trả object chứa **tất cả** Page Object | Mỗi Page Object một fixture → lazy, rõ phụ thuộc |
| Assertion nghiệp vụ trong fixture | Fixture chỉ kiểm tra "sẵn sàng" (precondition); nghiệp vụ để test |

**Senior chú ý:** constructor Page Object nên **rẻ** (chỉ tạo locator, không `await`), vì nó chạy cho mỗi test. Hành động bất đồng bộ (goto, login) đặt trong method hoặc trong một fixture "sẵn sàng" riêng. Giữ một file fixture làm "danh bạ" Page Object để người mới dễ tra cứu.

---

## 6. Vòng đời Fixture — phạm vi test và worker / Fixture lifecycle — test and worker scope

### 6.1 Kiến thức nền tảng / Foundations

**Worker là gì? / What is a worker?** Playwright chạy test song song bằng nhiều **tiến trình worker**. Mỗi worker như một "nhân viên" nhận lần lượt nhiều test, có trình duyệt riêng.

*A worker is an OS process that runs tests one after another; several workers run in parallel.*

Fixture có hai **phạm vi (scope)**:

| | `scope: 'test'` (mặc định) | `scope: 'worker'` |
|---|---|---|
| Tạo khi nào | Trước **mỗi** test cần nó | Lần đầu một test trong worker cần nó |
| Huỷ khi nào | Ngay sau test đó | Khi worker **tắt** |
| Số lần chạy (10 test, 2 worker) | Tối đa 10 | Thường 2 (1/worker) |
| Ví dụ có sẵn | `page`, `context`, `request` | `browser`, `browserName`, `playwright` |
| Dùng cho | Thứ có trạng thái, cần cô lập | Thứ **tốn kém** & **an toàn để chia sẻ**: token, file phiên đăng nhập, server |
| Được phụ thuộc vào | Fixture test **và** worker | **Chỉ** fixture worker |

Ví dụ đời thường: ở quán cà phê, **máy pha** (worker fixture) bật một lần đầu ca và tắt cuối ca; **cái cốc** (test fixture) mỗi khách một cái, rửa sau mỗi khách.

**`auto: true`** — fixture **tự chạy** cho mọi test (hoặc mỗi worker, nếu scope worker), dù test không xin. Dùng cho việc "luôn phải làm": ghi log, gắn listener lỗi, kiểm tra môi trường.

*`auto: true` makes a fixture run for every test (or once per worker) even if not requested.*

**Thứ tự setup/teardown / Setup and teardown order** — quy tắc:
1. Fixture được setup **sau** các fixture nó phụ thuộc.
2. Worker fixture được setup trước test fixture (khi cần lần đầu).
3. Fixture `auto` được setup trước fixture thường cùng scope.
4. Teardown theo **thứ tự ngược** setup (như chồng đĩa: đặt sau, lấy trước — LIFO).
5. Fixture lazy: không ai cần → không chạy (trừ `auto`).

| Nhầm lẫn | Thực tế |
|---|---|
| "`scope: 'worker'` = `beforeAll`" | Gần giống, nhưng `beforeAll` gắn với **file/describe**; worker fixture dùng chung cho **mọi file** chạy trong worker và tái dùng được |
| "Worker fixture chạy 1 lần cho cả lần chạy" | ❌ 1 lần **mỗi worker**. Và worker **bị thay mới** sau khi có test fail → setup lại |
| "Worker fixture dùng được `page`" | ❌ `page` là test-scoped; worker fixture chỉ dùng `browser`, `playwright`, worker fixture khác |

### 6.2 Cú pháp và cách sử dụng / Syntax & usage

Cú pháp tuple cho cấu hình / Tuple syntax for options:

```ts
fixtureName: [async ({ deps }, use, info) => { /* ... */ }, { scope: 'worker', auto: true, timeout: 60_000 }]
```

| Tuỳ chọn / Option | Ý nghĩa |
|---|---|
| `scope` | `'test'` (mặc định) hoặc `'worker'` |
| `auto` | `true` → luôn chạy |
| `timeout` | Thời gian tối đa riêng cho fixture (ms) — hữu ích cho fixture chậm |
| `option` | Fixture là tuỳ chọn cấu hình (ghi đè được từ config) |
| `box` | `true` → gộp các bước bên trong fixture thành một bước trong report (report gọn hơn) |

Kiểu TypeScript: `base.extend<TestFixtures, WorkerFixtures>` — generic thứ **hai** dành cho worker fixture.

**Ví dụ 1 — so sánh số lần chạy / counting runs**

```ts
import { test as base } from '@playwright/test';

const test = base.extend<{ perTest: string }, { perWorker: string }>({
  perWorker: [async ({}, use, workerInfo) => {
    console.log(`>> SETUP worker #${workerInfo.workerIndex}`);
    await use(`worker-${workerInfo.workerIndex}`);
    console.log(`<< TEARDOWN worker #${workerInfo.workerIndex}`);
  }, { scope: 'worker' }],

  perTest: async ({ perWorker }, use, testInfo) => {
    console.log(`  > setup test "${testInfo.title}" (dùng ${perWorker})`);
    await use('t');
    console.log(`  < teardown test "${testInfo.title}"`);
  },
});

test('A', async ({ perTest }) => {});
test('B', async ({ perTest }) => {});
test('C', async ({ perTest }) => {});
```

| Đoạn | Giải thích |
|---|---|
| `<{ perTest }, { perWorker }>` | Generic 1 = test fixtures, generic 2 = worker fixtures |
| `workerInfo` | Tham số 3 của worker fixture là `WorkerInfo` (không có `title` vì không gắn với test nào) |
| `perTest: ({ perWorker })` | Test fixture **được phép** phụ thuộc worker fixture (ngược lại thì không) |

**Kết quả / Output** (`npx playwright test --workers=1`):

```text
>> SETUP worker #0
  > setup test "A" (dùng worker-0)
  < teardown test "A"
  > setup test "B" (dùng worker-0)
  < teardown test "B"
  > setup test "C" (dùng worker-0)
  < teardown test "C"
<< TEARDOWN worker #0
```

Lưu ý: mặc định các test **trong cùng một file** chạy tuần tự trong một worker; muốn thấy nhiều worker cho một file, cần `fullyParallel: true`. Khi đó với `--workers=3` em sẽ thấy `>> SETUP worker #0/#1/#2` (log xen kẽ do chạy song song).

**Ví dụ 2 — `auto` fixture / automatic fixture**

```ts
import { test as base } from '@playwright/test';

const test = base.extend<{ logConsoleErrors: void }>({
  logConsoleErrors: [async ({ page }, use, testInfo) => {
    const errors: string[] = [];
    page.on('console', (msg) => { if (msg.type() === 'error') errors.push(msg.text()); });
    await use();
    if (errors.length) {
      await testInfo.attach('console-errors', { body: errors.join('\n'), contentType: 'text/plain' });
    }
  }, { auto: true }],
});

test('trang chủ Book', async ({ page }) => {       // không xin logConsoleErrors...
  await page.goto('https://book.anhtester.com/');  // ...nhưng nó vẫn chạy
});
```

**Kết quả:** nếu trang có lỗi console, HTML report có tệp đính kèm `console-errors`; nếu không, không có gì thêm.

**Ví dụ 3 (nâng cao) — thứ tự setup/teardown nhiều tầng / multi-level ordering**

```ts
import { test as base } from '@playwright/test';

const test = base.extend<{ a: string; b: string; c: string; autoLog: void }, { w: string }>({
  w: [async ({}, use) => { console.log('setup w'); await use('W'); console.log('teardown w'); }, { scope: 'worker' }],
  autoLog: [async ({}, use) => { console.log('setup autoLog'); await use(); console.log('teardown autoLog'); }, { auto: true }],
  a: async ({ w }, use) => { console.log('setup a'); await use(w + 'A'); console.log('teardown a'); },
  b: async ({ a }, use) => { console.log('setup b'); await use(a + 'B'); console.log('teardown b'); },
  c: async ({}, use) => { console.log('setup c'); await use('C'); console.log('teardown c'); },
});

test('thứ tự', async ({ b }) => {
  console.log('TEST body:', b);
});
```

**Kết quả / Output:**

```text
setup w
setup autoLog
setup a
setup b
TEST body: WAB
teardown b
teardown a
teardown autoLog
teardown w          ← chỉ khi worker kết thúc (sau test cuối cùng của worker)
```

Phân tích:
1. `w` (worker) setup đầu tiên: `a` cần nó và nó thuộc scope rộng hơn.
2. `autoLog` (auto) setup trước các test fixture thường.
3. `b` cần `a` → `a` setup trước `b`.
4. `c` **không** được ai xin → **không** chạy (lazy).
5. Teardown ngược thứ tự: `b` → `a` → `autoLog`; `w` đợi tới cuối worker.

### 6.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Bài toán: 50 test CRM đều cần đăng nhập. Đăng nhập UI mỗi test tốn ~3 giây → ~150 giây lãng phí. Giải pháp: **đăng nhập một lần mỗi worker**, lưu `storageState` (cookie + localStorage) ra file, mọi context trong worker dùng lại.

❌ **Bad** — dùng một `page` chung cho mọi test (phá cô lập):

```ts
let sharedPage: Page;
test.beforeAll(async ({ browser }) => {
  sharedPage = await browser.newPage();
  // ...đăng nhập...
});
test('A', async () => { await sharedPage.goto('/admin/clients'); });  // test A làm bẩn trang cho test B
```

✅ **Good** — worker fixture tạo file phiên đăng nhập, ghi đè option `storageState`:

```ts
// fixtures/auth.fixtures.ts
import { test as base, expect } from '@playwright/test';
import fs from 'node:fs';
import path from 'node:path';
import { LoginPage } from '../pages/LoginPage';

export const test = base.extend<{}, { workerStorageState: string }>({
  // Mọi context của test trong worker này dùng file phiên đăng nhập
  storageState: ({ workerStorageState }, use) => use(workerStorageState),

  workerStorageState: [async ({ browser }, use, workerInfo) => {
    const fileName = path.resolve(
      workerInfo.project.outputDir, `.auth/crm-${workerInfo.parallelIndex}.json`,
    );
    if (fs.existsSync(fileName)) {                 // đã có -> tái dùng
      await use(fileName);
      return;
    }

    // Đăng nhập trong môi trường sạch: storageState undefined, baseURL rõ ràng
    const page = await browser.newPage({ storageState: undefined, baseURL: 'https://crm.anhtester.com' });
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
    await page.context().storageState({ path: fileName });
    await page.close();

    await use(fileName);
  }, { scope: 'worker' }],
});
export { expect } from '@playwright/test';
```

| Đoạn | Giải thích |
|---|---|
| `extend<{}, { workerStorageState: string }>` | Không thêm test fixture mới; thêm một worker fixture |
| `storageState: (...) => use(...)` | **Ghi đè** option có sẵn `storageState` → context của mỗi test khởi tạo với cookie đã đăng nhập |
| `workerInfo.parallelIndex` | Chỉ số song song ổn định (0..workers-1) → mỗi worker một file, không ghi đè nhau |
| `project.outputDir` | Thư mục `test-results` — không commit |
| `browser.newPage({ storageState: undefined })` | Bảo đảm đăng nhập từ trạng thái sạch |
| `{ scope: 'worker' }` | Đăng nhập **1 lần / worker** |

Test sử dụng:

```ts
import { test, expect } from '../fixtures/auth.fixtures';

test('vào thẳng Customers khi đã đăng nhập', async ({ page }) => {
  await page.goto('/admin/clients');
  await expect(page.locator('table#clients')).toBeVisible();
});
```

**Kết quả:** 50 test, 4 worker → chỉ ~4 lần đăng nhập UI; mỗi test vẫn có context **riêng** (cô lập) nhưng đã có cookie.

> Lưu ý: file phiên có thể **hết hạn** giữa các lần chạy. Nếu gặp lỗi bị đẩy về trang Login, hãy xoá thư mục `test-results/.auth` hoặc bỏ nhánh "tái dùng file cũ".

### 6.4 Best Practices

**Lỗi người mới**

```ts
// ❌ Worker fixture phụ thuộc test fixture -> Playwright báo lỗi phạm vi
x: [async ({ page }, use) => { await use(page); }, { scope: 'worker' }],

// ✅ Dùng browser để tự tạo page, rồi tự đóng
x: [async ({ browser }, use) => {
  const page = await browser.newPage();
  await use(page);
  await page.close();
}, { scope: 'worker' }],
```

```ts
// ❌ Khai báo kiểu ở generic thứ 1 nhưng đặt scope worker -> lỗi kiểu TypeScript
base.extend<{ token: string }>({ token: [async ({}, use) => use('x'), { scope: 'worker' }] });
// ✅ Worker fixture khai báo ở generic thứ 2
base.extend<{}, { token: string }>({ token: [async ({}, use) => use('x'), { scope: 'worker' }] });
```

**Senior chú ý / What seniors watch for**
- Worker fixture chỉ chứa thứ **bất biến** hoặc **an toàn khi chia sẻ** (token, file phiên, URL server). Một `page` dùng chung giữa các test là "mùi code" (code smell).
- Khi một test **fail**, Playwright **bỏ worker** đó và khởi động worker mới → worker fixture setup lại. Đừng giả định "chỉ chạy 1 lần".
- `auto` fixture chạy cho **mọi** test → phải **rất nhẹ**; nếu chậm sẽ làm chậm cả bộ test.
- Đặt `timeout` riêng cho fixture chậm thay vì tăng timeout toàn cục.
- Dùng `box: true` cho fixture hạ tầng để report gọn, chỉ hiện bước nghiệp vụ.

---

## 7. Fixture Chaining — Fixture dùng Fixture khác / Fixture chaining

### 7.1 Kiến thức nền tảng / Foundations

**Chaining (xâu chuỗi)** nghĩa là một fixture **xin** fixture khác trong tham số đầu tiên — y như test xin fixture. Playwright tự xây **đồ thị phụ thuộc** (dependency graph) và setup theo đúng thứ tự.

*Fixture chaining: a fixture requests other fixtures in its first argument; Playwright resolves the dependency graph automatically.*

Ví dụ đời thường — dây chuyền làm bánh mì kẹp: muốn có bánh hoàn chỉnh cần nhân, muốn có nhân cần thịt nướng, muốn nướng cần bếp.

```text
page ──► loginPage ──► loggedInPage ──► customer
(tab)   (Page Object)  (đã đăng nhập)   (khách hàng tạm, tự xoá)
```

Test chỉ nói "cho tôi `customer`", phần còn lại Playwright lo.

| Không chaining | Có chaining |
|---|---|
| Fixture `customer` tự đăng nhập, tự `new LoginPage` | `customer` xin `loggedInPage` — tái dùng |
| Logic đăng nhập lặp ở nhiều fixture | Mỗi bước nằm ở 1 chỗ |
| Đổi cách đăng nhập → sửa nhiều chỗ | Sửa `loggedInPage` là xong |

**Quy tắc / Rules:**
- Trong **một test**, mỗi fixture chỉ được tạo **một lần** dù nhiều fixture cùng xin nó → `loginPage`, `loggedInPage`, `customer` và test đều dùng **cùng một `page`**.
- Không được có **vòng tròn** (A cần B, B cần A) → Playwright báo lỗi phụ thuộc vòng.
- Teardown đi ngược chiều chuỗi: `customer` dọn trước, rồi `loggedInPage`, ...

### 7.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 — chuỗi 2 mắt xích: `loggedInPage` phụ thuộc `loginPage` / two-link chain**

```ts
import { test as base, expect, type Page } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

export const test = base.extend<{ loginPage: LoginPage; loggedInPage: Page }>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },

  loggedInPage: async ({ loginPage, page }, use) => {
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
    await use(page);
  },
});
export { expect };
```

| Đoạn | Giải thích |
|---|---|
| `loginPage: ({ page })` | Mắt xích 1: tạo Page Object từ `page` |
| `loggedInPage: ({ loginPage, page })` | Mắt xích 2: **xin `loginPage`** (chaining) và `page` (cùng một page) |
| `toHaveTitle(/Dashboard/)` | Xác nhận precondition "đã đăng nhập" — nếu sai, lỗi báo ở fixture |
| `use(page)` | Giao page đã đăng nhập |

```ts
test('dashboard có menu Customers', async ({ loggedInPage }) => {
  await expect(loggedInPage.locator('#side-menu').getByRole('link', { name: 'Customers' })).toBeVisible();
});
```

**Kết quả:** `1 passed`. Thứ tự setup: `page` → `loginPage` → `loggedInPage` → test.

**Ví dụ 2 — fixture `customer` tạo khách hàng CRM và xoá ở teardown / CRM customer fixture**

```ts
import { test as base, expect, type Page } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';
import { CustomerFormPage } from '../pages/CustomerFormPage';

type Customer = { id: string; company: string };

export const test = base.extend<{
  loginPage: LoginPage;
  loggedInPage: Page;
  customersPage: CustomersPage;
  customer: Customer;
}>({
  loginPage: async ({ page }, use) => { await use(new LoginPage(page)); },

  loggedInPage: async ({ loginPage, page }, use) => {
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
    await use(page);
  },

  customersPage: async ({ loggedInPage }, use) => {
    await use(new CustomersPage(loggedInPage));
  },

  customer: async ({ loggedInPage, customersPage }, use) => {
    // SETUP: tạo khách hàng duy nhất
    const company = `PW Customer ${Date.now()}`;
    const form = new CustomerFormPage(loggedInPage);
    await form.goto();
    await form.create({ company, phone: '0900000000', city: 'Ha Noi' });
    await expect(loggedInPage).toHaveURL(/\/admin\/clients\/client\/\d+/);
    const id = loggedInPage.url().match(/\/client\/(\d+)/)![1];
    console.log(`[customer] created #${id} ${company}`);

    await use({ id, company });

    // TEARDOWN: xoá khách hàng và kiểm chứng
    await customersPage.deleteCustomer(company);
    await expect(customersPage.row(company)).toHaveCount(0);
    console.log(`[customer] deleted #${id}`);
  },
});
export { expect };
```

| Đoạn | Giải thích |
|---|---|
| `customersPage: ({ loggedInPage })` | Page Object fixture cũng chain từ `loggedInPage` → xin `customersPage` là tự đăng nhập |
| `customer: ({ loggedInPage, customersPage })` | Xin 2 fixture; cả hai cùng dựa trên **một** `page` |
| `Date.now()` | Tên duy nhất trên site demo dùng chung |
| `toHaveURL(/client\/\d+/)` | Sau khi Save, Perfex chuyển tới trang chi tiết có ID (hãy xác minh) |
| `match(...)![1]` | Lấy ID từ URL, giao cho test cùng tên công ty |
| Sau `use` | Xoá qua Page Object, rồi xác nhận dòng biến mất (teardown có kiểm chứng) |

```ts
test('khách hàng mới xuất hiện trong danh sách', async ({ customersPage, customer }) => {
  await customersPage.goto();
  await customersPage.search(customer.company);
  await expect(customersPage.row(customer.company)).toBeVisible();
});
```

**Kết quả / Output:**

```text
[customer] created #1234 PW Customer 1795720497968
  ✓  1 [chromium] › tests/customers.spec.ts:3:5 › khách hàng mới xuất hiện trong danh sách
[customer] deleted #1234
```

(ID thực tế sẽ khác.)

**Ví dụ 3 (nâng cao) — chain worker → test: dùng phiên đăng nhập của worker / chaining across scopes**

Kết hợp mục 6: thay `loggedInPage` đăng nhập UI mỗi test bằng phiên đăng nhập của worker:

```ts
export const test = base.extend<{ loggedInPage: Page /* ...các fixture khác như ví dụ 2 */ }, { workerStorageState: string }>({
  workerStorageState: [async ({ browser }, use, workerInfo) => {
    /* như mục 6.3: đăng nhập 1 lần/worker, lưu file, use(fileName) */
  }, { scope: 'worker' }],

  // test fixture chain từ worker fixture
  loggedInPage: async ({ browser, workerStorageState }, use) => {
    const context = await browser.newContext({
      storageState: workerStorageState,
      baseURL: 'https://crm.anhtester.com',
    });
    const page = await context.newPage();
    await page.goto('/admin/');
    await expect(page).toHaveTitle(/Dashboard/);
    await use(page);
    await context.close();
  },
  // customersPage, customer: giữ nguyên như ví dụ 2
});
```

- `loggedInPage` (test scope) xin `workerStorageState` (worker scope) — hợp lệ.
- Mỗi test có context mới, đã đăng nhập, không phải gõ mật khẩu lại.
- Fixture `customer` ở ví dụ 2 **không cần sửa gì** vì nó chỉ phụ thuộc `loggedInPage` — đó là sức mạnh của chaining: đổi một mắt xích, các mắt xích sau không bị ảnh hưởng.

> Lưu ý: ở phiên bản này `loggedInPage` là page **riêng**, khác `page` mặc định. Vì vậy mọi Page Object fixture nên chain từ `loggedInPage` (như `customersPage`), không từ `page`.

**Kết quả:** các test xin `customer` vẫn pass như ví dụ 2, nhưng không còn bước đăng nhập UI trong mỗi test → nhanh hơn rõ rệt.

### 7.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

File hoàn chỉnh `fixtures/crm.fixtures.ts` / Complete CRM fixture file:

```ts
// fixtures/crm.fixtures.ts
import { test as base, expect, type Page } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { DashboardPage } from '../pages/DashboardPage';
import { CustomersPage } from '../pages/CustomersPage';
import { CustomerFormPage } from '../pages/CustomerFormPage';

export type Customer = { id: string; company: string };

type CrmFixtures = {
  loginPage: LoginPage;
  loggedInPage: Page;
  dashboardPage: DashboardPage;
  customersPage: CustomersPage;
  customerFormPage: CustomerFormPage;
  customer: Customer;
};

export const test = base.extend<CrmFixtures>({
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

  customersPage: async ({ loggedInPage }, use) => {
    await use(new CustomersPage(loggedInPage));
  },

  customerFormPage: async ({ loggedInPage }, use) => {
    await use(new CustomerFormPage(loggedInPage));
  },

  customer: [async ({ customerFormPage, customersPage, loggedInPage }, use) => {
    const company = `PW Customer ${Date.now()}-${Math.floor(Math.random() * 1000)}`;
    await customerFormPage.goto();
    await customerFormPage.create({ company, city: 'Da Nang' });
    await expect(loggedInPage).toHaveURL(/\/admin\/clients\/client\/\d+/);
    const id = loggedInPage.url().match(/\/client\/(\d+)/)![1];

    await use({ id, company });

    await customersPage.deleteCustomer(company);
    await expect(customersPage.row(company)).toHaveCount(0);
  }, { timeout: 60_000 }],
});

export { expect };
```

❌ **Bad** — fixture `customer` tự làm hết, lặp logic đăng nhập:

```ts
customer: async ({ page }, use) => {
  await page.goto('/admin/authentication');
  await page.locator('#email').fill(process.env.CRM_USER!);     // lặp lại logic của loginPage
  await page.locator('#password').fill(process.env.CRM_PASSWORD!);
  await page.locator('button[type=submit]').click();
  await page.goto('/admin/clients/client');
  await page.locator('#company').fill('Test');                  // tên cố định
  await page.locator('button:has-text("Save")').click();
  await use({ company: 'Test' });
  // không xoá -> rác trên site demo dùng chung
},
```

✅ **Good** — như file hoàn chỉnh ở trên: mỗi mắt xích một việc, tên duy nhất, xoá trong teardown, timeout riêng cho fixture chậm (tạo + xoá qua UI).

Test cuối cùng ngắn gọn, đọc như kịch bản nghiệp vụ:

```ts
// tests/customers.spec.ts
import { test, expect } from '../fixtures/crm.fixtures';

test('mở chi tiết khách hàng từ danh sách', async ({ customersPage, customer, loggedInPage }) => {
  await customersPage.goto();
  await customersPage.search(customer.company);
  await customersPage.row(customer.company).getByRole('link', { name: customer.company }).first().click();
  await expect(loggedInPage).toHaveURL(new RegExp(`/client/${customer.id}`));
  await expect(loggedInPage.locator('#company')).toHaveValue(customer.company);
});
```

### 7.4 Best Practices

**Lỗi người mới**

```ts
// ❌ Phụ thuộc vòng tròn -> Playwright báo lỗi
a: async ({ b }, use) => { await use('a'); },
b: async ({ a }, use) => { await use('b'); },
```

```ts
// ❌ Tạo page mới ở mắt xích giữa -> mắt xích sau và test dùng 2 page khác nhau
loggedInPage: async ({ browser, loginPage }, use) => {
  const p = await browser.newPage();      // loginPage đang dùng page KHÁC!
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);  // đăng nhập trên page cũ
  await use(p);                           // giao page mới, chưa đăng nhập
},
// ✅ Dùng nhất quán một nguồn page (page mặc định HOẶC context tự tạo), và mọi Page Object chain từ nó
```

**Senior chú ý**
- Vẽ được **đồ thị phụ thuộc** của bộ fixture; giữ chuỗi **nông** (3–4 tầng). Chuỗi quá sâu → khó debug.
- Fixture tạo dữ liệu nên dùng **API** khi có (nhanh, ổn định); chỉ dùng UI khi không có API phù hợp. Ở bài này CRM demo không cung cấp REST API công khai cho khách hàng → dùng UI nhưng gói kỹ trong Page Object.
- Chain đúng hướng: fixture **dữ liệu** (`customer`) phụ thuộc fixture **phiên** (`loggedInPage`), không ngược lại.
- Teardown có kiểm chứng (`toHaveCount(0)`) giúp phát hiện sớm khi luồng xoá bị hỏng.

---

## 8. Gộp nhiều bộ Fixture với `mergeTests` và `mergeExpects` / Merging fixtures and expects

### 8.1 Kiến thức nền tảng / Foundations

Dự án lớn thường có nhiều "bộ" fixture do nhiều người/nhóm viết: `crm.fixtures.ts` (UI CRM), `api.fixtures.ts` (Book API)... Mỗi file export một `test` riêng. Nếu một test cần cả `customer` **và** `bookApi`, em phải gộp lại.

- **`mergeTests(t1, t2, ...)`** — trả về một `test` mới có **tất cả** fixture của các `test` đầu vào.
- **`mergeExpects(e1, e2, ...)`** — trả về một `expect` mới có **tất cả** custom matcher (tạo bằng `expect.extend`).

*`mergeTests` combines several extended `test` objects into one; `mergeExpects` combines several extended `expect` objects (custom matchers) into one. Both come from `@playwright/test` (v1.39+).*

Ví dụ đời thường: em có hai hộp dụng cụ (hộp điện, hộp nước). `mergeTests` = đổ chung vào **một thùng** để mang đi làm.

| Cách / Approach | Ưu / Pros | Nhược / Cons |
|---|---|---|
| Một file fixture khổng lồ | Đơn giản lúc đầu | Xung đột khi nhiều người sửa, khó đọc |
| `testA.extend(...)` nối tiếp | Quan hệ kế thừa rõ | Bộ sau phụ thuộc cứng vào bộ trước |
| **`mergeTests`** | Các bộ **độc lập**, gộp ở một chỗ | Phải tránh trùng tên fixture |

### 8.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
import { mergeTests, mergeExpects } from '@playwright/test';
import { test as crmTest, expect as crmExpect } from './crm.fixtures';
import { test as apiTest, expect as apiExpect } from './api.fixtures';

export const test = mergeTests(crmTest, apiTest);
export const expect = mergeExpects(crmExpect, apiExpect);
```

| Phần | Ý nghĩa |
|---|---|
| `import { mergeTests, mergeExpects }` | Hai hàm tiện ích của Playwright Test |
| `as crmTest` | Đổi tên để tránh trùng tên `test` |
| `mergeTests(...)` | Nhận nhiều `test`, trả về `test` có tổng hợp fixture |
| `mergeExpects(...)` | Nhận nhiều `expect` đã `extend`, trả về `expect` có tổng hợp matcher |

**Ví dụ 1 (đơn giản) — gộp hai bộ nhỏ / merging two tiny sets**

```ts
import { test as base, mergeTests } from '@playwright/test';

const timeTest = base.extend<{ now: number }>({
  now: async ({}, use) => { await use(Date.now()); },
});
const nameTest = base.extend<{ company: string }>({
  company: async ({}, use) => { await use('PW Co'); },
});

const test = mergeTests(timeTest, nameTest);

test('có cả hai fixture', async ({ now, company }) => {
  console.log(`${company} @ ${now}`);
});
```

**Kết quả / Output:** `PW Co @ 1795720497968` — test có cả `now` và `company`, TypeScript gợi ý đủ cả hai.

**Ví dụ 2 (trung bình) — bộ fixture API cho Book kèm custom matcher / Book API fixture set with a matcher**

```ts
// fixtures/api.fixtures.ts
import { test as base, expect as baseExpect, type APIRequestContext, type APIResponse } from '@playwright/test';

export const test = base.extend<{ bookApi: APIRequestContext }>({
  bookApi: async ({ playwright }, use) => {
    const ctx = await playwright.request.newContext({
      baseURL: 'https://book.anhtester.com',
      extraHTTPHeaders: { Accept: 'application/json' },
    });
    await use(ctx);
    await ctx.dispose();                    // giải phóng tài nguyên / release resources
  },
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

| Đoạn | Giải thích |
|---|---|
| `playwright.request.newContext` | Tạo API client riêng có `baseURL` của Book (khác `baseURL` CRM trong config) |
| `ctx.dispose()` | Teardown — giải phóng API context |
| `baseExpect.extend({...})` | Tạo custom matcher; tham số đầu là giá trị trong `expect(value)` |
| `return { pass, message, ... }` | `pass` là kết quả **thô**; Playwright tự đảo khi dùng `.not` |

Thử với endpoint `/api/status` (trả về đúng mã được yêu cầu):

```ts
import { test, expect } from '../fixtures/api.fixtures';

test('status 201', async ({ bookApi }) => {
  const res = await bookApi.post('/api/status', { data: { code: 201 } });
  expect(res).toHaveStatusCode(201);
});

test('status 404 (cố ý fail để xem message)', async ({ bookApi }) => {
  const res = await bookApi.post('/api/status', { data: { code: 404 } });
  expect(res).toHaveStatusCode(200);
});
```

**Kết quả / Output:**

```text
  ✓  1 › status 201
  ✘  2 › status 404 (cố ý fail để xem message)
     Error: Expected https://book.anhtester.com/api/status to return 200, but got 404
```

(Matcher này đồng bộ — không cần `await`. Matcher `async` thì bắt buộc `await`.)

**Ví dụ 3 (nâng cao) — một điểm vào duy nhất `fixtures/index.ts` / single entry point**

Thêm một matcher UI (async) vào bộ CRM. Trong `crm.fixtures.ts`, đổi import thành `expect as baseExpect`, dùng `baseExpect` bên trong các fixture, và export `expect` đã mở rộng:

```ts
// fixtures/crm.fixtures.ts (phần cuối file, thay cho `export { expect }`)
import { expect as baseExpect, type Locator } from '@playwright/test';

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
      message: () => `Expected table ${pass ? 'NOT ' : ''}to contain exactly one row for "${company}"`,
    };
  },
});
```

Gộp tất cả:

```ts
// fixtures/index.ts
import { mergeTests, mergeExpects } from '@playwright/test';
import { test as crmTest, expect as crmExpect } from './crm.fixtures';
import { test as apiTest, expect as apiExpect } from './api.fixtures';

export const test = mergeTests(crmTest, apiTest);
export const expect = mergeExpects(crmExpect, apiExpect);
```

```ts
// tests/cross-system.spec.ts
import { test, expect } from '../fixtures/index';

test('một test dùng cả CRM và Book API', async ({ customersPage, customer, bookApi }) => {
  const res = await bookApi.get('/api/book', { params: { limit: 1 } });
  expect(res).toHaveStatusCode(200);                                        // từ api.fixtures

  await customersPage.goto();
  await customersPage.search(customer.company);
  await expect(customersPage.table).toHaveCustomerRow(customer.company);    // từ crm.fixtures
});
```

**Kết quả:** `1 passed`; sau test, fixture `customer` xoá khách hàng và `bookApi` được `dispose()`.

### 8.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Bad** — test file import hai `test` khác nhau:

```ts
import { test } from '../fixtures/crm.fixtures';
import { test as apiTest } from '../fixtures/api.fixtures';

test('…', async ({ customer }) => { /* không có bookApi */ });
apiTest('…', async ({ bookApi }) => { /* không có customer */ });
// Không test nào có đủ cả hai; file khó đọc.
```

```ts
// ❌ Hai bộ cùng định nghĩa fixture tên "api" với ý nghĩa khác nhau
// -> khi gộp sẽ xung đột, khó đoán bản nào được dùng
```

✅ **Good** — mỗi nhóm giữ bộ fixture riêng, độc lập; chỉ `fixtures/index.ts` gộp; mọi test import từ **một** nơi: `import { test, expect } from '../fixtures/index'`. Đặt tên có tiền tố miền nghiệp vụ (`bookApi`, `crmCustomer`) để tránh trùng.

### 8.4 Best Practices

| ❌ Lỗi người mới | ✅ Sửa |
|---|---|
| Dùng `test` đã gộp nhưng `expect` gốc → `toHaveStatusCode is not a function` | Export cả `expect` đã `mergeExpects` từ cùng file |
| Hai bộ cùng định nghĩa fixture một tên | Đổi tên theo miền (`crmX`, `bookX`) |
| `mergeTests` lặp lại trong từng file test | Gộp **một lần** trong `fixtures/index.ts` |
| Matcher `async` nhưng quên `await expect(...)` | Luôn `await` với matcher async |
| Custom matcher tự đảo `pass` cho `.not` | Trả `pass` thô; Playwright tự xử lý `.not` |

**Senior chú ý**
- Các bộ fixture được gộp nên **độc lập** (không import lẫn nhau). Nếu bộ B cần fixture của bộ A thì dùng `A.extend(...)` (quan hệ kế thừa) — `mergeTests` dành cho các bộ **song song**.
- Fixture `option` và worker fixture vẫn hoạt động sau khi gộp; `use: {...}` trong config ghi đè option của mọi bộ.
- Giữ custom matcher **ít và có giá trị** (message lỗi rõ hơn matcher sẵn có). Đừng bọc lại `toBeVisible` chỉ để đổi tên.
- `fixtures/index.ts` là **API công khai** của framework test — review kỹ mọi thay đổi.

---

## 9. Tổng kết / Summary

| Khái niệm / Concept | Một câu / One line |
|---|---|
| Fixture | Thứ test cần, được chuẩn bị & dọn dẹp tự động, xin qua `({ name })` |
| Fixture có sẵn | `browser`, `browserName` (worker); `context`, `page`, `request` (test) |
| `test.extend` | Tạo `test` mới có thêm fixture riêng, có kiểu TypeScript |
| `use` | Ranh giới setup / teardown; teardown luôn chạy |
| Page Object fixture | Fixture tạo & giao Page Object; lazy, sửa 1 chỗ |
| Scope | `test` (mỗi test) vs `worker` (mỗi worker); `auto` luôn chạy; teardown ngược thứ tự |
| Chaining | Fixture xin fixture: `page → loginPage → loggedInPage → customer` |
| `mergeTests` / `mergeExpects` | Gộp các bộ fixture / custom matcher độc lập vào một điểm vào |

Sơ đồ tổng thể / Big picture:

```text
            playwright.config.ts (use: baseURL, storageState, options...)
                              │
   ┌──────────── fixtures/index.ts ── mergeTests / mergeExpects ───────────┐
   │                                                                       │
 crm.fixtures.ts                                                  api.fixtures.ts
 page → loginPage → loggedInPage → customersPage                   playwright → bookApi
                                 └→ customerFormPage → customer    expect.toHaveStatusCode
 expect.toHaveCustomerRow
                              │
              tests/*.spec.ts → async ({ customer, bookApi }) => { ...nghiệp vụ... }
```

---

## Bài tập và phỏng vấn / Practice and interview

- 👉 [Bài tập thực hành / Practice exercises](./bai-tap.md)
- 👉 [Câu hỏi phỏng vấn và tình huống / Interview questions & scenarios](./phong-van.md)
