# 5. Thực hành / Practice — Bài 9 (Phần B)

> Quay lại bài học: [README.md](./README.md) · Câu hỏi phỏng vấn: [phong-van.md](./phong-van.md)

Các bài tập đi từ dễ đến khó. Hãy **tự làm trước**, chỉ xem đáp án khi đã thử ít nhất 20–30 phút. Trên CRM, nhớ: dữ liệu duy nhất (`Date.now()`), tài khoản qua `process.env.CRM_USER` / `process.env.CRM_PASSWORD`, và **dọn dẹp** sau khi chạy.
*Try first, then check the solutions. On the shared CRM: unique data, env credentials, cleanup.*

Các đáp án dùng lại `LoginPage`, `openHtml` (README mục 0), `CustomersPage` (mục 1.3 + 6.3), `DataTable` (mục 5.3 + 8.3) và `utils/date.ts` (mục 7).

---

## Bài 1 — Junior: Ba loại hộp thoại / Three kinds of dialogs

**Đề bài / Task:** Dùng `page.setContent()` tạo trang có 3 nút **Alert**, **Confirm**, **Prompt** và một đoạn `<p id="result">`:
- Alert: hiện `alert('Hello')` rồi ghi `result = 'alert closed'`.
- Confirm: `confirm('Proceed?')` → ghi `'yes'` hoặc `'no'`.
- Prompt: `prompt('Age?', '18')` → ghi số tuổi hoặc `'cancelled'`.

Viết 4 test: (a) alert — kiểm tra message; (b) confirm bấm OK → `yes`; (c) confirm bấm Cancel → `no`; (d) prompt gõ `30` → `30`, đồng thời kiểm tra `defaultValue` là `18`.

**Gợi ý / Hint:** `page.once('dialog', ...)` đăng ký **trước** click; lưu `message`/`defaultValue` ra biến rồi assert bên ngoài listener.

**Tiêu chí đạt / Done when:**
- 4 test pass, không dùng `waitForTimeout`.
- Mỗi test đăng ký listener trước hành động; listener luôn gọi `accept` hoặc `dismiss`.
- Kiểm tra cả **hậu quả** trên trang (`#result`) chứ không chỉ message.

---

## Bài 2 — Junior+: Tab mới và iFrame / New tab and iframe

**Đề bài / Task:** Tạo trang bằng `setContent` gồm:
1. Link `Contact us` mở `https://book.anhtester.com/contact` ở **tab mới**.
2. Một `<iframe title="Feedback">` (dùng `srcdoc`) chứa ô `<label>Your name <input></label>`, nút `Send`; bấm Send thì trong iframe hiện `Thanks, <tên>`.

Viết test: mở tab Contact, kiểm tra URL, đóng tab; quay lại trang gốc gõ tên vào iframe, bấm Send, kiểm tra lời cảm ơn; chứng minh `page.getByText('Thanks')` (không qua iframe) **không** thấy gì.

**Gợi ý:** `page.waitForEvent('popup')`; `page.getByTitle('Feedback').contentFrame()`.

**Tiêu chí đạt:**
- Promise popup được tạo trước click; dùng biến tab mới để assert; tab mới được đóng.
- Thao tác iframe dùng `contentFrame()` hoặc `frameLocator`, locator ưu tiên `getByLabel`/`getByRole`.
- Có assertion chứng minh trang cha không thấy nội dung iframe.

---

## Bài 3 — Middle: Đọc bảng Customers theo tên cột / Read the Customers table by column name

**Đề bài / Task (CRM):**
1. Đăng nhập, tạo khách hàng `PW Ex3 <timestamp>` với Phone `0912345678`.
2. Vào `/admin/clients`, tìm kiếm khách hàng đó bằng ô Search.
3. Viết hàm `readRow(table, rowText)` trả về object `{ [header]: cellText }` cho **một** dòng (theo tên header, không cứng chỉ số).
4. Assert: `Company` chứa tên đã tạo, `Phone` = `0912345678`, toggle trong cột `Active` đang **bật** (checked).
5. Xoá khách hàng (confirm gốc) để dọn dẹp — kể cả khi assertion ở bước 4 fail.

**Gợi ý:** `thead th` → mảng header; `tbody tr` + `filter({ hasText })`; checkbox trong ô Active; `try/finally` cho cleanup.

