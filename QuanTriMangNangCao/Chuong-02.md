# Chương 02: Switching - VLAN & Network Segmentation

> *Nguồn: Giáo trình **Quản trị mạng nâng cao – DTTYC** (Trang sách 36–57).*

---

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

1. Hiểu vai trò của switch và nguyên lý chuyển tiếp frame dựa trên MAC Address Table.

2. Phân biệt Broadcast Domain và Collision Domain trong mạng LAN.

3. Hiểu mục đích của VLAN và phân đoạn mạng logic để nâng cao hiệu quả, khả năng quản lý và bảo mật.

4. Phân biệt Access VLAN, Native VLAN và nguyên lý hoạt động của trunk giữa các switch.

5. Nhận biết và xử lý các lỗi VLAN/trunk cơ bản như sai VLAN, VLAN mismatch, Native VLAN mismatch.

6. Hiểu vai trò của STP trong phòng chống loop Layer 2; nhận biết Root Bridge, port roles và port states.

7. Nắm được nguyên lý cơ bản của RSTP và sự cải tiến về tốc độ hội tụ so với STP.

## 2.1. Giới thiệu

Chương trước đã cung cấp cho người học kiến thức về địa chỉ IP, subnet và xây dựng IP Plan phục vụ tổ chức mạng. Trên cơ sở đó, Chương 2 tập trung vào quá trình chuyển mạch Ethernet và phân đoạn mạng bằng VLAN. Người học sẽ tìm hiểu cách switch học địa chỉ MAC, chuyển tiếp frame, tổ chức các thiết bị vào từng VLAN, cấu hình Access Port và đường Trunk, đồng thời sử dụng STP/RSTP để ngăn vòng lặp lớp 2 trong hệ thống có các đường kết nối dự phòng. Nội dung của chương được xây dựng theo hướng liên kết giữa lý thuyết và thực hành. Các kiến thức về MAC Address Table, VLAN, Trunk và STP/RSTP sẽ được áp dụng trực tiếp trên mô hình các switch Cisco trong môi trường mô phỏng Packet Tracer. Trong chương này, các nội dung lý thuyết và thực hành được triển khai dựa trên một mô hình mạng LAN gồm ba switch kết nối với nhau và phục vụ nhiều nhóm người dùng. Các thiết bị đầu cuối được phân chia vào VLAN 10 và VLAN 20 nhằm minh họa quá trình phân đoạn mạng và giới hạn phạm vi broadcast. Bên cạnh các VLAN dành cho người dùng, VLAN 99 được sử dụng làm VLAN quản trị thiết bị mạng, trong khi VLAN 999 được sử dụng làm Native/Parking VLAN và không bố trí thiết bị người dùng. Các liên kết giữa các switch được cấu hình ở chế độ trunk để có thể truyền lưu lượng của nhiều VLAN trên cùng một đường kết nối. Ba switch được kết nối theo mô hình có đường dự phòng nhằm tăng khả năng duy trì kết nối khi một liên kết xảy ra sự cố. Tuy nhiên, việc tồn tại nhiều đường truyền ở lớp 2 có thể tạo ra vòng lặp mạng. Vì vậy, STP/RSTP được sử dụng để xây dựng một topology logic không vòng lặp, đồng thời duy trì các đường kết nối dự phòng phục vụ quá trình khôi phục khi liên kết chính gặp sự cố. Thông qua mô hình này, người học sẽ lần lượt quan sát và thực hiện quá trình switch học địa chỉ MAC, tạo VLAN, gán Access Port, cấu hình Trunk, kiểm tra hoạt động của STP/RSTP và chuẩn bị nền tảng cho Inter-VLAN Routing ở nội dung tiếp theo.

## 2.2. Switching trong mạng LAN

Switch là thiết bị được sử dụng phổ biến trong mạng LAN để kết nối các thiết bị như máy tính, máy in, máy chủ và các thiết bị mạng khác. Switch hoạt động chủ yếu ở lớp liên kết dữ liệu (Data Link Layer – Layer 2) của mô hình OSI và thực hiện chuyển tiếp các khung dữ liệu Ethernet dựa trên địa chỉ MAC. Switch là thiết bị trung tâm trong mạng LAN, có nhiệm vụ kết nối các máy tính, máy in, access point, camera, máy chủ và những thiết bị mạng khác. Switch hoạt động chủ yếu tại lớp liên kết dữ liệu, sử dụng địa chỉ MAC để xác định cổng chuyển tiếp frame Ethernet. Khác với hub gửi dữ liệu ra tất cả các cổng, switch phân tích địa chỉ MAC đích và chuyển frame đến cổng phù hợp. Cơ chế này giúp giảm lưu lượng không cần thiết, tăng hiệu quả sử dụng băng thông và hạn chế khả năng các thiết bị nhận được frame không dành cho mình. Trong quá trình hoạt động, switch duy trì một bảng địa chỉ MAC (MAC Address Table) để ghi nhận địa chỉ MAC của các thiết bị và cổng tương ứng mà thiết bị đó được kết nối. Nhờ bảng địa chỉ MAC, switch có thể xác định vị trí của thiết bị đích và chuyển frame đến đúng cổng cần thiết thay vì gửi dữ liệu ra tất cả các cổng.

### 2.2.1. Vai trò của switch

Switch cung cấp điểm kết nối tập trung cho các thiết bị trong mạng LAN. Mỗi thiết bị đầu cuối thường được kết nối vào một cổng access của switch. Các switch có thể kết nối với nhau bằng đường trunk để vận chuyển lưu lượng của nhiều VLAN giữa các khu vực hoặc tầng của tòa nhà. Trong quá trình hoạt động, switch thực hiện ba chức năng chính: học địa chỉ MAC, chuyển tiếp frame và lọc frame. Switch học địa chỉ MAC nguồn của thiết bị, ghi nhận cổng tương ứng và sử dụng thông tin này để đưa các frame tiếp theo đến đúng cổng. Switch cũng hỗ trợ phân đoạn mạng bằng VLAN. Các cổng vật lý có thể được gán vào những VLAN khác nhau để tạo các nhóm mạng logic độc lập. Nhờ đó, các thiết bị có thể được tổ chức theo chức năng nghiệp vụ thay vì chỉ dựa trên vị trí vật lý. Trong mô hình mạng cơ quan, switch còn hỗ trợ trunk 802.1Q, Spanning Tree Protocol, quản trị từ xa, kiểm soát cổng, ghi nhật ký và giám sát trạng thái kết nối. Tùy loại thiết bị, switch có thể hoạt động hoàn toàn ở lớp 2 hoặc hỗ trợ thêm chức năng định tuyến lớp 3.

### 2.2.2. Frame Ethernet và địa chỉ MAC

Dữ liệu được switch xử lý dưới dạng frame Ethernet. Trong mỗi frame có địa chỉ MAC nguồn và địa chỉ MAC đích. Địa chỉ MAC nguồn cho biết thiết bị gửi, còn địa chỉ MAC đích xác định thiết bị hoặc nhóm thiết bị cần nhận frame. Địa chỉ MAC thường được biểu diễn bằng 48 bit, chẳng hạn:

