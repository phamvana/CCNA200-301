# Bộ 20 Bài Tập Luyện Phản Xạ Tính Nhanh Subnetting & VLSM

> **Cách luyện hiệu quả:** Tự kẻ **bảng mini 4 dòng** ra giấy nháp trong 15 giây, bấm giờ giải lần lượt từng cấp độ (mục tiêu **< 45 giây/câu**). Bạn có thể tự đối chiếu bằng mục **Đáp án ẩn** ở cuối trang hoặc gõ vào Google Docs rồi gửi tôi chấm chi tiết!

```text
Bit mượn :    1    2    3    4    5    6    7    8
Octet 4  :  /25  /26  /27  /28  /29  /30  /31  /32
Octet 3  :  /17  /18  /19  /20  /21  /22  /23  /24
Bước nhảy:  128   64   32   16    8    4    2    1
Mask     :  128  192  224  240  248  252  254  255
```

---

## Cấp Độ 1: Chia Octet 4 (`/25` → `/30`) — Mục tiêu < 30 giây/câu

Tìm **Subnet Mask đầy đủ**, **Network ID**, **Broadcast**, và **Dải Host dùng được** cho mỗi địa chỉ sau:

1. `192.168.10.45/26`
2. `192.168.5.140/27`
3. `192.168.100.213/28`
4. `10.0.0.19/29`
5. `172.16.1.101/30`

---

## Cấp Độ 2: So Sánh Subnet & Bắt Bẫy Địa Chỉ Không Hợp Lệ

6. Hai máy tính `192.168.1.94/27` và `192.168.1.97/27` có nằm **cùng một mạng con** không? Tại sao?
7. Hai máy tính `10.1.1.135/25` và `10.1.1.250/25` có nằm **cùng một mạng con** không? Tại sao?
8. Gán địa chỉ `192.168.20.111/28` cho một máy tính có hợp lệ không? Tại sao?
9. Gán địa chỉ `192.168.50.128/26` cho một máy tính có hợp lệ không? Tại sao?
10. *(Bẫy CCNA!)* Gán địa chỉ `192.168.10.128/23` cho một máy tính có hợp lệ không? Tại sao?

---

## Cấp Độ 3: Chia Octet 3 (`/17` → `/23`) — Chuẩn Đề Thi CCNA

Tìm **Subnet Mask đầy đủ**, **Network ID**, **Broadcast**, và **Dải Host dùng được** cho mỗi địa chỉ sau:

11. `172.16.35.100/20`
12. `10.20.75.200/21`
13. `172.31.140.5/19`
14. `10.50.19.250/22`
15. `172.20.200.1/18`

---

## Cấp Độ 4: Chọn Mask Tối Ưu, FLSM & VLSM Thực Chiến

16. Một phòng ban cần đúng **500 máy tính** trong 1 subnet duy nhất. Nên chọn **Prefix (`/xx`)** và **Subnet Mask** nào để ít lãng phí IP nhất?
17. Từ dải mạng `192.168.1.0/24`, cần chia thành **ít nhất 6 mạng con bằng nhau (FLSM)**. Cần mượn mấy bit? Prefix mới là gì? Mỗi mạng con chứa được tối đa bao nhiêu host?
18. Từ dải `10.10.0.0/16`, cần chia thành các subnet sao cho **mỗi subnet chứa được ít nhất 1.000 máy**. Prefix phù hợp nhất là gì và chia được tổng cộng bao nhiêu subnet như vậy?
19. *(Bài toán VLSM)* Cho dải mạng gốc **`192.168.30.0/24`**. Hãy chia tối ưu cho 4 vùng mạng sau (tìm Network ID, Prefix, Dải Host và Broadcast cho từng vùng):
    - **LAN A:** 100 máy
    - **LAN B:** 55 máy
    - **LAN C:** 20 máy
    - **WAN (R1–R2):** 2 máy
20. *(Bẫy kinh điển CCNA!)* Địa chỉ `172.16.17.0/22` có thể gán cho một máy tính (Host) được không? Giải thích rõ!

---

## Đáp Án Đối Chiếu Nhanh *(Bấm để mở sau khi tự giải)*

<details>
<summary>Bấm để xem đáp án Câu 1 – Câu 5 (Cấp độ 1)</summary>

| Câu | Địa chỉ | Subnet Mask | Network ID | Dải Host dùng được | Broadcast |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | `192.168.10.45/26` | `255.255.255.192` | `192.168.10.0` | `.1` – `.62` (62) | `192.168.10.63` |
| **2** | `192.168.5.140/27` | `255.255.255.224` | `192.168.5.128` | `.129` – `.158` (30) | `192.168.5.159` |
| **3** | `192.168.100.213/28` | `255.255.255.240` | `192.168.100.208` | `.209` – `.222` (14) | `192.168.100.223` |
| **4** | `10.0.0.19/29` | `255.255.255.248` | `10.0.0.16` | `.17` – `.22` (6) | `10.0.0.23` |
| **5** | `172.16.1.101/30` | `255.255.255.252` | `172.16.1.100` | `.101` – `.102` (2) | `172.16.1.103` |

