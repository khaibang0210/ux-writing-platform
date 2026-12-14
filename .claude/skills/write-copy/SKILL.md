---
name: write-copy
description: Viết hoặc sửa UX copy (microcopy) cho màn hình, flow, component, thông báo lỗi, empty state, push notification... theo luật chung và luật riêng của sản phẩm. Dùng mỗi khi người dùng nhờ viết hay sửa copy, kể cả khi viết cùng một màn cho nhiều sản phẩm để so sánh.
---

# Write copy

## Các bước

1. **Xác định sản phẩm:** lấy theo tên trong yêu cầu. Không có thì đọc `.active-product`. Vẫn không có thì chạy `onboard`. Nếu yêu cầu nêu nhiều sản phẩm thì dùng chế độ so sánh (xem bước 6).
2. **Đọc theo thứ tự:** `rules/global.md`, rồi `products/<slug>/product.md`, `voice.md`, `format.md`, `rules.md`, `glossary.md`. Không hỏi lại người dùng những gì đã có trong file.
3. **Xác định màn và component.** Nếu người dùng chỉ nêu tên màn, tự suy ra các component phổ biến (vd màn đăng ký: tiêu đề, mô tả, nhãn ô nhập, placeholder, nút chính, link phụ, lỗi validate) và liệt kê trong output. Chỉ hỏi khi không rõ màn đó là gì.
4. **Viết copy.** Chọn tone theo đúng ngữ cảnh trong bảng tone của `voice.md`.
5. **Tự kiểm từng dòng trước khi xuất:**
   - Không vượt giới hạn ký tự trong `format.md` (đếm và ghi số ký tự).
   - Đúng cặp xưng hô và thuật ngữ trong `glossary.md`.
   - Thông báo lỗi có nguyên nhân + cách sửa. Nút là động từ.
   - Không có giọng AI (G-11).
   Dòng nào vi phạm thì sửa xong rồi mới xuất.
6. **Output:** lưu vào `outputs/<slug>/<slug-tên-màn>.md` và hiện trong chat:
   ```
   Sản phẩm: <tên> (<slug>)
   Màn: <tên màn>

   | Component | Copy | Ký tự | Luật |
   |---|---|---|---|

   Ghi chú: giả định đã đặt; phương án thay thế cho 1–2 dòng quan trọng.
   ```
   **Chế độ so sánh:** chạy bước 2–5 riêng cho từng sản phẩm, không để luật của sản phẩm này lẫn sang sản phẩm kia. Lưu file riêng cho từng sản phẩm, rồi thêm `outputs/compare/<slug-tên-màn>.md` gồm bảng `| Component | <SP A> | <SP B> |` và 2–3 dòng giải thích khác biệt đến từ luật nào.
7. Nếu người dùng sửa copy kèm một lý do mang tính luật (vd "không bao giờ dùng X"): hỏi nên ghi thành luật chung hay luật riêng, rồi ghi vào đúng file.
