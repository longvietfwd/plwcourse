# 6. Kiểm tra kiến thức / Knowledge check — Bài 6

> Quay lại bài học / Back to lesson: [README.md](./README.md) · Bài tập / Practice: [bai-tap.md](./bai-tap.md)

---

## Câu hỏi phỏng vấn / Interview questions

### Câu 1 (Junior): Promise là gì? Có những trạng thái nào? / What is a Promise and its states?

**Trả lời / Answer**: Promise là object đại diện cho kết quả **trong tương lai** của một tác vụ bất đồng bộ. Có 3 trạng thái: `pending` (đang chờ), `fulfilled` (thành công, có giá trị), `rejected` (thất bại, có lý do — nên là một `Error`). Khi đã fulfilled/rejected (gọi chung là *settled*) thì không đổi nữa. Trong Playwright, hầu hết API (`goto`, `click`, `fill`, `expect(locator)...`, `request.get`) trả Promise vì code test phải giao tiếp với process trình duyệt.

*A Promise represents a future result; states are pending, fulfilled, rejected. Once settled it never changes.*

---

### Câu 2 (Junior): `async` và `await` làm gì? / What do async and await do?

**Trả lời / Answer**:
- `async` trước hàm → hàm **luôn trả Promise** (giá trị `return` được bọc vào Promise; lỗi `throw` thành Promise rejected).
- `await` trước Promise → **tạm dừng hàm async hiện tại** đến khi Promise settled; trả về giá trị hoặc **ném lỗi** nếu rejected — nhờ vậy dùng được `try...catch`.
- `await` chỉ dùng trong hàm async (hoặc top-level trong ES module). Nó không chặn cả chương trình, chỉ chặn hàm đó.

---

### Câu 3 (Junior): Quên `await` trong Playwright gây ra hậu quả gì? / Consequences of a missing await?

**Trả lời / Answer**:
1. Các bước chạy **chồng lên nhau** (fill khi trang chưa tải) → flaky.
2. Hàm test kết thúc sớm, Playwright đóng page → lỗi kiểu *"Target page, context or browser has been closed"* ở bước dở dang.
3. Nguy hiểm nhất: **assertion không được chờ** → test **PASS giả**.
4. Biến nhận được là `Promise` thay vì giá trị (`const n = locator.count()` → `n` là Promise).

Phòng tránh: lint `@typescript-eslint/no-floating-promises` + `playwright/missing-playwright-await`, khai báo kiểu `Promise<T>` cho method POM, review code.

---

### Câu 4 (Junior+): Vì sao `forEach` với callback async không chờ? Thay bằng gì? / Why doesn't forEach wait?

**Trả lời / Answer**: `forEach` gọi callback và **bỏ qua giá trị trả về**. Callback async trả Promise → không ai chờ Promise đó. `forEach` kết thúc ngay, lỗi bên trong thành *unhandled rejection*.

Thay thế:
- Cần **tuần tự** (thao tác UI trên cùng page, có thứ tự): `for (const x of arr) { await ... }`.
- Cần **đồng thời** (API độc lập): `await Promise.all(arr.map(async (x) => ...))`.

---

### Câu 5 (Middle): So sánh `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any`.

**Trả lời / Answer**:

| Hàm | Fulfilled khi | Rejected khi | Dùng trong test |
|---|---|---|---|
| `Promise.all` | **Tất cả** fulfilled → mảng kết quả theo thứ tự đầu vào | **Bất kỳ** cái nào reject (fail-fast) | `waitForResponse` + `click`; nhiều API độc lập |
| `Promise.allSettled` | Luôn fulfilled khi tất cả settled → mảng `{status, value/reason}` | Không bao giờ | Cleanup nhiều bản ghi, health-check |
| `Promise.race` | Cái **đầu tiên settled** là fulfilled | Cái đầu tiên settled là rejected | Hiếm; timeout tự chế |
| `Promise.any` | Cái **đầu tiên fulfilled** | Tất cả reject (`AggregateError`) | Hiếm |

Lưu ý: `Promise.all` fail-fast **không hủy** các Promise còn lại — chúng vẫn chạy ngầm.

---

### Câu 6 (Middle): Vì sao phải dùng `Promise.all([page.waitForResponse(...), button.click()])` thay vì await lần lượt?

**Trả lời / Answer**: Để tránh **race condition**.
- `await click()` rồi mới `waitForResponse` → response có thể về **trước khi** bắt đầu lắng nghe → bỏ lỡ → timeout.
- `await waitForResponse()` rồi mới click → chờ một request chưa ai gây ra → luôn timeout.
- `Promise.all([...])`: `waitForResponse` được gọi trước (bắt đầu lắng nghe), click gây request, `await` chờ cả hai.

Cách tương đương: `const p = page.waitForResponse(...); await btn.click(); const res = await p;`. Mẫu này áp dụng cho `waitForEvent('download'|'popup')`, `waitForRequest`...

