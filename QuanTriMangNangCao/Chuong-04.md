# Chương 04: Network Troubleshooting

> *Nguồn: Giáo trình **Quản trị mạng nâng cao – DTTYC** (Trang sách 106–118).*

---

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

1. Xác định và phân tích các chỉ số giám sát gồm trạng thái thiết bị/cổng, CPU/RAM, băng thông, tỷ lệ mất gói, độ trễ và trạng thái đường truyền.

2. Giải thích nguyên lý hoạt động của SNMP, Logs/Syslog và vai trò của nhật ký trong giám sát, phân tích và xử lý sự cố.

3. Thực hiện sao lưu cấu hình, ghi nhật ký thay đổi, quản lý phiên bản và khôi phục cấu hình khi cần thiết.

4. Phân biệt sự cố máy trạm, mạng LAN, Wi-Fi, Internet, đường truyền chuyên dùng và hệ thống ứng dụng tập trung.

5. Kiểm tra và xử lý các lỗi thường gặp như sai IP/subnet/gateway, DHCP không cấp IP, sai VLAN, lỗi trunk, lỗi DNS và kết nối liên VLAN.

6. Khoanh vùng sự cố, xác định đúng phạm vi, nguyên nhân có thể và đầu mối phối hợp hoặc chuyển cấp khi sự cố vượt khả năng xử lý.

7. Lập biên bản xử lý sự cố, nhật ký diễn biến và nhật ký thay đổi có đầy đủ mốc thời gian, bằng chứng, biện pháp xử lý, phương án hoàn nguyên và kết quả xác minh.

## 4.1. Quy trình Troubleshooting

Xử lý sự cố mạng (Network Troubleshooting) cần được thực hiện theo một quy trình có hệ thống thay vì thay đổi cấu hình theo phỏng đoán. Mục tiêu của quy trình là xác định đúng phạm vi và nguyên nhân sự cố, thực hiện biện pháp khắc phục phù hợp, sau đó kiểm tra lại toàn bộ luồng kết nối để bảo đảm dịch vụ đã được phục hồi hoàn toàn. Quy trình cơ bản gồm bốn giai đoạn: Xác định sự cố → Cô lập vùng lỗi → Khắc phục → Xác minh.

### 4.1.1. Xác định sự cố (Identify)

Bước đầu tiên là thu thập thông tin để xác định sự cố gì đang xảy ra và phạm vi ảnh hưởng đến đâu. Người quản trị cần tránh sửa cấu hình ngay khi mới nhận được phản ánh mà phải ghi nhận trạng thái hiện tại của hệ thống. Các câu hỏi cần làm rõ gồm:

- Ai hoặc thiết bị nào đang bị ảnh hưởng?

- Dịch vụ nào không hoạt động?

- Sự cố xảy ra tại một máy, một VLAN hay toàn bộ mạng?

- Sự cố bắt đầu từ thời điểm nào?

- Trước thời điểm xảy ra lỗi có thay đổi cấu hình, thiết bị hoặc đường truyền nào không? Sau đó kiểm tra các thông tin cơ bản như địa chỉ IP, subnet mask, default gateway, DNS, trạng thái interface, VLAN và bảng định tuyến. Các thông tin này tạo thành baseline và bằng chứng ban đầu phục vụ quá trình chẩn đoán. Ví dụ: người dùng báo không truy cập được intranet.lab. Trước tiên cần xác định máy có nhận đúng IP hay không, có ping được gateway không và những máy khác trong cùng mạng có gặp lỗi tương tự hay không.

### 4.1.2. Cô lập vùng lỗi (Isolate)

Sau khi xác định triệu chứng, người quản trị cần thu hẹp phạm vi để tìm vị trí có khả năng gây ra sự cố. Có thể dựa trên mô hình OSI và kiểm tra lần lượt các điểm trên đường đi của gói tin. Một số chiến lược thường sử dụng gồm:

- Bottom-Up: kiểm tra từ cáp, interface, VLAN rồi đến IP và routing. Phù hợp khi mất kết nối hoàn toàn.

- Top-Down: kiểm tra từ ứng dụng, DNS hoặc TCP/UDP xuống các tầng thấp hơn. Phù hợp khi kết nối IP vẫn hoạt động nhưng dịch vụ không truy cập được.

- Divide-and-Conquer: kiểm tra một điểm trung gian, chẳng hạn default gateway, để xác định lỗi nằm phía máy trạm hay phía mạng/server.

- Follow-the-Path: kiểm tra từng chặng trên đường truyền từ nguồn đến đích và cả đường phản hồi từ đích trở về nguồn. Có thể cô lập lỗi theo thứ tự:

**Máy trạm → Access Switch → Default Gateway → Router → Server → Dịch vụ**

Ví dụ:

```text
PC → ping Gateway → ping Router → ping Server → kiểm tra DNS →
kiểm tra TCP/HTTPS
```

Nếu máy trạm không ping được gateway, cần tập trung kiểm tra khu vực LAN như IP, VLAN, switchport hoặc trunk thay vì kiểm tra ngay server.

### 4.1.3. Khắc phục sự cố (Resolve)

Sau khi có đủ bằng chứng xác định nguyên nhân, người quản trị thực hiện thay đổi cần thiết để loại bỏ lỗi. Nguyên tắc quan trọng là:

**Chỉ thay đổi thành phần đã được xác định có khả năng gây lỗi và thực hiện thay đổi ở**

mức tối thiểu cần thiết. Ví dụ:

