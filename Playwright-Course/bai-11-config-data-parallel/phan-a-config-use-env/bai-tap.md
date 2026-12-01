# 5. Thực hành / Practice — Bài 11 (Phần A)

> Quay lại bài giảng / Back to lesson: [README.md](./README.md) · Phỏng vấn / Interview: [phong-van.md](./phong-van.md)
>
> Quy ước / Conventions: TypeScript + `@playwright/test` 1.5x, lệnh cho **Windows PowerShell**. Tài khoản luôn đọc từ `process.env` — **không** viết giá trị thật vào code hay vào bài nộp.

| # | Cấp độ / Level | Chủ đề / Topic |
|---|---|---|
| 1 | Junior | Config đầu tiên: testDir, testMatch, timeout, baseURL |
| 2 | Junior+ | Projects đa trình duyệt/thiết bị + lệnh CLI lọc test |
| 3 | Middle | Ba tầng `use`: locale, timezoneId, viewport |
| 4 | Middle+ | `.env` + dotenv + module `env` + Page Object đăng nhập CRM |
| 5 | Senior | Config đa môi trường dev/staging/prod an toàn + artifact + CI |

---

## Bài 1 — Junior: Config đầu tiên / Your first config

**Đề bài / Task:**
1. Viết `playwright.config.ts` với: `testDir: './tests'`, chỉ nhận file `*.spec.ts`, bỏ qua thư mục `draft`, test timeout 40 giây, `expect` timeout 7 giây, `baseURL` là CRM, một project `chromium`.
2. Viết `tests/crm/login-page.spec.ts` mở trang login bằng **đường dẫn tương đối** và kiểm tra: heading "Login", ô "Email Address", ô "Password", nút "Login" đều hiển thị.
3. Viết lệnh liệt kê test mà không chạy.

**Gợi ý / Hint:** `baseURL` nằm trong `use`; `expect: { timeout }` ở top-level; `getByRole('heading', { name: 'Login' })`, `getByLabel(...)`; lệnh `--list`.

**Tiêu chí đạt / Pass criteria:**
- Không có chuỗi `https://crm.anhtester.com` trong file test.
- `npx playwright test --list` hiển thị đúng 1 test `[chromium]`.
- Test pass; assertion dùng web-first `expect(...).toBeVisible()`.

---

## Bài 2 — Junior+: Projects & CLI

**Đề bài / Task:**
1. Mở rộng config bài 1 thành 4 project: `chromium`, `firefox`, `webkit`, `Mobile Chrome` (Pixel 7).
2. Trong test login (bài 1), **bỏ qua có lý do** khi chạy trên thiết bị mobile.
3. Viết các lệnh PowerShell để:
   a. chỉ chạy project `firefox`;
   b. chạy `chromium` **và** `webkit`;
   c. chỉ chạy file `tests/crm/login-page.spec.ts`;
   d. chỉ chạy test được khai báo ở dòng 3 của file đó (dòng có `test(`), có hiện trình duyệt;
   e. chỉ chạy test có tag `@smoke`.

**Gợi ý / Hint:** `devices['Pixel 7']`; fixture `isMobile`; `test.skip(condition, reason)`; lặp cờ `--project`; `{ tag: '@smoke' }`; nhớ đặt `"@smoke"` trong nháy.

**Tiêu chí đạt / Pass criteria:**
- `--list` hiện 4 dòng (1 test × 4 project).
- Khi chạy, project `Mobile Chrome` báo **skipped**, 3 project còn lại **passed**.
- Các lệnh CLI đúng cú pháp PowerShell.

---

## Bài 3 — Middle: Ba tầng `use` / Three config layers

