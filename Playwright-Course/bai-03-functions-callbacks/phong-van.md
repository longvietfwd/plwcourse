# Bài 3 — Kiểm tra kiến thức / Knowledge check

[← Quay lại bài học / Back to lesson](./README.md) · [← Bài tập / Practice](./bai-tap.md)

## 6. Kiểm tra kiến thức / Knowledge check

> Cách dùng: đọc câu hỏi, **tự trả lời thành tiếng** trong 1–2 phút, rồi mới mở phần trả lời.
> *Answer out loud first, then compare.*

### Phần A — Câu hỏi phỏng vấn / Interview questions

---

#### Q1 (Junior). Tham số và đối số khác nhau thế nào? / Parameter vs argument?

**Trả lời / Answer:**
- **Tham số (parameter)** là tên biến được khai báo trong định nghĩa hàm — "chỗ trống": `function login(email, password)`.
- **Đối số (argument)** là giá trị thật truyền vào lúc gọi: `login('qa@example.com', 'abc123')`.
- Truyền thiếu đối số → tham số tương ứng là `undefined`; truyền thừa → bị bỏ qua (vẫn lấy được qua rest `...args`).

*Parameters are the names in the definition; arguments are the actual values at call time.*

---

#### Q2 (Junior). `return` và `console.log` khác nhau thế nào? Hàm không có `return` trả về gì?

**Trả lời / Answer:**
- `return` gửi giá trị **về cho người gọi** và **kết thúc hàm** ngay lập tức. Giá trị đó có thể gán vào biến, truyền tiếp, assert.
- `console.log` chỉ **in ra màn hình** — side effect, không ảnh hưởng giá trị trả về.
- Hàm không có `return` (hoặc `return;` trống) trả về `undefined`. Hàm `async` không `return` trả về `Promise<undefined>`.

```js
const a = (() => { console.log('hi'); })(); // in "hi", a === undefined
const b = (() => 'hi')();                    // không in gì, b === 'hi'
```

Trong test: helper chỉ `console.log` kết quả thì test **không thể assert** được → helper phải `return`.

---

#### Q3 (Junior). Function declaration, function expression và arrow function khác nhau thế nào?

**Trả lời / Answer:**

| | Declaration | Expression | Arrow |
|---|---|---|---|
| Cú pháp | `function f() {}` | `const f = function () {}` | `const f = () => {}` |
| Hoisting (gọi trước khi khai báo) | ✅ | ❌ (TDZ) | ❌ (TDZ) |
| `this` riêng | ✅ (phụ thuộc cách gọi) | ✅ | ❌ (lấy từ scope bao ngoài) |
| `arguments` | ✅ | ✅ | ❌ |
| Dùng với `new` | ✅ | ✅ | ❌ |
| Implicit return | ❌ | ❌ | ✅ (khi không có `{}`) |

Thực tế: hàm tiện ích cấp file → declaration hoặc `const` + arrow (theo style team); callback → arrow; method cần `this` → method thường.

---

#### Q4 (Junior+). Tham số mặc định hoạt động khi nào? Khác gì `||` và `??`?

**Trả lời / Answer:**
- Tham số mặc định chỉ kích hoạt khi đối số là **`undefined`** (không truyền hoặc truyền `undefined`). `null`, `0`, `''`, `false` **không** kích hoạt.
- `x || def` thay thế mọi giá trị *falsy* (`0`, `''`, `false`, `null`, `undefined`, `NaN`) → dễ nuốt giá trị hợp lệ như `timeout = 0`.
- `x ?? def` chỉ thay `null`/`undefined`.
- Giá trị mặc định được **tính tại thời điểm gọi**, có thể dùng tham số đứng trước: `function f(a, b = a * 2) {}`; `function f(t = Date.now())` cho giá trị mới mỗi lần.

```js
function wait(ms = 1000) { return ms; }
wait(0);         // 0
wait(undefined); // 1000
wait(null);      // null
```

---

#### Q5 (Middle). Vì sao nên dùng Object làm tham số? Viết ví dụ và giải thích `= {}`.

**Trả lời / Answer:**
Lợi ích: lời gọi tự mô tả (`login(page, { rememberMe: true })` thay vì `login(page, true)`), không phụ thuộc thứ tự, bỏ qua trường tuỳ chọn dễ dàng, thêm tuỳ chọn mới không phá code cũ, kết hợp TypeScript cho gợi ý IDE.

```ts
function buildCrmCredentials({
  email = requireEnv('CRM_USER'),
  password = requireEnv('CRM_PASSWORD'),
  rememberMe = false,
}: Partial<CrmCredentials> = {}) {
  return { email, password, rememberMe };
}
```

