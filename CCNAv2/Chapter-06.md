# Chapter 06: Implementing Switch Port Security *(Triển khai Bảo mật Cổng Switch)*

> **Tài liệu ôn tập CCNA 200-301 (Volume 2)** — Trình bày song ngữ Anh – Việt, tối ưu hiển thị trên điện thoại và GitHub.

---

## 1. Mục tiêu chương học *(Objectives)*

* **Configure Layer 2 security features (DHCP snooping, dynamic ARP inspection, and port security):** Cấu hình các tính năng bảo mật Lớp 2 (**Layer 2 Security**) bao gồm **DHCP Snooping**, **Dynamic ARP Inspection (DAI)** và **Port Security**.
* Trong phạm vi **Chapter 06**, nội dung tập trung chuyên sâu vào cơ chế hoạt động, các bước cấu hình, kiểm chứng và xử lý vi phạm của **Switch Port Security** *(Bảo mật cổng trên Switch)*.

---

## 2. Địa chỉ MAC nguồn trong Frame khi đi vào Switch *(Source MAC Addresses in Frames as They Enter a Switch)*

Khi một thiết bị gửi dữ liệu qua mạng LAN, **Switch** kiểm tra **Source MAC Address** *(Địa chỉ MAC nguồn)* của mỗi **Frame** đi vào từng cổng giao tiếp (**Ingress Interface**). Đây chính là cơ sở để tính năng **Port Security** xác định thiết bị gửi có được phép truy cập qua cổng đó hay không.

```text
+-----+   Frame (Src = PC1 MAC)    F0/1 +-----+
| PC1 | --------------------------------> | SW1 |
+-----+                                   +-----+
                                             ^ G0/1
                                             : (PC2 Frame)
                                             : G0/2
+-----+   Frame (Src = PC2 MAC)    F0/2 +-----+  +-----+
| PC2 | --------------------------------> | SW2 |==| PCs |
+-----+   .........................>......^.....+  +-----+
```

**Giải thích luồng gói tin từng bước:**

1. **PC1** gửi một **Frame** có `Source = PC1 MAC` đi trực tiếp vào cổng `F0/1` của **SW1**. Trên cổng `F0/1`, **SW1** chỉ nhìn thấy địa chỉ MAC nguồn của **PC1**.
2. **PC2** gửi một **Frame** có `Source = PC2 MAC` đi vào cổng `F0/2` của **SW2**.
3. **SW2** chuyển tiếp **Frame** của **PC2** qua đường liên kết giữa hai switch (từ `G0/2` của **SW2** sang `G0/1` của **SW1**).
4. Khi **Frame** đi vào cổng `G0/1` của **SW1**, nó vẫn giữ nguyên `Source = PC2 MAC`. Do đó, một cổng nối tới switch khác (như `G0/1` hoặc cổng **Trunk**) có thể nhận **Frame** mang nhiều **Source MAC Address** khác nhau từ các thiết bị phía sau.

---

## 3. Các bước cấu hình Port Security *(Port Security Configuration Steps)*

Để bật và tùy chỉnh **Port Security** trên một cổng của Cisco Catalyst Switch, thực hiện lần lượt các lệnh con trong chế độ cấu hình giao diện (**Interface Configuration Mode**) như sau:

1. **Định nghĩa chế độ cổng tĩnh (bắt buộc):** Dùng lệnh `switchport mode access` hoặc `switchport mode trunk` để đặt giao diện ở trạng thái **Static Access** hoặc **Static Trunk** *(Port Security không hoạt động trên cổng đang ở chế độ dynamic/DTP tự động đàm phán)*.
2. **Kích hoạt Port Security (bắt buộc):** Dùng lệnh `switchport port-security` để bật tính năng bảo mật cổng trên giao diện.
3. **Giới hạn số lượng MAC tối đa *(Tùy chọn)*:** Dùng lệnh `switchport port-security maximum <number>` để thay đổi giới hạn số **MAC Address** tối đa được phép học/gán trên cổng (giá trị mặc định là `1`).
4. **Chọn hành động khi xảy ra vi phạm *(Tùy chọn)*:** Dùng lệnh `switchport port-security violation {protect | restrict | shutdown}` để thay đổi hành động xử lý khi có vi phạm bảo mật (mặc định là `shutdown`).
5. **Khai báo trước địa chỉ MAC tĩnh *(Tùy chọn)*:** Dùng lệnh `switchport port-security mac-address <mac-address>` để định nghĩa trước **Source MAC Address** hợp lệ cho cổng. Có thể lặp lại lệnh này nhiều lần để khai báo nhiều địa chỉ MAC khác nhau.
6. **Học MAC tự động dạng Sticky *(Tùy chọn)*:** Dùng lệnh `switchport port-security mac-address sticky` để yêu cầu switch tự động học động (**Dynamic**) các địa chỉ MAC rồi chuyển chúng thành **Sticky Secure MAC** và lưu vào cấu hình đang chạy (**running-config**).

