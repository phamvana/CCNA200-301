# Chương 05: Tổng quan hạ tầng số, hệ thống thông tin và trách nhiệm quản trị mạng tại cấp xã/phường

> *Nguồn: Giáo trình **Quản trị mạng nâng cao – DTTYC** (Trang sách 119–143).*

---

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

1. Hiểu được mô hình tổng thể hạ tầng số tại cấp xã/phường, bao gồm trung tâm dữ liệu tỉnh, các nền tảng dùng chung, mạng truyền số liệu chuyên dùng, Internet và mạng LAN tại đơn vị.

2. Phân biệt được phạm vi trách nhiệm quản lý giữa hạ tầng tập trung và hạ tầng do đơn vị xã/phường trực tiếp quản lý.

3. Nắm được các yêu cầu cơ bản về kiến trúc, kết nối, quản trị mạng và an toàn hệ thống thông tin trong cơ quan nhà nước.

4. Hiểu được 5 cấp độ an toàn hệ thống thông tin và nguyên tắc áp dụng biện pháp bảo vệ phù hợp với cấp độ được phê duyệt.

5. Nhận biết được vai trò của phân vùng mạng, quản trị thiết bị, ghi nhật ký và phối hợp xử lý sự cố trong bảo đảm an toàn hệ thống.

## 5.1. Mô hình tổng thể: Trung tâm dữ liệu tỉnh, hệ thống/nền tảng dùng chung, Mạng

**truyền số liệu chuyên dùng, Internet và mạng LAN tại đơn vị**

Một UBND xã/phường không vận hành độc lập toàn bộ hệ thống thông tin mà chỉ quản lý một phần trong một hệ thống hạ tầng số có phạm vi rộng hơn. Khi cán bộ tại đơn vị sử dụng một ứng dụng nghiệp vụ, dữ liệu không được truyền trực tiếp từ máy tính của người dùng đến máy chủ ứng dụng mà phải đi qua nhiều thành phần mạng khác nhau. Trước tiên, dữ liệu được tạo ra từ máy tính hoặc thiết bị đầu cuối của người sử dụng. Thiết bị này kết nối vào mạng LAN có dây hoặc mạng Wi-Fi của đơn vị thông qua switch hoặc access point. Lưu lượng sau đó được chuyển đến thiết bị định tuyến hoặc tường lửa tại đơn vị để xác định đường đi phù hợp. Tùy theo loại dịch vụ mà người dùng đang truy cập, lưu lượng có thể được chuyển qua kết nối Internet hoặc qua Mạng truyền số liệu chuyên dùng. Nếu người dùng truy cập một hệ thống nghiệp vụ được vận hành tập trung, dữ liệu tiếp tục được truyền qua hạ tầng mạng chuyên dùng đến Trung tâm dữ liệu tỉnh hoặc hệ thống thông tin tương ứng. Tại đây, máy chủ hoặc nền tảng dùng chung xử lý yêu cầu và gửi kết quả trở lại thiết bị của người dùng theo đường truyền tương ứng. Như vậy, khi xem xét toàn bộ hệ thống, người quản trị mạng không nên chỉ nhìn vào switch hoặc máy tính tại trụ sở. Cần xem dịch vụ dưới góc độ kết nối từ đầu cuối người sử dụng đến hệ thống cung cấp dịch vụ, bao gồm cả mạng LAN tại đơn vị, thiết bị biên, đường truyền và hệ thống tập trung. Cách nhìn tổng thể này đặc biệt quan trọng trong quá trình xử lý sự cố. Ví dụ, nếu một cán bộ không truy cập được ứng dụng nghiệp vụ, nguyên nhân có thể xuất phát từ chính máy tính của người dùng, cấu hình mạng LAN, VLAN, gateway, thiết bị kết nối mạng chuyên dùng, đường truyền hoặc hệ thống ứng dụng tại Trung tâm dữ liệu. Nếu không hiểu đầy đủ đường đi của dịch vụ, cán bộ kỹ thuật rất dễ thay đổi cấu hình tại chỗ mặc dù nguyên nhân thực tế nằm ngoài phạm vi của đơn vị.

### 5.1.1. Trung tâm dữ liệu tỉnh

Trung tâm dữ liệu tỉnh là nơi tập trung các hệ thống máy chủ, hệ thống lưu trữ, thiết bị mạng, thiết bị bảo mật và các nền tảng phục vụ hoạt động số của cơ quan nhà nước. Các ứng dụng nghiệp vụ mà xã/phường sử dụng có thể được vận hành tại Trung tâm dữ liệu thay vì đặt máy chủ trực tiếp tại đơn vị. Mạng truyền số liệu chuyên dùng là hệ thống thông tin quy mô quốc gia, kết nối từ trung ương đến cấp xã. Mạng trục thực hiện việc chuyển tiếp kết nối giữa mạng nội bộ, trung tâm dữ liệu và các hệ thống thông tin; ở địa phương có trung tâm tỉnh và cổng kết nối để kết nối các đơn vị sử dụng dịch vụ với mạng trục. Đối với cán bộ CNTT tại xã/phường, Trung tâm dữ liệu tỉnh thường nằm ngoài phạm vi cấu hình trực tiếp. Cán bộ tại chỗ cần biết hệ thống nào đặt tại Trung tâm dữ liệu, địa chỉ hoặc tên miền dịch vụ, đường truy cập, đơn vị vận hành và đầu mối hỗ trợ để phối hợp khi xảy ra lỗi. Các thành phần cơ bản của Trung tâm dữ liệu tỉnh có thể gồm:

- Hệ thống máy chủ vật lý và máy chủ ảo.

- Hệ thống lưu trữ dữ liệu tập trung.

- Hệ thống sao lưu và phục hồi dữ liệu.

- Thiết bị mạng lõi và thiết bị cân bằng tải.

- Firewall, hệ thống phòng chống xâm nhập và bảo vệ ứng dụng.

- Hệ thống giám sát hạ tầng và an toàn thông tin.

- Trung tâm điều hành mạng hoặc giám sát an toàn thông tin.

- Hạ tầng điện, nguồn dự phòng, UPS và điều hòa chính xác. Trung tâm dữ liệu tỉnh thường được quản lý bởi cơ quan chuyên trách hoặc đơn vị được giao nhiệm vụ. Cán bộ quản trị mạng tại xã/phường không trực tiếp cấu hình máy chủ hoặc thiết bị tại đây. Khi xảy ra lỗi liên quan đến hệ thống tập trung, đơn vị tại chỗ có trách nhiệm kiểm tra mạng LAN, thiết bị đầu cuối và đường kết nối; sau đó cung cấp kết quả kiểm tra cho đầu mối vận hành Trung tâm dữ liệu. Các yêu cầu quan trọng đối với Trung tâm dữ liệu gồm tính sẵn sàng, khả năng sao lưu, khôi phục sau sự cố, kiểm soát truy cập, quản lý tài khoản, ghi nhật ký và giám sát liên tục. Hoạt động thay đổi cấu hình phải được kiểm soát, đánh giá ảnh hưởng và lưu hồ sơ.

> *Hình 5.1 Mô hình Tổng thể hạ tầng số cấp Tỉnh*

### 5.1.2. Hệ thống và nền tảng dùng chung

Hệ thống hoặc nền tảng dùng chung là các dịch vụ được nhiều cơ quan cùng khai thác, ví dụ nền tảng tích hợp và chia sẻ dữ liệu, hệ thống định danh, hệ thống quản lý văn bản, cổng dịch vụ hành chính công hoặc các ứng dụng nghiệp vụ chuyên ngành. Mạng TSLCD được thiết kế để kết nối các trung tâm dữ liệu, hệ thống thông tin và mạng nội bộ của cơ quan nhà nước; dữ liệu và nền tảng được kết nối, liên thông qua mạng phải tuân thủ các quy định pháp luật và kiến trúc số có liên quan. Đối với mỗi hệ thống tập trung, hồ sơ quản trị tại xã/phường nên xác định tối thiểu:

| Thông tin | Ví dụ |
| --- | --- |
| Tên hệ thống | Hệ thống nghiệp vụ A |
| Đơn vị chủ quản | Cơ quan cấp tỉnh |

| Đơn vị vận hành | Trung tâm dữ liệu/đơn vị được giao |
| --- | --- |
| Đường truy cập | TSLCD hoặc Internet |
| URL/IP | Theo hồ sơ được cấp |
| Yêu cầu mạng | DNS, gateway, cổng dịch vụ |
| Đầu mối hỗ trợ | Bộ phận vận hành |
| Phạm vi xã/phường | Kiểm tra LAN và cung cấp bằng chứng |

Mục đích của bảng này không phải để xã/phường quản lý máy chủ tập trung mà để biết điểm kết thúc trách nhiệm của mạng tại chỗ. Một số hệ thống và nền tảng dùng chung thường gặp gồm:

- Cổng dịch vụ công và hệ thống thông tin giải quyết thủ tục hành chính.

- Hệ thống quản lý văn bản và điều hành.

- Hệ thống thư điện tử công vụ.

- Hệ thống báo cáo và điều hành.

- Hệ thống hội nghị truyền hình.

- Nền tảng tích hợp và chia sẻ dữ liệu cấp tỉnh.

- Kho dữ liệu dùng chung và hệ thống danh mục dùng chung.

- Hệ thống định danh, xác thực và quản lý tài khoản tập trung.

- Các phần mềm nghiệp vụ chuyên ngành.

