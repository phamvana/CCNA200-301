# Chapter 12: Miscellaneous IP Services *(Các dịch vụ IP bổ sung)*

> **Nguồn:** CCNA 200-301, Volume 2 — Chapter 12  
> **Phạm vi:** Giao thức dự phòng bước nhảy đầu tiên (**First Hop Redundancy Protocol – FHRP**: **HSRP**, **VRRP**, **GLBP**), giao thức quản trị mạng đơn giản (**SNMP**, **MIB**, **OID**, **Get/Set/Trap**, **RO/RW Communities**), quản lý hệ thống tệp Cisco IOS (**Flash**, **NVRAM**, **TFTP**, **FTP**, **SCP**, kiểm tra toàn vẹn **MD5**) và cơ chế hoạt động của **FTP Active/Passive** cùng **FTPS Explicit Mode**.

---

## 1. Mục tiêu bài học *(Objectives)*

- **Describe the purpose of First Hop Redundancy Protocol:** Mô tả mục đích và nguyên lý hoạt động của **First Hop Redundancy Protocol (FHRP)** *(Giao thức dự phòng Default Gateway)*.
- **Explain the function of SNMP in network operations:** Giải thích chức năng của **Simple Network Management Protocol (SNMP)** trong vận hành và giám sát mạng.
- **Describe the capabilities and function of TFTP/FTP in the network:** Mô tả khả năng, vai trò và cơ chế hoạt động của **TFTP** và **FTP** (cũng như **SCP**, **FTPS**) trong mạng, đặc biệt trong việc sao chép và nâng cấp **Cisco IOS Image**.

---

## 2. Giao thức dự phòng bước nhảy đầu tiên *(First Hop Redundancy Protocol – FHRP)*

### 2.1. Vấn đề điểm lỗi đơn *(Single Points of Failure – SPoF)*

Trong mạng doanh nghiệp, nếu đường ra khỏi **LAN** *(Local Area Network)* chỉ đi qua một thiết bị hoặc một liên kết duy nhất, thành phần đó trở thành **Single Point of Failure (SPoF)** *(điểm lỗi đơn)* — chỉ cần thành phần đó gặp sự cố, toàn bộ người dùng trong VLAN/Subnet sẽ mất kết nối ra ngoài.

#### Trường hợp 1: R1 và một đường WAN duy nhất là điểm lỗi đơn *(R1 and the One WAN Link as Single Points of Failure)*

```text
VLAN 10: 10.1.1.0/24 (Default GW = .9)   [SPoF] = Diem loi don
                                           |
[PCs]--[SW3]---[SW1]---(.9)[R1]====(WAN)====[R3]---[Main SW]
        |  \ /  |            ^       ^       ^        ^
        |  / \  |           SPoF    SPoF    SPoF     SPoF
[PCs]--[SW4]---[SW2]
```

**Phân tích các điểm lỗi đơn (7 vị trí trên đường đi duy nhất):**
1. Switch phân phối **SW1** và liên kết giữa **SW1 – R1** (`.9`).
2. Router biên chi nhánh **R1**.
3. Đường truyền **WAN Link** duy nhất giữa **R1** và **R3**.
4. Router **R3**, liên kết từ **R3** vào hệ thống Switch trung tâm và chính Switch kết nối trực tiếp đó.

---

#### Trường hợp 2: Tăng tính sẵn sàng nhưng R1 vẫn là điểm lỗi đơn *(Higher Availability but with R1 Still as a Single Point of Failure)*

Khi bổ sung thêm router **R4** tại trụ sở chính (**Main Site**) và kéo thêm đường **WAN** thứ hai từ **R1** tới **R4**, các liên kết WAN và router **R3** không còn là điểm lỗi đơn nữa. Tuy nhiên, tại chi nhánh (**Remote**), **SW1**, liên kết **SW1 – R1 (`.9`)** và **R1** vẫn là **Single Points of Failure**.

```text
Remote (VLAN 10: 10.1.1.0/24, GW=.9)        Main Site
[PCs]--[SW3]---[SW1]---(.9)[R1]===(WAN)===[R3]--[Main SW1]
        |  \ /  |           |  \                  |    |
        |  / \  |         SPoF  ==(WAN)===[R4]--[Main SW2]
[PCs]--[SW4]---[SW2]
```

---

#### Trường hợp 3: Loại bỏ toàn bộ điểm lỗi đơn về mặt vật lý *(Removing All Single Points of Failure from the Network Design)*

Để loại bỏ hoàn toàn **Single Point of Failure**, ta bố trí thêm router **R2** (cổng `G0/1` mang IP `.129`) kết nối với **SW2** và đi qua đường WAN thứ hai tới **R4**:

```text
VLAN 10: 10.1.1.0/24
[PCs]--[SW3]---[SW1]---(.9) G0/0 [R1]===(WAN)===[R3]--[SW]
  |     |  \ /  |                                       |
GW=.9   |  / \  |                                       |
  |     |       |                                       |
[PCs]--[SW4]---[SW2]--(.129) G0/1 [R2]===(WAN)===[R4]--[SW]
```

> **Vấn đề nảy sinh với Default Gateway:** Dù đã có cả **R1** (`.9`) và **R2** (`.129`), mỗi máy trạm (**Host**) chỉ cấu hình một địa chỉ **Default Gateway** duy nhất (ví dụ `GW = .9`). Nếu **R1** hỏng, các host vẫn tiếp tục gửi gói tin tới `.9` và **không tự động chuyển sang `.129`**, dẫn đến mất kết nối cho tới khi cấu hình lại hoặc xử lý bằng **FHRP**.

