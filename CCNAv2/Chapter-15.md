# Chapter 15: Cloud Architecture *(Kiến trúc Đám mây)*

> **Tài liệu ôn thi CCNA 200-301 (Volume 2)** — Trình bày song ngữ Anh – Việt, tối ưu cho việc đọc trên điện thoại và GitHub.

---

## Mục tiêu bài học (Objectives)

Theo định hướng nội dung của **CCNA 200-301 Volume 2 – Chapter 15**, sau khi học xong chương này bạn sẽ nắm vững:

- **Explain the role and function of network components — Servers** *(Giải thích vai trò và chức năng của các thành phần mạng: Máy chủ)*.
- **Describe the characteristics of network topology architectures — On-premises and cloud** *(Mô tả đặc điểm của các kiến trúc tô-pô mạng: Tại chỗ và Đám mây)*.
- **Explain virtualization fundamentals (virtual machines)** *(Giải thích các nguyên lý cơ bản về ảo hóa và máy ảo)*.

---

## 1. Máy chủ Doanh nghiệp & Ảo hóa (Servers & Virtualization Fundamentals)

### 1.1. Cisco UCS Servers: B-Series (Blade) — Máy chủ Phiến Cisco UCS dòng B

Trong các trung tâm dữ liệu hiện đại (**Data Center**), thay vì sử dụng từng máy chủ dạng tháp (**Tower**) hay gắn tủ rack rời rạc (**Rack-mount**) với dây nguồn và dây mạng riêng lẻ, doanh nghiệp thường triển khai **Blade Server** (máy chủ dạng phiến), tiêu biểu như dòng **Cisco UCS B-Series (Unified Computing System)**:

- Nhiều máy chủ phiến mỏng (**Blade**) được cắm gọn vào một khung vỏ chung (**Blade Chassis**), lắp đặt vừa vặn trong tủ rack tiêu chuẩn.
- Các **Blade** dùng chung hệ thống cấp nguồn (các module nguồn phía dưới chassis), hệ thống làm mát (quạt) và kết nối mạng tốc độ cao tích hợp phía sau khung vỏ, giúp tiết kiệm không gian, điện năng và giảm phức tạp khi đi dây.

---

### 1.2. Physical Server Model — Mô hình Máy chủ Vật lý Truyền thống

Ở mô hình máy chủ vật lý (**Physical Server Model**), một máy chủ phần cứng duy nhất chỉ chạy **một Hệ điều hành (One OS)** và nhiều ứng dụng (**Applications**) cùng chia sẻ trực tiếp tài nguyên trên hệ điều hành đó.

```text
+------------+------------+------------+------------+
|    App1    |    App2    |    App3    |    App4    |
+------------+------------+------------+------------+
|                 Operating System                  |
+------------+------------+------------+------------+
|  Storage   |    CPU     |    RAM     |  Network   |
+------------+------------+------------+------------+
            Physical Server Hardware
```

**Hạn chế của mô hình vật lý:**
- **Lãng phí tài nguyên:** CPU, **RAM**, **Storage** thường không được khai thác hết công suất vì mỗi máy chủ chỉ phục vụ một hệ điều hành.
- **Xung đột ứng dụng:** Các ứng dụng (`App1`–`App4`) chạy chung một **Operating System** nên có thể xung đột thư viện, cấu hình hoặc ảnh hưởng độ ổn định lẫn nhau.
- **Khó mở rộng và sao lưu:** Việc di chuyển hay sao lưu toàn bộ máy chủ gắn chặt với phần cứng vật lý.

---

### 1.3. Virtual Machines & Hypervisor — Máy ảo và Lớp Ảo hóa

Để khắc phục nhược điểm của mô hình vật lý, công nghệ ảo hóa (**Virtualization**) chèn một lớp phần mềm gọi là **Hypervisor** nằm giữa phần cứng vật lý (**Physical Hardware**) và các máy ảo (**Virtual Machine – VM**).

Dưới đây là mô hình **4 máy ảo chạy trên cùng một máy chủ vật lý (Four VMs Running on One Host; Hypervisor Manages the Hardware)**:

```text
+-------------+-------------+-------------+-------------+
|  VM 1       |  VM 2       |  VM 3       |  VM 4       |
| App|App|App | App|App|App | App|App|App | App|App|App |
| - - - - - - | - - - - - - | - - - - - - | - - - - - - |
|     OS      |     OS      |     OS      |     OS      |
+-------------+-------------+-------------+-------------+
|                      Hypervisor                       |
+-------------+-------------+-------------+-------------+
|   Storage   |     CPU     |     RAM     |   Network   |
+-------------+-------------+-------------+-------------+
                 Physical Host Hardware
```

