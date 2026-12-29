# Chapter 08: DHCP Snooping and ARP Inspection *(DHCP Snooping và Kiểm tra ARP)*

---

## Mục tiêu chương học (Objectives)

- Cấu hình các tính năng bảo mật Layer 2 (**Layer 2 Security Features**):
  - **DHCP Snooping** *(Giám sát và lọc thông điệp DHCP)*
  - **Dynamic ARP Inspection — DAI** *(Kiểm tra gói tin ARP động)*
  - *(Liên hệ tổng quan cùng nhóm với **Port Security** — Bảo mật cổng)*

---

## Phần 1: DHCP Snooping *(Giám sát DHCP)*

### 1.1. DHCP Snooping là gì? (DHCP Snooping Overview)

- Hoạt động tương tự như một **tường lửa (Firewall)** hoặc **Access Control List (ACL)** ở nhiều khía cạnh.
- Theo dõi các thông điệp đi vào (**incoming messages**) trên tất cả các cổng hoặc một số cổng nhất định trên Switch.
- Chỉ kiểm tra các thông điệp **DHCP** và **bỏ qua toàn bộ các thông điệp không phải DHCP (non-DHCP messages)**.
- Logic xử lý của **DHCP Snooping**: cho phép thông điệp đi qua (**allow**) hoặc loại bỏ thông điệp (**discard**).
- Dựa trên khái niệm **cổng tin cậy (Trusted Ports)** và **cổng không tin cậy (Untrusted Ports)** để quyết định thông điệp DHCP nào được phép đi qua.

---

### 1.2. Nguyên lý cơ bản: Cổng Client là Untrusted (Client Ports are Untrusted)

Theo mặc định khi bật DHCP Snooping, **tất cả các cổng đều là Untrusted**. Quản trị viên chỉ cấu hình **Trusted** cho các cổng nối tới thiết bị hạ tầng hợp lệ (như DHCP Server thật, Router làm DHCP Relay Agent hoặc đường trunk nối lên Switch khác).

```text
         TRUSTED (Tin cậy)        |      UNTRUSTED (Không tin cậy)
+-------------------------------+ | +------------------------------+
|  [SW1 Uplink] ----------------+ | +---------------- [PC Client]  |
|                               | | |                              |
|  [Router R1]  -----> [ SW1 ] -+-|-+---------------- [PC Client]  |
|                               | | |                              |
|  [DHCP Server] ---------------+ | +---------------- [Access Pt]  |
+-------------------------------+ |                       (( ))    |
                                  |                     [Tablet]   |
```

- **Vùng Trusted:** Đường kết nối tới Switch uplink (`SW1`), Router (`R1`), và **DHCP Server** hợp lệ.
- **Vùng Untrusted:** Các cổng kết nối tới thiết bị đầu cuối (**PC**, **Access Point**, thiết bị không dây...).

---

### 1.3. Tấn công DHCP giả mạo & Man-in-the-Middle (DHCP Attack & MitM)

#### Bước 1: DHCP Server giả mạo cấp IP hợp lệ nhưng sai Default Gateway

Kẻ tấn công cắm một **Spurious/Rogue DHCP Server** (DHCP Server giả mạo) vào mạng nội bộ và trả lời nhanh hơn DHCP Server thật.

```text
[R2]--(Cloud)--[R1] 10.1.1.1 -- [SW1] ----------------- [PC1]
 |                                |                       ^
[Trusted                    10.1.1.2                      |
 DHCP Server]                     |     (1) DHCP Req      |
                         [Spurious DHCP] -----> (2) ------+
                             Server          IP: 10.1.1.11
                                             GW: 10.1.1.2
```

1. **Bước (1):** `PC1` gửi broadcast xin cấp IP (`DHCP Discover/Request`).
2. **Bước (2):** `Spurious DHCP Server` (`10.1.1.2`) phản hồi cấp cho `PC1` địa chỉ IP hợp lệ `10.1.1.11`, nhưng gán **Default Gateway sai** là `10.1.1.2` (thay vì địa chỉ thật của `R1` là `10.1.1.1`).

#### Bước 2: Hậu quả — Tấn công xen giữa (Man-in-the-Middle Attack)

