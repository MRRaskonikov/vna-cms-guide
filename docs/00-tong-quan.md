# 00. Tổng quan CMS và phạm vi áp dụng từ 01/08/2026

## Hệ thống là gì

CMS là Phần mềm Quản lý hợp đồng của Tổng công ty (TCT), được quản lý và khai thác theo Quyết định 835/TCTHK-CNTT ngày 01/10/2023. Các phân hệ dùng để lập chứng từ, duyệt và thanh toán có trong bộ tài liệu này là:

- Quản lý chi không hợp đồng (chi ĐBHĐ, chi nghiệp vụ theo bảng kê)
- Quản lý công tác phí (trong nước, nước ngoài, chuyên cơ)
- Chứng từ: hóa đơn, đề nghị thanh toán (ĐNTT), bảng kê

Theo công văn 1163/TCTHK-TCKT ngày 21/07/2026, từ 01/08/2026 CMS được dùng để quản lý và kiểm soát thanh toán các khoản chi ĐBHĐ không có hợp đồng và chi công tác phí của cán bộ, người lao động (CB, NLĐ) toàn TCT. Hướng dẫn chính: công văn 1185/TCTHK-TCKT ngày 25/07/2026, kèm Phụ lục hướng dẫn cụ thể.

## Các hệ thống liên thông

| Hệ thống | Vai trò trong quy trình |
|---|---|
| SkyHR | Quản lý người lao động. Dữ liệu nhân sự và bảng lương đi vào CMS |
| BPM | Đăng ký và phê duyệt kế hoạch công tác (KHCT) trong nước |
| CMS (Web và app) | Khai báo hành trình, lập hóa đơn, ĐNQT, ĐNTT, bảng kê, duyệt, ký |
| Misa Inbot / Misabot | Nguồn hóa đơn điện tử đầu vào. CMS lấy hóa đơn và file PDF/XML từ đây |
| Bravo 10 (app di động) | Check-in hành trình thực tế, khai báo bổ sung, tạo nhanh ĐNQT |
| GAS / GAS-AP | Hạch toán, công nợ nhà cung cấp, lập lệnh chuyển tiền |
| H2H | Chuyển tiền điện tử từ bảng kê, nhận kết quả thanh toán |

## Truy cập

- Địa chỉ CMS: cms.vietnamairlines.com. Đăng nhập bằng tài khoản SkyOffice VNA.
- Lần đăng nhập đầu tiên trên thiết bị mới, hệ thống xác nhận thiết bị. Từ thiết bị thứ hai, người dùng phải xác nhận yêu cầu.
- Hướng dẫn trong màn hình: bấm F1 ngay tại bước đang nhập liệu.
- Hướng dẫn trên E-learning của TCT: Thư viện, thư mục Tài chính.
- Tài liệu SharePoint: đường dẫn nằm trong công văn 1185 (mục III.1). Chỉ người có quyền truy cập được.
- Hướng dẫn chung của phần mềm (bản Bravo): đường dẫn có trong slide đào tạo.

Các layout (giao diện) thường gặp:

| Layout | Dùng cho |
|---|---|
| 01_Contract_Management | Chi không hợp đồng, chi ĐBHĐ và bảng kê |
| 08_PDOM | Công tác phí trong nước và nước ngoài |
| 01A_Contract_Payment | Nhận bộ chứng từ thanh toán, xác nhận ĐNTT |

## Vai trò

| Vai trò | Việc chính |
|---|---|
| CB, NLĐ đi công tác | Lập KHCT, check-in hành trình, khai hóa đơn thực tế, lập đề nghị quyết toán (ĐNQT) |
| Cán bộ hành chính (CBHC, bộ phận hành chính CQ/ĐV) | Kiểm tra hành trình, xác nhận ĐNQT, tạo hóa đơn tự động, lập ĐNTT của đơn vị |
| Lãnh đạo CQ/ĐV (LĐ) | Phê duyệt KHCT, ĐNQT, ĐNTT. Ký số file đính kèm. Thiết lập quy trình ký duyệt |
| Chuyên viên thanh toán (CVTT, bộ phận TCKT hoặc VPTCT) | Thẩm định ĐNQT, tạo phiếu cấp ứng và phiếu quyết toán, lập và duyệt ĐNTT, nhận chứng từ |
| Ban Tài chính Kế toán (Ban TCKT) | Danh mục dùng chung (master data), định mức, mã ngân sách, nhà cung cấp, mẫu chuyển tiền, báo cáo |
| Admin CMS tại CQ/ĐV | Gửi thông báo cho Ban CĐS&CN để thiết lập quy trình duyệt và khai báo người được chỉ định |
| Ban CĐS&CN | Quản lý người dùng và quyền truy cập |
| Trưởng đoàn hoặc người được ủy quyền | Đoàn công tác nước ngoài: lập KHCT, dự trù, xác nhận hành trình, ĐNQT |
| Chi nhánh nước ngoài | Dự trù và chi thay TCT cho công tác chuyên cơ |
| Ban chuyên môn | Hóa đơn theo báo giá cho công tác chuyên cơ |

