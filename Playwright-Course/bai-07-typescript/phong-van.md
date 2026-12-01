# 6. Kiểm tra kiến thức / Knowledge check — Bài 7: TypeScript

> Câu hỏi phỏng vấn từ Junior đến Senior, kèm câu trả lời đầy đủ, và các tình huống thực tế.
> *Interview questions from junior to senior with full answers, plus real-world scenarios.*
>
> Quay lại bài giảng / Back to lesson: [README.md](./README.md) · Bài tập / Practice: [bai-tap.md](./bai-tap.md)

## Mục lục / Table of contents

- [Phần A — Câu hỏi phỏng vấn / Interview questions](#phần-a--câu-hỏi-phỏng-vấn--interview-questions)
- [Phần B — Tình huống thực tế / Real scenarios](#phần-b--tình-huống-thực-tế--real-scenarios)

---

## Phần A — Câu hỏi phỏng vấn / Interview questions

### Câu 1 (Junior) — TypeScript là gì? Khác JavaScript ở đâu? / What is TypeScript and how does it differ from JavaScript?

**Trả lời / Answer:**

TypeScript là **JavaScript + hệ thống kiểu tĩnh**. Mọi code JavaScript hợp lệ (gần như) đều là TypeScript hợp lệ. Khác biệt chính:

- TS cho phép **chú thích kiểu** (`let n: number`) và **suy luận kiểu**; compiler `tsc` báo lỗi **trước khi chạy**.
- Kiểu **bị xóa** khi chạy — runtime (Node, trình duyệt) chỉ chạy JavaScript. TS không thay đổi hành vi lúc chạy và **không kiểm tra dữ liệu lúc chạy**.
- Lợi ích cho automation: bắt lỗi gõ nhầm/sai kiểu trước khi chạy bộ test chậm, autocomplete cho API Playwright, refactor Page Object an toàn, kiểu là tài liệu cho dữ liệu test.

*TypeScript is JavaScript with a static type system checked at compile time; types are erased at runtime.*

---

### Câu 2 (Junior) — `any` và `unknown` khác nhau thế nào? / any vs unknown?

**Trả lời:**

Cả hai đều nhận **mọi giá trị**. Khác nhau ở chỗ **dùng** giá trị đó:

- `any` **tắt kiểm tra**: gọi `.foo.bar()` thoải mái, gán sang bất kỳ kiểu nào → lỗi chỉ lộ ra lúc chạy, và `any` **lây lan** sang biến khác.
- `unknown` **bắt buộc thu hẹp** (`typeof`, `Array.isArray`, `in`, `instanceof`, type guard) trước khi dùng.

```ts
const a: any = JSON.parse('{"x":1}');
a.y.z;                       // TS im lặng → 💥 TypeError lúc chạy
const u: unknown = JSON.parse('{"x":1}');
// u.x;                      // ❌ TS18046: 'u' is of type 'unknown'.
if (typeof u === 'object' && u !== null && 'x' in u) console.log(u.x); // Output: 1
```

Trong Playwright, `response.json()` trả về `Promise<any>` → nên gán ngay vào `const body: unknown` rồi validate.

---

### Câu 3 (Junior) — `type` và `interface` khác nhau thế nào? Khi nào dùng cái nào? / type vs interface?

**Trả lời:**

| | `type` | `interface` |
|---|---|---|
| Object shape | ✅ | ✅ |
| Union, tuple, primitive alias | ✅ | ❌ |
| Mở rộng | `&` | `extends` |
| Declaration merging (khai báo trùng tên tự gộp) | ❌ | ✅ |
| `implements` bởi class | ✅ (kiểu object) | ✅ |

Quy ước phổ biến: `interface` cho **hình dạng object/contract** (dữ liệu Customer, contract Page Object); `type` cho **union** (`'active' | 'inactive'`), tuple và kiểu phái sinh (`Partial<Customer>`, `Omit<...>`). Quan trọng là thống nhất trong team. Cả hai đều bị xóa khi chạy.

---

### Câu 4 (Junior+) — Chạy file `.ts` bằng `node file.ts` có kiểm tra kiểu không? / Does `node file.ts` type-check?

**Trả lời:**

**Không.** Từ Node 22.18+/24, Node **xóa kiểu** (type stripping — thay chú thích bằng khoảng trắng) rồi chạy. Node:

- không kiểm tra kiểu, không đọc `tsconfig.json`;
- chỉ hỗ trợ cú pháp **xóa được** — **không** hỗ trợ `enum`, `namespace` có code, parameter properties, `import =` (lỗi `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX`); muốn dùng thì cần `node --experimental-transform-types` hoặc công cụ như `tsx`;
- yêu cầu import tương đối có đuôi `.ts`, và import kiểu nên dùng `import type`.

Muốn kiểm tra kiểu: `npx tsc --noEmit` (chỉ kiểm tra, không sinh file). Playwright Test cũng tự chuyển đổi `.ts` nhưng **không** kiểm tra kiểu → CI cần bước `tsc --noEmit` riêng.

---

### Câu 5 (Middle) — Vì sao `npx tsc --noEmit tests/login.spec.ts` lại không báo lỗi trong khi `npx tsc --noEmit` lại báo? / Why do results differ?

**Trả lời:**

Khi truyền **tên file** trên dòng lệnh, `tsc` **bỏ qua `tsconfig.json`** và dùng cấu hình mặc định (không `strict`, không `types` đã khai báo, `target`/`module` mặc định). Vì vậy các lỗi như `string | undefined` (cần `strictNullChecks`) hay `implicit any` (cần `noImplicitAny`) không xuất hiện. Cách đúng: chạy `npx tsc --noEmit` ở gốc project (hoặc `npx tsc --noEmit -p tsconfig.json`). Nếu cần kiểm tra một phần, tạo `tsconfig` riêng với `include` tương ứng rồi `-p` tới nó.

---

### Câu 6 (Middle) — TS `private` và JS `#private` khác nhau thế nào? / TS private vs JS #private?

**Trả lời:**

- **TS `private`**: chỉ compiler kiểm tra. Sau khi xóa kiểu, thuộc tính là thuộc tính thường: lộ trong `JSON.stringify`, `Object.keys`, và có thể truy cập bằng `obj['x']` hoặc `(obj as any).x`. Dùng được với parameter properties (`constructor(private page: Page)`).
- **JS `#private`**: runtime thực thi — không truy cập được từ ngoài class (kể cả lúc chạy), không xuất hiện trong `JSON.stringify`/`Object.keys`. Không có cú pháp parameter property tương đương.

Trong Page Object Playwright, `private readonly` của TS là đủ và phổ biến. Với dữ liệu nhạy cảm (token, mật khẩu) có nguy cơ bị log/serialize vào report → dùng `#private` hoặc tốt hơn là **không lưu** trong object.

---

### Câu 7 (Middle) — Parameter properties là gì? Có nhược điểm gì? / What are parameter properties and their downsides?

**Trả lời:**

Là cú pháp viết gọn: thêm modifier (`public`/`private`/`protected`/`readonly`) trước tham số constructor để TS **tự tạo thuộc tính và gán giá trị**:

```ts
class LoginPage {
  constructor(private readonly page: Page) {}
}
// tương đương:
class LoginPage2 {
  private readonly page: Page;
  constructor(page: Page) { this.page = page; }
}
```

Nhược điểm:

1. **Không xóa được** — nó sinh ra code (`this.page = page`) nên Node strip-only không chạy được; bị cấm khi bật `erasableSyntaxOnly`.
2. Thuộc tính "ẩn" trong danh sách tham số — class lớn khó nhìn tổng thể các field.
3. Không có phiên bản `#private` tương đương — muốn private thật lúc chạy thì phải khai báo field `#x` và gán thủ công.

Playwright Test, `tsc`, `tsx` hỗ trợ đầy đủ — nên trong project Playwright đây vẫn là lựa chọn phổ biến, miễn là team thống nhất.

---

### Câu 8 (Middle+) — `as` (type assertion) khác gì type guard? Khi nào được dùng `as`? / Type assertion vs type guard?

**Trả lời:**

- `value as Book` là **lời hứa với compiler** — không có code kiểm tra nào chạy. Sai thì lỗi xuất hiện muộn, ở chỗ khác, khó debug.
- Type guard (`function isBook(v: unknown): v is Book`) là **code chạy thật** kiểm tra dữ liệu, và TS thu hẹp kiểu dựa trên kết quả.

Dùng `as` khi bạn **biết chắc hơn compiler** và có lý do rõ ràng: ngay sau khi đã validate (TS không tự suy ra được), `as const`, hoặc kiểu DOM cụ thể trong `page.evaluate`. Tránh `as any`, `as unknown as X` để "cho hết lỗi". Với API response, chuẩn là: `unknown` → guard/schema (ví dụ Zod) → kiểu cụ thể.

---

### Câu 9 (Senior) — Thiết kế lớp kiểu (type layer) cho một framework Playwright test CRM + Book API như thế nào? / How would you design the type layer?

**Trả lời:**

1. **`tsconfig` nghiêm ngặt**: `strict: true`, cân nhắc `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`; `noEmit: true`; `skipLibCheck: true`.
2. **Thư mục `types/` theo domain** (`crm.ts`, `book.ts`): phân biệt **input** (`NewCustomer` — không `id`) và **record** (`CustomerRecord` — có `readonly id`); dùng `Omit`/`Pick`/`Partial` thay vì sao chép.
3. **Ranh giới dữ liệu không tin cậy** (API, CSV/JSON, `process.env`, `page.evaluate`) luôn vào dưới dạng `unknown` → validate một lần (type guard hoặc schema lib) → kiểu chính xác. Helper `requireEnv` cho biến môi trường.
4. **Factory có kiểu** (`buildCustomer(overrides: Partial<Customer>)`) tạo dữ liệu duy nhất; API client có kiểu trả về (`Promise<Book[]>`).
5. **Page Object**: locator `private readonly`, method public trả `Promise<void>` hoặc PO tiếp theo; có thể `implements` interface khi có nhiều biến thể.
6. **Fixtures có kiểu**: `test.extend<{ loginPage: LoginPage }>({...})` để test nhận PO có kiểu.
7. **CI**: `tsc --noEmit` + ESLint (`@typescript-eslint/no-explicit-any`, `no-floating-promises`) chạy **trước** `playwright test`.
8. **Quyết định cú pháp**: hoặc "erasable only" (`erasableSyntaxOnly`, `verbatimModuleSyntax`) để script tiện ích chạy được bằng `node`, hoặc dùng đầy đủ TS (enum, parameter properties) và chỉ chạy qua Playwright/`tsx` — ghi rõ trong README của framework.

---

### Câu 10 (Senior) — Test pass trên máy dev nhưng sai dữ liệu trên CI, vì sao TypeScript không bắt được? / Why didn't TypeScript catch a data bug?

**Trả lời:**

Vì TypeScript chỉ kiểm tra **code**, không kiểm tra **dữ liệu lúc chạy**. Các nguồn thường gặp:

- `response.json()` trả `any` và code ép `as Book` — server ở môi trường CI trả schema khác (ví dụ `price` là chuỗi).
- `process.env.X!` (non-null assertion) — CI thiếu biến, giá trị thực là `undefined`.
- Dữ liệu từ CSV luôn là chuỗi nhưng được khai báo `number`.

Khắc phục: thay `as`/`!` bằng validate thật (`unknown` + guard/schema, `requireEnv`), thông báo lỗi rõ ràng, và thêm bước `tsc --noEmit` + lint cấm `any`/`!` trong CI.

---

## Phần B — Tình huống thực tế / Real scenarios

### Tình huống 1 — CI fail với `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` khi chạy script seed dữ liệu / Seed script fails under Node

**Bối cảnh / Context:** Team có script `scripts/seed-books.ts` chạy bằng `node scripts/seed-books.ts` (Node 24) để tạo dữ liệu trước khi test. Sau khi một bạn thêm `enum BookCategory` và một class `BookApi` dùng `constructor(private readonly token: string)`, CI báo:

```text
SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode
```

Trong khi `npx playwright test` vẫn chạy bình thường.

**Giải quyết từng bước / Step-by-step**

1. **Hiểu nguyên nhân:** Node chỉ xóa kiểu; `enum` và parameter properties sinh code lúc chạy → không hỗ trợ ở chế độ mặc định. Playwright có transform riêng nên không bị.
2. **Chọn hướng:**
   - Nhanh: đổi lệnh thành `node --experimental-transform-types scripts/seed-books.ts` hoặc `npx tsx scripts/seed-books.ts`.
   - Bền vững (khuyến nghị nếu team muốn chạy `.ts` trực tiếp bằng Node): viết lại bằng cú pháp xóa được và bật `erasableSyntaxOnly` để `tsc` chặn sớm.
3. **Viết lại:**

   ```ts
   // scripts/book-api.ts
   export const BookCategory = { Novel: 'novel', Science: 'science' } as const;
   export type BookCategory = (typeof BookCategory)[keyof typeof BookCategory];

   export class BookApi {
     readonly #token: string;               // private thật, không lộ khi log
     constructor(token: string) {
       this.#token = token;
     }
     headers(): Record<string, string> {
       return { Authorization: `Bearer ${this.#token}` };
     }
   }
   ```

4. **Chặn tái phát:** thêm vào `tsconfig.json`:

   ```json
   "erasableSyntaxOnly": true,
   "verbatimModuleSyntax": true,
   "allowImportingTsExtensions": true
   ```

   và thêm `npx tsc --noEmit` vào pipeline **trước** bước seed. Nhớ import tương đối có đuôi `.ts` (`import { BookApi } from './book-api.ts'`) và `import type` cho kiểu.
5. **Kiểm chứng:** `npx tsc --noEmit` → 0 lỗi; `node scripts/seed-books.ts` chạy được.

---

### Tình huống 2 — Test API "pass" nhưng thực ra không kiểm tra gì / API test silently checks nothing

**Bối cảnh:** Test sau luôn pass, kể cả khi API trả mảng rỗng hay sai schema:

```ts
// ❌
test('books have price', async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/api/book?limit=5&page=1');
  const data = await res.json();                    // any
  const books = data.books as { price: number }[];  // sai tên trường: thực tế là "list"
  for (const b of books ?? []) {
    expect(b.price).toBeGreaterThan(0);              // vòng lặp không chạy lần nào → pass
  }
});
```

**Giải quyết từng bước**

1. **Chẩn đoán:** `data` là `any` → TS không biết `books` không tồn tại; `?? []` che lỗi; vòng lặp rỗng → không assertion nào chạy.
2. **Chặn `any` tại ranh giới:** `const body: unknown = await res.json();`
3. **Validate bằng type guard dùng chung** (xem `parseBookList` trong [README mục 6.2](./README.md#62-book-api-unknown--book-đã-kiểm-tra--typed-book-api-response)) — thiếu `list` thì ném lỗi rõ ràng.
4. **Đảm bảo assertion thực sự chạy:** kiểm tra có dữ liệu trước khi lặp, và dùng `expect.soft` nếu muốn xem hết các phần tử lỗi.

```ts
// ✅
import { test, expect } from '@playwright/test';
import { parseBookList } from '../types/book';

