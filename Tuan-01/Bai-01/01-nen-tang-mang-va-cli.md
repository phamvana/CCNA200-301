# Tuần 1 – Bài 1: Nền Tảng Mạng (OSI/TCP-IP, Cáp, Giao Diện) & Cisco IOS CLI

> **Mục tiêu buổi học (60–90 phút):** Ôn nhanh lý thuyết nền tảng theo góc nhìn đề thi CCNA 200-301 và làm chủ thao tác cơ bản trên Cisco Packet Tracer (CLI, nối cáp, đặt IP, đọc trạng thái cổng và quan sát quá trình đóng gói dữ liệu).

---

## Phần 1: Lý Thuyết Trọng Tâm (15–20 phút)

### 1. Mô hình OSI, TCP/IP & Quá trình Đóng gói (Encapsulation)

| Tầng OSI | Tên tầng | Mô hình TCP/IP | PDU (Đơn vị dữ liệu) | Giao thức / Thiết bị tiêu biểu |
| :---: | :--- | :--- | :--- | :--- |
| **7** | Application | Application | Data | HTTP/HTTPS, DNS, DHCP, SSH, SNMP |
| **6** | Presentation | Application | Data | Mã hóa (TLS/SSL), nén, định dạng |
| **5** | Session | Application | Data | Thiết lập/duy trì phiên làm việc |
| **4** | Transport | Transport | **Segment** (TCP) / Datagram (UDP) | TCP (tin cậy, Port), UDP (nhanh, không kết nối) |
| **3** | Network | Internet | **Packet** | IPv4, IPv6, ICMP, OSPF — **Router** |
| **2** | Data Link | Network Access | **Frame** | Ethernet (802.3), Wi-Fi (802.11), MAC, ARP — **Switch** |
| **1** | Physical | Network Access | **Bit** | Cáp đồng (UTP), Cáp quang (Fiber), Hub |

> **Quy tắc vàng khi gói tin đi qua Router (hay ra thi):**
> - **IP nguồn & IP đích** giữ nguyên từ đầu đến cuối (trừ khi có NAT).
> - **MAC nguồn & MAC đích** thay đổi ở **mỗi hop** (mỗi lần đi qua một Router).

---

### 2. Cáp Mạng & Giao Diện (Cabling & Interfaces)

#### A. Cáp đồng xoắn đôi (UTP – đầu RJ45, tối đa 100m)
* **Cáp thẳng (Straight-through):** Nối thiết bị **khác nhóm**:
  * PC ↔ Switch
  * Router ↔ Switch
* **Cáp chéo (Crossover):** Nối thiết bị **cùng nhóm** (truyền/nhận trên cùng cặp dây 1-2 và 3-6):
  * Switch ↔ Switch
  * Router ↔ Router
  * PC ↔ PC
  * **PC ↔ Router** *(Bẫy hay gặp trong đề thi!)*
* *Ghi chú:* Thiết bị đời mới hỗ trợ **Auto-MDIX** (tự động đảo dây), nhưng đề thi CCNA vẫn hỏi quy tắc chuẩn ở trên.

#### B. Cáp quang (Fiber Optic)
* **Multimode (MMF):** Lõi lớn hơn, nguồn phát LED, khoảng cách ngắn (~300m–550m), chi phí rẻ.
* **Single-mode (SMF):** Lõi cực nhỏ, nguồn phát Laser, khoảng cách xa (vài km – hàng chục km), chi phí cao hơn.

#### C. Tên cổng & Trạng thái cổng trên Cisco IOS
* Tốc độ theo tên cổng: `Ethernet` (10M), `FastEthernet / Fa` (100M), `GigabitEthernet / Gi` (1G), `TenGigabitEthernet / Te` (10G).
* Đọc kết quả lệnh `show ip interface brief` (`Status` = Layer 1 / `Protocol` = Layer 2):
  * `up / up`: Cổng hoạt động bình thường.
  * `administratively down / down`: Cổng đang bị tắt bằng lệnh `shutdown` *(Mặc định cổng **Router** là `shutdown`, cổng **Switch** là `no shutdown`)*.
  * `down / down`: Chưa cắm cáp, cáp hỏng, hoặc đầu bên kia đang tắt.
  * `up / down`: Lỗi Layer 2 (sai encapsulation, lỗi giao thức/keepalive, mismatch).

---

### 3. Cisco IOS CLI – Các chế độ & Bộ nhớ

