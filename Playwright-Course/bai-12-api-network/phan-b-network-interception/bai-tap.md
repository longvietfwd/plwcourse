# 5. Thực hành / Practice — Bài 12 (Phần B): Network Interception & API + UI

> Quay lại bài giảng / Back to lesson: [README.md](./README.md) · Phỏng vấn / Interview: [phong-van.md](./phong-van.md)
>
> Quy ước chung / Conventions: TypeScript + `@playwright/test`; Book dùng `test.use({ baseURL: 'https://book.anhtester.com' })`; CRM credential chỉ qua `process.env.CRM_USER` / `process.env.CRM_PASSWORD`; dữ liệu tạo mới phải duy nhất (`Date.now()`) và được dọn dẹp; không dùng `waitForTimeout`.

## Danh sách bài tập / Exercises

| # | Cấp độ / Level | Chủ đề / Topic |
|---|---|---|
| 1 | Junior | Theo dõi request của dashboard Book |
| 2 | Junior+ | `waitForResponse` + kiểm tra tham số `limit=1` và shape JSON |
| 3 | Middle | Mock `/api/book` (rỗng, lỗi 500) + chặn ảnh, đếm số lần mock được dùng |
| 4 | Middle+ | `route.fetch` sửa JSON thật + `route.continue` sửa header + `unroute` |
| 5 | Senior | Hybrid: user & category tạo bằng API, kiểm tra UI `/category-management`, dọn dẹp bằng API, kèm fixture "network health" |

---

### Bài 1 — Junior: Ghi nhật ký API của dashboard / Log dashboard API calls

**Đề bài / Task**: Viết test mở `https://book.anhtester.com/`, thu thập **tất cả** request có path bắt đầu bằng `/api/` (method + path + query). Kiểm tra danh sách có chứa đủ 5 request: `/api/book?limit=1`, `/api/user?limit=1`, `/api/promotion-book?limit=1`, `/api/category-book`, `/api/me`.

**Gợi ý / Hint**:
- `page.on('request', ...)` đăng ký **trước** `page.goto`.
- Dùng `new URL(req.url())` để lấy `pathname + search`.
- Chờ bằng `expect.poll(...)`, không dùng `waitForTimeout`.
- `expect.arrayContaining([...])`.

**Tiêu chí đạt / Done when**:
- Listener đăng ký trước điều hướng.
- Không có `waitForTimeout`.
- Assertion liệt kê đủ 5 path (thứ tự không quan trọng).

---

### Bài 2 — Junior+: Chờ đúng API và kiểm tra dữ liệu / Wait for the right API

**Đề bài / Task**: Mở dashboard, dùng `waitForResponse` chờ **cùng lúc** 3 API thống kê (`/api/book`, `/api/user`, `/api/promotion-book`). Với mỗi response: status 200, query `limit` = `"1"`, body có thuộc tính `list` là mảng và `list.length <= 1`.

**Gợi ý / Hint**:
- Viết helper `isApi(path)` so sánh `pathname` chính xác (vì `includes('/api/book')` khớp nhầm `/api/promotion-book`).
- `Promise.all([...waiters, page.goto('/')])`.
- Dùng `expect.soft` để thấy hết lỗi trong 1 lần chạy.

> ℹ️ Ta biết chắc `/api/book` trả `{ list: [...] }`. Với `/api/user` và `/api/promotion-book`, hãy in body ra trước (`console.log`) để xác nhận shape giống vậy; nếu khác, điều chỉnh assertion.

**Tiêu chí đạt / Done when**:
- 3 waiter tạo trước/cùng lúc với `goto`.
- Predicate so sánh `pathname`, không dùng `includes`.
- Kiểm tra `searchParams.get('limit')`.

---

### Bài 3 — Middle: Mock danh sách sách / Mock the book list

**Đề bài / Task**: Viết 2 test cho `/book-management`:
1. `/api/book` (GET) trả `{ list: [] }` → xác nhận UI nhận list rỗng và **handler mock thực sự được gọi** ít nhất 1 lần.
2. `/api/book` (GET) trả status `500` → xác nhận response 500 tới được trang và trang vẫn render (`body` không rỗng).

