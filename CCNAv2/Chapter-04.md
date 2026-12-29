# Chapter 04: Security Architectures *(Kiến trúc Bảo mật)*

> **Nguồn tài liệu:** CCNA 200-301, Volume 2 — Chapter 4 *(Slide 1–15)*  
> **Định dạng:** Song ngữ Anh – Việt, tối ưu cho điện thoại và GitHub.

---

## 1. Mục tiêu bài học (Objectives)

*Slide 2* — Sau khi hoàn thành chương này, người học nắm được các nội dung cốt lõi sau:

- **Định nghĩa các khái niệm bảo mật trọng tâm** (*Define key security concepts*): mối đe dọa (**Threats**), lỗ hổng (**Vulnerabilities**), hành vi khai thác (**Exploits**) và các kỹ thuật giảm thiểu rủi ro (**Mitigation Techniques**).
- **Mô tả các thành phần của chương trình bảo mật** (*Describe security program elements*): nâng cao nhận thức người dùng (**User Awareness**), đào tạo (**Training**) và kiểm soát truy cập vật lý (**Physical Access Control**).
- **Mô tả các yếu tố trong chính sách mật khẩu bảo mật** (*Describe security password policies elements*): quản lý (**Management**), độ phức tạp (**Complexity**) và các phương thức thay thế mật khẩu (**Password Alternatives**) như xác thực đa yếu tố (**Multifactor Authentication**), chứng chỉ số (**Certificates**) và sinh trắc học (**Biometrics**).
- **Phân biệt các khái niệm trong AAA** (*Differentiate authentication, authorization, and accounting concepts*): xác thực (**Authentication**), cấp quyền (**Authorization**) và ghi nhật ký/giám sát (**Accounting**).

---

## 2. Sự dịch chuyển ranh giới mạng doanh nghiệp (Enterprise Network Boundary)

### 2.1. Ví dụ về Hệ thống Đóng của Doanh nghiệp (*Example of an Enterprise Closed System*)

*Slide 3* — Trong mô hình truyền thống, mạng doanh nghiệp vận hành như một **hệ thống đóng (Closed System)**: toàn bộ người dùng (**Users**), hạ tầng mạng (**Network**) và máy chủ (**Servers**) đều nằm gọn bên trong ranh giới vật lý và logic của tổ chức.

```text
+----------------------- Enterprise -----------------------+
|                                                          |
|   [User PC] ---\                                         |
|                 \    +---------+       +------------+    |
|                  >-->| Network |------>|  Servers   |    |
|                 /    +---------+       +------------+    |
|   [Laptop]  ---/                                         |
|                                                          |
+----------------------------------------------------------+
```

**Giải thích sơ đồ:**
- Đường nét đứt (khung `Enterprise`) biểu thị **chu vi bảo mật (Security Perimeter)** khép kín.
- Chỉ người dùng nội bộ kết nối trực tiếp vào mạng nội bộ để truy cập tài nguyên máy chủ nội bộ, giúp việc kiểm soát ranh giới tương đối đơn giản.

### 2.2. Doanh nghiệp Mở rộng Ra ngoài Ranh giới Riêng (*Example Enterprise Extends Beyond Its Own Boundary*)

*Slide 4* — Trong thực tế hiện đại, ranh giới doanh nghiệp không còn khép kín mà mở rộng ra nhiều hướng bên ngoài:

```text
   [Remote User] ooo
                    o  +--------- Enterprise ----------+
                    o  |                               |
   [User PC] -------o->|  +---------+     +---------+  |
                    o  |  | Network |---->| Servers |  |
   [Laptop]  -------o->|  +---------+     +---------+  |
                    o  |       |   \   \               |
   [Remote User] ooo   +-------|----\---\--------------+
                               |     \   \
                               v      v   v
                        ( Internet )  +-----------+
                                      | Business  |
                                      | Partners  |
                                      +-----------+
```

**Giải thích các điểm mở rộng ngoài ranh giới:**
1. **Người dùng từ xa / di động (`Remote Users`):** Kết nối xuyên qua ranh giới doanh nghiệp từ bên ngoài (qua VPN hoặc kết nối công cộng) để vào mạng nội bộ.
2. **Kết nối Internet (`Internet`):** Mạng doanh nghiệp kết nối trực tiếp ra Internet, làm tăng bề mặt tấn công (**Attack Surface**).
3. **Đối tác kinh doanh (`Business Partners`):** Doanh nghiệp liên kết mạng với hệ thống của các đối tác bên thứ ba nằm ngoài quyền kiểm soát trực tiếp của mình.