00:1A:2B:3C:4D:5E Switch không cần biết địa chỉ IP để thực hiện hoạt động chuyển mạch lớp 2. Quyết định chuyển frame được thực hiện dựa trên địa chỉ MAC đích và VLAN của frame. Cùng một địa chỉ MAC có thể xuất hiện trong những VLAN khác nhau vì mỗi VLAN là một miền chuyển mạch riêng. Do đó, bảng MAC của switch thường liên kết ba thông tin:

VLAN, địa chỉ MAC và cổng.

### 2.2.3. Bảng địa chỉ MAC

MAC address table, còn gọi là bảng CAM, là bảng ánh xạ giữa địa chỉ MAC của thiết bị với cổng switch tương ứng. Switch sử dụng bảng này để xác định nơi cần chuyển frame. Một bản ghi trong bảng MAC thường gồm:

- VLAN chứa địa chỉ MAC.

- Địa chỉ MAC của thiết bị.

- Loại bản ghi tĩnh hoặc động.

- Cổng mà switch đã học được địa chỉ.

Ví dụ:

| VLAN | Địa chỉ MAC | Loại | Cổng |
| --- | --- | --- | --- |
| 10 | 00:1A:2B:3C:4D:5E | Dynamic | Fa0/1 |
| 10 | 00:1A:2B:AA:BB:CC | Dynamic | Fa0/5 |

| VLAN | Địa chỉ MAC | Loại | Cổng |
| --- | --- | --- | --- |
| 20 | 00:1B:3C:4D:5E:6F | Dynamic | Fa0/8 |

Người quản trị có thể kiểm tra bảng MAC trên switch Cisco bằng lệnh:

```ios
show mac address-table
```

Để chỉ xem các địa chỉ được học động, có thể sử dụng:

```ios
show mac address-table dynamic
```

Bảng MAC giúp người quản trị xác định thiết bị đang được kết nối qua cổng nào, kiểm tra quá trình học địa chỉ và khoanh vùng các lỗi liên quan đến VLAN hoặc cổng switch.

### 2.2.4. Quá trình switch học địa chỉ MAC

Khi nhận một frame, switch đọc địa chỉ MAC nguồn và ghi nhận rằng địa chỉ đó có thể được tìm thấy qua cổng vừa nhận frame. Thông tin này được lưu vào MAC address table cùng với VLAN tương ứng. Ví dụ, PC-A được kết nối vào cổng Fa0/1 của switch. Khi PC-A gửi frame đầu tiên, switch đọc MAC nguồn của PC-A và tạo bản ghi:

VLAN 10 – MAC của PC-A – Fa0/1 Nếu switch tiếp tục nhận frame từ cùng địa chỉ MAC trên Fa0/1, thời gian tồn tại của bản ghi được làm mới. Nếu địa chỉ MAC xuất hiện trên một cổng khác, switch có thể cập nhật bản ghi sang cổng mới. Trường hợp địa chỉ thay đổi liên tục giữa các cổng có thể là dấu hiệu của vòng lặp lớp 2 hoặc cấu hình không đúng. Các bản ghi MAC động không được giữ vĩnh viễn. Nếu switch không nhận thêm frame từ địa chỉ đó trong một khoảng thời gian, bản ghi sẽ hết hạn và bị xóa. Khi thiết bị gửi dữ liệu trở lại, switch sẽ học lại địa chỉ.

### 2.2.5. Chuyển frame known unicast

Known unicast là trường hợp switch đã có địa chỉ MAC đích trong bảng MAC. Switch tra cứu bảng, xác định cổng tương ứng và chỉ chuyển frame ra cổng đó. Ví dụ, switch đã biết:

MAC PC-A → Fa0/1 MAC PC-B → Fa0/5 Khi PC-A gửi frame đến PC-B, switch nhận frame tại Fa0/1, đọc MAC đích, tra cứu bảng và chuyển frame ra Fa0/5. Frame không được gửi ra các cổng không liên quan. Cơ chế này giúp giảm lưu lượng không cần thiết và cho phép nhiều cặp thiết bị truyền dữ liệu đồng thời qua switch.

### 2.2.6. Xử lý unknown unicast

Unknown unicast xảy ra khi địa chỉ MAC đích chưa có trong bảng MAC. Switch chưa biết thiết bị đích nằm ở cổng nào nên phải flood frame ra các cổng phù hợp trong cùng VLAN, ngoại trừ cổng đã nhận frame. Nếu thiết bị đích tồn tại và phản hồi, switch sẽ học địa chỉ MAC nguồn từ frame phản hồi. Từ thời điểm đó, các frame tiếp theo có thể được chuyển trực tiếp đến đúng cổng. Unknown unicast chỉ được flood trong VLAN chứa frame. Frame của VLAN 10 không bị flood sang cổng access thuộc VLAN 20. Điều này cho thấy VLAN tạo ranh giới cho hoạt động chuyển mạch và quảng bá.

### 2.2.7. Xử lý frame broadcast

Broadcast là frame có địa chỉ MAC đích:

FF:FF:FF:FF:FF:FF Switch chuyển frame broadcast ra tất cả các cổng đang hoạt động trong cùng VLAN, ngoại trừ cổng nhận. Các giao thức như ARP và DHCP sử dụng broadcast trong một số giai đoạn hoạt động. Switch lớp 2 không tự ngăn broadcast giữa các cổng thuộc cùng VLAN. Vì vậy, số lượng thiết bị quá lớn trong một VLAN có thể làm tăng lưu lượng broadcast và ảnh hưởng đến hiệu năng. Router hoặc chức năng định tuyến lớp 3 không chuyển tiếp broadcast lớp 2 mặc định sang subnet khác. Do đó, mỗi VLAN thường tương ứng với một broadcast domain và một subnet IP riêng.

### 2.2.8. Tổng hợp hành vi chuyển frame

| Loại địa chỉ đích | Hành vi của switch | Phạm vi |
| --- | --- | --- |
| Known unicast | Chuyển đến cổng đã học | Một cổng trong VLAN |
| Unknown unicast | Flood ra các cổng phù hợp | Trong cùng VLAN |
| Broadcast | Flood ra các cổng phù hợp | Trong cùng VLAN |
| Multicast | Flood hoặc chuyển có chọn lọc | Phụ thuộc VLAN và cấu hình |

Đối với multicast, switch có thể flood frame như broadcast nếu không có cơ chế tối ưu. Khi được cấu hình IGMP Snooping, switch có thể chuyển lưu lượng multicast đến các cổng có thiết bị đăng ký nhận.

### 2.2.9. Collision domain

Collision domain là phạm vi mà trong đó các thiết bị có thể cạnh tranh đường truyền và xảy ra va chạm khi cùng gửi dữ liệu. Trong mạng sử dụng hub và hoạt động half-duplex, tất cả các thiết bị kết nối vào hub cùng thuộc một collision domain. Switch chia mạng thành các miền Ethernet riêng theo từng cổng. Mỗi cổng switch là một collision domain độc lập. Nếu một cổng xảy ra vấn đề hoặc có lượng lưu lượng lớn, các cổng khác vẫn có thể tiếp tục truyền dữ liệu. Trong mạng chuyển mạch hiện đại, các cổng thường hoạt động full-duplex. Thiết bị có thể gửi và nhận dữ liệu đồng thời nên cơ chế phát hiện va chạm hầu như không còn được sử dụng. Vì vậy, collision domain vẫn là khái niệm cần hiểu nhưng va chạm Ethernet ít xuất hiện trong mạng LAN hiện đại được cấu hình đúng. Nếu hai đầu liên kết cấu hình duplex không thống nhất, mạng có thể xảy ra hiện tượng chậm, lỗi frame hoặc mất gói. Người quản trị có thể kiểm tra tốc độ và chế độ duplex bằng lệnh:

```ios
show interfaces status
show interfaces <interface>
```

### 2.2.10. Broadcast domain

Broadcast domain là phạm vi các thiết bị có thể nhận được frame broadcast của nhau. Các cổng switch thuộc cùng một VLAN nằm trong cùng một broadcast domain, kể cả khi chúng được bố trí trên nhiều switch và kết nối qua trunk. Switch lớp 2 không chia nhỏ broadcast domain nếu tất cả cổng vẫn thuộc cùng một VLAN. Việc bổ sung nhiều switch chỉ làm tăng số lượng cổng và phạm vi vật lý của mạng, không tự động giảm lưu lượng broadcast. VLAN được sử dụng để chia một hạ tầng switch thành nhiều broadcast domain logic. Ví dụ:

- VLAN 10 là một broadcast domain.

- VLAN 20 là một broadcast domain khác.

- VLAN 99 là broadcast domain dành cho quản trị.

Broadcast từ VLAN 10 không được chuyển trực tiếp sang VLAN 20. Muốn thiết bị ở hai VLAN liên lạc, mạng phải có router hoặc switch lớp 3 thực hiện Inter-VLAN Routing.

### 2.2.11. Phân biệt collision domain và broadcast domain

**Tiêu chí Collision domain Broadcast domain**

Liên quan đến Khả năng xảy ra va chạm Ethernet Phạm vi lan truyền broadcast Phạm vi trên switch Mỗi cổng là một miền riêng Các cổng trong cùng VLAN Thiết bị phân chia Switch hoặc bridge Router, switch lớp 3 hoặc VLAN Full-duplex Hầu như loại bỏ va chạm Không làm giảm broadcast Cách giảm phạm vi Dùng switch và full-duplex Chia VLAN và subnet Cần lưu ý rằng switch giải quyết vấn đề collision domain nhưng không tự động loại bỏ broadcast domain. Để giới hạn broadcast, người quản trị phải phân chia VLAN và tổ chức định tuyến giữa các VLAN theo chính sách.

### 2.2.12. Ví dụ minh họa

Giả sử một switch có các cổng Fa0/1 đến Fa0/4 thuộc VLAN 10 và các cổng Fa0/5 đến Fa0/8 thuộc VLAN 20. Mỗi cổng switch là một collision domain độc lập. Các cổng Fa0/1 đến Fa0/4 tạo thành một broadcast domain thuộc VLAN 10. Các cổng Fa0/5 đến Fa0/8 tạo thành một broadcast domain khác thuộc VLAN 20. Khi PC tại Fa0/1 gửi broadcast, switch chuyển frame đến Fa0/2, Fa0/3 và Fa0/4 nhưng không chuyển đến các cổng thuộc VLAN 20. Khi PC tại Fa0/1 gửi unicast đến một thiết bị đã được học tại Fa0/3, switch chỉ chuyển frame ra Fa0/3. ●

> *Hình 2.1. Ví dụ về VLAN và phân đoạn mạng*

Ví dụ này cho thấy switch sử dụng bảng MAC để chuyển frame giữa các cổng, trong khi VLAN xác định phạm vi mà unknown unicast và broadcast được phép lan truyền. VLAN và

**phân đoạn mạng**

## 2.3. VLAN và phân đoạn mạng logic

VLAN (Virtual Local Area Network) là cơ chế phân chia một hạ tầng chuyển mạch vật lý thành nhiều mạng logic độc lập. Mỗi VLAN tạo thành một broadcast domain riêng, giúp tổ chức thiết bị theo chức năng, mức độ tin cậy hoặc yêu cầu nghiệp vụ thay vì chỉ dựa vào vị trí vật lý. Các thiết bị thuộc cùng VLAN có thể trao đổi frame lớp 2 với nhau, kể cả khi được kết nối vào những switch khác nhau. Ngược lại, thiết bị thuộc các VLAN khác nhau không thể giao tiếp trực tiếp ở lớp 2 mà cần router hoặc switch lớp 3 thực hiện Inter-VLAN Routing.

> *Bảng 2.1: Ví dụ phân chia VLAN theo mục đích sử dụng*

| VLAN | Tên VLAN | Mục đích sử dụng |
| --- | --- | --- |
| VLAN 10 | NGHIEP_VU | Thiết bị của cán bộ nghiệp vụ |
| VLAN 20 | MOT_CUA | Thiết bị tại Bộ phận Một cửa |
| VLAN 99 | MANAGEMENT | Quản trị thiết bị mạng |
| VLAN 999 | NATIVE_UNUSED | Native/Parking VLAN |

Trong thiết kế mạng, mỗi VLAN thường được kết hợp với một subnet IP riêng. Ví dụ, VLAN 10 có thể sử dụng mạng 192.168.10.0/24, trong khi VLAN 20 sử dụng mạng 192.168.20.0/24. Việc tổ chức VLAN và địa chỉ IP nhất quán giúp thuận tiện cho quản trị, kiểm tra kết nối và xử lý sự cố. VLAN mang lại một số lợi ích chính như:

- Phân chia mạng theo nhóm người dùng hoặc chức năng.

- Giới hạn phạm vi lưu lượng broadcast.

- Hỗ trợ quản lý thiết bị và địa chỉ IP có tổ chức.

- Tạo cơ sở để kiểm soát lưu lượng giữa các vùng mạng.

- Thuận tiện khi mở rộng hoặc thay đổi vị trí thiết bị trong hệ thống. Tuy nhiên, việc tạo VLAN không đồng nghĩa với việc đã thiết lập đầy đủ chính sách an toàn mạng. Khi cần kiểm soát lưu lượng giữa các VLAN, lưu lượng phải đi qua chức năng Layer 3 và có thể áp dụng các cơ chế như ACL hoặc Firewall. Đây cũng là điểm được nhấn mạnh trong nội dung Chương 2 của tài liệu.

### 2.3.1. Vai trò của VLAN trong phân đoạn mạng

Trong một mạng không sử dụng VLAN, các cổng switch thường thuộc cùng một broadcast domain. Broadcast từ một thiết bị có thể được chuyển đến nhiều thiết bị khác, làm tăng lưu lượng không cần thiết và khó kiểm soát truy cập. VLAN chia mạng thành các vùng logic nhỏ hơn. Ví dụ, mạng LAN tại xã/phường có thể được tổ chức thành:

| VLAN | Tên VLAN | Nhóm sử dụng |
| --- | --- | --- |
| 10 | TIEP_NHAN | Bộ phận Một cửa |
| 20 | CHUYEN_MON | Cán bộ chuyên môn |
| 30 | QUAN_TRI | Cán bộ lãnh đạo hoặc quản trị |
| 40 | CAMERA_IOT | Camera và thiết bị IoT |
| 50 | WIFI_KHACH | Thiết bị của khách |
| 99 | MANAGEMENT | Quản trị thiết bị mạng |
| 999 | NATIVE_UNUSED | Native/parking VLAN |