Nền tảng tích hợp và chia sẻ dữ liệu đóng vai trò kết nối các hệ thống trong tỉnh với cơ sở dữ liệu, nền tảng quốc gia và các hệ thống bên ngoài. Nhờ đó, dữ liệu có thể được khai thác và chia sẻ theo phân quyền, hạn chế việc nhập lại nhiều lần. Người dùng tại xã/phường thường truy cập hệ thống dùng chung thông qua trình duyệt web hoặc phần mềm chuyên dụng. Khả năng truy cập phụ thuộc đồng thời vào máy trạm, cấu hình mạng LAN, DNS, gateway, thiết bị biên, đường truyền và trạng thái của hệ thống tập trung. Vì vậy, khi một ứng dụng không hoạt động, không nên kết luận ngay rằng “mạng bị lỗi” hoặc “máy chủ bị lỗi”. Cán bộ quản trị cần kiểm tra lần lượt các điểm trên đường truyền và so sánh với những dịch vụ khác để khoanh vùng nguyên nhân.

### 5.1.3. Mạng truyền số liệu chuyên dùng

Mạng truyền số liệu chuyên dùng cung cấp hạ tầng kết nối phục vụ hoạt động của các cơ quan nhà nước và hỗ trợ kết nối giữa mạng của đơn vị sử dụng với các hệ thống, Trung tâm dữ liệu hoặc nền tảng được triển khai tập trung. Đối với một UBND xã/phường, điểm kết nối với Mạng truyền số liệu chuyên dùng thường được thực hiện thông qua thiết bị mạng do cơ quan có thẩm quyền hoặc đơn vị cung cấp dịch vụ triển khai. Thiết bị này có thể được lắp đặt ngay trong tủ mạng của xã/phường nhưng vị trí lắp đặt không quyết định quyền quản trị. Đây là nguyên tắc cần đặc biệt nhấn mạnh trong giáo trình. Một thiết bị đặt trong phòng máy của đơn vị vẫn có thể thuộc quyền quản lý của đơn vị cấp trên hoặc nhà cung cấp. Vì vậy, cán bộ tại xã/phường chỉ được thực hiện những thao tác đã được phân quyền, chẳng hạn kiểm tra nguồn điện, trạng thái cổng kết nối hoặc cung cấp thông tin phục vụ chẩn đoán sự cố. Nếu đường truyền chuyên dùng gặp vấn đề, cán bộ tại chỗ cần ghi nhận thời gian xảy ra sự cố, phạm vi người dùng bị ảnh hưởng, trạng thái kết nối tại thiết bị mạng và kết quả các phép kiểm tra được phép thực hiện. Những thông tin này sau đó được chuyển cho đơn vị vận hành để tiếp tục xử lý. Mạng truyền số liệu chuyên dùng được sử dụng để:

- Truy cập hệ thống và nền tảng dùng chung.

- Kết nối các hệ thống nghiệp vụ của cơ quan nhà nước.

- Trao đổi dữ liệu giữa các cơ quan theo phân quyền.

- Phục vụ hoạt động chỉ đạo, điều hành.

- Hỗ trợ hội nghị trực tuyến và các dịch vụ chuyên dùng khác.

Đơn vị tại chỗ có thể được phép kiểm tra nguồn điện, đèn tín hiệu, trạng thái cổng kết nối và khả năng liên lạc tới gateway. Tuy nhiên, cán bộ không được tự ý factory reset, thay đổi địa chỉ, route hoặc cấu hình của CPE khi chưa có sự đồng ý của đơn vị quản lý. Khi đường truyền chuyên dùng gặp sự cố, cần thu thập tối thiểu:

- Thời điểm bắt đầu xảy ra lỗi.

- Phạm vi người dùng hoặc dịch vụ bị ảnh hưởng.

- Trạng thái nguồn điện và đèn tín hiệu của CPE.

- Trạng thái interface trên router hoặc switch kết nối CPE.

- Kết quả kiểm tra IP, gateway và đường đi.

- Kết quả so sánh giữa truy cập Internet và hệ thống chuyên dùng.

- Log hoặc ảnh chụp màn hình có mốc thời gian.

- Mã đường truyền, mã thiết bị và thông tin đầu mối hỗ trợ.

### 5.1.4. Internet

Internet là kênh kết nối cho các dịch vụ được phép truy cập qua mạng công cộng. Kết nối Internet tại đơn vị thường bao gồm ONT/modem, router hoặc firewall, kết nối WAN và các chính sách NAT/firewall tương ứng. Internet và Mạng TSLCD không nên được coi là cùng một đường truyền. Một người dùng có thể truy cập Internet bình thường nhưng vẫn không truy cập được hệ thống nghiệp vụ trên mạng chuyên dùng. Internet cung cấp khả năng truy cập các dịch vụ bên ngoài không đi qua Mạng truyền số liệu chuyên dùng. Đây là đường kết nối cần thiết nhưng cũng là một trong những nguồn phát sinh rủi ro an toàn thông tin đối với đơn vị. Internet thường phục vụ:

- Tra cứu thông tin và văn bản.

- Truy cập các cổng thông tin công cộng.

- Cập nhật hệ điều hành và phần mềm.

- Sử dụng các dịch vụ trực tuyến được phép.

- Kết nối hội nghị trực tuyến.

- Gửi, nhận thư điện tử và trao đổi công việc theo quy định.

- Hỗ trợ người dân thực hiện dịch vụ công trực tuyến.

Tại đơn vị, đường truyền Internet thường kết thúc tại modem hoặc ONT. Từ đó, kết nối được đưa vào router hoặc firewall để thực hiện định tuyến, NAT, lọc truy cập và ghi nhật ký.

> *Hình 5.2. Tổng quan Internet của xã/ phường*

Không nên nối trực tiếp mạng nội bộ với modem Internet mà không có thiết bị kiểm soát ở lớp biên. Router hoặc firewall cần áp dụng các chính sách tối thiểu như:

- Chỉ cho phép kết nối từ bên trong ra ngoài theo nhu cầu.

- Chặn kết nối không cần thiết từ Internet vào mạng nội bộ.

- Không mở giao diện quản trị thiết bị trực tiếp từ Internet.

- Kiểm soát NAT, VPN và các cổng dịch vụ được công bố.

- Ghi nhật ký truy cập và cảnh báo sự kiện bất thường.

- Hạn chế hoặc cô lập thiết bị không đáng tin cậy.

- Tách Wi-Fi khách khỏi mạng nghiệp vụ.

Mạng chuyên dùng và Internet có thể cùng được kết nối vào một router hoặc firewall, nhưng phải được phân biệt rõ theo interface, địa chỉ, route và chính sách. Việc Internet hoạt động không đồng nghĩa đường mạng chuyên dùng đang hoạt động và ngược lại.

### 5.1.5. Mạng LAN tại xã/phường

q

> *Hình 5.2. Mô hình mạng phân cấp và kết nối đến WAN, Internet và Trung tâm dữ liệu*

Mạng LAN là lớp hạ tầng gần người sử dụng nhất và thường bao gồm cáp, patch panel, tủ mạng, switch, access point, router/firewall, máy trạm, máy in, camera, thiết bị hội nghị và các thiết bị khác. Theo mô hình thiết kế Campus LAN của Cisco, mạng có thể được tổ chức theo ba lớp chức năng:

- Access: nơi người dùng và thiết bị đầu cuối kết nối trực tiếp.

- Distribution: tổng hợp các lớp Access và là vị trí thực hiện nhiều chức năng định tuyến, chính sách và kiểm soát.

- Core: cung cấp kết nối giữa các khu vực Distribution trong mạng lớn. Cisco nhấn mạnh thiết kế phân cấp giúp mạng dễ quản lý, dễ mở rộng và cô lập lỗi tốt hơn. Tuy nhiên, một địa điểm nhỏ không nhất thiết cần cả ba lớp vật lý; Distribution và Core có thể được gộp thành kiến trúc collapsed core. Để nâng cao an toàn và thuận tiện trong quản lý, mạng LAN không nên tổ chức dưới dạng một mạng phẳng cho toàn bộ thiết bị. Các nhóm thiết bị có chức năng và mức độ an toàn khác nhau cần được phân chia thành các VLAN. Một phương án phân vùng tham khảo gồm:

**Vùng mạng Đối tượng sử dụng Yêu cầu kiểm soát**

Máy tính, máy in, máy quét tại Bộ Được truy cập hệ thống nghiệp vụ VLAN Một cửa phận Một cửa cần thiết VLAN chuyênMáy tính và máy in của các bộ phận Truy cập theo nhu cầu công việc môn chuyên môn Máy quản trị, switch, access point, Chỉ cán bộ được phân quyền truy VLAN quản trị firewall cập VLAN Camera, đầu ghi và thiết bị thông Cô lập khỏi mạng người dùng camera/IoT minh VLAN Wi-FiThiết bị của khách và thiết bị cá nhân Chỉ truy cập Internet khách được phép Lưu lượng giữa các VLAN phải đi qua router, switch lớp 3 hoặc firewall để áp dụng chính sách. Không nên cho phép mọi VLAN truy cập tự do lẫn nhau. Wi-Fi khách và camera/IoT cần được cô lập khỏi mạng nghiệp vụ và vùng quản trị. Đối với mạng LAN, đơn vị cần quản lý tối thiểu:

- Sơ đồ vật lý và sơ đồ logic.

- Danh sách thiết bị và địa chỉ IP quản trị.

- Bảng đấu nối từ ổ cắm đến patch panel và switch port.

- Bảng VLAN, subnet, gateway và DHCP.

- Danh sách tài khoản và phạm vi quản trị.

- Bản sao lưu cấu hình thiết bị.

- Nhật ký thay đổi và nhật ký sự cố.

- Danh bạ đầu mối hỗ trợ và chuyển cấp.

## 5.2. Phân định phạm vi trách nhiệm giữa hạ tầng tập trung và hạ tầng do đơn vị

