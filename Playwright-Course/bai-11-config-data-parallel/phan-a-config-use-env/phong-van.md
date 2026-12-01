# 6. Kiểm tra kiến thức / Knowledge check — Bài 11 (Phần A)

> Quay lại bài giảng / Back to lesson: [README.md](./README.md) · Bài tập / Practice: [bai-tap.md](./bai-tap.md)

## Phần 1 — Câu hỏi phỏng vấn / Interview Q&A

### Q1 (Junior). `playwright.config.ts` dùng để làm gì? Option top-level khác option trong `use` thế nào?
### What is the config file for? Top-level vs `use` options?

**Trả lời / Answer:**
`playwright.config.ts` là file cấu hình trung tâm mà Test Runner đọc trước khi tìm và chạy test. Nó giúp gom mọi thiết lập chung về một chỗ thay vì lặp lại trong từng test.
- **Top-level options** điều khiển **Test Runner**: `testDir`, `testMatch`, `timeout`, `retries`, `workers`, `reporter`, `forbidOnly`, `projects`...
- **`use` options** điều khiển **fixture browser/context/page**: `baseURL`, `viewport`, `locale`, `timezoneId`, `headless`, `screenshot`, `video`, `trace`...

Ví dụ lỗi hay gặp: đặt `baseURL` ở top-level thay vì trong `use` → không có tác dụng (và TypeScript báo lỗi khi dùng `defineConfig`).
*Top-level options configure the runner; `use` options configure the browser fixtures.*

---

### Q2 (Junior). Giá trị mặc định của `testMatch`, `timeout`, `expect.timeout`, `retries` là gì?
### What are the defaults?

**Trả lời / Answer:**

| Option | Mặc định / Default |
|---|---|
| `testDir` | Thư mục chứa file config |
| `testMatch` | `**/*.@(spec\|test).?(c\|m)[jt]s?(x)` (tức `*.spec.ts`, `*.test.js`...) |
| `timeout` | 30 000 ms mỗi test |
| `expect.timeout` | 5 000 ms mỗi assertion |
| `retries` | 0 |
| `use.headless` | `true` |
| `use.viewport` | 1280×720 |
| `actionTimeout` / `navigationTimeout` | 0 (không giới hạn riêng, chỉ bị chặn bởi test timeout) |

---

### Q3 (Junior+). `timeout` và `expect.timeout` khác nhau thế nào? Assertion fail với "Timed out 5000ms" thì tăng cái nào?
### Test timeout vs expect timeout?

**Trả lời / Answer:**
- `timeout` là **ngân sách thời gian cho cả test** (bao gồm hooks `beforeEach/afterEach` và fixtures).
- `expect.timeout` là thời gian **mỗi web-first assertion** tự thử lại cho đến khi đúng.

Lỗi "Timed out 5000ms waiting for expect(locator).toBeVisible()" đến từ `expect.timeout`. Tăng `timeout` không giúp gì. Cách xử lý đúng: trước tiên **kiểm tra locator/điều kiện có đúng không** (đa số là sai locator hoặc ứng dụng thật sự lỗi); chỉ khi màn hình thật sự chậm mới tăng cục bộ `toBeVisible({ timeout: 10_000 })` hoặc chỉnh `expect.timeout` toàn cục.

---

### Q4 (Junior+). `retries` hoạt động thế nào? "Flaky" nghĩa là gì? Có nên đặt `retries: 3` ở mọi nơi?
### How do retries work? What is "flaky"?

**Trả lời / Answer:**
Khi test fail, Playwright chạy lại test đó (trong worker mới) tối đa `retries` lần. Nếu lần đầu fail nhưng lần sau pass → test được đánh dấu **flaky**. `testInfo.retry` cho biết đang ở lần thử mấy.

Không nên đặt retries cao ở mọi nơi: retries **che giấu** lỗi thật (race condition, dữ liệu dùng chung, locator mong manh) và làm CI chậm. Thực hành tốt: local `0`, CI `1–2`, kèm `trace: 'on-first-retry'` để có bằng chứng; theo dõi số flaky và sửa tận gốc.

---

### Q5 (Middle). `forbidOnly` giải quyết vấn đề gì?
### What problem does `forbidOnly` solve?

**Trả lời / Answer:**
Khi debug, dev hay dùng `test.only` / `test.describe.only` để chỉ chạy một test. Nếu quên xóa và push lên, CI chỉ chạy đúng test đó, báo **xanh giả** trong khi hàng trăm test khác không chạy. `forbidOnly: !!process.env.CI` khiến lượt chạy trên CI **fail ngay** nếu phát hiện `.only`. Ở local vẫn cho phép để tiện debug. Tốt hơn nữa: debug bằng CLI (`file:line`, `-g`) thay vì sửa code.

