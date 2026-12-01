# 5. Thực hành / Practice — Bài 6: async/await, import/export, try...catch

> Quay lại bài học / Back to lesson: [README.md](./README.md) · Phỏng vấn / Interview: [phong-van.md](./phong-van.md)
>
> Quy ước / Conventions: credentials chỉ lấy từ `process.env.CRM_USER` / `process.env.CRM_PASSWORD`. Dữ liệu tạo trên demo dùng chung phải **unique** (`Date.now()`) và **được dọn dẹp**.

---

## Đề bài / Exercises

### Bài 1 — Junior: Sửa lỗi quên await / Fix the forgot-await bugs

**Đề bài / Task**: Đoạn test sau đôi khi PASS dù trang login bị lỗi, đôi khi báo "Target page, context or browser has been closed". Hãy tìm **tất cả** chỗ sai và sửa lại.

```ts
import { test, expect } from '@playwright/test';

test('trang login CRM hiển thị đủ thành phần', async ({ page }) => {
  page.goto('https://crm.anhtester.com/admin/authentication');
  const heading = await page.getByRole('heading', { name: 'Login' });
  expect(heading).toBeVisible();
  expect(page.getByLabel('Email Address')).toBeVisible();
  expect(page.getByLabel('Password')).toBeVisible();
  const linkCount = page.getByRole('link', { name: 'Forgot Password?' }).count();
  expect(linkCount).toBe(1);
});
```

**Gợi ý / Hint**: Hàm nào trả `Promise`? `getByRole` có trả Promise không? `count()` thì sao?

**Tiêu chí đạt / Done when**:
- Mọi lệnh trả Promise đều được `await`; không còn `await` thừa trước locator.
- Dùng web-first assertion (`await expect(locator)...`).
- Giải thích được vì sao bản gốc có thể PASS giả.

---

### Bài 2 — Junior+: Gọi API Book bằng fetch + async/await / Fetch the Book API

**Đề bài / Task**: Viết file `books.mjs` (Node 18+) gồm hàm `getBooks(limit)` gọi `https://book.anhtester.com/api/book?limit=<limit>` và trả về **mảng sách** (`list`). Gọi `getBooks(3)` và in ra số lượng. Nếu HTTP không thành công, hàm phải **ném Error** có status và URL.

**Gợi ý / Hint**: `fetch` không tự reject với 404/500 → kiểm tra `response.ok`. File `.mjs` cho phép top-level `await`.

**Tiêu chí đạt / Done when**:
- Dùng `async/await`, không dùng `.then`.
- `throw new Error(...)` với message chứa status + URL.
- Caller có `try...catch` in lỗi rõ ràng và đặt `process.exitCode = 1` khi lỗi (không nuốt lỗi).

---

### Bài 3 — Middle: Tuần tự vs song song / Sequential vs Promise.all

**Đề bài / Task**: Với 3 endpoint `/api/book?limit=3`, `/api/category-book`, `/api/user?limit=1`:
1. Viết `loadSequential()` dùng `for...of`.
2. Viết `loadParallel()` dùng `Promise.all`.
3. Viết `loadWithForEach()` dùng `forEach(async ...)` và **chứng minh** nó trả về trước khi dữ liệu về.
4. In thời gian của từng cách (`performance.now()`).
5. Viết thêm `healthCheck(paths)` dùng `Promise.allSettled` trả về danh sách endpoint lỗi.

**Gợi ý / Hint**: Viết helper `getJson(path)` dùng chung. Kết quả `Promise.all` theo **thứ tự đầu vào**.

**Tiêu chí đạt / Done when**:
- `loadParallel` nhanh hơn `loadSequential` (thường gần bằng request chậm nhất).
- `loadWithForEach` cho thấy mảng kết quả rỗng tại thời điểm hàm return.
- `healthCheck(['/api/book?limit=1', '/api/khong-ton-tai'])` trả về đúng 1 endpoint lỗi.

---

### Bài 4 — Middle+: Tách module + waitForResponse / Modules + waitForResponse