- Sai địa chỉ IP → cấu hình lại IP/subnet/gateway.

- Cổng switch sai VLAN → gán lại đúng Access VLAN.

- Trunk thiếu VLAN → bổ sung VLAN vào danh sách Allowed VLAN.

- Thiếu route → bổ sung tuyến đường cần thiết.

- ACL chặn nhầm dịch vụ → điều chỉnh Access Control Entry tương ứng.

- DHCP relay thiếu → bổ sung ip helper-address. Trước khi thay đổi cấu hình cần xác định phương án rollback để có thể nhanh chóng hoàn nguyên trạng thái trước đó nếu việc sửa lỗi không đạt kết quả mong muốn. Tài liệu cũng nhấn mạnh rằng thay đổi cấu hình thiếu baseline và không có rollback có thể làm mất dấu vết của nguyên nhân ban đầu hoặc phát sinh thêm sự cố.

### 4.1.4. Xác minh sau khắc phục (Verify)

Troubleshooting chưa kết thúc ngay khi một phép thử đơn lẻ thành công. Sau khi sửa lỗi cần kiểm tra lại toàn bộ kết nối end-to-end để xác nhận dịch vụ đã thực sự trở về trạng thái bình thường. Có thể thực hiện theo chuỗi:

Kiểm tra IP → Ping Gateway → Ping Router → Ping Server → Kiểm tra DNS → Kiểm tra ứng dụng/dịch vụ Ví dụ:

1. ipconfig /all → kiểm tra IP, gateway và DNS.

2. ping 10.20.20.1 → kiểm tra default gateway.

3. ping 10.0.0.2 → kiểm tra router trung gian.

4. ping 172.16.50.10 → kiểm tra server.

5. nslookup intranet.lab → kiểm tra phân giải DNS.

6. Truy cập https://intranet.lab → xác nhận dịch vụ ứng dụng hoạt động. Tài liệu sử dụng Re-test Matrix để kiểm tra lại từng thành phần từ máy trạm đến dịch vụ và chỉ xem sự cố đã được xử lý hoàn tất khi toàn bộ các phép kiểm thử cần thiết đều đạt yêu cầu. Như vậy, quy trình troubleshooting có thể ghi nhớ theo luồng:

**Phát hiện triệu chứng → Xác định phạm vi → Cô lập vùng lỗi → Tìm nguyên nhân →**

Khắc phục tối thiểu → Kiểm tra end-to-end → Ghi nhận kết quả. Cách tiếp cận này giúp hạn chế việc sửa lỗi theo kiểu thử-và-sai, giảm nguy cơ tạo thêm sự cố và giúp quá trình xử lý có bằng chứng kỹ thuật rõ ràng.

## 4.2. Phân tích và xử lý sự cố mạng theo mô hình OSI

### 4.2.1. Vai trò của mô hình OSI trong troubleshooting

Mô hình OSI (Open Systems Interconnection) không chỉ được sử dụng để mô tả cách dữ liệu được truyền qua mạng mà còn là một phương pháp tư duy hiệu quả trong quá trình xử lý sự cố. Bằng cách phân chia hoạt động truyền thông thành các tầng chức năng, người quản trị có thể liên hệ triệu chứng quan sát được với nhóm nguyên nhân tương ứng, từ đó lựa chọn công cụ và câu lệnh kiểm tra phù hợp. Trong thực tế, một sự cố mà người dùng mô tả đơn giản là “không vào được hệ thống” có thể xuất phát từ rất nhiều nguyên nhân khác nhau. Dây mạng có thể bị lỗi, cổng switch có thể bị gán sai VLAN, máy trạm có thể sử dụng sai Default Gateway, router có thể thiếu route, ACL có thể chặn TCP port hoặc chính dịch vụ phía máy chủ có thể không hoạt động. Nếu không có phương pháp phân loại, người quản trị dễ thực hiện nhiều thay đổi cấu hình không cần thiết và làm tăng thời gian xử lý sự cố. Mô hình OSI giúp phân chia các nguyên nhân đó thành từng nhóm. Theo thứ tự từ thấp đến

**cao, bảy tầng gồm: Physical, Data Link, Network, Transport, Session, Presentation và**

Application. Trong hoạt động quản trị mạng LAN và thiết bị Cisco, các tầng được kiểm tra thường xuyên nhất là Layer 1, Layer 2, Layer 3 và Layer 4; Layer 7 được xem xét khi kết nối mạng cơ bản đã hoạt động nhưng dịch vụ vẫn không sử dụng được. Tài liệu Chương 4 cũng tập trung chủ yếu vào các tầng L1, L2, L3, L4 và L7 trong bảng phân loại triệu chứng và công cụ chẩn đoán. Không phải mọi tình huống đều yêu cầu kiểm tra tuần tự từ Layer 1 đến Layer 7. Nếu mất kết nối hoàn toàn, phương pháp Bottom-Up thường phù hợp, tức là bắt đầu từ cáp, cổng mạng và VLAN rồi đi dần lên IP và ứng dụng. Nếu người dùng vẫn ping được máy chủ nhưng một dịch vụ cụ thể không hoạt động, có thể áp dụng Top-Down, bắt đầu từ ứng dụng, DNS hoặc TCP/UDP port. Trong một mạng lớn, phương pháp Divide-and-Conquer có thể được sử dụng bằng cách chọn một điểm trung gian, chẳng hạn Default Gateway, để nhanh chóng xác định vùng lỗi nằm phía máy trạm hay phía hạ tầng mạng bên ngoài.

