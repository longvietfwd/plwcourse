# Bài 9 (Phần A) — Assertion và Auto-Waiting / Assertions and Auto-Waiting

> Chào em! Ở bài 8 em đã biết viết một test Playwright: mở trang, điền form, bấm nút. Nhưng một test **chỉ thao tác mà không kiểm tra** thì chưa phải là test thật. Bài này dạy em hai "siêu năng lực" quan trọng nhất của Playwright:
> 1. **Assertion** — cách kiểm tra kết quả (đúng hay sai).
> 2. **Auto-Waiting** — cách Playwright *tự chờ* để test không bị "lúc pass lúc fail" (flaky).
>
> *In this lesson you will learn how to verify results with assertions and how Playwright waits automatically so your tests are stable.*

Trang luyện tập / Practice sites:
- CRM (Perfex CRM): `https://crm.anhtester.com` — trang đăng nhập `/admin/authentication`.
- Book Management (React SPA + REST API): `https://book.anhtester.com` — API công khai `GET /api/book?limit=...`.

Thông tin đăng nhập CRM **luôn** đọc từ biến môi trường `process.env.CRM_USER` và `process.env.CRM_PASSWORD` (file `.env`), không bao giờ viết thẳng vào code.
*Credentials always come from environment variables, never hard-coded.*

---

## Mục lục / Table of contents