**Nguyên lý hoạt động:**
- **Hypervisor** quản lý trực tiếp phần cứng thật (**Storage**, **CPU**, **RAM**, **Network**) và phân chia, cấp phát tài nguyên ảo cho từng **Virtual Machine (VM)**.
- Mỗi **VM** hoạt động như một máy tính độc lập hoàn chỉnh với **OS** riêng (có thể chạy đồng thời nhiều hệ điều hành khác nhau như Linux và Windows trên cùng một **Host**) và các ứng dụng (**App**) cô lập với nhau.

---

### 1.4. Virtualized Host Networking — Kết nối Mạng trên Máy chủ Ảo hóa với Virtual Switch

Khi nhiều **VM** chạy trên cùng một **Host**, chúng cần giao tiếp với nhau và ra mạng vật lý bên ngoài thông qua **Virtual Switch (vSwitch)** nằm ngay bên trong **Hypervisor**.

```text
+-----------------------------------------------------+
|                Server Hardware (Host)               |
|  +---------+   +---------+   +---------+   +------+ |
|  |  VM 1   |   |  VM 2   |   |  VM 3   |   | VM 4 | |
|  | App/OS  |   | App/OS  |   | App/OS  |   |App/OS| |
|  +----+----+   +----+----+   +----+----+   +--+---+ |
|     [vNIC]        [vNIC]        [vNIC]     [vNIC]   |
|       |             |             |          |      |
|       +-------------+------+------+----------+      |
|                            |                        |
|                    [ Virtual Switch ]               |
|                       |          |                  |
+-----------------------+----------+------------------+
              Physical  |          |  Physical
                NIC1    |  Trunks  |    NIC2
                        v          v
                   +--------------------+
                   | Physical Switch    |
                   |       (SW1)        |
                   +--------------------+
```

**Giải thích từng thành phần:**
1. **vNIC (Virtual NIC):** Mỗi **VM** được cấp một hoặc nhiều card mạng ảo (**vNIC**). Đối với hệ điều hành bên trong **VM**, **vNIC** hoạt động giống hệt card mạng vật lý.
2. **Virtual Switch (vSwitch):** Switch ảo chạy trong phần mềm (**Hypervisor**), kết nối các **vNIC** của các **VM** lại với nhau (cho phép lưu lượng nội bộ giữa các **VM** chuyển mạch ngay trong **Host** mà không cần đi ra ngoài).
3. **Physical NIC1 & Physical NIC2:** Các card mạng vật lý của máy chủ (**Host**), nối **Virtual Switch** xuống **Physical Switch (`SW1`)**.
4. **Trunks:** Đường kết nối giữa **Physical NIC** và **Physical Switch** thường được cấu hình dạng **802.1Q Trunk** để truyền đồng thời lưu lượng của nhiều **VLAN** khác nhau thuộc các **VM** trên cùng một máy chủ.

---

## 2. Kiến trúc Mạng Trung tâm Dữ liệu & Quy trình Truyền thống (Data Center Topology & Traditional Workflow)

### 2.1. Top-of-Rack (ToR) and End-of-Row (EoR) — Kiến trúc Switch Vật lý ToR và EoR

Trong trung tâm dữ liệu truyền thống (**Traditional Data Center**), các tủ máy chủ (**Server Racks**) được kết nối mạng theo mô hình phân cấp gồm **Top-of-Rack (ToR)** và **End-of-Row (EoR)**:

```text
   Rack 1          Rack 2          Rack 3         EoR Rack
+----------+    +----------+    +----------+    +----------+
|  ToR A   |----|----------|----|----------|--->|  EoR A   |
|  ToR B   |----|----------|----|----------|--->|  EoR B   |
+----------+    +----------+    +----------+    +----------+
| Server 1 |    | Server 1 |    | Server 1 |    |          |
| Server 2 |    | Server 2 |    | Server 2 |    | (Switch  |
| Server 3 |    | Server 3 |    | Server 3 |    |   Rack)  |
| Server 4 |    | Server 4 |    | Server 4 |    |          |
| Server 5 |    | Server 5 |    | Server 5 |    |          |
| Server 6 |    | Server 6 |    | Server 6 |    |          |
+----------+    +----------+    +----------+    +----------+
 (Mỗi Server nối dự phòng lên cả ToR A và ToR B trong rack)
```

**Đặc điểm kiến trúc:**
- **Top-of-Rack (ToR):** Mỗi tủ rack đặt 2 switch **ToR** ở trên cùng để tăng tính dự phòng (**Redundancy**). Toàn bộ các **Server** trong rack cắm dây trực tiếp lên cặp **ToR** này, giúp cáp nối ngắn và gọn.
- **End-of-Row (EoR):** Một tủ ở cuối dãy chứa các switch tổng hợp (**EoR**). Các cặp **ToR** của từng tủ rack kéo đường uplink (cáp quang tốc độ cao) về nối vào các switch **EoR** để liên thông giữa các tủ rack và đi ra ngoài mạng lõi.

