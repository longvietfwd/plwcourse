# 6. Kiểm tra kiến thức / Knowledge check — Bài 9 (Phần B)

> Quay lại bài học: [README.md](./README.md) · Bài tập: [bai-tap.md](./bai-tap.md)

Phần này gồm **câu hỏi phỏng vấn** (Junior → Senior) với câu trả lời đầy đủ, và **tình huống thực tế** kèm cách giải từng bước.
*Interview questions with full answers, followed by real-world troubleshooting scenarios.*

---

## A. Câu hỏi phỏng vấn / Interview questions

### Câu 1 (Junior) — Native dialog là gì? Vì sao không click được nút "OK" bằng locator?
**What is a native dialog and why can't a locator click its OK button?**

**Trả lời:** Native dialog là hộp thoại do **trình duyệt** tạo khi JavaScript gọi `alert()`, `confirm()`, `prompt()` hoặc khi có `beforeunload`. Nó không phải phần tử HTML, không nằm trong DOM, nên locator (vốn tìm trong DOM) không thấy. Playwright cung cấp sự kiện `dialog` trên `page`; ta xử lý bằng `dialog.accept()` / `dialog.dismiss()`.
*It's drawn by the browser, not part of the DOM; handle it through the `dialog` event.*

```ts
page.once('dialog', (d) => d.accept());
await page.getByRole('button', { name: 'Delete' }).click();
```

---

### Câu 2 (Junior) — Nếu không đăng ký listener `dialog` thì chuyện gì xảy ra? Còn nếu đăng ký mà không xử lý?
**What happens with no dialog listener? And with a listener that doesn't handle it?**

**Trả lời:**
- **Không có listener:** Playwright **tự động dismiss**. `alert` đóng lại; `confirm` trả `false`; `prompt` trả `null`. Nguy hiểm: test xoá dữ liệu có thể "chạy qua" mà không xoá gì — nếu test không assert hậu quả, nó vẫn pass (false positive).
- **Có listener nhưng không gọi `accept`/`dismiss`:** dialog vẫn mở, JavaScript của trang bị chặn, hành động (click) bị treo đến timeout.

Kết luận: luôn xử lý dialog **và** assert hậu quả (ví dụ dòng biến mất).

---

### Câu 3 (Junior+) — Khác nhau giữa `page.on`, `page.once` và `page.waitForEvent('dialog')`?
**Difference between `on`, `once` and `waitForEvent` for dialogs?**

| | `page.on` | `page.once` | `page.waitForEvent` |
|---|---|---|---|
| Số lần | Mọi dialog tới khi `off` | 1 dialog kế tiếp | 1 dialog, trả Promise |
| Kiểu code | Callback | Callback | `await` tuần tự |
| Dùng khi | Chính sách chung (vd. fixture log + dismiss) | Đa số trường hợp: 1 hành động → 1 dialog | Cần assert dialog trước khi quyết định accept/dismiss |
| Rủi ro | Quên gỡ → ảnh hưởng các bước sau | Ít | Phải tạo promise **trước** hành động và không `await` click trước khi nhận dialog |

---

### Câu 4 (Junior+) — Làm sao thao tác trên tab mới mở từ link `target="_blank"`?
**How do you work with a tab opened by `target="_blank"`?**

**Trả lời:** Tạo promise `page.waitForEvent('popup')` **trước** khi click, rồi `await` để lấy `Page` mới; thao tác trên biến đó. `page` cũ vẫn trỏ tab cũ.

```ts
const popupPromise = page.waitForEvent('popup');
await page.getByRole('link', { name: 'Open' }).click();
const popup = await popupPromise;
await expect(popup).toHaveURL(/book\.anhtester\.com/);
```

Dùng `context.waitForEvent('page')` khi tab mới không do page hiện tại mở (hoặc muốn theo dõi mọi tab trong context). Nếu chỉ cần kiểm tra link, assert `href`/`target` thay vì mở tab.

---

### Câu 5 (Middle) — `frameLocator`, `locator.contentFrame()` và `page.frame()` khác nhau thế nào?
**`frameLocator` vs `contentFrame()` vs `page.frame()`?**

