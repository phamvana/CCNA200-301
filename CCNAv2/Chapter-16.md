# Chapter 16: Introduction to Controller-Based Networking *(Giới thiệu về Mạng dựa trên Bộ điều khiển)*

> **Tài liệu ôn thi CCNA 200-301 (Volume 2)** — Trình bày song ngữ Anh – Việt, tối ưu cho việc đọc trên điện thoại và GitHub.

---

## Mục tiêu bài học (Objectives)

Theo định hướng nội dung của **CCNA 200-301 Volume 2 – Chapter 16** *(Slide 2)*, sau khi học xong chương này bạn sẽ nắm vững:

- **Explain the role and function of network components** *(Giải thích vai trò và chức năng của các thành phần mạng)*:
  - **Endpoints** *(Thiết bị đầu cuối)*
  - **Servers** *(Máy chủ)*
- **Describe characteristics of network topology architectures** *(Mô tả đặc điểm của các kiến trúc tô-pô mạng)*:
  - **Spine-leaf** *(Kiến trúc Spine-Leaf)*
- **Explain how automation impacts network management** *(Giải thích cách tự động hóa tác động đến công tác quản trị mạng)*
- **Compare traditional networks with controller-based networking** *(So sánh mạng truyền thống với mạng dựa trên bộ điều khiển — Controller-Based Networking)*
- **Describe controller-based and software defined architectures (overlay, underlay, and fabric)** *(Mô tả kiến trúc dựa trên bộ điều khiển và mạng định nghĩa bằng phần mềm — SDN, bao gồm Overlay, Underlay và Fabric)*:
  - **Separation of control plane and data plane** *(Sự tách biệt giữa Mặt phẳng Điều khiển và Mặt phẳng Dữ liệu)*
  - **Northbound and southbound APIs** *(Giao diện lập trình ứng dụng hướng Bắc – NBI và hướng Nam – SBI)*

---

## 1. Kiến trúc Truyền thống của Thiết bị Mạng (Traditional Network Planes & Processing)

Để hiểu cách **Controller-Based Networking** *(Mạng dựa trên Bộ điều khiển)* và **SDN (Software-Defined Networking)** thay đổi cách vận hành mạng, trước hết cần nắm rõ 3 mặt phẳng xử lý (**Planes**) và phần cứng bên trong thiết bị mạng truyền thống.

### 1.1. Data Plane Processing on Routers: Basics — Cơ bản về Xử lý Mặt phẳng Dữ liệu trên Router (Slide 3)

Trong mạng truyền thống, khi một thiết bị đầu cuối (**Host 1**) gửi dữ liệu qua nhiều bộ định tuyến (**R1**, **R2**, **R3**) tới thiết bị chuyển mạch (**SW1**) ở mạng đích, gói tin (**Packet**) được xử lý tuần tự qua từng chặng (**Hop-by-hop**):

```text
+------+     +----+     +----+     +----+     +-----+
|Host 1|--+--| R1 |-----| R2 |-----| R3 |--+--| SW1 |
+------+  |  +----+     +----+     +----+  |  +-----+
         (1)   (2)        (3)        (4)
       [==>]  [==>]      [==>]      [==>]
```

**4 bước xử lý cơ bản của Data Plane:**
1. **(1) Host 1 → R1:** `Host 1` đóng gói dữ liệu thành khung (**Frame** Layer 2) có địa chỉ MAC đích là cổng của `R1` và gửi lên đường truyền.
2. **(2) R1 → R2:** `R1` nhận frame, gỡ bỏ **Layer 2 Header** cũ, kiểm tra địa chỉ IP đích trong **Routing Table** (bảng định tuyến) / **CEF**, đóng gói **Layer 2 Header** mới cho liên kết sang `R2` và đẩy gói tin đi.
3. **(3) R2 → R3:** `R2` lặp lại quy trình tra cứu bảng định tuyến và đóng gói lại Layer 2 header để chuyển tiếp sang `R3`.
4. **(4) R3 → SW1:** `R3` gỡ Layer 2 header cũ, đóng gói frame mới hướng về mạng đích qua `SW1` (Switch sẽ dựa vào bảng địa chỉ MAC để chuyển tới máy đích).

> Toàn bộ công việc nhận, tra bảng, đóng gói lại và chuyển tiếp gói tin người dùng này thuộc về **Data Plane** *(Mặt phẳng Dữ liệu / Forwarding Plane)*.

---

### 1.2. Control and Data Planes of Routers — Mặt phẳng Điều khiển và Mặt phẳng Dữ liệu (Slide 4)

Trong mô hình **Router truyền thống**, mỗi thiết bị đều tự vận hành cả **Control Plane** và **Data Plane** độc lập:

```text
    +-- R1 --+        +-- R2 --+        +-- R3 --+
    |Control |<-OSPF->|Control |<-OSPF->|Control |
    | Plane  |        | Plane  |        | Plane  |
    +---+----+        +---+----+        +---+----+
        | (Table)         | (Table)         | (Table)
        v                 v                 v
pkt +---+----+  pkt   +---+----+  pkt   +---+----+  pkt
--->|  Data  |------->|  Data  |------->|  Data  |---->
    | Plane  |        | Plane  |        | Plane  |
    +--------+        +--------+        +--------+
```

**Phân biệt hai mặt phẳng:**
- **Control Plane (Mặt phẳng Điều khiển):** Là "bộ não" quyết định đường đi. Các router trao đổi thông tin định tuyến với nhau bằng giao thức phân tán như **OSPF** (hoặc EIGRP, BGP, STP trên Switch...) để tự tính toán và điền thông tin đường đi vào các bảng cho **Data Plane** sử dụng.
- **Data Plane (Mặt phẳng Dữ liệu):** Thực hiện chuyển tiếp gói tin (**packet**) thực tế dựa trên các bảng mà **Control Plane** đã xây dựng sẵn (như bảng **FIB/CEF**, bảng địa chỉ MAC).
- **Đặc điểm mạng truyền thống:** Cả **Control Plane** và **Data Plane** đều mang tính **phân tán (Distributed)** — mỗi router/switch tự chạy Control Plane riêng và tự ra quyết định cục bộ.

---

### 1.3. Management Plane for Configuration — Mặt phẳng Quản trị (Slide 5)

Ngoài Control Plane và Data Plane, thiết bị mạng còn có **Management Plane** *(Mặt phẳng Quản trị)* dùng để quản trị viên cấu hình, giám sát và thu thập nhật ký thiết bị:

```text
     +------ Telnet, SSH, SNMP, Syslog ------+
     |                                       |
     v                                       v
+--------------------+          +--------------------+
|  Management Plane  |          |  Management Plane  |
+--------------------+          +--------------------+
|   Control Plane    |<--OSPF-->|   Control Plane    |
+--------------------+          +--------------------+
|     Data Plane     |<--IPv4-->|     Data Plane     |
+--------------------+ Packets  +--------------------+
      Device 1                        Device 2
```

**Tổng hợp 3 mặt phẳng trên một thiết bị mạng:**

| Mặt phẳng *(Plane)* | Vai trò chính *(Role)* | Giao thức / Lưu lượng tiêu biểu |
| :--- | :--- | :--- |
| **Management Plane** *(Mặt phẳng Quản trị)* | Cấu hình, theo dõi, quản lý thiết bị; tác động gián tiếp lên Control & Data Plane. | **Telnet**, **SSH**, **SNMP**, **Syslog**, REST/NETCONF |
| **Control Plane** *(Mặt phẳng Điều khiển)* | Xây dựng các bảng điều hướng (Routing table, MAC table, ARP, STP). | **OSPF**, EIGRP, BGP, STP, LACP, ARP |
| **Data Plane** *(Mặt phẳng Dữ liệu)* | Chuyển tiếp trực tiếp lưu lượng người dùng dựa trên các bảng có sẵn. | **IPv4 Packets**, IPv6 Packets, Ethernet Frames |

---

### 1.4. Key Internal Processing Points in a Typical Switch — Thành phần Xử lý Nội bộ của Switch (Slide 6)

Bên trong một thiết bị chuyển mạch (**Switch**) điển hình, các mặt phẳng được xử lý bởi các thành phần phần cứng và bộ nhớ chuyên biệt:

```text
+--------------------+      +--------------------+
|     CPU (IOS)      |      |   RAM (Various)    |
+--------------------+      +--------------------+

+------------------------------------------------+
|  +----------------+      +------------------+  |
|  |   ASIC Logic   |<---->|TCAM Table Lookup |  |
|  +----------------+      +------------------+  |
|           (Hardware Data Plane)                |
+------------------------------------------------+
```

**Chức năng từng thành phần:**
- **CPU (IOS):** Chạy hệ điều hành **Cisco IOS**, đảm nhiệm **Management Plane** (SSH, SNMP, CLI) và **Control Plane** (STP, OSPF, học địa chỉ MAC mới, xử lý ngoại lệ).
- **RAM (Various):** Bộ nhớ làm việc dùng để lưu bảng định tuyến, cấu hình đang chạy (`running-config`), bộ đệm gói tin (**Packet Buffers**) và các tiến trình của IOS.
- **ASIC Logic (Application-Specific Integrated Circuit):** Vi mạch tích hợp chuyên dụng được thiết kế riêng cho việc chuyển mạch gói tin ở **Data Plane** với tốc độ dây (**Wire-speed**), không cần làm phiền đến **CPU**.
- **TCAM Table Lookup (Ternary Content-Addressable Memory):** Bộ nhớ tìm kiếm song song siêu tốc, cho phép **ASIC** tra cứu bảng chuyển tiếp Layer 2 (MAC), Layer 3 (FIB), **ACL** và **QoS** chỉ trong một chu kỳ xung nhịp.

