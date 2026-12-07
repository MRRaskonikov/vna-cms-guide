# Việc đang làm trên CMS

Claude cập nhật file này khi bắt đầu, khi dừng giữa chừng và khi xong một việc, để cuộc chat sau nối tiếp được (lệnh `CMS tiếp`).

Quy tắc ghi:
- Chỉ ghi mã đoàn, số chứng từ, số quyết định, trạng thái, bước tiếp theo và những gì đã được người dùng chốt.
- Không ghi số tài khoản, CCCD, số điện thoại, email, mật khẩu, mã OTP.
- Không chép danh sách nhân sự. Ghi số lượng và nguồn (ví dụ "36 người theo QĐ 2096 số 1–36").
- Việc xong quá 30 ngày thì xóa khỏi mục Đã xong.

## Đang dở

### Lỗi Supplier Site trống trên ĐNTT lô CV4006/1226NG (CNJP, NCC AGP Corporation)
- Bắt đầu: 07/12/2026. ĐNTT ngày 07/12/26, JPY, hóa đơn 261190000017 ngày 30/11/26, HĐ NGO4006, phí điện mặt đất NGO tháng 11/2026
- Lỗi: header có Supplier Site 47605 (E-JI-PI), dòng hóa đơn để trống Supplier Site, báo "Invalid vendor site"
- Trạng thái: chưa xem được màn hình. Tab CMS của side panel đang ở CTP chuyên cơ, tài khoản khác với người lập ĐNTT
- Đã kiểm tra 07/12/2026: tài khoản trong tab side panel (Ban TCKT) chỉ thấy 5 hóa đơn tháng 12 ở 01A > 2.4, không thấy hóa đơn CNJP. ĐNTT trong ảnh chưa có Request No, tức chưa lưu, chỉ tồn tại trong phiên của người lập ở chi nhánh
- Đã kiểm tra danh mục NCC 07/12/2026: NCC 0000000955 đã có site GAS E-JI-PI, VENDOR SITE ID 47605, ORG ID 111, giống các NCC Nhật khác (Central Japan Intl Airport LAN-NGO cũng ORG 111). Không cần khai thêm hay map. Lỗi nằm ở dòng hóa đơn hoặc HĐ NGO4006 chưa gắn site
- 16:16 07/12/2026: người dùng đã chạy "Cập nhật dữ liệu Map NCC GAS" cho NCC 0000000955, kết quả "Đã thực hiện xong" (quy trình ghi ở P9)
- Bước tiếp theo (cập nhật): mở lại ĐNTT, chọn Supplier Site E-JI-PI (47605) cho dòng hóa đơn, kiểm tra hết lỗi, Lưu. Cũ: người dùng mở ĐNTT trong tab này; kiểm tra danh sách chọn ở ô Supplier Site của dòng. Có 47605 thì chọn (cần đồng ý), dừng trước Lưu. Không có thì site chưa gán cho NCC/đơn vị CNJP: khai báo site thuộc danh mục NCC, do Ban TCKT làm, Claude không tự khai

### Bổ sung 1 người vào KHCT CC2026-0020 (đoàn A4 đi Kazakhstan và Nga)
- Bắt đầu: 07/12/2026. Căn cứ: CV 1666/TCTHK-VP ngày 07/12/2026, đã được TGĐ phê duyệt: bổ sung 1 kỹ thuật VAECO từ danh sách dự bị lên chính thức theo QĐ 2096, thời gian 07–14/12/2026
- Trạng thái: chưa sửa được. Với tài khoản người lập, KHCT "Đã hoàn thiện" không mở được form, không có bước duyệt để trả lại
- Lưu ý: sáng 07/12/2026 form KHCT này từng mở ở chế độ sửa (có nút Lưu) với tài khoản của người dùng chính
- Bước tiếp theo: người dùng đăng nhập tài khoản đó (hoặc nhờ người có quyền trả lại), gõ `CMS tiếp`. Khi mở được: kiểm tra mã cán bộ người bổ sung (VAECO, có thể cần tạo mã KM theo P8), thêm 1 dòng (Số QĐCT 2096, ngày 01/12/26, ghi chú "Bổ sung theo CV 1666/TCTHK-VP"), đính kèm CV 1666, dừng trước Lưu

### Đồng bộ 2 dòng hợp đồng CNCN từ CMS PROD sang CMS UAT (cho FOXAI)
- Bắt đầu: 07/12/2026. Nguồn: mail "Missing Item Codes & CMS-FOXAI Sync Request" (yêu cầu của Chi nhánh Trung Quốc, giao qua trưởng phòng)
- Việc: FOXAI chưa có Item Code cho 2 dịch vụ khi đối soát hóa đơn ACCA. Hai dòng đã có trên CMS PROD:
  - HĐ A280-USD ICH: dòng GAS.164267 "PEK Telegraph", FLT, OT-667998, đơn giá 1,0000 USD
  - HĐ A280-CNY: dòng GAS.164267 "Departure Contrl System", FLT, SC-724010, đơn giá 0
- Đã chốt với người dùng: chiều sao chép là PROD sang UAT (FOXAI đọc từ UAT)
- Trạng thái: chưa làm. Tab CMS PROD bị đóng khi chuyển layout 01_Contract_Management; chưa đọc lại đủ các cột của 2 dòng trên PROD
- Bước tiếp theo: (1) đọc lại 2 dòng trên PROD, đủ mọi cột (Budget Category, Quantity, VAT, Aircraft, Flight...); (2) người dùng tự đăng nhập CMS UAT và cho địa chỉ UAT; (3) mở 2 hợp đồng trên UAT, đưa kế hoạch, chờ đồng ý, thêm dòng, dừng trước Lưu; (4) báo lại trong luồng mail khi người dùng cho phép

## Đã xong

### KHCT chuyên cơ: Đoàn khách A4 đi Kazakhstan và Nga (CC2026-0020)
- Lập ngày 04/12/2026 bởi tài khoản người được ủy quyền, trạng thái Đã hoàn thiện (kiểm tra lại 07/12/2026)
- Căn cứ: QĐ 2096 (bản mới) và QĐ 2097, ngày 01/12/2026
- Danh sách đoàn: 31 dòng (gồm Trưởng đoàn theo QĐ 2097). So với QĐ 2096 mục chính thức: không nhập Chi nhánh Nga (7), không nhập tổ bay và kỹ thuật tàu dự bị B787 (6); 1 người đi thay lấy từ danh sách dự bị, có ghi chú "Thay ..."
- 2 người chưa có mã được tạo mã mới KM00101, KM00102 (xem docs/03 mục C2)
- Cần người dùng kiểm tra: dòng mã KM00102 đang ghi Bộ phận SkyHR VAE và Đơn vị TCKT, trong khi QĐ 2096 ghi người này thuộc Công ty VIAGS (thường là VAG)
- Ngày dự kiến trên KHCT 08/12–13/12/2026, QĐ ghi 07/12–14/12/2026 (theo thực tế)
