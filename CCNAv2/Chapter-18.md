# Chapter 18: Understanding REST and JSON *(Hiểu về REST và JSON)*

> **Nguồn:** CCNA 200-301, Volume 2 — Chapter 18  
> **Phạm vi:** Nguyên lý hoạt động của **REST-based APIs** (**CRUD**, **HTTP Verbs**, **URI**), cấu trúc dữ liệu lập trình cơ bản (**List**, **Dictionary**), **Data Serialization** và cách đọc hiểu định dạng **JSON** (so sánh với **XML** và **YAML**).

---

## Mục tiêu bài học (Objectives)

Sau chương này, bạn sẽ nắm được:
- **Mô tả các đặc điểm của API dựa trên REST (REST-based APIs):** Mô hình **CRUD**, các phương thức **HTTP Verbs**, cấu trúc **URI** và cách mã hóa dữ liệu (**Data Encoding**).
- **Đọc và giải thích dữ liệu mã hóa JSON (Interpret JSON encoded data):** Nhận diện **JSON Object**, **JSON Array**, các cặp **Key:Value** và cấu trúc lồng nhau (**Nested Structures**).

---

## 1. Cơ chế Client/Server với REST *(Client/Server Operation with REST)*

**REST (Representational State Transfer)** là một kiểu kiến trúc phần mềm cho phép các ứng dụng giao tiếp với nhau qua mạng bằng giao thức **HTTP/HTTPS**. Mô hình giao tiếp tuân theo kiến trúc **Client/Server**:

```text
+-------------+       (1) IP | TCP | HTTP        +-------------+
|             |       [Verb] + [URI]             |             |
| REST Client | -------------------------------> | REST Server |
| [ API Call ]|                                  |  [  API  ]  |
|             | <------------------------------- |             |
+-------------+       (3) IP | TCP | HTTP        +-------------+
                      [Return Code] + [Data]           (2)
```
*(Sơ đồ luồng giao tiếp REST Client/Server — Slide 3)*

**Giải thích từng bước hoạt động:**
1. **Bước 1 — Gửi yêu cầu (Request):** **REST Client** thực hiện một lời gọi **API Call**. Yêu cầu được đóng gói qua **IP** và **TCP** với phần **HTTP Header** chứa **Verb** (hành động cần làm) và **URI** (định danh tài nguyên trên server).
2. **Bước 2 — Xử lý tại Server (Processing):** **REST Server** tiếp nhận gói tin, chuyển qua lớp **API** nội bộ để truy xuất, tạo mới, cập nhật hoặc xóa tài nguyên theo yêu cầu.
3. **Bước 3 — Trả phản hồi (Response):** **REST Server** gửi phản hồi **HTTP** về cho **REST Client**, bao gồm **Return Code** (mã trạng thái HTTP như `200 OK`, `404 Not Found`) và phần **Data** (dữ liệu kết quả, thường ở định dạng **JSON** hoặc **XML**).

---

## 2. Biến và Cấu trúc Dữ liệu cơ bản trong Python *(Variables & Data Structures in Python)*

Để hiểu cách **API** trao đổi dữ liệu, chương này minh họa bằng ngôn ngữ **Python** với các biến đơn lẻ, danh sách (**List**) và từ điển (**Dictionary**).

### 2.1. Chương trình Python đơn giản *(Simple Python Program That Shows a Product)*

```python
'''
Sample program to multiply two numbers and display the result
'''
x = 3
y = -4
z = 1.247
heading = "The product is "
print(heading,x*y)
```
- `x = 3`, `y = -4`: Các biến kiểu số nguyên (**Integer**).
- `z = 1.247`: Biến kiểu số thực (**Float**).
- `heading = "The product is "`: Biến kiểu chuỗi ký tự (**String**).
- `print(heading,x*y)`: Tính tích `x * y` (`-12`) và in ra cùng chuỗi tiêu đề.

### 2.2. Biến List và Dictionary trong Python *(Sample List and Dictionary Variables)*