---

## 3. Minh họa Thuật ngữ Bảo mật (Security Terminology Illustrated)

*Slide 5* — Bốn hình ảnh `A`, `B`, `C`, `D` minh họa mối quan hệ giữa tài sản, lỗ hổng, công cụ khai thác và mối đe dọa:

```text
    A                 B                 C              D
+-------+         +-------+            /             .-""-.
|       |         |  +-+  |           /             /  ()  \
| Asset |         |  | |  |          /             |  /--\  |
|       |         |  +-+  |         /              | /    \ |
+-------+         +---^---+        /               |/      \|
                      |
                 Vulnerability      Exploit          Threat
                  (Lỗ hổng)       (Khai thác)      (Mối đe dọa)
```

| Ký hiệu | Thuật ngữ tiếng Anh | Giải thích tiếng Việt |
| :--- | :--- | :--- |
| **A** | **System / Asset** | Hệ thống hoặc tài sản nguyên vẹn chưa bị lộ điểm yếu (hình hộp kín). |
| **B** | **Vulnerability** | **Lỗ hổng bảo mật** — điểm yếu trong thiết kế, cấu hình hoặc triển khai (ví dụ: cánh cửa mở trên bức tường hộp) có thể bị lợi dụng. |
| **C** | **Exploit** | **Khai thác lỗ hổng** — phương thức, công cụ hoặc đoạn mã tận dụng lỗ hổng (ví dụ: cây xà beng dùng để cạy cửa). |
| **D** | **Threat** | **Mối đe dọa** — tác nhân hoặc tình huống có khả năng và ý định sử dụng công cụ khai thác để xâm hại tài sản (ví dụ: kẻ tấn công cầm xà beng). |

> **Ghi chú CCNA:** Để bảo vệ hệ thống trước **Threat**, tổ chức áp dụng các **Mitigation Techniques** (kỹ thuật giảm thiểu rủi ro) nhằm vá **Vulnerability** và ngăn chặn **Exploit**.

---

## 4. Các Dạng Tấn công Giả mạo Địa chỉ (Address Spoofing Attacks)

### 4.1. Tấn công Giả mạo Địa chỉ IP (*Sample Spoofing Attack*)

*Slide 6* — Kẻ tấn công gửi gói tin IP với **địa chỉ IP nguồn giả mạo (Spoofed Source IP)** khiến máy chủ đích trả lời nhầm về một địa chỉ khác thay vì kẻ tấn công.

```text
Attacker                               Target (Corporate Server)
198.51.100.77                          192.0.2.10
     |                                      |
     |--- IP Packet ----------------------->|
     |    Src:  198.51.100.254 (Spoofed)    |
     |    Dest: 192.0.2.10                  |
     |                                      |
     |         <--- IP Packet Reply --------|
     |              Src:  192.0.2.10        |
(Đi tới 198.51.100.254)  Dest: 198.51.100.254
```

**Diễn biến từng bước:**
1. **Attacker (`198.51.100.77`)** tạo gói tin IP gửi tới **Target (`192.0.2.10`)**, nhưng cố tình ghi địa chỉ nguồn giả là `198.51.100.254`.
2. **Target (`192.0.2.10`)** xử lý gói tin và gửi **IP Packet Reply** về địa chỉ đích `198.51.100.254` (không quay về `198.51.100.77`).

---

### 4.2. Tấn công Từ chối Dịch vụ (*Sample Denial-of-Service Attack*)

*Slide 7* — Minh họa tấn công **SYN Flood** (một dạng **Denial-of-Service / DoS**): kẻ tấn công dùng địa chỉ nguồn giả mạo để làm tràn bảng kết nối TCP của máy chủ mục tiêu.

```text
Attacker                             Target (Corporate Server)
198.51.100.77                        192.0.2.10
  |                                      |
  |-- TCP SYN (Src:198.51.100.254) ----->|  +-------------------+
  |-- TCP SYN (Src:198.51.100.254) ----->|  | TCP Connections   |
  |-- TCP SYN (Src:198.51.100.254) ----->|  | 198.51.100.254    |
  |                                      |  | 198.51.100.254    |
  |   <-- TCP SYN-ACK (Dst: .254) -------|  | ... (lặp nhiều)   |
  |   <-- TCP SYN-ACK (Dst: .254) -------|  | 198.51.100.254    |
  |                                      |  | **FULL!**         |
Client (??)                              |  +-------------------+
  |-------- TCP Connect? ------X-------->|  (Từ chối kết nối mới)
```

