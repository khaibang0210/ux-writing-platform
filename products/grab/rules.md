# Luật riêng — Grab

Mã `P-xx`. Mỗi luật gồm nội dung, ví dụ và nguồn (`research.md#...` hoặc `người dùng cung cấp`).
Muốn đè luật chung thì ghi `Ghi đè G-xx: <lý do>`.

## P-01 Giá hiện trước khi đặt
Khi đã có điểm đón và điểm đến, mỗi dịch vụ hiện cước phí bằng số ngay cạnh tên dịch vụ, trước nút đặt. Không dùng "từ…", "khoảng…" nếu đã có giá chính xác. Có khuyến mãi thì hiện giá sau giảm, giá cũ gạch ngang.
- Ví dụ: "GrabBike · 25.000 ₫ · 3 phút"
Nguồn: `research.md#grab--đặt-xe-và-giá-mobbin`, `research.md#be--giá-thanh-toán-lỗi`, `research.md#xanh-sm--đặt-xe-tài-xế-thanh-toán`; khớp vấn đề "biết trước giá" trong `product.md`

## P-02 Thời gian ghi bằng số cụ thể
Thời gian chờ, thời gian đến ghi bằng số phút hoặc giờ cụ thể. Không dùng "sắp tới", "lát nữa", "trong giây lát". Đồ ăn: ghi khoảng giờ đến.
- Dùng: "Xe đến sau 3 phút", "Dự kiến giao 12:30–12:45"
- Tránh: "Tài xế sắp tới"
Nguồn: `research.md#grab--đặt-xe-và-giá-mobbin`, `research.md#uber--giá-thời-gian-hủy-mobbin`

## P-03 Trạng thái chuyến và đơn: ngắn, đang diễn ra
Trạng thái là câu ngắn (tối đa 5 từ) mô tả việc đang diễn ra, đi kèm một thông tin cụ thể (thời gian, biển số). Được dùng "…" cho trạng thái đang xử lý.
- Ví dụ: "Đang tìm tài xế…", "Tài xế đang đến · 2 phút", "Quán đang chuẩn bị món"
Nguồn: `research.md#grab--theo-dõi-tài-xế-mobbin`, `research.md#uber--giá-thời-gian-hủy-mobbin`, `research.md#shopeefood--trạng-thái-và-hủy`

## P-04 Hủy chuyến: nói phí và mốc thời gian trước nút hủy
Màn hủy nêu rõ hủy lúc này có mất phí không, bao nhiêu, và mốc miễn phí (nếu có), trước khi người dùng bấm. Nút xác nhận lặp lại hành động ("Hủy chuyến", "Hủy đơn"), không dùng "Đồng ý". Mức phí và mốc thời gian lấy từ chính sách thật của Grab (TODO: chưa có nguồn).
- Ví dụ: "Tài xế đã nhận chuyến. Hủy lúc này mất phí {phí hủy}." / nút "Hủy chuyến" / "Giữ chuyến"
Nguồn: `research.md#uber--giá-thời-gian-hủy-mobbin`, `research.md#be--giá-thanh-toán-lỗi`, `research.md#xanh-sm--đặt-xe-tài-xế-thanh-toán` (độ tin cậy thấp). Cụ thể hóa G-10, không đè.

## P-05 Tìm được tài xế: đủ thông tin để nhận đúng xe
Khi có tài xế, hiện tên, biển số, loại và màu xe. Biển số đặt nổi bật nhất. Thông điệp an toàn viết ngôi "chúng tôi", nói rõ khi nào hệ thống can thiệp; không dọa, không hứa tuyệt đối.
- Ví dụ: "51F-123.45 · Honda Vision đỏ" / "Chúng tôi sẽ liên hệ bạn nếu chuyến đi dừng bất thường"
Nguồn: `research.md#xanh-sm--đặt-xe-tài-xế-thanh-toán`, `research.md#grab--theo-dõi-tài-xế-mobbin`, `research.md#uber--giá-thời-gian-hủy-mobbin`

## P-06 Không tìm được xe hoặc lỗi đặt: một cách sửa, một nút
Lỗi khi đặt xe/đặt món gồm: chuyện gì xảy ra + một cách sửa cụ thể + đúng một nút làm việc đó. Chỉ gợi ý liên hệ hỗ trợ khi người dùng không tự sửa được.
- Ví dụ: "Chưa có tài xế gần bạn. Thử lại sau vài phút hoặc chọn GrabCar" / nút "Thử lại"
Nguồn: `research.md#uber--giá-thời-gian-hủy-mobbin`, `research.md#be--giá-thanh-toán-lỗi`, `research.md#xanh-sm--đặt-xe-tài-xế-thanh-toán`. Cụ thể hóa G-04, không đè.
