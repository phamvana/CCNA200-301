# Chương 07: Thiết kế IP Plan, VLAN và phân vùng mạng theo mục đích sử dụng

> *Nguồn: Giáo trình **Quản trị mạng nâng cao – DTTYC** (Trang sách 164–189).*

---

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

1. Lập IP Plan và VLAN Plan cho các vùng mạng.

2. Cấu hình VLAN, Access Port, trunk và Inter-VLAN Routing.

3. Xây dựng ma trận kết nối và ACL theo nguyên tắc cấp quyền tối thiểu.

4. Cô lập Wi-Fi khách, camera/IoT và vùng quản trị.

5. Kiểm tra, phát hiện và xử lý lỗi VLAN/trunk cơ bản.

**dụng**

## 7.1. Nguyên tắc quy hoạch địa chỉ IP; địa chỉ tĩnh, DHCP và dự phòng địa chỉ

Quy hoạch địa chỉ IP là quá trình phân chia và quản lý không gian địa chỉ cho từng vùng mạng, thiết bị và dịch vụ. Một IP Plan tốt không chỉ liệt kê địa chỉ IP mà còn phải xác định rõ subnet, gateway, phương thức cấp phát, chủ sở hữu và vùng địa chỉ dành cho mở rộng.

### 1.7.1. Nguyên tắc quy hoạch địa chỉ IP

Khi xây dựng IP Plan, cần tuân thủ các nguyên tắc sau:

- Mỗi VLAN hoặc vùng mạng sử dụng một subnet riêng, không chồng lấn với subnet khác.

- Kích thước subnet phải phù hợp với số lượng thiết bị hiện tại và nhu cầu tăng trưởng.

- Địa chỉ gateway, hạ tầng, địa chỉ tĩnh, DHCP và dự phòng phải được phân chia thành các khoảng rõ ràng.

- Không để dải DHCP chồng lấn với địa chỉ tĩnh hoặc địa chỉ đã dành riêng.

- Mỗi subnet cần ghi rõ VLAN ID, network/prefix, subnet mask, gateway, DNS, DHCP server, lease time và đơn vị quản lý.

- Thiết bị cùng mục đích sử dụng và cùng mức độ tin cậy nên được bố trí trong cùng một vùng mạng.

- Mọi thay đổi về địa chỉ phải được cập nhật vào IP Plan để tránh cấp trùng và hỗ trợ xử lý sự cố.

- Không sử dụng tùy ý các địa chỉ đang để trống; địa chỉ chưa cấp phải được đánh dấu là dự phòng. Ví dụ, VLAN 20 dành cho bộ phận Một cửa sử dụng mạng 10.77.20.0/24. Với subnet này:

- Địa chỉ mạng: 10.77.20.0;

- Dải địa chỉ sử dụng được: 10.77.20.1–10.77.20.254;

- Địa chỉ broadcast: 10.77.20.255;

- Gateway dự kiến: 10.77.20.1. Không được cấp địa chỉ mạng và địa chỉ broadcast cho thiết bị.

### 1.7.2. Địa chỉ tĩnh

Địa chỉ tĩnh là địa chỉ được cấu hình cố định cho một thiết bị và không thay đổi sau mỗi lần khởi động hoặc kết nối lại mạng. Địa chỉ tĩnh phù hợp với các thiết bị cần được truy cập ổn định, chẳng hạn:

- Router, firewall và SVI;

- Switch, access point và thiết bị quản trị mạng;

- Máy chủ, DNS, DHCP và NTP;

- Máy in, NVR và hệ thống lưu trữ;

- Camera hoặc thiết bị IoT cần endpoint cố định.

**dụng**

Địa chỉ tĩnh nên được bố trí ngoài dải DHCP. Mỗi địa chỉ cần được ghi trong IP Plan cùng với tên thiết bị, địa chỉ MAC, vị trí, chức năng, người quản lý và ngày cấp. Ngoài việc cấu hình trực tiếp trên thiết bị, có thể sử dụng DHCP reservation. Khi đó, DHCP server luôn cấp cùng một địa chỉ cho thiết bị dựa trên địa chỉ MAC hoặc thông tin nhận dạng đã đăng ký. Reservation giúp quản lý tập trung và hạn chế sai sót do cấu hình thủ công, nhưng phụ thuộc vào khả năng hoạt động của DHCP server.

### 1.7.3. Địa chỉ cấp phát bằng DHCP

DHCP được sử dụng để cấp tự động địa chỉ IP và các thông số mạng cho máy trạm, máy tính xách tay, điện thoại, thiết bị di động và người dùng khách. Một DHCP scope thường cung cấp:

- Địa chỉ IP;

- Subnet mask;

- Default gateway;

- DNS server;

- Tên miền;

- Lease time;

- Một số DHCP option khác khi cần thiết. Dải DHCP phải nằm trong phạm vi subnet nhưng không được chứa gateway, địa chỉ hạ tầng, địa chỉ tĩnh, reservation hoặc địa chỉ dự phòng. Thời gian thuê địa chỉ cần lựa chọn theo đặc điểm sử dụng:

- Mạng người dùng nội bộ: có thể dùng lease từ một đến vài ngày;

- Wi-Fi khách hoặc khu vực có nhiều thiết bị thay đổi: nên dùng lease ngắn hơn;

- Thiết bị cần địa chỉ ổn định: sử dụng reservation thay cho DHCP động thông thường. Khi DHCP server nằm ở subnet khác, gateway của VLAN cần được cấu hình DHCP relay, ví dụ:

```ios
interface vlan 20
ip address 10.77.20.1 255.255.255.0
ip helper-address 10.77.60.10
no shutdown
```

### 7.1.4. Dự phòng địa chỉ

Vùng dự phòng là khoảng địa chỉ chưa cấp cho thiết bị nhưng đã được dành trước cho nhu cầu mở rộng, thay thế thiết bị hoặc triển khai dịch vụ mới. Việc dự phòng giúp:

- Tránh phải thay đổi toàn bộ IP Plan khi số lượng thiết bị tăng;

- Có sẵn địa chỉ cho thiết bị hoặc dịch vụ phát sinh;

- Hạn chế sử dụng địa chỉ tùy ý;

- Hỗ trợ triển khai và khôi phục hệ thống nhanh hơn. Địa chỉ dự phòng phải được ghi rõ trong IP Plan và không được đưa vào DHCP pool. Khi sử dụng một địa chỉ dự phòng, người quản trị phải cập nhật trạng thái, mục đích, thiết bị và người chịu trách nhiệm.

### 7.1.5. Ví dụ phân chia địa chỉ

Với VLAN 20 sử dụng subnet 10.77.20.0/24, có thể quy hoạch như sau:

**dụng**

**Phạm vi Dải địa chỉ Mục đích**

Gateway 10.77.20.1 Gateway của VLAN Hạ tầng 10.77.20.2–10.77.20.19 Switch, AP và thiết bị giám sát Địa chỉ tĩnh 10.77.20.20–10.77.20.49 Máy chủ, máy in và thiết bị cố định DHCP reservation 10.77.20.50–10.77.20.79 Thiết bị được đăng ký trước DHCP động 10.77.20.80–10.77.20.199 Máy trạm và thiết bị người dùng Dự phòng 10.77.20.200–10.77.20.254 Mở rộng và dịch vụ phát sinh Cách phân chia trên chỉ là mô hình minh họa. Trong triển khai thực tế, kích thước từng dải phải căn cứ vào số lượng thiết bị, tốc độ tăng trưởng, yêu cầu quản trị và phương án bảo đảm an toàn của đơn vị.

## 7.2. Quản lý địa chỉ cho thiết bị mạng, máy in, access point và thiết bị dùng chung

Thiết bị mạng và thiết bị dùng chung cần có địa chỉ IP ổn định để thuận tiện cho quản trị, giám sát, cấu hình và xử lý sự cố. Các thiết bị này không nên nhận địa chỉ từ DHCP pool động như máy trạm thông thường. Tùy đặc điểm thiết bị, có thể sử dụng địa chỉ IP tĩnh hoặc DHCP reservation.

### 7.2.1. Thiết bị mạng

Thiết bị mạng bao gồm router, firewall, switch, wireless controller, thiết bị giám sát và các giao diện quản trị. Nhóm thiết bị này nên sử dụng địa chỉ IP tĩnh trong VLAN quản trị riêng. Khi cấp địa chỉ cần bảo đảm:

- Địa chỉ nằm ngoài DHCP pool;

- Mỗi thiết bị chỉ có một địa chỉ quản trị chính;

- Địa chỉ được ghi trong IP Plan;

