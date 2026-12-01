# Bài 3 — Bài tập thực hành / Practice

[← Quay lại bài học / Back to lesson](./README.md) · [Câu hỏi phỏng vấn / Interview Q&A →](./phong-van.md)

## 5. Thực hành / Practice

> Cách làm / How to work: tự làm trước, **chỉ xem đáp án khi đã thử ít nhất 20 phút**. Bài JS thuần chạy bằng `node`,
> bài Playwright đặt trong file `.spec.ts`. Tài khoản CRM chỉ đọc từ `process.env.CRM_USER` / `process.env.CRM_PASSWORD`.

| # | Cấp độ / Level | Chủ đề / Topic |
|---|---|---|
| 1 | Junior | Khai báo hàm, tham số, return, tham số mặc định |
| 2 | Junior+ | Arrow function, sửa lỗi scope và implicit return |
| 3 | Middle | Bộ hàm chuẩn bị credentials CRM + unit test không cần trình duyệt |
| 4 | Middle+ | Tự viết mini test runner dùng callback (hiểu Playwright từ bên trong) |
| 5 | Senior | Bộ test đăng nhập CRM: credentials theo vai trò, Page Object dạng hàm, data-driven negative test |

---

### Bài 1 — Junior: Hàm tạo dữ liệu test / Test data functions

**Đề bài / Task**

Viết file `bai1.js` với 3 hàm:
1. `uniqueName(prefix = 'pw-course', timestamp = Date.now())` → trả chuỗi `"<prefix>-<timestamp>"`.
2. `isBlank(text)` → trả `true` nếu `text` là `undefined`, `null`, hoặc chuỗi chỉ có khoảng trắng; ngược lại `false`.
3. `describeUser(name, role = 'tester')` → trả chuỗi `"<name> (<role>)"`; nếu `name` trống (dùng `isBlank`) thì trả `"Không rõ tên (<role>)"`.

In ra kết quả của các lời gọi sau:
```js
uniqueName('crm', 1700000000000);
uniqueName(undefined, 42);
isBlank('   ');
isBlank('An');
describeUser('An');
describeUser('', 'admin');
```

**Gợi ý / Hint**
- Tham số mặc định chỉ chạy khi đối số là `undefined`.
- `text.trim()` bỏ khoảng trắng hai đầu; nhớ kiểm tra `null/undefined` trước khi gọi `.trim()` (hoặc dùng `text == null`).
- Dùng `return` sớm cho trường hợp tên trống.

**Tiêu chí đạt / Acceptance criteria**
- [ ] 3 hàm đều dùng `return`, không dùng `console.log` bên trong hàm.
- [ ] Output đúng: `crm-1700000000000`, `pw-course-42`, `true`, `false`, `An (tester)`, `Không rõ tên (admin)`.
- [ ] `isBlank(null)` và `isBlank()` đều trả `true`, không ném lỗi.

---

### Bài 2 — Junior+: Chuyển sang arrow function và sửa lỗi / Convert to arrows and fix bugs

**Đề bài / Task**

Đoạn code sau có **4 lỗi**. Hãy (a) chỉ ra từng lỗi và kết quả sai của nó, (b) viết lại toàn bộ bằng arrow function cho đúng.

```js
const toCredential = (email, password) => { email, password };

const getEmails = (users) => {
  users.map((u) => u.email);
};

function printMenus(menus) {
  for (var i = 0; i < menus.length; i++) {
    setTimeout(function () { console.log(i, menus[i]); }, 0);
  }
}

const countActive = (users) => {
  let count = 0;
  users.forEach((u) => {
    if (u.active) { let count = count + 1; }
  });
  return count;
};

console.log(toCredential('qa@example.com', 'secret1'));
console.log(getEmails([{ email: 'a@example.com' }, { email: 'b@example.com' }]));
printMenus(['Dashboard', 'Customers', 'Leads']);
console.log(countActive([{ active: true }, { active: false }, { active: true }]));
```

**Gợi ý / Hint**
- Arrow trả Object cần bọc `()`.
- Có `{}` thì phải có `return`.
- `var` trong vòng lặp + callback chạy sau.
- Khai báo `let` mới bên trong khối sẽ **che** (shadow) biến bên ngoài.

