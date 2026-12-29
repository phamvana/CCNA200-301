# Chương 08: Đảm bảo an toàn mạng LAN theo cấp độ hệ thống thông tin

> *Nguồn: Giáo trình **Quản trị mạng nâng cao – DTTYC** (Trang sách 190–210).*

---

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

1. Trình bày chức năng của các lớp trong mô hình OSI và TCP/IP, đồng thời liên hệ mỗi lớp với thiết bị và giao thức thường gặp.

2. Phân tích cấu trúc địa chỉ IPv4, IPv6, subnet mask và ký hiệu CIDR để xác định phần mạng và phần thiết bị.

3. Thực hiện chia subnet theo số lượng thiết bị, xây dựng bảng IP Plan và kiểm tra khả năng mở rộng bằng kỹ thuật VLSM.

4. Giải thích nguyên lý của ARP, ICMP, DHCP, DNS và nhận biết vị trí có thể phát sinh lỗi trong quá trình thiết bị kết nối mạng.

5. Phân biệt Static NAT, Dynamic NAT và PAT; lựa chọn cơ chế dịch địa chỉ phù hợp với một tình huống đơn giản.

6. Cấu hình địa chỉ IP, DHCP và DNS cơ bản; sử dụng công cụ kiểm tra để xác minh và xử lý lỗi kết nối.

## 8.1. Khái quát tiêu chí và ý nghĩa của 5 cấp độ an toàn hệ thống thông tin

Trong quá trình xây dựng và vận hành hệ thống thông tin, mức độ ảnh hưởng khi xảy ra sự cố mất an toàn không giống nhau đối với mọi hệ thống. Một hệ thống phục vụ các hoạt động thông thường của đơn vị sẽ có yêu cầu bảo vệ khác với hệ thống có ảnh hưởng lớn đến hoạt động của cơ quan, lợi ích công cộng hoặc quốc phòng, an ninh. Vì vậy, hệ thống thông tin được phân chia theo các cấp độ để làm cơ sở xác định những yêu cầu và biện pháp bảo vệ phù hợp. Cấp độ an toàn hệ thống thông tin phản ánh mức độ ảnh hưởng có thể xảy ra khi hệ thống bị mất an toàn, đồng thời là cơ sở để lựa chọn các yêu cầu bảo vệ tương ứng. Cấp độ càng cao thì yêu cầu về quản lý, kiểm soát truy cập, phân vùng mạng, giám sát, sao lưu, xử lý sự cố và phục hồi càng phải được thực hiện chặt chẽ hơn. Cần lưu ý rằng cấp độ được xác định cho hệ thống thông tin, không phải là cấp độ riêng của từng router, switch hoặc access point. Cán bộ quản trị mạng không tự xác định hoặc thay đổi cấp độ mà phải căn cứ vào hồ sơ cấp độ và phương án bảo đảm an toàn đã được phê duyệt cho hệ thống liên quan.

> *Hình 8.2 Năm cấp độ an toàn hệ thống thông tin*

### 8.1.1. Cấp độ 1

Cấp độ 1 là mức ảnh hưởng thấp nhất trong hệ thống năm cấp độ. Khi hệ thống xảy ra sự cố mất an toàn, hậu quả chủ yếu giới hạn trong phạm vi quyền và lợi ích hợp pháp của tổ chức hoặc cá nhân. Đối với hệ thống thuộc cấp độ này, các biện pháp kiểm soát cơ bản vẫn phải được duy trì. Người quản trị cần quản lý danh mục tài sản, tài khoản sử dụng hệ thống, thực hiện sao lưu và xử lý sự cố theo nhiệm vụ được phân công. Việc hệ thống có mức ảnh hưởng thấp không đồng nghĩa với việc có thể bỏ qua các biện pháp bảo đảm an toàn cơ bản.

### 8.1.2. Cấp độ 2

Cấp độ 2 có mức ảnh hưởng cao hơn cấp độ 1. Khi xảy ra mất an toàn, hệ thống có thể gây ảnh hưởng đến tổ chức, cá nhân hoặc lợi ích công cộng. Do đó, yêu cầu bảo vệ phải được thực hiện tương xứng với hồ sơ và phương án đã được phê duyệt. Bên cạnh các biện pháp kiểm soát cơ bản, hệ thống thuộc cấp độ 2 cần chú trọng xây dựng cấu hình chuẩn ban đầu, phân vùng mạng, ghi nhận log, thực hiện sao lưu, kiểm soát các thay đổi cấu hình và báo cáo kết quả vận hành.

### 8.1.3. Cấp độ 3

Cấp độ 3 áp dụng đối với hệ thống mà sự cố mất an toàn có thể gây ảnh hưởng nghiêm trọng đến hoạt động, lợi ích công cộng, trật tự xã hội hoặc có ảnh hưởng đến quốc phòng, an ninh. Đối với hệ thống thuộc cấp độ này, công tác bảo đảm an toàn cần được tăng cường. Các vùng mạng phải được phân tách phù hợp, hoạt động của hệ thống cần được giám sát thường xuyên, đồng thời phải có khả năng ứng cứu khi xảy ra sự cố. Công tác kiểm tra định kỳ và phối hợp với đầu mối chuyên trách về an toàn thông tin cũng cần được thực hiện theo quy định.

### 8.1.4. Cấp độ 4

Cấp độ 4 là mức ảnh hưởng đặc biệt nghiêm trọng đối với lợi ích công cộng, trật tự xã hội hoặc có thể gây ảnh hưởng nghiêm trọng đến quốc phòng, an ninh. Với hệ thống thuộc cấp độ này, việc vận hành phải tuân thủ nghiêm kiến trúc và phương án bảo đảm an toàn đã được phê duyệt. Các hoạt động thay đổi cấu hình, xử lý sự cố và phục hồi hệ thống phải được thực hiện theo quy trình kiểm soát chặt chẽ, hạn chế tối đa những thay đổi không được đánh giá trước.

### 8.1.5. Cấp độ 5

Cấp độ 5 là cấp độ có mức ảnh hưởng cao nhất, áp dụng đối với hệ thống mà sự cố mất an toàn có thể gây ảnh hưởng đặc biệt nghiêm trọng đến quốc phòng và an ninh quốc gia. Đối với các hệ thống thuộc cấp độ này, đơn vị tại chỗ chỉ thực hiện những nhiệm vụ nằm trong phạm vi được giao và phải phối hợp với cơ quan có thẩm quyền. Người quản trị mạng không được tự mở rộng phạm vi xử lý hoặc tự thay đổi các biện pháp bảo vệ đã được xác định. Để thuận tiện cho việc so sánh, năm cấp độ an toàn hệ thống thông tin có thể được tổng hợp như Bảng 8.1.

