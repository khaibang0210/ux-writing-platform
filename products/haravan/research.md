# Research — Haravan

Ngày: 15/12/2026.

**Độ tin cậy:** copy được lấy bằng WebFetch. Công cụ này tóm tắt trang qua một model nhỏ, nên các chuỗi trong ngoặc kép là chuỗi công cụ trả về, chưa đối chiếu trực tiếp trên màn hình. Dòng ghi `[tóm tắt]` không phải trích nguyên văn. Form đăng ký của cả 5 sản phẩm render bằng JS nên không lấy được placeholder, helper text hay lỗi validate.

## Sản phẩm đã xem
| Sản phẩm | Lý do chọn | Link |
|---|---|---|
| Sapo | Đối thủ trực tiếp, VN, bán hàng hợp kênh | https://www.sapo.vn/ |
| KiotViet | Đối thủ, VN, mạnh POS cho shop nhỏ | https://www.kiotviet.vn/ |
| Shopify | Đối thủ quốc tế, có content guideline công khai | https://shopify.dev/docs/apps/design/content |
| Nhanh.vn | Cùng ngành, VN, quản lý đơn đa kênh | https://nhanh.vn |
| Pancake | Cùng tệp người dùng bán qua Facebook/Shopee | https://pos.pancake.vn |

## Quan sát