Khi thiết bị tại Bộ phận Một cửa gửi broadcast trong VLAN 10, switch chỉ chuyển frame đến những cổng thuộc VLAN 10. Các thiết bị trong VLAN chuyên môn, camera hoặc Wi-Fi khách không nhận được frame này. Phân đoạn bằng VLAN giúp:

- Giảm phạm vi broadcast.

- Tách các nhóm thiết bị theo chức năng.

- Hỗ trợ quản lý địa chỉ IP và subnet.

- Giới hạn phạm vi ảnh hưởng của sự cố.

- Tạo điểm áp dụng ACL hoặc firewall rule.

- Cô lập thiết bị có mức độ tin cậy thấp.

- Thuận tiện mở rộng và xử lý sự cố.

Tuy nhiên, VLAN không tự tạo ra chính sách bảo mật đầy đủ. Nếu thiết bị lớp 3 cho phép toàn bộ lưu lượng giữa các VLAN, các vùng vẫn có thể truy cập lẫn nhau. Vì vậy, VLAN cần kết hợp với subnet, Inter-VLAN Routing, ACL và firewall.

### 2.3.2. Quan hệ giữa VLAN và subnet

Mỗi VLAN thường tương ứng với một subnet IP riêng. Cách tổ chức này giúp việc định tuyến, quản lý địa chỉ và kiểm soát truy cập được rõ ràng. Ví dụ:

| VLAN | Subnet | Gateway |
| --- | --- | --- |
| VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 99 | 192.168.99.0/24 | 192.168.99.1 |

Hai máy có địa chỉ cùng subnet nhưng được kết nối vào hai VLAN khác nhau sẽ không trao đổi frame trực tiếp. Ngược lại, hai máy thuộc cùng VLAN nhưng sử dụng địa chỉ ở hai subnet khác nhau cũng không giao tiếp đúng cách nếu không có định tuyến. Do đó, VLAN Plan và IP Plan phải được thiết kế thống nhất. Mỗi thiết bị cần được gán đúng cổng, VLAN, địa chỉ IP, subnet mask và gateway.

### 2.3.3. Access VLAN

Access VLAN là VLAN được gán cho một cổng access. Cổng access thường kết nối với thiết bị đầu cuối như máy tính, máy in, camera hoặc điện thoại IP. Cổng access chỉ mang lưu lượng của một VLAN dữ liệu. Frame Ethernet nhận từ thiết bị đầu cuối thường không có thẻ 802.1Q. Switch gắn frame với VLAN đã cấu hình trên cổng trước khi xử lý nội bộ. Ví dụ, cấu hình các cổng Fa0/1 đến Fa0/4 cho VLAN 10:

```ios
interface range fa0/1-4
switchport mode access
switchport access vlan 10
```

Cấu hình các cổng Fa0/5 đến Fa0/8 cho VLAN 20:

```ios
interface range fa0/5-8
switchport mode access
switchport access vlan 20
```

Lệnh switchport mode access buộc cổng hoạt động ở chế độ access. Lệnh switchport access vlan xác định VLAN mà frame nhận trên cổng sẽ thuộc về. Sau khi cấu hình, sử dụng:

```ios
show vlan brief
show interfaces switchport
```

Lệnh show vlan brief giúp kiểm tra VLAN tồn tại và những cổng access được gán vào VLAN. Lệnh show interfaces switchport cung cấp thông tin chi tiết về chế độ hoạt động và access VLAN của từng interface.

### 2.3.4. Bảo vệ cổng access

Cổng access nối thiết bị đầu cuối có thể được bật PortFast để chuyển nhanh sang trạng thái forwarding. Điều này giúp máy tính nhận địa chỉ DHCP và kết nối mạng nhanh hơn sau khi cắm cáp. Có thể cấu hình:

```ios
interface range fa0/1-8
spanning-tree portfast
spanning-tree bpduguard enable
```

BPDU Guard đưa cổng vào trạng thái error-disabled nếu nhận BPDU. Cơ chế này giúp ngăn người dùng cắm switch mini hoặc thiết bị chuyển mạch ngoài danh mục vào mạng. PortFast và BPDU Guard chỉ nên được áp dụng trên các cổng edge/access nối thiết bị đầu cuối. Không áp dụng tùy tiện trên liên kết giữa các switch. Các cổng access chưa sử dụng nên được đưa vào parking VLAN và tắt:

```ios
interface range fa0/9-24
switchport mode access
switchport access vlan 999
shutdown
```

Cách cấu hình này giảm nguy cơ một thiết bị không được phép kết nối vào cổng trống và truy cập mạng nghiệp vụ.

### 2.3.5. Đường trunk

Trunk là liên kết có khả năng vận chuyển lưu lượng của nhiều VLAN trên cùng một đường vật lý. Trunk thường được sử dụng giữa:

- Hai switch.

- Switch và router.

- Switch và firewall.

- Switch và access point hỗ trợ nhiều SSID/VLAN.

- Switch và máy chủ ảo hóa.

Nếu hai switch phục vụ cùng VLAN nhưng không có trunk mang VLAN đó, các thiết bị chỉ giao tiếp được trong phạm vi từng switch. Trunk giúp mở rộng VLAN qua nhiều switch mà không cần một đường cáp riêng cho mỗi VLAN. Ví dụ, VLAN 10 và VLAN 20 có thiết bị trên cả S1 và S2. Liên kết trunk giữa S1 và S2 phải mang được VLAN 10 và VLAN 20 để các thiết bị cùng VLAN giao tiếp qua hai switch.

### 2.3.6. Cơ chế gắn thẻ IEEE 802.1Q

IEEE 802.1Q là cơ chế gắn thẻ VLAN vào frame Ethernet khi frame đi qua trunk. Thẻ 802.1Q chứa thông tin VLAN ID, giúp switch nhận biết frame thuộc VLAN nào. Khi frame từ cổng access VLAN 10 đi vào switch và được chuyển qua trunk, switch gắn thẻ VLAN 10. Switch ở đầu bên kia đọc thẻ này và tiếp tục chuyển frame trong VLAN 10. Frame đi qua trunk thường được gắn thẻ, ngoại trừ frame thuộc native VLAN theo hành vi trunk 802.1Q thông thường. Vì vậy, cấu hình native VLAN ở hai đầu trunk phải thống nhất.

### 2.3.7. Cấu hình trunk giữa các Switch

Ví dụ cấu hình cổng GigabitEthernet0/1 thành trunk:

```ios
interface g0/1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,99,999
switchport nonegotiate
```

Trong đó:

- switchport mode trunk đặt cổng ở chế độ trunk.

- switchport trunk native vlan 999 xác định native VLAN.

- switchport trunk allowed vlan 10,20,99,999 giới hạn các VLAN được phép đi qua.

- switchport nonegotiate tắt việc thương lượng trunk bằng DTP nếu nền tảng hỗ trợ.

Cấu hình phải được thực hiện ở cả hai đầu của liên kết. Hai đầu cần thống nhất chế độ trunk, native VLAN và danh sách VLAN cần vận chuyển. Sau khi cấu hình, kiểm tra bằng:

```ios
show interfaces trunk
show interfaces g0/1 switchport
```

Thông tin cần đối chiếu gồm:

- Trạng thái trunk.

- Trunking encapsulation.