1. [Assertion là gì và vì sao test phải có Assertion / What is an assertion and why every test needs one](#1-assertion-là-gì-và-vì-sao-test-phải-có-assertion--what-is-an-assertion)
2. [expect thông thường — kiểm tra một giá trị đã có / Generic (non-retrying) assertions](#2-expect-thông-thường--kiểm-tra-một-giá-trị-đã-có--generic-non-retrying-assertions)
3. [Web-First Assertion — tự chờ đến khi đúng / Web-first (auto-retrying) assertions](#3-web-first-assertion--tự-chờ-đến-khi-đúng--web-first-auto-retrying-assertions)
4. [Thực hành Assertion trên trang đăng nhập CRM / Practice: assertions on the CRM login page](#4-thực-hành-assertion-trên-trang-đăng-nhập-crm--practice-crm-login)
5. [Soft Assertion, expect.poll và toPass / Soft assertions, expect.poll and toPass](#5-soft-assertion-expectpoll-và-topass--soft-assertions-expectpoll-and-topass)
6. [Auto-Waiting — Playwright tự kiểm gì trước khi thao tác / Actionability checks](#6-auto-waiting--playwright-tự-kiểm-gì-trước-khi-thao-tác--actionability-checks)
7. [Timeout — Playwright chờ bao lâu? / How long does Playwright wait?](#7-timeout--playwright-chờ-bao-lâu--how-long-does-playwright-wait)
8. [waitUntil khi mở trang và cách chờ sau khi bấm / waitUntil and waiting after a click](#8-waituntil-khi-mở-trang-và-cách-chờ-sau-khi-bấm--waituntil-and-waiting-after-a-click)
9. [Flaky Test — nguyên nhân và cách tránh / Flaky tests: causes and cures](#9-flaky-test--nguyên-nhân-và-cách-tránh--flaky-tests-causes-and-cures)
10. [Thực hành tổng hợp trên Book SPA và CRM / Combined practice on Book SPA and CRM](#10-thực-hành-tổng-hợp-trên-book-spa-và-crm--combined-practice)
11. [Tổng kết / Summary](#11-tổng-kết--summary)

---

## 1. Assertion là gì và vì sao test phải có Assertion / What is an assertion

### 1.1 Kiến thức nền tảng / Foundations

**Assertion (khẳng định / phép kiểm tra)** là một câu lệnh nói rằng: *"Tại thời điểm này, điều X **phải** đúng. Nếu không đúng → đánh dấu test FAIL."*
*An assertion is a statement that something must be true; if it is not, the test fails.*

**Ví dụ đời thường / Daily-life analogy:** Em đi chợ mua 2 kg gạo. "Thao tác" là đưa tiền, nhận túi gạo. "Assertion" là **đặt túi lên cân và kiểm tra có đúng 2 kg không**. Nếu em không cân, em chỉ *hy vọng* là đúng — người bán có thể đưa thiếu mà em không biết.

Trong Automation Testing cũng vậy:

| Test KHÔNG có assertion / Without assertion | Test CÓ assertion / With assertion |
|---|---|
| Chỉ chứng minh "các bước chạy không bị lỗi JavaScript" | Chứng minh "ứng dụng **cho ra kết quả đúng**" |
| Đăng nhập sai mật khẩu vẫn PASS (vì nút Login vẫn bấm được) | Đăng nhập sai → kiểm tra có thông báo lỗi, URL không đổi |
| Báo cáo xanh nhưng bug lọt lên production | Bug bị phát hiện ngay |

Một test tốt luôn có 3 phần — mô hình **AAA**:
*A good test has three parts — the AAA pattern:*

| Phần / Part | Ý nghĩa / Meaning | Ví dụ CRM |
|---|---|---|
| **Arrange** (Chuẩn bị) | Mở trang, chuẩn bị dữ liệu | `page.goto('/admin/authentication')` |
| **Act** (Hành động) | Thao tác của người dùng | điền email, mật khẩu, bấm Login |
| **Assert** (Kiểm tra) | So sánh kết quả thực tế với mong đợi | URL là `/admin/`, title chứa "Dashboard" |

**Phân biệt với khái niệm dễ nhầm / Don't confuse with:**

| Khái niệm | Là gì | Có làm test FAIL không? |
|---|---|---|
| `expect(...)` (assertion) | Kiểm tra điều kiện | ✅ Có — fail ngay (hoặc cuối test nếu là soft) |
| `console.log(...)` | In ra màn hình để xem | ❌ Không — chỉ để debug |
| `if (...) {...}` | Rẽ nhánh logic | ❌ Không — test vẫn PASS dù điều kiện sai |
| `locator.isVisible()` | Hỏi "đang hiển thị không?" → trả `true/false` ngay | ❌ Không — chỉ trả giá trị, không chờ, không fail |
| `page.waitForURL()` | Chờ URL khớp | ⚠️ Có fail khi hết timeout, nhưng mục đích là *đồng bộ*, không phải *kiểm tra* |

Trong Playwright Test, assertion được viết bằng hàm `expect` import từ `@playwright/test`. Có **hai nhóm** lớn — đây là điều quan trọng nhất của bài:
*Playwright has two families of assertions:*

1. **Generic assertions** (`expect(value)`) — kiểm tra một giá trị **đã có sẵn**, chạy **một lần**.
2. **Web-first assertions** (`expect(locator)` / `expect(page)`) — **tự chờ và thử lại** cho đến khi đúng hoặc hết timeout.

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
expect(actual).matcher(expected);
//     ^ giá trị thực tế    ^ giá trị mong đợi
//            ^ hàm so sánh (toBe, toHaveText, ...)
```

Giải thích từng phần / Part by part:
1. `expect(actual)` — "Tôi mong đợi rằng giá trị này..." — bọc giá trị thực tế (actual).
2. `.matcher` — cách so sánh: `toBe` (bằng), `toContain` (chứa), `toBeVisible` (hiển thị)...
3. `(expected)` — giá trị mong đợi.
4. Thêm `.not` để đảo ngược: `expect(x).not.toBe(0)`.
5. Với web-first assertion phải có `await` phía trước: `await expect(locator).toBeVisible()`.

**Ví dụ 1 (đơn giản) — test không có assertion vs có assertion:**

```ts
import { test, expect } from '@playwright/test';

// ❌ Test "giả": luôn PASS, không chứng minh được gì
test('login without assertion', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill('wrong@example.com');
  await page.getByLabel('Password').fill('wrong-password');
  await page.getByRole('button', { name: 'Login' }).click();
  // Không kiểm tra gì → PASS dù đăng nhập thất bại!
});
```

| Dòng | Giải thích |
|---|---|
| 1 | Import `test` (khai báo test) và `expect` (assertion). |
| 4 | Mở trang đăng nhập. |
| 5–6 | Điền email/mật khẩu sai (dữ liệu giả, không phải tài khoản thật). |
| 7 | Bấm nút Login. |
| 8 | Không có `expect` → test **PASS** dù đăng nhập thất bại. |

Kết quả / Result: `✓ login without assertion` — **xanh nhưng vô nghĩa**.

**Ví dụ 2 (trung bình) — thêm một assertion:**

```ts
test('invalid login stays on login page', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill(`invalid_${Date.now()}@example.com`);
  await page.getByLabel('Password').fill('wrong-password');
  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page).toHaveURL(/\/admin\/authentication/); // Assert
});
```

1. Dòng 3: email duy nhất nhờ `Date.now()` — không đụng tài khoản của ai.
2. Dòng 7: khẳng định URL vẫn là trang đăng nhập. Nếu app lỗi và cho vào Dashboard → test FAIL → phát hiện bug bảo mật.

Kết quả / Result: `✓ invalid login stays on login page`.

**Ví dụ 3 (nâng cao) — nhiều assertion theo AAA:**

```ts
test('valid login opens dashboard', async ({ page }) => {
  // Arrange
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();

  // Act
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();

  // Assert
  await expect(page).toHaveURL('https://crm.anhtester.com/admin/');
  await expect(page).toHaveTitle(/Dashboard/);
});
```

1. Dòng 4: assertion "tiền điều kiện" (precondition) — chắc chắn đang ở đúng trang trước khi thao tác.
2. Dòng 7–8: dấu `!` (non-null assertion của TypeScript) báo rằng biến môi trường chắc chắn có giá trị.
3. Dòng 12–13: kiểm tra *kết quả nghiệp vụ*: URL và title.

Kết quả / Result: `✓ valid login opens dashboard (2.1s)`. Nếu sai mật khẩu trong `.env`:
```
Error: expect(page).toHaveURL(expected) failed
Expected: "https://crm.anhtester.com/admin/"
Received: "https://crm.anhtester.com/admin/authentication"
Timeout: 5000ms
```

### 1.3 Ứng dụng thực tế trong Playwright / Real-world usage

Trong dự án thật, Page Object chứa **locator và hành động**, còn **test chứa assertion** (đa số team theo quy ước này để test đọc như một kịch bản nghiệp vụ).
*Page objects hold locators and actions; tests hold the assertions.*

```ts
// pages/LoginPage.ts
import { type Page, type Locator } from '@playwright/test';

export class LoginPage {
  readonly heading: Locator;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;

  constructor(private readonly page: Page) {
    this.heading = page.getByRole('heading', { name: 'Login' });
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}
```

❌ **Code chưa tốt / Bad:**
```ts
test('login', async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  console.log('Login done!'); // chỉ in log, không kiểm tra
});
```
Vì sao chưa tốt: `console.log` không bao giờ làm test fail → test luôn xanh.

✅ **Code tốt / Good:**
```ts
test('login', async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await expect(page).toHaveURL(/\/admin\/$/);
  await expect(page).toHaveTitle(/Dashboard/);
});
```
Vì sao tốt: có assertion về kết quả nghiệp vụ; nếu đăng nhập hỏng → test đỏ ngay.

### 1.4 Best Practices

- **Lỗi người mới #1:** test không có `expect`. → Mỗi test phải có ít nhất một assertion về **kết quả** (không phải chỉ về bước trung gian).
- **Lỗi người mới #2:** dùng `if` thay assertion:
  ```ts
  // ❌ Sai: nếu không hiển thị, test vẫn PASS
  if (await page.getByText('Dashboard').isVisible()) console.log('OK');
  // ✅ Đúng
  await expect(page.getByText('Dashboard').first()).toBeVisible();
  ```
- **Senior để ý:** assertion có kiểm tra **đúng thứ người dùng quan tâm** không? (Ví dụ: sau khi lưu customer → kiểm tra customer xuất hiện trong danh sách, chứ không chỉ "nút Save đã bấm được").
- **Bảo trì:** đừng assert quá nhiều chi tiết không liên quan (CSS màu, toàn bộ HTML) → test giòn (brittle), hỏng mỗi khi UI đổi nhỏ.

---

## 2. expect thông thường — kiểm tra một giá trị đã có / Generic (non-retrying) assertions

### 2.1 Kiến thức nền tảng / Foundations

**Generic assertion** (assertion thông thường / không thử lại) so sánh một **giá trị JavaScript đã có trong tay** (số, chuỗi, mảng, object). Nó chạy **đúng một lần**, **không chờ**, **không cần `await`**.
*A generic assertion checks a value you already have. It runs once, does not wait, and needs no `await`.*

**Ví dụ đời thường:** Em đã có tờ hóa đơn trong tay. Em đọc con số trên đó và so với số tiền mong đợi. Tờ giấy không thay đổi nữa → đọc một lần là đủ.

Dùng khi nào? Khi giá trị **không còn thay đổi**: kết quả một phép tính, dữ liệu JSON từ API đã nhận xong, một chuỗi đã lấy về.

| Matcher | Ý nghĩa | Ví dụ |
|---|---|---|
| `toBe(v)` | Bằng tuyệt đối (`Object.is`) — dùng cho số, chuỗi, boolean | `expect(status).toBe(200)` |
| `toEqual(obj)` | Bằng theo **nội dung** (so sâu) — dùng cho object/array | `expect(user).toEqual({ id: 1 })` |
| `toStrictEqual(obj)` | Như `toEqual` nhưng chặt hơn (cả `undefined`, class) | |
| `toContain(x)` | Mảng chứa phần tử / chuỗi chứa chuỗi con | `expect(url).toContain('/admin')` |
| `toMatch(re)` | Chuỗi khớp regex | `expect(title).toMatch(/Dashboard/)` |
| `toHaveLength(n)` | Độ dài mảng/chuỗi | `expect(list).toHaveLength(1)` |
| `toBeTruthy()` / `toBeFalsy()` | Giá trị "truthy"/"falsy" | `expect(token).toBeTruthy()` |
| `toBeGreaterThan(n)` | Lớn hơn | `expect(total).toBeGreaterThan(0)` |
| `toHaveProperty(k)` | Object có thuộc tính | `expect(body).toHaveProperty('list')` |
| `toMatchObject(o)` | Object chứa **một phần** các trường | `expect(book).toMatchObject({ id: 5 })` |
| `toBeDefined()` / `toBeNull()` | Có định nghĩa / là null | |

**`toBe` vs `toEqual` — hay nhầm nhất / most confused:**

```ts
expect({ a: 1 }).toBe({ a: 1 });    // ❌ FAIL: hai object khác nhau trong bộ nhớ
expect({ a: 1 }).toEqual({ a: 1 }); // ✅ PASS: cùng nội dung
```

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — số và chuỗi:**

```ts
import { test, expect } from '@playwright/test';

test('generic basics', () => {
  const price = 100 * 2;
  const pageName = 'Dashboard - CRM';

  expect(price).toBe(200);
  expect(pageName).toContain('Dashboard');
  expect(pageName).not.toMatch(/Login/);
});
```

| Dòng | Giải thích |
|---|---|
| 3 | Test không cần `page` nên không khai báo fixture — vẫn hợp lệ. |
| 4–5 | Tạo giá trị đã có sẵn. |
| 7 | `toBe` so sánh số chính xác → PASS. |
| 8 | `toContain` kiểm tra chuỗi con. |
| 9 | `.not.toMatch` — chuỗi **không** khớp regex `/Login/`. |

Kết quả: `✓ generic basics (2ms)` — rất nhanh vì không có trình duyệt, không chờ.

**Ví dụ 2 (trung bình) — giá trị lấy từ trang:**

```ts
test('read title then compare', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  const title = await page.title();   // lấy giá trị 1 lần
  expect(title.length).toBeGreaterThan(0);
  expect(typeof title).toBe('string');
});
```

1. Dòng 3: `page.title()` trả về chuỗi **tại thời điểm đó** → đã thành "giá trị có sẵn".
2. Dòng 4–5: generic assertion trên chuỗi đó, **không** chờ.
3. ⚠️ Lưu ý: nếu title còn đang thay đổi (SPA cập nhật title sau), cách này có thể flaky → nên dùng `await expect(page).toHaveTitle(...)` (mục 3).

Kết quả: `✓ read title then compare`.

**Ví dụ 3 (nâng cao) — dữ liệu JSON từ API Book:**

```ts
test('book API returns a list', async ({ request }) => {
  const response = await request.get('https://book.anhtester.com/api/book?limit=1');
  expect(response.status()).toBe(200);

  const body = await response.json();
  expect(body).toHaveProperty('list');
  expect(Array.isArray(body.list)).toBe(true);
  expect(body.list.length).toBeLessThanOrEqual(1);
});
```

| Dòng | Giải thích |
|---|---|
| 1 | Fixture `request` gửi HTTP request không cần mở trình duyệt. |
| 2 | Gọi API công khai `GET /api/book?limit=1`. |
| 3 | Status code là số đã có → generic `toBe(200)`. |
| 5 | Parse JSON. Dữ liệu đã nhận xong, không còn đổi. |
| 6 | Response có dạng `{ "list": [...], ... }`. |
| 7–8 | `list` là mảng, và vì `limit=1` nên có tối đa 1 phần tử. |

Kết quả: `✓ book API returns a list (350ms)`.

> 💡 Playwright còn có `await expect(response).toBeOK()` — kiểm tra status trong khoảng 200–299 và in thêm log khi fail. *`toBeOK()` is a handy matcher for API responses.*

### 2.3 Ứng dụng thực tế trong Playwright / Real-world usage

Generic assertion rất hợp để kiểm tra **dữ liệu** trong POM hoặc API helper:

```ts
// api/BookApi.ts
import { type APIRequestContext, expect } from '@playwright/test';

export class BookApi {
  constructor(private readonly request: APIRequestContext) {}

  async listBooks(limit = 5) {
    const res = await this.request.get(`https://book.anhtester.com/api/book?limit=${limit}`);
    await expect(res).toBeOK();               // fail sớm, thông báo rõ
    const body = await res.json();
    return body.list as Array<Record<string, unknown>>;
  }
}
```

❌ **Bad — dùng generic assertion cho phần tử UI đang thay đổi:**
```ts
await page.getByRole('button', { name: 'Login' }).click();
expect(page.url()).toBe('https://crm.anhtester.com/admin/'); // đọc URL NGAY → có thể vẫn là trang login
```
Vì sao: sau khi bấm, trình duyệt cần thời gian chuyển trang. `page.url()` đọc ngay lập tức → lúc pass lúc fail.

✅ **Good:**
```ts
await page.getByRole('button', { name: 'Login' }).click();
await expect(page).toHaveURL('https://crm.anhtester.com/admin/'); // tự chờ tối đa 5s
```

### 2.4 Best Practices

- **Quy tắc vàng / Golden rule:** *Giá trị đã có sẵn → generic. Thứ trên trang web (có thể còn đổi) → web-first.*
- ❌ `expect(await locator.textContent()).toBe('Login')` → ✅ `await expect(locator).toHaveText('Login')`.
- ❌ `expect(await locator.count()).toBe(3)` → ✅ `await expect(locator).toHaveCount(3)`.
- Dùng `toEqual`/`toMatchObject` cho object, **không** dùng `toBe`.
- Senior để ý: khi assert số liệu từ API trên môi trường demo dùng chung (dữ liệu người khác thay đổi liên tục), **đừng** assert con số cứng như `toHaveLength(37)` → assert *hình dạng* (shape) và *quy tắc* (`<= limit`, `> 0`).

---

## 3. Web-First Assertion — tự chờ đến khi đúng / Web-first (auto-retrying) assertions

### 3.1 Kiến thức nền tảng / Foundations

**Web-first assertion** là assertion nhận vào một `Locator` hoặc `Page` (hoặc `APIResponse`), và **tự động thử lại (retry)** liên tục cho đến khi điều kiện đúng, hoặc hết thời gian chờ (mặc định **5 giây**).
*A web-first assertion takes a locator or page and keeps retrying until the condition passes or the timeout (default 5 s) expires.*

**Ví dụ đời thường:** Em đứng chờ xe buýt số 09. Em không nhìn **một lần** rồi kết luận "không có xe → xe hỏng rồi". Em **nhìn liên tục** trong 5 phút; xe đến lúc nào thì đi lúc đó. Hết 5 phút không thấy mới kết luận "có vấn đề".

Vì sao cần? Ứng dụng web hiện đại là **bất đồng bộ (asynchronous)**: bấm nút → gửi request → chờ server → React vẽ lại giao diện. Không ai biết chính xác mất bao lâu (50ms hay 2s). Web-first assertion giải quyết bằng cách **chờ thông minh**: đúng sớm thì đi tiếp sớm, chậm thì chờ thêm.

| | Generic `expect(value)` | Web-first `await expect(locator)` |
|---|---|---|
| Đầu vào | Giá trị JS (string, number...) | `Locator`, `Page`, `APIResponse` |
| Chờ / Retry | ❌ Không | ✅ Có, đến khi đúng hoặc timeout |
| `await` | Không cần | **Bắt buộc** |
| Timeout | Không có | Mặc định 5000ms (`expect.timeout`) |
| Thông báo lỗi | Expected vs Received | Có thêm *call log* (các lần thử) |
| Dùng cho | Dữ liệu tính toán, JSON API | Mọi thứ trên giao diện |

**Các matcher web-first hay dùng / Common web-first matchers:**

| Matcher | Kiểm tra |
|---|---|
| `toBeVisible()` / `toBeHidden()` | Phần tử hiển thị / ẩn (hoặc không tồn tại) |
| `toBeEnabled()` / `toBeDisabled()` | Có thể thao tác / bị vô hiệu |
| `toBeChecked()` | Checkbox/radio đã chọn |
| `toBeEditable()` | Ô nhập có thể sửa |
| `toBeFocused()` | Đang được focus |
| `toBeAttached()` | Có trong DOM (dù có thể không hiển thị) |
| `toHaveText(t)` | Text **khớp toàn bộ** (chuỗi hoặc regex; với mảng → từng phần tử) |
| `toContainText(t)` | Text **chứa** chuỗi con |
| `toHaveValue(v)` | Giá trị của input |
| `toHaveAttribute(name, v)` | Thuộc tính HTML |
| `toHaveClass(c)` / `toContainClass(c)` | Class CSS |
| `toHaveCount(n)` | Số phần tử mà locator tìm được |
| `toHaveCSS(prop, v)` | Giá trị CSS tính toán |
| `toHaveAccessibleName(n)` | Tên truy cập (accessibility) |
| `toHaveURL(u)` (page) | URL trang |
| `toHaveTitle(t)` (page) | Tiêu đề tab |
| `toHaveScreenshot()` | So sánh ảnh chụp (visual) |
| `toBeOK()` (response) | Status 2xx |

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
await expect(locatorOrPage).matcher(expected, { timeout: 10_000 });
// ^ await bắt buộc   ^ Locator/Page   ^ matcher     ^ tuỳ chọn: chờ tối đa 10s cho riêng dòng này
```

**Bên trong nó làm gì? / What happens inside?**
1. Tìm phần tử theo locator (locator là "công thức tìm", được đánh giá lại mỗi lần thử).
2. Kiểm tra điều kiện.
3. Nếu sai → chờ một chút → quay lại bước 1.
4. Đúng → resolve, test chạy tiếp. Hết timeout → ném lỗi kèm call log.

**Ví dụ 1 (đơn giản) — kiểm tra trang login hiển thị đúng:**

```ts
import { test, expect } from '@playwright/test';

test('login page shows form', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');

  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
  await expect(page.getByLabel('Email Address')).toBeEditable();
  await expect(page.getByRole('button', { name: 'Login' })).toBeEnabled();
  await expect(page.getByRole('link', { name: 'Forgot Password?' }))
    .toHaveAttribute('href', /forgot_password/);
});
```

| Dòng | Giải thích |
|---|---|
| 6 | Heading "Login" hiển thị. |
| 7 | Ô Email cho phép nhập. |
| 8 | Nút Login không bị disabled. |
| 9–10 | Link "Forgot Password?" có `href` chứa `forgot_password` (regex → khớp một phần). |

Kết quả: `✓ login page shows form (1.3s)`.

**Ví dụ 2 (trung bình) — `toHaveValue`, `toBeChecked`, `.not`:**

```ts
test('fill and verify inputs', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  const email = page.getByLabel('Email Address');
  const remember = page.getByLabel('Remember me');

  await email.fill('student@example.com');
  await expect(email).toHaveValue('student@example.com');

  await expect(remember).not.toBeChecked();
  await remember.check();
  await expect(remember).toBeChecked();
});
```

1. Dòng 3–4: lưu locator vào biến — locator là "lazy" (lười), chưa tìm gì cho đến khi dùng.
2. Dòng 7: giá trị ô input đúng như đã điền.
3. Dòng 9: `.not.toBeChecked()` — cũng **chờ** cho đến khi checkbox *không* được chọn.
4. Dòng 10–11: check rồi khẳng định đã check.

Kết quả: `✓ fill and verify inputs`.

**Ví dụ 3 (nâng cao) — chứng minh "tự chờ" bằng `page.setContent`:**

> Trang CRM không có phần tử nào xuất hiện trễ một cách có kiểm soát, nên thầy dùng `page.setContent(...)` với HTML nhỏ để minh hoạ.
> *The practice sites don't have a controllable delayed element, so we use inline HTML.*

```ts
test('web-first assertion waits for delayed text', async ({ page }) => {
  await page.setContent(`
    <button onclick="setTimeout(() => {
      document.querySelector('#msg').textContent = 'Saved!';
    }, 1500)">Save</button>
    <p id="msg">Saving...</p>
  `);

  await page.getByRole('button', { name: 'Save' }).click();

  // ❌ Generic: đọc ngay → "Saving..." → FAIL
  // expect(await page.locator('#msg').textContent()).toBe('Saved!');

  // ✅ Web-first: thử lại đến khi đúng (~1.5s)
  await expect(page.locator('#msg')).toHaveText('Saved!');
});
```

| Dòng | Giải thích |
|---|---|
| 2–7 | Trang giả: bấm Save → 1.5 giây sau text đổi thành "Saved!". |
| 9 | Bấm nút. |
| 12 | Nếu dùng generic → đọc text ngay lập tức = "Saving..." → FAIL. |
| 15 | Web-first: thử ~ mỗi vài trăm ms, sau ~1.5s thấy "Saved!" → PASS. |

Kết quả: `✓ web-first assertion waits for delayed text (1.6s)`.

**`toHaveText` vs `toContainText`:**

```ts
// <p id="msg">  Saved!  </p>
await expect(msg).toHaveText('Saved!');      // ✅ (khoảng trắng đầu/cuối được chuẩn hoá)
await expect(msg).toHaveText('Saved');       // ❌ phải khớp toàn bộ
await expect(msg).toContainText('Save');     // ✅ chỉ cần chứa
await expect(msg).toHaveText(/saved/i);      // ✅ regex, không phân biệt hoa thường
```

### 3.3 Ứng dụng thực tế trong Playwright / Real-world usage

Kết hợp POM: Page Object có thể cung cấp **phương thức assertion có tên nghiệp vụ** (business-level) khi assertion được dùng lặp lại nhiều nơi.

```ts
// pages/DashboardPage.ts
import { type Page, expect } from '@playwright/test';

export class DashboardPage {
  constructor(private readonly page: Page) {}

  readonly sideMenu = () => this.page.locator('#side-menu');

  async expectLoaded() {
    await expect(this.page).toHaveURL(/\/admin\/$/);
    await expect(this.page).toHaveTitle(/Dashboard/);
    await expect(this.sideMenu().getByRole('link', { name: 'Customers' })).toBeVisible();
  }
}
```

❌ **Bad:**
```ts
const visible = await page.getByRole('link', { name: 'Customers' }).isVisible();
expect(visible).toBe(true);   // isVisible() KHÔNG chờ → flaky
```

✅ **Good:**
```ts
await expect(page.getByRole('link', { name: 'Customers' })).toBeVisible();
```
Vì sao: `isVisible()` trả kết quả **ngay lúc gọi**; nếu menu đang render thì nhận `false` → fail oan. `toBeVisible()` chờ tối đa 5s.

### 3.4 Best Practices

- **Quên `await`** là lỗi số 1:
  ```ts
  expect(page.getByText('Saved')).toBeVisible();        // ❌ không await → Promise bị bỏ rơi, test có thể PASS sai
  await expect(page.getByText('Saved')).toBeVisible();  // ✅
  ```
  Bật ESLint rule `@typescript-eslint/no-floating-promises` hoặc `playwright/missing-playwright-await` để bắt lỗi này.
- **Không "trộn"** `await locator.textContent()` + generic. Luôn ưu tiên matcher web-first tương ứng.
- **Assert danh sách** bằng `toHaveText([...])` / `toHaveCount(n)` thay vì vòng lặp `for` + `nth(i)`.
- Senior để ý: **thông báo lỗi tự mô tả** — thêm message: `await expect(locator, 'Customer row should appear after save').toBeVisible()`.
- Tăng timeout **cho riêng dòng chậm** (`{ timeout: 15_000 }`) thay vì tăng toàn bộ.

---

## 4. Thực hành Assertion trên trang đăng nhập CRM / Practice: CRM login

### 4.1 Kiến thức nền tảng / Foundations

Trang đăng nhập là "cửa chính" của ứng dụng — kịch bản kinh điển để luyện assertion. Ta kiểm tra 2 nhóm hành vi:
*Login is the classic place to practise assertions: one positive and several negative cases.*

| Loại test / Test type | Kịch bản | Kỳ vọng / Expected |
|---|---|---|
| **Positive** (tích cực) | Email + mật khẩu đúng | URL `https://crm.anhtester.com/admin/`, title chứa "Dashboard", menu bên trái hiện |
| **Negative** (tiêu cực) | Mật khẩu sai | Vẫn ở `/admin/authentication`, hiện thông báo lỗi |
| **Negative** | Để trống | Hiện lỗi "required" (validation) |

> ⚠️ Nội dung chính xác của thông báo lỗi do Perfex CRM sinh ra (thường dạng *"Invalid email or password"* hoặc *"The Email Address field is required."*). Trước khi viết assertion, em hãy mở DevTools (F12) kiểm tra lại câu chữ thật; vì vậy các ví dụ dưới dùng **regex không phân biệt hoa thường** để bớt phụ thuộc vào chi tiết.
> *Always confirm the exact error text in DevTools; regex keeps assertions resilient.*

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — đăng nhập hợp lệ / valid login:**

```ts
import { test, expect } from '@playwright/test';

test('valid login -> dashboard', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page).toHaveURL('https://crm.anhtester.com/admin/');
  await expect(page).toHaveTitle(/Dashboard/);
});
```

| Dòng | Giải thích |
|---|---|
| 4 | Mở trang login. |
| 5–6 | Đọc thông tin đăng nhập từ `.env`. |
| 7 | Bấm Login — click tự chờ nút sẵn sàng (mục 6). |
| 9 | `toHaveURL` với chuỗi → khớp **chính xác**; tự chờ việc chuyển trang. |
| 10 | `toHaveTitle` với regex → chỉ cần title *chứa* "Dashboard". |

Kết quả: `✓ valid login -> dashboard (2.4s)`.

**Ví dụ 2 (trung bình) — sai mật khẩu / invalid password:**

```ts
test('invalid password shows error', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill(`nobody_${Date.now()}@example.com`);
  await page.getByLabel('Password').fill('wrong-password-123');
  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page.getByText(/invalid email or password/i)).toBeVisible();
  await expect(page).toHaveURL(/\/admin\/authentication/);
  await expect(page).not.toHaveTitle(/Dashboard/);
});
```

1. Dòng 3: email giả duy nhất (`example.com` là tên miền dành riêng cho ví dụ).
2. Dòng 7: thông báo lỗi hiển thị — regex `/i` bỏ qua hoa/thường.
3. Dòng 8: URL vẫn là trang login (regex → khớp một phần, chấp nhận query string).
4. Dòng 9: chắc chắn **không** vào Dashboard.

Kết quả: `✓ invalid password shows error (1.8s)`.

**Ví dụ 3 (nâng cao) — data-driven negative cases:**

```ts
const invalidCases = [
  { name: 'empty email',    email: '',                               password: 'abc123', error: /email address.*required/i },
  { name: 'empty password', email: 'someone@example.com',            password: '',       error: /password.*required/i },
  { name: 'wrong password', email: `nobody_${Date.now()}@example.com`, password: 'wrong',  error: /invalid email or password/i },
];

for (const c of invalidCases) {
  test(`login fails: ${c.name}`, async ({ page }) => {
    await page.goto('https://crm.anhtester.com/admin/authentication');
    await page.getByLabel('Email Address').fill(c.email);
    await page.getByLabel('Password').fill(c.password);
    await page.getByRole('button', { name: 'Login' }).click();

    await expect(page.getByText(c.error)).toBeVisible();
    await expect(page).toHaveURL(/\/admin\/authentication/);
  });
}
```

| Dòng | Giải thích |
|---|---|
| 1–5 | Bảng dữ liệu: mỗi phần tử là một kịch bản (tên, input, regex lỗi mong đợi). |
| 7 | Vòng `for...of` tạo **3 test riêng biệt** — mỗi test có tên khác nhau trong báo cáo. |
| 9–12 | Arrange + Act giống nhau. |
| 14–15 | Assert lỗi đúng loại và vẫn ở trang login. |

Kết quả:
```
✓ login fails: empty email
✓ login fails: empty password
✓ login fails: wrong password
```
> Lưu ý: nếu ô nhập có thuộc tính HTML `required`, trình duyệt có thể **chặn submit** và hiện tooltip gốc (tooltip này **không** nằm trong DOM nên `getByText` không thấy). Khi đó hãy kiểm tra trạng thái validation của input:
> ```ts
> const emailInput = page.getByLabel('Email Address');
> const missing = await emailInput.evaluate((el: HTMLInputElement) => el.validity.valueMissing);
> expect(missing).toBe(true);                          // generic: giá trị đã đọc xong
> await expect(page).toHaveURL(/\/admin\/authentication/);
> ```
> Kiểm tra DOM thật (F12) để biết CRM dùng validation của trình duyệt hay của server.

### 4.3 Ứng dụng thực tế trong Playwright / Real-world usage (POM)

```ts
// pages/LoginPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;

  constructor(private readonly page: Page) {
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
    await expect(this.loginButton).toBeVisible();
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }

  async expectError(message: string | RegExp) {
    await expect(this.page.getByText(message)).toBeVisible();
    await expect(this.page).toHaveURL(/\/admin\/authentication/);
  }
}
```

```ts
// tests/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test.describe('CRM login', () => {
  test('valid', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveURL('https://crm.anhtester.com/admin/');
    await expect(page).toHaveTitle(/Dashboard/);
  });

  test('invalid', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(`nobody_${Date.now()}@example.com`, 'wrong');
    await loginPage.expectError(/invalid email or password/i);
  });
});
```

❌ **Bad:**
```ts
await page.locator('#wrapper > div > div:nth-child(2) > .alert').waitFor();
const text = await page.locator('.alert').innerText();
expect(text == 'Invalid email or password').toBeTruthy();
```
Vì sao: CSS selector dài phụ thuộc cấu trúc; `toBeTruthy()` trên phép so sánh cho thông báo lỗi vô dụng (`Expected: truthy, Received: false`); đọc text thủ công không retry.

✅ **Good:**
```ts
await expect(page.getByText(/invalid email or password/i)).toBeVisible();
```
Vì sao: locator theo nội dung người dùng thấy, tự chờ, thông báo lỗi rõ ràng.

### 4.4 Best Practices

- Mỗi test login nên **độc lập** (mở trang mới, không dựa vào test trước).
- Không assert **toàn bộ** câu lỗi nếu nó dài/có thể thay đổi — dùng regex phần cốt lõi.
- Với test cần đăng nhập ở **mọi** test khác, Senior dùng `storageState` (đăng nhập 1 lần, lưu cookie) thay vì login lại mỗi test — sẽ học ở Bài 10/11.
- Không bao giờ in mật khẩu ra log/screenshot: tránh `console.log(process.env.CRM_PASSWORD)`.

---

## 5. Soft Assertion, expect.poll và toPass / Soft assertions, expect.poll and toPass

### 5.1 Kiến thức nền tảng / Foundations

Ba công cụ "nâng cao" cho ba vấn đề khác nhau:

| Công cụ | Vấn đề giải quyết | Ví von đời thường |
|---|---|---|
| **`expect.soft`** (Soft assertion — kiểm tra mềm) | Muốn thấy **tất cả** lỗi trong một lần chạy, không dừng ở lỗi đầu tiên | Giáo viên chấm cả bài kiểm tra rồi mới trả, chứ không dừng ở câu sai đầu tiên |
| **`expect.poll`** (thăm dò) | Muốn **chờ một giá trị bất kỳ** (không phải locator) đổi thành đúng — ví dụ kết quả API | Cứ 1 phút gọi điện hỏi shipper "tới chưa?" cho đến khi "tới rồi" |
| **`expect(fn).toPass()`** (thử lại cả khối) | Muốn **lặp lại cả một nhóm bước + assertion** cho đến khi tất cả đều pass | Thử mở khoá cửa: cắm chìa, xoay, đẩy — không được thì làm lại cả chuỗi |

*Soft = collect failures without stopping. Poll = retry a function returning a value. toPass = retry a whole block of code until all its assertions pass.*

**Soft assertion:** khi `expect.soft` fail, test **vẫn chạy tiếp**, cuối cùng test được đánh dấu **FAIL** và liệt kê mọi lỗi.

| | `expect` (hard) | `expect.soft` |
|---|---|---|
| Fail thì | Dừng test ngay | Ghi nhận lỗi, chạy tiếp |
| Kết quả cuối | FAIL | FAIL (nếu có lỗi soft) |
| Dùng khi | Bước sau phụ thuộc bước này | Các kiểm tra độc lập (nhiều nhãn, nhiều cột) |

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
await expect.soft(locator).toHaveText('...');               // soft web-first
expect.soft(value).toBe(1);                                 // soft generic

await expect.poll(async () => computeValue(), {
  message: 'mô tả',          // thông báo khi fail
  timeout: 10_000,           // tổng thời gian chờ (mặc định = expect timeout, 5s)
  intervals: [1_000, 2_000], // khoảng cách giữa các lần thử (mặc định [100, 250, 500, 1000])
}).toBe(expected);

await expect(async () => {
  // nhiều bước + assertion
}).toPass({ timeout: 15_000, intervals: [1_000, 2_000, 5_000] });
// ⚠️ toPass mặc định timeout = 0 (không giới hạn, chỉ bị chặn bởi test timeout) → nên luôn đặt timeout
```

**Ví dụ 1 (đơn giản) — soft assertion trên trang login:**

```ts
import { test, expect } from '@playwright/test';

test('login page UI checklist', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');

  await expect.soft(page.getByRole('heading', { name: 'Login' })).toBeVisible();
  await expect.soft(page.getByLabel('Email Address')).toBeVisible();
  await expect.soft(page.getByLabel('Password')).toHaveAttribute('type', 'password');
  await expect.soft(page.getByLabel('Remember me')).not.toBeChecked();
  await expect.soft(page.getByRole('link', { name: 'Forgot Password?' })).toBeVisible();

  // Dừng sớm nếu đã có lỗi, tránh các bước sau vô nghĩa
  expect(test.info().errors).toHaveLength(0);
});
```

| Dòng | Giải thích |
|---|---|
| 6–10 | 5 kiểm tra UI độc lập; lỗi ở dòng 7 không chặn dòng 8–10. |
| 8 | Ô Password phải có `type="password"` (che ký tự) — kiểm tra bảo mật cơ bản. |
| 13 | `test.info().errors` chứa các lỗi soft đã ghi nhận → hard assert để dừng nếu có lỗi. |

Kết quả khi 2 kiểm tra sai (ví dụ giả định):
```
✘ login page UI checklist
  Error 1: expect(locator).toHaveAttribute(expected) failed ...
  Error 2: expect(locator).toBeVisible() failed ...
```

**Ví dụ 2 (trung bình) — `expect.poll` chờ API trả dữ liệu:**

```ts
test('poll book API until it returns at least one book', async ({ request }) => {
  await expect.poll(async () => {
    const res = await request.get('https://book.anhtester.com/api/book?limit=1');
    const body = await res.json();
    return body.list.length;
  }, {
    message: 'Book API should return at least 1 book',
    timeout: 10_000,
  }).toBeGreaterThan(0);
});
```

1. Dòng 2: `expect.poll` nhận một hàm async **trả về giá trị**.
2. Dòng 3–5: mỗi lần thử, gọi API và trả về số sách.
3. Dòng 7–8: thông báo lỗi dễ hiểu + chờ tối đa 10s.
4. Dòng 9: matcher áp dụng lên **giá trị trả về**; sai → gọi lại hàm theo `intervals`.

Kết quả: `✓ poll book API ... (400ms)` (pass ngay lần đầu nếu có dữ liệu).

Ứng dụng điển hình: sau khi tạo dữ liệu qua UI, **poll API** cho đến khi bản ghi xuất hiện (hệ thống xử lý bất đồng bộ, hàng đợi, index tìm kiếm...).

**Ví dụ 3 (nâng cao) — `toPass` lặp lại cả khối:**

```ts
test('toPass retries a flaky block', async ({ page }) => {
  await page.setContent(`
    <button onclick="
      const ok = Math.random() > 0.6;
      document.querySelector('#out').textContent = ok ? 'Connected' : 'Retry later';
    ">Connect</button>
    <p id="out"></p>
  `);

  await expect(async () => {
    await page.getByRole('button', { name: 'Connect' }).click();
    await expect(page.locator('#out')).toHaveText('Connected', { timeout: 1_000 });
  }).toPass({ intervals: [500, 1_000], timeout: 15_000 });
});
```

| Dòng | Giải thích |
|---|---|
| 2–8 | Trang giả lập "dịch vụ thất thường": mỗi lần bấm chỉ ~40% thành công (dùng `setContent` vì site thật không có tình huống này). |
| 10 | `expect(async () => {...})` — truyền **hàm**, không phải giá trị. |
| 11 | Bước hành động **được lặp lại** mỗi lần thử (khác `expect.poll`). |
| 12 | Assertion bên trong dùng timeout ngắn (1s) để fail nhanh → vòng thử tiếp. |
| 13 | Thử lại sau 500ms, rồi mỗi 1s; quá 15s → FAIL. |

Kết quả: `✓ toPass retries a flaky block (2.3s)`.

> ⚠️ `toPass` **không** phải để "che" bug thật. Chỉ dùng khi hệ thống **được thiết kế** là cần thử lại (eventual consistency, polling server, retry kết nối).

**So sánh nhanh / Quick comparison:**

| | Web-first `expect(locator)` | `expect.poll(fn)` | `expect(fn).toPass()` |
|---|---|---|---|
| Thử lại cái gì | Việc tìm + kiểm tra locator | Hàm trả về giá trị | Cả khối code |
| Có thao tác (click...) bên trong? | Không | Nên tránh (chỉ đọc) | Có |
| Timeout mặc định | 5s | 5s | 0 (không giới hạn) → tự đặt |

### 5.3 Ứng dụng thực tế trong Playwright / Real-world usage

Kết hợp POM + API: tạo customer qua UI trên CRM, rồi soft-assert nhiều cột của dòng kết quả.

```ts
// pages/CustomersPage.ts
import { type Page, expect } from '@playwright/test';

export class CustomersPage {
  constructor(private readonly page: Page) {}

  searchBox = () => this.page.locator('input[type="search"][aria-controls="clients"]');
  table = () => this.page.locator('table#clients');
  rowByCompany = (name: string) => this.table().getByRole('row').filter({ hasText: name });

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients');
    await expect(this.table()).toBeVisible();
  }

  async search(text: string) {
    await this.searchBox().fill(text);
  }
}
```

```ts
test('new customer row shows correct data', async ({ page }) => {
  const company = `PW Soft ${Date.now()}`;
  // ... (đăng nhập + tạo customer với Company = company, Phone = '0900000000')

  const customers = new CustomersPage(page);
  await customers.goto();
  await customers.search(company);

  const row = customers.rowByCompany(company);
  await expect(row).toHaveCount(1);                         // hard: không có dòng thì dừng
  await expect.soft(row).toContainText(company);            // soft: kiểm tra từng cột
  await expect.soft(row).toContainText('0900000000');
  await expect.soft(row.getByRole('cell')).toHaveCount(8);  // 8 cột: # | Company | ... | Date Created

  // ... cleanup: xoá customer vừa tạo
});
```

❌ **Bad — dùng soft khi bước sau phụ thuộc:**
```ts
await expect.soft(page).toHaveURL(/\/admin\/$/);    // login fail vẫn chạy tiếp...
await page.getByRole('link', { name: 'Customers' }).click(); // → lỗi khó hiểu "timeout waiting for link"
```
✅ **Good:** điều kiện tiên quyết dùng `expect` cứng; chỉ dùng soft cho kiểm tra độc lập.

❌ **Bad — tự viết vòng lặp chờ:**
```ts
for (let i = 0; i < 10; i++) {
  const res = await request.get(url);
  if ((await res.json()).list.length > 0) break;
  await page.waitForTimeout(1000);
}
```
✅ **Good:** `await expect.poll(...).toBeGreaterThan(0)` — ngắn, có timeout, có thông báo lỗi.

### 5.4 Best Practices

- Soft chỉ cho kiểm tra **độc lập**; kết thúc nhóm soft bằng `expect(test.info().errors).toHaveLength(0)` nếu phía sau còn bước quan trọng.
- `toPass`: **luôn** đặt `timeout` (hoặc cấu hình `expect: { toPass: { timeout } }` trong config).
- Assertion bên trong `toPass` nên có timeout ngắn, nếu không mỗi vòng thử có thể chờ 5s.
- `expect.poll` trả về giá trị **nhỏ, cụ thể** (số lượng, status) thay vì cả object lớn → thông báo lỗi dễ đọc.
- Senior để ý: dùng nhiều `toPass` là **mùi** (smell) — có thể app thiếu tín hiệu "đã xong" (loading spinner, status) mà test nên chờ.

---

## 6. Auto-Waiting — Playwright tự kiểm gì trước khi thao tác / Actionability checks

### 6.1 Kiến thức nền tảng / Foundations

**Auto-waiting (tự động chờ)**: trước khi thực hiện một hành động (click, fill, check...), Playwright **tự kiểm tra** phần tử đã "sẵn sàng thao tác" (actionable) chưa. Nếu chưa → chờ và kiểm lại, cho đến khi sẵn sàng hoặc hết timeout (`TimeoutError`).
*Before every action, Playwright waits until the element is actionable; otherwise it fails with a TimeoutError.*

**Ví dụ đời thường:** Người lái xe giỏi trước khi rẽ sẽ tự kiểm: đèn xanh chưa? có người qua đường không? xe có bị chắn không? Em không cần ra lệnh "hãy nhìn gương" — tài xế tự làm. Playwright là tài xế giỏi đó.

Không có auto-waiting (như Selenium thời đầu), em phải tự viết `sleep(3000)` khắp nơi → chậm và vẫn flaky.

**Các điều kiện / The checks:**

| Kiểm tra / Check | Ý nghĩa |
|---|---|
| **Visible** | Có kích thước khác 0, không `visibility:hidden`. (`display:none` → không visible; `opacity:0` **vẫn** tính là visible) |
| **Stable** | Giữ nguyên vị trí trong ít nhất 2 khung hình animation liên tiếp (không đang chạy animation/trượt) |
| **Receives Events** | Không bị phần tử khác che (overlay, popup, spinner). Điểm click thật sự trúng phần tử |
| **Enabled** | Không có `disabled` (button, input, select...) và không nằm trong `fieldset[disabled]`; không `aria-disabled="true"` |
| **Editable** | Enabled **và** không `readonly` |
| **Not Inert** | Không nằm trong vùng `inert` (ví dụ phía sau một modal dialog) |

Ngoài ra, locator phải **khớp đúng 1 phần tử** (strict mode). Khớp 2+ → lỗi ngay `strict mode violation`.

**Bảng actionability (theo tài liệu Playwright) / Actionability table:**

| Hành động / Action | Visible | Stable | Receives Events | Enabled | Editable | Not Inert |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| `check()`, `uncheck()`, `setChecked()` | ✅ | ✅ | ✅ | ✅ | – | ✅ |
| `click()`, `dblclick()`, `tap()` | ✅ | ✅ | ✅ | ✅ | – | ✅ |
| `hover()` | ✅ | ✅ | ✅ | – | – | – |
| `dragTo()` | ✅ | ✅ | ✅ | – | – | – |
| `screenshot()` | ✅ | ✅ | – | – | – | – |
| `fill()`, `clear()` | ✅ | – | – | ✅ | ✅ | ✅ |
| `selectOption()` | ✅ | – | – | ✅ | – | ✅ |
| `selectText()` | ✅ | – | – | – | – | – |
| `scrollIntoViewIfNeeded()` | – | ✅ | – | – | – | – |
| `focus()`, `blur()`, `press()`, `pressSequentially()`, `setInputFiles()`, `dispatchEvent()` | – | – | – | – | – | – |

> Các hàm "hỏi trạng thái" như `isVisible()`, `isEnabled()`, `textContent()`... **không** chờ actionability (chỉ chờ phần tử tồn tại hoặc trả về ngay). `isVisible()` trả kết quả **ngay lập tức**.

**Auto-waiting vs Web-first assertion — khác nhau thế nào?**

| | Auto-waiting (action) | Web-first assertion |
|---|---|---|
| Xảy ra khi | Gọi `click`, `fill`, ... | Gọi `await expect(locator)...` |
| Chờ điều gì | Điều kiện **có thể thao tác** cố định (bảng trên) | Điều kiện **em chỉ định** (text, count, URL...) |
| Timeout | `actionTimeout` (mặc định không giới hạn riêng → bị chặn bởi test timeout) | `expect.timeout` (mặc định 5s) |
| Mục đích | Thao tác an toàn | Xác minh kết quả |

### 6.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — nút bị disabled rồi enabled:**

```ts
import { test, expect } from '@playwright/test';

test('click waits until enabled', async ({ page }) => {
  await page.setContent(`
    <button id="pay" disabled onclick="this.textContent='Paid'">Pay</button>
    <script>setTimeout(() => document.getElementById('pay').disabled = false, 1000)</script>
  `);

  await page.getByRole('button', { name: 'Pay' }).click(); // tự chờ ~1s cho Enabled
  await expect(page.getByRole('button', { name: 'Paid' })).toBeVisible();
});
```

1. Dòng 4–7: nút bắt đầu ở trạng thái `disabled`, sau 1s được bật.
2. Dòng 9: `click()` thấy nút chưa Enabled → **chờ**, không cần `waitForTimeout`.
3. Dòng 10: assert kết quả.

Kết quả: `✓ click waits until enabled (1.1s)`.

**Ví dụ 2 (trung bình) — overlay che nút (Receives Events):**

```ts
test('click waits for overlay to disappear', async ({ page }) => {
  await page.setContent(`
    <div id="overlay" style="position:fixed;inset:0;background:#0005">Loading...</div>
    <button onclick="this.textContent='Done'">Submit</button>
    <script>setTimeout(() => document.getElementById('overlay').remove(), 1200)</script>
  `);

  await page.getByRole('button', { name: 'Submit' }).click();
  await expect(page.getByRole('button', { name: 'Done' })).toBeVisible();
});
```

| Dòng | Giải thích |
|---|---|
| 3 | Lớp phủ (overlay) phủ toàn màn hình — giống spinner "Loading..." thường gặp. |
| 5 | Sau 1.2s overlay bị gỡ. |
| 8 | Playwright phát hiện điểm click trúng `#overlay` chứ không phải button → chờ và thử lại. Call log sẽ ghi: `<div id="overlay"> intercepts pointer events — retrying click action`. |

Kết quả: `✓ click waits for overlay to disappear (1.3s)`.

**Ví dụ 3 (nâng cao) — strict mode và `trial`:**

```ts
test('strict mode and trial click', async ({ page }) => {
  await page.setContent(`
    <button>Save</button>
    <button>Save</button>
  `);

  // ❌ 2 nút trùng tên → strict mode violation (fail ngay, không chờ)
  // await page.getByRole('button', { name: 'Save' }).click();

  const firstSave = page.getByRole('button', { name: 'Save' }).first();
  await firstSave.click({ trial: true });  // chỉ kiểm actionability, KHÔNG click thật
  await firstSave.click();
  await expect(page.getByRole('button', { name: 'Save' })).toHaveCount(2);
});
```

1. Dòng 3–4: hai nút cùng tên.
2. Dòng 8: nếu chạy sẽ lỗi `strict mode violation: getByRole('button', { name: 'Save' }) resolved to 2 elements`.
3. Dòng 10: `.first()` chọn phần tử đầu (trong dự án thật nên thu hẹp bằng vùng cha thay vì `.first()`).
4. Dòng 11: `trial: true` — chạy toàn bộ kiểm tra actionability nhưng không thực hiện click (hữu ích để debug).
5. Dòng 13: `toHaveCount` không bị strict mode (đếm nhiều phần tử là hợp lệ).

Kết quả: `✓ strict mode and trial click`.

### 6.3 Ứng dụng thực tế trong Playwright / Real-world usage

Trên CRM, dropdown **bootstrap-select** (Country) là phần tử tuỳ biến: `<select>` gốc bị ẩn, người dùng thấy một button. Hiểu actionability giúp em chọn đúng cách:

```ts
// pages/NewCustomerPage.ts
import { type Page, expect } from '@playwright/test';

export class NewCustomerPage {
  constructor(private readonly page: Page) {}

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients/client');
    await expect(this.page.locator('#company')).toBeEditable();
  }

  async selectCountry(country: string) {
    await this.page.locator('button[data-id="country"]').click();   // nút hiển thị của bootstrap-select
    await this.page.getByRole('option', { name: country, exact: true }).click(); // kiểm tra role trong DOM thật
  }
}
```

❌ **Bad:**
```ts
await page.locator('#country').selectOption('Vietnam');      // <select> gốc bị ẩn → selectOption chờ Visible → Timeout
await page.locator('#country').selectOption('Vietnam', { force: true }); // ép bỏ qua kiểm tra → người dùng thật không làm được vậy
```
Vì sao: `selectOption` yêu cầu **Visible**. `force: true` bỏ qua actionability → test pass nhưng không phản ánh hành vi người dùng, có thể che bug.

✅ **Good:** thao tác như người dùng: bấm nút dropdown hiển thị rồi chọn option (code POM ở trên).

### 6.4 Best Practices

- **Không** thêm `waitForTimeout`/`waitForSelector` trước `click()` — click đã tự chờ.
  ```ts
  await page.waitForTimeout(2000);           // ❌
  await page.waitForSelector('#btn');        // ❌ thừa
  await page.locator('#btn').click();        // ✅ đủ
  ```
- `force: true` là **phương án cuối cùng**, phải có comment giải thích lý do.
- Đọc **call log** khi fail: nó cho biết kiểm tra nào chưa đạt (`element is not enabled`, `element is not visible`, `... intercepts pointer events`).
- Senior: auto-waiting **không** chờ dữ liệu nghiệp vụ (ví dụ bảng đã load đủ dòng). Hãy chờ bằng web-first assertion (`toHaveCount`, `toContainText`) trước khi đọc dữ liệu.

---

## 7. Timeout — Playwright chờ bao lâu? / How long does Playwright wait?

### 7.1 Kiến thức nền tảng / Foundations

**Timeout** là giới hạn thời gian tối đa cho một việc chờ. Hết giờ mà điều kiện chưa đạt → lỗi `TimeoutError` / test FAIL.
*A timeout is the maximum time Playwright will wait before giving up.*

**Ví dụ đời thường:** Hẹn bạn 7h tối. Em chờ tối đa 30 phút (timeout). Không có timeout → em đứng chờ mãi mãi (test treo CI cả đêm). Timeout quá ngắn (1 phút) → bạn đến trễ chút là em về (fail oan).

**Các tầng timeout / Timeout layers:**

| Timeout | Mặc định / Default | Áp dụng cho | Cấu hình |
|---|---|---|---|
| **Test timeout** | 30 000 ms | Toàn bộ 1 test (gồm `beforeEach`, fixture) | `timeout` trong config; `test.setTimeout()`; `test.slow()` (×3) |
| **Expect timeout** | 5 000 ms | Mỗi web-first assertion, `expect.poll` | `expect: { timeout }`; `{ timeout }` từng dòng; `expect.configure({ timeout })` |
| **Action timeout** | 0 (không giới hạn riêng) | `click`, `fill`, ... | `use: { actionTimeout }`; `{ timeout }` từng dòng |
| **Navigation timeout** | 0 (không giới hạn riêng) | `goto`, `reload`, `waitForURL`, ... | `use: { navigationTimeout }`; `{ timeout }` từng dòng |
| **Global timeout** | 0 (không giới hạn) | Cả lần chạy (toàn bộ suite) | `globalTimeout` |
| **toPass timeout** | 0 | `expect(fn).toPass()` | `expect: { toPass: { timeout } }`; `{ timeout }` từng dòng |
| **beforeAll/afterAll hook** | = test timeout | Hook chạy một lần | `test.setTimeout()` bên trong hook |

"0 / không giới hạn riêng" nghĩa là: action/navigation **chờ cho đến khi test timeout (30s) hết**. Vì vậy nhiều team đặt `actionTimeout` ~10–15s để lỗi xuất hiện sớm và rõ hơn.

```
Test timeout 30s ┌────────────────────────────────────────────────────┐
                 │ goto (≤ navigationTimeout) │ click (≤ actionTimeout)│ expect (≤ 5s) │ ...
                 └────────────────────────────────────────────────────┘
   → Tổng mọi bước KHÔNG vượt quá test timeout
```

### 7.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — cấu hình chung trong `playwright.config.ts`:**

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  timeout: 30_000,                 // mỗi test tối đa 30s
  globalTimeout: 60 * 60 * 1000,   // cả suite tối đa 1 giờ (bảo vệ CI)
  expect: {
    timeout: 5_000,                // mỗi web-first assertion tối đa 5s
    toPass: { timeout: 10_000 },   // mặc định cho toPass
  },
  use: {
    actionTimeout: 10_000,         // mỗi click/fill tối đa 10s
    navigationTimeout: 15_000,     // mỗi goto/waitForURL tối đa 15s
  },
});
```

| Dòng | Giải thích |
|---|---|
| 4 | Test timeout. |
| 5 | Global timeout cho cả lần chạy. |
| 6–9 | Nhóm `expect`. |
| 10–13 | Nhóm `use` — áp dụng cho page/action. |

Kết quả: không có output riêng; khi vượt giới hạn em sẽ thấy ví dụ `Test timeout of 30000ms exceeded.` hoặc `locator.click: Timeout 10000ms exceeded.`

**Ví dụ 2 (trung bình) — ghi đè cho từng test / từng dòng:**

```ts
import { test, expect } from '@playwright/test';

