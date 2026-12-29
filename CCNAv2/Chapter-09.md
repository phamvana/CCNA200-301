# Chapter 09: Device Management Protocols *(Các giao thức quản lý thiết bị)*

> **Tóm tắt chương:** Chương này trình bày ba nhóm công cụ/giao thức quản lý thiết bị cốt lõi trong kỳ thi **CCNA 200-301**:
> 1. **Syslog** — Ghi nhận, phân loại mức độ nghiêm trọng (**Severity Levels**) và lưu trữ/gửi thông điệp nhật ký (**Log Messages**).
> 2. **NTP (Network Time Protocol)** — Đồng bộ thời gian hệ thống chính xác giữa các thiết bị mạng theo kiến trúc **Client/Server** và phân tầng **Stratum**.
> 3. **Layer 2 Discovery Protocols (CDP & LLDP)** — Khám phá thông tin thiết bị láng giềng kết nối trực tiếp ở Tầng 2 bằng **Cisco Discovery Protocol (CDP)** và **Link Layer Discovery Protocol (LLDP)**.

---

## 1. Mục tiêu bài học (Objectives)

Sau khi hoàn thành chương này, bạn sẽ nắm vững:
- Cấu hình và kiểm tra các **giao thức khám phá Tầng 2 (Layer 2 discovery protocols)**: **Cisco Discovery Protocol (CDP)** và **LLDP**.
- Cấu hình và kiểm tra **NTP** hoạt động ở chế độ **Client** và **Server**.
- Mô tả cách sử dụng các tính năng của **Syslog**, bao gồm **facilities** (nguồn/thành phần phát sinh log) và **levels** (mức độ nghiêm trọng).

---

## 2. Syslog và Xử lý Thông điệp Nhật ký trên Cisco IOS *(Syslog & IOS Log Processing)*

### 2.1. Gửi thông điệp log cho người dùng đang kết nối *(IOS Processing for Log Messages to Current Users)*

Khi một sự kiện xảy ra (ví dụ: cổng thay đổi trạng thái hoặc có người thoát chế độ cấu hình), **Cisco IOS** có thể gửi thông điệp nhật ký theo thời gian thực tới các phiên quản trị đang đăng nhập:

```text
+----------------------------------------------------+
|                       Router                       |
|                                                    |
|  logging console      +-----+    logging terminal  |
|   +------------------>| IOS |------------------+   |
|   |                   +-----+                  |   |
+---|--------------------------------------------|---+
    | Console                                    |
    v                                            v
+-------+                                 ( Mạng / VTY )
|  PC A |                                  /         \
+-------+                                 v           v
                                      +-------+   +-------+
                                      |  PC B |   |  PC C |
                                      +-------+   +-------+
                                 terminal monitor  (Không nhận
                                                    thông báo)
```

**Giải thích từng bước:**
1. **`logging console`**: Mặc định được bật trên Cisco IOS; mọi log đạt ngưỡng mức độ sẽ tự động hiển thị trên cổng **Console** (PC A).
2. **`logging terminal`**: Gửi log qua mạng tới các phiên **Telnet/SSH (VTY)**. Tuy nhiên, để thực sự nhìn thấy log trên màn hình phiên VTY, người dùng phải gõ lệnh **`terminal monitor`** ở chế độ Privileged EXEC (như **PC B**). Nếu chưa gõ lệnh này (như **PC C**), phiên VTY sẽ không nhận được thông điệp log thời gian thực.

---

### 2.2. Lưu trữ thông điệp log để xem lại sau: Bộ đệm RAM và Syslog Server *(IOS Storing Log Messages for Later View: Buffered and Syslog Server)*

Ngoài việc hiển thị trực tiếp, quản trị viên cần lưu lại log để kiểm tra sự cố sau khi nó đã xảy ra:

```text
+---------------------------------------+
|                Router                 |  172.16.3.9
| +------------+  (1)       (1)         |  +--------+
| | Log Buffer |<---[IOS]----------------->| Syslog |
| | (RAM)      |  logging    logging    |  | Server |
| +------------+  buffered   172.16.3.9 |  +--------+
+-------|-------------------------------+      |
        |                                      |
        +-----------( Mạng / Network )---------+
           |                                |
           v (2)                            v (2)
      +--------+                       +--------+
      | Admin  | show logging          | Admin  | Web
      |  PC 1  |                       |  PC 2  | Interface
      +--------+                       +--------+
```

**Giải thích cơ chế:**
1. **Lưu cục bộ trong RAM (`logging buffered`)**:
   - **(1)** IOS ghi các thông điệp log vào vùng nhớ đệm (**Log Buffer**) nằm trong **RAM** của thiết bị. *(Lưu ý: Dữ liệu trong RAM sẽ mất khi thiết bị khởi động lại).*
   - **(2)** Quản trị viên dùng lệnh `show logging` để đọc lại các thông điệp đang lưu trong bộ đệm.
2. **Gửi tập trung về Syslog Server (`logging <IP>` / `logging host <IP>`)**:
   - **(1)** IOS đóng gói thông điệp log gửi qua giao thức **UDP cổng 514** tới **Syslog Server** (ví dụ `172.16.3.9`).
   - **(2)** Quản trị viên truy cập giao diện Web (hoặc phần mềm quản lý) của Syslog Server để tra cứu, tìm kiếm và lưu trữ dài hạn log từ nhiều thiết bị cùng lúc.

---

### 2.3. Tắt dấu thời gian và bật số thứ tự trong thông điệp log *(Disabling Timestamps and Enabling Sequence Numbers in Log Messages)*

Trên Cisco IOS, bạn có thể tùy chỉnh định dạng đầu dòng của thông điệp log bằng các lệnh cấu hình toàn cục (**Global Configuration**):

