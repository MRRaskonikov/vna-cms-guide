# 02. Công tác phí trong nước (CTPTN)

Nguồn: Phụ lục (mục II), công văn 1185 (mục II.2.1), slide "Hướng dẫn đề nghị thanh toán công tác phí trong nước dành cho cán bộ hành chính", và slide "Đăng ký KHCT, check-in, ĐNQT trên app Bravo 10" (bộ dành cho NLĐ đi công tác). Phần mức tiền định mức không có trong bộ tài liệu, xem Quyết định 01/QĐ-HĐQT/TCTHK.

## Sơ đồ tổng thể

1. Ban TCKT khai báo danh mục (master data) phục vụ công tác phí.
2. CB, NLĐ đăng ký KHCT trên BPM, LĐ CQ/ĐV phê duyệt.
3. Trong chuyến đi, NLĐ check-in hành trình trên app Bravo 10 (hoặc khai báo bổ sung nếu không check-in được).
4. NLĐ lập ĐNQT (app để tạo nhanh, web để hoàn thiện).
5. CBHC kiểm tra hành trình và xác nhận ĐNQT. Nếu thiếu hoặc sai, trả lại.
6. CBHC tạo hóa đơn quyết toán tự động từ ĐNQT đã duyệt (3 loại hóa đơn).
7. CBHC lập ĐNTT, trình LĐ CQ/ĐV phê duyệt.
8. CVTT kiểm tra, thanh toán. Dữ liệu chuyển từ CMS sang GAS để hạch toán và lập lệnh chuyển tiền.
9. Hệ thống tổng hợp báo cáo cho NLĐ, bộ phận liên quan và Ban TCKT.

Trách nhiệm của LĐ CQ/ĐV: thiết lập quy trình ký duyệt hồ sơ thanh toán công tác phí trong nước tại đơn vị. Có thể chọn ký gộp theo bảng kê, nhưng ký riêng cho từng ĐNQT trước khi ký ĐNTT hoặc ký gộp (ký duyệt một lần cho nhiều ĐNQT trên ĐNTT).

## A. Người đi công tác (NLĐ)

### A1. Đăng ký KHCT trên BPM
- NLĐ lập KHCT trên BPM, khai báo hành trình (địa điểm, thời gian, nội dung công việc), trình LĐ phê duyệt.
- Video: "HDSD-Đăng ký kế hoạch CTP trong nước trên BPM".

### A2. Cài đặt app Bravo 10
- Tải "Bravo 10" từ App Store (iOS) hoặc Google Play (Android). Bật thông báo để nhận nhắc check-in.
- Lần đầu: chọn "Quét thông tin kết nối", quét mã QR do Ban TCKT hoặc đơn vị cung cấp. Đăng nhập bằng tài khoản SkyOffice.
- Lần đầu trên thiết bị, hệ thống xác nhận thiết bị, bấm "Quay lại" rồi đăng nhập lại.

Không ghi mã QR hoặc chuỗi kết nối vào repo.

### A3. Check-in realtime
Thao tác tại đầu sân bay đi và đến (nếu đi máy bay), hoặc tại điểm bắt đầu và kết thúc (nếu đi đường bộ):

1. Màn hình tổng quan, chọn "Checkin công tác". Thời gian tự cập nhật theo thực tế.
2. Kế hoạch công tác (KHCT): chọn KHCT đã phê duyệt trên BPM hoặc CMS có tên mình. Mã đoàn tự điền.
3. Sân bay hiện tại hoặc Tỉnh/Thành phố/Quốc gia: tìm theo mã hoặc tên, chọn đúng điểm check-in.
4. Chọn "Đi" hoặc "Đến" (điểm đi hoặc điểm đến của hành trình). Nhập chính xác để hệ thống tính công tác phí theo hành trình.
5. Đi đường bộ: nhập số km thực tế và đính kèm ảnh chụp Google Maps hoặc ứng dụng đặt xe có hiển thị khoảng cách.
6. Bấm "Checkin". Hệ thống báo thành công và tự cập nhật địa chỉ theo GPS.
7. Nếu có hóa đơn thực tế: vào "Chi tiết hóa đơn", chọn tài liệu trong máy, điền ngày hóa đơn, mẫu số và serial (ví dụ ký hiệu 1C26THK: mẫu số là 1, serial là C26THK), số hóa đơn, nhà cung cấp (tìm theo tên hoặc MST), dịch vụ, mã tiền tệ (VND với trong nước), thành tiền có thuế.
8. Ảnh chụp tại địa điểm công tác: dùng "Ảnh Check-in" để bổ sung.