- Chỉ máy hoặc vùng quản trị được phép truy cập;

- Không sử dụng VLAN quản trị làm native VLAN hoặc VLAN người dùng;

- Tắt các giao thức quản trị không an toàn và ưu tiên SSH, HTTPS, SNMPv3. Có thể xây dựng quy ước địa chỉ theo loại thiết bị, chẳng hạn:

**Dải địa chỉ Nhóm thiết bị**

.1–.9 Gateway, router và firewall .10–.29 Switch .30–.49 Access point và wireless controller .50–.69 Máy chủ giám sát và quản trị .70–.99 Thiết bị hạ tầng khác Quy ước này cần được áp dụng thống nhất nhưng không thay thế việc ghi nhận từng thiết bị trong IP Plan.

### 7.2.2. Máy in

Máy in mạng cần địa chỉ ổn định để máy tính và máy chủ in có thể kết nối lâu dài. Có thể sử dụng:

- Địa chỉ tĩnh nằm ngoài DHCP pool; hoặc

- DHCP reservation dựa trên địa chỉ MAC.

**dụng**

DHCP reservation thường thuận tiện hơn vì cho phép quản lý địa chỉ, gateway và DNS tập trung. Khi thay đổi thông số mạng, người quản trị chỉ cần cập nhật trên DHCP server thay vì cấu hình trực tiếp từng máy in. Máy in không nên được đặt trong VLAN quản trị chỉ vì sử dụng địa chỉ tĩnh. Máy in nên thuộc VLAN thiết bị dùng chung hoặc vùng mạng phù hợp với chính sách truy cập. Chỉ những VLAN có nhu cầu nghiệp vụ mới được phép kết nối đến máy in qua các dịch vụ cần thiết.

### 7.2.3. Access point

Access point thường có hai loại lưu lượng:

- Lưu lượng quản trị dùng để cấu hình, giám sát và cập nhật thiết bị;

- Lưu lượng người dùng được gắn vào các VLAN tương ứng với từng SSID. Địa chỉ quản trị của access point nên được cấp trong VLAN quản trị bằng địa chỉ tĩnh hoặc DHCP reservation. Các SSID dành cho cán bộ và khách phải được ánh xạ đến các VLAN người dùng riêng, không sử dụng chung VLAN quản trị. Khi quản lý địa chỉ access point cần ghi rõ:

- Tên và mã thiết bị;

- Địa chỉ IP quản trị;

- Địa chỉ MAC;

- Switch và cổng kết nối;

- Vị trí lắp đặt;

- SSID và VLAN được phép truyền qua trunk;

- Đơn vị hoặc cá nhân chịu trách nhiệm.

### 7.2.4. Thiết bị dùng chung

Thiết bị dùng chung có thể bao gồm máy in, máy quét, NVR, màn hình hội nghị, thiết bị lưu trữ và các dịch vụ nội bộ. Các thiết bị này nên được đặt trong VLAN dùng chung hoặc VLAN chuyên biệt theo chức năng và mức độ rủi ro. Không nên gom tất cả thiết bị dùng chung vào một VLAN nếu chúng có mức độ tin cậy khác nhau. Ví dụ:

- Máy in và máy quét có thể thuộc VLAN thiết bị dùng chung;

- Camera và thiết bị IoT nên thuộc VLAN Camera/IoT;

- NVR có thể thuộc VLAN dịch vụ nội bộ hoặc VLAN chuyên dụng;

- Thiết bị hội nghị trực tuyến nên thuộc VLAN hội nghị. Việc kết nối đến các thiết bị dùng chung phải được kiểm soát bằng ACL hoặc firewall dựa trên nguồn, đích, giao thức và nhu cầu nghiệp vụ.

### 7.2.5. Hồ sơ quản lý địa chỉ

Mỗi thiết bị cần được ghi nhận tối thiểu các thông tin sau:

**Trường thông tin Nội dung**

Tên thiết bị Tên hoặc mã nhận dạng duy nhất Loại thiết bị Switch, AP, máy in, NVR hoặc thiết bị khác Địa chỉ IP Địa chỉ được cấp VLAN/Subnet Vùng mạng của thiết bị Phương thức cấp IP tĩnh hoặc DHCP reservation

**dụng**

**Trường thông tin Nội dung**

Địa chỉ MAC Thông tin nhận dạng phần cứng Vị trí Phòng, tầng hoặc khu vực lắp đặt Cổng kết nối Switch và interface đang sử dụng Chủ sở hữu Đơn vị hoặc người chịu trách nhiệm Trạng thái Đang sử dụng, dự phòng, sửa chữa hoặc thu hồi Ngày cập nhật Thời điểm kiểm tra hoặc thay đổi gần nhất Ghi chú Dịch vụ, chính sách truy cập hoặc thông tin liên quan Khi thay thế, di chuyển hoặc thu hồi thiết bị, người quản trị phải cập nhật IP Plan, DHCP reservation, port plan và chính sách truy cập liên quan. Địa chỉ đã thu hồi không nên cấp ngay cho thiết bị khác nếu chưa kiểm tra ARP, DNS, cấu hình giám sát và các bản ghi còn tồn tại. Tóm lại, thiết bị mạng, máy in, access point và thiết bị dùng chung phải có địa chỉ ổn định, được đặt đúng VLAN và có hồ sơ quản lý rõ ràng. Quản lý địa chỉ phải gắn với quản lý thiết bị, cổng kết nối, vị trí, chủ sở hữu và quyền truy cập, thay vì chỉ ghi lại địa chỉ IP.

## 7.3. Thiết kế VLAN theo nhóm người dùng và mục đích sử dụng

VLAN được sử dụng để chia một hệ thống mạng vật lý thành nhiều vùng mạng logic độc lập. Mỗi VLAN tạo thành một broadcast domain riêng, giúp giảm lưu lượng quảng bá, giới hạn phạm vi sự cố và tạo điều kiện kiểm soát kết nối giữa các nhóm người dùng, thiết bị và dịch vụ. Thiết kế VLAN không nên chỉ sao chép cơ cấu phòng ban. Việc phân chia cần dựa trên chức năng nghiệp vụ, mức độ tin cậy, loại thiết bị, yêu cầu truy cập và mức độ rủi ro.

### 7.3.1. Nguyên tắc thiết kế VLAN

Khi xây dựng VLAN Plan cần tuân thủ các nguyên tắc sau:

- Mỗi VLAN phục vụ một nhóm người dùng hoặc một mục đích sử dụng xác định.

- Các thiết bị có cùng nhu cầu truy cập và mức độ tin cậy có thể được bố trí trong cùng một VLAN.

- Các thiết bị có mức độ rủi ro khác nhau phải được tách thành những VLAN riêng.

- Mỗi VLAN sử dụng một subnet IP riêng và không chồng lấn với VLAN khác.

- VLAN người dùng, VLAN thiết bị, VLAN khách và VLAN quản trị phải được tách biệt.

- Management VLAN không được sử dụng làm VLAN người dùng hoặc native VLAN.

- Wi-Fi khách, camera và thiết bị IoT không được truy cập tùy ý vào mạng nội bộ.

- Kết nối giữa các VLAN phải được kiểm soát bằng ACL hoặc firewall.

- VLAN ID, subnet, gateway, tên VLAN và chính sách truy cập phải được ghi trong

```ios
VLAN Plan.
```

**dụng**

- Không tạo VLAN nếu chưa xác định được mục đích sử dụng và chính sách kết nối của VLAN đó. VLAN giúp phân tách mạng ở lớp 2 nhưng không tự động bảo đảm an toàn. Nếu thiết bị định tuyến hoặc firewall cho phép mọi VLAN truy cập lẫn nhau thì việc phân vùng chỉ làm giảm broadcast mà chưa làm giảm đáng kể rủi ro truy cập trái phép.

### 7.3.2. Phân VLAN theo nhóm người dùng

Người dùng có thể được phân nhóm dựa trên chức năng công việc và nhu cầu truy cập tài nguyên. Ví dụ:

- Cán bộ nghiệp vụ cần truy cập các ứng dụng chuyên môn, máy chủ nội bộ và thiết bị dùng chung.

- Bộ phận Một cửa cần truy cập hệ thống tiếp nhận hồ sơ, dịch vụ công, máy quét và máy in.

- Lãnh đạo có thể cần truy cập hệ thống báo cáo, điều hành và các dịch vụ được phân quyền.

- Người tham gia hội nghị trực tuyến chủ yếu cần truy cập nền tảng hội nghị, Internet và thiết bị trình chiếu.

