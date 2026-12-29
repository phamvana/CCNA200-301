# Chương 10: Thiết kế, bảo vệ và giám sát mô hình mạng LAN an toàn cho UBND xã/phường

> *Nguồn: Giáo trình **Quản trị mạng nâng cao – DTTYC** (Trang sách 234–241).*

---

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

1. Trình bày được yêu cầu, tiêu chí hoàn thành và cấu trúc cơ bản của hồ sơ thiết kế, cấu hình, vận hành hệ thống mạng LAN an toàn.

2. Giải thích được mối liên hệ giữa khảo sát hiện trạng, kiến trúc mạng, IP Plan, VLAN Plan, kiểm soát truy cập, giám sát và xử lý sự cố.

3. Rà soát được tính đầy đủ, thống nhất và khả thi của phương án thiết kế mạng.

4. Mô tả được vai trò của tường lửa pfSense tại lớp biên trong bảo vệ hệ thống mạng UBND xã/phường.

5. Phân biệt được các thành phần và chức năng cơ bản của WAN, LAN, VLAN, NAT và Firewall Rules.

6. Xây dựng được nguyên tắc kiểm soát truy cập giữa các VLAN hoặc vùng mạng theo đúng nhu cầu nghiệp vụ.

7. Thiết lập được các cấu hình pfSense cơ bản, bao gồm kết nối WAN/LAN, VLAN, NAT, quy tắc tường lửa và ghi nhật ký kết nối.

8. Trình bày được vai trò của ICMP, SNMP và Syslog trong hoạt động giám sát mạng tập trung.

9. Theo dõi được trạng thái thiết bị, độ trễ, tỷ lệ mất gói, tài nguyên hệ thống và lưu lượng mạng thông qua dashboard giám sát.

10. Thiết lập được ngưỡng và cảnh báo đối với một số sự cố mạng phổ biến.

11. Khai thác được nhật ký và dữ liệu giám sát để hỗ trợ phát hiện, xác định nguyên nhân và xử lý sự cố.

12. Hoàn thiện và trình bày được hồ sơ thiết kế, bảo vệ, giám sát và vận hành mô hình mạng LAN phù hợp với UBND xã/phường.

## 10.1. Hướng dẫn xây dựng hồ sơ thiết kế, cấu hình và vận hành hệ thống mạng

### 10.1.1. Yêu cầu chung đối với hồ sơ

Hồ sơ phải phản ánh đầy đủ quá trình khảo sát, thiết kế, cấu hình, kiểm thử, nghiệm thu và vận hành hệ thống mạng. Các tài liệu phải thống nhất về tên thiết bị, cổng kết nối, địa chỉ IP, VLAN, tuyến truyền, dịch vụ và chính sách truy cập. Nội dung phải đủ rõ để một nhóm kỹ thuật khác có thể tiếp nhận hệ thống mà không phải suy đoán thông tin. Mỗi yêu cầu cần có mã nhận diện và được liên kết với phương án thiết kế, cấu hình thực thi, phép kiểm thử và bằng chứng tương ứng. Hồ sơ không được chứa mật khẩu, khóa bí mật, chuỗi SNMP community hoặc thông tin xác thực đang sử dụng thực tế.

### 10.1.2. Thành phần của bộ hồ sơ

Bộ hồ sơ tối thiểu gồm báo cáo khảo sát, danh mục thiết bị, sơ đồ mạng vật lý, sơ đồ mạng logic, bảng quy hoạch địa chỉ IP và VLAN, bảng đấu nối cổng, ma trận kết nối, tệp cấu hình, bản sao lưu, kế hoạch kiểm thử, kết quả kiểm thử, tài liệu giám sát và quy trình vận hành. Tùy theo quy mô hệ thống, hồ sơ có thể bổ sung nhật ký thay đổi, biên bản xử lý sự cố, phương án dự phòng, danh sách đầu mối hỗ trợ và biên bản bàn giao. Mỗi tài liệu cần ghi rõ phiên bản, ngày cập nhật, người lập và người kiểm tra.