Ví dụ nhiều chặng: check-in theo từng mốc hành trình. Hệ thống tự tổng hợp để quyết toán.

### A4. Kiểm tra dữ liệu check-in
Trên app: "Kiểm tra dữ liệu check in". Hệ thống hiển thị dữ liệu trong 30 ngày gần nhất với đoàn chưa quyết toán. Có thể lọc theo nhân viên trong đoàn, mã đoàn, khoảng thời gian.

### A5. Check-in bổ sung (manual)
Chỉ dùng khi không check-in realtime được, hoặc app gặp lỗi.
- Trên app: "Checkin CT bổ sung", chọn KHCT đủ điều kiện, chọn thời gian và nhập địa chỉ bằng text.
- Trên web: Quản lý công tác phí, Công tác phí trong nước, Hành trình (Manual), Trong nước. Thêm mới, điền thông tin chung, tab "Chi tiết hành trình" (cán bộ tự nhận từ tài khoản đăng nhập; thêm thành viên đoàn nếu có).
- Bắt buộc đính kèm chứng từ chứng minh thời gian và hành trình thực tế: boarding pass, giấy đi đường, vé, ảnh, v.v.
- Với KHCT theo tháng, từ 3 ngày công tác trở lên: check-in bổ sung theo từng ngày làm việc thực tế.

### A6. Lập ĐNQT
- Trên app: "Đề nghị quyết toán", chọn KHCT (đã kết thúc), "Áp dụng" để hệ thống tổng hợp chi phí theo hành trình, kiểm tra số tiền, "Tạo ĐNQT". Đây là bước tạo nhanh.
- Trên web: Quản lý công tác phí, CTP trong nước, Đề nghị quyết toán trong nước, Thêm mới. Ngày lập, số phiếu (tự động), Mã đoàn (tự tích hợp; nếu có nhiều đoàn thì chọn đúng mã). Hệ thống tự lấy chi phí theo định mức dựa trên hành trình. NLĐ kiểm tra và điền thông tin thực tế. Tab "Tài liệu đính kèm" để lưu hồ sơ.
- Sau khi gửi, NLĐ chờ CBHC duyệt. Duyệt ĐNQT: chọn "Duyệt chứng từ", "Bắt đầu thực hiện".

## B. Cán bộ hành chính (CBHC) tại CQ/ĐV

### B1. Nhận và kiểm tra ĐNQT
- Khi NLĐ duyệt xong ĐNQT của mình, CBHC nhận email thông báo. Vào CMS qua link trong email hoặc cms.vietnamairlines.com, đăng nhập SkyOffice.
- Layout 08_PDOM, CTP trong nước, Đề nghị quyết toán trong nước.
- Kiểm tra theo các tab:
  - "Tổng hợp": tổng chi phí của từng NLĐ cùng mã đoàn
  - "Chi tiết chi phí định mức": phụ cấp, lưu trú, tiền ăn, theo định mức
  - "Chi tiết chi phí thực tế": khoản chi theo chứng từ, hóa đơn
  - "Chi tiết hành trình": check-in, thời gian đi và về, điểm đi và điểm đến. Đối chiếu với KHCT và xem giải trình có hợp lý không
  - "Tài liệu đính kèm": hồ sơ, hóa đơn, chứng từ giải trình
  - "Mẫu in tài liệu PDOM": xem trước và in

### B2. Xác nhận hoặc trả lại
- ĐNQT đủ thông tin để tạo hóa đơn: CBHC duyệt để hoàn thiện.
- ĐNQT thiếu hoặc sai: trả lại để NLĐ sửa.
- MST của NCC không có trong danh mục: CBHC khai báo bổ sung để hoàn thiện ĐNQT, làm cơ sở tạo hóa đơn tự động. Xem `docs/07` về ai được tạo NCC mới.

