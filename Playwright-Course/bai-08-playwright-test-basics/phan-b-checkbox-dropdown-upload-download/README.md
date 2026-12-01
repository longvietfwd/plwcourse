# Bài 8 (Phần B) — Checkbox, Radio, Dropdown, Upload, Download File
# Lesson 8 (Part B) — Checkbox, Radio, Dropdown, File Upload & Download

> Chào em! Ở Phần A em đã biết cách viết một file test, dùng `describe`, `step`, hooks. Phần này thầy sẽ dạy em điều khiển những "control" khó hơn ô text một chút: ô tick, nút chọn tròn, danh sách thả xuống, tải file lên và tải file về.
> *In Part A you learned how to structure tests. In this part you will control form widgets that are trickier than a text box.*

---

## Mục lục / Table of contents

- [0. Chuẩn bị chung / Common setup](#0-chuẩn-bị-chung--common-setup)
- [1. Checkbox và Radio Button / Checkboxes and Radio Buttons](#1-checkbox-và-radio-button--checkboxes-and-radio-buttons)
  - [1.1 Kiến thức nền tảng / Foundations](#11-kiến-thức-nền-tảng--foundations)
  - [1.2 Cú pháp và cách sử dụng / Syntax & usage](#12-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#13-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [1.4 Best Practices](#14-best-practices)
- [2. Dropdown — thẻ select và dropdown tự dựng / Native select & custom dropdowns](#2-dropdown--thẻ-select-và-dropdown-tự-dựng--native-select--custom-dropdowns)
  - [2.1 Kiến thức nền tảng / Foundations](#21-kiến-thức-nền-tảng--foundations)
  - [2.2 Cú pháp và cách sử dụng / Syntax & usage](#22-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#23-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [2.4 Best Practices](#24-best-practices)
- [3. Upload File với setInputFiles / Uploading files with setInputFiles](#3-upload-file-với-setinputfiles--uploading-files-with-setinputfiles)
  - [3.1 Kiến thức nền tảng / Foundations](#31-kiến-thức-nền-tảng--foundations)
  - [3.2 Cú pháp và cách sử dụng / Syntax & usage](#32-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#33-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [3.4 Best Practices](#34-best-practices)
- [4. Download File và kiểm tra file tải về / Downloading files and verifying them](#4-download-file-và-kiểm-tra-file-tải-về--downloading-files-and-verifying-them)
  - [4.1 Kiến thức nền tảng / Foundations](#41-kiến-thức-nền-tảng--foundations)
  - [4.2 Cú pháp và cách sử dụng / Syntax & usage](#42-cú-pháp-và-cách-sử-dụng--syntax--usage)
  - [4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage](#43-ứng-dụng-thực-tế-trong-playwright--real-world-playwright-usage)
  - [4.4 Best Practices](#44-best-practices)
- [Tổng kết / Summary](#tổng-kết--summary)
- [Bài tập và phỏng vấn / Exercises & interview](#bài-tập-và-phỏng-vấn--exercises--interview)

---

## 0. Chuẩn bị chung / Common setup

Trong cả bài, thầy dùng hai trang thực hành:

| Trang / Site | Dùng cho / Used for |
|---|---|
| CRM — `https://crm.anhtester.com` (Perfex CRM) | Checkbox "Remember me", dropdown Country (bootstrap-select), trang import khách hàng |
| `page.setContent(...)` | Những thứ CRM **không có** hoặc khó kiểm soát: radio button, `<select multiple>`, input file đơn giản, nút download sinh file |

> **Lưu ý / Note:** CRM không có radio button ở trang login và việc tạo file download trên trang demo chung không ổn định, nên thầy dùng `page.setContent()` để tự dựng một trang HTML nhỏ ngay trong test. *The CRM lacks some widgets, so we build tiny inline HTML pages with `page.setContent()`.*

Tài khoản đăng nhập **chỉ** lấy từ biến môi trường / *Credentials come only from environment variables*:

```ts
// .env (KHÔNG commit file này / never commit this file)
// CRM_USER=...
// CRM_PASSWORD=...
const user = process.env.CRM_USER!;
const password = process.env.CRM_PASSWORD!;
```

Page Object đăng nhập dùng chung cho các ví dụ / *Shared login Page Object*:

```ts
// pages/login.page.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly email: Locator;
  readonly password: Locator;
  readonly rememberMe: Locator;
  readonly loginButton: Locator;

  constructor(private readonly page: Page) {
    this.email = page.getByLabel('Email Address');
    this.password = page.getByLabel('Password');
    this.rememberMe = page.getByRole('checkbox', { name: 'Remember me' });
    this.loginButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
    await expect(this.page.getByRole('heading', { name: 'Login' })).toBeVisible();
  }

  async login(user: string, pass: string, remember = false) {
    await this.email.fill(user);
    await this.password.fill(pass);
    await this.rememberMe.setChecked(remember); // idempotent: đúng trạng thái mong muốn
    await this.loginButton.click();
    await expect(this.page).toHaveTitle(/Dashboard/);
  }
}
```

| Dòng / Line | Giải thích / Explanation |
|---|---|
| `getByLabel('Email Address')` | Tìm ô input theo nhãn hiển thị — giống cách người dùng nhìn. *Find input by its visible label.* |
| `getByRole('checkbox', { name: 'Remember me' })` | Tìm checkbox theo vai trò + tên truy cập. *Find by ARIA role and accessible name.* |
| `setChecked(remember)` | Đặt checkbox về đúng trạng thái `true/false` — gọi bao nhiêu lần cũng cho cùng kết quả. |
| `toHaveTitle(/Dashboard/)` | Assertion "web-first": tự chờ đến khi title chứa "Dashboard". |

---

## 1. Checkbox và Radio Button / Checkboxes and Radio Buttons

### 1.1 Kiến thức nền tảng / Foundations

**Checkbox (ô đánh dấu)** giống những ô vuông trong phiếu khảo sát: em có thể tick **nhiều** ô cùng lúc, và mỗi ô độc lập (bật/tắt).
*A checkbox is an independent on/off toggle; several can be checked at the same time.*

**Radio button (nút chọn một)** giống nút chọn kênh trên radio cũ: bấm kênh này thì kênh kia tự nhả ra. Trong một **nhóm** (cùng thuộc tính `name`), chỉ chọn được **đúng một**.
*A radio button belongs to a group (same `name`); exactly one option in the group can be selected.*

**Vì sao cần học riêng? / Why does it matter?**
- Nếu dùng `click()` cho checkbox, em chỉ "đảo trạng thái" (toggle). Nếu checkbox **đã** được tick sẵn (ví dụ trình duyệt nhớ lựa chọn), `click()` lại **bỏ** tick → test sai mà không báo lỗi.
- Playwright có `check()`/`uncheck()`/`setChecked()` để **đặt trạng thái mong muốn** và **tự kiểm tra** sau khi thao tác — nếu trạng thái không đổi, nó báo lỗi ngay.
*`check()` guarantees the final state and verifies it; `click()` only toggles.*

**Vấn đề nó giải quyết trong Automation / Problem solved:** test ổn định (deterministic) bất kể trạng thái ban đầu; kiểm tra được các tuỳ chọn như "Remember me", "Đồng ý điều khoản", "Giới tính", "Phương thức thanh toán".

**So sánh dễ nhầm / Easily confused concepts**

| | Checkbox | Radio |
|---|---|---|
| Số lựa chọn / Selections | 0..n | đúng 1 trong nhóm / exactly 1 per group |
| `check()` | ✅ tick | ✅ chọn |
| `uncheck()` | ✅ bỏ tick | ❌ **lỗi** — không thể bỏ chọn radio |
| `setChecked(false)` | ✅ | ❌ lỗi tương tự |
| Bỏ chọn bằng cách nào? | `uncheck()` | Chọn radio **khác** trong nhóm |

| Hàm / Method | Ý nghĩa / Meaning |
|---|---|
| `click()` | Click chuột thuần tuý, **đảo** trạng thái, không kiểm tra kết quả. *Raw click, toggles.* |
| `check()` | Đảm bảo **được tick**; nếu đã tick thì không làm gì. *Ensure checked.* |
| `uncheck()` | Đảm bảo **không tick**. *Ensure unchecked.* |
| `setChecked(bool)` | Đặt theo giá trị boolean — tiện khi dữ liệu đến từ biến. *Set from a boolean.* |
| `isChecked()` | **Đọc** trạng thái ngay lập tức → `Promise<boolean>`, **không chờ**. *Reads once, no retry.* |
| `expect(l).toBeChecked()` | **Khẳng định** + tự chờ/retry đến khi đúng. *Assertion with auto-retry.* |

---

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
await locator.check(options?);
await locator.uncheck(options?);
await locator.setChecked(checked: boolean, options?);
await expect(locator).toBeChecked();                    // đang tick
await expect(locator).toBeChecked({ checked: false });  // đang KHÔNG tick
await expect(locator).not.toBeChecked();                // tương đương dòng trên
```

- `locator` — phần tử `input[type=checkbox]`, `input[type=radio]`, hoặc phần tử có `role="checkbox"`/`role="radio"` (kể cả `aria-checked`).
- `options` hay dùng: `{ force: true }` (bỏ qua kiểm tra actionability — hạn chế dùng), `{ timeout }`, `{ position }`, `{ trial: true }` (chỉ chạy kiểm tra, không click).
*Works on native inputs and ARIA checkboxes/radios.*

#### Ví dụ 1 (đơn giản) — Tick "Remember me" trên CRM / Simple: tick "Remember me"

```ts
import { test, expect } from '@playwright/test';

test('tick Remember me', async ({ page }) => {
  await page.goto('https://crm.anhtester.com/admin/authentication');   // 1
  const remember = page.getByRole('checkbox', { name: 'Remember me' }); // 2
  await expect(remember).not.toBeChecked();                            // 3
  await remember.check();                                              // 4
  await expect(remember).toBeChecked();                                // 5
  await remember.uncheck();                                            // 6
  await expect(remember).toBeChecked({ checked: false });              // 7
});
```

1. Mở trang login. *Open login page.*
2. Lấy checkbox theo role + tên "Remember me" (tương ứng `#remember`).
3. Khẳng định ban đầu chưa tick.
4. `check()` — tick. Playwright cuộn tới, chờ hiển thị/enable, click, rồi **kiểm tra** đã tick.
5. Khẳng định đã tick.
6. `uncheck()` — bỏ tick.
7. Cách viết khác của "không tick".

**Kết quả mong đợi / Expected result:**
```
  ✓  1 [chromium] › checkbox.spec.ts:3:5 › tick Remember me (1.2s)
  1 passed
```

#### Ví dụ 2 (trung bình) — Radio button bằng `setContent` / Intermediate: radios via setContent

CRM không có radio ở trang công khai, nên ta tự dựng HTML. *The CRM has no handy radio group, so we use inline HTML.*

```ts
import { test, expect } from '@playwright/test';

test('chọn phương thức thanh toán / choose payment method', async ({ page }) => {
  await page.setContent(`
    <fieldset>
      <legend>Payment</legend>
      <label><input type="radio" name="pay" value="cash" checked> Cash</label>
      <label><input type="radio" name="pay" value="card"> Card</label>
      <label><input type="radio" name="pay" value="bank"> Bank transfer</label>
    </fieldset>
    <p id="out"></p>
    <script>
      document.querySelectorAll('input[name=pay]').forEach(r =>
        r.addEventListener('change', e => out.textContent = 'Selected: ' + e.target.value));
    </script>
  `);                                                                    // 1

  const cash = page.getByRole('radio', { name: 'Cash' });               // 2
  const card = page.getByRole('radio', { name: 'Card' });

  await expect(cash).toBeChecked();                                     // 3
  await card.check();                                                   // 4
  await expect(card).toBeChecked();                                     // 5
  await expect(cash).not.toBeChecked();                                 // 6
  await expect(page.locator('#out')).toHaveText('Selected: card');      // 7

  // await card.uncheck(); // ❌ sẽ ném lỗi: radio không thể uncheck
});
```

1. `setContent` thay toàn bộ nội dung trang bằng HTML ta viết — 3 radio cùng `name="pay"`, "Cash" chọn sẵn; script in giá trị khi thay đổi.
2. `getByRole('radio', { name })` — tên lấy từ `<label>` bao quanh.
3. Ban đầu "Cash" được chọn.
4. Chọn "Card".
5–6. "Card" được chọn, "Cash" **tự động** bị bỏ chọn (cùng nhóm).
7. Kiểm tra giao diện phản ứng đúng (sự kiện `change` đã chạy).

**Kết quả mong đợi:** test pass; `#out` hiển thị `Selected: card`. Nếu bỏ comment dòng `uncheck()` → lỗi kiểu *"Error: Cannot uncheck radio button..."*.

#### Ví dụ 3 (nâng cao) — `setChecked` theo dữ liệu & nhóm checkbox / Advanced: data-driven setChecked

```ts
import { test, expect } from '@playwright/test';

const permissions = { view: true, create: true, edit: false, delete: false }; // 1

test('đặt quyền theo dữ liệu / set permissions from data', async ({ page }) => {
  await page.setContent(`
    <label><input type="checkbox" name="perm" value="view" checked> View</label>
    <label><input type="checkbox" name="perm" value="create"> Create</label>
    <label><input type="checkbox" name="perm" value="edit" checked> Edit</label>
    <label><input type="checkbox" name="perm" value="delete"> Delete</label>
  `);

  for (const [perm, enabled] of Object.entries(permissions)) {           // 2
    const box = page.getByRole('checkbox', { name: perm, exact: false }); // 3
    await box.setChecked(enabled);                                       // 4
    await expect(box).toBeChecked({ checked: enabled });                 // 5
  }

  const checkedValues = await page                                       // 6
    .locator('input[name=perm]:checked')
    .evaluateAll(els => els.map(e => (e as HTMLInputElement).value));
  expect(checkedValues).toEqual(['view', 'create']);                     // 7
});
```

1. Dữ liệu mong muốn — trong dự án thật có thể đọc từ JSON.
2. Duyệt từng cặp `[tên, bật/tắt]`.
3. Tìm checkbox theo tên (không phân biệt hoa thường vì `exact: false`).
4. `setChecked(enabled)` — không cần `if (enabled) check() else uncheck()`. "Edit" đang tick sẵn → bị bỏ; "View" đang tick → giữ nguyên.
5. Assertion động với `{ checked: enabled }`.
6. Lấy danh sách value đang tick bằng `evaluateAll` (chạy trong trình duyệt).
7. So sánh mảng: `['view', 'create']`.

**Kết quả mong đợi:** `checkedValues = ['view', 'create']`, test pass.

---

### 1.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Kịch bản: đăng nhập CRM **có** tick "Remember me" và kiểm tra cookie ghi nhớ được tạo. *Scenario: login with "Remember me" and verify a persistent cookie exists.*

```ts
// tests/login-remember.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/login.page';

test('login với Remember me tạo cookie lâu dài / persistent cookie', async ({ page, context }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!, true);

  const cookies = await context.cookies();
  // Perfex đặt cookie "autologin" khi tick Remember me — kiểm tra DOM/DevTools trước khi tin.
  const persistent = cookies.filter(c => c.expires > Date.now() / 1000 + 60 * 60);
  expect(persistent.length).toBeGreaterThan(0);
});
```

> ⚠️ Tên cookie cụ thể (ví dụ `autologin`) phụ thuộc phiên bản Perfex — em hãy mở DevTools → Application → Cookies để xác nhận. Ở đây thầy chỉ kiểm tra "có ít nhất một cookie hết hạn sau hơn 1 giờ". *Verify the actual cookie name in DevTools.*

**❌ Code chưa tốt / Bad**

```ts
await page.click('#remember');                 // toggle mù / blind toggle
const checked = await page.isChecked('#remember');
expect(checked).toBe(true);                    // không retry, dùng API cũ page.click/page.isChecked
```

**✅ Code tốt / Good**

```ts
const remember = page.getByRole('checkbox', { name: 'Remember me' });
await remember.check();                         // đảm bảo trạng thái cuối
await expect(remember).toBeChecked();           // web-first, tự chờ
```

**Vì sao / Why:** `click()` phụ thuộc trạng thái ban đầu; `isChecked()` + `expect(...).toBe()` chỉ đọc một lần, không chờ. Phiên bản tốt dùng locator theo role (bền khi đổi id/CSS), `check()` tự xác minh, assertion tự retry.

---

### 1.4 Best Practices

**Lỗi người mới / Beginner mistakes**

| ❌ Sai / Wrong | ✅ Sửa / Fix | Lý do / Reason |
|---|---|---|
| `await box.click()` để "tick" | `await box.check()` | click chỉ đảo trạng thái |
| `expect(await box.isChecked()).toBe(true)` | `await expect(box).toBeChecked()` | assertion web-first có retry |
| `await radio.uncheck()` | `await otherRadio.check()` | radio không uncheck được |
| `box.check()` (quên `await`) | `await box.check()` | không await → test chạy tiếp trước khi tick xong |
| `check({ force: true })` khi checkbox bị che | Click vào `<label>` hoặc tìm đúng phần tử hiển thị | `force` che giấu bug UI thật |

**Checkbox "tự dựng" (custom) bị ẩn / Hidden custom checkbox:** nhiều UI ẩn `<input>` thật (`opacity:0`) và vẽ ô giả bằng CSS. `getByRole('checkbox')` vẫn tìm được input; `check()` sẽ click vào vị trí input — nếu bị phần tử khác che, Playwright báo *"element intercepts pointer events"*. Cách xử lý: `getByLabel('...')` + `check()` (Playwright click lên label được liên kết), hoặc click vào phần tử hiển thị rồi `expect(input).toBeChecked()`.

**Senior để ý gì / What seniors watch for**
- Dùng `setChecked(value)` trong Page Object để API của page nhận boolean → dễ data-driven.
- Không đọc `isChecked()` rồi rẽ nhánh `if` trong test — test phải **xác định** (deterministic). `isChecked()` chỉ hợp lý trong helper/điều kiện thật sự cần.
- Kiểm tra **hệ quả** (cookie, dữ liệu lưu, UI thay đổi), không chỉ trạng thái ô tick.
- Với `role="checkbox"` + `aria-checked="mixed"` (tri-state), dùng `toBeChecked({ indeterminate: true })` (Playwright ≥ 1.50).

**Tối ưu & bảo trì / Optimization & maintainability:** đặt locator trong Page Object, tên method mang nghĩa nghiệp vụ (`setRememberMe(true)`), không lộ chi tiết `#remember` ra test.

---

## 2. Dropdown — thẻ select và dropdown tự dựng / Native select & custom dropdowns

### 2.1 Kiến thức nền tảng / Foundations

**Dropdown (danh sách thả xuống)** giống thực đơn gập: bấm vào mới bung danh sách ra, chọn một (hoặc vài) món.
*A dropdown is a collapsible list of options.*

Có **hai loại** rất khác nhau với tool automation / *Two very different kinds*:

1. **Native `<select>`** — thẻ HTML chuẩn, trình duyệt tự vẽ. Playwright có hàm riêng `selectOption()` chọn **trực tiếp** mà không cần mở danh sách.
   *A native `<select>` is handled with `selectOption()`.*
2. **Custom dropdown (dropdown tự dựng)** — được vẽ bằng `div/ul/li/button` + JavaScript (bootstrap-select, React-Select, MUI Select...). Không có `<select>` hiển thị → **phải thao tác như người dùng**: click mở, (gõ tìm), click lựa chọn.
   *A custom dropdown is just divs + JS; you interact like a user: open, (search), click.*

**Nhận biết bằng DevTools / How to tell:** chuột phải → Inspect. Nếu thấy phần tử hiển thị là `<select>` → native. Nếu thấy `<button>`/`<div>` và `<select>` thật có `display:none` (hoặc không có) → custom.

Trên CRM, Country ở `/admin/clients/client` là **bootstrap-select**: thẻ `<select id="country">` thật bị ẩn, phía trên là `button[data-id="country"]` + menu có ô tìm kiếm (live search).

| | Native `<select>` | Custom dropdown (bootstrap-select...) |
|---|---|---|
| Phần tử hiển thị | `<select>` | `<button>`, `<div>`, `<li>` |
| Cách chọn | `selectOption()` | `click()` mở → `fill()` tìm → `click()` option |
| Assertion | `toHaveValue()` / `toHaveValues()` | `toContainText()` trên nút; hoặc `toHaveValue()` trên select ẩn |
| Có cần mở danh sách? | Không | Có |
| Dùng `selectOption` được không? | ✅ | ❌ (select ẩn → lỗi "not visible"; ép `force` thì UI không cập nhật) |

---

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
await select.selectOption(values, options?);   // trả về Promise<string[]> — các value đã chọn
```

`values` có thể là / *can be*:

| Dạng / Form | Ví dụ / Example | Khớp theo / Matches by |
|---|---|---|
| `string` | `'vn'` hoặc `'Vietnam'` | value **hoặc** label |
| `{ value }` | `{ value: 'vn' }` | chỉ value |
| `{ label }` | `{ label: 'Vietnam' }` | chỉ text hiển thị |
| `{ index }` | `{ index: 2 }` | vị trí (bắt đầu từ 0) |
| Mảng / array | `['vn', 'jp']` | nhiều lựa chọn (cần `<select multiple>`) |
| `[]` | `[]` | bỏ chọn tất cả |

Assertion: `expect(select).toHaveValue('vn')`, `expect(select).toHaveValues(['vn','jp'])` (multiple), `expect(select.locator('option:checked')).toHaveText('Vietnam')`.

#### Ví dụ 1 (đơn giản) — chọn theo value / label / index

```ts
import { test, expect } from '@playwright/test';

test('native select basics', async ({ page }) => {
  await page.setContent(`
    <label for="c">Country</label>
    <select id="c">
      <option value="">-- choose --</option>
      <option value="vn">Vietnam</option>
      <option value="jp">Japan</option>
      <option value="us">United States</option>
    </select>`);                                         // 1
  const country = page.getByLabel('Country');            // 2

  await country.selectOption('vn');                      // 3
  await expect(country).toHaveValue('vn');

  await country.selectOption({ label: 'Japan' });        // 4
  await expect(country).toHaveValue('jp');

  const picked = await country.selectOption({ index: 3 }); // 5
  console.log(picked);                                   // ['us']
  await expect(country.locator('option:checked')).toHaveText('United States'); // 6
});
```

1. Trang có `<select id="c">` gắn label "Country".
2. `getByLabel` tìm được `<select>` (role `combobox`).
3. Chọn theo value `'vn'` (string cũng có thể khớp label).
4. Chọn theo text hiển thị.
5. Chọn theo vị trí (index 3 = option thứ 4) — hàm **trả về** mảng value đã chọn.
6. Kiểm tra text của option đang chọn.

**Kết quả mong đợi:** console in `[ 'us' ]`; test pass.

#### Ví dụ 2 (trung bình) — `<select multiple>`

```ts
test('multi select', async ({ page }) => {
  await page.setContent(`
    <label for="g">Groups</label>
    <select id="g" multiple>
      <option value="1">VIP</option>
      <option value="2">Wholesale</option>
      <option value="3">Retail</option>
    </select>`);
  const groups = page.getByLabel('Groups');

  await groups.selectOption(['1', '3']);                       // 1
  await expect(groups).toHaveValues(['1', '3']);               // 2

  await groups.selectOption([{ label: 'Wholesale' }]);         // 3
  await expect(groups).toHaveValues(['2']);

  await groups.selectOption([]);                               // 4
  await expect(groups).toHaveValues([]);
});
```

1. Chọn 2 option theo value.
2. `toHaveValues` (số nhiều) so sánh toàn bộ danh sách đã chọn.
3. Gọi lại `selectOption` **thay thế** lựa chọn cũ (không cộng dồn) → chỉ còn "Wholesale".
4. Mảng rỗng → bỏ chọn tất cả.

**Kết quả mong đợi:** pass; sau bước 3 chỉ còn `['2']`.

#### Ví dụ 3 (nâng cao) — dropdown tự dựng bootstrap-select trên CRM (Country)

```ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/login.page';

test('chọn Country bằng live search / pick Country via live search', async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);
  await page.goto('https://crm.anhtester.com/admin/clients/client');           // 1

  const toggle = page.locator('button[data-id="country"]');                   // 2
  const wrapper = page.locator('div.bootstrap-select', { has: toggle });      // 3

  await toggle.click();                                                       // 4
  await wrapper.locator('.bs-searchbox input').fill('Viet');                  // 5
  await wrapper.locator('.dropdown-menu li a')
    .filter({ hasText: /^\s*Vietnam\s*$/ })
    .click();                                                                 // 6

  await expect(toggle).toContainText('Vietnam');                              // 7
  await expect(page.locator('#country option:checked')).toHaveText('Vietnam');// 8
});
```

1. Vào form "New Customer".
2. Nút hiển thị của bootstrap-select có `data-id` = id của `<select>` thật.
3. Khung bao `div.bootstrap-select` chứa cả nút lẫn menu → scope locator để không nhầm với dropdown khác (Currency, Groups...).
4. Click mở menu.
5. Gõ vào ô live search → danh sách lọc còn các nước chứa "Viet".
6. Click đúng option; regex `^\s*Vietnam\s*$` tránh khớp nhầm nước có tên dài hơn.
7. Nút hiển thị tên nước đã chọn.
8. `<select>` ẩn cũng đã cập nhật (assertion `toHaveText` không yêu cầu phần tử hiển thị).

**Kết quả mong đợi:** nút Country hiển thị "Vietnam", test pass.

> ⚠️ Class `.bs-searchbox`, `.dropdown-menu li a` là cấu trúc chuẩn của bootstrap-select; em hãy Inspect lại trên CRM vì phiên bản có thể khác (một số bản dùng `role="option"` → có thể dùng `wrapper.getByRole('option', { name: 'Vietnam' })`). *Inspect the DOM to confirm the class names.*

---

### 2.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Đóng gói bootstrap-select vào Page Object dùng lại cho Country, Currency, Groups. *Wrap bootstrap-select in a reusable Page Object helper.*

```ts
// pages/components/bootstrap-select.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class BootstrapSelect {
  readonly toggle: Locator;
  readonly wrapper: Locator;

  constructor(private readonly page: Page, dataId: string) {
    this.toggle = page.locator(`button[data-id="${dataId}"]`);
    this.wrapper = page.locator('div.bootstrap-select', { has: this.toggle });
  }

  async choose(text: string) {
    await this.toggle.click();
    const search = this.wrapper.locator('.bs-searchbox input');
    if (await search.count()) await search.fill(text);   // chỉ một số dropdown có live search
    await this.wrapper.locator('.dropdown-menu li a')
      .filter({ hasText: new RegExp(`^\\s*${escapeRegex(text)}\\s*$`) })
      .click();
    await expect(this.toggle).toContainText(text);
  }
}

function escapeRegex(s: string) {
  return s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
}
```

```ts
// pages/customer-form.page.ts
import { type Page, expect } from '@playwright/test';
import { BootstrapSelect } from './components/bootstrap-select';

export class CustomerFormPage {
  readonly country: BootstrapSelect;
  constructor(private readonly page: Page) {
    this.country = new BootstrapSelect(page, 'country');
  }
  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients/client');
  }
  async fillCompany(name: string) {
    await this.page.locator('#company').fill(name);
  }
  async save() {
    await this.page.getByRole('button', { name: 'Save' }).first().click();
  }
}
```

```ts
// tests/customer-country.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/login.page';
import { CustomerFormPage } from '../pages/customer-form.page';

test('tạo khách hàng có Country / create customer with country', async ({ page }) => {
  const company = `PW Country ${Date.now()}`;            // dữ liệu duy nhất / unique data
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);

  const form = new CustomerFormPage(page);
  await form.goto();
  await form.fillCompany(company);
  await form.country.choose('Vietnam');
  await form.save();

  await expect(page.getByText(company).first()).toBeVisible();
  // Dọn dẹp: xoá khách hàng vừa tạo ở afterEach (xem bai-tap.md, bài Middle+)
  // Cleanup: delete the customer in afterEach.
});
```

**❌ Code chưa tốt / Bad**

```ts
await page.locator('#country').selectOption('243', { force: true }); // ép chọn trên select ẩn
await page.click('text=Vietnam');                                     // có thể khớp chữ ở chỗ khác
await page.waitForTimeout(2000);                                      // chờ cứng
```

**✅ Code tốt / Good**

```ts
await form.country.choose('Vietnam');   // mở → tìm → click → tự xác nhận
```

**Vì sao / Why:** ép `selectOption` với `force` lên `<select>` ẩn có thể đổi giá trị nhưng **UI bootstrap-select không đồng bộ** và bỏ qua cách người dùng thật thao tác → test "xanh" trong khi chức năng có thể hỏng. Value `'243'` là id nội bộ, khó đọc. `text=Vietnam` không giới hạn phạm vi. `waitForTimeout` làm test chậm và vẫn flaky.

---

### 2.4 Best Practices

**Lỗi người mới / Beginner mistakes**

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| `click()` vào `<select>` rồi `click()` vào `<option>` | `selectOption(...)` — option native không click được như phần tử thường |
| `selectOption` lên custom dropdown | Mở → click option như người dùng |
| `expect(await sel.inputValue()).toBe('vn')` | `await expect(sel).toHaveValue('vn')` |
| `toHaveValue` cho `<select multiple>` | `toHaveValues([...])` |
| Locator option không scope: `page.getByText('Vietnam')` | Scope trong wrapper của đúng dropdown |
| Chọn theo `{ index }` khi thứ tự có thể đổi | Ưu tiên `label` (đọc được) hoặc `value` (ổn định) |

**Senior để ý gì / What seniors watch for**
- **Chọn theo gì?** `label` dễ đọc, nhưng đổi khi đa ngôn ngữ; `value` ổn định nhưng có thể là id DB khác nhau giữa môi trường. Chọn theo ngữ cảnh và thống nhất trong team.
- Dropdown tải option **bất đồng bộ** (AJAX): `selectOption` tự chờ option xuất hiện; với custom dropdown, `click()` option cũng tự chờ — không cần sleep.
- Viết **component object** (`BootstrapSelect`) thay vì lặp code ở mọi page.
- Kiểm tra cả **dữ liệu sau khi lưu** (mở lại bản ghi, Country vẫn là Vietnam), không chỉ UI lúc chọn.

**Tối ưu / Optimization:** Live search giảm số phần tử phải render → nhanh và ít nhầm hơn với list dài (Country ~250 nước).

---

## 3. Upload File với setInputFiles / Uploading files with setInputFiles

### 3.1 Kiến thức nền tảng / Foundations

Khi em bấm "Chọn file", hệ điều hành mở **hộp thoại chọn file** (file chooser) — đây là cửa sổ của Windows/macOS, **không** phải HTML, nên Playwright không "click" vào được. Giống như gửi bưu phẩm: thay vì tự đi tới bưu điện (hộp thoại OS), ta **đưa thẳng gói hàng cho nhân viên** (`<input type="file">`).
*The OS file dialog is outside the page; Playwright bypasses it by setting files directly on the `<input type="file">`.*

**`setInputFiles()`** gán file trực tiếp vào `<input type="file">` và kích hoạt sự kiện `input`/`change` như người dùng thật.
*`setInputFiles()` attaches files to a file input and fires the change events.*

**Sự kiện `filechooser`**: khi trang **không có** input file dễ tìm (input tạo động, nút "Browse" tự dựng), ta "bắt" lúc trình duyệt định mở hộp thoại, rồi đưa file vào.
*Listen for the `filechooser` event when the input is hidden or created dynamically.*

| | `locator.setInputFiles()` | `page.waitForEvent('filechooser')` |
|---|---|---|
| Khi dùng | Tìm được `<input type=file>` (kể cả ẩn) | Input không tìm được / tạo động khi click |
| Cần click nút? | Không | Có — click để kích hoạt hộp thoại |
| Độ đơn giản | ⭐⭐⭐ | ⭐⭐ |

> Lưu ý: `setInputFiles` **hoạt động cả khi input bị ẩn** (không cần visible) — vì nhiều UI giấu input thật và chỉ hiện nút đẹp.

---

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
await locator.setInputFiles(files, options?);
// files: string | string[] | FilePayload | FilePayload[]
// FilePayload = { name: string; mimeType: string; buffer: Buffer }
```

| Dạng / Form | Ví dụ | Ghi chú |
|---|---|---|
| Đường dẫn / path | `'data/a.csv'` | Đường dẫn tương đối tính từ **thư mục chạy lệnh** (cwd) |
| Nhiều file | `['a.png', 'b.png']` | Input phải có `multiple` |
| Buffer | `{ name, mimeType, buffer }` | Tạo file **trong bộ nhớ**, không cần file thật |
| Xoá / clear | `[]` | Bỏ hết file đã chọn |
| Thư mục | `'data/folder'` | Chỉ với `<input webkitdirectory>` |

#### Ví dụ 1 (đơn giản) — upload 1 file bằng đường dẫn

```ts
import { test, expect } from '@playwright/test';
import fs from 'node:fs/promises';

test('upload một file / single file', async ({ page }, testInfo) => {
  const filePath = testInfo.outputPath('hello.txt');              // 1
  await fs.writeFile(filePath, 'Xin chào Playwright');             // 2

  await page.setContent(`
    <label for="f">Attachment</label>
    <input id="f" type="file">
    <p id="fname"></p>
    <script>f.onchange = () => fname.textContent = f.files[0]?.name ?? '';</script>`); // 3

  const input = page.getByLabel('Attachment');                     // 4
  await input.setInputFiles(filePath);                             // 5
  await expect(page.locator('#fname')).toHaveText('hello.txt');    // 6
  await expect(input).toHaveValue(/hello\.txt$/);                  // 7
});
```

1. `testInfo.outputPath()` trả về đường dẫn trong thư mục output riêng của test (`test-results/...`) — không đụng file của người khác.
2. Tạo file mẫu.
3. Trang demo: input file + đoạn script hiển thị tên file khi `change`.
4. Tìm input theo label.
5. Gán file.
6. Giao diện hiển thị đúng tên.
7. Giá trị của input file trên trình duyệt là `C:\fakepath\hello.txt` → dùng regex kiểm tra đuôi.

**Kết quả mong đợi:** `#fname` = `hello.txt`, pass.

> Mẹo nhỏ: thầy đặt id là `fname` chứ không phải `name`, vì trong trình duyệt biến toàn cục `name` đã là `window.name`. *Avoid ids that clash with window globals.*

#### Ví dụ 2 (trung bình) — nhiều file, buffer, và xoá

```ts
test('multiple + buffer + clear', async ({ page }) => {
  await page.setContent(`
    <input id="f" type="file" multiple aria-label="Files">
    <ul id="list"></ul>
    <script>
      f.onchange = () => list.innerHTML =
        [...f.files].map(x => '<li>' + x.name + ' (' + x.size + 'B)</li>').join('');
    </script>`);
  const input = page.getByLabel('Files');

  await input.setInputFiles([                                           // 1
    { name: 'a.csv', mimeType: 'text/csv', buffer: Buffer.from('id,name\n1,An') },
    { name: 'b.json', mimeType: 'application/json', buffer: Buffer.from('{"ok":true}') },
  ]);
  await expect(page.locator('#list li')).toHaveText(['a.csv (12B)', 'b.json (11B)']); // 2

  await input.setInputFiles([]);                                        // 3
  await expect(page.locator('#list li')).toHaveCount(0);               // 4
});
```

1. Hai file tạo từ `Buffer` — không cần file trên đĩa; `mimeType` cho server biết loại file.
2. `toHaveText([...])` với mảng: so khớp lần lượt từng `<li>`. `'id,name\n1,An'` = 12 byte, `'{"ok":true}'` = 11 byte.
3. Mảng rỗng → xoá lựa chọn (trình duyệt vẫn bắn `change`).
4. Danh sách rỗng.

**Kết quả mong đợi:** pass; danh sách hiển thị 2 file rồi trống.

#### Ví dụ 3 (nâng cao) — sự kiện `filechooser` với nút tự dựng

```ts
test('filechooser với input tạo động / dynamic input', async ({ page }) => {
  await page.setContent(`
    <button id="pick">Upload avatar</button>
    <p id="out"></p>
    <script>
      pick.onclick = () => {
        const i = document.createElement('input');   // input chỉ tạo khi click
        i.type = 'file';
        i.onchange = () => out.textContent = 'Got ' + i.files[0].name;
        i.click();
      };
    </script>`);

  const chooserPromise = page.waitForEvent('filechooser');                 // 1
  await page.getByRole('button', { name: 'Upload avatar' }).click();       // 2
  const chooser = await chooserPromise;                                    // 3
  expect(chooser.isMultiple()).toBe(false);                                // 4
  await chooser.setFiles({                                                 // 5
    name: 'avatar.png', mimeType: 'image/png', buffer: Buffer.from([137, 80, 78, 71]),
  });
  await expect(page.locator('#out')).toHaveText('Got avatar.png');         // 6
});
```

1. **Đăng ký chờ sự kiện TRƯỚC** khi click (không `await` ngay) — nếu đợi sau click có thể lỡ sự kiện.
2. Click nút → trang tạo input và gọi `i.click()` → trình duyệt muốn mở hộp thoại.
3. Lấy đối tượng `FileChooser`. Playwright **chặn** hộp thoại OS, không có cửa sổ nào hiện.
4. `isMultiple()` cho biết input có cho chọn nhiều file không.
5. `setFiles` nhận cùng kiểu tham số như `setInputFiles`.
6. Trang nhận file.

**Kết quả mong đợi:** `#out` = `Got avatar.png`.

---

### 3.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

CRM có trang **Import Customers** tại `/admin/clients/import`: chọn file CSV, sau đó bấm "Simulate Import" (chạy thử, không ghi DB) hoặc "Import".
*The CRM customer import page accepts a CSV; "Simulate Import" validates without saving.*

> ⚠️ Thầy chưa khẳng định tên các phần tử ở trang này — em mở DevTools xác nhận: thường là `input[type=file][name="file_csv"]`, nút "Simulate Import", "Import", và link/nút "Download Sample". *Confirm selectors in DevTools first.*

```ts
// pages/customer-import.page.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class CustomerImportPage {
  readonly fileInput: Locator;
  readonly simulateButton: Locator;

  constructor(private readonly page: Page) {
    this.fileInput = page.locator('input[type="file"][name="file_csv"]');
    this.simulateButton = page.getByRole('button', { name: 'Simulate Import' });
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients/import');
  }

  async simulate(csv: { name: string; content: string }) {
    await this.fileInput.setInputFiles({
      name: csv.name,
      mimeType: 'text/csv',
      buffer: Buffer.from(csv.content, 'utf-8'),
    });
    await expect(this.fileInput).toHaveValue(new RegExp(`${csv.name.replace('.', '\\.')}$`));
    await this.simulateButton.click();
  }
}
```

```ts
// tests/customer-import.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/login.page';
import { CustomerImportPage } from '../pages/customer-import.page';

test('simulate import CSV khách hàng / simulate customer CSV import', async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);

  const company = `PW Import ${Date.now()}`;
  const csv = `Company,Email\n"${company}",pw${Date.now()}@example.test\n`; // cột phải khớp file mẫu của CRM

  const importPage = new CustomerImportPage(page);
  await importPage.goto();
  await importPage.simulate({ name: 'customers.csv', content: csv });

  // Simulate hiển thị bảng xem trước, không ghi DB → không cần dọn dẹp
  await expect(page.getByText(company)).toBeVisible();
});
```

> Header CSV thật phải lấy từ file "Download Sample" của CRM (xem phần 4.3) — thầy viết `Company,Email` để minh hoạ. *Use the real header from the sample file.*

**❌ Code chưa tốt / Bad**

```ts
await page.getByText('Choose file').click();            // mở hộp thoại OS → test treo
await page.setInputFiles('#file_csv', 'C:\\Users\\me\\Desktop\\customers.csv'); // đường dẫn tuyệt đối máy cá nhân
```

**✅ Code tốt / Good**

```ts
await importPage.fileInput.setInputFiles({
  name: 'customers.csv', mimeType: 'text/csv', buffer: Buffer.from(csv),
}); // dữ liệu sinh động, chạy được trên mọi máy và CI
```

**Vì sao / Why:** click mở hộp thoại không điều khiển được; đường dẫn máy cá nhân hỏng trên CI/máy đồng nghiệp. Buffer (hoặc file trong thư mục `test-data/` của repo, dùng đường dẫn tương đối project) giúp test **di động** (portable) và dữ liệu luôn duy nhất.

---

### 3.4 Best Practices

**Lỗi người mới / Beginner mistakes**

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| `setInputFiles` lên nút "Browse" (`<button>`) | Lên `<input type=file>`; nếu không có → `filechooser` |
| `await page.waitForEvent('filechooser')` **trước** click (await ngay) → treo đến timeout | Tạo promise, click, rồi mới `await` promise |
| Truyền mảng nhiều file cho input không `multiple` | Thêm 1 file, hoặc kiểm tra `chooser.isMultiple()` |
| Đường dẫn tuyệt đối `C:\Users\...` | Đường dẫn tương đối project (`path.resolve('test-data/a.csv')`) hoặc buffer |
| Dùng `__dirname` trong project ESM (`"type": "module"`) → lỗi | Dùng `path.resolve(...)` từ cwd hoặc `import.meta.dirname` (Node ≥ 20.11) |

**Senior để ý gì / What seniors watch for**
- Kiểm tra **phía server** đã nhận file: thông báo thành công, bản ghi mới, hoặc bắt response upload: `page.waitForResponse(r => r.url().includes('/import') && r.ok())`.
- Test biên (edge cases): file rỗng, sai định dạng (`.exe`), quá dung lượng, tên có dấu tiếng Việt / khoảng trắng.
- File lớn: buffer `> 50MB` có giới hạn khi truyền qua giao thức; dùng đường dẫn file thật.
- Dữ liệu upload tạo record thật → **dọn dẹp** sau test.

---

## 4. Download File và kiểm tra file tải về / Downloading files and verifying them

### 4.1 Kiến thức nền tảng / Foundations

Khi người dùng bấm "Export CSV", trình duyệt tải file vào thư mục Downloads. Trong test, Playwright **bắt** việc tải này thành đối tượng **`Download`** và lưu file vào một thư mục tạm; ta có thể đọc tên gợi ý, lưu bản sao, đọc nội dung để kiểm tra.
*Playwright captures each download as a `Download` object backed by a temporary file.*

Ví von: em đặt hàng online — **trước khi** bấm "Đặt hàng", em phải dặn bảo vệ "có bưu phẩm thì giữ giúp" (đăng ký `waitForEvent('download')`). Nếu dặn **sau**, bưu phẩm có thể đã tới và bị bỏ lỡ.
*Register the wait BEFORE the click, or you may miss the event.*

**Vì sao cần kiểm tra file? / Why verify?** Nút "Export" có thể tải được file nhưng file **rỗng**, sai cột, sai encoding, sai tên. Chỉ kiểm tra "đã click" là chưa đủ.

| Khái niệm | Ý nghĩa |
|---|---|
| `page.waitForEvent('download')` | Promise trả về `Download` khi tải bắt đầu |
| `download.suggestedFilename()` | Tên file server/trình duyệt đề xuất (`Content-Disposition` hoặc thuộc tính `download`) |
| `download.path()` | Đường dẫn file tạm (chờ tải xong). Bị xoá khi context đóng |
| `download.saveAs(path)` | Sao chép file đến nơi ta muốn (chờ tải xong) |
| `download.failure()` | `null` nếu thành công, chuỗi lỗi nếu thất bại |
| `download.createReadStream()` | Đọc dạng stream (file lớn) |
| `testInfo.outputPath(name)` | Đường dẫn trong thư mục kết quả riêng của test |

**Phân biệt / Distinguish:** `download` (file tải về, `Content-Disposition: attachment`) khác **mở PDF/ảnh trong tab mới** (`popup` event) — với cái sau em dùng `context.waitForEvent('page')`, không phải `download`.

---

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
const downloadPromise = page.waitForEvent('download'); // 1. đăng ký trước
await page.getByRole('button', { name: 'Export' }).click(); // 2. kích hoạt
const download = await downloadPromise;                 // 3. nhận Download
await download.saveAs(testInfo.outputPath(download.suggestedFilename())); // 4. lưu
```

Cách viết tương đương với `Promise.all` (thấy nhiều trong code cũ) / *Equivalent `Promise.all` form*:

```ts
const [download] = await Promise.all([
  page.waitForEvent('download'),
  page.getByRole('button', { name: 'Export' }).click(),
]);
```

#### Ví dụ 1 (đơn giản) — tải file và đọc tên

```ts
import { test, expect } from '@playwright/test';

test('download cơ bản / basic download', async ({ page }) => {
  await page.setContent(`
    <button id="dl">Download report</button>
    <script>
      dl.onclick = () => {
        const blob = new Blob(['id,name\\n1,An\\n2,Binh\\n'], { type: 'text/csv' });
        const a = document.createElement('a');
        a.href = URL.createObjectURL(blob);
        a.download = 'report.csv';
        a.click();
      };
    </script>`);                                                              // 1

  const downloadPromise = page.waitForEvent('download');                      // 2
  await page.getByRole('button', { name: 'Download report' }).click();        // 3
  const download = await downloadPromise;                                     // 4

  expect(download.suggestedFilename()).toBe('report.csv');                    // 5
  expect(await download.failure()).toBeNull();                                // 6
});
```

1. Trang demo tạo file CSV bằng `Blob` khi click (giống nhiều nút "Export" thật làm phía client). Trong template string của TS phải viết `\\n` để HTML nhận `\n`.
2. Đăng ký chờ **trước**.
3. Click.
4. Lấy `Download`.
5. Tên gợi ý lấy từ thuộc tính `download`.
6. `failure()` trả `null` → tải thành công.

**Kết quả mong đợi:** pass; tên file `report.csv`.

#### Ví dụ 2 (trung bình) — lưu vào `testInfo.outputPath` và đọc nội dung

```ts
import { test, expect } from '@playwright/test';
import fs from 'node:fs/promises';

test('lưu và đọc file / save & read', async ({ page }, testInfo) => {
  await page.setContent(`
    <a id="dl" href="#">Export CSV</a>
    <script>
      dl.onclick = (e) => {
        e.preventDefault();
        const blob = new Blob(['id,name\\n1,An\\n2,Binh\\n'], { type: 'text/csv' });
        const a = document.createElement('a');
        a.href = URL.createObjectURL(blob); a.download = 'customers.csv'; a.click();
      };
    </script>`);

  const downloadPromise = page.waitForEvent('download');
  await page.getByRole('link', { name: 'Export CSV' }).click();
  const download = await downloadPromise;

  const savePath = testInfo.outputPath(download.suggestedFilename());     // 1
  await download.saveAs(savePath);                                        // 2
  const text = await fs.readFile(savePath, 'utf-8');                      // 3
  const rows = text.trim().split(/\r?\n/).map(l => l.split(','));         // 4

  expect(rows[0]).toEqual(['id', 'name']);                                // 5
  expect(rows).toHaveLength(3);                                           // 6
  expect(rows.map(r => r[1])).toContain('Binh');                          // 7
  await testInfo.attach('downloaded-csv', { path: savePath });           // 8
});
```

1. Đường dẫn trong `test-results/<tên-test>/customers.csv` — mỗi test (và mỗi lần retry) có thư mục riêng, không đè nhau khi chạy song song.
2. `saveAs` chờ tải xong rồi sao chép.
3. Đọc nội dung UTF-8.
4. Tách dòng (chấp nhận cả `\r\n` của Windows) rồi tách cột. *Ví dụ đơn giản; CSV thật có dấu phẩy trong ngoặc kép → dùng thư viện như `csv-parse`.*
5. Kiểm tra header.
6. 1 header + 2 dòng dữ liệu.
7. Có khách hàng "Binh".
8. Đính kèm file vào HTML report — tiện debug khi fail.

**Kết quả mong đợi:**
```
rows = [ ['id','name'], ['1','An'], ['2','Binh'] ]
✓ lưu và đọc file / save & read
```

#### Ví dụ 3 (nâng cao) — đọc qua stream, không cần lưu; kiểm tra file lỗi

```ts
import { test, expect, type Download } from '@playwright/test';

async function readDownload(download: Download): Promise<string> {         // 1
  const stream = await download.createReadStream();
  const chunks: Buffer[] = [];
  for await (const chunk of stream) chunks.push(Buffer.from(chunk));
  return Buffer.concat(chunks).toString('utf-8');
}

test('đọc download bằng stream / read via stream', async ({ page }) => {
  await page.setContent(`
    <button id="b">Export JSON</button>
    <script>
      b.onclick = () => {
        const data = JSON.stringify({ total: 2, items: ['An', 'Binh'] });
        const a = document.createElement('a');
        a.href = URL.createObjectURL(new Blob([data], { type: 'application/json' }));
        a.download = 'export-' + new Date().toISOString().slice(0,10) + '.json';
        a.click();
      };
    </script>`);

  const downloadPromise = page.waitForEvent('download', { timeout: 15_000 }); // 2
  await page.getByRole('button', { name: 'Export JSON' }).click();
  const download = await downloadPromise;

  expect(download.suggestedFilename()).toMatch(/^export-\d{4}-\d{2}-\d{2}\.json$/); // 3
  const json = JSON.parse(await readDownload(download));                     // 4
  expect(json).toEqual({ total: 2, items: ['An', 'Binh'] });                 // 5
});
```

1. Helper đọc toàn bộ stream thành chuỗi — hợp với file vừa/lớn, không cần ghi ra đĩa.
2. Timeout riêng cho download (file lớn có thể lâu hơn mặc định).
3. Tên file có ngày → dùng regex, không so cứng.
4. Parse JSON.
5. So sánh sâu (deep equal) toàn bộ nội dung.

**Kết quả mong đợi:** pass; `json = { total: 2, items: ['An','Binh'] }`.

---

### 4.3 Ứng dụng thực tế trong Playwright / Real-world Playwright usage

Trên trang Import Customers của CRM có **"Download Sample"** tải file CSV mẫu. Ta kiểm tra: tên file đuôi `.csv`, có header, header chứa cột "Company".
*Download the CRM sample CSV and verify its header.*

> ⚠️ Xác nhận tên nút/link ("Download Sample") bằng DevTools. *Confirm the control name.*

```ts
// pages/customer-import.page.ts (bổ sung / extended)
import { type Page, type Download } from '@playwright/test';

export class CustomerImportSamplePage {
  constructor(private readonly page: Page) {}

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients/import');
  }

  async downloadSample(): Promise<Download> {
    const downloadPromise = this.page.waitForEvent('download');
    await this.page.getByRole('button', { name: /Download Sample/i })
      .or(this.page.getByRole('link', { name: /Download Sample/i }))
      .first()
      .click();
    return downloadPromise;
  }
}
```

```ts
// tests/customer-import-sample.spec.ts
import { test, expect } from '@playwright/test';
import fs from 'node:fs/promises';
import { LoginPage } from '../pages/login.page';
import { CustomerImportSamplePage } from '../pages/customer-import.page';

test('file mẫu import có header đúng / sample has correct header', async ({ page }, testInfo) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login(process.env.CRM_USER!, process.env.CRM_PASSWORD!);

  const importPage = new CustomerImportSamplePage(page);
  await importPage.goto();
  const download = await importPage.downloadSample();

  expect(download.suggestedFilename()).toMatch(/\.csv$/i);
  const file = testInfo.outputPath(download.suggestedFilename());
  await download.saveAs(file);

  const content = (await fs.readFile(file, 'utf-8')).replace(/^\uFEFF/, ''); // bỏ BOM nếu có
  const header = content.split(/\r?\n/)[0];
  expect(header).toContain('Company');
  await testInfo.attach('sample.csv', { path: file });
});
```

**❌ Code chưa tốt / Bad**

```ts
await page.getByText('Download Sample').click();
const download = await page.waitForEvent('download');   // đăng ký SAU click → có thể lỡ sự kiện, treo tới timeout
await download.saveAs('C:/Users/me/Downloads/sample.csv'); // đường dẫn cố định, chạy song song đè nhau
expect(fs.existsSync('C:/Users/me/Downloads/sample.csv')).toBe(true); // chỉ kiểm tra tồn tại, không kiểm tra nội dung
```

**✅ Code tốt / Good**

```ts
const download = await importPage.downloadSample();             // promise đăng ký trước click
const file = testInfo.outputPath(download.suggestedFilename()); // thư mục riêng mỗi test
await download.saveAs(file);
expect((await fs.readFile(file, 'utf-8'))).toContain('Company'); // kiểm tra nội dung
```

**Vì sao / Why:** thứ tự Promise đúng tránh race condition; `outputPath` an toàn khi chạy song song/retry và được Playwright dọn khi chạy lại; kiểm tra nội dung mới chứng minh chức năng export đúng.

---

### 4.4 Best Practices

**Lỗi người mới / Beginner mistakes**

| ❌ Sai / Wrong | ✅ Sửa / Fix |
|---|---|
| `await click(); await waitForEvent('download')` | Tạo promise trước, click, rồi await |
| `await page.waitForEvent('download'); await click()` | Await ngay trước click → treo. Tạo promise **không await** |
| Dùng `download.path()` sau khi test kết thúc | File tạm bị xoá khi context đóng → `saveAs` nếu cần giữ |
| Lưu vào thư mục cố định | `testInfo.outputPath(...)` |
| Chỉ kiểm tra file tồn tại | Kiểm tra tên, kích thước > 0, header, số dòng, giá trị cụ thể |
| Mong đợi download khi link mở PDF trong tab mới | Dùng `context.waitForEvent('page')` |
| Đọc CSV/Excel bằng `split(',')` cho dữ liệu phức tạp | `csv-parse`, `exceljs` |

**Senior để ý gì / What seniors watch for**
- `acceptDownloads` mặc định `true` trong Playwright Test; nếu ai đó đặt `false` trong config, sự kiện download vẫn bắn nhưng file bị huỷ — kiểm tra config khi gặp lỗi lạ.
- **Encoding & BOM**: file CSV Excel-friendly thường có BOM `\uFEFF` ở đầu → xoá trước khi so sánh header.
- Dữ liệu export phải **khớp với UI/API**: tạo bản ghi duy nhất (`Date.now()`), export, rồi tìm đúng bản ghi đó trong file; cuối cùng dọn dẹp.
- Download nhiều file: gọi `waitForEvent('download')` cho từng file, hoặc lắng nghe `page.on('download', ...)` gom vào mảng.
- Viết helper `readDownload()` / `saveDownload(download, testInfo)` dùng lại trong fixture.

---

## Tổng kết / Summary

| Chủ đề / Topic | Hàm chính / Key API | Assertion |
|---|---|---|
| Checkbox | `check()`, `uncheck()`, `setChecked(bool)` | `toBeChecked()`, `toBeChecked({ checked: false })` |
| Radio | `check()` (không `uncheck`) | `toBeChecked()` |
| Native select | `selectOption(value \| {label} \| {index} \| [...])` | `toHaveValue()`, `toHaveValues()` |
| Custom dropdown | `click()` → `fill()` → `click()` option | `toContainText()` |
| Upload | `setInputFiles(path \| [] \| {name,mimeType,buffer})`, `filechooser` | UI hiển thị tên file / server phản hồi |
| Download | `waitForEvent('download')`, `suggestedFilename()`, `saveAs()`, `createReadStream()` | Nội dung file |

Nguyên tắc vàng / Golden rules: **đặt trạng thái, đừng đảo trạng thái** (check thay vì click) · **thao tác như người dùng với UI tự dựng** · **đăng ký chờ sự kiện trước hành động** · **kiểm tra nội dung, không chỉ sự tồn tại**.

---

## Bài tập và phỏng vấn / Exercises & interview

- 👉 [Bài tập thực hành / Practice exercises](./bai-tap.md)
- 👉 [Câu hỏi phỏng vấn & tình huống / Interview questions & scenarios](./phong-van.md)
