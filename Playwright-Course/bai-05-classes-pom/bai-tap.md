# 5. Thực hành / Practice — Bài 5: Class, constructor, kế thừa và POM

> Làm bài trước, **xem đáp án sau**. Gõ lại code (đừng copy), đoán kết quả trước khi chạy.
> *Try first, then compare with the solutions.*
>
> Quy ước chung / Conventions:
> - Code JavaScript hiện đại (ES2022+), ES module (`import`/`export`).
> - Code Playwright: `import { test, expect } from '@playwright/test'`, ưu tiên `getByRole`/`getByLabel`, web-first assertion,
>   **không** `waitForTimeout`. Tài khoản chỉ qua `process.env.CRM_USER` / `process.env.CRM_PASSWORD`.

## Mục lục / Table of contents

- [Bài 1 — Junior: Class TestUser](#bài-1--junior-class-testuser)
- [Bài 2 — Junior+: Đóng gói kết quả chạy test / Encapsulated test results](#bài-2--junior-đóng-gói-kết-quả-chạy-test--encapsulated-test-results)
- [Bài 3 — Middle: Kế thừa và đa hình cho API endpoint / Inheritance & polymorphism](#bài-3--middle-kế-thừa-và-đa-hình-cho-api-endpoint--inheritance--polymorphism)
- [Bài 4 — Middle+: BasePage → LoginPage cho CRM](#bài-4--middle-basepage--loginpage-cho-crm)
- [Bài 5 — Senior: Composition + đa hình cho menu CRM / Composition & polymorphic navigation](#bài-5--senior-composition--đa-hình-cho-menu-crm--composition--polymorphic-navigation)
- [Đáp án / Solutions](#đáp-án--solutions)

---

## Bài 1 — Junior: Class TestUser

**Đề bài / Task**

Viết class `TestUser` có:
- constructor nhận `name`, `email`, `role` (mặc định `'viewer'`).
- method `describe()` trả về chuỗi `"<name> <<email>> - <role>"`.
- method `isAdmin()` trả về `true` nếu `role === 'admin'`.
- static method `random(role)` tạo user với email duy nhất dạng `pw-course-<timestamp>@example.com`.

Tạo 3 user (1 admin, 2 không phải admin), dùng `filter` (Bài 1) lấy danh sách admin và in ra `describe()`.

**Gợi ý / Hint**: tham số mặc định `role = 'viewer'`; `Date.now()`; static method gọi bằng `TestUser.random(...)`.

**Tiêu chí đạt / Acceptance criteria**
- [ ] Tạo được instance bằng `new`, `instanceof TestUser` là `true`.
- [ ] `describe()` đúng định dạng; `isAdmin()` đúng.
- [ ] `random()` là `static`, email không trùng giữa 2 lần gọi liên tiếp (gợi ý: thêm bộ đếm).
- [ ] Không dùng email/mật khẩu thật.

---

## Bài 2 — Junior+: Đóng gói kết quả chạy test / Encapsulated test results

**Đề bài / Task**

Viết class `TestRunReport`:
- private field `#results` (mảng `{ name, status }`), `status` chỉ được là `'passed' | 'failed' | 'skipped'`.
- method `add(name, status)` — kiểm tra hợp lệ (tên không rỗng, status hợp lệ), sai thì `throw Error`; trả về `this` để chaining.
- getter `total`, `passed`, `failed`, `passRate` (phần trăm, làm tròn 1 chữ số thập phân; 0 nếu chưa có test).
- method `summary()` trả về `"5 tests: 3 passed, 1 failed, 1 skipped (60.0%)"`.
- Bên ngoài **không** thể sửa `#results` trực tiếp; method `getResults()` trả về **bản sao**.

**Gợi ý / Hint**: private method `#validate`; `filter(...).length`; `toFixed(1)`; trả bản sao bằng `structuredClone` hoặc `map((r) => ({ ...r }))`.

**Tiêu chí đạt**
- [ ] `report.add('x', 'oops')` ném lỗi có thông báo rõ ràng.
- [ ] Sửa mảng trả về từ `getResults()` không làm thay đổi report.
- [ ] `summary()` đúng định dạng, kể cả khi report rỗng (`0 tests: ... (0.0%)`).

---

## Bài 3 — Middle: Kế thừa và đa hình cho API endpoint / Inheritance & polymorphism

**Đề bài / Task**

Book Management có API công khai: `GET https://book.anhtester.com/api/book?limit&page&search`, `GET /api/book/{id}`,
`GET /api/category-book`. Hãy mô hình hoá (chưa cần gọi mạng):

- `BaseEndpoint`: `static BASE_URL = 'https://book.anhtester.com/api'`; constructor nhận `resource`;
  method `url(id?)`, `listUrl(query = {})` (bỏ qua key có giá trị `undefined`); method `describe()` trả về `"GET <listUrl()>"`.
- `BookEndpoint extends BaseEndpoint`: resource `'book'`; method `search(text, { limit = 10, page = 1 } = {})` trả URL;
  override `describe()` thêm hậu tố `" (supports search)"` bằng `super.describe()`.
- `CategoryEndpoint extends BaseEndpoint`: resource `'category-book'`; override `url(id)` để ném lỗi
  `"Category dùng name, không dùng id"` khi truyền `id` là number.
- Viết một vòng lặp **đa hình** in `describe()` của mọi endpoint trong mảng.

**Gợi ý**: `URLSearchParams`; `Object.entries(...).filter(...)`; `super.url(id)`.

**Tiêu chí đạt**
- [ ] Không lặp lại logic ghép URL ở class con.
- [ ] `super(...)` gọi đúng chỗ; override dùng `super.method()` khi phù hợp.
- [ ] Vòng lặp không có `if/else` theo loại endpoint.
- [ ] In đúng kết quả mong đợi (xem đáp án).

---

## Bài 4 — Middle+: BasePage → LoginPage cho CRM

**Đề bài / Task**

Trang https://crm.anhtester.com/admin/authentication có: heading "Login", nhãn "Email Address", "Password",
checkbox "Remember me", nút "Login", link "Forgot Password?" (→ `/admin/authentication/forgot_password`).
Sau khi login: URL `https://crm.anhtester.com/admin/`, title chứa "Dashboard".

1. Viết `BasePage` (giữ `page`, `open(path)`, `expectLoaded()` "trừu tượng").
2. Viết `LoginPage extends BasePage` với locator dùng `getByRole`/`getByLabel`, các method:
   `open()`, `expectLoaded()`, `fillCredentials(email, password)`, `setRememberMe(checked)`, `login(email, password)` (trả về `DashboardPage`),
   `goToForgotPassword()` (trả về `ForgotPasswordPage`).
3. Viết `DashboardPage`, `ForgotPasswordPage` (có `expectLoaded()`).
4. Viết file test với 4 test:
   - (a) Trang login hiển thị đủ thành phần.
   - (b) Điền form + tick "Remember me" (chưa bấm Login): ô email có đúng giá trị, checkbox được tick.
   - (c) Login thành công bằng biến môi trường → Dashboard.
   - (d) Vào "Forgot Password?" rồi `page.goBack()` → trang login tải lại đúng.

**Gợi ý**: `getByLabel('Password', { exact: true })`; `checkbox.setChecked(bool)`; `toHaveValue`, `toBeChecked`;
helper `requireEnv(name)` để báo thiếu biến môi trường rõ ràng.

**Tiêu chí đạt**
- [ ] `LoginPage` gọi `super(page)` trước khi dùng `this`.
- [ ] Không có `waitForTimeout`, không CSS selector kiểu `button[type=submit]` trong test.
- [ ] Test không chứa locator — chỉ gọi page object + assertion.
- [ ] Credentials chỉ qua `process.env`.

---

## Bài 5 — Senior: Composition + đa hình cho menu CRM / Composition & polymorphic navigation

**Đề bài / Task**

Side menu của CRM nằm trong `#side-menu` với các mục như "Customers" (→ `/admin/clients`), "Support" (→ `/admin/tickets`).
Trang Customers có bảng `table#clients`, ô tìm kiếm `input[type=search][aria-controls="clients"]` (placeholder "Search...")
và link "New Customer".

Thiết kế:
1. `SideMenu` — **component** (không phải page), constructor nhận `page`, method `goTo(PageClass)` click mục menu
   theo `PageClass.MENU_NAME` rồi trả về `new PageClass(page)`.
2. `DashboardPage`, `CustomersPage`, `TicketsPage` đều `extends BasePage`; trang sau login **có** `sideMenu` (composition), không kế thừa từ `SideMenu`.
3. Mỗi page class có `static MENU_NAME`, `static PATH` và override `expectLoaded()`.
4. `CustomersPage.search(term)` điền ô tìm kiếm.
5. Test:
   - Một vòng lặp sinh test cho `[CustomersPage, TicketsPage]`: login → `sideMenu.goTo(PageClass)` → `expectLoaded()` (đa hình).
   - Test tìm kiếm Customers với chuỗi duy nhất `pw-course-${Date.now()}` → ô tìm kiếm có đúng giá trị và bảng không chứa chuỗi đó
     (chỉ đọc, không tạo dữ liệu trên site dùng chung).
6. Viết 3–5 câu giải thích: vì sao `SideMenu` là composition chứ không phải lớp cha; khi nào nên tách component.

**Gợi ý**: mục menu có thể có icon/khoảng trắng → `getByRole('link', { name }).first()` trong phạm vi `#side-menu`;
class là giá trị → truyền `CustomersPage` như tham số.

**Tiêu chí đạt**
- [ ] Thêm một trang mới vào menu chỉ cần viết class mới + thêm vào mảng; không sửa `SideMenu`.
- [ ] Kế thừa tối đa 2 tầng (`BasePage → XxxPage`).
- [ ] Không vòng import (`SideMenu` không import các page cụ thể).
- [ ] Không thay đổi dữ liệu của site demo.

---

# Đáp án / Solutions

## Đáp án Bài 1

```js
class TestUser {
  static #counter = 0;                                 // private static: đảm bảo email không trùng

  constructor(name, email, role = 'viewer') {
    this.name = name;
    this.email = email;
    this.role = role;
  }

  describe() {
    return `${this.name} <${this.email}> - ${this.role}`;
  }

  isAdmin() {
    return this.role === 'admin';
  }

  static random(role = 'viewer') {
    const id = `${Date.now()}-${++TestUser.#counter}`;
    return new TestUser(`User ${id}`, `pw-course-${id}@example.com`, role);
  }
}

const users = [
  new TestUser('An', 'an@example.com', 'admin'),
  new TestUser('Bình', 'binh@example.com'),
  TestUser.random('tester'),
];

const admins = users.filter((u) => u.isAdmin());
admins.forEach((u) => console.log(u.describe()));
console.log(users[2] instanceof TestUser);
console.log(TestUser.random().email !== TestUser.random().email);
```

**Kết quả / Output**

```
An <an@example.com> - admin
true
true
```

**Giải thích / Explanation**
1. `role = 'viewer'` — tham số mặc định, `Bình` có role `viewer`.
2. `static #counter` — trường **private static**; `++TestUser.#counter` tăng mỗi lần gọi, nên hai lần `random()` trong cùng
   một mili-giây vẫn khác email.
3. `filter((u) => u.isAdmin())` — dùng arrow function để `this` trong `isAdmin` vẫn là `u` (không truyền thẳng `u.isAdmin`).
4. Email dùng domain `example.com` — domain dành riêng cho ví dụ, không phải tài khoản thật.

---

## Đáp án Bài 2

```js
class TestRunReport {
  static STATUSES = ['passed', 'failed', 'skipped'];
  #results = [];

  add(name, status) {
    this.#validate(name, status);
    this.#results.push({ name, status });
    return this;
  }

  get total() { return this.#results.length; }
  get passed() { return this.#count('passed'); }
  get failed() { return this.#count('failed'); }
  get skipped() { return this.#count('skipped'); }
  get passRate() {
    return this.total === 0 ? 0 : Number(((this.passed / this.total) * 100).toFixed(1));
  }

  summary() {
    return `${this.total} tests: ${this.passed} passed, ${this.failed} failed, ` +
      `${this.skipped} skipped (${this.passRate.toFixed(1)}%)`;
  }

  getResults() {
    return this.#results.map((r) => ({ ...r }));   // bản sao / defensive copy
  }

  #count(status) {
    return this.#results.filter((r) => r.status === status).length;
  }

  #validate(name, status) {
    if (typeof name !== 'string' || name.trim() === '') {
      throw new Error('Tên test không được rỗng / Test name is required');
    }
    if (!TestRunReport.STATUSES.includes(status)) {
      throw new Error(`Status không hợp lệ / Invalid status: "${status}" (chỉ: ${TestRunReport.STATUSES.join(', ')})`);
    }
  }
}

console.log(new TestRunReport().summary());

const report = new TestRunReport()
  .add('login ok', 'passed')
  .add('login wrong password', 'passed')
  .add('forgot password', 'passed')
  .add('create customer', 'failed')
  .add('export pdf', 'skipped');

console.log(report.summary());

const copy = report.getResults();
copy.push({ name: 'hack', status: 'passed' });
copy[0].status = 'failed';
console.log(report.total, report.passed);

try {
  report.add('x', 'oops');
} catch (e) {
  console.log(e.message);
}
```

**Kết quả / Output**

```
0 tests: 0 passed, 0 failed, 0 skipped (0.0%)
5 tests: 3 passed, 1 failed, 1 skipped (60.0%)
5 3
Status không hợp lệ / Invalid status: "oops" (chỉ: passed, failed, skipped)
```

**Giải thích**
1. `#results` private → bên ngoài không `push` trực tiếp được; mọi dữ liệu phải đi qua `add()` (luôn được kiểm tra).
2. Getter tính toán từ dữ liệu gốc → không bao giờ "lệch" (không lưu `passedCount` riêng dễ quên cập nhật).
3. `getResults()` trả bản sao từng phần tử (`{ ...r }`) — sửa bản sao không ảnh hưởng report (kết quả `5 3`).
4. `return this` cho phép chaining `.add().add()`.
5. Nhánh `total === 0` tránh chia cho 0 (`NaN`).

---

## Đáp án Bài 3

```js
class BaseEndpoint {
  static BASE_URL = 'https://book.anhtester.com/api';

  constructor(resource) {
    this.resource = resource;
  }

  url(id) {
    const base = `${BaseEndpoint.BASE_URL}/${this.resource}`;
    return id === undefined ? base : `${base}/${encodeURIComponent(id)}`;
  }

  listUrl(query = {}) {
    const clean = Object.entries(query).filter(([, v]) => v !== undefined);
    const qs = new URLSearchParams(clean.map(([k, v]) => [k, String(v)])).toString();
    return qs ? `${this.url()}?${qs}` : this.url();
  }

  describe() {
    return `GET ${this.listUrl()}`;
  }
}

class BookEndpoint extends BaseEndpoint {
  constructor() {
    super('book');
  }

  search(text, { limit = 10, page = 1 } = {}) {
    return this.listUrl({ search: text, limit, page });
  }

  describe() {
    return `${super.describe()} (supports search)`;
  }
}

class CategoryEndpoint extends BaseEndpoint {
  constructor() {
    super('category-book');
  }

  url(id) {
    if (typeof id === 'number') {
      throw new Error('Category dùng name, không dùng id');
    }
    return super.url(id);
  }
}

const endpoints = [new BookEndpoint(), new CategoryEndpoint()];
for (const ep of endpoints) {
  console.log(ep.describe());                   // đa hình: không cần biết loại
}

const books = new BookEndpoint();
console.log(books.search('clean code', { limit: 5 }));
console.log(books.url(12));
console.log(books.listUrl({ limit: 3, search: undefined }));

const categories = new CategoryEndpoint();
console.log(categories.url('Fiction'));
try {
  categories.url(1);
} catch (e) {
  console.log(e.message);
}
```

**Kết quả / Output**

```
GET https://book.anhtester.com/api/book (supports search)
GET https://book.anhtester.com/api/category-book
https://book.anhtester.com/api/book?search=clean+code&limit=5&page=1
https://book.anhtester.com/api/book/12
https://book.anhtester.com/api/book?limit=3
https://book.anhtester.com/api/category-book/Fiction
Category dùng name, không dùng id
```

**Giải thích**
1. Logic ghép URL chỉ ở `BaseEndpoint`; class con chỉ truyền `resource` qua `super(...)`.
2. `URLSearchParams` mã hoá khoảng trắng thành `+` (chuẩn `application/x-www-form-urlencoded`) — server hiểu như `%20` trong query.
3. `BookEndpoint.describe()` override nhưng tái sử dụng `super.describe()`.
4. `CategoryEndpoint.url()` override để thêm ràng buộc rồi gọi `super.url(id)`. Vì `listUrl()` ở lớp cha gọi `this.url()`,
   phiên bản override được dùng tự động — đó cũng là đa hình.
5. Vòng `for...of` gọi `describe()` trên mọi endpoint mà không cần `if/else`.

---

## Đáp án Bài 4

```js
// utils/env.js
export function requireEnv(name) {
  const value = process.env[name];
  if (!value) throw new Error(`Thiếu biến môi trường ${name} / Missing env var ${name}`);
  return value;
}
```

```js
// pages/BasePage.js
export class BasePage {
  static BASE_URL = 'https://crm.anhtester.com';

  constructor(page) {
    this.page = page;
  }

  async open(path = '/') {
    await this.page.goto(`${BasePage.BASE_URL}${path}`);
  }

  async expectLoaded() {
    throw new Error(`${this.constructor.name} phải override expectLoaded()`);
  }
}
```

```js
// pages/DashboardPage.js
import { expect } from '@playwright/test';
import { BasePage } from './BasePage.js';

export class DashboardPage extends BasePage {
  static PATH = '/admin/';

  async open() {
    await super.open(DashboardPage.PATH);
  }

  async expectLoaded() {
    await expect(this.page).toHaveURL(/\/admin\/?$/);
    await expect(this.page).toHaveTitle(/Dashboard/);
  }
}
```

```js
// pages/ForgotPasswordPage.js
import { expect } from '@playwright/test';
import { BasePage } from './BasePage.js';

export class ForgotPasswordPage extends BasePage {
  static PATH = '/admin/authentication/forgot_password';

  async open() {
    await super.open(ForgotPasswordPage.PATH);
  }

  async expectLoaded() {
    await expect(this.page).toHaveURL(/\/admin\/authentication\/forgot_password/);
  }
}
```

```js
// pages/LoginPage.js
import { expect } from '@playwright/test';
import { BasePage } from './BasePage.js';
import { DashboardPage } from './DashboardPage.js';
import { ForgotPasswordPage } from './ForgotPasswordPage.js';

export class LoginPage extends BasePage {
  static PATH = '/admin/authentication';

  constructor(page) {
    super(page);
    this.heading = page.getByRole('heading', { name: 'Login' });
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password', { exact: true });
    this.rememberMeCheckbox = page.getByLabel('Remember me');
    this.loginButton = page.getByRole('button', { name: 'Login' });
    this.forgotPasswordLink = page.getByRole('link', { name: 'Forgot Password?' });
  }

  async open() {
    await super.open(LoginPage.PATH);
  }

  async expectLoaded() {
    await expect(this.page).toHaveURL(/\/admin\/authentication\/?$/);
    await expect(this.heading).toBeVisible();
    await expect(this.emailInput).toBeVisible();
    await expect(this.passwordInput).toBeVisible();
    await expect(this.loginButton).toBeVisible();
    await expect(this.forgotPasswordLink).toBeVisible();
  }

  async fillCredentials(email, password) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
  }

  async setRememberMe(checked) {
    await this.rememberMeCheckbox.setChecked(checked);
  }

  async login(email, password) {
    await this.fillCredentials(email, password);
    await this.loginButton.click();
    return new DashboardPage(this.page);
  }

  async goToForgotPassword() {
    await this.forgotPasswordLink.click();
    return new ForgotPasswordPage(this.page);
  }
}
```

```js
// tests/login.spec.js
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage.js';
import { requireEnv } from '../utils/env.js';

test.describe('CRM - Login page', () => {
  let loginPage;

  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page);
    await loginPage.open();
  });

  test('(a) hiển thị đủ thành phần / shows all elements', async () => {
    await loginPage.expectLoaded();
  });

  test('(b) điền form + remember me / fill form and remember me', async () => {
    const email = `pw-course-${Date.now()}@example.com`;   // không submit → không ảnh hưởng site
    await loginPage.fillCredentials(email, 'not-a-real-password');
    await loginPage.setRememberMe(true);

    await expect(loginPage.emailInput).toHaveValue(email);
    await expect(loginPage.rememberMeCheckbox).toBeChecked();
  });

  test('(c) login thành công / login succeeds', async () => {
    const dashboard = await loginPage.login(requireEnv('CRM_USER'), requireEnv('CRM_PASSWORD'));
    await dashboard.expectLoaded();
  });

  test('(d) forgot password rồi quay lại / forgot password then back', async ({ page }) => {
    const forgotPage = await loginPage.goToForgotPassword();
    await forgotPage.expectLoaded();

    await page.goBack();
    await loginPage.expectLoaded();
  });
});
```

**Giải thích**
1. `BasePage.expectLoaded()` ném lỗi → class con quên override sẽ fail rõ ràng.
2. `LoginPage` gọi `super(page)` đầu tiên; mọi locator dùng role/label, `exact: true` cho "Password".
3. `login()`/`goToForgotPassword()` trả về page object trang đích → test (c), (d) gọn và rõ.
4. Test (b) **không bấm Login** → không gửi đăng nhập sai lên site dùng chung; chỉ kiểm tra trạng thái form bằng
   `toHaveValue`/`toBeChecked` (web-first, tự chờ).
5. Test (d): sau `goBack()` vẫn dùng lại `loginPage` — được, vì locator "lười", luôn truy vấn lại DOM hiện tại.
6. `requireEnv` báo lỗi rõ khi quên cấu hình `.env`.

---

## Đáp án Bài 5

```js
// components/SideMenu.js
export class SideMenu {
  constructor(page) {
    this.page = page;
    this.root = page.locator('#side-menu');
  }

  // PageClass là class (giá trị), cần có static MENU_NAME
  async goTo(PageClass) {
    if (!PageClass.MENU_NAME) {
      throw new Error(`${PageClass.name} thiếu static MENU_NAME`);
    }
    await this.root.getByRole('link', { name: PageClass.MENU_NAME }).first().click();
    return new PageClass(this.page);
  }
}
```

```js
// pages/DashboardPage.js
import { expect } from '@playwright/test';
import { BasePage } from './BasePage.js';
import { SideMenu } from '../components/SideMenu.js';

export class DashboardPage extends BasePage {
  static PATH = '/admin/';
  static MENU_NAME = 'Dashboard';

  constructor(page) {
    super(page);
    this.sideMenu = new SideMenu(page);          // composition: Dashboard "có một" SideMenu
  }

  async open() {
    await super.open(DashboardPage.PATH);
  }

  async expectLoaded() {
    await expect(this.page).toHaveURL(/\/admin\/?$/);
    await expect(this.page).toHaveTitle(/Dashboard/);
  }
}
```

```js
// pages/CustomersPage.js
import { expect } from '@playwright/test';
import { BasePage } from './BasePage.js';
import { SideMenu } from '../components/SideMenu.js';

export class CustomersPage extends BasePage {
  static PATH = '/admin/clients';
  static MENU_NAME = 'Customers';

  constructor(page) {
    super(page);
    this.sideMenu = new SideMenu(page);
    this.table = page.locator('table#clients');
    this.searchInput = page.locator('input[type="search"][aria-controls="clients"]');
    this.newCustomerLink = page.getByRole('link', { name: 'New Customer' });
  }

  async open() {
    await super.open(CustomersPage.PATH);
  }

  async expectLoaded() {
    await expect(this.page).toHaveURL(/\/admin\/clients/);
    await expect(this.table).toBeVisible();
    await expect(this.newCustomerLink).toBeVisible();
  }

  async search(term) {
    await this.searchInput.fill(term);
  }
}
```

```js
// pages/TicketsPage.js
import { expect } from '@playwright/test';
import { BasePage } from './BasePage.js';
import { SideMenu } from '../components/SideMenu.js';

export class TicketsPage extends BasePage {
  static PATH = '/admin/tickets';
  static MENU_NAME = 'Support';

  constructor(page) {
    super(page);
    this.sideMenu = new SideMenu(page);
  }

  async open() {
    await super.open(TicketsPage.PATH);
  }

  async expectLoaded() {
    await expect(this.page).toHaveURL(/\/admin\/tickets/);
  }
}
```

`BasePage`, `LoginPage` dùng lại từ Bài 4 (`LoginPage.login()` trả về `DashboardPage` — giờ đã có `sideMenu`).

```js
// tests/navigation.spec.js
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage.js';
import { CustomersPage } from '../pages/CustomersPage.js';
import { TicketsPage } from '../pages/TicketsPage.js';
import { requireEnv } from '../utils/env.js';

async function loginAsAdmin(page) {
  const loginPage = new LoginPage(page);
  await loginPage.open();
  const dashboard = await loginPage.login(requireEnv('CRM_USER'), requireEnv('CRM_PASSWORD'));
  await dashboard.expectLoaded();
  return dashboard;
}

const menuPages = [CustomersPage, TicketsPage];

for (const PageClass of menuPages) {
  test(`menu → ${PageClass.MENU_NAME} mở đúng trang / opens ${PageClass.name}`, async ({ page }) => {
    const dashboard = await loginAsAdmin(page);
    const target = await dashboard.sideMenu.goTo(PageClass);   // trả về instance đúng loại
    await target.expectLoaded();                               // đa hình
  });
}

test('Customers: tìm chuỗi không tồn tại / search for a unique non-existing term', async ({ page }) => {
  const dashboard = await loginAsAdmin(page);
  const customers = await dashboard.sideMenu.goTo(CustomersPage);
  await customers.expectLoaded();

  const term = `pw-course-${Date.now()}`;
  await customers.search(term);

  await expect(customers.searchInput).toHaveValue(term);
  await expect(customers.table).not.toContainText(term);       // chỉ đọc, không tạo dữ liệu
});
```

**Giải thích / Explanation**
1. **Composition, không phải kế thừa:** `DashboardPage` *có một* menu, chứ không *là một* menu. Trang Login **không có** menu,
   nên đặt menu vào `BasePage` sẽ sai cho `LoginPage`. Tách `SideMenu` thành component giúp mọi trang sau đăng nhập ghép vào
   bằng một dòng `this.sideMenu = new SideMenu(page)`.
2. **Không vòng import:** `SideMenu` nhận `PageClass` làm **tham số** thay vì import `CustomersPage`… → thêm trang mới không
   cần sửa `SideMenu` (*Open/Closed*).
3. **Đa hình:** vòng `for` sinh test cho mọi class; mỗi class tự định nghĩa `MENU_NAME`, `PATH`, `expectLoaded()`.
4. **`static` field làm metadata:** `MENU_NAME`/`PATH` thuộc về *loại* trang, không thuộc instance.
5. **`.first()` trong `#side-menu`:** tên link có thể kèm icon/khoảng trắng hoặc trùng ở submenu; giới hạn phạm vi trong `#side-menu`
   và lấy phần tử đầu là thoả hiệp hợp lý — nếu có nhiều link khớp, nên xem DOM và dùng `exact: true`.
6. **An toàn với site dùng chung:** test tìm kiếm chỉ đọc; chuỗi tìm duy nhất (`Date.now()`) nên chắc chắn không có trong bảng.
   Lưu ý: assertion `not.toContainText` cũng đúng ngay cả trước khi bảng lọc xong — đây là kiểm tra "an toàn", không phải
   kiểm tra mạnh. Kiểm tra mạnh hơn (tạo khách hàng `pw-course-...`, tìm thấy, rồi xoá) sẽ học ở bài 9–10.
7. Login UI lặp lại ở mỗi test là chấp nhận được ở bài này; bài 10–11 thay bằng fixture + storage state.
8. Khi nào tách component? Khi một khối UI (menu, header, modal, bảng có phân trang) **xuất hiện ở nhiều trang** hoặc đủ phức tạp
   để có method riêng.