</details>

<details>
<summary>Bấm để xem đáp án Câu 6 – Câu 10 (Cấp độ 2)</summary>

- **Câu 6:** **KHÁC subnet.** `/27` (nhảy `32`): `.94` thuộc `192.168.1.64/27` (`.65–.94`), còn `.97` thuộc `192.168.1.96/27` (`.97–.126`).
- **Câu 7:** **CÙNG subnet.** `/25` (nhảy `128`): cả `.135` và `.250` đều thuộc `10.1.1.128/25` (dải Host `.129–.254`).
- **Câu 8:** **KHÔNG hợp lệ.** `/28` (nhảy `16`): `192.168.20.111` là địa chỉ **Broadcast** của mạng `192.168.20.96/28` (mạng kế tiếp `.112`).
- **Câu 9:** **KHÔNG hợp lệ.** `/26` (nhảy `64`): `192.168.50.128` là địa chỉ **Network ID**.
- **Câu 10:** **HỢP LỆ!** `/23` (nhảy `2` ở octet 3): Network ID là `192.168.10.0`, Broadcast là `192.168.11.255` → `192.168.10.128` nằm giữa dải Host (`192.168.10.1` – `192.168.11.254`).

</details>

<details>
<summary>Bấm để xem đáp án Câu 11 – Câu 15 (Cấp độ 3)</summary>

| Câu | Địa chỉ | Subnet Mask | Network ID | Dải Host dùng được | Broadcast |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **11** | `172.16.35.100/20` | `255.255.240.0` | `172.16.32.0` | `172.16.32.1` – `172.16.47.254` | `172.16.47.255` |
| **12** | `10.20.75.200/21` | `255.255.248.0` | `10.20.72.0` | `10.20.72.1` – `10.20.79.254` | `10.20.79.255` |
| **13** | `172.31.140.5/19` | `255.255.224.0` | `172.31.128.0` | `172.31.128.1` – `172.31.159.254` | `172.31.159.255` |
| **14** | `10.50.19.250/22` | `255.255.252.0` | `10.50.16.0` | `10.50.16.1` – `10.50.19.254` | `10.50.19.255` |
| **15** | `172.20.200.1/18` | `255.255.192.0` | `172.20.192.0` | `172.20.192.1` – `172.20.255.254` | `172.20.255.255` |

</details>

<details>
<summary>Bấm để xem đáp án Câu 16 – Câu 20 (Cấp độ 4)</summary>

- **Câu 16:** **`/23`** (`255.255.254.0`) — vì $2^9 - 2 = 510 \ge 500$ (nếu dùng `/24` chỉ được 254 máy).
- **Câu 17:** Mượn **3 bit** ($2^3 = 8 \ge 6$) → Prefix mới **`/27`** (`255.255.255.224`) → mỗi mạng con chứa tối đa **`30` host** ($2^5 - 2$).
- **Câu 18:** Cần $2^{10} - 2 = 1022 \ge 1000$ → Prefix **`/22`** (`255.255.252.0`). Mượn `22 - 16 = 6` bit → tạo được **$2^6 = 64$ subnet**.
- **Câu 19 (VLSM `192.168.30.0/24`):**
  1. **LAN A (100 máy):** `192.168.30.0/25` (`255.255.255.128`) | Host `.1` – `.126` | BC `.127`
  2. **LAN B (55 máy):** `192.168.30.128/26` (`255.255.255.192`) | Host `.129` – `.190` | BC `.191`
  3. **LAN C (20 máy):** `192.168.30.192/27` (`255.255.255.224`) | Host `.193` – `.222` | BC `.223`
  4. **WAN (2 máy):** `192.168.30.224/30` (`255.255.255.252`) | Host `.225` – `.226` | BC `.227`
- **Câu 20:** **HOÀN TOÀN HỢP LỆ!** `/22` có bước nhảy `4` ở octet 3 (`0, 4, 8, 12, 16, 20`) → Network ID là `172.16.16.0`, Broadcast là `172.16.19.255`. Địa chỉ `172.16.17.0` nằm giữa dải Host (`172.16.16.1` – `172.16.19.254`) nên gán cho máy tính bình thường (đừng nhìn đuôi `.0` mà vội loại!).

</details>

---

[← Quay lại Bài 2](02-subnetting-ipv4-va-vlsm.md) | [← Trang chủ Repo](../../README.md)
