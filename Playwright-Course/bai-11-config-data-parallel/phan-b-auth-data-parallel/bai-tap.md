# 5. Thực hành / Practice — Bài 11 (Phần B)

> Làm lần lượt từ dễ đến khó. Mỗi bài có **Đề bài / Task**, **Gợi ý / Hints**, **Tiêu chí đạt / Acceptance criteria**. Đáp án đầy đủ ở cuối file — hãy tự làm trước rồi mới xem!
> *Work from easy to hard; try before reading the solutions.*

Quy ước chung / Common rules:

- Tài khoản CRM chỉ lấy từ `process.env.CRM_USER` / `process.env.CRM_PASSWORD`.
- Site demo dùng chung: dữ liệu tạo ra phải **duy nhất** (`Date.now()`, Faker, `parallelIndex`) và **được dọn dẹp**.
- Dùng lại POM & fixture trong bài giảng: `CustomerFormPage`, `CustomersListPage`, `fixtures/crm.fixture.ts` ([README](./README.md#122-dùng-phiên-admin-để-thêm-customer--use-the-admin-session-to-add-a-customer)).

---

## Bài 1 — Junior: Setup project đăng nhập một lần

**Đề bài / Task**

1. Tạo `playwright.config.ts` có project `setup` và project `chromium` dùng `storageState` Admin, phụ thuộc `setup`.
2. Viết `tests/auth.setup.ts` đăng nhập CRM và lưu `playwright/.auth/admin.json`.
3. Viết `tests/smoke/admin-home.spec.ts` gồm 2 test:
   - Admin vào `/admin/clients` thấy link "New Customer" (không có bước login trong test).
   - Guest (state rỗng) vào `/admin/clients` bị chuyển về `/admin/authentication`.

**Gợi ý / Hints**

- `testMatch: /.*\.setup\.ts/`, `dependencies: ['setup']`.
- Chờ `toHaveTitle(/Dashboard/)` trước khi gọi `storageState`.
- Guest: `test.use({ storageState: { cookies: [], origins: [] } })` — đặt trong một `describe` riêng.

**Tiêu chí đạt / Acceptance criteria**

- `npx playwright test` chạy `[setup]` trước, sau đó 2 test pass.
- Không có email/mật khẩu trong code; `playwright/.auth/` nằm trong `.gitignore`.
- Không có `waitForTimeout`.

---

## Bài 2 — Junior+: Data-driven tạo Customer từ CSV

**Đề bài / Task**

Tạo `data/customers-ex2.csv` với ít nhất 3 dòng (`caseId,company,phone,city`, có một dòng chứa dấu phẩy trong tên công ty). Viết spec đọc file bằng `csv-parse/sync`, mỗi dòng sinh **một test** tạo Customer bằng phiên Admin, kiểm tra Customer xuất hiện trong danh sách, và tự xoá sau test.

**Gợi ý / Hints**

- `parse(content, { columns: true, skip_empty_lines: true, trim: true, bom: true })`.
- Tên test chứa `caseId`.
- Tên company thực tế = `${row.company} ${Date.now()}-${test.info().parallelIndex}`.
- Dùng fixture `createCustomer` để có cleanup tự động.

**Tiêu chí đạt / Acceptance criteria**

- Report hiển thị 3 test riêng biệt, tên khác nhau.
- Chạy `--workers=3 --fully-parallel` hai lần liên tiếp vẫn pass.
- Sau khi chạy, tìm kiếm trên CRM không còn customer của bài tập.

---

## Bài 3 — Middle: Excel + Faker có seed

**Đề bài / Task**

1. Viết `readExcel(fileName, sheetName)` bằng `exceljs` trả về mảng object (dòng 1 là tiêu đề).
2. File `data/customers.xlsx`, sheet `Ex3` có cột `caseId, description, company, city`; một số ô `city` để trống.
3. Viết factory `buildCustomer(overrides)` dùng Faker. Ô trống trong Excel được Faker điền.
4. Seed Faker theo `FAKER_SEED` (nếu có) + `parallelIndex`, ghi seed vào annotation.
5. Mỗi dòng Excel ⇒ một test tạo Customer, assert ô Company trên trang hồ sơ đúng giá trị, cleanup.

**Gợi ý / Hints**

- `cell.text` thay vì `cell.value`.
- Top-level `await` (ESM) hoặc chuyển Excel → JSON trước.
- `...(row.city && { city: row.city })` để chỉ ghi đè khi có giá trị.

**Tiêu chí đạt / Acceptance criteria**

- Sai tên sheet ⇒ lỗi rõ ràng `Không thấy sheet "..."`.
- Annotation `faker-seed` hiện trong HTML report.
- Chạy lại với cùng `FAKER_SEED` và `--workers=1` ⇒ phần tên do Faker sinh giống lần trước.

---

## Bài 4 — Middle+: Fixture per-worker cho Book

**Đề bài / Task**

Viết fixture **worker-scope** `bookAccount`: mỗi worker đăng ký **một user Book riêng** qua `POST /api/register`, đăng nhập `POST /api/login` lấy token. Fixture **test-scope** `bookApi` trả về `APIRequestContext` đã gắn `Authorization: Bearer <token>`. Viết 4 test gọi `GET /api/me`, chạy với `--workers=2 --fully-parallel`, chứng minh mỗi worker dùng một tài khoản khác nhau.

**Gợi ý / Hints**

- `base.extend<{ bookApi: APIRequestContext }, { bookAccount: BookAccount }>`.
- Worker fixture nhận `workerInfo` ở tham số thứ 3: `async ({}, use, workerInfo) => ...`.
- Email: `pw.w${workerInfo.parallelIndex}.${Date.now()}@example.test`.
- Mở `/swagger` để xác nhận tên trường token trong response login.

**Tiêu chí đạt / Acceptance criteria**

- Chỉ có **2** lần gọi `/api/register` dù có 4 test (1 lần/worker).
- Annotation mỗi test ghi email đang dùng; test ở worker 0 và 1 có email khác nhau.
- Không ghi token/mật khẩu ra console.

---

## Bài 5 — Senior: Refactor bộ test flaky khi chạy song song

**Đề bài / Task**

Cho bộ test sau (chạy `--workers=1` thì pass, `--workers=4 --fully-parallel` thì fail ngẫu nhiên):

```ts
// ❌ tests/legacy/customers.spec.ts
import { test, expect } from '@playwright/test';

let company = 'PW Legacy';

test.beforeEach(async ({ page }) => {
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await page.waitForTimeout(3000);
});

test('tạo', async ({ page }) => {
  await page.goto('/admin/clients/client');
  await page.getByLabel('Company').fill(company);
  await page.getByRole('button', { name: 'Save', exact: true }).click();
});

test('tìm', async ({ page }) => {
  await page.goto('/admin/clients');
  await page.locator('input[type="search"][aria-controls="clients"]').fill(company);
  await expect(page.locator('#clients tbody tr').first()).toContainText(company);
});

test('đổi tên', async ({ page }) => {
  company = company + ' Renamed';
  // ...
});
```

Hãy:

1. Liệt kê mọi nguyên nhân gây flaky.
2. Thiết kế lại `playwright.config.ts`: setup project (storageState), `fullyParallel`, `workers` theo CI, một `RUN_ID` cho mỗi lần chạy, teardown project dọn dữ liệu còn sót có tiền tố của `RUN_ID`.
3. Viết lại spec thành các test **độc lập** dùng fixture + factory.
4. Chứng minh bằng lệnh `--repeat-each=3 --workers=4`.

**Gợi ý / Hints**

- Biến `let` cấp module + worker khác nhau = lỗi.
- `process.env.RUN_ID ??= ...` trong config ⇒ worker kế thừa biến môi trường.
- Teardown: `{ name: 'setup', ..., teardown: 'cleanup' }`.

**Tiêu chí đạt / Acceptance criteria**

- Không còn `waitForTimeout`, biến dùng chung, tên cố định, assert theo vị trí.
- 3 lần lặp × 4 worker đều pass.
- Sau khi chạy, không còn customer nào có tiền tố `PW <RUN_ID>`.

---

# Đáp án / Solutions

## Đáp án Bài 1

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import 'dotenv/config';

export default defineConfig({
  testDir: './tests',
  use: { baseURL: 'https://crm.anhtester.com', trace: 'on-first-retry' },
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/admin.json' },
      dependencies: ['setup'],
    },
  ],
});
```

```ts
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';