---

### Q6 (Middle). Giải thích ba tầng cấu hình `use`. Nếu tầng 1 đặt `viewport` 1920×1080 mà project dùng `devices['Desktop Chrome']` thì viewport cuối cùng là gì?
### Explain the three `use` layers.

**Trả lời / Answer:**
1. **Tầng 1** — `use` top-level: áp cho mọi project.
2. **Tầng 2** — `use` của project: ghi đè tầng 1 theo từng key.
3. **Tầng 3** — `test.use()` ở top-level file hoặc trong `describe`: ghi đè tầng 2 cho phạm vi đó.

`devices['Desktop Chrome']` có sẵn `viewport: { width: 1280, height: 720 }` ở tầng 2 → **thắng** tầng 1 → viewport cuối là **1280×720**. Muốn 1920×1080 thì viết trong project **sau** spread:
```ts
{ name: 'chromium', use: { ...devices['Desktop Chrome'], viewport: { width: 1920, height: 1080 } } }
```
Lưu ý: `test.use()` không được gọi trong thân `test(...)`, và không thể đổi `browserName` trong `describe` (buộc worker mới).

---

### Q7 (Middle). `baseURL` ghép URL thế nào? Cho ví dụ cái bẫy hay gặp.
### How does `baseURL` resolve URLs?

**Trả lời / Answer:**
Playwright ghép theo chuẩn `new URL(path, baseURL)`:
- `baseURL: 'https://crm.anhtester.com'` + `goto('/admin/clients')` → `https://crm.anhtester.com/admin/clients`.
- Bẫy 1: `baseURL: 'https://host/admin'` (thiếu `/` cuối) + `goto('clients')` → `https://host/clients` (mất `admin`).
- Bẫy 2: `baseURL: 'https://host/admin/'` + `goto('/clients')` → `https://host/clients` (`/` đầu = từ gốc domain).
- URL tuyệt đối trong `goto` bỏ qua `baseURL`.

`baseURL` cũng áp dụng cho fixture `request`, `page.waitForURL`, `page.route`... Quy tắc an toàn: baseURL chỉ là domain (hoặc có `/` cuối nếu có path), Page Object dùng đường dẫn tương đối.

---

### Q8 (Middle+). `locale` và `timezoneId` ảnh hưởng gì và **không** ảnh hưởng gì?
### What do `locale` and `timezoneId` affect?

**Trả lời / Answer:**
- `locale` → `navigator.language`, header `Accept-Language`, định dạng `Intl`/`toLocaleString` **trong trình duyệt**.
- `timezoneId` → `Date` **trong trình duyệt** (giờ hiển thị, date picker phía client).

Không ảnh hưởng: code Node.js của test (vẫn theo giờ/locale máy chạy), giờ server, ngôn ngữ người dùng lưu trên server. Vì vậy khi so sánh ngày trong test, tính giá trị kỳ vọng bằng `Intl.DateTimeFormat(..., { timeZone })` cùng múi giờ, hoặc cố định thời gian bằng `page.clock`. Luôn dùng tên IANA (`Asia/Ho_Chi_Minh`), không dùng `GMT+7`.

---

### Q9 (Middle+). So sánh screenshot, video, trace. Cấu hình nào hợp lý cho CI?
### Compare screenshot, video and trace.

**Trả lời / Answer:**

| | Screenshot | Video | Trace |
|---|---|---|---|
| Nội dung | Ảnh cuối | Quay toàn test | Action, DOM trước/sau, network, console, source |
| Chi phí | Thấp | Trung bình | Cao |
| Giá trị debug | Thấp–vừa | Vừa | Cao nhất |

Cấu hình CI phổ biến:
```ts
retries: process.env.CI ? 1 : 0,
use: { screenshot: 'only-on-failure', video: 'retain-on-failure', trace: 'on-first-retry' },
```
Bẫy: `trace: 'on-first-retry'` + `retries: 0` → không bao giờ có trace. Nếu không muốn retry, dùng `trace: 'retain-on-failure'`. Report/trace có thể chứa mật khẩu đã gõ, cookie → chỉ lưu nội bộ, có thời hạn.

---

### Q10 (Senior). Bạn thiết kế việc quản lý cấu hình đa môi trường (dev/staging/prod) và bí mật như thế nào?
### How do you design multi-environment config and secret management?

