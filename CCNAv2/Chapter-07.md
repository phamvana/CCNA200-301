# Chapter 07: Implementing DHCP *(Triển khai DHCP)*

> **Nguồn:** CCNA 200-301, Volume 2 — Chapter 7  
> **Phạm vi:** Hoạt động của **DHCP** và **DHCP Relay Agent** (`ip helper-address`), cấu hình và kiểm tra **DHCP Client** trên Switch/Router Cisco IOS, các tham số IP cốt lõi và cách kiểm tra thông số mạng trên hệ điều hành máy trạm (**Windows**, **macOS**, **Linux**).

---

## Mục tiêu bài học (Objectives)

- Xác định các tham số IP cho hệ điều hành máy trạm (**Client OS**: Windows, macOS, Linux).
- Giải thích vai trò của **DHCP** và **DNS** trong hệ thống mạng.
- Cấu hình và kiểm tra **DHCP Client** và **DHCP Relay**.

---

## 1. Hoạt động của DHCP và DHCP Relay (DHCP Operations & Relay)

### 1.1 DHCP Discover và Offer trên cùng Subnet (DHCP Discover and Offer)

Khi máy trạm (Client) và **DHCP Server** nằm trên **cùng một Subnet (Broadcast Domain)**, quá trình cấp phát ban đầu sử dụng các gói tin **Broadcast** ở Layer 2/Layer 3:

```text
+---+                  +----+       +----+           +---+
| A |                  | R1 |~~~~~~~| R2 |-----+-----| B |
+---+                  +----+       +----+     |     +---+
  |                      |                     |
--+----------------------+------+--------------
                                |
                          +-----------+
                          |DHCP Server|
                          |172.16.1.11|
                          +-----------+

(1) Discover ──> [From 0.0.0.0 -> To 255.255.255.255]
(2) <── Offer    [From 172.16.1.11 -> To 255.255.255.255]
```

**Diễn giải từng bước:**
1. **Bước (1) – DHCP Discover:** Máy trạm **Host A** chưa có địa chỉ IP nên gửi gói tin **Discover** dạng **Local Broadcast** với:
   - Địa chỉ nguồn (Source IP): `0.0.0.0`
   - Địa chỉ đích (Destination IP): `255.255.255.255`
2. **Bước (2) – DHCP Offer:** **DHCP Server** (`172.16.1.11`) nhận được gói Discover và gửi lại gói tin **Offer** đề xuất cấp IP cho Host A:
   - Địa chỉ nguồn (Source IP): `172.16.1.11`
   - Địa chỉ đích (Destination IP): `255.255.255.255` (Broadcast trên Subnet cục bộ)

---

### 1.2 Tác dụng của IP Helper Address (IP Helper Address Effect)

Trong mạng doanh nghiệp lớn, DHCP Server thường đặt tập trung ở một Subnet khác (ví dụ: Server Farm). Mặc định, Router **chặn (drop)** các gói tin Broadcast (`255.255.255.255`), nên gói `Discover` của Host A không thể đi qua Router **R1** để đến DHCP Server **S1** (`172.16.2.11`).

Giải pháp là cấu hình lệnh **`ip helper-address`** trên cổng Router nối với Subnet của Client (`G0/0` của R1) để biến R1 thành **DHCP Relay Agent**:

```text
                ip helper-address 172.16.2.11
                              |
+---+      172.16.1.1 (G0/0)  v                         +---+
| A |---+--------------------[R1]~~~~~~[R2]----+--------| B |
+---+   |                                      |        +---+
        |                                      |     +---------+
  (1) Discover ──>                 (2) Discover ──>  |   S1    |
  To: 255.255.255.255              To: 172.16.2.11   |DHCP Srv |
  From: 0.0.0.0                    From: 172.16.1.1  |172.16.  |
                                                     |2.11     |
                                                     +---------+
```

