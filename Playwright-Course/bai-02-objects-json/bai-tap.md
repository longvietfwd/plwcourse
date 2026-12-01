# 5. Thực hành / Practice — Bài 2: Object và JSON

> Quay lại bài học / Back to lesson: [./README.md](./README.md) · Phỏng vấn / Interview: [./phong-van.md](./phong-van.md)

Làm lần lượt từ dễ đến khó. Bài 1–3 là JavaScript thuần (thử trong Console F12 hoặc file `.js`); bài 4–5 là test Playwright.
*Work through them in order. Exercises 1–3 are plain JavaScript; 4–5 are Playwright tests.*

---

## Bài 1 — Junior: Hồ sơ cuốn sách / A book record

**Đề bài / Task:**
1. Tạo object `book` có `id: 101`, `name: 'Clean Code'`, `price: 120000`, `author: { name: 'Robert C. Martin' }`.
2. Thêm thuộc tính `stock: 0`; sửa `price` thành `99000`; xoá thuộc tính `id`.
3. In ra tên tác giả bằng dấu chấm, và in tên **nhà xuất bản** `book.publisher.name` **mà không bị lỗi** — nếu không có thì in `'Chưa rõ / Unknown'`.
4. In `stock` với mặc định `10` sao cho **giữ đúng số 0**.
5. Kiểm tra khoá `id` còn tồn tại không.

**Gợi ý / Hint:** `delete`, `?.`, `??` (không phải `||`), `Object.hasOwn`.

**Tiêu chí đạt / Acceptance criteria:**
- Không có `TypeError` khi đọc `publisher`.
- In ra `0` cho `stock` (không phải `10`).
- Object cuối cùng: `{ name: 'Clean Code', price: 99000, author: {...}, stock: 0 }`.

---

## Bài 2 — Junior+: Báo cáo giỏ sách / Book list report

**Đề bài / Task:** Cho mảng:

```js
const books = [
  { id: 1, name: 'Clean Code', price: 120000, author: 'Robert C. Martin', category: 'Programming' },
  { id: 2, name: 'Refactoring', price: 250000, author: 'Martin Fowler', category: 'Programming' },
  { id: 3, name: 'Atomic Habits', price: 150000, author: 'James Clear', category: 'Self-help' },
  { id: 4, name: 'Deep Work', price: 130000, author: 'Cal Newport', category: 'Self-help' },
];
```

Viết code để:
1. In mỗi sách theo mẫu `#1 Clean Code - 120000`.
2. Lấy mảng tên các sách giá **dưới 140000**.
3. Tính tổng tiền và giá trung bình.
4. Tìm sách có `id = 9` và in tên — nếu không có in `'Không tìm thấy / Not found'`.
5. Gom nhóm thành object `{ Programming: [...tên], 'Self-help': [...tên] }`.
6. In từng cặp khoá–giá trị của sách đầu tiên bằng `Object.entries`.

**Gợi ý / Hint:** `for...of` + destructuring, `filter` + `map`, `reduce`, `find` + `?.` + `??`.

**Tiêu chí đạt:** tổng = `650000`, trung bình = `162500`; nhóm đúng 2 khoá; không dùng `for...in` trên mảng.

---

## Bài 3 — Middle: Bộ đọc JSON an toàn / Safe JSON reader

**Đề bài / Task:**
1. Viết hàm `safeParse(text)` trả về `{ ok: true, data }` hoặc `{ ok: false, error, near }`, trong đó `near` là đoạn ~20 ký tự quanh vị trí lỗi (nếu message có `position N`).
2. Chạy hàm với 4 chuỗi:
   - `'{"list":[{"id":1,"name":"Clean Code","price":120000}],"total":1}'`
   - `'{"list":[{"id":1,"name":"Clean Code",}]}'`
   - `"<!DOCTYPE html><html>Not found</html>"`
   - `''`
3. Viết hàm `toLog(obj)` trả về chuỗi JSON **thụt lề 2**, trong đó mọi khoá `password` hoặc `token` được thay bằng `'***'`.

**Gợi ý / Hint:** `try...catch`, regex `/position (\d+)/`, `JSON.stringify(obj, replacer, 2)`.