```python
# Variable list1 is a list in Python (called an array in Java)
list1 = ["g0/0", "g0/1", "g0/2"]

# Variable dict1 is a dictionary (called an associative array in Java)
dict1 = {"config_speed":'auto', "config_duplex":"auto", "config_ip":"10.1.1.1"}
```
- **`list1`** là một **List** (trong Java/JSON gọi là **Array**): lưu danh sách các giá trị có thứ tự, nằm trong cặp dấu ngoặc vuông `[...]`.
- **`dict1`** là một **Dictionary** (trong Java gọi là *associative array*, trong JSON gọi là **Object**): lưu các cặp **Key:Value**, nằm trong cặp dấu ngoặc nhọn `{...}`.

### 2.3. Cấu trúc dữ liệu List và Dictionary *(List & Dictionary Data Structures)*

```text
Cấu trúc List (Mảng các phần tử):
              +------------------+
              |     elements     |
              |  +------------+  |
   list1 ---> |  |   "g0/0"   |  |
              |  +------------+  |
              |  |   "g0/1"   |  |
              |  +------------+  |
              |  |   "g0/2"   |  |
              |  +------------+  |
              +------------------+

Cấu trúc Dictionary (Các cặp Key:Value):
              +--------------------------------+
              |         Key:Value Pairs        |
              |  +--------------------------+  |
   dict1 ---> |  | config_speed  --> auto   |  |
              |  +--------------------------+  |
              |  | config_duplex --> auto   |  |
              |  +--------------------------+  |
              |  | config_ip     --> 10.1.1.1|  |
              |  +--------------------------+  |
              +--------------------------------+
```
*(Minh họa cấu trúc List và Dictionary — Slide 6 & 7)*

---

## 3. HTTP Verb, CRUD và Cấu trúc URI *(HTTP Verbs, CRUD & URI Structure)*

### 3.1. HTTP Verb và URI trong HTTP Request Header

Khi **REST Client** gửi gói tin yêu cầu, thông tin điều khiển API nằm ngay trong **HTTP Request Header**:

```text
|<------------------------ HTTP ------------------------->|
+----+-----+----------------+---------------+-------------+
| IP | TCP | Request Header | Other Headers |    Data     |
+----+-----+----------------+---------------+-------------+
              ^         ^           ^
              |         |           |
            Verb       URI     Some API
                              Parameters
```
*(Cấu trúc gói tin HTTP Request trong REST API — Slide 8)*

- **Request Header:** Chứa **HTTP Verb** (hành động) và **URI** (đường dẫn tới tài nguyên).
- **Other Headers:** Chứa các tham số API bổ sung (**API Parameters**), ví dụ như thông tin xác thực (**Authentication Token**), định dạng dữ liệu chấp nhận (`Accept: application/json`).
- **Data (Body):** Dữ liệu gửi kèm (thường có trong `POST`, `PUT`, `PATCH`).

### 3.2. So sánh hành động CRUD với REST (HTTP) Verbs *(Comparing CRUD Actions to REST Verbs)*

| Hành động *(Action)* | Thuật ngữ CRUD *(CRUD Term)* | Động từ REST / HTTP *(REST HTTP Verb)* | Giải thích Tiếng Việt |
| :--- | :--- | :--- | :--- |
| Create new data structures and variables | **Create** *(Tạo mới)* | **`POST`** | Tạo mới cấu trúc dữ liệu hoặc tài nguyên trên server. |
| Read (retrieve) variable names, structures, and values | **Read** *(Đọc / Truy xuất)* | **`GET`** | Đọc/lấy tên biến, cấu trúc và giá trị hiện có (không làm thay đổi dữ liệu). |
| Update or replace values of some variable | **Update** *(Cập nhật)* | **`PATCH`**, **`PUT`** | Cập nhật một phần (`PATCH`) hoặc thay thế toàn bộ (`PUT`) giá trị của tài nguyên. |
| Delete some variables and data structures | **Delete** *(Xóa)* | **`DELETE`** | Xóa các biến hoặc tài nguyên chỉ định trên server. |

> **Mẹo nhớ thi CCNA:** **C**reate = `POST` | **R**ead = `GET` | **U**pdate = `PUT`/`PATCH` | **D**elete = `DELETE`.

