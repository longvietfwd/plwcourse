# 6. Kiểm tra kiến thức / Knowledge check — Bài 10 (Phần A): Page Object Model

[⬅ Quay lại bài học / Back to lesson](./README.md) · [📝 Bài tập / Practice](./bai-tap.md)

---

## Mục lục / Table of contents

- [Phần 1 — Câu hỏi phỏng vấn / Interview questions](#phần-1--câu-hỏi-phỏng-vấn--interview-questions)
- [Phần 2 — Tình huống thực tế / Real scenarios](#phần-2--tình-huống-thực-tế--real-scenarios)

---

## Phần 1 — Câu hỏi phỏng vấn / Interview questions

### Câu 1 (Junior) — Page Object Model là gì? Vì sao cần? / What is POM and why use it?

**Trả lời / Answer:**
POM là mẫu thiết kế trong đó mỗi trang (hoặc mảng UI) được biểu diễn bằng một class chứa **locator** và **hành động** của trang đó; test chỉ gọi các method nghiệp vụ.
*POM is a design pattern where each page is a class with its locators and actions; tests call business-level methods.*

Lợi ích chính:
1. **Bảo trì / Maintainability** — UI đổi chỉ sửa một chỗ (Page Object), không sửa hàng chục test.
2. **Tái sử dụng / Reuse** — `loginPage.login()` dùng ở mọi test cần đăng nhập.
3. **Dễ đọc / Readability** — test đọc như kịch bản nghiệp vụ.
4. **Tách trách nhiệm / Separation of concerns** — test lo "kiểm tra gì", Page Object lo "làm thế nào".

Ví dụ: CRM đổi label "Email Address" thành "Email" ⇒ chỉ sửa `this.emailInput = page.getByLabel('Email')` trong `LoginPage`.

---

### Câu 2 (Junior) — Một Page class gồm những phần nào? / What's inside a Page class?

**Trả lời / Answer:**
1. `import { type Page, type Locator } from '@playwright/test'`.
2. Thuộc tính locator `readonly` (ví dụ `emailInput`, `loginButton`).
3. `constructor(readonly page: Page)` — nhận `page`, khởi tạo locator (không `async`, không `await`).
4. Method hành động `async` theo nghiệp vụ (`goto()`, `login()`), method trả về Locator động (không `async`, ví dụ `rowByCompany(name)`).

```ts
export class LoginPage {
  readonly emailInput: Locator;
  constructor(readonly page: Page) {
    this.emailInput = page.getByLabel('Email Address');
  }
  async goto() { await this.page.goto('/admin/authentication'); }
}
```

Locator **lười** (lazy) nên tạo trong constructor là an toàn — chưa có phần tử trên trang cũng không sao.

---

### Câu 3 (Junior+) — Vì sao dùng `Locator` thay vì chuỗi selector hoặc `ElementHandle` trong Page Object?

**Trả lời / Answer:**
- **Chuỗi selector** (`'#email'`) buộc mỗi nơi phải gọi `page.fill(selector, ...)`, mất gợi ý kiểu, không tổ hợp được (`filter`, `getByRole` lồng nhau).
- **`ElementHandle`** trỏ tới một phần tử DOM *cụ thể tại thời điểm lấy*; nếu trang render lại (React, DataTables vẽ lại bảng) nó thành **stale**, gây lỗi khó đoán. Playwright khuyến cáo không dùng.
- **`Locator`** là *mô tả cách tìm*, được phân giải lại mỗi lần dùng, có **auto-wait** và **web-first assertion** (`await expect(locator).toBeVisible()` tự retry).

*Locators are lazy, re-resolved on every use, auto-waiting and assertion-friendly; ElementHandles go stale.*

---

### Câu 4 (Middle) — BasePage nên chứa gì và KHÔNG nên chứa gì?

**Trả lời / Answer:**

| Nên chứa / Should | Không nên chứa / Should not |
|---|---|
| `page`, `abstract url`, `goto()` | Logic riêng của một trang (`login`, `createCustomer`) |
| `waitUntilReady()` dựa vào `readyLocator` của lớp con | Hàm không cần `page` (sinh email…) ⇒ `utils/` |
| Xử lý *thật sự* chung: chờ spinner loading toàn cục, đọc title | `sleep(ms)` / `waitForTimeout` |
| | Kỳ vọng nghiệp vụ (`expect` title cụ thể) |

Nguyên tắc: **BasePage mỏng, ưu tiên composition**. Thứ gì chỉ *một số* trang có (side menu chỉ có sau đăng nhập) thì đặt ở lớp trung gian (`AuthenticatedPage`) hoặc component, không nhét vào BasePage.

---

### Câu 5 (Middle) — Kế thừa (inheritance) và kết hợp (composition) khác nhau thế nào trong POM?

**Trả lời / Answer:**
- **Kế thừa — "là một" (is-a):** `CustomersPage extends BasePage` — CustomersPage *là một* trang, nên thừa hưởng `goto()`, `waitUntilReady()`.
- **Kết hợp — "có một" (has-a):** `this.sideMenu = new SideMenu(page)` — CustomersPage *có một* side menu.

Khi nào dùng: hành vi chung của *mọi trang* ⇒ kế thừa (giữ nông, ~2 tầng). Mảng UI lặp lại (menu, bảng, modal, pagination) ⇒ composition. Composition linh hoạt hơn: một trang có thể có 2 `DataTable`, nhưng không thể "kế thừa 2 lần".

---

### Câu 6 (Middle) — Component Object là gì? Cho ví dụ trên CRM.

**Trả lời / Answer:**
Component Object là class cho một **vùng UI lặp lại**, mọi locator tìm *bên trong* `root`. Không có `goto()` vì component không có URL.

Ví dụ CRM:
- `SideMenu` (root `#side-menu`): `open('Customers')` ⇒ `/admin/clients`; `open('Support')` ⇒ `/admin/tickets`.
- `DataTable` (root `table#clients`, ô tìm `input[type=search][aria-controls="clients"]`): `search()`, `rowContaining()`, `cell(row, 'Phone')`. Cùng class dùng cho mọi bảng DataTables khác chỉ bằng cách đổi `tableId`.

```ts
export class DataTable {
  readonly root: Locator;
  readonly rows: Locator;
  constructor(readonly page: Page, tableId: string) {
    this.root = page.locator(`table#${tableId}`);
    this.rows = this.root.locator('tbody tr');
  }
}
```

---

### Câu 7 (Middle+) — Assertion nên đặt trong test hay trong Page Object?

**Trả lời / Answer:**
Khuyến nghị: **kỳ vọng nghiệp vụ đặt trong test**. Page Object cung cấp hành động và locator công khai.

Ngoại lệ hợp lý:
1. **Sync guard** — assertion để *đồng bộ*, đảm bảo bước tiếp theo an toàn: `waitUntilReady()`, chờ dòng biến mất sau khi xoá.
2. **Method `expect...()` có tên rõ ràng** — gom kiểm tra phức tạp lặp lại nhiều nơi: `dashboard.expectLoaded()`.

Sai lầm kinh điển: `login()` tự `expect(page).toHaveTitle('Dashboard')` ⇒ không viết được test "sai mật khẩu" vì `login()` luôn fail. Tách thành `login()` + assertion trong test.

---

### Câu 8 (Middle+) — Tại sao `expect(await locator.isVisible()).toBe(true)` là anti-pattern? Liên quan gì POM?

**Trả lời / Answer:**
`isVisible()` trả kết quả **ngay lập tức** (không chờ, không retry). Nếu phần tử xuất hiện sau 200 ms, test fail ngẫu nhiên (flaky). `await expect(locator).toBeVisible()` **tự retry** tới timeout.

Liên quan POM: Page Object hay có method `isErrorShown(): Promise<boolean>` dẫn tới anti-pattern trên. Tốt hơn: phơi locator `errorAlert` và để test viết `await expect(loginPage.errorAlert).toBeVisible()`.

---

### Câu 9 (Senior) — utils khác gì Page Object/Component? Làm sao quyết định đặt một hàm ở đâu?

**Trả lời / Answer:**
Câu hỏi quyết định: **"Hàm này có cần `page` không?"**
- Không ⇒ `utils/` (hàm thuần: `uniqueEmail()`, `buildCustomer()`, `requireEnv()`, format ngày/tiền). Dễ unit test, không flaky, dùng được cả trong test API.
- Có, cho mọi trang ⇒ `BasePage`.
- Có, cho một vùng UI lặp lại ⇒ `components/`.
- Có, cho một trang cụ thể ⇒ Page Object của trang đó.

Thêm: utils **không giữ trạng thái toàn cục** (biến đếm global) vì Playwright chạy song song nhiều worker — mỗi worker là một process riêng, trạng thái không chia sẻ và dễ sinh dữ liệu trùng.

---

### Câu 10 (Senior) — Làm sao giữ POM không phình to khi dự án có 200+ trang?

**Trả lời / Answer:**
1. **1 class = 1 trang/1 component**; tách form lớn thành nhiều component (ví dụ `CustomerForm` có tab "Customer Details", "Billing & Shipping").
2. **Cấu trúc theo domain**: `pages/crm/customers/...`, `pages/book/...`.
3. **Component thư viện chung** cho widget lặp: `DataTable`, `BootstrapSelect` (dropdown tuỳ biến của CRM như Country/Currency), `Modal`.
4. **Không lộ chi tiết DOM** ra test; API nghiệp vụ ổn định.
5. **Fixture** (Phần B) để tạo Page Object, tránh `new XxxPage(page)` lặp lại.
6. **Lint + review**: cấm `page.locator` trong `tests/` (ESLint `no-restricted-syntax`), cấm `waitForTimeout`.
7. Xoá Page Object/method không còn dùng (dead code) định kỳ.

---

## Phần 2 — Tình huống thực tế / Real scenarios

### Tình huống 1 — CRM đổi giao diện đăng nhập, 40 test đỏ cùng lúc / Login UI changed, 40 tests fail

**Bối cảnh / Context:** Sau khi CRM nâng cấp, nút "Login" đổi thành "Sign in". 40 test fail vì mỗi test tự viết `page.click('button:has-text("Login")')`.

**Giải quyết từng bước / Step by step:**
1. **Xác nhận nguyên nhân:** mở trace của một test fail (`npx playwright show-trace`) ⇒ thấy lỗi tìm không ra nút "Login".
2. **Tạo `LoginPage`** (nếu chưa có) và gom locator về một chỗ:

   ```ts
   export class LoginPage extends BasePage {
     readonly url = '/admin/authentication';
     protected readonly readyLocator: Locator;
     readonly loginButton: Locator;
     // ...
     constructor(page: Page) {
       super(page);
       this.readyLocator = page.getByLabel('Email Address');
       this.loginButton = page.getByRole('button', { name: /^(Login|Sign in)$/ }); // tạm chấp nhận cả hai trong giai đoạn chuyển đổi
     }
   }
   ```

3. **Refactor 40 test** dùng `loginPage.login(...)` (tìm-thay thế có kiểm soát, chạy lại từng nhóm).
4. **Đăng nhập một lần** bằng setup project + `storageState` (Bài 11) để phần lớn test không đi qua UI Login nữa.
5. **Phòng ngừa:** thêm rule lint cấm selector trong `tests/`; lần đổi UI sau chỉ sửa 1 dòng.

**Bài học:** chi phí ban đầu của POM nhỏ hơn nhiều so với chi phí sửa 40 file mỗi lần UI đổi.

---

### Tình huống 2 — Test "Forgot password" làm phiền cả team / Forgot-password test spams the shared admin

**Bối cảnh / Context:** Một bạn viết test quên mật khẩu dùng `process.env.CRM_USER` ⇒ mỗi lần CI chạy, email reset gửi tới tài khoản admin dùng chung; có lúc token reset làm người khác bối rối.

**Giải quyết từng bước / Step by step:**
1. **Dừng ngay** test đó (`test.skip`) để chặn tác dụng phụ.
2. **Đổi dữ liệu:** dùng email không tồn tại từ utils:

   ```ts
   import { uniqueEmail } from '../../utils/test-data';

   test('email không tồn tại → báo lỗi', async ({ page }) => {
     const forgotPage = new ForgotPasswordPage(page);
     await forgotPage.goto();
     await forgotPage.requestReset(uniqueEmail());          // ...@example.com, không ai nhận
     await expect(forgotPage.alert).toBeVisible();
   });
   ```

3. **Luồng thành công (gửi mail thật)** chỉ test trên môi trường riêng có hộp thư test (Mailpit/MailHog) hoặc kiểm tra ở tầng API/unit — không làm trên demo dùng chung.
4. **Bảo vệ ở Page Object:** thêm guard để không ai vô tình dùng email admin:

   ```ts
   async requestReset(email: string) {
     if (email === process.env.CRM_USER) {
       throw new Error('Không gửi reset cho tài khoản dùng chung / Refusing to reset the shared account');
     }
     await this.emailInput.fill(email);
     await this.submitButton.click();
   }
   ```

5. **Review checklist:** mọi test có tác dụng phụ (gửi mail, xoá dữ liệu) phải được review riêng.

---

### Tình huống 3 — Test bảng Customers lúc pass lúc fail / Flaky Customers table test

**Bối cảnh / Context:** Test sau fail ngẫu nhiên khoảng 1/5 lần:

```ts
// ❌
await page.locator('input[type="search"]').fill(company);
await page.waitForTimeout(1000);
const phone = await page.locator('#clients tbody tr td:nth-child(5)').first().innerText();
expect(phone).toBe(expectedPhone);
```

**Phân tích / Analysis:**
- DataTables lọc **phía server**: sau khi gõ, bảng cũ vẫn hiển thị một lúc rồi mới vẽ lại. `waitForTimeout(1000)` đôi khi không đủ ⇒ đọc nhầm dòng cũ.
- `innerText()` + `toBe` không retry.
- `nth-child(5)` cứng: nếu cột ẩn/hiện thay đổi, đọc nhầm cột.
- `.first()` trên toàn bảng: không chắc là dòng của `company`.

**Giải quyết từng bước / Step by step:**
1. Đưa logic bảng vào `DataTable` component (README mục 7).
2. Chờ **đúng điều kiện**: dòng chứa tên công ty xuất hiện đúng 1 lần.
3. Tìm cột theo **tên header**.
4. Dùng **web-first assertion** trên Locator.

```ts
// ✅
const customers = new CustomersPage(page);
await customers.goto();
await customers.table.search(company);
await expect(customers.table.rowContaining(company)).toHaveCount(1);   // chờ lọc xong

