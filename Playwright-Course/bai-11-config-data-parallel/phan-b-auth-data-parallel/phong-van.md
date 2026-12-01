# 6. Kiểm tra kiến thức / Knowledge check — Bài 11 (Phần B)

> Phần 1: câu hỏi phỏng vấn từ Junior đến Senior (có đáp án đầy đủ). Phần 2: tình huống thực tế kèm cách giải từng bước.
> *Part 1: interview Q&A (junior → senior). Part 2: real-world scenarios with step-by-step solutions.*

---

## Phần 1 — Câu hỏi phỏng vấn / Interview questions

### Câu 1 (Junior) — storageState là gì? Nó lưu và **không** lưu những gì?
*What is storageState? What does it save and not save?*

**Trả lời / Answer**

storageState là ảnh chụp trạng thái lưu trữ của một browser context, dạng JSON, gồm:

- **cookies** (bao gồm cookie phiên đăng nhập, cả `httpOnly`);
- **localStorage** theo từng origin;
- tuỳ chọn **IndexedDB** (`storageState({ path, indexedDB: true })` ở các bản Playwright mới).

**Không** lưu: `sessionStorage`, trạng thái trang đang mở (URL, form đang điền), cache HTTP.

Cách dùng: `await page.context().storageState({ path })` để lưu; `test.use({ storageState: path })` hoặc `browser.newContext({ storageState })` để nạp. Lợi ích: đăng nhập một lần, các test khác bắt đầu ở trạng thái đã đăng nhập ⇒ nhanh và giảm điểm lỗi. File này chứa cookie phiên ⇒ phải git-ignore như mật khẩu.

*It snapshots cookies + localStorage (optionally IndexedDB), not sessionStorage; treat the file as a secret.*

---

### Câu 2 (Junior) — So sánh đăng nhập bằng `beforeEach`, `globalSetup` và setup project.
*Compare beforeEach login, globalSetup, and a setup project.*

**Trả lời / Answer**

| | `beforeEach` | `globalSetup` | Setup project ✅ |
|---|---|---|---|
| Số lần login | Mỗi test | 1 lần | 1 lần |
| Trace/HTML report | Có (nhưng lặp) | **Không** | Có |
| Dùng fixture `page`, `request` | Có | Không (phải tự launch browser) | Có |
| Retries, timeout chuẩn | Có | Không | Có |
| Thứ tự chạy | — | Trước mọi thứ | Qua `dependencies` |

Setup project là cách Playwright khuyến nghị: nó là một test bình thường nên khi login lỗi, em có trace để xem màn hình, network… Các project khác khai báo `dependencies: ['setup']`; nếu setup fail thì project phụ thuộc không chạy ⇒ report gọn, không có 200 test đỏ vì cùng một nguyên nhân.

---

### Câu 3 (Junior) — Worker là gì? Mặc định Playwright chạy song song như thế nào?
*What is a worker and what's the default parallel behavior?*

**Trả lời / Answer**

Worker là một **tiến trình OS** riêng do Playwright Test tạo, có trình duyệt riêng, chạy các test được giao. Các worker **không chia sẻ bộ nhớ**.

Mặc định:

- Số worker = **50% số nhân CPU logic**.
- **Các file** được chia cho các worker và chạy song song; **các test trong một file** chạy tuần tự trong **cùng** một worker (theo thứ tự khai báo).
- Mỗi test có **browser context mới** ⇒ cookie/localStorage không lẫn giữa các test.
- Test fail ⇒ worker bị huỷ, worker mới được tạo cho test tiếp theo.

---

### Câu 4 (Junior+) — `workers` khác `fullyParallel` thế nào?
*How do `workers` and `fullyParallel` differ?*

**Trả lời / Answer**

- `workers`: **bao nhiêu** tiến trình tối đa chạy cùng lúc (số, hoặc chuỗi phần trăm như `'50%'`; CLI `--workers=4`).
- `fullyParallel`: **đơn vị chia việc**. `false` (mặc định) ⇒ chia theo **file**; `true` ⇒ chia theo **từng test**, kể cả test cùng file.

