# Chapter 02: Basic IPv4 Access Control Lists *(Danh sách kiểm soát truy cập IPv4 cơ bản)*

> **Tài liệu ôn thi CCNA 200-301 (Volume 2)** — Trình bày song ngữ Anh – Việt, đầy đủ nội dung 22 slide, sơ đồ luồng gói tin, bảng đối chiếu, lệnh Cisco IOS CLI và bài tập thực hành tính **Wildcard Mask**.

---

## 1. Mục tiêu chương học *(Objectives)*

* **Configure and verify access control lists:** Cấu hình và kiểm tra hoạt động của **Access Control List (ACL)** *(danh sách kiểm soát truy cập)* trên router Cisco IOS.

---

## 2. Khái niệm cơ bản về IPv4 ACL *(IPv4 Access Control List Basics)*

* **IPv4 access control lists** cung cấp cho kỹ sư mạng một phương thức để nhận diện và phân loại các loại gói tin (**packet**) khác nhau.
* Cấu hình **ACL** liệt kê các giá trị trường dữ liệu mà router có thể đọc được trong các **header** của giao thức **IP**, **ICMP**, **TCP**, **UDP** (và các giao thức khác).
* **IPv4 ACLs** thực hiện nhiều chức năng trên router Cisco, bao gồm lọc gói tin (**packet filtering**) và phân loại lưu lượng cho chất lượng dịch vụ **QoS (Quality of Service)**.

---

## 3. Vị trí lọc gói tin trên mạng *(Locations to Filter Packets)*

Xét mô hình mạng trong bài học: lưu lượng đi từ **Host A** và **Host B** hướng tới **Server S1** (và mạng có thêm **Server S2** gắn vào cổng `F0/1` của `R2`).

```text
[A]--+                                        +--[S1]
     |-->(F0/0)[R1](S0/0/0)-->(S0/0/1)[R2](F0/0)
[B]--+     ^           ^          ^     |    ^
          (1)         (2)        (3)  (F0/1)(4)
                                        |
                                       [S2]
```

**Giải thích 4 vị trí (Interface & Direction) có thể đặt ACL dọc đường đi từ A, B tới S1:**

1. **Vị trí (1) — `R1` cổng `F0/0`, chiều vào (`in`):** Lọc gói tin ngay khi vừa rời mạng LAN chứa A và B đi vào `R1` (ảnh hưởng tới mọi đích đến, kể cả `S1` lẫn `S2`).
2. **Vị trí (2) — `R1` cổng `S0/0/0`, chiều ra (`out`):** Lọc gói tin sau khi `R1` đã định tuyến và chuẩn bị đẩy qua đường WAN sang `R2`.
3. **Vị trí (3) — `R2` cổng `S0/0/1`, chiều vào (`in`):** Lọc gói tin khi đi từ đường WAN vào `R2` (cũng ảnh hưởng tới cả lưu lượng tới `S1` và `S2`).
4. **Vị trí (4) — `R2` cổng `F0/0`, chiều ra (`out`):** Lọc gói tin ngay trước khi đi ra mạng LAN chứa `S1` (không ảnh hưởng tới lưu lượng đi tới `S2` qua `F0/1`).

---

## 4. Logic so khớp lệnh ACL qua mã giả *(Pseudocode to Demonstrate ACL Command-Matching Logic)*

Trước khi viết cú pháp Cisco IOS thực tế, xét cơ chế hoạt động bằng mã giả (**Pseudocode**) trên `R2` (cổng `S0/0/1` chiều vào) khi nhận gói tin từ **Host A** (`10.1.1.1`) và **Host B** (`10.1.1.2`) gửi tới **Server S1**:

```text
10.1.1.1 [A]--+
(S_IP=10.1.1.1)|--(F0/0)[R1](S0/0/0)-->(S0/0/1)[R2](F0/0)--[S1]
10.1.1.2 [B]--+                          |
(S_IP=10.1.1.2)                +---------v---------+
                               | 1) S_IP=10.1.1.1  |
                               |    -> Allow       |
                               | 2) S_IP=10.1.1.2  |
                               |    -> Discard     |
                               +-------------------+
```