test('slow report page', async ({ page }) => {
  test.slow();                                   // test này x3 thời gian (90s)
  await page.goto('https://crm.anhtester.com/admin/authentication', { timeout: 30_000 });
  await expect(page.getByRole('button', { name: 'Login' })).toBeVisible({ timeout: 10_000 });
});

test('very long flow', async ({ page }) => {
  test.setTimeout(120_000);                      // đặt chính xác 2 phút
  // ...
});
```

1. Dòng 4: `test.slow()` — đánh dấu test chậm, nhân 3 timeout.
2. Dòng 5: navigation timeout cho riêng dòng này.
3. Dòng 6: expect timeout cho riêng assertion này.
4. Dòng 10: `test.setTimeout` đặt giá trị cụ thể.

**Ví dụ 3 (nâng cao) — `expect.configure` và đọc thông báo lỗi timeout:**

```ts
const slowExpect = expect.configure({ timeout: 15_000 });
const softExpect = expect.configure({ soft: true });

test('report dashboard', async ({ page }) => {
  await page.setContent(`<p id="r">Loading...</p>
    <script>setTimeout(() => document.getElementById('r').textContent = 'Report ready', 8000)</script>`);

  await slowExpect(page.locator('#r')).toHaveText('Report ready'); // chờ tối đa 15s
  await softExpect(page.locator('#r')).toBeVisible();
});
```

| Dòng | Giải thích |
|---|---|
| 1 | Tạo một "phiên bản" `expect` với timeout 15s — dùng cho nhóm assertion chậm. |
| 2 | Phiên bản `expect` mặc định là soft. |
| 5–6 | Trang giả: báo cáo sẵn sàng sau 8s (dài hơn mặc định 5s). |
| 8 | Với `expect` thường → FAIL sau 5s; với `slowExpect` → PASS sau ~8s. |

Nếu dùng `expect` thường, lỗi sẽ như sau:
```
Error: expect(locator).toHaveText(expected) failed
Locator: locator('#r')
Expected: "Report ready"
Received: "Loading..."
Timeout: 5000ms
Call log:
  - Expect "toHaveText" with timeout 5000ms
  - waiting for locator('#r')
    9 × locator resolved to <p id="r">Loading...</p>
      - unexpected value "Loading..."
