# Bài 10 (Phần B) — Kiểm tra kiến thức / Knowledge check

← [Quay lại bài giảng / Back to lesson](./README.md) · [Bài tập / Practice](./bai-tap.md)

## 6. Kiểm tra kiến thức / Knowledge check

### Phần 1 — Câu hỏi phỏng vấn / Interview questions

#### Câu 1 (Junior) — Fixture trong Playwright là gì? Vì sao test viết `async ({ page }) => {}`? / What is a fixture and why `({ page })`?

**Trả lời / Answer.** Fixture là tài nguyên mà Playwright Test **chuẩn bị** trước test, **đưa vào** test qua tham số và **dọn dẹp** sau test (ví dụ `page`, `context`, `request`, hoặc fixture tự viết như `loggedInPage`).
`({ page })` là object destructuring: Playwright truyền vào một object chứa các fixture, và nó **đọc tên** trong cặp ngoặc để biết cần setup fixture nào. Fixture không được xin thì không được tạo (lazy). Vì vậy tham số đầu **bắt buộc** là destructuring — viết `async (args) =>` sẽ bị báo lỗi.

*A fixture is a resource Playwright sets up, injects and tears down per test. Destructuring lets Playwright see which fixtures you need; unrequested fixtures are never created.*

---

#### Câu 2 (Junior) — Phân biệt `browser`, `context`, `page`, `request` / Differences between built-ins

**Trả lời.**

| Fixture | Là gì | Scope | Ghi chú |
|---|---|---|---|
| `browser` | Tiến trình trình duyệt | worker | Dùng chung trong worker; dùng để tạo thêm context |
| `context` | Phiên ẩn danh riêng (cookie, storage) | test | Mỗi test một context mới → cô lập |
| `page` | Một tab trong `context` | test | Dùng cho hầu hết test UI |
| `request` | API client độc lập | test | **Không** chung cookie với `page`; muốn chung dùng `page.request` |
| `browserName` | `'chromium' \| 'firefox' \| 'webkit'` | worker | Dùng với `test.skip(...)` |

---

#### Câu 3 (Junior+) — Hàm `use` làm gì? Điều gì xảy ra nếu quên `await use(...)`? / What does `use` do?

**Trả lời.** `use(value)` giao giá trị cho test và trả về Promise chỉ hoàn tất **sau khi test xong**. Code trước `use` là setup, sau `use` là teardown (luôn chạy, kể cả test fail).
Nếu quên `await`, hàm fixture chạy tiếp ngay sang teardown — ví dụ đóng context **trong khi test vẫn đang dùng** → lỗi kiểu *"Target page, context or browser has been closed"*. Gọi `use` hai lần hoặc không gọi lần nào cũng là lỗi.

---

#### Câu 4 (Middle) — Fixture khác `beforeEach`/`afterEach` thế nào? Khi nào vẫn dùng hook? / Fixtures vs hooks

**Trả lời.**
- Fixture **chỉ chạy khi được xin** (lazy); hook chạy cho mọi test trong phạm vi.
- Fixture **tái sử dụng giữa file** qua import; hook phải copy.
- Fixture truyền giá trị qua tham số **có kiểu**; hook truyền qua biến `let` bên ngoài.
- Setup và teardown nằm **cùng một hàm** (closure giữ biến); hook tách thành 2 nơi.
- Fixture khai báo **phụ thuộc tường minh** (chaining).

Vẫn dùng hook khi: thao tác chỉ liên quan đến **một file/describe** cụ thể, rất ngắn và không cần tái sử dụng (ví dụ `beforeEach` gọi `page.goto('/admin/clients')` cho một file chỉ test trang Customers).

---

#### Câu 5 (Middle) — `scope: 'test'` và `scope: 'worker'` khác nhau thế nào? Ràng buộc gì? / Test vs worker scope

**Trả lời.**
- **test**: setup trước mỗi test cần nó, teardown ngay sau test. Dùng cho thứ có trạng thái cần cô lập (page, dữ liệu tạm).
- **worker**: setup lần đầu một test trong worker cần nó, teardown khi worker tắt. Dùng cho thứ **tốn kém và an toàn để chia sẻ** (file storageState, token, API client không trạng thái).
- Ràng buộc: worker fixture **không được** phụ thuộc test fixture (`page`, `context`...), chỉ phụ thuộc worker fixture (`browser`, `playwright`...). Kiểu TypeScript khai báo ở generic thứ 2: `base.extend<TestF, WorkerF>`.
- Lưu ý: "1 lần / worker", **không** phải "1 lần / cả lần chạy"; và sau khi có test fail, worker bị thay mới → worker fixture setup lại.

