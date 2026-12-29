# Chapter 13: LAN Architecture *(Kiến trúc mạng LAN)*

> **Tài liệu nguồn:** CCNA 200-301, Volume 2 — Chapter 13  
> **Phạm vi:** Thiết kế topo mạng Campus LAN (2-Tier, 3-Tier), mạng văn phòng nhỏ/gia đình (SOHO), giao diện vật lý và công nghệ cấp nguồn qua Ethernet (**Power over Ethernet – PoE**).

---

## 1. Objectives *(Mục tiêu chương)*

- **Describe characteristics of network topology architectures** *(Mô tả đặc điểm của các kiến trúc topo mạng)*:
  - **2-Tier** *(Kiến trúc 2 tầng)*
  - **3-Tier** *(Kiến trúc 3 tầng)*
  - **Small Office/Home Office (SOHO)** *(Mạng văn phòng nhỏ / gia đình)*
- **Compare physical interface and cabling types** *(So sánh giao diện vật lý và các loại cáp)*:
  - **Concepts of PoE** *(Các khái niệm về Power over Ethernet)*

---

## 2. Campus LAN Architecture & Design Terminology *(Kiến trúc Campus LAN và Thuật ngữ thiết kế)*

### 2.1. Campus LAN Overview *(Tổng quan mạng Campus LAN)*

Một mạng **Campus LAN** điển hình của doanh nghiệp được tổ chức theo các tầng phân cấp (**hierarchical layers**) nhằm đảm bảo khả năng mở rộng, dự phòng và dễ quản trị.

```text
                    [To WAN]      [To WAN]
                       |             |
                     ( R1 )        ( R2 )
                       | GigE        | GigE
  Distribution     +--------+ 2x10GbE +--------+
  Layer (2 SW)     |   D1   |=========|   D1*  |
                   +--------+         +--------+
                     | |  \  \       /  /  | |   <- Uplinks
  Access Layer       | |   \  \     /  /   | |
  (40 SW, 1000 PCs) +--+ +--+  +----+  +--+ +--+
                    |A1| |A2|..|A39 |  |A40|
                    +--+ +--+  +----+  +---+
                    |||| ||||   ||||    ||||   10/100/1000
                    PCs  PCs    PCs     PCs
```
*(Ghi chú: Trong hình slide gốc, cả hai Distribution Switch đều được đánh nhãn `D1`; thực tế là cặp switch dự phòng như `D1` và `D2`.)*

**Giải thích luồng kết nối từ dưới lên:**
1. **End-user devices *(Thiết bị đầu cuối)*:** Khoảng 1000 máy tính (**PCs**) kết nối vào các **Access Switch** qua đường truyền **10/100/1000 Mbps** (Fast/Gigabit Ethernet).
2. **Access Layer *(Tầng truy cập)*:** Gồm 40 **Access Switch** (`A1` đến `A40`). Mỗi switch cung cấp cổng kết nối trực tiếp cho người dùng cuối và có các đường **Uplink** dự phòng nối lên cả hai **Distribution Switch**.
3. **Distribution Layer *(Tầng phân phối)*:** Gồm 2 **Distribution Switch** kết nối với nhau bằng đường truyền tốc độ cao **2 x 10 GbE** và kết nối lên router biên (**R1**, **R2**) qua cổng **GigE** để đi ra mạng **WAN**.

### 2.2. Campus Switches Summary *(Tóm tắt vai trò các tầng Switch)*

| Layer *(Tầng)* | English Definition *(Định nghĩa gốc)* | Vai trò & Đặc điểm chính |
| :--- | :--- | :--- |
| **Access** | Provides a connection point for end-user devices | Cung cấp điểm kết nối trực tiếp cho thiết bị đầu cuối (PC, IP Phone, AP, máy in...). |
| **Distribution** | Provides an aggregation point for access switches | Tập trung (gộp) lưu lượng từ các **Access Switch**, thực thi chính sách bảo mật/định tuyến (**ACL**, **VLAN routing**). |
| **Core** | Aggregates distribution switches in very large campus LANs | Tập trung các **Distribution Switch** trong mạng **Campus LAN** quy mô rất lớn, chuyên chuyển mạch tốc độ cao và độ trễ thấp. |