```ios
R1(config)# no service timestamps          ! Tắt hiển thị dấu thời gian (timestamp) trên log
R1(config)# service sequence-numbers       ! Bật đánh số thứ tự tăng dần cho mỗi bản ghi log
R1(config)# end
R1#
000011: %SYS-5-CONFIG_I: Configured from console by console
```

> **Phân tích cấu trúc thông điệp `%SYS-5-CONFIG_I`:**
> - `000011:` — Số thứ tự log (**Sequence Number**).
> - `SYS` — **Facility** (thành phần/tiến trình sinh ra log, ở đây là hệ thống IOS).
> - `5` — **Severity Level** (mức độ nghiêm trọng = 5, Notification).
> - `CONFIG_I` — **Mnemonic** (mã gợi nhớ sự kiện: cấu hình vừa được thực hiện).

---

### 2.4. Bảng các mức độ nghiêm trọng của Syslog *(Syslog Message Severity Levels by Keyword and Numeral)*

Syslog phân loại thông điệp theo 8 cấp độ từ **0** (nghiêm trọng nhất) đến **7** (chi tiết gỡ lỗi). Bảng dưới đây trình bày đúng theo bảng trên slide cùng phân nhóm:

| Keyword *(Từ khóa)* | Numeral *(Số)* | Description *(Mô tả trên slide)* | Nhóm *(Category)* | Ý nghĩa tiếng Việt |
| :--- | :---: | :--- | :--- | :--- |
| **Alert** | `0` | Immediate action required | **Severe** *(Nghiêm trọng)* | Cần hành động xử lý ngay lập tức |
| **Emergency** | `1` | System unusable | **Severe** *(Nghiêm trọng)* | Hệ thống không thể sử dụng được nữa |
| **Critical** | `2` | Critical Event (Highest of 3) | **Impactful** *(Có ảnh hưởng)* | Sự kiện nghiêm trọng (cao nhất trong 3 mức ảnh hưởng) |
| **Error** | `3` | Error Event (Middle of 3) | **Impactful** *(Có ảnh hưởng)* | Sự kiện lỗi (mức giữa trong 3 mức ảnh hưởng) |
| **Warning** | `4` | Warning Event (Lowest of 3) | **Impactful** *(Có ảnh hưởng)* | Cảnh báo (thấp nhất trong 3 mức ảnh hưởng) |
| **Notification** | `5` | Normal, More Important | **Normal** *(Bình thường)* | Thông báo bình thường nhưng quan trọng hơn |
| **Informational** | `6` | Normal, Less Important | **Normal** *(Bình thường)* | Thông tin bình thường, ít quan trọng hơn |
| **Debug** | `7` | Requested by User Debug | **Debug** *(Gỡ lỗi)* | Thông tin chi tiết do người dùng bật lệnh `debug` |

> [!IMPORTANT]
> **Lưu ý quan trọng khi đi thi CCNA 200-301:**
> - Bảng trên phản ánh đúng thứ tự in trên slide bài giảng. Tuy nhiên, theo chuẩn **RFC 5424** và **Cisco IOS CLI thực tế**, cấp độ **0 là `emergencies`** (*System unusable*) và cấp độ **1 là `alerts`** (*Immediate action required*). Hãy ghi nhớ câu thần chú phổ biến: *"Every Awesome Cisco Engineer Will Need Icecream Daily"* (**E**mergencies 0, **A**lerts 1, **C**ritical 2, **E**rrors 3, **W**arnings 4, **N**otifications 5, **I**nformational 6, **D**ebugging 7).
> - **Quy tắc lọc của Syslog:** Khi cấu hình một mức độ `N`, thiết bị sẽ ghi nhận tất cả các thông điệp có số hiệu **từ `0` đến `N`** (tức là các mức bằng hoặc nghiêm trọng hơn `N`). Ví dụ: cấu hình mức `4` (*Warning*) sẽ ghi lại các mức `0, 1, 2, 3, 4` và bỏ qua `5, 6, 7`.

---

### 2.5. Cấu hình mức độ log cho từng dịch vụ ghi nhật ký *(How to Configure Logging Message Levels for Each Log Service)*

| Dịch vụ *(Service)* | Bật ghi log *(To Enable Logging)* | Thiết lập mức độ thông điệp *(To Set Message Levels)* | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Console** | `logging console` | `logging console level-name\|level-number` | Gửi ra cổng Console |
| **Monitor** | `logging monitor` | `logging monitor level-name\|level-number` | Gửi tới phiên VTY có bật `terminal monitor` |
| **Buffered** | `logging buffered` | `logging buffered level-name\|level-number` | Lưu vào bộ nhớ đệm RAM trên thiết bị |
| **Syslog** | `logging host address\|hostname` | `logging trap level-name\|level-number` | Gửi ra Syslog Server (dùng `logging trap` để chỉnh mức) |

---

### 2.6. Ví dụ mạng mẫu và cấu hình Syslog trên R1 *(Sample Network & Syslog Configuration on R1)*

#### Sơ đồ mạng mẫu *(Sample Network Used in Logging Examples)*

```text
 172.16.1.0/24                               172.16.3.0/24
+----+    +-----+    +----+  G0/2     +----+    +-----+
| PC |----| SW1 |----| R1 |---(Cloud)-| R2 |----| SW2 |
+----+    +-----+    +----+           +----+    +-----+
             |       172.16.2.1   172.16.2.2       |
             |         |                |          |
             |         |                |          v
             |         |                |     +---------+
             +---------+----------------+---->| Syslog  |
             (Gửi bản tin Syslog về Server)   | Server  |
                                              |172.16.3.9|
                                              +---------+
```

- Các thiết bị `SW1`, `R1`, `R2`, `SW2` đều được cấu hình gửi bản tin log qua mạng về máy chủ Syslog tập trung có IP **`172.16.3.9`**.

#### Cấu hình Syslog trên R1 *(Syslog Configuration on R1)*