> *Bảng 8.1. Tóm tắt 5 cấp độ an toàn hệ thống thông tin*

| Cấp<br>độ | Ý nghĩa khái quát | Cách áp dụng trong vận hành tại<br>xã/phường |
| --- | --- | --- |
| Cấp<br>độ 1 | Mức ảnh hưởng thấp nhất; hậu quả chủ<br>yếu giới hạn ở quyền, lợi ích hợp pháp của<br>tổ chức, cá nhân | Duy trì kiểm soát cơ bản, hồ sơ tài sản,<br>tài khoản, backup và xử lý sự cố theo<br>phân công |
| Cấp<br>độ 2 | Mức ảnh hưởng tăng lên đối với tổ chức,<br>cá nhân hoặc lợi ích công cộng | Thực hiện baseline, phân vùng, log, sao<br>lưu, kiểm soát thay đổi và báo cáo |
| Cấp<br>độ 3 | Có thể gây ảnh hưởng nghiêm trọng đến<br>hoạt động, lợi ích công cộng, trật tự xã hội<br>hoặc quốc phòng, an ninh | Tăng cường giám sát, tách vùng, ứng<br>cứu, kiểm tra định kỳ và phối hợp đầu<br>mối chuyên trách |
| Cấp<br>độ 4 | Có thể gây ảnh hưởng đặc biệt nghiêm<br>trọng | Tuân thủ nghiêm kiến trúc và phương án;<br>thay đổi, xử lý và phục hồi theo quy trình<br>kiểm soát chặt |
| Cấp<br>độ 5 | Có thể gây ảnh hưởng đặc biệt nghiêm<br>trọng đến quốc phòng, an ninh quốc gia | Chỉ thực hiện phần việc được giao và<br>phối hợp với cơ quan có thẩm quyền |

## 8.2. Vai trò của cán bộ quản trị mạng cấp xã/phường trong việc tuân thủ phương án

**bảo đảm an toàn của hệ thống liên quan**

### 8.2.1. Thực hiện đúng phạm vi nhiệm vụ được giao

Trong quá trình vận hành, cán bộ quản trị mạng cần xác định rõ phạm vi hệ thống, thiết bị và chức năng mà mình được phép quản lý. Các thay đổi đối với hệ thống phải phù hợp với phương án bảo đảm an toàn và quy trình của đơn vị. Người quản trị cần thường xuyên đối chiếu trạng thái thực tế của hệ thống với cấu hình và yêu cầu đã được phê duyệt. Khi phát hiện sai lệch, cần ghi nhận hiện trạng, xác định mức độ ảnh hưởng và báo cáo theo quy trình thay vì tự ý thay đổi những nội dung nằm ngoài phạm vi trách nhiệm.

### 8.2.2. Thực hiện bảo vệ theo chiều sâu

Trong một hệ thống mạng, không có một biện pháp đơn lẻ nào có thể bảo vệ toàn bộ hệ thống trước mọi sự cố. Vì vậy, cán bộ quản trị cần áp dụng nguyên tắc bảo vệ theo chiều sâu (Defense in Depth), tức là kết hợp nhiều lớp kiểm soát khác nhau. Các lớp bảo vệ có thể bao gồm an toàn vật lý, phân vùng mạng, kiểm soát truy cập, hardening thiết bị, cập nhật firmware, giám sát, sao lưu và quy trình quản lý con người. Khi một lớp bảo vệ gặp sự cố hoặc bị vượt qua, các lớp còn lại có nhiệm vụ giới hạn phạm vi ảnh hưởng và hỗ trợ phát hiện sự cố. Có thể chia các biện pháp bảo vệ thành các nhóm chính như sau:

- Nhóm quản lý: phân quyền, quy trình thay đổi và quản lý danh mục tài sản.

- Nhóm vật lý: bảo vệ tủ mạng, nguồn điện, UPS và kiểm soát các cổng kết nối.

- Nhóm kỹ thuật: sử dụng VLAN, ACL/firewall, SSH và các cơ chế bảo vệ phù hợp.

- Nhóm giám sát: sử dụng Syslog, đồng bộ thời gian NTP và các cơ chế cảnh báo.

- Nhóm khôi phục: sao lưu cấu hình và kiểm tra khả năng phục hồi.

> *Bảng 8.2. Các nhóm kiểm soát và bằng chứng vận hành*

| Nhóm | Biện pháp ví dụ | Bằng chứng |
| --- | --- | --- |
| Quản lý | Phân quyền, quy trình thay đổi, danh<br>mục | Biên bản, ticket, thông tin phiên<br>bản |
| Vật lý | Tủ khóa, nguồn/UPS, kiểm soát cổng | Checklist, ảnh được phép, log vào<br>tủ |
| Kỹ thuật | VLAN, ACL/firewall, SSH, SNMPv3 | Cấu hình và kết quả kiểm thử |
| Giám sát | Syslog, NTP, cảnh báo | Log, dashboard, sự kiện thử |
| Khôi<br>phục | Backup, kiểm tra restore | Tệp backup, checksum, biên bản<br>thử |

### 8.2.3. Rà soát hệ thống theo checklist

Checklist là công cụ giúp cán bộ quản trị kiểm tra hệ thống theo một trình tự thống nhất và hạn chế bỏ sót những nội dung quan trọng. Tuy nhiên, một checklist chung chỉ đóng vai trò là baseline ban đầu và phải được điều chỉnh cho phù hợp với kiến trúc, loại thiết bị và quy chế của từng đơn vị. Trong quá trình rà soát, cán bộ quản trị có thể kiểm tra các nội dung như:

- Tài khoản quản trị có đúng người hoặc vai trò được giao hay không.

- Thiết bị còn sử dụng tài khoản hoặc mật khẩu mặc định hay không.

- Giao thức quản trị có bảo đảm xác thực và mã hóa hay không.

- Các dịch vụ và cổng không cần thiết đã được vô hiệu hóa hay chưa.

- Firmware của thiết bị có còn được hỗ trợ hay không.

- Hệ thống có đồng bộ thời gian và lưu log hay không.

- Cấu hình thiết bị đã được sao lưu hay chưa.

- Tệp sao lưu có thể phục hồi khi cần thiết hay không.

