# Chapter 03: Advanced IPv4 Access Control Lists *(Danh sách điều khiển truy cập IPv4 nâng cao)*

> **Tài liệu học tập CCNA 200-301 (Volume 2)** — Biên dịch & trình bày song ngữ Anh – Việt, tối ưu cho GitHub và thiết bị di động.

---

## 1. Mục tiêu chương học (Objectives)

- **Configure and verify access control lists:** Cấu hình và kiểm tra hoạt động của các **Access Control List (ACL)** mở rộng (**Extended ACL**) và ACL đặt tên (**Named ACL**), cũng như cách chỉnh sửa ACL bằng số thứ tự (**Sequence Numbers**).

---

## 2. So sánh các loại IP ACL (Comparisons of IP ACL Types)

Trong Cisco IOS, **IPv4 ACL** được phân loại theo **hai tiêu chí độc lập**:
1. **Phạm vi kiểm tra (Matching Criteria):** **Standard** (Chuẩn) so với **Extended** (Mở rộng).
2. **Cách định danh & cú pháp cấu hình (Identification & Syntax):** **Numbered** (Đánh số) so với **Named** (Đặt tên).

```text
+-----------------+-----------------+-----------------------+
|Standard Numbered|Standard Named   | Standard: Matching    |
|                 |                 | - Source IP           |
+-----------------+-----------------+-----------------------+
|Extended Numbered|Extended Named   | Extended: Matching    |
|                 |                 | - Source & Dest. IP   |
|                 |                 | - Source & Dest. Port |
|                 |                 | - Others              |
+-----------------+-----------------+-----------------------+
| Numbered:       | Named:          |
| - ID w/ Number  | - ID w/ Name    |
| - Global Cmds   | - Subcommands   |
+-----------------+-----------------+-----------------------+
```

| Tiêu chí (Criteria) | Standard ACL *(ACL Chuẩn)* | Extended ACL *(ACL Mở rộng)* |
| :--- | :--- | :--- |
| **Thành phần kiểm tra (Matching)** | Chỉ kiểm tra **Source IP** *(Địa chỉ IP nguồn)* | **Source & Destination IP**, **Source & Destination Port**, **Protocol Type** và các trường khác |
| **Dải số (Numbered Range)** | `1–99` và `1300–1999` | `100–199` và `2000–2699` |
| **Numbered ACL** | Định danh bằng **số (Number)**; dùng lệnh toàn cục (**Global Commands**: `access-list ...`) | Định danh bằng **số (Number)**; dùng lệnh toàn cục (`access-list ...`) |
| **Named ACL** | Định danh bằng **tên (Name)**; cấu hình bằng lệnh con (**Subcommands** trong `ip access-list standard <name>`) | Định danh bằng **tên (Name)**; cấu hình bằng lệnh con (**Subcommands** trong `ip access-list extended <name>`) |

---

## 3. Cấu trúc IP Header & Cú pháp Extended ACL cơ bản

### 3.1. IP Header với các trường bắt buộc trong Extended IP ACL *(IP Header, with Focus on Required Fields in Extended IP ACLs)*

Khi sử dụng **Extended IP ACL**, router không chỉ đọc **Source IP** mà còn kiểm tra **Protocol Type** (loại giao thức lớp trên) và **Destination IP Address** (địa chỉ IP đích) trong **IP Header**:

```text
|<------------------ IP Header ------------------>|<Next Header>|
  9B    1B        2B         4B          4B   Var.
+----+------+----------+-----------+-----------+----+-----------+
|Misc|Proto |  Header  | Source IP |  Dest IP  |Opt.| TCP, UDP, |
|Hdr |Type* | Checksum |  Address* |  Address* |    | ICMP, ... |
+----+------+----------+-----------+-----------+----+-----------+
        |                                                 ^
        +------------ Identifies Next Header -------------+
```
*(Đơn vị độ dài các trường tính theo byte: `9`, `1`, `2`, `4`, `4`, `Variable`; dấu `*` là các trường bắt buộc được Extended ACL sử dụng).*

- **Protocol Type (1 byte):** Xác định giao thức của **Next Header** nằm ngay sau IP Header (ví dụ: `TCP`, `UDP`, `ICMP`, `EIGRP`, `IGMP`...).
- **Source IP Address (4 bytes):** Địa chỉ IP nguồn của gói tin.
- **Destination IP Address (4 bytes):** Địa chỉ IP đích của gói tin.

### 3.2. Cú pháp Extended ACL với các trường bắt buộc *(Extended ACL Syntax, with Required Fields)*

```text
                     Keyword       Address & Wildcard
                        |           |            |
                        v           v            v
access-list 101 permit [protocol]  [source_IP]  [dest_IP]
     ^                    |
     |                    +--> ip / tcp / udp / icmp / others
+-----------+             |
| 100 - 199 |             +--> (Matching Options)
|2000 - 2699|
+-----------+
```