```ios
R1(config)# logging console 7           ! Console nhận tất cả mức 0–7 (đến Debug)
R1(config)# logging monitor debug       ! Monitor (VTY) nhận tất cả mức 0–7 (Debug)
R1(config)# logging buffered 4          ! Bộ đệm RAM chỉ lưu mức 0–4 (đến Warning)
R1(config)# logging host 172.16.3.9     ! Khai báo địa chỉ IP của Syslog Server
R1(config)# logging trap warning        ! Chỉ gửi về Syslog Server các mức 0–4 (Warning)
```

---

### 2.7. Kiểm tra cấu hình và quan sát lọc log thực tế *(Verifying Log Settings & Filtering)*

#### Xem thông tin cấu hình bằng `show logging` *(Viewing the Configured Log Settings)*

```ios
R1# show logging
Syslog logging: enabled (0 messages dropped, 3 messages rate-limited, 0 flushes, 0 overruns, xml disabled, filtering disabled)

No Active Message Discriminator.

No Inactive Message Discriminator.

    Console logging: level debugging, 45 messages logged, xml disabled,
                     filtering disabled
    Monitor logging: level debugging, 0 messages logged, xml disabled,
                     filtering disabled
    Buffer logging: level warnings, 0 messages logged, xml disabled,
                    filtering disabled
    Exception Logging: size (8192 bytes)
    Count and timestamp logging messages: disabled
    Persistent logging: disabled

No active filter modules.

    Trap logging: level warnings, 0 message lines logged
        Logging to 172.16.3.9 (udp port 514, audit disabled,
              link up),
              0 message lines logged,
              0 message lines rate-limited,
              0 message lines dropped-by-MD,
              xml disabled, sequence number disabled
              filtering disabled
        Logging Source-Interface: VRF Name:

Log Buffer (8192 bytes):
```

**Điểm cần chú ý trong kết quả `show logging`:**
- `Console logging: level debugging` (mức 7).
- `Monitor logging: level debugging` (mức 7).
- `Buffer logging: level warnings` (mức 4), dung lượng mặc định `8192 bytes`.
- `Trap logging: level warnings`, gửi tới `172.16.3.9` qua **`udp port 514`**.

#### Quan sát mức 3 và mức 5 trên Console vs chỉ mức 3 trong Buffer *(Seeing Severity 3 and 5 at Console, Severity 3 Only in Buffer)*

```ios
R1# configure terminal
Enter configuration commands, one per line. End with CNTL/Z.
R1(config)# interface g0/1
R1(config-if)# shutdown
R1(config-if)#
*Oct 21 20:07:07.244: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down
*Oct 21 20:07:08.244: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to down
R1(config-if)# no shutdown
R1(config-if)#
*Oct 21 20:07:24.312: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to up
*Oct 21 20:07:25.312: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
R1(config-if)# ^Z
R1#
*Oct 21 20:07:36.546: %SYS-5-CONFIG_I: Configured from console by console
R1# show logging
! Skipping about 20 lines, the same lines in Example 9-3, until the last few lines

Log Buffer (8192 bytes):

*Oct 21 20:07:24.312: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to up
```

**Giải thích kết quả:**
- Trên **Console** (cấu hình mức `7` - debugging), quản trị viên nhìn thấy **cả thông điệp mức 5** (`%LINK-5-CHANGED`, `%LINEPROTO-5-UPDOWN`, `%SYS-5-CONFIG_I`) **và mức 3** (`%LINK-3-UPDOWN`).
- Trong **Log Buffer** (cấu hình mức `4` - warnings), **chỉ duy nhất thông điệp mức 3** (`%LINK-3-UPDOWN`) được lưu lại, còn các thông điệp mức 5 đều bị lọc bỏ.

---

### 2.8. Sử dụng `debug` và vấn đề lệch đồng hồ giữa các Router *(Using `debug` & Unsynchronized Clocks)*

#### Dùng lệnh `debug ip ospf hello` trên Console của R1

```ios
R1# debug ip ospf hello
OSPF hello debugging is on
R1#
*Aug 10 13:38:19.863: OSPF-1 HELLO Gi0/1: Send hello to 224.0.0.5 area 0 from 172.16.1.1
*Aug 10 13:38:21.199: OSPF-1 HELLO Gi0/2: Rcv hello from 2.2.2.2 area 0 172.16.2.2
*Aug 10 13:38:22.843: OSPF-1 HELLO Gi0/2: Send hello to 224.0.0.5 area 0 from 172.16.2.1
R1#
```

> **Ghi nhớ:** Các thông điệp `debug` luôn mang **Severity Level 7**. Khi bật trên Console (`logging console 7`), chúng xuất hiện trực tiếp; nếu xem qua SSH/Telnet, bạn cần bật `terminal monitor` (và `logging monitor 7`). Để tắt tất cả debug, dùng `undebug all` (hoặc `no debug all`).

#### So sánh bản ghi log giữa R1 và R2 *(Log Messages from Routers R1 and R2, Compared)*

```ios
*Oct 19 13:38:37.568: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on Serial0/0/0 from FULL to DOWN, Neighbor Down: Interface down or detached
*Oct 19 13:38:40.568: %LINEPROTO-5-UPDOWN: Line protocol on Interface Serial0/0/0, changed state to down
--------------------------------------------------------------------------------
! These messages happened on router R2
Oct 19 09:44:09.027: %LINK-3-UPDOWN: Interface Serial0/0/1, changed state to down
Oct 19 09:44:09.027: %OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on Serial0/0/1 from FULL to DOWN, Neighbor Down: Interface down or detached
```

**Vấn đề rút ra:**
- Cùng một sự kiện đứt kết nối giữa R1 và R2 xảy ra đồng thời, nhưng log trên R1 ghi nhận lúc **`13:38:37`** (có dấu `*` phía trước báo hiệu đồng hồ chưa được đồng bộ/chưa tin cậy), còn R2 lại ghi nhận lúc **`09:44:09`**.
- Việc lệch thời gian khiến việc đối chiếu sự cố (**Troubleshooting**) và kiểm tra bảo mật qua Syslog trở nên cực kỳ khó khăn. Đây chính là lý do mạng doanh nghiệp cần **NTP**.

