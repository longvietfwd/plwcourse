# Bài 7 — Kiểu dữ liệu, type, interface và class trong TypeScript / Types, type aliases, interfaces and classes in TypeScript

> Bài này giúp bạn chuyển từ JavaScript (Bài 1–6) sang **TypeScript** — ngôn ngữ mà hầu hết framework Playwright chuyên nghiệp đang dùng.
> *This lesson moves you from JavaScript (Lessons 1–6) to TypeScript — the language most professional Playwright frameworks use.*

## Mục lục / Table of contents

- [1. TypeScript là gì và vì sao Automation dùng TypeScript / What TypeScript is and why automation uses it](#1-typescript-là-gì-và-vì-sao-automation-dùng-typescript--what-typescript-is-and-why-automation-uses-it)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Cú pháp và cách sử dụng / Syntax & usage](#12-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#13-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [1.4 Best Practices](#14-best-practices)
- [2. Chạy file .ts bằng Node.js và kiểm tra kiểu bằng `npx tsc --noEmit` / Running .ts with Node.js and type-checking with tsc](#2-chạy-file-ts-bằng-nodejs-và-kiểm-tra-kiểu-bằng-npx-tsc---noemit--running-ts-with-nodejs-and-type-checking-with-tsc)
  - [2.1 Kiến thức nền tảng / Foundations](#21-kiến-thức-nền-tảng--foundations)
  - [2.2 Cú pháp và cách sử dụng / Syntax & usage](#22-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#23-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [2.4 Best Practices](#24-best-practices)
- [3. Chú thích kiểu cho biến, mảng, Object, hàm và khi nào tránh `any` / Type annotations and avoiding any](#3-chú-thích-kiểu-cho-biến-mảng-object-hàm-và-khi-nào-tránh-any--type-annotations-and-avoiding-any)
  - [3.1 Kiến thức nền tảng / Foundations](#31-kiến-thức-nền-tảng--foundations)
  - [3.2 Cú pháp và cách sử dụng / Syntax & usage](#32-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#33-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [3.4 Best Practices](#34-best-practices)
- [4. `type` và `interface` — đặt tên cho kiểu dữ liệu / Naming your types](#4-type-và-interface--đặt-tên-cho-kiểu-dữ-liệu--naming-your-types)
  - [4.1 Kiến thức nền tảng / Foundations](#41-kiến-thức-nền-tảng--foundations)
  - [4.2 Cú pháp và cách sử dụng / Syntax & usage](#42-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#43-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [4.4 Best Practices](#44-best-practices)
- [5. `class` trong TypeScript: `private`, `readonly`, constructor viết gọn / Classes](#5-class-trong-typescript-private-readonly-constructor-viết-gọn--classes)
  - [5.1 Kiến thức nền tảng / Foundations](#51-kiến-thức-nền-tảng--foundations)
  - [5.2 Cú pháp và cách sử dụng / Syntax & usage](#52-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#53-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [5.4 Best Practices](#54-best-practices)
- [6. Tổng hợp: một mini-framework có kiểu / Putting it all together](#6-tổng-hợp-một-mini-framework-có-kiểu--putting-it-all-together)
- [7. Tóm tắt / Summary](#7-tóm-tắt--summary)
- [Bài tập và phỏng vấn / Practice & interview](#bài-tập-và-phỏng-vấn--practice--interview)

> 💡 **Quy ước / Conventions:** Mọi đoạn code trong bài là **tài liệu minh họa** (documentation samples). Khi một lệnh in ra kết quả, phần `// Output:` hoặc khối "Kết quả / Result" cho biết bạn sẽ thấy gì.
> Thông tin đăng nhập CRM luôn đọc từ `process.env.CRM_USER` / `process.env.CRM_PASSWORD` — không bao giờ viết thẳng vào code.

---

## 1. TypeScript là gì và vì sao Automation dùng TypeScript / What TypeScript is and why automation uses it

### 1.1 Kiến thức nền tảng / Foundations

#### TypeScript là gì? / What is TypeScript?

**TypeScript (TS)** là JavaScript **cộng thêm hệ thống kiểu tĩnh** (static type system). Bạn viết JavaScript như bình thường, rồi thêm "nhãn" cho biết mỗi biến/tham số/giá trị trả về **phải là loại dữ liệu gì**. Một công cụ gọi là **trình biên dịch / type checker (`tsc`)** đọc các nhãn đó và **báo lỗi trước khi chạy**.

*TypeScript is JavaScript plus a static type system: you annotate what kind of data each value must be, and the compiler (`tsc`) reports mistakes before the code runs.*

**Ví dụ đời thường / Daily-life analogy:** Hãy tưởng tượng một kho hàng.

- **JavaScript** giống kho hàng **không dán nhãn thùng**: thùng nào cũng nhận, đến lúc mở ra (lúc chạy test) mới biết bên trong là sách hay là... gạch. 🧱
- **TypeScript** giống kho hàng **có nhãn và có người kiểm tra ở cửa**: thùng ghi "Sách" mà bên trong là gạch → bị chặn ngay ở cửa (lúc viết code), chưa kịp vào kho.

Điều quan trọng nhất cần nhớ:

> 🔑 **Kiểu dữ liệu của TypeScript bị XÓA khi chạy.** Trình duyệt và Node.js chỉ chạy JavaScript. TypeScript chỉ giúp bạn **lúc viết và lúc kiểm tra code**, không thay đổi hành vi lúc chạy.
> *TypeScript types are erased at runtime — they help while writing/checking code, they do not change runtime behavior.*

```ts
// Code TypeScript / TypeScript source
const price: number = 120000;

// Sau khi xóa kiểu, thứ thực sự chạy là / What actually runs after type erasure:
// const price = 120000;
```

#### Vì sao Automation Testing dùng TypeScript? / Why automation testing uses TypeScript

Code automation có những đặc điểm khiến TypeScript cực kỳ đáng giá:

1. **Test chạy chậm và tốn tiền.** Một bộ test UI có thể chạy 20–60 phút trên CI. Nếu lỗi gõ nhầm `custmer.compnay` chỉ lộ ra ở phút thứ 45 thì rất phí. TypeScript báo lỗi đó **ngay khi bạn gõ** (gạch đỏ trong VS Code).
2. **Dữ liệu test và API response có cấu trúc phức tạp.** Một khách hàng CRM có hơn 10 trường (company, vat, phone, website, city, ...). Kiểu dữ liệu đóng vai trò **tài liệu sống** (living documentation): nhìn `interface Customer` là biết cần những gì.
3. **Page Object Model (POM) có nhiều class, nhiều method.** Khi đổi tên method `login()` thành `loginAs()`, TypeScript chỉ ra **mọi chỗ** cần sửa. Refactor (tái cấu trúc) an toàn hơn rất nhiều.
4. **Autocomplete (gợi ý code) cho API của Playwright.** Gõ `page.` là VS Code liệt kê `getByRole`, `getByLabel`, ... kèm tham số đúng. Người mới học nhanh hơn, ít tra cứu hơn.
5. **Playwright hỗ trợ TypeScript "out of the box".** `npm init playwright@latest` mặc định tạo project TypeScript; Playwright Test tự chuyển đổi file `.ts` khi chạy, không cần cấu hình build.

*Why automation teams choose TS: catch mistakes before slow test runs, document complex test data/API shapes, refactor Page Objects safely, get autocomplete for Playwright's API, and Playwright supports TS out of the box.*

#### Phân biệt khái niệm dễ nhầm / Commonly confused concepts

| Khái niệm / Concept | Ý nghĩa / Meaning | Khi nào xảy ra / When |
|---|---|---|
| **Type checking** (kiểm tra kiểu) | Đọc code, so khớp kiểu, báo lỗi. Không chạy code. | Khi gõ trong VS Code, khi chạy `npx tsc --noEmit` |
| **Transpiling / Type stripping** (chuyển đổi / xóa kiểu) | Biến `.ts` thành JavaScript chạy được (xóa nhãn kiểu). **Không** kiểm tra kiểu. | Khi Node.js / Playwright chạy file `.ts` |
| **Runtime validation** (kiểm tra lúc chạy) | Code JavaScript thật sự kiểm tra dữ liệu (`typeof`, `Array.isArray`, ...). | Khi test đang chạy, ví dụ kiểm tra API response |
| **Compile-time error** | Lỗi do `tsc` báo, chưa chạy code | Trước khi chạy |
| **Runtime error** | Lỗi khi code đang chạy (`TypeError: Cannot read properties of undefined`) | Trong lúc chạy |

| | JavaScript | TypeScript |
|---|---|---|
| Đuôi file / Extension | `.js` | `.ts` |
| Kiểu dữ liệu / Types | Động (dynamic), chỉ biết lúc chạy | Tĩnh (static), kiểm tra trước khi chạy + vẫn động lúc chạy |
| Phát hiện lỗi gõ nhầm thuộc tính | Lúc chạy (hoặc không bao giờ — trả về `undefined`) | Lúc viết code |
| Autocomplete | Hạn chế, đoán | Chính xác |
| Cần bước kiểm tra kiểu? | Không | Có (`tsc`) — nên chạy trong CI |

> ⚠️ **Hiểu lầm phổ biến / Common misconception:** "Dùng TypeScript rồi thì dữ liệu từ API chắc chắn đúng kiểu." — **Sai.** TypeScript không nhìn thấy dữ liệu lúc chạy. Nếu server trả về `price: "abc"`, code vẫn nhận `"abc"`. Muốn chắc chắn, bạn phải **kiểm tra lúc chạy** (xem [mục 3](#3-chú-thích-kiểu-cho-biến-mảng-object-hàm-và-khi-nào-tránh-any--type-annotations-and-avoiding-any) và [mục 6](#6-tổng-hợp-một-mini-framework-có-kiểu--putting-it-all-together)).

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

Cú pháp cốt lõi của TypeScript là **dấu hai chấm + tên kiểu** đặt sau tên biến/tham số:

```text
let   tenBien : KieuDuLieu = giaTri ;
^^^   ^^^^^^^ ^^^^^^^^^^^^   ^^^^^^
 1       2         3            4
```

1. Từ khóa khai báo (`let`/`const`) — giống JavaScript.
2. Tên biến.
3. **Chú thích kiểu / type annotation** — phần TypeScript thêm vào: `: string`, `: number`, ...
4. Giá trị — phải khớp với kiểu ở (3).

**Ví dụ 1 (đơn giản) — cùng một lỗi, JS vs TS / Same bug, JS vs TS**

```js
// login-data.js (JavaScript)
const user = { email: 'tester@example.com', password: 'secret' };
console.log(user.emial); // gõ nhầm "emial" / typo
```

Kết quả / Result:

```text
undefined
```

JavaScript **không báo lỗi** — chỉ lặng lẽ trả về `undefined`. Test sau đó điền ô email bằng `undefined` và fail ở một chỗ khó hiểu.

```ts
// login-data.ts (TypeScript)
const user = { email: 'tester@example.com', password: 'secret' };
console.log(user.emial);
```

Kết quả khi kiểm tra kiểu / Type-check result:

```text
login-data.ts:2:18 - error TS2551: Property 'emial' does not exist on type '{ email: string; password: string; }'. Did you mean 'email'?
```

| Dòng / Line | Giải thích / Explanation |
|---|---|
| 1 | TypeScript **tự suy luận kiểu** (type inference) `{ email: string; password: string }` từ giá trị — bạn không cần viết kiểu. |
| 2 | Truy cập `emial` → TS biết object không có thuộc tính này và **gợi ý** `email`. |

**Ví dụ 2 (trung bình) — sai kiểu tham số / Wrong argument type**

```ts
function waitSeconds(seconds: number): number {
  return seconds * 1000;
}

console.log(waitSeconds(3));    // Output: 3000
console.log(waitSeconds('3'));  // ❌ lỗi kiểm tra kiểu
```

```text
error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
```

| Dòng | Giải thích |
|---|---|
| 1 | `seconds: number` — tham số bắt buộc là số. `): number` — hàm trả về số. |
| 2 | Nhân với 1000 để đổi giây ra mili-giây. |
| 5 | Gọi đúng kiểu → in `3000`. |
| 6 | Truyền chuỗi `'3'` → TS chặn. Trong JS thuần, `'3' * 1000` vẫn ra `3000` một cách "may mắn", nhưng `'3' + 1000` sẽ ra `'31000'` — loại bug rất khó tìm. |

**Ví dụ 3 (nâng cao) — autocomplete và refactor trong Page Object**

```ts
import type { Page } from '@playwright/test';

export class CustomersPage {
  constructor(private readonly page: Page) {}

  async open(): Promise<void> {
    await this.page.goto('/admin/clients');
  }
}

// Ở file test / In a test file:
// const customers = new CustomersPage(page);
// await customers.opne();   // ❌ TS2551: Property 'opne' does not exist ... Did you mean 'open'?
```

| Dòng | Giải thích |
|---|---|
| 1 | `import type` — chỉ nhập **kiểu** `Page` (không có giá trị lúc chạy). |
| 4 | Constructor viết gọn (parameter property) — tạo thuộc tính `this.page`. Học kỹ ở [mục 5](#5-class-trong-typescript-private-readonly-constructor-viết-gọn--classes). |
| 6 | `Promise<void>` — hàm `async` không trả về giá trị gì. |
| 7 | Gõ `this.page.` → VS Code gợi ý `goto`, `getByRole`, ... nhờ kiểu `Page`. |
| 12 | Gõ sai tên method → bị bắt ngay, không phải đợi chạy test. |

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Tình huống: bạn viết test tạo khách hàng trên CRM https://crm.anhtester.com. Dữ liệu test được truyền qua nhiều hàm.

❌ **Code chưa tốt / Bad** — JavaScript, không có kiểu:

```js
// customer.spec.js
const { test, expect } = require('@playwright/test');

const customer = { compnay: `Auto Co ${Date.now()}`, phone: 909123456 }; // gõ nhầm + phone là số

test('create customer', async ({ page }) => {
  await page.goto('/admin/clients/client');
  await page.getByLabel('Company').fill(customer.company); // undefined → lỗi lúc chạy
  await page.getByLabel('Phone').fill(customer.phone);      // fill() cần string → lỗi lúc chạy
});
```

Vấn đề: hai lỗi chỉ lộ ra **khi test chạy** (sau khi đã đăng nhập, mở trang, ...). Thông báo lỗi kiểu `locator.fill: value: expected string, got undefined` khiến người mới khó hiểu.

✅ **Code tốt / Good** — TypeScript, có kiểu:

```ts
// customer.spec.ts
import { test, expect } from '@playwright/test';

interface NewCustomer {
  company: string;
  phone: string; // số điện thoại là chuỗi (có thể có số 0 đầu, dấu +)
}

const customer: NewCustomer = {
  company: `Auto Co ${Date.now()}`,
  phone: '0909123456',
};

test('create customer', async ({ page }) => {
  await page.goto('/admin/clients/client');
  await page.getByLabel('Company').fill(customer.company);
  await page.getByLabel('Phone').fill(customer.phone);
  await page.getByRole('button', { name: 'Save' }).click();
  await expect(page).toHaveURL(/\/admin\/clients\/client\/\d+/);
});
```

Vì sao tốt hơn / Why better:

- Nếu gõ `compnay` hoặc để `phone: 909123456`, VS Code gạch đỏ ngay; `npx tsc --noEmit` trong CI cũng fail **trước khi** tốn thời gian chạy browser.
- `interface NewCustomer` là tài liệu: người mới vào team nhìn là biết dữ liệu cần gì.
- (Test này giả định đã đăng nhập bằng `storageState` hoặc `beforeEach` — xem [mục 5.3](#53-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage). Ví dụ đầy đủ có dọn dẹp dữ liệu ở [mục 6](#6-tổng-hợp-một-mini-framework-có-kiểu--putting-it-all-together).)

### 1.4 Best Practices

**Lỗi người mới hay gặp / Beginner mistakes**

1. **Nghĩ rằng TS kiểm tra dữ liệu lúc chạy.**
   ```ts
   const body = (await response.json()) as { price: number }; // ❌ chỉ là "lời hứa", không kiểm tra
   ```
   Sửa: nhận về `unknown` rồi kiểm tra thật (mục 3, mục 6).
2. **Đổi đuôi `.js` → `.ts` rồi rải `any` khắp nơi cho hết lỗi.** Khi đó TypeScript không giúp được gì. Sửa: khai báo kiểu thật, bật `"strict": true`.
3. **Chỉ dựa vào gạch đỏ của VS Code.** VS Code chỉ kiểm tra file đang mở. Sửa: chạy `npx tsc --noEmit` cho cả project (mục 2).

**Senior chú ý điều gì / What seniors watch for**

- `"strict": true` trong `tsconfig.json` là bắt buộc với project mới.
- Có bước `tsc --noEmit` trong CI (Playwright **không** kiểm tra kiểu khi chạy test).
- Ranh giới giữa **dữ liệu tin cậy** (do mình tạo) và **dữ liệu không tin cậy** (API, file JSON/CSV, biến môi trường) — dữ liệu không tin cậy phải được kiểm tra lúc chạy.

**Tối ưu & bảo trì / Optimization & maintainability**

- Để TypeScript **tự suy luận** (inference) ở biến cục bộ; viết kiểu rõ ràng ở **ranh giới** (tham số hàm, giá trị trả về public, dữ liệu dùng chung).
- Gom các kiểu dùng chung vào một chỗ (ví dụ `types/crm.ts`, `types/book.ts`).

---

## 2. Chạy file .ts bằng Node.js và kiểm tra kiểu bằng `npx tsc --noEmit` / Running .ts with Node.js and type-checking with tsc

### 2.1 Kiến thức nền tảng / Foundations

Có **hai việc khác nhau** khi làm việc với file `.ts`, và người mới hay nhầm chúng là một:

1. **Chạy / Run** — biến TypeScript thành JavaScript rồi thực thi.
2. **Kiểm tra kiểu / Type-check** — đọc toàn bộ code và báo lỗi kiểu.

*Running a .ts file and type-checking it are two separate jobs, done by different tools.*

**Ví dụ đời thường:** Chạy code giống **lái xe**; kiểm tra kiểu giống **đăng kiểm xe**. Xe chưa đăng kiểm vẫn có thể nổ máy và chạy (có thể gặp nạn trên đường). Node.js "lái" được file `.ts` mà **không đăng kiểm**.

#### Node.js chạy trực tiếp file `.ts` — "type stripping"

Từ **Node.js 22.18+** và **Node.js 24** (và 23.6+), Node có tính năng **type stripping** (xóa kiểu) được **bật mặc định**: bạn gõ `node file.ts` là chạy được. Node làm việc rất đơn giản: **thay các chú thích kiểu bằng khoảng trắng** rồi chạy phần JavaScript còn lại.

*Node.js 22.18+ / 24 can run `.ts` files directly by stripping type annotations (replacing them with whitespace). It does NOT type-check.*

Hệ quả quan trọng:

| Node type stripping... | Ý nghĩa |
|---|---|
| **Không kiểm tra kiểu** / does not type-check | Code sai kiểu vẫn chạy (có thể ra kết quả sai). |
| **Không đọc `tsconfig.json`** / ignores tsconfig | Các tùy chọn như `strict`, `paths` không có tác dụng khi chạy bằng Node. |
| **Chỉ hỗ trợ cú pháp "xóa được"** / erasable syntax only | Cú pháp nào sinh ra code JavaScript lúc chạy thì **không** được hỗ trợ ở chế độ mặc định. |
| Import file khác cần **đuôi `.ts`** | `import { x } from './helper.ts'` (không phải `./helper`). |
| Không xử lý file `.ts` trong `node_modules` | Thư viện phải được publish dưới dạng JavaScript. |

**Cú pháp KHÔNG được hỗ trợ ở chế độ mặc định (strip-only) / Not supported in strip-only mode:**

| Cú pháp / Syntax | Vì sao không xóa được / Why not erasable |
|---|---|
| `enum Role { Admin, Staff }` | Sinh ra một object thật lúc chạy |
| `namespace Utils { export const x = 1 }` (có code bên trong) | Sinh ra code đóng gói lúc chạy |
| **Parameter properties** `constructor(private page: Page) {}` | Sinh ra lệnh gán `this.page = page` lúc chạy |
| `import x = require('...')`, `export =` | Cú pháp module riêng của TS |

Muốn dùng các cú pháp này khi chạy bằng Node, bạn có hai lựa chọn:

- Thêm cờ `--experimental-transform-types`: `node --experimental-transform-types file.ts` (Node sẽ chuyển đổi thật sự, vẫn **không** kiểm tra kiểu).
- Dùng công cụ bên ngoài như **`tsx`**: `npx tsx file.ts` (chuyển đổi đầy đủ, cũng **không** kiểm tra kiểu).

> ℹ️ Tùy phiên bản Node, khi chạy file `.ts` bạn có thể thấy dòng `ExperimentalWarning: Type Stripping is an experimental feature...`. Đó là cảnh báo, không phải lỗi.

#### Còn Playwright Test thì sao? / What about Playwright Test?

`npx playwright test` có **bộ chuyển đổi riêng** (transform) nên nó chạy được cả `enum` và parameter properties, import không cần đuôi `.ts`. Nhưng — giống Node — **Playwright cũng không kiểm tra kiểu**. Test có lỗi kiểu vẫn chạy.

#### `npx tsc --noEmit` — "đăng kiểm"

`tsc` là trình biên dịch chính thức của TypeScript. Cờ `--noEmit` nghĩa là **chỉ kiểm tra, không sinh ra file `.js`** nào. Đây là cách chuẩn để kiểm tra kiểu toàn bộ project.

*`tsc --noEmit` type-checks the whole project using tsconfig.json and writes no output files.*

| Công cụ / Tool | Chạy code? | Kiểm tra kiểu? | Đọc tsconfig? | Hỗ trợ enum / parameter properties? |
|---|---|---|---|---|
| `node file.ts` (22.18+/24) | ✅ | ❌ | ❌ | ❌ (cần `--experimental-transform-types`) |
| `node --experimental-transform-types file.ts` | ✅ | ❌ | ❌ | ✅ |
| `npx tsx file.ts` | ✅ | ❌ | một phần (paths, ...) | ✅ |
| `npx playwright test` | ✅ (test) | ❌ | một phần (paths) | ✅ |
| `npx tsc --noEmit` | ❌ | ✅ | ✅ | ✅ (kiểm tra được) |
| VS Code | ❌ | ✅ (file đang mở) | ✅ | ✅ |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

```text
node  hello.ts                         → chạy (xóa kiểu)
node  --experimental-transform-types app.ts → chạy cả enum/parameter properties
npx   tsc  --noEmit                    → kiểm tra kiểu cả project theo tsconfig.json
npx   tsc  --noEmit  hello.ts          → kiểm tra 1 file (⚠️ bỏ qua tsconfig.json!)
```

| Phần / Part | Ý nghĩa |
|---|---|
| `node` | Runtime Node.js. Kiểm tra phiên bản bằng `node -v` (cần ≥ 22.18). |
| `npx` | Chạy công cụ đã cài trong `node_modules` của project (hoặc tải tạm). |
| `tsc` | TypeScript compiler (gói `typescript`). |
| `--noEmit` | Không ghi file output; chỉ báo lỗi. Exit code `0` = không lỗi, khác `0` = có lỗi. |

**Ví dụ 1 (đơn giản) — chạy file `.ts` bằng Node**

```ts
// hello.ts
const learner: string = 'Lan';
const lesson: number = 7;
console.log(`Xin chào ${learner}, đây là Bài ${lesson}`);
```

```powershell
node hello.ts
```

Kết quả / Result:

```text
Xin chào Lan, đây là Bài 7
```

| Dòng | Giải thích |
|---|---|
| 2 | `: string` bị Node thay bằng khoảng trắng → `const learner = 'Lan';` |
| 3 | `: number` cũng bị xóa. |
| 4 | Phần còn lại là JavaScript thuần, chạy bình thường. |

**Ví dụ 2 (trung bình) — Node chạy được code SAI KIỂU, `tsc` thì bắt được**

```ts
// total.ts
function sum(a: number, b: number): number {
  return a + b;
}
const fromCsv = '5';           // dữ liệu đọc từ file CSV luôn là chuỗi
console.log(sum(fromCsv, 10)); // sai kiểu
```

```powershell
node total.ts
```

```text
510
```

Node **không phàn nàn gì** và in ra `510` (nối chuỗi `'5' + 10`) — sai hoàn toàn!

```powershell
npx tsc --noEmit total.ts
```

```text
total.ts:6:17 - error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.

6 console.log(sum(fromCsv, 10));
                  ~~~~~~~

Found 1 error in total.ts:6
```

| Dòng | Giải thích |
|---|---|
| 2 | Khai báo `a`, `b` là số. |
| 5 | `fromCsv` được suy luận là `string`. |
| 6 | Node xóa kiểu rồi chạy → `'5' + 10 = '510'`. `tsc` so khớp kiểu và báo `TS2345`. |

Bài học: **chạy được ≠ đúng kiểu**. Sửa: `sum(Number(fromCsv), 10)` → `15`.

**Ví dụ 3 (nâng cao) — cú pháp không xóa được: `enum` và parameter properties**

```ts
// role.ts
enum Role {
  Admin = 'admin',
  Staff = 'staff',
}

class Account {
  constructor(private readonly email: string, public role: Role) {}
  describe(): string {
    return `${this.email} (${this.role})`;
  }
}

console.log(new Account('qa@example.com', Role.Admin).describe());
```

```powershell
node role.ts
```

```text
SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode
```

(Thông báo chính xác có thể khác một chút giữa các phiên bản Node.)

```powershell
node --experimental-transform-types role.ts
# hoặc / or
npx tsx role.ts
```

```text
qa@example.com (admin)
```

Phiên bản **"xóa được"** (erasable) — chạy được bằng `node role.ts` không cần cờ:

```ts
// role-erasable.ts
const Role = { Admin: 'admin', Staff: 'staff' } as const;      // thay enum
type Role = (typeof Role)[keyof typeof Role];                     // 'admin' | 'staff'

class Account {
  private readonly email: string;                                 // khai báo thuộc tính rõ ràng
  public role: Role;
  constructor(email: string, role: Role) {
    this.email = email;
    this.role = role;
  }
  describe(): string {
    return `${this.email} (${this.role})`;
  }
}

console.log(new Account('qa@example.com', Role.Admin).describe()); // Output: qa@example.com (admin)
```

| Dòng | Giải thích |
|---|---|
| 2 | Object thường + `as const` → các giá trị thành hằng chuỗi chỉ-đọc. Đây là JavaScript hợp lệ sau khi xóa `as const`. |
| 3 | `type Role` lấy ra hợp (union) các giá trị: `'admin' \| 'staff'`. Cùng tên `Role` cho cả giá trị và kiểu là hợp lệ. |
| 6–7 | Khai báo thuộc tính trong thân class (chỉ là kiểu → xóa được). |
| 8–11 | Gán thủ công trong constructor — thay cho parameter properties. |

#### `tsconfig.json` gợi ý / Suggested tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["**/*.ts"]
}
```

| Tùy chọn | Ý nghĩa |
|---|---|
| `strict` | Bật toàn bộ kiểm tra nghiêm ngặt (`noImplicitAny`, `strictNullChecks`, ...). |
| `noEmit` | Mặc định không sinh file — `npx tsc` tương đương `npx tsc --noEmit`. |
| `skipLibCheck` | Bỏ qua kiểm tra file `.d.ts` của thư viện → nhanh hơn. |
| `types: ["node"]` | Cho phép dùng `process.env`, ... (cần gói `@types/node`). |

Nếu dự án muốn **mọi file chạy được bằng `node file.ts`**, thêm (TypeScript 5.8+):

```json
"erasableSyntaxOnly": true,
"verbatimModuleSyntax": true,
"allowImportingTsExtensions": true
```

- `erasableSyntaxOnly` — `tsc` báo lỗi nếu bạn dùng `enum`, `namespace`, parameter properties.
- `verbatimModuleSyntax` — bắt buộc dùng `import type` cho import chỉ chứa kiểu (Node xóa nguyên dòng `import type`).
- `allowImportingTsExtensions` — cho phép viết `import './helper.ts'` (chỉ dùng được khi có `noEmit`).

> 💡 Với project **Playwright**, bạn thường **không cần** `erasableSyntaxOnly` vì Playwright tự chuyển đổi. Hãy chọn một phong cách và thống nhất trong team.

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Playwright chạy test **dù có lỗi kiểu**. Vì vậy quy trình đúng là: **kiểm tra kiểu trước, chạy test sau**.

❌ **Code chưa tốt / Bad** — chỉ chạy test, không kiểm tra kiểu:

```json
{
  "scripts": {
    "test": "playwright test"
  }
}
```

```ts
// login.spec.ts — có lỗi kiểu nhưng Playwright vẫn chạy
import { test, expect } from '@playwright/test';

test('login', async ({ page }) => {
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER); // string | undefined
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle(/Dashboard/);
});
```

Nếu CI quên cấu hình biến môi trường, `fill(undefined)` sẽ fail lúc chạy với thông báo khó hiểu. `tsc` lẽ ra đã cảnh báo: `TS2345: Argument of type 'string | undefined' is not assignable to parameter of type 'string'`.

✅ **Code tốt / Good** — kiểm tra kiểu là một bước riêng, và xử lý `undefined` rõ ràng:

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "test": "playwright test",
    "test:ci": "tsc --noEmit && playwright test"
  }
}
```

```ts
// utils/env.ts
export function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) {
    throw new Error(`Thiếu biến môi trường / Missing env var: ${name}`);
  }
  return value; // TS biết chắc ở đây value là string
}
```

```ts
// login.spec.ts
import { test, expect } from '@playwright/test';
import { requireEnv } from './utils/env';

test('login', async ({ page }) => {
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(requireEnv('CRM_USER'));
  await page.getByLabel('Password').fill(requireEnv('CRM_PASSWORD'));
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveURL(/\/admin\/?$/);
  await expect(page).toHaveTitle(/Dashboard/);
});
```

| Điểm | Giải thích |
|---|---|
| `"test:ci"` | Trong `package.json`, `&&` nghĩa là: chỉ chạy test khi `tsc` thành công (exit code 0). |
| `requireEnv` | Thu hẹp kiểu `string \| undefined` → `string`, và báo lỗi **rõ nghĩa** nếu thiếu biến. |
| Import `./utils/env` không có đuôi | Hợp lệ trong Playwright (Playwright tự phân giải). Nếu muốn chạy file đó bằng `node` trực tiếp thì phải viết `./utils/env.ts`. |

### 2.4 Best Practices

**Lỗi người mới hay gặp / Beginner mistakes**

1. **`npx tsc --noEmit login.spec.ts`** (truyền tên file) → `tsc` **bỏ qua `tsconfig.json`**, dùng cấu hình mặc định (không strict, không `types`) → kết quả khác hẳn. Sửa: chạy `npx tsc --noEmit` **không kèm tên file** ở thư mục gốc project.
2. **Quên `--noEmit`** khi tsconfig không có `"noEmit": true` → `tsc` sinh ra hàng loạt file `.js` cạnh file `.ts`, Playwright có thể chạy trùng. Sửa: luôn dùng `--noEmit` hoặc đặt `"noEmit": true`.
3. **Dùng `enum`/parameter properties rồi chạy `node file.ts`** → `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX`. Sửa: dùng object `as const`, khai báo thuộc tính thủ công, hoặc chạy bằng `--experimental-transform-types`/`tsx`.
4. **`import { Page } from '@playwright/test'` trong file chạy bằng Node** — `Page` chỉ là kiểu. Sửa: `import type { Page } from '@playwright/test'`.

**Senior chú ý / Seniors watch for**

- CI có bước `tsc --noEmit` **riêng** và chạy **trước** test (fail nhanh, rẻ).
- Phiên bản Node được ghim (`.nvmrc`, `engines` trong `package.json`) để mọi người cùng hành vi type stripping.
- Không trộn lẫn phong cách: hoặc toàn bộ "erasable" (+ `erasableSyntaxOnly`), hoặc dùng công cụ chuyển đổi đầy đủ.

**Tối ưu / Optimization**

- `skipLibCheck: true` giảm đáng kể thời gian `tsc`.
- `tsc --noEmit --watch` khi đang code để thấy lỗi ngay khi lưu file.

---

## 3. Chú thích kiểu cho biến, mảng, Object, hàm và khi nào tránh `any` / Type annotations and avoiding any

### 3.1 Kiến thức nền tảng / Foundations

**Chú thích kiểu (type annotation)** là cách bạn nói với TypeScript: "giá trị này phải có hình dạng như thế này".

*A type annotation declares the expected shape of a value so the compiler can verify every use of it.*

**Ví dụ đời thường:** Như **ổ cắm điện** — ổ 2 chấu chỉ cắm được phích 2 chấu. Kiểu dữ liệu là "hình dạng ổ cắm"; giá trị phải khớp hình dạng đó.

#### Các kiểu cơ bản / Primitive types

| Kiểu / Type | Ví dụ giá trị | Dùng trong Automation |
|---|---|---|
| `string` | `'Login'`, `` `Co ${Date.now()}` `` | Selector text, URL, dữ liệu form |
| `number` | `30_000`, `3.5` | Timeout, giá tiền, số dòng bảng |
| `boolean` | `true`, `false` | Cờ `isActive`, `rememberMe` |
| `null` / `undefined` | `null`, `undefined` | Giá trị "chưa có" |
| `string[]` hoặc `Array<string>` | `['VIP', 'Wholesale']` | Danh sách nhóm khách hàng |
| `[string, number]` (tuple) | `['admin', 200]` | Cặp giá trị có thứ tự cố định |
| `'admin' \| 'staff'` (union of literals) | `'admin'` | Giới hạn giá trị hợp lệ |
| `unknown` | bất kỳ | Dữ liệu chưa kiểm tra (API, JSON) |
| `any` | bất kỳ | ⚠️ Tắt kiểm tra kiểu — hạn chế dùng |
| `void` | (không trả về) | Hàm không return |
| `never` | (không bao giờ xảy ra) | Hàm luôn `throw` |

#### Suy luận kiểu / Type inference

TypeScript **tự đoán kiểu** từ giá trị khởi tạo. Bạn **không cần** viết kiểu ở mọi nơi:

```ts
const timeout = 5000;     // TS suy luận: 5000 (hằng) — kiểu number literal
let baseUrl = 'https://crm.anhtester.com'; // TS suy luận: string
```

*Type inference: TypeScript deduces types from initial values, so you only annotate where it adds value.*

#### `any` vs `unknown` — khác biệt quan trọng nhất / The most important distinction

| | `any` | `unknown` |
|---|---|---|
| Ý nghĩa | "Tắt kiểm tra kiểu, tin tôi đi" | "Tôi chưa biết đây là gì, phải kiểm tra trước" |
| Gán bất kỳ giá trị vào? | ✅ | ✅ |
| Gọi `.prop`, `.method()` trực tiếp? | ✅ (không kiểm tra gì) | ❌ phải thu hẹp kiểu trước |
| Gán sang biến kiểu khác? | ✅ (lây lan âm thầm) | ❌ (chỉ gán sang `unknown`/`any`) |
| An toàn? | ❌ | ✅ |
| Ví dụ đời thường | Cho người lạ vào nhà không xem giấy tờ | Bảo vệ kiểm tra CMND rồi mới cho vào |

*`any` disables checking and spreads silently; `unknown` accepts anything but forces you to check (narrow) before use. Prefer `unknown` for untrusted data.*

**Thu hẹp kiểu (narrowing)** — dùng câu lệnh kiểm tra lúc chạy để TypeScript hiểu kiểu hẹp hơn: `typeof x === 'string'`, `Array.isArray(x)`, `x instanceof Error`, `'key' in obj`, `x !== null`.

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
// Biến / Variables
let name: string = 'Lan';

// Mảng / Arrays
const groups: string[] = ['VIP'];
const prices: Array<number> = [100, 200];

// Object (kiểu nội tuyến / inline object type)
const user: { email: string; age?: number } = { email: 'a@b.c' };

// Hàm / Functions
function add(a: number, b: number = 0): number { return a + b; }
const greet = (who: string): string => `Hi ${who}`;
async function load(): Promise<string> { return 'ok'; }
```

| Cú pháp | Ý nghĩa |
|---|---|
| `: string` | Chú thích kiểu cho biến |
| `string[]` / `Array<number>` | Hai cách viết mảng — tương đương nhau |
| `{ email: string; age?: number }` | Object có `email` bắt buộc, `age` **tùy chọn** (dấu `?`, kiểu thực là `number \| undefined`) |
| `(a: number, b: number = 0)` | Tham số có kiểu; `b` có giá trị mặc định nên khi gọi có thể bỏ qua |
| `): number` | Kiểu giá trị trả về |
| `Promise<string>` | Hàm `async` trả về `Promise` bọc kiểu `string` |

**Ví dụ 1 (đơn giản) — biến và mảng**

```ts
const company: string = 'Anh Tester Co';
let rowCount: number = 0;
const isActive: boolean = true;
const groups: string[] = ['VIP', 'Wholesale'];

rowCount = rowCount + groups.length;
console.log(company, rowCount, isActive, groups);
// Output: Anh Tester Co 2 true [ 'VIP', 'Wholesale' ]

groups.push(123);   // ❌ TS2345: Argument of type 'number' is not assignable to parameter of type 'string'.
rowCount = '5';     // ❌ TS2322: Type 'string' is not assignable to type 'number'.
```

| Dòng | Giải thích |
|---|---|
| 1–3 | Ba biến primitive có kiểu rõ ràng. (Thực tế có thể bỏ kiểu vì TS tự suy luận.) |
| 4 | Mảng chỉ chứa chuỗi. |
| 6 | `groups.length` là `number` → cộng hợp lệ. |
| 10 | Đẩy số vào mảng chuỗi → lỗi. |
| 11 | Gán chuỗi cho biến số → lỗi. |

**Ví dụ 2 (trung bình) — Object, thuộc tính tùy chọn, hàm**

```ts
function formatCustomer(c: { company: string; city?: string }): string {
  const city = c.city ?? 'N/A';
  return `${c.company} - ${city}`;
}

console.log(formatCustomer({ company: 'Alpha' }));
// Output: Alpha - N/A
console.log(formatCustomer({ company: 'Beta', city: 'Hà Nội' }));
// Output: Beta - Hà Nội
console.log(formatCustomer({ compnay: 'Gamma' }));
// ❌ TS2561: Object literal may only specify known properties, but 'compnay' does not exist in type '{ company: string; city?: string; }'. Did you mean to write 'company'?
```

| Dòng | Giải thích |
|---|---|
| 1 | Tham số `c` là object có `company` bắt buộc, `city` tùy chọn; hàm trả về `string`. |
| 2 | `c.city` có kiểu `string \| undefined`; `??` thay `undefined` bằng `'N/A'` → `city` là `string`. |
| 6, 8 | Gọi hợp lệ, kết quả như comment. |
| 10 | **Excess property check** — object viết trực tiếp có thuộc tính lạ → TS bắt lỗi gõ nhầm. |

**Ví dụ 3 (nâng cao) — `any` vs `unknown` với dữ liệu JSON**

```ts
const raw = '{"name":"Clean Code","price":"120000"}'; // price là CHUỖI!

// ❌ Với any: TS không kiểm tra gì
const a: any = JSON.parse(raw);
const totalA: number = a.price * 2 + 1000;     // không báo lỗi
console.log(a.price.toFixed(2));                // 💥 Runtime: TypeError: a.price.toFixed is not a function

// ✅ Với unknown: bắt buộc kiểm tra
const u: unknown = JSON.parse(raw);
// console.log(u.price);                        // ❌ TS18046: 'u' is of type 'unknown'.

function readPrice(value: unknown): number {
  if (typeof value === 'object' && value !== null && 'price' in value) {
    const price = value.price;                  // kiểu: unknown
    if (typeof price === 'number') return price;
    if (typeof price === 'string' && price.trim() !== '' && !Number.isNaN(Number(price))) {
      return Number(price);
    }
  }
  throw new Error(`Giá không hợp lệ / Invalid price: ${JSON.stringify(value)}`);
}

console.log(readPrice(u) * 2); // Output: 240000
```

| Dòng | Giải thích |
|---|---|
| 1 | Giả lập API trả `price` dạng chuỗi — chuyện rất hay gặp. |
| 4 | `JSON.parse` trả về `any`. Gán vào `a: any` → mọi thao tác đều "hợp lệ" với TS. |
| 5 | `'120000' * 2` vẫn ra số nhờ JS tự ép kiểu — bug bị che giấu. |
| 6 | `toFixed` không tồn tại trên chuỗi → **crash lúc chạy**, TS không cảnh báo. |
| 9 | Gán vào `unknown` — TS bắt bạn kiểm tra trước khi dùng. |
| 10 | Truy cập trực tiếp → lỗi `TS18046`. |
| 13 | Ba điều kiện thu hẹp: là object, không phải `null`, có khóa `price`. |
| 14 | Sau khi thu hẹp, `value.price` có kiểu `unknown` (TS 4.9+ hiểu `'price' in value`). |
| 15–18 | Xử lý cả hai trường hợp số và chuỗi-số; còn lại thì `throw`. |
| 20 | Lỗi có thông điệp rõ ràng thay vì `TypeError` khó hiểu. |

**Khi nào tránh `any` / When to avoid any** — gần như luôn luôn. Các trường hợp tạm chấp nhận:

- Đang chuyển dần project JS → TS (tạm thời, kèm comment `// TODO`).
- Thư viện cũ không có kiểu (thay vào đó nên tự viết file `.d.ts`).

Trong mọi trường hợp "chưa biết kiểu", hãy dùng **`unknown`** rồi thu hẹp.

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Trong Playwright, `await response.json()` trả về **`Promise<any>`**. Đây là "cửa sau" để `any` lọt vào code test. Hãy chặn nó ngay.

❌ **Code chưa tốt / Bad**

```ts
import { test, expect } from '@playwright/test';

test('book list', async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/api/book?limit=5&page=1');
  const data = await res.json();          // any
  expect(data.items.length).toBe(5);      // 💥 TypeError: Cannot read properties of undefined (reading 'length')
});
```

Response thật có dạng `{ "list": [...], ... }`, không có `items`. Vì `data` là `any`, TypeScript **không thể** cảnh báo; test chỉ crash lúc chạy với lỗi khó hiểu.

✅ **Code tốt / Good**

```ts
import { test, expect } from '@playwright/test';

function getList(body: unknown): unknown[] {
  if (typeof body === 'object' && body !== null && 'list' in body && Array.isArray(body.list)) {
    return body.list;
  }
  throw new Error(`Response không có mảng "list": ${JSON.stringify(body).slice(0, 200)}`);
}

test('book list returns at most 5 items', async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/api/book', {
    params: { limit: 5, page: 1 },
  });
  expect(res.ok()).toBeTruthy();

  const body: unknown = await res.json();   // chặn any ngay tại ranh giới
  const list = getList(body);
  expect(list.length).toBeLessThanOrEqual(5);
});
```

| Điểm | Giải thích |
|---|---|
| `const body: unknown` | Gán `any` vào biến `unknown` → từ đây TS bắt buộc kiểm tra. |
| `getList` | Kiểm tra lúc chạy; lỗi có thông điệp rõ (in 200 ký tự đầu của body). |
| `params` | Playwright tự ghép query string `?limit=5&page=1`. |
| `toBeLessThanOrEqual(5)` | Không giả định dữ liệu demo luôn đủ 5 cuốn. |

### 3.4 Best Practices

**Lỗi người mới / Beginner mistakes**

| ❌ Sai | ✅ Sửa | Vì sao |
|---|---|---|
| `let x;` (không kiểu, không giá trị) | `let x: string \| undefined;` hoặc khởi tạo luôn | Tránh `any` ngầm định |
| `function f(data) {}` | `function f(data: Customer) {}` | Strict báo `TS7006: Parameter 'data' implicitly has an 'any' type.` |
| `const n = el as any as number` | Kiểm tra thật bằng `typeof` | Ép kiểu 2 lần = nói dối compiler |
| `user!.email` khắp nơi | `if (!user) throw ...` | `!` (non-null assertion) tắt kiểm tra null |
| `phone: number` | `phone: string` | SĐT có số 0 đầu, dấu `+`, khoảng trắng |
| `const ids: Array<any>` | `const ids: number[]` | `any[]` mất hết lợi ích |

**Senior chú ý / Seniors watch for**

- Mọi dữ liệu từ "bên ngoài" (API, JSON, CSV, `process.env`, `page.evaluate`) đi vào code dưới dạng `unknown` và được **kiểm tra một lần, ở một chỗ**.
- Không dùng `as` để "sửa" lỗi compiler — `as` chỉ là lời hứa, không có kiểm tra.
- Bật `noUncheckedIndexedAccess` khi team đã quen: `arr[0]` có kiểu `T | undefined`, buộc xử lý mảng rỗng.
- Kiểu trả về rõ ràng cho hàm/method public (`Promise<void>`, `Promise<Customer>`), giúp đọc code và tránh vô tình đổi API.

**Tối ưu & bảo trì**

- Union literal (`'admin' | 'staff'`) thay cho `string` khi tập giá trị nhỏ và cố định — autocomplete + bắt lỗi chính tả.
- `readonly string[]` cho mảng dữ liệu test không được phép bị sửa.

---

## 4. `type` và `interface` — đặt tên cho kiểu dữ liệu / Naming your types

### 4.1 Kiến thức nền tảng / Foundations

Ở mục 3, ta viết kiểu nội tuyến `{ company: string; city?: string }`. Khi kiểu đó dùng ở 10 file, viết lại 10 lần vừa dài vừa dễ lệch nhau. Giải pháp: **đặt tên cho kiểu**.

- **`type` (type alias / bí danh kiểu)** — đặt tên cho **bất kỳ kiểu nào**: object, union, tuple, primitive, hàm...
- **`interface` (giao diện)** — đặt tên cho **hình dạng của object** (và có thể được class `implements`).

*`type` gives a name to any type expression; `interface` declares a named object shape that can be extended and implemented.*

**Ví dụ đời thường:** `interface`/`type` giống **bản thiết kế mẫu đơn** (form template) — "mẫu đơn khách hàng gồm: Tên công ty (bắt buộc), Số điện thoại (không bắt buộc)...". Mỗi khách hàng cụ thể là **một tờ đơn đã điền**.

Lưu ý: `type` và `interface` **chỉ tồn tại lúc viết code** — bị xóa hoàn toàn khi chạy (là cú pháp "xóa được", Node chạy bình thường).

| Tiêu chí / Criterion | `type` | `interface` |
|---|---|---|
| Mô tả object | ✅ | ✅ |
| Union `'a' \| 'b'`, tuple, primitive | ✅ | ❌ |
| Mở rộng / Extend | `&` (intersection) | `extends` (thông báo lỗi dễ đọc hơn) |
| Khai báo trùng tên → tự gộp (declaration merging) | ❌ báo lỗi trùng | ✅ tự gộp |
| Class `implements` | ✅ (nếu là kiểu object) | ✅ |
| Utility types (`Partial<T>`, `Pick`, `Omit`) | ✅ | ✅ (kết quả là `type`) |

**Quy tắc thực tế (đa số team dùng):** dùng `interface` cho **hình dạng object** (dữ liệu, contract của class); dùng `type` cho **union, tuple, kiểu phái sinh** (`Partial<...>`, `Omit<...>`). Quan trọng nhất là **thống nhất** trong project.

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
type TenKieu = <bất kỳ biểu thức kiểu>;

interface TenInterface {
  thuocTinh: Kieu;          // bắt buộc
  tuyChon?: Kieu;           // tùy chọn
  readonly chiDoc: Kieu;    // chỉ đọc
  phuongThuc(x: Kieu): KieuTraVe;
}

interface Con extends Cha { them: Kieu; }
type Con2 = Cha & { them: Kieu };
```

**Ví dụ 1 (đơn giản) — interface cho dữ liệu khách hàng CRM**

```ts
interface Customer {
  company: string;
  phone?: string;
  website?: string;
  city?: string;
}

const c1: Customer = { company: 'Alpha Ltd', city: 'Đà Nẵng' };
const c2: Customer = { phone: '0909123456' };
// ❌ TS2741: Property 'company' is missing in type '{ phone: string; }' but required in type 'Customer'.

console.log(c1.company); // Output: Alpha Ltd
```

| Dòng | Giải thích |
|---|---|
| 1–6 | Khai báo hình dạng `Customer`. Chỉ `company` bắt buộc — khớp với form CRM (Company là trường required). |
| 8 | Hợp lệ — có `company`. |
| 9 | Thiếu `company` → TS báo `TS2741`. |
| 12 | Truy cập an toàn, có autocomplete. |

**Ví dụ 2 (trung bình) — `type` cho union, `extends` và utility types**

```ts
type Status = 'active' | 'inactive';
type HttpMethod = 'GET' | 'POST' | 'PATCH' | 'DELETE';

interface BaseEntity {
  readonly id: number;
  createdAt: string;
}

interface CustomerRecord extends BaseEntity {
  company: string;
  status: Status;
}

type NewCustomerInput = Omit<CustomerRecord, 'id' | 'createdAt'>; // dữ liệu khi TẠO: chưa có id
type CustomerUpdate = Partial<NewCustomerInput>;                    // khi CẬP NHẬT: trường nào cũng tùy chọn

const input: NewCustomerInput = { company: 'Beta', status: 'active' };
const patch: CustomerUpdate = { status: 'inactive' };
const wrong: CustomerUpdate = { status: 'deleted' };
// ❌ TS2322: Type '"deleted"' is not assignable to type 'Status | undefined'.

console.log(input, patch);
// Output: { company: 'Beta', status: 'active' } { status: 'inactive' }
```

| Dòng | Giải thích |
|---|---|
| 1–2 | `type` + union literal: chỉ chấp nhận đúng các chuỗi liệt kê. `interface` không làm được điều này. |
| 4–7 | Interface gốc; `readonly id` — không được gán lại sau khi tạo. |
| 9–12 | `extends` — `CustomerRecord` có đủ `id`, `createdAt`, `company`, `status`. |
| 14 | `Omit<T, K>` — bỏ các khóa `K` khỏi `T`. Tái sử dụng thay vì viết lại. |
| 15 | `Partial<T>` — mọi thuộc tính thành tùy chọn. |
| 19 | `'deleted'` không thuộc `Status` → lỗi. |

**Ví dụ 3 (nâng cao) — interface cho Page Object, discriminated union cho kết quả**

```ts
interface LoginCredentials {
  email: string;
  password: string;
}

// "Hợp đồng" mà mọi trang đăng nhập phải tuân theo
interface LoginPageContract {
  goto(): Promise<void>;
  login(credentials: LoginCredentials): Promise<void>;
}

// Discriminated union: trường "ok" phân biệt 2 nhánh
type ApiResult<T> =
  | { ok: true; data: T }
  | { ok: false; status: number; message: string };

function describe<T>(result: ApiResult<T>): string {
  if (result.ok) {
    return `Thành công: ${JSON.stringify(result.data)}`;   // TS biết có result.data
  }
  return `Lỗi ${result.status}: ${result.message}`;         // TS biết có status, message
}

console.log(describe({ ok: true, data: { id: 1 } }));
// Output: Thành công: {"id":1}
console.log(describe({ ok: false, status: 404, message: 'Not Found' }));
// Output: Lỗi 404: Not Found
```

| Dòng | Giải thích |
|---|---|
| 1–4 | Interface dữ liệu đăng nhập. |
| 7–10 | Interface mô tả **method** — class `LoginPage` sẽ `implements` nó (mục 5). |
| 13–15 | `type` **generic** `<T>` (kiểu tham số hóa): `T` là kiểu của `data`, do người dùng chọn. Union 2 nhánh. |
| 17–22 | Kiểm tra `result.ok` → TS tự **thu hẹp** sang đúng nhánh, nên truy cập `data` hoặc `status` đều an toàn. |

### 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Tình huống: nhiều test cần dữ liệu khách hàng CRM. Ta tạo kiểu dùng chung + một **factory** (hàm tạo dữ liệu) có kiểu.

❌ **Code chưa tốt / Bad** — object rời rạc, không kiểu, lặp lại:

```ts
// test A
const data = { company: 'Test Co', phone: '0909', webiste: 'https://a.com' }; // gõ nhầm, không ai biết
// test B
const data2 = { Company: 'Test Co 2', city: 'HCM' };                          // sai hoa/thường
```

Không có "nguồn sự thật" (single source of truth); mỗi test tự đặt tên trường; trùng tên công ty giữa các lần chạy trên site demo dùng chung.

✅ **Code tốt / Good**

```ts
// types/crm.ts
export interface Customer {
  company: string;
  vat?: string;
  phone?: string;
  website?: string;
  address?: string;
  city?: string;
  state?: string;
  zip?: string;
}

export type CustomerOverrides = Partial<Customer>;
```

```ts
// data/customer-factory.ts
import type { Customer, CustomerOverrides } from '../types/crm';

export function buildCustomer(overrides: CustomerOverrides = {}): Customer {
  const stamp = Date.now();
  return {
    company: `PW Auto ${stamp}`,
    phone: '0909123456',
    website: `https://pw-auto-${stamp}.example.com`,
    city: 'Ho Chi Minh',
    ...overrides,
  };
}
```

```ts
// tests/customer-data.spec.ts
import { test, expect } from '@playwright/test';
import { buildCustomer } from '../data/customer-factory';

test('factory builds unique, typed customers', () => {
  const a = buildCustomer();
  const b = buildCustomer({ city: 'Ha Noi' });
  expect(a.company).toMatch(/^PW Auto \d+$/);
  expect(b.city).toBe('Ha Noi');
  // buildCustomer({ webiste: 'x' }); // ❌ TS2561 ... Did you mean to write 'website'?
});
```

| Điểm | Giải thích |
|---|---|
| `interface Customer` | Một nơi duy nhất mô tả dữ liệu form "New Customer" (Company, VAT, Phone, Website, Address, City, State, Zip). |
| `Partial<Customer>` | Test chỉ ghi đè trường mình quan tâm. |
| `...overrides` | Spread đặt **cuối** để ghi đè giá trị mặc định. |
| `Date.now()` | Dữ liệu duy nhất trên site demo dùng chung. |
| `import type` | Chỉ nhập kiểu — rõ ý đồ, và tương thích khi chạy bằng Node. |

Dùng dữ liệu này để điền form UI: xem [mục 6](#6-tổng-hợp-một-mini-framework-có-kiểu--putting-it-all-together).

### 4.4 Best Practices

**Lỗi người mới / Beginner mistakes**

1. **Khai báo `interface` trùng tên ở 2 file "global"** → bị gộp ngầm (declaration merging), thuộc tính lạ xuất hiện. Sửa: luôn `export` kiểu từ module và `import` khi dùng.
2. **Dùng `interface` cho union** → không được:
   ```ts
   interface Role = 'admin' | 'staff'; // ❌ cú pháp sai
   type Role = 'admin' | 'staff';      // ✅
   ```
3. **Đánh dấu mọi trường là `?` "cho an toàn"** → mất kiểm tra; mọi chỗ dùng phải xử lý `undefined`. Sửa: chỉ đánh `?` cho trường thực sự tùy chọn; dùng `Partial<T>` cho trường hợp riêng (ví dụ overrides).
4. **Đặt tên kiểu kiểu Hungarian** `ICustomer`, `TCustomer` — không phải quy ước TS hiện đại. Sửa: `Customer`, `CustomerOverrides`.

**Senior chú ý / Seniors watch for**

- Tách **kiểu đầu vào (input)** và **kiểu bản ghi (record)**: `NewCustomerInput` (không có `id`) khác `CustomerRecord` (có `id`, `createdAt`). Dùng `Omit`/`Pick` để không lặp.
- Kiểu cho API response phải được **xác nhận lúc chạy** (type guard / thư viện schema như Zod) — `interface` một mình không đủ.
- `readonly` cho trường không được thay đổi (`id`).
- Dùng `satisfies` khi muốn vừa kiểm tra vừa giữ kiểu hẹp:
  ```ts
  const ROUTES = { login: '/admin/authentication', customers: '/admin/clients' } satisfies Record<string, string>;
  // ROUTES.login vẫn có autocomplete, và lỗi gõ ROUTES.logn bị bắt
  ```

**Tối ưu & bảo trì**

- Một thư mục `types/` theo domain (`crm.ts`, `book.ts`).
- Ưu tiên phái sinh kiểu (`Omit`, `Partial`, `Pick`) thay vì sao chép — đổi 1 chỗ, mọi chỗ cập nhật.

---

## 5. `class` trong TypeScript: `private`, `readonly`, constructor viết gọn / Classes

### 5.1 Kiến thức nền tảng / Foundations

Ở Bài 5 bạn đã học `class` trong JavaScript. TypeScript thêm cho class:

1. **Kiểu cho thuộc tính và method** — `email: string`, `login(): Promise<void>`.
2. **Access modifiers (từ khóa phạm vi truy cập)**: `public` (mặc định), `private` (chỉ trong class), `protected` (trong class và class con).
3. **`readonly`** — chỉ gán được khi khai báo hoặc trong constructor.
4. **Parameter properties (constructor viết gọn)** — khai báo + gán thuộc tính ngay trong tham số constructor.
5. **`implements`** — class cam kết tuân theo một `interface`.

*TypeScript classes add typed members, access modifiers (public/private/protected), readonly, parameter properties and `implements`.*

**Ví dụ đời thường:** Một class `LoginPage` giống **chiếc máy ATM**. Khách hàng chỉ thấy các nút công khai (`public`: `login()`); dây điện và két tiền bên trong là `private` — khách không được chạm vào. Số serial của máy là `readonly` — gắn lúc sản xuất, không đổi.

#### TypeScript `private` vs JavaScript `#private`

Đây là điểm dễ nhầm nhất:

| | `private x` (TypeScript) | `#x` (JavaScript, ES2022) |
|---|---|---|
| Ai kiểm tra? | Chỉ **compiler** (lúc viết code) | **Runtime** (JS engine) |
| Sau khi xóa kiểu | Thành thuộc tính **bình thường**, ai cũng truy cập được | Vẫn **thực sự riêng tư** |
| Lách được bằng `obj['x']` / `as any`? | ✅ Lách được | ❌ Không thể (`SyntaxError` nếu viết `obj.#x` ngoài class) |
| Hiện trong `JSON.stringify`, `console.log`, `Object.keys`? | ✅ Có | ❌ Không (stringify / keys); `console.log` của Node có thể hiển thị nhưng không truy cập được |
| Là cú pháp "xóa được" (Node strip-only)? | ✅ (khi khai báo trong thân class) | ✅ (là JavaScript thật) |
| Dùng với parameter properties? | ✅ `constructor(private page: Page)` | ❌ không có cú pháp tương đương |
| Phổ biến trong Page Object Playwright | Rất phổ biến | Ít hơn, nhưng an toàn hơn |

*TS `private` is a compile-time check only (erased at runtime); JS `#private` is enforced by the runtime.*

#### `readonly` vs `const`

| | `const` | `readonly` |
|---|---|---|
| Dùng cho | Biến | Thuộc tính (property) |
| Kiểm tra | Runtime (gán lại → `TypeError`) | Chỉ compiler |
| Object bên trong có sửa được? | Có (`const obj = {}; obj.a = 1` hợp lệ) | Có (readonly chỉ chặn **gán lại** thuộc tính đó) |

> ⚠️ Parameter properties (`constructor(private readonly page: Page) {}`) là cú pháp **không xóa được** — Node chạy strip-only sẽ báo `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX`. Playwright Test, `tsx`, `tsc` và `node --experimental-transform-types` đều hỗ trợ. (Xem [mục 2](#2-chạy-file-ts-bằng-nodejs-và-kiểm-tra-kiểu-bằng-npx-tsc---noemit--running-ts-with-nodejs-and-type-checking-with-tsc).)

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
class TenClass implements MotInterface {
  public a: string;                 // public (có thể bỏ chữ public)
  private b: number;                // chỉ dùng trong class
  protected c: boolean = false;     // class này + class con
  readonly d: string;               // gán 1 lần
  #e = 0;                           // private thật của JavaScript

  constructor(a: string, b: number, d: string) {
    this.a = a; this.b = b; this.d = d;
  }

  method(): void {}
}

// Constructor viết gọn / Parameter properties — tương đương phần trên cho a, b, d:
class TenClassGon {
  constructor(public a: string, private b: number, readonly d: string) {}
}
```

| Thành phần | Ý nghĩa |
|---|---|
| `implements MotInterface` | Compiler kiểm tra class có đủ thành viên mà interface yêu cầu. |
| `public / private / protected` | Phạm vi truy cập (chỉ ở compile-time). |
| `readonly` | Không cho gán lại sau constructor. |
| `#e` | Trường private của JavaScript — riêng tư cả lúc chạy. |
| `constructor(public a: string, ...)` | Có modifier (`public`/`private`/`protected`/`readonly`) trước tham số → TS tự tạo thuộc tính và gán `this.a = a`. |

**Ví dụ 1 (đơn giản) — `private` và `readonly`**

```ts
class TestAccount {
  readonly email: string;
  private password: string;

  constructor(email: string, password: string) {
    this.email = email;
    this.password = password;
  }

  maskedPassword(): string {
    return '*'.repeat(this.password.length);
  }
}

const acc = new TestAccount('qa@example.com', 'abc123');
console.log(acc.email);            // Output: qa@example.com
console.log(acc.maskedPassword()); // Output: ******
acc.email = 'other@example.com';   // ❌ TS2540: Cannot assign to 'email' because it is a read-only property.
console.log(acc.password);         // ❌ TS2341: Property 'password' is private and only accessible within class 'TestAccount'.
```

| Dòng | Giải thích |
|---|---|
| 2 | `readonly email` — đọc được, không gán lại được. |
| 3 | `private password` — bên ngoài class không truy cập được (theo compiler). |
| 5–8 | Constructor gán giá trị — được phép gán `readonly` ở đây. |
| 10–12 | Method public dùng `this.password` bên trong class — hợp lệ. |
| 18 | Gán lại `readonly` → `TS2540`. |
| 19 | Đọc `private` từ ngoài → `TS2341`. |

Chạy được bằng `node file.ts`? Bỏ 2 dòng lỗi đi thì **được** — `readonly`/`private` khai báo trong thân class là cú pháp xóa được.

**Ví dụ 2 (trung bình) — constructor viết gọn (parameter properties)**

```ts
class ApiClient {
  constructor(
    private readonly baseUrl: string,
    private readonly token?: string,
  ) {}

  url(path: string): string {
    return `${this.baseUrl}${path}`;
  }

  headers(): Record<string, string> {
    return this.token ? { Authorization: `Bearer ${this.token}` } : {};
  }
}

const api = new ApiClient('https://book.anhtester.com', 'fake-token');
console.log(api.url('/api/book'));   // Output: https://book.anhtester.com/api/book
console.log(api.headers());          // Output: { Authorization: 'Bearer fake-token' }
```

| Dòng | Giải thích |
|---|---|
| 2–5 | Hai tham số có `private readonly` → TS tự sinh `this.baseUrl = baseUrl; this.token = token;`. Thân constructor rỗng `{}`. |
| 4 | `token?` — tham số tùy chọn, kiểu `string \| undefined`. |
| 8 | Dùng `this.baseUrl` như thuộc tính bình thường. |
| 11–13 | `Record<string, string>` — object có khóa chuỗi, giá trị chuỗi. Nếu không có token thì trả `{}`. |

Mã JavaScript tương đương mà TS sinh ra (để hiểu vì sao **không xóa được**):

```js
class ApiClient {
  constructor(baseUrl, token) {
    this.baseUrl = baseUrl;   // ← dòng code MỚI sinh ra, không chỉ là xóa kiểu
    this.token = token;
  }
  // ...
}
```

**Ví dụ 3 (nâng cao) — TS `private` vs JS `#private` lúc chạy**

```ts
class TsSecret {
  private token = 'ts-secret';
}

class JsSecret {
  #token = 'js-secret';
  hasToken(): boolean {
    return this.#token.length > 0;
  }
}

const a = new TsSecret();
const b = new JsSecret();

console.log(JSON.stringify(a));        // Output: {"token":"ts-secret"}
console.log((a as any).token);         // Output: ts-secret   (lách được!)
console.log(a['token']);               // Output: ts-secret   (TS cho phép truy cập bằng ngoặc vuông)

console.log(JSON.stringify(b));        // Output: {}
console.log(Object.keys(b));           // Output: []
console.log(b.hasToken());             // Output: true
// console.log(b.#token);              // ❌ SyntaxError / TS18013: Property '#token' is not accessible outside class 'JsSecret' because it has a private identifier.
```

| Dòng | Giải thích |
|---|---|
| 2 | TS `private` — sau khi xóa kiểu chỉ còn `token = 'ts-secret'`, một thuộc tính thường. |
| 6 | `#token` — private thật của JavaScript. |
| 7–9 | Bên trong class vẫn dùng `this.#token` bình thường. |
| 15 | `JSON.stringify` lộ `token` → nguy hiểm nếu là mật khẩu và bạn log object ra report. |
| 16–17 | Hai cách "lách" `private` của TS (`as any`, truy cập bằng ngoặc vuông). |
| 19–21 | `#token` không xuất hiện trong JSON/keys, chỉ truy cập qua method public. |
| 22 | Truy cập `#token` từ ngoài: không thể, cả compile-time lẫn runtime. |

**Khi nào dùng cái nào? / Which one to use?**

- Page Object, helper thông thường → TS `private`/`private readonly` (gọn, đủ dùng, phổ biến trong cộng đồng Playwright).
- Dữ liệu nhạy cảm (token, mật khẩu) trong object có thể bị log/serialize → `#private` hoặc đơn giản là **không lưu** chúng trong object.

### 5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Tình huống: Page Object `LoginPage` cho CRM https://crm.anhtester.com/admin/authentication.

❌ **Code chưa tốt / Bad**

```ts
export class LoginPage {
  page: any;                                     // any → mất autocomplete
  constructor(page) {                            // TS7006: implicitly 'any'
    this.page = page;
  }
  async login(email, password) {                 // không kiểu
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
    await this.page.fill('#email', email);
    await this.page.fill('#password', password);
    await this.page.click('button[type=submit]');
    await this.page.waitForTimeout(3000);        // ❌ chờ cứng
  }
}
```

Vấn đề:

- `any` → gõ `this.page.getByLabl(...)` không ai cảnh báo.
- `page` là public và có thể bị gán lại từ ngoài (`loginPage.page = null`).
- URL cứng (không dùng `baseURL`), CSS selector thay vì locator theo vai trò/nhãn, `waitForTimeout` làm test chậm và chập chờn (flaky).

✅ **Code tốt / Good**

```ts
// pages/login-page.ts
import { expect, type Locator, type Page } from '@playwright/test';

export interface LoginCredentials {
  email: string;
  password: string;
}

export class LoginPage {
  readonly heading: Locator;
  private readonly emailInput: Locator;
  private readonly passwordInput: Locator;
  private readonly rememberMe: Locator;
  private readonly submitButton: Locator;

  constructor(private readonly page: Page) {
    this.heading = page.getByRole('heading', { name: 'Login' });
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.rememberMe = page.getByLabel('Remember me');
    this.submitButton = page.getByRole('button', { name: 'Login' });
  }

  async goto(): Promise<void> {
    await this.page.goto('/admin/authentication');
    await expect(this.heading).toBeVisible();
  }

  async login({ email, password }: LoginCredentials, remember = false): Promise<void> {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    if (remember) {
      await this.rememberMe.check();
    }
    await this.submitButton.click();
  }

  async expectLoggedIn(): Promise<void> {
    await expect(this.page).toHaveURL(/\/admin\/?$/);
    await expect(this.page).toHaveTitle(/Dashboard/);
  }
}
```

```ts
// tests/login.spec.ts
import { test } from '@playwright/test';
import { LoginPage } from '../pages/login-page';

function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing env var: ${name}`);
  return value;
}

test('admin can log in to CRM', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login({
    email: requireEnv('CRM_USER'),
    password: requireEnv('CRM_PASSWORD'),
  });
  await loginPage.expectLoggedIn();
});
```

| Dòng / Phần | Giải thích |
|---|---|
| `import { expect, type Locator, type Page }` | Nhập `expect` (giá trị) và `Locator`, `Page` (chỉ kiểu) — `type` inline. |
| `readonly heading` | Public để test có thể dùng (`expect(loginPage.heading)...`) nhưng không gán lại được. |
| `private readonly emailInput` ... | Chi tiết bên trong, test không cần biết. |
| `constructor(private readonly page: Page)` | Parameter property: tạo `this.page`. Bên trong constructor dùng tham số `page` trực tiếp. |
| `getByLabel('Email Address')` | Locator theo nhãn — đúng cách người dùng nhìn trang, bền hơn CSS. |
| `goto(): Promise<void>` | `page.goto('/admin/...')` dùng `baseURL` trong config; xác nhận trang đã mở bằng heading. |
| `login({ email, password }: LoginCredentials, remember = false)` | Destructuring tham số có kiểu; `remember` được suy luận là `boolean`. |
| `expectLoggedIn` | Web-first assertions tự chờ — không cần `waitForTimeout`. |
| `requireEnv` | Thu hẹp `string \| undefined` → `string`, không bao giờ hardcode mật khẩu. |

> ℹ️ `LoginPage` dùng parameter property nên **không** chạy được bằng `node login-page.ts` ở chế độ strip-only — nhưng không sao, vì file này được chạy bởi Playwright Test. Nếu team bật `erasableSyntaxOnly`, viết lại như sau:
>
> ```ts
> export class LoginPage {
>   private readonly page: Page;
>   // ...các locator như trên
>   constructor(page: Page) {
>     this.page = page;
>     // ...gán locator
>   }
> }
> ```

### 5.4 Best Practices

**Lỗi người mới / Beginner mistakes**

1. **Quên modifier trong parameter property** — không tạo thuộc tính:
   ```ts
   class A { constructor(page: Page) {} m() { this.page; } }       // ❌ TS2339: Property 'page' does not exist on type 'A'.
   class B { constructor(private page: Page) {} m() { this.page; } } // ✅
   ```
2. **Vừa khai báo thuộc tính, vừa dùng parameter property cùng tên** → TS báo trùng (`TS2300: Duplicate identifier`). Chọn một cách.
3. **Gán `readonly` ngoài constructor** (ví dụ trong method `init()`) → `TS2540`. Sửa: khởi tạo locator trong constructor (locator là "lười" — tạo ra không chạm vào trang, nên khởi tạo sớm là an toàn).
4. **Tin `private` của TS là bảo mật** → `JSON.stringify(pageObject)` vẫn lộ. Sửa: không lưu secret trong Page Object, hoặc dùng `#private`.
5. **Dùng `this` trong arrow callback sai chỗ / quên `await`** — TS với `@typescript-eslint/no-floating-promises` sẽ bắt quên `await` (cần ESLint).

**Senior chú ý / Seniors watch for**

- Page Object chỉ public **hành động nghiệp vụ** (`login`, `createCustomer`) và locator cần assert; còn lại `private`.
- `readonly` cho mọi locator và `page` — tránh bị gán lại vô tình.
- Kiểu trả về `Promise<void>` hoặc trả về Page Object tiếp theo (`Promise<DashboardPage>`) để tạo luồng rõ ràng.
- Không đặt `expect` quá nhiều trong Page Object — giữ assertion nghiệp vụ trong test; chỉ để assertion "trang đã sẵn sàng" trong PO (tùy quy ước team).
- `implements` interface khi có nhiều biến thể (ví dụ `LoginPageContract` cho CRM và Book).

**Tối ưu & bảo trì**

- Một class / một file, tên file kebab-case (`login-page.ts`), tên class PascalCase.
- Base class `BasePage` có `protected readonly page: Page` cho các PO kế thừa.

---

## 6. Tổng hợp: một mini-framework có kiểu / Putting it all together

Phần này gộp 3 yêu cầu thực tế: **dữ liệu Customer CRM có kiểu**, **Book API response `unknown` → `Book` đã kiểm tra**, và **`LoginPage` có kiểu** (đã có ở mục 5.3).

### 6.1 Dữ liệu Customer CRM có kiểu + Page Object / Typed CRM Customer test data + POM

```ts
// pages/customer-form-page.ts
import { expect, type Locator, type Page } from '@playwright/test';
import type { Customer } from '../types/crm';

export class CustomerFormPage {
  private readonly company: Locator;
  private readonly vat: Locator;
  private readonly phone: Locator;
  private readonly website: Locator;
  private readonly city: Locator;
  private readonly saveButton: Locator;

  constructor(private readonly page: Page) {
    this.company = page.getByLabel('Company');
    this.vat = page.getByLabel('VAT Number');
    this.phone = page.getByLabel('Phone');
    this.website = page.getByLabel('Website');
    this.city = page.getByLabel('City');
    this.saveButton = page.getByRole('button', { name: 'Save' }).first();
  }

  async gotoNew(): Promise<void> {
    await this.page.goto('/admin/clients/client');
    await expect(this.company).toBeVisible();
  }

  async fill(customer: Customer): Promise<void> {
    await this.company.fill(customer.company);
    if (customer.vat) await this.vat.fill(customer.vat);
    if (customer.phone) await this.phone.fill(customer.phone);
    if (customer.website) await this.website.fill(customer.website);
    if (customer.city) await this.city.fill(customer.city);
  }

  async save(): Promise<number> {
    await this.saveButton.click();
    await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
    const match = this.page.url().match(/\/client\/(\d+)/);
    if (!match) throw new Error(`Không đọc được id khách hàng từ URL: ${this.page.url()}`);
    return Number(match[1]);
  }
}
```

```ts
// tests/create-customer.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/login-page';
import { CustomerFormPage } from '../pages/customer-form-page';
import { buildCustomer } from '../data/customer-factory';

function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing env var: ${name}`);
  return value;
}

test('create a CRM customer from typed data', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login({ email: requireEnv('CRM_USER'), password: requireEnv('CRM_PASSWORD') });
  await loginPage.expectLoggedIn();

  const customer = buildCustomer({ city: 'Da Nang' });   // kiểu: Customer
  const form = new CustomerFormPage(page);
  await form.gotoNew();
  await form.fill(customer);
  const id = await form.save();                           // kiểu: number

  expect(id).toBeGreaterThan(0);
  await expect(page.getByLabel('Company')).toHaveValue(customer.company);

  // Dọn dẹp / Cleanup — trên site demo dùng chung, hãy xóa dữ liệu vừa tạo.
  // ⚠️ Luồng xóa của Perfex CRM (link "Delete" trên dòng ở /admin/clients + hộp thoại confirm)
  // cần được kiểm tra DOM thực tế trước khi tự động hóa; ví dụ:
  // page.once('dialog', (d) => d.accept());
  // await page.goto('/admin/clients');
  // await page.getByRole('searchbox').fill(customer.company);
  // const row = page.getByRole('row', { name: customer.company });
  // await row.hover();
  // await row.getByRole('link', { name: 'Delete' }).click();
});
```

| Điểm | Vì sao tốt |
|---|---|
| `fill(customer: Customer)` | Page Object nhận đúng một kiểu dữ liệu; thêm trường mới vào `Customer` → TS chỉ ra chỗ cần cập nhật. |
| `save(): Promise<number>` | Trả về id có kiểu, dùng cho cleanup/API. Lỗi parse URL được báo rõ. |
| `.first()` cho nút Save | Trang có thể có nhiều nút "Save" (ví dụ thanh công cụ dưới cùng) — kiểm tra DOM và chọn locator cụ thể hơn nếu cần. |
| Dữ liệu `Date.now()` | Không đụng dữ liệu người khác trên demo dùng chung. |

### 6.2 Book API: `unknown` → `Book` đã kiểm tra / Typed Book API response

> ⚠️ Tên trường của `Book` dưới đây là **minh họa** (`id`, `name`, `price`). Trước khi dùng, mở https://book.anhtester.com/swagger (hoặc `/swagger/json`) để đối chiếu schema thật và sửa interface + type guard cho khớp. Điều chắc chắn: `GET /api/book` trả về object có mảng `list`.

```ts
// types/book.ts
export interface Book {
  id: string | number;
  name: string;
  price: number;
}

export interface BookListResponse {
  list: Book[];
}

function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === 'object' && value !== null && !Array.isArray(value);
}

export function isBook(value: unknown): value is Book {
  return (
    isRecord(value) &&
    (typeof value.id === 'string' || typeof value.id === 'number') &&
    typeof value.name === 'string' &&
    typeof value.price === 'number'
  );
}

export function parseBookList(body: unknown): BookListResponse {
  if (!isRecord(body) || !Array.isArray(body.list)) {
    throw new Error(`Response thiếu mảng "list": ${JSON.stringify(body).slice(0, 200)}`);
  }
  const invalidIndex = body.list.findIndex((item) => !isBook(item));
  if (invalidIndex !== -1) {
    throw new Error(`Phần tử list[${invalidIndex}] không phải Book: ${JSON.stringify(body.list[invalidIndex])}`);
  }
  return { list: body.list as Book[] }; // an toàn: vừa kiểm tra từng phần tử ở trên
}
```

| Dòng / Phần | Giải thích |
|---|---|
| `value is Record<string, unknown>` | **Type predicate** (vị từ kiểu) — khi hàm trả `true`, TS thu hẹp `value` sang kiểu đó. |
| `isBook` | Kiểm tra lúc chạy **từng trường** mà interface khai báo. |
| `parseBookList` | Ranh giới duy nhất chuyển `unknown` → `BookListResponse`. Thông báo lỗi chỉ rõ phần tử nào sai. |
| `as Book[]` | Ép kiểu duy nhất trong file, đặt **ngay sau** khi đã kiểm tra — chấp nhận được (có comment). |

```ts
// tests/book-api.spec.ts
import { test, expect } from '@playwright/test';
import { parseBookList, type Book } from '../types/book';

const BOOK_API = 'https://book.anhtester.com';

test('GET /api/book returns valid books', async ({ request }) => {
  const res = await request.get(`${BOOK_API}/api/book`, { params: { limit: 5, page: 1 } });
  expect(res.status()).toBe(200);

  const body: unknown = await res.json();
  const { list } = parseBookList(body);         // list: Book[]

  expect(list.length).toBeLessThanOrEqual(5);
  for (const book of list) {
    expect(book.price).toBeGreaterThanOrEqual(0); // autocomplete: id, name, price
  }
});

test('GET /api/book/{id} returns the same book', async ({ request }) => {
  const listRes = await request.get(`${BOOK_API}/api/book`, { params: { limit: 1, page: 1 } });
  const { list } = parseBookList(await listRes.json());
  test.skip(list.length === 0, 'Demo không có sách nào / no books on demo');

  const first: Book = list[0];
  const res = await request.get(`${BOOK_API}/api/book/${first.id}`);
  expect(res.ok()).toBeTruthy();
  const body: unknown = await res.json();
  // Tùy API, response chi tiết có thể là Book trực tiếp hoặc bọc trong một trường — kiểm tra Swagger.
  expect(body).toMatchObject({ name: first.name });
});
```

❌ **Bad** so với ✅ **Good**:

| ❌ Bad | ✅ Good |
|---|---|
| `const books = (await res.json()).list as Book[];` — lời hứa không kiểm tra; sai schema thì lỗi xuất hiện ở xa, khó hiểu | `parseBookList(body)` — kiểm tra một lần, lỗi rõ ràng ngay tại ranh giới |
| `any` lan sang mọi biến | Mọi biến sau ranh giới đều có kiểu chính xác |
| Mỗi test tự viết logic kiểm tra | Một module `types/book.ts` dùng chung |

> 💡 Ở dự án lớn, team thường dùng thư viện schema (ví dụ **Zod**: `BookSchema.parse(body)`) để vừa kiểm tra lúc chạy vừa sinh kiểu TS tự động — cùng ý tưởng "unknown → validated type" như trên.

### 6.3 Cấu trúc thư mục gợi ý / Suggested folder layout

```text
my-playwright-project/
├─ types/
│  ├─ crm.ts            # interface Customer, CustomerOverrides
│  └─ book.ts           # interface Book + isBook + parseBookList
├─ data/
│  └─ customer-factory.ts
├─ pages/
│  ├─ login-page.ts     # class LoginPage (typed)
│  └─ customer-form-page.ts
├─ tests/
│  ├─ login.spec.ts
│  ├─ create-customer.spec.ts
│  └─ book-api.spec.ts
├─ playwright.config.ts
├─ tsconfig.json        # "strict": true, "noEmit": true
└─ package.json         # "typecheck": "tsc --noEmit"
```

---

## 7. Tóm tắt / Summary

| Chủ đề / Topic | Ghi nhớ / Key takeaway |
|---|---|
| TypeScript | JavaScript + kiểu tĩnh; kiểu bị **xóa** khi chạy. |
| Chạy `.ts` | `node file.ts` (22.18+/24) chỉ **xóa kiểu**; không hỗ trợ `enum`, `namespace`, parameter properties (cần `--experimental-transform-types` hoặc `tsx`). Playwright Test tự chuyển đổi. |
| Kiểm tra kiểu | `npx tsc --noEmit` (không truyền tên file để dùng `tsconfig.json`) — chạy trước test trong CI. |
| Annotation | Để TS suy luận ở biến cục bộ; viết kiểu ở tham số, giá trị trả về, dữ liệu dùng chung. |
| `any` vs `unknown` | Tránh `any`; dữ liệu bên ngoài → `unknown` → kiểm tra → kiểu chính xác. |
| `type` vs `interface` | `interface` cho object/contract; `type` cho union/tuple/kiểu phái sinh. |
| Class | `private`/`readonly`/`protected` chỉ là kiểm tra compile-time; `#private` là riêng tư thật lúc chạy; parameter properties gọn nhưng không "xóa được". |

---

## Bài tập và phỏng vấn / Practice & interview

- 👉 [5. Thực hành / Practice — bai-tap.md](./bai-tap.md)
- 👉 [6. Kiểm tra kiến thức / Interview questions — phong-van.md](./phong-van.md)