```text
[R2]--(Cloud)--[R1] 10.1.1.1 <--(2)-- [SW1] <--(1)-- [PC1]
                                        |          10.1.1.11
                                  10.1.1.2         GW=10.1.1.2
                                        |
                         [Attacker: Man-in-the-Middle]
```

1. **Bước (1):** Khi `PC1` gửi lưu lượng ra mạng ngoài, gói tin được gửi tới Default Gateway giả là `10.1.1.2` (máy của kẻ tấn công).
2. **Bước (2):** Kẻ tấn công đọc/nghe lén gói tin rồi chuyển tiếp (**forward**) lưu lượng đó qua `SW1` tới Router thật `R1` (`10.1.1.1`). `PC1` vẫn truy cập mạng bình thường nên không hề hay biết dữ liệu của mình đang bị chặn bắt (**Man-in-the-Middle**).

---

### 1.4. Tổng hợp quy tắc của DHCP Snooping (Summary of Rules)

```text
   TRUSTED (Tin cậy)          SW2        UNTRUSTED (Không tin cậy)
+--------------------+   +---------+   +------------------------+
| [Server] ==DHCP==> |G1/|         |G1/| <==DHCP== [PC1]        |
|                    |0/2|   SW2   |0/3|                        |
+--------------------+   +---------+   +------------------------+
```

| Loại cổng (Port State) | Loại thông điệp DHCP (Message Type) | Hành động của Switch (Switch Action) |
| :--- | :--- | :--- |
| **Trusted** *(Tin cậy)* | Tất cả thông điệp DHCP (Client & Server) | **Approved!** *(Cho phép đi qua)* |
| **Untrusted** *(Không tin cậy)* | **DHCP Server Messages** (`Offer`, `Ack`, `Nak`) | **Rejected!** *(Loại bỏ ngay lập tức)* |
| **Untrusted** *(Không tin cậy)* | **DHCP Client: `DISCOVER` / `REQUEST`** | **Kiểm tra địa chỉ MAC:** so sánh Ethernet Source MAC với trường `chaddr` |
| **Untrusted** *(Không tin cậy)* | **DHCP Client: `RELEASE` / `DECLINE`** | **Kiểm tra Binding Table:** kiểm tra IP và cổng nguồn có khớp bảng ràng buộc không |

---

### 1.5. Kiểm tra `chaddr` và Ethernet Source MAC (Chống DHCP Starvation)

Kẻ tấn công thực hiện tấn công làm cạn kiệt dải IP (**DHCP Starvation**) bằng cách gửi hàng loạt gói `DHCP DISCOVER` với các địa chỉ MAC giả mạo khác nhau trong trường **CHADDR** (Client Hardware Address) của gói DHCP nhưng giữ nguyên địa chỉ MAC nguồn ở Ethernet Header (`S_MAC=A`).

```text
[DHCP Server] -- [SW2]                                [Attacker]
                   ^
        (1)  [X] <-|-- [Eth: S_MAC=A | DISCOVER: CHADDR=MAC1]
        (2)  [X] <-|-- [Eth: S_MAC=A | DISCOVER: CHADDR=MAC2]
        (3)  [X] <-|-- [Eth: S_MAC=A | DISCOVER: CHADDR=MAC3]
```

- Vì `S_MAC` (`A`) **không khớp** với `CHADDR` (`MAC1`, `MAC2`, `MAC3`), **DHCP Snooping** trên `SW2` sẽ từ chối và loại bỏ toàn bộ các gói tin này.

---

### 1.6. Bảng ràng buộc DHCP Snooping (DHCP Snooping Binding Table)

Khi một client hợp lệ (`PC1`) xin cấp IP thành công qua quá trình DHCP thông thường, Switch theo dõi thông điệp `DHCP ACK` từ cổng **Trusted** (`G1/0/2`) và tự động ghi nhận thông tin vào **DHCP Snooping Binding Table**.

```text
  TRUSTED                SW2                 UNTRUSTED
[Server] --- G1/0/2 --- [SW2] --- G1/0/3 --- [PC1]
         <============ DHCP =============>   MAC: 0200.1111.1111
                                             IP:  172.16.2.101
```