---

## 3. Đồng bộ thời gian với NTP *(Network Time Protocol)*

### 3.1. Chỉnh ngày giờ thủ công với `clock set`, múi giờ và giờ mùa hè *(Setting Date/Time with `clock set`, Timezone/DST)*

Trước khi dùng NTP (hoặc trên các thiết bị cấu hình thủ công), ta có thể đặt múi giờ (**Timezone**), quy ước đổi giờ mùa hè (**Daylight Saving Time - DST**) và thời gian hiện tại:

```ios
R1# configure terminal
Enter configuration commands, one per line. End with CNTL/Z.
R1(config)# clock timezone EST -5                 ! Đặt múi giờ EST (UTC-5)
R1(config)# clock summer-time EDT recurring       ! Tự động chuyển giờ mùa hè EDT hằng năm
R1(config)# ^Z
R1#
R1# clock set 20:52:49 21 October 2015            ! Đặt giờ thủ công (ở Privileged EXEC)
*Oct 21 20:52:49.000: %SYS-6-CLOCKUPDATE: System clock has been updated from 00:36:38 UTC Thu Oct 22 2015 to 20:52:49 UTC Wed Oct 21 2015, configured from console by console.
R1# show clock
20:52:55.051 EDT Wed Oct 21 2015
```

> **Lưu ý:** Lệnh `clock timezone` và `clock summer-time` chạy trong chế độ **Global Configuration `(config)#`**, còn `clock set` và `show clock` chạy ở chế độ **Privileged EXEC `#`**.

---

### 3.2. Kiến trúc NTP Client/Server và khái niệm Stratum *(NTP Client/Server Mode & Stratum)*

#### Mô hình ví dụ: R1 là Client, R2 là Client/Server, R3 là Server

```text
   ntp server 172.16.2.2     ntp server 172.16.3.3       ntp master
             |                         |                     |
             +------------+            +------------+        |
                          v                         v        v
|--[R1]------------------|---[R2]------------------|---[R3]--|
G0/1   G0/2         172.16.2.2 G0/1 G0/2      172.16.3.3 G0/1 G0/2

Vai trò:
  R1: NTP Client/Server     R2: NTP Client/Server    R3: NTP Server
  Stratum 4                 Stratum 3                Stratum 2
```

- **Stratum (Tầng đồng bộ):** Biểu thị khoảng cách phân cấp tính từ nguồn đồng hồ tham chiếu gốc (như đồng hồ nguyên tử/GPS ở **Stratum 0** -> máy chủ gốc **Stratum 1**).
  - Giá trị Stratum càng **nhỏ** thì nguồn thời gian càng gần gốc (độ tin cậy cao hơn), giá trị hợp lệ từ `1` đến `15` (`16` nghĩa là không đồng bộ).
  - Mỗi bước nhảy qua một NTP Server sẽ tăng Stratum lên **+1**: R3 là Stratum 2 $\rightarrow$ R2 đồng bộ từ R3 thành Stratum 3 $\rightarrow$ R1 đồng bộ từ R2 thành Stratum 4.

#### Cấu hình NTP Client/Server trên R1, R2, R3 *(NTP Client/Server Configuration)*

```ios
! Configuration on R1 (đóng vai trò NTP Client trỏ tới R2):
ntp server 172.16.2.2

! Configuration on R2 (đồng bộ từ R3 và cấp giờ lại cho R1):
ntp server 172.16.3.3

! Configuration on R3 (đóng vai trò NTP Master ở Stratum 2):
ntp master 2
```

---

### 3.3. Kiểm tra trạng thái NTP *(Verifying NTP Status & Associations)*

#### Kiểm tra trạng thái NTP trên R1 *(Verifying NTP Client Status on R1)*

```ios
R1# show ntp status
Clock is synchronized, stratum 4, reference is 172.16.2.2
nominal freq is 250.0000 Hz, actual freq is 250.0000 Hz, precision is 2**21
ntp uptime is 1553800 (1/100 of seconds), resolution is 4000
reference time is DA5E7147.56CADEA7 (19:54:31.339 EST Thu Feb 4 2016)
clock offset is 0.0986 msec, root delay is 2.46 msec
root dispersion is 22.19 msec, peer dispersion is 5.33 msec
loopfilter state is 'CTRL' (Normal Controlled Loop), drift is 0.000000009 s/s
system poll interval is 64, last update was 530 sec ago.
```

- **`Clock is synchronized`**: R1 đã đồng bộ thành công.
- **`stratum 4`**: R1 đang ở tầng 4.
- **`reference is 172.16.2.2`**: R1 đang lấy giờ từ IP `172.16.2.2` (R2).

#### Kiểm tra liên kết NTP trên R1 và R2 *(Verifying NTP Client Status on R1 and R2)*