---

### 2.2. Traditional Workflow — Quy trình Truyền thống (Con người yêu cầu Con người)

Trong môi trường ảo hóa truyền thống chưa tự động hóa thành đám mây (**Traditional Workflow: Customer (Human) Asks Virtualization (Human) for Service**), việc tạo hay thay đổi máy ảo phụ thuộc vào quy trình thủ công giữa các phòng ban:

```text
[Customers:      ]  (1) Change   [Server/Virt. ]  (2) GUI/API
[Devs, Operators ] ------------> [Engineers    ] ------------+
                                                             |
+------------------------------------------------------------+
|
v
[Virtualization Software]  (3) Add, Move,   [Data Center:     ]
[     (GUI / API)       ] --------------->  [Servers, Switch, ]
                            Delete VMs      [SAN Storage      ]
```

**Các bước trong quy trình truyền thống:**
1. **Bước (1):** Khách hàng nội bộ (**Customers**: **Developers**, **Operators**) gửi phiếu yêu cầu thay đổi (**Change Requests**) đến bộ phận hạ tầng.
2. **Bước (2):** Kỹ sư máy chủ/ảo hóa (**Server/Virtualization Engineers**) tiếp nhận yêu cầu, thao tác thủ công bằng cách bấm trên giao diện đồ họa (**GUI – Clicks**) hoặc chạy tập lệnh (**Script** qua **API**) vào phần mềm ảo hóa (**Virtualization Software**).
3. **Bước (3):** **Virtualization Software** thực hiện thêm, di chuyển hoặc xóa máy ảo (**Add, Move, Delete VMs**) trên hạ tầng **Data Center** (gồm tủ **Servers**, **Switches**, hệ thống lưu trữ **SAN**).
- **Nhược điểm:** Chậm chạp (có thể mất nhiều ngày hoặc nhiều tuần chờ duyệt và cấu hình thủ công), không đáp ứng được tốc độ triển khai linh hoạt.

---

## 3. Khái niệm Điện toán Đám mây (Cloud Computing Criteria & Workflows)

### 3.1. Cloud Computing Criteria — 5 Tiêu chí của Điện toán Đám mây

Theo chuẩn của **NIST** (được trình bày trong giáo trình CCNA), một hệ thống được gọi là **Cloud Computing** khi đáp ứng đầy đủ 5 tiêu chí cốt lõi sau:

| Tiêu chí (English) | Dịch nghĩa & Giải thích (Tiếng Việt) |
| :--- | :--- |
| **On-demand self-service** | **Tự phục vụ theo nhu cầu:** Người dùng (Dev/Ops) tự khởi tạo tài nguyên (VM, lưu trữ, mạng) qua cổng web hoặc API mà không cần chờ nhân viên IT xử lý thủ công. |
| **Broad network access** | **Truy cập mạng diện rộng:** Dịch vụ truy cập được qua mạng (Internet hoặc WAN) bằng các giao thức chuẩn từ nhiều thiết bị (laptop, điện thoại, máy chủ). |
| **Resource pooling** | **Tập hợp tài nguyên dùng chung:** Tài nguyên tính toán (CPU, RAM, Storage, Network) của nhà cung cấp được gom thành bể chung, cấp phát linh hoạt cho nhiều người dùng (**Multi-tenancy**). |
| **Rapid elasticity** | **Co giãn nhanh chóng:** Có thể tăng (**Scale out/up**) hoặc giảm (**Scale in/down**) tài nguyên tức thì theo lưu lượng thực tế, tạo cảm giác vô hạn cho người dùng. |
| **Measured service** | **Dịch vụ được đo lường:** Hệ thống tự động giám sát, đo đếm mức sử dụng (CPU giờ, dung lượng GB, băng thông...) để tính phí (**Pay-as-you-go**) hoặc báo cáo nội bộ (**Chargeback/Showback**). |

---

### 3.2. Basic Private Cloud Workflow — Quy trình Đám mây Riêng (Private Cloud)

Trong mô hình **Private Cloud** (đặt tại **Data Center** nội bộ của doanh nghiệp), đội ngũ **Cloud Team** thiết lập sẵn danh mục dịch vụ tự động hóa (**Cloud Services Catalog**) để **Developer** và **Operator** tự tạo **VM** chỉ trong vài phút:

```text
                       (1) Cloud Team Configures
                 +----------------------------------+
                 |                 |                |
                 v                 v                v
[Developer] -(Clicks)-> +------------------+  +----------+
                        | Cloud Services   |  |  Virt.   |
[Operator ] -(Script)-> | Catalog (GUI/API)|->| Software |
   (2)                  +------------------+  +----+-----+
                                                   |
                   (3) Add, Move, Delete           |
                                 +-----------------+
                                 v
                        +-----------------+
                        |   Data Center   |
                        +-----------------+
```

**Các bước tạo 1 VM trong Private Cloud:**
1. **Bước (1):** **Cloud Team** cấu hình trước (**Configures**) toàn bộ hệ thống: xây dựng **Cloud Services Catalog**, kết nối với **Virtualization Software** và chuẩn bị tài nguyên phần cứng trong **Data Center**.
2. **Bước (2):** **Developer** (click qua **GUI**) hoặc **Operator** (chạy script qua **API**) tự gửi yêu cầu vào **Cloud Services Catalog** (tính năng **On-demand self-service**). Danh mục dịch vụ tự động gọi **GUI/API** của **Virtualization Software**.
3. **Bước (3):** **Virtualization Software** tự động thêm, di chuyển hoặc xóa tài nguyên (**Add, Move, Delete**) trong **Data Center** mà không cần sự can thiệp thủ công ở thời điểm yêu cầu.

---

### 3.3. Public Cloud Provider in the Internet — Nhà cung cấp Đám mây Công cộng

Với **Public Cloud** (như **AWS**, **Microsoft Azure**, **Google Cloud**), toàn bộ **Service Catalog**, **Virtualization** và **Data Center** thuộc quyền sở hữu và vận hành của **Public Cloud Provider**; doanh nghiệp (**Enterprise – Consumer**) thuê và truy cập qua **Internet**:

```text
+--------------------+            +-------------------------+
| Enterprise         |   (1)      | Public Cloud Provider   |
| (Consumer)         |----------->| [Service ] -> [Virt.  ] |
|                    |            | [Catalog ]    [Software]|
|  Dev, Ops          |            |                  | (2)  |
|    [R]---(Internet)---[R]       |                  v      |
|                    |            |  +-------------------+  |
|                    |            |  | Data Center       |  |
|                    |            |  | [VM]  [VM]  [VM]  |  |
+--------------------+            |  +--------(3)--------+  |
                                  +-------------------------+
```

**Luồng hoạt động:**
1. **Bước (1):** Đội ngũ **Dev, Ops** tại doanh nghiệp (**Enterprise**) gửi yêu cầu qua **Internet** tới **Service Catalog** của **Public Cloud Provider**.
2. **Bước (2):** **Service Catalog** chuyển lệnh sang hệ thống **Virtualization** của nhà cung cấp.
3. **Bước (3):** Các máy ảo (**VM**) được tự động khởi tạo và chạy trong **Data Center** của **Public Cloud Provider**.

---

## 4. Các Mô hình Dịch vụ Đám mây (Cloud Service Models: IaaS, SaaS, PaaS)

### 4.1. IaaS Concept — Hạ tầng như một Dịch vụ (Infrastructure as a Service)

Trong mô hình **IaaS**, nhà cung cấp cho thuê tài nguyên hạ tầng cơ bản (máy ảo, mạng ảo, lưu trữ). Khách hàng tự quản lý từ hệ điều hành trở lên.

```text
+---------------------------------------------------+
|       (2) Customer Installs Apps Later            |  (1)
+---------------------------------------------------+  User
|           Operating System (Optional)             |  Picks
+------------+------------+------------+------------+  (1)
|  Storage   |    CPU     |    RAM     |  Network   |  User
+------------+------------+------------+------------+  Picks
```

**Quy trình sử dụng IaaS:**
- **Bước (1) — User Picks:** Người dùng chọn cấu hình phần cứng ảo (**Storage**, **CPU**, **RAM**, **Network**) và chọn hình ảnh **Operating System** cài sẵn (tùy chọn — *Optional*).
- **Bước (2) — Customer Installs Apps Later:** Sau khi máy ảo được tạo xong, khách hàng tự đăng nhập để cài đặt và vận hành các ứng dụng (**Apps**) của mình.

#### Ví dụ thực tế trên AWS EC2 (AWS Screenshot — Set Up VM with Different CPU/RAM/OS)

Trên giao diện **AWS Management Console** (công cụ **EC2 Launch Wizard**), quy trình tạo VM gồm 7 bước:
`1. Choose AMI` → `2. Choose Instance Type` → `3. Configure Instance` → `4. Add Storage` → `5. Tag Instance` → `6. Configure Security Group` → `7. Review`.

