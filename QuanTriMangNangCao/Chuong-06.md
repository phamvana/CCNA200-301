# Chương 06: Khảo sát hiện trạng và thiết kế mô hình mạng LAN tại xã/phường

> *Nguồn: Giáo trình **Quản trị mạng nâng cao – DTTYC** (Trang sách 144–163).*

---

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

1. Trình bày được quy trình khảo sát hiện trạng mạng LAN tại xã/phường.

2. Xác định được nhu cầu sử dụng mạng theo người dùng, phòng làm việc, thiết bị, số lượng điểm mạng, đường truyền Internet, vùng phủ Wi-Fi và khả năng mở rộng.

3. Kiểm tra, ghi nhận và đánh giá sơ bộ hiện trạng cáp mạng, tủ mạng, switch, router, access point, nguồn điện và UPS.

4. Nhận biết được các bất cập phổ biến như switch nối chồng tầng, thiếu sơ đồ mạng, địa chỉ IP đặt tùy ý, Wi-Fi dùng chung, mạng không phân vùng và không có bảng đấu nối.

5. Phân biệt được sơ đồ mạng vật lý và sơ đồ mạng logic.

6. Vận dụng các nguyên tắc cơ bản để đề xuất mô hình mạng LAN phù hợp với quy mô và nhu cầu của xã/phường.

7. Xác định được vị trí hợp lý cho tủ mạng, switch, access point, điểm kết nối tập trung và thiết bị dự phòng.

8. Lập được sơ đồ mạng, bảng thống kê thiết bị, điểm mạng và bảng đấu nối ở mức cơ bản.

9. Đề xuất được phương án cải thiện mạng LAN theo hướng ổn định, an toàn, dễ quản lý, dễ bảo trì và có khả năng mở rộng.

Quản trị mạng nâng cao Trang 144

## 6.1. Quy trình khảo sát mạng LAN

Khảo sát mạng LAN là quá trình thu thập và xác minh thông tin về người dùng, phòng làm việc, thiết bị, điểm mạng, đường truyền, Wi-Fi và nhu cầu phát triển của đơn vị. Kết quả khảo sát là cơ sở để đánh giá hiện trạng, phát hiện bất cập và xây dựng phương án thiết kế hoặc nâng cấp hệ thống mạng. Khảo sát mạng không chỉ là đếm số lượng máy tính hoặc ghi nhận tên thiết bị. Người thực hiện phải xác định được ai đang sử dụng mạng, sử dụng tại đâu, khai thác dịch vụ nào, thiết bị được kết nối như thế nào, điểm nghẽn nằm ở đâu và hệ thống cần được mở rộng ra sao.

### 6.1.1. Chuẩn bị khảo sát

#### 6.1.1.1. Xác định phạm vi

Trước khi khảo sát, nhóm thực hiện cần xác định rõ các phòng, khu vực, thiết bị và hệ thống nằm trong phạm vi kiểm tra. Phạm vi khảo sát có thể bao gồm toàn bộ trụ sở hoặc chỉ một số khu vực cần cải tạo. Nhóm khảo sát cần làm rõ những nội dung được phép thực hiện, chẳng hạn như mở tủ mạng, kiểm tra cáp, đăng nhập thiết bị hoặc thu thập cấu hình. Không được tự ý rút cáp, khởi động lại hoặc thay đổi cấu hình thiết bị khi chưa được người có thẩm quyền cho phép.

#### 6.1.1.2. Thu thập tài liệu hiện có

Các tài liệu cần thu thập trước khi khảo sát gồm sơ đồ mặt bằng, sơ đồ mạng, danh mục thiết bị, bảng đấu nối, hợp đồng đường truyền và biên bản sự cố. Các tài liệu này giúp nhóm khảo sát hiểu sơ bộ hệ thống và xác định những thông tin cần kiểm tra tại hiện trường. Tài liệu hiện có chỉ được xem là nguồn tham khảo. Nhóm khảo sát phải đối chiếu với thực tế vì sơ đồ, danh mục thiết bị hoặc bảng đấu nối có thể chưa được cập nhật sau những lần thay đổi hệ thống.

#### 6.1.1.3. Chuẩn bị biểu mẫu và công cụ

Nhóm khảo sát cần chuẩn bị phiếu ghi nhận, sơ đồ mặt bằng, nhãn tạm và dụng cụ chụp ảnh. Khi có điều kiện, cần chuẩn bị thêm thiết bị kiểm tra cáp, máy tính có phần mềm quản trị mạng và công cụ khảo sát Wi-Fi. Các thành viên nên thống nhất trước quy ước đặt mã cho phòng, tủ mạng, thiết bị, ổ cắm và tuyến cáp. Việc sử dụng mã thống nhất giúp dữ liệu trong biểu mẫu, bảng đấu nối và sơ đồ có thể kiểm tra chéo với nhau.

### 6.1.2. Phân loại thông tin khảo sát

Mọi thông tin thu thập phải được gắn trạng thái để thể hiện mức độ tin cậy. Có ba trạng thái chính là đã xác nhận, cần đo thêm và giả định cần phê duyệt. Thông tin đã xác nhận là dữ liệu có hồ sơ, số đo hoặc được người có trách nhiệm xác nhận. Thông tin cần đo thêm là dữ liệu chưa đủ bằng chứng hoặc cần sử dụng công cụ chuyên dụng để kiểm tra. Giả định là thông tin tạm thời được sử dụng để tính toán và phải được đơn vị phê duyệt. Việc phân loại này giúp tránh tình trạng đưa thông tin chưa được kiểm chứng vào phương án thiết kế. Người khảo sát không được trình bày giả định như một dữ kiện đã được xác nhận.

Quản trị mạng nâng cao Trang 145

### 6.1.3. Khảo sát người dùng

#### 6.1.3.1. Xác định số lượng người dùng

Tại mỗi phòng hoặc bộ phận, cần ghi nhận số lượng người dùng hiện tại, số người làm việc thường xuyên, làm việc theo ca hoặc thường xuyên di chuyển. Đồng thời, cần xác định số lượng nhân sự dự kiến tăng trong thời gian tới. Số người dùng không đồng nghĩa với số cổng mạng. Một người có thể sử dụng máy tính, điện thoại IP và các thiết bị khác. Ngoài thiết bị của người dùng, máy in, camera, access point và thiết bị chuyên dụng cũng cần kết nối mạng.

#### 6.1.3.2. Xác định thiết bị đầu cuối

Nhóm khảo sát cần thống kê số lượng máy tính để bàn, máy tính xách tay, máy in, máy quét, điện thoại IP, thiết bị hội nghị và các thiết bị chuyên dụng tại từng khu vực. Đối với thiết bị sử dụng Wi-Fi, vẫn cần xác định có cần cổng mạng dự phòng hay không. Một số thiết bị có thể sử dụng Wi-Fi trong điều kiện thông thường nhưng phải chuyển sang kết nối có dây khi cần độ ổn định cao.

#### 6.1.3.3. Xác định dịch vụ sử dụng

Ngoài số lượng thiết bị, cần xác định các dịch vụ mà người dùng thường xuyên khai thác, chẳng hạn như Internet, hệ thống quản lý văn bản, phần mềm nghiệp vụ, hội nghị trực tuyến, chia sẻ dữ liệu, camera giám sát và sao lưu. Nhóm khảo sát cũng phải ghi nhận giờ làm việc, thời điểm có lưu lượng cao và mức độ quan trọng của từng dịch vụ. Những thông tin này là cơ sở để đánh giá băng thông, độ trễ và mức độ sẵn sàng cần thiết của hệ thống.

#### 6.1.3.4. Ghi nhận khó khăn của người dùng

Ý kiến của người dùng giúp xác định các khu vực và thời điểm thường xảy ra sự cố. Các vấn đề cần ghi nhận gồm mạng chậm, mất kết nối, Wi-Fi yếu, không truy cập được dịch vụ hoặc thường xuyên phải kết nối lại. Những phản ánh này chỉ là dữ liệu ban đầu. Nhóm khảo sát cần sử dụng số đo, nhật ký hoặc phép kiểm tra để xác định nguyên nhân thay vì kết luận chỉ dựa trên cảm nhận của người dùng.

### 6.1.4. Khảo sát phòng làm việc