---

#### Trường hợp 4: Cân bằng tải thủ công bằng cách gán Default Router khác nhau *(Balancing Traffic by Assigning Different Default Routers to Different Clients)*

Một cách tiếp cận thủ công (không dùng FHRP) là chia nửa số host trỏ Gateway về **R1** (`.9`) và nửa còn lại trỏ về **R2** (`.129`):

```text
VLAN 10, Subnet 10.1.1.0/24
Client A (GW=.9)   ---+
Client B (GW=.9)   ---+---> G0/0 (.9)   [R1] === [R3]

Client C (GW=.129) ---+---> G0/1 (.129) [R2] === [R4]
Client D (GW=.129) ---+
```

**Hạn chế:** Giải pháp này cân bằng được tải nhưng **không có tính dự phòng tự động**. Nếu **R1** sự cố, Client A và B vẫn mất mạng; nếu **R2** sự cố, Client C và D mất mạng. Để vừa có **Redundancy** *(dự phòng tự động)* vừa hỗ trợ **Load Balancing** *(cân bằng tải)* mà không cần đổi Gateway trên Client, ta phải dùng **FHRP**.

---

### 2.2. Ba giao thức FHRP phổ biến *(Three FHRP Options)*

| Acronym *(Viết tắt)* | Full Name *(Tên đầy đủ)* | Origin *(Nguồn gốc)* | Redundancy Approach *(Cơ chế dự phòng)* | Load Balancing Per ... *(Cân bằng tải theo...)* |
| :--- | :--- | :--- | :--- | :--- |
| **HSRP** | Hot Standby Router Protocol | Cisco *(Độc quyền Cisco)* | `active/standby` *(1 chính / 1 dự phòng)* | `subnet` *(theo từng Subnet/VLAN)* |
| **VRRP** | Virtual Router Redundancy Protocol | RFC 5798 *(Chuẩn mở)* | `active/standby` *(Master / Backup)* | `subnet` *(theo từng Subnet/VLAN)* |
| **GLBP** | Gateway Load Balancing Protocol | Cisco *(Độc quyền Cisco)* | `active/active` *(nhiều router cùng chuyển tiếp)* | `host` *(theo từng Host trong cùng subnet)* |

> **Mẹo thi CCNA 200-301:**
> - **HSRP** và **GLBP** là giao thức độc quyền của **Cisco**; **VRRP** là chuẩn mở công nghiệp (**RFC 5798**).
> - **HSRP** và **VRRP** hoạt động theo mô hình **Active/Standby** trên mỗi nhóm/subnet (muốn cân bằng tải phải cấu hình Active khác nhau cho các VLAN/Subnet khác nhau).
> - **GLBP** hỗ trợ **Active/Active** và cân bằng tải **per host** ngay trong **cùng một subnet** (1 **AVG** phân phối **Virtual MAC** khác nhau cho các ARP Request từ các host khác nhau tới nhiều **AVF**).

---

### 2.3. Nguyên lý hoạt động của HSRP *(HSRP Operation & Failover)*

#### Trạng thái bình thường: Toàn bộ lưu lượng qua R1 (Active); R2 ở chế độ Standby *(All Traffic Goes to .1 [R1, Which is Active]; R2 is Standby)*

Trong **HSRP**, **R1** và **R2** cùng chia sẻ một **Virtual IP Address** (ví dụ `.1`) và một **Virtual MAC Address** (`VMAC1`). Tất cả Client (`A`, `B`, `C`, `D`) chỉ cần cấu hình `GW = .1`.

```text
Subnet 10.1.1.0/24
Client A (GW=.1) --+           [HSRP Active]
Client B (GW=.1) --+--- .1 / VMAC1 --- [R1] === [R3]
Client C (GW=.1) --+     ^
Client D (GW=.1) --+     | HSRP (Hello/Keepalive)
                         v
                       ---------------- [R2] === [R4]
                               [HSRP Standby]
```

**Cơ chế:**
- **R1** giữ vai trò **HSRP Active**, sở hữu địa chỉ IP ảo `.1` và `VMAC1`, trực tiếp nhận và định tuyến toàn bộ lưu lượng từ Client A, B, C, D.
- **R2** giữ vai trò **HSRP Standby**, liên tục trao đổi bản tin **HSRP Hello** với **R1** để theo dõi trạng thái của R1.

---

#### Khi R1 gặp sự cố: R2 chuyển sang Active và tiếp quản lưu lượng *(Packets Sent Through R2 [New Active] Once It Takes Over for Failed R1)*

```text
(No Change tren Client!)
Client A (GW=.1) --+      X .1 / .9 (R1 Failed)
Client B (GW=.1) --+   [X VMAC1]      [R1] === [R3]
Client C (GW=.1) --+      |
Client D (GW=.1) --+      | Chuyen quyen VMAC1 + .1
                          v
                     --- .1 / VMAC1 --- [R2] === [R4]
                        (.129)    [HSRP Active]
```

**Quy trình chuyển đổi dự phòng (Failover):**
1. Khi **R1** (IP vật lý `.9`) hỏng và ngừng gửi bản tin **HSRP Hello**, bộ đếm thời gian (**Hold Timer**) trên **R2** (IP vật lý `.129`) hết hạn.
2. **R2** tự động chuyển từ **Standby** sang **HSRP Active**, tiếp quản **Virtual IP `.1`** và **Virtual MAC `VMAC1`**.
3. **R2** gửi bản tin **Gratuitous ARP** mang `VMAC1` xuống Switch LAN để cập nhật bảng **MAC Address Table** của các Switch hướng về cổng nối tới **R2**.
4. **Không cần thay đổi gì trên Client (`No Change`):** Các host A, B, C, D vẫn gửi gói tin tới `GW = .1` với `VMAC1`, và toàn bộ gói tin lập tức được chuyển qua **R2 → R4** một cách trong suốt.