Cả 2 test phải **chặn ảnh/font** để chạy nhanh, và chỉ mock method `GET` (method khác `fallback`).

**Gợi ý / Hint**:
- Matcher: `(url) => url.pathname === '/api/book'`.
- Đếm: `let hits = 0;` tăng trong handler.
- Đặt phần "chặn ảnh" vào `test.beforeEach` hoặc fixture.
- Thứ tự: route đăng ký sau chạy trước → đăng ký route `'**/*'` chặn ảnh **trước**, route `/api/book` **sau**; route chặn ảnh phải `fallback()`/`continue()` với loại khác.

**Tiêu chí đạt / Done when**:
- Có assertion `hits > 0`.
- Không chặn nhầm POST/PATCH/DELETE.
- Không có request nào bị treo (mọi nhánh handler đều kết thúc route).

---

### Bài 4 — Middle+: Sửa dữ liệu thật & header / Patch real data and headers

**Đề bài / Task**:
1. Với mọi request tới `/api/**`, thêm header `x-test-run-id: pw-<timestamp>` bằng `route.continue` (không dùng `extraHTTPHeaders`). Chứng minh header đã được gắn (gợi ý: ghi nhật ký trong handler).
2. Với `GET /api/book`, dùng `route.fetch()` lấy dữ liệu thật rồi thêm tiền tố `[PATCHED] ` vào tên mỗi sách; xác nhận UI `/book-management` hiển thị ít nhất 1 text bắt đầu bằng `[PATCHED]`.
3. Sau đó `unroute` handler sửa sách, `reload` trang, và xác nhận **không còn** text `[PATCHED]`.

**Gợi ý / Hint**:
- Handler `/api/book` cụ thể đăng ký **sau** handler `/api/**` để chạy trước. Nhưng nếu handler `/api/book` `fulfill` thì header không được thêm (request đi bằng `route.fetch`) → truyền header luôn trong `route.fetch({ headers })`.
- `unroute` cần cùng tham chiếu matcher + handler.
- Field tên sách: kiểm tra trong `/swagger` (ví dụ dùng `name`).

**Tiêu chí đạt / Done when**:
- Header xuất hiện trên request thật.
- `[PATCHED]` hiển thị trước khi unroute, biến mất sau khi unroute + reload.

---

### Bài 5 — Senior: Hybrid + Network health fixture

**Đề bài / Task**: Xây dựng mini-framework:
1. `BookApiClient` (register, login, createCategory, deleteCategory).
2. `CategoryManagementPage` (POM) với `goto()` trả về response `/api/category-book` và `category(name)` trả locator.
3. Fixture:
   - `api` — đăng ký user mới + login, trả client có token.
   - `tempCategory` — tạo category `PW-<timestamp>` bằng API, teardown xoá bằng API.
   - `networkHealth` (auto) — ghi lại mọi response `/api/*` có status `>= 500` và mọi `requestfailed` của API; **cuối test** fail nếu có lỗi (đính kèm danh sách vào report bằng `testInfo.attach`).
4. Test: login UI bằng user vừa đăng ký → mở `/category-management` → kiểm tra response chứa tên category **và** UI hiển thị nó.

**Gợi ý / Hint**:
- Teardown ở fixture chạy kể cả khi test fail.
- `testInfo.attach('network-errors', { body: JSON.stringify(errors, null, 2), contentType: 'application/json' })`.
- Nếu user thường không có quyền tạo category (401/403), dùng tài khoản quản trị từ `process.env.BOOK_ADMIN_EMAIL` / `process.env.BOOK_ADMIN_PASSWORD`.

**Tiêu chí đạt / Done when**:
- Test không chứa URL API hay selector thô (nằm trong client/POM).
- Dữ liệu duy nhất và luôn được xoá.
- Lỗi network nền làm test fail với thông tin rõ ràng.

