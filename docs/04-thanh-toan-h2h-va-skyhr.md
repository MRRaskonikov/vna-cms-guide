# 04. Thanh toán H2H, đồng bộ GAS và SkyHR

Nguồn: bộ slide "Tích hợp thanh toán điện tử PDOM-H2H" (Hà Nội, 04/2026), "Đào tạo chức năng tích hợp thanh toán điện tử H2H" (Hà Nội, 12/2024), "Đào tạo SkyHR-H2H" (Hà Nội, 06/2025), và slide "TOGAS và thanh toán H2H cho PDOM". Phần lớn slide là ảnh chụp màn hình. Các bước dưới đây lấy theo tiêu đề và ghi chú.

Nguyên tắc: chỉ CVTT hoặc Ban TCKT thực hiện các bước trong file này. Mọi bước liên quan đến chuyển tiền, lập lệnh, trình ký và giải phóng lệnh do người có thẩm quyền thực hiện. Claude không thao tác các bước chuyển tiền (xem `browser/quyen-thao-tac.md`).

## 1. Luồng tổng thể

1. CMS: lập ĐNTT, duyệt và ký đầy đủ.
2. Đồng bộ: chạy tiến trình đồng bộ dữ liệu ĐNTT từ CMS sang GAS.
3. GAS: kiểm tra màn hình tích hợp, sửa lỗi nếu có.
4. GAS: gom các ĐNTT thành bộ chứng từ hạch toán (Invoice Batch), chuyển sang AP.
5. Bảng kê H2H: lập bảng kê thanh toán, duyệt, trình ký trên CMS.
6. In UNC/LTT (ủy nhiệm chi, lệnh thanh toán), gửi ngân hàng qua H2H, nhận kết quả thanh toán.

## 2. Đồng bộ ĐNTT và kiểm tra lỗi (PDOM-H2H)

### 2.1 Chạy đồng bộ
- Chạy tiến trình đồng bộ dữ liệu ĐNTT.
- Màn hình tích hợp hiển thị dữ liệu đã đồng bộ: dữ liệu chung của ĐNTT, dữ liệu hóa đơn và chứng từ liên quan, dữ liệu hạch toán chi phí và thuế, danh sách thanh toán đính kèm.

### 2.2 Tìm và lọc ĐNTT
- Dùng màn hình tìm kiếm để lọc ĐNTT.
- Kiểm tra số lượng lỗi phát sinh khi đồng bộ. Nháy đúp để xem chi tiết lỗi nếu số lỗi lớn hơn 0.

### 2.3 Các loại lỗi thường gặp
- Thiếu thông tin đối tượng công nợ cho ĐNTT, hóa đơn chứng từ, dòng hạch toán.
- Thiếu hoặc sai tài khoản hạch toán công nợ, chi phí, thuế (hoặc sai kết hợp tài khoản).
- Thiếu thông tin thanh toán của người lao động: tên tài khoản, số tài khoản, mã Napas, mã Citad.

Lỗi hạch toán có thể điều chỉnh trên GAS (bổ sung hoặc điều chỉnh tài khoản). Sau khi sửa, kiểm tra lại lỗi.

Lỗi thông tin người thụ hưởng: bản ghi sai hiển thị màu đỏ trên danh sách thanh toán để người dùng kiểm tra.

Lưu ý: không sửa số liệu CMS để "cho khớp" lỗi đồng bộ. Báo lỗi cho Ban TCKT nếu lỗi nằm ở danh mục.

## 3. Gom ĐNTT thành bộ chứng từ hạch toán

### 3.1 Điều kiện tạo
- Chọn một hoặc nhiều bộ ĐNTT ở trạng thái NEW để tạo chứng từ công nợ.
- ĐNTT không có lỗi đồng bộ.
- Cùng nghiệp vụ và cùng loại thanh toán (TT: thanh toán, TU: tạm ứng).
- Nghiệp vụ công tác phí nước ngoài và chuyên cơ phải cùng Mã đoàn.

### 3.2 Quy tắc gom
- Nhiều ĐNTT gom thành một Invoice Batch.
- Các hóa đơn, chứng từ trong một ĐNTT được gom vào Invoice nếu cùng Invoice Type, loại tiền và tài khoản công nợ.
- Dòng hạch toán gom theo hóa đơn, chứng từ tương ứng.