### Sapo — đăng ký
- Nhãn: "Họ tên của bạn", "Số điện thoại của bạn", "Tên cửa hàng của bạn.", "Bạn ở tỉnh/thành phố nào?", "Chọn sản phẩm quan tâm" (https://help.sapo.vn/dang-ky-tai-khoan-sapo-omniai-phan-mem-quan-ly-ban-hang-hop-kenh-co-ai)
- Nút: "Dùng thử miễn phí", "Đăng ký", "Đăng nhập"
- `[tóm tắt]` Số điện thoại là tên đăng nhập; OTP 6 số qua SMS; có ô đồng ý chính sách dữ liệu và điều khoản.
- Banner: "Chúc mừng bạn có 7 ngày dùng thử miễn phí. Nhanh tay đăng ký ngay !" (https://www.sapo.vn/)
- Nhận xét: nhãn dạng câu hỏi/sở hữu dài, nhãn có dấu chấm; banner có chấm than, khoảng trắng thừa.

### Sapo — kênh bán và thuật ngữ
- "Kênh bán hàng", "Kênh sàn TMĐT", "gian hàng" (shop trên sàn), "cửa hàng" (lúc đăng ký), "Kết nối", "Liên kết", "Gỡ kết nối", "đồng bộ" (https://help.sapo.vn/ket-noi-kenh-va-gian-hang-tren-san-shopee-tiktok-shop-lazada-tiki-voi-sapo)
- Nhận xét: tách "cửa hàng" (của mình) và "gian hàng" (trên sàn).

### KiotViet — đăng ký
- Trường: "Họ tên", "Quốc gia", "Số điện thoại", "Mật khẩu" (gợi ý "tối thiểu 8 ký tự"), "Mã xác thực". Nút "Tạo tài khoản". (https://www.kiotviet.vn/huong-dan-su-dung-kiotviet/retail-khoi-tao-gian-hang/dang-ky-tai-khoan/)
- Sau đăng ký: chọn ngành hàng, rồi "Tên cửa hàng", "Khu vực", nút "Hoàn tất thiết lập", "Bắt đầu quản lý".
- Màn thành công (bản cũ): "Chúc mừng bạn đã đăng ký thành công", nút "Bắt đầu kinh doanh" (https://www.kiotviet.vn/phan-mem-quan-ly-ban-hang-online-mien-phi-dung-thu/)
- Đăng nhập: "Bạn chưa có gian hàng trên KiotViet?", link "Dùng thử miễn phí", nút "Vào cửa hàng" (https://www.kiotviet.vn/)
- Nhận xét: nhãn danh từ ngắn, nút động từ ngắn viết hoa kiểu câu. Gọi "bạn", tự xưng "KiotViet". Dùng "hàng hóa" thay "sản phẩm"; lẫn "gian hàng"/"cửa hàng" cho cùng một khái niệm.

### KiotViet — onboarding
- "Bước 1 – Thêm mới hàng hóa", "Bước 2 – Nhập hàng" (https://www.kiotviet.vn/huong-dan-su-dung-kiotviet/retail-lam-quen-voi-kiotviet/buoc-1-them-moi-hang-hoa/)

### Shopify — content guideline
Nguồn: https://shopify.dev/docs/apps/design/content/voice-and-tone, https://shopify.dev/docs/apps/design/content, https://shopify.dev/docs/apps/design/content/grammar-and-mechanics
- "Use business casual language. Be plain-spoken, not pretentious or overly playful."
- "Be upfront and honest with merchants, even when your app makes a mistake."
- "Avoid words that generalize success, such as "every," "all," and "most.""
- "It's helpful to consider how merchants are likely to feel, but don't assume or tell them how to feel."
- "Help merchants understand why they should do something, not just how."
- Xác nhận: Do "Product saved"; Don't "You successfully added a product."
- Lỗi: Do "Product weight needs to be positive. Change the product weight to be greater than or equal to 0 and try again."; tránh "bad request," "forbidden," "fatal," "invalid."
- "For calls to action (CTAs), start with a strong verb that describes the action."
- "Break complicated tasks into steps that focus on individual actions."
- "Don't use periods in interface copy." (trái G-08, không áp dụng)
- Nhận xét: khớp gần hết với voice Haravan (gần gũi, rõ ràng, thực tế, đáng tin).

### Shopify — trang VN và thuật ngữ
- CTA: "Bắt đầu miễn phí", "Dùng thử miễn phí", "Đăng nhập" (https://www.shopify.com/vn)
- Thuật ngữ: "Đơn hàng", "Sản phẩm", "Quản lý hàng tồn kho", "Kênh bán hàng", "Khách hàng", "Bảng điều khiển quản trị Shopify" (https://help.shopify.com/vi)

### Nhanh.vn — đăng ký và kênh bán
- `[tóm tắt]` Đăng ký: điền thông tin → OTP qua Zalo hoặc SMS → "Đăng ký tài khoản thành công" → nút "Truy cập trang quản trị" (https://pos.manual.nhanh.vn/tai-khoan)
- Kênh bán: "Kênh bán", "Thêm kênh bán", "Kết nối sàn", "Thêm kết nối", "Tên gian hàng", "Tự động tải đơn hàng về Nhanh", "Tự động đẩy tồn kho từ Nhanh lên sàn", "Sản phẩm chưa ghép" (https://pos.manual.nhanh.vn/pos/kenh-ban/shopee/cac-buoc-dong-bo-co-ban)

### Nhanh.vn — lỗi
- Lỗi đưa nguyên chuỗi API tiếng Anh: "There is no access_token in query", "504 Timeout", "Title doesn't match min length 10" (https://pos.manual.nhanh.vn/pos/kenh-ban/shopee/cau-hoi-thuong-gap)
- Tài liệu FAQ trình bày "Nguyên nhân / Cách khắc phục".
- Nhận xét: phản mẫu theo G-04. Cấu trúc nguyên nhân + cách sửa thì nên học.

### Pancake — đăng ký và onboarding
- Khối cuối trang: "Bắt đầu tối ưu quản lý bán hàng ngay hôm nay", "Đăng ký để trải nghiệm phần mềm quản lý bán hàng đa kênh với khả năng quản lý đơn hàng, tồn kho và bán hàng mượt mà.", nút "Đăng ký ngay" (https://pos.pancake.vn)
- Kết nối Shopee: "Bước 1:  Chọn kênh bán", "Bước 3: Đăng nhập tài khoản Shopee", "Bước 4: Uỷ quyền cho Pancake POS nhận các thông tin từ Shopee" (https://docs.pos.pages.fm/pos/thiet-lap-shop/kenh-ban/ket-noi-kenh-ban/shopee)
- Marketing: "Được hơn 260.000+ doanh nghiệp trên toàn thế giới tin dùng", "Pancake có thể giúp gì cho doanh nghiệp của bạn 💫" (https://pancake.vn)
- Nhận xét: gọi "bạn", tự xưng "chúng tôi"/"Pancake". Lẫn tiếng Anh ("click", "pages Facebook"); "hơn" đi cùng "+" là thừa; "hoá"/"hóa" không thống nhất.

## Mẫu chung
- **Xưng hô:** cả 5 gọi người dùng là "bạn" (Shopify: "Always refer to merchants as “you.”"). Khớp `voice.md`.
- **Đăng ký:** Sapo, KiotViet dùng số điện thoại làm tên đăng nhập; Sapo, KiotViet, Nhanh xác thực bằng mã gửi qua SMS/Zalo.
- **Nhãn ô nhập:** KiotViet, Nhanh dùng danh từ ngắn ("Họ tên", "Mật khẩu", "Tên gian hàng"); Sapo dùng câu dài "… của bạn".
- **Sau đăng ký:** KiotViet, Nhanh có màn thành công với một nút dẫn vào bước tiếp theo.
- **CTA dùng thử:** "Dùng thử miễn phí" ở Sapo, KiotViet, Nhanh, Shopify VN.
- **Onboarding:** KiotViet, Pancake, Shopify chia "Bước N", mỗi bước một hành động.
- **Thuật ngữ:** "đơn hàng", "khách hàng", "đồng bộ", "sàn" thống nhất ở mọi bên. "Cửa hàng" (của mình) và "gian hàng" (trên sàn) được tách ở Sapo, Nhanh. "Kết nối" cho kênh/sàn (Sapo, Nhanh, Pancake), "liên kết" hoặc "ghép" cho sản phẩm (Sapo, Pancake, Nhanh).
- **Phản mẫu:** lỗi API tiếng Anh thô (Nhanh), chấm than và khẩu hiệu thúc ép (Sapo), số liệu phóng đại (Pancake), trộn tiếng Anh không cần thiết (Nhanh, Pancake), chính tả "hoá/hóa" không thống nhất (Nhanh, Pancake).

## Không truy cập được
- Form đăng ký/đăng nhập (JS): https://www.sapo.vn/dang-ky.html, https://www.kiotviet.vn/dang-ky/, https://nhanh.vn/signup, https://pancake.vn/login
- 404: https://nhanh.vn/dang-ky, https://www.shopify.com/vn/dang-ky
- Polaris content cũ chuyển hướng, không còn nội dung: https://polaris-react.shopify.com/content/error-messages
- Mô tả app store của Sapo, KiotViet, Pancake: chưa lấy được nguyên văn.

## Luật đề xuất
Đã chuyển vào `rules.md`: P-01 đến P-07. Thuật ngữ đã chuyển vào `glossary.md`.