### 3.3. Mỗi tài nguyên API có một URI riêng *(One URI for Each API Resource)*

```text
+---------------+            +------------------------------+
| HTTP GET      |            |         REST Server          |
| URI = URI3    | ---------> |  URI 1 -> [Resource (Vars)]  |
+---------------+            |  URI 2 -> [Resource (Vars)]  |
                             |  URI 3 -> [Resource (Vars)]  |
                             |   ...          ...           |
                             |  URI N -> [Resource (Vars)]  |
                             +------------------------------+
```
*(Góc nhìn khái niệm: ánh xạ URI tới Resource trên REST Server — Slide 10)*

Mỗi đối tượng/tài nguyên (**Resource**) trên **REST Server** (ví dụ: danh sách thiết bị, danh sách interface, VLAN...) được định danh bằng một **URI (Uniform Resource Identifier)** duy nhất.

### 3.4. Cấu trúc chi tiết của URI trong REST API *(URI Structure & Components)*

#### Trường hợp cơ bản (không có tham số truy vấn):
```text
HTTPS://dnac.example.com/dna/intent/api/v1/network-device
\___/   \______________/ \______________________________/
  |            |                        |
Protocol  Hostname/Address        Path (Resource)
```
*(Cấu trúc URI cho yêu cầu REST GET — Slide 11)*

#### Trường hợp có tham số truy vấn (**Query Parameters**):
```text
HTTPS://dnac.example.com/dna/intent/api/v1/network-device
\___/   \______________/ \______________________________/
  |            |                        |
Protocol  Hostname/Address        Path (Resource)

  + ?parm1=10.1.1.1...
    \________________/
            |
    Query (Parameters)
```
*(Các thành phần của URI khi có Query Parameters — Slide 13)*

| Thành phần URI | Ví dụ trên Slide | Ý nghĩa Tiếng Việt |
| :--- | :--- | :--- |
| **Protocol** *(Giao thức)* | `HTTPS` | Giao thức truyền tải (khuyến nghị `HTTPS` để mã hóa dữ liệu). |
| **Hostname/Address** *(Tên miền / IP)* | `dnac.example.com` | Tên miền (**FQDN**) hoặc địa chỉ IP của REST Server (Cisco DNA Center). |
| **Path (Resource)** *(Đường dẫn tài nguyên)* | `/dna/intent/api/v1/network-device` | Xác định chính xác tài nguyên API cần tương tác (danh sách thiết bị mạng). |
| **Query (Parameters)** *(Tham số truy vấn)* | `?parm1=10.1.1.1...` | Bắt đầu sau dấu `?`, dùng để lọc hoặc tùy chỉnh kết quả trả về (nhiều tham số nối bằng `&`). |

---

## 4. Thực tế tài liệu Cisco DNA Center API và Postman *(DNA Center API Doc & Postman)*

### 4.1. Trang tài liệu API của Cisco DNA Center *(DNA Center API Doc Page — Slide 12)*

Trên trang tài liệu **Devices : Manage network devices**, endpoint lấy danh sách thiết bị được mô tả như sau:
- **Method & Endpoint:** `GET /dna/intent/api/v1/network-device` *(Get Device list)*
- **Implementation Notes (Ghi chú triển khai):**
  - Trả về danh sách các thiết bị mạng dựa trên các tiêu chí lọc như: **management IP address**, **mac address**, **hostname**, **location name** và nhiều tiêu chí khác.
  - Có thể dùng ký tự đại diện dấu hoa thị (`*` — *wildcard search*) trong bất kỳ giá trị nào.
  - Ví dụ tìm tất cả các hostname bắt đầu bằng `myhost` trong dải địa chỉ IP `192.25.18.n`:
    ```text
    GET fqdnoripofdnacenterplatform/dna/intent/api/v1/network-device? hostname=myhost & managementIpAddress=192.25.18.
    ```
  - **Lưu ý (`Note`):** Nếu tham số `id` được cung cấp, API sẽ trả về danh sách `network-devices` ứng với các `id` đó và **bỏ qua toàn bộ các tham số yêu cầu khác**.