* Khi gói tin từ A (`S_IP = 10.1.1.1`) đi vào `R2` tại `S0/0/1`, router kiểm tra dòng `1) If S_IP = 10.1.1.1, Allow` → khớp và cho phép đi tiếp (**Allow / Permit**).
* Khi gói tin từ B (`S_IP = 10.1.1.2`) đi vào `R2` tại `S0/0/1`, router kiểm tra dòng `1)` không khớp, xuống dòng `2) If S_IP = 10.1.1.2, Discard` → khớp và loại bỏ gói tin (**Discard / Deny**).

---

## 5. So sánh các loại IP ACL *(Comparisons of IP ACL Types)*

Trong Cisco IOS, **IP ACL** được phân loại theo 2 trục: **phạm vi tiêu chí so khớp** (*Standard* vs *Extended*) và **cách đặt định danh & cấu hình** (*Numbered* vs *Named*).

```text
+-----------------+-----------------+-----------------------+
| Standard        | Standard        | Standard: Matching    |
| Numbered        | Named           | - Source IP           |
+-----------------+-----------------+-----------------------+
| Extended        | Extended        | Extended: Matching    |
| Numbered        | Named           | - Source & Dest. IP   |
|                 |                 | - Source & Dest. Port |
|                 |                 | - Others              |
+-----------------+-----------------+-----------------------+
| Numbered:       | Named:          |
| - ID w/ Number  | - ID w/ Name    |
| - Global Cmds   | - Subcommands   |
+-----------------+-----------------+
```

| Tiêu chí *(Criteria)* | Standard ACL *(ACL chuẩn)* | Extended ACL *(ACL mở rộng)* |
| :--- | :--- | :--- |
| **Tiêu chí so khớp *(Matching)*** | Chỉ kiểm tra **Source IP** *(Địa chỉ IP nguồn)* | Kiểm tra **Source & Dest. IP** *(IP nguồn & đích)*, **Source & Dest. Port** *(cổng nguồn & đích)*, **Others** *(giao thức, cờ TCP, ICMP...)* |
| **Định danh kiểu số *(Numbered)*** | **ID with Number** *(Đặt tên bằng số, vd: 1–99, 1300–1999)* — dùng **Global Commands** *(lệnh ở chế độ cấu hình toàn cục)* | **ID with Number** *(Đặt tên bằng số, vd: 100–199, 2000–2699)* — dùng **Global Commands** |
| **Định danh kiểu tên *(Named)*** | **ID with Name** *(Đặt tên bằng chuỗi ký tự)* — cấu hình bằng **Subcommands** *(lệnh con trong chế độ ACL)* | **ID with Name** *(Đặt tên bằng chuỗi ký tự)* — cấu hình bằng **Subcommands** |

---

## 6. Quy trình xử lý danh sách ACL *(List Processing with IP ACLs)*

### 6.1. Bối cảnh minh họa *(Backdrop for Discussion)*

Mở rộng mô hình thêm **Host C** (`10.3.3.3`) kết nối vào `F0/1` của `R1`. Trên `R2` áp dụng **ACL 1** (dạng mã giả) tại cổng `S0/0/1` chiều vào:

```text
10.1.1.1 [A]--+
              |--(F0/0)[R1](S0/0/0)-->(S0/0/1)[R2](F0/0)--[S1]
10.1.1.2 [B]--+          |
                       (F0/1)
                         |
                10.3.3.3 [C]
```

**ACL 1 Pseudocode:**
```text
If Source = 10.1.1.1  Permit
If Source = 10.1.1.x  Deny
If Source = 10.x.x.x  Permit
```

### 6.2. Cơ chế khớp dòng đầu tiên *(First-Match / Top-Down Logic)*

Router luôn kiểm tra từng dòng **ACE (Access Control Entry)** từ trên xuống dưới theo thứ tự cấu hình. Ngay khi gặp **dòng đầu tiên khớp**, router thực thi hành động (`Permit` hoặc `Deny`) và **dừng kiểm tra** các dòng còn lại bên dưới.

