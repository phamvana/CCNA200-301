# Chapter 14: WAN Architecture *(Kiến trúc mạng diện rộng WAN)*

> **Tài liệu ôn tập CCNA 200-301 (Volume 2)** — Trình bày song ngữ Anh – Việt, tối ưu hiển thị trên điện thoại và GitHub.

---

## 1. Mục tiêu bài học *(Objectives)*

Sau chương này, người học có thể:

- **Describe characteristics of network topology architectures (WAN):** Mô tả đặc điểm của các kiến trúc topology mạng diện rộng (**WAN**), bao gồm **Metro Ethernet**, **MPLS VPN**, và các công nghệ truy cập **Internet** cho doanh nghiệp lẫn gia đình/di động.
- **Describe remote access and site-to-site VPNs:** Mô tả nguyên lý hoạt động, quy trình đóng gói/mã hóa và sự khác biệt giữa **Remote Access VPN** (truy cập từ xa) và **Site-to-Site VPN** (kết nối liên chi nhánh).

---

## 2. Kiến trúc Metro Ethernet *(Metro Ethernet WAN Architecture)*

### 2.1 Khái niệm Metro Ethernet như một mạng Ethernet cỡ lớn *(Metro Ethernet Concept as a Large Ethernet Network)*

Dịch vụ **Metro Ethernet (MetroE)** do nhà cung cấp dịch vụ (**Service Provider – SP**) triển khai giúp các router của khách hàng (**Customer Router**) kết nối với nhau qua mạng WAN nhưng hoạt động về mặt logic giống như đang nối vào cùng một **Layer 2 Switch** khổng lồ.

```text
          Metro Ethernet WAN Service
  [R1]---+                          +---[R3]
(LAN 1)  |       .----------.       |  (LAN 3)
         +------>|   SW1    |<------+
         +------>| (Layer 2)|<------+
  [R2]---+       '----------'       +---[R4]
(LAN 2)                                (LAN 4)
  Customer Router              Customer Router
```

- **Đặc điểm cốt lõi:** Các **Customer Router** (`R1`, `R2`, `R3`, `R4`) chỉ thấy giao tiếp Ethernet quen thuộc ở Layer 1/Layer 2. Hạ tầng chuyển mạch bên trong đám mây nhà mạng được trừu tượng hóa như một switch Layer 2 (`SW1`).

---

### 2.2 Đường kết nối truy cập Ethernet & Chuẩn IEEE *(Ethernet Access Links & IEEE Standards)*

Để kết nối vào dịch vụ Metro Ethernet, mỗi site khách hàng sử dụng một đường truyền vật lý gọi là **Ethernet Access Link** nối từ router khách hàng tới thiết bị của nhà cung cấp đặt tại **Point of Presence (PoP)** thông qua giao diện **User-Network Interface (UNI)**.

```text
User                  Network (SP)
[R1]---UNI---[SW]     (SP Network - Details Hidden)
  ^     Access  \         [SW]---UNI---[R2]
  |     Link     \        [SW]---UNI---[R3]
  |               v        ^
  |        Located in SP PoP
  +---- Distances Set by Ethernet Standards ----+
```

- **UNI (User-Network Interface):** Ranh giới kết nối giữa thiết bị khách hàng (CPE) và thiết bị biên của nhà cung cấp dịch vụ (SP).
- **PoP (Point of Presence):** Điểm tập kết thiết bị của nhà cung cấp đặt gần khu vực khách hàng để tiếp nhận đường **Ethernet Access Link**.
- **Giới hạn khoảng cách:** Chiều dài đường **Ethernet Access Link** (từ router khách hàng đến SP PoP) bị giới hạn bởi các **chuẩn cáp quang IEEE Ethernet**.

#### Bảng các chuẩn IEEE Ethernet dùng cho Metro Ethernet Access

| Tên chuẩn *(Name)* | Tốc độ *(Speed)* | Khoảng cách tối đa *(Distance)* | Ghi chú *(Notes)* |
| :--- | :--- | :--- | :--- |
| `100Base-LX10` | 100 Mbps | 10 Km | Fast Ethernet cáp quang |
| `1000Base-LX` | 1 Gbps | 5 Km | Gigabit Ethernet cáp quang bước sóng dài |
| `1000Base-LX10` | 1 Gbps | 10 Km | Gigabit Ethernet cáp quang mở rộng 10 km |
| `1000Base-ZX` | 1 Gbps | 100 Km | Gigabit Ethernet tầm xa tới 100 km |
| `10GBase-LR` | 10 Gbps | 10 Km | 10G Ethernet tầm trung |
| `10GBase-ER` | 10 Gbps | 40 Km | 10G Ethernet tầm xa |

