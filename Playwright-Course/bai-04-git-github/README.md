# Bài 4 — Quản lý source code với Git và GitHub
# Lesson 4 — Managing source code with Git and GitHub

> Mục tiêu / Goal: sau bài này em tự tạo repository cho project Playwright, commit đúng cách, đưa code lên
> GitHub an toàn (không lộ mật khẩu/token), làm việc theo branch + Pull Request và tự xử lý merge conflict.
> After this lesson you can version a Playwright project, push it safely to GitHub, work with branches and
> Pull Requests, and resolve merge conflicts yourself.

> 💡 Mọi lệnh trong bài chạy được trên **PowerShell (Windows)**. Output mẫu có thể khác đôi chút tùy phiên bản
> Git (hash commit luôn khác). / Sample outputs may differ slightly by Git version; commit hashes always differ.

## Mục lục / Table of contents

- [0. Bức tranh tổng thể / The big picture](#0-bức-tranh-tổng-thể--the-big-picture)
- [1. Git và GitHub là gì / What are Git and GitHub](#1-git-và-github-là-gì--what-are-git-and-github)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Cú pháp và cách sử dụng / Syntax & usage](#12-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#13-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [1.4 Best Practices](#14-best-practices)
- [2. Cài Git, cấu hình và .gitignore / Install, configure, .gitignore](#2-cài-git-cấu-hình-một-lần-và-gitignore--install-configure-once-gitignore)
  - [2.1 Kiến thức nền tảng / Foundations](#21-kiến-thức-nền-tảng--foundations)
  - [2.2 Cú pháp và cách sử dụng / Syntax & usage](#22-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#23-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [2.4 Best Practices](#24-best-practices)
- [3. Lưu thay đổi ở máy / Saving changes locally](#3-lưu-thay-đổi-ở-máy--saving-changes-locally)
  - [3.1 Kiến thức nền tảng / Foundations](#31-kiến-thức-nền-tảng--foundations)
  - [3.2 Cú pháp và cách sử dụng / Syntax & usage](#32-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#33-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [3.4 Best Practices](#34-best-practices)
- [4. Đưa code lên GitHub / Pushing code to GitHub](#4-đưa-code-lên-github--pushing-code-to-github)
  - [4.1 Kiến thức nền tảng / Foundations](#41-kiến-thức-nền-tảng--foundations)
  - [4.2 Cú pháp và cách sử dụng / Syntax & usage](#42-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#43-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [4.4 Best Practices](#44-best-practices)
- [5. Branch, Pull Request và Merge Conflict](#5-branch-pull-request-và-merge-conflict)
  - [5.1 Kiến thức nền tảng / Foundations](#51-kiến-thức-nền-tảng--foundations)
  - [5.2 Cú pháp và cách sử dụng / Syntax & usage](#52-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#53-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [5.4 Best Practices](#54-best-practices)
- [6. Tổng kết và bảng lệnh nhanh / Summary & cheat sheet](#6-tổng-kết-và-bảng-lệnh-nhanh--summary--cheat-sheet)
- [7. Bài tập và phỏng vấn / Practice & interview](#7-bài-tập-và-phỏng-vấn--practice--interview)

---

## 0. Bức tranh tổng thể / The big picture

Hãy tưởng tượng em đang viết một cuốn sách. Mỗi lần viết xong một chương, em **chụp ảnh** cả cuốn sách và
ghi chú "đã viết xong chương 3". Nếu hôm sau lỡ xoá nhầm, em lấy ảnh cũ ra là khôi phục được. Đó là **Git**.
Rồi em gửi bản sao lên **thư viện chung** để đồng nghiệp đọc, góp ý, viết tiếp. Đó là **GitHub**.
*Git takes snapshots of your project; GitHub is a shared online place to store and collaborate on those snapshots.*

```
  Máy của em / Your PC                                       GitHub (remote "origin")
 ┌───────────────────────────────────────────────────┐      ┌───────────────────────┐
 │ Working directory ──git add──► Staging area        │      │                       │
 │   (file đang sửa)              (chuẩn bị chụp)     │      │  Remote repository    │
 │                                   │ git commit     │ push │  github.com/you/repo  │
 │                                   ▼                │ ───► │                       │
 │                          Local repository (.git)   │ ◄─── │                       │
 │                          (kho ảnh chụp = commits)  │ pull │                       │
 └───────────────────────────────────────────────────┘ clone└───────────────────────┘
```

Luồng làm việc hằng ngày của một Automation Tester / Daily workflow:

1. `git switch -c test/customer-search` — tạo nhánh riêng cho việc mới.
2. Viết test Playwright, chạy pass ở máy.
3. `git add` + `git commit` — chụp ảnh những thay đổi có ý nghĩa.
4. `git push` — đẩy nhánh lên GitHub.
5. Mở **Pull Request** → CI chạy test tự động → đồng nghiệp review → merge vào `main`.

---

## 1. Git và GitHub là gì / What are Git and GitHub

### 1.1 Kiến thức nền tảng / Foundations

#### Vấn đề cần giải quyết / The problem

Không có Git, project automation thường trông như thế này:

```
playwright-crm/
├── login.spec.ts
├── login.spec - Copy.ts
├── login.spec_FINAL.ts
├── login.spec_FINAL_v2_sua_lan_cuoi.ts
└── pages_backup_2026-11-20.zip
```

- Không biết file nào là bản đúng, ai sửa dòng nào, sửa lúc nào, vì sao.
- Hai người cùng sửa `LoginPage.ts` → gửi file qua Zalo/Teams → ghi đè mất code của nhau.
- Test hôm qua pass, hôm nay fail → không biết code thay đổi gì để so sánh.
- CI/CD (GitHub Actions, Jenkins…) **cần lấy code từ một repository** — không có Git thì không có CI.

#### Các khái niệm cốt lõi / Core concepts

| Thuật ngữ / Term | Giải thích tiếng Việt | English | Ví dụ đời thường / Analogy |
|---|---|---|---|
| **Git** | Phần mềm quản lý phiên bản (version control) chạy trên máy em. Ghi lại lịch sử mọi thay đổi. | A distributed version control system that runs locally. | Máy ảnh + album ảnh của cuốn sách |
| **Repository (repo)** | Một thư mục project được Git theo dõi; lịch sử nằm trong thư mục ẩn `.git`. | A project folder tracked by Git; history lives in the hidden `.git` folder. | Cuốn album |
| **Commit** | Một "ảnh chụp" (snapshot) toàn bộ file được theo dõi tại một thời điểm, có mã hash, tác giả, thời gian, lời nhắn. | A snapshot of tracked files with a unique hash, author, date and message. | Một tấm ảnh có ghi chú phía sau |
| **Branch** | Một "con trỏ" có tên trỏ tới commit mới nhất của một dòng phát triển. Tạo branch rất rẻ. | A movable named pointer to a commit; a line of development. | Bản nháp riêng để thử nghiệm, không làm bẩn bản chính |
| **HEAD** | Con trỏ cho biết em đang đứng ở branch/commit nào. | Pointer to what you currently have checked out. | Ngón tay chỉ "đang đọc trang này" |
| **Remote** | Bản sao repo nằm ở nơi khác (thường là GitHub), có tên ngắn, mặc định `origin`. | A copy of the repo hosted elsewhere, usually named `origin`. | Thư viện chung |
| **GitHub** | Dịch vụ web lưu trữ repo Git + công cụ cộng tác: Pull Request, Issues, Actions (CI), review code. | A hosting service for Git repos plus collaboration (PRs, Issues, Actions). | Thư viện + phòng họp + máy chạy test tự động |
| **Pull Request (PR)** | Yêu cầu "hãy gộp branch của tôi vào `main`" kèm review và CI. | A request to merge a branch, with review and checks. | Nộp bài cho thầy chấm trước khi đóng vào sách chính |

#### Phân biệt dễ nhầm / Easily-confused concepts

| So sánh / Compare | Khác nhau thế nào / Difference |
|---|---|
| **Git vs GitHub** | Git là **công cụ** (cài trên máy, chạy offline). GitHub là **dịch vụ web** dùng Git. Có thể dùng Git mà không cần GitHub; các dịch vụ khác: GitLab, Bitbucket, Azure DevOps. *Git is the tool; GitHub is one hosting service.* |
| **Commit vs Save (Ctrl+S)** | Ctrl+S chỉ lưu file xuống ổ đĩa. Commit lưu **một mốc lịch sử** có ý nghĩa, có thể quay lại. *Saving writes a file; committing records history.* |
| **Commit vs Push** | Commit chỉ nằm **trên máy em**. Push mới gửi commit lên GitHub. Máy hỏng mà chưa push → mất. *Commit is local; push uploads.* |
| **Branch vs Folder copy** | Copy folder nhân đôi file, không biết khác nhau chỗ nào. Branch chỉ là con trỏ, Git biết chính xác khác biệt và gộp lại được. |
| **Git vs OneDrive/Google Drive** | Drive đồng bộ file, không có commit message, không có branch, không merge được thay đổi song song. *Cloud sync ≠ version control.* ⚠️ Đặt repo trong thư mục OneDrive có thể gây xung đột khoá file với `.git` — nên để repo ở `C:\code\...`. |
| **`origin` vs `main`** | `origin` là **tên remote** (địa chỉ GitHub). `main` là **tên branch**. `origin/main` = bản `main` trên GitHub mà máy em biết lần gần nhất. |

#### Vì sao Automation Tester bắt buộc phải biết Git / Why testers need Git

- Test code **cũng là code**: cần review, lịch sử, rollback như code sản phẩm.
- Pipeline CI chạy Playwright mỗi khi có PR → phải đẩy code lên GitHub.
- Khi test đột nhiên fail, `git log` + `git diff` giúp tìm "ai đổi selector nào lúc nào".
- Phỏng vấn Automation gần như luôn hỏi về Git flow, conflict, `.gitignore`, bảo mật secret.

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

Cấu trúc chung của một lệnh Git / General command shape:

```
git  <lệnh/command>  [tuỳ chọn/options]  [tham số/arguments]
git  commit          -m                  "test(login): add happy path"
```

| Phần / Part | Ý nghĩa |
|---|---|
| `git` | Chương trình Git / the Git executable |
| `commit` | Lệnh con (subcommand) muốn chạy |
| `-m` | Option (cờ). `-m` = message. Option dài có 2 gạch: `--message` |
| `"..."` | Giá trị/tham số. Trong PowerShell dùng nháy kép hoặc nháy đơn |

#### Ví dụ 1 (đơn giản) — Kiểm tra Git và xem trợ giúp / Check Git and get help

```powershell
git --version
git help -a | Select-Object -First 5   # liệt kê lệnh / list commands
git commit -h                          # trợ giúp ngắn / short help
```

Kết quả mong đợi / Expected output:

```
git version 2.5x.x.windows.1
See 'git help <command>' to read about a specific subcommand

Main Porcelain Commands
   add                     Add file contents to the index
   am                      Apply a series of patches from a mailbox
usage: git commit [-a | --interactive | --patch] [-s] [-v] [-u[<mode>]] [--amend]
...
```

1. `git --version` — xác nhận Git đã cài, xem phiên bản.
2. `git help -a` — liệt kê tất cả lệnh; `Select-Object -First 5` (PowerShell) chỉ lấy 5 dòng đầu.
3. `git commit -h` — xem nhanh các option của lệnh `commit` ngay trong Terminal.

#### Ví dụ 2 (trung bình) — Tạo repository đầu tiên / Create your first repository

```powershell
New-Item -ItemType Directory C:\code\git-sandbox | Out-Null
Set-Location C:\code\git-sandbox
git init -b main
Get-ChildItem -Force
```

Kết quả / Output:

```
Initialized empty Git repository in C:/code/git-sandbox/.git/

    Directory: C:\code\git-sandbox

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d--h--         27/11/2026   9:00 AM                .git
```

1. `New-Item -ItemType Directory` — tạo thư mục mới (PowerShell). `| Out-Null` ẩn output.
2. `Set-Location` — đi vào thư mục (giống `cd`).
3. `git init -b main` — biến thư mục thành repo; `-b main` đặt tên branch đầu tiên là `main`.
4. `Get-ChildItem -Force` — `-Force` hiện cả file/thư mục ẩn → thấy `.git` (thuộc tính `h` = hidden).

> ⚠️ **Không bao giờ xoá/sửa tay thư mục `.git`** — đó là toàn bộ lịch sử. Xoá `.git` = project trở lại thành thư mục thường.
> *Never edit or delete `.git` by hand.*

#### Ví dụ 3 (nâng cao) — Nhìn thấy commit, branch, remote trong một repo thật / See all four concepts

```powershell
git clone https://github.com/microsoft/playwright.git --depth 20 pw-src
Set-Location pw-src
git log --oneline -3          # commit
git branch                    # branch ở máy / local branches
git remote -v                 # remote
git log --oneline --graph --decorate -5
```

Kết quả (rút gọn) / Output (shortened):

```
Cloning into 'pw-src'...
remote: Enumerating objects: ..., done.
Receiving objects: 100% (...), done.
9f3c2ab (HEAD -> main, origin/main, origin/HEAD) chore: roll driver
41d7e0c fix(test-runner): ...
c2a19b8 docs: ...
* main
origin  https://github.com/microsoft/playwright.git (fetch)
origin  https://github.com/microsoft/playwright.git (push)
* 9f3c2ab (HEAD -> main, origin/main, origin/HEAD) chore: roll driver
* 41d7e0c fix(test-runner): ...
...
```

| Dòng | Giải thích |
|---|---|
| `git clone <url> --depth 20 pw-src` | Tải repo về thư mục `pw-src`; `--depth 20` chỉ lấy 20 commit gần nhất (nhẹ, nhanh). |
| `git log --oneline -3` | Mỗi **commit** một dòng: hash rút gọn + message. `-3` = 3 commit. |
| `(HEAD -> main, origin/main)` | **HEAD** đang ở branch **main**; `origin/main` là branch main trên **remote** `origin`. |
| `git branch` | Liệt kê **branch** ở máy, dấu `*` = branch hiện tại. |
| `git remote -v` | Liệt kê **remote**: tên + URL dùng để fetch/push. |
| `--graph --decorate` | Vẽ cây lịch sử và gắn nhãn branch → nhìn rõ quan hệ commit/branch. |

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Một project Playwright test CRM (https://crm.anhtester.com) và Book API (https://book.anhtester.com) nên
được tổ chức thành **một repository** như sau / A Playwright repo layout:

```
playwright-crm-tests/              ← repository (có .git ẩn)
├── .github/workflows/playwright.yml   ← CI chạy trên GitHub Actions
├── pages/                         ← Page Object Model
│   ├── LoginPage.ts
│   └── CustomersPage.ts
├── tests/
│   ├── login.spec.ts
│   └── customers.spec.ts
├── .env.example                   ← COMMIT (mẫu, không có giá trị thật)
├── .env                           ← KHÔNG commit (mật khẩu thật)
├── .gitignore
├── package.json / package-lock.json
├── playwright.config.ts
├── node_modules/                  ← KHÔNG commit (cài lại bằng npm ci)
├── playwright-report/             ← KHÔNG commit (sinh ra khi chạy)
└── test-results/                  ← KHÔNG commit (trace, video, screenshot)
```

Page Object mẫu sẽ dùng xuyên suốt bài / Sample Page Object used throughout this lesson:

```ts
// pages/LoginPage.ts
import { type Page, type Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('/admin/authentication');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}
```

```ts
// tests/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test('admin đăng nhập thành công / admin logs in', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await expect(page).toHaveURL(/\/admin\/?$/);
  await expect(page).toHaveTitle(/Dashboard/);
});
```

Mỗi thay đổi ở file trên (đổi locator, thêm method) là một **commit**; mỗi tính năng test mới làm trên một
**branch**; code được đẩy lên **remote** GitHub để CI chạy và đồng nghiệp review qua **Pull Request**.

**❌ Code chưa tốt / Bad — "quản lý phiên bản" bằng cách copy file và hardcode tài khoản**

```ts
// tests/login.spec_FINAL_v2.ts   ← tên file kiểu "phiên bản thủ công"
import { test } from '@playwright/test';

test('login', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');
  await page.locator('#email').fill('my.account@example.com');   // ❌ tài khoản thật sẽ bị push lên GitHub
  await page.locator('#password').fill('MyRealPass123');    // ❌
  await page.locator('button').click();
  await page.waitForTimeout(5000);                           // ❌ chờ cứng
  // ❌ không có assertion
});
```

**✅ Code tốt / Good** — dùng `LoginPage` + `process.env` như trên, một file duy nhất `login.spec.ts`, lịch sử
nằm trong Git (`git log -- tests/login.spec.ts`).

Vì sao / Why:

- Git đã lưu mọi phiên bản → không cần `_FINAL_v2`. *Git is the history; filenames are not.*
- Tài khoản đọc từ `process.env` (file `.env` bị `.gitignore` chặn) → push lên GitHub không lộ mật khẩu.
- Locator theo role/label + web-first assertion → test ổn định, diff khi review dễ đọc.

### 1.4 Best Practices

**Lỗi thường gặp của người mới / Beginner mistakes**

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| Chạy `git init` ở `C:\Users\<tên>` (thư mục home) → Git theo dõi cả máy. | Chỉ `git init` **trong thư mục project**. Lỡ rồi: xoá đúng thư mục `C:\Users\<tên>\.git` (cẩn thận!). |
| `git init` lồng trong một repo khác (repo trong repo). | Kiểm tra `git rev-parse --show-toplevel` trước khi init. |
| Nghĩ "commit rồi là an toàn". | Commit chỉ ở máy — **push** thường xuyên. |
| Đặt repo trong OneDrive/Dropbox. | Đặt ở `C:\code\...`; GitHub mới là nơi backup. |
| Dùng Git như nút Save: commit "update", "fix", "asdf". | Mỗi commit = một thay đổi có ý nghĩa + message rõ ràng (xem phần 3). |

```powershell
# Kiểm tra mình có đang đứng trong repo nào không / Am I inside a repo?
git rev-parse --show-toplevel
# fatal: not a git repository (or any of the parent directories): .git   ← chưa có repo, init được
# C:/code/playwright-crm-tests                                           ← đã ở trong repo
```

**Senior để ý gì / What seniors watch for**

- Repository là "nguồn sự thật duy nhất" (single source of truth) — CI, đồng đội, máy mới đều lấy từ đây.
- Repo test có thể **tách riêng** hoặc **chung (monorepo)** với code sản phẩm. Chung repo → test chạy cùng PR
  của dev, bắt bug sớm; tách repo → độc lập phát hành. Cần thống nhất với team.
- Lịch sử sạch = debug nhanh: `git log -S "getByLabel('Email Address')"` tìm commit đã thêm/xoá chuỗi đó.

---

## 2. Cài Git, cấu hình một lần và .gitignore / Install, configure once, .gitignore

### 2.1 Kiến thức nền tảng / Foundations

- **Cài Git**: trên Windows cài **Git for Windows** (kèm Git Bash và **Git Credential Manager** — dùng ở phần 4).
- **Cấu hình một lần (global config)**: cho Git biết **em là ai** (tên + email gắn vào mỗi commit), branch mặc
  định, editor… Lưu trong file `C:\Users\<tên>\.gitconfig`. *Global config is set once per machine.*
- **.gitignore**: file văn bản liệt kê những gì Git **không được theo dõi**. Giống "danh sách đồ không mang theo
  khi chuyển nhà": rác, đồ to nặng có thể mua lại (`node_modules`), giấy tờ mật (`.env`).
  *`.gitignore` lists files Git must not track.*

**Vì sao phải viết `.gitignore` TRƯỚC commit đầu tiên? / Why before the first commit?**

`.gitignore` chỉ có tác dụng với file **chưa được theo dõi** (untracked). Nếu lỡ commit `.env` hay
`node_modules` rồi mới thêm vào `.gitignore`, Git **vẫn tiếp tục theo dõi** chúng, và mật khẩu đã nằm
vĩnh viễn trong lịch sử. *Ignore rules don't apply to files already tracked — and history keeps secrets forever.*

| Cấp cấu hình / Level | Lệnh | File lưu | Phạm vi |
|---|---|---|---|
| system | `git config --system` | `C:\Program Files\Git\etc\gitconfig` | Mọi user trên máy |
| **global** | `git config --global` | `C:\Users\<tên>\.gitconfig` | Mọi repo của em |
| local | `git config` (trong repo) | `<repo>\.git\config` | Chỉ repo đó (ưu tiên cao nhất) |

| Dễ nhầm / Confusable | Phân biệt |
|---|---|
| `.gitignore` vs `.git/info/exclude` | `.gitignore` được commit, cả team dùng chung. `exclude` chỉ ở máy em (ví dụ file nháp riêng). |
| `.gitignore` vs xoá file | Ignore không xoá file — file vẫn trên ổ đĩa, chỉ là Git làm ngơ. |
| `user.email` vs tài khoản đăng nhập GitHub | `user.email` chỉ là **nhãn tác giả** trên commit, không dùng để đăng nhập. Đăng nhập là chuyện của phần 4. |

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — Cài Git và kiểm tra / Install & verify

```powershell
winget install --id Git.Git -e --source winget
# Đóng và mở lại Terminal để PATH được cập nhật / reopen terminal
git --version
```

```
Found Git [Git.Git] Version 2.5x.x
...
Successfully installed
git version 2.5x.x.windows.1
```

1. `winget install --id Git.Git -e` — cài bằng trình quản lý gói của Windows; `-e` = khớp chính xác ID. (Hoặc tải installer tại https://git-scm.com và để mặc định.)
2. Mở lại Terminal — biến môi trường PATH mới chỉ có ở cửa sổ mới.
3. `git --version` — có số phiên bản là cài thành công.

#### Ví dụ 2 (trung bình) — Cấu hình một lần / One-time configuration

```powershell
git config --global user.name "Nguyen Van A"
git config --global user.email "nguyenvana@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global pull.rebase false
git config --global --list
```

```
user.name=Nguyen Van A
user.email=nguyenvana@users.noreply.github.com
init.defaultbranch=main
core.editor=code --wait
pull.rebase=false
credential.helper=manager
```

| Dòng | Giải thích |
|---|---|
| `user.name` | Tên hiển thị trên commit. |
| `user.email` | Email gắn vào commit. Muốn giấu email thật: dùng email **noreply** trong GitHub → Settings → Emails (dạng `ID+username@users.noreply.github.com`). Ở đây là ví dụ. |
| `init.defaultBranch main` | Mọi `git init` sau này tự tạo branch `main` (thay vì `master`). |
| `core.editor "code --wait"` | Khi Git cần mở editor (commit không có `-m`, merge message) sẽ mở VS Code và **chờ** em đóng tab. |
| `pull.rebase false` | `git pull` = fetch + **merge** (dễ hiểu cho người mới). Team có thể chọn `true` (rebase) — thống nhất chung. |
| `--list` | In ra cấu hình. `credential.helper=manager` xuất hiện nếu Git for Windows đã cài Git Credential Manager. |

Muốn biết giá trị lấy từ file nào: `git config --list --show-origin`.

#### Ví dụ 3 (nâng cao) — `.gitignore` đầy đủ cho project Playwright, viết trước commit đầu tiên

```powershell
Set-Location C:\code\playwright-crm-tests
git init
code .gitignore          # mở VS Code để gõ nội dung bên dưới / write content below
```

```gitignore
# ===== Dependencies / Thư viện (cài lại bằng npm ci) =====
node_modules/

# ===== Secrets / Bí mật =====
.env
.env.*
!.env.example

# ===== Playwright output (sinh ra khi chạy test) =====
/test-results/
/playwright-report/
/blob-report/
/playwright/.cache/
/playwright/.auth/

# ===== Allure =====
allure-results/
allure-report/

# ===== Logs, OS, IDE =====
*.log
.DS_Store
Thumbs.db
.vscode/*
!.vscode/extensions.json
```

Kiểm tra quy tắc / Verify the rules:

```powershell
New-Item .env, .env.example -ItemType File | Out-Null
git check-ignore -v .env .env.example node_modules/x playwright/.auth/admin.json
git status --short
```

```
.gitignore:5:.env	.env
.gitignore:7:!.env.example	.env.example
.gitignore:2:node_modules/	node_modules/x
.gitignore:14:/playwright/.auth/	playwright/.auth/admin.json
?? .env.example
?? .gitignore
```

Giải thích cú pháp `.gitignore` / Pattern syntax:

| Mẫu / Pattern | Ý nghĩa |
|---|---|
| `# ...` | Dòng chú thích. |
| `node_modules/` | Dấu `/` cuối = chỉ khớp **thư mục** tên đó, ở **mọi cấp**. |
| `/test-results/` | Dấu `/` đầu = chỉ khớp ở **gốc repo** (không khớp `tests/test-results/`). |
| `.env.*` | `*` khớp mọi ký tự → `.env.local`, `.env.staging`… |
| `!.env.example` | `!` = **ngoại lệ**: vẫn theo dõi file này dù khớp quy tắc trước. Thứ tự quan trọng: `!` phải đứng **sau**. |
| `*.log` | Mọi file đuôi `.log`. |
| `.vscode/*` + `!.vscode/extensions.json` | Bỏ qua nội dung thư mục, trừ file gợi ý extension cho team. (Phải dùng `.vscode/*` chứ không phải `.vscode/`, vì Git không xét ngoại lệ bên trong thư mục đã bị bỏ qua hẳn.) |

- `git check-ignore -v <path>` — cho biết **dòng nào** trong `.gitignore` khớp với file (dạng `file:dòng:mẫu<TAB>đường dẫn`).
  Với `-v`, quy tắc phủ định cũng được in: `!.env.example` nghĩa là file này **KHÔNG** bị ignore (sẽ được commit).
  File không khớp quy tắc nào thì không in gì.
- `git status --short` — `??` = untracked. `.env` **không** xuất hiện → đã bị chặn đúng.

> Bonus cho team Windows + Mac/Linux: thêm file `.gitattributes` với dòng `* text=auto eol=lf` để tránh diff
> "toàn bộ file thay đổi" chỉ vì ký tự xuống dòng CRLF/LF. *Normalize line endings for cross-OS teams.*

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Vì sao từng mục trong `.gitignore` quan trọng với Playwright:

| Mục | Chứa gì | Rủi ro nếu commit |
|---|---|---|
| `node_modules/` | Hàng chục nghìn file thư viện, ~hàng trăm MB | Repo phình to, clone chậm, conflict vô nghĩa. Cài lại bằng `npm ci` từ `package-lock.json`. |
| `.env` | `CRM_USER`, `CRM_PASSWORD`, token API Book | **Lộ tài khoản** cho bất kỳ ai xem repo. |
| `playwright-report/` | HTML report, có thể kèm trace/screenshot | Ảnh chụp màn hình dữ liệu khách hàng; file lớn. |
| `test-results/` | trace.zip, video, screenshot của test fail | Trace ghi lại **request/response, cookie, nội dung đã gõ** (kể cả mật khẩu). |
| `playwright/.auth/` | File storageState (cookie/token đăng nhập) | Ai có file này = đăng nhập được **mà không cần mật khẩu**. |
| `allure-results/`, `allure-report/` | Kết quả Allure | Sinh lại được; có thể chứa attachment nhạy cảm. |

`.env.example` — file mẫu **được commit** để đồng đội biết cần biến nào / template committed for teammates:

```dotenv
# Copy file này thành .env rồi điền giá trị thật. KHÔNG commit .env
# Copy to .env and fill real values. NEVER commit .env
CRM_URL=https://crm.anhtester.com
CRM_USER=
CRM_PASSWORD=
BOOK_URL=https://book.anhtester.com
BOOK_USER_EMAIL=
BOOK_USER_PASSWORD=
```

Người mới clone repo về chỉ cần:

```powershell
Copy-Item .env.example .env
code .env      # điền giá trị thật / fill in real values
```

`playwright.config.ts` đọc `.env` (dùng gói `dotenv`) và test đọc qua `process.env`:

```ts
// playwright.config.ts (trích / excerpt)
import { defineConfig } from '@playwright/test';
import 'dotenv/config';

export default defineConfig({
  use: { baseURL: process.env.CRM_URL ?? 'https://crm.anhtester.com', trace: 'on-first-retry' },
});
```

Global setup lưu trạng thái đăng nhập vào thư mục đã bị ignore:

```ts
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

const authFile = 'playwright/.auth/admin.json'; // nằm trong .gitignore → không bao giờ bị commit

setup('đăng nhập admin / authenticate admin', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await expect(page).toHaveTitle(/Dashboard/);
  await page.context().storageState({ path: authFile });
});
```

**❌ Chưa tốt / Bad**

```powershell
npm init playwright@latest
git init
git add .                       # ❌ chưa có .gitignore đúng → add cả .env, node_modules
git commit -m "first commit"
```

```gitignore
# ❌ .gitignore thiếu
node_modules
```

**✅ Tốt / Good**

```powershell
git init
code .gitignore                 # ✅ viết đầy đủ trước
git status --short              # ✅ nhìn kỹ: không thấy .env, node_modules, test-results
git add .gitignore .env.example package.json package-lock.json playwright.config.ts pages tests
git commit -m "chore: init Playwright project with gitignore"
```

Vì sao: commit đầu tiên là nền móng; một khi `.env` đã vào lịch sử thì dù xoá ở commit sau vẫn lấy lại được
bằng `git show <hash>:.env`. Phải **xem `git status` trước khi add**.

### 2.4 Best Practices

**Lỗi thường gặp / Beginner mistakes**

1. **Thêm `.env` vào `.gitignore` sau khi đã commit** → Git vẫn theo dõi.

   ```powershell
   git rm --cached .env                 # ngừng theo dõi, GIỮ file trên ổ đĩa
   git commit -m "chore: stop tracking .env"
   ```
   ```
   rm '.env'
   [main 5d1e2f3] chore: stop tracking .env
    1 file changed, 2 deletions(-)
    delete mode 100644 .env
   ```
   ⚠️ Mật khẩu **vẫn còn trong commit cũ** → nếu đã push: **đổi mật khẩu/thu hồi token ngay** (xem `phong-van.md`, tình huống 1).

2. **Viết `.env.example` có giá trị thật** → cũng lộ. Chỉ để trống hoặc giá trị giả.
3. **`user.email` sai** → commit không gắn với tài khoản GitHub (avatar xám). Sửa config; commit cũ giữ nguyên.
4. **Tạo `.gitignore` bằng Notepad** thành `.gitignore.txt` → không có tác dụng. Dùng VS Code hoặc bật "File name extensions" trong Explorer.
5. **Ignore cả `package-lock.json`** → CI cài phiên bản khác máy em → "chạy máy em thì pass". Lock file **phải commit**.

**Senior để ý gì / Senior concerns**

- Bật **secret scanning + push protection** trên GitHub (Settings → Code security) để GitHub chặn push có token.
- Có thể thêm **pre-commit hook** (ví dụ `husky` + `gitleaks`) để quét secret trước khi commit.
- Giữ `.gitignore` theo nhóm có comment; review `.gitignore` như review code.
- Không ignore quá tay (ví dụ `*.json`) — sẽ bỏ sót file test data cần thiết. Ignore **có mục đích**.

---

## 3. Lưu thay đổi ở máy / Saving changes locally

### 3.1 Kiến thức nền tảng / Foundations

Git có **ba khu vực** / three areas:

| Khu vực / Area | Tiếng Việt | Ví dụ đời thường |
|---|---|---|
| **Working directory** (working tree) | Thư mục làm việc — file em đang sửa | Bàn làm việc bừa bộn |
| **Staging area** (index) | Khu chuẩn bị — những thay đổi sẽ vào commit kế tiếp | Đồ đã xếp vào khung ảnh, chuẩn bị chụp |
| **Repository** (`.git`, HEAD) | Lịch sử đã commit | Album ảnh đã chụp |

Trạng thái file / File states: **untracked** (mới, Git chưa biết) → **staged** → **committed (unmodified)** →
**modified** → staged → …

Các lệnh của phần này / Commands in this section:

| Lệnh | Làm gì | Ẩn dụ |
|---|---|---|
| `git status` | Xem file nào đang ở trạng thái nào | Nhìn quanh bàn |
| `git add` | Đưa thay đổi vào staging | Xếp đồ vào khung |
| `git commit` | Chụp ảnh staging thành một commit | Bấm máy |
| `git log` | Xem lịch sử commit | Lật album |
| `git diff` | Xem **chính xác dòng nào** thay đổi | So 2 bức ảnh |
| `git restore` | Bỏ thay đổi / bỏ khỏi staging | Dọn bàn về như ảnh cũ |

**Vì sao cần staging?** Em sửa 3 file nhưng chỉ 2 file thuộc cùng một ý (ví dụ: sửa locator `CustomersPage` +
test tương ứng), file thứ 3 là thử nghiệm dở. Staging cho phép commit **từng ý riêng** → lịch sử dễ đọc,
dễ revert. *Staging lets you craft focused commits.*

| Dễ nhầm | Phân biệt |
|---|---|
| `git diff` vs `git diff --staged` | `diff`: working ↔ staging (chưa add). `--staged`: staging ↔ HEAD (đã add, sắp commit). |
| `git restore <file>` vs `git restore --staged <file>` | Không có `--staged`: **vứt bỏ** thay đổi trong file (mất luôn!). Có `--staged`: chỉ đưa ra khỏi staging, **giữ** thay đổi. |
| `git restore` vs `git checkout` | `checkout` là lệnh cũ làm nhiều việc. Git ≥ 2.23 tách thành `git switch` (đổi branch) và `git restore` (khôi phục file) — rõ ràng hơn. |
| `git revert` vs `git reset` | `revert` tạo commit mới **đảo ngược** commit cũ (an toàn khi đã push). `reset` **dời branch về quá khứ** (viết lại lịch sử — chỉ dùng cho commit chưa push). |

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

```
git status [-s]
git add <file|thư mục|.> | git add -p
git commit -m "<type>(<scope>): <mô tả>"
git log [--oneline] [--graph] [-n] [-- <path>]
git diff [--staged] [<path>]
git restore [--staged] [--source=<commit>] <path>
```

#### Ví dụ 1 (đơn giản) — Commit đầu tiên / The first commit

```powershell
git status
```
```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .env.example
        .gitignore
        package-lock.json
        package.json
        pages/
        playwright.config.ts
        tests/

nothing added to commit but untracked files present (use "git add" to track)
```

```powershell
git add .
git status -s
git commit -m "chore: init Playwright project"
```
```
A  .env.example
A  .gitignore
A  package-lock.json
A  package.json
A  pages/LoginPage.ts
A  playwright.config.ts
A  tests/login.spec.ts
[main (root-commit) 1a2b3c4] chore: init Playwright project
 7 files changed, 312 insertions(+)
 create mode 100644 .env.example
 create mode 100644 .gitignore
 ...
```

1. `git status` — branch `main`, chưa có commit; liệt kê file untracked. **Không có `.env`, `node_modules`** → `.gitignore` hoạt động.
2. `git add .` — stage **mọi** thay đổi trong thư mục hiện tại (an toàn vì đã kiểm tra status).
3. `git status -s` — dạng ngắn: cột trái `A` = added vào staging.
4. `git commit -m` — tạo commit; `root-commit` = commit đầu tiên; `1a2b3c4` = hash rút gọn.

#### Ví dụ 2 (trung bình) — Sửa, xem diff, commit có chọn lọc / Edit, diff, selective commit

Em đổi locator trong `pages/LoginPage.ts` và sửa tạm `playwright.config.ts` để debug:

```powershell
git status -s
git diff pages/LoginPage.ts
```
```
 M pages/LoginPage.ts
 M playwright.config.ts
diff --git a/pages/LoginPage.ts b/pages/LoginPage.ts
index 3f2a1b0..8c9d4e2 100644
--- a/pages/LoginPage.ts
+++ b/pages/LoginPage.ts
@@ -11,7 +11,7 @@ export class LoginPage {
     this.page = page;
     this.emailInput = page.getByLabel('Email Address');
     this.passwordInput = page.getByLabel('Password');
-    this.loginButton = page.locator('button');
+    this.loginButton = page.getByRole('button', { name: 'Login' });
   }
```

| Dòng output | Ý nghĩa |
|---|---|
| ` M` (M ở cột phải) | Modified trong working directory, **chưa** stage. |
| `--- a/...` / `+++ b/...` | `a` = phiên bản cũ, `b` = phiên bản mới. |
| `@@ -11,7 +11,7 @@` | Đoạn (hunk) bắt đầu ở dòng 11, dài 7 dòng, ở cả bản cũ và mới. |
| `-` / `+` | Dòng bị xoá / dòng được thêm. Dòng không dấu = ngữ cảnh. |

```powershell
git add pages/LoginPage.ts                # chỉ stage file Page Object
git diff --staged --stat
git commit -m "refactor(login): use role locator for Login button"
git restore playwright.config.ts          # vứt bỏ sửa tạm để debug
git status
```
```
 pages/LoginPage.ts | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
[main 7e8f9a0] refactor(login): use role locator for Login button
 1 file changed, 1 insertion(+), 1 deletion(-)
On branch main
nothing to commit, working tree clean
```

1. `git add <file>` — chỉ stage đúng file liên quan.
2. `git diff --staged --stat` — tóm tắt những gì **sẽ** được commit (1 dòng thêm, 1 dòng xoá).
3. `git commit -m` — commit có message theo chuẩn (xem 3.3).
4. `git restore playwright.config.ts` — **huỷ** thay đổi tạm (không thể lấy lại, vì chưa từng commit).
5. `working tree clean` — không còn gì thay đổi.

#### Ví dụ 3 (nâng cao) — Điều tra lịch sử và khôi phục / Investigate history and recover

```powershell
git log --oneline --graph -5
git log --oneline -- pages/LoginPage.ts          # lịch sử của 1 file
git log -S "locator('button')" --oneline          # commit nào thêm/xoá chuỗi này
git show 7e8f9a0 --stat                            # chi tiết 1 commit
git restore --source=1a2b3c4 pages/LoginPage.ts    # lấy file về như ở commit cũ
git diff --stat
git restore pages/LoginPage.ts                     # đổi ý: về lại như HEAD
```
```
* 7e8f9a0 (HEAD -> main) refactor(login): use role locator for Login button
* 1a2b3c4 chore: init Playwright project
7e8f9a0 refactor(login): use role locator for Login button
1a2b3c4 chore: init Playwright project
7e8f9a0 refactor(login): use role locator for Login button
1a2b3c4 chore: init Playwright project
commit 7e8f9a0c1d...
Author: Nguyen Van A <nguyenvana@users.noreply.github.com>
Date:   Fri Nov 27 09:30:12 2026 +0700

    refactor(login): use role locator for Login button

 pages/LoginPage.ts | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
 pages/LoginPage.ts | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

| Lệnh | Giải thích |
|---|---|
| `--graph -5` | Vẽ cây, 5 commit gần nhất. |
| `-- pages/LoginPage.ts` | `--` ngăn cách option với đường dẫn; chỉ commit chạm file này. |
| `-S "<chuỗi>"` | "Pickaxe": tìm commit làm **thay đổi số lần xuất hiện** chuỗi — cực hữu ích khi tìm "ai đổi selector". |
| `git show <hash> --stat` | Thông tin tác giả, ngày, message, file thay đổi. |
| `restore --source=<hash>` | Ghi đè file trong working directory bằng phiên bản ở commit chỉ định (chưa stage). |
| `git restore <file>` | Về lại như HEAD. |

Một số lệnh "cứu hộ" khác / More rescue commands:

```powershell
git commit --amend -m "refactor(login): use getByRole for Login button"  # sửa message commit CUỐI (chưa push)
git restore --staged tests/login.spec.ts   # lỡ add, bỏ ra khỏi staging (giữ thay đổi)
git revert 7e8f9a0                          # tạo commit đảo ngược (an toàn kể cả đã push)
git stash push -m "wip customers"           # cất tạm thay đổi dở dang
git stash pop                               # lấy lại
```

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Quy ước commit message / Commit conventions** — team thường theo **Conventional Commits**:

```
<type>(<scope>): <mô tả ngắn, thì hiện tại, ≤ 72 ký tự>

[thân: vì sao thay đổi / why]

[footer: Refs #123]
```

| type | Dùng khi (trong project test) | Ví dụ |
|---|---|---|
| `test` | Thêm/sửa test case | `test(customers): add search by company name` |
| `feat` | Thêm khả năng mới cho framework (fixture, helper, POM mới) | `feat(pom): add CustomersPage with create/search` |
| `fix` | Sửa test hỏng / locator sai / flaky | `fix(login): wait for Dashboard title instead of timeout` |
| `refactor` | Tái cấu trúc, không đổi hành vi | `refactor(pom): extract login into fixture` |
| `chore` | Cấu hình, dependency, `.gitignore` | `chore: bump @playwright/test` |
| `ci` | Workflow GitHub Actions | `ci: upload HTML report as artifact` |
| `docs` | README, hướng dẫn | `docs: explain .env setup` |

Ví dụ một ngày làm việc: thêm `CustomersPage` và test tạo khách hàng trên CRM.

```ts
// pages/CustomersPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class CustomersPage {
  readonly page: Page;
  readonly newCustomerLink: Locator;
  readonly companyInput: Locator;
  readonly saveButton: Locator;
  readonly searchBox: Locator;

  constructor(page: Page) {
    this.page = page;
    this.newCustomerLink = page.getByRole('link', { name: 'New Customer' });
    this.companyInput = page.locator('#company');
    this.saveButton = page.getByRole('button', { name: 'Save' }).first();
    this.searchBox = page.locator('input[type="search"][aria-controls="clients"]');
  }

  async goto() {
    await this.page.goto('/admin/clients');
  }

  async create(company: string) {
    await this.newCustomerLink.click();
    await this.companyInput.fill(company);
    await this.saveButton.click();
  }

  async search(text: string) {
    await this.goto();
    await this.searchBox.fill(text);
    await expect(this.page.locator('#clients')).toContainText(text);
  }
}
```

Commit **từng ý** thay vì một commit khổng lồ / atomic commits:

```powershell
git add pages/CustomersPage.ts
git commit -m "feat(pom): add CustomersPage with create and search"
git add tests/customers.spec.ts
git commit -m "test(customers): create customer with unique company name"
git log --oneline -3
```
```
c4d5e6f (HEAD -> main) test(customers): create customer with unique company name
b3c4d5e feat(pom): add CustomersPage with create and search
7e8f9a0 refactor(login): use role locator for Login button
```

**❌ Chưa tốt / Bad**

```powershell
git add .
git commit -m "update"
# commit này gồm: 2 Page Object, 5 test, sửa config, test-results/ (do .gitignore thiếu), console.log debug
```

**✅ Tốt / Good**

```powershell
git status -s           # 1. nhìn trước
git diff                # 2. đọc lại thay đổi, xoá console.log/test.only
git add -p tests/customers.spec.ts   # 3. chọn từng đoạn (y/n) nếu file có nhiều ý
git commit -m "test(customers): search returns newly created company"
```

Vì sao: commit nhỏ, message rõ → reviewer đọc nhanh; khi test fail sau này, `git log` cho biết ngay commit
nào đụng tới `CustomersPage`; `git revert` một commit nhỏ không kéo theo thay đổi khác.

### 3.4 Best Practices

**Lỗi thường gặp / Beginner mistakes**

| ❌ Sai | Hậu quả | ✅ Sửa |
|---|---|---|
| `git commit -m "fix"` | Không ai hiểu đã sửa gì. | `fix(customers): use #company id because label is not linked` |
| Commit kèm `test.only(...)` | CI chỉ chạy 1 test, phần còn lại bị bỏ qua âm thầm. | `git diff --staged` trước commit; bật `forbidOnly: !!process.env.CI` trong config. |
| `git restore <file>` khi muốn bỏ khỏi staging | **Mất** thay đổi chưa commit. | Dùng `git restore --staged <file>`. |
| `git commit -am "..."` với file mới | `-a` chỉ tự add file **đã được theo dõi**; file mới bị bỏ sót. | `git add <file mới>` trước. |
| `git reset --hard` / `git push --force` khi chưa hiểu | Mất commit, ghi đè lịch sử đồng đội. | Dùng `git revert`; nếu buộc phải force thì `--force-with-lease`. |
| Quên `git status` trước `git add .` | Add nhầm trace, video, `.env.local`. | Thói quen: **status → diff → add → diff --staged → commit**. |

Cứu commit "biến mất" / Recover a "lost" commit:

```powershell
git reflog -5
```
```
c4d5e6f (HEAD -> main) HEAD@{0}: reset: moving to HEAD~1
d9e0f1a HEAD@{1}: commit: test(customers): delete customer after test
...
```
```powershell
git branch rescue d9e0f1a   # tạo branch trỏ vào commit tưởng đã mất
```

**Senior để ý gì / Senior concerns**

- Commit **build được và test pass** (không commit code đỏ lên `main`).
- Message giải thích **vì sao** (why), diff đã cho biết **cái gì** (what).
- Không commit file sinh tự động (report, trace) — thứ đó thuộc **artifact** của CI.
- Dùng `git log -S`, `git blame pages/CustomersPage.ts` để điều tra flaky test: "selector này đổi khi nào, theo ticket nào".

---

## 4. Đưa code lên GitHub / Pushing code to GitHub

### 4.1 Kiến thức nền tảng / Foundations

| Lệnh | Làm gì | English |
|---|---|---|
| `git remote add origin <url>` | Khai báo địa chỉ repo trên GitHub, đặt tên `origin` | Register a remote |
| `git push` | Gửi commit từ máy lên remote | Upload commits |
| `git fetch` | Tải commit mới từ remote về, **chưa** gộp vào branch em | Download only |
| `git pull` | `fetch` + gộp (merge hoặc rebase) vào branch hiện tại | Download + integrate |
| `git clone <url>` | Tải toàn bộ repo về lần đầu (tự tạo remote `origin`) | Copy a repo locally |

**Đăng nhập an toàn / Authenticating safely** — GitHub **không nhận mật khẩu tài khoản** khi push qua Git
(từ 2021). Có hai cách được khuyến nghị / Two recommended ways:

| | **HTTPS + Git Credential Manager (GCM)** | **SSH key** |
|---|---|---|
| URL remote | `https://github.com/<user>/<repo>.git` | `git@github.com:<user>/<repo>.git` |
| Đăng nhập | Lần push đầu, GCM mở trình duyệt → đăng nhập GitHub (hỗ trợ 2FA) → token được lưu **mã hoá** trong Windows Credential Manager | Tạo cặp khoá: khoá **công khai** (`.pub`) dán lên GitHub, khoá **bí mật** ở lại máy (có passphrase) |
| Ưu điểm | Dễ nhất cho người mới; Git for Windows có sẵn GCM; qua được proxy công ty (cổng 443) | Không phải đăng nhập lại; chuẩn trên Linux/Mac/server |
| Lưu ý | Thu hồi tại GitHub → Settings → Applications | Cổng 22 có thể bị chặn ở mạng công ty → dùng `ssh.github.com` cổng 443 |

**❌ Tuyệt đối không / Never**:

```powershell
# ❌ token nằm trong URL → lưu vào .git/config, lịch sử PowerShell, log CI
git remote add origin https://ghp_xxxxxxxxxxxxxxxx@github.com/user/repo.git
# ❌ token trong file .env được commit, trong README, trong script .ps1, trong ảnh chụp màn hình
```

Nếu bắt buộc dùng Personal Access Token (PAT) — ví dụ máy không có trình duyệt — hãy tạo **fine-grained
token** (chỉ repo cần thiết, quyền tối thiểu, có hạn dùng) và **dán vào ô hỏi mật khẩu** khi Git hỏi; GCM sẽ cất
an toàn. *If you must use a PAT, paste it only when prompted; never put it in URLs or files.*

| Dễ nhầm | Phân biệt |
|---|---|
| `fetch` vs `pull` | `fetch` an toàn, chỉ cập nhật `origin/main`. `pull` thay đổi branch hiện tại của em (có thể sinh conflict). |
| `clone` vs `pull` | `clone` một lần đầu tiên; `pull` hằng ngày để cập nhật. |
| `clone` vs "Download ZIP" | ZIP không có `.git` → không có lịch sử, không push được. |
| `origin` vs `upstream` | `origin` = repo của em (hoặc fork của em). `upstream` = repo gốc khi em fork. |
| Public vs Private repo | Repo test của công ty → **Private**. Public = cả thế giới đọc được, kể cả lịch sử. |

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — Đẩy repo lần đầu qua HTTPS + GCM / First push via HTTPS

Trên GitHub: **New repository** → tên `playwright-crm-tests` → **Private** → **không** tick "Add a README"
(repo rỗng để tránh lịch sử khác nhau).

```powershell
git remote add origin https://github.com/nguyenvana/playwright-crm-tests.git
git remote -v
git push -u origin main
```
```
origin  https://github.com/nguyenvana/playwright-crm-tests.git (fetch)
origin  https://github.com/nguyenvana/playwright-crm-tests.git (push)
info: please complete authentication in your browser...
Enumerating objects: 15, done.
Counting objects: 100% (15/15), done.
Delta compression using up to 8 threads
Compressing objects: 100% (11/11), done.
Writing objects: 100% (15/15), 4.12 KiB | 1.03 MiB/s, done.
Total 15 (delta 2), reused 0 (delta 0), pack-reused 0
To https://github.com/nguyenvana/playwright-crm-tests.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

1. `git remote add origin <url>` — đặt tên `origin` cho địa chỉ GitHub.
2. `git remote -v` — kiểm tra URL (không được chứa token!).
3. `git push -u origin main` — đẩy branch `main` lên `origin`; `-u` (`--set-upstream`) ghi nhớ liên kết → lần sau chỉ cần `git push` / `git pull`.
4. `please complete authentication in your browser` — GCM mở trình duyệt; đăng nhập 1 lần, lần sau tự động.
5. `* [new branch] main -> main` — branch mới được tạo trên GitHub.

#### Ví dụ 2 (trung bình) — Dùng SSH key / Using an SSH key

```powershell
ssh-keygen -t ed25519 -C "nguyenvana@users.noreply.github.com"
# Enter file: (Enter để dùng mặc định) ; Enter passphrase: (nên đặt)

# Bật ssh-agent (PowerShell chạy "Run as Administrator", làm 1 lần)
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent

ssh-add $env:USERPROFILE\.ssh\id_ed25519
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard   # copy KHOÁ CÔNG KHAI
# GitHub → Settings → SSH and GPG keys → New SSH key → dán

ssh -T git@github.com
git remote set-url origin git@github.com:nguyenvana/playwright-crm-tests.git
git push
```
```
Generating public/private ed25519 key pair.
Your identification has been saved in C:\Users\nguyenvana/.ssh/id_ed25519
Your public key has been saved in C:\Users\nguyenvana/.ssh/id_ed25519.pub
Identity added: C:\Users\nguyenvana/.ssh/id_ed25519 (nguyenvana@users.noreply.github.com)
Hi nguyenvana! You've successfully authenticated, but GitHub does not provide shell access.
Everything up-to-date
```

| Dòng | Giải thích |
|---|---|
| `ssh-keygen -t ed25519 -C` | Tạo cặp khoá thuật toán Ed25519 (khuyến nghị); `-C` là nhãn chú thích. |
| `Set-Service`/`Start-Service ssh-agent` | Dịch vụ giữ khoá đã mở khoá trong bộ nhớ → không phải gõ passphrase mỗi lần. |
| `ssh-add` | Nạp khoá bí mật vào agent. |
| `id_ed25519.pub \| Set-Clipboard` | Chỉ copy file **`.pub`**. File không đuôi `id_ed25519` là **bí mật**, không bao giờ gửi ai. |
| `ssh -T git@github.com` | Kiểm tra kết nối; thấy `Hi <user>!` là thành công. |
| `git remote set-url` | Đổi remote từ HTTPS sang SSH. |

Mạng công ty chặn cổng 22? Tạo file `$env:USERPROFILE\.ssh\config`:

```
Host github.com
  HostName ssh.github.com
  Port 443
  User git
```

#### Ví dụ 3 (nâng cao) — Clone, pull và xử lý "push bị từ chối" / Clone, pull, rejected push

Đồng nghiệp B clone repo về máy mới:

```powershell
Set-Location C:\code
git clone https://github.com/nguyenvana/playwright-crm-tests.git
Set-Location playwright-crm-tests
Copy-Item .env.example .env       # điền tài khoản thật vào .env
npm ci
```
```
Cloning into 'playwright-crm-tests'...
remote: Enumerating objects: 15, done.
Receiving objects: 100% (15/15), done.
Resolving deltas: 100% (2/2), done.
added 5 packages, and audited 6 packages in 3s
```

Trong lúc đó A đã push commit mới; B cũng commit rồi push:

```powershell
git push
```
```
To https://github.com/nguyenvana/playwright-crm-tests.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/nguyenvana/playwright-crm-tests.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. ...
```

```powershell
git fetch origin
git log --oneline main..origin/main       # commit có trên GitHub mà mình chưa có
git pull                                   # fetch + merge
git push
```
```
e1f2a3b (origin/main) test(login): add invalid password case
Merge made by the 'ort' strategy.
 tests/login.spec.ts | 12 ++++++++++++
 1 file changed, 12 insertions(+)
To https://github.com/nguyenvana/playwright-crm-tests.git
   e1f2a3b..f4a5b6c  main -> main
```

1. `git clone` — tải repo + lịch sử, tự cấu hình `origin` và branch `main` theo dõi `origin/main`.
2. `Copy-Item .env.example .env` + `npm ci` — **`.env` và `node_modules` không có trong repo** (đúng thiết kế), phải tự tạo/cài.
3. `! [rejected] (fetch first)` — GitHub có commit mà máy B chưa có; Git **không cho ghi đè**. Đây là cơ chế bảo vệ, **không** phải lỗi cần `--force`.
4. `git log main..origin/main` — xem trước những commit sắp nhận về.
5. `git pull` — gộp; nếu cùng sửa một chỗ sẽ có conflict (phần 5).
6. `git push` — giờ thành công.

### 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Trên GitHub, secret cho CI **không** để trong code mà trong **Settings → Secrets and variables → Actions**:
tạo `CRM_USER`, `CRM_PASSWORD`. Workflow đọc chúng thành biến môi trường — cùng tên với `.env` ở máy, nên
test code (`process.env.CRM_USER`) không cần thay đổi.

```yaml
# .github/workflows/playwright.yml
name: Playwright Tests
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    timeout-minutes: 30
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4          # có thể đã có major mới hơn / check latest major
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

| Phần | Giải thích |
|---|---|
| `on: push / pull_request` | Chạy khi push lên `main` và khi có PR vào `main`. |
| `actions/checkout` | **Clone** repo vào máy CI — vì vậy code phải ở trên GitHub. |
| `npm ci` | Cài đúng phiên bản trong `package-lock.json` (lý do phải commit lock file, không commit `node_modules`). |
| `secrets.CRM_USER` | Lấy secret đã cấu hình; GitHub tự che (`***`) nếu nó xuất hiện trong log. |
| `upload-artifact` | Report là **artifact** tải về từ trang Actions, **không** commit vào repo. |

**❌ Chưa tốt / Bad**

```ts
// tests/login.spec.ts
await loginPage.login('admin@company.vn', 'P@ssw0rd!');   // ❌ push lên GitHub = lộ
```
```powershell
git remote add origin https://ghp_abc123...@github.com/team/playwright-crm-tests.git   # ❌ token trong URL
git add playwright-report test-results; git commit -m "add report"                      # ❌
```

**✅ Tốt / Good**

```ts
await loginPage.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
```
```powershell
git remote add origin https://github.com/team/playwright-crm-tests.git   # ✅ GCM lo đăng nhập
# ✅ report đi qua upload-artifact của CI
```

Vì sao: repo có thể bị fork, clone, chia sẻ, chuyển public; mọi thứ trong lịch sử coi như **công khai mãi mãi**.
Secret ở GitHub Secrets / `.env` có thể **xoay vòng (rotate)** mà không cần sửa code.

### 4.4 Best Practices

**Lỗi thường gặp / Beginner mistakes**

| ❌ Sai | ✅ Sửa |
|---|---|
| Tick "Add README" khi tạo repo rồi push repo có sẵn → `rejected` / `refusing to merge unrelated histories`. | Tạo repo rỗng; hoặc `git pull origin main --allow-unrelated-histories` một lần rồi push. |
| `git push --force` khi bị rejected. | `git pull` rồi push. Chỉ force trên branch **của riêng mình**, và dùng `--force-with-lease`. |
| `remote: Support for password authentication was removed` | Không gõ mật khẩu GitHub; dùng GCM (trình duyệt) hoặc PAT/SSH. |
| `Permission denied (publickey)` | Chưa thêm `.pub` lên GitHub, hoặc agent chưa nạp khoá: `ssh-add -l`, `ssh -T git@github.com`. |
| Lưu nhầm tài khoản trong GCM | Windows → Credential Manager → Windows Credentials → xoá mục `git:https://github.com`, push lại. |
| Làm việc cả tuần không push | Push mỗi ngày (lên branch riêng) — máy hỏng không mất việc. |

**Senior để ý gì / Senior concerns**

- Repo test của công ty để **Private**, phân quyền theo team; dùng **fine-grained PAT** có hạn dùng nếu buộc phải dùng token.
- Bật **2FA** cho tài khoản GitHub, bật **secret scanning push protection**.
- `git pull` mỗi sáng trước khi bắt đầu; `git fetch` + `git log ..origin/main` trước khi merge để tránh bất ngờ.
- Repo mới clone phải chạy được trong vài lệnh: `git clone` → `Copy-Item .env.example .env` → `npm ci` →
  `npx playwright install` → `npx playwright test`. Viết điều này vào README của repo.

---

## 5. Branch, Pull Request và Merge Conflict

### 5.1 Kiến thức nền tảng / Foundations

- **Branch**: "vũ trụ song song" để làm việc mà không ảnh hưởng `main`. Ví dụ: em viết test cho trang
  Customers trên `test/customers-search`, đồng nghiệp sửa `LoginPage` trên `fix/login-locator`; `main` luôn
  ổn định để CI chạy hằng đêm. *A branch isolates work until it is ready.*
- **Pull Request (PR)**: trên GitHub, em xin gộp branch vào `main`. PR là nơi **CI chạy test**, đồng nghiệp
  **review từng dòng**, thảo luận, rồi **merge**. *A PR is a reviewed, CI-checked request to merge.*
- **Merge**: Git gộp hai nhánh. Nếu hai bên sửa **khác chỗ**, Git tự gộp. Nếu sửa **cùng dòng** của cùng file
  theo hai cách khác nhau, Git không đoán được → **Merge Conflict** → con người quyết định.
  *A conflict happens when both sides change the same lines differently.*

```
main:              A───B───────────E (merge)
                        \         /
test/customers:          C───D───┘
```

| Dễ nhầm | Phân biệt |
|---|---|
| `git switch` vs `git checkout` | `switch` chỉ để đổi/tạo branch (mới, rõ ràng). `checkout` cũ, đa năng. |
| Merge vs Rebase | **Merge** tạo commit gộp, giữ nguyên lịch sử. **Rebase** "chép lại" commit của em lên đầu `main` → lịch sử thẳng, nhưng **đổi hash** → không rebase branch người khác đang dùng chung. |
| Merge commit / Squash and merge / Rebase and merge (nút trên GitHub) | Squash: gộp mọi commit của PR thành 1 commit trên `main` (lịch sử gọn, phổ biến cho repo test). |
| Conflict vs lỗi | Conflict **không phải lỗi**, là Git hỏi ý kiến em. |
| Fork vs Branch | Fork = bản sao **cả repo** sang tài khoản em (khi không có quyền push). Branch = nhánh **trong** repo. |

Quy ước tên branch / Branch naming: `test/customers-search`, `fix/login-locator`, `feat/auth-fixture`,
`ci/upload-report`, có thể thêm mã ticket: `test/CRM-123-customer-search`.

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

```
git branch                      # liệt kê
git switch -c <tên>             # tạo + chuyển sang
git switch <tên>                # chuyển sang branch có sẵn
git merge <branch>              # gộp <branch> vào branch hiện tại
git branch -d <tên>             # xoá branch đã merge
git push -u origin <tên>        # đẩy branch lên GitHub
git merge --abort               # huỷ một lần merge đang conflict
```

#### Ví dụ 1 (đơn giản) — Tạo branch, commit, merge không conflict / Branch and fast-forward merge

```powershell
git switch -c test/login-invalid
# ... thêm test sai mật khẩu vào tests/login.spec.ts ...
git add tests/login.spec.ts
git commit -m "test(login): show error on wrong password"
git switch main
git merge test/login-invalid
git branch -d test/login-invalid
```
```
Switched to a new branch 'test/login-invalid'
[test/login-invalid 2b3c4d5] test(login): show error on wrong password
 1 file changed, 10 insertions(+)
Switched to branch 'main'
Updating c4d5e6f..2b3c4d5
Fast-forward
 tests/login.spec.ts | 10 ++++++++++
 1 file changed, 10 insertions(+)
Deleted branch test/login-invalid (was 2b3c4d5).
```

1. `git switch -c` — tạo branch mới từ vị trí hiện tại và chuyển sang.
2. Commit trên branch → `main` chưa bị ảnh hưởng.
3. `git switch main` — quay về `main`.
4. `git merge` — `main` không có commit mới nào → **Fast-forward**: Git chỉ "kéo" con trỏ `main` lên, không cần commit gộp.
5. `git branch -d` — xoá branch đã gộp (an toàn: `-d` từ chối xoá nếu chưa merge; `-D` là xoá cưỡng bức).

#### Ví dụ 2 (trung bình) — Quy trình Pull Request / Pull Request workflow

```powershell
git switch main
git pull                                       # luôn bắt đầu từ main mới nhất
git switch -c test/customers-search
# ... viết tests/customers.spec.ts ...
npx playwright test tests/customers.spec.ts    # chạy pass ở máy trước
git add tests/customers.spec.ts
git commit -m "test(customers): search finds newly created company"
git push -u origin test/customers-search
```
```
Already up to date.
Switched to a new branch 'test/customers-search'
  1 passed (8.2s)
[test/customers-search 6c7d8e9] test(customers): search finds newly created company
 1 file changed, 24 insertions(+)
remote:
remote: Create a pull request for 'test/customers-search' on GitHub by visiting:
remote:      https://github.com/nguyenvana/playwright-crm-tests/pull/new/test/customers-search
remote:
To https://github.com/nguyenvana/playwright-crm-tests.git
 * [new branch]      test/customers-search -> test/customers-search
branch 'test/customers-search' set up to track 'origin/test/customers-search'.
```

Mở PR: bấm link `pull/new/...` (hoặc dùng GitHub CLI nếu đã cài và `gh auth login`):

```powershell
gh pr create --base main --title "test(customers): search by company" --body "Thêm test tìm kiếm khách hàng. Dữ liệu unique + tự dọn."
gh pr checks --watch
```
```
https://github.com/nguyenvana/playwright-crm-tests/pull/7
All checks were successful
✓  Playwright Tests/test (pull_request)  2m31s
```

Vòng đời PR / PR lifecycle:

1. **Open** — mô tả: làm gì, vì sao, cách chạy, ảnh/trace nếu cần.
2. **CI checks** — workflow `playwright.yml` chạy; đỏ thì sửa, commit thêm, `git push` (PR tự cập nhật).
3. **Review** — reviewer comment từng dòng → em sửa → push tiếp.
4. **Approve + Merge** (thường **Squash and merge**) → **Delete branch**.
5. Ở máy: `git switch main; git pull; git branch -d test/customers-search`.

#### Ví dụ 3 (nâng cao) — Tạo và tự xử lý Merge Conflict / Create and resolve a conflict

```powershell
Set-Content notes.txt 'timeout=5000'
git add notes.txt; git commit -m "chore: add notes"
git switch -c branch-a
(Get-Content notes.txt) -replace 'timeout=5000', 'timeout=10000' | Set-Content notes.txt
git commit -am "chore: timeout 10s"
git switch main
(Get-Content notes.txt) -replace 'timeout=5000', 'timeout=15000' | Set-Content notes.txt
git commit -am "chore: timeout 15s"
git merge branch-a
```
```
Auto-merging notes.txt
CONFLICT (content): Merge conflict in notes.txt
Automatic merge failed; fix conflicts and then commit the result.
```

1. Tạo `notes.txt` (`timeout=5000`) và commit trên `main` — điểm xuất phát chung của hai nhánh.
2. Trên `branch-a`: `-replace` đổi thành `10000`; `commit -am` stage + commit file đã được theo dõi.
3. Trên `main`: đổi **cùng dòng** thành `15000` và commit.
4. `git merge branch-a` — hai bên sửa cùng một dòng theo hai cách → `CONFLICT (content)`.

```powershell
git status
Get-Content notes.txt
```
```
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   notes.txt

<<<<<<< HEAD
timeout=15000
=======
timeout=10000
>>>>>>> branch-a
```

| Ký hiệu | Ý nghĩa |
|---|---|
| `<<<<<<< HEAD` | Bắt đầu phần của **branch hiện tại** (main) — "current change" trong VS Code. |
| `=======` | Ranh giới hai phiên bản. |
| `>>>>>>> branch-a` | Kết thúc phần của **branch đang được gộp vào** — "incoming change". |

Xử lý: mở file, **chọn/kết hợp** nội dung đúng, **xoá cả 3 dòng đánh dấu**, rồi:

```powershell
Set-Content notes.txt 'timeout=10000'
git add notes.txt              # đánh dấu đã giải quyết / mark resolved
git commit --no-edit           # hoàn tất merge (hoặc: git merge --continue)
git log --oneline --graph -4
```
```
[main 0a1b2c3] Merge branch 'branch-a'
*   0a1b2c3 (HEAD -> main) Merge branch 'branch-a'
|\
| * 9d8e7f6 (branch-a) chore: timeout 10s
* | 5c4b3a2 chore: timeout 15s
|/
* ...
```

Lối thoát: `git merge --abort` đưa mọi thứ về như trước khi merge.

### 5.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

**Tình huống / Scenario:** `main` đang có `pages/LoginPage.ts` như mục 1.3.

- **An** (branch `fix/login-remember`) thêm checkbox "Remember me" và sửa `login()` để tick nó.
- **Bình** (branch `refactor/login-assert`) đổi `login()` để tự chờ Dashboard và đổi locator nút Login.
- PR của Bình merge vào `main` trước. PR của An báo: **"This branch has conflicts that must be resolved"**.

An cập nhật branch của mình với `main` mới nhất:

```powershell
git switch fix/login-remember
git fetch origin
git merge origin/main
```
```
Auto-merging pages/LoginPage.ts
CONFLICT (content): Merge conflict in pages/LoginPage.ts
Automatic merge failed; fix conflicts and then commit the result.
```

Nội dung file lúc conflict / File content during conflict:

```ts
// pages/LoginPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;
<<<<<<< HEAD
  readonly rememberMe: Locator;
=======
>>>>>>> origin/main

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
<<<<<<< HEAD
    this.loginButton = page.getByRole('button', { name: 'Login' });
    this.rememberMe = page.getByLabel('Remember me');
=======
    this.loginButton = page.getByRole('button', { name: 'Login', exact: true });
>>>>>>> origin/main
  }

  async goto() {
    await this.page.goto('/admin/authentication');
  }

<<<<<<< HEAD
  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.rememberMe.check();
    await this.loginButton.click();
  }
=======
  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
    await expect(this.page).toHaveTitle(/Dashboard/);
  }
>>>>>>> origin/main
}
```

Phân tích từng conflict / Analyse each hunk:

| Hunk | HEAD (An) | origin/main (Bình) | Quyết định đúng |
|---|---|---|---|
| 1 — khai báo field | thêm `rememberMe` | không có | **Giữ** `rememberMe` (An cần). |
| 2 — constructor | locator `rememberMe` | `exact: true` cho nút Login | **Kết hợp cả hai**. |
| 3 — `login()` | tick Remember me | chờ Dashboard | **Kết hợp**: tick + chờ. Nhưng tick nên là **tuỳ chọn** để không đổi hành vi test khác. |

Kết quả sau khi giải quyết / Resolved file:

```ts
// pages/LoginPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;
  readonly rememberMe: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email Address');
    this.passwordInput = page.getByLabel('Password');
    this.loginButton = page.getByRole('button', { name: 'Login', exact: true });
    this.rememberMe = page.getByLabel('Remember me');
  }

  async goto() {
    await this.page.goto('/admin/authentication');
  }

  async login(email: string, password: string, options: { remember?: boolean } = {}) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    if (options.remember) {
      await this.rememberMe.check();
    }
    await this.loginButton.click();
    await expect(this.page).toHaveTitle(/Dashboard/);
  }
}
```

Hoàn tất và kiểm chứng / Finish and verify:

```powershell
Select-String -Path pages\LoginPage.ts -Pattern '^(<<<<<<<|=======|>>>>>>>)'   # phải không in gì
npx tsc --noEmit                                                                # không lỗi type
npx playwright test tests/login.spec.ts                                         # test vẫn pass
git add pages/LoginPage.ts
git commit --no-edit
git push
```
```
  3 passed (12.4s)
[fix/login-remember 3e4f5a6] Merge remote-tracking branch 'origin/main' into fix/login-remember
To https://github.com/nguyenvana/playwright-crm-tests.git
   8b9c0d1..3e4f5a6  fix/login-remember -> fix/login-remember
```

PR của An tự cập nhật, CI chạy lại, conflict biến mất → review → merge.

Trong VS Code: file conflict có nút **Accept Current / Accept Incoming / Accept Both / Compare**, và
**Resolve in Merge Editor** (3 cột). "Accept Both" chỉ **dán cả hai** — hunk 3 ở trên sẽ thành hai hàm
`login()` trùng tên → lỗi TypeScript. Luôn **đọc và sửa tay** cho đúng logic.

**❌ Chưa tốt / Bad**

```powershell
git merge origin/main
# thấy conflict → bấm "Accept Current" cho tất cả cho nhanh (mất thay đổi của Bình)
git add .; git commit -m "fix conflict"; git push
# hoặc tệ hơn: còn sót "<<<<<<< HEAD" trong file → CI lỗi biên dịch
```

**✅ Tốt / Good**

1. Đọc từng hunk, hiểu **ý định** của mỗi bên (đọc PR/commit message của Bình: `git log origin/main -3 -- pages/LoginPage.ts`).
2. Kết hợp, giữ tương thích ngược (tham số `remember` tuỳ chọn).
3. Tìm marker còn sót, chạy `tsc` + test liên quan.
4. Commit merge, push, để CI xác nhận. Hỏi lại đồng đội nếu không chắc.

### 5.4 Best Practices

**Lỗi thường gặp / Beginner mistakes**

| ❌ Sai | ✅ Sửa |
|---|---|
| Commit thẳng lên `main`. | Luôn tạo branch; bật **branch protection** cho `main`. |
| Branch sống 3 tuần, 40 file → conflict khổng lồ. | PR nhỏ (≤ ~300 dòng), merge trong 1–2 ngày; `git merge origin/main` vào branch thường xuyên. |
| Đổi branch khi còn thay đổi dở → Git từ chối hoặc mang thay đổi theo. | Commit hoặc `git stash` trước khi `git switch`. |
| Sợ conflict nên copy file của mình đè lên. | Dùng quy trình ở 5.3; bí quá thì `git merge --abort` và hỏi. |
| Rebase branch chung rồi `push --force`. | Chỉ rebase branch **của riêng em**; push bằng `--force-with-lease`. |
| Format lại cả file (Prettier) trong PR sửa 1 dòng. | Tách PR format riêng → giảm conflict cho cả team. |

**Senior để ý gì / Senior concerns**

- **Branch protection** cho `main` (Settings → Branches/Rules): bắt buộc PR, ≥ 1 approval, CI "Playwright Tests"
  phải xanh, cấm force push, (tuỳ chọn) yêu cầu branch cập nhật với `main`.
- **CODEOWNERS**: `pages/ @qa-leads` → PR sửa Page Object tự động mời lead review.
- PR template (`.github/pull_request_template.md`) nhắc: đã chạy test ở máy? dữ liệu test có dọn? có lộ secret?
- Page Object là **điểm nóng conflict** (nhiều test dùng chung) → giữ method nhỏ, một trách nhiệm; thêm tham số
  tuỳ chọn thay vì đổi chữ ký hàm; tách Page Object lớn thành component.
- Chọn chiến lược merge thống nhất (thường **Squash and merge** cho repo test) và cấu hình trên GitHub.

---

## 6. Tổng kết và bảng lệnh nhanh / Summary & cheat sheet

| Mục đích / Goal | Lệnh / Command |
|---|---|
| Cấu hình một lần | `git config --global user.name "..."`, `user.email`, `init.defaultBranch main` |
| Tạo repo | `git init` (sau khi viết `.gitignore`) |
| Kiểm tra ignore | `git check-ignore -v .env` |
| Xem trạng thái | `git status -s` |
| Xem thay đổi | `git diff`, `git diff --staged` |
| Stage / bỏ stage | `git add <file>`, `git add -p`, `git restore --staged <file>` |
| Commit | `git commit -m "test(scope): ..."` |
| Huỷ sửa chưa commit | `git restore <file>` ⚠️ mất thay đổi |
| Lịch sử | `git log --oneline --graph`, `git log -S "text"`, `git show <hash>` |
| Ngừng theo dõi file | `git rm --cached .env` |
| Đảo ngược commit đã push | `git revert <hash>` |
| Remote | `git remote add origin <url>`, `git remote -v`, `git remote set-url` |
| Đẩy / kéo | `git push -u origin <branch>`, `git pull`, `git fetch` |
| Clone | `git clone <url>` |
| Branch | `git switch -c <name>`, `git switch main`, `git branch -d <name>` |
| Gộp / conflict | `git merge <branch>`, sửa file, `git add`, `git commit`, `git merge --abort` |
| Cứu hộ | `git stash`, `git reflog` |

Checklist project Playwright trước commit đầu tiên / First-commit checklist:

- [ ] `.gitignore` có `node_modules/`, `.env`, `.env.*`, `!.env.example`, `/test-results/`, `/playwright-report/`, `/blob-report/`, `/playwright/.auth/`, `allure-results/`, `allure-report/`
- [ ] `.env.example` có tên biến, **không** có giá trị thật
- [ ] Code chỉ đọc tài khoản qua `process.env`
- [ ] `git status` không liệt kê file nhạy cảm/sinh tự động
- [ ] `package-lock.json` được commit
- [ ] Repo GitHub để **Private**, đăng nhập bằng GCM hoặc SSH, URL remote không chứa token

---

## 7. Bài tập và phỏng vấn / Practice & interview

- 👉 [5. Thực hành / Practice — 5 bài tập Junior → Senior](./bai-tap.md)
- 👉 [6. Kiểm tra kiến thức / Interview questions & real scenarios](./phong-van.md)