xã/phường trực tiếp quản lý. Sau khi xác định được các thành phần tạo nên một dịch vụ hoàn chỉnh, bước tiếp theo là xác định đơn vị hoặc cá nhân nào có trách nhiệm quản lý từng thành phần. Trong thực tế, một hệ thống thông tin thường có nhiều bên cùng tham gia. Có cơ quan chịu trách nhiệm chủ quản, đơn vị chuyên trách vận hành hệ thống tập trung, nhà cung cấp chịu trách nhiệm đường truyền hoặc thiết bị dịch vụ và cán bộ CNTT tại xã/phường chịu trách nhiệm đối với phần hạ tầng được phân công tại đơn vị. Việc phân định rõ trách nhiệm có ý nghĩa đặc biệt quan trọng vì một thao tác kỹ thuật không đúng thẩm quyền có thể làm mất kết nối của toàn bộ đơn vị hoặc ảnh hưởng đến các hệ thống khác.

### 5.2.1. Nguyên tắc phân định trách nhiệm

Phạm vi trách nhiệm phải được xác định dựa trên quyết định phân công, hồ sơ kỹ thuật, hợp đồng dịch vụ, quy chế vận hành và phương án bảo đảm an toàn của hệ thống. Không nên suy luận rằng một thiết bị thuộc quyền quản trị của xã/phường chỉ vì thiết bị đó được đặt tại trụ sở xã/phường. Ví dụ, một thiết bị CPE của Mạng truyền số liệu chuyên dùng có thể nằm ngay trong tủ rack của đơn vị. Cán bộ tại chỗ có thể theo dõi nguồn điện và trạng thái đường kết nối nhưng tài khoản quản trị, cấu hình định tuyến và các thông số dịch vụ có thể do một đơn vị khác quản lý. Ngược lại, các thiết bị như switch truy cập, access point, hệ thống cáp, patch panel hoặc các điểm mạng thường cần được cán bộ tại đơn vị theo dõi thường xuyên vì chúng trực tiếp phục vụ người dùng tại trụ sở. Do đó, trước khi can thiệp vào một thiết bị, cán bộ cần xác định ba vấn đề: thiết bị thuộc hệ thống nào, đơn vị nào chịu trách nhiệm quản lý và bản thân cán bộ được phép thực hiện những thao tác nào. Việc phân định trách nhiệm cần tuân theo các nguyên tắc sau:

- Xác định rõ chủ quản, đơn vị vận hành và đơn vị phối hợp đối với từng thành phần.

- Phân biệt quyền theo dõi, quyền khai thác và quyền thay đổi cấu hình.

- Thiết bị đặt tại xã/phường không mặc nhiên thuộc quyền quản trị của cán bộ tại chỗ.

- Mọi thay đổi phải đúng thẩm quyền và tuân thủ quy trình kiểm soát thay đổi.

- Khi sự cố vượt phạm vi, đơn vị tại chỗ có trách nhiệm thu thập bằng chứng và chuyển cấp.

- Không tự ý xử lý thiết bị của nhà cung cấp hoặc đơn vị cấp trên.

Có thể phân loại các thành phần thành ba nhóm:

- R – Trực tiếp quản lý: đơn vị được phép vận hành và thay đổi trong phạm vi được giao.

- C – Phối hợp quản lý: đơn vị được theo dõi, kiểm tra ban đầu và cung cấp bằng chứng.

- D – Phụ thuộc: thành phần nằm ngoài phạm vi quản lý nhưng ảnh hưởng đến dịch vụ tại đơn vị.

### 5.2.2. Hạ tầng tập trung

Hạ tầng tập trung gồm Trung tâm dữ liệu tỉnh, hệ thống và nền tảng dùng chung, cơ sở dữ liệu, Mạng truyền số liệu chuyên dùng cùng các hệ thống giám sát và bảo mật tập trung. Đơn vị cấp tỉnh hoặc đơn vị vận hành được giao nhiệm vụ chịu trách nhiệm:

- Quản lý máy chủ, hệ thống lưu trữ và hạ tầng ảo hóa.

- Quản lý cơ sở dữ liệu và hệ thống sao lưu tập trung.

- Vận hành hệ thống dùng chung và phần mềm nghiệp vụ.

- Quản lý thiết bị mạng lõi và thiết bị bảo mật tập trung.

- Quản lý kết nối Mạng truyền số liệu chuyên dùng.

- Cấp và thu hồi quyền truy cập hệ thống theo thẩm quyền.

- Theo dõi hiệu năng, nhật ký và sự kiện an toàn thông tin.

- Thực hiện cập nhật, vá lỗi và kiểm soát thay đổi.

- Tổ chức sao lưu, phục hồi và ứng cứu sự cố.

- Hỗ trợ các đơn vị xã/phường khi sự cố vượt phạm vi tại chỗ.

Cán bộ xã/phường không trực tiếp thay đổi máy chủ, cơ sở dữ liệu, hệ thống nghiệp vụ hoặc cấu hình mạng lõi. Khi phát hiện lỗi, đơn vị cần kiểm tra phần hạ tầng tại chỗ, ghi nhận kết quả và chuyển thông tin cho đầu mối vận hành tập trung.

### 5.2.3. Hạ tầng do xã/phường trực tiếp quản lý

Hạ tầng tại xã/phường thường gồm mạng LAN, thiết bị chuyển mạch, mạng Wi-Fi, hệ thống cáp, điểm mạng và thiết bị đầu cuối. Phạm vi cụ thể phụ thuộc vào phân công của cơ quan chủ quản. Đơn vị xã/phường thường trực tiếp thực hiện:

- Quản lý tủ mạng, patch panel và hệ thống cáp nội bộ.

- Quản lý switch và access point thuộc tài sản của đơn vị.

- Theo dõi trạng thái router hoặc firewall theo quyền được cấp.

- Quản lý VLAN, cổng access và trunk theo cấu hình được phê duyệt.

- Quản lý máy tính, máy in, máy quét và thiết bị hội nghị.

- Quản lý điểm mạng và bảng đấu nối.

- Quản lý Wi-Fi công vụ và Wi-Fi khách.

- Kiểm tra nguồn điện, UPS và điều kiện hoạt động của thiết bị.

- Cập nhật danh mục tài sản, địa chỉ IP và sơ đồ mạng.

- Sao lưu cấu hình của thiết bị thuộc quyền quản lý.

- Ghi nhật ký thay đổi và nhật ký xử lý sự cố.

- Thực hiện kiểm tra ban đầu trước khi chuyển cấp.

Mọi thay đổi liên quan đến IP, VLAN, route, NAT, firewall rule hoặc kết nối liên vùng phải tuân thủ quy trình. Cán bộ tại chỗ chỉ được thực hiện khi có quyền và có phương án khôi phục nếu thay đổi không đạt kết quả.

### 5.2.4. Ma trận trách nhiệm tham khảo

**Đơn vị cấp tỉnh/đơn vị**

**Thành phần Xã/phường Nhà cung cấp**

**vận hành**

Hỗ trợ theo hợp Trung tâm dữ liệu tỉnh Quản lý và vận hành Khai thác, báo lỗi đồng Vận hành, cấp quyền,Sử dụng, kiểm tra đầu Hệ thống dùng chung Hỗ trợ kỹ thuật giám sát cuối

**Đơn vị cấp tỉnh/đơn vị Xã/phường**

**Thành phần Nhà cung cấp**

**vận hành**

Mạng truyền số liệuQuản lý chính sách và kếtTheo dõi, thu bằng Vận hành đường chuyên dùng nối chứng truyền Kiểm tra nguồn và Cấu hình, sửa CPE mạng chuyên dùng Quản lý hoặc giám sát trạng thái chữa Theo quy định của cơ Theo dõi tình trạng sửCung cấp và Đường truyền Internet quan chủ quản dụng khắc phục Kiểm tra nguồn, đèn Modem/ONT Giám sát khi cần Quản lý cấu hình tín hiệu Router/firewall tại đơnBan hành chính sách hoặcVận hành theo phân Hỗ trợ nếu thuê vị cấu hình chuẩn quyền dịch vụ Trực tiếp quản lý nếu Switch và access point Hướng dẫn, kiểm tra Bảo hành, hỗ trợ được giao Hệ thống cáp và điểm Thi công, bảo Hướng dẫn tiêu chuẩn Trực tiếp quản lý mạng hành Quản lý, sử dụngBảo hành, sửa Máy tính và máy in Ban hành tiêu chuẩn hằng ngày chữa Ban hành chính sách kếtQuản lý vật lý, theo Camera/IoT Hỗ trợ thiết bị nối dõi Ghi nhận và cung cấp Cung cấp log Nhật ký và giám sát Giám sát tập trung log đường truyền Ma trận trên chỉ mang tính tham khảo. Khi áp dụng phải căn cứ vào phân công, hồ sơ kỹ thuật và hợp đồng cụ thể.

### 5.2.5. Các vai trò trong quản lý hệ thống

Để phân định trách nhiệm rõ ràng hơn, có thể chia các bên liên quan thành bốn nhóm chính. Chủ quản hệ thống là cơ quan chịu trách nhiệm chung đối với hệ thống thông tin. Chủ quản xác định mục tiêu sử dụng, phạm vi và các yêu cầu quản lý đối với hệ thống. Đơn vị vận hành là đơn vị được giao thực hiện các công việc kỹ thuật hằng ngày như duy trì máy chủ, thiết bị mạng, ứng dụng, sao lưu hoặc giám sát hệ thống. Nhà cung cấp có thể chịu trách nhiệm đối với đường truyền, thiết bị CPE, dịch vụ Internet hoặc một số dịch vụ kỹ thuật được thuê ngoài. Cán bộ CNTT tại xã/phường chịu trách nhiệm thực hiện những công việc tại đơn vị theo phạm vi được giao, chẳng hạn quản lý thiết bị người dùng, theo dõi mạng LAN, kiểm tra kết nối, lưu hồ sơ và phối hợp xử lý sự cố. Trong một sự cố, bốn vai trò này có thể phải phối hợp với nhau. Cán bộ tại xã/phường không nhất thiết là người trực tiếp sửa tất cả các lỗi, nhưng phải có khả năng xác định lỗi có khả năng nằm ở đâu và chuyển thông tin đến đúng đơn vị.