### 10.1.3. Hồ sơ khảo sát và yêu cầu

Hồ sơ khảo sát phải mô tả địa điểm triển khai, số lượng người dùng, thiết bị đầu cuối, ứng dụng nghiệp vụ, đường truyền, hạ tầng cáp, nguồn điện và các thiết bị hiện có. Các hạn chế về mặt bằng, kinh phí, nhân lực vận hành và thời gian triển khai cũng cần được ghi nhận. Yêu cầu hệ thống phải xác định rõ đối tượng sử dụng, dịch vụ cần cung cấp, mức độ ưu tiên, yêu cầu an toàn, hiệu năng, khả năng mở rộng, giám sát và phục hồi. Mỗi yêu cầu nên được gán mã để thuận tiện cho việc truy vết trong thiết kế và kiểm thử.

### 10.1.4. Hồ sơ thiết kế mạng vật lý

Hồ sơ thiết kế vật lý phải thể hiện vị trí và cách kết nối thực tế của firewall, router, switch, access point, máy chủ, UPS, tủ mạng và các đường truyền bên ngoài. Mỗi thiết bị cần có mã nhận diện thống nhất. Các đường kết nối phải ghi rõ tên cổng, loại liên kết, tốc độ và chế độ hoạt động. Trunk, uplink, access port và kết nối dự phòng cần được phân biệt rõ. Sơ đồ vật lý phải thống nhất với danh mục thiết bị và bảng đấu nối cổng.

### 10.1.5. Hồ sơ thiết kế mạng logic

Sơ đồ logic phải thể hiện các VLAN, subnet, gateway, vùng an toàn, tuyến kết nối, đường Internet, mạng truyền số liệu chuyên dùng và các dịch vụ chính. Sơ đồ cũng cần xác định thiết bị thực hiện inter-VLAN routing và vị trí áp dụng firewall, NAT, DHCP, giám sát và ghi log. Các luồng nghiệp vụ quan trọng nên được thể hiện rõ nguồn, đích và hướng truyền dữ liệu. Sơ đồ phải giúp người đọc xác định được đường đi của gói tin và các điểm kiểm soát an toàn trong hệ thống.

### 10.1.6. Bảng quy hoạch địa chỉ IP và VLAN

Bảng IP/VLAN Plan phải xác định VLAN ID, tên VLAN, subnet, gateway, phạm vi DHCP, địa chỉ dành riêng và đối tượng sử dụng. Mỗi VLAN phải có mục đích rõ ràng và không được chồng lấn địa chỉ với VLAN khác. Các thiết bị cần địa chỉ ổn định như firewall, switch, access point, máy chủ, máy in, camera và NVR nên sử dụng địa chỉ tĩnh hoặc DHCP reservation. Phạm vi DHCP phải loại trừ các địa chỉ đã dành riêng.

### 10.1.7. Ma trận kết nối và chính sách truy cập

Ma trận kết nối phải xác định vùng nguồn, vùng đích, giao thức, cổng dịch vụ, hành động cho phép hoặc từ chối và yêu cầu ghi log. Mỗi quyền truy cập phải xuất phát từ yêu cầu nghiệp vụ, không cấp quyền rộng hơn mức cần thiết. Mỗi dòng trong ma trận nên có mã riêng để liên kết với firewall rule và test case. Cách trình bày này giúp chứng minh rằng chính sách truy cập đã được cấu hình và kiểm thử đầy đủ.

### 10.1.8. Hồ sơ cấu hình thiết bị mạng