**SW2 DHCP Snooping Binding Table:**

| MAC | IP | VLAN | Interface |
| :--- | :--- | :--- | :--- |
| `0200.1111.1111` | `172.16.2.101` | `11` | `G1/0/3` |

---

### 1.7. Ngăn chặn gói DHCP RELEASE giả mạo từ cổng khác

Kẻ tấn công (`PC2` trên cổng `G1/0/5`) có thể gửi thông điệp `DHCP RELEASE` giả mạo để ép DHCP Server thu hồi địa chỉ IP đang cấp cho nạn nhân (`PC1` trên cổng `G1/0/3`).

```text
[DHCP Server] -- [SW2] --- G1/0/3 --- [PC1 (Normal)]
                   |
                   +------ G1/0/5 --- [PC2 (Attacker)]
                             |
                             | (1) [RELEASE: ADDR=172.16.2.101]
                             v
   +-----------------------------------+
   | DHCP Snooping Binding Table       |
   | IP: 172.16.2.101  |  Int: G1/0/3  | <-- Không khớp G1/0/5!
   +-----------------------------------+
```

1. **Bước (1):** `PC2` gửi gói `DHCP RELEASE` với `ADDR = 172.16.2.101` đi vào cổng `G1/0/5`.
2. Switch đối chiếu với **DHCP Snooping Binding Table**: địa chỉ `172.16.2.101` thuộc về cổng `G1/0/3`, không phải `G1/0/5` $\rightarrow$ **Loại bỏ gói tin**.

---

### 1.8. Mô hình mạng mẫu và Cấu hình DHCP Snooping (Configuration)

#### Mô hình mạng mẫu (Sample Network)

```text
[R1]--(Cloud)--[R2] --- G1/0/2 --- [SW2] --- G1/0/3 --- [PC1]
 |         (DHCP Relay) (Trusted)    |
[DHCP                                +------ G1/0/4 --- [PC2]
 Server]                                   (Untrusted)
```

#### Cấu hình Cisco IOS trên SW2

```ios
ip dhcp snooping
ip dhcp snooping vlan 11
no ip dhcp snooping information option
!
interface GigabitEthernet1/0/2
 ip dhcp snooping trust
```

**Giải thích từng lệnh:**
- `ip dhcp snooping`: Bật tính năng DHCP Snooping trên toàn Switch (Global).
- `ip dhcp snooping vlan 11`: Kích hoạt DHCP Snooping cho **VLAN 11**.
- `no ip dhcp snooping information option`: Tắt việc chèn **DHCP Option 82** vào gói tin DHCP trên các cổng untrusted. *(Lưu ý quan trọng khi đi thi CCNA: Nếu Switch Layer 2 bật chèn Option 82 mặc định mà Router/Relay Agent phía trên chưa cấu hình tin cậy `giaddr = 0.0.0.0`, Router có thể drop gói tin. Do đó trên Switch truy cập thường dùng lệnh này nếu không sử dụng Option 82).*
- `ip dhcp snooping trust`: Đánh dấu cổng `GigabitEthernet1/0/2` (nối tới `R2` / DHCP Relay Agent) là cổng **Trusted**. Các cổng `G1/0/3` và `G1/0/4` mặc định là **Untrusted**.

---

### 1.9. Kiểm tra trạng thái DHCP Snooping (Verification)

```text
SW2# show ip dhcp snooping
Switch DHCP snooping is enabled
Switch DHCP gleaning is disabled
DHCP snooping is configured on following VLANs:
11
DHCP snooping is operational on following VLANs:
11
Smartlog is configured on following VLANs:
none
Smartlog is operational on following VLANs:
none
DHCP snooping is configured on the following L3 Interfaces:

Insertion of option 82 is disabled
   circuit-id default format: vlan-mod-port
   remote-id: bcc4.938b.a180 (MAC)
Option 82 on untrusted port is not allowed
Verification of hwaddr field is enabled
Verification of giaddr field is enabled
DHCP snooping trust/rate is configured on the following Interfaces:

Interface                  Trusted    Allow option    Rate limit (pps)
-----------------------    -------    ------------    ----------------
GigabitEthernet1/0/2       yes        yes             unlimited
  Custom circuit-ids:
```

