# Tuần 2 – Bài 1: VLAN & Trunking (802.1Q)

> **Mục tiêu buổi học (60–90 phút):** Hiểu bản chất phân đoạn mạng Layer 2 bằng **VLAN**, phân biệt **Access Port** và **Trunk Port (802.1Q)**, tránh trọn vẹn 3 bẫy kinh điển của đề thi CCNA (**Native VLAN Mismatch**, **DTP**, và lỗi quên từ khóa **`add`** trên Trunk), đồng thời thực hành Lab 2 Switch nối Trunk trên Cisco Packet Tracer.

---

## Phần 1: Lý Thuyết Trọng Tâm (20–25 phút)

### 1. VLAN là gì & Tại sao mạng doanh nghiệp bắt buộc dùng VLAN?

* **VLAN (Virtual LAN)** cho phép chia **1 Switch vật lý** thành **nhiều mạng LAN ảo độc lập** ở Layer 2.
* **Quy tắc vàng:** **1 VLAN = 1 Broadcast Domain = 1 Subnet IP**.
  * Máy tính ở **khác VLAN** (dù cắm ngay cạnh nhau trên cùng 1 Switch) **KHÔNG thể giao tiếp trực tiếp** ở Layer 2 → bắt buộc phải đi qua **Router hoặc Layer 3 Switch** (sẽ học ở bài Inter-VLAN Routing).
* **Lợi ích chính:** Giảm miền Broadcast (giảm nhiễu/tắc mạng), tăng bảo mật (tách phòng Kế toán, IT, Wi-Fi Khách, Camera), dễ quản lý linh hoạt không phụ thuộc vị trí ngồi vật lý.

#### Các dải VLAN ID cần nhớ trong đề thi CCNA

| Dải VLAN ID | Tên gọi | Lưu ở đâu? | Ghi chú hay ra thi |
| :---: | :--- | :--- | :--- |
| **`1`** | Default VLAN | `vlan.dat` (Flash) | Mọi cổng Switch mặc định thuộc VLAN 1; **không thể xóa hay đổi tên**. |
| **`2 – 1001`** | Normal Range *(dùng chính)* | `vlan.dat` (Flash) | Dùng để tạo VLAN phòng ban (vd VLAN 10, 20, 99). |
| **`1002 – 1005`** | Reserved (FDDI / Token Ring) | `vlan.dat` (Flash) | Dành sẵn cho chuẩn cũ; **không thể xóa**. |
| **`1006 – 4094`** | Extended Range | `running-config` | Chỉ tạo được khi VTP mode là `transparent` hoặc `off`. |

---

### 2. So sánh Access Port vs Trunk Port (IEEE 802.1Q)

| Tiêu chí | Access Port | Trunk Port (IEEE 802.1Q) |
| :--- | :--- | :--- |
| **Nối tới thiết bị nào?** | Thiết bị đầu cuối (**PC**, Máy in, Server, IP Phone) | **Switch ↔ Switch**, Switch ↔ Router (Router-on-a-Stick) |
| **Chở bao nhiêu VLAN?** | **1 Data VLAN** *(+ tối đa 1 **Voice VLAN** cho IP Phone)* | **Nhiều VLAN** cùng lúc (mặc định cho phép tất cả `1–4094`) |
| **Gắn thẻ 802.1Q (Tagging)?** | **Không gắn thẻ (Untagged)** | **Gắn thẻ 4-byte 802.1Q** *(trừ **Native VLAN** là Untagged)* |
| **Lệnh cấu hình cứng** | `switchport mode access`<br>`switchport access vlan <ID>` | `switchport mode trunk`<br>`switchport trunk native vlan <ID>` |
| **Hiển thị trong `show vlan brief`?** | **Có** | **KHÔNG hiện!** *(Bẫy thi — phải xem bằng `show interfaces trunk`)* |

