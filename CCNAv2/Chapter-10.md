# Chapter 10: Network Address Translation *(Biên dịch địa chỉ mạng – NAT)*

> **Nguồn:** CCNA 200-301, Volume 2 — Chapter 10  
> **Phạm vi:** Nguyên lý mở rộng tuổi thọ IPv4 (**CIDR**, **RFC 1918**, **NAT**), thuật ngữ định địa chỉ NAT, các chế độ **Static NAT**, **Dynamic NAT**, **NAT Overload (PAT)**, cấu hình **Cisco IOS CLI**, kiểm tra vận hành và xử lý sự cố (**NAT Troubleshooting**).

---

## 1. Mục tiêu bài học *(Objectives)*

- **Configure and verify inside source NAT using static and pools:** Cấu hình và kiểm tra **Inside Source NAT** *(biên dịch địa chỉ nguồn nội bộ)* sử dụng ánh xạ tĩnh (**Static NAT**) và nhóm địa chỉ (**NAT Pool** / **Dynamic NAT** & **PAT**).

---

## 2. Bối cảnh ra đời: Các cơ chế kéo dài tuổi thọ IPv4 *(Extending the Life of IPv4)*

### 2.1. Ứng dụng điển hình của CIDR *(Typical Use of CIDR)*

**Classless Inter-Domain Routing (CIDR)** *(Định tuyến liên miền không phân lớp)* cho phép cấp phát các khối địa chỉ **Public IPv4** linh hoạt hơn so với các lớp mạng cố định (Class A, B, C) và hỗ trợ tổng hợp tuyến đường (**Route Aggregation / Summarization**) để giảm kích thước bảng định tuyến Internet.

```text
+------+  To 198._._._   +-------------------+   +-------------+
| ISP2 | --------------> |                   |---| Customer A  |
+------+                 |       ISP1        |   | 198.8.3.0/24|
+------+  To 198._._._   |                   |   +-------------+
| ISP3 | --------------> | 198.0.0.0 -       |   +-------------+
+------+                 | 198.255.255.0     |---| Customer B  |
+------+  To 198._._._   |                   |   | 198.4.2.0/24|
| ISP4 | --------------> |                   |   | 198.4.3.0/24|
+------+                 +-------------------+   +-------------+
                                   |             +-------------+
                                   +-------------| Customer C  |
                                                 | 198.1.0.0/24|
                                                 +-------------+
```

**Giải thích sơ đồ CIDR:**
1. **ISP1** sở hữu khối địa chỉ lớn `198.0.0.0 – 198.255.255.0` và chia nhỏ thành các subnet `/24` cấp cho **Customer A** (`198.8.3.0/24`), **Customer B** (`198.4.2.0/24`, `198.4.3.0/24`) và **Customer C** (`198.1.0.0/24`).
2. Các nhà cung cấp khác (**ISP2**, **ISP3**, **ISP4**) chỉ cần một tuyến tổng hợp hướng tới `198._._._` về phía **ISP1** thay vì phải lưu hàng trăm tuyến `/24` riêng lẻ.

---

### 2.2. Không gian địa chỉ riêng tư RFC 1918 *(RFC 1918 Private Address Space)*

Các dải **Private IPv4** *(địa chỉ IP riêng tư)* theo chuẩn **RFC 1918** được sử dụng tự do trong mạng nội bộ doanh nghiệp (**Enterprise**), không thể định tuyến trực tiếp trên Internet công cộng và có thể tái sử dụng tại nhiều tổ chức khác nhau.

| Range of IP Addresses *(Dải địa chỉ IP)* | Network(s) *(Mạng gốc)* | Class *(Lớp)* | Number of Networks *(Số lượng mạng)* | Ghi chú Subnet *(Bổ sung học thi)* |
| :--- | :--- | :---: | :---: | :--- |
| `10.0.0.0` to `10.255.255.255` | `10.0.0.0` | A | 1 | Tiền tố khối `/8` (1 mạng Class A) |
| `172.16.0.0` to `172.31.255.255` | `172.16.0.0 – 172.31.0.0` | B | 16 | Tiền tố khối `/12` (16 mạng Class B liên tiếp) |
| `192.168.0.0` to `192.168.255.255` | `192.168.0.0 – 192.168.255.0` | C | 256 | Tiền tố khối `/16` (256 mạng Class C liên tiếp) |

---

### 2.3. Ba cơ chế kéo dài tuổi thọ IPv4 *(Three Important Functions that Extend the Life of IPv4)*

