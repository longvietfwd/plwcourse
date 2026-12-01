# 5. Thực hành / Practice — Bài 10 (Phần A): Page Object Model

> Quy ước chung / Conventions:
> - `playwright.config.ts` có `use: { baseURL: 'https://crm.anhtester.com' }`.
> - Tài khoản đọc từ `process.env.CRM_USER` / `process.env.CRM_PASSWORD` — **không** viết thẳng vào code.
> - Demo dùng chung: dữ liệu tạo ra phải **duy nhất** (`Date.now()` / faker) và **được dọn dẹp**.
> - Trang Forgot Password: **chỉ** dùng email không tồn tại — không bao giờ gửi reset cho admin thật.
> - 🔎 Các selector không có trong danh sách đã xác minh (nút trên trang Forgot Password, link Delete trong bảng, nút Save) — hãy kiểm tra DOM bằng DevTools/`npx playwright codegen` trước.

[⬅ Quay lại bài học / Back to lesson](./README.md)

---

## Mục lục / Table of contents

- [Bài 1 — Junior: LoginPage đầu tiên](#bài-1--junior-loginpage-đầu-tiên--your-first-loginpage)
- [Bài 2 — Junior+: ForgotPasswordPage + utils](#bài-2--junior-forgotpasswordpage--utils)
- [Bài 3 — Middle: BasePage và refactor](#bài-3--middle-basepage-và-refactor--basepage-and-refactor)
- [Bài 4 — Middle+: Component SideMenu + test theo dữ liệu](#bài-4--middle-component-sidemenu--test-theo-dữ-liệu--data-driven-menu-test)
- [Bài 5 — Senior: DataTable + NewCustomerPage + dọn dẹp](#bài-5--senior-datatable--newcustomerpage--dọn-dẹp--full-flow-with-cleanup)
- [Đáp án / Solutions](#đáp-án--solutions)

---

## Bài 1 — Junior: LoginPage đầu tiên / Your first LoginPage

**Đề bài / Task:**
1. Tạo `pages/login.page.ts` với class `LoginPage` gồm locator: `heading`, `emailInput`, `passwordInput`, `rememberMeCheckbox`, `loginButton`, `forgotPasswordLink`; method `goto()` và `login(email, password)`.
2. Tạo `tests/crm/login.spec.ts` có 2 test:
   - Đăng nhập đúng ⇒ title "Dashboard".
   - Sai mật khẩu ⇒ vẫn ở URL `/admin/authentication` và heading "Login" còn hiển thị.

**Gợi ý / Hint:** dùng `getByLabel('Email Address')`, `getByRole('button', { name: 'Login' })`. Assertion đặt trong test.

**Tiêu chí đạt / Done when:**
- Test **không** chứa selector nào (`page.locator`, `getByLabel`...) — mọi thứ qua `LoginPage`.
- Không có `waitForTimeout`; không có email/mật khẩu viết cứng.
- `2 passed`.

---

## Bài 2 — Junior+: ForgotPasswordPage + utils

**Đề bài / Task:**
1. Tạo `utils/test-data.ts` có hàm `uniqueEmail(prefix?: string): string` trả về email `@example.com` duy nhất.
2. Tạo `pages/forgot-password.page.ts` (`url`, `emailInput`, `submitButton`, `alert`, `goto()`, `requestReset(email)`).
3. Viết `tests/crm/forgot-password.spec.ts`:
   - Từ LoginPage bấm "Forgot Password?" ⇒ URL kết thúc `/admin/authentication/forgot_password`.
   - Gửi yêu cầu với email **không tồn tại** ⇒ khối thông báo hiển thị.

**Gợi ý / Hint:** ``new RegExp(`${forgotPage.url}$`)``; nhớ xác minh tên nút gửi trên DOM.

**Tiêu chí đạt / Done when:**
- Email dùng trong test do `uniqueEmail()` sinh ra, không bao giờ là `CRM_USER`.
- `ForgotPasswordPage` không chứa `expect`.
- `2 passed`.

---

## Bài 3 — Middle: BasePage và refactor / BasePage and refactor

**Đề bài / Task:**
1. Tạo `pages/base.page.ts`: `abstract class BasePage` có `abstract url`, `protected abstract readyLocator`, `goto()` (điều hướng + chờ sẵn sàng), `waitUntilReady()`.
2. Refactor `LoginPage`, `ForgotPasswordPage` kế thừa `BasePage` (xoá `goto()` trùng lặp).
3. Tạo `DashboardPage extends BasePage` với `url = '/admin/'` và `readyLocator` là `#side-menu`.
4. Tạo `utils/env.ts` với `requireEnv(name)` và dùng nó trong test.
5. Các test Bài 1, 2 vẫn chạy pass, thêm test: đăng nhập đúng rồi `new DashboardPage(page).waitUntilReady()`.

**Gợi ý / Hint:** gọi `super(page)` đầu constructor; `readyLocator` gán sau `super`.

**Tiêu chí đạt / Done when:**
- Không còn method `goto()` nào trong lớp con.
- `new BasePage(page)` báo lỗi TypeScript (vì `abstract`).
- Xoá `CRM_USER` khỏi `.env` ⇒ test fail với thông báo rõ ràng từ `requireEnv`.

---

## Bài 4 — Middle+: Component SideMenu + test theo dữ liệu / Data-driven menu test

**Đề bài / Task:**
1. Tạo `components/side-menu.component.ts`: type `MenuItem` (union các tên menu CRM), class `SideMenu` với `root`, `item(name)`, `open(name)`.
2. Tạo `pages/authenticated.page.ts`: `abstract class AuthenticatedPage extends BasePage` có `sideMenu`. Cho `DashboardPage` kế thừa lớp này.
3. Viết test **theo dữ liệu** (data-driven) cho 3 mục: `Dashboard → /admin/`, `Customers → /admin/clients`, `Support → /admin/tickets`. Mỗi mục là một test riêng (tên test chứa tên menu).
4. Thêm test kiểm tra side menu hiển thị đủ 14 mục cấp 1 theo đúng thứ tự.

**Gợi ý / Hint:** `for (const { item, url } of cases) { test(...) }`; `toHaveText([...])` hoặc `toContainText([...])` trên locator nhiều phần tử.

**Tiêu chí đạt / Done when:**
- `sideMenu.open('Customer')` (thiếu "s") bị TypeScript báo lỗi.
- 4 test pass, report hiển thị 3 tên test khác nhau cho 3 mục menu.
- Component không gọi `page.goto` và mọi locator tìm trong `root`.

---

## Bài 5 — Senior: DataTable + NewCustomerPage + dọn dẹp / Full flow with cleanup

**Đề bài / Task:**
1. Tạo `components/data-table.component.ts`: `DataTable(page, tableId)` với `root`, `searchInput`, `rows`, `headers`, `search()`, `rowContaining()`, `columnIndex()`, `cell()`, `deleteRow()`.
2. Tạo `CustomersPage extends AuthenticatedPage` (`url = '/admin/clients'`, `table`, `newCustomerLink`, `openNewCustomerForm()` trả về `NewCustomerPage`).
3. Tạo `NewCustomerPage extends AuthenticatedPage` (`url = '/admin/clients/client'`, `companyInput`, `phoneInput`, `cityInput`, `saveButton`, `fill(data)`, `save()`).
4. `utils/test-data.ts`: `buildCustomer(overrides?)` dùng faker + timestamp, tiền tố `PW`.
5. Test: đăng nhập → tạo customer → về danh sách, tìm kiếm → kiểm tra ô **Phone** của đúng dòng bằng tên cột → **dọn dẹp trong `afterEach`** (chạy cả khi test fail).
6. Viết 3–5 dòng giải thích: assertion nào nằm trong Page/Component, vì sao.

**Gợi ý / Hint:** biến `createdCompany` ở phạm vi `describe`, `afterEach` kiểm tra nếu có thì xoá. `page.once('dialog', d => d.accept())` trước khi click Delete.

**Tiêu chí đạt / Done when:**
- Không có chỉ số cột viết cứng; không có `waitForTimeout`.
- Sau khi chạy, tìm tên công ty trên CRM ⇒ không còn dòng nào (đã dọn).
- Test đọc như kịch bản nghiệp vụ, kỳ vọng nghiệp vụ nằm trong test.

---

# Đáp án / Solutions

## Đáp án Bài 1 / Solution 1

```ts
// pages/login.page.ts
import { type Page, type Locator } from '@playwright/test';

export class LoginPage {
  readonly url = '/admin/authentication';
  readonly heading: Locator;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly rememberMeCheckbox: Locator;
  readonly loginButton: Locator;
  readonly forgotPasswordLink: Locator;

  constructor(readonly page: Page) {
    this.heading = page.getByRole('heading', { name: 'Login' });
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.rememberMeCheckbox = page.getByLabel('Remember me');
    this.loginButton = page.getByRole('button', { name: 'Login' });
    this.forgotPasswordLink = page.getByRole('link', { name: 'Forgot Password?' });
  }

  async goto() {
    await this.page.goto(this.url);
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}
```

```ts
// tests/crm/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';

test.describe('CRM — Login', () => {
  test('đăng nhập đúng → Dashboard', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle('Dashboard');
  });

  test('sai mật khẩu → ở lại trang Login', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, `wrong-${Date.now()}`);
    await expect(page).toHaveURL(/\/admin\/authentication/);
    await expect(loginPage.heading).toBeVisible();
  });
});
```

**Giải thích / Explanation:**
- Locator là `readonly` và tạo trong constructor ⇒ một nơi duy nhất để sửa khi UI đổi.
- `login()` **không** assert ⇒ dùng được cho cả test đúng và sai (xem README mục 8).
- Mật khẩu sai sinh ngẫu nhiên ⇒ không lộ dữ liệu thật, mỗi lần chạy khác nhau.
- Kết quả: `2 passed`.

---

## Đáp án Bài 2 / Solution 2

```ts
// utils/test-data.ts
export function uniqueSuffix(): string {
  return `${Date.now()}-${Math.floor(Math.random() * 1000)}`;
}

export function uniqueEmail(prefix = 'khong-ton-tai'): string {
  return `${prefix}-${uniqueSuffix()}@example.com`;
}
```

```ts
// pages/forgot-password.page.ts
import { type Page, type Locator } from '@playwright/test';

export class ForgotPasswordPage {
  readonly url = '/admin/authentication/forgot_password';
  readonly emailInput: Locator;
  readonly submitButton: Locator;
  readonly alert: Locator;

  constructor(readonly page: Page) {
    this.emailInput = page.getByLabel('Email Address');
    this.submitButton = page.getByRole('button', { name: 'Confirm' }); // 🔎 xác minh tên nút / verify
    this.alert = page.locator('.alert');
  }

  async goto() {
    await this.page.goto(this.url);
  }

  async requestReset(email: string) {
    await this.emailInput.fill(email);
    await this.submitButton.click();
  }
}
```

```ts
// tests/crm/forgot-password.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { ForgotPasswordPage } from '../../pages/forgot-password.page';
import { uniqueEmail } from '../../utils/test-data';

test.describe('CRM — Forgot password', () => {
  test('link "Forgot Password?" mở đúng trang', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.forgotPasswordLink.click();

    const forgotPage = new ForgotPasswordPage(page);
    await expect(page).toHaveURL(new RegExp(`${forgotPage.url}$`));
    await expect(forgotPage.emailInput).toBeVisible();
  });

  test('email không tồn tại → hiển thị thông báo', async ({ page }) => {
    const forgotPage = new ForgotPasswordPage(page);
    await forgotPage.goto();
    await forgotPage.requestReset(uniqueEmail());
    await expect(forgotPage.alert).toBeVisible();
  });
});
```

**Giải thích / Explanation:**
- `uniqueEmail()` là **util** vì không cần `page` — dùng lại được ở bất kỳ test nào.
- `@example.com` là tên miền dành riêng cho ví dụ ⇒ không có hộp thư thật nào nhận thư.
- `forgotPage.url` được tái sử dụng để tạo RegExp ⇒ không lặp chuỗi URL.
- Nếu muốn kiểm tra câu chữ, thêm `await expect(forgotPage.alert).toContainText(/.../i)` sau khi đã đọc văn bản thật trên trang.
- Kết quả: `2 passed`.

---

## Đáp án Bài 3 / Solution 3

```ts
// pages/base.page.ts
import { type Page, type Locator, expect } from '@playwright/test';

export abstract class BasePage {
  abstract readonly url: string;
  protected abstract readonly readyLocator: Locator;

  constructor(readonly page: Page) {}

  async goto() {
    await this.page.goto(this.url);
    await this.waitUntilReady();
  }

  async waitUntilReady() {
    await expect(this.readyLocator).toBeVisible();
  }
}
```

```ts
// pages/login.page.ts
import { type Page, type Locator } from '@playwright/test';
import { BasePage } from './base.page';

export class LoginPage extends BasePage {
  readonly url = '/admin/authentication';
  protected readonly readyLocator: Locator;
  readonly heading: Locator;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly rememberMeCheckbox: Locator;
  readonly loginButton: Locator;
  readonly forgotPasswordLink: Locator;

  constructor(page: Page) {
    super(page);
    this.heading = page.getByRole('heading', { name: 'Login' });
    this.readyLocator = this.heading;
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.rememberMeCheckbox = page.getByLabel('Remember me');
    this.loginButton = page.getByRole('button', { name: 'Login' });
    this.forgotPasswordLink = page.getByRole('link', { name: 'Forgot Password?' });
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}
```

```ts
// pages/forgot-password.page.ts
import { type Page, type Locator } from '@playwright/test';
import { BasePage } from './base.page';

export class ForgotPasswordPage extends BasePage {
  readonly url = '/admin/authentication/forgot_password';
  protected readonly readyLocator: Locator;
  readonly emailInput: Locator;
  readonly submitButton: Locator;
  readonly alert: Locator;

  constructor(page: Page) {
    super(page);
    this.emailInput = page.getByLabel('Email Address');
    this.readyLocator = this.emailInput;
    this.submitButton = page.getByRole('button', { name: 'Confirm' }); // 🔎 verify
    this.alert = page.locator('.alert');
  }

  async requestReset(email: string) {
    await this.emailInput.fill(email);
    await this.submitButton.click();
  }
}
```

```ts
// pages/dashboard.page.ts
import { type Page, type Locator } from '@playwright/test';
import { BasePage } from './base.page';

export class DashboardPage extends BasePage {
  readonly url = '/admin/';
  protected readonly readyLocator: Locator;

  constructor(page: Page) {
    super(page);
    this.readyLocator = page.locator('#side-menu');
  }
}
```

```ts
// utils/env.ts
export function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) {
    throw new Error(`Thiếu biến môi trường ${name} / Missing env var ${name}`);
  }
  return value;
}
```

```ts
// tests/crm/login.spec.ts (bổ sung / addition)
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { DashboardPage } from '../../pages/dashboard.page';
import { requireEnv } from '../../utils/env';

test('đăng nhập đúng → Dashboard sẵn sàng', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();                                   // goto() kế thừa + tự chờ heading
  await loginPage.login(requireEnv('CRM_USER'), requireEnv('CRM_PASSWORD'));

  const dashboard = new DashboardPage(page);
  await dashboard.waitUntilReady();
  await expect(page).toHaveTitle('Dashboard');
});
```

**Giải thích / Explanation:**
- `goto()` chỉ viết **một lần** ở `BasePage`; lớp con chỉ khai báo `url` + `readyLocator` (mẫu *Template Method*).
- `readyLocator` là `protected` ⇒ test không thấy, chỉ dùng nội bộ.
- `waitUntilReady()` dùng `expect` như **sync guard**, không phải kỳ vọng nghiệp vụ — kỳ vọng "title Dashboard" vẫn ở test.
- `new BasePage(page)` ⇒ lỗi TS2511 "Cannot create an instance of an abstract class".
- Xoá `CRM_USER` ⇒ `Error: Thiếu biến môi trường CRM_USER / Missing env var CRM_USER` thay vì lỗi mơ hồ từ `fill`.

---

## Đáp án Bài 4 / Solution 4

```ts
// components/side-menu.component.ts
import { type Page, type Locator } from '@playwright/test';

export const MENU_ITEMS = [
  'Dashboard', 'Customers', 'Projects', 'Tasks', 'Contracts', 'Sales', 'Subscriptions',
  'Expenses', 'Support', 'Leads', 'Estimate Request', 'Knowledge Base', 'Utilities', 'Reports',
] as const;                                                  // 1

export type MenuItem = (typeof MENU_ITEMS)[number];          // 2

export class SideMenu {
  readonly root: Locator;
  readonly topLevelLinks: Locator;

  constructor(page: Page) {
    this.root = page.locator('#side-menu');
    this.topLevelLinks = this.root.locator(':scope > li > a');
  }

  item(name: MenuItem): Locator {
    return this.topLevelLinks.filter({ hasText: name }).first();
  }

  async open(name: MenuItem) {
    await this.item(name).click();
  }
}
```

```ts
// pages/authenticated.page.ts
import { type Page } from '@playwright/test';
import { BasePage } from './base.page';
import { SideMenu } from '../components/side-menu.component';

export abstract class AuthenticatedPage extends BasePage {
  readonly sideMenu: SideMenu;

  constructor(page: Page) {
    super(page);
    this.sideMenu = new SideMenu(page);
  }
}
```

```ts
// pages/dashboard.page.ts
import { type Page, type Locator } from '@playwright/test';
import { AuthenticatedPage } from './authenticated.page';

export class DashboardPage extends AuthenticatedPage {
  readonly url = '/admin/';
  protected readonly readyLocator: Locator;

  constructor(page: Page) {
    super(page);
    this.readyLocator = this.sideMenu.root;
  }
}
```

```ts
// tests/crm/side-menu.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { DashboardPage } from '../../pages/dashboard.page';
import { MENU_ITEMS, type MenuItem } from '../../components/side-menu.component';
import { requireEnv } from '../../utils/env';

const cases: { item: MenuItem; url: RegExp }[] = [           // 3
  { item: 'Dashboard', url: /\/admin\/?$/ },
  { item: 'Customers', url: /\/admin\/clients/ },
  { item: 'Support', url: /\/admin\/tickets/ },
];

test.describe('CRM — Side menu', () => {
  let dashboard: DashboardPage;

  test.beforeEach(async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(requireEnv('CRM_USER'), requireEnv('CRM_PASSWORD'));
    dashboard = new DashboardPage(page);
    await dashboard.waitUntilReady();
  });

  for (const { item, url } of cases) {                        // 4
    test(`menu "${item}" điều hướng đúng`, async ({ page }) => {
      await dashboard.sideMenu.open(item);
      await expect(page).toHaveURL(url);
    });
  }

  test('hiển thị đủ 14 mục cấp 1 theo thứ tự', async () => {
    await expect(dashboard.sideMenu.topLevelLinks).toContainText([...MENU_ITEMS]); // 5
  });
});
```

**Giải thích / Explanation:**
1. `as const` biến mảng thành tuple chỉ đọc với các giá trị literal.
2. `(typeof MENU_ITEMS)[number]` sinh union type từ mảng ⇒ **một nguồn sự thật** (single source of truth) cho cả kiểu và dữ liệu test.
3. Bảng dữ liệu test; kiểu `MenuItem` bảo vệ khỏi gõ sai.
4. Vòng `for` sinh 3 test riêng, tên khác nhau ⇒ report rõ ràng, một mục hỏng không che các mục khác.
5. `toContainText(array)` kiểm tra thứ tự và nội dung (so khớp "chứa"; dùng `toHaveText` nếu muốn khớp chặt hơn — khi đó lưu ý khoảng trắng/badge số đếm trong menu).
- Kết quả: `4 passed`. `sideMenu.open('Customer')` ⇒ lỗi TS2345.

---

## Đáp án Bài 5 / Solution 5

```ts
// components/data-table.component.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class DataTable {
  readonly root: Locator;
  readonly searchInput: Locator;
  readonly rows: Locator;
  readonly headers: Locator;

  constructor(readonly page: Page, tableId: string) {
    this.root = page.locator(`table#${tableId}`);
    this.searchInput = page.locator(`input[type="search"][aria-controls="${tableId}"]`);
    this.rows = this.root.locator('tbody tr');
    this.headers = this.root.locator('thead th');
  }

  async search(keyword: string) {
    await this.searchInput.fill(keyword);
  }

  rowContaining(text: string): Locator {
    return this.rows.filter({ hasText: text });
  }

  async columnIndex(columnName: string): Promise<number> {
    await expect(this.headers.first()).toBeVisible();
    const names = (await this.headers.allInnerTexts()).map((t) => t.trim());
    const index = names.indexOf(columnName);
    if (index === -1) throw new Error(`Không thấy cột "${columnName}". Có: ${names.join(' | ')}`);
    return index;
  }

  async cell(rowText: string, columnName: string): Promise<Locator> {
    const index = await this.columnIndex(columnName);
    return this.rowContaining(rowText).first().locator('td').nth(index);
  }

  async deleteRow(rowText: string) {
    await this.search(rowText);
    const row = this.rowContaining(rowText).first();
    await expect(row).toBeVisible();
    await row.hover();
    this.page.once('dialog', (dialog) => dialog.accept());
    await row.getByRole('link', { name: 'Delete' }).click();            // 🔎 verify in DOM
    await this.search(rowText);
    await expect(this.rowContaining(rowText)).toHaveCount(0);           // sync guard
  }
}
```

```ts
// pages/customers.page.ts
import { type Page, type Locator } from '@playwright/test';
import { AuthenticatedPage } from './authenticated.page';
import { DataTable } from '../components/data-table.component';
import { NewCustomerPage } from './new-customer.page';

export class CustomersPage extends AuthenticatedPage {
  readonly url = '/admin/clients';
  protected readonly readyLocator: Locator;
  readonly table: DataTable;
  readonly newCustomerLink: Locator;

  constructor(page: Page) {
    super(page);
    this.table = new DataTable(page, 'clients');
    this.readyLocator = this.table.root;
    this.newCustomerLink = page.getByRole('link', { name: 'New Customer' });
  }

  async openNewCustomerForm(): Promise<NewCustomerPage> {
    await this.newCustomerLink.click();
    const form = new NewCustomerPage(this.page);
    await form.waitUntilReady();
    return form;
  }
}
```

```ts
// pages/new-customer.page.ts
import { type Page, type Locator } from '@playwright/test';
import { AuthenticatedPage } from './authenticated.page';
import { type CustomerData } from '../utils/test-data';

export class NewCustomerPage extends AuthenticatedPage {
  readonly url = '/admin/clients/client';
  protected readonly readyLocator: Locator;
  readonly companyInput: Locator;
  readonly phoneInput: Locator;
  readonly cityInput: Locator;
  readonly saveButton: Locator;

  constructor(page: Page) {
    super(page);
    this.companyInput = page.locator('#company');            // label có dấu * ⇒ dùng id đã xác minh
    this.readyLocator = this.companyInput;
    this.phoneInput = page.locator('#phonenumber');
    this.cityInput = page.locator('#city');
    this.saveButton = page.getByRole('button', { name: 'Save', exact: true }).first(); // 🔎 verify
  }

  async fill(data: CustomerData) {
    await this.companyInput.fill(data.company);
    await this.phoneInput.fill(data.phone);
    await this.cityInput.fill(data.city);
  }

  async save() {
    await this.saveButton.click();
  }
}
```

```ts
// utils/test-data.ts (bổ sung / addition)
import { faker } from '@faker-js/faker';

export interface CustomerData {
  company: string;
  phone: string;
  city: string;
}

export function buildCustomer(overrides: Partial<CustomerData> = {}): CustomerData {
  return {
    company: `PW ${faker.company.name()} ${Date.now()}`,
    phone: faker.string.numeric(10),
    city: faker.location.city(),
    ...overrides,
  };
}
```

```ts
// tests/crm/customers.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { CustomersPage } from '../../pages/customers.page';
import { buildCustomer } from '../../utils/test-data';
import { requireEnv } from '../../utils/env';

test.describe('CRM — Customers', () => {
  let createdCompany: string | undefined;

  test.beforeEach(async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(requireEnv('CRM_USER'), requireEnv('CRM_PASSWORD'));
  });

  test.afterEach(async ({ page }) => {
    if (!createdCompany) return;                              // 1
    const customers = new CustomersPage(page);
    await customers.goto();
    await customers.table.deleteRow(createdCompany);
    createdCompany = undefined;
  });

  test('tạo customer mới → hiện trong danh sách với đúng số điện thoại', async ({ page }) => {
    const customer = buildCustomer();
    const customers = new CustomersPage(page);
    await customers.goto();

    const form = await customers.openNewCustomerForm();
    await form.fill(customer);
    await form.save();
    createdCompany = customer.company;                       // 2

    await expect(page).not.toHaveURL(/\/admin\/clients\/client\/?$/); // 3 — đã lưu, rời form trống

    await customers.goto();
    await customers.table.search(customer.company);
    await expect(customers.table.rowContaining(customer.company)).toHaveCount(1); // 4

    const phoneCell = await customers.table.cell(customer.company, 'Phone');
    await expect(phoneCell).toHaveText(customer.phone);      // 5
  });
});
```

**Giải thích / Explanation:**
1. `afterEach` chạy **cả khi test fail** ⇒ dữ liệu luôn được dọn; nếu test fail trước khi tạo thì bỏ qua.
2. Ghi nhận tên công ty **ngay sau khi lưu** để dọn dẹp, trước các assertion có thể fail.
3. Sau khi lưu, Perfex chuyển sang trang hồ sơ khách hàng (URL có id) ⇒ không còn ở form trống. 🔎 Hãy xác minh hành vi chuyển trang thực tế.
4. `toHaveCount(1)` trên dòng lọc theo tên duy nhất ⇒ vừa chờ DataTables lọc xong vừa kiểm tra không bị tạo trùng.
5. Ô **Phone** tìm theo **tên cột**, không theo chỉ số cứng.

**Assertion đặt ở đâu / Assertion placement:**
- Trong Page/Component chỉ có *sync guard*: `waitUntilReady()` (trang sẵn sàng), `columnIndex()` chờ header, `deleteRow()` chờ dòng biến mất — chúng đảm bảo bước tiếp theo an toàn.
- Mọi **kỳ vọng nghiệp vụ** ("customer xuất hiện đúng một lần", "số điện thoại đúng") nằm trong test ⇒ đọc test là biết tiêu chí đạt.
- `NewCustomerPage.save()` không assert "lưu thành công" ⇒ có thể tái sử dụng cho test âm (ví dụ bỏ trống Company và kỳ vọng lỗi bắt buộc).

> 💡 Ở Phần B, `beforeEach`/`afterEach` + `new XxxPage(page)` sẽ được thay bằng **fixture** gọn gàng hơn.

[⬅ Quay lại bài học / Back to lesson](./README.md) · [➡ Phỏng vấn / Interview](./phong-van.md)