---

## 2. Kiến trúc Mạng dựa trên Bộ điều khiển & SDN (Controller-Based Networking & APIs)

### 2.1. Centralized Control Plane and Distributed Data Plane — Control Plane Tập trung & Data Plane Phân tán (Slide 7)

Mô hình mạng định nghĩa bằng phần mềm (**SDN**) thuần túy tách rời **Control Plane** ra khỏi từng thiết bị mạng riêng lẻ và gom về một thực thể trung tâm gọi là **Controller** *(Bộ điều khiển)*:

```text
                 +--------------+
                 |  Controller  |
                 +--+----+---+--+
                    |    |   |  Southbound Interface (SBI)
       +------------+    |   +------------+
       | (SBI)           | (SBI)          | (SBI)
       v                 v                v
  +---------+       +---------+      +---------+
  |[X Ctrl] |       |[X Ctrl] |      |[X Ctrl] |
  |    |    |       |    |    |      |    |    |
  |    v    |       |    v    |      |    v    |
->|Data Pln |------>|Data Pln |----->|Data Pln |-->
  +---------+ pkt   +---------+ pkt  +---------+ pkt
   Device 1          Device 2         Device 3
```

**Điểm cốt lõi của kiến trúc này:**
- **Centralized Control Plane (Control Plane Tập trung):** **Controller** nắm giữ cái nhìn toàn cục (**Global View**) của toàn bộ hệ thống mạng, tự tính toán đường đi tối ưu và chính sách cho mọi thiết bị.
- **Distributed Data Plane (Data Plane Phân tán):** Các **Network Device** không còn tự chạy Control Plane cục bộ (`[X Ctrl]`), mà chỉ giữ lại **Data Plane** để nhận luật chuyển tiếp (**Flow Entries**) từ Controller và chuyển tiếp gói tin tốc độ cao.
- **Southbound Interface (SBI — Giao diện hướng Nam):** Kênh giao tiếp giữa **Controller** (phía trên) và các **Network Device** (phía dưới), tiêu biểu là giao thức **OpenFlow** (ví dụ với bộ điều khiển mã nguồn mở **OpenDaylight**).

---

### 2.2. Java API: Java Application Communicates with Controller — Giao tiếp Nội bộ qua Java API (Slide 8)

Một ứng dụng có thể chạy trực tiếp bên trong **Controller** (ví dụ viết bằng ngôn ngữ Java) và tương tác với nhân của bộ điều khiển (**Controller Core**) thông qua **Java API**:

```text
Inside the Controller
+------------------------------------------+
|               App (Java)                 |
|   API Call     Information      Flows    |
+------+-------------+--------------+------+
       |             ^              |
    [Java]          (1)            (2)
    [API ]           |              v
+------+-------------+--------------+------+
|     API                                  |
|             Controller Core              |
+------------------------------------------+
```

**Luồng tương tác bên trong Controller:**
1. **(1) Lấy thông tin (Information):** `App (Java)` gọi **Java API** để truy vấn trạng thái và tô-pô mạng hiện tại từ **Controller Core**.
2. **(2) Đẩy luồng xử lý (Flows):** Dựa trên logic ứng dụng, `App (Java)` lập trình và gửi các quy tắc luồng (**Flows**) xuống **Controller Core** để triển khai ra thiết bị mạng.

---

### 2.3. Process Example of a GET Using a REST API — Ví dụ Quy trình HTTP GET qua REST API (Slide 9)

Khi ứng dụng chạy bên ngoài **Controller** (trên máy chủ riêng hoặc máy quản trị), nó giao tiếp qua mạng bằng **REST API** (thường chạy trên giao thức **HTTP/HTTPS** và trao đổi dữ liệu dạng **JSON**):

```text
+-----------------------------------+
|               APP                 |
|     (1)       (2)---> (3)Variables|
+------+---------+------------------+
       |         ^
 HTTP  |         | HTTP GET Response:
 GET   v         |     JSON data
 URI  ( Network / Cloud )
       |         ^
       v         |
    +--+---------+--+
    |Controller API |
    +---------------+
```

**Quy trình 3 bước của một yêu cầu HTTP GET:**
1. **(1) Gửi yêu cầu (`HTTP GET URI`):** Ứng dụng (`APP`) gửi một lệnh `HTTP GET` kèm theo đường dẫn tài nguyên (**URI**) qua mạng tới **Controller API**.
2. **(2) Nhận phản hồi (`HTTP GET Response: JSON data`):** **Controller API** xử lý yêu cầu và trả về dữ liệu có cấu trúc ở định dạng **JSON**.
3. **(3) Lưu vào biến (`Variables`):** Ứng dụng (`APP`) phân tích cú pháp (**Parse**) chuỗi JSON nhận được và lưu các giá trị cần thiết vào các **Variables** (biến lập trình) để xử lý tiếp.