**Trả lời / Answer:**
1. **Một biến chọn môi trường** (`ENV`), validate theo danh sách cho phép, mặc định `dev`.
2. **Một file mỗi môi trường** `.env.<env>` nạp bằng dotenv với đường dẫn tuyệt đối trong `playwright.config.ts` (nạp một chỗ, worker cũng có).
3. **Thứ tự ưu tiên**: biến hệ thống/CI > `.env.<env>` > `.env` (dotenv không override).
4. **Module `env` có kiểu**, validate fail-fast, không log bí mật.
5. **Git**: `.env*` trong `.gitignore`, ngoại lệ `!.env.example`; bật secret scanning.
6. **CI**: giá trị từ `secrets`/`vars`, không có file `.env`.
7. **Prod an toàn**: chỉ smoke read-only, tag `@destructive` + `grepInvert`, có thể yêu cầu xác nhận (`CONFIRM_PROD=yes`), tài khoản quyền tối thiểu.
8. **Khả năng truy vết**: ghi `metadata: { environment }` vào report.
9. Test/Page Object **không bao giờ** biết đang ở môi trường nào.

---

### Q11 (Senior). Khi nào dùng nhiều project thay vì nhiều file config?
### Projects vs multiple config files?

**Trả lời / Answer:**
- **Projects**: các biến thể chạy **cùng lượt** và chia sẻ cấu hình chung — browser/thiết bị, UI vs API, setup có `dependencies`, các vai trò người dùng. Một report chung, lọc bằng `--project`.
- **Nhiều file config** (`--config=playwright.xxx.config.ts`): khi hai bộ test khác hẳn nhau về runner (reporter, `testDir`, `globalSetup`, webServer) hoặc do hai đội sở hữu. Nhược điểm: trùng lặp → nên có file base và import/spread.
- **Môi trường** (dev/staging) thường **không** nên là project — vì ta chạy một môi trường mỗi lượt; dùng `ENV` + `.env.<env>`.

---

## Phần 2 — Tình huống thực tế / Real scenarios

### Tình huống 1: "Pass ở máy em, fail trên CI" vì ngày tháng
### Scenario 1: Passes locally, fails on CI because of dates

**Bối cảnh / Context:** Test tạo customer trên CRM rồi kiểm tra cột "Date Created" bằng `new Date().toLocaleDateString()`. Máy em (GMT+7) pass; CI (UTC) fail vào các buổi sáng sớm, định dạng ngày cũng khác.

**Cách giải quyết từng bước / Step by step:**
1. **Tái hiện:** mở trace của lần fail (`npx playwright show-trace ...`) → thấy giá trị mong đợi `11/26/2026` nhưng bảng hiển thị ngày khác/định dạng khác.
2. **Xác định nguyên nhân:** giá trị kỳ vọng được tính bằng **giờ và locale của máy Node**, không phải của ứng dụng.
3. **Cố định môi trường trình duyệt** trong config:
   ```ts
   use: { locale: 'en-US', timezoneId: 'Asia/Ho_Chi_Minh' }
   ```
4. **Tính giá trị kỳ vọng độc lập với máy:**
   ```ts
   // utils/date.ts
   export const todayIn = (timeZone: string) =>
     new Intl.DateTimeFormat('en-CA', { timeZone, year: 'numeric', month: '2-digit', day: '2-digit' })
       .format(new Date());   // YYYY-MM-DD — chỉnh cho khớp định dạng CRM hiển thị
   ```
5. **Assertion bằng web-first trên đúng dòng dữ liệu duy nhất:**
   ```ts
   const row = page.locator('#clients tbody tr').filter({ hasText: company });
   await expect(row).toContainText(todayIn('Asia/Ho_Chi_Minh'));
   ```
6. **Với logic ngày phía client**, cố định "bây giờ" bằng `page.clock.setFixedTime(...)`.
7. Ghi chú trong config lý do chọn múi giờ (= múi giờ server CRM/người dùng chính).

---

### Tình huống 2: Mật khẩu bị commit lên GitHub
### Scenario 2: A password was committed to GitHub

**Bối cảnh / Context:** Một bạn mới viết `await login.login('real-user@…', 'real-pass')` và commit cả file `.env.staging`. GitHub gửi cảnh báo secret scanning.

**Cách giải quyết từng bước / Step by step:**
1. **Đổi mật khẩu/token ngay lập tức (rotate)** — coi như bí mật đã lộ; xóa khỏi code không đủ vì lịch sử Git vẫn giữ.
2. **Ngừng theo dõi file:**
   ```powershell
   git rm --cached .env.staging
   ```
