# 6. Kiểm tra kiến thức / Knowledge check — Bài 9 (Phần A): Assertion và Auto-Waiting

Quay lại bài học / Back to lesson: [README.md](./README.md) · Bài tập / Exercises: [bai-tap.md](./bai-tap.md)

---

## Phần 1 — Câu hỏi phỏng vấn / Interview questions

### Q1 (Junior). Assertion là gì? Vì sao một test bắt buộc phải có assertion? / What is an assertion and why is it mandatory?

**Trả lời / Answer:** Assertion là câu lệnh khẳng định một điều kiện **phải đúng** tại một thời điểm; nếu sai, test bị đánh dấu FAIL. Không có assertion, test chỉ chứng minh "các bước chạy không ném lỗi", không chứng minh ứng dụng cho ra **kết quả đúng** — ví dụ đăng nhập sai mật khẩu vẫn PASS. Test tốt theo mô hình **Arrange – Act – Assert**, và assertion phải nhắm vào kết quả nghiệp vụ (URL `/admin/`, title "Dashboard", bản ghi xuất hiện trong bảng), không chỉ bước trung gian.
*An assertion verifies expected behaviour; without it a test only proves the script didn't crash.*

---

### Q2 (Junior). Khác nhau giữa `expect(value)` và `await expect(locator)`? / Generic vs web-first assertions?

**Trả lời / Answer:**

| | Generic `expect(value)` | Web-first `await expect(locator/page)` |
|---|---|---|
| Đầu vào | Giá trị JS đã có | `Locator`, `Page`, `APIResponse` |
| Hành vi | Kiểm tra **một lần** | **Thử lại** đến khi đúng hoặc hết `expect.timeout` (mặc định 5s) |
| `await` | Không cần | Bắt buộc |
| Ví dụ | `expect(res.status()).toBe(200)` | `await expect(page).toHaveURL(/admin/)` |

Quy tắc: thứ trên UI (có thể còn thay đổi) → web-first; dữ liệu đã nhận xong (JSON, tính toán) → generic. Viết `expect(await loc.isVisible()).toBe(true)` là sai vì `isVisible()` trả kết quả tức thời → flaky.

---

### Q3 (Junior). `toHaveText` khác `toContainText` thế nào? `toBe` khác `toEqual` thế nào?

**Trả lời / Answer:**
- `toHaveText('Saved!')` — text của phần tử phải **khớp toàn bộ** (sau khi chuẩn hoá khoảng trắng); `toContainText('Save')` — chỉ cần **chứa** chuỗi con. Cả hai nhận regex. Khi truyền mảng vào `toHaveText([...])`, nó so sánh lần lượt danh sách phần tử (cả số lượng).
- `toBe` so sánh bằng `Object.is` (cùng giá trị nguyên thuỷ / cùng tham chiếu object); `toEqual` so sánh **nội dung** sâu. `expect({a:1}).toBe({a:1})` FAIL, `toEqual` PASS. Dùng `toBe` cho số/chuỗi/boolean, `toEqual`/`toMatchObject` cho object/array.

---

### Q4 (Junior+). Auto-waiting là gì? Trước khi `click()`, Playwright kiểm tra những gì? / What does Playwright check before clicking?

**Trả lời / Answer:** Auto-waiting là việc Playwright tự chờ phần tử **actionable** trước khi thao tác. Với `click()`:
1. Locator khớp **đúng 1** phần tử (strict mode).
2. **Visible** — có kích thước, không `visibility:hidden`/`display:none`.
3. **Stable** — không đang animation (vị trí giữ nguyên qua 2 frame).
4. **Receives Events** — không bị phần tử khác che (overlay/spinner).
5. **Enabled** — không `disabled`.
6. **Not Inert** — không nằm trong vùng `inert` (ví dụ sau modal).

Sau đó cuộn vào khung nhìn và click. `fill()` kiểm Visible + Enabled + **Editable** (không readonly) + Not Inert; `hover()` không kiểm Enabled; `focus()`/`press()` không kiểm actionability. Nếu chưa đạt trong `actionTimeout` → `TimeoutError` kèm call log ghi rõ điều kiện nào chưa thoả.

---

### Q5 (Middle). Liệt kê các loại timeout và giá trị mặc định. Nên cấu hình thế nào?

