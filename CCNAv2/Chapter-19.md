# Chapter 19: Understanding Ansible, Puppet, and Chef *(Tìm hiểu Ansible, Puppet và Chef)*

> **Tài liệu học tập CCNA 200-301 (Volume 2)** — Trình bày song ngữ Anh – Việt, tối ưu cho việc đọc trên điện thoại và GitHub.

---

## 1. Mục tiêu chương học (Objectives)

- **Recognize the capabilities of configuration mechanisms Puppet, Chef, and Ansible:** Nhận diện khả năng, kiến trúc và cách thức hoạt động của các công cụ quản lý cấu hình (**Configuration Management Tools**) gồm **Puppet**, **Chef** và **Ansible**.

---

## 2. Trôi dạt cấu hình và Quản lý tập trung (Configuration Drift & Centralized Management)

### 2.1. Hiện tượng trôi dạt cấu hình (Configuration Drift in Branch Routers BR22 and BR33)

Khi các thiết bị mạng được triển khai ban đầu với cấu hình giống nhau, việc kỹ sư đăng nhập thủ công vào từng thiết bị để sửa lỗi hoặc thay đổi nhỏ theo thời gian sẽ làm phát sinh **Configuration Drift** (*trôi dạt / sai lệch cấu hình*).

```text
                        +-------------------------+
                        |      BR22 (Unique)      |
                        |   Cấu hình riêng biệt   |
                        +-------------------------+
   Routers'             +-------------------------+
   running-config  ==>  |      BR33 (Unique)      |
                        |   Cấu hình riêng biệt   |
                        +-------------------------+
                        +-------------------------+
                        |     Other Branches      |
                        |  Consistent (Nhất quán) |
                        +-------------------------+
```

- **BR22** và **BR33** có `running-config` khác biệt (**Unique**) so với chuẩn chung.
- **Other Branches** vẫn giữ được cấu hình đồng nhất (**Consistent**).

---

### 2.2. Sao chép cấu hình thiết bị về vị trí tập trung (Copying Device Configurations to a Central Location)

Để kiểm soát thay đổi và cộng tác hiệu quả, cấu hình của các thiết bị được sao chép và lưu trữ tại một thư mục tập trung (**Central Location**, thường kết hợp với hệ thống quản lý phiên bản như **Git**).

```text
  [BR21] ---\      +-----------------+
             \     |    BR21.txt     | <---> Alice
  [BR22] -----+--> |    BR22.txt     | <---> Bob
             /     |    BR23.txt     | <---> Chris
  [BR23] ---/      |       ...       |
                   +-----------------+
                         Folder
```

- Nhiều kỹ sư mạng (**Alice**, **Bob**, **Chris**) cùng truy cập vào thư mục chứa tệp cấu hình (`BR21.txt`, `BR22.txt`, `BR23.txt`, ...) thay vì sửa trực tiếp rời rạc trên từng router.

---

### 2.3. Hiển thị sự khác biệt tệp trên GitHub (Showing File Differences in GitHub)

Khi sử dụng **Version Control System** (như **Git / GitHub**), hệ thống hiển thị chính xác những dòng nào đã bị xóa (**Lines with Removals**, ký hiệu `-`) và những dòng nào được thêm vào (**Lines with Additions**, ký hiệu `+`) trong mỗi lần **commit**.

```text
WendellOdom committed 6 days ago [Verified]
Showing 1 changed file with 2 additions and 2 deletions.
File: BR1.txt
```

```diff
@@ -5,6 +5,6 @@ router ospf 1
   router-id 1.1.1.1
   !
   interface gigabitethernet0/0
-  description connected to SW1
-  ip address 10.1.1.1 255.255.255.0
+  description connected to SW2
+  ip address 10.1.22.1 255.255.255.0
```

- **Lines with Removals (`-`):** Các dòng bị xóa (`description connected to SW1` và `ip address 10.1.1.1 255.255.255.0`).
- **Lines with Additions (`+`):** Các dòng được thêm mới (`description connected to SW2` và `ip address 10.1.22.1 255.255.255.0`).

---

### 2.4. Đẩy cấu hình tập trung xuống thiết bị từ xa (Pushing Centralized Configuration to a Remote Device)

