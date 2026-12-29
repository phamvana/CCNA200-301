# Chương 09: Giám sát, vận hành và xử lý sự cố mạng

> *Nguồn: Giáo trình **Quản trị mạng nâng cao – DTTYC** (Trang sách 211–233).*

---

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

1. Xác định và phân tích các chỉ số giám sát gồm trạng thái thiết bị/cổng, CPU/RAM, băng thông, tỷ lệ mất gói, độ trễ và trạng thái đường truyền.

2. Giải thích nguyên lý hoạt động của SNMP, Logs/Syslog và vai trò của nhật ký trong giám sát, phân tích và xử lý sự cố.

3. Thực hiện sao lưu cấu hình, ghi nhật ký thay đổi, quản lý phiên bản và khôi phục cấu hình khi cần thiết.

4. Phân biệt sự cố máy trạm, mạng LAN, Wi-Fi, Internet, đường truyền chuyên dùng và hệ thống ứng dụng tập trung.

5. Kiểm tra và xử lý các lỗi thường gặp như sai IP/subnet/gateway, DHCP không cấp IP, sai VLAN, lỗi trunk, lỗi DNS và kết nối liên VLAN.

6. Khoanh vùng sự cố, xác định đúng phạm vi, nguyên nhân có thể và đầu mối phối hợp hoặc chuyển cấp khi sự cố vượt khả năng xử lý.

7. Lập biên bản xử lý sự cố, nhật ký diễn biến và nhật ký thay đổi có đầy đủ mốc thời gian, bằng chứng, biện pháp xử lý, phương án hoàn nguyên và kết quả xác minh.

## 9.1. Các chỉ số cần theo dõi

Giám sát mạng giúp người quản trị phát hiện sớm tình trạng mất kết nối, suy giảm hiệu năng, quá tải tài nguyên và bất thường trên đường truyền. Các chỉ số cần được thu thập định kỳ, so sánh với trạng thái hoạt động bình thường và phân tích kết hợp trước khi đưa ra kết luận.

### 9.1.1. Trạng thái thiết bị và cổng mạng

Trạng thái thiết bị cho biết router, switch, firewall, điểm truy cập không dây và máy chủ có đang hoạt động bình thường hay không. Việc giám sát thường được thực hiện thông qua ICMP, SNMP hoặc kiểm tra dịch vụ. Các thông tin cần theo dõi gồm:

- Trạng thái hoạt động hoặc mất kết nối;

- Thời gian hoạt động liên tục (uptime);

- Thời điểm khởi động lại gần nhất;

- Trạng thái nguồn, quạt và nhiệt độ nếu có;

- Trạng thái up/down của các cổng mạng;

- Tốc độ, chế độ song công, lỗi CRC và số gói bị loại bỏ;

- Số lần cổng thay đổi trạng thái.

Một cổng bị down chưa chắc là sự cố nếu không được sử dụng hoặc đã tắt theo kế hoạch. Ngược lại, cổng uplink thường xuyên chuyển đổi giữa up và down có thể là dấu hiệu của lỗi cáp, module quang, nguồn điện hoặc cấu hình.

### 9.1.2. Mức sử dụng CPU và RAM

CPU và RAM phản ánh tình trạng sử dụng tài nguyên của thiết bị. CPU tăng cao có thể liên quan đến lưu lượng lớn, số lượng phiên kết nối nhiều, vòng lặp mạng, tiến trình lỗi hoặc hoạt động tấn công. Khi giám sát CPU, cần theo dõi:

- Mức sử dụng hiện tại, trung bình và cực đại;

- Khoảng thời gian CPU duy trì ở mức cao;

- Mối liên hệ với băng thông, packet loss và độ trễ.

Đối với RAM, cần theo dõi tổng dung lượng, dung lượng khả dụng, tỷ lệ sử dụng và xu hướng thay đổi theo thời gian. RAM tăng liên tục và không giảm sau khi tải kết thúc có thể là dấu hiệu rò rỉ bộ nhớ. Tuy nhiên, không nên kết luận chỉ dựa trên một giá trị tức thời vì một số hệ thống sử dụng RAM trống làm bộ nhớ đệm.

### 9.1.3. Mức sử dụng băng thông

Băng thông phản ánh lượng dữ liệu đi qua một cổng hoặc đường truyền. Theo dõi băng thông giúp phát hiện nghẽn mạng, lưu lượng bất thường và nhu cầu nâng cấp dung lượng. Tỷ lệ sử dụng băng thông được xác định theo công thức:

𝐵 𝑈 = 𝑡ℎự𝑐 𝑡ế * 100% 𝐵 𝑑𝑎𝑛ℎ đị𝑛ℎ Trong đó:

- U: tỷ lệ sử dụng băng thông (%);

- Bthực tế: lưu lượng thực tế đo được;

- Bdanh định: tốc độ tối đa được cấu hình, cam kết hoặc công bố cho cổng hay đường truyền.

Ví dụ: Một đường truyền Internet có băng thông danh định 100 Mbps. Tại thời điểm giám sát, lưu lượng thực tế đo được là 80 Mbps:

U=80/100×100%=80% Kết quả cho biết đường truyền đang sử dụng 80% dung lượng. Nếu mức sử dụng này chỉ xuất hiện trong thời gian ngắn thì có thể là hoạt động bình thường. Nếu duy trì trong thời gian dài và đồng thời xuất hiện packet loss, độ trễ hoặc số gói bị loại bỏ tăng thì đường truyền có thể đang bị nghẽn. Khi xác định băng thông danh định, cần căn cứ vào đối tượng được giám sát. Nếu cổng kết nối có tốc độ 1 Gbps nhưng gói Internet chỉ có băng thông 100 Mbps thì khi đánh giá đường Internet phải dùng 100 Mbps làm băng thông danh định.

### 9.1.4. Tỷ lệ mất gói tin

Packet loss là tỷ lệ gói tin được gửi nhưng không đến được đích hoặc không nhận được phản hồi:

𝑁 𝑃 = 𝑚ấ𝑡 * 100% 𝑙𝑜𝑠𝑠 𝑁 𝑔ử𝑖 Trong đó:

- Ploss: tỷ lệ mất gói tin (%);

- Nmất: số gói tin bị mất;

- Ngửi: tổng số gói tin đã gửi.

Ví dụ: Hệ thống giám sát gửi 100 gói ICMP đến một thiết bị nhưng chỉ nhận được 95 phản hồi. Như vậy có 5 gói bị mất:

Ploss=5/100×100%=5% Kết quả cho biết tỷ lệ mất gói là 5%. Nếu hiện tượng chỉ xuất hiện trong một lần đo thì chưa đủ để kết luận đường truyền gặp sự cố. Nếu tỷ lệ mất gói tiếp tục duy trì trong nhiều lần đo liên tiếp, chất lượng đường truyền có thể đang suy giảm. Packet loss có thể xuất phát từ lỗi cáp, module quang, nghẽn mạng, thiết bị quá tải, nhiễu Wi-Fi, sai tốc độ hoặc chế độ song công và sự cố của nhà cung cấp dịch vụ. Chỉ số này ảnh hưởng đặc biệt rõ đến thoại qua IP, hội nghị trực tuyến và các ứng dụng thời gian thực.

### 9.1.5. Độ trễ

Độ trễ là thời gian dữ liệu truyền từ nguồn đến đích. Trong giám sát mạng, người quản trị thường sử dụng thời gian khứ hồi (Round-Trip Time – RTT). Độ trễ có thể tăng do nghẽn mạng, thiết bị trung gian quá tải, tuyến truyền dài, tín hiệu Wi-Fi yếu hoặc nhà cung cấp thay đổi tuyến. Cần theo dõi độ trễ hiện tại, trung bình, lớn nhất và xu hướng theo thời gian. Đối với thoại và video, cần theo dõi thêm độ biến thiên trễ (jitter). Khi độ trễ tăng, cần đối chiếu với băng thông, CPU và packet loss để xác định nguyên nhân.

