# Bài 11 (Phần A) — `playwright.config.ts`, khối `use` và `.env` đa môi trường
# Lesson 11 (Part A) — `playwright.config.ts`, the `use` block and multi-environment `.env`

> 🎯 **Mục tiêu / Goal:** Sau bài này em sẽ tự viết được một file `playwright.config.ts` "chuẩn công ty": biết Playwright tìm test ở đâu, chờ bao lâu, chạy lại mấy lần, chạy trên trình duyệt/thiết bị nào, ghi lại bằng chứng gì khi lỗi, và đọc URL/tài khoản từ file `.env` theo từng môi trường dev/staging/prod — **không viết cứng bất cứ thứ gì trong code test**.
> *After this lesson you can write a production-grade Playwright config that reads URLs and credentials from per-environment `.env` files.*

---

## Mục lục / Table of contents

- [0. Bức tranh tổng thể / The big picture](#0-bức-tranh-tổng-thể--the-big-picture)
- [1. File cấu hình `playwright.config.ts` là gì? / What is the config file?](#1-file-cấu-hình-playwrightconfigts-là-gì--what-is-the-config-file)
- [2. `testDir`, `testMatch`, `testIgnore` — Playwright tìm test ở đâu / Where tests are found](#2-testdir-testmatch-testignore--playwright-tìm-test-ở-đâu--where-tests-are-found)
- [3. `timeout`, `expect.timeout`, `retries`, `forbidOnly`](#3-timeout-expecttimeout-retries-forbidonly)
- [4. Projects — nhiều trình duyệt và thiết bị / Multiple browsers & devices](#4-projects--nhiều-trình-duyệt-và-thiết-bị--multiple-browsers--devices)
- [5. Chạy một project, một file hoặc một test từ dòng lệnh / Running from the CLI](#5-chạy-một-project-một-file-hoặc-một-test-từ-dòng-lệnh--running-from-the-cli)
- [6. Khối `use` và ba tầng cấu hình / The `use` block & three config layers](#6-khối-use-và-ba-tầng-cấu-hình--the-use-block--three-config-layers)
- [7. `headless`, `viewport`, `baseURL` — bỏ URL CRM viết cứng / Removing hard-coded URLs](#7-headless-viewport-baseurl--bỏ-url-crm-viết-cứng--removing-hard-coded-urls)
- [8. `locale` và `timezoneId` — cố định ngôn ngữ, múi giờ / Fixing language & time zone](#8-locale-và-timezoneid--cố-định-ngôn-ngữ-múi-giờ--fixing-language--time-zone)
- [9. `screenshot`, `video`, `trace` khi test lỗi / Evidence on failure](#9-screenshot-video-trace-khi-test-lỗi--evidence-on-failure)
- [10. Vì sao tách URL, tài khoản ra khỏi code / Why externalize URLs & credentials](#10-vì-sao-tách-url-tài-khoản-ra-khỏi-code--why-externalize-urls--credentials)
- [11. Tạo file `.env` và đọc bằng `dotenv` / Creating `.env` and reading it with dotenv](#11-tạo-file-env-và-đọc-bằng-dotenv--creating-env-and-reading-it-with-dotenv)
- [12. Chạy trên nhiều môi trường dev, staging, prod / Multiple environments](#12-chạy-trên-nhiều-môi-trường-dev-staging-prod--multiple-environments)
- [13. Giữ bí mật với `.gitignore` và `.env.example` / Keeping secrets safe](#13-giữ-bí-mật-với-gitignore-và-envexample--keeping-secrets-safe)
- [14. Tổng hợp: một config hoàn chỉnh / Putting it all together](#14-tổng-hợp-một-config-hoàn-chỉnh--putting-it-all-together)
- [Bài tập & Phỏng vấn / Practice & Interview](#bài-tập--phỏng-vấn--practice--interview)

> 📌 Ghi chú / Note: Tất cả code trong bài là **TypeScript** cho `@playwright/test` bản 1.5x. Lệnh chạy được viết cho **Windows PowerShell**. Tài khoản CRM luôn đọc từ `process.env.CRM_USER` / `process.env.CRM_PASSWORD` — không bao giờ viết giá trị thật vào code.

---

## 0. Bức tranh tổng thể / The big picture

Hãy tưởng tượng em là **quản lý một đội giao hàng**. Mỗi shipper (một test) chỉ cần biết "giao cái gì". Còn những thứ chung như: *giao ở thành phố nào (baseURL), đi xe gì (browser), chờ khách tối đa bao lâu (timeout), giao hỏng thì thử lại mấy lần (retries), có quay camera hành trình không (video/trace)* — đều do **bảng quy định chung** quyết định. Trong Playwright, bảng quy định chung đó chính là `playwright.config.ts`.

*Think of the config file as the "company rulebook" for every test: where to go, which vehicle, how long to wait, how many retries, what evidence to record.*

```
Playwright-Course/
├── playwright.config.ts      ← "bảng quy định chung" / the rulebook
├── .env                      ← giá trị bí mật trên máy em (KHÔNG commit)
├── .env.dev / .env.staging / .env.prod
├── .env.example              ← mẫu, CÓ commit
├── .gitignore
├── utils/env.ts              ← đọc & kiểm tra biến môi trường
├── pages/                    ← Page Objects
│   ├── login.page.ts
│   └── customers.page.ts
└── tests/
    ├── crm/login.spec.ts
    └── book-api/book.api.spec.ts
```

---

## 1. File cấu hình `playwright.config.ts` là gì? / What is the config file?

### 1.1 Kiến thức nền tảng / Foundations

**Định nghĩa:** `playwright.config.ts` là file TypeScript nằm ở **thư mục gốc dự án**, xuất ra (export default) một object cấu hình. Khi em gõ `npx playwright test`, Playwright Test Runner **đọc file này đầu tiên**, rồi mới đi tìm và chạy test.
*Definition: `playwright.config.ts` is a TypeScript file at the project root that default-exports a configuration object; the test runner reads it before discovering and running tests.*

**Vì sao cần? / Why?** Nếu không có config, mỗi test phải tự lo: mở trình duyệt gì, kích thước màn hình bao nhiêu, URL nào, chờ bao lâu... → lặp code, khó đổi, mỗi người một kiểu. Config gom tất cả về **một chỗ duy nhất (single source of truth)**.

**Vấn đề nó giải quyết trong Automation / Problems it solves:**

| Vấn đề / Problem | Config giải quyết thế nào / How config solves it |
|---|---|
| URL viết cứng ở 50 file test | `use.baseURL` — đổi 1 dòng |
| Test chậm trên CI, hay timeout | `timeout`, `expect.timeout` chỉnh tập trung |
| Test "lúc pass lúc fail" (flaky) | `retries` + `trace: 'on-first-retry'` để điều tra |
| Cần test Chrome + Firefox + Mobile | `projects` |
| Lỗi trên CI không biết vì sao | `screenshot`, `video`, `trace` |

**Phân biệt với khái niệm dễ nhầm / Don't confuse with:**

| Khái niệm / Concept | Là gì / What it is | Ví dụ / Example |
|---|---|---|
| `playwright.config.ts` | Cấu hình cho **Test Runner** | `retries: 2`, `use.baseURL` |
| `tsconfig.json` | Cấu hình cho **trình biên dịch TypeScript** | `strict: true`, `module` |
| `package.json` | Thông tin dự án, **dependencies, scripts** | `"test:staging": "..."` |
| `.env` | **Giá trị** (URL, tài khoản) theo môi trường — không phải code | `CRM_URL=https://...` |

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

Cú pháp tối thiểu / Minimal syntax:

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';   // (1)

export default defineConfig({                               // (2)
  testDir: './tests',                                       // (3)
  use: {                                                    // (4)
    baseURL: 'https://crm.anhtester.com',
  },
  projects: [                                               // (5)
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  ],
});
```

| Dòng / Line | Giải thích / Explanation |
|---|---|
| (1) | `defineConfig` là hàm giúp TypeScript **gợi ý và kiểm tra kiểu** cho mọi option. `devices` là danh sách cấu hình thiết bị có sẵn (Desktop Chrome, iPhone 14...). |
| (2) | `export default` — Playwright chỉ đọc **default export**. `defineConfig({...})` trả lại chính object đó (có kiểu). |
| (3) | Option **cấp Test Runner** (top-level): ảnh hưởng cách tìm/chạy test. |
| (4) | Khối `use`: option **cấp trình duyệt/trang** (browser context): ảnh hưởng mỗi `page`. |
| (5) | `projects`: mỗi project là một "cấu hình con" — ví dụ một trình duyệt. |

> 💡 Hai "tầng" option cần nhớ / Two kinds of options: **top-level** (testDir, timeout, retries, workers, reporter...) điều khiển *Test Runner*; **`use`** (baseURL, viewport, locale, trace...) điều khiển *browser/page*.

**Ví dụ 1 (đơn giản) — config rỗng / Example 1: empty config**

```ts
import { defineConfig } from '@playwright/test';
export default defineConfig({});
```

1. Dòng 1: import hàm `defineConfig`.
2. Dòng 2: không khai báo gì → Playwright dùng mặc định: `testDir` = thư mục chứa config, `timeout` = 30 000 ms, `expect.timeout` = 5 000 ms, `retries` = 0, chạy Chromium headless.

Kết quả khi chạy `npx playwright test` / Output:
```
Running 1 test using 1 worker
  ✓  1 tests\example.spec.ts:3:5 › has title (1.2s)
  1 passed (2.1s)
```

**Ví dụ 2 (trung bình) — thêm reporter, baseURL / Example 2: reporter & baseURL**

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  reporter: [['list'], ['html', { open: 'never' }]],
  use: { baseURL: 'https://crm.anhtester.com' },
});
```

1. `testDir` — chỉ tìm test trong `./tests`.
2. `reporter` — mảng nhiều reporter: `list` in ra terminal từng dòng, `html` tạo báo cáo trong `playwright-report/`, `open: 'never'` không tự mở trình duyệt.
3. `use.baseURL` — mọi `page.goto('/...')` sẽ ghép với URL này.

Kết quả: terminal in từng test kiểu list; thư mục `playwright-report/index.html` được tạo, xem bằng `npx playwright show-report`.

**Ví dụ 3 (nâng cao) — config phụ thuộc biến môi trường CI / Example 3: CI-aware config**

```ts
import { defineConfig, devices } from '@playwright/test';

const isCI = !!process.env.CI;                       // (1)

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,                               // (2)
  forbidOnly: isCI,                                  // (3)
  retries: isCI ? 2 : 0,                             // (4)
  workers: isCI ? 2 : undefined,                     // (5)
  reporter: isCI ? [['github'], ['html', { open: 'never' }]] : 'list',
  use: {
    baseURL: process.env.CRM_URL,                    // (6)
    trace: 'on-first-retry',
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
```

1. `process.env.CI` được GitHub Actions/GitLab/Jenkins tự đặt; `!!` đổi sang `true/false`.
2. Cho phép chạy song song cả các test trong cùng một file (chi tiết ở Phần B).
3. Trên CI, nếu ai lỡ để `test.only` → fail ngay.
4. Trên CI thử lại 2 lần, máy local 0 lần (để thấy lỗi thật).
5. `undefined` = để Playwright tự chọn (≈ một nửa số nhân CPU).
6. URL đọc từ biến môi trường — chi tiết ở mục 11.

Kết quả: cùng 1 file config nhưng **hành vi khác nhau** trên máy em và trên CI.

> ⚠️ Config là **code TypeScript thật** — em có thể dùng biến, `if`, toán tử ba ngôi, import hàm... Đó là sức mạnh lớn so với file JSON/YAML.

### 1.3 Ứng dụng thực tế / Real-world Playwright usage

❌ **Code chưa tốt / Bad** — mỗi test tự cấu hình:

```ts
// tests/login.spec.ts
import { test, expect, chromium } from '@playwright/test';

test('login CRM', async () => {
  const browser = await chromium.launch({ headless: false });           // tự mở browser
  const page = await browser.newPage({ viewport: { width: 1280, height: 720 } });
  await page.goto('https://crm.anhtester.com/admin/authentication');    // URL cứng
  // ...
  await browser.close();
});
```

Vì sao tệ / Why bad: bỏ qua fixture `page` của Playwright (mất trace/screenshot tự động, mất projects), URL cứng, mỗi file một kiểu viewport.

✅ **Code tốt / Good** — config lo phần chung, test chỉ lo nghiệp vụ:

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
export default defineConfig({
  testDir: './tests',
  use: { baseURL: 'https://crm.anhtester.com' },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
```

```ts
// tests/login.spec.ts
import { test, expect } from '@playwright/test';

test('trang login CRM hiển thị / login page shows', async ({ page }) => {
  await page.goto('/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
});
```

Vì sao tốt / Why good: test ngắn, đọc như kịch bản; đổi browser/URL/viewport chỉ sửa config. (Mục 11 sẽ bỏ nốt URL cứng trong config bằng `.env`.)

### 1.4 Best Practices

**Lỗi thường gặp của người mới / Beginner mistakes:**

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| Đặt `baseURL` ở top-level: `defineConfig({ baseURL: '...' })` | Phải nằm trong `use: { baseURL: '...' }` (TypeScript sẽ báo lỗi nếu dùng `defineConfig`) |
| Quên `export default` | Playwright không nhận được cấu hình |
| Đặt config trong `tests/` | Để ở **thư mục gốc** (nơi chạy lệnh), hoặc truyền `--config=path` |
| Không dùng `defineConfig` | Mất gợi ý kiểu, gõ sai tên option không ai báo |

**Senior để ý gì / What seniors watch for:**
- Config **phải đọc hiểu được trong 1 phút**: nhóm theo khối, có comment ngắn.
- Không nhét logic nghiệp vụ vào config; chỉ nhét "cách chạy".
- Giá trị khác nhau giữa môi trường → lấy từ biến môi trường, không `if (hostname === ...)` rải rác.

**Tối ưu & bảo trì / Optimization & maintainability:** dùng `defineConfig`, tách hằng số (`const isCI`), và nếu config quá dài thì tách helper (ví dụ `utils/env.ts`) — xem mục 14.

---

## 2. `testDir`, `testMatch`, `testIgnore` — Playwright tìm test ở đâu / Where tests are found

### 2.1 Kiến thức nền tảng / Foundations

Giống **người thủ thư** đi tìm sách: `testDir` là *"tìm trong kệ nào"*, `testMatch` là *"sách có tên kiểu gì thì lấy"*, `testIgnore` là *"bỏ qua những sách nào"*.

- **`testDir`**: thư mục gốc để quét test (đường dẫn tương đối tính từ **file config**). Mặc định: thư mục chứa config. *The root folder scanned for test files.*
- **`testMatch`**: mẫu glob/RegExp cho tên file test. Mặc định: `**/*.@(spec|test).?(c|m)[jt]s?(x)` (tức `*.spec.ts`, `*.test.js`...). *Glob/RegExp that a file must match to be a test file.*
- **`testIgnore`**: mẫu glob/RegExp các file bị bỏ qua. Mặc định: không bỏ gì (ngoài `node_modules`). *Files matching this are skipped.*

**Glob là gì? / What is a glob?** Một kiểu "mẫu tên file" có ký tự đại diện:

| Mẫu / Pattern | Nghĩa / Meaning | Khớp / Matches |
|---|---|---|
| `*` | bất kỳ ký tự nào trong **một** cấp thư mục | `login.spec.ts` |
| `**` | bất kỳ **số cấp thư mục** nào | `tests/a/b/login.spec.ts` |
| `*.spec.ts` | file kết thúc bằng `.spec.ts` | `customer.spec.ts` |
| `**/*.@(spec\|test).ts` | `.spec.ts` hoặc `.test.ts` ở mọi cấp | `api/user.test.ts` |

**Phân biệt / Don't confuse:** `testIgnore` (bỏ qua **file** khi quét, không xuất hiện trong report) ≠ `test.skip()` (file vẫn được nạp, **test** hiện trong report là "skipped") ≠ `--grep-invert` (lọc theo **tên/tag test** lúc chạy).

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
export default defineConfig({
  testDir: './tests',                          // (1)
  testMatch: '**/*.spec.ts',                   // (2)
  testIgnore: ['**/draft/**', '**/*.wip.ts'],  // (3)
});
```

1. Chỉ quét bên trong `./tests` (tính từ vị trí file config).
2. Chỉ file kết thúc `.spec.ts` mới là test. Có thể là string, RegExp, hoặc mảng.
3. Bỏ qua mọi thứ trong thư mục `draft` và file `.wip.ts`.

**Ví dụ 1 — mặc định / Example 1: defaults**

Cấu trúc / Structure:
```
tests/login.spec.ts      ✓ được chạy
tests/helper.ts          ✗ không khớp testMatch mặc định
tests/api/user.test.ts   ✓ được chạy (.test.ts cũng khớp mặc định)
```
Lệnh `npx playwright test --list` (liệt kê mà không chạy) in:
```
Listing tests:
  [chromium] › login.spec.ts:3:5 › trang login hiển thị
  [chromium] › api\user.test.ts:4:5 › GET /api/user
Total: 2 tests in 2 files
```

**Ví dụ 2 — chỉ nhận `.spec.ts`, bỏ thư mục nháp / Example 2**

```ts
export default defineConfig({
  testDir: './tests',
  testMatch: '**/*.spec.ts',
  testIgnore: '**/draft/**',
});
```
1. Với `tests/draft/new-feature.spec.ts` → **không** xuất hiện trong `--list` (bị `testIgnore`).
2. `tests/api/user.test.ts` cũng bị loại vì không khớp `.spec.ts`.

Kết quả `--list`: `Total: 1 test in 1 file`.

**Ví dụ 3 (nâng cao) — mỗi project một bộ test / Example 3: per-project matching**

`testDir`/`testMatch`/`testIgnore` cũng đặt được **trong từng project**:

```ts
export default defineConfig({
  testDir: './tests',
  projects: [
    { name: 'api', testMatch: /.*\.api\.spec\.ts/ },                  // (1)
    {
      name: 'ui-chromium',
      testIgnore: /.*\.api\.spec\.ts/,                                // (2)
      use: { ...devices['Desktop Chrome'] },
    },
  ],
});
```

1. Project `api` chỉ lấy file như `book.api.spec.ts` (test REST của Book site), không cần browser. RegExp `/.*\.api\.spec\.ts/`: `\.` là dấu chấm thật.
2. Project UI bỏ qua các file API → không chạy API test 2 lần.

Kết quả `--list`:
```
  [api] › book-api\book.api.spec.ts:5:5 › GET /api/book trả về list
  [ui-chromium] › crm\login.spec.ts:3:5 › trang login hiển thị
```

### 2.3 Ứng dụng thực tế / Real-world Playwright usage

❌ **Bad:**
```ts
export default defineConfig({
  testDir: '.',            // quét toàn bộ dự án
  testMatch: '**/*.ts',    // ← page objects, helpers cũng bị coi là file test!
});
```
Hậu quả: `pages/login.page.ts`, `utils/env.ts` bị nạp như file test → chạy chậm, lỗi khó hiểu (ví dụ một helper import thứ không dùng được trong runner), report rối.

✅ **Good:**
```ts
export default defineConfig({
  testDir: './tests',
  testMatch: '**/*.spec.ts',
  testIgnore: ['**/draft/**'],
  projects: [
    { name: 'crm-ui', testDir: './tests/crm', use: { ...devices['Desktop Chrome'] } },
    { name: 'book-api', testDir: './tests/book-api', use: { baseURL: 'https://book.anhtester.com' } },
  ],
});
```
Page Object (`pages/`) nằm **ngoài** `testDir` → không bao giờ bị nhầm là test. Test chỉ import chúng:
```ts
// tests/crm/login.spec.ts
import { test } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
```

### 2.4 Best Practices

| ❌ Lỗi / Mistake | Hậu quả / Effect | ✅ Sửa / Fix |
|---|---|---|
| `testMatch: '*.spec.ts'` (thiếu `**/`) | Có thể không khớp file trong thư mục con | `'**/*.spec.ts'` |
| Tưởng `testDir` tương đối với **terminal** | Thực ra tương đối với **file config** | Viết `./tests` và luôn đặt config ở gốc |
| Đặt helper tên `utils.spec.ts` | Bị chạy như test | Đặt tên `utils.ts` |
| Dùng `testIgnore` để "tắt tạm" test hỏng | Test biến mất khỏi report, cả team quên | Dùng `test.fixme()` có ghi lý do / ticket |
| Thấy `Error: No tests found` | `testDir`/`testMatch` sai | Chạy `npx playwright test --list` để kiểm tra |

**Senior:** luôn chạy `--list` sau khi đổi `testMatch` để chắc chắn số test không bị "rơi" mất. Quy ước tên file rõ ràng (`*.spec.ts` cho UI, `*.api.spec.ts` cho API, `*.setup.ts` cho setup) giúp tách project dễ dàng.

---

## 3. `timeout`, `expect.timeout`, `retries`, `forbidOnly`

### 3.1 Kiến thức nền tảng / Foundations

Ví dụ đời thường: em đặt đồ ăn.
- **`timeout`** (test timeout) = *"cả bữa ăn tối đa 30 phút"*. Quá thì hủy. *Max time for the whole test (including hooks/fixtures). Default 30 000 ms.*
- **`expect.timeout`** = *"mỗi lần nhìn ra cửa xem shipper tới chưa, chờ tối đa 5 giây"*. *Max time a web-first assertion keeps retrying. Default 5 000 ms.*
- **`retries`** = *"giao hỏng thì giao lại tối đa N lần"*. *How many times a failed test is re-run. Default 0.*
- **`forbidOnly`** = *"cấm ai đó chỉ đặt món cho riêng mình"* — cấm `test.only` lọt lên CI. *Fail the run if `test.only`/`describe.only` exists.*

**Bảng phân biệt các loại timeout / Timeout comparison:**

| Timeout | Đặt ở đâu / Where | Mặc định / Default | Áp dụng cho / Applies to |
|---|---|---|---|
| `timeout` | top-level / project | 30 000 ms | Toàn bộ 1 test + `beforeEach`/`afterEach` + fixtures |
| `expect.timeout` | `expect: { timeout }` | 5 000 ms | Mỗi `await expect(locator).toBeVisible()`... |
| `use.actionTimeout` | `use` | 0 (không giới hạn riêng, chỉ bị chặn bởi test timeout) | Mỗi `click`, `fill`... |
| `use.navigationTimeout` | `use` | 0 (như trên) | `page.goto`, `waitForURL`... |
| `globalTimeout` | top-level | 0 (không giới hạn) | **Cả lượt chạy** (hữu ích trên CI) |

**Flaky test là gì? / What is a flaky test?** Test lúc pass lúc fail mà code không đổi (do mạng chậm, dữ liệu dùng chung...). Khi `retries > 0`, test fail lần 1 nhưng pass lần 2 được đánh dấu **flaky** trong report — đó là **tín hiệu cần sửa**, không phải "ổn rồi".

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
export default defineConfig({
  timeout: 30_000,                       // (1)
  expect: { timeout: 5_000 },            // (2)
  retries: process.env.CI ? 2 : 0,       // (3)
  forbidOnly: !!process.env.CI,          // (4)
  globalTimeout: 60 * 60 * 1000,         // (5)
  use: {
    actionTimeout: 10_000,               // (6)
    navigationTimeout: 30_000,           // (7)
  },
});
```

1. Mỗi test tối đa 30 giây (`30_000` là cách viết số có dấu `_` cho dễ đọc, bằng `30000`).
2. Mỗi assertion web-first tự thử lại tối đa 5 giây.
3. Trên CI thử lại 2 lần; local 0.
4. Trên CI cấm `test.only`.
5. Cả lượt chạy không quá 1 giờ — tránh CI treo mãi.
6. Mỗi hành động (`click`, `fill`) không quá 10 giây → lỗi báo rõ "locator.click: Timeout 10000ms exceeded" ngay **đúng bước**.
7. `goto` tối đa 30 giây.

**Ví dụ 1 — timeout riêng cho 1 test / Example 1: per-test timeout**

```ts
import { test, expect } from '@playwright/test';

test('mở trang login', async ({ page }) => {
  test.setTimeout(60_000);              // (1) riêng test này 60s
  await page.goto('/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
});
```
1. `test.setTimeout()` ghi đè timeout **cho riêng test** đang chạy. (Hoặc `test.slow()` → nhân 3 timeout mặc định.)

Nếu không có dòng (1) và cả test kéo dài quá 30s, kết quả:
```
  ✘  1 [chromium] › login.spec.ts:3:5 › mở trang login (30.0s)
    Test timeout of 30000ms exceeded.
```

**Ví dụ 2 — expect.timeout / Example 2**

```ts
test('báo lỗi khi sai mật khẩu', async ({ page }) => {
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill('wrong@example.com');
  await page.getByLabel('Password').fill('wrong-pass');
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page.locator('.alert-danger')).toBeVisible({ timeout: 10_000 }); // (1)
});
```
1. Ghi đè `expect.timeout` cho **riêng assertion này** (10s) — dùng khi biết server xử lý chậm. (`.alert-danger` là class thông báo lỗi của Perfex CRM — hãy mở DevTools kiểm tra lại DOM trước khi dùng.)

Nếu thông báo không xuất hiện:
```
Error: Timed out 10000ms waiting for expect(locator).toBeVisible()
Locator: locator('.alert-danger')
Expected: visible
```

**Ví dụ 3 (nâng cao) — retries & forbidOnly / Example 3**

```ts
test('tạo customer', async ({ page }, testInfo) => {
  console.log(`Lần thử / retry #${testInfo.retry}`);   // 0, 1, 2...
  // ...
});
```
Chạy `npx playwright test --retries=2` (cờ CLI ghi đè config), test fail lần đầu, pass lần 2:
```
Lần thử / retry #0
Lần thử / retry #1
  1 flaky
    [chromium] › customer.spec.ts:3:5 › tạo customer
```

Với `forbidOnly: true` và trong code còn `test.only(...)`, lượt chạy **dừng với lỗi** dạng:
```
Error: item focused with '.only' is not allowed due to the '--forbid-only' CLI flag: "tests\login.spec.ts":5
```
(câu chữ có thể hơi khác theo phiên bản.)

### 3.3 Ứng dụng thực tế / Real-world Playwright usage

❌ **Bad** — "chữa" chậm bằng timeout khổng lồ và chờ cứng:
```ts
export default defineConfig({ timeout: 300_000, expect: { timeout: 60_000 }, retries: 5 });

test('tạo customer', async ({ page }) => {
  await page.goto('/admin/clients/client');
  await page.waitForTimeout(5000);               // ❌ chờ cứng
  await page.locator('#company').fill('ACME');
});
```
Vì sao tệ: test lỗi thật phải đợi 5 phút mới báo; `retries: 5` che giấu lỗi; `waitForTimeout` lúc thừa lúc thiếu.

✅ **Good** — timeout hợp lý + Page Object + web-first assertion:
```ts
// playwright.config.ts (trích / excerpt)
export default defineConfig({
  timeout: 45_000,                           // CRM demo dùng chung, hơi chậm → 45s
  expect: { timeout: 7_000 },
  retries: process.env.CI ? 1 : 0,
  forbidOnly: !!process.env.CI,
  use: { baseURL: process.env.CRM_URL, actionTimeout: 10_000, trace: 'on-first-retry' },
});
```
```ts
// pages/new-customer.page.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class NewCustomerPage {
  readonly company: Locator;
  readonly save: Locator;

  constructor(private readonly page: Page) {
    this.company = page.getByLabel('Company');
    this.save = page.getByRole('button', { name: 'Save', exact: true });
  }

  async open() {
    await this.page.goto('/admin/clients/client');
    await expect(this.company).toBeVisible();      // tự chờ, tối đa expect.timeout
  }
}
```
Vì sao tốt: lỗi được báo sớm và đúng chỗ; retry chỉ trên CI và có trace để điều tra.

### 3.4 Best Practices

| ❌ Sai / Wrong | ✅ Đúng / Right |
|---|---|
| Gọi `test.setTimeout(...)` ở top-level file như cấu hình | Gọi trong test / `beforeEach`, hoặc `test.describe.configure({ timeout })` |
| Tăng `timeout` khi **assertion** fail sau 5s | Lỗi đó do **`expect.timeout`**; tăng `timeout` chẳng giúp gì |
| `retries: 3` ở local | Local nên `0` để thấy lỗi ngay |
| Quên `forbidOnly` | Một `test.only` lọt lên CI → chỉ 1 test chạy, CI "xanh" giả |
| `expect.timeout` > `timeout` | Vô nghĩa — test hết giờ trước |

**Senior để ý / Seniors watch:** tỉ lệ flaky trong report (flaky > 0 là việc cần làm), `globalTimeout` cho CI, và `actionTimeout` để lỗi báo **đúng bước**. Không bao giờ chấp nhận `waitForTimeout` trong code thật.

---

## 4. Projects — nhiều trình duyệt và thiết bị / Multiple browsers & devices

### 4.1 Kiến thức nền tảng / Foundations

**Project** là một **"bản sao cấu hình có tên"**: cùng bộ test, nhưng chạy với một bộ option khác (browser, thiết bị, baseURL, retries...). Giống như **một đề thi in ra 3 bản**: bản cho Chrome, bản cho Firefox, bản cho điện thoại.
*A project is a named configuration; the same tests run once per project with that project's options.*

Playwright hỗ trợ 3 engine: **Chromium** (Chrome/Edge), **Firefox**, **WebKit** (lõi Safari). Đối tượng `devices` có sẵn hàng trăm cấu hình thiết bị (userAgent, viewport, deviceScaleFactor, isMobile, hasTouch, defaultBrowserType).

**Phân biệt / Don't confuse:**

| | Project | `test.describe` | Môi trường (ENV) |
|---|---|---|---|
| Là gì | Biến thể cấu hình **chạy lại cả bộ test** | Nhóm test trong 1 file | Server đích (dev/staging/prod) |
| Đặt ở | `playwright.config.ts` | File test | `.env.<env>` |
| Ví dụ | `firefox`, `Mobile Safari` | `describe('Login')` | `ENV=staging` |

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },    // (1)
    { name: 'firefox',  use: { ...devices['Desktop Firefox'] } },   // (2)
    { name: 'webkit',   use: { ...devices['Desktop Safari'] } },    // (3)
  ],
});
```

1. `name`: tên project — hiện trong report `[chromium]`, dùng với `--project`. `...devices['Desktop Chrome']`: **spread** (trải) toàn bộ thuộc tính thiết bị vào `use`.
2. Firefox desktop.
3. WebKit (giống Safari).

**Ví dụ 1 — 1 test × 3 project / Example 1**

Với 1 test trong `login.spec.ts`:
```
Running 3 tests using 3 workers
  ✓  [chromium] › login.spec.ts:3:5 › trang login hiển thị (1.1s)
  ✓  [firefox] › login.spec.ts:3:5 › trang login hiển thị (1.9s)
  ✓  [webkit] › login.spec.ts:3:5 › trang login hiển thị (1.5s)
  3 passed
```
→ 1 test × 3 project = **3 lần chạy**. (Cần cài browser: `npx playwright install`.)

**Ví dụ 2 — thiết bị di động & trình duyệt có thương hiệu / Example 2: mobile & branded**

```ts
projects: [
  { name: 'Mobile Chrome', use: { ...devices['Pixel 7'] } },                           // (1)
  { name: 'Mobile Safari', use: { ...devices['iPhone 14'] } },                         // (2)
  { name: 'Google Chrome', use: { ...devices['Desktop Chrome'], channel: 'chrome' } }, // (3)
  { name: 'Microsoft Edge', use: { ...devices['Desktop Edge'], channel: 'msedge' } },  // (4)
],
```
1. Giả lập Pixel 7: viewport nhỏ, `isMobile: true`, `hasTouch: true`, engine Chromium.
2. Giả lập iPhone 14: engine **WebKit**.
3. `channel: 'chrome'` dùng **Google Chrome thật** cài trên máy (không phải Chromium đóng gói).
4. Edge thật.

Kết quả: trong project Mobile Chrome, `page.viewportSize()` trả về kích thước màn hình điện thoại (ví dụ `{ width: 412, height: 839 }` — số cụ thể theo bảng `devices` của phiên bản em dùng).

**Ví dụ 3 (nâng cao) — project ghi đè option & phụ thuộc / Example 3: overrides & dependencies**

```ts
export default defineConfig({
  retries: 0,
  use: { baseURL: process.env.CRM_URL },
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },                        // (1)
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
      dependencies: ['setup'],                                            // (2)
    },
    {
      name: 'book-api',
      testDir: './tests/book-api',
      retries: 2,                                                         // (3)
      use: { baseURL: 'https://book.anhtester.com' },                     // (4)
    },
  ],
});
```
1. Project `setup` chỉ chạy file `*.setup.ts` (ví dụ: đăng nhập một lần — học kỹ ở Phần B).
2. `dependencies`: `chromium` chỉ chạy **sau khi** `setup` pass.
3. Project ghi đè `retries` top-level.
4. Project ghi đè `baseURL` → test API của Book dùng `request.get('/api/book')`.

Kết quả thứ tự: `[setup]` chạy trước → rồi `[chromium]`; `[book-api]` chạy độc lập.

### 4.3 Ứng dụng thực tế / Real-world Playwright usage

❌ **Bad** — copy file test cho từng browser:
```
tests/login-chrome.spec.ts
tests/login-firefox.spec.ts     ← cùng nội dung, chỉ khác dòng test.use({ browserName: 'firefox' })
```
Vì sao tệ: nhân bản code; sửa 1 chỗ quên chỗ kia.

✅ **Good** — 1 test, nhiều project; Page Object không biết gì về browser:
```ts
// pages/login.page.ts
import { type Page, expect } from '@playwright/test';

export class LoginPage {
  constructor(private readonly page: Page) {}

  async goto() {
    await this.page.goto('/admin/authentication');
  }

  async login(email: string, password: string) {
    await this.page.getByLabel('Email Address').fill(email);
    await this.page.getByLabel('Password').fill(password);
    await this.page.getByRole('button', { name: 'Login' }).click();
  }

  async expectLoggedIn() {
    await expect(this.page).toHaveURL(/\/admin\/?$/);
    await expect(this.page).toHaveTitle(/Dashboard/);
  }
}
```
```ts
// tests/crm/login.spec.ts
import { test } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';

test('đăng nhập CRM thành công / login succeeds', async ({ page, isMobile }) => {
  test.skip(isMobile, 'Phạm vi test này chỉ cho giao diện admin desktop');   // (1)
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);       // (2)
  await login.expectLoggedIn();
});
```
1. Fixture `isMobile` lấy từ project → bỏ qua có chủ đích, có lý do, hiện "skipped" trong report.
2. Tạm dùng `!`; mục 11 sẽ thay bằng module `env` có kiểm tra.

### 4.4 Best Practices

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| `{ ...devices['iPhone 14'], browserName: 'chromium' }` | iPhone dùng WebKit; trộn sai → không giống thực tế. Giữ nguyên browser của device |
| Quên `...` spread: `use: { device: devices['Pixel 7'] }` | Phải `use: { ...devices['Pixel 7'] }` |
| 2 project cùng `name` | Tên phải duy nhất, vì `--project` lọc theo tên |
| Chạy 5 browser cho **mọi** PR | PR: chromium; nightly: đủ bộ (thời gian CI ×5!) |

**Senior:** chọn ma trận browser dựa trên **dữ liệu người dùng thật** (analytics), không phải "càng nhiều càng tốt". Tách project UI/API để API test không tốn công mở browser.

---

## 5. Chạy một project, một file hoặc một test từ dòng lệnh / Running from the CLI

### 5.1 Kiến thức nền tảng / Foundations

Khi debug, em không muốn chạy 300 test × 3 browser. CLI cho phép **lọc**: theo project, theo file, theo dòng, theo tên. *The CLI lets you filter runs by project, file path, line number, or test title.*

**Phân biệt / Don't confuse:** `test.only` (sửa **code** để lọc — dễ quên commit lên) vs **lọc bằng CLI** (không đụng code — an toàn hơn).

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

```powershell
npx playwright test [bộ-lọc-file[:dòng]...] [--project=<tên>] [-g "<regex tên test>"] [cờ khác]
```

| Lệnh / Command | Ý nghĩa / Meaning |
|---|---|
| `npx playwright test` | Chạy tất cả |
| `npx playwright test --project=chromium` | Chỉ project `chromium` |
| `npx playwright test --project=chromium --project=firefox` | Nhiều project |
| `npx playwright test tests/crm/login.spec.ts` | Một file |
| `npx playwright test login` | Mọi file có đường dẫn **chứa** `login` (bộ lọc là regex) |
| `npx playwright test tests/crm/login.spec.ts:12` | Test ở **dòng 12** |
| `npx playwright test -g "đăng nhập"` | Test có **tiêu đề** khớp (`--grep`) |
| `npx playwright test --grep-invert "@slow"` | Loại test có tag `@slow` |
| `npx playwright test --list` | Liệt kê, không chạy |
| `npx playwright test --headed` | Hiện cửa sổ trình duyệt |
| `npx playwright test --debug` | Mở Inspector, chạy từng bước |
| `npx playwright test --ui` | Chế độ UI Mode |
| `npx playwright test --last-failed` | Chỉ chạy lại test fail lần trước |
| `npx playwright test --retries=0 --workers=1` | Ghi đè config tạm thời |
| `npx playwright test --config=playwright.ci.config.ts` | Dùng file config khác |

**Ví dụ 1 — một file, một project / Example 1**
```powershell
npx playwright test tests/crm/login.spec.ts --project=chromium
```
```
Running 2 tests using 2 workers
  ✓  1 [chromium] › crm\login.spec.ts:6:5 › đăng nhập CRM thành công (3.2s)
  ✓  2 [chromium] › crm\login.spec.ts:14:5 › báo lỗi khi sai mật khẩu (2.1s)
  2 passed (4.0s)
```

**Ví dụ 2 — một test theo dòng & theo tên / Example 2**
```powershell
npx playwright test tests/crm/login.spec.ts:14
npx playwright test -g "sai mật khẩu"
```
1. Lệnh 1: chỉ test bắt đầu ở dòng 14.
2. Lệnh 2: mọi test có tiêu đề chứa "sai mật khẩu".

Kết quả: cả hai đều chỉ chạy test `báo lỗi khi sai mật khẩu` — nhưng ở **mọi project** nếu không thêm `--project`.

**Ví dụ 3 (nâng cao) — tag & script npm / Example 3: tags & npm scripts**

```ts
test('tạo customer', { tag: ['@smoke', '@crm'] }, async ({ page }) => { /* ... */ });
test('báo cáo năm', { tag: '@slow' }, async ({ page }) => { /* ... */ });
```
```powershell
npx playwright test --grep "@smoke" --project=chromium
```
```
Running 1 test using 1 worker
  ✓  1 [chromium] › crm\customer.spec.ts:3:5 › tạo customer @smoke @crm
```
Gói vào `package.json` để cả team gõ giống nhau:
```json
{
  "scripts": {
    "test": "playwright test",
    "test:smoke": "playwright test --grep @smoke --project=chromium",
    "test:headed": "playwright test --headed --project=chromium --workers=1"
  }
}
```
→ `npm run test:smoke`. Truyền thêm cờ: `npm run test:smoke -- --list`.

> ⚠️ **PowerShell:** ký tự `@` đứng đầu một từ có nghĩa đặc biệt (splatting). Luôn đặt trong nháy: `--grep "@smoke"`.

### 5.3 Ứng dụng thực tế / Real-world Playwright usage

❌ **Bad** — debug bằng cách sửa code:
```ts
test.only('tạo customer', async ({ page }) => { /* ... */ });   // quên xóa → commit lên
```
✅ **Good** — debug bằng CLI, code không đổi:
```powershell
npx playwright test tests/crm/customer.spec.ts:8 --project=chromium --headed --retries=0
```
và để `forbidOnly: !!process.env.CI` làm "lưới an toàn" nếu ai đó vẫn dùng `.only`.

### 5.4 Best Practices

| ❌ Sai / Wrong | Vì sao / Why | ✅ Sửa / Fix |
|---|---|---|
| `npx playwright test --project chromium firefox` | `firefox` bị hiểu là **bộ lọc file** | Lặp cờ: `--project=chromium --project=firefox` |
| `npx playwright test tests\crm\login.spec.ts` | Bộ lọc là regex; `\` có thể bị hiểu là ký tự escape | Dùng `/`: `tests/crm/login.spec.ts` |
| `-g @smoke` không nháy trên PowerShell | Lỗi splatting | `-g "@smoke"` |
| `Error: Project(s) "Chromium" not found` | Tên project phân biệt hoa thường | Dùng đúng tên trong config |

**Senior:** chuẩn hóa lệnh qua **npm scripts**; dùng **tag** (`@smoke`, `@regression`) thay cho đặt tên file lắt léo.

---

## 6. Khối `use` và ba tầng cấu hình / The `use` block & three config layers

### 6.1 Kiến thức nền tảng / Foundations

**`use`** là nơi khai báo **option cho fixture** — chủ yếu là cách tạo `browser`, `context`, `page`: viewport, baseURL, locale, trace... *The `use` object sets fixture options (browser/context/page settings).*

**Ba tầng cấu hình / Three layers** (giống luật: *luật quốc gia → quy định công ty → quy định riêng của phòng*):

```
Tầng 1: use chung (top-level)          → áp cho MỌI project
   ⬇ bị ghi đè bởi
Tầng 2: use của project                → áp cho mọi test TRONG project đó
   ⬇ bị ghi đè bởi
Tầng 3: test.use() trong file/describe → áp cho test trong file/describe đó
```
**Quy tắc: tầng càng gần test càng ưu tiên.** *The closer to the test, the higher the priority.* Việc ghi đè là **theo từng key** (merge), không thay cả object `use`.

| Tầng / Layer | Cú pháp / Syntax | Phạm vi / Scope |
|---|---|---|
| 1 | `defineConfig({ use: {...} })` | Toàn bộ |
| 2 | `projects: [{ name, use: {...} }]` | 1 project |
| 3 | `test.use({...})` ở đầu file hoặc trong `test.describe` | 1 file / 1 nhóm |

**Phân biệt / Don't confuse:** `test.use()` (đổi **option** trước khi tạo context, áp cho mọi test trong phạm vi) ≠ `page.setViewportSize()` (đổi **trong lúc** test đang chạy, chỉ trang đó).

### 6.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
// playwright.config.ts
export default defineConfig({
  use: { baseURL: 'https://crm.anhtester.com', locale: 'en-US' },               // tầng 1
  projects: [
    { name: 'chromium',    use: { ...devices['Desktop Chrome'] } },
    { name: 'chromium-vi', use: { ...devices['Desktop Chrome'], locale: 'vi-VN' } }, // tầng 2
  ],
});
```
```ts
// tests/crm/layout.spec.ts
import { test } from '@playwright/test';

test.use({ viewport: { width: 1920, height: 1080 } });          // tầng 3 cho cả file

test('màn hình lớn', async ({ page }) => {
  console.log(page.viewportSize());
});

test.describe('màn hình nhỏ', () => {
  test.use({ viewport: { width: 800, height: 600 } });          // tầng 3 cho describe

  test('menu vẫn dùng được', async ({ page }) => {
    console.log(page.viewportSize());
  });
});
```

Giải thích từng phần / Line by line:
1. Tầng 1: mọi project có `baseURL` và `locale: 'en-US'`.
2. Project `chromium-vi` ghi đè **chỉ** `locale`, vẫn giữ `baseURL` của tầng 1 (merge theo key).
3. `test.use` ở top-level file → mọi test trong file dùng viewport 1920×1080.
4. `test.use` trong describe → thắng cấp file vì gần hơn.

Kết quả:
```
{ width: 1920, height: 1080 }   ← màn hình lớn
{ width: 800, height: 600 }     ← menu vẫn dùng được
```

> ⚠️ `devices['Desktop Chrome']` cũng chứa `viewport` (1280×720). Nếu em đặt `viewport` ở **tầng 1** rồi project dùng device ở **tầng 2**, thì viewport của device sẽ **thắng**. Muốn đổi, đặt viewport **sau** spread ở tầng 2: `{ ...devices['Desktop Chrome'], viewport: { width: 1440, height: 900 } }`.

**Ví dụ 1 — đọc giá trị hiệu lực / Example 1: resolved values**

```ts
test('in cấu hình hiệu lực', async ({ baseURL, locale, viewport }, testInfo) => {
  console.log(testInfo.project.name, baseURL, locale, viewport);
});
```
1. `baseURL`, `locale`, `viewport` cũng là **fixture** — em có thể nhận chúng như `page`.
2. `testInfo.project.name` cho biết đang chạy project nào.

Kết quả (file không có `test.use`):
```
chromium https://crm.anhtester.com en-US { width: 1280, height: 720 }
chromium-vi https://crm.anhtester.com vi-VN { width: 1280, height: 720 }
```

**Ví dụ 2 — `test.use` cho một nhóm / Example 2**

Xem đoạn code ở trên: test `menu vẫn dùng được` in `{ width: 800, height: 600 }` — tầng 3 (describe) thắng tầng 3 (file).

**Ví dụ 3 (nâng cao) — option tự định nghĩa / Example 3: custom fixture option**

Em có thể **tự tạo option** rồi đặt nó trong `use`:
```ts
// fixtures.ts
import { test as base } from '@playwright/test';

export type Options = { crmRole: 'admin' | 'staff' };

export const test = base.extend<Options>({
  crmRole: ['admin', { option: true }],     // (1) giá trị mặc định + đánh dấu là option
});
export { expect } from '@playwright/test';
```
```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';
import type { Options } from './fixtures';

export default defineConfig<Options>({    // (2) generic để TS hiểu option mới
  projects: [
    { name: 'as-admin', use: { crmRole: 'admin' } },
    { name: 'as-staff', use: { crmRole: 'staff' } },
  ],
});
```
```ts
// tests/role.spec.ts
import { test } from '../fixtures';
test('vai trò hiện tại', async ({ crmRole }) => console.log(crmRole));   // (3)
```
1. `{ option: true }` cho phép cấu hình giá trị qua `use`.
2. `defineConfig<Options>` → TypeScript gợi ý `crmRole` trong `use`.
3. Test nhận `crmRole` như mọi fixture khác.

Kết quả: `[as-admin]` in `admin`, `[as-staff]` in `staff`.

### 6.3 Ứng dụng thực tế / Real-world Playwright usage

Trong CRM, trang **Reports** có bảng rộng, cần màn hình lớn; còn trang Login thì không.

❌ **Bad** — đổi viewport toàn cục chỉ vì 1 file:
```ts
use: { viewport: { width: 2560, height: 1440 } }    // mọi test bị ảnh hưởng (và vẫn thua device ở tầng 2!)
```
✅ **Good** — chỉ file Reports dùng `test.use`, Page Object giữ nguyên:
```ts
// tests/crm/reports.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';

test.use({ viewport: { width: 1920, height: 1080 } });

test.beforeEach(async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await login.expectLoggedIn();
});

test('mở trang Reports', async ({ page }) => {
  await page.locator('#side-menu').getByRole('link', { name: 'Reports' }).click();
  await expect(page).toHaveURL(/reports/);
});
```

### 6.4 Best Practices

| ❌ Sai / Wrong | Lỗi / Error | ✅ Sửa / Fix |
|---|---|---|
| Gọi `test.use()` **bên trong** `test(...)` | Báo lỗi: chỉ được gọi ở top-level file hoặc trong `describe` | Đưa ra ngoài |
| `test.use({ browserName: 'firefox' })` trong `describe` | Lỗi vì đổi browser buộc phải tạo worker mới | Đặt ở project hoặc top-level file |
| Tưởng tầng 1 thắng tầng 2 | Device ghi đè viewport bạn đặt ở tầng 1 | Đặt viewport **sau** spread device ở tầng 2 |
| Đặt `retries` trong `use` | `retries` là option top-level/project, không phải fixture | `defineConfig({ retries })` |

**Senior:** giữ tầng 3 **hiếm** — nếu nhiều file cùng dùng một `test.use`, hãy nâng nó thành project. Nhớ: thuộc tính viết **sau** spread sẽ thắng.

---

## 7. `headless`, `viewport`, `baseURL` — bỏ URL CRM viết cứng / Removing hard-coded URLs

### 7.1 Kiến thức nền tảng / Foundations

- **`headless`**: chạy trình duyệt **không có cửa sổ** (`true`, mặc định) hay **có cửa sổ** (`false`). Headless nhanh hơn, dùng cho CI; headed để quan sát khi viết/debug. *Run the browser without a visible window.*
- **`viewport`**: kích thước vùng hiển thị trang (px). Mặc định 1280×720. `null` = theo kích thước cửa sổ thật. *Page area size; affects responsive layout.*
- **`baseURL`**: địa chỉ gốc; `page.goto('/path')`, `request.get('/api/...')`, `page.waitForURL('/path')`... sẽ ghép với nó. *Base address prepended to relative URLs.*

Vì sao `baseURL` quan trọng: nếu 100 test viết `page.goto('https://crm.anhtester.com/admin/clients')`, khi chuyển sang staging em phải sửa 100 chỗ. Với `baseURL`, chỉ sửa **1 chỗ** (hoặc 1 biến môi trường).

**Quy tắc ghép URL / URL joining** (theo chuẩn `new URL(path, baseURL)`):

| baseURL | `goto(...)` | URL thực / Result |
|---|---|---|
| `https://crm.anhtester.com` | `/admin/clients` | `https://crm.anhtester.com/admin/clients` |
| `https://crm.anhtester.com/admin/` | `clients` | `https://crm.anhtester.com/admin/clients` |
| `https://crm.anhtester.com/admin` (thiếu `/` cuối) | `clients` | `https://crm.anhtester.com/clients` ⚠️ |
| `https://crm.anhtester.com/admin/` | `/clients` | `https://crm.anhtester.com/clients` ⚠️ (`/` đầu = từ gốc domain) |
| bất kỳ | `https://book.anhtester.com/` | `https://book.anhtester.com/` (URL tuyệt đối bỏ qua baseURL) |

**Phân biệt / Don't confuse:** `headless: false` (option cố định trong config) vs `--headed` (cờ CLI tạm thời) vs `--debug` (headed + dừng từng bước + Inspector).

### 7.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
use: {
  headless: true,                               // (1)
  viewport: { width: 1366, height: 768 },       // (2)
  baseURL: 'https://crm.anhtester.com',         // (3)
}
```
1. `true` = không mở cửa sổ. CLI `--headed` ghi đè thành `false`.
2. Object `{ width, height }` (pixel).
3. Chỉ là domain → không cần `/` cuối; luôn `goto('/...')`.

**Ví dụ 1 — headed tạm thời / Example 1**
```powershell
npx playwright test tests/crm/login.spec.ts --headed --project=chromium
```
Kết quả: cửa sổ Chromium bật lên, em thấy form Login được điền rồi tự đóng. Config không đổi.

**Ví dụ 2 — viewport / Example 2**
```ts
test.use({ viewport: { width: 375, height: 667 } });

test('kích thước', async ({ page }) => {
  await page.goto('/admin/authentication');
  console.log(page.viewportSize());
  console.log(await page.evaluate(() => window.innerWidth));
});
```
1. `test.use` đặt viewport cỡ điện thoại.
2. `page.viewportSize()` đọc từ phía Playwright.
3. `window.innerWidth` đọc từ **bên trong trang** — xác nhận trang thật sự thấy 375px.

Kết quả:
```
{ width: 375, height: 667 }
375
```

**Ví dụ 3 — baseURL cho API / Example 3: baseURL with the request fixture**
```ts
// tests/book-api/book.api.spec.ts — project book-api có use.baseURL = 'https://book.anhtester.com'
import { test, expect } from '@playwright/test';

test('GET /api/book trả về list', async ({ request }) => {
  const res = await request.get('/api/book', { params: { limit: 5, page: 1 } });  // (1)
  expect(res.ok()).toBeTruthy();                                                   // (2)
  const body = await res.json();
  expect(Array.isArray(body.list)).toBe(true);                                     // (3)
});
```
1. `request` fixture cũng dùng `baseURL` → URL thực `https://book.anhtester.com/api/book?limit=5&page=1`.
2. Status 2xx.
3. API trả về `{ list: [...], ... }`.

Kết quả: `1 passed`.

### 7.3 Ứng dụng thực tế / Real-world Playwright usage

❌ **Bad:**
```ts
export class CustomersPage {
  constructor(private page: Page) {}
  async open() { await this.page.goto('https://crm.anhtester.com/admin/clients'); }  // URL cứng
}
```
✅ **Good:**
```ts
// pages/customers.page.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class CustomersPage {
  static readonly path = '/admin/clients';
  readonly table: Locator;
  readonly search: Locator;
  readonly newCustomer: Locator;

  constructor(private readonly page: Page) {
    this.table = page.locator('#clients');
    this.search = page.locator('input[type="search"][aria-controls="clients"]');
    this.newCustomer = page.getByRole('link', { name: 'New Customer' });
  }

  async open() {
    await this.page.goto(CustomersPage.path);            // ghép với baseURL
    await expect(this.table).toBeVisible();
  }

  async searchFor(text: string) {
    await this.search.fill(text);
    await expect(this.table).toContainText(text);
  }
}
```
Vì sao tốt: Page Object chỉ biết **đường dẫn tương đối**; domain thuộc về cấu hình/môi trường → cùng class chạy được trên dev, staging, prod.

### 7.4 Best Practices

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| `headless: false` commit lên repo | Để mặc định, dùng `--headed` khi cần |
| `baseURL` có path nhưng thiếu `/` cuối | Thêm `/` cuối, và dùng path **không** có `/` đầu |
| `page.goto(process.env.CRM_URL + '/admin')` tự ghép chuỗi | `page.goto('/admin')` |
| Viewport quá nhỏ làm menu CRM thu gọn → locator không thấy | Chọn viewport khớp người dùng thật (≥1280 cho trang admin) |
| `expect(page).toHaveURL('https://crm.anhtester.com/admin/')` | `toHaveURL(/\/admin\/?$/)` — không phụ thuộc domain |

**Senior:** `baseURL` **luôn** đến từ biến môi trường (mục 11); assertion URL dùng regex/đường dẫn tương đối.

---

## 8. `locale` và `timezoneId` — cố định ngôn ngữ, múi giờ / Fixing language & time zone

### 8.1 Kiến thức nền tảng / Foundations

Máy em ở Việt Nam (GMT+7, tiếng Việt), máy CI ở Mỹ hoặc chạy UTC (tiếng Anh). Cùng một test kiểm tra "ngày = 27/11/2026" có thể **pass ở máy em, fail trên CI** vì lúc 01:30 sáng ở VN thì ở UTC vẫn là **hôm trước**. Định dạng số `1.234,5` (vi) vs `1,234.5` (en) cũng khác.

- **`locale`**: ngôn ngữ/vùng của trình duyệt (`navigator.language`, header `Accept-Language`, định dạng `Intl`). Ví dụ `'vi-VN'`, `'en-US'`. *Browser language/region.*
- **`timezoneId`**: múi giờ trình duyệt dùng cho `Date`, theo chuẩn IANA, ví dụ `'Asia/Ho_Chi_Minh'`, `'UTC'`. *Browser time zone (IANA id).*

**Phân biệt quan trọng / Important distinction:**

| | Ảnh hưởng / Affects | Không ảnh hưởng / Doesn't affect |
|---|---|---|
| `timezoneId` | JavaScript **trong trình duyệt** (`new Date()` trên trang) | Code Node.js của test, giờ **server** |
| `locale` | `navigator.language`, `Accept-Language`, `Intl` trong trang | Ngôn ngữ mà server **lưu trong tài khoản** (CRM có "Default Language" theo user/khách hàng) |

### 8.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
use: {
  locale: 'en-US',                    // (1)
  timezoneId: 'Asia/Ho_Chi_Minh',     // (2)
}
```
1. Mã ngôn ngữ BCP 47 (`ngôn-ngữ-VÙNG`).
2. Tên múi giờ IANA (không dùng `'GMT+7'`).

CRM không có trang nào "chỉ để hiển thị giờ", nên các ví dụ dưới dùng **`page.setContent()`** với HTML nhỏ tự viết để quan sát rõ.

**Ví dụ 1 — ngôn ngữ trình duyệt / Example 1**
```ts
test.use({ locale: 'vi-VN' });

test('locale', async ({ page }) => {
  console.log(await page.evaluate(() => navigator.language));
  console.log(await page.evaluate(() => (1234567.89).toLocaleString()));
});
```
1. `navigator.language` trả về locale đã cấu hình.
2. `toLocaleString()` không truyền locale → dùng locale của trình duyệt.

Kết quả:
```
vi-VN
1.234.567,89
```
Đổi thành `en-US` → `en-US` và `1,234,567.89`.

**Ví dụ 2 — cùng một thời điểm, hai múi giờ / Example 2**
```ts
const html = `<p id="t"></p>
<script>
  // Thời điểm cố định / fixed instant: 2026-11-26T18:30:00Z
  document.getElementById('t').textContent =
    new Date('2026-11-26T18:30:00Z').toLocaleString('en-GB');
</script>`;

for (const tz of ['UTC', 'Asia/Ho_Chi_Minh']) {
  test.describe(tz, () => {
    test.use({ timezoneId: tz });
    test(`hiển thị giờ ở ${tz}`, async ({ page }) => {
      await page.setContent(html);
      console.log(tz, await page.locator('#t').textContent());
    });
  });
}
```
1. HTML nhỏ in ra một thời điểm cố định theo múi giờ **của trình duyệt**.
2. Vòng `for` tạo 2 `describe`, mỗi cái `test.use` một múi giờ.

Kết quả:
```
UTC 26/11/2026, 18:30:00
Asia/Ho_Chi_Minh 27/11/2026, 01:30:00
```
→ khác cả **ngày**! Đây là nguồn gốc của rất nhiều test flaky.

**Ví dụ 3 (nâng cao) — kết hợp Clock API để cố định "bây giờ" / Example 3: with page.clock**
```ts
test.use({ locale: 'vi-VN', timezoneId: 'Asia/Ho_Chi_Minh' });

test('hôm nay theo giờ VN', async ({ page }) => {
  await page.clock.setFixedTime(new Date('2026-11-26T18:30:00Z'));   // (1)
  await page.setContent(`<p id="d"></p><script>
    document.getElementById('d').textContent = new Date().toLocaleDateString();
  </script>`);
  await expect(page.locator('#d')).toHaveText('27/11/2026');          // (2)
});
```
1. `page.clock.setFixedTime` làm `new Date()` trong trang luôn trả về thời điểm này.
2. Locale vi-VN + giờ VN → `27/11/2026`.

Kết quả: `1 passed` trên **mọi** máy, mọi múi giờ hệ điều hành.

### 8.3 Ứng dụng thực tế / Real-world Playwright usage

Trong CRM, cột **Date Created** của bảng Customers được server định dạng theo cài đặt hệ thống CRM, còn các date picker phía client dùng giờ trình duyệt.

❌ **Bad** — tính "hôm nay" bằng giờ & locale của máy Node:
```ts
const today = new Date().toLocaleDateString();      // phụ thuộc máy chạy test!
await expect(page.getByRole('cell', { name: today })).toBeVisible();
```
Pass ở máy em, fail trên CI chạy UTC hoặc locale khác.

✅ **Good** — cố định cấu hình và tính ngày theo cùng một múi giờ:
```ts
// playwright.config.ts (trích)
use: { locale: 'en-US', timezoneId: 'Asia/Ho_Chi_Minh' }
```
```ts
// utils/date.ts
export function todayIn(timeZone: string): string {
  // en-CA cho định dạng YYYY-MM-DD; đổi cho khớp định dạng ngày mà CRM của em hiển thị
  return new Intl.DateTimeFormat('en-CA', { timeZone, year: 'numeric', month: '2-digit', day: '2-digit' })
    .format(new Date());
}
```
```ts
// trong test, sau khi tạo customer có tên duy nhất / after creating a unique customer
import { CustomersPage } from '../../pages/customers.page';
import { todayIn } from '../../utils/date';

const customers = new CustomersPage(page);
await customers.open();
await customers.searchFor(companyName);                    // companyName = `ACME ${Date.now()}`
const row = customers.table.locator('tbody tr').filter({ hasText: companyName });
await expect(row).toContainText(todayIn('Asia/Ho_Chi_Minh'));
```
(Lưu ý: định dạng ngày thực tế trên CRM phụ thuộc cài đặt hệ thống — hãy xem DOM và chỉnh hàm cho khớp. Ngày tạo do **server** ghi, nên múi giờ cần khớp với múi giờ server CRM.)

### 8.4 Best Practices

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| `timezoneId: 'GMT+7'` | Dùng IANA: `'Asia/Ho_Chi_Minh'` |
| Nghĩ `timezoneId` đổi giờ của Node | Không; Node vẫn theo máy. Dùng `Intl.DateTimeFormat({ timeZone })` |
| Không đặt locale → CI khác ngôn ngữ | Luôn đặt `locale` + `timezoneId` ở tầng 1 |
| Assert chuỗi ngày cứng mà không cố định clock | Dùng `page.clock` hoặc tính động |

**Senior:** ghi rõ trong config *vì sao chọn múi giờ này* (thường = múi giờ người dùng chính/ server). Cần test đa vùng → tạo project riêng (`chromium-us` với `timezoneId: 'America/New_York'`, `locale: 'en-US'`).

---

## 9. `screenshot`, `video`, `trace` khi test lỗi / Evidence on failure

### 9.1 Kiến thức nền tảng / Foundations

Khi test fail trên CI lúc 2 giờ sáng, em không ngồi xem được. Cần **"hộp đen máy bay"**:

| Công cụ / Tool | Giống như / Like | Nội dung / Content | Dung lượng / Size |
|---|---|---|---|
| **screenshot** | Ảnh chụp hiện trường | 1 ảnh PNG lúc test kết thúc | Nhỏ |
| **video** | Camera hành trình | File `.webm` toàn bộ test | Trung bình–lớn |
| **trace** | Hộp đen đầy đủ | Từng action, DOM snapshot trước/sau, network, console, source | Lớn nhưng giá trị nhất |

*Screenshot = final state; video = what happened visually; trace = full time-travel debugging (DOM, network, console, actions).*

Các mode / Modes:

| Option | Giá trị / Values |
|---|---|
| `screenshot` | `'off'` (mặc định), `'on'`, `'only-on-failure'`, hoặc `{ mode, fullPage }` |
| `video` | `'off'` (mặc định), `'on'`, `'retain-on-failure'`, `'on-first-retry'`, hoặc `{ mode, size }` |
| `trace` | `'off'` (mặc định), `'on'`, `'retain-on-failure'`, `'on-first-retry'`, `'on-all-retries'`, `'retain-on-first-failure'` |

File được lưu trong `test-results/<tên-test>-<project>/` (đổi bằng `outputDir`) và **đính kèm** vào HTML report.

### 9.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
export default defineConfig({
  outputDir: 'test-results',                                    // (1)
  reporter: [['html', { open: 'never' }]],                      // (2)
  retries: 1,
  use: {
    screenshot: 'only-on-failure',                              // (3)
    video: 'retain-on-failure',                                 // (4)
    trace: 'on-first-retry',                                    // (5)
  },
});
```
1. Thư mục chứa artifact (mặc định `test-results`, bị **xóa sạch** mỗi lần chạy).
2. HTML report hiển thị artifact kèm test.
3. Chụp ảnh chỉ khi fail.
4. Quay video mọi test nhưng **chỉ giữ** khi fail.
5. Ghi trace ở lần **retry đầu tiên** — cần `retries ≥ 1`; nếu `retries: 0` sẽ **không bao giờ** có trace!

**Ví dụ 1 — screenshot khi fail / Example 1**
```ts
test('cố ý fail', async ({ page }) => {
  await page.goto('/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Không tồn tại' })).toBeVisible();
});
```
Kết quả (trích):
```
  ✘  1 [chromium] › demo.spec.ts:3:5 › cố ý fail
    attachment #1: screenshot (image/png) ──────────
    test-results\demo-cố-ý-fail-chromium\test-failed-1.png
```

**Ví dụ 2 — mở trace & report / Example 2**
```powershell
npx playwright test demo.spec.ts --project=chromium --retries=1
npx playwright show-report
npx playwright show-trace "test-results\demo-cố-ý-fail-chromium-retry1\trace.zip"
```
1. Chạy với 1 lần retry → lần retry có trace.
2. Mở HTML report; bấm vào test → tab Trace.
3. Hoặc mở trực tiếp file trace (tên thư mục thực tế có thể khác — xem trong `test-results`).

Kết quả: Trace Viewer mở ra với timeline, danh sách action, DOM snapshot Before/After, tab Network, Console.

**Ví dụ 3 (nâng cao) — tùy biến & đính kèm thủ công / Example 3**
```ts
use: {
  screenshot: { mode: 'only-on-failure', fullPage: true },                  // (1)
  video: { mode: 'retain-on-failure', size: { width: 1280, height: 720 } }, // (2)
  trace: process.env.CI ? 'on-first-retry' : 'retain-on-failure',          // (3)
}
```
```ts
test('điền form customer', async ({ page }, testInfo) => {
  await page.goto('/admin/clients/client');
  await page.getByLabel('Company').fill(`ACME ${Date.now()}`);
  await testInfo.attach('form-sau-khi-dien', {                              // (4)
    body: await page.screenshot(), contentType: 'image/png',
  });
});
```
1. Chụp toàn trang (cả phần phải cuộn).
2. Video độ phân giải cố định.
3. Local: giữ trace mọi lần fail (không cần retry); CI: chỉ lần retry (tiết kiệm).
4. Chủ động đính kèm ảnh vào report ở bước quan trọng — hiện trong HTML report dù test pass.

### 9.3 Ứng dụng thực tế / Real-world Playwright usage

❌ **Bad 1:**
```ts
use: { screenshot: 'on', video: 'on', trace: 'on' }
```
500 test → hàng GB artifact mỗi lượt, CI chậm, hết dung lượng.

❌ **Bad 2:** `trace: 'on-first-retry'` + `retries: 0` → test fail nhưng **không có trace**.

✅ **Good** (dùng cho bộ test CRM):
```ts
retries: process.env.CI ? 1 : 0,
use: {
  screenshot: 'only-on-failure',
  video: 'retain-on-failure',
  trace: process.env.CI ? 'on-first-retry' : 'retain-on-failure',
}
```
Trên CI, upload `playwright-report/` làm artifact (thời hạn lưu ngắn, ví dụ 7–14 ngày) để cả team tải về xem.

### 9.4 Best Practices

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| Lưu file quan trọng vào `test-results/` | Thư mục này bị xóa mỗi lần chạy — lưu chỗ khác |
| Commit `test-results/`, `playwright-report/` | Thêm vào `.gitignore` |
| Chia sẻ trace công khai | Trace chứa **giá trị đã gõ (kể cả mật khẩu)**, cookie, request → chỉ chia sẻ nội bộ |
| `page.screenshot({ path: 'a.png' })` khắp nơi | Dùng option `screenshot` + `testInfo.attach` |

**Senior:** trace là công cụ debug số 1; biết đọc trace nhanh = sửa lỗi CI nhanh. Cân bằng giữa **giá trị điều tra** và **chi phí lưu trữ**.

---

## 10. Vì sao tách URL, tài khoản ra khỏi code / Why externalize URLs & credentials

### 10.1 Kiến thức nền tảng / Foundations

Nguyên tắc **"Code là công thức, cấu hình là nguyên liệu"**: công thức nấu phở (code test) không đổi, nhưng nguyên liệu (URL, tài khoản) mỗi nhà hàng (môi trường) mỗi khác. *Separate code (logic) from configuration (values that change per environment) — factor III "Config" of the Twelve-Factor App.*

Lý do / Reasons:
1. **Bảo mật / Security:** mật khẩu trong Git = ai đọc được repo (kể cả sau khi xóa — vẫn còn trong lịch sử commit) đều thấy.
2. **Đa môi trường / Multiple environments:** cùng code chạy dev/staging/prod chỉ bằng cách đổi biến.
3. **Mỗi người một tài khoản / Per-person accounts:** tester A, B, CI dùng tài khoản khác nhau mà không sửa code.
4. **Bảo trì / Maintenance:** đổi mật khẩu → sửa 1 chỗ, không sửa 30 file test.

**Biến môi trường là gì? / What is an environment variable?** Là cặp `TÊN=giá-trị` mà hệ điều hành gắn cho một tiến trình (và tiến trình con kế thừa). Node.js đọc qua `process.env.TÊN` (luôn là **string** hoặc `undefined`).

| Nên tách / Externalize | Không cần tách / Keep in code |
|---|---|
| Base URL, API URL | Đường dẫn tương đối `/admin/clients` |
| Username, password, API token | Text cố định trên UI "Login" |
| Cờ môi trường (ENV, CI) | Logic test, locator |

### 10.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
const url = process.env.CRM_URL;            // (1) string | undefined
const user = process.env.CRM_USER ?? '';    // (2) mặc định rỗng
```
1. Kiểu TypeScript là `string | undefined` — biến có thể chưa được đặt.
2. `??` lấy giá trị bên phải khi bên trái là `null/undefined`.

**Ví dụ 1 — đặt biến trong PowerShell rồi đọc / Example 1**
```powershell
$env:CRM_URL = 'https://crm.anhtester.com'
node -e "console.log(process.env.CRM_URL)"
```
Kết quả: `https://crm.anhtester.com`. Biến chỉ sống trong **cửa sổ PowerShell hiện tại** (và tiến trình con).

**Ví dụ 2 — biến chưa đặt & kiểu string / Example 2**
```ts
console.log(process.env.KHONG_TON_TAI);     // undefined
process.env.RETRIES = '2';
console.log(typeof process.env.RETRIES);    // 'string' → cần Number(...)
console.log(Number(process.env.RETRIES) + 1);
```
Kết quả:
```
undefined
string
3
```

**Ví dụ 3 (nâng cao) — hàm bắt buộc có biến / Example 3: requireEnv**
```ts
export function requireEnv(name: string): string {
  const value = process.env[name];                                          // (1)
  if (!value) throw new Error(`Thiếu biến môi trường / Missing env var: ${name}`); // (2)
  return value;                                                             // (3)
}
const password = requireEnv('CRM_PASSWORD');
```
1. Đọc biến theo tên động.
2. Rỗng hoặc chưa đặt → ném lỗi rõ ràng.
3. Từ đây TypeScript biết chắc là `string`.

Kết quả khi thiếu: `Error: Thiếu biến môi trường / Missing env var: CRM_PASSWORD` — báo **ngay, rõ ràng**, thay vì test fail mơ hồ ở bước login.

### 10.3 Ứng dụng thực tế / Real-world Playwright usage

❌ **Bad:**
```ts
await login.login('admin@company.com', 'P@ssw0rd123');   // ❌ bí mật nằm trong Git mãi mãi (ví dụ giả)
```
✅ **Good:**
```ts
import { requireEnv } from '../../utils/env';
await login.login(requireEnv('CRM_USER'), requireEnv('CRM_PASSWORD'));
```

### 10.4 Best Practices

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| `process.env.CRM_PASSWORD!` khắp nơi (dấu `!` chỉ "lừa" TypeScript) | Một hàm `requireEnv` kiểm tra thật |
| `console.log(process.env.CRM_PASSWORD)` để debug | Không bao giờ in bí mật; log CI có thể bị nhiều người xem |
| Tên biến lộn xộn `url`, `Pass`, `crmUser` | Quy ước `UPPER_SNAKE_CASE`, có tiền tố hệ thống: `CRM_`, `BOOK_` |

**Senior:** kiểm tra biến **lúc khởi động** (fail fast) và có tài liệu liệt kê mọi biến cần thiết (`.env.example`, mục 13).

---

## 11. Tạo file `.env` và đọc bằng `dotenv` / Creating `.env` and reading it with dotenv

### 11.1 Kiến thức nền tảng / Foundations

Gõ `$env:...` mỗi lần mở terminal rất mệt. **File `.env`** là file văn bản chứa các dòng `TÊN=giá-trị`; thư viện **`dotenv`** đọc file này và **nạp vào `process.env`**.
*`.env` is a plain-text file of KEY=value lines; the `dotenv` package loads them into `process.env`.*

Quy tắc quan trọng: **mặc định dotenv KHÔNG ghi đè** biến đã tồn tại. Nghĩa là biến đặt từ terminal/CI **thắng** giá trị trong file `.env`. Đây là tính năng tốt: CI có thể ghi đè. (Muốn ngược lại: `override: true`.) *By default dotenv never overrides variables that are already set.*

| | Biến hệ thống (`$env:`) | File `.env` |
|---|---|---|
| Sống bao lâu | Đến khi đóng terminal | Vĩnh viễn trên đĩa |
| Ai thấy | Tiến trình hiện tại + con | Ai mở được file |
| Ưu tiên (mặc định) | **Cao hơn** | Thấp hơn |

### 11.2 Cú pháp và cách sử dụng / Syntax & usage

Cài đặt (một lần) / Install once: `npm install -D dotenv`

File `.env` ở thư mục gốc:
```dotenv
# .env — KHÔNG commit / do NOT commit
CRM_URL=https://crm.anhtester.com
CRM_USER=your-email@example.com
CRM_PASSWORD=change-me
BOOK_URL=https://book.anhtester.com
```
Cú pháp: `KEY=value`; dòng bắt đầu `#` là comment; giá trị có khoảng trắng hoặc `#` thì đặt trong nháy: `TITLE="Hello # world"`; **không** có dấu cách quanh `=`.

Nạp trong config / Load in config:
```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';
import dotenv from 'dotenv';                                    // (1)
import path from 'node:path';                                   // (2)

dotenv.config({ path: path.resolve(__dirname, '.env') });       // (3)

export default defineConfig({
  use: { baseURL: process.env.CRM_URL },                        // (4)
});
```
1. Import thư viện.
2. Module `path` của Node để tạo đường dẫn tuyệt đối.
3. `__dirname` = thư mục chứa file config → đọc đúng `.env` dù em đứng ở thư mục nào khi chạy lệnh. *(Nếu dự án là ESM thuần với `"type": "module"` thì `__dirname` không tồn tại; dùng `import.meta.dirname` (Node ≥ 20.11) hoặc `path.resolve(process.cwd(), '.env')`.)*
4. Dùng giá trị đã nạp.

> 💡 Vì sao nạp trong **config**? Playwright nạp file config trong tiến trình chính **và** trong từng worker → mọi test, fixture, Page Object đều thấy `process.env.CRM_USER`.

**Ví dụ 1 — đọc giá trị / Example 1**
```ts
test('đọc env', async () => {
  console.log(process.env.CRM_URL);
  console.log(process.env.CRM_PASSWORD ? '***đã có / set***' : 'THIẾU / MISSING');
});
```
1. In URL (không bí mật).
2. Với mật khẩu chỉ in **có hay không**, không in giá trị.

Kết quả:
```
https://crm.anhtester.com
***đã có / set***
```

**Ví dụ 2 — biến hệ thống thắng file / Example 2: system env wins**
```powershell
$env:CRM_URL = 'https://other.example.com'
npx playwright test env.spec.ts
Remove-Item Env:CRM_URL
```
Kết quả: test in `https://other.example.com` — vì dotenv không ghi đè. Dòng 3 xóa biến để lần sau quay về giá trị trong `.env`.

**Ví dụ 3 (nâng cao) — module env có kiểu & kiểm tra / Example 3: typed env module**
```ts
// utils/env.ts
function required(name: string): string {
  const v = process.env[name];
  if (!v) throw new Error(`Missing env var ${name}. Xem / see .env.example`);
  return v;
}

export const env = {
  get crmUrl() { return required('CRM_URL'); },                             // (1)
  get crmUser() { return required('CRM_USER'); },
  get crmPassword() { return required('CRM_PASSWORD'); },
  get bookUrl() { return process.env.BOOK_URL ?? 'https://book.anhtester.com'; }, // (2)
  get retries() { return Number(process.env.RETRIES ?? 0); },                // (3)
};
```
```ts
// tests/crm/login.spec.ts
import { env } from '../../utils/env';
await login.login(env.crmUser, env.crmPassword);
```
1. Dùng **getter** → chỉ đọc khi được gọi, nên import module này ở đâu cũng an toàn (kể cả trước khi dotenv chạy), và test API không cần `CRM_PASSWORD` sẽ không bị lỗi oan.
2. Biến không bắt buộc có giá trị mặc định.
3. Chuyển string → number.

Kết quả: mọi nơi dùng `env.crmUser` có kiểu `string`; gõ sai tên (`env.crmUsr`) → TypeScript báo lỗi ngay; thiếu biến → lỗi rõ ràng.

### 11.3 Ứng dụng thực tế / Real-world Playwright usage

❌ **Bad** — gọi dotenv rải rác trong từng test với đường dẫn mặc định:
```ts
import 'dotenv/config';                     // đọc .env theo thư mục ĐANG ĐỨNG (cwd)
test('login', async ({ page }) => {
  await page.goto(process.env.CRM_URL + '/admin/authentication');
});
```
Chạy từ thư mục khác → không tìm thấy `.env` (dotenv **im lặng**), URL thành `"undefined/admin/authentication"`.

✅ **Good** — nạp một lần trong config, baseURL từ env, Page Object dùng đường dẫn tương đối, tài khoản qua `env`:
```ts
// tests/crm/login.spec.ts
import { test } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { env } from '../../utils/env';

test('đăng nhập CRM / login', async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();                              // '/admin/authentication' + baseURL
  await login.login(env.crmUser, env.crmPassword);
  await login.expectLoggedIn();
});
```

### 11.4 Best Practices

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| `CRM_URL = https://...` (có dấu cách) | `CRM_URL=https://...` |
| File tên `env` hoặc `.env.txt` (Notepad tự thêm `.txt`) | Tên chính xác `.env`; kiểm tra bằng `Get-ChildItem -Force` |
| Mong `RETRIES=2` là số | Luôn là string → `Number(...)` |
| Bản dotenv mới in dòng thông báo khi nạp | `dotenv.config({ path, quiet: true })` (nếu phiên bản hỗ trợ) |
| Nghĩ thiếu file `.env` sẽ báo lỗi | dotenv **im lặng** khi thiếu file → luôn validate bằng `required()` |

**Senior:** một chỗ nạp env duy nhất, một module `env` có kiểu, validate fail-fast, không log bí mật.

---

## 12. Chạy trên nhiều môi trường dev, staging, prod / Multiple environments

### 12.1 Kiến thức nền tảng / Foundations

Công ty thường có:

| Môi trường / Env | Mục đích / Purpose | Dữ liệu / Data | Test được phép / Allowed tests |
|---|---|---|---|
| **dev** | Lập trình viên thử code mới | Rác, reset thường xuyên | Mọi test |
| **staging** (UAT) | Bản sao gần giống production | Giả lập thật | Mọi test, regression |
| **prod** | Khách hàng thật dùng | **Dữ liệu thật** | Chỉ **smoke read-only** |

Cách làm: mỗi môi trường **một file** `.env.dev`, `.env.staging`, `.env.prod`. Biến **`ENV`** quyết định nạp file nào: `ENV=staging` → `.env.staging`.
*One env file per environment; the `ENV` variable selects which file is loaded.*

### 12.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import dotenv from 'dotenv';
import path from 'node:path';

const ENV = process.env.ENV ?? 'dev';                                            // (1)
const allowed = ['dev', 'staging', 'prod'];
if (!allowed.includes(ENV)) throw new Error(`ENV không hợp lệ / invalid: ${ENV}`); // (2)

dotenv.config({ path: path.resolve(__dirname, `.env.${ENV}`) });               // (3)
dotenv.config({ path: path.resolve(__dirname, '.env') });                       // (4)

export default defineConfig({
  testDir: './tests',
  grepInvert: ENV === 'prod' ? /@destructive/ : undefined,                      // (5)
  metadata: { environment: ENV },                                               // (6)
  use: { baseURL: process.env.CRM_URL },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
```
1. Mặc định `dev` nếu không đặt.
2. Gõ nhầm `ENV=stagging` → báo lỗi ngay thay vì âm thầm nạp file không tồn tại.
3. Nạp file riêng của môi trường.
4. Nạp `.env` chung (tùy chọn, ví dụ tài khoản cá nhân). Vì dotenv không ghi đè, giá trị ở `.env.<env>` (nạp trước) được ưu tiên; biến hệ thống/CI ưu tiên cao nhất.
5. Trên prod, tự loại mọi test có tag `@destructive` (tạo/sửa/xóa dữ liệu).
6. Ghi môi trường vào metadata của report.

**Cách đặt `ENV` / Setting ENV:**

| Shell | Lệnh / Command |
|---|---|
| **Windows PowerShell** | `$env:ENV='staging'; npx playwright test` |
| Windows CMD | `set ENV=staging&& npx playwright test` |
| macOS/Linux bash | `ENV=staging npx playwright test` |
| Mọi hệ điều hành (qua **cross-env**) | `npx cross-env ENV=staging playwright test` |

> ⚠️ Trong PowerShell, `$env:ENV='staging'` **còn hiệu lực đến khi đóng cửa sổ**. Lần chạy sau quên đổi lại → vẫn chạy staging! Xóa bằng `Remove-Item Env:ENV`.

**cross-env** là package nhỏ giúp script npm chạy giống nhau trên Windows/macOS/Linux (`npm install -D cross-env`):
```json
{
  "scripts": {
    "test:dev": "cross-env ENV=dev playwright test",
    "test:staging": "cross-env ENV=staging playwright test",
    "test:prod:smoke": "cross-env ENV=prod playwright test --grep @smoke"
  }
}
```
Lợi ích: biến chỉ áp cho **đúng lệnh đó**, không "dính" lại trong terminal như `$env:`.

**Ví dụ 1 — dev mặc định / Example 1**
```powershell
npx playwright test --list
```
Không đặt `ENV` → nạp `.env.dev`. Khi chạy thật, HTML report hiển thị metadata `environment: dev`.

**Ví dụ 2 — staging trên PowerShell / Example 2**
```powershell
$env:ENV='staging'; npx playwright test --project=chromium; Remove-Item Env:ENV
```
1. Đặt `ENV` cho phiên PowerShell.
2. Chạy test — baseURL lấy từ `.env.staging`.
3. Xóa `ENV` để không ảnh hưởng lần sau.

**Ví dụ 3 (nâng cao) — sai tên môi trường & prod an toàn / Example 3**
```powershell
$env:ENV='stagging'; npx playwright test; Remove-Item Env:ENV
```
```
Error: ENV không hợp lệ / invalid: stagging
```
```powershell
npm run test:prod:smoke
```
Chỉ test `@smoke` chạy, và mọi test `@destructive` bị `grepInvert` loại → không đụng dữ liệu thật.

### 12.3 Ứng dụng thực tế / Real-world Playwright usage

Trong khóa học chỉ có một server CRM demo, nên `.env.dev` và `.env.staging` có thể cùng trỏ `https://crm.anhtester.com` (khác tài khoản); `.env.prod` là ví dụ cho hệ thống thật của công ty em.

❌ **Bad** — `if` theo môi trường rải trong test:
```ts
test('login', async ({ page }) => {
  const url = process.env.ENV === 'staging' ? 'https://staging.example.com' : 'https://crm.anhtester.com';
  await page.goto(url + '/admin/authentication');
});
```
✅ **Good** — test **không biết** đang ở môi trường nào; chỉ config biết:
```ts
// tests/crm/customer.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { CustomersPage } from '../../pages/customers.page';
import { env } from '../../utils/env';

test('tạo customer mới', { tag: '@destructive' }, async ({ page }) => {
  const company = `ACME ${Date.now()}`;                            // dữ liệu duy nhất / unique data
  const login = new LoginPage(page);
  await login.goto();
  await login.login(env.crmUser, env.crmPassword);
  await login.expectLoggedIn();

  await page.goto('/admin/clients/client');
  await page.getByLabel('Company').fill(company);
  await page.getByRole('button', { name: 'Save', exact: true }).click();

  const customers = new CustomersPage(page);
  await customers.open();
  await customers.searchFor(company);
  // Dọn dẹp: xóa customer vừa tạo (dùng hàm delete trong Page Object của Bài 10) / clean up afterwards
});
```
Chạy staging: `$env:ENV='staging'; npx playwright test`. Chạy prod: test này tự bị loại nhờ tag `@destructive`.

### 12.4 Best Practices

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| `ENV=staging npx playwright test` trên PowerShell | Lỗi cú pháp — dùng `$env:ENV='staging'; ...` hoặc cross-env |
| Dùng `NODE_ENV` cho môi trường test | `NODE_ENV` có ý nghĩa riêng với nhiều thư viện; dùng `ENV` hoặc `TEST_ENV` |
| Chạy test tạo/xóa dữ liệu trên prod | Tag `@destructive` + `grepInvert` trên prod |
| Không validate ENV | Danh sách cho phép + throw |
| Quên `Remove-Item Env:ENV` | Dùng npm script với cross-env |

**Senior:** prod chỉ smoke read-only với tài khoản quyền tối thiểu; in ra môi trường đang chạy (`metadata`) để không ai nhầm "đây là kết quả staging hay prod?".

---

## 13. Giữ bí mật với `.gitignore` và `.env.example` / Keeping secrets safe

### 13.1 Kiến thức nền tảng / Foundations

- **`.gitignore`**: danh sách mẫu file mà Git **không theo dõi** (không `add`, không commit). *Files Git should ignore.*
- **`.env.example`**: bản **mẫu** của `.env` chỉ có **tên biến** và giá trị giả — **được commit** để đồng đội biết cần những biến nào. *A committed template listing required variables with placeholder values.*

Giống **mẫu đơn trống** (`.env.example`) phát cho mọi người, còn **đơn đã điền thông tin cá nhân** (`.env`) thì mỗi người tự giữ.

| File | Commit? | Chứa / Contains |
|---|---|---|
| `.env`, `.env.dev`, `.env.staging`, `.env.prod` | ❌ Không | Giá trị thật |
| `.env.example` | ✅ Có | Tên biến + giá trị giả |
| `.gitignore` | ✅ Có | Quy tắc bỏ qua |

### 13.2 Cú pháp và cách sử dụng / Syntax & usage

```gitignore
node_modules/

# Bí mật / secrets
.env
.env.*
!.env.example

# Kết quả Playwright / Playwright output
test-results/
playwright-report/
blob-report/
playwright/.auth/
```
Giải thích từng dòng / Line by line:
1. `node_modules/` — thư viện cài bằng npm, không commit.
2. `.env` — bỏ qua file bí mật chung.
3. `.env.*` — bỏ qua mọi `.env.dev`, `.env.staging`, `.env.prod`...
4. `!.env.example` — `!` = **ngoại lệ**: vẫn theo dõi file mẫu. Phải đứng **sau** dòng `.env.*` (dòng sau thắng dòng trước).
5. `test-results/`, `playwright-report/`, `blob-report/` — artifact (screenshot/video/trace có thể chứa dữ liệu nhạy cảm).
6. `playwright/.auth/` — file phiên đăng nhập (storage state — Phần B) chứa cookie = bí mật.

```dotenv
# .env.example — copy thành .env.<env> rồi điền giá trị thật
# Copy to .env.<env> and fill in real values
CRM_URL=https://crm.anhtester.com
CRM_USER=
CRM_PASSWORD=
BOOK_URL=https://book.anhtester.com
```

**Ví dụ 1 — kiểm tra file có bị bỏ qua không / Example 1**
```powershell
git check-ignore -v .env .env.staging .env.example
```
Kết quả:
```
.gitignore:4:.env       .env
.gitignore:5:.env.*     .env.staging
.gitignore:6:!.env.example      .env.example
```
Dòng có `!` nghĩa là `.env.example` **không** bị ignore (sẽ được commit).

**Ví dụ 2 — đồng đội mới setup / Example 2: onboarding**
```powershell
git clone <repo-url>; cd <repo-folder>; npm ci
Copy-Item .env.example .env.dev
notepad .env.dev
npx playwright test --list
```
1. Clone và cài đúng phiên bản thư viện.
2. Tạo file env từ mẫu.
3. Điền `CRM_USER`, `CRM_PASSWORD` (lấy từ password manager của công ty, không gửi qua chat).
4. Kiểm tra cấu hình.

Kết quả: chạy được trong vài phút.

**Ví dụ 3 (nâng cao) — lỡ commit `.env` thì sao? / Example 3: leaked .env**
```powershell
git rm --cached .env
git commit -m "chore: stop tracking .env"
```
1. `--cached`: chỉ xóa khỏi Git index, giữ file trên máy.
2. Commit thay đổi.

**Nhưng mật khẩu vẫn còn trong lịch sử commit!** Bắt buộc: (a) **đổi mật khẩu/token ngay** (rotate) — bước quan trọng nhất; (b) nếu cần, xóa khỏi lịch sử bằng `git filter-repo` và force-push (phối hợp cả team); (c) bật GitHub **Secret scanning / push protection** để chặn lần sau.

### 13.3 Ứng dụng thực tế / Real-world Playwright usage — CI

Trên CI không có file `.env` — giá trị đến từ **secrets** của CI và được đặt thành biến môi trường; vì dotenv không ghi đè và im lặng khi thiếu file, config vẫn chạy y nguyên.

❌ **Bad:** commit `.env.staging` "để CI đọc được".

✅ **Good** (GitHub Actions):
```yaml
# .github/workflows/e2e.yml (trích / excerpt)
- name: Run Playwright (staging)
  run: npx playwright test --project=chromium
  env:
    ENV: staging
    CRM_URL: ${{ vars.CRM_URL }}
    CRM_USER: ${{ secrets.CRM_USER }}
    CRM_PASSWORD: ${{ secrets.CRM_PASSWORD }}
```
1. `ENV: staging` — config sẽ thử nạp `.env.staging` (không có trên CI → bỏ qua).
2. `vars.*` cho giá trị không bí mật, `secrets.*` cho bí mật — GitHub tự che (`***`) trong log.

### 13.4 Best Practices

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| Thêm `.env` vào `.gitignore` **sau khi** đã commit | `.gitignore` không tác dụng với file đã được theo dõi → `git rm --cached` + rotate |
| `!.env.example` đặt **trước** `.env.*` | Đặt sau, vì dòng sau thắng |
| Viết comment cùng dòng với pattern (`.env  # bí mật`) | Comment trong `.gitignore` phải ở **dòng riêng** |
| `.env.example` chứa mật khẩu thật "cho tiện" | Chỉ giá trị giả/để trống |
| Quên cập nhật `.env.example` khi thêm biến mới | Review PR: thêm biến = thêm vào `.env.example` + `utils/env.ts` |

**Senior:** nguyên tắc **least privilege** (tài khoản test quyền tối thiểu), rotate định kỳ, bật secret scanning, coi report/trace là dữ liệu nhạy cảm.

---

## 14. Tổng hợp: một config hoàn chỉnh / Putting it all together

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import dotenv from 'dotenv';
import path from 'node:path';

// ---- 1. Môi trường / Environment ----
const ENV = process.env.ENV ?? 'dev';
if (!['dev', 'staging', 'prod'].includes(ENV)) throw new Error(`ENV không hợp lệ: ${ENV}`);
dotenv.config({ path: path.resolve(__dirname, `.env.${ENV}`) });
dotenv.config({ path: path.resolve(__dirname, '.env') });

const isCI = !!process.env.CI;

export default defineConfig({
  // ---- 2. Tìm test / Discovery ----
  testDir: './tests',
  testMatch: '**/*.spec.ts',
  testIgnore: '**/draft/**',

  // ---- 3. Thời gian & độ ổn định / Timing & stability ----
  timeout: 45_000,
  expect: { timeout: 7_000 },
  retries: isCI ? 1 : 0,
  forbidOnly: isCI,
  globalTimeout: isCI ? 60 * 60 * 1000 : 0,
  fullyParallel: true,
  workers: isCI ? 2 : undefined,

  // ---- 4. Báo cáo / Reporting ----
  reporter: isCI ? [['github'], ['html', { open: 'never' }]] : [['list'], ['html', { open: 'never' }]],
  metadata: { environment: ENV },
  grepInvert: ENV === 'prod' ? /@destructive/ : undefined,

  // ---- 5. Tầng 1: use chung / Global use ----
  use: {
    baseURL: process.env.CRM_URL,
    headless: true,
    locale: 'en-US',
    timezoneId: 'Asia/Ho_Chi_Minh',
    actionTimeout: 10_000,
    navigationTimeout: 30_000,
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    trace: isCI ? 'on-first-retry' : 'retain-on-failure',
  },

  // ---- 6. Tầng 2: Projects ----
  projects: [
    { name: 'chromium', testDir: './tests/crm', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', testDir: './tests/crm', use: { ...devices['Desktop Firefox'] } },
    {
      name: 'book-api',
      testDir: './tests/book-api',
      use: { baseURL: process.env.BOOK_URL ?? 'https://book.anhtester.com' },
    },
  ],
});
```

Đọc nhanh theo khối / Quick read by block:

| Khối / Block | Câu hỏi nó trả lời / Question it answers | Mục / Section |
|---|---|---|
| 1 | Chạy ở môi trường nào, đọc bí mật từ đâu? | 10–13 |
| 2 | Test nằm ở đâu? | 2 |
| 3 | Chờ bao lâu, thử lại mấy lần, cấm `.only`? | 3 |
| 4 | Báo cáo ra sao, môi trường nào, loại test nào trên prod? | 9, 12 |
| 5 | Trình duyệt/trang cấu hình thế nào? | 6–9 |
| 6 | Chạy trên trình duyệt/thiết bị nào? | 4 |

Lệnh hay dùng / Common commands (PowerShell):
```powershell
npx playwright test --project=chromium                        # dev, 1 browser
$env:ENV='staging'; npx playwright test; Remove-Item Env:ENV   # staging
npx playwright test tests/crm/login.spec.ts:8 --headed        # 1 test, có cửa sổ
npx playwright show-report                                    # xem báo cáo
```

---

## Bài tập & Phỏng vấn / Practice & Interview

- 👉 [5. Thực hành / Practice — `bai-tap.md`](./bai-tap.md)
- 👉 [6. Kiểm tra kiến thức / Interview — `phong-van.md`](./phong-van.md)