**Tiêu chí đạt:**
- Không có chỉ số cột cứng trong test (chỉ số được tính từ header).
- Có chờ bảng load trước khi dùng `allInnerTexts()`.
- Cleanup chạy trong `finally` (hoặc `test.afterEach`).

---

## Bài 4 — Middle+: Sắp xếp và bảng động / Sorting and the dynamic table

**Đề bài / Task (CRM, chỉ đọc — không tạo dữ liệu):**
1. Ở `/admin/clients`, sắp xếp cột **Company** tăng dần, kiểm tra trang hiện tại đúng thứ tự (không phân biệt hoa thường); sau đó giảm dần, kiểm tra tương tự.
2. Gõ một từ khoá không tồn tại, **chờ response** DataTables, kiểm tra bảng rỗng; xoá từ khoá.
3. Đọc tổng số bản ghi từ dòng `#clients_info` ("... of **N** entries") và so sánh với tổng do **DataTables API** trong trang trả về (dùng `evaluate`).

**Gợi ý:** `aria-sort` trên `<th>`; `[...arr].sort(...)`; `page.waitForResponse`; regex `/of ([\d,]+) entries/`; `$(table).DataTable().page.info().recordsDisplay`.

**Tiêu chí đạt:**
- Không có `arr.sort()` làm thay đổi mảng gốc; không `waitForTimeout`.
- Promise `waitForResponse` tạo **trước** khi gõ.
- `evaluate` chỉ dùng để **đọc**, có comment lý do.

---

## Bài 5 — Senior: Component lịch trong Shadow DOM + múi giờ / Shadow-DOM calendar component + timezone

**Đề bài / Task:** Một web component `<date-field>` (shadow root **open**) gồm ô `Booking date` (readonly), nút `Previous month` / `Next month`, tiêu đề tháng (`December 2026`), các nút ngày có `data-date="YYYY-MM-DD"`. Khi chọn ngày, component ghi giá trị vào input và `localStorage['bookingDate']`. (Dùng HTML trong đáp án; phục vụ bằng `openHtml` để có `localStorage`.)

Yêu cầu:
1. Viết Component Object `DatePicker(host: Locator)` với `open()`, `goToMonth(date)`, `pick(date)` — điều hướng được **cả hai chiều**, có giới hạn số lần bấm.
2. Viết hàm thuần `lastDayOfNextMonth(today: Date): Date` theo giờ `Asia/Ho_Chi_Minh`.
3. Viết test **tham số hoá** cho 3 ngày "hôm nay" cố định (dùng `page.clock`): `2026-11-27`, `2027-01-31` (→ tháng 2 không nhuận), `2028-01-15` (→ tháng 2 năm nhuận), chọn "ngày cuối tháng sau"; assert input và `localStorage` (đọc bằng `evaluate`).
4. Đặt `timezoneId: 'Asia/Ho_Chi_Minh'`.

**Gợi ý:** CSS/getBy* tự xuyên open shadow root; `Date.UTC(y, m, 0)` cho "ngày cuối tháng"; `for (const c of cases) test(...)`.

**Tiêu chí đạt:**
- Kết quả đúng: `2026-12-31`, `2027-02-28`, `2028-02-29`.
- Không phụ thuộc ngày chạy thật hay múi giờ của máy chạy.
- Component Object không lộ chi tiết DOM ra test; không dùng `evaluate` để click.

---

# Đáp án / Solutions

## Đáp án Bài 1