### 5.2.6. Áp dụng ma trận RACI

Ma trận RACI có thể được sử dụng để thể hiện rõ trách nhiệm của từng bên trong một công việc. Trong đó, người Responsible là người trực tiếp thực hiện công việc; người hoặc đơn vị Accountable chịu trách nhiệm cuối cùng; Consulted là bên được tham vấn hoặc phối hợp; còn Informed là bên cần được thông báo về kết quả. Ví dụ, khi một máy tính của cán bộ mất kết nối mạng, cán bộ CNTT tại xã/phường thường là người trực tiếp kiểm tra. Nếu phát hiện switch tại đơn vị hoạt động bình thường nhưng CPE của mạng chuyên dùng mất kết nối, cán bộ tại chỗ sẽ chuyển thông tin cho đơn vị vận hành hoặc nhà cung cấp. Khi đó, vai trò của cán bộ xã/phường chuyển từ người trực tiếp xử lý sang người cung cấp thông tin và phối hợp. Ma trận RACI phải được xây dựng dựa trên thực tế quản lý của đơn vị. Không nên sử dụng một bảng RACI mẫu như một quy định áp dụng cố định cho tất cả các xã/phường.

### 5.2.7. Giới hạn quyền can thiệp

Cán bộ quản trị mạng cần phân biệt rõ giữa việc kiểm tra trạng thái và việc thay đổi cấu hình. Việc kiểm tra trạng thái có thể bao gồm quan sát đèn tín hiệu, xác minh nguồn điện, kiểm tra trạng thái port, kiểm tra địa chỉ IP hoặc thực hiện các phép thử kết nối được cho phép. Thay đổi cấu hình lại có mức độ ảnh hưởng lớn hơn. Những thao tác như thay đổi địa chỉ mạng, VLAN, route, NAT, firewall rule, cấu hình WAN hoặc reset thiết bị có thể ảnh hưởng trực tiếp đến hoạt động của nhiều người dùng. Do đó, nếu thiết bị hoặc cấu hình không nằm trong phạm vi được giao, cán bộ tại chỗ không nên tự ý thay đổi chỉ để thử khắc phục sự cố. Khi sự cố vượt khỏi quyền xử lý, nhiệm vụ của cán bộ là thu thập thông tin kỹ thuật chính xác, lưu lại bằng chứng và chuyển sự cố cho đơn vị có thẩm quyền.

### 5.2.7. Trách nhiệm của xã/phường khi xảy ra sự cố

Khi phát hiện sự cố, cán bộ tại xã/phường cần:

1. Ghi nhận thời điểm và người thông báo sự cố.

2. Xác định phạm vi ảnh hưởng: một máy, một phòng, một VLAN hay toàn đơn vị.

3. Kiểm tra nguồn điện, cáp, trạng thái cổng và thiết bị.

4. Kiểm tra IP, subnet mask, gateway và DNS của máy trạm.

5. Kiểm tra khả năng truy cập gateway, Internet và hệ thống nghiệp vụ.

6. So sánh kết quả giữa các máy hoặc các VLAN.

7. Thu thập log, ảnh chụp và kết quả phép thử.

8. Không thay đổi thiết bị ngoài phạm vi quản lý.

9. Chuyển cấp đúng đầu mối kèm đầy đủ bằng chứng.

10. Theo dõi kết quả và cập nhật nhật ký sự cố. Ví dụ, nếu Internet vẫn hoạt động nhưng không truy cập được hệ thống nghiệp vụ, đơn vị cần kiểm tra VLAN, gateway, route đến CPE và trạng thái kết nối mạng chuyên dùng. Nếu phần LAN tại chỗ hoạt động bình thường, cần chuyển cấp cho đơn vị vận hành mạng chuyên dùng hoặc hệ thống tập trung.

## 5.3. Khái quát các yêu cầu về kiến trúc, kết nối, quản lý mạng và an toàn hệ thống

thông tin trong cơ quan nhà nước. Hạ tầng mạng trong cơ quan nhà nước phải được tổ chức thống nhất với kiến trúc số của cơ quan chủ quản, đáp ứng yêu cầu nghiệp vụ, duy trì hoạt động ổn định và bảo đảm an toàn thông tin. Việc đầu tư, kết nối hoặc thay đổi hệ thống phải được xem xét trên nhiều phương diện, bao gồm kiến trúc tổng thể, phạm vi quản lý, luồng trao đổi dữ liệu, khả năng dự phòng và mức độ an toàn của hệ thống.

### 5.3.1. Kiến trúc tổng thể

Kiến trúc hạ tầng số cần thể hiện đầy đủ mối liên hệ giữa Trung tâm dữ liệu tỉnh, hệ thống và nền tảng dùng chung, Mạng truyền số liệu chuyên dùng, Internet, mạng LAN/Wi-Fi tại đơn vị và các thiết bị đầu cuối. Các thành phần này phải được tổ chức thành một mô hình thống nhất để thuận tiện quản lý, mở rộng, giám sát và xử lý sự cố. Về cấu trúc, hệ thống có thể được phân thành các lớp gồm hạ tầng tập trung, nền tảng và ứng dụng, hạ tầng kết nối, mạng tại đơn vị và thiết bị người dùng. Mỗi lớp có chức năng và phạm vi trách nhiệm khác nhau nhưng cùng tham gia vào quá trình cung cấp dịch vụ số cho cơ quan nhà nước, người dân và doanh nghiệp. Kiến trúc phải xác định rõ ranh giới của từng hệ thống, điểm kết nối với bên ngoài, đường đi của dữ liệu và vị trí áp dụng các biện pháp bảo vệ. Đồng thời, cần xác định đơn vị chủ quản, đơn vị vận hành, nhà cung cấp và bộ phận phối hợp đối với từng thành phần. Một thiết bị được đặt tại trụ sở xã/phường không mặc nhiên thuộc quyền thay đổi cấu hình của cán bộ tại chỗ. Khi bổ sung thiết bị, đường truyền hoặc phần mềm mới, đơn vị phải đánh giá mức độ tương thích với kiến trúc hiện tại. Việc triển khai không được làm thay đổi tùy tiện cấu trúc mạng, tạo kết nối không được kiểm soát hoặc ảnh hưởng đến phương án bảo đảm an toàn thông tin đã được phê duyệt.

### 5.3.2. Kết nối mạng

Kết nối mạng phải phục vụ đúng nhu cầu nghiệp vụ, đúng đối tượng và đúng phạm vi được phép. Mỗi kết nối cần xác định rõ nguồn, đích, dịch vụ sử dụng, giao thức, cổng kết nối và đơn vị chịu trách nhiệm vận hành. Các kết nối không còn nhu cầu phải được rà soát và loại bỏ để hạn chế nguy cơ mất an toàn. Mạng truyền số liệu chuyên dùng được sử dụng để kết nối các cơ quan nhà nước với Trung tâm dữ liệu, hệ thống dùng chung và các nền tảng phục vụ chỉ đạo, điều hành. Đơn vị xã/phường có trách nhiệm theo dõi trạng thái kết nối, quản lý thông tin về mã kênh và đầu mối hỗ trợ, nhưng không tự ý thay đổi cấu hình CPE hoặc thiết bị thuộc quyền quản lý của đơn vị vận hành tuyến trên. Kết nối Internet phải đi qua router hoặc firewall để thực hiện định tuyến, NAT, lọc truy cập và ghi nhật ký. Không nên kết nối trực tiếp mạng nội bộ hoặc thiết bị người dùng với modem/ONT mà không có lớp kiểm soát. Các kết nối từ Internet vào mạng cơ quan chỉ được mở khi có nhu cầu thực tế, được phê duyệt và có biện pháp bảo vệ phù hợp. Mạng chuyên dùng và Internet có thể cùng kết nối vào một router hoặc firewall nhưng phải được phân biệt rõ theo interface, địa chỉ, route và chính sách. Việc Internet vẫn hoạt động không có nghĩa đường mạng chuyên dùng hoặc hệ thống nghiệp vụ đang hoạt động bình thường. Kết nối giữa các vùng mạng nội bộ cũng cần được kiểm soát. Mạng người dùng, mạng quản trị, camera/IoT và Wi-Fi khách không nên đặt chung trong một mạng phẳng. Lưu lượng giữa các vùng phải đi qua router, switch lớp 3 hoặc firewall để áp dụng chính sách truy cập. Chỉ những luồng thực sự cần cho hoạt động nghiệp vụ mới được phép đi qua.

### 5.3.3. Phân vùng và kiểm soát truy cập