#### 6.1.4.1. Thông tin phòng và khu vực

Mỗi phòng cần được ghi nhận tên, mã, chức năng, số lượng vị trí làm việc và vị trí trên mặt bằng. Mã phòng phải được sử dụng thống nhất trong phiếu khảo sát, danh sách thiết bị, điểm mạng và sơ đồ hệ thống. Tại các khu vực công cộng như bộ phận Một cửa, phòng họp hoặc sảnh chờ, cần khảo sát thêm mật độ người dùng, thời gian cao điểm và nhu cầu truy cập Wi-Fi của khách.

#### 6.1.4.2. Vị trí thiết bị và điểm mạng

Nhóm khảo sát cần đánh dấu vị trí bàn làm việc, máy tính, máy in, điện thoại IP, camera, ổ cắm điện và ổ cắm mạng. Các vị trí dự kiến bổ sung người dùng hoặc thiết bị cũng phải được ghi nhận. Việc xác định vị trí giúp tính toán số điểm mạng, chiều dài cáp và vị trí phù hợp để bố trí tủ mạng, switch hoặc access point.

Quản trị mạng nâng cao Trang 146

#### 6.1.4.3. Điều kiện môi trường

Điều kiện nhiệt độ, thông gió, độ ẩm, bụi, an toàn điện và khả năng bảo vệ thiết bị cần được kiểm tra. Tủ mạng không nên đặt tại khu vực dễ ngập nước, có nhiệt độ cao, nhiều bụi hoặc người không có nhiệm vụ dễ dàng tiếp cận. Đối với Wi-Fi, cần ghi nhận các vật cản như tường dày, kính, kim loại và thiết bị có khả năng gây nhiễu. Những yếu tố này ảnh hưởng trực tiếp đến vùng phủ và chất lượng tín hiệu.

#### 6.1.4.4. Ghi nhận trên mặt bằng

Trên sơ đồ mặt bằng cần đánh dấu tối thiểu vị trí phòng, tủ mạng, điểm mạng, access point, camera và tuyến cáp chính. Nếu không có bản vẽ chính thức, nhóm khảo sát có thể lập sơ đồ phác thảo nhưng phải ghi rõ đây là sơ đồ tham khảo, không phải bản vẽ xây dựng có tỷ lệ chính xác.

### 6.1.5. Khảo sát thiết bị mạng

#### 6.1.5.1. Lập danh mục thiết bị

Các thiết bị cần khảo sát gồm router, firewall, switch, access point, modem, patch panel, UPS, PDU, máy chủ, thiết bị lưu trữ, camera, máy ghi hình và điện thoại IP. Mỗi thiết bị cần có mã duy nhất. Ví dụ, SW-CORE-01 có thể được dùng cho switch trung tâm, SW-T1-01 cho switch tầng 1 và AP-T1-01 cho access point thứ nhất tại tầng 1.

#### 6.1.5.2. Thông tin cần ghi nhận

Đối với mỗi thiết bị, cần ghi mã, vị trí, hãng sản xuất, model, số serial, vai trò, số lượng cổng, tốc độ cổng, nguồn điện, phiên bản firmware và tình trạng hoạt động. Danh mục cũng phải thể hiện thiết bị đang kết nối với thiết bị nào, sử dụng cổng nào và phụ thuộc vào nguồn điện hoặc UPS nào. Thông tin này giúp đánh giá ảnh hưởng khi một thiết bị hoặc nguồn điện gặp sự cố.

#### 6.1.5.3. Khảo sát switch

Đối với switch, cần kiểm tra tổng số cổng, số cổng đang sử dụng, số cổng còn trống, tốc độ uplink và khả năng hỗ trợ VLAN, STP, quản trị và giám sát. Nếu switch hỗ trợ PoE, phải ghi cả số cổng PoE và tổng công suất PoE. Switch có đủ số cổng PoE chưa chắc có đủ công suất để cấp nguồn đồng thời cho toàn bộ access point, camera và điện thoại IP. Cần đặc biệt ghi nhận trường hợp nhiều switch nhỏ được nối tiếp với nhau. Cách kết nối này làm tăng số điểm lỗi, gây khó khăn trong truy vết và có thể khiến một uplink phải gánh lưu lượng của nhiều nhóm người dùng.

#### 6.1.5.4. Khảo sát router và firewall

Đối với router hoặc firewall, cần xác định các interface, đường truyền kết nối, vùng mạng, chức năng định tuyến, NAT và các chính sách liên quan trong phạm vi được phép. Không được đưa mật khẩu, khóa bí mật hoặc thông tin xác thực vào danh mục thiết bị phát hành rộng rãi. Nếu cần lưu thông tin nhạy cảm, phải sử dụng hệ thống quản lý bí mật có kiểm soát truy cập.

#### 6.1.5.5. Khảo sát nguồn điện và UPS

Cần ghi nhận ổ cắm, PDU, UPS, tải hiện tại, thời gian lưu điện dự kiến, tình trạng pin và lịch bảo trì. Đồng thời, phải xác định những thiết bị nào phụ thuộc vào cùng một nguồn điện.

Quản trị mạng nâng cao Trang 147 Không nên sử dụng chung ổ điện dân dụng cho nhiều thiết bị mạng có vai trò quan trọng. Thiết bị sinh nhiệt cao hoặc không liên quan đến hệ thống mạng cũng không nên được cắm vào UPS dành cho tủ mạng.

### 6.1.6. Khảo sát điểm mạng và hệ thống cáp

#### 6.1.6.1. Gán mã điểm mạng

Mỗi điểm mạng cần có mã duy nhất và được ghi nhận trên ổ cắm, patch panel, bảng đấu nối và sơ đồ. Mã phải giúp truy vết được điểm mạng thuộc phòng nào và được kết nối đến cổng switch nào. Chuỗi truy vết cần thể hiện rõ:

Phòng → ổ cắm → tuyến cáp → patch panel → cổng switch → thiết bị.

#### 6.1.6.2. Kiểm tra tuyến cáp

Đối với từng tuyến cáp, cần ghi loại cáp, điểm đầu, điểm cuối, cổng patch panel, cổng switch và trạng thái sử dụng. Nhãn tại hai đầu phải thống nhất và dễ đọc. Nhóm khảo sát cần quan sát tình trạng đầu bấm, patch cord, bán kính uốn và đường đi của cáp. Các trường hợp cáp bị kéo căng, đè nén, bó quá chặt hoặc đi gần nguồn điện phải được ghi nhận là bất cập.

#### 6.1.6.3. Đo và xác nhận chất lượng cáp

Không nên kết luận tuyến cáp đạt yêu cầu chỉ dựa vào quan sát bên ngoài. Khi cần xác nhận, phải sử dụng thiết bị kiểm tra hoặc chứng nhận cáp phù hợp. Kết quả đo cần gắn với mã tuyến cáp, thời điểm kiểm tra và thiết bị được sử dụng. Những tuyến chưa được đo phải được đánh dấu là “cần đo thêm”, không được mặc nhiên xem là đạt.

#### 6.1.6.4. Lập bảng đấu nối

Bảng đấu nối phải thể hiện mối quan hệ giữa ổ cắm, patch panel và cổng switch. Thông tin trong bảng đấu nối phải thống nhất với nhãn thực tế và sơ đồ mạng. Có thể thử truy vết ngẫu nhiên một số điểm mạng để kiểm tra độ chính xác. Nếu hồ sơ không khớp thực tế, cần ghi nhận và cập nhật trước khi xây dựng phương án thiết kế.

### 6.1.7. Khảo sát đường truyền

#### 6.1.7.1. Thông tin đường truyền

Đối với mỗi đường truyền Internet, WAN hoặc mạng chuyên dùng, cần ghi nhà cung cấp, loại đường truyền, băng thông tải xuống và tải lên, thiết bị đầu cuối, interface kết nối và phương thức cấp địa chỉ IP. Ngoài ra, cần xác định những dịch vụ đang phụ thuộc vào đường truyền, cơ chế dự phòng, đầu mối hỗ trợ và cam kết chất lượng dịch vụ của nhà cung cấp.

#### 6.1.7.2. Đo chất lượng đường truyền

