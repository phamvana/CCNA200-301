# Chapter 01: Introduction to TCP/IP Transport and Applications *(Giới thiệu về Tầng Giao vận và Ứng dụng TCP/IP)*

> Tài liệu học tập song ngữ Anh – Việt tổng hợp đầy đủ từ bộ slide **CCNA 200-301, Volume 2 – Chapter 1**, tối ưu hóa hiển thị trên điện thoại và GitHub.

---

## 1. Mục tiêu chương học (Objectives)

- **Compare TCP to UDP** — So sánh giao thức **TCP (Transmission Control Protocol)** và **UDP (User Datagram Protocol)**.
- **Explain the role of DHCP and DNS in the network** — Giải thích vai trò của **DHCP (Dynamic Host Configuration Protocol)** và **DNS (Domain Name System)** trong hệ thống mạng.

---

## 2. Tầng Giao vận TCP/IP (TCP/IP Transport Layer)

Tầng Giao vận (**Transport Layer**) trong mô hình TCP/IP cung cấp các cơ chế cốt lõi giúp truyền dữ liệu giữa các ứng dụng trên hai thiết bị đầu cuối:

| Function *(Chức năng)* | Description *(Mô tả tiếng Anh & Giải thích tiếng Việt)* |
| :--- | :--- |
| **Multiplexing using ports** *(Đa hợp bằng số cổng)* | Function that allows receiving hosts to choose the correct application for which the data is destined, based on the port number.<br>*Chức năng cho phép máy nhận chọn đúng ứng dụng đích cần nhận dữ liệu dựa vào số cổng (**Port Number**).* |
| **Error recovery (reliability)** *(Khôi phục lỗi / Độ tin cậy)* | Process of numbering and acknowledging data with Sequence and Acknowledgment header fields.<br>*Quá trình đánh số thứ tự (**Sequence**) và xác nhận dữ liệu (**Acknowledgment**) bằng các trường trong phần đầu gói tin (**Header**).* |
| **Flow control using windowing** *(Kiểm soát luồng bằng cửa sổ trượt)* | Process that uses window sizes to protect buffer space and routing devices.<br>*Quá trình sử dụng kích thước cửa sổ (**Window Size**) để bảo vệ bộ đệm (**Buffer Space**) của máy nhận và các thiết bị định tuyến khỏi bị quá tải.* |
| **Connection establishment and termination** *(Thiết lập và ngắt kết nối)* | Process used to initialize port numbers and Sequence and Acknowledgment fields.<br>*Quá trình khởi tạo số cổng, các trường **Sequence** và **Acknowledgment** trước khi truyền dữ liệu (và giải phóng kết nối khi truyền xong).* |
| **Ordered data transfer and data segmentation** *(Truyền theo thứ tự và phân mảnh dữ liệu)* | Continuous stream of bytes from an upper-layer process that is "segmented" for transmission and delivered to upper-layer processes at the receiving device, with the bytes in the same order.<br>*Luồng byte liên tục từ tiến trình tầng trên được **phân mảnh (Segmented)** để truyền qua mạng và ghép lại giao cho tầng trên ở thiết bị nhận đúng theo thứ tự ban đầu.* |

> **Lưu ý cho kỳ thi CCNA:** **TCP** hỗ trợ đầy đủ cả 5 chức năng trên (hướng kết nối, tin cậy), trong khi **UDP** là giao thức phi kết nối (**Connectionless**), chủ yếu thực hiện **Multiplexing using ports** (và kiểm tra lỗi cơ bản bằng Checksum) để đạt tốc độ cao, độ trễ thấp.

---

## 3. Cấu trúc Header của TCP và UDP (TCP & UDP Headers)

### 3.1. Các trường trong TCP Header (TCP Header Fields)

Phần đầu tiêu chuẩn của gói tin TCP (**TCP Header**) có kích thước tối thiểu **20 Bytes** (gồm 5 hàng, mỗi hàng rộng **4 Bytes** = 32 bits):

```text
|<------------------------ 4 Bytes ------------------------>|
+----------------------------+------------------------------+
|     Source Port (16b)      |    Destination Port (16b)    |
+----------------------------+------------------------------+
|                  Sequence Number (32b)                    |
+-----------------------------------------------------------+
|               Acknowledgement Number (32b)                |
+--------+----------+--------+------------------------------+
| Offset | Reserved | Flags  |         Window (16b)         |
+--------+----------+--------+------------------------------+
|       Checksum (16b)       |         Urgent (16b)         |
+----------------------------+------------------------------+
```