- **Số ACL mở rộng (Extended ACL Number):** `100–199` hoặc `2000–2699`.
- **Action (Hành động):** `permit` *(cho phép)* hoặc `deny` *(từ chối)*.
- **Protocol (Từ khóa giao thức):** `ip` (mọi gói IPv4), `tcp`, `udp`, `icmp`, hoặc các giao thức khác (`eigrp`, `ospf`, `gre`...).
- **Source IP & Destination IP:** Chỉ định bằng cặp `<địa chỉ> <wildcard mask>`, hoặc từ khóa `host <IP>`, hoặc `any`.

### 3.3. Ví dụ câu lệnh Extended `access-list` và giải thích logic *(Extended `access-list` Commands and Logic Explanations)*

| Câu lệnh `access-list` (`access-list` Statement) | Ý nghĩa khớp gói tin (What it Matches) | Giải thích tiếng Việt |
| :--- | :--- | :--- |
| `access-list 101 deny tcp any any` | Any IP packet that has a TCP header | Chặn mọi gói IP có chứa **TCP header** (bất kỳ IP nguồn, bất kỳ IP đích). |
| `access-list 101 deny udp any any` | Any IP packet that has a UDP header | Chặn mọi gói IP có chứa **UDP header** (bất kỳ IP nguồn, bất kỳ IP đích). |
| `access-list 101 deny icmp any any` | Any IP packet that has an ICMP header | Chặn mọi gói IP có chứa **ICMP header** (ví dụ: Ping `echo-request` / `echo-reply`). |
| `access-list 101 deny ip host 1.1.1.1 host 2.2.2.2` | All IP packets from host 1.1.1.1 going to host 2.2.2.2, regardless of the header after the IP header | Chặn **tất cả gói IP** đi từ host `1.1.1.1` tới host `2.2.2.2`, bất kể giao thức phía sau IP header là gì (TCP, UDP, ICMP...). |
| `access-list 101 deny udp 1.1.1.0 0.0.0.255 any` | All IP packets that have a UDP header following the IP header, from subnet 1.1.1.0/24, and going to any destination | Chặn tất cả gói IP mang **UDP header** xuất phát từ subnet `1.1.1.0/24` đi tới bất kỳ đích nào. |

---

## 4. Lọc gói tin theo số cổng TCP và UDP (TCP/UDP Port Numbers)

### 4.1. IP Header theo sau bởi TCP Header và trường số cổng *(IP Header, Followed by a TCP Header and Port Number Fields)*

Khi trường **Protocol** trong IP Header có giá trị `6` (tức **TCP**) hoặc `17` (tức **UDP**), router biết rằng ngay sau IP Header là **TCP/UDP Header**, nơi chứa **Source Port** (2 byte) và **Destination Port** (2 byte):

```text
|<------------- IP Header ------------->|<---- TCP Header ---->|
  9B   1B     2B      4B        4B   Var  2B     2B     16B+
+----+-----+------+--------+--------+---+------+------+-------+
|Misc|Proto|Hdr   |Src IP  |Dst IP  |Opt|Source|Dest. |Rest of|
|Hdr |6 TCP|Chksum|Address*|Address*|   |Port* |Port* |TCP    |
+----+-----+------+--------+--------+---+------+------+-------+
       |                                   ^
       +------------- 6 = TCP -------------+
```

### 4.2. Cú pháp Extended ACL có bật tham số Port TCP/UDP *(Extended ACL Syntax with TCP and UDP Port Numbers Enabled)*

```text
access-list 101 permit [protocol] [source_IP] [source_port]
                       [dest_IP]  [dest_port]

  protocol:     source_port:      dest_port:
  +------+      +----------+      +----------+
  | tcp  |      | eq __    |      | eq __    |
  | udp  |      | ne __    |      | ne __    |
  +------+      | lt __    |      | lt __    |
                | gt __    |      | gt __    |
                | range __ |      | range __ |
                +----------+      +----------+

Legend (Toán tử cổng):
  eq: = (Bằng)    ne: ≠ (Khác)    range: x to y (Từ x đến y)
  lt: < (Nhỏ hơn) gt: > (Lớn hơn)
```

> [!TIP]
> Tham số `[source_port]` và `[dest_port]` là **tùy chọn (optional)** và chỉ dùng được khi `protocol` là `tcp` hoặc `udp`. Nếu bỏ qua, ACL mặc định khớp **mọi số cổng**.

### 4.3. Lọc theo cổng đích *(Filtering Packets Based on Destination Port)*

Khi **Client (`PC1`: `172.16.1.1`)** gửi yêu cầu **FTP** tới **Server (`172.16.3.1`, Port `21`)**, gói tin mang **Source Port > 1023** (cổng động) và **Destination Port = 21**.