```

### 7.3 Ứng dụng thực tế trong Playwright / Real-world usage

Trong POM, đặt timeout dài **chỉ** ở nơi thực sự chậm, và đặt tên rõ ràng:

```ts
// pages/ReportsPage.ts
import { type Page, expect } from '@playwright/test';

export class ReportsPage {
  static readonly REPORT_TIMEOUT = 20_000; // báo cáo CRM tổng hợp dữ liệu lâu

  constructor(private readonly page: Page) {}

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/reports/sales');
  }

  async expectChartLoaded() {
    await expect(this.page.locator('canvas').first())
      .toBeVisible({ timeout: ReportsPage.REPORT_TIMEOUT });
  }
}
```

❌ **Bad:**
```ts
export default defineConfig({ timeout: 300_000, expect: { timeout: 60_000 } }); // "cho chắc"
```
Vì sao: test hỏng phải chờ 60s mới báo lỗi; CI chậm khủng khiếp; che giấu vấn đề hiệu năng.

✅ **Good:** mặc định hợp lý (30s / 5s), tăng **cục bộ** có lý do (hằng số có tên, comment).

### 7.4 Best Practices

- Đừng "chữa" flaky bằng cách tăng timeout toàn cục — tìm nguyên nhân thật (mục 9).
- `expect.timeout` < `actionTimeout`/`navigationTimeout` < `test timeout` — để lỗi chi tiết xuất hiện trước khi cả test bị giết.
- Senior: đặt `globalTimeout` trong CI để pipeline không bị treo vô hạn; dùng `test.slow()` có điều kiện: `test.slow(browserName === 'webkit', 'WebKit chậm hơn')`.
- Lưu ý: `page.waitForTimeout(ms)` **không phải** timeout — đó là "ngủ cứng" (hard wait) và là nguyên nhân flaky số 1.

---

## 8. waitUntil khi mở trang và cách chờ sau khi bấm / waitUntil and waiting after a click

### 8.1 Kiến thức nền tảng / Foundations

Khi gọi `page.goto(url)`, Playwright chờ đến một **sự kiện tải trang** (load event) rồi mới trả về. Tuỳ chọn **`waitUntil`** quyết định chờ sự kiện nào.
*`waitUntil` decides which page-load event `goto` waits for.*

| `waitUntil` | Chờ đến khi | Nhanh/chậm | Dùng khi |
|---|---|---|---|
| `'commit'` | Server bắt đầu trả response (header nhận xong) | Nhanh nhất | Chỉ cần biết đã điều hướng; sau đó tự assert phần tử |
| `'domcontentloaded'` | HTML đã parse xong (sự kiện `DOMContentLoaded`) | Nhanh | Trang nặng ảnh/quảng cáo; ta sẽ chờ phần tử cụ thể sau đó |
| `'load'` **(mặc định)** | Sự kiện `load`: HTML + ảnh + CSS + script đồng bộ đã tải | Trung bình | Phần lớn trường hợp |
| `'networkidle'` | Không có request mạng nào trong ≥ 500ms | Chậm, **không ổn định** | ⚠️ **Không khuyến khích** cho test (Playwright docs: DISCOURAGED) |

**Vì sao `networkidle` bị khuyên tránh?** Trang có polling/analytics/websocket liên tục gửi request → không bao giờ "idle" → timeout; ngược lại SPA có thể idle 500ms *trước khi* gọi API → em tưởng xong nhưng chưa. Cách đúng: **chờ thứ em cần** (phần tử, response cụ thể).

**Ví dụ đời thường:** Đến nhà hàng: `commit` = nhân viên mở cửa; `domcontentloaded` = bàn ghế đã sắp; `load` = đèn, nhạc đã bật; `networkidle` = "không còn ai đi lại trong 0.5 giây" — ở nhà hàng đông khách thì chờ mãi không xảy ra. Còn em thật sự cần **món ăn của mình** đã lên bàn → hãy chờ đúng món ăn (web-first assertion / `waitForResponse`).

**Chờ sau khi bấm (click) / Waiting after a click:**

| Tình huống | Công cụ | Ghi chú |
|---|---|---|
| Bấm → chuyển trang (URL đổi) | `await expect(page).toHaveURL(...)` hoặc `page.waitForURL(...)` | Ưu tiên assertion; `waitForURL` khi chỉ cần đồng bộ |
| Bấm → gọi API, cần dữ liệu từ response | `page.waitForResponse(...)` | Tạo promise **trước** khi click |
| Bấm → gửi request (kiểm payload) | `page.waitForRequest(...)` | |
| Bấm → giao diện đổi | `await expect(locator).toBeVisible()/toHaveText()` | Cách phổ biến nhất |
| Bấm → mở tab/popup | `page.waitForEvent('popup')` / `context.waitForEvent('page')` | Phần B |
| Bấm → tải file | `page.waitForEvent('download')` | Phần B |
| Chờ trạng thái tải sau khi điều hướng do script | `page.waitForLoadState('domcontentloaded')` | |

**Lưu ý quan trọng:** `click()` chỉ đảm bảo **cú bấm đã xảy ra**; nó **không** đảm bảo trang mới đã load xong hay SPA đã vẽ xong dữ liệu. Vì vậy sau khi bấm luôn cần một "tín hiệu" (assertion/URL/response).

### 8.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
await page.goto(url, { waitUntil: 'domcontentloaded', timeout: 15_000 });
await page.waitForURL('**/admin/', { waitUntil: 'load' });       // glob, regex hoặc hàm (url: URL) => boolean
const res = await page.waitForResponse(r => r.url().includes('/api/book') && r.ok());
await page.waitForLoadState('domcontentloaded');
```