#### Cấu trúc Frame Ethernet khi chèn thẻ 802.1Q (4 Bytes)
```text
┌─────────┬─────────┬──────────────┬───────────┬──────┬─────┐
│ Dst MAC │ Src MAC │  802.1Q Tag  │ Type/Len  │ Data │ FCS │
│ (6 B)   │ (6 B)   │   (4 Bytes)  │  (2 B)    │      │(4 B)│
└─────────┴─────────┴──────┬───────┴───────────┴──────┴─────┘
                           ▼
     ┌──────────────┬──────────┬──────────┬────────────────┐
     │ TPID: 0x8100 │ PCP (3b) │ DEI (1b) │ VLAN ID (12b)  │
     │   (2 Bytes)  │  (QoS)   │          │  (0 – 4095)    │
     └──────────────┴──────────┴──────────┴────────────────┘
```

---

### 3. Ba bẫy kinh điển của đề thi CCNA về Trunking

#### Bẫy 1: Native VLAN & Lỗi Native VLAN Mismatch
* **Native VLAN** (mặc định là `VLAN 1`): là VLAN duy nhất đi qua cổng Trunk ở dạng **không gắn thẻ (Untagged)**.
* Nếu đầu Switch A đặt Native VLAN `99`, còn đầu Switch B để mặc định `1` → xảy ra **Native VLAN Mismatch**:
  * Console báo liên tục `%CDP-4-NATIVE_VLAN_MISMATCH`.
  * Lưu lượng VLAN 99 bên A đi sang B không có tag sẽ bị B nhét nhầm vào VLAN 1 (lỗ hổng bảo mật **VLAN Hopping** và có thể làm STP chặn cổng!).
* **Quy tắc bảo mật:** Đổi Native VLAN sang 1 VLAN không dùng cho người dùng (vd `VLAN 99`) và **khớp giống hệt nhau ở cả 2 đầu Trunk**.

#### Bẫy 2: DTP (Dynamic Trunking Protocol) — Khi nào 2 cổng tự lên Trunk?
DTP là giao thức độc quyền của Cisco giúp 2 Switch tự thương lượng tạo đường Trunk. Bảng kết hợp hay ra thi:

| Đầu A \ Đầu B | `access` | `dynamic auto` | `dynamic desirable` | `trunk` |
| :--- | :---: | :---: | :---: | :---: |
| **`access`** | Access | Access | Access | *(Lỗi mismatch)* |
| **`dynamic auto`** | Access | **Access** *(Bẫy!)* | **Trunk** | **Trunk** |
| **`dynamic desirable`** | Access | **Trunk** | **Trunk** | **Trunk** |
| **`trunk`** | *(Lỗi mismatch)* | **Trunk** | **Trunk** | **Trunk** |

* *Mẹo nhớ cực nhanh:* `auto + auto = Access` (2 ông thụ động ngồi chờ nhau nên không lên Trunk!); miễn có ít nhất 1 ông chủ động (`desirable` hoặc `trunk`) thì lên **Trunk**.
* **Best Practice (khuyến nghị Cisco):** Luôn cấu hình cứng (`switchport mode access` / `switchport mode trunk`) và tắt DTP bằng **`switchport nonegotiate`**.

#### Bẫy 3: Quên từ khóa `add` khi thêm VLAN vào đường Trunk!
Giả sử đường Trunk đang cho phép VLAN `10,20` (`switchport trunk allowed vlan 10,20`). Bạn muốn cho phép **thêm** VLAN `30`:
* ❌ **SAI (sập mạng ngay lập tức!):** `switchport trunk allowed vlan 30` → **Xóa sạch VLAN 10 và 20**, chỉ còn lại mỗi VLAN 30!
* ✅ **ĐÚNG:** `switchport trunk allowed vlan add 30` → Giữ nguyên `10,20` và thêm `30` thành `10,20,30`.