```text
 Packet: Src 172.16.1.1 -> Dst 172.16.3.1
         SrcPort > 1023  | DstPort = 21
 ------------------------------------------------------------->
 172.16.1.0/24                                  172.16.3.0/24
 +---+  IN    OUT         IN    OUT            +------------+
 |PC1|--->(R1)----\    /--->(R2)---->|---------| 172.16.3.1 |
 +---+Fa0/0  S0/0  \--/ S0/1    Fa0/0          |  Port 21   |
                                               +------------+
```

Câu lệnh ACL tương ứng:
```ios
access-list 101 permit tcp 172.16.1.0 0.0.0.255 172.16.3.0 0.0.0.255 eq 21
```
- `172.16.1.0 0.0.0.255`: **Source IP** *(Địa chỉ IP nguồn)* — bỏ qua `source_port` nên khớp mọi cổng nguồn.
- `172.16.3.0 0.0.0.255`: **Destination IP** *(Địa chỉ IP đích)*.
- `eq 21`: **Destination Port** *(Cổng đích)* — đứng ngay **sau** `Destination IP`.

### 4.4. Lọc theo cổng nguồn *(Filtering Packets Based on Source Port)*

Khi **Server (`172.16.3.1`)** gửi dữ liệu **trả về** cho **Client (`PC1`: `172.16.1.1`)**, vai trò đảo ngược: gói tin phản hồi mang **Source Port = 21** và **Destination Port > 1023**.

```text
 Packet: Src 172.16.3.1 -> Dst 172.16.1.1
         SrcPort = 21    | DstPort > 1023
 <-------------------------------------------------------------
 172.16.1.0/24                                  172.16.3.0/24
 +---+ OUT    IN         OUT    IN             +------------+
 |PC1|<---(R1)<----\    /---(R2)<----|---------| 172.16.3.1 |
 +---+Fa0/0  S0/0   \--/S0/1    Fa0/0          |  Port 21   |
                                               +------------+
```

Câu lệnh ACL tương ứng:
```ios
access-list 101 permit tcp 172.16.3.0 0.0.0.255 eq 21 172.16.1.0 0.0.0.255
```
- `172.16.3.0 0.0.0.255`: **Source Address** *(Địa chỉ nguồn)*.
- `eq 21`: **Source Port** *(Cổng nguồn)* — đứng ngay **sau** `Source Address`.
- `172.16.1.0 0.0.0.255`: **Destination Address** *(Địa chỉ đích)*.

---

## 5. Các ứng dụng phổ biến và số cổng Well-Known *(Popular Applications and Their Well-Known Port Numbers)*

Bảng tổng hợp các cổng phổ biến và từ khóa tương ứng trong câu lệnh `access-list` của Cisco IOS:

| Port Number(s) *(Số cổng)* | Protocol *(Giao thức)* | Application *(Ứng dụng)* | `access-list` Command Keyword *(Từ khóa lệnh)* | Ghi chú tiếng Việt |
| :--- | :--- | :--- | :--- | :--- |
| `20` | TCP | FTP Data | **`ftp-data`** | Truyền dữ liệu FTP |
| `21` | TCP | FTP control | **`ftp`** | Kênh điều khiển FTP |
| `22` | TCP | SSH | `--` *(dùng số `22`)* | Truy cập từ xa mã hóa (không có keyword riêng) |
| `23` | TCP | Telnet | **`telnet`** | Truy cập dòng lệnh từ xa (không mã hóa) |
| `25` | TCP | SMTP | **`smtp`** | Gửi email |
| `53` | UDP, TCP | DNS | **`domain`** | Phân giải tên miền |
| `67` | UDP | DHCP Server | **`bootps`** | Cổng máy chủ DHCP |
| `68` | UDP | DHCP Client | **`bootpc`** | Cổng máy khách DHCP |
| `69` | UDP | TFTP | **`tftp`** | Truyền file đơn giản qua UDP |
| `80` | TCP | HTTP (WWW) | **`www`** | Duyệt web không mã hóa |
| `110` | TCP | POP3 | **`pop3`** | Nhận email |
| `161` | UDP | SNMP | **`snmp`** | Quản trị & giám sát mạng |
| `443` | TCP | SSL *(HTTPS)* | `--` *(dùng số `443`)* | Duyệt web bảo mật SSL/TLS |
| `514` | UDP | Syslog | `--` *(dùng số `514`)* | Gửi nhật ký hệ thống |
| `16,384–32,767` | UDP | RTP (Voice, Video) | `--` *(dùng `range 16384 32767`)* | Truyền luồng thoại và video thời gian thực |

---

## 6. Ví dụ và Cú pháp lệnh cấu hình Extended ACL

### 6.1. Ví dụ câu lệnh Extended `access-list` có tham số Port *(Extended `access-list` Command Examples and Logic Explanations)*

