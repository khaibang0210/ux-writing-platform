# UX Writing Platform

Platform viết UX writing chạy trên Claude Code. Onboard sản phẩm một lần, sau đó nhờ viết copy mà không phải dặn lại.

## Dùng

1. Mở Claude Code trong thư mục repo.
2. Gõ bất kỳ yêu cầu nào. Nếu chưa có sản phẩm, platform tự dẫn vào onboarding.
3. Lệnh có sẵn:
   - `/onboard`: thêm hoặc cập nhật sản phẩm
   - `/research`: research sản phẩm tương tự, ra luật riêng
   - `/write-copy`: viết copy (vd `viết copy màn đăng ký`, `viết màn lỗi thanh toán cho cả 2 sản phẩm`)

## Cấu trúc

- `CLAUDE.md`: bảng định tuyến, agent đọc đầu tiên
- `rules/global.md`: luật chung mọi sản phẩm
- `products/<slug>/`: thông tin và luật riêng từng sản phẩm (`_template/` là khung)
- `.claude/skills/`: skill `onboard`, `research`, `write-copy`
- `outputs/`: copy đã viết