Kết quả đo cần thể hiện tốc độ, độ trễ, tỷ lệ mất gói và mức độ ổn định. Nên thực hiện phép đo tại nhiều thời điểm, đặc biệt trong giờ cao điểm. Mỗi kết quả phải ghi rõ thời gian, vị trí, công cụ và điều kiện đo. Không nên kết luận chất lượng đường truyền chỉ dựa trên tốc độ ghi trong hợp đồng hoặc một lần kiểm tra duy nhất.

Quản trị mạng nâng cao Trang 148

#### 6.1.7.3. Xác định điểm nghẽn

Khi tốc độ thực tế thấp, cần phân biệt nguyên nhân thuộc về nhà cung cấp hay hệ thống mạng nội bộ. Điểm nghẽn có thể xuất hiện do router hoặc firewall quá tải, uplink của switch không đủ năng lực, cáp có chất lượng kém hoặc Wi-Fi bị nhiễu. Việc xác định đúng điểm nghẽn giúp tránh tình trạng nâng cấp đường truyền nhưng không cải thiện được chất lượng sử dụng.

### 6.1.8. Khảo sát Wi-Fi

#### 6.1.8.1. Thông tin access point

Đối với mỗi access point, cần ghi mã, vị trí, hãng sản xuất, model, chuẩn Wi-Fi, băng tần, kiểu cấp nguồn, switch, cổng kết nối, SSID và VLAN tương ứng. Các thông tin về kênh, độ rộng kênh, công suất phát, số thiết bị kết nối và khu vực phục vụ cũng cần được ghi nhận.

#### 6.1.8.2. Đánh giá vùng phủ

Tại các khu vực cần sử dụng Wi-Fi, nhóm khảo sát nên đo mức tín hiệu, tỷ lệ tín hiệu trên nhiễu, mức độ sử dụng kênh, tốc độ kết nối, độ trễ và mất gói. Những vị trí có tín hiệu yếu, mất sóng hoặc chuyển vùng không ổn định phải được đánh dấu trên mặt bằng. Kết quả đo cần ghi rõ vị trí, thời điểm, công cụ và điều kiện thực hiện. Không nên đánh giá vùng phủ chỉ dựa vào vị trí access point trên sơ đồ hoặc biểu tượng cột sóng trên điện thoại.

#### 6.1.8.3. Khảo sát đối tượng sử dụng

Cần xác định các nhóm sử dụng Wi-Fi như cán bộ, khách và thiết bị IoT. Mỗi nhóm có yêu cầu truy cập, bảo mật và mức độ tin cậy khác nhau. Không nên dùng chung một SSID, một mật khẩu và một vùng mạng cho tất cả đối tượng. Kết quả khảo sát cần làm rõ SSID, VLAN, cơ chế bảo mật và dịch vụ mà từng nhóm được phép truy cập.

#### 6.1.8.4. Xác định nhu cầu bổ sung AP

Việc đề xuất bổ sung access point phải căn cứ vào vùng phủ, mật độ người dùng, vật cản, nhiễu kênh, nguồn PoE và khả năng đi cáp. Không nên đặt access point chỉ vì vị trí đó có sẵn ổ điện hoặc thuận tiện lắp đặt. Vị trí đề xuất ban đầu cần được đo kiểm và hiệu chỉnh trước khi triển khai chính thức.

### 6.1.9. Khảo sát yêu cầu mở rộng

#### 6.1.9.1. Dự báo người dùng và thiết bị

Nhóm khảo sát cần trao đổi với đại diện đơn vị để xác định số người dùng dự kiến tăng, khu vực sẽ mở rộng và các thiết bị sẽ được bổ sung. Các kế hoạch lắp thêm máy tính, máy in, camera, access point, điện thoại IP hoặc thiết bị chuyên dụng phải được đưa vào phép tính năng lực hệ thống.

#### 6.1.9.2. Dự báo dịch vụ và lưu lượng

Ngoài thiết bị, cần xác định các dịch vụ mới dự kiến triển khai như hội nghị trực tuyến, camera độ phân giải cao, sao lưu tập trung hoặc hệ thống nghiệp vụ mới. Những dịch vụ này có thể làm tăng yêu cầu về băng thông, khả năng xử lý của router/firewall và tốc độ uplink giữa các switch.

Quản trị mạng nâng cao Trang 149

#### 6.1.9.3. Tính số cổng switch

Số cổng yêu cầu bao gồm cổng cho thiết bị đầu cuối, thiết bị hạ tầng, uplink và dự phòng:

Pyeˆu caˆˋu=Pđaˆˋu cuoˆˊi+Phạ taˆˋng+Puplink+Pdự phoˋng Ví dụ, một tầng có 26 cổng đầu cuối, 3 access point, 6 camera và 2 uplink. Nếu áp dụng dự phòng 20% cho thiết bị đầu cuối, access point và camera thì số cổng dự phòng là:

(26+3+6)×20%=7 Tổng số cổng cần thiết là:

26+3+6+7+2=44 Trong trường hợp này, có thể xem xét switch 48 cổng. Tỷ lệ dự phòng phải căn cứ vào nhu cầu tăng trưởng và ngân sách của đơn vị, không áp dụng một tỷ lệ cố định cho mọi hệ thống.

#### 6.1.9.4. Tính công suất PoE

Tổng công suất PoE phải được tính dựa trên số lượng và công suất tối đa của các thiết bị:

WPoE=∑(ni×wi)+Wdự phoˋng Trong đó, ni là số lượng thiết bị loại i, wi là công suất tối đa của một thiết bị và Wdự phoˋng là phần công suất dành cho mở rộng. Switch được lựa chọn phải đáp ứng đồng thời số cổng PoE và tổng công suất PoE. Việc chỉ kiểm tra số cổng mà bỏ qua PoE budget có thể khiến một số thiết bị không được cấp đủ nguồn.

### 6.1.10. Tổng hợp kết quả khảo sát

#### 6.1.10.1. Hoàn thiện hồ sơ

Sau khi khảo sát, nhóm thực hiện cần hoàn thiện phiếu khảo sát người dùng, danh sách phòng, danh mục thiết bị, danh sách điểm mạng, bảng đấu nối, kết quả kiểm tra cáp, kết quả khảo sát đường truyền và kết quả khảo sát Wi-Fi. Hồ sơ cũng cần có bảng tính số cổng, bảng tính công suất PoE, sơ đồ mạng hiện trạng và danh sách yêu cầu mở rộng.

#### 6.1.10.2. Lập danh sách bất cập

Mỗi bất cập phải được mô tả bằng hiện trạng, bằng chứng, tác động, mức độ ưu tiên và đề xuất xử lý. Không nên ghi nhận xét chung chung như “mạng yếu” hoặc “thiết bị cũ” mà không có số đo, hình ảnh hoặc thông tin kiểm chứng. Các bất cập phổ biến gồm cáp không có nhãn, switch nối chồng, thiếu cổng, uplink quá tải, nguồn điện không an toàn, Wi-Fi dùng chung, thiếu phân vùng và hồ sơ không khớp thực tế.

#### 6.1.10.3. Kiểm tra tính nhất quán

Thông tin giữa phiếu khảo sát, danh mục thiết bị, bảng đấu nối và sơ đồ mạng phải thống nhất. Mã thiết bị, mã phòng, mã điểm mạng và cổng kết nối phải được sử dụng đồng nhất trong toàn bộ hồ sơ. Nên chọn ngẫu nhiên một số điểm mạng để truy vết từ ổ cắm đến cổng switch. Nếu phát hiện sai lệch, nhóm khảo sát phải cập nhật hồ sơ và ghi lại nội dung thay đổi.

#### 6.1.10.4. Xác nhận với đơn vị

Những thông tin chưa đầy đủ phải được đưa vào danh sách cần đo hoặc cần xác nhận thêm. Các giả định sử dụng trong tính toán phải được đại diện đơn vị xem xét và phê duyệt. Kết quả khảo sát chỉ được xem là hoàn thành khi số liệu đã được kiểm tra chéo, các sai lệch quan trọng đã được xử lý và đại diện đơn vị xác nhận phạm vi khảo sát. Quản trị mạng nâng cao Trang 150

## 6.2. Đánh giá hiện trạng hạ tầng và thiết bị mạng