- Mặc định cho **từng trường** nằm trong mẫu destructuring.
- `= {}` là mặc định cho **cả Object**: thiếu nó, `buildCrmCredentials()` sẽ ném `TypeError: Cannot destructure property 'email' of 'undefined'`.
- Bonus: mặc định `email = requireEnv(...)` chỉ được tính khi không truyền `email` → lazy, test truyền email riêng không cần env.

Playwright dùng pattern này khắp nơi: `getByRole('button', { name: 'Login', exact: true })`, `page.goto(url, { waitUntil: 'load' })`.

---

#### Q6 (Middle). Giải thích scope, block scope, closure. Vì sao không dùng `var`?

**Trả lời / Answer:**
- **Scope**: vùng code nhìn thấy một biến. JS tra biến **từ trong ra ngoài** (*scope chain*).
- **Block scope**: `let`/`const` chỉ sống trong cặp `{}` gần nhất (`if`, `for`, khối trơn).
- `var` chỉ có **function scope** → "lọt" ra ngoài `if`/`for`, được hoisting với giá trị `undefined`, và chỉ có **một** biến cho cả vòng lặp → bug kinh điển với callback:
  ```js
  for (var i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 3 3 3
  for (let i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 0 1 2
  ```
- **Closure**: hàm nhớ các biến của scope nơi nó được tạo, kể cả khi scope đó đã chạy xong. Ví dụ Page Object dạng hàm `crmLoginPage(page)` trả về các method vẫn dùng được `page` và locator.

Trong test: biến khai báo ở cấp file và bị test sửa (`let user;`) gây phụ thuộc thứ tự, flaky khi chạy song song → đặt biến trong test hoặc dùng fixture.

---

#### Q7 (Middle). Callback là gì? Đọc giúp tôi dòng `test('login', async ({ page }) => { ... })`.

**Trả lời / Answer:**
Callback là hàm truyền vào hàm khác để hàm kia **gọi lại** vào thời điểm nó quyết định.

Đọc dòng trên:
1. `test(...)` — **gọi hàm** `test` với 2 đối số.
2. `'login'` — đối số 1: tên test.
3. `async ({ page }) => { ... }` — đối số 2: **callback** là một **async arrow function**. Playwright *đăng ký* nó, và khi chạy test sẽ gọi nó với Object fixtures `{ page, context, browser, request, ... }` cùng `testInfo`.
4. `({ page })` — **destructuring** tham số: chỉ lấy fixture `page`. Playwright đọc pattern này để biết cần khởi tạo fixture nào (vì vậy **bắt buộc** dùng destructuring ở tham số đầu).
5. `async` — vì bên trong dùng `await` cho các thao tác trình duyệt (trả Promise).
6. `});` — `}` đóng thân callback, `)` đóng lời gọi `test(`.

---

#### Q8 (Middle+). Vì sao `forEach(async ...)` nguy hiểm trong Playwright? Sửa thế nào?

**Trả lời / Answer:**
`Array.prototype.forEach` gọi callback nhưng **bỏ qua giá trị trả về** — với callback async, đó là Promise → không ai `await`. Hệ quả: dòng sau `forEach` chạy ngay trong khi các thao tác chưa xong; test có thể kết thúc trước, lỗi trong callback thành *unhandled rejection*, kết quả flaky.

```ts
// ❌
['Dashboard', 'Customers'].forEach(async (name) => {
  await expect(page.getByRole('link', { name })).toBeVisible();
});

// ✅ tuần tự / sequential
for (const name of ['Dashboard', 'Customers']) {
  await expect(page.getByRole('link', { name })).toBeVisible();
}

// ✅ song song khi các thao tác độc lập, chỉ đọc / parallel for independent read-only checks
await Promise.all(['Dashboard', 'Customers'].map((name) =>
  expect(page.getByRole('link', { name })).toBeVisible()));
```

Thao tác **làm thay đổi trang** (fill, click) phải tuần tự. Bật ESLint `@typescript-eslint/no-floating-promises` + `no-misused-promises` để bắt sớm.

---

#### Q9 (Middle+). Arrow function và `this`: khi nào **không** được dùng arrow?

**Trả lời / Answer:**
Arrow không có `this` riêng; nó lấy `this` của scope bao ngoài lúc được tạo. Vì vậy:
- ❌ Không dùng arrow làm **method của object literal** cần `this`: `{ url: '/x', open: () => this.url }` → `this` không phải object.
- ❌ Không dùng làm constructor (`new`), không có `arguments`.
- ✅ Rất hợp làm **callback bên trong method của class** vì giữ đúng `this` của instance:
  ```ts
  class CustomersPage {
    constructor(private page: Page) {}
    async names() {
      const texts = await this.page.locator('table#clients tbody tr td:nth-child(2)').allInnerTexts();
      return texts.map((t) => t.trim()); // arrow giữ this nếu cần dùng bên trong
    }
  }
  ```