- Khách chỉ cần sử dụng Internet và không được phép truy cập mạng nội bộ. Không nhất thiết mỗi phòng ban phải có một VLAN riêng. Các phòng có cùng chính sách truy cập có thể dùng chung VLAN. Ngược lại, trong cùng một phòng có thể tồn tại nhiều VLAN nếu có người dùng hoặc thiết bị với mức độ tin cậy khác nhau.

### 7.3.3. Phân VLAN theo mục đích sử dụng

Ngoài nhóm người dùng, VLAN cần được thiết kế theo loại thiết bị và mục đích vận hành. Các vùng mạng thường gặp gồm:

- VLAN người dùng nghiệp vụ;

- VLAN bộ phận tiếp nhận hồ sơ;

- VLAN lãnh đạo;

- VLAN hội nghị trực tuyến;

- VLAN camera và IoT;

- VLAN máy in và thiết bị dùng chung;

- VLAN Wi-Fi cán bộ;

- VLAN Wi-Fi khách;

- VLAN quản trị thiết bị mạng. Camera và thiết bị IoT cần được tách khỏi máy tính người dùng vì thường có khả năng bảo mật hạn chế. Wi-Fi khách phải nằm trong VLAN riêng vì thiết bị kết nối không thuộc quyền quản lý của đơn vị. Thiết bị mạng cần được quản trị qua một VLAN chuyên dụng và chỉ cho phép truy cập từ máy quản trị đã được phê duyệt.

**dụng**

### 7.3.4. Ví dụ VLAN Plan

Một cơ quan cấp xã/phường có thể thiết kế VLAN theo mô hình sau:

**VLAN Tên VLAN Subnet Nhóm hoặc mục đích sử dụng**

10 NGHIEP_VU 10.77.10.0/24 Cán bộ nghiệp vụ 20 MOT_CUA 10.77.20.0/24 Bộ phận Một cửa 30 LANH_DAO 10.77.30.0/24 Thiết bị của lãnh đạo 40 HOI_NGHI 10.77.40.0/24 Hội nghị trực tuyến 50 CAMERA_IOT 10.77.50.0/24 Camera và thiết bị IoT 60 DUNG_CHUNG 10.77.60.0/24 Máy in, NVR và dịch vụ nội bộ 70 WIFI_CAN_BO 10.77.70.0/24 Thiết bị Wi-Fi của cán bộ 80 WIFI_KHACH 10.77.80.0/24 Thiết bị của khách 99 MANAGEMENT 10.77.99.0/24 Quản trị thiết bị mạng 999 NATIVE_UNUSED Không cấp IP Native VLAN không sử dụng VLAN ID và subnet trên chỉ là dữ liệu giả lập phục vụ thực hành. Khi triển khai thực tế, cần căn cứ vào kiến trúc mạng, số lượng người dùng, nhu cầu mở rộng và chính sách an toàn của đơn vị.

### 7.3.5. Chính sách kết nối cơ bản

Sau khi chia VLAN, cần xác định rõ VLAN nào được phép truy cập VLAN hoặc dịch vụ nào.

**Nguồn Đích Chính sách cơ bản**

NGHIEP_VU Ứng dụng nghiệp vụ Cho phép đúng dịch vụ được phê duyệt MOT_CUA Hệ thống Một cửa, máy in Cho phép theo IP và cổng dịch vụ Hệ thống báo cáo, điều LANH_DAO Cho phép theo quyền sử dụng hành Nền tảng hội nghị và HOI_NGHI Cho phép dịch vụ hội nghị cần thiết Internet CAMERA_IOT NVR, DNS và NTP Chỉ cho phép đúng đích và dịch vụ CAMERA_IOT VLAN người dùng Từ chối WIFI_KHACH Mạng nội bộ Từ chối và ghi log phù hợp Cho phép DNS, HTTP/HTTPS theo chính WIFI_KHACH Internet sách Máy quản trị MANAGEMENT Cho phép SSH, HTTPS hoặc SNMPv3 VLAN người dùng MANAGEMENT Từ chối Mỗi quyền truy cập cần được thể hiện trong ma trận kết nối với các trường: nguồn, đích, giao thức, cổng dịch vụ, hành động, lý do nghiệp vụ, chủ sở hữu và mã kiểm thử.

### 7.3.6. Lập và quản lý VLAN Plan

Hồ sơ VLAN Plan cần ghi tối thiểu:

- VLAN ID và tên VLAN;

- Mục đích sử dụng;

- Nhóm người dùng hoặc loại thiết bị;

**dụng**

- Subnet và default gateway;

- Phương thức cấp địa chỉ;

- Switch và cổng sử dụng;

- SSID tương ứng nếu là mạng không dây;

- Các VLAN được phép đi qua trunk;

- Chính sách truy cập liên vùng;

- Đơn vị hoặc cá nhân chịu trách nhiệm;

- Trạng thái triển khai và ghi chú. Khi thêm, sửa hoặc loại bỏ VLAN, người quản trị phải cập nhật đồng thời VLAN Plan, IP Plan, port plan, cấu hình trunk, DHCP scope, ACL hoặc firewall rule và tài liệu kiểm thử. Tóm lại, VLAN cần được thiết kế theo nhóm người dùng, loại thiết bị, chức năng nghiệp vụ và mức độ rủi ro. Việc phân VLAN chỉ thực sự có ý nghĩa khi đi kèm với kế hoạch địa chỉ rõ ràng và chính sách kiểm soát kết nối giữa các vùng.

## 7.4. Access VLAN, Trunk, Native VLAN và Management VLAN

Trong mạng chuyển mạch, VLAN được triển khai trên các cổng switch theo vai trò của từng kết nối. Cổng nối với thiết bị đầu cuối thường được cấu hình ở chế độ access, trong khi cổng kết nối giữa switch, router, firewall hoặc access point thường hoạt động ở chế độ trunk. Native VLAN và Management VLAN có chức năng khác nhau và không nên sử dụng chung.

### 7.4.1. Access VLAN

Access VLAN là VLAN được gán cho một cổng access. Cổng access thường kết nối với một thiết bị đầu cuối như:

- Máy tính;

- Máy in;

- Camera;

- Điện thoại IP;

- Máy chấm công;

- Thiết bị IoT;

- Thiết bị hội nghị. Một cổng access thông thường chỉ thuộc một VLAN dữ liệu. Thiết bị đầu cuối gửi và nhận Ethernet frame không gắn thẻ VLAN. Switch sẽ xác định VLAN của frame dựa trên VLAN được cấu hình cho cổng. Ví dụ, cổng GigabitEthernet1/0/5 kết nối với máy trạm của bộ phận Một cửa được gán vào

```ios
VLAN 20:
interface GigabitEthernet1/0/5
description MAY_TRAM_MOT_CUA_01
switchport mode access
```

**dụng**

```ios
switchport access vlan 20
spanning-tree portfast
spanning-tree bpduguard enable
no shutdown
```

Trong đó:

- switchport mode access: đặt cổng ở chế độ access;

- switchport access vlan 20: gán cổng vào VLAN 20;

- spanning-tree portfast: cho phép cổng chuyển nhanh sang trạng thái forwarding;

- spanning-tree bpduguard enable: vô hiệu hóa cổng nếu nhận BPDU không phù hợp. Không nên chỉ cấu hình switchport access vlan mà bỏ qua switchport mode access, vì cổng có thể thực hiện thương lượng trunk ngoài dự kiến trên một số dòng thiết bị. Cổng access chưa sử dụng nên được đưa vào một VLAN không sử dụng, tắt cổng và ghi chú trạng thái:

```ios
interface GigabitEthernet1/0/10
description UNUSED_PORT
switchport mode access
switchport access vlan 998
shutdown
```

### 7.4.2. Trunk

Trunk là liên kết có khả năng truyền lưu lượng của nhiều VLAN trên cùng một cổng vật lý. Trunk thường được sử dụng giữa:

- Hai switch;

- Switch và router;

- Switch và firewall;

- Switch và access point phát nhiều SSID;

- Switch và máy chủ ảo hóa;

- Switch access và switch core. Theo chuẩn IEEE 802.1Q, switch gắn VLAN tag vào Ethernet frame để xác định frame thuộc VLAN nào. Thiết bị ở hai đầu trunk phải thống nhất về VLAN được phép truyền và Native VLAN. Ví dụ cấu hình trunk từ switch access đến switch core:

```ios
interface GigabitEthernet1/0/48
description UPLINK_TO_CORE
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,40,50,60,70,80,99
no shutdown
```

Lệnh switchport trunk allowed vlan giới hạn danh sách VLAN được phép đi qua trunk. Chỉ nên cho phép các VLAN thực sự cần thiết, không nên cho phép toàn bộ VLAN theo mặc định.