---

### 2.3 Ba loại dịch vụ MEF và Topology *(Three MEF Service Types and Their Topologies)*

Diễn đàn **MEF (Metro Ethernet Forum)** chuẩn hóa 3 loại dịch vụ Metro Ethernet tương ứng với 3 mô hình kết nối (**Topology**) phổ biến:

| Tên dịch vụ MEF *(MEF Service Name)* | Tên viết tắt *(MEF Short Name)* | Thuật ngữ Topology *(Topology Terms)* | Mô tả *(Description)* |
| :--- | :--- | :--- | :--- |
| **Ethernet Line Service** | `E-Line` | Point-to-point *(Điểm-điểm)* | Hai thiết bị đầu cuối khách hàng (**CPE**) trao đổi frame Ethernet trực tiếp với nhau, tương tự khái niệm kênh thuê riêng (**leased line**). |
| **Ethernet LAN Service** | `E-LAN` | Full Mesh *(Lưới đầy đủ)* | Hoạt động giống như một mạng **LAN**, nơi mọi thiết bị đều có thể gửi frame trực tiếp đến tất cả các thiết bị khác. |
| **Ethernet Tree Service** | `E-Tree` | Hub-and-spoke; partial mesh; point-to-multipoint *(Hình sao / Điểm-đa điểm)* | Một site trung tâm (**Root**) có thể giao tiếp với tập các site nhánh (**Leaves**), nhưng các site nhánh không thể giao tiếp trực tiếp với nhau. |

---

### 2.4 Topology Điểm-Điểm với E-Line *(Point-to-Point Topology with E-Line)*

#### Một đường E-Line đơn lẻ *(Single E-Line / EVC)*

Kết nối **E-Line** tạo ra một mạch ảo Ethernet — **Ethernet Virtual Circuit (EVC)** — nối thẳng giữa hai router `R1` và `R2` qua hạ tầng Metro Ethernet:

```text
          Metro Ethernet Cloud
--[R1]====[SP SW] - - EVC - - [SP SW]====[R2]--
 (LAN)   (Access)            (Access)   (LAN)
```

#### Sử dụng nhiều E-Line trên cùng một Access Link *(Multiple E-Lines, One for Each Remote Site)*

Một site trung tâm (`R1`) không cần kéo nhiều dây vật lý riêng lẻ. Chỉ cần **một đường Access Link tốc độ cao** (ví dụ `10 Gbps`), nhà mạng có thể tạo nhiều kênh logic **E-Line** (phân biệt bằng VLAN tag / EVC) tới từng chi nhánh (`R2`, `R3`, `R4`):

```text
                      (Metro Ethernet)
                        / - - - - - - - -> [R2]--
--[R1]=================( - - - - - - - - -> [R3]--
        10 Gbps         \ - - - - - - - -> [R4]--
      Access Link        Three Different E-Lines
```

- **Ưu điểm:** Tiết kiệm cổng vật lý và chi phí hạ tầng tại trụ sở chính (`R1`), dễ mở rộng thêm chi nhánh mới bằng cách cấu hình thêm E-Line trên cùng Access Link.

---

### 2.5 Topology Full Mesh với E-LAN và Hub-and-Spoke với E-Tree

#### Dịch vụ E-LAN — Chuyển tiếp mọi-tới-mọi *(Any-to-Any Forwarding)*

Với **E-LAN**, mọi router (`R1`, `R2`, `R3`, `R4`) đều nhìn thấy nhau trên cùng một miền quảng bá Layer 2 (**Broadcast Domain**) và có thể gửi frame trực tiếp cho nhau (**Full Mesh**):

```text
--[R1]--- - - - - - - - - - - - - - - ---[R2]--
          |  \                   /  |
          |     \             /     |
          |        \       /        |
          |           \ /           |
          |           / \           |
          |        /       \        |
          |     /             \     |
          |  /                   \  |
--[R4]--- - - - - - - - - - - - - - - ---[R3]--
          (E-LAN: Any-to-Any Full Mesh)
```

#### Dịch vụ E-Tree — Mô hình Hub-and-Spoke *(E-Tree Hub-and-Spoke Topology)*

