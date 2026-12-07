# Quy trình thao tác từng việc

Mỗi quy trình có: điều kiện đầu vào, các bước, điểm dừng cần xác nhận, và cách kiểm tra kết quả. Trước khi bắt đầu, xem `browser/quyen-thao-tac.md` để biết nhóm quyền của từng bước.

## P0. Thêm mới chứng từ hoặc danh mục (dùng chung cho mọi layout)

Thêm ngày 07/12/2026. Áp dụng cho mọi màn hình có Thêm mới, ở cả 3 layout 01_Contract_Management, 08_PDOM, 01A_Contract_Payment và ở Menu > Danh mục. CMS chạy trên nền Bravo nên cách gọi Thêm mới giống nhau. Các quy trình P1 đến P8 gọi P0 khi đến bước Thêm mới.

Nguồn: slide 70, 75 bộ "CTP trong nước chi tiết", slide Hóa đơn chi ĐBHĐ (layout 01_Contract_Management), quan sát trên CMS ngày 03/12/2026.

1. Nhóm A: mở đúng màn hình theo `browser/ban-do-menu.md`. Kiểm tra đang ở đúng layout (góc trên phải, ví dụ 08_PDOM).
2. Nhóm A: kiểm tra quyền trước khi làm bất cứ gì. Phóng to vùng thanh công cụ cạnh "Tùy chọn": nút Thêm mới màu xám hoặc có trạng thái disabled là **không có quyền**. Gặp trường hợp này thì dừng ngay, báo người dùng theo `docs/07` (mục nút Thêm mới bị khóa), không thử các cách khác.
3. Nhóm B (đã được đồng ý): gọi Thêm mới theo thứ tự, cách trước không mở form thì mới thử cách sau:
   1. Bấm vào danh sách để lấy focus, rồi nhấn F2.
   2. Nút Thêm mới trên thanh công cụ.
   3. Menu Dữ liệu > Thêm mới.
   4. Chuột phải vào danh sách > Thêm mới.
4. Nhóm A: xác nhận đã vào form mới. Dấu hiệu: các ô trống, mã tự sinh chưa có hoặc ghi "tự tạo khi lưu", cuối form có các nút Lưu và thêm mới, Lưu và quay ra, Lưu tạm, Hủy bỏ.
5. Đọc toàn bộ trường trên form, đối chiếu với file nghiệp vụ. Có trường lạ chưa ghi trong repo thì báo người dùng và ghi vào repo khi xong việc.
6. Các trường tự sinh hoặc tự lấy (mã chứng từ, mã đoàn, mã KM, Đơn vị cơ sở, mã cán bộ theo tài khoản): không gõ đè.
7. Điền dữ liệu, rồi **dừng trước Lưu** theo quy trình nghiệp vụ.

Lưu ý:
- Nhấp đúp vào một dòng chỉ chọn dòng đó, không mở form (ghi nhận ở KHCT chuyên cơ). Muốn xem chi tiết, dùng các tab bên dưới danh sách.
- Quyền Thêm mới được cấp theo từng màn hình. Có quyền ở màn hình này không có nghĩa là có ở màn hình khác.
- Form đang mở ở chế độ sửa (có nút Lưu, Hủy bỏ) mà chỉ cần xem: không bấm Lưu. Đóng bằng cách người dùng chỉ định.

## P1. Kiểm tra hành trình và xác nhận ĐNQT trong nước (CBHC)

Điều kiện: người dùng là CBHC của đơn vị. NLĐ đã bấm duyệt ĐNQT của họ. Có mã đoàn.