---

### 2.4. Cân bằng tải với HSRP theo từng Subnet *(Load Balancing with HSRP by Using Different Active Routers per Subnet)*

Vì trong một nhóm HSRP chỉ có 1 router **Active** tại một thời điểm, để tận dụng băng thông của cả **R1** và **R2**, kỹ sư mạng cấu hình **2 nhóm HSRP** trên 2 **VLAN / Subnet** khác nhau:

```text
VLAN 1: 10.1.1.0/24                     [Active Subnet 1]
[A][B] (GW=10.1.1.1) --[SW3]==[SW1]--10.1.1.1--[R1] (Stdby Sub2)
                        |  \ /  |               ^
                        |  / \  |             HSRP
                        |       |               v
[C][D] (GW=10.1.2.1) --[SW4]==[SW2]--10.1.2.1--[R2] (Stdby Sub1)
VLAN 2: 10.1.2.0/24                     [Active Subnet 2]
```

**Phân tích hoạt động:**
- **Với VLAN 1 (`10.1.1.0/24`):** **R1** được cấu hình ưu tiên (**Priority**) cao hơn để làm **Active** (dự phòng là **R2** làm Standby). Lưu lượng của Client A, B đi qua **R1**.
- **Với VLAN 2 (`10.1.2.0/24`):** **R2** được cấu hình ưu tiên cao hơn để làm **Active** (dự phòng là **R1** làm Standby). Lưu lượng của Client C, D đi qua **R2**.
- Khi một trong hai router gặp sự cố, router còn lại sẽ đóng vai trò **Active** cho cả hai Subnet.

---

## 3. Giao thức quản trị mạng đơn giản *(Simple Network Management Protocol – SNMP)*

### 3.1. Các thành phần của SNMP *(Elements of Simple Network Management Protocol)*

**SNMP** cho phép hệ thống quản trị tập trung giám sát trạng thái, hiệu năng và cảnh báo sự cố từ các thiết bị mạng (Router, Switch, Server...).

```text
+-----------------------+          +---------------------------+
|   The SNMP Manager    |          |   Cisco Router            |
|  (i.e. Cisco Prime)   |<-------->| +-----------------------+ |
+-----------------------+          | | SNMP Agent Software   | |
                                   | +-----------------------+ |
                                   | | The MIB (Database)    | |
                                   | +-----------------------+ |
                                   +---------------------------+
```

**3 thành phần cốt lõi:**
1. **SNMP Manager (NMS – Network Management Station):** Phần mềm/máy chủ quản trị trung tâm (ví dụ **Cisco Prime**) dùng để truy vấn thông tin, nhận cảnh báo và gửi lệnh cấu hình tới các thiết bị mạng.
2. **SNMP Agent:** Phần mềm chạy bên trong hệ điều hành thiết bị mạng (ví dụ trên **Cisco Router**), có nhiệm vụ trả lời truy vấn của Manager, thực thi thay đổi biến và chủ động gửi cảnh báo khi có sự cố.
3. **MIB (Management Information Base):** Cơ sở dữ liệu có cấu trúc phân cấp lưu trữ các biến thông số của thiết bị (trạng thái cổng, tải CPU, lưu lượng gói tin, bộ nhớ...).

---

### 3.2. Luồng bản tin SNMP Get Request và Get Response *(SNMP Get Request and Get Response Message Flow)*

Cơ chế **Polling** *(hỏi định kỳ)* cho phép **SNMP Manager** chủ động kiểm tra giá trị của một biến **MIB** cụ thể trên thiết bị:

```text
SNMP Manager                                  Router 1 (Gi0/0)
(Admin / NMS)                                 [SNMP Agent + MIB]
     |                                                 |
     |--- (1) SNMP Get Request (Check Gi0/0 UP/UP?) -->|
     |<-- (2) SNMP Get Response (Value of MIB var) ----|
```

**Diễn giải 2 bước:**
1. **(1) `SNMP Get Request`:** Người quản trị / **SNMP Manager** gửi yêu cầu kiểm tra biến MIB (ví dụ: *"I want to check the MIB variable to find out if Gi0/0 is UP/UP"*).
2. **(2) `SNMP Get Response`:** **SNMP Agent** trên **Router 1** tra cứu biến tương ứng trong **MIB** và gửi bản tin **`SNMP Get Response`** trả về giá trị trạng thái hiện tại cho Manager.

---

### 3.3. Quy trình cảnh báo bằng SNMP Trap *(SNMP Trap Notification Process)*

Khác với `Get` (do Manager chủ động hỏi), **SNMP Trap** là cơ chế đẩy cảnh báo bất đồng bộ do **SNMP Agent** chủ động gửi về Manager ngay khi phát hiện sự kiện quan trọng (ví dụ: đứt cổng, khởi động lại...).

```text
SNMP Manager                                  Router 1 (Gi0/0)
(Admin / NMS)                                 [SNMP Agent + MIB]
     |                                                 |
     |                                    (1) Gi0/0 Failed!
     |<-- (2) SNMP Trap ("Gi0/0 Failed! Take a Look!")-|
     |
(3) Send text, Turn Red, Etc.
```