**Giải thích các trường quan trọng:**
- **Source Port & Destination Port (Cổng nguồn & Cổng đích):** Xác định ứng dụng gửi và ứng dụng nhận (mỗi trường 2 bytes).
- **Sequence Number (Số thứ tự):** Đánh số thứ tự byte dữ liệu đầu tiên trong segment để sắp xếp lại và phát hiện mất gói.
- **Acknowledgement Number (Số xác nhận):** Cho biết số thứ tự byte tiếp theo mà bên nhận mong đợi nhận được.
- **Offset (Header Length):** Chỉ ra độ dài của TCP Header.
- **Reserved:** Các bit dự phòng (luôn đặt là 0).
- **Flag Bits (Các bit cờ):** Các cờ điều khiển kết nối như **SYN**, **ACK**, **FIN**, **RST**, **PSH**, **URG**.
- **Window (Cửa sổ nhận):** Số lượng byte mà bên nhận sẵn sàng tiếp nhận trước khi cần gửi ACK (dùng cho **Flow Control**).
- **Checksum:** Kiểm tra lỗi toàn vẹn cho header và dữ liệu TCP.
- **Urgent (Con trỏ khẩn cấp):** Dùng khi có dữ liệu khẩn cấp (khi cờ URG được bật).

### 3.2. Cấu trúc UDP Header (UDP Header)

**UDP Header** cực kỳ gọn nhẹ, chỉ có **8 Bytes** (2 hàng × **4 Bytes**), giúp giảm chi phí xử lý (**Overhead**):

```text
|<------------------------ 4 Bytes ------------------------>|
+----------------------------+------------------------------+
|     Source Port (16b)      |    Destination Port (16b)    |
+----------------------------+------------------------------+
|        Length (16b)        |        Checksum (16b)        |
+----------------------------+------------------------------+
```

- **Source Port & Destination Port:** Xác định ứng dụng nguồn và đích.
- **Length:** Tổng chiều dài của cả UDP header và phần dữ liệu (**Payload**).
- **Checksum:** Kiểm tra lỗi cho gói tin UDP (tùy chọn trong IPv4, bắt buộc trong IPv6).

---

## 4. Đa hợp bằng Số cổng và Socket (Multiplexing with Ports & Sockets)

### 4.1. Bài toán khi nhiều ứng dụng chạy đồng thời

Giả sử máy **Hannah** gửi đồng thời 3 gói tin đến máy **Jessie**, trong đó **Jessie** đang chạy cùng lúc 3 ứng dụng: **Web Server**, **Ad Application** và **Wire Application**.

```text
 [Hannah]                                        [Jessie]
    |          Web Server / Ad App / Wire App       |
----+-----------------------------------------------+----
    |                                               |
    |===[ Eth | IP | UDP | Ad Data            | Eth ]===>
    |===[ Eth | IP | TCP | Wire Transfer Data | Eth ]===>
    |===[ Eth | IP | TCP | Web Page Data      | Eth ]===>
```

> **Câu hỏi đặt ra tại Jessie:** *"Tôi nhận được 3 gói tin có cùng địa chỉ MAC nguồn và IP nguồn. Làm sao biết ứng dụng nào của tôi sẽ nhận dữ liệu trong mỗi gói tin?"*

### 4.2. Giải pháp: Dùng Destination Port để Đa hợp (Multiplexing)

Hệ điều hành sử dụng trường **Destination Port** trong header **TCP** hoặc **UDP** để phân loại dữ liệu (**Demultiplexing**) về đúng ứng dụng đích trên máy **Jessie**:

```text
 [Hannah]     Port 80  -> Web Server             [Jessie]
    |         Port 800 -> Ad Server                 |
----+         Port 9876 -> Wire Application --------+----
    |
    |===[ Eth | IP | UDP | Ad Data            | Eth ]===>
    |                 ^-- Destination Port = 800
    |
    |===[ Eth | IP | TCP | Wire Transfer Data | Eth ]===>
    |                 ^-- Destination Port = 9876
    |
    |===[ Eth | IP | TCP | Web Page Data      | Eth ]===>
                      ^-- Destination Port = 80
```