Phân vùng mạng giúp giới hạn phạm vi quảng bá, giảm nguy cơ lây lan sự cố và tạo vị trí áp dụng chính sách an toàn. Việc phân vùng cần dựa trên chức năng, mức độ tin cậy và nhu cầu trao đổi dữ liệu của từng nhóm thiết bị, thay vì chỉ dựa trên tên phòng hoặc cơ cấu tổ chức. Tại xã/phường, có thể phân chia mạng thành vùng Bộ phận Một cửa, vùng chuyên môn, vùng quản trị, vùng camera/IoT và vùng Wi-Fi khách. Mỗi vùng được gán VLAN và dải địa chỉ riêng. Việc trao đổi dữ liệu giữa các vùng phải được xác định trong ma trận truy cập, trong đó nêu rõ vùng nguồn, vùng đích, dịch vụ được phép và lý do nghiệp vụ. Vùng quản trị phải được bảo vệ chặt chẽ và chỉ cho phép máy quản trị hoặc người được phân quyền truy cập. Camera và thiết bị IoT cần được cô lập khỏi máy tính người dùng vì các thiết bị này thường có khả năng bảo mật hạn chế. Wi-Fi khách chỉ nên được truy cập Internet và không được kết nối đến mạng nghiệp vụ, vùng quản trị hoặc hệ thống camera. Chính sách truy cập cần tuân theo nguyên tắc chỉ cấp quyền cần thiết. Những lưu lượng không được xác định hoặc không còn nhu cầu phải bị từ chối. Các rule trên router hoặc firewall cần được rà soát định kỳ để phát hiện rule quá rộng, trùng lặp hoặc không còn sử dụng.

### 5.3.4. Quản lý tài sản và hồ sơ mạng

Quản lý tài sản là nền tảng của công tác quản trị mạng. Mỗi thiết bị cần được ghi nhận bằng mã tài sản hoặc mã quản lý, tên thiết bị, loại, model, serial, vị trí, vai trò, địa chỉ IP, địa chỉ MAC, phiên bản phần mềm, người phụ trách và trạng thái sử dụng. Các thông tin này cần được kiểm tra và cập nhật định kỳ. Đối với điểm mạng, hồ sơ phải cho phép truy vết từ ổ cắm tại phòng đến cổng patch panel, switch port và VLAN tương ứng. Việc đánh mã thống nhất giúp kỹ thuật viên xác định đúng vị trí khi đấu nối, thay đổi hoặc xử lý sự cố, tránh thao tác nhầm cổng làm ảnh hưởng đến người dùng khác. Đơn vị cần duy trì sơ đồ vật lý, sơ đồ logic, bảng địa chỉ IP, bảng VLAN, bảng đấu nối, danh mục tài sản, ma trận truy cập và danh bạ đầu mối hỗ trợ. Các tài liệu phải ghi rõ người quản lý, số phiên bản, ngày cập nhật và phạm vi sử dụng. Sơ đồ và hồ sơ phải phản ánh đúng trạng thái đang vận hành. Khi thay đổi thiết bị, địa chỉ, cổng switch hoặc VLAN, đơn vị phải cập nhật đồng thời cấu hình, sơ đồ và bảng đấu nối. Một sơ đồ đẹp nhưng thiếu mã cổng, phiên bản hoặc ngày cập nhật sẽ khó sử dụng khi xảy ra sự cố.

### 5.3.5. Quản trị thiết bị và kiểm soát thay đổi

Thiết bị mạng phải được quản trị thông qua giao thức an toàn như SSH hoặc HTTPS. Những giao thức quản trị không mã hóa và dịch vụ không cần thiết phải được tắt. Nguồn được phép truy cập giao diện quản trị cần được giới hạn trong vùng quản trị hoặc trên các máy được chỉ định. Tài khoản quản trị phải được cấp theo nhiệm vụ và sử dụng tài khoản cá nhân khi hệ thống hỗ trợ. Không nên sử dụng chung một tài khoản quản trị cho nhiều người vì khó xác định trách nhiệm khi xảy ra thay đổi. Quyền truy cập phải được rà soát, điều chỉnh hoặc thu hồi khi nhân sự thay đổi vị trí công tác. Mật khẩu quản trị không được lưu trong tài liệu phát hành rộng hoặc chia sẻ qua kênh không an toàn. Đối với hệ thống có hỗ trợ, cần áp dụng xác thực nhiều yếu tố, cơ chế khóa tài khoản và ghi nhật ký các lần đăng nhập quản trị. Mọi thay đổi đối với địa chỉ IP, VLAN, route, NAT, firewall rule, tài khoản hoặc cấu hình thiết bị phải được kiểm soát. Trước khi thực hiện, cần xác định mục đích, phạm vi ảnh hưởng, thời gian triển khai, người phê duyệt, phương án kiểm tra và phương án khôi phục. Cấu hình thiết bị cần được sao lưu trước và sau khi thay đổi. Nếu kết quả kiểm tra không đạt hoặc phạm vi ảnh hưởng vượt dự kiến, người thực hiện phải dừng thao tác và khôi phục trạng thái ban đầu. Kết quả thay đổi, bằng chứng kiểm tra và cấu hình mới phải được ghi vào nhật ký.

### 5.3.6. Vận hành, giám sát và ghi nhật ký

Hệ thống mạng cần được theo dõi thường xuyên để phát hiện sớm tình trạng mất kết nối, quá tải, lỗi thiết bị hoặc dấu hiệu bất thường. Các chỉ số cơ bản gồm trạng thái thiết bị, trạng thái cổng, CPU, RAM, băng thông, độ trễ, tỷ lệ mất gói, trạng thái VPN, số lượng kết nối và dung lượng lưu trữ. Hoạt động giám sát có thể được thực hiện bằng ICMP, SNMP, Syslog hoặc công cụ quản lý tập trung. Cảnh báo cần được thiết lập theo mức độ ảnh hưởng và gửi đến đúng người phụ trách. Không nên tạo quá nhiều cảnh báo không cần thiết vì có thể làm người vận hành bỏ qua sự kiện quan trọng. Thiết bị mạng và máy chủ cần được đồng bộ thời gian bằng NTP. Thời gian chính xác giúp đối chiếu nhật ký giữa máy trạm, switch, router, firewall, đường truyền và hệ thống nghiệp vụ. Nếu thời gian giữa các thiết bị sai lệch, việc xác định trình tự xảy ra sự cố sẽ gặp nhiều khó khăn. Nhật ký vận hành phải ghi được ai thực hiện, thực hiện việc gì, vào thời điểm nào, lý do, kết quả và phương án khôi phục. Khi xảy ra sự cố, đơn vị cần lưu lại triệu chứng, phạm vi ảnh hưởng, các phép kiểm tra, kết quả thực tế và đầu mối đã chuyển cấp. Khi báo cáo sự cố, không nên chỉ thông báo chung chung như “mạng lỗi” hoặc “không vào được hệ thống”. Báo cáo cần kèm theo mốc thời gian, địa chỉ nguồn và đích, trạng thái interface, kết quả ping, log, ảnh chụp và những bước đã kiểm tra.

### 5.3.7. An toàn hệ thống thông tin

Biện pháp bảo vệ phải phù hợp với hồ sơ cấp độ và phương án bảo đảm an toàn hệ thống thông tin đã được cơ quan có thẩm quyền phê duyệt. Cán bộ vận hành tại xã/phường không tự xác định cấp độ, không tự hạ thấp yêu cầu bảo vệ và không thay đổi biện pháp an toàn vì lý do thuận tiện. Về bảo vệ vật lý, phòng hoặc tủ mạng phải được kiểm soát người tiếp cận, bảo vệ khỏi nước, bụi, nhiệt độ cao và tác động vật lý. Thiết bị cần được cấp nguồn ổn định, sử dụng UPS khi cần thiết và có nhãn nhận diện rõ ràng. Việc tháo, lắp hoặc di chuyển thiết bị phải được ghi nhận. Về bảo vệ mạng, hệ thống cần được phân vùng, kiểm soát lưu lượng giữa các vùng và hạn chế quyền truy cập vào mặt phẳng quản trị. Wi-Fi khách, camera và thiết bị IoT phải được tách khỏi mạng nghiệp vụ. Không được mở giao diện quản trị trực tiếp từ Internet hoặc công bố dịch vụ nội bộ khi chưa đánh giá rủi ro và được phê duyệt. Về bảo vệ máy trạm, đơn vị cần cập nhật hệ điều hành, phần mềm, công cụ phòng chống mã độc và hạn chế quyền quản trị cục bộ. Không cài đặt phần mềm không rõ nguồn gốc, không tự ý sử dụng công cụ điều khiển từ xa và phải kiểm soát thiết bị lưu trữ ngoài. Về bảo vệ dữ liệu, quyền truy cập phải được cấp theo nhiệm vụ. Dữ liệu quan trọng cần được sao lưu, bảo vệ trong quá trình lưu trữ và truyền nhận. Không gửi dữ liệu nhạy cảm qua nhóm chat cá nhân, không lưu mật khẩu trong tài liệu cấu hình phát rộng và không sao chép dữ liệu khi không có nhu cầu công việc.

### 5.3.8. Ứng cứu và phối hợp xử lý sự cố

Đơn vị cần có quy trình tiếp nhận, phân loại, xử lý và chuyển cấp sự cố. Khi phát hiện bất thường, cán bộ phụ trách phải ghi nhận thời điểm, xác định phạm vi ảnh hưởng và bảo toàn trạng thái ban đầu. Nếu sự cố có khả năng lan rộng, cần cô lập an toàn theo phương án đã được phê duyệt. Việc kiểm tra chỉ được thực hiện trong phạm vi quyền hạn. Cán bộ tại chỗ không tự ý factory reset CPE, modem, router hoặc firewall; không xóa log; không khởi động lại thiết bị trước khi thu thập bằng chứng; không thay đổi cấu hình của nhà cung cấp hoặc đơn vị cấp trên. Khi sự cố vượt phạm vi, đơn vị phải chuyển cấp cho đúng đầu mối kèm theo các bằng chứng đã thu thập. Sau khi khắc phục, cần kiểm tra lại toàn bộ dịch vụ, theo dõi trạng thái trong một khoảng thời gian phù hợp, cập nhật hồ sơ và lập biên bản rút kinh nghiệm.

## 5.4. Tổng quan 5 cấp độ an toàn hệ thống thông tin và nguyên tắc triển khai biện

**pháp bảo vệ phù hợp cấp độ đã được phê duyệt**