**Diễn giải từng bước:**
1. **Bước (1):** **Host A** gửi gói `Discover` dạng **Broadcast** (`From 0.0.0.0` → `To 255.255.255.255`).
2. **Bước (2):** Router **R1** nhận gói tin trên cổng `G0/0` (`172.16.1.1`). Nhờ cấu hình `ip helper-address 172.16.2.11`, R1 chuyển gói Broadcast thành gói **Unicast** rồi định tuyến tới **S1**:
   - Địa chỉ nguồn (Source IP): `172.16.1.1` (chính là IP của cổng `G0/0` nhận gói tin; R1 cũng điền IP này vào trường **GIADDR** để S1 biết phải cấp IP từ Pool nào).
   - Địa chỉ đích (Destination IP): `172.16.2.11` (IP của DHCP Server).

---

### 1.3 Đường về của thông điệp Offer qua IP Helper Address (IP Helper Address for the Offer Message Returned from the DHCP Server)

Sau khi chọn được địa chỉ IP phù hợp cho Subnet `172.16.1.0/24`, DHCP Server **S1** gửi thông điệp **Offer** quay trở lại qua R1:

```text
+---+      172.16.1.1 (G0/0)                            +---+
| A |---+--------------------[R1]~~~~~~[R2]----+--------| B |
+---+   |                                      |        +---+
        |                                      |     +---------+
  (2) <── Offer                    (1) <── Offer     |   S1    |
  To: 255.255.255.255              To: 172.16.1.1    |DHCP Srv |
  From: 172.16.2.11                From: 172.16.2.11 |172.16.  |
                                                     |2.11     |
                                                     +---------+
```

**Diễn giải từng bước:**
1. **Bước (1):** **DHCP Server S1** (`172.16.2.11`) gửi gói `Offer` dạng **Unicast** về địa chỉ cổng `G0/0` của R1:
   - `From 172.16.2.11` → `To 172.16.1.1`.
2. **Bước (2):** **R1** nhận gói `Offer` và chuyển tiếp xuống Subnet `G0/0` dưới dạng **Broadcast** để Host A (lúc này chưa cấu hình xong IP) có thể nhận được:
   - `From 172.16.2.11` → `To 255.255.255.255`.

---

### 1.4 Cấu hình trước trên DHCP Server (Preconfiguration on a DHCP Server)

Một DHCP Server tập trung có thể quản lý nhiều **DHCP Pool (Scope)** cho nhiều Subnet khác nhau:

```text
  [172.16.1.0/24]                         [172.16.2.0/24]
+---+                                               +--------+
| A |(.9)-+                                      +--|DHCP Srv|
+---+     | (.1)                            (.1) |  +--------+
+---+     +----[R1]~~~~~~~~~~~~~~~~~~~~[R2]------+  +---+
|DNS|(.12)+                                      +--| B |
+---+                                               +---+
```

Thông số cấu hình sẵn trên DHCP Server cho hai Subnet:

| Tham số (Parameter) | Pool 1 (`172.16.1.0/24`) | Pool 2 (`172.16.2.0/24`) | Ý nghĩa tiếng Việt |
| :--- | :--- | :--- | :--- |
| **Subnet** | `172.16.1.0/24` | `172.16.2.0/24` | Dải mạng (Subnet) được cấp phát |
| **Static Reserve** | `.1 – .50` | `.1 – .100` | Dải IP dành riêng (gán tĩnh cho Router, Server, DNS...) |
| **Router** | `.1` (`172.16.1.1`) | `.1` (`172.16.2.1`) | Địa chỉ **Default Gateway** cấp cho Client |
| **DNS** | `172.16.1.12` | `172.16.1.12` | Địa chỉ **DNS Server** cấp cho Client |

---

### 1.5 Kiểm tra cấu hình IP Helper Address trên Router (`show ip interface`)

Dùng lệnh `show ip interface <interface>` để xác minh địa chỉ **Helper Address** đang cấu hình trên cổng của Router:

```ios
R1# show ip interface g0/0
GigabitEthernet0/0 is up, line protocol is up
  Internet address is 172.16.1.1/24
  Broadcast address is 255.255.255.255
  Address determined by non-volatile memory
  MTU is 1500 bytes
  Helper address is 172.16.2.11
! Lines omitted for brevity (about 20 lineSc
```