1. Nhóm A: mở CMS, chọn layout 08_PDOM, đường dẫn Đề nghị quyết toán trong nước. Tìm theo mã đoàn.
2. Nhóm A: đọc từng tab: Tổng hợp, Chi tiết chi phí định mức, Chi tiết chi phí thực tế, Chi tiết hành trình, Tài liệu đính kèm.
3. Nhóm A: đối chiếu hành trình với KHCT: điểm đi, điểm đến, thời gian đi và về. Ghi lại chênh lệch.
4. Báo người dùng bảng chênh lệch và đề xuất: duyệt hoặc trả lại (kèm lý do).
5. **Dừng.** Chờ người dùng quyết định.
6. Nhóm C (khi người dùng đồng ý): Duyệt chứng từ, hoặc Trả lại. Hỏi lại trước khi bấm.
7. Kiểm tra: trạng thái ĐNQT sau khi duyệt hoặc trả lại. Báo kết quả.

Kiểm tra kết quả: trạng thái đổi đúng như người dùng chọn.

## P2. Tạo hóa đơn quyết toán từ ĐNQT đã duyệt (CBHC)

Điều kiện: ĐNQT ở trạng thái đã duyệt. Có mã đoàn, mã CQĐV, mã NS.

1. Nhóm A: mở Menu > Thanh toán CTP > Tạo hóa đơn từ Đề nghị quyết toán.
2. **Dừng.** Liệt kê: mã đoàn, Mã CQĐV quản lý NS, Mã CQĐV thực hiện, Mã CQĐV thanh toán, Mã NS (M5 hoặc M7), tích hóa đơn cần tạo. Chờ đồng ý.
3. Nhóm B (sau khi đồng ý): điền điều kiện, tích "Hóa đơn quyết toán" và "Hóa đơn MISA Inbot", bấm Bắt đầu thực hiện.
4. Nhóm A: vào Menu > Chứng từ > Hóa đơn CTP. Mở từng hóa đơn ở trạng thái "Lập phiếu".
5. Nhóm A: kiểm tra số hóa đơn, NCC, kỳ phát sinh, mã NS, số tiền, tab Tổng hợp, tab Chi tiết chi phí (tổng khớp hóa đơn), tab Tài liệu đính kèm.
6. **Dừng.** Báo người dùng danh sách hóa đơn và các điểm bất thường.
7. Nhóm B: bấm Lấy file đính kèm từ Misabot (chỉ khi dữ liệu đã khớp Misabot).
8. Nhóm C (khi đồng ý): Duyệt hóa đơn.

Kiểm tra kết quả: hóa đơn chuyển sang "Đã hoàn thiện". Nếu không, báo người dùng.

## P3. Lập ĐNTT công tác phí trong nước (CBHC)

Điều kiện: các hóa đơn của đoàn đã "Đã hoàn thiện". Có số công văn hoặc lô (nếu gom theo lô).

1. Nhóm A: mở Quản lý công tác phí > Thanh toán CTP > Đề nghị thanh toán > Thêm mới.
2. **Dừng.** Liệt kê các trường sẽ điền: ngày thanh toán, loại tiền VND, ba mã CQĐV, CVTT, LCT08, BKH2H, hạn thanh toán. Mã NCC để trống ở bước này.
3. Nhóm B: điền các trường đã được đồng ý.
4. Nhóm B: Công cụ > Lấy hóa đơn cần thanh toán (hoặc Lấy hóa đơn theo Lô). Tích hóa đơn đúng mã đoàn.
5. Nhóm B: chọn Mã NCC "Thanh toán CTP trong nước".
6. Nhóm A: bấm đúp "Đối chiếu hóa đơn và bảng kê". Ghi lại trạng thái "Đã khớp" hoặc "Chênh lệch".
7. **Dừng** nếu chênh lệch. Báo người dùng.
8. Nhóm B: Lưu và quay ra.
9. Nhóm C (khi đồng ý): ký số hoặc duyệt chứng từ. Hỏi lại trước khi bấm.

Kiểm tra kết quả: trạng thái ĐNTT đúng, tổng tiền khớp bảng kê.

## P4. Lập hóa đơn ĐBHĐ từ bảng kê (CBHC)

Điều kiện: có danh sách người được hưởng, mã KHNS đúng, định mức đã có trong hệ thống.