**Tiêu chí đạt / Acceptance criteria**
- [ ] Giải thích đúng 4 lỗi.
- [ ] Output sau khi sửa: `{ email: 'qa@example.com', password: 'secret1' }`, `[ 'a@example.com', 'b@example.com' ]`, `2`, và 3 dòng `0 Dashboard`, `1 Customers`, `2 Leads`.
- [ ] Không còn `var`, không còn `function` keyword.

---

### Bài 3 — Middle: Bộ hàm credentials CRM + unit test / CRM credential helpers + unit tests

**Đề bài / Task**

Tạo `utils/crm-credentials.ts` gồm:
1. `requireEnv(name, env = process.env)` — trả giá trị đã `trim()`; thiếu/rỗng thì ném lỗi chứa tên biến.
2. `isValidEmail(email)` (arrow) và `isValidPassword(password, minLength = 6)` (arrow).
3. `validateCredentials({ email, password })` — trả **mảng tất cả lỗi** (mảng rỗng nếu hợp lệ).
4. `buildCrmCredentials({ email, password, rememberMe } = {})` — email/password mặc định lấy từ env `CRM_USER`/`CRM_PASSWORD`; `rememberMe` mặc định `false`; dữ liệu sai thì ném lỗi gộp mọi lỗi, **không chứa mật khẩu** trong thông báo.

Viết `tests/crm-credentials.spec.ts` có ít nhất 5 test **không dùng fixture `page`**.

**Gợi ý / Hint**
- Để test `requireEnv` không phụ thuộc `.env` thật, truyền Object `env` giả.
- Mặc định `email = requireEnv('CRM_USER')` chỉ được tính khi không truyền `email` → test truyền đủ email/password thì không cần env.
- Kiểm tra lỗi: `expect(() => fn()).toThrow(/regex/)`.

**Tiêu chí đạt / Acceptance criteria**
- [ ] Mỗi hàm làm đúng một việc, ≤ 15 dòng.
- [ ] Test chạy được kể cả khi máy không có file `.env`.
- [ ] Có test chứng minh thông báo lỗi không chứa mật khẩu.
- [ ] Không có email/mật khẩu thật trong code.

---

### Bài 4 — Middle+: Mini test runner bằng callback / A callback-based mini test runner

**Đề bài / Task**

Không dùng thư viện, viết `mini-runner.mjs` mô phỏng Playwright Test:
- `describe(title, fn)` — gọi `fn` ngay để đăng ký test bên trong; tên test đầy đủ = `"<describe> › <test>"`.
- `beforeEach(fn)` — đăng ký hook chạy trước **mỗi** test.
- `test(title, fn)` — chỉ đăng ký.
- `run()` — chạy lần lượt từng test (hỗ trợ callback `async`), mỗi test nhận **fixtures mới** `{ page: { visited: [] , goto(url) {...} } }` và `testInfo = { title }`. In `✓`/`✘` kèm thời gian (ms), cuối cùng in `X passed, Y failed`.

Dùng runner để chạy kịch bản:
```js
describe('CRM', () => {
  beforeEach(async ({ page }) => { await page.goto('/admin/authentication'); });
  test('mở trang login', async ({ page }) => {
    if (page.visited.at(-1) !== '/admin/authentication') throw new Error('chưa mở trang login');
  });
  test('page là mới cho mỗi test', async ({ page }, testInfo) => {
    if (page.visited.length !== 1) throw new Error(`visited = ${page.visited.length}`);
    console.log('  testInfo.title =', testInfo.title);
  });
  test('test cố tình fail', async () => { throw new Error('Không thấy nút Login'); });
});
await run();
```

**Gợi ý / Hint**
- Lưu một biến `currentDescribe` và mảng `hooks` ở scope module; `describe` gán tạm rồi trả lại giá trị cũ.
- Dùng `for...of` + `await`, **không** `forEach(async ...)`.
- Fixtures phải tạo **bên trong vòng lặp** để mỗi test có Object riêng.
- `performance.now()` để đo thời gian.