---

## Đáp án / Solutions

### Đáp án Bài 1 — Junior

```ts
import { test, expect } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

test('dashboard gọi đủ 5 API / dashboard calls 5 APIs', async ({ page }) => {
  const calls: string[] = [];

  page.on('request', (req) => {
    const url = new URL(req.url());
    if (url.pathname.startsWith('/api/')) {
      calls.push(`${req.method()} ${url.pathname}${url.search}`);
    }
  });

  await page.goto('/');

  await expect.poll(() => calls.length, { message: 'đợi dashboard gọi API' }).toBeGreaterThanOrEqual(5);
  console.log(calls);

  expect(calls).toEqual(
    expect.arrayContaining([
      'GET /api/book?limit=1',
      'GET /api/user?limit=1',
      'GET /api/promotion-book?limit=1',
      'GET /api/category-book',
      'GET /api/me',
    ]),
  );
});
```

**Giải thích / Explanation**:
- Listener đồng bộ, lưu chuỗi gọn `METHOD path?query` → dễ so sánh và đọc báo cáo.
- `expect.poll` tự lặp (mặc định đến timeout của expect) cho tới khi có ≥ 5 request — thay thế "chờ mù".
- `arrayContaining` cho phép thứ tự bất kỳ và có request thừa (ví dụ app gọi thêm API khác).
- Nếu query có thêm tham số (ví dụ `limit=1&page=1`), assertion sẽ fail và chỉ rõ chuỗi thực tế → điều chỉnh theo log `console.log(calls)`.

**Output mong đợi** (ví dụ): `[ 'GET /api/me', 'GET /api/book?limit=1', 'GET /api/user?limit=1', 'GET /api/promotion-book?limit=1', 'GET /api/category-book' ]`

---

### Đáp án Bài 2 — Junior+

```ts
import { test, expect, type Response } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

const isApi = (path: string) => (res: Response) =>
  new URL(res.url()).pathname === path && res.request().method() === 'GET';

test('3 API thống kê trả dữ liệu đúng / stats APIs are correct', async ({ page }) => {
  const paths = ['/api/book', '/api/user', '/api/promotion-book'];

  const [, ...responses] = await Promise.all([
    page.goto('/'),
    ...paths.map((p) => page.waitForResponse(isApi(p))),
  ]);

  for (const res of responses) {
    const label = new URL(res.url()).pathname;
    expect.soft(res.status(), `${label} status`).toBe(200);
    expect.soft(new URL(res.url()).searchParams.get('limit'), `${label} limit`).toBe('1');

    const body = await res.json();
    expect.soft(Array.isArray(body.list), `${label} có list[]`).toBe(true);
    expect.soft(body.list?.length ?? 0, `${label} list ≤ 1`).toBeLessThanOrEqual(1);
  }
});
```

**Giải thích / Explanation**:
- `Promise.all` khởi tạo các waiter đồng thời với `goto`: các `waitForResponse` được gọi **đồng bộ** khi xây mảng, nên đã lắng nghe trước khi trang gửi request.
- `const [, ...responses]` bỏ kết quả của `goto`, lấy 3 response theo đúng thứ tự `paths`.
- `isApi` so sánh `pathname` tuyệt đối + method → không khớp nhầm `/api/promotion-book` khi tìm `/api/book`.
- `expect.soft` + message → một lần chạy thấy mọi sai lệch.
- `limit=1` ⇒ `list.length ≤ 1` — xác nhận server tôn trọng tham số phân trang.

---

### Đáp án Bài 3 — Middle