**Đề bài / Task**: Tổ chức code thành module:
- `helpers/env.ts`: `requireEnv(name)` ném lỗi rõ ràng nếu thiếu biến.
- `pages/LoginPage.ts`, `pages/CustomersPage.ts` (named export), `pages/index.ts` (barrel).
- `CustomersPage.search(text)` phải trả về **response AJAX** của bảng (dùng `Promise.all` + `waitForResponse` + `fill`).
- Test `tests/customers-search.spec.ts`: login, mở Customers, tìm theo chuỗi unique không tồn tại, khẳng định response 200 và bảng hiển thị trạng thái rỗng.

**Gợi ý / Hint**: DataTables của Perfex gọi AJAX tới URL chứa `/admin/clients/table` (kiểm tra trong DevTools → Network). Đăng ký `waitForResponse` **trước** khi `fill`.

**Tiêu chí đạt / Done when**:
- Không có selector hay credential nào nằm trong file test.
- Chỉ named export; test import từ barrel `../pages`.
- Không có `waitForTimeout`.

---

### Bài 5 — Senior: Tạo + dọn dẹp dữ liệu với lỗi có ngữ cảnh / Create & clean up with contextual errors

**Đề bài / Task**: Trên Book API, viết module `helpers/categoryApi.ts`:
- `createCategory(request, token, name)` — `POST /api/category-book`.
- `deleteCategory(request, token, name)` — `DELETE /api/category-book/{name}`.
- Lớp lỗi `ApiError` (có `status`, `method`, `url`, `body`, `cause`).
- Test: đăng ký user unique (`POST /api/register`), login lấy token (`POST /api/login`), tạo **3 category** unique **song song**, kiểm tra chúng xuất hiện trong `GET /api/category-book`, rồi **luôn** xóa trong `finally` bằng `Promise.allSettled`. Nếu cleanup lỗi mà test chính thành công → test phải fail với danh sách category chưa xóa được. Nếu test chính đã lỗi → **không được che** lỗi gốc.

**Gợi ý / Hint**: Tên category ≤ 24 ký tự, không có `/`. `Date.now()` có 13 chữ số → dùng `Date.now().toString(36)`. Response login có token — hãy kiểm tra cấu trúc thật trong Swagger (`/swagger`) để lấy đúng field.

**Tiêu chí đạt / Done when**:
- Mọi lỗi API đều có message dạng `POST /api/category-book -> 400: <body>`.
- Cleanup chạy kể cả khi assertion fail.
- Lỗi cleanup không che lỗi gốc.

---

## Đáp án / Solutions

### Đáp án Bài 1

```ts
import { test, expect } from '@playwright/test';

test('trang login CRM hiển thị đủ thành phần', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');

  const heading = page.getByRole('heading', { name: 'Login' });
  await expect(heading).toBeVisible();
  await expect(page.getByLabel('Email Address')).toBeVisible();
  await expect(page.getByLabel('Password')).toBeVisible();
  await expect(page.getByRole('link', { name: 'Forgot Password?' })).toHaveCount(1);
});
```

Giải thích / Explanation:

| Lỗi gốc | Sửa | Vì sao |
|---|---|---|
| `page.goto(...)` không await | `await page.goto(...)` | Các bước sau chạy khi trang chưa tải |
| `await page.getByRole(...)` | Bỏ `await` | Tạo locator là **đồng bộ**; `await` thừa gây hiểu nhầm |
| `expect(heading).toBeVisible()` | `await expect(...)` | Web-first assertion trả Promise; không await thì không ai chờ kết quả → lỗi bị bỏ qua hoặc xảy ra sau khi test đóng page |
| `.count()` không await → `linkCount` là Promise; `expect(Promise).toBe(1)` fail khó hiểu | `await expect(locator).toHaveCount(1)` | Có retry, message rõ |

Vì sao PASS giả: hàm test kết thúc ngay sau khi "bắn" các lệnh; các assertion chưa kịp reject thì test đã được đánh dấu xong.

---

### Đáp án Bài 2

```js
// books.mjs
const BASE = 'https://book.anhtester.com';

export async function getBooks(limit) {
  const url = `${BASE}/api/book?limit=${limit}`;
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`GET ${url} thất bại: HTTP ${response.status}`);
  }
  const data = await response.json();
  if (!Array.isArray(data.list)) {
    throw new Error(`Response của ${url} không có mảng "list"`);
  }
  return data.list;
}

try {
  const books = await getBooks(3);
  console.log(`Nhận được ${books.length} cuốn sách`);
} catch (error) {
  console.error('Không lấy được sách:', error instanceof Error ? error.message : error);
  process.exitCode = 1;
}
```

