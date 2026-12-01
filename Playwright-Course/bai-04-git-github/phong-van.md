# 6. Kiểm tra kiến thức / Knowledge check — Bài 4: Git và GitHub

> Tự trả lời thành tiếng trước, rồi mới đọc đáp án. Answer out loud first, then read the answer.

## Mục lục / Table of contents

- [Phần A — Câu hỏi phỏng vấn / Interview questions](#phần-a--câu-hỏi-phỏng-vấn--interview-questions)
- [Phần B — Tình huống thực tế / Real scenarios](#phần-b--tình-huống-thực-tế--real-scenarios)

---

## Phần A — Câu hỏi phỏng vấn / Interview questions

### Câu 1 (Junior) — Git và GitHub khác nhau thế nào? / Git vs GitHub?

**Trả lời / Answer**

- **Git** là hệ thống quản lý phiên bản **phân tán** (distributed version control), cài và chạy trên máy, làm việc
  offline: commit, branch, merge, xem lịch sử. Mỗi bản clone chứa **toàn bộ lịch sử**.
- **GitHub** là dịch vụ web lưu trữ repo Git (remote) và thêm công cụ cộng tác: Pull Request, code review,
  Issues, GitHub Actions (CI/CD), Secrets, branch protection.
- Có thể dùng Git không cần GitHub (GitLab, Bitbucket, Azure Repos, hoặc chỉ local).
- Với Automation: Git lưu lịch sử test code; GitHub là nơi CI (Actions) **clone** repo và chạy Playwright mỗi khi có PR.

*Git is the local tool; GitHub hosts repositories and adds collaboration and CI.*

### Câu 2 (Junior) — Working directory, staging area, repository là gì? Vì sao cần staging?

**Trả lời / Answer**

| Khu vực | Nội dung | Lệnh đưa vào |
|---|---|---|
| Working directory | File đang sửa trên ổ đĩa | (em gõ code) |
| Staging area (index) | Ảnh chụp **dự kiến** của commit kế tiếp | `git add` |
| Repository (`.git`) | Lịch sử commit | `git commit` |

Staging cho phép **chọn** thay đổi nào vào commit: ví dụ đã sửa `CustomersPage.ts`, `customers.spec.ts` và thêm
`console.log` debug vào `login.spec.ts` → chỉ add hai file đầu, commit thành một ý; còn dòng debug thì
`git restore`. Kết quả: commit nhỏ, review dễ, revert an toàn. `git add -p` còn chọn được **từng đoạn** trong một file.

*Staging lets you build focused, atomic commits.*

### Câu 3 (Junior) — Trong project Playwright, những gì KHÔNG được commit? Lỡ commit rồi thì sao?

**Trả lời / Answer**

| Không commit | Lý do |
|---|---|
| `node_modules/` | Nặng, sinh lại bằng `npm ci` từ `package-lock.json` |
| `.env`, `.env.*` (trừ `.env.example`) | Chứa `CRM_USER`, `CRM_PASSWORD`, token API |
| `/test-results/`, `/playwright-report/`, `/blob-report/` | Output mỗi lần chạy; trace/screenshot có thể chứa dữ liệu nhạy cảm |
| `/playwright/.auth/` | storageState = cookie/token đăng nhập, dùng được thay mật khẩu |
| `allure-results/`, `allure-report/` | Output báo cáo, sinh lại được |

**Phải commit**: `package-lock.json`, `.env.example` (tên biến, không giá trị), `playwright.config.ts`, `.gitignore`.

Nếu lỡ commit (file đã được theo dõi), thêm vào `.gitignore` là **chưa đủ**:

```powershell
git rm -r --cached node_modules test-results .env     # ngừng theo dõi, giữ file trên ổ đĩa
git commit -m "chore: stop tracking generated files and .env"
```

Nếu file chứa **secret** và đã push → coi như đã lộ: **đổi mật khẩu/thu hồi token trước**, rồi mới dọn lịch sử
(xem Tình huống 1).

### Câu 4 (Junior+) — `git fetch` khác `git pull`? `git pull` có rủi ro gì?

**Trả lời / Answer**

- `git fetch`: tải commit mới từ remote, cập nhật `origin/main`, **không** đụng vào branch và file của em. Luôn an toàn.
- `git pull` = `git fetch` + **merge** (mặc định) hoặc **rebase** (`pull.rebase=true` / `--rebase`) vào branch hiện tại.
  Có thể sinh merge commit hoặc conflict.

Thói quen tốt trước khi gộp:

```powershell
git fetch origin
git log --oneline HEAD..origin/main      # sẽ nhận về những gì
git diff HEAD...origin/main --stat       # file nào sẽ thay đổi
git pull
```

Với Git mới, nếu branch đã phân nhánh mà chưa cấu hình chiến lược, `git pull` sẽ báo
`fatal: Need to specify how to reconcile divergent branches` → đặt `git config --global pull.rebase false`
(hoặc `true`, hoặc `pull.ff only`) theo thống nhất của team.

### Câu 5 (Middle) — Phân biệt `git restore`, `git reset`, `git revert`

**Trả lời / Answer**

| Lệnh | Tác động | Đổi lịch sử? | Dùng khi |
|---|---|---|---|
| `git restore <file>` | Bỏ thay đổi **chưa commit** trong working directory | Không | Muốn vứt sửa tạm |
| `git restore --staged <file>` | Bỏ khỏi staging, giữ thay đổi | Không | Lỡ `git add` |
| `git reset --soft HEAD~1` | Dời branch lùi 1 commit, thay đổi vẫn ở staging | **Có** | Gộp/sửa commit **chưa push** |
| `git reset --hard <hash>` | Dời branch + xoá thay đổi chưa commit | **Có**, nguy hiểm | Hiếm; chỉ branch riêng, chưa push |
| `git revert <hash>` | Tạo commit **mới** đảo ngược commit cũ | Không (thêm commit) | Commit lỗi **đã push** lên `main` |

Ví dụ: commit `fix(login)` đã merge vào `main` làm 20 test CRM fail → `git revert <hash>` rồi mở PR, thay vì
`reset` + `push --force` (sẽ phá lịch sử của cả team). Lỡ `reset --hard`? `git reflog` vẫn tìm lại được commit.

### Câu 6 (Middle) — Cách xác thực an toàn với GitHub? Vì sao không để token trong URL?

**Trả lời / Answer**

GitHub không nhận mật khẩu tài khoản cho thao tác Git. Hai cách khuyến nghị:

1. **HTTPS + Git Credential Manager** (có sẵn trong Git for Windows): lần push đầu, GCM mở trình duyệt đăng
   nhập (hỗ trợ 2FA/SSO), lưu credential **mã hoá** trong Windows Credential Manager.
2. **SSH key**: `ssh-keygen -t ed25519`, đưa **khoá công khai** `.pub` lên GitHub, khoá bí mật có passphrase,
   nạp bằng `ssh-agent`; remote dạng `git@github.com:org/repo.git`; kiểm tra bằng `ssh -T git@github.com`.

Nếu buộc dùng **PAT**: fine-grained, chỉ repo cần thiết, quyền tối thiểu, có ngày hết hạn; dán khi Git hỏi, để GCM lưu.
Trong CI dùng `secrets.*` hoặc `GITHUB_TOKEN` có sẵn.

Token trong URL (`https://ghp_xxx@github.com/...`) bị ghi vào `.git/config`, lịch sử PowerShell
(`PSReadLine\ConsoleHost_history.txt`), log CI, ảnh chụp màn hình, và đi theo mỗi lần copy thư mục project →
dễ lộ, khó thu hồi dấu vết.

### Câu 7 (Middle) — Pull Request là gì? Một PR tốt cho project test automation gồm những gì?

**Trả lời / Answer**

PR là yêu cầu gộp một branch vào branch đích (thường `main`), kèm **diff**, **thảo luận/review** và **status checks**
(CI). PR tốt:

- **Nhỏ, một mục đích**: ví dụ "thêm test tìm kiếm Customers" — không kèm format lại cả repo.
- Tiêu đề theo Conventional Commits: `test(customers): search by company name`.
- Mô tả: làm gì, vì sao, cách chạy (`npx playwright test tests/customers.spec.ts`), link ticket, ảnh/trace nếu sửa flaky.
- CI xanh: workflow Playwright chạy trên PR, report là artifact.
- Không `test.only`, không `waitForTimeout`, không secret; dữ liệu unique (`pw-course-<timestamp>`) và được dọn.
- Thay đổi Page Object **tương thích ngược** (thêm tham số tuỳ chọn, không đổi chữ ký hàm đang được nhiều test dùng).
- Reviewer: CODEOWNERS của `pages/`; merge bằng **Squash and merge**, xoá branch sau merge.

### Câu 8 (Middle+) — Merge conflict xảy ra khi nào và em xử lý thế nào? Làm sao giảm conflict trong Page Object?

**Trả lời / Answer**

Xảy ra khi hai branch sửa **cùng vùng dòng** của cùng file theo cách khác nhau (hoặc một bên sửa, một bên xoá file).
Quy trình:

```powershell
git fetch origin
git merge origin/main            # hoặc git rebase origin/main trên branch riêng
git status                       # xem "both modified"
# mở file: đọc <<<<<<< HEAD ... ======= ... >>>>>>> origin/main, kết hợp đúng ý định 2 bên, xoá marker
Select-String -Path pages\*.ts -Pattern '^(<<<<<<<|=======|>>>>>>>)'
npx tsc --noEmit
npx playwright test tests/login.spec.ts
git add pages/LoginPage.ts
git commit --no-edit             # rebase thì: git rebase --continue
git push                         # rebase thì: git push --force-with-lease
```

Không chắc → `git merge --abort` / `git rebase --abort` và hỏi tác giả bên kia.

Giảm conflict ở Page Object: PR nhỏ và sống ngắn; cập nhật từ `main` thường xuyên; mỗi method một trách nhiệm;
thêm tham số tuỳ chọn thay vì sửa chữ ký; tách Page Object lớn thành component (`SideMenu`, `CustomersTable`);
không format lại toàn file trong PR chức năng; thống nhất Prettier/ESLint để tránh khác biệt khoảng trắng.

### Câu 9 (Senior) — `git push --force` và `--force-with-lease` khác nhau thế nào? Khi nào được dùng?

**Trả lời / Answer**

- `--force`: ghi đè branch remote bằng branch local **bất kể** trên remote có gì → có thể xoá mất commit đồng đội vừa push.
- `--force-with-lease`: chỉ ghi đè nếu branch remote **vẫn ở đúng vị trí** mà máy em biết lần fetch gần nhất; nếu
  ai đó đã push thêm, lệnh **từ chối**.
- Dùng khi: đã rebase/amend **branch riêng của mình** (branch PR) đã push trước đó.
- Không dùng trên `main`/branch dùng chung; bật rule "Block force pushes" cho `main`.

### Câu 10 (Senior) — Em đề xuất branching strategy và tích hợp CI thế nào cho repo Playwright của team?

**Trả lời / Answer**

- **GitHub Flow / trunk-based**: `main` luôn xanh; mọi việc trên branch ngắn (`test/...`, `fix/...`); PR → CI → review → squash merge.
  Phù hợp repo test hơn Git Flow (nhiều nhánh `develop/release/hotfix` nặng nề).
- **Bảo vệ `main`**: bắt buộc PR, ≥ 1 approval, CODEOWNERS cho `pages/` và `.github/workflows/`, status check
  Playwright bắt buộc, cấm force push.
- **CI**: trên PR chạy smoke/subset nhanh (ví dụ `--grep @smoke`), trên `main`/hằng đêm chạy full + sharding;
  `forbidOnly: !!process.env.CI`, `retries` trên CI; upload HTML report/trace làm artifact (không commit).
- **Secrets**: GitHub Secrets/Environments, tên trùng `.env` (`CRM_USER`, `CRM_PASSWORD`) để code không đổi.
- **Chất lượng**: Conventional Commits, PR template, secret scanning + push protection, Dependabot cho `@playwright/test`.

### Câu 11 (Senior) — Test pass tuần trước, nay fail. Dùng Git tìm commit gây lỗi thế nào?

**Trả lời / Answer**

Dùng **`git bisect`** (tìm nhị phân trên lịch sử):

```powershell
git bisect start
git bisect bad                         # commit hiện tại: fail
git bisect good v1.4.0                 # tag/hash tuần trước: pass
# Git checkout commit ở giữa → em chạy test rồi báo:
npx playwright test tests/customers.spec.ts
git bisect good                        # hoặc: git bisect bad
# ... lặp lại ~log2(N) lần ...
git bisect reset                       # quay về branch ban đầu
```
```
Bisecting: 6 revisions left to test after this (roughly 3 steps)
...
b3c4d5e is the first bad commit
commit b3c4d5e
    refactor(pom): change Customers search locator
```

Có thể tự động: `git bisect run npx playwright test tests/customers.spec.ts` (exit code 0 = good, khác 0 = bad).
Lưu ý: site demo có thể thay đổi độc lập với code — nếu mọi commit đều fail, nguyên nhân là **môi trường**, không phải code.
Bổ trợ: `git log -S "aria-controls" -- pages/`, `git blame pages/CustomersPage.ts`.

---

## Phần B — Tình huống thực tế / Real scenarios

### Tình huống 1 — Lỡ push file `.env` chứa mật khẩu CRM lên GitHub / Pushed `.env` with real credentials

**Bối cảnh**: Commit `chore: init` (đã push lên `main`, repo có 5 người) chứa `.env` với `CRM_PASSWORD` thật.

**Giải pháp từng bước / Step by step**

1. **Coi như đã lộ — thu hồi ngay** (quan trọng nhất, làm TRƯỚC khi dọn Git): đổi mật khẩu tài khoản CRM
   (báo người quản lý tài khoản nếu là tài khoản dùng chung), thu hồi mọi token API/PAT có trong file. Xoá
   lịch sử Git **không** đảm bảo không ai đã clone/fork/bot đã quét.
2. Ngừng theo dõi và chặn tái diễn:

   ```powershell
   git rm --cached .env
   # đảm bảo .gitignore có: .env  .env.*  !.env.example
   git add .gitignore
   git commit -m "chore: stop tracking .env"
   git push
   ```
3. Dọn khỏi **lịch sử** (nếu chính sách yêu cầu). Báo cả team ngừng push trong lúc làm.

   ```powershell
   pip install git-filter-repo
   git clone --mirror https://github.com/team/playwright-crm-tests.git
   Set-Location playwright-crm-tests.git
   git filter-repo --invert-paths --path .env
   git push --force --mirror      # ngoại lệ hiếm hoi, có phê duyệt và tạm tắt rule cấm force push
   ```

   (Có thể dùng BFG Repo-Cleaner thay thế.) Sau đó mọi người **clone lại** — không merge branch cũ vào, nếu không file sẽ quay lại.
   Liên hệ GitHub Support nếu cần xoá cache view/PR refs cũ.
4. Phòng ngừa: `.env.example` + `process.env`; bật **Secret scanning + Push protection**; pre-commit hook quét
   secret (ví dụ gitleaks); PR template có mục "không có secret"; CI dùng `secrets.CRM_USER`.

*Rotate first, then clean history, then prevent recurrence.*

### Tình huống 2 — PR báo conflict ở `LoginPage.ts`, sửa xong CI vẫn đỏ / Conflict resolved but CI red

**Bối cảnh**: PR `fix/login-remember` thêm `rememberMe`. `main` vừa merge PR đổi `login()` để tự chờ Dashboard.
Em bấm "Accept Both" trong VS Code, push, CI fail: `Duplicate function implementation` và vài test timeout.

**Phân tích**: "Accept Both" dán cả hai phiên bản `login()` → TypeScript lỗi trùng hàm. Ngoài ra code mới bắt buộc
tick Remember me làm thay đổi hành vi các test khác.

**Giải pháp từng bước**

1. Cập nhật branch và xem ý định của bên kia:

   ```powershell
   git switch fix/login-remember
   git fetch origin
   git log origin/main -3 --oneline -- pages/LoginPage.ts
   git diff HEAD~1 -- pages/LoginPage.ts         # xem lại kết quả merge lỗi
   ```
2. Sửa tay thành **một** hàm kết hợp, tham số tuỳ chọn:

   ```ts
   async login(email: string, password: string, options: { remember?: boolean } = {}) {
     await this.emailInput.fill(email);
     await this.passwordInput.fill(password);
     if (options.remember) {
       await this.rememberMe.check();
     }
     await this.loginButton.click();
     await expect(this.page).toHaveTitle(/Dashboard/);
   }
   ```
3. Kiểm chứng ở máy trước khi push:

   ```powershell
   Select-String -Path pages\LoginPage.ts -Pattern '^(<<<<<<<|=======|>>>>>>>)'
   npx tsc --noEmit
   npx playwright test tests/login.spec.ts
   git commit -am "fix(login): merge remember-me option with dashboard wait"
   git push
   ```
4. Đọc lại diff PR trên GitHub ("Files changed"), chờ CI xanh, nhờ tác giả PR kia review phần `LoginPage`.

Bài học: "Accept Current/Incoming/Both" chỉ là điểm khởi đầu; phải đọc code, chạy `tsc` và test liên quan.

### Tình huống 3 — Repo nặng 600 MB vì lỡ commit `node_modules` và `test-results` / Bloated repo

**Bối cảnh**: Người mới `git add .` khi `.gitignore` chỉ có một dòng. Clone mất 10 phút, PR có 30.000 file.

**Giải pháp**

1. Nếu **chưa push** — sửa commit cuối:

   ```powershell
   code .gitignore                               # thêm node_modules/, /test-results/, /playwright-report/ ...
   git rm -r --cached node_modules test-results playwright-report
   git add .gitignore
   git commit --amend --no-edit
   git count-objects -vH
   ```
2. Nếu **đã push lên branch PR** (chưa merge): làm như trên rồi `git push --force-with-lease` (branch của riêng em),
   hoặc tạo commit mới `chore: stop tracking generated files`. Squash merge sẽ chỉ đưa trạng thái cuối vào `main`.
3. Nếu **đã vào `main`**: commit `git rm -r --cached ...` để ngừng theo dõi; muốn giảm dung lượng lịch sử thì
   `git filter-repo --invert-paths --path node_modules --path test-results` (phối hợp cả team như Tình huống 1).
4. Phòng ngừa: `.gitignore` chuẩn ngay từ đầu (template của `npm init playwright` + `.env`, `allure-*`);
   thói quen `git status -s` trước `git add`; CI cài bằng `npm ci`; report là artifact.

### Tình huống 4 — Commit nhầm lên `main` ở máy, chưa push / Committed to local main by mistake

**Bối cảnh**: Em quên tạo branch, đã có 2 commit test mới trên `main` local. Repo cấm push thẳng `main`.

**Giải pháp**

```powershell
git switch -c test/customers-search     # branch mới giữ 2 commit
git switch main
git reset --hard origin/main            # đưa main local về như GitHub (2 commit vẫn nằm ở branch mới)
git switch test/customers-search
git push -u origin test/customers-search
```
```
Switched to a new branch 'test/customers-search'
Switched to branch 'main'
HEAD is now at 3d4e5f6 refactor(login): use role locator for Login button
Switched to branch 'test/customers-search'
 * [new branch]      test/customers-search -> test/customers-search
```

Giải thích: branch chỉ là con trỏ — tạo branch mới tại vị trí hiện tại là "cứu" các commit; sau đó mới dời `main`
về `origin/main`. `reset --hard` an toàn ở đây vì commit đã có branch khác giữ và chưa từng push. Rồi mở PR như bình thường.

---

⬅️ Quay lại bài học / Back to lesson: [README.md](./README.md) · Bài tập / Practice: [bai-tap.md](./bai-tap.md)