Đối với mỗi thiết bị, hồ sơ cần ghi rõ mã thiết bị, loại thiết bị, model, vai trò, phiên bản phần mềm, địa chỉ quản trị và danh sách interface. Nội dung cấu hình phải phù hợp với sơ đồ và bảng quy hoạch đã được phê duyệt. Hồ sơ cấu hình cần bao gồm VLAN, trunk, access port, routing, DHCP, DNS, NTP, NAT, firewall, SNMP, Syslog và quản trị từ xa tùy theo vai trò của thiết bị. Các đoạn cấu hình quan trọng phải có chú thích về mục đích và yêu cầu tương ứng.

### 10.1.9. Hồ sơ cấu hình firewall và NAT

Mỗi firewall rule phải ghi rõ interface áp dụng, nguồn, đích, giao thức, cổng dịch vụ, hành động và chế độ ghi log. Phần mô tả của rule nên chứa mã yêu cầu hoặc mã ma trận kết nối để thuận tiện cho việc kiểm tra. Các rule phải được sắp xếp theo đúng thứ tự xử lý. Không sử dụng rule any-any nếu không có lý do, phạm vi và phê duyệt cụ thể. Cấu hình NAT phải chỉ rõ vùng mạng được dịch địa chỉ, đường truyền được sử dụng và các trường hợp ngoại lệ.

### 10.1.10. Hồ sơ giám sát và ghi log

Hồ sơ phải ghi nhận danh sách thiết bị được giám sát, giao thức sử dụng, chỉ số thu thập, ngưỡng cảnh báo và người nhận cảnh báo. Các thiết bị trọng yếu cần được theo dõi về trạng thái, lưu lượng, lỗi interface, độ trễ, mất gói và tài nguyên hệ thống nếu có hỗ trợ. Các thiết bị phải được đồng bộ thời gian để có thể đối chiếu sự kiện. Khi sử dụng SNMP hoặc Syslog, cần giới hạn nguồn truy cập, bảo vệ thông tin xác thực và ưu tiên truyền dữ liệu qua vùng quản trị.

### 10.1.11. Hồ sơ sao lưu và quản lý phiên bản

Mỗi thiết bị phải có tệp sao lưu cấu hình tương ứng. Tên tệp cần thể hiện mã thiết bị, ngày sao lưu và phiên bản, chẳng hạn PF01_Config_20260807_v03.xml. Hồ sơ phải phân biệt cấu hình trước thay đổi, cấu hình sau thay đổi và cấu hình đã được nghiệm thu. Trước khi lưu hoặc bàn giao, toàn bộ mật khẩu, khóa bí mật và thông tin xác thực phải được loại bỏ.

### 10.1.12. Hồ sơ vận hành hệ thống

Hồ sơ vận hành phải hướng dẫn cách kiểm tra trạng thái thiết bị, theo dõi đường truyền, sử dụng dashboard, xử lý cảnh báo, sao lưu cấu hình và phục hồi dịch vụ. Nội dung cần đủ rõ để cán bộ kỹ thuật thực hiện các công việc vận hành thường xuyên. Mỗi quy trình phải xác định người thực hiện, điều kiện bắt đầu, các bước thao tác, điểm kiểm tra, kết quả mong đợi, điều kiện dừng và phương án rollback. Sau mỗi thay đổi hoặc sự cố, hồ sơ as-built phải được cập nhật.

### 10.1.13. Nhật ký thay đổi và xử lý sự cố

Nhật ký thay đổi phải ghi rõ thời điểm, thiết bị, nội dung, lý do, người thực hiện, kết quả và phương án khôi phục. Trước khi thay đổi, cần sao lưu cấu hình và xác nhận trạng thái baseline. Biên bản sự cố cần mô tả triệu chứng, phạm vi ảnh hưởng, dòng thời gian, bằng chứng, nguyên nhân, biện pháp khắc phục và hành động phòng ngừa. Nội dung phải cho phép một nhóm khác hiểu và kiểm tra lại quá trình xử lý.

### 10.1.14. Tiêu chí hoàn thành hồ sơ

