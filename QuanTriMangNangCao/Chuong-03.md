# Chương 03: Routing, Inter-VLAN, OSPF & NAT

> *Nguồn: Giáo trình **Quản trị mạng nâng cao – DTTYC** (Trang sách 58–105).*

---

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

1. Hiểu nguyên lý định tuyến, bảng định tuyến và đường đi của gói tin.

2. Trình bày được Static Route và Inter-VLAN Routing.

3. Hiểu các khái niệm và nguyên lý hoạt động cơ bản của OSPF.

4. Phân biệt được Static NAT, Dynamic NAT và PAT.

## 3.1. Nguyên lý định tuyến IP

Định tuyến là quá trình lựa chọn đường đi và chuyển gói tin giữa các mạng IP khác nhau. Router hoặc switch lớp 3 dựa vào địa chỉ IP đích và bảng định tuyến để xác định gói tin cần được chuyển qua interface nào và đến thiết bị kế tiếp nào. Khi thiết bị nguồn và thiết bị đích thuộc cùng subnet, chúng có thể trao đổi trực tiếp thông qua switch. Nếu thiết bị đích nằm ở subnet khác, máy nguồn chuyển gói tin đến default gateway. Gateway tiếp tục tra cứu bảng định tuyến và chuyển gói tin qua một hoặc nhiều router cho đến khi đến mạng đích.

### 3.2.1. Vai trò của router và bảng định tuyến

Router kết nối các mạng IP khác nhau và tạo ranh giới giữa các broadcast domain. Mỗi interface của router hoặc switch lớp 3 thường thuộc một subnet riêng. Thiết bị sử dụng các interface này để nhận và chuyển gói tin giữa các mạng. Khi nhận một frame Ethernet, router loại bỏ header và trailer lớp 2 để lấy packet IP bên trong. Router kiểm tra địa chỉ IP đích, giảm giá trị TTL, tra cứu bảng định tuyến, xác định next hop và interface ra, sau đó đóng packet vào một frame lớp 2 mới để chuyển đến chặng tiếp theo. Các chức năng chính của router gồm:

- Kết nối các subnet khác nhau.

- Lựa chọn đường đi cho gói tin.

- Xác định next hop và interface ra.

- Giới hạn broadcast lớp 2.

- Duy trì và trao đổi thông tin định tuyến.

- Hỗ trợ chính sách như ACL, NAT, VPN hoặc firewall.

- Gửi thông báo ICMP khi không thể chuyển gói tin trong một số trường hợp.

Routing table là tập hợp các đường đi mà router hoặc switch lớp 3 biết được. Mỗi route thường gồm:

- Mạng đích.

- Prefix length hoặc subnet mask.

- Nguồn của route.

- Administrative distance.

- Metric.

- Địa chỉ next hop.

- Interface ra.

- Thời gian route được học hoặc cập nhật.

Kiểm tra bảng định tuyến bằng:

```ios
show ip route
```

Kiểm tra route đến một địa chỉ hoặc mạng cụ thể:

```ios
show ip route 10.10.20.0
show ip route 10.10.20.25
```

**Các nguồn hình thành route**

Route trong bảng định tuyến có thể đến từ nhiều nguồn. Connected route xuất hiện khi interface được cấu hình địa chỉ IP và ở trạng thái hoạt động. Router biết rằng mạng này được kết nối trực tiếp.

```ios
interface g0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
```

Bảng định tuyến có thể xuất hiện:

```ios
C 192.168.10.0/24 is directly connected, GigabitEthernet0/0
```

Local route đại diện cho địa chỉ của chính interface router. Local route IPv4 thường có prefix /32.

```ios
L 192.168.10.1/32 is directly connected, GigabitEthernet0/0
```

Static route do người quản trị khai báo để chỉ ra đường đến một mạng không kết nối trực tiếp.

```ios
ip route 10.20.20.0 255.255.255.0 192.0.2.2
```

Dynamic route được học qua giao thức định tuyến như OSPF. Router trao đổi thông tin với các router khác và tự cập nhật route khi topology thay đổi.

```ios
O 10.20.20.0/24 [110/20] via 192.0.2.2, GigabitEthernet0/0
```

Default route là đường được sử dụng khi không có route cụ thể hơn phù hợp với địa chỉ đích.

```ios
ip route 0.0.0.0 0.0.0.0 198.51.100.1
```

Một số ký hiệu thường gặp trong bảng định tuyến:

| Ký hiệu | Nguồn route | Ý nghĩa |
| --- | --- | --- |
| C | Connected | Mạng kết nối trực tiếp |
| L | Local | Địa chỉ của interface |
| S | Static | Route tĩnh |
| S* | Default static | Default route tĩnh |
| O | OSPF | Route được học qua OSPF |
| O IA | OSPF inter-area | Route từ area OSPF khác |
| O E1/E2 | OSPF external | Route bên ngoài được đưa vào OSPF |

**Cách đọc một dòng trong routing table**

Ví dụ:

```ios
O 10.20.20.0/24 [110/20] via 192.0.2.2, 00:02:15, GigabitEthernet0/0
```

Ý nghĩa của từng thành phần:

- O: route được học qua OSPF.

- 10.20.20.0/24: mạng đích.

- 110: administrative distance của OSPF.

- 20: metric hoặc OSPF cost.

- 192.0.2.2: địa chỉ next hop.

- 00:02:15: thời gian route được học.

- GigabitEthernet0/0: interface ra.

Sự xuất hiện của route trong routing table chỉ chứng minh router biết một đường đến mạng đích. Nó chưa bảo đảm toàn bộ kết nối sẽ hoạt động.

### 3.2.2. Nguyên tắc lựa chọn đường đi

Khi có nhiều route phù hợp với địa chỉ đích, router lựa chọn theo các tiêu chí: longest prefix match, administrative distance và metric.

**Longest prefix match**

Router ưu tiên route có prefix dài nhất, tức route mô tả phạm vi địa chỉ cụ thể nhất. Giả sử bảng định tuyến có:

```ios
10.0.0.0/8
10.10.0.0/16
10.10.20.0/24
10.10.20.128/25
0.0.0.0/0
```

Đối với địa chỉ đích 10.10.20.150, router chọn route 10.10.20.128/25 vì đây là route có prefix dài nhất. Đối với địa chỉ 10.10.30.10, router chọn route 10.10.0.0/16. Đối với địa chỉ 203.0.113.10, nếu không có route cụ thể khác, router sử dụng default route 0.0.0.0/0. Longest prefix match luôn được xét trước administrative distance. Một default route có administrative distance thấp cũng không thắng một route /24 phù hợp với địa chỉ đích.

**Administrative distance**

Administrative distance thể hiện mức độ tin cậy giữa các nguồn route khác nhau khi chúng cùng cung cấp đường đến một prefix giống nhau. Giá trị thấp hơn được ưu tiên.

| Nguồn route | Administrative distance mặc định |
| --- | --- |
| Connected | 0 |
| Static | 1 |
| OSPF | 110 |

Nếu cùng mạng 10.20.20.0/24 được học từ một static route và OSPF, static route mặc định được ưu tiên vì có administrative distance thấp hơn. Administrative distance chỉ được dùng khi so sánh các route đến cùng prefix. Nó không dùng để so sánh một route /0 với một route /24.

**Metric**

Metric được sử dụng để lựa chọn giữa nhiều đường trong cùng một giao thức định tuyến. OSPF sử dụng cost và ưu tiên đường có tổng cost thấp hơn. Ví dụ:

```ios
interface g0/0
ip ospf cost 10
```

Lệnh này đặt OSPF cost cho interface nhưng không làm thay đổi tốc độ vật lý của cổng. Có thể tóm tắt quá trình lựa chọn route:

1. Tìm các route phù hợp với địa chỉ IP đích.

2. Chọn route có prefix dài nhất.

3. Nếu cùng prefix, chọn nguồn có administrative distance thấp hơn.

4. Nếu cùng giao thức, chọn đường có metric tốt hơn.

5. Xác định next hop và interface ra.

**Next hop và interface ra**

Next hop là địa chỉ IP của router kế tiếp. Interface ra là cổng mà router sử dụng để chuyển gói tin đến next hop. Ví dụ:

```ios
S 10.20.20.0/24 [1/0] via 192.0.2.2, GigabitEthernet0/0
```

Router chuyển gói tin đến next hop 192.0.2.2 qua interface GigabitEthernet0/0. Router phải biết cách tiếp cận next hop. Nếu route chỉ cung cấp địa chỉ next hop, router có thể tiếp tục tra cứu routing table để xác định interface ra. Quá trình này được gọi là recursive lookup. Nếu next hop không thể tiếp cận hoặc interface ra bị down, route có thể không được cài vào bảng định tuyến hoặc việc chuyển gói tin sẽ thất bại.

### 3.2.3. Static route và default route

Static route phù hợp với topology nhỏ, mạng nhánh chỉ có một đường ra hoặc những đường đi cần kiểm soát rõ ràng. Cú pháp cơ bản:

```ios
ip route <MANG_DICH> <SUBNET_MASK> <NEXT_HOP>
```

Ví dụ:

```ios
ip route 10.20.20.0 255.255.255.0 192.0.2.2
```

Lệnh trên có nghĩa: muốn đến mạng 10.20.20.0/24, router chuyển gói tin đến next hop 192.0.2.2. Static route cũng có thể chỉ định interface ra:

```ios
ip route 10.20.20.0 255.255.255.0 g0/0
```

Tuy nhiên, trên mạng Ethernet multi-access, sử dụng địa chỉ next hop thường rõ ràng hơn vì xác định cụ thể router kế tiếp. Có thể cấu hình fully specified static route với cả next hop và interface ra:

```ios
ip route 10.20.20.0 255.255.255.0 g0/0 192.0.2.2
```

**Default route**

Default route đại diện cho mọi mạng chưa có route cụ thể hơn:

```ios
0.0.0.0/0
```

Cấu hình:

```ios
ip route 0.0.0.0 0.0.0.0 198.51.100.1
```

Trong mạng cơ quan, router biên thường sử dụng default route để chuyển lưu lượng chưa biết đến router của ISP. Router nội bộ cũng có thể sử dụng default route để chuyển lưu lượng ra router biên. Default route là đường cuối cùng, không phải đường luôn được ưu tiên. Router chỉ sử dụng nó khi không có route cụ thể hơn phù hợp với địa chỉ đích.

**Floating static route**

Floating static route là static route có administrative distance cao hơn đường chính. Route này chỉ được ưu tiên khi route chính không còn trong bảng định tuyến. Ví dụ:

```ios
ip route 10.20.20.0 255.255.255.0 203.0.113.2 200
```

Giá trị 200 là administrative distance. Vì giá trị này cao hơn OSPF, route chỉ đóng vai trò dự phòng. Floating static route có hạn chế: nếu interface vẫn ở trạng thái up nhưng đường xa hoặc next hop gặp sự cố, router có thể chưa nhận biết đầy đủ. Những hệ thống cần giám sát đường dự phòng chính xác hơn có thể sử dụng cơ chế theo dõi như IP SLA kết hợp track.

### 3.2.4. Đường đi của gói tin

Giả sử PC-A có:

```ios
IP address: 10.10.10.10
```

Subnet mask: 255.255.255.0 Default gateway: 10.10.10.1 PC-A cần gửi dữ liệu đến server 203.0.113.10.

**Xử lý tại máy nguồn**

PC-A so sánh địa chỉ đích với subnet của mình. Vì server không thuộc mạng 10.10.10.0/24, PC-A xác định rằng gói tin phải được gửi đến default gateway. Nếu chưa biết địa chỉ MAC của gateway, PC-A sử dụng ARP để tìm MAC tương ứng với địa chỉ 10.10.10.1. PC-A tạo packet và frame như sau:

- IP nguồn: 10.10.10.10.

- IP đích: 203.0.113.10.

- MAC nguồn: MAC của PC-A.

- MAC đích: MAC của default gateway.

Switch lớp 2 tra MAC address table và chuyển frame đến cổng kết nối gateway.

**Xử lý tại gateway**

Khi gateway nhận frame, thiết bị:

1. Loại bỏ header và trailer Ethernet.

2. Kiểm tra packet IP.

3. Giảm TTL đi một đơn vị.

4. Tra địa chỉ IP đích trong routing table.

5. Chọn route theo longest prefix match.

6. Xác định next hop và interface ra.

7. Tìm địa chỉ lớp 2 của next hop.

8. Đóng packet vào frame mới.

9. Chuyển frame ra interface đã chọn.

**Xử lý tại các router trung gian**

Mỗi router trung gian thực hiện quá trình tương tự. Router không nhất thiết phải biết toàn bộ đường đi từ nguồn đến đích. Nó chỉ cần biết bước tiếp theo. Ví dụ:

PC-A → Core switch lớp 3 → R-EDGE → ISP → Server Core switch có thể sử dụng default route đến R-EDGE. R-EDGE sử dụng default route đến ISP. ISP có connected route hoặc static route đến mạng của server.

**Xử lý tại mạng đích**

Khi router cuối xác định mạng của server là connected network, router sử dụng ARP để tìm địa chỉ MAC của server. Packet được đóng vào frame cuối cùng và chuyển đến server. Server loại bỏ frame lớp 2 và chuyển packet lên giao thức hoặc ứng dụng tương ứng để xử lý.

### 3.2.5. Đường về và những nguyên nhân làm gói tin thất bại

Kết nối chỉ hoạt động khi có cả đường đi và đường về. Sau khi xử lý yêu cầu, server gửi packet phản hồi về địa chỉ nguồn. Nếu địa chỉ đích nằm ngoài subnet cục bộ, server gửi packet đến default gateway của mình. Các router trên chiều về cũng phải có route phù hợp. Một route chiều đi đúng nhưng thiếu return route có thể gây ra:

- Ping không thành công.

- Kết nối chỉ hoạt động một chiều.

- Ứng dụng bị timeout.

- Packet đến server nhưng máy nguồn không nhận được phản hồi.

- NAT có translation nhưng dịch vụ vẫn không hoạt động.

**Địa chỉ MAC và địa chỉ IP qua các chặng**

Địa chỉ MAC thường thay đổi tại mỗi liên kết Ethernet vì router tạo frame mới. Địa chỉ IP nguồn và đích thường được giữ nguyên từ đầu đến cuối, trừ khi gói tin đi qua thiết bị thực hiện NAT.

| Chặng | MAC nguồn | MAC đích | IP nguồn | IP đích |
| --- | --- | --- | --- | --- |
| PC-A → Core | MAC PC-A | MAC gateway | 10.10.10.10 | 203.0.113.10 |
| Core → R-EDGE | MAC Core | MAC R-EDGE | 10.10.10.10 | 203.0.113.10 |
| R-EDGE → ISP | MAC R-EDGE | MAC ISP | Địa chỉ sau NAT | 203.0.113.10 |

Định tuyến quyết định đường đi. NAT thay đổi thông tin địa chỉ. Hai cơ chế này liên quan nhưng không giống nhau.

**Vai trò của TTL**

TTL giúp ngăn packet IP tồn tại vô hạn khi xảy ra vòng lặp định tuyến. Mỗi router giảm TTL đi một đơn vị. Nếu TTL giảm về 0, router loại packet và thường gửi ICMP Time Exceeded về nguồn. Công cụ traceroute sử dụng cơ chế này để xác định các hop trên đường đi. TTL không ngăn được vòng lặp lớp 2 vì frame Ethernet thông thường không có TTL tương tự. Vòng lặp lớp 2 được xử lý bằng STP/RSTP.

**Trường hợp không có route**

Nếu router không tìm thấy route cụ thể và cũng không có default route, packet bị loại bỏ. Router có thể gửi ICMP Destination Unreachable về máy nguồn. Ngoài việc thiếu route, gói tin có thể không đến đích do:

- Next hop không thể tiếp cận.

- Interface hoặc đường truyền bị lỗi.

- Máy trạm cấu hình sai IP hoặc gateway.

- VLAN, trunk hoặc SVI không hoạt động.

- ACL hoặc firewall chặn lưu lượng.

- NAT cấu hình sai.

- Route chiều về bị thiếu.

- Dịch vụ trên máy đích không hoạt động.

**Route và chính sách truy cập**

Routing table trả lời câu hỏi: “Gói tin có đường nào để đi đến mạng đích?”. Bảng định tuyến không quyết định toàn bộ việc gói tin có được phép đi hay không. Sau khi route được chọn, lưu lượng vẫn có thể chịu tác động của:

- ACL.

- Firewall.

- NAT.

- VPN.

- Policy-Based Routing.

- Chính sách bảo mật khác.

Vì vậy, có route trong bảng định tuyến không đồng nghĩa với việc ping hoặc ứng dụng chắc chắn hoạt động.

### 3.2.6. Kiểm tra và xử lý lỗi đường đi

Khi xử lý lỗi định tuyến, cần kiểm tra theo chuỗi từ thiết bị nguồn đến thiết bị đích, đồng thời kiểm tra đường phản hồi. Quy trình cơ bản:

1. Kiểm tra IP, subnet mask và gateway của máy nguồn.

2. Kiểm tra máy nguồn có truy cập được gateway không.

3. Kiểm tra trạng thái SVI hoặc interface gateway.

4. Kiểm tra connected route trên gateway.

5. Kiểm tra route đến địa chỉ đích.

6. Kiểm tra next hop và interface ra.

7. Kiểm tra routing table trên các router trung gian.

8. Kiểm tra OSPF neighbor và route động.

9. Kiểm tra NAT, ACL hoặc firewall tại router biên.

10. Kiểm tra route chiều về và gateway của máy đích.

11. Kiểm tra dịch vụ trên máy đích.

Các lệnh thường sử dụng:

```ios
show ip interface brief
show ip route
show ip route <DIA_CHI_DICH>
show arp
ping <DIA_CHI_DICH>
traceroute <DIA_CHI_DICH>
```

Đối với OSPF:

```ios
show ip ospf neighbor
show ip ospf interface brief
show ip route ospf
show ip protocols
```

Đối với NAT:

```ios
show ip nat translations
show ip nat statistics
show access-lists
```

Extended ping với địa chỉ nguồn cụ thể giúp mô phỏng lưu lượng xuất phát từ một subnet:

```ios
ping <DIA_CHI_DICH> source <DIA_CHI_NGUON>
```

Traceroute cho biết các hop trên đường đi và vị trí lưu lượng có thể bị dừng. Tuy nhiên, traceroute không thay thế việc kiểm tra routing table, ACL, firewall và return path trên từng thiết bị.

**Phân biệt routing table và forwarding table**

Routing table chứa các đường đi được lựa chọn từ connected route, static route và giao thức định tuyến. Thiết bị có thể sử dụng thông tin này để xây dựng forwarding table được tối ưu cho việc chuyển packet thực tế. Trong phạm vi chương này, người học tập trung vào routing table thông qua lệnh:

```ios
show ip route
```

Trên thiết bị Cisco hỗ trợ CEF, có thể kiểm tra thông tin chuyển tiếp bằng:

```ios
show ip cef
show ip cef <DIA_CHI_DICH>
```

CEF và cấu trúc forwarding table chỉ cần được giới thiệu ở mức khái quát; không cần phân tích sâu trong bài thực hành cơ bản. Ví dụ lựa chọn route Giả sử bảng định tuyến có:

```ios
O 10.10.0.0/16 via 192.0.2.2
S 10.10.20.0/24 via 192.0.2.6
S* 0.0.0.0/0 via 198.51.100.1
```

Đối với packet đến 10.10.20.50, router chọn static route /24 qua 192.0.2.6 vì route này cụ thể hơn /16. Đối với packet đến 10.10.30.50, router chọn OSPF route 10.10.0.0/16. Đối với packet đến 203.0.113.10, router sử dụng default route vì không có route cụ thể hơn.

## 3.2. Định tuyến tĩnh (Static Route)

Static route là đường đi do người quản trị cấu hình thủ công trên router hoặc switch lớp 3. Thiết bị không tự học hoặc cập nhật static route từ các router khác. Khi topology thay đổi, người quản trị phải kiểm tra và điều chỉnh cấu hình tương ứng. Static route phù hợp với mạng nhỏ, topology ổn định, mạng nhánh chỉ có một đường ra hoặc các tuyến đường cần được kiểm soát rõ ràng. Static route cũng có thể được sử dụng làm đường mặc định hoặc đường dự phòng cho giao thức định tuyến động. Cú pháp cơ bản trên Cisco IOS:

```ios
ip route <network> <subnet-mask> <next-hop>
```

Ví dụ:

```ios
ip route 192.168.20.0 255.255.255.0 192.0.2.2
```

Có nghĩa rằng:

- Mạng cần đến: 192.168.20.0/24.

- Router kế tiếp: 192.0.2.2.

### 3.2.1. Đặc điểm và ứng dụng của static route

Static route có ưu điểm là cấu hình đơn giản, đường đi dễ dự đoán và không tạo lưu lượng trao đổi thông tin định tuyến giữa các router. Người quản trị kiểm soát trực tiếp mạng đích, next hop và interface được sử dụng. Static route không tự động quảng bá hoặc cập nhật khi mạng thay đổi. Nếu một mạng mới được bổ sung, đường truyền bị thay thế hoặc địa chỉ next hop thay đổi, người quản trị phải cập nhật cấu hình trên các thiết bị liên quan. Static route thường được sử dụng trong các trường hợp:

- Mạng nhỏ và ít thay đổi.

- Mạng nhánh chỉ có một đường kết nối.

- Đường đi đến một mạng cụ thể.

- Default route từ mạng nội bộ ra router biên.

- Default route từ router biên đến ISP.

- Đường dự phòng cho OSPF hoặc giao thức định tuyến khác.

- Route đến hệ thống hoặc đường truyền chuyên dùng.

- Route tổng hợp nhằm giảm số lượng dòng trong bảng định tuyến.

Trong mạng lớn có nhiều đường kết nối và thường xuyên thay đổi, cấu hình hoàn toàn bằng static route làm tăng khối lượng quản trị và nguy cơ thiếu route. Khi đó, nên kết hợp static route với giao thức định tuyến động như OSPF.

### 3.2.2. Cú pháp và các dạng static route

Cú pháp tổng quát:

```ios
ip route <MANG_DICH> <SUBNET_MASK> <NEXT_HOP_HOAC_INTERFACE>
```

[AD] Một static route có thể được cấu hình theo ba dạng: chỉ định next hop, chỉ định interface ra hoặc chỉ định đồng thời cả next hop và interface ra.

**Static route chỉ định next hop**

Ví dụ, R1 cần đến mạng 10.20.20.0/24 thông qua router có địa chỉ 192.0.2.2:

```ios
ip route 10.20.20.0 255.255.255.0 192.0.2.2
```

Router tiếp tục tra bảng định tuyến để xác định cách tiếp cận next hop 192.0.2.2. Quá trình này được gọi là recursive lookup. Trên mạng Ethernet multi-access, sử dụng next-hop IP thường rõ ràng hơn vì xác định đúng router kế tiếp.

**Static route chỉ định interface ra**

Có thể cấu hình:

```ios
ip route 10.20.20.0 255.255.255.0 g0/0
```

Cấu hình này cho biết packet đến mạng 10.20.20.0/24 được chuyển ra interface G0/0. Cách chỉ định interface ra phù hợp hơn với liên kết point-to-point. Trên mạng Ethernet có nhiều thiết bị, chỉ định interface nhưng không chỉ rõ next hop có thể làm router phải thực hiện ARP cho nhiều địa chỉ đích hoặc phụ thuộc vào Proxy ARP.

**Fully specified static route**

Static route có thể chỉ định đồng thời interface ra và next hop:

```ios
ip route 10.20.20.0 255.255.255.0 g0/0 192.0.2.2
```

Dạng này xác định đầy đủ đường đi, giảm sự không rõ ràng trên mạng multi-access.

**Host route**

Host route chỉ đến một địa chỉ IP cụ thể và sử dụng subnet mask /32:

```ios
ip route 203.0.113.10 255.255.255.255 192.0.2.2
```

Host route phù hợp khi cần chỉ định đường riêng cho một thiết bị hoặc dịch vụ cụ thể.

**Summary static route**

Nếu nhiều mạng liên tục có thể được tổng hợp, người quản trị có thể sử dụng một summary route. Thay vì cấu hình:

```ios
ip route 10.20.0.0 255.255.255.0 192.0.2.2
ip route 10.20.1.0 255.255.255.0 192.0.2.2
ip route 10.20.2.0 255.255.255.0 192.0.2.2
ip route 10.20.3.0 255.255.255.0 192.0.2.2
```

có thể tổng hợp thành:

```ios
ip route 10.20.0.0 255.255.252.0 192.0.2.2
```

Việc tổng hợp chỉ đúng khi các mạng liên tục, cùng dùng một đường đi và prefix tổng hợp không bao phủ nhầm những mạng không thuộc phạm vi quản lý.

### 3.2.3. Default route và floating static route

**Default route**

Default route là một dạng static route đại diện cho tất cả mạng chưa có route cụ thể hơn:

```ios
0.0.0.0/0
```

Cấu hình:

```ios
ip route 0.0.0.0 0.0.0.0 198.51.100.1
```