test('books have non-negative price', async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/api/book', { params: { limit: 5, page: 1 } });
  expect(res.ok()).toBeTruthy();

  const body: unknown = await res.json();
  const { list } = parseBookList(body);
  expect(list.length, 'API phải trả về ít nhất 1 sách').toBeGreaterThan(0);

  for (const book of list) {
    expect.soft(book.price, `price của "${book.name}"`).toBeGreaterThanOrEqual(0);
  }
});
```

5. **Phòng ngừa:** bật rule ESLint `@typescript-eslint/no-unsafe-member-access`/`no-unsafe-assignment` để phát hiện truy cập trên `any`.

---

### Tình huống 3 — Mật khẩu xuất hiện trong HTML report / Password leaked into the report

**Bối cảnh:** Một test đính kèm trạng thái Page Object để debug:

```ts
// ❌
class LoginPage {
  constructor(private readonly page: Page, private password: string) {}
  // ...
}
await test.info().attach('login-page-state', {
  body: JSON.stringify({ url: page.url(), po: loginPage }),   // lộ "password" (TS private vẫn được serialize)
  contentType: 'application/json',
});
```

Report được chia sẻ cho cả team và lưu artifact trên CI → mật khẩu CRM bị lộ.

> Ghi chú: `JSON.stringify` của object chứa `page` có thể còn ném lỗi vòng tham chiếu (circular) — thêm một lý do để không serialize Page Object.

**Giải quyết từng bước**

1. **Hiểu nguyên nhân:** TS `private` chỉ là kiểm tra compile-time; lúc chạy `password` là thuộc tính thường → `JSON.stringify` in ra.
2. **Không lưu secret trong Page Object:** truyền vào method khi cần.

   ```ts
   // ✅
   import { type Locator, type Page } from '@playwright/test';

   export interface LoginCredentials { email: string; password: string }

   export class LoginPage {
     private readonly page: Page;
     private readonly emailInput: Locator;
     private readonly passwordInput: Locator;

     constructor(page: Page) {
       this.page = page;
       this.emailInput = page.getByLabel('Email Address');
       this.passwordInput = page.getByLabel('Password');
     }

     async login({ email, password }: LoginCredentials): Promise<void> {
       await this.emailInput.fill(email);
       await this.passwordInput.fill(password);
       await this.page.getByRole('button', { name: 'Login' }).click();
     }

     toJSON(): Record<string, string> {
       return { name: 'LoginPage', url: this.page.url() }; // chỉ thông tin an toàn
     }
   }
   ```

3. **Nếu buộc phải giữ secret trong object:** dùng `#password` (không xuất hiện trong `JSON.stringify`/`Object.keys`).
4. **Đọc credential đúng cách:** `requireEnv('CRM_PASSWORD')`, không hardcode, không log.
5. **Rà soát:** tìm các `attach(`, `console.log(` có object PO; xoay vòng (rotate) mật khẩu đã lộ; xóa artifact cũ trên CI.