- Dòng `Helper address is 172.16.2.11` xác nhận cổng `GigabitEthernet0/0` đang bật **DHCP Relay** trỏ về DHCP Server `172.16.2.11`.

---

## 2. Cấu hình & Kiểm tra DHCP Client trên Switch và Router Cisco IOS

### 2.1 Cấu hình IP động qua DHCP trên Switch (Switch Dynamic IP Address Configuration with DHCP)

Switch Layer 2 có thể đóng vai trò **DHCP Client** trên cổng quản lý **SVI** (`interface vlan 1`) để tự động nhận IP quản trị:

```ios
Emma# configure terminal
Enter configuration commands, one per line. End with CNTL/Z.
Emma(config)# interface vlan 1
Emma(config-if)# ip address dhcp
Emma(config-if)# no shutdown
Emma(config-if)# ^Z
Emma#
00:38:20: %LINK-3-UPDOWN: Interface Vlan1, changed state to up
00:38:21: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up
```

**Chú thích lệnh:**
- `interface vlan 1`: Vào chế độ cấu hình cổng ảo quản trị VLAN 1 (**SVI**).
- `ip address dhcp`: Yêu cầu Switch hoạt động như **DHCP Client** để xin IP động.
- `no shutdown`: Kích hoạt cổng SVI (chuyển trạng thái lên `up/up`).

---

### 2.2 Kiểm tra địa chỉ IP học qua DHCP trên Switch (`show interfaces vlan 1`)

```ios
Emma# show interfaces vlan 1
Vlan1 is up, line protocol is up
  Hardware is EtherSVI, address is 0019.e86a.6fc0 (bia 0019.e86a.6fc0)
  Internet address is 192.168.1.101/24
  MTU 1500 bytes, BW 1000000 Kbit, DLY 10 usec,
     reliability 255/255, txload 1/255, rxload 1/255
! lines omitted for brevity
```

- Xác nhận trạng thái `Vlan1 is up, line protocol is up` và địa chỉ IP nhận được là `192.168.1.101/24`.

---

### 2.3 Kiểm tra chi tiết thông tin Lease và Default Gateway trên Switch

Dùng `show dhcp lease` và `show ip default-gateway` để xem toàn bộ thông số thuê IP (**DHCP Lease**) mà Switch đã học được:

```ios
Emma# show dhcp lease
Temp IP addr: 192.168.1.101  for peer on Interface: Vlan1
Temp sub net mask: 255.255.255.0
   DHCP Lease server: 192.168.1.1, state: 3 Bound
   DHCP transaction id: 1966
   Lease: 86400 secs,  Renewal: 43200 secs,  Rebind: 75600 secs
Temp default-gateway addr: 192.168.1.1
   Next timer fires after: 11:59:45
   Retry count: 0   Client-ID: cisco-0019.e86a.6fc0-Vl1
   Hostname: Emma

Emma# show ip default-gateway
192.168.1.1
```

**Giải thích các thông số quan trọng trong `show dhcp lease`:**
- `Temp IP addr` / `Temp sub net mask`: IP `192.168.1.101` và Subnet Mask `255.255.255.0` được cấp tạm thời theo thời hạn thuê.
- `DHCP Lease server: 192.168.1.1, state: 3 Bound`: DHCP Server đã cấp IP và Client đang ở trạng thái **Bound** (đã gắn kết thành công).
- `Lease: 86400 secs`: Tổng thời gian thuê IP (24 giờ).
- `Renewal: 43200 secs` (**Timer T1** = 50% Lease, 12 giờ): Thời điểm Client gửi Unicast xin gia hạn (Renew) với DHCP Server cũ.
- `Rebind: 75600 secs` (**Timer T2** = 87.5% Lease, 21 giờ): Thời điểm Client gửi Broadcast xin gia hạn lại nếu Server cũ không phản hồi.
- `Temp default-gateway addr: 192.168.1.1`: Default Gateway học từ DHCP (trùng khớp với kết quả lệnh `show ip default-gateway`).

---

### 2.4 Router doanh nghiệp tạo và quảng bá Default Route qua DHCP Client