**Ví dụ 1 (đơn giản) — so sánh waitUntil:**

```ts
import { test, expect } from '@playwright/test';

test('goto with different waitUntil', async ({ page }) => {
  const res = await page.goto('https://crm.anhtester.com/admin/authentication', {
    waitUntil: 'domcontentloaded',
  });
  expect(res?.status()).toBe(200);
  await expect(page.getByRole('button', { name: 'Login' })).toBeVisible();
});
```

| Dòng | Giải thích |
|---|---|
| 4–6 | `goto` trả về `Response` của tài liệu chính (có thể `null` → dùng `?.`). Chỉ chờ DOM parse xong. |
| 7 | Generic assertion trên status đã có. |
| 8 | Sau đó chờ **đúng thứ cần** (nút Login) bằng web-first assertion. |

Kết quả: `✓ goto with different waitUntil (0.9s)` — thường nhanh hơn `'load'`.

**Ví dụ 2 (trung bình) — chờ sau khi bấm Login bằng `waitForURL`:**

```ts
test('login then wait for URL', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();

  await page.waitForURL('**/admin/');               // đồng bộ: chờ điều hướng xong (mặc định tới 'load')
  await expect(page).toHaveTitle(/Dashboard/);      // kiểm tra
});
```

1. Dòng 7: `'**/admin/'` là **glob**: `**` khớp mọi thứ phía trước (`https://crm.anhtester.com`).
2. `waitForURL` chờ URL khớp **và** trang đạt `load` (mặc định), nên dòng 8 an toàn.
3. Thực ra chỉ `await expect(page).toHaveURL(...)` cũng đủ; dùng `waitForURL` khi bước kế tiếp cần trang load xong (ví dụ chụp ảnh).

