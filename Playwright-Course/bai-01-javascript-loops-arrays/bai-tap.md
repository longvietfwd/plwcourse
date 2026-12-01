# 5. Thực hành / Practice — Bài 1: Vòng lặp và Mảng / Loops and Arrays

> Làm theo thứ tự từ dễ đến khó. Tự làm trước, sau đó mới xem phần **Đáp án / Solutions**.
> *Work through them in order; try on your own before reading the solutions.*
>
> Quy ước / Conventions: tài khoản CRM chỉ lấy từ `process.env.CRM_USER` / `process.env.CRM_PASSWORD`. Dữ liệu tạo trên site demo phải **duy nhất** (`Date.now()`) và **được dọn dẹp**.
> Các Page Object `LoginPage`, `CustomersPage`, `SideMenu` lấy từ [README.md](./README.md) (mục 1.3 và 4.3).

## Mục lục / Table of contents

- [Bài 1 — Junior: Lọc trạng thái đơn hàng với for, break, continue](#bài-1--junior-lọc-trạng-thái-đơn-hàng--for-break-continue)
- [Bài 2 — Junior+: Hàm retry có giới hạn + stack dọn dẹp](#bài-2--junior-hàm-retry-có-giới-hạn--bounded-retry-helper)
- [Bài 3 — Middle: Kiểm tra side menu CRM bằng map/filter/includes](#bài-3--middle-kiểm-tra-side-menu-crm--side-menu-check)
- [Bài 4 — Middle+: Search bảng Customers data-driven](#bài-4--middle-search-bảng-customers-data-driven)
- [Bài 5 — Senior: Tạo hàng loạt Customers từ mảng dữ liệu + cleanup LIFO](#bài-5--senior-tạo-hàng-loạt-customers--bulk-create--cleanup)
- [Đáp án / Solutions](#đáp-án--solutions)

---

## Bài 1 — Junior: Lọc trạng thái đơn hàng / for, break, continue

**Đề bài / Task:** Cho mảng:

```js
const orders = [
  { id: 'A1', status: 'done' },
  { id: 'A2', status: '' },
  { id: 'A3', status: 'pending' },
  { id: 'A4', status: 'done' },
  { id: 'A5', status: 'failed' },
  { id: 'A6', status: 'done' },
];
```

Dùng **vòng lặp `for` cổ điển** (không dùng map/filter) để:
1. Bỏ qua đơn có `status` rỗng (`continue`), in `Bỏ qua A2`.
2. Đếm số đơn `done` **trước khi** gặp đơn `failed` đầu tiên.
3. Khi gặp `failed` → in `Dừng tại A5` và **thoát vòng lặp** (`break`).
4. In ra tổng số đơn `done` đếm được.

**Gợi ý / Hint:** biến đếm `doneCount = 0`; điều kiện `i < orders.length`.

**Tiêu chí đạt / Acceptance criteria:**
- Output đúng: `Bỏ qua A2`, `Dừng tại A5`, `done trước failed: 2`.
- Không có off-by-one (`<=`), không vòng lặp vô hạn.
- Dùng đúng `continue` và `break`.

---

## Bài 2 — Junior+: Hàm retry có giới hạn / bounded retry helper

**Đề bài / Task:**
1. Viết hàm `async function retry(action, maxAttempts = 3, delayMs = 200)` dùng **`while`**:
   - Gọi `action()`; thành công → trả kết quả.
   - Lỗi → log `Lần x/y lỗi: <message>`, chờ `delayMs` rồi thử lại.
   - Hết lượt → ném `Error` chứa thông điệp lỗi cuối cùng.
2. Viết một `action` giả lập lỗi 2 lần đầu, thành công lần 3. Gọi `retry` với `maxAttempts = 3` (phải thành công) và `maxAttempts = 2` (phải ném lỗi).
3. Dùng **mảng làm stack**: mỗi lần thành công `push` một ID vào `createdIds`; cuối chương trình `pop` từng phần tử và in `Dọn dẹp <id>` theo thứ tự ngược.

**Gợi ý / Hint:** `const sleep = (ms) => new Promise((r) => setTimeout(r, ms));`. Tăng `attempt` ở đầu thân vòng lặp.

**Tiêu chí đạt:**
- Không bao giờ chạy quá `maxAttempts` lần.
- Không chờ sau lần thử **cuối** (thừa thời gian).
- Lỗi cuối cùng không bị "nuốt".
- Dọn dẹp theo thứ tự LIFO.

---

## Bài 3 — Middle: Kiểm tra side menu CRM / side menu check

**Đề bài / Task:** Viết test Playwright (TypeScript):
1. Đăng nhập CRM bằng `LoginPage`.
2. Đọc tên các mục side menu (`#side-menu > li > a`) thành `string[]` đã `trim` và bỏ phần tử rỗng.
3. Kiểm tra danh sách **có đủ** các mục: `Dashboard, Customers, Projects, Tasks, Contracts, Sales, Subscriptions, Expenses, Support, Leads, Estimate Request, Knowledge Base, Utilities, Reports`. Báo lỗi liệt kê **tên mục thiếu**.
4. In ra các mục **thừa** (có trên UI nhưng không có trong danh sách) — chỉ cảnh báo, không fail.
5. Kiểm tra `Customers` đứng **sau** `Dashboard` trong menu.

**Gợi ý:** `allInnerTexts()` + `map` + `filter` + `includes` + `indexOf`. Nhớ chờ menu hiển thị trước khi đọc.

**Tiêu chí đạt:**
- Không `waitForTimeout`, không `forEach(async ...)`.
- Assertion có message rõ ràng.
- Logic đọc menu nằm trong Page Object.

---

## Bài 4 — Middle+: Search bảng Customers data-driven

**Đề bài / Task:**
1. Tạo **mảng dữ liệu test** gồm 3 từ khóa tìm kiếm. Để không phụ thuộc dữ liệu người khác trên site demo, lấy từ khóa **động**: đọc cột Company của 3 dòng đầu tiên trong bảng Customers.
   *(Gợi ý: vì từ khóa động nên dùng vòng lặp **bên trong** một test, mỗi từ khóa một `test.step`.)*
2. Với mỗi từ khóa: gõ vào ô Search (`input[type="search"][aria-controls="clients"]`), sau đó dùng **`expect.poll`** để chờ đến khi **mọi** dòng hiển thị chứa từ khóa (không phân biệt hoa thường).
3. Xóa ô Search sau mỗi lượt.
4. Viết thêm một test **sinh test riêng** từ mảng tĩnh `['zzz-not-exist-1', 'zzz-not-exist-2']`: tìm kiếm phải trả về **0 dòng dữ liệu** (lưu ý DataTables có thể hiển thị 1 dòng thông báo "No matching records found"/"No entries found").

**Gợi ý:** dòng thông báo rỗng của DataTables thường có ô `td.dataTables_empty`. Lọc dòng dữ liệu: `rows.filter({ hasNot: page.locator('td.dataTables_empty') })`.

**Tiêu chí đạt:**
- `expect.poll` có `timeout` rõ ràng.
- Mỗi từ khóa là một `test.step` có tên.
- Test "không tồn tại" được sinh bằng `for...of` ở cấp file, tên test duy nhất.

---

## Bài 5 — Senior: Tạo hàng loạt Customers / bulk create + cleanup

**Đề bài / Task:**
1. Từ mảng mẫu `[{ suffix: 'Alpha', city: 'Hanoi' }, { suffix: 'Beta', city: 'Da Nang' }, { suffix: 'Gamma', city: 'HCM' }]`, dùng `map` sinh dữ liệu khách hàng **duy nhất**: `company = PW-B1-${suffix}-${runId}` (runId = `Date.now()`).
2. Viết `CustomerFormPage` (POM) với `create({ company, city })` điền `#company`, `#city`, bấm Save.
3. Tạo lần lượt từng khách hàng (tuần tự — `for...of`), `push` tên vào `created`.
4. Về trang Customers, search theo `runId`, dùng **`expect.poll`** chờ đủ 3 dòng, đọc cột Company bằng `allInnerTexts()` và kiểm tra: mỗi tên đã tạo đều có (`every` + `includes`).
5. Dùng **`find`** lấy object dữ liệu của `Beta` và kiểm tra dòng tương ứng trên UI có city... (Cột City không có trong bảng → thay vào đó mở trang chi tiết của Beta bằng `locator.filter({ hasText })` và kiểm tra `#city` có giá trị `Da Nang`.)
6. **Cleanup** trong `afterEach`: `pop` từng tên (LIFO) và xóa; cleanup phải chạy **kể cả khi test fail**, và một lần xóa lỗi không được làm dừng các lần xóa còn lại (gom lỗi, ném cuối cùng).
7. Bọc thao tác xóa một dòng bằng `toPass` để chống flaky khi menu hover.

**Gợi ý:**
- Trên bảng Customers của Perfex, khi hover dòng sẽ hiện các link dưới tên công ty (View / Contacts / **Delete**); bấm Delete mở **hộp thoại xác nhận của trình duyệt** (native `confirm`). Dùng `page.once('dialog', d => d.accept())`. Hãy kiểm tra DOM thực tế trước khi chạy.
- Tách mảng `created` theo từng test (khai báo trong `test.describe` + reset trong `beforeEach`).

**Tiêu chí đạt:**
- Dữ liệu duy nhất, luôn được xóa (kể cả khi fail).
- Không `waitForTimeout`; mọi chờ đợi qua auto-wait / `expect.poll` / `toPass`.
- Lỗi cleanup được gom và báo cáo đầy đủ.
- Code tách POM, helper rõ ràng.

---

# Đáp án / Solutions

## Đáp án Bài 1

```js
const orders = [
  { id: 'A1', status: 'done' },
  { id: 'A2', status: '' },
  { id: 'A3', status: 'pending' },
  { id: 'A4', status: 'done' },
  { id: 'A5', status: 'failed' },
  { id: 'A6', status: 'done' },
];

let doneCount = 0;

for (let i = 0; i < orders.length; i++) {
  const order = orders[i];

  if (order.status === '') {
    console.log(`Bỏ qua ${order.id}`);
    continue;
  }

  if (order.status === 'failed') {
    console.log(`Dừng tại ${order.id}`);
    break;
  }

  if (order.status === 'done') doneCount++;
}

console.log(`done trước failed: ${doneCount}`);
```

**Giải thích / Explanation:**
1. `i < orders.length` — duyệt index 0..5, đúng biên.
2. `order.status === ''` → `continue`: bỏ phần còn lại của lượt, sang `i++`.
3. `failed` → `break`: A6 (`done`) **không** được đếm vì vòng lặp đã dừng.
4. A1 và A4 là `done` → `doneCount = 2`.

**Kết quả / Output:**
```
Bỏ qua A2
Dừng tại A5
done trước failed: 2
```

---

## Đáp án Bài 2

```js
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function retry(action, maxAttempts = 3, delayMs = 200) {
  let attempt = 0;
  let lastError;

  while (attempt < maxAttempts) {
    attempt++;
    try {
      return await action(attempt);
    } catch (err) {
      lastError = err;
      console.log(`Lần ${attempt}/${maxAttempts} lỗi: ${err.message}`);
      if (attempt < maxAttempts) await sleep(delayMs); // không chờ sau lần cuối
    }
  }
  throw new Error(`Thất bại sau ${maxAttempts} lần. Lỗi cuối: ${lastError?.message}`);
}

function makeFlaky(failTimes) {
  let calls = 0;
  return async () => {
    calls++;
    if (calls <= failTimes) throw new Error(`503 (call ${calls})`);
    return `ID-${Date.now()}-${calls}`;
  };
}

const createdIds = [];

// Case 1: 3 lượt → thành công
const id1 = await retry(makeFlaky(2), 3);
createdIds.push(id1);
console.log('Tạo được', id1);

// Case 2: 2 lượt → thất bại
try {
  await retry(makeFlaky(2), 2);
} catch (err) {
  console.log('Đúng như mong đợi:', err.message);
}

// Case 3: thành công ngay
createdIds.push(await retry(makeFlaky(0)));

// Dọn dẹp LIFO
while (createdIds.length > 0) {
  console.log('Dọn dẹp', createdIds.pop());
}
```

**Giải thích:**
1. `while (attempt < maxAttempts)` + `attempt++` đầu thân → tối đa `maxAttempts` lần.
2. `return await action()` — `await` **bắt buộc** đặt trong `try` để `catch` bắt được Promise bị reject (chỉ `return action()` thì lỗi bay ra ngoài `try`).
3. `if (attempt < maxAttempts) await sleep(...)` — không lãng phí thời gian sau lần cuối.
4. `throw` sau vòng lặp, có kèm lỗi cuối → không nuốt lỗi.
5. `makeFlaky(failTimes)` — **closure** giữ biến `calls` riêng cho mỗi lần tạo.
6. Cleanup: `while (length > 0)` + `pop()` → phần tử tạo **sau** được xóa **trước**.

**Kết quả / Output (ID sẽ khác):**
```
Lần 1/3 lỗi: 503 (call 1)
Lần 2/3 lỗi: 503 (call 2)
Tạo được ID-1795...-3
Lần 1/2 lỗi: 503 (call 1)
Lần 2/2 lỗi: 503 (call 2)
Đúng như mong đợi: Thất bại sau 2 lần. Lỗi cuối: 503 (call 2)
Dọn dẹp ID-1795...-1
Dọn dẹp ID-1795...-3
```

---

## Đáp án Bài 3

```ts
// pages/SideMenu.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class SideMenu {
  readonly links: Locator;

  constructor(private readonly page: Page) {
    this.links = page.locator('#side-menu > li > a');
  }

  async names(): Promise<string[]> {
    await expect(this.links.first()).toBeVisible();        // allInnerTexts không auto-wait
    return (await this.links.allInnerTexts())
      .map((t) => t.replace(/\s+/g, ' ').trim())          // gom khoảng trắng/xuống dòng
      .filter((t) => t !== '');
  }
}
```

```ts
// tests/bai-01-side-menu.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { SideMenu } from '../pages/SideMenu';

const EXPECTED_MENU = [
  'Dashboard', 'Customers', 'Projects', 'Tasks', 'Contracts', 'Sales', 'Subscriptions',
  'Expenses', 'Support', 'Leads', 'Estimate Request', 'Knowledge Base', 'Utilities', 'Reports',
];

test('side menu CRM có đủ mục và đúng thứ tự tương đối', async ({ page }) => {
  const login = new LoginPage(page);
  const menu = new SideMenu(page);
  await login.goto();
  await login.login();

  const actual = await menu.names();
  console.log('Menu thực tế:', actual);

  const missing = EXPECTED_MENU.filter((m) => !actual.includes(m));
  const extra = actual.filter((m) => !EXPECTED_MENU.includes(m));

  if (extra.length > 0) {
    test.info().annotations.push({ type: 'warning', description: `Menu thừa: ${extra.join(', ')}` });
  }

  expect(missing, `Thiếu menu: ${missing.join(', ')}`).toEqual([]);

  const dashIdx = actual.indexOf('Dashboard');
  const custIdx = actual.indexOf('Customers');
  expect(custIdx, 'Customers phải đứng sau Dashboard').toBeGreaterThan(dashIdx);
});
```

**Giải thích:**
1. `names()` chờ menu hiện rồi mới `allInnerTexts()` — 1 round-trip cho cả 14 mục.
2. `replace(/\s+/g, ' ').trim()` — chuẩn hóa trường hợp text có xuống dòng/badge số.
3. `missing` / `extra` — 2 phép `filter` + `includes` ngược chiều nhau.
4. `test.info().annotations.push` — cảnh báo hiển thị trong HTML report mà không làm fail test.
5. `indexOf` trả `-1` nếu không có; vì đã assert `missing` rỗng trước nên `dashIdx`, `custIdx` hợp lệ.

**Kết quả mong đợi:** test pass; console in mảng 14 tên menu.

> Phương án thay thế "chặt" hơn: `await expect(menu.links).toHaveText(EXPECTED_MENU)` — kiểm tra **đúng số lượng và đúng thứ tự**, có auto-retry. Nếu mục có badge số (vd. "Support 3") thì dùng `toContainText(EXPECTED_MENU)`.

---

## Đáp án Bài 4

```ts
// tests/bai-01-customers-search.spec.ts
import { test, expect, type Page } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

async function openCustomers(page: Page): Promise<CustomersPage> {
  const login = new LoginPage(page);
  const customers = new CustomersPage(page);
  await login.goto();
  await login.login();
  await customers.goto();
  await expect(customers.rows.first()).toBeVisible();
  return customers;
}

function dataRows(page: Page, customers: CustomersPage) {
  return customers.rows.filter({ hasNot: page.locator('td.dataTables_empty') });
}

test('search Customers với từ khóa động', async ({ page }) => {
  const customers = await openCustomers(page);

  const firstCompanies = (await customers.table.locator('tbody tr td:nth-child(2)').allInnerTexts())
    .map((t) => t.split('\n')[0].trim())       // ô Company có thể chứa link hover (View | Delete...)
    .filter((t) => t !== '')
    .slice(0, 3);
  expect(firstCompanies.length, 'Bảng cần ít nhất 1 khách hàng').toBeGreaterThan(0);

  for (const keyword of firstCompanies) {
    await test.step(`Search "${keyword}"`, async () => {
      await customers.searchBox.fill(keyword);

      await expect
        .poll(async () => {
          const texts = await dataRows(page, customers).allInnerTexts();
          return texts.length > 0 && texts.every((t) => t.toLowerCase().includes(keyword.toLowerCase()));
        }, { message: `Mọi dòng phải chứa "${keyword}"`, timeout: 10_000 })
        .toBe(true);

      await customers.searchBox.clear();
    });
  }
});

const notExisting = ['zzz-not-exist-1', 'zzz-not-exist-2'];

for (const keyword of notExisting) {
  test(`search không có kết quả: ${keyword}`, async ({ page }) => {
    const customers = await openCustomers(page);
    await customers.searchBox.fill(keyword);
    await expect(dataRows(page, customers)).toHaveCount(0);   // web-first, tự chờ
  });
}
```

**Giải thích:**
1. `openCustomers` — helper dùng chung, kết thúc bằng chờ bảng render.
2. `t.split('\n')[0]` — ô Company trong Perfex có thể kèm dòng link hover ẩn; lấy dòng đầu cho an toàn (kiểm tra DOM thực tế).
3. `.slice(0, 3)` — tối đa 3 từ khóa.
4. Vòng `for...of` **trong** test + `test.step` vì từ khóa chỉ biết lúc chạy.
5. `expect.poll` — "while có giới hạn" của Playwright: lặp lại hàm đến khi trả `true` hoặc hết 10s. `texts.length > 0` tránh trường hợp `[].every(...)` luôn `true`.
6. `dataRows` loại dòng thông báo rỗng `td.dataTables_empty`.
7. Vòng `for...of` **ở cấp file** sinh 2 test độc lập, tên khác nhau.
8. `toHaveCount(0)` tự chờ đến khi DataTables vẽ lại xong.

> ⚠️ Bẫy quan trọng: `[].every(fn)` luôn trả `true` (vacuous truth). Nếu quên kiểm tra `length > 0`, test sẽ pass ngay cả khi bảng trống.

---

## Đáp án Bài 5

```ts
// pages/CustomerFormPage.ts
import { type Page, expect } from '@playwright/test';

export class CustomerFormPage {
  constructor(private readonly page: Page) {}

  async create(data: { company: string; city: string }) {
    await this.page.goto('https://crm.anhtester.com/admin/clients/client');
    await this.page.locator('#company').fill(data.company);
    await this.page.locator('#city').fill(data.city);
    await this.page.getByRole('button', { name: 'Save' }).first().click();
    // Sau khi lưu, Perfex chuyển sang trang hồ sơ /admin/clients/client/{id}
    await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
  }
}
```

```ts
// helpers/customer-cleanup.ts
import { type Page, expect } from '@playwright/test';
import { CustomersPage } from '../pages/CustomersPage';

export async function deleteCustomerByName(page: Page, company: string) {
  const customers = new CustomersPage(page);
  await customers.goto();
  await customers.searchBox.fill(company);

  const row = customers.rows.filter({ hasText: company });
  await expect(row).toHaveCount(1);

  // Retry cả khối hover + click vì link Delete chỉ hiện khi hover
  await expect(async () => {
    await row.hover();
    page.once('dialog', (dialog) => dialog.accept()); // native confirm của Perfex
    await row.getByRole('link', { name: 'Delete' }).click({ timeout: 2000 });
  }).toPass({ timeout: 15_000, intervals: [500, 1000] });

  await expect(customers.rows.filter({ hasText: company })).toHaveCount(0);
}
```

```ts
// tests/bai-01-bulk-customers.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';
import { CustomerFormPage } from '../pages/CustomerFormPage';
import { deleteCustomerByName } from '../helpers/customer-cleanup';

const TEMPLATES = [
  { suffix: 'Alpha', city: 'Hanoi' },
  { suffix: 'Beta',  city: 'Da Nang' },
  { suffix: 'Gamma', city: 'HCM' },
];

test.describe('Bulk customers từ mảng dữ liệu', () => {
  let created: string[] = [];

  test.beforeEach(async ({ page }) => {
    created = [];
    const login = new LoginPage(page);
    await login.goto();
    await login.login();
  });

  test.afterEach(async ({ page }) => {
    const errors: string[] = [];
    while (created.length > 0) {
      const company = created.pop()!;
      try {
        await deleteCustomerByName(page, company);
      } catch (err) {
        errors.push(`${company}: ${(err as Error).message}`);   // gom lỗi, tiếp tục xóa
      }
    }
    if (errors.length > 0) throw new Error(`Cleanup lỗi:\n${errors.join('\n')}`);
  });

  test('tạo 3 customer và xác minh trong bảng', async ({ page }) => {
    const runId = Date.now();
    const customersData = TEMPLATES.map((t) => ({
      company: `PW-B1-${t.suffix}-${runId}`,
      city: t.city,
    }));

    const form = new CustomerFormPage(page);
    for (const data of customersData) {
      await test.step(`Tạo ${data.company}`, async () => {
        await form.create(data);
        created.push(data.company);           // push NGAY sau khi tạo thành công
      });
    }

    const customers = new CustomersPage(page);
    await customers.goto();
    await customers.searchBox.fill(String(runId));

    const companyCells = customers.table.locator('tbody tr td:nth-child(2)');
    await expect
      .poll(async () => (await companyCells.allInnerTexts()).length, { timeout: 10_000 })
      .toBe(customersData.length);

    const uiNames = (await companyCells.allInnerTexts()).map((t) => t.split('\n')[0].trim());
    const allPresent = customersData.every((c) => uiNames.includes(c.company));
    expect(allPresent, `UI: ${uiNames.join(' | ')}`).toBe(true);

    const beta = customersData.find((c) => c.company.includes('-Beta-'));
    expect(beta, 'Phải có dữ liệu Beta').toBeDefined();

    await customers.rows.filter({ hasText: beta!.company })
      .getByRole('link', { name: beta!.company }).click();
    await expect(page.locator('#city')).toHaveValue(beta!.city);
  });
});
```

**Giải thích chi tiết:**
1. `TEMPLATES.map(...)` — biến mẫu thành dữ liệu thật, gắn `runId` để **duy nhất** và dễ search.
2. `for...of` + `await` — tạo **tuần tự** trên cùng một page (không dùng `forEach`/`Promise.all` cho UI cùng page).
3. `created.push` ngay sau khi tạo thành công → nếu bước 2 fail, bước 1 vẫn được dọn.
4. `created` khai báo trong `describe` và reset trong `beforeEach` → không rò dữ liệu giữa các test.
5. `expect.poll(... length).toBe(3)` — chờ DataTables lọc xong mà không dùng `while`.
6. `every` + `includes` — kiểm tra từng tên đã tạo có trên UI; message in danh sách thực tế để debug.
7. `find` lấy dữ liệu Beta; `toBeDefined()` trước khi dùng `!`.
8. `rows.filter({ hasText }).getByRole('link', ...)` — lọc trên DOM thay vì `findIndex` + `nth` (tránh bug `nth(-1)`).
9. `afterEach` luôn chạy kể cả khi test fail; `while` + `pop` = LIFO; `try/catch` trong vòng lặp để một lỗi không chặn các lần xóa khác; cuối cùng ném lỗi gộp → không che giấu vấn đề.
10. `toPass` trong `deleteCustomerByName` — retry có giới hạn cho thao tác hover dễ flaky; `page.once('dialog', ...)` đăng ký **trước** khi click để chấp nhận hộp thoại confirm.

> ⚠️ Điều cần xác minh trên DOM thật trước khi chạy: tên link "Delete" trong menu hover của dòng và việc Perfex dùng native `confirm` (nếu là modal HTML thì thay bằng `page.getByRole('button', { name: ... }).click()`); URL sau khi Save. Trong khóa học, các selector khác đã được xác minh trong tài liệu site.

---

⬅️ Quay lại bài học / Back to lesson: [./README.md](./README.md) · ➡️ Phỏng vấn / Interview: [./phong-van.md](./phong-van.md)