```ts
import { test, expect } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

const isBookApi = (url: URL) => url.pathname === '/api/book';

test.beforeEach(async ({ page }) => {
  // Đăng ký TRƯỚC → chạy SAU các route trong test / registered first → runs last
  await page.route('**/*', (route) =>
    ['image', 'font', 'media'].includes(route.request().resourceType()) ? route.abort() : route.fallback(),
  );
});

test('danh sách sách rỗng / empty books', async ({ page }) => {
  let hits = 0;
  await page.route(isBookApi, (route) => {
    if (route.request().method() !== 'GET') return route.fallback();
    hits++;
    return route.fulfill({ json: { list: [] } });
  });

  const res = page.waitForResponse((r) => isBookApi(new URL(r.url())));
  await page.goto('/book-management');

  expect(await (await res).json()).toEqual({ list: [] });
  expect(hits, 'mock /api/book phải được dùng').toBeGreaterThan(0);
});

test('server lỗi 500 / server error', async ({ page }) => {
  let hits = 0;
  await page.route(isBookApi, (route) => {
    if (route.request().method() !== 'GET') return route.fallback();
    hits++;
    return route.fulfill({ status: 500, json: { message: 'mocked 500' } });
  });

  const res = page.waitForResponse((r) => isBookApi(new URL(r.url())));
  await page.goto('/book-management');

  expect((await res).status()).toBe(500);
  expect(hits).toBeGreaterThan(0);
  await expect(page.locator('body')).not.toBeEmpty();
});
```

**Giải thích / Explanation**:
- **Thứ tự route (LIFO)**: route `/api/book` đăng ký trong test (sau) → chạy trước. Với request không phải `/api/book`, nó không khớp → xuống route `'**/*'`.
- Route `'**/*'` dùng `fallback()` cho loại không bị chặn → nếu không còn handler nào, request đi mạng bình thường.
- `hits` chứng minh mock **thật sự** được dùng — chống trường hợp matcher sai mà test vẫn xanh.
- Method khác GET → `fallback()` → không chặn thao tác tạo/sửa/xoá.
- Nếu `/book-management` cần đăng nhập và SPA chuyển hướng về `/sign-in` **trước** khi gọi `/api/book`, hãy nạp `storageState` của user đã login (xem Bài 5).

---

### Đáp án Bài 4 — Middle+

```ts
import { test, expect, type Route } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

test('sửa header & dữ liệu thật, sau đó gỡ mock / patch then unroute', async ({ page }) => {
  const runId = `pw-${Date.now()}`;

  // (A) Thêm header cho mọi API — đăng ký trước
  const sent: { path: string; header: string }[] = [];
  await page.route('**/api/**', (route) => {
    const headers = { ...route.request().headers(), 'x-test-run-id': runId };
    sent.push({ path: new URL(route.request().url()).pathname, header: headers['x-test-run-id'] });
    return route.continue({ headers });
  });

  // (B) Sửa tên sách — đăng ký sau → chạy trước cho /api/book
  const isBookApi = (url: URL) => url.pathname === '/api/book';
  const patchBooks = async (route: Route) => {
    if (route.request().method() !== 'GET') return route.fallback();
    const response = await route.fetch({
      headers: { ...route.request().headers(), 'x-test-run-id': runId },   // giữ header ở request thật
    });
    const json = await response.json();
    json.list = json.list.map((b: Record<string, unknown>) => ({ ...b, name: `[PATCHED] ${String(b.name)}` }));
    await route.fulfill({ response, json });
  };
  await page.route(isBookApi, patchBooks);

  // 1) Header được gửi — đối chiếu nhật ký do handler (A) ghi lại
  await page.goto('/book-management');
  await expect.poll(() => sent.length).toBeGreaterThan(0);
  expect(sent.every((s) => s.header === runId)).toBe(true);

  // 2) UI hiển thị dữ liệu đã sửa
  const patched = page.getByText(/^\[PATCHED\]/);
  await expect(patched.first()).toBeVisible();

  // 3) Gỡ mock và tải lại
  await page.unroute(isBookApi, patchBooks);
  const realBooks = page.waitForResponse((r) => isBookApi(new URL(r.url())));
  await page.reload();
  await realBooks;
  await expect(patched).toHaveCount(0);
});
```