Trong mô hình kết nối Internet của doanh nghiệp, cổng ngoài (`Gi0/1`) của Router biên **R1** có thể nhận IP và Default Gateway từ **ISP1** qua DHCP, từ đó tự động cài đặt **Default Static Route** (`0.0.0.0/0`) và quảng bá xuống các Router chi nhánh (**B01**, **B02**):

```text
+---+                       (2) DHCP-learned:
|B01|--(Cloud)--+           0.0.0.0/0, Next-hop 192.0.2.1
+---+           |              |     192.0.2.1
                v              v         |
              [R1]----Gi0/1------------[ISP1]---(Internet)
                ^         (1)
+---+           |    <-- Use Address 192.0.2.2
|B02|--(Cloud)--+        Use Gateway 192.0.2.1 (DHCP)
+---+
```

**Diễn giải:**
1. **Bước (1):** **ISP1** cấp cho cổng `Gi0/1` của **R1** địa chỉ IP `192.0.2.2` và thông số Gateway `192.0.2.1` qua DHCP.
2. **Bước (2):** **R1** tự động thêm tuyến mặc định `0.0.0.0/0` trỏ qua Next-hop `192.0.2.1` vào bảng định tuyến (và có thể quảng bá tiếp cho `B01`, `B02`).

---

### 2.5 Cấu hình và kiểm tra Default Route học qua DHCP trên Router

```ios
R1# configure terminal
R1(config)# interface gigabitethernet0/1
R1(config-if)# ip address dhcp
R1(config-if)# end
R1#
R1# show ip route static
! Legend omitted
Gateway of last resort is 192.0.2.1 to network 0.0.0.0

S*   0.0.0.0/0 [254/0] via 192.0.2.1
```

**Lưu ý quan trọng cho kỳ thi CCNA:**
- Lệnh `ip address dhcp` trên cổng Router không chỉ lấy IP và Subnet Mask mà còn tự động tạo một **Default Static Route (`S* 0.0.0.0/0`)** trỏ tới Default Gateway do DHCP cấp.
- Tuyến mặc định học qua DHCP có **Administrative Distance (AD) = `254`** (`[254/0]`), thấp hơn độ ưu tiên của Static Route cấu hình tay (`AD = 1`) và các giao thức định tuyến động phổ biến (OSPF `110`, EIGRP `90`). Nhờ vậy, nếu quản trị viên cấu hình một Static Route hoặc học tuyến từ giao thức định tuyến động, tuyến đó sẽ tự động được ưu tiên hơn tuyến DHCP.

---

## 3. Vai trò của DHCP, DNS và các nguyên tắc IP của máy trạm (Host IP Principles)

### 3.1 Máy trạm cần biết địa chỉ IP của các DNS Server (Host A Needs to Know the IP Address of the DNS Servers)

```text
                                     +---------------+
                                  +->| DNS1 Address  |
+---+            G0/0             |  +---------------+
| A |-----+-----[R1]---(Enterprise Network)
+---+     |          DNS <--------+->+---------------+
                                     | DNS2 Address  |
                                     +---------------+
```

- Để truy cập tài nguyên bằng tên miền (Domain Name như `www.cisco.com`), **Host A** cần biết địa chỉ IP của ít nhất một (thường là hai: **Primary DNS** và **Secondary DNS**) máy chủ **DNS** trong hoặc ngoài mạng doanh nghiệp. DHCP thường cấp luôn thông tin này cho Client.

---

### 3.2 Default Router của Host phải trùng với địa chỉ cổng Router (Host Default Router Setting Should Equal Router Interface Address)

```text
+---+            G0/0
| A |-----+-----[R1]---(Enterprise Network)
+---+     |
   Default Router <──────> Address
```

- Thông số **Default Router** (hay **Default Gateway**) cấu hình trên **Host A** phải **trùng khớp chính xác** với địa chỉ IP của cổng Router nối trực tiếp vào Subnet đó (`G0/0` của **R1**).

---

### 3.3 Sự thống nhất Subnet giữa Host và Default Router (The Need for Subnet Agreement Between Host and Default Router)

