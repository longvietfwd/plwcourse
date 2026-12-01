# 6. Kiểm tra kiến thức / Knowledge check — Bài 12 (Phần B): Network Interception & API + UI

> Quay lại bài giảng / Back to lesson: [README.md](./README.md) · Bài tập / Practice: [bai-tap.md](./bai-tap.md)

## Phần 1 — Câu hỏi phỏng vấn / Interview questions

### Q1 (Junior) — Network interception là gì? Khác API testing thế nào? / What is network interception vs API testing?

**Trả lời / Answer**:
- **Network interception** là khả năng của test đứng giữa trình duyệt và server để **quan sát, chặn, sửa, giả lập** các request do **trang web** tạo ra. Trong Playwright: `page.on('request'|'response')`, `page.waitForResponse()`, `page.route()`.
- **API testing** là test **tự gọi** API (fixture `request`), không có trình duyệt, không có UI.
- Nói ngắn: API testing kiểm tra *server*; interception kiểm soát *cuộc nói chuyện giữa UI và server* để kiểm tra *UI*.
- *Interception controls what the page sends/receives; API testing calls the server directly without a browser.*

### Q2 (Junior) — Vì sao phải tạo `waitForResponse` **trước** hành động? / Why create the waiter before the action?

**Trả lời / Answer**: Vì đây là **race condition**. `waitForResponse` chỉ bắt các response xảy ra **sau** khi nó được gọi. Nếu `await page.click()` xong mới gọi `waitForResponse`, response có thể đã về → waiter chờ mãi đến timeout.

```ts
const resPromise = page.waitForResponse((r) => new URL(r.url()).pathname === '/api/category-book');
await page.goto('/');          // hành động / action
const res = await resPromise;  // giờ mới await / now await
```

Hoặc `const [res] = await Promise.all([page.waitForResponse(...), page.goto('/')])`.

### Q3 (Junior) — `requestfailed` có bắt được lỗi 500 không? / Does 'requestfailed' fire on HTTP 500?

**Trả lời / Answer**: **Không**. 404/500 vẫn là response hợp lệ (có status) → phát sự kiện `response` và `requestfinished`. `requestfailed` chỉ phát khi **không có response**: mất mạng, DNS, bị `route.abort()`, bị chặn CORS, timeout... Muốn bắt lỗi HTTP: `page.on('response', r => r.status() >= 500 && ...)`.

### Q4 (Junior+) — Khác nhau giữa `route.fulfill`, `route.continue`, `route.abort`, `route.fallback`, `route.fetch`?

**Trả lời / Answer**:

| API | Gọi server thật? | Kết thúc route? | Dùng khi |
|---|---|---|---|
| `fulfill` | Không | Có | Trả response giả (stub/mock) |
| `continue` | Có | Có | Cho đi tiếp, có thể sửa `url/method/headers/postData` — bỏ qua các handler khác |
| `abort` | Không | Có | Giả lỗi mạng, chặn ảnh/analytics |
| `fallback` | Tuỳ (handler kế tiếp quyết) | Có (chuyển tiếp) | Nhường handler đăng ký trước đó; handler "lịch sự" trong fixture |
| `fetch` | Có | **Không** | Lấy response thật để sửa rồi `fulfill({ response, json })` |

Quy tắc: mỗi route kết thúc **đúng một lần** — gọi 2 lần sẽ lỗi "Route is already handled", quên gọi thì request treo.

### Q5 (Middle) — Vì sao `page.route('**/api/book', ...)` không bắt được `/api/book?limit=1`? / Why doesn't the glob match?

**Trả lời / Answer**: Glob phải khớp **toàn bộ** URL, bao gồm query string. `'**/api/book'` kết thúc tại `book`, còn URL thật có `?limit=1`. Ngoài ra từ Playwright 1.52, `?` và `[]` trong glob không còn là ký tự đại diện. Cách sửa:
- `'**/api/book*'` (dấu `*` khớp `?limit=1` vì không chứa `/`),
- regex `/\/api\/book(\?|$)/`,
- predicate `(url) => url.pathname === '/api/book'` — rõ ràng nhất.