3. **Cập nhật `.gitignore`:**
   ```gitignore
   .env
   .env.*
   !.env.example
   ```
4. **Thay giá trị cứng trong code** bằng module env:
   ```ts
   import { env } from '../../utils/env';
   await login.login(env.crmUser, env.crmPassword);
   ```
5. **Thêm/ cập nhật `.env.example`** với tên biến, giá trị trống.
6. **Cấu hình CI** dùng `secrets.CRM_USER`, `secrets.CRM_PASSWORD`.
7. **(Tùy mức độ)** xóa khỏi lịch sử bằng `git filter-repo`, force-push, yêu cầu cả team clone lại.
8. **Phòng ngừa:** bật push protection, thêm checklist PR "không có secret", hướng dẫn onboarding `Copy-Item .env.example .env.dev`.

---

### Tình huống 3: Chạy nhầm bộ test tạo dữ liệu lên production
### Scenario 3: Destructive tests accidentally ran against production

**Bối cảnh / Context:** Một tester mở PowerShell, hôm trước đã gõ `$env:ENV='prod'` để chạy smoke. Hôm sau chạy `npx playwright test` trong **cùng cửa sổ** → toàn bộ test tạo customer chạy trên prod.

**Phân tích / Analysis:** `$env:` tồn tại suốt phiên PowerShell; config không có rào chắn nào cho prod.

**Cách giải quyết từng bước / Step by step:**
1. **Khắc phục dữ liệu:** dùng tiền tố duy nhất mà test tạo (ví dụ `ACME 17…`) để tìm và xóa dữ liệu rác trên prod (phối hợp đội vận hành).
2. **Gắn tag** các test tạo/sửa/xóa:
   ```ts
   test('tạo customer mới', { tag: '@destructive' }, async ({ page }) => { /* ... */ });
   ```
3. **Rào chắn trong config:**
   ```ts
   const ENV = process.env.ENV ?? 'dev';
   if (ENV === 'prod' && process.env.CONFIRM_PROD !== 'yes') {
     throw new Error('Refusing to run on prod without CONFIRM_PROD=yes');
   }
   export default defineConfig({
     grepInvert: ENV === 'prod' ? /@destructive/ : undefined,
     metadata: { environment: ENV },
     // ...
   });
   ```
4. **Không dùng `$env:` lâu dài** — chuẩn hóa npm scripts với cross-env (biến chỉ sống trong 1 lệnh):
   ```json
   "test:prod:smoke": "cross-env ENV=prod CONFIRM_PROD=yes playwright test --grep @smoke"
   ```
5. **Tài khoản prod chỉ đọc (read-only)** để kể cả lỗi cấu hình cũng không ghi được dữ liệu.
6. **Hiển thị môi trường** ở đầu output (metadata trong report, hoặc `console.log` trong `globalSetup`) để người chạy nhìn thấy ngay.
7. Kiểm chứng: `$env:ENV='prod'; npx playwright test --list; Remove-Item Env:ENV` → báo lỗi chặn; với `CONFIRM_PROD=yes` → danh sách không còn test `@destructive`.

---

### Tình huống 4 (bonus): Test pass trên Chromium nhưng fail trên Mobile Chrome
### Scenario 4: Passes on desktop, fails on mobile project

**Bối cảnh / Context:** Sau khi thêm project `Mobile Chrome` (`devices['Pixel 7']`), test click menu "Customers" trong `#side-menu` của CRM fail: element không visible.

**Cách giải quyết / Step by step:**
1. Mở trace → ở viewport nhỏ, side menu bị thu gọn sau nút menu (responsive).
2. Quyết định phạm vi: CRM admin có cần hỗ trợ mobile không? Hỏi PO/analytics.
3. Nếu **không**: bỏ qua có lý do
   ```ts
   test.skip(isMobile, 'Admin CRM chỉ hỗ trợ desktop');
   ```
   hoặc tách project: chỉ chạy `tests/crm` trên desktop (`testDir` theo project).
4. Nếu **có**: thêm vào Page Object hành vi mở menu khi `isMobile`, giữ test không đổi:
   ```ts
   async openMenu(name: string) {
     const link = this.page.locator('#side-menu').getByRole('link', { name });
     if (!(await link.isVisible())) {
       // Mở menu thu gọn — kiểm tra selector nút menu thực tế trong DOM CRM
       await this.page.locator('.hide-menu').first().click();
     }
     await link.click();
   }
   ```
5. Không "chữa" bằng cách tăng timeout hay ép viewport desktop cho project mobile.