Đánh giá hiện trạng nhằm xác định mức độ đáp ứng, các bất cập và nguy cơ ảnh hưởng đến hoạt động của mạng LAN. Nội dung đánh giá bao gồm hệ thống cáp, tủ mạng, switch, router, access point, nguồn điện và UPS. Mỗi nhận định cần có bằng chứng như hình ảnh, thông số kỹ thuật, kết quả đo, trạng thái cổng hoặc nhật ký sự cố. Không nên chỉ ghi chung chung thiết bị “tốt”, “cũ” hoặc “hoạt động bình thường”. Nếu chưa đủ dữ liệu, hạng mục phải được đánh dấu là cần đo thêm.

### 6.2.1. Đánh giá hệ thống cáp mạng

#### 6.2.1.1. Nhãn và khả năng truy vết

Mỗi tuyến cáp cần có nhãn thống nhất ở ổ cắm, patch panel và cổng switch. Tuyến cáp phải được truy vết theo chuỗi:

Ổ cắm → tuyến cáp → patch panel → cổng switch → thiết bị. Cáp không có nhãn hoặc nhãn không khớp làm tăng thời gian xử lý sự cố và nguy cơ rút nhầm kết nối. Khi phát hiện sai lệch, cần xác minh, gắn nhãn và cập nhật bảng đấu nối.

#### 6.2.1.2. Tình trạng vật lý

Cần kiểm tra loại cáp, đầu nối, patch cord, bán kính uốn và đường đi của cáp. Các trường hợp cáp bị kéo căng, đè nén, uốn gấp, bó quá chặt hoặc đi gần nguồn gây nhiễu phải được ghi nhận. Cáp cần được bố trí trong máng, nẹp hoặc thang cáp phù hợp; không nên treo tự do, nằm trên sàn hoặc chắn lối đi.

#### 6.2.1.3. Đo kiểm chất lượng

Không thể kết luận chất lượng cáp chỉ bằng quan sát. Khi cần xác nhận, phải sử dụng thiết bị kiểm tra phù hợp để phát hiện đứt mạch, chập mạch, đảo cặp hoặc các vấn đề truyền dẫn. Kết quả đo phải gắn với mã tuyến cáp, thời điểm, thiết bị đo và người thực hiện.

### 6.2.2. Đánh giá tủ mạng

#### 6.2.2.1. Vị trí và môi trường

Tủ mạng cần được đặt tại nơi khô ráo, thông thoáng, an toàn và hạn chế người không có nhiệm vụ tiếp cận. Không nên đặt tủ tại vị trí dễ ngập nước, nhiều bụi, nhiệt độ cao hoặc gần nguồn nhiệt. Vị trí tủ phải phù hợp với đường đi cáp, nguồn điện, khả năng làm mát, bảo trì và mở rộng.

#### 6.2.2.2. Không gian và thông gió

Cần kiểm tra kích thước tủ, số đơn vị rack đã sử dụng và không gian còn trống. Thiết bị không nên đặt chồng trực tiếp hoặc bố trí quá sát làm cản trở thông gió. Quạt, khe thoát nhiệt và nhiệt độ trong tủ cần được kiểm tra. Các dấu hiệu như thiết bị quá nóng, quạt phát tiếng bất thường hoặc bụi bám nhiều phải được ghi nhận.

#### 6.2.2.3. Quản lý cáp và an toàn

Cáp trong tủ cần được gắn nhãn, phân loại và sắp xếp bằng thanh quản lý cáp. Patch cord không nên che cửa hút gió hoặc gây khó khăn khi tháo lắp thiết bị. Tủ cần có khóa và được quản lý quyền tiếp cận. Không sử dụng tủ mạng để chứa giấy tờ, vật liệu dễ cháy hoặc thiết bị không liên quan.

Quản trị mạng nâng cao Trang 151

### 6.2.3. Đánh giá switch

#### 6.2.3.1. Thông tin và tình trạng cổng

Đối với mỗi switch, cần ghi hãng sản xuất, model, số serial, số cổng, tốc độ cổng, phiên bản firmware và vai trò trong hệ thống. Cần thống kê số cổng đang sử dụng, còn trống, bị lỗi hoặc bị vô hiệu hóa. Trạng thái cổng phải được đối chiếu với bảng đấu nối và thiết bị thực tế.

#### 6.2.3.2. Uplink và mô hình kết nối

Cần xác định cổng uplink, tốc độ và thiết bị kết nối phía trên. Uplink phải đủ khả năng đáp ứng lưu lượng tổng hợp của người dùng và dịch vụ. Nhiều switch nhỏ nối tiếp làm tăng điểm lỗi và khiến uplink cuối cùng phải gánh nhiều lưu lượng. Cần phát hiện các chuỗi switch không kiểm soát, kết nối vòng hoặc uplink có tốc độ thấp.

#### 6.2.3.3. VLAN và quản trị

Cần kiểm tra khả năng hỗ trợ VLAN, STP, giám sát, ghi log và quản trị tập trung. VLAN trên mỗi cổng phải phù hợp với thiết bị và mục đích sử dụng. Các cổng quan trọng nên có mô tả rõ ràng; cổng không sử dụng cần được quản lý theo chính sách của đơn vị.

#### 6.2.3.4. Khả năng cấp nguồn PoE

Đối với switch PoE, phải đánh giá cả số cổng và tổng công suất PoE. Switch có đủ cổng nhưng PoE budget thấp vẫn có thể không cấp đủ nguồn cho access point, camera và điện thoại IP. Tổng công suất yêu cầu được tính theo số lượng, công suất tối đa của từng thiết bị và phần dự phòng mở rộng.

### 6.2.4. Đánh giá router

#### 6.2.4.1. Vai trò và kết nối

Cần xác định router đang thực hiện các chức năng như kết nối Internet, định tuyến, NAT, VPN hoặc kết nối WAN. Mỗi interface cần được ghi nhận địa chỉ mạng, tốc độ, trạng thái và thiết bị kết nối. Thông tin này giúp xác định đường đi của lưu lượng và phạm vi ảnh hưởng khi một interface hoặc đường truyền gặp sự cố.

#### 6.2.4.2. Năng lực xử lý

Năng lực của router phải phù hợp với băng thông, số người dùng và các chức năng đang vận hành. Những dấu hiệu quá tải gồm CPU thường xuyên cao, thiếu bộ nhớ, độ trễ tăng hoặc tốc độ thực tế thấp hơn khả năng của đường truyền. Không nên đánh giá năng lực chỉ dựa vào tốc độ cổng vật lý vì NAT, VPN, lọc lưu lượng và ghi log cũng tiêu tốn tài nguyên.

#### 6.2.4.3. Định tuyến và dự phòng

Cần kiểm tra các tuyến mạng, default route và cơ chế chuyển sang đường truyền dự phòng. Các tuyến không còn sử dụng, mạng bị chồng lấn hoặc cấu hình thiếu tài liệu phải được tiếp tục xác minh. Phiên bản firmware và tình trạng hỗ trợ của nhà sản xuất cũng cần được ghi nhận. Thiết bị hết vòng đời hoặc không còn nhận bản vá là một rủi ro cần xem xét.

Quản trị mạng nâng cao Trang 152

### 6.2.5. Đánh giá access point

#### 6.2.5.1. Vị trí và vùng phủ

Access point phải được bố trí phù hợp với vùng phủ, mật độ người dùng và vật cản. Không nên đặt thiết bị trong tủ kín, sau vật kim loại hoặc tại vị trí bị che khuất. Chất lượng vùng phủ phải được xác nhận bằng kết quả đo, không chỉ dựa vào vị trí thiết bị trên sơ đồ.

#### 6.2.5.2. Cấu hình Wi-Fi

Cần ghi nhận chuẩn Wi-Fi, băng tần, SSID, VLAN, kênh, độ rộng kênh, công suất phát và số thiết bị kết nối. Các access point sử dụng kênh chồng lấn hoặc công suất phát không phù hợp có thể gây nhiễu và giảm chất lượng kết nối. Wi-Fi dành cho cán bộ, khách và thiết bị IoT nên được phân vùng phù hợp. Không nên sử dụng chung một SSID, mật khẩu và vùng mạng cho tất cả đối tượng.

#### 6.2.5.3. Nguồn cấp

Cần xác định access point sử dụng PoE, PoE injector hay bộ nguồn riêng. Nếu cấp nguồn bằng PoE, phải kiểm tra cổng switch, chuẩn PoE và công suất còn lại của switch. Việc đề xuất bổ sung access point phải đồng thời xem xét khả năng đi cáp và cấp nguồn.

