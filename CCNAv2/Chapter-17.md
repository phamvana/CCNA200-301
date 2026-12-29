# Chapter 17: Cisco Software-Defined Access (SDA) *(Truy cập Định nghĩa bằng Phần mềm của Cisco – SDA)*

> **Tài liệu ôn thi CCNA 200-301 (Volume 2)** — Trình bày song ngữ Anh – Việt, tối ưu đọc trên điện thoại và GitHub.

---

## 1. Objectives — Mục tiêu chương học

Sau khi hoàn thành chương này, bạn sẽ nắm được các kiến thức trọng tâm sau cho kỳ thi **CCNA 200-301**:

- **Giải thích vai trò và chức năng của các thành phần mạng** *(Explain the role and function of network components)*:
  - Bộ điều khiển (**Controllers**): **Cisco DNA Center** (hiện nay còn gọi là Cisco Catalyst Center) và **WLC (Wireless LAN Controller)**.
- **Giải thích tác động của tự động hóa đến quản trị mạng** *(Explain how automation impacts network management)*.
- **So sánh mạng truyền thống với mạng dựa trên bộ điều khiển** *(Compare traditional networks with controller-based networking)*.
- **Mô tả kiến trúc dựa trên bộ điều khiển và định nghĩa bằng phần mềm** *(Describe controller-based and software-defined architectures: **Overlay**, **Underlay**, và **Fabric**)*:
  - Sự tách biệt giữa mặt phẳng điều khiển (**Control Plane**) và mặt phẳng dữ liệu (**Data Plane**).
  - Giao diện lập trình hướng Bắc (**Northbound APIs**) và hướng Nam (**Southbound APIs**).
- **So sánh quản lý thiết bị campus truyền thống với quản lý thiết bị có Cisco DNA Center** *(Compare traditional campus device management with Cisco DNA Center enabled device management)*.

---

## 2. Mô hình Kiến trúc SDA với Cisco DNA Center *(SDA Architectural Model with DNA Center)*

Trong mô hình **Software-Defined Networking (SDN)** nói chung và **Cisco Software-Defined Access (SDA)** nói riêng, toàn bộ hệ thống mạng được quản lý tập trung thông qua **Controller** (bộ điều khiển trung tâm – ở đây là **Cisco DNA Center**).

```text
  [Admin/User]  [Admin/User]      [Admin/User]  [Admin/User]
     | Script      | GUI             | Script      | GUI
     v             |                 v             |
  +-----+          |              +-----+          |
  | API |          |              | API |          |
  +-----+          |              +-----+          |
     |             |                 v             v
     |             |          +---------------------------+
     |             |          |   Cisco or Vendor App     |
     |             |          +---------------------------+
     |             |                       |
     v             v                       v
  +-------------------------------------------------------+
  |  (API)            Controller (DNA-C)           (API)  |
  +-------------------------------------------------------+
                             |
                             | SBI (Southbound Interface)
                             v
              (   [SW] --- [SW] --- [SW]   )
              (     \    /   |    \    /   )
              (      [SW] -- [SW] -- [SW]  )
              (    Network Fabric Devices  )
```

### Giải thích luồng tương tác trong mô hình SDA:
1. **Tương tác trực tiếp với Controller:** Người quản trị hoặc kỹ sư mạng có thể tương tác trực tiếp với **Controller** qua giao diện đồ họa (**GUI** – Graphical User Interface) hoặc thông qua các đoạn mã kịch bản (**Script**) gọi vào giao diện lập trình hướng Bắc (**Northbound API**).
2. **Tương tác gián tiếp qua ứng dụng bên thứ ba / Cisco App:** Người dùng hoặc script cũng có thể thao tác với **Cisco or Vendor App** (thông qua **GUI** hoặc **API** của ứng dụng đó), sau đó ứng dụng này sẽ tự động giao tiếp với **Controller** qua **API**.
3. **Giao diện hướng Nam – SBI (Southbound Interface):** Từ **Controller**, các lệnh cấu hình và chính sách được đẩy xuống các thiết bị chuyển mạch (**Switches**) trong mạng campus thông qua **SBI**.
4. **Tách biệt Control Plane và Data Plane:** Thay vì mỗi switch phải tự cấu hình thủ công và tự tính toán chính sách cục bộ, **Controller** đảm nhận vai trò điều phối tập trung, giúp đồng bộ và tự động hóa toàn mạng.