**Trả lời:**
- `page.frameLocator(selector)` → `FrameLocator`: lười (lazy), **tự chờ** iframe; dùng để tìm locator bên trong. Cách chính để thao tác UI.
- `locator.contentFrame()` → cũng trả `FrameLocator`, nhưng xuất phát từ một **Locator trỏ vào thẻ `<iframe>`** (ví dụ `page.getByTitle('Editor').contentFrame()`). Ngược lại, `frameLocator.owner()` trả về Locator của thẻ iframe.
- `page.frame({ name | url })` → `Frame | null`: đối tượng frame thật, **không chờ**; dùng khi cần `frame.url()`, `frame.evaluate()`...

Ví dụ thực tế: TinyMCE của Perfex CRM — `page.locator('iframe[id$="_ifr"]').contentFrame().locator('body#tinymce')`.

---

### Câu 6 (Middle) — Playwright xử lý Shadow DOM thế nào? Closed shadow root thì sao?
**How does Playwright handle Shadow DOM, open vs closed?**

**Trả lời:** Mọi locator CSS và `getBy*` của Playwright **tự xuyên qua open shadow root** — không cần cú pháp đặc biệt. Ngoại lệ: **XPath không xuyên** shadow DOM. **Closed** shadow root thì Playwright không truy cập được (cả `element.shadowRoot` cũng `null`). Cách xử lý closed root: (1) đề nghị dev dùng `open` hoặc thêm hook cho môi trường test; (2) phương án cuối: `page.addInitScript` ghi đè `Element.prototype.attachShadow` để ép `mode: 'open'` — chỉ trong test, có ghi chú lý do.

---

### Câu 7 (Middle) — Vì sao `allTextContents()` đôi khi trả về mảng rỗng trong khi bảng có dữ liệu?
**Why does `allTextContents()` sometimes return `[]` even though the table has data?**

**Trả lời:** `allTextContents()`, `allInnerTexts()`, `.all()`, `count()`, `evaluateAll()` **không tự chờ** — chúng chụp trạng thái DOM **ngay lúc gọi**. Với DataTables của CRM (tải bằng AJAX), lúc gọi bảng có thể chưa render. Cách sửa: chờ bằng web-first assertion trước (`await expect(rows.first()).toBeVisible()` hoặc `toHaveCount(n)`), hoặc assert trực tiếp bằng `await expect(cells).toHaveText([...])` (tự retry).

---

### Câu 8 (Middle+) — Làm sao kiểm tra một cột đã được sắp xếp đúng? Có bẫy gì?
**How do you verify a column is sorted, and what are the traps?**

**Trả lời:**
1. Bấm header, **chờ trạng thái sort** (`aria-sort`, class `sorting_asc`, hoặc processing indicator biến mất / `waitForResponse`).
2. Đọc giá trị cột, chuẩn hoá (`trim`, bỏ chữ phụ, đổi sang số/timestamp nếu là số/ngày).
3. So sánh với **bản sao** đã sort: `expect(values).toEqual([...values].sort(cmp))`.

Bẫy: `values.sort()` làm thay đổi chính mảng → assertion luôn đúng; so sánh số/ngày như chuỗi (`'10' < '9'`); khác biệt collation giữa DB và `localeCompare` (dấu tiếng Việt, ký tự đặc biệt); với server-side pagination chỉ kiểm tra được **trang hiện tại** — logic sort toàn bộ nên kiểm ở tầng API.

---

### Câu 9 (Middle+) — Vì sao test chọn ngày fail trên CI nhưng pass trên máy em?
**Why does a date test pass locally but fail on CI?**

**Trả lời:** Thường do **múi giờ**: máy dev ở `Asia/Ho_Chi_Minh` (UTC+7), CI chạy UTC. Code dùng `new Date().toISOString().slice(0,10)` hoặc `getDate()` ra ngày khác nhau giữa hai môi trường, nhất là từ 00:00–06:59 giờ VN. Ngoài ra trình duyệt và Node có thể dùng múi giờ khác nhau. Cách sửa:
- `use: { timezoneId: 'Asia/Ho_Chi_Minh' }` trong config cho trình duyệt.
- Tính ngày trong Node bằng `Intl.DateTimeFormat(..., { timeZone: 'Asia/Ho_Chi_Minh' })`.
- Cố định thời gian bằng `page.clock.setFixedTime(...)` và truyền "today" cố định vào hàm tính ngày → test không phụ thuộc ngày chạy (cuối tháng, năm nhuận).