An toàn hệ thống thông tin theo cấp độ là phương thức xác định yêu cầu bảo vệ dựa trên mức độ ảnh hưởng có thể xảy ra khi hệ thống bị phá hoại, gián đoạn hoặc mất an toàn. Cấp độ càng cao thì hậu quả tiềm ẩn càng nghiêm trọng và yêu cầu về tổ chức quản lý, kỹ thuật bảo vệ, giám sát, ứng cứu và duy trì hoạt động càng chặt chẽ. Hệ thống thông tin được phân thành năm cấp độ, từ cấp độ 1 đến cấp độ 5. Việc xác định cấp độ phải được thực hiện thông qua hồ sơ đề xuất, thẩm định và phê duyệt theo thẩm quyền; không do cán bộ vận hành tại xã/phường tự xác định. Nội dung này được quy định tại Nghị định 85/2016/NĐ-CP và hướng dẫn tại Thông tư 12/2022/TT-BTTTT. Phân loại hệ thống thông tin theo cấp độ nhằm xác định đúng mức độ quan trọng của hệ thống và lựa chọn biện pháp bảo vệ tương xứng. Một hệ thống phục vụ công việc nội bộ có phạm vi ảnh hưởng nhỏ không thể áp dụng hoàn toàn giống hệ thống cung cấp dịch vụ cho toàn tỉnh hoặc hệ thống liên quan trực tiếp đến quốc phòng, an ninh. Việc xác định cấp độ giúp cơ quan chủ quản tránh hai tình trạng. Thứ nhất là triển khai biện pháp bảo vệ thấp hơn mức cần thiết, làm tăng nguy cơ xảy ra sự cố nghiêm trọng. Thứ hai là áp dụng quá nhiều biện pháp không phù hợp, gây lãng phí nguồn lực và làm hệ thống khó vận hành. Cấp độ là thuộc tính của một hệ thống thông tin được xác định rõ phạm vi, không phải thuộc tính riêng của một máy chủ, switch hoặc mạng LAN. Một thiết bị tại xã/phường có thể là thành phần của hệ thống tập trung đã được phê duyệt cấp độ. Vì vậy, cán bộ tại chỗ cần xác định thiết bị đang tham gia vào hệ thống nào và thực hiện đúng phần trách nhiệm được giao.

> *Hình 5.3. Tổng quan về 5 cấp độ an toàn Hệ thống thông tin*

### 5.4.1. Hệ thống thông tin cấp độ 1

Cấp độ 1 là mức thấp nhất trong hệ thống năm cấp độ. Khi hệ thống bị phá hoại hoặc mất an toàn, hậu quả chủ yếu ảnh hưởng đến quyền và lợi ích hợp pháp của tổ chức, cá nhân nhưng chưa gây ảnh hưởng đến lợi ích công cộng, trật tự, an toàn xã hội, quốc phòng hoặc an ninh quốc gia. Hệ thống cấp độ 1 vẫn phải được bảo vệ và quản lý đầy đủ. Đơn vị cần duy trì danh mục tài sản, quản lý tài khoản, kiểm soát truy cập, cập nhật phần mềm, sao lưu dữ liệu, ghi nhận sự cố và phân công trách nhiệm. Không nên hiểu cấp độ 1 là hệ thống “không quan trọng” hoặc không cần triển khai biện pháp an toàn. Biện pháp bảo vệ ở cấp độ này tập trung vào các yêu cầu nền tảng, bảo đảm hệ thống không bị truy cập, sử dụng, thay đổi hoặc phá hoại trái phép. Các biện pháp phải được duy trì thường xuyên trong toàn bộ quá trình vận hành.

### 5.4.2. Hệ thống thông tin cấp độ 2

Cấp độ 2 áp dụng khi sự cố có thể gây ảnh hưởng nghiêm trọng đến quyền và lợi ích hợp pháp của tổ chức, cá nhân hoặc gây ảnh hưởng đến lợi ích công cộng nhưng chưa đến mức nghiêm trọng đối với trật tự, an toàn xã hội. So với cấp độ 1, hệ thống cấp độ 2 cần tăng cường kiểm soát tài khoản, phân quyền, phân vùng mạng, quản lý cấu hình, sao lưu, giám sát và xử lý sự cố. Các hoạt động vận hành cần được chuẩn hóa thành quy trình và có bằng chứng chứng minh việc thực hiện. Đơn vị phải xác định rõ các kết nối bên ngoài, các vùng mạng và những dịch vụ được phép trao đổi. Nhật ký cần được lưu giữ phù hợp để phục vụ kiểm tra, truy vết và xử lý sự cố. Việc thay đổi cấu hình phải được phê duyệt, kiểm tra và có phương án khôi phục.

### 5.4.3. Hệ thống thông tin cấp độ 3

Cấp độ 3 áp dụng đối với hệ thống mà khi bị phá hoại có thể gây ảnh hưởng nghiêm trọng đến hoạt động cung cấp dịch vụ, lợi ích công cộng hoặc trật tự, an toàn xã hội; hoặc có thể gây ảnh hưởng đến quốc phòng, an ninh quốc gia. Hệ thống cấp độ 3 thường có phạm vi sử dụng rộng, phục vụ nhiều cơ quan, đơn vị hoặc cung cấp dịch vụ quan trọng. Sự cố tại hệ thống này có thể ảnh hưởng đến hoạt động quản lý, điều hành hoặc khả năng phục vụ người dân và doanh nghiệp. Biện pháp bảo vệ cần được tổ chức chặt chẽ hơn, bao gồm phân vùng mạng rõ ràng, kiểm soát truy cập theo vai trò, xác thực mạnh, giám sát tập trung, quản lý lỗ hổng, sao lưu và phục hồi, ứng cứu sự cố và kiểm tra an toàn định kỳ. Các kết nối giữa hệ thống với mạng bên ngoài phải được kiểm soát và ghi nhật ký. Đối với xã/phường kết nối đến một hệ thống tập trung cấp độ 3, cán bộ tại chỗ phải duy trì đúng cấu hình kết nối, VLAN, thiết bị đầu cuối và biện pháp bảo vệ đã được giao. Không được tự ý đơn giản hóa hoặc bỏ qua biện pháp bảo vệ vì lý do thuận tiện.

### 5.4.4. Hệ thống thông tin cấp độ 4

Cấp độ 4 áp dụng khi sự cố có thể gây ảnh hưởng đặc biệt nghiêm trọng đến lợi ích công cộng, trật tự, an toàn xã hội hoặc gây ảnh hưởng nghiêm trọng đến quốc phòng, an ninh quốc gia. Hệ thống cấp độ 4 đòi hỏi yêu cầu cao về khả năng dự phòng, giám sát liên tục, bảo vệ nhiều lớp, quản lý tài khoản đặc quyền, kiểm soát thay đổi, sao lưu, phục hồi và ứng cứu sự cố. Các thành phần quan trọng phải được theo dõi, đánh giá và kiểm tra thường xuyên. Mọi thay đổi trong hệ thống cần được đánh giá ảnh hưởng và phê duyệt chặt chẽ. Đơn vị vận hành phải có phương án duy trì hoạt động, khôi phục sau thảm họa và phối hợp với cơ quan chuyên trách khi xảy ra sự cố. Cán bộ tại đơn vị cơ sở chỉ được thực hiện những thao tác đã được phân quyền và hướng dẫn.

### 5.4.5. Hệ thống thông tin cấp độ 5

Cấp độ 5 là cấp độ cao nhất, áp dụng đối với hệ thống mà khi bị phá hoại có thể gây ảnh hưởng đặc biệt nghiêm trọng đến quốc phòng, an ninh quốc gia. Hệ thống cấp độ 5 phải áp dụng các biện pháp bảo vệ nghiêm ngặt nhất về tổ chức, nhân sự, vật lý, mạng, hệ thống, dữ liệu, giám sát và ứng cứu sự cố. Việc quản lý, vận hành, kiểm tra và thay đổi hệ thống phải được kiểm soát đặc biệt chặt chẽ theo quy định và phương án được phê duyệt. Đơn vị xã/phường không tự suy diễn rằng một hệ thống thuộc cấp độ 5 chỉ vì hệ thống chứa dữ liệu quan trọng. Việc xác định cấp độ phải dựa trên phạm vi hệ thống, mức độ ảnh hưởng và hồ sơ được cơ quan có thẩm quyền phê duyệt.

### 5.4.6. So sánh khái quát năm cấp độ

**Cấp**

**Mức độ ảnh hưởng khái quát Trọng tâm trong vận hành**

**độ**

Cấp Ảnh hưởng ở phạm vi thấp nhất, chủ yếu đối với tổ Duy trì các biện pháp bảo vệ độ 1 chức hoặc cá nhân nền tảng Cấp Ảnh hưởng tăng lên đối với tổ chức, cá nhân hoặc lợi Chuẩn hóa quản lý, phân độ 2 ích công cộng quyền, sao lưu và ghi nhật ký Có thể ảnh hưởng nghiêm trọng đến hoạt động, lợi ích Tăng cường phân vùng, giám Cấp sát, ứng cứu và kiểm tra định độ 3 công cộng hoặc trật tự xã hội kỳ Có thể gây ảnh hưởng đặc biệt nghiêm trọng đến lợi Bảo vệ nhiều lớp, dự phòng Cấp ích công cộng hoặc ảnh hưởng nghiêm trọng đến quốc và kiểm soát thay đổi chặt chẽ độ 4 phòng, an ninh Cấp Có thể gây ảnh hưởng đặc biệt nghiêm trọng đến quốc Áp dụng mức bảo vệ và kiểm độ 5 phòng, an ninh quốc gia soát nghiêm ngặt nhất

### 5.4.7. Quy trình xác định và phê duyệt cấp độ