- Native VLAN.

- Allowed VLAN.

- VLAN đang active.

- VLAN đang forwarding và không bị STP chặn.

### 2.3.8. Allowed VLAN

Allowed VLAN là danh sách các VLAN được phép đi qua một trunk. Theo nguyên tắc tối thiểu, trunk chỉ nên mang những VLAN thực sự cần thiết. Ví dụ:

```ios
switchport trunk allowed vlan 10,20,99,999
```

Nếu VLAN 20 không có trong danh sách allowed VLAN, frame của VLAN 20 không được chuyển qua trunk, dù VLAN 20 đã được tạo trên cả hai switch. Có thể bổ sung một VLAN vào danh sách hiện tại bằng:

```ios
switchport trunk allowed vlan add 20
```

Có thể loại bỏ một VLAN bằng:

```ios
switchport trunk allowed vlan remove 20
```

Cần thận trọng khi sử dụng lệnh không có từ khóa add hoặc remove, vì cấu hình mới có thể thay thế toàn bộ danh sách hiện tại. Không nên cấu hình allowed vlan all chỉ để xử lý nhanh một lỗi trunk. Cách làm này có thể cho phép các VLAN không cần thiết đi qua liên kết và che giấu nguyên nhân thực sự.

### 2.3.9. Native VLAN

Native VLAN là VLAN được sử dụng cho các frame không gắn thẻ trên trunk 802.1Q theo cấu hình thông thường. Native VLAN phải được cấu hình giống nhau ở hai đầu liên kết. VLAN 1 thường là native VLAN mặc định trên thiết bị Cisco. Trong thiết kế có kiểm soát, nên sử dụng một VLAN khác không dành cho người dùng, chẳng hạn VLAN 999:

```ios
vlan 999
```

name NATIVE_UNUSED

```ios
interface g0/1
switchport mode trunk
switchport trunk native vlan 999
```

Native VLAN không nên được sử dụng đồng thời làm VLAN người dùng hoặc management VLAN. Việc tách VLAN native giúp giảm nguy cơ frame không gắn thẻ đi vào vùng nghiệp vụ. Nếu VLAN 999 đồng thời được sử dụng làm parking VLAN trong bài lab, cần hiểu rằng đây là phương án thiết kế của bài thực hành. Trong hệ thống thực tế, việc sử dụng phải căn cứ vào tiêu chuẩn và phương án của đơn vị.

### 2.3.10. Native VLAN mismatch

Native VLAN mismatch xảy ra khi hai đầu của một trunk sử dụng native VLAN khác nhau. Ví dụ:

S1 G0/1: native VLAN 999 S2 G0/1: native VLAN 1 Frame không gắn thẻ do S1 gửi qua trunk có thể được S2 đưa vào VLAN 1 thay vì VLAN

999. Tình trạng này tạo nguy cơ lưu lượng đi sai VLAN, gây lỗi kết nối và làm giảm tính nhất quán của thiết kế. Thiết bị Cisco có thể ghi cảnh báo native VLAN mismatch thông qua CDP. Cần kiểm tra:

```ios
show interfaces trunk
show cdp neighbors detail
show logging
```

Cách khắc phục là đối chiếu cấu hình hai đầu và đưa native VLAN về cùng một giá trị. Không nên chỉ tắt cảnh báo hoặc thay đổi ngẫu nhiên một phía.

### 2.3.11. Access VLAN mismatch

Access VLAN mismatch xảy ra khi cổng nối thiết bị đầu cuối được gán sai VLAN so với

```ios
VLAN Plan.
```

Ví dụ, máy tính của Bộ phận Một cửa phải thuộc VLAN 10 nhưng cổng switch lại được cấu hình:

```ios
switchport access vlan 20
```

Máy tính có thể nhận sai dải địa chỉ DHCP, không truy cập được gateway hoặc không liên lạc với các thiết bị cùng bộ phận. Kiểm tra bằng:

```ios
show vlan brief
show interfaces <ACCESS_PORT> switchport
show mac address-table interface <ACCESS_PORT>
```

Cần đối chiếu kết quả với bảng đấu nối, VLAN Plan và vị trí thực tế của thiết bị trước khi thay đổi.

### 2.3.12. Allowed VLAN mismatch

Allowed VLAN mismatch xảy ra khi danh sách VLAN được phép trên hai đầu trunk không thống nhất hoặc thiếu VLAN cần sử dụng. Ví dụ:

S1 G0/1: allowed VLAN 10,20,99,999 S2 G0/1: allowed VLAN 10,99,999 Trong trường hợp này, VLAN 10 có thể hoạt động nhưng VLAN 20 không truyền được qua liên kết. Người dùng VLAN 20 chỉ có thể liên lạc với thiết bị cùng VLAN trên cùng một switch. Kiểm tra bằng:

```ios
show interfaces trunk
show vlan brief
```

Cần xác nhận đồng thời:

1. VLAN tồn tại trên hai switch.

2. Cổng thiết bị thuộc đúng access VLAN.

3. Liên kết đang hoạt động ở chế độ trunk.

4. VLAN nằm trong allowed list ở cả hai đầu.

5. STP không chặn toàn bộ đường đi của VLAN.

### 2.3.13. Trunk mode mismatch

Trunk mode mismatch xảy ra khi một đầu được cấu hình trunk nhưng đầu còn lại vẫn là access hoặc không thương lượng được trunk. Ví dụ:

S1 G0/1: switchport mode trunk S2 G0/1: switchport mode access Liên kết vật lý có thể vẫn ở trạng thái up nhưng lưu lượng VLAN không hoạt động đúng. Điều này dễ làm người quản trị kết luận sai rằng đường cáp hoặc thiết bị bị lỗi. Kiểm tra bằng:

```ios
show interfaces trunk
show interfaces <INTERFACE> switchport
```

Cần quan sát cả administrative mode và operational mode. Không chỉ nhìn trạng thái vật lý connected.

### 2.3.14. VLAN chưa tồn tại

Một VLAN được phép trên trunk nhưng chưa được tạo hoặc chưa hoạt động trên switch vẫn không thể được sử dụng đúng cách. Ví dụ, allowed list có VLAN 20 nhưng S2 chưa có VLAN 20 trong VLAN database. Các cổng không thể hoạt động đúng trong VLAN này.

**Kiểm tra:**

```ios
show vlan brief
show interfaces trunk
```

Nếu thiếu, tạo VLAN với cùng VLAN ID và tên thống nhất:

```ios
vlan 20
```

name CHUYEN_MON VLAN ID là thông tin quyết định việc phân loại frame. Tên VLAN chỉ hỗ trợ nhận biết và quản lý nhưng vẫn nên thống nhất trên các switch.

### 2.3.15. VLAN mismatch và STP

Trong mạng có nhiều trunk dự phòng, STP/RSTP xác định cổng forwarding và cổng dự phòng theo từng VLAN hoặc instance. Vì vậy, trạng thái trunk đúng chưa đủ để kết luận VLAN có đường truyền hoạt động. Nếu VLAN được phép trên trunk nhưng STP chặn một cổng, lưu lượng sẽ đi theo đường forwarding khác. Đây là hoạt động bình thường để ngăn loop. Cần kiểm tra:

```ios
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree blockedports
```