### B3. Tạo hóa đơn quyết toán tự động
Đường dẫn: Menu, Thanh toán CTP, Tạo hóa đơn từ Đề nghị quyết toán.
1. Điều kiện lọc: Mã đoàn, Mã CQĐV quản lý NS, Mã CQĐV thực hiện, Mã CQĐV thanh toán.
2. Mã NS: M5 (công tác phí trong nước) hoặc M7 (công tác phí đào tạo).
3. Tích "Hóa đơn quyết toán" và "Hóa đơn MISA Inbot".
4. Bấm "Bắt đầu thực hiện".

Hệ thống tạo tối đa 3 loại hóa đơn. Hóa đơn ở trạng thái "Lập phiếu". Tìm tại Menu, Chứng từ, Hóa đơn CTP.

| Loại | Số hóa đơn | Nhà cung cấp | Ghi chú |
|---|---|---|---|
| Hóa đơn định mức | Số phiếu quyết toán + mã tiền tệ | "Thanh toán CTP trong nước" | Tổng hợp chi phí theo định mức |
| Hóa đơn VAT theo thực tế (nếu có) | Theo hóa đơn NLĐ khai (số, mẫu, serial) | Theo tên NCC trên hóa đơn | Tab Tổng hợp lấy dữ liệu từ Misa Inbot. Tải file bằng "Tải file hóa đơn Misa Inbot" |
| Chứng từ chi khác (nếu có) | Số phiếu quyết toán + mã tiền tệ + "KHAC" | "Thanh toán CTP trong nước" | Gộp các chứng từ thực tế không phải VAT (không hoàn thuế) |

Kiểm tra trước khi lập ĐNTT: kỳ phát sinh, mã ngân sách, số tiền. Mỗi loại hóa đơn kiểm tra tab "Tài liệu đính kèm" (đã kế thừa từ KHCT, ĐNQT, và giải trình của CBHC).

Nếu hóa đơn tự động trùng thông tin với hóa đơn đã có, hệ thống ghi đè hóa đơn cũ.

### B4. Duyệt hóa đơn
Chọn hóa đơn ở trạng thái "Lập phiếu", "Duyệt chứng từ", gửi cấp duyệt tiếp theo. Hóa đơn phải ở trạng thái "Đã hoàn thiện" mới lập được ĐNTT.

### B5. Lập ĐNTT của đơn vị
Đường dẫn: Quản lý công tác phí, Thanh toán CTP, Đề nghị thanh toán, Thêm mới.
- Ngày thanh toán (bắt buộc).
- Mã NCC: để trống khi kéo hóa đơn, sau đó chọn "Thanh toán CTP trong nước".
- Loại tiền: VND.
- Mã CQĐV quản lý ngân sách, thực hiện, thanh toán.
- Chuyên viên thanh toán.
- Mẫu chuyển tiền: LCT08 (Mẫu TT chi CTP).
- Mẫu bảng kê: BKH2H.
- Hạn thanh toán.

Lấy dữ liệu: Công cụ, "Lấy hóa đơn cần thanh toán", tích hóa đơn, bấm Close hoặc Esc. Có thể dùng "Lấy hóa đơn theo Lô thanh toán" nếu các hóa đơn có chung số công văn hoặc lô.

Kiểm tra: tab "Chi tiết bảng kê" theo cá nhân. Đối chiếu bằng cách bấm đúp "Đối chiếu hóa đơn và bảng kê":
- "Đã khớp": đạt.
- "Chênh lệch": rà theo từng mã đoàn, bổ sung hóa đơn còn thiếu. Một đoàn có thể có nhiều hóa đơn (định mức, VAT, chi khác). Phải đủ cả ba loại nếu có.

Lưu bằng "Lưu và quay ra". Sau đó LĐ CQ/ĐV duyệt và ký số.

## C. Cán bộ thanh toán (CVTT, bộ phận TCKT)

