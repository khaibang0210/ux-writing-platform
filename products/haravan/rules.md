# Luật riêng — Haravan

Mã `P-xx`. Mỗi luật gồm nội dung, ví dụ và nguồn (`research.md#...` hoặc `người dùng cung cấp`).
Muốn đè luật chung thì ghi `Ghi đè G-xx: <lý do>`.

## P-01 Nhãn ô nhập là danh từ ngắn
Nhãn chỉ nêu thông tin cần nhập. Không thêm "của bạn", không viết thành câu hỏi, không chấm câu. Gợi ý định dạng (vd độ dài mật khẩu) đặt ở helper text bên dưới ô.
- Dùng: "Số điện thoại", "Tên cửa hàng"
- Tránh: "Số điện thoại của bạn", "Bạn ở tỉnh/thành phố nào?"
Nguồn: `research.md#kiotviet--đăng-ký`, `research.md#nhanhvn--đăng-ký-và-kênh-bán` (mẫu nên theo); `research.md#sapo--đăng-ký` (phản mẫu)

## P-02 Tách "cửa hàng" và "gian hàng"
"Cửa hàng" là cửa hàng của người dùng trên Haravan. "Gian hàng" là shop của họ trên sàn (Shopee, TikTok Shop, Lazada). Không dùng lẫn hai từ.
- Ví dụ: "Kết nối gian hàng Shopee với cửa hàng của bạn"
Nguồn: `research.md#sapo--kênh-bán-và-thuật-ngữ`, `research.md#nhanhvn--đăng-ký-và-kênh-bán`; KiotViet dùng lẫn (`research.md#kiotviet--đăng-ký`) gây khó hiểu

## P-03 Lỗi từ sàn và đối tác phải viết lại bằng tiếng Việt
Không hiện nguyên chuỗi lỗi API (tiếng Anh, mã lỗi). Viết lại: chuyện gì xảy ra + cách sửa. Nếu lỗi đến từ sàn, nói rõ là từ sàn nào.
- Tránh: "There is no access_token in query"
- Dùng: "Phiên kết nối với Shopee đã hết hạn. Kết nối lại để tiếp tục nhận đơn."
Nguồn: `research.md#nhanhvn--lỗi` (phản mẫu), `research.md#shopify--content-guideline`. Bổ sung cho G-04, không đè.

## P-04 Xác nhận thành công: "Đã + việc vừa làm"
Thông báo thành công nói kết quả, ngắn. Không dùng "thành công rồi", không chúc mừng cho việc nhỏ. Chỉ chúc mừng ở mốc lớn (tạo cửa hàng, đơn đầu tiên), và không có chấm than.
- Dùng: "Đã lưu sản phẩm", "Đã kết nối Shopee"
- Tránh: "Bạn đã thêm sản phẩm thành công!"
Nguồn: `research.md#shopify--content-guideline`; khớp tone "Thành công" trong `voice.md`

## P-05 Không phóng đại, không ép cảm xúc
Không khẳng định chung chung ("mọi", "tất cả", "số 1", "nhất"). Không nói thay cảm xúc người dùng ("Bạn sẽ thấy thật dễ dàng"). Không thúc ép ("Nhanh tay"). Con số phải đúng và không kèm cả "hơn" lẫn "+".
- Tránh: "Hơn 260.000+ nhà bán tin dùng", "Nhanh tay đăng ký ngay !"
Nguồn: `research.md#shopify--content-guideline`; phản mẫu ở `research.md#sapo--đăng-ký`, `research.md#pancake--đăng-ký-và-onboarding`

## P-06 Onboarding: mỗi bước một việc, nói lợi ích
Mỗi bước onboarding là một hành động. Nút là động từ + đối tượng. Mô tả nói ngắn vì sao bước này có ích cho việc bán hàng.
- Ví dụ: tiêu đề "Thêm sản phẩm đầu tiên", mô tả "Sản phẩm sẽ có trên mọi kênh bạn kết nối"
Nguồn: `research.md#kiotviet--onboarding`, `research.md#pancake--đăng-ký-và-onboarding`, `research.md#shopify--content-guideline`

## P-07 Đăng ký xong phải chỉ bước tiếp theo
Màn sau đăng ký có đúng một nút chính dẫn vào bước kế tiếp trong flow (Tạo cửa hàng). Không để người dùng tự tìm.
- Ví dụ: tiêu đề "Tài khoản đã sẵn sàng", nút "Tạo cửa hàng"
Nguồn: `research.md#kiotviet--đăng-ký`, `research.md#nhanhvn--đăng-ký-và-kênh-bán`; flow trong `product.md`