| Câu lệnh `access-list` (`access-list` Statement) | Ý nghĩa khớp gói tin (What It Matches) | Giải thích tiếng Việt |
| :--- | :--- | :--- |
| `access-list 101 deny tcp any gt 49151 host 10.1.1.1 eq 23` | Packets with a TCP header, any source IP address, with a source port greater than (gt) 1023, a destination IP address of exactly 10.1.1.1, and a destination port equal to (eq) 23. | Chặn gói tin TCP từ bất kỳ IP nguồn nào có cổng nguồn lớn hơn ngưỡng ephemeral, đi tới đúng IP đích `10.1.1.1` tại cổng đích `23` (Telnet). *(Lưu ý học thi: trên slide gốc, lệnh dùng `gt 49151` theo dải ephemeral mới của IANA, còn phần mô tả ghi `1023` theo dải cũ — khi đọc lệnh IOS thực tế luôn căn cứ theo con số trong lệnh).* |
| `access-list 101 deny tcp any host 10.1.1.1 eq 23` | The same as the preceding example, but any source port matches, because that parameter is omitted in this case. | Tương tự ví dụ trên nhưng khớp **mọi cổng nguồn**, vì tham số `source_port` đã được lược bỏ. |
| `access-list 101 deny tcp any host 10.1.1.1 eq telnet` | The same as the preceding example. The **telnet keyword** is used instead of port 23. | Tương tự ví dụ trên, nhưng sử dụng từ khóa **`telnet`** thay cho số cổng `23`. |
| `access-list 101 deny udp 1.0.0.0 0.255.255.255 lt 1023 any` | A packet with a source in network 1.0.0.0/8, using UDP with a source port less than (lt) 1023, with any destination IP address. | Chặn gói tin xuất phát từ mạng `1.0.0.0/8`, sử dụng **UDP** với cổng nguồn nhỏ hơn (`lt`) `1023`, đi tới bất kỳ địa chỉ IP đích nào. |

### 6.2. Cú pháp lệnh cấu hình Extended IP ACL *(Extended IP Access List Configuration Commands)*

| Câu lệnh (Command) | Chế độ cấu hình & Mô tả (Configuration Mode and Description) |
| :--- | :--- |
| `access-list` *`access-list-number`* `{deny \| permit}` *`protocol`* *`source`* *`source-wildcard`* *`destination`* *`destination-wildcard`* `[log \| log-input]` | **Global Configuration Command** cho **Extended Numbered ACL**. Dùng số từ `100` đến `199` hoặc từ `2000` đến `2699` (bao gồm cả hai đầu mút). Tùy chọn `[log \| log-input]` dùng để ghi log khi gói tin khớp dòng ACL. |
| `access-list` *`access-list-number`* `{deny \| permit}` `{tcp \| udp}` *`source`* *`source-wildcard`* `[operator [port]]` *`destination`* *`destination-wildcard`* `[operator [port]]` `[established]` `[log]` | Phiên bản câu lệnh `access-list` mở rộng với các tham số chuyên biệt cho **TCP** và/hoặc **UDP** (toán tử cổng `eq`, `ne`, `lt`, `gt`, `range`, cùng từ khóa `[established]` cho TCP và `[log]`). |

---

## 7. Các bài toán thực hành Extended ACL (Extended ACL Examples)

### 7.1. Ví dụ 1: Cấu hình trên R1 và R3 *(Extended Access List Example 1)*

#### Sơ đồ mạng *(Network Diagram for Extended Access List Example 1)*

```text
Server1 (172.16.1.100)                     Larry (172.16.2.10)
  |--[SW2]--\                                  |--[SW12]
             \            S0        S0         | E0
              +--[SW1]<---(R1)~~~~~(R2)--------+
             /         E0  |        | S1
Server2     /              | S1     |
(172.16.1.102)             |        | S1       Bob (172.16.3.10)
  |--[SW3]--/              +~~~~~~~(R3)---[SW13]--+
                                      E0    |
                             Jimmy          +-- Jerry
                       (172.16.3.8)         (172.16.3.9)
```
*Ghi chú hướng luồng gói tin trên sơ đồ:* Mũi tên đỏ chạy từ phía **Bob/SW13** vào `R3 (E0)`, đi qua `R3 -> R1` (hoặc `R3 -> R2 -> R1`), rồi từ `R1 (E0)` hướng tới cụm `SW1/SW2/SW3` (Server1 & Server2).

#### Cấu hình Extended ACL trên R1 *(R1's Extended Access List: Example 1)*

Mục tiêu: Chặn **Bob (`172.16.3.10`)** truy cập các máy chủ **FTP** trong subnet `172.16.1.0/24`, và chặn **Larry (`172.16.2.10`)** truy cập dịch vụ **Web** trên **Server1 (`172.16.1.100`)**; cho phép các lưu lượng còn lại.

