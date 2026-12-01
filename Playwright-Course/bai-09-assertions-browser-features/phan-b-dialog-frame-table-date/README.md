# Bài 9 (Phần B) — Alert, Tab mới, Popup, iFrame, Shadow DOM, Table, Date Picker, evaluate()
### Lesson 9 (Part B) — Dialogs, New tabs, Popups, iFrames, Shadow DOM, Tables, Date pickers, evaluate()

> Chào em! Ở Phần A em đã biết cách "hỏi" trang web bằng assertion. Phần B này là những "tình huống khó" mà người mới hay bị kẹt nhất: hộp thoại bật lên, tab mới mở ra, trang nằm trong trang, HTML bị "đóng gói", bảng dữ liệu dài, lịch chọn ngày, và chạy JavaScript trực tiếp trong trang. Thầy sẽ đi từng bước, từ con số 0.
>
> *Part B covers the "tricky" browser features that beginners usually get stuck on.*

**Trang thực hành / Practice sites**
- CRM (Perfex CRM): `https://crm.anhtester.com` — đăng nhập bằng `process.env.CRM_USER` / `process.env.CRM_PASSWORD`.
- Book Management: `https://book.anhtester.com`.
- Khi trang không có tính năng (alert gốc, Shadow DOM, lịch tự viết...), thầy dùng `page.setContent(...)` với HTML nhỏ viết sẵn — và sẽ nói rõ điều đó. *When a site lacks a feature, we build a tiny inline page with `page.setContent()`.*

> ⚠️ CRM là demo **dùng chung**. Mọi ví dụ tạo dữ liệu đều dùng tên duy nhất (`Date.now()`) và **dọn dẹp** sau khi chạy. *Shared demo: unique data + cleanup.*

---

## Mục lục / Table of contents