Trước hết, cơ quan chủ quản phải xác định phạm vi của hệ thống thông tin. Phạm vi cần làm rõ các thành phần như máy chủ, phần mềm, cơ sở dữ liệu, thiết bị mạng, đường truyền, người dùng và những kết nối với hệ thống khác. Nếu phạm vi không rõ ràng, việc xác định cấp độ và triển khai biện pháp bảo vệ sẽ thiếu chính xác. Trên cơ sở phạm vi hệ thống, đơn vị lập hồ sơ đề xuất cấp độ. Hồ sơ phải mô tả hệ thống, phân tích mức độ ảnh hưởng, đề xuất cấp độ và xây dựng phương án bảo đảm an toàn thông tin tương ứng. Hồ sơ sau đó được thẩm định và phê duyệt theo đúng thẩm quyền. Sau khi cấp độ và phương án bảo vệ được phê duyệt, đơn vị có trách nhiệm triển khai các biện pháp quản lý và kỹ thuật. Việc phê duyệt hồ sơ không phải là điểm kết thúc mà là cơ sở để tổ chức thực hiện, kiểm tra và duy trì các biện pháp bảo vệ trong thực tế. Khi hệ thống thay đổi đáng kể về phạm vi, chức năng, kiến trúc, dữ liệu, đối tượng sử dụng hoặc mức độ ảnh hưởng, cơ quan chủ quản cần rà soát lại hồ sơ. Không nên tiếp tục sử dụng hồ sơ cũ nếu nội dung không còn phù hợp với trạng thái đang vận hành.

### 5.4.8. Quy trình xác định và phê duyệt cấp độ

Biện pháp bảo vệ phải phù hợp với cấp độ đã được phê duyệt. Đơn vị vận hành không được tự ý loại bỏ hoặc hạ thấp biện pháp bảo vệ vì thiếu nhân lực, thiết bị hoặc để thuận tiện trong quá trình sử dụng. Nếu chưa thể triển khai đầy đủ, đơn vị phải báo cáo cơ quan có thẩm quyền để có kế hoạch, biện pháp bổ sung hoặc phương án xử lý phù hợp. Các biện pháp phải được triển khai đồng bộ giữa quản lý và kỹ thuật. Biện pháp quản lý gồm tổ chức bộ phận phụ trách, phân công trách nhiệm, quản lý nhân sự, tài sản, tài khoản, thay đổi, sự cố, sao lưu và hồ sơ. Biện pháp kỹ thuật gồm bảo vệ mạng, máy chủ, ứng dụng, dữ liệu, thiết bị đầu cuối, giám sát và phòng chống mã độc. Biện pháp bảo vệ phải bao phủ toàn bộ phạm vi hệ thống. Không nên chỉ bảo vệ máy chủ tại Trung tâm dữ liệu mà bỏ qua máy trạm, mạng LAN, tài khoản hoặc kết nối tại xã/phường. Một điểm kết nối hoặc thiết bị đầu cuối không được quản lý có thể trở thành đường xâm nhập vào hệ thống tập trung. Việc bảo vệ cần được duy trì liên tục trong toàn bộ vòng đời hệ thống, từ thiết kế, xây dựng, vận hành, thay đổi đến ngừng sử dụng. Các biện pháp không chỉ được thiết lập một lần mà phải được theo dõi, cập nhật và kiểm tra định kỳ. Mọi hoạt động triển khai cần tạo được bằng chứng. Bằng chứng có thể gồm quyết định phân công, danh mục tài sản, sơ đồ mạng, cấu hình, nhật ký, báo cáo sao lưu, kết quả kiểm tra, biên bản xử lý sự cố và hồ sơ đào tạo. Không có bằng chứng thì khó chứng minh biện pháp đã được thực hiện đầy đủ.

### 5.4.9. Trách nhiệm của đơn vị xã/phường

Đơn vị xã/phường cần xác định các thiết bị, mạng LAN và kết nối tại chỗ đang thuộc phạm vi của hệ thống thông tin nào. Cán bộ phụ trách phải nắm được hệ thống đó đã được phê duyệt cấp độ hay chưa, phương án bảo vệ quy định những biện pháp nào và đơn vị được giao thực hiện phần việc gì. Trong phạm vi được giao, xã/phường cần duy trì đúng cấu hình mạng, phân vùng VLAN, tài khoản quản trị, thiết bị đầu cuối, nhật ký, sao lưu và quy trình xử lý sự cố. Các thay đổi phải được kiểm soát, có phê duyệt và cập nhật hồ sơ. Đối với thiết bị của đơn vị cấp trên hoặc nhà cung cấp, cán bộ tại chỗ chỉ kiểm tra trạng thái được phép, bảo vệ thiết bị về mặt vật lý, thu thập bằng chứng và chuyển cấp. Không tự ý factory reset, thay đổi địa chỉ, route, firewall rule hoặc cấu hình CPE. Khi xảy ra sự cố, đơn vị cần bảo toàn log, xác định phạm vi ảnh hưởng, thực hiện các phép kiểm tra không làm thay đổi hệ thống và báo cáo đúng đầu mối. Sau khi khắc phục, cần kiểm tra lại dịch vụ và cập nhật nhật ký sự cố.

## 5.5. Vai trò của phân vùng mạng, quản trị thiết bị, ghi nhật ký và phối hợp xử lý sự

cố. Phân vùng mạng, quản trị thiết bị, ghi nhật ký và phối hợp xử lý sự cố là bốn nội dung có quan hệ chặt chẽ trong công tác quản trị mạng. Phân vùng mạng giúp giới hạn phạm vi truy cập và ảnh hưởng của sự cố; quản trị thiết bị duy trì cấu hình và trạng thái vận hành; nhật ký cung cấp bằng chứng để truy vết; còn cơ chế phối hợp giúp sự cố được xử lý đúng phạm vi và đúng thẩm quyền.

### 5.5.1. Vai trò của phân vùng mạng

Phân vùng mạng là việc chia hệ thống mạng thành các vùng hoặc VLAN có chức năng và mức độ tin cậy khác nhau. Thay vì để toàn bộ máy tính, máy in, camera, thiết bị IoT và Wi-Fi khách hoạt động trong cùng một mạng, mỗi nhóm thiết bị được bố trí trong vùng phù hợp với nhu cầu sử dụng. Phân vùng giúp giảm phạm vi broadcast và hạn chế lưu lượng không cần thiết giữa các nhóm thiết bị. Khi số lượng thiết bị tăng, việc chia VLAN giúp mạng dễ quản lý hơn, giảm khả năng một sự cố tại một vùng ảnh hưởng đến toàn bộ đơn vị. Vai trò quan trọng hơn của phân vùng là tạo ra các điểm áp dụng chính sách truy cập. Lưu lượng giữa các VLAN phải đi qua router, switch lớp 3 hoặc firewall. Tại đây, người quản trị có thể xác định vùng nào được truy cập vùng nào, sử dụng dịch vụ gì và trong điều kiện nào. Tại xã/phường, mạng có thể được phân thành vùng Bộ phận Một cửa, vùng chuyên môn, vùng quản trị, vùng camera/IoT và vùng Wi-Fi khách. Việc phân chia cần dựa trên chức năng nghiệp vụ và mức độ tin cậy, không chỉ dựa vào tên phòng hoặc cơ cấu tổ chức. Vùng quản trị cần được tách khỏi mạng người dùng vì đây là nơi truy cập giao diện quản trị của switch, router, firewall và access point. Chỉ máy quản trị và người được phân quyền mới được phép truy cập vùng này. Camera và thiết bị IoT thường có khả năng bảo mật hạn chế, ít được cập nhật và có nguy cơ bị khai thác. Vì vậy, các thiết bị này cần được đặt trong vùng riêng, chỉ được giao tiếp với đầu ghi, máy chủ hoặc dịch vụ thực sự cần thiết. Wi-Fi khách phải được cô lập khỏi mạng nghiệp vụ, vùng quản trị và hệ thống camera. Thiết bị của khách chỉ nên được truy cập Internet và không được phép dò tìm hoặc kết nối đến tài nguyên nội bộ. Phân vùng còn giúp khoanh vùng sự cố. Khi chỉ người dùng trong một VLAN mất kết nối, cán bộ kỹ thuật có thể tập trung kiểm tra switch port, VLAN, gateway, DHCP và chính sách của vùng đó. Nếu mọi VLAN đều bị ảnh hưởng, cần kiểm tra thiết bị lõi, router/firewall hoặc đường truyền.

### 5.5.2. Quản trị thiết bị

Quản trị thiết bị bao gồm theo dõi trạng thái, quản lý tài khoản, duy trì cấu hình, cập nhật phần mềm, sao lưu và kiểm soát thay đổi đối với router, firewall, switch, access point, máy chủ và các thiết bị liên quan. Quản trị thiết bị tốt giúp hệ thống duy trì trạng thái ổn định và thống nhất với kiến trúc đã được phê duyệt. Nếu thiết bị được cấu hình tùy tiện, mạng có thể xuất hiện route sai, VLAN không nhất quán, trunk lỗi, rule quá rộng hoặc dịch vụ quản trị không an toàn. Mặt phẳng quản trị cần được tách khỏi lưu lượng người dùng. Giao diện quản trị chỉ nên được truy cập từ vùng quản trị hoặc các máy được chỉ định. Không nên mở giao diện quản trị trực tiếp từ Internet. Thiết bị cần sử dụng giao thức quản trị an toàn như SSH hoặc HTTPS. Những giao thức không mã hóa, tài khoản mặc định và dịch vụ không cần thiết phải được tắt. Khi có điều kiện, cần sử dụng hệ thống xác thực tập trung và xác thực nhiều yếu tố. Mỗi cán bộ quản trị nên sử dụng tài khoản cá nhân để thuận tiện truy vết. Việc dùng chung tài khoản quản trị làm giảm khả năng xác định ai đã thực hiện thay đổi. Quyền quản trị phải được cấp theo nhiệm vụ và thu hồi khi nhân sự thay đổi vị trí công tác. Cấu hình thiết bị phải được sao lưu định kỳ và trước mỗi lần thay đổi. Bản sao lưu cần ghi rõ tên thiết bị, thời điểm, phiên bản và người thực hiện. Thông tin nhạy cảm trong cấu hình phải được bảo vệ, không lưu trong thư mục hoặc tài liệu phát hành rộng. Thiết bị thuộc nhà cung cấp hoặc đơn vị cấp trên phải được quản lý theo đúng phân công. Cán bộ tại xã/phường có thể kiểm tra nguồn, đèn tín hiệu, trạng thái cổng và kết nối vật lý nhưng không tự ý reset hoặc thay đổi cấu hình khi chưa được phép.