Trong mạng cơ quan, default route thường được sử dụng:

- Từ multilayer switch đến router biên.

- Từ router biên đến ISP.

- Từ mạng nhánh đến mạng trung tâm.

- Từ thiết bị nội bộ đến firewall.

Default route chỉ được sử dụng khi routing table không có route cụ thể hơn phù hợp với địa chỉ đích. Nó không được ưu tiên hơn route /8, /16, /24 hoặc một prefix cụ thể khác. Trong bảng định tuyến Cisco, default static route thường có ký hiệu:

```ios
S* 0.0.0.0/0 [1/0] via 198.51.100.1
```

Dấu * cho biết đây là candidate default route.

**Floating static route**

Floating static route là static route có administrative distance cao hơn đường chính. Nó đóng vai trò dự phòng và chỉ được sử dụng khi route chính không còn được cài trong bảng định tuyến. Giả sử OSPF cung cấp route chính đến mạng 10.20.20.0/24. OSPF có administrative distance mặc định 110. Có thể cấu hình static route dự phòng với AD 200:

```ios
ip route 10.20.20.0 255.255.255.0 203.0.113.2 200
```

Khi OSPF route còn tồn tại, floating static route không được chọn. Khi OSPF route bị loại khỏi bảng định tuyến, static route có AD 200 có thể được đưa vào sử dụng. Floating static route chỉ theo dõi khả năng cài đặt route dựa trên next hop hoặc interface liên quan. Nếu interface vẫn up nhưng đường xa đã hỏng, router có thể chưa nhận biết chính xác. Trong hệ thống cần dự phòng chặt chẽ, có thể kết hợp IP SLA và object tracking.

**Default route dự phòng**

Có thể cấu hình hai default route với administrative distance khác nhau:

```ios
ip route 0.0.0.0 0.0.0.0 198.51.100.1
ip route 0.0.0.0 0.0.0.0 203.0.113.1 200
```

Đường qua 198.51.100.1 là đường chính. Đường qua 203.0.113.1 là đường dự phòng.

### 3.2.4. Ví dụ triển khai static route

Giả sử topology gồm ba thiết bị:

Ví dụ Static Route: Giả sử có mô hình

> *Hình 3.1. Mô hình kết nối hai mạng LAN thông qua hai Router*

| Thành phần | Địa chỉ |
| --- | --- |
| LAN A | 10.10.10.0/24 |
| R1 G0/0 | 10.10.10.1/24 |
| R1 G0/1 | 192.0.2.1/30 |
| R2 G0/0 | 192.0.2.2/30 |
| R2 G0/1 | 10.20.20.1/24 |
| LAN B | 10.20.20.0/24 |

R1 cần route đến LAN B:

```ios
ip route 192.168.20.0 255.255.255.0 192.0.2.2
```

R2 cần route quay lại LAN A:

```ios
ip route 192.168.10.0 255.255.255.0 192.0.2.1
```

Một yêu cầu quan trọng của định tuyến là phải kiểm tra cả:

Forward Path – đường đi và Return Path – đường về. Có route chiều đi nhưng thiếu route chiều về vẫn có thể làm ping hoặc ứng dụng thất bại. Sau khi cấu hình, bảng định tuyến trên R1 có thể xuất hiện:

```ios
S 10.20.20.0/24 [1/0] via 192.0.2.2
```

Bảng định tuyến trên R2 có thể xuất hiện:

```ios
S 10.10.10.0/24 [1/0] via 192.0.2.1
```

Ví dụ mạng nhánh dùng default route Nếu R1 là router nhánh và mọi mạng bên ngoài đều đi qua R2, thay vì cấu hình nhiều static route, R1 có thể sử dụng default route:

! Trên R1

```ios
ip route 0.0.0.0 0.0.0.0 192.0.2.2
```

R2 vẫn cần có route chiều về mạng LAN A:

! Trên R2

```ios
ip route 10.10.10.0 255.255.255.0 192.0.2.1
```

Cách này phù hợp với mạng stub chỉ có một đường ra.

### 3.2.5. Kiểm tra và xử lý lỗi static route

Sau khi cấu hình, cần kiểm tra interface, next hop, routing table và kết nối hai chiều. Kiểm tra trạng thái interface

```ios
show ip interface brief
```

Interface liên quan phải có địa chỉ đúng và ở trạng thái up/up. Kiểm tra routing table

```ios
show ip route
show ip route static
show ip route 10.20.20.0
```

Cần xác nhận:

- Route có xuất hiện hay không.

- Prefix và subnet mask có đúng không.

- Next hop có đúng không.

- Interface ra có phù hợp không.

- Administrative distance có đúng với thiết kế không.

Kiểm tra next hop

```ios
ping 192.0.2.2
show arp
```

Nếu không ping được next hop, cần kiểm tra địa chỉ interface, subnet mask, trạng thái cổng, VLAN hoặc kết nối vật lý trước khi kiểm tra mạng ở xa. Kiểm tra đường đi

```ios
ping 10.20.20.1
traceroute 10.20.20.10
```

Có thể dùng extended ping với địa chỉ nguồn cụ thể:

```ios
ping 10.20.20.10 source 10.10.10.1
```

Extended ping giúp kiểm tra return path đối với một mạng nguồn cụ thể.

**Lỗi thường gặp**

Sai địa chỉ mạng đích: Route được cấu hình đến một địa chỉ host hoặc một subnet khác với thiết kế. Sai subnet mask: Route có thể bao phủ quá rộng, quá hẹp hoặc không khớp với địa chỉ đích. Sai next hop: Next hop không tồn tại, nằm sai subnet hoặc trỏ về chính router đang cấu hình. Interface ra bị shutdown: Connected route đến next hop biến mất và static route có thể không được cài vào routing table. Thiếu route chiều về: Packet đi đến đích nhưng phản hồi không quay về mạng nguồn. Default route đặt sai hướng: Router gửi lưu lượng ngược về mạng nội bộ hoặc tạo vòng lặp định tuyến. Administrative distance không phù hợp: Floating static route có AD thấp hơn route chính nên được ưu tiên sai. ACL hoặc firewall chặn: Routing table có route đúng nhưng lưu lượng vẫn bị từ chối. VLAN hoặc SVI không hoạt động: Router có route nhưng gateway hoặc mạng lớp 2 phía dưới chưa sẵn sàng.

**Trình tự xử lý lỗi**

1. Kiểm tra IP và subnet mask của các interface.

2. Kiểm tra interface có ở trạng thái up/up.

3. Ping next hop.

4. Kiểm tra static route có trong running-config.

5. Kiểm tra route có được cài trong routing table.

6. Kiểm tra longest prefix match.

7. Kiểm tra route chiều về.

8. Kiểm tra ACL, firewall và NAT.

9. Thực hiện ping và traceroute lại.

10. Cập nhật sơ đồ và nhật ký thay đổi.

Lệnh xóa static route phải sử dụng đầy đủ nội dung của lệnh đã cấu hình:

```ios
no ip route 10.20.20.0 255.255.255.0 192.0.2.2
```

Không nên xóa hoặc thay đổi nhiều route cùng lúc khi chưa xác định ảnh hưởng và phương án khôi phục.

## 3.3. Định tuyến liên VLAN (Inter-VLAN Routing)

VLAN chia mạng chuyển mạch thành các broadcast domain logic riêng. Thiết bị thuộc cùng VLAN có thể trao đổi frame lớp 2 với nhau, nhưng thiết bị thuộc các VLAN khác nhau không thể giao tiếp trực tiếp nếu chưa có chức năng định tuyến lớp 3. Inter-VLAN Routing là quá trình chuyển packet giữa các VLAN thông qua router hoặc switch lớp 3. Mỗi VLAN thường tương ứng với một subnet IP riêng và phải có một địa chỉ gateway. Hai giải pháp phổ biến là Router-on-a-Stick và Layer 3 Switching. Ví dụ:

```ios
VLAN 10: 10.10.10.0/24
VLAN 20: 10.10.20.0/24
```

PC trong VLAN 10 không thể trực tiếp gửi frame Layer 2 đến PC VLAN 20. Packet phải được gửi đến Default Gateway của VLAN 10, được thiết bị Layer 3 định tuyến, sau đó chuyển sang VLAN 20.

### 3.3.1. Nguyên lý hoạt động của Inter-VLAN Routing

Giả sử mạng có hai VLAN:

| VLAN | Subnet | Gateway |
| --- | --- | --- |
| VLAN 10 – TIẾP NHẬN | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 – CHUYÊN MÔN | 192.168.20.0/24 | 192.168.20.1 |

PC-A thuộc VLAN 10 có địa chỉ 192.168.10.10/24. PC-B thuộc VLAN 20 có địa chỉ 192.168.20.10/24. Khi PC-A gửi dữ liệu đến PC-B, PC-A so sánh địa chỉ đích với subnet của mình. Vì

#### 192.168.20.10 không thuộc mạng 192.168.10.0/24, PC-A gửi packet đến default gateway

192.168.10.1. Thiết bị lớp 3 nhận packet, tra bảng định tuyến và nhận thấy mạng 192.168.20.0/24 được kết nối trực tiếp qua gateway của VLAN 20. Packet được chuyển sang VLAN 20 và gửi đến PC-B. Luồng dữ liệu có thể khái quát:

PC-A VLAN 10 ↓ Gateway VLAN 10 ↓ Thiết bị định tuyến lớp 3 ↓ Gateway/Vùng VLAN 20 ↓ PC-B VLAN 20 Địa chỉ IP nguồn và đích vẫn được giữ nguyên trong quá trình định tuyến. Header Ethernet được thay đổi khi packet chuyển từ VLAN 10 sang VLAN 20. Để Inter-VLAN Routing hoạt động, cần bảo đảm:

- Mỗi VLAN có một subnet riêng.

- VLAN đã được tạo trên switch.

- Cổng thiết bị thuộc đúng access VLAN.

- Đường trunk mang đầy đủ VLAN cần thiết.

- Mỗi VLAN có một gateway lớp 3.

- Thiết bị đầu cuối sử dụng đúng default gateway.

- Thiết bị lớp 3 có connected route đến các VLAN.

- ACL hoặc firewall không chặn lưu lượng cần thiết.

### 3.3.2. Router-on-a-Stick

Router-on-a-Stick sử dụng một interface vật lý của router để định tuyến cho nhiều VLAN. Interface vật lý được chia thành nhiều subinterface, mỗi subinterface tương ứng với một VLAN và một subnet. Liên kết giữa switch và router phải hoạt động ở chế độ trunk 802.1Q. Frame đi qua trunk được gắn thẻ VLAN để router xác định subinterface phù hợp.

**Mô hình kết nối**

> *Hình 3.2. Sơ đồ ví dụ Inter-VLAN Routing – Router-on-a-Stick*

Trong mô hình này:

- Cổng nối PC là access port.

- Cổng switch nối router là trunk.

- Interface vật lý của router không gán địa chỉ IP.

- Mỗi subinterface router có một địa chỉ gateway.

- Mỗi subinterface sử dụng encapsulation dot1Q.

**Cấu hình VLAN và access port trên switch**

```ios
vlan 10
```

name TIEP_NHAN

```ios
vlan 20
```

name CHUYEN_MON

```ios
interface range fa0/1-4
switchport mode access
switchport access vlan 10
spanning-tree portfast
interface range fa0/5-8
switchport mode access
switchport access vlan 20
spanning-tree portfast
```

**Cấu hình trunk đến router**

```ios
interface g0/1
description TRUNK_TO_ROUTER
switchport mode trunk
switchport trunk allowed vlan 10,20
no shutdown
```

Cần kiểm tra cổng switch và interface router thực sự được kết nối với nhau. Tên interface có thể khác tùy model thiết bị.

**Cấu hình subinterface trên router**

```ios
interface g0/0
description TRUNK_TO_SWITCH
no ip address
no shutdown
interface g0/0.10
description GATEWAY_VLAN_10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
interface g0/0.20
description GATEWAY_VLAN_20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
```

Số subinterface thường được đặt giống VLAN ID để thuận tiện quản lý, nhưng đây không phải yêu cầu bắt buộc. Lệnh:

```ios
encapsulation dot1Q 10
```

gắn subinterface với VLAN 10. Địa chỉ 192.168.10.1 là default gateway của thiết bị trong

```ios
VLAN 10.
```

Nếu cần sử dụng native VLAN, subinterface tương ứng phải được khai báo:

```ios
interface g0/0.999
encapsulation dot1Q 999 native
```

Native VLAN trên router và switch phải thống nhất. Trong thiết kế cơ bản, không nên dùng VLAN người dùng làm native VLAN.

**Routing table trên router**

Sau khi các subinterface hoạt động, router có connected route:

```ios
C 192.168.10.0/24 is directly connected, GigabitEthernet0/0.10
C 192.168.20.0/24 is directly connected, GigabitEthernet0/0.20
```

Vì cả hai mạng đều là connected route, router có thể chuyển packet giữa VLAN 10 và VLAN 20 mà không cần cấu hình static route.

**Ưu điểm của Router-on-a-Stick**

Router-on-a-Stick có cấu hình dễ hiểu, chi phí thấp và phù hợp với Packet Tracer, phòng lab hoặc mạng nhỏ. Một interface vật lý có thể cung cấp gateway cho nhiều VLAN mà không cần một cổng router riêng cho từng VLAN.

**Hạn chế của Router-on-a-Stick**

Toàn bộ lưu lượng liên VLAN đi qua một interface vật lý và một trunk. Liên kết này có thể trở thành điểm nghẽn khi lưu lượng tăng. Router và trunk cũng tạo thành điểm lỗi đơn. Nếu interface router hoặc trunk bị lỗi, hoạt động định tuyến giữa tất cả VLAN liên quan bị gián đoạn. Khả năng mở rộng phụ thuộc vào hiệu năng router, tốc độ interface và số lượng subinterface. Vì vậy, giải pháp này không phù hợp với hệ thống có nhiều VLAN hoặc lưu lượng liên VLAN lớn.

### 3.3.3. Layer 3 Switching

Layer 3 Switching sử dụng multilayer switch để thực hiện định tuyến giữa các VLAN. Mỗi VLAN được tạo một Switched Virtual Interface (SVI). Địa chỉ IP trên SVI đóng vai trò default gateway cho thiết bị trong VLAN. Multilayer switch chuyển mạch lớp 2 và thực hiện định tuyến lớp 3 trên cùng thiết bị. Lưu lượng liên VLAN thường được xử lý bằng phần cứng, cho hiệu năng cao hơn Router-on-a-Stick.

**Mô hình kết nối**

> *Hình 3.3. Mô hình cơ bản Inter-VLAN Routing bằng Multilayer Switch*

Các access switch vận chuyển lưu lượng VLAN qua trunk đến multilayer switch. Các SVI trên multilayer switch cung cấp gateway và thực hiện định tuyến.

**Cấu hình VLAN và SVI**

```ios
ip routing
vlan 10
```

name TIEP_NHAN

```ios
vlan 20
```

name CHUYEN_MON

```ios
interface vlan 10
description GATEWAY_VLAN_10
ip address 192.168.10.1 255.255.255.0
no shutdown
interface vlan 20
description GATEWAY_VLAN_20
ip address 192.168.20.1 255.255.255.0
no shutdown
```

Lệnh:

```ios
ip routing
```

bật chức năng định tuyến IPv4 trên multilayer switch. Nếu thiếu lệnh này, switch có thể có các SVI nhưng không chuyển packet giữa chúng.

**Cấu hình trunk xuống access switch**

```ios
interface g1/0/1
description TRUNK_TO_ACCESS_SWITCH
switchport mode trunk
switchport trunk allowed vlan 10,20
no shutdown
```

Phía access switch cũng phải được cấu hình trunk với danh sách VLAN thống nhất.

**Điều kiện để SVI hoạt động**

SVI chỉ hoạt động đầy đủ khi:

- VLAN đã tồn tại trong VLAN database.

- SVI không bị shutdown.

- Có ít nhất một cổng access đang hoạt động trong VLAN hoặc trunk đang mang VLAN.

- Trạng thái VLAN và Spanning Tree cho phép lưu lượng.

- Địa chỉ IP trên SVI không bị trùng.

**Kiểm tra:**

```ios
show ip interface brief
show vlan brief
show interfaces trunk
show spanning-tree vlan 10
```

Nếu SVI ở trạng thái up/down, cần kiểm tra VLAN có tồn tại và có cổng lớp 2 đang hoạt động hay không.

**Routing table trên multilayer switch**

Sau khi bật ip routing và các SVI hoạt động, bảng định tuyến có:

```ios
C 192.168.10.0/24 is directly connected, Vlan10
C 192.168.20.0/24 is directly connected, Vlan20
```

Multilayer switch sử dụng các connected route để chuyển packet giữa VLAN.

**Routed port kết nối router biên**

Uplink từ multilayer switch đến router biên có thể được cấu hình thành routed port:

```ios
interface g1/0/24
description UPLINK_TO_EDGE_ROUTER
no switchport
ip address 192.0.2.1 255.255.255.252
no shutdown
```

Lệnh no switchport chuyển cổng từ cổng lớp 2 thành interface lớp 3. Multilayer switch có thể sử dụng static route hoặc OSPF để trao đổi route với router biên. Ví dụ default route:

```ios
ip route 0.0.0.0 0.0.0.0 192.0.2.2
```

**Ưu điểm của Layer 3 Switching**

Layer 3 Switching có hiệu năng cao, phù hợp với mạng nhiều VLAN và lượng lưu lượng liên VLAN lớn. Các SVI được quản lý tập trung và không cần chuyển toàn bộ lưu lượng qua một router bên ngoài. Giải pháp dễ mở rộng hơn, hỗ trợ routed port, static route và giao thức định tuyến động. Multilayer switch cũng có thể áp dụng ACL trên SVI để kiểm soát lưu lượng giữa các vùng.

**Hạn chế của Layer 3 Switching**

Giải pháp yêu cầu switch hỗ trợ lớp 3 và có chi phí cao hơn switch lớp 2. Việc cấu hình VLAN, SVI, STP và routing trên cùng thiết bị đòi hỏi người quản trị hiểu rõ ranh giới giữa lớp 2 và lớp 3. Nếu chỉ sử dụng một multilayer switch làm core, thiết bị này vẫn là điểm lỗi đơn. Hệ thống thực tế có thể cần hai core switch, cơ chế dự phòng gateway và các liên kết dự phòng.

### 3.3.4. So sánh hai giải pháp

| Tiêu chí | Router-on-a-Stick | Layer 3 Switching |
| --- | --- | --- |
| Thiết bị định tuyến | Router ngoài | Multilayer switch |
| Gateway VLAN | Subinterface | SVI |
| Kết nối VLAN | Trunk đến router | Trunk đến core switch |
| Hiệu năng | Phụ thuộc interface và router | Routing bằng phần cứng |
| Khả năng mở rộng | Phù hợp ít VLAN | Phù hợp nhiều VLAN |
| Điểm nghẽn | Một trunk và interface router | Ít hơn trong nội bộ switch |
| Chi phí | Thấp, dễ triển khai lab | Cần switch lớp 3 |
| Cấu hình chính | Subinterface, dot1Q, trunk | VLAN, SVI, ip routing |
| Ứng dụng | Lab, chi nhánh nhỏ | Mạng cơ quan, campus |
| Uplink ra ngoài | Trên router | Routed port đến router biên |

Router-on-a-Stick phù hợp khi số VLAN ít, lưu lượng liên VLAN thấp và đã có router. Layer 3 Switching phù hợp khi mạng có nhiều VLAN, cần hiệu năng cao và khả năng mở rộng. Trong mạng LAN tại xã/phường có quy mô nhỏ, Router-on-a-Stick có thể đáp ứng nếu thiết bị và đường truyền phù hợp. Trong mô hình tập trung có nhiều phòng ban, camera, Wi-Fi, quản trị và các vùng nghiệp vụ, multilayer switch thường thuận tiện và hiệu quả hơn. Việc lựa chọn phải dựa trên:

- Số lượng VLAN.

- Lưu lượng liên VLAN.

- Khả năng dự phòng.

- Thiết bị hiện có.

- Nhu cầu áp dụng ACL.

- Khả năng mở rộng.

- Nhân lực quản trị.

- Chi phí đầu tư và vận hành.

### 3.3.5. Kiểm tra và xử lý lỗi Inter-VLAN Routing

Sau khi cấu hình, cần thực hiện kiểm tra theo từng lớp thay vì chỉ dựa vào một lần ping. Kiểm tra thiết bị đầu cuối Xác nhận IP, subnet mask và default gateway. Ví dụ PC VLAN 10:

```ios
IP address: 192.168.10.10
```

Subnet mask: 255.255.255.0 Default gateway: 192.168.10.1 PC phải ping được gateway của VLAN trước khi kiểm tra kết nối sang VLAN khác. Kiểm tra VLAN và access port

```ios
show vlan brief
show interfaces switchport
```

Cần xác nhận VLAN tồn tại và cổng PC thuộc đúng access VLAN. Kiểm tra trunk

```ios
show interfaces trunk
```

Cần kiểm tra:

- Cổng có hoạt động ở chế độ trunk không.

- VLAN có nằm trong allowed list không.

- Native VLAN có thống nhất không.

- VLAN có đang forwarding hay bị STP chặn không.

Kiểm tra Router-on-a-Stick

```ios
show ip interface brief
show running-config interface g0/0.10
show running-config interface g0/0.20
show ip route connected
```

Cần xác nhận:

- Interface vật lý không bị shutdown.

- Subinterface có đúng VLAN ID.

- Cấu hình encapsulation dot1Q đúng.

- Địa chỉ gateway đúng subnet.

- Connected route đã xuất hiện.

Kiểm tra Layer 3 Switching

```ios
show ip interface brief
show vlan brief
show ip route connected
show running-config | include ip routing
```

Cần xác nhận:

- ip routing đã được bật.

- VLAN tồn tại.

- SVI ở trạng thái up/up.

- Connected route của từng VLAN có trong routing table.

- Trunk mang các VLAN cần thiết.

Kiểm tra chính sách truy cập Nếu gateway và route đều đúng nhưng kết nối vẫn thất bại, cần kiểm tra ACL hoặc firewall:

```ios
show access-lists
show ip interface vlan 10
show ip interface vlan 20
```

Có route không đồng nghĩa lưu lượng được phép đi. ACL có thể từ chối ICMP hoặc dịch vụ cần kiểm tra.

**Lỗi thường gặp**

Sai default gateway: PC thuộc VLAN 10 nhưng sử dụng gateway của VLAN 20. Sai access VLAN: Địa chỉ IP đúng nhưng cổng switch thuộc VLAN khác. VLAN không được phép qua trunk: Thiết bị cùng VLAN chỉ liên lạc được trong phạm vi một switch. Sai encapsulation trên subinterface: Router sử dụng VLAN ID không khớp với VLAN từ switch. Interface vật lý bị shutdown: Toàn bộ subinterface Router-on-a-Stick không hoạt động. Chưa bật ip routing: Multilayer switch có các SVI nhưng không định tuyến giữa chúng. SVI ở trạng thái down: VLAN chưa tồn tại hoặc không có cổng/trunk hoạt động. Trùng địa chỉ gateway: Hai interface lớp 3 sử dụng cùng địa chỉ gây xung đột. Thiếu route ra mạng ngoài: Các VLAN liên lạc nội bộ được nhưng không đến router biên hoặc Internet. ACL chặn lưu lượng: Routing table đúng nhưng packet bị từ chối.

**Trình tự xử lý**

1. Kiểm tra IP, subnet mask và gateway của PC.

2. Ping gateway cùng VLAN.

3. Kiểm tra access VLAN của cổng PC.

4. Kiểm tra VLAN có tồn tại.

5. Kiểm tra trunk và allowed VLAN.

6. Kiểm tra subinterface hoặc SVI.

7. Kiểm tra ip routing.

8. Kiểm tra connected route.

9. Kiểm tra ACL và firewall.

10. Kiểm tra route chiều về.

11. Thực hiện lại toàn bộ test matrix.

**Ma trận kiểm thử tham khảo**

| Mã | Nguồn | Đích | Kết quả mong đợi |
| --- | --- | --- | --- |
| T01 | PC VLAN 10 | Gateway VLAN 10 | Thành công |
| T02 | PC VLAN 20 | Gateway VLAN 20 | Thành công |
| T03 | PC VLAN 10 | PC VLAN 10 trên switch<br>khác | Thành công |
| T04 | PC VLAN 10 | PC VLAN 20 | Thành công nếu không bị chính sách<br>chặn |
| T05 | PC VLAN 10 | Gateway router biên | Thành công nếu đã có route |
| T06 | Wi-Fi khách | VLAN quản trị | Thất bại theo chính sách |

## 3.4. Giao thức định tuyến OSPF

OSPF (Open Shortest Path First) là giao thức định tuyến động thuộc nhóm link-state, được sử dụng để trao đổi thông tin định tuyến trong một hệ thống tự trị. Các router OSPF chia sẻ thông tin về trạng thái liên kết, xây dựng cơ sở dữ liệu topology và sử dụng thuật toán Shortest Path First để lựa chọn đường đi có tổng chi phí thấp nhất. Khác với static route, OSPF có thể tự cập nhật thông tin khi liên kết hoặc topology thay đổi. Vì vậy, OSPF phù hợp với mạng có nhiều router, nhiều subnet hoặc yêu cầu tự động chuyển sang đường khác khi xảy ra sự cố.

