# Bài 2 — Object và JSON trong JavaScript: lưu, lấy nhanh và gộp dữ liệu test
# Lesson 2 — Objects & JSON in JavaScript: storing, extracting and merging test data

> 🎯 **Mục tiêu / Goal:** Sau bài này, em biết dùng **Object** để gom dữ liệu test (tài khoản, khách hàng, sách...), đọc/ghi **JSON** (định dạng mà mọi API trả về), lấy nhanh giá trị bằng **destructuring**, hiểu vì sao test Playwright viết `async ({ page })`, và gộp dữ liệu bằng **spread `...`**.
> *After this lesson you can model test data with objects, read/write JSON, destructure values, understand `async ({ page })`, and merge data with spread.*

---

## Mục lục / Table of contents

- [0. Chuẩn bị / Before you start](#0-chuẩn-bị--before-you-start)
- [1. Object: tạo, đọc, thêm, sửa, xoá, `?.` và `??` / Object basics](#1-object-tạo-đọc-thêm-sửa-xoá--và---object-basics)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Cú pháp và cách sử dụng / Syntax & usage](#12-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#13-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [1.4 Best Practices](#14-best-practices)
- [2. Duyệt Object và mảng các Object / Iterating objects & arrays of objects](#2-duyệt-object-và-mảng-các-object--iterating-objects--arrays-of-objects)
  - [2.1 Kiến thức nền tảng / Foundations](#21-kiến-thức-nền-tảng--foundations)
  - [2.2 Cú pháp và cách sử dụng / Syntax & usage](#22-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#23-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [2.4 Best Practices](#24-best-practices)
- [3. JSON: `JSON.stringify`, `JSON.parse` và đọc lỗi JSON sai / JSON](#3-json-jsonstringify-jsonparse-và-đọc-lỗi-json-sai--json)
  - [3.1 Kiến thức nền tảng / Foundations](#31-kiến-thức-nền-tảng--foundations)
  - [3.2 Cú pháp và cách sử dụng / Syntax & usage](#32-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#33-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [3.4 Best Practices](#34-best-practices)
- [4. Destructuring và vì sao test viết `async ({ page })` / Destructuring](#4-destructuring-và-vì-sao-test-viết-async--page---destructuring)
  - [4.1 Kiến thức nền tảng / Foundations](#41-kiến-thức-nền-tảng--foundations)
  - [4.2 Cú pháp và cách sử dụng / Syntax & usage](#42-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#43-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [4.4 Best Practices](#44-best-practices)
- [5. Gộp và ghi đè Object bằng spread `...` / Merging with spread](#5-gộp-và-ghi-đè-object-bằng-spread---merging-with-spread)
  - [5.1 Kiến thức nền tảng / Foundations](#51-kiến-thức-nền-tảng--foundations)
  - [5.2 Cú pháp và cách sử dụng / Syntax & usage](#52-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#53-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [5.4 Best Practices](#54-best-practices)
- [6. Tổng hợp: Page Object + test data + API JSON / Putting it all together](#6-tổng-hợp-page-object--test-data--api-json--putting-it-all-together)
- [7. Tóm tắt / Summary](#7-tóm-tắt--summary)
- [Tiếp theo / Next](#tiếp-theo--next)

---

## 0. Chuẩn bị / Before you start

- Bài 1 em đã học **mảng (array)** — một danh sách có thứ tự, truy cập bằng **chỉ số** `arr[0]`. Bài này học **object** — một "hồ sơ" truy cập bằng **tên** `obj.name`.
  *Lesson 1 covered arrays (ordered, accessed by index). This lesson covers objects (accessed by name/key).*
- Hai trang thực hành / Practice sites:
  - **CRM** (Perfex CRM): `https://crm.anhtester.com` — trang login `/admin/authentication`, có ô **"Email Address"**, **"Password"**, nút **"Login"**; trang khách hàng `/admin/clients`.
  - **Book API**: `https://book.anhtester.com/api/book?limit=2` — trả về JSON dạng `{"list":[{ "id", "name", "price", "author", ... }], ...}`.
- Thông tin đăng nhập **không bao giờ** viết thẳng trong code — luôn đọc từ biến môi trường `process.env.CRM_USER`, `process.env.CRM_PASSWORD`.
  *Credentials are always read from environment variables, never hard-coded.*

> 💡 Các đoạn code JavaScript thuần (không có `page`) em có thể dán vào **Console của trình duyệt (F12)** để thử ngay. Dòng `// => ...` là **kết quả mong đợi / expected output**.

---

## 1. Object: tạo, đọc, thêm, sửa, xoá, `?.` và `??` / Object basics

### 1.1 Kiến thức nền tảng / Foundations

#### Object là gì? / What is an object?

Hãy tưởng tượng **một tấm thẻ hồ sơ khách hàng** ở quầy ngân hàng: trên thẻ có các dòng "Tên công ty: ...", "Điện thoại: ...", "Thành phố: ...". Mỗi dòng gồm **một nhãn** và **một giá trị**.

**Object** trong JavaScript chính là tấm thẻ đó: một tập hợp các cặp **khoá – giá trị (key – value)**, gọi là **thuộc tính (property)**.
*An **object** is a collection of key–value pairs called **properties**.*

```js
const customer = {
  company: 'Anh Tester Co',   // key "company", value 'Anh Tester Co'
  phone: '0901234567',
  city: 'Ho Chi Minh',
};
```

#### Vì sao cần Object trong Automation Testing? / Why do testers need objects?

| Vấn đề / Problem | Object giải quyết thế nào / How objects help |
|---|---|
| Có 10 biến rời rạc `companyName`, `companyPhone`, `companyCity`... khó quản lý | Gom vào **một** biến `customer` có 10 thuộc tính |
| Hàm `fillCustomerForm(name, vat, phone, website, city, ...)` có quá nhiều tham số, dễ truyền sai thứ tự | Truyền **một object** `fillCustomerForm(customer)` — tên rõ ràng, không lo thứ tự |
| API trả về dữ liệu dạng JSON | JSON được chuyển thành **object** để đọc `book.price` |
| Cần nhiều bộ dữ liệu (data-driven test) | Mảng các object `[{...}, {...}]` |
| Cấu hình test (URL, timeout, user...) | Object cấu hình — chính `playwright.config.ts` là một object lớn |

#### Phân biệt khái niệm dễ nhầm / Don't confuse

| | **Array** | **Object** |
|---|---|---|
| Ký hiệu / Literal | `[ ]` | `{ }` |
| Truy cập / Access | Theo **chỉ số** `arr[0]` | Theo **tên khoá** `obj.name` |
| Thứ tự có ý nghĩa? | Có — "phần tử thứ 1, 2, 3" | Không nên dựa vào thứ tự |
| Dùng khi / Use when | Danh sách cùng loại: nhiều user, nhiều sách | Mô tả **một** thứ có nhiều đặc điểm: một user |
| Ví dụ test | `['admin', 'staff', 'guest']` | `{ email: '...', password: '...' }` |

| | **`undefined`** | **`null`** |
|---|---|---|
| Ý nghĩa | "Chưa có / không tồn tại" — JS tự trả về khi đọc khoá không có | "Cố ý để trống" — lập trình viên/API gán |
| Ví dụ | `customer.fax` → `undefined` (không có khoá `fax`) | API trả `"discount": null` |

| | **`??` (nullish coalescing)** | **`\|\|` (OR)** |
|---|---|---|
| Lấy giá trị mặc định khi vế trái là | **chỉ** `null` hoặc `undefined` | **mọi giá trị falsy**: `null`, `undefined`, `0`, `''`, `false`, `NaN` |
| `0 ?? 10` | `0` ✅ (giữ số 0 hợp lệ) | `0 \|\| 10` → `10` ❌ (mất số 0) |

> **Optional chaining `?.`**: "nếu bên trái là `null`/`undefined` thì **dừng lại và trả `undefined`**, đừng báo lỗi".
> *`?.` short-circuits to `undefined` instead of throwing when the left side is `null`/`undefined`.*
>
> **Nullish coalescing `??`**: "nếu bên trái là `null`/`undefined` thì **dùng giá trị bên phải**".
> *`??` returns the right-hand value only when the left is `null`/`undefined`.*

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

#### 1.2.1 Tạo object / Creating an object

```js
const loginData = {            // (1)
  email: 'user@example.com',   // (2)
  password: 'secret',          // (3)
  'remember-me': true,         // (4)
};                             // (5)
```

1. `const loginData = {` — khai báo biến, `{` mở **object literal**. *Opens an object literal.*
2. `email: 'user@example.com',` — **khoá** `email`, dấu `:` ngăn cách, rồi **giá trị**; dấu `,` ngăn các thuộc tính.
3. Thuộc tính thứ hai.
4. Khoá có ký tự đặc biệt (`-`, dấu cách) phải đặt trong **nháy**. *Keys with special characters must be quoted.*
5. `}` đóng object. Dấu `,` cuối cùng (**trailing comma**) được phép trong JS (nhưng **không** được phép trong JSON — xem phần 3).

> `const` nghĩa là **không gán lại biến** được (`loginData = {}` ❌), nhưng **vẫn sửa được thuộc tính bên trong** (`loginData.email = 'x'` ✅).
> *`const` prevents reassignment, not mutation.*

**Viết tắt thuộc tính / Shorthand properties** — khi tên biến trùng tên khoá:

```js
const email = 'a@b.com';
const password = 'my-secret-pass';
const user = { email, password };  // giống { email: email, password: password }
console.log(user);
// => { email: 'a@b.com', password: 'my-secret-pass' }
```

#### 1.2.2 Đọc thuộc tính / Reading properties

```js
const book = { id: 1, name: 'Clean Code', price: 120000, 'cover type': 'hard' };

console.log(book.name);          // (1) => 'Clean Code'
console.log(book['price']);      // (2) => 120000
const field = 'id';
console.log(book[field]);        // (3) => 1
console.log(book['cover type']); // (4) => 'hard'
console.log(book.author);        // (5) => undefined
```

| Dòng | Giải thích / Explanation |
|---|---|
| (1) | **Dot notation** — cách thường dùng nhất, khi biết trước tên khoá. |
| (2) | **Bracket notation** với chuỗi — kết quả như dấu chấm. |
| (3) | Bracket với **biến** — tên khoá chỉ biết lúc chạy (dynamic key). Dấu chấm **không** làm được: `book.field` sẽ tìm khoá tên `"field"`. |
| (4) | Khoá có dấu cách → bắt buộc dùng `[]`. |
| (5) | Khoá không tồn tại → `undefined`, **không** báo lỗi. |

#### 1.2.3 Thêm, sửa, xoá / Add, update, delete

```js
const customer = { company: 'ACME' };

customer.phone = '0901';             // (1) thêm / add
customer.company = 'ACME Vietnam';   // (2) sửa / update
customer['city'] = 'Ha Noi';         // (3) thêm bằng bracket
delete customer.phone;               // (4) xoá / delete
console.log(customer);               // => { company: 'ACME Vietnam', city: 'Ha Noi' }
console.log('phone' in customer);    // (5) => false
console.log(Object.hasOwn(customer, 'city')); // (6) => true
```

1. Gán vào khoá **chưa có** → JS tạo thuộc tính mới.
2. Gán vào khoá **đã có** → ghi đè giá trị.
3. Bracket notation cũng dùng để thêm.
4. `delete` gỡ hẳn thuộc tính khỏi object.
5. Toán tử `in` kiểm tra khoá có tồn tại không (kể cả khi giá trị là `undefined`).
6. `Object.hasOwn(obj, key)` — cách hiện đại để kiểm tra khoá **riêng** của object. *Modern own-property check.*

#### 1.2.4 Object lồng nhau, `?.` và `??` / Nested objects, `?.` and `??`

**Ví dụ 1 — đơn giản / simple:**

```js
const user = { name: 'An', address: { city: 'Da Nang' } };
console.log(user.address.city);      // => 'Da Nang'
console.log(user.contact?.phone);    // => undefined (không lỗi)
// console.log(user.contact.phone);  // ❌ TypeError: Cannot read properties of undefined (reading 'phone')
```

- `user.contact` là `undefined`. Đọc `.phone` của `undefined` → **TypeError** làm test dừng.
- `user.contact?.phone` — `?.` thấy `undefined` nên trả `undefined` luôn.

**Ví dụ 2 — trung bình / medium: giá trị mặc định với `??`:**

```js
const options = { timeout: 0, retries: undefined, baseURL: '' };

console.log(options.timeout ?? 5000);   // (1) => 0
console.log(options.timeout || 5000);   // (2) => 5000  ⚠️
console.log(options.retries ?? 2);      // (3) => 2
console.log(options.baseURL ?? 'https://crm.anhtester.com'); // (4) => ''
console.log(options.baseURL || 'https://crm.anhtester.com'); // (5) => 'https://crm.anhtester.com'
```

| Dòng | Giải thích |
|---|---|
| (1) | `0` không phải `null/undefined` → giữ `0`. |
| (2) | `\|\|` coi `0` là falsy → thay bằng 5000 — **thường là bug**. |
| (3) | `undefined` → dùng mặc định `2`. |
| (4)(5) | Chuỗi rỗng: `??` giữ `''`, `\|\|` thay thế. Chọn toán tử theo ý định: "rỗng có hợp lệ không?". |

**Ví dụ 3 — nâng cao / advanced: kết hợp `?.`, `??`, gọi hàm và mảng:**

```js
const apiResponse = {
  list: [{ id: 7, name: 'Refactoring', author: null }],
};

const firstAuthor = apiResponse.list?.[0]?.author ?? 'Unknown author'; // (1)
const tenthName   = apiResponse.list?.[9]?.name ?? 'N/A';              // (2)
const total       = apiResponse.meta?.total ?? apiResponse.list.length; // (3)
const upper       = apiResponse.list[0].name?.toUpperCase?.();         // (4)

console.log(firstAuthor); // => 'Unknown author'
console.log(tenthName);   // => 'N/A'
console.log(total);       // => 1
console.log(upper);       // => 'REFACTORING'
```

1. `?.[0]` — optional chaining với **chỉ số mảng**; `author` là `null` → `??` lấy `'Unknown author'`.
2. Phần tử `[9]` không tồn tại → `undefined` → `'N/A'`.
3. Không có `meta` → fallback sang độ dài mảng.
4. `?.()` — chỉ gọi hàm nếu hàm tồn tại.

> ⚠️ `?.` **không** dùng được ở vế trái phép gán: `user?.name = 'x'` là lỗi cú pháp. *Optional chaining cannot be assigned to.*

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Tình huống / Scenario:** đăng nhập CRM và tạo khách hàng mới. Dữ liệu được gom vào object, Page Object nhận object.

```ts
// tests/data/crm-data.ts
export const crmLogin = {
  email: process.env.CRM_USER ?? '',        // (1) không hardcode / never hardcode
  password: process.env.CRM_PASSWORD ?? '',
};

export function buildCustomer() {           // (2) mỗi lần gọi -> dữ liệu mới
  const stamp = Date.now();
  return {
    company: `Auto Co ${stamp}`,
    phone: `09${String(stamp).slice(-8)}`,
    website: `https://auto-${stamp}.example.com`,
    city: 'Ho Chi Minh',
  };
}
```

1. `?? ''` — nếu chưa đặt biến môi trường thì dùng chuỗi rỗng (TypeScript cũng không phàn nàn về kiểu `string | undefined`). Phần 1.4 sẽ nói cách "fail sớm" tốt hơn.
2. Hàm "factory" trả về object **mới** mỗi lần → dữ liệu duy nhất trên demo dùng chung.

```ts
// tests/pages/login-page.ts
import { type Page, expect } from '@playwright/test';

export class LoginPage {
  constructor(private readonly page: Page) {}

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
  }

  async login(credentials: { email: string; password: string }) { // nhận 1 object
    await this.page.getByLabel('Email Address').fill(credentials.email);
    await this.page.getByLabel('Password').fill(credentials.password);
    await this.page.getByRole('button', { name: 'Login' }).click();
    await expect(this.page).toHaveURL(/\/admin\/?$/);
  }
}
```

```ts
// tests/crm-customer.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from './pages/login-page';
import { crmLogin, buildCustomer } from './data/crm-data';

test('tạo khách hàng mới / create a new customer', async ({ page }) => {
  const customer = buildCustomer();
  const loginPage = new LoginPage(page);

  await loginPage.goto();
  await loginPage.login(crmLogin);

  await page.goto('https://crm.anhtester.com/admin/clients/client');
  await page.locator('#company').fill(customer.company);       // label "Company" có dấu * nên dùng id cho chắc
  await page.locator('#phonenumber').fill(customer.phone);
  await page.locator('#website').fill(customer.website);
  await page.locator('#city').fill(customer.city);
  await page.getByRole('button', { name: 'Save' }).first().click();

  await page.goto('https://crm.anhtester.com/admin/clients');
  await page.getByRole('searchbox').fill(customer.company);
  await expect(page.locator('#clients')).toContainText(customer.company);
  // Dọn dẹp / cleanup: xoá khách hàng vừa tạo (xem bai-tap.md, bài Senior)
});
```

**❌ Code chưa tốt / Bad:**

```ts
test('create customer', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.fill('#email', 'admin@mycompany.com');   // ❌ hardcode tài khoản thật
  await page.fill('#password', 'P@ssw0rd');
  await page.click('button[type=submit]');
  await page.goto('https://crm.anhtester.com/admin/clients/client');
  await page.fill('#company', 'Test Company');         // ❌ trùng lặp trên demo dùng chung
  await page.fill('#phonenumber', '0901234567');
  // ... cùng chuỗi 'Test Company' lặp lại ở 3 chỗ khác để assert
});
```

**✅ Code tốt / Good:** như ví dụ ở trên.

**Vì sao / Why:**
- Dữ liệu tập trung ở **một object** → sửa một chỗ, mọi nơi dùng đều cập nhật. *Single source of truth.*
- Tài khoản đến từ `process.env` → không lộ mật khẩu trong Git.
- `buildCustomer()` sinh dữ liệu **duy nhất** → không xung đột với người khác trên demo.
- `login(credentials)` nhận **một object** → thêm trường mới (vd `remember`) không phá vỡ chỗ gọi.

### 1.4 Best Practices

**Lỗi hay gặp của người mới / Common beginner mistakes:**

```js
// ❌ 1. Đọc sâu khi tầng giữa có thể không tồn tại
const city = response.data.address.city;     // TypeError nếu data/address undefined
// ✅
const city2 = response.data?.address?.city ?? 'N/A';

// ❌ 2. Dùng || cho số/boolean
const retries = config.retries || 3;         // retries: 0 => thành 3
// ✅
const retries2 = config.retries ?? 3;

// ❌ 3. Dùng dấu chấm với biến khoá
const key = 'email';
console.log(loginData.key);                  // undefined (tìm khoá "key")
// ✅
console.log(loginData[key]);

// ❌ 4. Nghĩ rằng const làm object "đóng băng"
const DEFAULT_USER = { role: 'admin' };
DEFAULT_USER.role = 'guest';                 // vẫn sửa được!
// ✅ Nếu muốn bất biến / for immutability
const FROZEN_USER = Object.freeze({ role: 'admin' });
```

**Seniors chú ý gì / What seniors watch for:**
- **Đừng lạm dụng `?.`** trong assertion: nếu một trường **bắt buộc phải có**, hãy để test **fail rõ ràng** thay vì nuốt lỗi bằng `?.` rồi so sánh `undefined`.
  *Don't hide required-field bugs with `?.`.*
- **Fail sớm với biến môi trường / Fail fast on missing env vars:**
  ```ts
  function requireEnv(name: string): string {
    const value = process.env[name];          // bracket notation với khoá động
    if (!value) throw new Error(`Missing env var: ${name}`);
    return value;
  }
  export const crmLogin = { email: requireEnv('CRM_USER'), password: requireEnv('CRM_PASSWORD') };
  ```
- **Không sửa object dữ liệu dùng chung** giữa các test (shared mutable state) — test chạy song song sẽ ảnh hưởng nhau. Dùng factory (`buildCustomer()`) hoặc spread để tạo bản sao (phần 5).
- Đặt tên khoá **nhất quán** (camelCase) và trùng với nghĩa trên UI.

**Tối ưu & dễ bảo trì / Maintainability:**
- Tách dữ liệu test ra thư mục `data/`, Page Object ra `pages/`.
- Với TypeScript, mô tả hình dạng object bằng `type`/`interface` (sẽ học ở Bài 7) để editor gợi ý và bắt lỗi chính tả khoá.

---

## 2. Duyệt Object và mảng các Object / Iterating objects & arrays of objects

### 2.1 Kiến thức nền tảng / Foundations

**Duyệt (iterate)** là đi qua từng phần tử một để đọc hoặc xử lý. Với object, em đi qua **từng cặp khoá–giá trị**; với mảng object, em đi qua **từng hồ sơ**.
*Iterating means visiting each entry (key/value) or each item (record) one by one.*

Ví dụ đời thường: kiểm tra **từng dòng** trên phiếu khách hàng (duyệt object), hoặc lật **từng phiếu** trong tập hồ sơ (duyệt mảng object).

**Vì sao cần trong Automation / Why it matters:**
- **Điền form tự động**: duyệt `{ '#company': 'ACME', '#city': 'HN' }` → gọi `fill` cho từng ô.
- **Data-driven testing**: một mảng các bộ dữ liệu → sinh nhiều test.
- **Kiểm tra API**: duyệt `list` sách để chắc mỗi cuốn có `id`, `name`, `price`.
- **So sánh bảng UI với dữ liệu mong đợi**.

**Phân biệt / Comparison:**

| Cách / Way | Dùng cho | Trả về / gives you | Ghi chú |
|---|---|---|---|
| `for...in` | Object | **khoá** (string) | Cũng duyệt khoá **kế thừa** từ prototype — ít dùng trong code hiện đại |
| `Object.keys(obj)` | Object | mảng **khoá** | ✅ phổ biến |
| `Object.values(obj)` | Object | mảng **giá trị** | |
| `Object.entries(obj)` | Object | mảng `[khoá, giá trị]` | ✅ hay dùng nhất với `for...of` |
| `for...of` | Mảng (iterable) | **phần tử** | ❌ Không dùng trực tiếp trên object thường (TypeError: not iterable) |
| `.forEach / .map / .filter / .find` | Mảng | tuỳ hàm | ⚠️ `forEach` **không chờ** `await` |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 — đơn giản: `Object.keys / values / entries`:**

```js
const customer = { company: 'ACME', phone: '0901', city: 'Hue' };

console.log(Object.keys(customer));    // => [ 'company', 'phone', 'city' ]
console.log(Object.values(customer));  // => [ 'ACME', '0901', 'Hue' ]
console.log(Object.entries(customer)); // => [ ['company','ACME'], ['phone','0901'], ['city','Hue'] ]

for (const [key, value] of Object.entries(customer)) { // (1)
  console.log(`${key} = ${value}`);                     // (2)
}
// => company = ACME
// => phone = 0901
// => city = Hue
```

1. `Object.entries(customer)` tạo mảng các cặp; `for...of` đi qua từng cặp; `[key, value]` là **destructuring mảng** (phần 4) — tách cặp thành 2 biến.
2. Template string in ra từng dòng.

**Ví dụ 2 — trung bình: mảng các object với `filter`, `map`, `find`, `reduce`:**

```js
const books = [
  { id: 1, name: 'Clean Code', price: 120000, author: 'Robert C. Martin' },
  { id: 2, name: 'Refactoring', price: 250000, author: 'Martin Fowler' },
  { id: 3, name: 'You Don\'t Know JS', price: 90000, author: 'Kyle Simpson' },
];

const names = books.map((b) => b.name);                          // (1)
const cheap = books.filter((b) => b.price < 150000);             // (2)
const fowler = books.find((b) => b.author === 'Martin Fowler');  // (3)
const total = books.reduce((sum, b) => sum + b.price, 0);        // (4)
const allHaveId = books.every((b) => typeof b.id === 'number');  // (5)

console.log(names);        // => [ 'Clean Code', 'Refactoring', "You Don't Know JS" ]
console.log(cheap.length); // => 2
console.log(fowler?.id);   // => 2
console.log(total);        // => 460000
console.log(allHaveId);    // => true
```

| # | Giải thích |
|---|---|
| (1) | `map` biến mỗi object thành một giá trị → mảng tên. |
| (2) | `filter` giữ lại object thoả điều kiện. |
| (3) | `find` trả về **object đầu tiên** khớp, hoặc `undefined` → nên dùng `?.`. |
| (4) | `reduce` cộng dồn giá, bắt đầu từ `0`. |
| (5) | `every` — mọi phần tử đều đúng? Rất hợp để **kiểm tra schema** đơn giản. |

**Ví dụ 3 — nâng cao: gom nhóm và chuyển đổi object ↔ mảng:**

```js
const byAuthor = {};
for (const book of books) {
  const key = book.author;
  byAuthor[key] = byAuthor[key] ?? [];   // (1) tạo mảng nếu chưa có
  byAuthor[key].push(book.name);         // (2)
}
console.log(byAuthor);
// => { 'Robert C. Martin': ['Clean Code'], 'Martin Fowler': ['Refactoring'], 'Kyle Simpson': ["You Don't Know JS"] }

const priceById = Object.fromEntries(books.map((b) => [b.id, b.price])); // (3)
console.log(priceById);   // => { '1': 120000, '2': 250000, '3': 90000 }

const discounted = Object.fromEntries(                                  // (4)
  Object.entries(priceById).map(([id, price]) => [id, price * 0.9]),
);
console.log(discounted);  // => { '1': 108000, '2': 225000, '3': 81000 }
```

1. `?? []` — nếu nhóm chưa có thì khởi tạo mảng rỗng.
2. Đẩy tên sách vào nhóm của tác giả.
3. `Object.fromEntries` biến mảng `[khoá, giá trị]` thành object. Lưu ý khoá object luôn là **chuỗi** (`'1'`).
4. Mẫu "entries → map → fromEntries" để **biến đổi mọi giá trị** của object.

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**A. Điền form bằng cách duyệt object (Page Object):**

```ts
// tests/pages/customer-form-page.ts
import { type Page } from '@playwright/test';

export type CustomerInput = {
  company: string;
  vat?: string;
  phone?: string;
  website?: string;
  city?: string;
  zip?: string;
};

export class CustomerFormPage {
  // Bản đồ: khoá dữ liệu -> selector trên form / data key -> field selector
  private readonly fields: Record<keyof CustomerInput, string> = {
    company: '#company',
    vat: '#vat',
    phone: '#phonenumber',
    website: '#website',
    city: '#city',
    zip: '#zip',
  };

  constructor(private readonly page: Page) {}

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients/client');
  }

  async fill(customer: CustomerInput) {
    for (const [key, value] of Object.entries(customer)) {      // duyệt object
      if (value === undefined) continue;                          // bỏ qua trường không truyền
      const selector = this.fields[key as keyof CustomerInput];
      await this.page.locator(selector).fill(value);              // await trong for...of ✅
    }
  }

  async save() {
    await this.page.getByRole('button', { name: 'Save' }).first().click();
  }
}
```

**B. Data-driven test bằng mảng object (login CRM với dữ liệu sai):**

```ts
import { test, expect } from '@playwright/test';

const invalidLogins = [
  { title: 'sai mật khẩu / wrong password', email: process.env.CRM_USER ?? '', password: `wrong-${Date.now()}` },
  { title: 'email không tồn tại / unknown email', email: `nobody-${Date.now()}@example.com`, password: 'whatever' },
];

for (const data of invalidLogins) {                 // sinh 1 test cho mỗi object
  test(`login thất bại: ${data.title}`, async ({ page }) => {
    await page.goto('https://crm.anhtester.com/admin/authentication');
    await page.getByLabel('Email Address').fill(data.email);
    await page.getByLabel('Password').fill(data.password);
    await page.getByRole('button', { name: 'Login' }).click();
    await expect(page).toHaveURL(/authentication/);  // vẫn ở trang login
  });
}
```

**C. Duyệt mảng sách từ Book API:**

```ts
import { test, expect } from '@playwright/test';

test('mỗi sách có id, name, price / every book has required fields', async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/api/book?limit=2');
  expect(res.ok()).toBeTruthy();
  const body = await res.json();

  expect(body.list.length).toBeLessThanOrEqual(2);
  for (const book of body.list) {
    expect(book).toHaveProperty('id');
    expect(typeof book.name).toBe('string');
    expect(typeof book.price).toBe('number');
  }
});
```

**❌ Code chưa tốt / Bad:**

```ts
// forEach không chờ await -> các lệnh fill chạy "bỏ rơi", test có thể kết thúc trước khi điền xong
Object.entries(customer).forEach(async ([key, value]) => {
  await page.locator(fields[key]).fill(value);
});
await page.getByRole('button', { name: 'Save' }).click(); // có thể bấm Save khi form chưa điền xong
```

**✅ Code tốt / Good:** dùng `for...of` như ví dụ A — mỗi `await` được chờ tuần tự.

**Vì sao / Why:** `forEach` bỏ qua Promise mà callback trả về, nên Playwright không biết phải chờ; còn `for...of` + `await` chạy đúng thứ tự.

### 2.4 Best Practices

**Lỗi người mới / Beginner mistakes:**

```js
// ❌ for...of trực tiếp trên object
for (const item of customer) {}            // TypeError: customer is not iterable
// ✅
for (const [k, v] of Object.entries(customer)) {}

// ❌ for...in trên mảng (key là chuỗi '0','1', có thể duyệt cả thuộc tính lạ)
for (const i in books) console.log(books[i]);
// ✅
for (const book of books) console.log(book);

// ❌ Dùng find rồi đọc thẳng thuộc tính
const price = books.find((b) => b.id === 99).price;   // TypeError khi không tìm thấy
// ✅
const price2 = books.find((b) => b.id === 99)?.price; // undefined
```

**Seniors chú ý / Senior notes:**
- `await` trong `for...of` chạy **tuần tự** (đúng cho thao tác UI trên một page). Với các request API **độc lập**, có thể chạy song song bằng `Promise.all(list.map(async ...))` — nhưng **không** làm vậy với thao tác UI trên cùng một `page`.
- Khi dùng mảng object để **sinh test**, tên test (`title`) phải **duy nhất** — Playwright báo lỗi nếu trùng tên test.
- Đừng giả định **thứ tự** sách trả về từ API trừ khi truyền `sort/sortBy`; hãy dùng `find` theo `id`.
- Dữ liệu data-driven nên đặt trong file riêng (`data/*.ts` hoặc `*.json`) để người không biết code cũng sửa được.

---

## 3. JSON: `JSON.stringify`, `JSON.parse` và đọc lỗi JSON sai / JSON

### 3.1 Kiến thức nền tảng / Foundations

**JSON (JavaScript Object Notation)** là một **định dạng văn bản (text format)** để lưu và truyền dữ liệu. Nó trông giống object JS, nhưng nó là **chuỗi ký tự**.
*JSON is a text format for storing and exchanging data; it looks like a JS object but it is a string.*

Ví dụ đời thường: object là **món đồ thật** trong nhà em; JSON là **bản mô tả món đồ viết trên giấy** để gửi qua bưu điện. Gửi đi thì phải "viết ra giấy" (`JSON.stringify`), nhận được thì phải "dựng lại món đồ" (`JSON.parse`).

**Vì sao tester cần JSON / Why testers need JSON:**
- Gần như mọi **REST API** (vd Book API) gửi/nhận JSON.
- File dữ liệu test (`users.json`), file `package.json`, `storageState` (cookie đăng nhập) của Playwright đều là JSON.
- In log/debug một object lồng sâu cho dễ đọc: `JSON.stringify(obj, null, 2)`.
- Tạo **bản sao sâu** đơn giản (có giới hạn — xem 3.4).

**Object JS vs JSON:**

| | **Object JavaScript** | **JSON** |
|---|---|---|
| Bản chất / Nature | Giá trị trong bộ nhớ | **Chuỗi văn bản** |
| Khoá / Keys | Không cần nháy: `{ name: 'A' }` | **Bắt buộc nháy kép**: `{"name":"A"}` |
| Chuỗi / Strings | `'đơn'`, `"kép"`, `` `backtick` `` | **Chỉ nháy kép** `"..."` |
| Dấu phẩy cuối / Trailing comma | Được phép | ❌ Không được |
| Comment | Được | ❌ Không được |
| Kiểu giá trị | Mọi thứ: hàm, `undefined`, `Date`, `Map`... | Chỉ: string, number, boolean, `null`, object, array |
| Đọc thuộc tính | `obj.name` | Phải `JSON.parse` trước |

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

```
JSON.stringify(value, replacer?, space?)   -> string
JSON.parse(text, reviver?)                 -> value
```

- `value` — giá trị cần chuyển thành chuỗi.
- `replacer` — (tuỳ chọn) mảng tên khoá cần giữ, hoặc hàm lọc/biến đổi; thường để `null`.
- `space` — (tuỳ chọn) số dấu cách thụt lề để **in đẹp (pretty-print)**.
- `text` — chuỗi JSON cần đọc.
- `reviver` — (tuỳ chọn) hàm biến đổi từng giá trị khi đọc.

**Ví dụ 1 — đơn giản: stringify ↔ parse:**

```js
const user = { name: 'An', age: 25, active: true };

const text = JSON.stringify(user);       // (1)
console.log(text);                       // => {"name":"An","age":25,"active":true}
console.log(typeof text);                // (2) => 'string'

const back = JSON.parse(text);           // (3)
console.log(back.name);                  // => 'An'
console.log(back === user);              // (4) => false
```

1. Object → chuỗi JSON (khoá có nháy kép, không dấu cách).
2. Kết quả là **string** — không thể `text.name`.
3. Chuỗi → object mới.
4. Đó là **object mới**, khác vùng nhớ với `user`.

**Ví dụ 2 — trung bình: pretty-print, replacer và những giá trị "biến mất":**

```js
const book = {
  id: 1,
  name: 'Clean Code',
  price: 120000,
  secretToken: 'abc',
  note: undefined,
  print() {},
  createdAt: new Date('2026-01-01T00:00:00Z'),
};

console.log(JSON.stringify(book, null, 2));                 // (1)
// => {
// =>   "id": 1,
// =>   "name": "Clean Code",
// =>   "price": 120000,
// =>   "secretToken": "abc",
// =>   "createdAt": "2026-01-01T00:00:00.000Z"
// => }

console.log(JSON.stringify(book, ['id', 'name']));          // (2) => {"id":1,"name":"Clean Code"}

console.log(JSON.stringify(book, (key, value) =>            // (3)
  key === 'secretToken' ? '***' : value));
// => {"id":1,"name":"Clean Code","price":120000,"secretToken":"***","createdAt":"2026-01-01T00:00:00.000Z"}

console.log(JSON.stringify([1, undefined, () => 1]));       // (4) => [1,null,null]
```

| # | Giải thích |
|---|---|
| (1) | `space = 2` → thụt lề 2 dấu cách, dễ đọc khi log. `note: undefined` và hàm `print` **bị bỏ**; `Date` thành **chuỗi ISO**. |
| (2) | Replacer dạng mảng → chỉ giữ khoá `id`, `name`. |
| (3) | Replacer dạng hàm → che (mask) dữ liệu nhạy cảm trước khi log. |
| (4) | Trong **mảng**, `undefined`/hàm thành `null` (để giữ vị trí). |

**Ví dụ 3 — nâng cao: đọc lỗi khi JSON sai / reading JSON errors:**

```js
const badSamples = [
  "{'name':'An'}",          // A: nháy đơn
  '{"name":"An",}',         // B: dấu phẩy cuối
  '{name:"An"}',            // C: khoá không có nháy
  '{"name":"An"',           // D: thiếu dấu }
  '',                       // E: chuỗi rỗng
  'undefined',              // F: không phải JSON
];

for (const text of badSamples) {
  try {
    JSON.parse(text);
  } catch (error) {
    console.log(`${error.name}: ${error.message}`);
  }
}
```

Kết quả (Node 20+/Chrome hiện đại — nội dung chính xác **có thể khác** giữa các phiên bản):
*Output (modern V8; exact wording varies by engine/version):*

```text
SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)
SyntaxError: Expected double-quoted property name in JSON at position 13 (line 1 column 14)
SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)
SyntaxError: Expected ',' or '}' after property value in JSON at position 12 (line 1 column 13)
SyntaxError: Unexpected end of JSON input
SyntaxError: "undefined" is not valid JSON
```

**Cách đọc lỗi / How to read the error:**

1. **`SyntaxError`** — loại lỗi: chuỗi **sai cú pháp JSON**. *Error type: invalid JSON syntax.*
2. **Mô tả** — "Expected double-quoted property name" = "đang chờ một tên khoá có nháy kép" → gợi ý chính xác nguyên nhân.
3. **`position 13`** — vị trí ký tự lỗi, **đếm từ 0**. Trong `{"name":"An",}`, ký tự số 13 là `}` — ngay sau dấu phẩy thừa.
4. **`Unexpected end of JSON input`** — chuỗi **bị cụt** hoặc **rỗng** (rất hay gặp khi API trả body rỗng, vd status 204).
5. **`Unexpected token '<', "<!DOCTYPE "... is not valid JSON`** — lỗi kinh điển khi test API: server trả về **trang HTML** (404/500/trang login) chứ không phải JSON → kiểm tra URL, status code và header `content-type`.

**Mẹo tìm vị trí lỗi / Locate the error:**

```js
const text = '{"name":"An",}';
const pos = 13;
console.log(text.slice(Math.max(0, pos - 10), pos) + ' 👉' + text[pos] + '👈 ' + text.slice(pos + 1, pos + 10));
// => "name":"An", 👉}👈
```

**Parse an toàn / Safe parse helper:**

```js
function safeParse(text) {
  try {
    return { ok: true, data: JSON.parse(text) };
  } catch (error) {
    return { ok: false, error: error.message, preview: String(text).slice(0, 100) };
  }
}
console.log(safeParse('{"a":1}'));  // => { ok: true, data: { a: 1 } }
console.log(safeParse('<html>'));   // => { ok: false, error: "Unexpected token '<', \"<html>\" is not valid JSON", preview: '<html>' }
```

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Trong Playwright, `request.get()` trả về `APIResponse`. Hai cách đọc body:
- `await res.json()` — Playwright tự `JSON.parse` giúp em.
- `await res.text()` — lấy chuỗi thô, tự parse (hữu ích khi cần debug).

Book API: `GET https://book.anhtester.com/api/book?limit=2` → `{"list":[{"id":..,"name":"..","price":..,"author":"..", ...}], ...}`.

```ts
// tests/api/book-client.ts  — "Page Object" cho API (API object)
import { type APIRequestContext, expect } from '@playwright/test';

export class BookApi {
  private readonly baseURL = 'https://book.anhtester.com/api';

  constructor(private readonly request: APIRequestContext) {}

  async listBooks(params: { limit?: number; page?: number; search?: string } = {}) {
    const res = await this.request.get(`${this.baseURL}/book`, { params }); // object -> query string
    expect(res.status(), await res.text()).toBe(200);                       // thông báo lỗi kèm body
    expect(res.headers()['content-type']).toContain('application/json');
    return res.json();
  }
}
```

```ts
// tests/api/book.spec.ts
import { test, expect } from '@playwright/test';
import { BookApi } from './book-client';

test('GET /api/book?limit=2 trả về JSON hợp lệ / returns valid JSON', async ({ request }) => {
  const api = new BookApi(request);
  const body = await api.listBooks({ limit: 2 });

  console.log(JSON.stringify(body.list[0], null, 2)); // in đẹp để quan sát / pretty log

  expect(Array.isArray(body.list)).toBe(true);
  expect(body.list.length).toBeLessThanOrEqual(2);
  expect(body.list[0]).toEqual(
    expect.objectContaining({
      id: expect.anything(),
      name: expect.any(String),
      price: expect.any(Number),
      author: expect.anything(),
    }),
  );
});
```

Giải thích:
- `{ params }` — Playwright nhận **object** và tự chuyển thành `?limit=2`.
- `expect(res.status(), await res.text())` — tham số thứ 2 là **custom message**: khi fail em thấy luôn body (HTML hay JSON lỗi).
- `expect.objectContaining` — chỉ kiểm tra các khoá quan trọng, không bắt buộc khớp toàn bộ object (API có thể thêm trường).

> ℹ️ `expect.anything()` dùng cho `id`/`author` vì thầy chỉ khẳng định chúng **tồn tại và khác null/undefined**; hãy gọi API, xem kiểu thực tế rồi siết chặt hơn (vd `expect.any(Number)`).

**❌ Code chưa tốt / Bad:**

```ts
const res = await request.get('https://book.anhtester.com/api/book?limit=2');
const body = JSON.parse(await res.text());              // tự parse không cần thiết
expect(JSON.stringify(body)).toContain('"price"');      // so sánh chuỗi: mong manh, mơ hồ
expect(body.list[0].name).toBe('Clean Code');           // phụ thuộc dữ liệu demo có thể đổi
```

**✅ Code tốt / Good:** như ví dụ `BookApi` ở trên.

**Vì sao / Why:**
- So sánh **chuỗi JSON** phụ thuộc thứ tự khoá, khoảng trắng → dễ fail sai. Hãy so sánh **object** với `toEqual` / `objectContaining` / `toHaveProperty`.
- Kiểm tra **status và content-type trước** → khi server trả HTML, lỗi rõ ràng thay vì `SyntaxError: Unexpected token '<'` khó hiểu.
- Không assert giá trị cụ thể của dữ liệu demo dùng chung (người khác có thể sửa/xoá).

**Ghi JSON ra file / Writing JSON files** — ví dụ lưu dữ liệu test đã sinh để debug:

```ts
import fs from 'node:fs';

const customer = { company: `Auto Co ${Date.now()}`, city: 'Hue' };
fs.writeFileSync('test-results/customer.json', JSON.stringify(customer, null, 2)); // object -> file
const loaded = JSON.parse(fs.readFileSync('test-results/customer.json', 'utf-8')); // file -> object
```

### 3.4 Best Practices

**Lỗi người mới / Beginner mistakes:**

```js
// ❌ 1. Đọc thuộc tính trên chuỗi JSON
const raw = '{"name":"An"}';
console.log(raw.name);                 // undefined
// ✅
console.log(JSON.parse(raw).name);     // 'An'

// ❌ 2. Parse 2 lần
const obj = JSON.parse(JSON.parse('"{\\"a\\":1}"')); // chỉ đúng khi API "double-encode"
JSON.parse({ a: 1 });                  // ❌ SyntaxError: Unexpected token 'o', "[object Object]" is not valid JSON
// ✅ Kiểm tra typeof trước khi parse
const value = typeof input === 'string' ? JSON.parse(input) : input;

// ❌ 3. Viết file .json theo cú pháp JS
// { name: 'An', }     -> sai: khoá không nháy, nháy đơn, dấu phẩy cuối
// ✅ {"name": "An"}

// ❌ 4. Dùng JSON để clone object có Date/undefined/hàm
const copy = JSON.parse(JSON.stringify({ d: new Date(), u: undefined }));
console.log(copy);                     // => { d: '2026-...Z' }  (Date thành chuỗi, mất u)
// ✅
const copy2 = structuredClone({ d: new Date(), u: undefined }); // giữ Date & undefined
```

**Seniors chú ý / Senior notes:**
- **Không log token/mật khẩu**: dùng replacer để che (`'***'`) trước khi `console.log` hoặc attach vào report.
- Với response lớn, đính kèm vào report thay vì `console.log`:
  `await test.info().attach('book-list', { body: JSON.stringify(body, null, 2), contentType: 'application/json' });`
- `JSON.stringify` **ném lỗi** với object có **vòng tham chiếu (circular)** — `TypeError: Converting circular structure to JSON`. Đừng stringify `page`, `Locator`...
- Số lớn hơn `Number.MAX_SAFE_INTEGER` (id 19 chữ số) có thể **mất độ chính xác** khi parse.
- Kiểm tra **schema** (khoá bắt buộc + kiểu) thay vì giá trị cụ thể; với dự án lớn dùng thư viện schema (zod/ajv).

---

## 4. Destructuring và vì sao test viết `async ({ page })` / Destructuring

### 4.1 Kiến thức nền tảng / Foundations

**Destructuring (phân rã / bóc tách)** là cú pháp **lấy nhanh** nhiều giá trị từ object (hoặc mảng) và gán vào các biến, chỉ trong một dòng.
*Destructuring unpacks values from objects or arrays into distinct variables.*

Ví dụ đời thường: em nhận một **thùng hàng** (object). Thay vì mỗi lần cần gì lại mở thùng (`box.phone`, `box.charger`), em **bóc thùng một lần** và đặt từng món ra bàn: `const { phone, charger } = box`.

**Vì sao quan trọng với Playwright / Why it matters:**

Mọi test Playwright đều có dạng:

```ts
test('tên test', async ({ page }) => { ... });
```

- Playwright gọi hàm test của em và truyền vào **MỘT object** chứa các **fixture**: `{ page, context, browser, request, browserName, ... }`.
- `({ page })` = **destructuring tham số** — "từ object fixture, chỉ lấy `page`".
- Điều đặc biệt: Playwright **đọc danh sách khoá em destructure** để biết cần chuẩn bị fixture nào. Viết `({ request })` → Playwright chỉ chuẩn bị API context, **không mở trình duyệt** → test API chạy nhanh hơn.
- `async` vì bên trong em dùng `await` (mọi thao tác Playwright đều trả về **Promise** — sẽ học sâu ở Bài 6).

*Playwright passes a single fixtures object to your test function. `({ page })` destructures it, and Playwright inspects which fixtures you destructure to set up only those.*

**Phân biệt / Comparison:**

| | Destructuring `{ }` | Spread/Rest `...` |
|---|---|---|
| Ở vế trái `=` / tham số | **Lấy ra** các giá trị | `...rest` = **gom phần còn lại** |
| Ở vế phải / trong literal | (tạo object) | `...obj` = **trải ra** để gộp (phần 5) |

| Viết | Ý nghĩa |
|---|---|
| `const { page } = fixtures` | Destructuring object (theo **tên khoá**) |
| `const [first] = list` | Destructuring mảng (theo **vị trí**) |
| `async ({ page }) => {}` | Destructuring **trong tham số hàm** |
| `async (fixtures) => { fixtures.page }` | Không destructure — chạy được trong JS, nhưng **Playwright báo lỗi**: tham số đầu tiên phải dùng object destructuring |

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

```js
const { key1, key2: newName, key3 = defaultValue, nested: { inner }, ...rest } = source;
```

| Phần / Part | Ý nghĩa |
|---|---|
| `key1` | Tạo biến `key1` = `source.key1` |
| `key2: newName` | Lấy `source.key2` nhưng **đặt tên biến** là `newName` (đổi tên / rename) |
| `key3 = defaultValue` | Nếu `source.key3` là `undefined` thì dùng mặc định |
| `nested: { inner }` | Destructuring lồng nhau → biến `inner` = `source.nested.inner` |
| `...rest` | Gom **các khoá còn lại** vào object `rest` |

**Ví dụ 1 — đơn giản:**

```js
const book = { id: 1, name: 'Clean Code', price: 120000 };

const { name, price } = book;     // (1)
console.log(name, price);         // => Clean Code 120000

const [a, b] = ['x', 'y', 'z'];   // (2)
console.log(a, b);                // => x y
```

1. Tạo 2 biến `name`, `price` từ khoá cùng tên.
2. Destructuring mảng theo vị trí.

**Ví dụ 2 — trung bình: đổi tên, mặc định, lồng nhau, rest:**

```js
const response = {
  status: 200,
  data: { list: [{ id: 7, name: 'Refactoring', author: 'Martin Fowler' }], total: 1 },
  headers: { 'content-type': 'application/json' },
};

const {
  status: code,                       // (1)
  data: { list: [firstBook], total }, // (2)
  retry = 0,                          // (3)
  ...others                           // (4)
} = response;

console.log(code);       // => 200
console.log(firstBook);  // => { id: 7, name: 'Refactoring', author: 'Martin Fowler' }
console.log(total);      // => 1
console.log(retry);      // => 0
console.log(others);     // => { headers: { 'content-type': 'application/json' } }
```

1. Lấy `status` nhưng đặt tên biến `code`.
2. Vào `data`, lấy phần tử đầu của `list` thành `firstBook`, và `total`. (Lưu ý: **không** có biến `data` hay `list` được tạo.)
3. `retry` không có → mặc định `0`.
4. `others` chứa các khoá chưa được lấy (`headers`). Các khoá đã lấy (`status`, `data`) bị loại.

**Ví dụ 3 — nâng cao: destructuring trong tham số hàm (giống Playwright):**

```js
// Mô phỏng cách Playwright gọi test / Simulating how Playwright calls your test
function fakeRunner(testFn) {
  const fixtures = { page: '<Page>', request: '<APIRequestContext>', browserName: 'chromium' };
  return testFn(fixtures);                        // (1) truyền MỘT object
}

fakeRunner(({ page, browserName }) => {           // (2) bóc tách ngay trong tham số
  console.log(page, browserName);                 // => <Page> chromium
});

function login({ email, password, remember = false } = {}) { // (3)
  return `${email} / ${'*'.repeat(password.length)} / remember=${remember}`;
}
console.log(login({ password: 'my-secret-pass', email: 'a@b.com' }));  // => a@b.com / ************** / remember=false

for (const { id, name } of [{ id: 1, name: 'A' }, { id: 2, name: 'B' }]) { // (4)
  console.log(id, name);
}
// => 1 A
// => 2 B

let x = 1, y = 2;
[x, y] = [y, x];                                   // (5) hoán đổi / swap
console.log(x, y);                                 // => 2 1
```

1. Runner gọi hàm test với **một** object fixtures.
2. `({ page, browserName })` lấy 2 khoá cần dùng — chính là cách viết test Playwright.
3. **Named parameters**: thứ tự truyền không quan trọng; `remember = false` là mặc định; `= {}` để gọi `login()` không đối số không bị lỗi destructure `undefined`.
4. Destructuring ngay trong vòng lặp mảng object.
5. Destructuring mảng để hoán đổi 2 biến.

### 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**A. Các fixture hay dùng / Common fixtures:**

```ts
import { test, expect } from '@playwright/test';

test('UI test cần page', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
});

test('API test chỉ cần request — không mở trình duyệt', async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/api/book?limit=2');
  const { list } = await res.json();                 // destructure body JSON
  const [first] = list;                              // phần tử đầu
  const { name, price } = first;                     // các trường cần dùng
  expect(name).toEqual(expect.any(String));
  expect(price).toEqual(expect.any(Number));
});

test('nhiều fixture cùng lúc', async ({ page, browserName }, testInfo) => {
  test.skip(browserName === 'webkit', 'Ví dụ: bỏ qua trên WebKit');
  testInfo.annotations.push({ type: 'note', description: `chạy trên ${browserName}` });
  await page.goto('https://book.anhtester.com/');
});
```

- Tham số **thứ 2** `testInfo` không phải fixture mà là thông tin về test đang chạy (tên, thư mục output, attach...).

**B. Page Object nhận object và destructure:**

```ts
// tests/pages/login-page.ts
import { type Page, expect } from '@playwright/test';

type Credentials = { email: string; password: string; remember?: boolean };

export class LoginPage {
  constructor(private readonly page: Page) {}

  async login({ email, password, remember = false }: Credentials) {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
    await this.page.getByLabel('Email Address').fill(email);
    await this.page.getByLabel('Password').fill(password);
    if (remember) await this.page.getByLabel('Remember me').check();
    await this.page.getByRole('button', { name: 'Login' }).click();
    await expect(this.page).toHaveURL(/\/admin\/?$/);
  }
}
```

```ts
// tests/login.spec.ts
import { test } from '@playwright/test';
import { LoginPage } from './pages/login-page';

test('đăng nhập CRM / CRM login', async ({ page }) => {
  const { CRM_USER = '', CRM_PASSWORD = '' } = process.env;   // destructure biến môi trường
  await new LoginPage(page).login({ email: CRM_USER, password: CRM_PASSWORD, remember: true });
});
```

**❌ Code chưa tốt / Bad:**

```ts
test('login', async (fixtures) => {                 // ❌ Playwright: first argument must use object destructuring
  await fixtures.page.goto('/admin/authentication');
});

test('api', async ({ page, request }) => {           // ❌ khai báo page nhưng không dùng → mở browser vô ích
  const res = await request.get('https://book.anhtester.com/api/book?limit=2');
});

async login(email: string, password: string, remember: boolean, timeout: number) {} // ❌ dễ truyền sai thứ tự
```

**✅ Code tốt / Good:**

```ts
test('login', async ({ page }) => { /* ... */ });
test('api', async ({ request }) => { /* ... */ });
async login({ email, password, remember = false }: Credentials) { /* ... */ }
```

**Vì sao / Why:**
- Playwright **phân tích** tham số đầu để biết fixture cần dùng — không destructure thì nó không biết.
- Chỉ destructure fixture **thực sự cần** → setup ít hơn, test nhanh hơn.
- Tham số object có tên → đọc chỗ gọi là hiểu, thêm tuỳ chọn không phá vỡ code cũ.

### 4.4 Best Practices

**Lỗi người mới / Beginner mistakes:**

```js
// ❌ 1. Destructure từ undefined
const { list } = undefined;                  // TypeError: Cannot destructure property 'list' of 'undefined'
// ✅ Mặc định object rỗng / default to {}
const { list: items = [] } = maybeBody ?? {};

// ❌ 2. Nhầm cú pháp đổi tên với kiểu TypeScript
const { name: string } = book;               // KHÔNG phải khai báo kiểu! Tạo biến tên "string"
// ✅ TypeScript:
const { name }: { name: string } = book;

// ❌ 3. Destructure mà không có let/const khi gán lại
// { a } = obj;                              // SyntaxError (JS hiểu { là block)
// ✅
let a; ({ a } = obj);

// ❌ 4. Giá trị mặc định chỉ áp dụng cho undefined, không cho null
const { author = 'Unknown' } = { author: null };
console.log(author);                         // => null (không phải 'Unknown')
// ✅
const { author: rawAuthor } = { author: null };
const authorName = rawAuthor ?? 'Unknown';
```

**Seniors chú ý / Senior notes:**
- Đừng destructure **quá sâu** trong một dòng (`{ data: { list: [{ author: { name } }] } }`) — khó đọc và một tầng thiếu là văng lỗi. Tách 2–3 bước, kèm assertion ở giữa.
- Destructure dữ liệu **sau khi** đã assert response OK; nếu không, lỗi sẽ là `TypeError` khó hiểu thay vì "status 500".
- Khi tự viết **custom fixture** (Bài 10), fixture cũng nhận `({ page }, use) => ...` — cùng một cơ chế destructuring.

---

## 5. Gộp và ghi đè Object bằng spread `...` / Merging with spread

### 5.1 Kiến thức nền tảng / Foundations

**Spread syntax `...`** "trải" toàn bộ thuộc tính của một object vào một object **mới**. Nhờ đó em có thể **sao chép**, **gộp** và **ghi đè** dữ liệu mà không sửa object gốc.
*Spread copies an object's own enumerable properties into a new object literal — useful for copying, merging and overriding.*

Ví dụ đời thường: em có **mẫu đơn chuẩn** (template) đã điền sẵn các ô mặc định. Mỗi lần cần, em **photo** mẫu đó (spread) rồi **sửa vài ô** (ghi đè). Bản gốc không bị đụng tới.

**Vì sao tester cần / Why testers need it:**
- **Dữ liệu mặc định + ghi đè**: `{ ...defaultCustomer, company: 'X' }` — mỗi test chỉ viết phần **khác biệt**.
- **Test validation**: tạo bộ dữ liệu "sai một trường" `{ ...validUser, email: 'abc' }`.
- **Cấu hình**: gộp cấu hình chung với cấu hình môi trường (dev/staging).
- **Bất biến (immutability)**: không sửa object dùng chung → test song song không ảnh hưởng nhau.

**Phân biệt / Comparison:**

| | `{ ...a, ...b }` | `Object.assign(a, b)` | `structuredClone(a)` |
|---|---|---|---|
| Tạo object mới? | ✅ | ❌ sửa trực tiếp `a` (trừ khi `Object.assign({}, a, b)`) | ✅ |
| Sao chép sâu (deep)? | ❌ nông (shallow) | ❌ nông | ✅ sâu |
| Dùng khi | Gộp/ghi đè hằng ngày | Code cũ | Cần bản sao độc lập hoàn toàn |

| | **Spread** `...` (vế phải / literal) | **Rest** `...` (vế trái / tham số) |
|---|---|---|
| Việc làm | Trải ra | Gom lại |
| Ví dụ | `const b = { ...a, x: 1 }` | `const { x, ...others } = b` |

> **Shallow copy (sao chép nông)**: chỉ tầng **ngoài cùng** được sao chép; object lồng bên trong vẫn **dùng chung** tham chiếu với bản gốc.
> *Only top-level properties are copied; nested objects are still shared.*

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

```js
const result = { ...source1, ...source2, key: value };
```

- Thuộc tính được ghi **từ trái sang phải**; khoá trùng → **cái viết sau thắng** (*last one wins*).

**Ví dụ 1 — đơn giản: sao chép và ghi đè:**

```js
const defaults = { city: 'Ho Chi Minh', currency: 'USD', active: true };

const copy = { ...defaults };                         // (1)
const custom = { ...defaults, city: 'Ha Noi' };       // (2)
const wrongOrder = { city: 'Ha Noi', ...defaults };   // (3)

console.log(copy === defaults);  // => false
console.log(custom.city);        // => 'Ha Noi'
console.log(wrongOrder.city);    // => 'Ho Chi Minh'
console.log(defaults.city);      // => 'Ho Chi Minh' (gốc không đổi)
```

1. Object mới có cùng thuộc tính.
2. Trải mặc định **trước**, ghi đè `city` **sau** → `'Ha Noi'`.
3. Ghi đè đặt **trước** → bị `...defaults` đè lại. **Thứ tự quan trọng!**

**Ví dụ 2 — trung bình: gộp nhiều nguồn, thêm có điều kiện, bỏ khoá:**

```js
const base = { baseURL: 'https://crm.anhtester.com', timeout: 30000 };
const env = { timeout: 60000 };
const isCI = true;

const config = {
  ...base,                              // (1)
  ...env,                               // (2)
  ...(isCI && { retries: 2 }),          // (3)
  ...(false && { video: 'on' }),        // (4)
};
console.log(config);
// => { baseURL: 'https://crm.anhtester.com', timeout: 60000, retries: 2 }

const user = { email: 'a@b.com', password: 'secret', role: 'admin' };
const { password, ...safeUser } = user; // (5)
console.log(safeUser);                  // => { email: 'a@b.com', role: 'admin' }
```

1. Lấy toàn bộ `base`.
2. `env` ghi đè `timeout`.
3. Spread **có điều kiện**: nếu `isCI` đúng → trải `{ retries: 2 }`.
4. `false` được spread thành "không có gì" → không thêm khoá (spread `false`/`null`/`undefined` vào object là an toàn).
5. **Rest** để **bỏ** khoá `password` (vd trước khi log).

**Ví dụ 3 — nâng cao: bẫy shallow copy và cách gộp lồng nhau:**

```js
const original = { name: 'An', address: { city: 'Hue' }, tags: ['vip'] };

const shallow = { ...original };
shallow.address.city = 'Da Nang';         // (1)
shallow.tags.push('new');
console.log(original.address.city);       // => 'Da Nang'  ⚠️ gốc bị đổi!
console.log(original.tags);               // => [ 'vip', 'new' ] ⚠️

const original2 = { name: 'An', address: { city: 'Hue', zip: '530000' } };
const nestedMerge = {                     // (2)
  ...original2,
  address: { ...original2.address, city: 'Da Nang' },
};
console.log(nestedMerge.address);         // => { city: 'Da Nang', zip: '530000' }
console.log(original2.address.city);      // => 'Hue' ✅

const deep = structuredClone(original2);  // (3)
deep.address.city = 'Can Tho';
console.log(original2.address.city);      // => 'Hue' ✅

const books = [{ id: 1, price: 100 }, { id: 2, price: 200 }];
const sale = books.map((b) => ({ ...b, price: b.price * 0.8 })); // (4)
console.log(sale);                        // => [ { id: 1, price: 80 }, { id: 2, price: 160 } ]
console.log(books[0].price);              // => 100 ✅
```

1. Spread chỉ chép tầng ngoài: `address` và `tags` vẫn **trỏ cùng** object/mảng với gốc.
2. Gộp lồng nhau đúng cách: spread **từng tầng** cần sửa.
3. `structuredClone` sao chép sâu toàn bộ.
4. Mẫu "map + spread" để tạo mảng object mới đã sửa, không đụng mảng gốc. Lưu ý `({ ... })` — cần **ngoặc tròn** để arrow function trả về object.

### 5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**A. Factory dữ liệu khách hàng với overrides:**

```ts
// tests/data/customer-factory.ts
export type Customer = {
  company: string;
  phone: string;
  website: string;
  city: string;
  zip: string;
};

const DEFAULT_CUSTOMER: Readonly<Omit<Customer, 'company'>> = Object.freeze({
  phone: '0900000000',
  website: 'https://example.com',
  city: 'Ho Chi Minh',
  zip: '700000',
});

export function buildCustomer(overrides: Partial<Customer> = {}): Customer {
  return {
    ...DEFAULT_CUSTOMER,                    // 1. mặc định
    company: `Auto Co ${Date.now()}`,       // 2. trường luôn duy nhất
    ...overrides,                           // 3. test ghi đè cuối cùng — luôn thắng
  };
}
```

```ts
// tests/crm-customer-variants.spec.ts
import { test, expect } from '@playwright/test';
import { buildCustomer } from './data/customer-factory';
import { CustomerFormPage } from './pages/customer-form-page';
import { LoginPage } from './pages/login-page';

test.beforeEach(async ({ page }) => {
  await new LoginPage(page).login({
    email: process.env.CRM_USER ?? '',
    password: process.env.CRM_PASSWORD ?? '',
  });
});

test('tạo khách hàng ở Hà Nội / create customer in Ha Noi', async ({ page }) => {
  const customer = buildCustomer({ city: 'Ha Noi' });   // chỉ khai báo phần khác biệt
  const form = new CustomerFormPage(page);
  await form.goto();
  await form.fill(customer);
  await form.save();
  await expect(page.locator('#company')).toHaveValue(customer.company);
});

test('bỏ trống Company thì không lưu được / empty company is rejected', async ({ page }) => {
  const customer = buildCustomer({ company: '' });       // dữ liệu "sai một trường"
  const form = new CustomerFormPage(page);
  await form.goto();
  await form.fill(customer);
  await form.save();
  await expect(page).toHaveURL(/\/admin\/clients\/client\/?$/); // vẫn ở form tạo mới
});
```

> `CustomerFormPage.fill` nhận `CustomerInput` (mục 2.3); `Customer` khớp với kiểu đó (mọi khoá đều có trong bản đồ `fields`, kể cả `zip`).

**B. Gộp query params cho Book API:**

```ts
import { test, expect } from '@playwright/test';

const DEFAULT_QUERY = { limit: 2, page: 1 };

test('tìm sách với tham số gộp / merged query params', async ({ request }) => {
  const params = { ...DEFAULT_QUERY, search: 'a' };   // gộp mặc định + riêng
  const res = await request.get('https://book.anhtester.com/api/book', { params });
  expect(res.ok()).toBeTruthy();
  const { list } = await res.json();
  expect(list.length).toBeLessThanOrEqual(params.limit);
});
```

**C. Gộp object trong `playwright.config.ts` (tham khảo, Bài 11):**

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  use: { baseURL: 'https://crm.anhtester.com', trace: 'on-first-retry' },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'mobile', use: { ...devices['Pixel 7'], locale: 'vi-VN' } }, // preset + ghi đè
  ],
});
```

**❌ Code chưa tốt / Bad:**

```ts
// data dùng chung bị SỬA trực tiếp
export const customerData = { company: 'Test Co', city: 'Ho Chi Minh' };

test('test A', async ({ page }) => {
  customerData.city = 'Ha Noi';            // ❌ đổi dữ liệu của test khác
  // ...
});
test('test B', async ({ page }) => {
  // ❌ city có thể là 'Ha Noi' hay 'Ho Chi Minh' tuỳ thứ tự chạy -> flaky
});
```

**✅ Code tốt / Good:**

```ts
test('test A', async ({ page }) => {
  const customer = buildCustomer({ city: 'Ha Noi' });  // bản riêng của test A
});
test('test B', async ({ page }) => {
  const customer = buildCustomer();                    // mặc định, không bị ảnh hưởng
});
```

**Vì sao / Why:** spread tạo **object mới** cho mỗi test → test **độc lập**, chạy song song hay đổi thứ tự đều ổn định; đọc test là thấy ngay "khác mặc định ở điểm nào".

### 5.4 Best Practices

**Lỗi người mới / Beginner mistakes:**

```js
// ❌ 1. Đặt override trước spread
const c1 = { city: 'Ha Noi', ...defaults };   // city bị defaults đè
// ✅
const c2 = { ...defaults, city: 'Ha Noi' };

// ❌ 2. Tưởng spread là deep copy
const copy = { ...original };
copy.address.city = 'X';                       // sửa luôn original
// ✅
const copy2 = { ...original, address: { ...original.address, city: 'X' } };
// hoặc structuredClone(original)

// ❌ 3. Override bằng undefined vô tình xoá giá trị mặc định
const overrides = { city: undefined };
const c3 = { ...defaults, ...overrides };
console.log(c3.city);                          // => undefined (không phải 'Ho Chi Minh')
// ✅ Lọc bỏ undefined trước khi gộp
const clean = Object.fromEntries(Object.entries(overrides).filter(([, v]) => v !== undefined));
const c4 = { ...defaults, ...clean };

// ❌ 4. Quên ngoặc tròn khi arrow function trả object
const bad = books.map((b) => { ...b, sale: true });   // SyntaxError
// ✅
const good = books.map((b) => ({ ...b, sale: true }));
```

**Seniors chú ý / Senior notes:**
- **Factory + overrides** (`buildX(overrides)`) là mẫu chuẩn cho test data: mặc định hợp lệ, trường duy nhất tự sinh, test chỉ ghi đè phần cần.
- `Object.freeze` cho hằng mặc định để phát hiện ai đó lỡ sửa (chế độ strict sẽ ném lỗi).
- Spread **mảng/object lớn** trong vòng lặp tạo nhiều bản sao → tốn bộ nhớ; với dữ liệu test thường không đáng kể, nhưng đừng spread trong vòng lặp hàng chục nghìn lần.
- Spread chỉ chép thuộc tính **riêng, enumerable** — **không** chép method của **class** (nằm trên prototype). Đừng spread một Page Object.

---

## 6. Tổng hợp: Page Object + test data + API JSON / Putting it all together

Một bộ test nhỏ dùng **tất cả** kiến thức của bài:

```ts
// tests/bai-02-summary.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from './pages/login-page';
import { CustomerFormPage } from './pages/customer-form-page';
import { buildCustomer } from './data/customer-factory';

const credentials = {                                   // [Object] + [??]
  email: process.env.CRM_USER ?? '',
  password: process.env.CRM_PASSWORD ?? '',
};

test.describe('Bài 2 — tổng hợp / summary', () => {
  test('Book API: đọc JSON và kiểm tra từng sách', async ({ request }) => {   // [destructuring fixture]
    const res = await request.get('https://book.anhtester.com/api/book', { params: { limit: 2 } });
    expect(res.status(), await res.text()).toBe(200);

    const { list = [] } = await res.json();                                  // [JSON] + [destructuring]
    for (const { id, name, price } of list) {                                // [duyệt mảng object]
      expect(id).toBeDefined();
      expect(name).toEqual(expect.any(String));
      expect(price).toEqual(expect.any(Number));
    }
    const summary = list.map(({ name, price }) => ({ name, price }));        // [shorthand]
    await test.info().attach('books.json', {
      body: JSON.stringify(summary, null, 2),                               // [JSON.stringify]
      contentType: 'application/json',
    });
  });

  test('CRM: tạo khách hàng với dữ liệu ghi đè', async ({ page }) => {
    const customer = buildCustomer({ city: 'Da Nang' });                     // [spread overrides]
    await new LoginPage(page).login({ ...credentials, remember: false });    // [spread gộp]

    const form = new CustomerFormPage(page);
    await form.goto();
    await form.fill(customer);                                               // [duyệt object]
    await form.save();
    await expect(page.locator('#company')).toHaveValue(customer.company);
    // Cleanup: xoá khách hàng — xem bai-tap.md (Senior)
  });
});
```

---

## 7. Tóm tắt / Summary

| Chủ đề / Topic | Nhớ / Remember |
|---|---|
| Object | `{ key: value }`; đọc `obj.key` hoặc `obj[varKey]`; thêm/sửa bằng gán; xoá bằng `delete` |
| `?.` | Đọc an toàn, trả `undefined` thay vì TypeError |
| `??` | Mặc định chỉ khi `null/undefined` (khác `\|\|`) |
| Duyệt | `Object.entries` + `for...of`; mảng object: `map/filter/find/every/reduce`; **không** `forEach(async)` |
| JSON | Chuỗi văn bản; `stringify` (object→text), `parse` (text→object); lỗi `SyntaxError` + `position` |
| Destructuring | `const { a, b: x, c = 1, ...rest } = obj`; `async ({ page })` = lấy fixture `page` |
| Spread | `{ ...defaults, ...overrides }` — sau thắng trước; **shallow copy** |

---

## Tiếp theo / Next

- 🏋️ Bài tập thực hành / Practice: [./bai-tap.md](./bai-tap.md)
- 🎤 Câu hỏi phỏng vấn & tình huống / Interview & scenarios: [./phong-van.md](./phong-van.md)