### 4.2.2. Layer 1 – Physical: Kiểm tra kết nối vật lý

Layer 1 là tầng thấp nhất của mô hình OSI và chịu trách nhiệm truyền tín hiệu qua môi trường vật lý. Trong mạng LAN, các thành phần thuộc tầng này bao gồm dây cáp Ethernet, đầu nối, cáp quang, module SFP, card mạng, cổng switch, cổng router, tốc độ truyền và chế độ song công. Sự cố Layer 1 thường biểu hiện dưới dạng mất Link, cổng không hoạt động, tín hiệu không ổn định hoặc xuất hiện nhiều lỗi trong quá trình truyền dữ liệu. Một số nguyên nhân điển hình gồm dây cáp bị đứt hoặc lỏng, connector lỗi, card mạng hỏng, interface bị shutdown, suy hao tín hiệu quang hoặc bất đồng Speed/Duplex. Tài liệu cũng đề cập các dấu hiệu như Giants, Runts, CRC Error và Collision là những chỉ báo cần quan sát khi chẩn đoán tầng vật lý. Trên thiết bị Cisco, một trong những lệnh đầu tiên nên sử dụng là:

```ios
show interfaces status
```

Lệnh này cho phép người quản trị kiểm tra trạng thái của từng cổng, VLAN, tốc độ và chế độ duplex. Nếu cổng kết nối tới máy trạm hiển thị trạng thái notconnect, cần ưu tiên kiểm tra dây cáp, card mạng hoặc thiết bị đầu cuối trước khi chuyển sang các tầng cao hơn. Khi interface vẫn ở trạng thái Up nhưng mạng hoạt động không ổn định hoặc hiệu năng thấp, có thể sử dụng:

```ios
show interfaces counters errors
```

Lệnh này giúp kiểm tra các bộ đếm lỗi như CRC, Giants, Runts hoặc Collisions. Tài liệu Chương 4 xếp hai nhóm lệnh trên vào bộ công cụ kiểm tra quan trọng đối với trạng thái vật lý và lỗi phần cứng của interface Cisco. Ví dụ, một máy tính tại bộ phận nghiệp vụ báo mất mạng hoàn toàn. Người quản trị kiểm tra Switch Cisco và thấy cổng GigabitEthernet1/0/5 hiển thị notconnect. Trong tình huống này, việc kiểm tra show ip route hoặc ACL chưa cần thiết. Trước hết phải xác nhận kết nối vật lý bằng cách kiểm tra dây mạng, thử một cổng khác hoặc kiểm tra card mạng của máy trạm. Ngược lại, nếu interface vẫn Up nhưng bộ đếm CRC tăng nhanh, có thể nghi ngờ đường cáp hoặc chất lượng tín hiệu. Điều này cho thấy một interface ở trạng thái Up chưa đồng nghĩa với việc Layer 1 hoạt động hoàn toàn bình thường. Vì vậy, mục tiêu của troubleshooting tại Layer 1 là trả lời câu hỏi: đường truyền vật lý

**giữa các thiết bị có tồn tại và hoạt động ổn định hay không?**

### 4.2.3. Layer 2 – Data Link: Kiểm tra VLAN, Trunk và MAC

Sau khi xác nhận kết nối vật lý bình thường, người quản trị chuyển sang Layer 2. Tầng liên kết dữ liệu chịu trách nhiệm truyền frame trong cùng một mạng LAN. Các thành phần quan trọng tại tầng này bao gồm địa chỉ MAC, switchport, VLAN, trunk IEEE 802.1Q, bảng MAC và Spanning Tree. Trong hệ thống sử dụng Cisco Switch, sai VLAN là một trong những lỗi Layer 2 phổ biến nhất. Một máy trạm có thể được cấu hình đúng địa chỉ IP nhưng nếu switchport của máy được gán vào sai VLAN thì frame sẽ được đưa vào sai broadcast domain. Khi đó máy không thể giao tiếp với Default Gateway tương ứng mặc dù cáp mạng và card mạng hoàn toàn bình thường. Lệnh cơ bản để kiểm tra là:

```ios
show vlan brief
```

Lệnh này hiển thị các VLAN đang tồn tại trên switch và các access port thuộc từng VLAN.

```text
Tài liệu sử dụng một tình huống thực hành điển hình: PC-ADMIN có địa chỉ
```

10.20.20.60/24 và cần thuộc VLAN 20, nhưng cổng FastEthernet0/3 trên Access Switch lại được gán vào VLAN 10. Máy có cấu hình IP đúng nhưng không thể ping được Default Gateway 10.20.20.1. Khi chuyển cổng trở lại VLAN 20, kết nối được khôi phục. Một nhóm lỗi khác thường gặp là sự cố trên đường trunk giữa các switch. Trunk có nhiệm vụ vận chuyển lưu lượng của nhiều VLAN qua cùng một liên kết vật lý. Nếu một VLAN không nằm trong danh sách Allowed VLAN, lưu lượng của VLAN đó sẽ không thể đi qua trunk. Có thể kiểm tra bằng:

```ios
show interfaces trunk
```

Lệnh này cho phép xác định trạng thái trunk, Native VLAN và các VLAN được phép truyền qua. Trong Scenario Lab của tài liệu, kết quả kiểm tra cổng Gi0/1 cho thấy danh sách Allowed VLAN chỉ có VLAN 10 và VLAN 30, trong khi VLAN 20 cũng cần được truyền qua. Vì vậy, người dùng thuộc VLAN 20 không thể truy cập dịch vụ phía sau đường trunk. Lỗi được khắc phục bằng lệnh:

```ios
switchport trunk allowed vlan add 20
```

Ngoài VLAN và trunk, người quản trị có thể sử dụng:

```ios
show mac address-table dynamic
```

để xác định switch có học được địa chỉ MAC của thiết bị và học trên đúng cổng hay không. Nếu nghi ngờ vòng lặp Layer 2 hoặc Broadcast Storm, có thể kiểm tra Spanning Tree bằng:

```ios
show spanning-tree
```

Tài liệu cũng xác định Native VLAN mismatch, Err-Disabled, STP Loop và MAC flooding là những nhóm sự cố cần được xem xét tại Layer 2. Như vậy, khi troubleshooting Layer 2, người quản trị cần trả lời câu hỏi: frame của thiết bị

**có được đưa vào đúng VLAN và chuyển tiếp qua đúng switchport, trunk và đường**

**Layer 2 hay không?**

### 4.2.4. Layer 3 – Network: Kiểm tra địa chỉ IP và định tuyến

Layer 3 chịu trách nhiệm định địa chỉ logic và chuyển gói tin giữa các mạng khác nhau. Các thành phần trọng tâm gồm địa chỉ IP, Subnet Mask, Default Gateway, interface Layer 3 và bảng định tuyến. Các lỗi thường gặp gồm sai địa chỉ IP, sai Subnet Mask, sai Default Gateway, xung đột IP, thiếu route hoặc định tuyến không đúng. Tài liệu cũng đề cập các trường hợp nâng cao như cạn DHCP Pool, OSPF MTU mismatch và Asymmetric Routing. Trên Cisco Router hoặc Layer 3 Switch, có thể bắt đầu bằng:

```ios
show ip interface brief
```

Lệnh này giúp kiểm tra địa chỉ IP và trạng thái của các interface. Hai cột Status và Protocol đặc biệt quan trọng. Nếu một interface hiển thị administratively down, có nghĩa interface đang bị vô hiệu hóa bằng cấu hình. Nếu interface cần thiết không hoạt động, lưu lượng sẽ không thể đi qua bất kể bảng routing được cấu hình chính xác đến đâu. Sau khi kiểm tra interface, sử dụng:

```ios
show ip route
```

để kiểm tra bảng định tuyến. Giả sử mạng người dùng là 10.20.20.0/24 và Server nằm trong mạng 172.16.50.0/24. Router ở giữa phải có tuyến phù hợp đến mạng Server. Đồng thời, phía Server hoặc router kết nối với Server phải có đường quay trở lại mạng

```text
10.20.20.0/24.
```

Đây là nguyên tắc rất quan trọng trong troubleshooting: không chỉ kiểm tra Forward Path mà phải kiểm tra cả Return Path. Tài liệu chỉ ra rằng thiếu Return Route hoặc Asymmetric Routing có thể khiến gói tin đi được một chiều nhưng phiên giao tiếp vẫn thất bại. Một phương pháp thực tế là ping theo từng chặng. Ví dụ:

```ios
ping 10.20.20.1
```

để kiểm tra Default Gateway; sau đó kiểm tra router kế tiếp; và cuối cùng:

```ios
ping 172.16.50.10
```

để kiểm tra Server. Nếu máy trạm không ping được Gateway, nên quay lại kiểm tra IP, VLAN hoặc switchport. Nếu ping được Gateway nhưng không đến được Server, vùng lỗi có thể nằm ở routing hoặc interface Layer 3 phía sau. Nếu hệ thống sử dụng OSPF, người quản trị có thể dùng:

```ios
show ip ospf neighbor
```

để kiểm tra quan hệ láng giềng giữa các router. Tài liệu đưa ra tình huống hai router có MTU khác nhau khiến quá trình hình thành adjacency OSPF bị kẹt tại trạng thái ExStart hoặc Exchange.

**Mục tiêu của Layer 3 là xác định: gói IP có một đường đi hợp lệ từ mạng nguồn đến**

**mạng đích và có đường hợp lệ để quay trở lại hay không?**

### 4.2.5. Layer 4 – Transport: Kiểm tra TCP/UDP và ACL

Layer 4 chịu trách nhiệm truyền dữ liệu đầu cuối giữa các tiến trình thông qua TCP hoặc UDP. Trong troubleshooting, Layer 4 đặc biệt quan trọng khi máy trạm có thể giao tiếp với Server bằng IP nhưng không sử dụng được một dịch vụ cụ thể. Ví dụ, người dùng có thể ping Server 172.16.50.10 thành công nhưng không mở được trang HTTPS. Ping thành công chỉ cho thấy kết nối IP cơ bản có thể đang hoạt động; nó không chứng minh rằng TCP port 443 được phép đi qua mạng hoặc Web Server đang Listening trên port 443. Trong môi trường Cisco, vấn đề Layer 4 thường liên quan đến Access Control List. Có thể sử dụng:

```ios
show access-lists
```

để xem các Access Control Entry và bộ đếm số lượng gói tin khớp với từng rule. Ví dụ, nếu Router có một ACE:

```ios
deny tcp 10.20.20.0 0.0.0.255 host 172.16.50.10 eq 443
```