```ios
interface Serial0
 ip address 172.16.12.1 255.255.255.0
 ip access-group 101 in        ! Áp dụng ACL 101 chiều vào (từ R2)
!
interface Serial1
 ip address 172.16.13.1 255.255.255.0
 ip access-group 101 in        ! Áp dụng ACL 101 chiều vào (từ R3)
!
access-list 101 remark Stop Bob to FTP servers, and Larry to Server1 web
access-list 101 deny tcp host 172.16.3.10 172.16.1.0 0.0.0.255 eq ftp
access-list 101 deny tcp host 172.16.2.10 host 172.16.1.100 eq www
access-list 101 permit ip any any
```

> [!NOTE]
> - Lệnh `remark` dùng để ghi chú mô tả mục đích của ACL (không ảnh hưởng tới việc lọc gói tin).
> - Dòng cuối `access-list 101 permit ip any any` là cần thiết để tránh bị **Implicit Deny** *(từ chối ngầm định)* chặn toàn bộ lưu lượng hợp lệ khác.

#### Cấu hình Extended ACL trên R3 *(R3's Extended Access List Stopping Bob from Reaching FTP Servers Near R1)*

Theo nguyên tắc đặt **Extended ACL càng gần nguồn càng tốt**, thay vì để gói tin của Bob đi qua liên kết WAN tới R1 rồi mới bị chặn, ta có thể chặn ngay tại cổng `Ethernet0` chiều `in` trên **R3**:

```ios
interface Ethernet0
 ip address 172.16.3.1 255.255.255.0
 ip access-group 103 in        ! Chặn ngay tại cổng vào gần Bob nhất
!
access-list 103 remark deny Bob to FTP servers in subnet 172.16.1.0/24
access-list 103 deny tcp host 172.16.3.10 172.16.1.0 0.0.0.255 eq ftp
access-list 103 permit ip any any
```

---

### 7.2. Ví dụ 2: Mô hình 3 Router *(Extended Access List Example 2)*

#### Sơ đồ mạng *(Network Diagram for Extended Access List Example 2)*

```text
               Bugs (10.1.1.1)     Daffy (10.1.1.2)
                     |                   |
                 ----+-------------------+---- Subnet 10.1.1.0
                               | E0
                         (Albuquerque)
                         s0 /       \ s1
      Subnet 10.1.128.0    /         \  Subnet 10.1.130.0
                       s0 /           \ s0
                   (Yosemite)-------(Seville)
                       |  s1         s1 |
                    E0 |  Sub 10.1.129.0| E0
       ----------------+---          ---+----------------
       | Subnet 10.1.2.0  |          |  Subnet 10.1.3.0 |
      Sam               Emma       Elmer               Red
  (10.1.2.1)         (10.1.2.2)  (10.1.3.1)         (10.1.3.2)
```

#### Cấu hình trên router Yosemite *(Yosemite Configuration for Extended Access List Example 2)*

```ios
interface ethernet 0
 ip access-group 110 in
!
access-list 110 deny ip host 10.1.2.1 10.1.1.0 0.0.0.255
access-list 110 deny ip 10.1.2.0 0.0.0.255 10.1.3.0 0.0.0.255
access-list 110 permit ip any any
```

**Phân tích logic ACL 110 trên `Yosemite` (chiều `in` từ `ethernet 0`):**
1. Chặn mọi gói IP từ **Sam (`10.1.2.1`)** đi tới subnet `10.1.1.0/24` (nơi có Bugs và Daffy). **Emma (`10.1.2.2`)** vẫn truy cập `10.1.1.0/24` bình thường.
2. Chặn mọi gói IP từ toàn bộ subnet `10.1.2.0/24` (cả Sam và Emma) đi tới subnet `10.1.3.0/24` (Elmer và Red).
3. Cho phép toàn bộ lưu lượng IP khác.

---

## 8. Luyện tập viết Extended ACL 1 dòng *(Building One-Line Extended ACLs: Practice)*

Hãy tự xác định lệnh Extended ACL một dòng (tính chính xác Subnet ID, Wildcard Mask, hướng Source/Destination và vị trí đặt Port) cho 8 bài tập trên slide dưới đây:

| Bài (Problem) | Yêu cầu tiêu chí khớp gói tin (Criteria) | Dịch nghĩa yêu cầu (Tiếng Việt) |
| :---: | :--- | :--- |
| **1** | From web client `10.1.1.1`, sent to a web server in subnet `10.1.2.0/24`. | Từ web client `10.1.1.1`, gửi tới web server trong subnet `10.1.2.0/24`. |
| **2** | From Telnet client `172.16.4.3/25`, sent to a Telnet server in subnet `172.16.3.0/25`. Match all hosts in the client's subnet as well. | Từ Telnet client `172.16.4.3/25`, gửi tới Telnet server trong subnet `172.16.3.0/25`. Khớp tất cả host trong cùng subnet của client. |
| **3** | ICMP messages from the subnet in which `192.168.7.200/26` resides to all hosts in the subnet where `192.168.7.14/29` resides. | Thông điệp ICMP từ subnet chứa `192.168.7.200/26` gửi tới tất cả host trong subnet chứa `192.168.7.14/29`. |
| **4** | From web server `10.2.3.4/23`'s subnet to clients in the same subnet as host `10.4.5.6/22`. | Từ subnet của web server `10.2.3.4/23` gửi tới các client cùng subnet với host `10.4.5.6/22`. |
| **5** | From Telnet server `172.20.1.0/24`'s subnet, sent to any host in the same subnet as host `172.20.44.1/23`. | Từ subnet của Telnet server `172.20.1.0/24`, gửi tới bất kỳ host nào cùng subnet với host `172.20.44.1/23`. |
| **6** | From web client `192.168.99.99/28`, sent to a web server in subnet `192.168.176.0/28`. Match all hosts in the client's subnet as well. | Từ web client `192.168.99.99/28`, gửi tới web server trong subnet `192.168.176.0/28`. Khớp tất cả host trong cùng subnet của client. |
| **7** | ICMP messages from the subnet in which `10.55.66.77/25` resides to all hosts in the subnet where `10.66.55.44/26` resides. | Thông điệp ICMP từ subnet chứa `10.55.66.77/25` gửi tới tất cả host trong subnet chứa `10.66.55.44/26`. |
| **8** | Any and every IPv4 packet. | Mọi gói tin IPv4 bất kỳ. |

<details>
<summary>💡 Xem đáp án tham khảo (Suggested Solutions — dùng ACL 101 với hành động permit)</summary>

1. `access-list 101 permit tcp host 10.1.1.1 10.1.2.0 0.0.0.255 eq www` *(hoặc `eq 80`)*
2. `access-list 101 permit tcp 172.16.4.0 0.0.0.127 172.16.3.0 0.0.0.127 eq telnet` *(hoặc `eq 23`)*
3. `access-list 101 permit icmp 192.168.7.192 0.0.0.63 192.168.7.8 0.0.0.7`
4. `access-list 101 permit tcp 10.2.2.0 0.0.1.255 eq www 10.4.4.0 0.0.3.255` *(lưu ý: gói đi **từ** web server nên `eq www` nằm ở **Source Port**!)*
5. `access-list 101 permit tcp 172.20.1.0 0.0.0.255 eq telnet 172.20.44.0 0.0.1.255` *(lưu ý: gói đi **từ** Telnet server nên `eq telnet` nằm ở **Source Port**!)*
6. `access-list 101 permit tcp 192.168.99.96 0.0.0.15 192.168.176.0 0.0.0.15 eq www`
7. `access-list 101 permit icmp 10.55.66.0 0.0.0.127 10.66.55.0 0.0.0.63`
8. `access-list 101 permit ip any any`

</details>

---

## 9. Named ACL và Chỉnh sửa ACL (Named ACLs & Editing ACLs)

### 9.1. Cấu hình Named ACL so với Numbered ACL *(Named ACL vs. Numbered ACL Configuration)*

```text
Numbered ACL                    Named ACL
----------------------------    ---------------------------------
                                ip access-list standard name
access-list 1 permit 1.1.1.1 --->  permit 1.1.1.1
access-list 1 permit 2.2.2.2       permit 2.2.2.2
access-list 1 permit 3.3.3.3       permit 3.3.3.3
```

- Với **Numbered ACL**, mỗi dòng phải lặp lại tiền tố `access-list <số>` ở chế độ Global Config.
- Với **Named ACL**, ta vào chế độ con (`ip access-list standard <tên>` hoặc `ip access-list extended <tên>`), rồi nhập trực tiếp các **subcommands** (`permit ...`, `deny ...`).

### 9.2. Cấu hình Named ACL *(Named Access List Configuration)*

Ví dụ tạo **Extended Named ACL** tên `barney` và áp dụng lên cổng `Serial 1` theo chiều `out`:

```ios
Router# configure terminal
Enter configuration commands, one per line.  End with Ctrl-Z.
Router(config)# ip access-list extended barney
Router(config-ext-nacl)# permit tcp host 10.1.1.2 eq www any
Router(config-ext-nacl)# deny udp host 10.1.1.1 10.1.2.0 0.0.0.255
Router(config-ext-nacl)# deny ip 10.1.3.0 0.0.0.255 10.1.2.0 0.0.0.255
Router(config-ext-nacl)# deny ip 10.1.2.0 0.0.0.255 10.2.3.0 0.0.0.255
Router(config-ext-nacl)# permit ip any any
Router(config-ext-nacl)# interface serial1
Router(config-if)# ip access-group barney out
Router(config-if)# ^Z
Router# show running-config
Building configuration...

Current configuration:

! lines omitted for brevity

interface serial 1
 ip access-group barney out
!
ip access-list extended barney
 permit tcp host 10.1.1.2 eq www any
 deny   udp host 10.1.1.1 10.1.2.0 0.0.0.255
 deny   ip 10.1.3.0 0.0.0.255 10.1.2.0 0.0.0.255
 deny   ip 10.1.2.0 0.0.0.255 10.2.3.0 0.0.0.255
 permit ip any any
```