Ví dụ: 1 file có 10 test, `workers: 4`, `fullyParallel: false` ⇒ vẫn chỉ 1 worker làm việc. Bật `fullyParallel: true` ⇒ 4 worker cùng chạy. Có thể bật theo project, hoặc theo file/describe bằng `test.describe.configure({ mode: 'parallel' })`.

---

### Câu 5 (Junior+) — Vì sao tách data test ra file? Khi nào chọn JSON, CSV, Excel?
*Why externalize test data, and when to pick JSON/CSV/Excel?*

**Trả lời / Answer**

Tách data giúp: thêm case không sửa code; người không lập trình (BA, Manual QA) đóng góp data; đổi môi trường dễ; spec ngắn, chỉ chứa logic.

- **JSON**: dữ liệu có cấu trúc lồng nhau, có kiểu (số, boolean, mảng); do automation team quản lý; diff Git rõ.
- **CSV**: bảng phẳng, nhiều dòng; mở được bằng Excel; diff tốt; nhưng mọi giá trị là chuỗi ⇒ cần `cast`. Đọc bằng `csv-parse/sync` với `columns`, `bom`, `trim`.
- **Excel**: khi BA/khách hàng cung cấp data trong .xlsx, nhiều sheet. Nhược: file nhị phân (không diff được), đọc **async** bằng exceljs, cạm bẫy kiểu dữ liệu (số 0 đầu, Date, công thức).

Bí mật (mật khẩu, token) **không** nằm trong file data — chúng thuộc `.env`/secret CI.

---

### Câu 6 (Middle) — Làm data-driven test trong Playwright thế nào? Vì sao không lặp data bên trong một test?
*How do you do data-driven tests in Playwright? Why not loop inside one test?*

**Trả lời / Answer**

Playwright không có API parameterize riêng; ta dùng vòng lặp JS **đồng bộ** ở cấp module/describe để **khai báo** nhiều test:

```ts
const rows = readCsv<CustomerRow>('customers.csv'); // đồng bộ, lúc thu thập test
for (const row of rows) {
  test(`[${row.caseId}] tạo ${row.company}`, async ({ createCustomer }) => {
    await createCustomer({ company: `${row.company} ${Date.now()}` });
  });
}
```

Không lặp bên trong một test vì:

1. Fail ở dòng 1 thì các dòng sau **không chạy** ⇒ mất thông tin.
2. Report chỉ có 1 kết quả, không biết dòng nào lỗi.
3. Không chạy song song được từng dòng, không retry riêng từng dòng.
4. Không lọc được bằng `-g "CUS-03"`.

---

### Câu 7 (Middle) — Kể ba lỗi hay gặp khi lặp test và cách sửa.
*Name three common mistakes when looping tests.*

**Trả lời / Answer**

1. **Trùng tên test** ⇒ `Error: duplicate test title`. Sửa: đưa `caseId`/index vào tên; kiểm tra `caseId` duy nhất khi đọc data.
2. **`forEach(async ...)` bên trong test / data dùng chung bị sửa**: `forEach` không chờ Promise ⇒ test kết thúc sớm, lỗi "page closed"; object dùng chung bị test khác sửa ⇒ kết quả phụ thuộc thứ tự. Sửa: `for...of` với `await`; factory trả object mới cho mỗi test.
3. **Data không duy nhất giữa các worker**: cùng tên công ty ⇒ search ra nhiều dòng, "đã tồn tại". Sửa: hậu tố `Date.now()` + `parallelIndex` + Faker.

(Phụ: sinh test bên trong callback async — như `.then()` — thì test **không được đăng ký** vì Playwright đã thu thập xong.)

---

### Câu 8 (Middle) — `faker.seed()` dùng để làm gì? Cẩn thận gì khi chạy song song?
*What is `faker.seed()` for, and what's the parallel pitfall?*

**Trả lời / Answer**