| Feature *(Tính năng)* | RFC(s) | Main Benefits *(Lợi ích chính – Anh / Việt)* |
| :--- | :---: | :--- |
| **CIDR\*** | 4632 | **EN:** Assign more-specific public IPv4 address blocks to companies than Class A, B, and C networks. Aggregate routes to public IPv4 addresses based on worldwide address allocation plan.<br>**VI:** Cấp phát khối IPv4 công cộng sát nhu cầu hơn so với Class A/B/C; tổng hợp tuyến (**Route Aggregation**) theo kế hoạch phân bổ địa chỉ toàn cầu. |
| **NAT\*** | 3022 | **EN:** Enable approximately 65,000 TCP/UDP sessions to be supported by a single public IPv4 address.<br>**VI:** Cho phép khoảng 65.000 phiên **TCP/UDP** dùng chung một địa chỉ **Public IPv4** duy nhất (thông qua **PAT**). |
| **Private networks** *(Mạng riêng tư)* | 1918 | **EN:** Enable the use of NAT for enterprise Internet connections, with private addresses used inside the enterprise.<br>**VI:** Cho phép doanh nghiệp sử dụng địa chỉ **Private IP** nội bộ và kết nối Internet thông qua **NAT**. |

> **\*Ghi chú:** **CIDR** và **NAT** thường được biết đến rộng rãi qua các RFC gốc trước đây: **RFC 1518**, **RFC 1519** cho CIDR; **RFC 1631** cho NAT.

---

## 3. Nguyên lý hoán đổi địa chỉ của NAT *(NAT IPv4 Address Swapping)*

### 3.1. Cơ chế hoán đổi IP nguồn và IP đích *(NAT IPv4 Address Swapping: Private Addressing)*

Khi máy trạm nội bộ (**Client**) dùng địa chỉ Private truy cập máy chủ công cộng (**Server**) ngoài Internet, **NAT Router** đóng vai trò ranh giới biên dịch địa chỉ theo hai chiều:

```text
  Client                                       Server (cisco)
 10.1.1.1 ---[ Private ]---(NAT)---[ Internet ]--- 170.1.1.1

  Chiều đi (Outbound): NAT đổi Source IP
  +----------+----------+       +-----------+----------+
  | Src:     | Dst:     |  ==>  | Src:      | Dst:     |
  | 10.1.1.1 |170.1.1.1 |  NAT  | 200.1.1.1 |170.1.1.1 |
  +----------+----------+       +-----------+----------+

  Chiều về (Inbound): NAT đổi Destination IP
  +----------+----------+       +-----------+----------+
  | Src:     | Dst:     |  <==  | Src:      | Dst:     |
  |170.1.1.1 | 10.1.1.1 |  NAT  | 170.1.1.1 |200.1.1.1 |
  +----------+----------+       +-----------+----------+
```

**Luồng xử lý gói tin:**
1. **Chiều đi (Client → Server):** Gói tin xuất phát với `Source = 10.1.1.1`, `Destination = 170.1.1.1`. Khi đi qua **NAT Router**, địa chỉ nguồn được đổi thành **Public IP** `200.1.1.1` (`NAT Changes: 10.1.1.1 -> 200.1.1.1`), địa chỉ đích giữ nguyên `170.1.1.1`.
2. **Chiều về (Server → Client):** Máy chủ `170.1.1.1` trả lời về địa chỉ đích `200.1.1.1`. Khi về tới **NAT Router**, địa chỉ đích được tra cứu bảng NAT và đổi ngược lại thành `10.1.1.1` (`200.1.1.1 -> 10.1.1.1`) để chuyển tới đúng Client nội bộ.

---

### 3.2. Static NAT và khái niệm Inside / Outside *(Static NAT Terminology)*

**Static NAT** ánh xạ cố định **1-đối-1** *(one-to-one mapping)* giữa một địa chỉ nội bộ (**Private**) và một địa chỉ công cộng (**Public**).

```text
  [ INSIDE (Nội bộ) ]           |  [ OUTSIDE (Bên ngoài) ]
                                |
  PC1: 10.1.1.1 --+             |                  Server
                  +--( NAT )====|====(Internet)== 170.1.1.1
  PC2: 10.1.1.2 --+             |

  Gói tin đi:  [SA = 10.1.1.1] ---> [NAT] ---> [SA = 200.1.1.1]
  (Legend: SA = Source Address / Địa chỉ nguồn)

  +----------------------------------+
  |        Static NAT Table          |
  +-----------------+----------------+
  | Inside Local    | Inside Global  |
  | (Private Addr.) | (Public Addr.) |
  +-----------------+----------------+
  | 10.1.1.1        | 200.1.1.1      |
  | 10.1.1.2        | 200.1.1.2      |
  +-----------------+----------------+
```

**Phân tách vùng trên Router NAT:**
- **Inside:** Vùng mạng nội bộ doanh nghiệp (chứa `10.1.1.1`, `10.1.1.2`).
- **Outside:** Vùng mạng bên ngoài / Internet (chứa đường truyền WAN đi Internet và Server `170.1.1.1`).

