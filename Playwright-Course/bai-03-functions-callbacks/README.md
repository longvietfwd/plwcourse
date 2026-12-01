# Bài 3 — Hàm, arrow function và callback trong JavaScript
# Lesson 3 — Functions, arrow functions and callbacks in JavaScript

> Mục tiêu / Goal: sau bài này bạn đọc được **mọi dòng** của một file test Playwright, hiểu vì sao nó được viết
> bằng "hàm lồng hàm", và tự gói các bước chuẩn bị dữ liệu đăng nhập CRM thành những hàm nhỏ, dễ tái sử dụng.
> After this lesson you can read every line of a Playwright test and wrap CRM login data preparation into small reusable functions.

Kiến thức cần có / Prerequisites: [Bài 1 — Vòng lặp & Mảng](../bai-01-javascript-loops-arrays/README.md),
[Bài 2 — Object & JSON](../bai-02-objects-json/README.md).

> 📝 Ghi chú: các ví dụ JavaScript thuần chạy được bằng `node ten-file.js`. Các ví dụ Playwright viết bằng
> TypeScript (`.spec.ts`) với vài chú thích kiểu như `: string`, `: Page` — bạn chỉ cần hiểu "đây là nhãn kiểu dữ liệu",
> sẽ học kỹ ở [Bài 7](../bai-07-typescript/README.md). Từ khóa `async/await` sẽ học kỹ ở [Bài 6](../bai-06-async-modules-errors/README.md);
> ở bài này chỉ cần nhớ: *`await` = "đợi bước này xong rồi mới làm bước tiếp theo"*.
> Plain JS examples run with Node; Playwright examples are TypeScript — types (Lesson 7) and async/await (Lesson 6) are previewed only.

---

## Mục lục / Table of contents