* **4 chế độ CLI hay dùng nhất:**
  1. `Router>` — **User EXEC Mode** (chỉ xem cơ bản)
  2. `Router#` — **Privileged EXEC Mode** (vào bằng `enable` — chạy `show`, `ping`, lưu cấu hình)
  3. `Router(config)#` — **Global Configuration Mode** (vào bằng `configure terminal` / `conf t`)
  4. `Router(config-if)#` — **Interface Configuration Mode** (vào bằng `interface g0/0`)
* **Bộ nhớ cấu hình:**
  * `running-config` lưu trong **RAM** (mất khi tắt điện/khởi động lại).
  * `startup-config` lưu trong **NVRAM** (lưu lâu dài).
  * Lưu cấu hình: `copy running-config startup-config` (viết tắt: `copy run start` hoặc `wr`).
* **Mẹo thao tác nhanh:**
  * `Tab`: tự điền lệnh.
  * `?`: liệt kê lệnh/tham số khả dụng.
  * `do <lệnh show>`: chạy lệnh `show` ngay trong mode `(config)` mà không cần `exit`.
  * `no ip domain-lookup`: tắt tính năng phân giải DNS khi gõ sai lệnh (tránh bị treo CLI 30 giây).
  * `logging synchronous` (trong `line console 0`): không để log hệ thống chen ngang dòng lệnh đang gõ.

---

## Phần 2: Thực Hành Lab 01 trên Cisco Packet Tracer (45–50 phút)

### Sơ đồ mạng (Topology)

```text
┌───────────────────────────────────────┐
│ PC0                                   │
│ IP: 192.168.1.10/24                   │
│ GW: 192.168.1.1                       │
└───────────────────┬───────────────────┘
                    │ Fa0
                    │ Cáp thẳng (Straight-Through) — nét liền đen
                    │ Mạng LAN 1: 192.168.1.0/24
                    │ Fa0/1
┌───────────────────┴───────────────────┐
│ Switch0 (Model 2960) — Hostname: SW1  │
└───────────────────┬───────────────────┘
                    │ Gi0/1
                    │ Cáp thẳng (Straight-Through) — nét liền đen
                    │ Mạng LAN 1: 192.168.1.0/24
                    │ Gi0/0 (192.168.1.1/24)
┌───────────────────┴───────────────────┐
│ Router0 (Model 2911) — Hostname: R1   │
└───────────────────┬───────────────────┘
                    │ Gi0/1 (192.168.2.1/24)
                    │ Cáp chéo (Cross-Over) — nét đứt đen
                    │ Mạng LAN 2: 192.168.2.0/24
                    │ Fa0
┌───────────────────┴───────────────────┐
│ PC1                                   │
│ IP: 192.168.2.10/24                   │
│ GW: 192.168.2.1                       │
└───────────────────────────────────────┘
```

#### Bảng đấu nối thiết bị & cáp

| Đoạn nối | Thiết bị 1 (Cổng) | Loại cáp (Packet Tracer) | Thiết bị 2 (Cổng) | Phân mạng (Subnet) |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **PC0** (`Fa0`) | Copper Straight-Through *(Cáp thẳng – nét liền đen)* | **Switch0 / SW1** (`Fa0/1`) | `192.168.1.0/24` (LAN 1) |
| **2** | **Switch0 / SW1** (`Gi0/1`) | Copper Straight-Through *(Cáp thẳng – nét liền đen)* | **Router0 / R1** (`Gi0/0`) | `192.168.1.0/24` (LAN 1) |
| **3** | **Router0 / R1** (`Gi0/1`) | Copper Cross-Over *(Cáp chéo – nét đứt đen)* | **PC1** (`Fa0`) | `192.168.2.0/24` (LAN 2) |

### Bảng quy hoạch địa chỉ IP