setup('authenticate as CRM admin', async ({ page }) => {
  await page.goto('/admin/authentication');
  await page.getByLabel('Email Address').fill(process.env.CRM_USER!);
  await page.getByLabel('Password').fill(process.env.CRM_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveTitle(/Dashboard/);
  await page.context().storageState({ path: 'playwright/.auth/admin.json' });
});
```

```ts
// tests/smoke/admin-home.spec.ts
import { test, expect } from '@playwright/test';

test('Admin vào Customers không cần login', async ({ page }) => {
  await page.goto('/admin/clients');
  await expect(page.getByRole('link', { name: 'New Customer' })).toBeVisible();
});

test.describe('Guest', () => {
  test.use({ storageState: { cookies: [], origins: [] } });

  test('Guest bị chuyển về trang Login', async ({ page }) => {
    await page.goto('/admin/clients');
    await expect(page).toHaveURL(/\/admin\/authentication/);
  });
});
```

```text
# .gitignore
playwright/.auth/
.env
```

**Giải thích / Explanation**

- Project `setup` chỉ khớp file `.setup.ts`, nên không chạy nhầm spec thường. `storageState` chỉ khai báo trong project `chromium` ⇒ `setup` không cố nạp file chưa tồn tại.
- `test.use` trong `describe('Guest')` chỉ ghi đè cho nhóm đó; test Admin vẫn dùng state từ config.
- **Kết quả**: `3 passed` (1 setup + 2 test).

---

## Đáp án Bài 2

`data/customers-ex2.csv`:

```csv
caseId,company,phone,city
EX2-01,PW Ex2 Alpha,0901110001,Ha Noi
EX2-02,"PW Ex2 Beta, Co",0901110002,Da Nang
EX2-03,PW Ex2 Gamma,,Hue
```

```ts
// utils/read-data.ts (phần CSV)
import fs from 'node:fs';
import path from 'node:path';
import { parse } from 'csv-parse/sync';

export function readCsv<T extends Record<string, string>>(fileName: string): T[] {
  const content = fs.readFileSync(path.resolve('data', fileName), 'utf-8');
  return parse(content, { columns: true, skip_empty_lines: true, trim: true, bom: true }) as T[];
}
```

```ts
// tests/customers/ex2-csv.spec.ts
import { test, expect } from '../../fixtures/crm.fixture';
import { readCsv } from '../../utils/read-data';

type Row = { caseId: string; company: string; phone: string; city: string };
const rows = readCsv<Row>('customers-ex2.csv');

test.describe('EX2 — Customer từ CSV', () => {
  for (const row of rows) {
    test(`[${row.caseId}] tạo "${row.company}"`, async ({ createCustomer, customersList }) => {
      const company = `${row.company} ${Date.now()}-${test.info().parallelIndex}`;

      await createCustomer({
        company,
        ...(row.phone && { phone: row.phone }),
        ...(row.city && { city: row.city }),
      });

      await customersList.open();
      await customersList.search(company);
      await expect(customersList.rowByCompany(company)).toHaveCount(1);
    });
  }
});
```

**Giải thích / Explanation**

1. `csv-parse` hiểu `"PW Ex2 Beta, Co"` là **một** giá trị (không tách sai ở dấu phẩy).
2. Vòng `for...of` đồng bộ khai báo 3 test; `caseId` làm tên duy nhất.
3. Hậu tố `Date.now()-parallelIndex` ⇒ hai lần chạy/ hai worker không trùng.
4. `createCustomer` (fixture ở README 1.2.2) tự xoá customer sau test, kể cả khi assert fail.
5. **Kết quả**: `3 passed` (+ setup).

---

## Đáp án Bài 3

```ts
// utils/read-data.ts (phần Excel)
import path from 'node:path';
import ExcelJS from 'exceljs';

export async function readExcel(fileName: string, sheetName: string): Promise<Record<string, string>[]> {
  const workbook = new ExcelJS.Workbook();
  await workbook.xlsx.readFile(path.resolve('data', fileName));
  const sheet = workbook.getWorksheet(sheetName);
  if (!sheet) throw new Error(`Không thấy sheet "${sheetName}" trong ${fileName}`);

  const headers: string[] = [];
  sheet.getRow(1).eachCell((cell, col) => {
    headers[col] = cell.text.trim();
  });

  const rows: Record<string, string>[] = [];
  sheet.eachRow((row, rowNumber) => {
    if (rowNumber === 1) return;
    const obj: Record<string, string> = {};
    headers.forEach((h, col) => {
      if (h) obj[h] = row.getCell(col).text.trim();
    });
    rows.push(obj);
  });
  return rows;
}
```

```ts
// utils/customer-factory.ts
import { faker } from '@faker-js/faker';
import type { CustomerData } from '../pages/customer-form.page';

export function buildCustomer(overrides: Partial<CustomerData> = {}): CustomerData {
  return {
    company: `PW ${faker.company.name()} ${Date.now()}`,
    phone: faker.string.numeric(10),
    city: faker.location.city(),
    zip: faker.location.zipCode('#####'),
    ...overrides,
  };
}
```

```ts
// tests/customers/ex3-excel-faker.spec.ts   (ESM: "type": "module")
import { faker } from '@faker-js/faker';
import { test, expect } from '../../fixtures/crm.fixture';
import { readExcel } from '../../utils/read-data';
import { buildCustomer } from '../../utils/customer-factory';

const rows = await readExcel('customers.xlsx', 'Ex3');

test.beforeEach(async ({}, testInfo) => {
  const base = Number(process.env.FAKER_SEED ?? Date.now() % 1_000_000);
  const seed = base + testInfo.parallelIndex;
  faker.seed(seed);
  testInfo.annotations.push({ type: 'faker-seed', description: String(seed) });
});

for (const row of rows) {
  test(`[${row.caseId}] ${row.description}`, async ({ page, createCustomer }) => {
    const data = buildCustomer({
      company: `${row.company} ${faker.string.alphanumeric(4)} ${Date.now()}`,
      ...(row.city && { city: row.city }),
    });

    await createCustomer(data);

    await expect(page.getByLabel('Company')).toHaveValue(data.company);
    if (row.city) await expect(page.getByLabel('City')).toHaveValue(row.city);
  });
}
```

**Giải thích / Explanation**

1. `readExcel` đọc tiêu đề ở dòng 1, dùng `cell.text` để luôn được chuỗi; sai tên sheet ⇒ ném lỗi rõ ràng.
2. Top-level `await` đọc Excel **trước** khi khai báo test (bắt buộc ESM; nếu CommonJS hãy chuyển sang JSON bằng script trước khi chạy test).
3. `beforeEach` seed Faker = `FAKER_SEED` (hoặc ngẫu nhiên) + `parallelIndex` ⇒ worker khác nhau sinh dữ liệu khác nhau; seed được ghi vào report.
4. `buildCustomer` điền phone/zip/city bằng Faker; `...(row.city && {...})` chỉ ghi đè khi Excel có giá trị.
5. Sau `createCustomer`, trang hồ sơ hiển thị lại form ⇒ assert giá trị Company/City. ⚠️ Hãy xác nhận trang hồ sơ dùng cùng nhãn "Company"/"City".
6. **Tái lập**: `$env:FAKER_SEED=12345; npx playwright test ex3 --workers=1` ⇒ phần `faker.company.name()`/`alphanumeric(4)` giống nhau giữa hai lần chạy (timestamp vẫn khác, có chủ đích).

---

## Đáp án Bài 4

```ts
// fixtures/book.fixture.ts
import { test as base, expect, request, type APIRequestContext } from '@playwright/test';

const BOOK = 'https://book.anhtester.com';

type BookAccount = { email: string; token: string };

export const test = base.extend<{ bookApi: APIRequestContext }, { bookAccount: BookAccount }>({
  bookAccount: [
    async ({}, use, workerInfo) => {
      const api = await request.newContext({ baseURL: BOOK });
      const email = `pw.w${workerInfo.parallelIndex}.${Date.now()}@example.test`;
      const password = `Pw-${Date.now()}`;

      const reg = await api.post('/api/register', {
        data: { name: `PW worker ${workerInfo.parallelIndex}`, email, password },
      });
      expect(reg.status(), await reg.text()).toBe(201);

      const login = await api.post('/api/login', { data: { email, password } });
      expect(login.status()).toBe(200);
      const body = await login.json();
      const token: string = body.accessToken; // response: { msg, accessToken, exp }
      expect(token).toBeTruthy();

      await api.dispose();
      await use({ email, token });
    },
    { scope: 'worker' },
  ],

  bookApi: async ({ bookAccount }, use) => {
    const api = await request.newContext({
      baseURL: BOOK,
      extraHTTPHeaders: { Authorization: `Bearer ${bookAccount.token}` },
    });
    await use(api);
    await api.dispose();
  },
});

export { expect } from '@playwright/test';
```

```ts
// tests/book/ex4-per-worker.spec.ts
import { test, expect } from '../../fixtures/book.fixture';

test.describe.configure({ mode: 'parallel' });

for (let i = 1; i <= 4; i++) {
  test(`GET /api/me #${i}`, async ({ bookApi, bookAccount }, testInfo) => {
    testInfo.annotations.push({
      type: 'account',
      description: `parallelIndex=${testInfo.parallelIndex} email=${bookAccount.email}`,
    });

    const res = await bookApi.get('/api/me');
    expect(res.status()).toBe(200);
    expect(JSON.stringify(await res.json())).toContain(bookAccount.email);
  });
}
```

Chạy / Run:

```powershell
npx playwright test tests/book/ex4-per-worker.spec.ts --workers=2
```

**Giải thích / Explanation**

1. Generic thứ 2 `{ bookAccount: BookAccount }` + `{ scope: 'worker' }` ⇒ fixture chạy **1 lần mỗi worker** ⇒ chỉ 2 lần register cho 4 test.
2. `workerInfo.parallelIndex` đưa vào email ⇒ dễ nhìn thấy tài khoản thuộc worker nào; `Date.now()` ⇒ không trùng giữa các lần chạy.
3. `bookApi` (test-scope) tạo client có header Bearer, `dispose()` sau mỗi test.
4. `mode: 'parallel'` ⇒ 4 test chia cho 2 worker.
5. **Kết quả**: `4 passed`; annotation cho thấy 2 email khác nhau (`pw.w0...`, `pw.w1...`). Không in token ra console.

---

## Đáp án Bài 5

**1. Nguyên nhân flaky / Root causes**

| # | Vấn đề / Problem | Hậu quả / Effect |
|---|---|---|
| 1 | `let company` dùng chung, test "đổi tên" sửa nó | Worker khác không thấy thay đổi; kết quả phụ thuộc thứ tự |
| 2 | Test "tìm" phụ thuộc test "tạo" | Song song ⇒ "tìm" chạy trước/ở worker khác ⇒ fail |
| 3 | Tên cố định `PW Legacy` | Trùng với lần chạy trước/ worker khác |
| 4 | Assert `tbody tr` `.first()` | Phụ thuộc dữ liệu người khác trên site |
| 5 | Login trong `beforeEach` + `waitForTimeout(3000)` | Chậm; máy chậm thì chưa login xong |
| 6 | Không cleanup | Rác tích luỹ, làm search trả nhiều dòng |

**2. Config**

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
import 'dotenv/config';

process.env.RUN_ID ??= String(Date.now()); // worker kế thừa biến môi trường từ tiến trình chính

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  workers: process.env.CI ? 2 : 4,
  retries: process.env.CI ? 1 : 0,
  forbidOnly: !!process.env.CI,
  use: { baseURL: 'https://crm.anhtester.com', trace: 'on-first-retry' },
  projects: [
    { name: 'setup', testMatch: /auth\.setup\.ts/, teardown: 'cleanup' },
    {
      name: 'cleanup',
      testMatch: /cleanup\.teardown\.ts/,
      use: { storageState: 'playwright/.auth/admin.json' },
    },
    {
      name: 'chromium',
      testIgnore: /.*\.(setup|teardown)\.ts/,
      use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/admin.json' },
      dependencies: ['setup'],
    },
  ],
});
```

**3. Factory dùng RUN_ID + spec độc lập**

```ts
// utils/unique.ts
import { faker } from '@faker-js/faker';
import { test } from '@playwright/test';

export const RUN_PREFIX = `PW ${process.env.RUN_ID}`;

export function uniqueCompany(label: string): string {
  return `${RUN_PREFIX} ${label} ${test.info().parallelIndex}-${faker.string.alphanumeric(5)}`;
}
```

```ts
// tests/customers/refactored.spec.ts
import { test, expect } from '../../fixtures/crm.fixture';
import { uniqueCompany } from '../../utils/unique';

test('tạo customer và tìm thấy trong danh sách', async ({ createCustomer, customersList }) => {
  const company = uniqueCompany('Create');
  await createCustomer({ company });

  await customersList.open();
  await customersList.search(company);
  await expect(customersList.rowByCompany(company)).toHaveCount(1);
});

test('đổi tên customer', async ({ page, createCustomer, customerForm }) => {
  const original = uniqueCompany('Rename');
  const renamed = `${original} Renamed`;
  await createCustomer({ company: original });

  await test.step('Đổi tên trên trang hồ sơ', async () => {
    await customerForm.company.fill(renamed);
    await customerForm.saveButton.click();
    await expect(page).toHaveURL(/\/client\/\d+/);
    await expect(customerForm.company).toHaveValue(renamed);
    createCustomer.renamed(original, renamed); // báo fixture: hãy xoá theo tên mới
  });
});
```

Test "đổi tên" làm lộ ra một điểm yếu của fixture gốc: nó nhớ **tên** để xoá, nhưng tên đã đổi ⇒ teardown tìm tên cũ và fail. Vì vậy ta nâng cấp fixture có thêm hàm `renamed(old, new)`:
*The rename test exposes a weakness: the fixture tracks names, so we add a `renamed()` helper.*

```ts
// fixtures/crm.fixture.ts (bản nâng cấp / upgraded)
import { test as base } from '@playwright/test';
import { CustomerFormPage, type CustomerData } from '../pages/customer-form.page';
import { CustomersListPage } from '../pages/customers-list.page';

type CreateCustomer = ((data: CustomerData) => Promise<string>) & {
  renamed(oldName: string, newName: string): void;
};

type CrmFixtures = {
  customerForm: CustomerFormPage;
  customersList: CustomersListPage;
  createCustomer: CreateCustomer;
};

export const test = base.extend<CrmFixtures>({
  customerForm: async ({ page }, use) => {
    await use(new CustomerFormPage(page));
  },
  customersList: async ({ page }, use) => {
    await use(new CustomersListPage(page));
  },
  createCustomer: async ({ customerForm, customersList }, use) => {
    const created = new Set<string>();

    const create = async (data: CustomerData) => {
      await customerForm.open();
      await customerForm.fill(data);
      const id = await customerForm.save();
      created.add(data.company);
      return id;
    };
    const fn: CreateCustomer = Object.assign(create, {
      renamed(oldName: string, newName: string) {
        created.delete(oldName);
        created.add(newName);
      },
    });

    await use(fn);
    for (const company of created) await customersList.deleteByCompany(company);
  },
});

export { expect } from '@playwright/test';
```

1. `CreateCustomer` là kiểu "hàm có thêm thuộc tính" (`& { renamed(...) }`).
2. `Object.assign(create, {...})` gắn hàm `renamed` vào chính hàm `create`.
3. `Set` tránh xoá trùng; teardown xoá theo **tên hiện tại** của mỗi customer.
4. (Nếu xoá được theo **id** — ví dụ qua URL hành động xoá của ứng dụng — thì còn bền hơn vì id không đổi khi đổi tên.)

```ts
// tests/cleanup.teardown.ts — lưới an toàn: xoá mọi customer còn sót của RUN_ID này
import { test as teardown, expect } from '@playwright/test';
import { CustomersListPage } from '../pages/customers-list.page';

teardown('xoá customer còn sót của lần chạy', async ({ page }) => {
  const prefix = `PW ${process.env.RUN_ID}`;
  const list = new CustomersListPage(page);
  const MAX_DELETES = 50; // chặn vòng lặp vô hạn / safety limit

  for (let i = 0; i < MAX_DELETES; i++) {
    await list.open();
    await list.searchBox.fill(prefix);
    const row = list.rowByCompany(prefix).first();
    // Chờ ngắn xem còn dòng nào không; hết thì dừng / stop when nothing is left
    const hasLeftover = await row
      .waitFor({ state: 'visible', timeout: 3000 })
      .then(() => true)
      .catch(() => false);
    if (!hasLeftover) break;

    await row.hover();
    page.once('dialog', (d) => d.accept());
    await row.getByRole('link', { name: 'Delete' }).click();
  }

  await list.open();
  await list.searchBox.fill(prefix);
  await expect(list.rowByCompany(prefix)).toHaveCount(0);
});
```

**4. Chứng minh / Prove it**

```powershell
npx playwright test tests/customers/refactored.spec.ts --repeat-each=3 --workers=4
```

**Giải thích / Explanation**

1. `process.env.RUN_ID ??= ...` trong config: tiến trình chính đặt biến trước khi tạo worker ⇒ mọi worker thấy **cùng** `RUN_ID` ⇒ teardown biết chính xác tiền tố cần dọn.
2. Setup project + storageState thay cho login trong `beforeEach`; không còn `waitForTimeout`.
3. Mỗi test tự tạo dữ liệu riêng với `uniqueCompany` (RUN_ID + parallelIndex + Faker) ⇒ `--repeat-each=3` cũng không trùng.
4. Assert theo đúng dòng của mình (`rowByCompany`), không theo vị trí.
5. Ba lớp dọn dẹp: fixture (theo test) → teardown project (lưới an toàn theo RUN_ID).
6. Teardown lặp: mở danh sách → tìm theo tiền tố → xoá dòng đầu tiên, cho đến khi không còn dòng nào (`waitFor` 3 giây không thấy ⇒ dừng); `MAX_DELETES` chặn vòng lặp vô hạn. Mỗi vòng mở lại trang vì xoá xong Perfex tải lại bảng.
7. Fixture nâng cấp `renamed()` giúp test đổi tên vẫn được dọn đúng tên mới.
8. **Kết quả mong đợi**: `6 passed` (2 test × 3 lần lặp) + setup + cleanup, và tìm `PW <RUN_ID>` trên CRM không còn kết quả.

> ⚠️ Link "Delete" (hiện khi hover) và hộp `confirm()` là hành vi của Perfex CRM — hãy kiểm tra DOM thực tế trước khi chạy.

---

⬅️ [Về bài giảng / Back to lesson](./README.md) · 🎤 [Phỏng vấn / Interview](./phong-van.md)