`faker.seed(n)` cố định bộ sinh ngẫu nhiên ⇒ cùng seed (và cùng phiên bản Faker) cho ra **cùng chuỗi** giá trị. Dùng để **tái lập** test fail: log seed vào annotation, chạy lại với `FAKER_SEED=<seed>`.

Cạm bẫy: nếu mọi worker seed **cùng một số**, chúng sinh **cùng dữ liệu** ⇒ trùng tên trên server. Sửa: `seed = base + parallelIndex`, và/hoặc luôn ghép thêm phần duy nhất (`Date.now()`) ngoài Faker. Ngoài ra seed chỉ cố định **thứ tự gọi**: thêm một lệnh gọi faker ở giữa sẽ làm các giá trị sau thay đổi.

---

### Câu 9 (Middle+) — `workerIndex` và `parallelIndex` khác nhau thế nào? Dùng cái nào để chọn tài khoản cho mỗi worker?
*workerIndex vs parallelIndex — which one selects a per-worker account?*

**Trả lời / Answer**

- `workerIndex`: định danh **duy nhất** của mỗi tiến trình worker, **tăng mãi** — worker 0 crash thì worker mới có thể là 4, 5…
- `parallelIndex`: số **khe** từ `0` đến `workers - 1`; worker thay thế **giữ nguyên** khe cũ.

Chọn tài khoản/ file state ⇒ dùng **`parallelIndex`** vì nó luôn nằm trong phạm vi số tài khoản đã chuẩn bị:

```ts
workerStorageState: [async ({ browser }, use) => {
  const id = test.info().parallelIndex;           // 0..workers-1
  const file = path.resolve(test.info().project.outputDir, `.auth/admin-${id}.json`);
  // ...login nếu chưa có file, rồi use(file)
}, { scope: 'worker' }],
```

Dùng `workerIndex` ⇒ sau một lần crash có thể chọn `accounts[5]` không tồn tại.

---

### Câu 10 (Senior) — Khi nào dùng `test.describe.configure({ mode: 'serial' })`? Vì sao Playwright không khuyến khích?
*When is serial mode appropriate and why is it discouraged?*

**Trả lời / Answer**

`serial`: các test trong nhóm chạy tuần tự trong cùng worker; **một test fail ⇒ các test sau bị bỏ qua**; khi có `retries`, **cả nhóm** chạy lại từ đầu.

Dùng khi: các bước thật sự **phụ thuộc nhau** và chi phí tạo trạng thái rất lớn (ví dụ luồng wizard nhiều bước dùng chung một `page` qua `beforeAll`), hoặc hệ thống chỉ cho **một** phiên thao tác tại một thời điểm.

Không khuyến khích vì: test không chạy riêng được, khó song song, một lỗi kéo theo nhiều test "did not run", cleanup dễ bị bỏ qua. Thay thế tốt hơn: **một test** với nhiều `test.step(...)` + cleanup trong fixture; dữ liệu chuẩn bị qua API.

Phân biệt: `mode: 'default'` dùng để **tắt** `fullyParallel` cho một nhóm mà **không** tạo phụ thuộc giữa các test.

---

### Câu 11 (Senior) — exceljs là async, nhưng Playwright thu thập test đồng bộ. Em xử lý sao?
*exceljs is async but test collection is sync — how do you handle it?*

**Trả lời / Answer**

Các lựa chọn:

1. **Top-level `await`** trong spec (dự án ESM): `const rows = await readExcel(...)` rồi `for (const row of rows) test(...)`.
2. **Tiền xử lý**: script chuyển Excel → JSON trước khi chạy (`pretest`), spec đọc JSON bằng `fs.readFileSync` (đồng bộ). Ưu điểm: JSON commit được, diff được, review được.
3. **Đọc trong test** (không sinh test theo dòng): chỉ dùng khi không cần mỗi dòng một test.

Sai lầm cần tránh: gọi `readExcel().then(rows => rows.forEach(r => test(...)))` — test được khai báo **sau** khi Playwright thu thập xong ⇒ không test nào chạy (hoặc báo lỗi khai báo test sai thời điểm).