1. [Vì sao cần hàm: khai báo, tham số và giá trị trả về / Why functions: declaration, parameters, return values](#1-vì-sao-cần-hàm-khai-báo-tham-số-và-giá-trị-trả-về--why-functions-declaration-parameters-return-values)
   - 1.1 Kiến thức nền tảng / Foundations
   - 1.2 Cú pháp và cách sử dụng / Syntax & usage
   - 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage
   - 1.4 Best Practices
2. [Tham số mặc định, Object làm tham số, phạm vi biến / Default parameters, object parameters, block scope](#2-tham-số-mặc-định-object-làm-tham-số-và-phạm-vi-biến--default-parameters-object-parameters-and-scope)
   - 2.1 Kiến thức nền tảng / Foundations
   - 2.2 Cú pháp và cách sử dụng / Syntax & usage
   - 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage
   - 2.4 Best Practices
3. [Arrow function — cách viết hàm ngắn gọn / Arrow functions](#3-arrow-function--cách-viết-hàm-ngắn-gọn--arrow-functions)
   - 3.1 Kiến thức nền tảng / Foundations
   - 3.2 Cú pháp và cách sử dụng / Syntax & usage
   - 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage
   - 3.4 Best Practices
4. [Callback và cách đọc một test Playwright / Callbacks and reading a Playwright test](#4-callback-và-cách-đọc-một-test-playwright--callbacks-and-reading-a-playwright-test)
   - 4.1 Kiến thức nền tảng / Foundations
   - 4.2 Cú pháp và cách sử dụng / Syntax & usage
   - 4.3 Mổ xẻ một test Playwright từng dòng / Dissecting a Playwright test line by line
   - 4.4 Best Practices
5. [Thực hành: gói bước chuẩn bị data đăng nhập CRM thành hàm nhỏ / Hands-on: CRM login data helpers](#5-thực-hành-gói-bước-chuẩn-bị-data-đăng-nhập-crm-thành-các-hàm-nhỏ--hands-on-crm-login-data-helpers)
   - 5.1 Kiến thức nền tảng / Foundations
   - 5.2 Xây dựng từng hàm / Building each function
   - 5.3 Test đăng nhập CRM dùng các hàm đó (kết hợp POM) / CRM login test using the helpers (with POM)
   - 5.4 Best Practices
6. [Tổng kết / Summary](#6-tổng-kết--summary)

---

## 1. Vì sao cần hàm: khai báo, tham số và giá trị trả về / Why functions: declaration, parameters, return values

### 1.1 Kiến thức nền tảng / Foundations

**Hàm (function)** là một *khối lệnh có tên*, được viết một lần và gọi lại bao nhiêu lần cũng được.
*A function is a named, reusable block of code: define once, call many times.*

🍜 **Ví dụ đời thường / Daily-life analogy:** Hàm giống một **công thức nấu phở**.
- Công thức (định nghĩa hàm) viết một lần trong sổ.
- Nguyên liệu bạn đưa vào (thịt bò hay thịt gà) là **tham số / parameters**.
- Bát phở làm ra là **giá trị trả về / return value**.
- Mỗi lần "nấu theo công thức" là một **lần gọi hàm / function call**.

**Vì sao Automation Tester cần hàm? / Why testers need functions**

| Vấn đề khi KHÔNG dùng hàm / Problem without functions | Hàm giải quyết thế nào / How functions solve it |
|---|---|
| 20 test đều copy 5 dòng đăng nhập CRM. Đổi label "Email Address" → phải sửa 20 chỗ. | Gói vào `loginToCrm(...)` → sửa 1 chỗ. *Single source of truth.* |
| Test dài 80 dòng, khó đọc "test này đang kiểm tra gì". | Tên hàm như `createCustomer()` nói rõ ý định (*intent*). |
| Mỗi test tự sinh tên công ty theo kiểu khác nhau → dữ liệu lộn xộn trên site demo dùng chung. | Một hàm `uniqueCompanyName()` → quy ước thống nhất `pw-course-<timestamp>`. |
| Logic kiểm tra (validate email, đọc env) lẫn với thao tác UI. | Tách thành hàm nhỏ, test riêng được, không cần mở trình duyệt. |

**Các thuật ngữ dễ nhầm / Easily-confused terms**

| Thuật ngữ / Term | Nghĩa / Meaning | Ví dụ |
|---|---|---|
| Khai báo hàm / *function declaration* | Viết ra công thức, **chưa chạy** | `function greet(name) { ... }` |
| Gọi hàm / *function call (invocation)* | Thực sự chạy công thức | `greet('An')` |
| Tham số / *parameter* | Tên biến "chỗ trống" trong định nghĩa | `name` trong `function greet(name)` |
| Đối số / *argument* | Giá trị thật truyền vào khi gọi | `'An'` trong `greet('An')` |
| `return` | Trả kết quả **về cho người gọi** và **kết thúc hàm** | `return 'Hi ' + name;` |
| `console.log` | Chỉ **in ra màn hình**, KHÔNG trả gì về | `console.log('Hi')` |
| `greet` (không ngoặc) | Bản thân hàm (một giá trị) | dùng khi truyền hàm làm callback |
| `greet()` (có ngoặc) | Kết quả sau khi chạy hàm | dùng khi cần giá trị |

> ⚠️ Nhầm lẫn kinh điển của người mới: **`console.log` ≠ `return`**. In ra màn hình không có nghĩa là hàm trả về giá trị.
> *Printing is not returning.*

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

#### 1.2.1 Giải phẫu một hàm / Anatomy of a function

```js
function add(a, b) {      // 1
  const sum = a + b;      // 2
  return sum;             // 3
}                         // 4

const result = add(2, 3); // 5
console.log(result);      // 6  → 5
```

| Dòng | Giải thích / Explanation |
|---|---|
| 1 | `function` = từ khóa khai báo hàm. `add` = tên hàm (động từ, camelCase). `(a, b)` = danh sách **tham số**. `{` mở **thân hàm / function body**. |
| 2 | Biến `sum` chỉ sống bên trong hàm (*local variable*). |
| 3 | `return sum;` gửi giá trị `sum` về nơi gọi hàm, đồng thời **dừng hàm ngay**. |
| 4 | `}` đóng thân hàm. Đến đây hàm mới chỉ được *định nghĩa*, chưa chạy. |
| 5 | `add(2, 3)` **gọi hàm** với đối số `2`, `3` → `a = 2`, `b = 3` → kết quả `5` được gán vào `result`. |
| 6 | In `5`. |

#### 1.2.2 Các cách tạo hàm / Ways to create a function

```js
// (a) Function declaration — khai báo hàm
function square(x) {
  return x * x;
}

// (b) Function expression — gán hàm vào biến
const cube = function (x) {
  return x * x * x;
};

// (c) Arrow function — học kỹ ở phần 3
const double = (x) => x * 2;

console.log(square(3), cube(2), double(5)); // → 9 8 10
```

| Cách viết | Hoisting (gọi trước khi khai báo được không?) | Ghi chú |
|---|---|---|
| Declaration | ✅ Được — JS "kéo" cả hàm lên đầu (*hoisted*) | Hợp cho hàm tiện ích cấp file |
| Expression (`const f = function...`) | ❌ Không — lỗi `ReferenceError` (vùng TDZ của `const`) | Hàm là một giá trị như số, chuỗi |
| Arrow | ❌ Không — giống expression | Ngắn gọn, dùng nhiều làm callback |

```js
console.log(hello('Lan')); // → Xin chào Lan  (declaration được hoisted)
function hello(name) {
  return `Xin chào ${name}`;
}

console.log(bye('Lan'));   // ❌ ReferenceError: Cannot access 'bye' before initialization
const bye = (name) => `Tạm biệt ${name}`;
```

#### 1.2.3 Ví dụ 1 (đơn giản) — hàm không tham số, không return / Simple

```js
function printSeparator() {
  console.log('==========');
}

printSeparator();
const value = printSeparator();
console.log(value);
```

Kết quả / Output:
```
==========
==========
undefined
```

1. `printSeparator()` không có `return` → JS **tự trả `undefined`**. *A function without `return` returns `undefined`.*
2. Lần gọi thứ hai vẫn in dấu `=`, rồi `value` nhận `undefined`.

#### 1.2.4 Ví dụ 2 (trung bình) — nhiều tham số, return sớm / Early return

```js
function getGrade(score) {
  if (typeof score !== 'number' || score < 0 || score > 10) {
    return 'Điểm không hợp lệ'; // return sớm — dừng hàm tại đây
  }
  if (score >= 8) return 'Giỏi';
  if (score >= 6.5) return 'Khá';
  if (score >= 5) return 'Trung bình';
  return 'Yếu';
}

console.log(getGrade(9));    // → Giỏi
console.log(getGrade(7));    // → Khá
console.log(getGrade(4));    // → Yếu
console.log(getGrade('10')); // → Điểm không hợp lệ
```

1. Dòng `if (typeof score !== 'number' ...)`: kiểm tra đầu vào trước (*guard clause*).
2. Mỗi `return` vừa trả kết quả vừa **thoát hàm** → không cần `else` lồng nhau.
3. `'10'` là chuỗi, không phải số → rơi vào nhánh không hợp lệ.

#### 1.2.5 Ví dụ 3 (nâng cao) — hàm gọi hàm, trả về Object / Functions calling functions, returning objects

```js
function uniqueSuffix() {
  return Date.now(); // ví dụ: 1795812345678
}

function buildCompanyName(prefix) {
  return `${prefix}-${uniqueSuffix()}`;
}

function buildCustomer(prefix) {
  const company = buildCompanyName(prefix);
  return {
    company,                       // viết tắt của company: company
    website: `https://${company}.example.com`,
  };
}

console.log(buildCustomer('pw-course'));
// → { company: 'pw-course-1795812345678', website: 'https://pw-course-1795812345678.example.com' }
```

1. `uniqueSuffix()` trả về số mili-giây hiện tại → mỗi lần chạy khác nhau.
2. `buildCompanyName` **gọi** `uniqueSuffix()` và ghép chuỗi bằng template literal.
3. `buildCustomer` gọi `buildCompanyName`, rồi `return` một Object (đã học ở Bài 2).
4. Một hàm chỉ `return` được **một giá trị** → muốn trả nhiều thứ, gói chúng vào Object/Array.
   *To return several values, return an object or array.*

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Tình huống: nhiều test cần mở trang Customers của CRM https://crm.anhtester.com và tìm khách hàng.

❌ **Code chưa tốt / Bad** — copy-paste ở mọi test:

```ts
import { test, expect } from '@playwright/test';

test('tìm khách hàng A', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await page.goto('https://crm.anhtester.com/admin/clients');
  await page.getByPlaceholder('Search...').fill('pw-course-A');
  // ...
});

test('tìm khách hàng B', async ({ page }) => {
  // 6 dòng y hệt ở trên, chỉ đổi 'pw-course-B' ...
});
```

Vì sao chưa tốt / Why bad: lặp code (vi phạm DRY — *Don't Repeat Yourself*); đổi URL/label phải sửa nhiều chỗ;
test không nói rõ ý định; `!` che giấu trường hợp quên khai báo biến môi trường.

✅ **Code tốt / Good** — gói thành hàm, theo tinh thần Page Object Model (POM: mỗi trang có một "đối tượng" chứa thao tác của trang đó;
ở đây ta dùng hàm thường, sang [Bài 5](../bai-05-classes-pom/README.md) sẽ chuyển thành `class`):

```ts
// pages/crm-pages.ts
import { expect, type Page } from '@playwright/test';

const CRM_URL = 'https://crm.anhtester.com';

export async function loginToCrm(page: Page, email: string, password: string) {
  await page.goto(`${CRM_URL}/admin/authentication`);
  await page.getByLabel('Email Address').fill(email);
  await page.getByLabel('Password', { exact: true }).fill(password);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle(/Dashboard/);
}

export async function searchCustomer(page: Page, keyword: string) {
  await page.goto(`${CRM_URL}/admin/clients`);
  await page.getByPlaceholder('Search...').fill(keyword);
  return page.locator('table#clients tbody tr'); // trả về Locator để test tự assert
}
```

```ts
// tests/customers.spec.ts
import { test, expect } from '@playwright/test';
import { loginToCrm, searchCustomer } from '../pages/crm-pages';

test('tìm khách hàng không tồn tại thì bảng báo không có dữ liệu', async ({ page }) => {
  await loginToCrm(page, process.env.CRM_USER ?? '', process.env.CRM_PASSWORD ?? '');
  const rows = await searchCustomer(page, `khong-ton-tai-${Date.now()}`);
  await expect(rows).toHaveCount(1); // DataTables hiển thị 1 dòng "No entries found"/"No matching records found"
  await expect(rows.first()).toContainText(/No .*found/i);
});
```

| Dòng | Giải thích |
|---|---|
| `export async function loginToCrm(page, email, password)` | Hàm nhận `page` (tab trình duyệt) và dữ liệu đăng nhập qua **tham số** → không phụ thuộc biến toàn cục. |
| `{ exact: true }` | Chỉ khớp đúng label "Password", tránh khớp nhầm chữ khác chứa "Password". |
| `await expect(page).toHaveTitle(/Dashboard/)` | Hàm tự xác nhận đăng nhập thành công → test nào dùng cũng được bảo vệ. |
| `return page.locator(...)` | Hàm **trả về** Locator: hàm lo "làm", test lo "kiểm tra". |
| `` `khong-ton-tai-${Date.now()}` `` | Từ khóa tìm kiếm duy nhất → không đụng dữ liệu người khác trên site dùng chung. |

> ℹ️ Dòng "No entries found" là hành vi mặc định của DataTables trong Perfex CRM; hãy tự Inspect để chắc chắn nội dung chữ trên phiên bản bạn đang dùng.
> *Inspect the page yourself to confirm the empty-table text.* Ở phần 5 ta sẽ làm tốt hơn nữa: không truyền `?? ''` mà kiểm tra env rõ ràng.

### 1.4 Best Practices

**Lỗi thường gặp của người mới / Beginner mistakes**

| ❌ Sai / Wrong | ✅ Sửa / Fix | Vì sao / Why |
|---|---|---|
| `function sum(a,b){ console.log(a+b) }` rồi `const t = sum(1,2)` → `t` là `undefined` | `return a + b;` | `console.log` không trả giá trị. |
| `return` xuống dòng: `return`⏎`{ ok: true };` → trả `undefined` | Đặt `{` cùng dòng với `return` | JS tự chèn `;` sau `return` (*ASI*). |
| `onClick(handle())` khi muốn truyền hàm | `onClick(handle)` | Có `()` là **gọi ngay**, truyền kết quả chứ không phải hàm. |
| Gọi thiếu đối số: `add(2)` → `NaN` | Dùng tham số mặc định (phần 2) hoặc kiểm tra đầu vào | Tham số thiếu = `undefined`; `2 + undefined = NaN`. |
| Hàm 100 dòng làm mọi thứ | Tách thành nhiều hàm nhỏ, mỗi hàm một việc | Dễ đọc, dễ test, dễ tái sử dụng. |

**Senior để ý gì / What seniors watch for**
- **Một hàm — một nhiệm vụ** (*Single Responsibility*). Tên hàm là động từ rõ nghĩa: `buildCredentials`, `loginToCrm`, `isValidEmail` (hàm trả boolean bắt đầu bằng `is/has/can`).
- **Hàm thuần / pure function** (cùng input → cùng output, không đọc/sửa thứ bên ngoài) dễ test nhất. Đẩy phần "không thuần" (đọc `process.env`, `Date.now()`, thao tác UI) ra rìa.
- Không để hàm helper "nuốt" assertion một cách mập mờ: hoặc hàm tự assert điều kiện tiên quyết rõ ràng (như `toHaveTitle(/Dashboard/)`), hoặc trả về Locator để test assert.
- Tránh **magic string** rải rác: URL, label gom về một chỗ (hằng số `CRM_URL`).

**Tối ưu & dễ bảo trì / Optimization & maintainability**
- Hàm ngắn (thường < 20–30 dòng), ≤ 3 tham số vị trí; nhiều hơn → dùng Object làm tham số (phần 2).
- Đặt hàm dùng chung vào thư mục riêng (`pages/`, `utils/`) và `export` (học kỹ ở Bài 6).

---

## 2. Tham số mặc định, Object làm tham số và phạm vi biến / Default parameters, object parameters and scope

### 2.1 Kiến thức nền tảng / Foundations

**Tham số mặc định / Default parameter:** giá trị được dùng **khi người gọi không truyền** (hoặc truyền `undefined`).
*A default parameter is used when the argument is missing or `undefined`.*
☕ Giống gọi cà phê: không nói gì thì quán mặc định "ít đường".

**Object làm tham số / Object parameter (options object):** thay vì truyền 5 giá trị theo thứ tự, ta truyền **một Object có tên từng trường**.
*Pass one object with named fields instead of many positional arguments.*
📦 Giống điền phiếu gửi hàng: có ô "Người nhận", "Địa chỉ", "SĐT" — không sợ nhầm thứ tự.

**Phạm vi biến / Scope:** "vùng" mà một biến được nhìn thấy.
*Scope is the region of code where a variable is accessible.*
🏠 Giống đồ đạc trong nhà: đồ trong phòng ngủ (biến trong khối `{}`) người ngoài phòng khách không thấy; đồ ở phòng khách (biến bên ngoài) thì phòng ngủ vẫn với ra lấy được.

| Loại scope | Tạo bởi | `let`/`const` | `var` |
|---|---|---|---|
| Global scope | Cấp file/module | thấy mọi nơi trong file | thấy mọi nơi |
| Function scope | Thân hàm `function () {}` | chỉ trong hàm | chỉ trong hàm |
| Block scope | Bất kỳ `{ }`: `if`, `for`, `while`, khối trơn | **chỉ trong khối** | ❗ "lọt" ra ngoài khối (chỉ dừng ở biên hàm) |

**Trong Automation Testing giải quyết gì? / Why it matters in testing**
- Tham số mặc định: hàm `createCustomer()` mặc định tạo tên duy nhất; test nào cần thì truyền tên riêng.
- Object tham số: `loginToCrm(page, { email, password, rememberMe: true })` đọc là hiểu, thêm tuỳ chọn mới không phá code cũ.
- Scope: tránh biến dùng chung giữa các test (một test sửa biến → test khác hỏng ngẫu nhiên, nhất là khi chạy song song).

**Dễ nhầm / Easily confused**

| | `undefined` | `null` | `''`, `0`, `false` |
|---|---|---|---|
| Kích hoạt tham số mặc định `=`? | ✅ Có | ❌ Không | ❌ Không |
| Kích hoạt `\|\|` fallback? | ✅ | ✅ | ✅ (dễ gây bug!) |
| Kích hoạt `??` fallback? | ✅ | ✅ | ❌ |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

#### 2.2.1 Tham số mặc định / Default parameters

```js
function greet(name = 'bạn', greeting = 'Xin chào') { // 1
  return `${greeting}, ${name}!`;                     // 2
}

console.log(greet());                 // → Xin chào, bạn!
console.log(greet('Minh'));           // → Xin chào, Minh!
console.log(greet('Minh', 'Hello'));  // → Hello, Minh!
console.log(greet(undefined, 'Hi'));  // → Hi, bạn!
console.log(greet(null));             // → Xin chào, null!
console.log(greet(''));               // → Xin chào, !
```

1. `name = 'bạn'`: nếu đối số thứ nhất là `undefined` (không truyền) thì `name` = `'bạn'`.
2. Template literal ghép chuỗi.
- `greet(undefined, 'Hi')`: muốn "bỏ qua" tham số giữa phải truyền `undefined` — hơi xấu → lý do nên dùng Object tham số.
- `null` và `''` **không** kích hoạt mặc định.

Giá trị mặc định được **tính lúc gọi hàm** và có thể dùng tham số đứng trước / *defaults are evaluated at call time*:

```js
function makeEmail(user, domain = 'example.com', full = `${user}@${domain}`) {
  return full;
}
console.log(makeEmail('qa'));             // → qa@example.com
console.log(makeEmail('qa', 'test.vn'));  // → qa@test.vn

function stamp(at = Date.now()) { return at; }
console.log(stamp() === stamp());         // thường → false (mỗi lần gọi tính lại)
```

#### 2.2.2 Object làm tham số + destructuring / Object parameter with destructuring

```js
function createUser({ name, email, role = 'tester', active = true }) { // 1
  return { name, email, role, active };                                // 2
}

console.log(createUser({ email: 'a@example.com', name: 'An' }));
// → { name: 'An', email: 'a@example.com', role: 'tester', active: true }

console.log(createUser({ name: 'Bình', email: 'b@example.com', active: false }));
// → { name: 'Bình', email: 'b@example.com', role: 'tester', active: false }

createUser(); // ❌ TypeError: Cannot destructure property 'name' of 'undefined'
```

1. `{ name, email, role = 'tester', active = true }` = **destructuring** (bóc tách, đã gặp ở Bài 2) ngay tại vị trí tham số: lấy từng trường của Object truyền vào, trường thiếu dùng mặc định.
2. Trả về Object mới (viết tắt `name` = `name: name`).
- Thứ tự trường khi gọi **không quan trọng** (`email` trước `name` vẫn đúng).
- Gọi không truyền gì → lỗi, vì không thể bóc tách `undefined`. Sửa bằng `= {}`:

```js
function createUser({ name = 'Khách', email = '', role = 'tester' } = {}) {
  return { name, email, role };
}
console.log(createUser()); // → { name: 'Khách', email: '', role: 'tester' }
```

| Phần | Ý nghĩa |
|---|---|
| `{ ... }` bên trái | Mẫu bóc tách (*destructuring pattern*) |
| `name = 'Khách'` | Mặc định cho **từng trường** |
| `= {}` cuối cùng | Mặc định cho **cả Object** khi không truyền đối số |

**So sánh tham số vị trí vs Object / Positional vs object parameters**

| | Vị trí `f(a, b, c)` | Object `f({ a, b, c })` |
|---|---|---|
| Dễ đọc lời gọi | `login(page, 'x', 'y', true, false)` — `true` là gì? 🤔 | `login(page, { rememberMe: true })` ✅ |
| Bỏ qua tham số giữa | Phải truyền `undefined` | Chỉ cần không ghi |
| Thêm tuỳ chọn mới | Dễ phá lời gọi cũ | Không ảnh hưởng |
| Khi nào dùng | 1–2 tham số bắt buộc, nghĩa hiển nhiên | ≥ 3 tham số, hoặc có tham số tuỳ chọn/boolean |

> Bạn đã dùng Object tham số của Playwright rồi: `page.getByRole('button', { name: 'Login' })`, `page.getByLabel('Password', { exact: true })`.

#### 2.2.3 Phạm vi biến / Scope

**Ví dụ 1 (đơn giản) — block scope:**

```js
const site = 'CRM';           // global (cấp file)

if (true) {
  const page = 'Login';       // block scope: chỉ sống trong if
  console.log(site, page);    // → CRM Login  (trong khối thấy được biến bên ngoài)
}

console.log(site);            // → CRM
console.log(page);            // ❌ ReferenceError: page is not defined
```

**Ví dụ 2 (trung bình) — `var` lọt khỏi khối, `let` thì không / `var` leaks out of blocks:**

```js
for (var i = 0; i < 3; i++) {}
console.log(i); // → 3   (var lọt ra ngoài vòng for)

for (let j = 0; j < 3; j++) {}
console.log(j); // ❌ ReferenceError: j is not defined
```

Bẫy kinh điển với callback / *classic callback trap*:

```js
for (var k = 0; k < 3; k++) {
  setTimeout(() => console.log('var', k), 0);
}
for (let m = 0; m < 3; m++) {
  setTimeout(() => console.log('let', m), 0);
}
```

Kết quả / Output:
```
var 3
var 3
var 3
let 0
let 1
let 2
```

- `var k` chỉ có **một** biến chung cho cả vòng lặp; khi callback chạy, vòng lặp đã xong, `k = 3`.
- `let m` tạo **một biến mới cho mỗi vòng lặp** → mỗi callback nhớ đúng giá trị của nó.
- 👉 Luôn dùng `const` (mặc định) hoặc `let` (khi cần gán lại); **không dùng `var`**.

**Ví dụ 3 (nâng cao) — shadowing và closure / Shadowing and closure:**

```js
const env = 'production';

function runSuite() {
  const env = 'staging';                 // shadowing: che biến env bên ngoài
  let passed = 0;

  function recordPass() {                // hàm con nhớ biến passed của hàm cha (closure)
    passed++;
    return passed;
  }

  recordPass();
  recordPass();
  return `${env}: ${passed} passed`;
}

console.log(runSuite()); // → staging: 2 passed
console.log(env);        // → production (biến ngoài không bị đổi)
```

1. `const env` bên trong **che** (*shadow*) `env` bên ngoài — hợp lệ nhưng dễ gây nhầm, nên đặt tên khác.
2. `recordPass` được định nghĩa bên trong `runSuite` nên "nhìn thấy" và sửa được `passed` — đó là **closure**: *a function remembers the variables of the scope where it was created.*
3. Bên ngoài `runSuite` không ai đụng được `passed` → dữ liệu được đóng gói an toàn.

Quy tắc tra cứu biến / *scope chain*: JS tìm biến ở khối hiện tại → khối bao ngoài → ... → global. Tìm từ **trong ra ngoài**, không bao giờ từ ngoài vào trong.

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Tình huống: tạo khách hàng (Customer) trên CRM với dữ liệu duy nhất, chỉ một số test cần ghi đè vài trường.

❌ **Code chưa tốt / Bad** — tham số vị trí + biến dùng chung ngoài test:

```ts
import { test, type Page } from '@playwright/test';

let companyName = 'pw-course-company'; // ❌ biến chung, mọi test sửa qua lại

async function createCustomer(page: Page, company: string, vat: string, phone: string,
                              website: string, city: string) {
  // ...
}

test('tạo khách hàng', async ({ page }) => {
  companyName = companyName + '-1';
  await createCustomer(page, companyName, '', '0901234567', '', 'Hà Nội'); // '' là gì? thứ tự?
});
```

Vấn đề: 6 tham số vị trí khó nhớ thứ tự; biến `companyName` cấp file bị nhiều test sửa → khi chạy song song/chạy lại sẽ trùng tên, kết quả phụ thuộc thứ tự test.

✅ **Code tốt / Good** — Object tham số + mặc định + biến nằm trong test:

```ts
// pages/customer-page.ts
import { expect, type Page } from '@playwright/test';

type CustomerInput = { company?: string; phone?: string; city?: string; website?: string };

export function uniqueCompanyName(prefix = 'pw-course') {
  return `${prefix}-${Date.now()}`;
}

export async function createCustomer(
  page: Page,
  { company = uniqueCompanyName(), phone = '', city = '', website = '' }: CustomerInput = {},
) {
  await page.goto('https://crm.anhtester.com/admin/clients/client');
  await page.getByLabel('Company').fill(company);
  if (phone) await page.getByLabel('Phone').fill(phone);
  if (city) await page.getByLabel('City').fill(city);
  if (website) await page.getByLabel('Website').fill(website);
  await page.getByRole('button', { name: 'Save' }).first().click();
  await expect(page.getByText(/added successfully/i)).toBeVisible(); // kiểm tra chữ thông báo thật trên site
  return company; // trả tên để test dùng tiếp (tìm, dọn dẹp...)
}
```

```ts
// tests/customer.spec.ts
import { test, expect } from '@playwright/test';
import { createCustomer } from '../pages/customer-page';
// giả sử đã đăng nhập sẵn (storage state — Bài 11) hoặc gọi loginToCrm ở beforeEach

test('tạo khách hàng với tên mặc định duy nhất', async ({ page }) => {
  const company = await createCustomer(page);                 // dùng toàn bộ mặc định
  await expect(page.getByLabel('Company')).toHaveValue(company);
  // dọn dẹp: xoá khách hàng `company` sau khi test xong (bài sau)
});

test('tạo khách hàng ở Hà Nội', async ({ page }) => {
  const company = await createCustomer(page, { city: 'Hà Nội' }); // chỉ ghi đè city
  await expect(page.getByLabel('City')).toHaveValue('Hà Nội');
  await expect(page.getByLabel('Company')).toHaveValue(company);
});
```

| Điểm | Giải thích |
|---|---|
| `type CustomerInput = {...?}` | Mô tả hình dạng Object tham số; `?` = trường tuỳ chọn (TypeScript, Bài 7). |
| `company = uniqueCompanyName()` | Mặc định **tính lúc gọi** → mỗi lần gọi một tên mới. |
| `= {}` | Cho phép gọi `createCustomer(page)` không cần Object. |
| `if (phone) ...` | Chỉ điền trường được truyền. |
| `.first()` | Form Perfex có thể có nhiều nút "Save" (ví dụ nút "Save and create contact"/nút ở thanh dưới); hãy Inspect và chọn nút đúng trên phiên bản của bạn. |
| `const company = ...` trong test | Biến **thuộc scope của test** → mỗi test độc lập, an toàn khi chạy song song. |

> ⚠️ Chữ thông báo sau khi lưu ("... added successfully") và số lượng nút "Save" cần tự Inspect trên site trước khi dựa vào.
> *Verify the toast text and Save buttons on the live site.*

### 2.4 Best Practices

**Lỗi thường gặp / Beginner mistakes**

```js
// ❌ 1. Dùng || làm mặc định → nuốt mất giá trị hợp lệ 0 / '' / false
function setTimeoutMs(ms) { return ms || 5000; }
setTimeoutMs(0); // → 5000 (muốn 0!)
// ✅ dùng tham số mặc định hoặc ??
function setTimeoutMs2(ms = 5000) { return ms; }
setTimeoutMs2(0); // → 0

// ❌ 2. Quên "= {}" cho Object tham số
function login({ remember = false }) {}
login(); // TypeError
// ✅
function login2({ remember = false } = {}) {}

// ❌ 3. Sửa trực tiếp Object được truyền vào (mutation) — người gọi bị ảnh hưởng bất ngờ
function addRole(user) { user.role = 'admin'; return user; }
// ✅ tạo Object mới
function addRole2(user) { return { ...user, role: 'admin' }; }

// ❌ 4. Mặc định là Object/Array dùng chung từ bên ngoài
const DEFAULT_TAGS = [];
function tag(list = DEFAULT_TAGS) { list.push('x'); return list; } // mọi lần gọi đẩy vào cùng 1 mảng!
// ✅ tạo mới trong mặc định
function tag2(list = []) { return [...list, 'x']; }
```

**Senior để ý gì / What seniors watch for**
- Tham số boolean vị trí (`login(page, true)`) là "mùi code" (*code smell*) → dùng `{ rememberMe: true }`.
- Không khai báo biến trạng thái ở cấp file trong file test (`let user;` rồi `beforeAll` gán) trừ khi thật cần; ưu tiên tạo trong test hoặc dùng fixture (Bài 10).
- Đặt tên tránh shadowing gây nhầm (`page` bên trong vs `page` fixture).
- Hàm không âm thầm thay đổi tham số đầu vào (*no hidden mutation*).

**Tối ưu & dễ bảo trì / Maintainability**
- Gom mặc định về một chỗ (trong chữ ký hàm) thay vì rải `if (!x) x = ...` trong thân hàm.
- Object tham số + TypeScript type = tài liệu sống: IDE gợi ý trường nào có, trường nào bắt buộc.

---

## 3. Arrow function — cách viết hàm ngắn gọn / Arrow functions

### 3.1 Kiến thức nền tảng / Foundations

**Arrow function (hàm mũi tên)** là cú pháp viết hàm ngắn gọn bằng ký hiệu `=>`, ra đời từ ES2015 (ES6).
*An arrow function is a compact function syntax using `=>`.*

✍️ Ví dụ đời thường: giống viết tắt khi ghi chép — "không" → "ko". Ý nghĩa gần như giữ nguyên, chỉ ngắn hơn. Nhưng có vài khác biệt "ngữ pháp" cần biết.

**Vì sao Playwright dùng arrow function khắp nơi?** Vì test framework hoạt động bằng cách **bạn đưa hàm cho nó gọi** (callback, phần 4): `test('...', async ({ page }) => {...})`, `locator.filter(...)`, `array.map(x => ...)`. Arrow function giúp những hàm "dùng một lần" này ngắn và dễ đọc.

**Khác biệt so với `function` thường / Differences from regular functions**

| Đặc điểm | `function` thường | Arrow `=>` |
|---|---|---|
| Cú pháp | dài hơn | ngắn, có thể bỏ `{}` và `return` |
| Hoisting | declaration được hoisted | không (là giá trị gán cho `const`) |
| `this` | phụ thuộc cách gọi | **không có `this` riêng**, lấy `this` của nơi bao ngoài |
| `arguments` | có | không có (dùng rest `...args`) |
| Dùng với `new` (constructor) | được | ❌ không |
| Dùng làm method trong Object/class cần `this` | ✅ | ⚠️ cẩn thận |
| Dùng làm callback ngắn | được nhưng dài | ✅ lý tưởng |

> `this` sẽ học kỹ ở Bài 5 (class). Lúc này chỉ cần nhớ: **callback → arrow; method của object cần `this` → method thường.**

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

#### 3.2.1 Từ function sang arrow, từng bước / From function to arrow, step by step

```js
// Bước 0: function expression
const toUpper0 = function (text) {
  return text.toUpperCase();
};

// Bước 1: bỏ chữ function, thêm => sau ngoặc tham số
const toUpper1 = (text) => {
  return text.toUpperCase();
};

// Bước 2: thân hàm chỉ có 1 biểu thức → bỏ {} và return (implicit return)
const toUpper2 = (text) => text.toUpperCase();

// Bước 3: đúng 1 tham số → có thể bỏ ngoặc (Prettier mặc định vẫn giữ ngoặc)
const toUpper3 = text => text.toUpperCase();

console.log(toUpper3('login')); // → LOGIN
```

| Dạng | Cú pháp | Ghi chú |
|---|---|---|
| Không tham số | `() => 42` | Bắt buộc có `()` |
| Một tham số | `x => x * 2` hoặc `(x) => x * 2` | |
| Nhiều tham số | `(a, b) => a + b` | Bắt buộc có `()` |
| Thân nhiều lệnh | `(a) => { const b = a * 2; return b; }` | Có `{}` thì **phải** viết `return` |
| Trả về Object | `() => ({ ok: true })` | Bọc Object trong `()` |
| Tham số mặc định / destructuring | `({ name = 'An' } = {}) => name` | Giống function thường |
| Async | `async () => { await ... }` | Dùng trong Playwright |

#### 3.2.2 Ví dụ 1 (đơn giản) / Simple

```js
const add = (a, b) => a + b;
const isEven = (n) => n % 2 === 0;
const now = () => new Date().getFullYear();

console.log(add(2, 3));   // → 5
console.log(isEven(4));   // → true
console.log(now());       // → 2026 (năm hiện tại)
```

#### 3.2.3 Ví dụ 2 (trung bình) — trả về Object và bẫy dấu ngoặc / Returning objects

```js
const makeUserWrong = (name) => { name: name };   // ❌ {} bị hiểu là thân hàm, "name:" là label
const makeUserRight = (name) => ({ name });       // ✅ bọc trong ()

console.log(makeUserWrong('An'));  // → undefined
console.log(makeUserRight('An'));  // → { name: 'An' }

const sumWrong = (a, b) => { a + b };             // ❌ có {} mà quên return
const sumRight = (a, b) => { return a + b; };
console.log(sumWrong(1, 2), sumRight(1, 2));      // → undefined 3
```

1. Khi thấy `=> {`, JS hiểu đó là **thân hàm**, không phải Object.
2. `({ name })` — ngoặc tròn báo "đây là biểu thức Object".
3. Có `{}` → không còn *implicit return* → phải viết `return`.

#### 3.2.4 Ví dụ 3 (nâng cao) — arrow với mảng dữ liệu test / Arrows with test data arrays

```js
const users = [
  { email: 'my.account@example.com', role: 'admin', active: true },
  { email: 'sale@example.com',  role: 'sale',  active: false },
  { email: 'qa@example.com',    role: 'qa',    active: true },
];

const activeEmails = users
  .filter((u) => u.active)                       // 1
  .map((u) => u.email.toUpperCase());            // 2

const byRole = users.reduce((acc, u) => ({ ...acc, [u.role]: u.email }), {}); // 3

console.log(activeEmails); // → [ 'MY.ACCOUNT@EXAMPLE.COM', 'QA@EXAMPLE.COM' ]
console.log(byRole);       // → { admin: 'my.account@example.com', sale: 'sale@example.com', qa: 'qa@example.com' }
```

1. `filter` gọi arrow cho từng phần tử; giữ phần tử khi arrow trả `true`.
2. `map` biến mỗi phần tử thành giá trị mới.
3. `reduce` gộp mảng thành một Object: `acc` là kết quả tích luỹ, `[u.role]` là *computed key*, `({ ... })` trả Object nhờ ngoặc tròn.

#### 3.2.5 Arrow và `this` (xem trước) / Arrow and `this` (preview)

```js
const loginPage = {
  url: '/admin/authentication',
  openRegular() { return `open ${this.url}`; },   // method thường: this = loginPage
  openArrow: () => `open ${this?.url}`,           // arrow: không có this riêng
};

console.log(loginPage.openRegular()); // → open /admin/authentication
console.log(loginPage.openArrow());   // → open undefined  (this không phải loginPage)
```

> Kết luận: **không dùng arrow làm method cần `this`**. Trong class (Bài 5) bạn sẽ viết method thường như `async login() { ... }`.

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Arrow function xuất hiện ở ba chỗ chính trong Playwright:

```ts
import { test, expect } from '@playwright/test';

// (1) Thân test và hook
test.beforeEach(async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
});

test('menu bên trái có đủ mục chính', async ({ page }) => {
  // ... đăng nhập (xem phần 5) ...
  const menuLinks = page.locator('#side-menu > li > a');

  // (2) Xử lý mảng kết quả: allInnerTexts() trả string[]
  const labels = (await menuLinks.allInnerTexts()).map((t) => t.trim()).filter((t) => t.length > 0);
  expect(labels).toEqual(expect.arrayContaining(['Dashboard', 'Customers', 'Leads']));

  // (3) Lắng nghe sự kiện
  page.on('console', (msg) => {
    if (msg.type() === 'error') console.log('Browser error:', msg.text());
  });
});
```

| Chỗ | Arrow làm gì |
|---|---|
| `async ({ page }) => {...}` | Thân test — Playwright gọi hàm này, đưa vào `page`. |
| `.map((t) => t.trim())` | Callback mảng: làm sạch khoảng trắng của từng chữ menu. |
| `page.on('console', (msg) => ...)` | Callback sự kiện: chạy mỗi khi trình duyệt in log. |

❌ **Code chưa tốt / Bad** — arrow "một dòng" nhồi quá nhiều, và arrow làm method cần `this`:

```ts
const loginPage = {
  page: null as any,
  // ❌ arrow không có this → this.page là undefined → lỗi khi chạy
  login: async (email: string, pw: string) => { await this.page.getByLabel('Email Address').fill(email); },
};

// ❌ khó đọc, khó debug
const ok = (u: any) => u && u.email && /@/.test(u.email) && u.password && u.password.length >= 6 ? true : false;
```

✅ **Code tốt / Good** — arrow cho callback ngắn; hàm có tên cho logic; method thường khi cần `this`:

```ts
import type { Page } from '@playwright/test';

const hasValidEmail = (email: string) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
const hasValidPassword = (password: string) => password.length >= 6;

export const isValidCredential = ({ email, password }: { email: string; password: string }) =>
  hasValidEmail(email) && hasValidPassword(password);

// POM dạng object: method thường, không dùng arrow
export function createLoginPage(page: Page) {
  return {
    async open() {
      await page.goto('https://crm.anhtester.com/admin/authentication');
    },
    async login(email: string, password: string) {
      await page.getByLabel('Email Address').fill(email);
      await page.getByLabel('Password', { exact: true }).fill(password);
      await page.getByRole('button', { name: 'Login' }).click();
    },
  };
}
```

Vì sao tốt: mỗi arrow nhỏ có tên tự giải thích; `createLoginPage` dùng **closure** giữ `page` (không cần `this`); khi debug, stack trace có tên hàm rõ ràng.

### 3.4 Best Practices

**Lỗi thường gặp / Beginner mistakes**

| ❌ Sai | ✅ Sửa |
|---|---|
| `() => { ok: true }` → `undefined` | `() => ({ ok: true })` |
| `(a, b) => { a + b }` → `undefined` | `(a, b) => a + b` hoặc thêm `return` |
| Arrow làm method dùng `this` | Method thường `login() {}` |
| `arr.map(x => { console.log(x) })` rồi dùng kết quả | `map` cần **return**; nếu chỉ muốn lặp dùng `forEach`/`for...of` |
| Chuỗi `.filter().map().reduce()` 1 dòng 200 ký tự | Xuống dòng mỗi bước; tách hàm có tên |

**Senior để ý gì / What seniors watch for**
- **Đặt tên cho logic quan trọng**: `const isActive = (u) => u.active;` rồi `users.filter(isActive)` — đọc như câu tiếng Anh.
- Nhất quán style (Prettier giữ ngoặc tham số `(x) => ...`); một codebase không trộn lẫn tuỳ hứng.
- Biết khi nào **không** dùng arrow: method cần `this`, hàm cần hoisting ở cuối file, hàm tiện ích cấp file muốn stack trace rõ (vẫn có tên nếu gán vào `const`).

**Tối ưu & dễ bảo trì**
- Arrow ngắn ≤ 1–2 dòng là đẹp nhất; dài hơn → tách thành hàm có tên.
- Tránh tạo arrow mới trong vòng lặp nóng khi có thể dùng lại hàm đã đặt tên (đọc dễ hơn, hiệu năng không đáng kể nhưng sạch hơn).

---

## 4. Callback và cách đọc một test Playwright / Callbacks and reading a Playwright test

### 4.1 Kiến thức nền tảng / Foundations

**Callback** là một hàm được **truyền vào hàm khác làm đối số**, để hàm kia **gọi lại sau** (khi đến lúc thích hợp).
*A callback is a function passed as an argument to another function, which calls it back later.*

📞 Ví dụ đời thường: bạn gửi xe ở bãi và để lại số điện thoại: "Khi nào xe rửa xong thì **gọi lại** cho tôi". Bạn không đứng chờ; bãi xe quyết định *khi nào* gọi. Số điện thoại = callback.

Trong JavaScript, **hàm là giá trị** (*first-class function*): có thể gán vào biến, truyền vào hàm khác, trả về từ hàm. Đó là nền tảng của callback.

**Vì sao quan trọng với Playwright? / Why it matters**
Playwright Test **là một bộ "đăng ký callback"**:
- `test(tên, callback)` — "Đây là các bước của test; *khi nào bạn chạy test này* thì gọi hàm này."
- `test.describe(tên, callback)` — "Gom các test bên trong hàm này thành một nhóm."
- `test.beforeEach(callback)` — "Trước mỗi test, gọi hàm này."
- `page.on('dialog', callback)` — "Khi có hộp thoại, gọi hàm này."

Bạn không tự gọi các hàm đó — **Playwright gọi chúng**, và đưa cho bạn những thứ cần dùng (`page`, `request`, `browserName`...). Hiểu callback = hiểu cấu trúc mọi file test.

**Dễ nhầm / Easily confused**

| | Truyền hàm (callback) | Gọi hàm rồi truyền kết quả |
|---|---|---|
| Viết | `setTimeout(sayHi, 1000)` | `setTimeout(sayHi(), 1000)` ❌ |
| Khi nào chạy | Sau 1 giây, do `setTimeout` gọi | **Ngay lập tức**, `setTimeout` nhận `undefined` |

| Loại callback | Ví dụ | Đặc điểm |
|---|---|---|
| Đồng bộ / *synchronous* | `[1,2].map(x => x * 2)` | Chạy ngay, xong mới qua dòng tiếp |
| Bất đồng bộ / *asynchronous* | `setTimeout(cb, 1000)`, `page.on('dialog', cb)` | Chạy sau, khi sự kiện xảy ra |
| Do framework gọi | `test('...', async ({ page }) => {})` | Runner quyết định thời điểm, truyền fixture vào |

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

#### 4.2.1 Ví dụ 1 (đơn giản) — tự viết hàm nhận callback / Writing a function that takes a callback

```js
function repeat(times, action) {   // action là callback
  for (let i = 1; i <= times; i++) {
    action(i);                     // "gọi lại" callback, truyền i vào
  }
}

repeat(3, (n) => console.log(`Lần chạy thứ ${n}`));
```

Kết quả:
```
Lần chạy thứ 1
Lần chạy thứ 2
Lần chạy thứ 3
```

1. `repeat` không biết sẽ làm gì — nó chỉ biết **làm bao nhiêu lần**. Việc "làm gì" do người gọi quyết định qua callback.
2. `action(i)` — gọi callback và **truyền dữ liệu cho nó** (giống Playwright truyền `page` cho test).

#### 4.2.2 Ví dụ 2 (trung bình) — mô phỏng `test()` của Playwright / A mini `test()` runner

Để thấy "bên trong" Playwright làm gì, ta tự viết một runner siêu nhỏ:

```js
const registeredTests = [];

function test(title, body) {                 // 1. test() chỉ ĐĂNG KÝ, chưa chạy
  registeredTests.push({ title, body });
}

function runAll() {
  for (const { title, body } of registeredTests) {
    const fixtures = { page: `<page cho "${title}">`, browserName: 'chromium' }; // 2
    try {
      body(fixtures);                        // 3. runner GỌI LẠI callback, truyền fixtures
      console.log(`✓ ${title}`);
    } catch (err) {
      console.log(`✘ ${title} — ${err.message}`);
    }
  }
}

test('mở trang login', ({ page }) => {       // 4. destructuring lấy page từ fixtures
  console.log('  dùng', page);
});

test('test hỏng', () => {
  throw new Error('Không thấy nút Login');
});

console.log('Đã đăng ký', registeredTests.length, 'test');
runAll();
```

Kết quả:
```
Đã đăng ký 2 test
  dùng <page cho "mở trang login">
✓ mở trang login
✘ test hỏng — Không thấy nút Login
```

1. Gọi `test(...)` chỉ **lưu callback lại** → vì vậy dòng "Đã đăng ký 2 test" in ra **trước**.
2. Runner chuẩn bị "fixtures" — một Object chứa các thứ test cần.
3. `body(fixtures)` — đây chính là "call back".
4. `({ page })` — callback bóc tách đúng trường `page` mà nó cần.

> Playwright thật phức tạp hơn nhiều (chạy song song, async, mỗi test một `page` mới...), nhưng **ý tưởng cốt lõi y như vậy**.

#### 4.2.3 Ví dụ 3 (nâng cao) — callback bất đồng bộ và lỗi `forEach` + `async` / Async callbacks

```js
const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function fillField(name) {
  await wait(10);
  console.log('filled', name);
}

async function bad() {
  ['email', 'password'].forEach(async (f) => { await fillField(f); }); // ❌ forEach không đợi
  console.log('bad: click Login');
}

async function good() {
  for (const f of ['email', 'password']) { await fillField(f); }     // ✅ for...of đợi từng bước
  console.log('good: click Login');
}

await bad();   // (trong file .mjs hỗ trợ top-level await)
await wait(50);
await good();
```

Kết quả:
```
bad: click Login
filled email
filled password
filled email
filled password
good: click Login
```

1. `forEach` gọi callback async nhưng **không đợi** Promise của nó → "click Login" chạy **trước** khi điền xong. Trong Playwright đây là nguồn lỗi "test lúc pass lúc fail" (*flaky*).
2. `for...of` + `await` chạy tuần tự, đúng thứ tự.
3. Nếu muốn chạy song song có kiểm soát: `await Promise.all(items.map(async (x) => ...))` (Bài 6).

### 4.3 Mổ xẻ một test Playwright từng dòng / Dissecting a Playwright test line by line

```ts
import { test, expect } from '@playwright/test';                                  // 1

test.describe('CRM - Đăng nhập / Login', () => {                                  // 2
  test.beforeEach(async ({ page }) => {                                           // 3
    await page.goto('https://crm.anhtester.com/admin/authentication');            // 4
  });                                                                             // 5

  test('hiển thị form đăng nhập', async ({ page }) => {                           // 6
    await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();     // 7
    await expect(page.getByLabel('Email Address')).toBeEditable();                // 8
    await expect(page.getByRole('link', { name: 'Forgot Password?' })).toBeVisible(); // 9
  });                                                                             // 10

  test('báo lỗi khi bỏ trống email', async ({ page }, testInfo) => {              // 11
    await page.getByRole('button', { name: 'Login' }).click();                    // 12
    await expect(page).toHaveURL(/authentication/);                               // 13
    console.log(`Đang chạy: ${testInfo.title}`);                                  // 14
  });                                                                             // 15
});                                                                               // 16
```

| Dòng | Đọc như thế nào / How to read it | Khái niệm JS |
|---|---|---|
| 1 | Lấy hai **hàm** `test` và `expect` từ thư viện. | import (Bài 6), destructuring |
| 2 | **Gọi hàm** `test.describe` với 2 đối số: chuỗi tên nhóm và một **arrow function** `() => { ... }`. Callback này **không async**, không nhận tham số; Playwright gọi nó ngay khi nạp file để "thu thập" các test bên trong. | callback đồng bộ |
| 3 | Gọi `test.beforeEach` với một callback **async**. Tham số `{ page }` là **destructuring**: Playwright truyền vào Object fixtures `{ page, context, browser, request, ... }`, ta chỉ lấy `page`. | async arrow + destructuring tham số |
| 4 | `await` = đợi điều hướng xong. `page.goto` là **method** của object `page`. | gọi method, await |
| 5 | `});` — `}` đóng thân arrow, `)` đóng lời gọi `beforeEach(`, `;` kết thúc câu lệnh. | đếm ngoặc |
| 6 | Gọi `test(tên, callback)`. Playwright lưu callback, **sau đó** mới chạy, mỗi lần với một `page` mới tinh (tab riêng). | callback do framework gọi |
| 7 | Đọc **từ trong ra ngoài**: `page.getByRole('heading', { name: 'Login' })` tạo **Locator** (chỉ là "cách tìm", chưa tìm). `{ name: 'Login' }` là **Object tham số**. `expect(locator)` bọc lại, `.toBeVisible()` là assertion tự chờ (*web-first*) → trả Promise → cần `await`. | chuỗi gọi hàm, Object tham số |
| 8 | Tương tự: ô có label "Email Address" phải nhập được. | |
| 9 | Link "Forgot Password?" hiển thị. | |
| 10 | Đóng callback của test. | |
| 11 | Callback nhận **hai tham số**: Object fixtures (lấy `page`) và `testInfo` (thông tin về test đang chạy: tên, retry, thư mục output...). | nhiều tham số |
| 12 | Bấm "Login" khi chưa nhập gì. | |
| 13 | `expect(page).toHaveURL(...)` — vẫn ở trang authentication (đăng nhập không thành công). Regex `/authentication/` khớp một phần URL. | regex |
| 14 | Template literal dùng `testInfo.title`. | |
| 16 | `});` đóng callback của `describe` và lời gọi `describe(`. | |

**Cấu trúc "hàm lồng hàm" nhìn dưới dạng cây / Nested callbacks as a tree:**

```
test.describe('CRM - Login', () => {         ← callback cấp 1 (đồng bộ)
│
├── test.beforeEach(async ({ page }) => {    ← callback cấp 2 (async), nhận fixtures
│       page.goto(...)
│   })
│
├── test('hiển thị form', async ({ page }) => {   ← callback cấp 2
│       expect(...).toBeVisible()
│   })
│
└── test('bỏ trống email', async ({ page }, testInfo) => { ← callback cấp 2, 2 tham số
        ...
    })
})
```

**Thứ tự thực thi thật sự / Real execution order** (cho 2 test trên):

1. Nạp file → gọi callback của `describe` → **đăng ký** `beforeEach` và 2 test (chưa chạy gì trên trình duyệt).
2. Test 1: tạo `page` mới → gọi callback `beforeEach` → gọi callback test 1 → đóng `page`.
3. Test 2: tạo `page` mới → gọi callback `beforeEach` → gọi callback test 2 → đóng `page`.

> 💡 Mẹo đọc ngoặc: mỗi `(` của lời gọi `test(` sẽ đóng bằng `)` **sau** dấu `}` của callback → vì vậy luôn thấy `});`.

**Các callback khác hay gặp trong Playwright / Other common callbacks**

```ts
import { test, expect } from '@playwright/test';