**Tiêu chí đạt:**
- Chuỗi 1 → `ok: true`, đọc được `data.list[0].price === 120000`.
- Chuỗi 2–4 → `ok: false`, không làm chương trình dừng.
- `toLog({ email: 'a@b.com', password: '123' })` không chứa `123`.

---

## Bài 4 — Middle+: Kiểm tra JSON của Book API / Validate Book API JSON

**Đề bài / Task:** Viết test Playwright (`book-api.spec.ts`):
1. Tạo class `BookApi` (API object, giống Page Object) có method `list(params)` gọi `GET https://book.anhtester.com/api/book` với params **gộp** từ mặc định `{ limit: 2, page: 1 }` và params truyền vào.
2. Test: gọi `list({ limit: 2 })`, kiểm tra status 200 và content-type JSON.
3. Destructure `list` từ body; kiểm tra số phần tử `<= 2`.
4. Định nghĩa object **schema** `{ id: ..., name: 'string', price: 'number', author: ... }` và **duyệt** nó để kiểm tra từng sách có đúng kiểu.
5. Đính kèm danh sách `{ id, name, price }` vào report dạng JSON.

**Gợi ý / Hint:** fixture `({ request })`; `{ ...DEFAULTS, ...params }`; `Object.entries(schema)`; `test.info().attach`.

**Tiêu chí đạt:** không mở trình duyệt (không dùng `page`); thông báo lỗi khi fail chỉ rõ **sách nào, trường nào**; không assert tên sách cụ thể.

---

## Bài 5 — Senior: Factory dữ liệu + POM + dọn dẹp trên CRM / Data factory + POM + cleanup

**Đề bài / Task:**
1. Viết `buildCustomer(overrides)` dùng **spread**: mặc định hợp lệ (đóng băng bằng `Object.freeze`), `company` luôn duy nhất (`Date.now()`), overrides thắng cuối cùng, **bỏ qua** các override có giá trị `undefined`.
2. Viết `LoginPage.login({ email, password })` và `CustomerFormPage` có `fill(customer)` duyệt object theo bản đồ `field → selector`.
3. Viết 2 test data-driven từ **mảng object** `[{ title, overrides }]` (vd Hà Nội, Đà Nẵng): đăng nhập, tạo khách hàng, kiểm tra xuất hiện ở danh sách `/admin/clients`.
4. **Dọn dẹp** khách hàng đã tạo trong `afterEach` (kể cả khi test fail).
5. Credentials chỉ từ `process.env.CRM_USER` / `process.env.CRM_PASSWORD`, fail sớm nếu thiếu.

**Gợi ý / Hint:** `Object.fromEntries(Object.entries(o).filter(...))`; lưu tên công ty vào biến ngoài test để `afterEach` dùng; `page.once('dialog', d => d.accept())` cho hộp xác nhận xoá.

**Tiêu chí đạt:** test chạy song song không đụng nhau; không object dùng chung nào bị sửa; sau khi chạy không còn khách hàng rác trên demo.

---

# Đáp án / Solutions

## Đáp án Bài 1 — Junior

```js
const book = {
  id: 101,
  name: 'Clean Code',
  price: 120000,
  author: { name: 'Robert C. Martin' },
};

book.stock = 0;          // thêm / add
book.price = 99000;      // sửa / update
delete book.id;          // xoá / delete

console.log(book.author.name);                                   // => Robert C. Martin
console.log(book.publisher?.name ?? 'Chưa rõ / Unknown');        // => Chưa rõ / Unknown
console.log(book.stock ?? 10);                                   // => 0
console.log(Object.hasOwn(book, 'id'));                          // => false
console.log(book);
// => { name: 'Clean Code', price: 99000, author: { name: 'Robert C. Martin' }, stock: 0 }
```

**Giải thích / Explanation:**
- `book.publisher` là `undefined`; `?.name` dừng lại và trả `undefined`; `??` thay bằng chuỗi mặc định.
- `book.stock ?? 10` giữ `0` vì `0` không phải `null/undefined`. Nếu dùng `||` sẽ ra `10` — sai ý nghĩa "hết hàng".
- `const book` vẫn sửa được thuộc tính vì `const` chỉ cấm **gán lại biến**.

---

## Đáp án Bài 2 — Junior+

