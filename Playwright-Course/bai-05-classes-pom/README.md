# Bài 5 — Class, constructor và kế thừa (extends) trong JavaScript
# Lesson 5 — Classes, constructors and inheritance (extends) in JavaScript

> Mục tiêu / Goal: hiểu class đủ sâu để tự viết **Page Object** đầu tiên cho trang đăng nhập CRM
> (https://crm.anhtester.com/admin/authentication). Bài 7 sẽ viết lại bằng TypeScript, bài 10 sẽ đi sâu POM + Fixture.
>
> Code trong bài là **JavaScript hiện đại (ES2022+)**. Code Playwright dùng ES module (`import`/`export`) —
> nếu tự chạy thử, project cần `"type": "module"` trong `package.json` hoặc đổi đuôi file sang `.mjs`/`.ts`.

## Mục lục / Table of contents

- [1. Vì sao cần class — class và object là gì / Why classes — what are classes and objects](#1-vì-sao-cần-class--class-và-object-là-gì--why-classes--what-are-classes-and-objects)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Cú pháp và cách sử dụng / Syntax & usage](#12-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#13-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [1.4 Best Practices](#14-best-practices)
- [2. Cú pháp class, constructor và method / Class syntax, constructor and methods](#2-cú-pháp-class-constructor-và-method--class-syntax-constructor-and-methods)
  - [2.1 Kiến thức nền tảng / Foundations](#21-kiến-thức-nền-tảng--foundations)
  - [2.2 Cú pháp và cách sử dụng / Syntax & usage](#22-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#23-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [2.4 Best Practices](#24-best-practices)
- [3. Kế thừa với extends và super / Inheritance with extends and super](#3-kế-thừa-với-extends-và-super--inheritance-with-extends-and-super)
  - [3.1 Kiến thức nền tảng / Foundations](#31-kiến-thức-nền-tảng--foundations)
  - [3.2 Cú pháp và cách sử dụng / Syntax & usage](#32-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#33-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [3.4 Best Practices](#34-best-practices)
- [4. Đóng gói, đa hình và class field / Encapsulation, polymorphism and class fields](#4-đóng-gói-đa-hình-và-class-field--encapsulation-polymorphism-and-class-fields)
  - [4.1 Kiến thức nền tảng / Foundations](#41-kiến-thức-nền-tảng--foundations)
  - [4.2 Cú pháp và cách sử dụng / Syntax & usage](#42-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#43-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [4.4 Best Practices](#44-best-practices)
- [5. Thực hành: class trang đăng nhập — bước đầu của Page Object Model / Hands-on: Login page class — first step of POM](#5-thực-hành-class-trang-đăng-nhập--bước-đầu-của-page-object-model--hands-on-login-page-class--first-step-of-pom)
  - [5.1 Kiến thức nền tảng / Foundations](#51-kiến-thức-nền-tảng--foundations)
  - [5.2 Cú pháp và cách sử dụng / Syntax & usage](#52-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#53-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [5.4 Best Practices](#54-best-practices)
- [Tóm tắt / Summary](#tóm-tắt--summary)
- [Tiếp theo / Next](#tiếp-theo--next)

---

## 1. Vì sao cần class — class và object là gì / Why classes — what are classes and objects

### 1.1 Kiến thức nền tảng / Foundations

#### Ví dụ đời thường / Everyday analogy

Hãy nghĩ tới **bản vẽ thiết kế một ngôi nhà** và **những ngôi nhà thật** được xây từ bản vẽ đó.

- **Bản vẽ** chỉ có một bản, mô tả: nhà có mấy phòng, cửa ở đâu, bật đèn thế nào. Bản thân bản vẽ không ở được.
- **Ngôi nhà thật** thì có thể xây nhiều căn từ cùng bản vẽ. Mỗi căn có **dữ liệu riêng** (màu sơn, chủ nhà, số nhà)
  nhưng **hành vi giống nhau** (mở cửa, bật đèn).

Trong lập trình:

| Đời thường / Real life | Lập trình / Programming | Ví dụ / Example |
|---|---|---|
| Bản vẽ / Blueprint | **Class** | `class LoginPage { ... }` |
| Ngôi nhà thật / Real house | **Object / Instance** | `const loginPage = new LoginPage(page)` |
| Đặc điểm (màu sơn, số nhà) | **Property / Field** (thuộc tính) | `loginPage.emailInput` |
| Hành động (mở cửa) | **Method** (phương thức) | `loginPage.login(email, pass)` |
| Xây nhà từ bản vẽ | **Instantiation** — dùng `new` | `new LoginPage(page)` |

**Định nghĩa / Definitions**

- **Object (đối tượng)**: một "gói" gồm dữ liệu (property) và hành vi (method) đi cùng nhau.
  *An object bundles data (properties) and behavior (methods) together.*
- **Class (lớp)**: khuôn mẫu (template) để tạo ra nhiều object có cùng cấu trúc và hành vi.
  *A class is a blueprint for creating many objects with the same shape and behavior.*
- **Instance (thể hiện)**: một object cụ thể được tạo từ class bằng `new`.
  *An instance is one concrete object created from a class with `new`.*

#### Vì sao cần class? / Why do we need classes?

Ở Bài 2 bạn đã biết object literal `{ ... }`. Vậy tại sao còn cần class?

1. **Tạo nhiều object giống nhau mà không copy-paste.** Có 50 user test → 1 class `User`, 50 lần `new User(...)`.
2. **Gom dữ liệu và hành vi vào một chỗ.** Locator của trang Login và hàm `login()` nằm chung một class,
   không rải rác trong 30 file test.
3. **Tái sử dụng bằng kế thừa.** Mọi trang đều cần `goto()`, `getTitle()` → viết 1 lần ở `BasePage`.
4. **Che giấu chi tiết (encapsulation).** Test chỉ gọi `loginPage.login()`; nếu UI đổi selector, chỉ sửa class.

#### Class giải quyết vấn đề gì trong Automation Testing? / What problem does it solve in test automation?

Không có class, test thường trông như sau (lặp lại ở mọi file):

```js
await page.goto('https://crm.anhtester.com/admin/authentication');
await page.locator('#email').fill(process.env.CRM_USER);
await page.locator('#password').fill(process.env.CRM_PASSWORD);
await page.locator('button[type="submit"]').click();
```

Nếu dev đổi `#email` thành `#user-email`, bạn phải sửa **mọi** file test. Đây là bài toán **bảo trì (maintainability)**.
Class + **Page Object Model (POM)** giải quyết: mỗi trang web = một class, locator và thao tác chỉ khai báo **một lần**.

#### Phân biệt các khái niệm dễ nhầm / Commonly confused concepts

| Khái niệm | Là gì | Khác class ở đâu |
|---|---|---|
| Object literal `{}` | Một object duy nhất, viết tay | Không có "khuôn" để tạo nhiều bản; không có `extends` |
| Factory function `createUser()` | Hàm trả về object mới | Cũng tạo nhiều object được, nhưng không dùng `new`, không `instanceof`, kế thừa phải tự làm |
| Constructor function `function User(){}` | Cách tạo "class" kiểu cũ (trước ES2015) | Class là cú pháp mới, rõ ràng hơn, có `extends`/`super`/private field |
| Class | Khuôn mẫu | — |
| Instance | Object tạo ra từ class | Class là bản vẽ; instance là ngôi nhà |

> 💡 Bên dưới, `class` trong JavaScript vẫn dựa trên **prototype**. `typeof LoginPage === 'function'`.
> Class chỉ là cú pháp đẹp và an toàn hơn (*syntactic sugar*) cho cơ chế prototype.
> *JavaScript classes are syntactic sugar over prototypes.*

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — Object literal vs class

```js
// Object literal: chỉ 1 object / only one object
const user1 = { name: 'An', role: 'admin' };

// Class: khuôn để tạo nhiều object / a blueprint for many objects
class User {
  constructor(name, role) {
    this.name = name;
    this.role = role;
  }
}

const user2 = new User('Bình', 'tester');
const user3 = new User('Chi', 'dev');

console.log(user2);                  // User { name: 'Bình', role: 'tester' }
console.log(user3.name);             // Chi
console.log(user2 instanceof User);  // true
console.log(user1 instanceof User);  // false
console.log(typeof User);            // function
```

Giải thích từng dòng / Line by line:

1. `const user1 = {...}` — object literal, không thuộc class nào (chỉ là `Object`).
2. `class User {` — khai báo class tên `User` (quy ước **PascalCase**).
3. `constructor(name, role)` — hàm đặc biệt chạy tự động khi gọi `new User(...)`.
4. `this.name = name` — gán giá trị vào **object đang được tạo** (`this`).
5. `new User('Bình', 'tester')` — tạo instance mới; `this` bên trong constructor chính là `user2`.
6. `instanceof` — kiểm tra object có được tạo từ class đó không.
7. `typeof User` là `'function'` — chứng minh class là "hàm đặc biệt".

#### Ví dụ 2 (trung bình) — Mỗi instance có dữ liệu riêng, dùng chung method

```js
class Counter {
  constructor() {
    this.count = 0;
  }
  increase() {
    this.count++;
    return this.count;
  }
}

const a = new Counter();
const b = new Counter();
a.increase();
a.increase();
b.increase();

console.log(a.count, b.count);              // 2 1
console.log(a.increase === b.increase);     // true  (method dùng chung qua prototype)
```

1. Mỗi `new Counter()` tạo một object riêng, `count` riêng.
2. `a.increase()` chỉ thay đổi `a.count`, không ảnh hưởng `b`.
3. `a.increase === b.increase` là `true`: method **không bị copy** cho từng instance mà nằm trên
   `Counter.prototype` — tiết kiệm bộ nhớ.

#### Ví dụ 3 (nâng cao) — Dữ liệu test (test data) dạng class

```js
class TestCustomer {
  constructor(company, phone) {
    this.company = company;
    this.phone = phone;
    this.createdAt = new Date().toISOString();
  }

  // Tạo tên duy nhất cho site demo dùng chung / unique name for shared demo
  static unique(prefix = 'pw-course') {
    return new TestCustomer(`${prefix}-${Date.now()}`, '0900000000');
  }

  toFormData() {
    return { Company: this.company, Phone: this.phone };
  }
}

const c = TestCustomer.unique();
console.log(c.company);       // pw-course-1795000000000 (số thay đổi theo thời gian)
console.log(c.toFormData());  // { Company: 'pw-course-1795...', Phone: '0900000000' }
```

1. `constructor` nhận dữ liệu, `createdAt` tự sinh.
2. `static unique()` — **static method** gọi trên class (`TestCustomer.unique()`), không cần instance; ở đây là
   "factory" tạo dữ liệu duy nhất bằng `Date.now()`.
3. `toFormData()` — method chuyển object sang dạng nhãn → giá trị để điền form (dùng ở 1.3).

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Bạn **đã dùng object của class** từ trước mà không để ý: `page`, `locator`, `expect` trong Playwright đều là instance
của các class (`Page`, `Locator`, ...). Ví dụ `page.getByLabel('Email Address')` trả về một instance `Locator`.

❌ **Code chưa tốt / Bad** — locator và thao tác lặp lại trong từng test:

```js
import { test, expect } from '@playwright/test';

test('login thành công', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.locator('#email').fill(process.env.CRM_USER);
  await page.locator('#password').fill(process.env.CRM_PASSWORD);
  await page.locator('button[type="submit"]').click();
  await expect(page).toHaveTitle(/Dashboard/);
});

test('mở trang quên mật khẩu', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication'); // lặp lại URL
  await page.locator('a[href*="forgot_password"]').click();          // selector CSS dễ vỡ
  await expect(page).toHaveURL(/forgot_password/);
});
```

✅ **Code tốt / Good** — dùng một class đại diện cho trang:

```js
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage.js';

test('login thành công', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER, process.env.CRM_PASSWORD);
  await expect(page).toHaveTitle(/Dashboard/);
});

test('mở trang quên mật khẩu', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.forgotPasswordLink.click();
  await expect(page).toHaveURL(/forgot_password/);
});
```

**Vì sao tốt hơn / Why better:** URL và locator chỉ khai báo một lần trong `LoginPage` (viết ở phần 5);
test đọc như kịch bản nghiệp vụ; khi UI đổi chỉ sửa một file.

### 1.4 Best Practices

**Lỗi hay gặp của người mới / Beginner mistakes**

1. Quên `new`:

   ```js
   const u = User('An', 'admin');
   // ❌ TypeError: Class constructor User cannot be invoked without 'new'
   const u2 = new User('An', 'admin'); // ✅
   ```

2. Dùng class trước khi khai báo (class **không được hoisting** như `function`):

   ```js
   const p = new Product(); // ❌ ReferenceError: Cannot access 'Product' before initialization
   class Product {}
   ```

   ✅ Khai báo class trước, hoặc đặt ở file riêng rồi `import`.

3. Tạo class cho thứ chỉ có dữ liệu, không hành vi, chỉ dùng 1 lần → object literal là đủ (YAGNI).

**Senior để ý gì / What seniors look for**

- Class có **một trách nhiệm** rõ ràng (*Single Responsibility*): `LoginPage` không chứa code của trang Customers.
- Tên class là **danh từ** (`LoginPage`, `CustomerForm`), tên method là **động từ** (`login`, `fillForm`).
- Không lạm dụng class: helper thuần (format ngày, random chuỗi) để là function là đủ.

**Tối ưu & bảo trì / Optimization & maintainability**

- Method đặt trong class body (nằm trên prototype) → dùng chung, không tốn bộ nhớ cho mỗi instance.
- Mỗi class một file, tên file trùng tên class (`LoginPage.js`) → dễ tìm, dễ import.

---

## 2. Cú pháp class, constructor và method / Class syntax, constructor and methods

### 2.1 Kiến thức nền tảng / Foundations

Một class gồm các phần / A class is made of:

| Thành phần | Tiếng Anh | Vai trò |
|---|---|---|
| `class Ten {}` | Class declaration | Khai báo khuôn mẫu |
| `constructor(...)` | Constructor | Hàm khởi tạo, chạy **một lần** mỗi khi `new`; thiết lập trạng thái ban đầu |
| `this` | Current instance | Trỏ tới object đang được tạo / đang gọi method |
| `tenMethod() {}` | Instance method | Hành vi của mỗi object |
| `static ten() {}` | Static method | Hàm thuộc về class, gọi bằng `TenClass.ten()` |
| `get ten() {}` / `set ten(v) {}` | Getter / Setter | Truy cập như property nhưng chạy code bên trong |

- **Constructor (hàm khởi tạo)**: method đặc biệt tên `constructor`, tự chạy khi `new`. Mỗi class chỉ có **tối đa một** constructor.
  *The constructor is a special method that runs automatically when `new` is used; at most one per class.*
- **Method (phương thức)**: hàm khai báo bên trong class, mô tả việc object có thể làm.
  *A method is a function defined inside a class describing what its objects can do.*
- **`this`**: tham chiếu tới object hiện tại. Giá trị của `this` phụ thuộc **cách gọi** hàm, không phải nơi viết hàm.
  *`this` refers to the current object; its value depends on how the function is called.*

**Phân biệt dễ nhầm / Don't confuse**

| | Instance method | Static method | Arrow function field |
|---|---|---|---|
| Khai báo | `login() {}` | `static create() {}` | `login = () => {}` |
| Gọi bằng | `obj.login()` | `ClassName.create()` | `obj.login()` |
| `this` là | object gọi nó | chính class | luôn là instance (gắn cố định) |
| Nằm ở | prototype (dùng chung) | class | mỗi instance một bản (tốn bộ nhớ hơn) |

Ngoài ra: class body luôn chạy ở **strict mode** — gán biến chưa khai báo sẽ báo lỗi ngay.

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

Cú pháp tổng quát / General syntax:

```js
class ClassName {                 // 1
  constructor(param1, param2) {   // 2
    this.prop1 = param1;          // 3
    this.prop2 = param2;
  }

  methodName(arg) {               // 4
    return this.prop1 + arg;      // 5
  }

  static helper() {               // 6
    return 'called on the class';
  }
}

const obj = new ClassName(1, 2);  // 7
obj.methodName(10);               // 8 -> 11
ClassName.helper();               // 9 -> 'called on the class'
```

1. Từ khoá `class` + tên PascalCase. Không có dấu `()` sau tên class.
2. `constructor` nhận tham số truyền vào `new ClassName(...)`.
3. `this.prop1 = ...` tạo property trên instance.
4. Method viết **không có** từ khoá `function`, giữa các method **không có dấu phẩy** (khác object literal).
5. Trong method dùng `this` để đọc dữ liệu của chính object.
6. `static` — gắn vào class, không gắn vào instance (`obj.helper` là `undefined`).
7. `new` tạo object rỗng, gán `this`, chạy constructor, trả về object.
8. Gọi instance method.
9. Gọi static method qua tên class.

#### Ví dụ 1 (đơn giản) — Constructor có giá trị mặc định

```js
class Browser {
  constructor(name = 'chromium', headless = true) {
    this.name = name;
    this.headless = headless;
  }
  describe() {
    return `${this.name} (headless: ${this.headless})`;
  }
}

console.log(new Browser().describe());                // chromium (headless: true)
console.log(new Browser('firefox', false).describe()); // firefox (headless: false)
```

1. Tham số mặc định `= 'chromium'` dùng khi không truyền.
2. `describe()` dùng template string và `this` để trả về mô tả.

#### Ví dụ 2 (trung bình) — Method gọi method khác, method chaining, getter

```js
class QueryBuilder {
  constructor(baseUrl) {
    this.baseUrl = baseUrl;
    this.params = {};
  }
  where(key, value) {
    this.params[key] = value;
    return this;                       // trả về chính object để nối tiếp / enable chaining
  }
  get url() {                          // getter: dùng như property
    const qs = new URLSearchParams(this.params).toString();
    return qs ? `${this.baseUrl}?${qs}` : this.baseUrl;
  }
}

const q = new QueryBuilder('https://book.anhtester.com/api/book')
  .where('limit', 5)
  .where('search', 'harry');

console.log(q.url); // https://book.anhtester.com/api/book?limit=5&search=harry
```

1. `this.params = {}` — mỗi builder có bộ tham số riêng.
2. `where()` ghi tham số rồi `return this` → cho phép `.where().where()` (*method chaining*).
3. `get url()` — **getter**: gọi `q.url` (không có `()`), bên trong tự tính chuỗi.
4. `URLSearchParams` (có sẵn trong Node/browser) ghép query string an toàn.

#### Ví dụ 3 (nâng cao) — Bẫy `this` bị mất / Losing `this`

```js
class Logger {
  constructor(prefix) {
    this.prefix = prefix;
  }
  log(msg) {
    console.log(`[${this.prefix}] ${msg}`);
  }
}

const logger = new Logger('LOGIN');
logger.log('start');                 // [LOGIN] start

const fn = logger.log;               // tách method khỏi object / detach the method
try {
  fn('oops');                        // this === undefined (strict mode)
} catch (e) {
  console.log(e.constructor.name);   // TypeError
}

// ['a', 'b'].forEach(logger.log);           // ❌ cũng TypeError: this bị mất (đã comment để code chạy tiếp)
['a', 'b'].forEach((m) => logger.log(m));    // ✅ [LOGIN] a  /  [LOGIN] b
const bound = logger.log.bind(logger);       // ✅ cố định this bằng bind
bound('ok');                                 // [LOGIN] ok
```

1. Gọi `logger.log(...)` → `this` là `logger` (đối tượng đứng trước dấu chấm).
2. `const fn = logger.log` chỉ lấy **hàm**, không mang theo object → gọi `fn()` thì `this` là `undefined`
   → truy cập `this.prefix` gây `TypeError`.
3. Truyền `logger.log` làm callback (Bài 3) cũng mất `this` y hệt.
4. Cách sửa: bọc arrow function `(m) => logger.log(m)` hoặc `bind(logger)`.

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Constructor của Page Object thường làm **hai việc**: lưu `page` và **khai báo locator**.
Locator trong Playwright là "lười" (*lazy*): tạo locator **không** truy cập DOM; chỉ khi `click()`/`fill()`/`expect`
mới đi tìm phần tử. Vì vậy khai báo locator trong constructor là an toàn, kể cả khi trang chưa mở.

❌ **Code chưa tốt / Bad** — làm việc bất đồng bộ trong constructor:

```js
class LoginPage {
  constructor(page) {
    this.page = page;
    page.goto('https://crm.anhtester.com/admin/authentication'); // ❌ constructor không thể await
    // Promise bị "thả trôi" (floating promise): test có thể chạy tiếp khi trang chưa tải xong,
    // lỗi điều hướng không được bắt đúng chỗ.
  }
}
```

✅ **Code tốt / Good** — constructor chỉ gán, việc bất đồng bộ đưa vào `async` method:

```js
class LoginPage {
  constructor(page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
  }

  async login(email, password) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}
```

**Vì sao / Why:** `constructor` không thể là `async` (*a constructor cannot be async*). Mọi thao tác trình duyệt
trả về Promise nên phải nằm trong method `async` và được `await` từ test.

### 2.4 Best Practices

**Lỗi hay gặp / Beginner mistakes**

| ❌ Sai | Hậu quả | ✅ Sửa |
|---|---|---|
| Đặt dấu phẩy giữa các method `login() {},` | `SyntaxError` | Không dùng dấu phẩy trong class body |
| Quên `this.`: `emailInput.fill(...)` | `ReferenceError: emailInput is not defined` | `this.emailInput.fill(...)` |
| `async constructor()` | `SyntaxError: Class constructor may not be an async method` | Dùng `async goto()` / static async factory |
| Quên `await` khi gọi `loginPage.login()` | Test chạy tiếp/kết thúc trước khi login xong → flaky | `await loginPage.login(...)` |
| Truyền `loginPage.login` làm callback | Mất `this` → `TypeError` | `() => loginPage.login(...)` |

**Senior để ý gì**

- Constructor **nhẹ, không side effect** (không gọi mạng, không điều hướng).
- Method trả về giá trị có ý nghĩa (ví dụ trả về page object tiếp theo) thay vì không trả gì — phần 5.
- Getter chỉ để **đọc/tính toán nhẹ**; không đặt thao tác `async` trong getter (getter không `await` được một cách tự nhiên).

**Tối ưu & bảo trì**

- Ưu tiên method thường (trên prototype) hơn arrow function field, trừ khi thật sự cần truyền method làm callback.
- Tham số nhiều (>3) → nhận một object: `constructor({ name, phone, city })` → dễ đọc, không phụ thuộc thứ tự.

---

## 3. Kế thừa với extends và super / Inheritance with extends and super

### 3.1 Kiến thức nền tảng / Foundations

**Ví dụ đời thường:** Mọi chiếc xe đều có `khởiĐộng()` và `phanh()`. Xe tải thêm `chởHàng()`, xe cứu thương thêm
`bậtCòi()`. Thay vì viết lại `khởiĐộng()` cho từng loại, ta để chúng **thừa hưởng** từ "Xe".

- **Kế thừa (Inheritance)**: class con nhận lại toàn bộ property và method của class cha, rồi thêm/sửa phần riêng.
  *Inheritance lets a child class reuse the properties and methods of a parent class and add or change its own.*
- **`extends`**: từ khoá khai báo "class này là con của class kia". *Declares the parent class.*
- **`super`**:
  - `super(...)` trong constructor con → **gọi constructor cha**. *Calls the parent constructor.*
  - `super.method()` → gọi phiên bản method của cha. *Calls the parent's version of a method.*
- **Ghi đè (Method overriding)**: class con viết lại method trùng tên với cha. *A child redefines a parent method.*

**Vì sao cần trong Automation?** Mọi trang của CRM đều có chung việc: giữ `page`, điều hướng, đọc title, chờ URL.
Đặt chúng vào `BasePage`; `LoginPage`, `DashboardPage`, `CustomersPage` chỉ việc `extends BasePage`.

**Quan hệ "is-a" vs "has-a" / Inheritance vs composition**

| | Kế thừa / Inheritance (`extends`) | Kết hợp / Composition (chứa object khác) |
|---|---|---|
| Câu hỏi kiểm tra | "LoginPage **là một** BasePage?" → Đúng | "DashboardPage **có một** SideMenu?" → Đúng |
| Code | `class LoginPage extends BasePage` | `this.sideMenu = new SideMenu(page)` |
| Khi dùng | Hành vi chung cho **mọi** trang | Thành phần UI chỉ có ở **một số** trang (menu, header, modal) |
| Rủi ro | Cây kế thừa sâu, khó hiểu | Nhiều object nhỏ hơn, nhưng linh hoạt |

> Quy tắc vàng của Senior: *"Favor composition over inheritance"* — kế thừa **nông** (1–2 tầng), còn lại dùng composition.

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

```js
class Parent {
  constructor(a) {
    this.a = a;
  }
  hello() {
    return `Parent ${this.a}`;
  }
}

class Child extends Parent {        // 1
  constructor(a, b) {
    super(a);                        // 2
    this.b = b;                      // 3
  }
  hello() {                          // 4
    return `${super.hello()} + Child ${this.b}`; // 5
  }
}
```

1. `extends Parent` — `Child` kế thừa mọi method của `Parent`.
2. `super(a)` — **bắt buộc** gọi trước khi dùng `this` trong constructor của class con.
3. Sau `super()`, mới được gán thêm property riêng.
4. Viết lại `hello()` → **override**.
5. `super.hello()` — tái sử dụng logic của cha rồi bổ sung.

#### Ví dụ 1 (đơn giản) — Kế thừa method

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  eat() {
    return `${this.name} đang ăn`;
  }
}

class Dog extends Animal {
  bark() {
    return `${this.name}: Gâu gâu!`;
  }
}

const d = new Dog('Milu');
console.log(d.eat());              // Milu đang ăn      (kế thừa từ Animal)
console.log(d.bark());             // Milu: Gâu gâu!
console.log(d instanceof Dog);     // true
console.log(d instanceof Animal);  // true
```

1. `Dog` không viết constructor → JS tự tạo constructor mặc định `constructor(...args) { super(...args); }`.
2. `d.eat()` không có trong `Dog` → JS tìm lên `Animal.prototype` (*prototype chain*) và tìm thấy.
3. `instanceof Animal` cũng `true` vì `Dog` là con của `Animal`.

#### Ví dụ 2 (trung bình) — Constructor con và `super()`

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  info() {
    return `${this.name} - ${this.salary}`;
  }
}

class Tester extends Employee {
  constructor(name, salary, tool) {
    super(name, salary);   // khởi tạo phần của cha / init parent part
    this.tool = tool;
  }
  info() {
    return `${super.info()} - tool: ${this.tool}`;
  }
}

console.log(new Tester('Lan', 1500, 'Playwright').info());
// Lan - 1500 - tool: Playwright
```

Nếu đảo thứ tự:

```js
class BadTester extends Employee {
  constructor(name, salary, tool) {
    this.tool = tool;      // ❌ dùng this trước super()
    super(name, salary);
  }
}
new BadTester('Lan', 1500, 'Playwright');
// ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor
```

1. `super(name, salary)` chạy constructor `Employee` → gán `name`, `salary`.
2. `this.tool` là phần riêng của `Tester`.
3. `info()` override + `super.info()` tái sử dụng chuỗi của cha.
4. Trong class con có constructor, `this` **chưa tồn tại** cho tới khi `super()` chạy xong — đó là lý do lỗi.

#### Ví dụ 3 (nâng cao) — Kế thừa nhiều tầng và hàm `static` kế thừa

```js
class BaseApi {
  static baseUrl = 'https://book.anhtester.com/api';
  constructor(resource) {
    this.resource = resource;
  }
  url(id) {
    const base = `${this.constructor.baseUrl}/${this.resource}`;
    return id === undefined ? base : `${base}/${id}`;
  }
}

class BookApi extends BaseApi {
  constructor() {
    super('book');
  }
  searchUrl(text) {
    return `${this.url()}?search=${encodeURIComponent(text)}`;
  }
}

class CategoryApi extends BaseApi {
  constructor() {
    super('category-book');
  }
}

const books = new BookApi();
console.log(books.url());               // https://book.anhtester.com/api/book
console.log(books.url(12));             // https://book.anhtester.com/api/book/12
console.log(books.searchUrl('clean code')); // https://book.anhtester.com/api/book?search=clean%20code
console.log(new CategoryApi().url());   // https://book.anhtester.com/api/category-book
console.log(BookApi.baseUrl);           // https://book.anhtester.com/api  (static cũng được kế thừa)
```

1. `static baseUrl` — một **static field** dùng chung cho class (phần 4 nói thêm).
2. `this.constructor.baseUrl` — từ instance, truy cập ngược class thật của nó (cho phép class con override `baseUrl`).
3. `BookApi`/`CategoryApi` chỉ truyền tên resource vào `super(...)`; logic tạo URL viết một lần.
4. `encodeURIComponent` mã hoá khoảng trắng thành `%20`.

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

❌ **Code chưa tốt / Bad** — mỗi page class tự lặp lại phần chung:

```js
class LoginPage {
  constructor(page) { this.page = page; }
  async open(path) { await this.page.goto(`https://crm.anhtester.com${path}`); }
  async title() { return this.page.title(); }
  // ...
}
class DashboardPage {
  constructor(page) { this.page = page; }
  async open(path) { await this.page.goto(`https://crm.anhtester.com${path}`); } // copy-paste
  async title() { return this.page.title(); }                                  // copy-paste
}
```

✅ **Code tốt / Good** — phần chung lên `BasePage`:

```js
// pages/BasePage.js
export class BasePage {
  static BASE_URL = 'https://crm.anhtester.com';

  constructor(page) {
    this.page = page;
  }

  async open(path) {
    await this.page.goto(`${BasePage.BASE_URL}${path}`);
  }
}

// pages/DashboardPage.js
import { BasePage } from './BasePage.js';

export class DashboardPage extends BasePage {
  constructor(page) {
    super(page);
    this.sideMenu = page.locator('#side-menu');
  }

  async open() {
    await super.open('/admin/');
  }

  async goToMenu(name) {
    await this.sideMenu.getByRole('link', { name }).first().click();
  }
}
```

**Vì sao / Why:** `BASE_URL` và `open()` chỉ viết một lần; đổi môi trường (staging) chỉ sửa một dòng.
`DashboardPage.open()` override nhưng vẫn dùng lại `super.open()`. (Bài 11 sẽ chuyển URL sang `baseURL` trong config.)

### 3.4 Best Practices

**Lỗi hay gặp / Beginner mistakes**

1. Quên gọi `super(page)` trong constructor con:

   ```js
   class LoginPage extends BasePage {
     constructor(page) {
       this.emailInput = page.getByLabel('Email Address'); // ❌ ReferenceError
     }
   }
   ```

   ✅ Dòng đầu tiên của constructor con: `super(page);`

2. Override method nhưng quên `super.method()` → mất logic chung của cha (ví dụ cha có log/chờ trang tải).
3. Override method `async` của cha nhưng quên `await super.open(...)` → Promise thả trôi.
4. Kế thừa sai quan hệ: `class CustomersPage extends LoginPage` chỉ để "mượn" hàm login → sai "is-a". ✅ Dùng một
   `LoginPage` riêng hoặc fixture/storage state (bài 10–11).

**Senior để ý gì**

- Cây kế thừa tối đa ~2 tầng: `BasePage → XxxPage`. Thành phần lặp lại (menu, header, modal, bảng) dùng **composition**.
- `BasePage` không phình thành "God class" chứa mọi helper của dự án.
- Class con không nên phụ thuộc vào chi tiết nội bộ của cha (chỉ dùng API công khai/được bảo vệ rõ ràng).

**Tối ưu & bảo trì**

- Constructor con không cần thiết thì **đừng viết** — constructor mặc định đã tự gọi `super(...args)`.
- Đặt tên method ở `BasePage` chung chung (`open`, `waitForUrl`), method ở trang con mang nghĩa nghiệp vụ (`login`, `searchCustomer`).

---

## 4. Đóng gói, đa hình và class field / Encapsulation, polymorphism and class fields

### 4.1 Kiến thức nền tảng / Foundations

**Đóng gói / Encapsulation** — Giống **cây ATM**: bạn chỉ thấy màn hình và nút "Rút tiền"; két tiền và logic kiểm tra số dư
được giấu bên trong. Bạn không thể thò tay vào két sửa số dư.
*Encapsulation hides internal details and exposes only a safe public interface.*

**Đa hình / Polymorphism** — Câu lệnh "Hãy kêu đi!" gửi tới chó thì "Gâu", tới mèo thì "Meo". **Cùng một lời gọi,
mỗi object phản ứng theo cách riêng.**
*Polymorphism: the same method call behaves differently depending on the object's class.*

**Class field (trường của class)** — khai báo property **ngay trong thân class** thay vì trong constructor.
*Class fields declare properties directly in the class body.*

| Loại field | Cú pháp | Truy cập từ ngoài? | Ghi chú |
|---|---|---|---|
| Public field | `count = 0;` | ✅ `obj.count` | Mỗi instance một bản |
| Private field | `#secret = 'x';` | ❌ `SyntaxError` nếu viết `obj.#secret` ngoài class | Private thật sự (ES2022) |
| Private method | `#validate() {}` | ❌ | Hàm nội bộ |
| Static field | `static BASE_URL = '...';` | ✅ `ClassName.BASE_URL` | Thuộc class |
| Quy ước `_name` | `this._token` | ✅ vẫn truy cập được | Chỉ là quy ước "đừng dùng", **không** private thật |

> ⚠️ Đừng nhầm `#` của **private field** (`this.#token`) với `#` của **CSS id selector** (`page.locator('#email')`).
> Hai thứ hoàn toàn khác nhau, chỉ trùng ký tự. *`#field` in JS ≠ `#id` in CSS.*

**Trong Automation**: đóng gói giúp test **không** đụng trực tiếp tới locator nội bộ (đổi selector không vỡ test);
đa hình cho phép viết một vòng lặp chung kiểm tra "mọi trang đều mở được" dù mỗi trang có cách `open()` riêng.

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — Public field, static field

```js
class Config {
  static DEFAULT_TIMEOUT = 5000;  // static field
  retries = 2;                    // public field
  env = 'demo';
}

const c = new Config();
console.log(c.retries, c.env);         // 2 demo
console.log(Config.DEFAULT_TIMEOUT);   // 5000
console.log(c.DEFAULT_TIMEOUT);        // undefined (static không nằm trên instance)
```

1. `retries = 2;` — field được gán **trước khi** thân constructor chạy, cho mỗi instance.
2. `static DEFAULT_TIMEOUT` — chỉ đọc qua tên class.

#### Ví dụ 2 (trung bình) — Private field, getter, validation (đóng gói)

```js
class BankAccount {
  #balance = 0;                    // private field

  constructor(owner) {
    this.owner = owner;
  }

  deposit(amount) {
    this.#validate(amount);
    this.#balance += amount;
    return this;
  }

  withdraw(amount) {
    this.#validate(amount);
    if (amount > this.#balance) throw new Error('Số dư không đủ / Insufficient balance');
    this.#balance -= amount;
    return this;
  }

  get balance() {                  // chỉ đọc / read-only from outside
    return this.#balance;
  }

  #validate(amount) {              // private method
    if (typeof amount !== 'number' || amount <= 0) {
      throw new Error(`Số tiền không hợp lệ / Invalid amount: ${amount}`);
    }
  }
}

const acc = new BankAccount('An').deposit(100).withdraw(30);
console.log(acc.balance);   // 70
try {
  acc.balance = 1_000_000;  // không có setter / no setter
} catch (e) {
  console.log(e.constructor.name); // TypeError (ES module / strict mode)
}
console.log(acc.balance);   // 70 — số dư không bị sửa / unchanged
// console.log(acc.#balance); // ❌ SyntaxError: Private field '#balance' must be declared in an enclosing class
try { acc.withdraw(500); } catch (e) { console.log(e.message); } // Số dư không đủ / Insufficient balance
```

1. `#balance` chỉ đọc/ghi được **bên trong** class → bên ngoài không thể "hack" số dư.
2. `deposit`/`withdraw` là **giao diện công khai** (*public interface*), luôn kiểm tra hợp lệ qua `#validate`.
3. `get balance()` cho phép đọc nhưng không cho ghi (không khai báo `set`). Code ES module chạy strict mode nên
   `acc.balance = ...` sẽ ném `TypeError: Cannot set property balance of #<BankAccount> which has only a getter`.
4. `1_000_000` — dấu `_` phân cách số cho dễ đọc (ES2021).

#### Ví dụ 3 (nâng cao) — Đa hình (polymorphism)

```js
class Notifier {
  send(msg) {
    throw new Error(`${this.constructor.name} phải override send()`);
  }
  notifyAll(msgs) {
    return msgs.map((m) => this.send(m));   // gọi send() — không cần biết là loại nào
  }
}

class EmailNotifier extends Notifier {
  send(msg) { return `📧 Email: ${msg}`; }
}
class SlackNotifier extends Notifier {
  send(msg) { return `💬 Slack: ${msg}`; }
}

const notifiers = [new EmailNotifier(), new SlackNotifier()];
for (const n of notifiers) {
  console.log(n.notifyAll(['Test passed']));
}
// [ '📧 Email: Test passed' ]
// [ '💬 Slack: Test passed' ]

class BrokenNotifier extends Notifier {}
try { new BrokenNotifier().send('x'); } catch (e) { console.log(e.message); }
// BrokenNotifier phải override send()
```

1. `Notifier.send()` ném lỗi → đóng vai "method trừu tượng" (*abstract method*; JS không có từ khoá `abstract`, TS có — bài 7).
2. `notifyAll` ở lớp cha gọi `this.send(...)`; **ở runtime** JS chọn đúng `send` của class con → đa hình.
3. Vòng lặp xử lý mọi notifier bằng **cùng một đoạn code**.
4. `BrokenNotifier` quên override → lỗi rõ ràng thay vì im lặng.

### 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Đóng gói** — test không nên biết selector bên trong trang.

❌ **Code chưa tốt / Bad**

```js
test('login', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await page.locator('#email').fill(process.env.CRM_USER);       // test tự đụng selector
  await loginPage.passwordInput.fill(process.env.CRM_PASSWORD);  // dùng locator nội bộ của class
  await page.locator('button[type="submit"]').click();
});
```

✅ **Code tốt / Good** — locator để private, test chỉ gọi hành động nghiệp vụ:

```js
export class LoginPage extends BasePage {
  #emailInput;
  #passwordInput;
  #loginButton;

  constructor(page) {
    super(page);
    this.#emailInput = page.getByLabel('Email Address');
    this.#passwordInput = page.getByLabel('Password', { exact: true });
    this.#loginButton = page.getByRole('button', { name: 'Login' });
  }

  async login(email, password) {
    await this.#emailInput.fill(email);
    await this.#passwordInput.fill(password);
    await this.#loginButton.click();
  }
}
```

**Đa hình** — kiểm tra "smoke" cho nhiều trang bằng một vòng lặp, mỗi page tự định nghĩa `open()` và `isLoaded()`:

```js
import { test } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage.js';
import { ForgotPasswordPage } from '../pages/ForgotPasswordPage.js';

const pageClasses = [LoginPage, ForgotPasswordPage];

for (const PageClass of pageClasses) {
  test(`smoke: ${PageClass.name} mở được / loads`, async ({ page }) => {
    const po = new PageClass(page);   // class cũng là giá trị → truyền vào mảng được
    await po.open();                  // mỗi class open() theo URL riêng
    await po.expectLoaded();          // mỗi class tự biết "đã tải xong" nghĩa là gì
  });
}
```

**Vì sao / Why:** thêm trang mới chỉ cần thêm class vào mảng; code test không đổi (*Open/Closed principle*).

> 💡 Cân nhắc: để locator **public** (`this.emailInput`) cũng phổ biến trong cộng đồng Playwright vì test đôi khi cần
> `expect(loginPage.emailInput).toBeVisible()`. Thoả hiệp hợp lý: locator public **chỉ đọc**, nhưng hành động nhiều
> bước (login, điền form) luôn đi qua method. Đội của bạn chọn một quy ước và áp dụng nhất quán.

### 4.4 Best Practices

**Lỗi hay gặp / Beginner mistakes**

1. Truy cập private field từ class con:

   ```js
   class BasePage { #page; constructor(page) { this.#page = page; } }
   class LoginPage extends BasePage {
     async goto() { await this.#page.goto('/'); } // ❌ SyntaxError: Private field '#page' must be declared in an enclosing class
   }
   ```

   ✅ Private field **không** được kế thừa truy cập. Nếu class con cần, để `this.page` public (hoặc thêm getter
   `get page()` ở `BasePage`).

2. Dùng field phụ thuộc tham số constructor:

   ```js
   class LoginPage {
     emailInput = this.page.getByLabel('Email Address'); // ❌ TypeError: Cannot read properties of undefined
     constructor(page) { this.page = page; }
   }
   ```

   Field được khởi tạo **trước** thân constructor → lúc đó `this.page` chưa có. ✅ Gán locator trong constructor
   (sau `this.page = page` / `super(page)`).

3. Nghĩ `_token` là private → thực ra ai cũng đọc được.

**Senior để ý gì**

- Public API của page object **nhỏ và mang nghĩa nghiệp vụ**; chi tiết (selector, bước chờ) giấu bên trong.
- Đa hình thay cho chuỗi `if (pageName === 'login') ... else if ...`.
- Không lưu **trạng thái động** (text đọc được lúc trước) vào field rồi dùng lại — UI thay đổi, dữ liệu cũ sai.
  Locator thì OK vì nó lười, luôn truy vấn lại DOM.

**Tối ưu & bảo trì**

- Hằng số dùng chung (URL path, timeout riêng) → `static` field, tránh "magic string" rải rác.
- Không đặt credentials vào field/static field; luôn đọc `process.env.CRM_USER` / `process.env.CRM_PASSWORD` ở test/fixture.

---

## 5. Thực hành: class trang đăng nhập — bước đầu của Page Object Model / Hands-on: Login page class — first step of POM

### 5.1 Kiến thức nền tảng / Foundations

**Page Object Model (POM)**: mẫu thiết kế (*design pattern*) trong đó **mỗi trang (hoặc thành phần) UI được đại diện bởi
một class**. Class chứa **locator** (ở đâu) và **method hành động** (làm gì). Test chỉ gọi method, chỉ chứa **kịch bản và assertion**.
*POM: each page is modelled as a class holding its locators and actions; tests only describe scenarios and assertions.*

Ví dụ đời thường: **Điều khiển TV**. Bạn bấm "Kênh +" mà không cần biết mạch điện bên trong. Page object là "điều khiển"
của trang web.

| Không POM / Without POM | Có POM / With POM |
|---|---|
| Selector lặp lại ở nhiều test | Selector khai báo 1 lần trong class |
| UI đổi → sửa N file | UI đổi → sửa 1 class |
| Test dài, khó đọc | Test ngắn, đọc như kịch bản nghiệp vụ |
| Khó tái sử dụng bước (login) | `loginPage.login()` dùng ở mọi nơi |

**Trang đăng nhập CRM** (https://crm.anhtester.com/admin/authentication) có:

| Phần tử / Element | Cách tìm (ưu tiên role/label) | Ghi chú |
|---|---|---|
| Tiêu đề "Login" | `getByRole('heading', { name: 'Login' })` | |
| Ô Email | `getByLabel('Email Address')` | id `#email` |
| Ô Password | `getByLabel('Password', { exact: true })` | id `#password` |
| Checkbox "Remember me" | `getByLabel('Remember me')` | id `#remember` |
| Nút Login | `getByRole('button', { name: 'Login' })` | |
| Link quên mật khẩu | `getByRole('link', { name: 'Forgot Password?' })` | → `/admin/authentication/forgot_password` |
| Sau khi login | URL `https://crm.anhtester.com/admin/`, title "Dashboard" | |

> Vì sao ưu tiên `getByLabel`/`getByRole` thay vì `#email`? Chúng bám theo thứ **người dùng nhìn thấy** và thuộc tính
> accessibility, ít vỡ khi dev đổi id/class CSS. `{ exact: true }` giúp "Password" không vô tình khớp nhãn khác chứa chữ "Password".

**Phân biệt / Don't confuse:** Page Object ≠ Fixture. Page Object là **class mô tả trang**; Fixture (bài 10) là cơ chế
của Playwright **tự tạo và đưa** page object vào test. Bài này ta vẫn `new LoginPage(page)` thủ công.

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

Cấu trúc thư mục gợi ý / Suggested structure:

```
pages/
  BasePage.js
  LoginPage.js
  DashboardPage.js
  ForgotPasswordPage.js
tests/
  login.spec.js
```

#### Bước 1 — BasePage

```js
// pages/BasePage.js
import { expect } from '@playwright/test';

export class BasePage {
  static BASE_URL = 'https://crm.anhtester.com';   // 1

  constructor(page) {                               // 2
    this.page = page;
  }

  async open(path = '/') {                          // 3
    await this.page.goto(`${BasePage.BASE_URL}${path}`);
  }

  async expectUrl(pattern) {                        // 4
    await expect(this.page).toHaveURL(pattern);
  }

  async expectLoaded() {                            // 5
    throw new Error(`${this.constructor.name} phải override expectLoaded()`);
  }
}
```

1. `static BASE_URL` — một chỗ duy nhất chứa domain (bài 11 sẽ thay bằng `baseURL` trong `playwright.config`).
2. Lưu `page` (instance `Page` của Playwright) để mọi method dùng.
3. `open(path)` — điều hướng chung; class con truyền path riêng.
4. `expectUrl` — helper assertion web-first (tự chờ, tự retry).
5. "Method trừu tượng" — buộc class con định nghĩa "trang đã tải" là gì (đa hình).

#### Bước 2 — LoginPage kế thừa BasePage

```js
// pages/LoginPage.js
import { expect } from '@playwright/test';
import { BasePage } from './BasePage.js';
import { DashboardPage } from './DashboardPage.js';
import { ForgotPasswordPage } from './ForgotPasswordPage.js';

export class LoginPage extends BasePage {
  static PATH = '/admin/authentication';                                      // 1

  constructor(page) {
    super(page);                                                              // 2
    this.heading = page.getByRole('heading', { name: 'Login' });              // 3
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password', { exact: true });
    this.rememberMeCheckbox = page.getByLabel('Remember me');
    this.loginButton = page.getByRole('button', { name: 'Login' });
    this.forgotPasswordLink = page.getByRole('link', { name: 'Forgot Password?' });
  }

  async open() {                                                              // 4
    await super.open(LoginPage.PATH);
  }

  async expectLoaded() {                                                      // 5
    await expect(this.heading).toBeVisible();
    await expect(this.emailInput).toBeVisible();
  }

  async fillCredentials(email, password) {                                    // 6
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
  }

  async login(email, password, { rememberMe = false } = {}) {                 // 7
    await this.fillCredentials(email, password);
    if (rememberMe) await this.rememberMeCheckbox.check();
    await this.loginButton.click();
    return new DashboardPage(this.page);                                      // 8
  }

  async goToForgotPassword() {                                                // 9
    await this.forgotPasswordLink.click();
    return new ForgotPasswordPage(this.page);
  }
}
```

| Dòng | Giải thích / Explanation |
|---|---|
| 1 | `static PATH` — đường dẫn trang login, đặt tên thay vì "magic string". |
| 2 | `super(page)` — gọi constructor `BasePage` để gán `this.page`; **phải** đứng trước mọi `this.`. |
| 3 | Khai báo locator (lazy, chưa chạm DOM). Tên rõ nghĩa: `emailInput`, `loginButton`. |
| 4 | Override `open()`; tái sử dụng logic của cha qua `super.open(...)`. |
| 5 | Override `expectLoaded()` — định nghĩa "trang login đã sẵn sàng". |
| 6 | Method nhỏ, dùng lại được cho test negative (điền nhưng chưa bấm). |
| 7 | `login()` nhận options object với giá trị mặc định (destructuring — Bài 2). |
| 8 | Trả về page object của **trang tiếp theo** → test viết mạch lạc (*fluent navigation*). |
| 9 | Click link "Forgot Password?" và trả về `ForgotPasswordPage`. |

#### Bước 3 — Các trang đích (đơn giản)

```js
// pages/DashboardPage.js
import { expect } from '@playwright/test';
import { BasePage } from './BasePage.js';

export class DashboardPage extends BasePage {
  static PATH = '/admin/';

  constructor(page) {
    super(page);
    this.sideMenu = page.locator('#side-menu');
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
// pages/ForgotPasswordPage.js
import { BasePage } from './BasePage.js';

export class ForgotPasswordPage extends BasePage {
  static PATH = '/admin/authentication/forgot_password';

  async open() {
    await super.open(ForgotPasswordPage.PATH);
  }

  async expectLoaded() {
    await this.expectUrl(/\/admin\/authentication\/forgot_password/);
  }
}
```

- `ForgotPasswordPage` **không viết constructor** → dùng constructor mặc định, tự gọi `super(page)`.
- `DashboardPage.expectLoaded()` dùng regex `/\/admin\/?$/` để khớp `.../admin/` (có hoặc không dấu `/` cuối).

> ⚠️ `LoginPage` import `DashboardPage`/`ForgotPasswordPage`, hai file này **không** import ngược lại `LoginPage`
> → tránh vòng import (*circular import*).

#### Bước 4 — Dùng trong test

```js
// tests/login.spec.js
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage.js';

test.describe('CRM - Login', () => {
  let loginPage;

  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page);                                     // 1
    await loginPage.open();
    await loginPage.expectLoaded();
  });

  test('đăng nhập thành công / login succeeds', async () => {
    const dashboard = await loginPage.login(
      process.env.CRM_USER,                                              // 2
      process.env.CRM_PASSWORD,
    );
    await dashboard.expectLoaded();                                      // 3
  });

  test('sai mật khẩu thì vẫn ở trang login / wrong password stays on login', async ({ page }) => {
    await loginPage.login(process.env.CRM_USER, `wrong-${Date.now()}`);  // 4
    await expect(page).toHaveURL(/\/admin\/authentication/);
    await expect(loginPage.heading).toBeVisible();
  });

  test('mở trang quên mật khẩu / opens forgot password', async () => {
    const forgotPage = await loginPage.goToForgotPassword();
    await forgotPage.expectLoaded();
  });
});
```

1. Mỗi test có `page` mới (Playwright cô lập test) → tạo `LoginPage` mới trong `beforeEach`.
2. Credentials **chỉ** qua biến môi trường; không bao giờ ghi email/mật khẩu thật vào code.
3. `login()` trả về `DashboardPage` → assertion "đã vào Dashboard" nằm ở đúng page object.
4. Mật khẩu sai sinh ngẫu nhiên; ta chỉ kiểm tra hành vi chắc chắn (vẫn ở URL login, heading còn hiển thị),
   không giả định câu chữ thông báo lỗi chưa kiểm chứng.

**Kết quả mong đợi / Expected result** (khi `.env` có tài khoản đúng):

```
Running 3 tests using 1 worker
  ✓ CRM - Login › đăng nhập thành công / login succeeds
  ✓ CRM - Login › sai mật khẩu thì vẫn ở trang login / wrong password stays on login
  ✓ CRM - Login › mở trang quên mật khẩu / opens forgot password
  3 passed
```

### 5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Đặt phần trên vào một dự án thật, có vài điểm "đời thực" cần xử lý:

**a) Thiếu biến môi trường → báo lỗi rõ ràng thay vì `fill(undefined)` khó hiểu.**

❌ **Bad**

```js
await loginPage.login(process.env.CRM_USER, process.env.CRM_PASSWORD);
// Nếu quên .env: Error: locator.fill: value: expected string, got undefined  (khó đoán nguyên nhân)
```

✅ **Good**

```js
// utils/env.js
export function requireEnv(name) {
  const value = process.env[name];
  if (!value) throw new Error(`Thiếu biến môi trường ${name} / Missing env var ${name} (xem .env.example)`);
  return value;
}

// tests/login.spec.js
const dashboard = await loginPage.login(requireEnv('CRM_USER'), requireEnv('CRM_PASSWORD'));
```

**b) Assertion nằm ở đâu?** Hai trường phái:

| Cách | Ví dụ | Khi nào |
|---|---|---|
| Assertion trong test | `await expect(page).toHaveTitle(/Dashboard/)` | Kiểm tra mục tiêu chính của test case — nên để trong test cho dễ đọc |
| Helper `expectXxx()` trong page object | `await dashboard.expectLoaded()` | Kiểm tra "trang đã sẵn sàng" lặp lại nhiều nơi |

Quy tắc thực dụng: page object **không** chứa assertion nghiệp vụ của từng test case; chỉ chứa các kiểm tra "trạng thái trang" dùng chung.

**c) Không lưu kết quả bất đồng bộ trong constructor.**

❌ **Bad**

```js
class LoginPage extends BasePage {
  constructor(page) {
    super(page);
    this.title = page.title(); // ❌ là Promise, và đọc title lúc trang chưa mở
  }
}
```

✅ **Good**

```js
async getTitle() {
  return this.page.title();   // đọc khi cần, ở thời điểm đúng
}
```

**d) Không `waitForTimeout` trong page object.**

❌ **Bad**

```js
async login(email, password) {
  await this.emailInput.fill(email);
  await this.passwordInput.fill(password);
  await this.loginButton.click();
  await this.page.waitForTimeout(3000); // ❌ chờ cứng: chậm khi mạng nhanh, vẫn fail khi mạng chậm
}
```

✅ **Good** — để test (hoặc `expectLoaded()` của trang đích) dùng web-first assertion tự chờ:

```js
const dashboard = await loginPage.login(user, pass);
await dashboard.expectLoaded(); // toHaveURL/toHaveTitle tự retry tới timeout
```

### 5.4 Best Practices

**Lỗi hay gặp của người mới / Beginner mistakes**

| ❌ Sai | Vì sao sai | ✅ Sửa |
|---|---|---|
| Tạo `LoginPage` một lần ngoài `test()` với `page` toàn cục | Mỗi test có `page` riêng; không có `page` ở phạm vi file | Tạo trong `test`/`beforeEach` (hoặc fixture — bài 10) |
| `getByLabel('Password')` không `exact` | Có thể khớp nhiều phần tử → lỗi *strict mode violation* | `getByLabel('Password', { exact: true })` |
| Method `login()` không `async`/không `await` từng bước | Các bước chạy chồng lên nhau | `async` + `await` mọi thao tác |
| Đặt `expect(...)` nghiệp vụ trong `login()` | `login()` không dùng được cho test negative | Tách: `login()` chỉ thao tác; kiểm tra ở test/`expectLoaded()` |
| Hardcode email/mật khẩu trong class | Lộ bí mật khi push GitHub | `process.env.CRM_USER` / `process.env.CRM_PASSWORD` |
| `page.locator('#email')` khắp nơi trong test | Vỡ hàng loạt khi đổi id | Locator nằm trong page object, ưu tiên role/label |

**Senior để ý gì / What seniors watch for**

1. **Page object không biết gì về test runner** ngoài `expect` cho helper trạng thái — không `test.skip`, không đọc file dữ liệu test.
2. **Method mang nghĩa nghiệp vụ**: `login()`, `goToForgotPassword()` — không phải `clickButton3()`.
3. **Trả về page object tiếp theo** khi hành động gây điều hướng → luồng test rõ ràng, IDE gợi ý method đúng.
4. **Thành phần dùng chung** (side menu, header) → class component riêng, ghép vào bằng composition.
5. **Kế thừa nông**: `BasePage → LoginPage`; không `LoginPage → AdminLoginPage → SuperAdminLoginPage`.
6. **Không gây side effect trên site dùng chung**: test login không đổi mật khẩu/cài đặt admin; test tạo dữ liệu thì
   dùng tên duy nhất (`pw-course-${Date.now()}`) và dọn sau khi chạy.

**Tối ưu & bảo trì / Optimization & maintainability**

- Login qua UI ở **mọi** test rất chậm → bài 11 dùng *storage state* để đăng nhập một lần, tái sử dụng session.
- Bài 7 viết lại các class này bằng TypeScript (`private readonly emailInput: Locator`) để IDE bắt lỗi sớm.
- Bài 10 đưa page object vào **fixture** để test chỉ cần `async ({ loginPage }) => { ... }`.

---

## Tóm tắt / Summary

| Khái niệm / Concept | Nhớ một câu / One-liner |
|---|---|
| Class / Object | Class là bản vẽ, object là ngôi nhà xây từ bản vẽ (`new`). |
| Constructor | Chạy khi `new`; chỉ gán dữ liệu/locator, không `async`. |
| Method / `this` | Hành vi của object; `this` phụ thuộc cách gọi — cẩn thận khi truyền làm callback. |
| `extends` / `super` | Kế thừa phần chung; `super()` trước `this`; `super.method()` để tái sử dụng logic cha. |
| Encapsulation | Giấu chi tiết (`#private`), lộ API nghiệp vụ. |
| Polymorphism | Cùng lời gọi `open()`/`expectLoaded()`, mỗi class làm theo cách riêng. |
| Class field | `x = 1`, `#y`, `static Z` — khai báo trong thân class. |
| POM | Mỗi trang một class: locator + hành động; test chỉ còn kịch bản + assertion. |

## Tiếp theo / Next

- 👉 [Bài tập thực hành / Practice exercises](./bai-tap.md)
- 👉 [Câu hỏi phỏng vấn và tình huống thực tế / Interview questions & scenarios](./phong-van.md)
- ⬅️ [Về trang khoá học / Back to course](../README.md)
