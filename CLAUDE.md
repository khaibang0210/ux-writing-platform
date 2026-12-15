# UX Writing Platform

Repo này là platform viết UX writing cho nhiều sản phẩm. Mọi bối cảnh (sản phẩm, giọng, format, luật) nằm trong file. Không bắt người dùng dặn lại những gì file đã có.

## Khởi động mỗi phiên

- `products/` chỉ có `_template/` (chưa có sản phẩm): chào người dùng, giải thích platform trong 1–2 câu, chạy skill `onboard` trước mọi việc khác.
- Đã có sản phẩm: đọc `.active-product` để biết sản phẩm đang làm.

## Định tuyến task

| Người dùng muốn | Skill | Đọc | Ghi |
|---|---|---|---|
| Bắt đầu / thêm sản phẩm mới / cập nhật thông tin sản phẩm | `onboard` | `products/_template/*` | `products/<slug>/*`, `.active-product` |
| Research sản phẩm tương tự, ra luật | `research` | `rules/global.md`, `products/<slug>/product.md`, `voice.md` | `products/<slug>/research.md`, `rules.md`, `glossary.md` |
| Viết / sửa copy cho màn, flow, component | `write-copy` | `rules/global.md`, `products/<slug>/*` | `outputs/<slug>/` (`.md` copy + `.html` wireframe) |
| Viết cùng màn cho nhiều sản phẩm | `write-copy` (chế độ so sánh) | như trên, cho từng sản phẩm | `outputs/<slug>/`, `outputs/compare/` (`.md` + `.html`) |
| Góp ý / sửa copy đã viết | `write-copy` (bước 8) | `products/<slug>/feedback.md` | `outputs/<slug>/`, `feedback.md`, file luật tương ứng |
| Rà soát phản hồi, dọn luật | `write-copy` (bước 9) | `products/*/feedback.md`, `rules.md`, `rules/global.md` | file luật tương ứng, `feedback.md` |
| Đổi sản phẩm đang làm | — | — | `.active-product` |
| Thêm / sửa luật | — | — | `rules/global.md` (mọi sản phẩm) hoặc `products/<slug>/rules.md` (một sản phẩm) |

## Thứ tự ưu tiên khi luật mâu thuẫn

1. Yêu cầu trực tiếp của người dùng trong task hiện tại
2. `products/<slug>/rules.md`: chỉ đè luật chung khi ghi rõ `Ghi đè G-xx` kèm lý do
3. `products/<slug>/voice.md`, `personas.md`, `format.md`, `glossary.md`
4. `rules/global.md`

## Quy ước

- slug: chữ thường, không dấu, nối bằng gạch ngang (vd `vi-momo`).
- Mã: `G-xx` luật chung, `P-xx` luật riêng, `PS-xx` persona. Luật nào cũng ghi nguồn; luật sinh từ phản hồi thì nguồn là `feedback.md` kèm ngày.
- Luật áp cho mọi sản phẩm thì ghi vào `rules/global.md`, chỉ một sản phẩm thì ghi vào `rules.md` của sản phẩm đó. Không chắc thì hỏi.
- Không bịa thông tin sản phẩm. Thiếu thì hỏi, hoặc ghi `TODO` trong file.
- Mỗi output copy mở đầu bằng dòng `Sản phẩm: <tên> (<slug>)`.