- Nhận ĐNTT của các đơn vị, kiểm tra tính pháp lý và đầy đủ theo quy định tài chính.
- Khi ĐNTT đã được LĐ phê duyệt, hạch toán và chuyển tiền cho NLĐ đúng yêu cầu.
- Dữ liệu từ CMS được kế thừa sang GAS để hạch toán và lập lệnh chuyển tiền. Xem `docs/04` về H2H.
- Kiểm soát ngân sách, ghi sổ, lập báo cáo quyết toán liên quan.

## D. Các trường hợp xử lý đặc thù

Nguồn: slide 68–76 bộ "1. Slide_HDSD_CTP trong nước_chi tiết", mục VI.

### D1. Đăng ký KHCT trực tiếp trên CMS (ngoài BPM)
Chỉ áp dụng cho đoàn công tác bay SIM, bay cảm giác… và Lãnh đạo TCT đi công tác.
1. Quản lý công tác phí > CTP trong nước > Kế hoạch công tác trong nước. Thêm mới (Dữ liệu, F2, thanh công cụ hoặc chuột phải).
2. Thông tin chung:
   - Ngày lập: tự lấy ngày hiện tại, sửa nếu cần.
   - Mã đoàn: tự tạo khi lưu.
   - Nội dung công tác, Nơi đến công tác (cơ quan đơn vị đến): bắt buộc.
   - Mã cán bộ: tự hiện theo tài khoản đăng nhập.
   - Là kế hoạch tháng: tích nếu là kế hoạch tháng. Khi đó phải check-in theo từng ngày.
   - Điểm đi/Điểm đến: tỉnh, thành phố. Nhiều điểm đến thì cách nhau dấu phẩy.
   - Phương tiện: máy bay, đường bộ hoặc tàu.
   - Ngày dự kiến bắt đầu, kết thúc: bắt buộc.
3. Thông tin thêm:
   - Lập dự trù: tích nếu cần.
   - Sân bay đến: điền khi đi máy bay.
   - Đài thọ: tích và chọn loại (tiền lưu trú, khách sạn).
   - Thanh toán tiền ở thực tế: tích khi được duyệt thanh toán theo thực tế, đính kèm CV hoặc tờ trình ở tab Tài liệu đính kèm.
   - Người được ủy quyền: chọn thành viên đoàn hoặc cán bộ có gắn vai trò ủy quyền (đoàn có lãnh đạo).
   - Đơn vị QLNS.
4. Tab Hành trình cá nhân chi tiết:
   - Mã CBNV tự theo mã cán bộ. Bổ sung mã CBNV của các thành viên đi cùng.
   - Chọn mã sân bay đi, mã sân bay đến; nhập ngày dự kiến bắt đầu, kết thúc của từng chặng.
   - Thời gian các chặng không được trùng nhau. Chỉ khai các chặng đi, không khai chặng về.
5. Tab Tài liệu đính kèm. Lưu để gửi phê duyệt đến LĐ CQ/ĐV.

### D2. Khai báo khách mời và người ngoài TCT
Khi đoàn có người không phải CBNV của TCT mà chi phí do TCT trả, khai báo người đó vào Danh mục nhân viên trước khi lập KHCT. Chi tiết: `docs/03`, mục C2, phần "Cách tạo mã mới"; thao tác: `browser/quy-trinh-thao-tac.md`, P8.

## Đường dẫn và công cụ tóm tắt

| Việc | Đường dẫn |
|---|---|
| Check-in realtime | App Bravo 10, Checkin công tác |
| Check-in bổ sung | App Bravo 10, Checkin CT bổ sung; hoặc Web: Hành trình (Manual) - Trong nước |
| ĐNQT | App: Đề nghị quyết toán. Web: CTP trong nước, Đề nghị quyết toán trong nước |
| Hóa đơn quyết toán | Menu, Thanh toán CTP, Tạo hóa đơn từ Đề nghị quyết toán. Xem danh sách: Menu, Chứng từ, Hóa đơn CTP |
| ĐNTT | Quản lý công tác phí, Thanh toán CTP, Đề nghị thanh toán |
| Báo cáo | Menu, Báo cáo |