- [0. Chuẩn bị chung / Common setup](#0-chuẩn-bị-chung--common-setup)
- [1. Hộp thoại của trình duyệt — Alert, Confirm, Prompt / Browser dialogs](#1-hộp-thoại-của-trình-duyệt--alert-confirm-prompt--browser-dialogs)
- [2. Tab mới và Popup / New tabs and popups](#2-tab-mới-và-popup--new-tabs-and-popups)
- [3. iFrame — trang nằm trong trang / iFrames — a page inside a page](#3-iframe--trang-nằm-trong-trang--iframes--a-page-inside-a-page)
- [4. Shadow DOM — phần HTML được đóng gói / Encapsulated HTML](#4-shadow-dom--phần-html-được-đóng-gói--encapsulated-html)
- [5. Table — đọc dữ liệu theo dòng, cột và ô / Reading rows, columns, cells](#5-table--đọc-dữ-liệu-theo-dòng-cột-và-ô--reading-rows-columns-cells)
- [6. Tìm dòng theo điều kiện, kiểm tra sắp xếp và bảng dữ liệu động / Filtering rows, sorting, dynamic tables](#6-tìm-dòng-theo-điều-kiện-kiểm-tra-sắp-xếp-và-bảng-dữ-liệu-động--filtering-rows-sorting-dynamic-tables)
- [7. Date Picker — tính ngày và chọn ngày trên lịch / Date math and calendar picking](#7-date-picker--tính-ngày-và-chọn-ngày-trên-lịch--date-math-and-calendar-picking)
- [8. evaluate() — chạy JavaScript trong trang và khi nào nên dùng / Running JS in the page](#8-evaluate--chạy-javascript-trong-trang-và-khi-nào-nên-dùng--running-js-in-the-page)
- [9. Tổng kết / Summary](#9-tổng-kết--summary)
- [Bài tập & Phỏng vấn / Practice & Interview](#bài-tập--phỏng-vấn--practice--interview)

---

## 0. Chuẩn bị chung / Common setup

Mọi đoạn code test trong bài ngầm hiểu có dòng import sau ở đầu file. *All test snippets assume this import.*

```ts
import { test, expect, type Page, type Locator } from '@playwright/test';
```

### 0.1 `LoginPage` — đăng nhập CRM / CRM login Page Object

Hầu hết ví dụ CRM cần đăng nhập, nên thầy viết sẵn một Page Object nhỏ để dùng lại. *Most CRM examples need login, so we reuse a tiny Page Object.*

```ts
// pages/LoginPage.ts
import { expect, type Page } from '@playwright/test';

export class LoginPage {
  constructor(private readonly page: Page) {}

  async login(
    email = process.env.CRM_USER ?? '',        // đọc từ biến môi trường / from env
    password = process.env.CRM_PASSWORD ?? '',
  ) {
    await this.page.goto('https://crm.anhtester.com/admin/authentication');
    await this.page.getByLabel('Email Address').fill(email);
    await this.page.getByLabel('Password').fill(password);
    await this.page.getByRole('button', { name: 'Login' }).click();
    await expect(this.page).toHaveTitle(/Dashboard/); // chờ vào Dashboard / wait for dashboard
  }
}
```

| Dòng / Line | Giải thích / Explanation |
|---|---|
| `constructor(private readonly page: Page)` | Nhận `page` từ test, lưu thành thuộc tính. *Store the page.* |
| `process.env.CRM_USER ?? ''` | Lấy tài khoản từ biến môi trường, **không bao giờ** viết cứng. *Never hardcode credentials.* |
| `getByLabel('Email Address')` | Tìm ô nhập theo nhãn — giống cách người dùng thật nhìn thấy. |
| `toHaveTitle(/Dashboard/)` | Assertion tự chờ đến khi tiêu đề chứa "Dashboard". *Web-first assertion.* |

### 0.2 `openHtml` — trang HTML giả có URL thật / Fake page with a real URL

`page.setContent()` đủ cho đa số ví dụ. Nhưng trang của `setContent` có địa chỉ `about:blank`, nên một số thứ **không chạy được** trên đó: `localStorage` (bị chặn vì không có origin), và các script chuẩn bị trước như `addInitScript` / `page.clock` cần một lần **điều hướng thật** để chắc chắn được áp dụng. Khi đó thầy dùng helper này: chặn một URL giả bằng `page.route` và trả về HTML của mình.
*`setContent` pages live at `about:blank` (no origin, no localStorage) and init scripts are only guaranteed on real navigations, so for those cases we serve inline HTML from a fake URL via `page.route`.*

```ts
// utils/openHtml.ts
import type { Page } from '@playwright/test';

export async function openHtml(page: Page, html: string, url = 'https://playground.local/') {
  await page.route(url, (route) => route.fulfill({ contentType: 'text/html', body: html }));
  await page.goto(url);
}
```

1. `page.route(url, ...)` — mọi request tới `url` bị chặn lại, không đi ra Internet.
2. `route.fulfill(...)` — trả về HTML của mình như một server thật.
3. `page.goto(url)` — điều hướng thật → init script, clock, localStorage hoạt động bình thường.

---

## 1. Hộp thoại của trình duyệt — Alert, Confirm, Prompt / Browser dialogs

### 1.1 Kiến thức nền tảng / Foundations

**Định nghĩa:** *Dialog* (hộp thoại gốc của trình duyệt) là cửa sổ nhỏ do **chính trình duyệt** vẽ ra khi JavaScript gọi `alert()`, `confirm()`, `prompt()` (hoặc sự kiện `beforeunload`). Nó **không phải HTML**, nên em không thể dùng locator để click nút "OK".
*A dialog is a native browser popup created by `alert()`, `confirm()`, `prompt()` or `beforeunload`. It is NOT part of the DOM, so locators cannot reach it.*

🏠 **Ví dụ đời thường:** Em đang nói chuyện với nhân viên ngân hàng (trang web). Bỗng bảo vệ (trình duyệt) chặn lại hỏi: "Anh chắc chắn muốn rút hết tiền không?". Em phải trả lời bảo vệ thì mới nói chuyện tiếp được với nhân viên. Trong Playwright, em phải **dặn trước** robot cách trả lời bảo vệ.

| Loại / Type | JavaScript | Người dùng làm gì / User action | Giá trị trả về cho trang / Return value |
|---|---|---|---|
| Alert | `alert('Saved')` | Chỉ bấm OK | `undefined` |
| Confirm | `confirm('Delete?')` | OK hoặc Cancel | `true` / `false` |
| Prompt | `prompt('Name?', 'Guest')` | Gõ chữ + OK, hoặc Cancel | chuỗi đã gõ / `null` |
| Beforeunload | `onbeforeunload` | Rời trang hay ở lại | — |

**Hành vi mặc định của Playwright / Default behavior:** Nếu **không có** listener `dialog` nào, Playwright **tự động dismiss** (bấm Cancel) mọi hộp thoại. Vì vậy với `confirm()` xoá dữ liệu, trang nhận `false` → **không xoá gì cả** → test có thể "pass" mà chẳng làm gì! *Without a listener, Playwright auto-dismisses dialogs — a delete confirm silently returns `false`.*

⚠️ **Ngược lại:** Nếu em **có** đăng ký listener nhưng **quên** gọi `accept()`/`dismiss()`, trang sẽ **treo** (vì dialog chặn luồng JavaScript) và hành động click sẽ timeout. *If you register a listener, you MUST handle the dialog, otherwise the page hangs.*

**Phân biệt dễ nhầm / Don't confuse:**

| Native dialog | Modal HTML (Bootstrap, SweetAlert...) |
|---|---|
| Trình duyệt vẽ, không có trong DOM | Là `<div>` trong DOM |
| Xử lý bằng `page.on('dialog')` | Xử lý bằng locator: `getByRole('dialog')`, `getByRole('button', { name: 'OK' })` |
| Chặn JavaScript cho đến khi trả lời | Không chặn JavaScript |

> Mẹo nhận biết: mở DevTools, nếu em **không thể** Inspect hộp thoại → đó là native dialog. *If you can't inspect it, it's native.*

### 1.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
page.on('dialog', async (dialog) => { /* xử lý mọi dialog / handle every dialog */ });
page.once('dialog', async (dialog) => { /* chỉ dialog kế tiếp / only the next one */ });
page.off('dialog', handler);                       // gỡ listener / remove listener
const dialog = await page.waitForEvent('dialog');  // chờ 1 dialog dạng Promise
```

Đối tượng `Dialog` có / *The `Dialog` object provides*:

| API | Ý nghĩa / Meaning |
|---|---|
| `dialog.type()` | `'alert' \| 'confirm' \| 'prompt' \| 'beforeunload'` |
| `dialog.message()` | Nội dung chữ trong hộp thoại / text shown |
| `dialog.defaultValue()` | Giá trị mặc định của `prompt` (chuỗi rỗng với loại khác) |
| `dialog.accept(promptText?)` | Bấm OK; với prompt có thể truyền chữ cần gõ |
| `dialog.dismiss()` | Bấm Cancel / đóng |

**Quy tắc vàng / Golden rule:** Đăng ký listener **TRƯỚC** hành động gây ra dialog. *Register the handler BEFORE the action that triggers the dialog.*

> CRM/Book không có trang demo alert riêng, nên ví dụ 1–3 dùng `page.setContent()`. *Examples 1–3 use inline HTML.*

#### Ví dụ 1 (đơn giản) — Alert / Simple alert

```ts
test('accept an alert and read its message', async ({ page }) => {
  await page.setContent(`
    <button onclick="alert('Đã lưu / Saved'); document.querySelector('#s').textContent='done'">Save</button>
    <p id="s">idle</p>`);

  let message = '';
  page.once('dialog', async (dialog) => {
    message = dialog.message();
    await dialog.accept();
  });

  await page.getByRole('button', { name: 'Save' }).click();

  await expect(page.locator('#s')).toHaveText('done');
  expect(message).toBe('Đã lưu / Saved');
});
```

1. `setContent` tạo trang nhỏ có nút gọi `alert()` rồi đổi chữ `#s` thành `done`.
2. `let message` để lưu nội dung dialog ra ngoài listener.
3. `page.once('dialog', ...)` — chỉ xử lý **một** dialog kế tiếp rồi tự gỡ.
4. `dialog.message()` đọc chữ; `dialog.accept()` bấm OK.
5. Click nút **sau khi** đã đăng ký listener.
6. Vì alert chặn JS, dòng `textContent='done'` chỉ chạy sau khi accept → assert `done` chứng minh đã xử lý xong.

**Kết quả / Result:** ✅ pass — `#s` = `done`, `message` = `Đã lưu / Saved`.

#### Ví dụ 2 (trung bình) — Confirm: OK vs Cancel

```ts
test('confirm: dismiss keeps the item, accept deletes it', async ({ page }) => {
  await page.setContent(`
    <ul><li id="item">Customer A</li></ul>
    <button onclick="if (confirm('Delete Customer A?')) document.querySelector('#item')?.remove()">Delete</button>`);

  // Lần 1: Cancel / First time: Cancel
  page.once('dialog', (d) => d.dismiss());
  await page.getByRole('button', { name: 'Delete' }).click();
  await expect(page.getByText('Customer A')).toBeVisible();

  // Lần 2: OK / Second time: OK
  let type = '';
  let text = '';
  page.once('dialog', async (d) => {
    type = d.type();
    text = d.message();
    await d.accept();
  });
  await page.getByRole('button', { name: 'Delete' }).click();
  await expect(page.getByText('Customer A')).toHaveCount(0);
  expect(type).toBe('confirm');
  expect(text).toBe('Delete Customer A?');
});
```

| Dòng | Giải thích |
|---|---|
| `confirm(...)` trả `true` khi OK | Trang chỉ xoá `<li>` khi người dùng đồng ý. |
| `once(... d.dismiss())` | Bấm Cancel → `confirm` trả `false` → không xoá. |
| `toBeVisible()` | Phần tử vẫn còn. |
| `type = d.type()` | Lưu loại dialog ra ngoài, assert sau (lỗi sẽ báo đúng chỗ). |
| `toHaveCount(0)` | Phần tử đã biến mất. |

**Kết quả:** ✅ Lần 1 còn "Customer A", lần 2 mất; `type` = `confirm`.

#### Ví dụ 3 (nâng cao) — Prompt + `waitForEvent` + `defaultValue`

```ts
test('prompt: read default value and type an answer', async ({ page }) => {
  await page.setContent(`
    <button onclick="const n = prompt('Your name?', 'Guest'); document.querySelector('#hi').textContent = n === null ? 'cancelled' : 'Hi ' + n">Ask</button>
    <p id="hi"></p>`);

  const dialogPromise = page.waitForEvent('dialog');                       // 1. bắt đầu chờ
  const clickPromise = page.getByRole('button', { name: 'Ask' }).click();  // 2. click (chưa await)
  const dialog = await dialogPromise;                                      // 3. nhận dialog

  expect(dialog.type()).toBe('prompt');
  expect(dialog.defaultValue()).toBe('Guest');
  await dialog.accept('Anh Tester');                                       // 4. gõ chữ + OK
  await clickPromise;                                                      // 5. click hoàn tất

  await expect(page.locator('#hi')).toHaveText('Hi Anh Tester');
});
```

1. `waitForEvent('dialog')` tạo Promise **trước** khi click.
2. Không `await` click ngay: dialog đang mở chặn trang, nên ta "nhận dialog" trước rồi mới chờ click xong.
3. Nhận dialog, kiểm tra `type` và `defaultValue` = `'Guest'`.
4. `accept('Anh Tester')` — tham số chính là chữ người dùng gõ vào prompt.
5. `await clickPromise` để chắc chắn hành động đã kết thúc.

**Kết quả:** ✅ `#hi` = `Hi Anh Tester`. Nếu dùng `dismiss()` → `cancelled`.

> 💡 `page.once` gọn cho đa số trường hợp; `waitForEvent` hữu ích khi em muốn **assert trên dialog theo luồng tuần tự** rồi mới quyết định accept/dismiss.

### 1.3 Ứng dụng thực tế trong Playwright / Real-world: CRM delete confirm

Trong Perfex CRM, các link **Delete** (class `_delete`) gọi `confirm()` gốc với câu hỏi kiểu *"Are you sure you want to perform this action?"*. Trong danh sách Customers, link Delete nằm trong khối `.row-options` ở cột Company, chỉ hiện khi **hover** vào dòng. *(Hãy Inspect lại DOM trước khi dùng — demo có thể thay đổi.)*

```ts
// pages/CustomersPage.ts
import { expect, type Page, type Locator } from '@playwright/test';

export class CustomersPage {
  readonly table: Locator;
  readonly search: Locator;

  constructor(private readonly page: Page) {
    this.table = page.locator('table#clients');
    this.search = page.locator('input[type="search"][aria-controls="clients"]');
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/clients');
    await expect(this.table.locator('tbody tr').first()).toBeVisible();
  }

  rowByCompany(company: string): Locator {
    return this.table.locator('tbody tr').filter({ hasText: company });
  }

  async createCustomer(company: string, phone?: string) {
    await this.page.goto('https://crm.anhtester.com/admin/clients/client');
    await this.page.locator('#company').fill(company);
    if (phone) await this.page.locator('#phonenumber').fill(phone);
    await this.page.getByRole('button', { name: 'Save', exact: true }).first().click();
    await expect(this.page).toHaveURL(/\/admin\/clients\/client\/\d+/);
  }

  async searchFor(text: string) {
    await this.search.fill(text);
    await expect(this.rowByCompany(text)).toHaveCount(1);
  }

  /** Xoá khách hàng, bấm OK cho confirm / Delete and accept the native confirm */
  async deleteCustomer(company: string): Promise<string> {
    const row = this.rowByCompany(company);
    await row.hover();                                   // hiện row-options
    let confirmText = '';
    this.page.once('dialog', async (dialog) => {
      confirmText = dialog.message();
      await dialog.accept();
    });
    await row.getByRole('link', { name: 'Delete' }).click();
    await expect(row).toHaveCount(0);                    // dòng biến mất / row gone
    return confirmText;
  }
}
```

```ts
// tests/customer-delete.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { CustomersPage } from '../pages/CustomersPage';

test('delete customer via native confirm', async ({ page }) => {
  const company = `PW Dialog ${Date.now()}`;           // dữ liệu duy nhất / unique data
  await new LoginPage(page).login();
  const customers = new CustomersPage(page);

  await customers.createCustomer(company);
  await customers.goto();
  await customers.searchFor(company);

  const message = await customers.deleteCustomer(company);  // cũng chính là bước cleanup
  expect(message).toMatch(/are you sure/i);
});
```

| Điểm chính / Key point | Vì sao / Why |
|---|---|
| `company` có `Date.now()` | Không đụng dữ liệu người khác trên demo dùng chung. |
| `row.hover()` | Link Delete chỉ hiện khi hover. |
| `page.once` ngay trước click | Chỉ áp dụng cho đúng confirm này. |
| `expect(row).toHaveCount(0)` | Chứng minh xoá thật, không phải "pass" do auto-dismiss. |
| Xoá chính là bước dọn dẹp | Test tự dọn dữ liệu nó tạo. |

**❌ Code chưa tốt / Bad**

```ts
await row.getByRole('link', { name: 'Delete' }).click();
page.on('dialog', (d) => d.accept());   // ❌ đăng ký SAU click → dialog đã bị auto-dismiss
await page.waitForTimeout(3000);         // ❌ chờ cứng
expect(await row.count()).toBe(0);       // ❌ không tự retry; và dòng vẫn còn vì confirm đã bị Cancel
```

**✅ Code tốt / Good**

```ts
page.once('dialog', (d) => d.accept());               // ✅ trước click, chỉ 1 lần
await row.getByRole('link', { name: 'Delete' }).click();
await expect(row).toHaveCount(0);                     // ✅ web-first, tự chờ
```

Vì sao: listener phải có trước khi dialog xuất hiện; `once` tránh "rò rỉ" sang các dialog sau; assertion web-first tự chờ bảng reload thay vì đoán 3 giây.

### 1.4 Best Practices

**Lỗi người mới hay gặp / Beginner mistakes**

1. **Dùng locator để bấm OK** — `page.getByRole('button', { name: 'OK' })` ➜ timeout vì dialog không nằm trong DOM. ✅ `dialog.accept()`.
2. **Có listener nhưng không xử lý:**
   ```ts
   page.on('dialog', (d) => console.log(d.message()));                               // ❌ treo trang
   page.on('dialog', async (d) => { console.log(d.message()); await d.dismiss(); }); // ✅
   ```
3. **Dùng `page.on` cho cả file rồi quên** — mọi dialog về sau đều bị accept, kể cả cái em muốn Cancel. ✅ `page.once`, hoặc `page.off('dialog', handler)` sau khi xong.
4. **`expect` bên trong listener** — nếu fail, lỗi có thể không hiện đúng chỗ hoặc dialog không được đóng. ✅ Lưu giá trị ra biến rồi assert bên ngoài, hoặc dùng `waitForEvent`.
5. **Nhầm modal HTML với native dialog** — CRM có nhiều modal Bootstrap; chúng là HTML → dùng locator.

**Senior để ý / What seniors watch for**
- Test phải **chứng minh hậu quả** (dòng biến mất, thông báo xuất hiện), không chỉ "dialog đã hiện".
- Đóng gói xử lý dialog trong Page Object (`deleteCustomer`) để test đọc như kịch bản nghiệp vụ.
- Có thể đặt listener "an toàn" trong fixture để **ghi log** mọi dialog bất ngờ — giúp debug khi có alert lỗi từ server.
- `beforeunload` chỉ được kích hoạt khi `page.close({ runBeforeUnload: true })`.

---

## 2. Tab mới và Popup / New tabs and popups

### 2.1 Kiến thức nền tảng / Foundations

**Định nghĩa:** *Popup* là một trang mới được mở **từ** trang hiện tại (link `target="_blank"`, `window.open()`). Trong Playwright mỗi tab là một đối tượng `Page` riêng, cùng nằm trong một `BrowserContext` (giống một "hồ sơ trình duyệt" có cookie riêng).
*A popup is a new page opened by the current page (`target=_blank`, `window.open`). Every tab is its own `Page` object inside the same `BrowserContext`.*

🏠 **Ví dụ đời thường:** `BrowserContext` là một căn nhà, mỗi `Page` là một phòng. Khi em bấm link mở tab mới, nhà có thêm một phòng — nhưng robot vẫn đứng ở phòng cũ! Em phải **dẫn robot sang phòng mới** bằng cách "bắt" sự kiện mở phòng.

**Vấn đề trong Automation:** Sau khi click link `_blank`, biến `page` **vẫn trỏ vào tab cũ**. Mọi locator tiếp theo tìm trên tab cũ → fail.

| | `page.waitForEvent('popup')` | `context.waitForEvent('page')` |
|---|---|---|
| Bắt cái gì / Catches | Trang mới **do chính page này mở** | **Bất kỳ** trang mới nào trong context |
| Dùng khi / Use when | Click link/nút mở tab mới (phổ biến nhất) | Không rõ trang nào mở ra nó, hoặc theo dõi mọi tab |
| `opener()` | Là page đã mở | Có thể có hoặc `null` |

Phân biệt thêm: **popup tab** ≠ **native dialog** (mục 1) ≠ **modal HTML**.

### 2.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
const popupPromise = page.waitForEvent('popup');          // 1. bắt đầu chờ TRƯỚC
await page.getByRole('link', { name: 'Open' }).click();   // 2. hành động
const popup = await popupPromise;                         // 3. nhận Page mới
await popup.waitForLoadState();                           // 4. (tuỳ chọn) chờ load xong
```

Nếu em click trước rồi mới `waitForEvent`, sự kiện có thể đã xảy ra xong → chờ mãi đến timeout. *Start waiting before the action to avoid a race condition.*

#### Ví dụ 1 (đơn giản) — link `target="_blank"`

```ts
test('switch to a new tab opened by target=_blank', async ({ page }) => {
  await page.setContent(`<a href="https://book.anhtester.com/" target="_blank">Open Book site</a>`);

  const popupPromise = page.waitForEvent('popup');
  await page.getByRole('link', { name: 'Open Book site' }).click();
  const bookTab = await popupPromise;

  await expect(bookTab).toHaveURL('https://book.anhtester.com/');
  expect(page.url()).toBe('about:blank');   // tab cũ vẫn ở nguyên / old tab unchanged
});
```

1. Trang tạm có link mở Book site ở tab mới.
2. Chờ sự kiện `popup` trước khi click.
3. `bookTab` là `Page` mới; mọi thao tác tiếp theo dùng `bookTab`.
4. `toHaveURL` tự chờ URL đúng. Tab cũ vẫn là `about:blank` (trang của `setContent`).

**Kết quả:** ✅ 2 tab, tab mới ở Book site.

#### Ví dụ 2 (trung bình) — `window.open`, làm việc rồi đóng, quay lại tab cũ

```ts
test('work in popup, close it, continue in opener', async ({ page }) => {
  await page.setContent(`
    <button onclick="window.open('https://book.anhtester.com/sign-in', 'login', 'width=500,height=600')">Login popup</button>`);

  const [popup] = await Promise.all([
    page.waitForEvent('popup'),
    page.getByRole('button', { name: 'Login popup' }).click(),
  ]);

  await popup.waitForLoadState('domcontentloaded');
  await expect(popup).toHaveURL(/\/sign-in/);
  expect(await popup.opener()).toBe(page);  // trang đã mở nó chính là page

  await popup.close();
  await expect(page.getByRole('button', { name: 'Login popup' })).toBeVisible();
});
```

| Dòng | Giải thích |
|---|---|
| `Promise.all([...])` | Cách viết khác (vẫn đúng): chạy song song "chờ" và "click"; phần tử đầu là popup. |
| `waitForLoadState('domcontentloaded')` | Chờ HTML parse xong. |
| `popup.opener()` | Trả về `Page` đã mở popup → chính là `page`. |
| `popup.close()` | Đóng tab; `page` vẫn dùng bình thường. |

**Kết quả:** ✅ popup mở `/sign-in`, đóng xong vẫn thao tác trên tab gốc.

#### Ví dụ 3 (nâng cao) — `context.waitForEvent('page')` và nhiều tab

```ts
test('collect several tabs in a context', async ({ page, context }) => {
  await page.setContent(`
    <a href="https://book.anhtester.com/contact" target="_blank">Contact</a>
    <a href="https://book.anhtester.com/swagger" target="_blank">Swagger</a>`);

  const contactPromise = context.waitForEvent('page');
  await page.getByRole('link', { name: 'Contact' }).click();
  const contact = await contactPromise;

  const swaggerPromise = context.waitForEvent('page');
  await page.getByRole('link', { name: 'Swagger' }).click();
  const swagger = await swaggerPromise;

  await expect(contact).toHaveURL(/\/contact/);
  await expect(swagger).toHaveURL(/\/swagger/);
  expect(context.pages()).toHaveLength(3);   // page gốc + 2 tab mới

  await swagger.bringToFront();               // đưa tab Swagger lên trước (khi chạy headed)
  await Promise.all([contact.close(), swagger.close()]);
});
```

1. `context.waitForEvent('page')` bắt mọi page mới trong context.
2. Chờ **từng tab một** — mỗi promise gắn với đúng một click.
3. `context.pages()` liệt kê mọi tab đang mở.
4. `bringToFront()` chỉ ảnh hưởng hiển thị; Playwright điều khiển được mọi tab mà không cần "chuyển tab".

> `waitForEvent` có thể nhận thêm predicate, ví dụ `context.waitForEvent('page', (p) => ...)`. Cẩn thận: lúc sự kiện bắn ra, URL của tab mới **có thể vẫn là `about:blank`**, nên predicate theo URL dễ không bao giờ khớp. *At event time the new page URL may still be `about:blank`.*

**Kết quả:** ✅ 3 tab; mỗi tab có biến riêng.

### 2.3 Ứng dụng thực tế / Real-world

Trong CRM, một số link (xem file đính kèm, website khách hàng, xem PDF hoá đơn/hợp đồng) mở ở tab mới. Mẫu POM tổng quát: **method trả về Page Object của tab mới**.

```ts
// pages/BasePage.ts
import type { Locator, Page } from '@playwright/test';

export abstract class BasePage {
  constructor(protected readonly page: Page) {}

  /** Click và trả về tab mới / Click and return the new tab */
  protected async clickAndGetPopup(trigger: Locator): Promise<Page> {
    const popupPromise = this.page.waitForEvent('popup');
    await trigger.click();
    const popup = await popupPromise;
    await popup.waitForLoadState();
    return popup;
  }
}
```

```ts
// Trang có link mở Book site ở tab mới (giả lập bằng setContent)
import { BasePage } from '../pages/BasePage';

class PartnerLinksPage extends BasePage {
  async openBookSite(): Promise<BookHomePage> {
    const popup = await this.clickAndGetPopup(this.page.getByRole('link', { name: 'Book store' }));
    return new BookHomePage(popup);
  }
}
class BookHomePage {
  constructor(readonly page: Page) {}
}

test('open partner site in a new tab', async ({ page }) => {
  await page.setContent(`<a href="https://book.anhtester.com/" target="_blank">Book store</a>`);
  const book = await new PartnerLinksPage(page).openBookSite();
  await expect(book.page).toHaveURL('https://book.anhtester.com/');
  await book.page.close();
});
```

**❌ Bad**
```ts
await page.getByRole('link', { name: 'Book store' }).click();
await page.waitForTimeout(2000);
const pages = page.context().pages();
const book = pages[pages.length - 1];   // ❌ đoán "tab cuối" — sai khi có nhiều tab / chậm
```

**✅ Good**
```ts
const popupPromise = page.waitForEvent('popup');
await page.getByRole('link', { name: 'Book store' }).click();
const book = await popupPromise;         // ✅ đúng tab do click này mở ra
```

### 2.4 Best Practices

- ❌ `await click(); await page.waitForEvent('popup')` → race, có thể timeout. ✅ Tạo promise **trước**.
- ❌ Tiếp tục dùng `page` sau khi tab mới mở. ✅ Dùng biến `popup`.
- ❌ Quên đóng popup → tốn tài nguyên, dễ nhầm tab. ✅ `await popup.close()` khi xong.
- ❌ Assert `popup.url()` ngay (có thể vẫn `about:blank`). ✅ `await expect(popup).toHaveURL(...)`.
- Senior: nếu chỉ cần kiểm tra **link đúng**, không cần mở tab — assert thuộc tính: `await expect(link).toHaveAttribute('href', /book\.anhtester\.com/)` và `toHaveAttribute('target', '_blank')`. Nhanh và ít flaky hơn. Chỉ mở tab khi cần kiểm tra **hành vi** trong tab đó.

---

## 3. iFrame — trang nằm trong trang / iFrames — a page inside a page

### 3.1 Kiến thức nền tảng / Foundations

**Định nghĩa:** `<iframe>` nhúng **một tài liệu HTML hoàn chỉnh khác** vào trong trang. Nó có DOM riêng, `document` riêng. Locator của trang cha **không nhìn xuyên** vào iframe.
*An iframe embeds a separate HTML document with its own DOM; parent-page locators can't see inside it.*

🏠 **Ví dụ đời thường:** Bức tường treo một cái TV đang chiếu phim. Muốn đọc phụ đề phim thì phải nhìn **vào màn hình TV**; nhìn bức tường chỉ thấy cái khung.

**Gặp ở đâu:** trình soạn thảo rich-text (TinyMCE, CKEditor), cổng thanh toán (Stripe), YouTube nhúng, reCAPTCHA, widget chat. **Perfex CRM dùng TinyMCE** — ví dụ ô nội dung bài viết Knowledge Base, mô tả Task/Ticket: phần em gõ chữ thực chất là `<body id="tinymce">` **bên trong một iframe** (id có đuôi `_ifr`, ví dụ `description_ifr` — hãy Inspect để xác nhận).

| Khái niệm | Là gì | Dùng khi |
|---|---|---|
| `FrameLocator` (`page.frameLocator(sel)` / `locator.contentFrame()`) | "Cánh cửa" lười (lazy) để tìm phần tử bên trong iframe; tự chờ iframe | **Khuyên dùng** cho thao tác UI |
| `Frame` (`page.frame({ name })`, `page.frames()`) | Đối tượng frame thật: có `url()`, `evaluate()`... | Cần thông tin frame, chạy JS trong frame |
| `locator.contentFrame()` | Biến **Locator của thẻ `<iframe>`** thành `FrameLocator` | Khi đã có locator iframe (vd. từ `getByTitle`) |
| `frameLocator.owner()` | Ngược lại: từ `FrameLocator` lấy Locator của thẻ `<iframe>` | Assert iframe hiển thị, thuộc tính... |

### 3.2 Cú pháp và cách sử dụng / Syntax & usage

```ts
page.frameLocator('#my-frame').getByRole('button', { name: 'Pay' });            // cách 1
page.locator('#my-frame').contentFrame().getByRole('button', { name: 'Pay' });  // cách 2
page.frameLocator('#outer').frameLocator('#inner').getByText('Deep');           // iframe lồng nhau
```

#### Ví dụ 1 (đơn giản) — đọc chữ trong iframe (`srcdoc`)

```ts
test('read text inside an iframe', async ({ page }) => {
  await page.setContent(`
    <h1>Parent</h1>
    <iframe id="news" srcdoc="<h2>Inside frame</h2><button>Subscribe</button>"></iframe>`);

  const frame = page.frameLocator('#news');
  await expect(frame.getByRole('heading', { name: 'Inside frame' })).toBeVisible();
  await expect(page.getByRole('heading', { name: 'Inside frame' })).toHaveCount(0); // trang cha KHÔNG thấy
  await frame.getByRole('button', { name: 'Subscribe' }).click();
});
```

1. `srcdoc` tạo nội dung iframe ngay tại chỗ (không cần server).
2. `frameLocator('#news')` trỏ vào iframe; sau đó dùng `getByRole` như bình thường.
3. Tìm cùng heading từ `page` → **0** kết quả: chứng minh locator thường không xuyên iframe.

**Kết quả:** ✅ heading visible trong frame, count 0 ở trang cha.

#### Ví dụ 2 (trung bình) — `contentFrame()`, `owner()` và iframe lồng nhau

```ts
test('nested iframes with contentFrame()', async ({ page }) => {
  await page.setContent(`
    <iframe title="Outer" srcdoc="
      <p>Level 1</p>
      <iframe title='Inner' srcdoc='<label>Card <input></label>'></iframe>">
    </iframe>`);

  const outer = page.getByTitle('Outer').contentFrame();
  const inner = outer.getByTitle('Inner').contentFrame();

  await expect(outer.getByText('Level 1')).toBeVisible();
  await inner.getByLabel('Card').fill('4111 1111 1111 1111');
  await expect(inner.getByLabel('Card')).toHaveValue('4111 1111 1111 1111');
  await expect(inner.owner()).toBeVisible();   // chính thẻ <iframe title="Inner">
});
```

| Dòng | Giải thích |
|---|---|
| `getByTitle('Outer').contentFrame()` | Tìm thẻ iframe theo `title` rồi "bước vào". |
| `outer.getByTitle('Inner').contentFrame()` | Bước vào tầng thứ 2. |
| `inner.getByLabel('Card').fill(...)` | Thao tác như trang thường. |
| `inner.owner()` | Quay ra Locator của `<iframe>` để assert. |

**Kết quả:** ✅ Ô "Card" có giá trị đã điền.

#### Ví dụ 3 (nâng cao) — `Frame` object: chạy JS trong frame theo `name`

```ts
test('use Frame API when you need frame-level info', async ({ page }) => {
  await page.setContent(`<iframe name="editor" srcdoc="<body contenteditable>Hello</body>"></iframe>`);

  const frameLocator = page.frameLocator('iframe[name="editor"]');
  await expect(frameLocator.locator('body')).toHaveText('Hello');   // chờ frame sẵn sàng

  const frame = page.frame({ name: 'editor' });
  if (!frame) throw new Error('Frame "editor" not found');
  const words = await frame.evaluate(() => document.body.innerText.trim().split(/\s+/).length);
  expect(words).toBe(1);
  expect(page.frames()).toHaveLength(2);   // main frame + editor
});
```

1. Dùng `frameLocator` trước để **chờ** nội dung (vì `page.frame()` không tự chờ — trả `null` nếu frame chưa có).
2. `page.frame({ name })` lấy `Frame` thật; `frame.evaluate` chạy JS trong document của iframe.
3. `page.frames()` gồm cả main frame.

**Kết quả:** ✅ `words` = 1, 2 frames.

### 3.3 Ứng dụng thực tế — CRM Knowledge Base (TinyMCE)

Trang tạo bài viết: Knowledge Base → **New Article** (`/admin/knowledge_base/article`). Ô nội dung dùng TinyMCE → nằm trong iframe. *(ID `#subject` và iframe cần Inspect lại trên demo; thầy dùng `iframe[id$="_ifr"]` để không phụ thuộc ID chính xác.)*

```ts
// pages/KbArticlePage.ts
import { expect, type Page, type Locator, type FrameLocator } from '@playwright/test';

export class KbArticlePage {
  readonly subject: Locator;
  readonly editorBody: Locator;
  private readonly editorFrame: FrameLocator;

  constructor(private readonly page: Page) {
    this.subject = page.locator('#subject');
    this.editorFrame = page.locator('iframe[id$="_ifr"]').first().contentFrame();
    this.editorBody = this.editorFrame.locator('body#tinymce');
  }

  async gotoNew() {
    await this.page.goto('https://crm.anhtester.com/admin/knowledge_base/article');
    await expect(this.editorBody).toBeVisible();          // TinyMCE đã khởi tạo xong
  }

  async writeContent(text: string) {
    await this.editorBody.fill(text);                     // body contenteditable → fill được
    await expect(this.editorBody).toContainText(text);
  }
}
```

```ts
test('type article content into TinyMCE iframe', async ({ page }) => {
  await new LoginPage(page).login();
  const kb = new KbArticlePage(page);
  await kb.gotoNew();

  await kb.subject.fill(`PW article ${Date.now()}`);
  await kb.writeContent('Nội dung được gõ trong iframe / typed inside iframe');
  // Không bấm Save để không tạo rác trên demo dùng chung.
  // Do not save — avoid polluting the shared demo.
});
```

| Điểm | Giải thích |
|---|---|
| `iframe[id$="_ifr"]` | TinyMCE đặt id iframe = id của textarea + `_ifr`. |
| `body#tinymce` | Vùng soạn thảo thực sự của TinyMCE. |
| `toBeVisible()` trong `gotoNew` | TinyMCE khởi tạo bằng JS sau khi trang load — chờ cho chắc. |
| `fill` trên `contenteditable` | Playwright hỗ trợ `fill` cho phần tử contenteditable. |

**❌ Bad**
```ts
await page.locator('#tinymce').fill('Hello');                      // ❌ không tìm thấy: nằm trong iframe
await page.locator('textarea[name="description"]').fill('Hello');  // ❌ textarea gốc bị TinyMCE ẩn
```
**✅ Good**
```ts
await page.locator('iframe[id$="_ifr"]').first().contentFrame().locator('body#tinymce').fill('Hello');
```

### 3.4 Best Practices

- ❌ `page.frames()[1]` (theo chỉ số) → đổi thứ tự là vỡ. ✅ Chọn theo `title`, `name`, `id`, `src`.
- ❌ `page.frame(...)` ngay sau `goto` → có thể `null`. ✅ `frameLocator` tự chờ.
- ❌ XPath `//iframe//button` → không xuyên sang document khác.
- ✅ Giấu chi tiết "chui vào iframe" trong Page Object; test không nên biết iframe tồn tại.
- Senior: iframe **khác domain** (cross-origin, vd. Stripe) vẫn thao tác được bằng `frameLocator`, nhưng JS chạy ở trang cha (`page.evaluate`) **không** đọc được nội dung của nó (Same-Origin Policy) — dùng API frame của Playwright.

---

## 4. Shadow DOM — phần HTML được đóng gói / Encapsulated HTML

### 4.1 Kiến thức nền tảng / Foundations

**Định nghĩa:** *Shadow DOM* là một cây DOM "con" gắn vào một phần tử (*shadow host*), được **đóng gói**: CSS bên ngoài không ảnh hưởng vào trong, `document.querySelector` bên ngoài **không** thấy phần tử bên trong. Dùng nhiều trong Web Components (Salesforce Lightning, Ionic, các design system).
*Shadow DOM is an encapsulated DOM subtree attached to a host element; outside CSS and `document.querySelector` can't reach inside.*

🏠 **Ví dụ đời thường:** Hộp quà có giấy gói. **Open** shadow root = hộp có nắp mở được (`element.shadowRoot` truy cập được). **Closed** shadow root = hộp niêm phong (`element.shadowRoot === null`).

| | Open shadow root | Closed shadow root | iFrame |
|---|---|---|---|
| Tạo bằng | `attachShadow({ mode: 'open' })` | `attachShadow({ mode: 'closed' })` | `<iframe>` |
| `host.shadowRoot` | trả về root | `null` | — |
| Playwright CSS / getBy* | ✅ **tự xuyên qua** | ❌ không thấy | ❌ cần `frameLocator` |
| XPath | ❌ không xuyên | ❌ | ❌ |
| Document riêng? | Không | Không | Có |

👉 Với **open** shadow DOM, em **không cần làm gì đặc biệt** — `page.getByRole`, `page.locator('css')` tự xuyên qua. Chỉ XPath là không.

> CRM và Book không dùng Shadow DOM → các ví dụ dùng `page.setContent()` / `openHtml()`. *Neither practice site uses Shadow DOM, so we use inline HTML.*

### 4.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — Open shadow root: locator tự xuyên

```ts
const userCardHtml = `
  <user-card></user-card>
  <script>
    const root = document.querySelector('user-card').attachShadow({ mode: 'open' });
    root.innerHTML = '<h3>Nguyen Van A</h3><button>Follow</button>';
  </script>`;

test('open shadow DOM is pierced automatically', async ({ page }) => {
  await page.setContent(userCardHtml);
  await expect(page.getByRole('heading', { name: 'Nguyen Van A' })).toBeVisible();
  await page.locator('user-card button').click();                          // CSS xuyên shadow
  await expect(page.locator('xpath=//user-card//button')).toHaveCount(0);  // XPath KHÔNG xuyên
});
```

1. Script tạo shadow root **open** trên `<user-card>` và chèn heading + nút.
2. `getByRole` thấy heading ngay — không cần cú pháp đặc biệt.
3. `user-card button` — CSS của Playwright xuyên qua ranh giới shadow.
4. XPath trả 0 kết quả → minh hoạ giới hạn.

**Kết quả:** ✅ pass cả ba.

#### Ví dụ 2 (trung bình) — Closed shadow root: Playwright không thấy

```ts
test('closed shadow DOM is not reachable', async ({ page }) => {
  await page.setContent(`
    <secret-box></secret-box>
    <script>
      const root = document.querySelector('secret-box').attachShadow({ mode: 'closed' });
      root.innerHTML = '<button>Hidden action</button>';
    </script>`);

  await expect(page.getByRole('button', { name: 'Hidden action' })).toHaveCount(0);
  const rootIsNull = await page.locator('secret-box').evaluate((el) => el.shadowRoot === null);
  expect(rootIsNull).toBe(true);
});
```

| Dòng | Giải thích |
|---|---|
| `mode: 'closed'` | Root niêm phong; chỉ đoạn code tạo ra nó giữ biến `root`. |
| `toHaveCount(0)` | Playwright không thấy nút (dù trên màn hình vẫn hiện!). |
| `el.shadowRoot === null` | Ngay cả JS trong trang cũng không mở được từ bên ngoài. |

**Kết quả:** ✅ count 0, `rootIsNull` = `true`.

#### Ví dụ 3 (nâng cao) — Môi trường test: ép closed → open bằng `addInitScript`

> ⚠️ Chỉ dùng trong test, khi không còn lựa chọn khác (nên đề nghị dev dùng `open` hoặc thêm hook cho test). *Test-only workaround.*

```ts
test('force closed shadow roots to open (test-only)', async ({ page }) => {
  await page.addInitScript(() => {
    const original = Element.prototype.attachShadow;
    Element.prototype.attachShadow = function (init: ShadowRootInit) {
      return original.call(this, { ...init, mode: 'open' });   // luôn open / always open
    };
  });

  await openHtml(page, `
    <secret-box></secret-box>
    <script>
      const root = document.querySelector('secret-box').attachShadow({ mode: 'closed' });
      root.innerHTML = '<button>Hidden action</button>';
      root.querySelector('button').onclick = (e) => { e.target.textContent = 'Clicked'; };
    </script>`);

  await page.getByRole('button', { name: 'Hidden action' }).click();
  await expect(page.getByRole('button', { name: 'Clicked' })).toBeVisible();
});
```

1. `addInitScript` chạy **trước** mọi script của trang ở mỗi lần điều hướng.
2. Ghi đè `attachShadow` để luôn tạo root `open`.
3. `openHtml` (mục 0.2) điều hướng thật tới URL giả → init script chắc chắn được áp dụng.
4. Trang tưởng mình tạo `closed`, nhưng thực ra là `open` → Playwright xuyên được.

**Kết quả:** ✅ nút được click, chữ đổi thành "Clicked".

### 4.3 Ứng dụng thực tế / Real-world (POM)

```ts
// Component Object cho một web component dùng lại nhiều nơi
import type { Locator } from '@playwright/test';

export class UserCard {
  constructor(private readonly host: Locator) {}            // host = <user-card>
  name()   { return this.host.getByRole('heading'); }       // tự xuyên open shadow
  follow() { return this.host.getByRole('button', { name: 'Follow' }).click(); }
}

// trong test
const card = new UserCard(page.locator('user-card').filter({ hasText: 'Nguyen Van A' }));
await expect(card.name()).toHaveText('Nguyen Van A');
await card.follow();
```

**❌ Bad** — tự "mở hộp" bằng JS:
```ts
const text = await page.evaluate(() =>
  document.querySelector('user-card')!.shadowRoot!.querySelector('h3')!.textContent); // ❌ dài, không tự chờ
expect(text).toBe('Nguyen Van A');
```
**✅ Good**
```ts
await expect(page.locator('user-card').getByRole('heading')).toHaveText('Nguyen Van A'); // ✅
```

### 4.4 Best Practices

- ❌ XPath cho web component → luôn 0 kết quả. ✅ CSS / getBy*.
- ❌ Cú pháp `>>>` hay `/deep/` (thói quen từ công cụ cũ) → không cần trong Playwright.
- ✅ Xác định open/closed bằng DevTools: Elements hiện `#shadow-root (open)` hoặc `(closed)`.
- Senior: với closed root, ưu tiên **thoả thuận với dev** (open trong build test, `data-testid` trên host) hơn là hack prototype; nếu buộc phải hack, đặt trong fixture và ghi rõ lý do.

---

## 5. Table — đọc dữ liệu theo dòng, cột và ô / Reading rows, columns, cells

### 5.1 Kiến thức nền tảng / Foundations

**Định nghĩa:** Bảng HTML gồm `<table>` → `<thead>` (tiêu đề cột `<th>`) và `<tbody>` (các dòng `<tr>`, mỗi dòng có các ô `<td>`). Đọc bảng = xác định **dòng (row)**, **cột (column)**, **ô (cell)** rồi lấy dữ liệu.
*A table = header cells (`th`) + body rows (`tr`) with data cells (`td`). Reading a table means locating rows, columns and cells.*

🏠 **Ví dụ đời thường:** Bảng điểm lớp học. Muốn biết "điểm Toán của bạn Lan": tìm **dòng** có tên Lan, tìm **cột** "Toán", lấy **ô** giao nhau.

Bảng **Customers** trong CRM (`/admin/clients`, `table#clients`):

| # | Company | Primary Contact | Primary Email | Phone | Active | Groups | Date Created |
|---|---|---|---|---|---|---|---|
| index 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |

| Cách tiếp cận | Ưu | Nhược |
|---|---|---|
| Cứng chỉ số cột (`td.nth(1)`) | Đơn giản | Vỡ khi thêm/ẩn/đổi thứ tự cột |
| Tính chỉ số từ tên header | Bền vững | Thêm 1 bước đọc header |
| `filter({ hasText })` tìm dòng | Dễ đọc, gần người dùng | Có thể khớp nhiều dòng nếu text trùng |

Phân biệt các API đọc chữ / *Text-reading APIs*:

| API | Trả về | Tự chờ? |
|---|---|---|
| `locator.textContent()` | text 1 phần tử (gồm cả text ẩn) | chờ phần tử tồn tại |
| `locator.innerText()` | text **hiển thị** của 1 phần tử | chờ phần tử tồn tại |
| `locator.allTextContents()` / `allInnerTexts()` | mảng text của **tất cả** phần tử khớp | ❌ **không chờ** — có thể trả `[]` |
| `expect(locator).toHaveText([...])` | assertion so sánh cả mảng | ✅ tự retry |

### 5.2 Cú pháp và cách sử dụng / Syntax & usage

> Ví dụ 1–2 dùng bảng nhỏ bằng `setContent` để em thấy rõ kết quả; ví dụ 3 làm trên CRM.

```ts
const tableHtml = `
  <table id="t">
    <thead><tr><th>#</th><th>Company</th><th>Phone</th><th>Active</th></tr></thead>
    <tbody>
      <tr><td>1</td><td>Alpha Co</td><td>0901</td><td>Yes</td></tr>
      <tr><td>2</td><td>Beta Ltd</td><td>0902</td><td>No</td></tr>
      <tr><td>3</td><td>Gamma JSC</td><td>0903</td><td>Yes</td></tr>
    </tbody>
  </table>`;
```

#### Ví dụ 1 (đơn giản) — đếm dòng, đọc 1 ô, đọc cả 1 dòng

```ts
test('rows, a cell and a whole row', async ({ page }) => {
  await page.setContent(tableHtml);
  const rows = page.locator('#t tbody tr');

  await expect(rows).toHaveCount(3);
  await expect(rows.nth(1).locator('td').nth(1)).toHaveText('Beta Ltd'); // dòng 2, cột Company

  const secondRow = await rows.nth(1).locator('td').allInnerTexts();
  expect(secondRow).toEqual(['2', 'Beta Ltd', '0902', 'No']);
});
```

1. `rows` = mọi `<tr>` trong `<tbody>` (bỏ qua header).
2. `toHaveCount(3)` — tự chờ bảng render.
3. `nth(1)` là phần tử **thứ hai** (đếm từ 0).
4. `allInnerTexts()` lấy mảng chữ các ô — gọi **sau** assertion đã chờ nên an toàn.

**Kết quả:** ✅ `['2', 'Beta Ltd', '0902', 'No']`.

#### Ví dụ 2 (trung bình) — đọc cả một cột theo **tên header**

```ts
async function columnIndex(table: Locator, header: string): Promise<number> {
  const headers = (await table.locator('thead th').allInnerTexts()).map((h) => h.trim());
  const index = headers.indexOf(header);
  if (index === -1) throw new Error(`Column "${header}" not found in [${headers.join(', ')}]`);
  return index;
}

test('read a column by header name', async ({ page }) => {
  await page.setContent(tableHtml);
  const table = page.locator('#t');
  await expect(table.locator('thead th')).toHaveCount(4);   // chờ header

  const idx = await columnIndex(table, 'Company');
  const companies = table.locator('tbody tr').locator(`td:nth-child(${idx + 1})`);

  await expect(companies).toHaveText(['Alpha Co', 'Beta Ltd', 'Gamma JSC']);
});
```

| Dòng | Giải thích |
|---|---|
| `allInnerTexts()` trên `thead th` | Mảng tên cột: `['#','Company','Phone','Active']`. |
| `indexOf(header)` | Vị trí cột (0-based). Ném lỗi rõ ràng nếu không có. |
| `td:nth-child(idx + 1)` | CSS `nth-child` đếm từ **1** → cộng 1. |
| `toHaveText([...])` | So sánh **cả mảng** theo thứ tự, tự retry. |

**Kết quả:** ✅ cột Company = 3 tên theo thứ tự.

#### Ví dụ 3 (nâng cao) — chuyển bảng CRM thành mảng object

```ts
async function readTable(table: Locator): Promise<Record<string, string>[]> {
  const headers = (await table.locator('thead th').allInnerTexts()).map((h) => h.trim());
  const rows = await table.locator('tbody tr').all();
  const data: Record<string, string>[] = [];
  for (const row of rows) {
    const cells = (await row.locator('td').allInnerTexts()).map((c) => c.trim());
    data.push(Object.fromEntries(headers.map((h, i) => [h, cells[i] ?? ''])));
  }
  return data;
}

test('CRM customers table as objects', async ({ page }) => {
  await new LoginPage(page).login();
  await page.goto('https://crm.anhtester.com/admin/clients');
  const table = page.locator('table#clients');
  await expect(table.locator('tbody tr').first()).toBeVisible();   // chờ DataTables load

  const customers = await readTable(table);
  console.log(customers[0]);
  expect(Object.keys(customers[0])).toEqual(
    expect.arrayContaining(['Company', 'Primary Email', 'Date Created']),
  );
});
```

1. Lấy danh sách header một lần.
2. `.all()` trả mảng Locator từng dòng — là **ảnh chụp tại thời điểm gọi**, nên phải chờ bảng load trước.
3. Mỗi dòng: lấy mảng text ô, ghép với header bằng `Object.fromEntries`.
4. Dạng object giúp làm việc theo **tên cột** thay vì chỉ số.

**Kết quả (ví dụ, dữ liệu thật thay đổi theo demo):**
```
{ '#': '12', Company: 'ABC Corp', 'Primary Contact': '...', 'Primary Email': '...', Phone: '...',
  Active: '', Groups: '', 'Date Created': '...' }
```
> Cột **Active** là công tắc (toggle checkbox) nên text rỗng — muốn biết bật/tắt phải kiểm tra checkbox trong ô: `await expect(cell.locator('input[type="checkbox"]')).toBeChecked()`. Ô **Company** còn chứa link ẩn "View | Contacts | Delete" (row-options) — khi cần tên chính xác, lấy `cell.getByRole('link').first()`.

### 5.3 Ứng dụng thực tế — component `DataTable` (POM)

```ts
// pages/components/DataTable.ts
import { expect, type Locator } from '@playwright/test';

export class DataTable {
  readonly rows: Locator;
  constructor(readonly root: Locator) {
    this.rows = root.locator('tbody tr');
  }

  async headers(): Promise<string[]> {
    await expect(this.root.locator('thead th').first()).toBeVisible();
    return (await this.root.locator('thead th').allInnerTexts()).map((h) => h.trim());
  }

  async columnIndex(header: string): Promise<number> {
    const headers = await this.headers();
    const i = headers.indexOf(header);
    if (i < 0) throw new Error(`No column "${header}". Have: ${headers.join(' | ')}`);
    return i;
  }

  /** Tất cả ô của một cột / all cells of a column */
  async column(header: string): Promise<Locator> {
    const i = await this.columnIndex(header);
    return this.rows.locator(`td:nth-child(${i + 1})`);
  }

  /** Ô tại (dòng chứa text, cột) / cell at (row containing text, column) */
  async cell(rowText: string, header: string): Promise<Locator> {
    const i = await this.columnIndex(header);
    return this.rows.filter({ hasText: rowText }).locator('td').nth(i);
  }
}
```

```ts
test('phone of a newly created customer is shown in the table', async ({ page }) => {
  const company = `PW Table ${Date.now()}`;
  await new LoginPage(page).login();
  const customers = new CustomersPage(page);

  await customers.createCustomer(company, '0909123456');
  await customers.goto();
  await customers.searchFor(company);

  const table = new DataTable(customers.table);
  await expect(await table.cell(company, 'Phone')).toHaveText('0909123456');

  await customers.deleteCustomer(company);   // cleanup
});
```

**❌ Bad**
```ts
const phone = await page.locator('//table[@id="clients"]/tbody/tr[1]/td[5]').textContent(); // ❌ cứng dòng 1, cột 5
expect(phone).toBe('0909123456');   // ❌ không retry; dòng 1 có thể là khách của người khác
```
**✅ Good**
```ts
await expect(await table.cell(company, 'Phone')).toHaveText('0909123456'); // ✅ theo nghĩa nghiệp vụ
```

### 5.4 Best Practices

- ❌ `allTextContents()` ngay sau `goto` → `[]` vì bảng chưa load. ✅ Chờ trước bằng `expect(rows.first()).toBeVisible()` / `toHaveCount`.
- ❌ Nhầm `nth()` (0-based) với CSS `nth-child()` (1-based).
- ❌ Lấy `tr` của cả bảng → dòng header bị tính là dữ liệu. ✅ `tbody tr`.
- ❌ Quên `trim()` → so sánh fail vì khoảng trắng/xuống dòng.
- Senior: tách **component** `DataTable` dùng lại cho mọi bảng DataTables của Perfex (Invoices, Leads, Tasks...); assert bằng `toHaveText([...])` để có retry; bảng lớn thì đọc bằng **một** `evaluateAll` (mục 8) thay vì hàng trăm lượt `innerText()`.

---

## 6. Tìm dòng theo điều kiện, kiểm tra sắp xếp và bảng dữ liệu động / Filtering rows, sorting, dynamic tables

### 6.1 Kiến thức nền tảng / Foundations

**Bảng dữ liệu động (dynamic table):** dữ liệu không nằm sẵn trong HTML lúc tải trang, mà được **JavaScript tải qua AJAX** rồi vẽ lại mỗi khi em tìm kiếm, sắp xếp, đổi trang. Perfex CRM dùng **DataTables (server-side)**: mỗi lần search/sort/paginate, trình duyệt gửi request (với bảng Customers thường là POST tới `/admin/clients/table`) và thay `<tbody>`.
*A dynamic table is re-rendered by JavaScript from AJAX responses on every search, sort and page change.*

🏠 **Ví dụ đời thường:** Bảng giờ tàu ở ga: em hỏi "chuyến đi Huế", bảng xoá hết rồi hiện kết quả mới. Nếu đọc đúng lúc bảng đang lật chữ, em sẽ đọc nhầm dữ liệu cũ.

**Vấn đề trong Automation:** đọc bảng **giữa lúc** reload → dữ liệu cũ → test flaky. Giải pháp: assertion tự chờ (`toHaveText`, `toHaveCount`) hoặc chờ đúng response mạng.

| Khái niệm | Ý nghĩa |
|---|---|
| `filter({ hasText })` | Giữ các dòng có chứa text (chuỗi = "chứa", không phân biệt hoa thường; RegExp = khớp mẫu) |
| `filter({ has: locator })` | Giữ dòng **chứa phần tử** khớp locator con |
| `filter({ hasNot, hasNotText })` | Ngược lại |
| Sắp xếp (sort) | Bấm header → DataTables đổi class `sorting_asc`/`sorting_desc` và thuộc tính `aria-sort` |
| Phân trang (pagination) | `#clients_paginate`; thông tin `#clients_info` ("Showing 1 to 25 of N entries") |
| Đang xử lý | `#clients_processing` hiện khi đang tải |

> Các id `#clients_info`, `#clients_paginate`, `#clients_processing` theo quy ước mặc định của DataTables (`<tableId>_info`...). Inspect lại trên demo trước khi dùng.
>
> ⚠️ DataTables gắn `aria-label` kiểu *"Company: activate to sort column ascending"* lên `<th>`, nên `getByRole('columnheader', { name: 'Company', exact: true })` **có thể không khớp** trên CRM. Với bảng CRM, thầy chọn header bằng `thead th` + `filter({ hasText })`.

### 6.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — `filter` theo text và theo phần tử con

```ts
test('find rows by condition', async ({ page }) => {
  await page.setContent(tableHtml);           // bảng ở mục 5.2
  const rows = page.locator('#t tbody tr');

  const beta = rows.filter({ hasText: 'Beta Ltd' });
  await expect(beta.locator('td').nth(2)).toHaveText('0902');

  const activeRows = rows.filter({ has: page.locator('td:nth-child(4)', { hasText: /^Yes$/ }) });
  await expect(activeRows).toHaveCount(2);

  const notAlpha = rows.filter({ hasNotText: 'Alpha' });
  await expect(notAlpha).toHaveCount(2);
});
```

1. `hasText: 'Beta Ltd'` → dòng của Beta; lấy ô thứ 3 (Phone).
2. `has:` — dòng **chứa** ô cột 4 có text đúng `Yes` (RegExp `^Yes$` tránh khớp nhầm "Yesterday"). Locator trong `has` được tìm **tương đối** bên trong từng dòng.
3. `hasNotText` loại dòng có "Alpha".

**Kết quả:** ✅ `0902`, 2 dòng active, 2 dòng không phải Alpha.

#### Ví dụ 2 (trung bình) — kiểm tra sắp xếp

```ts
test('verify a column is sorted', async ({ page }) => {
  await page.setContent(`
    <table id="t"><thead><tr><th>Company</th></tr></thead>
    <tbody><tr><td>gamma</td></tr><tr><td>Alpha</td></tr><tr><td>beta</td></tr></tbody></table>
    <script>
      document.querySelector('th').onclick = (e) => {
        const tb = document.querySelector('tbody');
        [...tb.rows].sort((a, b) => a.innerText.localeCompare(b.innerText))
          .forEach((r) => tb.appendChild(r));
        e.target.setAttribute('aria-sort', 'ascending');
      };
    </script>`);

  const header = page.getByRole('columnheader', { name: 'Company' });
  await header.click();
  await expect(header).toHaveAttribute('aria-sort', 'ascending');

  const actual = (await page.locator('#t tbody td').allInnerTexts()).map((t) => t.trim());
  const expected = [...actual].sort((a, b) => a.localeCompare(b, 'en', { sensitivity: 'base' }));
  expect(actual).toEqual(expected);
});
```

| Dòng | Giải thích |
|---|---|
| `getByRole('columnheader')` | `<th>` có role columnheader (bảng tự viết, không có aria-label lạ). |
| `toHaveAttribute('aria-sort', ...)` | Chờ UI xác nhận đã sort xong **trước** khi đọc dữ liệu. |
| `[...actual].sort(...)` | **Sao chép** rồi sort (không làm thay đổi `actual`). |
| `localeCompare(..., { sensitivity: 'base' })` | So sánh không phân biệt hoa/thường. |
| `toEqual` | Mảng thực tế phải bằng mảng đã sort. |

**Kết quả:** ✅ `['Alpha', 'beta', 'gamma']`.

> ⚠️ Sort **số** và **ngày** không so sánh như chuỗi: `'10' < '9'` khi so chuỗi! Chuyển sang `Number(...)` / timestamp rồi so `a - b`.

#### Ví dụ 3 (nâng cao) — bảng động CRM: search + chờ AJAX + phân trang

```ts
test('DataTables search waits for the ajax response', async ({ page }) => {
  await new LoginPage(page).login();
  await page.goto('https://crm.anhtester.com/admin/clients');
  const table = page.locator('table#clients');
  const search = page.locator('input[type="search"][aria-controls="clients"]');
  await expect(table.locator('tbody tr').first()).toBeVisible();

  // 1) Search: chờ đúng response của DataTables
  const keyword = `zzz-not-exist-${Date.now()}`;
  const responsePromise = page.waitForResponse(
    (r) => r.url().includes('/admin/clients/table') && r.status() === 200,
  );
  await search.fill(keyword);
  await responsePromise;
  await expect(table.locator('tbody td.dataTables_empty')).toBeVisible(); // "No entries found"

  // 2) Xoá ô search → dữ liệu quay lại
  await search.clear();
  await expect(table.locator('tbody td.dataTables_empty')).toHaveCount(0);

  // 3) Phân trang: sang trang 2 nếu nút Next còn bật
  const info = page.locator('#clients_info');
  await expect(info).toContainText(/Showing 1 to/);
  const next = page.locator('#clients_paginate .next:not(.disabled)');
  if ((await next.count()) > 0) {
    await next.click();
    await expect(info).not.toContainText(/Showing 1 to/);
  }
});
```

1. `waitForResponse` được tạo **trước** khi gõ (cùng nguyên tắc với popup/dialog).
2. Từ khoá chắc chắn không tồn tại → DataTables hiện ô `td.dataTables_empty`.
3. `clear()` → bảng có dữ liệu lại; assertion phủ định tự chờ.
4. Nút Next của DataTables có class `disabled` khi ở trang cuối → chỉ chọn nút còn bật.
5. `#clients_info` đổi từ "Showing 1 to 25..." sang "Showing 26 to ..." khi sang trang 2.

*(URL `/admin/clients/table` là quy ước của Perfex — xác nhận trong tab Network trước khi dùng.)*

**Kết quả:** ✅ search ra bảng rỗng, xoá search có dữ liệu lại, sang trang 2 (nếu có).

### 6.3 Ứng dụng thực tế — sort "Date Created" mới nhất trước

Thêm vào `CustomersPage`:

```ts
headerCell(header: string): Locator {
  return this.table.locator('thead th').filter({ hasText: new RegExp(`^\\s*${header}\\s*$`) });
}

async sortBy(header: string, direction: 'ascending' | 'descending') {
  const th = this.headerCell(header);
  for (let i = 0; i < 3; i++) {                         // tối đa 3 lần bấm / at most 3 clicks
    if ((await th.getAttribute('aria-sort')) === direction) break;
    await th.click();
    await expect(this.page.locator('#clients_processing')).toBeHidden();
  }
  await expect(th).toHaveAttribute('aria-sort', direction);
}
```

```ts
test('Date Created can be sorted newest first', async ({ page }) => {
  const company = `PW Sort ${Date.now()}`;
  await new LoginPage(page).login();
  const customers = new CustomersPage(page);
  await customers.createCustomer(company);
  await customers.goto();

  await customers.sortBy('Date Created', 'descending');
  const table = new DataTable(customers.table);
  const dates = (await (await table.column('Date Created')).allInnerTexts())
    .map((d) => Date.parse(d.trim().replace(' ', 'T')));
  for (let i = 1; i < dates.length; i++) {
    expect(dates[i - 1]).toBeGreaterThanOrEqual(dates[i]);
  }

  await customers.searchFor(company);
  await customers.deleteCustomer(company);   // cleanup
});
```

> `Date.parse('2026-11-27T10:15:00')` chỉ đúng nếu CRM hiển thị dạng `YYYY-MM-DD HH:mm:ss`. Nếu demo hiển thị `dd-mm-yyyy`, hãy viết hàm parse riêng (xem mục 7). Vì demo dùng chung, đừng assert "dòng đầu tiên là khách của mình" — người khác có thể vừa tạo khách mới hơn; chỉ assert **thứ tự**.

**❌ Bad**
```ts
await page.locator('th:has-text("Company")').click();
await page.waitForTimeout(2000);                                    // ❌ đoán thời gian
const names = await page.locator('#clients tbody td:nth-child(2)').allTextContents();
expect(names).toEqual(names.sort());                                // ❌ sort() sửa chính names → luôn pass!
```
**✅ Good**
```ts
await customers.sortBy('Company', 'ascending');                     // ✅ chờ aria-sort
const names = (await (await table.column('Company')).allInnerTexts()).map((n) => n.split('\n')[0].trim());
expect(names).toEqual([...names].sort((a, b) => a.localeCompare(b, undefined, { sensitivity: 'base' })));
```

> `split('\n')[0]` lấy dòng đầu của ô Company, phòng khi `innerText` có lẫn chữ row-options.

### 6.4 Best Practices

- ❌ `expect(arr).toEqual(arr.sort())` — luôn đúng vì `sort()` sửa mảng gốc. ✅ Sao chép `[...arr]`.
- ❌ `filter({ hasText: 'Alpha' })` khi có cả "Alpha" và "Alpha 2" → strict mode violation khi click. ✅ Dữ liệu tên duy nhất, hoặc RegExp `^...$` trên ô cụ thể.
- ❌ Đọc bảng ngay sau khi gõ search. ✅ Chờ kết quả (`toHaveCount`, `waitForResponse`, `#..._processing` hidden).
- ❌ Assert dữ liệu cụ thể của người khác trên demo dùng chung. ✅ Tự tạo dữ liệu rồi tìm nó.
- Senior: phân biệt **kiểm tra UI sort** (header + thứ tự trang hiện tại) với **kiểm tra logic sort/search** (nên làm ở tầng API, nhanh và chính xác hơn). Với phân trang, dựa vào "of N entries" thay vì đếm tay từng trang.

---

## 7. Date Picker — tính ngày và chọn ngày trên lịch / Date math and calendar picking

### 7.1 Kiến thức nền tảng / Foundations

**Date picker** (bộ chọn ngày) là ô nhập ngày kèm một lịch bật lên. *A date picker is an input with a pop-up calendar.* Có 3 loại chính:

| Loại / Type | Nhận biết | Cách tự động hoá tốt nhất |
|---|---|---|
| `<input type="date">` gốc | Lịch do trình duyệt vẽ | `fill('YYYY-MM-DD')` (bắt buộc định dạng ISO) |
| Input text + plugin JS (Perfex dùng loại này cho các ô ngày như Expense Date, Start/Due Date) | Gõ được chữ, lịch là `<div>` HTML | `fill('...')` theo **định dạng ngày của hệ thống** + `press('Escape')`; hoặc click lịch |
| Lịch tự viết, input `readonly` | Không gõ được | Click trên lịch: điều hướng tháng → click ngày |

**Tính ngày (date math):** test thường cần "hôm nay + 7 ngày", "ngày cuối tháng". `Date` của JavaScript có bẫy:
- Tháng đếm từ **0** (`0` = tháng 1).
- `toISOString()` trả về giờ **UTC** → ở Việt Nam (UTC+7), từ 00:00 đến 06:59 sáng, ngày theo UTC vẫn là **hôm qua**!
- Code test chạy trong **Node** (múi giờ của máy/CI), còn trang chạy trong **trình duyệt** (múi giờ `timezoneId` của Playwright). Hai bên có thể khác nhau.

**Múi giờ / Timezone:** `test.use({ timezoneId: 'Asia/Ho_Chi_Minh' })` để trình duyệt "ở" Việt Nam; trong Node, format bằng `Intl.DateTimeFormat` với `timeZone: 'Asia/Ho_Chi_Minh'`.
*Set the browser timezone with `timezoneId`, and format dates in Node with `Intl` + the same zone so both sides agree.*

🏠 **Ví dụ đời thường:** Em ở Hà Nội gọi cho bạn ở London lúc 6 giờ sáng ngày 27 — bên đó vẫn là 23 giờ ngày 26. Hẹn "ngày mai" mà không nói múi giờ thì hai người hiểu khác nhau.

| `fill` vào ô ngày | Click trên lịch |
|---|---|
| Nhanh, ổn định | Chậm hơn, nhiều bước |
| Không kiểm tra UI lịch | Kiểm tra đúng trải nghiệm người dùng |
| Dùng cho phần lớn test chỉ cần "có ngày" | Dùng cho test **chính cái lịch** (ngày bị khoá, chuyển tháng...) |

### 7.2 Cú pháp và cách sử dụng / Syntax & usage

Hàm tiện ích ngày:

```ts
// utils/date.ts
const TZ = 'Asia/Ho_Chi_Minh';

/** Các phần ngày theo giờ VN / date parts in Vietnam time */
export function vnParts(date = new Date()) {
  const parts = new Intl.DateTimeFormat('en-CA', {
    timeZone: TZ, year: 'numeric', month: '2-digit', day: '2-digit',
  }).formatToParts(date);
  const get = (type: string) => parts.find((p) => p.type === type)!.value;
  return { year: get('year'), month: get('month'), day: get('day') };
}

/** YYYY-MM-DD theo giờ VN / ISO date in Vietnam time */
export function vnIsoDate(date = new Date()): string {
  const { year, month, day } = vnParts(date);
  return `${year}-${month}-${day}`;
}

/** Cộng n ngày / add n days (an toàn qua tháng, năm) */
export function addDays(date: Date, n: number): Date {
  return new Date(date.getTime() + n * 24 * 60 * 60 * 1000);
}
```

| Dòng | Giải thích |
|---|---|
| `Intl.DateTimeFormat('en-CA', { timeZone })` | Định dạng theo giờ VN bất kể máy chạy ở đâu. |
| `formatToParts` | Tách `year`, `month`, `day` (đã có số 0 đứng trước) để ghép tuỳ ý. |
| `addDays` bằng milliseconds | Việt Nam không có giờ mùa hè (DST) nên cộng 24h luôn đúng; với múi giờ có DST, dùng `setDate(getDate() + n)`. |

#### Ví dụ 1 (đơn giản) — `<input type="date">` với `fill`

```ts
test('native date input', async ({ page }) => {
  await page.setContent(`<label>Due date <input type="date"></label>`);
  const due = vnIsoDate(addDays(new Date(), 7));        // ví dụ: '2026-12-04'

  await page.getByLabel('Due date').fill(due);
  await expect(page.getByLabel('Due date')).toHaveValue(due);
});
```
1. Tính "hôm nay + 7" theo giờ VN.
2. `fill` với định dạng **YYYY-MM-DD** — định dạng duy nhất input date chấp nhận, bất kể ngôn ngữ hiển thị.

**Kết quả (nếu hôm nay là 27/11/2026 giờ VN):** ✅ value = `2026-12-04`.

#### Ví dụ 2 (trung bình) — bẫy UTC và cố định thời gian bằng `page.clock`

```ts
test.use({ timezoneId: 'Asia/Ho_Chi_Minh' });

test('browser and Node agree on "today" in Vietnam', async ({ page }) => {
  const fixed = new Date('2026-11-27T01:30:00+07:00');   // 01:30 sáng giờ VN
  await page.clock.setFixedTime(fixed);                   // Date trong trang bị "đóng băng"
  await openHtml(page, `<p id="today"></p>
    <script>document.querySelector('#today').textContent = new Date().toLocaleDateString('en-CA');</script>`);

  console.log(fixed.toISOString().slice(0, 10)); // '2026-11-26'  ❌ UTC: vẫn là hôm qua!
  console.log(vnIsoDate(fixed));                 // '2026-11-27'  ✅
  await expect(page.locator('#today')).toHaveText(vnIsoDate(fixed));
});
```

| Dòng | Giải thích |
|---|---|
| `test.use({ timezoneId })` | Trình duyệt chạy với múi giờ VN. |
| `page.clock.setFixedTime(...)` | Cố định `Date` trong trang → test lặp lại được, không phụ thuộc ngày chạy. |
| `openHtml(...)` | Điều hướng thật (mục 0.2) để clock được áp dụng chắc chắn. |
| `toISOString().slice(0,10)` | Bẫy UTC: 01:30 VN = 18:30 UTC ngày hôm trước. |
| `vnIsoDate(fixed)` | Đúng ngày VN, khớp với trang. |

**Kết quả:** ✅ `#today` = `2026-11-27`; log cho thấy sự khác biệt.

#### Ví dụ 3 (nâng cao) — click lịch tự viết (input readonly), điều hướng tháng

```ts
const calendarHtml = `
  <label>Start date <input id="d" readonly></label>
  <div id="cal" hidden>
    <button id="prev">‹</button><span id="title"></span><button id="next">›</button>
    <div id="days"></div>
  </div>
  <script>
    const d = document.querySelector('#d'), cal = document.querySelector('#cal');
    let view = new Date();
    function render() {
      document.querySelector('#title').textContent =
        view.toLocaleString('en-US', { month: 'long', year: 'numeric' });
      const days = document.querySelector('#days'); days.innerHTML = '';
      const n = new Date(view.getFullYear(), view.getMonth() + 1, 0).getDate();
      for (let i = 1; i <= n; i++) {
        const b = document.createElement('button'); b.textContent = i; b.className = 'day';
        b.onclick = () => {
          d.value = new Date(view.getFullYear(), view.getMonth(), i).toLocaleDateString('en-CA');
          cal.hidden = true;
        };
        days.appendChild(b);
      }
    }
    d.onclick = () => { cal.hidden = false; render(); };
    document.querySelector('#next').onclick = () => { view = new Date(view.getFullYear(), view.getMonth() + 1, 1); render(); };
    document.querySelector('#prev').onclick = () => { view = new Date(view.getFullYear(), view.getMonth() - 1, 1); render(); };
  </script>`;

async function pickFutureDate(page: Page, target: Date) {
  const title = target.toLocaleString('en-US', { month: 'long', year: 'numeric', timeZone: 'Asia/Ho_Chi_Minh' });
  await page.getByLabel('Start date').click();
  for (let i = 0; i < 24 && (await page.locator('#title').innerText()) !== title; i++) {
    await page.getByRole('button', { name: '›' }).click();
  }
  await expect(page.locator('#title')).toHaveText(title);
  const day = String(Number(vnParts(target).day));             // '05' -> '5'
  await page.locator('#days .day').filter({ hasText: new RegExp(`^${day}$`) }).click();
}

test.use({ timezoneId: 'Asia/Ho_Chi_Minh' });

test('pick a date 45 days from a fixed today', async ({ page }) => {
  const today = new Date('2026-11-27T09:00:00+07:00');
  await page.clock.setFixedTime(today);
  await openHtml(page, calendarHtml);

  const target = addDays(today, 45);                           // 2027-01-11
  await pickFutureDate(page, target);
  await expect(page.getByLabel('Start date')).toHaveValue(vnIsoDate(target));
});
```

1. Lịch HTML tự viết; input `readonly` nên **không** `fill` được → phải click.
2. Tiêu đề mong muốn, ví dụ `January 2027`, tính theo giờ VN.
3. Mở lịch, bấm `›` cho đến khi tiêu đề khớp (giới hạn 24 lần để không lặp vô hạn).
4. Click ô ngày có text **đúng** `11` (RegExp `^11$` tránh khớp `1`, `21`...).
5. Assert value = `2027-01-11`.

**Kết quả:** ✅ đi qua 2 tháng (November 2026 → January 2027), chọn ngày 11.

### 7.3 Ứng dụng thực tế — ô ngày trong CRM

Trong Perfex, các ô ngày (ví dụ **Expense Date** ở `/admin/expenses/expense`, **Start Date/Due Date** khi tạo Task) là input text gắn plugin lịch; **định dạng ngày** phụ thuộc cài đặt hệ thống (Setup → Settings → Localization, ví dụ `d-m-Y` hoặc `Y-m-d`). Vì vậy thầy viết helper format theo **định dạng cấu hình**:

```ts
// utils/date.ts (tiếp)
export type CrmDateFormat = 'Y-m-d' | 'd-m-Y' | 'm/d/Y' | 'd/m/Y' | 'd.m.Y';

export function formatCrmDate(date: Date, format: CrmDateFormat = 'Y-m-d'): string {
  const { year, month, day } = vnParts(date);
  return format.replace('Y', year).replace('m', month).replace('d', day);
}

export function detectCrmDateFormat(sample: string): CrmDateFormat {
  if (/^\d{4}-\d{2}-\d{2}/.test(sample)) return 'Y-m-d';
  if (/^\d{2}-\d{2}-\d{4}/.test(sample)) return 'd-m-Y';
  if (/^\d{2}\.\d{2}\.\d{4}/.test(sample)) return 'd.m.Y';
  throw new Error(`Unknown date format: "${sample}" — set it explicitly`);
}
```

```ts
// pages/ExpensePage.ts
import { expect, type Page, type Locator } from '@playwright/test';
import { formatCrmDate, type CrmDateFormat } from '../utils/date';

export class ExpensePage {
  readonly dateInput: Locator;
  constructor(private readonly page: Page) {
    this.dateInput = page.locator('#date');
  }

  async goto() {
    await this.page.goto('https://crm.anhtester.com/admin/expenses/expense');
    await expect(this.dateInput).toBeVisible();
  }

  async setDate(date: Date, format: CrmDateFormat) {
    const value = formatCrmDate(date, format);
    await this.dateInput.fill(value);
    await this.dateInput.press('Escape');                   // đóng lịch bật lên
    await expect(this.dateInput).toHaveValue(value);
  }
}
```

```ts
test.use({ timezoneId: 'Asia/Ho_Chi_Minh' });

test('expense date accepts a computed date', async ({ page }) => {
  await new LoginPage(page).login();
  const expense = new ExpensePage(page);
  await expense.goto();

  // Đọc định dạng thật từ giá trị mặc định (thường là hôm nay) thay vì đoán
  const format = detectCrmDateFormat(await expense.dateInput.inputValue());
  await expense.setDate(addDays(new Date(), -3), format);
  // Không Save để tránh tạo dữ liệu rác / don't save on the shared demo
});
```

> ID `#date` và việc ô có sẵn ngày hôm nay là hành vi thường thấy của Perfex — hãy Inspect lại. 'm/d/Y' và 'd/m/Y' không phân biệt được bằng mẫu (vd. `05/06/2026`) nên `detectCrmDateFormat` không đoán; khi đó hãy cấu hình định dạng qua biến môi trường.

**❌ Bad**
```ts
const d = new Date();
await page.locator('#date').fill(`${d.getDate()}-${d.getMonth()}-${d.getFullYear()}`); // ❌ tháng lệch 1, thiếu số 0, theo TZ máy
await page.locator('.day:has-text("1")').click();                                     // ❌ khớp 1, 10, 11, 21...
```
**✅ Good**
```ts
await expense.setDate(addDays(new Date(), 7), format);   // ✅ helper lo pad, tháng, múi giờ
```

### 7.4 Best Practices

- ❌ `getMonth()` quên +1; ❌ không `padStart(2, '0')`. ✅ Dùng `Intl`/helper.
- ❌ `toISOString()` để lấy "hôm nay" → sai tới 7 tiếng ở VN. ✅ `vnIsoDate()`.
- ❌ Test phụ thuộc ngày chạy (chỉ fail vào cuối tháng, năm nhuận). ✅ `page.clock.setFixedTime` cho trình duyệt; truyền "today" cố định vào hàm tính ngày phía Node.
- ❌ Click ngày bằng `hasText: '1'`. ✅ RegExp `^1$`, `getByText('1', { exact: true })` hoặc thuộc tính `data-date`.
- ❌ Bấm "next" vô hạn. ✅ Giới hạn số lần + assert tiêu đề tháng.
- Senior: đặt `timezoneId` (và `locale`) trong `playwright.config` (`use: { timezoneId: 'Asia/Ho_Chi_Minh' }`) để CI (thường chạy UTC) cho kết quả giống máy dev; chỉ test UI lịch ở **vài** test riêng, còn lại `fill` cho nhanh.

---

## 8. evaluate() — chạy JavaScript trong trang và khi nào nên dùng / Running JS in the page

### 8.1 Kiến thức nền tảng / Foundations

**Định nghĩa:** `evaluate()` gửi một hàm JavaScript từ test (Node) **vào trình duyệt** để chạy, rồi gửi kết quả trở lại. Hàm đó chạy **trong trang**, không phải trong Node — nên nó thấy `window`, `document`, `localStorage`, nhưng **không** thấy biến của test.
*`evaluate()` serializes a function, runs it inside the browser page, and returns a serializable result to Node.*

🏠 **Ví dụ đời thường:** Em (test) viết một mẩu giấy hướng dẫn rồi đưa qua khe cửa cho người bên trong (trình duyệt). Người đó làm theo và ghi kết quả lên giấy trả lại. Người bên trong **không biết** những gì trên bàn của em — trừ khi em ghi luôn lên giấy (tham số `arg`).

| API | Chạy trên | Trả về |
|---|---|---|
| `page.evaluate(fn, arg)` | `window` của trang (main frame) | giá trị serializable |
| `locator.evaluate((el, arg) => ..., arg)` | **một** phần tử (chờ phần tử xuất hiện) | giá trị |
| `locator.evaluateAll((els, arg) => ..., arg)` | **mảng** mọi phần tử khớp (**không chờ**) | giá trị |
| `page.evaluateHandle(fn)` | trả `JSHandle` tham chiếu object trong trang | handle (ít dùng) |
| `page.addInitScript(fn)` | chạy **trước** script của trang mỗi lần điều hướng | — |

**Khi nào NÊN dùng / When to use**
- Đọc thứ Playwright không có API: `localStorage`, `sessionStorage`, `window.scrollY`, biến toàn cục của app (vd. `jQuery`, DataTables API).
- Đọc **hàng loạt** dữ liệu nhanh (bảng 500 dòng) bằng một lần `evaluateAll`.
- Chuẩn bị trạng thái test (đặt localStorage, tắt animation, ép shadow root open như mục 4).

**Khi nào KHÔNG nên / When NOT to use**
- Click/gõ (`el.click()`, `el.value = ...`) — **bỏ qua** kiểm tra actionability (visible, enabled, không bị che) và không bắn đủ sự kiện như người dùng → test pass nhưng người dùng thật không làm được. ✅ `locator.click()/fill()`.
- Assert — `evaluate` không tự retry. ✅ `expect(locator)...` (`toHaveText`, `toHaveCSS`, `toBeChecked`...).

### 8.2 Cú pháp và cách sử dụng / Syntax & usage

#### Ví dụ 1 (đơn giản) — đọc thông tin trang

```ts
test('read values from the page', async ({ page }) => {
  await page.goto('https://book.anhtester.com/');
  const info = await page.evaluate(() => ({
    title: document.title,
    width: window.innerWidth,
    lang: navigator.language,
  }));
  console.log(info);
  expect(info.width).toBeGreaterThan(0);
});
```
1. Hàm mũi tên chạy trong trình duyệt, trả về **object thường** (serializable).
2. Kết quả về Node thành object JS.

**Kết quả (ví dụ):** `{ title: '...', width: 1280, lang: 'en-US' }`.

#### Ví dụ 2 (trung bình) — truyền tham số và `locator.evaluate`

```ts
test('pass arguments and evaluate on an element', async ({ page }) => {
  await page.setContent(`<h1>Books</h1><button style="background-color: rgb(0, 128, 0)">Pay</button>`);

  const suffix = ' | Test';
  // ❌ () => document.title = 'Shop' + suffix   → ReferenceError: suffix is not defined
  const title = await page.evaluate(({ base, s }) => {
    document.title = base + s;
    return document.title;
  }, { base: 'Shop', s: suffix });                               // ✅ truyền qua arg (1 object)
  expect(title).toBe('Shop | Test');

  const bg = await page.getByRole('button', { name: 'Pay' })
    .evaluate((el) => getComputedStyle(el).backgroundColor);
  expect(bg).toBe('rgb(0, 128, 0)');

  // Mục đích là ASSERT CSS? Playwright có sẵn, lại tự retry:
  await expect(page.getByRole('button', { name: 'Pay' })).toHaveCSS('background-color', 'rgb(0, 128, 0)');
});
```

| Dòng | Giải thích |
|---|---|
| `evaluate(({ base, s }) => ..., { base, s })` | Chỉ có **một** `arg` → muốn nhiều giá trị thì gói vào object rồi destructure. |
| `locator.evaluate((el) => ...)` | `el` là phần tử DOM thật; Playwright chờ locator khớp trước. |
| `toHaveCSS` | Cách tốt hơn khi mục đích là **assert**. |

**Kết quả:** ✅ title `Shop | Test`, màu `rgb(0, 128, 0)`.

> ⚠️ Trang `setContent` là `about:blank` — truy cập `localStorage` ở đó sẽ lỗi. Làm việc với storage sau `page.goto` URL thật (ví dụ 3) hoặc `openHtml`.

#### Ví dụ 3 (nâng cao) — `evaluateAll` đọc nhanh cả bảng CRM + localStorage

```ts
test('fast table extraction with evaluateAll', async ({ page }) => {
  await new LoginPage(page).login();
  await page.goto('https://crm.anhtester.com/admin/clients');
  const rows = page.locator('table#clients tbody tr');
  await expect(rows.first()).toBeVisible();                   // evaluateAll KHÔNG chờ → chờ trước

  const data = await rows.evaluateAll((trs) =>
    trs.map((tr) => {
      const cells = Array.from(tr.querySelectorAll('td'));
      const toggle = cells[5]?.querySelector<HTMLInputElement>('input[type="checkbox"]');
      return {
        company: cells[1]?.querySelector('a')?.textContent?.trim() ?? '',
        email: cells[3]?.textContent?.trim() ?? '',
        active: toggle?.checked ?? false,
      };
    }),
  );
  console.table(data.slice(0, 3));
  expect(data.length).toBeGreaterThan(0);

  const keys = await page.evaluate(() => Object.keys(localStorage));
  console.log('localStorage keys:', keys);
});
```

1. Chờ bảng có dữ liệu bằng web-first assertion.
2. `evaluateAll` nhận **mảng phần tử**, chạy `map` ngay trong trình duyệt → 1 lần gọi thay vì hàng trăm lần `innerText()`.
3. Đọc được cả trạng thái `checked` của toggle Active — thứ text không thể hiện.
4. `Object.keys(localStorage)` — dữ liệu không có API Playwright tương ứng.

**Kết quả (ví dụ):** bảng console 3 dòng `{ company, email, active }`.

### 8.3 Ứng dụng thực tế — POM: chỉ đọc, không điều khiển

```ts
// pages/components/DataTable.ts (bổ sung)
async snapshot(): Promise<string[][]> {
  await expect(this.rows.first()).toBeVisible();
  return this.rows.evaluateAll((trs) =>
    trs.map((tr) => Array.from(tr.querySelectorAll('td'), (td) => (td as HTMLElement).innerText.trim())),
  );
}

/** Tổng số bản ghi theo DataTables API của trang / total records from the page's DataTables API */
async totalRecords(): Promise<number> {
  return this.root.evaluate((table) => {
    const $ = (window as any).jQuery;          // Perfex nạp sẵn jQuery + DataTables
    return $(table).DataTable().page.info().recordsDisplay as number;
  });
}
```

**❌ Bad — dùng evaluate để thao tác**
```ts
await page.evaluate(() => { (document.querySelector('#company') as HTMLInputElement).value = 'ACME'; }); // ❌ không bắn input event
await page.evaluate(() => (document.querySelector('button[type=submit]') as HTMLElement).click());       // ❌ nút bị che/disabled vẫn "click được"
```
**✅ Good**
```ts
await page.locator('#company').fill('ACME');                                   // ✅ như người dùng thật
await page.getByRole('button', { name: 'Save', exact: true }).first().click(); // ✅ có actionability check
```

### 8.4 Best Practices

- ❌ Dùng biến của test trong hàm evaluate → `ReferenceError`. ✅ Truyền qua `arg`.
- ❌ Trả về DOM element/hàm (`return document.body`) → không serialize được như em mong. ✅ Trả về chuỗi/số/object/array thường; cần tham chiếu thì dùng `evaluateHandle`.
- ❌ `evaluateAll` ngay sau `goto` → mảng rỗng. ✅ Chờ trước bằng `expect`.
- ❌ Dùng `evaluate` để assert. ✅ `expect(locator).toHaveText/toHaveCSS/toBeChecked...`.
- ❌ `page.$eval` / `page.$$eval` trong code mới — vẫn chạy nhưng không còn được khuyến khích. ✅ `locator.evaluate` / `evaluateAll`.
- Senior: mọi `evaluate` nên có **lý do rõ ràng** (comment ngắn) vì nó né cơ chế chờ của Playwright; giữ chúng trong Page Object/utility, không rải trong test. Dùng `addInitScript` để chuẩn bị trạng thái trước khi trang chạy.

---

## 9. Tổng kết / Summary

| Tình huống / Situation | Công cụ / Tool | Bẫy lớn nhất / Biggest trap |
|---|---|---|
| alert/confirm/prompt | `page.once('dialog')`, `waitForEvent('dialog')` | Đăng ký sau click; có listener mà không accept/dismiss |
| Tab mới, popup | `page.waitForEvent('popup')`, `context.waitForEvent('page')` | Click trước rồi mới chờ; tiếp tục dùng `page` cũ |
| iFrame | `frameLocator`, `locator.contentFrame()` | Dùng `page.locator` trực tiếp |
| Shadow DOM | getBy*/CSS tự xuyên open root | XPath; closed root |
| Table | `tbody tr`, `td.nth()`, header → index | `allTextContents` không chờ; 0-based vs 1-based |
| Lọc / sort / bảng động | `filter({ hasText, has })`, `aria-sort`, `waitForResponse` | `arr.sort()` sửa mảng gốc; đọc giữa lúc reload |
| Date picker | `Intl` + `timezoneId` + `page.clock`; `fill` vs click | `toISOString` là UTC; tháng 0-based |
| evaluate | `page/locator.evaluate`, `evaluateAll` | Dùng để click/assert; biến closure |

---

## Bài tập & Phỏng vấn / Practice & Interview

- 👉 [Bài tập thực hành / Practice exercises](./bai-tap.md)
- 👉 [Câu hỏi phỏng vấn & tình huống / Interview questions & scenarios](./phong-van.md)
