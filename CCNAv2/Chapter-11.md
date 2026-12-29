# Chapter 11: Quality of Service (QoS) *(Chất lượng dịch vụ – QoS)*

> **Nguồn:** CCNA 200-301, Volume 2 — Chapter 11  
> **Phạm vi:** Các hành vi chuyển tiếp theo từng chặng (**Per-Hop Behavior – PHB**) của **QoS**, gồm: **Classification** *(phân loại)*, **Marking** *(đánh dấu)*, **Queuing** *(xếp hàng/lập lịch)*, **Congestion Avoidance** *(tránh tắc nghẽn)*, **Policing** *(kiểm soát/giới hạn lưu lượng)* và **Shaping** *(định hình lưu lượng)*.

---

## 1. Mục tiêu bài học *(Objectives)*

- **Explain the forwarding per-hop behavior (PHB) for QoS such as classification, marking, queuing, congestion, policing, shaping:** Giải thích **Per-Hop Behavior (PHB)** *(hành vi chuyển tiếp tại từng thiết bị/chặng mạng)* cho **Quality of Service (QoS)**, bao gồm các cơ chế:
  - **Classification** *(Phân loại lưu lượng)*
  - **Marking** *(Đánh dấu gói tin/frame)*
  - **Queuing** *(Xếp hàng đợi & lập lịch truyền)*
  - **Congestion / Congestion Avoidance** *(Quản lý & tránh tắc nghẽn)*
  - **Policing** *(Giới hạn tốc độ bằng cách loại bỏ/đánh dấu lại gói vượt ngưỡng)*
  - **Shaping** *(Định hình tốc độ bằng cách giữ gói vào bộ đệm và gửi đều đặn)*

---

## 2. Bốn chỉ số nền tảng & đặc thù lưu lượng mạng *(Traffic Characteristics & Metrics)*

### 2.1. Bandwidth, Delay, Jitter, and Loss *(Băng thông, Độ trễ, Biến thiên trễ và Mất gói)*

Để đánh giá chất lượng truyền dẫn và thiết kế **QoS**, cần nắm vững 4 thông số cốt lõi:

| Chỉ số *(Metric)* | Định nghĩa gốc *(Slide)* | Giải thích tiếng Việt *(CCNA 200-301)* |
| :--- | :--- | :--- |
| **Bandwidth** *(Băng thông)* | The speed of a link, in bits per second. | Tốc độ tối đa của đường truyền, tính bằng **bit trên giây (bps)** (ví dụ: Kbps, Mbps, Gbps). |
| **Delay** *(Độ trễ)* | One-way delay or round-trip delay between a source and destination. | Thời gian gói tin đi một chiều (**One-way Delay**) hoặc khứ hồi (**Round-Trip Delay**) từ nguồn đến đích. |
| **Jitter** *(Biến thiên trễ)* | The variation in one-way delay between consecutive packets sent by the same source. | Sự sai lệch về độ trễ một chiều giữa các gói tin liên tiếp do cùng một nguồn gửi đi (ảnh hưởng nặng đến thoại/video thời gian thực). |
| **Loss** *(Mất gói)* | The number of loss messages, usually as a percentage of packets sent. | Tỷ lệ thông điệp/gói tin bị thất lạc trên đường truyền, thường tính theo phần trăm (%) tổng số gói đã gửi. |

---

### 2.2. Disproportionate Packet/Byte Volumes with HTTP Traffic *(Sự bất cân xứng lưu lượng với HTTP)*

Lưu lượng **HTTP** (và nhiều ứng dụng dữ liệu thông thường) có tính chất **bất cân xứng** (*Disproportionate*) về số lượng gói tin và dung lượng byte giữa hai chiều: chiều yêu cầu rất nhỏ, còn chiều phản hồi lại rất lớn.

```text
+--------+          HTTP GET (1 Packet)          +------------+
| Client | ------------------------------------> |            |
+--------+                                       | Web Server |
    ^      <------------------------------------ |            |
    |      <------------------------------------ +------------+
    |      <------------------------------------
    |      <------------------------------------
    +-----   ... (vd: 500 Packets phan hoi)
```

**Giải thích luồng gói tin:**
1. **Client** chỉ gửi đi một thông điệp yêu cầu nhỏ (`HTTP GET`).
2. **Web Server** phản hồi lại hàng loạt gói dữ liệu (ví dụ **500 Packets** chứa nội dung trang web, hình ảnh, tệp tin), tạo ra lưu lượng dồn dập (**Bursty Traffic**) về phía người dùng.

---

### 2.3. Creating VoIP Packets with an IP Phone and a G.711 Codec *(Tạo gói tin VoIP với IP Phone và Codec G.711)*

Khác với HTTP, lưu lượng thoại **VoIP (Voice over IP)** tạo ra các gói tin kích thước nhỏ, đều đặn và rất nhạy cảm với **Delay**, **Jitter** và **Loss**.

```text
              IP Phone Internals
           +---------------------------------------------+
           |                                             |
Nguoi noi  |  (1)   +-------+  (2)   +-------------+     |
  )))   ---+------> | CODEC | -----> | Voice Bytes |     |
           |        +-------+        +-------------+     |
           |                                | (3)        |
           |                                v            |
           |     +----+-----+-----+-------------+   (4)  |
           |  == | IP | UDP | RTP | Voice Bytes | =====> |
           |     +----+-----+-----+-------------+        |
           +---------------------------------------------+
```

**Giải thích quy trình 4 bước trong IP Phone:**
1. **(1) Thu âm tương tự:** Giọng nói của người dùng đi vào micro của **IP Phone** dưới dạng tín hiệu âm thanh.
2. **(2) Mã hóa số (CODEC):** Bộ **CODEC** (ví dụ **G.711**) lấy mẫu và chuyển đổi âm thanh thành các chuỗi byte dữ liệu thoại (**Voice Bytes**).
3. **(3) Đóng gói (Encapsulation):** Các **Voice Bytes** được đóng gói lần lượt với các header **RTP** (*Real-time Transport Protocol*), **UDP** và **IP**.
4. **(4) Truyền ra mạng:** Gói tin VoIP hoàn chỉnh được đẩy ra giao diện mạng để đi tới đích với nhịp độ đều đặn.