```ios
R1# show ntp associations
! This output is taken from router R1, acting in client/server mode
      address         ref clock     st  when  poll reach  delay  offset   disp
*~172.16.2.2       172.16.3.3        3    50    64   377  1.223   0.090  4.469
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
--------------------------------------------------------------------------------
R2# show ntp associations
! This output is taken from router R2, acting in client/server mode
  address         ref clock       st   when   poll reach  delay  offset   disp
*~172.16.3.3      127.127.1.1      2     49     64   377  1.220  -7.758  3.695
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

**Giải thích các ký hiệu và cột quan trọng:**
- **`~` (configured):** Server này được cấu hình tĩnh bằng lệnh `ntp server`.
- **`*` (sys.peer):** Server hiện đang được chọn để đồng bộ đồng hồ hệ thống.
- **`address`:** Địa chỉ NTP Server mà thiết bị này trỏ tới.
- **`ref clock`:** Nguồn thời gian mà bản thân NTP Server đó đang tham chiếu (`172.16.3.3` trên R1; `127.127.1.1` trên R2 tức đồng hồ cục bộ của R3).
- **`st` (Stratum):** Tầng Stratum của NTP Server đích (`3` đối với R2, `2` đối với R3).
- **`reach`:** Giá trị bát phân `377` biểu thị 8 lần thăm dò NTP gần nhất đều thành công.

#### Kiểm tra dữ liệu NTP Server, Reference Clock và Stratum trên R3 *(Examining NTP Server, Reference Clock, and Stratum Data)*

```ios
R3# show ntp status
Clock is synchronized, stratum 2, reference is 127.127.1.1
nominal freq is 250.0000 Hz, actual freq is 250.0000 Hz, precision is 2**20
ntp uptime is 595300 (1/100 of seconds), resolution is 4000
reference time is E0F9174C.87277EBB (16:13:32.527 daylight Sat Aug 10 2019)
clock offset is 0.0000 msec, root delay is 0.00 msec
root dispersion is 0.33 msec, peer dispersion is 0.23 msec
loopfilter state is 'CTRL' (Normal Controlled Loop), drift is 0.000000000 s/s
system poll interval is 16, last update was 8 sec ago.

R3# show ntp associations
  address         ref clock       st   when   poll reach  delay  offset   disp
*~127.127.1.1     .LOCL.           1     15     16   377  0.000   0.000  0.232
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

- Khi dùng lệnh `ntp master 2`, R3 tự tham chiếu đồng hồ nội bộ của chính nó thông qua địa chỉ nội bộ đặc biệt **`127.127.1.1`** (`.LOCL.`, Stratum `1`), nhờ đó R3 trở thành **Stratum 2**.

---

### 3.4. Sử dụng NTP Server công cộng trên Internet & Cơ chế dự phòng *(Internet-based Stratum 1 NTP Server & Redundancy)*

#### Phân cấp Stratum khi dùng máy chủ Stratum 1 trên Internet (NIST)

```text
Stratum 1:    [ S1 ]    NTP Primary Servers (NIST)    [ S2 ]
                |   \                              /    |
                |    +-------( Internet )---------+     |
                v   /                              \    v
Stratum 2:    ( R1 )        NTP Client/Server        ( R2 )
                |  \ \                            / /  |
                v   \ \                          / /   v
Stratum 3:   (R101) (R102)       ...         (R198) (R199)
```

#### Cấu hình R1, R2 đồng bộ từ các máy chủ NIST Stratum 1

```ios
R1(config)# ntp server time-a-b.nist.gov
R1(config)# ntp server time-a-g.nist.gov
```

*(Lưu ý: Khi nhập tên miền thay cho IP, thiết bị cần có khả năng phân giải tên miền DNS để chuyển thành địa chỉ IP tương ứng).*

#### Bảo vệ mạng nội bộ khi mất kết nối Internet *(Protect Against Internet Failures)*

```ios
R1(config)# ntp server time-a-b.nist.gov
R1(config)# ntp server time-a-g.nist.gov
R1(config)# ntp master 7
```

**Tại sao lại đặt `ntp master 7`?**
- Khi Internet hoạt động bình thường, R1/R2 đồng bộ được với máy chủ NIST (Stratum 1) nên hoạt động ở **Stratum 2** (tốt hơn nhiều so với Stratum 7, nên `ntp master 7` không được sử dụng).
- Nếu đường truyền Internet bị đứt, R1/R2 mất kết nối tới NIST. Nhờ lệnh **`ntp master 7`**, R1/R2 vẫn duy trì trạng thái **synchronized** ở Stratum 7 dựa trên đồng hồ nội bộ và tiếp tục cấp giờ cho các thiết bị nội bộ (R101–R199).

---

### 3.5. Vấn đề sẵn sàng của IP cổng vật lý và giải pháp dùng Loopback *(Availability Issue of Physical Interface IP & Loopback Solution)*

#### Vấn đề khi trỏ NTP tới IP cổng vật lý của Server

```text
                  +---(Cloud)---(R2)---(Cloud)---(1)
                 /                                  \
|--(R1)---------+                                    (R4)---|
                 \                                  / NTP
                  +---(Cloud)---(R3)---(Cloud)---(2)  server
                                                     (3)
```

- Giả sử R4 là **NTP Server** có 2 cổng WAN `(1)` và `(2)` cùng cổng LAN `(3)`.
- Nếu R1 cấu hình `ntp server <IP của cổng (1)>`, khi đường truyền qua R2 hoặc cổng `(1)` bị đứt, R1 sẽ mất kết nối tới địa chỉ IP đó và không thể đồng bộ NTP — mặc dù đường đi qua R3 và cổng `(2)` tới R4 vẫn hoàn toàn thông suốt!

#### Giải pháp: Sử dụng giao diện Loopback và lệnh `ntp source`

```ios
! Configuration on R1, a client (trỏ tới IP Loopback của NTP Server)
R1(config)# ntp server 172.16.9.9

! Configuration on R2 for its server function (tạo Loopback làm nguồn NTP)
R2(config)# interface loopback 0
R2(config-if)# ip address 172.16.9.9 255.255.255.0
R2(config-if)# exit
R2(config)# ntp master 4
R2(config)# ntp source loopback 0

! Verification on router R2
R2# show interfaces loopback 0
Loopback0 is up, line protocol is up
  Hardware is Loopback
  Internet address is 172.16.9.9/24
! lines omitted for brevity
```

> **Điểm mấu chốt (`ntp source loopback 0`):**
> - Giao diện **Loopback** là giao diện ảo luôn ở trạng thái `up/up` chừng nào thiết bị còn hoạt động.
> - Lệnh **`ntp source loopback 0`** bắt buộc Router phản hồi gói tin NTP với **Source IP** là IP của `Loopback0` (`172.16.9.9`). Nếu thiếu lệnh này, Router có thể gửi gói tin trả lời bằng IP cổng vật lý đi ra, khiến NTP Client từ chối gói tin vì sai địa chỉ Server đã cấu hình.