### 6.2.6. Đánh giá nguồn điện

#### 6.2.6.1. Nguồn cấp và phân bố tải

Cần xác định nguồn điện cấp cho từng tủ mạng, PDU và thiết bị. Nguồn phải ổn định, đủ tải và được bố trí an toàn. Tổng công suất của switch, router, firewall và các thiết bị khác phải được so sánh với khả năng chịu tải của ổ cắm, PDU và mạch điện. Việc bổ sung switch PoE có thể làm tăng đáng kể công suất tiêu thụ.

#### 6.2.6.2. An toàn điện

Không nên sử dụng ổ cắm lỏng, dây nối tạm, ổ chia kém chất lượng hoặc dùng chung nguồn với thiết bị công suất lớn. Dây nguồn phải được bố trí gọn, không hở và không nằm tại vị trí dễ va chạm. Các dấu hiệu cháy sém, phát nhiệt, ổ cắm lỏng hoặc dây dẫn hư hỏng phải được ghi nhận và chuyển cho người có chuyên môn xử lý.

### 6.2.7. Đánh giá UPS

#### 6.2.7.1. Công suất và mức tải

Đối với mỗi UPS, cần ghi hãng sản xuất, model, công suất, ngày lắp đặt và các thiết bị đang được cấp nguồn. Mức tải hiện tại phải được so sánh với khả năng của UPS. Không nên vận hành UPS liên tục gần mức tải tối đa vì sẽ làm giảm thời gian lưu điện và hạn chế khả năng bổ sung thiết bị.

#### 6.2.7.2. Thời gian lưu điện

Thời gian lưu điện cần được xác định theo mức tải thực tế và yêu cầu của đơn vị. UPS có công suất lớn nhưng pin suy giảm vẫn có thể chỉ duy trì hệ thống trong thời gian ngắn. Đơn vị cần xác định UPS phải đủ thời gian để vượt qua mất điện ngắn hạn, duy trì dịch vụ quan trọng hay tắt thiết bị an toàn.

Quản trị mạng nâng cao Trang 153

#### 6.2.7.3. Pin và bảo trì

Cần kiểm tra cảnh báo pin, ngày thay pin, kết quả tự kiểm tra và lịch bảo trì. Các dấu hiệu như pin phồng, UPS phát nhiệt, có mùi bất thường hoặc thường xuyên báo lỗi phải được xử lý kịp thời. Nếu UPS hỗ trợ quản trị, cần theo dõi tải, điện áp, trạng thái pin, nhiệt độ và cảnh báo mất điện.

### 6.2.8. Tổng hợp kết quả đánh giá

Sau khi đánh giá, mỗi hạng mục được phân loại thành:

- Đạt: đáp ứng yêu cầu;

- Cần theo dõi: vẫn hoạt động nhưng ít dự phòng hoặc có dấu hiệu suy giảm;

- Cần khắc phục: có bất cập ảnh hưởng đến vận hành;

- Cần nâng cấp hoặc thay thế: không đáp ứng yêu cầu hoặc có rủi ro cao;

- Cần đo thêm: chưa đủ bằng chứng để kết luận.

Mỗi phát hiện cần ghi mã hạng mục, hiện trạng, bằng chứng, tác động, mức độ ưu tiên và đề xuất xử lý. Kết quả phải được đối chiếu với danh mục thiết bị, bảng đấu nối và sơ đồ mạng trước khi xây dựng phương án cải tạo.

## 6.3. Nhận biết các bất cập phổ biến trong mạng LAN

Trong quá trình khảo sát, nhóm thực hiện cần nhận biết những bất cập ảnh hưởng đến hiệu năng, khả năng bảo trì và an toàn của mạng LAN. Mỗi bất cập phải được ghi nhận bằng bằng chứng cụ thể, xác định tác động và đề xuất hướng xử lý phù hợp.

### 6.3.1. Switch nối chồng tầng

#### 6.3.1.1. Dấu hiệu nhận biết

Switch nối chồng tầng là tình trạng nhiều switch nhỏ được kết nối tuần tự, trong đó switch phía sau phải đi qua một hoặc nhiều switch trung gian để đến mạng trung tâm. Mô hình này thường xuất hiện khi đơn vị bổ sung thiết bị theo nhu cầu phát sinh nhưng không thiết kế lại hạ tầng. Các dấu hiệu thường gặp gồm:

- Nhiều switch nhỏ đặt tại các phòng khác nhau;

- Switch sau kết nối vào cổng access của switch trước;

- Không xác định rõ uplink của từng switch;

- Uplink cuối cùng phải gánh lưu lượng của nhiều nhóm người dùng;

- Thiết bị được đặt dưới bàn, trên trần hoặc tại vị trí khó bảo trì;

- Không có tài liệu thể hiện thứ tự kết nối.

#### 6.3.1.2. Tác động

Switch nối tiếp làm tăng số điểm lỗi và gây khó khăn khi xác định vị trí sự cố. Nếu một switch trung gian hoặc uplink bị lỗi, toàn bộ thiết bị phía sau có thể mất kết nối. Uplink tốc độ thấp còn có thể trở thành điểm nghẽn. Việc đấu nối không kiểm soát cũng làm tăng nguy cơ tạo vòng lặp và gây gián đoạn toàn mạng. Quản trị mạng nâng cao Trang 154

#### 6.3.1.3. Hướng khắc phục

Cần xác định lại toàn bộ đường uplink và chuyển dần sang topology hình sao hoặc mô hình phân tầng rõ ràng. Các switch truy cập nên kết nối trực tiếp về switch trung tâm hoặc switch phân phối phù hợp. Mỗi switch và uplink phải được gắn mã, có mô tả cổng và được cập nhật trên sơ đồ. Đồng thời, cần kiểm tra cơ chế STP và năng lực uplink trước khi triển khai.

### 6.3.2. Thiếu sơ đồ mạng

#### 6.3.2.1. Dấu hiệu nhận biết

Hệ thống được xem là thiếu hồ sơ khi không có sơ đồ mạng hoặc sơ đồ hiện có không còn khớp với thực tế. Một số trường hợp chỉ lưu sơ đồ trong máy tính cá nhân, không có phiên bản, ngày cập nhật hoặc người chịu trách nhiệm. Thiếu sơ đồ khiến người quản trị không xác định được thiết bị, đường truyền, VLAN, subnet và mối quan hệ kết nối giữa các khu vực.

#### 6.3.2.2. Tác động

Khi xảy ra sự cố, kỹ thuật viên phải kiểm tra lại từ đầu, làm tăng thời gian khôi phục. Việc nâng cấp cũng dễ dẫn đến cắm nhầm cổng, cấu hình sai hoặc bỏ sót các hệ thống phụ thuộc. Kiến thức về mạng có thể chỉ nằm ở một cá nhân, tạo rủi ro khi người đó nghỉ việc hoặc không có mặt.

#### 6.3.2.3. Hướng khắc phục

Cần xây dựng tối thiểu hai loại sơ đồ:

- Sơ đồ vật lý: thể hiện vị trí tủ, thiết bị, cổng, cáp và uplink;

- Sơ đồ logic: thể hiện VLAN, subnet, gateway, DHCP, route và các vùng mạng.

Sơ đồ phải có tên, phiên bản, ngày cập nhật và người phụ trách. Mã thiết bị và interface trên hai sơ đồ phải thống nhất với danh mục thiết bị.

### 6.3.3. Địa chỉ IP đặt tùy ý

#### 6.3.3.1. Dấu hiệu nhận biết

IP đặt tùy ý là tình trạng người dùng hoặc kỹ thuật viên tự gán địa chỉ mà không theo kế hoạch thống nhất. Địa chỉ tĩnh và động có thể nằm chung phạm vi, không có danh sách quản lý hoặc không biết thiết bị nào đang sử dụng địa chỉ nào. Các dấu hiệu phổ biến gồm trùng địa chỉ IP, thường xuyên phải đổi IP thủ công, DHCP pool không rõ ràng hoặc thiết bị sử dụng địa chỉ ngoài phạm vi quy hoạch.

#### 6.3.3.2. Tác động

