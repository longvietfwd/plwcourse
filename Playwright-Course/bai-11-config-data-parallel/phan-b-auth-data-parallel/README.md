# Bài 11 (Phần B) — Storage State, data test từ file, Data-driven + Faker, Parallel
# Lesson 11 (Part B) — Storage State, file-based test data, Data-driven + Faker, Parallel

> 🎯 **Mục tiêu / Goal**: Sau bài này, em sẽ biết đăng nhập **một lần** rồi dùng lại phiên (session) cho hàng trăm test, tách dữ liệu test ra file JSON/CSV/Excel, sinh dữ liệu ngẫu nhiên bằng Faker, và cho test chạy **song song** mà không "giẫm chân" nhau.
> *After this lesson you can log in once and reuse the session, drive tests from JSON/CSV/Excel files, generate random data with Faker, and run tests in parallel safely.*

> 📌 **Lưu ý / Note**: Bài này là **tài liệu**. Mọi đoạn code nằm trong khối code để em đọc và tự gõ lại vào dự án của mình. Tài khoản CRM luôn đọc từ biến môi trường `process.env.CRM_USER` / `process.env.CRM_PASSWORD` (xem Phần A về file `.env`).
> *This lesson is documentation only; credentials always come from environment variables.*

Trang dùng để minh hoạ / Practice sites:

- CRM (Perfex CRM): `https://crm.anhtester.com` — trang Admin, form **New Customer** ở `/admin/clients/client`.
- Book Management: `https://book.anhtester.com` — REST API có `POST /api/register`, `POST /api/login`, `GET /api/me`.

---

## Mục lục / Table of contents

