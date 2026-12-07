# Lệnh nhanh

Gõ một dòng theo mẫu dưới đây. Claude tự hiểu là phải đọc repo này, áp quy tắc trong `CLAUDE.md` và chạy quy trình tương ứng. Phần trong `[ ]` là thông tin bạn điền. Thiếu thông tin nào, Claude sẽ hỏi.

## Mở đầu và nối tiếp

| Gõ | Claude làm |
|---|---|
| `CMS: [việc cần làm]` | Đọc `CLAUDE.md` và file nghiệp vụ phù hợp, xem màn hình CMS, đưa kế hoạch |
| `CMS tiếp` | Đọc `nhat-ky/viec-dang-lam.md`, báo việc đang dở và đề xuất bước tiếp theo |
| `CMS xong` | Ghi kết quả vào nhật ký, chuyển việc sang mục Đã xong |
| `CMS cập nhật repo` | Sửa file liên quan với điều mới phát hiện, ghi ngày và nguồn, commit và push |

## Việc thường làm

| Gõ | Quy trình | Vai trò |
|---|---|---|
| `CMS KT ĐNQT [mã đoàn]` | P1: kiểm tra hành trình, đối chiếu KHCT, đề xuất duyệt hoặc trả lại | CBHC |
| `CMS HĐ từ ĐNQT [mã đoàn]` | P2: tạo hóa đơn quyết toán từ ĐNQT đã duyệt | CBHC |
| `CMS ĐNTT CTP [mã đoàn hoặc lô]` | P3: lập ĐNTT công tác phí trong nước | CBHC |
| `CMS ĐBHĐ [nội dung, tháng]` + file bảng kê | P4: lập hóa đơn ĐBHĐ từ bảng kê | CBHC |
| `CMS đối chiếu [số ĐNTT hoặc ĐNQT]` | P5: đối chiếu hóa đơn và bảng kê, chỉ đọc | Mọi vai trò |
| `CMS KT H2H [ngày hoặc số ĐNTT]` | P6: kiểm tra lỗi đồng bộ sang GAS, chỉ đọc | CVTT |
| `CMS KHCT chuyên cơ` + file QĐ cử đi | P7: lập KHCT đoàn chuyên cơ (tự kiểm tra ai chưa có mã, chuyển sang P8) | Người được giao lập KHCT |
| `CMS khách mời [tên, công ty]` | P8: khai báo người chưa có mã vào Danh mục nhân viên | Người lập KHCT |
| `CMS map NCC [mã hoặc tên NCC]` | P9: cập nhật dữ liệu Map NCC GAS khi ĐNTT báo Supplier Site trống | CVTT, người lập ĐNTT |
| `CMS hỏi [câu hỏi]` | Trả lời từ tài liệu trong repo, nêu nguồn, không thao tác | Mọi vai trò |

## Trả lời nhanh khi Claude hỏi

| Gõ | Nghĩa |
|---|---|
| `ok` hoặc `đồng ý` | Đồng ý kế hoạch hoặc bước Claude vừa nêu |
| `lưu` | Cho phép bấm Lưu sau khi đã xem màn hình |
| `duyệt [số chứng từ]` | Cho phép bấm Duyệt chứng từ đúng chứng từ đó. Mỗi chứng từ phải gõ riêng |
| `dừng` | Dừng ngay, không bấm thêm nút nào |
| `sửa: [nội dung]` | Đổi giá trị trong kế hoạch trước khi nhập |

Đăng nhập, OTP và ký số bạn luôn tự làm. Claude không có lệnh tắt nào cho các bước này.