Với **E-Tree**, router trung tâm đóng vai trò **E-Tree Root** (`R1`), còn các chi nhánh đóng vai trò **E-Tree Leaves** (`R2`, `R3`, `R4`). Các Leaf chỉ nói chuyện được với Root, bị cô lập không giao tiếp trực tiếp với Leaf khác:

```text
  E-Tree Root                   E-Tree Leaves
                 / - - - - - - - -> [R2]--
--[R1] - - - - -( - - - - - - - - -> [R3]--
                 \ - - - - - - - -> [R4]--
```

---

### 2.6 Định tuyến Layer 3 và quan hệ láng giềng qua Metro Ethernet

#### Quan hệ láng giềng giao thức định tuyến qua E-Line *(Routing Protocol Neighbor Relationships over E-Line)*

Khi `R1` nối với `R2` và `R3` qua hai đường **E-Line (Point-to-Point)** riêng biệt, mỗi E-Line đóng vai trò như một kết nối điểm-điểm riêng giữa hai router (thường dùng **Subinterface** trên cổng Ethernet của `R1`), cho phép thiết lập quan hệ **Routing Neighbor** (ví dụ OSPF, EIGRP) độc lập trên từng đường:

```text
              (Metro Ethernet)
                / - - - - - - - -> [R2]--
--[R1]=========(
                \ - - - - - - - -> [R3]--
           Two E-Lines (Point-to-Point)
```

#### Chuyển tiếp Layer 3 giữa các chi nhánh — Đi qua Site trung tâm *(Layer 3 Forwarding Through Central Site)*

Trong mô hình dùng hai **E-Line** nối về trung tâm `R1`, chi nhánh `R3` muốn gửi gói tin tới mạng LAN của `R2` (`10.1.2.0/24`) bắt buộc phải đi qua `R1`:

```text
10.1.1.0/24     Subnet 10.1.12.0/24        10.1.2.0/24
  [LAN]--[R1].1 ======================== .2[R2]--[LAN]
          | .1                           G0/1.13
          +--- Subnet 10.1.13.0/24 -------- .3[R3]--[LAN]
               <-- Next-Hop: 10.1.13.1 --|    G0/2
                                            10.1.3.0/24
```

**Bảng định tuyến của R3 (`R3 Routing Table`):**

| Code | Subnet | Interface | Next-hop | Giải thích *(Vietnamese Note)* |
| :--- | :--- | :--- | :--- | :--- |
| `O` | `10.1.1.0/24` | `G0/1.13` | `10.1.13.1` | Học qua OSPF, đi qua `R1` để tới LAN của `R1` |
| `O` | `10.1.2.0/24` | `G0/1.13` | `10.1.13.1` | Học qua OSPF, đi qua `R1` để tới LAN của `R2` |
| `O` | `10.1.12.0/24` | `G0/1.13` | `10.1.13.1` | Học qua OSPF, subnet E-Line giữa `R1`–`R2` |
| `C` | `10.1.3.0/24` | `G0/2` | `N/A` | Mạng kết nối trực tiếp (**Connected**) tại `R3` |
| `C` | `10.1.13.0/24` | `G0/1.13` | `N/A` | Subnet E-Line nối trực tiếp `R3`–`R1` |

#### Chuyển tiếp Layer 3 với dịch vụ E-LAN *(Layer 3 Forwarding with E-LAN Service)*

Khi sử dụng **E-LAN**, tất cả các router (`R1`, `R2`, `R3`, `R4`) đều dùng chung **một Subnet IP duy nhất** (ví dụ `10.1.99.0/24`). Nhờ vậy, `R3` có thể định tuyến gói tin **trực tiếp** tới `R2` qua **Next-hop** là IP của `R2` (`10.1.99.2`) mà không cần đi vòng qua `R1`:

```text
10.1.1.0/24         Subnet 10.1.99.0/24          10.1.2.0/24
  [LAN]--[R1].1 - - - - - - - - - - - - - - - .2[R2]--[LAN]
          |          MetroE E-LAN Service        ^  |
          |          (Full-Mesh L2 Cloud)        |  |
  [LAN]--[R4].4 - - - - - - - - - - - - - - - .3[R3]--[LAN]
10.1.4.0/24                               G0/1.99  10.1.3.0/24
```

**Bảng định tuyến của R3 — chỉ các tuyến OSPF (`R3 Routing Table - OSPF Routes Only`):**