---

## 3. Phân loại và Đánh dấu *(Classification & Marking)*

### 3.1. Classification for Queuing in a Router *(Phân loại để xếp hàng trong Router)*

Khi gói tin đi qua Router và chuẩn bị truyền ra một giao diện, hệ thống **QoS** không trộn chung tất cả vào một hàng đợi duy nhất mà phân loại chúng vào nhiều hàng đợi khác nhau để ưu tiên xử lý.

```text
Router Internals
+---------------------------------------------------------------+
|  Forward         Classify            Queue       Scheduling   |
|                                      +-----+   (Prioritize)   |
|  +----+        +-------+  +--------> |  || | \                |
|->| R1 | -----> |       |--+--------> | ||| |-->----------->   |
|  +----+        |       |--+--------> ||||| | /     Transmit   |
|                +-------+             +-----+                  |
+---------------------------------------------------------------+
```

**Giải thích các công đoạn trong Router:**
1. **Forward:** Router **R1** tra bảng định tuyến để xác định cổng ra (**Egress Interface**).
2. **Classify:** Dựa trên quy tắc **QoS**, gói tin được phân loại vào từng nhóm dịch vụ khác nhau.
3. **Queue:** Mỗi nhóm lưu lượng được đưa vào một **hàng đợi (Queue)** riêng biệt.
4. **Scheduling (Prioritization):** Bộ lập lịch quyết định gói tin từ hàng đợi nào được ưu tiên lấy ra truyền trước (**Transmit**).

---

### 3.2. Systematic Classification and Marking for the Enterprise *(Phân loại và Đánh dấu có hệ thống trong mạng Doanh nghiệp)*

Trong mạng doanh nghiệp (**Enterprise Network**), nguyên tắc vàng của **QoS** là: thực hiện **phân loại phức tạp và đánh dấu (Marking)** càng gần nguồn phát càng tốt (thường tại Access Switch **SW1**), để các thiết bị lõi và biên WAN phía sau chỉ cần đọc nhãn **DSCP** một cách đơn giản và nhanh chóng.

```text
  More Complex Matching       |       Less Complex Matching
  (Phan loai phuc tap)        |       (So khop don gian)
                              |
      Mark DSCP at Ingress    |    +-----------------------+
               |              |    | DSCP=X?   CLASS 1.    |
               v              |    | DSCP=Y?   CLASS 2.    |
+----+   *  +-----+     +-----+    +-----------------------+
| PC | ---- | SW1 | --- | SW2 | --- (R1) --- (WAN) --- (R2) ...
+----+      +-----+     +-----+       ^        ^        ^
  |                                   |        |        |
  +---> [Packet] ---> [DSCP] ---> [DSCP] ---> [DSCP] ---> ...
```

**Giải thích mô hình:**
1. Tại cổng vào (**Ingress**) của **SW1** (vị trí dấu `*`), thiết bị thực hiện kiểm tra sâu/phức tạp (**More Complex Matching**) như dựa trên **ACL**, cổng ứng dụng, hoặc **NBAR2**, rồi **gán giá trị DSCP** vào header IP.
2. Từ **SW2**, **R1**, qua mạng **WAN** đến **R2**, các thiết bị chỉ cần thực hiện **Less Complex Matching**: kiểm tra nhanh giá trị `DSCP=X` hoặc `DSCP=Y` để xếp đúng lớp ưu tiên (**Class 1**, **Class 2**), giảm tải CPU cho các router đường trục.

---

### 3.3. Classification with Five Fields Used by Extended ACLs *(Phân loại bằng 5 trường của Extended ACL)*

Một cách phân loại phổ biến là sử dụng **Extended Access Control List (Extended ACL)** dựa trên **5 trường thông tin (5-tuple)** trong **IP Header** và **TCP/UDP Header**.

```text
|<-------------- IP Header -------------->|<---- TCP Header --->|
+-------+--------+--------+-------+-------+----+-------+--------+
| Misc  |Proto 6 |Header  |Source |Dest.  |Opt.|Source | Dest.  |
|Fields | (TCP)  |Checksum|  IP   |  IP   |Var.| Port  | Port   |
| (9B)  | (1B)   | (2B)   |(4B)   |(4B)   |    | (2B)  | (2B)   |
+-------+--------+--------+-------+-------+----+-------+--------+
            |                                      ^
            +----------- 6 = TCP ----------------->+
```
*(Ghi chú: Phía sau `Dest. Port` là phần `Rest of TCP` dài 16+ byte.)*

**5 trường được Extended ACL dùng để phân loại:**
1. **Protocol** (1 byte trong IP Header — ví dụ `6 = TCP`, `17 = UDP`).
2. **Source IP Address** (4 byte trong IPv4 Header).
3. **Destination IP Address** (4 byte trong IPv4 Header).
4. **Source Port** (2 byte trong TCP/UDP Header).
5. **Destination Port** (2 byte trong TCP/UDP Header).

---

### 3.4. Example of the Many NBAR2 Matchable Applications *(Ví dụ nhận diện ứng dụng với NBAR2)*

**NBAR2 (Network-Based Application Recognition 2)** cho phép Router kiểm tra sâu vào lớp ứng dụng (**Deep Packet Inspection**) để nhận diện hàng trăm/hàng nghìn ứng dụng cụ thể ngay trong cấu hình `class-map` mà không cần tự nhớ từng số cổng TCP/UDP.

