# Bài 13 (Phần B) — CI/CD với GitHub Actions và Framework Playwright hoàn chỉnh với AI
# Lesson 13 (Part B) — CI/CD with GitHub Actions and a complete Playwright framework with AI

> 🎯 **Mục tiêu / Goal:** Sau bài này, em sẽ tự viết được một workflow GitHub Actions chạy Playwright khi push, khi mở Pull Request và theo lịch; biết cất tài khoản test vào secrets một cách an toàn; hiểu vì sao mật khẩu có thể lộ qua trace/report; và biết "đóng gói" project thành một framework hoàn chỉnh (có `CLAUDE.md`, `README`, kiểm kiểu TypeScript, test `@smoke`) rồi dùng AI (Claude Code) để duyệt lại.
>
> *After this lesson you can write a GitHub Actions workflow for Playwright, manage test credentials safely, understand trace/report leaks, and turn your project into a reviewed, documented framework.*

---

## Mục lục / Table of contents

- [0. Bức tranh tổng thể / The big picture](#0-bức-tranh-tổng-thể--the-big-picture)
- [1. Tạo workflow GitHub Actions cho Playwright / Creating a Playwright workflow](#1-tạo-workflow-github-actions-cho-playwright--creating-a-playwright-workflow)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Cú pháp và cách sử dụng / Syntax & usage](#12-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [1.3 Ứng dụng thực tế / Real-world usage](#13-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [1.4 Best Practices](#14-best-practices)
- [2. Chạy test khi push, Pull Request và theo lịch / Triggers](#2-chạy-test-khi-push-khi-tạo-pull-request-và-theo-lịch--triggers-push-pr-schedule-manual)
- [3. Biến môi trường và secrets cho tài khoản test / Env vars & secrets](#3-biến-môi-trường-và-secrets-cho-tài-khoản-test--environment-variables--secrets)
- [4. Mật khẩu lộ qua trace và report / Password leaks via trace & report](#4-mật-khẩu-lộ-qua-trace-và-report--password-leaks-via-traces--reports)
- [5. Nhìn lại project như một framework / Your project as a framework](#5-nhìn-lại-project-như-một-framework-và-so-với-framework-mẫu--your-project-as-a-framework)
- [6. Dùng Claude Code và claude-testing-skills để duyệt framework / AI review](#6-dùng-claude-code-và-bộ-kit-claude-testing-skills-để-duyệt-framework--reviewing-the-framework-with-claude-code)
- [7. Hoàn thiện: CLAUDE.md, README, kiểm kiểu TS, test @smoke / Finishing touches](#7-hoàn-thiện-claudemd-readme-kiểm-kiểu-typescript-và-test-smoke--finishing-touches)
- [8. Chạy toàn bộ trên máy và trên CI, đọc kết quả / Run locally & on CI, read results](#8-chạy-toàn-bộ-trên-máy-và-trên-ci-đọc-kết-quả--run-everything-locally-and-on-ci-read-the-results)
- [9. Tổng kết / Summary](#9-tổng-kết--summary)

---

## 0. Bức tranh tổng thể / The big picture

Hãy tưởng tượng em mở một tiệm bánh. Mỗi sáng, trước khi mở cửa, có một nhân viên **tự động** nếm thử từng loại bánh và dán nhãn "OK" hoặc "Hỏng". Em không cần nhớ để làm việc đó — nó **luôn xảy ra**. CI chính là "nhân viên nếm bánh" đó cho code.

*Imagine a bakery where someone automatically tastes every cake before opening. CI is that taster for your code.*

| Thuật ngữ / Term | Nghĩa tiếng Việt | English definition |
|---|---|---|
| **CI** (Continuous Integration) | Tích hợp liên tục: mỗi lần đẩy code lên, hệ thống tự build + chạy test | Automatically build and test every change |
| **CD** (Continuous Delivery/Deployment) | Chuyển giao/triển khai liên tục: tự đưa code đã qua test lên môi trường | Automatically release tested changes |
| **GitHub Actions** | Dịch vụ CI/CD có sẵn trong GitHub | GitHub's built-in CI/CD service |
| **Workflow** | Một "quy trình" mô tả bằng file YAML trong `.github/workflows/` | An automated process defined in YAML |
| **Runner** | Máy ảo chạy workflow (vd. `ubuntu-latest`) | The VM that executes jobs |
| **Artifact** | File kết quả được lưu lại sau khi chạy (report, trace) | Files saved from a run |
| **Framework** | Bộ khung có cấu trúc, quy ước, công cụ để viết test nhất quán | A structured, conventional codebase for tests |

Luồng tổng thể / Overall flow:

```text
Dev viết test ──► git push / mở PR ──► GitHub Actions (runner Ubuntu)
                                          │ 1. checkout code
                                          │ 2. cài Node + npm ci
                                          │ 3. tsc --noEmit (kiểm kiểu)
                                          │ 4. cài browser Playwright
                                          │ 5. npx playwright test
                                          ▼
                              ✅/❌ trên PR + artifact playwright-report
```

---

## 1. Tạo workflow GitHub Actions cho Playwright / Creating a Playwright workflow

### 1.1 Kiến thức nền tảng / Foundations

**Vì sao cần CI? / Why CI?**
Khi chỉ chạy test trên máy mình, em sẽ gặp: "quên chạy", "máy em chạy được mà máy người khác lỗi", "test hỏng 3 tuần mới phát hiện". CI giải quyết bằng cách chạy test **tự động, trên môi trường sạch, giống nhau mỗi lần**.
*CI runs tests automatically on a clean, reproducible machine, so failures are caught early and nobody "forgets" to test.*

**Cấu trúc phân cấp / Hierarchy:** `workflow` ⟶ nhiều `job` ⟶ nhiều `step`.

| Khái niệm | Giống như… (ví dụ đời thường) | Ghi chú |
|---|---|---|
| Workflow | Cả "quy trình mở cửa tiệm" | 1 file `.yml` |
| Event / trigger (`on`) | "Khi nào" bắt đầu: 6h sáng, khi có khách đặt | `push`, `pull_request`, `schedule`… |
| Job | Một nhân viên làm một việc lớn | Mỗi job chạy trên **runner riêng**, mặc định song song |
| Step | Từng thao tác nhỏ của nhân viên | Chạy **tuần tự** trong job |
| Action (`uses:`) | Dụng cụ mua sẵn (máy đánh trứng) | Code tái sử dụng, vd. `actions/checkout` |
| `run:` | Tự tay làm | Lệnh shell |

**Dễ nhầm / Easily confused:**

| A | B | Khác nhau |
|---|---|---|
| `uses:` | `run:` | `uses` gọi một action có sẵn; `run` chạy lệnh shell |
| `npm ci` | `npm install` | `npm ci` cài **đúng** theo `package-lock.json`, xoá `node_modules` cũ, lỗi nếu lock không khớp → dùng cho CI. `npm install` có thể cập nhật lock |
| `npx playwright install --with-deps` | `npx playwright install` | `--with-deps` cài thêm thư viện hệ điều hành (font, libnss…) mà runner Linux sạch có thể thiếu |
| GitHub Actions | Jenkins / GitLab CI / Azure Pipelines | Cùng ý tưởng; khác cú pháp & nơi host. Playwright có tài liệu cho tất cả |

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

File workflow đặt ở **`.github/workflows/<tên>.yml`** tại gốc repo. YAML dùng **thụt lề bằng dấu cách** (không dùng Tab) để thể hiện cha–con.
*Workflows live in `.github/workflows/`. YAML uses space indentation to express nesting.*

#### Ví dụ 1 (đơn giản) / Example 1 (simple) — "Hello CI"

```yaml
name: Hello CI                 # 1
on: push                       # 2
jobs:                          # 3
  hello:                       # 4
    runs-on: ubuntu-latest     # 5
    steps:                     # 6
      - run: echo "Xin chào CI / Hello CI"   # 7
```

| Dòng | Giải thích / Explanation |
|---|---|
| 1 | Tên hiển thị trong tab **Actions** / Display name |
| 2 | Chạy mỗi khi có `push` lên bất kỳ nhánh nào / Trigger on any push |
| 3 | Bắt đầu danh sách job / Jobs map |
| 4 | ID của job (tự đặt, không dấu cách) / Job id |
| 5 | Máy chạy: Ubuntu mới nhất do GitHub cung cấp / Hosted runner |
| 6 | Danh sách bước / Steps list |
| 7 | Một bước chạy lệnh shell / A shell step |

**Kết quả mong đợi / Expected result:** Tab *Actions* xuất hiện run "Hello CI" ✅, mở job `hello` thấy log `Xin chào CI / Hello CI`.

#### Ví dụ 2 (trung bình) / Example 2 (intermediate) — chạy Playwright tối thiểu

```yaml
name: Playwright Tests
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4            # 1 lấy code
      - uses: actions/setup-node@v4          # 2 cài Node
        with:
          node-version: lts/*
      - run: npm ci                          # 3 cài dependency
      - run: npx playwright install --with-deps   # 4 cài browser
      - run: npx playwright test             # 5 chạy test
```

1. `actions/checkout` tải code repo vào runner (runner ban đầu **trống trơn**).
2. `actions/setup-node` cài Node.js; `lts/*` = bản LTS mới nhất.
3. `npm ci` cài đúng phiên bản trong `package-lock.json`.
4. Tải Chromium/Firefox/WebKit + thư viện hệ thống.
5. Chạy toàn bộ test theo `playwright.config.ts`.

**Kết quả mong đợi:** Log step 5 hiển thị dạng `Running 24 tests using 1 worker … 24 passed (1.2m)`. Nếu có test fail → step đỏ ❌, cả run đỏ. Nhưng **không có report để xem** — đó là lý do cần ví dụ 3.

#### Ví dụ 3 (nâng cao) / Example 3 (advanced) — workflow đầy đủ, chú thích từng dòng

Đây là workflow "chuẩn" em sẽ dùng cho khoá học. *This is the full, production-style workflow.*

```yaml
# .github/workflows/playwright.yml
name: Playwright Tests                                   # 1

on:                                                      # 2
  push:                                                  # 3
    branches: [main]                                     # 4
  pull_request:                                          # 5
    branches: [main]                                     # 6
  schedule:                                              # 7
    - cron: '0 0 * * 1-5'                                # 8  00:00 UTC = 07:00 VN, T2–T6
  workflow_dispatch:                                     # 9
    inputs:                                              # 10
      grep:                                              # 11
        description: 'Lọc test theo tag, vd @smoke'      # 12
        required: false                                  # 13
        default: ''                                      # 14

permissions:                                             # 15
  contents: read                                         # 16

concurrency:                                             # 17
  group: playwright-${{ github.ref }}                    # 18
  cancel-in-progress: true                               # 19

jobs:                                                    # 20
  test:                                                  # 21
    name: E2E (Chromium)                                 # 22
    runs-on: ubuntu-latest                               # 23
    timeout-minutes: 30                                  # 24
    environment: staging                                 # 25
    env:                                                 # 26
      CI: true                                           # 27
      CRM_URL: ${{ vars.CRM_URL }}                       # 28
      CRM_USER: ${{ secrets.CRM_USER }}                  # 29
      CRM_PASSWORD: ${{ secrets.CRM_PASSWORD }}          # 30
    steps:                                               # 31
      - name: Checkout                                   # 32
        uses: actions/checkout@v4                        # 33

      - name: Setup Node                                 # 34
        uses: actions/setup-node@v4                      # 35
        with:                                            # 36
          node-version: lts/*                            # 37
          cache: npm                                     # 38

      - name: Install dependencies                       # 39
        run: npm ci                                      # 40

      - name: Type check                                 # 41
        run: npx tsc --noEmit                            # 42

      - name: Install Playwright browsers                # 43
        run: npx playwright install --with-deps chromium # 44

      - name: Run Playwright tests                       # 45
        env:                                             # 46
          GREP: ${{ inputs.grep }}                       # 47
        run: npx playwright test --project=chromium ${GREP:+--grep "$GREP"}   # 48

      - name: Upload HTML report                         # 49
        uses: actions/upload-artifact@v4                 # 50
        if: ${{ !cancelled() }}                          # 51
        with:                                            # 52
          name: playwright-report-${{ github.run_id }}   # 53
          path: playwright-report/                       # 54
          retention-days: 7                              # 55
```

**Giải thích từng dòng / Line-by-line:**

| Dòng | Ý nghĩa (VI) | Meaning (EN) |
|---|---|---|
| 1 | Tên workflow trong tab Actions | Workflow display name |
| 2 | Khối `on`: các sự kiện kích hoạt | Trigger events |
| 3–4 | Chạy khi push lên `main` | Run on push to `main` |
| 5–6 | Chạy khi có PR **nhắm vào** `main` (mở, push thêm commit, reopen) | Run on PRs targeting `main` |
| 7–8 | Chạy theo lịch, cron **theo giờ UTC**. `0 0 * * 1-5` = 00:00 UTC thứ 2–6 = **07:00 giờ Việt Nam** | Scheduled run, cron is UTC |
| 9 | Cho phép bấm nút **Run workflow** thủ công | Manual trigger button |
| 10–14 | Khai báo ô nhập `grep` khi chạy tay | Input for manual runs |
| 15–16 | Giới hạn quyền của `GITHUB_TOKEN` chỉ **đọc** code (nguyên tắc quyền tối thiểu) | Least-privilege token |
| 17–19 | Nếu push liên tục trên cùng nhánh, **huỷ run cũ** để tiết kiệm phút | Cancel superseded runs |
| 20–21 | Danh sách job; job id là `test` | Jobs; id `test` |
| 22 | Tên job hiển thị (cũng là tên "check" trên PR) | Job display name / PR check name |
| 23 | Runner Ubuntu (rẻ & nhanh; Playwright khuyên dùng Linux cho CI) | Linux hosted runner |
| 24 | Quá 30 phút thì huỷ (mặc định là 360 phút!) | Job timeout |
| 25 | Dùng **Environment** `staging` → lấy secrets/vars của environment đó, có thể có rule duyệt | Use environment secrets/vars |
| 26–30 | Biến môi trường cho **mọi step** trong job; `vars.*` = biến thường, `secrets.*` = bí mật (bị che `***` trong log) | Job-level env from vars & secrets |
| 27 | `CI=true` để `playwright.config.ts` bật retries, `forbidOnly`… (runner GitHub vốn đã đặt `CI=true`, viết rõ cho dễ hiểu) | Lets config detect CI |
| 32–33 | Lấy code | Checkout |
| 34–38 | Cài Node + **cache** thư mục npm theo `package-lock.json` → lần sau cài nhanh hơn | Node + npm cache |
| 39–40 | Cài dependency chính xác theo lock file | Clean install |
| 41–42 | Kiểm kiểu TypeScript, **không sinh file** (`--noEmit`). Sai kiểu → dừng sớm, khỏi tốn thời gian cài browser | Fail fast on type errors |
| 43–44 | Chỉ cài Chromium (nhanh hơn cài cả 3) + thư viện OS | Install only Chromium |
| 45–47 | Đưa input `grep` vào biến môi trường `GREP` (an toàn hơn chèn `${{ }}` thẳng vào lệnh shell — tránh *script injection*) | Pass input via env (safe) |
| 48 | `${GREP:+--grep "$GREP"}`: cú pháp bash "nếu `GREP` khác rỗng thì thêm `--grep "$GREP"`". Push/PR/schedule → `GREP` rỗng → chạy hết | Optional grep |
| 49–50 | Upload thư mục report thành artifact | Upload report |
| 51 | `!cancelled()`: upload **cả khi test fail** (mặc định step chỉ chạy nếu các step trước thành công) | Run even after failures |
| 53 | Tên artifact duy nhất cho mỗi run | Unique artifact name |
| 54 | Thư mục mà HTML reporter sinh ra | Report folder |
| 55 | Tự xoá sau 7 ngày — giảm rủi ro lộ dữ liệu (xem mục 4) | Short retention |

> 💡 **Phiên bản action / Action versions:** `@v4` là major version phổ biến tại thời điểm viết; có thể đã có major mới hơn. Hãy kiểm tra trang GitHub của mỗi action (vd. `actions/checkout`). Lệnh `npm init playwright@latest` cũng có thể tự sinh file workflow mẫu.
> *Always check each action's repo for the latest major version.*

**`playwright.config.ts` đi kèm / Matching config** (phần liên quan CI):

```ts
import { defineConfig, devices } from '@playwright/test';
import 'dotenv/config';                                       // 1 đọc .env khi chạy local

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,                               // 2 cấm test.only trên CI
  retries: process.env.CI ? 2 : 0,                            // 3 retry trên CI
  workers: process.env.CI ? 1 : undefined,                    // 4 ổn định trên runner nhỏ
  reporter: process.env.CI
    ? [['github'], ['html', { open: 'never' }], ['list']]     // 5 annotation trên PR + HTML
    : [['html', { open: 'on-failure' }], ['list']],
  use: {
    baseURL: process.env.CRM_URL ?? 'https://crm.anhtester.com',
    trace: 'on-first-retry',                                  // 6 chỉ ghi trace khi retry
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'], storageState: '.auth/admin.json' },
      dependencies: ['setup'],
    },
  ],
});
```

1. `dotenv/config` nạp `.env` khi chạy máy mình; trên CI không có `.env` nên giá trị đến từ `env:` của workflow.
2. Quên `test.only` → trên CI sẽ **fail** thay vì lặng lẽ chỉ chạy 1 test.
3. Retry 2 lần trên CI để phân biệt test **flaky** (pass ở lần retry) với lỗi thật.
4. 1 worker trên CI cho ổn định (runner mặc định có ít CPU). Có thể tăng hoặc dùng sharding khi suite lớn.
5. Reporter `github` tạo annotation lỗi ngay trong trang Summary của run và trên dòng code trong PR.
6. `on-first-retry`: trace chỉ ghi khi test retry → tiết kiệm dung lượng, và **giảm số trace chứa dữ liệu nhạy cảm**.

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Bối cảnh: suite CRM `https://crm.anhtester.com` dùng Page Object Model. Test cần đăng nhập, nên CI phải có `CRM_USER`/`CRM_PASSWORD`.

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
// tests/auth.setup.ts — chạy 1 lần, lưu phiên đăng nhập / log in once, save session
import { test as setup, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

setup('đăng nhập admin / authenticate admin', async ({ page }) => {
  const user = process.env.CRM_USER;
  const password = process.env.CRM_PASSWORD;
  if (!user || !password) throw new Error('Thiếu CRM_USER / CRM_PASSWORD (Missing credentials)');

  const login = new LoginPage(page);
  await login.goto();
  await login.login(user, password);
  await expect(page).toHaveTitle(/Dashboard/);
  await page.context().storageState({ path: '.auth/admin.json' });
});
```

❌ **Code chưa tốt / Bad workflow:**

```yaml
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install                       # có thể đổi lock, không tái lập
      - run: npx playwright install            # thiếu --with-deps → có thể lỗi thư viện OS
      - run: CRM_PASSWORD=<mat-khau-that> npx playwright test   # mật khẩu thật trong repo!
      - uses: actions/upload-artifact@v4       # không có if → test fail thì KHÔNG upload
        with: { name: report, path: playwright-report/ }
```

Vì sao tệ: mật khẩu nằm trong lịch sử git **vĩnh viễn**; `npm install` không tái lập; thiếu `--with-deps`; report không được upload đúng lúc cần nhất (khi fail); không có `timeout-minutes` (job treo tới 6 tiếng); không giới hạn `permissions`.

✅ **Code tốt / Good:** chính là Ví dụ 3 ở trên — secrets qua `${{ secrets.* }}`, `npm ci`, `--with-deps`, `if: ${{ !cancelled() }}`, `timeout-minutes`, `permissions: contents: read`, `retention-days`.

### 1.4 Best Practices

**Lỗi người mới / Beginner mistakes:**

| ❌ Sai | ✅ Sửa | Lý do |
|---|---|---|
| Đặt file ở `github/workflows/` hoặc `.github/workflow/` | `.github/workflows/` (có dấu chấm, có chữ **s**) | Sai đường dẫn → GitHub không thấy workflow |
| Thụt lề bằng Tab | Dùng 2 dấu cách | YAML không cho phép Tab |
| `if: always()` cho upload | `if: ${{ !cancelled() }}` | `always()` chạy cả khi bị huỷ thủ công → tốn thời gian vô ích |
| Không commit `package-lock.json` | Commit lock file | `npm ci` bắt buộc có lock |
| Test phụ thuộc file `.env` | Đọc `process.env.*`, CI truyền qua `env:` | `.env` không (và không được) có trên CI |
| `cron: '0 7 * * *'` mong chạy 7h sáng VN | `'0 0 * * *'` | Cron là **UTC**; VN = UTC+7 |
| `run: npx playwright test --grep "${{ inputs.grep }}"` | Đưa qua `env:` rồi dùng `$GREP` | Chèn `${{ }}` trực tiếp vào shell có thể bị *script injection* |

**Senior chú ý / What seniors watch for:**
- **Fail fast:** `tsc --noEmit` (và lint) trước khi cài browser.
- **Quyền tối thiểu:** `permissions: contents: read` ở cấp workflow, chỉ mở thêm ở job cần.
- **Pin version:** action theo major (`@v4`) hoặc theo commit SHA cho repo cần bảo mật cao.
- **Chi phí:** `concurrency` + `cancel-in-progress`, cài 1 browser nếu chỉ chạy 1 project, cache npm.
- **Scale:** suite lớn → `strategy.matrix` + `--shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}` + reporter `blob` rồi `npx playwright merge-reports` (có trong bài tập Senior).

---

## 2. Chạy test khi push, khi tạo Pull Request và theo lịch / Triggers (push, PR, schedule, manual)

### 2.1 Kiến thức nền tảng / Foundations

**Trigger (sự kiện kích hoạt)** là "cái chuông báo" cho workflow biết khi nào phải chạy. *A trigger is the event that starts a workflow.*

| Trigger | Khi nào chạy | Dùng để | Ví dụ đời thường |
|---|---|---|---|
| `push` | Có commit được đẩy lên nhánh | Bảo vệ nhánh chính sau khi merge | Kiểm tra hàng khi nhập kho |
| `pull_request` | PR mở / có commit mới / reopen | **Chặn** code lỗi trước khi merge | Kiểm tra trước khi cho hàng vào kho |
| `schedule` | Theo lịch cron (UTC) | Bắt lỗi do **môi trường/dữ liệu** thay đổi dù code không đổi (nightly regression) | Đi tuần tra mỗi sáng |
| `workflow_dispatch` | Bấm nút tay (hoặc qua API/CLI) | Chạy lại, chạy 1 nhóm test, demo | Gọi kiểm tra đột xuất |

**Dễ nhầm / Easily confused:** `pull_request` vs `pull_request_target`.

| | `pull_request` | `pull_request_target` |
|---|---|---|
| Code workflow dùng | Của PR (merge commit) | Của **nhánh đích** (base) |
| Secrets với PR từ fork | **Không có** | Có (nguy hiểm!) |
| Dùng cho test | ✅ Đúng | ❌ Tránh — nếu checkout code PR rồi chạy, kẻ xấu có thể đánh cắp secrets |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

#### Cron gồm 5 trường / Cron's five fields

```text
┌──────── phút / minute (0-59)
│ ┌────── giờ / hour (0-23)  ← UTC!
│ │ ┌──── ngày trong tháng / day of month (1-31)
│ │ │ ┌── tháng / month (1-12)
│ │ │ │ ┌ thứ / day of week (0-6, 0 = Chủ nhật/Sunday)
│ │ │ │ │
0 0 * * 1-5
```

| Cron | Nghĩa (UTC) | Giờ Việt Nam (UTC+7) |
|---|---|---|
| `0 0 * * *` | 00:00 mỗi ngày | 07:00 mỗi ngày |
| `30 17 * * *` | 17:30 mỗi ngày | 00:30 ngày **hôm sau** |
| `0 1 * * 1-5` | 01:00 thứ 2–6 | 08:00 thứ 2–6 |
| `0 */6 * * *` | Mỗi 6 giờ | 07:00, 13:00, 19:00, 01:00 |

> ⚠️ Lưu ý về `schedule`: (1) luôn chạy trên **nhánh mặc định** (default branch) với code mới nhất của nhánh đó; (2) có thể bị **trễ** (thậm chí bị bỏ qua) khi GitHub tải cao, nhất là đầu giờ — chọn phút lẻ (vd. `17 0 * * *`); (3) ở repo public, lịch có thể tự tắt sau thời gian dài repo không có hoạt động; (4) khoảng ngắn nhất là 5 phút. Muốn quy đổi giờ cron, dùng công cụ như crontab.guru (nhớ trừ 7 giờ).
> *Scheduled runs use the default branch, may be delayed, and are in UTC.*

#### Ví dụ 1 — chỉ push lên main / push to main only

```yaml
on:
  push:
    branches: [main]
```
**Kết quả:** push lên `feature/login` → không chạy; merge vào `main` → chạy.

#### Ví dụ 2 — PR, bỏ qua thay đổi chỉ là tài liệu / PR, ignore docs-only changes

```yaml
on:
  pull_request:
    branches: [main]
    paths-ignore:
      - '**/*.md'
      - 'docs/**'
```
1. `branches: [main]` — chỉ PR nhắm vào `main`.
2. `paths-ignore` — nếu PR **chỉ** sửa file `.md` hoặc `docs/` thì không chạy test.

**Kết quả:** PR sửa `README.md` → không có check Playwright; PR sửa `pages/LoginPage.ts` → chạy.

> ⚠️ Nếu nhánh `main` có **required status check** là job này, PR chỉ sửa docs sẽ kẹt ở trạng thái "Expected — Waiting for status". Khi đó đừng dùng `paths-ignore`, hoặc dùng cách khác (job luôn chạy nhưng bỏ qua các bước nặng).

#### Ví dụ 3 — đủ bộ: push + PR + nightly + chạy tay với lựa chọn / everything + manual inputs

```yaml
on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: '17 19 * * *'          # 19:17 UTC = 02:17 sáng VN
  workflow_dispatch:
    inputs:
      suite:
        description: 'Chọn bộ test / Test suite'
        type: choice
        options: [smoke, regression]
        default: smoke

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: lts/*, cache: npm }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - name: Smoke cho push/PR, full cho lịch / Smoke on push & PR, full nightly
        env:
          EVENT: ${{ github.event_name }}
          SUITE: ${{ inputs.suite }}
        run: |
          if [ "$EVENT" = "schedule" ] || [ "$SUITE" = "regression" ]; then
            npx playwright test
          else
            npx playwright test --grep @smoke
          fi
```

| Phần | Giải thích |
|---|---|
| `pull_request:` để trống | Chạy với PR vào **mọi** nhánh |
| `'17 19 * * *'` | Phút lẻ để tránh giờ cao điểm; 19:17 UTC = 02:17 VN |
| `type: choice` | Hiện dropdown khi bấm **Run workflow** |
| `github.event_name` | Tên sự kiện hiện tại: `push`, `pull_request`, `schedule`, `workflow_dispatch` |
| `inputs.suite` | Giá trị nhập tay; rỗng với các trigger khác |
| `run: \|` | Khối nhiều dòng shell (bash trên Ubuntu) |

**Kết quả mong đợi:**
- Push/PR → log `npx playwright test --grep @smoke` → vd. `5 passed (40s)`.
- 02:17 sáng VN → chạy full → vd. `48 passed (6.3m)`.
- Actions → *Playwright Tests* → **Run workflow** → chọn `regression` → chạy full. (Nút này chỉ hiện khi file workflow đã có trên **nhánh mặc định**.)

Chạy tay bằng GitHub CLI (tuỳ chọn): `gh workflow run playwright.yml -f suite=regression`.

### 2.3 Ứng dụng thực tế / Real-world usage

Gắn tag `@smoke` cho test CRM quan trọng nhất để push/PR chạy nhanh:

```ts
// tests/crm/customers-list.spec.ts
import { test, expect } from '@playwright/test';
import { CustomersPage } from '../../pages/CustomersPage';

test('mở danh sách khách hàng / open customers list', { tag: '@smoke' }, async ({ page }) => {
  const customers = new CustomersPage(page);
  await customers.goto();                                   // /admin/clients
  await expect(customers.table).toBeVisible();              // table#clients
  await expect(page.getByRole('link', { name: 'New Customer' })).toBeVisible();
});
```

❌ **Bad:** chạy **toàn bộ** regression (20 phút) cho mỗi push → dev chờ lâu, bắt đầu phớt lờ CI.
✅ **Good:** PR chạy `@smoke` (1–2 phút) + nightly chạy full → phản hồi nhanh, vẫn phủ rộng.

### 2.4 Best Practices
- Bật **branch protection / ruleset** cho `main`: *Require status checks to pass* → chọn check `E2E (Chromium)`. Nếu không, CI đỏ vẫn merge được.
- Nightly fail cần có người nhận: thêm thông báo (Slack/Teams/email) hoặc xem tab Actions mỗi sáng.
- Đừng để test **ghi dữ liệu** chạy song song từ nhiều trigger trên cùng tài khoản demo mà không có dữ liệu duy nhất (`Date.now()`).
- Dùng `concurrency.group` có `${{ github.event_name }}` nếu không muốn nightly huỷ run PR (hoặc ngược lại).

---

## 3. Biến môi trường và secrets cho tài khoản test / Environment variables & secrets

### 3.1 Kiến thức nền tảng / Foundations

- **Biến môi trường (environment variable)**: cặp `TÊN=giá trị` mà hệ điều hành đưa cho chương trình. Trong Node đọc bằng `process.env.TÊN`. *Key–value pairs the OS provides to a process.*
- **Secret**: biến **bí mật** được GitHub mã hoá, chỉ giải mã khi workflow chạy, và **tự che `***`** nếu in ra log. *Encrypted value, masked in logs.*
- **Variable (`vars`)**: biến **không bí mật** (URL, tên môi trường), hiển thị rõ. *Plain configuration values.*

Ví dụ đời thường: `vars` như **địa chỉ** văn phòng (ai biết cũng được); `secrets` như **chìa khoá** văn phòng (cất trong két).

| | `.env` (local) | `vars` (GitHub) | `secrets` (GitHub) |
|---|---|---|---|
| Nơi lưu | File trên máy, **phải** nằm trong `.gitignore` | Settings → Secrets and variables → Actions → *Variables* | … → *Secrets* |
| Mã hoá | Không | Không | Có |
| Che trong log | — | Không | Có (`***`) |
| Đọc trong YAML | — | `${{ vars.CRM_URL }}` | `${{ secrets.CRM_PASSWORD }}` |
| Xem lại sau khi lưu | Có | Có | **Không** (chỉ ghi đè) |
| Ví dụ | Mọi thứ khi dev | `CRM_URL`, `BOOK_API_URL` | `CRM_USER`, `CRM_PASSWORD`, token API |

**Phạm vi / Scopes:** Organization → Repository → **Environment** (vd. `staging`, `production`). Trùng tên thì cấp hẹp hơn thắng (environment > repository > organization). Environment còn có **protection rules**: người duyệt bắt buộc (required reviewers), chỉ cho nhánh nhất định (deployment branches), thời gian chờ.
*Environment-level secrets override repository-level ones and can require approval.*

**Giới hạn với PR từ fork / Fork PR limits:** Với `pull_request` từ **fork**, GitHub **không** truyền secrets (trừ `GITHUB_TOKEN` chỉ đọc) — để người lạ không viết test in ra mật khẩu của em. Kết quả: `CRM_PASSWORD` là chuỗi rỗng → test đăng nhập fail. Cách xử lý: skip test cần đăng nhập khi thiếu secret, hoặc maintainer chạy sau khi review code. Ngoài ra, PR do Dependabot tạo dùng kho secrets riêng (*Dependabot secrets*).

**`permissions` & `GITHUB_TOKEN`:** mỗi run được cấp sẵn token `GITHUB_TOKEN`. `permissions: contents: read` giới hạn token chỉ đọc code → nếu một dependency độc hại chạy trong job, nó không thể dùng token để push code/sửa release. Khi đã khai báo `permissions`, mọi quyền không liệt kê = `none`.

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 — đọc biến trong test (local) / reading env locally

```dotenv
# .env  (KHÔNG commit / never commit — nằm trong .gitignore)
CRM_URL=https://crm.anhtester.com
CRM_USER=<email-tai-khoan-test>
CRM_PASSWORD=<mat-khau-tai-khoan-test>
```

```gitignore
# .gitignore
.env
.auth/
playwright-report/
test-results/
blob-report/
```

```ts
// utils/env.ts — đọc & kiểm tra biến 1 chỗ / validate env in one place
function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Thiếu biến môi trường ${name} / Missing env var ${name}`);
  return value;
}

export const env = {
  crmUrl: process.env.CRM_URL ?? 'https://crm.anhtester.com',
  crmUser: () => required('CRM_USER'),
  crmPassword: () => required('CRM_PASSWORD'),
};
```

1. `required()` ném lỗi **rõ ràng** thay vì để test `fill(undefined)` rồi timeout khó hiểu.
2. `crmUrl` có giá trị mặc định vì không bí mật.
3. `crmUser`/`crmPassword` là **hàm** → chỉ kiểm tra khi thật sự cần (test API public không bị fail vì thiếu secret).

**Kết quả khi thiếu biến:** `Error: Thiếu biến môi trường CRM_PASSWORD / Missing env var CRM_PASSWORD`.

Tạo thêm `.env.example` (được commit, **không** có giá trị thật) để đồng đội biết cần biến nào.

#### Ví dụ 2 — tạo secret và truyền vào job / creating and passing secrets

Trên GitHub: **Settings → Secrets and variables → Actions → New repository secret** → tên `CRM_PASSWORD`. Hoặc bằng GitHub CLI (CLI hỏi giá trị, không lưu trong lịch sử shell):

```bash
gh secret set CRM_USER            # CLI sẽ hỏi giá trị / prompts for value
gh secret set CRM_PASSWORD
gh variable set CRM_URL --body "https://crm.anhtester.com"
```

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    env:
      CRM_URL: ${{ vars.CRM_URL }}
    steps:
      - uses: actions/checkout@v4
      - run: echo "URL là $CRM_URL, user là $CRM_USER"
        env:
          CRM_USER: ${{ secrets.CRM_USER }}     # chỉ step này có / step-scoped
```

**Kết quả log:** `URL là https://crm.anhtester.com, user là ***` — secret bị che, var thì không. (Đây chỉ là demo cơ chế che; thực tế **đừng echo** secret.)

> Đặt `env` ở cấp **step** khi chỉ 1 step cần secret → giảm số chỗ có thể lộ.

#### Ví dụ 3 — environment có người duyệt + bỏ qua khi thiếu secret / environment + fork-safe skip

```yaml
permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    environment: staging            # secrets/vars của environment "staging"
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
```

```ts
// tests/auth.setup.ts (đoạn đầu)
import { test as setup } from '@playwright/test';

setup('authenticate', async ({ page }) => {
  setup.skip(!process.env.CRM_PASSWORD, 'Không có secret (vd. PR từ fork) / No secrets (fork PR)');
  // ... đăng nhập như mục 1.3
});
```

1. `environment: staging` → nếu environment có *required reviewers*, job **dừng chờ** người duyệt bấm Approve trước khi nhận secrets.
2. Thiếu secret → setup bị **skip**; các test thuộc project phụ thuộc (`dependencies: ['setup']`) sẽ không chạy thay vì fail đỏ khó hiểu.

**Kết quả** với PR từ fork: setup `skipped`, test phụ thuộc không chạy; với PR nội bộ: chạy bình thường.

> ⚠️ Cân nhắc: skip làm CI "xanh giả" cho fork PR. Ở repo nội bộ (không nhận fork) nên **fail** khi thiếu secret để phát hiện cấu hình sai.

### 3.3 Ứng dụng thực tế / Real-world usage

❌ **Bad:**
```ts
// pages/LoginPage.ts
async loginAsAdmin() {
  await this.email.fill('my.account@example.com');           // hardcode trong code
  await this.password.fill('<mat-khau-hardcode>');
  console.log('Login with', process.env.CRM_PASSWORD);   // in mật khẩu ra log
}
```
Vì sao tệ: mật khẩu vào lịch sử git; `console.log` in ra stdout và **vào cả HTML report**. GitHub chỉ che giá trị secret **khớp chính xác** trong log; nếu biến đổi (base64, cắt chuỗi, URL-encode) có thể **không** bị che.

✅ **Good:**
```ts
// pages/LoginPage.ts
async login(user: string, password: string) {
  await this.email.fill(user);
  await this.password.fill(password);
  await this.loginButton.click();
}
// tests/auth.setup.ts
await login.login(env.crmUser(), env.crmPassword());
```
Page Object **không biết** credential đến từ đâu; test lấy từ `env` đã kiểm tra.

### 3.4 Best Practices
- Tài khoản test **riêng**, quyền **thấp nhất** đủ dùng; không dùng tài khoản cá nhân/production.
- Đặt tên rõ ràng, nhất quán: `CRM_USER`, `CRM_PASSWORD`, `BOOK_API_TOKEN`.
- Nếu tạo giá trị bí mật **trong lúc chạy** (vd. token lấy từ API ở step shell), dùng `echo "::add-mask::$TOKEN"` để GitHub che nó.
- Không truyền secret cho action bên thứ ba không tin cậy.
- Không `echo` secret, không bật `set -x` trong step có secret.

---

## 4. Mật khẩu lộ qua trace và report / Password leaks via traces & reports

### 4.1 Kiến thức nền tảng / Foundations

GitHub che `***` trong **log**. Nhưng **trace, video, screenshot, HTML report** là **file** — GitHub **không** quét và che nội dung bên trong. Đây là chỗ nhiều team lộ mật khẩu mà không biết.
*Log masking does not apply to artifact contents such as traces and reports.*

Ví dụ đời thường: em che số tài khoản khi đọc to (log), nhưng lại **ghi âm** cả buổi (trace) rồi gửi file ghi âm cho người khác.

**Trace ghi lại những gì? / What does a trace record?**

| Thành phần trace | Có thể chứa mật khẩu? | Vì sao |
|---|---|---|
| Danh sách action | ✅ Có | Action `locator.fill(...)` hiển thị **giá trị đã nhập** |
| Network | ✅ Có | Request POST đăng nhập có body chứa mật khẩu; header `Authorization: Bearer …`; cookie phiên |
| DOM snapshot | ⚠️ Có thể | Ô `type="password"` hiển thị chấm khi xem, nhưng đừng giả định snapshot không chứa giá trị |
| Screenshot/video | Thường không với ô password | Nhưng token/email hiển thị trên trang thì lộ |
| Console / stdout | ✅ Nếu code `console.log` nó | |

HTML report nhúng **trace + screenshot + video + attachments + stdout**. Upload report thành artifact (ai có quyền đọc repo đều tải được — repo **public** là **cả thế giới**) hoặc publish lên GitHub Pages ⇒ lộ.

Ngoài ra **`storageState` (`.auth/admin.json`)** chứa cookie phiên — tương đương mật khẩu chừng nào cookie còn hạn.

### 4.2 Cú pháp và cách sử dụng / Syntax & usage — các biện pháp / mitigations

#### Ví dụ 1 — tắt trace cho project `setup` (nơi nhập mật khẩu)

```ts
// playwright.config.ts (trích)
projects: [
  {
    name: 'setup',
    testMatch: /.*\.setup\.ts/,
    use: { trace: 'off', video: 'off', screenshot: 'off' },  // không ghi lúc nhập mật khẩu
  },
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'], storageState: '.auth/admin.json' },
    dependencies: ['setup'],
  },
],
```
**Kết quả:** test thật vẫn có trace khi retry, nhưng trace **không** chứa thao tác gõ mật khẩu vì đăng nhập chỉ xảy ra trong `setup`. (Lưu ý: tham số dòng lệnh `--trace on` sẽ ghi đè cấu hình — đừng dùng nó trên CI.)

#### Ví dụ 2 — đăng nhập bằng API thay vì UI (Book API)

```ts
// tests/book-auth.setup.ts
import { test as setup, expect } from '@playwright/test';
import fs from 'node:fs';

setup('lấy token Book API / get Book token', async ({ request }) => {
  const res = await request.post('https://book.anhtester.com/api/login', {
    data: { email: process.env.BOOK_USER, password: process.env.BOOK_PASSWORD },
  });
  expect(res.status()).toBe(200);
  const body = await res.json();
  fs.mkdirSync('.auth', { recursive: true });
  fs.writeFileSync('.auth/book-token.json', JSON.stringify(body)); // .auth/ đã gitignore, KHÔNG log
});
```
Đăng nhập API có ít "bề mặt" hơn UI (không DOM snapshot), nhưng network trace **vẫn** chứa body ⇒ vẫn phải tắt trace ở setup. (Kiểm tra cấu trúc response thật trước khi lấy trường token.)

#### Ví dụ 3 — giảm rủi ro artifact trên CI

```yaml
- name: Upload report
  uses: actions/upload-artifact@v4
  if: ${{ !cancelled() }}
  with:
    name: playwright-report-${{ github.run_id }}
    path: playwright-report/
    retention-days: 3          # 1 ngắn hạn
# 2 KHÔNG upload thư mục .auth/ hay test-results/ chứa trace thô nếu không cần
# 3 KHÔNG deploy report lên GitHub Pages public cho suite dùng tài khoản thật
```

| Biện pháp / Mitigation | Tác dụng |
|---|---|
| `trace: 'on-first-retry'` hoặc `'retain-on-failure'` thay vì `'on'` | Ít trace hơn |
| Tắt trace/video ở project `setup` | Không ghi lúc gõ mật khẩu |
| `storageState` + `.auth/` trong `.gitignore`, không upload | Không lộ cookie |
| `retention-days` ngắn, repo private | Thu hẹp ai/bao lâu thấy được |
| Tài khoản test riêng, quyền thấp, môi trường test | Lộ cũng ít thiệt hại |
| Không `console.log`/`testInfo.attach` dữ liệu nhạy cảm | Không vào report |
| `mask` trong `toHaveScreenshot`/`page.screenshot` cho vùng nhạy cảm | Che vùng trên ảnh |

**Nếu đã lộ / If leaked — làm theo thứ tự:**
1. **Đổi mật khẩu / thu hồi token (rotate)** ngay — bước quan trọng nhất; xoá file không thu hồi được bản ai đó đã tải.
2. Cập nhật secret mới trên GitHub (và `.env` của đồng đội).
3. Xoá artifact/run cũ chứa dữ liệu (Actions → run → Artifacts → xoá; hoặc xoá cả run).
4. Nếu đã commit vào git: xoá khỏi lịch sử (vd. `git filter-repo`) — nhưng vẫn coi như **đã lộ** vì có thể đã bị clone.
5. Kiểm tra lịch sử truy cập tài khoản; rút kinh nghiệm (áp dụng bảng trên).

### 4.3 Ứng dụng thực tế / Real-world usage

❌ **Bad:** `use: { trace: 'on' }` cho mọi project + đăng nhập UI trong `beforeEach` của mọi test + report deploy lên Pages của repo public → **mỗi** test có 1 trace chứa mật khẩu, công khai.

✅ **Good:** đăng nhập 1 lần trong `setup` (trace off) → lưu `storageState` → test dùng lại phiên; `trace: 'on-first-retry'`; artifact 3–7 ngày; repo private.

### 4.4 Best Practices
- Tự kiểm chứng: mở 1 trace (`npx playwright show-trace`) và tìm xem mật khẩu có xuất hiện ở tab Actions / Network không. **Kiểm tra**, đừng đoán.
- Senior: coi mọi artifact là **dữ liệu nhạy cảm**; có quy trình rotate định kỳ; bật *Secret scanning / Push protection* cho repo.

---

## 5. Nhìn lại project như một framework và so với framework mẫu / Your project as a framework

### 5.1 Kiến thức nền tảng / Foundations

**Framework kiểm thử / Test framework** = Playwright (thư viện) **+** cấu trúc thư mục **+** quy ước **+** công cụ chạy/báo cáo. Playwright là "gạch"; framework là "ngôi nhà có bản vẽ".
*A framework is the library plus structure, conventions and tooling.*

| Thư viện / Library | Framework |
|---|---|
| Cung cấp hàm (`locator.click`) | Quy định **đặt code ở đâu**, **đặt tên** thế nào |
| Em gọi nó | Nó "dẫn dắt" em theo quy ước |
| `@playwright/test` | Repo của team với pages/fixtures/data/CI |

Vì sao cần: 500 test viết theo 5 kiểu khác nhau → không ai bảo trì nổi. Framework giúp **nhất quán, tái sử dụng, dễ onboard**.

### 5.2 Cú pháp và cách sử dụng — cấu trúc mẫu / Reference structure

```text
playwright-framework/
├── .github/workflows/playwright.yml   # CI
├── .claude/skills/…                   # (tuỳ chọn) skills cho Claude Code
├── config/
│   └── environments.ts                # URL theo môi trường dev/staging
├── pages/                             # Page Objects: 1 class / 1 trang
│   ├── LoginPage.ts
│   ├── CustomersPage.ts
│   └── NewCustomerPage.ts
├── components/                        # Thành phần dùng lại nhiều trang
│   ├── SideMenu.ts
│   └── BootstrapSelect.ts
├── fixtures/
│   └── index.ts                       # test.extend: inject page objects, apiClient
├── api/
│   └── BookApiClient.ts               # gọi REST (tạo/xoá dữ liệu nhanh)
├── data/
│   ├── customers.json                 # dữ liệu tĩnh
│   └── factories.ts                   # tạo dữ liệu duy nhất (faker/Date.now)
├── utils/
│   └── env.ts                         # đọc & kiểm tra process.env
├── tests/
│   ├── auth.setup.ts
│   ├── crm/customers.spec.ts
│   └── book/books-api.spec.ts
├── .env.example                       # danh sách biến, KHÔNG có giá trị thật
├── .gitignore
├── CLAUDE.md                          # hướng dẫn cho AI agent
├── README.md                          # hướng dẫn cho con người
├── package.json
├── playwright.config.ts
└── tsconfig.json
```

| Thư mục | Chứa gì | **Không** chứa gì |
|---|---|---|
| `pages/` | Locator + hành động của 1 trang | Assertion nghiệp vụ, dữ liệu test |
| `components/` | Phần UI lặp lại (menu, dropdown bootstrap-select, modal) | Logic riêng 1 trang |
| `fixtures/` | `test.extend` để tiêm page object, client, dữ liệu, dọn dẹp | Test case |
| `api/` | Client REST có kiểu | Locator UI |
| `data/` | JSON/CSV tĩnh, factory sinh dữ liệu | Credential |
| `utils/` | Hàm thuần, đọc env, format ngày | Thứ phụ thuộc `page` |
| `tests/` | Kịch bản + `expect` | Selector thô lặp lại |
| `config/` | Cấu hình môi trường | Secret |

#### Ví dụ 1 — component dùng lại / reusable component

```ts
// components/BootstrapSelect.ts — dropdown bootstrap-select của CRM
import type { Page } from '@playwright/test';

export class BootstrapSelect {
  constructor(private readonly page: Page, private readonly dataId: string) {}

  async choose(optionText: string) {
    await this.page.locator(`button[data-id="${this.dataId}"]`).click();
    await this.page.getByRole('option', { name: optionText, exact: true }).click();
  }
}
```
Dùng: `await new BootstrapSelect(page, 'country').choose('Vietnam');` → nút dropdown hiển thị "Vietnam". Bootstrap-select là dropdown **tuỳ biến** (không phải `<select>` gốc), nên phải bấm nút `button[data-id="country"]` rồi chọn option; hãy kiểm tra DOM thực tế (nếu option không có role `option`, dùng `getByText` trong menu đang mở).

#### Ví dụ 2 — fixture tiêm page object / fixtures

```ts
// fixtures/index.ts
import { test as base, expect } from '@playwright/test';
import { CustomersPage } from '../pages/CustomersPage';
import { NewCustomerPage } from '../pages/NewCustomerPage';

type Pages = { customersPage: CustomersPage; newCustomerPage: NewCustomerPage };

export const test = base.extend<Pages>({
  customersPage: async ({ page }, use) => { await use(new CustomersPage(page)); },
  newCustomerPage: async ({ page }, use) => { await use(new NewCustomerPage(page)); },
});
export { expect };
```

#### Ví dụ 3 — test dùng toàn bộ framework, tự dọn dữ liệu

```ts
// data/factories.ts
export const uniqueCompany = () => `AT Company ${Date.now()}`;
```

```ts
// tests/crm/customers.spec.ts
import { test, expect } from '../../fixtures';
import { uniqueCompany } from '../../data/factories';

test('tạo khách hàng mới / create customer', { tag: ['@smoke', '@crm'] }, async ({ customersPage, newCustomerPage }) => {
  const company = uniqueCompany();                 // vd. "AT Company 1764184498000"
  await newCustomerPage.goto();                    // /admin/clients/client
  await newCustomerPage.create({ company, city: 'Ha Noi' });

  await customersPage.goto();
  await customersPage.search(company);             // ô "Search..." của table#clients
  await expect(customersPage.rowByCompany(company)).toBeVisible();

  await customersPage.deleteByCompany(company);    // dọn dẹp / cleanup on shared demo
});
```
**Kết quả:** `✓ [chromium] › crm/customers.spec.ts › tạo khách hàng mới / create customer @smoke @crm (8.1s)`.

### 5.3 So sánh với framework mẫu / Compare with the reference

Tự chấm project của em (mỗi dòng 1 điểm, 9 điểm là đạt):

| Tiêu chí / Criterion | Project "bài tập" thường thấy | Framework mẫu |
|---|---|---|
| Locator | CSS/XPath rải trong test | `getByRole/getByLabel` trong `pages/` |
| Đăng nhập | UI login mỗi test | `setup` project + `storageState` |
| Dữ liệu | Hardcode `"Company A"` | Factory duy nhất + cleanup |
| Credential | Trong code | `process.env` + secrets |
| Chờ | `waitForTimeout(3000)` | Web-first assertion |
| Kiểu | `any` khắp nơi | `strict: true`, `tsc --noEmit` xanh |
| Tag | Không | `@smoke`, `@regression` |
| CI | Không | Workflow + artifact |
| Tài liệu | Không | `README.md` + `CLAUDE.md` |

### 5.4 Best Practices
- ❌ Page Object chứa assertion nghiệp vụ `expect(...).toHaveText('Saved')` → ✅ trả về locator/giá trị, để test assert (assert "trang đã sẵn sàng" trong `goto()` thì chấp nhận được).
- ❌ "God page" 1000 dòng → ✅ tách component.
- Senior: **đừng over-engineer** — 20 test không cần 12 lớp abstraction. Chỉ thêm lớp khi có lặp lại thật.

---

## 6. Dùng Claude Code và bộ kit claude-testing-skills để duyệt framework / Reviewing the framework with Claude Code

### 6.1 Kiến thức nền tảng / Foundations

- **Claude Code**: công cụ AI dạng *agent* của Anthropic chạy trong terminal; đọc repo, chạy lệnh, sửa file theo yêu cầu (có xin phép). *An agentic coding tool that runs in your terminal.*
- **`CLAUDE.md`**: file Markdown ở gốc repo; Claude Code tự đọc khi bắt đầu phiên → giống "sổ tay nội quy" cho AI (lệnh build, quy ước, điều cấm). Lệnh `/init` trong Claude Code có thể sinh bản nháp. *Project memory file read automatically.*
- **Skill (Agent Skill)**: một thư mục chứa `SKILL.md` (có YAML frontmatter `name`, `description`) + tài liệu/script đi kèm, đặt trong `.claude/skills/<tên>/`. Claude **tự nạp** skill khi yêu cầu khớp với `description`. *Reusable, auto-activated instructions.*

> ⚠️ **Về "claude-testing-skills" — thành thật / honesty note:** Thầy đã tìm kiếm nhanh trên web nhưng **không xác minh được** một repo/kit chính thức tên chính xác `claude-testing-skills` (chỉ thấy các kit tương tự: skills Playwright của cộng đồng, bộ skills mẫu của Anthropic có skill `webapp-testing`, bộ skills browser-test cho Playwright MCP…). Vì vậy, bài này dạy **quy trình chung** áp dụng cho **bất kỳ** bộ kit skills kiểm thử nào. Khi em có bộ kit cụ thể (vd. do giảng viên cung cấp), hãy đọc README của nó để biết tên skill và cách cài; thông thường chỉ là **copy các thư mục skill vào `.claude/skills/`** rồi mở lại Claude Code. Luôn đọc nội dung skill trước khi dùng — skill có thể chứa script sẽ được chạy.
> *I could not verify a kit named exactly "claude-testing-skills"; the workflow below works for any testing skills kit.*

| AI Chat (copy–paste) | AI Agent (Claude Code) |
|---|---|
| Chỉ thấy đoạn code em dán | Thấy cả repo, chạy được `tsc`, `playwright test` |
| Không biết quy ước team | Đọc `CLAUDE.md` + skills |
| Em tự chạy kiểm tra | Agent tự chạy, nhưng **em vẫn phải duyệt** |

### 6.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 — một skill review tối giản / a minimal review skill

```markdown
<!-- .claude/skills/playwright-review/SKILL.md -->
---
name: playwright-review
description: Review Playwright TypeScript tests and page objects in this repo against team conventions. Use when asked to review, audit or refactor tests.
---

# Playwright review checklist
1. Locators: prefer getByRole/getByLabel/getByText; flag raw CSS/XPath in tests/.
2. Waiting: flag waitForTimeout and manual sleeps; suggest web-first assertions.
3. Secrets: credentials only via process.env (utils/env.ts); flag console.log of secrets.
4. Data: test data must be unique (Date.now()/faker) and cleaned up.
5. Structure: selectors live in pages/ or components/, assertions in tests/.
6. Output: a table (file:line, severity, problem, suggested fix). Do NOT edit files unless asked.
```

| Phần | Ý nghĩa |
|---|---|
| `name` | Tên skill (chữ thường, gạch nối) |
| `description` | **Quan trọng nhất**: Claude dựa vào đây để quyết định khi nào dùng skill |
| Nội dung | Checklist cụ thể, có định dạng output → kết quả nhất quán |
| "Do NOT edit" | Tách bước **review** khỏi bước **sửa** để em kiểm soát |

**Kết quả mong đợi:** khi em gõ "review thư mục tests/crm", Claude nạp skill và trả về bảng phát hiện.

#### Ví dụ 2 — prompt review tốt / a good review prompt

```text
Đọc CLAUDE.md. Review pages/ và tests/crm/ theo skill playwright-review.
Chỉ báo cáo, không sửa file. Với mỗi vấn đề ghi: file:dòng, mức độ (high/medium/low),
lý do, gợi ý sửa. Cuối cùng chạy `npx tsc --noEmit` và báo kết quả.
```

**Kết quả mẫu (rút gọn):**

| File:dòng | Mức | Vấn đề | Gợi ý |
|---|---|---|---|
| tests/crm/customers.spec.ts:14 | high | `waitForTimeout(3000)` | `await expect(row).toBeVisible()` |
| pages/LoginPage.ts:9 | medium | `locator('#email')` | `getByLabel('Email Address')` |
| tests/crm/customers.spec.ts:8 | medium | Tên công ty cố định "ABC" | `uniqueCompany()` + cleanup |

#### Ví dụ 3 — vòng lặp review → sửa → kiểm chứng / review–fix–verify loop

```text
1. "Review ..." (chỉ báo cáo)               → em đọc, chọn mục đồng ý
2. "Sửa mục 1 và 2, không đổi hành vi test" → agent sửa
3. Em xem diff:  git diff
4. Kiểm chứng:  npx tsc --noEmit
                npx playwright test --grep @smoke
                npx playwright test --repeat-each=3 tests/crm/customers.spec.ts
5. Commit nhỏ, mô tả rõ; mở PR → CI chạy lại toàn bộ
```

**Kết quả:** mỗi thay đổi của AI đều có bằng chứng (diff + kết quả chạy) trước khi merge.

### 6.3 Ứng dụng thực tế / Real-world usage — kiểm chứng gợi ý AI

AI có thể **tự tin nhưng sai**: bịa API không tồn tại, đề xuất selector chưa từng thấy DOM, xoá assertion để test "xanh".

❌ **Bad (AI đề xuất, em chấp nhận ngay):**
```ts
await page.waitForTimeout(2000);                  // "cho chắc"
await page.locator('div > div:nth-child(3) > a').click();
// assertion bị xoá vì "test fail" → test xanh nhưng vô nghĩa
```

✅ **Good (sau khi em duyệt):**
```ts
await page.getByRole('link', { name: 'New Customer' }).click();
await expect(page).toHaveURL(/\/admin\/clients\/client/);
```

Checklist duyệt gợi ý AI / Verifying AI suggestions:
1. API có thật trong docs Playwright không?
2. Selector có khớp DOM thật (xem bằng `npx playwright codegen` / UI Mode)?
3. Test có **fail khi đáng fail** không? (tạm sửa giá trị mong đợi sai → phải đỏ)
4. Có xoá/giảm assertion, tăng timeout bừa không?
5. `tsc --noEmit` + chạy lặp `--repeat-each` xanh?
6. Có đưa secret vào code/log không?

### 6.4 Best Practices
- Không dán secret/`.env` vào prompt; cấu hình quyền của Claude Code để không đọc `.env` (vd. luật *deny* trong `.claude/settings.json` — xem tài liệu hiện hành).
- Tuân thủ chính sách công ty về dùng AI với mã nguồn.
- Commit `CLAUDE.md` và `.claude/skills/` để cả team (và AI) dùng chung quy ước.
- Senior: AI là **người review thứ hai**, không thay người chịu trách nhiệm.

---

## 7. Hoàn thiện: CLAUDE.md, README, kiểm kiểu TypeScript và test @smoke / Finishing touches

### 7.1 Kiến thức nền tảng / Foundations

| File/Công cụ | Cho ai | Trả lời câu hỏi |
|---|---|---|
| `README.md` | Con người (đồng đội mới, reviewer) | "Dự án là gì, cài & chạy thế nào?" |
| `CLAUDE.md` | AI agent | "Quy ước gì, lệnh nào, điều gì cấm?" |
| `tsc --noEmit` | Máy | "Code có sai kiểu không?" (Playwright **không** kiểm kiểu khi chạy test — nó chỉ chuyển TS → JS) |
| `@smoke` | CI/dev | "Chức năng sống còn có chạy không?" trong 1–2 phút |

**Smoke test** (thử khói): như bật máy lên xem **có bốc khói không** — kiểm tra nhanh các luồng quan trọng nhất. *A small, fast set of critical-path tests.* Khác **regression** (hồi quy) = chạy toàn bộ để chắc không có gì hỏng lại.

### 7.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 — `tsconfig.json` + scripts / type checking

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["**/*.ts"],
  "exclude": ["node_modules", "playwright-report", "test-results"]
}
```

```jsonc
// package.json (phần scripts)
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "test": "playwright test",
    "test:smoke": "playwright test --grep @smoke",
    "test:ui": "playwright test --ui",
    "report": "playwright show-report",
    "ci": "npm run typecheck && npm run test"
  }
}
```

Lỗi mẫu `tsc` phát hiện:
```ts
const company: string = process.env.COMPANY;   // ❌
```
**Kết quả:** `error TS2322: Type 'string | undefined' is not assignable to type 'string'.` → sửa bằng `env.crmUser()` hoặc `?? 'mặc định'`. Với `strict`, TypeScript bắt chính loại lỗi "quên cấu hình biến" trước khi chạy.

#### Ví dụ 2 — gắn tag và lọc / tagging & filtering

```ts
test('đăng nhập thành công / login works', { tag: '@smoke' }, async ({ page }) => { /* ... */ });

test.describe('Customers', { tag: '@regression' }, () => {
  test('lọc theo tên / search by name', { tag: '@smoke' }, async ({ page }) => { /* ... */ });
});
```

| Lệnh | Chạy gì |
|---|---|
| `npx playwright test --grep @smoke` | Test có tag `@smoke` |
| `npx playwright test --grep-invert @slow` | Bỏ test `@slow` |
| `npx playwright test --grep "@smoke\|@crm"` | `@smoke` **hoặc** `@crm` (regex) |
| `npx playwright test --list --grep @smoke` | Chỉ **liệt kê**, không chạy — kiểm tra tag đúng chưa |

**Kết quả `--list`:** danh sách test + dòng `Total: 5 tests in 3 files`.

#### Ví dụ 3 — `CLAUDE.md` mẫu / sample CLAUDE.md

```markdown
# CLAUDE.md — Playwright framework (CRM + Book)

## Project
E2E + API tests for https://crm.anhtester.com (Perfex CRM) and https://book.anhtester.com (REST API).
Stack: @playwright/test, TypeScript (strict), Node LTS.

## Commands
- Install: `npm ci && npx playwright install --with-deps chromium`
- Type check (must pass before commit): `npm run typecheck`
- Smoke: `npm run test:smoke`
- Full: `npm test`
- One file: `npx playwright test tests/crm/customers.spec.ts`
- Report: `npm run report`

## Structure
pages/ (page objects) · components/ (shared UI) · fixtures/ (test.extend) · api/ (REST clients)
data/ (static data + factories) · utils/ (env, helpers) · tests/ (specs only) · config/

## Conventions
- Locators: getByRole > getByLabel > getByText > getByTestId > CSS. Never positional XPath.
- Web-first assertions (`await expect(locator).toBeVisible()`); never `waitForTimeout`.
- Selectors live in pages/ or components/; business assertions live in tests/.
- Test data unique (`Date.now()`/faker) and cleaned up — the demo sites are shared.
- Tag every test: `@smoke` (critical path, < 2 min total) or `@regression`.
- Inside tests/, import `test`/`expect` from `fixtures/`, not directly from @playwright/test.

## Secrets — IMPORTANT
- Credentials ONLY via `process.env.CRM_USER`, `process.env.CRM_PASSWORD` (see utils/env.ts, .env.example).
- Never read, print, or commit `.env` or `.auth/`. Never log credentials or tokens.
- Login happens only in `tests/auth.setup.ts` (trace/video off there).

## When changing code
- Do not delete or weaken assertions to make a test pass; report the failure instead.
- Run `npm run typecheck` and the affected tests; show results.
- Keep changes small; explain why.
```

| Mục | Vì sao cần |
|---|---|
| Commands | AI (và người) biết chính xác lệnh kiểm chứng |
| Structure | Đặt code mới đúng chỗ |
| Conventions | Code AI sinh ra giống code team |
| Secrets | Hàng rào an toàn rõ ràng |
| When changing code | Chặn hành vi "làm xanh test bằng mọi giá" |

Giữ `CLAUDE.md` **ngắn, cụ thể, đúng sự thật** — nó được nạp vào mọi phiên; dài dòng làm loãng chỉ dẫn.

#### `README.md` mẫu / sample README (cho con người)

````markdown
# CRM & Book Playwright Tests

![Playwright Tests](https://github.com/<org>/<repo>/actions/workflows/playwright.yml/badge.svg)

E2E (UI) tests for the Perfex CRM demo and API tests for Book Management, written with Playwright + TypeScript.

## Yêu cầu / Requirements
- Node.js LTS, Git

## Cài đặt / Setup
```bash
npm ci
npx playwright install --with-deps chromium
cp .env.example .env    # rồi điền CRM_USER, CRM_PASSWORD của tài khoản test
```

## Chạy test / Running tests
| Lệnh | Mô tả |
|---|---|
| `npm run typecheck` | Kiểm kiểu TypeScript |
| `npm run test:smoke` | Smoke (~1–2 phút) |
| `npm test` | Toàn bộ |
| `npm run test:ui` | UI Mode để debug |
| `npm run report` | Mở HTML report |

## Cấu trúc / Structure
pages/ · components/ · fixtures/ · api/ · data/ · utils/ · tests/ · config/

## CI
GitHub Actions (`.github/workflows/playwright.yml`): push/PR to `main` (smoke), nightly 02:17 VN (full), manual run.
Secrets: `CRM_USER`, `CRM_PASSWORD` (environment `staging`); variable: `CRM_URL`.
Report: Actions → run → Artifacts → `playwright-report-<id>` → giải nén → `npx playwright show-report <folder>`.

## Đóng góp / Contributing
Tag mỗi test `@smoke` hoặc `@regression`; dữ liệu duy nhất + cleanup; không commit `.env`, `.auth/`.
````

(Trên Windows PowerShell thay `cp` bằng `Copy-Item .env.example .env`.)

### 7.3 Ứng dụng thực tế / Real-world usage

Bộ smoke CRM + Book hợp lý (≈5 test, < 2 phút): đăng nhập (setup), mở Dashboard, mở Customers, tạo + xoá 1 customer, Book `GET /api/book` trả danh sách.

```ts
// tests/book/books-api.spec.ts
import { test, expect } from '@playwright/test';

test('Book API trả danh sách / returns list', { tag: '@smoke' }, async ({ request }) => {
  const res = await request.get('https://book.anhtester.com/api/book', { params: { limit: 5, page: 1 } });
  expect(res.ok()).toBeTruthy();
  const body = await res.json();
  expect(Array.isArray(body.list)).toBe(true);
});
```

❌ **Bad:** gắn `@smoke` cho 40/50 test → "smoke" chạy 15 phút, mất ý nghĩa.
✅ **Good:** smoke chỉ luồng sống còn; mọi thứ khác `@regression`, chạy nightly.

### 7.4 Best Practices
- Bước `tsc --noEmit` đặt **trước** `playwright test` cả local (`npm run ci`) lẫn CI.
- README có **badge** trạng thái CI → ai cũng thấy `main` xanh/đỏ.
- Cập nhật `CLAUDE.md`/README **trong cùng PR** với thay đổi cấu trúc — tài liệu sai còn tệ hơn không có.

---

## 8. Chạy toàn bộ trên máy và trên CI, đọc kết quả / Run everything locally and on CI, read the results

### 8.1 Kiến thức nền tảng / Foundations

"Chạy được trên máy em" chưa đủ: CI là **máy sạch** (không có `.env`, không có phiên đăng nhập sẵn, Linux thay vì Windows, ít CPU hơn). Quy trình chuẩn: **local xanh → push → CI xanh**. Nếu local xanh mà CI đỏ, khác biệt môi trường là nghi phạm số 1.
*Local green is necessary but not sufficient; CI is a clean, different machine.*

| Kết quả / Status | Nghĩa |
|---|---|
| `passed` | Qua |
| `failed` | Fail ở mọi lần thử |
| `flaky` | Fail rồi **pass khi retry** → test không ổn định, cần sửa |
| `skipped` | Bị bỏ qua (`test.skip`, thiếu secret…) |
| `did not run` | Không chạy (vd. setup fail, dừng sớm do `maxFailures`) |

### 8.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 — chạy toàn bộ trên máy / local full run (PowerShell)

```powershell
npm ci
npx playwright install chromium
npm run typecheck
npx playwright test --project=chromium
npx playwright show-report
```
**Kết quả mong đợi (minh hoạ):**
```text
Running 12 tests using 4 workers
  ✓  1 [setup] › tests/auth.setup.ts:4:6 › authenticate (5.2s)
  ✓  2 [chromium] › tests/crm/customers.spec.ts:6:5 › tạo khách hàng mới / create customer @smoke @crm (8.1s)
  ...
  12 passed (41.3s)

To open last HTML report run:
  npx playwright show-report
```

#### Ví dụ 2 — giả lập CI trên máy / simulate CI locally

```powershell
$env:CI = 'true'
npx playwright test
Remove-Item Env:CI
```
`CI=true` → config bật `retries: 2`, `workers: 1`, `forbidOnly`, reporter CI. Nếu còn `test.only` → lỗi dạng `Error: focused item found in the --forbid-only mode`.

#### Ví dụ 3 — đọc kết quả trên CI / reading CI results

1. **PR → phần Checks** cuối PR: dấu ✅/❌ cạnh `E2E (Chromium)` → *Details*.
2. **Annotations:** nhờ reporter `github`, lỗi hiện trong trang *Summary* của run và trên dòng code ở tab *Files changed*.
3. **Log step "Run Playwright tests":** dòng tổng kết, vd.
   ```text
     1 failed
       [chromium] › tests/crm/customers.spec.ts:6:5 › tạo khách hàng mới / create customer @smoke
     1 flaky
       [chromium] › tests/crm/dashboard.spec.ts:4:5 › mở dashboard
     10 passed (2.1m)
   ```
4. **Artifacts** (cuối trang Summary) → tải `playwright-report-<run_id>.zip` → giải nén:
   ```powershell
   Expand-Archive .\playwright-report-123456789.zip -DestinationPath .\ci-report
   npx playwright show-report .\ci-report
   ```
5. Trong report: lọc *Failed*/*Flaky* → mở test → xem lỗi, screenshot, video, **Trace**. Có thể mở trace riêng bằng `npx playwright show-trace <trace.zip>` hoặc trang trace.playwright.dev (xử lý file ngay trong trình duyệt; vẫn nhớ trace có thể chứa dữ liệu nhạy cảm).

**Đọc lỗi theo thứ tự / Reading order:** dòng lỗi (`Expected` vs `Received`) → `Call log` (Playwright đã chờ gì) → screenshot lúc fail → trace (action trước đó, network, console).

### 8.3 Ứng dụng thực tế / Real-world usage — local xanh, CI đỏ

| Triệu chứng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| `Missing env var CRM_PASSWORD` | Chưa tạo secret / sai tên / fork PR / quên `environment:` | Tạo secret, kiểm tra tên, phạm vi |
| `Executable doesn't exist ... chromium` | Thiếu bước `playwright install` | Thêm `npx playwright install --with-deps chromium` |
| Timeout ở bước login | Site chậm từ runner, mật khẩu sai | Xem screenshot/trace của test fail; kiểm tra secret |
| Khác ảnh screenshot | Font/OS khác Windows vs Linux | Tạo snapshot trên Linux (Docker image Playwright) |
| Test xung đột dữ liệu | Song song cùng tên dữ liệu | Dữ liệu duy nhất, cleanup |
| `npm ci` lỗi lock | Không commit `package-lock.json` / lock lệch | Commit lock đúng |

❌ **Bad:** CI đỏ → bấm *Re-run* liên tục tới khi xanh, không đọc report.
✅ **Good:** tải report → đọc lỗi → tái hiện local (`$env:CI='true'`, `--repeat-each=5`) → sửa nguyên nhân → push.

### 8.4 Best Practices
- Theo dõi test **flaky**: xanh-nhờ-retry vẫn là nợ kỹ thuật.
- Ghi trong PR: link run, số passed/failed/flaky.
- Senior: suite > 10 phút → sharding + `merge-reports`; giữ smoke < 2 phút; theo dõi xu hướng thời gian chạy.

---

## 9. Tổng kết / Summary

| Chủ đề | Điều phải nhớ |
|---|---|
| Workflow | `.github/workflows/*.yml`: checkout → setup-node → `npm ci` → `tsc --noEmit` → install browsers → test → upload report `if: !cancelled()` |
| Triggers | `push`, `pull_request` (không dùng `_target` cho test), `schedule` (**UTC**, default branch), `workflow_dispatch` |
| Secrets | `secrets.*` cho bí mật, `vars.*` cho cấu hình; environment; fork PR không có secrets; `permissions: contents: read` |
| Leak | Log được che, **artifact thì không**; trace ghi giá trị `fill` + network; tắt trace ở setup; retention ngắn; lộ ⇒ **rotate** |
| Framework | pages / components / fixtures / api / data / utils / tests / config |
| AI | `CLAUDE.md` + skills; review → sửa → **tự kiểm chứng** |
| Hoàn thiện | README, CLAUDE.md, `npm run typecheck`, `@smoke` |
| Kết quả | local xanh → CI xanh; đọc annotation, log, artifact, trace |

---

👉 **Tiếp theo / Next:** [Bài tập thực hành / Practice](./bai-tap.md) · [Câu hỏi phỏng vấn / Interview questions](./phong-van.md)