Việc quản lý IP không thống nhất dễ gây xung đột địa chỉ, mất kết nối và khó xác định thiết bị. Khi thay đổi gateway, DNS hoặc subnet, người quản trị phải kiểm tra từng máy, làm tăng thời gian và nguy cơ sai sót. Địa chỉ đặt tùy ý cũng làm giảm khả năng giám sát, kiểm soát truy cập và truy vết sự cố.

#### 6.3.3.3. Hướng khắc phục

Cần xây dựng IP Plan thể hiện subnet, gateway, DHCP pool, vùng địa chỉ tĩnh, reservation và mục đích sử dụng. Thiết bị hạ tầng như switch, router, access point, camera và máy chủ cần có nguyên tắc cấp địa chỉ rõ ràng.

Quản trị mạng nâng cao Trang 155 Không nên gán địa chỉ tĩnh nằm trong DHCP pool nếu không có reservation hoặc cơ chế loại trừ phù hợp.

### 6.3.4. Wi-Fi dùng chung

#### 6.3.4.1. Dấu hiệu nhận biết

Wi-Fi dùng chung là tình trạng cán bộ, khách và thiết bị IoT sử dụng cùng một SSID, mật khẩu và vùng mạng. Mật khẩu có thể được chia sẻ rộng rãi, ít thay đổi và không xác định được người đang kết nối. Trong một số hệ thống, nhiều access point phát cùng SSID nhưng được cấu hình riêng lẻ, không có cơ chế quản trị tập trung hoặc kiểm soát roaming.

#### 6.3.4.2. Tác động

Người dùng khách có thể tiếp cận các thiết bị nội bộ nếu không có chính sách ngăn chặn phù hợp. Khi mật khẩu bị lộ, đơn vị khó xác định nguồn truy cập và phải thay đổi cấu hình trên nhiều thiết bị. Thiết bị IoT hoặc camera có mức độ tin cậy thấp hơn máy tính nghiệp vụ. Việc đặt chung trong một vùng mạng làm tăng phạm vi ảnh hưởng nếu một thiết bị bị xâm nhập.

#### 6.3.4.3. Hướng khắc phục

Cần phân tách Wi-Fi theo nhóm đối tượng, chẳng hạn Wi-Fi cán bộ, Wi-Fi khách và Wi-Fi dành cho thiết bị IoT. Mỗi nhóm nên được ánh xạ vào VLAN và chính sách truy cập phù hợp. Wi-Fi khách chỉ nên được phép truy cập Internet và phải được hạn chế kết nối đến mạng nội bộ. Cơ chế xác thực cần được lựa chọn theo yêu cầu bảo mật và khả năng quản lý của đơn vị.

### 6.3.5. Mạng không được phân vùng

#### 6.3.5.1. Dấu hiệu nhận biết

Mạng không phân vùng là tình trạng máy tính cán bộ, máy chủ, camera, access point, thiết bị IoT và khách cùng nằm trong một broadcast domain hoặc có thể truy cập lẫn nhau mà không có kiểm soát rõ ràng. Dấu hiệu thường gặp là toàn bộ thiết bị sử dụng cùng một subnet, switch không cấu hình VLAN hoặc router/firewall không có chính sách giữa các nhóm mạng.

#### 6.3.5.2. Tác động

Broadcast và lưu lượng không cần thiết có thể lan rộng trong toàn mạng. Khi một thiết bị gặp lỗi hoặc bị xâm nhập, sự cố có khả năng ảnh hưởng đến nhiều hệ thống khác. Việc không phân vùng cũng gây khó khăn khi áp dụng chính sách truy cập, giám sát lưu lượng và xác định nguồn phát sinh sự cố.

#### 6.3.5.3. Hướng khắc phục

Cần phân vùng mạng dựa trên chức năng, mức độ tin cậy và yêu cầu truy cập. Các nhóm có thể gồm:

- Mạng quản trị;

- Mạng cán bộ;

- Mạng máy chủ;

- Mạng camera;

Quản trị mạng nâng cao Trang 156

- Mạng Wi-Fi khách;

- Mạng thiết bị IoT.

Mỗi vùng cần có VLAN, subnet, gateway và chính sách truy cập rõ ràng. Không nên tạo quá nhiều VLAN nếu đơn vị không có khả năng quản trị, nhưng phải bảo đảm các nhóm có mức độ tin cậy khác nhau được tách biệt.

### 6.3.6. Không có bảng đấu nối

#### 6.3.6.1. Dấu hiệu nhận biết

Hệ thống không có bảng đấu nối khi không thể xác định ổ cắm tại phòng đang kết nối đến cổng nào trên patch panel và switch. Cáp có thể không có nhãn, sử dụng nhãn trùng hoặc nhãn không khớp giữa hai đầu. Trong tủ mạng, patch cord thường được cắm tùy ý, không có mô tả cổng và không được cập nhật sau khi thay đổi.

#### 6.3.6.2. Tác động

Khi cần xử lý sự cố, kỹ thuật viên phải dò từng tuyến cáp, gây mất thời gian và có nguy cơ làm gián đoạn thiết bị khác. Việc chuyển vị trí, bổ sung người dùng hoặc thay switch cũng khó thực hiện chính xác. Thiếu bảng đấu nối khiến sơ đồ vật lý không thể kiểm tra chéo với hiện trạng.

#### 6.3.6.3. Hướng khắc phục

Cần xây dựng bảng đấu nối thể hiện tối thiểu:

- Mã phòng và ổ cắm;

- Mã tuyến cáp;

- Cổng patch panel;

- Cổng switch;

- Thiết bị đang kết nối;

- Trạng thái sử dụng;

- Ngày cập nhật.

Sau khi lập bảng, cần chọn ngẫu nhiên một số điểm mạng để truy vết từ ổ cắm đến cổng switch. Chỉ khi kết quả kiểm tra khớp với hồ sơ mới được xem là đã xác nhận.

### 6.3.7. Tổng hợp và ưu tiên xử lý

Mỗi bất cập cần được ghi thành một phát hiện riêng, bao gồm hiện trạng, bằng chứng, tác động, mức độ ưu tiên và đề xuất xử lý. Không nên ghi nhận xét chung chung như “mạng chưa tốt” hoặc “hệ thống thiếu an toàn”. Thứ tự xử lý nên dựa trên phạm vi ảnh hưởng, mức độ gián đoạn, nguy cơ an toàn thông tin, chi phí và khả năng triển khai. Những vấn đề liên quan đến nguồn điện không an toàn, vòng lặp mạng, thiết bị không rõ vị trí hoặc nguy cơ mất kết nối diện rộng cần được ưu tiên trước. Việc chuẩn hóa nhãn, sơ đồ, bảng đấu nối và kế hoạch địa chỉ IP thường có chi phí thấp nhưng mang lại hiệu quả nhanh. Đây là các công việc nên được thực hiện trước hoặc song song với quá trình mua sắm thiết bị mới.

## 6.4. Nguyên tắc thiết kế sơ đồ mạng vật lý và mạng logic

Quản trị mạng nâng cao Trang 157 Sơ đồ mạng là tài liệu mô tả cấu trúc và hoạt động của hệ thống. Trong đó, sơ đồ vật lý thể hiện thiết bị được đặt ở đâu và kết nối như thế nào; sơ đồ logic thể hiện cách mạng được phân vùng, cấp địa chỉ và định tuyến. Hai loại sơ đồ trình bày các khía cạnh khác nhau nhưng phải sử dụng thống nhất mã thiết bị, tên interface và thông tin kết nối.

### 6.4.1. Nguyên tắc chung

#### 6.4.1.1. Dựa trên dữ liệu khảo sát

Sơ đồ phải được xây dựng từ danh mục thiết bị, bảng đấu nối, mặt bằng, kế hoạch địa chỉ và kết quả khảo sát đã được xác nhận. Không đưa thông tin giả định vào sơ đồ như dữ kiện thực tế. Nếu sử dụng giả định để xây dựng phương án đề xuất, cần ghi rõ nội dung, lý do và người phê duyệt.

#### 6.4.1.2. Sử dụng mã thống nhất

Mỗi phòng, tủ mạng, thiết bị và tuyến kết nối phải có mã duy nhất. Ví dụ:

- RACK-T1-01: tủ mạng tầng 1;

- SW-CORE-01: switch trung tâm;