**Diễn biến từng bước:**
1. **Attacker (`198.51.100.77`)** gửi hàng loạt gói `TCP SYN` tới **Target (`192.0.2.10`)** với IP nguồn giả `198.51.100.254`.
2. **Target** cấp phát tài nguyên trong bảng `TCP Connections` cho từng yêu cầu và gửi `TCP SYN-ACK` (`Src: 192.0.2.10`, `Dest: 198.51.100.254`) về địa chỉ giả mạo.
3. Vì không nhận được gói `ACK` hoàn tất bắt tay 3 bước (**3-Way Handshake**), các kết nối bán mở (**Half-Open Connections**) từ `198.51.100.254` làm bảng kết nối rơi vào trạng thái **`**FULL!**`**.
4. **Client hợp pháp** gửi yêu cầu kết nối đến máy chủ nhưng bị từ chối hoặc không thể thiết lập phiên làm việc (`??`).

---

### 4.3. Tấn công Phản xạ (*A Sample Reflection Attack*)

*Slide 8* — Kẻ tấn công lợi dụng một máy chủ trung gian (**Reflector**) bằng cách giả mạo IP nguồn là địa chỉ của nạn nhân (**Target**), khiến máy chủ phản xạ dội lưu lượng trả lời thẳng về nạn nhân.

```text
Attacker                           Reflector (Corporate Server)
198.51.100.77                      192.0.2.10
  |                                      |
  |--- IP Packet ----------------------->|
  |    Src:  198.51.100.254 (Target IP)  |
  |    Dest: 192.0.2.10                  |
  |                                      |
Target                                   |
198.51.100.254                           |
  |<-------------- IP Packet Reply ------|
                   Src:  192.0.2.10
                   Dest: 198.51.100.254
```

**Diễn biến từng bước:**
1. **Attacker (`198.51.100.77`)** gửi gói tin tới **Reflector (`192.0.2.10`)**, gán `Src: 198.51.100.254` (chính là IP của **Target**).
2. **Reflector** vô tình đóng vai trò đồng phạm: gửi **IP Packet Reply** (`Src: 192.0.2.10`, `Dest: 198.51.100.254`) trực tiếp đến **Target**, vừa che giấu nguồn tấn công thật vừa dồn lưu lượng vào nạn nhân.

---

### 4.4. Tấn công Xen giữa — Giai đoạn Khởi đầu (*A Man-in-the-Middle Attack Begins*)

*Slide 9* — Minh họa cách kẻ tấn công chiếm quyền trung gian ở Layer 2 bằng kỹ thuật đầu độc ARP (**ARP Poisoning / ARP Spoofing**).

```text
Client                  Switch                     Server
198.51.100.254                                     198.51.100.10
0000.1111.1111                                     0000.2222.2222
   |                      |                            |
   |-- (1) ARP Request -->|                            |
   |   Who has            |-- (2) ARP Request -------->|
   |   198.51.100.10?     |       Who has              |
   |                      |       198.51.100.10?       |
   |                      |-- (2) ARP Request ---+     |
   |                                             |     |
   |<-- (3) ARP Reply ---------------------------+     |
   |    192.168.100.10 is 0000.AAAA.AAAA         v     |
                                              Attacker
                                              198.51.100.99
                                              0000.AAAA.AAAA
```

**Diễn biến từng bước:**
1. **Bước ①:** **Client** (`198.51.100.254`, MAC `0000.1111.1111`) gửi **ARP Request** hỏi: *"Who has 198.51.100.10?"* tới Switch.
2. **Bước ②:** Vì ARP Request là gói **Broadcast**, Switch đẩy bản tin này ra các cổng đến cả **Server** (`198.51.100.10`, MAC `0000.2222.2222`) lẫn **Attacker** (`198.51.100.99`, MAC `0000.AAAA.AAAA`).
3. **Bước ③:** **Attacker** lập tức gửi **ARP Reply** giả mạo tới Client với nội dung trên slide là: `192.168.100.10 is 0000.AAAA.AAAA` *(lưu ý: trong giáo trình gốc có lỗi đánh máy IP `192.168.100.10` thay cho `198.51.100.10` của Server)* nhằm lừa Client ánh xạ IP của Server sang địa chỉ MAC của Attacker.

---