**Trả lời / Answer:**

| Timeout | Mặc định | Cấu hình |
|---|---|---|
| Test | 30s | `timeout`, `test.setTimeout()`, `test.slow()` (×3) |
| Expect | 5s | `expect.timeout`, `{ timeout }` mỗi assertion, `expect.configure()` |
| Action | 0 (chỉ bị chặn bởi test timeout) | `use.actionTimeout`, `{ timeout }` mỗi action |
| Navigation | 0 (chỉ bị chặn bởi test timeout) | `use.navigationTimeout` |
| Global | 0 | `globalTimeout` |
| toPass | 0 | `expect.toPass.timeout`, `{ timeout }` |

Khuyến nghị: `expect (5s) < action (~10s) < navigation (~15s) < test (30s)` để lỗi cụ thể hiện trước khi cả test bị giết; đặt `globalTimeout` trên CI; tăng timeout **cục bộ** có lý do (hằng số có tên) thay vì tăng toàn cục để "chữa" flaky.

---

### Q6 (Middle). `waitUntil` có những giá trị nào? Vì sao không nên dùng `networkidle`?

**Trả lời / Answer:**
- `commit` — nhận response header của tài liệu.
- `domcontentloaded` — HTML parse xong.
- `load` (mặc định) — sự kiện `load` (ảnh, CSS, script đồng bộ đã tải).
- `networkidle` — không có request mạng ≥ 500ms. **Bị Playwright khuyên tránh**: trang có polling/analytics/websocket có thể không bao giờ idle (timeout), còn SPA có thể idle **trước khi** gọi API (tưởng xong mà chưa). Thay bằng chờ tín hiệu cụ thể: web-first assertion trên phần tử dữ liệu, `waitForResponse` cho API, `toHaveURL`/`waitForURL` cho điều hướng.

---

### Q7 (Middle). Soft assertion là gì? Khi nào dùng, khi nào không?

**Trả lời / Answer:** `expect.soft(...)` khi fail **không dừng** test; lỗi được ghi lại, test chạy tiếp và cuối cùng vẫn bị đánh dấu FAIL với danh sách mọi lỗi. Dùng cho các kiểm tra **độc lập** (checklist UI, nhiều cột của một dòng bảng) để một lần chạy thấy hết lỗi. **Không** dùng cho điều kiện tiên quyết (đăng nhập thành công, trang đã mở) vì các bước sau sẽ fail dây chuyền gây nhiễu. Có thể chặn sớm bằng `expect(test.info().errors).toHaveLength(0)`.

---

### Q8 (Middle+). So sánh `expect.poll` và `expect(...).toPass()`. Cho ví dụ.

**Trả lời / Answer:**
- `expect.poll(fn)` lặp lại một hàm **trả về giá trị**, áp matcher lên giá trị đó; timeout mặc định = expect timeout (5s); intervals mặc định `[100, 250, 500, 1000]`. Phù hợp: chờ API trả trạng thái mong muốn, chờ biến JS thay đổi.
  ```ts
  await expect.poll(async () => {
    const res = await request.get('https://book.anhtester.com/api/book?limit=1');
    return res.status();
  }, { timeout: 10_000 }).toBe(200);
  ```
- `expect(async () => {...}).toPass()` lặp lại **cả khối** (có thể gồm hành động + nhiều assertion) đến khi không còn lỗi; timeout mặc định **0 (không giới hạn)** → luôn tự đặt.
  ```ts
  await expect(async () => {
    await page.getByRole('button', { name: 'Refresh' }).click();
    await expect(page.getByText('Ready')).toBeVisible({ timeout: 1_000 });
  }).toPass({ timeout: 15_000 });
  ```
Cả hai không nên dùng để che bug thật; lạm dụng là dấu hiệu ứng dụng thiếu tín hiệu "đã xong".

---

### Q9 (Senior). Vì sao phải tạo promise `waitForResponse` trước khi click? Viết pattern đúng.