Chạy: `node books.mjs` → **Kết quả / Output**:

```text
Nhận được 3 cuốn sách
```

Giải thích:
1. `export async function` — vừa dùng được ở file khác, vừa trả Promise.
2. Kiểm tra `response.ok` vì `fetch` chỉ reject khi lỗi mạng.
3. Kiểm tra `Array.isArray(data.list)` — phòng API đổi cấu trúc, lỗi nói rõ nguyên nhân thay vì `Cannot read properties of undefined`.
4. Caller bắt lỗi, in message và đặt `process.exitCode = 1` → CI biết script thất bại (không nuốt lỗi).

---

### Đáp án Bài 3

```js
// load.mjs
const BASE = 'https://book.anhtester.com';
const PATHS = ['/api/book?limit=3', '/api/category-book', '/api/user?limit=1'];

async function getJson(path) {
  const res = await fetch(`${BASE}${path}`);
  if (!res.ok) throw new Error(`GET ${path} -> HTTP ${res.status}`);
  return res.json();
}

async function loadSequential() {
  const results = [];
  for (const path of PATHS) {
    results.push(await getJson(path));
  }
  return results;
}

async function loadParallel() {
  return Promise.all(PATHS.map((path) => getJson(path)));
}

async function loadWithForEach() {
  const results = [];
  PATHS.forEach(async (path) => {
    results.push(await getJson(path));
  });
  return results; // ❌ trả về khi mảng còn rỗng
}

async function healthCheck(paths) {
  const settled = await Promise.allSettled(paths.map((p) => getJson(p)));
  return settled
    .map((r, i) => ({ path: paths[i], result: r }))
    .filter(({ result }) => result.status === 'rejected')
    .map(({ path, result }) => ({ path, reason: result.reason.message }));
}

async function timed(label, fn) {
  const start = performance.now();
  const value = await fn();
  console.log(`${label}: ${Math.round(performance.now() - start)}ms`);
  return value;
}

await timed('sequential', loadSequential);
const [books] = await timed('parallel', loadParallel);
console.log('Books trong parallel:', books.list.length);

const fe = await timed('forEach', loadWithForEach);
console.log('forEach trả về số phần tử:', fe.length);

console.log(await healthCheck(['/api/book?limit=1', '/api/khong-ton-tai']));
```

**Kết quả / Output** (thời gian minh họa):

```text
sequential: 950ms
parallel: 360ms
Books trong parallel: 3
forEach: 0ms
forEach trả về số phần tử: 0
[ { path: '/api/khong-ton-tai', reason: 'GET /api/khong-ton-tai -> HTTP 404' } ]
```

Giải thích:
- `loadSequential`: mỗi `await` trong vòng lặp chặn vòng lặp → tổng = cộng dồn.
- `loadParallel`: `map` gọi `getJson` 3 lần **ngay lập tức** → 3 request chạy đồng thời; `Promise.all` chờ tất cả, thứ tự kết quả theo `PATHS`.
- `loadWithForEach`: `forEach` không chờ callback async → return mảng rỗng (0ms). Các request vẫn chạy ngầm và lỗi (nếu có) thành *unhandled rejection*.
- `healthCheck`: `allSettled` không fail-fast → biết đầy đủ endpoint nào hỏng. (Nếu endpoint không tồn tại trả mã khác 404, message sẽ hiển thị đúng mã đó.)

---

### Đáp án Bài 4

```ts
// helpers/env.ts
export function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) {
    throw new Error(`Thiếu biến môi trường "${name}" — hãy khai báo trong .env / Missing env var`);
  }
  return value;
}
```

```ts
// pages/LoginPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly email: Locator;
  readonly password: Locator;
  readonly submit: Locator;

  constructor(private readonly page: Page) {
    this.email = page.getByLabel('Email Address');
    this.password = page.getByLabel('Password');
    this.submit = page.getByRole('button', { name: 'Login' });
  }

  async goto(): Promise<void> {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
  }

  async login(email: string, password: string): Promise<void> {
    await this.email.fill(email);
    await this.password.fill(password);
    await this.submit.click();
    await expect(this.page).toHaveTitle('Dashboard');
  }
}
```

