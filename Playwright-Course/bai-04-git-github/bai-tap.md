# 5. Thực hành / Practice — Bài 4: Git và GitHub

> Làm bài trước, xem đáp án sau. Mọi lệnh chạy trên PowerShell. Đặt repo luyện tập ở `C:\code\...`
> (không đặt trong OneDrive). Do the exercises first, then compare with the solutions.
>
> ⚠️ Không bao giờ đưa mật khẩu/token thật vào lệnh, file commit hay ảnh chụp màn hình.
> Tài khoản CRM chỉ nằm trong `.env` (đã bị ignore) và GitHub Secrets.

## Mục lục / Table of contents

- [Bài 1 — Junior: Khởi tạo repo Playwright an toàn](#bài-1--junior-khởi-tạo-repo-playwright-an-toàn--safe-repo-init)
- [Bài 2 — Junior+: Commit nhỏ, đúng chuẩn](#bài-2--junior-commit-nhỏ-đúng-chuẩn--atomic-conventional-commits)
- [Bài 3 — Middle: Đưa lên GitHub và đồng bộ 2 máy](#bài-3--middle-đưa-lên-github-và-đồng-bộ-2-máy--push-clone-sync)
- [Bài 4 — Middle+: Branch + Pull Request + CI](#bài-4--middle-branch--pull-request--ci)
- [Bài 5 — Senior: Conflict trong Page Object + bảo vệ main](#bài-5--senior-conflict-trong-page-object--bảo-vệ-main)
- [Đáp án / Solutions](#đáp-án--solutions)

---

## Bài 1 — Junior: Khởi tạo repo Playwright an toàn / Safe repo init

**Đề bài / Task**

1. Cấu hình Git global: tên, email (noreply), branch mặc định `main`, editor VS Code.
2. Tạo thư mục `C:\code\pw-git-lab` với các file: `package.json` (rỗng `{}`), `pages\LoginPage.ts`,
   `tests\login.spec.ts`, `.env` (chứa `CRM_USER=` và `CRM_PASSWORD=` — để trống hoặc giá trị giả),
   `.env.example`, và thư mục giả lập output: `test-results\trace.zip`, `playwright-report\index.html`,
   `playwright\.auth\admin.json`, `node_modules\x.js`, `allure-results\a.json`.
3. Viết `.gitignore` **trước** commit đầu tiên, chứng minh bằng lệnh rằng các file nhạy cảm/sinh tự động bị ignore.
4. Tạo commit đầu tiên.

**Gợi ý / Hint**: `git init`, `New-Item -Force`, `git check-ignore -v`, `git status --short`, `!` để tạo ngoại lệ.

**Tiêu chí đạt / Acceptance criteria**

- `git config --global --list` có đủ 4 cấu hình.
- `git status --short` trước khi add **chỉ** thấy: `.env.example`, `.gitignore`, `package.json`, `pages/`, `tests/`.
- `git check-ignore -v` in ra đúng dòng quy tắc cho `.env`, `node_modules`, `test-results`, `playwright-report`, `playwright/.auth`, `allure-results`.
- `git log --oneline` có đúng 1 commit với message dạng `chore: ...`.

---

## Bài 2 — Junior+: Commit nhỏ, đúng chuẩn / Atomic, conventional commits

**Đề bài / Task** (tiếp tục repo bài 1)

Trong một lần làm việc em đã:

- (a) thêm `pages\CustomersPage.ts` (Page Object cho https://crm.anhtester.com/admin/clients),
- (b) thêm `tests\customers.spec.ts` dùng Page Object đó,
- (c) sửa `pages\LoginPage.ts`: đổi `page.locator('button')` thành `getByRole('button', { name: 'Login' })`,
- (d) thêm tạm `console.log('DEBUG')` vào `tests\login.spec.ts` để debug.

Hãy tạo **đúng 3 commit** theo Conventional Commits cho (a), (b), (c); **huỷ** thay đổi (d); và tìm lại
bằng Git commit nào đã xoá chuỗi `locator('button')`.

**Gợi ý / Hint**: `git status -s`, `git diff`, `git add <file>`, `git diff --staged`, `git restore`, `git log -S`.

**Tiêu chí đạt / Acceptance criteria**

- `git log --oneline -3` hiện 3 commit với type đúng: `feat(pom)`, `test(customers)`, `refactor(login)` (hoặc `fix(login)`).
- `git status` báo `working tree clean`, không còn `console.log('DEBUG')`.
- Lệnh `git log -S` trả về commit (c).

---

## Bài 3 — Middle: Đưa lên GitHub và đồng bộ 2 máy / Push, clone, sync

**Đề bài / Task**

1. Tạo repo **Private** rỗng `pw-git-lab` trên GitHub, push repo bài 2 lên bằng **HTTPS + Git Credential
   Manager** (hoặc SSH). Chứng minh URL remote **không** chứa token.
2. Giả lập "máy thứ hai": clone vào `C:\code\pw-git-lab-2`, tạo `.env` từ `.env.example`.
3. Ở máy 2: thêm test vào `tests\login.spec.ts`, commit, push.
4. Ở máy 1 (chưa pull): sửa file **khác** (`README.md`), commit, push → quan sát bị từ chối → xử lý đúng cách
   (không dùng `--force`).

**Gợi ý / Hint**: `git remote add`, `git push -u`, `git remote -v`, `git clone`, `git fetch`, `git log main..origin/main`, `git pull`.

**Tiêu chí đạt / Acceptance criteria**

- `git remote -v` dạng `https://github.com/<user>/pw-git-lab.git` hoặc `git@github.com:<user>/pw-git-lab.git`.
- Thấy thông báo `! [rejected] ... (fetch first)` ở bước 4, sau đó push thành công **không** dùng force.
- Trên GitHub, lịch sử `main` có cả commit của "máy 1" và "máy 2"; `.env` không có trên GitHub.

---

## Bài 4 — Middle+: Branch + Pull Request + CI

**Đề bài / Task**

1. Thêm workflow `.github/workflows/playwright.yml` chạy Playwright khi có PR vào `main`, đọc
   `CRM_USER`/`CRM_PASSWORD` từ GitHub Secrets, upload `playwright-report` làm artifact.
2. Tạo branch `test/customers-create`, viết test tạo khách hàng với tên **duy nhất**
   (`pw-course-<timestamp>`), kiểm tra tìm thấy trong bảng, rồi **dọn dữ liệu**.
3. Push branch, mở PR (qua web hoặc `gh pr create`), xem CI chạy, merge bằng **Squash and merge**, xoá branch,
   đồng bộ lại máy.

**Gợi ý / Hint**: `git switch -c`, `git push -u origin <branch>`, `gh pr create`, `gh pr checks --watch`, `gh pr merge --squash --delete-branch`.

**Tiêu chí đạt / Acceptance criteria**

- PR hiển thị check "Playwright Tests" xanh; report có trong mục Artifacts của run.
- Test không chứa tài khoản thật, không `waitForTimeout`, có assertion web-first.
- Sau merge: `git branch` ở máy không còn `test/customers-create`; `main` local = `origin/main`.

---

## Bài 5 — Senior: Conflict trong Page Object + bảo vệ main

**Đề bài / Task**

1. Tự tạo conflict thật trong `pages\CustomersPage.ts`:
   - Branch `feat/customers-filter`: thêm method `search(text)` và đổi locator ô Company thành `page.locator('#company')`.
   - Branch `refactor/customers-wait`: đổi method `create()` để chờ trang chi tiết sau khi Save, và đổi locator ô Company thành `page.getByLabel('Company')`… (giả sử label đã liên kết).
   - Merge `refactor/customers-wait` vào `main` trước; sau đó cập nhật `feat/customers-filter` với `main` → conflict.
2. Giải quyết conflict giữ **ý định của cả hai** bên, chứng minh không còn marker, code biên dịch được.
3. Làm lại cùng tình huống bằng **rebase** thay vì merge, push bằng cách an toàn.
4. Viết cấu hình bảo vệ: `CODEOWNERS` cho `pages/`, PR template, và liệt kê các rule branch protection cho `main`.

**Gợi ý / Hint**: `git merge main`, `git rebase main`, `git rebase --continue`, `git push --force-with-lease`, `Select-String` tìm marker, `npx tsc --noEmit`.

**Tiêu chí đạt / Acceptance criteria**

- `CustomersPage.ts` sau cùng có: `search()`, `create()` có chờ, **một** khai báo locator Company duy nhất (đã chọn có lý do).
- Lịch sử merge hiện commit gộp; lịch sử rebase thẳng hàng; không dùng `--force` trần.
- Có `.github/CODEOWNERS`, `.github/pull_request_template.md` và danh sách rule hợp lý.

---

# Đáp án / Solutions

## Đáp án bài 1 / Solution 1

```powershell
# 1. Cấu hình một lần / one-time config
git config --global user.name "Nguyen Van A"
git config --global user.email "nguyenvana@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global --list

# 2. Tạo cấu trúc / scaffold
New-Item -ItemType Directory C:\code\pw-git-lab -Force | Out-Null
Set-Location C:\code\pw-git-lab
git init
Set-Content package.json '{}'
New-Item -Force -ItemType File pages\LoginPage.ts, tests\login.spec.ts, .env, .env.example | Out-Null
Set-Content .env.example "CRM_URL=https://crm.anhtester.com`nCRM_USER=`nCRM_PASSWORD="
Set-Content .env "CRM_USER=`nCRM_PASSWORD="       # luyện tập: để trống / practice: leave empty
New-Item -Force -ItemType File test-results\trace.zip, playwright-report\index.html, `
  playwright\.auth\admin.json, node_modules\x.js, allure-results\a.json | Out-Null

# 3. .gitignore TRƯỚC commit đầu / before first commit
code .gitignore
```

Nội dung `.gitignore`:

```gitignore
# Dependencies
node_modules/

# Secrets
.env
.env.*
!.env.example

# Playwright output
/test-results/
/playwright-report/
/blob-report/
/playwright/.cache/
/playwright/.auth/

# Allure
allure-results/
allure-report/

# Logs / OS / IDE
*.log
Thumbs.db
.DS_Store
```

```powershell
git status --short
git check-ignore -v .env node_modules/x.js test-results/trace.zip playwright-report/index.html playwright/.auth/admin.json allure-results/a.json
git add .
git commit -m "chore: init Playwright project with gitignore"
git log --oneline
```

Kết quả mong đợi / Expected:

```
?? .env.example
?? .gitignore
?? package.json
?? pages/
?? tests/
.gitignore:5:.env	.env
.gitignore:2:node_modules/	node_modules/x.js
.gitignore:10:/test-results/	test-results/trace.zip
.gitignore:11:/playwright-report/	playwright-report/index.html
.gitignore:14:/playwright/.auth/	playwright/.auth/admin.json
.gitignore:17:allure-results/	allure-results/a.json
[main (root-commit) 4f1e2d3] chore: init Playwright project with gitignore
 5 files changed, 26 insertions(+)
4f1e2d3 (HEAD -> main) chore: init Playwright project with gitignore
```

Giải thích / Explanation:

1. `New-Item -Force` tạo luôn thư mục cha còn thiếu; dấu `` ` `` cuối dòng là ký tự nối dòng trong PowerShell.
2. `` `n `` trong chuỗi nháy kép PowerShell = xuống dòng.
3. `git status --short` là **bằng chứng thứ nhất**: không có `.env`, `node_modules`, report… trong danh sách untracked.
4. `git check-ignore -v` là **bằng chứng thứ hai**: chỉ rõ dòng nào trong `.gitignore` chặn từng file.
5. Chỉ sau khi kiểm chứng mới `git add .` — an toàn vì đã biết chính xác cái gì sẽ vào commit.

---

## Đáp án bài 2 / Solution 2

Nội dung các file (rút gọn) / File contents:

```ts
// pages/CustomersPage.ts  — (a)
import { type Page, type Locator, expect } from '@playwright/test';

export class CustomersPage {
  readonly page: Page;
  readonly newCustomerLink: Locator;
  readonly companyInput: Locator;
  readonly saveButton: Locator;
  readonly searchBox: Locator;
  readonly table: Locator;

  constructor(page: Page) {
    this.page = page;
    this.newCustomerLink = page.getByRole('link', { name: 'New Customer' });
    this.companyInput = page.locator('#company');
    this.saveButton = page.getByRole('button', { name: 'Save' }).first();
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
    this.table = page.locator('table#clients');
  }

  async goto() {
    await this.page.goto('/admin/clients');
  }

  async create(company: string) {
    await this.goto();
    await this.newCustomerLink.click();
    await this.companyInput.fill(company);
    await this.saveButton.click();
  }

  async expectInList(company: string) {
    await this.goto();
    await this.searchBox.fill(company);
    await expect(this.table).toContainText(company);
  }
}
```

```ts
// tests/customers.spec.ts  — (b)
import { test } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

test('tạo khách hàng mới / create a customer', async ({ page }) => {
  const company = `pw-course-${Date.now()}`;
  const loginPage = new LoginPage(page);
  const customers = new CustomersPage(page);

  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await customers.create(company);
  await customers.expectInList(company);
});
```

Các lệnh / Commands:

```powershell
git status -s
git diff                                   # đọc thay đổi đã có trên file cũ (c) và (d)

git add pages/CustomersPage.ts
git diff --staged --stat
git commit -m "feat(pom): add CustomersPage with create and search"

git add tests/customers.spec.ts
git commit -m "test(customers): create customer with unique company name"

git add pages/LoginPage.ts
git commit -m "refactor(login): use role locator for Login button"

git restore tests/login.spec.ts            # huỷ console.log debug (d)
git status
git log --oneline -3
git log -S "locator('button')" --oneline
```

```
 M pages/LoginPage.ts
 M tests/login.spec.ts
?? pages/CustomersPage.ts
?? tests/customers.spec.ts
 pages/CustomersPage.ts | 36 ++++++++++++++++++++++++++++++++++++
 1 file changed, 36 insertions(+)
[main 1b2c3d4] feat(pom): add CustomersPage with create and search
[main 2c3d4e5] test(customers): create customer with unique company name
[main 3d4e5f6] refactor(login): use role locator for Login button
On branch main
nothing to commit, working tree clean
3d4e5f6 (HEAD -> main) refactor(login): use role locator for Login button
2c3d4e5 test(customers): create customer with unique company name
1b2c3d4 feat(pom): add CustomersPage with create and search
3d4e5f6 refactor(login): use role locator for Login button
```

Giải thích:

1. `git add <file>` từng file → mỗi commit **một ý**. Không dùng `git add .` vì sẽ gom cả (d).
2. Thứ tự commit (a) trước (b): mỗi commit đều "build được" — test (b) cần Page Object (a) đã tồn tại.
3. `git restore tests/login.spec.ts` vứt bỏ thay đổi chưa commit — đúng ý đồ cho dòng debug.
4. `git log -S "locator('button')"` trả về commit (c) vì đó là commit làm **giảm** số lần xuất hiện chuỗi.
   (Nếu `LoginPage.ts` ở bài 1 là file rỗng, hãy commit phiên bản có `locator('button')` trước để thấy cả commit thêm.)

> Nếu một file chứa **hai ý** (vừa sửa locator vừa thêm debug), dùng `git add -p <file>` và trả lời `y`/`n`
> cho từng hunk.

---

## Đáp án bài 3 / Solution 3

**Máy 1 — push lần đầu**

```powershell
Set-Location C:\code\pw-git-lab
git remote add origin https://github.com/nguyenvana/pw-git-lab.git
git remote -v
git push -u origin main          # trình duyệt mở ra để đăng nhập (GCM) lần đầu
```

```
origin  https://github.com/nguyenvana/pw-git-lab.git (fetch)
origin  https://github.com/nguyenvana/pw-git-lab.git (push)
info: please complete authentication in your browser...
To https://github.com/nguyenvana/pw-git-lab.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

Kiểm tra không có token ở đâu cả / Prove no token is stored in config:

```powershell
git config --get remote.origin.url
Select-String -Path .git\config -Pattern 'ghp_|github_pat_'     # phải không in gì / must print nothing
```

**Máy 2 — clone, commit, push**

```powershell
Set-Location C:\code
git clone https://github.com/nguyenvana/pw-git-lab.git pw-git-lab-2
Set-Location pw-git-lab-2
Copy-Item .env.example .env
code tests\login.spec.ts         # thêm test "sai mật khẩu"
git add tests/login.spec.ts
git commit -m "test(login): show error on wrong password"
git push
```

**Máy 1 — commit khác, push bị từ chối, xử lý đúng**

```powershell
Set-Location C:\code\pw-git-lab
Set-Content README.md "# pw-git-lab`n`nSetup: Copy-Item .env.example .env; npm ci"
git add README.md
git commit -m "docs: add setup steps"
git push
```
```
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/nguyenvana/pw-git-lab.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally.
```
```powershell
git fetch origin
git log --oneline main..origin/main
git pull
git push
git log --oneline --graph -4
```
```
5e6f7a8 (origin/main) test(login): show error on wrong password
Merge made by the 'ort' strategy.
 tests/login.spec.ts | 10 ++++++++++
To https://github.com/nguyenvana/pw-git-lab.git
   5e6f7a8..7a8b9c0  main -> main
*   7a8b9c0 (HEAD -> main, origin/main) Merge branch 'main' of https://github.com/nguyenvana/pw-git-lab
|\
| * 5e6f7a8 test(login): show error on wrong password
* | 6f7a8b9 docs: add setup steps
|/
* 3d4e5f6 refactor(login): use role locator for Login button
```

Giải thích:

1. Remote URL chỉ là địa chỉ; thông tin đăng nhập do GCM lưu **mã hoá** trong Windows Credential Manager.
2. Bị `rejected` vì GitHub có commit `5e6f7a8` máy 1 chưa có. Đây là **bảo vệ** chống ghi đè.
3. `git log main..origin/main` = "những commit có ở `origin/main` mà `main` chưa có" — xem trước rồi mới pull.
4. Hai bên sửa **khác file** → Git tự merge, không conflict.
5. Muốn lịch sử thẳng (không có merge commit) có thể dùng `git pull --rebase` — chỉ khi commit của em **chưa push**.

Phương án SSH (nếu chọn) — thay bước remote:

```powershell
ssh-keygen -t ed25519 -C "nguyenvana@users.noreply.github.com"
ssh-add $env:USERPROFILE\.ssh\id_ed25519
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard   # dán vào GitHub → Settings → SSH keys
ssh -T git@github.com
git remote set-url origin git@github.com:nguyenvana/pw-git-lab.git
```

---

## Đáp án bài 4 / Solution 4

**Secrets**: GitHub repo → Settings → Secrets and variables → Actions → New repository secret:
`CRM_USER`, `CRM_PASSWORD`.

```yaml
# .github/workflows/playwright.yml
name: Playwright Tests
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  test:
    timeout-minutes: 30
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test
        env:
          CI: true
          CRM_URL: https://crm.anhtester.com
          CRM_USER: ${{ secrets.CRM_USER }}
          CRM_PASSWORD: ${{ secrets.CRM_PASSWORD }}
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7
```

> Phiên bản major của các action (`@v4`) có thể đã mới hơn — kiểm tra trang GitHub Marketplace khi làm.
> Workflow cần repo có `package.json` + `package-lock.json` thật (tạo bằng `npm init playwright@latest`).

Test có dọn dữ liệu / Test with cleanup:

```ts
// tests/customers.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

test.describe('Customers', () => {
  let company: string;

  test.beforeEach(async ({ page }) => {
    company = `pw-course-${Date.now()}`;
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  });

  test('tạo khách hàng và tìm thấy trong danh sách / create and find customer', async ({ page }) => {
    const customers = new CustomersPage(page);
    await customers.create(company);
    await customers.expectInList(company);
  });

  test.afterEach(async ({ page }) => {
    // Dọn dữ liệu / cleanup. Perfex hiển thị link "Delete" trong ô Company của dòng
    // và hỏi xác nhận bằng confirm() — kiểm tra lại DOM thực tế trước khi dùng.
    const customers = new CustomersPage(page);
    await customers.goto();
    await customers.searchBox.fill(company);
    const row = customers.table.getByRole('row').filter({ hasText: company });
    await row.hover();
    page.once('dialog', (dialog) => dialog.accept());
    await row.getByRole('link', { name: 'Delete' }).click();
    await expect(customers.table).not.toContainText(company);
  });
});
```

Git + PR:

```powershell
git switch main
git pull
git switch -c test/customers-create
git add .github/workflows/playwright.yml tests/customers.spec.ts
git status -s                                # chắc chắn không có .env / report
git commit -m "test(customers): create customer, verify in list and clean up"
git push -u origin test/customers-create
gh pr create --base main --title "test(customers): create and clean up customer" `
  --body "- Dữ liệu unique pw-course-<timestamp>`n- Tự dọn trong afterEach`n- CI: Playwright Tests"
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main
git pull
git branch
```

```
remote: Create a pull request for 'test/customers-create' on GitHub by visiting:
remote:      https://github.com/nguyenvana/pw-git-lab/pull/new/test/customers-create
https://github.com/nguyenvana/pw-git-lab/pull/1
✓  Playwright Tests/test (pull_request)  2m40s
✓ Squashed and merged pull request #1 (test(customers): create and clean up customer)
✓ Deleted branch test/customers-create and switched to branch main
Already up to date.
* main
```

Giải thích:

1. Workflow `on: pull_request` → mỗi push vào branch của PR đều chạy lại test.
2. `secrets.*` được GitHub che trong log; test code giữ nguyên `process.env.CRM_USER`.
3. `upload-artifact` với `if: !cancelled()` → kể cả test fail vẫn có report để debug.
4. `Date.now()` cho tên duy nhất trên site demo dùng chung; `afterEach` dọn kể cả khi assertion trong test fail.
5. `gh pr merge --squash --delete-branch` gộp thành 1 commit trên `main`, xoá branch remote và local.
   (Tuỳ phiên bản `gh`, có thể cần `git pull` và `git branch -d` thủ công.)

---

## Đáp án bài 5 / Solution 5

**Bước 1 — tạo conflict / create the conflict**

Phiên bản gốc trên `main` (rút gọn):

```ts
// pages/CustomersPage.ts (main — base)
import { type Page, type Locator } from '@playwright/test';

export class CustomersPage {
  readonly page: Page;
  readonly companyInput: Locator;
  readonly saveButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.companyInput = page.getByRole('textbox', { name: 'Company' });
    this.saveButton = page.getByRole('button', { name: 'Save' }).first();
  }

  async create(company: string) {
    await this.page.goto('/admin/clients/client');
    await this.companyInput.fill(company);
    await this.saveButton.click();
  }
}
```

```powershell
git switch main
git switch -c feat/customers-filter
code pages\CustomersPage.ts        # thêm search(), đổi companyInput -> page.locator('#company')
git commit -am "feat(pom): add search to CustomersPage"

git switch main
git switch -c refactor/customers-wait
code pages\CustomersPage.ts        # create() chờ URL chi tiết, đổi companyInput -> page.getByLabel('Company')
git commit -am "refactor(pom): wait for client detail after save"

git switch main
git merge refactor/customers-wait  # (trong thực tế: PR của Bình được merge trước)

git switch feat/customers-filter
git merge main
```
```
Auto-merging pages/CustomersPage.ts
CONFLICT (content): Merge conflict in pages/CustomersPage.ts
Automatic merge failed; fix conflicts and then commit the result.
```

File lúc conflict:

```ts
import { type Page, type Locator, expect } from '@playwright/test';

export class CustomersPage {
  readonly page: Page;
  readonly companyInput: Locator;
  readonly saveButton: Locator;
<<<<<<< HEAD
  readonly searchBox: Locator;
  readonly table: Locator;
=======
>>>>>>> main

  constructor(page: Page) {
    this.page = page;
<<<<<<< HEAD
    this.companyInput = page.locator('#company');
    this.saveButton = page.getByRole('button', { name: 'Save' }).first();
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
    this.table = page.locator('table#clients');
=======
    this.companyInput = page.getByLabel('Company');
    this.saveButton = page.getByRole('button', { name: 'Save' }).first();
>>>>>>> main
  }

  async create(company: string) {
    await this.page.goto('/admin/clients/client');
    await this.companyInput.fill(company);
    await this.saveButton.click();
<<<<<<< HEAD
  }

  async search(text: string) {
    await this.page.goto('/admin/clients');
    await this.searchBox.fill(text);
    await expect(this.table).toContainText(text);
  }
=======
    await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
  }
>>>>>>> main
}
```

> Ghi chú: dòng `import` không có marker vì **cả hai** bên đều thêm `expect` giống hệt nhau — Git tự gộp được
> những thay đổi trùng khớp. / Identical changes on both sides merge cleanly.

**Bước 2 — giải quyết / resolve**

Quyết định:

- `companyInput`: hai bên mâu thuẫn. Theo facts đã kiểm tra, input có id `#company`; `getByLabel('Company')`
  chỉ ổn nếu label liên kết đúng với input. Chọn `page.locator('#company')` (ổn định, đã xác minh) và ghi lý do
  trong commit message; trao đổi với tác giả bên kia trên PR.
- `searchBox`, `table`, `search()` (từ HEAD) + chờ URL chi tiết trong `create()` (từ main): **giữ cả hai**.

```ts
// pages/CustomersPage.ts (resolved)
import { type Page, type Locator, expect } from '@playwright/test';

export class CustomersPage {
  readonly page: Page;
  readonly companyInput: Locator;
  readonly saveButton: Locator;
  readonly searchBox: Locator;
  readonly table: Locator;

  constructor(page: Page) {
    this.page = page;
    this.companyInput = page.locator('#company');
    this.saveButton = page.getByRole('button', { name: 'Save' }).first();
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
    this.table = page.locator('table#clients');
  }

  async create(company: string) {
    await this.page.goto('/admin/clients/client');
    await this.companyInput.fill(company);
    await this.saveButton.click();
    await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
  }

  async search(text: string) {
    await this.page.goto('/admin/clients');
    await this.searchBox.fill(text);
    await expect(this.table).toContainText(text);
  }
}
```

```powershell
Select-String -Path pages\CustomersPage.ts -Pattern '^(<<<<<<<|=======|>>>>>>>)'   # không in gì
npx tsc --noEmit                                                                    # (khi có project thật)
git add pages/CustomersPage.ts
git commit -m "merge main into feat/customers-filter" -m "Keep #company: verified id; label link not guaranteed."
git log --oneline --graph -5
```
```
*   8c9d0e1 (HEAD -> feat/customers-filter) merge main into feat/customers-filter
|\
| * 7b8c9d0 (main) refactor(pom): wait for client detail after save
* | 6a7b8c9 feat(pom): add search to CustomersPage
|/
* 5f6a7b8 ...
```

Giải thích: `-m` thứ hai trong `git commit` tạo phần thân message (giải thích **vì sao** chọn locator).
`Select-String` với regex `^(<<<<<<<|=======|>>>>>>>)` bắt marker còn sót ở đầu dòng.

**Bước 3 — cùng tình huống bằng rebase / same scenario with rebase**

```powershell
git switch feat/customers-filter
git reset --hard 6a7b8c9          # chỉ trong bài luyện: quay về trước merge (commit của chính mình, chưa ai dùng)
git rebase main
# CONFLICT ... → sửa file y hệt bước 2
git add pages/CustomersPage.ts
git rebase --continue
git log --oneline --graph -3
git push --force-with-lease       # branch đã push trước đó → lịch sử mới cần force AN TOÀN
```
```
Successfully rebased and updated refs/heads/feat/customers-filter.
* 9d0e1f2 (HEAD -> feat/customers-filter) feat(pom): add search to CustomersPage
* 7b8c9d0 (main) refactor(pom): wait for client detail after save
* 5f6a7b8 ...
```

| | Merge | Rebase |
|---|---|---|
| Lịch sử | Có commit gộp, giữ nguyên hash cũ | Thẳng hàng, commit của em có **hash mới** |
| Push lại branch đã push | `git push` bình thường | Cần `--force-with-lease` |
| Dùng khi | Branch nhiều người dùng chung | Branch riêng của em, muốn lịch sử gọn |

`--force-with-lease` chỉ ghi đè nếu branch trên GitHub **vẫn là** cái em biết lần cuối — nếu đồng đội đã push thêm,
lệnh từ chối thay vì xoá mất commit của họ.

**Bước 4 — bảo vệ main / protect main**

```text
# .github/CODEOWNERS
# Mọi thay đổi Page Object cần QA lead review / Page Objects need QA lead review
/pages/            @nguyenvana @qa-lead-username
/.github/workflows/ @nguyenvana
```

```markdown
<!-- .github/pull_request_template.md -->
## Mục đích / Purpose
<!-- Test/Page Object nào thay đổi, vì sao -->

## Checklist
- [ ] Đã chạy `npx playwright test` ở máy và pass
- [ ] Không có `test.only`, `console.log` debug, `waitForTimeout`
- [ ] Dữ liệu test unique (`pw-course-<timestamp>`) và được dọn
- [ ] Không có secret (mật khẩu, token, storageState) trong diff
- [ ] Page Object thay đổi tương thích ngược (tham số mới là tuỳ chọn)
```

Branch protection / ruleset cho `main` (Settings → Rules → Rulesets, hoặc Settings → Branches):

1. Require a pull request before merging — ≥ 1 approval, dismiss stale approvals khi có commit mới.
2. Require review from Code Owners.
3. Require status checks to pass — chọn `Playwright Tests / test`; require branch up to date.
4. Block force pushes; restrict deletions.
5. (Tuỳ chọn) Require linear history nếu team dùng Squash/Rebase merge.
6. Bật Secret scanning + Push protection (Settings → Code security).

Vì sao đây là cấp Senior: không chỉ gỡ conflict, mà còn **giảm khả năng xảy ra** (PR nhỏ, CODEOWNERS, cập nhật
branch thường xuyên) và **ngăn lỗi lọt vào main** (CI bắt buộc, review bắt buộc, cấm force push).

---

⬅️ Quay lại bài học / Back to lesson: [README.md](./README.md) · Phỏng vấn / Interview: [phong-van.md](./phong-van.md)