---

## 3. Khái niệm Fabric, Underlay và Overlay *(Fabric, Underlay, and Overlay Concepts)*

Kiến trúc **SDA Fabric** được tạo thành từ sự kết hợp giữa hai lớp logic và vật lý: **Underlay** và **Overlay**.

```text
  ===================== OVERLAY (Logic) =====================
  [PC]--+                                             +--[PC]
        |  +-----+      VXLAN Tunnel       +-----+    |
  [PC]--+--| SW1 |========================>| SW2 |----+--[PC]
           +-----+                         +-----+

  ==================== UNDERLAY (Physical) ==================
  +---------------------------------------------------------+
  |         [SW]-------[SW]-------[SW]                      |
  |        /    \     /    \     /    \                     |
  |   [SW1]------[SW]-------[SW]-------[SW2]                |
  |        \    /     \    /     \    /                     |
  |         [SW]-------[SW]-------[SW]                      |
  +---------------------------------------------------------+
```

| Thành phần *(Component)* | Định nghĩa & Vai trò *(Definition & Role)* |
|---|---|
| **Underlay** *(Mạng nền vật lý)* | Tập hợp các thiết bị vật lý (switch, router, cáp kết nối) và hạ tầng định tuyến Layer 3 (ví dụ: **IS-IS**, **OSPF**) nhằm cung cấp khả năng kết nối IP (*IP reachability*) giữa các node biên của fabric (như `SW1` và `SW2`). |
| **Overlay** *(Mạng ảo phủ trên)* | Mạng logic ảo được xây dựng bên trên **Underlay**, sử dụng các đường hầm đóng gói (**VXLAN Tunnel**) nối trực tiếp giữa các Edge Node (`SW1` ↔ `SW2`) để truyền tải lưu lượng của người dùng đầu cuối mà không phụ thuộc vào cấu trúc vật lý bên dưới. |
| **Fabric** *(Kiến trúc kết hợp)* | Là tổng thể hoàn chỉnh kết hợp cả **Underlay** (vận chuyển) + **Overlay** (đóng gói, định tuyến người dùng, chính sách bảo mật) hoạt động đồng nhất dưới sự điều khiển của **Cisco DNA Center**. |

---

## 4. So sánh Thiết kế Lớp Access Truyền thống và SDA Fabric Layer 3

### 4.1. Thiết kế Lớp Access Truyền thống: Tam giác STP *(Traditional Access Layer Design: Three Switches in STP Triangle)*

Trong mạng campus 3 lớp hoặc 2 lớp truyền thống, các switch lớp Access là **Layer 2 Switch**, kết nối lên hai **Layer 3 Distribution Switch** tạo thành một vòng tam giác Layer 2.

```text
  Distribution       HSRP 10.1.1.1          HSRP 10.1.1.1
  Layer         Root +-----+     L2 Link    +-----+
  (L3 Switches)      | SW1 |================| SW2 |
                     +-----+                +-----+
                        ||   \  RSTP       /   ||
                     L2 ||    \           /    || L2
                        ||     \         X  <-- BLOCK (RSTP)
                        ||      \       /      ||
  Access                ||     +---------+     ||
  Layer                 +------|   SW3   |-----+
  (L2 Switches)                +---------+
                                    |
                                  [PC]
                             GW = 10.1.1.1
```

#### Nhược điểm của thiết kế truyền thống:
- Phải sử dụng **Spanning Tree Protocol (STP / RSTP)** để chống lặp gói tin Layer 2 (**Layer 2 Loop**), dẫn đến **một đường uplink bị khóa (BLOCK)** — lãng phí tới 50% băng thông dự phòng.
- Phải cấu hình giao thức dự phòng gateway như **HSRP (Hot Standby Router Protocol)** trên cặp Distribution Switch (`10.1.1.1`) để làm **Default Gateway** cho người dùng.
- Miền quảng bá (**Broadcast Domain**) và miền lỗi (**Failure Domain**) mở rộng xuyên qua nhiều switch Layer 2.

---