```js
// 1. In từng sách — destructuring ngay trong for...of
for (const { id, name, price } of books) {
  console.log(`#${id} ${name} - ${price}`);
}
// => #1 Clean Code - 120000
// => #2 Refactoring - 250000
// => #3 Atomic Habits - 150000
// => #4 Deep Work - 130000

// 2. Tên sách giá < 140000
const cheapNames = books.filter((b) => b.price < 140000).map((b) => b.name);
console.log(cheapNames); // => [ 'Clean Code', 'Deep Work' ]

// 3. Tổng và trung bình
const total = books.reduce((sum, { price }) => sum + price, 0);
const average = books.length ? total / books.length : 0; // tránh chia cho 0
console.log(total, average); // => 650000 162500

// 4. Tìm theo id
console.log(books.find((b) => b.id === 9)?.name ?? 'Không tìm thấy / Not found');
// => Không tìm thấy / Not found

// 5. Gom nhóm theo category
const byCategory = {};
for (const { category, name } of books) {
  byCategory[category] = byCategory[category] ?? [];
  byCategory[category].push(name);
}
console.log(byCategory);
// => { Programming: [ 'Clean Code', 'Refactoring' ], 'Self-help': [ 'Atomic Habits', 'Deep Work' ] }

// 6. Duyệt khoá - giá trị
for (const [key, value] of Object.entries(books[0])) {
  console.log(`${key}: ${value}`);
}
// => id: 1
// => name: Clean Code
// => price: 120000
// => author: Robert C. Martin
// => category: Programming
```

**Giải thích:**
- `reduce` nhận `(sum, { price })` — destructuring tham số để lấy thẳng `price`.
- `byCategory[category]` dùng **bracket notation** vì tên khoá nằm trong biến.
- `find` có thể trả `undefined` → luôn kèm `?.`.

---

## Đáp án Bài 3 — Middle

```js
function safeParse(text) {
  try {
    return { ok: true, data: JSON.parse(text) };
  } catch (error) {
    const match = /position (\d+)/.exec(error.message);      // tìm "position N"
    const pos = match ? Number(match[1]) : 0;
    const near = String(text).slice(Math.max(0, pos - 10), pos + 10);
    return { ok: false, error: `${error.name}: ${error.message}`, near };
  }
}

const samples = [
  '{"list":[{"id":1,"name":"Clean Code","price":120000}],"total":1}',
  '{"list":[{"id":1,"name":"Clean Code",}]}',
  '<!DOCTYPE html><html>Not found</html>',
  '',
];

for (const s of samples) {
  const result = safeParse(s);
  console.log(result.ok ? `OK, price = ${result.data.list[0].price}` : result);
}
// => OK, price = 120000
// => { ok: false, error: "SyntaxError: Expected double-quoted property name in JSON at position 37 (line 1 column 38)", near: 'ean Code",}]}' }
// => { ok: false, error: `SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON`, near: '<!DOCTYPE ' }
// => { ok: false, error: 'SyntaxError: Unexpected end of JSON input', near: '' }

const SENSITIVE = new Set(['password', 'token']);
function toLog(obj) {
  return JSON.stringify(obj, (key, value) => (SENSITIVE.has(key) ? '***' : value), 2);
}

console.log(toLog({ email: 'a@b.com', password: '123', session: { token: 'jwt...' } }));
// => {
// =>   "email": "a@b.com",
// =>   "password": "***",
// =>   "session": {
// =>     "token": "***"
// =>   }
// => }
```

**Giải thích:**
- Hàm trả về **object kết quả** thay vì ném lỗi → người gọi chủ động xử lý.
- `/position (\d+)/` trích vị trí lỗi; nội dung message có thể khác giữa các phiên bản Node/trình duyệt, nên khi không khớp ta dùng vị trí `0`.
- Chuỗi bắt đầu bằng `<` là dấu hiệu **server trả HTML**, không phải JSON.
- Replacer được gọi cho **mọi tầng** → che được cả `session.token` lồng bên trong.

---

## Đáp án Bài 4 — Middle+

```ts
// tests/api/book-api.ts
import { type APIRequestContext, expect } from '@playwright/test';

type ListParams = { limit?: number; page?: number; search?: string };