#### Bổ sung hay thi: Cấu hình cổng có Cisco IP Phone (Data + Voice VLAN)
Khi PC cắm vào sau lưng điện thoại bàn Cisco IP Phone rồi nối vào 1 cổng Access duy nhất của Switch:
```ios
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10     ! VLAN dữ liệu cho PC (untagged)
Switch(config-if)# switchport voice vlan 150     ! VLAN thoại cho IP Phone (802.1Q tagged)
```

---

## Phần 2: Thực Hành Lab 04 trên Cisco Packet Tracer (40–45 phút)

### Sơ đồ mạng (Topology)

```text
┌───────────────────────────────────────────────────┐
│ SW1 (Switch 2960)                                 │
│ • Fa0/1: Access VLAN 10 (IT)   ──▶ PC-IT-1        │
│          192.168.10.11/24                         │
│ • Fa0/2: Access VLAN 20 (SALES)──▶ PC-Sales-1     │
│          192.168.20.11/24                         │
└─────────────────────────┬─────────────────────────┘
                          │ Gi0/1
                          │ Cáp chéo (Cross-Over) — nét đứt đen
                          │ Trunk 802.1Q | Native VLAN: 99
                          │ Allowed VLANs: 10, 20, 99
                          │ Gi0/1
┌─────────────────────────┴─────────────────────────┐
│ SW2 (Switch 2960)                                 │
│ • Fa0/1: Access VLAN 10 (IT)   ──▶ PC-IT-2        │
│          192.168.10.12/24                         │
│ • Fa0/2: Access VLAN 20 (SALES)──▶ PC-Sales-2     │
│          192.168.20.12/24                         │
└───────────────────────────────────────────────────┘
```

#### Bảng đấu nối thiết bị & cáp

| Đoạn nối | Thiết bị 1 (Cổng) | Loại cáp (Packet Tracer) | Thiết bị 2 (Cổng) | Chế độ cổng / VLAN |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **SW1** (`Fa0/1`) | Copper Straight-Through *(nét liền)* | **PC-IT-1** (`Fa0`) | Access — **VLAN 10** |
| **2** | **SW1** (`Fa0/2`) | Copper Straight-Through *(nét liền)* | **PC-Sales-1** (`Fa0`) | Access — **VLAN 20** |
| **3** | **SW2** (`Fa0/1`) | Copper Straight-Through *(nét liền)* | **PC-IT-2** (`Fa0`) | Access — **VLAN 10** |
| **4** | **SW2** (`Fa0/2`) | Copper Straight-Through *(nét liền)* | **PC-Sales-2** (`Fa0`) | Access — **VLAN 20** |
| **5** | **SW1** (`Gi0/1`) | **Copper Cross-Over** *(nét đứt – Switch↔Switch!)* | **SW2** (`Gi0/1`) | **Trunk 802.1Q** (Native `99`, Allowed `10,20,99`) |

### Bảng quy hoạch VLAN & IP

| Thiết bị | Cổng | VLAN | Địa chỉ IP | Subnet Mask |
| :--- | :--- | :---: | :--- | :--- |
| **PC-IT-1** | `Fa0` | `10` (IT) | `192.168.10.11` | `255.255.255.0` |
| **PC-IT-2** | `Fa0` | `10` (IT) | `192.168.10.12` | `255.255.255.0` |
| **PC-Sales-1** | `Fa0` | `20` (SALES) | `192.168.20.11` | `255.255.255.0` |
| **PC-Sales-2** | `Fa0` | `20` (SALES) | `192.168.20.12` | `255.255.255.0` |

*(Chưa cần điền Default Gateway vì bài này chỉ thực hành chuyển mạch Layer 2 giữa 2 Switch.)*

---

### Các bước thực hiện

#### Bước 1: Dựng sơ đồ, nối cáp & đặt IP cho 4 PC
1. Kéo ra 2 Switch `2960` (`SW1`, `SW2`) và 4 `PC` (`PC-IT-1`, `PC-Sales-1`, `PC-IT-2`, `PC-Sales-2`).
2. Nối cáp đúng theo **Bảng đấu nối** (nhớ `SW1 Gi0/1 ↔ SW2 Gi0/1` dùng **cáp chéo Cross-Over**).
3. Đặt IP tĩnh và Subnet Mask `255.255.255.0` cho 4 PC theo bảng trên.

