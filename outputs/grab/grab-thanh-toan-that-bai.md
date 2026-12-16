Sản phẩm: Grab (grab)
Màn: Thanh toán thất bại (thẻ bị từ chối khi xác nhận đặt xe)
Persona: PS-01 Khách thành thị đặt xe và đồ ăn

## 1. Thẻ bị từ chối

| Component | Copy | Ký tự | Luật |
|---|---|---|---|
| Tiêu đề | Chưa thanh toán được | 20/40 | G-04, voice (nhanh gọn) |
| Mô tả | Ngân hàng đã từ chối thẻ Visa •••• 1066. Chọn phương thức thanh toán khác để đặt xe. | 84/120 | G-04, P-06 |
| Chi tiết chuyến | GrabBike · 45.000 ₫ | 19/120 | P-01, glossary |
| Nút chính | Đổi phương thức | 15/20 | P-06, G-03, glossary |

## 2. Lỗi hệ thống

| Component | Copy | Ký tự | Luật |
|---|---|---|---|
| Tiêu đề | Chưa kết nối được ngân hàng | 27/40 | G-04 |
| Mô tả | Chúng tôi chưa kết nối được với ngân hàng. Bạn chưa bị trừ tiền. Thử lại sau 1 phút. | 84/120 | G-04, P-02, voice (lỗi hệ thống) |
| Nút chính | Thử lại | 7/20 | P-06, G-03 |

## 3. Đổi sang tiền mặt thành công

| Component | Copy | Ký tự | Luật |
|---|---|---|---|
| Toast | Đã chuyển sang tiền mặt. Đang tìm tài xế… | 41/60 | P-03, glossary |

## Ghi chú

Giả định (cần xác nhận):
- Thẻ bị từ chối ngay lúc xác nhận đặt xe, nên chuyến chưa được tạo. Nếu Grab trừ tiền sau khi chuyến kết thúc thì cần màn khác (nợ cước phí).
- Dịch vụ, cước phí, số thẻ là biến mẫu.
- "Bạn chưa bị trừ tiền" chỉ đúng khi hệ thống chắc chắn chưa trừ. Dev cần xác nhận.
- Không có emoji, không có chấm than: màn tiền dùng tone trung tính theo `voice.md`.

Phương án thay thế:
- Nút chính: "Trả bằng tiền mặt" (17), nếu dữ liệu cho thấy phần lớn người dùng chuyển sang tiền mặt. Vẫn giữ một nút theo P-06.