- Các vùng mạng có được phân tách đúng với phương án đã được phê duyệt hay không. Việc sử dụng checklist không thay thế phương án bảo đảm an toàn. Người quản trị cần căn cứ vào hệ thống cụ thể để lựa chọn nội dung kiểm tra phù hợp.

### 8.2.4. Thu thập và lưu giữ bằng chứng vận hành

Sau khi thực hiện kiểm tra hoặc thay đổi cấu hình, cán bộ quản trị cần lưu lại bằng chứng để chứng minh trạng thái của hệ thống trước và sau khi thực hiện. Bằng chứng có thể là cấu hình thiết bị, kết quả lệnh kiểm tra, log, checklist, tệp backup, checksum hoặc biên bản thực hiện. Việc lưu giữ bằng chứng giúp xác định được hệ thống đã thay đổi như thế nào, kết quả sau thay đổi có đạt yêu cầu hay không và có đủ dữ liệu để phục vụ việc kiểm tra hoặc khôi phục khi xảy ra sự cố. Có thể khái quát trách nhiệm của cán bộ quản trị mạng theo quy trình:

Tiếp nhận hồ sơ và phương án bảo đảm an toàn → Rà soát hiện trạng → Thực hiện đúng phạm vi được giao → Kiểm tra kết quả → Lưu bằng chứng → Báo cáo sai lệch.

## 8.3. Nguyên tắc không tự ý thay đổi kiến trúc kết nối, không đấu nối thiết bị không

**được kiểm soát và không tự ý đưa hệ thống ra Internet**

### 8.3.1. Không tự ý thay đổi kiến trúc kết nối

Mỗi vùng mạng thường được thiết kế để phục vụ một nhóm thiết bị hoặc một chức năng nhất định. Việc phân chia này giúp người quản trị kiểm soát luồng dữ liệu và giới hạn ảnh hưởng khi một thiết bị gặp sự cố. Khi tự ý thay đổi cổng kết nối, VLAN, đường uplink hoặc vị trí của thiết bị mà không đối chiếu phương án đã được phê duyệt, các ranh giới bảo vệ có thể bị thay đổi. Ví dụ, một thiết bị trước đây chỉ nằm trong vùng dành cho camera nhưng sau khi được chuyển sang VLAN quản trị có thể có khả năng truy cập những tài nguyên mà thiết bị đó không cần sử dụng. Do đó, trước khi thay đổi kết nối cần xác định rõ:

- Thiết bị hoặc dịch vụ bị ảnh hưởng.

- Hiện trạng trước thay đổi.

- Nội dung cần thay đổi.

- Phép kiểm tra sau thay đổi.

- Điều kiện dừng.

- Phương án khôi phục khi kết quả không đạt. Việc thay đổi phải được thực hiện theo phạm vi được giao thay vì dựa trên sự thuận tiện trong quá trình vận hành.

### 8.3.2. Không đấu nối thiết bị không được kiểm soát

Thiết bị được đưa vào mạng cần được xác định rõ nguồn gốc, mục đích sử dụng và vùng mạng phù hợp. Một thiết bị chưa được quản lý có thể sử dụng cấu hình mặc định, firmware cũ, tài khoản không được kiểm soát hoặc các dịch vụ không phù hợp với kiến trúc hiện tại. Trong Chương 8, thiết bị lạ có thể được phát hiện thông qua danh mục tài sản, bảng địa chỉ MAC của switch, DHCP binding, Wi-Fi controller/access point hoặc công cụ giám sát. Khi phát hiện, việc xử lý phải theo quy trình xác minh, cô lập có kiểm soát, bảo toàn log và thông báo. Do đó, cán bộ quản trị không nên tự ý cắm thêm switch, access point, camera hoặc thiết bị cá nhân vào hệ thống khi chưa được kiểm soát.

### 8.3.3. Không tự ý đưa hệ thống ra Internet

Một hệ thống hoặc dịch vụ đang chỉ được sử dụng trong mạng nội bộ có phạm vi tiếp xúc nhỏ hơn so với khi được công bố ra Internet. Vì vậy, việc tự ý tạo kết nối từ Internet tới giao diện quản trị, camera, access point hoặc dịch vụ nội bộ có thể làm thay đổi đáng kể mức độ rủi ro. Trong tài liệu Chương 8, việc quản trị trực tiếp từ Internet được xem là một trong những điểm cần ưu tiên xử lý. Hệ thống cũng không nên cho phép management plane được truy cập từ Wi-Fi khách hoặc Internet công cộng. Nếu có nhu cầu tạo thêm kết nối ra bên ngoài, người quản trị cần thực hiện theo phương án và quy trình thay đổi đã được phê duyệt.

## 8.4. Quản lý tài khoản quản trị; thay đổi mật khẩu mặc định; sử dụng phương thức

**quản trị có xác thực và mã hóa**

### 8.4.1. Quản lý tài khoản quản trị

Tài khoản quản trị là tài khoản được sử dụng để truy cập vào các chức năng cấu hình và quản lý của thiết bị mạng như router, switch, access point và các thiết bị có giao diện quản trị khác. Khác với tài khoản người dùng thông thường, tài khoản quản trị có thể thực hiện những thao tác làm thay đổi trạng thái hoạt động của thiết bị, chẳng hạn như thay đổi cấu hình mạng, cấu hình giao diện, điều chỉnh quyền truy cập hoặc thay đổi các dịch vụ đang hoạt động. Vì vậy, việc quản lý tài khoản quản trị là một trong những nội dung quan trọng trong quá trình bảo đảm an toàn cho hệ thống mạng.