### 4.2. Lợi ích Lớp Access Layer 3 trong SDA Fabric *(SDA Fabric Layer 3 Access Benefits)*

Trong **SDA Fabric**, thiết bị lớp Access (`SW3`) đóng vai trò là **Layer 3 Switch** (Fabric Edge Node) và toàn bộ liên kết giữa Access – Distribution đều chạy **Layer 3** với giao thức định tuyến **IS-IS**.

```text
  Distribution       ~~HSRP 10.1.1.1~~      ~~HSRP 10.1.1.1~~
  Layer              +-----+    L3 Link     +-----+
  (L3 Switches)      | SW1 |================| SW2 |
                     +-----+                +-----+
                        ||       ~~RSTP~~      //
                     L3 ||        IS-IS       // L3
                        ||                   //
  Access                ||     +---------+  //
  Layer                 +------|   SW3   |==+
  (L3 Switches)                +---------+  IP 10.1.1.1
                                    |       (Anycast GW)
                                  [PC]
                             GW = 10.1.1.1
```

#### Lợi ích vượt trội của SDA Layer 3 Access:
- **Loại bỏ hoàn toàn STP/RSTP:** Không còn vòng lặp Layer 2 trên mạng Underlay, **tất cả các đường uplink đều hoạt động (Active/Active)** nhờ định tuyến Layer 3 (**IS-IS** + **ECMP** – Equal-Cost Multi-Path).
- **Loại bỏ nhu cầu dùng HSRP/VRRP:** Địa chỉ Default Gateway (`10.1.1.1`) được cấu hình trực tiếp dưới dạng **Distributed Anycast Gateway** ngay trên từng Edge Switch (`SW3`), cho phép thiết bị đầu cuối di chuyển (*roaming*) giữa các switch mà không cần đổi Gateway.
- **Thu hẹp miền lỗi:** Các vấn đề Layer 2 (như Broadcast Storm) bị cô lập tại từng Edge Switch.

---

## 5. Đóng gói VXLAN và Định tuyến LISP trong SDA *(VXLAN Encapsulation & LISP Control Plane)*

Trong SDA, **Control Plane** sử dụng giao thức **LISP (Locator/ID Separation Protocol)** để xác định vị trí thiết bị, còn **Data Plane** sử dụng **VXLAN (Virtual Extensible LAN)** để đóng gói và chuyển tiếp gói tin.

### 5.1. Nguyên lý Đóng gói VXLAN trong SDA *(Fundamentals of VXLAN Encapsulation in SDA)*

```text
    Ingress Fabric Edge Node           Egress Fabric Edge Node
    10.1.1.1     +-----+  VXLAN Tunnel +-----+     10.1.2.2
      [PC]=======| SW1 |===============| SW2 |=======[PC]
                 +-----+               +-----+
        |
        v
  +-----------+
  | LAN Frame |
  +-----------+
        |   (Đóng gói thêm Outer Header tại SW1)
        +----------------------------+
                                     v
                +----+-----+-------+-----------+
                | IP | UDP | VXLAN | LAN Frame |--->
                +----+-----+-------+-----------+
```

- Khi host `10.1.1.1` gửi một **LAN Frame** (Ethernet Frame gốc) vào **Ingress Fabric Edge Node** (`SW1`), `SW1` sẽ đóng gói toàn bộ **LAN Frame** này vào bên trong một gói tin mới gồm: **Outer IP Header + UDP Header + VXLAN Header**.
- Nhờ lớp bọc **IP/UDP/VXLAN**, khung tin Layer 2 (hoặc gói tin Overlay) có thể đi xuyên qua mạng **Underlay Layer 3** đến **Egress Fabric Edge Node** (`SW2`), nơi gói tin được gỡ bỏ lớp vỏ ngoài để giao tới đích `10.1.2.2`.

---

### 5.2. Mạng Underlay SDA sử dụng dải `172.16.0.0` *(SDA Underlay Using 172.16.0.0)*

Mạng Underlay sử dụng một không gian địa chỉ IP riêng (ví dụ dải `172.16.0.0`) để gán cho các Edge/Transit Switch làm địa chỉ định danh vận chuyển (thường là IP Loopback).

