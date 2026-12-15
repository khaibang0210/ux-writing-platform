---
name: research
description: Research các sản phẩm tương tự bằng web search để rút ra luật viết riêng cho một sản phẩm, ghi vào research.md, rules.md và glossary.md. Dùng sau onboard, hoặc khi người dùng muốn bổ sung hay cập nhật luật dựa trên đối thủ.
---

# Research

## Các bước

1. Xác định slug (từ tham số, nếu không có thì đọc `.active-product`). Đọc `rules/global.md`, `products/<slug>/product.md`, `voice.md`.
2. Chọn 3–5 sản phẩm tương tự: các đối thủ trong `product.md`, cộng thêm sản phẩm cùng ngành, cùng thị trường (ưu tiên sản phẩm Việt Nam nếu người dùng là người Việt). Báo danh sách cho người dùng và cho họ sửa trước khi làm tiếp.
3. Với từng sản phẩm, dùng WebSearch / WebFetch tìm copy thật: trang chủ, onboarding, trợ giúp/FAQ, thông báo lỗi, mô tả trên app store, content guideline hoặc design system công khai nếu có. Trích nguyên văn, ghi link.
   - **Sản phẩm quốc tế** (có app ngoài Việt Nam, vd Grab, Shopify, Uber): tìm thêm trên Mobbin bằng `search_screens` / `search_flows`, theo màn trong flow chính (vd "Grab ride booking confirmation", "Uber trip cancel"). Đọc chữ trên ảnh, trích nguyên văn, ghi `mobbin_url`, đánh dấu `[Mobbin]` trong `research.md`.
   - Không dùng Mobbin cho sản phẩm chỉ có ở Việt Nam: Mobbin gần như không có app Việt (đã thử MoMo, Zalo: không có).
   - Copy trên Mobbin thường là tiếng Anh: dùng để rút mẫu (cấu trúc, độ dài, cách xử lý lỗi), không dịch nguyên văn làm copy.
   - Mobbin báo lỗi (chưa kết nối, hết lượt dùng): hiện nguyên văn lỗi cho người dùng, ghi vào mục "Không truy cập được", tiếp tục bằng web.
4. Ghi `research.md`: quan sát theo màn/ngữ cảnh, sau đó là các mẫu chung (xưng hô, độ dài, cách viết lỗi, thuật ngữ ngành).
5. Rút luật vào `rules.md`:
   - Chỉ giữ mẫu xuất hiện ở ≥2 sản phẩm, hoặc có lý do rõ ràng.
   - Luật phải khớp với `voice.md`. Nếu mẫu của đối thủ trái với giọng sản phẩm thì ghi nhận nhưng không biến thành luật.
   - Mỗi luật `P-xx` có ví dụ và nguồn trỏ tới mục tương ứng trong `research.md`.
   - Cập nhật `glossary.md` với thuật ngữ ngành.
6. Kiểm mâu thuẫn với `rules/global.md`. Cần đè thì ghi `Ghi đè G-xx: <lý do>` và hỏi người dùng xác nhận.
7. Tóm tắt: số luật mới và 3 luật quan trọng nhất.

## Nguyên tắc

- Không bịa trích dẫn. Trang nào không truy cập được thì ghi rõ trong `research.md`.
- Không lấy nguyên văn copy của đối thủ làm copy cho sản phẩm.