Mỗi tài khoản quản trị cần được gắn với một cá nhân hoặc một vai trò đã được xác định và phê duyệt. Việc này giúp đơn vị xác định rõ người chịu trách nhiệm đối với các thao tác được thực hiện trên thiết bị. Khi nhiều cán bộ cùng tham gia vận hành hệ thống, việc sử dụng tài khoản riêng cũng giúp quá trình kiểm tra và truy vết thuận lợi hơn khi cần xác định ai đã thực hiện một thay đổi cấu hình hoặc thao tác quản trị. Quyền của tài khoản cần được cấp phù hợp với nhiệm vụ được giao. Người quản trị chỉ nên được sử dụng những quyền cần thiết để thực hiện công việc thuộc phạm vi trách nhiệm của mình. Việc cấp quyền vượt quá nhu cầu có thể làm tăng phạm vi tác động nếu tài khoản bị sử dụng sai hoặc xảy ra thao tác nhầm trong quá trình cấu hình. Vì vậy, khi phân quyền cần xác định rõ nhiệm vụ của từng cán bộ và giới hạn quyền quản trị tương ứng. Bên cạnh việc cấp tài khoản, đơn vị cần thường xuyên rà soát tình trạng sử dụng của các tài khoản quản trị. Khi một cán bộ thay đổi vị trí công tác, chuyển sang nhiệm vụ khác hoặc không còn tham gia quản trị hệ thống, quyền truy cập tương ứng phải được điều chỉnh hoặc thu hồi. Các tài khoản không còn sử dụng không nên tiếp tục tồn tại với đầy đủ quyền quản trị vì điều này làm tăng số lượng tài khoản có khả năng tác động đến hệ thống. Trong thực tế có thể tồn tại trường hợp nhiều người cùng sử dụng một tài khoản quản trị chung, thường gọi là shared account. Việc sử dụng tài khoản dùng chung cần được hạn chế vì khi nhiều người cùng sử dụng một thông tin đăng nhập, việc xác định chính xác người đã thực hiện một thao tác sẽ trở nên khó khăn. Nếu nền tảng hoặc điều kiện vận hành bắt buộc phải sử dụng tài khoản chung thì đơn vị cần có quy trình quản lý phù hợp và có biện pháp hỗ trợ truy vết hoạt động của người sử dụng. Ngoài ra, thông tin tài khoản quản trị cần được quản lý riêng với các tài liệu mô tả hệ thống. Không nên ghi trực tiếp tên đăng nhập, mật khẩu hoặc các thông tin bí mật vào sơ đồ mạng, nhãn thiết bị hoặc những tài liệu được chia sẻ rộng rãi. Sơ đồ mạng có thể thể hiện tên thiết bị, địa chỉ mạng, VLAN hoặc mối quan hệ kết nối nhưng không nên trở thành nơi lưu trữ thông tin xác thực. Như vậy, quản lý tài khoản quản trị không chỉ là việc tạo một tài khoản để đăng nhập thiết bị mà còn bao gồm quá trình xác định người sử dụng, phân quyền phù hợp, theo dõi quá trình sử dụng và thu hồi quyền khi không còn cần thiết. Việc quản lý tốt tài khoản giúp người quản trị kiểm soát được ai có quyền truy cập vào thiết bị và tạo cơ sở cho việc kiểm tra, truy vết khi hệ thống có thay đổi hoặc xảy ra sự cố..

### 8.4.2. Thay đổi mật khẩu mặc định

Nhiều thiết bị mạng khi xuất xưởng hoặc được cài đặt lần đầu thường đi kèm tài khoản và mật khẩu mặc định để người quản trị có thể truy cập vào giao diện cấu hình ban đầu. Các thông tin này có thể xuất hiện trên tài liệu hướng dẫn của thiết bị hoặc được nhà sản xuất quy định sẵn. Vì vậy, tài khoản và mật khẩu mặc định chỉ nên được sử dụng trong giai đoạn khởi tạo thiết bị, không nên tiếp tục sử dụng trong quá trình vận hành chính thức. Nếu người quản trị giữ nguyên mật khẩu mặc định sau khi đưa thiết bị vào hệ thống, khả năng kiểm soát truy cập sẽ bị giảm. Người biết hoặc có được thông tin đăng nhập mặc định có thể thử sử dụng thông tin đó để truy cập giao diện quản trị của thiết bị. Đối với các thiết bị như router, switch, access point, camera hoặc thiết bị IoT, việc truy cập được giao diện quản trị có thể cho phép thay đổi cấu hình và ảnh hưởng đến cách thiết bị hoạt động trong mạng. Do đó, một trong những công việc cần thực hiện khi đưa thiết bị mới vào sử dụng là thay đổi mật khẩu mặc định. Việc thay đổi nên được thực hiện trước khi thiết bị chính thức tham gia vào hệ thống mạng vận hành. Đối với thiết bị đã hoạt động từ trước, người quản trị cũng cần rà soát để xác định thiết bị nào vẫn còn sử dụng tài khoản hoặc mật khẩu mặc định và đưa vào danh sách cần khắc phục. Việc thay đổi mật khẩu mặc định cần được áp dụng đối với tất cả các giao diện quản trị có liên quan. Chẳng hạn, một access point có thể có giao diện quản trị Web; router hoặc switch có thể có tài khoản sử dụng khi đăng nhập qua dòng lệnh; camera hoặc thiết bị IoT cũng có thể có tài khoản quản trị riêng. Vì vậy, khi rà soát cần kiểm tra từng loại thiết bị thay vì chỉ tập trung vào router hoặc switch. Sau khi thay đổi, thông tin xác thực phải được quản lý phù hợp. Mật khẩu quản trị không được ghi trực tiếp trên thiết bị, trên sơ đồ mạng hoặc trong các tài liệu được phát rộng. Đối với các ảnh chụp màn hình phục vụ giáo trình, báo cáo hoặc làm bằng chứng thực hành, cần tránh để lộ thông tin bí mật. Nếu cần minh họa cấu hình, nên sử dụng một chuỗi đại diện thay cho mật khẩu thực. Ví dụ:

```ios
username netadmin privilege 15 secret <MAT_KHAU_MANH>
```

Trong ví dụ trên, <MAT_KHAU_MANH> chỉ là giá trị minh họa cho môi trường thực hành. Không sử dụng mật khẩu thật trong giáo trình, ảnh chụp hoặc tệp cấu hình được sử dụng để nộp bài. Nội dung Chương 8 gốc cũng nhấn mạnh rằng mật khẩu mặc định phải được thay đổi trước khi đưa thiết bị vào sử dụng và các thông tin bí mật không được lưu trong sơ đồ hoặc tệp cấu hình được phát rộng. Trong quá trình rà soát hệ thống, việc kiểm tra mật khẩu mặc định cần được thực hiện cùng với việc kiểm tra tài khoản quản trị. Nếu phát hiện một thiết bị vẫn sử dụng thông tin mặc định, người quản trị cần ghi nhận thiết bị, xác định phạm vi ảnh hưởng và thực hiện thay đổi theo quy trình của đơn vị. Sau khi thay đổi cần xác minh lại khả năng đăng nhập để bảo đảm tài khoản hợp lệ vẫn sử dụng được và thông tin mặc định không còn được chấp nhận. Có thể khái quát quá trình xử lý tài khoản và mật khẩu mặc định như sau:

Kiểm tra tài khoản hiện tại → Phát hiện tài khoản/mật khẩu mặc định → Thay đổi thông tin xác thực → Kiểm tra lại đăng nhập → Lưu bằng chứng → Quản lý thông tin mới an toàn. Việc thay đổi mật khẩu mặc định là một biện pháp cơ bản nhưng cần được thực hiện ngay từ giai đoạn đưa thiết bị vào hệ thống. Khi kết hợp với tài khoản quản trị riêng, phân quyền phù hợp và các phương thức quản trị có mã hóa, người quản trị có thể giảm đáng kể nguy cơ truy cập thiết bị bằng các thông tin xác thực không còn phù hợp..

### 8.4.3. Sử dụng SSH và HTTPS

Telnet và HTTP không bảo vệ đầy đủ thông tin đăng nhập trên đường truyền. Do đó, thiết bị nên sử dụng SSHv2 cho quản trị dòng lệnh và HTTPS đối với giao diện quản trị Web. Ngoài việc thay thế Telnet/HTTP, người quản trị cần giới hạn nguồn được phép truy cập bằng ACL hoặc firewall, cấu hình thời gian hết hạn phiên và ghi log đăng nhập. Nếu hạ tầng hỗ trợ có thể sử dụng AAA tập trung, đồng thời vẫn cần phương án tài khoản cục bộ khẩn cấp được bảo vệ. Ví dụ cấu hình SSH:

```ios
hostname SW-ACCESS-01
ip domain-name lab.example
username netadmin privilege 15 secret <MAT_KHAU_MANH>
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
```

login local transport input ssh exec-timeout 10 0 Chuỗi <MAT_KHAU_MANH> chỉ là thông tin minh họa trong môi trường lab. Không sử dụng mật khẩu thật trong giáo trình hoặc ảnh chụp nộp bài.

### 8.4.4. Giới hạn nguồn và thời gian quản trị

Việc sử dụng SSH chưa đủ nếu mọi thiết bị trong mạng đều có thể mở kết nối tới giao diện quản trị. Do đó, nguồn quản trị cần được giới hạn theo kiến trúc. Có thể kết hợp:

- ACL hoặc firewall giới hạn địa chỉ nguồn.

- exec-timeout để đóng phiên không hoạt động.

- Log đăng nhập để theo dõi phiên quản trị.

- Tài khoản riêng để tăng khả năng truy vết.

## 8.5. Cập nhật firmware, tắt dịch vụ không cần thiết, sao lưu cấu hình và kiểm soát

**thay đổi**

Thiết bị mạng có thể cung cấp nhiều chức năng và dịch vụ khác nhau. Tuy nhiên, không phải chức năng nào cũng cần thiết đối với hệ thống đang vận hành. Việc duy trì dịch vụ không sử dụng, firmware cũ hoặc cấu hình không được quản lý có thể làm tăng bề mặt tấn công và gây khó khăn cho quá trình xử lý sự cố. Hardening thiết bị mạng nhằm giảm các dịch vụ, cổng và chức năng không cần thiết, đồng thời duy trì cấu hình ở trạng thái được kiểm soát.

### 8.5.1. Cập nhật firmware

Firmware là phần mềm điều khiển hoạt động của thiết bị mạng. Việc cập nhật firmware có thể giúp khắc phục lỗi, cải thiện khả năng hoạt động và xử lý các vấn đề bảo mật đã được nhà sản xuất công bố. Tuy nhiên, cập nhật firmware không đơn giản là cài đặt phiên bản mới nhất. Trước khi thực hiện cần kiểm tra:

- Model thiết bị.

- Tình trạng hỗ trợ.

- Khuyến cáo bảo mật.

- Khả năng tương thích.

- Cấu hình hiện tại.

- Không gian lưu trữ.

- Thời gian gián đoạn.

- Bản sao lưu.

- Phương án rollback.

Thiết bị đã hết thời gian hỗ trợ cần được đưa vào kế hoạch thay thế dựa trên mức độ rủi ro.

### 8.5.2. Tắt dịch vụ và cổng không cần thiết

Một nguyên tắc cơ bản của hardening là chỉ duy trì những chức năng cần thiết cho hoạt động của hệ thống. Các dịch vụ, giao thức khám phá hoặc cổng vật lý không sử dụng cần được rà soát và xử lý phù hợp. Đối với cổng switch không sử dụng, có thể đưa cổng vào một VLAN riêng và shutdown. Ví dụ:

```ios
interface range g1/0/13-48
description UNUSED_PORT
switchport mode access
switchport access vlan 998
shutdown
```

Đối với các access port đang sử dụng cho thiết bị đầu cuối, PortFast và BPDU Guard có thể được sử dụng khi phù hợp:

```ios
interface range g1/0/1-12
switchport mode access
spanning-tree portfast
spanning-tree bpduguard enable
```

### 8.5.3. Sao lưu cấu hình

Sao lưu cấu hình giúp người quản trị có khả năng khôi phục thiết bị về trạng thái trước đó khi xảy ra sự cố hoặc thay đổi không thành công. Backup cần được thực hiện trước và sau khi thay đổi. Tệp backup nên được đặt tên thể hiện thiết bị, ngày và phiên bản, sau đó lưu tại vị trí được bảo vệ. Việc tồn tại một tệp backup chưa đủ để bảo đảm khả năng phục hồi. Người quản trị còn phải kiểm tra khả năng mở và khôi phục bản sao lưu. Trong mạng vận hành, SCP/SFTP hoặc kênh có mã hóa được ưu tiên hơn TFTP. TFTP chỉ thích hợp để minh họa trong môi trường lab cô lập vì không cung cấp xác thực và mã hóa.

### 8.5.4. Kiểm soát thay đổi

Mỗi thay đổi cấu hình cần được ghi nhận để có thể xác định được lý do, phạm vi, người thực hiện, kết quả và phương án khôi phục.

> *Bảng 8.3. Nội dung phiếu thay đổi tối thiểu*

| Trường | Nội dung |
| --- | --- |
| Lý do/phạm vi | Sự cố hoặc yêu cầu; thiết bị và dịch vụ bị ảnh hưởng |
| Hiện trạng | Cấu hình, output và backup trước thay đổi |
| Kế hoạch | Các bước, thời gian và người thực hiện |
| Kiểm thử | Phép thử trước/sau và tiêu chí thành công |
| Rollback | Điều kiện kích hoạt và cách khôi phục |
| Phê duyệt/kết quả | Người duyệt, log thực hiện và vấn đề còn lại |

