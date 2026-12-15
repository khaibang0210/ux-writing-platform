---
name: write-copy
description: Viết hoặc sửa UX copy (microcopy) cho màn hình, flow, component, thông báo lỗi, empty state, push notification... theo luật chung và luật riêng của sản phẩm. Dùng mỗi khi người dùng nhờ viết hay sửa copy, kể cả khi viết cùng một màn cho nhiều sản phẩm để so sánh.
---

# Write copy

## Các bước

1. **Xác định sản phẩm:** lấy theo tên trong yêu cầu. Không có thì đọc `.active-product`. Vẫn không có thì chạy `onboard`. Nếu yêu cầu nêu nhiều sản phẩm thì dùng chế độ so sánh (xem bước 7).
2. **Đọc theo thứ tự:** `rules/global.md`, rồi `products/<slug>/product.md`, `personas.md`, `voice.md`, `format.md`, `rules.md`, `glossary.md`. Không hỏi lại người dùng những gì đã có trong file.
3. **Xác định màn, persona và component.** Persona lấy theo yêu cầu; không nêu thì dùng PS-01. Nếu người dùng chỉ nêu tên màn, tự suy ra các component phổ biến (vd màn đăng ký: tiêu đề, mô tả, nhãn ô nhập, placeholder, nút chính, link phụ, lỗi validate) và liệt kê trong output. Chỉ hỏi khi không rõ màn đó là gì.
4. **Viết copy.** Chọn tone theo đúng ngữ cảnh trong bảng tone của `voice.md`. Mức độ giải thích và từ vựng theo mục "Copy cần" của persona.
5. **Tự kiểm từng dòng trước khi xuất:**
   - Không vượt giới hạn ký tự trong `format.md` (đếm và ghi số ký tự).
   - Đúng cặp xưng hô và thuật ngữ trong `glossary.md`.
   - Thông báo lỗi có nguyên nhân + cách sửa. Nút là động từ.
   - Không có giọng AI (G-11).
   Dòng nào vi phạm thì sửa xong rồi mới xuất.
6. **Wireframe:** xuất `outputs/<slug>/<tên-màn>.html` (tên màn không dấu, vd `dang-ky.html`).
   - Một file HTML tự chứa: CSS viết trong file, không script, không thư viện, ảnh hay font ngoài.
   - Khung theo mục `Nền tảng` trong `product.md`: mobile → khung điện thoại; web → khung trình duyệt có thanh địa chỉ; cả hai → xuất cả hai khung.
   - Ảnh, logo, icon vẽ bằng khối xám. Copy điền nguyên văn, đúng vị trí component. Mỗi bước hoặc trạng thái (lỗi, toast, empty) là một khung riêng.
   - Nút chính tô màu trong `Màu chủ đạo`. Mục này là `TODO` thì dùng `#555` và ghi chú trong output.
   - Dòng nào vượt giới hạn ký tự (chỉ xảy ra khi người dùng yêu cầu giữ nguyên) thì viền đỏ, thuộc tính `title` ghi "x/y ký tự".
   - Ô nhập có `<label for>`. Đầu trang ghi dòng `Sản phẩm: <tên> (<slug>)`.
7. **Output:** lưu vào `outputs/<slug>/<slug-tên-màn>.md` và hiện trong chat:
   ```
   Sản phẩm: <tên> (<slug>)
   Màn: <tên màn>
   Persona: <PS-xx tên>

   | Component | Copy | Ký tự | Luật |
   |---|---|---|---|

   Ghi chú: giả định đã đặt; phương án thay thế cho 1–2 dòng quan trọng.
   ```
   **Chế độ so sánh:** chạy bước 2–5 riêng cho từng sản phẩm, không để luật của sản phẩm này lẫn sang sản phẩm kia. Lưu file riêng cho từng sản phẩm, rồi thêm `outputs/compare/<slug-tên-màn>.md` gồm bảng `| Component | <SP A> | <SP B> |` và 2–3 dòng giải thích khác biệt đến từ luật nào. Xuất thêm `outputs/compare/<tên-màn>.html`: các sản phẩm đặt cạnh nhau, mỗi cột ghi tên sản phẩm, khung và màu theo `product.md` của từng sản phẩm, cùng quy tắc như bước 6.
8. **Feedback loop.** Khi người dùng sửa copy đã viết:
   - Cập nhật file `.md` và `.html` của màn đó.
   - Ghi một dòng vào `products/<slug>/feedback.md`. Không có lý do thì hỏi một câu ngắn, người dùng không trả lời thì ghi `chưa rõ`.
   - Phân loại: chỉ màn này, hay đúng cho cả sản phẩm (`rules.md`, `glossary.md`, `voice.md`, `personas.md`), hay đúng cho mọi sản phẩm (`rules/global.md`). Đề xuất cách xử lý, người dùng xác nhận rồi mới ghi luật, rồi điền cột "Xử lý".
   - Ngưỡng tự đề xuất, đề xuất ngay trong lượt đó:
     - Loại sửa đã có trong `feedback.md` của sản phẩm này (lần 2 trở đi) → đề xuất `P-xx`.
     - Cùng ý đã có trong `rules.md` hoặc `feedback.md` của sản phẩm khác → đề xuất `G-xx`.
   - Người dùng từ chối, hoặc chưa đủ ngưỡng: ghi vào "Chờ xét" kèm lý do.
9. **Rà soát phản hồi** (khi người dùng yêu cầu): đọc `feedback.md` của mọi sản phẩm, rồi đề xuất từng mục: nâng thành luật, bỏ khỏi "Chờ xét", gộp luật trùng, xóa luật mâu thuẫn hoặc không còn dùng. Người dùng duyệt từng mục mới ghi.