test('callback trong sự kiện, filter và step', async ({ page }) => {
  // Callback sự kiện dialog — CRM không có alert gốc phù hợp, nên dùng setContent (HTML nhỏ tự tạo)
  await page.setContent(`<button onclick="confirm('Xoá khách hàng?')">Delete</button>`);
  page.once('dialog', async (dialog) => {          // gọi 1 lần khi dialog xuất hiện
    expect(dialog.message()).toBe('Xoá khách hàng?');
    await dialog.accept();
  });
  await page.getByRole('button', { name: 'Delete' }).click();

  // test.step nhận callback; trả về giá trị callback return
  const total = await test.step('tính tổng', async () => {
    return [1, 2, 3].reduce((sum, n) => sum + n, 0);
  });
  expect(total).toBe(6);
});
```

### 4.4 Best Practices

**Lỗi thường gặp / Beginner mistakes**

```ts
// ❌ 1. Quên async ở callback mà lại dùng await → lỗi cú pháp
test('x', ({ page }) => { await page.goto('/'); });
// ✅
test('x', async ({ page }) => { await page.goto('/'); });

// ❌ 2. Không destructuring: nhận cả Object rồi dùng như page
test('x', async (page) => { await page.goto('/'); });
// → Playwright báo lỗi: "First argument must use the object destructuring pattern" (TypeScript cũng báo lỗi kiểu)
// ✅
test('x', async ({ page }) => { await page.goto('/'); });