**Diễn giải 3 bước:**
1. **(1) Sự kiện xảy ra:** Giao diện `Gi0/0` trên **Router 1** bị lỗi/ngắt kết nối (`down`).
2. **(2) `SNMP Trap`:** **SNMP Agent** trên Router 1 chủ động gửi bản tin **`SNMP Trap`** về **SNMP Manager** để thông báo sự cố (*"My Gi0/0 Interface Failed! Take a Look!"*).
3. **(3) Hành động của NMS:** **SNMP Manager** tiếp nhận thông báo và thực hiện các hành động cảnh báo như gửi tin nhắn/email (**Send text**), đổi màu biểu tượng thiết bị sang đỏ (**Turn Red**) trên giao diện giám sát, ghi log...

---

### 3.4. Cấu trúc cây MIB và định danh OID *(Management Information Base – MIB)*

Các biến trong **MIB** được tổ chức theo cấu trúc cây phân cấp chuẩn hóa quốc tế. Mỗi nút có tên và một con số đi kèm; ghép chuỗi số từ gốc tới nút cần tìm sẽ tạo thành **Object Identifier (OID)**.

```text
                        [ iso (1) ]
                             |
                        [ org (3) ]
                             |
                        [ dod (6) ]
                             |
                      [ internet (1) ]
                             |
                       [ private (4) ]
                             |
                     [ enterprises (1) ]
                             |
                        [ cisco (9) ]
                      /               \
     [ local variables (2) ]      [ cisco mgmt (9) ]
               |                           |
     [ interface group (2) ]    [ cisco flash group (10) ]
               |                           |
     OID: 1.3.6.1.4.1.9.2.2      OID: 1.3.6.1.4.1.9.9.10
```

**Giải thích:**
- Nhánh chuẩn doanh nghiệp Cisco bắt đầu từ `1.3.6.1.4.1.9` (`iso.org.dod.internet.private.enterprises.cisco`).
- Từ nhánh `cisco (9)` phân tách xuống các nhóm biến riêng của Cisco, ví dụ:
  - **`1.3.6.1.4.1.9.2.2`**: Nhóm giao diện cục bộ (**local variables → interface group**).
  - **`1.3.6.1.4.1.9.9.10`**: Nhóm quản lý bộ nhớ Flash của Cisco (**cisco mgmt → cisco flash group**).

---

### 3.5. Chuỗi Community RO và RW với lệnh Get và Set *(RO and RW Communities with the Get and Set Commands)*

Trong **SNMPv1** và **SNMPv2c**, quyền truy cập giữa **NMS** và **SNMP Agent** được kiểm soát bằng chuỗi ký tự gọi là **Community String** *(đóng vai trò như mật khẩu xác thực)*:
- **RO (Read-Only):** Chỉ cho phép **đọc** biến MIB (`Get`, `GetNext`, `GetBulk`), **không** được sửa đổi cấu hình.
- **RW (Read-Write):** Cho phép cả **đọc** (`Get`) lẫn **ghi/thay đổi** giá trị biến MIB (`Set`).

```text
NMS                                                     R1
(2) R1 RO Pass1                               (1) R1 RO Pass1
    R1 RW Pass2                                   R1 RW Pass2
 |                                                         |
 |--- (3) Get (Pass1 or Pass2 Works) --------------------->|
 |--- (4) Set (Pass2 Only Works) ------------------------->|
```

**Diễn giải 4 bước:**
1. **(1)** Cấu hình trên **R1** hai chuỗi Community: `RO` là `Pass1` và `RW` là `Pass2`.
2. **(2)** Khai báo thông tin xác thực khớp tương ứng trên **NMS** (`R1 RO Pass1`, `R1 RW Pass2`).
3. **(3)** Khi gửi lệnh **`Get`** (đọc thông tin), dùng **`Pass1` (RO) hoặc `Pass2` (RW) đều hoạt động**.
4. **(4)** Khi gửi lệnh **`Set`** (ghi/thay đổi thông số), **chỉ `Pass2` (RW) mới hoạt động**; `Pass1` (RO) sẽ bị từ chối.

> **Lưu ý bảo mật (CCNA 200-301):** SNMPv1/v2c truyền **Community String** dưới dạng văn bản rõ (**cleartext**). Trong thực tế vận hành bảo mật, **SNMPv3** được khuyến nghị vì hỗ trợ xác thực mạnh (**Authentication**: MD5/SHA) và mã hóa gói tin (**Encryption**: AES/DES).

---

## 4. Quản lý hệ thống tệp Cisco IOS, TFTP, FTP và SCP *(File Management, TFTP, FTP & SCP)*

### 4.1. Các hệ thống tệp Cisco IOS trên Router *(Cisco IOS File Systems on a Router)*

Lệnh `show file systems` liệt kê toàn bộ các vùng lưu trữ cục bộ và giao thức truyền tệp mạng được hỗ trợ trên **Cisco IOS Router**:

```ios
R2# show file systems
File Systems:

       Size(b)     Free(b)      Type  Flags  Prefixes
             -           -    opaque     rw  archive:
             -           -    opaque     rw  system:
             -           -    opaque     rw  tmpsys:
             -           -    opaque     rw  null:
             -           -   network     rw  tftp:
*    256487424    49238016      disk     rw  flash0: flash:#
             -           -      disk     rw  flash1:
        262136      253220     nvram     rw  nvram:
             -           -    opaque     wo  syslog:
             -           -    opaque     rw  xmodem:
             -           -    opaque     rw  ymodem:
             -           -   network     rw  rcp:
             -           -   network     rw  pram:
             -           -   network     rw  http:
             -           -   network     rw  ftp:
             -           -   network     rw  scp:
             -           -    opaque     ro  tar:
             -           -   network     rw  https:
             -           -    opaque     ro  cns:
    7794737152  7483719680  usbflash     rw  usbflash0:
74503236 bytes copied in 187.876 secs (396555 bytes/sec)
```

