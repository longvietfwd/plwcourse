# 6. Kiểm tra kiến thức / Knowledge check — Bài 2: Object và JSON

> Quay lại bài học / Back to lesson: [./README.md](./README.md) · Bài tập / Practice: [./bai-tap.md](./bai-tap.md)

---

## Phần A — Câu hỏi phỏng vấn / Interview questions

### Câu 1 (Junior): Object khác Array thế nào? Khi nào dùng cái nào?
*How is an object different from an array?*

**Trả lời / Answer:**
- **Array** là danh sách **có thứ tự**, truy cập bằng **chỉ số** (`users[0]`). Dùng cho **nhiều phần tử cùng loại**: danh sách sách, danh sách tài khoản test.
- **Object** là tập hợp cặp **khoá–giá trị**, truy cập bằng **tên** (`user.email`). Dùng để mô tả **một thực thể** có nhiều đặc điểm: một khách hàng, một cấu hình.
- Trong test thường kết hợp: **mảng các object** — mỗi object là một bộ dữ liệu, cả mảng dùng cho data-driven test.

```js
const user = { email: 'a@b.com', role: 'admin' };      // một thực thể
const users = [user, { email: 'c@d.com', role: 'staff' }]; // nhiều thực thể
```

---

### Câu 2 (Junior): Dot notation và bracket notation khác nhau thế nào?
*Dot vs bracket notation?*

**Trả lời:**
- `obj.key` — ngắn gọn, dùng khi **biết trước** tên khoá và tên khoá là định danh hợp lệ.
- `obj['key']` / `obj[variable]` — bắt buộc khi tên khoá **nằm trong biến** (dynamic), hoặc có ký tự đặc biệt (`'content-type'`, có dấu cách, bắt đầu bằng số).
- Ví dụ trong Playwright: `res.headers()['content-type']` — phải dùng bracket vì có dấu `-`.
- Bẫy: `obj.key` khi `key` là biến sẽ tìm khoá tên `"key"` → `undefined`.

---

### Câu 3 (Junior): `?.` và `??` dùng để làm gì? `??` khác `||` ở đâu?
*What are `?.` and `??`; how does `??` differ from `||`?*

**Trả lời:**
- `a?.b` — nếu `a` là `null`/`undefined` thì trả `undefined` thay vì ném `TypeError`. Dùng được với chỉ số `a?.[0]` và gọi hàm `fn?.()`.
- `a ?? b` — trả `b` **chỉ khi** `a` là `null`/`undefined`.
- `a || b` — trả `b` khi `a` là **bất kỳ giá trị falsy** nào: `0`, `''`, `false`, `NaN`, `null`, `undefined`.
- Ví dụ: `retries: 0` → `config.retries || 2` ra `2` (bug), `config.retries ?? 2` ra `0` (đúng).

---

### Câu 4 (Junior+): JSON khác object JavaScript ở điểm nào? Nêu các lỗi cú pháp JSON hay gặp.
*JSON vs JS object; common JSON syntax mistakes?*

**Trả lời:**
- JSON là **chuỗi văn bản**; object là **giá trị trong bộ nhớ**. Muốn đọc `data.name` phải `JSON.parse` trước.
- JSON chỉ hỗ trợ: string, number, boolean, `null`, object, array. Không có `undefined`, hàm, `Date`, comment.
- Lỗi hay gặp:
  1. Khoá không có nháy kép: `{name: "A"}`.
  2. Dùng nháy đơn: `{'name': 'A'}`.
  3. Dấu phẩy cuối: `{"a":1,}`.
  4. Comment `// ...` trong file `.json`.
  5. Chuỗi rỗng / bị cắt → `Unexpected end of JSON input`.
  6. Thực ra nhận về HTML → `Unexpected token '<'`.

---

### Câu 5 (Middle): Vì sao test Playwright viết `async ({ page })`? Nếu viết `async (page)` thì sao?
*Why `async ({ page })`? What if you write `async (page)`?*

**Trả lời:**
- Playwright gọi hàm test với **một object fixtures** (`{ page, context, browser, request, browserName, ... }`) làm tham số đầu, và `testInfo` làm tham số thứ hai.
- `({ page })` là **object destructuring** trong tham số: chỉ lấy fixture `page`.
- Playwright **phân tích mã nguồn của tham số đầu** để biết test cần những fixture nào, rồi chỉ khởi tạo những fixture đó. Viết `({ request })` → không mở trình duyệt.
- `async` vì bên trong dùng `await` (mọi API Playwright là bất đồng bộ, trả về Promise).
- Viết `async (page) => {}`: Playwright báo lỗi kiểu *"First argument must use the object destructuring pattern"*. Kể cả nếu không lỗi, biến `page` khi đó sẽ là **cả object fixtures**, `page.goto` sẽ không tồn tại.

---

### Câu 6 (Middle): Spread `{ ...a, ...b }` hoạt động thế nào khi trùng khoá? Spread có sao chép sâu không?
*How does spread handle duplicate keys? Is it a deep copy?*

