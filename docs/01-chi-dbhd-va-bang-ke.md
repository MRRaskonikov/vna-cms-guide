# 01. Chi ĐBHĐ không hợp đồng và chi theo bảng kê

Nguồn: công văn 1185 (mục I, II.1), Phụ lục (mục I), slide "Hướng dẫn Đề nghị thanh toán chi theo bảng kê (ĐBHĐ/PCNV) dành cho cán bộ hành chính", và slide "Hóa đơn nhà cung cấp, tạo hóa đơn từ Misabot".

## Phạm vi

- Chi ĐBHĐ theo định mức TCT quy định (điện thoại, công tác phí khoán cho đội xe, ...)
- Chi nghiệp vụ theo bảng kê (sale visit, nhuận bút, giảng dạy, ...)
- Các khoản chi đảm bảo hoạt động khác (có hóa đơn hoặc chứng từ thực tế)
- Chi cho nhà cung cấp có hợp đồng và không có hợp đồng: quy trình kiểm soát giữ như hiện tại

## Trách nhiệm

| Bên | Việc |
|---|---|
| LĐ CQ/ĐV | Chỉ đạo, phân công, phê duyệt ĐNTT (cả chi cho NCC và chi cho NLĐ). Quyết định quy trình ký duyệt của đơn vị |
| Bộ phận hành chính được giao | Tập hợp hóa đơn, chứng từ, cập nhật dữ liệu trên CMS, lập ĐNTT |
| Bộ phận kế toán thanh toán | Kiểm tra pháp lý, hạch toán, kiểm soát ngân sách, chuyển tiền |
| Khối Cơ quan TCT | Bộ phận theo dõi thanh toán là VPTCT, ĐNTT gửi về đây để xử lý |

Hồ sơ thanh toán được luân chuyển và lưu theo Hướng dẫn 1359/TCTHK-TCKT (xem `docs/05`).

## Bước 1: Khai báo hóa đơn chi ĐBHĐ

Đường dẫn: Layout 01_Contract_Management, Quản lý chi không hợp đồng (Chi ĐBHĐ/Chi nghiệp vụ theo bảng kê), 2. Hóa đơn chi ĐBHĐ/Chi NV theo bảng kê. Bấm Thêm mới (F2, hoặc Dữ liệu, hoặc chuột phải).

Thông tin chung:
- Ngày hóa đơn và số hóa đơn
- Loại hóa đơn: Standard (hóa đơn thông thường)
- Nhà cung cấp:
  - Điện thoại theo định mức: "Thanh toán thông tin liên lạc"
  - Chi khác, cần bảng kê đính kèm: "Bảng kê chi tiết đính kèm"
  - Chi khác có NCC cụ thể: chọn NCC trong danh mục đối tượng
- CQ/ĐV thực hiện: đơn vị phát sinh chi theo bảng kê
- Điền đủ các trường còn lại trên màn hình

## Bước 2a: Chi theo định mức có chức danh nhận hàng tháng

Áp dụng cho chi phí xác định được định mức và chức danh nhận hàng tháng, ví dụ thông tin liên lạc hoặc khoán công tác phí cho đội xe.

1. Chọn KHNS đúng với nội dung chi (ví dụ B.6.1.1 cho điện thoại). Mã KHNS do Ban TCKT quản lý.
2. Ở thanh bên trái, mục 1. Công cụ, chọn "Lấy dữ liệu chi đảm bảo hoạt động". Hệ thống tự lấy: danh sách người được hưởng, nội dung chi, mức theo định mức, tổng tiền.
3. Kiểm tra tab "Chi tiết chi phí" (hoặc "Chi tiết bảng kê"): đối tượng, số tiền.
4. Nếu cần bỏ người không thuộc đối tượng trong tháng: chọn dòng, bấm chuột phải, "Xóa dòng đang chọn". Sau đó chọn "Cập nhật dữ liệu hóa đơn" để tổng tiền khớp với bảng kê.

Nếu cần định mức chưa có trong danh mục, CQ/ĐV gửi quy định liên quan cho Ban TCKT để khai báo định mức và mã KHNS tương ứng.

## Bước 2b: Chi có định mức nhưng không cố định chức danh

Ví dụ: tiền sinh nhật, thăm hỏi.

1. Vào tab "Chi tiết chi phí", nhập tên NLĐ và loại chi.
2. Chọn "Cập nhật dữ liệu hóa đơn" để tổng tiền cập nhật.
3. Bổ sung thông tin còn thiếu.

## Bước 2c: Chi khác theo bảng kê

Với các hóa đơn như sale visit, tiếp khách: lập hóa đơn theo quy trình chuẩn. Sau đó, tại tab bảng kê, nhập người nhận tiền cho từng hóa đơn.