```ts
// pages/CustomersPage.ts
import { type Page, type Locator, type Response, expect } from '@playwright/test';

export class CustomersPage {
  readonly searchBox: Locator;
  readonly table: Locator;

  constructor(private readonly page: Page) {
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
    this.table = page.locator('table#clients');
  }

  async goto(): Promise<void> {
    await this.page.locator('#side-menu').getByRole('link', { name: 'Customers' }).click();
    await expect(this.page).toHaveURL(/\/admin\/clients/);
    await expect(this.table).toBeVisible();
  }

  async search(text: string): Promise<Response> {
    const [response] = await Promise.all([
      this.page.waitForResponse(
        (r) => r.url().includes('/admin/clients/table') && r.request().method() === 'POST',
      ),
      this.searchBox.fill(text),
    ]);
    return response;
  }
}
```

```ts
// pages/index.ts
export { LoginPage } from './LoginPage';
export { CustomersPage } from './CustomersPage';
```

```ts
// tests/customers-search.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage, CustomersPage } from '../pages';
import { requireEnv } from '../helpers/env';

test('tìm customer không tồn tại → bảng rỗng', async ({ page }) => {
  const loginPage = new LoginPage(page);
  const customersPage = new CustomersPage(page);

  await loginPage.goto();
  await loginPage.login(requireEnv('CRM_USER'), requireEnv('CRM_PASSWORD'));
  await customersPage.goto();

  const response = await customersPage.search(`khong-ton-tai-${Date.now()}`);
  expect(response.status()).toBe(200);
  await expect(customersPage.table.locator('tbody tr')).toHaveCount(1);
  await expect(customersPage.table.locator('td.dataTables_empty')).toBeVisible();
});
```

Giải thích:
1. `requireEnv` fail ngay với message rõ ràng thay vì `fill(undefined)` gây lỗi khó hiểu.
2. `search()` dùng `Promise.all([waitForResponse, fill])` — listener đăng ký **trước** hành động gây request → không race.
3. 🔎 Các giả định cần xác nhận trên DOM/Network thật: URL `/admin/clients/table`, method POST, ô trống của DataTables có class `dataTables_empty` (mặc định của DataTables). Nếu Perfex debounce ô search, `waitForResponse` vẫn chờ được (mặc định tới timeout của action).
4. Test không chứa selector hay credential — chỉ gọi nghiệp vụ.

---

### Đáp án Bài 5

```ts
// helpers/apiError.ts
export class ApiError extends Error {
  constructor(
    message: string,
    readonly details: { method: string; url: string; status?: number; body?: string },
    options?: { cause?: unknown },
  ) {
    super(message, options);
    this.name = 'ApiError';
  }
}
```

```ts
// helpers/categoryApi.ts
import { type APIRequestContext, type APIResponse } from '@playwright/test';
import { ApiError } from './apiError';

export const BOOK_BASE = 'https://book.anhtester.com';

async function ensureOk(res: APIResponse, method: string, path: string): Promise<APIResponse> {
  if (!res.ok()) {
    const body = await res.text();
    throw new ApiError(`${method} ${path} -> ${res.status()}: ${body.slice(0, 300)}`, {
      method,
      url: res.url(),
      status: res.status(),
      body,
    });
  }
  return res;
}

export async function registerAndLogin(request: APIRequestContext): Promise<string> {
  const email = `auto_${Date.now()}@example.com`;
  const password = `Pw_${Date.now()}`;

  await ensureOk(
    await request.post(`${BOOK_BASE}/api/register`, { data: { name: 'Auto Tester', email, password } }),
    'POST',
    '/api/register',
  );
  const loginRes = await ensureOk(
    await request.post(`${BOOK_BASE}/api/login`, { data: { email, password } }),
    'POST',
    '/api/login',
  );
  const body = await loginRes.json();
  // Response login: { msg, accessToken, exp }
  const token: unknown = body.accessToken;
  if (typeof token !== 'string') {
    throw new Error(`Không tìm thấy token trong response login: ${JSON.stringify(body).slice(0, 200)}`);
  }
  return token;
}

const auth = (token: string) => ({ Authorization: `Bearer ${token}` });

export async function createCategory(request: APIRequestContext, token: string, name: string) {
  const path = '/api/category-book';
  try {
    const res = await request.post(`${BOOK_BASE}${path}`, { headers: auth(token), data: { name } });
    return await ensureOk(res, 'POST', path);
  } catch (error) {
    if (error instanceof ApiError) throw error;
    throw new ApiError(`POST ${path} lỗi mạng khi tạo "${name}"`, { method: 'POST', url: path }, { cause: error });
  }
}

export async function deleteCategory(request: APIRequestContext, token: string, name: string) {
  const path = `/api/category-book/${encodeURIComponent(name)}`;
  const res = await request.delete(`${BOOK_BASE}${path}`, { headers: auth(token) });
  return ensureOk(res, 'DELETE', path);
}

export async function listCategoryNames(request: APIRequestContext): Promise<string[]> {
  const res = await ensureOk(await request.get(`${BOOK_BASE}/api/category-book`), 'GET', '/api/category-book');
  const body = await res.json();
  const items: Array<{ name?: string }> = Array.isArray(body) ? body : (body.list ?? []);
  return items.map((c) => c.name ?? '');
}
```

