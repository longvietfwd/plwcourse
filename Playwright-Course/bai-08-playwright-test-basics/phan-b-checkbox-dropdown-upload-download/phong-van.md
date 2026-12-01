# 6. Kiểm tra kiến thức / Knowledge check — Bài 8 (Phần B)

> Phần này mô phỏng buổi phỏng vấn thật: câu hỏi từ Junior đến Senior, kèm câu trả lời đầy đủ. Cuối file là các **tình huống thực tế** và cách xử lý từng bước.
> *Interview-style questions from junior to senior, followed by real-world scenarios.*

---

## Câu hỏi phỏng vấn / Interview Q&A

### Q1 (Junior) — `click()` và `check()` khác nhau thế nào khi dùng với checkbox? / How do `click()` and `check()` differ on a checkbox?

**Trả lời:** `click()` chỉ mô phỏng một cú click → **đảo** trạng thái hiện tại; nếu checkbox đã tick, click sẽ bỏ tick. `check()` đảm bảo **trạng thái cuối** là đã tick: nếu đã tick thì không làm gì; nếu chưa thì click và sau đó **kiểm tra lại**, nếu trạng thái không đổi sẽ ném lỗi. Vì vậy `check()` cho test xác định (deterministic) và an toàn khi chạy lại.
*`click()` toggles; `check()` ensures the checked state and verifies it afterwards.*

---

### Q2 (Junior) — Làm sao kiểm tra một checkbox **không** được tick? / How do you assert a checkbox is NOT checked?

**Trả lời:** Hai cách tương đương:
```ts
await expect(box).not.toBeChecked();
await expect(box).toBeChecked({ checked: false });
```
Cách thứ hai tiện khi giá trị mong đợi là biến boolean: `toBeChecked({ checked: expected })`. Không nên dùng `expect(await box.isChecked()).toBe(false)` vì `isChecked()` đọc một lần, không tự retry.
*Use web-first assertions; avoid `isChecked()` inside `expect` because it doesn't retry.*

---

### Q3 (Junior) — Có `uncheck()` được radio button không? / Can you uncheck a radio button?

**Trả lời:** Không. Radio trong một nhóm luôn có tối đa một lựa chọn và người dùng không thể "bỏ chọn" bằng click; Playwright ném lỗi khi gọi `uncheck()` (hoặc `setChecked(false)`) lên radio. Muốn đổi, hãy `check()` một radio **khác** trong cùng nhóm rồi khẳng định radio cũ `not.toBeChecked()`.
*No — check another radio in the same group instead.*

---

### Q4 (Junior+) — `selectOption` nhận những dạng tham số nào? / What argument forms does `selectOption` accept?

**Trả lời:**
- `string` — khớp **value hoặc label**: `selectOption('vn')`.
- `{ value }`, `{ label }`, `{ index }` — chỉ định rõ tiêu chí.
- Mảng các dạng trên — cho `<select multiple>`; lần gọi mới **thay thế** lựa chọn cũ.
- `[]` — bỏ chọn tất cả.

Hàm trả về `Promise<string[]>` là các value đã chọn. Nó tự chờ cho đến khi option tồn tại (hữu ích khi option tải bằng AJAX). Assertion: `toHaveValue` (một) / `toHaveValues` (nhiều).
*String matches value or label; objects target value/label/index; arrays for multi-select; returns selected values.*

---

### Q5 (Middle) — Vì sao không dùng được `selectOption` cho dropdown Country trên CRM? / Why can't you use `selectOption` for the CRM Country dropdown?

**Trả lời:** Country dùng **bootstrap-select**: `<select id="country">` thật bị ẩn, cái người dùng thấy là `button[data-id="country"]` và một menu `<ul>` dựng bằng JS. `selectOption` yêu cầu `<select>` **hiển thị và enable** → báo lỗi "element is not visible". Ép bằng `{ force: true }` có thể đổi value của select ẩn nhưng **giao diện không cập nhật** và không đi qua luồng sự kiện người dùng → test có thể pass trong khi UI hỏng. Cách đúng: click nút, gõ vào ô live search, click option, khẳng định nút hiển thị text đã chọn — tốt nhất đóng gói thành component object.
*It's a custom widget over a hidden select; interact like a user instead.*

---

### Q6 (Middle) — `setInputFiles` hoạt động thế nào và khi nào cần sự kiện `filechooser`? / How does `setInputFiles` work and when do you need `filechooser`?

**Trả lời:** `setInputFiles` gán trực tiếp danh sách file vào `<input type="file">` (bỏ qua hộp thoại của hệ điều hành) và bắn `input`/`change`. Nó **không yêu cầu input hiển thị**. Nhận: đường dẫn, mảng đường dẫn, object `{ name, mimeType, buffer }`, mảng object, hoặc `[]` để xoá. Dùng `filechooser` khi **không có** input ổn định để locate — ví dụ input được tạo động lúc click nút "Upload". Khi đó:
```ts
const p = page.waitForEvent('filechooser');
await page.getByRole('button', { name: 'Upload' }).click();
const chooser = await p;
await chooser.setFiles('data/a.csv');
```
*`setInputFiles` targets the input directly; `filechooser` intercepts the dialog when there's no reachable input.*