---

## 4. Giao thức Khám phá Tầng 2: CDP và LLDP *(Layer 2 Discovery Protocols)*

### 4.1. Giao thức CDP *(Cisco Discovery Protocol)*

**CDP** là giao thức độc quyền của Cisco hoạt động ở **Tầng 2 (Data Link Layer)**, được bật mặc định trên các thiết bị Cisco để tự động thu thập thông tin về các thiết bị Cisco kết nối trực tiếp (láng giềng — **Neighbors**), ngay cả khi các thiết bị chưa cấu hình địa chỉ IP.

#### Các lệnh `show cdp` liệt kê thông tin láng giềng *(Commands That List Information About Neighbors)*

| Lệnh *(Command)* | Mô tả *(Description)* |
| :--- | :--- |
| `show cdp neighbors [type number]` | Liệt kê tóm tắt mỗi láng giềng trên **1 dòng** (hoặc chỉ láng giềng trên một cổng cụ thể nếu chỉ rõ interface). |
| `show cdp neighbors detail` | Liệt kê một khối thông tin đầy đủ (khoảng 15 dòng) cho **từng** thiết bị láng giềng (bao gồm địa chỉ IP, phiên bản IOS...). |
| `show cdp entry name` | Hiển thị thông tin chi tiết tương tự `show cdp neighbors detail`, nhưng **chỉ cho một láng giềng được chỉ định tên** (phân biệt chữ hoa/thường — *case sensitive*). |

#### Mô hình mạng mẫu dùng trong các ví dụ CDP & LLDP *(Small Network Used in CDP Examples)*

```text
         Cisco 2960XR Switches (WS-2960XR-24TS-I)
     +------+ Gi1/0/24              Gi1/0/21 +------+
     | SW1  |--------------------------------| SW2  |
     +------+                                +------+
    Gi1/0/1  Gi1/0/2                          Gi1/0/2
       |        |                                |
       |        |                                | Gi0/0/1
     [Fred]  [Barney]                          ( R1 )
  0200.1111.1111  0200.2222.2222       0200.5555.5555
                                       Cisco ISR1K Router
```

#### Ví dụ `show cdp neighbors` trên SW2 *(show cdp neighbors Command Examples: SW2)*

```ios
SW2# show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone,
                  D - Remote, C - CVTA, M - Two-port Mac Relay

Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW1              Gig 1/0/21        155             S I    WS-C2960X Gig 1/0/24
R1               Gig 1/0/2         131           R S I    C1111-8P  Gig 0/0/1

Total cdp entries displayed : 2
```

**Ý nghĩa các cột trong `show cdp neighbors`:**
- **Device ID:** Tên hostname của thiết bị láng giềng (`SW1`, `R1`).
- **Local Intrfce:** Cổng trên thiết bị **hiện tại (SW2)** đang kết nối tới láng giềng (`Gig 1/0/21`, `Gig 1/0/2`).
- **Holdtme:** Thời gian còn lại (giây) trước khi bản ghi CDP này bị xóa nếu không nhận thêm gói tin cập nhật (mặc định tối đa `180` giây).
- **Capability:** Chức năng của thiết bị láng giềng (`R` = Router, `S` = Switch, `I` = IGMP...).
- **Platform:** Mã phần cứng của láng giềng (`WS-C2960X`, `C1111-8P`).
- **Port ID:** Cổng bên phía **thiết bị láng giềng** (`Gig 1/0/24` trên SW1, `Gig 0/0/1` trên R1).

#### Ví dụ `show cdp neighbors detail` trên SW2 *(show cdp neighbors detail Command on SW2)*

```ios
SW2# show cdp neighbors detail
-------------------------
Device ID: SW1
Entry address(es):
  IP address: 1.1.1.1
Platform: cisco WS-C2960XR-24TS-I,  Capabilities: Switch IGMP
Interface: GigabitEthernet1/0/21,  Port ID (outgoing port): GigabitEthernet1/0/24
Holdtime : 144 sec

Version :
Cisco IOS Software, C2960X Software (C2960X-UNIVERSALK9-M), Version 15.2(6)E2, RELEASE SOFTWARE (fc4)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2018 by Cisco Systems, Inc.
Compiled Thu 13-Sep-18 03:43 by prod_rel_team

advertisement version: 2
Protocol Hello:  OUI=0x00000C, Protocol ID=0x0112; payload len=27, value=00000000FFFFFFFF01022501000000000000BCC4938BA180FF0000
VTP Management Domain: 'fred'
Native VLAN: 1
Duplex: full
Management address(es):
  IP address: 1.1.1.1

-------------------------
Device ID: R1
Entry address(es):
  IP address: 10.12.25.5
Platform: cisco C1111-8P,  Capabilities: Router Switch IGMP
Interface: GigabitEthernet1/0/2,  Port ID (outgoing port): GigabitEthernet0/0/1
Holdtime : 151 sec

Version :
Cisco IOS Software [Fuji], ISR Software (ARMV8EB_LINUX_IOSD-UNIVERSALK9_IAS-M), Version 16.8.1, RELEASE SOFTWARE (fc3)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2018 by Cisco Systems, Inc.
Compiled Tue 27-Mar-18 10:56 by mcpre

advertisement version: 2
VTP Management Domain: ''
Duplex: full
Management address(es):
  IP address: 10.12.25.5

Total cdp entries displayed : 2
```

> **Giá trị thực chiến của `show cdp neighbors detail`:** Lệnh này cho biết **IP Address** của thiết bị láng giềng (`1.1.1.1`, `10.12.25.5`), **Native VLAN**, chế độ **Duplex**, **VTP Domain**, và **phiên bản Cisco IOS** — cực kỳ hữu ích khi vẽ sơ đồ mạng hoặc tìm lỗi **Duplex Mismatch / Native VLAN Mismatch**.