- SW-T1-01: switch tầng 1;

- AP-T1-01: access point thứ nhất tại tầng 1;

- SRV-APP-01: máy chủ ứng dụng.

Mã trên sơ đồ phải thống nhất với danh mục thiết bị, bảng đấu nối, cấu hình và nhãn thực tế.

#### 6.4.1.3. Trình bày rõ ràng

Sơ đồ cần có bố cục dễ đọc, đường kết nối rõ ràng và hạn chế giao cắt. Các ký hiệu, màu sắc và kiểu đường nối phải được sử dụng nhất quán. Mỗi sơ đồ cần có tên, phiên bản, ngày cập nhật, người thực hiện và chú giải ký hiệu. Không nên đưa quá nhiều thông tin vào một sơ đồ khiến người đọc khó theo dõi.

#### 6.4.1.4. Phân biệt hiện trạng và đề xuất

Sơ đồ hiện trạng và sơ đồ đề xuất phải được tách riêng hoặc có ký hiệu phân biệt rõ ràng:

- As-is: hệ thống đang tồn tại;

- To-be/as-designed: phương án thiết kế đề xuất;

- As-built: hệ thống thực tế sau khi triển khai.

Không sử dụng sơ đồ đề xuất thay cho hồ sơ hiện trạng hoặc gọi sơ đồ thiết kế là as-built khi hệ thống chưa được thi công và nghiệm thu.

### 6.4.2. Thiết kế sơ đồ mạng vật lý

#### 6.4.2.1. Mục đích

Sơ đồ vật lý trả lời các câu hỏi: thiết bị đặt ở đâu, cáp đi như thế nào, các thiết bị kết nối qua cổng nào và sử dụng nguồn điện nào. Sơ đồ này được sử dụng khi thi công, đấu nối, thay cáp, thay thiết bị và xử lý sự cố đường truyền vật lý.

Quản trị mạng nâng cao Trang 158

#### 6.4.2.2. Thể hiện vị trí thiết bị

Sơ đồ cần thể hiện vị trí của phòng, tầng, tủ mạng, patch panel, switch, router, firewall, access point, máy chủ và các thiết bị quan trọng. Thiết bị nên được nhóm theo tòa nhà, tầng hoặc tủ mạng để người đọc dễ xác định vị trí. Không nên đặt biểu tượng tùy ý mà không thể liên hệ với mặt bằng thực tế.

#### 6.4.2.3. Thể hiện cổng và liên kết

Mỗi liên kết quan trọng cần ghi rõ:

- Thiết bị và cổng tại hai đầu;

- Loại cáp;

- Tốc độ liên kết;

- Vai trò của kết nối;

- Đường chính hoặc dự phòng.

Ví dụ:

```text
SW-T1-01 Gi1/0/24 ↔ SW-CORE-01 Gi1/0/1 – Uplink 1 Gb/s
```

Đối với cáp quang, cần ghi loại sợi, số lượng lõi sử dụng và module quang nếu thông tin này cần thiết cho thi công, vận hành.

#### 6.4.2.4. Thể hiện tủ mạng và nguồn

Trong sơ đồ chi tiết, cần chỉ ra thiết bị nằm trong tủ nào, kết nối đến patch panel nào và sử dụng PDU hoặc UPS nào. Các thiết bị dùng PoE như access point, camera hoặc điện thoại IP phải được thể hiện kết nối đến switch PoE tương ứng. Điều này giúp kiểm tra số cổng và công suất PoE.

#### 6.4.2.5. Bố trí theo cấu trúc phù hợp

Nên ưu tiên topology hình sao hoặc mô hình phân tầng rõ ràng. Switch truy cập được kết nối về switch trung tâm hoặc switch phân phối phù hợp. Hạn chế nhiều switch nhỏ nối tiếp vì làm tăng điểm lỗi và gây khó khăn khi bảo trì. Nếu bắt buộc phải nối tiếp, sơ đồ phải thể hiện rõ thứ tự, uplink và phạm vi ảnh hưởng khi một thiết bị gặp sự cố.

### 6.4.3. Thiết kế sơ đồ mạng logic

#### 6.4.3.1. Mục đích

Sơ đồ logic trả lời các câu hỏi: mạng được phân vùng như thế nào, thiết bị thuộc subnet nào, gateway nằm ở đâu và lưu lượng được định tuyến hoặc kiểm soát ra sao. Sơ đồ này được sử dụng khi cấu hình thiết bị, phân tích luồng dữ liệu, kiểm soát truy cập và xử lý sự cố kết nối giữa các vùng mạng.

#### 6.4.3.2. Thể hiện VLAN và subnet

Mỗi vùng mạng cần thể hiện tối thiểu:

- Tên vùng;

- VLAN ID;

- Subnet;

- Gateway;

- Mục đích sử dụng;

Quản trị mạng nâng cao Trang 159

- Nhóm thiết bị hoặc người dùng.

Ví dụ:

**Vùng mạng VLAN Subnet Gateway**

Quản trị 10 192.168.10.0/24 192.168.10.1 Cán bộ 20 192.168.20.0/24 192.168.20.1 Camera 30 192.168.30.0/24 192.168.30.1 Wi-Fi khách 40 192.168.40.0/24 192.168.40.1 Địa chỉ trong ví dụ chỉ mang tính minh họa. Khi triển khai phải sử dụng IP Plan đã được phê duyệt.

#### 6.4.3.3. Thể hiện các dịch vụ mạng

Sơ đồ cần chỉ rõ vị trí logic của các dịch vụ như DHCP, DNS, xác thực, giám sát, máy chủ ứng dụng và kết nối Internet. Nếu DHCP phục vụ nhiều VLAN, cần thể hiện thiết bị thực hiện DHCP relay hoặc đường đi của yêu cầu cấp địa chỉ. Các kết nối VPN, WAN hoặc mạng chuyên dùng cũng phải được thể hiện theo phạm vi của sơ đồ.

#### 6.4.3.4. Thể hiện định tuyến và ranh giới an toàn

Cần thể hiện thiết bị thực hiện định tuyến giữa các VLAN, default route và đường đi ra Internet hoặc WAN. Router, firewall và các vùng an toàn phải được đặt tại vị trí logic rõ ràng. Những vùng có mức độ tin cậy khác nhau như mạng cán bộ, máy chủ, camera, IoT và Wi-Fi khách cần được phân tách. Sơ đồ cũng nên chỉ ra nơi áp dụng firewall rule hoặc chính sách kiểm soát truy cập.

#### 6.4.3.5. Thể hiện các luồng quan trọng

Không cần biểu diễn mọi kết nối giữa các thiết bị. Nên tập trung vào các luồng quan trọng, chẳng hạn:

- Người dùng truy cập hệ thống nghiệp vụ;

- Camera gửi dữ liệu đến máy ghi hình;

- Wi-Fi khách truy cập Internet;

- Thiết bị quản trị truy cập switch và access point;

- Chi nhánh kết nối về trụ sở chính.

Mỗi luồng cần thể hiện nguồn, đích, dịch vụ và điểm kiểm soát. Những luồng bị cấm hoặc giới hạn cũng có thể được ghi chú để làm rõ chính sách.

### 6.4.4. Bảo đảm sự thống nhất giữa hai sơ đồ

Sơ đồ vật lý và logic phải sử dụng chung mã thiết bị và interface. Nếu sơ đồ vật lý ghi uplink của SW-T1-01 kết nối đến SW-CORE-01, sơ đồ logic không được thể hiện đường đi qua một thiết bị khác nếu không có giải thích. Sau khi hoàn thành, cần kiểm tra chéo:

- Thiết bị trên sơ đồ có trong danh mục;

Quản trị mạng nâng cao Trang 160

- Cổng và uplink khớp với bảng đấu nối;

- VLAN khớp với vai trò của cổng;

- Subnet và gateway khớp với IP Plan;

- Access point khớp với SSID và VLAN;

- Đường dự phòng được thể hiện đúng;

- Không có thiết bị, cổng hoặc mạng bị trùng mã.

### 6.4.5. Quản lý và cập nhật sơ đồ