---

## 4. Ví dụ cấu hình Port Security *(Port Security Configuration Example & Variations)*

### 4.1. Sơ đồ minh họa *(Topology)*

```text
+-------------+  Fa0/1 (Static)     +--------------------+
|             |---------------------| Server 1           |
|             |                     | 0200.1111.1111     |
|             |                     +--------------------+
|             |  Fa0/2 (Sticky)     +--------------------+
|             |---------------------| Server 2           |
|     SW1     |                     | 0200.2222.2222     |
|             |                     +--------------------+
|             |  Fa0/3 (Dynamic)    +--------------------+
|             |---------------------| Company Comptroller|
|             |                     +--------------------+
|             |  Fa0/4 (Maximum 8)  +-----+   +---------+
|             |---------------------| SW2 |===| Các PC  |
+-------------+                     +-----+   +---------+
```

**Phân bổ các biến thể cấu hình trên SW1:**

| Cổng *(Interface)* | Thiết bị kết nối | Phương thức học MAC | Giải thích tiếng Việt |
| :--- | :--- | :--- | :--- |
| `Fa0/1` | **Server 1** (`0200.1111.1111`) | **Static** *(Tĩnh)* | Quản trị viên gán cứng địa chỉ MAC của Server 1; tối đa 1 MAC (mặc định). |
| `Fa0/2` | **Server 2** (`0200.2222.2222`) | **Sticky** *(Dính)* | Switch tự học MAC của Server 2 khi có lưu lượng và lưu vào `running-config`. |
| `Fa0/3` | **Company Comptroller** | **Dynamic** *(Động)* | Bật Port Security mặc định, tự học động tối đa 1 MAC nhưng không lưu vào config. |
| `Fa0/4` | **SW2** *(kết nối nhiều PC)* | **Trunk + Maximum 8** | Cổng Trunk cho phép học động tối đa **8** địa chỉ MAC nguồn từ phía **SW2**. |

### 4.2. Các biến thể cấu hình trong `running-config` *(Variations on Port Security Configuration)*

```ios
SW1# show running-config
(Lines omitted for brevity)

interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security mac-address 0200.1111.1111
!
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
!
interface FastEthernet0/3
 switchport mode access
 switchport port-security
!
interface FastEthernet0/4
 switchport mode trunk
 switchport port-security
 switchport port-security maximum 8
```

* **Lưu ý:** Trên `Fa0/1`, `Fa0/2`, `Fa0/3` không khai báo `maximum` và `violation`, do đó Switch tự áp dụng giá trị mặc định là `maximum 1` và `violation shutdown` *(cả hai giá trị mặc định này thường không hiển thị trong `show running-config`)*.

---

## 5. Cấu hình được thêm bởi tính năng Sticky *(Configuration Added by the Port Security Sticky Feature)*

Khi bật `switchport port-security mac-address sticky` trên cổng `Fa0/2`, ngay khi **Server 2** (`0200.2222.2222`) gửi **Frame** đầu tiên vào cổng, **SW1** tự động thêm dòng cấu hình **Sticky MAC** vào `running-config`:

```ios
SW1# show running-config interface f0/2
Building configuration...
Current configuration : 188 bytes
!
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 0200.2222.2222
```

* **Điểm quan trọng cho kỳ thi CCNA:** Địa chỉ **Sticky MAC** được đưa vào `running-config`, nên nếu bạn chạy `copy running-config startup-config`, địa chỉ MAC đó sẽ được giữ lại sau khi switch khởi động lại (không mất như **Dynamic MAC** thông thường).

---

## 6. Kiểm tra trạng thái Port Security và bảng MAC *(Verifying Port Security & MAC Table Entries)*

### 6.1. Kiểm tra chi tiết từng cổng bằng `show port-security interface`

Dùng lệnh `show port-security interface <type> <number>` để kiểm tra thông số hoạt động, địa chỉ MAC cấu hình/học được và bộ đếm vi phạm trên từng cổng cụ thể:

```ios
SW1# show port-security interface fastEthernet 0/1
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0013.197b.5004:1
Security Violation Count   : 1
```

**Phân tích kết quả trên `Fa0/1`:**

* `Port Security : Enabled` — Port Security đã được bật.
* `Port Status : Secure-shutdown` — Cổng đang bị tắt do vi phạm bảo mật (**err-disabled**).
* `Violation Mode : Shutdown` — Chế độ xử lý vi phạm mặc định là `Shutdown`.
* `Maximum MAC Addresses : 1` / `Configured MAC Addresses : 1` — Chỉ cho phép 1 MAC và đã cấu hình tĩnh 1 MAC (`0200.1111.1111`).
* `Last Source Address:Vlan : 0013.197b.5004:1` — Địa chỉ MAC nguồn gần nhất gây vi phạm trên VLAN 1 là `0013.197b.5004` (khác với MAC đã cấu hình).
* `Security Violation Count : 1` — Số lần vi phạm được ghi nhận là `1`.

Tiếp tục kiểm tra cổng `Fa0/2` đang chạy bình thường với **Sticky MAC**:

```ios
SW1# show port-security interface fastEthernet 0/2
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 0200.2222.2222:1
Security Violation Count   : 0
```

**Phân tích kết quả trên `Fa0/2`:**

* `Port Status : Secure-up` — Cổng đang hoạt động bình thường ở trạng thái bảo mật.
* `Sticky MAC Addresses : 1` và `Configured MAC Addresses : 1` — Cho thấy có 1 MAC dạng **Sticky** đã được học và tự động đưa vào cấu hình.
* `Last Source Address:Vlan : 0200.2222.2222:1` — Trùng khớp với MAC của Server 2 trên VLAN 1.
* `Security Violation Count : 0` — Chưa có vi phạm nào xảy ra.

### 6.2. Dùng từ khóa `secure` để xem bảng MAC *(Using the `secure` Keyword in MAC Table)*

Khi **Port Security** được bật, các địa chỉ MAC hợp lệ (bao gồm cả **Static** và **Sticky**) được lưu như mục nhập bảo mật loại `STATIC` trong **MAC Address Table** và **không** xuất hiện khi dùng từ khóa `dynamic`:

```ios
SW1# show mac address-table secure interface F0/2
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0200.2222.2222    STATIC      Fa0/2
Total Mac Addresses for this criterion: 1

SW1# show mac address-table dynamic interface f0/2
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
SW1#
```

* **Lưu ý:** Dùng `show mac address-table secure interface <intf>` để xem các **Secure MAC Address** đang gắn với cổng; lệnh `show mac address-table dynamic` sẽ trả về rỗng đối với cổng đang giữ **Static** hoặc **Sticky MAC**.

---

## 7. Các chế độ xử lý vi phạm Port Security *(Port Security Violation Modes)*

### 7.1. Bảng so sánh hành động khi có vi phạm *(Actions When Port Security Violation Occurs)*

| Hành động khi có vi phạm *(Option on `switchport port-security violation`)* | **Protect** | **Restrict** | **Shutdown** *(Mặc định)* |
| :--- | :---: | :---: | :---: |
| **Discards offending traffic** *(Hủy bỏ lưu lượng vi phạm từ MAC không hợp lệ)* | **Yes** | **Yes** | **Yes** |
| **Sends log and SNMP messages** *(Gửi thông điệp Syslog và SNMP trap; tăng bộ đếm vi phạm)* | **No** | **Yes** | **Yes** |
| **Disables the interface by putting it in an err-disabled state, discarding all traffic** *(Vô hiệu hóa cổng sang trạng thái `err-disabled`, hủy toàn bộ lưu lượng)* | **No** | **No** | **Yes** |

### 7.2. Xác nhận chế độ vi phạm tổng quan *(Confirming the Port Security Violation Mode)*

Lệnh `show port-security` (không có tham số) liệt kê bảng tóm tắt tất cả các cổng đang bật **Port Security**:

```ios
SW1# show port-security
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)       (Count)          (Count)
---------------------------------------------------------------------------
     Fa0/13              1            1                  1         Shutdown
---------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port) : 0
Max Addresses limit in System (excluding one mac per port) : 8192
```

