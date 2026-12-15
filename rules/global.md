# Luật chung (áp cho mọi sản phẩm)

Mã `G-xx`. Luật riêng của sản phẩm chỉ đè được khi ghi rõ `Ghi đè G-xx` kèm lý do.

## G-01 Rõ ràng hơn khéo léo
Người dùng phải hiểu ngay lần đọc đầu. Không chơi chữ hay ẩn dụ nếu có thể gây hiểu nhầm.
Nguồn: Apple HIG — Writing (https://developer.apple.com/design/human-interface-guidelines/writing)

## G-02 Cắt chữ thừa
Bỏ những chữ không mang nghĩa.
- Tránh: "Để có thể tiếp tục, bạn cần phải nhập mật khẩu"
- Dùng: "Nhập mật khẩu để tiếp tục"
Nguồn: Material Design — Content design (https://m3.material.io/foundations/content-design/overview)

## G-03 Nút nói đúng việc sẽ xảy ra
Nút là động từ (+ đối tượng): "Lưu thay đổi", "Gửi mã". Tránh "OK", "Đồng ý", "Tiếp" khi có thể nói cụ thể hơn.
Nguồn: Material Design — Content design

## G-04 Thông báo lỗi: chuyện gì xảy ra + cách sửa
Nói vấn đề bằng ngôn ngữ thường, chỉ cách khắc phục, không đổ lỗi cho người dùng, không hiện mã lỗi kỹ thuật thô.
- Tránh: "Lỗi 401. Thông tin không hợp lệ."
- Dùng: "Mật khẩu chưa đúng. Thử lại hoặc đặt lại mật khẩu."
Nguồn: NN/g — Error Message Guidelines (https://www.nngroup.com/articles/error-message-guidelines/)

## G-05 Một khái niệm, một từ
Đã chọn từ nào cho khái niệm nào thì dùng thống nhất khắp sản phẩm, theo `glossary.md`.
Nguồn: Apple HIG — Writing

## G-06 Xưng hô nhất quán
Mỗi sản phẩm có đúng một cặp xưng hô, định nghĩa trong `voice.md`. Không trộn "bạn" với "quý khách".
Nguồn: đặc thù tiếng Việt

## G-07 Viết hoa kiểu câu
Chỉ viết hoa chữ đầu câu và tên riêng: "Tạo tài khoản", không viết "Tạo Tài Khoản".
Nguồn: chính tả tiếng Việt; Material Design — sentence case

## G-08 Dấu câu
Nút, tiêu đề, nhãn: không chấm câu. Câu mô tả hoàn chỉnh: có dấu chấm. Hạn chế dấu chấm than.
Nguồn: Material Design — Content design

## G-09 Số, tiền, ngày
Định dạng nhất quán. Mặc định: `1.000.000 ₫`, ngày `dd/mm/yyyy`, giờ `HH:mm`. `format.md` của sản phẩm có thể định nghĩa lại.
Nguồn: chuẩn định dạng Việt Nam

## G-10 Hành động không hoàn tác được
Nói rõ hậu quả. Nút xác nhận nêu đúng hành động ("Xóa tài khoản"), không dùng "Đồng ý".
Nguồn: NN/g — Confirmation dialogs (https://www.nngroup.com/articles/confirmation-dialog/)

## G-11 Không có giọng AI
Tránh mở đầu sáo rỗng, cảm thán thừa ("Tuyệt vời!", "Hãy cùng khám phá..."), từ phóng đại ("siêu", "cực kỳ", "liền mạch"), emoji trang trí (trừ khi `voice.md` cho phép).
Nguồn: tham khảo humbleteam/ux-writing (https://github.com/humbleteam/ux-writing)

## G-12 Hạn chế chen tiếng Anh
Có từ tiếng Việt thông dụng thì dùng tiếng Việt. Thuật ngữ tiếng Anh đã phổ biến (OTP, email, QR) giữ nguyên, theo `glossary.md`.
Nguồn: đặc thù tiếng Việt

## G-13 Trợ năng
Link và nút không dùng "Bấm vào đây": chữ phải tự nói đích đến. Ô nhập phải có nhãn, không chỉ dựa vào placeholder.
Nguồn: WCAG 2.2 — 2.4.4 Link Purpose, 3.3.2 Labels or Instructions

## G-14 Đặt dấu thanh kiểu cũ
Với "oa", "oe", "uy", dấu đặt ở chữ cái đầu: "hóa", "hủy", "thủy", "khỏe". Không viết "hoá", "huỷ", "thuỷ", "khoẻ".
Nguồn: `products/haravan/glossary.md`, `products/grab/glossary.md` (16/12/2026)