```ios
R1#(config)# class-map matchingexample
R1(config-cmap)# match protocol attribute category voice-and-video ?
! output heavily edited for length
  amazon-instant-video   VOD service by Amazon
  cisco-ip-camera        Cisco video surveillance camera
  cisco-phone            Cisco IP Phones and PC-based Unified Communicators
  espn-video             ESPN related websites and mobile applications video
  facetime               Facetime video calling software
! Output snipped.
```

**Chú thích lệnh CLI:**
- `class-map matchingexample`: Tạo một lớp phân loại lưu lượng tên là `matchingexample`.
- `match protocol attribute category voice-and-video ?`: Sử dụng **NBAR2** để liệt kê các giao thức/ứng dụng thuộc danh mục thoại và video (ví dụ `cisco-phone`, `facetime`, `cisco-ip-camera`, v.v.) nhằm khớp chính xác lưu lượng cần ưu tiên.

---

### 3.5. IP Precedence and Differentiated Services Code Point Fields *(Trường IPP và DSCP trong IP Header)*

Trong **IPv4 Header** có trường **Type of Service (ToS)** dài 8 bit (trong **IPv6** gọi là **Traffic Class**). Cách sử dụng 8 bit này đã tiến hóa từ chuẩn cũ (**IPP**) sang chuẩn hiện đại (**DSCP**).

```text
               Old Use (RFC 791)
         +-----------+-----------------+
         | IPP (3b)  |   Unused (5b)   |
         +-----------+-----------------+
        /                               \
+------+-----------------+---------------+------------------+
| ...  | Type of Service |        (Rest of IP Header...)    |
+------+-----------------+---------------+------------------+
        \                               /
         +--------------------+--------+
         |    DSCP (6 bits)   |ECN (2b)|
         +--------------------+--------+
            RFC 2474           RFC 3168
               Current Use (Hien nay)
```

**Giải thích sự khác biệt:**
- **Cách dùng cũ (Old Use – RFC 791):** Chỉ sử dụng **3 bit đầu** làm trường **IP Precedence (IPP)** (giá trị `0–7`), 5 bit còn lại bỏ trống (**Unused**).
- **Cách dùng hiện nay (Current Use):**
  - **DSCP (Differentiated Services Code Point – RFC 2474):** Dùng **6 bit đầu** (giá trị `0–63`), cho phép phân biệt tới **64 mức đánh dấu** linh hoạt hơn nhiều so với 8 mức của IPP.
  - **ECN (Explicit Congestion Notification – RFC 3168):** Dùng **2 bit cuối** để cảnh báo tắc nghẽn rõ ràng giữa các thiết bị đầu cuối mà không cần hủy gói tin ngay lập tức.

---

### 3.6. Class of Service Field in 802.1Q/p Header *(Trường CoS trong Header IEEE 802.1Q/p)*

Ở tầng **Layer 2 (Data Link)**, **Ethernet Frame** chuẩn mặc định không có trường QoS. Chỉ khi frame đi qua đường **VLAN Trunk** và được gắn thẻ **IEEE 802.1Q**, thẻ này mới chứa trường **3-bit Class of Service (CoS)** (còn gọi là **Priority Code Point – PCP**).

```text
Ethernet Frame:
+-----------+----------+------+------+---------+
| Ethernet  |  802.1Q  | Type | Data | Trailer |
+-----------+----------+------+------+---------+
                 ^
                 |
   Class of Service (CoS) (3 Bits)
   Priority Code Point (PCP)
```

---

### 3.7. Useful Life of CoS Marking *(Phạm vi tồn tại của nhãn đánh dấu CoS)*

*(Lưu ý: Tiêu đề slide gốc ghi "Useful Life of CoS Marketing", thực chất là **CoS Marking**).*  
Vì trường **CoS** nằm trong thẻ **802.1Q**, nhãn **CoS** chỉ tồn tại trên các liên kết **Trunk** truyền frame có gắn tag 802.1Q. Khi đi qua liên kết **Access** không gắn tag hoặc đi qua **Router** vào mạng **WAN** (nơi header Layer 2 bị gỡ bỏ và đóng gói lại), giá trị **CoS** sẽ không được bảo toàn xuyên suốt như **DSCP**.

```text
+--+    +---+  Trunk  +---+  Trunk  +--+   +---+   +--+
|PC| -- |SW1| ======= |SW2| ======= |R1| - |WAN| - |R2|
+--+    +---+         +---+         +--+   +---+   +--+
          ^    ^     ^     ^         ^
          |____|_____|_____|_________|
                   Can Use CoS
    (Chi dung CoS tren cac doan Trunk 802.1Q)
```

---

### 3.8. Bảng tổng hợp các trường đánh dấu *(Marking Fields)*

| Field Name *(Tên trường)* | Header(s) *(Nằm trong Header)* | Length (bits) *(Độ dài)* | Where Used *(Phạm vi sử dụng)* | Giải thích tiếng Việt |
| :--- | :--- | :---: | :--- | :--- |
| **DSCP** | IPv4, IPv6 | 6 | End-to-end packet | Đánh dấu đầu-cuối (**Layer 3**), tồn tại xuyên suốt đường đi gói IP. |
| **IPP** | IPv4, IPv6 | 3 | End-to-end packet | Chuẩn đánh dấu cũ (**Layer 3**), tương thích ngược với 3 bit đầu của DSCP. |
| **CoS** | 802.1Q | 3 | Over VLAN Trunk | Đánh dấu **Layer 2** trên các cổng **VLAN Trunk** dùng chuẩn 802.1Q/p. |
| **TID** | 802.11 | 3 | Over Wi-Fi | **Traffic Identifier (TID)** dùng trong khung không dây **Wi-Fi (802.11)**. |
| **EXP** | MPLS Label | 3 | Over MPLS WAN | **Experimental bits** (nay gọi là Traffic Class) trong nhãn **MPLS**. |

---

### 3.9. Defining Trust Boundaries *(Xác định Ranh giới Tin cậy – Trust Boundary)*