## 8.6. Bảo vệ Wi-Fi, kiểm soát thiết bị lạ, phân vùng camera/IoT, bảo vệ tủ mạng và

**quản lý cổng kết nối**

Mạng LAN hiện nay không chỉ gồm máy tính và switch mà còn có access point, camera, thiết bị IoT và nhiều thiết bị đầu cuối khác. Các nhóm thiết bị này có đặc điểm sử dụng và mức độ tin cậy khác nhau nên cần được kiểm soát phù hợp thay vì đưa tất cả vào cùng một vùng mạng.

### 8.6.1. Bảo vệ Wi-Fi

Đối với mạng không dây, cần ưu tiên WPA3 khi thiết bị hỗ trợ. Với thiết bị cũ, tối thiểu nên sử dụng WPA2 với AES và tránh sử dụng WEP hoặc TKIP. Wi-Fi cán bộ và Wi-Fi khách cần sử dụng SSID/VLAN khác nhau. Ngoài ra:

- Tắt WPS.

- Thay tài khoản quản trị mặc định.

- Dùng HTTPS để quản trị.

- Hạn chế quản trị từ WAN.

- Bật Protected Management Frames khi phù hợp.

- Theo dõi access point lạ.

- Có thể sử dụng WPA2/WPA3-Enterprise và 802.1X khi quy mô hệ thống phù hợp. SSID khách chỉ nên truy cập Internet theo chính sách và không được phép truy cập vùng quản trị.

### 8.6.2. Kiểm soát thiết bị lạ

Thiết bị lạ là thiết bị xuất hiện trong hệ thống nhưng chưa được xác định rõ trong danh mục hoặc chưa được phê duyệt. Có thể phát hiện thiết bị lạ thông qua:

- Danh mục tài sản.

- MAC address table trên switch.

- DHCP binding.

- Wi-Fi controller hoặc access point.

- Công cụ giám sát. Khi phát hiện không nên vội xóa dấu vết. Quá trình xử lý cần thực hiện theo trình tự:

Xác minh → Cô lập có kiểm soát → Bảo toàn log → Thông báo.

### 8.6.3. Phân vùng camera và IoT

Camera và IoT thường có vòng đời sử dụng dài, giao diện quản trị hạn chế và chỉ cần truy cập một số dịch vụ nhất định. Do đó, các thiết bị này nên được đưa vào VLAN riêng. Camera/IoT chỉ nên được phép kết nối đến các dịch vụ cần thiết như: NVR, DNS, NTP và các đích khác đã được phê duyệt. Không nên cho phép camera hoặc IoT chủ động truy cập VLAN người dùng hoặc VLAN quản trị. Ngoài việc phân vùng, cần đổi mật khẩu mặc định, cập nhật firmware, tắt cloud/P2P nếu phương án không cho phép và quản lý thông tin tài khoản phù hợp.

### 8.6.4. Bảo vệ tủ mạng và cổng kết nối

Tủ mạng là nơi chứa các thiết bị có khả năng ảnh hưởng đến toàn bộ mạng LAN. Vì vậy, việc bảo vệ tủ mạng cũng là một phần của bảo đảm an toàn hệ thống. Tủ mạng cần được khóa và giới hạn người được phép tiếp cận. Các cổng console, USB và nút reset của thiết bị cũng cần được bảo vệ. Đối với switch, những cổng không sử dụng nên được shutdown và đưa vào VLAN riêng. Khi cần sử dụng lại, việc bật cổng phải được thực hiện có kiểm soát. Nhãn tài sản cũng không nên chứa mật khẩu hoặc địa chỉ quản trị nhạy cảm vì những thông tin này có thể hỗ trợ truy cập trái phép.

## 8.7. Bảo đảm điều kiện lắp đặt, nguồn điện và UPS cho thiết bị mạng

Bên cạnh các biện pháp cấu hình và phân vùng mạng, điều kiện lắp đặt vật lý và nguồn điện cũng ảnh hưởng trực tiếp đến khả năng hoạt động liên tục của hệ thống. Một thiết bị được cấu hình an toàn nhưng đặt trong môi trường không phù hợp hoặc nguồn điện không ổn định vẫn có thể gây gián đoạn dịch vụ.

### 8.7.1. Điều kiện lắp đặt thiết bị

Thiết bị mạng cần được đặt trong vị trí phù hợp, hạn chế người không có nhiệm vụ tiếp cận. Tủ mạng cần:

- Có khóa.

- Giới hạn người tiếp cận.

- Có thông gió.

- Quản lý cáp phù hợp. Các cổng console, USB và nút reset cần được bảo vệ để tránh những thao tác ngoài ý muốn hoặc không được phép.

### 8.7.2. Bảo đảm nguồn điện

Nguồn điện ổn định giúp router, switch, access point và các thiết bị liên quan duy trì hoạt động liên tục. Đường cấp nguồn cần được bố trí phù hợp với thiết bị và vị trí lắp đặt. Access point cũng cần được gắn cố định, cấp nguồn an toàn và đưa vào danh mục theo dõi.

### 8.7.3. Sử dụng và kiểm tra UPS

UPS được sử dụng để hỗ trợ thiết bị tiếp tục hoạt động trong một khoảng thời gian khi nguồn điện chính xảy ra sự cố. UPS cần:

- Có công suất phù hợp với tải thiết bị.

- Được theo dõi tình trạng pin.

- Được kiểm tra định kỳ.

- Thử chuyển nguồn theo kế hoạch. Việc có UPS nhưng không theo dõi pin hoặc không thử khả năng chuyển nguồn có thể khiến hệ thống không duy trì được hoạt động khi thực sự mất điện. Yêu cầu kiểm tra UPS và điều kiện lắp đặt cũng được xác định là một phần trong checklist.

## 8.8. Rà soát mô hình mạng có các điểm yếu về tài khoản, VLAN, Wi-Fi, cổng switch,

**nhãn thiết bị và sao lưu cấu hình**

Rà soát an toàn mạng là quá trình kiểm tra trạng thái hiện tại của hệ thống nhằm xác định những cấu hình, thiết bị hoặc cách tổ chức mạng chưa đáp ứng yêu cầu bảo đảm an toàn. Việc rà soát cần được thực hiện trước khi thay đổi cấu hình để người quản trị xác định được trạng thái ban đầu của hệ thống và có cơ sở so sánh kết quả trước và sau khi khắc phục. Trong bài thực hành, mô hình mạng gồm router, switch, access point, máy trạm và các thiết bị camera/IoT. Hệ thống được giả lập một số điểm yếu như sử dụng Telnet, tài khoản dùng chung, VLAN quản trị chưa được phân tách phù hợp, cổng switch không sử dụng nhưng vẫn mở, Wi-Fi có cơ chế bảo vệ yếu và chưa có bản sao lưu cấu hình.