---

### 2.4. Architecture of NBI, Controller Internals, and SBI — Kiến trúc NBI, Nội bộ Controller và SBI (Slide 10)

Tổng quan kiến trúc phân lớp của một **SDN Controller** chuẩn gồm 3 tầng rõ rệt: **NBI**, **Core** và **SBI**.

```text
        +----------+
        | Your App |
        +----+-----+
             | (REST)
Controller   v
+------------+---------------------------------------+
| NBI | REST | Your Java | Built-in  | Built-in App  |
|     | API  | App       | App       |               |
|     |      +--(Java)---+-(Java)----+--(Java API)---+
+-----+------+-----------+-----------+---------------+
|Core |                Core Features                 |
+-----+----------------------------------------------+
| SBI |   OpenFlow, NetConf, PCEP, BGP-LS, OVSDB     |
+-----+----------------------------------------------+
                  |        |        |
                  v        v        v
               ( Network Devices Cloud )
```

**Giải thích các thành phần:**
- **NBI (Northbound Interface — Giao diện hướng Bắc):** Nằm ở phía trên của Controller, cung cấp giao diện cho các ứng dụng quản trị hoặc phần mềm tự động hóa của bạn (**Your App**) và các ứng dụng tích hợp sẵn (**Built-in App**). Giao diện NBI phổ biến nhất là **REST API** (cho ứng dụng bên ngoài) và **Java API** (cho ứng dụng chạy bên trong Controller).
- **Core (Core Features — Nhân xử lý cốt lõi):** Chứa cơ sở dữ liệu trạng thái mạng, thuật toán tính toán đường đi, phát hiện tô-pô và quản lý phiên kết nối.
- **SBI (Southbound Interface — Giao diện hướng Nam):** Nằm ở phía dưới của Controller, giao tiếp trực tiếp với hạ tầng thiết bị mạng bên dưới bằng các giao thức như **OpenFlow**, **NETCONF**, **PCEP**, **BGP-LS**, hoặc **OVSDB**.

> **Mẹo ghi nhớ cho kỳ thi CCNA:** **North** *(Bắc - lên trên)* hướng về phía **Ứng dụng / Người dùng** (**NBI**); **South** *(Nam - xuống dưới)* hướng về phía **Thiết bị mạng** (**SBI**).

---

## 3. Kiến trúc Cisco ACI (Application Centric Infrastructure)

**Cisco ACI** là giải pháp SDN dành cho **Data Center** (Trung tâm dữ liệu) của Cisco, nổi bật với thiết kế vật lý **Spine-Leaf** và mô hình quản trị dựa trên chính sách ứng dụng (**Intent-Based / Policy-Driven**).

### 3.1. Spine-Leaf Network Design — Thiết kế Mạng Spine-Leaf (Slide 11)

Thay vì kiến trúc 3 tầng truyền thống (*Core – Distribution – Access*) dễ bị nghẽn và mất băng thông dự phòng do **STP (Spanning Tree Protocol)** khóa cổng, **ACI** sử dụng tô-pô **2 tầng Spine-Leaf** (kiến trúc **Clos**):

```text
       [Spine 1]         [Spine 2]         [Spine 3]
        / | \ \           / / \ \           / / | \
       /  |  \ \---------/-+---\-\---------/ /  |  \
      /   |   \---------/---\---+-\---------/   |   \
     v    v            v     v  v  v            v    v
  [Leaf 1]         [Leaf 2]         [Leaf 3]     [Leaf 4]
  ||||||||         ||||||||         ||||||||     ||||||||
```

**Đặc điểm vàng của kiến trúc Spine-Leaf:**
- **Kết nối Full-Mesh giữa Spine và Leaf:** **Mỗi Leaf switch** kết nối tới **TẤT CẢ các Spine switch**.
- **Không kết nối ngang hàng:** Các **Spine** không nối trực tiếp với nhau; các **Leaf** cũng không nối trực tiếp với nhau.
- **Độ trễ đồng nhất (Consistent Latency):** Lưu lượng giữa hai máy chủ ở hai Leaf khác nhau luôn đi qua đúng **2 chặng** (*Leaf → Spine → Leaf*), tối ưu cực tốt cho lưu lượng **East-West** (máy chủ với máy chủ trong Data Center).
- **Dễ mở rộng:** Cần thêm băng thông thì gắn thêm **Spine switch**; cần thêm cổng cắm máy chủ thì gắn thêm **Leaf switch**.
- **Khái niệm Underlay, Overlay và Fabric trong ACI:**
  - **Underlay:** Hạ tầng phần cứng vật lý (**Spine**, **Leaf** switch Nexus 9000 và cáp kết nối giữa chúng) cùng giao thức định tuyến nền (IS-IS).
  - **Overlay:** Mạng logic ảo chạy chồng lên trên **Underlay** (ví dụ sử dụng **VXLAN** để đóng gói lưu lượng giữa các Leaf, tách biệt hoàn toàn địa chỉ logic của ứng dụng với cấu trúc vật lý).
  - **Fabric:** Toàn bộ hệ thống thống nhất gồm cả **Underlay** và **Overlay** hoạt động như một thực thể logic duy nhất dưới sự quản lý của **APIC**.