```ts
import { test, expect } from '@playwright/test';

const html = `
  <button onclick="alert('Hello'); r.textContent = 'alert closed'">Alert</button>
  <button onclick="r.textContent = confirm('Proceed?') ? 'yes' : 'no'">Confirm</button>
  <button onclick="const a = prompt('Age?', '18'); r.textContent = a === null ? 'cancelled' : a">Prompt</button>
  <p id="result"></p>
  <script>const r = document.querySelector('#result');</script>`;

test.beforeEach(async ({ page }) => {
  await page.setContent(html);
});

test('alert shows Hello', async ({ page }) => {
  let message = '';
  page.once('dialog', async (d) => { message = d.message(); await d.accept(); });
  await page.getByRole('button', { name: 'Alert' }).click();
  await expect(page.locator('#result')).toHaveText('alert closed');
  expect(message).toBe('Hello');
});

test('confirm OK -> yes', async ({ page }) => {
  page.once('dialog', (d) => d.accept());
  await page.getByRole('button', { name: 'Confirm' }).click();
  await expect(page.locator('#result')).toHaveText('yes');
});

test('confirm Cancel -> no', async ({ page }) => {
  page.once('dialog', (d) => d.dismiss());
  await page.getByRole('button', { name: 'Confirm' }).click();
  await expect(page.locator('#result')).toHaveText('no');
});

test('prompt default 18, answer 30', async ({ page }) => {
  let defaultValue = '';
  page.once('dialog', async (d) => { defaultValue = d.defaultValue(); await d.accept('30'); });
  await page.getByRole('button', { name: 'Prompt' }).click();
  await expect(page.locator('#result')).toHaveText('30');
  expect(defaultValue).toBe('18');
});
```

**Giải thích / Explanation**
1. `beforeEach` tạo lại trang cho mỗi test → các test độc lập.
2. Biến `r` khai báo trong `<script>` ở cuối; các `onclick` chỉ chạy khi bấm nên lúc đó `r` đã tồn tại.
3. Mỗi test dùng `page.once` **trước** click, và luôn `accept`/`dismiss`.
4. Giá trị đọc từ dialog được lưu ra biến, assert **sau** khi `#result` đã đổi (nghĩa là dialog đã được xử lý xong).
5. Test confirm Cancel chứng minh: không có `dismiss` thì Playwright vẫn tự dismiss — nhưng viết rõ ra giúp người đọc hiểu ý đồ.

---

## Đáp án Bài 2

```ts
import { test, expect } from '@playwright/test';

test('new tab + iframe form', async ({ page }) => {
  await page.setContent(`
    <a href="https://book.anhtester.com/contact" target="_blank">Contact us</a>
    <iframe title="Feedback" srcdoc="
      <label>Your name <input id='n'></label>
      <button onclick=&quot;document.querySelector('#msg').textContent = 'Thanks, ' + document.querySelector('#n').value&quot;>Send</button>
      <p id='msg'></p>"></iframe>`);

  // 1) Tab mới / New tab
  const popupPromise = page.waitForEvent('popup');
  await page.getByRole('link', { name: 'Contact us' }).click();
  const contact = await popupPromise;
  await expect(contact).toHaveURL(/\/contact$/);
  await contact.close();

  // 2) iFrame
  const feedback = page.getByTitle('Feedback').contentFrame();
  await feedback.getByLabel('Your name').fill('Lan');
  await feedback.getByRole('button', { name: 'Send' }).click();
  await expect(feedback.getByText('Thanks, Lan')).toBeVisible();

  // 3) Trang cha không nhìn xuyên iframe / parent can't see inside
  await expect(page.getByText('Thanks, Lan')).toHaveCount(0);
});
```

**Giải thích**
1. Trong `srcdoc="..."` thầy dùng `'` cho thuộc tính bên trong và `&quot;` cho thuộc tính `onclick` (vì đang ở trong dấu `"` của `srcdoc`). Trình duyệt giải mã `&quot;` thành `"` trước khi tạo document của iframe.
2. `popupPromise` tạo trước click → không race; `contact.close()` dọn tab.
3. `getByTitle('Feedback').contentFrame()` → `FrameLocator`; bên trong dùng `getByLabel`/`getByRole`.
4. Assertion cuối chứng minh locator của `page` không thấy nội dung trong iframe.

---

## Đáp án Bài 3

