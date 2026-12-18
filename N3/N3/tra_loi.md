# Báo cáo bài N3

| Quy tắc | Bộ chọn | Số phần tử khớp | Lý do không dùng bộ chọn rộng hơn |
|---|---|---:|---|
| Tiêu đề chung | `h1, h2` | 4 | Chỉ gom đúng hai loại tiêu đề cần cùng phông và màu; không dùng `*` hay `body` để tránh thay đổi chữ của toàn trang. |
| Mốc giờ cấp 1 | `.schedule > li` | 4 | Chọn con trực tiếp của danh sách lịch, nên không tác động mục cấp 2 hay hai danh sách giải thưởng/lưu ý. |
| Các trận cấp 2 | `.schedule > li > ul > li` | 4 | Chọn đúng mục `li` nằm trong danh sách con của mục lịch cấp 1; không dùng `li` hay `.schedule li` rộng hơn có thể chạm danh sách khác. |