| Subnet | Interface | Next-hop | Giải thích *(Vietnamese Note)* |
| :--- | :--- | :--- | :--- |
| `10.1.2.0/24` | `G0/1.99` | `10.1.99.2` | Gửi thẳng đến `R2` (`.2`), không qua trung tâm |
| `10.1.1.0/24` | `G0/1.99` | `10.1.99.1` | Gửi thẳng đến `R1` (`.1`) |
| `10.1.4.0/24` | `G0/1.99` | `10.1.99.4` | Gửi thẳng đến `R4` (`.4`) |

---

## 3. Kiến trúc MPLS Layer 3 VPN *(MPLS Layer 3 VPN Architecture)*

### 3.1 Định tuyến IP cơ bản cho gói tin IP *(Basic IP Routing of IP Packets)*

Trong mạng WAN dựa trên Layer 3 (**IP Routing**), gói tin IP được chuyển tiếp từng chặng (**hop-by-hop**) từ router này sang router khác dọc theo lõi mạng nhà cung cấp để đi từ site nguồn (`10.1.1.0/24`) đến site đích (`10.1.2.0/24`):

```text
10.1.1.0/24   (1) [IP]->   (2) [IP]->   (3) [IP]->  10.1.2.0/24
  [LAN]--[R1]---------[Core1]---------[Core2]---------[R2]--[LAN]
                         |  \       /  |
                         |   \     /   |
  [LAN]--[R4]---------[Core3]---------[Core4]---------[R3]--[LAN]
10.1.4.0/24                                         10.1.3.0/24
```

---

### 3.2 Thiết kế MPLS Layer 3 với PE và CE Router *(MPLS Layer 3 Design with PE and CE Routers)*

Trong dịch vụ **MPLS Layer 3 VPN**, mạng khách hàng giao tiếp ở Layer 3 trực tiếp với mạng của nhà cung cấp dịch vụ (**SP**):

```text
10.1.1.0/24   Customer                  Provider    10.1.2.0/24
  [LAN]--[R1]--Edge-----[PE1] - - - [PE2]---Edge-----[R2]--[LAN]
          CE              ( MPLS: Hidden )             CE
                          (   Details    )
  [LAN]--[R4]-----------[PE3] - - - [PE4]------------[R3]--[LAN]
10.1.4.0/24    CE       Provider Edge      CE       10.1.3.0/24
```

- **CE (Customer Edge) Router:** Router biên đặt tại site khách hàng (`R1`, `R2`, `R3`, `R4`).
- **PE (Provider Edge) Router:** Router biên của nhà mạng, kết nối trực tiếp với các CE của khách hàng và ẩn toàn bộ chi tiết lõi MPLS (**MPLS: Hidden Details**) phía sau.

---

### 3.3 Các công nghệ đường truy cập MPLS phổ biến *(Popular MPLS Access Link Technologies)*

Một ưu điểm lớn của **MPLS VPN** là tính linh hoạt ở lớp truy cập (**Access Links**): mỗi chi nhánh có thể dùng một công nghệ WAN khác nhau ở đoạn nối `CE – PE` mà vẫn giao tiếp bình thường trong cùng một mạng MPLS:

```text
10.1.1.0/24                                         10.1.2.0/24
  [LAN]--[CE1]---Serial(TDM)---[PE1]  [PE3]--(FR)--[CE2]--[LAN]
                               (MPLS: )
                               (Hidden)
  [LAN]--[CE4]---(MetroE)------[PE2]  [PE4]-(ATM)--[CE3]--[LAN]
10.1.4.0/24                                         10.1.3.0/24
```

Các công nghệ **Access Link** phổ biến nối CE với PE gồm:
1. **Serial (TDM)** — Đường truyền thuê riêng nối tiếp truyền thống.
2. **Frame Relay** — Công nghệ chuyển mạch khung (kế thừa cũ).
3. **Metro Ethernet** — Đường truyền Ethernet tốc độ cao hiện đại.
4. **ATM (Asynchronous Transfer Mode)** — Công nghệ chuyển mạch tế bào (kế thừa cũ).

---

### 3.4 Đánh dấu QoS và phản ứng trong MPLS WAN *(MPLS VPN QoS Marking and Reaction)*

MPLS VPN hỗ trợ cam kết chất lượng dịch vụ (**QoS**) cho các lưu lượng nhạy cảm như **VoIP** xuyên suốt mạng lõi nhà cung cấp:

```text
   (1) Mark VoIP     (2) Forward DSCP EF Now      (3) Forward
       as DSCP EF        for Low: Delay, Jitter, Loss
--[CE1]-------------[PE1] - ( MPLS ) - [PE2]-------------[CE2]--
```