1. Nhóm A: mở layout 01_Contract_Management > Quản lý chi không hợp đồng > Hóa đơn chi ĐBHĐ/Chi NV theo bảng kê.
2. **Dừng.** Liệt kê: ngày hóa đơn, số hóa đơn, NCC (chọn đúng một trong các NCC cố định), CQ/ĐV thực hiện, mã KHNS.
3. Nhóm B: Thêm mới và điền thông tin.
4. Nhóm B: Công cụ > Lấy dữ liệu chi đảm bảo hoạt động.
5. Nhóm A: đọc tab Chi tiết chi phí. Đếm số người và so tổng với bảng kê người dùng đưa.
6. **Dừng** nếu có người không đúng đối tượng. Chờ người dùng xác nhận xóa dòng nào.
7. Nhóm B (khi đồng ý): xóa dòng, Cập nhật dữ liệu hóa đơn, Lưu.

Kiểm tra kết quả: tổng tiền hóa đơn khớp tổng bảng kê.

## P5. Đối chiếu hóa đơn và bảng kê (mọi vai trò)

Đây là bước chỉ đọc (nhóm A). Dùng để kiểm tra trước khi lập ĐNTT.

1. Mở ĐNTT hoặc ĐNQT cần kiểm tra.
2. Bấm đúp "Đối chiếu hóa đơn và bảng kê".
3. Ghi lại từng mã đoàn: đã khớp hay chênh lệch, và số tiền chênh.
4. Báo người dùng. Không sửa số liệu để cho khớp.

## P6. Kiểm tra đồng bộ H2H (CVTT)

Đây là bước chỉ đọc. Các bước chuyển tiền, lập lệnh, giải phóng lệnh không nằm trong quy trình này.

1. Chạy tiến trình đồng bộ ĐNTT (nhóm C: hỏi lại trước khi chạy).
2. Mở màn hình tích hợp. Lọc theo khoảng ngày hoặc số ĐNTT (nhóm A).
3. Đếm lỗi. Nếu lỗi lớn hơn 0, nháy đúp từng lỗi và ghi lại loại lỗi.
4. Phân loại: lỗi đối tượng, lỗi tài khoản, lỗi thông tin thanh toán NLĐ. Với từng loại, xem `docs/04` và `docs/07`.
5. Báo người dùng danh sách lỗi và bộ phận cần xử lý. Không tự điền số tài khoản.

## P7. Lập KHCT đoàn chuyên cơ từ quyết định cử đi (người được giao lập KHCT)

Thêm ngày 03/12/2026. Điều kiện: có quyết định cử đi (bản mới nhất), tài khoản có quyền Thêm mới ở màn hình "Kế hoạch công tác đoàn chuyên cơ".

1. Nhóm A: đọc quyết định cử đi và công văn đề nghị. Lập bảng: số và ngày QĐ, danh sách chính thức, danh sách dự bị, thời gian dự kiến, người có hành trình riêng, quốc gia đến.
2. Nhóm A: mở CTP chuyên cơ > Kế hoạch công tác đoàn chuyên cơ. Kiểm tra chưa có KHCT trùng chuyến (cùng nội dung, cùng thời gian).
3. Nhóm A: kiểm tra nút Thêm mới có bấm được không. Nếu bị khóa, dừng và báo người dùng (xem `docs/07`, mục B).
4. **Dừng.** Hỏi người dùng các điểm ở `docs/03`, mục C1 (trưởng đoàn có QĐ riêng, nhân sự chi nhánh nước ngoài, dự bị, hành trình riêng, tài liệu đính kèm). Trình bày kế hoạch nhập, chờ đồng ý.
5. Nhóm B: Thêm mới, điền thông tin chung (nội dung công tác, đơn vị đến, quốc gia đi).
6. Nhóm B: tab Danh sách đoàn chi tiết, nhập từng người: Số QĐCT, Đơn vị cấp QĐ, Ngày QĐCT, chọn Mã cán bộ từ danh mục (đối chiếu tên, chức danh, đơn vị), Phương tiện.
   - Trùng tên: chọn theo chức danh và đơn vị trong QĐ. Vẫn không phân biệt được thì đánh dấu và hỏi, nhập tiếp người khác.
   - Không tìm thấy tên: **không dừng cả việc và không bỏ qua người đó.** Tìm thêm theo mã KM (gõ tên trong ô tìm của danh mục, xem dãy KM). Nếu vẫn không có, đưa người đó vào danh sách "cần tạo mã" kèm giá trị đề xuất theo `docs/03`, mục C2. Nhập tiếp những người còn lại.
   - Cuối bước này, báo người dùng danh sách "cần tạo mã" trong một lần, rồi chạy P8 (khai báo vào Danh mục nhân viên) khi người dùng đồng ý. Có mã KM thì quay lại nhập nốt các dòng còn thiếu.
   - Tốt hơn: làm bước kiểm tra mã ngay sau bước 1, trước khi Thêm mới KHCT, để khai báo xong mọi người chưa có mã trước (theo slide hướng dẫn).