// ❌ 3. Quên await → test kết thúc trước khi click/assert xong
test('x', async ({ page }) => { page.getByRole('button', { name: 'Login' }).click(); });
// ✅ (bật rule ESLint @typescript-eslint/no-floating-promises để bắt lỗi này)
test('x', async ({ page }) => { await page.getByRole('button', { name: 'Login' }).click(); });

// ❌ 4. forEach + async trong test
['a', 'b'].forEach(async (k) => { await page.getByLabel('Search').fill(k); });
// ✅
for (const k of ['a', 'b']) { await page.getByLabel('Search').fill(k); }

// ❌ 5. Đăng ký page.on SAU hành động gây ra sự kiện → bỏ lỡ dialog
// ✅ Đăng ký listener TRƯỚC khi click (như ví dụ 4.3)
```

**Senior để ý gì / What seniors watch for**
- **Callback hell** (lồng 4–5 tầng) → tách hàm có tên, dùng `async/await`, `test.step` để chia bước.
- Biết rõ **ai gọi callback và truyền gì vào** (đọc type gợi ý trong IDE: hover `test` thấy `(args: Fixtures, testInfo: TestInfo) => Promise<void>`).
- `describe` callback **không nên async** và không nên chứa thao tác thật (chỉ đăng ký test/hook).
- Listener `page.on(...)` sống suốt vòng đời page → dùng `page.once` hoặc `page.off` khi chỉ cần một lần.

**Tối ưu & dễ bảo trì**
- Mỗi test callback nên đọc như kịch bản: *Arrange → Act → Assert*; chi tiết thao tác đưa vào hàm/Page Object.
- Dùng `test.step('tên bước', async () => {...})` để report rõ ràng.

---

## 5. Thực hành: gói bước chuẩn bị data đăng nhập CRM thành các hàm nhỏ / Hands-on: CRM login data helpers

### 5.1 Kiến thức nền tảng / Foundations

Trước khi đăng nhập CRM, test cần **dữ liệu đăng nhập** (*credentials*). Có 3 việc:
1. **Lấy** dữ liệu từ biến môi trường `process.env` (đọc từ file `.env`, không viết thẳng vào code).
2. **Kiểm tra** (*validate*) dữ liệu: có tồn tại không, email đúng định dạng không.
3. **Đóng gói** thành một Object credentials `{ email, password, rememberMe }` để truyền cho bước đăng nhập.

🎒 Ví dụ đời thường: trước khi đi thi, bạn (1) lấy CCCD và thẻ dự thi từ ngăn kéo, (2) kiểm tra còn hạn, đúng tên, (3) bỏ vào một túi hồ sơ. Đến cổng trường chỉ việc đưa túi. Nếu thiếu giấy tờ, bạn muốn phát hiện **ở nhà** chứ không phải **ở cổng trường**.

Trong automation cũng vậy: **thiếu `CRM_USER` thì phải báo lỗi rõ ràng ngay**, chứ không phải 30 giây sau test fail với lỗi mơ hồ "Timeout waiting for Dashboard". *Fail fast with a clear message.*

**`process.env` là gì?** Một Object chứa các biến môi trường của tiến trình Node. Mọi giá trị đều là **chuỗi** hoặc `undefined`.
*`process.env` is an object of environment variables; every value is a string or `undefined`.*

```
# .env (KHÔNG commit — đã có trong .gitignore)
CRM_USER=<email tài khoản demo>
CRM_PASSWORD=<mật khẩu>
```

| Cách làm | Vấn đề |
|---|---|
| Viết thẳng email/mật khẩu vào test | Lộ bí mật khi push GitHub; đổi môi trường phải sửa code |
| `process.env.CRM_USER!` | Dấu `!` chỉ "bảo TypeScript im lặng"; lúc chạy vẫn là `undefined` → điền chữ "undefined"/lỗi khó hiểu |
| `process.env.CRM_USER ?? ''` | Điền chuỗi rỗng → test fail ở bước sau, sai chỗ |
| ✅ Hàm `requireEnv('CRM_USER')` | Ném lỗi rõ ràng ngay: *"Thiếu biến môi trường CRM_USER"* |

### 5.2 Xây dựng từng hàm / Building each function

Ta viết file `utils/crm-credentials.ts` gồm các hàm nhỏ, mỗi hàm một việc:

```ts
// utils/crm-credentials.ts