**Trust Boundary (Ranh giới tin cậy)** là điểm trong mạng nơi thiết bị bắt đầu **tin tưởng** nhãn QoS (**DSCP / CoS**) do thiết bị phía trước gửi tới, thay vì tự phân loại và ghi đè lại. Thiết bị đầu cuối như **PC** không đáng tin cậy (**Untrusted**) vì người dùng/phần mềm có thể giả mạo mức ưu tiên cao để chiếm băng thông.

#### Trường hợp 1: Kết nối trực tiếp với PC *(Defining Trust Boundaries—PC)*

```text
               Trust Boundary
                     |
   Untrusted         |  Set DSCP and CoS Inbound
+----+               v  (Thiet lap lai tai SW1)
| PC | -------> [SW1] ------- [SW2] --- (R1) --- (WAN) --- (R2)
+----+               |
```

- **PC** được xem là **Untrusted**.
- **Trust Boundary** đặt ngay tại cổng vào (**Ingress**) của Access Switch **SW1**.
- **SW1** bỏ qua nhãn cũ từ PC và tự thực hiện phân loại, gán lại **DSCP** và **CoS** hợp lệ cho lưu lượng đi vào.

#### Trường hợp 2: Kết nối qua IP Phone *(Defining Trust Boundaries—IP Phone)*

```text
           Trust Boundary
                 |
                 v  Set PC DSCP and CoS
                    Set Phone DSCP and CoS
+--+    +--------+
|PC| -> |IP Phone| -- [SW1] -- [SW2] -- (R1) - (WAN) - (R2)
+--+    +--------+
                 |
```

- Khi **PC** cắm thông qua **Cisco IP Phone**, chính **IP Phone** (thường được quản trị bởi đội ngũ IT) đóng vai trò là **Trust Boundary**.
- **IP Phone** tự đánh dấu **DSCP/CoS** cho lưu lượng thoại của chính nó (ví dụ EF/CoS 5), đồng thời đánh dấu lại (hoặc đưa về mặc định 0) lưu lượng đi từ **PC** trước khi chuyển lên **SW1**. Khi đó **SW1** tin tưởng nhãn đến từ **IP Phone**.

---

### 3.10. Differentiated Services Assured Forwarding (AF) Values and Meaning *(Các giá trị DSCP Assured Forwarding)*

Mô hình **DiffServ** định nghĩa nhóm **Assured Forwarding (AFxy)** gồm 4 lớp hàng đợi (`x = 1..4`) và 3 mức xác suất hủy gói khi tắc nghẽn (`y = 1..3`):
- **`x` (Class / Queue):** Lớp 4 tốt nhất (**Best Queue**), lớp 1 thấp nhất (**Worst Queue**).
- **`y` (Drop Preference):** Mức 1 ít bị rớt nhất (**Best Drop**), mức 3 dễ bị rớt nhất (**Worst Drop**).
- Công thức tính giá trị thập phân DSCP: $\text{DSCP} = 8 \times x + 2 \times y$.

```text
  Best Queue         Best Drop <--------------- Worst Drop
     ^
     |        AF41 (34)       AF42 (36)       AF43 (38)
     |        AF31 (26)       AF32 (28)       AF33 (30)
     |        AF21 (18)       AF22 (20)       AF23 (22)
     |        AF11 (10)       AF12 (12)       AF13 (14)
  Worst Queue
```

| Nhóm hàng đợi *(Queue)* | Drop Thấp nhất (`y=1`) | Drop Trung bình (`y=2`) | Drop Cao nhất (`y=3`) |
| :--- | :---: | :---: | :---: |
| **AF4x (Best Queue)** | `AF41` = **34** | `AF42` = **36** | `AF43` = **38** |
| **AF3x** | `AF31` = **26** | `AF32` = **28** | `AF33` = **30** |
| **AF2x** | `AF21` = **18** | `AF22` = **20** | `AF23` = **22** |
| **AF1x (Worst Queue)** | `AF11` = **10** | `AF12` = **12** | `AF13` = **14** |

> **Mẹo thi CCNA:** Hãy nhớ bảng **AF** theo quy luật $\text{DSCP} = 8x + 2y$ (ví dụ `AF32`: $8\times 3 + 2\times 2 = 28$). Ngoài nhóm **AF**, lưu lượng thoại thời gian thực thường dùng giá trị đặc biệt **EF (Expedited Forwarding)** có DSCP = **46**.

---

### 3.11. Class Selector (CS) *(Giá trị DSCP Class Selector – Tương thích ngược với IPP)*

Để tương thích ngược với các thiết bị cũ chỉ hiểu **IP Precedence (IPP)** (3 bit), chuẩn DiffServ định nghĩa 8 giá trị **Class Selector (CS0–CS7)** bằng cách giữ nguyên 3 bit **IPP** ở đầu và đặt **3 bit cuối của DSCP bằng `000`**.

```text
          +---+---+---+---------------+
IPP:      | b5| b4| b3|  (Unused)     |
          +---+---+---+---------------+
            |   |   |
            v   v   v
          +---+---+---+---+---+---+---+
DSCP CSx: | b5| b4| b3| 0 | 0 | 0 |ECN|
          +---+---+---+---+---+---+---+
```

| IPP | Class Selector (`CS`) | Decimal DSCP *(Giá trị thập phân)* |
| :---: | :---: | :---: |
| `0` | **CS0** | `0` |
| `1` | **CS1** | `8` |
| `2` | **CS2** | `16` |
| `3` | **CS3** | `24` |
| `4` | **CS4** | `32` |
| `5` | **CS5** | `40` |
| `6` | **CS6** | `48` |
| `7` | **CS7** | `56` |

> **Quy luật nhớ nhanh:** $\text{DSCP (CSx)} = \text{IPP} \times 8$.

---

## 4. Xếp hàng và Lập lịch *(Queuing & Scheduling)*

