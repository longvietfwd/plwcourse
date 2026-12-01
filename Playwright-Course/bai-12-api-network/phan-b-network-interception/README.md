# Bài 12 (Phần B) — Network Interception và kết hợp API với UI / Network interception & combining API with UI

> 🎯 **Mục tiêu / Goal**: Sau bài này bạn sẽ biết "nghe lén" (theo dõi) mọi request mà trang web gửi đi, "đóng giả" server để trả về dữ liệu mình muốn, chặn/sửa request, và kết hợp gọi API trực tiếp với thao tác UI để viết test nhanh — ổn định — dễ bảo trì.
> *After this lesson you can observe network traffic, fake server responses, block/modify requests, and combine direct API calls with UI steps.*
>
> 📌 Yêu cầu trước / Prerequisites: [Phần A — API Testing](../phan-a-api-testing/README.md) (fixture `request`, HTTP method, status code, Bearer token).

## Mục lục / Table of contents

- [0. Bức tranh tổng thể / The big picture](#0-bức-tranh-tổng-thể--the-big-picture)
- [1. Network Interception là gì / What is network interception](#1-network-interception-là-gì--what-is-network-interception)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Cú pháp và cách sử dụng / Syntax & usage](#12-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#13-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [1.4 Best Practices](#14-best-practices)
- [2. Theo dõi request và response / Monitoring requests & responses](#2-theo-dõi-request-và-response--monitoring-requests--responses)
  - [2.1 Kiến thức nền tảng / Foundations](#21-kiến-thức-nền-tảng--foundations)
  - [2.2 Cú pháp và cách sử dụng / Syntax & usage](#22-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#23-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [2.4 Best Practices](#24-best-practices)
- [3. Giả lập response với route.fulfill / Mocking responses](#3-giả-lập-response-với-routefulfill--mocking-responses)
  - [3.1 Kiến thức nền tảng / Foundations](#31-kiến-thức-nền-tảng--foundations)
  - [3.2 Cú pháp và cách sử dụng / Syntax & usage](#32-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#33-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [3.4 Best Practices](#34-best-practices)
- [4. Kết hợp API với UI / Combining API with UI](#4-kết-hợp-api-với-ui--combining-api-with-ui)
  - [4.1 Kiến thức nền tảng / Foundations](#41-kiến-thức-nền-tảng--foundations)
  - [4.2 Cú pháp và cách sử dụng / Syntax & usage](#42-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#43-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [4.4 Best Practices](#44-best-practices)
- [Tổng kết & Cheat sheet / Summary & cheat sheet](#tổng-kết--cheat-sheet--summary--cheat-sheet)
- [Bài tập & Phỏng vấn / Practice & interview](#bài-tập--phỏng-vấn--practice--interview)

---

## 0. Bức tranh tổng thể / The big picture

Khi bạn mở `https://book.anhtester.com/`, trình duyệt **không** chỉ tải một file HTML. Ứng dụng React (SPA — Single Page Application) sẽ gửi hàng loạt request "ngầm" (XHR/fetch) tới server để lấy dữ liệu. Ví dụ trang dashboard của Book gọi:

| Request | Mục đích (đoán theo tên) / Purpose |
|---|---|
| `GET /api/book?limit=1` | Lấy 1 cuốn sách — thường để biết **tổng số** sách / get total books |
| `GET /api/user?limit=1` | Tổng số user / total users |
| `GET /api/promotion-book?limit=1` | Tổng số khuyến mãi / total promotions |
| `GET /api/category-book` | Danh sách thể loại / categories |
| `GET /api/me` | Thông tin người đang đăng nhập / current user (chưa login thường trả `401`) |

```
 Trình duyệt (Browser)                         Server book.anhtester.com
 ┌───────────────────┐   GET /api/book?limit=1   ┌──────────────────┐
 │  React UI         │ ────────────────────────▶ │  REST API        │
 │                   │ ◀──────────────────────── │                  │
 └───────────────────┘   200 {"list":[...],...}  └──────────────────┘
            ▲
            │  Playwright đứng ở GIỮA và có thể: nhìn 👀 / chặn ✋ / sửa ✏️ / giả mạo 🎭
            │  Playwright sits IN THE MIDDLE: observe / block / modify / fake
```

Bài này có 4 phần, đi từ "nhìn" tới "điều khiển":

1. **Network Interception là gì** — khái niệm.
2. **Theo dõi** (observe) — `page.on('request' | 'response')`, `page.waitForResponse()`.
3. **Giả lập / điều khiển** (control) — `page.route()` + `route.fulfill / continue / abort / fetch / fallback`, `routeFromHAR`, `unroute`.
4. **Kết hợp API + UI** (hybrid) — chuẩn bị dữ liệu bằng API, kiểm tra bằng UI, dọn dẹp bằng API.

> ℹ️ Tất cả ví dụ dùng TypeScript với `@playwright/test` (v1.5x). Ở đầu mỗi file test về Book, ta khai báo `test.use({ baseURL: 'https://book.anhtester.com' })` để có thể viết `page.goto('/')` và `request.get('/api/book')`.

---

## 1. Network Interception là gì / What is network interception

### 1.1 Kiến thức nền tảng / Foundations

#### 1.1.1 Định nghĩa / Definition

**Network Interception (chặn bắt mạng)** là kỹ thuật cho phép test **đứng giữa** trình duyệt và server để **quan sát, chặn, sửa đổi hoặc giả lập** các request/response HTTP mà trang web tạo ra.
*Network interception is the ability of a test to sit between the browser and the server and observe, block, modify or fake HTTP requests and responses.*

#### 1.1.2 Ví dụ đời thường / Daily-life analogy

Hãy tưởng tượng bạn (trình duyệt) gửi thư cho công ty (server) qua **bưu điện** (mạng). Playwright giống một **nhân viên bưu điện có quyền đặc biệt**:

| Hành động của nhân viên bưu điện | Tương ứng trong Playwright |
|---|---|
| Ghi sổ mọi lá thư đi qua (không mở) | `page.on('request')`, `page.on('response')` — **theo dõi / observe** |
| Đứng chờ đến khi nhận được thư trả lời từ công ty X | `page.waitForResponse()` — **chờ / wait** |
| Đóng thêm con dấu lên phong bì rồi gửi tiếp | `route.continue({ headers })` — **sửa rồi cho đi / modify & pass** |
| Xé thư, không gửi | `route.abort()` — **chặn / block** |
| Tự viết thư trả lời giả, không cần hỏi công ty | `route.fulfill()` — **giả lập / mock** |
| Gửi thật, mở thư trả lời ra sửa vài chữ rồi mới đưa cho bạn | `route.fetch()` + `route.fulfill({ response, json })` — **sửa response thật / patch real response** |
| Dùng tập thư mẫu đã lưu trước đó để trả lời | `page.routeFromHAR()` — **phát lại / replay** |

#### 1.1.3 Tại sao cần? Giải quyết vấn đề gì trong Automation Testing? / Why do we need it?

| Vấn đề thường gặp / Problem | Network Interception giải quyết thế nào / How it helps |
|---|---|
| Test dùng `waitForTimeout(3000)` chờ dữ liệu → chậm và flaky | Chờ **đúng** response bằng `waitForResponse` → nhanh, ổn định |
| Muốn test giao diện khi server lỗi 500, nhưng server thật không lỗi | `route.fulfill({ status: 500 })` giả lập lỗi |
| Muốn test "danh sách rỗng", "10.000 bản ghi", "tên sách dài 300 ký tự" | Mock dữ liệu theo ý muốn |
| Backend chưa làm xong API nhưng Frontend cần test | Mock API trước (contract-first) |
| Trang tải ảnh, font, analytics làm test chậm | `route.abort()` chặn tài nguyên không cần |
| Cần biết UI có gửi đúng tham số (`limit=1`, `search=...`) không | Theo dõi request và assert URL/body |
| Dữ liệu trên demo công cộng thay đổi liên tục → assert khó | Mock / HAR để dữ liệu cố định (deterministic) |

#### 1.1.4 Phân biệt với khái niệm dễ nhầm / Don't confuse with

| Khái niệm / Concept | Là gì / What | Có đi qua trình duyệt? | Ví dụ |
|---|---|---|---|
| **Network monitoring** (theo dõi) | Chỉ quan sát, không thay đổi gì | Có | `page.on('response')` |
| **Network interception / routing** (chặn bắt) | Đứng giữa, có quyền sửa/chặn/giả | Có | `page.route()` |
| **Mocking** (giả lập) | Một *kiểu* interception: trả response giả, **không** gọi server | Có, nhưng server không nhận | `route.fulfill()` |
| **API testing** (Phần A) | Test gọi thẳng API, **không có** trình duyệt/UI | **Không** | `request.get('/api/book')` |
| **Proxy (Charles/Fiddler)** | Công cụ ngoài, chặn ở tầng hệ điều hành/mạng | Có | Không cần trong Playwright |
| **DevTools Network tab** | Bạn *nhìn bằng mắt* khi debug thủ công | Có | F12 → Network |

> 🧠 Ghi nhớ: **API testing** = *test tự gọi server*. **Network interception** = *test can thiệp vào những gì trang web tự gọi*.
> *API testing = the test calls the server. Interception = the test controls what the page calls.*

#### 1.1.5 `page.route` vs `context.route` / Page vs context scope

| | `page.route()` | `browserContext.route()` |
|---|---|---|
| Phạm vi / Scope | Chỉ 1 tab | Mọi tab trong context (kể cả popup mở sau) |
| Ưu tiên / Priority | Page route chạy **trước** context route | Chạy sau |
| Khi dùng / When | Hầu hết trường hợp | App mở tab mới (popup), hoặc set chung cho cả suite qua fixture |

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

#### 1.2.1 Bản đồ API / API map

| Nhóm / Group | API | Ý nghĩa ngắn / Short meaning |
|---|---|---|
| Theo dõi | `page.on('request', fn)` | Mỗi request được gửi đi |
| | `page.on('response', fn)` | Mỗi response nhận về (đã có status + headers) |
| | `page.on('requestfinished', fn)` | Response body đã tải xong |
| | `page.on('requestfailed', fn)` | Request lỗi mạng (bị abort, DNS, timeout...) |
| Chờ | `page.waitForRequest(urlOrPredicate)` | Chờ 1 request khớp điều kiện |
| | `page.waitForResponse(urlOrPredicate)` | Chờ 1 response khớp điều kiện |
| Điều khiển | `page.route(url, handler, { times? })` | Đăng ký "trạm chặn" |
| | `route.fulfill({...})` | Trả response giả |
| | `route.continue({...})` | Cho đi tiếp (có thể sửa url/method/headers/postData) |
| | `route.abort(errorCode?)` | Chặn, giả lỗi mạng |
| | `route.fetch({...})` | Gửi request thật, lấy response về để sửa |
| | `route.fallback({...})` | Nhường cho handler đăng ký trước đó |
| | `page.unroute(url, handler?)`, `page.unrouteAll()` | Gỡ trạm chặn |
| | `page.routeFromHAR(file, {...})` | Trả response từ file HAR đã ghi |

#### 1.2.2 Ba cách viết "URL matcher" / Three ways to match a URL

`page.route()`, `waitForResponse()`, `waitForRequest()` đều nhận tham số khớp URL theo 3 kiểu:

```ts
// 1) Glob string — đơn giản / simple
await page.route('**/api/category-book', handler);

// 2) RegExp — linh hoạt / flexible
await page.route(/\/api\/book(\?|$)/, handler);

// 3) Predicate function — chính xác nhất / most precise
await page.route((url) => url.pathname === '/api/book', handler);
```

| Dòng | Giải thích |
|---|---|
| 1 | `**` khớp mọi thứ kể cả `/` (domain, protocol). `*` khớp mọi ký tự **trừ** `/`. Khớp chính xác `.../api/category-book` (không có query). |
| 2 | Regex khớp `/api/book` theo sau là `?` hoặc hết chuỗi → **không** khớp nhầm `/api/book/123`, nhưng khớp `/api/book?limit=1`. |
| 3 | Hàm nhận đối tượng `URL` → so sánh `pathname` rõ ràng, bỏ qua query string. Đây là cách ít bất ngờ nhất. |

> ⚠️ **Bẫy glob và query string / Glob & query trap**: `'**/api/book'` **không** khớp `https://book.anhtester.com/api/book?limit=1` vì glob phải khớp **toàn bộ** URL, kể cả `?limit=1`. Từ Playwright 1.52, ký tự `?` và `[]` trong glob không còn là ký tự đại diện. Khi URL có query → dùng `'**/api/book*'`, regex, hoặc predicate.
> *A glob must match the whole URL including the query string. Prefer a predicate when query params exist.*

> ⚠️ Với `waitForResponse`/`waitForRequest`, predicate nhận **`Response`/`Request`** (không phải `URL`): `res => new URL(res.url()).pathname === '/api/book'`.

#### 1.2.3 Ví dụ 1 (đơn giản) — Lần đầu "nhìn" network / First look

```ts
import { test } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

test('in ra các API mà trang chủ Book gọi / print API calls', async ({ page }) => {
  page.on('request', (request) => {                       // (1)
    if (request.url().includes('/api/')) {                // (2)
      console.log('➡️', request.method(), request.url()); // (3)
    }
  });
  await page.goto('/');                                    // (4)
  await page.waitForLoadState('networkidle');              // (5) chỉ dùng để DEMO / demo only
});
```

| # | Giải thích / Explanation |
|---|---|
| 1 | Đăng ký listener **trước** khi điều hướng, nếu không sẽ bỏ lỡ request đầu tiên. |
| 2 | Lọc chỉ request API, bỏ qua JS/CSS/ảnh. |
| 3 | `method()` → `GET`/`POST`...; `url()` → URL đầy đủ có query. |
| 4 | Mở trang chủ (dashboard). |
| 5 | `networkidle` = không còn request nào trong 500ms. Dùng ở đây để demo in log; **không** khuyến khích trong test thật (xem 2.4). |

**Kết quả mong đợi / Expected output** (thứ tự có thể khác):

```
➡️ GET https://book.anhtester.com/api/me
➡️ GET https://book.anhtester.com/api/book?limit=1
➡️ GET https://book.anhtester.com/api/user?limit=1
➡️ GET https://book.anhtester.com/api/promotion-book?limit=1
➡️ GET https://book.anhtester.com/api/category-book
```

#### 1.2.4 Ví dụ 2 (trung bình) — Chặn ảnh để test nhanh hơn / Block images

```ts
test('chặn ảnh và font / block images & fonts', async ({ page }) => {
  await page.route('**/*', (route) => {                                   // (1)
    const type = route.request().resourceType();                          // (2)
    return ['image', 'font', 'media'].includes(type)
      ? route.abort()                                                      // (3)
      : route.continue();                                                  // (4)
  });
  page.on('requestfailed', (req) => console.log('⛔', req.resourceType(), req.url())); // (5)
  await page.goto('https://book.anhtester.com/');
});
```

| # | Giải thích |
|---|---|
| 1 | `'**/*'` khớp **mọi** request của trang. |
| 2 | `resourceType()` trả về `document`, `script`, `stylesheet`, `image`, `font`, `xhr`, `fetch`, `media`, ... |
| 3 | `abort()` → trình duyệt coi như lỗi mạng; ảnh không tải. |
| 4 | Các loại khác đi tiếp bình thường. **Mỗi route phải được xử lý đúng 1 lần** (fulfill/continue/abort/fallback), nếu quên request sẽ treo. |
| 5 | Request bị abort sẽ kích hoạt sự kiện `requestfailed`. |

**Kết quả / Result**: Trang hiển thị nhưng không có ảnh; console in `⛔ image https://...png`.

#### 1.2.5 Ví dụ 3 (nâng cao) — Mock 1 API, giữ nguyên phần còn lại / Mock one API only

```ts
import { test, expect } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

test('giả lập danh sách thể loại / fake categories', async ({ page }) => {
  await page.route((url) => url.pathname === '/api/category-book', (route) =>
    route.fulfill({ json: [{ name: 'Mocked-Category', isActive: true }] }), // shape minh hoạ / illustrative shape
  );
  const resPromise = page.waitForResponse((res) => new URL(res.url()).pathname === '/api/category-book');
  await page.goto('/');
  const res = await resPromise;
  expect(res.status()).toBe(200);
  expect(await res.json()).toEqual([{ name: 'Mocked-Category', isActive: true }]);
});
```

| Dòng | Giải thích |
|---|---|
| `page.route(predicate, ...)` | Chỉ chặn đúng `/api/category-book`; mọi API khác vẫn đi server thật. |
| `route.fulfill({ json })` | `json` tự `JSON.stringify` và set `Content-Type: application/json`, `status` mặc định `200`. |
| `waitForResponse` | Response giả **cũng** phát sự kiện `response` → ta vẫn chờ & đọc được. |

**Kết quả / Result**: Test pass, server thật không hề nhận request `/api/category-book`.

> ⚠️ Shape JSON thật của `/api/category-book` cần kiểm tra trong `/swagger` hoặc DevTools trước khi mock — mock sai shape thì UI có thể vỡ (đó là lỗi của mock, không phải của app).

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Tình huống**: Suite CRM (`https://crm.anhtester.com`) chạy chậm vì mỗi trang tải nhiều ảnh/font. Ta muốn chặn chúng cho **mọi** test — đặt logic trong **fixture** (đi cùng Page Object Model) thay vì copy vào từng test.

```ts
// fixtures/network.fixture.ts
import { test as base, expect } from '@playwright/test';
import { CrmLoginPage } from '../pages/crm-login.page';

type Fixtures = { blockHeavyAssets: void; loginPage: CrmLoginPage };

export const test = base.extend<Fixtures>({
  // auto: true → tự chạy cho mọi test, không cần khai báo / runs for every test automatically
  blockHeavyAssets: [async ({ context }, use) => {
    await context.route('**/*', (route) =>
      ['image', 'font', 'media'].includes(route.request().resourceType())
        ? route.abort()
        : route.fallback(),        // nhường cho route khác (nếu có) / let other routes handle it
    );
    await use();
  }, { auto: true }],

  loginPage: async ({ page }, use) => {
    await use(new CrmLoginPage(page));
  },
});
export { expect };
```

```ts
// pages/crm-login.page.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class CrmLoginPage {
  readonly page: Page;
  readonly email: Locator;
  readonly password: Locator;
  readonly loginButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.email = page.getByLabel('Email Address');
    this.password = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
  }

  async login(email: string, password: string) {
    await this.email.fill(email);
    await this.password.fill(password);
    await this.loginButton.click();
    await expect(this.page).toHaveTitle('Dashboard');
  }
}
```

```ts
// tests/crm-login.spec.ts
import { test } from '../fixtures/network.fixture';

test('đăng nhập CRM nhanh hơn khi chặn ảnh / faster login', async ({ loginPage }) => {
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
});
```

❌ **Code chưa tốt / Bad**

```ts
test('login', async ({ page }) => {
  await page.route('**/*', (route) => {
    if (route.request().resourceType() === 'image') route.abort();
    // quên continue() cho các request khác → trang treo! / forgot continue → page hangs
  });
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.fill('#email', 'my.account@example.com');   // hard-code credential
  await page.fill('#password', 'my-secret-pass');
  await page.click('button[type=submit]');
  await page.waitForTimeout(5000);                    // chờ mù / blind wait
});
```

✅ **Code tốt / Good**: dùng fixture ở trên.

**Vì sao / Why**:
- Handler xử lý **mọi** nhánh (abort hoặc fallback) → không treo request.
- Logic network nằm 1 chỗ (fixture) → sửa 1 lần áp dụng toàn suite.
- Locator theo label/role, credential từ `process.env`, assertion web-first `toHaveTitle` thay vì `waitForTimeout`.
- Dùng `route.fallback()` thay `route.continue()` để các route khác (đăng ký trong test) vẫn có cơ hội xử lý.

### 1.4 Best Practices

**Lỗi người mới / Beginner mistakes**

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| Đăng ký `page.route` **sau** `page.goto` → request đầu đã đi mất | Luôn `route` trước hành động gây request |
| Handler không gọi `fulfill/continue/abort/fallback` ở mọi nhánh → treo | Viết toán tử 3 ngôi hoặc `return` ở mọi nhánh |
| `'**/api/book'` mà URL có `?limit=1` → không khớp | `'**/api/book*'`, regex hoặc predicate |
| Không `await` khi gọi `route.fulfill(...)` trong handler async | `await route.fulfill(...)` hoặc `return route.fulfill(...)` |
| Mock tất cả mọi thứ → test xanh nhưng app thật hỏng | Chỉ mock phần cần kiểm soát; vẫn có test E2E thật |

**Senior chú ý gì / What seniors watch for**
- **Service Worker**: nếu app dùng Service Worker, request đi qua SW có thể không bị `page.route` bắt. Cấu hình `serviceWorkers: 'block'` trong `use` khi cần mock chắc chắn.
- **Thứ tự route**: route đăng ký **sau** được chạy **trước** (LIFO). `fallback()` chuyển sang route đăng ký trước đó.
- **Phạm vi**: `context.route` cho popup/tab mới; `page.route` cho 1 tab.
- **Không lạm dụng** `networkidle` — SPA có polling/websocket có thể không bao giờ "idle".

**Tối ưu & bảo trì / Optimization & maintainability**
- Tập trung URL matcher vào 1 file hằng số (`api-routes.ts`) để đổi endpoint chỉ sửa 1 chỗ.
- Đặt mock vào fixture hoặc lớp `MockApi` — test chỉ còn "ý định" (`await mockApi.emptyBooks()`).
- Bật trace (`trace: 'on-first-retry'`) — tab Network trong Trace Viewer cho thấy request nào bị mock.

---

## 2. Theo dõi request và response / Monitoring requests & responses

### 2.1 Kiến thức nền tảng / Foundations

#### 2.1.1 Vòng đời một request / Request lifecycle

```
page.on('request')  ──▶  page.on('response')  ──▶  page.on('requestfinished')
   (đã gửi / sent)        (có status+headers)        (body tải xong / body done)
           │
           └──────────────▶  page.on('requestfailed')  (lỗi mạng / network error, abort)
```

- **Request** — đối tượng mô tả yêu cầu: `url()`, `method()`, `headers()`, `postData()`, `postDataJSON()`, `resourceType()`, `response()`.
  *A Request object describes what the page asked for.*
- **Response** — đối tượng mô tả câu trả lời: `status()`, `ok()`, `url()`, `headers()`, `json()`, `text()`, `body()`, `request()`.
  *A Response object describes what the server answered.*

> ⚠️ HTTP `404`/`500` **không** phải `requestfailed`! Đó vẫn là response hợp lệ (có status). `requestfailed` chỉ khi **không có** response (mất mạng, bị abort, CORS bị chặn...).
> *HTTP error statuses still produce a 'response' event; 'requestfailed' means no response at all.*

#### 2.1.2 Listener vs Wait / `page.on` vs `waitForResponse`

| | `page.on('response', fn)` | `page.waitForResponse(match)` |
|---|---|---|
| Kiểu / Style | Lắng nghe **liên tục** (mọi response) | **Promise** chờ **1** response khớp |
| Dùng khi / Use | Thu thập log, đếm, kiểm tra "không có lỗi 5xx nào" | Đồng bộ test với 1 API cụ thể rồi assert |
| Có timeout? | Không | Có (mặc định = timeout của test/action) |
| Bẫy / Trap | Lỗi trong handler async có thể bị "nuốt" | Phải tạo promise **trước** hành động |

#### 2.1.3 Vì sao cần theo dõi? / Why monitor?

1. **Đồng bộ (synchronization)**: Thay vì đoán "chắc 3 giây là đủ", ta chờ đúng lúc API trả về.
2. **Kiểm tra hợp đồng giữa UI và API (UI–API contract)**: UI có gọi đúng endpoint, đúng tham số (`limit=1`), đúng method?
3. **Phát hiện lỗi ẩn**: UI vẫn hiển thị "đẹp" nhưng có 1 API trả `500` ở nền.
4. **Lấy dữ liệu động**: đọc `id` vừa tạo từ response để dùng tiếp.

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — `waitForResponse` cơ bản / Basic wait

```ts
import { test, expect } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

test('dashboard gọi /api/book?limit=1 / dashboard calls book API', async ({ page }) => {
  const bookResPromise = page.waitForResponse(                                // (1)
    (res) => new URL(res.url()).pathname === '/api/book' && res.request().method() === 'GET', // (2)
  );
  await page.goto('/');                                                       // (3)
  const bookRes = await bookResPromise;                                       // (4)

  expect(bookRes.status()).toBe(200);                                         // (5)
  expect(new URL(bookRes.url()).searchParams.get('limit')).toBe('1');         // (6)
  const body = await bookRes.json();                                          // (7)
  expect(Array.isArray(body.list)).toBe(true);                                // (8)
  console.log('Số sách trả về / books returned:', body.list.length);
});
```

| # | Giải thích |
|---|---|
| 1 | Tạo promise **trước** khi `goto` — KHÔNG `await` ngay. |
| 2 | Predicate: đúng path `/api/book` và method `GET`. `res.request()` lấy Request gốc. |
| 3 | Hành động sinh ra request. |
| 4 | Bây giờ mới `await` promise. |
| 5 | Kiểm tra status. |
| 6 | `URL.searchParams` đọc query an toàn (không cần regex). |
| 7 | `json()` parse body. |
| 8 | API Book trả `{"list":[...], ...}` → kiểm tra `list` là mảng. |

**Kết quả / Expected**: Pass; console in `Số sách trả về / books returned: 1` (vì `limit=1`, nếu DB có sách).

#### Ví dụ 2 (trung bình) — Chờ nhiều API song song / Wait for several APIs

```ts
test('dashboard gọi đủ 4 API thống kê / all stats APIs', async ({ page }) => {
  const isApi = (path: string) => (res: { url(): string }) =>             // (1)
    new URL(res.url()).pathname === path;

  const [bookRes, userRes, promoRes, categoryRes] = await Promise.all([    // (2)
    page.waitForResponse(isApi('/api/book')),
    page.waitForResponse(isApi('/api/user')),
    page.waitForResponse(isApi('/api/promotion-book')),
    page.waitForResponse(isApi('/api/category-book')),
    page.goto('/'),                                                        // (3)
  ]);

  for (const res of [bookRes, userRes, promoRes, categoryRes]) {
    expect.soft(res.ok(), `${res.url()} → ${res.status()}`).toBe(true);    // (4)
  }
  for (const res of [bookRes, userRes, promoRes]) {
    expect(new URL(res.url()).searchParams.get('limit')).toBe('1');        // (5)
  }
});
```

| # | Giải thích |
|---|---|
| 1 | Hàm "nhà máy" (factory) tạo predicate theo path → tránh lặp code. |
| 2 | `Promise.all` đăng ký 4 waiter **cùng lúc** với hành động. Thứ tự trong mảng chỉ ảnh hưởng thứ tự kết quả, các waiter đã được tạo trước khi `goto` thực sự gửi request. |
| 3 | `goto` đặt trong `Promise.all` — kiểu viết kinh điển "chờ + hành động". |
| 4 | `expect.soft` — kiểm tra hết 4 API rồi mới báo lỗi; message tuỳ chỉnh in URL + status. `ok()` = status 200–299. |
| 5 | 3 API thống kê đều phải gửi `limit=1` (chỉ cần tổng số, không cần tải hết dữ liệu). |

**Kết quả / Expected**: Pass. Nếu 1 API lỗi, báo cáo hiển thị ví dụ `https://book.anhtester.com/api/user?limit=1 → 500`.

> ℹ️ `/api/me` không có trong danh sách vì khi chưa đăng nhập nó có thể trả `401` — đó là hành vi đúng, không phải lỗi.

#### Ví dụ 3 (nâng cao) — "Network spy" thu thập & kiểm tra không có lỗi / Collect & assert no server errors

```ts
import { test, expect, type Response } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

test('không API nào trả 5xx trên dashboard / no 5xx', async ({ page }) => {
  const apiResponses: { method: string; path: string; status: number }[] = [];   // (1)
  const failed: string[] = [];

  page.on('response', (res: Response) => {                                        // (2)
    const url = new URL(res.url());
    if (url.pathname.startsWith('/api/')) {
      apiResponses.push({ method: res.request().method(), path: url.pathname + url.search, status: res.status() });
    }
  });
  page.on('requestfailed', (req) => failed.push(`${req.url()} — ${req.failure()?.errorText}`)); // (3)

  await page.goto('/');
  await expect.poll(() => apiResponses.length, { message: 'chờ ≥ 5 API' }).toBeGreaterThanOrEqual(5); // (4)

  console.table(apiResponses);                                                    // (5)
  expect(apiResponses.filter((r) => r.status >= 500)).toEqual([]);                // (6)
  expect(failed).toEqual([]);
  expect(apiResponses.map((r) => r.path)).toEqual(                                // (7)
    expect.arrayContaining(['/api/book?limit=1', '/api/user?limit=1', '/api/promotion-book?limit=1', '/api/category-book', '/api/me']),
  );
});
```

| # | Giải thích |
|---|---|
| 1 | Mảng lưu thông tin gọn (không lưu cả object Response để tránh giữ bộ nhớ). |
| 2 | Listener đồng bộ (không `async`) → không có Promise bị "nuốt lỗi". |
| 3 | `req.failure()?.errorText` ví dụ `net::ERR_FAILED`. |
| 4 | `expect.poll` lặp lại hàm đến khi điều kiện đúng (web-first, có timeout) — thay cho `waitForTimeout`. |
| 5 | In bảng đẹp ra console để debug. |
| 6 | So sánh với mảng rỗng → khi fail, báo cáo **liệt kê luôn** API nào lỗi. |
| 7 | `arrayContaining` — chỉ cần chứa đủ, không quan tâm thứ tự/thừa. |

**Kết quả mong đợi / Expected output** (ví dụ):

```
┌─────────┬────────┬──────────────────────────────┬────────┐
│ (index) │ method │ path                         │ status │
├─────────┼────────┼──────────────────────────────┼────────┤
│ 0       │ 'GET'  │ '/api/me'                    │ 401    │
│ 1       │ 'GET'  │ '/api/book?limit=1'          │ 200    │
│ 2       │ 'GET'  │ '/api/user?limit=1'          │ 200    │
│ 3       │ 'GET'  │ '/api/promotion-book?limit=1'│ 200    │
│ 4       │ 'GET'  │ '/api/category-book'         │ 200    │
└─────────┴────────┴──────────────────────────────┴────────┘
```

#### Ví dụ 4 (nâng cao+) — Kiểm tra request body do UI gửi / Assert the request the UI sends

Khi UI gửi form (ví dụ tạo thể loại ở `/category-management`), ta kiểm tra **request** chứ không chỉ response:

```ts
const reqPromise = page.waitForRequest(
  (req) => new URL(req.url()).pathname === '/api/category-book' && req.method() === 'POST',
);
// ... thao tác UI bấm nút "Thêm/Save" / UI action that submits the form ...
const req = await reqPromise;
expect(req.postDataJSON()).toMatchObject({ name: categoryName });   // body UI gửi đi / body sent by UI
expect(await req.headerValue('authorization')).toMatch(/^Bearer /);  // UI có gửi token / token sent
const res = await req.response();                                    // response tương ứng / matching response
expect(res?.status()).toBeLessThan(300);
```

| Dòng | Giải thích |
|---|---|
| `waitForRequest` | Bắt **request** (lúc gửi), không đợi response. |
| `postDataJSON()` | Parse body JSON mà UI gửi → kiểm tra UI map đúng dữ liệu form vào API. |
| `headerValue('authorization')` | Đọc 1 header (async, bao gồm cả header do trình duyệt thêm). |
| `req.response()` | Lấy response của chính request đó (có thể `null` nếu lỗi mạng). |

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Bài toán**: Trang dashboard Book hiển thị các con số thống kê. Test cần "chờ dashboard tải xong dữ liệu" trước khi assert. Ta đưa logic chờ vào **Page Object**.

```ts
// pages/book-dashboard.page.ts
import { type Page, type Response } from '@playwright/test';

export const DASHBOARD_APIS = ['/api/book', '/api/user', '/api/promotion-book', '/api/category-book'] as const;

export class BookDashboardPage {
  readonly page: Page;
  constructor(page: Page) {
    this.page = page;
  }

  /** Mở dashboard và trả về các response thống kê / open & return stats responses */
  async open(): Promise<Record<(typeof DASHBOARD_APIS)[number], Response>> {
    const waits = DASHBOARD_APIS.map((path) =>
      this.page.waitForResponse((res) => new URL(res.url()).pathname === path),
    );
    await this.page.goto('/');
    const responses = await Promise.all(waits);
    return Object.fromEntries(DASHBOARD_APIS.map((p, i) => [p, responses[i]])) as Record<
      (typeof DASHBOARD_APIS)[number],
      Response
    >;
  }
}
```

```ts
// tests/book-dashboard.spec.ts
import { test, expect } from '@playwright/test';
import { BookDashboardPage } from '../pages/book-dashboard.page';

test.use({ baseURL: 'https://book.anhtester.com' });

test('dashboard tải dữ liệu thống kê thành công / stats load', async ({ page }) => {
  const dashboard = new BookDashboardPage(page);
  const res = await dashboard.open();

  expect(res['/api/book'].ok()).toBe(true);
  expect(res['/api/category-book'].ok()).toBe(true);
  // Từ đây UI chắc chắn đã có dữ liệu → assert giao diện an toàn
  // From here the UI has its data → safe to assert the UI
});
```

❌ **Code chưa tốt / Bad**

```ts
test('dashboard', async ({ page }) => {
  await page.goto('https://book.anhtester.com/');
  await page.waitForTimeout(3000);                           // đoán thời gian / guessing
  const res = await page.waitForResponse('**/api/book');     // (a) đăng ký SAU khi request đã xong → timeout
                                                             // (b) glob không khớp vì có ?limit=1
  expect(res.status()).toBe(200);
});
```

✅ **Code tốt / Good**: dùng `BookDashboardPage.open()` ở trên.

**Vì sao / Why**:
- Waiter được tạo **trước** `goto` → không bỏ lỡ response (race condition).
- So sánh `pathname` → không bị query string làm trượt.
- Không có `waitForTimeout` → test nhanh nhất có thể và không flaky.
- Logic chờ nằm trong POM → test mới chỉ gọi `dashboard.open()`.

### 2.4 Best Practices

**Lỗi người mới / Beginner mistakes**

1. **Await `waitForResponse` sau hành động** (race condition):
   ```ts
   // ❌
   await page.goto('/');
   await page.waitForResponse('**/api/category-book');   // có thể đã qua rồi → timeout
   // ✅
   const p = page.waitForResponse('**/api/category-book');
   await page.goto('/');
   await p;
   ```
2. **Listener `async` làm crash/ném lỗi không ai bắt**:
   ```ts
   // ❌ nếu body không phải JSON hoặc trang đã đóng → lỗi "Unhandled promise rejection"
   page.on('response', async (res) => console.log(await res.json()));
   // ✅ lọc trước, bắt lỗi, hoặc dùng waitForResponse cho API cụ thể
   page.on('response', (res) => {
     if (res.headers()['content-type']?.includes('application/json')) {
       res.json().then((b) => console.log(b)).catch(() => {});
     }
   });
   ```
3. **Nhầm 4xx/5xx với `requestfailed`** → dùng `page.on('response')` + `status()` để bắt lỗi HTTP.
4. **Dùng `waitForLoadState('networkidle')` làm "chờ vạn năng"** → chậm và có thể không bao giờ idle. Hãy chờ API cụ thể hoặc dùng web-first assertion trên UI.
5. **Predicate quá rộng**: `res.url().includes('/api/book')` cũng khớp `/api/promotion-book`, `/api/category-book`! → so sánh `pathname` chính xác.

**Senior chú ý gì / What seniors watch for**
- **Ưu tiên assert UI**; theo dõi network là *công cụ đồng bộ & chẩn đoán*, không thay thế assertion hành vi người dùng.
- **Gom lỗi console + network** vào 1 fixture "health check" chạy cho mọi test (xem bài tập Senior).
- **Bộ nhớ**: đừng giữ hàng nghìn object `Response`; lưu dữ liệu tóm tắt.
- **Phân biệt `response` vs `requestfinished`**: muốn chắc body đã tải hết (ví dụ đo kích thước) → `requestfinished` hoặc `await res.finished()`.
- Dùng `res.request().timing()` để đo hiệu năng thô khi cần (không thay công cụ performance chuyên dụng).

**Tối ưu & bảo trì**
- Tạo helper `isApi(path, method?)` dùng chung.
- Đặt tên promise rõ nghĩa: `const createCategoryRes = page.waitForResponse(...)`.
- Trong POM, method hành động có thể **trả về** response (như `open()`) để test assert thêm khi cần.

---

## 3. Giả lập response với route.fulfill / Mocking responses

### 3.1 Kiến thức nền tảng / Foundations

#### 3.1.1 Mock / Stub / Spy là gì?

| Thuật ngữ / Term | Định nghĩa (VI) | English | Trong Playwright |
|---|---|---|---|
| **Spy** | Chỉ ghi nhận cuộc gọi, không thay đổi | Records calls, no change | `page.on`, `waitForRequest` |
| **Stub** | Trả kết quả cố định đơn giản | Returns a canned answer | `route.fulfill({ json })` |
| **Mock** | Giả lập có chủ đích (đôi khi kèm kiểm tra được gọi) | Fake with expectations | `route.fulfill` + đếm số lần gọi |
| **Patch / Modify** | Lấy dữ liệu thật rồi sửa 1 phần | Real data, partially changed | `route.fetch` + `route.fulfill({ response, json })` |
| **Replay (HAR)** | Phát lại phản hồi đã ghi trước | Replays recorded traffic | `page.routeFromHAR` |

> Trong giao tiếp hằng ngày, tester thường gọi chung tất cả là "mock API".

#### 3.1.2 Một route handler có 5 lựa chọn kết thúc / Five ways to finish a route

```
                ┌─▶ route.fulfill()  → trả response giả, KHÔNG gọi server
                ├─▶ route.continue() → gửi tới server (có thể sửa url/method/headers/postData)
request ─▶ route┼─▶ route.abort()    → giả lỗi mạng
                ├─▶ route.fallback() → nhường handler đăng ký trước / default
                └─▶ route.fetch() → (lấy response thật) → rồi phải fulfill()
```

> 📏 **Quy tắc vàng / Golden rule**: mỗi `route` phải kết thúc bằng **đúng một** trong `fulfill / continue / abort / fallback`. `fetch()` không kết thúc route — sau nó phải `fulfill()`.

| | `continue()` | `fallback()` |
|---|---|---|
| Đi đâu | **Thẳng** tới mạng, bỏ qua các handler còn lại | Tới handler **tiếp theo** trong chuỗi, cuối cùng mới ra mạng |
| Khi dùng | Handler cuối cùng, chắc chắn | Viết handler "lịch sự" trong fixture dùng chung |

#### 3.1.3 Vì sao mock giúp Automation Testing? / Why mock?

- **Edge case**: danh sách rỗng, lỗi 500, 401 hết hạn token, dữ liệu cực dài — rất khó tạo trên server thật.
- **Tốc độ & ổn định**: không phụ thuộc server/demo công cộng đang chậm hoặc bị người khác sửa dữ liệu.
- **Cô lập frontend**: kiểm tra UI xử lý dữ liệu đúng, tách biệt với bug backend.

**Nhưng / But**: mock quá nhiều → test "xanh giả" (false green). Luôn giữ một nhóm test E2E thật không mock.

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

#### 3.2.1 Các tuỳ chọn của `route.fulfill` / fulfill options

```ts
await route.fulfill({
  status: 200,                         // mã HTTP / HTTP status (mặc định 200)
  headers: { 'x-mocked': 'true' },     // header trả về / response headers
  contentType: 'application/json',     // = header Content-Type
  body: '{"list":[]}',                 // chuỗi hoặc Buffer / string or Buffer
  json: { list: [] },                  // tiện hơn body: tự stringify + contentType JSON
  path: 'mocks/books.json',            // trả nội dung file / serve a file
  response,                            // APIResponse thật từ route.fetch() làm "nền" / base response
});
```

> Chỉ dùng **một** trong `body` / `json` / `path`.

#### Ví dụ 1 (đơn giản) — Mock `/api/book` trả danh sách rỗng / Empty list

```ts
import { test, expect } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

test('book-management khi không có sách / empty state', async ({ page }) => {
  await page.route((url) => url.pathname === '/api/book', (route) =>   // (1)
    route.fulfill({ json: { list: [] } }),                              // (2)
  );
  const res = page.waitForResponse((r) => new URL(r.url()).pathname === '/api/book');
  await page.goto('/book-management');                                  // (3)
  expect(await (await res).json()).toEqual({ list: [] });               // (4)
  await expect(page.getByText('Mocked Book', { exact: false })).toHaveCount(0);
});
```

| # | Giải thích |
|---|---|
| 1 | Chặn mọi `GET /api/book` (mọi query `limit`, `page`, `search`...). |
| 2 | Trả `{ list: [] }` — status 200. Server thật không nhận request. |
| 3 | Trang quản lý sách gọi `/api/book` → nhận list rỗng. |
| 4 | Xác nhận UI nhận đúng dữ liệu giả. Bước tiếp theo trong dự án thật: assert thông báo "không có dữ liệu" mà UI hiển thị (xem text thực tế bằng codegen). |

> ℹ️ Nếu `/book-management` yêu cầu đăng nhập, hãy dùng `storageState` của user đã login (xem mục 4). Mock không phụ thuộc đăng nhập — nhưng router của SPA có thể chuyển hướng về `/sign-in`.

**Kết quả / Expected**: Bảng sách trống, không có request `/api/book` nào tới server.

#### Ví dụ 2 (trung bình) — Mock dữ liệu cụ thể & lỗi server / Specific data and a 500 error

```ts
const fakeBook = {
  // ⚠️ Tên field minh hoạ — đối chiếu schema thật trong /swagger trước khi dùng
  // ⚠️ Illustrative field names — check the real schema in /swagger
  id: 999999,
  name: 'Mocked Book — Sách giả lập dài '.repeat(5),
  price: 0,
};

test('hiển thị sách giả có tên rất dài / long title', async ({ page }) => {
  await page.route((url) => url.pathname === '/api/book', (route) =>
    route.fulfill({ json: { list: [fakeBook] } }),
  );
  await page.goto('/book-management');
  await expect(page.getByText('Mocked Book', { exact: false }).first()).toBeVisible();   // UI hiển thị dữ liệu giả
});

test('UI xử lý khi /api/book lỗi 500 / server error', async ({ page }) => {
  await page.route((url) => url.pathname === '/api/book', (route) =>
    route.fulfill({ status: 500, json: { message: 'Internal Server Error (mocked)' } }),
  );
  const res = page.waitForResponse((r) => new URL(r.url()).pathname === '/api/book');
  await page.goto('/book-management');
  expect((await res).status()).toBe(500);
  await expect(page.locator('body')).not.toBeEmpty();   // trang không "trắng xoá" / page didn't crash
});
```

| Dòng | Giải thích |
|---|---|
| `'...'.repeat(5)` | Tạo tên rất dài → kiểm tra UI xuống dòng/cắt chữ đúng. |
| `getByText(..., { exact: false }).first()` | Tìm theo chuỗi con; `.first()` vì tên có thể xuất hiện nhiều chỗ. |
| `status: 500` | Giả lập server lỗi mà không cần làm hỏng server thật. |
| `not.toBeEmpty()` | Assertion tối thiểu "app không sập". Thực tế nên assert thông báo lỗi cụ thể của UI. |

**Kết quả / Expected**: Test 1 thấy "Mocked Book..." trên bảng; Test 2 status 500 và trang vẫn render.

#### Ví dụ 3 (trung bình) — `route.continue` sửa header / Modify request headers

```ts
test('gắn header theo dõi cho mọi API / add tracing header', async ({ page }) => {
  const sentIds: string[] = [];
  await page.route('**/api/**', async (route) => {
    const headers = {
      ...route.request().headers(),             // (1) giữ header gốc / keep originals
      'x-test-run-id': `pw-${Date.now()}`,      // (2) thêm header / add header
    };
    delete headers['if-none-match'];            // (3) bỏ cache ETag → luôn nhận 200 thay vì 304
    sentIds.push(headers['x-test-run-id']);
    await route.continue({ headers });          // (4)
  });

  await page.goto('https://book.anhtester.com/');
  await expect.poll(() => sentIds.length).toBeGreaterThan(0);              // (5)
  expect(sentIds.every((id) => /^pw-\d+$/.test(id))).toBe(true);
});
```

| # | Giải thích |
|---|---|
| 1 | `headers()` trả object header (tên viết thường). Spread để không mất header gốc. |
| 2 | Header tuỳ chỉnh — ví dụ để backend log nhận diện traffic từ test. |
| 3 | Có thể **xoá** header. |
| 4 | `continue` gửi request **thật** với header mới. Cũng có thể đổi `url`, `method`, `postData`. |
| 5 | Sự kiện `request`/`waitForRequest` phát ra **trước** khi route xử lý, nên chỉ thấy header gốc. Vì vậy ta ghi nhật ký ngay trong handler — đó là header thật sự được gửi đi. |

> 💡 Muốn thêm header cho **mọi** request đơn giản hơn: `test.use({ extraHTTPHeaders: { 'x-test-run-id': '...' } })`. Dùng `route.continue` khi cần **điều kiện** (chỉ vài URL) hoặc sửa body/method.

#### Ví dụ 4 (trung bình) — `route.abort` giả mất mạng / Simulate network failure

```ts
test('mất mạng khi tải thể loại / network down', async ({ page }) => {
  await page.route((url) => url.pathname === '/api/category-book', (route) =>
    route.abort('internetdisconnected'),                    // (1)
  );
  const failed = page.waitForEvent('requestfailed', (r) =>  // (2)
    new URL(r.url()).pathname === '/api/category-book');
  await page.goto('https://book.anhtester.com/');
  expect((await failed).failure()?.errorText).toBeTruthy(); // (3)
});
```

| # | Giải thích |
|---|---|
| 1 | Mã lỗi hợp lệ: `aborted`, `accessdenied`, `addressunreachable`, `blockedbyclient`, `connectionrefused`, `connectionreset`, `internetdisconnected`, `timedout`, `failed` (mặc định)... |
| 2 | `waitForEvent('requestfailed', predicate)` — chờ sự kiện lỗi khớp điều kiện. |
| 3 | Text lỗi tuỳ trình duyệt, ví dụ `net::ERR_INTERNET_DISCONNECTED` trên Chromium. |

> 💡 Mất mạng **toàn bộ**: `await context.setOffline(true)`.

#### Ví dụ 5 (nâng cao) — `route.fetch` + sửa JSON thật / Patch a real response

```ts
test('đánh dấu tên sách thật bằng [MOCK] / patch real data', async ({ page }) => {
  await page.route((url) => url.pathname === '/api/book', async (route) => {
    const response = await route.fetch();                       // (1) gọi server thật
    const json = await response.json();                         // (2)
    json.list = json.list.map((book: Record<string, unknown>) => ({
      ...book,
      name: `[MOCK] ${String(book.name)}`,                      // (3) field 'name' — kiểm tra trong /swagger
    }));
    await route.fulfill({ response, json });                    // (4)
  });

  await page.goto('https://book.anhtester.com/book-management');
  await expect(page.getByText(/^\[MOCK\]/).first()).toBeVisible(); // (5)
});
```

| # | Giải thích |
|---|---|
| 1 | `route.fetch()` gửi request gốc tới server, trả `APIResponse` (giống fixture `request`). Có thể truyền `{ url, headers, method, postData, maxRedirects, timeout }`. |
| 2 | Lấy JSON thật. |
| 3 | Sửa 1 phần — dữ liệu vẫn "thật" về cấu trúc nên ít rủi ro sai schema hơn mock tay. |
| 4 | `response` giữ nguyên status + headers gốc; `json` ghi đè body. |
| 5 | UI hiển thị tên đã sửa → chứng minh UI render đúng dữ liệu từ API. |

**Khi nào dùng / When**: muốn dữ liệu gần thật nhưng cần ép 1 trường hợp (ví dụ `price: 0`, `stock: 0`, tên có ký tự đặc biệt `<script>` để kiểm tra XSS escaping).

#### Ví dụ 6 (nâng cao) — `routeFromHAR` ghi & phát lại / Record & replay

**HAR (HTTP Archive)** là file JSON lưu toàn bộ request/response. *A HAR file is a JSON archive of HTTP traffic.*

```ts
// Bước 1 — GHI: chạy 1 lần với update: true / Step 1 — RECORD once
test('ghi HAR cho API Book / record', async ({ page }) => {
  await page.routeFromHAR('hars/book-dashboard.har', {
    url: '**/api/**',          // chỉ ghi/phát lại API / only API calls
    update: true,              // ghi từ mạng thật vào file / record from network
    updateContent: 'embed',    // nhúng body vào file .har (hoặc 'attach' = file riêng)
    updateMode: 'minimal',     // chỉ lưu thông tin cần cho replay
  });
  await page.goto('https://book.anhtester.com/');
  await expect(page.locator('body')).toBeVisible();
  // File HAR được ghi khi context đóng (cuối test) / HAR is saved when the context closes
});
```

```ts
// Bước 2 — PHÁT LẠI: bỏ update / Step 2 — REPLAY
test('dashboard với dữ liệu cố định từ HAR / replay', async ({ page }) => {
  await page.routeFromHAR('hars/book-dashboard.har', {
    url: '**/api/**',
    notFound: 'abort',         // request không có trong HAR → abort ('fallback' = đi mạng thật)
  });
  const res = page.waitForResponse((r) => new URL(r.url()).pathname === '/api/category-book');
  await page.goto('https://book.anhtester.com/');
  expect((await res).status()).toBe(200);   // dữ liệu từ HAR, không từ server
});
```

| Tuỳ chọn | Ý nghĩa |
|---|---|
| `url` | Chỉ áp dụng HAR cho URL khớp glob/regex. |
| `update: true` | Chế độ ghi: request đi mạng thật và được lưu vào HAR. |
| `updateContent` | `'embed'` (body trong HAR) hoặc `'attach'` (body ở file riêng cạnh HAR). |
| `updateMode` | `'minimal'` (mặc định khi ghi, gọn) hoặc `'full'`. |
| `notFound` | `'abort'` (mặc định) hoặc `'fallback'`. |

> Cũng có thể ghi bằng CLI: `npx playwright open --save-har=hars/book.har --save-har-glob="**/api/**" https://book.anhtester.com` (tham khảo; bài học này không yêu cầu chạy). Request được khớp theo URL + method (và body với POST).

#### Ví dụ 7 (nâng cao) — `times`, `unroute`, `fallback` / Lifecycle of routes

```ts
test('chỉ lỗi lần đầu, retry thành công / fail once then succeed', async ({ page }) => {
  const isCategory = (url: URL) => url.pathname === '/api/category-book';    // (1)

  await page.route(isCategory, (route) => route.fulfill({ status: 503 }), { times: 1 }); // (2)

  const first = page.waitForResponse((r) => isCategory(new URL(r.url())));
  await page.goto('https://book.anhtester.com/');
  expect((await first).status()).toBe(503);

  const second = page.waitForResponse((r) => isCategory(new URL(r.url())));
  await page.reload();                                                        // (3)
  expect((await second).status()).toBe(200);
});

test('bật rồi tắt mock / enable then disable', async ({ page }) => {
  const isBook = (url: URL) => url.pathname === '/api/book';
  const emptyBooks = (route: import('@playwright/test').Route) => route.fulfill({ json: { list: [] } });

  await page.route(isBook, emptyBooks);
  await page.goto('https://book.anhtester.com/book-management');             // dữ liệu giả
  await page.unroute(isBook, emptyBooks);                                    // (4) cùng tham chiếu
  await page.reload();                                                       // dữ liệu thật
});

test('chuỗi handler với fallback / chained handlers', async ({ page }) => {
  await page.route('**/api/**', (route) => route.continue());                // A: đăng ký trước
  await page.route('**/api/book*', (route) =>                                // B: đăng ký sau → chạy TRƯỚC
    route.request().method() === 'GET' ? route.fulfill({ json: { list: [] } }) : route.fallback(), // (5)
  );
  await page.goto('https://book.anhtester.com/');
});
```

| # | Giải thích |
|---|---|
| 1 | Lưu matcher vào biến → dùng lại cho `route`, `waitForResponse`, `unroute`. |
| 2 | `{ times: 1 }` → route tự gỡ sau 1 lần khớp. Lý tưởng để test cơ chế retry. |
| 3 | Lần 2 đi server thật → 200. |
| 4 | `unroute(url, handler)` cần **cùng** matcher & handler (cùng tham chiếu). Bỏ `handler` → gỡ mọi handler cho matcher đó. `page.unrouteAll({ behavior: 'ignoreErrors' })` gỡ tất cả. |
| 5 | Route đăng ký **sau** chạy **trước**. `fallback()` chuyển request (không phải GET) xuống handler A. |

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Bài toán**: Nhiều test cần các "kịch bản API" giống nhau (rỗng, lỗi 500, dữ liệu dài...). Ta gói chúng vào lớp `BookApiMocks` và cung cấp qua fixture; test UI dùng Page Object `BookManagementPage`.

```ts
// mocks/book-api.mocks.ts
import type { Page, Route } from '@playwright/test';

export const API = {
  book: (url: URL) => url.pathname === '/api/book',
  category: (url: URL) => url.pathname === '/api/category-book',
} as const;

export class BookApiMocks {
  readonly page: Page;
  constructor(page: Page) {
    this.page = page;
  }

  async booksEmpty() {
    await this.page.route(API.book, (route) => this.onlyGet(route, () => route.fulfill({ json: { list: [] } })));
  }

  async booksServerError(status = 500) {
    await this.page.route(API.book, (route) => this.onlyGet(route, () => route.fulfill({ status, json: { message: 'mocked error' } })));
  }

  async booksPatched(patch: (book: Record<string, unknown>) => Record<string, unknown>) {
    await this.page.route(API.book, (route) =>
      this.onlyGet(route, async () => {
        const response = await route.fetch();
        const json = await response.json();
        json.list = json.list.map(patch);
        await route.fulfill({ response, json });
      }),
    );
  }

  /** Chỉ mock GET, các method khác nhường lại / mock GET only */
  private onlyGet(route: Route, handle: () => Promise<void>) {
    return route.request().method() === 'GET' ? handle() : route.fallback();
  }
}
```

```ts
// pages/book-management.page.ts
import type { Page } from '@playwright/test';

export class BookManagementPage {
  readonly page: Page;
  constructor(page: Page) {
    this.page = page;
  }
  async goto() {
    const loaded = this.page.waitForResponse((r) => new URL(r.url()).pathname === '/api/book');
    await this.page.goto('/book-management');
    return loaded;                        // trả response để test assert thêm / returned for extra asserts
  }
  bookText(text: string | RegExp) {
    return this.page.getByText(text);
  }
}
```

```ts
// fixtures/book.fixture.ts
import { test as base, expect } from '@playwright/test';
import { BookApiMocks } from '../mocks/book-api.mocks';
import { BookManagementPage } from '../pages/book-management.page';

export const test = base.extend<{ mocks: BookApiMocks; bookPage: BookManagementPage }>({
  baseURL: 'https://book.anhtester.com',
  mocks: async ({ page }, use) => { await use(new BookApiMocks(page)); },
  bookPage: async ({ page }, use) => { await use(new BookManagementPage(page)); },
});
export { expect };
```

```ts
// tests/book-management.mock.spec.ts
import { test, expect } from '../fixtures/book.fixture';

test('sách có giá 0 hiển thị được / zero price', async ({ mocks, bookPage }) => {
  await mocks.booksPatched((b) => ({ ...b, name: `[ZERO] ${String(b.name)}`, price: 0 }));
  const res = await bookPage.goto();
  expect(res.ok()).toBe(true);
  await expect(bookPage.bookText(/^\[ZERO\]/).first()).toBeVisible();
});

test('server lỗi 500 / server error', async ({ mocks, bookPage }) => {
  await mocks.booksServerError();
  const res = await bookPage.goto();
  expect(res.status()).toBe(500);
});
```

❌ **Code chưa tốt / Bad**

```ts
test('mock books', async ({ page }) => {
  await page.goto('https://book.anhtester.com/book-management');      // goto TRƯỚC route
  await page.route('**/api/book', async (route) => {                  // glob không khớp ?query
    route.fulfill({ body: JSON.stringify({ list: [] }) });            // thiếu await, thiếu content-type
  });                                                                 // chặn luôn POST/DELETE tạo/xoá sách!
  await page.reload();
  await page.waitForTimeout(2000);
});
```

✅ **Code tốt / Good**: dùng `BookApiMocks` + `BookManagementPage` ở trên.

**Vì sao / Why**:
- Route đăng ký **trước** điều hướng; matcher bằng `pathname` không vướng query.
- `json` tự đặt Content-Type; handler được `await`/`return`.
- Chỉ mock `GET`, các method khác `fallback()` → không vô tình "nuốt" thao tác tạo/xoá.
- Test đọc như kịch bản nghiệp vụ: *"sách giá 0 → UI hiển thị được"*.

### 3.4 Best Practices

**Lỗi người mới / Beginner mistakes**

| ❌ Sai | Hậu quả | ✅ Sửa |
|---|---|---|
| `route.fulfill({ body: obj })` (obj là object) | Lỗi kiểu / body sai | `route.fulfill({ json: obj })` |
| Gọi `route.fetch()` rồi quên `fulfill` | Request treo đến timeout | Luôn `await route.fulfill({ response, json })` sau `fetch` |
| Gọi cả `continue()` và `fulfill()` | Lỗi "Route is already handled!" | Mỗi nhánh chỉ 1 lệnh kết thúc |
| Mock shape khác thật (`[]` thay vì `{ list: [] }`) | UI vỡ → tưởng bug app | Lấy shape từ Swagger/HAR/`route.fetch` |
| `unroute` bằng arrow function **mới** | Không gỡ được | Lưu handler vào biến, dùng lại tham chiếu |
| HAR commit chứa token/cookie thật | Lộ bí mật | `updateMode: 'minimal'`, lọc `url: '**/api/**'`, review file trước khi commit |

**Senior chú ý gì / What seniors watch for**
- **Mock drift**: API thật thay đổi nhưng mock không cập nhật → test xanh giả. Giải pháp: (1) dùng `route.fetch` + patch thay mock tay; (2) định kỳ ghi lại HAR; (3) có contract test ở tầng API (Phần A).
- **Kim tự tháp mock**: test UI edge-case dùng mock; luồng nghiệp vụ chính chạy thật.
- **CORS & preflight**: khi mock request cross-origin, response giả có thể cần header `access-control-allow-origin`. (Book gọi cùng origin nên không gặp.)
- **Assert mock đã được dùng**: đếm số lần handler chạy (`let hits = 0`) và `expect(hits).toBeGreaterThan(0)` — tránh trường hợp matcher sai mà test vẫn pass.

**Tối ưu & bảo trì**
- Dữ liệu mock lớn → file `mocks/*.json` và `route.fulfill({ path })` hoặc builder function (`buildBook({ price: 0 })`).
- Đặt tên phương thức mock theo **trạng thái nghiệp vụ** (`booksEmpty`, `booksServerError`) chứ không theo kỹ thuật.
- Dùng `serviceWorkers: 'block'` trong config nếu app có SW.

---

## 4. Kết hợp API với UI / Combining API with UI

### 4.1 Kiến thức nền tảng / Foundations

#### 4.1.1 Ý tưởng / The idea

**Hybrid testing (kiểm thử lai)**: dùng **API** cho những bước *không phải trọng tâm* (tạo user, tạo dữ liệu, dọn dẹp), và dùng **UI** cho đúng phần *cần kiểm tra*.
*Use the API for setup and teardown, use the UI only for what you actually want to test.*

Ví dụ đời thường: Bạn muốn kiểm tra **món ăn được bày lên bàn đẹp không**. Bạn không cần tự đi chợ, tự nấu (rất lâu) — nhờ bếp chuẩn bị sẵn (API), bạn chỉ **kiểm tra phần bày biện** (UI), rồi nhờ bếp dọn (API).

```
 Arrange (API)            Act/Assert (UI)                  Cleanup (API)
 POST /api/register  ─▶   /category-management             DELETE /api/category-book/{name}
 POST /api/login          thấy "PW-1732..." trên màn hình
 POST /api/category-book
```

#### 4.1.2 So sánh 3 cách / Comparison

| Tiêu chí | Thuần UI / Pure UI | Thuần API / Pure API | Lai / Hybrid |
|---|---|---|---|
| Tốc độ | Chậm (mỗi bước click/fill) | Rất nhanh | Nhanh |
| Ổn định | Dễ flaky ở các bước setup | Rất ổn định | Ổn định |
| Kiểm tra UI? | Có | **Không** | Có (đúng phần cần) |
| Độc lập dữ liệu | Khó dọn dẹp | Dễ | Dễ |
| Khi dùng | Vài luồng E2E "hạnh phúc" chính | Logic backend, contract | **Phần lớn test UI** |

#### 4.1.3 Hai cách gọi API trong test UI / Two ways to call APIs in a UI test

| | Fixture `request` | `page.request` / `context.request` |
|---|---|---|
| Cookie | Context riêng, **không** chia sẻ với trình duyệt | **Chia sẻ** cookie với `page` (login UI xong gọi API đã có cookie) |
| `baseURL`, `extraHTTPHeaders` | Lấy từ config / `test.use` | Lấy từ config / `test.use` |
| Khi dùng | App dùng Bearer token (Book) | App dùng cookie session (CRM Perfex) |

> Book dùng **Bearer JWT** → ta tự lấy token bằng `POST /api/login` và gửi header `Authorization: Bearer <token>`.
> CRM Perfex dùng **cookie session** và không có REST API công khai mặc định → hybrid trên CRM thường là: login 1 lần, lưu `storageState`, và dùng `page.request` (chia sẻ cookie) cho các trang/endpoint nội bộ khi cần.

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — Đăng ký user bằng API / Register a user via API

```ts
import { test, expect } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

test('đăng ký user qua API / register via API', async ({ request }) => {
  const stamp = Date.now();
  const user = {
    name: `PW Learner ${stamp}`,
    email: `pw.learner.${stamp}@example.com`,   // email giả, duy nhất / fake unique email
    password: `Pw-${stamp}`,                     // ≥ 6 ký tự, sinh ngẫu nhiên / generated
  };

  const res = await request.post('/api/register', { data: user });   // (1)
  expect(res.status()).toBe(201);                                    // (2)
  console.log(await res.json());                                     // (3)
});
```

| # | Giải thích |
|---|---|
| 1 | `data` là object → Playwright tự gửi JSON + header `Content-Type: application/json`. |
| 2 | Book trả `201 Created` khi đăng ký thành công. |
| 3 | In body để xem shape (id, email...) trước khi viết assertion chặt hơn. |

**Kết quả / Expected**: Pass, console in object user vừa tạo.

#### Ví dụ 2 (trung bình) — Login lấy token, tạo & xoá category bằng API

```ts
test('tạo rồi xoá category qua API / create & delete category', async ({ request }) => {
  const token = await registerAndLogin(request);                                   // (1)
  const auth = { Authorization: `Bearer ${token}` };
  const name = `PW-${Date.now()}`;                                                 // (2) 16 ký tự ≤ 24, không có "/"

  const created = await request.post('/api/category-book', { data: { name }, headers: auth }); // (3)
  expect(created.ok(), await created.text()).toBe(true);

  const list = await request.get('/api/category-book');                            // (4) public GET
  expect(await list.text()).toContain(name);

  const deleted = await request.delete(`/api/category-book/${encodeURIComponent(name)}`, { headers: auth }); // (5)
  expect(deleted.ok()).toBe(true);
});

// helper
import type { APIRequestContext } from '@playwright/test';
async function registerAndLogin(request: APIRequestContext): Promise<string> {
  const stamp = Date.now();
  const email = `pw.${stamp}@example.com`;
  const password = `Pw-${stamp}`;
  expect((await request.post('/api/register', { data: { name: `PW ${stamp}`, email, password } })).status()).toBe(201);
  const login = await request.post('/api/login', { data: { email, password } });
  expect(login.status()).toBe(200);
  const body = await login.json();
  return body.accessToken;   // response: { msg, accessToken, exp }
}
```

| # | Giải thích |
|---|---|
| 1 | Helper đăng ký + đăng nhập, trả token JWT. |
| 2 | Tên duy nhất theo thời gian; tuân thủ ràng buộc API (≤ 24 ký tự, không `/`). |
| 3 | Tạo category kèm Bearer token. Message thứ 2 của `expect` in body lỗi nếu fail → dễ debug. |
| 4 | `GET /api/category-book` là public. `text()` + `toContain` không phụ thuộc shape JSON. |
| 5 | Xoá theo **tên** (`/api/category-book/{name}`); `encodeURIComponent` an toàn với ký tự đặc biệt. |

> ⚠️ Nếu user thường không có quyền tạo category (API trả `401/403`), hãy dùng tài khoản quản trị lưu trong biến môi trường (ví dụ `process.env.BOOK_ADMIN_EMAIL` / `process.env.BOOK_ADMIN_PASSWORD`) — **không** hard-code.

**Kết quả / Expected**: 3 assertion pass; category tạo rồi bị xoá, demo sạch sẽ.

#### Ví dụ 3 (nâng cao) — Luồng lai đầy đủ / Full hybrid flow

```ts
import { test, expect, type Page } from '@playwright/test';

test.use({ baseURL: 'https://book.anhtester.com' });

test('category tạo bằng API hiển thị trên UI / API-created category visible in UI', async ({ page, request }) => {
  // ---------- Arrange (API) ----------
  const stamp = Date.now();
  const creds = { email: `pw.${stamp}@example.com`, password: `Pw-${stamp}` };
  expect((await request.post('/api/register', { data: { name: `PW ${stamp}`, ...creds } })).status()).toBe(201);
  const token = (await (await request.post('/api/login', { data: creds })).json()).accessToken;
  const auth = { Authorization: `Bearer ${token}` };
  const categoryName = `PW-${stamp}`;
  expect((await request.post('/api/category-book', { data: { name: categoryName }, headers: auth })).ok()).toBe(true);

  try {
    // ---------- Act + Assert (UI) ----------
    await loginViaUi(page, creds.email, creds.password);                                 // (1)
    const categoriesRes = page.waitForResponse((r) => new URL(r.url()).pathname === '/api/category-book'); // (2)
    await page.goto('/category-management');
    expect(await (await categoriesRes).text()).toContain(categoryName);                  // (3) API trả có tên
    await expect(page.getByText(categoryName, { exact: true })).toBeVisible();           // (4) UI hiển thị
  } finally {
    // ---------- Cleanup (API) ----------
    const del = await request.delete(`/api/category-book/${encodeURIComponent(categoryName)}`, { headers: auth }); // (5)
    expect(del.ok()).toBe(true);
  }
});

async function loginViaUi(page: Page, email: string, password: string) {
  // ⚠️ Label/nút minh hoạ — kiểm tra trang /sign-in thật bằng codegen
  // ⚠️ Illustrative labels — verify on the real /sign-in page
  await page.goto('/sign-in');
  await page.getByLabel(/email/i).fill(email);
  await page.getByLabel(/password|mật khẩu/i).fill(password);
  await page.getByRole('button', { name: /sign in|login|đăng nhập/i }).click();
  await expect(page).not.toHaveURL(/sign-in/);
}
```

| # | Giải thích |
|---|---|
| 1 | Login bằng UI vì SPA lưu phiên trong trình duyệt. Trong suite lớn, làm 1 lần ở `setup` project và lưu `storageState` (xem 4.3/4.4). |
| 2 | Waiter tạo trước `goto`. |
| 3 | **Tầng network**: dữ liệu từ server đã chứa category → nếu bước 4 fail, ta biết lỗi ở UI chứ không phải API. |
| 4 | **Tầng UI**: người dùng thấy category. `exact: true` tránh khớp nhầm tên dài hơn. Nếu trang có phân trang/tìm kiếm, hãy tìm theo tên trước. |
| 5 | `finally` đảm bảo **luôn** dọn dẹp, kể cả khi assertion UI fail. |

**Kết quả / Expected**: Pass; category xuất hiện trên `/category-management`, sau test đã bị xoá.

### 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Kiến trúc / Architecture**: `BookApiClient` (tầng API) + `CategoryManagementPage` (POM, tầng UI) + fixture tự tạo/dọn category.

```ts
// api/book-api.client.ts
import { type APIRequestContext, expect } from '@playwright/test';

export class BookApiClient {
  readonly request: APIRequestContext;
  private token = '';

  constructor(request: APIRequestContext) {
    this.request = request;
  }

  private get auth() {
    return { Authorization: `Bearer ${this.token}` };
  }

  async register(user: { name: string; email: string; password: string }) {
    const res = await this.request.post('/api/register', { data: user });
    expect(res.status(), await res.text()).toBe(201);
    return res.json();
  }

  async login(email: string, password: string) {
    const res = await this.request.post('/api/login', { data: { email, password } });
    expect(res.status(), await res.text()).toBe(200);
    this.token = (await res.json()).accessToken;   // response: { msg, accessToken, exp }
  }

  async createCategory(name: string) {
    const res = await this.request.post('/api/category-book', { data: { name }, headers: this.auth });
    expect(res.ok(), await res.text()).toBe(true);
  }

  async deleteCategory(name: string) {
    const res = await this.request.delete(`/api/category-book/${encodeURIComponent(name)}`, { headers: this.auth });
    expect(res.ok(), await res.text()).toBe(true);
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
    const loaded = this.page.waitForResponse((r) => new URL(r.url()).pathname === '/api/category-book');
    await this.page.goto('/category-management');
    return loaded;
  }

  category(name: string) {
    return this.page.getByText(name, { exact: true });
  }
}
```

```ts
// fixtures/hybrid.fixture.ts
import { test as base, expect } from '@playwright/test';
import { BookApiClient } from '../api/book-api.client';
import { CategoryManagementPage } from '../pages/category-management.page';

type Creds = { email: string; password: string };
type Fixtures = {
  api: BookApiClient;
  creds: Creds;
  tempCategory: string;
  categoryPage: CategoryManagementPage;
};

export const test = base.extend<Fixtures>({
  baseURL: 'https://book.anhtester.com',

  creds: async ({}, use) => {
    const stamp = Date.now();
    await use({ email: `pw.${stamp}@example.com`, password: `Pw-${stamp}` });
  },

  api: async ({ request, creds }, use) => {
    const api = new BookApiClient(request);
    await api.register({ name: 'PW Learner', ...creds });
    await api.login(creds.email, creds.password);
    await use(api);
  },

  tempCategory: async ({ api }, use) => {
    const name = `PW-${Date.now()}`;
    await api.createCategory(name);        // setup
    await use(name);                       // test chạy ở đây / test runs here
    await api.deleteCategory(name);        // teardown — luôn chạy kể cả test fail
  },

  categoryPage: async ({ page }, use) => {
    await use(new CategoryManagementPage(page));
  },
});
export { expect };
```

```ts
// tests/category.hybrid.spec.ts
import { test, expect } from '../fixtures/hybrid.fixture';

test('category tạo bằng API xuất hiện trên UI', async ({ page, creds, tempCategory, categoryPage }) => {
  await page.goto('/sign-in');
  await page.getByLabel(/email/i).fill(creds.email);                         // label minh hoạ / illustrative
  await page.getByLabel(/password|mật khẩu/i).fill(creds.password);
  await page.getByRole('button', { name: /sign in|login|đăng nhập/i }).click();

  const res = await categoryPage.goto();
  expect(await res.text()).toContain(tempCategory);
  await expect(categoryPage.category(tempCategory)).toBeVisible();
});
```

**Biến thể CRM / CRM variant** (cookie session): đăng nhập UI một lần trong project `setup`, lưu `storageState`, rồi các test dùng lại phiên — kết hợp `waitForResponse` để chờ bảng khách hàng tải dữ liệu thay vì `waitForTimeout`:

```ts
// auth.setup.ts
import { test as setup, expect } from '@playwright/test';

setup('đăng nhập CRM / CRM login', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle('Dashboard');
  await page.context().storageState({ path: '.auth/crm.json' });   // nhớ thêm .auth/ vào .gitignore
});
```

```ts
// customers.spec.ts — test.use({ storageState: '.auth/crm.json' })
test('tìm khách hàng / search customer', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/clients');
  const search = page.locator('input[type=search][aria-controls="clients"]');
  // DataTables gọi AJAX khi tìm kiếm — xem URL chính xác trong DevTools rồi thu hẹp predicate
  // DataTables fires an AJAX call on search — check the exact URL in DevTools
  const tableReload = page.waitForResponse((r) => r.url().includes('/admin/clients') && r.request().method() === 'POST');
  await search.fill('Company');
  await tableReload;
  await expect(page.locator('table#clients tbody tr').first()).toBeVisible();
});
```

❌ **Code chưa tốt / Bad**

```ts
test('category hiển thị', async ({ page }) => {
  // tạo user bằng UI: 10+ bước click/fill... / register via UI: many slow steps
  // tạo category bằng UI ... / create category via UI
  await page.getByText('Test Category').isVisible();   // không assert gì cả! (isVisible chỉ trả boolean)
  // không dọn dẹp → demo đầy rác, lần chạy sau trùng tên / no cleanup → duplicates next run
});
```

✅ **Code tốt / Good**: fixture `tempCategory` + `BookApiClient` + `CategoryManagementPage`.

**Vì sao / Why**:
- Setup bằng API: nhanh gấp nhiều lần và không flaky vì UI.
- Tên duy nhất (`Date.now()`) → chạy song song không đụng nhau.
- Teardown trong fixture → **luôn** dọn kể cả khi test fail.
- Assert 2 tầng (network + UI) → khi fail, biết ngay lỗi nằm ở đâu.
- `await expect(...).toBeVisible()` (web-first, tự retry) thay vì `isVisible()` (không retry, không assert).

### 4.4 Best Practices

**Lỗi người mới / Beginner mistakes**

| ❌ Sai | ✅ Sửa |
|---|---|
| Dùng fixture `request` rồi mong trình duyệt đã đăng nhập theo | `request` không chia sẻ phiên với `page`. Book: login UI hoặc nạp `storageState`; cookie-based app: dùng `page.request` |
| Tên dữ liệu cố định `"Test Category"` | `PW-${Date.now()}` hoặc faker |
| Dọn dẹp ở cuối test (sau assertion) → fail thì không dọn | `try/finally` hoặc teardown trong fixture |
| Gọi API mà không kiểm tra status → setup hỏng âm thầm, UI fail khó hiểu | `expect(res.ok(), await res.text()).toBe(true)` ngay sau mỗi call setup |
| `page.getByText(x).isVisible()` không `expect` | `await expect(page.getByText(x)).toBeVisible()` |
| Hard-code email/mật khẩu thật | `process.env.*`; dữ liệu giả cho user tạo mới |

**Senior chú ý gì / What seniors watch for**
- **Phiên đăng nhập 1 lần**: project `setup` + `storageState` + `dependencies` trong config → không login lại ở mỗi test.
- **Ranh giới trách nhiệm**: API client chỉ lo HTTP; Page Object chỉ lo UI; fixture nối hai bên. Test không chứa URL/selector thô.
- **Song song (parallel)**: mỗi worker tạo dữ liệu riêng; không phụ thuộc thứ tự test.
- **Eventual consistency**: nếu dữ liệu mới xuất hiện chậm, dùng `expect.poll(() => api.get...)` hoặc assertion web-first, **không** `waitForTimeout`.
- **Dọn dẹp an toàn trên demo công cộng**: chỉ xoá dữ liệu do chính test tạo (theo tên/ID đã lưu), không xoá theo pattern rộng.
- **Kết hợp interception**: có thể vừa setup bằng API thật, vừa mock 1 API phụ (ví dụ `/api/promotion-book` lỗi) để kiểm tra UI chịu lỗi từng phần.

**Tối ưu & bảo trì**
- Mỗi resource một client (`CategoryApi`, `BookApi`, `UserApi`) hoặc một `BookApiClient` có nhóm method rõ ràng.
- Dùng worker-scoped fixture (`{ scope: 'worker' }`) cho user/token dùng chung trong 1 worker → giảm số lần đăng ký.
- Log body lỗi trong message của `expect` để báo cáo tự giải thích.

---

## Tổng kết & Cheat sheet / Summary & cheat sheet

| Muốn... / I want to... | Dùng / Use |
|---|---|
| Xem mọi request | `page.on('request', r => ...)` |
| Bắt lỗi HTTP 4xx/5xx nền | `page.on('response', r => r.status())` |
| Bắt lỗi mạng | `page.on('requestfailed', r => r.failure())` |
| Chờ 1 API rồi assert | `const p = page.waitForResponse(pred); await action; await p` |
| Kiểm tra body UI gửi | `page.waitForRequest(pred)` → `req.postDataJSON()` |
| Trả dữ liệu giả | `route.fulfill({ status, json })` |
| Sửa header request | `route.continue({ headers })` |
| Chặn / giả mất mạng | `route.abort('internetdisconnected')`, `context.setOffline(true)` |
| Sửa 1 phần dữ liệu thật | `const r = await route.fetch(); await route.fulfill({ response: r, json })` |
| Dữ liệu cố định từ file ghi | `page.routeFromHAR(file, { url, update })` |
| Mock 1 lần | `page.route(url, h, { times: 1 })` |
| Gỡ mock | `page.unroute(url, h)`, `page.unrouteAll()` |
| Nhường handler khác | `route.fallback()` |
| Setup/cleanup nhanh | fixture `request` / API client + fixture teardown |

🔑 **3 điều phải nhớ / 3 things to remember**
1. **Đăng ký trước, hành động sau** — `route` và `waitFor*` luôn đặt *trước* thao tác gây request.
2. **Mỗi route kết thúc đúng 1 lần** — `fulfill` / `continue` / `abort` / `fallback`.
3. **API để chuẩn bị, UI để kiểm tra, API để dọn dẹp** — và luôn dùng dữ liệu duy nhất.

## Bài tập & Phỏng vấn / Practice & interview

- 👉 [5. Thực hành / Practice — `bai-tap.md`](./bai-tap.md)
- 👉 [6. Kiểm tra kiến thức / Interview — `phong-van.md`](./phong-van.md)
