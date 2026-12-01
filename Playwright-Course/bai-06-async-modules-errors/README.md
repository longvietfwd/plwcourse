# Bài 6 — async/await, import/export và try...catch trong JavaScript
# Lesson 6 — async/await, import/export and try...catch in JavaScript

> 🎯 **Mục tiêu / Goals**: Sau bài này em sẽ hiểu vì sao gần như **mọi dòng Playwright đều có `await`**, biết chờ nhiều việc cùng lúc đúng cách, biết chia code test thành nhiều file (module) và biết xử lý lỗi sao cho khi test fail thì **thông báo lỗi nói rõ chuyện gì đã xảy ra**.
>
> *After this lesson you will understand why almost every Playwright line has `await`, how to wait for many things correctly, how to split test code into modules, and how to handle errors so failures are clear.*

---

## Mục lục / Table of contents

- [1. Vì sao JavaScript cần bất đồng bộ và Promise / Why JavaScript needs asynchrony & Promises](#1-vì-sao-javascript-cần-bất-đồng-bộ-và-promise--why-javascript-needs-asynchrony--promises)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Cú pháp và cách sử dụng / Syntax & usage](#12-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#13-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [1.4 Best Practices](#14-best-practices)
- [2. async/await và lỗi quên await / async/await and the "forgot await" bug](#2-asyncawait-và-lỗi-quên-await--asyncawait-and-the-forgot-await-bug)
  - [2.1 Kiến thức nền tảng / Foundations](#21-kiến-thức-nền-tảng--foundations)
  - [2.2 Cú pháp và cách sử dụng / Syntax & usage](#22-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#23-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [2.4 Best Practices](#24-best-practices)
- [3. Chờ nhiều việc: for...of, forEach, Promise.all / Waiting for many tasks](#3-chờ-nhiều-việc-forof-foreach-promiseall--waiting-for-many-tasks)
  - [3.1 Kiến thức nền tảng / Foundations](#31-kiến-thức-nền-tảng--foundations)
  - [3.2 Cú pháp và cách sử dụng / Syntax & usage](#32-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#33-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [3.4 Best Practices](#34-best-practices)
- [4. Module: export và import (ESM vs CommonJS) / Modules: export & import](#4-module-export-và-import-esm-vs-commonjs--modules-export--import)
  - [4.1 Kiến thức nền tảng / Foundations](#41-kiến-thức-nền-tảng--foundations)
  - [4.2 Cú pháp và cách sử dụng / Syntax & usage](#42-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#43-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [4.4 Best Practices](#44-best-practices)
- [5. Bắt lỗi: try...catch, throw new Error() và không nuốt lỗi / Error handling](#5-bắt-lỗi-trycatch-throw-new-error-và-không-nuốt-lỗi--error-handling)
  - [5.1 Kiến thức nền tảng / Foundations](#51-kiến-thức-nền-tảng--foundations)
  - [5.2 Cú pháp và cách sử dụng / Syntax & usage](#52-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#53-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [5.4 Best Practices](#54-best-practices)
- [6. Tổng kết / Summary](#6-tổng-kết--summary)
- [7. Bài tập và phỏng vấn / Practice & interview](#7-bài-tập-và-phỏng-vấn--practice--interview)

---

## 1. Vì sao JavaScript cần bất đồng bộ và Promise / Why JavaScript needs asynchrony & Promises

### 1.1 Kiến thức nền tảng / Foundations

#### 1.1.1 Đồng bộ vs bất đồng bộ / Synchronous vs asynchronous

Hãy tưởng tượng em đi **quán cà phê**:

- **Đồng bộ (synchronous)**: em gọi món, rồi **đứng chết trân ở quầy** cho tới khi ly cà phê xong mới được làm việc khác. Người phía sau phải chờ em.
- **Bất đồng bộ (asynchronous)**: em gọi món, nhân viên đưa cho em **một tấm thẻ rung (buzzer)**. Em về bàn mở laptop làm việc. Khi cà phê xong, thẻ rung → em ra lấy.

> **Định nghĩa / Definition**: *Bất đồng bộ* là cách chạy code mà một tác vụ chậm (gọi mạng, đọc file, chờ trình duyệt) được **bắt đầu ngay** nhưng **kết quả đến sau**, trong lúc đó chương trình không bị "đứng hình".
> *Asynchronous code starts a slow task now and receives its result later, without blocking the program.*

JavaScript chạy trên **một luồng chính (single thread)**. Nếu mọi thao tác chậm đều chặn luồng này, trình duyệt sẽ treo, Node.js sẽ không làm được gì khác. Vì vậy các thao tác chậm (mạng, ổ đĩa, timer, điều khiển trình duyệt) đều là **bất đồng bộ**.

*JavaScript is single-threaded, so slow operations are asynchronous to avoid freezing everything.*

#### 1.1.2 Promise là gì? / What is a Promise?

**Promise** chính là **tấm thẻ rung** ở quán cà phê: một đối tượng đại diện cho **kết quả sẽ có trong tương lai**.

> **Định nghĩa / Definition**: *Promise* là một object đại diện cho kết quả (thành công hoặc thất bại) của một tác vụ bất đồng bộ chưa hoàn thành.
> *A Promise is an object representing the eventual success or failure of an asynchronous operation.*

Một Promise có **3 trạng thái / 3 states**:

| Trạng thái / State | Ý nghĩa (VN) | Meaning (EN) | Ví dụ quán cà phê |
|---|---|---|---|
| `pending` | Đang chờ, chưa có kết quả | Still waiting | Thẻ chưa rung |
| `fulfilled` (resolved) | Thành công, có giá trị | Succeeded with a value | Thẻ rung, cà phê đã xong ☕ |
| `rejected` | Thất bại, có lỗi (reason) | Failed with an error | Thẻ rung, "hết sữa rồi" ❌ |

Một khi đã `fulfilled` hoặc `rejected` thì Promise **không đổi trạng thái nữa** (gọi là *settled*).

#### 1.1.3 Vì sao Automation Testing cần hiểu điều này? / Why it matters for test automation

Trong Playwright, **gần như mọi thao tác đều là bất đồng bộ** vì code test (chạy trong Node.js) phải **gửi lệnh sang trình duyệt** (một process khác) và chờ trình duyệt trả lời:

- `page.goto(url)` → chờ trang tải.
- `locator.click()` → chờ phần tử xuất hiện, ổn định, có thể click, rồi click.
- `expect(locator).toBeVisible()` → **thử lại liên tục** tới khi đúng hoặc hết timeout.
- `request.get(url)` → chờ server trả response.

Tất cả các hàm trên đều **trả về Promise**. Không hiểu Promise = không hiểu vì sao test "lúc pass lúc fail" (flaky).

*In Playwright, nearly every API returns a Promise because the test talks to a separate browser process.*

#### 1.1.4 Phân biệt các khái niệm dễ nhầm / Easily-confused concepts

| Khái niệm / Concept | Là gì (VN) | What it is (EN) |
|---|---|---|
| **Callback** | Hàm truyền vào để "gọi lại" khi xong (cách cũ, dễ bị *callback hell*) | A function called when work finishes (old style) |
| **Promise** | Object đại diện kết quả tương lai, nối chuỗi bằng `.then()` | Object for a future result, chained with `.then()` |
| **async/await** | Cú pháp "đường" (syntactic sugar) viết trên Promise cho dễ đọc như code tuần tự | Syntactic sugar over Promises that reads top-to-bottom |
| **Đa luồng / Multi-threading** | Nhiều luồng chạy song song thật sự — JS **không** làm vậy với code của em | Real parallel threads — not how your JS code runs |
| **Song song trong Playwright (workers)** | Playwright chạy nhiều **process** test song song — khác với async trong một test | Multiple worker processes — different from async inside a test |

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản): Thứ tự chạy với `setTimeout` / Execution order

```js
console.log('1. Gọi cà phê');          // order coffee
setTimeout(() => {
  console.log('3. Cà phê xong!');      // coffee ready (later)
}, 1000);
console.log('2. Về bàn làm việc');     // go back to work
```

Giải thích từng dòng / Line by line:

1. In `1. Gọi cà phê` ngay lập tức.
2. `setTimeout` **đăng ký** một hàm sẽ chạy sau 1000 ms rồi **đi tiếp luôn**, không chờ.
3. Hàm bên trong chỉ chạy khi hết 1 giây.
4. In `2. Về bàn làm việc` ngay — **trước** dòng số 3.

**Kết quả / Output:**

```text
1. Gọi cà phê
2. Về bàn làm việc
3. Cà phê xong!
```

👉 Code không chạy "từ trên xuống dưới" theo thời gian như em tưởng. Đây là gốc rễ của lỗi **quên await**.

#### Ví dụ 2 (trung bình): Tự tạo Promise và dùng `.then/.catch` / Creating a Promise

```js
function makeCoffee(hasMilk) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (hasMilk) resolve('☕ Cà phê sữa');
      else reject(new Error('Hết sữa / Out of milk'));
    }, 500);
  });
}

makeCoffee(true)
  .then((drink) => console.log('Nhận:', drink))
  .catch((err) => console.log('Lỗi:', err.message))
  .finally(() => console.log('Rời quầy'));
```

| Dòng / Line | Giải thích (VN) | EN |
|---|---|---|
| `new Promise((resolve, reject) => {...})` | Tạo Promise. Hàm bên trong nhận 2 "nút bấm": `resolve` (báo thành công) và `reject` (báo thất bại) | Create a Promise with resolve/reject |
| `setTimeout(..., 500)` | Giả lập việc pha chế mất 0,5 giây | Simulate slow work |
| `resolve('☕ Cà phê sữa')` | Chuyển Promise sang `fulfilled` với giá trị | Fulfill with a value |
| `reject(new Error(...))` | Chuyển sang `rejected` với một **Error object** | Reject with an Error |
| `.then(drink => ...)` | Chạy khi thành công, nhận giá trị | Runs on success |
| `.catch(err => ...)` | Chạy khi thất bại | Runs on failure |
| `.finally(...)` | Luôn chạy dù thành công hay thất bại | Always runs |

**Kết quả / Output** (với `true`):

```text
Nhận: ☕ Cà phê sữa
Rời quầy
```

Với `makeCoffee(false)`:

```text
Lỗi: Hết sữa / Out of milk
Rời quầy
```

#### Ví dụ 3 (nâng cao): `fetch` API thật của Book / Real fetch to the Book API

Node.js 18+ có sẵn hàm `fetch` (global). `fetch` trả về **Promise<Response>**, và `response.json()` **cũng** trả về Promise.

```js
fetch('https://book.anhtester.com/api/book?limit=3')
  .then((response) => {
    console.log('Status:', response.status);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return response.json();                 // Promise khác / another Promise
  })
  .then((data) => {
    console.log('Số sách nhận được:', data.list.length);
  })
  .catch((err) => console.error('Gọi API thất bại:', err.message));
```

Giải thích / Line by line:

1. `fetch(url)` gửi HTTP GET, trả về Promise. Dòng này chạy xong **ngay**, response đến sau.
2. `.then((response) => ...)` chạy khi đã có **headers + status** (body chưa đọc xong).
3. `response.ok` là `true` khi status 200–299. ⚠️ **`fetch` KHÔNG tự reject khi gặp 404/500** — chỉ reject khi lỗi mạng. Vì vậy ta tự `throw`.
4. `return response.json()` trả về một Promise → `.then` tiếp theo sẽ **chờ** Promise này (đây là *chaining*).
5. `data.list` — API `/api/book` trả về object dạng `{ "list": [...], ... }`.
6. `.catch` bắt **mọi** lỗi ở các bước phía trên (lỗi mạng, lỗi HTTP do ta throw, JSON sai).

**Kết quả mong đợi / Expected output:**

```text
Status: 200
Số sách nhận được: 3
```

> 💡 Nếu ở mạng công ty có proxy chặn HTTPS, Node có thể báo lỗi chứng chỉ (certificate). Đó là chuyện môi trường, không phải lỗi code. **Không bao giờ** tắt kiểm tra TLS để "chữa cháy".

Ví dụ 3 hơi khó đọc vì nhiều `.then` lồng nhau. Phần 2 sẽ viết lại bằng `async/await`.

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Mọi hàm Playwright đều trả Promise. Kiểm tra API Book bằng fixture `request` (Playwright tự quản lý context HTTP):

```ts
import { test, expect } from '@playwright/test';

test('API Book trả về đúng 3 cuốn / returns 3 books', async ({ request }) => {
  const response = await request.get('https://book.anhtester.com/api/book?limit=3');
  expect(response.ok()).toBeTruthy();

  const body = await response.json();
  expect(Array.isArray(body.list)).toBe(true);
  expect(body.list.length).toBeLessThanOrEqual(3);
});
```

1. `async ({ request }) =>` — hàm test là **async**, vì bên trong cần `await`.
2. `request.get(...)` trả Promise<APIResponse> → `await` để lấy response thật.
3. `response.ok()` — **lưu ý**: ở Playwright `ok()` là **hàm**, còn ở `fetch` `ok` là **thuộc tính**.
4. `response.json()` cũng trả Promise → phải `await`.
5. Dùng `toBeLessThanOrEqual(3)` vì dữ liệu demo dùng chung có thể ít hơn 3 cuốn (tránh test giòn).

**❌ Code chưa tốt / Bad** — trộn `.then` vào test:

```ts
test('bad', async ({ request }) => {
  request.get('https://book.anhtester.com/api/book?limit=3').then(async (res) => {
    expect(res.status()).toBe(500); // sai nhưng test vẫn PASS!
  });
});
```

Vì sao tệ: Promise không được `await`/`return` → hàm test kết thúc **trước** khi response về → assertion chạy sau khi test đã "pass" (hoặc không bao giờ chạy). Test xanh giả (*false positive*).

**✅ Code tốt / Good**: dùng `await` như ví dụ đầu tiên của phần này.

### 1.4 Best Practices

**Lỗi người mới / Beginner mistakes:**

| ❌ Sai / Wrong | ✅ Sửa / Fix | Lý do / Why |
|---|---|---|
| `const data = fetch(url); console.log(data.list)` | `const data = await (await fetch(url)).json()` | `fetch` trả Promise, không phải data |
| Cho rằng `fetch` reject khi 404 | Kiểm tra `response.ok` / `response.status` | `fetch` chỉ reject khi lỗi mạng |
| `reject('hết sữa')` (string) | `reject(new Error('hết sữa'))` | Error có `stack`, `message` — dễ debug |
| Tự bọc `new Promise` quanh hàm vốn đã trả Promise | Dùng trực tiếp hàm đó | *Promise constructor anti-pattern*, dễ nuốt lỗi |

**Senior để ý / What seniors watch for:**

- Mọi Promise phải **được xử lý**: hoặc `await`, hoặc `return`, hoặc `.catch`. Promise "trôi nổi" (*floating promise*) là nguồn flaky test số 1.
- Bật ESLint rule `@typescript-eslint/no-floating-promises` và plugin `eslint-plugin-playwright` (rule `missing-playwright-await`).
- Hiểu rằng `async` trong một test **không làm test chạy song song** với test khác — song song là việc của **workers**.

---

## 2. async/await và lỗi quên await / async/await and the "forgot await" bug

### 2.1 Kiến thức nền tảng / Foundations

> **Định nghĩa / Definition**:
> - `async` đặt trước một hàm → hàm đó **luôn trả về Promise**.
> - `await` đặt trước một Promise → **tạm dừng hàm async hiện tại** cho tới khi Promise settled, rồi trả về giá trị (hoặc ném lỗi nếu rejected).
>
> *`async` makes a function return a Promise; `await` pauses that async function until a Promise settles and gives you its value (or throws its error).*

Ví von: `await` = **"đứng chờ thẻ rung, rồi lấy ly cà phê"**. Nhưng chỉ **hàm của em** đứng chờ; cả quán (event loop) vẫn phục vụ người khác bình thường.

**Lỗi quên await / The "forgot await" bug**: nếu không có `await`, em chỉ cầm **tấm thẻ rung (Promise)** chứ không phải **ly cà phê (giá trị)**, và code chạy tiếp ngay lập tức.

| | Có `await` / With await | Quên `await` / Without await |
|---|---|---|
| Giá trị nhận được | Kết quả thật (`200`, `"Dashboard"`...) | `Promise { <pending> }` |
| Thứ tự chạy | Tuần tự, đúng như đọc | Dòng sau chạy khi dòng trước **chưa xong** |
| Lỗi | Ném ra tại đúng dòng, `try/catch` bắt được | Có thể *unhandled rejection* hoặc **bị bỏ qua** |
| Trong test | Đúng | Flaky, hoặc **pass giả** |

So sánh `.then` và `async/await`:

| `.then()` chaining | `async/await` |
|---|---|
| Lồng nhiều tầng, khó đọc | Đọc từ trên xuống như code thường |
| Bắt lỗi bằng `.catch()` | Bắt lỗi bằng `try...catch` quen thuộc |
| Vẫn hữu ích cho thao tác nhỏ 1 dòng | Là chuẩn trong Playwright |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

```js
async function tenHam(thamSo) {      // 1. khai báo hàm async
  const ketQua = await motPromise;   // 2. chờ Promise và lấy giá trị
  return ketQua;                     // 3. giá trị được bọc vào Promise
}

const arrow = async () => { /* ... */ };   // arrow function async
```

1. Từ khóa `async` đứng trước `function` (hoặc trước tham số của arrow function).
2. `await` chỉ dùng được **bên trong hàm async** (hoặc top-level trong ES module).
3. `return x` trong hàm async ⇒ người gọi nhận `Promise<x>`, nên người gọi cũng phải `await`.

#### Ví dụ 1 (đơn giản): `async` luôn trả Promise

```js
async function getNumber() {
  return 42;
}

console.log(getNumber());          // Promise { 42 }
getNumber().then((n) => console.log(n)); // 42
```

1. `getNumber` có `async` → dù `return 42`, thực tế trả về `Promise { 42 }`.
2. Dòng `console.log(getNumber())` in ra Promise chứ **không** phải 42.
3. Muốn lấy 42 phải `.then` hoặc `await`.

**Kết quả / Output:**

```text
Promise { 42 }
42
```

#### Ví dụ 2 (trung bình): Viết lại `fetch` bằng async/await

```js
async function getBooks(limit) {
  const response = await fetch(`https://book.anhtester.com/api/book?limit=${limit}`);
  if (!response.ok) {
    throw new Error(`GET /api/book thất bại: HTTP ${response.status}`);
  }
  const data = await response.json();
  return data.list;
}

const books = await getBooks(3);   // top-level await (ES module .mjs)
console.log(`Có ${books.length} cuốn sách`);
```

| Dòng | Giải thích (VN) | EN |
|---|---|---|
| `async function getBooks(limit)` | Hàm async nhận số lượng sách | Async function |
| `await fetch(...)` | Chờ server trả status + headers | Wait for the response |
| `if (!response.ok) throw ...` | Tự biến 4xx/5xx thành lỗi có ngữ cảnh | Turn HTTP errors into exceptions |
| `await response.json()` | Chờ đọc và parse body | Wait for JSON body |
| `return data.list` | Trả mảng sách (người gọi nhận Promise<mảng>) | Return the list |
| `const books = await getBooks(3)` | Top-level await — chỉ hợp lệ trong **ES module** (file `.mjs` hoặc `"type": "module"`) | Top-level await needs ESM |

**Kết quả / Output:**

```text
Có 3 cuốn sách
```

#### Ví dụ 3 (nâng cao): Tái hiện lỗi quên await / Reproducing the forgot-await bug

```js
async function getBookCount() {
  const response = await fetch('https://book.anhtester.com/api/book?limit=3');
  const data = await response.json();
  return data.list.length;
}

async function main() {
  const count = getBookCount();          // ❌ quên await
  console.log('count =', count);
  console.log('count > 0 ?', count > 0); // so sánh Promise với số!

  const realCount = await getBookCount(); // ✅
  console.log('realCount =', realCount);
}

main();
```

1. `getBookCount()` không có `await` → `count` là `Promise { <pending> }`.
2. `count > 0` so sánh object Promise với số → JavaScript ép kiểu thành `NaN > 0` → `false`. **Không có lỗi nào được báo!**
3. `await getBookCount()` → chờ xong → được số `3`.

**Kết quả / Output:**

```text
count = Promise { <pending> }
count > 0 ? false
realCount = 3
```

👉 Đây là điều nguy hiểm nhất: quên `await` thường **không gây lỗi ngay** mà cho ra kết quả **sai một cách im lặng**.

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

#### 2.3.1 Lỗi "quên await" trong test đăng nhập CRM

**❌ Code chưa tốt / Bad:**

```ts
import { test, expect } from '@playwright/test';

test('login CRM - BAD', async ({ page }) => {
  page.goto('https://crm.anhtester.com/admin/authentication');          // ❌
  page.getByLabel('Email Address').fill(process.env.CRM_USER!);          // ❌
  page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);           // ❌
  page.getByRole('button', { name: 'Login' }).click();                   // ❌
  expect(page).toHaveTitle('Dashboard');                                 // ❌
});
```

Chuyện gì xảy ra? / What happens?

1. Cả 5 lệnh được **bắn đi cùng lúc** mà không chờ nhau: `fill` có thể chạy khi trang chưa tải xong.
2. Hàm test kết thúc gần như ngay lập tức → Playwright đóng page → các lệnh đang chạy dở báo lỗi kiểu *"Target page, context or browser has been closed"*, hoặc tệ hơn: **test PASS** mà chẳng kiểm tra gì.
3. `expect(page).toHaveTitle(...)` là **web-first assertion (async)**, không `await` thì không có ai chờ kết quả của nó.

**✅ Code tốt / Good:**

```ts
import { test, expect } from '@playwright/test';

test('login CRM - GOOD', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveURL(/\/admin\/?$/);
  await expect(page).toHaveTitle('Dashboard');
});
```

Mỗi bước chờ bước trước xong; assertion được Playwright **retry** tới khi đúng hoặc hết timeout.

#### 2.3.2 Khi nào KHÔNG cần await? / When NOT to await

| Cần `await` (trả Promise) / Needs await | Không cần `await` (đồng bộ) / Sync |
|---|---|
| `page.goto`, `locator.click`, `fill`, `check` | `page.getByRole(...)`, `page.locator(...)` — chỉ **tạo** locator, chưa chạm trình duyệt |
| `expect(locator).toBeVisible()` (web-first) | `expect(5).toBe(5)` (giá trị thường) |
| `locator.textContent()`, `count()`, `innerText()` | `page.url()` |
| `request.get`, `response.json()` | `response.ok()`, `response.status()` |

Mẹo: di chuột vào hàm trong VS Code — nếu kiểu trả về là `Promise<...>` thì phải `await`.

#### 2.3.3 Kết hợp Page Object Model

```ts
// pages/LoginPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;

  constructor(private readonly page: Page) {
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto(): Promise<void> {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
  }

  async login(email: string, password: string): Promise<void> {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
    await expect(this.page).toHaveTitle('Dashboard');
  }
}
```

```ts
// tests/login.spec.ts
import { test } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test('đăng nhập CRM bằng POM', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
});
```

- Constructor **không** async (constructor không thể `await`) → chỉ tạo locator (đồng bộ) trong constructor.
- Các method thao tác là `async` và trả `Promise<void>`.
- ⚠️ Ở test, **quên `await loginPage.login(...)`** cũng gây lỗi y hệt — `async` lan truyền tới tận người gọi cuối cùng.

### 2.4 Best Practices

**Lỗi người mới / Beginner mistakes:**

```ts
// ❌ 1. await trong hàm không async → SyntaxError
function openPage(page) {
  await page.goto('/');
}
// ✅
async function openPage(page) {
  await page.goto('/');
}

// ❌ 2. Quên await khi gọi method POM
loginPage.login(user, pass);
// ✅
await loginPage.login(user, pass);

// ❌ 3. await thừa với locator (không sai nhưng gây hiểu nhầm)
const btn = await page.getByRole('button', { name: 'Login' });
// ✅
const btn = page.getByRole('button', { name: 'Login' });

// ❌ 4. Đọc text rồi so sánh tĩnh — không retry, dễ flaky
expect(await page.getByRole('heading').textContent()).toBe('Login');
// ✅ Web-first assertion có retry
await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
```

**Senior để ý / What seniors watch for:**

- Bật lint: `@typescript-eslint/no-floating-promises`, `@typescript-eslint/await-thenable`, `playwright/missing-playwright-await`. Máy bắt lỗi quên `await` tốt hơn mắt người.
- Khai báo rõ kiểu trả về `Promise<T>` cho method POM → đọc là biết phải `await`.
- `return await` trong `try` là có ý nghĩa (để `catch` bắt được lỗi); ngoài `try` thì `return promise` là đủ.
- Không dùng `waitForTimeout` để "chờ cho chắc" — đó là triệu chứng của việc chưa `await` đúng thứ cần chờ.

---

## 3. Chờ nhiều việc: for...of, forEach, Promise.all / Waiting for many tasks

### 3.1 Kiến thức nền tảng / Foundations

Ví von: em cần mua **3 món**: cà phê, bánh mì, nước cam ở 3 quầy khác nhau.

- **Tuần tự / Sequential (`for...of` + `await`)**: xếp hàng quầy 1 xong → quầy 2 → quầy 3. Tổng thời gian = cộng dồn. Dùng khi **thứ tự quan trọng** hoặc bước sau phụ thuộc bước trước.
- **Đồng thời / Concurrent (`Promise.all`)**: nhờ 3 người bạn đứng 3 quầy **cùng lúc**, chờ cả 3 về. Tổng thời gian ≈ món lâu nhất. Dùng khi các việc **độc lập**.
- **`forEach` + async**: em hét "đi mua đi!" với 3 người bạn rồi **bỏ về luôn**, không chờ ai. ❌

> **Định nghĩa / Definition**: `Promise.all(arrayOfPromises)` trả về **một** Promise, fulfilled khi **tất cả** fulfilled (giá trị là mảng kết quả **theo đúng thứ tự đầu vào**), và rejected **ngay khi một cái bất kỳ** rejected (*fail-fast*).
> *`Promise.all` resolves when all promises resolve (results in input order) and rejects as soon as any one rejects.*

| Cách / Approach | Chờ không? / Waits? | Song song? / Concurrent? | Dùng khi / Use when |
|---|---|---|---|
| `for...of` + `await` | ✅ Có, từng cái | ❌ Tuần tự | Thao tác UI trên cùng 1 page, có phụ thuộc thứ tự |
| `array.forEach(async ...)` | ❌ **Không** | Bắn đi rồi bỏ mặc | **Gần như không bao giờ** với async |
| `Promise.all([...])` | ✅ Chờ tất cả | ✅ Đồng thời | API độc lập; `waitForResponse` + `click` |
| `Promise.allSettled([...])` | ✅ Chờ tất cả, kể cả fail | ✅ | Muốn biết **tất cả** kết quả, không fail-fast |
| `Promise.race([...])` | Chờ cái **đầu tiên** settled | ✅ | Timeout tự chế, ít dùng trong test |
| `Promise.any([...])` | Chờ cái **đầu tiên thành công** | ✅ | Hiếm khi cần trong test |

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

Trong các ví dụ dưới, ta dùng hàm trợ giúp `getJson`:

```js
async function getJson(path) {
  const res = await fetch(`https://book.anhtester.com${path}`);
  if (!res.ok) throw new Error(`GET ${path} -> HTTP ${res.status}`);
  return res.json();
}
```

#### Ví dụ 1 (đơn giản): `for...of` tuần tự

```js
const paths = ['/api/book?limit=1', '/api/category-book', '/api/user?limit=1'];

console.time('sequential');
for (const path of paths) {
  const data = await getJson(path);
  console.log('Xong:', path);
}
console.timeEnd('sequential');
```

1. `for (const path of paths)` duyệt từng phần tử.
2. `await getJson(path)` — **vòng lặp dừng lại** chờ request này xong mới sang request tiếp theo.
3. `console.time/timeEnd` đo thời gian.

**Kết quả / Output** (thời gian minh họa):

```text
Xong: /api/book?limit=1
Xong: /api/category-book
Xong: /api/user?limit=1
sequential: 912ms
```

#### Ví dụ 2 (trung bình): Cái bẫy `forEach` / The forEach trap

```js
const paths = ['/api/book?limit=1', '/api/category-book', '/api/user?limit=1'];

paths.forEach(async (path) => {
  await getJson(path);
  console.log('Xong:', path);
});
console.log('Đã xong hết rồi?');   // chạy TRƯỚC!
```

1. `forEach` gọi callback cho từng phần tử nhưng **bỏ qua giá trị trả về** của callback (ở đây là Promise).
2. Nên `forEach` kết thúc ngay → `"Đã xong hết rồi?"` in ra trước.
3. Nếu một request lỗi, lỗi thành *unhandled rejection* — không `try/catch` bên ngoài nào bắt được.
4. Thứ tự "Xong:" phụ thuộc request nào về trước → **không xác định**.

**Kết quả / Output** (một lần chạy):

```text
Đã xong hết rồi?
Xong: /api/user?limit=1
Xong: /api/book?limit=1
Xong: /api/category-book
```

#### Ví dụ 3 (nâng cao): `Promise.all` qua các endpoint Book

```js
console.time('parallel');
const [booksData, categories, usersData] = await Promise.all([
  getJson('/api/book?limit=3'),
  getJson('/api/category-book'),
  getJson('/api/user?limit=1'),
]);
console.timeEnd('parallel');

console.log('Books:', booksData.list.length);
console.log('Categories có dữ liệu:', categories != null);
console.log('Users có dữ liệu:', usersData != null);
```

| Phần / Part | Giải thích (VN) | EN |
|---|---|---|
| `Promise.all([...])` | Nhận **mảng Promise** — cả 3 request đã được **bắn đi cùng lúc** khi mảng được tạo | Takes an array of already-started promises |
| `await` | Chờ **cả 3** xong | Waits for all |
| `const [a, b, c] =` | *Destructuring* mảng kết quả — **thứ tự theo đầu vào**, không theo thứ tự về | Results are in input order |
| Nếu 1 request lỗi | Cả `Promise.all` reject ngay với lỗi đó | Fail-fast |

**Kết quả / Output** (minh họa):

```text
parallel: 340ms
Books: 3
Categories có dữ liệu: true
Users có dữ liệu: true
```

> ⚠️ Cấu trúc response của `/api/category-book` và `/api/user` có thể là mảng hoặc object chứa `list` — hãy mở Swagger (`/swagger`) xem trước khi viết assertion chi tiết. Ở đây ta chỉ kiểm tra "có dữ liệu".

Bonus — `Promise.allSettled` khi muốn biết **tất cả** endpoint nào sống/chết (ví dụ smoke test health-check):

```js
const results = await Promise.allSettled(
  ['/api/book?limit=1', '/api/category-book', '/api/khong-ton-tai'].map(getJson),
);
results.forEach((r, i) => console.log(i, r.status, r.status === 'rejected' ? r.reason.message : 'ok'));
```

```text
0 fulfilled ok
1 fulfilled ok
2 rejected GET /api/khong-ton-tai -> HTTP 404
```

(Ở đây `forEach` OK vì callback **đồng bộ**.)

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

#### 3.3.1 `Promise.all` với `waitForResponse` + `click` — chống race condition

Bài toán: click menu **Customers** trên CRM, trang danh sách khách hàng dùng DataTables gọi AJAX để lấy dữ liệu bảng. Em muốn **chờ đúng response đó** rồi mới kiểm tra.

**❌ Code chưa tốt / Bad — race condition:**

```ts
await page.getByRole('link', { name: 'Customers' }).click();
const response = await page.waitForResponse((r) => r.url().includes('/admin/clients/table'));
```

Vì sao tệ: nếu response về **rất nhanh** (trước khi `waitForResponse` bắt đầu lắng nghe), em sẽ **bỏ lỡ** nó → test treo tới timeout. Lúc pass lúc fail = flaky.

**✅ Code tốt / Good — đăng ký lắng nghe TRƯỚC, rồi mới hành động:**

```ts
import { test, expect } from '@playwright/test';

test('mở danh sách Customers và chờ dữ liệu bảng', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle('Dashboard');

  const [response] = await Promise.all([
    page.waitForResponse(
      (r) => r.url().includes('/admin/clients/table') && r.status() === 200,
    ),
    page.locator('#side-menu').getByRole('link', { name: 'Customers' }).click(),
  ]);

  expect(response.ok()).toBeTruthy();
  await expect(page.locator('table#clients')).toBeVisible();
});
```

1. Trong mảng truyền cho `Promise.all`, `page.waitForResponse(...)` được **gọi trước** → bắt đầu lắng nghe ngay.
2. `click()` được gọi sau (trong cùng tích tắc) → gây ra request.
3. `await Promise.all` chờ **cả hai** xong: click hoàn tất **và** response đúng đã về.
4. `const [response]` lấy kết quả đầu tiên (của `waitForResponse`).
5. 🔎 URL `/admin/clients/table` là endpoint AJAX của DataTables trong Perfex CRM — hãy mở DevTools → tab Network để xác nhận trên phiên bản em đang test.

Cách viết tương đương (Playwright docs cũng hay dùng) — tạo Promise trước, `await` sau:

```ts
const responsePromise = page.waitForResponse((r) => r.url().includes('/admin/clients/table'));
await page.locator('#side-menu').getByRole('link', { name: 'Customers' }).click();
const response = await responsePromise;
```

Quy tắc vàng: **"Đăng ký chờ (không await) → hành động → await kết quả"**. Tuyệt đối **không** `await page.waitForResponse(...)` trước khi click — vì nó sẽ chờ mãi cho một request chưa ai gây ra.

#### 3.3.2 Chuẩn bị dữ liệu song song bằng API Book

```ts
import { test, expect } from '@playwright/test';

test('smoke: các endpoint công khai của Book đều sống', async ({ request }) => {
  const base = 'https://book.anhtester.com';
  const [books, categories, users] = await Promise.all([
    request.get(`${base}/api/book?limit=3`),
    request.get(`${base}/api/category-book`),
    request.get(`${base}/api/user?limit=1`),
  ]);

  for (const res of [books, categories, users]) {
    expect(res.ok(), `${res.url()} trả về ${res.status()}`).toBeTruthy();
  }
  const bookBody = await books.json();
  expect(bookBody.list.length).toBeGreaterThan(0);
});
```

- 3 request độc lập → `Promise.all` để nhanh hơn.
- `expect(value, message)` — tham số thứ 2 là **thông báo tùy chỉnh**, giúp biết **endpoint nào** fail.
- `for...of` với assertion đồng bộ (`toBeTruthy`) là an toàn.

#### 3.3.3 Thao tác UI nhiều phần tử — dùng `for...of`, KHÔNG dùng `forEach`/`Promise.all`

Trên **cùng một page**, các thao tác UI phải tuần tự (một con chuột, một bàn phím). Ví dụ kiểm tra từng mục menu CRM:

```ts
const menuItems = ['Dashboard', 'Customers', 'Projects', 'Tasks', 'Leads'];

// ❌ forEach: test kết thúc trước khi assertion chạy
menuItems.forEach(async (name) => {
  await expect(page.locator('#side-menu').getByRole('link', { name })).toBeVisible();
});

// ✅ for...of: chờ từng cái
for (const name of menuItems) {
  await expect(page.locator('#side-menu').getByRole('link', { name })).toBeVisible();
}
```

Với POM, method trả về nhiều thao tác cũng dùng `for...of`:

```ts
// pages/NewCustomerPage.ts
import { type Page } from '@playwright/test';

export class NewCustomerPage {
  constructor(private readonly page: Page) {}

  async fillFields(fields: Record<string, string>): Promise<void> {
    for (const [label, value] of Object.entries(fields)) {
      await this.page.getByLabel(label, { exact: true }).fill(value);
    }
  }
}

// trong test:
await newCustomerPage.fillFields({
  Company: `Auto Co ${Date.now()}`,
  City: 'Ho Chi Minh',
  'Zip Code': '700000',
});
```

### 3.4 Best Practices

**Lỗi người mới / Beginner mistakes:**

```js
// ❌ Truyền hàm thay vì Promise
await Promise.all([getJson, getJson]);
// ✅ Gọi hàm để có Promise
await Promise.all([getJson('/api/book?limit=1'), getJson('/api/category-book')]);

// ❌ await bên trong mảng → thành tuần tự, mất ý nghĩa Promise.all
await Promise.all([await getJson('/a'), await getJson('/b')]);
// ✅
await Promise.all([getJson('/a'), getJson('/b')]);

// ❌ map với async nhưng quên Promise.all → nhận mảng Promise
const lists = paths.map(async (p) => getJson(p));
// ✅
const lists = await Promise.all(paths.map((p) => getJson(p)));

// ❌ Song song nhiều click trên cùng page
await Promise.all([saveBtn.click(), cancelBtn.click()]);
// ✅ UI trên cùng page: tuần tự
await saveBtn.click();
```

**Senior để ý / What seniors watch for:**

- `Promise.all` **fail-fast**: khi 1 cái lỗi, những cái khác **vẫn chạy tiếp ngầm** (không bị hủy). Với request tạo dữ liệu, cần nghĩ tới cleanup.
- Đừng `Promise.all` hàng trăm request vào **demo dùng chung** — chia lô (batch) hoặc giới hạn đồng thời để không "DDoS" server và bị rate-limit.
- Dùng `Promise.allSettled` cho cleanup (xóa nhiều bản ghi): muốn xóa **hết được bao nhiêu thì xóa**, rồi mới báo lỗi tổng hợp.
- Mẫu `Promise.all([waitForResponse, click])` cũng áp dụng cho `waitForEvent('download')`, `waitForEvent('popup')`, `waitForURL`... — luôn **đăng ký trước, hành động sau**.

---

## 4. Module: export và import (ESM vs CommonJS) / Modules: export & import

### 4.1 Kiến thức nền tảng / Foundations

Ví von: một căn bếp lớn. Nếu mọi dụng cụ đều chất trong **một ngăn kéo**, tìm cái muỗng rất khó. **Module** giống chia bếp thành **nhiều ngăn có nhãn**: ngăn "dao", ngăn "muỗng"... Mỗi ngăn chỉ **cho mượn (export)** thứ nó muốn chia sẻ; ngăn khác **mượn (import)** đúng thứ cần.

> **Định nghĩa / Definition**: *Module* là một file JavaScript/TypeScript có phạm vi biến riêng; nó **export** những gì muốn chia sẻ và **import** những gì cần từ module khác.
> *A module is a file with its own scope that exports what it shares and imports what it needs.*

Vì sao cần trong Automation? Một framework test có thể có hàng trăm file: Page Objects, helper API, test data, fixtures... Không có module thì phải copy-paste → sửa 1 selector phải sửa 50 chỗ.

**Hai hệ thống module / Two module systems:**

| | **ES Modules (ESM)** | **CommonJS (CJS)** |
|---|---|---|
| Cú pháp export | `export`, `export default` | `module.exports = ...`, `exports.x = ...` |
| Cú pháp import | `import { x } from './a.js'` | `const { x } = require('./a')` |
| Chuẩn | Chuẩn chính thức của JavaScript (ES2015) | Cách riêng của Node.js (cũ) |
| Thời điểm nạp | Phân tích tĩnh (static), trước khi chạy | Động (runtime), khi gặp `require` |
| Top-level `await` | ✅ Có | ❌ Không |
| Node nhận diện | File `.mjs`, hoặc `"type": "module"` trong package.json | File `.cjs`, hoặc mặc định khi không có `"type": "module"` |
| Trong Playwright + TS | ✅ **Khuyên dùng** (`import { test } from '@playwright/test'`) | Vẫn chạy được, gặp ở dự án cũ |

Dễ nhầm: viết `import` trong file `.ts` **không có nghĩa** là file chạy dưới dạng ESM — TypeScript/Playwright có thể biên dịch sang CJS tùy cấu hình. Với người mới: **cứ viết `import/export`**, Playwright lo phần còn lại.

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản): Named export / import

```js
// math.js
export const VAT = 0.1;
export function addVat(price) {
  return price * (1 + VAT);
}
```

```js
// app.js
import { addVat, VAT } from './math.js';
console.log(VAT, addVat(100));
```

1. `export const VAT` — **named export**: xuất theo **tên**.
2. `export function addVat` — xuất hàm theo tên.
3. `import { addVat, VAT } from './math.js'` — phải dùng **đúng tên** trong `{ }`; đường dẫn tương đối bắt đầu bằng `./`.

**Kết quả / Output:**

```text
0.1 110.00000000000001
```

(Số lẻ là do số thực dấu phẩy động — chuyện của Bài 1/2, không phải của module.)

#### Ví dụ 2 (trung bình): Default export, đổi tên, import tất cả

```js
// bookApi.js
const BASE = 'https://book.anhtester.com';

export default async function getBooks(limit = 3) {
  const res = await fetch(`${BASE}/api/book?limit=${limit}`);
  if (!res.ok) throw new Error(`GET /api/book -> HTTP ${res.status}`);
  return (await res.json()).list;
}

export async function getCategories() {
  const res = await fetch(`${BASE}/api/category-book`);
  if (!res.ok) throw new Error(`GET /api/category-book -> HTTP ${res.status}`);
  return res.json();
}
```

```js
// main.mjs
import fetchBooks, { getCategories as loadCategories } from './bookApi.js';
import * as bookApi from './bookApi.js';

const books = await fetchBooks(2);
console.log('Books:', books.length);
console.log(typeof loadCategories, typeof bookApi.getCategories, typeof bookApi.default);
```

| Cú pháp | Ý nghĩa (VN) | EN |
|---|---|---|
| `export default` | Mỗi file **tối đa 1** default export | One default per file |
| `import fetchBooks from` | Import default: **tự đặt tên** tùy ý, không có `{}` | Name it whatever you like |
| `{ getCategories as loadCategories }` | Import named và **đổi tên** | Rename on import |
| `import * as bookApi` | Gom mọi export vào 1 object (*namespace*) | Namespace import |
| `const BASE` (không export) | **Riêng tư** trong module, file khác không thấy | Private to the module |

**Kết quả / Output:**

```text
Books: 2
function function function
```

#### Ví dụ 3 (nâng cao): Cùng module viết theo CommonJS và barrel file

```js
// bookApi.cjs — CommonJS
const BASE = 'https://book.anhtester.com';

async function getBooks(limit = 3) {
  const res = await fetch(`${BASE}/api/book?limit=${limit}`);
  if (!res.ok) throw new Error(`GET /api/book -> HTTP ${res.status}`);
  return (await res.json()).list;
}

module.exports = { getBooks };
```

```js
// main.cjs
const { getBooks } = require('./bookApi.cjs');

getBooks(1).then((books) => console.log('CJS books:', books.length));
// Không có top-level await trong CJS → dùng .then hoặc bọc trong async function
```

**Kết quả / Output:**

```text
CJS books: 1
```

**Barrel file** (file "gom hàng") — một `index` re-export nhiều module để import gọn:

```ts
// pages/index.ts
export { LoginPage } from './LoginPage';
export { CustomersPage } from './CustomersPage';
export { NewCustomerPage } from './NewCustomerPage';
```

```ts
// tests/customer.spec.ts
import { LoginPage, CustomersPage } from '../pages';
```

1. `export { X } from './X'` — re-export: không cần import rồi export lại.
2. Test chỉ cần 1 dòng import thay vì 3.
3. ⚠️ Barrel quá lớn có thể gây **import vòng (circular import)** — dùng vừa phải.

> 📌 **Lưu ý đuôi file / Extension note**: Trong ESM thuần của Node (`"type": "module"`), import tương đối **bắt buộc có đuôi** (`'./math.js'`). Nếu dự án TypeScript dùng `"module": "nodenext"` + ESM, em vẫn viết `'./LoginPage.js'` dù file thật là `LoginPage.ts`. Trong các ví dụ Playwright ở bài này, ta viết không đuôi (`'../pages/LoginPage'`) như cấu hình mặc định phổ biến của Playwright; hãy theo quy ước của dự án em.

### 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Cấu trúc thư mục gợi ý / Suggested layout:

```text
Playwright-Course/
├── pages/
│   ├── LoginPage.ts
│   ├── CustomersPage.ts
│   └── index.ts            # barrel
├── helpers/
│   ├── env.ts              # đọc biến môi trường an toàn
│   ├── data.ts             # sinh dữ liệu unique
│   └── bookApi.ts          # helper gọi API Book
└── tests/
    └── customers.spec.ts
```

**helpers/env.ts** — một nơi duy nhất đọc biến môi trường:

```ts
export function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) {
    throw new Error(`Thiếu biến môi trường ${name}. Hãy khai báo trong file .env / Missing env var ${name}`);
  }
  return value;
}

export const crmCredentials = () => ({
  email: requireEnv('CRM_USER'),
  password: requireEnv('CRM_PASSWORD'),
});
```

**helpers/data.ts:**

```ts
export const uniqueCompany = (prefix = 'Auto Co'): string => `${prefix} ${Date.now()}`;
```

**helpers/bookApi.ts** — nhận `APIRequestContext` thay vì tự tạo:

```ts
import { type APIRequestContext, expect } from '@playwright/test';

const BOOK_BASE = 'https://book.anhtester.com';

export async function getBooks(request: APIRequestContext, limit = 3) {
  const res = await request.get(`${BOOK_BASE}/api/book`, { params: { limit } });
  expect(res.ok(), `GET /api/book -> ${res.status()}`).toBeTruthy();
  const body = await res.json();
  return body.list as unknown[];
}
```

**pages/CustomersPage.ts:**

```ts
import { type Page, type Locator, expect } from '@playwright/test';

export class CustomersPage {
  readonly searchBox: Locator;
  readonly table: Locator;

  constructor(private readonly page: Page) {
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
    this.table = page.locator('table#clients');
  }

  async goto(): Promise<void> {
    await this.page.goto('https://crm.anhtester.com/admin/clients');
    await expect(this.table).toBeVisible();
  }

  async search(text: string): Promise<void> {
    await this.searchBox.fill(text);
  }
}
```

**tests/customers.spec.ts:**

```ts
import { test, expect } from '@playwright/test';
import { LoginPage, CustomersPage } from '../pages';
import { crmCredentials } from '../helpers/env';
import { uniqueCompany } from '../helpers/data';

test('tìm khách hàng không tồn tại thì bảng rỗng', async ({ page }) => {
  const { email, password } = crmCredentials();
  const loginPage = new LoginPage(page);
  const customersPage = new CustomersPage(page);

  await loginPage.goto();
  await loginPage.login(email, password);
  await customersPage.goto();
  await customersPage.search(uniqueCompany('Khong-Ton-Tai'));

  await expect(customersPage.table.getByText('No matching records found')).toBeVisible();
});
```

> 🔎 Câu thông báo bảng rỗng của DataTables có thể khác tùy ngôn ngữ cài đặt — hãy xem DOM thật để chỉnh chuỗi.

**❌ Code chưa tốt / Bad:**

```ts
// customers.spec.ts — mọi thứ trong 1 file, copy-paste khắp nơi
test('A', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.locator('#email').fill('my.account@example.com');   // hardcode tài khoản ❌
  await page.locator('#password').fill('my-secret-pass');        // ❌
  // ... 30 dòng lặp lại ở test B, C, D
});
```

**✅ Code tốt / Good:** như cấu trúc trên — selector nằm ở Page Object, credentials ở `env.ts`, dữ liệu ở `data.ts`. Đổi selector **một chỗ**, mọi test đều được cập nhật.

### 4.4 Best Practices

**Lỗi người mới / Beginner mistakes:**

| ❌ Sai / Wrong | ✅ Sửa / Fix | Lý do |
|---|---|---|
| `import LoginPage from './LoginPage'` khi file dùng `export class LoginPage` | `import { LoginPage } from './LoginPage'` | Named export phải có `{}` |
| `import { LoginPage } from 'pages/LoginPage'` | `'../pages/LoginPage'` | Thiếu `./`/`../` thì Node tìm trong `node_modules` |
| Trộn `require` và `import` trong cùng file ESM | Chọn 1 kiểu (ưu tiên `import`) | `require` không tồn tại trong ESM |
| Export biến `let` rồi sửa nó từ nhiều test | Export hàm tạo dữ liệu mới | Trạng thái dùng chung giữa test → flaky |
| Đặt `test(...)` trong file helper | Helper chỉ chứa hàm/class | Import file helper sẽ đăng ký test lạ |

**Senior để ý / What seniors watch for:**

- **Ưu tiên named export** hơn default export: đổi tên được IDE refactor toàn bộ, auto-import chính xác, tránh mỗi file đặt một tên khác cho cùng 1 thứ.
- **Module không có side effect** khi import (không login, không gọi API ở top-level). Mọi việc nằm trong hàm được gọi rõ ràng.
- Tránh **circular import** (A import B, B import A) — dấu hiệu tách module sai.
- Khi helper cần `page`/`request`, **truyền vào làm tham số** (hoặc dùng fixture — Bài 10), đừng tự tạo browser trong helper.
- Thống nhất ESM hay CJS cho toàn dự án; đừng để `tsconfig`, `package.json "type"` và cách viết import "mỗi nơi một kiểu".

---

## 5. Bắt lỗi: try...catch, throw new Error() và không nuốt lỗi / Error handling

### 5.1 Kiến thức nền tảng / Foundations

Ví von: em là **phi công**. Khi đèn cảnh báo bật:

- Phi công giỏi: **xử lý được thì xử lý**, không xử lý được thì **báo ngay cho đài kiểm soát kèm thông tin rõ ràng** ("động cơ số 2 cháy, độ cao 3000m").
- Phi công tệ: **dán băng keo che đèn cảnh báo** rồi bay tiếp. ← Đây là **nuốt lỗi (swallowing errors)**.

> **Định nghĩa / Definitions**:
> - **Exception / Ngoại lệ**: sự cố khi chạy làm gián đoạn luồng bình thường. *A runtime problem that interrupts normal flow.*
> - **`throw`**: chủ động **ném** một lỗi. *Raise an error.*
> - **`try...catch`**: chạy code trong `try`, nếu có lỗi thì nhảy vào `catch`. *Run code and handle errors that occur.*
> - **`finally`**: khối luôn chạy, dù có lỗi hay không. *Always runs.*
> - **Nuốt lỗi / Swallowing an error**: `catch` lỗi rồi **không làm gì** (hoặc chỉ `console.log`), khiến chương trình tiếp tục như chưa có gì. *Catching an error and silently ignoring it.*

Vì sao quan trọng trong Automation Testing? **Một test fail là thông tin có giá trị.** Test framework (Playwright) đánh dấu test **FAIL khi có lỗi ném ra** khỏi hàm test. Nếu em nuốt lỗi, test sẽ **PASS giả** → bug lọt lên production. Ngược lại, lỗi ném ra mà thiếu ngữ cảnh ("Timeout 30000ms exceeded") thì người debug mất cả giờ.

| Khái niệm dễ nhầm | Khác nhau thế nào |
|---|---|
| `throw new Error('x')` vs `throw 'x'` | Error có `message`, `stack`, `cause`; string thì không có stack → khó debug |
| `try/catch` vs `.catch()` | `try/catch` dùng với `await`; `.catch()` dùng với chuỗi `.then` |
| Lỗi **assertion** vs lỗi **code/môi trường** | Assertion fail = ứng dụng sai kỳ vọng (có thể là bug). Lỗi code = test viết sai / môi trường hỏng |
| `catch` + rethrow vs `catch` + nuốt | Rethrow: thêm ngữ cảnh rồi **vẫn fail**. Nuốt: **che giấu** lỗi |
| `finally` vs `afterEach` | `finally` dọn dẹp trong 1 hàm; `afterEach` dọn dẹp sau mỗi test (Bài 8/10) |

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

```js
try {
  // code có thể lỗi / code that may throw
} catch (error) {
  // xử lý hoặc ném lại / handle or rethrow
} finally {
  // luôn chạy / always runs
}
```

1. `try { }` — vùng "được bảo vệ".
2. `catch (error)` — nhận đối tượng lỗi. Trong TypeScript, `error` có kiểu `unknown` → cần kiểm tra `error instanceof Error` trước khi dùng `.message`.
3. `finally { }` — tùy chọn; dùng để dọn dẹp (đóng file, xóa dữ liệu test).

#### Ví dụ 1 (đơn giản): throw và catch

```js
function checkPassword(pw) {
  if (pw.length < 6) {
    throw new Error('Mật khẩu phải có ít nhất 6 ký tự / Password must be >= 6 chars');
  }
  return 'OK';
}

try {
  console.log(checkPassword('abc'));
  console.log('Dòng này không chạy');
} catch (error) {
  console.log('Bắt được lỗi:', error.message);
} finally {
  console.log('Kiểm tra xong');
}
```

1. `throw new Error(...)` dừng hàm ngay, nhảy ra ngoài tìm `catch` gần nhất.
2. Dòng `'Dòng này không chạy'` bị bỏ qua.
3. `catch` nhận `error`, đọc `error.message`.
4. `finally` luôn chạy.

**Kết quả / Output:**

```text
Bắt được lỗi: Mật khẩu phải có ít nhất 6 ký tự / Password must be >= 6 chars
Kiểm tra xong
```

(Quy tắc min 6 ký tự giống API `POST /api/register` của Book.)

#### Ví dụ 2 (trung bình): try/catch với await và fetch

```js
async function getBookSafely(path) {
  try {
    const res = await fetch(`https://book.anhtester.com${path}`);
    if (!res.ok) {
      throw new Error(`HTTP ${res.status} khi gọi ${path}`);
    }
    return await res.json();
  } catch (error) {
    console.error('[getBookSafely]', error.message);
    throw error;          // ✅ ném lại — không nuốt
  }
}

try {
  await getBookSafely('/api/book?limit=3');
  console.log('Lần 1: OK');
  await getBookSafely('/api/khong-ton-tai');
  console.log('Lần 2: OK');
} catch (error) {
  console.log('Caller nhận lỗi:', error.message);
}
```

1. Lỗi mạng (fetch reject) **và** lỗi HTTP (ta tự throw) đều rơi vào `catch`.
2. `return await res.json()` — có `await` **trong `try`** để lỗi parse JSON cũng được `catch` bắt.
3. `throw error` — log xong thì **ném lại**, người gọi vẫn biết có lỗi.

**Kết quả / Output:**

```text
Lần 1: OK
[getBookSafely] HTTP 404 khi gọi /api/khong-ton-tai
Caller nhận lỗi: HTTP 404 khi gọi /api/khong-ton-tai
```

#### Ví dụ 3 (nâng cao): Custom Error và `cause` — rethrow kèm ngữ cảnh

```js
class ApiError extends Error {
  constructor(message, { status, url, cause } = {}) {
    super(message, { cause });
    this.name = 'ApiError';
    this.status = status;
    this.url = url;
  }
}

async function getJson(path) {
  const url = `https://book.anhtester.com${path}`;
  let res;
  try {
    res = await fetch(url);
  } catch (networkError) {
    throw new ApiError(`Không kết nối được tới ${url}`, { url, cause: networkError });
  }
  if (!res.ok) {
    throw new ApiError(`GET ${path} trả về ${res.status}`, { status: res.status, url });
  }
  return res.json();
}

try {
  await getJson('/api/book/khong-ton-tai-123');
} catch (error) {
  if (error instanceof ApiError && error.status === 404) {
    console.log('404 là kỳ vọng cho id sai:', error.message);
  } else {
    throw error;   // lỗi không lường trước → ném tiếp
  }
}
```

| Dòng | Giải thích (VN) | EN |
|---|---|---|
| `class ApiError extends Error` | Lỗi tùy chỉnh, mang thêm `status`, `url` | Custom error type |
| `super(message, { cause })` | `cause` (ES2022) giữ **lỗi gốc** — không mất stack ban đầu | Keep the original error |
| `this.name = 'ApiError'` | Tên hiển thị trong stack trace | Name in stack trace |
| Bọc riêng `fetch` | Chỉ bắt **lỗi mạng**, biến thành ApiError có ngữ cảnh | Narrow try block |
| `error instanceof ApiError && status === 404` | Chỉ xử lý **đúng loại lỗi mình mong đợi** | Handle only expected errors |
| `else throw error` | Mọi lỗi khác **không được nuốt** | Rethrow the rest |

**Kết quả / Output** (giả sử id không tồn tại trả 404 — hãy kiểm tra Swagger, API có thể trả 400 cho id sai định dạng):

```text
404 là kỳ vọng cho id sai: GET /api/book/khong-ton-tai-123 trả về 404
```

### 5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

#### 5.3.1 ❌ Nuốt lỗi → test PASS giả

```ts
import { test, expect } from '@playwright/test';

test('tạo customer - BAD', async ({ page }) => {
  try {
    await page.goto('https://crm.anhtester.com/admin/clients/client');
    await page.getByLabel('Company').fill(`Auto Co ${Date.now()}`);
    await page.getByRole('button', { name: 'Save' }).click();
    await expect(page.getByText('Customer added successfully')).toBeVisible();
  } catch (e) {
    console.log('Có lỗi nhưng thôi kệ', e);   // ❌ nuốt lỗi → test xanh
  }
});
```

Vì sao tệ: assertion fail ném lỗi → bị `catch` nuốt → hàm test kết thúc bình thường → Playwright báo **PASSED**. Report xanh, nhưng chức năng hỏng.

👉 **Quy tắc**: trong test, **mặc định KHÔNG cần try/catch**. Cứ để lỗi bay ra, Playwright sẽ fail test, chụp screenshot/trace và in stack trace.

#### 5.3.2 ✅ try/catch rethrow kèm ngữ cảnh trong Page Object

Khi một method POM gồm nhiều bước, lỗi gốc của Playwright (ví dụ `Timeout 5000ms exceeded waiting for getByLabel('Company')`) thiếu ngữ cảnh **nghiệp vụ**. Ta thêm ngữ cảnh rồi **ném lại**:

```ts
// pages/NewCustomerPage.ts
import { type Page, expect } from '@playwright/test';

export class NewCustomerPage {
  constructor(private readonly page: Page) {}

  async goto(): Promise<void> {
    await this.page.goto('https://crm.anhtester.com/admin/clients/client');
  }

  async createCustomer(company: string): Promise<void> {
    try {
      await this.page.getByLabel('Company', { exact: true }).fill(company);
      await this.page.getByRole('button', { name: 'Save' }).first().click();
      await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
    } catch (error) {
      throw new Error(
        `Tạo customer "${company}" thất bại tại URL ${this.page.url()} / Failed to create customer`,
        { cause: error },
      );
    }
  }
}
```

1. `try` bao **đúng phần** nghiệp vụ "tạo customer".
2. `catch (error)` — **không nuốt**, mà `throw new Error(...)` mới.
3. Message chứa **dữ liệu đầu vào** (`company`) và **trạng thái** (`page.url()`) → đọc report là hiểu.
4. `{ cause: error }` giữ nguyên lỗi gốc của Playwright (có locator, call log) để debug sâu.
5. 🔎 Sau khi Save, Perfex thường chuyển sang `/admin/clients/client/{id}` — hãy kiểm tra URL thật để chỉnh regex. Có thể có nhiều nút "Save" trên trang nên dùng `.first()`; tốt hơn là thu hẹp phạm vi vào `form` khi đã xem DOM.

Test dùng nó + **dọn dẹp bằng `finally`**:

```ts
import { test } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { NewCustomerPage } from '../pages/NewCustomerPage';

test('tạo customer mới với tên unique', async ({ page }) => {
  const company = `Auto Co ${Date.now()}`;
  const loginPage = new LoginPage(page);
  const newCustomer = new NewCustomerPage(page);

  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);

  await newCustomer.goto();
  try {
    await newCustomer.createCustomer(company);
  } finally {
    // Dọn dẹp luôn chạy, kể cả khi tạo thất bại một nửa / cleanup always runs
    // await customersPage.deleteByName(company);  (viết ở bài tập)
  }
});
```

- `try...finally` **không có `catch`**: lỗi vẫn bay ra (test fail) nhưng cleanup vẫn chạy. Đây là cách dùng try **hợp lệ nhất** trong test.

#### 5.3.3 Khi nào được phép bắt và "xử lý" lỗi? / When is it OK to handle?

Chỉ khi lỗi đó là **một nhánh hợp lệ đã biết** của ứng dụng. Ví dụ: banner cookie/thông báo **có thể** xuất hiện hoặc không. Thay vì try/catch quanh `click`, Playwright có công cụ tốt hơn:

```ts
// ❌ dùng try/catch làm điều kiện rẽ nhánh
try {
  await page.getByRole('button', { name: 'Accept' }).click({ timeout: 2000 });
} catch {}

// ✅ Playwright 1.42+: tự xử lý overlay khi nó xuất hiện
await page.addLocatorHandler(page.getByRole('button', { name: 'Accept' }), async (btn) => {
  await btn.click();
});
```

Với API, kiểm tra status code **là assertion**, không phải try/catch. Book có `POST /api/status` trả về đúng mã em yêu cầu — rất hợp để luyện:

```ts
import { test, expect } from '@playwright/test';

test('Playwright request KHÔNG throw khi gặp 500', async ({ request }) => {
  const res = await request.post('https://book.anhtester.com/api/status', { data: { code: 500 } });
  expect(res.status()).toBe(500);     // không cần try/catch
});
```

Lưu ý: `request.get/post` của Playwright mặc định **không ném lỗi** với 4xx/5xx (giống `fetch`). Nếu muốn nó tự ném, dùng option `failOnStatusCode: true`.

### 5.4 Best Practices

**Lỗi người mới / Beginner mistakes:**

```ts
// ❌ 1. catch rỗng
try { await doSomething(); } catch {}
// ✅ Không bắt nữa, hoặc bắt rồi ném lại có ngữ cảnh
await doSomething();

// ❌ 2. Ném string
throw 'Login failed';
// ✅
throw new Error('Login failed: vẫn ở trang /admin/authentication');

// ❌ 3. Mất lỗi gốc khi bọc
catch (e) { throw new Error('Có lỗi'); }
// ✅
catch (e) { throw new Error('Tạo customer thất bại', { cause: e }); }

// ❌ 4. try/catch không bắt được promise không await
try { page.click('#save'); } catch (e) { /* không bao giờ vào đây */ }
// ✅
try { await page.locator('#save').click(); } catch (e) { /* ... */ throw e; }

// ❌ 5. Dùng error.message mà không kiểm tra kiểu (TS strict: error là unknown)
catch (error) { console.log(error.message); }
// ✅
catch (error) {
  const msg = error instanceof Error ? error.message : String(error);
  throw new Error(`Bước X lỗi: ${msg}`, { cause: error });
}
```

**Senior để ý / What seniors watch for:**

- **Fail fast, fail loud, fail with context**: thông điệp lỗi trả lời được *ai — làm gì — với dữ liệu nào — ở đâu*.
- `try` càng **hẹp** càng tốt; chỉ bao quanh đoạn có lỗi mà em thực sự có thể thêm giá trị.
- Không dùng try/catch để điều khiển luồng (control flow) trong test — test phải **xác định (deterministic)**. Nếu UI có 2 trạng thái hợp lệ, hãy dùng assertion/`addLocatorHandler`/`locator.or()`.
- Với thông báo assertion, ưu tiên tham số `message` của `expect(value, 'message')` hoặc `test.step('...')` — báo cáo đẹp hơn mà không cần try/catch.
- Lỗi trong `finally` sẽ **che** lỗi gốc của `try` → code cleanup nên tự an toàn (ví dụ `Promise.allSettled`).

---

## 6. Tổng kết / Summary

| Chủ đề / Topic | Nhớ 1 câu / One-liner |
|---|---|
| Promise | "Thẻ rung" — kết quả sẽ có trong tương lai: pending → fulfilled/rejected |
| async/await | `async` trả Promise; `await` chờ Promise. Playwright: **hầu như dòng nào cũng `await`** |
| Quên await | Không báo lỗi ngay, cho kết quả sai im lặng hoặc PASS giả → bật lint |
| for...of / forEach / Promise.all | Tuần tự: `for...of`. Song song độc lập: `Promise.all`. `forEach` + async: **tránh** |
| waitForResponse + click | Đăng ký chờ **trước**, hành động **sau**, `Promise.all` để chờ cả hai |
| Module | Named `export`/`import`, ESM là chuẩn; tách pages/helpers/data |
| Error handling | Không nuốt lỗi; `throw new Error(msg, { cause })`; `try...finally` để cleanup |

---

## 7. Bài tập và phỏng vấn / Practice & interview

- 👉 [Bài tập thực hành / Practice exercises](./bai-tap.md)
- 👉 [Câu hỏi phỏng vấn & tình huống / Interview questions & scenarios](./phong-van.md)
