# 6. Kiểm tra kiến thức / Knowledge check — Bài 13 (Phần B): CI/CD & Framework với AI

> Quay lại bài giảng / Back to lesson: [README.md](./README.md) · Bài tập / Practice: [bai-tap.md](./bai-tap.md)

## Mục lục / Table of contents
- [Phần 1 — Câu hỏi phỏng vấn / Interview questions](#phần-1--câu-hỏi-phỏng-vấn--interview-questions)
- [Phần 2 — Tình huống thực tế / Real scenarios](#phần-2--tình-huống-thực-tế--real-scenarios)

---

## Phần 1 — Câu hỏi phỏng vấn / Interview questions

### Q1 (Junior). CI là gì và vì sao test Playwright nên chạy trên CI? / What is CI and why run Playwright on it?

**Trả lời:** CI (Continuous Integration — tích hợp liên tục) là việc mỗi thay đổi code được **tự động** build và chạy test trên một máy sạch. Với Playwright, CI giúp:
1. Không ai "quên chạy test" — PR nào cũng được kiểm tra.
2. Môi trường **tái lập** (cùng OS, cùng phiên bản Node/browser nhờ `npm ci` + `playwright install`), tránh "máy em chạy được".
3. Chặn merge khi đỏ (kết hợp *required status checks*).
4. Lưu bằng chứng (HTML report, trace) để điều tra.

*CI automatically builds and tests every change on a clean machine, preventing regressions from being merged.*

---

### Q2 (Junior). Giải thích các bước tối thiểu của workflow Playwright trên GitHub Actions. / Minimal workflow steps?

**Trả lời:**
```yaml
steps:
  - uses: actions/checkout@v4                       # lấy code
  - uses: actions/setup-node@v4                     # cài Node
    with: { node-version: lts/*, cache: npm }
  - run: npm ci                                     # cài dependency theo lock
  - run: npx playwright install --with-deps         # browser + thư viện OS
  - run: npx playwright test                        # chạy test
  - uses: actions/upload-artifact@v4                # lưu report
    if: ${{ !cancelled() }}
    with: { name: playwright-report, path: playwright-report/, retention-days: 7 }
```
Điểm hay bị hỏi thêm: `npm ci` vs `npm install` (ci cài đúng lock, xoá `node_modules`, fail nếu lock lệch); `--with-deps` cài thư viện hệ thống; `if: !cancelled()` để vẫn upload khi test fail.

---

### Q3 (Junior+). Cron `0 1 * * 1-5` trong GitHub Actions chạy lúc mấy giờ ở Việt Nam? Có lưu ý gì với `schedule`? / Cron timezone?

**Trả lời:** Cron của GitHub Actions dùng **UTC**. `0 1 * * 1-5` = 01:00 UTC thứ 2–6 = **08:00 giờ Việt Nam** (UTC+7) thứ 2–6.
Lưu ý:
- `schedule` chạy trên **nhánh mặc định**, dùng file workflow ở nhánh đó.
- Có thể bị **trễ** hoặc bỏ lỡ khi GitHub tải cao (nhất là đầu giờ) → chọn phút lẻ.
- Ở repo public, lịch có thể bị tắt nếu repo lâu không hoạt động.
- Khoảng tối thiểu 5 phút.
- Cần lịch chính xác tuyệt đối → không nên dựa hoàn toàn vào `schedule`.

---

### Q4 (Junior+). Khác nhau giữa `secrets` và `vars`? Khi nào dùng environment? / secrets vs vars vs environments

**Trả lời:**

| | `secrets` | `vars` |
|---|---|---|
| Mã hoá | Có | Không |
| Che trong log | Có (`***`) | Không |
| Xem lại giá trị | Không | Có |
| Dùng cho | Mật khẩu, token | URL, cờ cấu hình |

**Environment** (vd. `staging`, `production`) là nhóm secrets/vars riêng + **luật bảo vệ** (người duyệt bắt buộc, giới hạn nhánh). Dùng khi: cùng một tên biến nhưng giá trị khác theo môi trường, hoặc cần người duyệt trước khi job được nhận secrets. Thứ tự ưu tiên khi trùng tên: environment > repository > organization.

---

### Q5 (Middle). Vì sao PR từ fork chạy test đăng nhập bị fail? Có nên chuyển sang `pull_request_target` không? / Fork PRs and secrets

**Trả lời:** Với sự kiện `pull_request` từ fork, GitHub **không truyền secrets** (và `GITHUB_TOKEN` chỉ đọc) để người ngoài không thể viết code in/đánh cắp secrets → `process.env.CRM_PASSWORD` rỗng → đăng nhập fail.

**Không** nên chuyển sang `pull_request_target` để "lấy được secrets": sự kiện này chạy trong ngữ cảnh nhánh đích **có secrets**; nếu workflow checkout và chạy code của PR (test, `npm install` script…) thì kẻ tấn công có thể lấy secrets. Cách đúng:
1. Test cần đăng nhập → `test.skip(!process.env.CRM_PASSWORD, ...)` cho fork PR, hoặc
2. Maintainer review code rồi chạy lại trong nhánh nội bộ / dùng environment có required reviewers,
3. Test không cần secrets (API public của Book) vẫn chạy bình thường.

---

### Q6 (Middle). GitHub đã che secret trong log, vậy tại sao mật khẩu vẫn có thể lộ? / How can passwords leak despite masking?

**Trả lời:** Che `***` chỉ áp dụng cho **log console** và chỉ khi chuỗi **khớp chính xác**. Mật khẩu vẫn lộ qua:
1. **Trace**: action `fill` ghi giá trị đã gõ; tab Network ghi request body đăng nhập, header `Authorization`, cookie.
2. **HTML report**: nhúng trace, screenshot, video, stdout, attachments → upload thành artifact là ai có quyền đọc repo đều tải được (repo public = công khai).
3. **`storageState`** (`.auth/*.json`) chứa cookie phiên.
4. Giá trị đã **biến đổi** (base64, URL-encode, cắt chuỗi) không bị che.

Biện pháp: đăng nhập 1 lần trong project `setup` với `trace: 'off'`; `trace: 'on-first-retry'`; không log/attach dữ liệu nhạy cảm; không upload `.auth/`; `retention-days` ngắn; repo private; không publish report public; tài khoản test quyền thấp. Đã lộ → **rotate ngay**, rồi mới dọn artifact/lịch sử.

---

### Q7 (Middle). Vì sao cần `npx tsc --noEmit` khi Playwright đã chạy được file `.ts`? / Why type-check separately?

**Trả lời:** Playwright **chỉ chuyển đổi** TypeScript sang JavaScript để chạy, **không kiểm tra kiểu**. Do đó code sai kiểu (vd. `string | undefined` gán cho `string`, gọi method không tồn tại trên page object, sai tham số) vẫn có thể chạy và chỉ hỏng lúc runtime — hoặc tệ hơn, không hỏng mà sai logic. `tsc --noEmit` kiểm tra kiểu toàn project mà không sinh file; đặt nó **trước** bước chạy test trên CI để fail nhanh (vài giây) thay vì đợi cài browser và chạy test (vài phút).

---

### Q8 (Middle+). Bạn tổ chức một framework Playwright như thế nào? Thư mục nào chứa gì? / How do you structure a framework?

**Trả lời:**

| Thư mục | Trách nhiệm |
|---|---|
| `pages/` | Page Object: locator + hành động của 1 trang |
| `components/` | UI dùng lại (menu, bootstrap-select, modal) |
| `fixtures/` | `test.extend` tiêm page object, API client, dữ liệu có cleanup |
| `api/` | REST client để chuẩn bị/dọn dữ liệu nhanh |
| `data/` | Dữ liệu tĩnh + factory sinh dữ liệu duy nhất |
| `utils/` | Hàm thuần, đọc env |
| `config/` | URL/thông số theo môi trường |
| `tests/` | Chỉ kịch bản + assertion, có tag `@smoke/@regression` |

Kèm: `playwright.config.ts` (projects, setup + storageState, retries/reporter theo CI), `tsconfig.json` strict, `.env.example`, `README.md`, `CLAUDE.md`, workflow CI. Nguyên tắc: **tách trách nhiệm**, test đọc như kịch bản nghiệp vụ, không over-engineer.

---

### Q9 (Senior). `CLAUDE.md` là gì, nên viết gì và không nên viết gì? Làm sao tin được code AI sinh ra? / CLAUDE.md and trusting AI output

**Trả lời:** `CLAUDE.md` là file hướng dẫn ở gốc repo mà Claude Code tự nạp vào mỗi phiên — "nội quy" cho AI.
- **Nên:** lệnh cài/chạy/kiểm chứng (`npm run typecheck`, `npm run test:smoke`), cấu trúc thư mục, quy ước locator/assertion/dữ liệu, luật bảo mật (chỉ `process.env`, không đọc `.env`), luật "không xoá assertion để test xanh".
- **Không nên:** secret, URL nội bộ nhạy cảm, đoạn văn dài chung chung, thông tin lỗi thời.

Tin code AI: **không tin, phải kiểm chứng** — đọc diff; kiểm tra API có trong docs; selector khớp DOM thật; `tsc --noEmit`; chạy test + `--repeat-each`; cố tình làm hỏng expected để chắc test có thể đỏ; kiểm tra không giảm assertion/tăng timeout bừa; review qua PR và CI như code của người.

---

### Q10 (Senior). Suite chạy 30 phút trên CI. Bạn tối ưu thế nào? / Speeding up a slow CI suite

**Trả lời (theo thứ tự ưu tiên):**
1. **Đo trước**: xem report — test nào chậm nhất, có `waitForTimeout` không.
2. **Phân tầng**: PR chạy `@smoke` (< 2–5 phút), nightly chạy full.
3. **Loại bỏ lãng phí**: đăng nhập 1 lần (`storageState`), chuẩn bị dữ liệu qua API thay vì UI, bỏ sleep.
4. **Song song**: `fullyParallel`, tăng `workers` nếu runner đủ mạnh; **sharding** nhiều job + `blob` reporter + `merge-reports`.
5. **Cài đặt nhanh**: cache npm, chỉ cài browser cần thiết, có thể dùng container image Playwright.
6. **Fail fast**: `tsc` trước; cân nhắc `maxFailures` cho PR.
7. Theo dõi test flaky — retry che giấu chi phí.

---

## Phần 2 — Tình huống thực tế / Real scenarios

### Tình huống 1 / Scenario 1: "Máy em xanh, CI đỏ ở bước đăng nhập" / Green locally, red on CI at login

**Bối cảnh:** Test CRM pass trên máy. Trên CI, `auth.setup.ts` timeout ở `expect(page).toHaveTitle(/Dashboard/)`.

**Các bước xử lý / Steps:**
1. **Đọc log** step test: thông báo lỗi + `Call log`. Nếu thấy `Thiếu biến môi trường CRM_PASSWORD` → secret chưa tới.
2. **Kiểm tra secrets:** tên có khớp chính xác (`CRM_PASSWORD` vs `CRM_PASS`)? Secret ở repository hay environment? Job có `environment: staging` chưa? PR có phải từ fork không?
3. **Kiểm tra workflow truyền biến:**
   ```yaml
   env:
     CRM_USER: ${{ secrets.CRM_USER }}
     CRM_PASSWORD: ${{ secrets.CRM_PASSWORD }}
   ```
4. Thêm kiểm tra **không lộ giá trị** để chẩn đoán:
   ```yaml
   - name: Check secrets present
     env:
       CRM_PASSWORD: ${{ secrets.CRM_PASSWORD }}
     run: |
       if [ -z "$CRM_PASSWORD" ]; then echo "CRM_PASSWORD is EMPTY"; exit 1; else echo "CRM_PASSWORD is set"; fi
   ```
5. Nếu biến có giá trị → tải artifact report, xem **screenshot lúc fail** (setup đã tắt trace để không lộ mật khẩu): có thông báo "Invalid email or password"? Có captcha/chặn IP? Trang chậm?
6. Sửa nguyên nhân (cập nhật secret, thêm `environment`, tăng `timeout` có lý do nếu site chậm từ runner).
7. Thêm `utils/env.ts` với `required()` để lần sau lỗi hiện rõ ngay.

---

### Tình huống 2 / Scenario 2: Mật khẩu xuất hiện trong report trên repo public / Password found in a public report

**Bối cảnh:** Một đồng nghiệp tải artifact `playwright-report` từ repo public và thấy mật khẩu tài khoản test CRM trong trace (action `fill`).

**Các bước xử lý (đúng thứ tự):**
1. **Rotate ngay**: đổi mật khẩu tài khoản test (và vô hiệu các phiên/token đang mở nếu hệ thống hỗ trợ). Coi như mật khẩu cũ đã bị lộ vĩnh viễn.
2. Cập nhật secret mới: `gh secret set CRM_PASSWORD` (hoặc qua Settings, hoặc trong environment `staging`).
3. **Xoá artifact/run** chứa trace cũ trong tab Actions.
4. Kiểm tra lịch sử truy cập tài khoản (đăng nhập lạ?).
5. **Sửa gốc rễ** trong config:
   ```ts
   projects: [
     { name: 'setup', testMatch: /.*\.setup\.ts/, use: { trace: 'off', video: 'off', screenshot: 'off' } },
     {
       name: 'chromium',
       use: { ...devices['Desktop Chrome'], storageState: '.auth/admin.json', trace: 'on-first-retry' },
       dependencies: ['setup'],
     },
   ],
   ```
   và xoá mọi đăng nhập UI trong `beforeEach`.
6. Workflow: `retention-days: 3`, không upload `.auth/`, không publish Pages public; cân nhắc chuyển repo/private hoặc tách tài khoản quyền thấp hơn.
7. Kiểm chứng: chạy lại với một test fail cố ý, tải report, mở trace → không còn thao tác nhập mật khẩu.
8. Ghi lại (post-mortem ngắn) và thêm mục "Secrets" vào `CLAUDE.md`/README.

---

### Tình huống 3 / Scenario 3: Nightly không chạy lúc 7h sáng như mong đợi / Nightly didn't run at 7 AM

**Bối cảnh:** Team viết `cron: '0 7 * * *'` mong chạy 7h sáng VN, nhưng run xuất hiện lúc 14h; vài hôm còn không thấy chạy; workflow cũng không chạy trên nhánh `develop`.

**Phân tích & xử lý:**
1. Cron dùng **UTC**: `0 7 * * *` = 07:00 UTC = **14:00 VN**. Sửa thành `0 0 * * *` (00:00 UTC = 07:00 VN), tốt hơn dùng phút lẻ `17 0 * * *` để giảm khả năng trễ.
2. `schedule` chỉ chạy workflow trên **nhánh mặc định** → muốn test `develop` mỗi đêm thì: đổi default branch, hoặc trong job checkout `develop`:
   ```yaml
   - uses: actions/checkout@v4
     with:
       ref: develop
   ```
3. Ngày không chạy: kiểm tra workflow có bị **disable** (tab Actions hiển thị cảnh báo; repo public lâu không hoạt động có thể bị tắt lịch) → bật lại. Chấp nhận rằng schedule có thể trễ khi GitHub tải cao.
4. Thêm `workflow_dispatch` để chạy bù bằng tay khi cần.
5. Thêm thông báo khi nightly fail để không ai bỏ lỡ.

---

### Tình huống 4 / Scenario 4: AI "sửa" test bằng cách xoá assertion / AI "fixed" a test by deleting assertions

**Bối cảnh:** Em nhờ Claude Code "làm cho test tạo customer pass". Diff cho thấy `await expect(customersPage.rowByCompany(company)).toBeVisible()` bị xoá và thêm `waitForTimeout(5000)`.

**Xử lý:**
1. **Từ chối diff** (không commit). Hỏi lại AI nguyên nhân gốc: chạy test, đọc lỗi/trace.
2. Bổ sung `CLAUDE.md`:
   ```markdown
   ## When changing code
   - Never delete or weaken assertions to make a test pass. Report the root cause instead.
   - Never add waitForTimeout. Use web-first assertions.
   ```
3. Prompt rõ ràng hơn: "Tìm nguyên nhân test fail. Chỉ báo cáo, không sửa file. Đưa bằng chứng từ error/trace."
4. Có thể do ô tìm kiếm của bảng cần thời gian lọc → giải pháp đúng là assertion web-first (đã có sẵn, tự chờ) hoặc chờ đúng điều kiện, không phải sleep.
5. Kiểm chứng sau khi sửa: `npx tsc --noEmit`, `npx playwright test tests/crm/customers.spec.ts --repeat-each=5`, và thử đổi tên công ty mong đợi sai → test phải **đỏ**.

---

👉 [Quay lại bài giảng / Back to lesson](./README.md) · [Bài tập / Practice](./bai-tap.md)