**Đề bài / Task:**
1. Tầng 1 (use chung): `locale: 'en-US'`, `timezoneId: 'UTC'`.
2. Tầng 2: thêm project `chromium-vn` = Desktop Chrome + `locale: 'vi-VN'` + `timezoneId: 'Asia/Ho_Chi_Minh'` + viewport 1440×900 (phải thực sự có hiệu lực).
3. Tầng 3: trong file `tests/layers.spec.ts`, một `test.describe('mobile layout')` dùng `test.use` đặt viewport 390×844.
4. Viết test dùng `page.setContent()` (HTML tự viết, vì CRM không có trang hiển thị giờ) để hiển thị: `navigator.language`, thời điểm cố định `2026-11-26T18:30:00Z` theo `toLocaleString('en-GB')`, và `window.innerWidth`. Assert giá trị **khác nhau theo project**.

**Gợi ý / Hint:** fixture `locale`, `viewport`, `testInfo.project.name`; viewport phải đặt **sau** spread device; dùng `expect(...).toHaveText(...)`.

**Tiêu chí đạt / Pass criteria:**
- `[chromium]` hiển thị `en-US`, `26/11/2026, 18:30:00`, `1280`.
- `[chromium-vn]` hiển thị `vi-VN`, `27/11/2026, 01:30:00`, `1440`.
- Test trong describe mobile hiển thị width `390` ở cả hai project.

---

## Bài 4 — Middle+: `.env`, dotenv & Page Object

**Đề bài / Task:**
1. Tạo `.env` (không commit), `.env.example` (commit), cập nhật `.gitignore`.
2. Config nạp `.env` bằng dotenv với đường dẫn tuyệt đối; `baseURL` lấy từ `CRM_URL`.
3. Viết `utils/env.ts` với hàm kiểm tra biến bắt buộc, trả về kiểu `string`.
4. Viết `pages/login.page.ts` (POM) và 2 test: đăng nhập thành công (URL `/admin/`, title chứa "Dashboard"); đăng nhập sai mật khẩu vẫn ở trang login.
5. Chứng minh biến hệ thống thắng `.env` bằng một lệnh PowerShell.

**Gợi ý / Hint:** `dotenv.config({ path: path.resolve(__dirname, '.env') })`; getter để đọc lười; `toHaveURL(/\/admin\/?$/)`; `$env:CRM_URL=...`.

**Tiêu chí đạt / Pass criteria:**
- `git check-ignore .env` trả về `.env`; `.env.example` không bị ignore.
- Không có `!` (non-null assertion) trên `process.env` trong test.
- Thiếu `CRM_PASSWORD` → lỗi rõ ràng nêu tên biến.
- Không in mật khẩu ra console.

---

## Bài 5 — Senior: Config đa môi trường hoàn chỉnh / Production-grade multi-env config

**Đề bài / Task:**
1. Hỗ trợ `ENV` = `dev | staging | prod` (mặc định `dev`), nạp `.env.<env>`, báo lỗi nếu ENV sai.
2. `retries`, `workers`, `forbidOnly`, `reporter`, `trace` khác nhau giữa CI và local; trace luôn có khi test fail.
3. Trên `prod`: tự loại test tag `@destructive`, và **chặn** chạy nếu thiếu `CONFIRM_PROD=yes`.
4. Hai project: `crm-chromium` (UI, `CRM_URL`) và `book-api` (API, `BOOK_URL`).
5. Một test API `@destructive` trên Book: đăng nhập lấy token, tạo category có tên duy nhất, kiểm tra, rồi **luôn** xóa (cleanup kể cả khi fail).
6. npm scripts với `cross-env` và lệnh PowerShell tương đương; workflow CI dùng secrets.

**Gợi ý / Hint:** `grepInvert`, `metadata`; `test.afterEach` hoặc `try/finally`; category name ≤ 24 ký tự, không chứa `/`; `DELETE /api/category-book/{name}`; `encodeURIComponent`.

**Tiêu chí đạt / Pass criteria:**
- `$env:ENV='prod'` không có `CONFIRM_PROD` → dừng ngay với thông báo rõ.
- `ENV=prod` + `--list` không có test `@destructive`.
- Category tạo ra luôn bị xóa.
- Không có secret nào trong repo; CI đọc từ `secrets.*`.