### 3.4.1. Router ID, process ID và area

```ios
Router ID
```

Router ID là giá trị 32 bit dùng để định danh duy nhất một router trong miền OSPF. Router ID được biểu diễn theo dạng địa chỉ IPv4, ví dụ:

1.1.1.1 2.2.2.2 Router ID không nhất thiết phải là một địa chỉ đang được sử dụng để chuyển dữ liệu. Tuy nhiên, nó phải duy nhất trong miền OSPF. Hai router sử dụng cùng Router ID có thể làm OSPF hoạt động không ổn định hoặc không trao đổi route đúng. Nên cấu hình Router ID chủ động:

```ios
router ospf 10
router-id 1.1.1.1
```

Nếu không cấu hình, thiết bị có thể lựa chọn Router ID từ địa chỉ loopback hoặc địa chỉ interface đang hoạt động. Việc Router ID phụ thuộc vào interface có thể làm topology khó dự đoán khi interface thay đổi. Sau khi thay đổi Router ID, tiến trình OSPF có thể cần được khởi động lại:

clear ip ospf process Thao tác này làm gián đoạn adjacency và route OSPF nên chỉ thực hiện có kiểm soát.

**Process ID**

Process ID là số nhận diện tiến trình OSPF trên một thiết bị Cisco. Ví dụ:

```ios
router ospf 10
```

Số 10 là process ID. Process ID chỉ có ý nghĩa cục bộ trên từng router. Hai router có thể sử dụng process ID khác nhau nhưng vẫn hình thành OSPF neighbor nếu các tham số quan trọng khác tương thích. Ví dụ:

```ios
R1: router ospf 10
R2: router ospf 20
```

R1 và R2 vẫn có thể trở thành neighbor. Không nên nhầm process ID với area ID hoặc

```ios
Router ID.
```

**Area**

Area là khu vực logic dùng để chia miền OSPF thành các phần nhỏ hơn. Việc chia area giúp giảm kích thước cơ sở dữ liệu trạng thái liên kết, giới hạn phạm vi tính toán SPF và giảm lưu lượng cập nhật. Area 0 là backbone area. Trong thiết kế OSPF nhiều vùng, các area khác phải kết nối hợp lý với area 0. Trong mạng nhỏ hoặc bài thực hành cơ bản, tất cả interface OSPF thường thuộc area 0:

```ios
network 192.0.2.0 0.0.0.3 area 0
```

Area ID có thể được biểu diễn dưới dạng số:

```ios
area 0
area 1
```

hoặc dạng tương tự địa chỉ IPv4:

```ios
area 0.0.0.0
area 0.0.0.1
```

Trong chương này, người học tập trung vào OSPF đơn vùng với area 0.

### 3.4.2. Neighbor, adjacency và các gói tin OSPF

**Neighbor**

OSPF neighbor là router OSPF khác được phát hiện trên một liên kết chung. Các router gửi và nhận Hello packet để tìm neighbor và duy trì quan hệ láng giềng. Kiểm tra neighbor bằng:

```ios
show ip ospf neighbor
```

Hai router cùng kết nối vật lý chưa chắc đã trở thành OSPF neighbor. Các tham số quan trọng phải tương thích, chẳng hạn:

- Area ID.

- Subnet và subnet mask trong một số loại mạng.

- Hello timer và Dead timer.

- Phương thức và thông tin xác thực.

- Network type.

- Stub flag.

- MTU trong quá trình trao đổi cơ sở dữ liệu.

- Router ID phải duy nhất.

**Adjacency**

Adjacency là quan hệ OSPF đầy đủ, trong đó hai router đồng bộ cơ sở dữ liệu trạng thái liên kết. Không phải mọi neighbor đều nhất thiết hình thành full adjacency, đặc biệt trên mạng multi-access có DR và BDR. Trạng thái FULL cho biết hai router đã hoàn tất quá trình trao đổi cơ sở dữ liệu cần thiết:

Neighbor ID State

#### 2.2.2.2 FULL/-

Trên liên kết point-to-point, các router thường hình thành full adjacency trực tiếp. Trên mạng broadcast Ethernet, router DROTHER có thể chỉ đạt trạng thái 2-WAY với một DROTHER khác; đây có thể là hoạt động bình thường.

**Hello packet**

Hello packet được sử dụng để:

- Phát hiện router OSPF khác.

- Thiết lập quan hệ neighbor.

- Duy trì neighbor.

- Trao đổi một số tham số OSPF.

- Tham gia bầu chọn DR và BDR.

Nếu router không nhận được Hello từ neighbor trong khoảng Dead interval, quan hệ neighbor bị loại bỏ và OSPF tính toán lại topology. Hello timer và Dead timer phải tương thích giữa các router trên cùng liên kết. Nếu timer không khớp, neighbor thường không hình thành.

**Các loại gói tin OSPF**

OSPF sử dụng năm loại packet chính:

| Loại | Tên | Chức năng |
| --- | --- | --- |
| 1 | Hello | Phát hiện và duy trì neighbor |
| 2 | Database Description | Tóm tắt nội dung LSDB |
| 3 | Link-State Request | Yêu cầu LSA còn thiếu hoặc mới hơn |
| 4 | Link-State Update | Gửi LSA |
| 5 | Link-State Acknowledgment | Xác nhận đã nhận LSA |

Người học không cần ghi nhớ toàn bộ cấu trúc packet, nhưng cần hiểu chúng hỗ trợ quá trình phát hiện neighbor, đồng bộ LSDB và cập nhật topology.

### 3.4.3. Các trạng thái hình thành OSPF adjacency

Quá trình hình thành adjacency diễn ra qua nhiều trạng thái:

| Trạng thái | Ý nghĩa |
| --- | --- |
| Down | Chưa nhận Hello từ neighbor |
| Init | Đã nhận Hello nhưng chưa thấy Router ID của mình trong Hello |

| Trạng thái | Ý nghĩa |
| --- | --- |
| 2-Way | Hai router đã nhận biết hai chiều |
| ExStart | Bắt đầu thương lượng quá trình trao đổi cơ sở dữ liệu |
| Exchange | Trao đổi Database Description |
| Loading | Yêu cầu và nhận các LSA còn thiếu |
| Full | LSDB đã được đồng bộ cần thiết |

Nếu neighbor dừng ở trạng thái INIT, có thể tồn tại lỗi truyền thông một chiều hoặc vấn đề với multicast. Nếu neighbor dừng ở EXSTART hoặc EXCHANGE, cần kiểm tra MTU, network type, Router ID và khả năng trao đổi packet. Nếu không thấy neighbor, cần kiểm tra interface, IP, subnet, area, passive interface, timer và authentication. Trạng thái 2-WAY không phải lúc nào cũng là lỗi. Trên mạng Ethernet broadcast, các router DROTHER có thể duy trì trạng thái 2-WAY với nhau và hình thành FULL adjacency với DR hoặc BDR.

### 3.4.4. LSA, LSDB và thuật toán SPF

**Link-State Advertisement**

LSA (Link-State Advertisement) là thông tin mô tả trạng thái liên kết, mạng và khả năng tiếp cận do router OSPF quảng bá. LSA có thể chứa thông tin về:

- Router và interface.

- Các liên kết đến router khác.

- Mạng kết nối.

- Cost của liên kết.

- Route giữa các area.

- Route bên ngoài được đưa vào OSPF.

Khi topology thay đổi, router tạo hoặc cập nhật LSA và flood thông tin này trong phạm vi phù hợp. Các router nhận LSA, cập nhật LSDB và có thể chạy lại thuật toán SPF.

**Link-State Database**

LSDB (Link-State Database) là cơ sở dữ liệu trạng thái liên kết. LSDB chứa thông tin topology mà router biết trong một area. Các router OSPF trong cùng area cần có LSDB nhất quán. Từ LSDB, mỗi router tự xây dựng cây đường đi ngắn nhất với chính nó làm gốc. Kiểm tra LSDB:

```ios
show ip ospf database
```

LSDB không giống routing table:

- LSDB mô tả topology và các LSA.

- Routing table chứa các route tốt nhất được lựa chọn.

- Neighbor table chứa các router láng giềng.

- Forwarding table phục vụ chuyển packet thực tế.

**Thuật toán SPF**

OSPF sử dụng thuật toán Shortest Path First, còn gọi là thuật toán Dijkstra, để tính đường đi có tổng cost thấp nhất. Quá trình khái quát:

1. Router nhận LSA.

2. Router cập nhật LSDB.

3. Router chạy thuật toán SPF.

4. Router xây dựng cây đường đi ngắn nhất.

5. Route tốt nhất được đưa vào routing table.

6. Forwarding table được cập nhật để chuyển packet.

Khi topology thay đổi, OSPF có thể chạy lại SPF và chọn đường mới. Điều này giúp hệ thống tự thích nghi mà không cần người quản trị chỉnh từng static route.

### 3.4.5. OSPF cost và lựa chọn đường đi

OSPF sử dụng cost làm metric. Đường có tổng cost thấp hơn được ưu tiên. Cost thường liên quan đến bandwidth tham chiếu và bandwidth của interface:

OSPF Cost=Interface BandwidthReference Bandwidth Giá trị cụ thể phụ thuộc nền tảng và cấu hình. Với các đường truyền tốc độ cao, cần xem xét điều chỉnh reference bandwidth để OSPF phân biệt đúng các loại liên kết. Có thể đặt cost trực tiếp:

```ios
interface g0/0
ip ospf cost 10
```

Lệnh này thay đổi OSPF cost nhưng không làm thay đổi tốc độ vật lý của interface. Có thể cấu hình reference bandwidth:

```ios
router ospf 10
```

auto-cost reference-bandwidth 10000 Nếu thay đổi reference bandwidth, nên cấu hình thống nhất trên các router trong miền OSPF để việc tính cost dễ dự đoán. Ví dụ có hai đường từ R1 đến mạng đích:

- R1 → R2 → R4 có tổng cost 20.

- R1 → R3 → R4 có tổng cost 30.

OSPF chọn đường qua R2 vì tổng cost thấp hơn. Nếu hai đường có cost bằng nhau và thiết bị hỗ trợ, OSPF có thể cài nhiều route equal-cost để chia sẻ lưu lượng.

### 3.4.6. DR, BDR và loại mạng OSPF

**Designated Router và Backup Designated Router**

Trên mạng multi-access broadcast như Ethernet, nếu mọi router đều hình thành full adjacency với nhau, số lượng quan hệ và lưu lượng trao đổi sẽ tăng nhanh. OSPF sử dụng:

- DR – Designated Router: router đại diện cho segment.

- BDR – Backup Designated Router: router dự phòng cho DR.

- DROTHER: các router còn lại.

Các router DROTHER hình thành full adjacency với DR và BDR. Giữa hai DROTHER có thể chỉ duy trì trạng thái 2-WAY. DR và BDR được bầu chọn dựa trên OSPF interface priority và Router ID. Priority cao hơn được ưu tiên; nếu priority bằng nhau, Router ID cao hơn được ưu tiên. Có thể cấu hình:

```ios
interface g0/0
ip ospf priority 100
```

Giá trị priority bằng 0 làm router không tham gia bầu chọn DR/BDR trên interface đó. Việc DR/BDR đã được bầu không nhất thiết thay đổi ngay khi xuất hiện router có priority cao hơn. Muốn thay đổi có thể phải khởi động lại adjacency hoặc tiến trình, việc này có thể gây gián đoạn và không nên thực hiện tùy tiện.

```ios
Network type
```

OSPF network type ảnh hưởng đến:

- Cách phát hiện neighbor.

- Việc bầu DR/BDR.

- Hello/Dead timer.

- Cách hình thành adjacency.

Một số loại thường gặp:

- Broadcast.

- Point-to-point.

- Non-broadcast.

- Point-to-multipoint.

Trong Packet Tracer và mạng Ethernet thông thường, interface thường sử dụng loại broadcast. Trên liên kết chỉ có hai router, có thể cấu hình point-to-point nếu thiết kế và nền tảng phù hợp.

**Kiểm tra:**

```ios
show ip ospf interface
```

Hai đầu liên kết cần có network type tương thích để hình thành adjacency ổn định.

### 3.4.7. Passive interface và quảng bá mạng

Passive interface ngăn OSPF gửi Hello và hình thành neighbor trên interface nhưng vẫn cho phép mạng connected của interface được quảng bá nếu interface đó thuộc tiến trình OSPF. Trong mạng người dùng không có router OSPF khác, không cần gửi Hello. Do đó, nên đặt các SVI người dùng ở trạng thái passive. Cấu hình khuyến nghị:

```ios
router ospf 10
passive-interface default
no passive-interface g1/0/24
```

Lệnh passive-interface default đặt tất cả interface ở trạng thái passive. Lệnh no passive-interface được sử dụng trên uplink cần hình thành adjacency. Ví dụ trên multilayer switch:

```ios
router ospf 10
router-id 1.1.1.1
passive-interface default
no passive-interface g1/0/24
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
network 192.0.2.0 0.0.0.3 area 0
```

VLAN 10 và VLAN 20 được quảng bá nhưng không gửi Hello đến máy người dùng. Chỉ interface G1/0/24 hình thành neighbor với router biên. OSPF cũng có thể được kích hoạt trực tiếp trên interface:

```ios
interface g1/0/24
ip ospf 10 area 0
```

Cách này giảm nguy cơ nhập sai wildcard mask.

### 3.4.8. Quảng bá default route

Router biên thường có default route đến ISP:

```ios
ip route 0.0.0.0 0.0.0.0 198.51.100.1
```

Để các router nội bộ học default route qua OSPF, cấu hình:

```ios
router ospf 10
```

default-information originate Theo hành vi thông thường, router chỉ quảng bá default route khi nó đã có default route trong routing table. Có thể dùng:

default-information originate always để luôn quảng bá default route, kể cả khi route mặc định không tồn tại. Tuy nhiên, sử dụng always phải được cân nhắc vì router nội bộ có thể tiếp tục gửi lưu lượng đến router biên khi router biên đã mất đường ra ISP. Trên router nội bộ, default route có thể xuất hiện:

O*E2 0.0.0.0/0 via 192.0.2.2

### 3.4.9. Các bảng thông tin OSPF

OSPF duy trì nhiều nhóm thông tin khác nhau:

| Thành phần | Nội dung | Lệnh kiểm tra |
| --- | --- | --- |
| Neighbor table | Các router láng giềng | show ip ospf neighbor |
| LSDB | Thông tin trạng thái liên kết | show ip ospf database |
| Routing table | Route tốt nhất | show ip route ospf |
| Interface information | Area, cost, timer, network type | show ip ospf interface |
| Process information | Router ID, area, process | show ip protocols |

Các bảng có quan hệ nhưng không giống nhau. Một neighbor đạt FULL không có nghĩa mọi route cần thiết đã xuất hiện. Ngược lại, có route OSPF cũ trong thời gian ngắn không bảo đảm adjacency hiện vẫn hoạt động. Khi kiểm tra, cần thực hiện theo chuỗi:

```ios
Interface → Neighbor → LSDB → Routing table → Forwarding
```

### 3.4.10. Kiểm tra và xử lý lỗi OSPF

Các lệnh cơ bản:

```ios
show ip ospf neighbor
show ip ospf interface brief
show ip ospf interface
show ip ospf database
show ip route ospf
show ip protocols
```

Nếu neighbor không hình thành, kiểm tra:

1. Interface có up/up không.

2. Hai đầu có cùng subnet không.

3. OSPF có được kích hoạt trên interface không.

4. Interface có bị passive không.

5. Area có thống nhất không.

6. Hello và Dead timer có khớp không.

7. Authentication có khớp không.

8. Network type có tương thích không.

9. Router ID có bị trùng không.

10. ACL hoặc firewall có chặn OSPF không.

Nếu neighbor dừng ở EXSTART/EXCHANGE, kiểm tra thêm MTU và khả năng trao đổi Database Description. Nếu neighbor đạt FULL nhưng không có route, kiểm tra:

- Network statement hoặc cấu hình ip ospf area.

- Prefix có được quảng bá không.

- Route đã tồn tại dưới dạng connected hoặc route tốt hơn chưa.

- Administrative distance.

- LSA có xuất hiện trong LSDB không.

- Route có bị lọc hoặc tổng hợp sai không.

Nếu có route nhưng kết nối thất bại, kiểm tra tiếp:

- Route chiều về.

- ACL hoặc firewall.

- NAT.

- Gateway của máy đích.

- VLAN, trunk và SVI.

- Dịch vụ trên máy đích.

### 3.4.11. Ví dụ OSPF đơn vùng

Mô hình gồm multilayer switch CORE và router R-EDGE kết nối qua mạng 192.0.2.0/30. Địa chỉ:

| Thiết bị | Interface | Địa chỉ |
| --- | --- | --- |
| CORE | VLAN 10 | 10.10.10.1/24 |
| CORE | VLAN 20 | 10.10.20.1/24 |
| CORE | G1/0/24 | 192.0.2.1/30 |
| R-EDGE | G0/0 | 192.0.2.2/30 |
| R-EDGE | G0/1 | 198.51.100.2/30 |
| ISP | G0/0 | 198.51.100.1/30 |

> *Hình 3.4. Sơ đồ OSPF đơn vùng – Area 0*

Cấu hình trên CORE:

```ios
router ospf 10
router-id 1.1.1.1
passive-interface default
no passive-interface g1/0/24
network 10.10.10.0 0.0.0.255 area 0
network 10.10.20.0 0.0.0.255 area 0
network 192.0.2.0 0.0.0.3 area 0
```

Cấu hình trên R-EDGE:

```ios
router ospf 10
router-id 2.2.2.2
passive-interface default
no passive-interface g0/0
network 192.0.2.0 0.0.0.3 area 0
```

Default route và quảng bá trên R-EDGE:

```ios
ip route 0.0.0.0 0.0.0.0 198.51.100.1
router ospf 10
```

default-information originate

**Kết quả mong đợi:**

- CORE và R-EDGE đạt trạng thái neighbor FULL.

- R-EDGE học mạng VLAN 10 và VLAN 20 qua OSPF.

- CORE học default route O*E2.

- Client sử dụng default route để chuyển lưu lượng ra R-EDGE.

- PAT được thực hiện tại R-EDGE nếu đã cấu hình NAT.

## 3.5. Network Address Translation – NAT

NAT (Network Address Translation) là cơ chế thay đổi thông tin địa chỉ IP khi gói tin đi qua router hoặc firewall. NAT thường được triển khai tại thiết bị biên để cho phép các thiết bị sử dụng địa chỉ IP riêng truy cập mạng bên ngoài thông qua một hoặc nhiều địa chỉ IP công cộng. NAT giúp tiết kiệm địa chỉ IPv4, che giấu cấu trúc địa chỉ nội bộ và hỗ trợ công bố dịch vụ ra bên ngoài. Tuy nhiên, NAT không thay thế firewall và không tự tạo thành một chính sách bảo mật hoàn chỉnh. Ba hình thức cơ bản gồm Static NAT, Dynamic NAT và PAT.

NAT thường được triển khai trên router biên giữa:

> *Hình 3.5. Mô hình NAT giữa Inside Network và Outside Network*

Một ứng dụng phổ biến là cho phép các thiết bị sử dụng địa chỉ IPv4 private truy cập mạng bên ngoài thông qua địa chỉ IPv4 được sử dụng ở phía outside.

### 3.6.1. Nguyên lý hoạt động và thuật ngữ NAT

Khi một thiết bị nội bộ gửi gói tin ra bên ngoài, router NAT kiểm tra địa chỉ nguồn, chính sách chọn lưu lượng và interface mà gói tin đi qua. Nếu gói tin phù hợp, router tạo hoặc sử dụng một bản ghi dịch địa chỉ. Luồng xử lý cơ bản:

Máy nội bộ → Router/Firewall NAT → Mạng ngoài Ví dụ:

PC: 10.10.10.10

```ios
Router WAN: 198.51.100.2
```

Server: 203.0.113.10 Trước khi NAT:

IP nguồn: 10.10.10.10 IP đích: 203.0.113.10 Sau khi NAT/PAT tại router biên:

IP nguồn: 198.51.100.2 IP đích: 203.0.113.10 Khi server phản hồi, router tra bảng NAT, khôi phục địa chỉ nội bộ và chuyển packet đến 10.10.10.10.

**Các thuật ngữ địa chỉ NAT**

| Thuật ngữ | Ý nghĩa |
| --- | --- |
| Inside local | Địa chỉ của thiết bị nội bộ trước khi được dịch |
| Inside global | Địa chỉ đại diện cho thiết bị nội bộ trên mạng bên ngoài |
| Outside local | Địa chỉ thiết bị bên ngoài theo cách nhìn từ mạng trong |

| Thuật ngữ | Ý nghĩa |
| --- | --- |
| Outside global | Địa chỉ thực của thiết bị bên ngoài |

Trong mô hình thông thường:

Inside local: 10.10.10.10 Inside global: 198.51.100.2 Outside global: 203.0.113.10 Trong nhiều tình huống cơ bản, outside local và outside global có cùng giá trị vì router không dịch địa chỉ của thiết bị bên ngoài.

**Inside và outside interface**

Router cần biết interface nào hướng vào mạng nội bộ và interface nào hướng ra mạng ngoài.

```ios
interface g0/0
description KET_NOI_MANG_NOI_BO
ip nat inside
interface g0/1
description KET_NOI_ISP
ip nat outside
```

NAT inside và outside mô tả vai trò của interface, không chỉ dựa vào tên hoặc số cổng. Nếu cấu hình đảo hai vai trò này, NAT có thể không tạo translation.

### 3.6.2. Static NAT

Static NAT tạo ánh xạ cố định một–một giữa một địa chỉ inside local và một địa chỉ inside global. Bản ghi được xác định trước và không phụ thuộc vào việc thiết bị nội bộ đã tạo lưu lượng hay chưa. Ví dụ:

#### 10.10.10.100 ↔ 198.51.100.10

Cấu hình:

```ios
ip nat inside source static 10.10.10.100 198.51.100.10
```

Khi máy chủ nội bộ 10.10.10.100 gửi lưu lượng ra ngoài, địa chỉ nguồn được dịch thành

#### 198.51.100.10. Khi lưu lượng từ bên ngoài được gửi đến 198.51.100.10, router có thể dịch

địa chỉ đích thành 10.10.10.100. Static NAT phù hợp với:

- Máy chủ cần địa chỉ đại diện cố định.

- Dịch vụ phải được truy cập từ bên ngoài.

- Thiết bị hoặc hệ thống yêu cầu ánh xạ ổn định.

- Kết nối giữa hai vùng có địa chỉ chồng lấn trong một số thiết kế.

Ưu điểm của Static NAT là ánh xạ rõ ràng, ổn định và dễ dự đoán. Hạn chế là mỗi thiết bị cần một địa chỉ global riêng, làm tăng nhu cầu sử dụng địa chỉ IPv4. Static NAT không tự giới hạn cổng dịch vụ. Nếu công bố máy chủ ra Internet, cần kết hợp ACL hoặc firewall stateful để chỉ cho phép đúng nguồn, đích, giao thức và cổng cần thiết. Ví dụ, nếu chỉ muốn công bố dịch vụ HTTPS, có thể sử dụng Static PAT thay vì ánh xạ toàn bộ địa chỉ:

```ios
ip nat inside source static tcp 10.10.10.100 443 198.51.100.10 443
```

Cấu hình này chỉ ánh xạ TCP port 443. Việc triển khai thực tế vẫn cần firewall và các biện pháp bảo vệ máy chủ.

### 3.6.3. Dynamic NAT

Dynamic NAT tạo ánh xạ tạm thời giữa địa chỉ inside local và một địa chỉ trong NAT pool. Khi thiết bị nội bộ phát sinh lưu lượng, router chọn một địa chỉ global còn trống trong pool và tạo translation. Ví dụ NAT pool:

#### 198.51.100.10 – 198.51.100.14

Nếu máy 10.10.10.10 gửi lưu lượng trước, router có thể cấp 198.51.100.10. Máy tiếp theo có thể được cấp 198.51.100.11. Ánh xạ chỉ tồn tại trong một khoảng thời gian hoặc khi phiên còn hoạt động. Khi translation hết hạn, địa chỉ global được trả về pool để sử dụng cho thiết bị khác. Cấu hình minh họa:

```ios
access-list 10 permit 10.10.10.0 0.0.0.255
ip nat pool PUBLIC_POOL 198.51.100.10 198.51.100.14 netmask 255.255.255.248
ip nat inside source list 10 pool PUBLIC_POOL
```

Trong đó:

- ACL 10 chọn subnet nguồn được phép NAT.

- PUBLIC_POOL xác định dải địa chỉ global.

- Lệnh ip nat inside source liên kết ACL với NAT pool.