### 4.1. Output Queuing in a Router: Last Output Action Before Transmission *(Hàng đợi đầu ra trên Router)*

Khi gói tin đi qua Router, cơ chế **Output Queuing (Hàng đợi đầu ra)** là công đoạn cuối cùng ngay trước khi gói tin được truyền lên dây cáp (**Transmit**).

```text
Router Internals
+---------------------------------------------------------------+
| Receive -> [ingress  ] -> Forwarding -> [egress  ] -> [Output |
|            [services ]      (R1)        [services]    |Queue] |
+---------------------------------------------------------------+
                                                            |
                                                        Transmit
```

**Thứ tự xử lý trong Router:**
1. **Receive:** Nhận gói tin trên cổng vào.
2. **Ingress Services:** Xử lý dịch vụ đầu vào (như ACL đầu vào, Police/Mark đầu vào...).
3. **Forwarding:** Tra cứu bảng định tuyến để chọn cổng ra.
4. **Egress Services:** Xử lý dịch vụ đầu ra.
5. **Output Queue:** Đưa vào hàng đợi đầu ra để lập lịch trước khi **Transmit** lên đường truyền vật lý (chỉ kích hoạt xếp hàng khi cổng ra bị tắc nghẽn).

---

### 4.2. Queuing Components *(Các thành phần của cơ chế Queuing)*

Mỗi hệ thống **Queuing** gồm 3 thành phần chính:

```text
+----------------------------------------------------+
| Classifier       Queues          Scheduler         |
|  +---+  +---> [    ||]  \                          |
|->|   |--+---> [  ||||]  ---> (Gop luong) --------->|-> Transmit
|  |   |--+---> [||||||]  /                          |
|  +---+                                             |
+----------------------------------------------------+
```

1. **Classifier *(Bộ phân loại)*:** Kiểm tra gói tin (thường đọc DSCP/CoS/ACL) để quyết định đẩy vào hàng đợi nào.
2. **Queues *(Các hàng đợi)*:** Vùng đệm bộ nhớ chứa các gói tin đang chờ khi liên kết ra bị nghẽn.
3. **Scheduler *(Bộ lập lịch)*:** Quyết định thứ tự và tỷ lệ lấy gói tin từ từng hàng đợi để truyền ra ngoài (**Transmit**).

---

### 4.3. CBWFQ Round-Robin Scheduling *(Lập lịch xoay vòng với CBWFQ)*

**CBWFQ (Class-Based Weighted Fair Queuing)** sử dụng cơ chế **Round-Robin có trọng số (Weighted Round-Robin)** để chia sẻ băng thông tối thiểu đảm bảo cho từng hàng đợi theo tỷ lệ phần trăm cấu hình.

```text
+----------------------------------------------------+
| Classifier     Queues       Scheduler              |
|  +---+     Q1 [    ||] -20% -\                     |
|->|   |---> Q2 [  ||||] -30% --+-> (Round          |-> Transmit
|  |   |---> Q3 [||||||] -50% -/     Robin)         |
|  +---+                                             |
+----------------------------------------------------+
```

- **Ví dụ trên slide:** Hàng đợi **Q1** được đảm bảo **20%**, **Q2** được **30%**, và **Q3** được **50%** băng thông khi xảy ra tắc nghẽn. Bộ lập lịch xoay vòng qua từng hàng đợi theo đúng tỷ lệ trọng số đó.

---

### 4.4. QoS Requirements for a VoIP Call per Cisco Voice Design Guide *(Yêu cầu QoS cho cuộc gọi VoIP)*

Theo tài liệu thiết kế thoại của Cisco (**Cisco Voice Design Guide**), mỗi cuộc gọi **VoIP** yêu cầu các ngưỡng khắt khe sau:

| Bandwidth / call *(Băng thông/cuộc gọi)* | One-way Delay (max) *(Trễ một chiều tối đa)* | Jitter (max) *(Biến thiên trễ tối đa)* | Loss (max) *(Mất gói tối đa)* |
| :---: | :---: | :---: | :---: |
| **30 – 320 Kbps** | **150 ms** | **30 ms** | **< 1%** |

*(Ghi chú: Tùy thuộc vào Codec và phần header Layer 2, băng thông mỗi cuộc gọi dao động từ khoảng 30 Kbps đến 320 Kbps.)*

---

### 4.5. Round Robin Not Good for Voice Delay and Jitter *(Vì sao Round-Robin không phù hợp cho Voice)*

Nếu đưa **Voice** vào hàng đợi **CBWFQ Round-Robin** thông thường (kể cả khi cấp tới 50% băng thông), gói thoại vẫn có thể phải chờ bộ lập lịch phục vụ hết lượt của `data 1`, `data 2`, `default`. Việc chờ các gói dữ liệu kích thước lớn (1500 byte) khiến **Delay (Latency)** và **Jitter** của gói thoại tăng cao, làm méo tiếng hoặc rớt cuộc gọi.

```text
+----------------------------------------------------+
| Classifier     Queues       Scheduler              |
|            +-------+                               |
|  +---+     | voice | -50% -\                       |
|->|   |     |data 1 | -10% --\   (Round Robin)      |
|  |   |---> |data 2 | -15% --/-> [Cho luot!] ------>|-> Transmit
|  +---+     |default| -25% -/                       |
|            +-------+                               |
+----------------------------------------------------+
```

---

### 4.6. LLQ Always Schedules Voice Packet Next *(LLQ luôn ưu tiên lập lịch gói Voice tiếp theo)*

Để giải quyết nhược điểm của Round-Robin, **LLQ (Low Latency Queuing)** bổ sung một **hàng đợi ưu tiên nghiêm ngặt (Strict Priority Queue)** vào CBWFQ. Bất cứ khi nào trong hàng đợi `voice` có gói tin, bộ lập lịch sẽ **luôn lấy gói đó truyền tiếp theo (LLQ – Always Next)** trước khi quay lại phục vụ các hàng đợi dữ liệu bằng **Round-Robin**.