export type CrmCredentials = {
  email: string;
  password: string;
  rememberMe: boolean;
};

// (1) Đọc biến môi trường bắt buộc / Read a required env var
export function requireEnv(name: string, env: NodeJS.ProcessEnv = process.env): string {
  const value = env[name]?.trim();
  if (!value) {
    throw new Error(`Thiếu biến môi trường ${name}. Hãy khai báo trong file .env / Missing env var ${name}`);
  }
  return value;
}

// (2) Kiểm tra định dạng / Validators (pure functions)
export const isValidEmail = (email: string) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
export const isValidPassword = (password: string, minLength = 6) => password.length >= minLength;

// (3) Gom lỗi validate thành danh sách / Collect validation errors
export function validateCredentials({ email, password }: Pick<CrmCredentials, 'email' | 'password'>): string[] {
  const errors: string[] = [];
  if (!isValidEmail(email)) errors.push('email không đúng định dạng / invalid email format');
  if (!isValidPassword(password)) errors.push('password quá ngắn / password too short');
  return errors;
}

// (4) Tạo object credentials / Build the credentials object
export function buildCrmCredentials({
  email = requireEnv('CRM_USER'),
  password = requireEnv('CRM_PASSWORD'),
  rememberMe = false,
}: Partial<CrmCredentials> = {}): CrmCredentials {
  const errors = validateCredentials({ email, password });
  if (errors.length > 0) {
    throw new Error(`Credentials không hợp lệ: ${errors.join('; ')}`); // KHÔNG in password ra log
  }
  return { email, password, rememberMe };
}

