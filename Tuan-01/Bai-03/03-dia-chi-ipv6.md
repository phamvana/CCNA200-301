# Tuần 1 – Bài 3: Cấu Trúc, Rút Gọn & Các Loại Địa Chỉ IPv6

> **Mục tiêu buổi học (60–90 phút):** Làm chủ cách đọc/rút gọn địa chỉ IPv6 128-bit, nhận diện ngay 6 loại địa chỉ IPv6 hay ra thi CCNA, tính nhanh **EUI-64**, và thực hành dựng mạng **IPv6 (Static + EUI-64 + SLAAC)** trên Cisco Packet Tracer để chốt gọn **Tuần 1**.

---

## Phần 1: Lý Thuyết Trọng Tâm (20–25 phút)

### 1. Cấu trúc địa chỉ IPv6 & Khác biệt cốt lõi so với IPv4

* **Độ dài:** **128 bit** (gấp 4 lần IPv4), viết dưới dạng **8 nhóm thập lục phân (Hexadecimal)** cách nhau bởi dấu hai chấm (`:`), mỗi nhóm gồm 4 ký tự Hex (= 16 bit).
  * Ví dụ đầy đủ: `2001:0db8:0000:0001:0000:0000:0000:0010`
* **Chuẩn chia mạng LAN phổ biến nhất:** **`/64`**
  * **64 bit đầu (Network Prefix):** `48 bit Global Routing Prefix` + `16 bit Subnet ID`
  * **64 bit sau (Interface ID):** định danh thiết bị (tương đương phần Host trong IPv4).
* **3 điểm khác biệt hay ra thi CCNA:**
  1. IPv6 **KHÔNG CÓ địa chỉ Broadcast** (đã được thay thế hoàn toàn bằng **Multicast**).
  2. IPv6 **KHÔNG DÙNG ARP** — thay bằng **NDP (Neighbor Discovery Protocol)** hoạt động trên nền **ICMPv6**.
  3. Trên Router Cisco, **định tuyến IPv6 bị TẮT MẶC ĐỊNH** → bắt buộc phải bật bằng lệnh **`ipv6 unicast-routing`**.

---

### 2. Hai quy tắc rút gọn địa chỉ IPv6 *(Bắt buộc thuộc lòng!)*

1. **Quy tắc 1 – Bỏ các số `0` đứng ĐẦU mỗi nhóm (Leading Zeros):**
   * `0db8` → `db8` | `0001` → `1` | `0000` → `0`
   * **Cấm** bỏ số `0` đứng cuối hoặc giữa: `2000` giữ nguyên `2000`, `0a00` → `a00`.
2. **Quy tắc 2 – Gom 1 chuỗi các nhóm `0` liên tiếp thành `::` (Double Colon):**
   * Chỉ được dùng **`::` DUY NHẤT 1 LẦN** trong toàn bộ địa chỉ! *(Dùng 2 lần sẽ không biết mỗi bên có bao nhiêu nhóm `0`.)*
   * Nếu có 2 cụm `0` rời nhau, ưu tiên gom cụm **dài nhất** (nếu bằng nhau thì gom cụm bên trái theo chuẩn RFC 5952).

**Ví dụ từng bước:**
```text
Đầy đủ   : 2001:0db8:0000:0000:0000:0000:000a:0001
Quy tắc 1: 2001:db8:0:0:0:0:a:1
Quy tắc 2: 2001:db8::a:1
```

**Chiều ngược (Mở rộng địa chỉ rút gọn):**
* Cho `2001:db8:1::ab:5` → đếm thấy đã có **5 nhóm** (`2001`, `db8`, `1`, `ab`, `5`), thiếu `8 - 5 = 3` nhóm `0000` ở chỗ `::`:
* Đầy đủ: `2001:0db8:0001:0000:0000:0000:00ab:0005`

---

### 3. Bảng nhận diện nhanh 6 loại địa chỉ IPv6 *(Nhìn đầu địa chỉ là biết ngay!)*

