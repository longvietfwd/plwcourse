# 5. Thực hành / Practice — Bài 13 (Phần B): CI/CD & Framework với AI

> Quay lại bài giảng / Back to lesson: [README.md](./README.md) · Phỏng vấn / Interview: [phong-van.md](./phong-van.md)
>
> Lưu ý chung / General notes: credential chỉ qua `process.env.CRM_USER` / `process.env.CRM_PASSWORD`; dữ liệu tạo trên site demo phải **duy nhất** (`Date.now()`) và **được dọn**. Các con số "kết quả mong đợi" chỉ mang tính minh hoạ.

## Mục lục / Table of contents
- [Bài 1 — Junior: Workflow Playwright đầu tiên](#bài-1--junior-workflow-playwright-đầu-tiên--first-playwright-workflow)
- [Bài 2 — Junior+: Lịch chạy & chạy tay](#bài-2--junior-lịch-chạy--chạy-tay--schedule--manual-runs)
- [Bài 3 — Middle: Secrets an toàn & chống lộ qua trace](#bài-3--middle-secrets-an-toàn--chống-lộ-qua-trace--safe-secrets--trace-leak-prevention)
- [Bài 4 — Middle+: Nâng project thành framework + CLAUDE.md](#bài-4--middle-nâng-project-thành-framework--claudemd--from-project-to-framework)
- [Bài 5 — Senior: Sharding + merge report + cổng chất lượng](#bài-5--senior-sharding--merge-report--cổng-chất-lượng--sharding-merged-report-quality-gate)
- [Đáp án / Solutions](#đáp-án--solutions)

---

## Bài 1 — Junior: Workflow Playwright đầu tiên / First Playwright workflow

**Đề bài / Task:** Tạo `.github/workflows/playwright.yml` cho project CRM:
- Chạy khi push lên `main` và khi có PR nhắm vào `main`.
- Dùng Node LTS có cache npm, `npm ci`, cài **chỉ Chromium** kèm thư viện OS.
- Chạy `npx playwright test`.
- Luôn upload `playwright-report/` (kể cả khi test fail, nhưng không khi run bị huỷ), giữ 7 ngày.
- Job tự huỷ sau 20 phút; token chỉ có quyền đọc code.

**Gợi ý / Hint:** `actions/checkout`, `actions/setup-node` (`cache: npm`), `--with-deps chromium`, `if: ${{ !cancelled() }}`, `timeout-minutes`, `permissions`.

**Tiêu chí đạt / Acceptance criteria:**
- [ ] File đúng đường dẫn `.github/workflows/`.
- [ ] Có đủ 2 trigger `push` + `pull_request` lọc `main`.
- [ ] Có `permissions: contents: read`, `timeout-minutes: 20`.
- [ ] Upload artifact có `if: ${{ !cancelled() }}` và `retention-days: 7`.
- [ ] Giải thích được từng dòng.

---

## Bài 2 — Junior+: Lịch chạy & chạy tay / Schedule & manual runs

**Đề bài / Task:** Mở rộng workflow Bài 1:
1. Chạy **full regression** lúc **07:30 sáng giờ Việt Nam, thứ Hai đến thứ Sáu**.
2. Cho phép chạy tay với input `suite` dạng dropdown `smoke` / `regression` (mặc định `smoke`).
3. Push/PR chỉ chạy `@smoke`; schedule chạy full; chạy tay theo lựa chọn.
4. Gắn tag `@smoke` cho test "mở trang Customers" của CRM.

**Gợi ý / Hint:** VN = UTC+7 → trừ 7 giờ. `github.event_name`. Truyền input qua `env:` rồi dùng biến shell (tránh script injection). Tag: `test('…', { tag: '@smoke' }, …)`.

**Tiêu chí đạt:**
- [ ] Cron đúng `30 0 * * 1-5`.
- [ ] `workflow_dispatch` có `type: choice`.
- [ ] Logic chọn lệnh đúng cho 4 trường hợp.
- [ ] `npx playwright test --list --grep @smoke` liệt kê đúng test có tag.

---

## Bài 3 — Middle: Secrets an toàn & chống lộ qua trace / Safe secrets & trace-leak prevention

**Đề bài / Task:**
1. Tạo `utils/env.ts` đọc `CRM_URL` (có mặc định), `CRM_USER`, `CRM_PASSWORD` (bắt buộc, lỗi rõ ràng).
2. Tạo `tests/auth.setup.ts` đăng nhập CRM bằng `LoginPage` (POM), lưu `storageState` vào `.auth/admin.json`; **skip** nếu thiếu `CRM_PASSWORD` (trường hợp PR từ fork).
3. Cấu hình `playwright.config.ts`: project `setup` **tắt** trace/video/screenshot; project `chromium` dùng `storageState`, `trace: 'on-first-retry'`.
4. Workflow dùng environment `staging`, `vars.CRM_URL`, `secrets.CRM_USER`/`CRM_PASSWORD`.
5. Viết `.env.example` và `.gitignore` phù hợp.

**Gợi ý:** `setup.skip(condition, reason)`; `page.context().storageState({ path })`; `use` có thể ghi đè theo từng project.

**Tiêu chí đạt:**
- [ ] Không có giá trị credential thật nào trong repo.
- [ ] Mở trace của test thường **không** thấy thao tác nhập mật khẩu.
- [ ] Thiếu secret → setup `skipped` thay vì timeout.
- [ ] `.env`, `.auth/` bị gitignore.

---

## Bài 4 — Middle+: Nâng project thành framework + CLAUDE.md / From project to framework

**Đề bài / Task:** Cho đoạn test "kiểu bài tập" dưới đây. Hãy refactor thành framework với `pages/`, `components/`, `fixtures/`, `data/`, rồi viết `CLAUDE.md` và scripts `typecheck`, `test:smoke`.

```ts
// tests/old.spec.ts  ❌
import { test, expect } from '@playwright/test';

test('create customer', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.locator('#email').fill('my.account@example.com');
  await page.locator('#password').fill('<hardcoded>');
  await page.locator('button[type=submit]').click();
  await page.waitForTimeout(3000);
  await page.goto('https://crm.anhtester.com/admin/clients/client');
  await page.locator('#company').fill('ABC Company');
  await page.locator('button[data-id="country"]').click();
  await page.locator('text=Vietnam').click();
  await page.locator('button:has-text("Save")').first().click();
  await page.waitForTimeout(2000);
  expect(await page.locator('#company').inputValue()).toBe('ABC Company');
});
```

**Gợi ý:** Liệt kê vấn đề trước (credential, waitForTimeout, dữ liệu cố định, không cleanup, URL tuyệt đối, assertion không web-first). Component `BootstrapSelect`. Fixture `test.extend`. Factory `uniqueCompany()`.

**Tiêu chí đạt:**
- [ ] Không còn `waitForTimeout`, không credential, dữ liệu duy nhất, có cleanup.
- [ ] Test chỉ chứa kịch bản + assertion; locator nằm trong `pages/`/`components/`.
- [ ] `npm run typecheck` sạch (strict).
- [ ] Có tag `@smoke`; `CLAUDE.md` có Commands/Structure/Conventions/Secrets.

---

## Bài 5 — Senior: Sharding + merge report + cổng chất lượng / Sharding, merged report, quality gate

**Đề bài / Task:** Suite đã lên 300 test, chạy 25 phút. Thiết kế workflow:
1. Job `typecheck` chạy trước (fail → không chạy test).
2. Job `e2e` chia **4 shard** song song, không huỷ shard khác khi 1 shard fail.
3. Mỗi shard upload **blob report** (giữ 1 ngày).
4. Job `merge-reports` gộp thành **1 HTML report** (giữ 5 ngày), chạy cả khi shard fail.
5. Quyền tối thiểu, `concurrency` huỷ run cũ cho PR (nhưng không huỷ run trên `main`), secrets chỉ ở job cần.
6. Giải thích cách bảo vệ khỏi lộ mật khẩu qua report đã gộp.

**Gợi ý:** `needs`, `strategy.matrix`, `fail-fast: false`, `--shard=i/n`, reporter `blob` trên CI, `actions/download-artifact` với `pattern` + `merge-multiple`, `npx playwright merge-reports --reporter html <dir>`.

**Tiêu chí đạt:**
- [ ] 3 job đúng thứ tự phụ thuộc.
- [ ] Report gộp mở được bằng `npx playwright show-report`.
- [ ] `cancel-in-progress` chỉ áp dụng cho PR.
- [ ] Job `merge-reports` **không** nhận secrets.

---

# Đáp án / Solutions

## Đáp án Bài 1

```yaml
# .github/workflows/playwright.yml
name: Playwright Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    name: E2E (Chromium)
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7
```

**Giải thích / Explanation:**
1. `on.push/pull_request.branches: [main]` — chỉ phản ứng với `main`.
2. `permissions: contents: read` — `GITHUB_TOKEN` chỉ đọc.
3. `timeout-minutes: 20` — tránh job treo tới 6 giờ.
4. `cache: npm` — cache theo `package-lock.json`.
5. `--with-deps chromium` — chỉ 1 browser + thư viện OS.
6. `if: ${{ !cancelled() }}` — upload cả khi bước test fail; bỏ qua khi bị huỷ.

**Kết quả:** Push lên `main` → tab Actions có run "Playwright Tests"; khi test fail vẫn có artifact `playwright-report` để tải.

---

## Đáp án Bài 2

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '30 0 * * 1-5'        # 00:30 UTC = 07:30 VN, thứ 2–6
  workflow_dispatch:
    inputs:
      suite:
        description: 'Bộ test / Suite'
        type: choice
        options: [smoke, regression]
        default: smoke

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: lts/*, cache: npm }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - name: Run tests
        env:
          EVENT: ${{ github.event_name }}
          SUITE: ${{ inputs.suite }}
        run: |
          if [ "$EVENT" = "schedule" ] || [ "$SUITE" = "regression" ]; then
            echo "Chạy full regression"
            npx playwright test
          else
            echo "Chạy smoke"
            npx playwright test --grep @smoke
          fi
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report-${{ github.run_id }}
          path: playwright-report/
          retention-days: 7
```

```ts
// tests/crm/customers-list.spec.ts
import { test, expect } from '@playwright/test';

test('mở trang Customers / open customers', { tag: '@smoke' }, async ({ page }) => {
  await page.goto('/admin/clients');
  await expect(page.locator('table#clients')).toBeVisible();
  await expect(page.getByRole('link', { name: 'New Customer' })).toBeVisible();
});
```

**Bảng quyết định / Decision table:**

| Trigger | `EVENT` | `SUITE` | Chạy |
|---|---|---|---|
| push | `push` | rỗng | smoke |
| PR | `pull_request` | rỗng | smoke |
| 07:30 VN | `schedule` | rỗng | full |
| Run workflow → regression | `workflow_dispatch` | `regression` | full |
| Run workflow → smoke | `workflow_dispatch` | `smoke` | smoke |

**Giải thích:** 07:30 VN − 7h = 00:30 UTC → `30 0`; `1-5` = Thứ 2–6. Input đi qua `env:` nên giá trị nhập tay không thể "chèn" lệnh shell. (Test trên giả định đã đăng nhập bằng `storageState` từ project setup — xem Bài 3.)

**Kết quả `--list`:** `[chromium] › crm/customers-list.spec.ts:4:5 › mở trang Customers / open customers @smoke` … `Total: 1 test in 1 file` (cộng thêm test setup nếu có dependency).

---

## Đáp án Bài 3

```ts
// utils/env.ts
function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Thiếu biến môi trường ${name} / Missing env var ${name}`);
  return value;
}

export const env = {
  crmUrl: process.env.CRM_URL ?? 'https://crm.anhtester.com',
  crmUser: () => required('CRM_USER'),
  crmPassword: () => required('CRM_PASSWORD'),
  hasCrmCredentials: () => Boolean(process.env.CRM_USER && process.env.CRM_PASSWORD),
};
```

```ts
// pages/LoginPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly email: Locator;
  readonly password: Locator;
  readonly loginButton: Locator;

  constructor(private readonly page: Page) {
    this.email = page.getByLabel('Email Address');
    this.password = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('/admin/authentication');
    await expect(this.page.getByRole('heading', { name: 'Login' })).toBeVisible();
  }

  async login(user: string, password: string) {
    await this.email.fill(user);
    await this.password.fill(password);
    await this.loginButton.click();
  }
}
```

```ts
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { env } from '../utils/env';

const authFile = '.auth/admin.json';

setup('đăng nhập admin CRM / authenticate CRM admin', async ({ page }) => {
  setup.skip(!env.hasCrmCredentials(), 'Không có secrets (vd. PR từ fork) / No secrets available');

  const login = new LoginPage(page);
  await login.goto();
  await login.login(env.crmUser(), env.crmPassword());
  await expect(page).toHaveURL(/\/admin\/?$/);
  await expect(page).toHaveTitle(/Dashboard/);
  await page.context().storageState({ path: authFile });
});
```

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import 'dotenv/config';

export default defineConfig({
  testDir: './tests',
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  reporter: process.env.CI ? [['github'], ['html', { open: 'never' }]] : 'html',
  use: {
    baseURL: process.env.CRM_URL ?? 'https://crm.anhtester.com',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    {
      name: 'setup',
      testMatch: /.*\.setup\.ts/,
      use: { trace: 'off', video: 'off', screenshot: 'off' },
    },
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'], storageState: '.auth/admin.json' },
      dependencies: ['setup'],
    },
  ],
});
```

```yaml
# .github/workflows/playwright.yml (phần job)
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    environment: staging
    env:
      CRM_URL: ${{ vars.CRM_URL }}
      CRM_USER: ${{ secrets.CRM_USER }}
      CRM_PASSWORD: ${{ secrets.CRM_PASSWORD }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: lts/*, cache: npm }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report-${{ github.run_id }}
          path: playwright-report/      # KHÔNG upload .auth/
          retention-days: 5
```

```dotenv
# .env.example  (commit file này; KHÔNG có giá trị thật)
CRM_URL=https://crm.anhtester.com
CRM_USER=
CRM_PASSWORD=
```

```gitignore
# .gitignore
node_modules/
.env
.auth/
playwright-report/
test-results/
blob-report/
```

**Giải thích:**
1. `env.ts` gom việc đọc biến về một chỗ; lỗi thiếu biến rõ ràng.
2. `setup.skip(...)` — thiếu secret thì skip; các test của project `chromium` phụ thuộc `setup` nên cũng không chạy.
3. Project `setup` tắt trace/video/screenshot → không file nào ghi lại lúc gõ mật khẩu. Project `chromium` dùng phiên đã lưu nên **không** gõ mật khẩu nữa.
4. Workflow lấy biến từ environment `staging`; `vars` cho URL, `secrets` cho credential.
5. Thư mục `.auth/` (chứa cookie) không commit, không upload.

**Cách tự kiểm chứng:** chạy `npx playwright test --trace on --project=chromium` trên máy (chỉ để kiểm tra, không dùng trên CI), mở trace bằng `npx playwright show-trace` → tab Actions không có `fill` mật khẩu.

---

## Đáp án Bài 4

**Bước 1 — Liệt kê vấn đề / Problems in the old test:**

| # | Vấn đề | Hậu quả |
|---|---|---|
| 1 | Credential hardcode | Lộ trong git |
| 2 | Đăng nhập UI trong mỗi test | Chậm, trace chứa mật khẩu |
| 3 | `waitForTimeout` | Chậm + flaky |
| 4 | `'ABC Company'` cố định | Trùng dữ liệu trên demo dùng chung |
| 5 | Không cleanup | Rác dữ liệu |
| 6 | URL tuyệt đối | Không đổi được môi trường |
| 7 | `expect(await …inputValue())` | Không tự chờ (không web-first) |
| 8 | Locator CSS rải trong test | Khó bảo trì |

**Bước 2 — Framework:**

```ts
// data/factories.ts
export const uniqueCompany = (prefix = 'AT Company') => `${prefix} ${Date.now()}`;
```

```ts
// components/BootstrapSelect.ts
import type { Page } from '@playwright/test';

export class BootstrapSelect {
  constructor(private readonly page: Page, private readonly dataId: string) {}

  async choose(optionText: string) {
    await this.page.locator(`button[data-id="${this.dataId}"]`).click();
    // Kiểm tra DOM thực tế: nếu option không có role "option", đổi sang getByText trong menu đang mở
    await this.page.getByRole('option', { name: optionText, exact: true }).click();
  }
}
```

```ts
// pages/NewCustomerPage.ts
import { type Page, type Locator, expect } from '@playwright/test';
import { BootstrapSelect } from '../components/BootstrapSelect';

export type CustomerInput = { company: string; city?: string; country?: string };

export class NewCustomerPage {
  readonly company: Locator;
  readonly city: Locator;
  readonly saveButton: Locator;
  readonly country: BootstrapSelect;

  constructor(private readonly page: Page) {
    this.company = page.locator('#company');          // label có dấu * bắt buộc → dùng id ổn định đã xác minh
    this.city = page.locator('#city');
    this.saveButton = page.getByRole('button', { name: 'Save', exact: true }).first();
    this.country = new BootstrapSelect(page, 'country');
  }

  async goto() {
    await this.page.goto('/admin/clients/client');
    await expect(this.company).toBeVisible();
  }

  async create(data: CustomerInput) {
    await this.company.fill(data.company);
    if (data.city) await this.city.fill(data.city);
    if (data.country) await this.country.choose(data.country);
    await this.saveButton.click();
  }
}
```

```ts
// pages/CustomersPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class CustomersPage {
  readonly table: Locator;
  readonly searchBox: Locator;

  constructor(private readonly page: Page) {
    this.table = page.locator('table#clients');
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
  }

  async goto() {
    await this.page.goto('/admin/clients');
    await expect(this.table).toBeVisible();
  }

  async search(text: string) {
    await this.searchBox.fill(text);
  }

  rowByCompany(company: string): Locator {
    return this.table.getByRole('row').filter({ hasText: company });
  }

  async deleteByCompany(company: string) {
    await this.goto();
    await this.search(company);
    const row = this.rowByCompany(company);
    await row.hover();                                      // link Delete hiện khi hover
    this.page.once('dialog', (dialog) => dialog.accept());  // CRM hỏi xác nhận bằng confirm()
    await row.getByRole('link', { name: 'Delete' }).click();
    await expect(row).toHaveCount(0);
  }
}
```

```ts
// fixtures/index.ts
import { test as base, expect } from '@playwright/test';
import { CustomersPage } from '../pages/CustomersPage';
import { NewCustomerPage } from '../pages/NewCustomerPage';
import { uniqueCompany } from '../data/factories';

type Fixtures = {
  customersPage: CustomersPage;
  newCustomerPage: NewCustomerPage;
  tempCompany: string;            // tạo tên duy nhất + tự dọn sau test
};

export const test = base.extend<Fixtures>({
  customersPage: async ({ page }, use) => { await use(new CustomersPage(page)); },
  newCustomerPage: async ({ page }, use) => { await use(new NewCustomerPage(page)); },
  tempCompany: async ({ customersPage }, use) => {
    const name = uniqueCompany();
    await use(name);
    await customersPage.deleteByCompany(name).catch(() => {}); // cleanup kể cả khi test fail giữa chừng
  },
});
export { expect };
```

```ts
// tests/crm/customers.spec.ts
import { test, expect } from '../../fixtures';

test('tạo khách hàng mới / create customer', { tag: ['@smoke', '@crm'] }, async ({ newCustomerPage, customersPage, tempCompany }) => {
  await newCustomerPage.goto();
  await newCustomerPage.create({ company: tempCompany, city: 'Ha Noi', country: 'Vietnam' });

  await expect(newCustomerPage.company).toHaveValue(tempCompany);   // web-first, tự chờ

  await customersPage.goto();
  await customersPage.search(tempCompany);
  await expect(customersPage.rowByCompany(tempCompany)).toBeVisible();
});
```

```jsonc
// package.json (scripts)
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "test": "playwright test",
    "test:smoke": "playwright test --grep @smoke"
  }
}
```

```markdown
<!-- CLAUDE.md -->
# CLAUDE.md
## Commands
- `npm run typecheck` (must pass) · `npm run test:smoke` · `npm test`
## Structure
pages/ · components/ · fixtures/ · data/ · utils/ · tests/
## Conventions
- Prefer getByRole/getByLabel; stable ids only when labels are ambiguous (e.g. #company).
- No waitForTimeout; use web-first assertions.
- Use `tempCompany` fixture (unique + auto cleanup) for customer data.
- Import test/expect from fixtures/ in tests.
- Tag tests @smoke or @regression.
## Secrets
- Only process.env.CRM_USER / CRM_PASSWORD via utils/env.ts. Never print or commit .env/.auth.
## Changing code
- Never weaken assertions to pass; run typecheck + affected tests and show output.
```

**Giải thích các quyết định:**
1. Đăng nhập chuyển về project `setup` (Bài 3) → test không biết gì về credential.
2. Fixture `tempCompany` gói cả **tạo tên duy nhất** lẫn **dọn dẹp** (phần sau `use()` chạy kể cả khi test fail).
3. `toHaveValue` thay `expect(await inputValue())` → tự chờ.
4. `BootstrapSelect` dùng lại cho Country, Currency, Groups.
5. Dùng `#company` có lý do ghi rõ (label chứa dấu `*` bắt buộc); đây là ngoại lệ có chủ đích, không phải thói quen.

**Kết quả:** `npm run typecheck` → không output (thành công); `npm run test:smoke` → `✓ [setup] … ✓ [chromium] › crm/customers.spec.ts › tạo khách hàng mới / create customer @smoke @crm` … `2 passed`.

---

## Đáp án Bài 5

```ts
// playwright.config.ts (phần reporter)
reporter: process.env.CI ? [['blob'], ['github']] : [['html', { open: 'on-failure' }]],
```

```yaml
# .github/workflows/playwright-sharded.yml
name: Playwright (sharded)

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: pw-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  typecheck:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: lts/*, cache: npm }
      - run: npm ci
      - run: npx tsc --noEmit

  e2e:
    needs: typecheck
    runs-on: ubuntu-latest
    timeout-minutes: 20
    environment: staging
    strategy:
      fail-fast: false
      matrix:
        shardIndex: [1, 2, 3, 4]
        shardTotal: [4]
    env:
      CRM_URL: ${{ vars.CRM_URL }}
      CRM_USER: ${{ secrets.CRM_USER }}
      CRM_PASSWORD: ${{ secrets.CRM_PASSWORD }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: lts/*, cache: npm }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: blob-report-${{ matrix.shardIndex }}
          path: blob-report/
          retention-days: 1

  merge-reports:
    needs: e2e
    if: ${{ !cancelled() }}
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: lts/*, cache: npm }
      - run: npm ci
      - uses: actions/download-artifact@v4
        with:
          path: all-blob-reports
          pattern: blob-report-*
          merge-multiple: true
      - run: npx playwright merge-reports --reporter html ./all-blob-reports
      - uses: actions/upload-artifact@v4
        with:
          name: html-report--attempt-${{ github.run_attempt }}
          path: playwright-report/
          retention-days: 5
```

**Giải thích / Explanation:**

| Phần | Vì sao |
|---|---|
| `typecheck` riêng, `e2e: needs: typecheck` | Lỗi kiểu → dừng ngay, không tốn 4 runner |
| `fail-fast: false` | 1 shard fail không huỷ 3 shard còn lại → report đầy đủ |
| `--shard=i/4` | Playwright chia test thành 4 phần ~bằng nhau |
| Reporter `blob` trên CI | Định dạng trung gian để gộp; `github` vẫn tạo annotation |
| `retention-days: 1` cho blob | Chỉ cần tới khi gộp xong → ít rủi ro lộ |
| `merge-reports: if: !cancelled()` | Gộp cả khi có shard fail (đó là lúc cần report nhất) |
| `pattern` + `merge-multiple` | Tải mọi `blob-report-*` vào 1 thư mục |
| `cancel-in-progress` chỉ khi PR | Run trên `main` luôn chạy hết để có lịch sử đầy đủ |
| `environment`/secrets chỉ ở `e2e` | `typecheck` và `merge-reports` không cần, không nhận |
| `run_attempt` trong tên | Re-run không bị trùng tên artifact |

**Chống lộ mật khẩu qua report gộp / Leak protection:** report gộp chứa trace của **mọi** shard → áp dụng: project `setup` tắt trace (Bài 3), `trace: 'on-first-retry'`, retention ngắn, repo private, không publish Pages public, tài khoản test quyền thấp; nếu nghi lộ → **rotate** secret trước, xoá artifact sau.

> Lưu ý: với sharding, project `setup` chạy ở **mỗi** shard (vì là dependency) → 4 lần đăng nhập; chấp nhận được. Nếu muốn tránh, có thể đăng nhập bằng API cho nhanh.

**Kết quả:** tab Actions hiển thị `typecheck` → 4 job `e2e (1, 4)`…`e2e (4, 4)` chạy song song (~7 phút thay vì 25) → `merge-reports`; tải `html-report--attempt-1` → `npx playwright show-report <thư-mục>` thấy đủ 300 test.

---

👉 [Quay lại bài giảng / Back to lesson](./README.md) · [Phỏng vấn / Interview](./phong-van.md)