#### Bước 2: Tạo VLAN & gán Access Port trên `SW1` và `SW2`
*Trên **`SW1`**:*
```ios
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
SW1(config)# line console 0
SW1(config-line)# logging synchronous
SW1(config-line)# exit

SW1(config)# vlan 10
SW1(config-vlan)# name IT
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name SALES
SW1(config-vlan)# vlan 99
SW1(config-vlan)# name NATIVE
SW1(config-vlan)# exit

SW1(config)# interface fa0/1
SW1(config-if)# description Noi PC-IT-1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10

SW1(config-if)# interface fa0/2
SW1(config-if)# description Noi PC-Sales-1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
SW1(config-if)# end
```

*Trên **`SW2`** (tương tự, chỉ đổi `hostname SW2` và description):*
```ios
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# no ip domain-lookup
SW2(config)# line console 0
SW2(config-line)# logging synchronous
SW2(config-line)# exit

SW2(config)# vlan 10
SW2(config-vlan)# name IT
SW2(config-vlan)# vlan 20
SW2(config-vlan)# name SALES
SW2(config-vlan)# vlan 99
SW2(config-vlan)# name NATIVE
SW2(config-vlan)# exit

SW2(config)# interface fa0/1
SW2(config-if)# description Noi PC-IT-2
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 10

SW2(config-if)# interface fa0/2
SW2(config-if)# description Noi PC-Sales-2
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 20
SW2(config-if)# end
```

> **Kiểm tra nhanh TRƯỚC khi bật Trunk:** Mở **`PC-IT-1`** thử `ping 192.168.10.12` (`PC-IT-2`).
> **Kết quả:** **`Request timed out`!** Dù cùng VLAN 10 và cùng subnet, nhưng cổng `Gi0/1` giữa 2 Switch đang là **Access VLAN 1** nên không chở được lưu lượng VLAN 10 đi qua!

#### Bước 3: Cấu hình Trunk 802.1Q trên `Gi0/1` của cả `SW1` và `SW2`
Chạy đoạn lệnh sau trên **CẢ `SW1` VÀ `SW2`**:
```ios
SW1# configure terminal
SW1(config)# interface g0/1
SW1(config-if)# description Trunk noi sang SW2
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 99
SW1(config-if)# switchport trunk allowed vlan 10,20,99
SW1(config-if)# switchport nonegotiate
SW1(config-if)# end
SW1# copy running-config startup-config
```
*(Làm y hệt trên `SW2` ở cổng `interface g0/1`, đổi description thành `Trunk noi sang SW1` rồi `wr`.)*

> *Ghi chú:* Trên Switch 2960, mặc định chỉ hỗ trợ chuẩn `802.1Q` nên không cần (và không có) lệnh `switchport trunk encapsulation dot1q`. Trên Switch Layer 3 (như 3560), bạn phải gõ `switchport trunk encapsulation dot1q` TRƯỚC khi gõ `switchport mode trunk`!

#### Bước 4: Kiểm chứng bằng lệnh `show` và `ping`
1. Trên **`SW1#`** (và `SW2#`), kiểm tra 3 lệnh vàng của Switching:
   * `show vlan brief` → kiểm tra `Fa0/1` ở VLAN 10, `Fa0/2` ở VLAN 20, và **để ý cổng `Gi0/1` KHÔNG xuất hiện trong `show vlan brief`** (vì nó đang là cổng Trunk!).
   * `show interfaces trunk` → kiểm tra `Port: Gig0/1`, `Mode: on`, `Encapsulation: 802.1q`, `Status: trunking`, `Native vlan: 99`, `Vlans allowed on trunk: 10,20,99`.
   * `show interfaces fa0/1 switchport` → xem chi tiết chế độ hoạt động của cổng Access.