**Các thông số cần lưu ý trong kết quả `show ip dhcp snooping`:**
- `Switch DHCP snooping is enabled`: Đã bật toàn cục.
- `DHCP snooping is operational on following VLANs: 11`: Đang hoạt động thực tế trên VLAN 11.
- `Insertion of option 82 is disabled`: Đã tắt chèn Option 82.
- `Verification of hwaddr field is enabled`: Đang bật kiểm tra khớp địa chỉ MAC nguồn và `chaddr`.
- `GigabitEthernet1/0/2`: `Trusted = yes`, `Rate limit (pps) = unlimited`.

---

### 1.10. Cấu hình giới hạn tốc độ gói DHCP (DHCP Snooping Rate Limits)

Để chống tấn công làm ngập (flooding / DoS) bằng gói tin DHCP, ta giới hạn số gói DHCP tối đa mỗi giây (**packets per second — pps**) trên từng cổng. Nếu vượt ngưỡng, cổng sẽ chuyển sang trạng thái **err-disabled**.

```ios
errdisable recovery cause dhcp-rate-limit
errdisable recovery interval 30
!
interface GigabitEthernet1/0/2
 ip dhcp snooping limit rate 10
!
interface GigabitEthernet1/0/3
 ip dhcp snooping limit rate 2
```

**Giải thích:**
- `ip dhcp snooping limit rate 10`: Giới hạn tối đa **10 pps** trên cổng `G1/0/2`.
- `ip dhcp snooping limit rate 2`: Giới hạn tối đa **2 pps** trên cổng `G1/0/3` (cổng client).
- `errdisable recovery cause dhcp-rate-limit`: Cho phép tự động khôi phục cổng nếu bị err-disable do vượt rate limit DHCP.
- `errdisable recovery interval 30`: Thời gian chờ trước khi tự khôi phục là **30 giây** (mặc định thường là 300 giây).

**Kiểm tra lại giới hạn tốc độ:**

```text
SW2# show ip dhcp snooping
! Lines omitted for brevity

Interface                  Trusted    Allow option    Rate limit (pps)
-----------------------    -------    ------------    ----------------
GigabitEthernet1/0/2       yes        yes             10
  Custom circuit-ids:
GigabitEthernet1/0/3       no         no              2
  Custom circuit-ids:
```

---

## Phần 2: Dynamic ARP Inspection — DAI *(Kiểm tra ARP động)*

### 2.1. Hoạt động ARP bình thường giữa PC1 và Router R2

Sau khi `PC1` nhận được IP qua DHCP, khi muốn giao tiếp với Default Gateway (`R2`), quá trình **ARP** diễn ra bình thường như sau:

```text
172.16.2.2                                           172.16.2.101
MAC 2                                                MAC 1
[R2] ---------------- [SW2] ------------------------ [PC 1]
  |       (2) ARP Reply --->     <--- (1) ARP Request   |
  v                                                     v
ARP Table (R2): (3)                             ARP Table (PC1): (3)
+-------------------+                           +-------------------+
| IP           MAC  |                           | IP           MAC  |
| 172.16.2.101 MAC1 |                           | 172.16.2.2   MAC2 |
+-------------------+                           +-------------------+
```

1. **Bước (1):** `PC1` gửi **ARP Request** (broadcast) hỏi địa chỉ MAC của `172.16.2.2`.
2. **Bước (2):** `R2` trả lời bằng **ARP Reply** (unicast) chứa MAC của mình (`MAC 2`).
3. **Bước (3):** Cả `R2` và `PC1` cập nhật bảng **ARP Table** hợp lệ của nhau.

#### Chi tiết các trường trong gói ARP Request và ARP Reply