Thay vì chỉnh sửa trực tiếp trên thiết bị, kỹ sư chỉnh sửa tệp cấu hình chuẩn (**Ideal Configuration**) ở hệ thống trung tâm rồi đẩy (**Push**) xuống thiết bị mạng.

```text
                                       (1) Edits
                                     +------------+
                                     v            |
  [BR21] <--- (2) Apply <--- ( Network ) <--- [BR21 Ideal]
    |
   (3) copy run start
```

**Quy trình 3 bước:**
1. **(1) Edits:** Kỹ sư mạng chỉnh sửa tệp cấu hình lý tưởng (`BR21 Ideal`) tại máy chủ quản lý tập trung.
2. **(2) Apply:** Hệ thống gửi/áp dụng cấu hình mới qua mạng tới router **BR21**.
3. **(3) `copy run start`:** Lưu cấu hình đang chạy (`running-config`) vào bộ nhớ khởi động (`startup-config`) trên **BR21**.

---

### 2.5. Giám sát cấu hình (Configuration Monitoring)

Các công cụ quản lý cấu hình (**Config Management**) liên tục kiểm tra xem cấu hình thực tế trên thiết bị có khớp với cấu hình chuẩn (**Ideal**) hay không để phát hiện **Configuration Drift**.

```text
+------------------+                  +-------------------------+
|   Router BR21    |  (1) show run    |    Config Management    |
|                  | <--------------- |  +-------------------+  |
| +--------------+ |                  |  | Running-config    |  |
| |running-config| |  (2) Trả kết quả |  | (copy)            |  |
| +--------------+ | ---------------> |  +-------------------+  |
|                  |                  |            ^            |
|                  |                  |            | (3) compare|
|                  |                  |            v            |
|                  |                  |  +-------------------+  |
|                  |                  |  |    BR21 Ideal     |  |
|                  |                  |  +-------------------+  |
+------------------+                  +-------------------------+
```

**Quy trình giám sát:**
1. **(1) `show run`:** Hệ thống **Config Management** gửi yêu cầu lấy cấu hình đang chạy từ **Router BR21**.
2. **(2) Lấy bản sao:** Router **BR21** gửi `running-config` về lưu dưới dạng `Running-config (copy)`.
3. **(3) `compare`:** Hệ thống so sánh `Running-config (copy)` với `BR21 Ideal` để phát hiện sai lệch.

---

## 3. Mẫu cấu hình và Biến (Configuration Templates & Variables)

### 3.1. Ví dụ cấu hình Router BR1 với các giá trị riêng biệt (Router BR1 Configuration, with Unique Values Highlighted)

Trong cấu hình Cisco IOS của một router chi nhánh (**BR1**), phần lớn cú pháp lệnh giống nhau giữa các chi nhánh, chỉ khác một số giá trị riêng biệt (**Unique Values**):

```ios
hostname BR1
!
interface GigabitEthernet0/0
 ip address 10.1.1.1 255.255.255.0
 ip ospf 1 area 11
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/1/0
 ip address 10.1.12.1 255.255.255.0
 ip ospf 1 area 11
!
router ospf 1
 router-id 1.1.1.1
```

**Các giá trị riêng biệt (Unique Values) được đánh dấu trên slide:**
- Tên thiết bị: `BR1`
- Địa chỉ IP & Subnet Mask cổng `G0/0`: `10.1.1.1 255.255.255.0`
- Địa chỉ IP & Subnet Mask cổng `G0/1/0`: `10.1.12.1 255.255.255.0`
- OSPF Process ID: `1` (trong `ip ospf 1` và `router ospf 1`)
- OSPF Area: `11` (trong `area 11`)
- OSPF Router ID: `1.1.1.1`

---

### 3.2. Khái niệm Mẫu cấu hình và Biến (Concept: Configuration Templates and Variables)

Thay vì viết tay toàn bộ file cấu hình cho từng router, ta dùng **1 mẫu chung (Template)** kết hợp với **tệp biến riêng (Variables)** của từng router để sinh ra **cấu hình lý tưởng (Ideal)** tương ứng.