```text
Host A (S_IP=10.1.1.1) -> [✓] If Source = 10.1.1.1 Permit
                              If Source = 10.1.1.x Deny
                              If Source = 10.x.x.x Permit

Host B (S_IP=10.1.1.2) -> [⊘] If Source = 10.1.1.1 Permit
                          [✓] If Source = 10.1.1.x Deny
                              If Source = 10.x.x.x Permit

Host C (S_IP=10.3.3.3) -> [⊘] If Source = 10.1.1.1 Permit
                          [⊘] If Source = 10.1.1.x Deny
                          [✓] If Source = 10.x.x.x Permit
```

**Chú thích *(Legend)*:**
* `S_IP`: **Source IP Address** *(Địa chỉ IP nguồn)*.
* `[✓]`: **Examined and matched** *(Đã kiểm tra và khớp — dừng duyệt ACL tại đây)*.
* `[⊘]`: **Examined and not matched** *(Đã kiểm tra nhưng không khớp — chuyển xuống dòng tiếp theo)*.
* Các dòng không có ký hiệu bên dưới dòng `[✓]` **không được router kiểm tra tới**.

---

## 7. Mặt nạ Wildcard *(Wildcard Masks — WC Masks)*

### 7.1. Logic của Wildcard Mask `0.0.0.255`, `0.0.255.255` và `0.255.255.255`

Khác với Subnet Mask, trong **Wildcard Mask (WC Mask)**:
* Bit `0` *(octet `0`)* = **Phải khớp chính xác** (*Must match*).
* Bit `1` *(octet `255`)* = **Bỏ qua, không cần kiểm tra** (**255 = Ignore**).

```text
(1) 10.1.2.[0]     (2) 10.1.[0].[0]     (3) 10.[0].[0].[0]
    10.1.2.[1]         10.1.[4].[5]         10.[2].[3].[4]
            ^                ^   ^              ^   ^   ^
     0.0.0.255          0.0.255.255          0.255.255.255
                   (255 = Ignore / Bỏ qua)
```

* **(1) `0.0.0.255`:** 3 octet đầu phải khớp (`10.1.2`), octet thứ 4 bị bỏ qua (`0` và `1` đều khớp).
* **(2) `0.0.255.255`:** 2 octet đầu phải khớp (`10.1`), 2 octet cuối bị bỏ qua (`0.0` và `4.5` đều khớp).
* **(3) `0.255.255.255`:** Octet đầu phải khớp (`10`), 3 octet cuối bị bỏ qua (`0.0.0` và `2.3.4` đều khớp).

### 7.2. Chuyển mã giả thành cú pháp ACL chuẩn Cisco IOS *(Syntactically Correct ACL)*

Thay thế đoạn mã giả của **ACL 1** (cho mạng có `Host A 10.1.1.1`, `Host B 10.1.1.2`, `Host C 10.3.3.3`) bằng các lệnh Cisco IOS chuẩn xác:

```ios
access-list 1 permit 10.1.1.1
access-list 1 deny 10.1.1.0 0.0.0.255
access-list 1 permit 10.0.0.0 0.255.255.255
```

* `access-list 1 permit 10.1.1.1`: Không ghi wildcard mask nghĩa là mặc định `0.0.0.0` (chỉ khớp duy nhất host `10.1.1.1`).
* `access-list 1 deny 10.1.1.0 0.0.0.255`: Chặn toàn bộ dải `10.1.1.x` còn lại (bao gồm `10.1.1.2`).
* `access-list 1 permit 10.0.0.0 0.255.255.255`: Cho phép phần còn lại của mạng `10.x.x.x` (bao gồm `10.3.3.3`).

### 7.3. Tính Wildcard Mask ở mức nhị phân *(Binary Wildcard Mask Example)*