### 9.1.6. Trạng thái đường truyền

Trạng thái đường truyền cho biết kết nối Internet, mạng chuyên dùng, VPN hoặc kết nối giữa các khu vực có đang hoạt động ổn định hay không. Các thông tin cần theo dõi gồm:

- Trạng thái up/down của cổng WAN;

- Khả năng tiếp cận gateway và các đích bên ngoài;

- Trạng thái tuyến mặc định, VPN và mạng chuyên dùng;

- Tình trạng đường truyền chính và dự phòng;

- Packet loss, độ trễ và băng thông;

- Thời điểm mất kết nối và thời gian phục hồi.

Một cổng WAN ở trạng thái up không đồng nghĩa đường truyền sử dụng được. Việc kiểm tra nên thực hiện theo nhiều lớp: trạng thái vật lý, gateway, địa chỉ bên ngoài, DNS và dịch vụ quan trọng. Cách tiếp cận này giúp phân biệt lỗi thiết bị, định tuyến, nhà cung cấp, DNS và ứng dụng.

### 9.1.7. Phân tích kết hợp các chỉ số

Không nên kết luận tình trạng mạng chỉ dựa trên một chỉ số riêng lẻ.

**Hiện tượng Chỉ số cần kiểm tra thêm Nguyên nhân có thể**

Mất nguồn, lỗi đường truyền hoặc Thiết bị mất phản hồi Uplink, nguồn, uptime ICMP bị chặn Packet loss, discards, độ Nghẽn mạng hoặc lưu lượng bất Băng thông tăng cao trễ thường CPU, băng thông, packet Độ trễ tăng Quá tải, nghẽn hoặc thay đổi tuyến loss Cổng liên tục up/down CRC, tốc độ, Syslog Lỗi cáp, module quang hoặc nguồn Internet được nhưngDNS, VPN, tuyến riêng, Lỗi mạng chuyên dùng hoặc ứng nghiệp vụ lỗi TCP port dụng

### 9.1.8. Thiết lập đường cơ sở và ngưỡng cảnh báo

Đường cơ sở (baseline) mô tả trạng thái hoạt động bình thường của thiết bị và đường truyền. Baseline nên được xây dựng từ dữ liệu thu thập trong nhiều khung thời gian, bao gồm giờ cao điểm và thấp điểm. Ngưỡng cảnh báo cần xác định:

- Giá trị kích hoạt;

- Khoảng thời gian duy trì;

- Số lần vi phạm liên tiếp;

- Mức độ nghiêm trọng;

- Người tiếp nhận và điều kiện chuyển cấp.

Ví dụ, thay vì cảnh báo ngay khi packet loss vượt 5%, có thể yêu cầu chỉ số này vượt 5% trong ba lần đo liên tiếp trong vòng năm phút. Cách thiết lập này giúp giảm cảnh báo nhiễu và hỗ trợ người quản trị xử lý sự cố dựa trên bằng chứng.

## 9.2. Khái quát SNMP, Logs/Syslog và vai trò của nhật ký trong giám sát và xử lý sự cố.

SNMP và Syslog là hai cơ chế quan trọng trong hệ thống giám sát mạng. SNMP chủ yếu cung cấp dữ liệu về trạng thái, hiệu năng và các bộ đếm của thiết bị; Syslog ghi lại các sự kiện phát sinh trong quá trình thiết bị hoạt động. Khi được sử dụng kết hợp, hai cơ chế giúp người quản trị phát hiện bất thường, xác định nguyên nhân và xây dựng dòng thời gian xử lý sự cố.

### 9.2.1. Khái quát về SNMP

SNMP (Simple Network Management Protocol) là giao thức dùng để giám sát và quản lý các thiết bị mạng như router, switch, firewall, điểm truy cập không dây, máy chủ, máy in và bộ lưu điện. Một hệ thống SNMP thường gồm:

- SNMP Manager: Hệ thống giám sát tập trung, chẳng hạn Zabbix hoặc một nền tảng quản trị mạng tương đương.

- SNMP Agent: Thành phần chạy trên thiết bị, chịu trách nhiệm cung cấp thông tin cho hệ thống giám sát.

- MIB: Cấu trúc mô tả các đối tượng mà thiết bị có thể cung cấp.

- OID: Định danh của từng đối tượng trong MIB, chẳng hạn trạng thái cổng, lưu lượng, CPU hoặc thời gian hoạt động.

SNMP thu thập dữ liệu theo hai hình thức chính:

- Polling: Hệ thống giám sát định kỳ gửi yêu cầu đến thiết bị để đọc dữ liệu.

- Trap/Inform: Thiết bị chủ động gửi thông báo khi phát sinh sự kiện. Inform có cơ chế xác nhận, trong khi trap thường không yêu cầu phản hồi.

- Thông qua SNMP, người quản trị có thể theo dõi:

- Trạng thái và thời gian hoạt động của thiết bị;

- Trạng thái up/down của cổng mạng;

- Lưu lượng đầu vào và đầu ra;

- Lỗi cổng và số gói bị loại bỏ;

- Mức sử dụng CPU và RAM nếu thiết bị hỗ trợ;

- Nhiệt độ, nguồn điện, quạt và trạng thái UPS;

- Một số trạng thái phần cứng hoặc dịch vụ khác.

SNMP có nhiều phiên bản. SNMPv1 và SNMPv2c sử dụng community string để kiểm soát truy cập nhưng không cung cấp cơ chế bảo vệ mạnh. SNMPv3 hỗ trợ xác thực và mã hóa, vì vậy nên được ưu tiên khi thiết bị và hệ thống giám sát hỗ trợ. Tài khoản SNMP chỉ nên được cấp quyền đọc, giới hạn địa chỉ nguồn được phép truy vấn và không được đưa thông tin xác thực vào tài liệu công khai. SNMP giúp trả lời các câu hỏi như: thiết bị có hoạt động không, cổng nào đang down, lưu lượng hiện tại bao nhiêu, CPU có quá tải không hoặc số lỗi trên cổng có tăng hay không. Tuy nhiên, SNMP không thể thay thế hoàn toàn nhật ký vì các bộ đếm thường chỉ cho biết “điều gì đang xảy ra”, nhưng không phải lúc nào cũng giải thích được “vì sao xảy ra”.

### 9.2.2. Khái quát về Logs và Syslog

Log, hay nhật ký, là bản ghi về các sự kiện phát sinh trong quá trình thiết bị, hệ điều hành hoặc ứng dụng hoạt động. Nội dung nhật ký thường bao gồm:

- Thời gian xảy ra sự kiện;

- Tên hoặc địa chỉ của thiết bị;

- Thành phần hoặc tiến trình phát sinh sự kiện;

- Mức độ nghiêm trọng;

- Nội dung mô tả;

- Một số thông tin hỗ trợ như cổng mạng, tài khoản hoặc địa chỉ nguồn.

Syslog là cơ chế chuẩn thường được sử dụng để tạo, phân loại và chuyển nhật ký từ thiết bị về máy chủ tập trung. Router, switch, firewall, máy chủ và nhiều thiết bị mạng có thể gửi Syslog đến một hệ thống lưu trữ hoặc phân tích nhật ký. Các mức độ nghiêm trọng thường dùng của Syslog gồm:

**Mức Tên Ý nghĩa**

0 Emergency Hệ thống không thể tiếp tục hoạt động 1 Alert Cần xử lý ngay 2 Critical Lỗi nghiêm trọng 3 Error Có lỗi xảy ra Cảnh báo có khả năng ảnh hưởng hệ 4 Warning thống 5 Notice Sự kiện đáng chú ý nhưng chưa phải lỗi Information 6 Thông tin hoạt động thông thường al 7 Debug Thông tin chi tiết phục vụ chẩn đoán Mức số càng nhỏ thì mức độ nghiêm trọng càng cao. Không nên bật mức Debug liên tục trên hệ thống đang vận hành vì có thể tạo ra lượng nhật ký rất lớn, làm đầy bộ nhớ và che khuất các sự kiện quan trọng. So với việc chỉ lưu nhật ký cục bộ, gửi Syslog về máy chủ tập trung mang lại một số lợi ích:

- Bảo toàn nhật ký khi thiết bị khởi động lại hoặc hư hỏng;

- Tìm kiếm và phân tích nhật ký của nhiều thiết bị tại một nơi;

- Đối chiếu sự kiện giữa router, switch, firewall, máy chủ và ứng dụng;

- Thiết lập cảnh báo dựa trên nội dung nhật ký;

- Hỗ trợ điều tra sự cố và kiểm tra thay đổi cấu hình;

- Áp dụng chính sách lưu trữ, sao lưu và phân quyền thống nhất.

### 9.2.3. Vai trò của nhật ký trong giám sát mạng

Các chỉ số giám sát thường giúp phát hiện biểu hiện bất thường, còn nhật ký giúp cung cấp bối cảnh và nguyên nhân gần với sự kiện. Ví dụ, hệ thống giám sát phát hiện một cổng mạng bị down. Dữ liệu SNMP cho biết thời điểm cổng thay đổi trạng thái và số lượng thiết bị phía sau mất kết nối. Syslog có thể cho biết cổng bị tắt bởi người quản trị, đường truyền vật lý bị mất, giao thức bảo vệ vô hiệu hóa cổng hoặc thiết bị vừa khởi động lại. Nhật ký có các vai trò chính:

- Ghi nhận sự kiện và thay đổi trạng thái của thiết bị;

- Phát hiện hành vi bất thường hoặc vi phạm chính sách;

- Xác định thời điểm bắt đầu và kết thúc sự cố;

- Đối chiếu cảnh báo với thay đổi cấu hình;

- Phân biệt sự cố tự phát với hoạt động bảo trì có kế hoạch;

- Cung cấp bằng chứng phục vụ báo cáo và chuyển cấp.

Hệ thống giám sát nên kết hợp dữ liệu SNMP với Syslog. SNMP thể hiện giá trị và xu hướng, trong khi Syslog cung cấp nội dung sự kiện. Chẳng hạn, SNMP cho thấy CPU tăng từ 30% lên 95%, còn Syslog có thể ghi nhận việc kích hoạt một tiến trình, thay đổi cấu hình hoặc lỗi giao thức xảy ra cùng thời điểm.

### 9.2.4. Vai trò của nhật ký trong xử lý sự cố

Trong xử lý sự cố, nhật ký giúp người quản trị xây dựng dòng thời gian và kiểm chứng các giả thuyết. Một quy trình khai thác nhật ký có thể thực hiện như sau:

- Xác định thời điểm người dùng hoặc hệ thống phát hiện sự cố;

- Thu thập cảnh báo, chỉ số giám sát và nhật ký trong khoảng thời gian liên quan;

- Lọc nhật ký theo thiết bị, giao diện, dịch vụ và mức độ nghiêm trọng;

- Sắp xếp các sự kiện theo thời gian;

- Đối chiếu với lịch sử thay đổi cấu hình hoặc bảo trì;

- Xác định sự kiện xảy ra trước, trong và sau sự cố;

- Thực hiện biện pháp khắc phục và theo dõi nhật ký phục hồi;

- Lưu bằng chứng vào biên bản xử lý sự cố.

Ví dụ, người dùng phản ánh mất kết nối lúc 09 giờ 15 phút. Hệ thống giám sát ghi nhận uplink của switch access bị down lúc 09 giờ 14 phút 52 giây và các thiết bị phía sau mất phản hồi sau đó. Syslog ghi nhận lỗi vật lý trên uplink tại cùng thời điểm. Chuỗi thông tin này giúp xác định lỗi ở đường uplink thay vì tạo nhiều sự cố riêng cho từng máy trạm.

### 9.2.5. Đồng bộ thời gian và quản lý nhật ký

Nhật ký chỉ có giá trị đối chiếu khi thời gian trên các thiết bị thống nhất. Nếu firewall sử dụng UTC, switch sai vài phút và máy chủ giám sát sử dụng giờ địa phương, người quản trị có thể sắp xếp sai thứ tự sự kiện và đưa ra kết luận không chính xác. Do đó, cần:

- Đồng bộ thời gian bằng NTP;

- Cấu hình đúng múi giờ;

- Ghi rõ múi giờ trong nhật ký;

- Theo dõi và cảnh báo khi đồng hồ thiết bị bị lệch;

- Sử dụng nguồn thời gian tin cậy;

- Kiểm tra timestamp trước khi kết luận quan hệ nguyên nhân – kết quả.

Ngoài ra, đơn vị cần quy định thời gian lưu giữ nhật ký, dung lượng lưu trữ, quyền truy cập, cơ chế sao lưu và biện pháp bảo vệ dữ liệu. Nhật ký có thể chứa địa chỉ IP, tên tài khoản, cấu trúc hệ thống và thông tin nhạy cảm nên không được công khai hoặc chuyển qua kênh không được phép.

### 9.2.6. Kết hợp SNMP và Syslog

SNMP và Syslog có vai trò bổ sung cho nhau:

**Nội dung SNMP Syslog**

Thu thập trạng thái, chỉ số và bộ Mục đích chính Ghi nhận sự kiện và thông báo đếm Cách thu thập Polling hoặc trap/inform Thiết bị gửi nhật ký Giá trị, trạng thái, lưu lượng, lỗi Nội dung sự kiện và nguyên nhân Loại dữ liệu gần Phân tích xu hướng Phù hợp Hạn chế Xây dựng dòng thời Có thể hỗ trợ Rất quan trọng gian Điều tra nguyên nhân Cung cấp dấu hiệu Cung cấp bối cảnh và bằng chứng Ví dụ, khi một cổng mạng xảy ra sự cố:

- SNMP cho biết cổng chuyển sang trạng thái down, lưu lượng về 0 và số lỗi tăng;

- Syslog cho biết thời điểm mất tín hiệu hoặc nguyên nhân cổng bị vô hiệu hóa;

- Hệ thống giám sát tạo cảnh báo;

- Người quản trị đối chiếu hai nguồn dữ liệu để xác định phạm vi, nguyên nhân và biện pháp xử lý.

Như vậy, SNMP giúp quan sát trạng thái và xu hướng của hệ thống, còn Syslog cung cấp nhật ký sự kiện để giải thích, đối chiếu và điều tra. Việc kết hợp hai cơ chế cùng với đồng bộ thời gian giúp nâng cao khả năng phát hiện, xử lý và báo cáo sự cố mạng.

## 9.3. Sao lưu cấu hình, nhật ký thay đổi và quản lý phiên bản cấu hình

Cấu hình của router, switch, firewall, điểm truy cập không dây và các thiết bị mạng quyết định cách hệ thống vận hành. Khi thiết bị hư hỏng, cấu hình sai hoặc thay đổi ngoài dự kiến, bản sao lưu và lịch sử phiên bản giúp người quản trị khôi phục hệ thống, xác định nội dung đã thay đổi và truy vết người thực hiện. Ba hoạt động này có quan hệ chặt chẽ:

- Sao lưu cấu hình: Lưu bản sao cấu hình để phục vụ khôi phục.

- Nhật ký thay đổi: Ghi nhận ai thay đổi, thay đổi nội dung gì, khi nào và vì sao.

- Quản lý phiên bản: Lưu nhiều phiên bản cấu hình và so sánh sự khác biệt giữa các phiên bản.

### 9.3.1. Sao lưu cấu hình

Sao lưu cấu hình là quá trình tạo và lưu giữ bản sao cấu hình thiết bị tại một vị trí an toàn. Khi xảy ra lỗi, người quản trị có thể sử dụng bản sao này để khôi phục thiết bị về trạng thái đã được kiểm chứng. Cần phân biệt:

- Cấu hình đang chạy (running configuration): Cấu hình thiết bị đang sử dụng trong bộ nhớ.