```text
                        172.16.3.3
                         +-----+
                     +---| SW3 |---+
                     |   +-----+   |
        172.16.1.1   |             |   172.16.2.2
         +-----+     |             |     +-----+
         | SW1 |-----+             +-----| SW2 |
         +-----+     |             |     +-----+
                     |   +-----+   |
                     +---| SW4 |---+
                         +-----+
                        172.16.4.4
```

- Giao thức định tuyến nền (như **IS-IS**) đảm bảo các địa chỉ Underlay `172.16.1.1`, `172.16.2.2`, `172.16.3.3`, `172.16.4.4` luôn thông suốt với nhau.

---

### 5.3. Đường hầm VXLAN và Không gian IPv4 của Doanh nghiệp *(VXLAN Tunnel and Endpoints with IPv4 Addresses in the Same IPv4 Space)*

```text
  10.1.1.1  +-----+ 10.3.3.1      10.3.3.2 +-----+  10.1.2.2
    [PC]====| SW1 |========================| SW2 |====[PC]
            +-----+      VXLAN Tunnel      +-----+
                       Subnets of Enterprise
                             (Overlay)
```

- Trong kiến trúc Overlay, các subnet của người dùng đầu cuối (`10.1.1.1`, `10.1.2.2`) thuộc về không gian địa chỉ doanh nghiệp (**Subnets of Enterprise – Overlay**).
- Các đầu đường hầm VXLAN cũng có thể sử dụng địa chỉ thuộc không gian IPv4 của doanh nghiệp (ví dụ `10.3.3.1` ↔ `10.3.3.2`) hoặc địa chỉ Underlay riêng biệt, tách bạch hoàn toàn việc định tuyến cho thiết bị người dùng khỏi bảng định tuyến vật lý lõi.

---

### 5.4. Quy trình Hoạt động của LISP Control Plane (Đăng ký, Truy vấn & Chuyển tiếp)

Trong **LISP**, hai khái niệm cốt lõi bạn phải thuộc lòng cho kỳ thi CCNA:
- **EID (Endpoint Identifier):** Địa chỉ IP hoặc subnet của thiết bị đầu cuối trong mạng **Overlay** (ví dụ: `10.1.3.0/24`, `10.1.4.0/24`).
- **RLOC (Routing Locator):** Địa chỉ IP thuộc mạng **Underlay** của Fabric Edge Node đang gắn kết nối tới EID đó (ví dụ: `172.16.3.3`, `172.16.4.4`).

#### Bước 1–2: Edge Nodes đăng ký EID với LISP Map Server *(Edge Nodes Register IPv4 Prefixes with LISP Map Server)*

```text
  +-----+                            RLOC 172.16.3.3
  | SW1 |                                +-----+  EID
  +-----+               (1) Map-Register | SW3 |  10.1.3.0/24
                    .--------------------+-----+
                   /
                  v                  RLOC 172.16.4.4
          +---------------+ (2)          +-----+  EID
          |   LISP Map    |<-------------| SW4 |  10.1.4.0/24
          |    Server     |              +-----+
          +---------------+
```

| Bước *(Step)* | Tiền tố đầu cuối — **EID** | Địa chỉ định vị — **RLOC** | Hành động *(Action)* |
|:---:|---|---|---|
| **①** | `10.1.3.0/24` | `172.16.3.3` (`SW3`) | `SW3` gửi thông điệp đăng ký prefix `10.1.3.0/24` lên **LISP Map Server**. |
| **②** | `10.1.4.0/24` | `172.16.4.4` (`SW4`) | `SW4` gửi thông điệp đăng ký prefix `10.1.4.0/24` lên **LISP Map Server**. |

#### Bước 3–7: Ingress Tunnel Router (SW1) khám phá Egress Tunnel Router (SW3) *(ITR SW1 Discovers ETR SW3 Using LISP)*

```text
  [Packet: Dest. = 10.1.3.1]
         | (3)
         v                           RLOC 172.16.3.3
      +-----+       (7) Map-Reply        +-----+  EID
      | SW1 |<---------------------------| SW3 |  10.1.3.0/24
      +-----+                            +-----+
         \                                  ^
       (4)\ Map-Request                 (6)/
           v                              /
       +---------------+                 /
       |   LISP Map    |----------------+
       |    Server     |  (5) Lookup EID->RLOC
       +---------------+
```