Đối với một subnet bất kỳ, ví dụ **`172.16.8.0 255.255.252.0`**, dùng **Subnet ID** (`172.16.8.0`) làm tham số địa chỉ trong lệnh ACL và lấy `255.255.255.255` trừ đi Subnet Mask để tìm **Wildcard Mask**:

```text
  255.255.255.255
- 255.255.252.0
-----------------
    0.  0.  3.255
```

→ Lệnh tương ứng sẽ khớp với subnet này là: `172.16.8.0 0.0.3.255`.

### 7.4. Khớp mọi địa chỉ và câu lệnh ngầm định *(Matching Any/All Addresses & Implicit Deny)*

* Có thể dùng từ khóa **`any`** (tương đương `0.0.0.0 255.255.255.255`) trong một câu lệnh ACL để khớp **tất cả các gói tin** đi tới vị trí đó trong ACL.
  * Ví dụ: `access-list 1 permit any`
* **Quy tắc vàng CCNA:** Tất cả các Cisco IP ACL đều kết thúc bằng một câu lệnh ẩn **`implicit deny any`** *(chặn ngầm định mọi gói tin không khớp bất kỳ dòng nào phía trên)*.

---

## 8. Triển khai Standard IP ACL *(Implementing Standard IP ACLs)*

Quy trình 3 bước triển khai **Standard IP ACL** trên router Cisco:

1. **Step 1 — Hoạch định vị trí và chiều áp dụng:** Xác định **interface** (cổng) và **direction** (`in` hoặc `out`) phù hợp nhất để đặt ACL *(lưu ý nguyên tắc chuẩn: Standard ACL nên đặt **càng gần đích càng tốt** vì chỉ lọc theo IP nguồn)*.
2. **Step 2 — Tạo ACL ở chế độ cấu hình toàn cục:** Cấu hình một hoặc nhiều lệnh `access-list` trong chế độ **global configuration** để định nghĩa danh sách ACL.
3. **Step 3 — Kích hoạt ACL trên interface:** Gắn ACL vào cổng router đã chọn theo đúng chiều bằng lệnh con trong interface:
   `ip access-group <number> {in | out}`

---

## 9. Ví dụ cấu hình & kiểm tra Standard Numbered ACL *(Examples & Verification)*

### 9.1. Ví dụ 1: Cấu hình ACL 1 trên R2 *(Standard Numbered ACL Example 1 Configuration)*

```ios
R2# configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)# access-list 1 permit 10.1.1.1
R2(config)# access-list 1 deny 10.1.1.0 0.0.0.255
R2(config)# access-list 1 permit 10.0.0.0 0.255.255.255
R2(config)# interface S0/0/1
R2(config-if)# ip access-group 1 in
R2(config-if)# ^Z
R2# show running-config
! Lines omitted for brevity

access-list 1 permit 10.1.1.1
access-list 1 deny 10.1.1.0 0.0.0.255
access-list 1 permit 10.0.0.0 0.255.255.255
```

* `ip access-group 1 in`: Áp dụng **ACL 1** cho các gói tin đi **vào** (`in`) cổng `S0/0/1`.

### 9.2. Các lệnh `show` kiểm tra ACL trên R2 *(ACL `show` Commands on R2)*

```ios
R2# show ip access-lists
Standard IP access list 1
    10 permit 10.1.1.1 (107 matches)
    20 deny   10.1.1.0, wildcard bits 0.0.0.255 (4 matches)
    30 permit 10.0.0.0, wildcard bits 0.255.255.255 (10 matches)
R2# show access-lists
Standard IP access list 1
    10 permit 10.1.1.1 (107 matches)
    20 deny   10.1.1.0, wildcard bits 0.0.0.255 (4 matches)
    30 permit 10.0.0.0, wildcard bits 0.255.255.255 (10 matches)
R2# show ip interface s0/0/1
Serial0/0/1 is up, line protocol is up
  Internet address is 10.1.2.2/24
  Broadcast address is 255.255.255.255
  Address determined by setup command
  MTU is 1500 bytes
  Helper address is not set
  Directed broadcast forwarding is disabled
  Multicast reserved groups joined: 224.0.0.9
  Outgoing access list is not set
  Inbound  access list is 1
! Lines omitted for brevity
```

