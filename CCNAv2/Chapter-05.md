# Chapter 05: Securing Network Devices *(Bảo mật các thiết bị mạng)*

> Tài liệu học tập song ngữ Anh – Việt tổng hợp từ slide **CCNA 200-301, Volume 2 – Chapter 5**, tối ưu hiển thị trên điện thoại và GitHub.

---

## 1. Mục tiêu bài học (Objectives)

Sau khi hoàn thành chương này, người học nắm được các nội dung trọng tâm sau:

- **Explain the Role of Network Components** *(Giải thích vai trò của các thành phần mạng)*:
  - **Next-generation firewalls (NGFW)** *(Tường lửa thế hệ mới)* và **Intrusion Prevention System (IPS)** *(Hệ thống ngăn chặn xâm nhập)*.
- **Configure network devices for remote access using SSH** *(Cấu hình thiết bị mạng để truy cập quản trị từ xa bằng giao thức bảo mật SSH)*.
- **Configure device access control using local passwords** *(Cấu hình kiểm soát truy cập thiết bị bằng mật khẩu cục bộ – local passwords)*.

---

## 2. Ví dụ cấu hình bảo mật đăng nhập (Example Login Security Configuration)

Để bảo vệ quyền truy cập dòng lệnh (**CLI**) trên router/switch Cisco, quản trị viên cần kết hợp bảo mật cho **User EXEC Mode** (qua cổng Console/Telnet/SSH) và **Privileged EXEC Mode / Enable Mode**.

### Sơ đồ tổng quan luồng truy cập và cấu hình

```text
   [Enable: enable secret myenablepw*]
                  |
                  v
         +-----------------+
         |   Enable Mode   |
         |     (sw1#)      |
         +-----------------+
                  ^
                  |
         +-----------------+
         |    User Mode    |
         |     (sw1>)      |
         +-----------------+
           ^      ^      ^
   Telnet -+      |      +- SSH & Telnet
                  |
              [PC / User]
```

> **Lưu ý về slide gốc:** Trên slide 3 của Cisco, hộp cấu hình **Enable** có lỗi chính tả `enable secert myenablepw`. Lệnh chính xác trên Cisco IOS là `enable secret myenablepw`.

### Chi tiết các khối cấu hình trên Switch (`sw1`)

1. **Bảo vệ Enable Mode (Privileged EXEC Mode):**
   ```ios
   enable secret myenablepw
   ```
   - Yêu cầu mật khẩu khi chuyển từ `sw1>` sang `sw1#` bằng lệnh `enable`.

2. **Truy cập từ xa chỉ dùng Telnet (Mật khẩu dùng chung trên line VTY):**
   ```ios
   line vty 0 15
    transport input telnet
    login
    password mytelnetpw
   ```
   - `transport input telnet`: Chỉ cho phép kết nối Telnet vào các đường **VTY (Virtual Teletype)** từ 0 đến 15.
   - `login` + `password mytelnetpw`: Yêu cầu nhập chung một mật khẩu tĩnh (không có username). *Khuyến cáo: Telnet truyền dữ liệu dạng bản rõ (clear text), không nên dùng trong môi trường thực tế.*

3. **Truy cập từ xa hỗ trợ SSH và Telnet (Xác thực bằng tài khoản cục bộ):**
   ```ios
   username wendell secret odom
   !
   hostname sw1
   ip domain-name example.com
   crypto key generate rsa
   !
   line vty 0 15
    transport input all
    login local
   ```
   - `username wendell secret odom`: Tạo tài khoản cục bộ với mật khẩu được băm (**secret**).
   - `hostname sw1` & `ip domain-name example.com`: Bắt buộc phải cấu hình trước khi sinh cặp khóa RSA để đặt tên cho khóa (ví dụ: `sw1.example.com`).
   - `crypto key generate rsa`: Sinh cặp khóa **RSA** để kích hoạt máy chủ **SSH** trên thiết bị.
   - `transport input all`: Cho phép cả SSH và Telnet (nếu muốn an toàn tuyệt đối, dùng `transport input ssh`).
   - `login local`: Yêu cầu thiết bị xác thực bằng cơ sở dữ liệu `username` cục bộ thay vì mật khẩu chung của line.

