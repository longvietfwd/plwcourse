# 6. Kiểm tra kiến thức / Knowledge check — Bài 5: Class, constructor, kế thừa và POM

> Tự trả lời **thành tiếng** trước, rồi mới đọc đáp án. *Answer out loud first, then compare.*

## Mục lục / Table of contents

- [Phần A — Câu hỏi phỏng vấn / Interview questions](#phần-a--câu-hỏi-phỏng-vấn--interview-questions)
- [Phần B — Tình huống thực tế / Real scenarios](#phần-b--tình-huống-thực-tế--real-scenarios)
- [Quay lại bài học / Back to lesson](./README.md) · [Bài tập / Exercises](./bai-tap.md)

---

## Phần A — Câu hỏi phỏng vấn / Interview questions

### Câu 1 (Junior) — Class và object khác nhau thế nào? / Class vs object?

**Trả lời:** Class là **khuôn mẫu** (bản vẽ) mô tả object sẽ có property và method gì. Object (instance) là **một thể hiện
cụ thể** được tạo từ class bằng `new`, có dữ liệu riêng. Một class tạo được nhiều object.
*A class is a blueprint; an object is a concrete instance created from it with `new`.*

```js
class LoginPage { constructor(page) { this.page = page; } }
const a = new LoginPage(pageA);   // object 1
const b = new LoginPage(pageB);   // object 2, dữ liệu riêng
```

Trong Playwright: `Page`, `Locator`, `BrowserContext` là class; `page` mà test nhận được là một instance.

---

### Câu 2 (Junior) — Constructor dùng để làm gì? Có thể `async` không? / What is a constructor for? Can it be async?

**Trả lời:**
- Constructor là method đặc biệt chạy **tự động một lần** khi `new`, dùng để thiết lập trạng thái ban đầu (gán `this.page`, khai báo locator).
- Mỗi class tối đa **một** constructor; không viết thì JS tạo constructor mặc định (class con: `constructor(...args) { super(...args); }`).
- **Không** được `async`: `async constructor()` là `SyntaxError`. `new` luôn trả về object ngay, không trả Promise.
- Vì vậy page object đặt việc bất đồng bộ (`goto`, `fill`, `click`) trong method `async` như `open()`, `login()`. Nếu thật sự cần
  khởi tạo bất đồng bộ, dùng **static async factory**:

```js
class DashboardPage extends BasePage {
  static async openFrom(page) {
    const p = new DashboardPage(page);
    await p.open();
    return p;
  }
}
const dashboard = await DashboardPage.openFrom(page);
```

---

### Câu 3 (Junior) — `this` trong class trỏ tới đâu? Vì sao có lúc `this` là `undefined`? / What does `this` refer to?

**Trả lời:** `this` là object **đứng trước dấu chấm khi gọi**. Giá trị phụ thuộc *cách gọi*, không phụ thuộc nơi viết hàm.
Khi tách method khỏi object (`const f = obj.method` hoặc truyền `obj.method` làm callback), lời gọi `f()` không còn object
đứng trước → trong class (strict mode) `this` là `undefined` → `TypeError`.

```js
const login = loginPage.login;
await login(u, p); // ❌ TypeError: Cannot read properties of undefined (reading 'fillCredentials')

await loginPage.login(u, p);                 // ✅
const bound = loginPage.login.bind(loginPage); // ✅ cố định this
```

Arrow function **không có `this` riêng** — nó lấy `this` của phạm vi bao ngoài; vì thế field dạng `login = async () => {...}` luôn
gắn với instance (đổi lại mỗi instance có một bản hàm riêng).

---

### Câu 4 (Junior+) — `extends` và `super` dùng thế nào? Quên `super()` thì sao? / How do extends and super work?

**Trả lời:**
- `class LoginPage extends BasePage` — `LoginPage` kế thừa property/method của `BasePage` qua prototype chain.
- `super(page)` trong constructor con gọi constructor cha. **Phải** gọi trước khi truy cập `this`, nếu không:
  `ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor`.
- `super.open(path)` trong method con gọi phiên bản method của cha (tái sử dụng rồi mở rộng).
- Nếu class con không viết constructor, JS tự gọi `super(...args)` — không cần viết constructor rỗng.

---

### Câu 5 (Middle) — Override là gì? Khác overload thế nào? / Overriding vs overloading?

**Trả lời:**
- **Override (ghi đè):** class con định nghĩa lại method trùng tên của class cha (`LoginPage.open()` thay `BasePage.open()`).
  JS chọn phiên bản theo **class thật của object lúc runtime** → nền tảng của đa hình.
- **Overload (nạp chồng):** nhiều hàm cùng tên khác danh sách tham số (Java/C#). **JS không hỗ trợ overload thật** — khai báo
  hai method cùng tên trong một class thì cái sau ghi đè cái trước. Muốn "overload" trong JS: dùng tham số mặc định/options object
  (`login(email, password, { rememberMe = false } = {})`). TypeScript có *overload signatures* nhưng vẫn chỉ một thân hàm (bài 7).

---

### Câu 6 (Middle) — Đóng gói trong JS làm bằng cách nào? `_field` và `#field` khác gì? / Encapsulation: `_field` vs `#field`?

**Trả lời:**

| | `_token` | `#token` |
|---|---|---|
| Bản chất | Quy ước đặt tên | Private thật (ngôn ngữ đảm bảo, ES2022) |
| Truy cập từ ngoài | Được (`obj._token`) | Không — `obj.#token` ngoài class là `SyntaxError` |
| Class con truy cập | Được | **Không** (private chỉ trong class khai báo) |
| `Object.keys`, `JSON.stringify` | Có xuất hiện | Không xuất hiện |

Ngoài ra còn getter không có setter (chỉ đọc), closure, và `Object.freeze`. Trong POM: giấu selector/bước chi tiết, lộ method
nghiệp vụ. Lưu ý TypeScript `private` (bài 7) chỉ kiểm tra lúc compile, còn `#` private cả lúc runtime.

---

### Câu 7 (Middle) — Class field là gì? Thứ tự khởi tạo field và constructor? / Class fields and initialization order?

**Trả lời:** Class field khai báo property trong thân class: `retries = 2;`, `#secret;`, `static BASE_URL = '...'`.
Thứ tự khi `new Child()`:
1. Constructor con chạy tới `super(...)`.
2. Constructor cha chạy: **field của cha** được khởi tạo trước, rồi thân constructor cha.
3. Quay lại con: **field của con** được khởi tạo ngay sau khi `super()` trả về, rồi phần còn lại của thân constructor con.

Hệ quả: field không được phụ thuộc vào thứ chỉ gán trong thân constructor:

```js
class LoginPage {
  emailInput = this.page.getByLabel('Email Address'); // ❌ this.page chưa có → TypeError
  constructor(page) { this.page = page; }
}
```

Nhưng trong class con, field **được** dùng `this.page` nếu `page` đã gán ở constructor **cha**:

```js
class LoginPage extends BasePage {
  emailInput = this.page.getByLabel('Email Address'); // ✅ BasePage đã gán this.page trong super()
}
```

(Cách này hợp lệ nhưng ít tường minh; nhiều đội vẫn chọn gán locator trong constructor cho dễ đọc.)

---

### Câu 8 (Middle+) — Đa hình là gì, cho ví dụ trong automation? / Polymorphism in test automation?

**Trả lời:** Cùng một lời gọi method, mỗi object thực thi theo cách của class nó. Ví dụ smoke test:

```js
for (const PageClass of [LoginPage, ForgotPasswordPage]) {
  test(`${PageClass.name} loads`, async ({ page }) => {
    const po = new PageClass(page);
    await po.open();          // mỗi class mở URL riêng
    await po.expectLoaded();  // mỗi class tự định nghĩa "đã tải"
  });
}
```

Lợi ích: loại bỏ chuỗi `if (type === ...)`, thêm trang mới không sửa vòng lặp (Open/Closed principle).

---

### Câu 9 (Middle+) — Page Object Model là gì? Lợi ích và hạn chế? / What is POM? Pros and cons?

**Trả lời:** POM là design pattern: mỗi trang/thành phần UI là một class chứa locator + hành động; test chỉ chứa kịch bản và assertion.

- **Lợi ích:** giảm lặp code; UI đổi chỉ sửa một chỗ; test đọc như nghiệp vụ; dễ onboard người mới; tái sử dụng bước (login).
- **Hạn chế / rủi ro:** thêm một lớp trừu tượng; page object phình to ("God object"); kế thừa sâu khó hiểu; giấu assertion
  quá kỹ khiến test khó đọc; tạo method cho mọi click nhỏ (*over-engineering*).
- **Cách giữ POM khỏe:** class nhỏ theo trang/component, method nghiệp vụ, kế thừa nông, composition cho thành phần dùng chung,
  locator role/label, không `waitForTimeout`, đưa page object vào fixture (bài 10).

---

### Câu 10 (Senior) — Kế thừa hay composition cho page object? / Inheritance or composition?

**Trả lời:** Dùng câu hỏi **"is-a" vs "has-a"**:
- `LoginPage` **là một** trang → `extends BasePage` (chung: `page`, `open`, helper URL).
- `DashboardPage` **có một** side menu, header, modal → composition: `this.sideMenu = new SideMenu(page)`.

Lý do ưu tiên composition: kế thừa ràng buộc chặt (đổi cha ảnh hưởng mọi con — *fragile base class*), JS chỉ kế thừa **một** cha,
trong khi một trang có thể có nhiều component. Quy tắc thực tế: tối đa `BasePage → XxxPage`; component (menu, table, datepicker)
là class riêng ghép vào. `BasePage` chỉ chứa những gì **mọi** trang đều cần — trang Login không có menu nên menu không đặt ở `BasePage`.

---

### Câu 11 (Senior) — Page object có nên chứa `expect`? / Should page objects contain assertions?

**Trả lời:** Có hai quan điểm; thực tế thường kết hợp:
- **Không** đặt assertion **nghiệp vụ của từng test case** trong page object (ví dụ "tổng tiền = 100") — để trong test cho rõ mục đích
  và để method dùng được cho cả test positive/negative.
- **Được** có helper kiểm tra trạng thái trang dùng chung như `expectLoaded()` — tránh lặp, và dùng web-first assertion (tự chờ)
  thay cho `waitForTimeout`.
- Method hành động (`login()`) không nên tự `expect` thành công — nếu không test "sai mật khẩu" không dùng được `login()`.

---

## Phần B — Tình huống thực tế / Real scenarios

### Tình huống 1 — Dev đổi giao diện login, 40 test cùng fail / UI change breaks 40 tests

**Bối cảnh:** Team cũ viết `page.locator('#email')`, `page.locator('button[type="submit"]')` trực tiếp trong 40 file test.
Dev đổi id ô email và thêm một nút submit khác trên trang → 40 test fail với *timeout* hoặc *strict mode violation*.

**Giải quyết từng bước / Step by step**

1. **Xác nhận nguyên nhân:** mở trace/HTML report của một test fail → thấy locator không tìm thấy / khớp 2 phần tử.
2. **Tạo `BasePage` và `LoginPage`** gom toàn bộ locator + hành động login vào một chỗ, dùng locator theo label/role
   (bám nội dung người dùng thấy, ít phụ thuộc id):

   ```js
   export class LoginPage extends BasePage {
     static PATH = '/admin/authentication';
     constructor(page) {
       super(page);
       this.emailInput = page.getByLabel('Email Address');
       this.passwordInput = page.getByLabel('Password', { exact: true });
       this.loginButton = page.getByRole('button', { name: 'Login' });
     }
     async open() { await super.open(LoginPage.PATH); }
     async login(email, password) {
       await this.emailInput.fill(email);
       await this.passwordInput.fill(password);
       await this.loginButton.click();
       return new DashboardPage(this.page);
     }
   }
   ```

3. **Refactor test từng nhóm** (tìm `#email` bằng search của IDE), thay bằng:

   ```js
   const loginPage = new LoginPage(page);
   await loginPage.open();
   const dashboard = await loginPage.login(process.env.CRM_USER, process.env.CRM_PASSWORD);
   await dashboard.expectLoaded();
   ```

4. **Chạy lại toàn bộ**, so sánh số test pass trước/sau.
5. **Phòng ngừa:** thêm quy tắc review "không locator trong file `*.spec`", (tuỳ chọn) rule ESLint cấm `page.locator(` trong thư mục `tests/`.
   Lần sau UI đổi → sửa **1** file.

---

### Tình huống 2 — `TypeError: Cannot read properties of undefined (reading 'getByLabel')` khi tạo page object

**Bối cảnh:** Một bạn junior viết:

```js
export class LoginPage extends BasePage {
  emailInput = this.page.getByLabel('Email Address');
  constructor(page) {
    super(page);
  }
}
```

với `BasePage`:

```js
export class BasePage {
  #page;
  constructor(page) { this.#page = page; }
}
```

**Phân tích / Analysis**

1. Đọc thông báo: `undefined` ở chỗ `.getByLabel` → `this.page` là `undefined`.
2. `BasePage` lưu vào **private** `#page`, không phải `this.page` → class con không có `this.page`, và cũng **không thể** đọc
   `this.#page` của cha (private không kế thừa truy cập).
3. Field `emailInput` của class con khởi tạo ngay sau `super()` — thứ tự đúng, nhưng giá trị cần thì không tồn tại.

**Sửa / Fix** — lộ `page` cho class con (public hoặc qua getter), và gán locator trong constructor cho tường minh:

```js
export class BasePage {
  constructor(page) {
    this.page = page;                     // public để class con dùng
  }
}

export class LoginPage extends BasePage {
  constructor(page) {
    super(page);                          // 1) gọi cha trước
    this.emailInput = page.getByLabel('Email Address'); // 2) rồi mới khai báo locator
  }
}
```

**Bài học:** `#private` chỉ dành cho chính class đó; muốn chia sẻ cho class con thì dùng property thường (hoặc getter).
Luôn đọc kỹ dòng lỗi đầu tiên — nó chỉ thẳng vào thuộc tính bị `undefined`.

---

### Tình huống 3 — Test login lúc pass lúc fail (flaky) sau khi "thêm chờ cho chắc"

**Bối cảnh:** Page object có:

```js
async login(email, password) {
  this.emailInput.fill(email);                 // quên await
  this.passwordInput.fill(password);           // quên await
  await this.loginButton.click();
  await this.page.waitForTimeout(3000);        // ❌ "chờ cho chắc"
}
```

và test gọi `loginPage.login(...)` **không `await`**, sau đó `expect(page).toHaveTitle(/Dashboard/)`.

**Giải quyết từng bước**

1. **Bật trace** (`npx playwright test --trace on` khi chạy thử) → thấy click "Login" diễn ra khi ô password còn rỗng ở một số lần chạy.
2. **Nguyên nhân 1:** thiếu `await` trước `fill()` → các bước chạy chồng nhau, thứ tự không đảm bảo.
3. **Nguyên nhân 2:** test không `await loginPage.login()` → assertion chạy trước khi login xong.
4. **Nguyên nhân 3:** `waitForTimeout(3000)` che giấu vấn đề, làm test chậm, mà mạng chậm hơn 3s vẫn fail.
5. **Sửa:**

   ```js
   async login(email, password) {
     await this.emailInput.fill(email);
     await this.passwordInput.fill(password);
     await this.loginButton.click();
     return new DashboardPage(this.page);
   }
   ```

   ```js
   const dashboard = await loginPage.login(process.env.CRM_USER, process.env.CRM_PASSWORD);
   await dashboard.expectLoaded(); // toHaveURL + toHaveTitle tự retry tới timeout
   ```

6. **Phòng ngừa:** bật rule ESLint `@typescript-eslint/no-floating-promises` (khi chuyển sang TS ở bài 7) hoặc
   `eslint-plugin-playwright` (`missing-playwright-await`, `no-wait-for-timeout`); review code không chấp nhận `waitForTimeout`.

---

### Tình huống 4 — Trang mới "Leads" cần thêm vào smoke test mà không sửa code cũ

**Bối cảnh:** Smoke test hiện tại có chuỗi `if (name === 'Customers') ... else if (name === 'Support') ...`. Lead yêu cầu thêm trang
"Leads" và sau này còn nhiều trang nữa.

**Giải quyết từng bước**

1. Chuyển mỗi trang thành class `extends BasePage` có `static MENU_NAME`, `static PATH`, `expectLoaded()`.
2. `SideMenu.goTo(PageClass)` nhận class làm tham số và trả về `new PageClass(page)` (xem Bài tập 5).
3. Smoke test chỉ còn một vòng lặp đa hình:

   ```js
   const menuPages = [CustomersPage, TicketsPage, LeadsPage];
   for (const PageClass of menuPages) {
     test(`menu → ${PageClass.MENU_NAME}`, async ({ page }) => {
       const dashboard = await loginAsAdmin(page);
       const target = await dashboard.sideMenu.goTo(PageClass);
       await target.expectLoaded();
     });
   }
   ```

4. Thêm `LeadsPage`: **kiểm tra DOM thật trước** (URL, phần tử đặc trưng) rồi mới viết `expectLoaded()`; không đoán selector.
5. Kết quả: thêm trang = thêm 1 class + 1 phần tử trong mảng; không sửa `SideMenu` hay vòng lặp (*Open/Closed principle*).