**Điểm cần chú ý khi đọc output:**
* `show ip access-lists` và `show access-lists` đều hiển thị số thứ tự dòng (**sequence number**: `10`, `20`, `30`) và bộ đếm số lần khớp (**matches**, vd: `107 matches`, `4 matches`, `10 matches`).
* `show ip interface s0/0/1` xác nhận cổng nào đang bật ACL và theo chiều nào: `Inbound access list is 1`, `Outgoing access list is not set`.

### 9.3. Ví dụ 2: Tạo Log thông báo thống kê ACL *(Example 2 & Creating Log Messages)*

Mô hình cho Ví dụ 2 bổ sung địa chỉ đầy đủ cho các server đích:

```text
10.1.1.1/24 [A]--+                             +--[S1] 10.2.2.1
                 |--(F0/0)[R1](S0/0/0)--(S0/0/1)[R2](F0/0)
10.1.1.2/24 [B]--+          |                  +--[S2] 10.2.2.2
                          (F0/1)
                            |
                   10.3.3.3 [C]
```

Cấu hình ghi chú (**`remark`**) và ghi nhật ký (**`log`**) trên `R1` cho lưu lượng từ `S1` (`10.2.2.1`) trả về subnet của Host A qua chiều ra (`out`) của cổng `F0/0`:

```ios
R1# show running-config
! lines removed for brevity
access-list 2 remark This ACL permits server S1 traffic to host A's subnet
access-list 2 permit 10.2.2.1 log
!
interface F0/0
 ip access-group 2 out

R1#
Feb  4 18:30:24.082: %SEC-6-IPACCESSLOGNP: list 2 permitted 0 10.2.2.1 -> 10.1.1.1, 1 packet
```

* `remark ...`: Thêm dòng mô tả cho ACL (không ảnh hưởng đến việc lọc gói tin).
* `log`: Khi có gói tin khớp dòng lệnh này, router sinh ra bản tin syslog `%SEC-6-IPACCESSLOGNP` hiển thị ACL số mấy (`list 2`), hành động (`permitted`), IP nguồn → IP đích (`10.2.2.1 -> 10.1.1.1`) và số gói tin (`1 packet`).

---

## 10. Kiểm tra đúng Interface và Chiều áp dụng *(Checking Interface and Direction)*

Một lỗi rất phổ biến khi triển khai **Standard ACL** là đặt nhầm chiều hoặc nhầm cổng khiến điều kiện **Source IP** không bao giờ khớp như mong muốn.

```text
10.1.1.1 [A]--+
              |-(F0/0)[R1](S0/0/0)==>(S0/0/1)[R2]<==(F0/0)-[S1]
10.1.1.2 [B]--+          |                ^              ^
                       (F0/1)             |              |
                         |          Can Match      Cannot Match
                10.3.3.3 [C]        10.1.1.1         10.1.1.1
```

**ACL 1 đang xét:**
```ios
access-list 1 permit 10.1.1.1
access-list 1 deny 10.1.1.0 0.0.0.255
access-list 1 permit 10.0.0.0 0.255.255.255
```

* **Tại `R2` cổng `S0/0/1` chiều vào (`in`):** Gói tin từ A đi vào `R2` có **Source IP = `10.1.1.1`** → **Có thể khớp (`Can Match 10.1.1.1`)**.
* **Tại `R2` cổng `F0/0` chiều vào (`in`):** Gói tin đi vào từ hướng `S1` mang **Source IP của `S1`** (ví dụ `10.2.2.1`), **không bao giờ** có Source IP là `10.1.1.1` → **Không thể khớp (`Cannot Match 10.1.1.1`)** *(nếu muốn lọc gói tin từ A đi tới `S1` tại `F0/0`, phải đặt chiều **`out`**, không phải `in`)*.

---

## 11. Thực hành viết Standard ACL một dòng *(Building One-Line Standard ACLs: Practice)*