### 5.5.3. Kiểm soát thay đổi cấu hình

Mọi thay đổi đối với IP, VLAN, trunk, route, NAT, firewall rule, tài khoản hoặc dịch vụ quản trị đều có thể ảnh hưởng đến hoạt động của hệ thống. Vì vậy, thay đổi phải được chuẩn bị và kiểm soát. Trước khi thực hiện, người quản trị cần mô tả mục đích, thành phần liên quan, phạm vi ảnh hưởng và kết quả mong đợi. Đồng thời, cần sao lưu cấu hình hiện tại, xác định điều kiện dừng và chuẩn bị phương án khôi phục. Sau khi thay đổi, phải kiểm tra lại dịch vụ bằng một ma trận kiểm thử đã xác định. Việc một phép thử đơn lẻ thành công chưa đủ để kết luận hệ thống hoạt động bình thường. Cần kiểm tra các dịch vụ liên quan, luồng được phép và luồng phải bị từ chối. Nếu kết quả không đạt hoặc ảnh hưởng vượt quá phạm vi dự kiến, người thực hiện phải dừng và khôi phục trạng thái ban đầu. Mọi thao tác, kết quả kiểm tra và cấu hình sau cùng cần được ghi vào nhật ký thay đổi.

### 5.5.4. Vai trò của ghi nhật ký

Nhật ký là nguồn bằng chứng quan trọng để theo dõi hoạt động, phát hiện bất thường và xác định nguyên nhân sự cố. Không có nhật ký, cán bộ kỹ thuật thường chỉ dựa vào mô tả của người dùng hoặc trạng thái hiện tại, dẫn đến khó xác định sự kiện đã xảy ra trước đó. Nhật ký thiết bị mạng có thể ghi nhận trạng thái interface, thay đổi cấu hình, đăng nhập quản trị, lỗi xác thực, thay đổi route, trạng thái VPN, cảnh báo firewall và các sự kiện hệ thống. Nhật ký máy chủ hoặc ứng dụng có thể ghi nhận truy cập, lỗi dịch vụ và hoạt động của người dùng. Nhật ký thay đổi cần trả lời được các câu hỏi: ai thực hiện, thực hiện việc gì, vào thời điểm nào, vì sao thực hiện, kết quả ra sao và đã khôi phục hay chưa. Đây là cơ sở để kiểm tra trách nhiệm và đối chiếu với sự cố phát sinh sau thay đổi. Nhật ký sự cố cần ghi nhận thời điểm tiếp nhận, triệu chứng, phạm vi ảnh hưởng, các giả thuyết, phép kiểm tra, kết quả, hành động xử lý và đầu mối chuyển cấp. Nội dung phải đủ rõ để một kỹ thuật viên khác có thể tiếp tục xử lý mà không phải thực hiện lại toàn bộ bước kiểm tra. Nhật ký chỉ có giá trị khi thời gian trên các thiết bị được đồng bộ. Router, firewall, switch, máy chủ và hệ thống giám sát cần sử dụng nguồn thời gian thống nhất thông qua NTP. Nếu thời gian sai lệch, việc đối chiếu sự kiện giữa các hệ thống sẽ không chính xác. Log cần được lưu giữ tại nơi phù hợp và bảo vệ khỏi việc sửa đổi hoặc xóa trái phép. Đối với các sự kiện quan trọng, nên chuyển log về hệ thống Syslog hoặc nền tảng giám sát tập trung thay vì chỉ lưu trên thiết bị. Ví dụ, switch có thể ghi nhận một cổng bị mất kết nối, firewall có thể ghi nhận lưu lượng bị từ chối và hệ thống ứng dụng có thể ghi nhận phiên đăng nhập không thành công. Khi các thông tin này có cùng mốc thời gian chính xác, người quản trị có thể xác định quan hệ giữa các sự kiện dễ dàng hơn. Do đó, log không nên chỉ được lưu trên từng thiết bị riêng lẻ nếu hạ tầng cho phép tập trung chúng về hệ thống Syslog hoặc hệ thống giám sát.

### 5.5.5. Sử dụng nhật ký để khoanh vùng sự cố

Khi một thiết bị đầu cuối không truy cập được hệ thống, cán bộ kỹ thuật cần đối chiếu thời điểm người dùng báo lỗi với log của switch, router/firewall, đường truyền và ứng dụng. Log switch có thể cho biết cổng bị mất liên kết hoặc thay đổi VLAN; log firewall có thể cho biết lưu lượng bị từ chối; log hệ thống tập trung có thể cho biết dịch vụ hoặc tài khoản gặp lỗi. Nếu Internet vẫn hoạt động nhưng hệ thống nghiệp vụ không truy cập được, nhật ký giúp xác định lỗi thuộc LAN, tuyến mạng chuyên dùng, chính sách firewall hay hệ thống tập trung. Việc so sánh nhiều nguồn log giúp giảm khả năng kết luận sai nguyên nhân. Khi thu thập log, cần ghi rõ tên thiết bị, thời gian, múi giờ, loại sự kiện và phạm vi dữ liệu. Không nên gửi toàn bộ log chứa thông tin nhạy cảm qua kênh không an toàn. Chỉ cung cấp phần cần thiết cho đơn vị hỗ trợ và phải bảo vệ tài khoản, mật khẩu hoặc khóa bí mật.

### 5.5.6. Vai trò của phối hợp xử lý sự cố

Hệ thống thông tin trong cơ quan nhà nước gồm nhiều thành phần do các đơn vị khác nhau quản lý. Xã/phường thường quản lý mạng LAN và thiết bị đầu cuối, trong khi CPE, đường truyền, hệ thống dùng chung hoặc Trung tâm dữ liệu có thể thuộc đơn vị cấp trên hoặc nhà cung cấp. Do đó, một đơn vị thường không thể tự xử lý toàn bộ sự cố. Cơ chế phối hợp giúp chuyển thông tin đến đúng đầu mối, tránh can thiệp vượt quyền và rút ngắn thời gian khắc phục. Trước khi chuyển cấp, cán bộ tại chỗ cần xác định phạm vi ảnh hưởng và hoàn thành các kiểm tra cơ bản. Báo cáo cần nêu rõ thời điểm, thiết bị hoặc người dùng bị ảnh hưởng, dịch vụ không hoạt động, kết quả kiểm tra và những hành động đã thực hiện. Không nên chuyển cấp chỉ với nội dung “mạng lỗi” hoặc “không vào được phần mềm”. Đơn vị hỗ trợ cần biết nguồn, đích, địa chỉ IP, VLAN, gateway, kết quả ping, trạng thái interface, log và ảnh chụp màn hình để tiếp tục khoanh vùng. Việc phối hợp phải dựa trên danh bạ đầu mối được cập nhật. Danh bạ cần ghi tên đơn vị, phạm vi hỗ trợ, kênh liên hệ, thời gian hỗ trợ, mã hợp đồng hoặc mã đường truyền và bộ bằng chứng phải cung cấp khi báo lỗi.

### 5.5.7. Quy trình phối hợp xử lý sự cố

Khi tiếp nhận sự cố, cán bộ phụ trách cần ghi nhận thời gian, người báo và triệu chứng ban đầu. Tiếp theo, xác định sự cố ảnh hưởng đến một thiết bị, một VLAN, toàn bộ mạng LAN, đường truyền chuyên dùng, Internet hay hệ thống tập trung. Đơn vị cần kiểm tra từ gần đến xa, bắt đầu từ thiết bị đầu cuối, cáp, switch port, VLAN, địa chỉ IP, gateway, router/firewall và đường truyền. Các phép kiểm tra phải ưu tiên thao tác không làm thay đổi hệ thống. Nếu nguyên nhân thuộc phạm vi trực tiếp quản lý, đơn vị thực hiện khắc phục theo quy trình thay đổi. Nếu nguyên nhân thuộc CPE, đường truyền hoặc hệ thống tập trung, đơn vị phải bảo toàn log và chuyển cấp cho đầu mối phù hợp. Trong quá trình xử lý, các bên cần thống nhất người chủ trì, kênh trao đổi, mốc thời gian cập nhật và trách nhiệm của từng bên. Mọi hành động thay đổi cấu hình phải được ghi nhận để tránh nhiều đơn vị cùng thao tác trên hệ thống. Sau khi khắc phục, đơn vị cần thực hiện lại toàn bộ phép kiểm tra, xác nhận với người dùng và theo dõi hệ thống trong một khoảng thời gian phù hợp. Biên bản sự cố phải ghi nguyên nhân, biện pháp xử lý, thời gian gián đoạn và đề xuất phòng ngừa tái diễn.

---

[← Chương 04](Chuong-04.md) | [← Mục lục Giáo trình](README.md) | [← Trang chủ Repo](../README.md) | [Chương 06 →](Chuong-06.md)