- [0. Cấu trúc thư mục dùng trong bài / Folder layout used in this lesson](#0-cấu-trúc-thư-mục-dùng-trong-bài--folder-layout-used-in-this-lesson)
- [Phần 1 — Storage State & nhiều tài khoản / Storage State & multiple accounts](#phần-1--storage-state--nhiều-tài-khoản--storage-state--multiple-accounts)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Cú pháp và cách sử dụng / Syntax & usage](#12-cú-pháp-và-cách-sử-dụng--syntax--usage)
    - 1.2.1 Đăng nhập một lần bằng setup project / Log in once with a setup project
    - 1.2.2 Dùng phiên Admin để thêm Customer / Use the Admin session to add a Customer
    - 1.2.3 Test nhiều tài khoản / Testing with multiple accounts
    - 1.2.4 Một phiên dùng chung cho nhiều worker / One session shared by many workers
  - [1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#13-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [1.4 Best Practices](#14-best-practices)
- [Phần 2 — Data test từ file / Test data from files](#phần-2--data-test-từ-file--test-data-from-files)
  - [2.1 Kiến thức nền tảng / Foundations](#21-kiến-thức-nền-tảng--foundations) — Vì sao tách data ra file
  - [2.2 Cú pháp và cách sử dụng / Syntax & usage](#22-cú-pháp-và-cách-sử-dụng--syntax--usage) — JSON, CSV, Excel
  - [2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#23-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [2.4 Best Practices](#24-best-practices)
- [Phần 3 — Data-driven test & Faker / Data-driven testing & Faker](#phần-3--data-driven-test--faker--data-driven-testing--faker)
  - [3.1 Kiến thức nền tảng / Foundations](#31-kiến-thức-nền-tảng--foundations) — Data-driven là gì, Faker là gì
  - [3.2 Cú pháp và cách sử dụng / Syntax & usage](#32-cú-pháp-và-cách-sử-dụng--syntax--usage) — vòng lặp tạo test, 3 lỗi hay gặp, Faker + seed
  - [3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#33-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage) — Data-driven CSV & Excel cho Customer
  - [3.4 Best Practices](#34-best-practices)
- [Phần 4 — Chạy song song / Parallel execution](#phần-4--chạy-song-song--parallel-execution)
  - [4.1 Kiến thức nền tảng / Foundations](#41-kiến-thức-nền-tảng--foundations) — Song song là gì, worker là gì
  - [4.2 Cú pháp và cách sử dụng / Syntax & usage](#42-cú-pháp-và-cách-sử-dụng--syntax--usage) — workers, fullyParallel, describe serial/parallel
  - [4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#43-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage) — viết test độc lập
  - [4.4 Best Practices](#44-best-practices)
- [Bảng tra checklist / Checklist map](#bảng-tra-checklist--checklist-map)
- [Tiếp theo / Next](#tiếp-theo--next)

---

## 0. Cấu trúc thư mục dùng trong bài / Folder layout used in this lesson

Các ví dụ trong bài giả định dự án có cấu trúc như sau (chỉ để minh hoạ đường dẫn):
*Examples assume this illustrative project layout:*

```text
my-project/
├─ playwright.config.ts
├─ .env                         # CRM_USER, CRM_PASSWORD (KHÔNG commit / never commit)
├─ .gitignore                   # có dòng: playwright/.auth/
├─ playwright/
│  └─ .auth/                    # file storageState sinh ra lúc chạy / generated session files
├─ data/
│  ├─ customers.json
│  ├─ customers.csv
│  └─ customers.xlsx
├─ pages/                       # Page Object Model
│  ├─ customer-form.page.ts
│  └─ customers-list.page.ts
├─ fixtures/
│  └─ crm.fixture.ts
├─ utils/
│  ├─ read-data.ts              # đọc JSON / CSV / Excel
│  └─ customer-factory.ts       # sinh data bằng Faker
└─ tests/
   ├─ auth.setup.ts
   ├─ customers/*.spec.ts
   └─ book/*.spec.ts
```

Thư viện cần có trong dự án (em tự cài khi làm dự án thật): `@playwright/test`, `dotenv`, `@faker-js/faker`, `csv-parse`, `exceljs`.
*Libraries used: `@playwright/test`, `dotenv`, `@faker-js/faker`, `csv-parse`, `exceljs`.*

---

# Phần 1 — Storage State & nhiều tài khoản / Storage State & multiple accounts

## 1.1 Kiến thức nền tảng / Foundations

### 1.1.1 Cookie, session và storageState là gì? / What are cookies, sessions and storageState?

🏢 **Ví dụ đời thường / Analogy**: Em đến toà nhà văn phòng. Lần đầu, bảo vệ kiểm tra CCCD rồi phát cho em một **thẻ ra vào**. Những lần sau em chỉ cần quẹt thẻ, không phải trình CCCD nữa.

- **CCCD** = email + mật khẩu.
- **Thẻ ra vào** = **cookie phiên (session cookie)** mà server gửi về sau khi đăng nhập thành công.
- **Photo thẻ ra cho cả nhóm dùng** = **storageState**.

**storageState** là ảnh chụp (snapshot) trạng thái lưu trữ của trình duyệt: **cookies** + **localStorage** của từng origin (tuỳ chọn thêm IndexedDB). Playwright lưu nó thành file JSON và có thể "nạp" lại vào một browser context mới.
*storageState is a JSON snapshot of a browser context's cookies and localStorage (optionally IndexedDB) that can be loaded into a new context.*

File `playwright/.auth/admin.json` trông đại khái như sau (giá trị đã rút gọn):

```json
{
  "cookies": [
    {
      "name": "sp_session",
      "value": "abc123...",
      "domain": "crm.anhtester.com",
      "path": "/",
      "expires": 1798765432,
      "httpOnly": true,
      "secure": true,
      "sameSite": "Lax"
    }
  ],
  "origins": [
    { "origin": "https://crm.anhtester.com", "localStorage": [] }
  ]
}
```

> ⚠️ Tên/giá trị cookie ở trên chỉ minh hoạ cấu trúc, cookie thật của CRM có thể khác. *Cookie names are illustrative.*

**Vấn đề nó giải quyết / Problem it solves**: Nếu 200 test đều phải đăng nhập qua UI, mỗi lần mất ~3–5 giây → tốn 10–15 phút chỉ để… đăng nhập. Chưa kể form login bị lỗi thì **tất cả** test đều đỏ, rất khó đọc báo cáo. Với storageState, ta đăng nhập **một lần**, mọi test khác bắt đầu ở trạng thái "đã đăng nhập".
*Logging in through the UI in every test is slow and noisy; storageState lets you log in once and start every test already authenticated.*

| Khái niệm / Concept | Là gì / What it is | Dễ nhầm với / Often confused with |
|---|---|---|
| Cookie | Mẩu dữ liệu nhỏ server gửi, trình duyệt tự gửi lại mỗi request | localStorage (JS tự đọc/ghi, không tự gửi lên server) |
| Session (phiên) | Trạng thái "đã đăng nhập" phía server, nhận diện qua cookie | Browser context (là "hồ sơ trình duyệt" cô lập của Playwright) |
| storageState | File JSON chứa cookies + localStorage | `sessionStorage` — **không** được lưu trong storageState |
| Browser context | Một "cửa sổ ẩn danh" riêng; mỗi test có context riêng | Browser (cả chương trình Chromium) |

### 1.1.2 Setup project và dependencies / Setup project & dependencies

**Project** trong `playwright.config.ts` là một "nhóm cấu hình" (ví dụ: chạy trên Chrome, Firefox...). Ta có thể tạo thêm một project đặc biệt tên `setup` chỉ để **đăng nhập và lưu storageState**. Các project khác khai báo `dependencies: ['setup']` → Playwright **luôn chạy setup trước**, xong (và pass) mới chạy test chính.
*A setup project is a normal project whose only job is to authenticate and save storageState; other projects list it in `dependencies` so it always runs first.*

🍳 **Ví dụ đời thường**: Trước khi nấu cỗ (chạy test), phải đi chợ (setup). Đầu bếp nào cũng **phụ thuộc** (depend on) việc đi chợ xong.

| Cách / Approach | Ưu điểm / Pros | Nhược điểm / Cons |
|---|---|---|
| Đăng nhập trong `beforeEach` | Dễ hiểu | Chậm, lặp lại mỗi test |
| `globalSetup` (hàm chạy một lần) | Chạy một lần | Không có trace/report, không dùng được fixtures như `page` → khó debug |
| **Setup project + dependencies** ✅ | Chạy một lần, có trace, report, retries, fixtures | Phải hiểu khái niệm project |

> Playwright khuyến nghị **setup project** thay vì `globalSetup` cho việc đăng nhập. *Playwright recommends setup projects over globalSetup.*

### 1.1.3 Nhiều tài khoản / Multiple accounts

Ứng dụng thật luôn có **nhiều vai trò (roles)**: Admin, nhân viên, khách hàng... Cùng một chức năng nhưng mỗi vai trò thấy khác nhau. Vì vậy ta cần **nhiều file storageState**, mỗi file một tài khoản: `admin.json`, `staff.json`, `user-1.json`...
*Real apps have several roles, so we keep one storageState file per account/role.*

- CRM demo chỉ cung cấp **một** tài khoản Admin (qua `.env`) → ta minh hoạ thêm vai trò "khách chưa đăng nhập" (guest/anonymous).
- Book Management cho phép **tự đăng ký** qua `POST /api/register` → ta tạo nhiều user **duy nhất** (unique) cho mỗi lần chạy.

### 1.1.4 Phiên dùng chung hay phiên riêng mỗi worker? / Shared vs per-worker session

**Worker** là một tiến trình (process) Node chạy test (chi tiết ở Phần 4). Khi chạy song song có nhiều worker cùng lúc.

| Chiến lược / Strategy | Mô tả / Description | Dùng khi / Use when | Rủi ro / Risk |
|---|---|---|---|
| **Shared state** (1 file cho tất cả) | Setup project đăng nhập 1 lần, mọi worker nạp cùng `admin.json` | Test chủ yếu **đọc**, không đổi trạng thái tài khoản | 1 test bấm **Logout** → huỷ session phía server → các worker khác đồng loạt bị đá ra |
| **Per-worker state** (mỗi worker 1 file) | Mỗi worker tự đăng nhập (hoặc dùng tài khoản riêng) theo `parallelIndex` | Test **thay đổi** dữ liệu của user (giỏ hàng, profile, cài đặt) | Tốn thêm vài lần đăng nhập; cần đủ tài khoản |

*Shared state is fastest but fragile when tests mutate account-level state; per-worker state isolates workers at the cost of extra logins.*

`parallelIndex` là số thứ tự của "khe" worker, luôn nằm trong khoảng `0 .. workers-1`, và **giữ nguyên** khi worker bị khởi động lại sau lỗi. Còn `workerIndex` **tăng mãi** mỗi khi có worker mới. → Dùng `parallelIndex` để chọn tài khoản/ file state.
*`parallelIndex` is stable in `0..workers-1`; `workerIndex` keeps growing when workers restart — use `parallelIndex` to pick an account.*

---

## 1.2 Cú pháp và cách sử dụng / Syntax & usage

### 1.2.1 Đăng nhập một lần bằng setup project / Log in once with a setup project

#### Ví dụ 1 (đơn giản) — Lưu và nạp storageState thủ công / Save & load manually

```ts
// tests/manual-state.spec.ts
import { test, expect } from '@playwright/test';

test('lưu storageState sau khi đăng nhập / save state', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle(/Dashboard/);
  await page.context().storageState({ path: 'playwright/.auth/admin.json' });
});
```

Giải thích từng dòng / Line by line:

1. `import { test, expect }` — lấy hàm khai báo test và hàm kiểm tra.
2. `page.goto(...)` — mở trang đăng nhập CRM.
3. `getByLabel('Email Address').fill(...)` — tìm ô nhập có nhãn "Email Address", điền email lấy từ biến môi trường. Dấu `!` báo TypeScript "chắc chắn có giá trị".
4. `getByLabel('Password')` — tương tự cho mật khẩu.
5. `getByRole('button', { name: 'Login' }).click()` — bấm nút Login.
6. `toHaveTitle(/Dashboard/)` — **chờ** đến khi tiêu đề trang chứa "Dashboard" ⇒ chắc chắn đã đăng nhập xong rồi mới lưu.
7. `page.context().storageState({ path })` — chụp cookies + localStorage của context và ghi ra file (tự tạo thư mục nếu chưa có).

**Kết quả / Result**: `1 passed`, xuất hiện file `playwright/.auth/admin.json`.

Sau đó test khác nạp lại:

```ts
// tests/use-state.spec.ts
import { test, expect } from '@playwright/test';

test.use({ storageState: 'playwright/.auth/admin.json' });

test('vào thẳng Customers không cần login', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/clients');
  await expect(page.getByRole('link', { name: 'New Customer' })).toBeVisible();
});
```

1. `test.use({ storageState })` — mọi test trong file này tạo context **từ file state** ⇒ đã có cookie đăng nhập.
2. `goto('/admin/clients')` — vào thẳng trang Customers.
3. Kiểm tra link "New Customer" hiển thị ⇒ chứng minh đang ở trạng thái đã đăng nhập.

**Kết quả**: `1 passed` — không có bước login nào trong test. ⚠️ Nhược điểm: em phải **tự nhớ** chạy file thứ nhất trước. Ví dụ 2 giải quyết việc đó.

#### Ví dụ 2 (trung bình) — Setup project chuẩn / The standard setup project

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import 'dotenv/config';

export default defineConfig({
  testDir: './tests',
  use: {
    baseURL: 'https://crm.anhtester.com',
    trace: 'on-first-retry',
  },
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
        storageState: 'playwright/.auth/admin.json',
      },
      dependencies: ['setup'],
    },
  ],
});
```

| Dòng / Line | Ý nghĩa / Meaning |
|---|---|
| `import 'dotenv/config'` | Nạp biến từ `.env` vào `process.env` (CRM_USER, CRM_PASSWORD) |
| `baseURL` | Cho phép viết `page.goto('/admin/clients')` ngắn gọn |
| `{ name: 'setup', testMatch: /.*\.setup\.ts/ }` | Project `setup` **chỉ** chạy các file đuôi `.setup.ts` |
| `...devices['Desktop Chrome']` | Cấu hình trình duyệt Chrome desktop có sẵn |
| `storageState: 'playwright/.auth/admin.json'` | Mọi test của project `chromium` khởi động **đã đăng nhập** |
| `dependencies: ['setup']` | Bắt buộc `setup` chạy xong và **pass** rồi mới chạy `chromium` |

```ts
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';

const ADMIN_STATE = 'playwright/.auth/admin.json';

setup('đăng nhập Admin CRM / authenticate as admin', async ({ page }) => {
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveURL(/\/admin\/?$/);
  await expect(page).toHaveTitle(/Dashboard/);
  await page.context().storageState({ path: ADMIN_STATE });
});
```

1. `import { test as setup }` — đổi tên `test` thành `setup` cho dễ đọc (không bắt buộc).
2. `ADMIN_STATE` — gom đường dẫn vào một hằng số, tránh gõ sai.
3. `setup('...', async ({ page }) => ...)` — đây vẫn là một test bình thường ⇒ có trace, screenshot, retries.
4. `goto('/admin/authentication')` — nhờ `baseURL` nên chỉ cần đường dẫn tương đối.
5. Ba dòng tiếp theo: điền email, mật khẩu, bấm Login.
6. `toHaveURL(/\/admin\/?$/)` — chờ chuyển hướng về `https://crm.anhtester.com/admin/`.
7. `toHaveTitle(/Dashboard/)` — chốt chắc chắn đã vào Dashboard.
8. Lưu state ra file.

**Kết quả khi chạy `npx playwright test`** (minh hoạ):

```text
Running 4 tests using 2 workers
  ✓  [setup] › auth.setup.ts:5:1 › đăng nhập Admin CRM / authenticate as admin
  ✓  [chromium] › customers/list.spec.ts:4:1 › ...
  ...
  4 passed
```

Nhớ thêm vào `.gitignore` / *Remember to git-ignore the auth folder*:

```text
playwright/.auth/
```

#### Ví dụ 3 (nâng cao) — Test "chưa đăng nhập", teardown và tái dùng state còn hạn / Logged-out tests, teardown, reuse fresh state

```ts
// tests/auth/logged-out.spec.ts
import { test, expect } from '@playwright/test';

// Ghi đè: context trống, KHÔNG cookie / override with an empty state
test.use({ storageState: { cookies: [], origins: [] } });

test('khách chưa đăng nhập bị chuyển về trang Login', async ({ page }) => {
  await page.goto('/admin/clients');
  await expect(page).toHaveURL(/\/admin\/authentication/);
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
});
```

1. `storageState: { cookies: [], origins: [] }` — truyền **object** thay vì đường dẫn file ⇒ trạng thái rỗng, dù project mặc định đã có `admin.json`.
2. Vào trang Admin khi chưa có phiên ⇒ CRM chuyển hướng về `/admin/authentication`.
3. Kiểm tra heading "Login".

**Kết quả**: `1 passed`.

Thêm **teardown** (dọn dẹp sau khi tất cả test xong) và **bỏ qua đăng nhập lại** nếu state còn mới:

```ts
// playwright.config.ts (trích / excerpt)
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/, teardown: 'cleanup' },
  { name: 'cleanup', testMatch: /.*\.teardown\.ts/ },
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/admin.json' },
    dependencies: ['setup'],
  },
],
```

```ts
// tests/auth.setup.ts — phiên bản tái dùng state còn hạn / reuse fresh state
import { test as setup, expect } from '@playwright/test';
import fs from 'node:fs';

const ADMIN_STATE = 'playwright/.auth/admin.json';
const MAX_AGE_MS = 30 * 60 * 1000; // 30 phút / 30 minutes

setup('authenticate as admin', async ({ page }) => {
  const isFresh =
    fs.existsSync(ADMIN_STATE) &&
    Date.now() - fs.statSync(ADMIN_STATE).mtimeMs < MAX_AGE_MS;

  setup.skip(isFresh, 'State còn mới, bỏ qua login / state is fresh');

  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle(/Dashboard/);
  await page.context().storageState({ path: ADMIN_STATE });
});
```

1. `teardown: 'cleanup'` — sau khi **mọi** project phụ thuộc `setup` chạy xong, Playwright chạy project `cleanup` (ví dụ xoá dữ liệu rác, xoá file state).
2. `fs.existsSync` + `fs.statSync(...).mtimeMs` — kiểm tra file có tồn tại và được ghi cách đây bao lâu.
3. `setup.skip(isFresh, ...)` — nếu `isFresh` là `true` thì đánh dấu bước setup là *skipped* và dừng tại đây. Project phụ thuộc **vẫn chạy** vì skipped không phải failed.
4. Phần còn lại giống ví dụ 2.

**Kết quả lần chạy thứ 2 trong vòng 30 phút**: dòng setup hiển thị là *skipped*, test chính vẫn pass và nhanh hơn. ⚠️ Chỉ dùng mẹo này khi chạy local; trên CI nên đăng nhập mới mỗi lần (session phía server có thể đã hết hạn dù file còn mới).

---

### 1.2.2 Dùng phiên Admin để thêm Customer / Use the Admin session to add a Customer

Khi project `chromium` đã có `storageState` Admin, test **chỉ việc** vào `/admin/clients/client` và làm nghiệp vụ.
*With the admin storageState in place, the test goes straight to the New Customer form.*

#### Ví dụ 1 (đơn giản) — Tạo customer tối thiểu / Minimal customer

```ts
// tests/customers/create-min.spec.ts
import { test, expect } from '@playwright/test';

test('Admin tạo Customer chỉ với Company', async ({ page }) => {
  const company = `PW Company ${Date.now()}`;

  await page.goto('/admin/clients/client');
  await page.getByLabel('Company').fill(company);
  await page.getByRole('button', { name: 'Save', exact: true }).click();

  await expect(page).toHaveURL(/\/admin\/clients\/client\/\d+/);
});
```

1. `` `PW Company ${Date.now()}` `` — tên **duy nhất** nhờ timestamp (site demo dùng chung, tránh trùng).
2. `goto('/admin/clients/client')` — mở form New Customer; không có bước login vì đã nạp storageState.
3. `getByLabel('Company')` — ô Company (bắt buộc).
4. `getByRole('button', { name: 'Save', exact: true })` — `exact: true` để không khớp nhầm nút khác có chữ "Save ...".
5. Sau khi lưu, Perfex chuyển sang trang hồ sơ khách hàng `/admin/clients/client/<id>` ⇒ assert URL có số id.

**Kết quả**: `1 passed`. ⚠️ Nhưng customer vẫn nằm lại trên site → cần **dọn dẹp (cleanup)** — xem ví dụ 3.

#### Ví dụ 2 (trung bình) — Page Object cho form Customer / Page Object for the form

```ts
// pages/customer-form.page.ts
import { expect, type Locator, type Page } from '@playwright/test';

export type CustomerData = {
  company: string;
  vat?: string;
  phone?: string;
  website?: string;
  city?: string;
  zip?: string;
};

export class CustomerFormPage {
  readonly page: Page;
  readonly company: Locator;
  readonly vat: Locator;
  readonly phone: Locator;
  readonly website: Locator;
  readonly city: Locator;
  readonly zip: Locator;
  readonly saveButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.company = page.getByLabel('Company');
    this.vat = page.getByLabel('VAT Number');
    this.phone = page.getByLabel('Phone');
    this.website = page.getByLabel('Website');
    this.city = page.getByLabel('City');
    this.zip = page.getByLabel('Zip Code');
    this.saveButton = page.getByRole('button', { name: 'Save', exact: true });
  }

  async open() {
    await this.page.goto('/admin/clients/client');
    await expect(this.company).toBeVisible();
  }

  async fill(data: CustomerData) {
    await this.company.fill(data.company);
    if (data.vat) await this.vat.fill(data.vat);
    if (data.phone) await this.phone.fill(data.phone);
    if (data.website) await this.website.fill(data.website);
    if (data.city) await this.city.fill(data.city);
    if (data.zip) await this.zip.fill(data.zip);
  }

  /** Lưu và trả về id customer / Save and return the new customer id */
  async save(): Promise<string> {
    await this.saveButton.click();
    await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
    const match = this.page.url().match(/\/client\/(\d+)/);
    if (!match) throw new Error(`Không lấy được id từ URL: ${this.page.url()}`);
    return match[1];
  }
}
```

1. `type CustomerData` — "khuôn" dữ liệu customer; trường có `?` là tuỳ chọn.
2. Các `readonly ...: Locator` — khai báo locator một lần trong constructor, test không cần biết selector.
3. `getByLabel('Phone')`, `getByLabel('Zip Code')`... — dựa trên nhãn hiển thị của form (ổn định hơn CSS).
4. `open()` — mở form và chờ ô Company hiện ra.
5. `fill(data)` — chỉ điền những trường có giá trị.
6. `save()` — bấm Save, chờ URL có id, rồi dùng regex `/\/client\/(\d+)/` lấy id (nhóm `(\d+)` = một hoặc nhiều chữ số).

Test sử dụng:

```ts
import { test } from '@playwright/test';
import { CustomerFormPage } from '../../pages/customer-form.page';

test('tạo customer đầy đủ thông tin', async ({ page }) => {
  const form = new CustomerFormPage(page);
  await form.open();
  await form.fill({ company: `PW Full ${Date.now()}`, vat: 'VN123', phone: '0901234567', city: 'Ha Noi' });
  const id = await form.save();
  console.log('Customer id =', id);
});
```

**Kết quả**: `1 passed`, console in ví dụ `Customer id = 1234` (số thực tế tuỳ site).

#### Ví dụ 3 (nâng cao) — Fixture tự dọn dẹp / Self-cleaning fixture

```ts
// pages/customers-list.page.ts
import { expect, type Locator, type Page } from '@playwright/test';

export class CustomersListPage {
  readonly page: Page;
  readonly searchBox: Locator;
  readonly rows: Locator;

  constructor(page: Page) {
    this.page = page;
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
    this.rows = page.locator('#clients tbody tr');
  }

  async open() {
    await this.page.goto('/admin/clients');
    await expect(this.page.getByRole('link', { name: 'New Customer' })).toBeVisible();
  }

  rowByCompany(company: string) {
    return this.rows.filter({ hasText: company });
  }

  async search(company: string) {
    await this.searchBox.fill(company);
    await expect(this.rowByCompany(company)).toHaveCount(1);
  }

  async deleteByCompany(company: string) {
    await this.open();
    await this.search(company);
    const row = this.rowByCompany(company);
    await row.hover(); // Perfex hiện link Delete khi hover / Delete link appears on hover
    this.page.once('dialog', (dialog) => dialog.accept()); // confirm() của trình duyệt
    await row.getByRole('link', { name: 'Delete' }).click();
    await expect(this.rowByCompany(company)).toHaveCount(0);
  }
}
```

```ts
// fixtures/crm.fixture.ts
import { test as base } from '@playwright/test';
import { CustomerFormPage, type CustomerData } from '../pages/customer-form.page';
import { CustomersListPage } from '../pages/customers-list.page';

type CrmFixtures = {
  customerForm: CustomerFormPage;
  customersList: CustomersListPage;
  createCustomer: (data: CustomerData) => Promise<string>;
};

export const test = base.extend<CrmFixtures>({
  customerForm: async ({ page }, use) => {
    await use(new CustomerFormPage(page));
  },
  customersList: async ({ page }, use) => {
    await use(new CustomersListPage(page));
  },
  createCustomer: async ({ customerForm, customersList }, use) => {
    const created: string[] = [];
    await use(async (data) => {
      await customerForm.open();
      await customerForm.fill(data);
      const id = await customerForm.save();
      created.push(data.company);
      return id;
    });
    // Teardown: luôn chạy kể cả khi test fail / always runs, even on failure
    for (const company of created) {
      await customersList.deleteByCompany(company);
    }
  },
});

export { expect } from '@playwright/test';
```

1. `CustomersListPage` — POM cho danh sách: ô search (`aria-controls="clients"`), các dòng của `table#clients`.
2. `rows.filter({ hasText })` — lọc dòng chứa tên company.
3. `row.hover()` — Perfex chỉ hiện các link thao tác (View/Delete) khi rê chuột vào dòng.
4. `page.once('dialog', d => d.accept())` — đăng ký **trước khi** click, vì link Delete bật hộp `confirm()` gốc của trình duyệt.
5. `base.extend<CrmFixtures>` — tạo `test` mới có thêm 3 fixture.
6. `createCustomer` — fixture trả về **một hàm**; mỗi lần gọi thì ghi lại company đã tạo vào mảng `created`.
7. Code **sau** `await use(...)` là phần teardown ⇒ tự xoá mọi customer đã tạo, kể cả khi test fail.

> ⚠️ Link "Delete" (hiện khi hover) và hộp confirm là hành vi thường thấy của Perfex CRM; hãy mở DevTools kiểm tra lại DOM trên site trước khi dùng. *Verify the Delete link in DevTools before relying on it.*

```ts
// tests/customers/create-with-cleanup.spec.ts
import { test, expect } from '../../fixtures/crm.fixture';

test('Admin tạo Customer và tự dọn dẹp', async ({ createCustomer, customersList }) => {
  const company = `PW Cleanup ${Date.now()}`;
  const id = await createCustomer({ company, phone: '0909000111' });

  expect(id).toMatch(/^\d+$/);
  await customersList.open();
  await customersList.search(company);
  await expect(customersList.rowByCompany(company)).toContainText('0909000111');
});
```

**Kết quả**: `1 passed`; sau test, fixture xoá customer ⇒ site demo sạch sẽ.

---

### 1.2.3 Test nhiều tài khoản / Testing with multiple accounts

#### Ví dụ 1 (đơn giản) — Mỗi file một vai trò bằng `test.use` / One role per file

```ts
// tests/roles/admin.spec.ts
import { test, expect } from '@playwright/test';
test.use({ storageState: 'playwright/.auth/admin.json' });

test('Admin thấy menu Customers', async ({ page }) => {
  await page.goto('/admin/');
  await expect(page.locator('#side-menu').getByRole('link', { name: 'Customers' })).toBeVisible();
});
```

```ts
// tests/roles/guest.spec.ts
import { test, expect } from '@playwright/test';
test.use({ storageState: { cookies: [], origins: [] } });

test('Guest không vào được Admin', async ({ page }) => {
  await page.goto('/admin/');
  await expect(page).toHaveURL(/\/admin\/authentication/);
});
```

1. Mỗi file chọn một storageState bằng `test.use` ⇒ "đăng nhập" theo vai trò.
2. `#side-menu` — khung menu bên trái của CRM; trong đó tìm link "Customers".
3. File guest dùng state rỗng ⇒ bị chuyển về trang đăng nhập.

**Kết quả**: `2 passed`.

#### Ví dụ 2 (trung bình) — Hai vai trò trong cùng một test / Two roles in one test

```ts
// tests/roles/two-contexts.spec.ts
import { test, expect } from '@playwright/test';

test('Admin thấy trang Customers, Guest thì không', async ({ browser }) => {
  const adminContext = await browser.newContext({ storageState: 'playwright/.auth/admin.json' });
  const guestContext = await browser.newContext({ storageState: { cookies: [], origins: [] } });
  const adminPage = await adminContext.newPage();
  const guestPage = await guestContext.newPage();

  await adminPage.goto('/admin/clients');
  await guestPage.goto('/admin/clients');

  await expect(adminPage.getByRole('link', { name: 'New Customer' })).toBeVisible();
  await expect(guestPage).toHaveURL(/\/admin\/authentication/);

  await adminContext.close();
  await guestContext.close();
});
```

1. Fixture `browser` cho phép tự tạo **nhiều context** — mỗi context như một trình duyệt ẩn danh riêng.
2. `newContext({ storageState })` — context Admin nạp file, context Guest nạp state rỗng.
3. Bên trong một test, `browser.newContext()` kế thừa các tuỳ chọn `use` của project (như `baseURL`) nên `goto('/admin/clients')` vẫn chạy.
4. Hai trang thao tác độc lập, assert khác nhau.
5. Tự `close()` context vì ta tự tạo ra chúng.

**Kết quả**: `1 passed`.

#### Ví dụ 3 (nâng cao) — Book: đăng ký nhiều user duy nhất qua API / Book: register unique users via API

Book Management cho tự đăng ký. Ta viết **setup** tạo 2 user mới mỗi lần chạy, đăng nhập lấy JWT token và lưu ra file.

```ts
// tests/book/book-users.setup.ts
import { test as setup, expect } from '@playwright/test';
import fs from 'node:fs';

const BOOK = 'https://book.anhtester.com';
const BOOK_USERS_FILE = 'playwright/.auth/book-users.json';

type BookUser = { role: string; email: string; password: string; token: string };

setup('đăng ký 2 user Book duy nhất / register unique Book users', async ({ request }) => {
  const users: BookUser[] = [];
  const runId = Date.now();

  for (const role of ['buyer', 'reviewer']) {
    const email = `pw.${role}.${runId}@example.test`;
    const password = `Pw-${runId}`; // >= 6 ký tự / at least 6 chars

    const register = await request.post(`${BOOK}/api/register`, {
      data: { name: `PW ${role} ${runId}`, email, password },
    });
    expect(register.status(), await register.text()).toBe(201);

    const login = await request.post(`${BOOK}/api/login`, { data: { email, password } });
    expect(login.status()).toBe(200);
    const body = await login.json();
    const token: string = body.accessToken;
    expect(token, 'Không thấy token trong response login').toBeTruthy();

    users.push({ role, email, password, token });
  }

  fs.mkdirSync('playwright/.auth', { recursive: true });
  fs.writeFileSync(BOOK_USERS_FILE, JSON.stringify(users, null, 2));
});
```

1. Fixture `request` — gọi API trực tiếp, không cần mở trình duyệt (rất nhanh).
2. `runId = Date.now()` — mỗi lần chạy sinh email **khác** ⇒ không bao giờ trùng "email đã tồn tại".
3. `@example.test` — domain dành riêng cho test, không gửi mail thật.
4. `POST /api/register` với `{ name, email, password }` — mong đợi **201 Created**. Tham số thứ 2 của `expect(value, message)` in body response khi lỗi ⇒ dễ debug. (Xem `/swagger` để biết API có yêu cầu thêm trường nào không.)
5. `POST /api/login` → **200** với body `{ msg, accessToken, exp }` (theo Swagger). Token JWT nằm ở `body.accessToken`; gửi kèm header `Authorization: Bearer <token>`.
6. Ghi danh sách user ra `book-users.json` (thư mục `.auth` đã git-ignore vì chứa token).

Dùng trong test — mỗi user một `APIRequestContext` có header Bearer:

```ts
// tests/book/me.spec.ts
import { test, expect, request as pwRequest } from '@playwright/test';
import fs from 'node:fs';

type BookUser = { role: string; email: string; token: string };
const users: BookUser[] = JSON.parse(fs.readFileSync('playwright/.auth/book-users.json', 'utf-8'));

for (const user of users) {
  test(`GET /api/me trả đúng email cho ${user.role}`, async () => {
    const api = await pwRequest.newContext({
      baseURL: 'https://book.anhtester.com',
      extraHTTPHeaders: { Authorization: `Bearer ${user.token}` },
    });
    const res = await api.get('/api/me');
    expect(res.status()).toBe(200);
    expect(JSON.stringify(await res.json())).toContain(user.email);
    await api.dispose();
  });
}
```

1. Đọc file users **ở cấp module** (lúc Playwright thu thập test) ⇒ file phải tồn tại trước. Vì vậy project chứa test này phải `dependencies: ['book-setup']` (setup chạy xong rồi Playwright mới nạp file spec của project phụ thuộc).
2. `for (const user of users)` — mỗi user sinh một test riêng; tên test có `user.role` ⇒ **không trùng tên**.
3. `pwRequest.newContext({ extraHTTPHeaders })` — tạo client API gắn sẵn `Authorization: Bearer <token>`.
4. `GET /api/me` → 200 và body chứa đúng email của user đó (dùng `JSON.stringify` để không phụ thuộc shape cụ thể).
5. `api.dispose()` — giải phóng tài nguyên.

Cấu hình project cho Book:

```ts
// playwright.config.ts (trích / excerpt)
projects: [
  { name: 'setup', testMatch: /auth\.setup\.ts/ },
  { name: 'book-setup', testMatch: /book-users\.setup\.ts/ },
  {
    name: 'crm',
    testDir: './tests/customers',
    use: { storageState: 'playwright/.auth/admin.json' },
    dependencies: ['setup'],
  },
  { name: 'book', testDir: './tests/book', testIgnore: /\.setup\.ts/, dependencies: ['book-setup'] },
],
```

**Kết quả** (minh hoạ):

```text
  ✓  [book-setup] › book/book-users.setup.ts › đăng ký 2 user Book duy nhất
  ✓  [book] › book/me.spec.ts › GET /api/me trả đúng email cho buyer
  ✓  [book] › book/me.spec.ts › GET /api/me trả đúng email cho reviewer
```

> 💡 Nếu muốn **storageState cho UI** của Book: đăng nhập một lần trên `/sign-in` bằng user vừa đăng ký rồi gọi `page.context().storageState({ path })` — SPA thường giữ token trong localStorage và storageState lưu luôn localStorage. Hãy kiểm tra DOM trang `/sign-in` để chọn locator đúng. *For Book UI, log in once on /sign-in and save storageState; it captures localStorage too.*

---

### 1.2.4 Một phiên dùng chung cho nhiều worker / One session shared by many workers

#### Ví dụ 1 (đơn giản) — Shared state (mặc định của setup project)

Đây chính là cấu hình ở 1.2.1 ví dụ 2: **một** file `admin.json`, **mọi** worker nạp cùng file đó.

```ts
// playwright.config.ts (trích)
workers: 4,
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  { name: 'chromium', use: { storageState: 'playwright/.auth/admin.json' }, dependencies: ['setup'] },
],
```

1. `workers: 4` — tối đa 4 tiến trình chạy test cùng lúc.
2. Cả 4 worker đều mở context từ cùng `admin.json` ⇒ cùng cookie phiên, tức là **cùng một session** trên server.

**Kết quả**: login 1 lần, nhanh nhất. Ổn khi các test không logout / không đổi mật khẩu / không đổi cài đặt của tài khoản.

#### Ví dụ 2 (trung bình) — Thấy rủi ro: một test logout làm hỏng các worker khác

```ts
// ❌ tests/customers/logout.spec.ts — chạy chung với shared state
import { test, expect } from '@playwright/test';

test('Admin logout', async ({ page }) => {
  await page.goto('/admin/authentication/logout'); // huỷ session phía server
  await expect(page).toHaveURL(/authentication/);
});
```

1. Test này dùng **cùng cookie** với mọi worker khác.
2. Khi logout, server **huỷ session** ⇒ cookie trong `admin.json` hết hiệu lực.
3. Các test đang chạy ở worker khác bất ngờ bị chuyển về trang Login ⇒ fail "ngẫu nhiên" (flaky).

✅ **Sửa**: test logout phải **tự đăng nhập phiên riêng** (state rỗng + login UI) để không đụng đến session chung:

```ts
test.use({ storageState: { cookies: [], origins: [] } });
// ...rồi tự login trong test, sau đó logout phiên của chính nó
```

> ⚠️ Đường dẫn logout ở trên chỉ minh hoạ; trên UI hãy dùng menu hồ sơ → "Logout" sau khi kiểm tra DOM.

#### Ví dụ 3 (nâng cao) — Per-worker state theo `parallelIndex` / Per-worker storage state

```ts
// fixtures/per-worker-auth.ts
import { test as base, expect } from '@playwright/test';
import fs from 'node:fs';
import path from 'node:path';

export const test = base.extend<{}, { workerStorageState: string }>({
  // Mọi test dùng state của worker hiện tại / every test uses its worker's state
  storageState: ({ workerStorageState }, use) => use(workerStorageState),

  workerStorageState: [
    async ({ browser }, use) => {
      const id = test.info().parallelIndex;
      const fileName = path.resolve(test.info().project.outputDir, `.auth/admin-${id}.json`);

      if (fs.existsSync(fileName)) {
        await use(fileName);
        return;
      }

      // Context sạch, không kế thừa storageState / clean context
      const page = await browser.newPage({ storageState: undefined });
      await page.goto('https://crm.anhtester.com/admin/authentication');
      await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
      await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
      await page.getByRole('button', { name: 'Login' }).click();
      await expect(page).toHaveTitle(/Dashboard/);
      await page.context().storageState({ path: fileName });
      await page.close();

      await use(fileName);
    },
    { scope: 'worker' },
  ],
});

export { expect } from '@playwright/test';
```

| Dòng / Line | Ý nghĩa / Meaning |
|---|---|
| `base.extend<{}, { workerStorageState: string }>` | Generic thứ 1 = fixture **test-scope** (không thêm), thứ 2 = fixture **worker-scope** |
| `storageState: ({ workerStorageState }, use) => use(workerStorageState)` | Ghi đè fixture có sẵn `storageState`: trả về file của worker |
| `test.info().parallelIndex` | Số khe worker 0..N-1 ⇒ tên file `admin-0.json`, `admin-1.json`… |
| `project.outputDir` | Thư mục `test-results` — bị xoá đầu mỗi lần chạy ⇒ state luôn mới |
| `fs.existsSync(fileName)` | Worker khởi động lại (sau lỗi) thì dùng lại file cũ, không login lại |
| `browser.newPage({ storageState: undefined })` | Trang mới **không** mang state. Trong fixture worker-scope, tuỳ chọn `use` như `baseURL` chưa áp dụng ⇒ ghi URL đầy đủ |
| `{ scope: 'worker' }` | Fixture chạy **1 lần cho mỗi worker**, dùng chung cho mọi test trong worker đó |

Test chỉ cần import `test` từ fixture:

```ts
import { test, expect } from '../../fixtures/per-worker-auth';

test('dùng phiên riêng của worker', async ({ page }) => {
  await page.goto('/admin/clients');
  await expect(page.getByRole('link', { name: 'New Customer' })).toBeVisible();
});
```

**Kết quả với `--workers=3`**: trong `test-results/.auth/` có `admin-0.json`, `admin-1.json`, `admin-2.json` — 3 session độc lập; một worker bị logout không ảnh hưởng worker khác. (Project dùng fixture này **không cần** setup project nữa.)

**Biến thể cho Book (mỗi worker một user riêng)**: trong fixture worker-scope, đăng ký user với email chứa `parallelIndex` + `Date.now()` rồi đăng nhập lấy token ⇒ mỗi worker có **tài khoản riêng** (giỏ hàng, đơn hàng không lẫn nhau). Lời giải đầy đủ ở [bai-tap.md — Bài 4](./bai-tap.md#bài-4--middle-fixture-per-worker-cho-book).

---

## 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Bối cảnh / Scenario**: Team QA có ~150 test CRM. Yêu cầu: đăng nhập Admin một lần, các test Customer dùng POM, tự dọn dữ liệu.

### ❌ Code chưa tốt / Bad

```ts
// ❌ tests/customers/bad.spec.ts
import { test } from '@playwright/test';

test.beforeEach(async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.fill('#email', 'admin@xxx.com');       // ❌ hard-code tài khoản
  await page.fill('#password', 'my-secret-pass');   // ❌ lộ mật khẩu trong code
  await page.click('button[type=submit]');
  await page.waitForTimeout(3000);                  // ❌ chờ cứng
});

test('tạo customer', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/clients/client');
  await page.fill('#company', 'ABC Company');       // ❌ tên cố định, chạy lần 2 bị trùng
  await page.click('text=Save');
  // ❌ không assert, không dọn dẹp
});
```

Vì sao chưa tốt / Why it's bad:

1. Đăng nhập **mỗi test** ⇒ 150 lần login, chậm và nhiều điểm lỗi.
2. Tài khoản hard-code trong code ⇒ rò rỉ bí mật khi push Git.
3. `waitForTimeout(3000)` — máy chậm thì fail, máy nhanh thì phí thời gian.
4. Tên `ABC Company` cố định ⇒ chạy song song/ chạy lại bị trùng dữ liệu.
5. Không assert ⇒ test "xanh" kể cả khi lưu thất bại; không cleanup ⇒ rác trên site dùng chung.

### ✅ Code tốt / Good

```ts
// ✅ tests/customers/good.spec.ts  (project có storageState admin + dependencies ['setup'])
import { test, expect } from '../../fixtures/crm.fixture';

test.describe('Customers — Admin', () => {
  test('tạo customer mới và thấy trong danh sách', async ({ createCustomer, customersList }) => {
    const company = `PW Good ${Date.now()}-${test.info().parallelIndex}`;

    await createCustomer({ company, city: 'Da Nang' });

    await customersList.open();
    await customersList.search(company);
    await expect(customersList.rowByCompany(company)).toHaveCount(1);
  });
});
```

Vì sao tốt / Why it's good:

1. Không còn dòng login nào — storageState + setup project lo việc đó.
2. Tài khoản chỉ nằm trong `.env`.
3. Chỉ dùng web-first assertion (`toHaveURL`, `toHaveCount`) ⇒ tự chờ, không chờ cứng.
4. Tên duy nhất (`Date.now()` + `parallelIndex`).
5. Fixture `createCustomer` tự xoá dữ liệu sau test; logic UI nằm trong POM.

---

## 1.4 Best Practices

### Lỗi người mới hay gặp / Beginner mistakes

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| Lưu state **trước khi** đăng nhập xong: `click(Login)` rồi `storageState()` ngay | Chờ dấu hiệu chắc chắn: `await expect(page).toHaveTitle(/Dashboard/)` rồi mới lưu |
| Quên `dependencies: ['setup']` ⇒ lỗi `ENOENT: no such file ... admin.json` ở lần chạy đầu | Luôn khai báo dependencies cho project dùng state |
| Đặt `storageState` ở **`use` cấp cao nhất** ⇒ chính project `setup` cũng cố nạp file chưa tồn tại | Chỉ đặt `storageState` trong `use` của project test, không đặt cho `setup` |
| Commit `playwright/.auth/*.json` lên Git | Thêm `playwright/.auth/` vào `.gitignore` — file này **chứa cookie phiên** = như mật khẩu |
| Test logout/đổi mật khẩu chạy chung session dùng chung | Cho test đó dùng state rỗng và tự login riêng |
| Dùng `workerIndex` để chọn tài khoản ⇒ chỉ số vượt quá số tài khoản khi worker restart | Dùng `parallelIndex` |

```ts
// ❌ Lưu quá sớm — cookie có thể chưa được set
await page.getByRole('button', { name: 'Login' }).click();
await page.context().storageState({ path: 'playwright/.auth/admin.json' });

// ✅ Chờ đăng nhập xong rồi mới lưu
await page.getByRole('button', { name: 'Login' }).click();
await expect(page).toHaveTitle(/Dashboard/);
await page.context().storageState({ path: 'playwright/.auth/admin.json' });
```

### Senior để ý gì / What seniors watch for

- **Login qua API khi có thể**: nhanh và ổn định hơn UI (Book: `POST /api/login`). Với CRM, dùng UI trong setup — chỉ **một** lần nên chấp nhận được.
- **Hết hạn phiên (session expiry)**: bộ test chạy lâu hơn thời gian sống của session ⇒ cân nhắc per-worker state hoặc đăng nhập lại.
- **Vẫn phải có test riêng cho form Login** (với state rỗng) — storageState chỉ giúp *bỏ qua* login cho các test khác, không thay thế test login.
- **Bảo mật**: file state là bí mật. Trên CI, không upload thư mục `.auth` làm artifact công khai.
- **Tên file theo vai trò** và gom vào hằng số để không gõ sai đường dẫn.

### Tối ưu & dễ bảo trì / Optimization & maintainability

```ts
// utils/auth-paths.ts — một nơi duy nhất cho đường dẫn state
export const STATE = {
  admin: 'playwright/.auth/admin.json',
  bookUsers: 'playwright/.auth/book-users.json',
  guest: { cookies: [], origins: [] },
} as const;
```

1. `as const` — TypeScript hiểu đây là giá trị cố định, gợi ý tự động chính xác.
2. Ở mọi nơi chỉ viết `test.use({ storageState: STATE.admin })` ⇒ đổi đường dẫn một chỗ là xong.

---

# Phần 2 — Data test từ file / Test data from files

## 2.1 Kiến thức nền tảng / Foundations

### 2.1.1 Vì sao tách data test ra file? / Why separate test data into files?

📒 **Ví dụ đời thường**: Công thức nấu ăn (code test) ghi "cho **X** gam đường". Còn "X là bao nhiêu" thì ghi trong **sổ tay** (file data). Muốn nấu món ngọt hơn chỉ cần sửa sổ tay, không phải viết lại công thức.

**Tách data (data separation)** = để **logic test** trong file `.spec.ts`, còn **giá trị đầu vào/ kết quả mong đợi** trong file riêng (JSON, CSV, Excel).
*Data separation keeps test logic in code and inputs/expected results in external files.*

Lợi ích / Benefits:

1. **Thêm case không cần sửa code** — thêm một dòng CSV là có thêm một test.
2. **Người không biết code** (BA, Manual QA) cũng sửa được data trong Excel.
3. **Đổi môi trường** (dev/staging) chỉ cần đổi file data.
4. **Code ngắn, dễ đọc** — không còn mảng dữ liệu dài hàng trăm dòng trong spec.

| Định dạng / Format | Mạnh / Strengths | Yếu / Weaknesses | Hợp với / Good for |
|---|---|---|---|
| **JSON** | Có cấu trúc lồng nhau, kiểu số/boolean/mảng; đọc bằng `JSON.parse` sẵn có | Khó sửa với người không quen code | Dev/QA automation, dữ liệu phức tạp |
| **CSV** | Đơn giản, mở bằng Excel/Notepad, diff Git rõ | Mọi giá trị là **chuỗi**; dấu phẩy trong dữ liệu phải bọc `"..."` | Bảng phẳng, nhiều dòng |
| **Excel (.xlsx)** | Người nghiệp vụ quen dùng; nhiều sheet | File nhị phân → **không diff được** trên Git; cần thư viện; đọc bất đồng bộ | Data do BA/khách hàng cung cấp |

Dễ nhầm / Don't confuse:

- **Data từ file** (cố định, kiểm soát được) ≠ **data ngẫu nhiên** (Faker, Phần 3) — thường **kết hợp**: file cho các case nghiệp vụ, Faker để tạo phần duy nhất.
- **File data** ≠ **file `.env`**: `.env` chứa **cấu hình & bí mật** (URL, mật khẩu) và không commit; file data chứa **dữ liệu nghiệp vụ** (tên công ty, số điện thoại) và được commit lên Git.

---

## 2.2 Cú pháp và cách sử dụng / Syntax & usage

Giả sử file data đặt ở thư mục `data/` ngay gốc dự án và em chạy `npx playwright test` **từ thư mục gốc** (nên `path.resolve('data', ...)` trỏ đúng).
*We assume commands are run from the project root, so `path.resolve('data', ...)` resolves correctly.*

### 2.2.1 Đọc data từ file JSON / Reading data from JSON

`data/customers.json`:

```json
[
  { "caseId": "TC01", "company": "PW JSON Alpha", "phone": "0901000001", "city": "Ha Noi" },
  { "caseId": "TC02", "company": "PW JSON Beta", "phone": "0901000002", "city": "Da Nang" },
  { "caseId": "TC03", "company": "PW JSON Gamma", "phone": "", "city": "Hue" }
]
```

#### Ví dụ 1 (đơn giản) — `fs.readFileSync` + `JSON.parse`

```ts
import fs from 'node:fs';
import path from 'node:path';

const raw = fs.readFileSync(path.resolve('data', 'customers.json'), 'utf-8');
const customers = JSON.parse(raw);
console.log(customers.length, customers[0].company);
```

1. `path.resolve('data', 'customers.json')` — ghép thành đường dẫn tuyệt đối tính từ thư mục đang chạy lệnh.
2. `fs.readFileSync(..., 'utf-8')` — đọc file thành **chuỗi** (đồng bộ — chạy xong mới sang dòng sau).
3. `JSON.parse(raw)` — chuyển chuỗi JSON thành mảng object.

**Kết quả / Output**: `3 PW JSON Alpha`

#### Ví dụ 2 (trung bình) — Có kiểu TypeScript / Typed JSON

```ts
// utils/read-data.ts
import fs from 'node:fs';
import path from 'node:path';

export type CustomerRow = { caseId: string; company: string; phone: string; city: string };

export function readJson<T>(fileName: string): T {
  const fullPath = path.resolve('data', fileName);
  return JSON.parse(fs.readFileSync(fullPath, 'utf-8')) as T;
}

// Dùng / usage
const rows = readJson<CustomerRow[]>('customers.json');
console.log(rows.map((r) => r.caseId).join(', '));
```

1. `type CustomerRow` — mô tả một dòng dữ liệu ⇒ gõ `r.` là IDE gợi ý `company`, `phone`...
2. `readJson<T>` — hàm **generic**: người gọi quyết định kiểu trả về.
3. `as T` — "ép kiểu": TypeScript tin rằng dữ liệu đúng kiểu `T` (nó **không** tự kiểm tra lúc chạy!).

**Output**: `TC01, TC02, TC03`

> Cách khác: `import customers from '../data/customers.json' with { type: 'json' };` — cần bật `resolveJsonModule` trong tsconfig, và với dự án ESM phải có `with { type: 'json' }`. Cách `fs` ở trên đơn giản và chạy được trong mọi cấu hình.
> *Alternatively import JSON directly (needs `resolveJsonModule`, and an import attribute in ESM).*

#### Ví dụ 3 (nâng cao) — Kiểm tra dữ liệu khi đọc / Validate on read

```ts
export function readCustomersJson(fileName = 'customers.json'): CustomerRow[] {
  const data = readJson<unknown>(fileName);
  if (!Array.isArray(data)) throw new Error(`${fileName}: phải là mảng / must be an array`);

  return data.map((item, i) => {
    const row = item as Partial<CustomerRow>;
    if (!row.caseId || !row.company) {
      throw new Error(`${fileName} phần tử ${i}: thiếu caseId hoặc company`);
    }
    return { caseId: row.caseId, company: row.company, phone: row.phone ?? '', city: row.city ?? '' };
  });
}
```

1. Đọc thành `unknown` — buộc ta phải kiểm tra trước khi dùng.
2. `Array.isArray` — file sai định dạng thì báo lỗi rõ ràng ngay lúc thu thập test, thay vì lỗi khó hiểu giữa chừng.
3. Kiểm tra trường bắt buộc, gán mặc định `''` cho trường tuỳ chọn bằng `??`.

**Output khi phần tử thứ 2 (index 1) thiếu company**: `Error: customers.json phần tử 1: thiếu caseId hoặc company` — Playwright báo lỗi ngay, không chạy test nào.

### 2.2.2 Đọc data từ file CSV (csv-parse/sync) / Reading CSV with csv-parse/sync

`data/customers.csv`:

```csv
caseId,company,phone,city
TC11,PW CSV Alpha,0902000001,Ha Noi
TC12,"PW CSV Beta, Ltd",0902000002,Ho Chi Minh
TC13,PW CSV Gamma,,Can Tho
```

> Dòng TC12 có dấu phẩy trong tên nên phải bọc trong `"..."`. *Values containing commas must be quoted.*

#### Ví dụ 1 (đơn giản) — Parse thành mảng object

```ts
import fs from 'node:fs';
import { parse } from 'csv-parse/sync';

const content = fs.readFileSync('data/customers.csv', 'utf-8');
const records = parse(content, { columns: true, skip_empty_lines: true });
console.log(records[1]);
```

1. `import { parse } from 'csv-parse/sync'` — bản **đồng bộ** (sync): trả kết quả ngay, rất hợp để sinh test lúc thu thập.
2. `columns: true` — dùng dòng đầu làm tên cột ⇒ mỗi dòng thành object `{ caseId, company, ... }`.
3. `skip_empty_lines: true` — bỏ dòng trống cuối file.

**Output**: `{ caseId: 'TC12', company: 'PW CSV Beta, Ltd', phone: '0902000002', city: 'Ho Chi Minh' }`

#### Ví dụ 2 (trung bình) — Tuỳ chọn hay dùng & có kiểu

```ts
// utils/read-data.ts (tiếp)
import { parse } from 'csv-parse/sync';

export function readCsv<T extends Record<string, string>>(fileName: string): T[] {
  const content = fs.readFileSync(path.resolve('data', fileName), 'utf-8');
  return parse(content, {
    columns: true,
    skip_empty_lines: true,
    trim: true,
    bom: true,
  }) as T[];
}

const rows = readCsv<CustomerRow>('customers.csv');
console.log(rows.length, JSON.stringify(rows[2].phone));
```

1. `trim: true` — xoá khoảng trắng thừa quanh giá trị (`" Ha Noi "` → `"Ha Noi"`).
2. `bom: true` — bỏ ký tự BOM mà Excel hay chèn vào đầu file UTF-8; nếu không, tên cột đầu tiên thành `"\uFEFFcaseId"` và `row.caseId` = `undefined` (lỗi rất khó thấy!).
3. `T extends Record<string, string>` — nhắc rằng CSV **luôn** cho chuỗi.

**Output**: `3 ""` — ô phone trống của TC13 là chuỗi rỗng.

#### Ví dụ 3 (nâng cao) — Chuyển kiểu & lọc dòng / Cast types and filter rows

`data/customers-flags.csv`:

```csv
caseId,company,active,expectedRows,run
TC21,PW Flag A,true,1,yes
TC22,PW Flag B,false,1,no
```

```ts
type FlagRow = { caseId: string; company: string; active: boolean; expectedRows: number; run: string };

const allRows = parse(fs.readFileSync('data/customers-flags.csv', 'utf-8'), {
  columns: true,
  skip_empty_lines: true,
  bom: true,
  cast: (value, context) => {
    if (context.column === 'active') return value === 'true';
    if (context.column === 'expectedRows') return Number(value);
    return value;
  },
}) as FlagRow[];

const flagRows = allRows.filter((r) => r.run === 'yes');
console.log(flagRows);
```

1. `cast: (value, context) => ...` — hàm chuyển kiểu cho từng ô; `context.column` là tên cột (khi `columns: true`). Dòng tiêu đề không bị cast vì đã được dùng làm tên cột.
2. `'true'` → `true`, `'1'` → `1`.
3. `.filter(r => r.run === 'yes')` — cột `run` cho phép BA bật/tắt case mà không sửa code.

**Output**: `[ { caseId: 'TC21', company: 'PW Flag A', active: true, expectedRows: 1, run: 'yes' } ]`

### 2.2.3 Đọc data từ file Excel (exceljs) / Reading Excel with exceljs

`data/customers.xlsx`, sheet **Customers**:

| caseId | company | phone | city |
|---|---|---|---|
| TC31 | PW XLSX Alpha | 0903000001 | Ha Noi |
| TC32 | PW XLSX Beta | 0903000002 | Hai Phong |

#### Ví dụ 1 (đơn giản) — Đọc từng dòng

```ts
import ExcelJS from 'exceljs';

const workbook = new ExcelJS.Workbook();
await workbook.xlsx.readFile('data/customers.xlsx');
const sheet = workbook.getWorksheet('Customers');

sheet?.eachRow((row, rowNumber) => {
  console.log(rowNumber, row.getCell(1).text, row.getCell(2).text);
});
```

1. `new ExcelJS.Workbook()` — tạo đối tượng "sổ Excel" rỗng.
2. `await workbook.xlsx.readFile(...)` — đọc file; đây là hàm **bất đồng bộ (async)** nên phải `await` (đoạn này đặt trong hàm `async` hoặc module ESM).
3. `getWorksheet('Customers')` — lấy sheet theo tên (có thể `undefined` nếu sai tên ⇒ dùng `?.`).
4. `eachRow((row, rowNumber) => ...)` — duyệt các dòng có dữ liệu; `rowNumber` bắt đầu từ **1**.
5. `row.getCell(1).text` — ô cột 1 dạng **chuỗi hiển thị** (cột cũng đánh số từ 1).

**Output**:

```text
1 caseId company
2 TC31 PW XLSX Alpha
3 TC32 PW XLSX Beta
```

#### Ví dụ 2 (trung bình) — Hàm tiện ích trả về mảng object

```ts
// utils/read-data.ts (tiếp)
import ExcelJS from 'exceljs';

export async function readExcel(fileName: string, sheetName: string): Promise<Record<string, string>[]> {
  const workbook = new ExcelJS.Workbook();
  await workbook.xlsx.readFile(path.resolve('data', fileName));
  const sheet = workbook.getWorksheet(sheetName);
  if (!sheet) throw new Error(`Không thấy sheet "${sheetName}" trong ${fileName}`);

  const headers: string[] = [];
  sheet.getRow(1).eachCell((cell, col) => {
    headers[col] = cell.text.trim();
  });

  const rows: Record<string, string>[] = [];
  sheet.eachRow((row, rowNumber) => {
    if (rowNumber === 1) return; // bỏ dòng tiêu đề / skip header
    const obj: Record<string, string> = {};
    headers.forEach((header, col) => {
      if (header) obj[header] = row.getCell(col).text.trim();
    });
    rows.push(obj);
  });
  return rows;
}
```

1. `async function ... Promise<...>` — vì đọc Excel là bất đồng bộ.
2. Báo lỗi rõ khi sai tên sheet.
3. Đọc dòng 1 làm **tiêu đề**: `headers[col] = ...` (col bắt đầu từ 1, nên `headers[0]` bỏ trống — `forEach` tự bỏ qua ô trống).
4. Duyệt các dòng còn lại, ghép `tiêu đề → giá trị` thành object.
5. Dùng `cell.text` (chuỗi hiển thị) thay vì `cell.value` — vì `value` có thể là số, Date, công thức `{ formula, result }` hay rich text, rất dễ gây bất ngờ.

**Output** của `await readExcel('customers.xlsx', 'Customers')`:

```text
[ { caseId: 'TC31', company: 'PW XLSX Alpha', phone: '0903000001', city: 'Ha Noi' },
  { caseId: 'TC32', company: 'PW XLSX Beta',  phone: '0903000002', city: 'Hai Phong' } ]
```

> ⚠️ Số điện thoại trong Excel nếu nhập dạng **Number** sẽ mất số 0 đầu (`903000001`). Hãy định dạng cột là **Text** trong Excel. *Format phone columns as Text in Excel.*

#### Ví dụ 3 (nâng cao) — Dùng dữ liệu Excel để sinh test / Generating tests from Excel

Vấn đề: Playwright **thu thập (collect) test đồng bộ**, còn exceljs lại **async**. Có 2 cách:

**Cách A — Top-level `await` (dự án ESM: `"type": "module"` trong package.json)**

```ts
// tests/customers/excel-list.spec.ts
import { test, expect } from '@playwright/test';
import { readExcel } from '../../utils/read-data';

const rows = await readExcel('customers.xlsx', 'Customers');

for (const row of rows) {
  test(`[${row.caseId}] Excel row có company hợp lệ`, async () => {
    expect(row.company).toMatch(/^PW XLSX/);
  });
}
```

1. `await` ở cấp cao nhất file — chỉ hợp lệ trong module ESM.
2. Sau khi có `rows`, vòng `for` khai báo test **đồng bộ** như bình thường.

**Cách B — Chuyển Excel → JSON trước khi chạy (mọi loại dự án)**

```ts
// scripts/excel-to-json.ts — chạy trước test, ví dụ trong script "pretest" của package.json
import fs from 'node:fs';
import { readExcel } from '../utils/read-data';

async function main() {
  const rows = await readExcel('customers.xlsx', 'Customers');
  fs.writeFileSync('data/customers.from-excel.json', JSON.stringify(rows, null, 2));
  console.log(`Đã ghi ${rows.length} dòng`);
}
main();
```

Rồi spec chỉ việc `readJson('customers.from-excel.json')` (đồng bộ).

**Kết quả cách A**:

```text
  ✓  [TC31] Excel row có company hợp lệ
  ✓  [TC32] Excel row có company hợp lệ
  2 passed
```

**Kết quả cách B**: console in `Đã ghi 2 dòng`, sau đó test chạy như với JSON.

---

## 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Bối cảnh**: Kiểm tra tạo + tìm kiếm Customer trên CRM với dữ liệu do Manual QA cung cấp trong CSV.

### ❌ Code chưa tốt / Bad

```ts
// ❌
import { test } from '@playwright/test';
import fs from 'node:fs';

test('search customers', async ({ page }) => {
  const lines = fs.readFileSync('data/customers.csv', 'utf-8').split('\n'); // ❌ tự tách CSV
  for (const line of lines) {
    const [caseId, company] = line.split(',');                            // ❌ hỏng với "PW CSV Beta, Ltd"
    await page.goto('/admin/clients');
    await page.fill('input[type=search]', company);                         // ❌ dòng tiêu đề cũng bị chạy
  }
});
```

1. Tự `split(',')` ⇒ sai khi giá trị có dấu phẩy, có `"`, hay xuống dòng `\r\n` trên Windows.
2. Dòng tiêu đề và dòng trống cũng bị xử lý.
3. Tất cả case dồn vào **một test** ⇒ 1 dòng fail là cả test fail, report không biết dòng nào.
4. Không có assert; tìm customer có thể không tồn tại trên site dùng chung.

### ✅ Code tốt / Good

```ts
// ✅ tests/customers/search-from-csv.spec.ts
import { test, expect } from '../../fixtures/crm.fixture';
import { readCsv, type CustomerRow } from '../../utils/read-data';

const rows = readCsv<CustomerRow>('customers.csv');

test.describe('Tìm kiếm Customer theo dữ liệu CSV', () => {
  for (const row of rows) {
    test(`[${row.caseId}] tạo rồi tìm thấy "${row.company}"`, async ({ createCustomer, customersList }) => {
      const company = `${row.company} ${Date.now()}`;
      await createCustomer({ company, phone: row.phone, city: row.city });

      await customersList.open();
      await customersList.search(company);
      await expect(customersList.rowByCompany(company)).toHaveCount(1);
    });
  }
});
```

1. `csv-parse` xử lý đúng dấu phẩy/ngoặc kép/BOM.
2. **Mỗi dòng một test** có `caseId` trong tên ⇒ report chỉ rõ dòng lỗi.
3. Dữ liệu từ file + hậu tố `Date.now()` ⇒ vẫn **duy nhất** trên site dùng chung, và test **tự tạo** dữ liệu nó cần tìm.
4. Fixture tự tạo và tự xoá customer; POM giấu selector.

---

## 2.4 Best Practices

| ❌ Lỗi người mới / Beginner mistake | ✅ Cách sửa / Fix |
|---|---|
| Đường dẫn tương đối `'../data/x.csv'` chạy được ở máy này, lỗi ở máy khác | Gom vào **một** hàm `readCsv/readJson` dùng `path.resolve('data', ...)` (luôn chạy lệnh từ gốc dự án), hoặc dùng `import.meta.dirname` (ESM) / `__dirname` (CommonJS) |
| Quên `bom: true` ⇒ cột đầu `undefined` | Luôn bật `bom: true`, `trim: true` |
| Dùng `cell.value` của Excel ⇒ nhận object công thức / Date | Dùng `cell.text` hoặc chuẩn hoá kiểu rõ ràng |
| Gọi hàm async (exceljs) trong `describe` rồi sinh test trong `.then()` ⇒ **không test nào được đăng ký** | Top-level await (ESM) hoặc chuyển Excel → JSON trước |
| Để mật khẩu trong file data | Bí mật chỉ ở `.env`/secret CI; file data commit lên Git |
| Dữ liệu cố định 100% trên site dùng chung | Thêm hậu tố duy nhất khi tạo (`Date.now()`, Faker) |

```ts
// ❌ async trong describe — test KHÔNG được đăng ký (Playwright đã thu thập xong trước khi .then chạy)
test.describe('excel', () => {
  readExcel('customers.xlsx', 'Customers').then((rows) => {
    for (const r of rows) test(r.caseId, async () => {});
  });
});

// ✅ ESM top-level await
const rows = await readExcel('customers.xlsx', 'Customers');
test.describe('excel', () => {
  for (const r of rows) test(r.caseId, async () => {});
});
```

**Senior để ý / Seniors watch for**:

- **Validate data khi đọc** (như ví dụ 3 của JSON) — lỗi data phải báo ngay, rõ ràng.
- **Đặt khoá ổn định** (`caseId`) và dùng nó trong tên test để truy vết từ report về đúng dòng data.
- **Ưu tiên CSV/JSON** cho data trong repo (diff được, review được); chỉ dùng Excel khi người nghiệp vụ thật sự cần.
- **Một nguồn sự thật**: tất cả hàm đọc file nằm trong `utils/read-data.ts`; spec không gọi `fs` trực tiếp.

---

# Phần 3 — Data-driven test & Faker / Data-driven testing & Faker

## 3.1 Kiến thức nền tảng / Foundations

### 3.1.1 Data-driven test là gì? / What is data-driven testing?

🧪 **Ví dụ đời thường**: Giáo viên chấm 40 bài kiểm tra bằng **cùng một đáp án** (logic test), chỉ có **bài làm** (data) là khác nhau. Không ai viết 40 bộ đáp án.

**Data-driven testing (DDT)** = viết **một** kịch bản test, chạy lặp lại với **nhiều bộ dữ liệu** (đầu vào + kết quả mong đợi). Mỗi bộ dữ liệu sinh ra **một test riêng** trong report.
*Data-driven testing runs the same test logic against many data rows; each row becomes its own test.*

Trong Playwright không có API "parameterize" riêng — ta dùng **vòng lặp JavaScript** (`for...of`, `forEach`) để **khai báo** nhiều `test(...)` lúc thu thập test.
*Playwright has no special parameterize API; you declare tests in a plain JS loop at collection time.*

| Khái niệm / Concept | Ý nghĩa / Meaning | Khác DDT ở đâu / Difference |
|---|---|---|
| **Data-driven test** | 1 logic × N bộ data ⇒ N test | — |
| Vòng lặp **bên trong** 1 test | 1 test duyệt N bộ data | Chỉ 1 kết quả pass/fail; fail ở bộ đầu thì bộ sau không chạy |
| **Keyword-driven** | Data mô tả cả **hành động** (click, fill...) | Phức tạp hơn, ít dùng với Playwright |
| **Random data (Faker)** | Sinh giá trị mới mỗi lần chạy | Không cố định; DDT thường dùng data **có chủ đích** (biên, lỗi) |

### 3.1.2 Faker là gì? / What is Faker?

**Faker** (`@faker-js/faker`) là thư viện sinh **dữ liệu giả nhưng trông như thật**: tên người, công ty, email, số điện thoại, địa chỉ...
*Faker generates realistic fake data: names, companies, emails, phones, addresses…*

Vì sao cần trong Automation / Why in automation:

1. **Duy nhất (unique)**: site demo dùng chung, chạy song song ⇒ cần tên công ty không trùng.
2. **Đỡ phải nghĩ data**: không cần tự bịa 100 tên công ty.
3. **Đa dạng**: data khác nhau mỗi lần chạy có thể phát hiện bug mà data cố định bỏ sót.
4. **Tái lập được (reproducible)** khi dùng **seed**: cùng seed ⇒ cùng chuỗi giá trị ⇒ dễ chạy lại đúng case bị lỗi.

| | Data từ file / File data | Faker |
|---|---|---|
| Kiểm soát giá trị | Hoàn toàn | Ngẫu nhiên (trừ khi seed) |
| Dùng cho | Case nghiệp vụ, giá trị biên, case lỗi | Trường "không quan trọng" nhưng phải hợp lệ & duy nhất |
| Kết hợp | ✅ File quyết định *loại case*; Faker điền phần còn lại | |

---

## 3.2 Cú pháp và cách sử dụng / Syntax & usage

### 3.2.1 Sinh test bằng vòng lặp / Generating tests with a loop

#### Ví dụ 1 (đơn giản) — `for...of` với mảng trong code

```ts
import { test, expect } from '@playwright/test';

const cases = [
  { input: 'PW Alpha', expected: 8 },
  { input: 'PW Beta', expected: 7 },
];

for (const c of cases) {
  test(`độ dài của "${c.input}" là ${c.expected}`, async () => {
    expect(c.input.length).toBe(c.expected);
  });
}
```

1. `cases` — mảng dữ liệu; mỗi phần tử là một bộ (input + expected).
2. `for (const c of cases)` — chạy **lúc thu thập test**, gọi `test(...)` 2 lần ⇒ đăng ký 2 test.
3. Tên test dùng template string chứa data ⇒ **mỗi tên khác nhau**.

**Output**:

```text
  ✓  độ dài của "PW Alpha" là 8
  ✓  độ dài của "PW Beta" là 7
  2 passed
```

#### Ví dụ 2 (trung bình) — Mỗi bộ data một `describe` với nhiều test

```ts
import { test, expect } from '@playwright/test';
import { readCsv, type CustomerRow } from '../utils/read-data';

const rows = readCsv<CustomerRow>('customers.csv');

rows.forEach((row) => {
  test.describe(`Customer ${row.caseId}`, () => {
    test('company không rỗng', async () => {
      expect(row.company.trim()).not.toBe('');
    });
    test('phone chỉ gồm chữ số (nếu có)', async () => {
      expect(row.phone).toMatch(/^\d*$/);
    });
  });
});
```

1. `rows.forEach((row) => ...)` — **đồng bộ**, không có `async` ⇒ dùng `forEach` để khai báo test là **hoàn toàn được**.
2. `test.describe(\`Customer ${row.caseId}\`)` — nhóm test theo từng dòng; tên test bên trong có thể giống nhau vì **tên đầy đủ** gồm cả tên describe.
3. Hai test kiểm tra hai quy tắc khác nhau của cùng một dòng.

**Output** (với 3 dòng CSV): `6 passed` — ví dụ `Customer TC12 › company không rỗng`.

#### Ví dụ 3 (nâng cao) — Data điều khiển cả tag, skip và annotation

```ts
import { test, expect } from '@playwright/test';

type LoginCase = { id: string; email: string; password: string; expected: 'ok' | 'error'; tag: string; skip?: string };

const loginCases: LoginCase[] = [
  { id: 'L01', email: process.env.CRM_USER ?? '', password: process.env.CRM_PASSWORD ?? '', expected: 'ok', tag: '@smoke' },
  { id: 'L02', email: 'wrong@example.test', password: 'wrong-pass', expected: 'error', tag: '@regression' },
  { id: 'L03', email: '', password: '', expected: 'error', tag: '@regression', skip: 'Chờ xác nhận thông báo lỗi' },
];

test.describe('CRM login data-driven', () => {
  test.use({ storageState: { cookies: [], origins: [] } });

  for (const c of loginCases) {
    test(`[${c.id}] login → ${c.expected}`, { tag: c.tag }, async ({ page }) => {
      test.skip(!!c.skip, c.skip);
      test.info().annotations.push({ type: 'data', description: `email=${c.email ? 'set' : 'empty'}` });

      await page.goto('/admin/authentication');
      await page.getByLabel('Email Address').fill(c.email);
      await page.getByLabel('Password').fill(c.password);
      await page.getByRole('button', { name: 'Login' }).click();

      if (c.expected === 'ok') {
        await expect(page).toHaveTitle(/Dashboard/);
      } else {
        await expect(page).toHaveURL(/\/admin\/authentication/);
      }
    });
  }
});
```

1. `test.use({ storageState: { cookies: [], origins: [] } })` — test login phải bắt đầu **chưa đăng nhập**.
2. `test(title, { tag: c.tag }, fn)` — tag lấy từ data ⇒ chạy `npx playwright test --grep @smoke` chỉ chạy L01.
3. `test.skip(!!c.skip, c.skip)` — dòng nào có cột `skip` thì bỏ qua, kèm lý do.
4. `annotations.push(...)` — ghi chú hiện trong HTML report (không in mật khẩu!).
5. `if/else` theo `expected` — một logic phục vụ cả case đúng và case sai.

**Output**: `2 passed, 1 skipped`.

### 3.2.2 Ba lỗi hay gặp khi lặp test / Three common mistakes when looping tests

#### Lỗi 1 — Trùng tên test / Duplicate test titles

```ts
// ❌
const companies = ['PW A', 'PW B', 'PW A'];
for (const name of companies) {
  test('tạo customer', async ({ page }) => { /* ... */ });
}
```

**Output** — Playwright từ chối chạy cả file:

```text
Error: duplicate test title "tạo customer", first declared in customers.spec.ts:3
```

Vì sao / Why: Playwright định danh test bằng **file + tên đầy đủ**; trùng tên thì report, retry, `--grep` đều không phân biệt được.

```ts
// ✅ Đưa khoá duy nhất vào tên (index hoặc caseId)
companies.forEach((name, i) => {
  test(`[#${i + 1}] tạo customer "${name}"`, async ({ page }) => { /* ... */ });
});
```

> Nếu chính **dữ liệu** bị trùng (2 dòng `PW A`), hãy dùng `caseId` duy nhất cho mỗi dòng và kiểm tra trùng khi đọc file.

#### Lỗi 2 — `async` trong `forEach` & data dùng chung bị sửa / async forEach & shared mutable data

**2a. `forEach(async ...)` bên trong một test**: `forEach` **không chờ** Promise ⇒ test kết thúc trước khi vòng lặp chạy xong.

```ts
// ❌
test('tạo nhiều customer', async ({ page }) => {
  ['PW A', 'PW B'].forEach(async (name) => {
    await page.goto('/admin/clients/client');      // chạy "lơ lửng", không ai chờ
    await page.getByLabel('Company').fill(name);
  });
}); // test PASS ngay lập tức, rồi lỗi kiểu "Target page, context or browser has been closed"
```

```ts
// ✅ Dùng for...of (chạy tuần tự, có chờ) — hoặc tốt hơn: mỗi data một test riêng
test('tạo nhiều customer', async ({ page }) => {
  for (const name of ['PW A', 'PW B']) {
    await page.goto('/admin/clients/client');
    await page.getByLabel('Company').fill(`${name} ${Date.now()}`);
    await page.getByRole('button', { name: 'Save', exact: true }).click();
    await expect(page).toHaveURL(/\/client\/\d+/);
  }
});
```

> Lưu ý: `forEach` **không async** để **khai báo test** (như 3.2.1 ví dụ 2) thì hoàn toàn OK. Lỗi chỉ xảy ra khi callback là `async` và có `await` bên trong.

**2b. Data dùng chung bị sửa (shared mutable data)**:

```ts
// ❌ Object dùng chung giữa các test — test 1 sửa thì test 2 nhận giá trị đã bị sửa
const baseCustomer = { company: 'PW Base', city: 'Ha Noi' };

test('test 1', async () => {
  baseCustomer.company += ' - edited'; // ❌ làm "bẩn" data cho test khác
});
test('test 2', async () => {
  expect(baseCustomer.company).toBe('PW Base'); // fail nếu chạy sau test 1 trong cùng worker
});
```

```ts
// ✅ Mỗi test tạo bản sao / dùng hàm factory trả object mới
const makeCustomer = () => ({ company: 'PW Base', city: 'Ha Noi' });

test('test 1', async () => {
  const c = { ...makeCustomer(), company: 'PW Base - edited' };
  expect(c.company).toContain('edited');
});
test('test 2', async () => {
  expect(makeCustomer().company).toBe('PW Base');
});
```

Vì sao khó thấy: kết quả **phụ thuộc thứ tự chạy & cách chia worker** — chạy một mình thì pass, chạy cả bộ thì fail.

#### Lỗi 3 — Data không duy nhất giữa các worker / Non-unique data across workers

```ts
// ❌ Mọi worker, mọi lần chạy đều tạo cùng tên
test('tạo customer', async ({ createCustomer, customersList }) => {
  await createCustomer({ company: 'PW Fixed Name' });
  await customersList.open();
  await customersList.search('PW Fixed Name'); // ❌ toHaveCount(1) fail: thấy 2-3 dòng do worker khác/lần chạy trước
});
```

```ts
// ✅ Hậu tố duy nhất: thời gian + worker + chuỗi ngẫu nhiên
import { faker } from '@faker-js/faker';

const uniqueName = (prefix: string) =>
  `${prefix} ${Date.now()}-${test.info().parallelIndex}-${faker.string.alphanumeric(4)}`;

test('tạo customer', async ({ createCustomer, customersList }) => {
  const company = uniqueName('PW');
  await createCustomer({ company });
  await customersList.open();
  await customersList.search(company);
});
```

1. `Date.now()` — mili-giây; nhưng 2 worker có thể cùng mili-giây ⇒ thêm `parallelIndex`.
2. `faker.string.alphanumeric(4)` — thêm 4 ký tự ngẫu nhiên phòng khi hai lần chạy (2 máy CI) trùng thời điểm.

**Tóm tắt 3 lỗi / Summary**

| Lỗi / Mistake | Triệu chứng / Symptom | Cách sửa / Fix |
|---|---|---|
| Trùng tên test | `Error: duplicate test title` | Đưa `caseId`/index vào tên |
| `async` trong `forEach` / data dùng chung bị sửa | Test pass "giả", lỗi page closed; fail tuỳ thứ tự chạy | `for...of`; mỗi test tạo object mới |
| Data trùng giữa worker | Tìm thấy nhiều dòng, lỗi "đã tồn tại", flaky | `Date.now()` + `parallelIndex` + Faker |

### 3.2.3 Tạo data ngẫu nhiên với Faker / Random data with Faker

#### Ví dụ 1 (đơn giản) — Gọi các hàm cơ bản

```ts
import { faker } from '@faker-js/faker';

console.log(faker.company.name());
console.log(faker.person.fullName());
console.log(faker.internet.email({ provider: 'example.test' }));
console.log(faker.string.numeric(10));
console.log(faker.location.city());
```

1. `faker.company.name()` — tên công ty.
2. `faker.person.fullName()` — họ tên người.
3. `faker.internet.email({ provider: 'example.test' })` — email với domain test an toàn.
4. `faker.string.numeric(10)` — chuỗi 10 chữ số (hợp làm số điện thoại/VAT, không có ký tự lạ).
5. `faker.location.city()` — tên thành phố.

**Output** (ví dụ, mỗi lần chạy mỗi khác):

```text
Kuhn - Reilly
Maria Schmidt
Jarod.Hane@example.test
4820193746
East Lorenzo
```

> Muốn dữ liệu tiếng Việt: `import { fakerVI as faker } from '@faker-js/faker';` *Use `fakerVI` for Vietnamese locale data.*

#### Ví dụ 2 (trung bình) — Factory có `overrides` / Data factory with overrides

```ts
// utils/customer-factory.ts
import { faker } from '@faker-js/faker';
import type { CustomerData } from '../pages/customer-form.page';

export function buildCustomer(overrides: Partial<CustomerData> = {}): CustomerData {
  return {
    company: `PW ${faker.company.name()} ${Date.now()}`,
    vat: faker.string.alphanumeric({ length: 10, casing: 'upper' }),
    phone: faker.string.numeric(10),
    website: faker.internet.url(),
    city: faker.location.city(),
    zip: faker.location.zipCode('#####'),
    ...overrides,
  };
}

console.log(buildCustomer({ city: 'Ha Noi' }));
```

1. `Partial<CustomerData>` — cho phép truyền **một phần** trường để ghi đè.
2. Tiền tố `PW` + `Date.now()` — dễ nhận ra data do automation tạo, và duy nhất.
3. `faker.string.alphanumeric({ length: 10, casing: 'upper' })` — VAT 10 ký tự in hoa.
4. `faker.location.zipCode('#####')` — `#` được thay bằng chữ số ⇒ 5 số.
5. `...overrides` — đặt **cuối** để giá trị truyền vào thắng giá trị ngẫu nhiên.

**Output** (ví dụ): `{ company: 'PW Kuhn - Reilly 1795000000000', vat: 'K3J9Q0ZL1M', phone: '4820193746', website: 'https://...', city: 'Ha Noi', zip: '50321' }`

#### Ví dụ 3 (nâng cao) — Seed để tái lập lỗi / Seeding for reproducibility

```ts
import { test } from '@playwright/test';
import { faker } from '@faker-js/faker';
import { buildCustomer } from '../utils/customer-factory';

test.beforeEach(async ({}, testInfo) => {
  const seed = Number(process.env.FAKER_SEED ?? Date.now() % 1_000_000) + testInfo.parallelIndex;
  faker.seed(seed);
  testInfo.annotations.push({ type: 'faker-seed', description: String(seed) });
});

test('tạo customer với data có seed', async ({}, testInfo) => {
  const c = buildCustomer();
  console.log(testInfo.title, c.company);
});
```

1. `faker.seed(n)` — đặt "hạt giống": cùng `n` ⇒ chuỗi giá trị Faker **giống hệt** nhau (trong cùng phiên bản Faker).
2. `process.env.FAKER_SEED ?? Date.now() % 1_000_000` — mặc định ngẫu nhiên; khi cần chạy lại case lỗi thì đặt `FAKER_SEED`.
3. `+ testInfo.parallelIndex` — nếu mọi worker dùng **cùng seed**, chúng sinh **cùng dữ liệu** ⇒ trùng! Cộng thêm chỉ số worker để mỗi worker khác nhau.
4. `annotations.push` — seed hiện trong HTML report ⇒ thấy test fail là biết seed nào.

> ⚠️ Seed chỉ cố định phần **Faker**; `Date.now()` trong `buildCustomer` vẫn khác mỗi lần. Đó là chủ ý: phần "loại dữ liệu" tái lập được, phần "duy nhất" vẫn duy nhất.

**Output**: report có annotation `faker-seed: 482193`; chạy lại `$env:FAKER_SEED=482193; npx playwright test --workers=1` (PowerShell) sẽ sinh lại cùng tên công ty (khác phần timestamp).

---

## 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

### 3.3.1 Data-driven với CSV cho Customer / Data-driven Customer tests from CSV

`data/customer-cases.csv` — mỗi dòng là một **case nghiệp vụ**, Faker điền phần còn trống:

```csv
caseId,description,company,phone,city,expected
CUS-01,Chỉ có Company,PW Min,,,created
CUS-02,Đầy đủ thông tin,PW Full,0901234567,Ha Noi,created
CUS-03,Tên có dấu tiếng Việt,PW Công Ty Ánh Dương,,Hue,created
CUS-04,Thiếu Company (bắt buộc),,0909999999,Da Nang,required
```

```ts
// tests/customers/customer-ddt-csv.spec.ts
import { test, expect } from '../../fixtures/crm.fixture';
import { readCsv } from '../../utils/read-data';
import { buildCustomer } from '../../utils/customer-factory';

type CustomerCase = {
  caseId: string;
  description: string;
  company: string;
  phone: string;
  city: string;
  expected: 'created' | 'required';
};

const cases = readCsv<CustomerCase>('customer-cases.csv');

test.describe('Customer — data-driven (CSV)', () => {
  for (const c of cases) {
    test(`[${c.caseId}] ${c.description}`, async ({ page, customerForm, createCustomer }) => {
      if (c.expected === 'created') {
        const data = buildCustomer({
          company: `${c.company} ${Date.now()}-${test.info().parallelIndex}`,
          ...(c.phone && { phone: c.phone }),
          ...(c.city && { city: c.city }),
        });
        const id = await createCustomer(data);
        expect(id).toMatch(/^\d+$/);
        await expect(page.getByLabel('Company')).toHaveValue(data.company);
      } else {
        await customerForm.open();
        await customerForm.phone.fill(c.phone);
        await customerForm.saveButton.click();
        await expect(page).not.toHaveURL(/\/client\/\d+/);
        await expect(page).toHaveURL(/\/admin\/clients\/client\/?$/);
      }
    });
  }
});
```

Giải thích / Line by line:

1. `readCsv<CustomerCase>` — đọc file đồng bộ ở cấp module ⇒ đủ thời gian sinh test.
2. Tên test `[CUS-0x] mô tả` — duy nhất và dễ đọc trong report.
3. Nhánh `created`: dùng **factory Faker** cho các trường trống; `...(c.phone && { phone: c.phone })` chỉ ghi đè khi CSV có giá trị (spread `''`/`false` không thêm gì).
4. Tên company = data CSV + timestamp + `parallelIndex` ⇒ không trùng giữa worker/ lần chạy.
5. `createCustomer` (fixture) lưu và **tự xoá** sau test; sau khi lưu, trang hồ sơ customer hiển thị lại ô Company với đúng giá trị.
6. Nhánh `required`: không điền Company, bấm Save ⇒ form **không** được lưu: URL vẫn là `/admin/clients/client` (không có id).

**Output**:

```text
  ✓  [CUS-01] Chỉ có Company
  ✓  [CUS-02] Đầy đủ thông tin
  ✓  [CUS-03] Tên có dấu tiếng Việt
  ✓  [CUS-04] Thiếu Company (bắt buộc)
  4 passed
```

> 💡 Có thể assert thêm thông báo lỗi validation dưới ô Company (Perfex dùng jQuery Validate, thường là "This field is required.") — hãy kiểm tra DOM thực tế trước khi assert text.

### 3.3.2 Data-driven với Excel cho Customer / Data-driven Customer tests from Excel

Sheet **CustomerCases** trong `data/customers.xlsx` có cùng các cột như CSV ở trên.

```ts
// tests/customers/customer-ddt-excel.spec.ts   (dự án ESM — dùng top-level await)
import { test, expect } from '../../fixtures/crm.fixture';
import { readExcel } from '../../utils/read-data';
import { buildCustomer } from '../../utils/customer-factory';

const rows = await readExcel('customers.xlsx', 'CustomerCases');
const createdCases = rows.filter((r) => r.expected === 'created');

test.describe('Customer — data-driven (Excel)', () => {
  for (const row of createdCases) {
    test(`[${row.caseId}] ${row.description}`, async ({ createCustomer, customersList }) => {
      const data = buildCustomer({
        company: `${row.company} ${Date.now()}-${test.info().parallelIndex}`,
        ...(row.phone && { phone: row.phone }),
        ...(row.city && { city: row.city }),
      });

      await createCustomer(data);
      await customersList.open();
      await customersList.search(data.company);
      await expect(customersList.rowByCompany(data.company)).toHaveCount(1);
    });
  }
});
```

1. `await readExcel(...)` cấp module — hợp lệ với ESM (nếu dự án CommonJS: dùng "Cách B" ở 2.2.3 — chuyển sang JSON trước).
2. `filter(expected === 'created')` — file Excel có thể chứa cả case lỗi; spec này chỉ lấy case tạo thành công.
3. Phần còn lại giống CSV ⇒ **cùng logic, khác nguồn data** — đây là sức mạnh của việc gom hàm đọc file vào `utils/read-data.ts`.
4. Sau khi tạo, vào danh sách tìm theo tên và kiểm tra **đúng 1 dòng**.

**Output** (3 dòng `created`): `3 passed`.

### ❌ Code chưa tốt / Bad vs ✅ Code tốt / Good

```ts
// ❌ Một test chạy hết data, tên cố định, không dọn dẹp
test('customers from excel', async ({ page }) => {
  const rows = await readExcel('customers.xlsx', 'CustomerCases');
  rows.forEach(async (r) => {                                    // ❌ async forEach
    await page.goto('/admin/clients/client');
    await page.locator('#company').fill(r.company);              // ❌ tên trùng mỗi lần chạy
    await page.locator('button:has-text("Save")').click();
  });
});
```

Vì sao chưa tốt: (1) `forEach(async)` không được chờ; (2) 1 test cho mọi dòng ⇒ report mù; (3) dữ liệu trùng & không cleanup; (4) không assert; (5) selector CSS rải rác thay vì POM.

✅ Bản tốt chính là hai spec ở 3.3.1/3.3.2: **1 dòng = 1 test**, tên có `caseId`, POM + fixture dọn dẹp, data duy nhất.

---

## 3.4 Best Practices

### Lỗi người mới / Beginner mistakes

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| Gọi `faker.seed(123)` ở cấp module cho mọi worker | Seed + `parallelIndex`, hoặc luôn thêm hậu tố duy nhất |
| Dùng `faker.phone.number()` cho ô chỉ nhận số ⇒ có `(`, `-`, `x123` | Dùng `faker.string.numeric(10)` hoặc định dạng có kiểm soát |
| Data ngẫu nhiên cho **case biên** (độ dài max, ký tự đặc biệt) | Case biên phải **cố định** trong file data; Faker chỉ cho phần "không quan trọng" |
| Không log seed ⇒ không tái lập được bug | Ghi seed vào annotation/console |
| Sinh 1000 dòng data-driven chạy UI | Data-driven UI vài chục case quan trọng; phần còn lại kiểm tra ở tầng API/unit |

### Senior để ý / Seniors watch for

- **Mỗi dòng data = một test độc lập**, có thể chạy riêng: `npx playwright test -g "CUS-03"`.
- **Factory + overrides** là mẫu chuẩn: test chỉ ghi những gì **quan trọng** với case đó, phần còn lại để factory lo ⇒ test ngắn, rõ ý đồ.
- **Không để data quyết định quá nhiều logic** (quá nhiều `if/else` theo cột) — nếu nhánh khác nhau nhiều, tách thành 2 spec.
- **Giữ data đọc được bởi con người**: cột `description` giúp report tự giải thích.

---

# Phần 4 — Chạy song song / Parallel execution

## 4.1 Kiến thức nền tảng / Foundations

### 4.1.1 Chạy song song là gì, worker là gì? / What is parallelism, what is a worker?

🏪 **Ví dụ đời thường**: Siêu thị có 1 quầy thu ngân ⇒ 100 khách xếp một hàng dài. Mở 4 quầy ⇒ nhanh gần gấp 4. Mỗi **quầy** là một **worker**; mỗi **khách** là một **test**. Hai quầy **không dùng chung** máy tính tiền (cô lập), nhưng dùng chung **kho hàng** (server/database) — nếu hai quầy cùng bán món cuối cùng thì… tranh chấp!

- **Chạy song song (parallel execution)**: nhiều test chạy **cùng lúc** để rút ngắn tổng thời gian.
  *Running multiple tests at the same time to cut total run time.*
- **Worker**: một **tiến trình hệ điều hành (OS process)** độc lập do Playwright Test tạo ra; mỗi worker tự khởi động trình duyệt riêng và chạy lần lượt các test được giao.
  *A worker is an independent OS process with its own browser, running the tests assigned to it.*

Đặc điểm quan trọng / Key facts:

1. Các worker **không chia sẻ bộ nhớ**: biến toàn cục ở worker 1 **không** nhìn thấy ở worker 2.
2. Mỗi **test** luôn có **browser context mới** (cookie, localStorage riêng) — kể cả khi chạy trong cùng worker.
3. Nếu một test **fail**, worker đó bị huỷ và Playwright tạo worker **mới** (`workerIndex` mới, `parallelIndex` giữ nguyên).
4. Mặc định: **các file** chạy song song với nhau; **các test trong cùng file** chạy **tuần tự** trong một worker.
5. Mặc định số worker = **một nửa số nhân CPU** (logical cores).

```text
                 ┌──────────── Worker 0 (parallelIndex 0) ───────────┐
npx playwright → │ a.spec.ts: test1 → test2 → test3                    │
     test        └────────────────────────────────────────────────────┘
                 ┌──────────── Worker 1 (parallelIndex 1) ───────────┐
                 │ b.spec.ts: test1 → test2 │ c.spec.ts: test1        │
                 └────────────────────────────────────────────────────┘
```

| Khái niệm / Concept | Ý nghĩa / Meaning | Dễ nhầm với / Often confused with |
|---|---|---|
| Worker | Tiến trình chạy test | Browser context (bên trong worker, mỗi test 1 cái) |
| `workers` | Số worker **tối đa** chạy cùng lúc | Số test |
| `fullyParallel` | Cho phép **test trong cùng file** chạy trên nhiều worker | `workers` (chỉ là số lượng) |
| `parallelIndex` | Khe 0..workers-1, ổn định | `workerIndex` (tăng khi restart) |
| Sharding (`--shard=1/3`) | Chia bộ test cho **nhiều máy** CI | Worker (song song trong **một** máy) |

---

## 4.2 Cú pháp và cách sử dụng / Syntax & usage

### 4.2.1 Cấu hình workers và fullyParallel / Configuring workers and fullyParallel

#### Ví dụ 1 (đơn giản) — Quan sát worker qua CLI

```ts
// tests/parallel/who-am-i.spec.ts
import { test } from '@playwright/test';

for (let i = 1; i <= 4; i++) {
  test(`test ${i}`, async ({}, testInfo) => {
    console.log(`test ${i} → workerIndex=${testInfo.workerIndex}, parallelIndex=${testInfo.parallelIndex}`);
  });
}
```

```powershell
npx playwright test tests/parallel/who-am-i.spec.ts --workers=1
npx playwright test tests/parallel/who-am-i.spec.ts --workers=4 --fully-parallel
```

1. `testInfo.workerIndex` / `parallelIndex` — cho biết test đang chạy ở worker nào.
2. `--workers=1` — ép chạy **tuần tự** (hay dùng khi debug).
3. `--workers=4 --fully-parallel` — 4 worker, chia cả các test trong cùng file.

**Output** (minh hoạ):

```text
# --workers=1
Running 4 tests using 1 worker
test 1 → workerIndex=0, parallelIndex=0
test 2 → workerIndex=0, parallelIndex=0
...
# --workers=4 --fully-parallel
Running 4 tests using 4 workers
test 2 → workerIndex=1, parallelIndex=1
test 1 → workerIndex=0, parallelIndex=0
test 4 → workerIndex=3, parallelIndex=3
test 3 → workerIndex=2, parallelIndex=2
```

> Không có `--fully-parallel`, 4 test này nằm trong **một file** nên vẫn chạy tuần tự ở 1 worker dù `--workers=4`.

#### Ví dụ 2 (trung bình) — Cấu hình trong `playwright.config.ts`

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  fullyParallel: true,
  workers: process.env.CI ? 2 : '50%',
  retries: process.env.CI ? 2 : 0,
  forbidOnly: !!process.env.CI,
});
```

| Dòng / Line | Ý nghĩa / Meaning |
|---|---|
| `fullyParallel: true` | Mọi test (kể cả cùng file) có thể chạy song song |
| `workers: process.env.CI ? 2 : '50%'` | Trên CI (máy yếu, ổn định) dùng 2; local dùng 50% số nhân CPU (có thể ghi số hoặc chuỗi phần trăm) |
| `retries` | CI chạy lại tối đa 2 lần khi fail (thường kèm trace) |
| `forbidOnly` | CI báo lỗi nếu ai quên `test.only` |

**Kết quả**: máy 8 nhân chạy local ⇒ `Running N tests using 4 workers`.

#### Ví dụ 3 (nâng cao) — Khác nhau theo project & theo file

```ts
// playwright.config.ts (trích)
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  { name: 'crm-read', testMatch: /.*\.read\.spec\.ts/, fullyParallel: true, dependencies: ['setup'] },
  { name: 'crm-write', testMatch: /.*\.write\.spec\.ts/, fullyParallel: false, dependencies: ['setup'] },
],
```

```ts
// tests/customers/list.read.spec.ts
import { test } from '@playwright/test';
test.describe.configure({ mode: 'parallel' }); // bật song song cho riêng file này
```

1. `fullyParallel` đặt được **theo project**: test chỉ đọc (read) cho song song hết; test ghi (write) giữ tuần tự trong file.
2. `test.describe.configure({ mode: 'parallel' })` ở cấp file ⇒ chỉ file này chạy song song từng test, dù config chung không bật `fullyParallel`.

**Kết quả**: thời gian chạy nhóm `crm-read` giảm mạnh; nhóm `crm-write` ổn định hơn.

> 💡 Muốn giới hạn số worker **cho một project** (ví dụ API rate-limit), các bản Playwright gần đây có tuỳ chọn `workers` ở cấp project. Hãy kiểm tra tài liệu của đúng phiên bản em đang dùng.

### 4.2.2 Chế độ chạy của describe: serial và parallel / describe modes: serial and parallel

| Chế độ / Mode | Cú pháp / Syntax | Hành vi / Behavior |
|---|---|---|
| `default` | `test.describe.configure({ mode: 'default' })` | Test trong nhóm chạy tuần tự trong 1 worker; test fail **không** làm bỏ qua test sau; retry chỉ test fail. Dùng để "tắt" `fullyParallel` cho một nhóm. |
| `parallel` | `test.describe.configure({ mode: 'parallel' })` | Mỗi test trong nhóm có thể chạy ở worker khác nhau |
| `serial` | `test.describe.configure({ mode: 'serial' })` | Chạy tuần tự **và phụ thuộc nhau**: 1 test fail ⇒ các test sau bị **skip**; khi retry, **cả nhóm** chạy lại từ đầu |

*`serial` makes tests in a group dependent: one failure skips the rest and retries rerun the whole group. Playwright discourages it — prefer independent tests.*

#### Ví dụ 1 (đơn giản) — parallel

```ts
import { test, expect } from '@playwright/test';

test.describe('Trang danh sách - chỉ đọc', () => {
  test.describe.configure({ mode: 'parallel' });

  test('menu Customers hiện', async ({ page }) => {
    await page.goto('/admin/');
    await expect(page.locator('#side-menu').getByRole('link', { name: 'Customers' })).toBeVisible();
  });

  test('trang Customers có nút New Customer', async ({ page }) => {
    await page.goto('/admin/clients');
    await expect(page.getByRole('link', { name: 'New Customer' })).toBeVisible();
  });
});
```

1. `configure({ mode: 'parallel' })` gọi **bên trong** describe ⇒ chỉ áp dụng cho nhóm này.
2. Hai test chỉ đọc, không phụ thuộc nhau ⇒ an toàn để song song.

**Output**: `Running 2 tests using 2 workers` — `2 passed`.

#### Ví dụ 2 (trung bình) — serial và hậu quả khi fail

```ts
import { test, expect } from '@playwright/test';

test.describe('Luồng tuần tự (minh hoạ)', () => {
  test.describe.configure({ mode: 'serial' });

  test('bước 1', async () => { expect(1).toBe(1); });
  test('bước 2', async () => { expect(1).toBe(2); }); // cố tình fail
  test('bước 3', async () => { expect(true).toBe(true); });
});
```

1. `mode: 'serial'` — chạy 1 → 2 → 3 trong cùng worker.
2. Bước 2 fail ⇒ bước 3 **không chạy** (đánh dấu skipped / did not run).

**Output**:

```text
  ✓  bước 1
  ✘  bước 2
  -  bước 3
  1 failed, 1 passed, 1 did not run   (minh hoạ)
```

#### Ví dụ 3 (nâng cao) — serial hợp lý: một luồng nghiệp vụ dùng chung `page`

Đôi khi một luồng dài (tạo → sửa → xoá) **cố ý** chia nhiều bước để report rõ ràng. Khi đó cần dùng chung một `page` qua `beforeAll`:

```ts
import { test, expect, type Page } from '@playwright/test';
import { CustomerFormPage } from '../../pages/customer-form.page';
import { CustomersListPage } from '../../pages/customers-list.page';

test.describe('Vòng đời Customer (serial)', () => {
  test.describe.configure({ mode: 'serial' });

  let page: Page;
  const company = `PW Lifecycle ${Date.now()}`;

  test.beforeAll(async ({ browser }) => {
    page = await browser.newPage(); // kế thừa storageState admin của project
  });

  test.afterAll(async () => {
    await page.close();
  });

  test('1. tạo', async () => {
    const form = new CustomerFormPage(page);
    await form.open();
    await form.fill({ company });
    await form.save();
  });

  test('2. thấy trong danh sách', async () => {
    const list = new CustomersListPage(page);
    await list.open();
    await list.search(company);
  });

  test('3. xoá', async () => {
    const list = new CustomersListPage(page);
    await list.deleteByCompany(company);
    await expect(list.rowByCompany(company)).toHaveCount(0);
  });
});
```

1. `let page: Page` + `beforeAll(browser.newPage())` — một trang dùng chung cho cả nhóm (fixture `page` mặc định thì **mỗi test một trang mới**).
2. `browser.newPage()` trong hook vẫn nhận các tuỳ chọn `use` của project (baseURL, storageState).
3. Các bước phụ thuộc nhau (bước 3 cần customer từ bước 1) ⇒ **bắt buộc** `serial`.
4. `afterAll` đóng trang.

**Output**: `3 passed`. ⚠️ Nhược: nếu bước 2 fail thì bước 3 (xoá) không chạy ⇒ để lại rác. Cách bền hơn: một test duy nhất với `test.step(...)` + cleanup trong fixture (xem 4.3).

---

## 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

### Viết test độc lập để chạy song song không lỗi / Writing independent tests for safe parallelism

**Test độc lập (independent test)**: test **tự chuẩn bị** mọi thứ nó cần, **không phụ thuộc** test khác chạy trước/sau, **không đụng** dữ liệu của test khác, và **tự dọn** những gì nó tạo ra.
*An independent test arranges its own data, doesn't rely on execution order, doesn't touch other tests' data, and cleans up after itself.*

Checklist độc lập / Independence checklist:

1. ☐ Chạy riêng một mình (`-g "tên test"`) vẫn pass.
2. ☐ Chạy với `--workers=4 --fully-parallel` và `--repeat-each=3` vẫn pass.
3. ☐ Không dùng biến `let` cấp module được gán trong test khác.
4. ☐ Dữ liệu tạo ra có tên duy nhất; tìm kiếm/assert theo **chính** dữ liệu đó (không "dòng đầu tiên của bảng").
5. ☐ Không thay đổi cài đặt **toàn cục** của tài khoản dùng chung (ngôn ngữ, mật khẩu, logout).

### ❌ Code chưa tốt / Bad

```ts
// ❌ tests/customers/chain.spec.ts
import { test, expect } from '@playwright/test';

let createdCompany: string; // ❌ trạng thái dùng chung giữa các test

test('tạo customer', async ({ page }) => {
  createdCompany = 'PW Chain';                                       // ❌ tên cố định
  await page.goto('/admin/clients/client');
  await page.getByLabel('Company').fill(createdCompany);
  await page.getByRole('button', { name: 'Save', exact: true }).click();
});

test('tìm customer vừa tạo', async ({ page }) => {
  await page.goto('/admin/clients');
  await page.locator('input[type="search"][aria-controls="clients"]').fill(createdCompany); // ❌ undefined nếu chạy ở worker khác
  await expect(page.locator('#clients tbody tr').first()).toContainText(createdCompany);   // ❌ "dòng đầu tiên"
});
```

Vì sao chưa tốt:

1. Với `fullyParallel`, test 2 có thể chạy ở **worker khác** ⇒ `createdCompany` là `undefined` (worker không chia sẻ bộ nhớ).
2. Chạy riêng test 2 ⇒ fail.
3. Tên cố định ⇒ trùng với lần chạy trước/ worker khác.
4. Assert "dòng đầu tiên" ⇒ phụ thuộc dữ liệu người khác trên site dùng chung.
5. Không dọn dẹp.

### ✅ Code tốt / Good

```ts
// ✅ tests/customers/independent.spec.ts
import { test, expect } from '../../fixtures/crm.fixture';
import { buildCustomer } from '../../utils/customer-factory';

test.describe.configure({ mode: 'parallel' });

test('tạo customer rồi thấy trong danh sách', async ({ createCustomer, customersList }) => {
  const data = buildCustomer({ company: `PW Indep ${Date.now()}-${test.info().parallelIndex}` });

  await test.step('Tạo customer', async () => {
    await createCustomer(data);
  });

  await test.step('Tìm trong danh sách', async () => {
    await customersList.open();
    await customersList.search(data.company);
    await expect(customersList.rowByCompany(data.company)).toHaveCount(1);
  });
});

test('sửa phone của customer', async ({ page, createCustomer, customerForm }) => {
  const data = buildCustomer();
  await createCustomer(data);              // test này TỰ tạo data của mình

  const newPhone = '0912345678';
  await customerForm.phone.fill(newPhone); // đang ở trang hồ sơ sau khi lưu
  await customerForm.saveButton.click();
  await expect(customerForm.phone).toHaveValue(newPhone);
  await expect(page).toHaveURL(/\/client\/\d+/);
});
```

Vì sao tốt:

1. Mỗi test **tự tạo** customer riêng qua fixture ⇒ chạy riêng, chạy song song, chạy lặp đều được.
2. Tên duy nhất (`Date.now()` + `parallelIndex`, Faker).
3. Assert theo **đúng** dòng của mình (`rowByCompany`), không theo vị trí.
4. Fixture `createCustomer` tự xoá ⇒ không để rác.
5. `test.step` giúp report rõ từng bước mà không cần `serial`.

> ⚠️ Ở test "sửa phone", giả định sau khi Save, Perfex mở trang hồ sơ customer có form cùng nhãn — hãy xác nhận trên site. *Verify the profile page reuses the same form labels.*

---

## 4.4 Best Practices

### Lỗi người mới / Beginner mistakes

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| Truyền dữ liệu giữa test qua biến `let` cấp module | Mỗi test tự tạo data; dùng fixture |
| Dùng `serial` cho mọi thứ "cho chắc" | Chỉ dùng khi bắt buộc; ưu tiên 1 test + `test.step` |
| Tăng `workers` thật cao trên site demo dùng chung | Server bị quá tải ⇒ timeout; chọn 2–4 worker, đo rồi chỉnh |
| `test.only` quên xoá ⇒ CI chỉ chạy 1 test | `forbidOnly: !!process.env.CI` |
| Ghi chung một file (log, state) từ mọi worker | Tên file kèm `parallelIndex` hoặc dùng `testInfo.outputPath()` |
| Nghĩ `beforeAll` chạy 1 lần cho cả bộ test | `beforeAll` chạy **1 lần mỗi worker** (và chạy lại khi worker restart) |

```ts
// ❌ mọi worker ghi đè cùng một file
fs.writeFileSync('result.json', JSON.stringify(data));

// ✅ mỗi test một file riêng trong thư mục output của nó
fs.writeFileSync(test.info().outputPath('result.json'), JSON.stringify(data));
```

### Senior để ý / Seniors watch for

- **Flaky chỉ khi chạy song song** = dấu hiệu **phụ thuộc dữ liệu/ thứ tự**. Tái hiện bằng `--repeat-each=5 --workers=4`, rồi chạy `--workers=1` để so sánh.
- **Tài nguyên dùng chung ngoài trình duyệt** (tài khoản, database, rate-limit API) mới là nút thắt — không phải CPU.
- **Phân loại test**: read-only ⇒ song song thoải mái; test thay đổi cấu hình toàn hệ thống ⇒ project riêng, `workers` thấp hoặc chạy cuối.
- **Đo trước khi tối ưu**: so sánh thời gian `--workers=2/4/6`; quá nhiều worker có thể **chậm hơn** do máy và server quá tải.
- **CI nhiều máy**: dùng `--shard=i/n` + `fullyParallel: true` để chia đều test.

### Tối ưu & dễ bảo trì / Optimization & maintainability

- Gom logic "tạo data duy nhất + dọn dẹp" vào **fixture** (như `createCustomer`) — test mới tự động độc lập.
- Đặt quy ước tên data: `PW <mô tả> <timestamp>-<parallelIndex>` ⇒ dễ tìm & dọn rác thủ công nếu cần.
- Viết một job dọn dẹp định kỳ (teardown project) xoá data có tiền tố `PW ` quá 1 ngày.

---

## Bảng tra checklist / Checklist map

| # | Nội dung / Topic | Mục / Section |
|---|---|---|
| 1 | Đăng nhập một lần bằng project setup | 1.1.1, 1.1.2, 1.2.1 |
| 2 | Dùng phiên Admin để thêm Customer (+ cleanup) | 1.2.2, 1.3 |
| 3 | Test nhiều tài khoản (multiple storage states; Book register) | 1.1.3, 1.2.3 |
| 4 | Một phiên dùng chung cho nhiều worker (shared vs per-worker, parallelIndex) | 1.1.4, 1.2.4 |
| 5 | Vì sao tách data test ra file | 2.1.1 |
| 6 | Đọc data từ file JSON | 2.2.1 |
| 7 | Đọc data từ file CSV (csv-parse/sync) | 2.2.2, 2.3 |
| 8 | Đọc data từ file Excel (exceljs) | 2.2.3 |
| 9 | Data-driven test là gì | 3.1.1, 3.2.1 |
| 10 | Ba lỗi hay gặp khi lặp test | 3.2.2 |
| 11 | Data-driven với CSV và Excel cho Customer | 3.3.1, 3.3.2 |
| 12 | Tạo data ngẫu nhiên với Faker (seed) | 3.1.2, 3.2.3 |
| 13 | Chạy song song là gì, worker là gì | 4.1.1 |
| 14 | Cấu hình workers và fullyParallel | 4.2.1 |
| 15 | Viết test độc lập để chạy song song không lỗi | 4.3 |
| 16 | Chế độ chạy của describe: serial và parallel | 4.2.2 |

---

## Tiếp theo / Next

- 📝 [Bài tập thực hành / Practice — bai-tap.md](./bai-tap.md)
- 🎤 [Câu hỏi phỏng vấn & tình huống / Interview & scenarios — phong-van.md](./phong-van.md)
- ⬅️ [Về trang Bài 11 / Back to Lesson 11](../README.md)