**Quy trình 3 bước:**
1. **Bước 1 (tại `CE1`):** Trước khi gửi ra WAN, router khách hàng đánh dấu (**Mark**) các gói tin thoại **VoIP** bằng giá trị **DSCP EF** (*Expedited Forwarding*).
2. **Bước 2 (tại `PE1`):** Router biên nhà mạng nhận diện nhãn **DSCP EF** và ưu tiên chuyển tiếp ngay lập tức (**Forward Now**) qua hàng đợi ưu tiên trong lõi MPLS.
3. **Bước 3 (tại `PE2`):** Toàn bộ đường đi trong MPLS duy trì mức độ ưu tiên này để đảm bảo độ trễ (**Delay**), biến động trễ (**Jitter**) và mất gói (**Loss**) ở mức thấp nhất.

---

### 3.5 Quan hệ láng giềng định tuyến với CE & Redistribution qua MPBGP

Khác với Metro Ethernet (nơi các router khách hàng kết bạn trực tiếp với nhau), trong **MPLS Layer 3 VPN**, mỗi **CE Router** thiết lập quan hệ láng giềng định tuyến (**Routing Protocol Neighbor Relationship**, ví dụ **EIGRP**) trực tiếp với **PE Router** của nhà mạng:

```text
10.1.1.0/24                                       10.1.2.0/24
  [LAN]--[CE1]<--EIGRP-->[PE1]     [PE2]<--EIGRP-->[CE2]--[LAN]
                           ( MPLS  )
                           ( Cloud )
                           (       )[PE3]<--EIGRP-->[CE3]--[LAN]
                                      ^            10.1.3.0/24
                                      +--EIGRP-->[CE4]--[LAN]
                                                  10.1.4.0/24
```

Bên trong lõi MPLS, nhà cung cấp sử dụng **MPBGP (Multiprotocol BGP)** để trao đổi thông tin định tuyến của khách hàng giữa các PE router, thực hiện phân phối lại tuyến (**Redistribution**) tại mỗi PE:

```text
          Redistribution               Redistribution
              /    \                       /    \
--[CE1]<--EIGRP-->[PE1]<-----MPBGP------>[PE3]<--EIGRP-->[CE3]--
```

- **Tại `PE1`:** Tuyến học từ `CE1` qua **EIGRP** được **Redistribute** vào **MPBGP** để gửi qua lõi MPLS tới `PE3`.
- **Tại `PE3`:** Tuyến nhận từ **MPBGP** được **Redistribute** ngược lại vào **EIGRP** để quảng bá xuống `CE3`.

---

## 4. Công nghệ truy cập Internet *(Internet Access Technologies)*

### 4.1 Ba ví dụ đường truy cập Internet cho doanh nghiệp *(Three Examples of Internet Access Links for Companies)*

Doanh nghiệp thường sử dụng một trong các công nghệ truy cập sau để kết nối từ **Customer Sites** tới **ISP Routers** để ra **Internet** (mạng công cộng truyền gói tin IP — *Delivers IP Packets, Public!*):

```text
Customer Sites               ISP Routers
  [R-A]-----TDM (T3, E3)-------[ISP-R1]--\
                                          \
  [R-B]---( MPLS VPN )---------[ISP-R2]----(  Internet  )
                                          / (- IP Packets)
  [R-C]---(Metro Ethernet)-----[ISP-R3]--/   (- Public!)
```

1. **TDM (`T3`, `E3`):** Đường truyền thuê riêng truyền thống kết nối trực tiếp tới router ISP.
2. **MPLS VPN:** Dùng hạ tầng MPLS VPN nối tới cổng ra Internet của ISP.
3. **Metro Ethernet:** Sử dụng đường truy cập Metro Ethernet tốc độ cao nối tới ISP.

---

### 4.2 Đường truyền DSL gia đình *(Wiring and Devices for a Home DSL Link)*

Công nghệ **DSL (Digital Subscriber Line)** tận dụng dây điện thoại đồng có sẵn để truyền đồng thời cả thoại (**Voice**) và dữ liệu (**Internet**):

```text
      Home                            Telco CO
[Phone]--[Jack]--+               +-->[Voice Switch]-> (PSTN)
                 |   Telephone   |
[PC]--[Router]   +-----Line--->[DSLAM]
        |                        |
  [DSL Modem]--[Jack]            +-->[ISP Router]---> (Internet)
```