- Thuộc tính class dạng arrow (`login = async () => {...}`) có `this` cố định nhưng tạo bản sao hàm cho mỗi instance và không nằm trên prototype — dùng khi cần truyền method làm callback rời.

---

#### Q10 (Senior). Bạn thiết kế helper chuẩn bị credentials cho một test suite lớn thế nào?

**Trả lời / Answer:**
1. **Một nguồn sự thật**: chỉ một module (`utils/credentials.ts`) đọc `process.env`; các nơi khác nhận credentials qua tham số/fixture.
2. **Fail fast**: `requireEnv(name)` ném lỗi rõ ràng; có thể kiểm tra sớm trong `globalSetup` để không chạy 500 test rồi mới fail hàng loạt.
3. **Tách thuần / I/O**: validator là hàm thuần; `requireEnv(name, env = process.env)` cho phép inject env giả → unit test không cần `.env`.
4. **Object tham số + mặc định lazy**: `buildCredentials({ role = 'admin', ...overrides } = {})`.
5. **Bảo mật**: không hardcode, không log password, che email trong tên step/report, `.env` trong `.gitignore`, CI dùng secrets; cẩn thận trace/screenshot có thể chứa giá trị nhập.
6. **Theo vai trò & môi trường**: map role → biến env; `test.skip(!hasCredentialsFor('staff'), 'lý do')` thay vì pass giả.
7. **Hiệu năng**: không đăng nhập UI trong mọi test — đăng nhập một lần lưu `storageState` (Bài 11), cung cấp qua fixture (Bài 10).
8. **Dữ liệu negative** tạo duy nhất (`Date.now()`/faker), hạn chế số lần đăng nhập sai trên môi trường dùng chung.

---

### Phần B — Tình huống thực tế / Real scenarios

---

#### Tình huống 1 / Scenario 1: Test đăng nhập fail trên CI với lỗi khó hiểu

> Trên máy bạn test pass. Trên CI fail sau 30 giây: `Error: expect(page).toHaveTitle(expected) ... Received: "Login"` hoặc `locator.fill: value: expected string, got undefined`. Code:
> ```ts
> await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
> ```

**Giải quyết từng bước / Step by step**
1. **Đọc lỗi**: `got undefined` → giá trị truyền vào `fill` là `undefined` → biến môi trường không tồn tại trên CI. Dấu `!` chỉ tắt cảnh báo TypeScript, không tạo ra giá trị.
2. **Kiểm tra cấu hình CI**: secrets `CRM_USER`, `CRM_PASSWORD` đã khai báo chưa, đã map vào `env:` của job chưa (file `.env` không có trên CI vì nằm trong `.gitignore`).
3. **Sửa code để fail fast** bằng helper:
   ```ts
   import { buildCrmCredentials } from '../utils/crm-credentials';

   test('đăng nhập CRM', async ({ page }) => {
     const credentials = buildCrmCredentials();       // thiếu env → lỗi rõ: "Thiếu biến môi trường CRM_USER"
     const loginPage = crmLoginPage(page);
     await loginPage.open();
     await loginPage.login(credentials);
     await loginPage.expectLoggedIn();
   });
   ```
4. **(Tuỳ chọn)** kiểm tra env một lần trong `globalSetup` để dừng toàn bộ lượt chạy sớm.
5. **Bài học**: không dùng `!`/`?? ''` với dữ liệu bắt buộc; thông báo lỗi phải nói *thiếu gì, sửa ở đâu*.

---

#### Tình huống 2 / Scenario 2: Test kiểm tra menu lúc pass lúc fail (flaky)

> Đồng nghiệp viết:
> ```ts
> test('menu có đủ mục', async ({ page }) => {
>   await loginAsAdmin(page);
>   const menus = ['Dashboard', 'Customers', 'Leads', 'Reports'];
>   menus.forEach(async (name) => {
>     await expect(page.locator('#side-menu').getByRole('link', { name })).toBeVisible();
>   });
> });
> ```
> Test luôn pass — kể cả khi bạn cố tình đổi `'Leads'` thành `'Khong-co'`. Đôi khi log có `Target page, context or browser has been closed`.

**Giải quyết từng bước**
1. **Chẩn đoán**: `forEach` không đợi callback async → test callback kết thúc ngay, Playwright đóng page, các `expect` chạy sau đó hoặc lỗi bị nuốt → "pass giả" + log lỗi lạ.
2. **Sửa** bằng `for...of` (hoặc `Promise.all` vì chỉ đọc):
   ```ts
   test('menu có đủ mục', async ({ page }) => {
     await loginAsAdmin(page);
     const sideMenu = page.locator('#side-menu');
     for (const name of ['Dashboard', 'Customers', 'Leads', 'Reports']) {
       await expect(sideMenu.getByRole('link', { name, exact: true })).toBeVisible();
     }
   });
   ```