**Giải thích các ký hiệu và tiền tố quan trọng:**
- Dấu `*` ở đầu dòng `flash0:`: Cho biết đây là **hệ thống tệp mặc định (Default File System)** khi dùng các lệnh như `dir` hoặc `cd` mà không chỉ định tên tiền tố.
- Dấu `#` sau `flash:`: Cho biết đây là bộ nhớ Flash chứa **bootflash / startup image**.
- **Flags (Quyền truy cập):** `rw` (Read-Write – Đọc/Ghi), `ro` (Read-Only – Chỉ đọc), `wo` (Write-Only – Chỉ ghi, như `syslog:`).
- **Các tiền tố phổ biến:**
  - `flash0:` / `flash:`: Bộ nhớ **Flash** lưu trữ file **IOS Image** (`.bin`) và các tệp phụ trợ.
  - `nvram:`: Bộ nhớ **NVRAM** lưu trữ tệp cấu hình khởi động (`startup-config`).
  - `system:`: Đại diện cho cấu hình đang chạy trên RAM (`running-config`) và thông tin hệ thống.
  - `tftp:`, `ftp:`, `scp:`, `http:`, `https:`: Các giao thức mạng dùng để sao chép tệp ra/vào router.
  - `usbflash0:`: Ổ USB gắn ngoài.

---

### 4.2. Quy trình sao chép IOS Image bằng TFTP khi nâng cấp hệ điều hành *(Copying an IOS Image as Part of the Cisco IOS Software Upgrade Process)*

```text
+---------------+             +----+             +-------------+
| www.cisco.com |-(Internet)->| PC |------------>| TFTP Server |
+---------------+     (1)     +----+     (2)     +-------------+
                                                        |
                                        (3) copy tftp flash
                                                        v
                                                   [ Router ]
```

**3 bước chuẩn bị và nạp IOS Image:**
1. **(1)** Tải tệp **Cisco IOS Image** phù hợp từ trang chủ `www.cisco.com` qua Internet về máy tính quản trị.
2. **(2)** Chuyển tệp IOS Image vừa tải lên máy chủ **TFTP Server** trong mạng nội bộ (hoặc chạy phần mềm TFTP Server ngay trên máy tính quản trị).
3. **(3)** Từ giao diện CLI của Router, thực thi lệnh `copy tftp flash` để tải tệp từ **TFTP Server** vào bộ nhớ **Flash** của Router.

---

### 4.3. Thực thi lệnh `copy tftp flash` và kiểm tra Flash *(copy tftp flash & Verifying Flash Contents)*

#### Sao chép IOS Image bằng `copy tftp flash` *(copy tftp flash Command Copies the IOS Image to Flash Memory)*

```ios
R2# copy tftp flash
Address or name of remote host []? 2.2.2.1
Source filename []? c2900-universalk9-mz.SPA.152-4.M1.bin
Destination filename [c2900-universalk9-mz.SPA.152-4.M1.bin ]?
Accessing tftp://2.2.2.1/c2900-universalk9-mz.SPA.152-4.M1.bin ...
Loading c2900-universalk9-mz.SPA.152-4.M1.bin from 2.2.2.1 (via GigabitEthernet0/1):
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
[OK - 97794040 bytes]

97794040 bytes copied in 187.876 secs (396555 bytes/sec)
R2#
```

> **Chú thích:**
> - Router lần lượt hỏi IP máy chủ TFTP (`2.2.2.1`), tên tệp nguồn (`Source filename`) và tên tệp đích lưu trong Flash (nhấn `Enter` để giữ nguyên tên mặc định trong ngoặc vuông `[...]`).
> - Các ký tự `!` biểu thị từng khối dữ liệu được truyền thành công qua **TFTP**. Kết quả `[OK - 97794040 bytes]` xác nhận quá trình sao chép hoàn tất.

#### Kiểm tra dung lượng và danh sách tệp trong Flash bằng `show flash` và `dir flash0:`

**Cách 1: Dùng lệnh `show flash`**

```ios
R4# show flash
-#- --length-- -----date/time------ path
1    104193476 Jul 21 2015 13:38:06 +00:00 c2900-universalk9-mz.SPA.154-3.M3.bin
3      3000320 Jul 10 2012 00:05:44 +00:00 cpexpress.tar
4         1038 Jul 10 2012 00:05:52 +00:00 home.shtml
5       122880 Jul 10 2012 00:06:02 +00:00 home.tar
6      1697952 Jul 10 2012 00:06:16 +00:00 securedesktop-ios-3.1.1.45-k9.pkg
7       415956 Jul 10 2012 00:06:28 +00:00 sslclient-win-1.1.4.176.pkg
8         1153 Aug 16 2012 18:20:56 +00:00 wo-lic-1
9     97794040 Oct 10 2014 21:06:38 +00:00 c2900-universalk9-mz.SPA.152-4.M1.bin

49238016 bytes available (207249408 bytes used)
```

**Cách 2: Dùng lệnh `dir flash0:`**