---

## 3. LAN Topology Concepts *(Các khái niệm Topo mạng LAN)*

### 3.1. Star Topology *(Topo hình sao)*

Trong thiết kế mạng Ethernet hiện đại, kết nối giữa **Access Switch** và thiết bị đầu cuối tuân theo mô hình **Star Topology *(Topo hình sao)***.

```text
   [PC]       [PC]                 Node       Node
      \       /                       \       /
  [PC]--[Switch]--[PC]       Node-----(Center)-----Node
      /       \                       /       \
   [PC]       [PC]                 Node       Node
```

- **Cơ chế:** Mỗi thiết bị đầu cuối (**PC**) nối trực tiếp bằng một liên kết điểm-điểm (**point-to-point**) về một thiết bị trung tâm (**Access Switch**).
- **Ưu điểm:** Dễ lắp đặt, dễ cô lập sự cố (đứt một dây chỉ ảnh hưởng 1 thiết bị).

### 3.2. Full Mesh at Distribution Layer *(Topo lưới đầy đủ ở tầng Distribution)*

Khi mở rộng số lượng **Distribution Switch** (ví dụ: 6 switch `D1` đến `D6`) mà không có tầng **Core**, để đảm bảo dự phòng hoàn toàn giữa mọi cặp switch, ta cần kết nối **Full Mesh *(Lưới đầy đủ)***.

```text
            [D1]-----------[D2]
           / | \           / | \
          /  |  \____ ____/  |  \
        [D6]----+----X----+----[D3]
          \  |  /   / \   \  |  /
           \ | /   /   \   \ | /
            [D5]-----------[D4]
      (6 Switches, Full Mesh = 15 Links)
```

- **Công thức tính số liên kết Full Mesh:**
  `Số liên kết = N × (N - 1) / 2`
- Với `N = 6` switch (`D1`–`D6`): `6 × 5 / 2 = 15` liên kết (**15 Links**).
- **Nhược điểm:** Khi số lượng switch/tòa nhà tăng lên, số lượng cổng và cáp quang cần dùng tăng theo cấp số nhân, gây tốn kém và khó quản lý.

### 3.3. Partial Mesh & LAN Design Terminology *(Lưới bán phần & Thuật ngữ)*

```text
  1) Access Switch   2) Star Topology   3) Uplinks: Partial Mesh
     +-----+              \  |  /          [D1]--------[D2]
     | SW1 |           -- [ SW1 ] --        | \        / |
     +-----+              /  |  \           |  \      /  |
     | | | |                                |   \    /   |
                                           [A1]  \  /  [A2]
                                           ||||   \/   ||||
                                                  ^
                                          (No A1-A2 direct link)
```

1. **Access Switch:** Switch nằm ở rìa mạng, nối trực tiếp xuống người dùng.
2. **Access Switch: Star:** Biểu diễn topo hình sao quanh một Access Switch trung tâm.
3. **Uplinks: Partial Mesh *(Liên kết lên dạng lưới bán phần)*:**
   - Mỗi Access Switch (`A1`, `A2`) đều có đường **Uplink** nối lên **cả hai** Distribution Switch (`D1` và `D2`), và `D1` nối với `D2`.
   - Tuy nhiên, `A1` và `A2` **không nối trực tiếp với nhau**, nên mô hình kết nối giữa nhóm thiết bị này gọi là **Partial Mesh** *(Lưới bán phần)* thay vì Full Mesh.

---

## 4. Two-Tier vs. Three-Tier Campus Design *(Thiết kế 2 tầng và 3 tầng)*

### 4.1. Two-Tier Building Design, No Core *(Thiết kế 2 tầng — Không có tầng Core)*

Còn gọi là **Collapsed Core *(Core gộp)***, thường dùng cho mạng quy mô nhỏ hoặc vừa (ví dụ: 3 tòa nhà — **Building 1, Building 2, Building 3**).