**dụng**

Khi bổ sung một VLAN vào trunk đang hoạt động, cần sử dụng từ khóa add để tránh ghi đè danh sách hiện tại:

```ios
switchport trunk allowed vlan add 70
```

Nếu nhập lại lệnh mà không có add, danh sách VLAN hiện tại có thể bị thay thế, làm gián đoạn các VLAN khác. Có thể kiểm tra trạng thái trunk bằng các lệnh:

```ios
show interfaces trunk
show interfaces switchport
show vlan brief
```

### 7.4.3. Native VLAN

Native VLAN là VLAN dùng để xử lý các frame không gắn thẻ đi qua một cổng trunk IEEE 802.1Q. Theo cấu hình mặc định trên nhiều thiết bị Cisco, Native VLAN là VLAN 1. Không nên tiếp tục sử dụng VLAN 1 làm Native VLAN trong thiết kế thực tế. Nên tạo một VLAN riêng, không cấp địa chỉ IP và không bố trí thiết bị người dùng, ví dụ VLAN 999:

```ios
vlan 999
```

name NATIVE_UNUSED

```ios
interface GigabitEthernet1/0/48
switchport mode trunk
switchport trunk native vlan 999
```

Native VLAN ở hai đầu trunk phải giống nhau. Nếu hai đầu sử dụng Native VLAN khác nhau, có thể xảy ra:

- Cảnh báo native VLAN mismatch;

- Frame không gắn thẻ bị đưa vào sai VLAN;

- Mất kết nối hoặc kết nối không đúng vùng;

- Tăng nguy cơ vượt qua ranh giới phân vùng. Native VLAN không phải là VLAN quản trị. Không nên cấp địa chỉ quản trị cho switch, access point hoặc thiết bị mạng trong Native VLAN. Nếu Native VLAN được thiết kế là VLAN không sử dụng, không cần đưa VLAN này vào danh sách lưu lượng nghiệp vụ được phép qua trunk. Tuy nhiên, cách xử lý Native VLAN có thể khác nhau theo dòng thiết bị và phiên bản phần mềm; cần kiểm tra tài liệu kỹ thuật và cấu hình ở cả hai đầu liên kết.

### 7.4.4. Management VLAN

Management VLAN là VLAN chuyên dùng để quản trị thiết bị mạng. Địa chỉ quản trị của switch, access point, wireless controller và các thiết bị hạ tầng được đặt trong VLAN này. Ví dụ sử dụng VLAN 99 làm Management VLAN:

```ios
vlan 99
```

name MANAGEMENT

```ios
interface vlan 99
description SWITCH_MANAGEMENT
```

**dụng**

```ios
ip address 10.77.99.11 255.255.255.0
no shutdown
ip default-gateway 10.77.99.1
```

Đối với switch lớp 3 đã bật ip routing, cần sử dụng định tuyến hoặc default route phù hợp thay cho ip default-gateway. Management VLAN cần đáp ứng các yêu cầu:

- Tách khỏi VLAN người dùng và Native VLAN;

- Không cho phép người dùng thông thường truy cập trực tiếp;

- Chỉ cho phép kết nối từ máy quản trị hoặc vùng quản trị được phê duyệt;

- Ưu tiên SSH, HTTPS và SNMPv3;

- Không sử dụng Telnet, HTTP hoặc SNMPv1/v2c nếu không có yêu cầu đặc biệt;

- Ghi log và giám sát các phiên quản trị;

- Sử dụng ACL hoặc firewall để hạn chế nguồn truy cập;

- Không cung cấp DHCP động cho thiết bị hạ tầng nếu không có chính sách quản lý phù hợp. Ví dụ chính sách kiểm soát truy cập vào VLAN quản trị:

```ios
ip access-list extended MANAGEMENT-IN
permit tcp host 10.77.10.10 10.77.99.0 0.0.0.255 eq 22
permit tcp host 10.77.10.10 10.77.99.0 0.0.0.255 eq 443
deny ip any 10.77.99.0 0.0.0.255 log
```

Vị trí và hướng áp ACL phải được xác định theo topology thực tế. Trước khi áp chính sách, cần chuẩn bị kết nối console hoặc đường quản trị ngoài băng để tránh tự khóa quyền truy cập.

### 7.4.5. Phân biệt các loại VLAN và cổng

**Thành phần Chức năng Đặc điểm chính**

Xác định VLAN của thiết bị đầu Một cổng thường thuộc một VLAN Access VLAN cuối dữ liệu Truyền nhiều VLAN trên một Frame thường được gắn thẻ IEEE Trunk liên kết 802.1Q Xử lý frame không gắn thẻ trên Hai đầu trunk phải cấu hình giống Native VLAN trunk nhau Management Có subnet quản trị và bị hạn chế truy Quản trị thiết bị mạng VLAN cập

### 7.4.6. Lỗi thường gặp

Các lỗi cấu hình thường gặp bao gồm:

- VLAN chưa được tạo trên switch;

- Access port được gán sai VLAN;

**dụng**

- Cổng cần trunk nhưng đang hoạt động ở chế độ access;

- Danh sách allowed VLAN thiếu VLAN cần truyền;

- Native VLAN ở hai đầu trunk không giống nhau;

- Sử dụng Management VLAN làm Native VLAN;

- Cho phép quá nhiều VLAN đi qua trunk;

- SVI quản trị ở trạng thái down vì VLAN chưa hoạt động;

- Không có route hoặc default gateway cho địa chỉ quản trị;

- ACL chặn nhầm máy quản trị;

- Cấu hình trunk trên switch không khớp với cấu hình VLAN/SSID trên access point. Access VLAN dùng để kết nối thiết bị đầu cuối, trunk dùng để truyền nhiều VLAN, Native VLAN xử lý frame không gắn thẻ trên trunk, còn Management VLAN phục vụ quản trị thiết bị mạng. Tách biệt rõ bốn thành phần này giúp giảm lỗi cấu hình, kiểm soát phạm vi lưu lượng và nâng cao an toàn cho hệ thống.

## 7.5. Inter-VLAN Routing và nguyên tắc kiểm soát kết nối giữa các vùng mạng

Mỗi VLAN là một mạng logic và một broadcast domain riêng. Thiết bị trong cùng VLAN có thể trao đổi dữ liệu trực tiếp ở lớp 2, nhưng thiết bị thuộc các VLAN khác nhau phải gửi lưu lượng qua thiết bị định tuyến. Quá trình chuyển tiếp lưu lượng giữa các VLAN được gọi là Inter-VLAN Routing. Inter-VLAN Routing tạo khả năng kết nối giữa các vùng mạng, nhưng không tự quyết định người dùng hoặc thiết bị được phép truy cập tài nguyên nào. Vì vậy, định tuyến liên VLAN phải được triển khai đồng thời với ACL, firewall và ma trận kết nối để kiểm soát lưu lượng theo yêu cầu nghiệp vụ.

### 7.5.1. Cơ chế Inter-VLAN Routing

Mỗi VLAN cần có một default gateway thuộc cùng subnet với thiết bị trong VLAN. Gateway có thể được cấu hình trên:

- Giao diện SVI của switch lớp 3;

- Subinterface của router;

- Giao diện hoặc subinterface của firewall. Khi máy trạm cần gửi dữ liệu đến một subnet khác, máy trạm chuyển gói tin đến default gateway. Thiết bị lớp 3 tra cứu bảng định tuyến và chuyển gói tin đến VLAN hoặc mạng đích nếu có route phù hợp. Ví dụ:

- Máy trạm: 10.77.20.50/24;

- Gateway: 10.77.20.1;

- Máy chủ đích: 10.77.60.10/24;

- Gateway máy chủ: 10.77.60.1.

**dụng**

Máy trạm nhận thấy địa chỉ 10.77.60.10 không thuộc subnet của mình nên gửi gói tin đến

#### 10.77.20.1. Thiết bị định tuyến tiếp nhận và chuyển gói tin sang VLAN 60 nếu chính sách

cho phép.

### 7.5.2. Inter-VLAN Routing trên switch lớp 3

Trên switch lớp 3, gateway của mỗi VLAN được tạo bằng SVI. Cần bật chức năng định tuyến IP và bảo đảm VLAN tương ứng đang hoạt động. Ví dụ:

```ios
ip routing
interface vlan 20
description GW_MOT_CUA
ip address 10.77.20.1 255.255.255.0
ip helper-address 10.77.60.10
no shutdown
interface vlan 60
description GW_DUNG_CHUNG
ip address 10.77.60.1 255.255.255.0
no shutdown
```

Trong đó:

- ip routing: bật chức năng định tuyến trên switch;

