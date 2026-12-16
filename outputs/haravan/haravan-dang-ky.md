Sản phẩm: Haravan (haravan)
Màn: Đăng ký (gồm 3 bước: Nhập thông tin → Xác thực OTP → Đăng ký xong)

## 1. Nhập thông tin

| Component | Copy | Ký tự | Luật |
|---|---|---|---|
| Tiêu đề màn | Tạo tài khoản Haravan | 21/40 | G-07, G-03 |
| Mô tả | Quản lý đơn hàng từ web, sàn, Facebook và cửa hàng ở một chỗ. | 61/120 | P-05, P-06, glossary |
| Nhãn: họ tên | Họ tên | 6/25 | P-01, G-13 |
| Placeholder: họ tên | Nguyễn Văn An | 13/30 | G-13 |
| Nhãn: số điện thoại | Số điện thoại | 13/25 | P-01, glossary |
| Placeholder: số điện thoại | 0912 345 678 | 12/30 | G-09 |
| Helper: số điện thoại | Dùng để đăng nhập và nhận mã OTP | 32/120 | G-12, glossary |
| Nhãn: mật khẩu | Mật khẩu | 8/25 | P-01 |
| Helper: mật khẩu | Ít nhất 8 ký tự, gồm cả chữ và số | 33/120 | P-01 |
| Checkbox đồng ý | Đồng ý với Điều khoản sử dụng và Chính sách bảo mật của Haravan | 63/120 | G-13, G-06 |
| Nút chính | Tạo tài khoản | 13/20 | G-03 |
| Link phụ | Đã có tài khoản? Đăng nhập | 26/120 | G-13 |
| Lỗi: thiếu họ tên | Nhập họ tên để tạo tài khoản | 28/80 | G-04 |
| Lỗi: sai số điện thoại | Số điện thoại cần đủ 10 số, bắt đầu bằng 0 | 42/80 | G-04, voice (lỗi do người dùng) |
| Lỗi: số đã đăng ký | Số điện thoại này đã có tài khoản. Đăng nhập hoặc dùng số khác. | 63/80 | G-04 |
| Lỗi: mật khẩu yếu | Mật khẩu cần ít nhất 8 ký tự, gồm cả chữ và số | 46/80 | G-04 |
| Lỗi: chưa đồng ý | Đồng ý với điều khoản để tạo tài khoản | 38/80 | G-04 |
| Lỗi hệ thống | Chúng tôi chưa tạo được tài khoản. Thử lại sau ít phút. | 55/80 | G-04, voice (lỗi hệ thống) |

## 2. Xác thực OTP

| Component | Copy | Ký tự | Luật |
|---|---|---|---|
| Tiêu đề màn | Nhập mã OTP | 11/40 | glossary |
| Mô tả | Chúng tôi đã gửi mã 6 số qua SMS đến {0912 345 678}. | 50/120 | G-06 |
| Nhãn | Mã OTP | 6/25 | P-01 |
| Nút chính | Tiếp tục | 8/20 | Ngoại lệ G-03: nút dùng chung cho bước đổi số (feedback.md, 15/12/2026) |
| Link: gửi lại | Gửi lại mã | 10/20 | G-03 |
| Đếm ngược | Gửi lại mã sau {30} giây | 22/120 | G-02 |
| Link: đổi số | Đổi số điện thoại | 17/20 | G-03 |
| Lỗi: sai mã | Mã OTP chưa đúng. Kiểm tra tin nhắn và nhập lại. | 48/80 | G-04 |
| Lỗi: mã hết hạn | Mã OTP đã hết hạn. Chọn Gửi lại mã để nhận mã mới. | 50/80 | G-04 |
| Toast: đã gửi lại | Đã gửi mã mới đến {0912 345 678} | 30/60 | P-04 |

## 3. Đăng ký xong

| Component | Copy | Ký tự | Luật |
|---|---|---|---|
| Tiêu đề màn | Tài khoản đã sẵn sàng | 21/40 | P-04, P-07 |
| Mô tả | Tạo cửa hàng để bắt đầu nhận đơn từ các kênh bán. | 49/120 | P-06, P-02, glossary |
| Nút chính | Tạo cửa hàng | 12/20 | P-07, G-03 |

## Ghi chú

Giả định (cần xác nhận với team sản phẩm):
- Đăng ký bằng số điện thoại + OTP qua SMS (theo mẫu Sapo, KiotViet trong `research.md`). Nếu dùng email thì đổi nhãn, helper và lỗi tương ứng.
- Mã OTP 6 số, gửi lại sau 30 giây, mật khẩu tối thiểu 8 ký tự gồm chữ và số: chưa có thông số thật.
- Không nhắc "dùng thử miễn phí" vì chưa rõ Haravan có gói dùng thử (TODO trong `glossary.md`).
- Checkbox không dùng "Tôi đồng ý" để không trộn ngôi xưng với cặp "bạn / chúng tôi" (G-06).
- `{...}` là biến, số ký tự tính theo giá trị mẫu.

Phương án thay thế:
- Tiêu đề + mô tả: "Đăng ký Haravan" (15) / "Gom đơn từ các kênh bán về một chỗ, khỏi nhập tay." (50). Nói thẳng vấn đề người dùng gặp, gần giọng "thực tế" hơn; bản chính rõ hơn cho người mới.
- Lỗi thiếu họ tên: nếu muốn nói lý do, dùng "Nhập họ tên để chúng tôi biết cách gọi bạn" (41).