#### Các lệnh kiểm tra hoạt động của CDP *(Commands Used to Verify CDP Operations)*

| Lệnh *(Command)* | Mô tả *(Description)* |
| :--- | :--- |
| `show cdp` | Cho biết CDP có đang bật toàn cục (**globally**) hay không, kèm giá trị **update timer** và **holdtime timer** mặc định. |
| `show cdp interface [type number]` | Cho biết CDP có đang bật trên từng cổng (hoặc một cổng cụ thể) hay không, cùng bộ đếm update và holdtime trên cổng đó. |
| `show cdp traffic` | Liệt kê thống kê toàn cục số lượng gói tin quảng bá CDP đã gửi và nhận, cũng như các bộ đếm lỗi. |

#### Ví dụ kết quả các lệnh kiểm tra CDP trên SW2 *(show cdp Commands That Show CDP Status)*

```ios
SW2# show cdp
Global CDP information:
        Sending CDP packets every 60 seconds
        Sending a holdtime value of 180 seconds
        Sending CDPv2 advertisements is enabled

SW2# show cdp interface GigabitEthernet1/0/2
GigabitEthernet1/0/2 is up, line protocol is up
  Encapsulation ARPA
  Sending CDP packets every 60 seconds
  Holdtime is 180 seconds

SW2# show cdp traffic
CDP counters :
        Total packets output: 304, Input: 305
        Hdr syntax: 0, Chksum error: 0, Encaps failed: 0
        No memory: 0, Invalid packet: 0,
        CDP version 1 advertisements output: 0, Input: 0
        CDP version 2 advertisements output: 304, Input: 305
```

- **Thông số mặc định của CDP:** Chu kỳ gửi (**Update/Advertisement Timer**) = **`60` giây**; Thời gian giữ (**Holdtime**) = **`180` giây**; Phiên bản mặc định = **CDPv2**.
- **Cấu hình tắt/bật CDP (tham khảo CCNA):**
  - Toàn cục: `no cdp run` / `cdp run`
  - Trên từng cổng: `no cdp enable` / `cdp enable` *(nên tắt CDP ở các cổng hướng ra mạng công cộng hoặc cổng nối tới PC người dùng cuối vì lý do bảo mật)*.

---

### 4.2. Giao thức LLDP *(Link Layer Discovery Protocol — IEEE 802.1AB)*

**LLDP** là giao thức khám phá Tầng 2 chuẩn mở (**IEEE 802.1AB** — không phụ thuộc nhà sản xuất / *vendor-neutral*), cho phép thiết bị Cisco trao đổi thông tin với thiết bị mạng của các hãng khác (Juniper, Aruba, HP, điện thoại IP, v.v.).

#### So sánh `show lldp neighbors` và `show cdp neighbors` trên SW2

```ios
SW2# show lldp neighbors
Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other

Device ID           Local Intf     Hold-time  Capability      Port ID
R1                  Gi1/0/2        120        R               Gi0/0/1
SW1                 Gi1/0/21       120        B               Gi1/0/24

Total entries displayed: 2

SW2# show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone,
                  D - Remote, C - CVTA, M - Two-port Mac Relay

Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW1              Gig 1/0/21        155             S I    WS-C2960X Gig 1/0/24
R1               Gig 1/0/2         131           R S I    C1111-8P  Gig 0/0/1
Total entries displayed: 2
```

**Điểm khác biệt đáng chú ý giữa LLDP và CDP:**
- Trong `show lldp neighbors`: Switch được ký hiệu là **`B` (Bridge)** thay vì `S` (Switch); trong LLDP, `S` là **Station** (máy trạm).
- `show lldp neighbors` **không có cột `Platform`**.
- **Hold-time** mặc định của LLDP là **`120` giây** (so với `180` giây của CDP).

#### Xem chi tiết một láng giềng với `show lldp entry` trên SW2 *(show lldp entry Command on SW2)*

```ios
SW2# show lldp entry R1

Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other
------------------------------------------------
Local Intf: Gi1/0/2
Chassis id: 70ea.1a9a.d300
Port id: Gi0/0/1
Port Description: GigabitEthernet0/0/1
System Name: R1

System Description:
Cisco IOS Software [Fuji], ISR Software (ARMV8EB_LINUX_IOSD-UNIVERSALK9_IAS-M), Version 16.8.1, RELEASE SOFTWARE (fc3)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2018 by Cisco Systems, Inc.
Compiled Tue 27-Mar-18 10:56 by mcpre

Time remaining: 100 seconds
System Capabilities: B,R
Enabled Capabilities: R
Management Addresses:
    IP: 10.12.25.5
Auto Negotiation - not supported
Physical media capabilities - not advertised
Media Attachment Unit type - not advertised
Vlan ID: - not advertised

Total entries displayed: 1
```

*(Ghi chú: Tiêu đề slide gốc ghi `show lldp entry r2`, trong khi nội dung ví dụ trên terminal của SW2 chạy lệnh `SW2# show lldp entry R1`)*

#### Bật/tắt LLDP toàn cục và trên từng cổng *(Enabling & Disabling LLDP)*

Khác với CDP (bật sẵn mặc định), **LLDP thường tắt mặc định** trên thiết bị Cisco IOS và hỗ trợ điều khiển riêng biệt hai chiều **gửi (`transmit`)** và **nhận (`receive`)** trên từng cổng:

**Cách 1: Bật LLDP trên toàn bộ các cổng, tắt trên một vài cổng** *(Enabling LLDP on All Ports, Disabling on a Few Ports)*