```text
  +--- Building 1 ---+            +--- Building 2 ---+
  | [A11..A14]       |            |       [A21..A24] |
  |     |  \  /  |   |            |   |  \  /  |     |
  |   [D11]--[D12]   |============|   [D21]--[D22]   |
  +--------|---+-----+  Red Links +-----+---|--------+
           |    \______  Full Mesh  ___/    |
            \          \   (15)   /        /
             \          \        /        /
              +--- Building 3 ---+-------+
              |   [D31]--[D32]   |
              |     |  \  /  |   |
              |    [A31..A34]    |
              +------------------+
```

- **Bên trong mỗi tòa nhà:**
  - Building 1: `A11–A14` nối partial mesh lên `D11`, `D12`.
  - Building 2: `A21–A24` nối partial mesh lên `D21`, `D22`.
  - Building 3: `A31–A34` nối partial mesh lên `D31`, `D32`.
- **Giữa các tòa nhà:** Cả 6 Distribution Switch (`D11, D12, D21, D22, D31, D32`) phải nối **Full Mesh** trực tiếp với nhau (tổng cộng 15 liên kết giữa các cặp Distribution Switch).
- **Hạn chế:** Nếu mở rộng lên 5, 10 hoặc 20 tòa nhà, số lượng cáp quang chạy giữa các tòa nhà sẽ bùng nổ không thể kiểm soát.

### 4.2. Three-Tier Building Design *(Thiết kế 3 tầng — Có tầng Core)*

Khi mạng Campus có nhiều tòa nhà hoặc quy mô rất lớn, ta bổ sung thêm tầng **Core** (`Core1`, `Core2`) ở trung tâm để gom lưu lượng từ tầng Distribution của tất cả các tòa nhà.

```text
  +-- Building 1 --+                    +-- Building 2 --+
  | [A11..A14]     |                    |     [A21..A24] |
  |   | \  / |     |  [Core1]  [Core2]  |     | \  / |   |
  | [D11]--[D12]===+===|===+====+===|===+===[D21]--[D22] |
  +----------------+   |   |    |   |   +----------------+
                       |   |    |   |
                   +-- Building 3 --+
                   | [D31]--[D32]   |
                   |   | \  / |     |
                   |  [A31..A34]    |
                   +----------------+
```

- **Cơ chế hoạt động:**
  - Mỗi Distribution Switch (`D11, D12, D21, D22, D31, D32`) **không nối trực tiếp sang tòa nhà khác**, mà chỉ cần nối về `Core1` và `Core2`.
  - Lưu lượng từ Building 1 sang Building 2 sẽ đi qua `Distribution -> Core -> Distribution`.
- **So sánh nhanh 2-Tier và 3-Tier:**

| Tiêu chí | 2-Tier *(Collapsed Core)* | 3-Tier *(Core Design)* |
| :--- | :--- | :--- |
| **Thành phần** | Access + Distribution *(gộp Core)* | Access + Distribution + Core |
| **Quy mô phù hợp** | Nhỏ đến vừa (ít tòa nhà/tầng) | Rất lớn (nhiều tòa nhà, nhiều switch) |
| **Số đường cáp liên tòa nhà** | Nhiều (Full Mesh giữa các Distribution) | Ít hơn nhiều (mỗi Distribution chỉ nối về Core) |
| **Chi phí thiết bị** | Tiết kiệm hơn (bỏ lớp Core riêng) | Cao hơn (thêm switch Core tốc độ cao) |

---

## 5. Small Office / Home Office (SOHO) Architecture *(Kiến trúc mạng SOHO)*

### 5.1. Typical Home Wired & Wireless LAN *(Mạng LAN gia đình điển hình)*

Ở góc nhìn bên ngoài, một mạng **SOHO** *(Small Office / Home Office)* chỉ gồm một thiết bị trung tâm (`R1`) kết nối các máy tính có dây (**UTP**) và không dây (**Wireless**) rồi đi ra **ISP/Internet** qua đường truyền cáp đồng trục (**CATV Cable**) hoặc cáp quang.

### 5.2. Internal Functions of a Consumer Wireless Router *(Chức năng bên trong Router không dây gia dụng)*

Thực chất, thiết bị "Router Wi-Fi" tại nhà tích hợp nhiều chức năng mạng riêng biệt vào chung một vỏ máy vật lý:

```text
  SOHO (Mạng văn phòng nhỏ / gia đình)
  +----------------------------------------------------+
  |  [PC] )))                                          |
  |  [PC] )))  [AP]                                    |
  |             |                                      |
  |  [PC] ----[SW]----(R1)----[Cable Modem]            |
  |  [PC] ---/  UTP    UTP         |                   |
  +--------------------------------|-------------------+
                              CATV Cable
                                   |
                           ( ISP / Internet )
```

**Bốn thành phần logic bên trong thiết bị SOHO:**
1. **Wireless Access Point (AP):** Cung cấp kết nối Wi-Fi (sóng vô tuyến) cho các thiết bị không dây, nối nội bộ vào Switch.
2. **Ethernet Switch:** Cung cấp các cổng LAN **UTP** cho máy tính có dây và nối chung với **AP** thành một mạng LAN duy nhất.
3. **Router (`R1`):** Thực hiện định tuyến lớp 3 (và thường kèm **NAT**, **DHCP Server**) giữa mạng LAN nội bộ và kết nối đi Internet.
4. **Cable Modem (Modem cáp):** Chuyển đổi tín hiệu Ethernet (**UTP**) sang tín hiệu trên đường truyền nhà mạng (**CATV Cable**) để kết nối **ISP/Internet** *(có thể tích hợp sẵn hoặc là hộp modem riêng)*.

---

## 6. Power over Ethernet (PoE) *(Cấp nguồn qua Ethernet)*

### 6.1. PoE Terminology *(Thuật ngữ PoE)*

**Power over Ethernet (PoE)** cho phép truyền **cả dữ liệu (Data)** và **nguồn điện một chiều (DC Power)** trên cùng một sợi cáp xoắn đôi Ethernet tiêu chuẩn, giúp thiết bị ở xa ổ cắm điện dễ dàng triển khai.

```text
  Powered Devices (PDs)      Power Sourcing Equipment (PSE)
  +---------------+          +--------------+    AC Power
  | IP Phone      |===DC====>| PoE Switch   |====[Outlet]
  +---------------+ Ethernet | (Power       |    AC Cable
  | Wireless AP   |===DC====>|  Supply)     |
  +---------------+  Cables  +--------------+
```

- **PSE *(Power Sourcing Equipment – Thiết bị cấp nguồn)*:** Thiết bị đưa điện áp DC lên cáp Ethernet (thường là **PoE Switch** hoặc **PoE Injector**). Bản thân PSE lấy nguồn điện xoay chiều từ ổ cắm (**AC Power Outlet**) thông qua bộ nguồn (**Power Supply**).
- **PD *(Powered Device – Thiết bị nhận nguồn)*:** Thiết bị đầu cuối sử dụng nguồn DC nhận từ cáp Ethernet để hoạt động (ví dụ: **IP Phone**, **Wireless Access Point**, **IP Camera**).

### 6.2. Power over Ethernet Standards *(Các chuẩn PoE)*

Bảng thông số các chuẩn PoE theo tài liệu CCNA:

| Name *(Tên chuẩn)* | Standard *(Tiêu chuẩn)* | Watts at PSE *(Công suất tại PSE)* | Powered Wire Pairs *(Số cặp dây cấp nguồn)* | Ghi chú |
| :--- | :--- | :---: | :---: | :--- |
| **Cisco Inline Power** | Cisco *(Độc quyền)* | 7 W | 2 pairs | Chuẩn cũ của Cisco trước khi có IEEE 802.3af |
| **PoE** | IEEE 802.3af | 15 W *(15.4 W)* | 2 pairs | Phổ biến cho IP Phone, AP cơ bản |
| **PoE+** | 902.3at *(chuẩn thực tế: IEEE 802.3at)* | 30 W | 2 pairs | Dùng cho AP chuẩn mới, Camera PTZ |
| **UPoE** | IEEE 802.3bt *(Type 3)* | 60 W | 4 pairs | Cấp nguồn trên cả 4 cặp dây (8 lõi cáp UTP) |
| **UPoE+** | IEEE 802.3bt *(Type 4)* | 100 W *(90–100 W)* | 4 pairs | Dùng cho thiết bị công suất lớn (màn hình, laptop, AP cao cấp) |

*(Lưu ý: Trên slide gốc ghi chuẩn PoE+ là `902.3at` — đây là lỗi đánh máy từ chuẩn chính thức **IEEE 802.3at** khi ôn thi CCNA 200-301.)*