3. **Kiểm chứng**: đổi một tên thành `'Khong-co'` → test phải **fail** với thông báo rõ. *A test that cannot fail is not a test.*
4. **Phòng ngừa**: bật ESLint `@typescript-eslint/no-floating-promises`, `no-misused-promises`; review code chú ý mọi callback `async` truyền vào API không đợi Promise.

---

#### Tình huống 3 / Scenario 3: Hàm tạo khách hàng bị "dính" dữ liệu giữa các test

> Helper:
> ```ts
> let companyName = `pw-course-${Date.now()}`;          // cấp file
> export async function createCustomer(page: Page, city: string, phone: string, website: string) {
>   await page.goto('https://crm.anhtester.com/admin/clients/client');
>   await page.getByLabel('Company').fill(companyName);
>   // ...
> }
> ```
> Chạy song song 4 worker → các test tạo trùng tên công ty, test tìm kiếm thấy 2 dòng thay vì 1; thêm tham số mới `vat` làm hỏng 15 lời gọi.

**Giải quyết từng bước**
1. **Nguyên nhân 1 — scope**: `companyName` tính **một lần** khi nạp file; mọi test trong cùng worker dùng chung giá trị. Đưa việc sinh tên vào **tham số mặc định** (tính lúc gọi) và thêm yếu tố ngẫu nhiên để tránh trùng giữa worker cùng mili-giây.
2. **Nguyên nhân 2 — tham số vị trí**: thêm tham số làm lệch thứ tự → chuyển sang **Object tham số**.
3. **Code sửa**:
   ```ts
   import { expect, type Page } from '@playwright/test';

   type CustomerInput = { company?: string; city?: string; phone?: string; website?: string; vat?: string };

   export const uniqueCompanyName = (prefix = 'pw-course') =>
     `${prefix}-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`;

   export async function createCustomer(
     page: Page,
     { company = uniqueCompanyName(), city = '', phone = '', website = '', vat = '' }: CustomerInput = {},
   ): Promise<string> {
     await page.goto('https://crm.anhtester.com/admin/clients/client');
     await page.getByLabel('Company').fill(company);
     if (vat) await page.getByLabel('VAT Number').fill(vat);
     if (phone) await page.getByLabel('Phone').fill(phone);
     if (website) await page.getByLabel('Website').fill(website);
     if (city) await page.getByLabel('City').fill(city);
     await page.getByRole('button', { name: 'Save' }).first().click();
     await expect(page).toHaveURL(/\/admin\/clients\/client\/\d+/); // URL có id khách hàng mới — tự Inspect để xác nhận
     return company;
   }
   ```
4. **Trong test**: giữ tên trả về trong biến **của test** và dọn dẹp sau test:
   ```ts
   test('tìm thấy khách hàng vừa tạo', async ({ page }) => {
     const company = await createCustomer(page, { city: 'Hà Nội' });
     await page.goto('https://crm.anhtester.com/admin/clients');
     await page.getByPlaceholder('Search...').fill(company);
     await expect(page.locator('table#clients tbody tr')).toHaveCount(1);
     await expect(page.locator('table#clients')).toContainText(company);
     // cleanup: xoá khách hàng `company` (afterEach / fixture — Bài 8, 10)
   });
   ```
5. **Kết quả**: mỗi lần gọi một tên duy nhất; thêm `vat` không làm hỏng lời gọi cũ; test độc lập, chạy song song an toàn.

---

#### Tình huống 4 / Scenario 4: Không bắt được hộp thoại xác nhận

> Test bấm "Delete" rồi mới đăng ký `page.on('dialog', ...)`; dialog bị Playwright tự đóng (dismiss) và test fail vì dữ liệu không bị xoá.

**Giải quyết**
1. Playwright mặc định **tự dismiss** dialog nếu không có listener. Listener là callback → phải đăng ký **trước** hành động gây ra dialog.
2. Minh hoạ bằng `page.setContent` (HTML nhỏ tự tạo vì ví dụ cần native `confirm`):
   ```ts
   import { test, expect } from '@playwright/test';

   test('chấp nhận confirm trước khi xoá', async ({ page }) => {
     await page.setContent(`
       <button onclick="document.body.dataset.result = confirm('Xoá?') ? 'deleted' : 'kept'">Delete</button>`);

     page.once('dialog', (dialog) => dialog.accept()); // ✅ đăng ký TRƯỚC khi click
     await page.getByRole('button', { name: 'Delete' }).click();

     await expect(page.locator('body')).toHaveAttribute('data-result', 'deleted');
   });
   ```
3. Dùng `page.once` khi chỉ cần xử lý một dialog, tránh listener tồn tại lâu ảnh hưởng bước sau.

---

[← Quay lại bài học / Back to lesson](./README.md) · [← Bài tập / Practice](./bai-tap.md)