**Tiêu chí đạt / Acceptance criteria**
- [ ] Output có đúng 2 `✓`, 1 `✘` (kèm thông báo lỗi), dòng tổng kết `2 passed, 1 failed`.
- [ ] Hook chạy trước mỗi test (chứng minh bằng `visited.length === 1`).
- [ ] Giải thích được: vì sao gọi `test()` không chạy test ngay.

---

### Bài 5 — Senior: Bộ test đăng nhập CRM hoàn chỉnh / Complete CRM login suite

**Đề bài / Task**

Xây dựng (dựa trên Bài 3):
1. `buildCredentialsFor(role = 'admin', overrides = {})` — đọc biến môi trường theo vai trò: `admin` → `CRM_USER`/`CRM_PASSWORD`; vai trò khác (ví dụ `staff`) → `CRM_STAFF_USER`/`CRM_STAFF_PASSWORD`. Vai trò không hỗ trợ → lỗi rõ ràng.
2. Page Object dạng hàm `crmLoginPage(page)` trả `{ open, login, expectLoggedIn, expectStillOnLoginPage }` (locator theo label/role, giữ bằng closure).
3. File test:
   - 1 test đăng nhập thành công (admin) dùng `test.step`, tên step chỉ chứa email đã che.
   - Data-driven negative tests từ một mảng `{ title, overrides }` (mật khẩu sai, email không tồn tại, email trống) — tất cả phải ở lại trang login.
   - Nếu thiếu biến môi trường của role `staff` thì test staff được **skip có lý do**, không fail và không "pass giả".

**Gợi ý / Hint**
- Map vai trò → tiền tố env: `{ admin: 'CRM', staff: 'CRM_STAFF' }`.
- Email trống không qua được `validateCredentials` → negative data cần bỏ qua validate: tạo Object credentials trực tiếp thay vì qua `buildCrmCredentials`.
- `test.skip(condition, reason)` gọi được bên trong thân test.
- Đừng tạo quá nhiều lần đăng nhập sai liên tiếp trên site dùng chung.

**Tiêu chí đạt / Acceptance criteria**
- [ ] Không có `waitForTimeout`, không có `!` non-null trên `process.env`, không log mật khẩu.
- [ ] Negative test sinh từ dữ liệu, tên test rõ ràng, không lặp code.
- [ ] Mỗi hàm một nhiệm vụ; `utils/` không import từ `pages/`.
- [ ] Giải thích được cách nâng cấp lên class (Bài 5), fixture (Bài 10), storage state (Bài 11).

---

## Đáp án / Solutions

### Đáp án Bài 1 / Solution 1

```js
// bai1.js
function uniqueName(prefix = 'pw-course', timestamp = Date.now()) {
  return `${prefix}-${timestamp}`;
}

function isBlank(text) {
  if (text == null) return true;          // == null bắt cả null và undefined
  return String(text).trim() === '';
}

function describeUser(name, role = 'tester') {
  if (isBlank(name)) return `Không rõ tên (${role})`;
  return `${name} (${role})`;
}

console.log(uniqueName('crm', 1700000000000)); // → crm-1700000000000
console.log(uniqueName(undefined, 42));        // → pw-course-42
console.log(isBlank('   '));                   // → true
console.log(isBlank('An'));                    // → false
console.log(describeUser('An'));               // → An (tester)
console.log(describeUser('', 'admin'));        // → Không rõ tên (admin)
console.log(isBlank(null), isBlank());         // → true true
```

**Giải thích / Explanation**
1. `uniqueName(undefined, 42)`: đối số đầu là `undefined` → dùng mặc định `'pw-course'`; `timestamp = 42` vì có truyền.
2. `text == null` là trường hợp hiếm hoi nên dùng `==`: đúng cho cả `null` lẫn `undefined`. Sau đó `String(text).trim()` an toàn.
3. `describeUser` **tái sử dụng** `isBlank` (hàm gọi hàm) và `return` sớm → không cần `else`.
4. Không có `console.log` trong hàm → hàm thuần, dễ test.

---