Hồ sơ được xem là hoàn thành khi có đủ các thành phần bắt buộc và phản ánh chính xác trạng thái thực tế của hệ thống. Sơ đồ, bảng IP/VLAN, ma trận kết nối, cấu hình và kết quả kiểm thử phải thống nhất với nhau. Các VLAN phải nhận đúng địa chỉ IP, gateway và DNS. Các luồng truy cập phải được cho phép hoặc từ chối đúng chính sách. Hệ thống giám sát phải phát hiện được sự kiện thử nghiệm và ghi nhận quá trình phục hồi. Các phép thử phải có đủ điều kiện ban đầu, kết quả kỳ vọng, kết quả thực tế và bằng chứng. Fault injection phải có điều kiện dừng, rollback và retest thành công. Tệp cấu hình phải đúng phiên bản, có thể phục hồi và không chứa thông tin bí mật.

### 10.1.15. Cách tổ chức và trình bày hồ sơ

Hồ sơ nên được sắp xếp theo thứ tự: trang bìa, mục lục, phạm vi và yêu cầu, kết quả khảo sát, phương án thiết kế, sơ đồ vật lý, sơ đồ logic, IP/VLAN Plan, ma trận kết nối, cấu hình hệ thống, giám sát, kiểm thử, vận hành, kết luận và phụ lục. Mỗi phần phải có tiêu đề và số thứ tự rõ ràng. Các thuật ngữ và chữ viết tắt cần được giải thích tại lần xuất hiện đầu tiên hoặc đưa vào bảng thuật ngữ.

### 10.1.16. Cách trình bày hình, bảng và bằng chứng

Mỗi hình và bảng phải có số hiệu, tiêu đề và được nhắc đến trong phần thuyết minh. Hình phải đủ lớn để đọc được tên thiết bị, interface, VLAN và luồng kết nối khi in trên giấy A4. Nếu bảng kéo dài qua nhiều trang, cần lặp lại hàng tiêu đề. Đoạn cấu hình và output lệnh nên sử dụng phông chữ đơn cách. Ảnh chụp, log và output phải có mã bằng chứng, thời điểm thu thập và mô tả nội dung cần chứng minh. Các thông tin bí mật phải được che hoặc loại bỏ trước khi đưa vào tài liệu.

### 10.1.17. Kiểm tra trước khi bàn giao

Trước khi bàn giao, nhóm thực hiện phải kiểm tra sự thống nhất giữa sơ đồ, bảng địa chỉ, cấu hình, tệp sao lưu và kết quả kiểm thử. Tất cả liên kết, phụ lục và bằng chứng phải mở được và có mã tham chiếu phù hợp. Hồ sơ chỉ được bàn giao khi các lỗi đã được xử lý, cấu hình thử nghiệm đã được loại bỏ, hệ thống đã trở về trạng thái đạt và người tiếp nhận xác nhận đã nhận đủ tài liệu cần thiết.

## 10.2. Rà soát mối liên hệ giữa các thành phần của hồ sơ mạng

### 10.2.1. Rà soát kết quả khảo sát

Kiểm tra kết quả khảo sát đã phản ánh đầy đủ người dùng, thiết bị, ứng dụng, đường truyền, hạ tầng và yêu cầu an toàn hay chưa. Mỗi nhu cầu được ghi nhận phải có thành phần thiết kế hoặc biện pháp xử lý tương ứng.

### 10.2.2. Đối chiếu khảo sát với kiến trúc

Kiến trúc mạng phải được xây dựng dựa trên kết quả khảo sát. Số lượng thiết bị, vị trí lắp đặt, vùng mạng, đường truyền và phương án dự phòng phải phù hợp với quy mô và nhu cầu thực tế.

### 10.2.3. Đối chiếu kiến trúc với IP Plan

IP Plan phải cung cấp đủ không gian địa chỉ cho các vùng mạng trong kiến trúc. Mỗi subnet cần có địa chỉ mạng, gateway, phạm vi DHCP, địa chỉ dành riêng và khả năng mở rộng phù hợp.