> **Jessie xử lý:** *"Tôi sẽ nhìn vào trường **Destination Port** trong phần **UDP** hoặc **TCP Header** để xác định chính xác ứng dụng đích!"*

### 4.3. Kết nối giữa các Socket (Connections Between Sockets)

Một **Socket** được định nghĩa duy nhất bởi bộ 3 thông số: **(IP Address, Transport Protocol, Port Number)** *(Địa chỉ IP, Giao thức tầng Giao vận, Số cổng)*.

```text
  Hannah (10.1.1.1)                     Jessie (10.1.1.2)
+-------+-------+-------+             +-------+-------+-------+
|  Ad   | Wire  |  Web  |             |  Ad   | Wire  |  Web  |
|  App  |  App  |Browser|             |  App  |  App  |Server |
| P:1025| P:1028| P:1030|             | P:800 | P:9876| P:80  |
+---+---+---+---+---+---+             +---+---+---+---+---+---+
|  UDP  |      TCP      |             |  UDP  |      TCP      |
+-------+---------------+             +-------+---------------+
|  IP: 10.1.1.1         |             |  IP: 10.1.1.2         |
+---+-------+-------+---+             +---+-------+-------+---+
    |       |       |                     |       |       |
    |       |       +---(TCP: 1030 -> 80)-+-------+-------+
    |       +---------(TCP: 1028 -> 9876)-+-------+
    +-----------------(UDP: 1025 -> 800)--+
```

Ba cặp kết nối Socket tương ứng trong sơ đồ:
1. `(10.1.1.1, TCP, 1030)` <---> `(10.1.1.2, TCP, 80)` *(Web Browser ↔ Web Server)*
2. `(10.1.1.1, TCP, 1028)` <---> `(10.1.1.2, TCP, 9876)` *(Wire App ↔ Wire App)*
3. `(10.1.1.1, UDP, 1025)` <---> `(10.1.1.2, UDP, 800)` *(Ad App ↔ Ad App)*

### 4.4. Bài toán tại máy Client & Ba trường xác định Header tiếp theo

#### Làm sao Host A chọn đúng ứng dụng Client khi nhận phản hồi?
Khi **Host A** mở nhiều phiên làm việc cùng lúc (nhiều tab trình duyệt, ứng dụng Email, Chat), mỗi kết nối dùng một cổng nguồn tạm thời (**Ephemeral Port**) khác nhau:

```text
[Host A] <- [Eth | IP | TCP (DPort) | HTTP+Data] <- [Web Server]
                            |
                            +--> Chọn đúng ứng dụng đích

Danh sách các cổng đang mở trên Host A:
- Browser: TCP port 49124
- Browser: TCP port 49125
- Browser: TCP port 49126
- Email:   TCP port 49127
- Chat:    TCP port 49128
```

#### Ba trường khóa xác định Header tầng kế tiếp (Three Key Fields)
Khi giải đóng gói (**De-encapsulation**), mỗi tầng dựa vào một trường định danh cụ thể để chuyển dữ liệu lên đúng giao thức hoặc ứng dụng tầng trên:

```text
         0x0800         6           49124
        +------+     +-----+      +-------+
        |      v     |     v      |       v
[PC] <- [Eth(Type) | IPv4(Pro) | TCP(DPort) | HTTP+Data] <- [Web]
```

1. **Ethernet (`Type` = `0x0800`):** Xác định payload bên trong là gói tin **IPv4**.
2. **IPv4 (`Protocol` = `6`):** Xác định payload bên trong là segment **TCP** (lưu ý: `17` là UDP).
3. **TCP (`Destination Port` = `49124`):** Xác định dữ liệu thuộc về ứng dụng **HTTP / Web Browser** tương ứng.

---

## 5. Các ứng dụng phổ biến và Well-Known Port Numbers

Bảng tổng hợp các cổng nổi tiếng (**Well-Known Ports**, từ 0–1023) bắt buộc phải ghi nhớ cho kỳ thi **CCNA 200-301**:

| Port Number *(Số cổng)* | Protocol *(Giao thức)* | Application *(Ứng dụng / Giao thức tầng trên)* |
| :--- | :--- | :--- |
| **20** | TCP | **FTP Data** *(Truyền dữ liệu FTP)* |
| **21** | TCP | **FTP Control** *(Điều khiển phiên FTP)* |
| **22** | TCP | **SSH** *(Secure Shell — Quản trị từ xa mã hóa)* |
| **23** | TCP | **Telnet** *(Quản trị từ xa không mã hóa)* |
| **25** | TCP | **SMTP** *(Simple Mail Transfer Protocol — Gửi email)* |
| **53** | UDP, TCP | **DNS** *(Domain Name System — Phân giải tên miền)* |
| **67, 68** | UDP | **DHCP (Server, Client)** *(Cấp phát địa chỉ IP động)* |
| **69** | UDP | **TFTP** *(Trivial FTP — Truyền file nhẹ)* |
| **80** | TCP | **HTTP (WWW)** *(Truyền tải trang web)* |
| **110** | TCP | **POP3** *(Post Office Protocol v3 — Nhận email)* |
| **161** | UDP | **SNMP** *(Simple Network Management Protocol — Giám sát mạng)* |
| **443** | TCP | **SSL / HTTPS** *(Truyền tải web bảo mật)* |
| **514** | UDP | **Syslog** *(Ghi nhận nhật ký hệ thống tập trung)* |

> **Vai trò của DHCP (Dynamic Host Configuration Protocol):** Dùng UDP port **67 (Server)** và **68 (Client)** để tự động cấp phát **IP Address**, **Subnet Mask**, **Default Gateway** và địa chỉ **DNS Server** cho các thiết bị đầu cuối khi tham gia mạng.

---

## 6. Cơ chế hoạt động chi tiết của TCP

### 6.1. Thiết lập kết nối TCP — Bắt tay 3 bước (TCP Connection Establishment / 3-Way Handshake)

Trước khi truyền dữ liệu, **Web Browser** (Client, cổng nguồn `49155`) và **Web Server** (cổng đích `80`) thực hiện quy trình **3-Way Handshake**:

```text
Web Browser (Port 49155)                   Web Server (Port 80)
          |                                          |
          |--- 1. SYN, DPORT=80, SPORT=49155 ------->|
          |                                          |
          |<-- 2. SYN, ACK, DPORT=49155, SPORT=80 ---|
          |                                          |
          |--- 3. ACK, DPORT=80, SPORT=49155 ------->|
          |                                          |
```

1. **Bước 1 (`SYN`):** Client gửi cờ `SYN` đến Server (`DPORT=80`, `SPORT=49155`) để yêu cầu mở kết nối và đồng bộ hóa số thứ tự (**Sequence Number**).
2. **Bước 2 (`SYN, ACK`):** Server phản hồi bằng cả hai cờ `SYN` và `ACK` (`DPORT=49155`, `SPORT=80`) để xác nhận yêu cầu của Client và gửi lại Sequence Number của phía Server.
3. **Bước 3 (`ACK`):** Client gửi cờ `ACK` (`DPORT=80`, `SPORT=49155`) xác nhận đã nhận `SYN` của Server. Kết nối sẵn sàng truyền dữ liệu.

### 6.2. Ngắt kết nối TCP — Bắt tay 4 bước (TCP Connection Termination / 4-Way Handshake)

Khi kết thúc phiên làm việc, hai thiết bị (**PC**) thực hiện ngắt kết nối độc lập theo từng chiều bằng cờ **FIN**:

```text
         PC 1                                       PC 2
          |                                          |
          |--- 1. ACK, FIN ------------------------->|
          |<-- 2. ACK -------------------------------|
          |<-- 3. ACK, FIN --------------------------|
          |--- 4. ACK ------------------------------>|
          |                                          |
```

1. **PC 1** gửi `ACK, FIN` báo hiệu không còn dữ liệu gửi đi.
2. **PC 2** trả lời `ACK` xác nhận đã nhận được yêu cầu đóng chiều truyền từ PC 1.
3. **PC 2** gửi `ACK, FIN` báo hiệu chiều truyền ngược lại cũng kết thúc.
4. **PC 1** trả lời `ACK` để hoàn tất việc đóng kết nối hai chiều.

### 6.3. Xác nhận dữ liệu không lỗi (TCP Acknowledgement Without Errors)

TCP sử dụng cơ chế **Forward Acknowledgment (Expectational ACK)** — số **ACK** phản hồi chính là số thứ tự byte **tiếp theo** mà bên nhận mong đợi:

```text
Web Browser                                      Web Server
     |                                                |
     |--- 1000 Bytes of Data, Sequence = 1000 ------->|
     |--- 1000 Bytes of Data, Sequence = 2000 ------->|
     |--- 1000 Bytes of Data, Sequence = 3000 ------->|
     |                                                |
     |                   (1) Đã nhận đủ 3000 Bytes    |
     |                       (1000–3999) -> Gửi ACK   |
     |<-- No Data, Acknowledgment = 4000 -------------|
```

- Trình duyệt gửi 3 segment liên tiếp, mỗi segment chứa **1000 Bytes**: `SEQ=1000` (bytes 1000–1999), `SEQ=2000` (bytes 2000–2999), và `SEQ=3000` (bytes 3000–3999).
- Web Server nhận đủ cả 3000 bytes, nên gửi lại gói tin `ACK = 4000` (nghĩa là: *"Tôi đã nhận đến byte 3999, hãy gửi tiếp từ byte 4000"*).

### 6.4. Khôi phục lỗi khi mất gói (TCP Acknowledgment with Errors)

Khi một segment bị mất trên đường truyền, bên nhận vẫn giữ các gói đến sau nhưng chỉ gửi **ACK** yêu cầu đúng byte đầu tiên bị thiếu:

```text
Web Browser                                      Web Server
     |                                                |
     |--- 1000 Bytes Data, SEQ = 1000 --------------->|
     |--- 1000 Bytes Data, SEQ = 2000 ---X (Mất!)     |
     |--- 1000 Bytes Data, SEQ = 3000 --------------->|
     |                                                |
     |                (1) Đã nhận 1000-1999 & 3000-3999
     |                    Yêu cầu gửi lại 2000!       |
     |<-- No Data, ACK = 2000 ------------------------|
     |                                                |
  (2) Mất SEQ = 2000 -> Gửi lại!                      |
     |--- 1000 Bytes Data, SEQ = 2000 --------------->|
     |                                                |
     |                (3) Đã nhận 2000-2999, có sẵn   |
     |                    3000-3999 -> Hỏi 4000 tiếp! |
     |<-- No Data, ACK = 4000 ------------------------|
```

1. Web Server nhận được `1000–1999` và `3000–3999`, phát hiện thiếu `2000–2999` nên gửi `ACK = 2000`.
2. Web Browser nhận `ACK = 2000`, biết segment `SEQ = 2000` bị mất nên thực hiện truyền lại (**Retransmit**).
3. Web Server nhận được `2000–2999`, ghép cùng `3000–3999` đã lưu sẵn trong bộ đệm, rồi phản hồi `ACK = 4000`.

### 6.5. Cơ chế cửa sổ trượt TCP (TCP Windowing / Flow Control)

**Windowing** kiểm soát số byte tối đa mà bên gửi được phép truyền liên tục trước khi phải dừng lại chờ `ACK`, giúp điều chỉnh tốc độ linh hoạt theo khả năng xử lý của bên nhận:

```text
Web Browser                                      Web Server
     |                                                |
     |<-- ACK=1000, Window=3000 ----------------------|
  (1) Nhận Window mới = 3000                          |
     |--- SEQ=1000 (1000 Bytes) --------------------->|
     |--- SEQ=2000 (1000 Bytes) --------------------->|
     |--- SEQ=3000 (1000 Bytes) --------------------->|
  (2) Đã gửi đủ 3000 Bytes -> Phải chờ ACK            |
     |                                                |
     |                (3) Gửi ACK=4000, cấp Window=4000
     |<-- ACK=4000, Window=4000 ----------------------|
  (4) Nhận được ACK và Window lớn hơn (4000)!         |
```

1. Server cấp **Window = 3000** bytes kèm `ACK = 1000`.
2. Browser gửi liên tiếp 3 segment (`SEQ=1000`, `2000`, `3000` = 3000 bytes) rồi phải tạm dừng chờ xác nhận.
3. Server xử lý tốt nên gửi `ACK = 4000` đồng thời tăng kích thước cửa sổ lên **Window = 4000** bytes.
4. Browser nhận được `ACK` và tiếp tục gửi nhanh hơn với hạn mức 4000 bytes mới.

---

## 7. Ứng dụng Web, URI, DNS và HTTP

### 7.1. Cấu trúc của một URI (Structure of a URI Used to Retrieve a Web Page)

Một **URI (Uniform Resource Identifier)** dùng để truy xuất tài nguyên web gồm 3 thành phần chính:

```text
Formal (URI):   Scheme        Authority          Path
                  |               |               |
                  v               v               v
                http://  www.certskills.com     /blog
                  ^               ^               ^
                  |               |               |
Example (Web): Protocol     Server's Name      Web Page
```