| Loại địa chỉ | Tiền tố (Prefix) | Tương đương IPv4 | Đặc điểm & Ghi chú thi CCNA |
| :--- | :--- | :--- | :--- |
| **Global Unicast (GUA)** | `2000::/3` *(bắt đầu bằng `2` hoặc `3`)* | Public IPv4 | Định tuyến toàn cầu trên Internet *(đề thi & Lab hay dùng dải `2001:db8::/32`)* |
| **Unique Local (ULA)** | `FC00::/7` *(thực tế dùng **`FD00::/8`**)* | Private IPv4 (RFC 1918) | Dùng trong mạng nội bộ doanh nghiệp, **không** định tuyến ra Internet |
| **Link-Local (LLA)** | **`FE80::/10`** | APIPA (`169.254.0.0/16`) | Bắt buộc có trên mọi cổng bật IPv6; **không** đi qua Router; thường dùng làm **Default Gateway** & Next-Hop định tuyến |
| **Multicast** | **`FF00::/8`** | `224.0.0.0/4` | Thay cho Broadcast! Thuộc 2 địa chỉ vàng: **`FF02::1`** *(All Nodes)*, **`FF02::2`** *(All Routers)* |
| **Loopback** | **`::1/128`** | `127.0.0.1` | Tự ping kiểm tra chồng giao thức IPv6 nội bộ |
| **Unspecified / Default** | **`::/128`** *(Default route: **`::/0`**)* | `0.0.0.0` | Chưa có IP hoặc tuyến mặc định IPv6 |

* **Anycast:** Không có dải riêng (dùng chung dải Unicast) — cùng 1 địa chỉ IPv6 gán cho nhiều thiết bị, gói tin tự định tuyến đến thiết bị **gần nhất**.

---

### 4. Tự động tạo Interface ID bằng EUI-64 & Cấp IP không cần DHCP (SLAAC)

#### A. Cách tính EUI-64 (48-bit MAC → 64-bit Interface ID)
Giả sử card mạng có địa chỉ MAC: **`001A.2B3C.4D5E`**
1. **Tách đôi MAC** (24 bit đầu | 24 bit sau): `001A:2B` | `3C:4D5E`
2. **Chèn `FFFE` vào chính giữa:** `001A:2B` **`FF:FE`** `3C:4D5E`
3. **Đảo bit thứ 7** (từ trái sang) của byte đầu tiên (`00` = `0000 0000` → `0000 0010` = `02`):
   * Kết quả EUI-64: **`021A:2BFF:FE3C:4D5E`**

> **Mẹo đảo bit thứ 7 trong 2 giây (không cần đổi nhị phân!):**
> Chỉ cần nhìn **ký tự Hex thứ 2** từ trái sang và đổi theo đúng cặp sau:
> `0 ↔ 2` | `1 ↔ 3` | `4 ↔ 6` | `5 ↔ 7` | `8 ↔ A` | `9 ↔ B` | `C ↔ E` | `D ↔ F`
> *(Ví dụ: byte đầu là `00` → ký tự thứ 2 là `0` → đổi thành `2` → `02`! Byte đầu là `A4` → `4` đổi thành `6` → `A6`!)*
>
> *Liên hệ thực tế:* Khi bạn gõ `ipconfig` trên PC ở Bài 2, bạn đã thấy dòng `FE80::206:2AFF:FEAC:5A55` — cụm **`FF:FE`** nằm giữa chính là bằng chứng máy tính tự dùng EUI-64!

#### B. SLAAC (Stateless Address Autoconfiguration)
* Khi Router bật `ipv6 unicast-routing`, Router tự phát bản tin **RA (Router Advertisement)** qua `FF02::1` thông báo Prefix mạng (vd `2001:db8:acad:2::/64`) và địa chỉ Gateway (`FE80::1`).
* Máy tính (`PC`) bật chế độ **Automatic (SLAAC)** chỉ cần nghe RA → lấy Prefix `/64` + tự ghép với Interface ID (EUI-64 hoặc ngẫu nhiên) là **có ngay IPv6 & Default Gateway mà không cần DHCPv6 Server**!

---

## Phần 2: Thực Hành Lab 03 trên Cisco Packet Tracer (40–45 phút)