- **Response Class (Status 200):** Yêu cầu thành công; kết quả nằm trong **response body** với kiểu nội dung (`Response Content Type`) là `application/json`.
- **Example Value (Mẫu dữ liệu trả về):**
  ```json
  {
    "response": [
      {
        "apManagerInterfaceIp": "string",
        "associatedWlcIp": "string",
        "bootDateTime": "string",
        "collectionInterval": "string",
        "collectionStatus": "string",
        "errorCode": "string",
        "errorDescription": "string",
        "family": "string"
      }
    ]
  }
  ```

### 4.2. Gọi REST GET Request bằng công cụ Postman *(Postman Example — Slide 14)*

Khi gửi yêu cầu `GET` tới Sandbox của Cisco DNA Center trong **Postman**:
- **URL:** `https://sandboxdnac2.cisco.com/dna/intent/api/v1/network-device`
- **Kết quả phản hồi:** `Status: 200 OK` | `Time: 4239 ms` | `Size: 17.06 KB`
- **Trích đoạn JSON Response Body (dòng 100–119):**
  ```json
  "macAddress": "50:61:bf:ec:07:80",
  "apManagerInterfaceIp": "",
  "associatedWlcIp": "",
  "bootDateTime": "2019-01-16 21:43:15",
  "collectionStatus": "Managed",
  "errorDescription": null,
  "interfaceCount": "66",
  "lastUpdated": "2019-07-29 19:21:34",
  "lineCardCount": "1",
  "lineCardId": "c1e3f935-18da-4953-9da6-a3b0523f54ea",
  "locationName": null,
  "managementIpAddress": "10.10.20.82",
  "memorySize": "1425966824",
  "platformId": "C9300-48U",
  "reachabilityFailureReason": "",
  "reachabilityStatus": "Reachable",
  "series": "Cisco Catalyst 9300 Series Switches",
  "snmpContact": "",
  "snmpLocation": "",
  "tagCount": "0"
  ```

### 4.3. Dữ liệu JSON đầu ra từ một REST API Call *(JSON Output Example — Slide 15)*

Ví dụ dữ liệu JSON đầy đủ cho một thiết bị **Cisco Catalyst 9300 Switch**:

```json
{
  "response": {
    "type": "Cisco Catalyst 9300 Switch",
    "family": "Switches and Hubs",
    "role": "ACCESS",
    "macAddress": "f8:7b:20:67:62:80",
    "hostname": "cat_9k_1",
    "serialNumber": "FCW2136L0AK",
    "softwareVersion": "16.6.1",
    "upTime": "17 days, 22:51:04.26",
    "interfaceCount": "41",
    "lineCardCount": "2",
    "managementIpAddress": "10.10.22.66",
    "series": "Cisco Catalyst 9300 Series Switches",
    "softwareType": "IOS-XE"
  }
}
```
- **Chú ý:** Các trường như `type`, `macAddress`, `managementIpAddress` giúp hệ thống tự động hóa nhanh chóng trích xuất thông tin phần cứng, địa chỉ MAC và IP quản trị của thiết bị `cat_9k_1`.

---

## 5. Tại sao cần Data Serialization (JSON, XML, YAML)? *(Exchanging Variables & Data Modeling Languages)*

### 5.1. Cách tiếp cận sai *(Broken Concept — Slide 16)*

Các ngôn ngữ lập trình khác nhau (ví dụ **Python** ở Client và **Java** ở Server) lưu trữ biến nội bộ (**Internal Variables**) trong bộ nhớ theo cấu trúc khác nhau. Nếu truyền thẳng biểu diễn biến nội bộ qua mạng, bên nhận sẽ không hiểu được:

```text
+-------------------+        (2)         +-------------------+
|                   | <===== [   ] ===== |                   |
|   REST Client     |                    |   REST Server     |
|     (Python)      |                    |      (JAVA)       |
|        |          |                    |     [  API  ]     |
|       (3)         |                    |         ^         |
|        v          |                    |        (1)        |
|  [Variables:      |                    |  [Variables:      |
|   Internal]  (X)  |                    |   Internal]       |
+-------------------+                    +-------------------+
```
*(Cách tiếp cận lỗi: trao đổi trực tiếp biến nội bộ giữa Java và Python)*