* **Cột thông tin chính:**
  * `Secure Port`: Cổng đang bật Port Security (`Fa0/13`).
  * `MaxSecureAddr (Count)`: Số MAC tối đa cho phép (`1`).
  * `CurrentAddr (Count)`: Số MAC hợp lệ hiện tại trên cổng (`1`).
  * `SecurityViolation (Count)`: Bộ đếm số lần vi phạm (`1`).
  * `Security Action`: Chế độ xử lý vi phạm đang cấu hình (`Shutdown`).

---

## 8. Chi tiết hoạt động của 3 chế độ vi phạm *(Shutdown, Protect, Restrict)*

### 8.1. Chế độ `Shutdown` *(Port Security Status in Shutdown Mode After a Violation)*

Khi một **Frame** có **Source MAC** không hợp lệ đi vào cổng ở chế độ **Shutdown** (mặc định):

```ios
! The next lines show the log message generated when the violation occurred.
Jul 31 18:00:22.810: %PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address d48c.b57d.8200 on port FastEthernet0/13

! The next command shows the err-disabled state, implying a security violation.
SW1# show interfaces Fa0/13 status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/13                       err-disabled 1            auto   auto 10/100BaseTX
!
! The next command's output has shading for several of the most important facts.
SW1# show port-security interface Fa0/13
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0200.3333.3333:2
Security Violation Count   : 1
```

* **Dấu hiệu nhận biết khi kiểm tra CLI:**
  * Log hệ thống xuất hiện thông báo `%PORT_SECURITY-2-PSECURE_VIOLATION`.
  * Lệnh `show interfaces Fa0/13 status` hiển thị trạng thái **`err-disabled`** *(chứ không phải `notconnect` hay `disabled`)*.
  * Lệnh `show port-security interface Fa0/13` hiển thị `Port Status : Secure-shutdown`, `Violation Mode : Shutdown`, `Last Source Address:Vlan` ghi nhận MAC vi phạm và `Security Violation Count : 1`.

**Tóm tắt cơ chế chế độ Shutdown *(Summary of Actions: Violation Mode Shutdown)*:**

```text
F0/13: Status: Err-disabled
+-------------------------------+
|  [ Secure-Down (v)         ]  |     +-------+
|  [ Counter: 1              ]  |<----| Frame | (10X)
|  [ Syslog: 10 Msgs         ]  |     +-------+
|  [ Last MAC: MAC1          ]  |         ^
+-------------------------------+         |
  show port-security interface      Source: MAC1
```

* Giả sử có **10 Frame** (`10X`) mang `Source: MAC1` (không hợp lệ) đi vào `F0/13`:
  1. **Switch** lập tức chuyển cổng sang trạng thái **`Err-disabled`** (`Secure-Down`), chặn **toàn bộ** lưu lượng (kể cả thiết bị hợp lệ trên cổng đó).
  2. Bộ đếm `Security Violation Count` chỉ tăng lên `1` (`Counter: 1`) vì cổng đã tắt ngay sau khi phát hiện vi phạm (sơ đồ slide minh họa `Syslog: 10 Msgs` và `Last MAC: MAC1`).
  3. Để khôi phục cổng từ trạng thái `err-disabled`, quản trị viên phải xử lý nguyên nhân rồi chạy cặp lệnh `shutdown` và `no shutdown` trên cổng (hoặc cấu hình cơ chế tự khôi phục `errdisable recovery`).

---

### 8.2. Chế độ `Protect` *(Port Security Using Protect Mode)*

Khi cấu hình `switchport port-security violation protect` trên cổng `Fa0/13`:

```ios
SW1# show running-config
! Lines omitted for brevity
interface FastEthernet0/13
 switchport mode access
 switchport port-security
 switchport port-security mac-address 0200.1111.1111
 switchport port-security violation protect
! Lines omitted for brevity

SW1# show port-security interface Fa0/13
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Protect
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.0000.0000:0
Security Violation Count   : 0
```

**Đặc điểm của chế độ `Protect`:**

* **Hủy âm thầm *(Silent Drop)*:** Switch chỉ loại bỏ các **Frame** vi phạm, còn lưu lượng từ MAC hợp lệ (`0200.1111.1111`) vẫn đi qua bình thường.
* Cổng vẫn giữ trạng thái **`Port Status : Secure-up`** (không bị đưa vào `err-disabled`).
* **Không** gửi thông báo Syslog/SNMP, **không** tăng bộ đếm `Security Violation Count` (vẫn là `0`), và `Last Source Address:Vlan` giữ nguyên `0000.0000.0000:0`.

---

### 8.3. Chế độ `Restrict` *(Port Security Using Violation Mode Restrict)*