### 4.5. Tấn công Xen giữa — Khi Thành công (*A Man-in-the-Middle Attack Succeeds*)

*Slide 10* — Sau khi bảng ARP của Client bị đầu độc, toàn bộ dữ liệu lẽ ra đi thẳng tới Server nay đi vòng qua máy của kẻ tấn công.

```text
Client                  Switch                     Server
198.51.100.254                                     198.51.100.10
0000.1111.1111                                     0000.2222.2222
   |                                                   ^
   |  Data                                             :
   |  Dst: 198.51.100.10                               :
   |  MAC: 0000.AAAA.AAAA                              :
   |                                    Modified Data  :
   +--------------------> Attacker -----Dst: .100.10...:
                      198.51.100.99     MAC: 0000.2222.2222
                      0000.AAAA.AAAA
```

**Diễn biến từng bước:**
1. **Client** đóng gói `Data` với đích IP là Server (`Dst: 198.51.100.10`) nhưng địa chỉ MAC đích lại là của Attacker (`0000.AAAA.AAAA`).
2. **Attacker (`198.51.100.99`)** nhận gói tin, có thể **nghe lén (Eavesdrop)** hoặc **sửa đổi nội dung (`Modified Data`)**.
3. **Attacker** chuyển tiếp gói `Modified Data` đó tới **Server** (`Dst: 198.51.100.10`, MAC `0000.2222.2222`) nên cả Client và Server đều không dễ phát hiện bị xen giữa.

---

### 4.6. Bảng Tổng hợp Các Tấn công Giả mạo Địa chỉ (*Summary of Address Spoofing Attacks*)

*Slide 11* — So sánh mục tiêu của 4 hình thức tấn công liên quan đến giả mạo địa chỉ:

| Mục tiêu (*Goal*) | DoS / DDoS | Reflection | Amplification | Man-in-the-Middle |
| :--- | :---: | :---: | :---: | :---: |
| **Làm cạn kiệt dịch vụ/tài nguyên hệ thống; gây sập hệ thống mục tiêu**<br>*(Exhaust a system service or resource; crash the target system)* | **Yes** | No | No | No |
| **Đánh lừa một máy chủ đồng phạm vô tình gửi lưu lượng đến mục tiêu**<br>*(Trick an unwitting accomplice host to send traffic to target)* | No | **Yes** | **Yes** | No |
| **Nghe lén lưu lượng mạng**<br>*(Eavesdrop on traffic)* | No | No | No | **Yes** |
| **Chỉnh sửa lưu lượng đi qua**<br>*(Modify traffic passing through)* | No | No | No | **Yes** |

> **Ghi chú ôn thi CCNA:**
> - **Reflection** (Phản xạ) và **Amplification** (Khuếch đại) đều lợi dụng một máy trung gian vô tình gửi lưu lượng tới nạn nhân; **Amplification** còn khiến lượng dữ liệu trả về lớn hơn nhiều so với yêu cầu ban đầu.
> - **Man-in-the-Middle (MitM)** tập trung vào nghe lén (**Eavesdrop**) và chỉnh sửa (**Modify**) dữ liệu trên đường truyền.

---

## 5. Tổng hợp Các Loại Phần mềm Độc hại (Summary of Malware Types)

*Slide 12* — Phân biệt 3 loại phần mềm độc hại (**Malware**) kinh điển dựa trên cơ chế đóng gói và lây lan:

| Đặc điểm (*Characteristic*) | Trojan Horse | Virus | Worm |
| :--- | :---: | :---: | :---: |
| **Được đóng gói bên trong phần mềm khác**<br>*(Packaged inside other software)* | **Yes** | No | No |
| **Tự chèn/lây nhiễm vào phần mềm khác**<br>*(Self-injected into other software)* | No | **Yes** | No |
| **Tự động lây lan**<br>*(Propagates automatically)* | No | No | **Yes** |

**Tóm tắt nhanh để phân biệt:**
- **Trojan Horse (Ngựa thành Troy):** Ngụy trang hoặc đóng gói bên trong phần mềm hợp pháp để lừa người dùng tự cài đặt.
- **Virus:** Tự gắn mã độc vào các tệp tin/chương trình khác và thường cần tác động của người dùng (mở tệp, chạy chương trình) để phát tán.
- **Worm (Sâu máy tính):** Có khả năng **tự động lây lan** qua mạng bằng cách khai thác lỗ hổng mà không cần người dùng tương tác.

---