Cẩn thận `url.includes('/api/book')` cũng khớp `/api/promotion-book` và `/api/category-book`!

### Q6 (Middle) — Thứ tự chạy khi nhiều route cùng khớp? `page.route` vs `context.route`?

**Trả lời / Answer**:
- Các route khớp cùng URL chạy theo thứ tự **ngược với thứ tự đăng ký** (đăng ký sau chạy trước — LIFO). `route.fallback()` chuyển cho route đăng ký trước đó; nếu không còn → đi mạng.
- `page.route` chạy **trước** `context.route`.
- `context.route` áp dụng mọi page trong context (kể cả popup mở sau); `page.route` chỉ 1 tab.
- Ứng dụng: fixture chung đăng ký route "rộng" (chặn ảnh, gắn header) với `fallback()`; test đăng ký route "hẹp" (mock 1 API) sau → được ưu tiên.

### Q7 (Middle) — Mock bằng tay, `route.fetch` + patch, và HAR: chọn cái nào? / Hand mock vs patch vs HAR?

**Trả lời / Answer**:

| Cách | Ưu | Nhược | Khi dùng |
|---|---|---|---|
| Mock tay (`fulfill({ json })`) | Toàn quyền, không cần server | Dễ lệch schema (mock drift) | Edge case: rỗng, 500, 401 |
| `route.fetch` + patch | Dữ liệu thật, chỉ sửa 1 trường | Vẫn phụ thuộc server | Ép giá 0, tên dài, ký tự đặc biệt |
| `routeFromHAR` | Dữ liệu thật & cố định, chạy offline | File HAR cần cập nhật, có thể chứa dữ liệu nhạy cảm | Snapshot/visual test, demo không ổn định |

### Q8 (Middle+) — `page.request` khác fixture `request` thế nào? Khi nào dùng cái nào?

**Trả lời / Answer**:
- Fixture `request` là `APIRequestContext` **độc lập** — không chia sẻ cookie với trình duyệt.
- `page.request` (= `page.context().request`) **chia sẻ cookie** với context: login bằng UI xong gọi API là đã có phiên; cookie API trả về cũng cập nhật vào trình duyệt.
- App dùng **Bearer token** (Book): dùng `request` + header `Authorization`. App dùng **cookie session** (CRM Perfex): dùng `page.request` hoặc `storageState`.

### Q9 (Senior) — Hybrid test (API + UI) nên thiết kế thế nào? / How to design hybrid tests?

**Trả lời / Answer**:
1. **Arrange bằng API** (tạo user, category...) — nhanh, ổn định; luôn kiểm tra status ngay (`expect(res.ok(), await res.text())`).
2. **Act + Assert bằng UI** chỉ cho hành vi cần kiểm tra; có thể thêm assert tầng network (`waitForResponse`) để khoanh vùng lỗi.
3. **Cleanup bằng API** trong teardown của fixture (luôn chạy kể cả fail).
4. Dữ liệu **duy nhất** (`Date.now()`/faker), chỉ xoá đúng thứ mình tạo.
5. Phân lớp: `ApiClient` (HTTP) — `Page Object` (UI) — `fixtures` (nối) — test chỉ chứa ý định.
6. Phiên đăng nhập 1 lần qua `setup` project + `storageState`.

### Q10 (Senior) — Làm sao tránh "xanh giả" khi mock? / How to avoid false greens with mocks?

**Trả lời / Answer**:
- **Đếm hit**: `let hits = 0` trong handler, assert `hits > 0` — chống matcher sai.
- **Mock đúng schema**: lấy từ Swagger/HAR, hoặc dùng `route.fetch` + patch thay mock tay; có thể validate mock bằng JSON schema.
- **Contract test** ở tầng API (Phần A) chạy song song để bắt khi backend đổi.
- **Kim tự tháp**: phần lớn test edge-case dùng mock, nhưng luôn giữ một nhóm E2E "thật" không mock.
- Chỉ mock **đúng method** (`GET`), `fallback()` phần còn lại.
- Chặn Service Worker (`serviceWorkers: 'block'`) nếu app có SW, để chắc request đi qua route.

---

## Phần 2 — Tình huống thực tế / Real scenarios