Kết quả: `✓ login then wait for URL`.

**Ví dụ 3 (nâng cao) — `waitForResponse` trên Book SPA:**

Book SPA (React) tải danh sách/số lượng qua API dạng `GET /api/book?limit=...`. Ta **đăng ký chờ trước**, rồi mới điều hướng/bấm, để không bỏ lỡ response đến quá nhanh.

```ts
test('book page loads data from API', async ({ page }) => {
  const bookResponse = page.waitForResponse(
    (res) => res.url().includes('/api/book') && res.request().method() === 'GET',
  );

  await page.goto('https://book.anhtester.com/');

  const res = await bookResponse;
  expect(res.ok()).toBe(true);
  const body = await res.json();
  expect(Array.isArray(body.list)).toBe(true);
});
```

| Dòng | Giải thích |
|---|---|
| 2–4 | Tạo **promise** chờ response có URL chứa `/api/book` và method GET. **Chưa `await`**. |
| 6 | Điều hướng — trong lúc này SPA gọi API. |
| 8 | `await` promise → nhận `Response`. |
| 9 | Status 2xx. |
| 10–11 | Nội dung có `list` là mảng. |

Kết quả: `✓ book page loads data from API (1.5s)`.

> ⚠️ Thứ tự rất quan trọng: nếu viết `await page.goto(...)` **trước** rồi mới `waitForResponse`, response có thể đã đến xong → `waitForResponse` chờ mãi → Timeout. *Always start waiting before the action that triggers the request.*