### 9.3. Xóa một dòng khỏi Named ACL *(Removing One Command from a Named ACL)*

Điểm mạnh lớn của **Named ACL** (và chế độ cấu hình ACL hiện đại) là cho phép **xóa từng dòng riêng lẻ** bằng từ khóa `no` đứng trước lệnh con đó mà không làm mất cả danh sách:

```ios
Router# configure terminal
Enter configuration commands, one per line.  End with Ctrl-Z.
Router(config)# ip access-list extended barney
Router(config-ext-nacl)# no deny ip 10.1.2.0 0.0.0.255 10.2.3.0 0.0.0.255
Router(config-ext-nacl)# ^Z
Router# show access-list

Extended IP access list barney
    10 permit tcp host 10.1.1.2 eq www any
    20 deny   udp host 10.1.1.1 10.1.2.0 0.0.0.255
    30 deny   ip 10.1.3.0 0.0.0.255 10.1.2.0 0.0.0.255
    50 permit ip any any
```
*(Chú ý: Dòng có số thứ tự `40` đã bị xóa, chỉ còn `10, 20, 30, 50`).*

### 9.4. Chỉnh sửa ACL bằng số thứ tự *(Editing ACLs Using Sequence Numbers)*

Cisco IOS tự động gán **Sequence Number** (`10, 20, 30...`) cho từng dòng trong cả **Named ACL** và **Numbered ACL**. Ta có thể dùng chế độ `ip access-list {standard | extended} <number-or-name>` để xóa hoặc chèn dòng theo số thứ tự:

```ios
! Step 1: The 3-line Standard Numbered IP ACL is configured.
! (Bước 1: Cấu hình ACL chuẩn đánh số 24 gồm 3 dòng bằng cú pháp hiện đại.)
R1# configure terminal
Enter configuration commands, one per line.  End with Ctrl-Z.
R1(config)# ip access-list standard 24
R1(config-std-nacl)# permit 10.1.1.0 0.0.0.255
R1(config-std-nacl)# permit 10.1.2.0 0.0.0.255
R1(config-std-nacl)# permit 10.1.3.0 0.0.0.255

! Step 2: Displaying the ACL's contents, without leaving configuration mode.
! (Bước 2: Xem nội dung ACL cùng số thứ tự mà không cần thoát chế độ cấu hình.)
R1(config-std-nacl)# do show ip access-lists 24
Standard IP access list 24
    10 permit 10.1.1.0, wildcard bits 0.0.0.255
    20 permit 10.1.2.0, wildcard bits 0.0.0.255
    30 permit 10.1.3.0, wildcard bits 0.0.0.255

! Step 3: Still in ACL 24 configuration mode, the line with sequence number 20 is deleted.
! (Bước 3: Xóa dòng có số thứ tự 20 bằng lệnh "no 20".)
R1(config-std-nacl)# no 20

! Step 4: Displaying the ACL's contents again, without leaving configuration mode.
! Note that line number 20 is no longer listed.
! (Bước 4: Kiểm tra lại, thấy dòng số 20 đã biến mất.)
R1(config-std-nacl)# do show ip access-lists 24
Standard IP access list 24
    10 permit 10.1.1.0, wildcard bits 0.0.0.255
    30 permit 10.1.3.0, wildcard bits 0.0.0.255

! Step 5: Inserting a new first line in the ACL.
! (Bước 5: Chèn một dòng mới lên đầu danh sách với sequence number là 5.)
R1(config-std-nacl)# 5 deny 10.1.1.1

! Step 6: Displaying the ACL's contents one last time, with the new statement
! (sequence number 5) listed first.
! (Bước 6: Hiển thị lại ACL, thấy dòng sequence 5 đã nằm ở vị trí đầu tiên.)
R1(config-std-nacl)# do show ip access-lists 24
Standard IP access list 24
    5 deny   10.1.1.1
    10 permit 10.1.1.0, wildcard bits 0.0.0.255
    30 permit 10.1.3.0, wildcard bits 0.0.0.255
```

### 9.5. Thêm lệnh và hiển thị Numbered ACL *(Adding To and Displaying a Numbered ACL Configuration)*