---

#### Câu 6 (Middle) — Thứ tự setup và teardown của fixture được quyết định thế nào? / Setup/teardown order

**Trả lời.**
1. Fixture phụ thuộc được setup **trước** fixture dùng nó (theo đồ thị phụ thuộc).
2. Worker fixture setup trước test fixture; `auto` fixture setup trước fixture thường cùng scope.
3. Teardown theo **thứ tự ngược** setup (LIFO).
4. Fixture không ai xin (và không `auto`) **không chạy**.

Ví dụ: `b` cần `a`, `a` cần worker `w`, có `autoLog` auto → setup `w, autoLog, a, b`; teardown `b, a, autoLog`; `w` teardown khi worker kết thúc.

---

#### Câu 7 (Middle+) — Fixture Chaining là gì? Cho ví dụ với CRM. / What is fixture chaining?

**Trả lời.** Một fixture xin fixture khác trong tham số đầu, giống test xin fixture. Playwright tự resolve đồ thị phụ thuộc, và trong một test mỗi fixture chỉ tạo **một lần** (mọi nơi xin `page` đều nhận cùng một page).

```ts
export const test = base.extend<{ loginPage: LoginPage; loggedInPage: Page; customer: Customer }>({
  loginPage: async ({ page }, use) => { await use(new LoginPage(page)); },
  loggedInPage: async ({ loginPage, page }, use) => {
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
    await use(page);
  },
  customer: async ({ loggedInPage }, use) => {
    const company = `PW ${Date.now()}`;
    const form = new CustomerFormPage(loggedInPage);
    await form.goto();
    await form.create({ company });
    await use({ id: loggedInPage.url().match(/client\/(\d+)/)![1], company });
    await new CustomersPage(loggedInPage).deleteCustomer(company);
  },
});
```

Lợi ích: logic đăng nhập ở 1 chỗ; đổi cách đăng nhập (UI → storageState) không ảnh hưởng `customer`. Không được tạo vòng tròn phụ thuộc.

---

#### Câu 8 (Middle+) — `auto: true` dùng khi nào? Rủi ro gì? / When to use auto fixtures

**Trả lời.** Dùng cho việc **mọi test đều phải làm** mà test không cần biết: gắn listener lỗi console, đính log/ảnh khi fail, kiểm tra biến môi trường, ghi thời gian.
Rủi ro: chạy cho **mọi** test → chậm thì làm chậm cả bộ; nếu nó phụ thuộc `page`, cả test API thuần cũng phải tạo page. Giải pháp: giữ auto fixture **rất nhẹ**, hoặc chỉ áp dụng trong bộ fixture của dự án UI.

---

#### Câu 9 (Senior) — `mergeTests` và `mergeExpects` giải quyết vấn đề gì? Khác `extend` nối tiếp thế nào? / Why mergeTests/mergeExpects?

**Trả lời.** Khi có nhiều bộ fixture **độc lập** (CRM UI, Book API, diagnostics), mỗi bộ export `test` riêng. `mergeTests(a, b, c)` tạo một `test` có tất cả fixture; `mergeExpects(e1, e2)` tạo một `expect` có tất cả custom matcher. Đặt trong `fixtures/index.ts` để mọi test import từ một nơi.
Khác `extend` nối tiếp: `b = a.extend(...)` tạo quan hệ **kế thừa** — bộ b phụ thuộc a. `mergeTests` dành cho các bộ **song song**, không biết nhau. Cần tránh trùng tên fixture giữa các bộ, và nhớ export `expect` đã merge (dùng `expect` gốc sẽ thiếu matcher).

---

#### Câu 10 (Senior) — Thiết kế fixture tạo dữ liệu thế nào cho an toàn khi chạy song song trên môi trường dùng chung? / Designing data fixtures