Cách viết tương đương với `Promise.all`:
```ts
const [res] = await Promise.all([
  page.waitForResponse('**/api/book?*'),
  page.getByRole('link', { name: /book/i }).click(),   // kiểm tra tên link thật trong DOM
]);
```

### 8.3 Ứng dụng thực tế trong Playwright / Real-world usage

POM bọc pattern "bấm và chờ response":

```ts
// pages/BookListPage.ts
import { type Page, type Response, expect } from '@playwright/test';

export class BookListPage {
  constructor(private readonly page: Page) {}

  async gotoAndWaitForBooks(): Promise<Response> {
    const booksLoaded = this.page.waitForResponse(
      (r) => new URL(r.url()).pathname === '/api/book' && r.request().method() === 'GET',
    );
    await this.page.goto('https://book.anhtester.com/', { waitUntil: 'domcontentloaded' });
    const res = await booksLoaded;
    await expect(res).toBeOK();
    return res;
  }
}
```

❌ **Bad:**
```ts
await page.goto('https://book.anhtester.com/', { waitUntil: 'networkidle' });
await page.waitForTimeout(3000); // "cho chắc"
const count = await page.locator('.book-item').count(); // đếm ngay
```
Vì sao: `networkidle` không đáng tin; ngủ 3s lãng phí (và có lúc vẫn chưa đủ); `count()` không chờ.

✅ **Good:**
```ts
const books = new BookListPage(page);
const res = await books.gotoAndWaitForBooks();
const body = await res.json();
// sau đó assert UI bằng web-first, ví dụ: await expect(<locator thẻ sách>).toHaveCount(body.list.length)
```

### 8.4 Best Practices

- Mặc định `'load'` là đủ; dùng `'domcontentloaded'`/`'commit'` để nhanh hơn **kèm** web-first assertion phía sau.
- Tránh `'networkidle'`; tránh `waitForNavigation` (API cũ, deprecated) → dùng `waitForURL`.
- `waitForResponse`: tạo promise **trước** hành động; lọc chặt (path + method) để không bắt nhầm request khác (ví dụ `/api/book/123` cũng chứa chuỗi `/api/book` — hãy so sánh `pathname` thay vì `includes` khi cần chính xác).
- `waitForLoadState('networkidle')` cũng mang cùng vấn đề như `waitUntil: 'networkidle'`.
- Senior: chờ response xong **chưa chắc** UI đã vẽ — vẫn cần web-first assertion cho UI.

---

## 9. Flaky Test — nguyên nhân và cách tránh / Flaky tests: causes and cures

### 9.1 Kiến thức nền tảng / Foundations

**Flaky test** (test chập chờn) là test **lúc PASS lúc FAIL** dù code ứng dụng và code test **không đổi**.
*A flaky test passes and fails intermittently without any code change.*

**Ví dụ đời thường:** Chiếc xe máy "lúc nổ lúc không". Em không biết lần sau có đi được không → mất niềm tin. Team cũng vậy: khi test flaky nhiều, mọi người bắt đầu **phớt lờ** màu đỏ → bug thật lọt qua.

**Nguyên nhân phổ biến / Common causes:**

| # | Nguyên nhân | Ví dụ | Cách chữa |
|---|---|---|---|
| 1 | **Ngủ cứng** (hard wait) | `waitForTimeout(2000)` | Web-first assertion / `waitForResponse` |
| 2 | **Đọc giá trị không chờ** | `expect(await loc.isVisible()).toBe(true)` | `await expect(loc).toBeVisible()` |
| 3 | **Quên `await`** | `expect(loc).toBeVisible()` | Thêm `await`, bật ESLint |
| 4 | **Race condition với response** | `waitForResponse` sau khi click | Tạo promise trước |
| 5 | **Dữ liệu dùng chung / phụ thuộc** | Test B dùng customer do test A tạo; người khác xoá dữ liệu trên demo | Mỗi test tự tạo dữ liệu duy nhất (`Date.now()`), tự dọn |
| 6 | **Assert dữ liệu thay đổi** | `toHaveCount(37)` trên demo công khai | Assert theo quy tắc, theo dữ liệu mình tạo |
| 7 | **Selector giòn** | `div:nth-child(3) > span` | `getByRole`, `getByLabel`, `getByText` |
| 8 | **Thứ tự / song song** | Hai worker cùng sửa 1 bản ghi | Test độc lập, dữ liệu riêng mỗi test |
| 9 | **Animation / overlay** | Click lúc modal đang mở dần | Auto-wait + assert modal hidden |
| 10 | **Môi trường** | Mạng chậm, server demo quá tải | Timeout hợp lý, mock (`page.route`) khi không cần backend thật |
| 11 | **Thời gian / ngày giờ** | Assert "Today" lúc 23:59:59 | Cố định thời gian (`page.clock`), tránh phụ thuộc múi giờ |

**Flaky vs Fail thật / Flaky vs real failure:**

| | Fail thật | Flaky |
|---|---|---|
| Chạy lại | Vẫn fail | Có lúc pass |
| Nguyên nhân | Bug app hoặc test sai | Thời gian/thứ tự/môi trường |
| Báo cáo Playwright | `failed` | `flaky` (khi pass ở lần retry) |

### 9.2 Cú pháp và cách sử dụng / Syntax & usage — phát hiện flaky

**Ví dụ 1 (đơn giản) — chạy lặp để lộ flaky:**

```bash
npx playwright test tests/login.spec.ts --repeat-each=20 --workers=4
```
1. `--repeat-each=20` — chạy mỗi test 20 lần.
2. `--workers=4` — song song 4 tiến trình (tăng áp lực, dễ lộ race condition).

Kết quả mong đợi: `80 passed`. Nếu `78 passed, 2 failed` → test flaky.

