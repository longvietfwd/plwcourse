# 6. Kiểm tra kiến thức / Knowledge check — Bài 12 (Phần A): API Testing

> Câu hỏi phỏng vấn từ Junior đến Senior, kèm câu trả lời đầy đủ, và các tình huống thực tế với Book API `https://book.anhtester.com`.
> Interview questions (junior → senior) with full answers, plus real scenarios.

## Mục lục / Table of contents

- [Phần 1 — Câu hỏi phỏng vấn / Interview Q&A](#phần-1--câu-hỏi-phỏng-vấn--interview-qa)
- [Phần 2 — Tình huống thực tế / Real scenarios](#phần-2--tình-huống-thực-tế--real-scenarios)

---

## Phần 1 — Câu hỏi phỏng vấn / Interview Q&A

### Q1 (Junior). 401 khác 403 thế nào? 400 khác 500 thế nào? / 401 vs 403, 400 vs 500?

**Trả lời / Answer:**
- **401 Unauthorized** = chưa xác thực: thiếu token, token sai hoặc hết hạn → "Bạn là ai?". *Not authenticated.*
- **403 Forbidden** = đã biết bạn là ai nhưng **không có quyền** → "Bạn không được làm việc này". *Authenticated but not allowed.*
- **400 Bad Request** = client gửi sai (thiếu field, sai kiểu) — lỗi phía người gọi; **500 Internal Server Error** = server hỏng khi xử lý.
- Ý nghĩa cho tester: nếu gửi dữ liệu sai (vd. tên category 30 ký tự) mà nhận **500** → đó là **bug** (server phải validate và trả 4xx).

### Q2 (Junior). `res.ok()`, `expect(res).toBeOK()` và `expect(res.status()).toBe(200)` khác nhau ra sao?

**Trả lời:**

| Cách | Kiểm tra | Khi fail |
|---|---|---|
| `res.ok()` | Trả boolean `true` nếu 200–299 | Không tự fail; phải bọc trong `expect` |
| `await expect(res).toBeOK()` | 2xx | Message có status + thông tin response (dễ debug) |
| `expect(res.status()).toBe(201)` | **Đúng một mã** | Chỉ báo 2 con số (nên thêm custom message chứa body) |

Dùng `toBeOK()` khi chỉ cần "thành công"; dùng `status()` chính xác khi hợp đồng API quy định mã cụ thể (201 cho tạo mới, 204 cho xoá...). Với test negative luôn dùng mã chính xác.

### Q3 (Junior). Fixture `request`, `page.request` và `playwright.request.newContext()` khác nhau thế nào?

**Trả lời:**
- `request`: `APIRequestContext` tạo cho **mỗi test**, lấy `baseURL`, `extraHTTPHeaders` từ config, tự dispose. Không cần browser.
- `page.request`: gắn với browser context của `page` → **dùng chung cookie** với trình duyệt; hữu ích khi đã login UI bằng cookie rồi gọi API cùng phiên.
- `playwright.request.newContext()` (hoặc `import { request } from '@playwright/test'`): bạn tự tạo, tự cấu hình (header token, `storageState`), **phải tự `dispose()`**. Dùng trong worker fixture/`beforeAll` vì fixture `request` là test-scoped.

### Q4 (Junior+). PUT khác PATCH thế nào? Idempotent là gì?

**Trả lời:** PUT **thay thế** toàn bộ tài nguyên (thiếu field có thể bị xoá); PATCH **sửa một phần**. Idempotent = gọi nhiều lần cho cùng kết quả trạng thái như gọi một lần: GET, PUT, DELETE là idempotent; POST thì không (gọi 2 lần có thể tạo 2 bản ghi). Hệ quả khi test: retry một POST thất bại có thể tạo dữ liệu trùng → cleanup phải tìm theo prefix; DELETE trong cleanup nên chấp nhận 404 để idempotent. Book API: `PUT /api/category-book` cần đủ `{ name, newName, isActive }`.

### Q5 (Middle). `data`, `form`, `multipart` khác nhau thế nào? Khi nào tự đặt `Content-Type`?

**Trả lời:**
- `data` object → JSON, header `application/json`.
- `form` → `application/x-www-form-urlencoded` (`a=1&b=2`).
- `multipart` → `multipart/form-data; boundary=...`, cho phép file (`{ name, mimeType, buffer }` hoặc `fs.createReadStream`).
- **Gần như không bao giờ** tự đặt `Content-Type`: Playwright tự đặt đúng; với multipart nếu tự đặt sẽ **thiếu boundary** → server không parse được. Chỉ đặt khi API yêu cầu kiểu đặc biệt (vd. `application/vnd.api+json`) và khi đó truyền `data` dạng string/Buffer.

### Q6 (Middle). Bạn quản lý token cho test API như thế nào khi chạy song song?

**Trả lời:**
1. **Không** hard-code token (hết hạn, lộ bí mật).
2. **Worker-scoped fixture** `authToken`: mỗi worker đăng ký/đăng nhập một user riêng **một lần** → nhanh và cô lập dữ liệu giữa các worker.
3. Fixture test-scoped `authedApi = playwright.request.newContext({ extraHTTPHeaders: { Authorization: \`Bearer ${token}\` } })` → client nhận context này.
4. Nếu token hết hạn sớm hơn thời gian chạy → refresh trong fixture hoặc lấy token theo test.
5. Không log token; credential thật (nếu có) nằm trong `.env`/secret CI, đọc qua `process.env`.

### Q7 (Middle). Làm sao xử lý pagination an toàn trong test?

**Trả lời:** dùng `params` (`limit`, `page`, `search`, `sort`, `sortBy`) thay vì nối chuỗi; viết hàm `fetchAll` với **max guard** (`for page <= maxPages`) — không `while (true)`; điều kiện dừng: trang thiếu phần tử (`list.length < limit`) hoặc dựa vào `total/totalPage` nếu API trả về (**cần kiểm tra** với Book API); phát hiện trang lặp (API bỏ qua `page`); ném lỗi khi vượt giới hạn thay vì trả dữ liệu thiếu. Test biên: `page=0`, `limit=0`, trang rất lớn. Nhớ dữ liệu có thể thay đổi giữa hai lần gọi trang.

### Q8 (Middle+). Vì sao nên tạo dữ liệu qua API rồi test UI? Có rủi ro gì?

**Trả lời:** API setup nhanh hơn nhiều, ít flaky, test UI chỉ tập trung vào điều UI chịu trách nhiệm (hiển thị, tương tác). Rủi ro: (1) API tạo dữ liệu "hợp lệ với API" nhưng khác dữ liệu UI tạo (thiếu field mặc định) → vẫn cần **vài** test E2E tạo qua UI; (2) phải dọn dữ liệu; (3) UI có thể cache → cần reload/điều hướng sau khi tạo; (4) cookie UI và token API là hai cơ chế khác nhau — phải đăng nhập UI riêng hoặc dùng `storageState`.

### Q9 (Senior). Thiết kế một API framework với Playwright gồm những lớp nào?

**Trả lời:**
- **Config**: `BOOK_URL`, `ENDPOINTS` (một nơi sửa).
- **Models**: `interface` cho request/response; generic `Paged<T>`.
- **Clients** (mỗi tài nguyên một class, nhận `APIRequestContext` qua constructor): method thô trả `APIResponse` cho test negative + method happy-path assert status và trả dữ liệu có kiểu (`expectJson<T>`).
- **Services** (tuỳ chọn): luồng nghiệp vụ nhiều bước (tạo category → tạo sách thuộc category → đặt hàng).
- **Builders/Factories**: dữ liệu mặc định hợp lệ + unique, fluent override.
- **Fixtures**: `authToken` (worker), `authedApi`, clients, `cleanup` (LIFO, idempotent, teardown trước context).
- **Cross-cutting**: attach request/response khi fail, trace id header, schema validation tập trung.
- Nguyên tắc: test đọc như đặc tả nghiệp vụ, không chứa URL/token/dispose; tránh God-class static.

### Q10 (Senior). Làm sao đảm bảo cleanup luôn chạy và không che lỗi thật?

**Trả lời:** đăng ký cleanup **ngay khi biết định danh** (trước/ngay sau create) trong fixture `cleanup`; teardown chạy sau `use()` kể cả khi test fail; chạy LIFO (con trước cha); mỗi bước bọc `try/catch`, gom lỗi và `testInfo.attach` thay vì throw (throw trong teardown sẽ ghi đè/che lỗi gốc); DELETE chấp nhận 404; fixture `cleanup` phụ thuộc `authedApi` để context chưa bị dispose. Thêm "sweeper" định kỳ xoá dữ liệu prefix `pw` cũ cho các trường hợp process bị kill.

### Q11 (Senior). Khi không chắc cấu trúc response (tên field token, id...), bạn làm gì?

**Trả lời:** không đoán trong assertion. (1) Đọc OpenAPI `GET /swagger/json` (`paths`, `requestBody`, `responses`); (2) gọi thử và `console.log(Object.keys(body))` / `testInfo.attach` JSON; (3) gom phần chưa chắc vào **một** hàm (`extractToken`, `bookIdOf`) để sửa một chỗ; (4) sau khi xác minh, siết lại thành đúng một field + kiểm tra schema; (5) nếu docs và thực tế khác nhau → báo lỗi tài liệu/contract cho dev.

---

## Phần 2 — Tình huống thực tế / Real scenarios

### Tình huống 1 / Scenario 1 — Test category chạy riêng thì pass, chạy song song thì fail 409/400

**Bối cảnh:** Suite có 20 test category, chạy `--workers=4` thì vài test fail "already exists", hoặc DELETE xoá mất category của test khác.

**Phân tích / Root cause:** tên cố định (`"Test Category"`) hoặc `Date.now()` trùng nhau giữa các worker cùng một mili-giây; một user chung cho mọi worker.

**Giải pháp từng bước / Steps:**
1. Tên unique có thêm thành phần ngẫu nhiên + worker index, vẫn ≤ 24 ký tự:
   ```ts
   const uniqueName = () =>
     `pw${test.info().workerIndex}${Date.now().toString(36)}${Math.random().toString(36).slice(2, 6)}`.slice(0, 24);
   ```
2. Mỗi worker một user (worker-scoped `authToken`) — xem README mục 8.
3. Mỗi test tự tạo và tự dọn dữ liệu của mình; bỏ `describe.serial` dựa vào thứ tự.
4. Cleanup chỉ xoá **tên mà test đã đăng ký**, không xoá theo pattern trong lúc suite đang chạy.
5. Xác minh: chạy `npx playwright test --project=api --workers=8 --repeat-each=5`.

### Tình huống 2 / Scenario 2 — Suite chạy 40 phút, nửa sau toàn 401

**Bối cảnh:** Token lấy một lần trong `globalSetup` và lưu vào biến môi trường; sau ~30 phút mọi request trả 401.

**Phân tích:** JWT có thời hạn (`exp`). Token dùng chung toàn suite hết hạn giữa chừng.

**Giải pháp:**
1. Đọc `exp` trong payload JWT để biết thời hạn (chỉ để debug, không cần verify chữ ký):
   ```ts
   const payload = JSON.parse(Buffer.from(token.split('.')[1], 'base64url').toString());
   console.log('Hết hạn lúc / expires at:', new Date(payload.exp * 1000).toISOString());
   ```
2. Chuyển sang worker-scoped fixture (mỗi worker login riêng → token "trẻ" hơn) hoặc test-scoped nếu thời hạn rất ngắn.
3. Nếu vẫn chưa đủ: trong fixture, kiểm tra `exp` trước khi `use`, gần hết hạn thì login lại (hoặc gọi endpoint refresh nếu API có — **cần kiểm tra** Swagger).
4. Thêm test riêng xác nhận token hết hạn/không hợp lệ bị từ chối 401 (đây là kiểm thử bảo mật đúng nghĩa).

### Tình huống 3 / Scenario 3 — API trả 200 nhưng dữ liệu sai; test vẫn xanh

**Bối cảnh:** Test `PATCH` sách chỉ `expect(res.ok()).toBeTruthy()`. Dev làm hỏng logic, API trả `200 { "message": "updated" }` nhưng giá không đổi. Test vẫn pass, bug lên production.

**Giải pháp:**
1. Assert **mã chính xác** + **nội dung** response.
2. **Đọc lại** (read-back) bằng GET để kiểm tra trạng thái thật trên server:
   ```ts
   const patch = await bookClient.patch(id, { price: 120000 });
   expect(patch.status(), await patch.text()).toBe(200);

   const after = await bookClient.get(id);
   expect(after).toBeOK();
   const book = await after.json();
   expect(book).toMatchObject({ price: 120000 });   // GET /api/book/{id} trả object sách, field price là number
   ```
3. Kiểm tra field **không được đổi** vẫn giữ nguyên (PATCH không làm mất dữ liệu khác).
4. Đưa kiểm tra schema vào `expectJson` để mọi response sai cấu trúc đều bị bắt.

### Tình huống 4 / Scenario 4 — Demo dùng chung đầy "rác" do test để lại

**Bối cảnh:** Trang `/category-management` có hàng trăm category `cat17...` vì test bị kill (Ctrl+C, timeout CI) trước khi dọn.

**Giải pháp:**
1. Thống nhất **prefix** cho dữ liệu test (`pw`) — dễ nhận diện, không đụng dữ liệu người khác.
2. Cleanup bằng fixture (chạy cả khi fail) — đã có ở README mục 8.
3. Thêm **sweeper** chạy trước suite (project `setup` hoặc `globalSetup`) xoá dữ liệu prefix của mình:
   ```ts
   // tests/api/sweeper.setup.ts — chỉ xoá category bắt đầu bằng 'pw'
   import { test as setup, expect } from '../../api/fixtures/api-fixtures';

   setup('dọn category rác / sweep leftovers', async ({ categoryClient }) => {
     const res = await categoryClient.list();
     expect(res).toBeOK();
     const body = (await res.json()) as { list: Array<{ name: string; isActive: boolean; bookCount: number }> };
     for (const { name } of body.list) {
       if (name.startsWith('pw')) await categoryClient.remove(name);
     }
   });
   ```
4. Chỉ chạy sweeper khi **không** có suite khác đang chạy cùng prefix (vd. ở job CI riêng), tránh xoá dữ liệu của lần chạy song song.
5. Ghi chú cho team: user đăng ký qua `/api/register` có thể không xoá được trên demo — dùng email `@example.com` có prefix để nhận diện.

---

⬅️ [Quay lại bài giảng / Back to lesson](./README.md) · [5. Thực hành / Practice](./bai-tap.md)