Tại **Step 2: Choose an Instance Type** *(Chọn loại máy ảo)*, người dùng lọc theo `All instance types` / `Current generation` và lựa chọn cấu hình **CPU**, **RAM**, **Storage**, **Network** như bảng minh họa từ slide sau:

> **Currently selected:** `t2.micro` *(Variable ECUs, 1 vCPUs, 2.5 GHz, Intel Xeon Family, 1 GiB memory, EBS only)*

| Family | Type | vCPUs | Memory (GiB) | Instance Storage (GB) | EBS-Optimized Available | Network Performance |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| General purpose | `t2.nano` | 1 | 0.5 | EBS only | - | Low to Moderate |
| **General purpose** *(Đang chọn)* | **`t2.micro`** *(Free tier eligible)* | **1** | **1** | **EBS only** | **-** | **Low to Moderate** |
| General purpose | `t2.small` | 1 | 2 | EBS only | - | Low to Moderate |
| General purpose | `t2.medium` | 2 | 4 | EBS only | - | Low to Moderate |
| General purpose | `t2.large` | 2 | 8 | EBS only | - | Low to Moderate |

*(Chú thích: Ở bước 1 `Choose AMI` người dùng đã chọn sẵn OS; sang bước 2 chọn **Instance Type** để quyết định **vCPUs**, **Memory**, **Network Performance** — đây chính là minh họa trực quan cho mô hình **IaaS**).*

---

### 4.2. SaaS Concept — Phần mềm như một Dịch vụ (Software as a Service)

Trong mô hình **SaaS**, nhà cung cấp quản lý toàn bộ từ phần cứng, hệ điều hành đến bản thân ứng dụng. Người dùng chỉ cần mở trình duyệt hoặc ứng dụng khách để sử dụng phần mềm (ví dụ: Microsoft 365, Google Workspace, Salesforce, Cisco Webex).

```text
+---------------------------------------------------+  (1) User
|                    Application                    |  Picks
+---------------------------------------------------+
|           Operating System (Optional)             |  (2) OS,
+------------+------------+------------+------------+  Hardware
|  Storage   |    CPU     |    RAM     |  Network   |  Hidden
+------------+------------+------------+------------+
```

**Đặc điểm của SaaS:**
- **Bước (1) — User Picks:** Người dùng chỉ lựa chọn và sử dụng trực tiếp **Application**.
- **Bước (2) — OS, Hardware Hidden:** Toàn bộ **Operating System** và phần cứng (**Storage**, **CPU**, **RAM**, **Network**) hoàn toàn bị ẩn đi; khách hàng không cần cài đặt, vá lỗi hay quản trị hệ thống nền tảng.

---

### 4.3. PaaS Concept — Nền tảng như một Dịch vụ (Platform as a Service)

Trong mô hình **PaaS**, nhà cung cấp cung cấp sẵn hạ tầng, hệ điều hành và **môi trường phát triển cùng các công cụ lập trình** (**Development Environment and Tools (Platform)**) để lập trình viên tập trung viết mã và triển khai ứng dụng nhanh chóng.

```text
+---------------------------------------------------+  Primary
|  Development Environment and Tools (Platform)     |  Factor
+---------------------------------------------------+
|                 Operating System                  |
+------------+------------+------------+------------+
|  Storage   |    CPU     |    RAM     |  Network   |
+------------+------------+------------+------------+
```

**Đặc điểm của PaaS:**
- **Primary Factor (Yếu tố chính):** Người dùng chọn nền tảng phát triển (**Platform**: runtime, framework, database service, CI/CD tools...).
- Nhà cung cấp quản lý toàn bộ **Operating System** và phần cứng bên dưới (**Storage**, **CPU**, **RAM**, **Network**); người dùng chỉ quản lý mã nguồn và dữ liệu ứng dụng của họ.

---

### Bảng tóm tắt so sánh IaaS – PaaS – SaaS

| Mô hình | Khách hàng chọn & quản lý | Nhà cung cấp quản lý & ẩn đi | Đối tượng sử dụng chính |
| :--- | :--- | :--- | :--- |
| **IaaS** | Phần cứng ảo (CPU, RAM, Storage, Network), OS, Ứng dụng | Phần cứng vật lý & Hypervisor | Kỹ sư hệ thống, Quản trị mạng (IT Ops) |
| **PaaS** | Mã nguồn ứng dụng, Dữ liệu trên **Platform** phát triển | Phần cứng, Hypervisor, OS, Runtime/Tools | Lập trình viên (**Developers**) |
| **SaaS** | Cấu hình tài khoản & dữ liệu bên trong **Application** | Toàn bộ (Phần cứng, OS, Platform, Ứng dụng) | Người dùng cuối (**End Users**) |