thì máy thuộc VLAN 20 vẫn có thể ping Server bằng ICMP nhưng kết nối HTTPS sẽ bị từ chối. Đây là trường hợp Layer 3 hoạt động bình thường nhưng lưu lượng dịch vụ bị kiểm soát tại Layer 4. Tài liệu khuyến nghị quan sát Hit Count của ACL trong khi thực hiện kết nối thử từ Client. Nếu bộ đếm tại một dòng deny tăng lên đúng thời điểm người dùng thử kết nối, đó là bằng chứng cho thấy ACE tương ứng đang chặn lưu lượng. Ngoài ACL, tài liệu cũng đề cập một số hiện tượng nâng cao như dịch vụ chưa Listening, bảng trạng thái phiên bị cạn, TCP Window Full và SYN Flood. Vì vậy, câu hỏi quan trọng tại Layer 4 là: TCP hoặc UDP port mà ứng dụng cần sử dụng

**có thể thiết lập kết nối thành công hay không?**

### 4.2.6. Layer 5 – Session và Layer 6 – Presentation

**Lưu ý:** tài liệu Chương 4 hiện không tách Layer 5 và Layer 6 thành hai nhóm troubleshooting độc lập. Phần dưới đây được bổ sung ở mức khái quát nhằm hoàn thiện mô hình OSI. Layer 5 – Session chịu trách nhiệm thiết lập, duy trì và kết thúc phiên giao tiếp giữa các ứng dụng. Một sự cố thuộc nhóm này có thể biểu hiện khi người dùng kết nối được tới hệ thống nhưng phiên làm việc thường xuyên bị ngắt, bị timeout hoặc phải đăng nhập lại nhiều lần. Trong các hệ thống hiện đại, các chức năng này thường được xử lý bởi ứng dụng, firewall, reverse proxy hoặc load balancer hơn là Cisco Access Switch hay Router thông thường. Layer 6 – Presentation liên quan đến việc biểu diễn, mã hóa và giải mã dữ liệu. Trong thực tế, các lỗi certificate, TLS hoặc không tương thích cơ chế mã hóa có thể được xem xét tại nhóm chức năng này. Ví dụ, máy trạm ping được Server và TCP port 443 mở nhưng trình duyệt báo certificate hết hạn. Khi đó, các tầng mạng phía dưới có thể hoàn toàn bình thường và lỗi cần được xử lý tại phía dịch vụ bảo mật hoặc ứng dụng. Đối với phạm vi quản trị Cisco Switch và Router cơ bản, không cần cố gắng ánh xạ Layer 5 và Layer 6 với một câu lệnh Cisco cụ thể. Điều quan trọng là người quản trị nhận biết khi nào sự cố đã vượt ra ngoài phạm vi switching, routing và ACL để chuyển sang kiểm tra hệ thống hoặc ứng dụng.

### 4.2.7. Layer 7 – Application: Kiểm tra DNS và dịch vụ

Layer 7 là tầng gần người sử dụng nhất, liên quan trực tiếp đến các dịch vụ như DNS, HTTP/HTTPS và các ứng dụng nghiệp vụ. Các triệu chứng Layer 7 được tài liệu đề cập gồm DNS trả về NXDOMAIN, lỗi HTTP 502/504, lỗi SSL/TLS và sai cấu hình ứng dụng. Các công cụ được sử dụng có thể gồm nslookup, dig, curl và log của ứng dụng hoặc Web Server. Cisco Router hoặc Switch thường không xử lý trực tiếp logic ứng dụng. Tuy nhiên, việc kiểm tra các tầng bên dưới bằng thiết bị Cisco rất quan trọng để chứng minh rằng hạ tầng mạng đã hoạt động bình thường. Giả sử người dùng không truy cập được https://intranet.lab. Nếu interface trên switch Up, VLAN và trunk đúng, Router có route tới Server, ACL không chặn TCP 443 nhưng người dùng vẫn không mở được trang web, người quản trị nên chuyển trọng tâm sang DNS hoặc Web Server. Ví dụ, nếu:

```ios
ping 172.16.50.10
```

thành công nhưng:

```ios
nslookup intranet.lab
```

không trả về địa chỉ 172.16.50.10, có cơ sở để nghi ngờ vấn đề nằm tại dịch vụ DNS thay vì tiếp tục thay đổi VLAN hoặc routing. Ngược lại, nếu DNS phân giải đúng tên miền và TCP port cũng hoạt động nhưng Web Server trả về HTTP 502 hoặc 504, cần kiểm tra tiếp ứng dụng và các dịch vụ phía máy chủ.

**Câu hỏi cần trả lời ở Layer 7 là: dịch vụ mà người dùng thực sự cần sử dụng có hoạt**

**động và phản hồi đúng hay không?**

### 4.2.8. Quy trình kiểm tra tổng hợp theo OSI trên thiết bị Cisco

Giả sử một máy tính thuộc VLAN 20 báo không thể truy cập Web Server 172.16.50.10. Quá trình troubleshooting có thể được tổ chức thành một chuỗi kiểm tra có hệ thống.

```text
Đầu tiên, kiểm tra Layer 1 bằng show interfaces status. Nếu cổng vật lý Down
```

hoặc notconnect, xử lý kết nối vật lý trước. Nếu cổng Up, chuyển sang Layer 2. Sử dụng show vlan brief để xác nhận máy thuộc đúng VLAN 20, sau đó dùng show interfaces trunk để kiểm tra VLAN 20 có được truyền qua các uplink cần thiết hay không. Nếu nghi ngờ vấn đề học địa chỉ MAC, sử dụng

```ios
show mac address-table dynamic.
```