// (5) Tạo bộ credentials sai cho negative test / Invalid credentials for negative tests
export function buildInvalidCredentials(overrides: Partial<CrmCredentials> = {}): CrmCredentials {
  return {
    email: `khong-ton-tai-${Date.now()}@example.com`,
    password: 'sai-mat-khau-123',
    rememberMe: false,
    ...overrides,
  };
}

// (6) Che thông tin khi cần log / Mask sensitive data for logging
export const maskEmail = (email: string) => email.replace(/^(.).*(@.*)$/, '$1***$2');
```

**Giải thích từng hàm / Function by function**

| # | Hàm | Kiến thức của bài được dùng | Giải thích |
|---|---|---|---|
| 1 | `requireEnv(name, env = process.env)` | tham số, **tham số mặc định**, return, ném lỗi | `env[name]?.trim()`: lấy giá trị, bỏ khoảng trắng thừa (`?.` an toàn nếu `undefined`). Không có → `throw` lỗi rõ ràng. Tham số `env` mặc định là `process.env` nhưng **truyền được Object giả** khi muốn test hàm này mà không cần `.env`. |
| 2 | `isValidEmail`, `isValidPassword` | **arrow function**, implicit return, mặc định `minLength = 6` | Hàm thuần: chỉ nhận input, trả `true/false`. `regex.test(chuỗi)` trả boolean. |
| 3 | `validateCredentials({ email, password })` | **Object làm tham số** + destructuring, **block scope** (`errors` chỉ sống trong hàm) | Gom **tất cả** lỗi một lần thay vì dừng ở lỗi đầu tiên. `Pick<...>` (TS) = chỉ lấy 2 trường của type. |
| 4 | `buildCrmCredentials({...} = {})` | Object tham số + **mặc định gọi hàm khác** | Mặc định `email = requireEnv('CRM_USER')` chỉ được **tính khi người gọi không truyền email** → test truyền email riêng thì không cần biến môi trường. `Partial<...>` = mọi trường đều tuỳ chọn. Thông báo lỗi **không** chứa mật khẩu. |
| 5 | `buildInvalidCredentials(overrides)` | spread `...overrides` (Bài 2) | Dữ liệu sai **duy nhất** (Date.now()) cho negative test; ghi đè được trường bất kỳ. |
| 6 | `maskEmail` | arrow + regex | `my.account@example.com` → `m***@example.com`, dùng khi muốn log mà không lộ thông tin. |

**Kết quả mong đợi khi gọi / Expected results** (giả sử `.env` đã khai báo đúng):

```ts
buildCrmCredentials();
// → { email: '<CRM_USER>', password: '<CRM_PASSWORD>', rememberMe: false }