Khi xử lý lỗi, phải phân biệt cổng bị STP chặn đúng thiết kế với cổng bị cấu hình sai VLAN hoặc trunk.

### 2.3.16. Trình tự kiểm tra lỗi VLAN và trunk

Khi thiết bị cùng VLAN liên lạc được trên một switch nhưng không liên lạc qua switch khác, nên kiểm tra theo trình tự:

1. Kiểm tra trạng thái vật lý của cổng.

2. Kiểm tra thiết bị có đúng IP và subnet hay không.

3. Kiểm tra access VLAN của cổng thiết bị.

4. Kiểm tra VLAN có tồn tại trên các switch.

5. Kiểm tra operational mode của trunk.

6. So sánh native VLAN ở hai đầu.

7. So sánh allowed VLAN ở hai đầu.

8. Kiểm tra STP của VLAN.

9. Kiểm tra MAC address table.

10. Thực hiện lại phép thử kết nối.

Các lệnh thường sử dụng:

```ios
show interfaces status
show vlan brief
show interfaces switchport
show interfaces trunk
show spanning-tree vlan <VLAN_ID>
show mac address-table
show logging
```

Cần thu thập kết quả trước khi thay đổi cấu hình. Không nên sửa nhiều thông số cùng lúc vì sẽ khó xác định nguyên nhân gốc và khó khôi phục khi thay đổi không đạt kết quả.

### 2.3.17. Ví dụ xử lý tình huống

Giả sử PC-A thuộc VLAN 20 trên S1 và PC-B thuộc VLAN 20 trên S2. Hai máy không ping được nhau nhưng các máy thuộc VLAN 10 vẫn hoạt động bình thường. Kết quả kiểm tra cho thấy:

S1 G0/1: allowed VLAN 10,20,99,999 S2 G0/1: allowed VLAN 10,99,999 Nguyên nhân là VLAN 20 bị thiếu trong allowed list của S2. Không cần đổi tất cả cổng thành trunk hoặc cho phép toàn bộ VLAN. Cấu hình sửa trên S2:

```ios
interface g0/1
switchport trunk allowed vlan add 20
```

Sau khi sửa, cần kiểm tra lại:

```ios
show interfaces trunk
show spanning-tree vlan 20
show mac address-table vlan 20
```

Tiếp theo, thực hiện ping giữa PC-A và PC-B, đồng thời xác nhận các VLAN không cần thiết vẫn không được phép qua trunk.

## 2.4. Giao thức Spanning Tree (Spanning Tree Protocol STP/RSTP)

Spanning Tree Protocol (STP) là giao thức được sử dụng để ngăn vòng lặp lớp 2 trong mạng chuyển mạch Ethernet. STP cho phép mạng duy trì các liên kết vật lý dự phòng nhưng chỉ sử dụng những đường tạo thành một topology logic không có vòng lặp. Khi đường chính gặp sự cố, STP có thể kích hoạt đường dự phòng để khôi phục kết nối. Nhờ đó, mạng vừa hạn chế được nguy cơ loop vừa duy trì khả năng sẵn sàng.

### 2.4.1. Nguy cơ vòng lặp lớp 2

Trong mạng LAN, các switch thường được kết nối bằng nhiều đường để dự phòng. Ví dụ, ba switch S1, S2 và S3 được nối thành hình tam giác. Nếu tất cả liên kết cùng chuyển frame, mạng sẽ hình thành vòng lặp lớp 2. Ethernet frame không có trường TTL như packet IP. Khi frame broadcast hoặc unknown unicast đi vào một vòng lặp, frame có thể tiếp tục được chuyển giữa các switch mà không tự hết hạn. Vòng lặp lớp 2 có thể gây ra:

- Broadcast storm.

- Unknown unicast storm.

- MAC address table không ổn định.

- Nhiều bản sao của cùng một frame.

- CPU switch tăng cao.

- Băng thông trunk bị chiếm dụng.

- Người dùng mất kết nối hoặc mạng hoạt động chập chờn.

### 2.4.2. Broadcast storm

Khi switch nhận frame broadcast, switch flood frame ra các cổng phù hợp trong cùng VLAN, ngoại trừ cổng nhận. Nếu topology có vòng lặp, các switch có thể nhận lại frame đã được chuyển trước đó và tiếp tục flood. Số lượng frame tăng nhanh, tạo thành broadcast storm. Lưu lượng broadcast chiếm phần lớn băng thông và làm thiết bị đầu cuối phải xử lý nhiều frame không cần thiết. Trong trường hợp nghiêm trọng, mạng có thể gần như ngừng hoạt động. Việc khởi động lại switch chỉ có thể tạm thời làm mất triệu chứng; nếu vòng lặp vật lý và cấu hình vẫn tồn tại, sự cố sẽ tái diễn.

### 2.4.3. MAC address table instability

Switch học địa chỉ MAC nguồn từ cổng nhận frame. Khi có vòng lặp, cùng một frame có thể quay lại switch qua nhiều cổng khác nhau. Switch liên tục thay đổi bản ghi MAC giữa các cổng. Ví dụ:

MAC PC-A → G0/1 MAC PC-A → G0/2 MAC PC-A → G0/1 Hiện tượng này được gọi là MAC flapping hoặc MAC address table instability. Frame unicast có thể bị chuyển sai đường, bị flood hoặc xuất hiện nhiều bản sao. Người quản trị có thể quan sát các dấu hiệu thông qua:

```ios
show mac address-table
show logging
show interfaces counters errors
```

MAC flapping không phải lúc nào cũng do loop, nhưng là dấu hiệu quan trọng cần kiểm tra topology và trạng thái STP.

### 2.4.4. Cơ chế hoạt động của STP

STP trao đổi Bridge Protocol Data Unit (BPDU) giữa các switch. BPDU chứa thông tin giúp các switch xác định Root Bridge, tính toán đường tốt nhất đến root và quyết định cổng nào được forwarding hoặc chặn. Quá trình hình thành cây spanning tree gồm các bước chính:

1. Bầu chọn Root Bridge.

2. Xác định Root Port trên mỗi switch không phải root.

3. Xác định Designated Port trên từng segment.

4. Đưa đường dự phòng vào trạng thái không chuyển frame người dùng.

5. Tính toán lại topology khi liên kết hoặc switch thay đổi.

Kết quả là giữa các switch chỉ còn một topology logic không vòng lặp. Liên kết bị chặn vẫn được duy trì về mặt vật lý và có thể được sử dụng khi đường chính gặp sự cố.

### 2.4.5. Bridge ID và bầu chọn Root Bridge

Root Bridge là switch được chọn làm điểm tham chiếu trung tâm của cây spanning tree. Mọi switch khác tính toán đường tốt nhất đến Root Bridge. Root Bridge được chọn dựa trên Bridge ID thấp nhất. Bridge ID gồm priority và thông tin nhận diện liên quan đến địa chỉ MAC. Trong môi trường sử dụng PVST+ hoặc Rapid PVST+, giá trị Bridge ID còn liên quan đến VLAN. Quá trình bầu chọn thực hiện theo thứ tự:

1. Switch có bridge priority thấp hơn được ưu tiên.

2. Nếu priority bằng nhau, switch có địa chỉ MAC thấp hơn được chọn.