---

### 3.3. Bảng thuật ngữ định địa chỉ NAT *(NAT Addressing Terms)*

Đây là bảng thuật ngữ **bắt buộc phải thuộc lòng** cho kỳ thi CCNA 200-301:

| Term *(Thuật ngữ)* | Values in Figures *(Ví dụ)* | Meaning *(Ý nghĩa – Anh / Việt)* |
| :--- | :---: | :--- |
| **Inside local** | `10.1.1.1` | **Inside:** Chỉ vị trí thường trú của host theo góc nhìn doanh nghiệp (nằm **bên trong** doanh nghiệp).<br>**Local:** Không mang tính toàn cầu; là địa chỉ đại diện cho host khi gói tin di chuyển trong mạng nội bộ doanh nghiệp thay vì Internet.<br>**Mẹo nhớ *(Alternative)*:** Nghĩ là **inside private** *(địa chỉ riêng tư bên trong)*. |
| **Inside global** | `200.1.1.1` | **Inside:** Host vẫn thuộc sở hữu/vị trí **bên trong** doanh nghiệp.<br>**Global:** Mang tính toàn cầu; là địa chỉ đại diện cho host đó khi gói tin đi ra ngoài Internet.<br>**Mẹo nhớ *(Alternative)*:** Nghĩ là **inside public** *(địa chỉ công cộng đại diện cho host bên trong)*. |
| **Outside global** | `170.1.1.1` | Với **Source NAT**, đây là địa chỉ duy nhất của host nằm ngoài doanh nghiệp mà NAT không thay đổi.<br>**Mẹo nhớ *(Alternative)*:** Nghĩ là **outside public** *(địa chỉ công cộng bên ngoài)*. |
| **Outside local** | `—` | **Không sử dụng trong Source NAT.** Thuật ngữ này chỉ dùng trong **Destination NAT**: đại diện cho host nằm ngoài doanh nghiệp nhưng được gán một địa chỉ cục bộ khi gói tin đi xuyên qua mạng nội bộ doanh nghiệp. |

---

## 4. Ba cơ chế NAT phổ biến: Static NAT, Dynamic NAT & PAT

### 4.1. Dynamic NAT *(NAT Động)*

Khác với Static NAT ánh xạ tĩnh từ trước, **Dynamic NAT** dùng một danh sách tiêu chí (**ACL**) để chọn các host nội bộ được phép NAT và cấp phát động địa chỉ **Inside Global** từ một nhóm địa chỉ (**NAT Pool**).

```text
   (1) [SA = 10.1.1.1] ---> [NAT] ---> (4) [SA = 200.1.1.1]
   [ INSIDE: 10.1.1.1, 10.1.1.2 ]    [ OUTSIDE: Server 170.1.1.1 ]

   NAT Table Before First Packet (Trống khi chưa có traffic):
   +--------------+---------------+
   | Inside Local | Inside Global |
   +--------------+---------------+
   |              |               |
   +--------------+---------------+

   Criteria: 10.1.1.__  --(2)-->  [NAT Table After 1st Packet]
   NAT Pool:                      +--------------+---------------+
    200.1.1.1  <-----------(3)--- | Inside Local | Inside Global |
    200.1.1.2                     +--------------+---------------+
    200.1.1.3 ... 200.1.1.5       | 10.1.1.1     | 200.1.1.1     |
                                  +--------------+---------------+
```

**4 bước hoạt động của Dynamic NAT:**
1. **(1)** Host `10.1.1.1` gửi gói tin đầu tiên có `SA = 10.1.1.1` đi qua router NAT. Trước thời điểm này, bảng NAT hoàn toàn trống.
2. **(2)** Router kiểm tra **Criteria for NAT** (ví dụ ACL khớp dải `10.1.1.x`) xác nhận gói tin cần được dịch địa chỉ.
3. **(3)** Router lấy một IP chưa sử dụng từ **NAT Pool** (`200.1.1.1` – `200.1.1.5`), chọn `200.1.1.1` và ghi vào bảng NAT: `10.1.1.1 <-> 200.1.1.1`.
4. **(4)** Router đổi `SA` thành `200.1.1.1` rồi chuyển gói tin ra ngoài Internet. Các gói tin sau cùng phiên sẽ dùng lại ánh xạ này đến khi hết thời gian chờ (**Timeout**) hoặc bị xóa thủ công.

---

### 4.2. Vì sao cần Port Address Translation (PAT)?

Để nhiều thiết bị nội bộ dùng chung **một** địa chỉ Public IP cùng lúc, router cần phân biệt từng kết nối bằng **số hiệu cổng nguồn (Source Port)** ở tầng Transport (TCP/UDP):