### 5.2. Cách tiếp cận đúng *(Correct Concept — Slide 17)*

Giải pháp là sử dụng một định dạng văn bản chuẩn chung (**Data Serialization Format**) như **JSON**:

```text
+-------------------+        (3)         +-------------------+
|    REST Client    | <===== [   ] ===== |    REST Server    |
|  +-------------+  |                    |  +-------------+  |
|  | JSON String |  |                    |  | JSON String |  |
|  +-------------+  |                    |  +-------------+  |
|        | (4)      |                    |         ^ (2)     |
|        v          |                    |         |         |
|  +-------------+  |                    |     [  API  ]     |
|  |JSON Converter| |                    |         ^ (1)     |
|  +-------------+  |                    |         |         |
|        :          |                    |  +-------------+  |
|        v          |                    |  | Variables:  |  |
|  [Variables:      |                    |  | Internal    |  |
|   Internal]       |                    |  +-------------+  |
+-------------------+                    +-------------------+
```
*(Cách tiếp cận đúng: chuyển đổi qua chuỗi JSON trung gian)*

**Quy trình 4 bước chuẩn xác:**
1. **Bước 1:** **REST Server** lấy dữ liệu từ biến nội bộ (**Variables: Internal**) đưa vào **API**.
2. **Bước 2:** **API** chuyển đổi (**Serialize**) biến nội bộ thành chuỗi văn bản chuẩn **JSON String**.
3. **Bước 3:** Chuỗi **JSON** được truyền qua mạng (**HTTP/HTTPS**) tới **REST Client**.
4. **Bước 4:** **REST Client** nhận **JSON String**, dùng **JSON Converter** (bộ phân tích/chuyển đổi) để khôi phục (**Deserialize**) thành biến nội bộ của ngôn ngữ Client (ví dụ Python `dict`/`list`).

### 5.3. Ví dụ định dạng XML *(XML Output — Slide 18)*

> *Ghi chú:* Trên slide 18 tiêu đề gốc ghi là *"JSON Output from a REST API Call"*, nhưng nội dung bên trong minh họa định dạng **XML** tương ứng với dữ liệu thiết bị `cat_9k_1` ở Slide 15 để người học so sánh.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<root>
   <response>
      <family>Switches and Hubs</family>
      <hostname>cat_9k_1</hostname>
      <interfaceCount>41</interfaceCount>
      <lineCardCount>2</lineCardCount>
      <macAddress>f8:7b:20:67:62:80</macAddress>
      <managementIpAddress>10.10.22.66</managementIpAddress>
      <role>ACCESS</role>
      <serialNumber>FCW2136L0AK</serialNumber>
      <series>Cisco Catalyst 9300 Series Switches</series>
      <softwareType>IOS-XE</softwareType>
      <softwareVersion>16.6.1</softwareVersion>
      <type>Cisco Catalyst 9300 Switch</type>
      <upTime>17 days, 22:51:04.26</upTime>
   </response>
</root>
```
- **Đặc điểm XML:** Dùng các cặp thẻ đóng/mở (`<tag>value</tag>`), dễ đọc với máy nhưng dài dòng hơn JSON.

### 5.4. Ví dụ tệp YAML dùng trong Ansible *(YML File Used by Ansible — Slide 19)*

```yaml
---
# This comment line is a place to document this Playbook
- name: Get IOS Facts
  hosts: mylab
  vars:
    cli:
      host: "{{ ansible_host }}"
      username: "{{ username }}"
      password: "{{ password }}"

  tasks:
    - ios_facts:
        gather_subset: all
        provider: "{{ cli }}"
```
- **Đặc điểm YAML:** Bắt đầu bằng `---`, dùng thụt lề (**Indentation**) bằng dấu cách để phân cấp, dùng `#` cho chú thích (**Comment**), và dấu `-` cho danh sách (**List**). Rất phổ biến trong **Ansible Playbook**.