buildCrmCredentials({ rememberMe: true });
// → { email: '<CRM_USER>', password: '<CRM_PASSWORD>', rememberMe: true }

buildCrmCredentials({ email: 'sai-dinh-dang', password: '123' });
// → Error: Credentials không hợp lệ: email không đúng định dạng / invalid email format; password quá ngắn / password too short

requireEnv('CRM_USER', {});                       // env giả rỗng
// → Error: Thiếu biến môi trường CRM_USER. Hãy khai báo trong file .env / Missing env var CRM_USER

requireEnv('CRM_USER', { CRM_USER: '  qa@example.com  ' });
// → 'qa@example.com'

isValidEmail('qa@example.com');  // → true
isValidEmail('qa@');             // → false
maskEmail('qa@example.com');     // → 'q***@example.com'
buildInvalidCredentials({ password: '' }).password; // → ''
```

**Unit test cho các hàm thuần — không cần mở trình duyệt / Unit tests without a browser**

Vì các hàm trên không đụng UI, ta test chúng cực nhanh bằng chính Playwright Test (không dùng fixture `page` → không mở trình duyệt):

```ts
// tests/crm-credentials.spec.ts
import { test, expect } from '@playwright/test';
import { requireEnv, isValidEmail, buildCrmCredentials } from '../utils/crm-credentials';