### Đáp án Bài 2 / Solution 2

**(a) Bốn lỗi / The four bugs**

| # | Lỗi | Kết quả sai |
|---|---|---|
| 1 | `=> { email, password }` — `{}` bị hiểu là thân hàm | `undefined` |
| 2 | `getEmails` có `{}` nhưng không `return` | `undefined` |
| 3 | `var i` + `setTimeout`: callback chạy khi vòng lặp đã xong, `i = 3` | in 3 lần `3 undefined` (nếu chạy riêng — khi chạy cả file, lỗi #4 làm dừng chương trình trước khi các callback kịp chạy) |
| 4 | `let count = count + 1` trong khối `if` tạo **biến mới** che biến ngoài; còn bị lỗi TDZ `Cannot access 'count' before initialization` | ném `ReferenceError` |

**(b) Code đã sửa / Fixed code**

```js
const toCredential = (email, password) => ({ email, password });

const getEmails = (users) => users.map((u) => u.email);

const printMenus = (menus) => {
  menus.forEach((menu, i) => {
    setTimeout(() => console.log(i, menu), 0);
  });
};

const countActive = (users) => users.filter((u) => u.active).length;

console.log(toCredential('qa@example.com', 'secret1')); // → { email: 'qa@example.com', password: 'secret1' }
console.log(getEmails([{ email: 'a@example.com' }, { email: 'b@example.com' }])); // → [ 'a@example.com', 'b@example.com' ]
printMenus(['Dashboard', 'Customers', 'Leads']);
console.log(countActive([{ active: true }, { active: false }, { active: true }])); // → 2
```

Output (dòng của `setTimeout` in **sau cùng** vì là callback bất đồng bộ):
```
{ email: 'qa@example.com', password: 'secret1' }
[ 'a@example.com', 'b@example.com' ]
2
0 Dashboard
1 Customers
2 Leads
```

**Giải thích:** `forEach` truyền `menu` và `i` **riêng cho mỗi lần gọi callback** → closure nhớ đúng giá trị (cách khác: `for (let i = 0; ...)`). `countActive` viết lại bằng `filter(...).length` — ngắn, không cần biến đếm, không còn rủi ro shadowing.

---

### Đáp án Bài 3 / Solution 3

```ts
// utils/crm-credentials.ts
export type CrmCredentials = { email: string; password: string; rememberMe: boolean };

export function requireEnv(name: string, env: NodeJS.ProcessEnv = process.env): string {
  const value = env[name]?.trim();
  if (!value) throw new Error(`Thiếu biến môi trường ${name} / Missing env var ${name}`);
  return value;
}

export const isValidEmail = (email: string) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
export const isValidPassword = (password: string, minLength = 6) => password.length >= minLength;

export function validateCredentials({ email, password }: { email: string; password: string }): string[] {
  const errors: string[] = [];
  if (!isValidEmail(email)) errors.push('email không đúng định dạng');
  if (!isValidPassword(password)) errors.push('password quá ngắn');
  return errors;
}

export function buildCrmCredentials({
  email = requireEnv('CRM_USER'),
  password = requireEnv('CRM_PASSWORD'),
  rememberMe = false,
}: Partial<CrmCredentials> = {}): CrmCredentials {
  const errors = validateCredentials({ email, password });
  if (errors.length > 0) throw new Error(`Credentials không hợp lệ: ${errors.join('; ')}`);
  return { email, password, rememberMe };
}
```

```ts
// tests/crm-credentials.spec.ts
import { test, expect } from '@playwright/test';
import {
  requireEnv, isValidEmail, isValidPassword, validateCredentials, buildCrmCredentials,
} from '../utils/crm-credentials';

test.describe('crm-credentials', () => {
  test('requireEnv trả giá trị đã trim', () => {
    expect(requireEnv('CRM_USER', { CRM_USER: '  qa@example.com ' })).toBe('qa@example.com');
  });

  test('requireEnv ném lỗi khi thiếu hoặc chỉ có khoảng trắng', () => {
    expect(() => requireEnv('CRM_USER', {})).toThrow(/CRM_USER/);
    expect(() => requireEnv('CRM_USER', { CRM_USER: '   ' })).toThrow(/CRM_USER/);
  });

  test('isValidEmail / isValidPassword', () => {
    expect(isValidEmail('qa@example.com')).toBe(true);
    expect(isValidEmail('qa@example')).toBe(false);
    expect(isValidPassword('my-secret-pass')).toBe(true);
    expect(isValidPassword('12345')).toBe(false);
    expect(isValidPassword('1234', 4)).toBe(true);
  });

  test('validateCredentials gom tất cả lỗi', () => {
    expect(validateCredentials({ email: 'x', password: '1' })).toEqual([
      'email không đúng định dạng',
      'password quá ngắn',
    ]);
    expect(validateCredentials({ email: 'qa@example.com', password: 'my-secret-pass' })).toEqual([]);
  });

  test('buildCrmCredentials dùng giá trị truyền vào, không cần env', () => {
    expect(buildCrmCredentials({ email: 'qa@example.com', password: 'abcdef', rememberMe: true })).toEqual({
      email: 'qa@example.com', password: 'abcdef', rememberMe: true,
    });
  });

  test('thông báo lỗi không chứa mật khẩu', () => {
    const secret = 'abc';
    let message = '';
    try {
      buildCrmCredentials({ email: 'qa@example.com', password: secret });
    } catch (err) {
      message = (err as Error).message;
    }
    expect(message).toContain('password quá ngắn');
    expect(message).not.toContain(secret);
  });
});
```

**Giải thích / Explanation**
1. `env` là **tham số mặc định** → code thật dùng `process.env`, test truyền Object giả → test không phụ thuộc máy.
2. `buildCrmCredentials` có `= {}` → gọi `buildCrmCredentials()` vẫn chạy. Mặc định `requireEnv(...)` chỉ chạy khi trường bị thiếu, nên test thứ 5 không cần `.env`.
3. Các test chỉ là hàm thuần nên callback **không async** và không dùng `{ page }` → Playwright không mở trình duyệt, chạy trong vài mili-giây.
4. `try/catch` (học kỹ Bài 6) để lấy message và khẳng định **không** chứa mật khẩu.

---

### Đáp án Bài 4 / Solution 4

```js
// mini-runner.mjs
const tests = [];
const hooks = [];             // mỗi phần tử: { scope, fn }
let currentDescribe = '';

export function describe(title, fn) {
  const previous = currentDescribe;
  currentDescribe = previous ? `${previous} › ${title}` : title;
  fn();                       // gọi NGAY để đăng ký test/hook bên trong
  currentDescribe = previous; // khôi phục scope cũ
}

export function beforeEach(fn) {
  hooks.push({ scope: currentDescribe, fn });
}

export function test(title, fn) {
  const fullTitle = currentDescribe ? `${currentDescribe} › ${title}` : title;
  tests.push({ fullTitle, scope: currentDescribe, fn }); // chỉ đăng ký, chưa chạy
}

const createFixtures = () => {
  const page = {
    visited: [],
    async goto(url) { this.visited.push(url); }, // method thường vì cần this
  };
  return { page };
};

export async function run() {
  let passed = 0;
  let failed = 0;
  for (const t of tests) {
    const fixtures = createFixtures();          // fixtures mới cho mỗi test
    const testInfo = { title: t.fullTitle };
    const start = performance.now();
    try {
      const myHooks = hooks.filter((h) => t.scope.startsWith(h.scope));
      for (const h of myHooks) await h.fn(fixtures, testInfo);
      await t.fn(fixtures, testInfo);           // "call back" thân test
      passed++;
      console.log(`✓ ${t.fullTitle} (${Math.round(performance.now() - start)}ms)`);
    } catch (err) {
      failed++;
      console.log(`✘ ${t.fullTitle} (${Math.round(performance.now() - start)}ms)\n    ${err.message}`);
    }
  }
  console.log(`\n${passed} passed, ${failed} failed`);
}

// ---- Kịch bản / Scenario ----
describe('CRM', () => {
  beforeEach(async ({ page }) => { await page.goto('/admin/authentication'); });
  test('mở trang login', async ({ page }) => {
    if (page.visited.at(-1) !== '/admin/authentication') throw new Error('chưa mở trang login');
  });
  test('page là mới cho mỗi test', async ({ page }, testInfo) => {
    if (page.visited.length !== 1) throw new Error(`visited = ${page.visited.length}`);
    console.log('  testInfo.title =', testInfo.title);
  });
  test('test cố tình fail', async () => { throw new Error('Không thấy nút Login'); });
});

console.log(`Đã đăng ký ${tests.length} test, bắt đầu chạy...`);
await run();
```

Output (thời gian có thể khác):
```
Đã đăng ký 3 test, bắt đầu chạy...
✓ CRM › mở trang login (0ms)
  testInfo.title = CRM › page là mới cho mỗi test
✓ CRM › page là mới cho mỗi test (0ms)
✘ CRM › test cố tình fail (0ms)
    Không thấy nút Login

2 passed, 1 failed
```

**Giải thích / Explanation**
1. `describe` gọi callback **ngay** — giống Playwright khi nạp file. `currentDescribe` là biến module được gán tạm rồi khôi phục → hỗ trợ `describe` lồng nhau.
2. `test` chỉ `push` callback vào mảng → "Đã đăng ký 3 test" in **trước** mọi kết quả. Đây là lý do `test()` không chạy ngay.
3. `createFixtures()` gọi **trong vòng lặp** → mỗi test có `page` riêng (`visited.length === 1`). Nếu tạo một lần bên ngoài, test thứ 2 sẽ thấy `visited.length === 2` → minh hoạ vì sao Playwright cô lập test.
4. `for...of` + `await` đảm bảo hook xong mới chạy test, test này xong mới tới test sau.
5. `goto` là **method thường** vì dùng `this.visited`; nếu viết arrow sẽ hỏng (arrow không có `this` riêng).
6. `try/catch` biến lỗi thành `✘` thay vì làm sập cả runner.

---

### Đáp án Bài 5 / Solution 5

```ts
// utils/crm-credentials.ts  (bổ sung vào file của Bài 3)
const ROLE_ENV_PREFIX = { admin: 'CRM', staff: 'CRM_STAFF' } as const;
export type CrmRole = keyof typeof ROLE_ENV_PREFIX;

export function hasCredentialsFor(role: CrmRole, env: NodeJS.ProcessEnv = process.env): boolean {
  const prefix = ROLE_ENV_PREFIX[role];
  return Boolean(env[`${prefix}_USER`]?.trim() && env[`${prefix}_PASSWORD`]?.trim());
}

export function buildCredentialsFor(role: CrmRole = 'admin', overrides: Partial<CrmCredentials> = {}): CrmCredentials {
  const prefix = ROLE_ENV_PREFIX[role];
  if (!prefix) throw new Error(`Vai trò không được hỗ trợ: ${role}`);
  return buildCrmCredentials({
    email: overrides.email ?? requireEnv(`${prefix}_USER`),
    password: overrides.password ?? requireEnv(`${prefix}_PASSWORD`),
    rememberMe: overrides.rememberMe ?? false,
  });
}

export const maskEmail = (email: string) => email.replace(/^(.).*(@.*)$/, '$1***$2');
```

```ts
// pages/crm-login-page.ts
import { expect, type Page } from '@playwright/test';
import type { CrmCredentials } from '../utils/crm-credentials';

export function crmLoginPage(page: Page) {
  const emailInput = page.getByLabel('Email Address');
  const passwordInput = page.getByLabel('Password', { exact: true });
  const rememberMe = page.getByLabel('Remember me');
  const loginButton = page.getByRole('button', { name: 'Login' });

  return {
    async open() {
      await page.goto('https://crm.anhtester.com/admin/authentication');
      await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
    },
    async login({ email, password, rememberMe: remember }: CrmCredentials) {
      await emailInput.fill(email);
      await passwordInput.fill(password);
      if (remember) await rememberMe.check();
      await loginButton.click();
    },
    async expectLoggedIn() {
      await expect(page).toHaveURL(/\/admin\/?$/);
      await expect(page).toHaveTitle(/Dashboard/);
    },
    async expectStillOnLoginPage() {
      await expect(page).toHaveURL(/\/admin\/authentication/);
      await expect(loginButton).toBeVisible();
    },
  };
}
```

```ts
// tests/crm-login.spec.ts
import { test } from '@playwright/test';
import { crmLoginPage } from '../pages/crm-login-page';
import {
  buildCredentialsFor, hasCredentialsFor, maskEmail, type CrmCredentials,
} from '../utils/crm-credentials';

test.describe('CRM - Đăng nhập / Login', () => {
  test('admin đăng nhập thành công', async ({ page }) => {
    const credentials = buildCredentialsFor('admin', { rememberMe: true });
    const loginPage = crmLoginPage(page);

    await test.step(`đăng nhập với ${maskEmail(credentials.email)}`, async () => {
      await loginPage.open();
      await loginPage.login(credentials);
    });
    await loginPage.expectLoggedIn();
  });

  test('staff đăng nhập thành công', async ({ page }) => {
    test.skip(!hasCredentialsFor('staff'), 'Chưa cấu hình CRM_STAFF_USER/CRM_STAFF_PASSWORD');
    const loginPage = crmLoginPage(page);
    await loginPage.open();
    await loginPage.login(buildCredentialsFor('staff'));
    await loginPage.expectLoggedIn();
  });

  // Negative data: tạo trực tiếp, không qua validate (vì cố tình sai)
  const negativeCases: { title: string; make: () => CrmCredentials }[] = [
    {
      title: 'mật khẩu sai',
      make: () => ({ email: buildCredentialsFor('admin').email, password: `sai-${Date.now()}`, rememberMe: false }),
    },
    {
      title: 'email không tồn tại',
      make: () => ({ email: `khong-ton-tai-${Date.now()}@example.com`, password: 'abc123456', rememberMe: false }),
    },
    {
      title: 'email trống',
      make: () => ({ email: '', password: 'abc123456', rememberMe: false }),
    },
  ];

  for (const { title, make } of negativeCases) {
    test(`không đăng nhập được khi ${title}`, async ({ page }) => {
      const loginPage = crmLoginPage(page);
      await loginPage.open();
      await loginPage.login(make());
      await loginPage.expectStillOnLoginPage();
    });
  }
});
```

**Giải thích / Explanation**
1. **Map vai trò → tiền tố env** (`ROLE_ENV_PREFIX`) thay cho chuỗi `if/else`; thêm vai trò mới chỉ cần thêm một dòng.
2. `hasCredentialsFor` là hàm kiểm tra riêng → `test.skip(điều kiện, lý do)` báo rõ trong report "skipped" thay vì fail hoặc "pass giả".
3. `make: () => ({...})` là **callback tạo dữ liệu**: dữ liệu chỉ được tạo **khi test chạy** (không phải lúc nạp file) → `Date.now()` khác nhau, và nếu thiếu env thì lỗi nằm trong đúng test đó, không làm hỏng việc nạp file. Chú ý `({ ... })` để arrow trả Object.
4. Vòng `for...of` sinh 3 test có tên rõ ràng → data-driven, không lặp code.
5. Page Object dạng hàm giữ locator bằng **closure**; method thường (không arrow) — sẵn sàng chuyển thành `class CrmLoginPage` ở Bài 5.
6. Tên step dùng `maskEmail`; không chỗ nào log password; không `waitForTimeout`; assertion web-first tự chờ.
7. Lưu ý site dùng chung: chỉ 2 lần đăng nhập sai mỗi lượt chạy; nếu xuất hiện captcha/khoá tạm, giảm số case hoặc chạy negative test riêng.
8. **Nâng cấp / Next steps:** class `CrmLoginPage` (Bài 5) → fixture `loginPage` và `credentials` (Bài 10) → đăng nhập một lần lưu `storageState` (Bài 11).

---

[← Quay lại bài học / Back to lesson](./README.md) · [Câu hỏi phỏng vấn / Interview Q&A →](./phong-van.md)