```text
172.16.2.2                                           172.16.2.101
MAC 2                                                MAC 1
[R2] ------ G1/0/2 ------ [SW2] ------ G1/0/3 ------ [PC 1]

(1) ARP Request (PC1 -> R2):
+----------------+--------------------+--------------------+
| Ethernet       | ARP                | ARP                |
+----------------+--------------------+--------------------+
| Src MAC: MAC 1 | Origin IP:         | Origin HW: MAC 1   |
| Dst MAC: Bcast |   172.16.2.101     | Target HW: ???     |
|                | Target IP:         |                    |
|                |   172.16.2.2       |                    |
+----------------+--------------------+--------------------+

(2) ARP Reply (R2 -> PC1):
+----------------+--------------------+--------------------+
| Ethernet       | ARP                | ARP                |
+----------------+--------------------+--------------------+
| Src MAC: MAC 2 | Origin IP:         | Origin HW: MAC 2   |
| Dst MAC: MAC 1 |   172.16.2.2       | Target HW: MAC 1   |
|                | Target IP:         |                    |
|                |   172.16.2.101     |                    |
+----------------+--------------------+--------------------+
```

---

### 2.2. Tấn công đầu độc ARP (ARP Poisoning / Spoofing & MitM)

#### Kẻ tấn công gửi ARP Reply giả mạo làm sai bảng ARP trên R2

```text
172.16.2.11                                          172.16.2.101
MAC 2                                                MAC 1
[R2] ---------------- [SW2] --- G1/0/3 ------------- [PC 1]
  |                     |
  | (2) R2 ARP Table    +------ G1/0/5 ------------- [PC A] (MAC A)
  | +--------------------+                             |
  | | IP           MAC   |     (1) ARP Reply           |
  | | 172.16.2.101 ~MAC1~| <== [IP=172.16.2.101, MAC=MAC A]
  | |              MAC A |
  | +--------------------+
```

1. **Bước (1):** Máy kẻ tấn công (`PC A`, sở hữu `MAC A`) gửi gói **ARP Reply** giả mạo (thường là **Gratuitous ARP** — ARP tự nguyện không cần có Request trước) khai báo rằng IP `172.16.2.101` (IP của `PC1`) có địa chỉ MAC là `MAC A`.
2. **Bước (2):** `R2` tin vào gói ARP Reply này và ghi đè bảng ARP của mình: `172.16.2.101` từ ~~`MAC 1`~~ thành `MAC A`.

#### Hậu quả: Tấn công Man-in-the-Middle từ Gratuitous ARP

```text
172.16.2.11                                          172.16.2.101
MAC 2                                                MAC 1
[R2] -------------------- [SW2] -------------------- [PC 1]
  |                         |       <--- (1) To MAC 2 --+
  |   (2) To MAC A          |
  +--------------------> [PC A] --- (4) To MAC 1 -----> [PC 1]
                         (MAC A)
                    (3) Man-in-the-Middle
```

1. **Bước (1):** `PC1` gửi lưu lượng đi tới `MAC 2` (`R2`).
2. **Bước (2):** Khi `R2` gửi phản hồi về cho `172.16.2.101`, `R2` tra bảng ARP thấy `MAC A` nên đóng gói frame gửi tới `To MAC A`.
3. **Bước (3):** `SW2` chuyển frame cho `PC A` — kẻ tấn công đóng vai trò **Man-in-the-Middle**.
4. **Bước (4):** `PC A` đọc/ghi nhận dữ liệu rồi chuyển tiếp frame tới `To MAC 1` (`PC 1`) để che giấu cuộc tấn công.

---

### 2.3. Cơ chế lọc của Dynamic ARP Inspection (DAI Filtering)

#### Kiểm tra dựa trên DHCP Snooping Binding Table

**Dynamic ARP Inspection (DAI)** sử dụng **DHCP Snooping Binding Table** làm cơ sở dữ liệu đối chiếu hợp lệ trên các cổng **Untrusted** (và bỏ qua kiểm tra trên cổng **Trusted**).

```text
172.16.2.11                                          172.16.2.101
MAC 2                                                MAC 1
[R2] ---------------- [SW2] --- G1/0/3 ------------- [PC 1]
                        |
                        +------ G1/0/5 ------------- [PC A] (MAC A)
                                                       |
   DHCP Snooping Binding Table     (1) ARP Msg         |
  +---------------------------+    origin=172.16.2.101 |
  | MAC    IP           Int.  | <- origin=MAC A -------+
  | MAC 1  172.16.2.101 G1/0/3|
  +---------------------------+
               ^
               |--- (2) No Match! (Không khớp -> Loại bỏ) ---+
```

