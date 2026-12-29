# Sơ Đồ Ghi Nhớ Toàn Bộ Lệnh Cisco IOS – Bài 1

> **Mẹo nhớ nhanh:** Hãy tưởng tượng Cisco IOS giống như **một tòa nhà 4 tầng**. Muốn chỉnh thứ gì thì phải đi vào **đúng tầng** của nó (nhìn vào **dấu nhắc lệnh** ở đầu dòng để biết mình đang đứng ở đâu).

---

## 1. Bản Đồ 4 Tầng CLI (Đứng ở đâu → Gõ lệnh gì)

```text
┌──────────────────────────────────────────────────────────────────────┐
│ TẦNG 1:  Switch>  hoặc  Router>   (User EXEC — "Đứng ngoài sảnh")    │
│          Chỉ xem cơ bản, KHÔNG sửa cấu hình được.                    │
└──────────────────────────────┬───────────────────────────────────────┘
                               │  Gõ: enable (en)  [Hỏi mật khẩu secret]
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│ TẦNG 2:  SW1#  hoặc  R1#   (Privileged EXEC — "Phòng kiểm tra")      │
│          Chuyên dùng để XEM (show), PING và LƯU cấu hình:            │
│          • show ip interface brief  → Xem nhanh cổng nào up / down   │
│          • show ip route            → Xem bảng định tuyến (Router)   │
│          • show mac address-table   → Xem bảng địa chỉ MAC (Switch)  │
│          • show running-config      → Xem toàn bộ cấu hình đang chạy │
│          • copy run start           → Lưu RAM → NVRAM (khỏi mất)     │
└──────────────────────────────┬───────────────────────────────────────┘
                               │  Gõ: configure terminal (conf t)
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│ TẦNG 3:  SW1(config)# / R1(config)#  (Global — "Bảng điện tổng")     │
│          Chỉnh các cài đặt CHUNG cho toàn thiết bị:                  │
│          • hostname SW1 / R1        → Đặt tên thiết bị               │
│          • no ip domain-lookup      → Gõ sai lệnh không bị treo 30s  │
│          • enable secret cisco123   → Đặt mật khẩu vào Tầng 2 (#)    │
│          • banner motd # ... #      → Dòng cảnh báo khi vừa đăng nhập│
└──────────────┬───────────────────────────────────┬───────────────────┘
               │ Gõ: line console 0                │ Gõ: interface g0/0
               ▼                                   ▼
┌──────────────────────────────┐    ┌──────────────────────────────────┐
│ TẦNG 4A: (config-line)#      │    │ TẦNG 4B: (config-if)#            │
│ "Cổng dây cấu hình Console"  │    │ "Từng cổng mạng LAN/WAN"         │
│ • password cisco             │    │ • description ...                │
│   → Mật khẩu cửa ngoài       │    │   → Ghi chú cổng nối đi đâu      │
│ • login                      │    │ • ip address <IP> <Mask>         │
│   → Bật khóa (không quên!)   │    │   → Đặt IP cho cổng Router       │
│ • logging synchronous        │    │ • no shutdown                    │
│   → Log không chen ngang chữ │    │   → BẬT công tắc cổng lên        │
└──────────────────────────────┘    └──────────────────────────────────┘
```

### Lệnh di chuyển ngược & tắt:
```text
• exit            → Lùi ra ĐÚNG 1 tầng  (ví dụ: Tầng 4 → Tầng 3)
• end (Ctrl + Z)  → Nhảy thẳng về Tầng 2 (#) để show hoặc lưu
• do <lệnh show>  → Đứng ở Tầng 3 hoặc 4 nhưng chạy ké lệnh của Tầng 2
```

---

## 2. Sơ Đồ Lưu Cấu Hình (Tại sao phải gõ `copy run start`?)

```text
[Lệnh bạn vừa gõ] ──▶ RAM (running-config)  ──(copy run start)──▶ NVRAM (startup-config)
                      ⚠ Mất điện là XÓA                           ✔ Mất điện VẪN CÒN
```

---

## 3. Ý Nghĩa Từng Lệnh Theo Ngôn Ngữ Đời Thường