- interface vlan 20: tạo SVI cho VLAN 20;

- ip address: cấu hình gateway của VLAN;

- ip helper-address: chuyển tiếp yêu cầu DHCP đến máy chủ ở subnet khác;

- no shutdown: kích hoạt giao diện. SVI có thể vẫn ở trạng thái down nếu VLAN chưa được tạo hoặc không có cổng access/trunk hoạt động thuộc VLAN đó. Các lệnh kiểm tra gồm:

```ios
show ip interface brief
show ip route
show vlan brief
show interfaces trunk
```

### 7.5.3. Inter-VLAN Routing qua router hoặc firewall

Trong mô hình router-on-a-stick, một cổng vật lý của router được chia thành nhiều subinterface. Mỗi subinterface phục vụ một VLAN và sử dụng chuẩn đóng gói IEEE 802.1Q. Ví dụ:

```ios
interface GigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 10.77.20.1 255.255.255.0
interface GigabitEthernet0/0.60
encapsulation dot1Q 60
```

**dụng**

```ios
ip address 10.77.60.1 255.255.255.0
```

Cổng switch nối với router phải được cấu hình trunk và cho phép các VLAN tương ứng. Nếu gateway của các VLAN được đặt trên firewall, lưu lượng liên vùng phải đi qua firewall. Phương án này phù hợp khi cần:

- Kiểm soát kết nối theo zone;

- Theo dõi trạng thái phiên;

- Ghi log chi tiết;

- Kiểm tra ứng dụng hoặc người dùng;

- Áp dụng chính sách an toàn tập trung.

### 7.5.4. Lựa chọn điểm thực thi chính sách

Điểm thực thi chính sách là thiết bị hoặc giao diện thực hiện việc cho phép hay từ chối lưu lượng giữa các vùng mạng. Có thể lựa chọn:

**Điểm thực thi Khả năng phù hợp**

ACL trên switch lớp 3 Kiểm soát cơ bản theo địa chỉ IP, giao thức và cổng ACL trên router Kiểm soát lưu lượng tại các giao diện định tuyến Firewall Kiểm soát stateful, theo zone, ứng dụng và ghi log tập trung Kết hợp switch và firewall Phân lớp kiểm soát nhưng cần tránh rule trùng lặp Nếu các SVI được đặt trên core switch thì lưu lượng giữa các VLAN có thể được định tuyến trực tiếp tại switch và không đi qua firewall. Khi đó, firewall sẽ không nhìn thấy hoặc kiểm soát được lưu lượng liên VLAN. Vì vậy, kiến trúc phải xác định rõ:

- Gateway của từng VLAN đặt ở đâu;

- Lưu lượng đi qua thiết bị nào;

- ACL hoặc firewall rule được áp tại đâu;

- Giao diện và chiều áp chính sách;

- Thiết bị nào ghi log và lưu bằng chứng. Không nên đặt nhiều ACL rải rác mà không có hồ sơ quản lý vì dễ tạo rule chồng lấn, khó kiểm tra và khó xác định nguyên nhân khi xảy ra sự cố.

### 7.5.5. Nguyên tắc kiểm soát kết nối

Kết nối giữa các vùng mạng phải tuân thủ nguyên tắc cấp quyền tối thiểu: chỉ cho phép đúng nguồn, đích và dịch vụ cần thiết để thực hiện nghiệp vụ. Các nguyên tắc cơ bản gồm:

- Mặc định không cho phép các VLAN truy cập tùy ý lẫn nhau.

- Mỗi quyền truy cập phải có lý do nghiệp vụ rõ ràng.

- Chỉ cho phép đúng địa chỉ đích, giao thức và cổng dịch vụ cần thiết.

- Tách riêng quyền quản trị khỏi quyền sử dụng thông thường.

- Wi-Fi khách chỉ được sử dụng Internet và không được truy cập mạng nội bộ.

**dụng**

- Camera/IoT chỉ được kết nối đến NVR, DNS, NTP hoặc máy chủ quản lý được phê duyệt.

- VLAN người dùng không được truy cập trực tiếp Management VLAN.

- Chỉ máy quản trị được phê duyệt mới được truy cập thiết bị mạng.

- Rule cụ thể phải được đặt trước rule tổng quát.

- Phải kiểm tra implicit deny ở cuối ACL hoặc firewall policy.

- Kiểm soát đồng thời IPv4 và IPv6 nếu hệ thống hỗ trợ cả hai giao thức.

- Mọi thay đổi phải có người phê duyệt, phương án kiểm thử và rollback.

### 7.5.6. Xây dựng ma trận kết nối

Trước khi cấu hình ACL hoặc firewall, cần lập ma trận kết nối. Mỗi dòng trong ma trận phải trả lời được:

- Lưu lượng xuất phát từ vùng nào?

- Được gửi đến địa chỉ hoặc vùng nào?

- Sử dụng giao thức và cổng nào?

- Được cho phép hay từ chối?

- Vì sao cần chính sách đó?

- Ai chịu trách nhiệm?

- Kiểm tra bằng phép thử nào? Ví dụ:

**Chính**

**Nguồn Đích Dịch vụ Lý do**

**sách**

Máy chủ nghiệp MOT_CUA HTTPS Cho phép Xử lý hồ sơ vụ Cô lập thiết bị WIFI_KHACH Các mạng nội bộ Mọi dịch vụ Từ chối khách WIFI_KHACH Internet DNS, HTTP/HTTPS Cho phép Truy cập Internet Cổng theo giải phápCho phép Ghi và xem hình CAMERA_IOT NVR camera ảnh Hạn chế rủi ro CAMERA_IOT VLAN người dùng Mọi dịch vụ Từ chối IoT Máy quản trị MANAGEMENT SSH, HTTPS, SNMPv3 Cho phép Quản trị thiết bị VLAN người Bảo vệ hạ tầng MANAGEMENT Mọi dịch vụ Từ chối dùng mạng Không nên sử dụng các mô tả mơ hồ như “cho phép truy cập máy chủ” hoặc “chặn Internet”. Chính sách phải xác định được nguồn, đích, giao thức, cổng và chiều khởi tạo kết nối.

**dụng**

### 7.5.7. Kiểm soát bằng ACL

Extended ACL có thể kiểm tra giao thức, địa chỉ nguồn, địa chỉ đích và cổng dịch vụ. ACL được xử lý từ trên xuống, dừng tại dòng đầu tiên khớp và có implicit deny ở cuối. Ví dụ chặn Wi-Fi khách truy cập các mạng riêng nhưng cho phép sử dụng Internet:

```ios
ip access-list extended GUEST-IN
```

remark Cho phep DNS den may chu duoc phep

```ios
permit udp 10.77.80.0 0.0.0.255 host 10.77.60.10 eq domain
```

remark Chan truy cap cac mang noi bo

```ios
deny ip 10.77.80.0 0.0.0.255 10.0.0.0 0.255.255.255 log
deny ip 10.77.80.0 0.0.0.255 172.16.0.0 0.15.255.255 log
deny ip 10.77.80.0 0.0.0.255 192.168.0.0 0.0.255.255 log
```

remark Cho phep DNS va Web ra Internet

```ios
permit udp 10.77.80.0 0.0.0.255 any eq domain
permit tcp 10.77.80.0 0.0.0.255 any eq 80
permit tcp 10.77.80.0 0.0.0.255 any eq 443
deny ip any any log
```

Áp ACL theo chiều lưu lượng đi vào SVI của VLAN khách:

```ios
interface vlan 80
ip access-group GUEST-IN in
```

Nếu sử dụng DNS nội bộ, dòng cho phép DNS phải được đặt trước các dòng chặn mạng nội bộ. Nếu đặt sau, gói DNS sẽ khớp dòng deny trước và bị loại bỏ. ACL IOS truyền thống là cơ chế stateless. ACL không tự theo dõi đầy đủ trạng thái phiên như firewall; vì vậy cần xem xét lưu lượng phản hồi, giao thức sử dụng và các ACL khác trên đường đi.

### 7.5.8. Kiểm thử chính sách liên vùng

Mỗi rule phải có ít nhất một phép thử tương ứng. Cần thực hiện cả:

- Positive test: chứng minh lưu lượng được phép hoạt động;

- Negative test: chứng minh lưu lượng bị cấm thực sự bị chặn. Ví dụ:

**Phép thử Kết quả mong đợi Bằng chứng**

