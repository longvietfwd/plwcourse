# Khóa học Playwright Automation Testing — Tiếng Việt / English

Khóa học bám theo giáo trình 13 bài (JavaScript → TypeScript → Playwright → API → CI/CD).
Mỗi bài (hoặc mỗi phần của bài lớn) là một folder gồm 3 file tài liệu (chỉ có code mẫu, không phải project chạy sẵn):

```
README.md      1. Kiến thức nền tảng  2. Cú pháp & cách dùng  3. Ứng dụng thực tế (POM)  4. Best Practices
bai-tap.md     5. Thực hành: 5 bài tập Junior → Senior + đáp án
phong-van.md   6. Kiểm tra kiến thức: câu hỏi phỏng vấn + tình huống thực tế, có lời giải
```

## Website thực hành / Practice websites

| Site | Dùng cho / Used for |
|---|---|
| CRM demo (Perfex CRM): https://crm.anhtester.com/admin/authentication | UI test: login, Customers, form, table, POM, fixture |
| Book Management: https://book.anhtester.com (Swagger: `/swagger`) | API test, network, SPA |

Đây là site demo công khai, dùng chung: tạo dữ liệu có tên riêng (`pw-course-<timestamp>`), dọn sau khi
chạy, không xoá dữ liệu có sẵn, không đổi mật khẩu/cài đặt tài khoản admin.

## Tự thực hành / Try it yourself

Khi muốn chạy thử code mẫu, tạo project riêng: `npm init playwright@latest` (chọn TypeScript), đặt tài khoản
vào file `.env` (`CRM_USER`, `CRM_PASSWORD`) và thêm `.env` vào `.gitignore`.

## Lộ trình / Learning path

| # | Bài / Lesson |
|---|---|
| 1 | [Vòng lặp và Mảng / Loops & Arrays](./bai-01-javascript-loops-arrays/README.md) |
| 2 | [Object và JSON / Objects & JSON](./bai-02-objects-json/README.md) |
| 3 | [Hàm, arrow function, callback / Functions](./bai-03-functions-callbacks/README.md) |
| 4 | [Git và GitHub](./bai-04-git-github/README.md) |
| 5 | [Class, constructor, kế thừa / Classes](./bai-05-classes-pom/README.md) |
| 6 | [async/await, import/export, try...catch](./bai-06-async-modules-errors/README.md) |
| 7 | [TypeScript: type, interface, class](./bai-07-typescript/README.md) |
| 8 | [Playwright Test cơ bản, Hooks, Tags, Form controls](./bai-08-playwright-test-basics/README.md) |
| 9 | [Assertion, Auto-Waiting, Dialog/iFrame/Table/Date](./bai-09-assertions-browser-features/README.md) |
| 10 | [Page Object Model và Fixture](./bai-10-pom-fixtures/README.md) |
| 11 | [Config, .env, Storage State, Data-driven, Parallel](./bai-11-config-data-parallel/README.md) |
| 12 | [API Testing và Network Interception](./bai-12-api-network/README.md) |
| 13 | [Debug, Report, CI/CD, Framework với AI](./bai-13-debug-ci-framework/README.md) |

## Cách học hiệu quả / How to study

1. Đọc phần 1–2, gõ lại ví dụ (đừng copy), đoán kết quả trước khi chạy.
2. Đọc phần 3–4, so sánh code ❌ và ✅.
3. Làm `bai-tap.md` trước khi xem phần đáp án.
4. Tự trả lời `phong-van.md` thành tiếng, rồi đối chiếu lời giải.
5. Test hỏng: đọc lỗi Terminal → mở trace → sửa nguyên nhân. Không thêm `waitForTimeout()` để che lỗi.

## Bảo mật / Security

- Tài khoản chỉ nằm trong `.env` (đã có trong `.gitignore`); chỉ commit `.env.example`.
- `playwright/.auth/`, `test-results/`, `playwright-report/`, `allure-*` có thể chứa cookie/mật khẩu → không commit/không chia sẻ công khai.