- **Scheme (`http://`):** Giao thức sử dụng (**Protocol**).
- **Authority (`www.certskills.com`):** Tên miền hoặc địa chỉ của máy chủ (**Server's Name**).
- **Path (`/blog`):** Đường dẫn đến trang web hoặc tài nguyên cụ thể (**Web Page**).

### 7.2. Quá trình phân giải DNS và yêu cầu trang Web (DNS Resolution and Requesting a Web Page)

Khi người dùng gõ URL trên trình duyệt, thiết bị phải phân giải tên miền sang địa chỉ IP qua **DNS (UDP Port 53)** trước khi thiết lập kết nối **TCP (Port 80)** đến Web Server:

```text
[Client: 64.100.1.1]
  (1) Người dùng nhập: http://www.cisco.com/go/learningnetwork

  (2) Name Resolution Request (Client ---> DNS: 192.31.7.1)
  +-------------------+-------------------+-------------------+
  | IP Header         | UDP Header        | DNS Request       |
  | Src: 64.100.1.1   | Src Port: 1030    | What is IP addr   |
  | Dst: 192.31.7.1   | Dst Port: 53      | of www.cisco.com? |
  +-------------------+-------------------+-------------------+

  (3) Name Resolution Reply (DNS: 192.31.7.1 ---> Client)
  +-------------------+-------------------+-------------------+
  | IP Header         | UDP Header        | DNS Reply         |
  | Src: 192.31.7.1   | Src Port: 53      | IP address is     |
  | Dst: 64.100.1.1   | Dst Port: 1030    | 198.133.219.25    |
  +-------------------+-------------------+-------------------+

  (4) TCP Connection Setup (Client ---> Web: 198.133.219.25)
  +-------------------+-------------------+
  | IP Header         | TCP Header        |
  | Src: 64.100.1.1   | Src Port: 1035    |
  | Dst:198.133.219.25| Dst Port: 80, SYN |
  +-------------------+-------------------+
```

**Diễn giải 4 bước:**
1. Người dùng nhập URL `http://www.cisco.com/go/learningnetwork` vào trình duyệt trên máy Client (`64.100.1.1`).
2. Client gửi **DNS Request** qua **UDP** (`Src Port 1030` → `Dst Port 53`) đến DNS Server (`192.31.7.1`) để hỏi IP của `www.cisco.com`.
3. DNS Server phản hồi **DNS Reply** (`Src Port 53` → `Dst Port 1030`) trả về địa chỉ IP `198.133.219.25`.
4. Client bắt đầu thiết lập kết nối **TCP 3-Way Handshake** (`SYN`, `Src Port 1035` → `Dst Port 80`) tới máy chủ web `198.133.219.25`.

### 7.3. Truy vấn DNS đệ quy (Recursive DNS Lookup)

Nếu máy chủ DNS nội bộ (**Enterprise DNS**) chưa có bản ghi trong bộ nhớ đệm, nó sẽ thực hiện truy vấn qua hệ thống phân cấp DNS toàn cầu thay cho Client:

```text
[Root DNS] <=====(2)=====> +----------------+
                           | Enterprise DNS | <===(1)===[Client]
[.com TLD DNS] <===(3)===> |     Server     | ====(5)==>[Client]
                           +----------------+
[Authoritative] <==(4)===>         ^
[cisco.com DNS] -------------------+
```

1. **Bước 1:** Client gửi yêu cầu phân giải tên miền đến **Enterprise DNS**.
2. **Bước 2:** Enterprise DNS hỏi **Root DNS** và nhận thông tin trỏ tới máy chủ quản lý miền `.com`.
3. **Bước 3:** Enterprise DNS hỏi **.com TLD DNS** và nhận thông tin trỏ tới máy chủ DNS có thẩm quyền của `cisco.com`.
4. **Bước 4:** Enterprise DNS hỏi **Authoritative cisco.com DNS** và nhận địa chỉ IP chính xác của `www.cisco.com`.
5. **Bước 5:** Enterprise DNS trả kết quả địa chỉ IP cuối cùng về cho **Client**.

### 7.4. Nhiều cặp yêu cầu / phản hồi HTTP (Multiple HTTP GET Requests/Responses)

Để hiển thị hoàn chỉnh một trang web (gồm file HTML gốc và các hình ảnh, tài nguyên nhúng bên trong), **Web Browser** phải gửi nhiều lệnh **HTTP GET** nối tiếp và nhận các phản hồi **HTTP OK** tương ứng từ máy chủ `www.cisco.com`:

```text
[www.cisco.com]                      [Web Browser (Client)]
      |                                        |
      |   User Typed: http://www.cisco.com/go/ccent
      |                                        |
      |<-- HTTP GET (/go/ccent) ---------------|
      |--- HTTP OK | data: /go/ccna ---------->|
      |                                        |
      |<-- HTTP GET /graphics/logo1.gif -------|
      |--- HTTP OK | data: logo1.gif --------->|
      |                                        |
      |<-- HTTP GET /graphics/ad1.gif ---------|
      |--- HTTP OK | data: ad1.gif ----------->|
```

- Lần 1: Trình duyệt gửi `HTTP GET (/go/ccent)` và nhận mã HTML trang chủ (`HTTP OK | data: /go/ccna` theo minh họa slide).
- Lần 2 & 3: Sau khi đọc mã HTML thấy trang web có nhúng ảnh, trình duyệt tiếp tục gửi `HTTP GET /graphics/logo1.gif` và `HTTP GET /graphics/ad1.gif` để tải từng tệp ảnh qua các phản hồi `HTTP OK`.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| English Term *(Thuật ngữ tiếng Anh)* | Vietnamese Meaning *(Nghĩa tiếng Việt & Ghi chú CCNA)* |
| :--- | :--- |
| **TCP (Transmission Control Protocol)** | Giao thức điều khiển truyền vận — hướng kết nối, truyền tin cậy, có khôi phục lỗi và kiểm soát luồng. |
| **UDP (User Datagram Protocol)** | Giao thức gói dữ liệu người dùng — phi kết nối, header nhỏ (8 bytes), độ trễ thấp, không đảm bảo độ tin cậy. |
| **Multiplexing / Demultiplexing** | Đa hợp / Giải đa hợp — dùng số cổng (Port Number) để chia sẻ kết nối mạng cho nhiều ứng dụng đồng thời. |
| **Well-Known Ports** | Các số cổng chuẩn phổ biến (0–1023) gắn liền với dịch vụ mạng cố định (VD: HTTP 80, HTTPS 443, SSH 22, DNS 53). |
| **Ephemeral Port** | Số cổng tạm thời ở phía Client (dải 49152–65535 theo chuẩn IANA) được cấp động cho mỗi phiên kết nối đi ra. |
| **Socket** | Điểm cuối giao tiếp mạng được xác định bởi bộ 3: `(IP Address, Protocol, Port Number)`. |
| **3-Way Handshake** | Bắt tay 3 bước (`SYN` → `SYN-ACK` → `ACK`) dùng để thiết lập kết nối TCP. |
| **4-Way Handshake** | Quy trình ngắt kết nối TCP gồm 4 bước sử dụng cờ `FIN` và `ACK`. |
| **Sequence & Acknowledgment Number** | Số thứ tự byte dữ liệu gửi đi và số thứ tự byte tiếp theo bên nhận mong đợi (**Forward Acknowledgment**). |
| **Windowing (Flow Control)** | Cơ chế cửa sổ trượt giúp điều chỉnh lượng dữ liệu gửi đi trước khi chờ ACK nhằm tránh tràn bộ đệm bên nhận. |
| **URI (Uniform Resource Identifier)** | Định danh tài nguyên thống nhất (gồm **Scheme**, **Authority**, **Path**). |
| **DNS (Domain Name System)** | Hệ thống phân giải tên miền sang địa chỉ IP (chủ yếu dùng UDP/TCP port 53). |
| **Recursive DNS Lookup** | Truy vấn DNS đệ quy — DNS Server nội bộ tự đi hỏi lần lượt Root DNS, TLD DNS và Authoritative DNS thay cho Client. |
| **DHCP (Dynamic Host Configuration Protocol)** | Giao thức cấu hình máy chủ động (UDP port 67/68) dùng để cấp phát IP, Subnet Mask, Gateway và DNS tự động. |
| **HTTP (Hypertext Transfer Protocol)** | Giao thức truyền tải siêu văn bản (TCP port 80) hoạt động theo mô hình Request (`GET`) / Response (`OK`). |

---

[← Quay lại Mục lục](../README.md)