#### Trường hợp 1: Ba kết nối TCP từ ba PC khác nhau *(Three TCP Connections from Three PCs)*
```text
  10.1.1.1 <-- 10.1.1.1:1024 <-> 170.1.1.1:80 --+
  10.1.1.2 <-- 10.1.1.2:1024 <-> 170.1.1.1:80 --+-> Server
  10.1.1.3 <-- 10.1.1.3:1033 <-> 170.1.1.1:80 --+   170.1.1.1
```
- Hai PC khác nhau (`10.1.1.1` và `10.1.1.2`) hoàn toàn có thể cùng chọn ngẫu nhiên **Source Port 1024** vì IP nguồn của chúng khác nhau.

#### Trường hợp 2: Ba kết nối TCP từ cùng một PC *(Three TCP Connections from One PC)*
```text
                 +-- 200.1.1.2:1024 <-> 170.1.1.1:80 --+
  PC (200.1.1.2) +-- 200.1.1.2:1025 <-> 170.1.1.1:80 --+-> Server
                 +-- 200.1.1.2:1026 <-> 170.1.1.1:80 --+  170.1.1.1
```
- Khi cùng xuất phát từ một IP (`200.1.1.2`), mỗi kết nối TCP phải sử dụng một **Source Port duy nhất** (`1024`, `1025`, `1026`) để máy chủ và hệ điều hành phân biệt các luồng dữ liệu trả về.

---

### 4.3. NAT Overload / PAT *(Port Address Translation)*

**NAT Overload** (còn gọi là **PAT**) kết hợp đổi cả **IP nguồn** và **Port nguồn**, cho phép hàng nghìn phiên kết nối nội bộ dùng chung **1 địa chỉ Public IP** (nhiều-đối-một).

```text
  10.1.1.1 <- 10.1.1.1:1024 ->|   |<- 200.1.1.2:1024 ->+
  10.1.1.2 <- 10.1.1.2:1024 ->|NAT|<- 200.1.1.2:1025 ->+-> Server
  10.1.1.3 <- 10.1.1.3:1033 ->|   |<- 200.1.1.2:1026 ->+ 170.1.1.1:80

  +------------------------------------------+
  |    Dynamic NAT Table, With Overloading   |
  +-------------------+----------------------+
  | Inside Local      | Inside Global        |
  +-------------------+----------------------+
  | 10.1.1.1: 1024    | 200.1.1.2: 1024      |
  | 10.1.1.2: 1024    | 200.1.1.2: 1025      |
  | 10.1.1.3: 1033    | 200.1.1.2: 1026      |
  +-------------------+----------------------+
```

**Điểm mấu chốt trên sơ đồ PAT:**
- Cả `10.1.1.1` và `10.1.1.2` đều dùng Port gốc `1024`. Khi dịch sang cùng IP `200.1.1.2`, router NAT giữ Port `1024` cho `10.1.1.1`, nhưng **cấp lại Port `1025`** cho `10.1.1.2` để tránh trùng lặp socket!
- Khi Server trả lời về `200.1.1.2:1025`, router tra bảng NAT và biết chính xác phải đổi về `10.1.1.2:1024`.

---

## 5. Mô hình mạng mẫu và Cấu hình Static NAT *(Static NAT Configuration)*

### 5.1. Mô hình mạng mẫu *(Sample Network for NAT Examples, with Public Class C 200.1.1.0/24)*

```text
  Certskills (Inside)          Outside (Internet)
  10.1.1.1 -+  G0/0   S0/0/0  .252
            +-[NAT]---/\/\---(R1)--(Internet)--(R2)
  10.1.1.2 -+  .3  200.1.1.251                  |
                                         Server 170.1.1.1

  Static NAT Configuration:
  +--------------+---------------+
  | Inside Local | Inside Global |
  +--------------+---------------+
  | 10.1.1.1     | 200.1.1.1     |
  | 10.1.1.2     | 200.1.1.2     |
  +--------------+---------------+
```

### 5.2. Cấu hình và kiểm tra Static NAT *(Static NAT Configuration & Verification)*

```ios
NAT# show running-config
!
! Lines omitted for brevity
!
interface GigabitEthernet0/0
 ip address 10.1.1.3 255.255.255.0
 ip nat inside
!
interface Serial0/0/0
 ip address 200.1.1.251 255.255.255.0
 ip nat outside
!
ip nat inside source static 10.1.1.2 200.1.1.2
ip nat inside source static 10.1.1.1 200.1.1.1
```

**Giải thích lệnh cấu hình Static NAT:**
- `ip nat inside` (trên `G0/0`): Đánh dấu cổng kết nối vào mạng nội bộ (**Inside**).
- `ip nat outside` (trên `S0/0/0`): Đánh dấu cổng kết nối ra mạng ngoài/Internet (**Outside**).
- `ip nat inside source static <inside-local> <inside-global>`: Tạo ánh xạ tĩnh **1-1** giữa địa chỉ Inside Local (`10.1.1.1`, `10.1.1.2`) và Inside Global (`200.1.1.1`, `200.1.1.2`).