Ping/TCP thất bại và có Khách → máy cán bộ Từ chối counter/log Cho phép dịch vụ được Khách → Internet DNS và HTTPS hoạt động duyệt Camera → NVR Cho phép đúng cổng Kết nối thành công và có log Camera → Management Từ chối SSH/HTTPS thất bại Đăng nhập SSH/HTTPS thành Máy quản trị → switch Cho phép công Máy người dùng → Từ chối Không mở được phiên quản trị switch Các lệnh hỗ trợ kiểm tra có thể gồm:

```ios
show access-lists
```

**dụng**

```ios
show ip interface
show ip route
show logging
ping <DIA_CHI_DICH>
traceroute <DIA_CHI_DICH>
nslookup <TEN_MIEN>
```

Trước khi áp chính sách, cần lưu cấu hình hiện tại và chuẩn bị kết nối console hoặc đường quản trị ngoài băng. Sau khi thay đổi, phải kiểm tra đường quản trị trước, chạy toàn bộ test matrix, xem counter/log và rollback nếu kết quả vượt ngoài phạm vi dự kiến. Inter-VLAN Routing cung cấp đường đi giữa các VLAN, còn ACL hoặc firewall quyết định lưu lượng nào được phép sử dụng đường đi đó. Thiết kế an toàn phải xác định rõ gateway, điểm thực thi chính sách, ma trận kết nối, vị trí áp rule và bằng chứng kiểm thử cho từng quyền truy cập.

## 7.6. ACL cơ bản và nguyên tắc cấp quyền tối thiểu

Access Control List – ACL là danh sách các điều kiện dùng để cho phép hoặc từ chối lưu lượng đi qua router, switch lớp 3 hoặc thiết bị mạng. ACL thường được sử dụng để kiểm soát kết nối giữa các VLAN, hạn chế truy cập vào vùng quản trị và cô lập những vùng mạng có mức độ tin cậy thấp. ACL cơ bản có thể kiểm tra địa chỉ IP, giao thức và cổng dịch vụ. Tuy nhiên, ACL truyền thống thường hoạt động theo cơ chế stateless và không thay thế hoàn toàn firewall stateful.

### 7.6.1. Phân loại ACL

Trên thiết bị Cisco, ACL IPv4 thường được chia thành hai loại:

**Loại ACL Thông tin kiểm tra Phạm vi sử dụng**

Standard ACL Địa chỉ IP nguồn Kiểm soát đơn giản theo nguồn Extended ACL Giao thức, nguồn, đích và cổng Kiểm soát chi tiết giữa các vùng Standard ACL chỉ kiểm tra địa chỉ nguồn nên thường được đặt gần đích để tránh chặn các lưu lượng hợp lệ khác từ cùng nguồn. Extended ACL có thể kiểm tra cả nguồn, đích, giao thức và cổng dịch vụ nên thường được đặt gần nguồn. Tuy nhiên, vị trí thực tế phải được xác định dựa trên topology, đường đi của gói tin và khả năng quản lý. Nên sử dụng named ACL thay cho numbered ACL vì tên ACL giúp thể hiện mục đích và thuận tiện khi bảo trì.

### 7.6.2. Cách ACL xử lý lưu lượng

ACL bao gồm nhiều Access Control Entry – ACE. Mỗi ACE là một dòng permit hoặc deny. Thiết bị xử lý ACL theo các nguyên tắc:

1. Kiểm tra các ACE từ trên xuống.

2. Dừng tại dòng đầu tiên khớp với gói tin.

3. Thực hiện hành động permit hoặc deny của dòng đó.

4. Nếu không có dòng nào khớp, gói tin bị chặn bởi implicit deny ở cuối ACL. Do đó, thứ tự của các ACE có ý nghĩa quyết định. Rule cụ thể phải được đặt trước rule tổng quát. Ví dụ sau không đúng nếu máy chủ DNS 10.77.60.10 nằm trong mạng nội bộ:

**dụng**

```ios
deny ip 10.77.80.0 0.0.0.255 10.0.0.0 0.255.255.255
permit udp 10.77.80.0 0.0.0.255 host 10.77.60.10 eq domain
```

Gói DNS sẽ khớp dòng deny trước và không bao giờ đến dòng permit. Cần đưa dòng cho phép DNS lên trước:

```ios
permit udp 10.77.80.0 0.0.0.255 host 10.77.60.10 eq domain
deny ip 10.77.80.0 0.0.0.255 10.0.0.0 0.255.255.255
```

### 7.6.3. Wildcard mask

ACL Cisco thường sử dụng wildcard mask để xác định phần địa chỉ cần so khớp. Wildcard mask là giá trị đảo của subnet mask.

**Subnet mask Wildcard mask**

#### 255.255.255.0 0.0.0.255

#### 255.255.255.128 0.0.0.127

#### 255.255.255.192 0.0.0.63

#### 255.255.255.255 0.0.0.0

Quy tắc đọc wildcard mask:

- Bit 0: phải so khớp;

- Bit 1: không cần so khớp. Ví dụ:

#### 10.77.80.0 0.0.0.255

biểu diễn toàn bộ subnet 10.77.80.0/24. Từ khóa host được dùng cho một địa chỉ duy nhất:

host 10.77.60.10 Từ khóa any đại diện cho mọi địa chỉ:

any

### 7.6.4. Cú pháp extended ACL

Cấu trúc tổng quát:

permit|deny <protocol> <source> <source-wildcard> <destination> <destination-wildcard> [operator port] [log] Ví dụ cho phép người dùng VLAN 20 truy cập máy chủ nghiệp vụ bằng HTTPS:

```ios
ip access-list extended MOT-CUA-IN
```

remark Cho phep truy cap ung dung nghiep vu

```ios
permit tcp 10.77.20.0 0.0.0.255 host 10.77.60.20 eq 443
deny ip any any log
```

Trong đó:

- tcp: giao thức cần kiểm tra;

- 10.77.20.0 0.0.0.255: subnet nguồn;

- host 10.77.60.20: máy chủ đích;

- eq 443: cổng HTTPS;

- log: ghi log khi ACE khớp.

### 7.6.5. Vị trí và hướng áp ACL

ACL chỉ có hiệu lực khi được gắn vào một giao diện và một hướng cụ thể:

**dụng**

- in: kiểm tra gói tin khi đi vào giao diện;

- out: kiểm tra gói tin trước khi rời khỏi giao diện. Ví dụ áp ACL theo chiều đi vào SVI của VLAN 20:

```ios
interface vlan 20
ip access-group MOT-CUA-IN in
```

Để xác định đúng vị trí và hướng áp, cần:

1. Xác định địa chỉ nguồn và đích.

2. Vẽ đường đi của gói tin.

3. Xác định gói tin đi vào và đi ra giao diện nào.

4. Chọn điểm kiểm soát gần nguồn hoặc điểm kiểm soát tập trung.

5. Kiểm tra ảnh hưởng đến lưu lượng phản hồi và các dịch vụ nền tảng. Một ACL có nội dung đúng nhưng áp sai giao diện hoặc sai hướng sẽ không tạo ra kết quả mong muốn.

### 7.6.6. Nguyên tắc cấp quyền tối thiểu

Cấp quyền tối thiểu có nghĩa là mỗi người dùng, thiết bị hoặc vùng mạng chỉ được sử dụng những kết nối cần thiết để thực hiện đúng chức năng. Khi xây dựng ACL cần tuân thủ:

- Mặc định từ chối các kết nối chưa được phê duyệt.

- Chỉ cho phép đúng địa chỉ nguồn.

- Chỉ cho phép đúng địa chỉ hoặc subnet đích.

- Chỉ mở giao thức và cổng dịch vụ cần thiết.

- Không sử dụng permit ip any any nếu không có lý do và phê duyệt rõ ràng.

- Tách quyền sử dụng dịch vụ khỏi quyền quản trị.

- Giới hạn truy cập Management VLAN theo máy quản trị cụ thể.

- Wi-Fi khách không được truy cập các mạng nội bộ.

- Camera/IoT chỉ được kết nối đến NVR, DNS, NTP và dịch vụ quản lý đã duyệt.

- Rule cụ thể phải đứng trước rule tổng quát.

- Ghi remark để mô tả mục đích của từng nhóm ACE.

- Sử dụng log có chọn lọc để tránh tạo quá nhiều log.

- Rà soát và loại bỏ các ACE không còn sử dụng.

- Kiểm soát riêng IPv4 và IPv6; ACL IPv4 không tự bảo vệ lưu lượng IPv6. Mọi dòng permit cần trả lời được các câu hỏi:

- Ai hoặc vùng nào được truy cập?

- Truy cập đến đâu?

- Sử dụng dịch vụ nào?

- Vì sao cần quyền truy cập?

- Ai phê duyệt và chịu trách nhiệm?

- Phép thử nào chứng minh rule hoạt động đúng?