Dynamic NAT ở mức nguyên lý là quan hệ nhiều–nhiều có giới hạn bởi số lượng địa chỉ trong pool. Tại một thời điểm, mỗi thiết bị đang sử dụng translation cần một địa chỉ global riêng. Nếu pool có 5 địa chỉ nhưng 10 thiết bị cùng cần NAT, chỉ một số thiết bị có thể tạo translation. Các thiết bị còn lại phải chờ địa chỉ được giải phóng. Dynamic NAT phù hợp khi tổ chức có một nhóm địa chỉ global và cần cấp phát tạm thời cho các thiết bị nội bộ. Trong thực tế, PAT phổ biến hơn vì nhiều thiết bị có thể dùng chung một địa chỉ global.

### 3.6.4. PAT – Port Address Translation

PAT, còn gọi là NAT Overload, cho phép nhiều thiết bị nội bộ dùng chung một địa chỉ global. Router phân biệt các phiên bằng địa chỉ IP kết hợp số cổng TCP hoặc UDP.

> *Hình 3.6. Mô hình PAT cơ bản cho nhiều thiết bị sử dụng chung một địa chỉ IP*

Đây là cơ chế phù hợp với mô hình nhiều máy trong mạng LAN cùng truy cập mạng bên ngoài.

Ví dụ:

| Thiết bị nội bộ | Địa chỉ và cổng trước PAT | Địa chỉ và cổng sau PAT |
| --- | --- | --- |
| PC-A | 10.10.10.10:49152 | 198.51.100.2:30001 |
| PC-B | 10.10.20.10:49152 | 198.51.100.2:30002 |
| PC-C | 10.10.10.20:50000 | 198.51.100.2:30003 |

Ba máy cùng sử dụng địa chỉ global 198.51.100.2, nhưng mỗi phiên được nhận diện bằng cổng khác nhau. PAT là giải pháp phổ biến để cho người dùng trong mạng LAN truy cập Internet vì:

- Tiết kiệm địa chỉ IPv4.

- Nhiều thiết bị dùng chung một địa chỉ WAN.

- Phù hợp với các kết nối do mạng trong khởi tạo.

- Dễ triển khai trên router biên.

**Cấu hình PAT bằng địa chỉ interface**

Giả sử mạng nội bộ gồm:

```ios
VLAN 10: 10.10.10.0/24
VLAN 20: 10.10.20.0/24
```

Cấu hình ACL chọn lưu lượng:

```ios
access-list 10 permit 10.10.10.0 0.0.0.255
access-list 10 permit 10.10.20.0 0.0.0.255
```

Đánh dấu interface:

```ios
interface g0/0
description KET_NOI_CORE
ip nat inside
interface g0/1
description KET_NOI_ISP
ip nat outside
```

Cấu hình PAT:

```ios
ip nat inside source list 10 interface g0/1 overload
```

Từ khóa overload cho phép nhiều địa chỉ inside local dùng chung địa chỉ IP của interface G0/1.

**Cấu hình PAT bằng NAT pool**

PAT cũng có thể sử dụng một pool:

```ios
ip nat pool PUBLIC_POOL 198.51.100.10 198.51.100.14 netmask 255.255.255.248
ip nat inside source list 10 pool PUBLIC_POOL overload
```

Cách này cho phép nhiều thiết bị dùng chung một nhóm địa chỉ global, vẫn phân biệt các phiên bằng cổng.

### 3.6.5. So sánh Static NAT, Dynamic NAT và PAT

| Tiêu chí | Static NAT | Dynamic NAT | PAT |
| --- | --- | --- | --- |
| Kiểu ánh xạ | Một–một cố định | Ánh xạ tạm thời từ<br>pool | Nhiều–một hoặc<br>nhiều–một nhóm |
| Địa chỉ global | Một địa chỉ cho một<br>thiết bị | Cấp từ pool | Nhiều thiết bị dùng chung |
| Sử dụng cổng để<br>phân biệt | Không bắt buộc | Không | Có |
| Thời gian tồn tại | Cố định theo cấu hình | Theo translation | Theo phiên |
| Tiết kiệm IPv4 | Thấp | Trung bình | Cao |
| Ứng dụng | Máy chủ, dịch vụ cố<br>định | Cấp địa chỉ tạm thời | Người dùng truy cập<br>Internet |
| Hạn chế chính | Tốn địa chỉ global | Có thể hết NAT<br>pool | Phụ thuộc bảng phiên và<br>cổng |

Có thể ghi nhớ:

- Static NAT: một địa chỉ nội bộ có một địa chỉ đại diện cố định.

- Dynamic NAT: địa chỉ đại diện được cấp tạm thời từ một pool.

- PAT: nhiều thiết bị dùng chung địa chỉ đại diện và được phân biệt bằng cổng.

### 3.6.6. Đường đi của gói tin qua PAT

Giả sử PC-A 10.10.10.10 truy cập server 203.0.113.10.

**Gói tin đi ra**

PC-A tạo packet:

Nguồn: 10.10.10.10:49152 Đích: 203.0.113.10:443 Router biên nhận packet qua interface inside. ACL NAT khớp với subnet 10.10.10.0/24. Router tạo translation:

10.10.10.10:49152 → 198.51.100.2:30001 Packet được chuyển ra ngoài:

Nguồn: 198.51.100.2:30001 Đích: 203.0.113.10:443

**Gói tin phản hồi**

Server phản hồi:

Nguồn: 203.0.113.10:443 Đích: 198.51.100.2:30001 Router tra bảng NAT, xác định translation tương ứng và chuyển packet vào mạng trong:

Nguồn: 203.0.113.10:443 Đích: 10.10.10.10:49152 Nếu translation không tồn tại hoặc đã hết hạn, router không biết thiết bị nội bộ nào phải nhận packet. PAT hỗ trợ tốt các phiên do mạng trong khởi tạo. Muốn cho bên ngoài chủ động truy cập một dịch vụ nội bộ, cần Static NAT hoặc Static PAT và chính sách firewall phù hợp.

### 3.6.7. ACL dùng cho NAT

ACL trong cấu hình NAT được sử dụng để chọn địa chỉ nguồn cần dịch. Ví dụ:

```ios
access-list 10 permit 10.10.10.0 0.0.0.255
access-list 10 permit 10.10.20.0 0.0.0.255
```

ACL này trả lời câu hỏi:

Địa chỉ nguồn nào thuộc phạm vi được NAT? ACL dùng chọn lưu lượng NAT không tự trở thành ACL lọc gói trên interface. Nó chỉ tham gia vào điều kiện tạo translation. Nếu ACL thiếu subnet VLAN 10, thiết bị VLAN 10 không được NAT dù routing table và default route đều đúng. Đây là lỗi phổ biến khi một VLAN truy cập Internet được nhưng VLAN khác không hoạt động.

**Kiểm tra:**

```ios
show access-lists 10
show running-config | include ip nat
```

### 3.6.8. Điều kiện để NAT hoạt động

Để NAT/PAT hoạt động, cần bảo đảm đồng thời:

1. Máy nguồn có IP, subnet mask và gateway đúng.

2. Router có route đến mạng nguồn.

3. Router có route đến mạng đích hoặc default route.

4. Interface inside và outside được xác định đúng.

5. ACL NAT khớp với địa chỉ nguồn.

6. NAT rule được cấu hình đúng.

7. Interface WAN có địa chỉ hợp lệ.

8. Có lưu lượng thực sự đi từ inside sang outside.

9. Đường về đến địa chỉ global hoạt động.

10. ACL hoặc firewall không chặn lưu lượng.

Nếu thiếu một trong các điều kiện trên, translation có thể không được tạo hoặc packet phản hồi không quay về máy nguồn.

### 3.6.9. Kiểm tra NAT/PAT

Kiểm tra bảng translation:

```ios
show ip nat translations
```

Ví dụ output:

Pro Inside global Inside local Outside local Outside global tcp 198.51.100.2:30001 10.10.10.10:49152 203.0.113.10:443 203.0.113.10:443 Kiểm tra thống kê:

```ios
show ip nat statistics
```

Thông tin cần quan sát:

- Số translation đang hoạt động.

- Inside interface.

- Outside interface.

- Số lần hit và miss.

- NAT pool nếu có.

- Rule đang được sử dụng.

Kiểm tra cấu hình:

```ios
show running-config | include ip nat
show running-config interface g0/0
show running-config interface g0/1
show access-lists
```

Tạo lưu lượng thử:

```ios
ping 203.0.113.10
traceroute 203.0.113.10
```

Sau khi tạo traffic, kiểm tra lại bảng translation. Có thể xóa translation trong môi trường lab:

clear ip nat translation * Không nên xóa toàn bộ translation trên hệ thống đang vận hành nếu chưa đánh giá ảnh hưởng, vì các phiên hiện tại có thể bị gián đoạn.

### 3.6.10. Lỗi thường gặp và trình tự xử lý

**ACL NAT không khớp địa chỉ nguồn**

Ví dụ ACL chỉ có:

```ios
access-list 10 permit 10.10.20.0 0.0.0.255
```

VLAN 20 hoạt động nhưng VLAN 10 không có translation. Cần bổ sung:

```ios
access-list 10 permit 10.10.10.0 0.0.0.255
```

**Đảo interface inside và outside**

Nếu interface nối mạng nội bộ được cấu hình ip nat outside hoặc interface WAN được cấu hình ip nat inside, translation có thể không hình thành.

**Kiểm tra:**

```ios
show ip nat statistics
show running-config interface g0/0
show running-config interface g0/1
```

**Thiếu default route**

Router có NAT rule nhưng không có route đến mạng ngoài:

```ios
show ip route 0.0.0.0
```

Nếu thiếu, cấu hình theo topology:

```ios
ip route 0.0.0.0 0.0.0.0 198.51.100.1
```

**Thiếu route đến mạng inside**

Router biên phải có route đến các subnet nội bộ. Route có thể là connected, static hoặc OSPF.

```ios
show ip route 10.10.10.0
show ip route 10.10.20.0
```

**Dynamic NAT pool đã hết địa chỉ**

Khi tất cả địa chỉ trong pool đang được sử dụng, thiết bị mới không thể tạo translation. Kiểm tra pool và thống kê NAT, sau đó đánh giá nhu cầu mở rộng pool hoặc chuyển sang PAT.

**Static NAT trùng với địa chỉ khác**

Địa chỉ inside global không được sử dụng đồng thời bởi interface hoặc ánh xạ khác nếu nền tảng không cho phép. Cần kiểm tra toàn bộ cấu hình NAT và kế hoạch địa chỉ.

**Có translation nhưng dịch vụ vẫn không hoạt động**

Nếu NAT translation đã xuất hiện, cần tiếp tục kiểm tra:

- Route chiều về.

- ACL hoặc firewall.

- Trạng thái dịch vụ trên server.

- Cổng TCP/UDP.

- Gateway của server.

- Chính sách tại ISP hoặc thiết bị trung gian.

**Trình tự xử lý**

1. Kiểm tra IP và gateway của máy nguồn.

2. Ping gateway.

3. Kiểm tra route đến mạng nguồn.

4. Kiểm tra default route hoặc route đến đích.

5. Kiểm tra inside/outside interface.

6. Kiểm tra ACL chọn NAT.

7. Kiểm tra NAT rule.

8. Tạo traffic từ đúng máy nguồn.

9. Kiểm tra translation và statistics.

10. Kiểm tra return path, ACL, firewall và dịch vụ.

### 3.6.11. Yêu cầu an toàn khi sử dụng NAT

NAT làm thay đổi địa chỉ nhưng không thay thế cơ chế kiểm soát truy cập. PAT thường chỉ tạo translation khi mạng trong khởi tạo phiên, nhưng không nên xem đây là biện pháp bảo vệ duy nhất. Khi công bố máy chủ bằng Static NAT hoặc Static PAT, cần:

- Chỉ mở đúng dịch vụ cần thiết.

- Sử dụng firewall stateful hoặc ACL phù hợp.

- Giới hạn nguồn truy cập khi có thể.

- Không công bố giao diện quản trị thiết bị.

- Ghi nhật ký các kết nối quan trọng.

- Cập nhật và bảo vệ máy chủ nội bộ.

- Theo dõi NAT translation và sự kiện bất thường.

- Rà soát và xóa mapping không còn sử dụng.

Không nên cấu hình Static NAT cho toàn bộ thiết bị chỉ vì thuận tiện. Việc đưa một thiết bị ra ngoài làm tăng bề mặt tấn công và phải được phê duyệt theo quy trình thay đổi.

**Thực hành**

**INTER-VLAN, OSPF VÀ PAT CHO MẠNG NHIỀU PHÒNG**

**BAN**

Phần thực hành sử dụng ba mức: làm theo hướng dẫn, xử lý tình huống và vận dụng độc lập. Mỗi mức có sơ đồ riêng, checkpoint, bằng chứng và yêu cầu rollback.