**Trả lời:**
- Thuộc tính được chép **từ trái sang phải**; trùng khoá thì **cái sau thắng** → `{ ...defaults, ...overrides }`.
- Spread là **shallow copy**: chỉ tầng ngoài là mới; object/mảng lồng bên trong vẫn **dùng chung tham chiếu**. Sửa `copy.address.city` sẽ đổi luôn bản gốc.
- Muốn sao chép sâu: spread từng tầng (`{ ...o, address: { ...o.address, city: 'X' } }`) hoặc `structuredClone(o)`.
- `JSON.parse(JSON.stringify(o))` cũng clone sâu nhưng **mất** `undefined`, hàm, và biến `Date` thành chuỗi.

---

### Câu 7 (Middle): Vì sao `Object.entries(obj).forEach(async ...)` gây test flaky? Sửa thế nào?
*Why is `forEach(async ...)` flaky?*

**Trả lời:**
- `forEach` **bỏ qua** Promise mà callback trả về → không chờ các `await` bên trong. Code phía sau (vd bấm Save) chạy khi form chưa điền xong; lỗi bên trong có thể thành *unhandled rejection*.
- Sửa: dùng `for...of`:
  ```ts
  for (const [key, value] of Object.entries(customer)) {
    await page.locator(fields[key]).fill(value);
  }
  ```
- Với nhiều **request API độc lập**, có thể chạy song song (không làm vậy với thao tác UI trên cùng một `page`):
  ```ts
  const responses = await Promise.all(ids.map((id) => request.get(`https://book.anhtester.com/api/book/${id}`)));
  ```

---

### Câu 8 (Middle+): Kiểm tra response JSON của API nên dùng `toEqual`, `toMatchObject`, `objectContaining` hay so sánh chuỗi?
*How should you assert JSON responses?*

**Trả lời:**
- **Không** so sánh chuỗi JSON (`JSON.stringify(a) === '...'`): phụ thuộc thứ tự khoá và khoảng trắng.
- `toEqual(expected)` — so sánh **toàn bộ** cấu trúc; hợp khi response cố định và nhỏ.
- `toMatchObject(subset)` / `expect.objectContaining(subset)` — chỉ kiểm tra **tập con** khoá quan trọng; API thêm trường mới không làm test fail. Thường dùng nhất.
- Kết hợp **matcher kiểu**: `expect.any(String)`, `expect.any(Number)` cho dữ liệu thay đổi (id, ngày).
- Kiểm tra `status` và `content-type` **trước** khi parse.

```ts
expect(body.list[0]).toMatchObject({ name: expect.any(String), price: expect.any(Number) });
```

---

### Câu 9 (Senior): Thiết kế quản lý test data cho framework thế nào để test chạy song song ổn định?
*How do you design test data for reliable parallel runs?*

**Trả lời:**
1. **Factory + overrides**: `buildCustomer(overrides)` trả **object mới** mỗi lần; mặc định hợp lệ, test chỉ ghi đè phần khác biệt bằng spread.
2. **Dữ liệu duy nhất**: thêm `Date.now()`, `testInfo.workerIndex` hoặc faker vào trường định danh (tên công ty, email).
3. **Bất biến**: `Object.freeze` cho mặc định; không bao giờ mutate object dùng chung giữa test.
4. **Bí mật** chỉ từ `process.env`, fail sớm nếu thiếu; che khi log bằng replacer.
5. **Cleanup**: ghi nhận id/tên đã tạo, xoá trong `afterEach`/fixture teardown — ưu tiên xoá qua API cho nhanh.
6. **Tách lớp**: `data/` (object/JSON), `pages/` (POM), `api/` (API object), test chỉ điều phối.
7. Có **kiểu TypeScript** cho dữ liệu để bắt lỗi chính tả khoá khi compile.

---

### Câu 10 (Senior): Khi nào để dữ liệu test trong file `.json`, khi nào trong file `.ts`?
*JSON file vs TS module for test data?*

**Trả lời:**

| | `.json` | `.ts` |
|---|---|---|
| Ưu điểm | Người không code (BA/QA manual) sửa được; dùng chung với công cụ khác (Postman) | Có logic (Date.now, faker, hàm factory), có kiểu, có comment |
| Nhược điểm | Không comment, không giá trị động, không kiểu (cần ép kiểu/validate) | Cần biết code |
| Dùng cho | Bảng dữ liệu tĩnh lớn cho data-driven | Factory, dữ liệu sinh động, hằng mặc định |

Thực tế hay kết hợp: dữ liệu tĩnh trong JSON, đọc vào rồi **spread** với giá trị động: `` { ...row, email: `u${Date.now()}@example.com` } ``.

---

## Phần B — Tình huống thực tế / Real scenarios

### Tình huống 1: Test API báo `SyntaxError: Unexpected token '<', "<!DOCTYPE "... is not valid JSON`
*API test fails with "Unexpected token '<'".*

**Phân tích:** `res.json()` cố parse một **trang HTML**. Nguyên nhân thường gặp: sai URL (404 trả trang HTML), server lỗi 500, bị chuyển về trang đăng nhập (thiếu token), hoặc gọi nhầm route của giao diện (SPA) thay vì `/api/...`.

**Các bước xử lý / Steps:**
1. In status, URL thực tế và content-type **trước** khi parse.
2. Xem 200 ký tự đầu của body bằng `res.text()`.
3. Sửa nguyên nhân (URL `/api/book` thay vì `/book`, thêm token...).
4. Đưa kiểm tra vào API object để lần sau lỗi rõ ràng ngay.

```ts
const res = await request.get('https://book.anhtester.com/api/book?limit=2');
const raw = await res.text();
expect(res.status(), `URL: ${res.url()}\nBody: ${raw.slice(0, 200)}`).toBe(200);
expect(res.headers()['content-type'], raw.slice(0, 200)).toContain('application/json');
const body = JSON.parse(raw);
```

> Lưu ý: so sánh `https://book.anhtester.com/book` (trang UI) với `https://book.anhtester.com/api/book` (API JSON).