7. Nhóm B: tab Hành trình đoàn chi tiết, khai từng chặng theo thứ tự quốc gia. Người có hành trình riêng: tích ô Hành trình riêng, khai tab Hành trình cá nhân chi tiết.
8. Nhóm B: tab Tài liệu đính kèm, đính kèm quyết định cử đi và công văn liên quan.
9. **Dừng** trước Lưu. Chụp màn hình cho người dùng kiểm tra. Lưu khi được đồng ý.
10. Nhóm C: Duyệt chứng từ, Ký. Hỏi lại từng lần.

Kiểm tra kết quả (bắt buộc trước khi báo xong): lập bảng đối chiếu từng người trong QĐ với tab Danh sách đoàn, gồm 4 nhóm: đã nhập; không nhập theo quyết định của người dùng (nêu lý do: chi nhánh nước ngoài, dự bị, tàu dự bị...); đi thay (ghi chú "Thay ..."); còn thiếu (chưa có mã, chưa nhập). Tổng 4 nhóm phải bằng số người trong QĐ. Nhóm "còn thiếu" khác rỗng thì việc chưa xong, ghi vào nhật ký.

Kiểm tra thêm với người chưa có mã: Đơn vị và Bộ phận SkyHR phải khớp công ty trong QĐ (VAECO là VAE, VIAGS là VAG).

## P8. Khai báo người chưa có mã vào Danh mục nhân viên

Thêm ngày 07/12/2026. Nguồn: slide 74–76 bộ "CTP trong nước chi tiết". Dùng cho khách mời, chuyên gia, nhân sự VAECO, VIAGS hoặc người ngoài TCT có chi phí do TCT trả. Làm **trước** khi lập KHCT (P7) hoặc ngay khi P7 có danh sách "cần tạo mã".

1. Nhóm A: với từng người trong danh sách, tìm trong Danh mục nhân viên theo tên (cả dãy KM) để chắc chắn chưa có mã. Có rồi thì dùng mã đó, không tạo trùng.
2. **Dừng.** Báo người dùng danh sách người cần tạo, mỗi người gồm: tên đúng như trong QĐ, công ty hoặc đơn vị trong QĐ, chức danh trong QĐ. Hỏi về số tài khoản và ngân hàng: người dùng tự nhập, hay để trống nếu chưa cần thanh toán qua tài khoản (ví dụ người được công ty con chi trả lương). Chờ đồng ý.
3. Nhóm B: Menu > Danh mục > Danh mục nhân viên > Thêm mới. Để hệ thống tự sinh Mã. Nhập Tên. Kiểm tra Đơn vị cơ sở tự nhảy.
4. Các trường khác trên form (ví dụ chức danh, bộ phận): đọc form và báo người dùng trước khi điền. Quy ước tham khảo theo dữ liệu đã có: Chức danh CDKHAC khi không có chức danh phù hợp; Bộ phận SkyHR VAE cho VAECO, VAG cho VIAGS (`docs/03`, mục C2).
5. Số tài khoản, Tên ngân hàng/Chi nhánh: **người dùng tự nhập.** Claude không gõ số tài khoản.
6. **Dừng** trước Lưu. Chụp màn hình cho người dùng kiểm tra tên, đơn vị, bộ phận. Lưu khi được đồng ý. Ghi lại mã KM vừa sinh.
7. Quay lại P7, chọn mã KM vừa tạo ở tab Danh sách đoàn chi tiết.