Priority mặc định thường giống nhau trên các switch. Nếu người quản trị không cấu hình chủ động, Root Bridge có thể được chọn dựa trên MAC và không đúng với thiết kế mong muốn. Vì vậy, nên chủ động chỉ định switch trung tâm hoặc switch có năng lực phù hợp làm root. Không nên để một switch access ở vị trí xa trở thành Root Bridge chỉ vì có địa chỉ MAC thấp hơn.

### 2.4.6. Cấu hình Root Bridge

Trên Cisco IOS, có thể cấu hình một switch làm root primary:

```ios
spanning-tree vlan 10,20,99 root primary
```

Cấu hình switch dự phòng làm root secondary:

```ios
spanning-tree vlan 10,20,99 root secondary
```

Có thể đặt priority cụ thể:

```ios
spanning-tree vlan 10 priority 24576
```

Priority phải sử dụng giá trị phù hợp với nền tảng, thường theo bước tăng 4096. Giá trị càng thấp thì khả năng trở thành root càng cao. Sau khi cấu hình, kiểm tra bằng:

```ios
show spanning-tree root
show spanning-tree vlan 10
show spanning-tree vlan 20
```

Trong output, switch root thường được nhận biết qua thông báo:

This bridge is the root

### 2.4.7. Root Port

Root Port là cổng tốt nhất trên một switch không phải root để đi đến Root Bridge. Mỗi switch không phải root có một Root Port cho mỗi STP instance hoặc VLAN tương ứng. Root Port được chọn chủ yếu dựa trên tổng path cost thấp nhất đến Root Bridge. Path cost thường liên quan đến tốc độ của các liên kết trên đường đi; đường có tổng cost thấp hơn được ưu tiên. Nếu hai đường có cùng cost, STP sử dụng các tiêu chí phụ để phân xử, chẳng hạn Bridge ID của switch gửi BPDU và Port ID. Nhờ đó, tất cả switch có thể thống nhất một topology. Root Bridge không có Root Port vì nó chính là điểm gốc của cây spanning tree.

### 2.4.8. Designated Port

Designated Port là cổng có đường tốt nhất từ một segment đến Root Bridge. Mỗi segment lớp 2 có một Designated Port. Trên Root Bridge, các cổng tham gia topology thường là Designated Port và ở trạng thái forwarding. Trên các switch khác, một cổng cũng có thể trở thành Designated Port nếu cổng đó cung cấp đường tốt nhất cho segment tương ứng. Designated Port chuyển frame người dùng và gửi BPDU xuống segment. Việc lựa chọn Designated Port giúp mỗi segment có một hướng chính để đi về Root Bridge.

### 2.4.9. Alternate Port và Backup Port

Trong RSTP, Alternate Port là cổng cung cấp một đường dự phòng đến Root Bridge. Cổng này không chuyển frame người dùng trong trạng thái bình thường nhưng có thể được kích hoạt nhanh khi Root Port hiện tại bị lỗi. Trong topology ba switch hình tam giác, một trong các cổng trên liên kết dư thừa thường trở thành Alternate Port. Cổng này giúp loại bỏ vòng lặp logic trong khi vẫn duy trì đường dự phòng vật lý. Backup Port là cổng dự phòng cho Designated Port trên cùng một segment. Vai trò này ít xuất hiện trong mạng switch hiện đại vì thường liên quan đến trường hợp nhiều cổng của cùng switch nối vào một môi trường dùng chung.

### 2.4.10. Tổng hợp các vai trò cổng

| Vai trò | Ý nghĩa | Trạng thái chuyển dữ<br>liệu |
| --- | --- | --- |
| Root Port | Đường tốt nhất từ switch đến Root Bridge | Forwarding |
| Designated<br>Port | Đường tốt nhất từ một segment đến Root Bridge | Forwarding |
| Alternate Port | Đường dự phòng thay thế Root Port | Discarding |
| Backup Port | Đường dự phòng cho Designated Port trên cùng<br>segment | Discarding |

Không nên hiểu cổng alternate là cổng bị lỗi. Cổng này bị chặn có chủ đích để bảo vệ topology khỏi vòng lặp.

### 2.4.11. Trạng thái cổng của STP 802.1D

STP truyền thống theo IEEE 802.1D sử dụng các trạng thái:

- Blocking: không chuyển frame người dùng nhưng vẫn nhận BPDU.

- Listening: tham gia tính toán STP nhưng chưa học MAC.

- Learning: bắt đầu học MAC nhưng chưa chuyển frame người dùng.

- Forwarding: học MAC và chuyển frame bình thường.

- Disabled: cổng không tham gia hoạt động chuyển mạch.

Quá trình chuyển từ blocking đến forwarding phải đi qua listening và learning. Vì vậy, STP truyền thống có thể cần thời gian tương đối dài để hội tụ sau khi topology thay đổi.

### 2.4.12. Giới thiệu Rapid Spanning Tree Protocol

Rapid Spanning Tree Protocol (RSTP) được chuẩn hóa trong IEEE 802.1w nhằm cải thiện tốc độ hội tụ so với STP 802.1D. RSTP sử dụng cơ chế trao đổi và xác nhận nhanh giữa các switch để rút ngắn thời gian kích hoạt đường dự phòng. RSTP duy trì các khái niệm Root Bridge, Root Port và Designated Port, đồng thời bổ sung rõ vai trò Alternate Port và Backup Port. Cách tổ chức này giúp switch xác định trước các đường dự phòng có thể được sử dụng. Trong RSTP, trạng thái cổng được rút gọn thành:

- Discarding: không chuyển frame người dùng và không học MAC.

- Learning: học địa chỉ MAC nhưng chưa chuyển frame người dùng.

- Forwarding: học MAC và chuyển frame người dùng.

Trạng thái discarding kết hợp các trạng thái disabled, blocking và listening của STP truyền thống.

### 2.4.13. So sánh STP và RSTP

| Tiêu chí | STP 802.1D | RSTP 802.1w |
| --- | --- | --- |
| Mục tiêu | Ngăn loop lớp 2 | Ngăn loop và hội tụ nhanh hơn |
| Trạng thái cổng | Blocking, listening, learning, forwarding,<br>disabled | Discarding, learning,<br>forwarding |
| Vai trò cổng | Root, designated, non-designated | Root, designated, alternate,<br>backup |
| Hội tụ | Tương đối chậm | Nhanh hơn |
| Cơ chế dự<br>phòng | Phụ thuộc timer nhiều hơn | Chủ động xác định alternate<br>port |
| Ứng dụng | Hệ thống cũ | Phổ biến trong mạng hiện đại |

RSTP tương thích với STP truyền thống nhưng khi kết nối với thiết bị chỉ hỗ trợ 802.1D, một số lợi ích hội tụ nhanh có thể bị hạn chế trên segment tương ứng.

### 2.4.14. Rapid PVST+

Rapid PVST+ là triển khai của Cisco dựa trên RSTP và duy trì một spanning tree instance riêng cho mỗi VLAN. Vì mỗi VLAN có cây riêng, người quản trị có thể chọn Root Bridge khác nhau cho các nhóm VLAN. Ví dụ, S1 có thể làm root cho VLAN 10 và S2 làm root cho VLAN 20 để phân phối lưu lượng:

! Trên S1

```ios
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary
```

! Trên S2

```ios
spanning-tree vlan 20 root primary
spanning-tree vlan 10 root secondary
```