---

### 3.2. Endpoints Found on the Leaf Switches Only — Thiết bị Đầu cuối chỉ gắn vào Leaf Switch (Slide 12)

Một quy tắc thiết kế bất biến trong **Spine-Leaf**: mọi **Endpoint** *(thiết bị đầu cuối)* và bộ điều khiển đều **CHỈ được kết nối vào Leaf switch**, tuyệt đối không cắm vào **Spine switch**.

```text
     [Spine 1]         [Spine 2]         [Spine 3]
        | \               / \               / |
       (Full Mesh to all 4 Leaf Switches below)
        |                 |                 |
    [Leaf 1]          [Leaf 2]          [Leaf 3]     [Leaf 4]
       |                 |  \             /             |
       v                 v   \           /              v
   (Router)        [Physical  +---[UCS]--+           [APIC]
                    Server]     [vSwitch]
                               [VM|VM|VM]
```

**Các thành phần gắn vào Leaf switch trên sơ đồ:**
- **Router (External Gateway):** Kết nối ra mạng WAN hoặc Internet bên ngoài.
- **Physical Server:** Máy chủ vật lý đơn lẻ.
- **Cisco UCS Server:** Chứa **vSwitch** và nhiều máy ảo (**VM**), có thể nối dự phòng (**Dual-homed**) tới hai Leaf switch khác nhau (`Leaf 2` và `Leaf 3`).
- **APIC (Application Policy Infrastructure Controller):** Cụm máy chủ đóng vai trò bộ điều khiển trung tâm của ACI cũng gắn trực tiếp vào các **Leaf switch**.

---

### 3.3. Endpoint Groups (EPGs) and Policies — Nhóm Thiết bị Đầu cuối và Chính sách (Slide 13)

Trong **Cisco ACI**, thay vì cấu hình thủ công hàng loạt địa chỉ IP vào ACL trên từng switch, người quản trị gom nhóm các thiết bị có cùng vai trò ứng dụng vào các **Endpoint Groups (EPGs)** và định nghĩa **Policy** *(Chính sách / Contract)* cho phép chúng giao tiếp với nhau:

```text
+----------+        +-------+        +-------+        +------+
|  (R1)    | Policy | Web 1 | Policy | App 1 | Policy | DB 1 |
|  (R2)    |<------>| Web 2 |<------>| App 2 |<------>| DB 2 |
|          |        | Web 3 |        |       |        | DB 3 |
+----------+        +-------+        +-------+        +------+
EPG External         EPG Web          EPG App          EPG DB
```

**Ý nghĩa của mô hình EPG & Policy:**
- Các nhóm **EPG** ví dụ: `EPG External` (`R1`, `R2`), `EPG Web` (`Web 1–3`), `EPG Application` (`App1–2`), `EPG DB` (`DB 1–3`).
- **Mô hình Whitelist (Cho phép theo chính sách):** Mặc định trong ACI, các thiết bị khác EPG **không thể giao tiếp với nhau** cho đến khi có một **Policy** (Contract) được thiết lập giữa hai EPG (ví dụ cho phép `EPG External` gọi HTTP/HTTPS tới `EPG Web`, `EPG Web` gọi `EPG Application`, và `EPG Application` truy vấn `EPG DB`).

---

### 3.4. Architectural View of ACI with APIC — APIC đẩy Intent xuống Control Plane của Switch (Slide 14)

Khác với mô hình OpenFlow thuần túy (loại bỏ Control Plane khỏi switch), trong **Cisco ACI**, các switch **Nexus 9000** vẫn giữ **Control Plane** cục bộ để tự xử lý một phần nhiệm vụ mạng; **APIC** chỉ đẩy **Intent** *(ý định/chính sách)* xuống thông qua giao thức **OpFlex**:

```text
                   +------------+
                   |  The APIC  |
                   +---+--+--+--+
                       |  |  |  OpFlex
          +------------+  |  +------------+
          |               |               |
          v               v               v
    +-----------+   +-----------+   +-----------+
    |  Control  |   |  Control  |   |  Control  |
    |   Plane   |   |   Plane   |   |   Plane   |
    +-----+-----+   +-----+-----+   +-----+-----+
          |               |               |
          v               v               v
pkt +-----------+pkt+-----------+pkt+-----------+ pkt
--->|Data Plane |-->|Data Plane |-->|Data Plane |--->
    +-----------+   +-----------+   +-----------+
      Device 1        Device 2        Device 3
```