### 5.5. Bảng so sánh các Ngôn ngữ Mô hình hóa Dữ liệu *(Comparing Data Modeling Languages — Slide 20)*

| Viết tắt *(Acronym)* | Tên đầy đủ *(Name)* | Nguồn gốc / Định nghĩa *(Origin/Definition)* | Mục đích chính *(Central Purpose)* | Ứng dụng phổ biến *(Common Use)* |
| :--- | :--- | :--- | :--- | :--- |
| **JSON** | **J**ava**S**cript **O**bject **N**otation | Ngôn ngữ JavaScript (JS); chuẩn **RFC 8259** | Mô hình hóa dữ liệu tổng quát và tuần tự hóa dữ liệu *(General data modeling and serialization)* | **REST APIs** |
| **XML** | e**X**tensible **M**arkup **L**anguage | World Wide Web Consortium (**W3C.org**) | Đánh dấu văn bản tập trung vào dữ liệu cho phép mô hình hóa dữ liệu *(Data-focused text markup)* | **REST APIs**, trang web *(Web pages)* |
| **YAML** | **Y**AML **A**in't **M**arkup **L**anguage | **YAML.org** | Mô hình hóa dữ liệu tổng quát *(General data modeling)* | **Ansible** |

---

## 6. Đọc hiểu cấu trúc dữ liệu JSON *(Interpreting JSON Encoded Data)*

### 6.1. JSON liệt kê danh sách Interface của Router *(Simple JSON Listing Interfaces — Slide 21)*

```json
{
    "R1": ["GigabitEthernet0/0", "GigabitEthernet0/1", "GigabitEthernet0/2/0"],
    "R2": ["GigabitEthernet1/0", "GigabitEthernet1/1", "GigabitEthernet0/3/0"]
}
```
- Đây là một **JSON Object** chứa 2 cặp **Key:Value** (`"R1"` và `"R2"`), mỗi giá trị là một **JSON Array** chứa tên các cổng mạng.

### 6.2. Các thành phần cơ bản trong JSON *(JSON Object & JSON Array)*

#### A. Một JSON Object (Dictionary) với 3 cặp Key:Value *(Slide 22)*
```json
{
    "1stbest": "Messi",
    "2ndbest": "Ronaldo",
    "3rdbest": "Pele"
}
```
- **JSON Object** luôn bắt đầu bằng `{` và kết thúc bằng `}`.
- Bên trong là các cặp `"Key": Value` ngăn cách nhau bởi dấu phẩy `,` (lưu ý: cặp cuối cùng **không** có dấu phẩy thừa).
- **Key** luôn là chuỗi nằm trong dấu ngoặc kép `"..."`.

#### B. Một JSON Array (List) đơn lẻ *(Slide 23)*
```json
[
    "Messi",
    "Ronaldo",
    "Dybala"
]
```
- **JSON Array** luôn bắt đầu bằng `[` và kết thúc bằng `]`.
- Chứa danh sách các giá trị có thứ tự, ngăn cách nhau bởi dấu phẩy `,`.

### 6.3. Dữ liệu JSON hoàn chỉnh: Object chứa các Array *(One Object, Two Keys, Two JSON List Values — Slide 24 & 25)*

```text
+----------------------------------------------------+
| JSON Object với 2 cặp Key:Value                    |
| {                                                  |
|     "favorite_players": [      <-- Key:Value #1    |
|         "Messi",                   (JSON Array     |
|         "Ronaldo",                  gồm 3 giá trị) |
|         "Dybala"                                   |
|     ],                                             |
|     "favorite_teams": [        <-- Key:Value #2    |
|         "Barcelona",               (JSON Array     |
|         "Juventus",                 gồm 3 giá trị) |
|         "Dortmund"                                 |
|     ]                                              |
| }                                                  |
+----------------------------------------------------+
```

**Cấu trúc tóm tắt (Slide 25):**
```text
JSON Object
{
    "favorite_players": [...],   <-- Key:Value
    "favorite_teams": [...]      <-- Key:Value
}
```
- Toàn bộ tài liệu là **1 JSON Object** ngoài cùng `{ ... }`.
- Bên trong có 2 cặp **Key:Value**: `"favorite_players"` và `"favorite_teams"`.
- Giá trị của mỗi Key là một **JSON Array** `[...]` chứa 3 chuỗi ký tự.