Bảng bài tập viết lệnh **Standard ACL** một dòng (ví dụ dùng ACL số `1` với hành động `permit`) khớp với từng tiêu chí sau:

| Bài *(Problem)* | Tiêu chí trên Slide *(Criteria)* | Ý nghĩa tiếng Việt |
| :---: | :--- | :--- |
| **1** | `Packets from 172.16.5.4` | Các gói tin từ host `172.16.5.4` |
| **2** | `Packets from hosts with 192.168.6 as the first three octets` | Các gói tin từ các host có 3 octet đầu là `192.168.6` |
| **3** | `Packets from hosts with 192.168 as the first two octets` | Các gói tin từ các host có 2 octet đầu là `192.168` |
| **4** | `Packets from any host` | Các gói tin từ bất kỳ host nào |
| **5** | `Packets from subnet 10.1.200.0/21` | Các gói tin từ subnet `10.1.200.0/21` |
| **6** | `Packets from subnet 10.1.200.0/27` | Các gói tin từ subnet `10.1.200.0/27` |
| **7** | `Packets from subnet 172.20.112.0/23` | Các gói tin từ subnet `172.20.112.0/23` |
| **8** | `Packets from subnet 172.20.112.0/26` | Các gói tin từ subnet `172.20.112.0/26` |
| **9** | `Packets from subnet 192.168.9.64/28` | Các gói tin từ subnet `192.168.9.64/28` |
| **10** | `Packets from subnet 192.168.9.64/30` | Các gói tin từ subnet `192.168.9.64/30` |

<details>
<summary><strong>Xem đáp án tham khảo & cách tính Wildcard Mask (Nhấn để mở)</strong></summary>

1. `access-list 1 permit 172.16.5.4` *(hoặc `host 172.16.5.4`)*
2. `access-list 1 permit 192.168.6.0 0.0.0.255`
3. `access-list 1 permit 192.168.0.0 0.0.255.255`
4. `access-list 1 permit any`
5. `/21` = `255.255.248.0` → WC = `0.0.7.255` → `access-list 1 permit 10.1.200.0 0.0.7.255`
6. `/27` = `255.255.255.224` → WC = `0.0.0.31` → `access-list 1 permit 10.1.200.0 0.0.0.31`
7. `/23` = `255.255.254.0` → WC = `0.0.1.255` → `access-list 1 permit 172.20.112.0 0.0.1.255`
8. `/26` = `255.255.255.192` → WC = `0.0.0.63` → `access-list 1 permit 172.20.112.0 0.0.0.63`
9. `/28` = `255.255.255.240` → WC = `0.0.0.15` → `access-list 1 permit 192.168.9.64 0.0.0.15`
10. `/30` = `255.255.255.252` → WC = `0.0.0.3` → `access-list 1 permit 192.168.9.64 0.0.0.3`

</details>

---

## 12. Dịch ngược từ ACL sang dải địa chỉ IP *(Reverse Engineering from ACL to Address Range)*

### 12.1. Quy tắc cộng Wildcard Mask

Với câu lệnh **`access-list 1 permit 172.16.200.0 0.0.7.255`**:
* Đầu dưới (**low end**) của dải địa chỉ là **`172.16.200.0`**.
* Để tìm đầu trên (**high end**) của dải địa chỉ, cộng giá trị này với **Wildcard Mask**:

```text
  172.16.200.0
+   0. 0.  7.255
----------------
  172.16.207.255
```

→ Dải IP khớp với lệnh trên là **`172.16.200.0 – 172.16.207.255`**.

### 12.2. Bài tập tìm dải IP khớp với các ACL có sẵn *(Finding IP Addresses/Ranges Matching by Existing ACLs)*