Kiểm tra kết quả: mỗi người trong danh sách "cần tạo mã" đã có mã KM; Bộ phận SkyHR khớp công ty trong QĐ.

Nếu nút Thêm mới ở Danh mục nhân viên bị khóa: dừng, báo người dùng (xem `docs/07`).

## P9. Cập nhật dữ liệu Map NCC GAS (sửa lỗi Supplier Site trống trên ĐNTT)

Thêm ngày 07/12/2026. Nguồn: video thao tác của người dùng (tài khoản TOANNKHANH, layout 01_Contract Management) và kiểm tra trên CMS cùng ngày. Dùng khi ĐNTT báo "Supplier Site – Invalid vendor site" hoặc ô Supplier Site ở dòng hóa đơn trống, không chọn được.

1. Nhóm A: Menu (ô lưới góc trên trái) > Danh mục cơ sở > 1. Danh mục cơ sở dùng chung cho các CQĐV > 1. Danh mục đối tượng.
2. Nhóm A: Dữ liệu > Tìm nhanh, cột Tên, gõ tên NCC (ví dụ AGP). Chọn đúng dòng theo Mã NCC trên ĐNTT.
3. Nhóm A: xem tab dưới "Site nhà cung cấp GAS": phải có site trùng với site ở phần đầu ĐNTT (VENDOR SITE CODE, VENDOR SITE ID, ORG ID; NCC Nhật là ORG 111). Không có site thì dừng: site chưa được tạo trên GAS, báo Ban TCKT, không tự tạo.
4. Nhóm A: mở NCC ở form sửa (Dữ liệu > Mở, hoặc nhấp đúp dòng). Form có tiêu đề tab "Cập nhật đối tượng", các phần Thông tin chung, Thông tin chi tiết, Thông tin map dữ liệu tích hợp.
5. Nhóm B (người dùng đã giao việc này là đủ đồng ý): bấm nút **"Cập nhật dữ liệu Map NCC GAS"** trên thanh công cụ của form (ngay cạnh nhãn Bravo10-CMS-PROD). Không sửa trường nào trên form, không bấm Lưu form.
6. Nhóm A: tab mới mở màn hình chạy (reporter UpdateGasSupplier) "Cập nhật dữ liệu Map NCC GAS - Đang thực hiện...". Chờ đến khi hiện biểu tượng i và dòng "Đã thực hiện xong". Ghi lại thời gian bắt đầu.
7. Đóng tab chạy và form NCC mà không Lưu (form không có thay đổi).
8. Nhóm B: quay lại ĐNTT, bấm vào ô Supplier Site của dòng lỗi, chọn đúng site (ví dụ 47605 E-JI-PI). Nếu chứng từ chưa lưu mà ô vẫn trống, Tải lại dữ liệu hoặc lấy lại hóa đơn vào ĐNTT. Lỗi bên trái phải hết.
9. **Dừng** trước Lưu ĐNTT, chụp màn hình cho người dùng.

Kiểm tra kết quả: dòng hóa đơn có Supplier Site, mục Input errors không còn lỗi "Supplier Site".

## Khi quy trình gặp lỗi bất ngờ

- Dừng ngay. Không bấm nút khác để "thử".
- Chụp màn hình lỗi (nếu công cụ cho phép).
- Đọc thông báo lỗi và tra `docs/07`.
- Báo người dùng: màn hình nào, bước nào, thông báo nguyên văn.
