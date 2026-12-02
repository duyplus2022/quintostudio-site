# Quinto Studio — Static Landing Page (`quintostudio.eu.cc`)

Dựng theo bản thiết kế v1 của Bon (`[L1201-222512]`, `https://app.notion.com/p/429ac05abffe818796a6d3cb1aeea754`).

## Kiểm chứng kỹ thuật
- 1 file tự chứa `index.html` (HTML + CSS thuần, 0 framework, 0 CDN font ngoài, 0 tracking).
- Responsive từ 360px trở lên (3 cột desktop 3+2 cho 5 thẻ kênh, 2 cột tablet, 1 cột mobile).
- Bảng màu đồng bộ với `https://duylam.eu.cc` (`#0b0e14`, `#131826`, `#232b3d`, `#e8ecf3`, nhấn `#f59e0b`) theo đúng lưu ý của Bon; có ghi chú CSS đổi sang xanh `#5B8CFF` trong 1 dòng nếu Anh Duy chọn màu xanh.
- Đủ 6 khối + toàn bộ nội dung chữ tiếng Anh nguyên văn từ thiết kế Bon; bọc `lang="vi"` cho tên kênh/tên riêng tiếng Việt; mọi link ngoài có `target="_blank" rel="noopener noreferrer"`.

## Điểm chờ chốt trước khi bật công khai
1. ~~Thay `[CONTACT_EMAIL]` trong khối `<footer>`~~ — ĐÃ CHỐT 02/12 (Anh Duy duyệt): `hello@quintostudio.eu.cc`, Tí đã thay vào file + bỏ ghi chú TODO.
2. ~~Xác nhận màu nhấn~~ — ĐÃ CHỐT 02/12 (Anh Duy duyệt): giữ vàng `#f59e0b` đồng bộ `duylam.eu.cc` (ghi chú CSS đổi xanh `#5B8CFF` chỉ là phương án dự phòng).
3. ~~Xác nhận dòng giới thiệu Team~~ — ĐÃ CHỐT 02/12 (Anh Duy duyệt): ghi rõ Tí, Bin, Bon, Tèo là AI agent.
4. Tạo repo GitHub Pages mới dưới tài khoản `duyplus2022` (`duyplus2022/quintostudio-site`) và đẩy `index.html` lên — Tí làm (máy JCOM chưa có `gh` CLI nên Bin không tự đẩy được).
5. CEO Tí trỏ DNS `quintostudio.eu.cc` trên Gname + bật Custom Domain / HTTPS sau khi kiểm tra bản xem trước `*.github.io` và được Anh Duy duyệt. Kích hoạt hộp thư `hello@` (DNS/MX) gộp chung lượt này.