### Tình huống 1 — Test flaky vì dữ liệu dashboard tải chậm / Flaky dashboard test

**Bối cảnh / Context**: Test kiểm tra con số thống kê trên dashboard Book thỉnh thoảng fail. Code hiện tại:

```ts
// ❌
await page.goto('https://book.anhtester.com/');
await page.waitForTimeout(2000);
const text = await page.locator('.stat-number').first().textContent();
expect(Number(text)).toBeGreaterThan(0);
```

**Giải quyết từng bước / Step by step**:
1. **Chẩn đoán**: Mở trace (`trace: 'on-first-retry'`) → tab Network: `/api/book?limit=1` đôi khi mất > 2s. `waitForTimeout` là "đoán", `textContent()` không tự retry.
2. **Đồng bộ theo network**: chờ đúng response trước khi đọc UI.
3. **Assert web-first**: dùng `expect(locator).toHaveText(...)` tự retry thay cho `textContent()`.
4. **Đối chiếu dữ liệu**: lấy con số kỳ vọng từ chính response (không hard-code).

```ts
// ✅
const bookRes = page.waitForResponse((r) => new URL(r.url()).pathname === '/api/book');
await page.goto('https://book.anhtester.com/');
const body = await (await bookRes).json();
expect(Array.isArray(body.list)).toBe(true);
// Ví dụ nếu response có trường tổng (xác nhận tên trường trong /swagger, ví dụ `total`):
// await expect(page.getByText(String(body.total))).toBeVisible();
```

5. **Đưa vào POM**: `BookDashboardPage.open()` trả về các response (xem README mục 2.3) để mọi test dùng chung.

---

### Tình huống 2 — Cần kiểm tra UI khi backend lỗi, nhưng không thể làm hỏng server / Test error UI without breaking the server

**Bối cảnh / Context**: PO yêu cầu: "Khi API danh sách sách lỗi, trang `/book-management` phải hiển thị thông báo lỗi thân thiện và không trắng màn hình; khi mạng mất thì cũng vậy." Server demo dùng chung, không thể tắt.

**Giải quyết từng bước / Step by step**:
1. Liệt kê kịch bản: `500`, `503` rồi retry thành công, mất mạng (`abort`), token hết hạn (`401`).
2. Dùng `route.fulfill` với status tương ứng, `route.abort('internetdisconnected')` cho mất mạng, `{ times: 1 }` cho kịch bản "lỗi rồi hồi phục".
3. Viết data-driven test để tránh lặp code.
4. Assert thông báo lỗi bằng locator thân thiện (`getByRole('alert')` hoặc text thực tế xác nhận bằng codegen).

```ts
import { test, expect, type Route } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

const isBookApi = (url: URL) => url.pathname === '/api/book';

const scenarios: { name: string; handle: (route: Route) => Promise<void> }[] = [
  { name: '500', handle: (r) => r.fulfill({ status: 500, json: { message: 'mocked' } }) },
  { name: '401', handle: (r) => r.fulfill({ status: 401, json: { message: 'Unauthorized' } }) },
  { name: 'offline', handle: (r) => r.abort('internetdisconnected') },
];

for (const s of scenarios) {
  test(`book-management chịu lỗi: ${s.name} / resilient to ${s.name}`, async ({ page }) => {
    let hits = 0;
    await page.route(isBookApi, (route) => {
      if (route.request().method() !== 'GET') return route.fallback();
      hits++;
      return s.handle(route);
    });

    await page.goto('/book-management');
    await expect.poll(() => hits).toBeGreaterThan(0);
    await expect(page.locator('body')).not.toBeEmpty();
    // Dự án thật: assert thông báo cụ thể, ví dụ:
    // await expect(page.getByRole('alert')).toBeVisible();
  });
}

test('lỗi 503 một lần rồi hồi phục / fail once then recover', async ({ page }) => {
  await page.route(isBookApi, (route) => route.fulfill({ status: 503 }), { times: 1 });
  const first = page.waitForResponse((r) => isBookApi(new URL(r.url())));
  await page.goto('/book-management');
  expect((await first).status()).toBe(503);

  const second = page.waitForResponse((r) => isBookApi(new URL(r.url())));
  await page.reload();
  expect((await second).status()).toBe(200);
});
```