Khi cấu hình `switchport port-security violation restrict` trên cổng `Fa0/13`:

```ios
SW1# show port-security interface fa0/13
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Restrict
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0200.3333.3333:1
Security Violation Count   : 97
!
! The following log message also points to a port security issue.
!
01:46:58: %PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 0200.3333.3333 on port FastEthernet0/13.
```

**Tóm tắt cơ chế chế độ Restrict *(Summary of Actions: Violation Mode Restrict)*:**

```text
F0/13: Status: Connected
+-------------------------------+
|  [ Secure-Up (^)           ]  |     +-------+
|  [ Counter: +97            ]  |<----| Frame | (97X)
|  [ Syslog: 97 Msgs         ]  |     +-------+
|  [ Last MAC: MAC3          ]  |         ^
+-------------------------------+         |
  show port-security interface      Source: MAC3
```

* Giả sử có **97 Frame** (`97X`) mang `Source: MAC3` (`0200.3333.3333`) đi vào cổng `F0/13`:
  1. Cổng vẫn duy trì trạng thái **`Connected` / `Secure-up`** — các thiết bị hợp lệ trên cổng không bị ngắt kết nối.
  2. Switch loại bỏ toàn bộ 97 **Frame** vi phạm từ `MAC3`.
  3. Mỗi **Frame** vi phạm đều kích hoạt **Syslog** (`Syslog: 97 Msgs` với mã `%PORT_SECURITY-2-PSECURE_VIOLATION`), cập nhật `Last Source Address:Vlan` (`0200.3333.3333:1`) và cộng dồn bộ đếm `Security Violation Count` lên `+97`.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ tiếng Anh *(English)* | Nghĩa & Giải thích tiếng Việt *(Vietnamese)* |
| :--- | :--- |
| **Switch Port Security** | Tính năng bảo mật cổng Lớp 2 trên Switch, giới hạn các **Source MAC Address** được phép gửi frame vào giao diện. |
| **Source MAC Address** | Địa chỉ MAC nguồn nằm trong phần đầu của Ethernet Frame, được Switch kiểm tra khi Frame đi vào cổng. |
| **Static Secure MAC** | Địa chỉ MAC bảo mật được cấu hình thủ công bằng lệnh `switchport port-security mac-address <mac>`. |
| **Dynamic Secure MAC** | Địa chỉ MAC bảo mật được Switch tự động học khi bật Port Security; sẽ mất khi cổng tắt hoặc Switch khởi động lại. |
| **Sticky MAC Address** | Địa chỉ MAC được Switch tự động học rồi chuyển thành cấu hình tĩnh tạm thời và ghi vào `running-config` (`mac-address sticky`). |
| **Maximum MAC Addresses** | Số lượng địa chỉ MAC tối đa được phép trên một cổng bật Port Security (mặc định là `1`). |
| **Violation Mode** | Chế độ hành động của Switch khi phát hiện MAC vi phạm: `Protect`, `Restrict`, hoặc `Shutdown` (mặc định). |
| **Protect Mode** | Chế độ vi phạm hủy âm thầm lưu lượng trái phép; giữ cổng `Secure-up`, không ghi log, không tăng bộ đếm vi phạm. |
| **Restrict Mode** | Chế độ vi phạm hủy lưu lượng trái phép nhưng giữ cổng `Secure-up`, đồng thời gửi Syslog/SNMP và tăng bộ đếm vi phạm theo từng Frame. |
| **Shutdown Mode** | Chế độ vi phạm mặc định: hủy lưu lượng, gửi Syslog/SNMP, tăng bộ đếm và tắt cổng sang trạng thái `err-disabled` (`Secure-shutdown`). |
| **Err-disabled (`Secure-shutdown`)** | Trạng thái cổng bị khóa hoàn toàn do lỗi/vi phạm bảo mật; cần khắc phục nguyên nhân và chạy `shutdown` / `no shutdown` để mở lại. |
| **DHCP Snooping** | Tính năng bảo mật Lớp 2 giúp lọc các gói tin DHCP giả mạo (Rogue DHCP Server) và xây dựng bảng gắn kết IP–MAC–Port tin cậy. |
| **Dynamic ARP Inspection (DAI)** | Tính năng bảo mật Lớp 2 kiểm tra tính hợp lệ của gói tin ARP dựa trên bảng **DHCP Snooping Binding** để chống tấn công ARP Spoofing. |

---

[← Quay lại Mục lục](../README.md)
