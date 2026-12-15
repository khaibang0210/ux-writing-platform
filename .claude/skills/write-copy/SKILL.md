---
name: write-copy
description: Viết hoặc sửa UX copy (microcopy) cho màn hình, flow, component, thông báo lỗi, empty state, push notification... theo luật chung và luật riêng của sản phẩm. Dùng mỗi khi người dùng nhờ viết hay sửa copy, kể cả khi viết cùng một màn cho nhiều sản phẩm để so sánh.
---

# Write copy

## Các bước

1. **Xác định sản phẩm:** lấy theo tên trong yêu cầu. Không có thì đọc `.active-product`. Vẫn không có thì chạy `onboard`. Nếu yêu cầu nêu nhiều sản phẩm thì dùng chế độ so sánh (xem bước 7).
2. **Đọc theo thứ tự:** `rules/global.md`, rồi `products/<slug>/product.md`, `voice.md`, `format.md`, `rules.md`, `glossary.md`. Không hỏi lại người dùng những gì đã có trong file.
3. **Xác định màn và component.** Nếu người dùng chỉ nêu tên màn, tự suy ra các component phổ biến (vd màn đăng ký: tiêu đề, mô tả, nhãn ô nhập, placeholder, nút chính, link phụ, lỗi validate) và liệt kê trong output. Chỉ hỏi khi không rõ màn đó là gì.
4. **Viết copy.** Chọn tone theo đúng ngữ cảnh trong bảng tone của `voice.md`.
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

   | Component | Copy | Ký tự | Luật |
   |---|---|---|---|

   Ghi chú: giả định đã đặt; phương án thay thế cho 1–2 dòng quan trọng.
   ```
   **Chế độ so sánh:** chạy bước 2–5 riêng cho từng sản phẩm, không để luật của sản phẩm này lẫn sang sản phẩm kia. Lưu file riêng cho từng sản phẩm, rồi thêm `outputs/compare/<slug-tên-màn>.md` gồm bảng `| Component | <SP A> | <SP B> |` và 2–3 dòng giải thích khác biệt đến từ luật nào. Xuất thêm `outputs/compare/<tên-màn>.html`: các sản phẩm đặt cạnh nhau, mỗi cột ghi tên sản phẩm, khung và màu theo `product.md` của từng sản phẩm, cùng quy tắc như bước 6.
8. Nếu người dùng sửa copy kèm một lý do mang tính luật (vd "không bao giờ dùng X"): hỏi nên ghi thành luật chung hay luật riêng, rồi ghi vào đúng file.