### 6.4. JSON Object lồng nhau *(Nested JSON Objects — Slide 26)*

Một giá trị (**Value**) trong cặp Key:Value có thể là **một JSON Object khác**:

```json
{
    "Wendells_favorites": {
        "player": "Messi",
        "team": "Barcelona",
        "league": "La Liga"
    },
    "interface_config": {
        "ip_address": "10.1.1.1",
        "ip_mask": "255.255.255.0",
        "speed": 1000
    }
}
```

**Phân tích cấu trúc:**
```text
JSON Object ngoài cùng (gồm 2 cặp Key:Value)
 ├── Key:Value Pair 1: "Wendells_favorites"
 │    └── Value: Một JSON Object (chứa 3 cặp Key:Value:
 │               player, team, league)
 └── Key:Value Pair 2: "interface_config"
      └── Value: Một JSON Object (chứa 3 cặp Key:Value:
                 ip_address, ip_mask, speed)
```
- **Lưu ý kiểu dữ liệu trong `interface_config`:** `"ip_address"` và `"ip_mask"` là **String** (có dấu ngoặc kép `"..."`), còn `"speed": 1000` là **Number** (số nguyên, **không** có dấu ngoặc kép).

---

## Thuật ngữ trọng tâm (Key Terms – Anh / Việt)

| Thuật ngữ Tiếng Anh *(English Term)* | Giải thích Tiếng Việt *(Vietnamese Definition)* |
| :--- | :--- |
| **API (Application Programming Interface)** | Giao diện lập trình ứng dụng; tập hợp các quy tắc cho phép các phần mềm giao tiếp với nhau. |
| **REST (Representational State Transfer)** | Kiểu kiến trúc API hoạt động theo mô hình Client/Server qua giao thức HTTP/HTTPS. |
| **CRUD (Create, Read, Update, Delete)** | 4 thao tác dữ liệu cơ bản, tương ứng với các HTTP Verbs: `POST`, `GET`, `PUT`/`PATCH`, `DELETE`. |
| **HTTP Verb (HTTP Method)** | Hành động trong HTTP Request (ví dụ: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`). |
| **URI (Uniform Resource Identifier)** | Chuỗi định danh tài nguyên trên REST Server (gồm Protocol, Hostname/Address, Path và Query Parameters). |
| **Query Parameters** | Tham số truy vấn đặt sau dấu `?` trong URI để lọc dữ liệu trả về (ví dụ: `?hostname=myhost`). |
| **Data Serialization** | Quá trình chuyển đổi biến/cấu trúc dữ liệu nội bộ trong bộ nhớ thành chuỗi văn bản chuẩn (như JSON, XML) để truyền qua mạng. |
| **JSON (JavaScript Object Notation)** | Định dạng trao đổi dữ liệu gọn nhẹ theo chuẩn RFC 8259, dùng cặp Key:Value và Array, rất phổ biến trong REST API. |
| **JSON Object** | Tập hợp các cặp `"Key": Value` nằm trong dấu ngoặc nhọn `{ ... }` (tương tự Dictionary trong Python). |
| **JSON Array** | Danh sách các giá trị có thứ tự nằm trong dấu ngoặc vuông `[ ... ]` (tương tự List trong Python). |
| **Key:Value Pair** | Cặp khóa và giá trị trong JSON Object hoặc Python Dictionary (ví dụ: `"speed": 1000`). |
| **XML (eXtensible Markup Language)** | Ngôn ngữ đánh dấu mở rộng của W3C sử dụng các thẻ `<tag>...</tag>` để mô hình hóa dữ liệu. |
| **YAML (YAML Ain't Markup Language)** | Ngôn ngữ mô hình hóa dữ liệu dựa trên thụt lề (indentation), thường dùng viết Playbook trong Ansible. |

---

[← Quay lại Mục lục](../README.md)