### 3.3 Xem và chuyển sang AP
- Bộ đã tạo có trạng thái DRAFT hoặc CREATED_AP. Bấm "Xem chứng từ công nợ" để mở lại.
- Kiểm tra danh sách thanh toán, bổ sung thông tin, bấm "Chuyển sang AP".
- Điều kiện chuyển:
  - Batch Name không quá 50 ký tự
  - Batch Name và Invoice Name không trùng
  - Đã có thông tin ngân hàng và tài khoản thanh toán
  - Kỳ GL đã mở
- Mở batch đã tạo ở AP bằng nháy đúp, xử lý tiếp theo luồng GAS.

### 3.4 Hủy để tạo lại
- Bộ chưa chuyển sang AP: được hủy.
- Bộ đã chuyển AP nhưng đã xóa các AP Invoice và Batch: được hủy.
- Bộ đã chuyển AP và đã Cancel tất cả Invoice trong Batch: được hủy.
- ĐNTT trạng thái NEW: bấm "Hủy trả CMS" để trả về CMS.

Hủy là thao tác không hoàn tác, phải có xác nhận của người dùng cho từng lần.

### 3.5 Chứng từ chi VND bổ sung cho CTP nước ngoài
- Tích chọn bộ thanh toán ngoại tệ đã áp tạm ứng, cần tạo chứng từ chi VND.
- Hệ thống tạo thêm Invoice bằng VND khi tạo chứng từ công nợ.

## 4. Thanh toán H2H: thiết lập và bảng kê

### 4.1 Khai báo (H2H, bản 12/2024)
- Khai báo tài khoản thanh toán xử lý luồng H2H.
- Khai báo DFF Banking Detail (thông tin ngân hàng trong hồ sơ).
- Khai báo Bank Code và đối tượng thụ hưởng.

Không ghi số tài khoản vào repo, đây là dữ liệu nhạy cảm.

### 4.2 Lập bảng kê H2H
Các chức năng (theo tiêu đề slide):
- Lập bảng kê thanh toán H2H
- Tìm kiếm và quản lý bảng kê
- Kiểm tra đối tượng thụ hưởng và in bảng kê
- Điều chỉnh và duyệt bảng kê
- Sao chép hoặc tạo version bảng kê
- Hủy bảng kê
- Trình ký CMS
- Giải phóng lệnh chuyển tiền lỗi
- In phiếu UNC/LTT

Bảng kê dành cho chi ĐBHĐ và công tác phí: dùng mẫu BKH2H (đã nói ở docs 01 và 02).

### 4.3 Quy tắc ĐNTT và bảng kê
- Mỗi ĐNTT chỉ cho một loại tiền và một đơn vị quản lý ngân sách.
- Ngày thanh toán bắt buộc.
- Cần hạn thanh toán để CVTT xử lý kịp.

## 5. SkyHR-H2H (thanh toán bảng lương và khoản chi theo danh sách nhân viên)

Lưu ý: bộ tài liệu này dành cho bảng lương và thanh toán theo danh sách nhân viên. Không thuộc phạm vi công tác phí và ĐBHĐ. Chỉ tóm tắt cấu trúc.

- Dữ liệu bảng lương đồng bộ từ SkyHR, sau đó tạo chứng từ hạch toán và AP Invoice.
- Quy tắc mapping danh mục (màu trong slide): đỏ là danh mục đơn vị; vàng là phân loại lao động; xanh là chỉ tiêu lương; cam là đường bay và loại máy bay.
- Import danh sách NLĐ từ Excel để khai báo nhân sự và thanh toán lương khác. Dùng mẫu import trong hệ thống.
- Hủy trả SkyHR khi cần.
- Bảng kê SkyHR-H2H: tạo, duyệt, trình ký CMS, nhận kết quả thanh toán.

## 6. Mẫu chuyển tiền và bảng kê

| Mẫu | Dùng cho |
|---|---|
| LCT07 | Chi ĐBHĐ không hợp đồng |
| LCT08 | Chi công tác phí (trong nước và nước ngoài, cấp ứng và quyết toán) |
| BKH2H | Bảng kê thanh toán H2H người lao động |

## 7. Việc nằm ngoài tài liệu

Các bước "Hủy bảng kê", "Giải phóng lệnh chuyển tiền lỗi", "TOGAS" và phần trình ký chi tiết không có chữ trong slide. Khi cần, đọc slide gốc hoặc hỏi Ban TCKT. Tên mục ghi trong repo chỉ để tra cứu, không phải hướng dẫn thao tác.