## 6. Tổng hợp Lỗ hổng Bảo mật Con người (Summary of Human Security Vulnerabilities)

*Slide 13* — Con người thường là mắt xích yếu nhất trong kiến trúc bảo mật. Bảng dưới đây tổng hợp các hình thức tấn công dựa trên thao túng tâm lý và thói quen người dùng:

| Loại tấn công (*Attack Type*) | Mục tiêu / Cơ chế (*Goal*) | Giải thích tiếng Việt |
| :--- | :--- | :--- |
| **Social engineering** | *Exploits human trust and social behavior* | Kỹ nghệ xã hội: khai thác lòng tin và hành vi xã hội của con người để lấy thông tin hoặc quyền truy cập. |
| **Phishing** | *Disguises a malicious invitation as something legitimate* | Tấn công giả mạo: ngụy trang lời mời, email hoặc liên kết độc hại dưới dạng thông báo hợp pháp. |
| **Spear phishing** | *Targets group of similar users* | Giả mạo có chủ đích: nhắm mục tiêu vào một nhóm người dùng có đặc điểm chung (cùng phòng ban, tổ chức...). |
| **Whaling** | *Targets high-profile individuals* | "Săn cá voi": nhắm trực tiếp vào các cá nhân cấp cao, có tầm ảnh hưởng lớn (CEO, lãnh đạo, quản lý cấp cao). |
| **Vishing** | *Uses voice calls* | Giả mạo qua giọng nói (*Voice Phishing*): sử dụng cuộc gọi thoại để lừa đảo nạn nhân. |
| **Smishing** | *Uses SMS text messages* | Giả mạo qua tin nhắn (*SMS Phishing*): sử dụng tin nhắn văn bản SMS chứa liên kết hoặc nội dung lừa đảo. |
| **Pharming** | *Uses legitimate services to send users to a compromised site* | Lợi dụng các dịch vụ hợp pháp (ví dụ: DNS) để điều hướng người dùng sang trang web giả mạo/bị xâm nhập dù họ gõ đúng địa chỉ. |
| **Watering hole** | *Targets specific victims who visit a compromised site* | Tấn công "hố nước": cài mã độc lên một trang web hợp pháp mà nhóm nạn nhân mục tiêu thường xuyên ghé thăm. |

---

## 7. Chính sách Mật khẩu & Các Phương thức Thay thế (Password Authentication and Alternatives)

*Slide 14* — Một chương trình bảo mật hiệu quả kết hợp chính sách quản lý mật khẩu (**Management**), độ phức tạp (**Complexity**) với các yếu tố xác thực đa dạng dựa trên 3 nhóm bản chất:
1. **Something you know** *(Thứ bạn biết)* — ví dụ: mật khẩu, mã PIN.
2. **Something you have** *(Thứ bạn có)* — ví dụ: thẻ thông minh, token, chứng chỉ số trên thiết bị.
3. **Something you are** *(Chính bản thân bạn)* — ví dụ: vân tay, khuôn mặt, mống mắt (**Biometric**).

### Bảng Tổng hợp Xác thực Mật khẩu và Phương thức Thay thế (*Summary of Password Authentication and Alternatives*)

| Đặc điểm (*Characteristic*) | Chỉ mật khẩu<br>*(Password Only)* | Xác thực hai yếu tố<br>*(Two-Factor)* | Chứng chỉ số<br>*(Digital Certificates)* | Sinh trắc học<br>*(Biometric)* |
| :--- | :---: | :---: | :---: | :---: |
| **Thứ bạn biết**<br>*(Something you know)* | **Yes** | **Yes** | — | — |
| **Thứ bạn có**<br>*(Something you have)* | — | **Yes** | **Yes** | — |
| **Bản thân bạn là gì**<br>*(Something you are)* | — | — | — | **Yes** |

> **Lưu ý:** **Two-Factor Authentication (2FA)** trong bảng minh họa kết hợp ít nhất hai yếu tố khác nhau (ví dụ: mật khẩu = *Something you know* + mã OTP/token = *Something you have*). Đây là nền tảng của **Multifactor Authentication (MFA)**.

---

## 8. Tổng quan Đơn giản hóa về Mô hình AAA (Simplified View of AAA)

*Slide 15* — Mô hình **AAA** gồm ba thành phần:
- **Authentication (Xác thực):** Xác minh danh tính người dùng ("Bạn là ai?").
- **Authorization (Cấp quyền):** Xác định người dùng được phép làm gì hoặc truy cập tài nguyên nào sau khi đã xác thực.
- **Accounting (Ghi nhật ký / Kiểm toán):** Ghi lại các hoạt động của người dùng (đăng nhập lúc nào, chạy lệnh gì, lưu lượng bao nhiêu).