---

## 5. Kết nối WAN tới Đám mây Công cộng (WAN Connectivity to Public Cloud)

### 5.1. Accessing a Public Cloud Service Using the Internet — Truy cập Public Cloud qua Internet

Khi kết nối doanh nghiệp tới **Public Cloud Provider** chỉ qua **Internet** công cộng, các luồng lưu lượng diễn ra như sơ đồ sau:

```text
+-------------------+              +------------------------+
| Enterprise        |     (1)      | Public Cloud Provider  |
|   Dev, Ops -------+------------->| [Web Portal]->[Virt.]  |
|                   |              |                 | (2)  |
|   [R]---(Internet)-----[R]       |                 v      |
|                   |              | +--------------------+ |
|   Users  <--------+--(3)-------->| | Data Center        | |
|   [VM]   <--------+--(4)-------->| | [VM]  [VM]  [VM]   | |
+-------------------+              | +--------------------+ |
                                   +------------------------+
```

**Giải thích 4 luồng kết nối:**
1. **Luồng (1):** **Dev, Ops** tại doanh nghiệp truy cập **Web Portal** của nhà cung cấp qua Internet để yêu cầu cấp phát/quản trị dịch vụ.
2. **Luồng (2):** **Web Portal** gọi hệ thống **Virtualization** để khởi tạo hoặc điều chỉnh các **VM** trong **Data Center**.
3. **Luồng (3):** Người dùng cuối (**Users**) tại doanh nghiệp truy cập qua Internet để sử dụng các dịch vụ/ứng dụng chạy trên **VM** ở Public Cloud.
4. **Luồng (4):** Các máy ảo (**VM**) đặt tại chỗ (**On-premises**) trong doanh nghiệp giao tiếp dữ liệu với các **VM** nằm trên Public Cloud (mô hình **Hybrid Cloud**).

---

### 5.2. Using Private WAN to a Public Cloud — Sử dụng Private WAN tới Public Cloud

Kết nối qua **Internet** thuần túy không đảm bảo tính riêng tư và chất lượng băng thông. Vì vậy doanh nghiệp có thể sử dụng **VPN Tunnel** qua Internet hoặc dùng **Private WAN** (như **MPLS VPN**, **Ethernet WAN**) để đảm bảo 4 yếu tố then chốt: **Security** *(Bảo mật)*, **QoS** *(Chất lượng dịch vụ)*, **Capacity** *(Dung lượng băng thông cam kết)* và **Reporting** *(Báo cáo/Giám sát)*.

```text
+----------------+                    +---------------------+
| Enterprise     |                    | Public Cloud        |
|                |  +--------------+  | Provider            |
|           [R]--+--| Private WAN  |--+-[R]                 |
|                |  +--------------+  |                     |
|                |                    |                     |
|           [R]--+-[==VPN Tunnel==]-+--[R]                  |
|                |     (Internet)     |                     |
+----------------+                    +---------------------+
```

---

### 5.3. Permanent Private WAN Connection to an Intercloud Exchange — Kết nối WAN Riêng tới Intercloud Exchange

Thay vì kéo riêng từng đường **Private WAN** đắt đỏ tới từng nhà cung cấp đám mây khác nhau, doanh nghiệp có thể kéo **một đường Private WAN cố định** tới một trạm trung chuyển gọi là **Intercloud Exchange** (trung tâm kết nối đa đám mây — *Carrier-neutral colocation / Cloud Exchange*). Từ đây, **Intercloud Exchange** nối sẵn **Private WAN** tới nhiều **Public Cloud** khác nhau:

```text
+----------+   Private   +---------------------+
|Enterprise|     WAN     | Intercloud Exchange |  Private WAN
|   [R]----+------------>|  [R]--[SW]--[R]-----+--->[Cloud 1:R1]
+----------+             |         |           |
                         |         +---[R]-----+--->[Cloud 2:R1]
                         +---------------------+  Private WAN
```

**Lợi ích của Intercloud Exchange:**
- Cho phép doanh nghiệp kết nối riêng tư, hỗ trợ **QoS** tới đồng thời nhiều nhà cung cấp (**Public Cloud 1**, **Public Cloud 2**...).
- Dễ dàng chuyển đổi hoặc mở rộng sang nhà cung cấp Cloud mới thông qua cấu hình tại **Intercloud Exchange** mà không cần lắp đặt lại đường truyền vật lý mới từ trụ sở doanh nghiệp.

---

### 5.4. Comparison of Public Cloud WAN Options — So sánh các Tùy chọn WAN tới Public Cloud

Bảng so sánh đầy đủ 5 phương án kết nối WAN tới **Public Cloud** (theo Slide 19):

