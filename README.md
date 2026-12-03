# VNA CMS (PDOM): tài liệu nghiệp vụ và chỉ dẫn cho Claude

Repo này tập hợp hướng dẫn nghiệp vụ của hệ thống CMS (Phần mềm Quản lý hợp đồng của Tổng công ty Hàng không Việt Nam) cho các phân hệ:

- Chi đảm bảo hoạt động (ĐBHĐ) không có hợp đồng, bao gồm chi theo bảng kê
- Công tác phí trong nước, công tác phí nước ngoài và công tác phí chuyên cơ
- Thanh toán điện tử H2H và đồng bộ với SkyHR, GAS

Mục đích: để Claude đọc hiểu quy trình trước khi làm việc, biết bước nào được tự làm, bước nào phải hỏi lại, và có thể thao tác trên trình duyệt (qua tiện ích Claude in Chrome hoặc trình duyệt tích hợp) khi người dùng cho phép.

## Bắt đầu nhanh

1. Mở Chrome, tự đăng nhập CMS, chọn layout. Mở Claude ở side panel.
2. Gõ một lệnh tắt, ví dụ:
   - `CMS KT ĐNQT CC2026-0016`
   - `CMS ĐBHĐ điện thoại tháng 11` (kèm file bảng kê)
   - `CMS tiếp` (nối tiếp việc đang dở)
3. Claude hỏi, đưa kế hoạch, chờ bạn trả lời `ok`, rồi dừng trước Lưu, Duyệt, Ký.

Danh sách lệnh đầy đủ: `lenh-nhanh.md`. Việc đang dở: `nhat-ky/viec-dang-lam.md`.

Nếu Claude chưa nhận ra repo, thêm vào đầu tin nhắn: "Đọc repo MRRaskonikov/vna-cms-guide".

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `CLAUDE.md` | Chỉ dẫn cho Claude: đọc gì trước, được tự làm gì, phải hỏi gì, không được làm gì |
| `docs/` | Nghiệp vụ theo từng quy trình, thuật ngữ, lỗi thường gặp |
| `browser/` | Bản đồ menu, bảng phân quyền thao tác, quy trình thao tác từng việc |
| `nguon/` | Danh mục tài liệu gốc đã đọc, tài liệu chưa đọc, tài liệu không đưa vào repo |
| `lenh-nhanh.md` | Lệnh tắt cho các việc thường làm và cách trả lời nhanh |
| `nhat-ky/viec-dang-lam.md` | Việc đang dở và việc đã xong, để nối tiếp giữa các cuộc chat |

## Cách dùng

1. Cho Claude truy cập repo (kết nối GitHub trong Claude hoặc clone về máy).
2. Đăng nhập CMS bằng tài khoản của chính bạn. Claude không nhập mật khẩu.
3. Giao việc cụ thể, ví dụ: "Kiểm tra đề nghị quyết toán CTP trong nước của đoàn X" hoặc "Lập hóa đơn ĐBHĐ từ bảng kê tháng 11".
4. Claude đọc `CLAUDE.md` và file nghiệp vụ liên quan, rồi liệt kê kế hoạch. Trước mỗi bước có ảnh hưởng đến dữ liệu, Claude sẽ hỏi lại.

## Phạm vi và giới hạn

- Nội dung dựa trên công văn hướng dẫn số 1185/TCTHK-TCKT (ngày 25/07/2026), Phụ lục (trang 1 đến 10) và các bộ slide đào tạo. Hiệu lực từ 01/08/2026.
- Phần lớn slide là ảnh chụp màn hình. Nội dung chữ lấy từ chữ trên slide và ghi chú thuyết minh. Chi tiết chưa đọc (Phụ lục trang 11 đến 16, slide CTP nước ngoài dành cho NLĐ, một phần slide CTP trong nước) và chi tiết chưa có (mức định mức, tỷ giá) được liệt kê trong `nguon/danh-muc-tai-lieu.md`.
- Video hướng dẫn (.mp4) không đưa vào repo.
- Khi quy định thay đổi, cập nhật file liên quan và ghi ngày ở đầu file.

## Miễn trừ

- Đây là bản tóm tắt do cá nhân tổng hợp để hỗ trợ thao tác, **không phải văn bản chính thức** của Tổng công ty Hàng không Việt Nam. Khi có khác biệt, văn bản gốc và hướng dẫn của Ban TCKT được áp dụng.
- Repo không chứa văn bản gốc, dữ liệu giao dịch hay thông tin cá nhân.

## Không đưa vào repo

- Mật khẩu, tài khoản SkyOffice, OTP, mã PIN hoặc token chữ ký số
- Số tài khoản ngân hàng, số CCCD, số điện thoại và email cá nhân
- Mã QR hoặc chuỗi kết nối ứng dụng Bravo 10 (có trong bộ tài liệu, chỉ dành cho người dùng quét trên điện thoại)
- File gốc (.pdf, .pptx, .mp4, .rar)