```ts
// tests/category-cleanup.spec.ts
import { test, expect } from '@playwright/test';
import {
  registerAndLogin,
  createCategory,
  deleteCategory,
  listCategoryNames,
} from '../helpers/categoryApi';

test('tạo 3 category song song và luôn dọn dẹp', async ({ request }) => {
  const token = await registerAndLogin(request);
  const suffix = Date.now().toString(36);                 // ~8 ký tự
  const names = ['A', 'B', 'C'].map((k) => `Auto-${k}-${suffix}`); // <= 24 ký tự, không có "/"

  let mainError: unknown;
  try {
    const results = await Promise.allSettled(names.map((n) => createCategory(request, token, n)));
    const failed = results.filter((r): r is PromiseRejectedResult => r.status === 'rejected');
    if (failed.length > 0) {
      throw new AggregateError(failed.map((f) => f.reason), `Tạo ${failed.length}/3 category thất bại`);
    }

    const allNames = await listCategoryNames(request);
    for (const n of names) {
      expect(allNames, `Category "${n}" phải có trong danh sách`).toContain(n);
    }
  } catch (error) {
    mainError = error;
    throw error;
  } finally {
    const cleanup = await Promise.allSettled(names.map((n) => deleteCategory(request, token, n)));
    const notDeleted = names.filter((_, i) => cleanup[i].status === 'rejected');
    if (notDeleted.length > 0) {
      const msg = `Cleanup: chưa xóa được ${notDeleted.join(', ')}`;
      if (mainError) {
        console.warn(msg); // không che lỗi gốc / don't mask the original error
      } else {
        throw new Error(msg);
      }
    }
  }
});
```

Giải thích / Explanation:

1. **`ensureOk`** gom logic "kiểm tra status + đọc body + ném `ApiError`" một chỗ → mọi lỗi đều có dạng `POST /api/category-book -> 400: {...}`.
2. **`createCategory`** dùng `try/catch` hẹp: `ApiError` được ném nguyên; lỗi khác (mạng) được bọc kèm `cause` — **không nuốt**.
3. **Tạo song song bằng `allSettled`** (không phải `all`): nếu 1 cái lỗi, ta vẫn biết 2 cái kia đã tạo được → cleanup đúng. `AggregateError` gom nhiều lỗi thành một.
4. **`mainError`** ghi nhớ lỗi chính. Trong `finally`, nếu đã có lỗi chính thì chỉ `console.warn` lỗi cleanup — vì `throw` trong `finally` sẽ **thay thế** lỗi gốc, khiến người đọc report bị lạc hướng.
5. Xóa cả category chưa tạo được là chấp nhận được: `deleteCategory` sẽ fail (404) → nhưng khi đó `mainError` đã tồn tại nên chỉ cảnh báo. Nâng cao hơn: chỉ xóa những category có kết quả `fulfilled`.
6. 🔎 Kiểm tra Swagger: body bắt buộc của `/api/register` (có thể cần thêm field), tên field token, và quyền của user mới có được tạo category không (nếu cần quyền admin, dùng tài khoản admin từ biến môi trường thay vì đăng ký mới).
