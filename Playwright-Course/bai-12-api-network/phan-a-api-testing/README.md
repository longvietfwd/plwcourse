# Bài 12 (Phần A) — API Testing với Playwright và API Framework / API testing with Playwright & an API framework

> Đối tượng / Audience: người mới học Automation, đã biết TypeScript cơ bản, `test`/`expect`, fixture và POM (Bài 7–11).
> Hệ thống thực hành / Practice system: **Book Management API** — `https://book.anhtester.com` (REST + JWT Bearer).

## Mục lục / Table of contents

- [0. Chuẩn bị chung / Common setup](#0-chuẩn-bị-chung--common-setup)
- [1. HTTP trong 5 phút / HTTP in 5 minutes](#1-http-trong-5-phút--http-in-5-minutes)
- [2. Fixture `request` và project `api` / The `request` fixture & the `api` project](#2-fixture-request-và-project-api--the-request-fixture--the-api-project)
- [3. GET — đọc status code, header và body JSON / GET — reading status, headers & JSON body](#3-get--đọc-status-code-header-và-body-json--get--reading-status-headers--json-body)
- [4. POST, PUT, PATCH, DELETE và dọn dữ liệu / Write methods & cleanup](#4-post-put-patch-delete-và-dọn-dữ-liệu--write-methods--cleanup)
- [5. Xác thực bằng Bearer token / Bearer token authentication](#5-xác-thực-bằng-bearer-token--bearer-token-authentication)
- [6. Truyền Param và xử lý Pagination / Query params & pagination](#6-truyền-param-và-xử-lý-pagination--query-params--pagination)
- [7. Gửi form, Multipart và upload file / Forms, multipart & file upload](#7-gửi-form-multipart-và-upload-file--forms-multipart--file-upload)
- [8. Cấu trúc API Framework / API framework structure](#8-cấu-trúc-api-framework--api-framework-structure)
- [9. Tổng kết / Summary](#9-tổng-kết--summary)

---

## 0. Chuẩn bị chung / Common setup

### 0.1 Book API dùng trong bài / The Book API used in this lesson

| Nhóm / Group | Endpoint | Ghi chú / Notes |
|---|---|---|
| Public GET (không cần token) | `GET /api/book?limit&page&search&sort&sortBy` | `{ list: Book[], pagination: { total, totalPage, currentPage, lengthData } }` |
| | `GET /api/book/{id}` (nhận **id hoặc slug**) | Một object `Book` |
| | `GET /api/category-book` | `{ list: [{ name, isActive, bookCount }], pagination: { total } }` (không phân trang) |
| | `GET /api/user`, `GET /api/promotion-book`, `GET /api/address` | |
| Auth | `POST /api/register` `{ name, email, password (≥ 6) }` → **201** `{ msg }` | Không trả token / id → gọi tiếp `/api/login` |
| | `POST /api/login` `{ email, password }` → **200** `{ msg, accessToken, exp }` | Token nằm ở `body.accessToken` (top-level) |
| | `GET /api/me` → `{ id, name, email, avatarUrl, phone, address, config }`, `DELETE /api/logout` | Cần `Authorization: Bearer <accessToken>` |
| Category | `POST /api/category-book` `{ name, isActive? }` → **201** `{ msg }`; trùng tên → **409**; sai dữ liệu → **422** | `name` ≤ 24 ký tự, không chứa `/`; category **định danh bằng tên** (không có id) |
| | `PUT /api/category-book` `{ name, newName?, isActive? }` → 200; `DELETE /api/category-book/{name}` (dùng `encodeURIComponent`) → 200 / 404 | |
| Book | `POST /api/book` bắt buộc `{ name, categories: string[] }` → **201** `{ msg }` (**không** trả id) | Lấy id: `GET /api/book?search=<tên duy nhất>` |
| | `PATCH /api/book/{id}` (cập nhật một phần), `DELETE /api/book/{id}` | |
| Demo | `POST /api/status` `{ code: 200..599 }` | Trả về đúng status code bạn yêu cầu |
| Tài liệu | `GET /swagger/json` (OpenAPI JSON), UI: `/swagger` | Nguồn sự thật / source of truth |

**Book fields:** `id` (string), `name`, `description`, `slug`, `categories` (string[]), `picture` (string[]), `auth` (`{ name, email, avatarUrl }` | null), `status` (`'AVAILABLE'` | `'UNAVAILABLE'`), `createdAt`, `updatedAt`, `price` (số nguyên 0..1.000.000.000, mặc định 50000), `currentPrice` (server tự tính, không gửi được), `viewCount`, `author`, `publisher`, `publishYear`, `pageCount`, `isbn`, `language`, `previewTitle`, `hasPreview`, `promotions`.

**Query của `GET /api/book`:** `search` khớp `name`, `description`, `slug`, `author`, `publisher`, `isbn`. `sort` ∈ `name | description | status | createdAt | updatedAt | slug | price | currentPrice | viewCount | author | publisher | publishYear | pageCount` (mặc định `updatedAt`); `sortBy` ∈ `asc | desc` (mặc định `desc`).

**Body request:** mọi endpoint ghi dữ liệu nhận `application/json`, `application/x-www-form-urlencoded` **và** `multipart/form-data` → các option `data:`, `form:`, `multipart:` của Playwright đều dùng được (vd. với `POST /api/category-book`).

> ℹ️ **Thầy nói thật / Honest note:** các shape ở trên đã được đối chiếu với OpenAPI spec chính thức (`/swagger/json`). Điều **chưa chắc chắn** duy nhất: user vừa `register` có **quyền** tạo sách/category hay không. Nếu gặp **401/403** khi `POST /api/book` hoặc `POST /api/category-book` → tài khoản thiếu quyền; hãy kiểm tra lại bằng Swagger (mục 0.2).
> *Shapes above match the official OpenAPI spec. Only the permissions of a freshly registered user are unverified — a 401/403 means the account lacks permission.*

### 0.2 Cách tự kiểm tra response thật / How to inspect real responses

**Cách 1 — Swagger UI:** mở `https://book.anhtester.com/swagger`, bấm "Try it out" cho endpoint, xem response mẫu.

**Cách 2 — Đọc OpenAPI JSON bằng chính Playwright / Read the OpenAPI JSON with Playwright:**

```ts
// tests/api/explore.api.spec.ts
import { test, expect } from '@playwright/test';

test('khám phá OpenAPI / explore the OpenAPI spec', async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/swagger/json');
  expect(res).toBeOK();
  const spec = await res.json();

  // In ra mọi path + method / print every path + method
  for (const [path, ops] of Object.entries<Record<string, any>>(spec.paths ?? {})) {
    console.log(path, '->', Object.keys(ops).join(', ').toUpperCase());
  }

  // Xem schema request body của POST /api/book / request schema of POST /api/book
  const postBook = spec.paths?.['/api/book']?.post;
  console.log(JSON.stringify(postBook?.requestBody ?? postBook?.parameters, null, 2));
});
```

| Dòng / Line | Giải thích / Explanation |
|---|---|
| `request.get(...)` | Gọi HTTP GET bằng fixture `request` (mục 2). |
| `expect(res).toBeOK()` | Khẳng định status nằm trong 200–299. |
| `res.json()` | Parse body thành object JS. |
| `spec.paths` | Chuẩn OpenAPI: object có key là đường dẫn, value là các method. |
| `requestBody ?? parameters` | OpenAPI 3 dùng `requestBody`; Swagger 2 dùng `parameters` (in: body/formData). In cả hai cho chắc. |

**Cách 3 — In và đính kèm response vào report / Log and attach the response:**

```ts
const body = await res.json();
console.log(Object.keys(body));                       // xem các key cấp 1 / top-level keys
await test.info().attach('response.json', {
  body: JSON.stringify(body, null, 2),
  contentType: 'application/json',
});                                                   // mở trong HTML report
```

Kết quả mong đợi / Expected: terminal in ra ví dụ `[ 'list', 'pagination' ]`; trong HTML report (`npx playwright show-report`) có file đính kèm `response.json`.

---

## 1. HTTP trong 5 phút / HTTP in 5 minutes

### 1.1 Kiến thức nền tảng / Foundations

**Ví dụ đời thường / Analogy — gọi món ở nhà hàng:**

| Nhà hàng / Restaurant | HTTP |
|---|---|
| Bạn (khách) | **Client** (trình duyệt, Postman, Playwright) |
| Nhà bếp | **Server** (Book API) |
| Hành động: "xem thực đơn", "gọi món", "đổi món", "huỷ món" | **Method**: GET, POST, PUT/PATCH, DELETE |
| Địa chỉ quầy: "quầy đồ uống" | **URL / endpoint**: `/api/book` |
| Ghi chú trên phiếu: "bàn số 5, không cay, thẻ VIP" | **Header**: `Content-Type`, `Authorization` |
| Nội dung món gọi | **Body** (thường là JSON) |
| Phục vụ trả lời "Có ngay" / "Hết món" / "Bếp cháy" | **Status code**: 200 / 404 / 500 |

**HTTP (HyperText Transfer Protocol)** là "ngôn ngữ" để client và server nói chuyện theo kiểu *hỏi — đáp* (request → response).
*HTTP is a request/response protocol between a client and a server.*

**Một request gồm / A request has:** method + URL (+ query params) + headers + body (tuỳ chọn).
**Một response gồm / A response has:** status code + headers + body.

#### Method / HTTP methods

| Method | Ý nghĩa / Meaning | Có body? | Idempotent? | Ví dụ Book API |
|---|---|---|---|---|
| GET | Đọc dữ liệu / read | Không | Có | `GET /api/book` |
| POST | Tạo mới / create (hoặc hành động) | Có | **Không** | `POST /api/category-book` |
| PUT | Thay thế toàn bộ / replace | Có | Có | `PUT /api/category-book` |
| PATCH | Sửa một phần / partial update | Có | Thường không đảm bảo | `PATCH /api/book/{id}` |
| DELETE | Xoá / delete | Thường không | Có | `DELETE /api/category-book/{name}` |

**Idempotent** = gọi 1 lần hay 10 lần thì trạng thái server cuối cùng vẫn như nhau. *Calling it many times has the same effect as calling it once.* Ví dụ: xoá cùng 1 category 2 lần → lần 2 có thể 404 nhưng server vẫn "không có category đó" — trạng thái không đổi. POST 2 lần → có thể tạo 2 bản ghi.

#### Status code / Mã trạng thái

| Nhóm / Class | Ý nghĩa / Meaning | Hay gặp / Common |
|---|---|---|
| 1xx | Thông tin / informational | hiếm gặp trong test |
| 2xx | Thành công / success | 200 OK, 201 Created, 204 No Content |
| 3xx | Chuyển hướng / redirect | 301, 302, 304 |
| 4xx | **Lỗi phía client** / client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable |
| 5xx | **Lỗi phía server** / server error | 500, 502, 503 |

#### Header vs Body — dễ nhầm / easily confused

| | Header | Body |
|---|---|---|
| Là gì / What | Siêu dữ liệu (metadata) dạng `key: value` | Nội dung chính (payload) |
| Ví dụ | `Content-Type: application/json`, `Authorization: Bearer abc...` | `{"name":"Văn học"}` |
| Đọc trong Playwright | `res.headers()`, `res.headerValue(name)` | `res.json()`, `res.text()`, `res.body()` |

**Vì sao Automation Tester cần HTTP? / Why it matters:**
1. **API test nhanh** hơn UI test 10–100 lần, ít flaky.
2. **Tạo dữ liệu chuẩn bị (setup)** bằng API rồi mới kiểm tra UI — tiết kiệm thời gian.
3. **Đọc được bug**: biết lỗi 4xx (client gửi sai) hay 5xx (server hỏng) để báo đúng team.

### 1.2 Cú pháp và cách sử dụng / Syntax & usage — demo `POST /api/status`

Endpoint `POST /api/status` nhận `{ code }` và **trả về đúng status code đó** — "phòng thí nghiệm" tuyệt vời để học status code.
*It echoes back the status code you send — a perfect lab.*

**Ví dụ 1 (đơn giản) — 200 OK:**

```ts
import { test, expect } from '@playwright/test';

test('status 200', async ({ request }) => {
  const res = await request.post('https://book.anhtester.com/api/status', {
    data: { code: 200 },
  });
  expect(res.status()).toBe(200);
  expect(res.ok()).toBe(true);
});
```

1. `async ({ request })` — lấy fixture `request` (một `APIRequestContext`, giải thích ở mục 2).
2. `request.post(url, options)` — gửi POST; `await` vì là thao tác mạng (Promise).
3. `data: { code: 200 }` — body; vì là object nên Playwright tự `JSON.stringify` và đặt header `Content-Type: application/json`.
4. `res.status()` — số status code. `res.ok()` — `true` nếu 200–299.

Kết quả mong đợi / Expected: test **pass**.

**Ví dụ 2 (trung bình) — lỗi 4xx không làm request "ném lỗi":**

```ts
test('status 404 vẫn là response hợp lệ', async ({ request }) => {
  const res = await request.post('https://book.anhtester.com/api/status', {
    data: { code: 404 },
  });
  expect(res.status()).toBe(404);
  expect(res.ok()).toBe(false);
  console.log(res.statusText(), await res.text());
});
```

1. Playwright **mặc định không ném exception** khi status là 4xx/5xx — bạn tự kiểm tra. *By default 4xx/5xx do not throw.*
2. `res.statusText()` — chữ đi kèm, ví dụ `Not Found`.
3. `res.text()` — body dạng chuỗi (dùng khi chưa biết body có phải JSON không).

Kết quả mong đợi / Expected: pass; console in `Not Found ...` (nội dung body cụ thể **cần kiểm tra** — chỉ log, không assert).

**Ví dụ 3 (nâng cao) — tham số hoá nhiều status + `failOnStatusCode`:**

```ts
const cases = [
  { code: 201, ok: true },
  { code: 400, ok: false },
  { code: 401, ok: false },
  { code: 500, ok: false },
];

for (const { code, ok } of cases) {
  test(`POST /api/status trả về ${code}`, async ({ request }) => {
    const res = await request.post('https://book.anhtester.com/api/status', {
      data: { code },
    });
    expect(res.status()).toBe(code);
    expect(res.ok()).toBe(ok);
  });
}

test('failOnStatusCode biến 4xx/5xx thành exception', async ({ request }) => {
  await expect(
    request.post('https://book.anhtester.com/api/status', {
      data: { code: 503 },
      failOnStatusCode: true,
    }),
  ).rejects.toThrow(/503/);
});
```

1. Mảng `cases` + vòng `for...of` → sinh **4 test riêng**, mỗi test có tên khác nhau (dễ đọc report).
2. `{ code, ok }` — destructuring (Bài 2).
3. `failOnStatusCode: true` — nếu status không phải 2xx/3xx thì Promise bị reject.
4. `await expect(promise).rejects.toThrow(/503/)` — khẳng định Promise bị lỗi và thông điệp chứa `503`.

Kết quả mong đợi / Expected: 5 test pass. (Tránh 3xx trong demo vì hành vi redirect phụ thuộc header `Location` — **cần kiểm tra**.)

### 1.3 Ứng dụng thực tế trong Playwright / Real-world usage

Tình huống: kiểm tra UI hiển thị thông báo lỗi khi server lỗi — trước tiên phải chắc **API trả đúng mã lỗi**. Khi viết assertion về status:

❌ **Code chưa tốt / Bad:**

```ts
const res = await request.post('/api/status', { data: { code: 500 } });
expect(res.ok()).toBeFalsy(); // chỉ biết "không ok" — 400 hay 500 đều pass!
```

✅ **Code tốt / Good:**

```ts
const res = await request.post('/api/status', { data: { code: 500 } });
expect(res.status(), `Body: ${await res.text()}`).toBe(500);
```

Tại sao / Why: `ok()` = false đúng cho **hàng trăm** mã khác nhau; assertion phải **chính xác**. Tham số thứ 2 của `expect` (custom message) in body ra khi fail → debug nhanh.

### 1.4 Best Practices

| Lỗi người mới / Beginner mistake | Sửa / Fix |
|---|---|
| Quên `await` trước `request.post(...)` → `res` là Promise, `res.status` is not a function | Luôn `await` |
| Tự `JSON.stringify(data)` rồi quên header `Content-Type` | Truyền object vào `data`, Playwright tự làm |
| Gọi `res.json()` khi body rỗng (204) hoặc HTML → `SyntaxError` | Kiểm tra status/`content-type` trước, hoặc dùng `res.text()` |
| Chỉ assert `ok()` | Assert đúng con số status |

**Senior để ý / What seniors watch for:** phân biệt 401 (chưa xác thực) vs 403 (đã xác thực nhưng không đủ quyền); 400 vs 422 (sai cú pháp vs sai nghiệp vụ); luôn đính kèm body khi fail.

---

## 2. Fixture `request` và project `api` / The `request` fixture & the `api` project

### 2.1 Kiến thức nền tảng / Foundations

**`APIRequestContext`** là "trình gửi HTTP" của Playwright — giống Postman nhưng viết bằng code. *It is Playwright's HTTP client.*
**Fixture `request`** là một `APIRequestContext` mà Playwright **tự tạo trước mỗi test và tự huỷ sau test**, đọc cấu hình từ `use` trong `playwright.config.ts` (`baseURL`, `extraHTTPHeaders`, `ignoreHTTPSErrors`, `proxy`...).
*The `request` fixture is a per-test APIRequestContext configured from `use`.*

**Project `api`** là một "nhóm chạy" riêng trong config dành cho test API: không cần mở trình duyệt, có `baseURL` riêng (Book API), header riêng.
*A dedicated project for API tests with its own baseURL and headers.*

**So sánh 3 cách gửi request / Three ways to send requests:**

| | `request` fixture | `page.request` | `playwright.request.newContext()` |
|---|---|---|---|
| Ai tạo / Who creates | Playwright, mỗi test | Gắn với browser context của `page` | Bạn tự tạo |
| Cookie | Riêng | **Dùng chung cookie với trình duyệt** | Riêng (hoặc `storageState`) |
| Cần browser? | Không | Có | Không |
| Huỷ / Dispose | Tự động | Tự động theo context | **Bạn phải gọi `dispose()`** |
| Khi nào dùng | API test thông thường | UI đã login (cookie) rồi gọi API cùng phiên | Header riêng (token), worker fixture, `beforeAll` |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 — config có project `api`:**

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import 'dotenv/config';

export default defineConfig({
  projects: [
    {
      name: 'api',
      testMatch: /.*\.api\.spec\.ts/,
      use: {
        baseURL: process.env.BOOK_URL ?? 'https://book.anhtester.com',
        extraHTTPHeaders: { Accept: 'application/json' },
      },
    },
    {
      name: 'chromium',
      testIgnore: /.*\.api\.spec\.ts/,
      use: { ...devices['Desktop Chrome'], baseURL: process.env.CRM_URL },
    },
  ],
});
```

1. `import 'dotenv/config'` — nạp file `.env` vào `process.env`.
2. `name: 'api'` — tên project; chạy riêng bằng `npx playwright test --project=api`.
3. `testMatch: /.*\.api\.spec\.ts/` — chỉ file đuôi `.api.spec.ts` thuộc project này.
4. `baseURL` — tiền tố URL; trong test chỉ cần viết `/api/book`.
5. `extraHTTPHeaders` — header gửi kèm **mọi** request của project.
6. Project `chromium` dùng `testIgnore` để **không** chạy lại file API (tránh chạy 2 lần).

Kết quả mong đợi / Expected: `npx playwright test --project=api` chỉ chạy file `*.api.spec.ts`, không mở browser.

**Ví dụ 2 — dùng `baseURL` trong test:**

```ts
// tests/api/book.api.spec.ts
import { test, expect } from '@playwright/test';

test('GET /api/book dùng baseURL', async ({ request }) => {
  const res = await request.get('/api/book');
  expect(res).toBeOK();
});
```

1. `'/api/book'` bắt đầu bằng `/` → ghép với `baseURL` thành `https://book.anhtester.com/api/book`.
2. `toBeOK()` — web-first-style assertion cho API response (2xx), khi fail in kèm thông tin response.

Kết quả mong đợi / Expected: pass. Output: `1 passed (api)`.

> ⚠️ Mẹo ghép URL / URL joining tip: nếu `baseURL` có path (vd. `https://x.com/api`) thì nên viết `baseURL: 'https://x.com/api/'` (có `/` cuối) và gọi `request.get('book')` (không `/` đầu), vì `/book` sẽ thay thế cả path → `https://x.com/book`. Với Book API ta để `baseURL` là domain gốc nên không gặp vấn đề này.

**Ví dụ 3 (nâng cao) — tạo context riêng có header token / custom context:**

```ts
import { test, expect, request as pwRequest } from '@playwright/test';

test('context riêng với header tuỳ chỉnh', async () => {
  const api = await pwRequest.newContext({
    baseURL: 'https://book.anhtester.com',
    extraHTTPHeaders: { 'X-Trace-Id': `lesson12-${Date.now()}` },
  });
  try {
    const res = await api.get('/api/category-book');
    expect(res.status()).toBe(200);
  } finally {
    await api.dispose();
  }
});
```

1. `request as pwRequest` — import đối tượng `request` cấp module (đổi tên để không trùng fixture).
2. `newContext({...})` — tạo context độc lập với cấu hình riêng.
3. `try...finally` + `dispose()` — luôn giải phóng tài nguyên, kể cả khi assertion fail.

Kết quả mong đợi / Expected: pass. Bên trong fixture, nên dùng `playwright.request.newContext()` (mục 8) — cùng API.

### 2.3 Ứng dụng thực tế / Real-world usage

❌ **Bad — hard-code URL đầy đủ ở khắp nơi:**

```ts
await request.get('https://book.anhtester.com/api/book');
await request.get('https://book.anhtester.com/api/category-book');
```

✅ **Good — `baseURL` trong project `api`, test chỉ còn path:**

```ts
await request.get('/api/book');
await request.get('/api/category-book');
```

Tại sao / Why: đổi môi trường (dev/staging) chỉ cần đổi `BOOK_URL` trong `.env`; test ngắn và dễ đọc.

Kết hợp với UI + POM: project `chromium` vẫn có thể gọi API ở bước chuẩn bị bằng `request` (dùng `baseURL` của project đó) — vì vậy trong test UI hãy truyền URL tuyệt đối của Book API hoặc tạo context riêng (ví dụ ở mục 4.3).

### 2.4 Best Practices

- ❌ `await request.newContext()` → fixture `request` **không có** `newContext`; dùng `playwright.request.newContext()` hoặc `import { request } from '@playwright/test'`.
- ❌ Tạo `newContext()` mà quên `dispose()` → rò rỉ tài nguyên, cảnh báo cuối run.
- ✅ Đặt tên file `*.api.spec.ts` rõ ràng; project `api` không cần `devices`/browser.
- **Senior:** tách `baseURL` theo env, bật `retries` khác nhau cho project API và UI, dùng `extraHTTPHeaders` cho header chung (Accept, trace id) — **không** đặt token cố định ở config (token hết hạn, mỗi worker nên có user riêng).

---

## 3. GET — đọc status code, header và body JSON / GET — reading status, headers & JSON body

### 3.1 Kiến thức nền tảng / Foundations

GET = "hỏi xem" — không thay đổi dữ liệu. *GET reads data without side effects.* Test một GET tốt kiểm tra **3 lớp**:
1. **Status** — 200?
2. **Header** — `content-type` có phải JSON không?
3. **Body** — đúng cấu trúc (schema) và đúng dữ liệu?

| Phương thức đọc / Reader | Trả về / Returns | Dùng khi |
|---|---|---|
| `res.status()` | `number` | Luôn luôn |
| `res.headers()` | object, **key viết thường** | Đọc nhanh 1 header |
| `res.headersArray()` | mảng `{name, value}` | Header lặp (vd. nhiều `set-cookie`) |
| `await res.headerValue('content-type')` | `string \| null` | Đọc 1 header, không phân biệt hoa thường |
| `await res.json()` | object | Body JSON |
| `await res.text()` / `await res.body()` | `string` / `Buffer` | Body chưa rõ dạng / file nhị phân |

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 — status + header:**

```ts
test('GET /api/book trả 200 và JSON', async ({ request }) => {
  const res = await request.get('/api/book');
  expect(res.status()).toBe(200);
  expect(res.headers()['content-type']).toContain('application/json');
});
```

1. `res.headers()['content-type']` — key **viết thường** (Playwright chuẩn hoá).
2. `toContain` thay vì `toBe` vì giá trị thực thường là `application/json; charset=utf-8`.

Kết quả mong đợi / Expected: pass.

**Ví dụ 2 — body JSON có `list`:**

```ts
test('body có mảng list', async ({ request }) => {
  const res = await request.get('/api/book', { params: { limit: 5 } });
  expect(res).toBeOK();

  const body = await res.json();
  expect(Array.isArray(body.list)).toBe(true);
  expect(body.list.length).toBeLessThanOrEqual(5);
  expect(body.pagination).toEqual(expect.objectContaining({
    total: expect.any(Number), totalPage: expect.any(Number),
    currentPage: expect.any(Number), lengthData: expect.any(Number),
  }));
  console.log('Top-level keys:', Object.keys(body));
  console.log('Book keys:', Object.keys(body.list[0] ?? {}));
});
```

1. `params: { limit: 5 }` — query string `?limit=5` (mục 6).
2. `body.list` — mảng sách; `body.pagination` — `{ total, totalPage, currentPage, lengthData }` (theo OpenAPI spec).
3. `toBeLessThanOrEqual(5)` — không assert `toBe(5)` vì dữ liệu demo có thể ít hơn 5.
4. Hai dòng `console.log` — xem nhanh các field thật (`id`, `name`, `slug`, `categories`, `price`...) — thói quen tốt khi gặp API mới.

Kết quả mong đợi / Expected: pass; console in `Top-level keys: [ 'list', 'pagination' ]`.

**Ví dụ 3 (nâng cao) — GET chi tiết bằng id + kiểu dữ liệu (typed):**

```ts
// Kiểu theo OpenAPI spec (rút gọn các field hay dùng) / typed from the OpenAPI spec
interface Book {
  id: string;
  name: string;
  slug: string;
  categories: string[];
  status: 'AVAILABLE' | 'UNAVAILABLE';
  price: number;
  currentPrice: number;
  author: string | null;
  createdAt: string;
  updatedAt: string;
}
interface Pagination { total: number; totalPage: number; currentPage: number; lengthData: number }
interface BookListResponse { list: Book[]; pagination: Pagination }

test('GET /api/book/{id} trả đúng sách', async ({ request }) => {
  const listRes = await request.get('/api/book', { params: { limit: 1 } });
  expect(listRes).toBeOK();
  const { list } = (await listRes.json()) as BookListResponse;
  test.skip(list.length === 0, 'Demo chưa có sách nào');

  const { id, slug } = list[0];
  const detailRes = await request.get(`/api/book/${encodeURIComponent(id)}`);
  expect(detailRes, await detailRes.text()).toBeOK();

  const detail = (await detailRes.json()) as Book;
  expect(detail.id).toBe(id);

  const bySlug = await request.get(`/api/book/${encodeURIComponent(slug)}`); // nhận cả slug
  expect(((await bySlug.json()) as Book).id).toBe(id);
});
```

1. `interface Book`, `BookListResponse` — kiểu khớp spec: `id` là **string**, `categories` là `string[]`, `status` là union.
2. `{ id, slug } = list[0]` — destructuring lấy id và slug của sách đầu tiên.
3. `test.skip(condition, reason)` — bỏ qua có lý do nếu demo không có dữ liệu.
4. `encodeURIComponent(id)` — an toàn khi giá trị có ký tự đặc biệt.
5. `GET /api/book/{id}` nhận **id hoặc slug** → hai request phải trả cùng một sách.

Kết quả mong đợi / Expected: pass (hoặc skipped nếu không có sách).

### 3.3 Ứng dụng thực tế / Real-world usage — API kết hợp UI + POM

So sánh số sách hiển thị ở UI `/book-management` với API. (Selector UI Book **chưa được xác minh** — mở DevTools kiểm tra trước.)

```ts
// pages/BookManagementPage.ts
import { type Page, type Locator } from '@playwright/test';

export class BookManagementPage {
  readonly rows: Locator;
  constructor(private readonly page: Page) {
    this.rows = page.getByRole('row');           // (cần kiểm tra / verify)
  }
  async goto() {
    await this.page.goto('https://book.anhtester.com/book-management');
  }
  rowByText(text: string): Locator {
    return this.rows.filter({ hasText: text });
  }
}
```

❌ **Bad — parse JSON thủ công, không kiểm tra status, sleep:**

```ts
const res = await request.get('/api/book');
const body = JSON.parse(await res.text());     // nổ nếu server trả HTML lỗi
await page.waitForTimeout(3000);               // ❌ chờ cứng
expect(await page.locator('tr').count()).toBe(body.list.length);
```

✅ **Good:**

```ts
const res = await request.get('https://book.anhtester.com/api/book', { params: { limit: 1 } });
expect(res, await res.text()).toBeOK();
const [first] = (await res.json()).list as Array<{ id: string; name: string }>;
const bookPage = new BookManagementPage(page);
await bookPage.goto();
await expect(bookPage.rowByText(first.name)).toBeVisible();
```

Tại sao / Why: kiểm tra status trước khi đọc body; web-first assertion tự chờ; POM gom selector; so sánh **một bản ghi cụ thể** thay vì đếm (UI có thể phân trang khác API).

### 3.4 Best Practices

| Lỗi / Mistake | Sửa / Fix |
|---|---|
| `res.headers()['Content-Type']` → `undefined` | Key viết thường, hoặc `await res.headerValue('Content-Type')` |
| `expect(body).toEqual({...toàn bộ...})` với dữ liệu demo thay đổi liên tục | Assert field quan trọng, hoặc `toMatchObject` / `expect.any(String)` |
| `body.list[0].name` khi list rỗng → `TypeError` | Kiểm tra độ dài / `test.skip` / tự tạo dữ liệu trước |

**Senior:** kiểm tra **schema** (kiểu dữ liệu của từng field) bằng `expect.objectContaining({ ... expect.any(String) })` hoặc thư viện schema (zod/ajv) nếu dự án cho phép; đo thời gian phản hồi chỉ khi có SLA rõ ràng.

```ts
expect(body).toEqual(expect.objectContaining({ list: expect.any(Array) }));
```

---

## 4. POST, PUT, PATCH, DELETE và dọn dữ liệu / Write methods & cleanup

### 4.1 Kiến thức nền tảng / Foundations

Ví dụ đời thường: bạn **mượn sách thư viện** (POST tạo phiếu), **gia hạn** (PATCH sửa 1 trường), **đổi hẳn phiếu** (PUT thay toàn bộ), **trả sách** (DELETE). Nếu mượn mà không trả → thư viện đầy phiếu "rác".
Trên demo **dùng chung / shared** như Book API, test tạo dữ liệu phải:
1. Dùng **dữ liệu duy nhất / unique data** (`Date.now()`, faker) để không đụng người khác và không đụng test song song.
2. **Dọn dẹp / clean up** sau test — kể cả khi test fail.

| PUT | PATCH |
|---|---|
| Gửi **toàn bộ** tài nguyên (thay thế) | Gửi **phần thay đổi** |
| Thiếu field → field có thể bị xoá/mặc định | Thiếu field → giữ nguyên |
| Book API: `PUT /api/category-book` `{ name, newName, isActive }` | Book API: `PATCH /api/book/{id}` (field không gửi giữ nguyên; `categories`/`promotions` bị thay **cả danh sách**) |

**Dữ liệu gửi đi / Request body options:**

| Option | Content-Type tự đặt | Dùng cho |
|---|---|---|
| `data: {...}` | `application/json` | REST JSON (phổ biến nhất) |
| `form: {...}` | `application/x-www-form-urlencoded` | Form HTML cổ điển (mục 7) |
| `multipart: {...}` | `multipart/form-data` | Upload file / form nhiều phần (mục 7) |

> Category và Book CRUD **cần Bearer token** (mục 5). Trong mục này thầy dùng một hàm `getToken()` — cài đặt đầy đủ ở mục 5. POST `/api/book` và `/api/category-book` chỉ trả `{ msg }` (**không** có id): category định danh bằng **tên**, còn id sách phải tra lại bằng `GET /api/book?search=<tên duy nhất>`.

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

Chuẩn bị chung cho các ví dụ:

```ts
import { test, expect, type APIRequestContext } from '@playwright/test';
import { getToken } from './helpers/auth';   // mục 5 / see section 5

const uniqueCategory = () => `cat${Date.now()}`.slice(0, 24); // ≤ 24 ký tự, không '/'

let token: string;
test.beforeAll(async ({ playwright }) => {
  const ctx = await playwright.request.newContext({ baseURL: 'https://book.anhtester.com' });
  token = await getToken(ctx);
  await ctx.dispose();
});
const auth = () => ({ Authorization: `Bearer ${token}` });
```

1. `uniqueCategory` — tên duy nhất, cắt ≤ 24 ký tự theo luật của API.
2. `beforeAll` nhận fixture worker `playwright` để tạo context tạm lấy token.
3. `auth()` — tạo header theo token hiện tại.

**Ví dụ 1 — POST tạo category rồi DELETE:**

```ts
test('tạo và xoá category', async ({ request }) => {
  const name = uniqueCategory();

  const createRes = await request.post('/api/category-book', {
    headers: auth(),
    data: { name },
  });
  expect(createRes.status(), await createRes.text()).toBe(201);
  expect(await createRes.json()).toEqual({ msg: expect.any(String) }); // chỉ có msg, không có id

  const delRes = await request.delete(`/api/category-book/${encodeURIComponent(name)}`, {
    headers: auth(),
  });
  expect(delRes.ok(), await delRes.text()).toBe(true);
});
```

1. `headers: auth()` — header riêng của request này (gộp với `extraHTTPHeaders`).
2. `data: { name }` — body tối thiểu; `isActive` là tuỳ chọn.
3. Tạo mới trả **201** với body `{ msg }` — **không** có id; category được định danh bằng **tên**. Trùng tên (không phân biệt hoa thường) → **409**, dữ liệu sai → **422**.
4. `DELETE /api/category-book/{name}` — xoá theo **tên**, nhớ `encodeURIComponent`.

Kết quả mong đợi / Expected: pass; category không còn tồn tại.

**Ví dụ 2 — PUT đổi tên, kiểm tra qua GET, dọn bằng `try/finally`:**

```ts
test('PUT đổi tên category', async ({ request }) => {
  const name = uniqueCategory();
  const newName = `${name}x`.slice(0, 24);
  let current = name;                        // tên đang tồn tại để dọn đúng

  await expect(await request.post('/api/category-book', { headers: auth(), data: { name } })).toBeOK();
  try {
    const putRes = await request.put('/api/category-book', {
      headers: auth(),
      data: { name, newName, isActive: true },
    });
    expect(putRes, await putRes.text()).toBeOK();
    current = newName;

    const listRes = await request.get('/api/category-book');
    const { list } = (await listRes.json()) as { list: Array<{ name: string; isActive: boolean; bookCount: number }> };
    const names = list.map((c) => c.name);
    expect(names).toContain(newName);
    expect(names).not.toContain(name);
  } finally {
    await request.delete(`/api/category-book/${encodeURIComponent(current)}`, { headers: auth() });
  }
});
```

1. `let current` — theo dõi tên hiện tại; nếu PUT fail thì vẫn xoá đúng tên cũ.
2. `await expect(await request.post(...)).toBeOK()` — tạo + khẳng định trong 1 dòng.
3. `request.put(...)` với `{ name, newName, isActive }` — đúng hợp đồng (thiếu cả `newName` lẫn `isActive` → 422; tên không tồn tại → 404; `newName` đã có → 409).
4. Kiểm tra qua GET: `GET /api/category-book` trả `{ list: [{ name, isActive, bookCount }], pagination: { total } }` → map ra mảng tên rồi assert.
5. `finally` — chạy dù pass hay fail → **không để lại rác**.

Kết quả mong đợi / Expected: pass; list có `newName`, không còn `name`.

**Ví dụ 3 (nâng cao) — Book: POST → PATCH → DELETE với cleanup bằng `afterEach`:**

```ts
const BOOK_PATHS = {
  create: '/api/book',
  item: (id: string) => `/api/book/${encodeURIComponent(id)}`,
};

const createdBookIds: string[] = [];
const createdCategories: string[] = [];

test.afterEach(async ({ request }) => {
  while (createdBookIds.length) {             // xoá sách trước, category sau
    const id = createdBookIds.pop()!;
    const res = await request.delete(BOOK_PATHS.item(id), { headers: auth() });
    if (!res.ok() && res.status() !== 404) console.warn(`Cleanup book ${id}: ${res.status()}`);
  }
  while (createdCategories.length) {
    const name = createdCategories.pop()!;
    await request.delete(`/api/category-book/${encodeURIComponent(name)}`, { headers: auth() });
  }
});

async function findBookIdByName(request: APIRequestContext, name: string): Promise<string> {
  const res = await request.get('/api/book', { params: { search: name, limit: 10 } });
  expect(res, await res.text()).toBeOK();
  const { list } = (await res.json()) as { list: Array<{ id: string; name: string }> };
  const book = list.find((b) => b.name === name);
  if (!book) throw new Error(`Không tìm thấy sách "${name}" sau khi tạo`);
  return book.id;
}

test('tạo, sửa, xoá sách', async ({ request }) => {
  const category = uniqueCategory();
  await expect(await request.post('/api/category-book', { headers: auth(), data: { name: category } })).toBeOK();
  createdCategories.push(category);

  const name = `PW Book ${Date.now()}`;
  const createRes = await request.post(BOOK_PATHS.create, {
    headers: auth(),
    data: { name, categories: [category], author: 'Anh Tester', price: 100000 },
  });
  expect(createRes.status(), await createRes.text()).toBe(201);   // body chỉ là { msg }
  const id = await findBookIdByName(request, name);
  createdBookIds.push(id);

  const patchRes = await request.patch(BOOK_PATHS.item(id), {
    headers: auth(),
    data: { price: 120000 },
  });
  expect(patchRes, await patchRes.text()).toBeOK();

  const getRes = await request.get(BOOK_PATHS.item(id));
  const book = await getRes.json();
  expect(book.price).toBe(120000);
  expect(book.name).toBe(name);                 // field không gửi trong PATCH giữ nguyên

  const delRes = await request.delete(BOOK_PATHS.item(id), { headers: auth() });
  expect(delRes, await delRes.text()).toBeOK();
  createdBookIds.pop();                     // đã xoá thành công → bỏ khỏi danh sách dọn

  const after = await request.get(BOOK_PATHS.item(id));
  expect(after.ok()).toBe(false);           // thường là 404 — in status nếu khác
});
```

1. `BOOK_PATHS` — gom đường dẫn vào một chỗ: `POST /api/book`, `PATCH`/`GET`/`DELETE /api/book/{id}`.
2. `createdBookIds`, `createdCategories` + `afterEach` — "sổ ghi nợ": tạo gì ghi lại, cuối test trả hết (sách trước, category sau). Bỏ qua 404 (đã xoá rồi).
3. `POST /api/book` **bắt buộc** `name` và `categories` (mảng **tên** category) → test tự tạo một category mới trước.
4. POST chỉ trả `{ msg }` (**không** có id) → `findBookIdByName` gọi `GET /api/book?search=<tên duy nhất>` rồi lấy `id` của sách khớp đúng tên.
5. `request.patch(..., { data: { price } })` — chỉ gửi phần thay đổi; `price` là số nguyên 0..1.000.000.000 (`currentPrice` do server tự tính, không gửi được).
6. Sau DELETE, GET lại để chắc chắn sách không còn.

Kết quả mong đợi / Expected: pass. Nếu `POST` trả **401/403** → tài khoản của bạn không có quyền tạo sách/category (quyền của user mới đăng ký **chưa được xác minh**); trả **422** → body sai, đọc `msg` để sửa.

### 4.3 Ứng dụng thực tế / Real-world usage — API setup, UI verify (POM)

Tạo category bằng API → kiểm tra ở trang `/category-management` → dọn bằng API.

```ts
// pages/CategoryManagementPage.ts
import { type Page, type Locator } from '@playwright/test';
export class CategoryManagementPage {
  constructor(private readonly page: Page) {}
  async goto() { await this.page.goto('https://book.anhtester.com/category-management'); }
  category(name: string): Locator { return this.page.getByText(name, { exact: true }); }
}
```

❌ **Bad — tạo dữ liệu qua UI ở mọi test, tên cố định, không dọn:**

```ts
await page.getByRole('button', { name: 'Add' }).click();
await page.getByLabel('Name').fill('Test Category');   // trùng với người khác / lần chạy trước
// ... không xoá
```

✅ **Good:**

```ts
test('category tạo qua API hiển thị ở UI', async ({ page, playwright }) => {
  const api = await playwright.request.newContext({
    baseURL: 'https://book.anhtester.com',
    extraHTTPHeaders: { Authorization: `Bearer ${token}` },
  });
  const name = uniqueCategory();
  await expect(await api.post('/api/category-book', { data: { name } })).toBeOK();
  try {
    const categoryPage = new CategoryManagementPage(page);
    await categoryPage.goto();                 // trang có thể yêu cầu đăng nhập UI — (cần kiểm tra)
    await expect(categoryPage.category(name)).toBeVisible();
  } finally {
    await api.delete(`/api/category-book/${encodeURIComponent(name)}`);
    await api.dispose();
  }
});
```

Tại sao / Why: setup bằng API nhanh và ổn định; UI test chỉ kiểm tra **điều UI chịu trách nhiệm** (hiển thị); tên unique; dọn trong `finally`.

### 4.4 Best Practices

| Lỗi / Mistake | Sửa / Fix |
|---|---|
| Dọn dữ liệu ở cuối thân test → test fail giữa chừng là không dọn | `finally`, `afterEach`, hoặc fixture teardown (mục 8) |
| Tên cố định `"Test"` → 409 Conflict khi chạy song song | `Date.now()` / faker + prefix nhận diện (`pw-`, `cat`) |
| `test.describe.serial` cho cả CRUD, test sau phụ thuộc test trước | Mỗi test tự tạo dữ liệu của mình |
| Gửi PUT thiếu field | PUT gửi đủ; muốn sửa 1 phần dùng PATCH |

**Senior:** cleanup phải **idempotent** (bỏ qua 404); xoá theo thứ tự ngược (con trước cha: book trước category); có "sweeper" định kỳ xoá dữ liệu prefix `pw-` cũ hơn N giờ; không bao giờ dọn dữ liệu không do mình tạo.

---

## 5. Xác thực bằng Bearer token / Bearer token authentication

### 5.1 Kiến thức nền tảng / Foundations

Ví dụ đời thường: vào toà nhà văn phòng, bạn **đăng ký** (register) → **trình CMND ở quầy** (login) → nhận **thẻ từ** (token) → mỗi lần qua cửa chỉ cần **quẹt thẻ** (gửi header `Authorization`).

- **Authentication (xác thực)**: bạn là ai? → 401 nếu thiếu/sai token.
- **Authorization (phân quyền)**: bạn được làm gì? → 403 nếu không đủ quyền.
- **JWT (JSON Web Token)**: chuỗi 3 phần `header.payload.signature` (base64url), server ký để chống giả mạo. *A signed token carrying claims such as user id and expiry.*
- **Bearer token**: "ai cầm thẻ thì được vào" — gửi bằng header `Authorization: Bearer <token>`.

| Cookie session | Bearer token |
|---|---|
| Trình duyệt tự gửi cookie | Client tự thêm header |
| Hay dùng cho web UI (CRM) | Hay dùng cho REST API (Book API) |
| Playwright: `storageState` | Playwright: `extraHTTPHeaders` / `headers` |

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 — đăng ký + đăng nhập lấy token (helper dùng lại):**

```ts
// tests/api/helpers/auth.ts
import { expect, type APIRequestContext } from '@playwright/test';

export function newUser() {
  const stamp = `${Date.now()}${Math.floor(Math.random() * 1000)}`;
  return {
    name: `PW User ${stamp}`,
    email: `pw.${stamp}@example.com`,
    password: `Pw-${stamp}`,             // ≥ 6 ký tự, sinh ngẫu nhiên — không phải mật khẩu thật
  };
}

export interface LoginResponse { msg: string; accessToken: string; exp: string }

export async function getToken(api: APIRequestContext): Promise<string> {
  const user = newUser();
  const reg = await api.post('/api/register', { data: user });
  expect(reg.status(), await reg.text()).toBe(201);

  const login = await api.post('/api/login', {
    data: { email: user.email, password: user.password },
  });
  expect(login.status(), await login.text()).toBe(200);
  const body = (await login.json()) as LoginResponse;
  expect(body.accessToken, 'login phải trả accessToken').toBeTruthy();
  return body.accessToken;
}
```

1. `newUser()` — email/password **sinh ngẫu nhiên**, `@example.com` là domain dành cho ví dụ; không dùng tài khoản thật.
2. `LoginResponse` — shape thật của `POST /api/login`: `{ msg, accessToken, exp }`; token nằm ở **`body.accessToken`** (top-level).
3. Register trả **201** với body `{ msg }` — **không** có token/id, nên phải gọi tiếp `/api/login`. Nếu 409/422 → đọc `msg` (email trùng, password < 6 ký tự...).
4. Login 200 → kiểm tra `accessToken` có giá trị rồi trả về.

Kết quả mong đợi / Expected: `getToken` trả chuỗi dạng `eyJhbGciOi...` (JWT bắt đầu bằng `eyJ`).

**Ví dụ 2 — gọi `/api/me` có và không có token:**

```ts
import { test, expect } from '@playwright/test';
import { getToken } from './helpers/auth';

test('GET /api/me cần Bearer token', async ({ request }) => {
  const noToken = await request.get('/api/me');
  expect(noToken.status()).toBe(401);                       // (cần kiểm tra: 401 hay 403)

  const token = await getToken(request);
  const me = await request.get('/api/me', {
    headers: { Authorization: `Bearer ${token}` },
  });
  expect(me, await me.text()).toBeOK();
  const profile = await me.json();                          // { id, name, email, avatarUrl, phone, address, config }
  expect(profile.email).toContain('@example.com');          // email của user vừa tạo
});
```

1. Gọi không token → kỳ vọng 401 (test **negative**).
2. `getToken(request)` — dùng chính fixture `request` (có `baseURL` từ project `api`).
3. `headers: { Authorization: \`Bearer ${token}\` }` — đúng định dạng: chữ `Bearer`, **một dấu cách**, rồi token.
4. `/api/me` trả `{ id, name, email, avatarUrl, phone, address, config }` → assert trực tiếp `profile.email`.

Kết quả mong đợi / Expected: pass; body `/api/me` chứa email vừa đăng ký.

**Ví dụ 3 (nâng cao) — context "đã đăng nhập" + logout làm token mất hiệu lực:**

```ts
test('logout vô hiệu hoá token', async ({ playwright }) => {
  const anon = await playwright.request.newContext({ baseURL: 'https://book.anhtester.com' });
  const token = await getToken(anon);
  await anon.dispose();

  const authed = await playwright.request.newContext({
    baseURL: 'https://book.anhtester.com',
    extraHTTPHeaders: { Authorization: `Bearer ${token}` },
  });
  try {
    await expect(await authed.get('/api/me')).toBeOK();
    await expect(await authed.delete('/api/logout')).toBeOK();

    const afterLogout = await authed.get('/api/me');
    console.log('Sau logout / after logout:', afterLogout.status());
    // JWT stateless có thể VẪN hợp lệ sau logout — (cần kiểm tra) hành vi thật của API
  } finally {
    await authed.dispose();
  }
});
```

1. Context `anon` chỉ để lấy token, xong thì `dispose()`.
2. Context `authed` có `extraHTTPHeaders` → **mọi** request tự kèm token, không lặp lại `headers`.
3. `DELETE /api/logout` — đăng xuất.
4. JWT thường **stateless**; nếu server không có blacklist thì token vẫn dùng được tới khi hết hạn. Vì vậy thầy chỉ log, chưa assert — bạn kiểm tra rồi viết assertion (đó cũng là một **bug bảo mật tiềm năng** đáng báo cáo).

Kết quả mong đợi / Expected: 2 assertion đầu pass; dòng log cho biết status sau logout.

### 5.3 Ứng dụng thực tế / Real-world usage

❌ **Bad — token dán cứng, login lại ở mọi request:**

```ts
const TOKEN = 'eyJhbGciOiJIUzI1NiIs...';                 // hết hạn → cả suite đỏ; lộ bí mật trong git
for (const name of names) {
  const t = await getToken(request);                    // login N lần, chậm, có thể bị rate-limit
  await request.post('/api/category-book', { headers: { Authorization: t }, data: { name } }); // thiếu "Bearer "
}
```

✅ **Good — lấy token một lần mỗi worker, đưa vào context bằng fixture (chi tiết mục 8):**

```ts
const t = await getToken(request);
const headers = { Authorization: `Bearer ${t}` };
for (const name of names) {
  await expect(await request.post('/api/category-book', { headers, data: { name } })).toBeOK();
}
```

Tại sao / Why: token sinh lúc chạy (không lộ, không hết hạn giữa chừng); ít lần login; định dạng header đúng.

### 5.4 Best Practices

- ❌ `Authorization: token` hoặc `Bearer:token` → 401. ✅ `Bearer <token>`.
- ❌ `console.log(token)` vào log CI → lộ bí mật. ✅ Chỉ log độ dài hoặc 6 ký tự đầu nếu cần.
- ❌ Dùng 1 user chung cho mọi worker rồi cùng sửa dữ liệu của user đó → test song song giẫm chân. ✅ Mỗi worker một user (worker-scoped fixture).
- **Senior:** viết test negative (thiếu token, token sai chữ ký, token hết hạn); phân biệt 401/403; nếu thời hạn token ngắn hơn thời gian chạy suite → cơ chế refresh; không commit `.env`.

---

## 6. Truyền Param và xử lý Pagination / Query params & pagination

### 6.1 Kiến thức nền tảng / Foundations

**Query param** là phần sau dấu `?` trong URL: `/api/book?limit=10&page=2&search=java`. *Key-value pairs appended to the URL to filter/sort/paginate.*
**Path param** nằm **trong** đường dẫn: `/api/book/{id}`.

**Pagination (phân trang)**: server không trả 10.000 cuốn sách một lần mà chia trang — như cuốn danh bạ chia nhiều trang.

| Tham số Book API | Ý nghĩa / Meaning |
|---|---|
| `limit` | Số phần tử mỗi trang |
| `page` | Số trang (bắt đầu từ 1; response trả lại `pagination.currentPage`) |
| `search` | Từ khoá — khớp `name`, `description`, `slug`, `author`, `publisher`, `isbn` |
| `sort` | **Field** dùng để sắp xếp: `name`, `description`, `status`, `createdAt`, `updatedAt` (mặc định), `slug`, `price`, `currentPrice`, `viewCount`, `author`, `publisher`, `publishYear`, `pageCount` |
| `sortBy` | **Chiều** sắp xếp: `asc` \| `desc` (mặc định `desc`) |

Response: `{ list: Book[], pagination: { total, totalPage, currentPage, lengthData } }` — `total` là tổng số bản ghi khớp, `totalPage` là tổng số trang, `lengthData` là số phần tử của trang hiện tại.

**Vì sao cần "max guard" (giới hạn số vòng lặp)?** Nếu API bỏ qua `page` và luôn trả trang 1 đầy đủ, vòng `while (hasMore)` sẽ **chạy mãi** → test treo tới timeout. Luôn có giới hạn cứng. *Always cap the loop to avoid infinite pagination.*

### 6.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 — `params` thay vì tự nối chuỗi:**

```ts
test('params tự encode', async ({ request }) => {
  const res = await request.get('/api/book', {
    params: { limit: 5, page: 1, search: 'lập trình & code' },
  });
  expect(res).toBeOK();
  console.log(res.url());
});
```

1. `params` nhận object (`string | number | boolean`), Playwright tự **encode** (dấu cách, `&`, tiếng Việt).
2. `res.url()` — URL cuối cùng đã gửi, rất hữu ích để debug.

Kết quả mong đợi / Expected: log kiểu `https://book.anhtester.com/api/book?limit=5&page=1&search=l%E1%BA%ADp+tr%C3%ACnh+%26+code`.

**Ví dụ 2 — kiểm tra search + sort:**

```ts
test('search và sort theo giá', async ({ request }) => {
  const res = await request.get('/api/book', {
    params: { limit: 20, sort: 'price', sortBy: 'asc' },  // sort = field, sortBy = chiều
  });
  expect(res, await res.text()).toBeOK();
  const { list } = (await res.json()) as { list: Array<{ price: number }> };

  const prices = list.map((b) => b.price);
  const sorted = [...prices].sort((a, b) => a - b);
  expect(prices).toEqual(sorted);
});
```

1. `sort: 'price', sortBy: 'asc'` — `sort` chọn **field** (enum), `sortBy` chọn **chiều** `asc`/`desc`.
2. `map((b) => b.price)` — `price` là số nguyên trong schema `Book`.
3. `[...prices].sort(...)` — copy rồi sort (không sửa mảng gốc), so sánh với thứ tự server trả.

Kết quả mong đợi / Expected: pass nếu API sort đúng; nếu fail → **bug sort** (tham số đã đúng spec) — đính kèm `res.url()` khi báo bug.

**Ví dụ 3 (nâng cao) — đọc hết mọi trang có max guard:**

```ts
import { expect, type APIRequestContext } from '@playwright/test';

type Book = { id: string; name: string; [field: string]: unknown };
type Pagination = { total: number; totalPage: number; currentPage: number; lengthData: number };

export async function fetchAllBooks(
  api: APIRequestContext,
  query: { search?: string; sort?: string; sortBy?: 'asc' | 'desc' } = {},
  limit = 10,
  maxPages = 50,
): Promise<Book[]> {
  const all: Book[] = [];

  for (let pageNo = 1; pageNo <= maxPages; pageNo++) {
    const res = await api.get('/api/book', { params: { ...query, limit, page: pageNo } });
    expect(res, `page=${pageNo}: ${await res.text()}`).toBeOK();
    const { list, pagination } = (await res.json()) as { list: Book[]; pagination: Pagination };

    all.push(...list);
    if (pagination.currentPage >= pagination.totalPage) {   // trang cuối / last page
      expect(all.length).toBe(pagination.total);
      return all;
    }
  }
  throw new Error(`Vượt quá ${maxPages} trang — dừng để tránh vòng lặp vô hạn`);
}
```

| Dòng / Line | Giải thích |
|---|---|
| `query = {}` | Tham số lọc tuỳ chọn (`search`, `sort` = field, `sortBy` = `asc`/`desc`) |
| `for (pageNo = 1; pageNo <= maxPages; ...)` | **Max guard**: tối đa `maxPages` vòng |
| `params: { ...query, limit, page: pageNo }` | Gộp lọc + phân trang |
| `{ list, pagination }` | Shape thật: `pagination = { total, totalPage, currentPage, lengthData }` |
| `currentPage >= totalPage` | Điều kiện dừng chính xác theo server (dùng `>=` để cũng dừng khi `totalPage = 0`) |
| `expect(all.length).toBe(pagination.total)` | Đã gom đủ mọi bản ghi (có thể lệch nếu người khác thêm/xoá sách giữa chừng) |
| `throw` cuối hàm | Không im lặng trả dữ liệu thiếu |

Sử dụng / Usage:

```ts
test('mọi kết quả search đều chứa từ khoá', async ({ request }) => {
  const keyword = 'a';
  const books = await fetchAllBooks(request, { search: keyword }, 10, 20);
  console.log('Tổng / total:', books.length);
  for (const b of books) {
    expect(JSON.stringify(b).toLowerCase()).toContain(keyword);
  }
});
```

Kết quả mong đợi / Expected: pass; log tổng số sách khớp (bằng `pagination.total`). Search khớp cả `description`, `slug`, `author`, `publisher`, `isbn` nên assert trên toàn bộ JSON của sách là hợp lý.

### 6.3 Ứng dụng thực tế / Real-world usage

❌ **Bad:**

```ts
const res = await request.get(`/api/book?search=${keyword}&page=${p}`); // không encode: "C# & .NET" vỡ URL
let page = 1;
while (true) { /* ... */ page++; }                                        // không có max guard
```

✅ **Good:** dùng `params`, tách logic phân trang thành hàm/service (`BookClient.listAll()` ở mục 8), dừng theo `pagination.currentPage >= pagination.totalPage` và luôn có max guard.

Kết hợp UI + POM: lấy tổng số kết quả qua `fetchAllBooks(request, { search })`, sau đó tìm cùng từ khoá trên UI `BookManagementPage` và so sánh **một bản ghi** cụ thể (UI có thể hiển thị khác số trang).

### 6.4 Best Practices

- ❌ Quên rằng `page` có thể bắt đầu từ 0 → bỏ sót trang đầu. ✅ Kiểm tra docs, test cả `page=0`.
- ❌ Assert "trang 1 có đúng 10 phần tử" trên dữ liệu demo thay đổi. ✅ `toBeLessThanOrEqual(limit)`.
- ✅ Test biên / boundary: `limit=0`, `limit=-1`, `page` rất lớn → kỳ vọng list rỗng hoặc 400 (theo spec).
- **Senior:** dữ liệu có thể thay đổi **giữa hai lần gọi trang** (người khác thêm sách) → trùng/sót bản ghi; với test chính xác, tự tạo dữ liệu có prefix riêng rồi `search` theo prefix đó.

---

## 7. Gửi form, Multipart và upload file / Forms, multipart & file upload

### 7.1 Kiến thức nền tảng / Foundations

Có 3 "phong bì" gửi dữ liệu / three envelopes:

| Option Playwright | Content-Type | Hình dạng body | Ví dụ đời thường |
|---|---|---|---|
| `data` | `application/json` | `{"email":"a@x.com"}` | Gửi email có nội dung có cấu trúc |
| `form` | `application/x-www-form-urlencoded` | `email=a%40x.com&password=...` | Điền phiếu giấy |
| `multipart` | `multipart/form-data; boundary=...` | Nhiều "phần", mỗi phần có thể là file | Gửi bưu kiện nhiều ngăn, có cả ảnh |

**Upload file** qua API = gửi `multipart/form-data` với một phần là file (tên file, mime type, nội dung bytes).
*File upload uses multipart/form-data where one part carries the file bytes.*

> ℹ️ **Book API nhận cả 3 "phong bì":** theo OpenAPI spec, các endpoint ghi dữ liệu (vd. `POST /api/category-book`, `POST /api/login`) chấp nhận `application/json`, `application/x-www-form-urlencoded` **và** `multipart/form-data`. Spec **không** mô tả endpoint upload file riêng, nên với Book API ta gửi multipart chứa **các field dạng text**. Phần "upload file thật" dùng dịch vụ echo công khai `https://httpbin.org` (tuỳ chọn — trả lại đúng những gì bạn gửi; là dịch vụ bên thứ ba nên chỉ gửi dữ liệu giả).
> *Book API write endpoints accept JSON, urlencoded and multipart bodies; there is no documented file-upload endpoint, so file-part demos use httpbin as an optional echo service.*

### 7.2 Cú pháp và cách sử dụng / Syntax & usage

Chuẩn bị chung (giống mục 4.2): `token` lấy trong `beforeAll` bằng `getToken()`, `auth()` trả header Bearer, `uniqueCategory()` sinh tên ≤ 24 ký tự.

**Ví dụ 1 — `form` (URL-encoded) tới `POST /api/category-book`:**

```ts
test('tạo category bằng form urlencoded', async ({ request }) => {
  const name = uniqueCategory();
  try {
    const res = await request.post('/api/category-book', {
      headers: auth(),
      form: { name, isActive: 'true' },
    });
    expect(res.status(), await res.text()).toBe(201);
    expect(res.request().headers()['content-type']).toContain('application/x-www-form-urlencoded');

    const { list } = await (await request.get('/api/category-book')).json();
    expect(list.map((c: { name: string }) => c.name)).toContain(name);
  } finally {
    await request.delete(`/api/category-book/${encodeURIComponent(name)}`, { headers: auth() });
  }
});
```

1. `form: {...}` — Playwright encode thành `name=...&isActive=true` và tự đặt `Content-Type: application/x-www-form-urlencoded`. Giá trị form luôn là **chuỗi** (server tự chuyển `'true'` → boolean).
2. `res.request().headers()` — xem lại request đã gửi để chắc chắn đúng Content-Type.
3. Kiểm tra qua `GET /api/category-book` (`{ list: [{ name, isActive, bookCount }] }`).
4. `finally` + `DELETE /api/category-book/{name}` — dọn dẹp theo **tên**.

Kết quả mong đợi / Expected: pass; status 201, body `{ msg }`. (401/403 → tài khoản thiếu quyền.)

**Ví dụ 2 — `multipart` tới `POST /api/category-book`:**

```ts
test('tạo category bằng multipart/form-data', async ({ request }) => {
  const name = uniqueCategory();
  try {
    const res = await request.post('/api/category-book', {
      headers: auth(),
      multipart: { name, isActive: 'false' },
    });
    expect(res.status(), await res.text()).toBe(201);
    expect(res.request().headers()['content-type']).toMatch(/^multipart\/form-data; boundary=/);

    const { list } = (await (await request.get('/api/category-book')).json()) as {
      list: Array<{ name: string; isActive: boolean }>;
    };
    expect(list.find((c) => c.name === name)?.isActive).toBe(false);
  } finally {
    await request.delete(`/api/category-book/${encodeURIComponent(name)}`, { headers: auth() });
  }
});
```

1. `multipart: { name, isActive }` — mỗi key là một "phần" (part) dạng text.
2. Header có `boundary=` — chuỗi phân cách các phần do Playwright sinh; **không tự đặt** Content-Type cho multipart.
3. Assert `isActive === false` — chứng minh server đã đọc đúng field từ multipart.
4. Gửi trùng tên lần nữa sẽ nhận **409** — dễ viết thêm test negative.

Kết quả mong đợi / Expected: pass.

**Ví dụ 3 (tuỳ chọn) — echo `form` với httpbin:**

```ts
test('gửi form urlencoded (echo)', async ({ request }) => {
  const res = await request.post('https://httpbin.org/post', {
    form: { name: 'Nguyễn Văn A', role: 'tester' },
  });
  expect(res).toBeOK();
  const body = await res.json();
  expect(body.headers['Content-Type']).toContain('application/x-www-form-urlencoded');
  expect(body.form).toEqual({ name: 'Nguyễn Văn A', role: 'tester' });
});
```

1. `form: {...}` — Playwright encode thành `name=...&role=...` và đặt Content-Type.
2. httpbin trả lại `headers` (tên header viết hoa kiểu `Content-Type`) và `form` (dữ liệu đã giải mã) — tiện để "nhìn thấy" request mình gửi.

Kết quả mong đợi / Expected: pass.

**Ví dụ 4 (tuỳ chọn) — `multipart` với file tạo từ `Buffer` (echo httpbin):**

```ts
test('upload file từ buffer', async ({ request }) => {
  const res = await request.post('https://httpbin.org/post', {
    multipart: {
      title: 'Bìa sách',
      cover: {
        name: 'cover.txt',
        mimeType: 'text/plain',
        buffer: Buffer.from('noi dung file mau'),
      },
    },
  });
  expect(res).toBeOK();
  const body = await res.json();
  expect(body.form.title).toBe('Bìa sách');
  expect(body.files.cover).toBe('noi dung file mau');
});
```

1. `multipart` — mỗi key là một "phần" (part).
2. `title: 'Bìa sách'` — phần dạng text.
3. `cover: { name, mimeType, buffer }` — phần dạng **file**: tên file, kiểu MIME, nội dung bytes.
4. httpbin trả file văn bản dưới dạng chuỗi trong `files`; file nhị phân (ảnh) sẽ là chuỗi `data:...;base64,...`.

Kết quả mong đợi / Expected: pass.

**Ví dụ 5 (nâng cao, tuỳ chọn) — upload file thật từ đĩa bằng stream (echo httpbin):**

```ts
import fs from 'node:fs';

test('upload file từ đĩa', async ({ request }) => {
  const filePath = test.info().outputPath('report.csv');      // thư mục output riêng của test
  fs.writeFileSync(filePath, 'id,title\n1,Playwright\n');

  const res = await request.post('https://httpbin.org/post', {
    multipart: {
      description: 'CSV upload',
      file: fs.createReadStream(filePath),
    },
  });
  expect(res, await res.text()).toBeOK();
  const body = await res.json();
  expect(body.files.file).toContain('Playwright');
  expect(body.headers['Content-Type']).toMatch(/^multipart\/form-data; boundary=/);
});
```

1. `test.info().outputPath(...)` — đường dẫn trong `test-results/...` riêng cho test → không đụng file của test song song, tự nằm trong thư mục output.
2. `fs.createReadStream(path)` — Playwright đọc stream, tự lấy tên file và đoán mime type.
3. Header có `boundary=` — chuỗi phân cách các phần do Playwright sinh; **không tự đặt** Content-Type cho multipart.

Kết quả mong đợi / Expected: pass. (Bản Playwright mới cũng cho phép truyền `FormData` vào `multipart` để gửi nhiều file cùng tên field.)

### 7.3 Ứng dụng thực tế / Real-world usage

❌ **Bad:**

```ts
await request.post('/upload', {
  headers: { 'Content-Type': 'multipart/form-data' },   // thiếu boundary → server không parse được
  data: { file: fs.readFileSync('C:\\Users\\me\\Desktop\\a.png') }, // data = JSON, đường dẫn tuyệt đối máy cá nhân
});
```

✅ **Good:**

```ts
await request.post(UPLOAD_PATH, {                       // endpoint upload của dự án bạn (lấy từ Swagger)
  multipart: {
    file: { name: 'cover.png', mimeType: 'image/png', buffer: fs.readFileSync(path.resolve('test-data/cover.png')) },
  },
});
```

Tại sao / Why: để Playwright tự đặt Content-Type + boundary; file test nằm trong repo (`test-data/`), đường dẫn tương đối theo thư mục dự án.

Kết hợp UI: upload trên **giao diện** dùng `page.getByLabel('...').setInputFiles(path)` (Bài 9); upload qua **API** dùng `multipart`. Chiến lược tốt: API upload để chuẩn bị dữ liệu, UI chỉ kiểm tra hiển thị.

### 7.4 Best Practices

| Lỗi / Mistake | Sửa / Fix |
|---|---|
| Dùng `data` + `form` cùng lúc | Chỉ một trong `data` / `form` / `multipart` |
| Tự set `Content-Type: multipart/form-data` | Bỏ đi, Playwright tự thêm boundary |
| Gửi JSON tới endpoint chỉ nhận form → 400/415 | Đọc Swagger: `consumes` / `requestBody.content` |
| File test lớn commit vào repo | Sinh file nhỏ lúc chạy (`Buffer.from`, `outputPath`) |

**Senior:** test negative cho upload: file quá lớn (413), sai mime (415), tên file có ký tự đặc biệt/unicode, file rỗng; kiểm tra file đã lưu bằng cách GET/download lại và so sánh `res.body()` (Buffer) với nội dung gốc.

---

## 8. Cấu trúc API Framework / API framework structure

### 8.1 Kiến thức nền tảng / Foundations

Khi có 5 test, gọi `request.post(...)` trực tiếp là được. Khi có 500 test, mỗi lần API đổi đường dẫn bạn phải sửa 500 chỗ. **API Framework** = áp dụng tư duy POM cho API.
*An API framework applies Page-Object thinking to HTTP: one place per endpoint, typed data, reusable auth, automatic cleanup.*

| Lớp / Layer | Tương đương UI / UI analogy | Trách nhiệm / Responsibility |
|---|---|---|
| **Client** | Page Object | Biết endpoint, method, header; trả `APIResponse` thô (dùng cho cả test negative) |
| **Service** | Business flow / Component | Ghép nhiều call thành nghiệp vụ, assert "đường vui" (happy path), trả **kiểu dữ liệu** |
| **Model** (types) | — | `interface` mô tả request/response |
| **Builder** | Test data factory | Sinh payload hợp lệ, unique, cho phép ghi đè từng field |
| **Fixture** | Fixture POM (Bài 10) | Tạo token, context đã xác thực, client; dọn dẹp tự động |
| **Cleanup tracker** | — | Ghi lại tài nguyên đã tạo, xoá ngược thứ tự khi teardown |

Cấu trúc thư mục đề xuất / Suggested layout:

```text
api/
├─ config.ts                 # BOOK_URL, endpoint constants
├─ models/
│  ├─ auth.ts
│  ├─ book.ts
│  └─ category.ts
├─ clients/
│  ├─ BaseClient.ts
│  ├─ AuthClient.ts
│  ├─ CategoryClient.ts
│  └─ BookClient.ts
├─ services/
│  └─ CategoryService.ts
├─ builders/
│  ├─ UserBuilder.ts
│  └─ CategoryBuilder.ts
└─ fixtures/
   ├─ cleanup.ts
   └─ api-fixtures.ts
tests/api/
└─ category.api.spec.ts
```

### 8.2 Cú pháp và cách sử dụng / Syntax & usage

#### Bước 1 — Config & Models

```ts
// api/config.ts
export const BOOK_URL = process.env.BOOK_URL ?? 'https://book.anhtester.com';

export const ENDPOINTS = {
  register: '/api/register',
  login: '/api/login',
  me: '/api/me',
  logout: '/api/logout',
  categories: '/api/category-book',
  category: (name: string) => `/api/category-book/${encodeURIComponent(name)}`,
  books: '/api/book',
  book: (id: string) => `/api/book/${encodeURIComponent(id)}`, // nhận id hoặc slug
} as const;
```

```ts
// api/models/auth.ts
export interface RegisterRequest { name: string; email: string; password: string }
export interface LoginRequest { email: string; password: string }
export interface LoginResponse { msg: string; accessToken: string; exp: string }
export interface MessageResponse { msg: string }        // register / POST book / POST category
export interface Me { id: string; name: string; email: string; avatarUrl: string | null; phone: string | null; address: string | null; config: unknown }

// api/models/category.ts
export interface CreateCategoryRequest { name: string; isActive?: boolean }
export interface UpdateCategoryRequest { name: string; newName?: string; isActive?: boolean }
export interface Category { name: string; isActive: boolean; bookCount: number }
export interface CategoryList { list: Category[]; pagination: { total: number } }

// api/models/book.ts
export interface Book {
  id: string;
  name: string;
  slug: string;
  description: string | null;
  categories: string[];
  status: 'AVAILABLE' | 'UNAVAILABLE';
  price: number;
  currentPrice: number;          // server tự tính — không gửi lên
  author: string | null;
  createdAt: string;
  updatedAt: string;
  [extra: string]: unknown;      // publisher, isbn, picture, promotions...
}
export interface CreateBookRequest {
  name: string;
  categories: string[];          // bắt buộc — tên category
  price?: number;                // số nguyên 0..1_000_000_000, mặc định 50000
  author?: string;
  description?: string;
}
export interface Pagination { total: number; totalPage: number; currentPage: number; lengthData: number }
export interface Paged<T> { list: T[]; pagination: Pagination }
export type BookSortField =
  | 'name' | 'description' | 'status' | 'createdAt' | 'updatedAt' | 'slug' | 'price'
  | 'currentPrice' | 'viewCount' | 'author' | 'publisher' | 'publishYear' | 'pageCount';
export interface BookQuery { limit?: number; page?: number; search?: string; sort?: BookSortField; sortBy?: 'asc' | 'desc' }
```

1. `ENDPOINTS` — **một nơi duy nhất** chứa đường dẫn; `as const` cho kiểu chặt.
2. Hàm `category(name)` tự encode → không ai quên.
3. Model khớp OpenAPI spec: login trả `accessToken`; các POST tạo mới chỉ trả `{ msg }`; `CreateBookRequest` bắt buộc `name` + `categories`; `sort` là enum field, `sortBy` là `asc`/`desc`. `[extra: string]: unknown` giữ các field ít dùng mà không mất kiểm tra kiểu của field đã khai báo.

#### Bước 2 — Clients

```ts
// api/clients/BaseClient.ts
import { expect, type APIRequestContext, type APIResponse } from '@playwright/test';

export abstract class BaseClient {
  constructor(protected readonly api: APIRequestContext) {}

  /** Assert status rồi parse JSON có kiểu / assert status then parse typed JSON */
  protected async expectJson<T>(res: APIResponse, status: number): Promise<T> {
    expect(res.status(), `${res.url()} → ${await res.text()}`).toBe(status);
    return (await res.json()) as T;
  }
}
```

```ts
// api/clients/AuthClient.ts
import { BaseClient } from './BaseClient';
import { ENDPOINTS } from '../config';
import type { LoginRequest, LoginResponse, RegisterRequest } from '../models/auth';

export class AuthClient extends BaseClient {
  register(user: RegisterRequest) { return this.api.post(ENDPOINTS.register, { data: user }); }
  login(cred: LoginRequest) { return this.api.post(ENDPOINTS.login, { data: cred }); }
  me() { return this.api.get(ENDPOINTS.me); }
  logout() { return this.api.delete(ENDPOINTS.logout); }

  async registerAndLogin(user: RegisterRequest): Promise<string> {
    await this.expectJson(await this.register(user), 201);
    const body = await this.expectJson<LoginResponse>(await this.login(user), 200);
    if (!body.accessToken) throw new Error(`Login body không có 'accessToken': ${JSON.stringify(body)}`);
    return body.accessToken;
  }
}
```

```ts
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
// api/clients/BookClient.ts
import { BaseClient } from './BaseClient';
import { ENDPOINTS } from '../config';
import type { Book, BookQuery, CreateBookRequest, Paged } from '../models/book';

export class BookClient extends BaseClient {
  list(query: BookQuery = {}) { return this.api.get(ENDPOINTS.books, { params: { ...query } }); }
  get(id: string) { return this.api.get(ENDPOINTS.book(id)); }
  create(body: CreateBookRequest) { return this.api.post(ENDPOINTS.books, { data: body }); }
  patch(id: string, body: Partial<CreateBookRequest>) { return this.api.patch(ENDPOINTS.book(id), { data: body }); }
  remove(id: string) { return this.api.delete(ENDPOINTS.book(id)); }

  /** POST chỉ trả { msg } → tra id bằng search theo tên duy nhất */
  async findIdByName(name: string): Promise<string> {
    const { list } = await this.expectJson<Paged<Book>>(await this.list({ search: name, limit: 10 }), 200);
    const book = list.find((b) => b.name === name);
    if (!book) throw new Error(`Không tìm thấy sách "${name}"`);
    return book.id;
  }

  async listAll(query: Omit<BookQuery, 'page' | 'limit'> = {}, limit = 10, maxPages = 50): Promise<Book[]> {
    const all: Book[] = [];
    for (let page = 1; page <= maxPages; page++) {
      const { list, pagination } = await this.expectJson<Paged<Book>>(await this.list({ ...query, limit, page }), 200);
      all.push(...list);
      if (pagination.currentPage >= pagination.totalPage) return all;
    }
    throw new Error(`listAll vượt quá ${maxPages} trang`);
  }
}
```

Giải thích / Explanation:
1. `BaseClient` giữ `api` (một `APIRequestContext`) — client **không tự tạo** context, nhận từ fixture (dependency injection).
2. Method "thô" (`create`, `remove`...) trả `Promise<APIResponse>` → test negative tự assert 400/401.
3. Method "cao cấp" (`registerAndLogin`, `findIdByName`, `listAll`) assert happy path và trả dữ liệu có kiểu. `findIdByName` tồn tại vì `POST /api/book` **không** trả id; `listAll` dừng theo `pagination.currentPage >= pagination.totalPage`.
4. `expectJson` in URL + body khi fail → báo lỗi dễ đọc.
5. Không có header token trong client — token nằm ở **context** (fixture) → client dùng được cho cả user ẩn danh lẫn đã đăng nhập.

#### Bước 3 — Builders

```ts
// api/builders/UserBuilder.ts
import type { RegisterRequest } from '../models/auth';

export class UserBuilder {
  private readonly stamp = `${Date.now()}${Math.floor(Math.random() * 1e4)}`;
  private data: RegisterRequest = {
    name: `PW User ${this.stamp}`,
    email: `pw.${this.stamp}@example.com`,
    password: `Pw-${this.stamp}`,
  };
  withName(name: string) { this.data.name = name; return this; }
  withPassword(password: string) { this.data.password = password; return this; }
  build(): RegisterRequest { return { ...this.data }; }
}

// api/builders/CategoryBuilder.ts
import type { CreateCategoryRequest } from '../models/category';

export class CategoryBuilder {
  private data: CreateCategoryRequest = {
    name: `pw${Date.now()}${Math.floor(Math.random() * 100)}`.slice(0, 24),
  };
  withName(name: string) { this.data.name = name; return this; }
  inactive() { this.data.isActive = false; return this; }
  build(): CreateCategoryRequest { return { ...this.data }; }
}
```

1. Giá trị mặc định **hợp lệ và unique** → test chỉ ghi đè field nó quan tâm.
2. `return this` → **fluent API**: `new CategoryBuilder().inactive().build()`.
3. `build()` trả **bản sao** → builder không bị sửa ngoài ý muốn.
4. Prefix `pw` giúp "sweeper" nhận diện dữ liệu test.

#### Bước 4 — Cleanup tracker + Fixtures

```ts
// api/fixtures/cleanup.ts
export class Cleanup {
  private readonly tasks: Array<{ label: string; fn: () => Promise<unknown> }> = [];
  add(label: string, fn: () => Promise<unknown>) { this.tasks.push({ label, fn }); }
  async runAll(): Promise<string[]> {
    const errors: string[] = [];
    for (const { label, fn } of this.tasks.reverse()) {   // LIFO: con trước cha
      try { await fn(); } catch (e) { errors.push(`${label}: ${String(e)}`); }
    }
    return errors;
  }
}
```

```ts
// api/fixtures/api-fixtures.ts
import { test as base, expect, type APIRequestContext } from '@playwright/test';
import { BOOK_URL } from '../config';
import { AuthClient } from '../clients/AuthClient';
import { CategoryClient } from '../clients/CategoryClient';
import { BookClient } from '../clients/BookClient';
import { UserBuilder } from '../builders/UserBuilder';
import { Cleanup } from './cleanup';

type WorkerFixtures = { authToken: string };
type TestFixtures = {
  authedApi: APIRequestContext;
  cleanup: Cleanup;
  categoryClient: CategoryClient;
  bookClient: BookClient;
};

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

  cleanup: async ({ authedApi }, use, testInfo) => {
    const cleanup = new Cleanup();
    await use(cleanup);
    const errors = await cleanup.runAll();
    if (errors.length) await testInfo.attach('cleanup-errors', { body: errors.join('\n') });
  },

  categoryClient: async ({ authedApi }, use) => { await use(new CategoryClient(authedApi)); },
  bookClient: async ({ authedApi }, use) => { await use(new BookClient(authedApi)); },
});

export { expect };
```

| Phần / Part | Giải thích |
|---|---|
| `base.extend<TestFixtures, WorkerFixtures>` | Khai báo kiểu cho fixture test-scope và worker-scope |
| `authToken: [fn, { scope: 'worker' }]` | Mỗi **worker** đăng ký 1 user + login **một lần**; mọi test trong worker dùng chung token → nhanh, và các worker không giẫm chân nhau |
| `playwright.request.newContext` | Fixture worker không dùng được `request` (test-scope) → tự tạo context |
| `authedApi` | Context có sẵn header Bearer; `dispose()` sau `use` |
| `cleanup: async ({ authedApi }, ...)` | Phụ thuộc `authedApi` ⇒ Playwright **teardown cleanup TRƯỚC** khi dispose `authedApi` (teardown ngược thứ tự setup) → lúc dọn context vẫn còn sống |
| `testInfo.attach('cleanup-errors')` | Lỗi dọn dẹp không làm đỏ test chính nhưng hiện trong report |
| `categoryClient`, `bookClient` | Client đã "đăng nhập", test chỉ cần khai báo tên fixture |

#### Bước 5 — Test sử dụng framework

```ts
// tests/api/category.api.spec.ts
import { test, expect } from '../../api/fixtures/api-fixtures';
import { CategoryBuilder } from '../../api/builders/CategoryBuilder';
import type { CategoryList } from '../../api/models/category';

test('tạo và đổi tên category', async ({ categoryClient, cleanup }) => {
  const category = new CategoryBuilder().build();
  let current = category.name;
  cleanup.add(`category ${category.name}`, () => categoryClient.remove(current));

  await expect(await categoryClient.create(category)).toBeOK();

  const newName = `${category.name}r`.slice(0, 24);
  await expect(await categoryClient.update({ name: category.name, newName, isActive: true })).toBeOK();
  current = newName;

  const { list } = (await (await categoryClient.list()).json()) as CategoryList;
  expect(list.map((c) => c.name)).toContain(newName);
});

test('tạo category không có token bị từ chối', async ({ request }) => {
  const res = await request.post('/api/category-book', { data: new CategoryBuilder().build() });
  expect([401, 403]).toContain(res.status());             // (cần kiểm tra) mã chính xác
});
```

1. Test **không thấy** URL, token, `dispose` — chỉ còn nghiệp vụ.
2. `cleanup.add(...)` **ngay sau khi biết tên**, trước cả khi tạo — kể cả create fail giữa chừng vẫn an toàn (DELETE 404 bị bỏ qua vì `remove` không throw).
3. Closure `() => categoryClient.remove(current)` đọc `current` **lúc dọn** → xoá đúng tên sau khi đổi.
4. Test negative dùng fixture `request` thường (không token).

Kết quả mong đợi / Expected: 2 test pass; report hiển thị không có `cleanup-errors`.

### 8.3 Ứng dụng thực tế / Real-world usage — framework + UI POM

```ts
// tests/ui/category-ui.spec.ts — project chromium
import { test, expect } from '../../api/fixtures/api-fixtures';
import { CategoryBuilder } from '../../api/builders/CategoryBuilder';
import { CategoryManagementPage } from '../../pages/CategoryManagementPage';

test('category tạo qua API hiển thị trên UI', async ({ page, categoryClient, cleanup }) => {
  const { name } = new CategoryBuilder().build();
  cleanup.add(`category ${name}`, () => categoryClient.remove(name));
  await expect(await categoryClient.create({ name })).toBeOK();

  const ui = new CategoryManagementPage(page);
  await ui.goto();                                   // có thể cần đăng nhập UI — (cần kiểm tra)
  await expect(ui.category(name)).toBeVisible();
});
```

❌ **Bad — "framework" kiểu God-class, mọi thứ static:**

```ts
export class Api {
  static token = 'eyJ...';                                   // dùng chung toàn cục, hard-code
  static async createCategory(request: any, name: string) {  // any, không kiểu
    const r = await request.post('https://book.anhtester.com/api/category-book', {
      headers: { Authorization: 'Bearer ' + Api.token }, data: { name } });
    return (await r.json()).data;                            // nuốt status, nuốt lỗi
  }
}
```

✅ **Good:** client nhỏ theo tài nguyên, nhận context qua constructor; token từ worker fixture; trả `APIResponse` hoặc dữ liệu có kiểu sau khi assert status; dọn dẹp bằng fixture.

Tại sao / Why: dễ test song song (không trạng thái static), dễ đổi môi trường, lỗi rõ ràng, thêm endpoint mới chỉ thêm method.

### 8.4 Best Practices

| Lỗi / Mistake | Sửa / Fix |
|---|---|
| Client tự tạo `newContext()` bên trong mỗi method | Nhận context qua constructor (DI) |
| Client luôn assert 200 → không viết được test negative | Tách method thô (trả `APIResponse`) và method happy-path |
| Fixture `cleanup` không phụ thuộc `authedApi` → context bị dispose trước khi dọn | Khai báo phụ thuộc để đúng thứ tự teardown |
| Dùng `any` khắp nơi | Model `interface`, generic `expectJson<T>` |
| Login trong `beforeEach` | Token worker-scoped |

**Senior để ý / Senior concerns:**
- **Separation of concerns**: Client (HTTP) ≠ Service (nghiệp vụ) ≠ Test (kỳ vọng).
- **Schema validation** ở một chỗ (vd. trong `expectJson`) khi dự án có thư viện schema.
- **Observability**: gắn `X-Trace-Id` qua `extraHTTPHeaders`, attach request/response khi fail.
- **Data hygiene**: prefix dữ liệu, cleanup LIFO idempotent, sweeper định kỳ, user đăng ký trong demo có thể không xoá được — ghi chú điều đó cho team.
- **Tránh over-engineering**: chỉ thêm lớp Service khi có luồng nghiệp vụ nhiều bước thật sự.

---

## 9. Tổng kết / Summary

| Chủ đề / Topic | Nhớ 1 câu / One-liner |
|---|---|
| HTTP | Request = method + URL + header + body; Response = status + header + body |
| `request` fixture | `APIRequestContext` theo test, đọc `baseURL`/`extraHTTPHeaders` từ project `api` |
| GET | Assert status → header → body; key header viết thường |
| Write methods | `data` cho JSON; PUT thay thế, PATCH sửa 1 phần; luôn dọn trong `finally`/fixture |
| Bearer | `Authorization: Bearer <token>`; token sinh lúc chạy, mỗi worker một user |
| Pagination | `params` tự encode; vòng lặp luôn có max guard |
| Form/Multipart | `form` urlencoded, `multipart` cho file/form nhiều phần (Book API nhận cả hai); không tự set Content-Type |
| Framework | Config → Models → Clients → Builders → Fixtures (+ Cleanup) |

👉 Tiếp theo / Next:
- [5. Thực hành / Practice](./bai-tap.md)
- [6. Kiểm tra kiến thức / Interview questions](./phong-van.md)