```text
+----------------------------------------------------+
| Classifier     Scheduler                           |
|            +-------+  LLQ -- Always Next           |
|  +---+     | voice | ------------------\           |
|->|   |     |data 1 | -\                 v          |
|  |   |---> |data 2 | --+-(Round Robin)-+---------->|-> Transmit
|  +---+     |default| -/                            |
|            +-------+                               |
+----------------------------------------------------+
```

> **Lưu ý quan trọng về LLQ:** Hàng đợi ưu tiên của **LLQ** có sẵn một bộ **Policer tích hợp (Built-in Policer)** nhằm ngăn lưu lượng ưu tiên (Voice/Video) chiếm trọn 100% băng thông khiến các hàng đợi dữ liệu bị "chết đói" (**Starvation**).

---

### 4.7. Prioritization Strategy for Data, Voice, and Video *(Chiến lược ưu tiên cho Dữ liệu, Thoại và Video)*

6 nguyên tắc thiết kế ưu tiên từ slide bài giảng:

1. **Dùng Round-Robin (CBWFQ) cho dữ liệu & thoại/video không tương tác:** Sử dụng phương pháp xếp hàng xoay vòng như **CBWFQ** cho các lớp dữ liệu (**Data Classes**) và lưu lượng thoại/video không mang tính tương tác (ví dụ video xem theo yêu cầu/streaming có bộ đệm).
2. **Ưu tiên băng thông đảm bảo cho ứng dụng nghiệp vụ quan trọng:** Khi băng thông tổng ít hơn lưu lượng thường xuyên phát sinh, hãy cấp cho các lớp dữ liệu phục vụ ứng dụng kinh doanh thiết yếu (**Business-Critical Applications**) lượng băng thông đảm bảo lớn hơn nhiều so với các lớp dữ liệu ít quan trọng.
3. **Dùng hàng đợi ưu tiên LLQ cho thoại & video tương tác:** Sử dụng **Priority Queue** với lập lịch **LLQ** cho **Interactive Voice and Video** *(thoại và họp video trực tiếp)* để đạt **Delay**, **Jitter** và **Loss** thấp nhất.
4. **Tách riêng hàng đợi Voice và Video:** Đặt **Voice** vào một hàng đợi ưu tiên riêng biệt với **Video**, để chức năng **Policing** (giới hạn ngưỡng) được áp dụng độc lập cho từng loại, tránh việc video đột ngột tăng mạnh làm rớt gói thoại.
5. **Cấp đủ băng thông cho từng hàng đợi ưu tiên:** Định nghĩa đủ băng thông tối đa cho mỗi **Priority Queue** để bộ **Built-in Policer** của LLQ không hủy bất kỳ gói tin hợp lệ nào từ các hàng đợi ưu tiên.
6. **Sử dụng Call Admission Control (CAC):** Triển khai các công cụ **CAC** để từ chối thêm cuộc gọi thoại/video mới khi mạng đã chạm ngưỡng băng thông, tránh đưa quá nhiều lưu lượng vào khiến **Policer** kích hoạt và làm rớt gói của các cuộc gọi đang diễn ra.

---

## 5. Kiểm soát và Định hình lưu lượng *(Policing & Shaping)*

### 5.1. Effect of a Policer and Shaper on an Offered Traffic Load *(Tác động của Policer và Shaper lên lưu lượng)*

Cả **Policing** và **Shaping** đều đo tốc độ lưu lượng so với một ngưỡng tốc độ cho phép (**Policing Rate / Shaping Rate**), nhưng cách xử lý gói tin vượt ngưỡng khác nhau hoàn toàn:

```text
Incoming Traffic Rate            Outgoing Traffic Rate
        /\    /\                                 /\ <- Burst
  -----/--\--/--\-- Policing Rate  ------\   /--/--\--
      /    \/    \                        \_/        \/
T=0              T=1             T=0                 T=1
(Den dao dong vuot nguong)       (Sau Police: cat ngang/Burst)
```

| Cơ chế | Hành động khi vượt ngưỡng *(Exceeds Rate)* | Vị trí áp dụng phổ biến | Tác động đến Delay & Loss |
| :--- | :--- | :--- | :--- |
| **Policing** *(Kiểm soát)* | **Drop** *(hủy gói)* hoặc **Re-mark** *(đánh dấu hạ mức DSCP)* ngay lập tức. | Cả **Ingress** và **Egress** (thường do **ISP** đặt ở đầu vào mạng nhà cung cấp). | Không gây thêm trễ hàng đợi (vì không giữ gói), nhưng gây **Loss** nếu vượt ngưỡng (có thể cho phép **Burst** ngắn). |
| **Shaping** *(Định hình)* | **Buffer / Queue** *(giữ gói trong bộ đệm)* và phát ra đều đặn theo tốc độ đã cấu hình (**Shape Rate**). | Chỉ áp dụng ở **Egress** *(chiều đi ra)* của thiết bị doanh nghiệp. | Giảm mất gói (**Loss**) và làm mượt lưu lượng, nhưng làm tăng **Delay** (và có thể rớt nếu bộ đệm đầy). |

---

### 5.2. Ethernet WAN: Link Speed Versus CIR *(Mạng Ethernet WAN: Tốc độ vật lý và CIR)*

Trong kết nối **Metro Ethernet / Ethernet WAN**, cổng vật lý trên Router doanh nghiệp (**R1 `G0/1`**, **R2 `G0/2`**) thường chạy ở tốc độ **1 Gbps**, nhưng doanh nghiệp chỉ thuê gói băng thông cam kết (**CIR – Committed Information Rate**) là **200 Mbps**.