---

## 3. Mã hóa mật khẩu với lệnh `service password-encryption`

### 3.1. Cơ chế hoạt động của `service password-encryption`

Theo mặc định trong Cisco IOS, các mật khẩu cấu hình bằng từ khóa `password` (như `line con 0`, `line vty`, `enable password`, `username ... password`) được lưu dưới dạng **bản rõ (Clear Text – Type 0)** trong file cấu hình `running-config`.

Lệnh cấu hình toàn cục **`service password-encryption`** giúp ẩn các mật khẩu bản rõ này bằng thuật toán mã hóa **Type 7**.

```ios
Switch3# show running-config | section line con 0
line con 0
 password cisco
 login

Switch3# configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch3(config)# service password-encryption
Switch3(config)# ^Z

Switch3# show running-config | section line con 0
line con 0
 password 7 070C285F4D06
 login
```

- **Trước khi bật lệnh:** `password cisco` hiển thị nguyên văn trong `running-config`, ai nhìn thấy cấu hình đều đọc được ngay.
- **Sau khi bật lệnh:** `password 7 070C285F4D06` — số **`7`** biểu thị mật khẩu đã được mã hóa kiểu Type 7 (thuật toán Vigenère yếu, dễ giải mã ngược nhưng giúp tránh việc "nhìn lén qua vai" — *shoulder surfing*).

### 3.2. Mã hóa có hiệu lực ngay; Giải mã chờ lần đổi mật khẩu tiếp theo

*(Encryption Is Immediate; Decryption Awaits Next Password Change)*

```text
[mypass] --(Enable)--> [$Tm&x@3] --(Disable)--> [$Tm&x@3]
(Clear)     [v]        (Encrypted)   [ ]       (Encrypted)
                                                    |
                                            (Change Password)
                                                    v
                                                [mypass]
                                                 (Clear)
```

- **Khi bật (`service password-encryption`):** Tất cả mật khẩu bản rõ hiện có trong cấu hình sẽ được **mã hóa ngay lập tức** sang Type 7. Mọi mật khẩu mới nhập vào sau đó cũng tự động được mã hóa.
- **Khi tắt (`no service password-encryption`):** Những mật khẩu đã mã hóa **không bị giải mã ngược** ngay lập tức mà vẫn giữ nguyên dạng Type 7. Chúng chỉ trở lại dạng bản rõ (**Clear Text**) khi bạn **thay đổi hoặc nhập lại mật khẩu** sau khi đã tắt dịch vụ này.

---

## 4. Hàm băm một chiều & Lệnh `enable secret`

### 4.1. Tính chất một chiều của hàm băm MD5 (One-Way Nature of MD5 Hash)

Khác với mã hóa hai chiều (như Type 7 có thể giải mã lại thành mật khẩu gốc), **hàm băm (Hash)** là phép biến đổi **một chiều (One-Way)**:

```text
          +----------------------------------+
          |   MD5 Hash: F(ClearText)=Secret  |
          |    (Computationally Simple!)     |
          +----------------------------------+
         /                                    \
        /                                      v
[Clear Text]                                [Secret]
        ^                                      |
         \                                    /
          +----------------------------------+
          |  F'(Secret) = ClearText          |
          |   (Computationally Difficult!)   |
          +----------------------------------+
```

- **Chiều thuận (`F(Clear Text) = Secret`):** **Dễ dàng về mặt tính toán** *(Computationally Simple!)*. Khi người dùng nhập mật khẩu đăng nhập, thiết bị tính toán nhanh giá trị băm và so sánh với chuỗi băm đang lưu.
- **Chiều ngược (`F'(Secret) = ClearText`):** **Rất khó / bất khả thi về mặt tính toán** *(Computationally Difficult!)*. Không thể dịch ngược trực tiếp từ chuỗi băm ra mật khẩu gốc.

