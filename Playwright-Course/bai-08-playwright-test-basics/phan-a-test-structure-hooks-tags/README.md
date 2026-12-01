# Bài 8 (Phần A) — Cấu trúc project, file test, Hooks, Annotations và Tags
# Lesson 8 (Part A) — Project structure, test files, Hooks, Annotations and Tags

> 🎯 **Mục tiêu / Goal:** Sau bài này, em tự tạo được một project Playwright, hiểu từng dòng của `playwright.config.ts`, viết – chạy – đọc kết quả test, tổ chức test bằng `describe` / `step` / hooks, đánh dấu test bằng annotations và tags, rồi chọn đúng nhóm test để chạy.
> *After this lesson you can scaffold a Playwright project, understand every line of the config, write/run/read tests, organise them with describe/step/hooks, mark them with annotations and tags, and pick exactly which tests to run.*

> ℹ️ Bài này chỉ là **tài liệu đọc**: mọi đoạn code nằm trong khối code để em đọc, hiểu và tự gõ lại khi thực hành. Thông tin đăng nhập CRM luôn lấy từ biến môi trường `process.env.CRM_USER` / `process.env.CRM_PASSWORD` (file `.env`), **không bao giờ** viết thẳng vào code.
> *Docs only. Credentials always come from environment variables.*

---

## Mục lục / Table of contents