---

### Câu 10 (Senior) — Khi nào nên và không nên dùng `evaluate()`?
**When should and shouldn't you use `evaluate()`?**

**Trả lời:**
- **Nên:** đọc thứ không có API Playwright (localStorage, sessionStorage, biến toàn cục, DataTables API, `scrollY`); đọc dữ liệu lớn trong một lượt (`evaluateAll`); chuẩn bị môi trường (`addInitScript`).
- **Không nên:** click/fill/submit bằng JS — bỏ qua actionability check (visible, enabled, stable, không bị che), không bắn đủ chuỗi sự kiện → test pass dù người dùng thật không làm được (false positive). Không dùng để assert vì không retry — dùng `expect(locator)`.
- Lưu ý kỹ thuật: hàm chạy trong trình duyệt, không thấy biến closure của test → truyền bằng `arg` (một object); giá trị trả về phải serializable; `evaluateAll` không chờ.
- Ở cấp team: gom `evaluate` vào Page Object/utility, mỗi chỗ có comment lý do; code review nên chặn `evaluate(() => el.click())`.

---

### Câu 11 (Senior) — Thiết kế Page Object cho bảng DataTables dùng chung cho nhiều màn hình như thế nào?
**How would you design a reusable Page Object for DataTables tables?**

**Trả lời:** Tách một **component** `DataTable(root: Locator)`:
- `headers()`, `columnIndex(name)` — tính chỉ số từ tên cột, ném lỗi rõ ràng nếu không có.
- `column(name)`, `cell(rowText, column)`, `rowBy(text)` — trả **Locator** (để test dùng web-first assertion), không trả chuỗi tĩnh.
- `search(text)`, `sortBy(column, dir)`, `nextPage()` — mỗi hàm tự **chờ trạng thái ổn định** (processing ẩn, `aria-sort`, hoặc `waitForResponse`).
- `snapshot()` dùng `evaluateAll` cho đọc nhanh khi cần.
- Màn hình cụ thể (`CustomersPage`, `InvoicesPage`) **có** một `DataTable` (composition) và thêm hành vi nghiệp vụ (`deleteCustomer` xử lý confirm).
Lợi ích: thay đổi DOM của DataTables chỉ sửa một chỗ; test đọc như kịch bản nghiệp vụ.

---

## B. Tình huống thực tế / Real scenarios

### Tình huống 1 — Test "xoá khách hàng" luôn pass, nhưng khách hàng vẫn còn trên CRM
**Scenario 1 — "Delete customer" test always passes but the customer is still there.**

Code hiện tại:
```ts
await row.hover();
await row.getByRole('link', { name: 'Delete' }).click();
await expect(page.getByText('Customer deleted')).toBeHidden();   // ❌ luôn đúng
```

**Cách giải từng bước / Step by step:**
1. **Chẩn đoán:** link Delete của Perfex gọi `confirm()` gốc. Không có listener → Playwright tự **dismiss** → `confirm` trả `false` → không xoá. Assertion `toBeHidden` của một thông báo không bao giờ xuất hiện thì luôn đúng → false positive.
2. **Xác nhận:** chạy với `--debug` hoặc thêm tạm `page.on('dialog', d => { console.log(d.type(), d.message()); return d.dismiss(); })` → thấy log `confirm Are you sure...`.
3. **Sửa:** đăng ký `page.once('dialog', d => d.accept())` **trước** click.
4. **Assert hậu quả thật:** dòng biến mất.
5. **Đóng gói** vào `CustomersPage.deleteCustomer()` để không ai lặp lại lỗi.

```ts
page.once('dialog', (d) => d.accept());
await row.getByRole('link', { name: 'Delete' }).click();
await expect(row).toHaveCount(0);
```

Bài học: assertion "phủ định" (`toBeHidden`, `toHaveCount(0)`) phải gắn với thứ **chắc chắn đã tồn tại** trước đó.

---

### Tình huống 2 — Không gõ được nội dung bài viết Knowledge Base
**Scenario 2 — Can't type into the Knowledge Base article editor.**

Lỗi: `locator.fill: Timeout ... waiting for locator('#tinymce')` hoặc `fill` vào `textarea[name="description"]` báo "element is not visible".

