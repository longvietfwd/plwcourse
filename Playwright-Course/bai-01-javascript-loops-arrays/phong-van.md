# 6. Kiểm tra kiến thức / Knowledge check — Bài 1: Vòng lặp và Mảng

> Phần A: câu hỏi phỏng vấn từ Junior đến Senior (có đáp án đầy đủ). Phần B: tình huống thực tế với lời giải từng bước.
> *Part A: interview Q&A from junior to senior. Part B: real-world scenarios with step-by-step solutions.*

## Mục lục / Table of contents

- [A. Câu hỏi phỏng vấn / Interview questions](#a-câu-hỏi-phỏng-vấn--interview-questions)
- [B. Tình huống thực tế / Real scenarios](#b-tình-huống-thực-tế--real-scenarios)

---

## A. Câu hỏi phỏng vấn / Interview questions

### Q1 (Junior). `break` và `continue` khác nhau thế nào? / Difference between `break` and `continue`?

**Trả lời:**
- `break` **thoát hẳn** vòng lặp gần nhất; code sau vòng lặp chạy tiếp. *`break` exits the loop.*
- `continue` **bỏ qua phần còn lại của lượt hiện tại** và chuyển sang lượt kế tiếp (với `for` thì chạy biểu thức cập nhật `i++` trước). *`continue` skips to the next iteration.*

```js
for (let i = 0; i < 5; i++) {
  if (i === 1) continue;
  if (i === 3) break;
  console.log(i);
}
// Output: 0, 2
```

Trong test: `continue` để bỏ qua dòng trống/dòng tiêu đề; `break` để dừng khi đã tìm thấy dòng cần thiết. Cả hai **không dùng được** trong `forEach`. Muốn thoát vòng lặp lồng nhau dùng **label** (`outer: for ... break outer`) hoặc tách thành hàm rồi `return`.

---

### Q2 (Junior). Index của mảng bắt đầu từ đâu? `arr[arr.length]` trả về gì?

**Trả lời:** Index bắt đầu từ **0**, phần tử cuối ở `arr.length - 1` (hoặc `arr.at(-1)`). `arr[arr.length]` trả về **`undefined`** — JavaScript **không** ném lỗi khi truy cập ngoài biên. Đây là nguồn gốc của nhiều bug âm thầm: ví dụ `page.getByText(names[5])` với `names[5] === undefined` sẽ gây lỗi khó hiểu ở chỗ khác. Vì vậy trước khi truy cập nên kiểm tra `expect(names.length).toBeGreaterThan(5)`.

*Zero-based; out-of-range access returns `undefined` silently.*

---

### Q3 (Junior). `push` và `pop` trả về gì? Có làm thay đổi mảng gốc không?

**Trả lời:**
- `push(...items)` thêm vào **cuối**, **trả về length mới**, **có** sửa mảng gốc.
- `pop()` xóa phần tử **cuối**, **trả về phần tử đó** (mảng rỗng → `undefined`), **có** sửa mảng gốc.
- Ngược lại `map`, `filter`, `find`, `includes` **không** sửa mảng gốc.

Ứng dụng: `push` ID dữ liệu đã tạo trong test, `pop` để dọn dẹp theo thứ tự LIFO (con trước, cha sau).

```js
const ids = [];
ids.push(1, 2);   // 2
ids.pop();        // 2, ids = [1]
```

---

### Q4 (Junior+). `for...of`, `for...in`, `forEach` khác nhau thế nào? Nên dùng cái nào trong Playwright test?

**Trả lời:**

| | `for...of` | `for...in` | `forEach` |
|---|---|---|---|
| Duyệt | **Giá trị** của iterable | **Key** (chuỗi) của object | Giá trị qua callback |
| `break`/`continue` | ✅ | ✅ | ❌ |
| `await` tuần tự | ✅ | ✅ | ❌ không chờ |

Trong Playwright: **`for...of`** là lựa chọn mặc định vì hầu hết thao tác đều `await`. `for...in` dành cho key của object (và có thể duyệt cả thuộc tính kế thừa) — không dùng cho mảng. `forEach` chỉ cho code đồng bộ (log, tính toán).

---

### Q5 (Middle). Vì sao `array.forEach(async (x) => { await ... })` gây lỗi trong Playwright?

**Trả lời:** `forEach` gọi callback và **bỏ qua giá trị trả về**. Callback `async` trả về Promise, nhưng `forEach` không `await` Promise đó → hàm test chạy tiếp và **kết thúc ngay**. Playwright đóng page/context, trong khi các click vẫn đang chạy → lỗi `Target page, context or browser has been closed`, hoặc tệ hơn: test **pass giả** vì các assertion chưa kịp chạy; lỗi xảy ra sau đó có thể không được ghi nhận vào đúng test.

Sửa:
```ts
// Tuần tự (cùng page) / sequential
for (const name of names) {
  await menu.open(name);
}
// Song song có chủ đích (thao tác độc lập, vd. API) / intentional parallel
await Promise.all(ids.map((id) => request.get(`/api/book/${id}`)));
```
Lint rule `@typescript-eslint/no-floating-promises` / `no-misused-promises` giúp bắt lỗi này tự động.

---

### Q6 (Middle). `find` khác `filter` thế nào? Khi nào dùng `includes` thay vì `some`?

**Trả lời:**
- `find(fn)` → phần tử **đầu tiên** thỏa (hoặc `undefined`), **dừng sớm**.
- `filter(fn)` → **mảng mới** tất cả phần tử thỏa (có thể `[]`), duyệt hết.
- `findIndex(fn)` → index (hoặc `-1`).
- `includes(x)` → so sánh **bằng chính xác** (SameValueZero, coi `NaN` bằng `NaN`), không nhận callback.
- `some(fn)` → điều kiện tùy ý, ví dụ "có tên nào **chứa** 'ACME' không (không phân biệt hoa thường)".

```js
names.includes('ACME');                                       // phải bằng đúng
names.some((n) => n.toLowerCase().includes('acme'));          // chứa chuỗi con
```

Bẫy: `['ACME Corp'].includes('ACME')` là `false` (Array.includes so sánh cả phần tử), còn `'ACME Corp'.includes('ACME')` là `true` (String.includes).

---

### Q7 (Middle). Locator trong Playwright có phải là mảng không? Làm sao duyệt nhiều phần tử?

**Trả lời:** **Không.** `page.locator('#side-menu > li > a')` là một **Locator** — mô tả *cách tìm* phần tử, được đánh giá lười (lazy) mỗi lần dùng. Không thể `locator[0]` hay `locator.map(...)`.

Cách lấy nhiều phần tử:

| API | Trả về | Auto-wait? |
|---|---|---|
| `locator.count()` | `number` | ❌ |
| `locator.nth(i)` / `first()` / `last()` | `Locator` | ✅ khi thao tác |
| `locator.all()` | `Locator[]` | ❌ (chụp tại thời điểm gọi) |
| `locator.allInnerTexts()` / `allTextContents()` | `string[]` | ❌ |
| `expect(locator).toHaveCount(n)` / `toHaveText([...])` | assertion | ✅ retry |

Vì `count`, `all`, `allInnerTexts` không chờ, cần chờ trước bằng `await expect(locator.first()).toBeVisible()` hoặc `toHaveCount`. Lưu ý `nth(-1)` là phần tử **cuối**, nên không đưa kết quả `findIndex` = `-1` vào `nth`.

---

### Q8 (Middle+). Khi nào nên tự viết vòng lặp retry, khi nào dựa vào auto-waiting của Playwright?

**Trả lời:** Thứ tự ưu tiên:
1. **Auto-waiting của action** (`click`, `fill`...) — tự chờ phần tử visible, enabled, stable, nhận event.
2. **Web-first assertions** (`toBeVisible`, `toHaveText`, `toHaveURL`, `toHaveCount`) — tự retry đến `expect` timeout.
3. **`expect.poll(fn, { timeout, intervals })`** — retry một **giá trị** do hàm trả về (vd. số dòng sau search, trạng thái API).
4. **`expect(async () => {...}).toPass({ timeout })`** — retry **cả khối** hành động + assertion.
5. **`while` tự viết có giới hạn** — chỉ cho logic không phải UI: phân trang API, chờ email/queue, gọi lại API lỗi 503 khi setup dữ liệu.

Không bao giờ: `while(true)` không giới hạn, `waitForTimeout` làm cơ chế chờ, retry lỗi logic (4xx, assertion) — vì sẽ che giấu bug. Retry cấp test (`retries` trong config) chỉ là lưới an toàn, test vẫn được đánh dấu **flaky** để điều tra.

---

### Q9 (Senior). Vòng lặp tạo test (data-driven) đặt ngoài hay trong `test()`? Ưu nhược điểm?

**Trả lời:**

| | Vòng lặp **ngoài** `test()` (sinh nhiều test) | Vòng lặp **trong** `test()` |
|---|---|---|
| Báo cáo | Mỗi case 1 dòng riêng | 1 test, phải dùng `test.step` |
| Fail | Case lỗi không chặn case khác | Case đầu fail → các case sau **không chạy** (trừ khi dùng `expect.soft`) |
| Song song | Chạy song song giữa workers | Tuần tự |
| Dữ liệu | Phải biết **lúc load file** (tĩnh, đọc file JSON/CSV) | Có thể tính **lúc chạy** (đọc từ UI/API) |
| Chi phí | Mỗi test đăng nhập lại (dùng `storageState` để giảm) | Chia sẻ một phiên |

Yêu cầu: tên test phải **duy nhất** (thường dùng `data.title` hoặc `${index}`), dữ liệu phải **độc lập**, không phụ thuộc thứ tự. Senior còn để ý: không đọc dữ liệu bất đồng bộ ở top-level gây chậm load file, và không share mảng mutable giữa các test chạy song song.

---

### Q10 (Senior). Đọc 500 dòng bảng bằng `for` + `nth(i).innerText()` rất chậm. Tối ưu thế nào?

**Trả lời:** Mỗi `await ... innerText()` là một **round-trip** tới trình duyệt; 500 dòng × 3 ô = 1500 round-trip. Tối ưu:
1. Đọc cả cột một lần: `await table.locator('tbody tr td:nth-child(2)').allInnerTexts()`.
2. Hoặc đọc cả bảng một lần thành mảng 2 chiều:
   ```ts
   const data = await page.locator('#clients tbody tr').evaluateAll((rows) =>
     rows.map((r) => Array.from(r.querySelectorAll('td'), (td) => td.textContent?.trim() ?? '')),
   );
   ```
3. Tốt hơn nữa: **không lấy qua UI** — kiểm tra dữ liệu qua API rồi chỉ kiểm tra UI vài dòng đại diện.
4. Giảm dữ liệu: dùng ô Search / filter của bảng trước khi đọc.
5. Dùng `Set` cho tra cứu thay vì `includes` lồng trong `filter` (O(n·m) → O(n+m)).

Lưu ý: `evaluateAll` chạy code **trong trình duyệt**, không auto-wait — chờ bảng ổn định trước.

---

### Q11 (Senior). `[].every(fn)` trả về gì và tại sao điều đó nguy hiểm trong test?

**Trả lời:** Trả về **`true`** (vacuous truth — "mọi phần tử của tập rỗng đều thỏa"). Nếu test viết `expect(rows.every((r) => r.includes(keyword))).toBe(true)` mà bảng chưa load hoặc search trả về 0 dòng → test **pass giả**. Cách sửa: luôn kiểm tra `length > 0` (hoặc `toHaveCount(n)`) trước/cùng với `every`. Tương tự, `[].some(fn)` luôn `false`.

---

## B. Tình huống thực tế / Real scenarios

### Tình huống 1: Test side menu fail ngẫu nhiên "Target page, context or browser has been closed"

**Mô tả:** Đồng nghiệp viết test click lần lượt các mục Customers, Support, Leads trong side menu. Test thỉnh thoảng pass, thỉnh thoảng lỗi `Target page... has been closed`.

```ts
['Customers', 'Support', 'Leads'].forEach(async (name) => {
  await page.locator('#side-menu > li > a', { hasText: name }).click();
  await expect(page.getByRole('heading')).toBeVisible();
});
```

**Giải quyết từng bước / Step by step:**
1. **Đọc lỗi**: "page closed" nghĩa là thao tác vẫn chạy **sau khi** test đã kết thúc.
2. **Tìm nguyên nhân**: `forEach` không chờ callback `async` → hàm test return ngay, Playwright teardown page.
3. **Sửa**: đổi sang `for...of` để chờ tuần tự, thêm assertion URL cụ thể thay vì heading chung chung, bọc `test.step`:
   ```ts
   const items = [
     { name: 'Customers', url: /\/admin\/clients/ },
     { name: 'Support',   url: /\/admin\/tickets/ },
     { name: 'Leads',     url: /\/admin\/leads/ },
   ];
   for (const { name, url } of items) {
     await test.step(`Menu ${name}`, async () => {
       await page.locator('#side-menu > li > a').filter({ hasText: name }).click();
       await expect(page).toHaveURL(url);
     });
   }
   ```
   *(URL Leads `/admin/leads` theo cấu trúc Perfex — xác minh trên site trước khi dùng.)*
4. **Phòng ngừa**: bật ESLint `@typescript-eslint/no-floating-promises` và `no-misused-promises` để CI chặn lỗi này.

---

### Tình huống 2: Test search Customers pass trên máy, fail trên CI vì "chờ chưa đủ"

**Mô tả:** Code hiện tại:
```ts
await customers.searchBox.fill(keyword);
await page.waitForTimeout(2000);
const texts = await customers.rows.allInnerTexts();
expect(texts.every((t) => t.includes(keyword))).toBe(true);
```
Trên CI (chậm hơn), sau 2 giây bảng chưa lọc xong → fail. Có người đề xuất tăng lên 5000ms.

**Giải quyết từng bước:**
1. **Phân tích**: `waitForTimeout` là chờ cứng — trên máy nhanh lãng phí, trên CI chậm vẫn thiếu. Tăng số chỉ dời vấn đề.
2. **Xác định "điều kiện hoàn tất"** thực sự: mọi dòng dữ liệu chứa từ khóa **và** có ít nhất 1 dòng.
3. **Dùng retry có giới hạn của Playwright** (`expect.poll`) thay cho chờ cứng:
   ```ts
   await customers.searchBox.fill(keyword);
   await expect
     .poll(async () => {
       const texts = await customers.rows
         .filter({ hasNot: page.locator('td.dataTables_empty') })
         .allInnerTexts();
       return texts.length > 0 && texts.every((t) => t.toLowerCase().includes(keyword.toLowerCase()));
     }, { message: `Bảng chưa lọc theo "${keyword}"`, timeout: 15_000 })
     .toBe(true);
   ```
4. **Kiểm tra lại edge case**: `texts.length > 0` chặn "pass giả" do `[].every` = `true`; so sánh không phân biệt hoa thường vì DataTables search không phân biệt hoa thường.
5. **Kết quả**: test chạy nhanh nhất có thể trên máy nhanh, chờ đủ (tối đa 15s) trên CI, thông báo lỗi rõ ràng.

---

### Tình huống 3: Dữ liệu rác tích tụ trên CRM demo sau mỗi lần chạy test

**Mô tả:** Suite tạo khách hàng `PW-...` nhưng nếu test fail giữa chừng thì không xóa. Sau vài tuần bảng Customers có hàng trăm bản ghi rác, làm các test search khác chậm và sai.

**Giải quyết từng bước:**
1. **Ghi nhận mọi thứ đã tạo**: mỗi test có mảng `created: string[]`, `push` **ngay sau** khi tạo thành công.
2. **Dọn trong `afterEach`** (luôn chạy kể cả khi test fail), theo **LIFO** bằng `while` + `pop`, gom lỗi để một lần xóa lỗi không chặn các lần khác:
   ```ts
   test.afterEach(async ({ page }) => {
     const errors: string[] = [];
     while (created.length > 0) {
       const name = created.pop()!;
       try {
         await deleteCustomerByName(page, name);   // xem bai-tap.md, Bài 5
       } catch (e) {
         errors.push(`${name}: ${(e as Error).message}`);
       }
     }
     if (errors.length) throw new Error(`Cleanup lỗi:\n${errors.join('\n')}`);
   });
   ```
3. **Tiền tố + timestamp nhất quán** (`PW-B1-<suffix>-<Date.now()>`) để nhận diện dữ liệu của automation.
4. **Lưới an toàn**: một job dọn dẹp định kỳ (hoặc `globalTeardown`) search tiền tố `PW-` và xóa bản ghi cũ hơn N giờ — dùng vòng lặp `while` có `MAX_ROUNDS` để không bao giờ chạy vô hạn:
   ```ts
   const MAX_ROUNDS = 50;
   let round = 0;
   while (round < MAX_ROUNDS) {
     round++;
     await customers.searchBox.fill('PW-B1-');
     const leftovers = customers.rows.filter({ hasText: 'PW-B1-' });
     if ((await leftovers.count()) === 0) break;
     const name = (await leftovers.first().locator('td').nth(1).innerText()).split('\n')[0].trim();
     await deleteCustomerByName(page, name);
   }
   ```
   *(Trước khi đếm, nên chờ bảng lọc xong bằng `expect.poll` như Tình huống 2. Chỉ xóa dữ liệu có tiền tố của mình — không đụng dữ liệu người khác trên site demo dùng chung.)*
5. **Tốt nhất về lâu dài**: tạo/xóa dữ liệu qua **API** (nhanh, ổn định) và chỉ dùng UI cho phần đang thực sự kiểm thử.

---

⬅️ Quay lại bài học / Back to lesson: [./README.md](./README.md) · 📝 Bài tập / Practice: [./bai-tap.md](./bai-tap.md)