| Bước *(Step)* | Diễn giải chi tiết *(Detailed Flow)* |
|:---:|---|
| **③** | Một gói tin hướng tới đích `10.1.3.1` đi vào `SW1` (**Ingress Tunnel Router – ITR**). `SW1` chưa biết `10.1.3.1` nằm sau switch nào. |
| **④** | `SW1` gửi yêu cầu truy vấn (**Map-Request**) tới **LISP Map Server** để hỏi vị trí của `10.1.3.1`. |
| **⑤** | **LISP Map Server** tra cứu bảng ánh xạ: `10.1.3.0/24` → **RLOC `172.16.3.3`** (bảng còn lưu `10.1.4.0/24` → `172.16.4.4`). |
| **⑥** | **LISP Map Server** chuyển tiếp yêu cầu tới **Egress Tunnel Router (ETR)** đang giữ subnet đó là `SW3` (`RLOC 172.16.3.3`). |
| **⑦** | `SW3` phản hồi trực tiếp (**Map-Reply**) về `SW1`, xác nhận rằng mọi gói tin đến `10.1.3.0/24` hãy gửi tới RLOC `172.16.3.3`. |

#### Bước Chuyển tiếp Dữ liệu dựa trên Ánh xạ LISP *(ITR SW1 Forwards Based on LISP Mapping to SW3)*

Sau khi `SW1` lưu ánh xạ `10.1.3.0/24 → 172.16.3.3` vào bộ nhớ đệm cục bộ, `SW1` đóng gói gói tin gốc và chuyển tiếp qua đường hầm VXLAN tới `SW3`:

```text
          Dest.=172.16.3.3   Dest.=10.1.3.1
               |                  |
               v                  v
          +----+-----+-------+----------+
          | IP | UDP | VXLAN | Original |--->
          +----+-----+-------+----------+
     +-----+                            +-----+
     | SW1 |====== VXLAN Tunnel ========| SW3 | 10.1.3.0/24
     +-----+                            +-----+ (RLOC 172.16.3.3)
```

- **Outer IP Destination:** `172.16.3.3` (RLOC của `SW3` để định tuyến trên mạng Underlay).
- **Inner Original Packet Destination:** `10.1.3.1` (EID của thiết bị đích ở mạng Overlay).
- Khi đến `SW3`, switch này tháo bỏ lớp vỏ `IP/UDP/VXLAN` và giao gói tin gốc tới host `10.1.3.1`.

---

## 6. Giao diện Northbound & Southbound của Cisco DNA Center *(Northbound and Southbound Interfaces)*

```text
  [Admin]    [Admin]             [Admin]    [Admin]
    | Script   | GUI               | Script   | GUI
    v          |                   v          |
  (REST API)   |               (REST API)     |
    |          |                   v          v
    |          |            +-------------------------+
    |          |            |  Cisco or Vendor App    |
    |          |            +-------------------------+
    |          |                         |
    v          v                         v (REST API)
  +---------------------------------------------------+
  |                    DNA Center                     |
  +---------------------------------------------------+
                           |
         Telnet/SSH        |       NETCONF
         SNMP              |       RESTCONF
                           v
              (   [SW] --- [SW] --- [SW]   )
              (     Network Infrastructure )
```

### Bảng tổng hợp Giao diện trên Cisco DNA Center:

| Hướng giao tiếp *(Interface)* | Giao thức / Công cụ *(Protocols / Tools)* | Chức năng *(Function)* |
|---|---|---|
| **Northbound Interface (NBI)** *(Hướng Bắc)* | **GUI** (Giao diện Web), **REST API** (dùng cho Script, **Cisco or Vendor App**) | Cho phép quản trị viên hoặc phần mềm tự động hóa bên ngoài tương tác, khai báo ý định (*Intent*) và lấy dữ liệu từ DNA Center. |
| **Southbound Interface (SBI)** *(Hướng Nam)* | **Truyền thống:** `Telnet/SSH`, `SNMP`<br>**Hiện đại (Programmable):** `NETCONF`, `RESTCONF` | Cho phép DNA Center giao tiếp xuống các thiết bị mạng (Switch, Router, WLC) để thu thập trạng thái, giám sát và đẩy cấu hình tự động. |