**Đặc trưng của kiến trúc ACI:**
- **APIC** đóng vai trò tập trung hóa quản trị chính sách (**Policy**) và cấu hình toàn hệ thống, gửi xuống các switch qua giao thức hướng Nam **OpFlex**.
- Các switch (**Network Device**) nhận chính sách từ APIC vào **Control Plane** của riêng mình, đồng thời tự phối hợp chạy các giao thức nội bộ của Fabric rồi nạp xuống **Data Plane**.
- Vì **Control Plane** vẫn tồn tại một phần trên thiết bị và một phần tập trung ở **APIC**, mức độ tập trung Control Plane của ACI được phân loại là **Partially** *(Một phần)*.

---

### 3.5. Controlling the ACI Data Center Network Using the APIC — Điều khiển Data Center ACI qua APIC (Slide 15)

**APIC Controller** đóng vai trò điểm điều khiển trung tâm duy nhất cho toàn bộ **ACI Data Center** (chạy trên các switch **Nexus 9000**), phục vụ đồng thời cả con người lẫn các phần mềm tự động hóa:

```text
+-----------------+
| Virtualization  |---+
+-----------------+   |
| Cloud Software  |---+   +------+        +--------------+
+-----------------+   +-->|      | OpFlex |  ACI DC with |
| Automation SW   |------>| APIC |------->|  Nexus 9000  |
+-----------------+   +-->|      |        |   Switches   |
| Admin (GUI)     |---+   +------+        +--------------+
+-----------------+   |                   (Some Control
| Admin (Scripts) |---+                  Plane in Switches)
+-----------------+
```

**Các đối tượng tương tác hướng Bắc (NBI) với APIC:**
- **Virtualization Software** *(Phần mềm ảo hóa như VMware vCenter)*
- **Cloud Software** *(Phần mềm quản lý đám mây)*
- **Automation Software** *(Công cụ tự động hóa như Ansible, Terraform)*
- **GUI** *(Quản trị viên thao tác trực quan qua giao diện web)*
- **Scripts** *(Kỹ sư mạng chạy script qua REST API / Python)*

Sau khi tiếp nhận yêu cầu/chính sách từ phía trên, **APIC Controller** biên dịch và đẩy xuống hệ thống **Nexus 9000 Switches** qua **OpFlex** (nơi vẫn giữ lại **Some Control Plane in Switches**).

---

## 4. Kiến trúc APIC-EM và So sánh các Mô hình (APIC-EM & Model Comparison)

### 4.1. APIC-EM Controller Model — Mô hình Bộ điều khiển APIC-EM (Slide 16)

Trước khi **Cisco DNA Center** *(nay là Catalyst Center)* ra đời cho mạng doanh nghiệp (**Enterprise Campus & WAN**), Cisco giới thiệu **APIC-EM (Application Policy Infrastructure Controller – Enterprise Module)**. Điểm khác biệt lớn nhất của **APIC-EM** là nó quản lý tập trung **các thiết bị mạng truyền thống sẵn có** mà **không thay đổi Control Plane** của thiết bị:

```text
        +----------+
        | Your App |
        +----+-----+
             | (REST)
Controller   v
+------------+---------------------------------------+
| NBI | REST | Topology | Path  | Plug n |   iWAN    |
|     | API  | Visual.  | Trace |  Play  |(Cisco App)|
+-----+------+----------+-------+--------+-----------+
|Core |                Core Features                 |
+-----+----------------------------------------------+
| SBI |           CLI (Telnet, SSH), SNMP            |
+-----+----------------------------------------------+
                           |
                           v
         ( Any Topology / Many Device Models )
```

**Các tầng trong APIC-EM:**
- **NBI (Northbound Interface):**
  - **REST API** cho phép tích hợp ứng dụng ngoài (**Your App**).
  - Các ứng dụng tích hợp sẵn từ Cisco (**Apps from Cisco**): **Topology Visualization** *(Trực quan hóa sơ đồ mạng)*, **Path Trace** *(Truy vết đường đi và kiểm tra ACL)*, **Plug n Play (PnP)** *(Cấp phát cấu hình tự động cho thiết bị mới)*, và **iWAN** *(Intelligent WAN)*.
- **Core:** Chứa **Core Features** quản lý danh mục thiết bị, cấu hình và trạng thái.
- **SBI (Southbound Interface):** Sử dụng các giao thức truyền thống quen thuộc là **CLI (Telnet, SSH)** và **SNMP** để giao tiếp xuống thiết bị. Nhờ vậy, APIC-EM hỗ trợ **Any Topology** *(mọi tô-pô mạng)* và **Many Device Models** *(nhiều dòng router/switch cũ và mới)*.