### 8.8.1. Chuẩn bị và ghi nhận trạng thái ban đầu

Trước khi tiến hành rà soát, người học cần kiểm tra topology, đối chiếu các thiết bị trong mô hình và xác định rõ vai trò của từng router, switch, access point cũng như các thiết bị đầu cuối. Các thông tin cần ghi nhận gồm:

- Tên và mã thiết bị.

- Địa chỉ IP.

- VLAN đang sử dụng.

- Trạng thái các cổng kết nối.

- Phương thức quản trị.

- Trạng thái Wi-Fi.

- Vị trí lưu cấu hình và bằng chứng. Trạng thái này được sử dụng làm baseline trước khi thực hiện bất kỳ thay đổi nào. Người học cần chuẩn bị phương án truy cập console hoặc rollback để có thể khôi phục thiết bị nếu cấu hình mới làm mất khả năng quản trị.

### 8.8.2. Rà soát tài khoản quản trị

Kiểm tra tài khoản quản trị trên router, switch và access point nhằm xác định:

- Có đang sử dụng tài khoản mặc định hay không.

- Có nhiều người sử dụng chung một tài khoản hay không.

- Tài khoản không còn sử dụng đã được thu hồi chưa.

- Mật khẩu mặc định đã được thay đổi chưa. Tài khoản quản trị phải gắn với người hoặc vai trò cụ thể, đồng thời chỉ được cấp quyền phù hợp với nhiệm vụ.

### 8.8.3. Rà soát VLAN và phân vùng mạng

Kiểm tra danh sách VLAN trên switch và xác định thiết bị thuộc từng vùng mạng. Cần đặc biệt kiểm tra:

- VLAN quản trị.

- VLAN người dùng.

- Guest VLAN.

- VLAN camera/IoT. Nếu Wi-Fi khách, camera hoặc thiết bị IoT có khả năng truy cập trực tiếp VLAN quản trị thì phải ghi nhận đây là điểm chưa phù hợp để xử lý ở bước sau.

### 8.8.4. Rà soát Wi-Fi

Đối với access point cần kiểm tra:

- Cơ chế mã hóa đang sử dụng.

- SSID.

- VLAN được gán cho từng SSID.

- Trạng thái WPS.

- Tài khoản quản trị.

- Khả năng quản trị từ WAN.

Wi-Fi cần ưu tiên WPA3 khi thiết bị hỗ trợ hoặc tối thiểu WPA2-AES đối với thiết bị cũ; tránh WEP/TKIP. Wi-Fi cán bộ và Wi-Fi khách cần sử dụng SSID/VLAN riêng.

### 8.8.5. Rà soát cổng switch

Kiểm tra trạng thái các cổng switch bằng lệnh:

```ios
show interfaces status
```

Đối chiếu kết quả với topology để xác định các cổng không sử dụng nhưng vẫn đang hoạt động.

Những cổng này cần được ghi nhận để đưa vào VLAN không sử dụng và shutdown ở bước hardening.

### 8.8.6. Rà soát nhãn thiết bị

Nhãn thiết bị phải giúp nhận dạng tài sản nhưng không được chứa thông tin nhạy cảm.

Cần kiểm tra các nhãn trên:

- Router.

- Switch.

- Access point.

- Camera. Tủ mạng.

Nhãn không được ghi mật khẩu hoặc địa chỉ quản trị nhạy cảm.

### 8.8.7. Rà soát sao lưu cấu hình

Kiểm tra hệ thống đã có bản sao lưu cấu hình hay chưa.

Có thể sử dụng:

```ios
show running-config
show archive
show clock
show logging | last 30
```

Thực hiện sao lưu trong lab:

copy running-config <DIEM_LUU_LAB> Sau khi sao lưu cần kiểm tra tệp có thể sử dụng được và lưu thông tin về thiết bị, ngày và phiên bản.

### 8.8.8. Tổng hợp kết quả rà soát

Các điểm phát hiện nên được phân thành các nhóm:

Identity. Management. Segmentation. Port. Wi-Fi. Logging. Backup. Physical.

Không nên gộp nhiều nguyên nhân khác nhau thành một phát hiện chung chung.

## 8.9. Thực hiện checklist cấu hình an toàn cơ bản cho switch, router và access point

Sau khi hoàn thành quá trình rà soát, người học sử dụng checklist để kiểm tra và thực hiện các cấu hình an toàn cơ bản đối với thiết bị mạng. Checklist giúp chuẩn hóa quá trình kiểm tra và hạn chế bỏ sót các nội dung quan trọng.

### 8.9.1. Checklist an toàn cho switch

Đối với switch cần kiểm tra:

- Tài khoản quản trị.

- SSH.

- Timeout phiên quản trị.

- Log và thời gian.

- VLAN quản trị.

- Cổng switch không sử dụng.

- PortFast/BPDU Guard trên access port.

- Backup cấu hình. Cổng không sử dụng có thể cấu hình:

```ios
interface range <UNUSED_PORTS>
description UNUSED_PORT
switchport mode access
switchport access vlan 998
shutdown
```

Đối với access port:

```ios
interface range <USER_PORTS>
spanning-tree portfast
spanning-tree bpduguard enable
```

**Kiểm tra:**

```ios
show interfaces status
show spanning-tree inconsistentports
```

### 8.9.2. Checklist an toàn cho router

Router cần được kiểm tra về tài khoản quản trị, phương thức quản trị và nguồn được phép truy cập. Ví dụ:

```ios
username netadmin privilege 15 secret <MAT_KHAU_LAB>
ip ssh version 2
line vty 0 4
```

login local transport input ssh exec-timeout 10 0 Có thể giới hạn nguồn quản trị bằng:

access-class MGMT-SOURCES in

### 8.9.3. Checklist an toàn cho access point

Đối với access point cần kiểm tra:

- Tài khoản quản trị mặc định.

- HTTPS.

- WPA2-AES/WPA3.

- WPS.

- Guest SSID.

- Guest VLAN.

- Khả năng quản trị từ WAN.