1. **Bước (1):** `PC A` gửi thông điệp ARP khai báo `origin IP = 172.16.2.101` và `origin MAC = MAC A`.
2. **Bước (2):** DAI tra cứu bảng **DHCP Snooping Binding Table**, thấy `172.16.2.101` phải gắn với `MAC 1` (trên cổng `G1/0/3`), **không khớp (No Match)** $\rightarrow$ DAI lập tức loại bỏ gói ARP.

#### Kiểm tra tùy chọn địa chỉ MAC nguồn/đích và IP (Optional DAI Checks)

Ngoài việc đối chiếu với DHCP Snooping Binding Table, DAI có thể bật thêm các bước kiểm tra nâng cao trên gói tin ARP:

```text
         Source MAC to ARP Origin Check
            +------------------------+
            |                        |
            v                        v
+----------------+-------------+-------------+
| Source MAC     | Origin IP   | Origin HW   |
| MAC 2          | 172.16.2.2  | MAC 2       |
+----------------+-------------+-------------+
| Dest. MAC      | Target IP   | Target HW   |
| MAC 1          | 172.16.2.101| MAC 1       |
+----------------+-------------+-------------+
 Ethernet Header          ARP Message
```

- **Source MAC Validation (`src-mac`):** Kiểm tra **Source MAC** trong Ethernet Header có trùng với **Origin HW (Sender MAC)** trong phần ARP Message hay không.
- **Destination MAC Validation (`dst-mac`):** Kiểm tra **Dest. MAC** trong Ethernet Header có trùng với **Target HW (Target MAC)** trong phần ARP Reply hay không.
- **IP Address Validation (`ip`):** Kiểm tra các địa chỉ IP bất thường/không hợp lệ trong phần thân gói ARP (như `0.0.0.0`, `255.255.255.255`, hoặc địa chỉ Multicast).

---

### 2.4. Mô hình mạng mẫu và Cấu hình DAI (DAI Configuration)

#### Mô hình mạng mẫu (Sample Network)

```text
[R1]--(Cloud)--[R2] --- G1/0/2 --- [SW2] --- G1/0/3 --- [PC1]
 |         (DHCP Relay) (Trusted)    |
[DHCP                                +------ G1/0/4 --- [PC2]
 Server]                                   (Untrusted)
```

#### Cấu hình riêng IP ARP Inspection trên SW2

```ios
ip arp inspection vlan 11
!
interface GigabitEthernet1/0/2
 ip arp inspection trust
```

#### Cấu hình đầy đủ kết hợp DHCP Snooping và DAI (Recommended)

Vì DAI phụ thuộc vào **DHCP Snooping Binding Table** (nếu không dùng static ARP ACL), ta cần cấu hình đồng thời cả **DHCP Snooping** và **DAI**:

```ios
ip arp inspection vlan 11
ip dhcp snooping
ip dhcp snooping vlan 11
no ip dhcp snooping information option
!
interface GigabitEthernet1/0/2
 ip dhcp snooping trust
 ip arp inspection trust
```

*(Lưu ý: Trạng thái **Trusted/Untrusted** của DHCP Snooping và DAI là **độc lập với nhau** — cấu hình `ip dhcp snooping trust` không tự động bật `ip arp inspection trust`, nên phải khai báo cả hai lệnh trên cổng uplink `G1/0/2`.)*

---

### 2.5. Kiểm tra trạng thái DAI và Kết quả chặn tấn công ARP

#### Kiểm tra trạng thái DAI và bảng Binding