- Cấu hình khởi động (startup configuration): Cấu hình được thiết bị nạp khi khởi động.

Nếu người quản trị chỉ thay đổi cấu hình đang chạy nhưng chưa lưu vào cấu hình khởi động, các thay đổi có thể bị mất khi thiết bị khởi động lại. Ngược lại, nếu một cấu hình sai đã được lưu, thiết bị có thể tiếp tục sử dụng cấu hình đó sau khi khởi động. Cấu hình nên được sao lưu:

- Theo lịch hằng ngày, hằng tuần hoặc theo mức độ quan trọng của thiết bị;

- Trước khi nâng cấp phần mềm hoặc firmware;

- Trước khi thay đổi địa chỉ, VLAN, routing, firewall, NAT hoặc VPN;

- Sau khi một thay đổi đã được kiểm tra và xác nhận hoạt động đúng;

- Trước và sau khi thay thế thiết bị;

- Sau khi xử lý một sự cố làm thay đổi cấu hình.

Mỗi bản sao lưu nên có các thông tin:

- Tên hoặc mã thiết bị;

- Địa chỉ quản trị;

- Loại thiết bị và phiên bản phần mềm;

- Thời gian sao lưu;

- Người hoặc hệ thống thực hiện;

- Lý do sao lưu;

- Phiên bản cấu hình;

- Giá trị kiểm tra tính toàn vẹn (checksum) nếu cần.

Tên tệp nên được đặt theo quy tắc thống nhất. Ví dụ:

SW-ACCESS-01_20260807-1430_after-VLAN-update.cfg Tên trên cho biết cấu hình thuộc switch SW-ACCESS-01, được sao lưu lúc 14 giờ 30 phút ngày 07/08/2026 và được tạo sau khi cập nhật VLAN. Không nên chỉ lưu cấu hình trên chính thiết bị vì khi thiết bị hư hỏng, mất điện hoặc bị xâm nhập, bản sao có thể không còn sử dụng được. Bản sao nên được chuyển về máy chủ quản lý tập trung và có thêm bản sao tại vị trí độc lập phù hợp với chính sách của đơn vị.

### 9.3.2. Yêu cầu đối với bản sao lưu

Một bản sao lưu có giá trị không chỉ cần tồn tại mà còn phải có khả năng sử dụng để khôi phục. Hệ thống sao lưu cần đáp ứng các yêu cầu:

- Sao lưu đúng thiết bị và đúng cấu hình cần thiết;

- Lưu nhiều phiên bản thay vì ghi đè lên một tệp duy nhất;

- Kiểm soát quyền đọc, sửa và xóa;

- Mã hóa khi lưu trữ hoặc truyền qua mạng nếu có thông tin nhạy cảm;

- Theo dõi và cảnh báo khi tác vụ sao lưu thất bại;

- Kiểm tra tính toàn vẹn của tệp;

- Định kỳ thử khôi phục cấu hình;

- Có chính sách lưu giữ và loại bỏ phiên bản cũ.

Cấu hình thiết bị có thể chứa địa chỉ IP, tên tài khoản, community string, khóa, chứng thư hoặc thông tin về kiến trúc hệ thống. Do đó, không được gửi tệp cấu hình qua kênh không được phép hoặc đưa nguyên trạng vào báo cáo, bài thực hành và hệ thống lưu trữ công khai. Khi cần sử dụng cấu hình làm bằng chứng, phải loại bỏ hoặc che các thông tin nhạy cảm nhưng vẫn giữ lại phần cần thiết để giải thích vấn đề.

### 9.3.3. Nhật ký thay đổi cấu hình

Nhật ký thay đổi, hay change log, ghi lại toàn bộ thông tin liên quan đến một lần thay đổi cấu hình. Mục đích của nhật ký là giúp người quản trị biết thay đổi nào đã diễn ra, người thực hiện, lý do và kết quả sau thay đổi. Một bản ghi thay đổi nên gồm:

**Trường thông**

**Nội dung**

**tin**

Mã thay đổi Mã duy nhất để truy vết Thời gian Thời điểm bắt đầu và kết thúc Thiết bị/phạm vi Thiết bị, cổng, VLAN hoặc dịch vụ bị tác động Người yêu cầu Cá nhân hoặc đơn vị đề nghị thay đổi Người phê duyệt Người có thẩm quyền cho phép Người thực hiện Người trực tiếp thay đổi cấu hình Lý do Nhu cầu nghiệp vụ hoặc sự cố cần xử lý Nội dung thay Các thành phần được thêm, sửa hoặc xóa đổi Mức độ ảnh Dịch vụ và người dùng có thể bị tác động hưởng Kiểm traTrạng thái trước và kết quả xác minh sau thay trước/sau đổi Kế hoạch Cách khôi phục nếu thay đổi không đạt rollback Kết quả Thành công, thất bại hoặc đã hoàn nguyên Bằng chứng Cấu hình, output, ảnh hoặc nhật ký liên quan Nhật ký thay đổi không nên chỉ ghi “đã cập nhật cấu hình”. Nội dung phải đủ rõ để một người khác có thể hiểu mục đích, phạm vi và kiểm tra lại kết quả. Ví dụ:

Thay đổi CHG-2026-017 được thực hiện trên SW-ACCESS-01 lúc 14 giờ ngày 07/08/2026. Cổng Gi0/12 được chuyển từ VLAN 10 sang VLAN 20 để phục vụ Phòng Một cửa. Sau thay đổi, máy trạm nhận đúng địa chỉ từ DHCP của VLAN 20, truy cập được gateway và hệ thống nghiệp vụ. Không phát hiện ảnh hưởng đến các cổng khác.

### 9.3.4. Quản lý phiên bản cấu hình

Quản lý phiên bản là quá trình lưu giữ có hệ thống các phiên bản cấu hình theo thời gian. Mỗi khi cấu hình thay đổi, hệ thống tạo một phiên bản mới thay vì ghi đè lên phiên bản cũ. Quản lý phiên bản giúp:

- Xác định dòng cấu hình nào đã được thêm, sửa hoặc xóa;

- So sánh trạng thái trước và sau thay đổi;

- Khôi phục nhanh một phiên bản đã hoạt động ổn định;

- Phát hiện thay đổi ngoài kế hoạch;

- Liên kết phiên bản cấu hình với mã thay đổi hoặc mã sự cố;

- Hỗ trợ kiểm tra, điều tra và đánh giá tuân thủ.

Việc so sánh hai phiên bản thường được gọi là diff. Ví dụ:

- switchport access vlan 10 + switchport access vlan 20 Kết quả cho thấy VLAN của cổng đã được thay đổi từ VLAN 10 sang VLAN 20. Thông tin này giúp người quản trị nhanh chóng nhận diện nguyên nhân nếu máy trạm mất kết nối sau khi cấu hình được cập nhật. Mỗi phiên bản nên có:

- Mã phiên bản;

- Thời gian tạo;

- Thiết bị liên quan;

- Người hoặc hệ thống tạo;

- Mã thay đổi;

- Mô tả ngắn;

- Trạng thái kiểm tra;

- Thông tin xác định phiên bản đã được phê duyệt hay chưa.

Một số trạng thái có thể sử dụng gồm:

- Baseline: Phiên bản chuẩn đã được kiểm tra.

- Before change: Phiên bản trước thay đổi.

- After change: Phiên bản sau thay đổi.

- Approved: Phiên bản đã được phê duyệt.

- Rollback: Phiên bản được sử dụng để hoàn nguyên.

- Deprecated: Phiên bản cũ không còn được sử dụng.

### 9.3.5. Quy trình quản lý cấu hình

Một quy trình quản lý cấu hình cơ bản có thể thực hiện theo các bước:

- Xác định thiết bị và phạm vi cần thay đổi;

- Tạo yêu cầu và mã thay đổi;

- Sao lưu cấu hình hiện tại;