```text
+---+                 G0/0
| A |-----+----------[R1]---(Enterprise Network)
+---+     |
  Address |           | Address
  Mask    |           | Mask
     |    v           v    |
     |  +---------------+  |
     +->|  Subnet ID &  |<-+
  Math  | Address Range |  Math
        +---------------+
```

- Khi thực hiện phép toán nhị phân (**Math**) giữa `IP Address` và `Subnet Mask` của **Host A**, kết quả **Subnet ID & Address Range** phải khớp hoàn toàn với phép toán tương ứng trên cổng `G0/0` của **R1**. Nếu sai Subnet Mask khiến hai bên tính ra hai Subnet khác nhau, Host A sẽ không thể giao tiếp với Default Router.

---

## 4. Kiểm tra tham số IP trên Client OS: Windows, macOS và Linux

### 4.1 Hệ điều hành Windows

#### A. Giao diện đồ họa: Network Connection Details (GUI)

Bảng tổng hợp thông số hiển thị trong cửa sổ **Network Connection Details** trên Windows:

| Thuộc tính (Property) | Giá trị (Value) | Ý nghĩa tiếng Việt |
| :--- | :--- | :--- |
| **Connection-specific DNS Suffix** | *(trống)* | Hậu tố DNS riêng cho kết nối này |
| **Description** | `ASIX AX88179 USB 3.0 to Gigabit Ethernet Adapter` | Tên card mạng (NIC) |
| **Physical Address** | `00-05-1B-A3-5D-D0` | Địa chỉ **MAC** (Layer 2) |
| **DHCP Enabled** | `Yes` | Đã bật nhận IP động qua DHCP |
| **IPv4 Address** | `192.168.1.172` | Địa chỉ IPv4 của máy |
| **IPv4 Subnet Mask** | `255.255.255.0` | Mặt nạ mạng (Subnet Mask) |
| **Lease Obtained** | `Friday, August 2, 2019 12:55:50 PM` | Thời điểm bắt đầu thuê IP |
| **Lease Expires** | `Saturday, August 3, 2019 1:01:45 AM` | Thời điểm hết hạn thuê IP |
| **IPv4 Default Gateway** | `192.168.1.1` | Địa chỉ **Default Router / Gateway** |
| **IPv4 DHCP Server** | `192.168.1.1` | Địa chỉ máy chủ **DHCP Server** đã cấp IP |
| **IPv4 DNS Servers** | `208.67.222.222`<br>`208.67.220.220` | Các máy chủ **DNS Server** (Primary & Secondary) |
| **IPv4 WINS Server** | *(trống)* | Máy chủ phân giải tên NetBIOS (WINS) |
| **NetBIOS over Tcpip Enabled** | `Yes` | Có bật NetBIOS trên TCP/IP |

#### B. Lệnh `ipconfig` (Windows)

Hiển thị nhanh **IPv4 Address**, **Subnet Mask** và **Default Gateway**:

```text
C:\DOCUME1\OWNER> ipconfig

Windows IP Configuration


Ethernet adapter Ethernet3:

   Connection-specific DNS Suffix  . :
   IPv4 Address. . . . . . . . . . . : 192.168.1.172
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
```

#### C. Lệnh `ipconfig /all` (Windows)

Hiển thị đầy đủ cả **MAC Address**, trạng thái **DHCP Enabled**, thời gian **Lease**, **DHCP Server** và **DNS Servers**:

```text
C:\DOCUME1\OWNER> ipconfig /all
! Lines omitted for brevity
Ethernet adapter Ethernet 3:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : ASIX AX88179 USB 3.0 to Gigabit Ethernet
Adapter
   Physical Address. . . . . . . . . : 00-05-1B-A3-5D-D0
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 192.168.1.172(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Friday, August 2, 2019 12:55:50 PM
   Lease Expires . . . . . . . . . . : Saturday, August 3, 2019 1:01:45 AM
   Default Gateway . . . . . . . . . : 192.168.1.1
   DHCP Server . . . . . . . . . . . : 192.168.1.1
   DNS Servers . . . . . . . . . . . : 208.67.222.222
                                       208.67.220.220
   NetBIOS over Tcpip. . . . . . . . : Enabled
```

