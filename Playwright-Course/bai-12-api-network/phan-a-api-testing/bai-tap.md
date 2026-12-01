# 5. Thực hành / Practice — Bài 12 (Phần A): API Testing

> Hệ thống / System: Book API `https://book.anhtester.com` (Swagger: `/swagger`, OpenAPI JSON: `/swagger/json`).
> Giả định cấu hình / Assumed config: project `api` với `baseURL` = Book API, file test đuôi `.api.spec.ts` (xem [README mục 2](./README.md#2-fixture-request-và-project-api--the-request-fixture--the-api-project)).
> Chỗ nào đánh dấu **(verify)** là tên field / mã status chưa xác minh — hãy kiểm tra bằng Swagger hoặc `console.log(Object.keys(body))` trước khi chốt assertion.

| # | Cấp độ / Level | Chủ đề / Topic |
|---|---|---|
| 1 | Junior | HTTP status code với `POST /api/status` |
| 2 | Junior+ | GET: status, header, body JSON, chi tiết theo id |
| 3 | Middle | Bearer token + CRUD category có dọn dữ liệu |
| 4 | Middle+ | Param & Pagination có max guard |
| 5 | Senior | Mini API framework: fixtures, clients, builders, cleanup + multipart |

---

## Bài 1 — Junior: Bảng status code / Status-code table

**Đề bài / Task:** Viết test tham số hoá (data-driven) gọi `POST /api/status` với các mã `200, 201, 204, 400, 401, 403, 404, 422, 500, 503`. Mỗi mã là **một test riêng** có tên `status <code>`. Kiểm tra:
- `res.status()` đúng bằng mã đã gửi.
- `res.ok()` đúng với nhóm 2xx.
- Với 4xx ghi chú loại lỗi `client`, 5xx là `server` (in ra console).

**Gợi ý / Hint:** mảng + `for...of` bên ngoài `test(...)`; `data: { code }`; 204 thường **không có body** → đừng gọi `res.json()`.

**Tiêu chí đạt / Pass criteria:** 10 test riêng biệt trong report; không dùng `res.json()` cho 204; assertion so sánh **số** status, không chỉ `ok()`.

---

## Bài 2 — Junior+: Đọc sách / Reading books

**Đề bài / Task:**
1. `GET /api/book?limit=3` → status 200, header `content-type` chứa `application/json`, `body.list` là mảng, độ dài ≤ 3.
2. Lấy id của phần tử đầu tiên, gọi `GET /api/book/{id}` → 200 và body chứa id đó.
3. `GET /api/book/khong-ton-tai-<timestamp>` → status **không** phải 2xx (ghi lại mã thực tế).

**Gợi ý / Hint:** `params: { limit: 3 }`; key header viết thường; viết hàm `bookIdOf()` lấy `id` (kiểu string theo Swagger); `test.skip()` nếu list rỗng.

**Tiêu chí đạt:** không gọi `res.json()` trước khi kiểm tra status; dùng `encodeURIComponent`; mọi `expect` quan trọng có message chứa body khi fail.

---

## Bài 3 — Middle: Vòng đời category có xác thực / Authenticated category lifecycle

**Đề bài / Task:**
1. Helper `getToken(api)`: đăng ký user ngẫu nhiên (`POST /api/register` → 201) rồi đăng nhập (`POST /api/login` → 200), trả JWT.
2. Test negative: `POST /api/category-book` **không token** → 401 hoặc 403.
3. Test positive: tạo category unique (≤ 24 ký tự, không `/`) → `PUT /api/category-book` `{ name, newName, isActive: true }` → `GET /api/category-book` chứa `newName` → `DELETE /api/category-book/{newName}` → GET lại không còn.
4. Dữ liệu phải được dọn **kể cả khi test fail giữa chừng**.

**Gợi ý / Hint:** lấy token trong `beforeAll` với `playwright.request.newContext`; biến `current` theo dõi tên hiện tại; `try/finally`.

**Tiêu chí đạt:** không hard-code token/email/password thật; header đúng định dạng `Bearer <token>`; có `finally` hoặc `afterEach` dọn dẹp; xoá idempotent (bỏ qua 404).

---

## Bài 4 — Middle+: Phân trang an toàn / Safe pagination

**Đề bài / Task:**
1. Viết `fetchAll(api, query, limit, maxPages)` đọc mọi trang `GET /api/book` với `limit`/`page`, dừng khi trang thiếu phần tử, **ném lỗi** khi vượt `maxPages` hoặc khi trang `n` trùng trang `n-1`.
2. Test A: các trang **không chồng lấn** — với `limit=5`, id của trang 1 và trang 2 không trùng nhau.
3. Test B: mọi kết quả `search=<keyword>` đều chứa keyword (không phân biệt hoa thường).
4. Test C: `fetchAll` với `maxPages=1` và `limit=1` trên dữ liệu có ≥ 2 sách phải **ném lỗi** "vượt quá".

**Gợi ý / Hint:** `params` gộp bằng spread; dùng `Set` để kiểm tra trùng id; `await expect(promise).rejects.toThrow(...)`.

**Tiêu chí đạt:** không có `while (true)`; không nối chuỗi query thủ công; hàm có kiểu TypeScript rõ ràng.

---

## Bài 5 — Senior: Mini API framework

**Đề bài / Task:** Xây khung tối thiểu:
- `api/config.ts` (BOOK_URL, ENDPOINTS), `api/models/*.ts`.
- `BaseClient` (generic `expectJson<T>`), `AuthClient`, `CategoryClient`.
- `CategoryBuilder` (tên unique, fluent `withName`, `inactive`).
- Fixtures: `authToken` (**worker-scoped**), `authedApi` (context có Bearer), `cleanup` (LIFO, lỗi dọn dẹp được attach vào report, teardown trước `authedApi`), `categoryClient`.
- 3 test: (a) tạo + đổi tên category; (b) tên > 24 ký tự bị từ chối (4xx); (c) gửi **multipart** tới echo `https://httpbin.org/post` một file CSV tạo bằng `test.info().outputPath()` và kiểm tra server nhận đúng nội dung.

**Gợi ý / Hint:** `base.extend<TestFixtures, WorkerFixtures>`; `[fn, { scope: 'worker' }]`; fixture `cleanup` khai báo phụ thuộc `authedApi`.

**Tiêu chí đạt:** test không chứa URL tuyệt đối của Book API hay header token; không `any` ở client; chạy song song (`--workers=4`) không xung đột; không để lại category sau khi chạy.

---

# Đáp án / Solutions

## Đáp án Bài 1

```ts
// tests/api/status.api.spec.ts
import { test, expect } from '@playwright/test';

const codes = [200, 201, 204, 400, 401, 403, 404, 422, 500, 503] as const;

for (const code of codes) {
  test(`status ${code}`, async ({ request }) => {
    const res = await request.post('/api/status', { data: { code } });

    expect(res.status(), `Body: ${await res.text()}`).toBe(code);
    expect(res.ok()).toBe(code >= 200 && code < 300);

    if (code >= 400) {
      console.log(`${code} ${res.statusText()} → lỗi ${code < 500 ? 'client' : 'server'}`);
    }
  });
}
```

**Giải thích / Explanation:**
1. `as const` — mảng chỉ đọc, kiểu từng phần tử là literal.
2. `for...of` ngoài `test()` → Playwright đăng ký 10 test với tên khác nhau.
3. `res.text()` an toàn cho mọi loại body (kể cả rỗng của 204), chỉ dùng trong message.
4. `res.ok()` so với biểu thức `200 ≤ code < 300` — chính xác định nghĩa `ok`.

Kết quả mong đợi / Expected: `10 passed`; console in 6 dòng cho mã 4xx/5xx, vd. `404 Not Found → lỗi client`.

## Đáp án Bài 2

```ts
// tests/api/book-read.api.spec.ts
import { test, expect } from '@playwright/test';

type Book = { id: string; name: string; price: number; [key: string]: unknown };

function bookIdOf(book: Book): string {
  if (typeof book.id !== 'string') throw new Error(`Không có id: ${JSON.stringify(book)}`);
  return book.id;                                       // Swagger: id là string
}

test.describe('Đọc sách / Read books', () => {
  test('danh sách có limit', async ({ request }) => {
    const res = await request.get('/api/book', { params: { limit: 3 } });
    expect(res.status(), await res.text()).toBe(200);
    expect(res.headers()['content-type']).toContain('application/json');

    const body = await res.json();
    expect(Array.isArray(body.list)).toBe(true);
    expect(body.list.length).toBeLessThanOrEqual(3);
  });

  test('chi tiết theo id', async ({ request }) => {
    const listRes = await request.get('/api/book', { params: { limit: 1 } });
    expect(listRes, await listRes.text()).toBeOK();
    const { list } = (await listRes.json()) as { list: Book[] };
    test.skip(list.length === 0, 'Demo chưa có sách');

    const id = bookIdOf(list[0]);
    const res = await request.get(`/api/book/${encodeURIComponent(id)}`);
    expect(res, await res.text()).toBeOK();
    expect(JSON.stringify(await res.json())).toContain(id);
  });

  test('id không tồn tại', async ({ request }) => {
    const res = await request.get(`/api/book/khong-ton-tai-${Date.now()}`);
    console.log('Mã thực tế / actual status:', res.status());     // 404? 400? 500? (verify)
    expect(res.ok()).toBe(false);
  });
});
```

**Giải thích:**
1. Test 1 kiểm tra đủ 3 lớp: status → header → body.
2. Test 2 lấy dữ liệu động (không hard-code id), `test.skip` có lý do.
3. Test 3 chỉ khẳng định "không thành công" và **ghi lại** mã thực tế; sau khi biết (vd. 404) hãy đổi thành `toBe(404)`. Nếu nhận **500** cho id sai định dạng → đó là bug đáng báo (lỗi đầu vào phải là 4xx).

Kết quả mong đợi: 3 test pass (hoặc test 2 skipped nếu không có sách).

## Đáp án Bài 3

```ts
// tests/api/helpers/auth.ts
import { expect, type APIRequestContext } from '@playwright/test';

export function newUser() {
  const stamp = `${Date.now()}${Math.floor(Math.random() * 1000)}`;
  return { name: `PW User ${stamp}`, email: `pw.${stamp}@example.com`, password: `Pw-${stamp}` };
}

export async function getToken(api: APIRequestContext): Promise<string> {
  const user = newUser();
  const reg = await api.post('/api/register', { data: user });
  expect(reg.status(), await reg.text()).toBe(201);
  const login = await api.post('/api/login', { data: { email: user.email, password: user.password } });
  expect(login.status(), await login.text()).toBe(200);
  const body = await login.json();
  const token = body.accessToken;  // response: { msg, accessToken, exp }
  if (typeof token !== 'string') throw new Error(`Không thấy token: ${JSON.stringify(body)}`);
  return token;
}
```

```ts
// tests/api/category.api.spec.ts
import { test, expect } from '@playwright/test';
import { getToken } from './helpers/auth';

const BASE = process.env.BOOK_URL ?? 'https://book.anhtester.com';
const catPath = (name: string) => `/api/category-book/${encodeURIComponent(name)}`;
const uniqueName = () => `cat${Date.now()}${Math.floor(Math.random() * 100)}`.slice(0, 24);

let token = '';
test.beforeAll(async ({ playwright }) => {
  const ctx = await playwright.request.newContext({ baseURL: BASE });
  token = await getToken(ctx);
  await ctx.dispose();
});
const auth = () => ({ Authorization: `Bearer ${token}` });

test('không token thì không được tạo category', async ({ request }) => {
  const res = await request.post('/api/category-book', { data: { name: uniqueName() } });
  expect([401, 403], await res.text()).toContain(res.status());
});

test('vòng đời category: tạo → đổi tên → xoá', async ({ request }) => {
  const name = uniqueName();
  const newName = `${name}r`.slice(0, 24);
  let current = name;

  try {
    const created = await request.post('/api/category-book', { headers: auth(), data: { name } });
    expect(created, await created.text()).toBeOK();

    const updated = await request.put('/api/category-book', {
      headers: auth(),
      data: { name, newName, isActive: true },
    });
    expect(updated, await updated.text()).toBeOK();
    current = newName;

    expect(await (await request.get('/api/category-book')).text()).toContain(`"${newName}"`);

    const deleted = await request.delete(catPath(newName), { headers: auth() });
    expect(deleted, await deleted.text()).toBeOK();

    expect(await (await request.get('/api/category-book')).text()).not.toContain(`"${newName}"`);
  } finally {
    const res = await request.delete(catPath(current), { headers: auth() });
    if (!res.ok() && res.status() !== 404) console.warn(`Cleanup ${current}: ${res.status()}`);
  }
});
```

**Giải thích:**
1. `getToken` sinh user mới mỗi lần → không cần tài khoản thật; `.env` không bị lộ.
2. Token lấy **một lần** trong `beforeAll` (mỗi worker chạy file này một lần).
3. Negative test: `expect([401, 403]).toContain(status)` vì mã chính xác **(verify)**.
4. `try/finally` + `current` → dọn đúng tên kể cả khi PUT fail. Trong luồng thành công, `finally` xoá lần 2 nhận 404 (hoặc mã tương tự) và được bỏ qua → **idempotent**.
5. Kiểm tra bằng `"${newName}"` (có dấu nháy) để chắc là giá trị JSON nguyên vẹn, không phải chuỗi con.

Kết quả mong đợi: `2 passed`; sau khi chạy không còn category `cat...` do test tạo.

## Đáp án Bài 4

```ts
// tests/api/helpers/pagination.ts
import { expect, type APIRequestContext } from '@playwright/test';

export type Book = { id: string; name: string; [key: string]: unknown };
export interface BookFilter { search?: string; sort?: string; sortBy?: 'asc' | 'desc' }

export const idOf = (b: Book) => b.id;   // Swagger: id là string

export async function fetchPage(api: APIRequestContext, filter: BookFilter, limit: number, page: number) {
  const res = await api.get('/api/book', { params: { ...filter, limit, page } });
  expect(res, `${res.url()} → ${await res.text()}`).toBeOK();
  return ((await res.json()) as { list: Book[] }).list;
}

export async function fetchAll(
  api: APIRequestContext,
  filter: BookFilter = {},
  limit = 10,
  maxPages = 50,
): Promise<Book[]> {
  const all: Book[] = [];
  let prevKey = '';
  for (let page = 1; page <= maxPages; page++) {
    const list = await fetchPage(api, filter, limit, page);
    const key = list.map(idOf).join(',');
    if (page > 1 && list.length > 0 && key === prevKey) {
      throw new Error(`Trang ${page} trùng trang ${page - 1} — API bỏ qua 'page'?`);
    }
    prevKey = key;
    all.push(...list);
    if (list.length < limit) return all;
  }
  throw new Error(`Vượt quá ${maxPages} trang / exceeded max pages`);
}
```

```ts
// tests/api/pagination.api.spec.ts
import { test, expect } from '@playwright/test';
import { fetchAll, fetchPage, idOf } from './helpers/pagination';

test('trang 1 và trang 2 không chồng lấn', async ({ request }) => {
  const p1 = await fetchPage(request, {}, 5, 1);
  const p2 = await fetchPage(request, {}, 5, 2);
  test.skip(p2.length === 0, 'Không đủ dữ liệu cho 2 trang');

  const ids1 = new Set(p1.map(idOf));
  const overlap = p2.map(idOf).filter((id) => ids1.has(id));
  expect(overlap, 'id xuất hiện ở cả 2 trang').toEqual([]);
});

test('kết quả search đều chứa keyword', async ({ request }) => {
  const keyword = 'a';
  const books = await fetchAll(request, { search: keyword }, 10, 20);
  for (const b of books) {
    expect(JSON.stringify(b).toLowerCase(), `Sách ${idOf(b)}`).toContain(keyword);
  }
});

test('max guard hoạt động', async ({ request }) => {
  const sample = await fetchPage(request, {}, 2, 1);
  test.skip(sample.length < 2, 'Cần ≥ 2 sách');
  await expect(fetchAll(request, {}, 1, 1)).rejects.toThrow(/Vượt quá 1 trang/);
});
```

**Giải thích:**
1. `fetchPage` tách riêng → dùng lại cho test A, C và cho `fetchAll`.
2. `for` có cận trên `maxPages` → **không thể** lặp vô hạn.
3. `prevKey` (chuỗi id của trang) phát hiện API bỏ qua `page`.
4. Test A dùng `Set` để tìm id trùng — trả về **danh sách id trùng** giúp debug, thay vì chỉ `true/false`.
5. Test C: `limit=1, maxPages=1`, trang 1 có đúng 1 phần tử (= limit) → chưa phải trang cuối → hết vòng → ném lỗi.
6. Theo Swagger, `search` khớp trên `name`, `description`, `slug`, `author`, `publisher`, `isbn`, nên test kiểm tra keyword trên toàn bộ object sách là hợp lý.

Kết quả mong đợi: 3 test pass (hoặc skipped nếu dữ liệu demo quá ít). Lưu ý dữ liệu demo có thể đổi giữa 2 lần gọi → test A hiếm khi flaky; nếu gặp, tạo dữ liệu riêng có prefix rồi `search` theo prefix.

## Đáp án Bài 5

```ts
// api/config.ts
export const BOOK_URL = process.env.BOOK_URL ?? 'https://book.anhtester.com';
export const ENDPOINTS = {
  register: '/api/register',
  login: '/api/login',
  categories: '/api/category-book',
  category: (name: string) => `/api/category-book/${encodeURIComponent(name)}`,
} as const;
```

```ts
// api/models/auth.ts
export interface RegisterRequest { name: string; email: string; password: string }
export interface LoginResponse { msg: string; accessToken: string; exp: string }   // theo Swagger

// api/models/category.ts
export interface CreateCategoryRequest { name: string; isActive?: boolean }
export interface UpdateCategoryRequest { name: string; newName: string; isActive: boolean }
```

```ts
// api/clients/BaseClient.ts
import { expect, type APIRequestContext, type APIResponse } from '@playwright/test';

export abstract class BaseClient {
  constructor(protected readonly api: APIRequestContext) {}
  protected async expectJson<T>(res: APIResponse, status: number): Promise<T> {
    expect(res.status(), `${res.url()} → ${await res.text()}`).toBe(status);
    return (await res.json()) as T;
  }
}

// api/clients/AuthClient.ts
import { BaseClient } from './BaseClient';
import { ENDPOINTS } from '../config';
import type { LoginResponse, RegisterRequest } from '../models/auth';

export class AuthClient extends BaseClient {
  register(user: RegisterRequest) { return this.api.post(ENDPOINTS.register, { data: user }); }
  login(email: string, password: string) {
    return this.api.post(ENDPOINTS.login, { data: { email, password } });
  }
  async registerAndLogin(user: RegisterRequest): Promise<string> {
    await this.expectJson<unknown>(await this.register(user), 201);
    const { accessToken } = await this.expectJson<LoginResponse>(await this.login(user.email, user.password), 200);
    if (!accessToken) throw new Error('Login không trả accessToken');
    return accessToken;
  }
}

// api/clients/CategoryClient.ts
import { BaseClient } from './BaseClient';
import { ENDPOINTS } from '../config';
import type { CreateCategoryRequest, UpdateCategoryRequest } from '../models/category';

export class CategoryClient extends BaseClient {
  list() { return this.api.get(ENDPOINTS.categories); }
  create(body: CreateCategoryRequest) { return this.api.post(ENDPOINTS.categories, { data: body }); }
  update(body: UpdateCategoryRequest) { return this.api.put(ENDPOINTS.categories, { data: body }); }
  remove(name: string) { return this.api.delete(ENDPOINTS.category(name)); }
}
```

```ts
// api/builders/CategoryBuilder.ts
import type { CreateCategoryRequest } from '../models/category';

export class CategoryBuilder {
  private data: CreateCategoryRequest = {
    name: `pw${Date.now()}${Math.floor(Math.random() * 1000)}`.slice(0, 24),
  };
  withName(name: string) { this.data.name = name; return this; }
  inactive() { this.data.isActive = false; return this; }
  build(): CreateCategoryRequest { return { ...this.data }; }
}

// api/builders/UserBuilder.ts
import type { RegisterRequest } from '../models/auth';

export class UserBuilder {
  build(): RegisterRequest {
    const s = `${Date.now()}${Math.floor(Math.random() * 1e4)}`;
    return { name: `PW User ${s}`, email: `pw.${s}@example.com`, password: `Pw-${s}` };
  }
}
```

```ts
// api/fixtures/api-fixtures.ts
import { test as base, expect, type APIRequestContext } from '@playwright/test';
import { BOOK_URL } from '../config';
import { AuthClient } from '../clients/AuthClient';
import { CategoryClient } from '../clients/CategoryClient';
import { UserBuilder } from '../builders/UserBuilder';

export class Cleanup {
  private readonly tasks: Array<{ label: string; fn: () => Promise<unknown> }> = [];
  add(label: string, fn: () => Promise<unknown>) { this.tasks.push({ label, fn }); }
  async runAll(): Promise<string[]> {
    const errors: string[] = [];
    for (const { label, fn } of [...this.tasks].reverse()) {
      try { await fn(); } catch (e) { errors.push(`${label}: ${String(e)}`); }
    }
    return errors;
  }
}

type WorkerFixtures = { authToken: string };
type TestFixtures = { authedApi: APIRequestContext; cleanup: Cleanup; categoryClient: CategoryClient };

export const test = base.extend<TestFixtures, WorkerFixtures>({
  authToken: [async ({ playwright }, use) => {
    const anon = await playwright.request.newContext({ baseURL: BOOK_URL });
    const token = await new AuthClient(anon).registerAndLogin(new UserBuilder().build());
    await anon.dispose();
    await use(token);
  }, { scope: 'worker' }],

  authedApi: async ({ playwright, authToken }, use) => {
    const ctx = await playwright.request.newContext({
      baseURL: BOOK_URL,
      extraHTTPHeaders: { Authorization: `Bearer ${authToken}` },
    });
    await use(ctx);
    await ctx.dispose();
  },

  // phụ thuộc authedApi ⇒ được teardown TRƯỚC authedApi / torn down before authedApi
  cleanup: async ({ authedApi }, use, testInfo) => {
    void authedApi;
    const cleanup = new Cleanup();
    await use(cleanup);
    const errors = await cleanup.runAll();
    if (errors.length) await testInfo.attach('cleanup-errors', { body: errors.join('\n') });
  },

  categoryClient: async ({ authedApi }, use) => { await use(new CategoryClient(authedApi)); },
});

export { expect };
```

```ts
// tests/api/framework.api.spec.ts
import fs from 'node:fs';
import { test, expect } from '../../api/fixtures/api-fixtures';
import { CategoryBuilder } from '../../api/builders/CategoryBuilder';

test('tạo và đổi tên category', async ({ categoryClient, cleanup }) => {
  const { name } = new CategoryBuilder().build();
  const newName = `${name}r`.slice(0, 24);
  let current = name;
  cleanup.add(`category ${name}`, () => categoryClient.remove(current));

  await expect(await categoryClient.create({ name })).toBeOK();
  await expect(await categoryClient.update({ name, newName, isActive: true })).toBeOK();
  current = newName;

  expect(await (await categoryClient.list()).text()).toContain(`"${newName}"`);
});

test('tên category > 24 ký tự bị từ chối', async ({ categoryClient, cleanup }) => {
  const longName = `pw${'x'.repeat(30)}${Date.now()}`;
  cleanup.add(`category ${longName}`, () => categoryClient.remove(longName)); // phòng khi API nhận nhầm (bug)

  const res = await categoryClient.create(new CategoryBuilder().withName(longName).build());
  expect(res.status(), await res.text()).toBeGreaterThanOrEqual(400);
  expect(res.status()).toBeLessThan(500);
});

test('multipart upload CSV tới echo server', async ({ request }) => {
  const filePath = test.info().outputPath('books.csv');
  fs.writeFileSync(filePath, 'title,price\nPlaywright,100000\n');

  const res = await request.post('https://httpbin.org/post', {
    multipart: { note: 'pw-upload', file: fs.createReadStream(filePath) },
  });
  expect(res, await res.text()).toBeOK();
  const body = await res.json();
  expect(body.form.note).toBe('pw-upload');
  expect(body.files.file).toContain('Playwright,100000');
});
```

**Giải thích / Explanation:**

| Thành phần | Vì sao / Why |
|---|---|
| `ENDPOINTS` | Một nơi sửa đường dẫn |
| `BaseClient.expectJson<T>` | Assert + parse có kiểu, message chứa URL + body |
| Client trả `APIResponse` thô | Test negative (tên dài) tự assert 4xx |
| `CategoryBuilder` | Tên unique ≤ 24 ký tự mặc định; `withName` để test biên |
| `authToken` worker-scoped | Mỗi worker 1 user → nhanh, song song không giẫm chân |
| `cleanup` phụ thuộc `authedApi` | Teardown ngược thứ tự setup ⇒ context còn sống lúc dọn; `void authedApi` chỉ để tránh cảnh báo biến không dùng |
| `[...this.tasks].reverse()` | LIFO, không làm đổi mảng gốc |
| Lỗi dọn → `attach` | Không che lỗi chính của test, vẫn hiện trong report |
| Test multipart dùng fixture `request` thường | URL tuyệt đối tới echo server (bên thứ ba, dữ liệu giả) — Book API chưa xác minh có endpoint upload |

Kết quả mong đợi / Expected: `npx playwright test --project=api --workers=4` → `3 passed`; không còn category `pw...`; report không có `cleanup-errors`.

---

⬅️ [Quay lại bài giảng / Back to lesson](./README.md) · ➡️ [6. Kiểm tra kiến thức / Interview](./phong-van.md)