### 4.2. Tạo và gỡ bỏ lệnh `enable secret`

```ios
Switch3(config)# enable secret fred
Switch3(config)# ^Z
Switch3# show running-config | include enable secret

enable secret 5 $1$ZGMA$e8cmvkz4UjiJhVp7.maLE1

Switch3# configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch3(config)# no enable secret
Switch3(config)# ^Z
```

- `enable secret fred`: Mặc định trên nhiều phiên bản IOS truyền thống sẽ dùng **Type 5** (MD5 kèm chuỗi muối – *salt*, ký hiệu `$1$...`).
- `no enable secret`: Xóa cấu hình `enable secret`.
- **Ghi chú CCNA:** Nếu cấu hình cả `enable password` và `enable secret`, Cisco IOS luôn ưu tiên sử dụng `enable secret` và bỏ qua `enable password`.

---

## 5. Lịch sử và các chuẩn mã hóa/băm mật khẩu trên Cisco IOS

### 5.1. Dòng thời gian các chuẩn mã hóa/băm (Timeline of Encryptions/Hashes)

```text
+--------+ +-----------+ +--------+   +--------+ +--------+
| Type 0 | |  Type 7   | | Type 5 |   | Type 4 | | Type 9 |
| Clear  | | Encrypted | |  MD5   |   | PBKDF2 | | Scrypt |
+--------+ +-----------+ +--------+   +--------+ +--------+
    |           |            |             |     +--------+
    |           |            |             |     | Type 8 |
    |           |            |             |     | PBKDF2 |
----+-----------+------------+---//---+----+-----+--------+
  1990                     1995      2010                2015
```

| Loại (Type) | Tên / Cơ chế | Thời kỳ | Đặc điểm & Mức độ an toàn |
| :---: | :--- | :---: | :--- |
| **Type 0** | **Clear** *(Bản rõ)* | ~1990 | Không mã hóa, đọc được trực tiếp trong file cấu hình. |
| **Type 7** | **Encrypted** *(Mã hóa Vigenère)* | ~1990 | Mã hóa hai chiều rất yếu của Cisco, dễ dàng giải mã ngược. |
| **Type 5** | **MD5** *(Băm MD5 có salt)* | ~1995 | Băm một chiều (`$1$`), từng phổ biến nhưng hiện nay đã lỗi thời trước tấn công brute-force bằng GPU. |
| **Type 4** | **PBKDF2** *(SHA-256)* | ~2010 | Bị phát hiện lỗi triển khai trên IOS (không đủ vòng lặp/yếu hơn mong đợi) và bị Cisco loại bỏ. |
| **Type 8** | **PBKDF2** *(SHA-256)* | ~2013+ | Chuẩn băm hiện đại, an toàn hơn nhiều so với Type 5 và Type 4. |
| **Type 9** | **Scrypt** | ~2013+ | Chuẩn băm mạnh nhất trên Cisco IOS (tiêu tốn bộ nhớ & CPU của kẻ tấn công để chống dò mật khẩu). |

### 5.2. Bảng lệnh và loại mã hóa cho `enable secret`

| Command *(Câu lệnh)* | Type *(Loại)* | Algorithm *(Thuật toán)* |
| :--- | :---: | :--- |
| `enable [algorithm-type md5] secret` *`password`* | `5` | MD5 |
| `enable algorithm-type sha256 secret` *`password`* | `8` | SHA-256 |
| `enable algorithm-type scrypt secret` *`password`* | `9` | SHA-256 *(Scrypt)* |

> **Lưu ý:** Trong bảng gốc trên slide Cisco, dòng Type 9 ghi cột Algorithm là `SHA-256` (thực tế Scrypt dùng các hàm dẫn xuất khóa kháng phần cứng dựa trên SHA-256/Salsa20).

### 5.3. Ví dụ thực tế cấu hình Type 9 trên Cisco IOS

Ví dụ mã hóa mật khẩu `"mypass1"` từ Type 5 sang **Type 9**:

```ios
R1# show running-config | include enable
enable secret 5 $1$ZSYj$725dBZmLUJ0nx8gFPTtTv0
R1# configure terminal
Enter configuration commands, one per line. End with CNTL/Z.
R1(config)# enable algorithm-type scrypt secret mypass1
R1(config)# ^Z
R1#
R1# show running-config | include enable
enable secret 9 $9$II/EeKiRW91uxE$fwYuOE5EHoii16AWv2wSywkLJ/KNeGj8uK/24B0TVU6
R1#
```

- Chuỗi bắt đầu bằng `$9$...` xác nhận mật khẩu được lưu theo chuẩn **Type 9 (Scrypt)**.

### 5.4. Bảng lệnh và loại mã hóa cho `username secret`

Tương tự `enable secret`, lệnh `username` cũng hỗ trợ chỉ định thuật toán băm bằng `algorithm-type`:

| Command *(Câu lệnh)* | Type *(Loại)* | Algorithm *(Thuật toán)* |
| :--- | :---: | :--- |
| `username` *`name`* `[algorithm-type md5] secret` *`password`* | `5` | MD5 |
| `username` *`name`* `algorithm-type sha256 secret` *`password`* | `8` | SHA-256 |
| `username` *`name`* `algorithm-type scrypt secret` *`password`* | `9` | SHA-256 *(Scrypt)* |

---

## 6. Kiểm soát truy cập VTY bằng lệnh `access-class`

*(vty Access Control Using the `access-class` Command)*

Ngoài mật khẩu, ta cần giới hạn **địa chỉ IP nguồn** được phép kết nối vào cổng quản trị từ xa (**VTY** – Telnet/SSH) bằng **Access Control List (ACL)** gắn trực tiếp lên `line vty`.

```ios
line vty 0 4
 login
 password cisco
 access-class 3 in
!
! Next command is a global command that matches IPv4 packets with
! a source address that begins with 10.1.1.
access-list 3 permit 10.1.1.0 0.0.0.255
```

- **`access-list 3 permit 10.1.1.0 0.0.0.255`**: Lệnh cấu hình toàn cục (Standard ACL số `3`) cho phép các gói tin IPv4 có địa chỉ nguồn thuộc subnet `10.1.1.0/24` (wildcard mask `0.0.0.255`). Tất cả các địa chỉ nguồn khác bị từ chối ngầm (*implicit deny*).
- **`access-class 3 in`**: Áp dụng ACL số `3` cho các phiên kết nối **đi vào (inbound)** trên các đường `line vty 0 4`.
- **Điểm cần nhớ cho kỳ thi CCNA:** Trên cổng giao diện (`interface`), ta dùng `ip access-group`; còn trên cổng quản trị (`line vty`), bắt buộc phải dùng **`access-class`**.

---

## 7. Vai trò của Firewall và Hệ thống ngăn chặn xâm nhập (IPS / NGFW)

### 7.1. Vị trí của Firewall trên đường chuyển tiếp gói tin

*(Firewall as Positioned in the Packet Forwarding Path)*

```text
[SW1]---[SW2]---[Firewall]---[Router]---( Internet )
  | \   / |
  |  \ /  |
  |  / \  |
[SW3]---[SW4]
 ||||    ||||
```

- **Firewall** được đặt trực tiếp trên đường đi của gói tin (**inline** trong packet forwarding path), nằm giữa mạng nội bộ (các Switch LAN) và mạng bên ngoài không tin cậy (Router biên hướng ra Internet) để kiểm tra và lọc lưu lượng đi qua.

### 7.2. Cho phép kết nối Outbound và ngăn chặn kết nối Inbound

*(Allowing Outbound Connections and Preventing Inbound Connections)*

```text
[Payroll Svr]--+                      +--[External User]
               |          X <-- No! --+        |
            [ SW ]---[Firewall]---[Router]--(Internet)
               |                               |
[Internal User]+----------- Yes! ------------>[Web Svr]
```