---

### Câu 12 (Senior) — Shared session hay per-worker session cho một bộ 500 test? Lập luận.
*Shared or per-worker session for a 500-test suite? Justify.*

**Trả lời / Answer**

Tiêu chí ra quyết định:

| Câu hỏi | Nếu "có" ⇒ |
|---|---|
| Có test logout / đổi mật khẩu / đổi cài đặt tài khoản (ngôn ngữ, timezone)? | Per-worker, hoặc cô lập các test đó với state rỗng |
| Ứng dụng giới hạn số phiên đồng thời/ mỗi tài khoản? | Per-worker **với tài khoản riêng** |
| Dữ liệu gắn theo user (giỏ hàng, nháp, thông báo)? | Per-worker tài khoản riêng (ví dụ Book: register user theo `parallelIndex`) |
| Bộ test chủ yếu đọc, server cho nhiều phiên? | Shared (1 setup project) — nhanh, đơn giản |

Thực tế thường **lai**: shared state cho đa số test đọc; per-worker hoặc state rỗng cho nhóm test thay đổi trạng thái tài khoản. Thêm: theo dõi thời gian sống của session (chạy lâu có thể hết hạn), không commit file state, tạo tài khoản test qua API thay vì UI.

---

## Phần 2 — Tình huống thực tế / Real scenarios

### Tình huống 1 — Pass ở local, fail ngẫu nhiên trên CI: "expected 1, received 2"
*Passes locally, flaky on CI: "expected 1, received 2".*

**Bối cảnh**: Test tìm customer `toHaveCount(1)` pass khi chạy local `--workers=1`, nhưng trên CI (`workers: 4`, `fullyParallel: true`) thỉnh thoảng fail vì thấy 2 dòng.

**Cách giải từng bước / Step by step**

1. **Tái hiện**: `npx playwright test customers --repeat-each=5 --workers=4` ⇒ fail xuất hiện thường hơn ⇒ nghi vấn xung đột dữ liệu giữa worker.
2. **Xem trace** (`npx playwright show-trace`): ảnh chụp bảng có 2 dòng cùng tên `PW Customer 1795...`.
3. **Tìm nguyên nhân**: tên sinh bằng `Date.now()` — hai worker tạo customer cùng một mili-giây ⇒ trùng.
4. **Sửa**: thêm `parallelIndex` và chuỗi Faker:

```ts
const company = `PW Customer ${Date.now()}-${test.info().parallelIndex}-${faker.string.alphanumeric(5)}`;
```

5. **Kiểm tra lại cleanup**: dòng thứ 2 có thể là **rác** từ lần chạy trước bị dừng giữa chừng ⇒ đảm bảo cleanup nằm trong fixture (chạy cả khi fail) và có teardown project dọn theo tiền tố `RUN_ID`.
6. **Xác nhận**: chạy lại `--repeat-each=5 --workers=4` ⇒ ổn định.

---

### Tình huống 2 — Thêm một test logout, cả bộ test bỗng bị đá về trang Login
*After adding a logout test, many tests suddenly land on the login page.*

**Bối cảnh**: Dùng setup project + `admin.json` cho tất cả. Sau khi đồng nghiệp thêm test "Admin logout", hàng loạt test khác fail ngẫu nhiên với URL `/admin/authentication`.

**Cách giải từng bước**

1. **Nhận diện**: các test fail không liên quan nhau, nhưng đều bị redirect về login ⇒ session bị huỷ.
2. **Hiểu cơ chế**: mọi worker dùng **cùng cookie phiên**; logout huỷ session phía server ⇒ cookie trong `admin.json` hết hiệu lực cho tất cả.
3. **Sửa test logout** — dùng phiên riêng:

```ts
test.describe('Logout', () => {
  test.use({ storageState: { cookies: [], origins: [] } });

  test('Admin logout bằng phiên riêng', async ({ page }) => {
    await page.goto('/admin/authentication');
    await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
    await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
    await page.getByRole('button', { name: 'Login' }).click();
    await expect(page).toHaveTitle(/Dashboard/);
    // ...thao tác logout qua UI (kiểm tra DOM menu hồ sơ trước)
    await expect(page).toHaveURL(/\/admin\/authentication/);
  });
});
```