- Ghi nhận phiên bản trước thay đổi;

- Kiểm tra kế hoạch, tác động và phương án rollback;

- Thực hiện thay đổi trong thời gian được phép;

- Kiểm tra chức năng và dịch vụ sau thay đổi;

- Hoàn nguyên nếu kết quả không đạt;

- Nếu thay đổi thành công, lưu cấu hình khởi động;

- Tạo bản sao lưu và phiên bản mới;

- Cập nhật nhật ký thay đổi và bằng chứng;

- Tiếp tục theo dõi hệ thống trong khoảng thời gian quy định.

Nguyên tắc quan trọng là phải sao lưu trước khi thay đổi và chỉ xác nhận phiên bản mới là baseline sau khi đã kiểm tra đầy đủ.

### 9.3.6. Kiểm tra khả năng khôi phục

Việc sao lưu thành công không đồng nghĩa với việc cấu hình chắc chắn có thể khôi phục. Đơn vị cần định kỳ thực hiện restore test trong môi trường phù hợp. Nội dung kiểm tra có thể bao gồm:

- Tệp có mở và đọc được hay không;

- Cấu hình có đầy đủ hay bị cắt;

- Tệp có đúng với thiết bị và phiên bản phần mềm hay không;

- Thông tin cần thiết để khôi phục có được lưu giữ đầy đủ không;

- Cấu hình có thể nạp vào thiết bị thử nghiệm hoặc thiết bị dự phòng không;

- Thời gian khôi phục có đáp ứng yêu cầu vận hành không;

- Các secret, khóa hoặc chứng thư cần thiết có được quản lý riêng hay không.

Kết quả kiểm tra cần được ghi thành biên bản. Nếu không thể khôi phục, phải điều chỉnh quy trình sao lưu, định dạng tệp hoặc phương án quản lý thông tin liên quan.

### 9.3.7. Sử dụng cấu hình trong xử lý sự cố

Khi sự cố xuất hiện sau một thay đổi, người quản trị cần:

- Xác định thời điểm bắt đầu sự cố;

- Kiểm tra nhật ký thay đổi trong khoảng thời gian tương ứng;

- So sánh cấu hình hiện tại với phiên bản baseline;

- Xác định các dòng cấu hình đã thay đổi;

- Đánh giá mối liên hệ giữa thay đổi và triệu chứng;

- Hoàn nguyên nếu đáp ứng điều kiện rollback;

- Kiểm tra lại toàn bộ dịch vụ;

- Ghi nhận kết quả vào biên bản sự cố và nhật ký thay đổi.

Ví dụ, nhiều máy trạm mất kết nối sau khi thay đổi trunk. Kết quả diff cho thấy VLAN của các máy trạm đã bị xóa khỏi danh sách VLAN được phép trên trunk. Người quản trị có thể khôi phục dòng cấu hình trước đó, kiểm tra lại kết nối và cập nhật nguyên nhân vào biên bản.

### 9.3.8. Một số nguyên tắc cần tuân thủ

- Không thay đổi cấu hình khi chưa có bản sao lưu phù hợp;

- Không ghi đè lên bản sao lưu duy nhất;

- Không lưu mật khẩu hoặc khóa dưới dạng không được bảo vệ;

- Không xem tác vụ sao lưu thành công là bằng chứng duy nhất về khả năng khôi phục;

- Không đánh dấu cấu hình mới là baseline trước khi kiểm tra;

- Mọi thay đổi phải gắn với người thực hiện, thời gian và lý do;

- Phải có kế hoạch rollback trước khi thực hiện thay đổi;

- Sau khi rollback, phải kiểm tra lại dịch vụ và cập nhật hồ sơ;

- Thường xuyên rà soát quyền truy cập kho cấu hình;

- Cấu hình trong báo cáo hoặc bài thực hành phải được loại bỏ thông tin nhạy cảm.

Sao lưu cấu hình, nhật ký thay đổi và quản lý phiên bản tạo thành nền tảng của quá trình vận hành mạng an toàn. Khi được tổ chức đúng, các hoạt động này giúp giảm thời gian gián đoạn, hỗ trợ khôi phục nhanh và cung cấp bằng chứng đáng tin cậy trong quá trình xử lý sự cố.

## 9.4. Phân biệt sự cố mạng LAN, Wi-Fi, máy trạm, Internet, đường truyền chuyên dùng

**và hệ thống ứng dụng tập trung**

Khi người dùng không truy cập được hệ thống, nguyên nhân có thể xuất phát từ máy trạm, mạng LAN, Wi-Fi, đường truyền Internet, đường truyền chuyên dùng hoặc hệ thống ứng dụng tập trung. Việc xác định đúng phạm vi sự cố giúp rút ngắn thời gian xử lý, tránh thay đổi cấu hình không cần thiết và chuyển sự cố đến đúng đơn vị phụ trách. Người quản trị nên khoanh vùng dựa trên ba yếu tố:

- Phạm vi ảnh hưởng: Một người dùng, một phòng, một VLAN hay toàn đơn vị;

- Loại dịch vụ bị ảnh hưởng: Chỉ ứng dụng nghiệp vụ, Internet hay toàn bộ kết nối;

- Kết quả kiểm tra: Trạng thái cổng, địa chỉ IP, gateway, DNS, đường đi và dịch vụ đích.

### 9.4.1. Sự cố máy trạm

Sự cố máy trạm thường chỉ ảnh hưởng đến một máy tính, trong khi các máy khác cùng vị trí hoặc cùng mạng vẫn hoạt động bình thường. Nguyên nhân thường gặp gồm:

- Cáp mạng lỏng hoặc hỏng;

- Card mạng bị vô hiệu hóa hoặc lỗi;

- Máy không nhận được địa chỉ IP;

- Cấu hình sai địa chỉ IP, subnet mask, gateway hoặc DNS;

- Phần mềm bảo mật chặn kết nối;

- Hệ điều hành hoặc trình duyệt gặp lỗi;

- Tài khoản người dùng không có quyền truy cập;

- Máy trạm sử dụng cấu hình proxy không phù hợp.

Các bước kiểm tra ban đầu:

- Kiểm tra biểu tượng và trạng thái kết nối mạng;

- Kiểm tra cáp mạng, card mạng hoặc trạng thái kết nối Wi-Fi;

- Kiểm tra địa chỉ IP, subnet mask, gateway và DNS;

- Kiểm tra khả năng ping địa chỉ loopback, địa chỉ máy, gateway và thiết bị đích;

- Thử bằng tài khoản, trình duyệt hoặc máy trạm khác;

- Đối chiếu với các máy đang hoạt động trong cùng khu vực.

Nếu chỉ một máy gặp lỗi và máy khác cùng cổng mạng, VLAN hoặc khu vực vẫn hoạt động, nguyên nhân thường nằm tại máy trạm hoặc kết nối trực tiếp của máy đó.

### 9.4.2. Sự cố mạng LAN

Sự cố mạng LAN thường ảnh hưởng đến nhiều thiết bị trong cùng phòng, cùng switch, cùng VLAN hoặc cùng khu vực mạng. Người dùng có thể không truy cập được gateway, máy chủ nội bộ hoặc các mạng khác. Nguyên nhân thường gặp gồm:

- Switch hoặc cổng uplink bị mất kết nối;

- Cấu hình sai VLAN;

- VLAN không được phép đi qua đường trunk;

- Lỗi Spanning Tree hoặc vòng lặp mạng;

- Cổng bị shutdown hoặc bị cơ chế bảo vệ vô hiệu hóa;

- DHCP không cấp được địa chỉ;

- Sai cấu hình gateway hoặc định tuyến giữa các VLAN;

- Cáp uplink hoặc module quang bị lỗi;

- Broadcast storm hoặc thiết bị quá tải.

Dấu hiệu nhận biết:

- Nhiều máy trong cùng phòng hoặc VLAN đồng thời mất kết nối;

- Máy trạm không ping được gateway;

- Thiết bị nhận địa chỉ tự động không hợp lệ;