```ios
R4# dir flash0:
Directory of flash0:/

    1  -rw-   104193476  Jul 21 2015 13:38:06 +00:00  c2900-universalk9-mz.SPA.154-3.M3.bin
    3  -rw-     3000320  Jul 10 2012 00:05:44 +00:00  cpexpress.tar
    4  -rw-        1038  Jul 10 2012 00:05:52 +00:00  home.shtml
    5  -rw-      122880  Jul 10 2012 00:06:02 +00:00  home.tar
    6  -rw-     1697952  Jul 10 2012 00:06:16 +00:00  securedesktop-ios-3.1.1.45-k9.pkg
    7  -rw-      415956  Jul 10 2012 00:06:28 +00:00  sslclient-win-1.1.4.176.pkg
    8  -rw-        1153  Aug 16 2012 18:20:56 +00:00  wo-lic-1
    9  -rw-    97794040  Oct 10 2014 21:06:38 +00:00  c2900-universalk9-mz.SPA.152-4.M1.bin

256487424 bytes total (49238016 bytes free)
```

---

### 4.4. Kiểm tra tính toàn vẹn IOS Image bằng MD5 *(MD5 Verification of IOS Images)*

Sau khi tải tệp IOS Image về bộ nhớ Flash, quản trị viên cần kiểm tra giá trị băm **MD5** *(Message-Digest Algorithm 5)* để đảm bảo tệp không bị lỗi hoặc bị chỉnh sửa trong quá trình truyền tải.

```text
[ Router ]                                     [ www.cisco.com ]
    |                                                  |
 (Cloud)                                            (Cloud)
    v                                                  v
[Admin PC]                                         [Admin PC]
verify /md5 <iosfilename> -- Compare -> Download: <iosfilename>
                                        MD5: xxxxxxx...
```

**Thực thi lệnh `verify /md5` trên Router:**

```ios
R2# verify /md5 flash0:c2900-universalk9-mz.SPA.154-3.M3.bin a79e325e6c498b70829d4db0afba5041
................................................................................
................................................................................
....MD5 of flash0:c2900-universalk9-mz.SPA.154-3.M3.bin Done!
Verified (flash0:c2900-universalk9-mz.SPA.154-3.M3.bin) = a79e325e6c498b70829d4db0afba5041
```

> **Ghi chú:**
> - Nếu truyền thêm chuỗi MD5 gốc từ website Cisco làm tham số thứ hai trong lệnh `verify /md5 <file> <expected-md5>`, Router sẽ tự động tính toán và đối chiếu ngay lập tức (hiển thị `Verified ...` nếu khớp). Nếu bỏ qua tham số thứ hai, Router chỉ in ra chuỗi MD5 để người quản trị tự so sánh thủ công.
> - *(Lưu ý trên slide gốc tiêu đề trang 22 ghi "Verifying Flash Memory Contents with the show flash Command", nhưng nội dung CLI minh họa là lệnh `verify /md5` để kiểm tra tính toàn vẹn tệp trong Flash).*

---

### 4.5. Các phương thức phổ biến sao chép tệp ra/vào Router *(Common Methods to Copy Files Outside a Router)*

| Method *(Phương thức)* | Method (Full Name) *(Tên đầy đủ)* | Encrypted? *(Có mã hóa?)* | Ghi chú giao thức *(Bổ sung học thi)* |
| :--- | :--- | :---: | :--- |
| **TFTP** | Trivial File Transfer Protocol | **No** *(Không)* | Chạy trên **UDP port 69**, đơn giản, không xác thực, tốc độ chậm hơn với file lớn. |
| **FTP** | File Transfer Protocol | **No** *(Không)* | Chạy trên **TCP port 21 / 20**, có xác thực username/password (cleartext), truyền file lớn nhanh hơn TFTP. |
| **SCP** | Secure Copy Protocol | **Yes** *(Có)* | Chạy qua **SSH (TCP port 22)**, mã hóa toàn bộ cả thông tin đăng nhập lẫn dữ liệu tệp. |

---

### 4.6. Cài đặt IOS mới bằng FTP *(Installing a New IOS with FTP)*

Khác với TFTP không cần đăng nhập, khi dùng **FTP**, bạn có thể truyền thẳng `username:password` ngay trong URL lệnh `copy` (hoặc cấu hình trước bằng `ip ftp username` / `ip ftp password`):

```ios
R1# copy ftp://wendell:odom@192.168.1.170/c2900-universalk9-mz.SPA.155-2.T1.bin flash
Destination filename [c2900-universalk9-mz.SPA.155-2.T1.bin]?
Accessing ftp://192.168.1.170/c2900-universalk9-mz.SPA.155-2.T1.bin...
Loading c2900-universalk9-mz.SPA.155-2.T1.bin !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
[OK - 107410736/4096 bytes]

107410736 bytes copied in 119.604 secs (898053 bytes/sec)
```

> **So sánh tốc độ thực tế trên slide:**
> - **TFTP** (Slide 18): Sao chép ~97.8 MB mất `187.876 secs` (`396,555 bytes/sec`).
> - **FTP** (Slide 24): Sao chép ~107.4 MB chỉ mất `119.604 secs` (`898,053 bytes/sec`) — nhanh hơn hơn gấp đôi nhờ dùng **TCP** với cơ chế cửa sổ trượt (**Windowing**) thay vì cơ chế dừng-chờ xác nhận từng gói nhỏ của **TFTP**.

---

## 5. Kiến thức chuyên sâu về FTP và FTPS *(FTP & FTPS Deep Dive)*

### 5.1. Các khái niệm chính giữa FTP Client và Server *(Major Concepts with FTP Clients and Servers)*