1. [Cấu trúc project, file test mẫu và `playwright.config.ts` / Project structure, sample test & config](#1-cấu-trúc-project-file-test-mẫu-và-playwrightconfigts--project-structure-sample-test--config)
2. [Chạy test và đọc kết quả (Terminal, HTML Report, lỗi) / Running tests & reading results](#2-chạy-test-và-đọc-kết-quả--running-tests--reading-results)
3. [Viết file test đầu tiên trên CRM demo / Your first test on the CRM demo](#3-viết-file-test-đầu-tiên-trên-crm-demo--your-first-test-on-the-crm-demo)
4. [Giải phẫu một file test: `import`, `test`, `expect` / Anatomy of a test file](#4-giải-phẫu-một-file-test-import-test-expect--anatomy-of-a-test-file)
5. [Gom nhóm test với `test.describe` / Grouping tests](#5-gom-nhóm-test-với-testdescribe--grouping-tests)
6. [Chia bước rõ ràng với `test.step` / Clear steps with test.step](#6-chia-bước-rõ-ràng-với-teststep--clear-steps-with-teststep)
7. [Annotations: `skip`, `fixme`, `fail`, `slow`, `only`](#7-annotations-skip-fixme-fail-slow-only)
8. [Hooks `beforeEach`, `afterEach`, `beforeAll`, `afterAll` và thứ tự chạy / Hooks & execution order](#8-hooks-và-thứ-tự-chạy--hooks--execution-order)
9. [Thực hành Hooks trên trang đăng nhập CRM / Hooks practice on the CRM login page](#9-thực-hành-hooks-trên-trang-đăng-nhập-crm--hooks-practice-on-the-crm-login-page)
10. [`beforeAll` chạy theo từng worker và vì sao không dùng chung `page` / beforeAll per worker & no shared page](#10-beforeall-chạy-theo-từng-worker-và-vì-sao-không-dùng-chung-page--beforeall-per-worker--no-shared-page)
11. [Gắn Tags cho test, xem và lọc trong HTML Report / Tagging tests](#11-gắn-tags-cho-test-xem-và-lọc-trong-html-report--tagging-tests)
12. [Chọn test để chạy: `--grep`, `--grep-invert`, `--list`, npm scripts / Selecting tests to run](#12-chọn-test-để-chạy---grep---grep-invert---list-npm-scripts--selecting-tests-to-run)
13. [Tổng kết & bước tiếp theo / Summary & next steps](#13-tổng-kết--bước-tiếp-theo--summary--next-steps)

---

## 1. Cấu trúc project, file test mẫu và `playwright.config.ts` / Project structure, sample test & config

### 1.1 Kiến thức nền tảng / Foundations

Hãy tưởng tượng em mở một **nhà hàng**:

| Nhà hàng / Restaurant | Project Playwright |
|---|---|
| Bếp trưởng điều phối mọi món | **Test runner** (`@playwright/test`) — tìm file test, chạy, đếm pass/fail, làm báo cáo |
| Sổ quy định của bếp (giờ mở cửa, nhiệt độ lò...) | **`playwright.config.ts`** — quy định chung cho mọi test |
| Từng công thức nấu ăn | **File test** `*.spec.ts` |
| Phiếu nhận xét của khách | **Report** (Terminal, HTML) |
| Kho nguyên liệu | `node_modules/`, trình duyệt đã cài |

- **Playwright Test** là một **test runner** (trình chạy test) có sẵn mọi thứ: chạy song song, retry, report, fixtures, assertion. *Playwright Test is an all-in-one test runner.*
- **Playwright Library** (`playwright`) chỉ là thư viện điều khiển trình duyệt — không có `test`, `expect`, report. *The library only automates browsers; it has no runner.*

| Khái niệm dễ nhầm / Confusable | `playwright` (library) | `@playwright/test` (runner) |
|---|---|---|
| Dùng để | Viết script tự động hoá (crawl, bot...) | Viết **test** tự động |
| Có `test()`, `expect()` | ❌ | ✅ |
| Tự mở/đóng browser | ❌ em tự `chromium.launch()` | ✅ qua **fixture** `page` |
| Report, retry, song song | ❌ | ✅ |
| Dùng trong khoá học | Hiếm khi | **Luôn luôn** |

**Vì sao cần cấu trúc chuẩn? / Why a standard structure?** Khi có 500 test, nếu mỗi test tự đặt URL, timeout, trình duyệt riêng thì sửa một chỗ phải sửa 500 chỗ. Config tập trung + thư mục rõ ràng giúp **dễ bảo trì (maintainability)** và **chạy được trên CI**.

### 1.2 Khởi tạo project: `npm init playwright@latest` / Scaffolding a project

Lệnh khởi tạo (chạy trong thư mục rỗng):

```powershell
npm init playwright@latest
```

Màn hình hỏi – đáp điển hình (*typical interactive output*, có thể khác nhẹ theo phiên bản):

```text
Getting started with writing end-to-end tests with Playwright:
Initializing project in '.'
✔ Do you want to use TypeScript or JavaScript? · TypeScript
✔ Where to put your end-to-end tests? · tests
✔ Add a GitHub Actions workflow? (y/N) · true
✔ Install Playwright browsers (can be done manually via 'npx playwright install')? (Y/n) · true

Initializing NPM project (npm init -y)…
Installing Playwright Test (npm install --save-dev @playwright/test)…
Installing Types (npm install --save-dev @types/node)…
Writing playwright.config.ts.
Writing .github/workflows/playwright.yml.
Writing tests/example.spec.ts.
Writing package.json.
Downloading browsers (npx playwright install)…
✔ Success! Created a Playwright Test project at C:\...\my-project

Inside that directory, you can run several commands:

  npx playwright test
    Runs the end-to-end tests.

  npx playwright test --ui
    Starts the interactive UI mode.

  npx playwright test --project=chromium
    Runs the tests only on Desktop Chrome.

  npx playwright test example
    Runs the tests in a specific file.

  npx playwright test --debug
    Runs the tests in debug mode.

  npx playwright codegen
    Auto generate tests with Codegen.

We suggest that you begin by typing:

    npx playwright test

And check out the following files:
  - .\tests\example.spec.ts - Example end-to-end test
  - .\playwright.config.ts - Playwright Test configuration

Visit https://playwright.dev/docs/intro for more information. ✨

Happy hacking! 🎭
```

Giải thích từng câu hỏi / *Each prompt explained*:

1. **TypeScript or JavaScript** — chọn TypeScript để có gợi ý code và bắt lỗi kiểu (Bài 7). *Pick TypeScript.*
2. **Where to put your tests** — tên thư mục chứa test, mặc định `tests`. Giá trị này được ghi vào `testDir` trong config.
3. **GitHub Actions workflow** — tạo sẵn file CI `.github/workflows/playwright.yml` (sẽ học ở Bài 13).
4. **Install browsers** — tải Chromium, Firefox, WebKit bản Playwright đã kiểm thử. *Downloads the patched browsers.*

### 1.3 Cây thư mục sau khi khởi tạo / Folder tree after scaffolding

```text
my-project/
├── .github/
│   └── workflows/
│       └── playwright.yml      # CI chạy test trên GitHub Actions
├── node_modules/               # thư viện đã cài (không commit)
├── tests/
│   └── example.spec.ts         # file test mẫu
├── .gitignore                  # bỏ qua node_modules, test-results, playwright-report...
├── package.json                # khai báo dự án + devDependencies
├── package-lock.json           # khoá phiên bản chính xác
└── playwright.config.ts        # cấu hình test runner
```

Sau lần chạy đầu, xuất hiện thêm / *after the first run*:

```text
├── test-results/               # kết quả thô: screenshot, video, trace của lần chạy GẦN NHẤT
└── playwright-report/          # HTML Report (index.html)
```

| File / Thư mục | Vai trò / Role | Commit lên Git? |
|---|---|---|
| `playwright.config.ts` | Cấu hình chung / global config | ✅ |
| `tests/*.spec.ts` | File test / test files | ✅ |
| `package.json`, `package-lock.json` | Phụ thuộc / dependencies | ✅ |
| `.github/workflows/playwright.yml` | CI pipeline | ✅ |
| `node_modules/` | Thư viện cài về | ❌ |
| `test-results/`, `playwright-report/`, `blob-report/` | Kết quả mỗi lần chạy / run artifacts | ❌ |
| `.env` | Bí mật (tài khoản) / secrets | ❌ **tuyệt đối không** |

> 📝 Phiên bản Playwright cũ còn tạo thêm thư mục `tests-examples/demo-todo-app.spec.ts` — một ví dụ dài để tham khảo, có thể xoá.

**Cấu trúc khuyến nghị cho khoá học (CRM + Book) / Recommended course layout:**

```text
Playwright-Course/
├── .env                        # CRM_URL, CRM_USER, CRM_PASSWORD (không commit)
├── playwright.config.ts
├── package.json
├── pages/                      # Page Object Model (Bài 5, Bài 10)
│   ├── LoginPage.ts
│   └── DashboardPage.ts
└── tests/
    ├── crm/
    │   ├── login.spec.ts
    │   └── customers.spec.ts
    └── book/
        └── book-api.spec.ts
```

### 1.4 File test mẫu `example.spec.ts` / The sample test file

```ts
import { test, expect } from '@playwright/test';

test('has title', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Expect a title "to contain" a substring.
  await expect(page).toHaveTitle(/Playwright/);
});

test('get started link', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Click the get started link.
  await page.getByRole('link', { name: 'Get started' }).click();

  // Expects page to have a heading with the name of Installation.
  await expect(page.getByRole('heading', { name: 'Installation' })).toBeVisible();
});
```

| Dòng / Line | Giải thích / Explanation |
|---|---|
| 1 | Lấy `test` (khai báo test) và `expect` (kiểm tra) từ runner. *Import the runner API.* |
| 3 | Khai báo test tên `'has title'`. Hàm `async` nhận object fixtures; `{ page }` là **destructuring** lấy tab trình duyệt mới, sạch. |
| 4 | Mở trang. `await` vì mọi thao tác trình duyệt là bất đồng bộ (Bài 6). |
| 7 | **Web-first assertion**: chờ tối đa 5 s tới khi title khớp regex `/Playwright/`. |
| 10 | Test thứ hai — độc lập, có `page` mới hoàn toàn. |
| 14 | Tìm link theo **vai trò (role)** + tên hiển thị rồi click. |
| 17 | Chờ heading "Installation" hiển thị. |

### 1.5 `playwright.config.ts` mặc định — giải thích từng dòng / Default config line by line

```ts
import { defineConfig, devices } from '@playwright/test';                    // 1

/**
 * Read environment variables from file.
 * https://github.com/motdotla/dotenv
 */
// import dotenv from 'dotenv';                                              // 2
// import path from 'path';
// dotenv.config({ path: path.resolve(__dirname, '.env') });

/**
 * See https://playwright.dev/docs/test-configuration.
 */
export default defineConfig({                                                // 3
  testDir: './tests',                                                        // 4
  /* Run tests in files in parallel */
  fullyParallel: true,                                                       // 5
  /* Fail the build on CI if you accidentally left test.only in the source code. */
  forbidOnly: !!process.env.CI,                                              // 6
  /* Retry on CI only */
  retries: process.env.CI ? 2 : 0,                                           // 7
  /* Opt out of parallel tests on CI. */
  workers: process.env.CI ? 1 : undefined,                                   // 8
  /* Reporter to use. See https://playwright.dev/docs/test-reporters */
  reporter: 'html',                                                          // 9
  /* Shared settings for all the projects below. */
  use: {                                                                     // 10
    /* Base URL to use in actions like `await page.goto('')`. */
    // baseURL: 'http://localhost:3000',                                     // 11

    /* Collect trace when retrying the failed test. */
    trace: 'on-first-retry',                                                 // 12
  },

  /* Configure projects for major browsers */
  projects: [                                                                // 13
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },                                 // 14
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    // { name: 'Mobile Chrome', use: { ...devices['Pixel 5'] } },
    // { name: 'Google Chrome', use: { ...devices['Desktop Chrome'], channel: 'chrome' } },
  ],

  /* Run your local dev server before starting the tests */
  // webServer: {                                                            // 15
  //   command: 'npm run start',
  //   url: 'http://localhost:3000',
  //   reuseExistingServer: !process.env.CI,
  // },
});
```

| # | Dòng / Line | Ý nghĩa / Meaning |
|---|---|---|
| 1 | `defineConfig, devices` | `defineConfig` giúp TypeScript gợi ý & kiểm tra key; `devices` là danh sách cấu hình thiết bị có sẵn (viewport, userAgent...). |
| 2 | `dotenv` (đang comment) | Bỏ comment để đọc file `.env` → `process.env.CRM_USER`... |
| 3 | `export default defineConfig({...})` | Runner đọc **default export** của file này. |
| 4 | `testDir` | Thư mục runner tìm test. Mặc định chỉ nhận file khớp `*.spec.ts` / `*.test.ts` (đổi bằng `testMatch`). |
| 5 | `fullyParallel: true` | Các test **trong cùng một file** cũng chạy song song (mặc định chỉ song song giữa các file). |
| 6 | `forbidOnly: !!process.env.CI` | Trên CI (biến `CI` tồn tại) mà còn sót `test.only` → **báo lỗi**, không cho chạy. `!!` ép về boolean. |
| 7 | `retries` | Test fail sẽ chạy lại tối đa 2 lần trên CI, 0 lần ở máy em. |
| 8 | `workers` | Số tiến trình chạy song song. `undefined` = tự chọn (≈ một nửa số nhân CPU). CI để 1 cho ổn định. |
| 9 | `reporter: 'html'` | Sinh HTML Report vào `playwright-report/`. Tự mở trình duyệt **khi có test fail** (mặc định `open: 'on-failure'`). |
| 10 | `use` | Tuỳ chọn dùng chung cho mọi test (browser, context, page). |
| 11 | `baseURL` | Cho phép viết `page.goto('/admin/authentication')` thay vì URL đầy đủ. |
| 12 | `trace: 'on-first-retry'` | Ghi **trace** (băng ghi hình chi tiết từng bước) khi test được retry lần đầu. |
| 13 | `projects` | Mỗi project = một cấu hình chạy (thường là 1 trình duyệt). 3 project → mỗi test chạy 3 lần. |
| 14 | `...devices['Desktop Chrome']` | **Spread** (Bài 2) toàn bộ cấu hình thiết bị vào `use`. |
| 15 | `webServer` | Tự khởi động server ứng dụng trước khi test (dùng khi test app ở localhost). |

### 1.6 Config thực tế cho khoá học (CRM) / A real config for the CRM course

```ts
// playwright.config.ts
import 'dotenv/config';                                   // nạp .env vào process.env / load .env
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  timeout: 30_000,                                        // mỗi test tối đa 30 s / per-test timeout
  expect: { timeout: 5_000 },                             // mỗi expect chờ tối đa 5 s
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 2 : undefined,
  reporter: [
    ['list'],                                             // in từng test ra terminal
    ['html', { open: 'never' }],                          // HTML report, không tự bật
  ],
  use: {
    baseURL: process.env.CRM_URL ?? 'https://crm.anhtester.com',
    trace: 'retain-on-failure',                           // giữ trace khi fail
    screenshot: 'only-on-failure',                        // chụp màn hình khi fail
    video: 'retain-on-failure',
    actionTimeout: 10_000,                                // mỗi click/fill tối đa 10 s
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  ],
});
```

| Dòng | Giải thích |
|---|---|
| `import 'dotenv/config'` | Cách ngắn nhất để nạp `.env`. Phải đứng đầu để các dòng sau đọc được `process.env`. |
| `timeout: 30_000` | Thời gian tối đa cho **cả một test** (gồm `beforeEach`/`afterEach`). `30_000` = 30000 (dấu `_` chỉ để dễ đọc). |
| `expect: { timeout }` | Thời gian tối đa một web-first assertion được chờ. |
| `reporter: [...]` | Mảng nhiều reporter cùng lúc: vừa xem terminal, vừa có HTML. |
| `baseURL` | Lấy từ `.env`, có giá trị dự phòng với `??` (Bài 7). |
| `trace/screenshot/video` | Bằng chứng khi test fail — cực kỳ quan trọng để debug. |
| `actionTimeout` | Giới hạn cho từng hành động (`click`, `fill`...). |

Kết quả mong đợi khi chạy với config này / *Expected effect*: terminal in từng dòng test (`list`), cuối cùng có thư mục `playwright-report/`; test fail sẽ có ảnh `test-failed-1.png`, `video.webm`, `trace.zip` trong `test-results/`.

#### ❌ Code chưa tốt / Bad vs ✅ Code tốt / Good

```ts
// ❌ URL đầy đủ lặp lại trong mọi test, timeout tự chế
test('login page', async ({ page }) => {
  test.setTimeout(120000);
  await page.goto('https://crm.anhtester.com/admin/authentication');
});
```

```ts
// ✅ baseURL & timeout nằm trong config — đổi môi trường (dev/staging) chỉ cần sửa .env
test('login page', async ({ page }) => {
  await page.goto('/admin/authentication');
});
```

**Vì sao / Why:** URL và timeout là **cấu hình môi trường**, không phải logic test. Tách ra config giúp chạy cùng bộ test trên nhiều môi trường mà không sửa code.

### 1.7 Best Practices — Cấu trúc & config

| Lỗi người mới / Beginner mistake | Cách sửa / Fix |
|---|---|
| Đặt tên file `login.ts` → runner **không tìm thấy** ("No tests found") | Đặt `login.spec.ts` (hoặc chỉnh `testMatch`) |
| Commit `.env`, `test-results/`, `playwright-report/` | Thêm vào `.gitignore` |
| `import dotenv` ở giữa file config | Đặt `import 'dotenv/config'` ở **dòng đầu** |
| Bật cả 3 browser khi đang tập viết test → chậm gấp 3 | Tạm chạy `--project=chromium` |
| Tăng `timeout` lên 5 phút để "hết fail" | Tìm nguyên nhân: locator sai, thiếu `await`, mạng chậm |

**Senior để ý / What Seniors watch for:**
- `forbidOnly` bật trên CI, `retries` chỉ trên CI (retry ở local che giấu flaky test).
- Trace/screenshot/video **chỉ khi fail** để tiết kiệm dung lượng.
- Thư mục test chia theo **tính năng (feature)** (`crm/`, `book/`), không theo loại (`buttons/`, `inputs/`).

---

## 2. Chạy test và đọc kết quả / Running tests & reading results

### 2.1 Kiến thức nền tảng / Foundations

Chạy test giống **đi khám sức khoẻ**: Terminal là **phiếu kết quả tóm tắt** (đọc nhanh: khoẻ hay không), HTML Report là **bệnh án chi tiết** (từng xét nghiệm, ảnh chụp), Trace là **băng ghi hình ca mổ** (tua lại từng giây).

| Công cụ / Tool | Khi nào dùng / When | Ưu / Pros | Nhược / Cons |
|---|---|---|---|
| **Terminal output** | Mỗi lần chạy, CI log | Nhanh, có ngay | Ít chi tiết, khó xem ảnh |
| **HTML Report** | Sau khi chạy, xem tổng thể & lỗi | Lọc, ảnh, video, steps, tags | Phải mở trình duyệt |
| **Trace Viewer** | Debug test fail khó | Xem DOM/network/console từng bước | File lớn |
| **UI Mode** (`--ui`) | Khi đang viết test | Chạy lại từng test, time-travel | Chỉ dùng local |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

```powershell
npx playwright test                                   # 1. chạy tất cả
npx playwright test tests/crm/login.spec.ts           # 2. chạy 1 file
npx playwright test login                             # 3. file có tên chứa "login"
npx playwright test tests/crm/login.spec.ts:15        # 4. test ở dòng 15
npx playwright test --project=chromium                # 5. chỉ 1 project
npx playwright test --headed                          # 6. hiện cửa sổ trình duyệt
npx playwright test --ui                              # 7. UI mode
npx playwright test --debug                           # 8. Playwright Inspector, dừng từng bước
npx playwright test --reporter=list                   # 9. đổi reporter tạm thời
npx playwright test --last-failed                     # 10. chỉ chạy lại các test fail lần trước
npx playwright show-report                            # 11. mở HTML report
```

| # | Giải thích / Explanation |
|---|---|
| 1 | Chạy mọi test trong `testDir`, cho mọi project. |
| 2 | Tham số là **đường dẫn** file. |
| 3 | Tham số là **regex/chuỗi** khớp đường dẫn file. |
| 4 | `file:line` — chạy đúng test (hoặc describe) bắt đầu ở dòng đó. |
| 5 | Chỉ chạy project tên `chromium`. |
| 6 | Mặc định Playwright chạy **headless** (không hiện cửa sổ). |
| 7 | Mở giao diện tương tác, có watch mode. |
| 8 | Chạy headed + dừng ở mỗi hành động để em bấm "Step over". |
| 9 | Ghi đè reporter trong config cho lần chạy này. |
| 10 | Tiết kiệm thời gian khi sửa lỗi. |
| 11 | Mở `playwright-report/index.html` qua server nhỏ (thường `http://localhost:9323`). |

**Ví dụ 1 — Tất cả pass (reporter `html` mặc định) / All pass:**

```text
PS> npx playwright test

Running 6 tests using 4 workers
  6 passed (6.8s)

To open last HTML report run:

  npx playwright show-report
```

> Lưu ý: với reporter `html` một mình, terminal **chỉ in tóm tắt** — đó là lý do khoá học dùng thêm reporter `list`.

**Ví dụ 2 — Reporter `list` / List reporter:**

```text
PS> npx playwright test tests/crm/login.spec.ts --project=chromium

Running 3 tests using 3 workers

  ✓  1 [chromium] › tests\crm\login.spec.ts:8:7 › CRM Login › hiển thị form đăng nhập (1.9s)
  ✓  2 [chromium] › tests\crm\login.spec.ts:14:7 › CRM Login › đăng nhập thành công (3.4s)
  -  3 [chromium] › tests\crm\login.spec.ts:25:8 › CRM Login › quên mật khẩu

  1 skipped
  2 passed (5.1s)
```

Cách đọc một dòng / *How to read one line*:

| Phần | Ý nghĩa |
|---|---|
| `✓` / `✘` / `-` | pass / fail / skip (một số terminal hiện `ok`, `x`) |
| `1` | số thứ tự test trong lần chạy |
| `[chromium]` | project |
| `tests\crm\login.spec.ts:8:7` | file : dòng : cột nơi khai báo test |
| `CRM Login › hiển thị form đăng nhập` | tiêu đề describe › tiêu đề test |
| `(1.9s)` | thời gian chạy |

**Ví dụ 3 — Có test fail / With a failure:**

```text
PS> npx playwright test tests/crm/login.spec.ts --project=chromium

Running 3 tests using 3 workers

  ✓  1 [chromium] › tests\crm\login.spec.ts:8:7 › CRM Login › hiển thị form đăng nhập (1.8s)
  ✘  2 [chromium] › tests\crm\login.spec.ts:14:7 › CRM Login › đăng nhập thành công (6.2s)
  ✓  3 [chromium] › tests\crm\login.spec.ts:25:7 › CRM Login › quên mật khẩu (2.0s)


  1) [chromium] › tests\crm\login.spec.ts:14:7 › CRM Login › đăng nhập thành công ─────────────────

    Error: expect(page).toHaveTitle(expected) failed

    Expected pattern: /Dashboard/
    Received string:  "Login"
    Timeout: 5000ms

    Call log:
      - Expect "toHaveTitle" with timeout 5000ms
        9 × unexpected value "Login"


      18 |     await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
      19 |     await page.getByRole('button', { name: 'Login' }).click();
    > 20 |     await expect(page).toHaveTitle(/Dashboard/);
         |                        ^
      21 |   });
      22 |
      23 |   test('quên mật khẩu', async ({ page }) => {
        at C:\...\Playwright-Course\tests\crm\login.spec.ts:20:24

    attachment #1: screenshot (image/png) ──────────────────────────────────────────────────────
    test-results\crm-login-CRM-Login-đăng-nhập-thành-công-chromium\test-failed-1.png
    ────────────────────────────────────────────────────────────────────────────────────────────

    attachment #2: video (video/webm) ──────────────────────────────────────────────────────────
    test-results\crm-login-CRM-Login-đăng-nhập-thành-công-chromium\video.webm
    ────────────────────────────────────────────────────────────────────────────────────────────

  1 failed
    [chromium] › tests\crm\login.spec.ts:14:7 › CRM Login › đăng nhập thành công ───────────────
  2 passed (8.4s)
```

> Ghi chú: phiên bản Playwright cũ hơn in dòng lỗi dạng `Timed out 5000ms waiting for expect(page).toHaveTitle(expected)`. Ý nghĩa giống nhau.

### 2.3 Đọc lỗi theo 5 bước / Reading an error in 5 steps

1. **Test nào?** — dòng `1) [chromium] › file:line › describe › test`. *Which test, which browser.*
2. **Loại lỗi gì?** — dòng `Error:` đầu tiên: assertion (`expect(...) failed`), timeout (`Test timeout of 30000ms exceeded`), strict mode, `net::ERR_...`.
3. **Mong đợi vs thực tế** — `Expected` / `Received`. Ở trên: mong title chứa "Dashboard" nhưng vẫn là "Login" → **đăng nhập không thành công** (sai mật khẩu? biến môi trường rỗng?).
4. **Ở dòng nào?** — khung code có dấu `>` và `^` chỉ chính xác vị trí.
5. **Bằng chứng** — mở screenshot/video/trace để thấy màn hình lúc fail (ví dụ: có thông báo lỗi đăng nhập màu đỏ).

**Ba mẫu lỗi hay gặp / Three common error shapes:**

```text
# (A) Locator không tìm thấy phần tử → hết thời gian test
Error: locator.click: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('button', { name: 'Sign in' })
```
→ Đọc: không có nút nào tên "Sign in" (trên CRM nút tên **"Login"**). Sửa locator.

```text
# (B) Strict mode violation — locator khớp nhiều phần tử
Error: locator.click: Error: strict mode violation: getByRole('link', { name: 'Customers' }) resolved to 2 elements:
    1) <a href="https://crm.anhtester.com/admin/clients">…</a> aka getByRole('link', { name: 'Customers', exact: true })
    2) <a href="...">…</a> aka getByRole('link', { name: 'Customers Report' })
```
→ Đọc: Playwright **không đoán** em muốn cái nào. Thu hẹp phạm vi: `page.locator('#side-menu').getByRole('link', { name: 'Customers', exact: true })`. (Nội dung chính xác của phần tử thứ 2 tuỳ trang — đây là ví dụ minh hoạ.)

```text
# (C) Quên await → lỗi khó hiểu
Error: page.goto: Target page, context or browser has been closed
```
→ Đọc: test đã kết thúc (vì thiếu `await`) trong khi lệnh vẫn đang chạy. Tìm dòng thiếu `await`.

### 2.4 HTML Report — đọc thế nào / Reading the HTML report

```text
┌──────────────────────────────────────────────────────────────────┐
│ [ Search: @smoke  s:failed  p:chromium ]   All 3 Passed 2 Failed 1 Flaky 0 Skipped 0 │
├──────────────────────────────────────────────────────────────────┤
│ ▼ crm\login.spec.ts                                              │
│   ✓ CRM Login › hiển thị form đăng nhập   @smoke   chromium  1.8s │
│   ✘ CRM Login › đăng nhập thành công      @smoke   chromium  6.2s │
│   ✓ CRM Login › quên mật khẩu                      chromium  2.0s │
└──────────────────────────────────────────────────────────────────┘
```

- **Thanh trạng thái** All / Passed / Failed / Flaky / Skipped: bấm để lọc. *Status filters.*
- **Ô tìm kiếm**: gõ chữ trong tiêu đề, `@tag`, `s:failed` (status), `p:chromium` (project). *Search box filters.*
- **Bấm vào một test** → thấy: lỗi (giống terminal), danh sách **steps** (mỗi hành động / `test.step`), **Attachments** (screenshot, video), nút **Trace**.
- **Flaky** = fail lần đầu nhưng pass khi retry → cần điều tra, đừng bỏ qua.

### 2.5 Ứng dụng thực tế / Real-world usage

Quy trình làm việc hằng ngày của tester / *Daily workflow*:

```powershell
npx playwright test tests/crm --project=chromium      # chạy nhóm CRM
npx playwright show-report                            # mở report, lọc s:failed
npx playwright show-trace test-results\...\trace.zip  # xem trace test fail
npx playwright test --last-failed --headed            # sửa xong, chạy lại test fail
```

❌ **Chưa tốt:** thấy test fail → tăng timeout, chạy lại tới khi xanh.
✅ **Tốt:** đọc `Expected/Received` → xem screenshot → mở trace → sửa đúng nguyên nhân (locator, dữ liệu, `await`).

### 2.6 Best Practices — Chạy & đọc kết quả

- Đọc **lỗi đầu tiên** trước; các lỗi sau thường là hệ quả.
- Đừng chỉ đọc dòng `Error:` — `Call log` cho biết Playwright đã **chờ cái gì** và **thấy gì**.
- Dùng `--last-failed` thay vì chạy lại toàn bộ.
- Test "flaky" trong report là **nợ kỹ thuật**: Senior sẽ không chấp nhận "chạy lại là xanh".

---

## 3. Viết file test đầu tiên trên CRM demo / Your first test on the CRM demo

### 3.1 Kiến thức nền tảng / Foundations

Một **test case thủ công (manual test case)** gồm: *tiền điều kiện → các bước → kết quả mong đợi*. Một **test tự động (automated test)** chỉ là test case đó viết bằng code: `page.goto` (tiền điều kiện), `click/fill` (bước), `expect` (kết quả mong đợi). *An automated test is a manual test case translated into code.*

| Manual test case — "Đăng nhập thành công" | Code Playwright |
|---|---|
| Mở trang `/admin/authentication` | `await page.goto('/admin/authentication')` |
| Nhập Email Address | `await page.getByLabel('Email Address').fill(...)` |
| Nhập Password | `await page.getByLabel('Password').fill(...)` |
| Bấm Login | `await page.getByRole('button', { name: 'Login' }).click()` |
| **KQ mong đợi:** vào Dashboard | `await expect(page).toHaveTitle(/Dashboard/)` |

### 3.2 Các bước tạo file / Steps

1. Tạo file `tests/crm/login.spec.ts` (đuôi **`.spec.ts`** bắt buộc).
2. Đảm bảo `.env` có `CRM_USER`, `CRM_PASSWORD` và config đã `import 'dotenv/config'`.
3. Viết test, lưu, chạy `npx playwright test tests/crm/login.spec.ts --headed`.

**Ví dụ 1 (đơn giản) — Trang đăng nhập hiển thị đúng / Login page renders:**

```ts
// tests/crm/login.spec.ts
import { test, expect } from '@playwright/test';

test('trang đăng nhập hiển thị đủ thành phần', async ({ page }) => {
  await page.goto('/admin/authentication');

  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
  await expect(page.getByLabel('Email Address')).toBeVisible();
  await expect(page.getByLabel('Password')).toBeVisible();
  await expect(page.getByRole('button', { name: 'Login' })).toBeEnabled();
});
```

1. `import` — lấy `test`, `expect`.
2. `test('...', async ({ page }) => {...})` — khai báo test, nhận `page`.
3. `page.goto('/admin/authentication')` — nhờ `baseURL` thành `https://crm.anhtester.com/admin/authentication`.
4. 4 dòng `expect` — heading, 2 ô nhập hiển thị, nút Login bấm được.

Kết quả mong đợi / *Expected*: `✓ 1 [chromium] › tests\crm\login.spec.ts:4:5 › trang đăng nhập hiển thị đủ thành phần (1.5s)`.

**Ví dụ 2 (vừa) — Đăng nhập thành công / Successful login:**

```ts
test('đăng nhập thành công vào Dashboard', async ({ page }) => {
  await page.goto('/admin/authentication');

  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();

  await expect(page).toHaveURL(/\/admin\/?$/);
  await expect(page).toHaveTitle(/Dashboard/);
});
```

| Dòng | Giải thích |
|---|---|
| `process.env.CRM_USER!` | Đọc tài khoản từ `.env`. Dấu `!` (non-null assertion, Bài 7) báo TypeScript "chắc chắn có giá trị" vì `process.env.X` có kiểu `string \| undefined`. |
| `.fill(...)` | Xoá nội dung cũ và gõ giá trị mới. |
| `toHaveURL(/\/admin\/?$/)` | URL kết thúc bằng `/admin` hoặc `/admin/`. |
| `toHaveTitle(/Dashboard/)` | Tiêu đề tab chứa "Dashboard". |

Kết quả mong đợi: pass trong ~3 s; nếu `.env` sai → fail ở `toHaveURL` với `Received string: ".../admin/authentication"`.

**Ví dụ 3 (nâng cao) — Đăng nhập rồi mở Customers / Login then open Customers:**

```ts
test('mở danh sách Customers sau khi đăng nhập', async ({ page }) => {
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle(/Dashboard/);

  await page.locator('#side-menu').getByRole('link', { name: 'Customers', exact: true }).click();

  await expect(page).toHaveURL(/\/admin\/clients/);
  await expect(page.locator('#clients')).toBeVisible();
  await expect(page.getByRole('link', { name: 'New Customer' })).toBeVisible();
});
```

- `page.locator('#side-menu')` thu hẹp vào menu trái, rồi `getByRole('link', { name: 'Customers', exact: true })` tránh trùng.
- `#clients` là bảng danh sách khách hàng.

Kết quả mong đợi: pass; HTML report hiển thị chuỗi hành động goto → fill → fill → click → expect...

### 3.3 Ứng dụng thực tế với POM / With Page Object Model

Ba ví dụ trên lặp lại 4 dòng đăng nhập. Áp dụng **POM** (Bài 5):

```ts
// pages/LoginPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly heading: Locator;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;
  readonly forgotPasswordLink: Locator;

  constructor(private readonly page: Page) {
    this.heading = page.getByRole('heading', { name: 'Login' });
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
    this.forgotPasswordLink = page.getByRole('link', { name: 'Forgot Password?' });
  }

  async goto(): Promise<void> {
    await this.page.goto('/admin/authentication');
    await expect(this.heading).toBeVisible();
  }

  async login(email: string, password: string): Promise<void> {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}
```

```ts
// tests/crm/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/LoginPage';

test('đăng nhập thành công (POM)', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await expect(page).toHaveTitle(/Dashboard/);
});
```

❌ **Chưa tốt / Bad:**

```ts
test('test1', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.locator('#email').fill('my.account@example.com');   // ❌ hardcode tài khoản
  await page.locator('#password').fill('my-secret-pass');        // ❌ lộ bí mật
  await page.locator('button[type=submit]').click();        // ❌ CSS mong manh
  await page.waitForTimeout(5000);                          // ❌ chờ cứng
  expect(await page.title()).toBe('Dashboard');             // ❌ không tự chờ
});
```

✅ **Tốt / Good:** tên test mô tả hành vi, POM, biến môi trường, locator theo role/label, web-first assertion (như ví dụ POM ở trên).

**Vì sao / Why:** code ❌ lộ mật khẩu khi push Git, gãy khi đổi CSS, chậm 5 s vô ích, và `expect(await page.title())` kiểm tra **một lần duy nhất** → dễ fail ngẫu nhiên (flaky).

### 3.4 Best Practices — Test đầu tiên

| Lỗi / Mistake | Sửa / Fix |
|---|---|
| Tên test `test1`, `abc` | Tên mô tả hành vi: `'đăng nhập sai mật khẩu bị từ chối'` |
| Một test kiểm tra 10 tính năng | Mỗi test một mục tiêu; dùng `test.step` để chia bước |
| Test phụ thuộc test trước (test 2 cần test 1 đăng nhập) | Mỗi test **tự đủ (independent)** |
| Không có `expect` | Test không assert = test vô nghĩa (luôn xanh) |

---

## 4. Giải phẫu một file test: `import`, `test`, `expect` / Anatomy of a test file

### 4.1 Kiến thức nền tảng / Foundations

Một file test giống **một bức thư**: phần **đầu thư** (`import` — gọi tên công cụ), **thân thư** (các `test` — nội dung), **chữ ký xác nhận** (`expect` — khẳng định điều gì là đúng).

```text
┌─ import { test, expect } from '@playwright/test';   ← nguồn công cụ
│
├─ test.describe('Nhóm', () => {                       ← (tuỳ chọn) nhóm
│    test.beforeEach(...)                              ← (tuỳ chọn) hook
│    test('tiêu đề', async ({ page }, testInfo) => {   ← test + fixtures + testInfo
│        await page....                                ← hành động (action)
│        await expect(...).toBe...                     ← kiểm tra (assertion)
│    });
└─ });
```

### 4.2 `import`

```ts
import { test, expect } from '@playwright/test';
import type { Page, Locator } from '@playwright/test';   // chỉ dùng kiểu / types only
```

- `test` — hàm khai báo test, đồng thời là "cửa" vào `describe`, `step`, hooks, annotations (`test.skip`...).
- `expect` — thư viện assertion (dựa trên Jest expect) + **web-first matchers** của Playwright.
- `import type` — chỉ nhập kiểu TypeScript, không sinh code JS.

### 4.3 `test(title, [details], body)`

```ts
test(
  'đăng nhập thành công',                           // 1. title — tiêu đề duy nhất trong file/describe
  { tag: '@smoke', annotation: { type: 'issue', description: 'JIRA-123' } }, // 2. details (tuỳ chọn)
  async ({ page, browserName }, testInfo) => {      // 3. body: fixtures + testInfo
    // ...
  },
);
```

| Phần | Giải thích |
|---|---|
| **title** | Chuỗi tiêu đề. Trùng tiêu đề trong cùng phạm vi → lỗi "duplicate test title". |
| **details** | Object tuỳ chọn: `tag` (Mục 11), `annotation` (Mục 7). |
| **fixtures** `{ page, browserName, context, request, ... }` | **Fixture** = "đồ dùng" runner chuẩn bị sẵn cho test và tự dọn sau test. *Fixtures are ready-made, auto-cleaned resources.* `page` là tab mới trong **browser context** mới (như cửa sổ ẩn danh). |
| **testInfo** | Thông tin về test đang chạy: `title`, `status`, `retry`, `workerIndex`, `attach()`, `outputPath()`... |

Các fixture có sẵn hay dùng / *Common built-in fixtures*:

| Fixture | Phạm vi / Scope | Là gì |
|---|---|---|
| `page` | test | Tab trình duyệt mới |
| `context` | test | Browser context (cookie, storage riêng) |
| `browser` | worker | Trình duyệt đã mở (dùng chung trong worker) |
| `browserName` | worker | `'chromium' \| 'firefox' \| 'webkit'` |
| `request` | test | `APIRequestContext` để gọi API (Bài 12) |

### 4.4 `expect` — hai loại assertion / Two kinds of assertions

| | **Web-first (async)** | **Generic (sync)** |
|---|---|---|
| Ví dụ | `await expect(locator).toBeVisible()` | `expect(count).toBe(3)` |
| Đối tượng | `Locator`, `Page`, `APIResponse` | Giá trị JS thường |
| Tự chờ & thử lại | ✅ tới `expect.timeout` | ❌ kiểm tra **1 lần** |
| Cần `await` | ✅ **bắt buộc** | ❌ |
| Dùng khi | Kiểm tra UI | Kiểm tra dữ liệu đã có sẵn |

**Ví dụ 1 — Generic:**

```ts
test('generic assertions', async () => {
  const menu = ['Dashboard', 'Customers', 'Projects'];
  expect(menu).toHaveLength(3);            // ✓
  expect(menu).toContain('Customers');     // ✓
  expect({ id: 1, name: 'A' }).toEqual({ id: 1, name: 'A' }); // ✓ so sánh sâu
});
```

Kết quả: pass ngay, không cần trình duyệt (test không dùng `page` → không mở tab).

**Ví dụ 2 — Web-first trên CRM:**

```ts
test('web-first assertions', async ({ page }) => {
  await page.goto('/admin/authentication');
  await expect(page).toHaveURL(/authentication/);
  await expect(page.getByRole('checkbox', { name: 'Remember me' })).not.toBeChecked();
  await expect(page.getByRole('link', { name: 'Forgot Password?' }))
    .toHaveAttribute('href', /forgot_password/);
});
```

Kết quả: pass; nếu trang chậm, Playwright **tự chờ** tới 5 s.

**Ví dụ 3 — Soft assertion & thông điệp tuỳ chỉnh / Soft assertions & custom message:**

```ts
test('soft assertions', async ({ page }) => {
  await page.goto('/admin/authentication');
  await expect.soft(page.getByLabel('Email Address'), 'Ô email phải hiện').toBeVisible();
  await expect.soft(page.getByLabel('Password'), 'Ô password phải hiện').toBeVisible();
  await expect(page.getByRole('button', { name: 'Login' })).toBeVisible();
});
```

- `expect.soft` — fail **không dừng** test, gom lỗi lại cuối test.
- Tham số thứ 2 — thông điệp hiện trong report khi fail. Chi tiết assertion học kỹ ở **Bài 9**.

### 4.5 Ứng dụng thực tế: ❌ vs ✅

```ts
// ❌ Bad
test('login', async ({ page }) => {
  page.goto('/admin/authentication');                                     // thiếu await
  const visible = await page.getByLabel('Email Address').isVisible();     // kiểm tra 1 lần
  expect(visible).toBe(true);
});
```

```ts
// ✅ Good
test('ô email hiển thị trên trang đăng nhập', async ({ page }) => {
  await page.goto('/admin/authentication');
  await expect(page.getByLabel('Email Address')).toBeVisible();
});
```

**Vì sao:** `isVisible()` trả kết quả **ngay lập tức**, nếu trang chưa render xong → `false` → fail ngẫu nhiên. `toBeVisible()` tự chờ.

### 4.6 Best Practices — Anatomy

- Bật ESLint rule `@typescript-eslint/no-floating-promises` để bắt lỗi **thiếu `await`**.
- Không `import { chromium } from 'playwright'` trong file test — dùng fixture.
- Không khai báo biến `page` toàn cục; luôn nhận `page` qua tham số.
- Senior: assertion phải **kiểm tra kết quả nghiệp vụ** (business outcome), không chỉ "không lỗi".

---

## 5. Gom nhóm test với `test.describe` / Grouping tests

### 5.1 Kiến thức nền tảng / Foundations

`test.describe` giống **ngăn kéo tủ hồ sơ**: gom các test cùng chủ đề (ví dụ "CRM Login") vào một ngăn, có nhãn, có thể đặt **quy định chung** cho cả ngăn (hooks, tags, config). *A describe block is a labelled folder for related tests.*

| | Không có describe | Có describe |
|---|---|---|
| Tiêu đề trong report | `đăng nhập thành công` | `CRM Login › đăng nhập thành công` |
| Hook dùng chung cho 1 nhóm | ❌ áp cả file | ✅ chỉ trong nhóm |
| Tag/annotation cho cả nhóm | ❌ | ✅ |
| Chạy riêng nhóm | khó | `--grep "CRM Login"` |

### 5.2 Cú pháp / Syntax

```ts
test.describe(title, callback);
test.describe(title, details, callback);       // details: { tag, annotation }
test.describe(callback);                       // nhóm không tên (chỉ để gom hook/config)
test.describe.configure({ mode: 'serial' | 'parallel' | 'default', retries, timeout });
test.describe.skip / test.describe.fixme / test.describe.only
```

**Ví dụ 1 — Nhóm đơn giản:**

```ts
import { test, expect } from '@playwright/test';

test.describe('CRM Login', () => {
  test('hiển thị form', async ({ page }) => {
    await page.goto('/admin/authentication');
    await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
  });

  test('có link quên mật khẩu', async ({ page }) => {
    await page.goto('/admin/authentication');
    await expect(page.getByRole('link', { name: 'Forgot Password?' })).toBeVisible();
  });
});
```

Kết quả (`list`):

```text
  ✓  1 [chromium] › tests\crm\login.spec.ts:4:7 › CRM Login › hiển thị form (1.4s)
  ✓  2 [chromium] › tests\crm\login.spec.ts:9:7 › CRM Login › có link quên mật khẩu (1.3s)
```

**Ví dụ 2 — Lồng nhau / Nested:**

```ts
test.describe('CRM', () => {
  test.describe('Login', () => {
    test('form hiển thị', async ({ page }) => { /* ... */ });
  });
  test.describe('Customers', () => {
    test('bảng khách hàng hiển thị', async ({ page }) => { /* ... */ });
  });
});
```

Kết quả tiêu đề: `CRM › Login › form hiển thị`, `CRM › Customers › bảng khách hàng hiển thị`.

**Ví dụ 3 — Describe có tag, cấu hình riêng / With tag & config:**

```ts
test.describe('Forgot password', { tag: '@auth' }, () => {
  test.describe.configure({ retries: 1, timeout: 20_000 });
  test.use({ viewport: { width: 1280, height: 720 } });

  test('mở trang quên mật khẩu', async ({ page }) => {
    await page.goto('/admin/authentication');
    await page.getByRole('link', { name: 'Forgot Password?' }).click();
    await expect(page).toHaveURL(/forgot_password/);
  });
});
```

| Dòng | Giải thích |
|---|---|
| `{ tag: '@auth' }` | Mọi test bên trong được gắn tag `@auth`. |
| `describe.configure({ retries, timeout })` | Retry & timeout chỉ áp cho nhóm này. |
| `test.use({...})` | Ghi đè option của fixture (viewport) cho nhóm này. |

Kết quả: test pass, report hiện tag `@auth`.

> ⚠️ `mode: 'serial'`: các test trong nhóm chạy **tuần tự, phụ thuộc nhau**; 1 test fail → các test sau bị bỏ qua. Chỉ dùng khi thật cần (xem Mục 10).

### 5.3 Ứng dụng thực tế / Real-world

```ts
// tests/crm/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/LoginPage';

test.describe('CRM › Đăng nhập', { tag: '@crm' }, () => {
  test('đăng nhập hợp lệ vào Dashboard', { tag: '@smoke' }, async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
  });

  test('sai mật khẩu thì ở lại trang đăng nhập', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, `wrong-${Date.now()}`);
    await expect(page).toHaveURL(/authentication/);
    await expect(loginPage.loginButton).toBeVisible();
  });
});
```

❌ **Chưa tốt:** một file `all.spec.ts` 800 dòng, không describe, test tên `login 1`, `login 2`.
✅ **Tốt:** một file = một tính năng; describe = một nhóm hành vi; tiêu đề đọc thành câu.

### 5.4 Best Practices — describe

- Lồng **tối đa 2–3 cấp**; sâu hơn thì tách file.
- Không đặt code hành động (`await page.goto`) **trực tiếp** trong thân `describe` — thân describe chạy lúc **thu thập test** (collection), không phải lúc chạy test. Đặt trong hook hoặc test.

```ts
// ❌ Sai: chạy lúc load file, không có page
test.describe('Bad', () => {
  // await page.goto('/');   ← không thể, describe callback không async và không có page
  const now = Date.now();    // ⚠️ chỉ tính 1 lần khi load file — mọi test dùng chung
});
```

---

## 6. Chia bước rõ ràng với `test.step` / Clear steps with test.step

### 6.1 Kiến thức nền tảng / Foundations

`test.step` giống **mục lục của một công thức nấu ăn**: "Bước 1: sơ chế, Bước 2: ướp, Bước 3: nấu". Khi món hỏng, em biết ngay hỏng ở bước nào. *test.step labels a block of actions so reports show business-level steps.*

| | Comment `// Bước 1` | `test.step('Bước 1', ...)` |
|---|---|---|
| Hiện trong HTML report / trace | ❌ | ✅ |
| Biết lỗi ở bước nào | ❌ | ✅ (report đánh dấu bước đỏ) |
| Đo thời gian từng bước | ❌ | ✅ |
| Trả giá trị | — | ✅ |

### 6.2 Cú pháp / Syntax

```ts
const result = await test.step(title, async (step) => { ...; return value; }, { box?: boolean, timeout?: number });
```

- `title` — tên bước hiển thị.
- `body` — hàm `async`; giá trị `return` trở thành kết quả của `await test.step(...)`.
- `box: true` — khi lỗi, report trỏ tới **dòng gọi step** thay vì dòng bên trong (hữu ích cho helper/POM).
- `timeout` — giới hạn thời gian riêng cho bước.
- Phải **`await`** test.step.

**Ví dụ 1 — Cơ bản:**

```ts
test('đăng nhập theo từng bước', async ({ page }) => {
  await test.step('Mở trang đăng nhập', async () => {
    await page.goto('/admin/authentication');
  });
  await test.step('Nhập thông tin và đăng nhập', async () => {
    await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
    await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
    await page.getByRole('button', { name: 'Login' }).click();
  });
  await test.step('Kiểm tra vào Dashboard', async () => {
    await expect(page).toHaveTitle(/Dashboard/);
  });
});
```

Kết quả trong HTML report:

```text
▸ Before Hooks                                  0.6s
▸ Mở trang đăng nhập                            1.1s
▸ Nhập thông tin và đăng nhập                   1.4s
▸ Kiểm tra vào Dashboard                        0.3s
▸ After Hooks                                   0.2s
```

**Ví dụ 2 — Trả giá trị & lồng nhau / Return value & nesting:**

```ts
test('đếm mục menu', async ({ page }) => {
  // giả sử đã đăng nhập ở beforeEach
  const count = await test.step('Đếm số mục menu trái', async () => {
    return await page.locator('#side-menu > li > a').count();
  });

  await test.step('Kiểm tra menu', async () => {
    await test.step('Có ít nhất 10 mục', async () => {
      expect(count).toBeGreaterThanOrEqual(10);
    });
    await test.step('Có mục Customers', async () => {
      await expect(page.locator('#side-menu').getByRole('link', { name: 'Customers', exact: true })).toBeVisible();
    });
  });
});
```

Kết quả: report hiển thị bước "Kiểm tra menu" có 2 bước con.

**Ví dụ 3 — Step trong POM với `box: true`:**

```ts
// pages/LoginPage.ts (trích)
import { test } from '@playwright/test';

async login(email: string, password: string): Promise<void> {
  await test.step('Đăng nhập CRM', async () => {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }, { box: true });
}
```

Khi đăng nhập lỗi, report báo lỗi ở **dòng gọi `loginPage.login(...)`** trong file test — người đọc hiểu ngay test hỏng ở bước nghiệp vụ nào, không phải lặn vào file POM.

> 📝 Không đưa mật khẩu/email vào **tên bước** — tên bước được in ra report công khai.

### 6.3 Ứng dụng thực tế / Real-world — ❌ vs ✅

```ts
// ❌ Bọc từng dòng → report rối, mất ý nghĩa
await test.step('click', async () => { await page.getByRole('button', { name: 'Login' }).click(); });
await test.step('fill', async () => { await page.getByLabel('Password').fill('x'); });
```

```ts
// ✅ Step = một hành động NGHIỆP VỤ, đặt trong POM
await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);   // step "Đăng nhập CRM"
await dashboard.openCustomers();                                           // step "Mở Customers"
```

### 6.4 Best Practices — step

- Tên bước viết như test case thủ công: động từ + đối tượng ("Tạo khách hàng mới").
- Quên `await test.step(...)` → bước chạy "lơ lửng", lỗi khó hiểu.
- Senior: đặt step trong POM để **mọi test** đều có report đẹp mà không phải viết lại.

---

## 7. Annotations: `skip`, `fixme`, `fail`, `slow`, `only`

### 7.1 Kiến thức nền tảng / Foundations

**Annotation** (chú thích) là **nhãn dán lên test** để nói với runner: "đừng chạy", "đang hỏng", "biết là sẽ fail", "chạy chậm", "chỉ chạy cái này". Giống **biển báo giao thông** cho test runner. *Annotations tell the runner how to treat a test.*

| Annotation | Test có chạy? | Ý nghĩa / Meaning | Kết quả báo cáo |
|---|---|---|---|
| `test.skip` | ❌ | Bỏ qua (không áp dụng, điều kiện không phù hợp) | skipped |
| `test.fixme` | ❌ | Test **đang hỏng**, cần sửa sau | skipped |
| `test.fail` | ✅ | **Mong đợi** test fail (bug đã biết). Nếu pass → báo lỗi | passed (nếu fail đúng như dự đoán) |
| `test.slow` | ✅ | Test chậm → **nhân 3 timeout** | bình thường |
| `test.only` | ✅ chỉ test này | Tập trung debug, bỏ qua mọi test khác | — |

| Dễ nhầm / Confusable | `skip` | `fixme` | `fail` |
|---|---|---|---|
| Có chạy | Không | Không | **Có** |
| Dùng khi | Test không phù hợp hoàn cảnh (browser, OS, môi trường) | Test đang lỗi / flaky, chưa sửa | App có **bug đã biết**; test đúng nhưng app sai |
| Khi bug được sửa | — | Bỏ fixme | Test **"pass bất ngờ"** → runner báo `Expected to fail, but passed` → nhắc em gỡ `fail` |

### 7.2 Cú pháp / Syntax

```ts
// 1) Dạng khai báo — thay cho test(...)
test.skip('tiêu đề', async ({ page }) => { /* ... */ });
test.fixme('tiêu đề', async ({ page }) => { /* ... */ });
test.fail('tiêu đề', async ({ page }) => { /* ... */ });
test.only('tiêu đề', async ({ page }) => { /* ... */ });

// 2) Dạng gọi bên trong test (có/không điều kiện)
test('x', async ({ page, browserName }) => {
  test.skip(browserName === 'webkit', 'Chưa hỗ trợ WebKit');
  test.fixme(process.env.ENV === 'staging', 'Lỗi môi trường staging');
  test.fail(browserName === 'firefox', 'Bug JIRA-456 trên Firefox');
  test.slow();
});

// 3) Dạng áp cho cả file / describe (đặt ở cấp file/describe, nhận callback fixtures)
test.skip(({ browserName }) => browserName !== 'chromium', 'Chỉ chạy Chromium');

// 4) Cho cả nhóm
test.describe.skip('Nhóm tạm tắt', () => { /* ... */ });
test.describe.only('Chỉ chạy nhóm này', () => { /* ... */ });
```

**Ví dụ 1 — skip có điều kiện:**

```ts
test('chụp toàn trang Dashboard', async ({ page, browserName }) => {
  test.skip(browserName !== 'chromium', 'Ảnh baseline chỉ có cho Chromium');
  // ...
});
```

Kết quả chạy 3 project:

```text
  ✓  1 [chromium] › ... › chụp toàn trang Dashboard (2.1s)
  -  2 [firefox]  › ... › chụp toàn trang Dashboard
  -  3 [webkit]   › ... › chụp toàn trang Dashboard
  2 skipped
  1 passed
```

**Ví dụ 2 — fail cho bug đã biết:**

```ts
test.fail('Remember me phải được tick sẵn (bug DEMO-1)', async ({ page }) => {
  await page.goto('/admin/authentication');
  await expect(page.getByRole('checkbox', { name: 'Remember me' })).toBeChecked({ timeout: 2_000 });
});
```

- Checkbox thực tế **không** tick sẵn → assertion fail → vì có `test.fail`, kết quả = **passed** (đúng dự đoán).
- Nếu một ngày app đổi thành tick sẵn → assertion pass → runner báo **fail**: `Expected to fail, but passed.` → nhắc em gỡ `test.fail`.

**Ví dụ 3 — slow, fixme, annotation tuỳ chỉnh:**

```ts
test('xuất báo cáo lớn', {
  annotation: [
    { type: 'issue', description: 'https://jira.example.com/browse/CRM-789' },
    { type: 'owner', description: 'team-qa-crm' },
  ],
}, async ({ page }) => {
  test.slow();                                 // 30s → 90s
  // ...
});

test.fixme('import khách hàng từ Excel', async ({ page }) => {
  // Locator thay đổi sau bản cập nhật; sẽ sửa ở sprint sau
});
```

Kết quả: `xuất báo cáo lớn` chạy với timeout 90 s; report hiển thị 2 annotation `issue`, `owner` (link bấm được); `import khách hàng từ Excel` hiện **skipped** kèm nhãn `fixme`.

**`test.only` và `forbidOnly`:**

```ts
test.only('đang debug test này', async ({ page }) => { /* ... */ });
```

Ở local: chỉ test này chạy. Trên CI (với `forbidOnly: !!process.env.CI`), runner dừng với lỗi kiểu:

```text
Error: item focused with '.only' is not allowed due to the '--forbid-only' CLI flag: "tests\crm\login.spec.ts:12:6 › đang debug test này"
```

### 7.3 Ứng dụng thực tế / Real-world — ❌ vs ✅

```ts
// ❌ Comment cả test để "tắt" — không ai nhớ bật lại, report không thấy
// test('xoá khách hàng', async ({ page }) => { ... });

// ❌ skip không lý do
test.skip('xoá khách hàng', async ({ page }) => { /* ... */ });
```

```ts
// ✅ fixme có lý do + link ticket → hiện rõ trong report, dễ truy vết
test('xoá khách hàng', {
  annotation: { type: 'issue', description: 'https://jira.example.com/browse/CRM-101' },
}, async ({ page }) => {
  test.fixme(true, 'Nút Delete đổi vị trí sau bản 3.2 — CRM-101');
  // ...
});
```

### 7.4 Best Practices — annotations

- **Luôn ghi lý do** (tham số `description`).
- `test.only` không bao giờ được commit — `forbidOnly` trên CI là lưới an toàn; thêm ESLint `playwright/no-focused-test`.
- Định kỳ rà soát `fixme`/`fail` — Senior xem số lượng test skip như **chỉ số nợ kỹ thuật**.
- Phân biệt `test.slow()` (chậm hợp lý) với test chậm vì `waitForTimeout` (lỗi thiết kế).

---

## 8. Hooks và thứ tự chạy / Hooks & execution order

### 8.1 Kiến thức nền tảng / Foundations

**Hook** là đoạn code runner **tự gọi** vào những thời điểm cố định quanh test. Ví dụ đời thường: trước **mỗi** tiết học lớp trưởng lau bảng (`beforeEach`), sau mỗi tiết tắt máy chiếu (`afterEach`), **đầu buổi** mở cửa lớp một lần (`beforeAll`), **cuối buổi** khoá cửa (`afterAll`). *Hooks are callbacks the runner invokes before/after tests.*

| Hook | Chạy khi nào | Số lần | Fixtures dùng được |
|---|---|---|---|
| `beforeAll` | Trước test đầu tiên của nhóm, **trong mỗi worker** | 1 lần / worker / nhóm | Chỉ **worker-scoped** (`browser`, `browserName`, `playwright`) — xem ghi chú |
| `beforeEach` | Trước **mỗi** test | = số test | Mọi fixture (`page`, `context`...) |
| `afterEach` | Sau **mỗi** test (kể cả khi fail) | = số test | Mọi fixture + `testInfo.status` |
| `afterAll` | Sau test cuối của nhóm trong worker | 1 lần / worker / nhóm | Chỉ worker-scoped |

> Ghi chú: `request` là fixture **test-scoped**, nên trong `beforeAll` muốn gọi API phải tự tạo: `const api = await playwright.request.newContext()` (fixture `playwright` là worker-scoped).

**Hook vs fixture:** hook đơn giản, phạm vi trong file/describe; **fixture** (Bài 10) tái sử dụng được giữa nhiều file, có setup + teardown trong một chỗ. Người mới bắt đầu với hook, Senior chuyển logic dùng chung sang fixture.

### 8.2 Cú pháp / Syntax

```ts
test.beforeAll(async ({ browser }, workerInfo) => { /* ... */ });
test.beforeEach(async ({ page }, testInfo) => { /* ... */ });
test.afterEach(async ({ page }, testInfo) => { /* ... */ });
test.afterAll(async ({ browser }, workerInfo) => { /* ... */ });

// Có tiêu đề (hiện trong report) / with a title
test.beforeEach('Mở trang đăng nhập', async ({ page }) => { /* ... */ });
```

- Hook ở **cấp file** → áp cho mọi test trong file.
- Hook trong **describe** → chỉ áp cho test trong describe đó.
- Có thể khai báo nhiều hook cùng loại; chạy theo thứ tự khai báo.

**Ví dụ 1 — Thứ tự cơ bản:**

```ts
import { test } from '@playwright/test';

test.describe.configure({ mode: 'serial' });   // ép chạy tuần tự trong 1 worker để log dễ đọc

test.beforeAll(() => console.log('1. beforeAll'));
test.beforeEach(({}, testInfo) => console.log(`2. beforeEach → ${testInfo.title}`));
test.afterEach(({}, testInfo) => console.log(`4. afterEach  → ${testInfo.title}`));
test.afterAll(() => console.log('5. afterAll'));

test('A', () => console.log('3. test A'));
test('B', () => console.log('3. test B'));
```

Kết quả (1 worker):

```text
1. beforeAll
2. beforeEach → A
3. test A
4. afterEach  → A
2. beforeEach → B
3. test B
4. afterEach  → B
5. afterAll
```

> `({}, testInfo)` — tham số đầu là object fixtures (không dùng fixture nào nên để `{}`), tham số thứ hai là `testInfo`.

**Ví dụ 2 — Hooks lồng nhau / Nested hooks:**

```ts
test.beforeEach(() => console.log('file  beforeEach'));
test.afterEach(() => console.log('file  afterEach'));

test.describe('Customers', () => {
  test.beforeEach(() => console.log('  describe beforeEach'));
  test.afterEach(() => console.log('  describe afterEach'));

  test('xem danh sách', () => console.log('    TEST'));
});
```

Kết quả:

```text
file  beforeEach
  describe beforeEach
    TEST
  describe afterEach
file  afterEach
```

Quy tắc: **before** chạy từ **ngoài vào trong**, **after** chạy từ **trong ra ngoài** (như mở/đóng các hộp lồng nhau).

**Ví dụ 3 — Hooks + fixtures + timeout:**

```text
Thứ tự đầy đủ cho một test / Full order for one test:
  [worker-scoped fixtures: browser]   (chỉ lần đầu trong worker)
  beforeAll hooks                     (chỉ lần đầu trong worker cho nhóm này)
  [test-scoped fixtures: context → page]
  beforeEach hooks (ngoài → trong)
  TEST BODY
  afterEach hooks (trong → ngoài)     (vẫn chạy khi test fail)
  [teardown fixtures: page → context]
  afterAll hooks                      (sau test cuối của nhóm trong worker)
```

- `beforeEach` + test + `afterEach` **dùng chung** `timeout` của test (30 s).
- `beforeAll` / `afterAll` có timeout **riêng** (mặc định bằng test timeout).
- Nếu `beforeEach` fail → test bị đánh fail, `afterEach` **vẫn chạy**.
- Nếu `beforeAll` fail → mọi test trong nhóm bị bỏ qua (không chạy).

### 8.3 Ứng dụng thực tế / Real-world

```ts
test.describe('CRM › Customers', () => {
  test.beforeEach('Đăng nhập', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
  });

  test('mở danh sách khách hàng', async ({ page }) => {
    await page.goto('/admin/clients');
    await expect(page.locator('#clients')).toBeVisible();
  });

  test('mở form tạo khách hàng', async ({ page }) => {
    await page.goto('/admin/clients');
    await page.getByRole('link', { name: 'New Customer' }).click();
    await expect(page.getByLabel('Company')).toBeVisible();
  });
});
```

> 💡 Đăng nhập qua UI trước **mỗi** test tốn thời gian. Bài 11 sẽ dùng **`storageState`** (lưu cookie sau 1 lần đăng nhập) để bỏ bước này.

### 8.4 Best Practices — hooks

| Lỗi / Mistake | Sửa / Fix |
|---|---|
| Đặt `expect` chính của test vào `beforeEach` | Hook chỉ **chuẩn bị**; kiểm tra nghiệp vụ nằm trong test |
| Gán biến dùng chung bị test sửa (`let customerName` rồi test A đổi) | Mỗi test tự tạo dữ liệu riêng |
| Dọn dữ liệu (cleanup) ở cuối test body | Đặt cleanup ở `afterEach` → vẫn chạy khi test fail |
| Hook quá dài, nhiều file copy y hệt | Chuyển sang **fixture** (Bài 10) |

---

## 9. Thực hành Hooks trên trang đăng nhập CRM / Hooks practice on the CRM login page

### 9.1 Kiến thức nền tảng / Foundations

Hai nhu cầu rất thực tế:
1. **Gom `page.goto`** — mọi test đăng nhập đều bắt đầu ở `/admin/authentication` → viết 1 lần trong `beforeEach` (nguyên tắc **DRY — Don't Repeat Yourself**).
2. **Ghi nhận khi test lỗi** — test fail lúc 2 giờ sáng trên CI, không ai ngồi xem → cần **bằng chứng** (screenshot, URL, log) đính kèm vào report qua `afterEach` + `testInfo`.

**`testInfo.status` vs `testInfo.expectedStatus`:**

| Thuộc tính | Giá trị | Ý nghĩa |
|---|---|---|
| `status` | `'passed' \| 'failed' \| 'timedOut' \| 'skipped' \| 'interrupted'` | Kết quả **thực tế** (đọc trong `afterEach`) |
| `expectedStatus` | thường `'passed'`; `'failed'` nếu `test.fail`; `'skipped'` nếu skip | Kết quả **mong đợi** |
| Điều kiện "test lỗi thật" | `status !== expectedStatus` | Đúng cả với `test.fail` |

Các API hữu ích khác: `testInfo.title`, `testInfo.titlePath`, `testInfo.retry`, `testInfo.duration`, `testInfo.error?.message`, `testInfo.attach(name, { body | path, contentType })`, `testInfo.outputPath(file)`.

| So sánh / Compare | `screenshot: 'only-on-failure'` (config) | `afterEach` + `testInfo.attach` |
|---|---|---|
| Công sức | 1 dòng | Vài dòng |
| Tuỳ biến | Không | ✅ Tên file, fullPage, thêm URL/console log/HTML |
| Khi nào | Mặc định nên bật | Cần thêm bằng chứng riêng |

### 9.2 Cú pháp / Syntax

```ts
await testInfo.attach('tên-hiển-thị', { body: Buffer | string, contentType: 'image/png' | 'text/plain' | ... });
await testInfo.attach('tên-hiển-thị', { path: 'đường/dẫn/file', contentType: '...' });
```

**Ví dụ 1 — Gom `page.goto`:**

```ts
import { test, expect } from '@playwright/test';

test.describe('CRM Login page', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/admin/authentication');
  });

  test('có heading Login', async ({ page }) => {
    await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
  });

  test('Remember me chưa được tick', async ({ page }) => {
    await expect(page.getByRole('checkbox', { name: 'Remember me' })).not.toBeChecked();
  });
});
```

Kết quả: 2 passed; mỗi test có `page` riêng nhưng đều đã ở trang đăng nhập.

**Ví dụ 2 — Log trạng thái sau mỗi test:**

```ts
test.afterEach(async ({ page }, testInfo) => {
  console.log(`[${testInfo.status}] ${testInfo.title} — ${testInfo.duration}ms — URL: ${page.url()}`);
});
```

Kết quả terminal:

```text
[passed] có heading Login — 812ms — URL: https://crm.anhtester.com/admin/authentication
[passed] Remember me chưa được tick — 640ms — URL: https://crm.anhtester.com/admin/authentication
```

**Ví dụ 3 — Đính kèm screenshot + thông tin khi lỗi:**

```ts
test.afterEach(async ({ page }, testInfo) => {
  if (testInfo.status !== testInfo.expectedStatus) {
    const screenshot = await page.screenshot({ fullPage: true });
    await testInfo.attach('screenshot-khi-loi', { body: screenshot, contentType: 'image/png' });
    await testInfo.attach('url-khi-loi', { body: page.url(), contentType: 'text/plain' });
  }
});
```

| Dòng | Giải thích |
|---|---|
| `status !== expectedStatus` | Chỉ xử lý khi kết quả khác mong đợi (lỗi thật). |
| `page.screenshot({ fullPage: true })` | Chụp **toàn trang**, trả `Buffer`. |
| `testInfo.attach(..., { body, contentType })` | Gắn vào report; HTML report hiển thị ảnh trong mục **Attachments**. |
| attach URL | Văn bản nhỏ giúp biết test kẹt ở trang nào. |

Kết quả khi test fail: terminal in `attachment #1: screenshot-khi-loi (image/png)`, `attachment #2: url-khi-loi (text/plain)`; HTML report hiển thị ảnh và URL.

### 9.3 Ứng dụng thực tế hoàn chỉnh (POM) / Full real-world example

```ts
// tests/crm/login-hooks.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/LoginPage';

test.describe('CRM › Đăng nhập (hooks)', { tag: '@crm' }, () => {
  let loginPage: LoginPage;

  test.beforeEach('Mở trang đăng nhập', async ({ page }) => {
    loginPage = new LoginPage(page);
    await loginPage.goto();
  });

  test.afterEach('Thu thập bằng chứng khi lỗi', async ({ page }, testInfo) => {
    if (testInfo.status === testInfo.expectedStatus) return;

    await testInfo.attach('screenshot-khi-loi', {
      body: await page.screenshot({ fullPage: true }),
      contentType: 'image/png',
    });
    await testInfo.attach('thong-tin-loi', {
      body: JSON.stringify(
        { test: testInfo.titlePath.join(' › '), status: testInfo.status, retry: testInfo.retry, url: page.url() },
        null, 2,
      ),
      contentType: 'application/json',
    });
  });

  test('đăng nhập hợp lệ', { tag: '@smoke' }, async ({ page }) => {
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
    await expect(page).toHaveTitle(/Dashboard/);
  });

  test('mật khẩu sai bị từ chối', async ({ page }) => {
    await loginPage.login(process.env.CRM_USER!, `sai-${Date.now()}`);
    await expect(page).toHaveURL(/authentication/);
  });

  test('link quên mật khẩu hoạt động', async ({ page }) => {
    await loginPage.forgotPasswordLink.click();
    await expect(page).toHaveURL(/\/admin\/authentication\/forgot_password/);
  });
});
```

| Điểm chính | Giải thích |
|---|---|
| `let loginPage: LoginPage;` | Khai báo ngoài để mọi test dùng; **gán lại** trong `beforeEach` nên mỗi test có object mới gắn với `page` mới — an toàn. |
| Hook có tiêu đề | Report hiện "Mở trang đăng nhập", "Thu thập bằng chứng khi lỗi" thay vì "beforeEach hook". |
| `return` sớm | Đọc dễ hơn `if` lồng. |
| JSON thông tin lỗi | Người xem report biết test, lần retry, URL khi fail. |

❌ **Chưa tốt:**

```ts
test('đăng nhập', async ({ page }) => {
  try {
    await page.goto('/admin/authentication');
    // ...
  } catch (e) {
    await page.screenshot({ path: 'loi.png' });   // ❌ ghi đè cùng 1 file, không gắn vào report
    // ❌ nuốt lỗi → test XANH dù đã hỏng!
  }
});
```

✅ **Tốt:** dùng `afterEach` + `testInfo.attach` (hoặc `screenshot: 'only-on-failure'`) — không `try/catch` nuốt lỗi, mỗi test có file riêng trong `test-results/`.

### 9.4 Best Practices

- Không chụp screenshot khi test **pass** (tốn dung lượng, làm chậm).
- Dùng `testInfo.outputPath('ten.png')` nếu cần ghi file — đường dẫn riêng cho từng test/retry, không ghi đè.
- Không attach dữ liệu nhạy cảm (mật khẩu, token) vào report.
- `page.screenshot()` trong `afterEach` có thể fail nếu trang đã đóng/crash — Senior bọc `try/catch` **chỉ trong hook** để không che lỗi gốc của test.

---

## 10. `beforeAll` chạy theo từng worker và vì sao không dùng chung `page` / beforeAll per worker & no shared page

### 10.1 Kiến thức nền tảng / Foundations

**Worker** = một **tiến trình Node.js riêng** chạy test, có trình duyệt riêng. 4 worker giống **4 quầy thu ngân** phục vụ song song; mỗi quầy có két tiền riêng, **không chia sẻ biến** với quầy khác. *A worker is a separate OS process; workers share no memory.*

Hệ quả quan trọng:
1. `beforeAll` chạy **một lần cho mỗi worker** (không phải một lần cho cả lần chạy).
2. Khi một test **fail**, Playwright **bỏ worker đó** và tạo worker mới → `beforeAll` **chạy lại**.
3. Với `fullyParallel: true`, các test trong cùng file có thể rơi vào worker khác nhau → `beforeAll` chạy ở **nhiều** worker.

```text
fullyParallel: true, workers: 3, file có test A B C D

Worker 0: beforeAll → A → C → afterAll
Worker 1: beforeAll → B → afterAll
Worker 2: beforeAll → D → afterAll
→ beforeAll chạy 3 lần!
```

| Muốn chạy "đúng 1 lần cho cả lần chạy" | Dùng |
|---|---|
| Đăng nhập lưu session, seed dữ liệu | **Project setup** (dependencies) hoặc `globalSetup` — Bài 11 |
| Một lần mỗi worker (tạo API client, mở kết nối DB) | `beforeAll` / worker fixture |

### 10.2 Vì sao không dùng chung `page` / Why not share `page`

- Fixture `page` là **test-scoped**: tạo mới cho mỗi test, đóng khi test xong. Trong `beforeAll` **không có** test nào → Playwright cấm:

```ts
// ❌
test.beforeAll(async ({ page }) => { await page.goto('/'); });
```

```text
Error: "context" and "page" fixtures are not supported in "beforeAll" since they are created on a per-test basis.
If you would like to reuse a single page between tests, create context manually with browser.newContext(). See https://aka.ms/playwright/reuse-page for proper usage.
```

- Cho dù tự tạo page dùng chung, các test sẽ **phụ thuộc nhau**: test A đăng xuất → test B hỏng; test A để lại bộ lọc → test B thấy dữ liệu sai; không chạy song song được; retry 1 test phải chạy lại cả chuỗi. Đây là nguồn **flaky** số 1.

| | Page riêng mỗi test (mặc định) | Page dùng chung |
|---|---|---|
| Độc lập (isolation) | ✅ | ❌ |
| Chạy song song | ✅ | ❌ phải `serial` |
| Retry 1 test | ✅ | ❌ |
| Tốc độ | Chậm hơn chút (đăng nhập lại) → giải bằng `storageState` | Nhanh hơn nhưng rủi ro |

### 10.3 Cú pháp & ví dụ / Syntax & examples

**Ví dụ 1 — Quan sát `beforeAll` theo worker:**

```ts
import { test } from '@playwright/test';

test.describe.configure({ mode: 'parallel' });

test.beforeAll(async ({}, workerInfo) => {
  console.log(`beforeAll trong worker #${workerInfo.workerIndex}`);
});

for (const name of ['A', 'B', 'C', 'D']) {
  test(`test ${name}`, async ({}, testInfo) => {
    console.log(`  test ${name} chạy ở worker #${testInfo.workerIndex}`);
  });
}
```

Kết quả với `--workers=2` (thứ tự có thể khác):

```text
beforeAll trong worker #0
  test A chạy ở worker #0
beforeAll trong worker #1
  test B chạy ở worker #1
  test C chạy ở worker #0
  test D chạy ở worker #1
```

**Ví dụ 2 — Worker restart sau khi fail:**

```ts
test.describe.configure({ mode: 'default' });   // tuần tự trong 1 worker

test.beforeAll(async ({}, workerInfo) => console.log(`beforeAll #${workerInfo.workerIndex}`));
test('1', async () => {});
test('2', async () => { expect(1).toBe(2); });  // fail
test('3', async () => {});
```

Kết quả (`--workers=1`):

```text
beforeAll #0
  ✓ 1
  ✘ 2
beforeAll #1        ← worker mới sau khi test 2 fail
  ✓ 3
```

(Nhớ `import { test, expect } from '@playwright/test'`.)

**Ví dụ 3 — Khi thật sự cần chuỗi bước dùng chung page (serial):**

```ts
import { test, expect, type Page } from '@playwright/test';

test.describe.configure({ mode: 'serial' });

let page: Page;

test.beforeAll(async ({ browser }) => {
  page = await browser.newPage({ baseURL: process.env.CRM_URL ?? 'https://crm.anhtester.com' });
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle(/Dashboard/);
});

test.afterAll(async () => {
  await page.close();                      // tự tạo thì tự đóng
});

test('bước 1: mở Customers', async () => {
  await page.goto('/admin/clients');
  await expect(page.locator('#clients')).toBeVisible();
});

test('bước 2: mở form New Customer', async () => {
  await page.getByRole('link', { name: 'New Customer' }).click();
  await expect(page.getByLabel('Company')).toBeVisible();
});
```

| Dòng | Giải thích |
|---|---|
| `mode: 'serial'` | Bắt buộc: các test chạy tuần tự trong **một** worker; 1 test fail → test sau bị skip. |
| `browser.newPage({ baseURL })` | `browser` là worker-scoped nên dùng được trong `beforeAll`. Page tự tạo không phải fixture, nên truyền rõ `baseURL` cho chắc chắn đường dẫn tương đối `'/admin/...'` hoạt động. |
| `afterAll` đóng page | Tránh rò rỉ tài nguyên. |

⚠️ Đây là **ngoại lệ**, không phải mặc định. Bước 2 phụ thuộc bước 1 → không chạy riêng được bước 2.

### 10.4 Ứng dụng thực tế / Real-world — ❌ vs ✅

```ts
// ❌ Đăng nhập 1 lần trong beforeAll rồi chia sẻ page cho 20 test song song → lỗi/flaky
```

```ts
// ✅ beforeAll dùng cho việc worker-level KHÔNG phải UI: ví dụ kiểm tra API Book sẵn sàng
import { test, expect } from '@playwright/test';

test.beforeAll(async ({ playwright }) => {
  const api = await playwright.request.newContext({ baseURL: 'https://book.anhtester.com' });
  const res = await api.get('/api/book?limit=1');
  expect(res.ok(), 'API Book phải hoạt động trước khi chạy test').toBeTruthy();
  await api.dispose();
});
```

✅ Cho đăng nhập: dùng **setup project + `storageState`** (Bài 11) → đăng nhập 1 lần, mọi test có page riêng nhưng đã đăng nhập.

### 10.5 Best Practices

- `beforeAll` chỉ cho tài nguyên **đọc / dùng chung an toàn**, không cho trạng thái UI.
- Đừng giả định "beforeAll chạy 1 lần" — dữ liệu tạo trong `beforeAll` phải **duy nhất theo worker** (vd. tên `Cty-${workerInfo.workerIndex}-${Date.now()}`) và được dọn ở `afterAll`.
- Senior luôn hỏi: *"Test này chạy một mình (`file:line`) có pass không? Chạy song song 8 worker có pass không?"*

---

## 11. Gắn Tags cho test, xem và lọc trong HTML Report / Tagging tests

### 11.1 Kiến thức nền tảng / Foundations

**Tag** là **nhãn phân loại** như hashtag mạng xã hội: `@smoke` (kiểm tra nhanh sau deploy), `@regression` (hồi quy đầy đủ), `@crm`, `@slow`... Nhờ tag, em chạy đúng **tập con** test cần thiết. *Tags categorise tests so you can run/filter subsets.*

| Tag vs annotation | Tag | Annotation |
|---|---|---|
| Mục đích | **Phân loại, lọc chạy** | **Mô tả / thay đổi cách chạy** (skip, issue link) |
| Lọc bằng `--grep` | ✅ | ❌ |
| Hiển thị report | Nhãn màu, bấm để lọc | Dòng `type: description` |

Bộ tag gợi ý cho khoá học / *Suggested tag set*:

| Tag | Ý nghĩa | Khi chạy |
|---|---|---|
| `@smoke` | Luồng sống còn (đăng nhập, mở trang chính) | Mỗi lần deploy, < 5 phút |
| `@regression` | Toàn bộ hồi quy | Hằng đêm |
| `@crm`, `@book` | Theo hệ thống | Khi sửa hệ thống đó |
| `@slow` | Test chậm | Loại khỏi lần chạy nhanh |
| `@flaky` | Đang theo dõi | Tách riêng để điều tra |

### 11.2 Cú pháp / Syntax

```ts
// (1) Tag trong details (khuyến nghị, từ v1.42)
test('tiêu đề', { tag: '@smoke' }, async ({ page }) => {});
test('tiêu đề', { tag: ['@smoke', '@crm'] }, async ({ page }) => {});

// (2) Tag cho cả describe
test.describe('Nhóm', { tag: '@crm' }, () => { /* mọi test kế thừa @crm */ });

// (3) Tag trong tiêu đề (cách cũ, vẫn hoạt động)
test('đăng nhập thành công @smoke @crm', async ({ page }) => {});
```

- Tag **phải bắt đầu bằng `@`**.
- Cả hai cách đều được `--grep` và HTML report nhận diện; `testInfo.tags` trả về mảng tag (gồm cả tag kế thừa từ describe).

**Ví dụ 1 — Tag đơn:**

```ts
test('trang đăng nhập hiển thị', { tag: '@smoke' }, async ({ page }) => {
  await page.goto('/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
});
```

Kết quả `list` reporter:

```text
  ✓  1 [chromium] › tests\crm\login.spec.ts:3:5 › trang đăng nhập hiển thị @smoke (1.3s)
```

**Ví dụ 2 — Describe + nhiều tag + đọc `testInfo.tags`:**

```ts
test.describe('CRM › Customers', { tag: ['@crm', '@regression'] }, () => {
  test('bảng khách hàng hiển thị', { tag: '@smoke' }, async ({ page }, testInfo) => {
    console.log(testInfo.tags);   // [ '@crm', '@regression', '@smoke' ]
    // ... (đăng nhập rồi mở /admin/clients)
  });
});
```

**Ví dụ 3 — Tag trong tiêu đề vs details:**

```ts
test('tìm khách hàng theo tên @regression', async ({ page }) => { /* ... */ });       // cũ
test('tìm khách hàng theo tên', { tag: '@regression' }, async ({ page }) => { /* */ }); // mới ✅
```

Cả hai đều được `--grep @regression` chọn. Cách mới giữ tiêu đề sạch và dễ đổi tag.

### 11.3 Xem và lọc tag trong HTML Report / In the HTML report

1. Chạy test → `npx playwright show-report`.
2. Mỗi test hiện các **nhãn tag màu** cạnh tiêu đề.
3. **Bấm vào một nhãn** (ví dụ `@smoke`) → ô tìm kiếm tự điền `@smoke` → chỉ còn test mang tag đó.
4. Kết hợp bộ lọc trong ô tìm kiếm: `@smoke s:failed` (test smoke bị fail), `@crm p:chromium`.

```text
Search: [ @smoke s:failed ]
▼ crm\login.spec.ts
  ✘ CRM › Đăng nhập › đăng nhập hợp lệ   @crm @smoke   chromium   6.2s
```

### 11.4 Ứng dụng thực tế / Real-world — ❌ vs ✅

```ts
// ❌ Tag lộn xộn, không thống nhất
test('login @Smoke', ...);           // hoa/thường lẫn lộn → grep @smoke không khớp
test('login smoke', ...);            // thiếu @ → không phải tag
test('x', { tag: 'smoke' }, ...);    // ❌ lỗi: tag phải bắt đầu bằng "@"
```

```ts
// ✅ Bộ tag thống nhất, khai báo một chỗ
// tests/tags.ts
export const TAG = {
  smoke: '@smoke',
  regression: '@regression',
  crm: '@crm',
  book: '@book',
  slow: '@slow',
} as const;

// tests/crm/login.spec.ts
import { TAG } from '../tags';
test.describe('CRM › Đăng nhập', { tag: TAG.crm }, () => {
  test('đăng nhập hợp lệ', { tag: [TAG.smoke, TAG.regression] }, async ({ page }) => { /* ... */ });
});
```

**Vì sao:** hằng số `as const` (Bài 7) giúp gõ sai là TypeScript báo ngay; tag thống nhất → lọc chính xác trên CI.

### 11.5 Best Practices — tags

- Viết thường, ngắn, có quy ước trong README team.
- Đừng gắn `@smoke` cho mọi test — smoke phải **nhỏ & nhanh**.
- Tag theo **mục đích chạy**, không lặp lại thông tin đã có trong đường dẫn file (nếu đã có thư mục `crm/`, có thể không cần `@crm` — tuỳ quy ước team).

---

## 12. Chọn test để chạy: `--grep`, `--grep-invert`, `--list`, npm scripts / Selecting tests to run

### 12.1 Kiến thức nền tảng / Foundations

`--grep` giống **ô tìm kiếm** của runner: nhận một **biểu thức chính quy (regular expression, regex)** và chỉ chạy test khớp. `--grep-invert` là **ngược lại**: loại bỏ test khớp. `--list` là **"xem trước"**: in danh sách test sẽ chạy mà **không chạy**.

Chuỗi mà `--grep` so khớp gồm: **tên project + tên file + tiêu đề describe + tiêu đề test + tags**, nối bằng dấu cách, ví dụ:

```text
chromium crm\login.spec.ts CRM › Đăng nhập đăng nhập hợp lệ @crm @smoke
```

⚠️ Vì có cả tên file, `--grep login` sẽ chọn **mọi test trong `login.spec.ts`**, không chỉ test có chữ "login" trong tiêu đề.

| Cách chọn / Selector | Ví dụ | Dựa trên |
|---|---|---|
| Đường dẫn file | `npx playwright test tests/crm` | File/thư mục |
| `file:line` | `login.spec.ts:20` | Vị trí |
| `--grep` | `--grep @smoke` | Regex trên tiêu đề + tag |
| `--grep-invert` | `--grep-invert @slow` | Regex (loại trừ) |
| `--project` | `--project=chromium` | Project |
| `--last-failed` | | Kết quả lần trước |

### 12.2 Cú pháp / Syntax

```powershell
npx playwright test --grep @smoke                         # 1. chỉ test có @smoke
npx playwright test -g "đăng nhập"                        # 2. -g là viết tắt
npx playwright test --grep-invert @slow                   # 3. tất cả trừ @slow
npx playwright test --grep @regression --grep-invert @slow  # 4. regression nhưng bỏ slow
npx playwright test --grep "(?=.*@crm)(?=.*@smoke)"       # 5. VÀ (AND): có cả @crm lẫn @smoke
npx playwright test --list                                # 6. liệt kê, không chạy
npx playwright test --grep @smoke --list                  # 7. xem trước tập smoke
```

| # | Giải thích |
|---|---|
| 1 | Regex `@smoke` khớp chuỗi chứa `@smoke`. |
| 2 | Có dấu cách → bọc trong ngoặc kép. |
| 3 | Bỏ mọi test có `@slow`. |
| 4 | Kết hợp: chọn trước, loại sau. |
| 5 | **Lookahead** `(?=.*X)` = "phía sau có X" — hai lookahead = điều kiện VÀ. |
| 6–7 | Luôn `--list` trước khi chạy bộ lớn để chắc chọn đúng. |

**HOẶC (OR):** regex `@smoke|@critical`. ⚠️ Ký tự `|` là **pipe** trong cmd/PowerShell — trên Windows, `npx` thực chất là file `npx.cmd`, chuỗi có `|` có thể bị cmd hiểu nhầm thành pipe. Cách an toàn:

```powershell
# PowerShell: dùng --% (stop-parsing) để truyền nguyên văn
npx --% playwright test --grep "@smoke|@critical"
```

hoặc đặt trong **npm script** (xem 12.3) — cách được khuyến nghị.

**Ví dụ 1 — `--list`:**

```text
PS> npx playwright test --list --project=chromium
Listing tests:
  [chromium] › crm\login.spec.ts:6:7 › CRM › Đăng nhập › đăng nhập hợp lệ @crm @smoke
  [chromium] › crm\login.spec.ts:12:7 › CRM › Đăng nhập › mật khẩu sai bị từ chối @crm
  [chromium] › crm\customers.spec.ts:8:7 › CRM › Customers › bảng khách hàng hiển thị @crm @regression @smoke
  [chromium] › crm\customers.spec.ts:15:7 › CRM › Customers › xuất báo cáo @crm @regression @slow
Total: 4 tests in 2 files
```

**Ví dụ 2 — `--grep @smoke --list`:**

```text
Listing tests:
  [chromium] › crm\login.spec.ts:6:7 › CRM › Đăng nhập › đăng nhập hợp lệ @crm @smoke
  [chromium] › crm\customers.spec.ts:8:7 › CRM › Customers › bảng khách hàng hiển thị @crm @regression @smoke
Total: 2 tests in 2 files
```

**Ví dụ 3 — `--grep @regression --grep-invert @slow --list`:**

```text
Listing tests:
  [chromium] › crm\customers.spec.ts:8:7 › CRM › Customers › bảng khách hàng hiển thị @crm @regression @smoke
Total: 1 test in 1 file
```

### 12.3 npm scripts

Gõ lệnh dài mỗi ngày dễ sai → đặt **npm scripts** trong `package.json`:

```json
{
  "scripts": {
    "test": "playwright test",
    "test:smoke": "playwright test --grep @smoke",
    "test:regression": "playwright test --grep @regression --grep-invert @slow",
    "test:crm": "playwright test --grep @crm",
    "test:critical": "playwright test --grep \"@smoke|@critical\"",
    "test:list": "playwright test --list",
    "test:ui": "playwright test --ui",
    "report": "playwright show-report"
  }
}
```

| Script | Giải thích |
|---|---|
| `test:smoke` | `npm run test:smoke` → chạy smoke. Trong script không cần `npx` (npm tự tìm trong `node_modules/.bin`). |
| `test:regression` | Kết hợp grep + grep-invert. |
| `test:critical` | Regex OR bọc trong `\"...\"` (dấu nháy kép escape trong JSON) → cmd của Windows không hiểu `\|` là pipe. **Không dùng nháy đơn** `'...'` — cmd không hiểu nháy đơn. |
| `report` | Mở HTML report. |

**Truyền thêm tham số** qua `--`:

```powershell
npm run test:smoke -- --project=chromium --headed
npm run test:smoke -- --list
```

Kết quả: npm nối `--project=chromium --headed` vào sau lệnh của script.

**Cấu hình grep trong config / grep in config** (cho từng project):

```ts
// playwright.config.ts (trích)
projects: [
  { name: 'smoke', grep: /@smoke/, use: { ...devices['Desktop Chrome'] } },
  { name: 'full', grepInvert: /@slow/, use: { ...devices['Desktop Chrome'] } },
],
```

→ `npx playwright test --project=smoke`.

### 12.4 Ứng dụng thực tế / Real-world — ❌ vs ✅

❌ **Chưa tốt:** mỗi người gõ lệnh khác nhau, CI dùng `--grep smoke` (thiếu `@` → khớp cả test có chữ "smoke" trong tên/tên file), không ai chạy `--list` trước.

✅ **Tốt:** CI và người đều gọi cùng `npm run test:smoke`; tag luôn có `@`; khi thêm tag mới, chạy `npm run test:list -- --grep @newtag` kiểm tra.

```yaml
# .github/workflows/playwright.yml (trích) — Bài 13
- name: Smoke tests
  run: npm run test:smoke
  env:
    CRM_USER: ${{ secrets.CRM_USER }}
    CRM_PASSWORD: ${{ secrets.CRM_PASSWORD }}
```

### 12.5 Best Practices — chọn test

| Lỗi / Mistake | Sửa / Fix |
|---|---|
| `--grep smoke` (thiếu `@`) | `--grep @smoke` |
| `--grep @smoke\|@critical` trong PowerShell → lỗi lạ | Dùng npm script với `\"...\"` hoặc `npx --% ...` |
| `--grep @smoke` mà vẫn khớp `@smoke-extra` | Dùng ranh giới: `--grep "@smoke( \|$)"` (sau tag là dấu cách hoặc hết chuỗi) — hoặc đơn giản: đặt tag không là tiền tố của nhau |
| Quên rằng grep khớp cả tên file | Đặt tên file/test rõ ràng, kiểm tra bằng `--list` |
| `test.only` để chọn test | Dùng `file:line` hoặc `-g` — không sửa code |

---

## 13. Tổng kết & bước tiếp theo / Summary & next steps

| Chủ đề | Nhớ 1 câu / One-liner |
|---|---|
| Config | Mọi thứ chung (URL, timeout, reporter, evidence) nằm trong `playwright.config.ts`. |
| Đọc lỗi | Test nào → loại lỗi → Expected/Received → dòng `>` → screenshot/trace. |
| Anatomy | `import` → `test(title, [details], async ({ fixtures }, testInfo) => {...})` → `await expect(...)`. |
| describe / step | describe gom **test**; step gom **hành động** trong một test. |
| Annotations | skip/fixme không chạy; fail chạy và mong fail; slow ×3 timeout; only chỉ local. |
| Hooks | before: ngoài → trong; after: trong → ngoài; afterEach chạy kể cả khi fail. |
| beforeAll | Mỗi worker một lần (và lại sau khi fail); không có `page`. |
| Tags & grep | `{ tag: '@smoke' }` + `npm run test:smoke`; luôn `--list` trước. |

➡️ Tiếp theo: [Phần B — Checkbox, Dropdown, Upload, Download](../phan-b-checkbox-dropdown-upload-download/README.md)

---

### 📚 Bài tập & Phỏng vấn / Practice & Interview

- 👉 [5. Thực hành / Practice — `bai-tap.md`](./bai-tap.md)
- 👉 [6. Kiểm tra kiến thức / Interview — `phong-van.md`](./phong-van.md)