```text
SW2# show ip arp inspection

Source Mac Validation      : Disabled
Destination Mac Validation : Disabled
IP Address Validation      : Disabled

Vlan     Configuration    Operation   ACL Match          Static ACL
----     -------------    ---------   ---------          ----------
  11     Enabled          Active

Vlan     ACL Logging      DHCP Logging      Probe Logging
----     -----------      ------------      -------------
  11     Deny             Deny              Off

Vlan      Forwarded     Dropped     DHCP Drops      ACL Drops
----      ---------     -------     ----------      ---------
  11             59           0              0              0

Vlan   DHCP Permits    ACL Permits  Probe Permits   Source MAC Failures
----   ------------    -----------  -------------   -------------------
  11              7              0             49                     0

Vlan   Dest MAC Failures   IP Validation Failures   Invalid Protocol Data
----   -----------------   ----------------------   -----------------------
  11                   0                        0                       0
```

```text
SW2# show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  --------------------
02:00:11:11:11:11   172.16.2.101     86110       dhcp-snooping   11   GigabitEthernet1/0/3
02:00:22:22:22:22   172.16.2.102     86399       dhcp-snooping   11   GigabitEthernet1/0/4
Total number of bindings: 2
```

#### Nhật ký hệ thống (Syslog) và thống kê khi xảy ra tấn công ARP

Khi `PC2` (`0200.2222.2222` trên cổng `Gi1/0/4`) giả mạo gửi ARP Request tự nhận mình là IP `172.16.2.101` (vốn thuộc về `PC1` trên `Gi1/0/3`), Switch ghi log và chặn lại:

```text
Jul 25 14:28:20.763: %SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Req) on Gi1/0/4, vlan 11.([0200.2222.2222/172.16.2.101/0000.0000.0000/172.16.2.1/09:28:20 EST Thu Jul 25 2019])

SW2# show ip arp inspection statistics

Vlan      Forwarded     Dropped     DHCP Drops      ACL Drops
----      ---------     -------     ----------      ---------
  11             59          17             17              0

Vlan   DHCP Permits    ACL Permits  Probe Permits   Source MAC Failures
----   ------------    -----------  -------------   -------------------
  11              7              0             49                     0

Vlan   Dest MAC Failures   IP Validation Failures   Invalid Protocol Data
----   -----------------   ----------------------   -----------------------
  11                   0                        0                       0
```

- Thông báo `%SW_DAI-4-DHCP_SNOOPING_DENY` cho thấy rõ: MAC `0200.2222.2222` gửi ARP giả IP `172.16.2.101` đi vào `Gi1/0/4`, VLAN 11 đã bị từ chối.
- Cột `Dropped` và `DHCP Drops` tăng lên `17`.

---

### 2.6. Giới hạn tốc độ gói ARP (Configuring ARP Inspection Rate Limits)

Theo mặc định, DAI áp dụng giới hạn **15 gói ARP/giây (15 pps)** với **Burst Interval = 1 giây** trên các cổng **Untrusted** (và **không giới hạn** trên cổng **Trusted**). Nếu vượt quá ngưỡng này, cổng sẽ chuyển sang trạng thái **err-disabled**.

```ios
errdisable recovery cause dhcp-rate-limit
errdisable recovery cause arp-inspection
errdisable recovery interval 30
!
interface GigabitEthernet1/0/2
 ip dhcp snooping limit rate 10
 ip arp inspection limit rate 8
!
interface GigabitEthernet1/0/3
 ip dhcp snooping limit rate 2
 ip arp inspection limit rate 8 burst interval 4
```

**Giải thích:**
- `errdisable recovery cause arp-inspection`: Tự động khôi phục cổng nếu bị err-disable do vượt rate limit của DAI.
- `ip arp inspection limit rate 8`: Giới hạn **8 pps** (áp dụng cả cho cổng Trusted `G1/0/2` khi được cấu hình tường minh).
- `ip arp inspection limit rate 8 burst interval 4`: Cho phép tối đa 8 pps tính trung bình trong khoảng **burst interval là 4 giây** trên `G1/0/3`.

**Kiểm tra cấu hình Rate Limit trên từng cổng:**

```text
SW2# show ip arp inspection interfaces
 Interface        Trust State     Rate (pps)    Burst Interval
 ---------------  -----------     ----------    --------------
 Gi1/0/1          Untrusted               15                 1
 Gi1/0/2          Trusted                  8                 1
 Gi1/0/3          Untrusted                8                 4
 Gi1/0/4          Untrusted               15                 1
! Lines omitted for brevity
```

