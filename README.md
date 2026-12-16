# UX Writing Platform

Platform viết UX writing cho nhiều sản phẩm, chạy trên Claude Code. Onboard sản phẩm một lần, sau đó nhờ viết copy mà không phải dặn lại sản phẩm, giọng hay format.

## Dùng

1. Mở Claude Code trong thư mục repo.
2. Gõ bất kỳ yêu cầu nào. Nếu chưa có sản phẩm, platform tự dẫn vào onboarding.
3. Lệnh có sẵn:
   - `/onboard`: thêm hoặc cập nhật sản phẩm
   - `/research`: research sản phẩm tương tự, ra luật riêng
   - `/write-copy`: viết copy, vd `viết copy màn đăng ký`, `viết màn thanh toán thất bại cho cả haravan và grab`
4. Sửa copy kèm lý do (vd "đổi nút này thành X vì Y"): platform ghi phản hồi và đề xuất thành luật khi đủ ngưỡng.
5. `rà soát phản hồi`: gộp, nâng hoặc xóa luật dựa trên log phản hồi của mọi sản phẩm.

## Cấu trúc

```
ux-writing-platform/
├── CLAUDE.md              # định tuyến, thứ tự ưu tiên luật, quy ước
├── .active-product        # slug sản phẩm đang làm
├── .claude/skills/        # onboard, research, write-copy
├── rules/global.md        # luật chung G-xx
├── products/
│   ├── _template/         # khung 8 file cho sản phẩm mới
│   └── <slug>/            # hồ sơ riêng từng sản phẩm
└── outputs/
    ├── <slug>/            # copy .md + wireframe .html
    └── compare/           # so sánh nhiều sản phẩm
```

### Tầng điều khiển: `CLAUDE.md`
Agent đọc đầu tiên. Gồm bảng định tuyến (task nào dùng skill nào, đọc và ghi file nào), thứ tự ưu tiên khi luật mâu thuẫn, quy ước đặt mã và slug.

### Tầng quy trình: `.claude/skills/`
| Skill | Khi nào | Làm gì |
|---|---|---|
| `onboard` | Chưa có sản phẩm, thêm hoặc cập nhật sản phẩm | Hỏi 4 nhóm: sản phẩm, giọng, format, luật. Xong nhóm nào ghi file nhóm đó |
| `research` | Sau onboard | Tìm copy thật của đối thủ (web; Mobbin cho app quốc tế), rút luật `P-xx` và thuật ngữ |
| `write-copy` | Viết, sửa copy | Copy có đếm ký tự, wireframe HTML, chế độ so sánh, feedback loop, rà soát phản hồi |

### Tầng luật
- `rules/global.md`: luật chung `G-xx` cho mọi sản phẩm.
- `products/<slug>/rules.md`: luật riêng `P-xx`. Chỉ đè luật chung khi ghi rõ `Ghi đè G-xx` kèm lý do.
- Thứ tự ưu tiên: yêu cầu người dùng > `rules.md` > `voice`, `personas`, `format`, `glossary` > `rules/global.md`.
- Luật riêng lặp lại ở ≥2 sản phẩm thì được đề xuất nâng thành luật chung.

### Tầng dữ liệu sản phẩm: `products/<slug>/`
| File | Chứa gì |
|---|---|
| `product.md` | Sản phẩm là gì, nền tảng, màu chủ đạo, flow, đối thủ |
| `personas.md` | Nhóm người dùng `PS-xx`: chỉnh mức độ giải thích, không đổi giọng |
| `voice.md` | Xưng hô, giọng cố định, tone theo ngữ cảnh |
| `format.md` | Giới hạn ký tự, định dạng tiền/ngày, ngôn ngữ |
| `rules.md` | Luật riêng `P-xx` |
| `glossary.md` | Thuật ngữ nên dùng / không dùng |
| `research.md` | Copy đối thủ trích nguyên văn kèm link, làm nguồn cho luật |
| `feedback.md` | Log mỗi lần sửa copy và cách xử lý |

### Tầng kết quả: `outputs/`
- `outputs/<slug>/`: mỗi màn một file `.md` (bảng copy, số ký tự, luật áp dụng) và một file `.html` (wireframe low-fi).
- `outputs/compare/`: bảng so sánh `.md` và wireframe `.html` đặt các sản phẩm cạnh nhau.

## Demo trong repo

| Sản phẩm | Đã làm |
|---|---|
| Haravan | Onboard, research 5 đối thủ (7 luật), màn đăng ký, màn thanh toán thất bại, 1 phản hồi |
| Grab | Onboard, research 5 sản phẩm gồm Mobbin (6 luật), màn thanh toán thất bại |
| So sánh | `outputs/compare/thanh-toan-that-bai.*`: cùng màn cho 2 sản phẩm, khác biệt chỉ ra từ luật nào |

Luật G-14 được nâng từ glossary của cả 2 sản phẩm lên luật chung.

## Dọn về khung sạch

```
git rm -r products/haravan products/grab outputs/haravan outputs/grab outputs/compare .active-product
git commit -m "Dọn data demo"
```