| Tiêu chí so sánh *(Criteria)* | Internet | Internet VPN | MPLS VPN | Ethernet WAN | Intercloud Exchange |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Makes data private** *(Bảo mật riêng tư dữ liệu)* | No | **Yes** | **Yes** | **Yes** | **Yes** |
| **Supports QoS** *(Hỗ trợ đảm bảo QoS)* | No | No | **Yes** | **Yes** | **Yes** |
| **Requires capacity planning** *(Cần hoạch định dung lượng)* | **Yes** | **Yes** | **Yes** | **Yes** | **Yes** |
| **Eases migration to a new provider** *(Dễ chuyển nhà cung cấp mới)* | **Yes** | **Yes** | No | No | **Yes** |
| **Speeds initial installation** *(Triển khai ban đầu nhanh)* | **Yes** | **Yes** | No | No | No |

**Điểm cần nhớ cho kỳ thi CCNA:**
- **Internet:** Rẻ và triển khai nhanh, dễ đổi nhà cung cấp nhưng **không bảo mật riêng tư** (nếu không tự mã hóa ở tầng ứng dụng/VPN) và **không hỗ trợ QoS**.
- **Internet VPN:** Mã hóa lưu lượng (**Makes data private = Yes**), triển khai nhanh và dễ chuyển đổi nhà cung cấp, nhưng chạy trên Internet công cộng nên **không hỗ trợ QoS**.
- **MPLS VPN & Ethernet WAN:** Bảo mật riêng tư và **hỗ trợ QoS**, nhưng thời gian kéo đường truyền lâu (**Speeds initial installation = No**) và khó đổi sang Cloud provider khác (**Eases migration = No**).
- **Intercloud Exchange:** Vừa riêng tư, vừa hỗ trợ **QoS**, vừa **dễ chuyển đổi/mở rộng sang nhà cung cấp mới**, nhưng vẫn mất thời gian lắp đặt ban đầu như kết nối Private WAN.
- Cả 5 phương án đều **yêu cầu hoạch định dung lượng (Requires capacity planning = Yes)** để tránh nghẽn cổ chai.

---

## 6. Luồng Lưu lượng Chi nhánh khi Chuyển Dịch vụ lên Cloud (Branch Traffic Flow Evolution)

Phần cuối chương minh họa sự thay đổi luồng lưu lượng (**Traffic Flow**) của chi nhánh (**Branch Office**) khi doanh nghiệp chuyển một dịch vụ (ví dụ **Email Servers**) từ trung tâm dữ liệu nội bộ lên **Public Cloud**.

### 6.1. Trường hợp 1: Doanh nghiệp Tự vận hành Email tại Central Site (Slide 20)

Khi **Email Servers** đặt tại trụ sở chính (**Central Site**), lưu lượng Email từ **Branch Office** đi thẳng qua **Private WAN** về **Central Site** là hoàn toàn tối ưu:

```text
+---------------------------+                +--------------+
| Central Site              |                | Public Cloud |
|  [Email Servers]          |                |              |
|        ^          [R]-----+---(Internet)---+---[R]        |
|        |                  |                +--------------+
|   [R]  | Email Traffic    |
+----+---+------------------+
     |   |
 (Private WAN)
     |   |
+----+---v------------------+
|   [R]                     |
|  Branch Office            |
+---------------------------+
```

---

### 6.2. Trường hợp 2: Email chuyển lên Public Cloud, Branch vẫn đi qua Central Site (Slide 21)

Khi doanh nghiệp di dời **Email Servers** sang **Public Cloud**, nếu **Branch Office** không có đường Internet trực tiếp mà toàn bộ lưu lượng vẫn phải đi qua **Private WAN** về **Central Site** rồi mới ra **Internet** tới **Public Cloud** (*Traffic Hairpinning / Backhauling*), đường truyền **Private WAN** sẽ bị tốn băng thông và tăng độ trễ không cần thiết:

```text
+---------------------------+                +--------------+
| Central Site              |                | Public Cloud |
|                           |  Email Traffic |              |
|        ^<-----------------+----------------+-[Email Srv]  |
|        |          [R]-----+---(Internet)---+---[R]        |
|   [R]  | Email Traffic    |                +--------------+
+----+---+------------------+
     |   |
 (Private WAN)
     |   |
+----+---v------------------+
|   [R]                     |
|  Branch Office            |
+---------------------------+
```

---

### 6.3. Trường hợp 3: Kết nối Chi nhánh Trực tiếp ra Internet cho Lưu lượng Cloud (Slide 22)