| Nhóm | Lệnh (viết tắt) | Đứng ở tầng nào? | Hiểu nôm na là gì? |
| :--- | :--- | :--- | :--- |
| **Vào/Ra** | `enable` (`en`) | Tầng 1 (`>`) | Mở khóa vào quyền quản trị (Tầng 2 `#`) |
| **Vào/Ra** | `configure terminal` (`conf t`) | Tầng 2 (`#`) | Bắt đầu chế độ sửa cấu hình (Tầng 3) |
| **Vào/Ra** | `exit` | Tầng 3, 4 | Lùi lại 1 tầng |
| **Vào/Ra** | `end` | Tầng 3, 4 | Thoát thẳng về Tầng 2 (`#`) |
| **Cơ bản** | `hostname R1` | Tầng 3 `(config)#` | Đổi tên thiết bị cho khỏi nhầm khi có nhiều máy |
| **Tiện ích** | `no ip domain-lookup` | Tầng 3 `(config)#` | Nếu gõ sai chính tả, Router sẽ **không** đi tìm DNS gây đứng máy 30 giây |
| **Tiện ích** | `logging synchronous` | Tầng 4A `(config-line)#` | Khi có thông báo hệ thống hiện lên, không bị chèn ngang làm đứt dòng lệnh đang gõ |
| **Bảo mật** | `enable secret cisco123` | Tầng 3 `(config)#` | Mật khẩu **cửa trong** (khi gõ `enable`), tự động mã hóa mạnh |
| **Bảo mật** | `line console 0` | Tầng 3 `(config)#` | Chọn cổng Console (cổng cắm dây xanh cấu hình trực tiếp) |
| **Bảo mật** | `password cisco` + `login` | Tầng 4A `(config-line)#` | Đặt mật khẩu **cửa ngoài** và **kích hoạt** việc hỏi mật khẩu (quên `login` là không hỏi!) |
| **Bảo mật** | `banner motd # ... #` | Tầng 3 `(config)#` | Hiện dòng chữ cảnh báo khi ai đó kết nối vào (ký tự `#` đầu và cuối dùng để đóng mở khung chữ) |
| **Cổng mạng** | `interface g0/0` (`int g0/0`) | Tầng 3 `(config)#` | Chọn đúng cổng mạng cần cấu hình (vào Tầng 4B) |
| **Cổng mạng** | `description ...` | Tầng 4B `(config-if)#` | Viết ghi chú cho người quản trị đọc (không ảnh hưởng chạy mạng) |
| **Cổng mạng** | `ip address <IP> <Mask>` | Tầng 4B `(config-if)#` | Gán địa chỉ IP và Subnet Mask cho cổng Router |
| **Cổng mạng** | `no shutdown` (`no shut`) | Tầng 4B `(config-if)#` | **Bật cổng lên** (cổng Router mặc định đang tắt — `shutdown`) |
| **Lưu** | `copy running-config startup-config` (`copy run start` / `wr`) | Tầng 2 (`#`) | Lưu cấu hình từ RAM sang NVRAM để tắt máy không mất |
| **Kiểm tra** | `show ip interface brief` (`sh ip int br`) | Tầng 2 (`#`) | Xem bảng tóm tắt tất cả cổng: IP là gì, đang `up` hay `down` |
| **Kiểm tra** | `show ip route` (`sh ip rou`) | Tầng 2 (`#`) | Xem Router đang biết những dải mạng nào (như bản đồ chỉ đường) |
| **Kiểm tra** | `show mac address-table` | Tầng 2 (`#`) | Xem Switch đã học được địa chỉ MAC nào gắn ở cổng nào |

---

## 4. 3 Cặp Lệnh Hay Bị Nhầm Nhất (Lưu Ý Nhanh)

1. **`password cisco` + `login` (ở `line console 0`)** khác **`enable secret cisco123` (ở `config`)**:
   - `line console 0` = khóa **cửa ngoài** (vừa bấm Enter vào `Switch>` là hỏi).
   - `enable secret` = khóa **cửa trong** (khi gõ `enable` để lên `#`).
2. **`exit`** khác **`end`**:
   - `exit` chỉ lùi **1 bước**; `end` nhảy **thẳng về `#`**.
3. **Tại sao có lúc phải thêm `do` phía trước lệnh `show`?**
   - Vì lệnh `show` thuộc **Tầng 2 (`#`)**. Đang đứng ở Tầng 3 hoặc Tầng 4 mà muốn xem nhanh không cần `exit` thì thêm `do` (ví dụ: `do show ip interface brief`).

---

[← Quay lại Bài 1](01-nen-tang-mang-va-cli.md) | [Bài 2 →](../Bai-02/02-subnetting-ipv4-va-vlsm.md) | [← Trang chủ Repo](../../README.md)