---

### 4.2. Points of Comparison: OpenFlow, ACI, and APIC Enterprise — Bảng So sánh Toàn diện (Slide 17)

Bảng so sánh chi tiết 3 mô hình **OpenFlow**, **Cisco ACI** và **Cisco APIC Enterprise (APIC-EM)** — đây là kiến thức cực kỳ hay gặp trong đề thi **CCNA 200-301**:

| Tiêu chí so sánh *(Criteria)* | OpenFlow | ACI | APIC Enterprise *(APIC-EM)* |
| :--- | :---: | :---: | :---: |
| **Changes how the device control plane works versus traditional networking**<br>*(Thay đổi cách Control Plane của thiết bị hoạt động so với mạng truyền thống?)* | **Yes** | **Yes** | **No** |
| **Creates centralized point from which humans and automation control the network**<br>*(Tạo ra điểm tập trung để con người và tự động hóa điều khiển mạng?)* | **Yes** | **Yes** | **Yes** |
| **Degree to which the architecture centralizes the control plane**<br>*(Mức độ tập trung hóa Control Plane của kiến trúc)* | **Mostly**<br>*(Gần như hoàn toàn)* | **Partially**<br>*(Một phần)* | **None**<br>*(Không tập trung)* |
| **SBIs used**<br>*(Giao thức Southbound Interface sử dụng)* | **OpenFlow** | **OpFlex** | **CLI / SNMP** |
| **Controllers mentioned in this chapter**<br>*(Bộ điều khiển được đề cập trong chương)* | **OpenDaylight** | **APIC** | **APIC-EM** |
| **Organization that is the primary definer/owner**<br>*(Tổ chức định nghĩa / sở hữu chính)* | **ONF** *(Open Networking Foundation)* | **Cisco** | **Cisco** |

**Điểm nhấn ôn thi nhanh:**
- Cả 3 mô hình đều **tạo điểm điều khiển tập trung** (**Yes**) cho con người (GUI) và tự động hóa (**REST API / Scripts**).
- Chỉ **OpenFlow** và **ACI** thay đổi cách hoạt động của **Control Plane** trên thiết bị; **APIC Enterprise (APIC-EM)** giữ nguyên Control Plane truyền thống (**No** / **None**) và đẩy cấu hình thông qua **CLI (Telnet/SSH)** và **SNMP**.
- Mức độ tập trung Control Plane giảm dần: **OpenFlow (Mostly)** → **ACI (Partially)** → **APIC-EM (None)**.

---

## 5. Tác động của Tự động hóa lên Dữ liệu Mạng (Automation & Structured Data)

Một trong những tác động lớn nhất của **Network Automation** *(Tự động hóa mạng)* là chuyển đổi cách thiết bị biểu diễn thông tin từ dạng văn bản tự do dành cho con người (**Unstructured CLI Output**) sang dữ liệu có cấu trúc dành cho máy tính (**Structured Data**).

### 5.1. Small Output from a Switch Command — Đầu ra CLI Truyền thống (Slide 18)

Khi kỹ sư mạng gõ lệnh `show` trên Switch Cisco IOS truyền thống, kết quả trả về là một khối văn bản thuần (**Plain Text / Unstructured Output**):

```text
SW1# show interfaces gigabit 0/1 switchport
Name: Gi0/1
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: On
```

**Hạn chế đối với tự động hóa:**
- Con người đọc rất dễ hiểu, nhưng máy tính/script muốn lấy ra thông số `dynamic auto` hay `static access` phải viết biểu thức chính quy (**Regex**) phức tạp để tách chuỗi (**Screen Scraping**). Chỉ cần một phiên bản IOS thay đổi dấu cách hoặc câu chữ là script có thể bị lỗi.

---

### 5.2. Python Dictionary with Variables Set to Needed Values — Dữ liệu Cấu trúc trong Python (Slide 19)

Với tự động hóa hiện đại (thông qua **REST API** trả về **JSON** hoặc sử dụng thư viện **Python**), dữ liệu từ thiết bị được lưu dưới dạng **Key-Value pairs** *(Cặp Khóa – Giá trị)* rõ ràng, ví dụ một **Python Dictionary** (`interface1`):

```python
>>> interface1
{'trunk-config': 'dynamic auto', 'trunk-status': 'static access'}
>>>
```