**Trả lời / Answer:** `waitForResponse` chỉ bắt các response xảy ra **sau** khi nó được đăng ký. Nếu `await click()` trước, response có thể đã về trong lúc click đang hoàn tất → `waitForResponse` chờ một response không bao giờ đến → Timeout (flaky, phụ thuộc tốc độ mạng). Pattern đúng:
```ts
const responsePromise = page.waitForResponse(
  (r) => new URL(r.url()).pathname === '/api/book' && r.request().method() === 'GET',
);
await page.getByRole('button', { name: /search/i }).click(); // kiểm tra tên nút thật
const res = await responsePromise;
await expect(res).toBeOK();
```
Lưu ý lọc chặt (pathname + method) để không bắt nhầm `/api/book/{id}`; và chờ response xong **chưa chắc** UI đã vẽ → vẫn cần web-first assertion cho UI.

---

### Q10 (Senior). Flaky test là gì? Nêu quy trình bạn xử lý flaky trong team.

**Trả lời / Answer:** Flaky test là test lúc pass lúc fail khi code không đổi. Nguyên nhân chính: ngủ cứng, đọc trạng thái không chờ, quên `await`, race với network, dữ liệu dùng chung/phụ thuộc thứ tự, selector giòn, animation/overlay, môi trường chậm, phụ thuộc thời gian.
Quy trình:
1. Phát hiện: CI `retries: 2` + báo cáo đánh dấu `flaky`; theo dõi tỉ lệ.
2. Tái hiện: `--repeat-each=50 --workers=4`, có thể giả lập mạng chậm bằng `page.route`.
3. Điều tra: `trace: 'on-first-retry'`, `show-trace` xem call log/DOM/network.
4. Cách ly: `test.fixme` hoặc tag `@quarantine` + ticket có hạn.
5. Sửa nguyên nhân gốc (web-first assertion, dữ liệu duy nhất, locator theo role, chờ response đúng cách).
6. Phòng ngừa: ESLint `no-floating-promises`/`eslint-plugin-playwright`, code review cấm `waitForTimeout`, `networkidle`, `force: true` không lý do.

---

### Q11 (Senior). `force: true` làm gì? Khi nào chấp nhận được?

**Trả lời / Answer:** `force: true` bỏ qua các kiểm tra actionability không thiết yếu (Visible, Stable, Receives Events, Enabled...) và thao tác ngay. Nguy hiểm vì test có thể pass trong khi người dùng thật **không thể** thao tác (nút bị che, bị disabled) → che bug. Chỉ chấp nhận khi có lý do kỹ thuật rõ ràng (ví dụ input file ẩn được style lại, phần tử bị một lớp trong suốt "vô hại" che mà team đã xác nhận), kèm comment giải thích. Thường có cách tốt hơn: thao tác với phần tử mà người dùng thực sự thấy (ví dụ nút của bootstrap-select thay vì `<select>` ẩn trên form Customer của CRM).

---

## Phần 2 — Tình huống thực tế / Real scenarios

### Tình huống 1: Test login "lúc pass lúc fail" trên CI / Login test flaky on CI

**Bối cảnh:** Test sau pass trên máy em nhưng fail ~20% trên CI với `Expected: "https://crm.anhtester.com/admin/" Received: ".../admin/authentication"`.
```ts
await page.getByRole('button', { name: 'Login' }).click();
expect(page.url()).toBe('https://crm.anhtester.com/admin/');
```

**Giải quyết từng bước / Step by step:**
1. Đọc lỗi: URL vẫn là trang login → assertion chạy **trước khi** redirect xong. CI chậm hơn máy local nên lộ ra.
2. Nguyên nhân: `page.url()` + generic `toBe` đọc **ngay lập tức**, không chờ.
3. Sửa bằng web-first:
   ```ts
   await page.getByRole('button', { name: 'Login' }).click();
   await expect(page).toHaveURL('https://crm.anhtester.com/admin/');
   await expect(page).toHaveTitle(/Dashboard/);
   ```
4. Xác nhận: `npx playwright test login.spec.ts --repeat-each=30 --workers=4` → 100% pass.
5. Phòng ngừa: thêm lint rule cấm pattern `expect(page.url())` trong review checklist.

---

### Tình huống 2: Bảng khách hàng đếm sai số dòng / Customer table count is wrong

**Bối cảnh:** Test tìm kiếm khách hàng trên `/admin/clients` thỉnh thoảng báo `Expected: 1, Received: 10` hoặc `Received: 0`.
```ts
await page.locator('input[type="search"][aria-controls="clients"]').fill('Acme');
const n = await page.locator('table#clients tbody tr').count();
expect(n).toBe(1);
```