```text
Khong thay ro gioi han tu goc nhin vat ly:
  --|R1| G0/1 ---------- (WAN Cloud) ---------- G0/2 |R2|--

Thuc te ben trong nha mang (ISP):
            |<------ 200 Mbps CIR ------>|
  --|R1| -- [SW] ------ (WAN) ------ [SW] -- |R2|--
              ^                        ^
              |                        |
       Police to 200 Mbps       Police to 200 Mbps
```

**Vấn đề & Giải pháp:**
1. Hai switch của nhà cung cấp dịch vụ (**SP Switches**) cấu hình **Policing ở mức 200 Mbps** cho lưu lượng đi vào từ **R1** và **R2**.
2. Nếu **R1** truyền ra ở tốc độ vật lý `1 Gbps` mà không kiểm soát, gói tin vượt `200 Mbps` sẽ bị switch của nhà mạng **Drop (Police)** ngẫu nhiên, bao gồm cả các gói quan trọng.
3. Do đó, doanh nghiệp nên cấu hình **Traffic Shaping** ở mức **200 Mbps** trên cổng ra `G0/1` của **R1** (và `G0/2` của **R2**) để giữ lưu lượng không vượt quá **CIR** mà không bị nhà mạng hủy gói bừa bãi.

---

### 5.3. Shaping Queues: Scheduling with LLQ and CBWFQ *(Hàng đợi trong Shaper kết hợp LLQ và CBWFQ)*

Khi cấu hình **Shaping**, **Shaper** hoạt động ngay trước **Output Queuing** (hoặc tích hợp hệ thống hàng đợi riêng bên trong nó). Khi lưu lượng vượt tốc độ định hình (**Shape Rate**), các gói tin bị giữ lại trong các hàng đợi bên trong Shaper và được lập lịch bằng chính **LLQ** và **CBWFQ** để đảm bảo gói thoại vẫn được đi ra trước ở tốc độ Shape Rate.

```text
Router Internals
+---------------------------------------------------------------+
| Forwarding    +-------- Shaper --------+    Output            |
|               | [  ||] --LLQ--\        |    Queuing           |
|   (R1) -----> | [ |||] --------+======>|--> [   |||] -------->|
|               | [||||] -CBWFQ-/  At    |             Transmit |
|               +-----------------+ Shape|                      |
|                                   Rate |                      |
+---------------------------------------------------------------+
```

---

### 5.4. One Second (1000 ms) Shaping Time Interval, Shaping at 20 Percent of Line Rate *(Chu kỳ định hình thời gian và tỷ lệ truyền)*

Bộ **Shaper** không thay đổi tốc độ vật lý tức thời của đường truyền (cổng 1 Gbps vẫn phát bit ở tốc độ 1 Gbps); thay vào đó, nó chia thời gian thành các **khoảng thời gian (Time Interval – $T_c$)** và chỉ cho phép gửi trong một phần thời gian rồi nghỉ (**Wait**).

```text
1 Gbps | Send: 200 ms               Send: 200 ms
       | +-----------+             +-----------+
       | |200 Million| Wait: 800ms |200 Million| Wait: 800ms
       | | Bits Sent |             | Bits Sent |
-------+-------------+-------------+-------------+--------->
      T=0                         T=1s          T=2s
       |<-- 1 Second Time Interval -->|
```

**Phân tích ví dụ trên slide:**
- Đường truyền vật lý có tốc độ **1 Gbps** (1.000 triệu bit/giây), muốn định hình (**Shape**) xuống **20%** công suất (= **200 Mbps**).
- Với chu kỳ chuẩn 1 giây (**1000 ms**): Router phát tối đa **200 triệu bit** ở tốc độ 1 Gbps trong **200 ms đầu**, sau đó ngừng phát (**Wait**) trong **800 ms** còn lại.
- *(Trong thực tế mạng thoại/video, chu kỳ $T_c$ được đặt rất nhỏ, thường từ **4 ms – 10 ms**, để tránh tạo khoảng dừng dài gây giật/trễ cho VoIP.)*

---

## 6. Quản lý tắc nghẽn & Tránh tắc nghẽn *(Congestion Management & Avoidance)*

### 6.1. Tail Drop Concepts with Three Different Scenarios *(Hiện tượng Tail Drop trong 3 kịch bản tắc nghẽn)*

**Tail Drop** là hành vi mặc định khi một hàng đợi bị đầy hoàn toàn: mọi gói tin mới đến sau đều bị vứt bỏ tại đuôi hàng đợi.

```text
(1) Little Congestion  (2) Medium Congestion  (3) Much Congestion
   (Tac nghen it)         (Tac nghen vua)       (Tac nghen nang)

    [       ||]            [    ||||||]           [ ||||||||||]
    [      |||]            [  ||||||||]       +---[|||||||||||]
    [      |||]        +---[||||||||||]       |+--[|||||||||||]
                       |                      ||
                       v Tail Drop            vv Tail Drop
                      \_/                    \_/
```

**Hệ quả của Tail Drop:**
1. **Kịch bản 1 (Little Congestion):** Các hàng đợi còn nhiều chỗ trống $\rightarrow$ không có gói nào bị drop.
2. **Kịch bản 2 (Medium Congestion):** Một hàng đợi chạm ngưỡng đầy $\rightarrow$ các gói đến thêm của hàng đợi đó bị **Tail Drop**.
3. **Kịch bản 3 (Much Congestion):** Nhiều hàng đợi cùng đầy $\rightarrow$ xảy ra **Tail Drop** hàng loạt trên nhiều hàng đợi.
- **Nhược điểm lớn (TCP Global Synchronization):** Khi nhiều phiên **TCP** cùng bị mất gói do **Tail Drop** cùng lúc, tất cả chúng đồng loạt giảm tốc độ cửa sổ tắc nghẽn (**TCP Slow Start**), làm băng thông đường truyền tụt dốc mạnh rồi lại đồng loạt tăng vọt và tắc nghẽn lại theo chu kỳ.

---

