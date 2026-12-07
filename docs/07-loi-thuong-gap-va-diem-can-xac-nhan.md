# 07. Lỗi thường gặp và điểm cần xác nhận

Phần này dùng khi gặp lỗi trên hệ thống hoặc khi tài liệu mâu thuẫn. Nếu không có trong file này, dừng lại và hỏi người dùng, không đoán.

## A. Điểm cần xác nhận

Các điểm dưới đây có trong tài liệu nhưng chưa rõ hoặc chưa thống nhất. Trước khi áp dụng, hỏi Ban TCKT.

1. **Ngày lập ĐNTT/ĐNQT so với ngày hóa đơn.** Các slide ghi "phải sau ngày lập hóa đơn". Ghi chú của slide CTP trong nước ghi "lớn hơn hoặc bằng". Hai cách hiểu khác nhau khi cùng ngày. Tạm áp dụng cách chặt hơn ("sau") cho đến khi có xác nhận.

2. **Ai được tạo nhà cung cấp mới.** Phụ lục (phần công tác phí nước ngoài) yêu cầu liên hệ Ban TCKT để cập nhật tên NCC, MST. Slide hóa đơn VAT trong nước ghi bộ phận hành chính "kiểm tra kỹ và tạo mới nếu cần, tránh trùng NCC". Cần xác nhận quy định áp dụng cho đơn vị.

3. **Đường dẫn ĐNTT chi ĐBHĐ.** Slide ghi "Quản lý công tác phí, Chứng từ, Đề nghị thanh toán". Đường dẫn này nằm trong phân hệ công tác phí. Kiểm tra trên màn hình thực tế, không suy diễn theo tên layout.

4. **Tên đơn vị "Ban CĐS&CN".** Văn bản dùng tên viết tắt, không ghi đầy đủ trong bộ tài liệu. Đây là bộ phận quản lý người dùng và quyền truy cập.

5. **Bản văn bản.** Bản scan của công văn chính ghi số 1185/TCTHK-TCKT ngày 25/07/2026. Bản chữ ghi số trống. Dùng số 1185 khi trích dẫn, nhưng nên đối chiếu với bản đã ký.

6. **Định mức và tỷ giá.** Mức tiền, số ngày, tỷ giá không có trong bộ tài liệu. Tra quyết định công tác phí (01/QĐ-HĐQT/TCTHK, 1069/QĐ-HĐQT/TCTHK) hoặc hỏi Ban TCKT. Không tự tính số tiền định mức.

7. **Các mục không có chữ trong slide.** Gồm "Hủy bảng kê", "Giải phóng lệnh chuyển tiền lỗi", "TOGAS", "Trình ký CMS" (chi tiết). Cần xem màn hình thực tế hoặc hỏi.

## B. Lỗi thường gặp và cách xử lý