**Giải thích / Explanation**:
- Handler (A) dùng `continue` với header mới; header gốc được giữ bằng spread.
- Handler (B) `fulfill` nên request **không** đi qua (A); vì vậy tự gắn header trong `route.fetch({ headers })` để request thật tới server vẫn mang `x-test-run-id`.
- Sự kiện `request` / `waitForRequest` phát ra **trước** khi route xử lý, nên `headerValue()` trên đó chỉ thấy header **gốc** của trang. Vì vậy ta ghi nhật ký `sent` ngay trong handler (A) — đó là header thật sự được truyền cho `continue`. (Kiểm tra phía server log là cách chắc nhất nhưng ngoài phạm vi bài.)
- `patchBooks` và `isBookApi` là **biến** → `unroute` gỡ đúng handler.
- Sau `reload`, chờ response thật rồi assert `toHaveCount(0)` (web-first, tự retry).

---

### Đáp án Bài 5 — Senior

**Cấu trúc thư mục / Structure**

```
api/book-api.client.ts
pages/category-management.page.ts
pages/sign-in.page.ts
fixtures/book.fixtures.ts
tests/category.hybrid.spec.ts
```

```ts
// api/book-api.client.ts
import { type APIRequestContext, expect } from '@playwright/test';

export type Credentials = { email: string; password: string };

export class BookApiClient {
  readonly request: APIRequestContext;
  private token = '';

  constructor(request: APIRequestContext) {
    this.request = request;
  }

  private get auth() {
    return { Authorization: `Bearer ${this.token}` };
  }

  async register(user: Credentials & { name: string }) {
    const res = await this.request.post('/api/register', { data: user });
    expect(res.status(), `register: ${await res.text()}`).toBe(201);
  }

  async login({ email, password }: Credentials) {
    const res = await this.request.post('/api/login', { data: { email, password } });
    expect(res.status(), `login: ${await res.text()}`).toBe(200);
    this.token = (await res.json()).accessToken;   // response: { msg, accessToken, exp }
    expect(this.token, 'login phải trả token').toBeTruthy();
  }

  async createCategory(name: string) {
    const res = await this.request.post('/api/category-book', { data: { name }, headers: this.auth });
    expect(res.ok(), `createCategory: ${res.status()} ${await res.text()}`).toBe(true);
  }

  async deleteCategory(name: string) {
    const res = await this.request.delete(`/api/category-book/${encodeURIComponent(name)}`, { headers: this.auth });
    expect(res.ok(), `deleteCategory: ${res.status()} ${await res.text()}`).toBe(true);
  }
}
```

```ts
// pages/sign-in.page.ts
import { type Page, expect } from '@playwright/test';
import type { Credentials } from '../api/book-api.client';

export class SignInPage {
  readonly page: Page;
  constructor(page: Page) {
    this.page = page;
  }

  async login({ email, password }: Credentials) {
    // ⚠️ Label/nút minh hoạ — xác nhận bằng `codegen` trên /sign-in
    await this.page.goto('/sign-in');
    await this.page.getByLabel(/email/i).fill(email);
    await this.page.getByLabel(/password|mật khẩu/i).fill(password);
    await this.page.getByRole('button', { name: /sign in|login|đăng nhập/i }).click();
    await expect(this.page).not.toHaveURL(/sign-in/);
  }
}
```

```ts
// pages/category-management.page.ts
import type { Page, Response } from '@playwright/test';

export class CategoryManagementPage {
  readonly page: Page;
  constructor(page: Page) {
    this.page = page;
  }

  async goto(): Promise<Response> {
    const loaded = this.page.waitForResponse(
      (r) => new URL(r.url()).pathname === '/api/category-book' && r.request().method() === 'GET',
    );
    await this.page.goto('/category-management');
    return loaded;
  }

  category(name: string) {
    return this.page.getByText(name, { exact: true });
  }
}
```