---

### Câu 7 (Middle): Khác nhau giữa ES Modules và CommonJS? Named vs default export?

**Trả lời / Answer**:
- **ESM**: `import/export`, chuẩn JavaScript, phân tích tĩnh, hỗ trợ top-level await; Node nhận diện qua `.mjs` hoặc `"type": "module"`; import tương đối cần đuôi file.
- **CJS**: `require/module.exports`, cách riêng của Node, nạp động, không có top-level await; mặc định khi không có `"type": "module"`, hoặc file `.cjs`.
- **Named export** (`export class LoginPage`) import bằng đúng tên trong `{}`; một file có nhiều named export. **Default export** (một/file) import với tên tùy ý.
- Trong framework test, ưu tiên **named export**: IDE refactor/auto-import chính xác, tên nhất quán toàn dự án.

---

### Câu 8 (Middle+): "Nuốt lỗi" là gì? Vì sao nguy hiểm trong test? / What is error swallowing?

**Trả lời / Answer**: Là `catch` lỗi rồi không ném lại (catch rỗng hoặc chỉ `console.log`). Playwright chỉ đánh dấu test FAIL khi có lỗi thoát ra khỏi hàm test; nuốt lỗi → **test PASS giả**, report xanh nhưng sản phẩm hỏng, mất niềm tin vào bộ test. Cách đúng: không bắt (để Playwright fail + chụp trace) hoặc bắt để **thêm ngữ cảnh rồi ném lại** `throw new Error('...', { cause: err })`, hoặc `try...finally` để cleanup.

---

### Câu 9 (Senior): Khi nào nên dùng try/catch trong code Playwright? / When is try/catch appropriate?

**Trả lời / Answer**:
1. **Thêm ngữ cảnh nghiệp vụ** trong Page Object/helper, rồi rethrow với `cause`.
2. **`try...finally`** để dọn dẹp dữ liệu (hoặc dùng fixture/`afterEach`).
3. Xử lý **lỗi đã biết và hợp lệ** (ví dụ API trả 404 khi kiểm tra "đã xóa") — kiểm tra đúng loại lỗi (`instanceof`, `status`), còn lại ném tiếp.
4. Script ngoài test (global setup, tool sinh dữ liệu) cần đặt exit code.

Không nên: dùng try/catch làm `if` để rẽ nhánh UI (dùng `addLocatorHandler`, `locator.or()`, hoặc thiết kế test xác định), bao quanh toàn bộ test, catch rỗng.

---

### Câu 10 (Senior): `throw` bên trong `finally` có vấn đề gì? / Throwing inside finally?

**Trả lời / Answer**: Nếu `try` đã ném lỗi A và `finally` ném lỗi B, thì **B thay thế A** — lỗi gốc biến mất khỏi report. Vì vậy code cleanup phải "tự an toàn": dùng `Promise.allSettled`, ghi nhớ lỗi chính và chỉ ném lỗi cleanup khi phần chính thành công (hoặc gom cả hai vào `AggregateError`). Tương tự, `return` trong `finally` sẽ **nuốt** lỗi của `try`.

---

### Câu 11 (Senior): `return promise` và `return await promise` khác nhau khi nào?

**Trả lời / Answer**: Ngoài `try` thì gần như như nhau. **Bên trong `try`**: `return await p` khiến lỗi của `p` được `catch` của hàm hiện tại bắt (và hàm xuất hiện trong stack trace async); còn `return p` thì Promise được trả ra ngoài trước khi settled → `catch` hiện tại **không** bắt được lỗi. Vì vậy trong `try` luôn dùng `return await`.

---

## Tình huống thực tế / Real scenarios

### Tình huống 1: Test login "lúc pass lúc fail" trên CI / Flaky login on CI

**Bối cảnh**: Test login CRM pass ở máy local, trên CI fail ngẫu nhiên với lỗi `locator.fill: Target page, context or browser has been closed`, đôi khi lại PASS mà không chụp được trang Dashboard.

**Các bước xử lý / Steps**:
1. **Đọc lỗi**: "page has been closed" khi đang ở giữa test → dấu hiệu test đã **kết thúc sớm** → nghi quên `await`.
2. **Tìm floating promise**: chạy ESLint với `@typescript-eslint/no-floating-promises` và `playwright/missing-playwright-await`.
3. Phát hiện trong POM:

```ts
// ❌
async login(email: string, password: string) {
  this.emailInput.fill(email);
  this.passwordInput.fill(password);
  this.loginButton.click();
}
```

4. **Sửa** và thêm xác nhận kết quả bên trong method:

```ts
// ✅
async login(email: string, password: string): Promise<void> {
  await this.emailInput.fill(email);
  await this.passwordInput.fill(password);
  await this.loginButton.click();
  await expect(this.page).toHaveTitle('Dashboard');
}
```