---

### 2.7. Cấu hình các bước kiểm tra DAI tùy chọn (Optional DAI Message Checks)

Mặc định các kiểm tra nâng cao (`src-mac`, `dst-mac`, `ip`) đều ở trạng thái **Disabled**. Có thể bật chúng ở chế độ Global Configuration:

```text
SW2# configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.

SW2(config)# ip arp inspection validate ?
  dst-mac  Validate destination MAC address
  ip       Validate IP addresses
  src-mac  Validate source MAC address

SW2(config)# ip arp inspection validate src-mac
SW2(config)# ^Z
SW2#
SW2# show ip arp inspection

Source Mac Validation      : Enabled
Destination Mac Validation : Disabled
IP Address Validation      : Disabled
```

> **Lưu ý khi thi CCNA:** Nếu cấu hình nhiều tùy chọn `ip arp inspection validate` trên các dòng lệnh riêng biệt, dòng lệnh sau có thể ghi đè dòng trước; hãy nhập tất cả trên **một dòng lệnh duy nhất** (ví dụ: `ip arp inspection validate src-mac dst-mac ip`) nếu muốn bật đồng thời nhiều kiểm tra.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ Tiếng Anh (English Term) | Giải thích Tiếng Việt (Vietnamese Meaning) |
| :--- | :--- |
| **DHCP Snooping** | Tính năng bảo mật Layer 2 giám sát và lọc các thông điệp DHCP nhằm ngăn chặn DHCP Server giả mạo và tấn công cạn kiệt IP. |
| **Trusted Port** | Cổng tin cậy; cho phép mọi thông điệp DHCP (kể cả từ Server) và bỏ qua kiểm tra DAI. |
| **Untrusted Port** | Cổng không tin cậy (mặc định); chặn thông điệp từ DHCP Server và kiểm tra chặt chẽ gói tin DHCP Client / ARP. |
| **Spurious / Rogue DHCP Server** | Máy chủ DHCP giả mạo được kẻ tấn công cắm vào mạng để cấp sai Default Gateway hoặc DNS. |
| **Man-in-the-Middle (MitM)** | Kiểu tấn công xen giữa, kẻ tấn công đứng giữa luồng giao tiếp của nạn nhân và gateway để nghe lén hoặc chỉnh sửa dữ liệu. |
| **DHCP Snooping Binding Table** | Bảng cơ sở dữ liệu do Switch tự động xây dựng lưu trữ cặp ánh xạ **MAC – IP – Lease – VLAN – Interface** của các client DHCP hợp lệ. |
| **CHADDR (Client Hardware Address)** | Trường địa chỉ phần cứng (MAC) của client nằm bên trong phần tải của thông điệp DHCP. |
| **DHCP Option 82** | Tùy chọn chèn thông tin relay agent (circuit-id, remote-id) vào gói DHCP; thường tắt (`no ip dhcp snooping information option`) trên Access Switch nếu không dùng. |
| **Dynamic ARP Inspection (DAI)** | Tính năng kiểm tra gói ARP động bằng cách đối chiếu thông tin ARP với **DHCP Snooping Binding Table** để chống giả mạo ARP. |
| **ARP Poisoning / Spoofing** | Tấn công đầu độc bảng ARP bằng các gói ARP Reply / Gratuitous ARP giả mạo nhằm chuyển hướng lưu lượng. |
| **Gratuitous ARP** | Gói tin ARP tự phát (không có ARP Request trước đó), thường dùng để thông báo IP-MAC nhưng cũng hay bị lợi dụng để đầu độc ARP. |
| **Rate Limit (pps) & Burst Interval** | Ngưỡng giới hạn số gói tin tối đa mỗi giây và khoảng thời gian bùng nổ; vượt ngưỡng sẽ đưa cổng vào trạng thái `err-disabled`. |
| **DAI Validation (`src-mac`, `dst-mac`, `ip`)** | Các kiểm tra bổ sung tùy chọn của DAI nhằm đối chiếu MAC nguồn/đích Ethernet với phần thân gói ARP và tính hợp lệ của địa chỉ IP. |

---

[← Quay lại Mục lục](../README.md)