```text
+------------+       +----------------+       +-----------------+
| BR21 Ideal | <-(1)-| BR21 Variables | <-(1)-+                 |
+------------+       +----------------+       |                 |
                                              |                 |
+------------+       +----------------+       | Template:       |
| BR22 Ideal | <-(2)-| BR22 Variables | <-(2)-| Branch Router   |
+------------+       +----------------+       |                 |
                                              |                 |
+------------+       +----------------+       |                 |
| BR23 Ideal | <-(3)-| BR23 Variables | <-(3)-+                 |
+------------+       +----------------+       +-----------------+
```

- **Luồng (1):** `Template: Branch Router` + `BR21 Variables` → `BR21 Ideal`
- **Luồng (2):** `Template: Branch Router` + `BR22 Variables` → `BR22 Ideal`
- **Luồng (3):** `Template: Branch Router` + `BR23 Variables` → `BR23 Ideal`

---

### 3.3. Mẫu Jinja2 với các biến (Jinja2 Template with Variables Based on Previous Example)

**Jinja2** là ngôn ngữ tạo mẫu (**Template Engine**) phổ biến (thường dùng với **Ansible** và Python). Các biến được đặt trong cặp ngoặc nhọn kép `{{tên_biến}}`:

```jinja2
hostname {{hostname}}
!
interface GigabitEthernet0/0
 ip address {{address1}} {{mask1}}
 ip ospf {{OSPF_PID}} area {{area}}
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/1/0
 ip address {{address2}} {{mask2}}
 ip ospf {{OSPF_PID}} area {{area}}
!
router ospf {{OSPF_PID}}
 router-id {{RID}}
```

*Chú thích:* Khi biên dịch (**Render**), các thẻ như `{{hostname}}`, `{{address1}}`, `{{mask1}}`, `{{OSPF_PID}}`, `{{area}}`, `{{address2}}`, `{{mask2}}`, `{{RID}}` sẽ được thay thế tự động bằng giá trị thực từ tệp biến.

---

### 3.4. Tệp biến YAML dựa trên ví dụ trước (YAML Variables File Based on Previous Example)