Quá trình làm việc của **FTP** tách biệt rõ ràng giữa **kênh điều khiển (Control Connection)** và **kênh truyền dữ liệu (Data Connection)**. Trước khi truyền tệp, Client và Server thực hiện 3 bước cơ bản trên kênh điều khiển:

```text
FTP Client [A]                                     FTP Server
     |<======= (1) TCP 3-Way Handshake ===============>|
     |<======= (2) FTP Authentication ================>|
     |<======= (3) FTP Commands ======================>|
```

1. **(1) `TCP 3-Way Handshake`:** Thiết lập phiên **TCP** tin cậy giữa Client và Server.
2. **(2) `FTP Authentication`:** Client gửi tài khoản (`USER`) và mật khẩu (`PASS`) để xác thực với FTP Server.
3. **(3) `FTP Commands`:** Client gửi các lệnh điều khiển như liệt kê thư mục, đổi thư mục, tải xuống (`RETR`), tải lên (`STOR`)...

#### Ví dụ giao diện FTP Client với FileZilla *(FTP Client Example with Filezilla)*

Trong phần mềm **FTP Client** phổ biến như **FileZilla**, giao diện chia làm 2 cửa sổ song song:
- **Bên trái (`Local Files`):** Danh sách thư mục và tệp tin cục bộ trên máy Client (ví dụ: `ACL Drills`, `CCNA Anniversary`, `CML-VIRL`, `Config_Museum`, `IPv6`, `Labs`...).
- **Bên phải (`Server Files`):** Danh sách thư mục và tệp tin trên **FTP Server** (ví dụ: `CL114-1.png`, `CL114-2.png`, `CL115_Trunk_puzzle_1.jpg`...).

---

### 5.2. Thiết lập kết nối điều khiển FTP *(FTP Client Creates an FTP Control Connection)*

**FTP Control Connection** luôn được khởi tạo từ một **Ephemeral Port** *(cổng tạm thời)* của Client (ví dụ `49222`) tới **Well-Known TCP Port `21`** trên FTP Server thông qua bắt tay 3 bước (**TCP 3-Way Handshake**):

```text
FTP Client [A]                                     FTP Server
192.168.1.102                                      192.168.1.11
   [49222] ------------ TCP SYN -------------------> [21]
   [49222] <--------- TCP SYN, ACK ----------------- [21]
   [49222] ------------ TCP ACK -------------------> [21]
```

---

### 5.3. FTP Active Mode tạo kết nối dữ liệu *(FTP Active Mode Process to Create the Data Connection)*

Trong **Active Mode**, **Client** mở cổng lắng nghe dữ liệu và báo cho Server biết, sau đó **FTP Server chủ động mở kết nối TCP Data** ngược về Client:

```text
192.168.1.102                                      FTP Server
Client [A]                                         
  [49222] ============= TCP Control ===============> [21]
  [49333] (1) Client mo cong nghe du lieu
     ^
     |------- (2) FTP PORT 192.168.1.102, 49333 --->
     |
     +------- (3) TCP SYN for FTP Data ---------- [49160]
```

**Diễn giải 3 bước (Active Mode):**
1. **(1)** Client mở một cổng tạm thời cục bộ để chờ nhận dữ liệu (ví dụ cổng **`49333`**).
2. **(2)** Client gửi lệnh **`FTP PORT 192.168.1.102, 49333`** qua kênh **TCP Control** (`49222 → 21`) để báo IP và cổng dữ liệu của mình cho Server.
3. **(3)** **FTP Server chủ động gửi `TCP SYN for FTP Data`** từ cổng phía Server (minh họa trên slide là `49160`, lưu ý theo chuẩn cổ điển RFC 959 thường dùng cổng nguồn `20`) tới cổng **`49333`** của Client để thiết lập **Data Connection**.

> **Nhược điểm với Firewall/NAT:** Vì **Server** chủ động gửi `TCP SYN` từ ngoài vào cổng cao (`49333`) của Client, kết nối này dễ bị **Firewall** hoặc **NAT** phía Client chặn! Đó là lý do **Passive Mode** được sử dụng mặc định ngày nay.

---

### 5.4. FTP Passive Mode tạo kết nối dữ liệu *(FTP Passive Mode Process to Create the Data Connection)*

Trong **Passive Mode**, **Server** mở cổng lắng nghe dữ liệu và báo lại cho Client, sau đó **FTP Client chủ động mở cả Control lẫn Data Connection** tới Server:

```text
192.168.1.102                                   192.168.1.11
Client [A]                                       FTP Server
  [49222] ============ TCP Control ==============> [21]
     |-------- (1) FTP PASV ---------------------> |
     |                              (2) Mo cong [49444]
     |<------- (3) FTP PORT 192.168.1.11, 49444 ---|
     |                                             ^
  [49160] ---- (4) TCP SYN for FTP Data ---------->+
```

**Diễn giải 4 bước (Passive Mode):**
1. **(1)** Client gửi lệnh **`FTP PASV`** qua kênh **TCP Control** (`49222 → 21`) để yêu cầu chế độ thụ động.
2. **(2)** FTP Server chọn và mở một cổng tạm thời cục bộ để lắng nghe kết nối dữ liệu (ví dụ cổng **`49444`**).
3. **(3)** FTP Server trả lời cho Client địa chỉ IP và số cổng đang lắng nghe của Server (slide minh họa thông điệp **`FTP PORT 192.168.1.11, 49444`**, tương ứng mã phản hồi `227 Entering Passive Mode`).
4. **(4)** **Client chủ động gửi `TCP SYN for FTP Data Connection`** từ cổng tạm thời của Client (`49160`) tới cổng **`49444`** của Server. Nhờ vậy, cả hai luồng TCP đều đi theo chiều **Client → Server**, dễ dàng đi qua Firewall/NAT phía Client.