- **Outbound (Đi ra – Yes!):** Người dùng nội bộ (**Internal User**) được phép khởi tạo kết nối ra **Web Server** ngoài Internet. Firewall theo dõi trạng thái phiên (**Stateful Inspection**) để tự động cho phép các gói tin phản hồi từ Web Server quay trở về máy người dùng.
- **Inbound (Đi vào – No!):** Người dùng bên ngoài (**External User**) tìm cách khởi tạo kết nối trực tiếp từ Internet vào máy chủ nhạy cảm bên trong (như **Payroll Server** – máy chủ tính lương) sẽ bị Firewall **chặn đứng (`X`)**.

### 7.3. Sử dụng Vùng bảo mật với Firewall (Security Zones)

*(Using Security Zones with Firewalls)*

Thay vì viết luật riêng lẻ cho từng cổng vật lý, các Firewall hiện đại phân chia giao diện vào các **Vùng bảo mật (Security Zones)** như **Inside** (Tin cậy) và **Outside** (Không tin cậy):

```text
+--- Zone Inside ---+           +--- Zone Outside ---+
|  [SW1]----+       |           |       +---[R1]--+  |
|           +---[Firewall]------+-------+         +-(Internet)
|  [SW2]----+       |           |       +---[R2]--+  |
+-------------------+           +--------------------+
  Rule: Inside Can Initiate to Outside for Ports...
```

- **Zone Inside:** Chứa hạ tầng mạng nội bộ (`SW1`, `SW2`).
- **Zone Outside:** Kết nối tới các router biên (`R1`, `R2`) và mạng `Internet`.
- **Quy tắc vùng (Zone Policy):** Ví dụ, cho phép vùng **Inside** khởi tạo kết nối sang vùng **Outside** đối với các cổng dịch vụ được phê duyệt (*Inside Can Initiate to Outside for Ports...*), đồng thời chặn chiều ngược lại.

### 7.4. Sử dụng vùng DMZ cho máy chủ cần truy cập từ Internet

*(Using a DMZ for Enterprise Servers That Need to Be Accessible from the Internet)*

Khi doanh nghiệp có các máy chủ công cộng (như Web Server `www.example.com`) cần cho người dùng Internet truy cập vào, ta **không** đặt chúng trong `Zone Inside` mà đặt vào một vùng đệm cô lập gọi là **DMZ (Demilitarized Zone)**:

```text
+--- Zone Inside ---+           +--- Zone Outside ---+
|  [PC] -- Initiate -----------------------------> [Web]
|   |               |           |   |        (Internet)
|   +----------[Firewall]-------+--[Router]          |
+-------------------|-----------+--------------------+
                    |  <-- Initiate (from Outside)
             +------|------+
             |  [Web1] [Web2]  (Public Web Servers)
             |  www.example.com
             +--- Zone DMZ ----+
```

- **Zone Outside → Zone DMZ:** Cho phép người dùng từ Internet khởi tạo kết nối tới **Public Web Servers** (`www.example.com`) trong DMZ.
- **Zone Inside → Zone Outside / DMZ:** Người dùng nội bộ có thể khởi tạo kết nối ra Internet hoặc vào quản trị/truy cập DMZ.
- **Lợi ích bảo mật:** Nếu kẻ tấn công chiếm được máy chủ Web trong **Zone DMZ**, Firewall vẫn ngăn không cho chúng xâm nhập tiếp vào mạng nội bộ (`Zone Inside`).

### 7.5. IPS và Cơ sở dữ liệu chữ ký (IPS and Signature Database)

*(IPS and Signature Database)*

```text
[ Signatures DB ]  (Admin)
        |
        v (cập nhật chữ ký)
    [  IPS  ]---[Firewall]---[Router]---( Internet )
```

- **IPS (Intrusion Prevention System – Hệ thống ngăn chặn xâm nhập):** Thiết bị hoạt động nội tuyến (**inline**) kiểm tra sâu nội dung gói tin (từ Layer 3 đến Layer 7) chứ không chỉ kiểm tra IP/Port như Firewall truyền thống.
- **Signature Database (Cơ sở dữ liệu chữ ký):** Tập hợp các mẫu dấu hiệu nhận diện tấn công đã biết (malware, exploit, SQL injection, buffer overflow...). Quản trị viên / hệ thống phải thường xuyên cập nhật **Signatures** để IPS phát hiện và chủ động chặn các cuộc tấn công kịp thời.