### 6.3. Key Points When Planning a LAN Design with PoE *(Các điểm lưu ý khi thiết kế LAN có PoE)*

Khi lập kế hoạch triển khai hạ tầng mạng có **PoE**, kỹ sư mạng cần kiểm tra 5 yếu tố sau:

1. **Powered Devices *(Thiết bị nhận nguồn – PD)*:** Xác định chính xác số lượng và chủng loại thiết bị cần cấp nguồn qua Ethernet (IP Phone, Access Point, Camera...).
2. **Power Requirements *(Yêu cầu công suất)*:** Kiểm tra mức công suất tiêu thụ (Watt) của từng **PD** và tính tổng công suất (**PoE Power Budget**) toàn hệ thống cần dùng.
3. **Switch Ports *(Cổng trên Switch)*:** Đảm bảo số lượng cổng hỗ trợ PoE trên **Access Switch** đủ cho các thiết bị và tương thích với chuẩn PoE cần thiết (`802.3af`, `802.3at`, `802.3bt`).
4. **Switch Power Supplies *(Bộ nguồn của Switch)*:** Bộ nguồn (**Power Supply**) gắn trên switch phải đủ công suất để vừa nuôi phần cứng chuyển mạch của switch, vừa cấp đủ tổng công suất PoE cho tất cả các cổng đang cắm PD.
5. **PoE Standards vs. Actual *(Công suất theo chuẩn so với thực tế)*:** Phân biệt mức công suất tối đa tại **PSE** theo chuẩn lý thuyết (15W, 30W, 60W, 100W) với công suất thực tế thiết bị **PD** nhận được (do có suy hao trên đường dây) và công suất thực tế PD tiêu thụ (có thể thương lượng chính xác qua **CDP** hoặc **LLDP**).

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ tiếng Anh | Giải thích tiếng Việt |
| :--- | :--- |
| **Access Layer** | Tầng truy cập — nơi các thiết bị đầu cuối (PC, IP Phone, AP) kết nối trực tiếp vào switch. |
| **Distribution Layer** | Tầng phân phối — tầng tập trung các Access Switch và thực thi chính sách định tuyến/lọc lưu lượng. |
| **Core Layer** | Tầng lõi — tầng xương sống tốc độ cao kết nối các tầng Distribution trong mạng Campus rất lớn. |
| **2-Tier Design (Collapsed Core)** | Thiết kế 2 tầng — gộp chức năng Distribution và Core thành một tầng duy nhất. |
| **3-Tier Design** | Thiết kế 3 tầng — tách riêng 3 tầng Access, Distribution và Core cho mạng quy mô lớn. |
| **Star Topology** | Topo hình sao — mọi thiết bị nối điểm-điểm về một thiết bị trung tâm. |
| **Full Mesh** | Lưới đầy đủ — mọi nút trong nhóm đều kết nối trực tiếp với tất cả các nút còn lại; số liên kết = `N(N-1)/2`. |
| **Partial Mesh** | Lưới bán phần — có kết nối dự phòng chéo nhưng không phải mọi nút đều nối trực tiếp với nhau. |
| **Uplink** | Đường kết nối từ switch tầng dưới (Access) lên switch tầng trên (Distribution). |
| **SOHO (Small Office / Home Office)** | Mạng văn phòng nhỏ hoặc gia đình, thường dùng một router tích hợp Switch, AP và Modem. |
| **PoE (Power over Ethernet)** | Công nghệ truyền đồng thời dữ liệu và nguồn điện DC qua cáp mạng Ethernet. |
| **PSE (Power Sourcing Equipment)** | Thiết bị cấp nguồn PoE (như PoE Switch). |
| **PD (Powered Device)** | Thiết bị nhận nguồn qua PoE (như IP Phone, Wireless AP, IP Camera). |
| **802.3af / 802.3at / 802.3bt** | Các chuẩn IEEE cho PoE (15W / 2 cặp dây), PoE+ (30W / 2 cặp dây), và UPoE / UPoE+ (60W & 100W / 4 cặp dây). |

---

[← Quay lại Mục lục](../README.md)