---

## 7. Quản lý Chính sách Bảo mật: Từ ACL Truyền thống đến Scalable Group Access

### 7.1. Sự phức tạp của ACL Truyền thống qua nhiều lần thay đổi *(Lines (ACEs) in an ACL after Two & Six Changes)*

Trong mạng truyền thống, quản trị viên phải cấu hình **Access Control List (ACL)** dựa trên địa chỉ IP trên từng thiết bị. Theo thời gian, khi có nhiều yêu cầu thay đổi nghiệp vụ, các dòng lệnh **ACE (Access Control Entry)** bị chèn xen kẽ và trở nên cực kỳ rối rắm:

```text
  Sau 2 lần thay đổi:            Sau 6 lần thay đổi (rối rắm):
  +--------+                     +--------+
  | ACE 1  | \                   | ACE 1  | \
  | ACE 2  |  > (1) Lần đầu      | ACE 2  |  > (1)
  | ACE 3  | /                   | ACE 3  | /  <---+
  +--------+                     +--------+        |
  | ACE 4  | \ (2) Hai tháng     | ACE 4  | \      |
  | ACE 5  | /     sau           | ACE 5  |  >(6)  |--(5) Chèn
  +--------+                     | ACE 6  | / (3)  |  rải rác
  | Permit |                     +--------+        |
  +--------+                     | ACE 7  | \      |
                                 | ACE 8  |  >(4)<-+
                                 | ACE 9  | /      |
                                 +--------+        |
                                 | ACE 10 | <------+
                                 | ACE 11 | \ (2)
                                 | ACE 12 | /
                                 +--------+
                                 |(Permit)|
                                 +--------+
```

- **Vấn đề:** Ở lần thay đổi thứ 5 (`(5)`), các dòng ACE mới phải chèn rải rác vào nhiều vị trí (`ACE 3`, `ACE 8`, `ACE 10`) để đảm bảo đúng thứ tự xử lý từ trên xuống dưới của ACL. Việc sửa đổi thủ công trên hàng chục switch rất dễ gây lỗi bảo mật hoặc mất kết nối.

---

### 7.2. Đơn giản hóa với Chính sách trên DNA-C *(DNA-C IP Security Policies (Northbound) to Simplify Operations)*

Thay vì chỉnh sửa từng dòng ACE trên từng switch, **Cisco DNA Center** cho phép định nghĩa các chính sách bảo mật ở tầng **Northbound**, sau đó tự động biên dịch và triển khai đồng bộ xuống toàn bộ **SDA Fabric**.

```text
  [Policy 1]   [Policy 2]   [Policy 3]
      |   [Policy 4]   [Policy 5]   [Policy 6]
      |       |     |       |     |       |
      v       v     v       v     v       v
  +-------------------------------------------+
  |                   DNA-C                   |
  +-------------------------------------------+
                        |
                        v
  +-------------------------------------------+
  |                SDA Fabric                 |
  +-------------------------------------------+
```

---

### 7.3. Bảng Ma trận Truy cập Nhóm *(Access Table for SDA Scalable Group Access)*

Trong SDA, bảo mật dựa trên **Scalable Group Tag (SGT)** (còn gọi là phân đoạn vi mô – *Micro-segmentation*), không phụ thuộc vào địa chỉ IP. Quản trị viên chỉ cần thiết lập ma trận cho phép/chặn giữa các nhóm vai trò (**Source** → **Destination**):

| Source \ Dest. *(Nguồn \ Đích)* | **Employee** *(Nhân viên)* | **Internet** *(Mạng ngoài)* | **Partner** *(Đối tác)* | **Guest** *(Khách)* |
|---|:---:|:---:|:---:|:---:|
| **Employee** *(Nhân viên)* | N/A | **Permit** | **Permit** | **Deny** |
| **Internet** *(Mạng ngoài)* | **Permit** | N/A | **Permit** | **Permit** |
| **Partner** *(Đối tác)* | **Permit** | **Permit** | N/A | **Deny** |
| **Guest** *(Khách)* | **Deny** | **Permit** | **Deny** | N/A |