### 7.6. Tường lửa thế hệ mới tích hợp mô-đun NGIPS (NGFW with NGIPS Module)

*(Next-Generation Firewall with Next-Generation IPS Module)*

```text
[     Talos     ]  (Threat Intel)
        |
        v (cập nhật thông tin mối đe dọa)
  [ NGIPS & NGFW ]---[Router]---( Internet )
```

- **NGFW (Next-Generation Firewall):** Tường lửa thế hệ mới kết hợp tính năng tường lửa truyền thống (Stateful Inspection) với khả năng nhận diện ứng dụng (**Application Visibility & Control**), kiểm tra sâu gói tin và tích hợp trực tiếp mô-đun **NGIPS (Next-Generation IPS)** trên cùng một thiết bị.
- **Cisco Talos:** Nhóm nghiên cứu và hệ thống tình báo mối đe dọa (**Threat Intelligence**) hàng đầu của Cisco. Talos liên tục thu thập, phân tích các mối đe dọa mới trên toàn cầu và tự động đẩy bản cập nhật chữ ký/chính sách xuống thiết bị **NGFW & NGIPS** để bảo vệ mạng theo thời gian thực.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ (English) | Nghĩa & Giải thích (Tiếng Việt) |
| :--- | :--- |
| **SSH (Secure Shell)** | Giao thức truy cập quản trị từ xa có mã hóa toàn bộ phiên làm việc (thay thế cho Telnet). |
| **VTY (Virtual Teletype)** | Các cổng dòng lệnh ảo trên thiết bị Cisco dùng cho kết nối từ xa (Telnet/SSH). |
| **`service password-encryption`** | Lệnh mã hóa tất cả mật khẩu bản rõ hiện có trong cấu hình sang dạng Type 7. |
| **Clear Text (Type 0)** | Mật khẩu lưu dưới dạng văn bản thuần, không được mã hóa hay băm. |
| **Type 7** | Kiểu mã hóa yếu (có thể giải mã ngược) dùng bởi `service password-encryption`. |
| **Hash (Hàm băm một chiều)** | Thuật toán biến đổi mật khẩu thành chuỗi cố định không thể dịch ngược về bản rõ. |
| **Type 5 / Type 8 / Type 9** | Các chuẩn băm mật khẩu `secret` trên Cisco IOS: MD5 (5), PBKDF2-SHA256 (8), Scrypt (9). |
| **`access-class`** | Lệnh gắn Standard/Extended ACL lên `line vty` để lọc IP nguồn được phép quản trị thiết bị. |
| **Security Zone** | Vùng bảo mật trên Firewall (ví dụ: `Inside`, `Outside`, `DMZ`) dùng để áp dụng chính sách theo vùng. |
| **DMZ (Demilitarized Zone)** | Vùng mạng đệm cô lập đặt các máy chủ công cộng (Web, Mail) cho phép Internet truy cập mà vẫn bảo vệ mạng nội bộ. |
| **IPS / NGIPS** | Hệ thống ngăn chặn xâm nhập (truyền thống / thế hệ mới) kiểm tra sâu gói tin dựa trên chữ ký để chặn tấn công. |
| **Signature Database** | Cơ sở dữ liệu chứa các mẫu nhận diện tấn công/mã độc dùng cho IPS. |
| **NGFW (Next-Generation Firewall)** | Tường lửa thế hệ mới tích hợp kiểm soát ứng dụng, stateful firewall và NGIPS. |
| **Cisco Talos** | Tổ chức và nền tảng tình báo mối đe dọa (Threat Intelligence) cập nhật dữ liệu bảo mật cho NGFW/NGIPS của Cisco. |

---

[← Quay lại Mục lục](../README.md)