Khi Layer 2 bình thường, chuyển sang Layer 3. Kiểm tra show ip interface brief để xác nhận các interface Layer 3 hoạt động, sau đó dùng show ip route và ping theo từng chặng để xác định router có đường đến Server và có Return Route hay không. Nếu máy đã ping được Server nhưng không truy cập được HTTPS, chuyển sang Layer 4. Kiểm tra show access-lists và Hit Count để xác định TCP port 443 có bị một ACL chặn hay không. Nếu kết nối TCP hoạt động nhưng phiên bị ngắt hoặc xuất hiện lỗi certificate, xem xét các yếu tố liên quan tới Layer 5 và Layer 6. Cuối cùng, nếu toàn bộ hạ tầng mạng hoạt động bình thường nhưng tên miền không phân giải hoặc ứng dụng trả về lỗi, kiểm tra Layer 7, bao gồm DNS Server, Web Server và Application Server. Có thể tóm tắt luồng troubleshooting trên hệ thống Cisco như sau:

**Physical Interface → VLAN → Trunk → IP Interface → Routing → ACL →**

**DNS/Application**

Tương ứng với các câu lệnh kiểm tra cơ bản:

```ios
show interfaces status
→ show vlan brief
→ show interfaces trunk
→ show ip interface brief
→ show ip route
→ show access-lists
```

Điểm quan trọng của phương pháp OSI không nằm ở việc cố gắng “kiểm tra đủ bảy tầng”,

**mà ở khả năng chia nhỏ không gian nguyên nhân và loại trừ từng nhóm lỗi bằng bằng**

chứng kỹ thuật. Một tầng chỉ nên được xem là hoạt động bình thường khi đã có kết quả kiểm tra phù hợp chứng minh điều đó. Sau đó, người quản trị mới chuyển trọng tâm sang tầng kế tiếp. Cách tiếp cận này giúp giảm thời gian xử lý, hạn chế thay đổi cấu hình không cần thiết và tạo ra một quy trình troubleshooting có tính hệ thống, có thể ghi nhận và kiểm chứng.

## 4.3. Các lỗi mạng thường gặp và phương pháp xử lý

Trong quá trình vận hành mạng LAN, nhiều sự cố xuất phát từ những lỗi cấu hình tương đối cơ bản nhưng có thể làm gián đoạn hoàn toàn khả năng kết nối của người dùng. Các lỗi

**thường gặp bao gồm xung đột địa chỉ IP, sai Subnet Mask hoặc Default Gateway, sai**

VLAN, lỗi trunk và lỗi định tuyến. Việc nhận biết đúng dấu hiệu của từng nhóm lỗi giúp người quản trị nhanh chóng khoanh vùng nguyên nhân và lựa chọn công cụ kiểm tra phù hợp.

### 4.3.1. Xung đột địa chỉ IP – IP Conflict

Xung đột địa chỉ IP xảy ra khi hai hoặc nhiều thiết bị trong cùng một mạng sử dụng cùng một địa chỉ IP. Vì địa chỉ IP được dùng để nhận diện thiết bị tại Layer 3, việc trùng địa chỉ có thể khiến các thiết bị khác trong mạng không xác định chính xác địa chỉ MAC nào tương ứng với IP đó. Kết quả là lưu lượng có thể được gửi luân phiên tới các thiết bị khác nhau hoặc kết nối bị mất không ổn định. Dấu hiệu phổ biến của IP conflict là máy tính hiển thị cảnh báo trùng địa chỉ IP, kết nối mạng lúc được lúc mất hoặc thiết bị không thể giao tiếp ổn định với Default Gateway. Tài liệu cũng xếp IP conflict cùng với APIPA và DHCP Scope exhaustion vào nhóm lỗi địa chỉ phổ biến trong mạng LAN. Một nguyên nhân thường gặp là người quản trị cấu hình thủ công một địa chỉ IP nằm trong vùng DHCP đang được cấp tự động. Ví dụ, DHCP Server được cấu hình cấp địa chỉ từ

#### 192.168.10.10 đến 192.168.10.200, nhưng một máy in lại được gán thủ công địa

chỉ 192.168.10.50. Khi DHCP Server cấp 192.168.10.50 cho một máy tính khác, hai thiết bị sẽ cùng sử dụng một địa chỉ IP. Khi nghi ngờ IP conflict, trên máy trạm có thể kiểm tra cấu hình hiện tại bằng:

```ios
ipconfig /all
```

và kiểm tra bảng ánh xạ IP–MAC bằng:

```ios
arp -a
```

Trên thiết bị Cisco có thể kiểm tra các địa chỉ DHCP đã được cấp bằng:

```ios
show ip dhcp binding
```

và các địa chỉ bị phát hiện xung đột bằng:

```ios
show ip dhcp conflict
```

Biện pháp xử lý là bảo đảm mỗi thiết bị sử dụng một địa chỉ IP duy nhất. Với thiết bị cần IP cố định như Server, Router, Printer hoặc Access Point, nên quy hoạch một vùng địa chỉ tĩnh riêng và không để vùng này chồng lấn với DHCP Pool. Nếu DHCP đã ghi nhận một địa chỉ bị conflict, cần kiểm tra thiết bị đang sử dụng IP đó trước khi cấp lại địa chỉ.

### 4.3.2. Sai Subnet Mask hoặc Default Gateway

Sai Subnet Mask và Default Gateway là những lỗi Layer 3 phổ biến nhưng đôi khi khó phát hiện vì địa chỉ IP của máy trạm nhìn bên ngoài vẫn có vẻ đúng. Subnet Mask xác định phần nào của địa chỉ IP là Network ID và phần nào là Host ID. Nếu Subnet Mask được cấu hình sai, thiết bị có thể xác định sai một địa chỉ là “cùng mạng” hoặc “khác mạng”. Điều này dẫn đến việc thiết bị gửi frame trực tiếp bằng ARP trong khi đáng lẽ phải gửi gói tin tới router, hoặc ngược lại. Ví dụ, mạng được thiết kế là:

```ios
192.168.10.0/24
```

Máy A:

```ios
192.168.10.20/24
```

Máy B:

```ios
192.168.20.30/24
```

Hai máy nằm ở hai mạng khác nhau và cần router để giao tiếp. Nếu máy A bị cấu hình sai Subnet Mask thành /16, máy A có thể cho rằng 192.168.20.30 nằm trong cùng mạng cục bộ và gửi ARP trực tiếp thay vì chuyển gói tin tới Default Gateway. Default Gateway là địa chỉ của thiết bị Layer 3 mà máy trạm sử dụng khi cần gửi dữ liệu tới một mạng khác. Nếu Gateway bị cấu hình sai hoặc không được cấu hình, máy có thể vẫn giao tiếp được với các thiết bị trong cùng subnet nhưng không thể truy cập những mạng khác. Ví dụ:

```text
● PC: 10.20.20.60/24
```

- Gateway đúng: 10.20.20.1 Nếu Gateway bị cấu hình nhầm thành:

```text
10.20.10.1
```

máy vẫn có thể giao tiếp với các thiết bị khác trong 10.20.20.0/24, nhưng không thể truyền dữ liệu tới mạng Server 172.16.50.0/24. Tài liệu xác định sai IP, Subnet Mask và Gateway là những triệu chứng điển hình tại Layer 3. Trên Windows, có thể sử dụng:

```ios
ipconfig /all
```

để kiểm tra địa chỉ IP, Subnet Mask và Default Gateway. Sau đó thực hiện:

```ios
ping <Default-Gateway>
```

Nếu máy không ping được Gateway, cần kiểm tra lại IP, Subnet Mask, VLAN và trạng thái kết nối Layer 2. Nếu ping Gateway được nhưng không tới được mạng đích, cần tiếp tục kiểm tra routing. Nguyên tắc xử lý là đối chiếu cấu hình IP thực tế của máy trạm với bảng quy hoạch địa chỉ IP của hệ thống. Không nên chỉ kiểm tra địa chỉ IP mà bỏ qua Subnet Mask và Gateway.

### 4.3.3. VLAN Mismatch – Thiết bị thuộc sai VLAN

VLAN được sử dụng để chia một hạ tầng switch vật lý thành nhiều mạng logic độc lập. Mỗi Access Port thường được gán vào một VLAN cụ thể. Nếu một thiết bị được kết nối vào cổng thuộc sai VLAN, thiết bị sẽ được đưa vào sai broadcast domain. Đây là một lỗi rất phổ biến trên Access Switch. Người dùng thường thấy card mạng vẫn kết nối bình thường, IP có thể được cấu hình đúng nhưng không thể ping Default Gateway hoặc truy cập tài nguyên của mạng được thiết kế cho mình. Ví dụ trong bài thực hành của tài liệu, PC-ADMIN có địa chỉ:

```ios
10.20.20.60/24
```

và phải thuộc VLAN 20. Tuy nhiên, cổng FastEthernet0/3 trên SW-ACCESS lại được gán vào VLAN 10. Kết quả là PC không thể ping Gateway 10.20.20.1. Trên Cisco Switch, có thể kiểm tra bằng:

```ios
show vlan brief
```

hoặc kiểm tra trực tiếp trạng thái cổng. Khi xác định cổng thuộc sai VLAN, cấu hình lại:

```ios
interface FastEthernet0/3
switchport mode access
switchport access vlan 20
```

Trong tài liệu, sau khi chuyển cổng về đúng VLAN 20, kết nối của PC-ADMIN được khôi phục. Một điểm quan trọng là lỗi VLAN mismatch nằm tại Layer 2. Vì vậy, nếu IP của máy trạm hoàn toàn đúng nhưng không ping được Gateway, người quản trị không nên chỉ tập trung vào cấu hình IP. Cần kiểm tra switchport và VLAN mà thiết bị đang thực sự tham gia.

### 4.3.4. Lỗi Trunk

Trunk là liên kết Layer 2 được sử dụng để truyền lưu lượng của nhiều VLAN giữa các switch hoặc giữa switch và thiết bị Layer 3. Trong Cisco, trunk thường sử dụng chuẩn IEEE 802.1Q để gắn VLAN tag vào frame. Một đường trunk có thể ở trạng thái hoạt động nhưng vẫn gây sự cố nếu danh sách VLAN được phép truyền qua không đúng. Đây là điểm quan trọng trong troubleshooting: trunk Up không đồng nghĩa mọi VLAN đều truyền được qua trunk. Ví dụ, một Access Switch có các VLAN 10, 20 và 30. Tuy nhiên, cổng trunk lên Core Switch chỉ cho phép:

```text
10,30
```

Khi đó, người dùng thuộc VLAN 10 và VLAN 30 vẫn hoạt động bình thường, trong khi toàn bộ người dùng VLAN 20 không thể truyền dữ liệu qua uplink. Đây chính là tình huống được mô tả trong Scenario Lab của tài liệu. Lệnh kiểm tra quan trọng là:

```ios
show interfaces trunk
```

Lệnh này cho phép xem:

- cổng nào đang hoạt động ở chế độ trunk;

- Native VLAN;