**Chú thích cú pháp:**
- `interface1`: Tên biến kiểu **Dictionary** (từ điển) trong Python, đặt trong cặp dấu ngoặc nhọn `{ }`.
- `'trunk-config'`: **Key** *(Khóa)* biểu diễn chế độ cấu hình (`Administrative Mode`), mang giá trị `'dynamic auto'`.
- `'trunk-status'`: **Key** *(Khóa)* biểu diễn trạng thái hoạt động thực tế (`Operational Mode`), mang giá trị `'static access'`.
- **Lợi ích:** Lập trình viên chỉ cần gọi `interface1['trunk-status']` để lấy ngay kết quả `'static access'` một cách chính xác tuyệt đối, không phụ thuộc vào cách căn lề hay định dạng văn bản của CLI.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ (English) | Giải thích (Tiếng Việt) |
| :--- | :--- |
| **Data Plane** | Mặt phẳng Dữ liệu — thực hiện tra cứu bảng (MAC, FIB/CEF, ACL) và chuyển tiếp gói tin/frame thực tế qua thiết bị (trên Switch xử lý tốc độ cao bằng ASIC và TCAM). |
| **Control Plane** | Mặt phẳng Điều khiển — "bộ não" chạy các giao thức (OSPF, EIGRP, BGP, STP...) để tính toán và xây dựng bảng cho Data Plane. |
| **Management Plane** | Mặt phẳng Quản trị — phục vụ cấu hình và giám sát thiết bị qua Telnet, SSH, SNMP, Syslog hoặc API. |
| **ASIC (Application-Specific Integrated Circuit)** | Vi mạch chuyên dụng trên Switch giúp xử lý chuyển mạch Data Plane ở tốc độ phần cứng (wire-speed). |
| **TCAM (Ternary Content-Addressable Memory)** | Bộ nhớ tốc độ cao cho phép ASIC tra cứu bảng MAC, ACL, QoS, FIB song song trong một chu kỳ xung nhịp. |
| **SDN (Software-Defined Networking)** | Kiến trúc mạng định nghĩa bằng phần mềm, tách rời Control Plane khỏi thiết bị phần cứng (hoặc tập trung hóa quản trị) thông qua Controller. |
| **Controller** | Bộ điều khiển trung tâm cung cấp góc nhìn toàn cục về mạng và giao diện lập trình (NBI) để điều khiển hạ tầng mạng qua SBI. |
| **Northbound Interface (NBI)** | Giao diện hướng Bắc của Controller, kết nối lên các ứng dụng bên ngoài hoặc tích hợp sẵn (thường dùng REST API hoặc Java API). |
| **Southbound Interface (SBI)** | Giao diện hướng Nam của Controller, giao tiếp xuống thiết bị mạng (ví dụ: OpenFlow, OpFlex, NETCONF, CLI/SSH, SNMP). |
| **REST API** | Giao diện lập trình ứng dụng hoạt động qua HTTP/HTTPS (GET, POST, PUT, DELETE), thường trao đổi dữ liệu bằng JSON. |
| **Spine-Leaf Architecture** | Kiến trúc mạng Data Center 2 tầng (Clos): mọi Leaf nối full-mesh tới mọi Spine; Endpoints chỉ nối vào Leaf, cho độ trễ nhất quán (2 hop). |
| **Underlay / Overlay / Fabric** | **Underlay**: hạ tầng vật lý Spine-Leaf và giao thức nền; **Overlay**: mạng ảo logic chạy bên trên (như VXLAN); **Fabric**: toàn bộ hệ thống Underlay + Overlay hoạt động thống nhất. |
| **Cisco ACI (Application Centric Infrastructure)** | Giải pháp SDN cho Data Center của Cisco gồm Spine-Leaf Nexus 9000, bộ điều khiển APIC và giao thức OpFlex. |
| **APIC (Application Policy Infrastructure Controller)** | Bộ điều khiển trung tâm của Cisco ACI, đẩy chính sách (Intent) xuống switch qua OpFlex. |
| **Endpoint Group (EPG)** | Nhóm các thiết bị đầu cuối có chung yêu cầu chính sách bảo mật/kết nối trong Cisco ACI; giao tiếp giữa các EPG tuân theo Policy (Contract). |
| **OpFlex** | Giao thức hướng Nam (SBI) do Cisco phát triển dùng trong ACI để APIC truyền chính sách xuống Control Plane của switch. |
| **OpenFlow / OpenDaylight / ONF** | Chuẩn SDN tách Control Plane gần như hoàn toàn (**Mostly**) ra khỏi thiết bị; SBI là OpenFlow, Controller tiêu biểu là OpenDaylight, do tổ chức ONF định nghĩa. |
| **APIC-EM (APIC Enterprise Module)** | Bộ điều khiển SDN thế hệ đầu cho mạng doanh nghiệp (Campus/WAN) của Cisco; dùng SBI là CLI (Telnet/SSH) và SNMP nên không thay đổi Control Plane truyền thống. |
| **Python Dictionary** | Cấu trúc dữ liệu dạng cặp khóa–giá trị (`{'key': 'value'}`) giúp lưu trữ và xử lý thông số mạng có cấu trúc thay cho văn bản CLI thô. |

---

[← Quay lại Mục lục](../README.md)