```ts
import { test, expect, type Locator } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

async function readRow(table: Locator, rowText: string): Promise<Record<string, string>> {
  const row = table.locator('tbody tr').filter({ hasText: rowText });
  await expect(row).toHaveCount(1);                                     // chờ + đảm bảo duy nhất
  const headers = (await table.locator('thead th').allInnerTexts()).map((h) => h.trim());
  const cells = (await row.locator('td').allInnerTexts()).map((c) => c.trim());
  return Object.fromEntries(headers.map((h, i) => [h, cells[i] ?? '']));
}

async function cellOf(table: Locator, rowText: string, header: string): Promise<Locator> {
  const headers = (await table.locator('thead th').allInnerTexts()).map((h) => h.trim());
  const index = headers.indexOf(header);
  if (index < 0) throw new Error(`Column "${header}" not found`);
  return table.locator('tbody tr').filter({ hasText: rowText }).locator('td').nth(index);
}

test('customer row read by column names', async ({ page }) => {
  const company = `PW Ex3 ${Date.now()}`;
  await new LoginPage(page).login();
  const customers = new CustomersPage(page);
  await customers.createCustomer(company, '0912345678');

  try {
    await customers.goto();
    await customers.searchFor(company);

    const row = await readRow(customers.table, company);
    console.log(row);
    expect(row['Company']).toContain(company);
    expect(row['Phone']).toBe('0912345678');

    const active = await cellOf(customers.table, company, 'Active');
    await expect(active.locator('input[type="checkbox"]')).toBeChecked();
  } finally {
    await customers.goto();
    await customers.searchFor(company);
    await customers.deleteCustomer(company);                           // confirm gốc được accept
  }
});
```

**Giải thích**
1. `readRow` dùng `expect(row).toHaveCount(1)` vừa để **chờ** bảng load, vừa đảm bảo đúng 1 dòng (tránh đọc nhầm).
2. Header được đọc sau khi dòng đã hiện → `allInnerTexts()` an toàn.
3. `Object.fromEntries` ghép header với ô → truy cập bằng `row['Phone']`, không cứng chỉ số.
4. `Company` dùng `toContain` vì ô có thể chứa thêm chữ ẩn của row-options.
5. Cột Active là toggle → kiểm tra `toBeChecked()` trên checkbox (khách mới tạo mặc định active trong Perfex).
6. `finally` đảm bảo luôn xoá khách hàng; `deleteCustomer` đã xử lý `confirm()` bằng `page.once('dialog')`.

---

## Đáp án Bài 4

```ts
import { test, expect, type Locator } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

const base = { sensitivity: 'base' } as const;

async function companyNames(table: Locator): Promise<string[]> {
  const headers = (await table.locator('thead th').allInnerTexts()).map((h) => h.trim());
  const idx = headers.indexOf('Company');
  const cells = table.locator(`tbody tr td:nth-child(${idx + 1})`);
  return (await cells.allInnerTexts()).map((t) => t.split('\n')[0].trim());
}

test('sorting, empty search and total count', async ({ page }) => {
  await new LoginPage(page).login();
  const customers = new CustomersPage(page);
  await customers.goto();

  // 1) Sort asc / desc
  await customers.sortBy('Company', 'ascending');
  const asc = await companyNames(customers.table);
  expect(asc).toEqual([...asc].sort((a, b) => a.localeCompare(b, undefined, base)));

  await customers.sortBy('Company', 'descending');
  const desc = await companyNames(customers.table);
  expect(desc).toEqual([...desc].sort((a, b) => b.localeCompare(a, undefined, base)));

  // 2) Empty search with network wait
  const responsePromise = page.waitForResponse(
    (r) => r.url().includes('/admin/clients/table') && r.ok(),
  );
  await customers.search.fill(`no-such-company-${Date.now()}`);
  await responsePromise;
  await expect(customers.table.locator('td.dataTables_empty')).toBeVisible();
  await customers.search.clear();
  await expect(customers.table.locator('td.dataTables_empty')).toHaveCount(0);

  // 3) Total from info text vs DataTables API
  const info = page.locator('#clients_info');
  await expect(info).toContainText(/of [\d,]+ entries/);
  const match = (await info.innerText()).match(/of ([\d,]+) entries/);
  const fromInfo = Number(match![1].replace(/,/g, ''));

  // Đọc trạng thái nội bộ của DataTables — không có API Playwright tương đương (chỉ đọc)
  const fromApi = await customers.table.evaluate((table) => {
    const $ = (window as any).jQuery;
    return $(table).DataTable().page.info().recordsDisplay as number;
  });
  expect(fromApi).toBe(fromInfo);
});
```