**Giải pháp tối ưu (Connecting Branches Directly to the Internet for Public Cloud Traffic):**
Trang bị cho **Branch Office** đường kết nối **Internet trực tiếp** (*Direct Internet Access – DIA*). Lúc này:
- Lưu lượng nội bộ công ty vẫn đi qua **Private WAN** về **Central Site**.
- Lưu lượng truy cập **Public Cloud** (như **Email Traffic**) từ **Branch Office** đi thẳng qua **Internet** tới **Email Servers** trên **Public Cloud**, giảm tải hoàn toàn cho **Private WAN** và giảm độ trễ.

```text
+---------------------------+                +--------------+
| Central Site              |                | Public Cloud |
|                   [R]-----+---(Internet)---+---[R]        |
|   [R]                     |      /         |  [Email Srv] |
+----+----------------------+     /          |     ^        |
     |                           /           +-----+--------+
 (Private WAN)                  / Email Traffic    |
     |                         /                   |
+----+----------------------+ /--------------------+
|   [R]                     |/
|  Branch Office -----------+-----> (Internet)
+---------------------------+
```

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ (English) | Giải thích (Tiếng Việt) |
| :--- | :--- |
| **Blade Server (Cisco UCS B-Series)** | Máy chủ dạng phiến cắm chung vào một khung vỏ (**Chassis**), dùng chung nguồn, quạt và kết nối mạng trong Data Center. |
| **Hypervisor** | Lớp phần mềm ảo hóa nằm giữa phần cứng vật lý và các máy ảo, chịu trách nhiệm quản lý và chia sẻ CPU, RAM, Storage, Network. |
| **Virtual Machine (VM)** | Máy ảo — môi trường máy tính độc lập chạy hệ điều hành (**OS**) và ứng dụng riêng trên một máy chủ vật lý thông qua Hypervisor. |
| **Virtual NIC (vNIC)** | Card mạng ảo gắn cho từng VM để kết nối vào Virtual Switch. |
| **Virtual Switch (vSwitch)** | Bộ chuyển mạch ảo chạy bên trong Hypervisor, kết nối các vNIC của VM với nhau và nối ra ngoài qua các Physical NIC (dạng Trunk). |
| **Top-of-Rack (ToR)** | Kiến trúc đặt switch mạng ngay trên đỉnh mỗi tủ rack để kết nối các máy chủ trong tủ đó. |
| **End-of-Row (EoR)** | Kiến trúc đặt các switch tổng hợp ở tủ cuối dãy tủ rack, gom các đường uplink từ các switch ToR. |
| **On-demand self-service** | Tiêu chí tự phục vụ theo nhu cầu — người dùng tự cấp phát tài nguyên qua Catalog/Portal/API mà không cần IT làm thủ công. |
| **Broad network access** | Truy cập mạng diện rộng qua các giao thức chuẩn từ nhiều loại thiết bị. |
| **Resource pooling** | Tập hợp tài nguyên vật lý thành bể chung để cấp phát linh hoạt cho nhiều người dùng. |
| **Rapid elasticity** | Khả năng co giãn tài nguyên tăng/giảm nhanh chóng theo nhu cầu thực tế. |
| **Measured service** | Đo lường mức tiêu thụ tài nguyên tự động để tính phí hoặc kiểm soát sử dụng. |
| **Private Cloud** | Đám mây riêng do doanh nghiệp tự xây dựng và vận hành trong Data Center nội bộ. |
| **Public Cloud** | Đám mây công cộng do nhà cung cấp (AWS, Azure, GCP...) sở hữu, vận hành và cung cấp dịch vụ qua Internet hoặc WAN. |
| **IaaS (Infrastructure as a Service)** | Hạ tầng như một dịch vụ — người dùng chọn CPU, RAM, Storage, Network, OS và tự cài đặt ứng dụng. |
| **PaaS (Platform as a Service)** | Nền tảng như một dịch vụ — nhà cung cấp cấp sẵn môi trường phát triển, công cụ và OS; người dùng tập trung phát triển ứng dụng. |
| **SaaS (Software as a Service)** | Phần mềm như một dịch vụ — người dùng sử dụng trực tiếp ứng dụng hoàn chỉnh; OS và phần cứng bị ẩn hoàn toàn. |
| **Intercloud Exchange** | Điểm trung chuyển kết nối WAN riêng cố định của doanh nghiệp tới nhiều nhà cung cấp Public Cloud khác nhau, hỗ trợ QoS và dễ chuyển đổi nhà cung cấp. |
| **Direct Internet Access (DIA)** | Kết nối trực tiếp chi nhánh (**Branch Office**) ra Internet để truy cập dịch vụ Public Cloud mà không đi vòng qua trụ sở chính (**Central Site**). |

---

[← Quay lại Mục lục](../README.md)