- **Tại nhà (`Home`):** Máy tính nối **Ethernet Cable** vào Router gia đình -> nối tới **DSL Modem** -> nối qua giắc cắm với đường dây điện thoại (**Phone Cable** / **Telephone Line**). Bộ chia tín hiệu (**Splitter/Filter**) tách tín hiệu thoại cho điện thoại bàn và tín hiệu dữ liệu cho DSL Modem.
- **Tại tổng đài nhà mạng (`Telco CO`):** Thiết bị **DSLAM (DSL Access Multiplexer)** tách tín hiệu thoại chuyển về **Voice Switch** -> mạng **PSTN**, và chuyển dữ liệu Internet tới router ISP -> **Internet**.

---

### 4.3 Đường truyền Internet Cáp đồng trục gia đình *(Wiring and Devices for a Home Cable Internet Link)*

Công nghệ **Cable Internet** sử dụng hạ tầng cáp đồng trục truyền hình cáp (**CATV Cable**):

```text
      Home                               Cable Co
 [TV]----[Jack]--+                 [Satellite Dish]
                 |   Coax Line            |
[PC]--[Router]   +-------------->[CMTS / Distribution]
        |                                 |
 [Cable Modem]--[Jack]             [ISP Router]------> (Internet)
```

- **Tại nhà (`Home`):** Các thiết bị nối **Ethernet Cable** vào Router -> **Cable Modem** -> dùng chung đường cáp đồng trục **CATV Cable** với Tivi thông qua bộ chia cáp.
- **Tại nhà cung cấp cáp (`Cable Co`):** Tín hiệu truyền hình (từ chảo thu vệ tinh) và dữ liệu Internet được ghép/tách tại thiết bị đầu cuối cáp (**CMTS**), sau đó dữ liệu được định tuyến qua router ISP ra **Internet**.

---

### 4.4 Truy cập Internet không dây bằng 3G/4G/5G *(Wireless Internet Access Using 3G/4G/5G Technology)*

Mạng di động (**3G/4G/5G**) đóng vai trò như một **ISP** cung cấp truy cập Internet không dây cho cả thiết bị cá nhân lẫn router doanh nghiệp (làm đường chính hoặc đường dự phòng WAN):

```text
[Phone/Laptop] ooooo [Tower]--[R]--\  (Mobile   )
                                    ==(Provider )===(Internet)
[Branch Router]ooooo [Tower]--[R]--/  ( as ISP  )
```

- Điện thoại, laptop, máy tính bảng hoặc router chi nhánh có module di động kết nối không dây tới trạm phát sóng (**Cell Tower**) của nhà mạng di động (**Mobile Provider as ISP**), từ đó đi ra **Internet**.

---

## 5. Mạng riêng ảo VPN *(Virtual Private Networks — VPN)*

### 5.1 Khái niệm đường hầm VPN cho Site-to-Site Intranet VPN *(VPN Tunnel Concepts)*

Vì **Internet** là mạng công cộng không an toàn, doanh nghiệp dùng **Site-to-Site VPN** để tạo một đường hầm mã hóa (**VPN Tunnel**) bắc qua Internet, nối an toàn giữa **Branch Office** (`PC1: 10.2.2.2`) và **Enterprise Central Site** (`S1: 10.1.1.1`).

```text
Enterprise Central         Internet          Branch Office
[S1:10.1.1.1]              (Public)          [PC1:10.2.2.2]
     ^                                              |
    (5)             (3) Packet on Internet         (1)
     |          [New IP][VPN Hdr][Encrypted]        v
  [SW]<--(4)--[ASA-1]<-------------------------[Router]<--[SW]
           128.107.1.1                        64.100.9.9
```