---

# Đáp án / Solutions

## Đáp án Bài 1 / Solution 1

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  testMatch: '**/*.spec.ts',
  testIgnore: '**/draft/**',
  timeout: 40_000,
  expect: { timeout: 7_000 },
  use: {
    baseURL: 'https://crm.anhtester.com',   // Bài 4 sẽ chuyển sang .env
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  ],
});
```

```ts
// tests/crm/login-page.spec.ts
import { test, expect } from '@playwright/test';

test('trang login có đủ thành phần / login page elements', { tag: '@smoke' }, async ({ page }) => {
  await page.goto('/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
  await expect(page.getByLabel('Email Address')).toBeVisible();
  await expect(page.getByLabel('Password')).toBeVisible();
  await expect(page.getByRole('button', { name: 'Login' })).toBeVisible();
});
```

```powershell
npx playwright test --list
```
Kết quả / Output:
```
Listing tests:
  [chromium] › crm\login-page.spec.ts:3:5 › trang login có đủ thành phần / login page elements @smoke
Total: 1 test in 1 file
```

**Giải thích / Explanation:**
- `testMatch` có `**/` để khớp file trong `tests/crm/`.
- `timeout` (cả test) và `expect.timeout` (mỗi assertion) là hai thứ khác nhau; `expect` là object ở top-level.
- `page.goto('/admin/authentication')` được ghép với `baseURL` → test không chứa domain.
- Tag `@smoke` chuẩn bị cho bài 2.

---

## Đáp án Bài 2 / Solution 2

```ts
// playwright.config.ts (phần projects / projects section)
projects: [
  { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
  { name: 'webkit', use: { ...devices['Desktop Safari'] } },
  { name: 'Mobile Chrome', use: { ...devices['Pixel 7'] } },
],
```

```ts
// tests/crm/login-page.spec.ts
import { test, expect } from '@playwright/test';

test('trang login có đủ thành phần / login page elements', { tag: '@smoke' }, async ({ page, isMobile }) => {
  test.skip(isMobile, 'Bộ test admin chỉ hỗ trợ desktop / desktop-only admin suite');
  await page.goto('/admin/authentication');
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
  await expect(page.getByLabel('Email Address')).toBeVisible();
  await expect(page.getByLabel('Password')).toBeVisible();
  await expect(page.getByRole('button', { name: 'Login' })).toBeVisible();
});
```

```powershell
# a. một project
npx playwright test --project=firefox
# b. hai project — lặp cờ
npx playwright test --project=chromium --project=webkit
# c. một file — dùng dấu /
npx playwright test tests/crm/login-page.spec.ts
# d. một dòng, có cửa sổ
npx playwright test tests/crm/login-page.spec.ts:3 --headed
# e. theo tag — đặt trong nháy vì PowerShell
npx playwright test --grep "@smoke"
```

Kết quả `npx playwright test`:
```
Running 4 tests using 4 workers
  ✓  [chromium] › crm\login-page.spec.ts:3:5 › trang login ... @smoke
  ✓  [firefox] › crm\login-page.spec.ts:3:5 › trang login ... @smoke
  ✓  [webkit] › crm\login-page.spec.ts:3:5 › trang login ... @smoke
  -  [Mobile Chrome] › crm\login-page.spec.ts:3:5 › trang login ... @smoke
  1 skipped
  3 passed
```

**Giải thích / Explanation:**
- `isMobile` là fixture, giá trị đến từ device của project → test không cần biết tên project.
- `test.skip(cond, reason)` đặt ở **đầu** test → bỏ qua sớm, lý do hiện trong report.
- Lệnh (d): số dòng phải là dòng **khai báo** `test(` (hoặc `test.describe(`) — đúng số dòng hiện trong output `--list` (`login-page.spec.ts:3:5`).
- (b) Viết `--project chromium webkit` là sai: `webkit` thành bộ lọc file.

---

## Đáp án Bài 3 / Solution 3

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  testMatch: '**/*.spec.ts',
  use: {                                       // Tầng 1 / Layer 1
    locale: 'en-US',
    timezoneId: 'UTC',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    {
      name: 'chromium-vn',                     // Tầng 2 / Layer 2
      use: {
        ...devices['Desktop Chrome'],
        locale: 'vi-VN',
        timezoneId: 'Asia/Ho_Chi_Minh',
        viewport: { width: 1440, height: 900 },  // SAU spread → thắng viewport của device
      },
    },
  ],
});
```

```ts
// tests/layers.spec.ts
import { test, expect } from '@playwright/test';

// HTML tự viết (CRM không có trang hiển thị giờ/locale) / inline HTML for the demo
const html = `
  <p id="lang"></p><p id="time"></p><p id="width"></p>
  <script>
    document.getElementById('lang').textContent = navigator.language;
    document.getElementById('time').textContent =
      new Date('2026-11-26T18:30:00Z').toLocaleString('en-GB');
    document.getElementById('width').textContent = String(window.innerWidth);
  </script>`;

const expected: Record<string, { lang: string; time: string; width: string }> = {
  'chromium':    { lang: 'en-US', time: '26/11/2026, 18:30:00', width: '1280' },
  'chromium-vn': { lang: 'vi-VN', time: '27/11/2026, 01:30:00', width: '1440' },
};

test('locale, timezone, viewport theo project', async ({ page, locale }, testInfo) => {
  const exp = expected[testInfo.project.name];
  await page.setContent(html);
  await expect(page.locator('#lang')).toHaveText(exp.lang);
  await expect(page.locator('#time')).toHaveText(exp.time);
  await expect(page.locator('#width')).toHaveText(exp.width);
  expect(locale).toBe(exp.lang);               // fixture locale cũng khớp
});

test.describe('mobile layout', () => {
  test.use({ viewport: { width: 390, height: 844 } });   // Tầng 3 / Layer 3

  test('viewport tầng 3 thắng', async ({ page }) => {
    await page.setContent(html);
    await expect(page.locator('#width')).toHaveText('390');
  });
});
```

Kết quả:
```
Running 4 tests using 4 workers
  ✓  [chromium] › layers.spec.ts:16:5 › locale, timezone, viewport theo project
  ✓  [chromium-vn] › layers.spec.ts:16:5 › locale, timezone, viewport theo project
  ✓  [chromium] › layers.spec.ts:28:7 › mobile layout › viewport tầng 3 thắng
  ✓  [chromium-vn] › layers.spec.ts:28:7 › mobile layout › viewport tầng 3 thắng
  4 passed
```

**Giải thích / Explanation:**
- `chromium` không ghi đè gì → nhận `en-US`/`UTC` từ tầng 1 và viewport 1280×720 từ device.
- `chromium-vn` ghi đè từng key ở tầng 2; viewport viết **sau** `...devices[...]` nên có hiệu lực (viết trước sẽ bị device ghi đè).
- `test.use` trong describe là tầng 3 → thắng viewport của cả hai project, nhưng locale/timezone vẫn theo project.
- `toLocaleString('en-GB')` cố định **định dạng**, chỉ còn múi giờ thay đổi → assertion ổn định.

---

## Đáp án Bài 4 / Solution 4

```dotenv
# .env  (KHÔNG commit / do NOT commit) — điền giá trị của em
CRM_URL=https://crm.anhtester.com
CRM_USER=
CRM_PASSWORD=
```

```dotenv
# .env.example (commit)
CRM_URL=https://crm.anhtester.com
CRM_USER=
CRM_PASSWORD=
```

```gitignore
node_modules/
.env
.env.*
!.env.example
test-results/
playwright-report/
```

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import dotenv from 'dotenv';
import path from 'node:path';

dotenv.config({ path: path.resolve(__dirname, '.env') });

export default defineConfig({
  testDir: './tests',
  testMatch: '**/*.spec.ts',
  timeout: 40_000,
  expect: { timeout: 7_000 },
  use: {
    baseURL: process.env.CRM_URL,
    screenshot: 'only-on-failure',
    trace: 'retain-on-failure',
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
```

```ts
// utils/env.ts
function required(name: string): string {
  const value = process.env[name];
  if (!value) {
    throw new Error(`Thiếu biến môi trường / Missing env var "${name}". Xem .env.example`);
  }
  return value;
}

export const env = {
  get crmUrl(): string { return required('CRM_URL'); },
  get crmUser(): string { return required('CRM_USER'); },
  get crmPassword(): string { return required('CRM_PASSWORD'); },
};
```

```ts
// pages/login.page.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly heading: Locator;
  readonly email: Locator;
  readonly password: Locator;
  readonly submit: Locator;

  constructor(private readonly page: Page) {
    this.heading = page.getByRole('heading', { name: 'Login' });
    this.email = page.getByLabel('Email Address');
    this.password = page.getByLabel('Password');
    this.submit = page.getByRole('button', { name: 'Login' });
  }

  async goto(): Promise<void> {
    await this.page.goto('/admin/authentication');
    await expect(this.heading).toBeVisible();
  }

  async login(email: string, password: string): Promise<void> {
    await this.email.fill(email);
    await this.password.fill(password);
    await this.submit.click();
  }

  async expectLoggedIn(): Promise<void> {
    await expect(this.page).toHaveURL(/\/admin\/?$/);
    await expect(this.page).toHaveTitle(/Dashboard/);
  }

  async expectStillOnLogin(): Promise<void> {
    await expect(this.page).toHaveURL(/\/admin\/authentication/);
    await expect(this.heading).toBeVisible();
  }
}
```

```ts
// tests/crm/login.spec.ts
import { test } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { env } from '../../utils/env';

test.describe('CRM login', () => {
  test('đăng nhập thành công / valid login', async ({ page }) => {
    const login = new LoginPage(page);
    await login.goto();
    await login.login(env.crmUser, env.crmPassword);
    await login.expectLoggedIn();
  });

  test('sai mật khẩu vẫn ở trang login / wrong password', async ({ page }) => {
    const login = new LoginPage(page);
    await login.goto();
    await login.login(env.crmUser, `wrong-${Date.now()}`);
    await login.expectStillOnLogin();
  });
});
```

```powershell
# Kiểm tra .gitignore
git check-ignore -v .env .env.example
# Biến hệ thống thắng file .env (dotenv không ghi đè)
$env:CRM_URL='https://book.anhtester.com'; npx playwright test tests/crm/login.spec.ts; Remove-Item Env:CRM_URL
```

Kết quả:
- `git check-ignore`: `.env` được liệt kê với rule `.env`; `.env.example` khớp rule `!.env.example` → không bị ignore.
- Lệnh có `$env:CRM_URL` → 2 test **fail** (heading "Login" không có trên Book site) — chứng minh giá trị hệ thống được dùng thay vì `.env`. Sau `Remove-Item`, chạy lại → `2 passed`.
- Xóa dòng `CRM_PASSWORD` trong `.env` → `Error: Thiếu biến môi trường / Missing env var "CRM_PASSWORD". Xem .env.example`.

**Giải thích / Explanation:**
- `path.resolve(__dirname, '.env')` → không phụ thuộc thư mục đang đứng.
- Getter trong `env` đọc **khi dùng**, nên module import ở đâu cũng an toàn; test không dùng CRM sẽ không bị lỗi oan.
- Mọi locator, URL tương đối nằm trong POM; test chỉ diễn đạt nghiệp vụ.
- Mật khẩu sai được tạo động (`Date.now()`), không phải bí mật.

---

## Đáp án Bài 5 / Solution 5

**Cấu trúc / Structure:**
```
.env.example  .env.dev  .env.staging  .env.prod   (chỉ .env.example được commit)
playwright.config.ts
utils/env.ts
tests/crm/...            tests/book-api/category.api.spec.ts
.github/workflows/e2e.yml
```

```dotenv
# .env.example
CRM_URL=https://crm.anhtester.com
CRM_USER=
CRM_PASSWORD=
BOOK_URL=https://book.anhtester.com
BOOK_USER=
BOOK_PASSWORD=
# Chỉ đặt khi thật sự muốn chạy trên prod / only for prod runs
CONFIRM_PROD=
```

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import dotenv from 'dotenv';
import path from 'node:path';

const ENVS = ['dev', 'staging', 'prod'] as const;
type Env = (typeof ENVS)[number];

const ENV = (process.env.ENV ?? 'dev') as Env;
if (!ENVS.includes(ENV)) {
  throw new Error(`ENV không hợp lệ / invalid ENV "${ENV}". Dùng: ${ENVS.join(', ')}`);
}

dotenv.config({ path: path.resolve(__dirname, `.env.${ENV}`) });
dotenv.config({ path: path.resolve(__dirname, '.env') });

if (ENV === 'prod' && process.env.CONFIRM_PROD !== 'yes') {
  throw new Error('Chặn chạy trên PROD. Đặt CONFIRM_PROD=yes nếu thật sự muốn / Refusing to run on prod.');
}

const isCI = !!process.env.CI;

export default defineConfig({
  testDir: './tests',
  testMatch: '**/*.spec.ts',
  timeout: 45_000,
  expect: { timeout: 7_000 },
  fullyParallel: true,
  forbidOnly: isCI,
  retries: isCI ? 1 : 0,
  workers: isCI ? 2 : undefined,
  globalTimeout: isCI ? 60 * 60 * 1000 : 0,
  reporter: isCI
    ? [['github'], ['html', { open: 'never' }]]
    : [['list'], ['html', { open: 'never' }]],
  grepInvert: ENV === 'prod' ? /@destructive/ : undefined,
  metadata: { environment: ENV },

  use: {
    locale: 'en-US',
    timezoneId: 'Asia/Ho_Chi_Minh',
    actionTimeout: 10_000,
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    // retain-on-failure: luôn có trace khi fail, kể cả khi retries = 0
    trace: 'retain-on-failure',
  },

  projects: [
    {
      name: 'crm-chromium',
      testDir: './tests/crm',
      use: { ...devices['Desktop Chrome'], baseURL: process.env.CRM_URL },
    },
    {
      name: 'book-api',
      testDir: './tests/book-api',
      use: { baseURL: process.env.BOOK_URL },
    },
  ],
});
```

```ts
// utils/env.ts
function required(name: string): string {
  const v = process.env[name];
  if (!v) throw new Error(`Missing env var "${name}" (ENV=${process.env.ENV ?? 'dev'}). Xem .env.example`);
  return v;
}

export const env = {
  get name(): string { return process.env.ENV ?? 'dev'; },
  get crmUser(): string { return required('CRM_USER'); },
  get crmPassword(): string { return required('CRM_PASSWORD'); },
  get bookUser(): string { return required('BOOK_USER'); },
  get bookPassword(): string { return required('BOOK_PASSWORD'); },
};
```

```ts
// tests/book-api/category.api.spec.ts
import { test, expect, type APIRequestContext } from '@playwright/test';
import { env } from '../../utils/env';

async function getToken(request: APIRequestContext): Promise<string> {
  const res = await request.post('/api/login', {
    data: { email: env.bookUser, password: env.bookPassword },
  });
  expect(res.status()).toBe(200);
  const body = await res.json();
  // Response login: { msg, accessToken, exp }
  const token: string | undefined = body.accessToken;
  expect(token, 'login response phải có token').toBeTruthy();
  return token!;
}

test.describe('Category API', { tag: '@destructive' }, () => {
  let token = '';
  let createdName: string | undefined;

  test.beforeEach(async ({ request }) => {
    token = await getToken(request);
  });

  test.afterEach(async ({ request }) => {
    // Cleanup luôn chạy, kể cả khi test fail / always clean up
    if (createdName) {
      await request.delete(`/api/category-book/${encodeURIComponent(createdName)}`, {
        headers: { Authorization: `Bearer ${token}` },
      });
      createdName = undefined;
    }
  });

  test('tạo category mới / create category', async ({ request }) => {
    const name = `QA-${Date.now()}`;              // ≤ 24 ký tự, không có "/"
    const res = await request.post('/api/category-book', {
      headers: { Authorization: `Bearer ${token}` },
      data: { name },
    });
    expect(res.status()).toBeLessThan(300);
    createdName = name;                           // đánh dấu để afterEach xóa

    const list = await request.get('/api/category-book');
    expect(list.ok()).toBeTruthy();
    expect(JSON.stringify(await list.json())).toContain(name);
  });
});
```

```json
// package.json (trích / excerpt)
{
  "scripts": {
    "test:dev": "cross-env ENV=dev playwright test",
    "test:staging": "cross-env ENV=staging playwright test",
    "test:prod:smoke": "cross-env ENV=prod CONFIRM_PROD=yes playwright test --grep @smoke"
  }
}
```

```powershell
# PowerShell tương đương / equivalents
$env:ENV='staging'; npx playwright test; Remove-Item Env:ENV
$env:ENV='prod'; npx playwright test --list; Remove-Item Env:ENV
$env:ENV='prod'; $env:CONFIRM_PROD='yes'; npx playwright test --list; Remove-Item Env:ENV, Env:CONFIRM_PROD
```

```yaml
# .github/workflows/e2e.yml (trích / excerpt)
jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test
        env:
          ENV: staging
          CRM_URL: ${{ vars.CRM_URL }}
          BOOK_URL: ${{ vars.BOOK_URL }}
          CRM_USER: ${{ secrets.CRM_USER }}
          CRM_PASSWORD: ${{ secrets.CRM_PASSWORD }}
          BOOK_USER: ${{ secrets.BOOK_USER }}
          BOOK_PASSWORD: ${{ secrets.BOOK_PASSWORD }}
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7
```

Kết quả mong đợi / Expected results:
```
> $env:ENV='prod'; npx playwright test --list
Error: Chặn chạy trên PROD. Đặt CONFIRM_PROD=yes nếu thật sự muốn / Refusing to run on prod.

> $env:ENV='prod'; $env:CONFIRM_PROD='yes'; npx playwright test --list
Listing tests:
  [crm-chromium] › crm\login.spec.ts:6:7 › CRM login › đăng nhập thành công / valid login
  ...   (không có "Category API" vì bị grepInvert @destructive)

> npm run test:staging
  ✓  [book-api] › book-api\category.api.spec.ts:33:7 › Category API › tạo category mới / create category @destructive
```

**Giải thích / Explanation:**
- **Hai lớp an toàn cho prod:** `CONFIRM_PROD` chặn chạy nhầm; `grepInvert` loại test phá dữ liệu kể cả khi đã xác nhận.
- `as const` + `ENVS.includes` → danh sách môi trường là nguồn duy nhất, TypeScript biết kiểu `Env`.
- Thứ tự ưu tiên giá trị: biến hệ thống/CI > `.env.<env>` > `.env`.
- `trace: 'retain-on-failure'` → trace có ngay ở lần fail đầu, không phụ thuộc retries.
- `baseURL` đặt **trong từng project** vì UI và API trỏ hai hệ thống khác nhau.
- Tag trên `test.describe` áp cho mọi test con; `afterEach` dọn dữ liệu ngay cả khi assertion fail (dữ liệu dùng chung trên demo công khai).
- Trên CI không có file `.env.*` — dotenv bỏ qua im lặng, giá trị đến từ `secrets`/`vars`; `upload-artifact` lưu report 7 ngày (report có thể chứa dữ liệu nhạy cảm).