**Giải thích**
1. `sortBy` (README mục 6.3) bấm header tới khi `aria-sort` đúng và chờ `#clients_processing` ẩn → đọc dữ liệu sau khi bảng đã ổn định.
2. `[...asc].sort(...)` — sao chép trước khi sort; nếu viết `asc.sort()` thì assertion luôn đúng.
3. `split('\n')[0]` bỏ phần chữ row-options có thể lẫn trong ô Company.
4. ⚠️ Thứ tự sort phía server (MySQL collation) có thể khác `localeCompare` với ký tự đặc biệt/dấu tiếng Việt. Nếu gặp khác biệt, hãy dùng bộ so sánh đơn giản hơn (vd. chỉ so sánh `toLowerCase()`) và ghi chú lý do — đây là chỗ Senior phải hiểu hệ thống chứ không chỉ "cho test pass".
5. `waitForResponse` tạo trước `fill`; `r.ok()` = status 200–299.
6. `evaluate` chạy trên `<table>` (tham số `table`), gọi DataTables API của chính trang — chỉ đọc, có comment lý do.

---

## Đáp án Bài 5

**HTML của component (phục vụ bằng `openHtml`):**

```ts
// fixtures/dateFieldHtml.ts
export const dateFieldHtml = `
<date-field></date-field>
<script>
  const pad = (n) => String(n).padStart(2, '0');
  customElements.define('date-field', class extends HTMLElement {
    connectedCallback() {
      const root = this.attachShadow({ mode: 'open' });
      root.innerHTML =
        '<label>Booking date <input readonly></label>' +
        '<div class="cal" hidden>' +
        '<button aria-label="Previous month">‹</button><span class="title"></span>' +
        '<button aria-label="Next month">›</button><div class="days"></div></div>';
      const input = root.querySelector('input');
      const cal = root.querySelector('.cal');
      let view = new Date(); view.setDate(1);
      const render = () => {
        root.querySelector('.title').textContent = view.toLocaleString('en-US', { month: 'long', year: 'numeric' });
        const days = root.querySelector('.days'); days.innerHTML = '';
        const n = new Date(view.getFullYear(), view.getMonth() + 1, 0).getDate();
        for (let i = 1; i <= n; i++) {
          const iso = view.getFullYear() + '-' + pad(view.getMonth() + 1) + '-' + pad(i);
          const b = document.createElement('button');
          b.textContent = String(i); b.dataset.date = iso;
          b.onclick = () => { input.value = iso; localStorage.setItem('bookingDate', iso); cal.hidden = true; };
          days.appendChild(b);
        }
      };
      input.onclick = () => { cal.hidden = false; render(); };
      root.querySelector('[aria-label="Next month"]').onclick = () => { view = new Date(view.getFullYear(), view.getMonth() + 1, 1); render(); };
      root.querySelector('[aria-label="Previous month"]').onclick = () => { view = new Date(view.getFullYear(), view.getMonth() - 1, 1); render(); };
    }
  });
</script>`;
```

**Hàm ngày thuần (Node):**

```ts
// utils/date.ts (bổ sung)
export function lastDayOfNextMonth(today: Date): Date {
  const { year, month } = vnParts(today);                // month: '01'..'12' theo giờ VN
  // Date.UTC(y, m, 0): ngày 0 của tháng (0-based) m = ngày cuối của tháng m-1.
  // Với m = tháng hiện tại (1-based) + 1 → ngày cuối của tháng sau.
  const last = new Date(Date.UTC(Number(year), Number(month) + 1, 0));
  // Trả về 12:00 trưa giờ VN của ngày đó để không bị lệch ngày khi format.
  return new Date(`${last.toISOString().slice(0, 10)}T12:00:00+07:00`);
}

export function monthTitle(date: Date): string {
  return date.toLocaleString('en-US', { month: 'long', year: 'numeric', timeZone: 'Asia/Ho_Chi_Minh' });
}
```

**Component Object:**