**Kiểm tra bảng dịch và thống kê Static NAT:**
```ios
NAT# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 200.1.1.1          10.1.1.1           ---                ---
--- 200.1.1.2          10.1.1.2           ---                ---

NAT# show ip nat statistics
Total active translations: 2 (2 static, 0 dynamic; 0 extended)
Outside interfaces:
  Serial0/0/0
Inside interfaces:
  GigabitEthernet0/0
Hits: 100  Misses: 0
Expired translations: 0
Dynamic mappings:
```

**Điểm cần chú ý khi đọc kết quả kiểm tra:**
- Các mục **Static NAT** xuất hiện **ngay lập tức** trong `show ip nat translations` mà không cần chờ lưu lượng người dùng đi qua.
- Cột `Pro` hiển thị `---` vì đây là ánh xạ ở tầng IP (không gắn với TCP/UDP port cụ thể), và cột `Outside local` / `Outside global` cũng là `---`.
- `Hits: 100`: Số gói tin đã khớp với bảng NAT hiện có. `Misses: 0`: Số lần tìm trong bảng NAT nhưng không thấy (Static NAT đã có sẵn entry nên Misses = 0).

---

## 6. Cấu hình và kiểm tra Dynamic NAT *(Dynamic NAT Configuration & Verifications)*

### 6.1. Cấu hình Dynamic NAT *(Dynamic NAT Configuration)*

```ios
NAT# show running-config
!
! Lines omitted for brevity
!
interface GigabitEthernet0/0
 ip address 10.1.1.3 255.255.255.0
 ip nat inside
!
interface Serial0/0/0
 ip address 200.1.1.251 255.255.255.0
 ip nat outside
!
ip nat pool fred 200.1.1.1 200.1.1.2 netmask 255.255.255.252
ip nat inside source list 1 pool fred
!
access-list 1 permit 10.1.1.2
access-list 1 permit 10.1.1.1
```

**Giải thích lệnh cấu hình Dynamic NAT:**
1. `ip nat pool fred 200.1.1.1 200.1.1.2 netmask 255.255.255.252`: Tạo pool tên `fred` chứa dải IP Public từ `200.1.1.1` đến `200.1.1.2` với subnet mask `255.255.255.252` (có thể thay `netmask ...` bằng `prefix-length 30`).
2. `access-list 1 permit ...`: Tạo **Standard ACL 1** xác định các địa chỉ **Inside Local** (`10.1.1.1`, `10.1.1.2`) được phép dịch địa chỉ nguồn.
3. `ip nat inside source list 1 pool fred`: Liên kết **ACL 1** với **pool fred** (không có từ khóa `overload`, nên đây là Dynamic NAT thuần túy 1-1).

---

### 6.2. Kiểm tra trước khi phát sinh lưu lượng *(Dynamic NAT Verifications Before Generating Traffic)*

```ios
! The next command lists one empty line because no entries have been dynamically
! created yet.
NAT# show ip nat translations

NAT# show ip nat statistics
Total active translations: 0 (0 static, 0 dynamic; 0 extended)
Peak translations: 8, occurred 00:02:44 ago
Outside interfaces:
  Serial0/0/0
Inside interfaces:
  GigabitEthernet0/0
Hits: 0  Misses: 0
CEF Translated packets: 0, CEF Punted packets: 0
Expired translations: 0
Dynamic mappings:
-- Inside Source
[id 1] access-list 1 pool fred refcount 0
 pool fred: netmask 255.255.255.252
   start 200.1.1.1 end 200.1.1.2
   type generic, total addresses 2, allocated 0 (0%), misses 0

Total doors: 0
Appl doors: 0
Normal doors: 0
Queued Packets: 0
```

**Nhận xét:** Trước khi có lưu lượng đi từ Inside sang Outside, `show ip nat translations` **trống hoàn toàn** (`Total active translations: 0`, `allocated 0 (0%)`, `refcount 0`).

---

### 6.3. Kiểm tra sau khi phát sinh lưu lượng *(Dynamic NAT Verifications After Generating Traffic)*

```ios
NAT# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 200.1.1.1          10.1.1.1           ---                ---

NAT# show ip nat statistics
Total active translations: 1 (0 static, 1 dynamic; 0 extended)
Peak translations: 11, occurred 00:04:32 ago
Outside interfaces:
  Serial0/0/0
Inside interfaces:
  GigabitEthernet0/0
Hits: 69  Misses: 1
Expired translations: 0
Dynamic mappings:
-- Inside Source
access-list 1 pool fred refcount 1
[eml fred: netmask 255.255.255.252
   start 200.1.1.1 end 200.1.1.2
   type generic, total addresses 2, allocated 1 (50%), misses 0
```