test.describe('crm-credentials helpers', () => {
  test('requireEnv ném lỗi rõ ràng khi thiếu biến', () => {
    expect(() => requireEnv('CRM_USER', {})).toThrow(/Thiếu biến môi trường CRM_USER/);
  });

  test('requireEnv bỏ khoảng trắng thừa', () => {
    expect(requireEnv('X', { X: '  abc ' })).toBe('abc');
  });

  for (const [email, expected] of [['qa@example.com', true], ['qa@', false], ['', false]] as const) {
    test(`isValidEmail("${email}") = ${expected}`, () => {
      expect(isValidEmail(email)).toBe(expected);
    });
  }

  test('buildCrmCredentials gom đủ lỗi và không lộ password', () => {
    const build = () => buildCrmCredentials({ email: 'x', password: '1' });
    expect(build).toThrow(/email không đúng định dạng.*password quá ngắn/);
  });
});
```

1. `expect(() => requireEnv(...)).toThrow(...)` — truyền **callback** cho `expect` để nó tự gọi và bắt lỗi. Nếu viết `expect(requireEnv(...))` lỗi sẽ ném ra *trước khi* `expect` kịp bắt.
2. Callback test **không async** vì không có `await` — hoàn toàn hợp lệ.
3. Vòng `for...of` tạo nhiều test từ một mảng dữ liệu (data-driven, học sâu ở Bài 11). `as const` giữ kiểu chính xác (Bài 7).

### 5.3 Test đăng nhập CRM dùng các hàm đó (kết hợp POM) / CRM login test using the helpers (with POM)

**Page Object dạng hàm** (Bài 5 sẽ chuyển thành class):

```ts
// pages/crm-login-page.ts
import { expect, type Page } from '@playwright/test';
import type { CrmCredentials } from '../utils/crm-credentials';

const LOGIN_URL = 'https://crm.anhtester.com/admin/authentication';

export function crmLoginPage(page: Page) {
  // Locator đặt ở một chỗ — closure giữ biến page
  const emailInput = page.getByLabel('Email Address');
  const passwordInput = page.getByLabel('Password', { exact: true });
  const rememberMe = page.getByLabel('Remember me');
  const loginButton = page.getByRole('button', { name: 'Login' });

  return {
    async open() {
      await page.goto(LOGIN_URL);
      await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
    },

    async login({ email, password, rememberMe: remember }: CrmCredentials) {
      await emailInput.fill(email);
      await passwordInput.fill(password);
      if (remember) await rememberMe.check();
      await loginButton.click();
    },

    async expectLoggedIn() {
      await expect(page).toHaveURL(/\/admin\/?$/);
      await expect(page).toHaveTitle(/Dashboard/);
    },

    async expectStillOnLoginPage() {
      await expect(page).toHaveURL(/\/admin\/authentication/);
      await expect(loginButton).toBeVisible();
    },
  };
}
```

**File test / Test file:**

```ts
// tests/crm-login.spec.ts
import { test, expect } from '@playwright/test';
import { crmLoginPage } from '../pages/crm-login-page';
import { buildCrmCredentials, buildInvalidCredentials, maskEmail } from '../utils/crm-credentials';

test.describe('CRM - Đăng nhập / Login', () => {
  test('đăng nhập thành công bằng tài khoản trong .env', async ({ page }) => {
    const credentials = buildCrmCredentials({ rememberMe: true });   // 1. chuẩn bị data (fail fast nếu thiếu env)
    const loginPage = crmLoginPage(page);                            // 2. tạo page object

    await test.step(`đăng nhập với ${maskEmail(credentials.email)}`, async () => { // 3. log đã che email
      await loginPage.open();
      await loginPage.login(credentials);
    });

    await loginPage.expectLoggedIn();                                // 4. assert
    await expect(page.locator('#side-menu').getByRole('link', { name: 'Customers' })).toBeVisible();
  });

  test('đăng nhập thất bại với mật khẩu sai', async ({ page }) => {
    const valid = buildCrmCredentials();
    const credentials = buildInvalidCredentials({ email: valid.email }); // email đúng, mật khẩu sai
    const loginPage = crmLoginPage(page);

    await loginPage.open();
    await loginPage.login(credentials);
    await loginPage.expectStillOnLoginPage();
  });
});
```

| Bước | Giải thích |
|---|---|
| 1 | `buildCrmCredentials({ rememberMe: true })` — Object tham số chỉ ghi đè `rememberMe`; email/password lấy mặc định từ env. Thiếu env → lỗi rõ ràng **trước khi** mở trang. |
| 2 | `crmLoginPage(page)` trả Object chứa các method; locator được giữ nhờ closure. |
| 3 | `test.step` nhận callback; tên bước dùng `maskEmail` → report không lộ email đầy đủ. |
| 4 | `expectLoggedIn()` dùng web-first assertion, tự chờ chuyển trang. |
| Test 2 | Ghép hai hàm: lấy email thật, mật khẩu sai → kiểm tra vẫn ở trang login. |

> ⚠️ Site demo dùng chung: **không** thử sai mật khẩu liên tục nhiều lần (có thể kích hoạt khoá tài khoản/captcha, ảnh hưởng người khác). Chạy negative test có chừng mực; nếu site hiện captcha thì tạm `test.skip` và báo lại.
> Đăng nhập lặp ở mọi test sẽ chậm — Bài 11 dùng **storage state** để đăng nhập một lần.

❌ **Code chưa tốt / Bad** — trộn chuẩn bị data, bí mật và UI trong một khối:

```ts
test('login', async ({ page }) => {
  const user = process.env.CRM_USER || 'my.account@example.com';   // ❌ fallback "giả" che lỗi cấu hình
  const pass = process.env.CRM_PASSWORD!;                     // ❌ ! che undefined
  console.log('Login with', user, pass);                      // ❌ lộ mật khẩu trong log/CI
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.locator('#email').fill(user);
  await page.locator('#password').fill(pass);                 // ❌ fill(undefined) → lỗi khó hiểu
  await page.locator('button[type=submit]').click();
  await page.waitForTimeout(5000);                            // ❌ chờ cứng
  expect(page.url()).toContain('admin');                      // ❌ không tự chờ; 'admin' cũng có trong URL trang login!
});
```

✅ **Code tốt / Good**: chính là phiên bản ở trên — data qua hàm nhỏ có validate, không log bí mật, locator theo role/label trong page object, assertion web-first tự chờ và kiểm tra đúng URL/title Dashboard.

### 5.4 Best Practices

**Lỗi thường gặp / Beginner mistakes**

| ❌ Sai | Hậu quả | ✅ Sửa |
|---|---|---|
| Đọc `process.env` rải rác trong 20 file | Đổi tên biến phải sửa khắp nơi | Một hàm `buildCrmCredentials()` duy nhất |
| `if (!process.env.CRM_USER) return;` trong test | Test "pass" mà không kiểm tra gì | `throw` lỗi rõ ràng, hoặc `test.skip(điều kiện, 'lý do')` có chủ đích |
| `console.log(credentials)` | Mật khẩu lên log CI | Log `maskEmail(email)`, không bao giờ log password |
| Validate trả về ngay lỗi đầu tiên | Sửa xong lỗi 1 mới thấy lỗi 2 | Gom danh sách lỗi |
| Hàm `getCredentials()` vừa đọc env, vừa validate, vừa login, vừa assert | Không tái sử dụng, khó test | Tách: `requireEnv` → `validateCredentials` → `buildCrmCredentials` → `loginPage.login` |

**Senior để ý gì / What seniors watch for**
- **Fail fast**: kiểm tra cấu hình càng sớm càng tốt (có thể kiểm tra cả trong `globalSetup` để dừng cả lượt chạy).
- **Tách hàm thuần khỏi I/O**: `requireEnv` nhận `env` làm tham số → test được không cần file `.env` (*dependency injection* ở mức đơn giản).
- **Bảo mật**: không hardcode, không log, không đưa mật khẩu vào tên test/tên step/screenshot tên file; `.env` nằm trong `.gitignore`; trên CI dùng *secrets*.
- **Dữ liệu negative test duy nhất** (`Date.now()`) và có chừng mực với site dùng chung.
- Bước tiếp theo trưởng thành: chuyển `crmLoginPage` thành class (Bài 5), credentials thành fixture (Bài 10), đăng nhập một lần bằng storage state (Bài 11).

**Tối ưu & dễ bảo trì**
- Mỗi hàm ≤ ~15 dòng, tên nói đúng việc làm; file `utils/` không import gì từ `pages/` (phụ thuộc một chiều).
- Viết unit test nhỏ cho hàm thuần — chạy trong mili-giây, bắt lỗi trước khi chạy UI test chậm.

---

## 6. Tổng kết / Summary

| Khái niệm / Concept | Nhớ một câu / One-liner |
|---|---|
| Hàm / Function | Khối lệnh có tên, viết một lần dùng nhiều lần; `return` trả kết quả và kết thúc hàm. |
| Tham số vs đối số | Tham số là "chỗ trống" khi định nghĩa; đối số là giá trị thật khi gọi. |
| Tham số mặc định | Chỉ kích hoạt khi giá trị là `undefined`; được tính lúc gọi. |
| Object tham số | Truyền một Object có tên trường; nhớ `= {}`. |
| Scope | `const/let` sống trong `{}` gần nhất; tra biến từ trong ra ngoài; tránh `var`. |
| Closure | Hàm nhớ biến của nơi nó được tạo ra. |
| Arrow function | `(x) => x * 2`; trả Object cần `({...})`; không có `this` riêng. |
| Callback | Hàm truyền vào hàm khác để được gọi lại; `test()`, `describe()`, `beforeEach()`, `page.on()` đều nhận callback. |
| `async ({ page }) => {}` | Callback async, bóc tách fixture `page` từ Object Playwright truyền vào. |
| Credentials helpers | Đọc env → validate → đóng gói Object → truyền cho Page Object; fail fast, không log bí mật. |

**Tiếp theo / Next:**
- 👉 [Bài tập thực hành / Practice — `bai-tap.md`](./bai-tap.md)
- 👉 [Câu hỏi phỏng vấn & tình huống / Interview Q&A — `phong-van.md`](./phong-van.md)