```ts
// pages/components/DatePicker.ts
import { expect, type Locator } from '@playwright/test';
import { vnIsoDate, vnParts, monthTitle } from '../../utils/date';

const MONTHS = ['January', 'February', 'March', 'April', 'May', 'June',
  'July', 'August', 'September', 'October', 'November', 'December'];

export class DatePicker {
  private readonly input: Locator;
  private readonly title: Locator;
  private readonly next: Locator;
  private readonly prev: Locator;

  constructor(private readonly host: Locator) {          // host = <date-field>
    this.input = host.getByLabel('Booking date');        // getBy* tự xuyên open shadow root
    this.title = host.locator('.title');
    this.next = host.getByRole('button', { name: 'Next month' });
    this.prev = host.getByRole('button', { name: 'Previous month' });
  }

  async open() {
    await this.input.click();
    await expect(this.title).toBeVisible();
  }

  async goToMonth(target: Date, maxClicks = 36) {
    const wanted = monthTitle(target);
    const t = vnParts(target);
    const targetKey = Number(t.year) * 12 + Number(t.month);
    for (let i = 0; i < maxClicks; i++) {
      const current = await this.title.innerText();
      if (current === wanted) return;
      const [monthName, yearText] = current.split(' ');    // 'December 2026'
      const shownKey = Number(yearText) * 12 + MONTHS.indexOf(monthName) + 1;
      await (targetKey > shownKey ? this.next : this.prev).click();
    }
    await expect(this.title, `could not reach ${wanted}`).toHaveText(wanted);
  }

  async pick(target: Date) {
    await this.open();
    await this.goToMonth(target);
    await this.host.locator(`button[data-date="${vnIsoDate(target)}"]`).click();
    await expect(this.input).toHaveValue(vnIsoDate(target));
  }

  value(): Locator {
    return this.input;
  }
}
```

**Test tham số hoá:**

```ts
// tests/date-field.spec.ts
import { test, expect } from '@playwright/test';
import { openHtml } from '../utils/openHtml';
import { dateFieldHtml } from '../fixtures/dateFieldHtml';
import { DatePicker } from '../pages/components/DatePicker';
import { lastDayOfNextMonth, vnIsoDate } from '../utils/date';

test.use({ timezoneId: 'Asia/Ho_Chi_Minh' });

const cases = [
  { today: '2026-11-27', expected: '2026-12-31' },
  { today: '2027-01-31', expected: '2027-02-28' },   // năm thường / common year
  { today: '2028-01-15', expected: '2028-02-29' },   // năm nhuận / leap year
];

for (const c of cases) {
  test(`today ${c.today} -> last day of next month ${c.expected}`, async ({ page }) => {
    const today = new Date(`${c.today}T09:00:00+07:00`);
    await page.clock.setFixedTime(today);
    await openHtml(page, dateFieldHtml);

    const target = lastDayOfNextMonth(today);
    expect(vnIsoDate(target)).toBe(c.expected);       // kiểm tra hàm thuần trước

    const picker = new DatePicker(page.locator('date-field'));
    await picker.pick(target);
    await expect(picker.value()).toHaveValue(c.expected);

    // localStorage không hiển thị trên UI → evaluate để đọc (chỉ đọc)
    const stored = await page.evaluate(() => localStorage.getItem('bookingDate'));
    expect(stored).toBe(c.expected);
  });
}
```

**Giải thích**
1. **Shadow DOM:** component dùng root `open` → `getByLabel`, `getByRole`, CSS `.title`, `button[data-date]` đều xuyên qua, không cần cú pháp đặc biệt.
2. **`openHtml`** điều hướng thật tới URL giả → `page.clock` chắc chắn áp dụng và `localStorage` dùng được (khác `about:blank`).
3. **`lastDayOfNextMonth`** tính theo giờ VN nhờ `vnParts`, rồi dùng `Date.UTC(y, m+1, 0)` — thủ thuật "ngày 0 của tháng sau tháng sau = ngày cuối tháng sau". Kết quả được neo 12:00 trưa VN để format không lệch ngày.
4. **`goToMonth`** so sánh "khoá tháng" (`năm*12 + tháng`) để biết bấm Next hay Previous; giới hạn `maxClicks` chống lặp vô hạn; cuối cùng assert tiêu đề với message rõ ràng.
5. **Chọn ngày bằng `data-date`** thay vì text số → không lo khớp nhầm `1`/`11`/`21`, và không lo ngày của tháng trước/sau hiển thị trong lưới.
6. **Tham số hoá** bằng `for...of` tạo 3 test riêng biệt với tên rõ ràng; bao phủ cuối năm, tháng 2 thường và năm nhuận.
7. **`evaluate`** chỉ dùng để đọc `localStorage` — thứ không có trên UI — đúng nguyên tắc ở README mục 8.

---

> Quay lại: [README.md](./README.md) · Tiếp theo: [phong-van.md](./phong-van.md)