**Nhận xét:**
- Khi host `10.1.1.1` gửi gói tin đầu tiên qua NAT router, gói đầu gặp **Misses: 1** (chưa có trong bảng dịch) nên kích hoạt tạo entry động `200.1.1.1 <-> 10.1.1.1`.
- 69 gói tin tiếp theo khớp ngay với entry này (`Hits: 69`).
- Pool `fred` có 2 địa chỉ, đã cấp phát 1 địa chỉ (`allocated 1 (50%)`, `refcount 1`).

---

### 6.4. Tái sử dụng IP Inside Global động & Debug *(Example of Reuse of a Dynamic Inside Global IP Address)*

```ios
! Host 10.1.1.1 currently uses inside global 200.1.1.1
NAT# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 200.1.1.1          10.1.1.1           ---                ---
NAT# clear ip nat translation *

!
! telnet from 10.1.1.2 to 170.1.1.1 happened next; not shown
!
! Now host 10.1.1.2 uses inside global 200.1.1.1

NAT# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 200.1.1.1          10.1.1.2           ---                ---
!
! Telnet from 10.1.1.1 to 170.1.1.1 happened next; not shown
!
NAT# debug ip nat
IP NAT debugging is on

Oct 20 19:23:03.263: NAT*: s=10.1.1.1->200.1.1.2, d=170.1.1.1 [348]
Oct 20 19:23:03.267: NAT*: s=170.1.1.1, d=200.1.1.2->10.1.1.1 [348]
Oct 20 19:23:03.464: NAT*: s=10.1.1.1->200.1.1.2, d=170.1.1.1 [349]
Oct 20 19:23:03.568: NAT*: s=170.1.1.1, d=200.1.1.2->10.1.1.1 [349]
```

**Phân tích ví dụ:**
1. Lệnh `clear ip nat translation *` xóa toàn bộ các mục ánh xạ động hiện có (lưu ý: lệnh này **không** xóa Static NAT).
2. Khi `10.1.1.2` mở phiên Telnet tới `170.1.1.1`, địa chỉ `200.1.1.1` vừa được giải phóng đã được **tái sử dụng** cho `10.1.1.2`.
3. Sau đó, khi `10.1.1.1` gửi gói tin Telnet tới `170.1.1.1`, nó được cấp địa chỉ còn lại trong pool là `200.1.1.2`.
4. Kết quả `debug ip nat`:
   - `NAT*`: Gói tin được xử lý chuyển tiếp nhanh (**CEF/Fast-switched**).
   - `s=10.1.1.1->200.1.1.2, d=170.1.1.1 [348]`: Chiều đi, đổi **Source IP** (`s=`) từ `10.1.1.1` sang `200.1.1.2`, giữ nguyên **Destination IP** (`d=170.1.1.1`); `[348]` là IP Identification của gói tin.
   - `s=170.1.1.1, d=200.1.1.2->10.1.1.1 [348]`: Chiều về, giữ nguyên Source `170.1.1.1`, đổi **Destination IP** (`d=`) từ `200.1.1.2` ngược về `10.1.1.1`.

---

## 7. Cấu hình và kiểm tra NAT Overload / PAT *(NAT Overload Configuration)*

### 7.1. Mô hình và bảng ánh xạ PAT *(NAT Overload and PAT)*

Khi sử dụng **Interface Overload**, router dùng luôn địa chỉ IP trên cổng **Outside** (`Serial0/0/0`: `200.1.1.249`) làm địa chỉ **Inside Global** cho tất cả máy trạm nội bộ.

```text
  Certskills (Inside)          Outside (Internet)
  10.1.1.1 -+  G0/0   S0/0/0  .250
            +-[NAT]---/\/\---(R1)--(Internet)--(R2)
  10.1.1.2 -+      200.1.1.249                  |
                                         Server 170.1.1.1

  +------------------------------------------+
  |           NAT Table (Overload)           |
  +-------------------+----------------------+
  | Inside Local      | Inside Global        |
  +-------------------+----------------------+
  | 10.1.1.1: 49712   | 200.1.1.249: 49712   |
  | 10.1.1.2: 49713   | 200.1.1.249: 49713   |
  | 10.1.1.2: 49913   | 200.1.1.249: 49913   |
  +-------------------+----------------------+
```

### 7.2. Cấu hình và kiểm tra NAT Overload *(NAT Overload Configuration & Verification)*

```ios
NAT# show running-config
!
! Lines Omitted for Brevity
!
interface GigabitEthernet0/0
 ip address 10.1.1.3 255.255.255.0
 ip nat inside
!
interface Serial0/0/0
 ip address 200.1.1.249 255.255.255.252
 ip nat outside
!
ip nat inside source list 1 interface Serial0/0/0 overload
!
access-list 1 permit 10.1.1.2
access-list 1 permit 10.1.1.1
!
```