**Luồng xử lý gói tin theo 5 bước:**
1. **Bước 1:** `PC1` (`10.2.2.2`) gửi gói **IP Packet** gốc (`Source = 10.2.2.2`, `Destination = 10.1.1.1`) qua switch tới router biên chi nhánh (`64.100.9.9`).
2. **Bước 2:** Router chi nhánh **mã hóa** toàn bộ gói tin gốc thành phần `Encrypted`, đồng thời gắn thêm **VPN Header** và một **New IP Header** bên ngoài với địa chỉ public (`Source = 64.100.9.9`, `Destination = 128.107.1.1`).
3. **Bước 3:** Gói tin di chuyển qua mạng công cộng **Internet** dựa trên **New IP Header**. Người nghe lén trên Internet chỉ thấy IP public của hai đầu tunnel và phần dữ liệu đã bị mã hóa (`Encrypted`), không thể đọc được nội dung bên trong.
4. **Bước 4:** Thiết bị tường lửa/VPN gateway `ASA-1` (`128.107.1.1`) tại trụ sở chính nhận gói tin, gỡ bỏ **New IP Header** và **VPN Header**, rồi **giải mã** để khôi phục nguyên vẹn **IP Packet** gốc (`Source = 10.2.2.2`, `Destination = 10.1.1.1`).
5. **Bước 5:** `ASA-1` chuyển tiếp gói tin gốc qua switch nội bộ đến đích cuối cùng là máy chủ `S1` (`10.1.1.1`).

---

### 5.2 Quy trình mã hóa IPsec cơ bản *(Basic IPsec Encryption Process)*

Cơ chế mã hóa đối xứng trong **IPsec** sử dụng chung một khóa phiên (**Session Key**) ở cả hai đầu gửi và nhận:

```text
Receiving Host                      Sending Host
+------------------------+          +------------------------+
|  [Original IP Packet]  |          | [Original] [Session]   |
|           ^            |          | [IP Packet]  [Key]     |
|           |            |          |     |           |      |
|    [Clear-text Data]   |          |     +--->(1)----+      |
|           ^            |          |           |            |
|           | (4)        |          | F(Pkt,Key)=[Encrypted] |
|  F'(Enc,Key)=Clear     |          |                 |      |
|      ^        ^        |          |                (2)     |
|      |        |        |          | [IP Hdr][VPN][EncData] |
| [Session Key] |        |          +-----------------|------+
+---------------|--------+                            |
                +----------------(3)------------------+
```

**4 bước mã hóa & giải mã IPsec:**
1. **Bước 1 (Sending Host — Mã hóa):** Thiết bị gửi đưa **Original IP Packet** và **Session Key** vào hàm mã hóa `F(IP Packet, Session-key)` để tạo ra **Encrypted Data**.
2. **Bước 2 (Sending Host — Đóng gói):** Gắn thêm **IP Header** mới và **VPN Header** vào trước **Encrypted Data**.
3. **Bước 3 (Truyền dẫn):** Gói tin đã đóng gói được gửi qua mạng công cộng (Internet) tới thiết bị nhận.
4. **Bước 4 (Receiving Host — Giải mã):** Thiết bị nhận dùng hàm giải mã `F'(Encrypted-data, Session-key)` kết hợp với **Session Key** tương ứng để khôi phục lại **Clear-text Data**, tức **Original IP Packet** ban đầu.

---

### 5.3 Đường hầm Site-to-Site VPN với GRE và IPsec *(Site-to-Site VPN Tunnels with GRE and IPsec)*

Giao thức **GRE (Generic Routing Encapsulation)** cho phép đóng gói đa giao thức và truyền lưu lượng **Multicast** (giúp chạy được các giao thức định tuyến động như OSPF, EIGRP qua VPN), nhưng bản thân GRE không mã hóa. Do đó, thực tế thường kết hợp **GRE over IPsec** (chạy đường hầm **GRE Tunnel w/ IPsec**) trên bất kỳ kết nối Internet nào (**Any Internet Access Technology**):

```text
                        ( Internet )
                 /==[GRE Tunnel w/ IPsec]==> [R2]--
--[R1]==========(===[GRE Tunnel w/ IPsec]==> [R3]--
                 \==[GRE Tunnel w/ IPsec]==> [R4]--
                        ^
             Any Internet Access Technology
```

---

### 5.4 Các tùy chọn Remote Access VPN dùng TLS *(Remote Access VPN Options — TLS)*

**Remote Access VPN** cho phép người dùng di động hoặc làm việc tại nhà kết nối an toàn vào mạng doanh nghiệp thông qua giao thức **TLS (Transport Layer Security)** với 2 hình thức phổ biến:

```text
[Host A: AnyConnect]==(TLS: All Enterprise Traffic)==[FW]--[S1]
                        ( Internet )                   |
[Host B: Browser]=====(HTTPS/TLS: 1 Browser Session)===+---[S2]
```