#### D. Lệnh `netstat -rn` (Windows)

Hiển thị bảng định tuyến IPv4 (**IPv4 Route Table**) dạng số (`-n` không phân giải tên):

```text
C:\DOCUME1\OWNER> netstat -rn

IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0      192.168.1.1    192.168.1.172     25
        127.0.0.0        255.0.0.0         On-link         127.0.0.1    331
        127.0.0.1  255.255.255.255         On-link         127.0.0.1    331
  127.255.255.255  255.255.255.255         On-link         127.0.0.1    331
      169.254.0.0      255.255.0.0         On-link   169.254.244.178    291
  169.254.244.178  255.255.255.255         On-link   169.254.244.178    291
  169.254.255.255  255.255.255.255         On-link   169.254.244.178    291
      192.168.1.0    255.255.255.0         On-link     192.168.1.172    281
    192.168.1.172  255.255.255.255         On-link     192.168.1.172    281
    192.168.1.255  255.255.255.255         On-link     192.168.1.172    281
! Lines omitted for brevity
```

- Dòng `0.0.0.0` (Netmask `0.0.0.0`) là **Default Route**, trỏ qua Gateway `192.168.1.1` qua cổng giao tiếp `192.168.1.172`.
- Dòng `192.168.1.0` (Netmask `255.255.255.0`) là tuyến kết nối trực tiếp (**On-link**) tới Subnet cục bộ.

---

### 4.2 Hệ điều hành macOS

#### A. Giao diện đồ họa: System Preferences > Network (GUI)

Thông số mạng hiển thị trong cửa sổ **Network** (Location: `Automatic`, Interface: `Ethernet`):

| Trường thông tin (Field) | Giá trị (Value) | Ý nghĩa tiếng Việt |
| :--- | :--- | :--- |
| **Status** | `Connected` | Trạng thái kết nối (`Ethernet` đang hoạt động) |
| **Configure IPv4** | `Using DHCP` | Cấu hình IPv4 tự động bằng DHCP |
| **IP Address** | `192.168.1.102` | Địa chỉ IPv4 được cấp |
| **Subnet Mask** | `255.255.255.0` | Mặt nạ mạng |
| **Router** | `192.168.1.1` | Địa chỉ **Default Router / Gateway** |
| **DNS Server** | `8.8.8.4, 8.8.8.8` | Các máy chủ DNS |
| **Search Domains** | *(trống)* | Tên miền tìm kiếm mặc định |
| **IPv6 Address** | `2605:a000:132c:5...d:c97e:6422:6cd7` | Địa chỉ IPv6 |

#### B. Lệnh `ifconfig` (macOS)

```text
Wendell-Odoms-iMac:~ wendellodom$ ifconfig en0
en0: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
	options=10b<RXCSUM,TXCSUM,VLAN_HWTAGGING,AV>
	ether 0c:4d:e9:a9:9c:41
	inet 192.168.1.102 netmask 0xffffff00 broadcast 192.168.1.255
! IPv6 details omitted for brevity
	media: autoselect (1000baseT <full-duplex,flow-control,energy-efficient-ethernet>)
	status: active
```

- `ether 0c:4d:e9:a9:9c:41`: Địa chỉ **MAC** của card mạng `en0`.
- `inet 192.168.1.102 netmask 0xffffff00 broadcast 192.168.1.255`: IP là `192.168.1.102`; Subnet Mask viết dạng thập lục phân `0xffffff00` (tương đương `255.255.255.0`).

#### C. Lệnh `networksetup -getinfo` và `networksetup -getdnsservers` (macOS)

Vì `ifconfig` không hiển thị Default Router và DNS Server, macOS dùng `networksetup`:

```text
Wendell-Odoms-iMac:~ wendellodom$ networksetup -getinfo Ethernet
DHCP Configuration
IP address: 192.168.1.102
Subnet mask: 255.255.255.0
Router: 192.168.1.1
Client ID:
IPv6: Automatic
IPv6 IP address: none
IPv6 Router: none
Ethernet Address: 0c:4d:e9:a9:9c:41

Wendell-Odoms-iMac:~ wendellodom$ networksetup -getdnsservers Ethernet
8.8.8.4
8.8.8.8
```