### 7.6.7. Ví dụ ACL cho Wi-Fi khách

Yêu cầu:

- Cho phép truy vấn DNS đến máy chủ DNS nội bộ;

- Không cho phép truy cập các mạng nội bộ khác;

- Cho phép DNS, HTTP và HTTPS ra Internet;

**dụng**

- Chặn và ghi log các lưu lượng còn lại. Cấu hình minh họa:

```ios
ip access-list extended GUEST-IN
```

remark Cho phep DNS noi bo

```ios
permit udp 10.77.80.0 0.0.0.255 host 10.77.60.10 eq domain
permit tcp 10.77.80.0 0.0.0.255 host 10.77.60.10 eq domain
```

remark Chan truy cap cac mang rieng

```ios
deny ip 10.77.80.0 0.0.0.255 10.0.0.0 0.255.255.255 log
deny ip 10.77.80.0 0.0.0.255 172.16.0.0 0.15.255.255 log
deny ip 10.77.80.0 0.0.0.255 192.168.0.0 0.0.255.255 log
```

remark Cho phep cac dich vu Internet duoc phep

```ios
permit udp 10.77.80.0 0.0.0.255 any eq domain
permit tcp 10.77.80.0 0.0.0.255 any eq 80
permit tcp 10.77.80.0 0.0.0.255 any eq 443
```

remark Chan cac luu luong con lai

```ios
deny ip any any log
```

Áp ACL:

```ios
interface vlan 80
ip access-group GUEST-IN in
```

Đây là cấu hình phục vụ minh họa. Trong hệ thống thực tế cần xem xét thêm DHCP, captive portal, NTP, cập nhật thiết bị, ICMP cần thiết, IPv6, NAT và các route đặc thù.

### 7.6.8. Quản lý ACL an toàn

Trước khi thay đổi ACL cần:

- Lập ma trận kết nối và test matrix;

- Sao lưu cấu hình hiện tại;

- Kiểm tra đường quản trị;

- Chuẩn bị console hoặc kênh quản trị ngoài băng;

- Xác định điều kiện dừng và phương án rollback;

- Thực hiện thay đổi nhỏ, có thể kiểm soát;

- Kiểm tra ngay sau mỗi nhóm thay đổi. Nên sử dụng sequence number để chèn hoặc xóa ACE mà không phải viết lại toàn bộ ACL:

```ios
ip access-list extended GUEST-IN
```

10 remark Cho phep DNS noi bo 20 permit udp 10.77.80.0 0.0.0.255 host 10.77.60.10 eq domain 30 deny ip 10.77.80.0 0.0.0.255 10.0.0.0 0.255.255.255 log Kiểm tra ACL bằng các lệnh:

```ios
show access-lists
show ip access-lists
show ip interface
show running-config | section access-list
```

**dụng**

Hit count cho biết số gói tin đã khớp với từng ACE. Một ACE không có hit có thể do chưa phát sinh lưu lượng, viết sai điều kiện, áp sai giao diện hoặc áp sai hướng.

### 7.6.9. Kiểm thử ACL

Cần kiểm tra cả luồng được phép và luồng bị chặn:

**Phép thử Kết quả mong đợi**

Wi-Fi khách → DNS được duyệt Cho phép Wi-Fi khách → Internet HTTPS Cho phép Wi-Fi khách → máy người dùng Từ chối Camera → NVR đúng cổng Cho phép Camera → Management VLAN Từ chối Máy quản trị → switch bằng SSH Cho phép Máy người dùng → switch bằng SSH Từ chối Mỗi phép thử cần ghi nguồn, đích, giao thức, kết quả mong đợi, kết quả thực tế, hit count hoặc log và mã bằng chứng. ACL là công cụ kiểm soát lưu lượng dựa trên các điều kiện cụ thể. Hiệu quả của ACL phụ thuộc vào thứ tự ACE, wildcard mask, vị trí và hướng áp. Nguyên tắc cấp quyền tối thiểu yêu cầu chỉ cho phép đúng nguồn, đúng đích và đúng dịch vụ cần thiết, đồng thời phải chứng minh bằng các phép thử cụ thể.

## 7.7. Cô lập mạng Wi-Fi khách, mạng camera/IoT và vùng quản trị thiết bị

Wi-Fi khách, camera/IoT và thiết bị quản trị có đặc điểm sử dụng, mức độ tin cậy và yêu cầu bảo vệ khác nhau. Nếu đặt chung với mạng người dùng hoặc cho phép kết nối tùy ý giữa các vùng, thiết bị bị xâm nhập có thể được sử dụng làm điểm trung gian để truy cập tài nguyên nội bộ. Do đó, mỗi nhóm phải được bố trí trong VLAN và subnet riêng, đồng thời áp dụng ACL hoặc firewall theo nguyên tắc cấp quyền tối thiểu.

### 7.7.1. Nguyên tắc chung

Việc cô lập các vùng mạng cần tuân thủ:

- Mỗi nhóm thiết bị sử dụng một VLAN và subnet riêng.

- Không cho phép kết nối liên vùng theo mặc định.

- Chỉ mở đúng địa chỉ đích, giao thức và cổng dịch vụ cần thiết.

- Tách lưu lượng sử dụng thông thường khỏi lưu lượng quản trị.

- Quản lý đồng thời IPv4 và IPv6.

- Ghi log có chọn lọc đối với các kết nối bị từ chối.

- Kiểm tra cả luồng được phép và luồng bị chặn.

- Mọi ngoại lệ phải có lý do, chủ sở hữu, thời hạn và người phê duyệt.

- Việc phân VLAN phải đi kèm ACL hoặc firewall; chỉ tạo VLAN chưa đủ để cô lập. Ví dụ phân vùng:

**VLAN Tên vùng Subnet Mục đích**

50 CAMERA_IOT 10.77.50.0/24 Camera và thiết bị IoT 80 WIFI_KHACH 10.77.80.0/24 Thiết bị của khách 99 MANAGEMENT 10.77.99.0/24 Quản trị thiết bị mạng

**dụng**

### 7.7.2. Cô lập mạng Wi-Fi khách

Wi-Fi khách phục vụ thiết bị không thuộc quyền quản lý của đơn vị. Các thiết bị này không được xem là đáng tin cậy và không được truy cập tài nguyên nội bộ. Mạng Wi-Fi khách cần đáp ứng:

- Sử dụng SSID riêng;

- Ánh xạ SSID vào VLAN khách riêng;

- Sử dụng DHCP scope riêng;

- Không dùng chung subnet với Wi-Fi cán bộ;

- Không được truy cập các subnet nội bộ;

- Chỉ được truy cập Internet qua firewall và NAT;

- Chỉ cho phép các dịch vụ cần thiết;

- Bật client isolation khi access point hỗ trợ;

- Áp dụng captive portal nếu chính sách của đơn vị yêu cầu;

- Giới hạn băng thông, thời gian sử dụng hoặc số thiết bị khi cần thiết. Chính sách cơ bản:

**Nguồn Đích Dịch vụ Hành động**

Wi-Fi khách DHCP server/relay DHCP Cho phép Wi-Fi khách DNS được duyệt DNS Cho phép Wi-Fi khách Internet HTTP/HTTPS Cho phép Wi-Fi khách Các mạng nội bộ Mọi dịch vụ Từ chối Wi-Fi khách Management VLAN Mọi dịch vụ Từ chối Khách này Khách khác Mọi dịch vụ Từ chối nếu có client isolation Ví dụ ACL:

```ios
ip access-list extended GUEST-IN
```

remark Cho phep DNS noi bo duoc duyet

```ios
permit udp 10.77.80.0 0.0.0.255 host 10.77.60.10 eq domain
permit tcp 10.77.80.0 0.0.0.255 host 10.77.60.10 eq domain
```

remark Chan cac mang noi bo

```ios
deny ip 10.77.80.0 0.0.0.255 10.0.0.0 0.255.255.255 log
deny ip 10.77.80.0 0.0.0.255 172.16.0.0 0.15.255.255 log
deny ip 10.77.80.0 0.0.0.255 192.168.0.0 0.0.255.255 log
```

remark Cho phep dich vu Internet

```ios
permit udp 10.77.80.0 0.0.0.255 any eq domain
permit tcp 10.77.80.0 0.0.0.255 any eq 80
permit tcp 10.77.80.0 0.0.0.255 any eq 443
deny ip any any log
```

Áp ACL theo chiều đi vào SVI của VLAN khách:

```ios
interface vlan 80
ip access-group GUEST-IN in
```

**dụng**

Nếu DNS được đặt trong mạng nội bộ, dòng cho phép DNS phải đứng trước dòng chặn các dải mạng nội bộ.

