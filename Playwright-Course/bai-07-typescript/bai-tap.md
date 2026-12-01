# 5. Thực hành / Practice — Bài 7: TypeScript

> Làm lần lượt từ dễ đến khó. Mỗi bài có **Đề bài / Task**, **Gợi ý / Hint**, **Tiêu chí đạt / Acceptance criteria**. Đáp án ở cuối file — hãy tự làm trước! 💪
> *Work through the exercises in order; try them yourself before reading the solutions.*
>
> Quay lại bài giảng / Back to lesson: [README.md](./README.md)

## Mục lục / Table of contents

- [Bài 1 — Junior: Chú thích kiểu cho dữ liệu test](#bài-1--junior-chú-thích-kiểu-cho-dữ-liệu-test--annotate-test-data)
- [Bài 2 — Junior+: `any` → `unknown` và hàm đọc biến môi trường](#bài-2--junior-any--unknown-và-hàm-đọc-biến-môi-trường--from-any-to-unknown)
- [Bài 3 — Middle: `interface`, `type` và factory dữ liệu Customer](#bài-3--middle-interface-type-và-factory-dữ-liệu-customer--typed-customer-factory)
- [Bài 4 — Middle+: Type guard cho Book API](#bài-4--middle-type-guard-cho-book-api--book-api-type-guard)
- [Bài 5 — Senior: `LoginPage` có kiểu, chạy được cả bằng Node strip-only](#bài-5--senior-loginpage-có-kiểu-chạy-được-cả-bằng-node-strip-only--erasable-typed-loginpage)
- [Đáp án / Solutions](#đáp-án--solutions)

---

## Bài 1 — Junior: Chú thích kiểu cho dữ liệu test / Annotate test data

**Đề bài / Task**

Cho đoạn JavaScript sau. Hãy chuyển thành file `menu-data.ts` với **chú thích kiểu đầy đủ** cho biến, mảng và hàm. Sau đó chỉ ra (bằng comment) lỗi mà `npx tsc --noEmit` sẽ báo cho dòng cuối.

```js
const baseUrl = 'https://crm.anhtester.com';
const timeoutMs = 10000;
const isHeadless = true;
const menuItems = ['Dashboard', 'Customers', 'Projects', 'Tasks'];

function buildUrl(path) {
  return baseUrl + path;
}

function countMenus(items) {
  return items.length;
}

console.log(buildUrl('/admin/clients'));
console.log(countMenus(menuItems));
console.log(buildUrl(404));
```

**Gợi ý / Hint**

- Kiểu cơ bản: `string`, `number`, `boolean`, `string[]`.
- Hàm cần kiểu tham số **và** kiểu trả về.
- `buildUrl(404)` truyền số vào tham số `string`.

**Tiêu chí đạt / Acceptance criteria**

- Không có `any` (kể cả ngầm định).
- Mỗi hàm có kiểu trả về rõ ràng.
- Ghi đúng mã lỗi TypeScript cho dòng cuối và đưa ra cách sửa.
- Ghi đúng output của 2 dòng `console.log` hợp lệ.

---

## Bài 2 — Junior+: `any` → `unknown` và hàm đọc biến môi trường / From any to unknown

**Đề bài / Task**

1. Viết hàm `requireEnv(name: string): string` — trả về giá trị biến môi trường, ném lỗi rõ nghĩa nếu thiếu hoặc rỗng.
2. Viết hàm `toNumber(value: unknown): number` nhận dữ liệu **chưa biết kiểu** (ví dụ ô CSV hoặc trường JSON):
   - Nếu là `number` hữu hạn → trả về chính nó.
   - Nếu là chuỗi số hợp lệ (có thể có khoảng trắng 2 đầu, ví dụ `' 120000 '`) → trả về số.
   - Còn lại → `throw new Error(...)`.
3. Giải thích (comment) vì sao **không** khai báo `value: any`.

**Gợi ý / Hint**

- `process.env[name]` có kiểu `string | undefined`.
- Thu hẹp kiểu bằng `typeof`. `Number.isFinite()` loại `NaN`, `Infinity`.
- Chuỗi rỗng `''` → `Number('')` là `0` — cẩn thận!

**Tiêu chí đạt / Acceptance criteria**

- `toNumber(5)` → `5`; `toNumber(' 120000 ')` → `120000`; `toNumber('')`, `toNumber('abc')`, `toNumber(null)`, `toNumber(NaN)` → ném lỗi.
- Không dùng `as` hay `any`.
- `requireEnv` không bao giờ trả về `undefined`.

---

## Bài 3 — Middle: `interface`, `type` và factory dữ liệu Customer / Typed Customer factory

**Đề bài / Task**

Cho form "New Customer" của CRM (Company bắt buộc; VAT Number, Phone, Website, City, Zip Code tùy chọn) và trường `status` chỉ nhận `'active'` hoặc `'inactive'`.

1. Tạo `type CustomerStatus`.
2. Tạo `interface Customer` (input khi tạo).
3. Tạo `interface CustomerRecord extends Customer` có thêm `readonly id: number` và `createdAt: string`.
4. Tạo `type CustomerOverrides = ...` dùng utility type.
5. Viết `buildCustomer(overrides?: CustomerOverrides): Customer` tạo dữ liệu **duy nhất** (dùng `Date.now()`).
6. Viết 1 test Playwright (không cần mở trình duyệt) kiểm tra factory.

**Gợi ý / Hint**

- Union literal dùng `type`, không dùng `interface`.
- `Partial<T>` biến mọi thuộc tính thành tùy chọn.
- Spread `...overrides` đặt cuối.

**Tiêu chí đạt / Acceptance criteria**

- Gọi `buildCustomer({ status: 'deleted' })` → lỗi compile.
- Gọi `buildCustomer({ webiste: 'x' })` → lỗi compile.
- Hai lần gọi liên tiếp cho `company` khác nhau (tránh trùng khi chạy song song).
- Test dùng `import { test, expect } from '@playwright/test'`.

---

## Bài 4 — Middle+: Type guard cho Book API / Book API type guard

**Đề bài / Task**

API `GET https://book.anhtester.com/api/book?limit=5&page=1` trả về object có mảng `list`.

1. Mở Swagger (`/swagger`) để chọn **3 trường** của Book mà bạn muốn kiểm tra (đáp án dùng `id`, `name`, `price` làm ví dụ — hãy sửa theo schema thật).
2. Viết `interface Book`, hàm type guard `isBook(value: unknown): value is Book`.
3. Viết `parseBooks(body: unknown): Book[]` — ném lỗi chỉ rõ **phần tử thứ mấy** sai.
4. Viết test Playwright dùng fixture `request`: gọi API, nhận `body: unknown`, parse, rồi kiểm tra `length <= 5` và mọi `name` không rỗng.
5. Viết thêm 1 test **unit** (không gọi mạng) chứng minh `parseBooks` ném lỗi với dữ liệu sai.

**Gợi ý / Hint**

- `typeof x === 'object' && x !== null` để loại `null`.
- `Array.isArray(...)`.
- `expect(() => fn()).toThrow(/.../)`.

**Tiêu chí đạt / Acceptance criteria**

- Không có `any` tường minh; không `as Book` trước khi kiểm tra.
- Thông báo lỗi chứa index, ví dụ `list[1]`.
- Test API dùng web-first/generic assertions của Playwright, không `waitForTimeout`.

---

## Bài 5 — Senior: `LoginPage` có kiểu, chạy được cả bằng Node strip-only / Erasable typed LoginPage

**Đề bài / Task**

Team quyết định bật trong `tsconfig.json`:

```json
"erasableSyntaxOnly": true,
"verbatimModuleSyntax": true
```

Đoạn code sau **vi phạm** cấu hình đó. Hãy viết lại:

```ts
import { Page, Locator, expect } from '@playwright/test';

enum LoginError {
  Empty = 'empty',
  Invalid = 'invalid',
}

export class LoginPage {
  constructor(private readonly page: Page, public readonly path: string = '/admin/authentication') {}

  emailInput(): Locator { return this.page.getByLabel('Email Address'); }

  async login(email: string, password: string) {
    await this.page.goto(this.path);
    await this.emailInput().fill(email);
    await this.page.getByLabel('Password').fill(password);
    await this.page.getByRole('button', { name: 'Login' }).click();
  }
}
```

Yêu cầu:

1. Liệt kê **mọi** vi phạm và giải thích vì sao từng cái bị cấm.
2. Viết lại bằng cú pháp **xóa được**: thay `enum` bằng object `as const` + `type`; bỏ parameter properties; dùng `import type` cho kiểu.
3. Thêm `interface LoginCredentials`, kiểu trả về cho mọi method, locator là `private readonly`, `heading` là `readonly` public.
4. Thêm method `expectLoggedIn(): Promise<void>` (URL `/admin/`, title chứa "Dashboard").
5. Viết test dùng `process.env.CRM_USER`/`CRM_PASSWORD` (qua `requireEnv`).
6. (Bonus) Giải thích: nếu muốn lưu mật khẩu trong object, dùng TS `private` hay `#private`? Vì sao?

**Gợi ý / Hint**

- `const X = { ... } as const; type X = (typeof X)[keyof typeof X];`
- `import { expect, type Locator, type Page } from '@playwright/test'` — `expect` là giá trị, `Locator`/`Page` là kiểu.

**Tiêu chí đạt / Acceptance criteria**

- `npx tsc --noEmit` với 2 cờ trên: 0 lỗi.
- Không `enum`, không parameter properties, không import kiểu thiếu `type`.
- Test đăng nhập thành công bằng locator theo nhãn/vai trò và web-first assertions.

---

# Đáp án / Solutions

## Đáp án Bài 1 / Solution 1

```ts
// menu-data.ts
const baseUrl: string = 'https://crm.anhtester.com';
const timeoutMs: number = 10_000;
const isHeadless: boolean = true;
const menuItems: string[] = ['Dashboard', 'Customers', 'Projects', 'Tasks'];

function buildUrl(path: string): string {
  return baseUrl + path;
}

function countMenus(items: readonly string[]): number {
  return items.length;
}

console.log(buildUrl('/admin/clients')); // Output: https://crm.anhtester.com/admin/clients
console.log(countMenus(menuItems));      // Output: 4
console.log(timeoutMs, isHeadless);      // Output: 10000 true

// console.log(buildUrl(404));
// ❌ error TS2345: Argument of type 'number' is not assignable to parameter of type 'string'.
// ✅ Sửa / Fix: console.log(buildUrl('/404'));  hoặc  buildUrl(String(404))
```

**Giải thích / Explanation**

| Dòng | Giải thích |
|---|---|
| 2–5 | Chú thích kiểu rõ ràng theo yêu cầu bài (thực tế có thể để TS suy luận). `10_000` — dấu `_` giúp dễ đọc số, giá trị vẫn là `10000`. |
| 7 | `path: string` và `): string`. |
| 11 | `readonly string[]` — hàm hứa **không sửa** mảng; vẫn nhận được `string[]` thường. |
| 15–17 | Output đúng như comment. |
| 19–21 | Nếu không có kiểu, JS sẽ in `https://crm.anhtester.com404` — URL sai mà không ai báo. |

---

## Đáp án Bài 2 / Solution 2

```ts
// utils/convert.ts
export function requireEnv(name: string): string {
  const value = process.env[name];          // string | undefined
  if (value === undefined || value.trim() === '') {
    throw new Error(`Thiếu biến môi trường / Missing env var: ${name}`);
  }
  return value;                             // string
}

// Dùng unknown chứ không dùng any: any cho phép gọi value.trim() trên null/number
// mà compiler không cảnh báo → crash lúc chạy. unknown buộc ta kiểm tra typeof trước.
export function toNumber(value: unknown): number {
  if (typeof value === 'number') {
    if (Number.isFinite(value)) return value;
    throw new Error(`Số không hữu hạn / Non-finite number: ${value}`);
  }
  if (typeof value === 'string') {
    const trimmed = value.trim();
    const parsed = Number(trimmed);
    if (trimmed !== '' && Number.isFinite(parsed)) return parsed;
  }
  throw new Error(`Không chuyển được sang số / Cannot convert to number: ${JSON.stringify(value)}`);
}
```

```ts
// tests/convert.spec.ts
import { test, expect } from '@playwright/test';
import { toNumber } from '../utils/convert';

test('toNumber handles unknown input safely', () => {
  expect(toNumber(5)).toBe(5);
  expect(toNumber(' 120000 ')).toBe(120000);
  for (const bad of ['', 'abc', null, Number.NaN, undefined, {}]) {
    expect(() => toNumber(bad)).toThrow();
  }
});
```

Kết quả / Result: test pass (1 passed).

| Điểm | Giải thích |
|---|---|
| `value === undefined \|\| value.trim() === ''` | Sau vế trái, TS biết `value` là `string` nên gọi `.trim()` hợp lệ. |
| `typeof value === 'number'` | Thu hẹp `unknown` → `number`. `NaN` có `typeof` là `'number'` nên phải thêm `Number.isFinite`. |
| `trimmed !== ''` | Chặn bẫy `Number('') === 0`. |
| `JSON.stringify(value)` | In giá trị gây lỗi; `JSON.stringify(undefined)` trả về `undefined` (không crash) → thông điệp vẫn đọc được. |
| Mảng `bad` | Kiểu suy luận là union các phần tử — truyền vào tham số `unknown` luôn hợp lệ. |

---

## Đáp án Bài 3 / Solution 3

```ts
// types/crm.ts
export type CustomerStatus = 'active' | 'inactive';

export interface Customer {
  company: string;
  vat?: string;
  phone?: string;
  website?: string;
  city?: string;
  zip?: string;
  status: CustomerStatus;
}

export interface CustomerRecord extends Customer {
  readonly id: number;
  createdAt: string;
}

export type CustomerOverrides = Partial<Customer>;
```

```ts
// data/customer-factory.ts
import type { Customer, CustomerOverrides } from '../types/crm';

let counter = 0;

export function buildCustomer(overrides: CustomerOverrides = {}): Customer {
  counter += 1;
  const unique = `${Date.now()}-${process.pid}-${counter}`;
  return {
    company: `PW Auto ${unique}`,
    phone: '0909123456',
    website: `https://pw-auto-${unique}.example.com`,
    city: 'Ho Chi Minh',
    status: 'active',
    ...overrides,
  };
}
```

```ts
// tests/customer-factory.spec.ts
import { test, expect } from '@playwright/test';
import { buildCustomer } from '../data/customer-factory';

test('buildCustomer creates unique typed data with overrides', () => {
  const a = buildCustomer();
  const b = buildCustomer({ city: 'Ha Noi', status: 'inactive' });

  expect(a.company).not.toBe(b.company);
  expect(a.status).toBe('active');
  expect(b).toMatchObject({ city: 'Ha Noi', status: 'inactive' });

  // buildCustomer({ status: 'deleted' });
  // ❌ TS2322: Type '"deleted"' is not assignable to type 'CustomerStatus | undefined'.
  // buildCustomer({ webiste: 'x' });
  // ❌ TS2561: Object literal may only specify known properties, but 'webiste' does not exist in type 'Partial<Customer>'. Did you mean to write 'website'?
});
```

Kết quả / Result: `1 passed`.

| Điểm | Giải thích |
|---|---|
| `type CustomerStatus` | Union literal — chỉ `type` làm được. |
| `interface CustomerRecord extends Customer` | Bản ghi đã lưu = input + `id` chỉ đọc + `createdAt`. |
| `Partial<Customer>` | Không lặp lại danh sách trường. |
| `unique = Date.now() + pid + counter` | `Date.now()` có thể trùng nếu gọi 2 lần trong cùng 1 ms; `counter` và `process.pid` (mỗi worker Playwright là 1 process) đảm bảo duy nhất. |
| `...overrides` cuối cùng | Ghi đè mặc định. |

> Lưu ý: vì `overrides` là `Partial`, người gọi có thể truyền `{ company: undefined }` (trừ khi bật `exactOptionalPropertyTypes`). Với dữ liệu test, chấp nhận được; dự án nghiêm ngặt hơn có thể bật cờ đó.

---

## Đáp án Bài 4 / Solution 4

> ⚠️ Tên trường `id`, `name`, `price` là ví dụ — đối chiếu với https://book.anhtester.com/swagger và sửa nếu schema khác.

```ts
// types/book.ts
export interface Book {
  id: string | number;
  name: string;
  price: number;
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

export function parseBooks(body: unknown): Book[] {
  if (!isRecord(body) || !Array.isArray(body.list)) {
    throw new Error(`Response thiếu mảng "list": ${JSON.stringify(body)?.slice(0, 200)}`);
  }
  const books: Book[] = [];
  body.list.forEach((item: unknown, index: number) => {
    if (!isBook(item)) {
      throw new Error(`list[${index}] không phải Book / is not a Book: ${JSON.stringify(item)}`);
    }
    books.push(item); // item đã được thu hẹp thành Book — không cần "as"
  });
  return books;
}
```

```ts
// tests/book-api.spec.ts
import { test, expect } from '@playwright/test';
import { parseBooks } from '../types/book';

test('GET /api/book returns valid books', async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/api/book', {
    params: { limit: 5, page: 1 },
  });
  expect(res.status()).toBe(200);

  const body: unknown = await res.json();
  const books = parseBooks(body);          // Book[]

  expect(books.length).toBeLessThanOrEqual(5);
  for (const book of books) {
    expect(book.name.trim()).not.toBe('');
  }
});

test('parseBooks rejects invalid payloads', () => {
  expect(() => parseBooks({ items: [] })).toThrow(/"list"/);
  expect(() => parseBooks(null)).toThrow(/"list"/);
  expect(() =>
    parseBooks({ list: [{ id: 1, name: 'OK', price: 10 }, { id: 2, name: 'Bad', price: '10' }] }),
  ).toThrow(/list\[1\]/);
});
```

Kết quả / Result (khi schema khớp): `2 passed`.

| Điểm | Giải thích |
|---|---|
| `isRecord` | Loại `null` và mảng (vì `typeof [] === 'object'`). |
| `value is Book` | Type predicate — sau `if (!isBook(item)) throw`, TS biết `item` là `Book`. |
| `forEach((item: unknown, index: number) => …)` | `body.list` sau `Array.isArray` là `any[]`; ghi rõ `item: unknown` để không để `any` lọt qua. |
| `JSON.stringify(body)?.slice` | `JSON.stringify(undefined)` trả `undefined` → `?.` tránh crash khi tạo thông điệp lỗi. |
| Test unit thứ 2 | Không cần mạng; chứng minh guard từ chối đúng phần tử `list[1]` có `price` là chuỗi. |

---

## Đáp án Bài 5 / Solution 5

**1. Các vi phạm / Violations**

| Vi phạm | Cờ bắt lỗi | Vì sao |
|---|---|---|
| `import { Page, Locator, expect }` — `Page`, `Locator` chỉ là kiểu | `verbatimModuleSyntax` | Import được giữ nguyên khi chạy; Node strip-only sẽ cố nhập một giá trị không tồn tại → lỗi. Phải đánh dấu `type`. |
| `enum LoginError` | `erasableSyntaxOnly` | `enum` sinh ra object lúc chạy — không xóa được. |
| `constructor(private readonly page: Page, public readonly path ...)` | `erasableSyntaxOnly` | Parameter properties sinh ra lệnh gán `this.page = page` — không xóa được. |
| `async login(...)` không có kiểu trả về | (không phải lỗi compile) | Quy ước team: method public phải có kiểu trả về rõ ràng. |

**2–4. Viết lại / Rewrite**

```ts
// pages/login-page.ts
import { expect, type Locator, type Page } from '@playwright/test';

export const LoginError = {
  Empty: 'empty',
  Invalid: 'invalid',
} as const;
export type LoginError = (typeof LoginError)[keyof typeof LoginError]; // 'empty' | 'invalid'

export interface LoginCredentials {
  email: string;
  password: string;
}

export class LoginPage {
  readonly heading: Locator;
  private readonly page: Page;
  private readonly path: string;
  private readonly emailInput: Locator;
  private readonly passwordInput: Locator;
  private readonly submitButton: Locator;

  constructor(page: Page, path: string = '/admin/authentication') {
    this.page = page;
    this.path = path;
    this.heading = page.getByRole('heading', { name: 'Login' });
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.submitButton = page.getByRole('button', { name: 'Login' });
  }

  async goto(): Promise<void> {
    await this.page.goto(this.path);
    await expect(this.heading).toBeVisible();
  }

  async login({ email, password }: LoginCredentials): Promise<void> {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }

  async expectLoggedIn(): Promise<void> {
    await expect(this.page).toHaveURL(/\/admin\/?$/);
    await expect(this.page).toHaveTitle(/Dashboard/);
  }
}
```

**5. Test**

```ts
// tests/login.spec.ts
import { test } from '@playwright/test';
import { LoginPage } from '../pages/login-page';

function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing env var: ${name}`);
  return value;
}

test('admin logs in to CRM', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login({
    email: requireEnv('CRM_USER'),
    password: requireEnv('CRM_PASSWORD'),
  });
  await loginPage.expectLoggedIn();
});
```

Kết quả / Result: `npx tsc --noEmit` → không có output (exit code 0); `npx playwright test tests/login.spec.ts` → `1 passed`.

| Điểm | Giải thích |
|---|---|
| `import { expect, type Locator, type Page }` | `type` inline: phần kiểu bị xóa, `expect` giữ lại. |
| `LoginError` object + type cùng tên | Thay `enum`: vẫn viết `LoginError.Invalid`, kiểu là `'empty' \| 'invalid'`. Là JavaScript hợp lệ sau khi xóa `as const`. |
| Khai báo thuộc tính trong thân class + gán trong constructor | Thay parameter properties — chỉ còn cú pháp xóa được. |
| `path: string = '/admin/authentication'` | Tham số mặc định (cú pháp JavaScript) — được phép. |
| `heading` public readonly | Test có thể assert; không gán lại được. |
| `Promise<void>` | Kiểu trả về rõ ràng cho mọi method public. |

**6. Bonus — `private` hay `#private` cho mật khẩu?**

Dùng **`#private`** (hoặc tốt nhất: **không lưu** mật khẩu trong Page Object, chỉ truyền vào `login()`). TS `private` bị xóa khi chạy: `JSON.stringify(loginPage)`, `console.log`, hay attachment trong report có thể làm lộ mật khẩu; `(obj as any).password` cũng đọc được. `#password` thì không xuất hiện trong `JSON.stringify`/`Object.keys` và không truy cập được từ ngoài class kể cả lúc chạy.

---

Quay lại / Back: [README.md](./README.md) · Phỏng vấn / Interview: [phong-van.md](./phong-van.md)