5. Kiểm tra test gọi: `await loginPage.login(...)` (async lan truyền tới tận test).
6. **Phòng ngừa**: đưa lint vào CI (fail pipeline nếu có floating promise); chạy `npx playwright test --repeat-each=10` để chắc chắn hết flaky.

---

### Tình huống 2: Test chờ response bảng Customers bị timeout ngẫu nhiên / Random timeout waiting for a response

**Bối cảnh**: Test tìm kiếm khách hàng:

```ts
await page.locator('input[type="search"][aria-controls="clients"]').fill('Auto Co');
const res = await page.waitForResponse((r) => r.url().includes('/admin/clients/table'));
```

Thỉnh thoảng timeout 30 giây, dù trên UI bảng đã lọc xong.

**Phân tích / Analysis**: Response về **trước** khi `waitForResponse` bắt đầu lắng nghe (server nhanh) → listener chờ một response đã qua → timeout. Đây là race condition kinh điển.

**Các bước xử lý / Steps**:
1. Đăng ký lắng nghe **trước** hành động, dùng `Promise.all`:

```ts
const searchBox = page.locator('input[type="search"][aria-controls="clients"]');
const [res] = await Promise.all([
  page.waitForResponse(
    (r) => r.url().includes('/admin/clients/table') && r.request().method() === 'POST',
  ),
  searchBox.fill('Auto Co'),
]);
expect(res.status()).toBe(200);
```

2. Làm predicate **đủ chặt** (URL + method, có thể kiểm tra cả post data) để không bắt nhầm response của lần tải bảng ban đầu.
3. Đóng gói vào `CustomersPage.search()` để mọi test dùng chung cách đúng.
4. Sau đó dùng web-first assertion trên bảng (`await expect(table.getByText('Auto Co')).toBeVisible()`) thay vì đọc DOM một lần.

---

### Tình huống 3: Report xanh nhưng khách hàng báo lỗi tạo Customer / Green report, broken feature

**Bối cảnh**: Bộ regression báo 100% PASS, nhưng chức năng "New Customer" trên CRM đang lỗi. Xem code:

```ts
test('create customer', async ({ page }) => {
  try {
    await newCustomerPage.createCustomer(`Auto Co ${Date.now()}`);
    await expect(page.getByText('Customer added successfully')).toBeVisible();
  } catch (e) {
    console.log(e);
  }
});
```

**Các bước xử lý / Steps**:
1. **Nhận diện**: `catch` chỉ `console.log` → **nuốt lỗi** → test không bao giờ fail.
2. **Tìm toàn bộ chỗ tương tự**: grep `catch` trong thư mục tests/pages, ưu tiên `catch {}` và `catch (e) { console.log`.
3. **Sửa**: bỏ try/catch trong test; đưa ngữ cảnh vào Page Object và rethrow:

```ts
async createCustomer(company: string): Promise<void> {
  try {
    await this.page.getByLabel('Company', { exact: true }).fill(company);
    await this.page.getByRole('button', { name: 'Save' }).first().click();
    await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
  } catch (error) {
    throw new Error(`Tạo customer "${company}" thất bại tại ${this.page.url()}`, { cause: error });
  }
}
```

```ts
test('create customer', async ({ page }) => {
  const company = `Auto Co ${Date.now()}`;
  try {
    await newCustomerPage.createCustomer(company);
  } finally {
    await customersPage.deleteIfExists(company); // cleanup, không nuốt lỗi
  }
});
```

4. **Xác minh fix**: cố tình làm test fail (ví dụ đổi tên label sai) → report phải **đỏ**, message có tên company + URL, `cause` chứa call log gốc của Playwright.
5. **Phòng ngừa**: thêm quy tắc review "không catch rỗng / không catch-log trong test", bật lint `no-empty` và rule tùy chỉnh nếu cần.

---

### Tình huống 4: Thiếu biến môi trường khiến lỗi khó hiểu / Missing env var, confusing error

**Bối cảnh**: Đồng nghiệp mới chạy test bị lỗi `locator.fill: value: expected string, got undefined`.

**Các bước xử lý / Steps**:
1. Nguyên nhân: chưa tạo file `.env` → `process.env.CRM_USER` là `undefined`, `!` (non-null assertion) của TypeScript chỉ "bịt mắt" compiler, không kiểm tra lúc chạy.
2. Tạo module `helpers/env.ts` với `requireEnv(name)` ném `Error` rõ ràng: `Thiếu biến môi trường "CRM_USER" — hãy khai báo trong .env`.
3. Thay mọi `process.env.X!` trong test bằng `requireEnv('X')`.
4. Kết quả: lỗi xuất hiện **sớm**, đúng chỗ, và nói luôn cách sửa — đúng tinh thần *fail fast, fail with context*.