Mỗi sơ đồ phải có tên, phiên bản, ngày cập nhật và người chịu trách nhiệm. Khi thay đổi thiết bị, cổng, VLAN, subnet hoặc đường truyền, sơ đồ phải được cập nhật cùng với các tài liệu liên quan. Không nên lưu sơ đồ chỉ trên máy tính cá nhân. Bản chính cần được lưu tại vị trí dùng chung, có kiểm soát truy cập và lịch sử phiên bản. Sơ đồ không được chứa mật khẩu, khóa bí mật hoặc thông tin xác thực. Nếu tài liệu có địa chỉ quản trị hoặc thông tin nhạy cảm, cần phân loại và giới hạn người được phép truy cập.

## 6.5. Xác định vị trí thiết bị và khả năng dự phòng

Việc lựa chọn vị trí tủ mạng, switch, access point và điểm kết nối tập trung phải dựa trên kết quả khảo sát mặt bằng, số lượng thiết bị, chiều dài cáp, nguồn điện, vùng phủ Wi-Fi và yêu cầu mở rộng. Không nên lựa chọn vị trí chỉ vì thuận tiện lắp đặt hoặc có sẵn ổ điện.

### 6.5.1. Xác định vị trí tủ mạng

Tủ mạng nên được đặt tại vị trí tương đối trung tâm so với khu vực phục vụ để hạn chế chiều dài cáp và thuận lợi cho việc đấu nối. Khu vực đặt tủ phải khô ráo, thông thoáng, ít bụi, không bị ánh nắng chiếu trực tiếp và hạn chế nguy cơ ngập nước. Tủ cần có nguồn điện ổn định, UPS, thông gió và khả năng tiếp địa phù hợp. Không nên đặt tủ gần thiết bị sinh nhiệt, nguồn gây nhiễu điện từ, đường ống nước hoặc khu vực nhiều người qua lại. Cửa tủ phải có khóa và quyền tiếp cận cần được quản lý. Kích thước tủ phải đủ cho patch panel, switch, router, firewall, PDU, UPS và bộ phận quản lý cáp. Ngoài không gian đang sử dụng, cần dành vị trí cho thiết bị bổ sung trong tương lai.

### 6.5.2. Xác định vị trí switch

Switch truy cập thường được đặt trong tủ mạng gần khu vực người dùng. Vị trí này giúp rút ngắn tuyến cáp, thuận tiện quản lý nguồn điện và bảo vệ thiết bị khỏi tác động bên ngoài. Số lượng và vị trí switch được xác định dựa trên:

- Số điểm mạng của từng khu vực;

- Chiều dài các tuyến cáp;

- Số cổng uplink;

- Số cổng PoE;

- Tổng công suất PoE;

- Nhu cầu mở rộng;

- Khoảng cách đến switch trung tâm.

Quản trị mạng nâng cao Trang 161 Nên ưu tiên kết nối switch truy cập trực tiếp về switch trung tâm hoặc switch phân phối theo topology hình sao. Hạn chế đặt switch nhỏ dưới bàn, trên trần hoặc nối tiếp qua nhiều tầng vì khó quản lý và làm tăng điểm lỗi.

### 6.5.3. Xác định vị trí access point

Access point cần được bố trí dựa trên vùng phủ, mật độ người dùng, vật cản và mức độ nhiễu. Thiết bị nên được đặt tại vị trí cao, tương đối thoáng và gần trung tâm khu vực cần phục vụ. Không nên đặt access point trong tủ kín, sau vật kim loại, sát tường bê tông dày, gần thiết bị gây nhiễu hoặc tại vị trí bị che khuất. Những khu vực có nhiều người dùng như phòng họp, sảnh chờ và bộ phận Một cửa có thể cần access point riêng. Vị trí access point trên sơ đồ chỉ là phương án ban đầu. Sau khi lắp đặt, cần đo mức tín hiệu, nhiễu, độ trễ và khả năng chuyển vùng để hiệu chỉnh vị trí, kênh và công suất phát. Nếu access point sử dụng PoE, phải kiểm tra khoảng cách cáp, cổng switch, chuẩn PoE và công suất còn lại của switch.

### 6.5.4. Xác định điểm kết nối tập trung

Điểm kết nối tập trung là nơi tập hợp các liên kết từ tủ mạng, switch truy cập, đường truyền và các hệ thống quan trọng. Vị trí này thường đặt switch trung tâm, router, firewall, thiết bị của nhà cung cấp và các kết nối đến máy chủ hoặc trung tâm dữ liệu. Điểm kết nối tập trung cần bảo đảm:

- Có đủ cổng và băng thông uplink;

- Có không gian cho thiết bị mở rộng;

- Có nguồn điện và UPS ổn định;

- Có thông gió và kiểm soát nhiệt độ;

- Có biện pháp bảo vệ vật lý;

- Thuận tiện kết nối đến các tầng và khu vực;

- Có khả năng giám sát và bảo trì.

Các liên kết từ switch truy cập nên tập trung về điểm này theo mô hình hình sao hoặc phân tầng rõ ràng. Cần hạn chế chuỗi switch nối tiếp hoặc các kết nối không được ghi nhận trên sơ đồ.

### 6.5.5. Đánh giá khả năng dự phòng

#### 6.5.5.1. Dự phòng cổng

Số cổng switch phải đáp ứng thiết bị hiện tại, uplink và nhu cầu mở rộng. Không nên lựa chọn switch chỉ vừa đủ số cổng đang sử dụng. Số cổng yêu cầu được xác định theo công thức:

Pyeˆu caˆˋu=Phiện tại+Puplink+Pdự phoˋng Tỷ lệ dự phòng cần căn cứ vào kế hoạch tăng trưởng và ngân sách của đơn vị.

#### 6.5.5.2. Dự phòng công suất PoE

Switch PoE phải còn đủ công suất để bổ sung access point, camera hoặc điện thoại IP. Cần so sánh tổng công suất tối đa của thiết bị với PoE budget của switch và dành một phần công suất cho mở rộng. Quản trị mạng nâng cao Trang 162

#### 6.5.5.3. Dự phòng uplink

Uplink phải đủ băng thông cho lưu lượng tổng hợp. Với khu vực quan trọng, có thể xem xét nhiều uplink, liên kết tổng hợp hoặc đường truyền dự phòng nếu thiết bị và kiến trúc hỗ trợ. Các đường dự phòng không nên đi chung hoàn toàn một tuyến vật lý, vì sự cố cáp, nguồn hoặc tủ mạng vẫn có thể làm gián đoạn cả hai đường.

#### 6.5.5.4. Dự phòng nguồn điện

Các thiết bị quan trọng cần được cấp nguồn qua UPS. Công suất và thời gian lưu điện của UPS phải phù hợp với tải thực tế. Khi cần mức sẵn sàng cao, có thể xem xét hai nguồn điện, PDU riêng hoặc thiết bị có nguồn kép. Tuy nhiên, phương án dự phòng phải phù hợp với mức độ quan trọng và ngân sách của đơn vị.

#### 6.5.5.5. Dự phòng thiết bị và vị trí

Cần dành không gian trong tủ, vị trí trên patch panel và khả năng làm mát cho thiết bị bổ sung. Với hệ thống quan trọng, có thể chuẩn bị thiết bị thay thế, module quang, patch cord và bộ nguồn dự phòng. Dự phòng không chỉ là mua thêm thiết bị. Phương án phải xác định điều kiện chuyển đổi, người thực hiện, thời gian khôi phục và cách kiểm tra sau khi chuyển sang hệ thống dự phòng.

### 6.5.6. Kiểm tra phương án bố trí

Sau khi lựa chọn vị trí, cần kiểm tra lại:

- Chiều dài và đường đi của cáp;

- Số điểm mạng và cổng switch;

- Công suất PoE;

- Khả năng phủ sóng Wi-Fi;

- Nguồn điện và UPS;

- Băng thông uplink;

- Không gian mở rộng;

- Điều kiện bảo trì;

- An toàn vật lý;

- Các điểm lỗi đơn.

Phương án chỉ được xem là phù hợp khi vị trí thiết bị, số lượng cổng, nguồn điện, vùng phủ và yêu cầu mở rộng thống nhất với dữ liệu khảo sát và sơ đồ mạng.

Quản trị mạng nâng cao Trang 163

---

[← Chương 05](Chuong-05.md) | [← Mục lục Giáo trình](README.md) | [← Trang chủ Repo](../README.md) | [Chương 07 →](Chuong-07.md)