---

### Tình huống 4 — Đổi tên field trong dữ liệu Customer làm vỡ 30 test / Renaming a field breaks many tests

**Bối cảnh:** Team đổi `phone` thành `phoneNumber` cho khớp với ID `#phonenumber` của form CRM. Dữ liệu test nằm rải rác dưới dạng object JS không kiểu trong 30 file.

**Giải quyết từng bước**

1. Tạo **một** `interface Customer` trong `types/crm.ts` và `buildCustomer()` trong `data/customer-factory.ts`.
2. Cho mọi test/PO dùng `Customer` (`fill(customer: Customer)`).
3. Đổi tên trong interface bằng **F2 (Rename Symbol)** của VS Code → TS cập nhật mọi tham chiếu có kiểu.
4. Chạy `npx tsc --noEmit` → danh sách chính xác những chỗ còn sót (ví dụ object literal có `phone` sẽ báo `TS2561 ... Did you mean to write 'phoneNumber'?`).
5. Sửa hết, chạy lại `tsc` → 0 lỗi, rồi mới chạy `playwright test`.

Bài học: kiểu dữ liệu dùng chung biến một refactor "rủi ro, mất cả buổi" thành vài phút có kiểm chứng.

---

Quay lại / Back: [README.md](./README.md) · Bài tập / Practice: [bai-tap.md](./bai-tap.md)
