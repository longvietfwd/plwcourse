# Bài 10 (Phần A) — Page Object Model, BasePage, utils và Component Object
# Lesson 10 (Part A) — Page Object Model, BasePage, utils and Component Objects

> 🎯 **Mục tiêu / Goal:** Sau bài này, em biết tách code test thành các lớp (class) đại diện cho trang web, gom phần chung vào `BasePage`, đưa hàm tiện ích vào `utils`, tách các mảng giao diện lặp lại (menu, bảng) thành Component Object, và biết đặt assertion ở đâu cho hợp lý.
> *After this lesson you can split test code into page classes, share common logic via `BasePage`, keep helpers in `utils`, model repeated UI pieces as Component Objects, and decide where assertions belong.*

> 📌 **Lưu ý / Note:** Bài học chỉ gồm tài liệu. Code nằm trong khối code để em đọc, gõ lại và chạy trong project của riêng em.
> *This lesson is documentation only; code lives in fenced blocks for you to type and run in your own project.*
> Tài khoản CRM luôn đọc từ biến môi trường `process.env.CRM_USER` / `process.env.CRM_PASSWORD` — **không bao giờ** viết thẳng vào code.

---

## Mục lục / Table of contents

- [0. Bức tranh tổng thể / The big picture](#0-bức-tranh-tổng-thể--the-big-picture)
- [1. Vì sao cần Page Object Model / Why we need POM](#1-vì-sao-cần-page-object-model--why-we-need-pom)
- [2. Cấu trúc một Page class / Anatomy of a Page class](#2-cấu-trúc-một-page-class--anatomy-of-a-page-class)
- [3. LoginPage và ForgotPasswordPage cho CRM / LoginPage and ForgotPasswordPage for the CRM](#3-loginpage-và-forgotpasswordpage-cho-crm--loginpage-and-forgotpasswordpage-for-the-crm)
- [4. Tổ chức thư mục và quy tắc đặt tên / Folder structure and naming conventions](#4-tổ-chức-thư-mục-và-quy-tắc-đặt-tên--folder-structure-and-naming-conventions)
- [5. BasePage — gom phần chung của mọi trang / BasePage — shared logic for every page](#5-basepage--gom-phần-chung-của-mọi-trang--basepage--shared-logic-for-every-page)
- [6. utils — hàm dùng chung không cần page / utils — page-independent helpers](#6-utils--hàm-dùng-chung-không-cần-page--utils--page-independent-helpers)
- [7. Component Object — menu và bảng / Component Objects — menu and table](#7-component-object--menu-và-bảng--component-objects--menu-and-table)
- [8. Đặt Assertion ở đâu / Where to put assertions](#8-đặt-assertion-ở-đâu--where-to-put-assertions)
- [9. Tổng kết / Summary](#9-tổng-kết--summary)
- [Bài tập và phỏng vấn / Practice and interview](#bài-tập-và-phỏng-vấn--practice-and-interview)

---

## 0. Bức tranh tổng thể / The big picture

Trước khi đi vào chi tiết, thầy cho em xem "đích đến" của bài: một cấu trúc project nhỏ nhưng chuẩn mà các team thật vẫn dùng.
*Before the details, here is where we are heading: a small but realistic project layout.*

```text
Playwright-Course/
├─ pages/                         # Page Objects (1 file = 1 trang / 1 page)
│  ├─ base.page.ts                # BasePage: phần chung / shared logic
│  ├─ authenticated.page.ts       # Trang sau đăng nhập (có side menu) / logged-in pages
│  ├─ login.page.ts               # LoginPage
│  ├─ forgot-password.page.ts     # ForgotPasswordPage
│  ├─ dashboard.page.ts           # DashboardPage
│  └─ customers.page.ts           # CustomersPage (danh sách khách hàng)
├─ components/                    # Component Objects (mảng UI lặp lại / reusable UI parts)
│  ├─ side-menu.component.ts
│  └─ data-table.component.ts
├─ utils/                         # Hàm thuần, không cần page / pure helpers
│  ├─ env.ts
│  └─ test-data.ts
└─ tests/
   └─ crm/
      ├─ login.spec.ts
      ├─ forgot-password.spec.ts
      └─ customers.spec.ts
```

| Lớp / Layer | Trả lời câu hỏi / Answers the question | Biết về `page`? / Knows `page`? |
|---|---|---|
| `tests/` | **Kiểm tra cái gì?** — kịch bản và kỳ vọng / *What do we verify?* | Có (qua Page Object) |
| `pages/` | **Trang này làm được gì?** — hành động nghiệp vụ / *What can this page do?* | Có |
| `components/` | **Mảng UI lặp lại này làm được gì?** / *What can this reusable widget do?* | Có (qua `Locator` gốc) |
| `utils/` | **Tính toán/sinh dữ liệu gì?** / *What data/calculation is needed?* | **Không** / *No* |

> Các ví dụ dùng `page.goto('/admin/...')` (đường dẫn tương đối) — giả định `playwright.config.ts` có `use: { baseURL: 'https://crm.anhtester.com' }`.
> *Examples use relative URLs and assume `baseURL` is set to the CRM.*

---

## 1. Vì sao cần Page Object Model / Why we need POM

### 1.1 Kiến thức nền tảng / Foundations

**Page Object Model (POM)** là một *mẫu thiết kế* (design pattern): mỗi trang (hoặc mảng giao diện) của ứng dụng được biểu diễn bằng **một class**. Class đó chứa (1) các **locator** của trang và (2) các **hành động** (method) người dùng có thể làm trên trang. File test chỉ gọi các method đó, không đụng trực tiếp vào selector.
*Page Object Model is a design pattern where each page (or UI area) is represented by a class that holds its locators and user actions; tests call those methods instead of touching selectors directly.*

🏠 **Ví dụ đời thường / Daily-life analogy:** Em đi nhà hàng. Em (test) chỉ cần nói với phục vụ (Page Object): "Cho anh một phở bò". Em **không** cần biết bếp đặt nồi ở đâu, gia vị ở ngăn nào (selector). Nếu nhà hàng sắp xếp lại bếp (UI đổi), chỉ phục vụ/bếp phải học lại — thực đơn của em vẫn y nguyên.
*You (the test) order from the waiter (the Page Object). You don't care where the pots are (selectors). If the kitchen is rearranged (UI changes), only the staff adapt; your order stays the same.*

**Vấn đề POM giải quyết / Problems POM solves:**

| Vấn đề khi không có POM / Problem without POM | POM giúp gì / How POM helps |
|---|---|
| Cùng một selector `#email` lặp lại ở 30 file test | Khai báo **một lần** trong `LoginPage` |
| UI đổi label "Email Address" → "Email" ⇒ sửa 30 file | Sửa **1 dòng** trong Page Object |
| Test dài, khó đọc: toàn `fill`, `click`, selector | Test đọc như kịch bản: `loginPage.login(user, pass)` |
| Người mới không biết bước đăng nhập gồm những gì | Method có tên rõ ràng = tài liệu sống / *living documentation* |
| Copy–paste logic chờ (wait) khắp nơi, chỗ có chỗ không | Logic chờ đặt một chỗ, mọi test hưởng lợi |

**Phân biệt với khái niệm dễ nhầm / Don't confuse with:**

| Khái niệm / Concept | Là gì / What it is | Khác POM thế nào / Difference from POM |
|---|---|---|
| **Page Object** | Class đại diện cho 1 trang | — |
| **Component Object** | Class đại diện cho 1 *mảng UI lặp lại* (menu, bảng, modal) | Nhỏ hơn trang; được *nhúng* vào nhiều Page Object |
| **Fixture** (Phần B) | Cơ chế Playwright *chuẩn bị & dọn dẹp* đối tượng cho test | Fixture **tạo ra** Page Object cho em; POM là **bản thân** class đó |
| **Helper / utils** | Hàm thuần (sinh email, format ngày) | Không gắn với trang nào, không cần `page` |
| **Screenplay pattern** | Mẫu khác: Actor – Task – Question | Phức tạp hơn; POM phổ biến hơn trong Playwright |

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

POM không phải là "cú pháp" mới — nó dùng **class** của JavaScript/TypeScript (đã học ở Bài 5, Bài 7). Ta so sánh ba mức độ để thấy lợi ích.
*POM is not new syntax — it uses JS/TS classes. Let's compare three maturity levels.*

**Ví dụ 1 (đơn giản) — Test "trần", chưa có POM / Raw test without POM**

```ts
import { test, expect } from '@playwright/test';

test('đăng nhập thành công / login succeeds', async ({ page }) => {
  await page.goto('/admin/authentication');                                    // 1
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);          // 2
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);           // 3
  await page.getByRole('button', { name: 'Login' }).click();                   // 4
  await expect(page).toHaveTitle('Dashboard');                                 // 5
});
```

1. Mở trang đăng nhập CRM. *Open the CRM login page.*
2. Điền email từ biến môi trường (dấu `!` báo TypeScript "chắc chắn có giá trị"). *Fill email from env.*
3. Điền mật khẩu. *Fill password.*
4. Bấm nút "Login". *Click Login.*
5. Kỳ vọng tiêu đề tab là "Dashboard". *Expect the Dashboard title.*

✅ **Kết quả / Result:** `1 passed`. Chạy tốt — nhưng nếu có 20 test cần đăng nhập, 4 dòng 1–4 sẽ bị copy 20 lần.

**Ví dụ 2 (trung bình) — Gom vào hàm / Extract a function**

```ts
import { test, expect, type Page } from '@playwright/test';

async function login(page: Page, email: string, password: string) {          // 1
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(email);
  await page.getByLabel('Password').fill(password);
  await page.getByRole('button', { name: 'Login' }).click();
}

test('đăng nhập thành công', async ({ page }) => {
  await login(page, process.env.CRM_USER!, process.env.CRM_PASSWORD!);       // 2
  await expect(page).toHaveTitle('Dashboard');
});
```

1. Hàm `login` nhận `page` và dữ liệu đăng nhập. *A reusable function.*
2. Test gọn hơn. *Shorter test.*

✅ **Kết quả / Result:** `1 passed`. Tốt hơn, nhưng locator vẫn nằm rải rác trong từng hàm; muốn kiểm tra "ô Email có hiển thị không" thì lại phải viết `page.getByLabel('Email Address')` lần nữa.

**Ví dụ 3 (nâng cao) — Page Object thật sự / A real Page Object**

```ts
// pages/login.page.ts
import { type Page, type Locator } from '@playwright/test';

export class LoginPage {
  readonly emailInput: Locator;                                    // 1
  readonly passwordInput: Locator;
  readonly loginButton: Locator;

  constructor(private readonly page: Page) {                       // 2
    this.emailInput = page.getByLabel('Email Address');            // 3
    this.passwordInput = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {                                                   // 4
    await this.page.goto('/admin/authentication');
  }

  async login(email: string, password: string) {                  // 5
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

test('đăng nhập thành công', async ({ page }) => {
  const loginPage = new LoginPage(page);                                       // 6
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await expect(page).toHaveTitle('Dashboard');
});
```

1. Khai báo các locator là thuộc tính `readonly` — không ai gán đè được. *Locators as readonly fields.*
2. `private readonly page: Page` là "parameter property" của TypeScript: vừa khai báo vừa gán `this.page`. *TS parameter property.*
3. Tạo locator ngay trong constructor. Locator **lười** (lazy): chưa tìm phần tử cho tới khi dùng. *Locators are lazy.*
4. `goto()` dùng đường dẫn tương đối — Playwright ghép với `baseURL`. *Relative URL + baseURL.*
5. Hành động nghiệp vụ `login`. *A business-level action.*
6. Test tạo Page Object và gọi method. *Test creates and uses the page object.*

✅ **Kết quả / Result:** `1 passed`. Nếu ngày mai label đổi thành "Email", em chỉ sửa **một dòng** ở số 3.

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Tình huống: team có 3 test đều đi qua trang Login của CRM (đăng nhập đúng, sai mật khẩu, vào trang Customers).

❌ **Code chưa tốt / Bad:**

```ts
test('login ok', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.locator('#email').fill(process.env.CRM_USER!);
  await page.locator('#password').fill(process.env.CRM_PASSWORD!);
  await page.locator('button[type="submit"]').click();
  await expect(page).toHaveTitle('Dashboard');
});

test('login sai mật khẩu', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.locator('#email').fill(process.env.CRM_USER!);
  await page.locator('#password').fill('wrong-password');
  await page.locator('button[type="submit"]').click();
  await expect(page).toHaveURL(/authentication/);
});

test('mở Customers', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.locator('#email').fill(process.env.CRM_USER!);
  await page.locator('#password').fill(process.env.CRM_PASSWORD!);
  await page.locator('button[type="submit"]').click();
  await page.locator('#side-menu > li > a[href*="clients"]').click();
  await expect(page).toHaveURL(/\/admin\/clients/);
});
```

Vì sao chưa tốt / Why bad: URL đầy đủ lặp lại 3 lần; selector CSS lặp lại 10 lần; đọc test không thấy "ý định" (intent), chỉ thấy thao tác máy móc. UI đổi một chút là phải sửa nhiều nơi.

✅ **Code tốt / Good:**

```ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { DashboardPage } from '../../pages/dashboard.page';

test.describe('CRM Login', () => {
  test('đăng nhập đúng → vào Dashboard', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle('Dashboard');
  });

  test('sai mật khẩu → vẫn ở trang Login', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, `wrong-${Date.now()}`);
    await expect(page).toHaveURL(/\/admin\/authentication/);
  });

  test('từ Dashboard mở Customers', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    const dashboard = new DashboardPage(page);
    await dashboard.sideMenu.open('Customers');      // Component Object — xem mục 7
    await expect(page).toHaveURL(/\/admin\/clients/);
  });
});
```

Vì sao tốt / Why good: đọc như kịch bản nghiệp vụ; locator thân thiện người dùng (`getByLabel`, `getByRole`) chỉ nằm trong Page Object; đổi UI chỉ sửa một chỗ.

### 1.4 Best Practices

**Lỗi người mới hay gặp / Common beginner mistakes**

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| Tạo Page Object nhưng test vẫn gọi `page.locator('#email')` trực tiếp | Mọi tương tác UI đi qua Page Object |
| Một class `AllPages` chứa locator của cả hệ thống (God object) | 1 class = 1 trang / 1 component |
| Method kiểu `clickButton1()`, `fillInput2()` | Đặt tên theo nghiệp vụ: `login()`, `searchCustomer()` |
| Dùng POM cho script thử nghiệm chạy 1 lần | POM có giá trị khi có lặp lại; prototype nhanh thì chưa cần |

**Senior để ý gì / What seniors watch for**
- Page Object có **API nghiệp vụ** (business API), không phải bản sao của DOM.
- Không "nuốt" lỗi bằng `try/catch` trong Page Object — test phải fail rõ ràng.
- Không lưu *trạng thái* (state) như "đã đăng nhập chưa" trong biến của Page Object; trạng thái thật nằm ở trình duyệt.

**Tối ưu & bảo trì / Optimizing & maintainability**
- Ưu tiên locator theo vai trò/nhãn (`getByRole`, `getByLabel`) ⇒ ít vỡ khi đổi CSS.
- Giữ Page Object **mỏng** (thin): chỉ locator + hành động; logic dữ liệu đưa sang `utils`.

---

## 2. Cấu trúc một Page class / Anatomy of a Page class

### 2.1 Kiến thức nền tảng / Foundations

Một Page class chuẩn có **4 phần**:
*A standard page class has four parts:*

| # | Phần / Part | Vai trò / Role |
|---|---|---|
| 1 | `import` | Lấy kiểu `Page`, `Locator` (và `expect` nếu cần) từ `@playwright/test` |
| 2 | **Thuộc tính locator** / *Locator fields* | "Danh bạ" các phần tử của trang |
| 3 | **constructor** | Nhận `page`, khởi tạo locator |
| 4 | **Method hành động** / *Action methods* | `goto()`, `login()`, `search()`... — luôn `async` |

🏠 **Ví dụ đời thường:** Page class giống **tờ hướng dẫn sử dụng máy giặt**: phần đầu là "các nút trên máy" (locator), phần sau là "cách giặt đồ len", "cách vắt" (method). Người dùng chỉ đọc phần cách làm.
*Like a washing machine manual: a list of buttons (locators) and procedures (methods).*

**Locator vs ElementHandle — đừng nhầm / Don't confuse:**

| | `Locator` | `ElementHandle` (cũ / legacy) |
|---|---|---|
| Khi nào tìm phần tử | Mỗi lần dùng (lazy, luôn "tươi") | Ngay lúc gọi, có thể "cũ" (stale) |
| Auto-wait | Có | Hạn chế |
| Dùng trong POM | ✅ Nên dùng | ❌ Tránh |

**Thuộc tính vs getter vs method trả Locator / Field vs getter vs locator-returning method:**

| Cách viết / Style | Ví dụ | Dùng khi / Use when |
|---|---|---|
| Thuộc tính `readonly` | `readonly loginButton: Locator` | Phần tử cố định |
| Method có tham số | `rowByCompany(name: string): Locator` | Phần tử phụ thuộc dữ liệu (tên menu, dòng trong bảng) |
| Getter | `get errorAlert() { return ... }` | Tương đương thuộc tính, viết gọn |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — Khung tối thiểu / Minimal skeleton**

```ts
import { type Page, type Locator } from '@playwright/test';   // 1

export class DashboardPage {                                   // 2
  readonly customersLink: Locator;                             // 3

  constructor(readonly page: Page) {                           // 4
    this.customersLink = page.locator('#side-menu').getByRole('link', { name: 'Customers' }); // 5
  }

  async goto() {                                               // 6
    await this.page.goto('/admin/');
  }
}
```

1. `type` import: chỉ lấy kiểu, không sinh code JS. *Type-only import.*
2. `export` để file test import được. *Exported for tests.*
3. Khai báo thuộc tính locator. *Locator field.*
4. `readonly page` (public) — test có thể dùng `dashboard.page` khi cần. *Public readonly page.*
5. Gán locator: link "Customers" bên trong side menu. *Assign locator.*
6. Method điều hướng. *Navigation method.*

✅ **Kết quả / Result:** `await new DashboardPage(page).goto()` mở `https://crm.anhtester.com/admin/` (nếu đã đăng nhập sẽ thấy title "Dashboard").

**Ví dụ 2 (trung bình) — Locator động bằng method / Dynamic locators**

```ts
import { type Page, type Locator } from '@playwright/test';

export class CustomersPage {
  readonly searchInput: Locator;
  readonly newCustomerLink: Locator;

  constructor(readonly page: Page) {
    this.searchInput = page.locator('input[type="search"][aria-controls="clients"]'); // 1
    this.newCustomerLink = page.getByRole('link', { name: 'New Customer' });         // 2
  }

  rowByCompany(company: string): Locator {                                           // 3
    return this.page.locator('#clients tbody tr').filter({ hasText: company });
  }

  async goto() {
    await this.page.goto('/admin/clients');
  }

  async search(keyword: string) {                                                    // 4
    await this.searchInput.fill(keyword);
  }
}
```

1. Ô tìm kiếm của DataTables không có label rõ ⇒ dùng CSS theo thuộc tính ổn định `aria-controls`. *Stable attribute selector.*
2. Link "New Customer" có vai trò `link`. *Role-based.*
3. Method trả về `Locator` (không `async`, không `await`) vì chỉ *mô tả* phần tử. *Sync method returning a Locator.*
4. Hành động tìm kiếm. DataTables tự lọc khi gõ. *DataTables filters on input.*

✅ **Kết quả / Result:** `await customers.search('PW Company')` ⇒ bảng `#clients` chỉ còn các dòng chứa "PW Company"; `customers.rowByCompany('PW Company')` là locator tới các dòng đó.

**Ví dụ 3 (nâng cao) — Method trả về Page Object kế tiếp / Returning the next page**

```ts
import { type Page, type Locator } from '@playwright/test';
import { DashboardPage } from './dashboard.page';

export class LoginPage {
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;

  constructor(readonly page: Page) {
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto(): Promise<this> {                                     // 1
    await this.page.goto('/admin/authentication');
    return this;
  }

  async loginAs(email: string, password: string): Promise<DashboardPage> { // 2
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
    await this.page.waitForURL('**/admin/');                        // 3
    return new DashboardPage(this.page);                            // 4
  }
}
```

```ts
const loginPage = await new LoginPage(page).goto();                 // 5
const dashboard = await loginPage.loginAs(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
await expect(dashboard.page).toHaveTitle('Dashboard');
```

1. `Promise<this>` — trả về chính đối tượng để gọi tiếp. *Return itself.*
2. `loginAs` trả về `DashboardPage` vì sau đăng nhập *đúng* ta chắc chắn sang Dashboard. *Return the next page.*
3. `waitForURL` đảm bảo điều hướng xong trước khi tạo trang kế tiếp (đây là *đồng bộ hoá*, không phải kiểm tra nghiệp vụ). *Sync point.*
4. Tạo Page Object mới dùng chung `page`. *Same page, new object.*
5. Trong test: hai dòng rõ ràng thay vì lồng `await` khó đọc. *Readable two-step usage.*

✅ **Kết quả / Result:** biến `dashboard` có kiểu `DashboardPage` (IDE gợi ý được `dashboard.customersLink`), test pass với title "Dashboard".

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Code chưa tốt / Bad — locator dạng chuỗi, method trộn lẫn:**

```ts
export class CustomersPage {
  searchSelector = 'input[type="search"]';          // chuỗi, không phải Locator
  constructor(public page: any) {}                  // any: mất gợi ý code

  async doStuff(name: string) {                     // tên vô nghĩa
    await this.page.goto('https://crm.anhtester.com/admin/clients');
    await this.page.waitForTimeout(3000);           // ❌ chờ cứng
    await this.page.fill(this.searchSelector, name);
    return await this.page.locator('#clients tbody tr').count(); // count() không auto-wait
  }
}
```

Vì sao chưa tốt: `any` mất kiểm tra kiểu; `waitForTimeout` làm test chậm mà vẫn flaky; một method làm 3 việc (điều hướng + tìm + đếm); `count()` trả về số ngay lập tức nên dễ sai khi bảng chưa lọc xong.

✅ **Code tốt / Good:**

```ts
import { type Page, type Locator } from '@playwright/test';

export class CustomersPage {
  readonly searchInput: Locator;
  readonly rows: Locator;

  constructor(readonly page: Page) {
    this.searchInput = page.locator('input[type="search"][aria-controls="clients"]');
    this.rows = page.locator('#clients tbody tr');
  }

  async goto() {
    await this.page.goto('/admin/clients');
  }

  async search(keyword: string) {
    await this.searchInput.fill(keyword);
  }
}

// trong test / in the test:
await customers.goto();
await customers.search('PW Company');
await expect(customers.rows.first()).toContainText('PW Company'); // web-first, tự chờ
```

### 2.4 Best Practices

| ❌ Lỗi / Mistake | ✅ Cách sửa / Fix |
|---|---|
| `constructor(page)` không khai kiểu | `constructor(readonly page: Page)` |
| Gọi `await` trong constructor | Constructor **không** `async`; chỉ tạo locator |
| Method trả `Locator` mà đánh `async` | Bỏ `async`; chỉ method *làm hành động* mới `async` |
| URL tuyệt đối trong `goto()` | Đường dẫn tương đối + `baseURL` ⇒ đổi môi trường (dev/staging) dễ |
| Quên `await` khi gọi method | Bật ESLint rule `@typescript-eslint/no-floating-promises` |

**Senior để ý:** thứ tự cố định trong class (locator → constructor → điều hướng → hành động → truy vấn) giúp cả team đọc nhanh; Page Object không được phụ thuộc vào thứ tự chạy test.

---

## 3. LoginPage và ForgotPasswordPage cho CRM / LoginPage and ForgotPasswordPage for the CRM

### 3.1 Kiến thức nền tảng / Foundations

Trang đăng nhập CRM (`/admin/authentication`) có:
- Heading "Login"; ô **Email Address** (`#email`), **Password** (`#password`); checkbox **Remember me** (`#remember`); nút **Login**;
- Link **Forgot Password?** dẫn tới `/admin/authentication/forgot_password`.
- Đăng nhập đúng ⇒ URL `https://crm.anhtester.com/admin/`, title "Dashboard".

Trang **Quên mật khẩu** (`/admin/authentication/forgot_password`) có một ô Email và một nút gửi yêu cầu.
*The forgot-password page has an email field and a submit button.*

> ⚠️ **An toàn trên demo dùng chung / Safety on a shared demo:** KHÔNG BAO GIỜ gửi yêu cầu reset cho email admin thật. Ta luôn dùng một email **không tồn tại**, sinh ngẫu nhiên, ví dụ `khong-ton-tai-1732650000000@example.com`. Như vậy ta kiểm tra được luồng "email không tồn tại" mà không gây ảnh hưởng gì.
> *Never trigger a reset for the real admin. Always use a random, non-existent email.*

> 🔎 **Cần kiểm tra DOM / Verify in DOM:** Tên nút trên trang Forgot Password và câu thông báo lỗi chưa nằm trong danh sách đã xác minh. Thầy dùng tên phổ biến của Perfex CRM (nút **"Confirm"**, thông báo trong khối `.alert`). Em mở DevTools hoặc `npx playwright codegen` để xác nhận trước khi chạy, và chỉ cần sửa **một chỗ** trong Page Object nếu khác. Đây cũng chính là lợi ích của POM!
> *The button name and error text on the forgot page are not pre-verified — confirm them once; POM means you fix one line.*

**Hai trang, hai Page Object — vì sao không gộp? / Why two classes?**

| | LoginPage | ForgotPasswordPage |
|---|---|---|
| URL | `/admin/authentication` | `/admin/authentication/forgot_password` |
| Hành động | `login()`, `openForgotPassword()` | `requestReset()` |
| Lý do tách | Mỗi trang thay đổi độc lập; gộp lại thì class phình to, khó tìm | |

> Ở mục này hai class đứng độc lập cho dễ hiểu; ở [mục 5](#5-basepage--gom-phần-chung-của-mọi-trang--basepage--shared-logic-for-every-page) ta sẽ cho chúng kế thừa `BasePage`.

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — LoginPage đầy đủ / Complete LoginPage**

```ts
// pages/login.page.ts
import { type Page, type Locator } from '@playwright/test';

export class LoginPage {
  readonly url = '/admin/authentication';                                   // 1
  readonly heading: Locator;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly rememberMeCheckbox: Locator;
  readonly loginButton: Locator;
  readonly forgotPasswordLink: Locator;

  constructor(readonly page: Page) {
    this.heading = page.getByRole('heading', { name: 'Login' });            // 2
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.rememberMeCheckbox = page.getByLabel('Remember me');               // 3
    this.loginButton = page.getByRole('button', { name: 'Login' });
    this.forgotPasswordLink = page.getByRole('link', { name: 'Forgot Password?' });
  }

  async goto() {
    await this.page.goto(this.url);
  }

  async login(email: string, password: string, rememberMe = false) {        // 4
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    if (rememberMe) await this.rememberMeCheckbox.check();                  // 5
    await this.loginButton.click();
  }

  async openForgotPassword() {                                              // 6
    await this.forgotPasswordLink.click();
  }
}
```

1. Lưu URL trong class để test có thể dùng lại khi `toHaveURL`. *Keep the URL in one place.*
2. Heading "Login" — dùng để xác nhận đang ở đúng trang. *Page identity.*
3. Checkbox có label ⇒ `getByLabel`. *Labelled checkbox.*
4. Tham số mặc định `rememberMe = false`. *Default parameter.*
5. `check()` an toàn hơn `click()` vì nó đảm bảo trạng thái cuối là "đã tick". *`check()` is idempotent.*
6. Hành động mở trang quên mật khẩu. *Navigate to forgot page.*

✅ **Kết quả / Result:** `await loginPage.login(user, pass)` ⇒ trình duyệt chuyển sang `/admin/`, title "Dashboard".

**Ví dụ 2 (trung bình) — ForgotPasswordPage**

```ts
// pages/forgot-password.page.ts
import { type Page, type Locator } from '@playwright/test';

export class ForgotPasswordPage {
  readonly url = '/admin/authentication/forgot_password';
  readonly emailInput: Locator;
  readonly submitButton: Locator;
  readonly alert: Locator;

  constructor(readonly page: Page) {
    this.emailInput = page.getByLabel('Email Address');                 // 1
    this.submitButton = page.getByRole('button', { name: 'Confirm' }); // 2 — xác minh tên nút / verify name
    this.alert = page.locator('.alert');                                // 3 — khối thông báo / message box
  }

  async goto() {
    await this.page.goto(this.url);
  }

  async requestReset(email: string) {                                   // 4
    await this.emailInput.fill(email);
    await this.submitButton.click();
  }
}
```

1. Ô email dùng label "Email Address" như trang Login. *Same label as login.*
2. Nút gửi; nếu DOM thật khác (ví dụ "Submit"), chỉ sửa dòng này. *Fix here if different.*
3. Perfex hiển thị thông báo trong khối `.alert` (thành công/thất bại). *Alert container.*
4. Hành động nghiệp vụ: "yêu cầu đặt lại mật khẩu cho email X". *Business action.*

✅ **Kết quả / Result:** gọi `requestReset('khong-ton-tai-...@example.com')` ⇒ trang báo lỗi email không tồn tại (khối `.alert` hiển thị), **không** có email nào được gửi tới ai.

**Ví dụ 3 (nâng cao) — Dùng cả hai trang trong test / Using both in tests**

```ts
// tests/crm/forgot-password.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { ForgotPasswordPage } from '../../pages/forgot-password.page';

test.describe('Quên mật khẩu / Forgot password', () => {
  test('link "Forgot Password?" mở đúng trang', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.openForgotPassword();                                         // 1

    const forgotPage = new ForgotPasswordPage(page);
    await expect(page).toHaveURL(new RegExp(`${forgotPage.url}$`));               // 2
    await expect(forgotPage.emailInput).toBeVisible();
  });

  test('email không tồn tại → báo lỗi, không gửi mail', async ({ page }) => {
    const forgotPage = new ForgotPasswordPage(page);
    await forgotPage.goto();

    const fakeEmail = `khong-ton-tai-${Date.now()}@example.com`;                  // 3
    await forgotPage.requestReset(fakeEmail);

    await expect(forgotPage.alert).toBeVisible();                                 // 4
    await expect(forgotPage.alert).toContainText(/not found|không tồn tại/i);     // 5 — xác minh câu chữ / verify text
  });
});
```

1. Đi từ Login sang Forgot bằng click thật — kiểm tra link hoạt động. *Real navigation.*
2. URL kết thúc bằng `forgot_password`. Tạo RegExp từ thuộc tính `url` của Page Object (không lặp chuỗi). *Reuse URL.*
3. Email ngẫu nhiên, chắc chắn không tồn tại — **an toàn** cho demo chung. *Safe random email.*
4. Có thông báo hiển thị. *Message appears.*
5. Câu chữ cụ thể — regex linh hoạt; em chỉnh theo văn bản thật trên CRM. *Adjust to real text.*

✅ **Kết quả / Result:** `2 passed` (sau khi đã xác minh tên nút và câu thông báo).

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Code chưa tốt / Bad:**

```ts
test('forgot password', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication/forgot_password');
  await page.fill('#email', process.env.CRM_USER!);    // ❌ gửi reset cho ADMIN THẬT!
  await page.click('button');                          // ❌ "button" nào? trang có thể có nhiều nút
  await page.waitForTimeout(5000);                     // ❌ chờ cứng
});
```

Vì sao chưa tốt: (1) gây tác dụng phụ thật — gửi mail reset cho tài khoản admin dùng chung, làm phiền mọi người; (2) selector mơ hồ; (3) không có assertion ⇒ test "xanh" mà chẳng kiểm tra gì.

✅ **Code tốt / Good:** chính là Ví dụ 3 ở trên: email ngẫu nhiên không tồn tại, locator theo label/role trong Page Object, assertion web-first rõ ràng trong test.

### 3.4 Best Practices

- **Không** đặt email/mật khẩu mặc định trong Page Object (`login(email = 'admin@...')`) — dữ liệu nhạy cảm chỉ đến từ `process.env`.
- Kiểm tra biến môi trường sớm (xem `utils/env.ts` ở mục 6) để lỗi "quên cấu hình .env" hiện thông báo dễ hiểu.
- Test luồng âm (negative) như "sai mật khẩu" dùng dữ liệu ngẫu nhiên (`wrong-${Date.now()}`) và đừng chạy lặp hàng trăm lần — tránh làm hệ thống khoá tài khoản dùng chung.
- **Senior để ý:** các test chức năng khác *không nên* đăng nhập qua UI mỗi lần — dùng `storageState` (Phần B / Bài 11). LoginPage chủ yếu phục vụ test *của chính trang Login* và bước setup đăng nhập.

---

## 4. Tổ chức thư mục và quy tắc đặt tên / Folder structure and naming conventions

### 4.1 Kiến thức nền tảng / Foundations

Tổ chức thư mục giống **sắp xếp tủ quần áo**: áo một ngăn, quần một ngăn, phụ kiện một hộp. Khi cần thì biết ngay chỗ lấy; người khác mở tủ cũng hiểu.
*Folder structure is like organizing a wardrobe: everyone knows where to look.*

**Quy tắc đặt tên phổ biến / Common naming conventions:**

| Loại / Kind | Tên file / File name | Tên class / Class name | Ví dụ |
|---|---|---|---|
| Page Object | `kebab-case.page.ts` | `PascalCase` + `Page` | `forgot-password.page.ts` → `ForgotPasswordPage` |
| Component | `kebab-case.component.ts` | `PascalCase` (có/không hậu tố `Component`) | `side-menu.component.ts` → `SideMenu` |
| Test | `kebab-case.spec.ts` | — | `login.spec.ts` |
| Utils | `kebab-case.ts` | hàm `camelCase` | `test-data.ts` → `uniqueEmail()` |
| Locator field | `camelCase` + loại phần tử | — | `emailInput`, `loginButton`, `forgotPasswordLink` |
| Method hành động | động từ + tân ngữ | — | `login()`, `searchCustomer()`, `openForgotPassword()` |
| Method truy vấn | `get...` / `is...` | — | `getRowCount()`, `isLoggedIn()` |
| Method assertion | `expect...` | — | `expectLoaded()` (xem mục 8) |

**Phân biệt / Distinguish:** `testMatch: '**/*.spec.ts'` trong config chỉ chạy file `.spec.ts` ⇒ file trong `pages/` (đuôi `.page.ts`) **không** bị coi là test. Đó là lý do hậu tố quan trọng.
*The `.spec.ts` suffix is what Playwright runs; `.page.ts` files are never treated as tests.*

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — Import đường dẫn tương đối / Relative imports**

```ts
// tests/crm/login.spec.ts
import { LoginPage } from '../../pages/login.page';   // 1
```

1. `../../` lùi 2 cấp từ `tests/crm/` về gốc, rồi vào `pages/`. Không ghi đuôi `.ts` — Playwright tự xử lý. *Two levels up.*

✅ **Kết quả:** import thành công; nếu sai đường dẫn sẽ thấy lỗi `Cannot find module '../../pages/login.page'`.

**Ví dụ 2 (trung bình) — File "barrel" `pages/index.ts` gom export**

```ts
// pages/index.ts
export { LoginPage } from './login.page';                 // 1
export { ForgotPasswordPage } from './forgot-password.page';
export { DashboardPage } from './dashboard.page';
export { CustomersPage } from './customers.page';
```

```ts
// tests/crm/login.spec.ts
import { LoginPage, ForgotPasswordPage } from '../../pages'; // 2
```

1. Re-export từng class. *Re-export.*
2. Một dòng import nhiều class (`'../../pages'` tự hiểu là `pages/index.ts`). *Single import line.*

✅ **Kết quả:** test gọn hơn. ⚠️ Barrel quá lớn có thể gây import vòng (circular import) — giữ đơn giản.

**Ví dụ 3 (nâng cao) — Alias đường dẫn trong `tsconfig.json` / Path aliases**

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@pages/*": ["pages/*"],
      "@components/*": ["components/*"],
      "@utils/*": ["utils/*"]
    }
  }
}
```

```ts
import { LoginPage } from '@pages/login.page';          // 1
import { uniqueEmail } from '@utils/test-data';
```

1. Không còn `../../../`; di chuyển file test sang thư mục khác không phải sửa import. Playwright đọc `paths` trong `tsconfig.json` của project. *Playwright honors tsconfig paths.*

✅ **Kết quả:** import ngắn, ổn định khi đổi cấu trúc thư mục test.

### 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Chưa tốt / Bad:**

```text
tests/
├─ test1.spec.ts          # tên vô nghĩa
├─ LoginPageObject.ts     # Page Object lẫn trong thư mục test, tên lộn xộn
├─ helper.ts              # 800 dòng, chứa mọi thứ
└─ customers_TEST.spec.ts
```

✅ **Tốt / Good:** cấu trúc ở [mục 0](#0-bức-tranh-tổng-thể--the-big-picture): tách `pages/`, `components/`, `utils/`, `tests/<module>/`; tên file kebab-case + hậu tố vai trò. Khi dự án có thêm Book Management, chỉ cần thêm thư mục con theo ứng dụng:

```text
pages/
├─ crm/   login.page.ts, customers.page.ts ...
└─ book/  sign-in.page.ts, book-management.page.ts ...
tests/
├─ crm/
└─ book/
```

### 4.4 Best Practices

- Tên test mô tả **hành vi**, không mô tả **thao tác**: `'sai mật khẩu → vẫn ở trang Login'` tốt hơn `'click login button'`.
- Mỗi file Page Object chỉ export **một** class chính.
- Đừng để test import lẫn nhau (`import ... from './login.spec'`) — chỉ import từ `pages/`, `components/`, `utils/`.
- **Senior để ý:** cấu trúc phản ánh **domain nghiệp vụ** (crm/auth, crm/customers) chứ không phản ánh loại kỹ thuật (clicks/, inputs/).

---

## 5. BasePage — gom phần chung của mọi trang / BasePage — shared logic for every page

### 5.1 Kiến thức nền tảng / Foundations

**BasePage** là một class cha (thường `abstract`) chứa những gì **mọi** trang đều có: tham chiếu `page`, hàm `goto()` theo URL của trang, chờ trang tải xong, lấy tiêu đề. Các Page Object khác **kế thừa** (`extends`) BasePage.
*BasePage is an (often abstract) parent class holding what every page shares; concrete pages `extend` it.*

🏠 **Ví dụ đời thường:** Mọi căn hộ trong chung cư đều có cửa chính, công tơ điện, số phòng — đó là "BasePage". Mỗi căn có nội thất riêng — đó là LoginPage, CustomersPage.
*Every apartment shares a door and a meter (BasePage); interiors differ (concrete pages).*

**Kế thừa vs Kết hợp / Inheritance vs Composition — dễ nhầm:**

| | Kế thừa / Inheritance (`extends BasePage`) | Kết hợp / Composition (`this.sideMenu = new SideMenu(page)`) |
|---|---|---|
| Quan hệ | "LÀ MỘT" (*is-a*): CustomersPage **là một** trang | "CÓ MỘT" (*has-a*): CustomersPage **có một** side menu |
| Dùng cho | Hành vi chung *của trang* (goto, title, chờ tải) | Mảng UI lặp lại (menu, bảng, modal) |
| Nguy cơ | Cây kế thừa sâu khó hiểu | Ít rủi ro hơn |

> 💡 Quy tắc vàng / Golden rule: **BasePage mỏng, Component dày** — chỉ đưa vào BasePage thứ *thật sự mọi trang* đều có. *Keep BasePage thin; prefer composition.*

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — BasePage với `goto` dùng chung**

```ts
// pages/base.page.ts
import { type Page } from '@playwright/test';

export abstract class BasePage {                         // 1
  abstract readonly url: string;                         // 2

  constructor(readonly page: Page) {}                    // 3

  async goto() {                                         // 4
    await this.page.goto(this.url);
  }

  async title(): Promise<string> {                       // 5
    return this.page.title();
  }
}
```

```ts
// pages/login.page.ts
import { type Page, type Locator } from '@playwright/test';
import { BasePage } from './base.page';

export class LoginPage extends BasePage {                // 6
  readonly url = '/admin/authentication';                // 7
  readonly emailInput: Locator;

  constructor(page: Page) {
    super(page);                                         // 8
    this.emailInput = page.getByLabel('Email Address');
  }
}
```

1. `abstract` — không thể `new BasePage(...)`; chỉ dùng làm cha. *Cannot instantiate.*
2. `abstract url` — bắt buộc lớp con khai báo URL; quên là TypeScript báo lỗi. *Subclasses must define url.*
3. Lưu `page` dùng chung. *Shared page.*
4. `goto()` viết **một lần**, mọi trang con dùng được. *Write once.*
5. Ví dụ method truy vấn chung. *Shared query.*
6. `extends BasePage` — kế thừa. *Inherit.*
7. Lớp con cung cấp URL cụ thể. *Concrete URL.*
8. `super(page)` gọi constructor cha — **bắt buộc** trước khi dùng `this`. *Must call super first.*

✅ **Kết quả:** `await new LoginPage(page).goto()` mở `/admin/authentication` mà LoginPage không cần tự viết `goto`; `await loginPage.title()` trả về tiêu đề tab hiện tại.

**Ví dụ 2 (trung bình) — "Trang đã sẵn sàng" / A page-ready hook**

```ts
// pages/base.page.ts
import { type Page, type Locator, expect } from '@playwright/test';

export abstract class BasePage {
  abstract readonly url: string;
  protected abstract readonly readyLocator: Locator;     // 1

  constructor(readonly page: Page) {}

  async goto() {
    await this.page.goto(this.url);
    await this.waitUntilReady();                          // 2
  }

  async waitUntilReady() {                                // 3
    await expect(this.readyLocator).toBeVisible();
  }
}
```

```ts
// pages/login.page.ts
export class LoginPage extends BasePage {
  readonly url = '/admin/authentication';
  protected readonly readyLocator: Locator;
  // ... các locator khác / other locators
  constructor(page: Page) {
    super(page);
    this.readyLocator = page.getByRole('heading', { name: 'Login' });   // 4
  }
}
```

1. `protected` — chỉ class này và lớp con thấy; test không cần biết. *Hidden from tests.*
2. Sau khi điều hướng, tự chờ trang sẵn sàng. *Auto-wait for readiness.*
3. Dùng `expect(...).toBeVisible()` để *đồng bộ* — nếu trang không tải, lỗi rõ ràng "heading Login not visible". *Used as a sync guard.*
4. Mỗi trang tự chọn "dấu hiệu nhận biết" của mình. *Each page defines its own marker.*

✅ **Kết quả:** `goto()` chỉ trả về khi heading "Login" đã hiển thị ⇒ các bước sau không bị flaky.

**Ví dụ 3 (nâng cao) — Hai tầng: BasePage và AuthenticatedPage có side menu**

```ts
// pages/authenticated.page.ts
import { type Page } from '@playwright/test';
import { BasePage } from './base.page';
import { SideMenu } from '../components/side-menu.component';

export abstract class AuthenticatedPage extends BasePage {   // 1
  readonly sideMenu: SideMenu;                              // 2

  constructor(page: Page) {
    super(page);
    this.sideMenu = new SideMenu(page);                     // 3
  }
}
```

```ts
// pages/customers.page.ts
import { type Page, type Locator } from '@playwright/test';
import { AuthenticatedPage } from './authenticated.page';
import { DataTable } from '../components/data-table.component';

export class CustomersPage extends AuthenticatedPage {      // 4
  readonly url = '/admin/clients';
  protected readonly readyLocator: Locator;
  readonly table: DataTable;
  readonly newCustomerLink: Locator;

  constructor(page: Page) {
    super(page);
    this.table = new DataTable(page, 'clients');            // 5
    this.readyLocator = this.table.root;
    this.newCustomerLink = page.getByRole('link', { name: 'New Customer' });
  }
}
```

1. Lớp trung gian cho các trang **sau đăng nhập** (Login/Forgot không có side menu nên không kế thừa lớp này). *Only logged-in pages.*
2. Thuộc tính `sideMenu` — kết hợp (has-a). *Composition.*
3. Tạo Component Object (mục 7). *Create component.*
4. `CustomersPage` có `goto`, `waitUntilReady` (từ BasePage) và `sideMenu` (từ AuthenticatedPage). *Inherits both.*
5. Bảng `#clients` dưới dạng Component. *Table component.*

✅ **Kết quả:** `const customers = new CustomersPage(page); await customers.goto();` ⇒ mở `/admin/clients`, chờ bảng hiển thị; `customers.sideMenu.open('Projects')` dùng được ngay.

### 5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Chưa tốt / Bad — BasePage "thùng rác":**

```ts
export class BasePage {
  constructor(public page: Page) {}
  async login() { /* ... */ }                                        // ❌ chỉ LoginPage cần
  async createCustomer(name: string) { /* ... */ }                   // ❌ chỉ Customers cần
  randomEmail() { return `a${Math.random()}@x.com`; }                // ❌ không cần page → utils
  async sleep(ms: number) { await this.page.waitForTimeout(ms); }    // ❌ chờ cứng
}
```

Vì sao chưa tốt: mọi trang đều "thừa hưởng" `createCustomer` vô lý; BasePage phình to, sửa một chỗ ảnh hưởng toàn hệ thống; `sleep` khuyến khích chờ cứng.

✅ **Tốt / Good:** BasePage chỉ có `url`, `goto()`, `waitUntilReady()`, (tuỳ chọn) `title()`. Side menu ở `AuthenticatedPage` qua composition; `uniqueEmail` ở `utils/test-data.ts`.

### 5.4 Best Practices

| ❌ Lỗi / Mistake | ✅ Sửa / Fix |
|---|---|
| Quên `super(page)` ⇒ lỗi "Constructors for derived classes must contain a 'super' call" | Luôn gọi `super(page)` dòng đầu constructor |
| BasePage gọi method/thuộc tính của lớp con *trong constructor* (lúc đó lớp con chưa gán xong) | Chỉ dùng thuộc tính lớp con trong method (`goto`, `waitUntilReady`), không trong constructor cha |
| Cây kế thừa 4–5 tầng | Tối đa ~2 tầng (BasePage → AuthenticatedPage); còn lại dùng composition |
| BasePage chứa `expect` kiểm tra nghiệp vụ | BasePage chỉ chứa assertion *đồng bộ hoá* (ready) |

**Senior để ý:** BasePage là nơi tốt cho *cross-cutting concerns* (ví dụ chờ spinner loading chung biến mất) — nhưng phải thật sự là chung cho mọi trang.

---

## 6. utils — hàm dùng chung không cần page / utils — page-independent helpers

### 6.1 Kiến thức nền tảng / Foundations

**utils** (tiện ích) là các **hàm thuần** (pure function) — nhận đầu vào, trả đầu ra, **không cần** trình duyệt hay `page`. Ví dụ: sinh email ngẫu nhiên, sinh tên công ty duy nhất, đọc biến môi trường an toàn, format ngày.
*utils are pure functions that don't need a browser page: unique data generators, env readers, formatters.*

🏠 **Ví dụ đời thường:** cái máy tính bỏ túi — em dùng nó ở bếp, ở văn phòng, ở chợ. Nó không thuộc về căn phòng nào.
*A pocket calculator: usable anywhere, belongs to no room.*

**Phân biệt utils / BasePage / Component:**

| Câu hỏi / Question | Trả lời "Có" ⇒ đặt ở / If yes ⇒ |
|---|---|
| Hàm cần `page` và áp dụng cho mọi trang? | `BasePage` |
| Hàm cần `page` cho 1 mảng UI lặp lại? | `components/` |
| Hàm cần `page` cho 1 trang cụ thể? | Page Object của trang đó |
| Hàm **không** cần `page`? | `utils/` |

Lợi ích: hàm thuần dễ **unit test**, không flaky, chạy cực nhanh, dùng được cả trong test API (Bài 12).

### 6.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — Sinh dữ liệu duy nhất / Unique data**

```ts
// utils/test-data.ts
export function uniqueSuffix(): string {                              // 1
  return `${Date.now()}-${Math.floor(Math.random() * 1000)}`;
}

export function uniqueEmail(prefix = 'khong-ton-tai'): string {       // 2
  return `${prefix}-${uniqueSuffix()}@example.com`;
}

export function uniqueCompanyName(): string {                         // 3
  return `PW Company ${uniqueSuffix()}`;
}
```

1. Ghép thời gian (ms) + số ngẫu nhiên ⇒ gần như không trùng kể cả khi chạy song song. *Timestamp + random.*
2. Tham số mặc định `prefix`. `example.com` là tên miền dành riêng cho ví dụ — không ai nhận được thư. *Reserved domain.*
3. Tên công ty duy nhất cho test tạo Customer. *Unique company.*

✅ **Kết quả / Result:** `uniqueEmail()` ⇒ ví dụ `khong-ton-tai-1732650000000-417@example.com`; `uniqueCompanyName()` ⇒ `PW Company 1732650000000-88`.

**Ví dụ 2 (trung bình) — Đọc biến môi trường an toàn / Safe env reader**

```ts
// utils/env.ts
export function requireEnv(name: string): string {                    // 1
  const value = process.env[name];
  if (!value) {                                                       // 2
    throw new Error(`Thiếu biến môi trường ${name}. Hãy khai báo trong .env / Missing env var ${name}`);
  }
  return value;                                                       // 3
}

export const crmCredentials = () => ({                                // 4
  email: requireEnv('CRM_USER'),
  password: requireEnv('CRM_PASSWORD'),
});
```

1. Nhận tên biến, trả về chuỗi chắc chắn có giá trị. *Returns a guaranteed string.*
2. Thiếu ⇒ ném lỗi rõ ràng thay vì để `fill(undefined)` báo lỗi khó hiểu. *Fail fast with a clear message.*
3. TypeScript biết `value` là `string` (không còn `undefined`) ⇒ khỏi dùng `!`. *No non-null assertion needed.*
4. Viết thành hàm (không phải hằng) để chỉ đọc env khi được gọi. *Lazy read.*

✅ **Kết quả / Result:** thiếu `CRM_USER` ⇒ test fail ngay: `Error: Thiếu biến môi trường CRM_USER...`. Có đủ ⇒ trả về `{ email, password }`.

**Ví dụ 3 (nâng cao) — Factory dữ liệu với Faker / Data factory with Faker**

```ts
// utils/test-data.ts
import { faker } from '@faker-js/faker';

export interface CustomerData {                                       // 1
  company: string;
  phone: string;
  city: string;
}

export function buildCustomer(overrides: Partial<CustomerData> = {}): CustomerData { // 2
  return {
    company: `PW ${faker.company.name()} ${Date.now()}`,              // 3
    phone: faker.string.numeric(10),
    city: faker.location.city(),
    ...overrides,                                                     // 4
  };
}
```

```ts
const customer = buildCustomer({ city: 'Ha Noi' });                   // 5
console.log(customer);
```

1. Kiểu dữ liệu khách hàng. *Data shape.*
2. Mẫu "factory": tạo dữ liệu mặc định, cho phép ghi đè một phần (`Partial` = mọi trường đều tuỳ chọn). *Factory with overrides.*
3. Faker sinh tên "như thật" + timestamp để duy nhất; tiền tố `PW` giúp nhận ra dữ liệu do test tạo. *Realistic, unique, recognizable.*
4. Spread `overrides` cuối cùng để ghi đè giá trị mặc định. *Overrides win.*
5. Chỉ ghi đè `city`.

✅ **Kết quả / Result (ví dụ):** `{ company: 'PW Kuhn LLC 1732650000000', phone: '0912345678', city: 'Ha Noi' }`.

### 6.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Chưa tốt / Bad:**

```ts
test('tạo customer', async ({ page }) => {
  const name = 'Test Company';                         // ❌ cố định — đụng dữ liệu người khác trên demo chung
  await page.locator('#company').fill(name);
  // ... và không dọn dẹp / no cleanup
});
```

✅ **Tốt / Good** — utils + Page Object + Component + dọn dẹp:

```ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { CustomersPage } from '../../pages/customers.page';
import { crmCredentials } from '../../utils/env';
import { buildCustomer } from '../../utils/test-data';

test('tạo customer mới và tìm thấy trong bảng', async ({ page }) => {
  const { email, password } = crmCredentials();
  const customer = buildCustomer();

  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(email, password);

  const customers = new CustomersPage(page);
  await customers.goto();
  await customers.newCustomerLink.click();
  await page.getByLabel('Company').fill(customer.company);         // form: nên tách NewCustomerPage (bài tập)
  await page.getByLabel('Phone').fill(customer.phone);
  await page.getByRole('button', { name: 'Save', exact: true }).first().click();

  await customers.goto();
  await customers.table.search(customer.company);
  await expect(customers.table.rowContaining(customer.company)).toHaveCount(1);

  // Dọn dẹp / Cleanup — xem DataTable.deleteRow ở mục 7 (xác minh DOM trước)
  await customers.table.deleteRow(customer.company);
});
```

> 🔎 Form có thể có hơn một nút chứa chữ "Save" — `exact: true` + `.first()` giúp chọn đúng; hãy xác minh DOM. Label "Company" có dấu `*` bắt buộc — nếu `getByLabel('Company')` không khớp, dùng `page.locator('#company')`.
> Trong thực tế, phần dọn dẹp nên đặt ở `test.afterEach` hoặc fixture (Phần B) để vẫn chạy khi test fail giữa chừng.

### 6.4 Best Practices

- utils **không** import `Page`, **không** gọi trình duyệt. Nếu thấy mình truyền `page` vào utils ⇒ nó thuộc về Page/Component.
- Không để utils có *trạng thái toàn cục* thay đổi được (biến đếm global) — chạy song song (nhiều worker) sẽ hỏng.
- Đặt tên theo kết quả trả về: `uniqueEmail()`, `buildCustomer()`, `formatDate()`.
- **Senior để ý:** viết vài unit test nhỏ cho utils quan trọng (ví dụ hàm parse tiền, parse ngày) — rẻ mà bắt lỗi sớm.

---

## 7. Component Object — menu và bảng / Component Objects — menu and table

### 7.1 Kiến thức nền tảng / Foundations

**Component Object** là class đại diện cho một **mảng giao diện lặp lại** xuất hiện ở nhiều trang: menu bên trái, bảng dữ liệu, hộp thoại (modal), thanh phân trang, date picker... Nó giống Page Object nhưng **phạm vi nhỏ hơn**: mọi locator được tìm **bên trong một locator gốc** (`root`).
*A Component Object models a reusable UI area; all its locators are scoped inside a `root` locator.*

🏠 **Ví dụ đời thường:** cái **điều khiển TV** — dù em ở phòng khách hay phòng ngủ, nút "tăng âm lượng" vẫn ở cùng chỗ. Em học một lần, dùng mọi nơi.
*A TV remote: same buttons in every room.*

Trên CRM:
- **Side menu** (`#side-menu > li > a`): Dashboard, Customers (`/admin/clients`), Projects, Tasks, Contracts, Sales, Subscriptions, Expenses, Support (`/admin/tickets`), Leads, Estimate Request, Knowledge Base, Utilities, Reports — xuất hiện ở **mọi trang sau đăng nhập**.
- **DataTable**: bảng `#clients` (cột `# | Company | Primary Contact | Primary Email | Phone | Active | Groups | Date Created`), ô tìm kiếm `input[type=search][aria-controls="clients"]` (placeholder "Search..."). Cùng thư viện DataTables được dùng cho nhiều danh sách khác ⇒ viết **một** `DataTable`, chỉ đổi `id` bảng.

| | Page Object | Component Object |
|---|---|---|
| Phạm vi | Cả trang (`page`) | Một vùng (`root: Locator`) |
| Có `goto()`? | Có | Thường **không** (component không có URL riêng) |
| Dùng lại | 1 trang | Nhiều trang |
| Gắn vào | Test | Page Object (composition) |

### 7.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — SideMenu**

```ts
// components/side-menu.component.ts
import { type Page, type Locator } from '@playwright/test';

export type MenuItem =                                                    // 1
  | 'Dashboard' | 'Customers' | 'Projects' | 'Tasks' | 'Contracts' | 'Sales'
  | 'Subscriptions' | 'Expenses' | 'Support' | 'Leads' | 'Estimate Request'
  | 'Knowledge Base' | 'Utilities' | 'Reports';

export class SideMenu {
  readonly root: Locator;                                                 // 2

  constructor(page: Page) {
    this.root = page.locator('#side-menu');                               // 3
  }

  item(name: MenuItem): Locator {                                         // 4
    return this.root.locator(':scope > li > a').filter({ hasText: name }).first();
  }

  async open(name: MenuItem) {                                            // 5
    await this.item(name).click();
  }
}
```

1. **Union type**: chỉ cho phép đúng các tên menu có thật ⇒ gõ sai `'Customer'` là TypeScript báo lỗi ngay khi viết code. *Typos caught at compile time.*
2. `root` — locator gốc của component. *Root locator.*
3. Gốc là `#side-menu`. *Scope.*
4. Tìm `<a>` con trực tiếp của `<li>` cấp 1 và lọc theo chữ. `:scope` nghĩa là "chính root". `.first()` phòng khi có nhiều phần tử khớp. *Scoped, filtered.*
5. Hành động mở mục menu. *Open item.*

> 💡 `hasText` với chuỗi là so khớp *chứa* (substring, không phân biệt hoa thường). Nếu sau này có hai mục trùng một phần chữ, dùng regex khớp chính xác:
>
> ```ts
> this.root.locator(':scope > li > a').filter({ hasText: new RegExp(`^\\s*${name}\\s*$`) });
> ```

✅ **Kết quả / Result:** `await sideMenu.open('Customers')` ⇒ URL thành `/admin/clients`. Mục có menu con (ví dụ Sales) sẽ *mở rộng* danh sách con thay vì chuyển trang.

**Ví dụ 2 (trung bình) — DataTable cơ bản**

```ts
// components/data-table.component.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class DataTable {
  readonly root: Locator;
  readonly searchInput: Locator;
  readonly rows: Locator;
  readonly headers: Locator;

  constructor(readonly page: Page, tableId: string) {                          // 1
    this.root = page.locator(`table#${tableId}`);
    this.searchInput = page.locator(`input[type="search"][aria-controls="${tableId}"]`); // 2
    this.rows = this.root.locator('tbody tr');                                 // 3
    this.headers = this.root.locator('thead th');
  }

  async search(keyword: string) {                                              // 4
    await this.searchInput.fill(keyword);
  }

  rowContaining(text: string): Locator {                                       // 5
    return this.rows.filter({ hasText: text });
  }
}
```

1. Nhận `tableId` ⇒ cùng class dùng cho `clients` và các bảng DataTables khác. *Reusable by id.*
2. Ô tìm kiếm DataTables nằm **ngoài** thẻ `<table>` nhưng liên kết qua `aria-controls` ⇒ tìm từ `page`, không từ `root`. *Search box is outside the table.*
3. Các dòng dữ liệu nằm trong `tbody`, tìm **trong** root. *Scoped rows.*
4. Gõ từ khoá; DataTables tự gọi server và vẽ lại bảng. *Server-side filter.*
5. Locator các dòng chứa chữ. *Rows filter.*

✅ **Kết quả / Result:** `await table.search('PW Company')` rồi `await expect(table.rowContaining('PW Company').first()).toBeVisible()` ⇒ pass khi có dòng phù hợp.

> ⚠️ Khi không có kết quả, DataTables vẫn vẽ **một** dòng `<tr>` chứa chữ "No matching records found" ⇒ đừng dùng `rows.toHaveCount(0)` để kiểm tra "rỗng"; hãy dùng `rowContaining(text).toHaveCount(0)`.

**Ví dụ 3 (nâng cao) — Đọc ô theo tên cột, xoá dòng / Cell by column name, delete row**

```ts
// components/data-table.component.ts (bổ sung vào class DataTable / additions)
  async columnIndex(columnName: string): Promise<number> {                     // 1
    await expect(this.headers.first()).toBeVisible();
    const names = (await this.headers.allInnerTexts()).map((t) => t.trim());
    const index = names.indexOf(columnName);
    if (index === -1) {
      throw new Error(`Không thấy cột "${columnName}". Có: ${names.join(' | ')}`);
    }
    return index;
  }

  async cell(rowText: string, columnName: string): Promise<Locator> {          // 2
    const index = await this.columnIndex(columnName);
    return this.rowContaining(rowText).first().locator('td').nth(index);
  }

  async deleteRow(rowText: string) {                                           // 3
    await this.search(rowText);
    const row = this.rowContaining(rowText).first();
    await row.hover();                                                         // 4
    this.page.once('dialog', (dialog) => dialog.accept());                     // 5
    await row.getByRole('link', { name: 'Delete' }).click();                   // 6 — xác minh DOM / verify
    await this.search(rowText);
    await expect(this.rowContaining(rowText)).toHaveCount(0);                  // 7
  }
```

1. Chờ header hiện, đọc chữ của tất cả `th`, tìm vị trí cột theo tên ⇒ test không phụ thuộc "cột số 5". *Column lookup by name.*
2. Trả về locator ô (`td`) tại giao của dòng và cột. *Cell locator.*
3. Xoá một dòng — dùng để **dọn dẹp** dữ liệu test. *Cleanup helper.*
4. Perfex hiện các link hành động (View / Delete...) khi rê chuột vào dòng. *Row options on hover.*
5. Link Delete thường mở hộp `confirm()` của trình duyệt ⇒ đăng ký chấp nhận **trước** khi click. *Accept native confirm before clicking.*
6. Link "Delete" trong dòng — 🔎 hãy xác minh tên link và cơ chế xác nhận trên DOM thật; nếu Perfex chặn xoá khách hàng có dữ liệu liên quan, hãy chỉ tạo khách hàng "trống" trong test.
7. Assertion *đồng bộ hoá* trong component: đảm bảo xoá xong trước khi trả về (xem mục 8). *Sync guard.*

✅ **Kết quả / Result:**

```ts
const phoneCell = await customers.table.cell(customer.company, 'Phone');
await expect(phoneCell).toHaveText(customer.phone);  // pass
await customers.table.deleteRow(customer.company);   // dòng biến mất khỏi bảng
```

### 7.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Chưa tốt / Bad — locator menu/bảng lặp trong từng Page Object:**

```ts
export class CustomersPage {
  constructor(readonly page: Page) {}
  async openProjects() { await this.page.locator('#side-menu a[href*="projects"]').click(); }
  async getPhone(company: string) {
    return this.page.locator(`#clients tbody tr:has-text("${company}") td:nth-child(5)`).innerText(); // cột cứng
  }
}
export class DashboardPage {
  constructor(readonly page: Page) {}
  async openProjects() { await this.page.locator('#side-menu a[href*="projects"]').click(); } // copy y hệt
}
```

Vì sao chưa tốt: menu bị copy ở mọi trang; số cột `nth-child(5)` cứng — thêm/bớt cột là sai âm thầm; trả về chuỗi bằng `innerText()` khiến test phải tự so sánh thay vì dùng web-first assertion.

✅ **Tốt / Good:**

```ts
// tests/crm/customers.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { CustomersPage } from '../../pages/customers.page';
import { crmCredentials } from '../../utils/env';

test.beforeEach(async ({ page }) => {
  const { email, password } = crmCredentials();
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(email, password);
});

test('menu Customers mở danh sách khách hàng có đủ cột', async ({ page }) => {
  const customers = new CustomersPage(page);
  await customers.sideMenu.open('Customers');                         // component menu
  await expect(page).toHaveURL(/\/admin\/clients/);
  await expect(customers.table.headers).toContainText([              // component bảng
    '#', 'Company', 'Primary Contact', 'Primary Email', 'Phone', 'Active', 'Groups', 'Date Created',
  ]);
});

test('menu Support mở trang tickets', async ({ page }) => {
  const customers = new CustomersPage(page);                          // trang nào sau login cũng có sideMenu
  await customers.sideMenu.open('Support');
  await expect(page).toHaveURL(/\/admin\/tickets/);
});
```

> `toContainText([...])` với mảng: kiểm tra các phần tử chứa những chữ đó **theo thứ tự** (cho phép có thêm phần tử khác xen giữa). *Ordered subset match.*

### 7.4 Best Practices

| ❌ Lỗi / Mistake | ✅ Sửa / Fix |
|---|---|
| Component tìm locator từ `page` thay vì `root` ⇒ bắt nhầm phần tử ngoài vùng | `this.root.locator(...)`, `this.root.getByRole(...)` |
| Hard-code chỉ số cột | Tra cột theo tên header |
| Component tự gọi `page.goto` | Component không có URL; điều hướng là việc của Page Object |
| Viết menu riêng cho từng trang | Một component, nhúng vào `AuthenticatedPage` |

**Senior để ý:** component có thể **lồng nhau** (bảng có thanh phân trang `Pagination`); constructor nhận `root: Locator` (thay vì `page`) giúp một component dùng cho nhiều thể hiện trên cùng trang (ví dụ 2 bảng, nhiều modal).

---

## 8. Đặt Assertion ở đâu / Where to put assertions

### 8.1 Kiến thức nền tảng / Foundations

Đây là câu hỏi tranh luận nhiều nhất về POM. Có hai trường phái:
*The most debated POM question. Two schools:*

| Trường phái / School | Ý tưởng / Idea | Ưu / Pros | Nhược / Cons |
|---|---|---|---|
| **Assertion trong test** (khuyến nghị) | Page Object chỉ *làm* và *cung cấp locator*; test *kiểm tra* | Test tự mô tả kỳ vọng; Page Object dùng được cho cả test đúng lẫn sai | Test dài hơn đôi chút |
| **Assertion trong Page Object** | Method như `expectLoaded()` | Gọn, tái sử dụng kiểm tra phức tạp | Dễ "giấu" kỳ vọng; Page Object phình to |

🏠 **Ví dụ đời thường:** Người **thợ** (Page Object) sửa ống nước; người **nghiệm thu** (test) mở vòi kiểm tra. Nếu thợ tự nghiệm thu luôn, em không thấy được tiêu chí kiểm tra là gì.
*The plumber (page object) does the work; the inspector (test) checks it.*

**Quy tắc thực dụng thầy khuyên / Pragmatic rules:**
1. **Kỳ vọng nghiệp vụ** (*business expectation*: "đăng nhập sai thì ở lại trang Login") ⇒ đặt **trong test**.
2. **Assertion đồng bộ hoá** (*sync guard*: "chờ trang/bảng sẵn sàng trước khi thao tác tiếp") ⇒ được phép trong Page Object/Component.
3. Kiểm tra phức tạp lặp lại nhiều nơi ⇒ có thể tạo method `expect...()` trong Page Object, **đặt tên bắt đầu bằng `expect`** để người đọc biết nó assert.

*Business expectations live in tests; readiness checks may live in page objects; repeated complex checks can be clearly named `expectXxx()` methods.*

### 8.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — Page Object phơi locator, test assert**

```ts
test('trang Login hiển thị đủ thành phần', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await expect(loginPage.heading).toBeVisible();              // 1
  await expect(loginPage.emailInput).toBeEditable();          // 2
  await expect(loginPage.rememberMeCheckbox).not.toBeChecked(); // 3
});
```

1. Test dùng locator *công khai* của Page Object với web-first assertion. *Test asserts on exposed locators.*
2. Ô email nhập được.
3. Mặc định "Remember me" chưa tick.

✅ **Kết quả:** `1 passed`. Đọc test là biết tiêu chí.

**Ví dụ 2 (trung bình) — Method `expect...` trong Page Object**

```ts
// pages/dashboard.page.ts
import { type Page, type Locator, expect } from '@playwright/test';
import { AuthenticatedPage } from './authenticated.page';

export class DashboardPage extends AuthenticatedPage {
  readonly url = '/admin/';
  protected readonly readyLocator: Locator;

  constructor(page: Page) {
    super(page);
    this.readyLocator = this.sideMenu.root;                            // 1
  }

  async expectLoaded() {                                               // 2
    await expect(this.page).toHaveURL(/\/admin\/?$/);
    await expect(this.page).toHaveTitle('Dashboard');
    await expect(this.sideMenu.item('Dashboard')).toBeVisible();
  }
}
```

```ts
await loginPage.login(email, password);
await new DashboardPage(page).expectLoaded();                         // 3
```

1. Dấu hiệu sẵn sàng của Dashboard là side menu. *Ready marker.*
2. Gom 3 kiểm tra luôn đi cùng nhau thành một method có tên `expect...`. *Grouped, clearly named.*
3. Test vẫn đọc rõ: "kỳ vọng Dashboard đã tải".

✅ **Kết quả:** pass khi đăng nhập đúng; khi sai, báo lỗi chi tiết ở đúng assertion fail (ví dụ `Expected: "Dashboard"`).

**Ví dụ 3 (nâng cao) — Method trả về dữ liệu, test quyết định / Return data, test decides**

❌ Phiên bản sai thường gặp / Common wrong version:

```ts
  async visibleCompanies(): Promise<string[]> {
    return this.table.rows.locator('td').nth(1).allInnerTexts();      // ❌ chỉ lấy đúng 1 ô trong cả bảng
  }
```

✅ Phiên bản đúng / Correct version:

```ts
// pages/customers.page.ts (bổ sung)
  async visibleCompanies(): Promise<string[]> {                       // 1
    await expect(this.table.rows.first()).toBeVisible();              // 2 — sync guard
    const index = await this.table.columnIndex('Company');
    return this.table.rows.locator(`td:nth-child(${index + 1})`).allInnerTexts(); // 3
  }
```

```ts
// test
await customers.table.search('PW');
await expect(customers.table.rowContaining('PW').first()).toBeVisible(); // chờ lọc xong
const companies = await customers.visibleCompanies();
expect(companies.length).toBeGreaterThan(0);                          // 4
for (const c of companies) expect(c).toContain('PW');                 // 5
```

1. Method truy vấn trả **dữ liệu**, không tự đánh giá đúng/sai. *Returns data.*
2. Chờ bảng có dữ liệu (đồng bộ hoá — hợp lệ trong Page Object).
3. `rows.locator('td').nth(1)` lấy ô thứ 2 của **toàn bộ** danh sách `td` ⇒ chỉ 1 ô. `td:nth-child(n)` lấy ô thứ n của **mỗi** dòng (`nth-child` đếm từ 1, nên `index + 1`). *nth() vs :nth-child().*
4. Test tự quyết định kỳ vọng.
5. Mỗi công ty hiển thị chứa "PW" (DataTables tìm trên nhiều cột, nên nếu khớp ở cột khác thì kỳ vọng này cần điều chỉnh).

✅ **Kết quả:** ví dụ `['PW Kuhn LLC 1732...', 'PW Company 1732...']`, test pass.

> ⚠️ `allInnerTexts()` **không tự chờ** (non-retrying) — luôn có bước đồng bộ trước; với kỳ vọng đơn giản hãy ưu tiên `await expect(locator).toContainText(...)` (tự retry).

### 8.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Chưa tốt / Bad — Page Object tự kết luận, ẩn kỳ vọng:**

```ts
export class LoginPage {
  // ...
  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
    await expect(this.page).toHaveTitle('Dashboard');   // ❌ luôn kỳ vọng thành công
  }
}

test('sai mật khẩu', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, 'wrong'); // 💥 fail ngay trong Page Object — không viết được test âm!
});
```

Vì sao chưa tốt: `login()` không thể dùng cho kịch bản thất bại; người đọc test không thấy assertion nào.

✅ **Tốt / Good:**

```ts
test('sai mật khẩu → ở lại trang Login', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, `wrong-${Date.now()}`);
  await expect(page).toHaveURL(/\/admin\/authentication/);   // kỳ vọng nằm trong test
  await expect(loginPage.heading).toBeVisible();
});

test('đúng mật khẩu → Dashboard', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await new DashboardPage(page).expectLoaded();              // expect* có tên rõ ràng
});
```

### 8.4 Best Practices

| ❌ Lỗi / Mistake | ✅ Sửa / Fix |
|---|---|
| `expect(await locator.isVisible()).toBe(true)` | `await expect(locator).toBeVisible()` (tự retry) |
| Method hành động (`login`) chứa assertion nghiệp vụ | Tách: `login()` + `expectLoaded()`, hoặc assert trong test |
| Method trả `boolean` như `isErrorShown()` rồi test `expect(...).toBe(true)` | Phơi locator `errorAlert`, test dùng `toBeVisible()` |
| Test không có assertion nào | Mỗi test ≥ 1 kỳ vọng rõ ràng |

**Senior để ý:** dùng `expect.soft` trong `expect...()` khi muốn liệt kê nhiều sai lệch một lần; bọc method Page Object bằng `test.step()` để báo cáo HTML dễ đọc:

```ts
import { test, type Page, type Locator } from '@playwright/test';
// ...
async login(email: string, password: string) {
  await test.step('Đăng nhập / Log in', async () => {          // không in email/mật khẩu vào báo cáo
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  });
}
```

---

## 9. Tổng kết / Summary

| Khái niệm / Concept | Một câu nhớ / One-liner |
|---|---|
| POM | Test nói *cái gì*, Page Object biết *làm thế nào*. |
| Page class | Locator (readonly) + constructor + method `async` theo nghiệp vụ. |
| LoginPage / ForgotPasswordPage | Mỗi trang một class; forgot password chỉ test với email **không tồn tại**. |
| Thư mục & tên | `pages/*.page.ts`, `components/*.component.ts`, `utils/*.ts`, `tests/**/*.spec.ts`. |
| BasePage | Mỏng: `url`, `goto`, `waitUntilReady`. |
| utils | Không cần `page`: dữ liệu duy nhất, env, format. |
| Component Object | Vùng UI lặp lại, scope trong `root`; gắn vào Page bằng composition. |
| Assertion | Kỳ vọng nghiệp vụ trong test; sync guard / `expect...()` có tên rõ ràng được phép trong Page Object. |

👉 Phần tiếp theo (Phần B) sẽ cho em thấy cách **Fixture** tự tạo các Page Object này cho test, để khỏi phải `new LoginPage(page)` ở mọi nơi.

---

## Bài tập và phỏng vấn / Practice and interview

- 📝 [Bài tập thực hành / Practice exercises](./bai-tap.md)
- 🎤 [Câu hỏi phỏng vấn & tình huống / Interview Q&A and scenarios](./phong-van.md)