4. **Lưu ý**: một số hệ thống huỷ **mọi** phiên của tài khoản khi logout. Nếu vậy, chuyển test logout sang tài khoản riêng, hoặc chạy nó ở project cuối cùng (`dependencies` vào project chính).
5. **Phòng ngừa**: đưa quy tắc vào code review — test thay đổi trạng thái tài khoản không được dùng shared state; cân nhắc per-worker state (README 1.2.4).

---

### Tình huống 3 — Data từ BA: cột đầu `undefined`, số điện thoại mất số 0
*Data from BA: first column is undefined, phone numbers lose the leading zero.*

**Bối cảnh**: BA gửi `customers.csv` (lưu từ Excel) và `customers.xlsx`. Test báo tên `[undefined] ...` và assert phone fail: mong đợi `0903000001` nhận `903000001`.

**Cách giải từng bước**

1. **CSV — cột đầu `undefined`**: in `Object.keys(rows[0])` ⇒ thấy `'\uFEFFcaseId'` ⇒ Excel đã chèn BOM. Sửa:

```ts
parse(content, { columns: true, skip_empty_lines: true, trim: true, bom: true });
```

2. **Excel — mất số 0**: ô phone được nhập kiểu Number. Hai hướng:
   - Yêu cầu BA định dạng cột phone là **Text** (giải pháp gốc).
   - Phòng thủ trong code: chuẩn hoá khi đọc, ví dụ `phone.padStart(10, '0')` nếu quy ước 10 số — ghi rõ quy ước trong code.
3. **Ngăn lỗi tái diễn**: thêm validate khi đọc data (thiếu cột, sai định dạng ⇒ ném lỗi rõ ràng ngay lúc thu thập test):

```ts
for (const [i, r] of rows.entries()) {
  if (!r.caseId) throw new Error(`Dòng ${i + 2}: thiếu caseId (kiểm tra BOM/tiêu đề)`);
  if (r.phone && !/^0\d{9}$/.test(r.phone)) throw new Error(`Dòng ${i + 2}: phone sai định dạng "${r.phone}"`);
}
```

4. **Đề xuất quy trình**: dùng CSV UTF-8 commit vào repo (review được qua Git), Excel chỉ là nguồn gốc → script chuyển sang JSON/CSV trước khi chạy.

---

### Tình huống 4 — CI lần đầu: `ENOENT: no such file or directory, open 'playwright/.auth/admin.json'`
*First CI run fails with ENOENT for admin.json.*

**Bối cảnh**: Local chạy tốt (vì máy có sẵn file state từ trước), CI fail ngay.

**Cách giải từng bước**

1. Kiểm tra project dùng `storageState` có `dependencies: ['setup']` chưa — nếu thiếu, Playwright không đảm bảo setup chạy trước.
2. Kiểm tra `testMatch` của `setup` có khớp `auth.setup.ts` không (ví dụ đặt sai thư mục `testDir`).
3. Kiểm tra `storageState` có bị đặt ở `use` **cấp cao nhất** không — nếu có, chính project `setup` cũng cố nạp file ⇒ ENOENT. Chuyển vào `use` của project test.
4. Kiểm tra lệnh CI: chạy `--project=chromium` **vẫn** kéo theo `setup` (dependencies tự chạy), nhưng nếu dùng cờ `--no-deps` thì không.
5. Kiểm tra secret `CRM_USER`/`CRM_PASSWORD` đã cấu hình trên CI — nếu rỗng, setup fail ⇒ project phụ thuộc bị bỏ qua.
6. Bài học: xoá `playwright/.auth/` ở local rồi chạy lại để mô phỏng môi trường "sạch" giống CI.

---

⬅️ [Về bài giảng / Back to lesson](./README.md) · 📝 [Bài tập / Practice](./bai-tap.md)