2. Kiểm tra **`ping`**:
   * Từ `PC-IT-1` (`192.168.10.11`) → `ping 192.168.10.12` (`PC-IT-2`): **THÔNG 4/4!** (cùng VLAN 10 qua đường Trunk).
   * Từ `PC-Sales-1` (`192.168.20.11`) → `ping 192.168.20.12` (`PC-Sales-2`): **THÔNG 4/4!** (cùng VLAN 20 qua đường Trunk).
   * Từ `PC-IT-1` (`192.168.10.11`) → `ping 192.168.20.11` (`PC-Sales-1`): **RỚT 100%!** (khác VLAN dù cắm ngay sát cạnh nhau trên `SW1`!).

#### Bước 5: Thí nghiệm bắt lỗi Native VLAN Mismatch *(Thực chiến!)*
1. Trên **`SW2`**, cố tình gỡ Native VLAN 99 để quay về mặc định VLAN 1:
   ```ios
   SW2(config)# interface g0/1
   SW2(config-if)# no switchport trunk native vlan 99
   ```
2. Đợi 10–30 giây (hoặc bấm nút **Fast Forward Time** `>>` ở góc dưới bên trái Packet Tracer) → quan sát console trên `SW1` và `SW2` sẽ bắn thông báo đỏ lòm:
   `%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/1 (99), with SW2 GigabitEthernet0/1 (1).`
3. Khôi phục lại `switchport trunk native vlan 99` trên `SW2`, gõ `wr` trên cả 2 Switch và lưu file Lab thành **`Tuan-02/Bai-01/BAI_1.pkt`**.

---

## Phần 3: Kiểm Tra Nhanh (6 Câu Quiz Chuẩn CCNA)

1. Bạn gõ `show vlan brief` trên `SW1` nhưng **không thấy** cổng `Gi0/1` nằm ở bất kỳ VLAN nào (dù cổng đang sáng đèn xanh `up/up`). Nguyên nhân là gì và dùng lệnh nào để kiểm tra cổng `Gi0/1`?
2. Hai Switch nối với nhau bằng cáp Ethernet. Cổng bên Switch A đang ở chế độ `dynamic auto`, cổng bên Switch B cũng ở chế độ `dynamic auto`. Đường nối này sẽ trở thành **Access** hay **Trunk**?
3. Đường Trunk `Gi0/1` đang cấu hình `switchport trunk allowed vlan 10,20,99`. Một kỹ sư mới muốn cho phép thêm **VLAN 30** liền gõ:
   `SW1(config-if)# switchport trunk allowed vlan 30`
   Điều gì sẽ xảy ra với người dùng ở VLAN 10 và VLAN 20? Phải gõ lệnh đúng như thế nào?
4. Trên đường Trunk 802.1Q giữa `SW1` và `SW2` (Native VLAN = `99`), khi một Frame thuộc **VLAN 10** và một Frame thuộc **VLAN 99** đi qua đường Trunk, Frame nào được gắn thẻ 4-byte 802.1Q và Frame nào **không** gắn thẻ?
5. Tại sao trên Switch `SW1`, `PC-IT-1` (cắm `Fa0/1`, VLAN 10) và `PC-Sales-1` (cắm `Fa0/2`, VLAN 20) không thể `ping` nhau dù cắm chung một Switch? Cần thêm thiết bị gì để 2 VLAN này liên lạc được với nhau?
6. Một cổng Switch `Fa0/5` cắm vào Cisco IP Phone (dùng VLAN thoại `150`), và PC cắm vào cổng phía sau IP Phone (dùng VLAN dữ liệu `10`). Viết **3 dòng lệnh** chuẩn để cấu hình cổng `Fa0/5`.

---

[← Tuần 1 – Bài 3 (IPv6)](../../Tuan-01/Bai-03/03-dia-chi-ipv6.md) | [← Trang chủ Repo](../../README.md)