- Một nhóm VLAN bị ảnh hưởng nhưng các VLAN khác vẫn hoạt động;

- Switch access hoặc uplink phát sinh cảnh báo;

- Lỗi CRC, discards hoặc số lần cổng up/down tăng.

Khi kiểm tra, cần xác định phạm vi thiết bị bị ảnh hưởng, trạng thái switch, cổng truy cập, uplink, VLAN, trunk, DHCP và giao diện định tuyến. Không nên thay đổi cấu hình router hoặc firewall khi chưa xác nhận sự cố thực sự nằm ngoài mạng LAN.

### 9.4.3. Sự cố Wi-Fi

Sự cố Wi-Fi liên quan đến khả năng kết nối không dây, xác thực, vùng phủ sóng hoặc việc ánh xạ người dùng vào đúng VLAN. Sự cố có thể ảnh hưởng đến một thiết bị, một SSID, một khu vực hoặc toàn bộ hệ thống Wi-Fi. Nguyên nhân thường gặp gồm:

- Tín hiệu yếu hoặc điểm truy cập ở quá xa;

- Nhiễu sóng, trùng kênh hoặc kênh quá tải;

- AP mất nguồn hoặc mất kết nối uplink;

- Sai mật khẩu hoặc lỗi xác thực;

- DHCP không cấp địa chỉ cho thiết bị Wi-Fi;

- SSID bị tắt hoặc cấu hình sai;

- SSID ánh xạ sai VLAN;

- Số lượng thiết bị kết nối vượt khả năng phục vụ của AP;

- Hệ thống controller hoặc dịch vụ xác thực gặp sự cố.

Cần phân biệt hai trường hợp:

- Không kết nối được Wi-Fi: Kiểm tra tín hiệu, SSID, mật khẩu, xác thực và trạng thái AP;

- Kết nối được Wi-Fi nhưng không truy cập được mạng: Kiểm tra địa chỉ IP, DHCP, VLAN, gateway, DNS và uplink của AP.

Nếu mạng có dây vẫn hoạt động nhưng nhiều thiết bị không dây trong cùng khu vực gặp lỗi, cần ưu tiên kiểm tra AP, kênh vô tuyến, SSID và hệ thống xác thực.

### 9.4.4. Sự cố Internet

Sự cố Internet thường ảnh hưởng đến khả năng truy cập các địa chỉ và dịch vụ bên ngoài đơn vị. Mạng LAN nội bộ có thể vẫn hoạt động bình thường. Nguyên nhân thường gặp gồm:

- Cổng WAN mất kết nối;

- Modem hoặc thiết bị của nhà cung cấp gặp lỗi;

- Kết nối PPPoE bị ngắt;

- Sai tuyến mặc định;

- NAT hoặc chính sách firewall không phù hợp;

- Dịch vụ DNS bên ngoài gặp lỗi;

- Đường truyền bị nghẽn hoặc suy giảm chất lượng;

- Nhà cung cấp dịch vụ gặp sự cố.

Dấu hiệu nhận biết:

- Nhiều phòng hoặc VLAN không truy cập được Internet;

- Các máy vẫn ping được gateway nội bộ;

- Dịch vụ nội bộ vẫn hoạt động;

- Không tiếp cận được gateway của nhà cung cấp hoặc địa chỉ bên ngoài;

- Cổng WAN, phiên PPPoE hoặc tuyến mặc định phát sinh cảnh báo;

- Packet loss hoặc độ trễ trên đường Internet tăng cao.

Để phân biệt lỗi Internet với lỗi DNS, có thể kiểm tra một địa chỉ IP bên ngoài và một tên miền. Nếu truy cập được địa chỉ IP nhưng không phân giải được tên miền, nguyên nhân có thể nằm ở DNS thay vì đường truyền Internet.

### 9.4.5. Sự cố đường truyền chuyên dùng

Đường truyền chuyên dùng được sử dụng để kết nối đơn vị với trung tâm dữ liệu, cơ quan cấp trên hoặc hệ thống nghiệp vụ riêng. Đường truyền này thường độc lập hoặc được định tuyến riêng với Internet. Dấu hiệu thường gặp:

- Người dùng vẫn truy cập Internet bình thường nhưng không truy cập được hệ thống nghiệp vụ;

- Chỉ các địa chỉ thuộc mạng chuyên dùng không thể tiếp cận;

- Tuyến riêng, VPN hoặc thiết bị CPE không hoạt động;

- Traceroute dừng tại gateway hoặc thiết bị của nhà cung cấp;

- Nhiều đơn vị sử dụng cùng đường truyền đồng thời bị ảnh hưởng.

Nguyên nhân có thể gồm:

- Thiết bị CPE hoặc cổng kết nối bị lỗi;

- Mất tuyến đến mạng đích;

- VPN hoặc phiên định tuyến bị ngắt;

- Sai chính sách firewall;

- Nhà cung cấp thay đổi hoặc gặp lỗi định tuyến;

- Đường truyền chuyên dùng bị gián đoạn;

- Địa chỉ nguồn của đơn vị không được hệ thống đích cho phép.

Khi chuyển sự cố đến nhà cung cấp hoặc đơn vị quản lý đường truyền, cần cung cấp địa chỉ nguồn, địa chỉ đích, thời điểm xảy ra, kết quả ping/traceroute, trạng thái CPE và các thay đổi gần nhất. Không nên chỉ mô tả chung là “không truy cập được phần mềm”.

### 9.4.6. Sự cố hệ thống ứng dụng tập trung

Sự cố hệ thống ứng dụng tập trung xảy ra khi đường mạng đến máy chủ vẫn hoạt động nhưng người dùng không sử dụng được một ứng dụng hoặc chức năng nghiệp vụ cụ thể. Nguyên nhân thường gặp gồm:

- Máy chủ hoặc dịch vụ ứng dụng ngừng hoạt động;

- Cơ sở dữ liệu lỗi hoặc quá tải;

- Cổng dịch vụ không lắng nghe;

- Lỗi đăng nhập, tài khoản hoặc phân quyền;

- Chứng thư số hết hạn;

- Ứng dụng phản hồi chậm hoặc trả về lỗi;

- Dịch vụ phụ thuộc gặp sự cố;

- Phiên bản ứng dụng không tương thích;

- Hệ thống đang bảo trì.

Dấu hiệu nhận biết:

- Ping hoặc traceroute đến máy chủ thành công;

- Các hệ thống khác vẫn truy cập được qua cùng đường truyền;

- TCP port hoặc HTTP/HTTPS của ứng dụng không phản hồi;

- Chỉ một chức năng hoặc nhóm tài khoản gặp lỗi;

- Nhiều đơn vị ở các địa điểm khác nhau cùng phản ánh một ứng dụng;

- Nhật ký ứng dụng hoặc máy chủ xuất hiện lỗi.

Trong trường hợp này, cần chuyển sự cố cho đơn vị quản lý ứng dụng kèm theo tên hệ thống, tài khoản hoặc nhóm người dùng bị ảnh hưởng, thời điểm xảy ra, thông báo lỗi, địa chỉ nguồn, kết quả kiểm tra DNS/TCP/HTTP và phạm vi ảnh hưởng.

### 9.4.7. Bảng phân biệt phạm vi sự cố

**Phạm vi Dấu hiệu chính Bằng chứng cần thu thập**

Chỉ một máy lỗi; các máy khác IP, gateway, DNS, trạng thái card Máy trạm vẫn hoạt động mạng, log hệ điều hành Một phòng, switch hoặc VLANTrạng thái cổng, uplink, VLAN, trunk, Mạng LAN bị ảnh hưởng DHCP, STP Một SSID, AP hoặc khu vực Tín hiệu, AP, SSID, kênh, xác thực, Wi-Fi không dây bị ảnh hưởng VLAN và DHCP Nhiều mạng nội bộ không truy WAN, tuyến mặc định, NAT, DNS, Internet cập được bên ngoài gateway nhà cung cấp Đường truyềnInternet được nhưng mạngTuyến riêng, VPN, CPE, ping, chuyên dùng nghiệp vụ không đến được traceroute, nguồn và đích Ứng dụng tậpĐường mạng đến máy chủ tốt DNS, TCP port, HTTP/HTTPS, thông trung nhưng ứng dụng lỗi báo lỗi, log ứng dụng

