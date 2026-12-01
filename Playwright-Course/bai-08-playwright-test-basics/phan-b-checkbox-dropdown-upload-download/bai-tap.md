# 5. Thực hành / Practice — Bài 8 (Phần B)

> Làm lần lượt từ dễ đến khó. Mỗi bài tự viết trước, **sau đó** mới xem đáp án ở cuối file.
> *Work through the exercises in order; try each one yourself before reading the solutions.*

Quy ước chung / Conventions:
- Tài khoản CRM lấy từ `process.env.CRM_USER` / `process.env.CRM_PASSWORD`.
- Dùng `LoginPage` ở [README mục 0](./README.md#0-chuẩn-bị-chung--common-setup).
- Không dùng `waitForTimeout`; dùng assertion web-first.
- Trang demo dùng chung: dữ liệu phải **duy nhất** (`Date.now()`) và không để lại rác.

---

## Bài 1 — Junior: Checkbox "Remember me"

**Đề bài / Task:** Trên `https://crm.anhtester.com/admin/authentication`, viết test:
1. Khẳng định "Remember me" ban đầu chưa tick.
2. `check()` → khẳng định đã tick. Gọi `check()` lần 2 → vẫn tick (chứng minh idempotent).
3. `setChecked(false)` → khẳng định không tick.
4. So sánh: gọi `click()` 2 lần và ghi nhận trạng thái cuối.

**Gợi ý / Hint:** `page.getByRole('checkbox', { name: 'Remember me' })`; `toBeChecked({ checked: false })`.

**Tiêu chí đạt / Acceptance criteria:**
- Không dùng `isChecked()` trong assertion.
- Test pass ổn định khi chạy 5 lần: `npx playwright test --repeat-each=5`.
- Có `test.step` cho từng bước.

---

## Bài 2 — Junior+: Form khảo sát với Radio và Select (setContent)

**Đề bài / Task:** Dùng `page.setContent` tạo form khảo sát gồm:
- Nhóm radio "Level": Junior / Middle / Senior.
- `<select>` "Language" (một lựa chọn): TypeScript (`ts`), Java (`java`), Python (`py`).
- `<select multiple>` "Tools": Playwright, Selenium, Cypress, Postman.
- Nút "Submit" ghi kết quả JSON vào `<pre id="result">`.

Viết test chọn Middle, Language bằng **label** "Python", Tools bằng **value** `['playwright','postman']`, submit và kiểm tra JSON.

**Gợi ý / Hint:** `getByRole('radio', { name })`, `selectOption({ label })`, `toHaveValues`, `JSON.parse(await locator.textContent())`.

**Tiêu chí đạt:**
- Kiểm tra radio cũ bị bỏ chọn khi chọn radio mới.
- Dùng đủ 3 cách chọn: value, label, index (ít nhất một lần index).
- Kết quả JSON so sánh bằng `toEqual`.

---

## Bài 3 — Middle: Component object cho bootstrap-select (CRM)

**Đề bài / Task:** Viết class `BootstrapSelect` (component object) và `CustomerFormPage` dùng nó. Trên `/admin/clients/client`:
1. Chọn Country = "Japan" bằng live search.
2. Chọn Currency (bootstrap-select `data-id="default_currency"`) — giá trị đầu tiên **khác** mặc định mà em thấy trên UI (ví dụ "EUR" nếu có).
3. Khẳng định cả nút hiển thị lẫn `<select>` ẩn đã cập nhật.
4. **Không bấm Save** (không tạo dữ liệu).

**Gợi ý:** scope bằng `page.locator('div.bootstrap-select', { has: toggle })`; ô search có thể không tồn tại với dropdown ngắn → kiểm tra `count()`.

**Tiêu chí đạt:**
- Test không chứa CSS selector trực tiếp — mọi selector nằm trong page/component object.
- Dùng regex khớp chính xác tên option (tránh "Japan" khớp tên khác).
- Không dùng `force: true`, không `selectOption` lên select ẩn.

---

## Bài 4 — Middle+: Upload nhiều kiểu & sự kiện filechooser

**Đề bài / Task:** Dùng `page.setContent` dựng một "Document uploader":
- `<input type=file multiple accept=".csv,.txt">` (ẩn bằng `display:none`) + nút "Browse..." gọi `input.click()`.
- Danh sách hiển thị `tên (size B)`; nếu có file không phải `.csv/.txt` thì hiện `<p role="alert">Invalid file: ...</p>`.

Viết **3 test**:
1. Upload 2 file từ **đĩa** (tạo bằng `fs` trong `testInfo.outputPath`) qua `setInputFiles` trên input ẩn.
2. Upload qua **`filechooser`** (click "Browse..."), kiểm tra `isMultiple()` là `true`, đưa vào 1 file buffer.
3. Upload file `virus.exe` (buffer) → thấy alert; sau đó `setInputFiles([])` → danh sách và alert biến mất.

**Gợi ý:** thứ tự `const p = page.waitForEvent('filechooser'); await click; const fc = await p;`.

**Tiêu chí đạt:**
- Không có đường dẫn tuyệt đối viết tay.
- Thứ tự Promise đúng.
- Kiểm tra kích thước file đúng byte.

---

## Bài 5 — Senior: Round-trip Download → Upload (CRM import)

**Đề bài / Task:** Trên `/admin/clients/import`:
1. Tải file **Download Sample**, lưu bằng `testInfo.outputPath`, đính kèm vào report.
2. Đọc **header** của file mẫu (bỏ BOM, xử lý `\r\n`).
3. Sinh một CSV mới **dùng đúng header đó**, thêm 1 dòng dữ liệu duy nhất (Company = `PW RT <timestamp>`, các cột khác để trống hoặc email duy nhất nếu có cột Email).
4. Upload bằng buffer, bấm **Simulate Import** (không ghi DB), khẳng định bản xem trước có company vừa tạo.
5. Đóng gói thành fixture `downloads` cung cấp hàm `save(download)` trả về `{ path, text }`.

**Gợi ý:** `test.extend<{ downloads: ... }>`; quote giá trị CSV bằng `"` và escape `"` thành `""`.

**Tiêu chí đạt:**
- Không hardcode header — test vẫn đúng nếu CRM đổi thứ tự cột.
- Không tạo dữ liệu thật (Simulate).
- Fixture tái sử dụng được; code chia lớp: fixture / page object / test.

---

# Đáp án / Solutions

## Đáp án Bài 1 — Junior

```ts
// tests/b8b-ex1-remember.spec.ts
import { test, expect } from '@playwright/test';

test('Remember me: check, setChecked, click toggle', async ({ page }) => {
  const remember = page.getByRole('checkbox', { name: 'Remember me' });

  await test.step('Mở trang login / open login', async () => {
    await page.goto('https://crm.anhtester.com/admin/authentication');
    await expect(remember).not.toBeChecked();
  });

  await test.step('check() idempotent', async () => {
    await remember.check();
    await expect(remember).toBeChecked();
    await remember.check();                 // không đảo lại / does not toggle back
    await expect(remember).toBeChecked();
  });

  await test.step('setChecked(false)', async () => {
    await remember.setChecked(false);
    await expect(remember).toBeChecked({ checked: false });
  });

  await test.step('click() chỉ đảo trạng thái / click toggles', async () => {
    await remember.click();                 // false -> true
    await remember.click();                 // true  -> false
    await expect(remember).not.toBeChecked();
  });
});
```

**Giải thích / Explanation:**
- `check()` gọi 2 lần vẫn tick → **idempotent** (lặp lại không đổi kết quả). `click()` 2 lần thì quay về trạng thái ban đầu → chứng minh click chỉ "toggle".
- `test.step` giúp HTML report hiển thị từng bước rõ ràng.
- Chạy `npx playwright test b8b-ex1 --repeat-each=5` → `5 passed`.

---

## Đáp án Bài 2 — Junior+

```ts
// tests/b8b-ex2-survey.spec.ts
import { test, expect } from '@playwright/test';

const html = `
  <form id="f">
    <fieldset><legend>Level</legend>
      <label><input type="radio" name="level" value="junior" checked> Junior</label>
      <label><input type="radio" name="level" value="middle"> Middle</label>
      <label><input type="radio" name="level" value="senior"> Senior</label>
    </fieldset>
    <label for="lang">Language</label>
    <select id="lang">
      <option value="ts">TypeScript</option>
      <option value="java">Java</option>
      <option value="py">Python</option>
    </select>
    <label for="tools">Tools</label>
    <select id="tools" multiple>
      <option value="playwright">Playwright</option>
      <option value="selenium">Selenium</option>
      <option value="cypress">Cypress</option>
      <option value="postman">Postman</option>
    </select>
    <button type="submit">Submit</button>
  </form>
  <pre id="result"></pre>
  <script>
    f.onsubmit = (e) => {
      e.preventDefault();
      result.textContent = JSON.stringify({
        level: f.querySelector('input[name=level]:checked').value,
        language: lang.value,
        tools: [...tools.selectedOptions].map(o => o.value),
      });
    };
  </script>`;

test('survey form', async ({ page }) => {
  await page.setContent(html);
  const junior = page.getByRole('radio', { name: 'Junior' });
  const middle = page.getByRole('radio', { name: 'Middle' });
  const language = page.getByLabel('Language');
  const tools = page.getByLabel('Tools');

  await middle.check();
  await expect(middle).toBeChecked();
  await expect(junior).not.toBeChecked();          // radio cũ tự bỏ chọn

  await language.selectOption({ index: 1 });       // index -> Java
  await expect(language).toHaveValue('java');
  await language.selectOption({ label: 'Python' }); // label
  await expect(language).toHaveValue('py');

  await tools.selectOption(['playwright', 'postman']); // value
  await expect(tools).toHaveValues(['playwright', 'postman']);

  await page.getByRole('button', { name: 'Submit' }).click();
  await expect(page.locator('#result')).not.toBeEmpty();
  const data = JSON.parse((await page.locator('#result').textContent())!);
  expect(data).toEqual({ level: 'middle', language: 'py', tools: ['playwright', 'postman'] });
});
```

**Giải thích:**
- Biến `lang`, `tools`, `f`, `result` trong script là id phần tử (trình duyệt tự tạo biến toàn cục theo id).
- `expect(...).not.toBeEmpty()` chờ kết quả xuất hiện **trước** khi đọc `textContent()` (đọc một lần, không retry) → tránh flaky.
- Dùng đủ index (Java), label (Python), value (tools).

---

## Đáp án Bài 3 — Middle

```ts
// pages/components/bootstrap-select.ts
import { type Page, type Locator, expect } from '@playwright/test';

const escapeRegex = (s: string) => s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');

export class BootstrapSelect {
  readonly toggle: Locator;
  readonly wrapper: Locator;
  readonly nativeSelect: Locator;

  constructor(page: Page, readonly dataId: string) {
    this.toggle = page.locator(`button[data-id="${dataId}"]`);
    this.wrapper = page.locator('div.bootstrap-select', { has: this.toggle });
    this.nativeSelect = page.locator(`select[id="${dataId}"]`);
  }

  async choose(text: string) {
    await this.toggle.click();
    const search = this.wrapper.locator('.bs-searchbox input');
    if (await search.count()) await search.fill(text);
    await this.wrapper
      .locator('.dropdown-menu li a')
      .filter({ hasText: new RegExp(`^\\s*${escapeRegex(text)}\\s*$`) })
      .click();
  }

  async expectSelected(text: string) {
    await expect(this.toggle).toContainText(text);
    await expect(this.nativeSelect.locator('option:checked')).toHaveText(new RegExp(escapeRegex(text)));
  }
}
```

```ts
// pages/customer-form.page.ts
import { type Page } from '@playwright/test';
import { BootstrapSelect } from './components/bootstrap-select';

export class CustomerFormPage {
  readonly country: BootstrapSelect;
  readonly currency: BootstrapSelect;

  constructor(private readonly page: Page) {
    this.country = new BootstrapSelect(page, 'country');
    this.currency = new BootstrapSelect(page, 'default_currency');
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients/client');
  }
}
```

```ts
// tests/b8b-ex3-bootstrap-select.spec.ts
import { test } from '@playwright/test';
import { LoginPage } from '../pages/login.page';
import { CustomerFormPage } from '../pages/customer-form.page';

test('Country & Currency bootstrap-select', async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);

  const form = new CustomerFormPage(page);
  await form.goto();

  await form.country.choose('Japan');
  await form.country.expectSelected('Japan');

  await form.currency.choose('EUR');           // thay bằng giá trị em thấy trên UI
  await form.currency.expectSelected('EUR');
  // Không Save → không tạo dữ liệu / no save, no data created
});
```

**Giải thích:**
- `wrapper` dùng `{ has: toggle }` để chỉ lấy đúng khung chứa nút của dropdown đó — form có nhiều bootstrap-select.
- `search.count()` = 0 khi dropdown không bật live search (Currency có ít lựa chọn) → bỏ bước gõ.
- Regex `^\s*Japan\s*$` khớp chính xác. `escapeRegex` an toàn với tên có ký tự đặc biệt như "Congo (Brazzaville)".
- Nếu text Currency trên CRM khác (ví dụ "EUR €"), `toContainText` vẫn đúng còn regex ở `choose` cần dùng text đầy đủ — hãy Inspect.

---

## Đáp án Bài 4 — Middle+

```ts
// tests/b8b-ex4-uploader.spec.ts
import { test, expect } from '@playwright/test';
import fs from 'node:fs/promises';

const html = `
  <input id="fi" type="file" multiple accept=".csv,.txt" style="display:none">
  <button id="browse">Browse...</button>
  <ul id="files"></ul>
  <div id="err"></div>
  <script>
    browse.onclick = () => fi.click();
    fi.onchange = () => {
      const list = [...fi.files];
      files.innerHTML = list.map(f => '<li>' + f.name + ' (' + f.size + ' B)</li>').join('');
      const bad = list.filter(f => !/\\.(csv|txt)$/i.test(f.name));
      err.innerHTML = bad.length ? '<p role="alert">Invalid file: ' + bad.map(f => f.name).join(', ') + '</p>' : '';
    };
  </script>`;

test.beforeEach(async ({ page }) => {
  await page.setContent(html);
});

test('upload 2 file từ đĩa vào input ẩn / disk files into hidden input', async ({ page }, testInfo) => {
  const a = testInfo.outputPath('a.csv');
  const b = testInfo.outputPath('b.txt');
  await fs.writeFile(a, 'x,y\n1,2');     // 7 bytes
  await fs.writeFile(b, 'hello');        // 5 bytes

  await page.locator('#fi').setInputFiles([a, b]); // input ẩn vẫn nhận được
  await expect(page.locator('#files li')).toHaveText(['a.csv (7 B)', 'b.txt (5 B)']);
  await expect(page.getByRole('alert')).toHaveCount(0);
});

test('upload qua filechooser / via filechooser', async ({ page }) => {
  const chooserPromise = page.waitForEvent('filechooser');
  await page.getByRole('button', { name: 'Browse...' }).click();
  const chooser = await chooserPromise;

  expect(chooser.isMultiple()).toBe(true);
  await chooser.setFiles({ name: 'notes.txt', mimeType: 'text/plain', buffer: Buffer.from('Xin chào') });
  // 'Xin chào' = 9 byte UTF-8 vì "à" chiếm 2 byte
  await expect(page.locator('#files li')).toHaveText(['notes.txt (9 B)']);
});

test('file không hợp lệ rồi xoá / invalid file then clear', async ({ page }) => {
  const input = page.locator('#fi');
  await input.setInputFiles({ name: 'virus.exe', mimeType: 'application/octet-stream', buffer: Buffer.from('MZ') });
  await expect(page.getByRole('alert')).toHaveText('Invalid file: virus.exe');

  await input.setInputFiles([]);
  await expect(page.locator('#files li')).toHaveCount(0);
  await expect(page.getByRole('alert')).toHaveCount(0);
});
```

**Giải thích:**
- `setInputFiles` không yêu cầu input hiển thị → làm việc được với `display:none`.
- Thuộc tính `accept` chỉ là **gợi ý** cho hộp thoại OS; `setInputFiles` vẫn gán được `.exe` → đây chính là lý do phải test validate phía client/server.
- Byte UTF-8: "Xin chào" = 8 ký tự nhưng `à` = 2 byte → 9 byte. Lưu ý chuyện encoding khi assert kích thước.
- `beforeEach` dựng trang chung cho 3 test; mỗi test có `page` riêng nên độc lập.

---

## Đáp án Bài 5 — Senior

```ts
// fixtures/downloads.fixture.ts
import { test as base, type Download } from '@playwright/test';
import fs from 'node:fs/promises';

type SavedDownload = { path: string; text: string; name: string };
type DownloadsFixture = { save(download: Download): Promise<SavedDownload> };

export const test = base.extend<{ downloads: DownloadsFixture }>({
  downloads: async ({}, use, testInfo) => {
    await use({
      async save(download) {
        const failure = await download.failure();
        if (failure) throw new Error(`Download failed: ${failure}`);
        const name = download.suggestedFilename();
        const path = testInfo.outputPath(name);
        await download.saveAs(path);
        await testInfo.attach(name, { path });
        const text = (await fs.readFile(path, 'utf-8')).replace(/^\uFEFF/, '');
        return { path, text, name };
      },
    });
  },
});
export { expect } from '@playwright/test';
```

```ts
// pages/customer-import.page.ts
import { type Page, type Locator, type Download } from '@playwright/test';

export class CustomerImportPage {
  readonly fileInput: Locator;
  readonly simulateButton: Locator;
  readonly downloadSampleControl: Locator;

  constructor(private readonly page: Page) {
    // ⚠️ Xác nhận bằng DevTools / confirm in DevTools
    this.fileInput = page.locator('input[type="file"][name="file_csv"]');
    this.simulateButton = page.getByRole('button', { name: 'Simulate Import' });
    this.downloadSampleControl = page.getByRole('button', { name: /Download Sample/i })
      .or(page.getByRole('link', { name: /Download Sample/i }))
      .first();
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients/import');
  }

  async downloadSample(): Promise<Download> {
    const p = this.page.waitForEvent('download');
    await this.downloadSampleControl.click();
    return p;
  }

  async simulateImport(fileName: string, csv: string) {
    await this.fileInput.setInputFiles({ name: fileName, mimeType: 'text/csv', buffer: Buffer.from(csv, 'utf-8') });
    await this.simulateButton.click();
  }
}
```

```ts
// utils/csv.ts
export const parseHeader = (text: string): string[] =>
  text.split(/\r?\n/)[0].split(',').map(h => h.trim().replace(/^"|"$/g, ''));

const quote = (v: string) => `"${v.replace(/"/g, '""')}"`;