const DEFAULT_PARAMS = Object.freeze({ limit: 2, page: 1 });

export class BookApi {
  constructor(private readonly request: APIRequestContext) {}

  async list(params: ListParams = {}) {
    const query = { ...DEFAULT_PARAMS, ...params };               // gộp mặc định + riêng
    const res = await this.request.get('https://book.anhtester.com/api/book', { params: query });
    expect(res.status(), `GET /api/book failed: ${await res.text()}`).toBe(200);
    expect(res.headers()['content-type']).toContain('application/json');
    return res.json();
  }
}
```

```ts
// tests/api/book-api.spec.ts
import { test, expect } from '@playwright/test';
import { BookApi } from './book-api';

// 'any' = chỉ cần tồn tại (khác null/undefined); hãy siết lại sau khi xem response thật
const BOOK_SCHEMA = { id: 'any', name: 'string', price: 'number', author: 'any' } as const;

test('Book API trả về danh sách sách đúng schema', async ({ request }) => {
  const api = new BookApi(request);
  const { list } = await api.list({ limit: 2 });                  // destructure body

  expect(Array.isArray(list)).toBe(true);
  expect(list.length).toBeLessThanOrEqual(2);

  for (const [index, book] of list.entries()) {                   // index + object
    for (const [field, expectedType] of Object.entries(BOOK_SCHEMA)) {
      const where = `book[${index}] (id=${book.id}) field "${field}"`;
      expect(book[field], `${where} is missing`).not.toBeUndefined();
      expect(book[field], `${where} is null`).not.toBeNull();
      if (expectedType !== 'any') {
        expect(typeof book[field], `${where} wrong type`).toBe(expectedType);
      }
    }
  }

  const summary = list.map(({ id, name, price }: { id: unknown; name: string; price: number }) => ({ id, name, price }));
  await test.info().attach('book-summary.json', {
    body: JSON.stringify(summary, null, 2),
    contentType: 'application/json',
  });
});
```

**Giải thích:**
- Chỉ dùng fixture `request` → Playwright không khởi động trình duyệt.
- `{ ...DEFAULT_PARAMS, ...params }`: mặc định trước, tham số người gọi sau → người gọi thắng.
- Kiểm tra status **trước** khi `res.json()` → nếu server lỗi trả HTML, thông báo có luôn body.
- Schema là **object**, ta **duyệt** bằng `Object.entries` → thêm trường mới chỉ sửa một dòng.
- Custom message `where` giúp đọc lỗi: `book[1] (id=..) field "price" wrong type`.
- `list.entries()` (của mảng) trả về `[index, item]`.

---

## Đáp án Bài 5 — Senior

```ts
// tests/support/env.ts
export function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Thiếu biến môi trường / Missing env var: ${name}`);
  return value;
}
```

```ts
// tests/data/customer-factory.ts
export type Customer = { company: string; phone: string; website: string; city: string; zip: string };

const DEFAULT_CUSTOMER = Object.freeze({
  phone: '0900000000',
  website: 'https://example.com',
  city: 'Ho Chi Minh',
  zip: '700000',
});

function withoutUndefined<T extends object>(obj: T): Partial<T> {
  return Object.fromEntries(Object.entries(obj).filter(([, v]) => v !== undefined)) as Partial<T>;
}

export function buildCustomer(overrides: Partial<Customer> = {}): Customer {
  const unique = `${Date.now()}-${Math.floor(Math.random() * 1000)}`; // tránh trùng khi chạy song song
  return {
    ...DEFAULT_CUSTOMER,
    company: `Auto Co ${unique}`,
    ...withoutUndefined(overrides),
  };
}
```

```ts
// tests/pages/login-page.ts
import { type Page, expect } from '@playwright/test';

export class LoginPage {
  constructor(private readonly page: Page) {}

  async login({ email, password }: { email: string; password: string }) {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
    await this.page.getByLabel('Email Address').fill(email);
    await this.page.getByLabel('Password').fill(password);
    await this.page.getByRole('button', { name: 'Login' }).click();
    await expect(this.page).toHaveURL(/\/admin\/?$/);
  }
}
```