### 7.7.3. Cô lập mạng camera và IoT

Camera và thiết bị IoT thường có hệ điều hành hạn chế, ít được cập nhật và có thể sử dụng giao thức riêng của nhà sản xuất. Vì vậy, không nên đặt các thiết bị này trong VLAN người dùng hoặc Management VLAN. Mạng camera/IoT cần đáp ứng:

- Sử dụng VLAN và subnet riêng;

- Chỉ cho phép thiết bị đã được phê duyệt kết nối;

- Camera chỉ được gửi dữ liệu đến NVR hoặc máy chủ quản lý;

- Chỉ cho phép DNS, NTP và dịch vụ cập nhật khi thực sự cần thiết;

- Không cho phép truy cập tùy ý đến Internet;

- Không cho phép camera/IoT khởi tạo kết nối đến VLAN người dùng;

- Không cho phép truy cập Management VLAN;

- Chỉ máy quản trị được duyệt mới được cấu hình thiết bị;

- Thay đổi mật khẩu mặc định và tắt dịch vụ không sử dụng;

- Theo dõi kết nối bất thường và các lần xác thực thất bại. Chính sách mẫu:

**Nguồn Đích Dịch vụ Hành động**

Camera/IoT NVR Cổng theo giải pháp camera Cho phép Camera/IoT DNS nội bộ DNS Cho phép Camera/IoT NTP nội bộ NTP Cho phép Camera/IoT VLAN người dùng Mọi dịch vụ Từ chối Camera/IoT Management VLAN Mọi dịch vụ Từ chối Camera/IoT Internet Mọi dịch vụ Từ chối theo mặc định Máy quản trị Camera/IoT HTTPS/SSH hoặc cổng quản trị Cho phép có giới hạn Ví dụ ACL, giả sử:

- Mạng camera/IoT: 10.77.50.0/24;

- NVR: 10.77.60.20;

- DNS: 10.77.60.10;

- NTP: 10.77.60.11;

- Máy quản trị: 10.77.10.10.

```ios
ip access-list extended CAMERA-IOT-IN
```

remark Cho phep camera ket noi NVR

```ios
permit tcp 10.77.50.0 0.0.0.255 host 10.77.60.20 eq 554
permit tcp 10.77.50.0 0.0.0.255 host 10.77.60.20 eq 443
```

remark Cho phep dich vu ha tang

```ios
permit udp 10.77.50.0 0.0.0.255 host 10.77.60.10 eq domain
permit udp 10.77.50.0 0.0.0.255 host 10.77.60.11 eq ntp
```

remark Chan camera truy cap cac vung khac

**dụng**

```ios
deny ip 10.77.50.0 0.0.0.255 10.77.0.0 0.0.255.255 log
deny ip any any log
```

Áp ACL:

```ios
interface vlan 50
ip access-group CAMERA-IOT-IN in
```

Cổng sử dụng giữa camera và NVR phải được xác định theo giải pháp thực tế. Không nên mặc định mọi hệ thống camera đều sử dụng cùng cổng dịch vụ. ACL áp theo chiều vào VLAN camera kiểm soát các kết nối do camera/IoT khởi tạo. Quyền truy cập từ máy quản trị đến camera cần được kiểm soát tại điểm phù hợp khác hoặc bằng firewall stateful.

### 7.7.4. Bảo vệ vùng quản trị thiết bị

Management VLAN chứa địa chỉ quản trị của switch, router, firewall, access point, wireless controller và các thiết bị hạ tầng. Đây là vùng có mức độ nhạy cảm cao vì nếu bị truy cập trái phép, đối tượng tấn công có thể thay đổi cấu hình của toàn bộ hệ thống. Vùng quản trị cần đáp ứng:

- Tách khỏi VLAN người dùng, VLAN khách và VLAN camera/IoT;

- Không sử dụng làm Native VLAN;

- Chỉ cho phép máy quản trị hoặc jump server được phê duyệt truy cập;

- Không cấp DHCP động cho thiết bị hạ tầng nếu không có quy trình quản lý;

- Sử dụng địa chỉ tĩnh hoặc DHCP reservation;

- Ưu tiên SSH, HTTPS và SNMPv3;

- Tắt Telnet, HTTP, SNMPv1/v2c và dịch vụ không cần thiết;

- Xác thực quản trị tập trung nếu hạ tầng hỗ trợ;

- Ghi log đăng nhập, thay đổi cấu hình và phiên quản trị;

- Đồng bộ thời gian bằng NTP được kiểm soát;

- Sao lưu cấu hình định kỳ;

- Chuẩn bị console hoặc đường quản trị ngoài băng. Chính sách mẫu:

**Nguồn Đích Dịch vụ Hành động**

Máy quản trị Thiết bị mạng SSH/HTTPS/SNMPv3 Cho phép Máy chủ giám sát Thiết bị mạng SNMPv3, Syslog, ICMP cần thiết Cho phép Máy chủ sao lưu Thiết bị mạng Dịch vụ sao lưu được duyệt Cho phép VLAN người dùng Management VLAN Mọi dịch vụ Từ chối Wi-Fi khách Management VLAN Mọi dịch vụ Từ chối Camera/IoT Management VLAN Mọi dịch vụ Từ chối Ví dụ chỉ cho phép máy quản trị 10.77.10.10 kết nối SSH và HTTPS đến Management VLAN:

```ios
ip access-list extended TO-MANAGEMENT
```

remark Cho phep may quan tri

```ios
permit tcp host 10.77.10.10 10.77.99.0 0.0.0.255 eq 22
permit tcp host 10.77.10.10 10.77.99.0 0.0.0.255 eq 443
```

**dụng**

remark Chan cac nguon khac

```ios
deny ip any 10.77.99.0 0.0.0.255 log
```

Vị trí và hướng áp ACL phải được lựa chọn theo topology. Trước khi áp chính sách, cần bảo đảm còn đường console hoặc quản trị ngoài băng để tránh tự khóa quyền truy cập.

### 7.7.5. Ma trận kiểm soát tổng hợp

**Nguồn Wi-Fi khách Camera/IoT Management Internet**

Cho phép dịch vụ Wi-Fi khách Cô lập client Từ chối Từ chối đã duyệt Theo nhu cầu nội Camera/IoT Từ chối Từ chối Từ chối mặc định vùng Theo nhu cầu Cho phép quản trị cóCho phép dịch vụ Máy quản trị Theo chính sách giới hạn quản trị Người dùngTừ chối hoặc Cho phép theo Từ chối mặc định Từ chối nội bộ không cần chính sách Ma trận trên chỉ thể hiện nguyên tắc tổng quát. Khi triển khai phải chuyển từng ô thành rule cụ thể, xác định địa chỉ nguồn, địa chỉ đích, giao thức, cổng dịch vụ, chủ sở hữu và mã kiểm thử.

### 7.7.6. Kiểm thử khả năng cô lập

Cần thực hiện cả positive test và negative test:

**Phép thử Kết quả mong đợi Bằng chứng**

Khách → Internet HTTPS Cho phép Truy cập thành công Kết nối thất bại, có Khách → máy người dùng Từ chối counter/log Khách → Management VLAN Từ chối SSH/HTTPS thất bại Từ chối nếu bật client Khách A → khách B Không kết nối trực tiếp isolation Camera → NVR đúng cổng Cho phép Kết nối thành công Camera → DNS/NTP được Cho phép Phân giải tên và đồng bộ giờ duyệt Camera → máy người dùng Từ chối Kết nối thất bại Camera → Internet Từ chối mặc định Có counter/log phù hợp Máy quản trị → switch Cho phép SSH/HTTPS thành công Không mở được phiên quản Máy người dùng → switch Từ chối trị Khi kiểm thử cần ghi rõ nguồn, đích, giao thức, kết quả mong đợi, kết quả thực tế, hit count hoặc log và mã bằng chứng. Sau khi thay đổi chính sách phải kiểm tra lại toàn bộ ma trận, không chỉ kiểm tra riêng rule vừa sửa. Wi-Fi khách phải được giới hạn chủ yếu ở Internet, camera/IoT chỉ được kết nối đến các dịch vụ cần thiết, còn Management VLAN chỉ tiếp nhận lưu lượng từ nguồn quản trị được phê duyệt. Việc cô lập phải được chứng minh bằng VLAN riêng, chính sách liên vùng và kết quả kiểm thử cụ thể.

---

[← Chương 06](Chuong-06.md) | [← Mục lục Giáo trình](README.md) | [← Trang chủ Repo](../README.md) | [Chương 08 →](Chuong-08.md)