| Bài *(Problem)* | Câu lệnh ACL trên Slide *(Criteria)* |
| :---: | :--- |
| **1** | `access-list 1 permit 10.7.6.5` |
| **2** | `access-list 2 permit 192.168.4.0 0.0.0.127` |
| **3** | `access-list 3 permit 192.168.6.0 0.0.0.31` |
| **4** | `access-list 4 permit 172.30.96.0 0.0.3.255` |
| **5** | `access-list 5 permit 172.30.96.0 0.0.0.63` |
| **6** | `access-list 6 permit 10.1.192.0 0.0.0.31` |
| **7** | `access-list 7 permit 10.1.192.0 0.0.1.255` |
| **8** | `access-list 8 permit 10.1.192.0 0.0.63.255` |

<details>
<summary><strong>Xem đáp án dải IP khớp (Nhấn để mở)</strong></summary>

1. `10.7.6.5` *(chỉ 1 địa chỉ IP duy nhất)*
2. `192.168.4.0` – `192.168.4.127`
3. `192.168.6.0` – `192.168.6.31`
4. `172.30.96.0` – `172.30.99.255`
5. `172.30.96.0` – `172.30.96.63`
6. `10.1.192.0` – `10.1.192.31`
7. `10.1.192.0` – `10.1.193.255`
8. `10.1.192.0` – `10.1.255.255`

</details>

---

## 13. Cisco IOS tự động chỉnh trường địa chỉ trong lệnh `access-list` *(IOS Changing the Address Field)*

Khi người quản trị nhập một địa chỉ IP có các bit không khớp với phần bit `0` trong wildcard mask (tức là các octet/bit ứng với `255` / `1` trong wildcard lại khác `0`), **Cisco IOS sẽ tự động chuyển các bit "bỏ qua" đó về `0`** khi lưu cấu hình:

```ios
R2# configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)# access-list 21 permit 10.1.1.1 0.0.255.255
R2(config)# ^Z
R2#
R2# show ip access-lists
Standard IP access list 21
    10 permit 10.1.0.0, wildcard bits 0.0.255.255
```

**Giải thích:** Người dùng gõ `10.1.1.1 0.0.255.255`, nhưng vì 2 octet cuối có wildcard là `255.255` (bỏ qua), IOS tự động đưa 2 octet cuối của địa chỉ thành `.0.0`, lưu thành **`10.1.0.0, wildcard bits 0.0.255.255`**.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ tiếng Anh *(English)* | Giải thích tiếng Việt *(Vietnamese)* |
| :--- | :--- |
| **Access Control List (ACL)** | Danh sách kiểm soát truy cập dùng để phân loại và lọc gói tin trên router. |
| **Standard IP ACL** | ACL chuẩn, chỉ kiểm tra duy nhất địa chỉ **Source IP** (IP nguồn). |
| **Extended IP ACL** | ACL mở rộng, kiểm tra Source/Dest IP, Source/Dest Port và các trường giao thức khác. |
| **Numbered ACL / Named ACL** | ACL định danh bằng số (cấu hình global) và ACL định danh bằng tên (cấu hình subcommand). |
| **First-Match Logic** | Cơ chế duyệt ACL từ trên xuống dưới và dừng ngay tại dòng đầu tiên khớp gói tin. |
| **Wildcard Mask (WC Mask)** | Mặt nạ định nghĩa bit cần so khớp (`0` = phải khớp, `1` / `255` = bỏ qua). |
| **Implicit Deny Any** | Câu lệnh chặn tất cả (`deny any`) mặc định ẩn ở cuối mọi Cisco IP ACL. |
| **`any` Keyword** | Từ khóa viết tắt khớp mọi địa chỉ IP (tương đương `0.0.0.0 255.255.255.255`). |
| **`ip access-group {in \| out}`** | Lệnh gắn ACL vào một interface của router theo chiều vào (`in`) hoặc chiều ra (`out`). |
| **`remark` / `log` Keyword** | `remark` thêm chú thích vào ACL; `log` kích hoạt tạo bản tin syslog khi có gói tin khớp ACE. |
| **Packet Filtering** | Chức năng cho phép (`permit`) hoặc loại bỏ (`deny`) gói tin đi qua router dựa trên ACL. |

---

[← Quay lại Mục lục](../README.md)