### 10.2.4. Đối chiếu IP Plan với VLAN Plan

Mỗi VLAN phải tương ứng với một subnet và một nhóm người dùng, thiết bị hoặc chức năng cụ thể. Cần kiểm tra VLAN ID, tên VLAN, subnet và gateway không bị thiếu, trùng lặp hoặc chồng lấn.

### 10.2.5. Đối chiếu VLAN Plan với cấu hình thiết bị

VLAN trong kế hoạch phải xuất hiện đúng trên firewall, switch, trunk và access port. Cần kiểm tra danh sách VLAN được phép trên trunk, native VLAN và VLAN được gán cho từng cổng người dùng.

### 10.2.6. Đối chiếu phân vùng với kiểm soát truy cập

Chính sách kiểm soát truy cập phải dựa trên vai trò của từng VLAN. Ma trận kết nối cần xác định rõ vùng nguồn, vùng đích, dịch vụ, hành động cho phép hoặc từ chối và yêu cầu ghi log.

### 10.2.7. Đối chiếu chính sách với firewall rule

Mỗi dòng trong ma trận kết nối phải có firewall rule và test case tương ứng. Cần kiểm tra đúng interface, nguồn, đích, cổng dịch vụ, thứ tự xử lý và trạng thái ghi log của từng rule.

### 10.2.8. Đối chiếu kiến trúc với hệ thống giám sát

Hệ thống giám sát phải bao phủ các thiết bị, đường truyền và dịch vụ quan trọng trong kiến trúc. Các chỉ số, ngưỡng và dependency cần phản ánh đúng quan hệ giữa thiết bị upstream và downstream.

### 10.2.9. Đối chiếu giám sát với xử lý sự cố

Cảnh báo, log và dữ liệu giám sát phải hỗ trợ xác định vị trí và nguyên nhân sự cố. Quy trình xử lý cần liên kết dữ liệu từ client, switch, firewall, đường truyền và dịch vụ để khoanh vùng theo đường đi của gói tin.

### 10.2.10. Kết luận và cập nhật hồ sơ

Sau rà soát, mọi sai lệch giữa khảo sát, kiến trúc, IP Plan, VLAN Plan, cấu hình, giám sát và quy trình xử lý sự cố phải được ghi nhận và khắc phục. Hồ sơ chỉ được nghiệm thu khi các thành phần thống nhất và có thể kiểm chứng bằng cấu hình, log hoặc kết quả kiểm thử.

## 10.3. Giới thiệu mô hình triển khai tường lửa pfSense tại lớp biên