#### D. Lệnh `netstat -rn` (macOS)

```text
C:\DOCUME1\OWNER> netstat -rn
Routing tables

Internet:
Destination        Gateway            Flags        Refs      Use   Netif Expire
default            192.168.1.1        UGSc           92        0     en0
127                127.0.0.1          UCS             0        0     lo0
127.0.0.1          127.0.0.1          UH              4     1950     lo0
169.254            link#5             UCS             2        0     en0      !
169.254.210.104    0:5:1b:a3:5d:d0    UHLSW           0        0     en0      !
192.168.1          link#5             UCS             9        0     en0      !
192.168.1.1/32     link#5             UCS             1        0     en0      !
192.168.1.1        60:e3:27:fb:70:97  UHLWIir        12     2502     en0   1140
192.168.1.102/32   link#5             UCS             0        0     en0      !
! lines omitted for brevity
```

- Dòng `default` trỏ về Gateway `192.168.1.1` qua cổng `en0` (cờ `U` = Up, `G` = Gateway, `S` = Static/System).
- Dòng `192.168.1` trỏ về `link#5` (kết nối trực tiếp trên cổng mạng).

---

### 4.3 Hệ điều hành Linux

#### A. Giao diện đồ họa: Connection Information (GUI)

Thông số hiển thị trong cửa sổ **Connection Information** (`Active Network Connections` — `Burns5-5 (default)`):

| Nhóm (Section) | Thông số (Parameter) | Giá trị (Value) | Ý nghĩa tiếng Việt |
| :--- | :--- | :--- | :--- |
| **General** | Interface | `802.11 WiFi (wlan0)` | Tên cổng mạng không dây |
| **General** | Hardware Address | `30:3A:64:0D:73:43` | Địa chỉ **MAC** |
| **General** | Driver | `iwlwifi` | Trình điều khiển (Driver) card Wi-Fi |
| **General** | Speed | `390 Mb/s` | Tốc độ liên kết hiện tại |
| **General** | Security | `WPA/WPA2` | Chuẩn bảo mật Wi-Fi |
| **IPv4** | IP Address | `192.168.1.223` | Địa chỉ IPv4 |
| **IPv4** | Broadcast Address | `192.168.1.255` | Địa chỉ Broadcast của Subnet |
| **IPv4** | Subnet Mask | `255.255.255.0` | Mặt nạ mạng |
| **IPv4** | Default Route | `192.168.1.1` | Địa chỉ **Default Router / Gateway** |
| **IPv4** | Primary DNS | `208.67.222.222` | DNS Server chính |
| **IPv4** | Secondary DNS | `208.67.220.220` | DNS Server phụ |
| **IPv6** | IP Address | `fe80::e5b8:f355:636a:b2a4/64` | Địa chỉ **IPv6 Link-Local** |

#### B. Lệnh `ifconfig` và `ip address` (Linux)

```text
chris@LL ~ $ ifconfig wlan0
wlan0     Link encap:Ethernet  HWaddr 30:3a:64:0d:73:43
          inet addr:192.168.1.223  Bcast:192.168.1.255  Mask:255.255.255.0
          inet6 addr: fe80::e5b8:f355:636a:b2a4/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:2041153 errors:0 dropped:0 overruns:0 frame:0
          TX packets:712814 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:2677874115 (2.6 GB)  TX bytes:134076542 (134.0 MB)

chris@LL ~ $ ip address
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 30:3a:64:0d:73:43 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.223/24 brd 192.168.1.255 scope global wlan0
       valid_lft forever preferred_lft forever
    inet6 fe80::e5b8:f355:636a:b2a4/64 scope link
       valid_lft forever preferred_lft forever
```