- Cấu hình backup nếu nền tảng hỗ trợ. Trong mô hình thực hành, access point được yêu cầu chuyển sang WPA2-AES hoặc WPA3, tắt WPS, đổi tài khoản quản trị và gán Guest SSID vào Guest VLAN.

**Bảng Checklist cấu hình an toàn cơ bản**

| Nội dung | Switch | Router | Access Point |
| --- | --- | --- | --- |
| Tài khoản quản trị | ✓ | ✓ | ✓ |
| Đổi mật khẩu mặc định | ✓ | ✓ | ✓ |
| SSH/HTTPS | ✓ | ✓ | ✓ |
| Giới hạn nguồn quản trị | ✓ | ✓ | ✓ |
| Timeout | ✓ | ✓ | Theo nền tảng |
| Log/NTP | ✓ | ✓ | Theo nền tảng |
| Kiểm soát cổng unused | ✓ | Theo thiết bị | - |
| Backup | ✓ | ✓ | Theo nền tảng |
| WPA2-AES/WPA3 | - | - | ✓ |
| Tắt WPS | - | - | ✓ |
| Guest VLAN | - | Theo kiến trúc | ✓ |

## 8.10. Kiểm tra việc phân tách Wi-Fi khách, camera/IoT và vùng quản trị

Sau khi hoàn thành cấu hình, người học phải kiểm tra lại khả năng phân tách giữa các vùng mạng. Việc chỉ cấu hình VLAN chưa đủ; cần sử dụng các phép thử để chứng minh các luồng được phép và không được phép hoạt động đúng theo thiết kế.

> *Hình 8.4 Sơ đồ tình huống cần khoanh vùng*

### 8.10.1. Kiểm tra Wi-Fi khách

Kết nối một thiết bị vào Guest SSID. Thực hiện:

Guest → Internet: phải hoạt động theo chính sách.

Guest → VLAN quản trị: phải bị chặn.

Kết quả mong đợi của tài liệu Chương 8 là Guest có thể ra Internet nhưng không được truy cập LAN quản trị.

### 8.10.2. Kiểm tra camera và IoT

Camera và IoT cần được đặt trong VLAN riêng. Các luồng kiểm tra gồm:

| Nguồn | Đích | Kết quả |
| --- | --- | --- |
| Camera/IoT | NVR | Cho phép nếu cần |
| Camera/IoT | DNS | Cho phép |
| Camera/IoT | NTP | Cho phép |
| Camera/IoT | User VLAN | Chặn |
| Camera/IoT | Management VLAN | Chặn |

### 8.10.3. Kiểm tra vùng quản trị

Thực hiện đăng nhập SSH từ máy thuộc Management VLAN. Sau đó thử đăng nhập từ:

- Guest VLAN.

- User VLAN.

- Camera/IoT VLAN.

**Kết quả mong đợi:**

- Management VLAN → được phép.

- Các vùng không được cấp quyền → bị chặn.

### 8.10.4. Kiểm tra lại và lưu bằng chứng

Sau khi hoàn thành cấu hình, sử dụng:

```ios
show users
show login
show logging
show running-config | section line vty
show interfaces status
```

## 8.11. Lập danh mục biện pháp cần khắc phục theo mức ưu tiên

Sau quá trình rà soát và kiểm thử, các điểm yếu phát hiện được cần được tổng hợp thành danh mục để xác định thứ tự khắc phục. Không phải tất cả vấn đề đều có mức ảnh hưởng giống nhau, vì vậy việc lựa chọn thứ tự xử lý phải dựa trên mức độ rủi ro và khả năng triển khai. Danh mục cần ghi rõ tài sản, mô tả, ảnh hưởng, bằng chứng, giải pháp, người phụ trách, thời hạn hoàn thành và rủi ro còn lại. Tài liệu Chương 8 ưu tiên các vấn đề có ảnh hưởng cao và dễ bị khai thác như mật khẩu mặc định, quản trị từ Internet, Wi-Fi WEP, không phân vùng và không có backup.

> *Hình 8.5 Sơ đồ yêu cầu cho bài tập độc lập*

### 8.11.1. Xác định mức độ ưu tiên

Có thể xác định sơ bộ dựa trên:

Mức độ rủi ro = Mức ảnh hưởng × Khả năng xảy ra Sau đó xem xét thêm:

- Phụ thuộc giữa các thay đổi.

- Khả năng gây gián đoạn.

- Khả năng rollback.

- Phạm vi được phép xử lý.

Trong bài thực hành, người học được yêu cầu lựa chọn ba thay đổi ưu tiên và phải giải thích lý do lựa chọn. Có thể phân thành:

- P1 – Ưu tiên cao: cần xử lý sớm.

- P2 – Ưu tiên trung bình: xử lý theo kế hoạch.

- P3 – Ưu tiên thấp: theo dõi và xử lý trong kế hoạch dài hạn.

### 8.11.2. Lập bảng danh mục khắc phục

| Mã | Điểm yếu | Biện pháp | Ưu tiên |
| --- | --- | --- | --- |
| F01 | Mật khẩu mặc định | Thay mật khẩu, quản lý tài khoản | P1 |
| F02 | Telnet | Tắt Telnet, chuyển sang SSH | P1 |
| F03 | Guest chung VLAN quản trị | Tách Guest VLAN và áp chính sách | P1 |
| F04 | Camera/IoT truy cập Management | Tách VLAN và giới hạn luồng | P1 |
| F05 | Cổng unused đang mở | Parking VLAN + shutdown | P2 |
| F06 | Chưa có backup | Backup và thử phục hồi | P1/P2 |
| F07 | Nhãn có thông tin nhạy cảm | Thay nhãn | P2 |
| F08 | Firmware cũ | Lập kế hoạch nâng cấp/thay thế | P2/P3 |

### 8.11.3. Thực hiện khắc phục và retest

Trước khi thực hiện thay đổi phải:

- Có baseline.

- Có backup.

- Xác định tiêu chí thành công.

- Xác định điều kiện rollback. Sau khi thay đổi phải chạy lại toàn bộ test matrix. Nếu kết quả không đạt hoặc tác động vượt khỏi phạm vi dự kiến thì dừng và rollback. Kết quả cuối cùng cần chứng minh rằng cấu hình không an toàn đã được loại bỏ, dịch vụ hợp lệ vẫn hoạt động, quyền quản trị được kiểm soát và việc phân tách Guest VLAN được xác minh.

---

[← Chương 07](Chuong-07.md) | [← Mục lục Giáo trình](README.md) | [← Trang chủ Repo](../README.md) | [Chương 09 →](Chuong-09.md)