---

### 7.4. Header VXLAN chứa SGT và VNID *(VXLAN Header with Source and Destination SGTs and VNIDs Revealed)*

Để thực thi chính sách nhóm xuyên suốt fabric mà không cần tra cứu IP ACL phức tạp trên từng chặng, header **VXLAN** trong SDA mang theo cả thông tin **SGT** và **VNID**.

```text
   10.1.1.1    +-----+                  +-----+    10.1.2.2
     [PC]======| SW1 |==================| SW2 |======[PC]
               +-----+   VXLAN Tunnel   +-----+

            Source  Dest.  Source  Dest.
             SGT     SGT    VNID    VNID
     +----+-----+-----+------+------+------+--------------+
     | IP | UDP | SGT | SGT  | VNID | VNID | Original Eth |-->
     +----+-----+-----+------+------+------+--------------+
                \__________________________/
                           VXLAN
```

- **SGT (Scalable Group Tag):** Thẻ định danh nhóm người dùng/thiết bị (ví dụ: Employee, Partner, Guest) dùng cho **Micro-segmentation** (phân đoạn vi mô dựa trên chính sách nhóm).
- **VNID (Virtual Network Identifier):** Mã định danh mạng ảo (tương ứng với từng **VRF** / Virtual Network độc lập) dùng cho **Macro-segmentation** (phân tách các mạng logic riêng biệt như Corporate, IoT, Guest trên cùng một hạ tầng vật lý).

---

## 8. Quản trị Trực quan với Cisco DNA Center *(DNA Center Topology Map & Device Details)*

So với quản lý campus truyền thống (SSH vào từng thiết bị chạy lệnh `show`), **Cisco DNA Center** cung cấp giao diện quản trị tập trung, trực quan và tự động cập nhật tình trạng sức khỏe (*Health Score*) của toàn bộ hạ tầng có dây lẫn không dây.

### 8.1. Bản đồ Topology trên DNA Center *(DNA Center Topology Map)*

Trong màn hình **Cisco DNA Center → Topology**, hệ thống hiển thị:
- **Cây phân cấp địa điểm *(Hierarchy)* bên trái:**
  - `Global` → `Unassigned Devices (0)`
  - `AUS` → `Sydney` (`BuildingB`, `NSYD5`, `STL-1`, `SYD1`)
  - `EU` → `Barcelona`
  - `India`
- **Thanh công cụ lọc & tìm kiếm:** `Filter`, `Display`, tìm kiếm nhanh theo `device IP, type, role, family & MAC`, bật/tắt lớp hiển thị `Device Health` và `Link Health`.
- **Sơ đồ kết nối trực quan *(Topology Graph)*:**
  - Hiển thị các switch và thiết bị không dây kèm điểm sức khỏe (**Health Score**, ví dụ `10/10`), gồm:
    - `spine1.abc.in.labb.local` (Health: `10`) kết nối xuống:
    - `leaf1.labb.local` (Health: `10`)
    - `leaf2.labb.local` (Health: `10`)
    - `3504_WLC` (Wireless LAN Controller, Health: `10`)

---

### 8.2. Xem chi tiết Switch khi Di chuột và Nhấp chọn *(Hover and Click Details About One Cisco 9300 Switch from DNA Center)*

Khi nhấp chọn một thiết bị trên bản đồ Topology (ví dụ thiết bị `spine1.abc.in.labb.local` — slide minh họa tiêu đề là switch Cisco Catalyst dòng 9300/38xx trong bảng chi tiết), DNA Center mở bảng thông tin nhanh cùng tùy chọn **Tag Device** và **Device 360 View**:

| Thuộc tính trên DNA Center *(Field)* | Giá trị hiển thị minh họa *(Displayed Value)* | Ý nghĩa *(Meaning)* |
|---|---|---|
| **Device Name / Type** | `spine1.abc.in.labb.local` *(Cisco Catalyst38xx stack-able ethernet switch)* | Tên thiết bị (*Hostname*) và dòng thiết bị |
| **IP Address** | `10.10.20.80` | Địa chỉ IP quản trị của switch |
| **Software Version** | `16.3.5b` | Phiên bản hệ điều hành Cisco IOS XE đang chạy |
| **Family** | `Switches and Hubs` | Nhóm họ thiết bị mạng |
| **Network Role** | `DISTRIBUTION` | Vai trò thiết bị trong kiến trúc mạng |
| **MAC Address** | `70:01:b5:5d:1b:00` | Địa chỉ vật lý MAC của thiết bị |
| **Platform** | `WS-C3850-24P-L` | Mã phần cứng (*Hardware Model*) |