export function buildCsv(header: string[], row: Record<string, string>): string {
  const line = header.map(h => quote(row[h] ?? '')).join(',');
  return `${header.map(quote).join(',')}\n${line}\n`;
}
```

```ts
// tests/b8b-ex5-roundtrip.spec.ts
import { test, expect } from '../fixtures/downloads.fixture';
import { LoginPage } from '../pages/login.page';
import { CustomerImportPage } from '../pages/customer-import.page';
import { parseHeader, buildCsv } from '../utils/csv';

test('download sample -> build CSV -> simulate import', async ({ page, downloads }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);

  const importPage = new CustomerImportPage(page);
  await importPage.goto();

  const sample = await test.step('Tải file mẫu / download sample', async () => {
    const saved = await downloads.save(await importPage.downloadSample());
    expect(saved.name).toMatch(/\.csv$/i);
    return saved;
  });

  const header = parseHeader(sample.text);
  expect(header.length).toBeGreaterThan(1);
  const companyCol = header.find(h => /company/i.test(h));
  expect(companyCol, 'Sample phải có cột Company').toBeDefined();

  const stamp = Date.now();
  const company = `PW RT ${stamp}`;
  const row: Record<string, string> = { [companyCol!]: company };
  const emailCol = header.find(h => /email/i.test(h));
  if (emailCol) row[emailCol] = `pw.rt.${stamp}@example.test`;

  await test.step('Upload & simulate', async () => {
    await importPage.simulateImport(`roundtrip-${stamp}.csv`, buildCsv(header, row));
    await expect(page.getByText(company)).toBeVisible();
  });
});
```

**Giải thích:**
- **Fixture** `downloads` gom logic lặp lại: kiểm tra `failure()`, lưu vào `outputPath`, đính kèm report, đọc text và bỏ BOM. Test chỉ gọi `downloads.save(...)`.
- `downloadSample()` trả về **promise đã đăng ký trước click** — test không thể dùng sai thứ tự.
- Header đọc **động** từ file mẫu, tìm cột bằng regex → CRM đổi thứ tự cột vẫn chạy.
- `buildCsv` quote mọi giá trị và escape `"` → an toàn với dấu phẩy/dấu ngoặc kép.
- **Simulate Import** chỉ hiển thị bản xem trước, không ghi DB → không cần dọn dẹp. Nếu chuyển sang "Import" thật, phải thêm `afterEach` xoá khách hàng `company`.
- Phân lớp rõ: `fixtures/` (hạ tầng), `pages/` (UI), `utils/` (logic thuần, có thể unit test riêng), `tests/` (kịch bản).

---

⬅️ [Quay lại bài giảng / Back to lesson](./README.md) · ➡️ [Phỏng vấn / Interview](./phong-van.md)