**Phần 1: Bài thực hành có hướng dẫn**

Mục tiêu: định tuyến giữa VLAN trên multilayer switch, thiết lập OSPF với router biên và cấu hình PAT. Thời lượng gợi ý: 150 phút. Dùng địa chỉ tài liệu 192.0.2.0/30 cho liên kết nội bộ-biên và 198.51.100.0/30 cho liên kết ISP giả lập.

> *Hình 3.7. Topology bài thực hành có hướng dẫn: Inter-VLAN, OSPF Area 0 và PAT*

Nguyên tắc thực hiện: Chỉ chuyển sang bước tiếp theo khi điểm kiểm tra của bước hiện tại đạt. Thay địa chỉ, tên interface và thông tin lab theo hồ sơ được giao; không dùng secret thật.

1. Chuẩn bị topology, IP/VLAN Plan hoặc biểu mẫu; gán mã cho thiết bị và lưu trạng thái ban đầu.

**Kiểm tra:** Đối chiếu Hình sơ đồ với cổng/interface thật trong Packet Tracer, EVE-NG hoặc môi trường mô phỏng được giao.

**Kết quả mong đợi:** Mọi thành viên thống nhất tên thiết bị, phạm vi được thay đổi, test matrix và vị trí lưu bằng chứng.

2. Tạo VLAN 10, 20 và 99; gán access port và trunk theo sơ đồ của nhóm.

```ios
vlan 10
vlan 20
vlan 99
interface <UPLINK_ACCESS_CORE>
switchport mode trunk
switchport trunk allowed vlan 10,20,99
```

**Kiểm tra:** show vlan brief; show interfaces trunk

**Kết quả mong đợi:** VLAN và trunk thống nhất trước khi bật routing.

3. Trên multilayer switch, tạo SVI cho VLAN 10 và 20, bật ip routing và kiểm tra connected route.

```ios
ip routing
interface vlan 10
ip address 10.10.10.1 255.255.255.0
no shutdown
interface vlan 20
ip address 10.10.20.1 255.255.255.0
no shutdown
```

**Kiểm tra:** show ip interface brief; show ip route connected; ping giữa hai gateway.

**Kết quả mong đợi:** Core có connected route và client dùng đúng SVI làm gateway.

4. Cấu hình routed uplink /30 giữa multilayer switch và router biên.

```ios
interface g1/0/24
no switchport
ip address 192.0.2.1 255.255.255.252
no shutdown
! R-EDGE
interface g0/0
ip address 192.0.2.2 255.255.255.252
no shutdown
```

**Kiểm tra:** show ip interface brief; ping 192.0.2.2 source 192.0.2.1

**Kết quả mong đợi:** Routed uplink up/up và ping hai chiều.

5. Cấu hình OSPF process 10, router ID cố định, passive-interface default và chỉ bỏ passive trên uplink.

```ios
router ospf 10
router-id 1.1.1.1
passive-interface default
no passive-interface g1/0/24
network 10.10.10.0 0.0.0.255 area 0
network 10.10.20.0 0.0.0.255 area 0
network 192.0.2.0 0.0.0.3 area 0
```

**Kiểm tra:** show ip ospf neighbor; show ip route ospf

**Kết quả mong đợi:** Neighbor FULL; mạng VLAN được quảng bá.

6. Trên router biên, tạo default route đến ISP và quảng bá default route vào OSPF.

```ios
ip route 0.0.0.0 0.0.0.0 198.51.100.1
router ospf 10
default-information originate
```

**Kiểm tra:** show ip route 0.0.0.0; trên core kiểm tra O*E2 0.0.0.0/0.

**Kết quả mong đợi:** Default route có trên edge và được học tại core.

7. Đánh dấu NAT inside/outside; tạo PAT cho hai subnet VLAN bằng interface ngoài.

```ios
access-list 10 permit 10.10.10.0 0.0.0.255
access-list 10 permit 10.10.20.0 0.0.0.255
interface g0/0
ip nat inside
interface g0/1
ip nat outside
ip nat inside source list 10 interface g0/1 overload
```

**Kiểm tra:** show ip nat statistics; tạo traffic rồi show ip nat translations.

**Kết quả mong đợi:** Inside local được dịch sang inside global của WAN.

8. Kiểm tra OSPF neighbor, route O, default route, NAT translations và đường đi bằng traceroute.

```ios
show ip ospf neighbor
show ip route
show ip nat translations
traceroute 203.0.113.10 source 10.10.10.1
```

**Kiểm tra:** Đánh dấu hop tương ứng core, edge và ISP.

**Kết quả mong đợi:** Mỗi chặng có route; NAT hình thành khi traffic ra outside.

9. Tắt uplink OSPF trong 30 giây, ghi lại thay đổi neighbor/route; bật lại và đo thời gian phục hồi.

```ios
interface g1/0/24
shutdown
! ghi trạng thái; sau 30 giây
no shutdown
```

**Kiểm tra:** show ip ospf neighbor; show ip route; ghi thời gian mất/khôi phục.

**Kết quả mong đợi:** Neighbor và route mất đúng dự kiến rồi hình thành lại; cấu hình được hoàn nguyên.

10. Thực hiện fault injection có kiểm soát và ghi rõ thời điểm bắt đầu.

**Kiểm tra:** Tắt routed uplink hoặc sửa sai một wildcard OSPF trong lab; ghi neighbor/route/NAT trước và sau rồi rollback.

**Kết quả mong đợi:** Triệu chứng xuất hiện đúng phạm vi dự kiến; nhóm dừng nếu tác động vượt lab hoặc không còn đường rollback.

11. Khôi phục baseline, chạy lại toàn bộ test matrix và hoàn thiện hồ sơ nộp bài.

**Kiểm tra:** No shutdown/khôi phục OSPF hoặc NAT từ checkpoint; xác minh neighbor FULL, route, translation và traceroute.

**Kết quả mong đợi:** Tất cả phép thử trở về trạng thái đạt; cấu hình/hồ sơ không còn thay đổi tạm và bằng chứng có mã tham chiếu.

Tiêu chí hoàn thành: Kết quả cần đạt: client giữa hai VLAN liên lạc theo chính sách; các thiết bị học route đúng; client đi đến ISP giả lập qua PAT; output kiểm tra chứng minh được từng khâu.

**Phần 2: Bài tập xử lý tình huống**

> *Hình 3.8. Topology bài tập xử lý tình huống: lỗi NAT tại router biên*

Bối cảnh: client VLAN 10 ping được gateway và VLAN 20 nhưng không đến ISP. Router biên có default route; bảng NAT không có translation. Một client khác ở VLAN 20 hoạt động bình thường.

- Đưa ra ít nhất ba giả thuyết có thể giải thích sự khác biệt giữa hai VLAN.

- Chọn lệnh kiểm tra để xác định ACL chọn NAT có bao phủ subnet VLAN 10 hay không.

- Kiểm tra inside/outside và return route như thế nào?

- Xây dựng bằng chứng trước và sau khi sửa, không chỉ dựa vào một lần ping. Gợi ý phương pháp: So sánh route và NAT của VLAN hoạt động với VLAN lỗi; kiểm tra hit/match gián tiếp qua translation và cấu hình ACL; dùng extended ping với source là SVI VLAN 10.

**Quy trình giải quyết từng bước**

1. Khôi phục hoặc xác nhận baseline và ghi thời điểm tiếp nhận tình huống.

**Kiểm tra:** Đánh dấu bước tương ứng trong nhật ký điều tra.

**Kết quả mong đợi:** Không sửa cấu hình; lưu trạng thái ban đầu và phạm vi ảnh hưởng.

2. Tái hiện triệu chứng bằng một phép thử có điều kiện rõ ràng.

**Kiểm tra:** Đánh dấu bước tương ứng trong nhật ký điều tra.

**Kết quả mong đợi:** Ghi nguồn, đích, dịch vụ, expected và actual.

3. Chia đường đi thành các điểm quan sát và lập tối thiểu ba giả thuyết.

**Kiểm tra:** Đánh dấu bước tương ứng trong nhật ký điều tra.

**Kết quả mong đợi:** Xếp theo xác suất, tác động và chi phí kiểm tra.

4. Thu bằng chứng để bác bỏ hoặc ủng hộ từng giả thuyết.

**Kiểm tra:** Đánh dấu bước tương ứng trong nhật ký điều tra.

**Kết quả mong đợi:** Mỗi output/ảnh/log có timestamp và mã thiết bị; không thu secret.

5. Đề xuất thay đổi nhỏ nhất, điều kiện dừng và rollback.

**Kiểm tra:** Đánh dấu bước tương ứng trong nhật ký điều tra.

**Kết quả mong đợi:** Chỉ triển khai sau khi người phụ trách lab phê duyệt.

6. Khắc phục, retest toàn bộ, theo dõi và hoàn thiện biên bản nguyên nhân gốc.

**Kiểm tra:** Đánh dấu bước tương ứng trong nhật ký điều tra.

**Kết quả mong đợi:** Biên bản phải cho phép nhóm khác hiểu quyết định và tái hiện phép kiểm thử.

**Phần 3: Bài tập vận dụng độc lập**

> *Hình 3.9. Topology bài tập vận dụng độc lập chưa cấu hình*

Đề bài: xây dựng hai phiên bản Inter-VLAN cho cùng một mô hình: Router-on-a-Stick và multilayer switch. Chọn một phiên bản làm giải pháp chính, triển khai OSPF và PAT, sau đó giải thích quyết định.

- Sản phẩm nộp: hai sơ đồ; bảng so sánh; tệp cấu hình; output routing/NAT; kịch bản fault injection route hoặc trunk; kết luận lựa chọn.

- Tiêu chí đánh giá: Inter-VLAN 25%; OSPF 25%; NAT/PAT 15%; kiểm thử và xử lý lỗi 25%; lập luận thiết kế 10%.

**Trình tự thực hiện bắt buộc**

Ranh giới hỗ trợ: Bài độc lập chỉ cung cấp trình tự và tiêu chí. Người học tự lựa chọn thông số/cấu hình, tự bảo vệ quyết định và không sao chép nguyên xi cấu hình bài có hướng dẫn.

1. Đọc yêu cầu; lập bảng requirement ID, tiêu chí chấp nhận và phạm vi không được thay đổi.

**Kiểm tra:** Cập nhật checklist và mã bằng chứng tương ứng.

**Kết quả mong đợi:** Đầu ra của bước đủ để một thành viên khác tiếp tục mà không cần đoán thông tin.

2. Hoàn thiện sơ đồ, bảng địa chỉ/VLAN hoặc biểu mẫu quản lý; ghi mọi giả định cần phê duyệt.

**Kiểm tra:** Cập nhật checklist và mã bằng chứng tương ứng.

**Kết quả mong đợi:** Đầu ra của bước đủ để một thành viên khác tiếp tục mà không cần đoán thông tin.

3. Lập kế hoạch triển khai theo thứ tự phụ thuộc và định nghĩa checkpoint sau từng nhóm thay đổi.

**Kiểm tra:** Cập nhật checklist và mã bằng chứng tương ứng.

**Kết quả mong đợi:** Đầu ra của bước đủ để một thành viên khác tiếp tục mà không cần đoán thông tin.

4. Tổ chức peer review để phát hiện chồng lấn, sai cổng, rule quá rộng, thiếu owner hoặc thiếu rollback.

**Kiểm tra:** Cập nhật checklist và mã bằng chứng tương ứng.

**Kết quả mong đợi:** Đầu ra của bước đủ để một thành viên khác tiếp tục mà không cần đoán thông tin.

5. Triển khai trong lab theo kế hoạch; lưu cấu hình/output sau mỗi checkpoint đạt.

**Kiểm tra:** Cập nhật checklist và mã bằng chứng tương ứng.

**Kết quả mong đợi:** Đầu ra của bước đủ để một thành viên khác tiếp tục mà không cần đoán thông tin.

6. Chạy cả positive test, negative test và ít nhất một fault injection an toàn; rollback rồi retest.

**Kiểm tra:** Cập nhật checklist và mã bằng chứng tương ứng.

**Kết quả mong đợi:** Đầu ra của bước đủ để một thành viên khác tiếp tục mà không cần đoán thông tin.

7. Hoàn thiện as-built, test report, defect log, file cấu hình đã loại secret và phần giải thích quyết định.

**Kiểm tra:** Cập nhật checklist và mã bằng chứng tương ứng.

**Kết quả mong đợi:** Đầu ra của bước đủ để một thành viên khác tiếp tục mà không cần đoán thông tin.

---

[← Chương 02](Chuong-02.md) | [← Mục lục Giáo trình](README.md) | [← Trang chủ Repo](../README.md) | [Chương 04 →](Chuong-04.md)