> **Ghi nhớ ôn thi:** Với **Cisco DNA Center**, việc kiểm tra tồn kho thiết bị (*Inventory*), nâng cấp phần mềm (*SWIM*), gán vai trò (*Network Role*), giám sát sức khỏe (*Assurance / Device 360*) và triển khai chính sách đều được thực hiện tập trung từ một màn hình duy nhất thay vì cấu hình thủ công từng thiết bị.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ Tiếng Anh *(English Term)* | Giải nghĩa Tiếng Việt *(Vietnamese Meaning)* |
|---|---|
| **Cisco DNA Center (DNA-C)** | Bộ điều khiển trung tâm (SDN Controller) quản lý, tự động hóa và giám sát mạng campus/branch của Cisco |
| **Software-Defined Access (SDA)** | Kiến trúc mạng truy cập định nghĩa bằng phần mềm của Cisco, kết hợp Underlay, Overlay, LISP, VXLAN và SGT |
| **Underlay** | Hạ tầng mạng vật lý và định tuyến Layer 3 (ví dụ IS-IS) cung cấp kết nối IP giữa các node trong fabric |
| **Overlay** | Mạng logic ảo chạy phía trên Underlay thông qua các đường hầm VXLAN để truyền dữ liệu người dùng |
| **Fabric** | Tổng thể hệ thống mạng SDA hoàn chỉnh bao gồm cả Underlay và Overlay |
| **Control Plane / Data Plane** | Mặt phẳng điều khiển (quyết định đường đi/chính sách) và Mặt phẳng dữ liệu (chuyển tiếp gói tin thực tế) |
| **Northbound Interface (NBI) / API** | Giao diện hướng Bắc (GUI, REST API) giúp người dùng hoặc ứng dụng bên ngoài giao tiếp với Controller |
| **Southbound Interface (SBI)** | Giao diện hướng Nam giúp Controller đẩy cấu hình xuống thiết bị mạng qua SSH/Telnet, SNMP, NETCONF, RESTCONF |
| **VXLAN (Virtual Extensible LAN)** | Giao thức đóng gói frame Layer 2 (hoặc gói tin Overlay) trong gói tin UDP/IP để đi qua mạng Layer 3 Underlay |
| **LISP (Locator/ID Separation Protocol)** | Giao thức Control Plane tách biệt định danh thiết bị đầu cuối (EID) khỏi vị trí định tuyến trên mạng lõi (RLOC) |
| **EID (Endpoint Identifier)** | Địa chỉ IP hoặc prefix của thiết bị đầu cuối trong mạng Overlay |
| **RLOC (Routing Locator)** | Địa chỉ IP mạng Underlay của Fabric Edge Node đại diện cho các EID kết nối tới nó |
| **ITR / ETR** | Ingress Tunnel Router (node đóng gói đầu vào) / Egress Tunnel Router (node giải nén đầu ra) trong LISP/VXLAN |
| **LISP Map Server** | Máy chủ lưu trữ cơ sở dữ liệu ánh xạ giữa EID và RLOC để trả lời các truy vấn đường đi |
| **Anycast Gateway** | Cơ chế đặt cùng một địa chỉ Default Gateway trên tất cả Edge Switch trong SDA, giúp bỏ qua HSRP |
| **SGT (Scalable Group Tag)** | Thẻ gắn nhóm bảo mật trong header VXLAN, dùng để áp dụng chính sách truy cập theo nhóm thay cho IP ACL |
| **VNID (Virtual Network Identifier)** | Định danh mạng ảo (tách biệt các VRF/Virtual Network) nằm trong header VXLAN |
| **NETCONF / RESTCONF** | Giao thức quản trị và cấu hình mạng hiện đại có thể lập trình được trên giao diện Southbound |

---

[← Quay lại Mục lục](../README.md)