**Trả lời.**
1. **Dữ liệu duy nhất**: tên chứa timestamp + random/`testInfo.workerIndex`; không dùng tên cố định.
2. **Tạo bằng API** nếu có (nhanh, ổn định); UI chỉ khi không có API.
3. **Teardown idempotent**: kiểm tra tồn tại rồi mới xoá, hoặc xoá qua API chấp nhận 404.
4. **Teardown có kiểm chứng** và **không nuốt lỗi** âm thầm; log ID đã tạo để dọn tay nếu cần.
5. **Timeout riêng** cho fixture chậm (`{ timeout: 60_000 }`).
6. **Một trách nhiệm**: fixture chỉ tạo/xoá đối tượng của nó, assertion nghiệp vụ để test.
7. Có cơ chế "quét rác" định kỳ theo tiền tố (ví dụ xoá mọi khách hàng `PW ` cũ hơn 1 ngày) cho trường hợp tiến trình bị kill giữa chừng (teardown không kịp chạy).

---

#### Câu 11 (Senior) — Làm sao để chỉ đăng nhập một lần cho cả worker mà vẫn giữ cô lập giữa các test? / Login once per worker with isolation

**Trả lời.** Dùng worker fixture tạo file `storageState` (đăng nhập bằng `browser.newPage({ storageState: undefined })`, lưu `context.storageState({ path })`), rồi **ghi đè option `storageState`** bằng file đó. Mỗi test vẫn có `context` **mới** (cô lập) nhưng khởi tạo với cookie đã đăng nhập. Đặt tên file theo `workerInfo.parallelIndex` để worker không ghi đè nhau, lưu trong `project.outputDir`. Không bao giờ chia sẻ một `page` giữa các test.

---

### Phần 2 — Tình huống thực tế / Real scenarios

#### Tình huống 1 — Site demo đầy khách hàng rác "Test Company" / Shared demo polluted with leftover data

**Bối cảnh.** Nhóm em có 30 test CRM tự tạo khách hàng tên `Test Company` và xoá ở **cuối test**. Sau vài tuần, danh sách có hàng trăm `Test Company`; test tìm kiếm bắt đầu fail ngẫu nhiên vì thấy nhiều dòng.

**Phân tích nguyên nhân.**
1. Tên cố định → test song song (và người khác) đụng nhau.
2. Xoá ở cuối test → test fail giữa chừng thì không xoá.

**Giải pháp từng bước / Step-by-step.**

1. Chuyển việc tạo/xoá vào fixture `customer`, tên duy nhất:

```ts
customer: [async ({ loggedInPage, customersPage }, use, testInfo) => {
  const company = `PW ${testInfo.workerIndex}-${Date.now()}`;
  const form = new CustomerFormPage(loggedInPage);
  await form.goto();
  await form.create({ company });
  await expect(loggedInPage).toHaveURL(/\/admin\/clients\/client\/\d+/);
  const id = loggedInPage.url().match(/\/client\/(\d+)/)![1];

  await use({ id, company });

  await customersPage.deleteCustomer(company);                 // luôn chạy, kể cả khi test fail
  await expect(customersPage.row(company)).toHaveCount(0);
}, { timeout: 60_000 }],
```

2. Test chỉ xin `customer` và dùng `customer.company` — xoá mọi đoạn tạo/xoá trong test.
3. Assertion tìm kiếm dùng `toHaveCount(1)` trên **tên duy nhất** → không còn nhập nhằng.
4. Dọn rác cũ một lần (thủ công hoặc script quét các bản ghi có tiền tố cũ), và thống nhất quy ước tiền tố `PW ` cho dữ liệu automation.

**Kết quả.** Không còn rác mới; test tìm kiếm ổn định khi chạy song song.

---

#### Tình huống 2 — Bộ test chậm vì đăng nhập UI trong mọi test / Suite slow due to UI login

**Bối cảnh.** 120 test CRM, mỗi test xin `loggedInPage` (đăng nhập UI ~3 giây). CI mất thêm ~6 phút chỉ để đăng nhập.

**Giải pháp từng bước.**

1. Thêm worker fixture `workerStorageState` + ghi đè `storageState`:

```ts
export const test = base.extend<CrmFixtures, { workerStorageState: string }>({
  storageState: ({ workerStorageState }, use) => use(workerStorageState),

  workerStorageState: [async ({ browser }, use, workerInfo) => {
    const file = path.resolve(workerInfo.project.outputDir, `.auth/crm-${workerInfo.parallelIndex}.json`);
    const page = await browser.newPage({ storageState: undefined, baseURL: 'https://crm.anhtester.com' });
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
    await page.context().storageState({ path: file });
    await page.close();
    await use(file);
  }, { scope: 'worker' }],

  // 2. loggedInPage không đăng nhập nữa, chỉ xác nhận phiên còn hiệu lực
  loggedInPage: async ({ page }, use) => {
    await page.goto('/admin/');
    await expect(page).toHaveTitle(/Dashboard/);
    await use(page);
  },
  // ...các fixture khác giữ nguyên vì chỉ phụ thuộc loggedInPage
});
```

2. `loggedInPage` giữ **nguyên tên** → không test nào phải sửa (sức mạnh của chaining).
3. Riêng các test kiểm tra **chính màn hình đăng nhập** phải chạy với phiên trống: trong file đó dùng `test.use({ storageState: { cookies: [], origins: [] } })`.
4. Đo lại: số lần đăng nhập UI = số worker.

**Kết quả.** Với 4 worker: 4 lần đăng nhập thay vì 120; cô lập giữa các test vẫn giữ nguyên vì mỗi test có context riêng.

---

#### Tình huống 3 — Hai nhóm, hai bộ fixture, một test cần cả hai / Two teams' fixtures in one test

**Bối cảnh.** Nhóm UI có `crm.fixtures.ts` (export `test`, `expect` với `toHaveCustomerRow`). Nhóm API có `api.fixtures.ts` (export `test` với `bookApi`, `expect` với `toHaveStatusCode`). Một test end-to-end cần cả hai. Ai đó viết:

```ts
import { test } from '../fixtures/crm.fixtures';
import { expect } from '../fixtures/api.fixtures';
// -> test không có bookApi; expect không có toHaveCustomerRow
```

Ngoài ra cả hai bộ đều định nghĩa fixture tên `api` với ý nghĩa khác nhau.

**Giải pháp từng bước.**

1. Đổi tên fixture trùng theo miền: `crmApi` và `bookApi`.
2. Tạo điểm vào duy nhất:

```ts
// fixtures/index.ts
import { mergeTests, mergeExpects } from '@playwright/test';
import { test as crmTest, expect as crmExpect } from './crm.fixtures';
import { test as apiTest, expect as apiExpect } from './api.fixtures';

export const test = mergeTests(crmTest, apiTest);
export const expect = mergeExpects(crmExpect, apiExpect);
```

3. Test import từ một nơi:

```ts
import { test, expect } from '../fixtures/index';

test('e2e CRM + Book', async ({ customer, customersPage, bookApi }) => {
  expect(await bookApi.get('/api/book', { params: { limit: 1 } })).toHaveStatusCode(200);
  await customersPage.goto();
  await customersPage.search(customer.company);
  await expect(customersPage.table).toHaveCustomerRow(customer.company);
});
```

4. Thêm quy tắc review/lint: file test **không** import trực tiếp `@playwright/test` hay các file fixture con, chỉ import `fixtures/index`.

**Kết quả.** Một `test` và một `expect` duy nhất cho cả dự án; hai nhóm vẫn phát triển bộ fixture độc lập.

---

#### Tình huống 4 — Teardown làm test bị timeout / Teardown causes timeouts

**Bối cảnh.** Test pass nhưng báo cáo ghi *"Test timeout of 30000ms exceeded while tearing down "customer""*.

**Phân tích.** Teardown của fixture test **dùng chung timeout** với test. Tạo + xoá qua UI cộng với thân test vượt 30 giây.

**Giải pháp từng bước.**
1. Đặt timeout riêng cho fixture chậm: `customer: [async (...) => {...}, { timeout: 60_000 }]`.
2. Tối ưu teardown: điều hướng thẳng tới danh sách + tìm kiếm (đã làm trong `deleteCustomer`), tránh bước thừa; nếu hệ thống có API xoá thì dùng API.
3. Làm teardown idempotent để không mất thời gian chờ phần tử không tồn tại.
4. Theo dõi thời gian fixture trong HTML report / trace để phát hiện fixture chậm bất thường.

---

← [Quay lại bài giảng / Back to lesson](./README.md) · [Bài tập / Practice](./bai-tap.md)