**Giải thích lệnh cấu hình PAT:**
- `ip nat inside source list 1 interface Serial0/0/0 overload`:
  - `list 1`: Áp dụng cho các IP nguồn nội bộ khớp **ACL 1**.
  - `interface Serial0/0/0`: Sử dụng trực tiếp IP của cổng `S0/0/0` (`200.1.1.249`) làm Inside Global (phù hợp khi chỉ có 1 IP WAN từ ISP hoặc IP WAN nhận động).
  - `overload`: Bật tính năng **PAT** (dịch kèm số hiệu Port). *(Lưu ý: cũng có thể dùng `pool <tên> overload` nếu muốn PAT qua một NAT Pool).*

**Kiểm tra bảng dịch và thống kê PAT:**
```ios
NAT# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
tcp 200.1.1.249:49712  10.1.1.1:49712     170.1.1.1:23       170.1.1.1:23
tcp 200.1.1.249:49713  10.1.1.2:49713     170.1.1.1:23       170.1.1.1:23
tcp 200.1.1.249:49913  10.1.1.2:49913     170.1.1.1:23       170.1.1.1:23

NAT# show ip nat statistics
Total active translations: 3 (0 static, 3 dynamic; 3 extended)
Peak translations: 12, occurred 00:01:11 ago
Outside interfaces:
  Serial0/0/0
Inside interfaces:
  GigabitEthernet0/0
Hits: 103  Misses: 3
Expired translations: 0
Dynamic mappings:
-- Inside Source
access-list 1 interface Serial0/0/0 refcount 3
```

**Điểm cần chú ý:**
- Các mục PAT được gọi là **extended translations** *(bản dịch mở rộng)* vì có lưu thêm giao thức (`tcp`) và cặp **IP:Port** của cả phía Inside lẫn Outside (`170.1.1.1:23` – cổng Telnet).
- Thống kê hiển thị: `Total active translations: 3 (0 static, 3 dynamic; 3 extended)` và `refcount 3`.

---

## 8. Quy tắc thay đổi địa chỉ đích trong Source NAT *(Destination Address Changes)*

**Destination Address Changes on Outside to Inside (Only) with Source NAT:** Với **Inside Source NAT**, địa chỉ đích (**Destination IP**) **chỉ** bị thay đổi khi gói tin đi theo chiều **Outside → Inside**, hoàn toàn không đổi ở chiều đi ra ngoài.

```text
  Certskills (Inside)         Outside (Internet)
  10.1.1.1 -[G0/0 (NAT) S0/0/0]-(R1)-(Internet)-(R2)- Server
                    200.1.1.249                      170.1.1.1

  (1) To: 170.1.1.1 ---> |     | (2) Unchanged: To 170.1.1.1 ->
                         | NAT |
  (4) <-- To: 10.1.1.1   |     | (3) <-- To: 200.1.1.249
```

**Diễn giải 4 bước:**
1. **(1)** Host `10.1.1.1` gửi gói tin tới Server với địa chỉ đích `170.1.1.1`.
2. **(2)** Sau khi qua router NAT, địa chỉ nguồn đổi thành `200.1.1.249`, nhưng **địa chỉ đích giữ nguyên (`Unchanged - To: 170.1.1.1`)**.
3. **(3)** Server `170.1.1.1` gửi gói phản hồi về địa chỉ đích là `200.1.1.249` (Inside Global).
4. **(4)** Khi gói tin đi từ **Outside → Inside** qua router NAT, router tra bảng NAT và đổi địa chỉ đích từ `200.1.1.249` về `10.1.1.1` (Inside Local) để giao tới đúng host.

---

## 9. Xử lý sự cố NAT *(NAT Troubleshooting)*

Khi NAT không hoạt động như kỳ vọng, cần kiểm tra lần lượt **8 điểm trọng yếu** sau:

1. **Reversed inside and outside *(Đặt nhầm `ip nat inside` và `ip nat outside`)*:**
   - Kiểm tra từng cổng xem đã gắn đúng `ip nat inside` (phía LAN nội bộ) và `ip nat outside` (phía WAN/Internet) hay bị đảo ngược. Nếu đảo ngược, NAT sẽ không dịch đúng gói tin.
2. **Static NAT:**
   - Kiểm tra thứ tự tham số trong `ip nat inside source static <inside-local> <inside-global>` (Inside Local đứng trước, Inside Global đứng sau) và đảm bảo địa chỉ không bị trùng với IP giao diện hoặc pool khác.
3. **Dynamic NAT (ACL):**
   - Kiểm tra ACL tham chiếu trong `ip nat inside source list <num> ...` có khớp đúng các subnet **Inside Local** cần dịch hay không, có gõ sai Wildcard Mask hay thiếu dòng `permit` không.