Trong bài thực hành cơ bản, có thể chọn S1 làm root primary và S2 làm root secondary cho tất cả VLAN cần sử dụng để topology dễ quan sát. Bật Rapid PVST+:

```ios
spanning-tree mode rapid-pvst
```

Cần kiểm tra khả năng hỗ trợ của thiết bị hoặc phiên bản Packet Tracer trước khi áp dụng.

### 2.4.15. PortFast

PortFast được sử dụng trên cổng edge nối thiết bị đầu cuối. Khi cổng hoạt động, PortFast cho phép cổng chuyển nhanh sang forwarding thay vì chờ toàn bộ quá trình hội tụ STP. Ví dụ:

```ios
interface fa0/1
switchport mode access
spanning-tree portfast
```

PortFast phù hợp cho cổng nối máy tính, máy in hoặc máy chủ đơn lẻ. Không bật PortFast tùy tiện trên đường kết nối giữa các switch vì có thể làm tăng nguy cơ tạo vòng lặp. PortFast không tắt STP. Cổng vẫn có thể xử lý BPDU và cần kết hợp BPDU Guard để bảo vệ trước việc cắm switch không được kiểm soát.

### 2.4.16. BPDU Guard

BPDU Guard bảo vệ cổng edge bằng cách đưa cổng vào trạng thái error-disabled khi nhận BPDU. Trong điều kiện bình thường, cổng nối thiết bị đầu cuối không nên nhận BPDU. Cấu hình:

```ios
interface fa0/1
spanning-tree portfast
spanning-tree bpduguard enable
```

Nếu người dùng cắm switch mini vào cổng này, switch mini có thể gửi BPDU. BPDU Guard sẽ vô hiệu hóa cổng để ngăn thiết bị mới tham gia topology và tạo vòng lặp. Kiểm tra bằng:

```ios
show interfaces status err-disabled
show logging
show spanning-tree interface fa0/1 detail
```

Chỉ khôi phục cổng sau khi xác định và tháo thiết bị gây vi phạm. Có thể thực hiện:

```ios
interface fa0/1
shutdown
no shutdown
```

### 2.4.17. Root Guard và Loop Guard

Root Guard được sử dụng tại những vị trí không cho phép switch phía dưới trở thành Root Bridge. Nếu cổng nhận BPDU tốt hơn mong đợi, Root Guard đưa cổng vào trạng thái không chuyển tiếp để bảo vệ vị trí root đã thiết kế. Loop Guard giúp phát hiện trường hợp cổng đang nhận BPDU nhưng đột ngột không còn nhận được BPDU do lỗi một chiều hoặc sự cố. Cơ chế này hạn chế khả năng cổng chuyển sang forwarding sai và tạo vòng lặp. Root Guard và Loop Guard cần được bố trí theo topology. Không nên bật đồng loạt trên mọi cổng mà không hiểu vai trò của liên kết.

### 2.4.18. Kiểm tra trạng thái STP

Các lệnh thường sử dụng:

```ios
show spanning-tree
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree root
show spanning-tree blockedports
show spanning-tree summary
```

Khi đọc output, cần xác định:

- Root ID và Bridge ID.

- Switch hiện tại có phải root hay không.

- Root Port.

- Designated Port.

- Alternate hoặc blocked port.

- Path cost.

- Port state.

- Loại STP đang sử dụng.

Không nên chỉ kiểm tra cổng có trạng thái up/down. Một cổng vật lý có thể connected nhưng bị STP đặt ở trạng thái discarding để ngăn loop.

### 2.4.19. Ví dụ topology ba switch

Giả sử S1, S2 và S3 kết nối thành hình tam giác. S1 được cấu hình làm Root Bridge, S2 làm root secondary. Topology dự kiến:

- Các cổng trunk của S1 là Designated Port và forwarding.

- S2 chọn đường trực tiếp đến S1 làm Root Port.

- S3 chọn đường trực tiếp đến S1 làm Root Port.

- Trên liên kết S2–S3, một đầu là Designated Port và đầu còn lại là Alternate Port.

- Alternate Port ở trạng thái discarding để loại bỏ vòng lặp.

Khi liên kết S1–S3 bị ngắt, STP tính toán lại topology. Alternate Port trên liên kết S2–S3 có thể chuyển sang forwarding, giúp S3 đi đến S1 thông qua S2. Người học có thể kiểm tra trước và sau khi ngắt liên kết:

```ios
show spanning-tree vlan 10
show spanning-tree blockedports
```

Sau đó ghi nhận port role, trạng thái và số gói ping bị mất trong quá trình hội tụ.

### 2.4.20. Lỗi thường gặp

Không chủ động chọn Root Bridge: Switch access có thể trở thành root do MAC thấp hơn, làm đường đi không tối ưu. Cần cấu hình root primary và secondary theo thiết kế. Bật PortFast trên trunk: Liên kết giữa các switch có thể chuyển sang forwarding quá sớm và làm tăng nguy cơ loop. Cần kiểm tra loại thiết bị ở đầu bên kia trước khi bật. Không sử dụng BPDU Guard: Người dùng có thể cắm switch không được kiểm soát vào cổng access, làm thay đổi topology STP. Tắt STP để cổng hoạt động: Đây là cách xử lý nguy hiểm. Cổng bị STP chặn có thể là hoạt động đúng nhằm loại bỏ đường lặp. Chỉ kiểm tra một VLAN: Trong Rapid PVST+, mỗi VLAN có thể có topology riêng. Cổng forwarding ở VLAN 10 chưa chắc forwarding ở VLAN 20. Nhầm cổng discarding với cổng lỗi: Alternate Port ở trạng thái discarding là đường dự phòng hợp lệ, không phải lỗi cấu hình. Trong quá trình cấu hình VLAN, Trunk và STP, một số lỗi có thể làm thiết bị mất kết nối hoặc VLAN không hoạt động đúng. Khi xử lý sự cố, cần kiểm tra lần lượt trạng thái cổng, VLAN, Trunk, bảng địa chỉ MAC và STP trước khi thay đổi cấu hình.

> *Bảng 2.2: Triệu chứng và lệnh kiểm tra switching*

| Triệu chứng | Khả năng | Lệnh ưu tiên |
| --- | --- | --- |
| Máy cùng VLAN không<br>ping | Sai access VLAN, port down,<br>IP/subnet sai | show vlan brief; show<br>interfaces status |
| Một VLAN không qua<br>trunk | Không có trong allowed list<br>hoặc VLAN chưa tồn tại | show interfaces trunk;<br>show vlan brief |
| Log native VLAN<br>mismatch | Hai đầu trunk khác native<br>VLAN | show interfaces trunk;<br>show cdp neighbors detail |
| Mạng chập<br>chờn/broadcast cao | Loop hoặc STP thay đổi liên<br>tục | show spanning-tree; show<br>logging |
| Không quản trị được<br>switch | SVI down, gateway/ACL sai | show ip interface brief;<br>show interfaces vlan 99 |

●

> *Hình 2.2. Mô hình Packet Tracer minh họa Access Port, Trunk, VLAN và STP*

---

[← Chương 01](Chuong-01.md) | [← Mục lục Giáo trình](README.md) | [← Trang chủ Repo](../README.md) | [Chương 03 →](Chuong-03.md)