### Luồng xử lý Xác thực cơ bản trong AAA (*Simplified View of AAA*)

```text
User                  Switch                   AAA Server
 |                       |                         |
 |<-- 1. Who are you? ---|                         |
 |                       |                         |
 |--- 2. I am John ----->|                         |
 |       Smith.          |--- 3. Is he John ------>|
 |                       |       Smith?            |
 |                       |                         |
 |                       |<-- 4. Yes, accept him. -|
 |<-- 5. OK, connect. ---|                         |
```

**Giải thích từng bước:**
1. **`1. Who are you?`** — Thiết bị truy cập (**Switch**) yêu cầu người dùng (**User**) cung cấp thông tin định danh/xác thực.
2. **`2. I am John Smith.`** — Người dùng gửi thông tin xác thực (tên đăng nhập/mật khẩu) tới Switch.
3. **`3. Is he John Smith?`** — Switch đóng vai trò trung gian (**Authenticator**), chuyển yêu cầu kiểm tra tới **AAA Server** (thường sử dụng giao thức **RADIUS** hoặc **TACACS+**).
4. **`4. Yes, accept him.`** — **AAA Server** đối chiếu cơ sở dữ liệu và phản hồi chấp thuận cho Switch.
5. **`5. OK, connect.`** — Switch cho phép người dùng kết nối vào mạng.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ tiếng Anh (English Term) | Nghĩa tiếng Việt (Vietnamese Meaning) |
| :--- | :--- |
| **Security Architecture** | Kiến trúc bảo mật |
| **Closed System** | Hệ thống đóng (nằm gọn trong ranh giới tổ chức) |
| **Security Perimeter** | Chu vi / Ranh giới bảo mật |
| **Vulnerability** | Lỗ hổng bảo mật |
| **Exploit** | Hành vi / Công cụ khai thác lỗ hổng |
| **Threat** | Mối đe dọa bảo mật |
| **Mitigation Technique** | Kỹ thuật giảm thiểu rủi ro |
| **Address Spoofing** | Giả mạo địa chỉ (IP / MAC) |
| **Denial-of-Service (DoS)** | Tấn công từ chối dịch vụ |
| **Distributed DoS (DDoS)** | Tấn công từ chối dịch vụ phân tán |
| **Reflection Attack** | Tấn công phản xạ (mượn máy trung gian dội gói tin) |
| **Amplification Attack** | Tấn công khuếch đại lưu lượng |
| **Man-in-the-Middle (MitM)** | Tấn công xen giữa (nghe lén hoặc sửa đổi dữ liệu) |
| **Eavesdrop** | Nghe lén lưu lượng |
| **Trojan Horse** | Phần mềm độc hại ngụy trang trong phần mềm khác |
| **Virus** | Mã độc tự chèn vào tệp/phần mềm khác |
| **Worm** | Sâu máy tính (tự động lây lan qua mạng) |
| **Social Engineering** | Kỹ nghệ xã hội (khai thác lòng tin con người) |
| **Phishing** | Tấn công giả mạo thông điệp hợp pháp |
| **Spear Phishing** | Tấn công giả mạo nhắm vào nhóm đối tượng cụ thể |
| **Whaling** | Tấn công giả mạo nhắm vào cá nhân cấp cao (VIP) |
| **Vishing** | Tấn công giả mạo qua cuộc gọi thoại (*Voice Phishing*) |
| **Smishing** | Tấn công giả mạo qua tin nhắn (*SMS Phishing*) |
| **Pharming** | Điều hướng người dùng từ dịch vụ hợp pháp sang web độc hại |
| **Watering Hole** | Tấn công cài mã độc vào trang web mục tiêu hay truy cập |
| **Multifactor Authentication (MFA)** | Xác thực đa yếu tố |
| **Two-Factor Authentication (2FA)** | Xác thực hai yếu tố |
| **Digital Certificate** | Chứng chỉ số |
| **Biometric** | Sinh trắc học (vân tay, khuôn mặt, mống mắt...) |
| **Authentication** | Xác thực danh tính |
| **Authorization** | Cấp quyền truy cập |
| **Accounting** | Ghi nhật ký / Kiểm toán hoạt động |

---

[← Quay lại Mục lục](../README.md)