## Nguyên tắc chung

Các nguyên tắc sau được nêu trong công văn 1185 và phụ lục:

1. Mỗi người đi công tác là một dòng chi phí trên hóa đơn. Hệ thống tạo dòng này tự động.
2. Chi vượt định mức hoặc vượt kế hoạch phải có văn bản giải trình hoặc văn bản phê duyệt của cấp có thẩm quyền, đính kèm hồ sơ.
3. Nhà cung cấp trên hóa đơn phải chọn từ danh mục. Nhà cung cấp mới phải cập nhật tên và mã số thuế (nếu là hóa đơn VAT trong nước). Xem `docs/07` về ai tạo mới.
4. Chi phúc lợi (nghỉ mát, hiếu hỉ, sinh nhật) không bắt buộc quản lý trên CMS. Đơn vị được khuyến khích dùng CMS để lưu hồ sơ.
5. Đơn vị có thể xây dựng quy trình riêng, nhưng phải báo cáo Ban TCKT và được Kế toán trưởng phê duyệt.
6. Chứng từ gốc của công tác phí nước ngoài: đoàn bàn giao cho bộ phận thanh toán (nếu có) trong 3 ngày làm việc kể từ thời điểm phê duyệt ĐNQT.
7. Mỗi ĐNTT chỉ dùng cho một loại tiền và một đơn vị quản lý ngân sách.

## Mã dùng chung

| Mã | Ý nghĩa |
|---|---|
| M5 | Ngân sách công tác phí trong nước |
| M6 | Ngân sách công tác phí nước ngoài |
| M7 | Ngân sách công tác phí đào tạo |
| B.6.1.1 | Ví dụ mã KHNS: Điện thoại (cố định, di động, fax) |
| LCT07 | Mẫu chuyển tiền: chi ĐBHĐ không hợp đồng |
| LCT08 | Mẫu chuyển tiền: chi công tác phí |
| BKH2H | Mẫu bảng kê: bảng kê thanh toán H2H người lao động |
| Thanh toán CTP trong nước | NCC cố định cho hóa đơn công tác phí trong nước |
| Thanh toán CTP Nước ngoài | NCC cố định cho hóa đơn công tác phí nước ngoài khi không có cấp ứng |
| Thanh toán thông tin liên lạc | NCC cho chi điện thoại theo định mức |
| Bảng kê chi tiết đính kèm | NCC cho chi khác phải có bảng kê đính kèm |

## Văn bản nền

Theo phần căn cứ của công văn 1185:

- Quyết định 797/QĐ-TCTHK-QĐ ngày 20/09/2023: quản lý chữ ký số, chữ ký điện tử trong hệ thống CMS
- Hướng dẫn 1359/TCTHK-TCKT ngày 05/10/2023: lưu trữ hồ sơ, chứng từ kế toán khi triển khai CMS
- Hướng dẫn 1360/TCTHK-TCKT ngày 05/10/2023: kiểm soát thanh toán trên CMS
- Quyết định 01/QĐ-HĐQT/TCTHK ngày 01/01/2026: quy định công tác phí trong nước (Điều 4.1, 6.2.a, 12.2)
- Quyết định 1069/QĐ-HĐQT/TCTHK ngày 30/06/2026: quy định công tác phí nước ngoài (Điều 5.2)
- Công văn 1160/TCTHK-TCKT ngày 21/07/2026 (Kế toán trưởng): hướng dẫn chế độ công tác phí trong nước
- Công văn 798/TCTHK-TCKT ngày 21/05/2026: hạch toán chi phí phục vụ chuyến bay chuyên cơ
- Công văn 1336/TCTHK-TCKT ngày 31/08/2021: lưu trữ chứng từ kế toán
- Hướng dẫn 1298/TCKT-TCTHK ngày 13/08/2025: lưu trữ chứng từ thanh toán H2H

Lưu ý: nội dung định mức (mức tiền, số ngày, tỷ lệ) nằm trong các quyết định trên, không có trong bộ tài liệu này. Khi cần số liệu cụ thể, hỏi người dùng hoặc Ban TCKT.