Các giá trị cụ thể cho **Router BR1** được lưu trong tệp định dạng **YAML** (*YAML Ain't Markup Language*), bắt đầu bằng `---` và tổ chức theo cặp `key: value`:

```yaml
---
hostname: BR1
address1: 10.1.1.1
mask1: 255.255.255.0
address2: 10.1.12.1
mask2: 255.255.255.0
RID: 1.1.1.1
area: '11'
OSPF_PID: '1'
```

*Chú thích:* Giá trị `'11'` và `'1'` được đặt trong dấu nháy đơn để đảm bảo trình phân tích YAML hiểu chúng là chuỗi ký tự (**String**) khi cần thiết.

---

## 4. Các tệp thành phần và Mô hình hoạt động của Ansible, Puppet, Chef

### 4.1. Các tệp quan trọng dùng trong công cụ quản lý cấu hình (Important Files Used by Configuration Management Tools)

Hầu hết các công cụ tự động hóa cấu hình đều dựa trên 4 nhóm tệp cốt lõi:

```text
Devices               +-----------------------------------------+
[R1]  <---+           |            Config Management            |
[R2]  <---+--(Cloud)--| +-----------+   Subset    +-----------+ |
[SW1] <---+           | |  Actions  | <---------- |   Hosts   | |
[SW2] <---+           | |     +     | <---------- | Templates | |
                      | |  Program  | <---------- | Variables | |
                      | +-----------+             +-----------+ |
                      +-----------------------------------------+
```

| Thành phần (Component) | Vai trò (Role) |
| :--- | :--- |
| **Hosts** | Danh sách các thiết bị mạng mục tiêu (có thể chọn lọc theo nhóm con — **Subset**). |
| **Templates** | Các tệp mẫu cấu hình chứa biến (ví dụ: mẫu **Jinja2**). |
| **Variables** | Các tệp chứa giá trị biến cụ thể cho từng thiết bị hoặc nhóm thiết bị (ví dụ: **YAML**). |
| **Actions + Program** | Tệp kịch bản liệt kê các hành động cần thực thi và chương trình điều khiển gửi cấu hình tới `R1`, `R2`, `SW1`, `SW2`. |

---

### 4.2. Mô hình Đẩy của Ansible (Ansible Push Model)

**Ansible** hoạt động theo kiến trúc **Agentless** (*không cần cài đặt phần mềm agent trên thiết bị mạng*) và sử dụng mô hình **Push** (*máy chủ điều khiển chủ động đẩy cấu hình xuống thiết bị*).

```text
            (1) Build files
           +-----------------------------------------+
           |           Ansible Control Node          |
  SSH      | +------------+   Subset  +------------+ |
[R1] <---- | |  Playbook  | <-------- | Inventory  | |
  (3)      | |            | <-------- | Templates  | |
Push       | | (2) Run    | <-------- | Variables  | |
Config     | | Playbook   |           +------------+ |
           | +------------+                          |
           +-----------------------------------------+
```

**Các thành phần và quy trình của Ansible:**
- **Ansible Control Node:** Máy chủ điều khiển trung tâm cài đặt Ansible (chạy trên Linux/macOS).
- **Inventory:** Tệp danh sách các thiết bị mục tiêu (tương ứng với *Hosts*), cho phép chọn một tập con (**Subset**) thiết bị để tác động.
- **Playbook:** Tệp định dạng **YAML** liệt kê các hành động (**Tasks/Actions**) cần thực hiện.
- **Templates & Variables:** Cung cấp mẫu cấu hình (Jinja2) và biến (YAML) cho Playbook.
- **Quy trình 3 bước:**
  1. **(1) Build files:** Xây dựng các tệp `Playbook`, `Inventory`, `Templates`, `Variables`.
  2. **(2) Run Playbook:** Chạy Playbook trên **Ansible Control Node**.
  3. **(3) Push Config:** Ansible chủ động kết nối tới thiết bị (`R1`) qua **SSH** (hoặc **NETCONF**) để đẩy cấu hình xuống thiết bị.

---

### 4.3. Hoạt động có Agent và không Agent đối với Puppet (Agent-based and Agentless Operation for Puppet)

**Puppet** mặc định sử dụng mô hình có **Agent** (**Agent-based**), nhưng với các thiết bị mạng không cài được agent trực tiếp lên hệ điều hành thiết bị, Puppet hỗ trợ thêm cơ chế dùng **External Proxy Agent**.

```text
  Internal
  Agent
  [R1] --- [API] ---------------------+
                                      |   +---------------+
                                      +---| Puppet Master |
  [R2] <--SSH--> [External] -- [API] -+   |  [Manifest]   |
                 [ Agent  ]               +---------------+
```

- **Agent-based (Internal Agent — ví dụ R1):** Thiết bị mạng hỗ trợ cài đặt **Puppet Agent** ngay bên trong thiết bị (**in-device agent**) và giao tiếp trực tiếp qua **API** (HTTP/REST) với **Puppet Master** (nơi lưu **Manifest**).
- **Agentless trên thiết bị / External Proxy Agent (ví dụ R2):** Khi `R2` không thể cài agent nội bộ, một máy chủ trung gian (**External Agent / Proxy Agent**) sẽ chạy Puppet Agent thay cho `R2`. Proxy Agent giao tiếp với **Puppet Master** qua **API** và đẩy cấu hình xuống `R2` qua **SSH**.

---

### 4.4. Mô hình Kéo với Puppet (Pull Model with Puppet)

Khác với Ansible (**Push**), **Puppet** hoạt động theo mô hình **Pull** (*thiết bị/agent chủ động kéo cấu hình từ máy chủ trung tâm*).

```text
              (1) Build files
             +-----------------------------------------+
             |              Puppet Master              |
             | +----------+             +------------+ |
  (2)        | |          | <---------- | Templates  | |
Start        | |          |             +------------+ |
Agent        | | Manifest |             +------------+ |
 [R1] <===== | |          | <---------- | Variables  | |
  (3) Pull   | +----------+             +------------+ |
      Details+-----------------------------------------+
  (4) Pull
      Config
```

**Quy trình 4 bước của Puppet Pull Model:**
1. **(1) Build files:** Quản trị viên xây dựng các tệp **Manifest**, **Templates** và **Variables** trên **Puppet Master**.
2. **(2) Start Agent:** Khởi chạy tiến trình **Puppet Agent** trên thiết bị (`R1`) (hoặc chạy định kỳ theo lịch).
3. **(3) Pull Details:** Agent liên hệ với **Puppet Master** để trao đổi/lấy thông tin chi tiết cần thiết nhằm xác định trạng thái mong muốn.
4. **(4) Pull Config:** Agent kéo (**Pull**) cấu hình đã biên dịch từ **Puppet Master** về (qua **HTTP/REST**) và áp dụng lên thiết bị `R1`.

---

## 5. So sánh Ansible, Puppet và Chef (Comparing Ansible, Puppet, and Chef)

Bảng tổng hợp các đặc điểm quan trọng nhất cần ghi nhớ cho kỳ thi **CCNA 200-301**:

| Action *(Tiêu chí / Hoạt động)* | Ansible | Puppet | Chef |
| :--- | :--- | :--- | :--- |
| **Term for the file that lists actions**<br>*(Tên gọi tệp liệt kê các hành động)* | **Playbook** | **Manifest** | **Recipe, Runlist** |
| **Protocol to network device**<br>*(Giao thức tới thiết bị mạng)* | **SSH, NETCONF** | **HTTP (REST)** | **HTTP (REST)** |
| **Uses agent or agentless model**<br>*(Mô hình có agent hay không agent)* | **Agentless** | **Agent\*** | **Agent** |
| **Push or pull model**<br>*(Mô hình đẩy hay kéo)* | **Push** | **Pull** | **Pull** |

> **\* Lưu ý (Note):** *Puppet can use an in-device agent or an external proxy agent for network devices.* — **Puppet** có thể sử dụng một **agent tích hợp bên trong thiết bị** (*in-device agent*) hoặc một **proxy agent bên ngoài** (*external proxy agent*) đối với các thiết bị mạng.

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ tiếng Anh (English Term) | Giải thích tiếng Việt (Vietnamese Meaning) |
| :--- | :--- |
| **Configuration Drift** | Sự trôi dạt / sai lệch cấu hình theo thời gian so với chuẩn ban đầu |
| **Ideal Configuration** | Tệp cấu hình lý tưởng (chuẩn mực) được lưu tập trung cho từng thiết bị |
| **Configuration Monitoring** | Giám sát cấu hình — lấy `running-config` về so sánh với cấu hình chuẩn |
| **Template (Jinja2)** | Tệp mẫu cấu hình chứa các biến giữ chỗ (ví dụ `{{hostname}}`) |
| **Variables (YAML)** | Tệp định nghĩa giá trị biến cụ thể cho từng thiết bị theo cú pháp YAML |
| **Agentless** | Mô hình không cần cài đặt phần mềm agent trên thiết bị mạng đích (Ansible) |
| **Agent-based** | Mô hình yêu cầu có phần mềm agent chạy trên thiết bị hoặc proxy (Puppet, Chef) |
| **External Proxy Agent** | Máy chủ chạy agent trung gian thay cho thiết bị mạng không cài được agent |
| **Push Model** | Mô hình đẩy — máy chủ điều khiển chủ động đẩy cấu hình xuống thiết bị (Ansible) |
| **Pull Model** | Mô hình kéo — agent trên thiết bị chủ động kéo cấu hình từ máy chủ về (Puppet, Chef) |
| **Control Node** | Máy chủ điều khiển trung tâm trong kiến trúc Ansible |
| **Inventory** | Tệp liệt kê danh sách các thiết bị mạng được Ansible quản lý |
| **Playbook** | Tệp kịch bản liệt kê các tác vụ/hành động cấu hình trong Ansible (viết bằng YAML) |
| **Puppet Master** | Máy chủ quản lý trung tâm lưu trữ Manifest và cấp phát cấu hình trong Puppet |
| **Manifest** | Tệp mô tả trạng thái và hành động cấu hình mong muốn trong Puppet |
| **Recipe / Runlist** | Tệp/danh sách mô tả các bước và thứ tự thực thi cấu hình trong Chef |

---

[← Quay lại Mục lục](../README.md)