```ts
// tests/pages/customers-page.ts
import { type Page, expect } from '@playwright/test';
import type { Customer } from '../data/customer-factory';

const FIELD_SELECTORS: Record<keyof Customer, string> = {
  company: '#company',
  phone: '#phonenumber',
  website: '#website',
  city: '#city',
  zip: '#zip',
};

export class CustomersPage {
  constructor(private readonly page: Page) {}

  async create(customer: Customer) {
    await this.page.goto('https://crm.anhtester.com/admin/clients/client');
    for (const [key, value] of Object.entries(customer) as [keyof Customer, string][]) {
      await this.page.locator(FIELD_SELECTORS[key]).fill(value);
    }
    await this.page.getByRole('button', { name: 'Save' }).first().click();
    await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/); // đã lưu -> có id
  }

  async search(company: string) {
    await this.page.goto('https://crm.anhtester.com/admin/clients');
    await this.page.getByRole('searchbox').fill(company);
    return this.page.locator('#clients tbody tr').filter({ hasText: company });
  }

  async delete(company: string) {
    const row = await this.search(company);
    await expect(row).toHaveCount(1);
    await row.hover();                                             // link hành động hiện khi hover
    this.page.once('dialog', (dialog) => dialog.accept());          // hộp confirm "Are you sure?"
    await row.getByRole('link', { name: 'Delete' }).click();
    await expect(await this.search(company)).toHaveCount(0);
  }
}
```

```ts
// tests/crm-customers.spec.ts
import { test, expect } from '@playwright/test';
import { requireEnv } from './support/env';
import { buildCustomer, type Customer } from './data/customer-factory';
import { LoginPage } from './pages/login-page';
import { CustomersPage } from './pages/customers-page';

const scenarios: { title: string; overrides: Partial<Customer> }[] = [
  { title: 'khách hàng Hà Nội / Ha Noi customer', overrides: { city: 'Ha Noi', zip: '100000' } },
  { title: 'khách hàng Đà Nẵng / Da Nang customer', overrides: { city: 'Da Nang', phone: undefined } },
];

test.describe('CRM customers (data-driven)', () => {
  let createdCompany: string | undefined;

  test.beforeEach(async ({ page }) => {
    createdCompany = undefined;
    await new LoginPage(page).login({ email: requireEnv('CRM_USER'), password: requireEnv('CRM_PASSWORD') });
  });

  test.afterEach(async ({ page }) => {
    if (createdCompany) {                                          // chỉ dọn khi đã tạo
      await new CustomersPage(page).delete(createdCompany);
    }
  });

  for (const { title, overrides } of scenarios) {
    test(`tạo ${title}`, async ({ page }) => {
      const customer = buildCustomer(overrides);
      const customers = new CustomersPage(page);

      await customers.create(customer);
      createdCompany = customer.company;                           // ghi nhận để cleanup

      const row = await customers.search(customer.company);
      await expect(row).toHaveCount(1);
      await expect(row).toContainText(customer.company);
    });
  }
});
```

**Giải thích / Explanation:**
- `DEFAULT_CUSTOMER` được `Object.freeze` → không test nào sửa được mặc định.
- `withoutUndefined` loại `phone: undefined` → kịch bản Đà Nẵng vẫn có phone mặc định thay vì `undefined` (tránh lỗi `fill(undefined)`).
- Thứ tự spread: **mặc định → company duy nhất → overrides**. Nếu test muốn kiểm tra company rỗng, vẫn ghi đè được.
- `afterEach` chạy **kể cả khi test fail**, và chỉ xoá khi `createdCompany` đã được gán (tức là đã lưu thành công).
- Mỗi worker Playwright chạy file test trong tiến trình riêng, biến `createdCompany` thuộc phạm vi `describe` của tiến trình đó; trong một worker các test chạy tuần tự nên không đè nhau.
- `scenarios` là **mảng object** → thêm kịch bản chỉ thêm một dòng; tên test duy nhất nhờ `title`.

> ⚠️ **Cần kiểm tra lại DOM / Verify on the live DOM:** link "Delete" trong bảng khách hàng của Perfex CRM thường chỉ hiện khi hover hàng và mở hộp `confirm()` của trình duyệt. Hãy mở DevTools xác nhận tên link và cách xác nhận trước khi dựa vào selector này.