**Cách giải:**
1. Inspect: ô soạn thảo là TinyMCE → nội dung nằm trong `<iframe id="..._ifr">`, `<body id="tinymce" contenteditable="true">`; textarea gốc bị ẩn.
2. Dùng `contentFrame()` để vào iframe; chờ TinyMCE khởi tạo bằng assertion.
3. `fill` hoạt động với phần tử contenteditable; nếu editor cần sự kiện gõ phím (autocomplete, mention), dùng `pressSequentially`.
4. Kiểm tra lại bằng `toContainText`.
5. Không bấm Save trên demo dùng chung (hoặc nếu bấm thì xoá bài viết sau đó).

```ts
const editor = page.locator('iframe[id$="_ifr"]').first().contentFrame().locator('body#tinymce');
await expect(editor).toBeVisible();
await editor.fill('Nội dung bài viết');
await expect(editor).toContainText('Nội dung bài viết');
```

---

### Tình huống 3 — Test đọc bảng Customers flaky: lúc đúng lúc sai sau khi search
**Scenario 3 — Flaky Customers table reading after search.**

Code hiện tại:
```ts
await page.locator('input[aria-controls="clients"]').fill(company);
const firstCompany = await page.locator('#clients tbody tr td:nth-child(2)').first().innerText(); // ❌
expect(firstCompany).toContain(company);
```

**Cách giải:**
1. **Chẩn đoán:** DataTables gửi AJAX sau khi gõ (có debounce). `innerText()` đọc ngay → có lúc đọc **bảng cũ** (trước khi lọc).
2. **Cách 1 — assertion tự chờ (khuyên dùng):**
   ```ts
   const row = page.locator('#clients tbody tr').filter({ hasText: company });
   await expect(row).toHaveCount(1);
   ```
3. **Cách 2 — chờ đúng response** khi cần đồng bộ với mạng:
   ```ts
   const resp = page.waitForResponse((r) => r.url().includes('/admin/clients/table') && r.ok());
   await search.fill(company);
   await resp;
   ```
4. **Bỏ chỉ số cột cứng** (`nth-child(2)`) → dùng `DataTable.cell(company, 'Company')`.
5. Chạy lặp để xác nhận hết flaky: `npx playwright test customers.spec.ts --repeat-each=20`.

---

### Tình huống 4 — Test chọn "ngày mai" fail lúc 6 giờ sáng trên CI
**Scenario 4 — "Tomorrow" date test fails around 6 AM on CI.**

Code hiện tại:
```ts
const tomorrow = new Date(Date.now() + 86_400_000).toISOString().slice(0, 10); // ❌ UTC
await page.getByLabel('Due date').fill(tomorrow);
await expect(page.getByText(`Due: ${tomorrow}`)).toBeVisible();
```

**Cách giải:**
1. **Chẩn đoán:** `toISOString()` là UTC. Lúc 06:00 sáng 27/11 giờ VN = 23:00 UTC ngày 26 → "ngày mai" theo UTC là 27/11, nhưng ứng dụng (giờ VN) mong 28/11.
2. **Đồng bộ múi giờ trình duyệt:** `use: { timezoneId: 'Asia/Ho_Chi_Minh' }` trong config.
3. **Tính ngày theo giờ VN** trong Node: `vnIsoDate(addDays(now, 1))` (README mục 7).
4. **Cố định thời gian** để tái hiện lỗi chắc chắn và chống tái phát:
   ```ts
   test.use({ timezoneId: 'Asia/Ho_Chi_Minh' });
   test('tomorrow at 06:00 VN', async ({ page }) => {
     const now = new Date('2026-11-27T06:00:00+07:00');
     await page.clock.setFixedTime(now);
     // ... mở trang (page.goto) ...
     const tomorrow = vnIsoDate(addDays(now, 1));            // '2026-11-28'
     await page.getByLabel('Due date').fill(tomorrow);
     await expect(page.getByLabel('Due date')).toHaveValue(tomorrow);
   });
   ```
5. Thêm test biên: 23:30 ngày 31/12, 00:15 ngày 1/3 năm nhuận.

---

> Quay lại: [README.md](./README.md) · [bai-tap.md](./bai-tap.md)