- Lệnh `ifconfig` (bộ `net-tools` cũ) hiển thị `HWaddr` (MAC), `inet addr` (IP), `Bcast` (Broadcast), `Mask` (Subnet Mask).
- Lệnh `ip address` (bộ `iproute2` hiện đại) hiển thị `link/ether` (MAC) và `inet 192.168.1.223/24` (IP kèm prefix length `/24`).

#### C. Lệnh `netstat -rn` và `ip route` (Linux)

```text
chris@LL ~ $ netstat -rn
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG        0 0          0 wlan0
169.254.0.0     0.0.0.0         255.255.0.0     U         0 0          0 wlan0
192.168.1.0     0.0.0.0         255.255.255.0   U         0 0          0 wlan0

chris@LL ~ $ ip route
default via 192.168.1.1 dev wlan0  proto static  metric 600
169.254.0.0/16 dev wlan0  scope link  metric 1000
192.168.1.0/24 dev wlan0  proto kernel  scope link  src 192.168.1.223  metric 600
chris@LL ~ $
```

- Cả `netstat -rn` (`0.0.0.0` qua Gateway `192.168.1.1`) và `ip route` (`default via 192.168.1.1 dev wlan0`) đều cho thấy tuyến mặc định và tuyến Subnet cục bộ `192.168.1.0/24`.

---

### 4.4 Bảng tổng hợp lệnh kiểm tra mạng trên Client OS

| Thông tin cần xem | Windows | macOS | Linux |
| :--- | :--- | :--- | :--- |
| **IP, Subnet Mask, MAC** | `ipconfig /all` | `ifconfig en0` / `networksetup -getinfo Ethernet` | `ifconfig wlan0` / `ip address` |
| **Default Gateway & Bảng định tuyến** | `ipconfig` / `netstat -rn` | `networksetup -getinfo Ethernet` / `netstat -rn` | `netstat -rn` / `ip route` |
| **DNS Servers** | `ipconfig /all` | `networksetup -getdnsservers Ethernet` | *(GUI / `/etc/resolv.conf`)* |

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ (English) | Giải thích (Tiếng Việt) |
| :--- | :--- |
| **DHCP (Dynamic Host Configuration Protocol)** | Giao thức cấp phát tự động địa chỉ IP, Subnet Mask, Default Gateway, DNS Server cho máy trạm. |
| **DHCP Discover / Offer** | Hai thông điệp đầu tiên trong quá trình cấp phát DHCP: Client tìm kiếm Server (`Discover`) và Server đề xuất IP (`Offer`). |
| **DHCP Relay Agent (`ip helper-address`)** | Tính năng trên Router giúp chuyển tiếp gói Broadcast DHCP (`Discover`) thành Unicast tới DHCP Server ở Subnet khác. |
| **DHCP Lease / Renewal / Rebind** | Thời hạn thuê IP (**Lease**), thời điểm xin gia hạn Unicast (**Renewal** – 50% Lease) và Broadcast (**Rebind** – 87.5% Lease). |
| **Static Reserve (Excluded Addresses)** | Dải địa chỉ IP được giữ lại không cấp phát động qua DHCP để gán tĩnh cho Router, Server, Printer. |
| **Default Gateway / Default Router** | Địa chỉ IP của cổng Router cùng Subnet mà máy trạm gửi gói tin tới khi đích nằm ngoài Subnet hiện tại. |
| **DNS (Domain Name System)** | Hệ thống phân giải tên miền sang địa chỉ IP mà máy trạm cần biết để truy cập dịch vụ bằng tên. |
| **Administrative Distance 254 (`[254/0]`)** | Độ tin cậy mặc định của **Default Static Route** được Router Cisco IOS học qua DHCP Client (`ip address dhcp`). |
| **SVI (Switch Virtual Interface)** | Cổng logic (ví dụ `interface vlan 1`) trên Switch Layer 2 dùng để nhận IP quản trị qua DHCP hoặc cấu hình tĩnh. |
| **APIPA (`169.254.0.0/16`)** | Dải địa chỉ Link-Local tự động trên Windows/macOS/Linux xuất hiện trong bảng định tuyến (như thấy ở `netstat -rn`). |

---

[← Quay lại Mục lục](../README.md)