| Thiết bị | Cổng (Interface) | Địa chỉ IP | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **PC0** | FastEthernet0 | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` |
| **Router0** | `GigabitEthernet0/0` | `192.168.1.1` | `255.255.255.0` | *(Không có)* |
| **Router0** | `GigabitEthernet0/1` | `192.168.2.1` | `255.255.255.0` | *(Không có)* |
| **PC1** | FastEthernet0 | `192.168.2.10` | `255.255.255.0` | `192.168.2.1` |

### Các bước thực hiện

#### Bước 1: Dựng sơ đồ & nối cáp đúng chuẩn
1. Kéo ra các thiết bị: `PC0`, `PC1`, Switch `2960`, Router `2911` (hoặc `1941`).
2. Nối cáp (dùng đúng loại cáp, **không** dùng nút tia sét tự động để luyện phản xạ):
   * `PC0 (Fa0)` ↔ `Switch0 (Fa0/1)`: **Copper Straight-Through** (nét liền đen).
   * `Switch0 (Gi0/1)` ↔ `Router0 (Gi0/0)`: **Copper Straight-Through**.
   * `Router0 (Gi0/1)` ↔ `PC1 (Fa0)`: **Copper Cross-Over** (nét đứt đen).
3. Đặt IP tĩnh cho `PC0` và `PC1` theo bảng trên (Click PC → tab **Desktop** → **IP Configuration**).

#### Bước 2: Cấu hình cơ bản trên `Switch0`
Click `Switch0` → tab **CLI** → gõ các lệnh sau (tự gõ, không copy-paste để quen tay):

```ios
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
SW1(config)# enable secret cisco123
SW1(config)# line console 0
SW1(config-line)# password cisco
SW1(config-line)# login
SW1(config-line)# logging synchronous
SW1(config-line)# exit
SW1(config)# banner motd # Cam truy cap trai phep! #
SW1(config)# end
SW1# copy running-config startup-config
```

#### Bước 3: Cấu hình cơ bản & đặt IP trên `Router0`
Click `Router0` → tab **CLI** (nếu hỏi *"Continue with configuration dialog? [yes/no]"*, gõ `no`):

```ios
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# no ip domain-lookup
R1(config)# enable secret cisco123
R1(config)# line console 0
R1(config-line)# logging synchronous
R1(config-line)# exit

R1(config)# interface gigabitEthernet 0/0
R1(config-if)# description Ket noi mang LAN 1 (SW1)
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown

R1(config-if)# interface gigabitEthernet 0/1
R1(config-if)# description Ket noi truc tiep PC1
R1(config-if)# ip address 192.168.2.1 255.255.255.0
R1(config-if)# no shutdown

R1(config-if)# do show ip interface brief
R1(config-if)# end
R1# copy running-config startup-config
```

#### Bước 4: Kiểm chứng bằng lệnh `show` và `ping`
1. Trên `R1`, kiểm tra:
   * `show ip interface brief` → cả `Gi0/0` và `Gi0/1` phải là `up / up`.
   * `show ip route` → thấy 2 tuyến `C` (Connected) cho `192.168.1.0/24` và `192.168.2.0/24`.
2. Trên `SW1`, kiểm tra:
   * `show mac address-table` → xem bảng địa chỉ MAC Switch đã học được.
3. Trên `PC0`, mở **Desktop → Command Prompt** và gõ:
   * `ping 192.168.1.1` (kiểm tra đến Default Gateway).
   * `ping 192.168.2.10` (kiểm tra sang mạng khác — chú ý gói đầu tiên thường bị timeout do ARP).

#### Bước 5: Quan sát Encapsulation (Simulation Mode)
1. Ở góc dưới bên phải Packet Tracer, chuyển từ **Realtime** sang **Simulation**.
2. Bấm **Edit Filters** → chỉ tích chọn `ICMP` và `ARP`.
3. Dùng biểu tượng lá thư (Add Simple PDU) click từ `PC0` sang `PC1`, sau đó bấm nút tiến từng bước (**Capture / Forward**).
4. Click vào lá thư tại `Switch0` và tại `Router0` → mở tab **Inbound PDU Details** và **Outbound PDU Details**:
   * **Quan sát:** Địa chỉ **IP nguồn (`192.168.1.10`) và IP đích (`192.168.2.10`) không đổi**, nhưng **MAC nguồn và MAC đích thay đổi hoàn toàn** khi rời `Router0`!

---

## Phần 3: Kiểm Tra Nhanh (Quiz)

1. Nối trực tiếp một máy tính (`PC`) vào cổng Ethernet của `Router` (giả sử thiết bị cũ không có Auto-MDIX) cần dùng cáp gì?
2. Bạn gõ `show ip interface brief` trên Router và thấy cổng `Gi0/0` báo `administratively down / down`. Nguyên nhân là gì và gõ lệnh gì để khắc phục?
3. Khi `PC0` (`192.168.1.10`) gửi gói tin đến `PC1` (`192.168.2.10`) qua `Router0`, ở chặng từ `PC0` tới `Router0`, địa chỉ **MAC đích** trong Frame là MAC của thiết bị nào?
4. Nếu bạn cấu hình xong trên Router rồi rút điện mà quên gõ `copy running-config startup-config`, điều gì sẽ xảy ra và tại sao?

---

[Sơ đồ ghi nhớ lệnh CLI →](01-so-do-ghi-nho-lenh-cli.md) | [Bài 2 →](../Bai-02/02-subnetting-ipv4-va-vlsm.md) | [← Trang chủ Repo](../../README.md)