Mặc dù đã chỉnh sửa bằng chế độ `ip access-list standard 24` và số thứ tự, trong `running-config` của **Numbered ACL**, các dòng vẫn hiển thị theo cú pháp `access-list 24 ...` kiểu cũ — và khi thêm dòng mới bằng lệnh global, IOS vẫn tự động gán số thứ tự tiếp theo (bội số của 10, ở đây là `40`):

```ios
! Step 7: A configuration snippet for ACL 24.
R1# show running-config
! The only lines shown are the lines from ACL 24
access-list 24 deny   10.1.1.1
access-list 24 permit 10.1.1.0 0.0.0.255
access-list 24 permit 10.1.3.0 0.0.0.255

! Step 8: Adding a new access-list 24 global command
R1# configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)# access-list 24 permit 10.1.4.0 0.0.0.255
R1(config)# ^Z

! Step 9: Displaying the ACL's contents again, with sequence numbers. Note that even
! the new statement has been automatically assigned a sequence number.
R1# show ip access-lists 24
Standard IP access list 24
    5 deny   10.1.1.1
    10 permit 10.1.1.0, wildcard bits 0.0.0.255
    30 permit 10.1.3.0, wildcard bits 0.0.0.255
    40 permit 10.1.4.0, wildcard bits 0.0.0.255

! Step 10: The numbered ACL configuration remains in old-style configuration commands.
R1# show running-config
! The only lines shown are the lines from ACL 24
access-list 24 deny   10.1.1.1
access-list 24 permit 10.1.1.0 0.0.0.255
access-list 24 permit 10.1.3.0 0.0.0.255
access-list 24 permit 10.1.4.0 0.0.0.255
```

---

## 10. Khuyến nghị chung khi triển khai ACL *(General Recommendations for ACL Implementation)*

- **Đặt Extended ACL càng gần nguồn gói tin càng tốt** *(Place extended ACLs as close as possible to the source of the packet)* — giúp loại bỏ sớm lưu lượng không mong muốn, tiết kiệm băng thông qua các liên kết mạng.
- **Đặt Standard ACL càng gần đích gói tin càng tốt** *(Place standard ACLs as close as possible to the destination of the packet)* — vì Standard ACL chỉ lọc theo **Source IP**, đặt gần nguồn có thể vô tình chặn nhầm lưu lượng đi tới các đích khác.
- **Đặt các câu lệnh cụ thể hơn lên đầu ACL** *(Place more specific statements early in the ACL)* — vì router kiểm tra ACL theo thứ tự từ trên xuống dưới (top-down) và dừng lại ngay tại dòng khớp đầu tiên (**first match**).
- **Gỡ ACL khỏi interface trước khi chỉnh sửa** *(Disable an ACL from its interface using the `no ip access-group` interface subcommand before making changes to the ACL)* — tránh trạng thái lọc dở dang hoặc tự khóa phiên quản trị từ xa khi đang sửa các dòng ACL đang hoạt động.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ tiếng Anh (English Term) | Giải thích tiếng Việt (Vietnamese Meaning) |
| :--- | :--- |
| **Access Control List (ACL)** | Danh sách điều khiển truy cập dùng để lọc gói tin trên router. |
| **Standard ACL** | ACL chuẩn (`1–99`, `1300–1999`), chỉ lọc dựa trên **Source IP**. |
| **Extended ACL** | ACL mở rộng (`100–199`, `2000–2699`), lọc theo **Protocol**, **Source/Destination IP** và **Source/Destination Port**. |
| **Numbered ACL** | ACL được định danh bằng số nguyên. |
| **Named ACL** | ACL được định danh bằng tên chữ/số, cấu hình qua chế độ subcommand. |
| **Protocol Type** | Trường trong IP Header xác định giao thức lớp trên (`TCP`, `UDP`, `ICMP`...). |
| **Source Port / Destination Port** | Cổng nguồn / Cổng đích trong TCP hoặc UDP header. |
| **Port Operators (`eq`, `ne`, `lt`, `gt`, `range`)** | Các toán tử so sánh cổng: bằng (`=`), khác (`≠`), nhỏ hơn (`<`), lớn hơn (`>`), khoảng (`x` đến `y`). |
| **Wildcard Mask** | Mặt nạ bit ngược dùng trong ACL (`0` = phải khớp chính xác, `1` = bỏ qua). |
| **Sequence Number** | Số thứ tự dòng trong ACL (`10, 20, 30...`), dùng để xóa hoặc chèn dòng chính xác. |
| **Implicit Deny** | Luật từ chối ngầm định (`deny ip any any`) ở cuối mọi ACL nếu không có dòng nào khớp trước đó. |
| **`remark`** | Từ khóa thêm dòng ghi chú mô tả cho ACL mà không ảnh hưởng luồng xử lý gói tin. |
| **`ip access-group <id/name> {in \| out}`** | Lệnh gắn ACL vào interface theo chiều vào (`in`) hoặc ra (`out`). |

---

[← Quay lại Mục lục](../README.md)
