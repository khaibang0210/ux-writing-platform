---
name: onboard
description: Onboard một sản phẩm vào platform. Phỏng vấn người dùng về sản phẩm, tone & voice, format và luật viết, rồi ghi vào products/<slug>/. Dùng khi repo chưa có sản phẩm, khi người dùng muốn thêm sản phẩm mới, hoặc khi cần cập nhật thông tin sản phẩm.
---

# Onboard

Mục tiêu: người chưa dùng bao giờ đi hết onboarding trong khoảng 10 phút mà không cần biết cấu trúc repo.

## Các bước

1. Chào người dùng. Giải thích ngắn: sẽ hỏi 4 nhóm câu hỏi, câu nào chưa biết thì trả lời "bỏ qua".
2. Hỏi tên sản phẩm, đề xuất slug, xin xác nhận. Nếu `products/<slug>/` đã tồn tại thì hỏi: cập nhật sản phẩm đó hay chọn slug khác.
3. Copy `products/_template/` sang `products/<slug>/`.
4. Phỏng vấn theo nhóm. Mỗi lượt hỏi tối đa 3 câu, kèm ví dụ gợi ý cách trả lời. **Xong nhóm nào ghi file ngay nhóm đó**, không đợi đến cuối.
   - a. Sản phẩm → `product.md`: sản phẩm là gì, cho ai, giải quyết vấn đề gì, flow chính, đối thủ đã biết, nền tảng (mobile / web / cả hai), màu chủ đạo (mã hex).
     Từ câu trả lời "cho ai", tách 1–3 nhóm người dùng chính → `personas.md` (PS-01 là nhóm chính). Mục nào người dùng không nói thì ghi `TODO`, không suy diễn.
   - b. Giọng → `voice.md`: cặp xưng hô, 3–5 tính từ mô tả giọng. Nếu người dùng khó mô tả, đề nghị họ dán 3–5 đoạn copy cũ (hoặc copy của thương hiệu họ thích), tự rút voice từ đó rồi hỏi xác nhận. Bảng tone theo ngữ cảnh: tự đề xuất dựa trên voice, người dùng chỉ cần sửa.
   - c. Format → `format.md`: giữ giới hạn ký tự mặc định hay chỉnh, định dạng tiền/ngày, ngôn ngữ.
   - d. Luật có sẵn → `rules.md` (nguồn: `người dùng cung cấp`) và `glossary.md` (thuật ngữ bắt buộc / cấm).
5. Tóm tắt những gì đã ghi trong tối đa 8 dòng, hỏi có cần sửa gì không.
6. Ghi slug vào `.active-product`.
7. Đề nghị chạy `research` ngay. Sau đó gợi ý câu mẫu: "viết copy cho màn <một màn trong flow chính>".

## Nguyên tắc

- Không bịa. Câu nào người dùng bỏ qua thì ghi `TODO`.
- Nếu người dùng nêu luật áp cho mọi sản phẩm: đề xuất ghi vào `rules/global.md` với mã G mới, hỏi xác nhận trước khi ghi.
- Thêm sản phẩm mới thì không sửa `rules/global.md`.
- Từ sản phẩm thứ hai trở đi: nói rõ luật chung đã có sẵn, chỉ cần thu thập thông tin riêng.