const phoneCell = await customers.table.cell(company, 'Phone');
await expect(phoneCell).toHaveText(expectedPhone);                     // tự retry
```

5. Chạy lặp để xác nhận ổn định: `npx playwright test customers.spec.ts --repeat-each=20`.

**Bài học:** flaky thường do *chờ sai điều kiện*; Component Object giúp viết đúng **một lần** và mọi test hưởng lợi.

---

### Tình huống 4 — Page Object "biết quá nhiều" / A page object that knows too much

**Bối cảnh / Context:** `CustomersPage` có 60 method, bao gồm `login()`, `randomPhone()`, `expectCustomerCreatedAndEmailSentAndInvoiceZero()`… Ai sửa cũng sợ.

**Giải quyết từng bước / Step by step:**
1. **Liệt kê method** và phân loại theo câu hỏi ở Câu 9: cần `page`? của trang nào? lặp lại ở đâu?
2. Di chuyển:
   - `login()` ⇒ `LoginPage` (hoặc fixture/storageState).
   - `randomPhone()` ⇒ `utils/test-data.ts`.
   - Locator/hành động bảng ⇒ `DataTable` component.
   - Form tạo mới ⇒ `NewCustomerPage` / `CustomerForm` component.
3. Assertion "khủng" ⇒ tách: kỳ vọng nghiệp vụ trả về test; nếu thật sự lặp lại nhiều nơi, giữ một `expect...()` nhỏ, tên rõ ràng.
4. Refactor **từng bước nhỏ**, mỗi bước chạy lại bộ test liên quan (`npx playwright test tests/crm/customers`).
5. Thêm quy ước vào README của dự án (mục 4 bài học) để không tái diễn.

[⬅ Quay lại bài học / Back to lesson](./README.md) · [📝 Bài tập / Practice](./bai-tap.md)