Mô hình sử dụng pfSense làm tường lửa tại lớp biên, đặt giữa các đường truyền bên ngoài và hệ thống mạng nội bộ. pfSense có hai interface WAN, trong đó WAN-INT kết nối Internet và WAN-TSLCD kết nối mạng truyền số liệu chuyên dùng hoặc Trung tâm dữ liệu. Cách bố trí này cho phép hệ thống kiểm soát riêng lưu lượng Internet và lưu lượng trao đổi với các ứng dụng chuyên dùng. Ở phía mạng nội bộ, pfSense kết nối với Core Switch thông qua đường trunk IEEE 802.1Q. Đường trunk vận chuyển lưu lượng của nhiều VLAN trên cùng một interface vật lý. Mỗi VLAN được tạo trên pfSense, gán địa chỉ gateway riêng và cấu hình DHCP theo IP/VLAN Plan. Core Switch tiếp tục phân phối các VLAN đến switch truy cập, access point và thiết bị đầu cuối. Hệ thống được chia thành các vùng mạng theo chức năng, gồm VLAN lãnh đạo, nghiệp vụ, Một cửa, camera/IoT, Wi-Fi cán bộ và Wi-Fi khách. Việc phân vùng giúp giới hạn phạm vi truy cập, giảm ảnh hưởng khi xảy ra sự cố và hỗ trợ áp dụng chính sách an toàn riêng cho từng nhóm người dùng hoặc thiết bị. pfSense thực hiện Outbound NAT đối với các VLAN được phép truy cập Internet. Lưu lượng đi qua mạng TSLCD được xử lý theo bảng định tuyến và yêu cầu của đơn vị quản lý đường truyền; không thực hiện NAT nếu hệ thống đích cần nhận diện địa chỉ nguồn thực tế. Các static route, gateway và đường phản hồi phải được kiểm tra trước khi nghiệm thu. Firewall Rules được cấu hình trên interface nguồn và xử lý theo thứ tự từ trên xuống. Mỗi rule xác định nguồn, đích, giao thức, cổng dịch vụ, hành động và chế độ ghi log. Khi lưu lượng khớp với rule cho phép, pfSense tạo state để cho phép lưu lượng phản hồi phù hợp quay về mà không cần tạo thêm rule theo chiều ngược lại. Chính sách truy cập được xây dựng theo nguyên tắc cấp quyền tối thiểu. Các VLAN nghiệp vụ chỉ được truy cập những dịch vụ cần thiết. Wi-Fi khách được phép sử dụng DHCP, DNS và Internet nhưng bị chặn truy cập mạng nội bộ, mạng quản trị và TSLCD. Camera/IoT chỉ được phép kết nối với NVR, DNS và NTP được chỉ định; mặc định bị chặn truy cập các vùng mạng còn lại. Các rule chặn, rule quản trị và rule bảo vệ vùng quan trọng cần được bật ghi log. Nhật ký kết nối cung cấp thông tin về thời điểm, interface, địa chỉ nguồn, địa chỉ đích, cổng dịch vụ và hành động của firewall. Dữ liệu này hỗ trợ kiểm tra chính sách, phát hiện truy cập bất thường và khoanh vùng nguyên nhân khi xảy ra sự cố. pfSense và Core Switch được kết nối với hệ thống NMS/Syslog để giám sát tập trung. NMS sử dụng ICMP và SNMP để theo dõi trạng thái thiết bị, interface, lưu lượng, độ trễ, mất gói và lỗi kết nối. Syslog tiếp nhận nhật ký từ firewall và thiết bị mạng, giúp xây dựng dòng thời gian và đối chiếu sự kiện giữa các thành phần. Sau khi cấu hình, cần kiểm thử cả luồng được phép và luồng bị từ chối. Kết quả phải chứng minh đúng địa chỉ, VLAN, gateway, NAT, Firewall Rules, state và log. Khi hệ thống đạt yêu cầu, nhóm thực hiện sao lưu cấu hình pfSense và switch, cập nhật sơ đồ as-built, lập hồ sơ kiểm thử và chuẩn bị phương án rollback.

> *Hình 10.1. Mô hình triển khai pfSense tại lớp biên, phân vùng và kiểm soát truy cập giữa*

các VLAN.

## 10.4. Mô hình giám sát mạng tập trung

Mô hình giám sát mạng tập trung sử dụng một hệ thống NMS để thu thập, lưu trữ và phân tích dữ liệu từ firewall, router, switch, access point, máy chủ, UPS và các đường truyền. Hệ thống giúp cán bộ kỹ thuật theo dõi trạng thái mạng trên một giao diện thống nhất, phát hiện sớm bất thường và hỗ trợ khoanh vùng khi xảy ra sự cố.

### 10.4.1. Giám sát bằng ICMP

ICMP được sử dụng để kiểm tra khả năng kết nối và trạng thái hoạt động của thiết bị. Hệ thống giám sát gửi các gói tin định kỳ để xác định thiết bị đang hoạt động, mất kết nối hoặc phản hồi không ổn định. ICMP cũng cung cấp dữ liệu ban đầu về độ trễ và tỷ lệ mất gói.

### 10.4.2. Thu thập thông tin bằng SNMP