**Giải quyết từng bước:**
1. `Received: 10` → bảng **chưa lọc xong** (DataTables gửi AJAX sau khi gõ); `count()` đọc ngay danh sách cũ.
2. `Received: 0` hoặc lớn hơn 1 → dữ liệu "Acme" do người khác tạo/xoá trên demo dùng chung.
3. Sửa timing: dùng `toHaveCount` (tự chờ):
   ```ts
   const rows = page.locator('table#clients tbody tr');
   await expect(rows.filter({ hasText: company })).toHaveCount(1);
   ```
4. Sửa dữ liệu: test tự tạo khách hàng tên duy nhất `PW ${Date.now()}`, tìm đúng tên đó, `finally` dọn dẹp.
5. (Tuỳ chọn) Nếu cần chắc chắn request lọc đã về: tạo `page.waitForResponse(r => r.url().includes('/admin/clients/table'))` **trước** khi `fill` — kiểm tra URL AJAX thật trong tab Network trước khi dùng.

---

### Tình huống 3: SPA Book hiển thị trống khi test chạy / Book SPA shows empty data in tests

**Bối cảnh:** Test mở `https://book.anhtester.com/` rồi đọc ngay danh sách sách trên UI → đôi khi rỗng. Đồng nghiệp đề xuất thêm `waitForTimeout(5000)` hoặc `waitUntil: 'networkidle'`.

**Giải quyết từng bước:**
1. Hiểu ứng dụng: SPA React — sự kiện `load` chỉ có khung HTML; dữ liệu đến sau qua `GET /api/book?...` (ví dụ `?limit=1` để lấy tổng số).
2. Từ chối giải pháp ngủ cứng (chậm, vẫn có thể thiếu) và `networkidle` (không ổn định).
3. Chờ đúng tín hiệu — đăng ký trước khi điều hướng:
   ```ts
   const booksLoaded = page.waitForResponse(
     (r) => new URL(r.url()).pathname === '/api/book' && r.request().method() === 'GET',
   );
   await page.goto('https://book.anhtester.com/');
   const res = await booksLoaded;
   await expect(res).toBeOK();
   const { list } = await res.json();
   ```
4. Sau đó assert UI bằng web-first (tự chờ React vẽ), ví dụ dựa trên dữ liệu thật của response:
   ```ts
   // Thay `title` bằng tên trường thật trong response (xem /swagger)
   if (list.length > 0) await expect(page.getByText(String(list[0].title)).first()).toBeVisible();
   ```
5. Nếu mục tiêu chỉ là kiểm tra UI (không phải backend), dùng `page.route` trả dữ liệu cố định → test không phụ thuộc dữ liệu trên server dùng chung:
   ```ts
   await page.route((url) => url.pathname === '/api/book', (route) =>
     route.fulfill({ json: { list: [/* object sách mẫu đúng shape */] } }),
   );
   ```
6. Xác nhận ổn định bằng `--repeat-each=20`.

---

### Tình huống 4: Test bị "giết" sau 30 giây mà không rõ lý do / Test killed at 30s with an unclear error

**Bối cảnh:** Báo cáo chỉ có `Test timeout of 30000ms exceeded.` khi `click()` vào nút "Save" trên form New Customer.

**Giải quyết từng bước:**
1. Hiểu: `actionTimeout` mặc định 0 → `click` chờ đến hết test timeout; lỗi chung chung.
2. Đặt `use: { actionTimeout: 10_000 }` → lỗi mới chi tiết: `locator.click: Timeout 10000ms exceeded ... <div class="modal-backdrop"> intercepts pointer events` (ví dụ) hoặc `resolved to 2 elements` (strict mode).
3. Xử lý theo call log:
   - Bị che → đóng popup/đợi overlay biến mất: `await expect(page.locator('.modal-backdrop')).toBeHidden()`.
   - Trùng nút "Save" → thu hẹp phạm vi: `page.locator('form#client-form').getByRole('button', { name: 'Save' })` (kiểm tra id form thật trong DOM).
4. Mở trace (`show-trace`) để thấy DOM snapshot đúng lúc lỗi, xác nhận giả thuyết.
5. Không dùng `force: true` để "qua" lỗi.