**Ví dụ 2 (trung bình) — `retries` và trace:**

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  retries: process.env.CI ? 2 : 0,
  use: { trace: 'on-first-retry' },
});
```

1. Dòng 5: trên CI cho phép thử lại tối đa 2 lần; ở máy local không retry (để thấy lỗi ngay).
2. Dòng 6: ghi trace khi retry lần đầu → mở bằng `npx playwright show-trace` để xem từng bước, DOM, network.

Kết quả trong báo cáo: test pass ở retry được đánh dấu **flaky** (màu vàng). ⚠️ Retry giúp **phát hiện**, **không phải** chữa.

**Ví dụ 3 (nâng cao) — sửa một test flaky từng bước:**

```ts
// ❌ Phiên bản flaky
test('search customer (flaky)', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/clients');
  await page.locator('input[type="search"][aria-controls="clients"]').fill('Acme');
  await page.waitForTimeout(1000);                                  // (1) ngủ cứng
  const rows = await page.locator('table#clients tbody tr').count(); // (2) không chờ
  expect(rows).toBe(1);                                             // (3) dữ liệu ai đó tạo, có thể 0 hoặc 5
});
```

```ts
// ✅ Phiên bản ổn định
test('search customer (stable)', async ({ page }) => {
  const company = `PW Flaky ${Date.now()}`;        // (3) dữ liệu riêng của test
  // ... tạo customer `company` (UI hoặc API), đã đăng nhập

  await page.goto('https://crm.anhtester.com/admin/clients');
  await page.locator('input[type="search"][aria-controls="clients"]').fill(company);

  const rows = page.locator('table#clients tbody tr');
  await expect(rows.filter({ hasText: company })).toHaveCount(1); // (1)(2) tự chờ bảng lọc xong

  // ... xoá customer vừa tạo
});
```

| Điểm sửa | Giải thích |
|---|---|
| (1) | Bỏ `waitForTimeout` — DataTables lọc qua AJAX, thời gian không cố định. |
| (2) | `toHaveCount` thử lại đến khi bảng có đúng 1 dòng chứa tên công ty. |
| (3) | Tên duy nhất → không bị ảnh hưởng bởi dữ liệu người khác trên demo dùng chung. |

Kết quả: `--repeat-each=20` → `20 passed`.

### 9.3 Ứng dụng thực tế trong Playwright / Real-world usage

Khi test không cần backend thật (ví dụ kiểm tra UI hiển thị "No books" khi danh sách rỗng), **mock** API để loại bỏ yếu tố môi trường:

```ts
test('book list shows empty state (mocked)', async ({ page }) => {
  await page.route('**/api/book?*', (route) =>
    route.fulfill({ json: { list: [] } }),   // response giả, hình dạng giống thật (bổ sung field khác nếu UI cần)
  );
  await page.goto('https://book.anhtester.com/');
  // assert empty-state trong UI (kiểm tra câu chữ thật của trang trước khi viết)
});
```

❌ **Bad:** đánh dấu `test.skip()` hoặc tăng `retries: 5` để "hết đỏ".
✅ **Good:** cách ly test flaky (`test.fixme` + ticket), tái hiện bằng `--repeat-each`, đọc trace, sửa nguyên nhân gốc.

### 9.4 Best Practices

- **Checklist chống flaky / Anti-flaky checklist:**
  1. Không `waitForTimeout`.
  2. Mọi kiểm tra UI dùng `await expect(locator)...`.
  3. Bật ESLint `no-floating-promises` / `eslint-plugin-playwright`.
  4. Mỗi test tự tạo và tự dọn dữ liệu (tên duy nhất).
  5. `waitForResponse`/`waitForEvent` tạo trước hành động.
  6. Locator theo role/label/text; không chuỗi CSS dài.
  7. Không phụ thuộc thứ tự test.
- Senior: theo dõi **tỉ lệ flaky** trong CI (dashboard), có quy trình "quarantine" (cách ly) và hạn chót sửa.
- Đừng coi retry là giải pháp: một test pass ở lần thứ 3 vẫn là test có vấn đề.

---

## 10. Thực hành tổng hợp trên Book SPA và CRM / Combined practice

### 10.1 Kiến thức nền tảng / Foundations

Hai trang có kiểu "chờ" khác nhau — luyện cả hai giúp em hiểu sâu:

| | CRM (Perfex) | Book (React SPA) |
|---|---|---|
| Kiểu ứng dụng | Server-rendered + jQuery/AJAX (DataTables) | Single Page App — HTML gần như rỗng, dữ liệu đến qua API |
| `goto` 'load' xong nghĩa là | Phần lớn nội dung đã có (trừ bảng AJAX) | Mới có khung; dữ liệu có thể **chưa** về |
| Cách chờ hợp lý | Assert URL/title/phần tử; bảng → `toHaveCount`/`toContainText` | `waitForResponse('/api/book...')` + web-first assertion UI |
| Dữ liệu | Demo dùng chung → tên duy nhất, dọn dẹp | Public GET đọc được; tạo/sửa cần JWT |

Book SPA tải dữ liệu (danh sách, số lượng) qua các request như `GET /api/book?limit=1` (chỉ cần 1 bản ghi để lấy tổng số), `/api/category-book`, `/api/user`, ... Ta có thể **so khớp UI với API**.

### 10.2 Cú pháp và cách sử dụng / Syntax & usage

**Ví dụ 1 (đơn giản) — API Book công khai:**

```ts
import { test, expect } from '@playwright/test';

test('public book API basics', async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/api/book', {
    params: { limit: 1, page: 1 },
  });
  await expect(res).toBeOK();
  const body = await res.json();
  expect(body.list.length).toBeLessThanOrEqual(1);
});
```

1. Dòng 4–6: `params` tự ghép query string `?limit=1&page=1`.
2. Dòng 7: web-first-style assertion cho response (`toBeOK`).
3. Dòng 9: `limit=1` → tối đa 1 phần tử.

Kết quả: `✓ public book API basics`.

**Ví dụ 2 (trung bình) — bắt tất cả request `/api/book` khi trang SPA khởi động:**

```ts
test('SPA calls book API on load', async ({ page }) => {
  const calls: string[] = [];
  page.on('request', (req) => {
    if (new URL(req.url()).pathname.startsWith('/api/')) calls.push(req.url());
  });

  const firstBookCall = page.waitForResponse((r) => new URL(r.url()).pathname === '/api/book');
  await page.goto('https://book.anhtester.com/');
  await expect(await firstBookCall).toBeOK();

  await expect.poll(() => calls.length, { message: 'SPA should call at least one API' })
    .toBeGreaterThan(0);
  console.log(calls); // xem SPA gọi những API nào (vd: /api/book?limit=1 ...)
});
```

| Dòng | Giải thích |
|---|---|
| 2–5 | Lắng nghe mọi request; lưu URL các request tới `/api/`. |
| 7 | Chờ response đầu tiên có path đúng `/api/book` (bất kể query). |
| 8–9 | Điều hướng rồi assert response OK. |
| 11–12 | `expect.poll` trên biến `calls` (giá trị thay đổi theo thời gian, không phải locator). |
| 13 | In ra để em **khám phá** ứng dụng — chỉ dùng khi học/debug. |

Kết quả (ví dụ): `✓ SPA calls book API on load` và log `['https://book.anhtester.com/api/book?limit=1', ...]`.

**Ví dụ 3 (nâng cao) — mock chậm để kiểm tra trạng thái loading & auto-wait:**

```ts
test('UI waits for slow book API (mocked delay)', async ({ page }) => {
  await page.route('**/api/book?*', async (route) => {
    const real = await route.fetch();                  // gọi API thật
    await new Promise((r) => setTimeout(r, 3_000));    // giả lập mạng chậm 3s (trong mock, không phải trong test)
    await route.fulfill({ response: real });
  });

  const t0 = Date.now();
  const booksLoaded = page.waitForResponse((r) => new URL(r.url()).pathname === '/api/book');
  await page.goto('https://book.anhtester.com/');
  await booksLoaded;
  expect(Date.now() - t0).toBeGreaterThanOrEqual(3_000);
  // Tiếp theo: web-first assertion cho phần tử hiển thị dữ liệu (kiểm tra DOM thật),
  // nó sẽ tự chờ mà không cần waitForTimeout.
});
```

1. Dòng 2–6: `page.route` chặn request, `route.fetch()` lấy response thật, trì hoãn 3s rồi trả về → mô phỏng server chậm **có kiểm soát**.
2. Dòng 9: chờ response (đăng ký trước `goto`).
3. Dòng 12: chứng minh test đã **chờ đúng** ≥ 3s mà không có dòng ngủ cứng nào trong luồng test.

Kết quả: `✓ UI waits for slow book API (mocked delay) (3.8s)`.

### 10.3 Ứng dụng thực tế trong Playwright / Real-world usage — CRM end-to-end với POM

```ts
// tests/customer-assertions.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

test('create customer and verify with assertions', async ({ page }) => {
  const company = `PW Assert ${Date.now()}`;

  // 1. Login
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await expect(page).toHaveURL(/\/admin\/$/);

  // 2. Create customer
  await page.goto('https://crm.anhtester.com/admin/clients/client');
  await page.locator('#company').fill(company);
  await page.locator('#phonenumber').fill('0900000000');
  await page.getByRole('button', { name: 'Save' }).first().click();   // form có thể có nhiều nút Save → kiểm tra DOM
  await expect(page).toHaveURL(/\/admin\/clients\/client\/\d+/);       // URL có id customer mới
  await expect(page.locator('#company')).toHaveValue(company);

  // 3. Verify in list
  const customers = new CustomersPage(page);
  await customers.goto();
  await customers.search(company);
  await expect(customers.rowByCompany(company)).toHaveCount(1);

  // 4. Cleanup: xoá customer vừa tạo (qua menu dòng hoặc trang chi tiết — xem bài POM)
});
```

| Bước | Assertion dùng | Vì sao |
|---|---|---|
| 1 | `toHaveURL` | Xác nhận login thành công trước khi đi tiếp (hard assert) |
| 2 | `toHaveURL` regex `\d+` + `toHaveValue` | Lưu thành công → chuyển sang URL có id; giá trị đã lưu |
| 3 | `toHaveCount(1)` | Bảng DataTables lọc qua AJAX → web-first tự chờ |
| 4 | — | Dữ liệu demo dùng chung → luôn dọn dẹp |

> ⚠️ URL sau khi lưu (`/admin/clients/client/{id}`) là hành vi phổ biến của Perfex; hãy xác nhận trên trang thật trước khi dùng.

❌ **Bad (tổng hợp mọi lỗi):**
```ts
await page.goto(url, { waitUntil: 'networkidle' });
await page.waitForTimeout(3000);
expect(await page.locator('.dataTables_empty').isVisible()).toBeFalsy();
expect(await page.locator('table#clients tbody tr').count()).toBe(10);
```
✅ **Good:** như đoạn code ở trên — chờ theo tín hiệu, assert theo dữ liệu của chính test.

### 10.4 Best Practices

- **SPA:** chờ response API **hoặc** phần tử dữ liệu, không dựa vào `load`.
- **So khớp UI–API:** lấy số liệu từ response rồi assert UI bằng web-first — test vừa ổn định vừa có ý nghĩa.
- **Mock có chủ đích:** dùng `page.route` để mô phỏng chậm/lỗi/rỗng, không mock khi mục tiêu là kiểm thử tích hợp thật.
- Senior: tách "chờ" vào Page Object (`gotoAndWaitForBooks`, `expectLoaded`) để test đọc như kịch bản, và thay đổi chiến lược chờ chỉ ở một chỗ.

---

## 11. Tổng kết / Summary

| Chủ đề | Ghi nhớ một câu / One-liner |
|---|---|
| Assertion | Không có `expect` = không phải test. |
| Generic `expect(value)` | Giá trị đã có, chạy 1 lần, không `await`. |
| Web-first `await expect(locator)` | Tự thử lại đến khi đúng (mặc định 5s) — dùng cho mọi thứ trên UI. |
| `expect.soft` | Gom lỗi, không dừng — chỉ cho kiểm tra độc lập. |
| `expect.poll` | Thử lại một **hàm trả giá trị**. |
| `toPass` | Thử lại **cả khối**; luôn đặt timeout. |
| Auto-waiting | Action tự chờ Visible/Stable/Receives Events/Enabled/Editable/Not Inert. |
| Timeout | Test 30s, expect 5s, action/navigation không giới hạn riêng → nên cấu hình. |
| waitUntil | Mặc định `load`; tránh `networkidle`; chờ tín hiệu cụ thể. |
| Chờ sau click | `toHaveURL`/`waitForURL`, `waitForResponse` (tạo trước), web-first assertion. |
| Flaky | Bỏ ngủ cứng, dữ liệu riêng, locator bền, đọc trace, không lạm dụng retry. |

👉 Tiếp theo / Next:
- [Bài tập thực hành / Practice exercises](./bai-tap.md)
- [Câu hỏi phỏng vấn / Interview questions](./phong-van.md)