SNMP cho phép hệ thống NMS thu thập thông tin chi tiết từ các thiết bị mạng. Các dữ liệu thường được theo dõi gồm trạng thái interface, lưu lượng vào và ra, lỗi gói tin, CPU, bộ nhớ, nhiệt độ, nguồn điện và thời gian hoạt động. Nên ưu tiên SNMPv3 khi thiết bị hỗ trợ để bảo vệ thông tin xác thực và dữ liệu giám sát.

### 10.4.3. Thu thập nhật ký bằng Syslog

Syslog được sử dụng để tập trung nhật ký từ pfSense, switch, access point, máy chủ và các thiết bị khác. Nhật ký có thể phản ánh firewall block, thay đổi trạng thái interface, lỗi xác thực, thay đổi cấu hình hoặc khởi động lại thiết bị. Các thiết bị phải đồng bộ thời gian để dữ liệu Syslog có thể được đối chiếu chính xác.

### 10.4.4. Theo dõi trạng thái thiết bị

Hệ thống giám sát cần xác định trạng thái hoạt động của các thiết bị và interface quan trọng. Khi một thiết bị hoặc kết nối chuyển từ trạng thái hoạt động sang mất kết nối, NMS phải ghi nhận thời điểm phát sinh, thời gian kéo dài và thời điểm phục hồi.

### 10.4.5. Theo dõi độ trễ và mất gói

Độ trễ và tỷ lệ mất gói giúp đánh giá chất lượng kết nối đến Internet, mạng TSLCD và các dịch vụ quan trọng. Cảnh báo không nên chỉ dựa trên một lần đo mà cần sử dụng cửa sổ thời gian để tránh báo động do biến động ngắn hạn.

### 10.4.6. Theo dõi tài nguyên thiết bị

Các tài nguyên như CPU, bộ nhớ, nhiệt độ, trạng thái nguồn và dung lượng lưu trữ cần được theo dõi nếu thiết bị hỗ trợ. Dữ liệu xu hướng giúp phát hiện tình trạng quá tải hoặc suy giảm trước khi ảnh hưởng đến dịch vụ.

### 10.4.7. Theo dõi lưu lượng mạng

NMS thu thập lưu lượng vào và ra trên các interface quan trọng như WAN, trunk và uplink. Việc theo dõi giúp nhận biết đường truyền quá tải, lưu lượng tăng bất thường, sai lệch giữa các chiều hoặc interface không phát sinh lưu lượng như dự kiến.

### 10.4.8. Xây dựng dashboard

Dashboard cần hiển thị các thông tin phục vụ trực tiếp cho công tác vận hành, gồm tình trạng thiết bị, chất lượng đường truyền, trạng thái interface, cảnh báo đang hoạt động và xu hướng sử dụng tài nguyên. Nội dung nên được phân nhóm theo mức độ quan trọng và phạm vi trách nhiệm.

### 10.4.9. Thiết lập cảnh báo sự cố

Cảnh báo phải có ngưỡng, thời gian duy trì, mức độ nghiêm trọng và người nhận cụ thể. Các sự cố quan trọng như mất kết nối firewall, mất WAN, uplink down, tỷ lệ mất gói cao hoặc tài nguyên quá tải phải được ưu tiên. Quan hệ phụ thuộc giữa các thiết bị cần được cấu hình để hạn chế bão cảnh báo.

### 10.4.10. Kiểm thử và hiệu chỉnh giám sát

Sau khi cấu hình, cần chủ động tắt một thiết bị hoặc interface trong môi trường lab để kiểm tra khả năng phát hiện, gửi cảnh báo và ghi nhận phục hồi. Các ngưỡng phải được hiệu chỉnh dựa trên dữ liệu baseline nhằm giảm cảnh báo giả nhưng vẫn phát hiện kịp thời sự cố thực tế.

---

[← Chương 09](Chuong-09.md) | [← Mục lục Giáo trình](README.md) | [← Trang chủ Repo](../README.md)