---

### Q7 (Middle) — Vì sao phải tạo `waitForEvent('download')` **trước** khi click? / Why create the download wait before clicking?

**Trả lời:** Sự kiện `download` có thể bắn **ngay** khi click. Nếu ta click xong mới bắt đầu chờ, sự kiện có thể đã qua → test treo đến timeout (race condition). Mẫu đúng: tạo promise (chưa `await`), thực hiện click, rồi `await` promise. Cũng sai nếu `await page.waitForEvent('download')` **trước** click vì code sẽ đứng chờ mãi, không bao giờ tới dòng click. Dạng `Promise.all([waitForEvent, click])` cũng đúng.
*Start listening before the action, but don't await until after the action.*

---

### Q8 (Middle+) — `download.path()` và `download.saveAs()` khác gì? Lưu file ở đâu? / Difference between `path()` and `saveAs()`?

**Trả lời:** Playwright tải file vào thư mục tạm với tên ngẫu nhiên. `path()` chờ tải xong và trả về đường dẫn tạm đó — file **bị xoá khi browser context đóng**. `saveAs(path)` sao chép tới vị trí ta chọn, giữ lại sau test. Nên lưu vào `testInfo.outputPath(download.suggestedFilename())`: mỗi test/retry có thư mục riêng trong `test-results/`, không đè nhau khi chạy song song, và có thể `testInfo.attach` vào report. Với file lớn mà chỉ cần đọc, dùng `createReadStream()` không cần lưu.
*`path()` is temporary; `saveAs()` persists; use `testInfo.outputPath` for isolation.*

---

### Q9 (Senior) — Kiểm tra một chức năng Export như thế nào cho "đủ"? / How do you thoroughly test an Export feature?

**Trả lời:**
1. **Chuẩn bị dữ liệu xác định**: tạo bản ghi duy nhất (`Date.now()`/faker) qua API hoặc UI.
2. Export (đúng thứ tự promise), kiểm tra `failure()` là `null`, `suggestedFilename()` đúng mẫu (regex nếu có ngày).
3. Đọc nội dung bằng thư viện phù hợp (`csv-parse`, `exceljs`, `pdf-parse`), xử lý **BOM/encoding** (tiếng Việt), `\r\n`.
4. Khẳng định: header đúng thứ tự, có bản ghi vừa tạo, giá trị khớp UI/API, số dòng khớp bộ lọc.
5. Đính kèm file vào report; dọn dẹp dữ liệu trong `afterEach`/fixture.
6. Test biên: danh sách rỗng, ký tự đặc biệt (dấu phẩy, ngoặc kép, emoji), khối lượng lớn (timeout riêng).
*Deterministic data, content-level assertions, encoding, attachments, cleanup, edge cases.*

---

### Q10 (Senior) — Thiết kế Page Object cho các control này ra sao để dễ bảo trì? / How do you design POM for these controls?

**Trả lời:**
- Tách **component object** cho widget lặp lại (`BootstrapSelect`, `FileUploader`) — mỗi page chỉ khởi tạo với `dataId`.
- API mang nghĩa nghiệp vụ, nhận dữ liệu: `setRememberMe(true)` (dùng `setChecked`), `country.choose('Vietnam')`, `downloadSample(): Promise<Download>`.
- Method trả về promise download **đã đăng ký trước click** → không ai dùng sai thứ tự.
- Logic thuần (parse CSV, build CSV) để trong `utils/` — có thể unit test.
- Hạ tầng (lưu download, attach report) đưa vào **fixture**.
- Selector không xuất hiện trong file test.
*Component objects, intention-revealing APIs, fixtures for infrastructure, no selectors in tests.*

---

### Q11 (Senior) — Upload file lớn hoặc nhiều file trong CI cần chú ý gì? / Concerns for large/multiple uploads in CI?

**Trả lời:** Buffer truyền qua giao thức có giới hạn kích thước (file rất lớn nên dùng đường dẫn thật). Đường dẫn phải tương đối project (Windows vs Linux khác dấu phân cách → dùng `path.join`/`path.resolve`). Sinh file trong `testInfo.outputPath` để không xung đột khi song song. Chờ **phản hồi server** (`page.waitForResponse`) hoặc thông báo thành công thay vì chỉ kiểm tra tên file trên UI. Đặt timeout riêng cho bước upload chậm. Dọn dữ liệu đã import.
*Protocol size limits, portable paths, per-test output, assert server response, timeouts, cleanup.*