### 9.4.8. Trình tự khoanh vùng sự cố

Có thể khoanh vùng theo trình tự sau:

- Xác định một hay nhiều người dùng bị ảnh hưởng;

- Kiểm tra máy trạm có địa chỉ IP hợp lệ hay không;

- Kiểm tra khả năng tiếp cận gateway nội bộ;

- Kiểm tra các máy khác trong cùng VLAN hoặc khu vực;

- Kiểm tra mạng LAN hoặc Wi-Fi;

- Kiểm tra khả năng truy cập một địa chỉ Internet;

- Kiểm tra DNS;

- Kiểm tra tuyến chuyên dùng hoặc VPN nếu liên quan;

- Kiểm tra cổng và trạng thái của ứng dụng đích;

- Thu thập bằng chứng và chuyển đến đúng đơn vị phụ trách. Ví dụ, nếu chỉ một máy không truy cập được ứng dụng nhưng các máy khác cùng phòng vẫn sử dụng bình thường, cần ưu tiên kiểm tra máy trạm. Nếu cả phòng không truy cập được gateway, cần kiểm tra LAN hoặc switch access. Nếu Internet vẫn hoạt động nhưng toàn đơn vị không truy cập được mạng nghiệp vụ, cần kiểm tra đường truyền chuyên dùng. Nếu đường truyền đến máy chủ tốt nhưng ứng dụng trả về lỗi, sự cố nhiều khả năng thuộc hệ thống ứng dụng tập trung.

Việc phân loại chính xác giúp người quản trị tập trung kiểm tra đúng phạm vi, hạn chế thay đổi cấu hình không cần thiết và cung cấp đầy đủ bằng chứng khi chuyển cấp xử lý.

## 9.5. Quy trình phối hợp, báo cáo và chuyển cấp khi sự cố vượt phạm vi xử lý

Khi sự cố vượt quá quyền hạn, năng lực kỹ thuật hoặc phạm vi trách nhiệm của người đang xử lý, cần chuyển cấp đến đơn vị phù hợp. Việc chuyển cấp phải được thực hiện kịp thời, có đầy đủ bằng chứng và tiếp tục được theo dõi cho đến khi dịch vụ phục hồi. Chuyển cấp không có nghĩa là kết thúc trách nhiệm của người tiếp nhận ban đầu. Người này vẫn cần phối hợp cung cấp thông tin, cập nhật tình trạng cho người dùng và xác nhận kết quả sau khi đơn vị chuyên trách khắc phục.

### 9.5.1. Xác định sự cố cần chuyển cấp

Sự cố cần được chuyển cấp khi có một hoặc nhiều dấu hiệu sau:

- Vượt quá quyền thay đổi cấu hình hoặc quyền truy cập;

- Liên quan đến thiết bị, hệ thống hoặc dịch vụ do đơn vị khác quản lý;

- Cần sự hỗ trợ của nhà cung cấp đường truyền hoặc nhà sản xuất;

- Không xác định được nguyên nhân sau các bước kiểm tra ban đầu;

- Đã áp dụng biện pháp trong phạm vi cho phép nhưng sự cố chưa được khắc phục;

- Sự cố ảnh hưởng đến nhiều người dùng hoặc dịch vụ quan trọng;

- Có nguy cơ mất dữ liệu, mất an toàn thông tin hoặc gián đoạn kéo dài;

- Biện pháp xử lý có thể làm mở rộng phạm vi ảnh hưởng;

- Không có phương án rollback an toàn;

- Sự cố vượt thời gian xử lý được quy định.

Người xử lý không nên tiếp tục thử nghiệm tùy ý khi chưa hiểu rõ tác động hoặc không có quyền thực hiện. Trong trường hợp này, cần giữ nguyên bằng chứng, hạn chế thay đổi và chuyển đến đầu mối có thẩm quyền.

### 9.5.2. Tiếp nhận và xác nhận thông tin sự cố

Khi tiếp nhận phản ánh, cần ghi nhận tối thiểu:

- Người hoặc đơn vị báo sự cố;

- Thời điểm phát hiện và thời điểm tiếp nhận;

- Thiết bị, khu vực hoặc dịch vụ bị ảnh hưởng;

- Số lượng người dùng bị tác động;

- Hiện tượng và thông báo lỗi;

- Trạng thái mong đợi và kết quả thực tế;

- Các thay đổi vừa được thực hiện nếu có;

- Mức độ khẩn cấp theo yêu cầu nghiệp vụ.

Sau khi ghi nhận, người tiếp nhận cần xác minh sự cố bằng một phép kiểm tra phù hợp. Không nên chuyển cấp chỉ dựa trên mô tả chung như “mạng chậm”, “không vào được hệ thống” hoặc “phần mềm bị lỗi”.

### 9.5.3. Khoanh vùng và xử lý ban đầu

Trước khi chuyển cấp, cần thực hiện các bước kiểm tra trong phạm vi được phép:

- Xác định sự cố ảnh hưởng đến một người dùng hay nhiều người dùng;

- Kiểm tra máy trạm, địa chỉ IP, gateway và DNS;

- Kiểm tra trạng thái cổng, switch, Wi-Fi hoặc uplink;

- Kiểm tra Internet, mạng chuyên dùng và đường đi đến đích;

- Kiểm tra TCP port, HTTP/HTTPS hoặc dịch vụ liên quan;

- Đối chiếu cảnh báo, Syslog và các thay đổi gần nhất;

- Áp dụng biện pháp xử lý đã có trong tài liệu hướng dẫn;

- Ghi lại kết quả của từng phép kiểm tra.

Mỗi bước cần ghi rõ:

- Lệnh hoặc công cụ đã sử dụng;

- Nguồn và đích kiểm tra;

- Thời điểm thực hiện;

- Kết quả mong đợi;

- Kết quả thực tế;

- Bằng chứng kèm theo.

Việc ghi nhận này giúp cấp xử lý tiếp theo không phải thực hiện lại toàn bộ quá trình và hạn chế trao đổi nhiều lần để bổ sung thông tin.

### 9.5.4. Xác định đầu mối chuyển cấp

Sự cố cần được chuyển đến đúng đơn vị phụ trách.

**Phạm vi sự cố Đầu mối chuyển cấp**

Máy trạm, tài khoản cục bộ Bộ phận hỗ trợ người dùng Switch, VLAN, Wi-Fi, mạng LAN Bộ phận quản trị mạng Firewall, VPN, chính sách bảo mật Bộ phận quản trị mạng hoặc an toàn thông tin Internet Nhà cung cấp dịch vụ Internet Mạng hoặc đường truyền chuyên Đơn vị quản lý mạng chuyên dùng hoặc nhà cung dùng cấp Máy chủ, cơ sở dữ liệu Bộ phận quản trị hệ thống Đơn vị quản trị, phát triển hoặc cung cấp ứng Ứng dụng tập trung dụng Dấu hiệu tấn công, mã độc, rò rỉ dữ Bộ phận an toàn thông tin và lãnh đạo có thẩm liệu quyền Đơn vị bảo hành, nhà cung cấp hoặc bộ phận Thiết bị hư hỏng thiết bị Nếu chưa xác định chắc chắn nguyên nhân, có thể chuyển đến đầu mối quản lý thành phần gần nhất với điểm lỗi đã khoanh vùng, đồng thời nêu rõ những giả thuyết chưa được kiểm chứng.

### 9.5.5. Chuẩn bị nội dung chuyển cấp

Một yêu cầu chuyển cấp cần có đủ thông tin để đơn vị tiếp nhận hiểu sự cố và tiếp tục xử lý. Nội dung tối thiểu gồm:

- Mã sự cố;

- Thời gian phát hiện, tiếp nhận và chuyển cấp;

- Mức độ ưu tiên;

- Phạm vi và số lượng người dùng bị ảnh hưởng;

- Thiết bị, khu vực hoặc dịch vụ liên quan;

- Địa chỉ nguồn, địa chỉ đích và cổng dịch vụ;

- Hiện tượng, kết quả mong đợi và kết quả thực tế;

- Các bước đã kiểm tra;

- Biện pháp đã thực hiện;

- Kết quả sau mỗi biện pháp;

- Các thay đổi gần thời điểm xảy ra sự cố;

- Log, ảnh chụp, output hoặc biểu đồ liên quan;

- Giả thuyết nguyên nhân;

- Đầu mối phối hợp tại đơn vị;

- Yêu cầu hỗ trợ và thời hạn cần phản hồi.

Không đưa mật khẩu, khóa bí mật, community string hoặc cấu hình nhạy cảm vào nội dung chuyển cấp. Nếu cần cung cấp tệp cấu hình, phải loại bỏ thông tin nhạy cảm và sử dụng kênh trao đổi được phê duyệt.

### 9.5.6. Thực hiện chuyển cấp và phối hợp xử lý

Quy trình chuyển cấp có thể thực hiện theo các bước sau:

- Tạo hoặc cập nhật phiếu sự cố;

- Gán mức độ ưu tiên dựa trên phạm vi và tác động;

- Gửi thông tin đến đúng đầu mối phụ trách;

- Xác nhận đơn vị tiếp nhận đã nhận sự cố;

- Cung cấp bằng chứng hoặc thực hiện phép kiểm tra bổ sung theo yêu cầu;

- Thống nhất người chủ trì và kênh trao đổi;

- Theo dõi tiến độ và thời gian phản hồi;

- Cập nhật tình trạng cho người dùng và bên liên quan;

- Xác nhận kết quả sau khi có biện pháp khắc phục;

- Đóng sự cố sau khi dịch vụ đã ổn định và hồ sơ được hoàn thiện.

Trong quá trình phối hợp, mỗi bên cần xác định rõ:

- Người chủ trì xử lý;

- Thành phần do từng đơn vị quản lý;

- Công việc đang thực hiện;

- Thời gian dự kiến cập nhật tiếp theo;

- Biện pháp tạm thời nếu chưa thể khắc phục ngay;

- Điều kiện xác nhận dịch vụ đã phục hồi.

Không nên để nhiều đơn vị cùng thay đổi cấu hình mà không có người điều phối vì có thể gây xung đột, mất bằng chứng và làm sự cố nghiêm trọng hơn.

### 9.5.7. Báo cáo tình trạng sự cố

Báo cáo trong quá trình xử lý cần ngắn gọn, chính xác và phù hợp với người nhận. Nội dung cập nhật nên trả lời được các câu hỏi:

- Sự cố đang ảnh hưởng đến ai và dịch vụ nào?

- Sự cố bắt đầu từ khi nào?

- Phạm vi đã được khoanh vùng đến đâu?

- Biện pháp nào đã được thực hiện?

- Đơn vị nào đang xử lý?

- Có giải pháp tạm thời hay không?

- Khi nào có cập nhật tiếp theo?

Ví dụ:

Lúc 09 giờ 15 phút, đơn vị ghi nhận người dùng tại VLAN 20 không truy cập được hệ thống nghiệp vụ tập trung. Kết nối LAN và Internet hoạt động bình thường; traceroute đến mạng chuyên dùng dừng tại thiết bị CPE. Sự cố đã được chuyển cho đơn vị quản lý đường truyền lúc 09 giờ 35 phút. Hiện đang chờ kiểm tra tuyến phía nhà cung cấp; dự kiến cập nhật tiếp theo lúc 10 giờ. Không nên báo cáo nguyên nhân khi chưa có bằng chứng xác nhận. Có thể sử dụng các cách diễn đạt như “đang khoanh vùng”, “nghi ngờ”, “chưa xác nhận” hoặc “đang chờ đơn vị phụ trách kiểm tra”.

### 9.5.8. Xác nhận phục hồi và đóng sự cố

Sau khi nhận thông báo đã khắc phục, người quản trị cần tự kiểm tra lại thay vì chỉ dựa trên xác nhận của đơn vị xử lý. Nội dung xác minh gồm:

- Trạng thái thiết bị và đường truyền;

- Khả năng kết nối từ các khu vực bị ảnh hưởng;

- DNS, TCP port và dịch vụ ứng dụng;

- Packet loss, độ trễ và mức sử dụng băng thông;

- Trạng thái cảnh báo trên hệ thống giám sát;

- Phản hồi của người dùng;

- Khả năng duy trì ổn định trong thời gian theo dõi.

Sự cố chỉ nên được đóng khi:

- Dịch vụ đã phục hồi;

- Phạm vi bị ảnh hưởng đã được kiểm tra lại;

- Không còn cảnh báo liên quan;

- Biện pháp tạm thời đã được ghi nhận;

- Nhật ký và bằng chứng được lưu đầy đủ;

- Người phụ trách xác nhận kết quả.

### 9.5.9. Báo cáo sau sự cố

Đối với sự cố nghiêm trọng, kéo dài hoặc lặp lại, cần lập báo cáo sau sự cố. Báo cáo nên gồm:

- Tóm tắt sự cố;

- Phạm vi và mức độ ảnh hưởng;

- Dòng thời gian từ phát hiện đến phục hồi;

- Nguyên nhân trực tiếp và nguyên nhân gốc;

- Các biện pháp đã thực hiện;

- Kết quả khắc phục;

- Những điểm còn hạn chế;

- Biện pháp phòng ngừa tái diễn;

- Người chịu trách nhiệm và thời hạn hoàn thành.

Ví dụ về dòng thời gian:

**Mốc Thời**

**Nội dung**

**gian**

Người dùng báo không truy cập được hệ T0 09:15 thống T1 09:20 Xác nhận LAN và Internet hoạt động T2 09:30 Khoanh vùng lỗi trên mạng chuyên dùng Chuyển cấp cho đơn vị quản lý đường T3 09:35 truyền T4 10:10 Nhà cung cấp khôi phục tuyến T5 10:20 Kiểm tra lại và xác nhận dịch vụ ổn định

### 9.5.10. Nguyên tắc cần tuân thủ

- Chuyển cấp đúng thời điểm, không giữ sự cố quá lâu khi đã vượt phạm vi xử lý;

- Cung cấp đầy đủ bằng chứng, không chỉ mô tả hiện tượng chung chung;

- Không tự ý thay đổi thành phần ngoài phạm vi được giao;

- Không tiếp tục thử nghiệm nếu có nguy cơ mở rộng tác động;

- Không gửi thông tin nhạy cảm qua kênh không được phép;

- Mọi hành động và trao đổi quan trọng phải có mốc thời gian;

- Phải xác định rõ người chủ trì khi nhiều đơn vị cùng tham gia;

- Thường xuyên cập nhật tình trạng cho các bên liên quan;

- Sau khắc phục phải kiểm tra lại và theo dõi ổn định;

- Sự cố lặp lại phải được phân tích nguyên nhân gốc và có biện pháp phòng ngừa.

Quy trình phối hợp, báo cáo và chuyển cấp được tổ chức tốt sẽ giúp giảm thời gian gián đoạn, tránh xử lý trùng lặp và bảo đảm sự cố được chuyển đến đúng đơn vị có thẩm quyền. Đồng thời, hồ sơ đầy đủ còn là cơ sở để đánh giá nguyên nhân, cải tiến quy trình và phòng ngừa sự cố tái diễn.

---

[← Chương 08](Chuong-08.md) | [← Mục lục Giáo trình](README.md) | [← Trang chủ Repo](../README.md) | [Chương 10 →](Chuong-10.md)