### 6.2. Mechanisms of Congestion Avoidance *(Cơ chế Tránh tắc nghẽn – RED / WRED)*

Để ngăn hiện tượng **Tail Drop** và **TCP Global Synchronization**, các cơ chế tránh tắc nghẽn như **RED (Random Early Detection)** và **WRED (Weighted Random Early Detection)** chủ động hủy bỏ ngẫu nhiên một tỷ lệ nhỏ gói tin *trước khi* hàng đợi đầy hẳn. Khi một vài luồng TCP bị drop sớm, chỉ những luồng đó giảm tốc độ, giữ cho toàn bộ đường truyền ổn định.

```text
   Queue Full        -------->  +-----------------------+
                                |      Full Drops       |
                                |  (Huy 100% goi moi)   |
   Maximum Threshold -------->  +-----------------------+
                                |                       |
                                |        % Drops        |
                                |  (Huy ngau nhien %)   |
                                |                       |
   Minimum Threshold -------->  +-----------------------+
                                |       No Drops        |
                                |  (Khong huy goi nao)  |
   Queue Empty       -------->  +-----------------------+
```

**Nguyên lý 3 vùng ngưỡng của WRED/RED:**
1. **Dưới Minimum Threshold (No Drops):** Hàng đợi còn thấp $\rightarrow$ **0% gói bị hủy**, truyền bình thường.
2. **Từ Minimum Threshold đến Maximum Threshold (% Drops):** Hàng đợi bắt đầu cao $\rightarrow$ hủy **ngẫu nhiên theo tỷ lệ phần trăm** tăng dần khi độ dài hàng đợi tiến gần đến ngưỡng tối đa. Với **WRED**, các gói có mức ưu tiên **DSCP/IPP thấp** sẽ có ngưỡng Minimum/Maximum thấp hơn (dễ bị drop sớm hơn) so với gói ưu tiên cao.
3. **Trên Maximum Threshold đến Queue Full (Full Drops):** Hàng đợi chạm ngưỡng tối đa $\rightarrow$ **hủy toàn bộ (100% / Tail Drop)** các gói tin mới đến.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ tiếng Anh *(English Term)* | Giải thích tiếng Việt *(Vietnamese Meaning)* |
| :--- | :--- |
| **Quality of Service (QoS)** | Tập hợp các cơ chế quản lý tài nguyên mạng để ưu tiên lưu lượng quan trọng (thoại, video, ứng dụng lõi). |
| **Per-Hop Behavior (PHB)** | Hành vi xử lý và chuyển tiếp QoS áp dụng tại từng thiết bị mạng (router/switch) trên đường đi gói tin. |
| **Bandwidth / Delay / Jitter / Loss** | Băng thông (bps) / Độ trễ / Biến thiên độ trễ giữa các gói liên tiếp / Tỷ lệ mất gói (%). |
| **Classification** | Phân loại gói tin dựa trên ACL, DSCP, CoS hoặc NBAR2 để áp dụng chính sách QoS phù hợp. |
| **Marking** | Ghi giá trị ưu tiên vào header gói tin/frame (ví dụ: **DSCP**, **IPP**, **CoS**, **TID**, **EXP**). |
| **NBAR2** | Cơ chế nhận diện ứng dụng sâu theo giao thức/chữ ký ứng dụng trên Cisco IOS. |
| **DSCP (DiffServ Code Point)** | Trường **6-bit** trong IP Header (ToS/Traffic Class), cho phép đánh dấu từ `0–63` (gồm nhóm **AF**, **EF**, **CS**). |
| **IP Precedence (IPP)** | Trường đánh dấu cũ dài **3-bit** (`0–7`) trong IP Header; tương ứng với `CS0–CS7` trong DSCP. |
| **Class of Service (CoS / PCP)** | Trường **3-bit** (`0–7`) nằm trong thẻ **IEEE 802.1Q** trên các liên kết VLAN Trunk. |
| **Trust Boundary** | Ranh giới tin cậy nơi thiết bị mạng bắt đầu tin tưởng nhãn QoS đến từ phía trước (ví dụ cổng vào SW1 hoặc IP Phone). |
| **Assured Forwarding (AFxy)** | Nhóm giá trị DSCP gồm 4 lớp hàng đợi (`x=1..4`) và 3 mức rớt gói (`y=1..3`), giá trị $= 8x + 2y$. |
| **Class Selector (CSx)** | 8 giá trị DSCP (`CS0–CS7`: `0, 8, 16, ..., 56`) tương thích ngược với IP Precedence. |
| **CBWFQ** | *Class-Based Weighted Fair Queuing*: Xếp hàng công bằng theo lớp, chia băng thông đảm bảo bằng Round-Robin có trọng số. |
| **LLQ (Low Latency Queuing)** | Kết hợp CBWFQ với một hoặc nhiều **Strict Priority Queue** (luôn gửi trước) kèm built-in policer cho Voice/Video. |
| **Policing** | Giám sát tốc độ lưu lượng (cả Ingress/Egress); gói vượt ngưỡng bị **Drop** hoặc **Re-mark** ngay lập tức. |
| **Shaping** | Định hình tốc độ ở chiều **Egress**; gói vượt ngưỡng được giữ vào bộ đệm (**Buffer**) và gửi ra đều đặn theo **Shape Rate**. |
| **CIR (Committed Information Rate)** | Tốc độ băng thông cam kết thuê từ nhà cung cấp dịch vụ WAN (thường nhỏ hơn tốc độ cổng vật lý). |
| **Tail Drop** | Hành vi hủy toàn bộ gói tin mới đến khi hàng đợi bị đầy hoàn toàn. |
| **WRED (Weighted Random Early Detection)** | Cơ chế tránh tắc nghẽn bằng cách hủy ngẫu nhiên theo trọng số trước khi hàng đợi đầy, tránh **TCP Global Synchronization**. |

---

[← Quay lại Mục lục](../README.md)