```ios
SW2(config)# lldp run                      ! Bật LLDP toàn cục (bật cả Tx & Rx trên mọi cổng)
!
SW2(config)# interface gigabitEthernet1/0/17
SW2(config-if)# no lldp transmit           ! Tắt chiều gửi gói tin LLDP
SW2(config-if)# no lldp receive            ! Tắt chiều nhận gói tin LLDP
!
SW2(config)# interface gigabitEthernet1/0/18
SW2(config-if)# no lldp receive            ! Chỉ tắt chiều nhận (vẫn gửi LLDP ra ngoài)
```

**Cách 2: Chỉ bật LLDP trên một số cổng giới hạn, giữ tắt trên đa số cổng** *(Enabling LLDP on Limited Ports, Leaving Disabled on Most)*

```ios
SW2(config)# interface gigabitEthernet1/0/19
SW2(config-if)# lldp transmit              ! Bật chiều gửi LLDP trên cổng 1/0/19
SW2(config-if)# lldp receive               ! Bật chiều nhận LLDP trên cổng 1/0/19
!
SW2(config)# interface gigabitEthernet1/0/20
SW2(config-if)# lldp receive               ! Chỉ bật chiều nhận LLDP trên cổng 1/0/20
```

> **Mẹo nhớ nhanh:** LLDP tách riêng `lldp transmit` (gửi quảng bá thông tin của mình đi) và `lldp receive` (lắng nghe thông tin từ láng giềng), còn CDP chỉ dùng một lệnh chung `cdp enable` cho cả hai chiều.

#### Kiểm tra trạng thái và lưu lượng LLDP *(show lldp Commands That Show LLDP Status)*

```ios
SW2# show lldp
Global LLDP Information:
    Status: ACTIVE
    LLDP advertisements are sent every 30 seconds
    LLDP hold time advertised is 120 seconds
    LLDP interface reinitialisation delay is 2 seconds

SW2# show lldp interface g1/0/2
GigabitEthernet1/0/2:
    Tx: enabled
    Rx: enabled
    Tx state: IDLE
    Rx state: WAIT FOR FRAME

SW2# show lldp traffic
LLDP traffic statistics:
    Total frames out: 259
    Total entries aged: 0
    Total frames in: 257
    Total frames received in error: 0
    Total frames discarded: 0
    Total TLVs discarded: 0
    Total TLVs unrecognized: 0
```

#### Bảng so sánh nhanh CDP vs. LLDP cho kỳ thi CCNA

| Tiêu chí | CDP *(Cisco Discovery Protocol)* | LLDP *(Link Layer Discovery Protocol)* |
| :--- | :--- | :--- |
| **Chuẩn** | Độc quyền của Cisco (*Cisco-proprietary*) | Chuẩn mở **IEEE 802.1AB** (*Vendor-neutral*) |
| **Trạng thái mặc định** | **Bật** (*Enabled*) trên thiết bị Cisco | **Tắt** (*Disabled*) trên nhiều thiết bị Cisco |
| **Chu kỳ gửi (Update Timer)** | `60` giây | `30` giây |
| **Thời gian giữ (Holdtime)** | `180` giây | `120` giây |
| **Độ trễ khởi tạo lại (Reinit Delay)** | Không có | `2` giây |
| **Lệnh bật/tắt toàn cục** | `cdp run` / `no cdp run` | `lldp run` / `no lldp run` |
| **Lệnh bật/tắt theo cổng** | `cdp enable` / `no cdp enable` | `lldp transmit`, `lldp receive` (và `no ...`) |

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ tiếng Anh (English Term) | Nghĩa / Giải thích tiếng Việt |
| :--- | :--- |
| **Syslog** | Giao thức chuẩn dùng để gửi và lưu trữ thông điệp nhật ký hệ thống (qua UDP cổng 514). |
| **Severity Level (0–7)** | Mức độ nghiêm trọng của thông điệp Syslog, từ 0 (nghiêm trọng nhất) đến 7 (Debug). |
| **Logging Console** | Tính năng xuất thông điệp log trực tiếp ra cổng Console vật lý. |
| **Logging Monitor / Terminal Monitor** | Tính năng hiển thị thông điệp log theo thời gian thực trên phiên kết nối VTY (Telnet/SSH). |
| **Logging Buffered** | Tính năng lưu trữ thông điệp log cục bộ trong bộ nhớ RAM của thiết bị (xem qua `show logging`). |
| **Logging Trap** | Lệnh thiết lập mức độ nghiêm trọng (Severity Level) của log được phép gửi tới Syslog Server. |
| **Sequence Numbers** | Số thứ tự tăng dần gắn ở đầu mỗi dòng thông điệp log (`service sequence-numbers`). |
| **NTP (Network Time Protocol)** | Giao thức đồng bộ đồng hồ hệ thống giữa các thiết bị mạng qua UDP cổng 123. |
| **Stratum** | Thứ bậc phân tầng (1–15) thể hiện khoảng cách từ thiết bị tới nguồn đồng hồ tham chiếu gốc (Stratum 0). |
| **NTP Master** | Thiết bị cấu hình lấy đồng hồ nội bộ (`127.127.1.1`) làm nguồn tham chiếu NTP cho các thiết bị khác. |
| **NTP Associations** | Danh sách các thiết bị NTP Server/Peer đang được cấu hình và trạng thái đồng bộ tương ứng. |
| **CDP (Cisco Discovery Protocol)** | Giao thức khám phá thiết bị láng giềng Tầng 2 độc quyền của Cisco (update 60s, holdtime 180s). |
| **LLDP (Link Layer Discovery Protocol)** | Giao thức khám phá thiết bị láng giềng Tầng 2 chuẩn mở IEEE 802.1AB (update 30s, holdtime 120s). |
| **TLV (Type-Length-Value)** | Cấu trúc trường dữ liệu linh hoạt dùng trong gói tin CDP/LLDP để mang thông tin thiết bị. |
| **Holdtime** | Khoảng thời gian tối đa thiết bị lưu giữ thông tin láng giềng trước khi xóa nếu không nhận được gói cập nhật mới. |

---

[← Quay lại Mục lục](../README.md)