| Tình huống | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| "Chi tiết hóa đơn" chưa khớp "Bảng kê chi tiết" | Thiếu hóa đơn của đoàn (định mức, VAT hoặc chi khác) | Bấm đúp "Đối chiếu hóa đơn và bảng kê". Lấy bổ sung hóa đơn còn thiếu theo mã đoàn |
| Không lập được ĐNTT | Hóa đơn chưa ở trạng thái "Đã hoàn thiện" | Duyệt hóa đơn trước, sau đó lập ĐNTT |
| Không lấy được hóa đơn vào ĐNTT | Ngày ĐNTT không đúng so với ngày hóa đơn | Kiểm tra ngày (xem điểm A.1) |
| Không lấy được file đính kèm từ Misabot | Dữ liệu chưa khớp với Misabot | Đối chiếu Misabot trước, sau đó bấm "Lấy file đính kèm từ Misabot" |
| NCC trên hóa đơn không có trong danh mục | Chưa khai báo NCC | Xem điểm A.2. Không tự tạo nếu chưa rõ quy định |
| Hóa đơn tự động bị ghi đè | Hóa đơn tạo lại có thông tin trùng với hóa đơn đã có | Kiểm tra hóa đơn cũ trước khi tạo lại |
| Tổng tiền tab "Chi tiết chi phí" khác tổng hóa đơn | Chưa cập nhật lại tổng | Bấm "Cập nhật dữ liệu hóa đơn" sau khi sửa dòng |
| Có CBNV không được hưởng trong tháng | Danh sách lấy theo định mức có người không đủ điều kiện | Chọn dòng, chuột phải, "Xóa dòng đang chọn". Sau đó "Cập nhật dữ liệu hóa đơn" |
| Check-in không được | Không đến điểm check-in, GPS lỗi, hoặc app lỗi | Dùng "Checkin CT bổ sung" hoặc khai báo manual trên web. Bắt buộc đính kèm chứng từ |
| Đoàn có cấp ứng bằng nhiều loại tiền | Một ĐNTT chỉ cho một loại tiền | Lập hai ĐNTT, mỗi ĐNTT một loại tiền |
| Đoàn có cấp ứng bị gộp trong một ĐNTT | Vi phạm hướng dẫn | Tách thành ĐNTT riêng cho từng đoàn |
| Lỗi đồng bộ sang GAS: thiếu thông tin đối tượng, tài khoản, hoặc thông tin thanh toán NLĐ | Dữ liệu danh mục hoặc thông tin ngân hàng chưa đủ | Báo lỗi cho bộ phận có trách nhiệm. Chỉnh sửa trên GAS theo quyền. Không tự điền số tài khoản |
| ĐNQT bị lỗi do thiếu thông tin NCC của hóa đơn thực tế (nước ngoài) | NCC của hóa đơn thực tế chưa đủ | Xử lý tại tab "Nhập hóa đơn thực tế", phần "Lưu ý" |
| Không duyệt được ĐNQT, ĐNTT | Chưa thiết lập quy trình ký duyệt của đơn vị | Admin CMS gửi thông báo cho Ban CĐS&CN để thiết lập |
| Không tìm thấy mã cán bộ khi nhập danh sách đoàn (ghi nhận 07/12/2026) | Người thuộc công ty con (VAECO, VIAGS) hoặc ngoài TCT, chưa có mã KM trong Danh mục nhân viên | Không dừng cả việc, không bỏ người. Gom vào danh sách "cần tạo mã", khai báo vào Menu > Danh mục > Danh mục nhân viên (P8, mã KM tự sinh, số tài khoản do người dùng nhập), rồi nhập nốt. Đối chiếu đủ người trước khi báo xong (P7) |
| KHCT chuyên cơ đã "Đã hoàn thiện" cần bổ sung người (ghi nhận 07/12/2026) | Với tài khoản người lập: Mở (menu, thanh công cụ) không mở form; tab Duyệt chứng từ trống nên không có bước để Trả lại; menu chỉ có Thêm mới, Thêm bản sao mới, Mở, Đình chỉ | Không bấm Đình chỉ (là hủy chứng từ, không phải trả lại). Thử bằng tài khoản đã từng mở được form ở chế độ sửa, hoặc nhờ CVTT/Ban TCKT trả lại. Không tự tạo KHCT mới trùng chuyến |
| Nút Thêm mới bị khóa (màu xám), F2 không mở form, menu không có Thêm mới (ghi nhận 03/12/2026 ở KHCT chuyên cơ) | Tài khoản chưa được cấp quyền tạo chứng từ ở màn hình đó. Văn bản ủy quyền không tự mở quyền trên hệ thống | Admin CMS đề nghị Ban CĐS&CN cấp quyền, kèm văn bản ủy quyền và quyết định cử đi. Hoặc người có quyền tự đăng nhập để lập. Claude dừng, không tìm cách vượt quyền |
| ĐNTT báo "Supplier Site – Invalid vendor site", ô Supplier Site ở dòng hóa đơn để trống dù phần đầu ĐNTT đã có site (ghi nhận 07/12/2026, ĐNTT CNJP, NCC AGP Corporation) | Site GAS của NCC đã có trong danh mục nhưng dữ liệu map NCC GAS trên CMS chưa được cập nhật | Chạy P9: Danh mục đối tượng > mở NCC > nút "Cập nhật dữ liệu Map NCC GAS" trên thanh công cụ của form, chờ "Đã thực hiện xong". Sau đó quay lại ĐNTT, chọn lại Supplier Site cho dòng. Không tạo site mới, không sửa trường nào của NCC |

## C. Thông tin cần giữ kín

- Bộ tài liệu có số điện thoại và email cá nhân của đầu mối BRAVO và VNA ở slide cuối. Không đưa vào repo. Dùng slide gốc nếu cần.
- Mã QR trong file "QR VNA CMS PROD" là mã kết nối ứng dụng. Chỉ quét trên điện thoại của người dùng. Không sao chép vào repo, không gửi qua chat.
- Đường dẫn SharePoint trong công văn chỉ dành cho người có quyền truy cập.