---

## Tình huống thực tế / Real scenarios

### Tình huống 1 — Test "Remember me" lúc pass lúc fail / Flaky "Remember me" test

**Bối cảnh:** Test login dùng `await page.click('#remember')` rồi `expect(await page.isChecked('#remember')).toBe(true)`. Trên máy dev pass, trên CI thỉnh thoảng fail.

**Phân tích & xử lý từng bước:**
1. Mở trace (`npx playwright show-trace`) → thấy checkbox **đã tick sẵn** ở một số lần chạy (trình duyệt/autofill hoặc dùng `storageState` cũ) → click làm **bỏ** tick.
2. `isChecked()` đọc ngay, không chờ JS của trang xử lý xong.
3. Sửa: dùng `check()` (idempotent, tự xác minh) và assertion web-first:
```ts
const remember = page.getByRole('checkbox', { name: 'Remember me' });
await remember.check();
await expect(remember).toBeChecked();
```
4. Đưa vào `LoginPage.login(user, pass, remember)` với `setChecked(remember)`.
5. Xác minh bằng `--repeat-each=20` trên CI.

---

### Tình huống 2 — Chọn Country bị lỗi hoặc chọn nhầm nước / Wrong country selected

**Bối cảnh:** Code `await page.locator('.dropdown-menu li a', { hasText: 'Guinea' }).click()` báo lỗi *strict mode violation: resolved to 3 elements* (Guinea, Guinea-Bissau, Equatorial Guinea) — hoặc tệ hơn, `.first()` chọn nhầm.

**Xử lý từng bước:**
1. **Scope** vào đúng dropdown: `page.locator('div.bootstrap-select', { has: page.locator('button[data-id="country"]') })` — trang còn Currency, Groups cũng có `.dropdown-menu`.
2. Gõ live search để thu hẹp danh sách.
3. Khớp **chính xác** bằng regex có neo đầu/cuối:
```ts
await wrapper.locator('.dropdown-menu li a')
  .filter({ hasText: /^\s*Guinea\s*$/ })
  .click();
```
4. Khẳng định kết quả: `await expect(toggle).toContainText('Guinea')` và kiểm tra `#country option:checked` `toHaveText('Guinea')`.
5. Đóng gói vào `BootstrapSelect.choose()` có `escapeRegex` để dùng chung.

---

### Tình huống 3 — Test download treo 30 giây rồi timeout / Download test hangs until timeout

**Bối cảnh:**
```ts
await page.getByRole('button', { name: 'Export' }).click();
const download = await page.waitForEvent('download'); // Timeout 30000ms exceeded
```

**Xử lý từng bước:**
1. Nguyên nhân 1 — **thứ tự promise**: download bắt đầu ngay khi click, listener đăng ký muộn. Sửa:
```ts
const downloadPromise = page.waitForEvent('download');
await page.getByRole('button', { name: 'Export' }).click();
const download = await downloadPromise;
```
2. Nguyên nhân 2 — file **mở trong tab mới** (PDF viewer) thay vì tải về: kiểm tra trace thấy có page mới → dùng `context.waitForEvent('page')` và kiểm tra URL/response thay vì `download`.
3. Nguyên nhân 3 — export **bất đồng bộ** (server tạo file mất 1 phút rồi mới tải): tăng timeout riêng `page.waitForEvent('download', { timeout: 90_000 })`, không tăng timeout toàn cục.
4. Sau khi nhận được: kiểm tra `await download.failure()` là `null`, `saveAs(testInfo.outputPath(...))`, đọc và assert nội dung.

---

### Tình huống 4 — Upload chạy trên máy em nhưng fail trên CI Linux / Upload works locally but fails on Linux CI

**Bối cảnh:** `await input.setInputFiles('C:\\Users\\me\\Desktop\\customers.csv')` → CI báo *ENOENT: no such file or directory*.

**Xử lý từng bước:**
1. Không dùng đường dẫn tuyệt đối máy cá nhân. Chọn một trong hai:
   - Đặt file vào repo `test-data/customers.csv` và dùng `path.resolve('test-data', 'customers.csv')` (tương đối thư mục chạy lệnh — project root).
   - Hoặc sinh nội dung bằng buffer — dữ liệu duy nhất mỗi lần chạy:
```ts
await input.setInputFiles({
  name: `customers-${Date.now()}.csv`,
  mimeType: 'text/csv',
  buffer: Buffer.from(`Company\n"PW ${Date.now()}"\n`),
});
```
2. Kiểm tra tên file phân biệt hoa thường (Linux phân biệt `Customers.csv` ≠ `customers.csv`).
3. Khẳng định server nhận file (thông báo/bản xem trước) chứ không chỉ tên file trên input.

---

⬅️ [Quay lại bài giảng / Back to lesson](./README.md) · [Bài tập / Exercises](./bai-tap.md)