- các VLAN được phép truyền qua;

- các VLAN đang thực sự hoạt động trên trunk. Trong trường hợp VLAN 20 bị thiếu, tài liệu sử dụng:

```ios
interface GigabitEthernet0/1
switchport trunk allowed vlan add 20
```

để bổ sung VLAN 20 vào danh sách cho phép. Ngoài lỗi Allowed VLAN, trunk còn có thể gặp Native VLAN mismatch, tức hai đầu trunk sử dụng Native VLAN khác nhau. Tài liệu chỉ ra rằng điều này có thể dẫn đến việc lưu lượng untagged được đưa vào VLAN khác nhau tại hai đầu liên kết. Do đó, khi một VLAN hoạt động tại một switch nhưng mất kết nối sau khi đi qua uplink, cần ưu tiên kiểm tra trạng thái trunk và danh sách Allowed VLAN.

### 4.3.5. Lỗi định tuyến – Routing Error

Routing chịu trách nhiệm chuyển gói tin giữa các mạng IP khác nhau. Một hệ thống có thể có Layer 1 và Layer 2 hoàn toàn bình thường, máy trạm ping được Default Gateway nhưng vẫn không thể truy cập mạng đích nếu bảng định tuyến không chính xác. Lỗi routing thường xuất hiện khi router thiếu tuyến đến mạng đích, tuyến được cấu hình sai Next-Hop, interface đi ra không hoạt động hoặc phía mạng đích thiếu tuyến quay trở về mạng nguồn. Ví dụ, Client thuộc mạng:

```ios
10.20.20.0/24
```

và Server thuộc mạng:

```text
172.16.50.0/24.
```

Client ping được Default Gateway 10.20.20.1, chứng tỏ kết nối trong VLAN và gateway có thể đang hoạt động. Tuy nhiên, nếu router không có route tới 172.16.50.0/24, gói tin không thể được chuyển đến Server. Trên Cisco có thể sử dụng:

```ios
show ip route
```

để kiểm tra bảng định tuyến. Có thể kiểm tra một mạng đích cụ thể bằng:

```ios
show ip route 172.16.50.0
```

Nếu không có route phù hợp, cần kiểm tra cấu hình Static Route hoặc giao thức định tuyến đang sử dụng. Một vấn đề đặc biệt quan trọng là Return Route. Giả sử Router A có đường đến mạng Server, vì vậy gói tin từ Client đi đến Server thành công. Tuy nhiên, Router phía Server không có route về 10.20.20.0/24. Khi đó phản hồi từ Server không thể quay lại Client và kết nối vẫn thất bại. Tài liệu nhấn mạnh rằng khi troubleshooting routing phải kiểm tra cả Forward Path và Return Path. Có thể kết hợp ping và tracert hoặc traceroute để xác định chặng mà gói tin bắt đầu thất bại. Nếu Client ping được Gateway nhưng tracert dừng tại một router trung gian, cần kiểm tra bảng định tuyến tại chính router đó và router tiếp theo. Nếu hệ thống sử dụng OSPF, có thể kiểm tra trạng thái láng giềng bằng:

```ios
show ip ospf neighbor
```

Tài liệu cũng mô tả trường hợp MTU mismatch giữa hai router có thể khiến OSPF Neighbor bị kẹt tại trạng thái ExStart hoặc Exchange. Như vậy, khi xử lý lỗi routing, không chỉ cần hỏi “Router có route đến mạng đích

**không?” mà còn phải hỏi “Mạng đích có route quay trở lại mạng nguồn hay không?”**

### 4.3.6. Phân biệt nhanh các nhóm lỗi

Các lỗi trên có thể có triệu chứng tương tự nhau, vì vậy người quản trị cần dựa vào các phép thử theo từng bước để phân biệt. Nếu máy hoàn toàn không có Link, trước tiên kiểm tra Layer 1. Nếu máy có Link nhưng không ping được Gateway, cần kiểm tra IP, Subnet Mask, VLAN và switchport. Nếu máy ping được Gateway nhưng không tới được mạng Server, ưu tiên kiểm tra routing. Nếu chỉ một VLAN không hoạt động qua uplink trong khi các VLAN khác bình thường, cần kiểm tra trunk và Allowed VLAN. Có thể ghi nhớ theo chuỗi chẩn đoán:

**Không có Link**

→ kiểm tra cáp và interface.

**Có Link nhưng không ping được Gateway**

→ kiểm tra IP, Subnet Mask, Gateway và VLAN.

**Một VLAN không đi qua được uplink**

→ kiểm tra trunk và Allowed VLAN.

**Ping được Gateway nhưng không đến mạng khác**

→ kiểm tra Routing và Return Route.

**Kết nối lúc được lúc mất và xuất hiện IP Conflict**

→ kiểm tra DHCP, địa chỉ tĩnh và bảng ARP. Trong quá trình troubleshooting, cần tránh thay đổi nhiều cấu hình cùng lúc. Mỗi giả thuyết nên được kiểm chứng bằng lệnh hoặc bằng chứng cụ thể trước khi sửa. Sau khi khắc phục, phải thực hiện lại các phép kiểm tra từ máy trạm đến Gateway, Router và Server để xác nhận kết nối đã được phục hồi hoàn toàn. Đây cũng là nguyên tắc kiểm thử end-to-end được nhấn mạnh trong chương.

---

[← Chương 03](Chuong-03.md) | [← Mục lục Giáo trình](README.md) | [← Trang chủ Repo](../README.md) | [Chương 05 →](Chuong-05.md)