```ts
// fixtures/book.fixtures.ts
import { test as base, expect } from '@playwright/test';
import { BookApiClient, type Credentials } from '../api/book-api.client';
import { CategoryManagementPage } from '../pages/category-management.page';
import { SignInPage } from '../pages/sign-in.page';

type Fixtures = {
  creds: Credentials;
  api: BookApiClient;
  tempCategory: string;
  signInPage: SignInPage;
  categoryPage: CategoryManagementPage;
  networkHealth: void;
};

export const test = base.extend<Fixtures>({
  baseURL: 'https://book.anhtester.com',

  creds: async ({}, use) => {
    const stamp = `${Date.now()}${Math.floor(Math.random() * 1000)}`;
    await use({ email: `pw.${stamp}@example.com`, password: `Pw-${stamp}` });
  },

  api: async ({ request, creds }, use) => {
    const api = new BookApiClient(request);
    await api.register({ name: 'PW Senior', ...creds });
    await api.login(creds);
    await use(api);
  },

  tempCategory: async ({ api }, use) => {
    const name = `PW-${Date.now()}`;          // 16 ký tự ≤ 24, không "/"
    await api.createCategory(name);
    await use(name);
    await api.deleteCategory(name);          // teardown luôn chạy
  },

  signInPage: async ({ page }, use) => use(new SignInPage(page)),
  categoryPage: async ({ page }, use) => use(new CategoryManagementPage(page)),

  networkHealth: [
    async ({ page }, use, testInfo) => {
      const errors: { url: string; status?: number; failure?: string }[] = [];
      const isApi = (u: string) => new URL(u).pathname.startsWith('/api/');

      page.on('response', (res) => {
        if (isApi(res.url()) && res.status() >= 500) errors.push({ url: res.url(), status: res.status() });
      });
      page.on('requestfailed', (req) => {
        if (isApi(req.url())) errors.push({ url: req.url(), failure: req.failure()?.errorText });
      });

      await use();

      if (errors.length) {
        await testInfo.attach('network-errors', {
          body: JSON.stringify(errors, null, 2),
          contentType: 'application/json',
        });
      }
      expect(errors, 'Không được có lỗi API nền / no background API errors').toEqual([]);
    },
    { auto: true },
  ],
});
export { expect };
```

```ts
// tests/category.hybrid.spec.ts
import { test, expect } from '../fixtures/book.fixtures';

test('category tạo bằng API hiển thị trên /category-management', async ({
  creds, tempCategory, signInPage, categoryPage,
}) => {
  await signInPage.login(creds);

  const res = await categoryPage.goto();
  expect(res.ok()).toBe(true);
  expect(await res.text(), 'API trả về có category mới').toContain(tempCategory);

  await expect(categoryPage.category(tempCategory)).toBeVisible();
});
```

**Giải thích / Explanation**:
- **Phụ thuộc fixture**: `tempCategory` cần `api` → `api` cần `creds` + `request`. Playwright tự dựng theo đúng thứ tự và teardown theo thứ tự ngược lại (xoá category trước khi kết thúc).
- `creds` dùng chung cho `api` (đăng ký) và `signInPage` (đăng nhập UI) — cùng một user.
- `networkHealth` là **auto fixture**: chạy cho mọi test mà không cần khai báo; phần sau `use()` là "hậu kiểm" — fail test nếu có lỗi 5xx/requestfailed, đồng thời đính kèm JSON vào HTML report.
- Lưu ý: `/api/me` trả `401` trước khi đăng nhập là bình thường → ta chỉ coi `>= 500` là lỗi.
- Assert 2 tầng: `res.text()` (dữ liệu server) và `toBeVisible()` (UI). Khi fail, biết ngay lớp nào sai.
- Test không chứa URL API hay selector → đổi giao diện chỉ sửa POM; đổi endpoint chỉ sửa client.
- Nếu trang có phân trang và category mới không ở trang đầu, bổ sung `CategoryManagementPage.search(name)` (selector ô tìm kiếm xác nhận bằng codegen).
- Nếu user tự đăng ký không có quyền tạo category, thay fixture `api` để login bằng `process.env.BOOK_ADMIN_EMAIL` / `process.env.BOOK_ADMIN_PASSWORD`, và đăng nhập UI bằng tài khoản đó.
