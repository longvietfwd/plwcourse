# Bài 1 — Vòng lặp và Mảng trong JavaScript / Loops and Arrays

> 🎯 **Mục tiêu / Goal:** Sau bài này, em có thể dùng vòng lặp và mảng để xử lý *nhiều* dữ liệu cùng lúc — nhiều dòng trong bảng, nhiều mục menu, nhiều bộ dữ liệu test — và biết khi nào **không** cần tự viết vòng lặp vì Playwright đã tự chờ (auto-wait) giúp em.
> *After this lesson you can process many items (table rows, menu items, test data) with loops and arrays, and know when Playwright's auto-waiting makes a hand-written loop unnecessary.*

## Mục lục / Table of contents

- [0. Bức tranh tổng thể / The big picture](#0-bức-tranh-tổng-thể--the-big-picture)
- [1. Vòng lặp for, break và continue / for loop, break and continue](#1-vòng-lặp-for-break-và-continue--for-loop-break-and-continue)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Cú pháp và cách sử dụng / Syntax & usage](#12-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#13-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [1.4 Best Practices](#14-best-practices)
- [2. Vòng lặp while và retry có giới hạn / while loop and bounded retry](#2-vòng-lặp-while-và-retry-có-giới-hạn--while-loop-and-bounded-retry)
  - [2.1 Kiến thức nền tảng / Foundations](#21-kiến-thức-nền-tảng--foundations)
  - [2.2 Cú pháp và cách sử dụng / Syntax & usage](#22-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#23-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [2.4 Best Practices](#24-best-practices)
- [3. Mảng: chỉ số, length, push, pop / Arrays: index, length, push, pop](#3-mảng-chỉ-số-length-push-pop--arrays-index-length-push-pop)
  - [3.1 Kiến thức nền tảng / Foundations](#31-kiến-thức-nền-tảng--foundations)
  - [3.2 Cú pháp và cách sử dụng / Syntax & usage](#32-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#33-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [3.4 Best Practices](#34-best-practices)
- [4. Duyệt mảng bằng for...of và forEach / Iterating with for...of and forEach](#4-duyệt-mảng-bằng-forof-và-foreach--iterating-with-forof-and-foreach)
  - [4.1 Kiến thức nền tảng / Foundations](#41-kiến-thức-nền-tảng--foundations)
  - [4.2 Cú pháp và cách sử dụng / Syntax & usage](#42-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#43-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [4.4 Best Practices](#44-best-practices)
- [5. map, filter, find, includes](#5-map-filter-find-includes)
  - [5.1 Kiến thức nền tảng / Foundations](#51-kiến-thức-nền-tảng--foundations)
  - [5.2 Cú pháp và cách sử dụng / Syntax & usage](#52-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#53-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [5.4 Best Practices](#54-best-practices)
- [6. Tổng hợp Playwright: bảng Customers, side menu, retry vs auto-wait, mảng dữ liệu test / Playwright wrap-up](#6-tổng-hợp-playwright--playwright-wrap-up)
- [7. Tóm tắt / Summary](#7-tóm-tắt--summary)
- [8. Tiếp theo / Next](#8-tiếp-theo--next)

---

## 0. Bức tranh tổng thể / The big picture

Hãy tưởng tượng em là nhân viên kiểm kho. Sếp đưa cho em **một danh sách** 50 mã hàng (đó là **mảng / array**) và dặn: "Kiểm tra từng mã một, gặp hàng hỏng thì báo ngay" (đó là **vòng lặp / loop** + **break**).

Trong Automation Testing, tình huống này xảy ra liên tục:

| Tình huống thực tế / Real situation | Công cụ JavaScript / JS tool |
|---|---|
| Kiểm tra 14 mục trong side menu CRM đều hiển thị | Mảng + `for...of` |
| Lấy tên tất cả công ty trong bảng Customers | `locator.allInnerTexts()` → mảng + `map` |
| Tìm dòng có tên công ty "ACME 1732..." | `find` / `filter` (hoặc locator `filter`) |
| Chạy cùng một test với 5 bộ dữ liệu | Mảng dữ liệu + `for...of` sinh test |
| Gọi API chờ đơn hàng chuyển trạng thái "done" | `while` + giới hạn số lần thử, hoặc `expect.poll` |

> **Loop** = repeat a block of code. **Array** = an ordered list of values. Together they let one test handle many items.

Lưu ý quan trọng ngay từ đầu: **Playwright đã tự chờ (auto-wait)** phần tử xuất hiện/có thể click. Vì vậy, vòng lặp trong test chủ yếu dùng để *duyệt dữ liệu*, **không phải** để "chờ cho đến khi phần tử hiện ra". Chúng ta sẽ học kỹ điều này ở mục 2.3 và 6.

---

## 1. Vòng lặp for, break và continue / for loop, break and continue

### 1.1 Kiến thức nền tảng / Foundations

**Vòng lặp `for`** là cách lặp lại một khối lệnh với **số lần biết trước** (hoặc tính được), dùng một biến đếm (counter).
*A `for` loop repeats a block of code a known number of times using a counter variable.*

**Ví dụ đời thường / Analogy:** Thầy điểm danh lớp 30 học sinh: bắt đầu từ số 1, đọc tên, tăng lên số 2... dừng khi qua số 30.
- `break` = "Thầy tìm thấy bạn A rồi, **dừng điểm danh**." *`break` exits the loop immediately.*
- `continue` = "Bạn số 7 nghỉ phép, **bỏ qua**, gọi bạn số 8." *`continue` skips the rest of the current iteration and goes to the next one.*

**Tại sao cần trong Automation? / Why in automation?**
- Duyệt theo **chỉ số (index)**: dòng thứ 0, 1, 2... của bảng (`locator.nth(i)`).
- Dừng sớm khi đã tìm thấy thứ cần tìm (`break`) → test nhanh hơn.
- Bỏ qua dữ liệu không hợp lệ (dòng tiêu đề, dòng "No entries found") bằng `continue`.

**Phân biệt dễ nhầm / Easily-confused concepts**

| Khái niệm / Concept | Làm gì / What it does | Ví dụ / Example |
|---|---|---|
| `break` | Thoát **toàn bộ** vòng lặp | Tìm thấy công ty cần tìm → dừng |
| `continue` | Bỏ qua **lượt hiện tại**, sang lượt kế | Dòng trống → bỏ qua |
| `return` | Thoát **cả hàm** (function) chứa vòng lặp | Hàm `findRow()` trả kết quả ngay |
| `for` (cổ điển) | Cần index, cần đi ngược, cần bước nhảy 2 | `for (let i = 0; i < n; i++)` |
| `for...of` | Chỉ cần giá trị, không cần index | Mục 4 |

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

```js
for (khởi tạo; điều kiện; cập nhật) {
  // thân vòng lặp / loop body
}
// for (initialization; condition; update) { body }
```

| Phần / Part | Ý nghĩa / Meaning | Chạy khi nào / When it runs |
|---|---|---|
| `let i = 0` | Khởi tạo biến đếm / initialize counter | **1 lần** trước khi bắt đầu |
| `i < 5` | Điều kiện tiếp tục / continue condition | **Trước mỗi lượt**; `false` → dừng |
| `i++` | Cập nhật / update | **Sau mỗi lượt** |
| `{ ... }` | Thân / body | Mỗi lượt khi điều kiện `true` |

#### Ví dụ 1 (đơn giản / simple): đếm từ 1 đến 5

```js
for (let i = 1; i <= 5; i++) {
  console.log(`Lần chạy thứ ${i}`);
}
```

1. `let i = 1` — biến đếm bắt đầu từ 1.
2. `i <= 5` — còn ≤ 5 thì còn chạy.
3. `i++` — sau mỗi lượt tăng `i` thêm 1.
4. `console.log(...)` — in ra dùng template string `` `${i}` ``.

**Kết quả / Output:**
```
Lần chạy thứ 1
Lần chạy thứ 2
Lần chạy thứ 3
Lần chạy thứ 4
Lần chạy thứ 5
```

#### Ví dụ 2 (trung bình / medium): `continue` bỏ qua dữ liệu không hợp lệ

```js
const companies = ['ACME', '', 'Globex', '   ', 'Initech'];

for (let i = 0; i < companies.length; i++) {
  const name = companies[i].trim();
  if (name === '') {
    console.log(`Dòng ${i}: trống → bỏ qua`);
    continue;
  }
  console.log(`Dòng ${i}: kiểm tra ${name}`);
}
```

1. `companies` — mảng 5 tên công ty, có 2 phần tử rỗng/khoảng trắng.
2. `i < companies.length` — chạy từ index 0 đến 4 (length = 5).
3. `companies[i].trim()` — lấy phần tử thứ `i`, cắt khoảng trắng 2 đầu.
4. `if (name === '')` — nếu rỗng thì...
5. `continue` — nhảy thẳng sang `i++`, **không** chạy dòng `console.log` phía dưới.
6. Dòng cuối chỉ chạy với tên hợp lệ.

**Kết quả / Output:**
```
Dòng 0: kiểm tra ACME
Dòng 1: trống → bỏ qua
Dòng 2: kiểm tra Globex
Dòng 3: trống → bỏ qua
Dòng 4: kiểm tra Initech
```

#### Ví dụ 3 (nâng cao / advanced): `break` dừng sớm + đi ngược + nhãn (label)

```js
const rows = [
  ['1', 'ACME', 'active'],
  ['2', 'Globex', 'inactive'],
  ['3', 'Initech', 'active'],
];

// 3a. Tìm dòng đầu tiên "inactive" rồi dừng
let foundIndex = -1;
for (let i = 0; i < rows.length; i++) {
  if (rows[i][2] === 'inactive') {
    foundIndex = i;
    break;
  }
}
console.log('Inactive ở index:', foundIndex);

// 3b. Duyệt ngược (mới nhất trước)
for (let i = rows.length - 1; i >= 0; i--) {
  console.log('Ngược:', rows[i][1]);
}

// 3c. Nhãn: thoát cả 2 vòng lặp lồng nhau / labelled break
outer: for (let r = 0; r < rows.length; r++) {
  for (let c = 0; c < rows[r].length; c++) {
    if (rows[r][c] === 'Initech') {
      console.log(`Tìm thấy Initech tại [${r}][${c}]`);
      break outer;
    }
  }
}
```

1. `rows` — mảng 2 chiều (mảng của các mảng), giống một bảng.
2. `let foundIndex = -1` — quy ước `-1` = "chưa tìm thấy".
3. `rows[i][2]` — cột thứ 3 (index 2) của dòng `i`.
4. `break` — thoát vòng lặp ngay, không xét dòng 3 nữa.
5. `i = rows.length - 1; i >= 0; i--` — bắt đầu từ cuối, giảm dần.
6. `outer:` — đặt nhãn cho vòng ngoài; `break outer` thoát **cả hai** vòng (chỉ `break` thì chỉ thoát vòng trong).

**Kết quả / Output:**
```
Inactive ở index: 1
Ngược: Initech
Ngược: Globex
Ngược: ACME
Tìm thấy Initech tại [2][1]
```

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Bài toán / Problem:** Trên CRM, trang Customers (`/admin/clients`) có bảng `table#clients`. Cột **Company** là cột thứ 2 (index 1). Hãy tìm dòng đầu tiên có Company chứa một từ khóa và trả về index.

Page Object (dùng lại trong cả bài):

```ts
// pages/LoginPage.ts
import { type Page, expect } from '@playwright/test';

export class LoginPage {
  constructor(private readonly page: Page) {}

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
  }

  async login(email = process.env.CRM_USER!, password = process.env.CRM_PASSWORD!) {
    await this.page.getByLabel('Email Address').fill(email);
    await this.page.getByLabel('Password').fill(password);
    await this.page.getByRole('button', { name: 'Login' }).click();
    await expect(this.page).toHaveTitle(/Dashboard/); // web-first assertion
  }
}
```

```ts
// pages/CustomersPage.ts
import { type Page, type Locator } from '@playwright/test';

export class CustomersPage {
  readonly table: Locator;
  readonly rows: Locator;
  readonly searchBox: Locator;

  constructor(private readonly page: Page) {
    this.table = page.locator('table#clients');
    this.rows = this.table.locator('tbody tr');
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients');
  }

  /** Ô Company (cột index 1) của dòng thứ i / Company cell of row i */
  companyCell(i: number): Locator {
    return this.rows.nth(i).locator('td').nth(1);
  }
}
```

**❌ Code chưa tốt / Bad**

```ts
// ❌ Không break, chờ cứng, index sai
await page.waitForTimeout(5000);                    // ❌ chờ cứng 5s
const count = await page.locator('#clients tbody tr').count();
let found = -1;
for (let i = 0; i <= count; i++) {                  // ❌ <= → lượt cuối vượt quá số dòng
  const text = await page.locator('#clients tbody tr').nth(i).locator('td').nth(1).innerText();
  if (text.includes('ACME')) found = i;             // ❌ không break → luôn chạy hết, lấy dòng CUỐI
}
```

Tại sao tệ / Why bad:
1. `waitForTimeout(5000)` — chờ cứng: chậm khi trang nhanh, vẫn fail khi trang chậm.
2. `i <= count` — lỗi "off-by-one": index hợp lệ là `0..count-1`; lượt `i = count` sẽ chờ một phần tử không tồn tại đến hết timeout.
3. Không `break` — chạy hết bảng, và nếu nhiều dòng khớp thì lấy dòng *cuối*, không phải dòng *đầu*.
4. Lặp lại selector dài nhiều lần, không có Page Object.

**✅ Code tốt / Good**

```ts
// tests/customers-for-loop.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

test('tìm index dòng đầu tiên có Company chứa từ khóa', async ({ page }) => {
  const login = new LoginPage(page);
  const customers = new CustomersPage(page);

  await login.goto();
  await login.login();
  await customers.goto();

  // Chờ bảng có ít nhất 1 dòng (web-first) / wait until table has rows
  await expect(customers.rows.first()).toBeVisible();

  const count = await customers.rows.count();
  let foundIndex = -1;

  for (let i = 0; i < count; i++) {
    const company = (await customers.companyCell(i).innerText()).trim();
    if (company === '') continue;               // bỏ qua ô trống / skip empty
    if (company.toLowerCase().includes('a')) {  // ví dụ từ khóa / sample keyword
      foundIndex = i;
      break;                                    // dừng sớm / stop early
    }
  }

  console.log('Dòng đầu tiên khớp:', foundIndex);
  expect(foundIndex).toBeGreaterThanOrEqual(0);
});
```

Giải thích từng dòng quan trọng / Key lines:
1. `await expect(customers.rows.first()).toBeVisible()` — **chờ thông minh** đến khi bảng render xong (DataTables tải bằng AJAX). Đây là lý do ta **không** cần `waitForTimeout`.
2. `customers.rows.count()` — `count()` **không** tự chờ, nên phải đặt *sau* dòng chờ ở trên.
3. `i < count` — đúng biên.
4. `continue` / `break` — dùng đúng vai trò.
5. `expect(foundIndex).toBeGreaterThanOrEqual(0)` — có assertion rõ ràng thay vì chỉ `console.log`.

> 💡 Ở mục 5.3 em sẽ thấy cách gọn hơn nữa: `customers.rows.filter({ hasText: 'ACME' })` — Playwright tự lọc, không cần vòng lặp.

### 1.4 Best Practices

**Lỗi người mới / Beginner mistakes**

| ❌ Sai / Wrong | ✅ Sửa / Fix | Vì sao / Why |
|---|---|---|
| `for (let i = 0; i <= arr.length; i++)` | `i < arr.length` | Index cuối là `length - 1` |
| `for (var i = 0; ...)` rồi dùng `i` trong callback async | `let i` | `var` không có block scope, callback thấy giá trị cuối |
| Quên `i++` → vòng lặp vô hạn | Kiểm tra đủ 3 phần | Treo test đến khi timeout |
| `break` bên trong `forEach` | Dùng `for`/`for...of` | `forEach` **không** hỗ trợ `break` (SyntaxError) |
| Gọi `locator.count()` ngay sau `goto` | Chờ `expect(...).toBeVisible()` trước | `count()` không auto-wait → có thể ra 0 |

**Senior chú ý gì / What seniors look for**
- Vòng lặp trong test có **giới hạn rõ ràng** không? (không bao giờ vô hạn)
- Có thể thay bằng **locator filter** hoặc **assertion trên cả danh sách** (`toHaveText([...])`, `toHaveCount(n)`) không? Nếu có → bỏ vòng lặp.
- Mỗi `await` trong vòng lặp là một lần gọi tới trình duyệt. 100 dòng × 3 lần `innerText()` = 300 round-trip. Gom lại bằng `allInnerTexts()` một lần sẽ nhanh hơn nhiều.

**Tối ưu & dễ bảo trì / Optimization & maintainability**
- Đặt selector trong Page Object (`companyCell(i)`) → đổi DOM chỉ sửa 1 chỗ.
- Đặt tên biến có nghĩa: `rowIndex`, `colIndex` thay vì `i`, `j` khi lồng nhau.

---

## 2. Vòng lặp while và retry có giới hạn / while loop and bounded retry

### 2.1 Kiến thức nền tảng / Foundations

**Vòng lặp `while`** lặp lại **chừng nào điều kiện còn đúng**; dùng khi **không biết trước** số lần lặp.
*A `while` loop repeats as long as its condition is true — used when the number of iterations is unknown in advance.*

**`do...while`** chạy thân **ít nhất 1 lần** rồi mới kiểm tra điều kiện.
*`do...while` runs the body at least once before checking the condition.*

**Retry có giới hạn / Bounded retry:** thử lại một thao tác có thể thất bại tạm thời, nhưng **tối đa N lần**, có khoảng nghỉ giữa các lần.
*Retrying a flaky operation up to N times, with a delay between attempts.*

**Ví dụ đời thường / Analogy:** Em gọi điện cho khách hàng: "Gọi, nếu không nghe máy thì chờ 1 phút gọi lại — **tối đa 3 lần**, sau đó ghi chú *không liên lạc được*." Nếu không có giới hạn "3 lần", em sẽ gọi mãi mãi → đó là **vòng lặp vô hạn**.

**Trong Automation dùng khi nào? / When in automation?**
- Polling API: gọi `GET /api/order/{id}` cho đến khi `status === 'done'`.
- Đọc dữ liệu phân trang (pagination) khi không biết có bao nhiêu trang: `while (hasNextPage)`.
- Thao tác môi trường không ổn định (tạo dữ liệu qua API đôi khi lỗi 503).

**⚠️ Nhưng:** Với **UI**, Playwright đã có **auto-waiting** và **web-first assertions** (tự thử lại đến hết timeout). Tự viết `while` để chờ phần tử là **anti-pattern**.

| | `for` | `while` | `do...while` | Playwright auto-wait / `expect.poll` / `toPass` |
|---|---|---|---|---|
| Số lần lặp | Biết trước | Không biết trước | Không biết trước, ≥ 1 | Đến khi pass hoặc hết timeout |
| Dùng cho | Duyệt index | Điều kiện động | "Làm rồi mới kiểm" | Chờ trạng thái UI/API |
| Rủi ro | Off-by-one | Vô hạn nếu quên cập nhật | Như while | Ít — có timeout sẵn |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

```js
while (điều_kiện) {
  // thân / body — PHẢI có thứ làm điều kiện thay đổi
}

do {
  // chạy ít nhất 1 lần / runs at least once
} while (điều_kiện);
```

| Phần / Part | Ý nghĩa / Meaning |
|---|---|
| `điều_kiện` | Biểu thức đánh giá trước mỗi lượt (với `do...while`: sau mỗi lượt) |
| Thân | Phải cập nhật biến liên quan đến điều kiện, nếu không → vô hạn |
| `break` / `continue` | Hoạt động giống trong `for` |

#### Ví dụ 1 (đơn giản / simple): đếm ngược

```js
let seconds = 3;
while (seconds > 0) {
  console.log(`Còn ${seconds} giây`);
  seconds--;
}
console.log('Bắt đầu!');
```

1. `let seconds = 3` — biến điều kiện.
2. `while (seconds > 0)` — còn > 0 thì chạy.
3. `seconds--` — **giảm** biến → đảm bảo vòng lặp sẽ kết thúc.

**Kết quả / Output:**
```
Còn 3 giây
Còn 2 giây
Còn 1 giây
Bắt đầu!
```

#### Ví dụ 2 (trung bình / medium): retry có giới hạn với hàm giả lập lỗi

```js
// Giả lập API lỗi 2 lần đầu, lần 3 mới thành công / fake flaky API
let callCount = 0;
function flakyApi() {
  callCount++;
  if (callCount < 3) throw new Error(`503 lần ${callCount}`);
  return { status: 200 };
}

const MAX_ATTEMPTS = 5;
let attempt = 0;
let result = null;

while (attempt < MAX_ATTEMPTS) {
  attempt++;
  try {
    result = flakyApi();
    console.log(`Thành công ở lần ${attempt}`);
    break;
  } catch (err) {
    console.log(`Lần ${attempt} lỗi: ${err.message}`);
  }
}

if (result === null) throw new Error(`Thất bại sau ${MAX_ATTEMPTS} lần`);
```

1. `flakyApi()` — ném lỗi ở lần 1, 2; trả kết quả ở lần 3.
2. `MAX_ATTEMPTS = 5` — **giới hạn**: viết HOA để thể hiện hằng số cấu hình.
3. `while (attempt < MAX_ATTEMPTS)` — không bao giờ quá 5 lần.
4. `attempt++` — tăng **ngay đầu** thân để không quên.
5. `try { ... break; }` — thành công thì thoát.
6. `catch` — ghi log lỗi, lặp tiếp.
7. Sau vòng lặp: nếu vẫn `null` → ném lỗi rõ ràng (đừng im lặng nuốt lỗi!).

**Kết quả / Output:**
```
Lần 1 lỗi: 503 lần 1
Lần 2 lỗi: 503 lần 2
Thành công ở lần 3
```

#### Ví dụ 3 (nâng cao / advanced): hàm `retry` tái sử dụng, async, có backoff

```ts
const sleep = (ms: number) => new Promise<void>((resolve) => setTimeout(resolve, ms));

async function retry<T>(
  action: () => Promise<T>,
  { attempts = 3, delayMs = 500, factor = 2 } = {},
): Promise<T> {
  let lastError: unknown;
  let wait = delayMs;
  let attempt = 1;

  do {
    try {
      return await action();                 // thành công → return thoát cả hàm
    } catch (err) {
      lastError = err;
      console.log(`Attempt ${attempt}/${attempts} failed, retry sau ${wait}ms`);
      if (attempt < attempts) await sleep(wait);
      wait *= factor;                        // exponential backoff: 500 → 1000 → 2000
    }
    attempt++;
  } while (attempt <= attempts);

  throw new Error(`Hết ${attempts} lần thử: ${String(lastError)}`);
}

// Sử dụng / Usage (Node 18+ có sẵn fetch)
const books = await retry(async () => {
  const res = await fetch('https://book.anhtester.com/api/book?limit=3&page=1');
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}, { attempts: 3, delayMs: 300 });

console.log(books.list.length);
```

1. `sleep` — tạo Promise chờ `ms` mili-giây (dùng trong **code Node/API thuần**, không phải để chờ UI).
2. `retry<T>` — generic: trả về đúng kiểu mà `action` trả về.
3. Tham số mặc định `{ attempts = 3, delayMs = 500, factor = 2 }`.
4. `do { ... } while (attempt <= attempts)` — luôn thử ít nhất 1 lần.
5. `return await action()` — thành công thì `return` thoát luôn hàm (mạnh hơn `break`).
6. `wait *= factor` — **exponential backoff**: mỗi lần chờ lâu gấp đôi, giảm tải cho server.
7. Cuối hàm `throw` với lỗi cuối cùng → báo cáo test có thông tin để debug.
8. `/api/book?limit=3&page=1` là API công khai, trả `{ list: [...], ... }`.

**Kết quả / Output (khi API ổn định):**
```
3
```
(Nếu lần 1 lỗi: `Attempt 1/3 failed, retry sau 300ms` rồi in `3`.)

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Bài toán:** Sau khi gõ tìm kiếm vào ô Search của bảng Customers, DataTables gọi AJAX rồi vẽ lại bảng. Ta cần chờ đến khi mọi dòng đều chứa từ khóa.

**❌ Code chưa tốt / Bad — tự viết while để chờ UI**

```ts
// ❌ Anti-pattern: tự polling UI bằng while + chờ cứng
await customers.searchBox.fill(keyword);
let ok = false;
while (!ok) {                                        // ❌ không giới hạn → treo đến timeout test
  await page.waitForTimeout(1000);                   // ❌ chờ cứng
  const texts = await customers.rows.allInnerTexts();
  ok = texts.every((t) => t.includes(keyword));
}
```

Vấn đề:
1. Không giới hạn số lần → nếu bug thật, test treo đến hết timeout (30s mặc định) với thông báo lỗi vô nghĩa.
2. `waitForTimeout` làm chậm và vẫn không chắc chắn.
3. Báo cáo lỗi không cho biết *giá trị thực tế* là gì.

**✅ Code tốt / Good — dùng auto-wait, `expect.poll`, `toPass`**

```ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

test('search Customers – chờ bằng web-first assertion', async ({ page }) => {
  const login = new LoginPage(page);
  const customers = new CustomersPage(page);
  await login.goto();
  await login.login();
  await customers.goto();
  await expect(customers.rows.first()).toBeVisible();

  // Lấy một tên công ty có thật làm từ khóa / use an existing company as keyword
  const keyword = (await customers.companyCell(0).innerText()).trim();
  await customers.searchBox.fill(keyword);

  // Cách 1: assertion trên locator — tự retry đến timeout
  await expect(customers.rows.first()).toContainText(keyword);

  // Cách 2: expect.poll — retry một hàm trả về giá trị (có giới hạn thời gian)
  await expect
    .poll(async () => {
      const texts = await customers.rows.allInnerTexts();
      return texts.every((t) => t.includes(keyword));
    }, { timeout: 10_000, intervals: [250, 500, 1000] })
    .toBe(true);
});
```

1. `toContainText` — web-first assertion: Playwright **tự thử lại** cho tới khi đúng hoặc hết `expect` timeout (mặc định 5s).
2. `expect.poll(fn, { timeout, intervals })` — "while có giới hạn" **được Playwright viết sẵn**: gọi `fn` lặp lại theo các khoảng `250ms, 500ms, 1000ms, 1000ms...` cho tới khi `.toBe(true)` hoặc hết 10s.
3. Khi fail, báo cáo ghi rõ giá trị nhận được → dễ debug.

**`toPass` — retry cả một khối hành động / retry a whole block**

```ts
// Ví dụ: mở menu Sales và kiểm tra submenu; nếu click trúng lúc menu đang animate thì thử lại cả khối
await expect(async () => {
  await page.locator('#side-menu > li > a', { hasText: 'Sales' }).click();
  await expect(page.locator('#side-menu').getByRole('link', { name: 'Invoices' })).toBeVisible({ timeout: 1000 });
}).toPass({ timeout: 10_000, intervals: [500, 1000] });
```

`toPass` chạy lại cả hàm cho đến khi không ném lỗi, tối đa 10s. Đây là **retry có giới hạn** chuẩn của Playwright. *(Tên submenu "Invoices" của Perfex — hãy kiểm tra DOM thực tế trước khi dùng.)*

**Khi nào vẫn dùng `while` tự viết? / When is a manual while still OK?**
- Logic **không phải UI**: phân trang API, đọc file, thuật toán.
- Ví dụ: đọc tất cả sách qua API phân trang:

```ts
test('đọc tất cả sách qua phân trang API', async ({ request }) => {
  const MAX_PAGES = 50;                 // giới hạn an toàn / safety cap
  const all: unknown[] = [];
  let pageNo = 1;

  while (pageNo <= MAX_PAGES) {
    const res = await request.get('https://book.anhtester.com/api/book', {
      params: { limit: 20, page: pageNo },
    });
    expect(res.ok()).toBeTruthy();
    const body = await res.json();
    if (body.list.length === 0) break;  // hết dữ liệu / no more data
    all.push(...body.list);
    pageNo++;
  }

  console.log(`Tổng số sách: ${all.length}`);
  expect(all.length).toBeGreaterThan(0);
});
```

### 2.4 Best Practices

**Lỗi người mới / Beginner mistakes**

```js
// ❌ Quên cập nhật biến → vô hạn
let i = 0;
while (i < 3) {
  console.log(i);
}
// ✅
while (i < 3) {
  console.log(i);
  i++;
}
```

```ts
// ❌ Retry cả test để "che" lỗi flaky
while (true) { try { await runWholeTest(); break; } catch {} }
// ✅ Dùng retries trong config cho flaky do môi trường, và sửa root cause
// playwright.config.ts: retries: process.env.CI ? 2 : 0
```

```ts
// ❌ catch rỗng — nuốt lỗi, không biết vì sao fail
try { await action(); } catch {}
// ✅ Lưu lỗi cuối và ném lại sau khi hết lượt (xem hàm retry ở 2.2)
```

**Senior chú ý gì / What seniors look for**
- **Luôn có giới hạn**: `MAX_ATTEMPTS` hoặc `timeout`. Không có `while (true)` trần trụi.
- **Retry chỉ những lỗi tạm thời** (503, network timeout), **không retry** lỗi logic (400, 404, assertion sai) — retry chỉ giấu bug.
- **Ưu tiên công cụ có sẵn**: auto-wait → web-first assertion → `expect.poll` → `toPass` → (cuối cùng) `while` tự viết.
- Retry ở tầng test (`retries` trong config) chỉ là lưới an toàn; test vẫn bị đánh dấu **flaky** trong report để theo dõi.

**Tối ưu & dễ bảo trì**
- Gom logic retry vào **một helper** (`utils/retry.ts`), không copy-paste `while` khắp nơi.
- Log số lần thử để phát hiện môi trường đang xuống cấp.

---

## 3. Mảng: chỉ số, length, push, pop / Arrays: index, length, push, pop

### 3.1 Kiến thức nền tảng / Foundations

**Mảng (Array)** là một danh sách **có thứ tự** các giá trị, mỗi giá trị nằm ở một vị trí gọi là **chỉ số (index)**, bắt đầu từ **0**.
*An array is an ordered list of values; each value sits at a zero-based index.*

**Ví dụ đời thường:** Một dãy tủ đồ ở siêu thị đánh số 0, 1, 2, ... Muốn lấy đồ ở tủ số 2 thì gọi `tu[2]`.

| Thuật ngữ / Term | Ý nghĩa | Ví dụ |
|---|---|---|
| Phần tử / element | Một giá trị trong mảng | `'Dashboard'` |
| Chỉ số / index | Vị trí, bắt đầu từ 0 | `menu[0]` |
| `length` | Số phần tử | `menu.length` → 14 |
| `push(x)` | Thêm vào **cuối**, trả về length mới | `ids.push(101)` |
| `pop()` | Lấy ra & xóa phần tử **cuối**, trả về phần tử đó | `ids.pop()` |

**Tại sao cần trong Automation?**
- Lưu **danh sách dữ liệu test** (nhiều khách hàng, nhiều tài khoản).
- Lưu **kết quả đọc từ UI** (tên tất cả cột, tất cả mục menu) để so sánh.
- Ghi lại **ID dữ liệu đã tạo** (`push`) để **dọn dẹp** cuối test (`pop` theo thứ tự ngược — LIFO).

**Phân biệt dễ nhầm**

| Dễ nhầm | Giải thích |
|---|---|
| `arr.length` vs index cuối | Index cuối = `length - 1` |
| `arr[10]` khi mảng có 3 phần tử | Trả `undefined`, **không** báo lỗi → bug âm thầm |
| `push/pop` vs `unshift/shift` | `push/pop` làm việc ở **cuối**; `unshift/shift` ở **đầu** |
| `const arr = []` | `const` chỉ cấm **gán lại** biến, vẫn `push` được |
| Mảng JS vs Locator Playwright | `Locator` **không phải** mảng; muốn mảng phải gọi `locator.all()` hoặc `allInnerTexts()` |

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

```js
const arr = [giaTri0, giaTri1, giaTri2]; // khai báo / declare
arr[0];            // đọc / read
arr[1] = 'mới';    // ghi / write
arr.length;        // số phần tử / size
arr.push(x);       // thêm cuối / add to end
arr.pop();         // lấy cuối / remove from end
arr.at(-1);        // phần tử cuối (ES2022) / last element
```

#### Ví dụ 1 (đơn giản / simple)

```js
const menu = ['Dashboard', 'Customers', 'Projects'];
console.log(menu[0]);
console.log(menu.length);
console.log(menu[menu.length - 1]);
console.log(menu.at(-1));
console.log(menu[5]);
```

1. Khai báo mảng 3 chuỗi.
2. `menu[0]` — phần tử đầu tiên.
3. `menu.length` — 3.
4. `menu[menu.length - 1]` — cách cổ điển lấy phần tử cuối.
5. `menu.at(-1)` — cách hiện đại, index âm đếm từ cuối.
6. `menu[5]` — vượt biên → `undefined`.

**Kết quả / Output:**
```
Dashboard
3
Projects
Projects
undefined
```

#### Ví dụ 2 (trung bình): `push` / `pop` như một ngăn xếp (stack)

```js
const createdIds = [];
console.log(createdIds.push(101)); // trả về length mới
createdIds.push(102);
createdIds.push(103);
console.log(createdIds);

const last = createdIds.pop();
console.log(last, createdIds, createdIds.length);
```

1. `createdIds = []` — mảng rỗng chứa ID đã tạo.
2. `push(101)` — thêm vào cuối, **trả về length mới** (1).
3. Push thêm 102, 103.
4. `pop()` — lấy ra 103 (phần tử cuối) và xóa khỏi mảng.

**Kết quả / Output:**
```
1
[ 101, 102, 103 ]
103 [ 101, 102 ] 2
```

#### Ví dụ 3 (nâng cao): cleanup theo thứ tự LIFO + bẫy tham chiếu

```js
// 3a. Dọn dẹp ngược thứ tự tạo / cleanup in reverse order
const created = ['customer-1', 'contact-of-customer-1', 'invoice-of-customer-1'];
while (created.length > 0) {
  const item = created.pop();
  console.log('Xóa', item);
}

// 3b. Bẫy tham chiếu / reference trap
const a = ['x', 'y'];
const b = a;          // b trỏ CÙNG mảng với a
b.push('z');
console.log(a);       // a cũng bị đổi!

const c = [...a];     // spread → bản sao nông / shallow copy
c.pop();
console.log(a, c);
```

1. `created` — tạo theo thứ tự: customer → contact → invoice (con phụ thuộc cha).
2. `while (created.length > 0)` + `pop()` — xóa **con trước, cha sau** (LIFO), tránh lỗi "không thể xóa customer vì còn invoice".
3. `const b = a` — **không** sao chép, chỉ thêm một tên gọi mới cho cùng mảng.
4. `[...a]` — toán tử spread tạo mảng mới.

**Kết quả / Output:**
```
Xóa invoice-of-customer-1
Xóa contact-of-customer-1
Xóa customer-1
[ 'x', 'y', 'z' ]
[ 'x', 'y', 'z' ] [ 'x', 'y' ]
```

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Bài toán:** Đọc tiêu đề các cột bảng Customers vào mảng, kiểm tra cột thứ 2 là "Company" và số cột là 8.

**❌ Code chưa tốt / Bad**

```ts
const headers = page.locator('#clients thead th');
expect(headers[1]).toBe('Company');      // ❌ Locator không phải mảng → undefined
const n = await headers.count();
expect(n).toBe(8);                        // ❌ count() không chờ; có thể chạy trước khi bảng render
```

**✅ Code tốt / Good**

```ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

test('header bảng Customers đúng thứ tự', async ({ page }) => {
  const login = new LoginPage(page);
  const customers = new CustomersPage(page);
  await login.goto();
  await login.login();
  await customers.goto();

  const headerCells = customers.table.locator('thead th');
  await expect(headerCells).toHaveCount(8);            // web-first, tự chờ

  const headers: string[] = (await headerCells.allInnerTexts()).map((h) => h.trim());
  console.log(headers);
  expect(headers[1]).toBe('Company');                   // index 1 = cột thứ 2
  expect(headers.at(-1)).toBe('Date Created');          // phần tử cuối
});
```

1. `toHaveCount(8)` — chờ đến khi đúng 8 ô header.
2. `allInnerTexts()` — trả về **mảng JS thật** `string[]`, một lần gọi duy nhất.
3. `.map((h) => h.trim())` — bỏ khoảng trắng thừa (sẽ học `map` ở mục 5).
4. `headers[1]`, `headers.at(-1)` — truy cập theo index.

**Kết quả console mong đợi / Expected console:**
```
[ '#', 'Company', 'Primary Contact', 'Primary Email', 'Phone', 'Active', 'Groups', 'Date Created' ]
```
*(Cột "#" có thể chứa checkbox "chọn tất cả" nên text có thể rỗng hoặc "#" — đó là lý do ta kiểm tra index 1 và cuối.)*

**Mẫu `push` + cleanup với dữ liệu duy nhất / unique data + cleanup**

```ts
test.describe('tạo customer và dọn dẹp', () => {
  const createdCompanies: string[] = [];

  test('tạo customer mới', async ({ page }) => {
    const login = new LoginPage(page);
    await login.goto();
    await login.login();

    const company = `PW-Loop-${Date.now()}`;          // dữ liệu duy nhất
    await page.goto('https://crm.anhtester.com/admin/clients/client');
    await page.locator('#company').fill(company);
    await page.getByRole('button', { name: 'Save' }).first().click();
    createdCompanies.push(company);                    // ghi nhớ để dọn dẹp

    await expect(page.locator('#company')).toHaveValue(company);
  });

  test.afterEach(async ({ page }) => {
    // Xóa theo LIFO / delete in LIFO order
    while (createdCompanies.length > 0) {
      const name = createdCompanies.pop()!;
      // deleteCustomerByName: helper — xem bai-tap.md (Senior) để có cài đặt đầy đủ
      await deleteCustomerByName(page, name);
    }
  });
});
```

> ⚠️ `deleteCustomerByName` được cài đặt trong [bai-tap.md](./bai-tap.md) (bài Senior). Trên CRM Perfex, nút Delete nằm trong menu hover của dòng và có hộp thoại xác nhận — hãy kiểm tra DOM thực tế.

### 3.4 Best Practices

**Lỗi người mới**

```ts
// ❌ Truy cập index chưa kiểm tra → undefined đi sâu vào test
const first = names[0];
await page.getByText(first).click(); // getByText(undefined) → lỗi khó hiểu
// ✅
expect(names.length).toBeGreaterThan(0);
const first = names[0];
```

```ts
// ❌ Gán lại const
const ids = [];
ids = [1, 2];          // TypeError
// ✅ Dùng push hoặc let nếu cần gán lại
ids.push(1, 2);
```

```ts
// ❌ Dùng mảng chung giữa các test chạy song song (fullyParallel) → đụng độ dữ liệu
// ✅ Khai báo mảng bên trong test hoặc dùng fixture riêng cho mỗi test
```

**Senior chú ý gì**
- Mảng dùng chung ở cấp module + chạy song song = **race condition**. Mỗi worker có bản module riêng, nhưng các test trong cùng worker vẫn dùng chung.
- Ưu tiên **bất biến (immutability)**: tạo mảng mới (`[...a, x]`, `map`, `filter`) thay vì sửa mảng gốc, trừ khi cố ý (như stack cleanup).
- Với TypeScript, khai báo kiểu: `const ids: number[] = []` để tránh `any[]`.

**Tối ưu & bảo trì**
- `arr.at(-1)` dễ đọc hơn `arr[arr.length - 1]`.
- Dùng `toHaveCount`, `toHaveText([...])` trên locator thay vì `count()` + so sánh tay.

---

## 4. Duyệt mảng bằng for...of và forEach / Iterating with for...of and forEach

### 4.1 Kiến thức nền tảng / Foundations

**`for...of`** duyệt **từng giá trị** của một iterable (mảng, chuỗi, Map, Set...) mà không cần biến đếm.
*`for...of` iterates over the values of an iterable without a counter.*

**`forEach`** là **phương thức** của mảng, nhận một **callback** và gọi callback cho từng phần tử.
*`forEach` is an array method that calls a callback once per element.*

**Ví dụ đời thường:**
- `for...of` = Em tự tay cầm từng lá thư trong chồng thư, đọc lần lượt. Em có thể **dừng** bất kỳ lúc nào (`break`) và **chờ** (await) đọc xong lá này mới sang lá kia.
- `forEach` = Em giao chồng thư cho máy phân loại: máy chạy hết, **không dừng giữa chừng**, và **không chờ** việc bất đồng bộ của em xong.

**Đây là điểm CỰC KỲ quan trọng trong Playwright:** `forEach` **không chờ** `await` bên trong callback → test kết thúc trước khi các thao tác chạy xong.

| Tiêu chí / Criterion | `for` cổ điển | `for...of` | `forEach` | `for...in` |
|---|---|---|---|---|
| Lấy được | index | **giá trị** | giá trị + index | **khóa (key)** dạng chuỗi |
| `break`/`continue` | ✅ | ✅ | ❌ | ✅ |
| `await` tuần tự bên trong | ✅ | ✅ | ❌ **không chờ** | ✅ |
| Dùng trong Playwright test | OK | **Khuyên dùng** | Chỉ cho code đồng bộ | ❌ Không dùng cho mảng |

> `for...in` duyệt **key** (với mảng là `"0"`, `"1"`... dạng string) — rất hay bị nhầm với `for...of`.

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

```js
for (const phanTu of mang) { ... }
for (const [index, phanTu] of mang.entries()) { ... }

mang.forEach((phanTu, index, caMang) => { ... });
```

#### Ví dụ 1 (đơn giản)

```js
const menu = ['Dashboard', 'Customers', 'Projects'];

for (const item of menu) {
  console.log('for...of:', item);
}

menu.forEach((item, index) => {
  console.log(`forEach: ${index} - ${item}`);
});
```

1. `for (const item of menu)` — mỗi lượt `item` là một phần tử; dùng `const` vì không gán lại trong lượt.
2. `menu.forEach((item, index) => ...)` — callback nhận phần tử và index.

**Kết quả / Output:**
```
for...of: Dashboard
for...of: Customers
for...of: Projects
forEach: 0 - Dashboard
forEach: 1 - Customers
forEach: 2 - Projects
```

#### Ví dụ 2 (trung bình): lấy index với `entries()`, `break` khi gặp

```js
const menu = ['Dashboard', 'Customers', 'Projects', 'Tasks'];

for (const [i, item] of menu.entries()) {
  if (item === 'Projects') {
    console.log(`Dừng tại ${i}`);
    break;
  }
  console.log(i, item);
}

for (const key in menu) {
  console.log('for...in key:', key, typeof key);
}
```

1. `menu.entries()` — trả về các cặp `[index, value]`.
2. `const [i, item]` — **destructuring** tách cặp thành 2 biến.
3. `break` — được phép trong `for...of`.
4. Vòng `for...in` cho thấy key là **chuỗi** `"0"`, `"1"`... → không phải thứ em muốn.

**Kết quả / Output:**
```
0 Dashboard
1 Customers
Dừng tại 2
for...in key: 0 string
for...in key: 1 string
for...in key: 2 string
for...in key: 3 string
```

#### Ví dụ 3 (nâng cao): `forEach` + `async` — cái bẫy kinh điển

```js
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const tasks = ['A', 'B', 'C'];

async function withForEach() {
  tasks.forEach(async (t) => {
    await sleep(100);
    console.log('forEach xong', t);
  });
  console.log('withForEach KẾT THÚC');   // in ra TRƯỚC!
}

async function withForOf() {
  for (const t of tasks) {
    await sleep(100);
    console.log('for...of xong', t);
  }
  console.log('withForOf KẾT THÚC');     // in ra SAU CÙNG
}

await withForEach();
await sleep(500);   // chỉ để demo cho callback kịp in
await withForOf();
```

1. `tasks.forEach(async ...)` — `forEach` gọi 3 callback, mỗi callback trả về một Promise, nhưng **`forEach` bỏ qua các Promise đó**.
2. Vì vậy `'withForEach KẾT THÚC'` in ra **ngay**, trước cả `A`, `B`, `C`.
3. `for...of` + `await` — chờ từng phần tử xong mới sang phần tử tiếp theo, đúng thứ tự.

**Kết quả / Output:**
```
withForEach KẾT THÚC
forEach xong A
forEach xong B
forEach xong C
for...of xong A
for...of xong B
for...of xong C
withForOf KẾT THÚC
```

Trong Playwright, "KẾT THÚC" sớm nghĩa là **test kết thúc và trang bị đóng** khi các click còn đang chạy → lỗi kiểu `Target page, context or browser has been closed` hoặc test pass giả.

> Nếu muốn chạy **song song** có chủ đích: `await Promise.all(tasks.map(async (t) => { ... }))`. Nhưng với thao tác UI trên **cùng một page**, hãy chạy tuần tự bằng `for...of`.

### 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Bài toán:** Click lần lượt từng mục trong side menu CRM (`#side-menu > li > a`) có link trực tiếp và xác nhận trang mở đúng.

**❌ Code chưa tốt / Bad**

```ts
const items = ['Customers', 'Support', 'Leads'];
items.forEach(async (name) => {                                // ❌ forEach không chờ
  await page.locator('#side-menu > li > a', { hasText: name }).click();
  await page.waitForTimeout(2000);                             // ❌ chờ cứng
});
// test kết thúc ngay → "Target page has been closed"
```

**✅ Code tốt / Good — Page Object + for...of**

```ts
// pages/SideMenu.ts
import { type Page, type Locator } from '@playwright/test';

export class SideMenu {
  readonly links: Locator;

  constructor(private readonly page: Page) {
    this.links = page.locator('#side-menu > li > a');
  }

  item(name: string): Locator {
    return this.links.filter({ hasText: name });
  }

  async open(name: string) {
    await this.item(name).click();
  }

  async names(): Promise<string[]> {
    return (await this.links.allInnerTexts()).map((t) => t.trim()).filter((t) => t !== '');
  }
}
```

```ts
// tests/side-menu.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { SideMenu } from '../pages/SideMenu';

const directLinks = [
  { name: 'Customers', url: /\/admin\/clients/ },
  { name: 'Support',   url: /\/admin\/tickets/ },
];

test('mở từng mục side menu có link trực tiếp', async ({ page }) => {
  const login = new LoginPage(page);
  const menu = new SideMenu(page);
  await login.goto();
  await login.login();

  for (const { name, url } of directLinks) {
    await test.step(`Mở menu ${name}`, async () => {
      await menu.open(name);
      await expect(page).toHaveURL(url);       // web-first, tự chờ điều hướng
    });
  }
});
```

1. `directLinks` — **mảng dữ liệu test**: mỗi phần tử là object `{ name, url }` (URL đã xác minh: Customers → `/admin/clients`, Support → `/admin/tickets`).
2. `for (const { name, url } of directLinks)` — destructuring object ngay trong vòng lặp.
3. `test.step(...)` — mỗi lượt là 1 bước có tên trong HTML report → fail ở đâu thấy ngay.
4. `await menu.open(name)` — `for...of` **chờ** click xong mới sang mục tiếp.
5. `toHaveURL(url)` — thay cho `waitForTimeout`.

**Duyệt locator bằng `locator.all()`**

```ts
await expect(menu.links.first()).toBeVisible();     // all() KHÔNG auto-wait, nên chờ trước
for (const link of await menu.links.all()) {
  await expect(link).toBeVisible();
  console.log(await link.innerText());
}
```

`locator.all()` trả về `Locator[]` (mảng thật). Lưu ý: nó chụp *số lượng tại thời điểm gọi*, nên luôn chờ danh sách ổn định trước.

### 4.4 Best Practices

**Lỗi người mới**

| ❌ Sai | ✅ Sửa |
|---|---|
| `arr.forEach(async (x) => { await ... })` | `for (const x of arr) { await ... }` |
| `for (const i in arr)` rồi `arr[i]` | `for (const x of arr)` hoặc `arr.entries()` |
| `for (let x of arr)` nhưng không gán lại `x` | `for (const x of arr)` |
| `for (const link of await locator.all())` ngay sau `goto` | Chờ `expect(locator.first()).toBeVisible()` trước |
| Click link điều hướng rồi dùng tiếp `Locator[]` cũ | Locator là lazy nên vẫn tìm lại được, nhưng index có thể đổi → nên duyệt theo **tên** thay vì vị trí |

**Senior chú ý gì**
- `forEach` chỉ dùng cho code **đồng bộ** (log, tính toán). Có `await` → `for...of`.
- Khi nhiều thao tác **độc lập** (vd. nhiều API call): `Promise.all` để chạy song song cho nhanh; khi phụ thuộc thứ tự / cùng page: `for...of`.
- Dùng `test.step` trong vòng lặp để báo cáo rõ ràng.
- Nếu vòng lặp chỉ để **assert** mỗi phần tử → thay bằng 1 assertion: `await expect(menu.links).toHaveText([...])`.

---

## 5. map, filter, find, includes

### 5.1 Kiến thức nền tảng / Foundations

Đây là các **phương thức mảng bậc cao (higher-order array methods)** — nhận một hàm callback và làm việc thay vòng lặp thủ công.
*Higher-order array methods take a callback and replace hand-written loops with declarative code.*

| Phương thức | Câu hỏi nó trả lời | Trả về / Returns | Đổi mảng gốc? |
|---|---|---|---|
| `map(fn)` | "Biến **mỗi** phần tử thành gì?" | Mảng mới **cùng độ dài** | ❌ |
| `filter(fn)` | "Giữ lại những phần tử **nào**?" | Mảng mới **≤ độ dài** | ❌ |
| `find(fn)` | "Phần tử **đầu tiên** thỏa điều kiện?" | 1 phần tử hoặc `undefined` | ❌ |
| `includes(x)` | "Mảng **có chứa** x không?" | `true`/`false` | ❌ |

**Ví dụ đời thường (giỏ trái cây):**
- `map` = gọt vỏ **tất cả** trái → vẫn đủ số trái, nhưng đã gọt.
- `filter` = chỉ giữ trái **chín**.
- `find` = lấy **trái táo đầu tiên** em thấy.
- `includes` = trong giỏ **có** chuối không?

**Phân biệt dễ nhầm**

| Dễ nhầm | Khác nhau |
|---|---|
| `find` vs `filter` | `find` → 1 phần tử (hoặc `undefined`), dừng sớm; `filter` → mảng (có thể rỗng `[]`), duyệt hết |
| `find` vs `findIndex` | `findIndex` trả về **index** (hoặc `-1`) |
| `includes` vs `some` | `includes(x)` so sánh **bằng** (`===`, xử lý cả `NaN`); `some(fn)` dùng điều kiện tùy ý |
| `map` vs `forEach` | `map` **trả về mảng mới**; `forEach` trả về `undefined` |
| Array `filter` vs Locator `filter` | `locator.filter({ hasText })` lọc **phần tử DOM** và vẫn auto-wait; `array.filter` lọc **dữ liệu JS** đã đọc ra |
| `String.includes` vs `Array.includes` | `'ACME Corp'.includes('ACME')` → chuỗi con; `['ACME Corp'].includes('ACME')` → `false` (phải bằng cả phần tử) |

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

```js
const moi   = mang.map((phanTu, index) => giaTriMoi);
const loc   = mang.filter((phanTu) => dieuKienTrueFalse);
const motCai = mang.find((phanTu) => dieuKien);
const co    = mang.includes(giaTri);
```

#### Ví dụ 1 (đơn giản)

```js
const raw = ['  Dashboard ', 'Customers\n', ' Projects'];

const menu = raw.map((t) => t.trim());
console.log(menu);
console.log(menu.includes('Customers'));
console.log(menu.includes('customers'));
console.log(raw);
```

1. `raw.map((t) => t.trim())` — tạo mảng mới với mỗi chuỗi đã bỏ khoảng trắng/xuống dòng.
2. `includes('Customers')` → `true`.
3. `includes('customers')` → `false` vì phân biệt hoa thường.
4. `raw` **không đổi** (map không sửa mảng gốc).

**Kết quả / Output:**
```
[ 'Dashboard', 'Customers', 'Projects' ]
true
false
[ '  Dashboard ', 'Customers\n', ' Projects' ]
```

#### Ví dụ 2 (trung bình): dữ liệu bảng Customers dạng object

```js
const customers = [
  { id: 1, company: 'ACME',    active: true,  groups: ['VIP'] },
  { id: 2, company: 'Globex',  active: false, groups: [] },
  { id: 3, company: 'Initech', active: true,  groups: ['VIP', 'Retail'] },
];

const activeNames = customers.filter((c) => c.active).map((c) => c.company);
const globex      = customers.find((c) => c.company === 'Globex');
const missing     = customers.find((c) => c.company === 'Umbrella');
const vipCount    = customers.filter((c) => c.groups.includes('VIP')).length;

console.log(activeNames);
console.log(globex);
console.log(missing);
console.log(vipCount);
```

1. `filter((c) => c.active)` — giữ khách `active: true`.
2. `.map((c) => c.company)` — **chuỗi phương thức (chaining)**: lấy tên công ty.
3. `find(...)` — trả về **object** đầu tiên khớp.
4. Không khớp → `undefined`.
5. `c.groups.includes('VIP')` — `includes` của **mảng con**.

**Kết quả / Output:**
```
[ 'ACME', 'Initech' ]
{ id: 2, company: 'Globex', active: false, groups: [] }
undefined
2
```

#### Ví dụ 3 (nâng cao): so sánh 2 danh sách — tìm mục thiếu/thừa & kiểm tra sắp xếp

```js
const expected = ['Dashboard', 'Customers', 'Projects', 'Tasks', 'Leads'];
const actual   = ['Dashboard', 'Customers', 'Tasks', 'Leads', 'Reports'];

const missing = expected.filter((x) => !actual.includes(x));
const extra   = actual.filter((x) => !expected.includes(x));
console.log({ missing, extra });

const dates = ['2026-11-25', '2026-11-26', '2026-11-20'];
const isSortedDesc = dates.every((d, i) => i === 0 || dates[i - 1] >= d);
const firstOutOfOrder = dates.findIndex((d, i) => i > 0 && dates[i - 1] < d);
console.log(isSortedDesc, firstOutOfOrder);

// Hiệu năng: includes trong filter là O(n*m); với danh sách lớn dùng Set
const actualSet = new Set(actual);
console.log(expected.filter((x) => !actualSet.has(x)));
```

1. `missing` — phần tử có trong `expected` mà **không** có trong `actual`.
2. `extra` — ngược lại.
3. `every` — `true` nếu **mọi** phần tử thỏa (ở đây: mỗi ngày ≤ ngày trước đó → giảm dần). Chuỗi ISO `YYYY-MM-DD` so sánh được trực tiếp.
4. `findIndex` — index đầu tiên phá vỡ thứ tự (`'2026-11-26'` > `'2026-11-25'` ở index 1).
5. `Set.has` — tra cứu O(1), thay `includes` O(n) khi dữ liệu lớn.

**Kết quả / Output:**
```
{ missing: [ 'Projects' ], extra: [ 'Reports' ] }
false 1
[ 'Projects' ]
```

### 5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Bài toán 1:** Kiểm tra side menu CRM có đủ các mục bắt buộc.

**❌ Code chưa tốt / Bad**

```ts
const texts = await page.locator('#side-menu > li > a').allInnerTexts();
expect(texts.includes('Customers')).toBe(true); // ❌ text có thể là "Customers\n" hoặc có badge → false
// ❌ Khi fail chỉ thấy "expected true, received false" — không biết thiếu gì
```

**✅ Code tốt / Good**

```ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { SideMenu } from '../pages/SideMenu';

const REQUIRED_MENU = ['Dashboard', 'Customers', 'Projects', 'Tasks', 'Sales', 'Support', 'Leads', 'Reports'];

test('side menu có đủ mục bắt buộc', async ({ page }) => {
  const login = new LoginPage(page);
  const menu = new SideMenu(page);
  await login.goto();
  await login.login();
  await expect(menu.links.first()).toBeVisible();

  const names = await menu.names();                         // map(trim) + filter(rỗng) trong POM
  const missing = REQUIRED_MENU.filter((m) => !names.includes(m));

  expect(missing, `Thiếu menu: ${missing.join(', ')}`).toEqual([]);
});
```

1. `menu.names()` — POM đã chuẩn hóa: `map(trim)` + `filter` bỏ rỗng.
2. `REQUIRED_MENU.filter((m) => !names.includes(m))` — danh sách mục thiếu.
3. `expect(missing, message).toEqual([])` — khi fail, report hiện **đúng tên mục thiếu**.

> Nếu cần kiểm tra **chính xác toàn bộ và đúng thứ tự** 14 mục, cách web-first tốt nhất: `await expect(menu.links).toHaveText([...14 tên...])` — tự chờ, tự so sánh từng phần tử, tự chuẩn hóa khoảng trắng.

**Bài toán 2:** Tìm dòng khách hàng theo tên — **array `find`** vs **locator `filter`**.

```ts
// ❌ Đọc toàn bộ ra mảng, find, rồi quay lại DOM bằng index — 2 bước, dễ lệch nếu bảng vẽ lại
const companies = (await customers.table.locator('tbody tr td:nth-child(2)').allInnerTexts()).map((t) => t.trim());
const idx = companies.findIndex((c) => c === targetName);
await customers.rows.nth(idx).click();     // idx = -1 → nth(-1) = phần tử CUỐI! bug âm thầm

// ✅ Để Playwright lọc trên DOM — auto-wait, không lệch index
const row = customers.rows.filter({ hasText: targetName });
await expect(row).toHaveCount(1);
await row.getByRole('link', { name: targetName }).click();
```

> ⚠️ Lưu ý: `locator.nth(-1)` trong Playwright nghĩa là phần tử **cuối cùng**, nên `findIndex` trả `-1` sẽ gây bug âm thầm. Luôn kiểm tra `idx !== -1`, hoặc tốt hơn là dùng `locator.filter`.

**Bài toán 3:** Dùng `map` sinh dữ liệu + `filter` ở API Book.

```ts
test('API sách: mọi kết quả search đều chứa từ khóa', async ({ request }) => {
  const keyword = 'a';
  const res = await request.get('https://book.anhtester.com/api/book', {
    params: { search: keyword, limit: 20, page: 1 },
  });
  expect(res.ok()).toBeTruthy();
  const { list } = await res.json();

  const titles: string[] = list.map((b: { name?: string; title?: string }) => b.name ?? b.title ?? '');
  const wrong = titles.filter((t) => !t.toLowerCase().includes(keyword));
  expect(wrong, `Sách không khớp: ${wrong.join(' | ')}`).toEqual([]);
});
```

*(Tên trường tiêu đề sách — `name` hay `title` — hãy xem `/swagger/json` để xác nhận; code dùng `??` để an toàn. Nếu search của API khớp theo cả tác giả/mô tả thì cần điều chỉnh assertion cho đúng đặc tả.)*

### 5.4 Best Practices

**Lỗi người mới**

```js
// ❌ Quên return trong arrow function có ngoặc nhọn → mảng undefined
const names = rows.map((r) => { r.company; });     // [undefined, undefined, ...]
// ✅
const names = rows.map((r) => r.company);
const names2 = rows.map((r) => { return r.company; });
```

```js
// ❌ Dùng find rồi truy cập thuộc tính ngay
const vip = customers.find((c) => c.company === 'X').id;   // TypeError nếu không tìm thấy
// ✅
const found = customers.find((c) => c.company === 'X');
expect(found, 'Không tìm thấy công ty X').toBeDefined();
const id = found?.id;
```

```js
// ❌ map để chạy side effect (không dùng kết quả)
items.map((x) => console.log(x));
// ✅ forEach / for...of
items.forEach((x) => console.log(x));
```

```ts
// ❌ map với async trả về mảng Promise
const texts = cells.map(async (c) => c.innerText());       // Promise[]
// ✅ Hoặc 1 lần gọi duy nhất:
const texts2 = await locator.allInnerTexts();
// ✅ Hoặc Promise.all khi thật sự cần
const texts3 = await Promise.all((await locator.all()).map((l) => l.innerText()));
```

**Senior chú ý gì**
- **Locator filter trước, array method sau.** Lọc trên DOM (`filter({ hasText, has })`) có auto-wait và ít flaky hơn đọc ra mảng rồi xử lý.
- Assertion có **message rõ ràng** (`expect(arr, 'msg')`) khi so sánh mảng.
- Chuẩn hóa dữ liệu (`trim`, `toLowerCase`) **ở một chỗ** (POM/helper), không rải rác.
- Chaining dài (`filter().map().filter().map()`) → tách biến trung gian có tên để dễ đọc/debug.

**Tối ưu**
- Danh sách lớn: `Set` thay `includes` trong vòng lặp.
- `find`/`some` dừng sớm; `filter`/`map` luôn duyệt hết → chọn đúng phương thức.

---

## 6. Tổng hợp Playwright / Playwright wrap-up

### 6.1 Duyệt các dòng bảng Customers / Looping CRM Customers table rows

Ba cách, từ "nhiều round-trip" đến "tối ưu":

```ts
// (1) for + nth(i) — linh hoạt nhất, chậm nhất (mỗi ô 1 round-trip)
const count = await customers.rows.count();
for (let i = 0; i < count; i++) {
  const company = await customers.companyCell(i).innerText();
}

// (2) for...of + locator.all() — dễ đọc, vẫn 1 round-trip/ô
for (const row of await customers.rows.all()) {
  const company = await row.locator('td').nth(1).innerText();
}

// (3) allInnerTexts() + array methods — 1 round-trip cho cả cột ✅ ưu tiên khi chỉ đọc dữ liệu
const companies = (await customers.table.locator('tbody tr td:nth-child(2)').allInnerTexts())
  .map((t) => t.trim());
```

Nhớ: cả 3 cách đều cần **chờ bảng render** trước (`await expect(customers.rows.first()).toBeVisible()`), vì `count()`, `all()`, `allInnerTexts()` **không auto-wait**. Khi bảng rỗng, DataTables có thể hiển thị **1 dòng** "No entries found" — đừng nhầm đó là dữ liệu.

### 6.2 Retry tự viết vs auto-waiting / Manual retry vs auto-waiting

| Nhu cầu | ❌ Đừng | ✅ Hãy dùng |
|---|---|---|
| Chờ phần tử xuất hiện rồi click | `while (!visible) {...}` | `await locator.click()` (auto-wait) |
| Chờ text đổi | `while` + `waitForTimeout` | `await expect(locator).toHaveText(...)` |
| Chờ một giá trị tính toán (vd. số dòng sau search, API status) | `while` không giới hạn | `await expect.poll(fn, { timeout }).toBe(...)` |
| Retry cả một khối thao tác | try/catch lồng nhau | `await expect(async () => {...}).toPass({ timeout })` |
| Phân trang API, logic dữ liệu | — | `while` + `MAX_PAGES` (hợp lệ) |
| Test flaky do môi trường | Retry trong code test | `retries` trong `playwright.config.ts` + sửa root cause |

### 6.3 Mảng dữ liệu test / Test data arrays (data-driven)

```ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

const invalidLogins = [
  { title: 'email sai định dạng', email: 'not-an-email', password: 'whatever1' },
  { title: 'mật khẩu sai',        email: 'nobody@example.com', password: 'wrong-pass' },
  { title: 'bỏ trống cả hai',     email: '', password: '' },
];

for (const data of invalidLogins) {
  test(`login thất bại: ${data.title}`, async ({ page }) => {
    const login = new LoginPage(page);
    await login.goto();
    await page.getByLabel('Email Address').fill(data.email);
    await page.getByLabel('Password').fill(data.password);
    await page.getByRole('button', { name: 'Login' }).click();

    await expect(page).toHaveURL(/\/admin\/authentication/);   // vẫn ở trang login
    await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
  });
}
```

1. `invalidLogins` — mảng object, mỗi phần tử là **một bộ dữ liệu test**.
2. `for (const data of invalidLogins)` **ở cấp file** (ngoài `test`) → Playwright tạo **3 test riêng biệt**, chạy song song được, fail riêng, tên riêng trong report.
3. Tiêu đề test phải **duy nhất** (`data.title`), nếu trùng Playwright báo lỗi.
4. Dữ liệu dùng email giả `example.com`, **không** dùng tài khoản thật. Tài khoản đúng chỉ lấy từ `process.env.CRM_USER` / `CRM_PASSWORD`.

**❌ So sánh với cách chưa tốt:**

```ts
test('login thất bại (tất cả)', async ({ page }) => {
  for (const data of invalidLogins) {   // ❌ 1 test chứa 3 case: case 1 fail → case 2, 3 không chạy
    // ...
  }
});
```

Đặt vòng lặp **bên trong** một test chỉ hợp lý khi các bước phụ thuộc nhau (vd. duyệt menu trong cùng phiên đăng nhập). Khi các case độc lập → **sinh test riêng** bằng vòng lặp ngoài.

---

## 7. Tóm tắt / Summary

| Chủ đề | Nhớ 1 câu / One-liner |
|---|---|
| `for` | Biết số lần, cần index; luôn `i < length` |
| `break` / `continue` | Thoát vòng / bỏ qua lượt; không dùng được trong `forEach` |
| `while` | Không biết số lần — **luôn có giới hạn** |
| Retry | Chỉ cho lỗi tạm thời; UI thì dùng auto-wait / `expect.poll` / `toPass` |
| Array | Index từ 0, `length`, `push`/`pop` ở cuối, `at(-1)` |
| `for...of` | Lựa chọn mặc định khi có `await` |
| `forEach` | Chỉ cho code đồng bộ |
| `map`/`filter`/`find`/`includes` | Biến đổi / lọc / tìm 1 / kiểm tra có |
| Playwright | `Locator` ≠ mảng; `allInnerTexts()`, `all()` không auto-wait; ưu tiên `locator.filter` + web-first assertions |

## 8. Tiếp theo / Next

- 📝 Bài tập thực hành / Practice: [./bai-tap.md](./bai-tap.md)
- 🎤 Câu hỏi phỏng vấn & tình huống / Interview & scenarios: [./phong-van.md](./phong-van.md)
