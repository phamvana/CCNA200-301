# Tuần 1 – Bài 2: Chia Mạng Con IPv4 (Subnetting & VLSM)

> **Mục tiêu buổi học (60–90 phút):** Làm chủ kỹ thuật tính nhẩm Subnetting IPv4 (phương pháp Bước nhảy / Magic Number) trong **dưới 1 phút/câu**, biết thiết kế IP không lãng phí bằng **VLSM**, và thực hành dựng mạng công ty 3 phòng ban trên Cisco Packet Tracer.

---

## Phần 1: Lý Thuyết Trọng Tâm & Bí Kíp Tính Nhẩm (25–30 phút)

### 1. Kiến thức IPv4 nền tảng hay ra thi

* **Cấu trúc IPv4:** Dài **32 bit**, chia làm **4 octet** (mỗi octet 8 bit, giá trị từ `0` đến `255`).
* **3 dải địa chỉ Private (RFC 1918)** *(dùng trong mạng nội bộ, không định tuyến trực tiếp ra Internet)*:

| Lớp cũ | Dải Private IP (CIDR) | Phạm vi địa chỉ | Hay gặp ở đâu? |
| :---: | :--- | :--- | :--- |
| **A** | `10.0.0.0/8` | `10.0.0.0` – `10.255.255.255` | Mạng doanh nghiệp lớn, Cloud |
| **B** | `172.16.0.0/12` | `172.16.0.0` – `172.31.255.255` | Doanh nghiệp vừa *(hay gài bẫy `172.32.x.x` là Public!)* |
| **C** | `192.168.0.0/16` | `192.168.0.0` – `192.168.255.255` | Văn phòng nhỏ, gia đình, bài Lab |

* **Địa chỉ đặc biệt cần nhớ:**
  * `127.0.0.0/8` (thường dùng `127.0.0.1`): **Loopback** (tự ping chính card mạng của mình).
  * `169.254.0.0/16`: **APIPA** (máy tính tự cấp khi xin IP từ DHCP thất bại).
* **Trong mỗi mạng con (Subnet) luôn có 2 địa chỉ KHÔNG được gán cho máy tính:**
  * **Địa chỉ đầu tiên:** **Network ID** (tên của mạng con).
  * **Địa chỉ cuối cùng:** **Broadcast** (gửi quảng bá cho toàn bộ máy trong mạng con).
  * **Số lượng IP dùng được cho thiết bị (Usable Hosts):** $2^h - 2$ *(với $h$ là số bit phần Host = $32 - \text{prefix}$)*.

---

### 2. Bảng "Thần Thánh" Tính Nhẩm Subnetting (Chỉ cần thuộc 1 bảng này!)

> **Quy tắc nhớ nhanh:** Ở một octet (8 bit), mỗi lần mượn thêm 1 bit thì **Bước nhảy (Block Size)** giảm một nửa: `128 → 64 → 32 → 16 → 8 → 4 → 2 → 1`.
> Và **Subnet Mask = `256 - Bước nhảy`**.