1. **Client-based VPN (ví dụ: Cisco AnyConnect Secure Mobility Client):** Cài phần mềm client trên máy (`Host A`). Toàn bộ lưu lượng gửi về doanh nghiệp đều đi qua đường hầm **TLS** đến **Firewall** để truy cập mọi tài nguyên nội bộ (`S1`, `S2`).
2. **Clientless VPN (Web Browser / HTTPS):** Không cần cài phần mềm VPN chuyên dụng (`Host B`). Người dùng chỉ cần dùng **Web Browser** mở phiên **HTTPS (TLS)** để truy cập riêng một phiên làm việc web (ví dụ tới máy chủ `S2`).

---

### 5.5 So sánh Site-to-Site VPN và Remote Access VPN *(Comparisons of Site-to-Site and Remote Access VPNs)*

| Tiêu chí so sánh *(Criteria)* | Remote Access VPN *(VPN truy cập từ xa)* | Site-to-Site VPN *(VPN liên chi nhánh)* |
| :--- | :--- | :--- |
| **Giao thức bảo mật tiêu biểu** *(Typical security protocol)* | **TLS** | **IPsec** |
| **Số thiết bị được hỗ trợ bởi một VPN** *(Devices supported by one VPN)* | **One** *(Một thiết bị/người dùng cuối)* | **Many** *(Nhiều thiết bị trong cả một site/chi nhánh)* |
| **Cách sử dụng điển hình** *(Typical use: on-demand or permanent)* | **On-demand** *(Theo nhu cầu — kết nối khi cần làm việc)* | **Permanent** *(Thường trực — duy trì kết nối liên tục 24/7)* |

---

## Thuật ngữ trọng tâm *(Key Terms – Anh / Việt)*

| Thuật ngữ tiếng Anh *(English Term)* | Giải thích tiếng Việt *(Vietnamese Meaning)* |
| :--- | :--- |
| **WAN (Wide Area Network)** | Mạng diện rộng kết nối các vị trí địa lý cách xa nhau |
| **Metro Ethernet (MetroE)** | Dịch vụ WAN của nhà mạng sử dụng chuẩn Ethernet |
| **UNI (User-Network Interface)** | Giao diện ranh giới giữa thiết bị khách hàng và mạng nhà cung cấp |
| **PoP (Point of Presence)** | Điểm tập kết hạ tầng của nhà cung cấp dịch vụ gần khách hàng |
| **EVC (Ethernet Virtual Circuit)** | Mạch ảo Ethernet kết nối logic giữa các UNI |
| **E-Line (Ethernet Line Service)** | Dịch vụ MetroE dạng điểm-điểm (Point-to-Point) |
| **E-LAN (Ethernet LAN Service)** | Dịch vụ MetroE dạng lưới đầy đủ (Full Mesh / Any-to-Any) |
| **E-Tree (Ethernet Tree Service)** | Dịch vụ MetroE dạng hình sao (Hub-and-Spoke: Root và Leaves) |
| **MPLS (Multiprotocol Label Switching)** | Công nghệ chuyển mạch nhãn đa giao thức dùng trong lõi WAN nhà mạng |
| **CE (Customer Edge) Router** | Router biên đặt tại mạng khách hàng kết nối ra nhà mạng |
| **PE (Provider Edge) Router** | Router biên của nhà cung cấp kết nối trực tiếp với các CE |
| **DSCP EF (Expedited Forwarding)** | Nhãn QoS đánh dấu lưu lượng thời gian thực (VoIP) để ưu tiên tối đa |
| **MPBGP (Multiprotocol BGP)** | BGP mở rộng dùng giữa các router PE để trao đổi tuyến VPN |
| **Redistribution** | Cơ chế phân phối lại thông tin định tuyến giữa hai giao thức (VD: EIGRP ↔ MPBGP) |
| **DSLAM (DSL Access Multiplexer)** | Thiết bị tại tổng đài nhà mạng tách tín hiệu thoại PSTN và dữ liệu DSL |
| **Site-to-Site VPN** | VPN thường trực kết nối toàn bộ mạng giữa hai văn phòng/chi nhánh |
| **Remote Access VPN** | VPN theo nhu cầu cho từng máy cá nhân kết nối từ xa vào mạng công ty |
| **IPsec** | Bộ giao thức bảo mật tầng IP dùng phổ biến cho Site-to-Site VPN |
| **GRE (Generic Routing Encapsulation)** | Giao thức đóng gói tạo đường hầm hỗ trợ multicast, thường chạy cùng IPsec |
| **TLS (Transport Layer Security)** | Giao thức bảo mật tầng vận chuyển thường dùng cho Remote Access VPN |

---

[← Quay lại Mục lục](../README.md)