4. **Dynamic NAT (pool):**
   - Kiểm tra dải IP bắt đầu/kết thúc và `netmask`/`prefix-length` của `ip nat pool`.
   - Kiểm tra xem **pool có bị cạn kiệt địa chỉ** hay không (khi nhiều host truy cập đồng thời vượt quá số IP trong pool mà không có `overload`, kiểm tra mục `misses` trong `show ip nat statistics`).
5. **PAT:**
   - Đảm bảo có từ khóa **`overload`** ở cuối lệnh `ip nat inside source list ... interface/pool ... overload`. Thiếu `overload` sẽ khiến router hoạt động như Dynamic NAT 1-1 và chỉ cho phép 1 host nội bộ sử dụng IP đó tại một thời điểm.
6. **ACL *(Tương tác với ACL lọc gói tin)*:**
   - Lưu ý thứ tự xử lý của router (**NAT Order of Operations**):
     - Chiều **Inside → Outside**: Kiểm tra **ACL đầu vào (Inbound ACL)** và **Định tuyến (Routing)** *trước*, sau đó mới **NAT**, rồi mới kiểm tra **Outbound ACL** (tức Outbound ACL trên cổng Outside sẽ thấy địa chỉ **Inside Global**).
     - Chiều **Outside → Inside**: **NAT** dịch địa chỉ đích về Inside Local *trước* rồi mới tra bảng định tuyến; **Inbound ACL** trên cổng Outside thấy địa chỉ **Inside Global**, còn **Outbound ACL** trên cổng Inside thấy địa chỉ **Inside Local**.
7. **User traffic required *(Cần có lưu lượng thực tế)*:**
   - Với Dynamic NAT và PAT, lệnh `show ip nat translations` sẽ **trống** cho đến khi có lưu lượng hợp lệ từ mạng Inside đi ra Outside qua router NAT. Khi kiểm tra lab, hãy thực hiện `ping` hoặc `telnet` từ client nội bộ trước rồi mới kiểm tra bảng dịch.
8. **IPv4 routing *(Định tuyến IPv4)*:**
   - Bản thân NAT không thay thế cho định tuyến: router NAT phải có route đi tới đích (ví dụ Default Route ra ISP), và các router ngoài Internet phải biết đường định tuyến ngược về dải **Inside Global** (ví dụ `200.1.1.0/24`), đồng thời mạng nội bộ phải biết đường về router NAT.

---

## Thuật ngữ trọng tâm *(Key Terms – Anh / Việt)*

| Thuật ngữ Tiếng Anh *(English Term)* | Nghĩa Tiếng Việt *(Vietnamese Meaning)* |
| :--- | :--- |
| **Network Address Translation (NAT)** | Biên dịch địa chỉ mạng (chuyển đổi giữa IP Private và IP Public). |
| **CIDR (Classless Inter-Domain Routing)** | Định tuyến liên miền không phân lớp, hỗ trợ chia khối IP linh hoạt và tổng hợp tuyến đường. |
| **RFC 1918 Private Address Space** | Không gian địa chỉ IPv4 riêng tư (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`). |
| **Inside Local** | Địa chỉ IP thực của thiết bị nội bộ khi gói tin di chuyển trong mạng nội bộ (thường là Private IP). |
| **Inside Global** | Địa chỉ IP đại diện cho thiết bị nội bộ khi gói tin đi ra ngoài Internet (thường là Public IP). |
| **Outside Global** | Địa chỉ IP thực của thiết bị đích nằm bên ngoài mạng doanh nghiệp (Public IP bên ngoài). |
| **Outside Local** | Địa chỉ đại diện cho thiết bị bên ngoài khi gói tin đi trong mạng nội bộ (chỉ dùng trong Destination NAT). |
| **Static NAT** | Biên dịch NAT tĩnh theo tỷ lệ cố định 1-đối-1 giữa Inside Local và Inside Global. |
| **Dynamic NAT** | Biên dịch NAT động, cấp phát tạm thời một IP từ NAT Pool cho các host khớp ACL. |
| **NAT Pool** | Nhóm các địa chỉ Public IPv4 được cấu hình sẵn để cấp phát cho Dynamic NAT hoặc PAT. |
| **PAT / NAT Overload** | Port Address Translation – dịch cả IP và Port nguồn, cho phép nhiều host dùng chung một IP Public. |
| **Extended Translation** | Bản ghi dịch NAT có kèm thông tin giao thức (TCP/UDP) và số hiệu cổng (Port). |
| **Hits / Misses** | Số lần gói tin khớp sẵn bảng NAT (**Hits**) và số lần chưa có trong bảng cần tạo mới/thất bại (**Misses**). |

---

[← Quay lại Mục lục](../README.md)