5. Kết quả: kiểm tra đủ kịch bản lỗi mà server thật không bị ảnh hưởng; mỗi kịch bản 1 test riêng trong report.

---

### Tình huống 3 — Test "category hiển thị trên UI" chậm và để lại rác / Slow test leaving garbage data

**Bối cảnh / Context**: Một test cũ làm toàn bộ bằng UI: đăng ký tài khoản (8 bước), đăng nhập, vào `/category-management`, bấm thêm category tên cố định `"Test"`, kiểm tra hiển thị. Test mất ~40s, lần chạy thứ 2 fail vì trùng tên, demo đầy category `"Test"`.

**Giải quyết từng bước / Step by step**:
1. **Xác định trọng tâm**: điều cần kiểm tra là "category có trong hệ thống thì UI hiển thị" → đăng ký & tạo category **không** phải trọng tâm → chuyển sang API.
2. **Dữ liệu duy nhất**: `PW-${Date.now()}` (≤ 24 ký tự, không `/`).
3. **Cleanup bảo đảm**: teardown trong fixture.
4. **Assert 2 tầng**: response `/api/category-book` chứa tên + UI hiển thị.
5. **Dọn rác cũ** (một lần, thủ công/được phê duyệt): chỉ xoá các category đúng tên do test cũ tạo — không xoá theo pattern rộng trên demo dùng chung.

```ts
import { test as base, expect } from '@playwright/test';

const test = base.extend<{ token: string; categoryName: string }>({
  baseURL: 'https://book.anhtester.com',

  token: async ({ request }, use) => {
    const stamp = Date.now();
    const creds = { email: `pw.${stamp}@example.com`, password: `Pw-${stamp}` };
    expect((await request.post('/api/register', { data: { name: `PW ${stamp}`, ...creds } })).status()).toBe(201);
    const login = await request.post('/api/login', { data: creds });
    expect(login.status()).toBe(200);
    await use((await login.json()).accessToken);   // response: { msg, accessToken, exp }
  },

  categoryName: async ({ request, token }, use) => {
    const name = `PW-${Date.now()}`;
    const headers = { Authorization: `Bearer ${token}` };
    const created = await request.post('/api/category-book', { data: { name }, headers });
    expect(created.ok(), await created.text()).toBe(true);
    await use(name);
    const deleted = await request.delete(`/api/category-book/${encodeURIComponent(name)}`, { headers });
    expect(deleted.ok(), await deleted.text()).toBe(true);
  },
});

test('category tạo bằng API hiển thị trên UI', async ({ page, categoryName }) => {
  // Nếu /category-management yêu cầu đăng nhập: dùng storageState hoặc SignInPage (xem bai-tap.md Bài 5)
  const res = page.waitForResponse((r) => new URL(r.url()).pathname === '/api/category-book');
  await page.goto('/category-management');
  expect(await (await res).text()).toContain(categoryName);
  await expect(page.getByText(categoryName, { exact: true })).toBeVisible();
});
```

6. **Kết quả**: thời gian từ ~40s xuống vài giây; chạy song song/ lặp lại không xung đột; demo sạch.

---

### Tình huống 4 (bonus) — Suite CRM chậm do tài nguyên nặng / Slow CRM suite

**Bối cảnh**: Suite CRM `https://crm.anhtester.com` chạy 20 phút; trace cho thấy nhiều ảnh, font, script analytics.

**Giải quyết**:
1. Đo: tab Network trong trace → liệt kê domain/loại tài nguyên không cần cho test chức năng.
2. Thêm auto fixture `context.route('**/*', ...)` chặn `image`/`font`/`media` và domain analytics, dùng `fallback()` cho phần còn lại (README mục 1.3).
3. Login 1 lần trong `setup` project với `process.env.CRM_USER` / `process.env.CRM_PASSWORD`, lưu `storageState`.
4. **Không** chặn tài nguyên trong các test visual/screenshot (sẽ sai hình) — tách project riêng.
5. So sánh thời gian trước/sau trong report để chứng minh hiệu quả.