---

### 5.5. Thiết lập kết nối điều khiển và dữ liệu ở chế độ FTPS Explicit Mode *(FTPS Explicit Mode Control and Data Connection Establishment)*

**FTP** truyền thống không mã hóa mật khẩu hay dữ liệu. **FTPS (FTP Secure)** khắc phục điều này bằng cách bổ sung lớp bảo mật **TLS** *(Transport Layer Security)*. Trong chế độ **Explicit Mode**, kết nối bắt đầu như TCP thông thường trên cổng `21`, sau đó Client gửi lệnh yêu cầu nâng cấp lên **TLS**:

```text
192.168.1.102                                   192.168.1.11
Client [A]                                       FTP Server
  [49222] ===== (1) TCP Control =================> [21]
     |--------- (2) FTP AUTH (Starts TLS) -------->|
     |
  [49299] ===== (3) TCP Data ====================> [21]
     |--------- (4) FTP AUTH (Starts TLS) -------->|
```

**Diễn giải 4 bước (FTPS Explicit Mode):**
1. **(1)** Client (`49222`) thiết lập kết nối **`TCP Control`** tới cổng **`21`** của FTP Server.
2. **(2)** Client gửi lệnh **`FTP AUTH (Starts TLS)`** trên kênh điều khiển để khởi tạo quá trình bắt tay **TLS**, mã hóa toàn bộ thông tin xác thực và lệnh FTP sau đó.
3. **(3)** Khi cần truyền dữ liệu, một kết nối **`TCP Data`** được thiết lập (trên slide minh họa cổng nguồn Client `49299`).
4. **(4)** Kênh dữ liệu cũng thực hiện cơ chế bảo mật TLS tương tự (**`FTP AUTH (Starts TLS)`** / bảo vệ kênh dữ liệu bằng TLS) để đảm bảo tệp tin truyền tải được mã hóa an toàn.

---

## Thuật ngữ trọng tâm *(Key Terms – Anh / Việt)*

| Thuật ngữ Tiếng Anh *(English Term)* | Nghĩa Tiếng Việt *(Vietnamese Meaning)* |
| :--- | :--- |
| **Single Point of Failure (SPoF)** | Điểm lỗi đơn — thành phần duy nhất mà nếu hỏng sẽ làm gián đoạn toàn bộ dịch vụ/kết nối. |
| **First Hop Redundancy Protocol (FHRP)** | Nhóm giao thức dự phòng Default Gateway cho các thiết bị đầu cuối trong mạng LAN. |
| **HSRP (Hot Standby Router Protocol)** | Giao thức FHRP độc quyền của Cisco, hoạt động theo mô hình Active/Standby theo từng Subnet. |
| **VRRP (Virtual Router Redundancy Protocol)** | Giao thức FHRP chuẩn mở (**RFC 5798**), hoạt động theo mô hình Active/Standby (Master/Backup). |
| **GLBP (Gateway Load Balancing Protocol)** | Giao thức FHRP độc quyền của Cisco, hỗ trợ Active/Active và cân bằng tải theo từng Host. |
| **SNMP (Simple Network Management Protocol)** | Giao thức quản trị mạng đơn giản dùng để giám sát, thu thập thông số và cảnh báo sự cố. |
| **SNMP Manager (NMS)** | Hệ thống/máy chủ quản trị trung tâm (ví dụ Cisco Prime) gửi Get/Set và nhận Trap. |
| **SNMP Agent** | Phần mềm chạy trên thiết bị mạng chịu trách nhiệm tương tác với MIB và báo cáo về Manager. |
| **MIB (Management Information Base)** | Cơ sở dữ liệu phân cấp chứa các biến thông tin quản trị của thiết bị mạng. |
| **OID (Object Identifier)** | Chuỗi định danh số duy nhất (ví dụ `1.3.6.1.4.1.9.2.2`) chỉ tới một đối tượng trong cây MIB. |
| **SNMP Get / Set / Trap** | Ba thao tác SNMP chính: đọc biến (`Get`), thay đổi biến (`Set`), và gửi cảnh báo chủ động (`Trap`). |
| **RO / RW Community String** | Chuỗi xác thực của SNMPv1/v2c: **Read-Only** (chỉ đọc) và **Read-Write** (đọc và ghi). |
| **MD5 Verification (`verify /md5`)** | Kiểm tra giá trị băm 128-bit của tệp IOS Image trong Flash để đảm bảo tính toàn vẹn dữ liệu. |
| **TFTP (Trivial File Transfer Protocol)** | Giao thức truyền tệp đơn giản dùng **UDP port 69**, không xác thực, không mã hóa. |
| **FTP (File Transfer Protocol)** | Giao thức truyền tệp dùng **TCP**, có xác thực tài khoản nhưng không mã hóa dữ liệu. |
| **SCP (Secure Copy Protocol)** | Giao thức sao chép tệp an toàn hoạt động qua **SSH**, có mã hóa toàn bộ dữ liệu. |
| **FTP Active Mode / Passive Mode** | Hai chế độ tạo Data Connection: Active (Server mở về Client) và Passive (Client mở tới Server). |
| **FTPS Explicit Mode** | Giao thức FTP nâng cấp bảo mật bằng cách gửi lệnh `AUTH` để bật mã hóa **TLS** trên kết nối TCP. |

---

[← Quay lại Mục lục](../README.md)