---

### Tình huống 2: Test tạo khách hàng thỉnh thoảng fail khi chạy song song
*Customer test is flaky in parallel.*

**Triệu chứng:** chạy riêng từng test thì pass; chạy cả bộ với nhiều worker thì đôi khi thấy city sai hoặc "company đã tồn tại".

**Nguyên nhân thường gặp:**
- Object dữ liệu dùng chung bị **sửa trực tiếp** (`customerData.city = 'Ha Noi'`).
- Tên công ty **cố định** → trùng giữa các worker hoặc với dữ liệu cũ chưa dọn.
- Spread nông: sửa `copy.address.city` làm đổi object gốc.

**Các bước xử lý:**
1. Tìm mọi chỗ gán vào object import từ `data/` (`grep "customerData\."`).
2. Thay bằng factory trả object mới + spread overrides.
3. Thêm hậu tố duy nhất và `Object.freeze` mặc định để lỗi lộ ra ngay.
4. Thêm cleanup trong `afterEach`.

```ts
// ❌ trước
import { customerData } from './data/customer';
customerData.city = 'Ha Noi';

// ✅ sau
const DEFAULT = Object.freeze({ city: 'Ho Chi Minh', phone: '0900000000' });
export const buildCustomer = (o: Partial<Customer> = {}) => ({
  ...DEFAULT,
  company: `Auto Co ${Date.now()}-${test.info().workerIndex}`, // test.info() chỉ gọi được khi đang chạy test
  ...o,
});
const customer = buildCustomer({ city: 'Ha Noi' });
```

---

### Tình huống 3: Lỗi `TypeError: Cannot read properties of undefined (reading 'name')` khi đọc response
*TypeError when reading a nested response field.*

**Bối cảnh:** `const name = body.data.list[0].name;` — test fail với TypeError, không rõ API sai hay code sai.

**Các bước xử lý:**
1. **Log cấu trúc thật** của response: `console.log(JSON.stringify(body, null, 2))` hoặc attach vào report. Với Book API, danh sách nằm ở `body.list`, **không** phải `body.data.list`.
2. Thêm **assertion từng tầng** để thông báo lỗi có nghĩa thay vì TypeError.
3. Chỉ dùng `?.` cho trường **thật sự tuỳ chọn**; trường bắt buộc thì để assertion fail rõ ràng.

```ts
const body = await res.json();
await test.info().attach('response.json', { body: JSON.stringify(body, null, 2), contentType: 'application/json' });

expect(body).toHaveProperty('list');
expect(Array.isArray(body.list), 'list must be an array').toBe(true);
expect(body.list.length, 'list must not be empty').toBeGreaterThan(0);

const [{ name, author }] = body.list;
expect(name).toEqual(expect.any(String));
const authorLabel = author ?? 'Unknown';   // author có thể null -> mặc định khi hiển thị
```

---

### Tình huống 4: Mật khẩu xuất hiện trong report CI
*Password leaked into the CI report.*

**Nguyên nhân:** `console.log(loginData)` hoặc attach nguyên object chứa `password` / token.

**Các bước xử lý:**
1. Xoá log thô; **đổi mật khẩu** demo/ môi trường đã lộ.
2. Tạo hàm log an toàn dùng **rest** hoặc **replacer**.
3. Review: mọi `console.log`/`attach` dữ liệu đăng nhập phải qua hàm này.

```ts
const SECRET_KEYS = new Set(['password', 'token', 'accessToken']);
export const safeJson = (value: unknown) =>
  JSON.stringify(value, (key, v) => (SECRET_KEYS.has(key) ? '***' : v), 2);

const { password, ...publicInfo } = { email: process.env.CRM_USER ?? '', password: process.env.CRM_PASSWORD ?? '' };
console.log(publicInfo);                 // không có password
console.log(safeJson({ user: { email: 'x', password: 'y' } })); // password: "***"
```