## Bước 3: Hóa đơn NCC từ Misabot (VAT)

Đường dẫn: Menu, Tổng hợp, "Tạo chứng từ với dữ liệu hóa đơn điện tử đầu vào".

1. Điều kiện lọc: Loại hóa đơn "Hóa đơn chi ĐBHĐ"; Nhân viên thanh toán (tên NLĐ chi trả hóa đơn); phân bổ chiết khấu nếu có (theo tỷ lệ giá trị từng mặt hàng, hoặc theo giá trị mặt hàng lớn nhất); tích "Gộp HHDV" nếu muốn gộp nhiều dòng thành một.
2. Từ Từ ngày đến Đến ngày, có thể thêm MST người bán, số hóa đơn, nguồn ngân sách để thu hẹp.
3. Bấm "Bắt đầu thực hiện".
4. Chọn các hóa đơn muốn lấy (có thể chọn nhiều hóa đơn cùng nội dung).
5. Điền Mã đối tượng (NCC đã có trên QLHĐ) và Mã vật tư (từ danh mục vật tư).
6. Bấm "Tạo chứng từ".
7. Kiểm tra danh sách hóa đơn đã lấy về.

Kiểm tra hóa đơn vừa tạo:
- Chọn hóa đơn, mở (F3 để sửa), kiểm tra và bổ sung thông tin thiếu hoặc sai.
- Tab "Chi tiết chi phí": nhập người chi trả hóa đơn.
- Tổng tiền tab "Chi tiết chi phí" phải khớp tổng tiền hóa đơn.
- Lưu.

Lấy file đính kèm:
1. Chỉ làm khi dữ liệu hóa đơn đã khớp với Misabot.
2. Chọn hóa đơn, bấm "Lấy file đính kèm từ Misabot", "Bắt đầu thực hiện".
3. Kiểm tra tab "Tài liệu đính kèm". Mở "File đính kèm" để xem PDF và XML.

## Bước 4: Đề nghị thanh toán (ĐNTT) chi ĐBHĐ

Đường dẫn trong slide: Quản lý công tác phí, Chứng từ, Đề nghị thanh toán. Thêm mới ĐNTT.

Trường cần điền:
- Ngày thanh toán (bắt buộc)
- Mã NCC: để trống lúc đầu, chọn lại sau khi đã lấy hóa đơn ("Thanh toán thông tin liên lạc" hoặc "Bảng kê chi tiết đính kèm")
- Loại tiền: VND
- Mã CQĐV quản lý ngân sách, Mã CQĐV thực hiện, Mã CQĐV thanh toán
- Chuyên viên thanh toán
- Mẫu chuyển tiền: LCT07 (chi ĐBHĐ không hợp đồng)
- Mẫu bảng kê: BKH2H (BKTT H2H người lao động)
- Hạn thanh toán

Lấy dữ liệu:
- Công cụ, "Lấy hóa đơn cần thanh toán": tích hóa đơn, bấm Close hoặc Esc.
- Nếu nhiều hóa đơn cùng một lô hoặc số công văn: Công cụ, "Lấy hóa đơn theo Lô thanh toán".
- Ngày lập ĐNTT phải sau ngày lập hóa đơn (xem `docs/07`, mục về ngày chứng từ).

Kiểm tra:
- Tab "Chi tiết bảng kê": xem chi phí theo từng cá nhân.
- Nếu hệ thống báo số tiền chi tiết hóa đơn chưa khớp bảng kê: kiểm tra lại các hóa đơn đã tích, đảm bảo đã lấy đủ.
- Bấm đúp "Đối chiếu hóa đơn và bảng kê". "Đã khớp" là đạt. "Chênh lệch" phải rà lại hóa đơn và bổ sung.

Lưu: "Lưu và quay ra".

## Bước 5: Ký và duyệt

- Ký file đính kèm (tab "Tài liệu đính kèm"): NLĐ ký điện tử; LĐ CQ/ĐV ký số. Chọn loại chữ ký, kéo vị trí và kích thước chữ ký, bấm "Bắt đầu thực hiện".
- Duyệt chứng từ: chọn người duyệt cho bước tiếp theo, bấm "Bắt đầu thực hiện". Hệ thống áp quy trình duyệt đã cấu hình cho từng đơn vị. Có thể duyệt nhiều chứng từ cùng lúc.
- Theo dõi tiến trình duyệt trên màn hình chứng từ.

Lưu ý: việc ký và duyệt là thao tác không hoàn tác được, phải có xác nhận của người dùng cho từng lần (xem `browser/quyen-thao-tac.md`).

## Báo cáo

Menu, Báo cáo. Chọn báo cáo theo nhu cầu tra cứu.