| Prefix (Octet 4) | Prefix (Octet 3) | Số bit mượn | Giá trị Mask của octet đang chia | Bước nhảy (Block Size) | Tổng IP (ở `/24`–`/30`) | Số Host dùng được ($2^h - 2$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `/24` | `/16` | `0` | `.0` | `256` *(1)* | `256` | `254` |
| **`/25`** | `/17` | `1` | **`.128`** | **`128`** | `128` | **`126`** |
| **`/26`** | `/18` | `2` | **`.192`** | **`64`** | `64` | **`62`** |
| **`/27`** | `/19` | `3` | **`.224`** | **`32`** | `32` | **`30`** |
| **`/28`** | `/20` | `4` | **`.240`** | **`16`** | `16` | **`14`** |
| **`/29`** | `/21` | `5` | **`.248`** | **`8`** | `8` | **`6`** |
| **`/30`** | `/22` | `6` | **`.252`** | **`4`** | `4` | **`2`** *(chuyên nối Router–Router)* |
| `/31` | `/23` | `7` | `.254` | `2` | `2` | `2` *(point-to-point RFC 3021)* |
| `/32` | `/24` | `8` | `.255` | `1` | `1` | `1` *(Host route / Local route)* |

---

### 3. Quy trình 3 bước tính nhanh mọi bài Subnetting (< 1 phút)

**Bài toán mẫu 1 (Octet 4):** Cho IP `192.168.50.137/26`. Tìm **Network ID**, **Broadcast**, và **dải Host dùng được**.

1. **Bước 1 – Xác định Octet đang chia & Bước nhảy:**
   * `/26` nằm ở **octet thứ 4** (`26 - 24 = 2` bit mượn).
   * Tra bảng: Mask = `255.255.255.192`, **Bước nhảy = `64`**.
2. **Bước 2 – Liệt kê bội số của Bước nhảy để kẹp số `137`:**
   * Các mốc mạng: `0`, `64`, **`128`**, **`192`**.
   * Số `137` nằm giữa **`128`** và **`192`**.
3. **Bước 3 – Chốt kết quả:**
   * **Network ID:** `192.168.50.128` *(mốc dưới)*
   * **Broadcast:** `192.168.50.191` *(mốc trên trừ 1: `192 - 1 = 191`)*
   * **Dải Host dùng được:** `192.168.50.129` – `192.168.50.190` *(62 máy)*

---

**Bài toán mẫu 2 (Octet 3 – rất hay ra thi CCNA!):** Cho IP `172.16.45.200/20`. Tìm **Network ID**, **Broadcast**, và **dải Host**.

1. **Bước 1:** `/20` lớn hơn `/16` và nhỏ hơn `/24` → đang chia ở **octet thứ 3** (`20 - 16 = 4` bit mượn).
   * Tra bảng 4 bit mượn: Mask = `255.255.240.0`, **Bước nhảy ở octet 3 = `16`**.
2. **Bước 2:** Kẹp số **`45`** (octet 3) bằng bội số của `16`:
   * Các mốc: `0`, `16`, **`32`**, **`48`** → `45` nằm giữa **`32`** và **`48`**.
3. **Bước 3:** Chốt kết quả *(nhớ octet 4 đi từ `.0` đến `.255`)*:
   * **Network ID:** `172.16.32.0`
   * **Mạng kế tiếp:** `172.16.48.0` → **Broadcast:** `172.16.47.255`
   * **Dải Host dùng được:** `172.16.32.1` – `172.16.47.254` ($2^{12} - 2 = 4094$ máy)

---

### 4. Chia mạng con linh hoạt (VLSM – Variable Length Subnet Mask)

> **Quy tắc vàng VLSM:** **LUÔN chia từ phòng ban cần NHIỀU IP nhất → ÍT IP nhất!** (Chia ngược từ nhỏ lên lớn sẽ bị trùng/lệch ranh giới bước nhảy).

**Đề bài thiết kế cho Lab 02:** Công ty được cấp 1 dải mạng gốc **`192.168.10.0/24`**. Hãy chia cho 3 phòng ban:
1. **Phòng Kỹ Thuật (IT):** cần **50 máy**
2. **Phòng Kinh Doanh (Sales):** cần **25 máy**
3. **Phòng Giám Đốc / Server (Mgmt):** cần **10 máy**

**Sơ đồ phân bổ trên dải `192.168.10.0/24` (từ `.0` đến `.255`):**

```text
0              63│64       95│96   111│112                          255
├────────────────┼───────────┼────────┼────────────────────────────────┤
│  LAN IT (/26)  │Sales (/27)│Mgmt/28 │       Còn dư (144 IP)          │
│  Bước nhảy: 64 │ Nhảy: 32  │Nhảy: 16│     Để mở rộng sau này         │
└────────────────┴───────────┴────────┴────────────────────────────────┘
```

**Bảng kết quả chia VLSM chi tiết:**

| Thứ tự | Phòng ban | Nhu cầu | Prefix chọn | Subnet Mask | Bước nhảy | Network ID | Dải Host dùng được | Broadcast |
| :---: | :--- | :---: | :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **IT** | 50 máy | `/26` *(62 host)* | `255.255.255.192` | `64` | `192.168.10.0` | `.1` – `.62` | `.63` |
| **2** | **Sales** | 25 máy | `/27` *(30 host)* | `255.255.255.224` | `32` | `192.168.10.64` | `.65` – `.94` | `.95` |
| **3** | **Mgmt** | 10 máy | `/28` *(14 host)* | `255.255.255.240` | `16` | `192.168.10.96` | `.97` – `.110` | `.111` |

---

## Phần 2: Thực Hành Lab 02 trên Cisco Packet Tracer (40–45 phút)

> **Lưu ý hay:** Router Cisco **2911** có sẵn **3 cổng GigabitEthernet (`Gi0/0`, `Gi0/1`, `Gi0/2`)**, nên bạn chỉ cần 1 Router `2911` là kết nối được ngay cả 3 phòng ban VLSM và ping thông lẫn nhau!

### Sơ đồ mạng (Topology)

```text
┌───────────────────────────────────────────┐
│ Router0 (Model 2911) — Hostname: R1       │
│ • Gi0/0: 192.168.10.1/26   (GW Phòng IT)  │
│ • Gi0/1: 192.168.10.65/27  (GW Sales)     │
│ • Gi0/2: 192.168.10.97/28  (GW Mgmt)      │
└───┬───────────────────────────────────────┘
    │
    ├── [Gi0/0] ──(Cáp thẳng)──▶ [Fa0/1] SW-IT (2960) [Fa0/2]
    │                                     └──(Cáp thẳng)──▶ PC-IT (Fa0)
    │                                         IP: 192.168.10.10/26
    │                                         GW: 192.168.10.1
    │
    ├── [Gi0/1] ──(Cáp thẳng)──▶ [Fa0/1] SW-Sales (2960) [Fa0/2]
    │                                     └──(Cáp thẳng)──▶ PC-Sales (Fa0)
    │                                         IP: 192.168.10.70/27
    │                                         GW: 192.168.10.65
    │
    └── [Gi0/2] ──(Cáp chéo!)──▶ PC-Mgmt (Fa0)
                                  IP: 192.168.10.100/28
                                  GW: 192.168.10.97
```

#### Bảng đấu nối thiết bị & cáp

| Đoạn nối | Thiết bị 1 (Cổng) | Loại cáp (Packet Tracer) | Thiết bị 2 (Cổng) | Phân mạng VLSM |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **R1** (`Gi0/0`) | Copper Straight-Through *(nét liền)* | **SW-IT** (`Fa0/1`) | `192.168.10.0/26` |
| **2** | **SW-IT** (`Fa0/2`) | Copper Straight-Through *(nét liền)* | **PC-IT** (`Fa0`) | `192.168.10.0/26` |
| **3** | **R1** (`Gi0/1`) | Copper Straight-Through *(nét liền)* | **SW-Sales** (`Fa0/1`) | `192.168.10.64/27` |
| **4** | **SW-Sales** (`Fa0/2`) | Copper Straight-Through *(nét liền)* | **PC-Sales** (`Fa0`) | `192.168.10.64/27` |
| **5** | **R1** (`Gi0/2`) | Copper Cross-Over *(nét đứt – ôn Bài 1!)* | **PC-Mgmt** (`Fa0`) | `192.168.10.96/28` |

### Bảng quy hoạch địa chỉ IP (VLSM)

| Thiết bị | Cổng (Interface) | Địa chỉ IP | Subnet Mask *(Quan trọng!)* | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `GigabitEthernet0/0` | `192.168.10.1` | `255.255.255.192` | *(Không có)* |
| **R1** | `GigabitEthernet0/1` | `192.168.10.65` | `255.255.255.224` | *(Không có)* |
| **R1** | `GigabitEthernet0/2` | `192.168.10.97` | `255.255.255.240` | *(Không có)* |
| **PC-IT** | `FastEthernet0` | `192.168.10.10` | `255.255.255.192` | `192.168.10.1` |
| **PC-Sales** | `FastEthernet0` | `192.168.10.70` | `255.255.255.224` | `192.168.10.65` |
| **PC-Mgmt** | `FastEthernet0` | `192.168.10.100` | `255.255.255.240` | `192.168.10.97` |

---

### Các bước thực hiện

#### Bước 1: Dựng sơ đồ, nối cáp & đặt IP cho 3 PC
1. Kéo ra: 1 Router `2911`, 2 Switch `2960`, 3 `PC`. Đổi tên hiển thị cho dễ nhìn (`R1`, `SW-IT`, `SW-Sales`, `PC-IT`, `PC-Sales`, `PC-Mgmt`).
2. Nối cáp đúng theo **Bảng đấu nối** (nhớ `R1 Gi0/2` ↔ `PC-Mgmt` dùng **cáp chéo**).
3. Đặt IP cho 3 PC (*Desktop → IP Configuration*). **Cẩn thận:** Packet Tracer mặc định tự điền Subnet Mask là `255.255.255.0` — bạn **phải sửa lại đúng Mask VLSM** (`.192`, `.224`, `.240`) theo bảng trên!

#### Bước 2: Cấu hình 3 mạng VLSM trên `R1`
Mở CLI của `R1` (tự gõ để ôn luôn lệnh Bài 1):

```ios
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# no ip domain-lookup
R1(config)# line console 0
R1(config-line)# logging synchronous
R1(config-line)# exit

R1(config)# interface g0/0
R1(config-if)# description LAN Phong IT (/26)
R1(config-if)# ip address 192.168.10.1 255.255.255.192
R1(config-if)# no shutdown

R1(config-if)# interface g0/1
R1(config-if)# description LAN Phong Sales (/27)
R1(config-if)# ip address 192.168.10.65 255.255.255.224
R1(config-if)# no shutdown

R1(config-if)# interface g0/2
R1(config-if)# description LAN Phong Mgmt (/28)
R1(config-if)# ip address 192.168.10.97 255.255.255.240
R1(config-if)# no shutdown

R1(config-if)# end
R1# copy running-config startup-config
```

#### Bước 3: Kiểm chứng bảng định tuyến VLSM trên `R1`
1. Gõ `show ip interface brief` → cả 3 cổng `Gi0/0`, `Gi0/1`, `Gi0/2` phải là **`up / up`**.
2. Gõ `show ip route` → quan sát dòng tổng hợp rất đặc trưng của VLSM:
   * `192.168.10.0/24 is variably subnetted, 6 subnets, 4 masks`
   * Gồm 3 tuyến `C` (`/26`, `/27`, `/28`) và 3 tuyến `L` (`/32`).

#### Bước 4: Ping thông 3 phòng ban
Trên **`PC-IT`** (*Desktop → Command Prompt*), lần lượt chạy:
* `ping 192.168.10.1` (Gateway của IT)
* `ping 192.168.10.70` (sang phòng Sales)
* `ping 192.168.10.100` (sang phòng Mgmt)

#### Bước 5: Thí nghiệm "Phá Lab" hiểu sâu Subnet Mask & Proxy ARP *(Rất đáng thử!)*
1. Vào **`PC-IT` → IP Configuration**, cố tình đổi sai Subnet Mask từ `255.255.255.192` thành **`255.255.255.0`**.
2. Thử `ping 192.168.10.70` → **Bất ngờ: vẫn ping thông (`TTL=127`)!** Gõ `arp -a` trên `PC-IT` sẽ thấy cả `192.168.10.1` và `192.168.10.70` có **chung 1 địa chỉ MAC** (MAC của `R1 Gi0/0`) — đó là do Router Cisco **bật mặc định `Proxy ARP`** (trả lời ARP hộ cho các mạng mà nó biết đường đi).
3. Trên **`R1`**, tắt Proxy ARP ở cổng `g0/0` (khuyến nghị bảo mật thực tế):
   ```ios
   R1(config)# interface g0/0
   R1(config-if)# no ip proxy-arp
   ```
4. Quay lại **`PC-IT`**, gõ `arp -d` (xóa bảng ARP cũ) rồi `ping 192.168.10.70` → **Kết quả: `Request timed out` (mất sạch 100%)!**
   * **Giải thích:** Vì đeo mặt nạ `/24`, `PC-IT` tưởng nhầm `192.168.10.70` nằm **cùng mạng LAN** nên tự phát ARP tìm trực tiếp thay vì gửi cho Default Gateway `192.168.10.1`.
5. Sửa lại Subnet Mask của `PC-IT` về đúng **`255.255.255.192`** → ping lại sẽ **thông ngay lập tức** dù đã tắt `Proxy ARP`!
6. Gõ `wr` trên `R1` và lưu file Lab thành `Tuan-01/Bai-02/BAI_2.pkt`.

---

## Phần 3: Luyện Phản Xạ Tính Nhẩm (5 Câu Chuẩn CCNA)

> **Mục tiêu:** Tự bấm giờ giải từng câu trong **dưới 1 phút** bằng bảng Bước nhảy (không dùng máy tính/app chia mạng), rồi gửi đáp án để mình chấm chi tiết!

1. Cho địa chỉ `192.168.20.99/27`. Tìm **Network ID**, **Broadcast**, và **dải Host dùng được**.
2. Một đường nối trực tiếp giữa 2 Router (Point-to-Point) chỉ cần đúng **2 địa chỉ IP dùng được**. Nên chọn prefix nào (`/xx`) và Subnet Mask đầy đủ là gì?
3. Cho 2 máy tính cấu hình như sau:
   * Máy A: `192.168.1.60 / 255.255.255.192`
   * Máy B: `192.168.1.66 / 255.255.255.192`
   Hai máy này có nằm **cùng một mạng con (Subnet)** không? Tại sao?
4. Cho địa chỉ `10.10.25.130/22`. Tìm **Network ID** và **Broadcast** của mạng con này.
5. Nếu bạn gán địa chỉ `192.168.10.63/26` cho một máy tính thì có hợp lệ không? Tại sao?

---

[← Bài 1](../Bai-01/01-nen-tang-mang-va-cli.md) | [Bộ 20 Bài Tập Tính Nhanh](02-bai-tap-luyen-subnetting.md) | [Bài 3: IPv6 →](../Bai-03/03-dia-chi-ipv6.md) | [← Trang chủ Repo](../../README.md)