### Sơ đồ mạng (Topology)

```text
┌───────────────────────────────────────────────────┐
│ Router0 (Model 2911) — Hostname: R1               │
│ • Bật: ipv6 unicast-routing                       │
│ • Gi0/0: 2001:DB8:ACAD:1::1/64  (LL: FE80::1)     │
│ • Gi0/1: 2001:DB8:ACAD:2::/64 eui-64 (LL: FE80::1)│
└───┬───────────────────────────────────────────────┘
    │
    ├── [Gi0/0] ──(Cáp thẳng)──▶ [Fa0/1] SW1 (2960) [Fa0/2]
    │                                     └──(Cáp thẳng)──▶ PC0 (Fa0)
    │                                         Static IPv6: 2001:DB8:ACAD:1::10/64
    │                                         GW: FE80::1
    │
    └── [Gi0/1] ──(Cáp thẳng)──▶ [Fa0/1] SW2 (2960) [Fa0/2]
                                          └──(Cáp thẳng)──▶ PC1 (Fa0)
                                              IPv6 Config: Automatic (SLAAC)
```

> **Điểm thú vị:** Cả `Gi0/0` và `Gi0/1` trên `R1` **đều được phép đặt cùng Link-Local `FE80::1`** vì địa chỉ Link-Local chỉ có ý nghĩa trong phạm vi từng nhánh LAN riêng biệt (giúp người quản trị nhớ Gateway cực nhanh!).

#### Bảng đấu nối thiết bị & cáp

| Đoạn nối | Thiết bị 1 (Cổng) | Loại cáp (Packet Tracer) | Thiết bị 2 (Cổng) | Mạng IPv6 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **R1** (`Gi0/0`) | Copper Straight-Through *(nét liền)* | **SW1** (`Fa0/1`) | `2001:DB8:ACAD:1::/64` |
| **2** | **SW1** (`Fa0/2`) | Copper Straight-Through *(nét liền)* | **PC0** (`Fa0`) | `2001:DB8:ACAD:1::/64` |
| **3** | **R1** (`Gi0/1`) | Copper Straight-Through *(nét liền)* | **SW2** (`Fa0/1`) | `2001:DB8:ACAD:2::/64` |
| **4** | **SW2** (`Fa0/2`) | Copper Straight-Through *(nét liền)* | **PC1** (`Fa0`) | `2001:DB8:ACAD:2::/64` |

### Bảng quy hoạch địa chỉ IPv6

| Thiết bị | Cổng | Địa chỉ GUA | Địa chỉ Link-Local | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `Gi0/0` | `2001:DB8:ACAD:1::1/64` *(Static)* | `FE80::1` | *(Không có)* |
| **R1** | `Gi0/1` | `2001:DB8:ACAD:2::/64` *(EUI-64)* | `FE80::1` | *(Không có)* |
| **PC0** | `Fa0` | `2001:DB8:ACAD:1::10/64` *(Static)* | *(Tự sinh)* | `FE80::1` |
| **PC1** | `Fa0` | *(Tự nhận qua **SLAAC**)* | *(Tự sinh)* | *(Tự nhận `FE80::1`)* |

---

### Các bước thực hiện

#### Bước 1: Dựng sơ đồ & nối cáp
1. Kéo ra: 1 Router `2911` (`R1`), 2 Switch `2960` (`SW1`, `SW2`), 2 PC (`PC0`, `PC1`).
2. Nối cáp thẳng theo **Bảng đấu nối** trên.

#### Bước 2: Cấu hình IPv6 trên `R1`
Mở CLI của `R1` và gõ các lệnh sau:

```ios
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# no ip domain-lookup
R1(config)# line console 0
R1(config-line)# logging synchronous
R1(config-line)# exit

! LỆNH BẮT BUỘC: Bật định tuyến IPv6 & phát Router Advertisement (RA)
R1(config)# ipv6 unicast-routing

R1(config)# interface g0/0
R1(config-if)# description LAN 1 - IPv6 Static
R1(config-if)# ipv6 address 2001:db8:acad:1::1/64
R1(config-if)# ipv6 address fe80::1 link-local
R1(config-if)# no shutdown

R1(config-if)# interface g0/1
R1(config-if)# description LAN 2 - IPv6 EUI-64 + SLAAC
R1(config-if)# ipv6 address 2001:db8:acad:2::/64 eui-64
R1(config-if)# ipv6 address fe80::1 link-local
R1(config-if)# no shutdown

R1(config-if)# end
R1# copy running-config startup-config
```

#### Bước 3: Cấu hình IPv6 trên `PC0` và `PC1`
1. **Trên `PC0`** (*Desktop → IP Configuration* → phần **IPv6 Configuration**):
   * Chọn **Static**
   * IPv6 Address: `2001:db8:acad:1::10` | Prefix: `64`
   * IPv6 Gateway: `fe80::1`
2. **Trên `PC1`** (*Desktop → IP Configuration* → phần **IPv6 Configuration**):
   * Tích chọn **Automatic** *(SLAAC)* → đợi 2–3 giây sẽ thấy `PC1` **tự động nhận** địa chỉ dạng `2001:DB8:ACAD:2:...` và Gateway `FE80::1`!
   * Mở Command Prompt của `PC1`, gõ `ipconfig` để ghi lại địa chỉ IPv6 mà `PC1` vừa tự nhận.

#### Bước 4: Kiểm chứng bằng lệnh `show` và `ping`
1. Trên **`R1#`**, kiểm tra 3 lệnh quan trọng của IPv6:
   * `show ipv6 interface brief` → xem `Gi0/0` (Static), `Gi0/1` (đã tự sinh đuôi `FF:FE` theo **EUI-64**!), và Link-Local `FE80::1`.
   * `show ipv6 route` → thấy 2 tuyến `C` (`/64`), 2 tuyến `L` (`/128`), và tuyến `L FF00::/8` (Multicast).
   * `show ipv6 neighbors` *(chính là "bảng ARP" của IPv6!)* → xem ánh xạ IPv6 ↔ MAC sau khi ping.
2. Trên **`PC0`** (*Command Prompt*):
   * `ping 2001:db8:acad:1::1` (ping Gateway GUA)
   * `ping <địa chỉ IPv6 của PC1 vừa xem ở Bước 3>` → kiểm tra thông mạng IPv6 sang LAN 2!
3. Lưu file Lab thành **`Tuan-01/Bai-03/BAI_3.pkt`**.

---

## Phần 3: Kiểm Tra Nhanh (6 Câu Quiz Chốt Tuần 1)

1. Rút gọn tối đa địa chỉ IPv6 sau theo chuẩn RFC 5952:
   `2001:0db8:0000:0000:0a00:0000:0000:0001`
2. Mở rộng (viết đầy đủ 32 ký tự Hex) địa chỉ IPv6 sau:
   `fe80::1:0:a`
3. Phân loại nhanh 4 địa chỉ IPv6 sau thuộc loại nào (`GUA`, `ULA`, `Link-Local`, `Multicast`, `Loopback`):
   - a) `FD12:3456:789A:1::1`
   - b) `FF02::2`
   - c) `FE80::1`
   - d) `::1`
4. Một cổng Router có địa chỉ MAC là `000C.29AB.CD12`. Tính **Interface ID theo chuẩn EUI-64** (nhớ đảo bit thứ 7!).
5. Nếu bạn quên gõ lệnh **`ipv6 unicast-routing`** trên `R1`, điều gì xảy ra với `PC1` (đang dùng SLAAC) và việc `ping` từ `PC0` sang `PC1`?
6. Trong IPv6, khi `PC0` cần tìm địa chỉ MAC của Default Gateway `FE80::1`, nó dùng giao thức nào thay cho ARP trong IPv4?

---

[← Bài 2](../Bai-02/02-subnetting-ipv4-va-vlsm.md) | [Tuần 2 – Bài 1: VLAN & Trunking →](../../Tuan-02/Bai-01/01-vlan-va-trunking.md) | [← Trang chủ Repo](../../README.md)
