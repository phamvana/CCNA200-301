# Chương 01: Network Fundamentals & IP

> *Nguồn: Giáo trình **Quản trị mạng nâng cao – DTTYC** (Trang sách 1–35).*

---

## Mục tiêu chương

*Kết thúc chương này chúng ta có kiến thức:*

1. Trình bày chức năng của các lớp trong mô hình OSI và TCP/IP, đồng thời liên hệ mỗi lớp với thiết bị và giao thức thường gặp.

2. Phân tích cấu trúc địa chỉ IPv4, IPv6, subnet mask và ký hiệu CIDR để xác định phần mạng và phần thiết bị.

3. Thực hiện chia subnet theo số lượng thiết bị, xây dựng bảng IP Plan và kiểm tra khả năng mở rộng bằng kỹ thuật VLSM.

4. Giải thích nguyên lý của ARP, ICMP, DHCP, DNS và nhận biết vị trí có thể phát sinh lỗi trong quá trình thiết bị kết nối mạng.

5. Phân biệt Static NAT, Dynamic NAT và PAT; lựa chọn cơ chế dịch địa chỉ phù hợp với một tình huống đơn giản.

6. Cấu hình địa chỉ IP, DHCP và DNS cơ bản; sử dụng công cụ kiểm tra để xác minh và xử lý lỗi kết nối.

## 1.1. Tổng quan về mô hình OSI

Để các máy tính và các thiết bị mạng của các hãng khác nhau có thể truyền thông được với nhau thì cần phải có các quy tắc, các kiến trúc chung giữa các hệ thống khác nhau. Chính vì điều đó mô hình OSI ra đời. Mô hình OSI là mô hình cơ bản về các quá trình truyền thông, là cơ sở chung để các hệ thống khác nhau có thể kết nối và truyền thông được với nhau. Mô hình OSI chia các giao thức truyền thông thành 7 tầng, mỗi tầng có vài trò và nhiệm vụ riêng. Các ưu điểm của mô hình OSI:

- Giảm độ phức tạp của quá trình truyền dữ liệu

- Chuẩn hóa giao diện giữa các lớp

- Tạo sự tương thích giữa các thiết bị của các hãng sản xuất khác nhau

> *Hình 1.1. Mô hình OSI*

### 1.1.1. Tầng 1 - Tầng vật lý (Physical Layer)

Tầng này có nhiệm vụ truyền tải các bit dữ liệu trên đường truyền vật lý. Tầng này định nghĩa các thông tin như: tín hiệu điện, trạng thái đường truyền, phương pháp mã hóa dữ liệu, …. nhằm thực hiện việc kết nối các đối tượng của mạng thành một hệ thống hoàn chỉnh bằng cách phương pháp vật lý. Có hai loại giao thức ở tầng vật lý: đồng bộ (Synchronous) và bất đồng bộ (Asynchronous).

### 1.1.2. Tầng 2 - Tầng liên kết dữ liệu (Data Link Layer)

Chức năng chính của tầng này là thực hiện việc thiết lập duy trì và hủy bỏ các liên kết, kiểm soát lỗi và kiểm soát lưu lượng. Tại tầng này, chia dữ liệu thành các khung, truyền các khung một cách tuần tự và xử lý các thông điệp ACK từ bên đối tượng nhận gửi đến. Bên gửi sẽ chuyển các khung thành các chuỗi bit không cấu trúc và chuyển xuống tầng vật lý và ngược lại đối với bên nhận. Tầng này còn có vai trò kiểm soát lỗi, luồng và lưu lượng để hạn chế vấn đề tràn dữ liệu cho bên nhận.

### 1.1.3. Tầng 3 - Tầng mạng (Network Layer)

Tầng mạng có nhiệm vụ xác định việc chuyển hướng, vạch đường cho các gói tin trong mạng. Đường đi có thể được cố định, cũng có thể được định nghĩa khi bắt đầu giao tiếp và đường đi động có thể thay đổi đối với từng gói tin khác nhau tùy theo trạng thái tải của mạng. Một chức năng quan trọng khác của tầng mạng là điều khiển tắc nghẽn.

### 1.1.4. Tầng 4 - Tầng vận chuyển (Transport Layer)

Tầng vận chuyển kiểm soát việc truyền dữ liệu giữa hai đầu cuối. Tầng này thực hiện việc chia dữ liệu thành các gói tin nhỏ hơn và đánh số các gói tin trước khi gửi đi để đảm bảo các gói tin được chuyển đúng thứ tự. Đây là tầng cuối cùng chịu trách nhiệm về mức an toàn trong truyền dữ liệu nên giao thức vận chuyển phụ thuộc nhiều vào tầng này.

### 1.1.5. Tầng 5 - Tầng giao dịch (Session Layer)

Tầng giao dịch thực hiện việc thiết lập, duy trì và kết thúc các phiên trao đổi thông tin giữa hai hệ thống. Nói cách khác, tầng này thiết lập các giao dịch giữa các đối tượng đầu cuối. Tầng giao dịch cung cấp một kết nối giữa hai đầu cuối sử dụng phiên giao dịch sao cho trao đổi dữ liệu một cách đồng bộ. Tầng này sử dụng một thẻ bài để thực hiện việc truyền dữ liêu, đồng bộ và hủy bỏ kết nối. Nếu có sự cố xảy ra, khôi phục phiên làm việc tại thời điểm được đồng bộ đã thỏa thuận giữa hai đối tượng đầu cuối.

### 1.1.6. Tầng 6 - Tầng trình bày (Presentation Layer)

Tầng trình bày có vai trò chuyển đổi các thông tin từ định dạng của người sử dụng sang định dạng có thể truyền trên mạng. Ngoài ra tầng trình bày còn có thể thực hiện việc nén dữ liệu truyền và mã hóa dữ liệu trước khi truyền để đảm bảo tính bảo mật dữ liệu.

### 1.1.7. Tầng 7 - Tầng ứng dụng (Application Layer)

Tầng ứng dụng cung cấp các ứng dụng cho người sử dụng truy cập và sử dụng các dịch vụ mạng: trình duyệt web, ứng dụng mail, …

> *Hình 1.2. Luồng dữ liệu trong mô hình OSI*

## 1.2. Kiến trúc mô hình TCP/IP

### 1.2.1. Họ giao thức TCP/IP

Họ giao thức TCP/IP ra đời gắn liền với sự ra đời của Internet. Vì tính mở của TCP/IP nên họ giao thức này được sử dụng một cách rộng rãi (Bất kỳ máy tính nào cũng có thể sử dụng họ giao thức này). Hai giao thức được dùng chủ yếu là TCP và IP. TCP/IP là họ các giao thức cùng hoạt động nhằm cung cấp các phương tiện truyền thông liên mạng. TCP/IP phiên bản 4 (IPv4) được ra đời năm 1981 và được sử dụng rộng rãi phổ biến. Năm 1994, IPv6 ra đời để cải thiện những hạn chế của IPv4.

> *Hinh 1.3. So sánh kiến trúc mô hình TCP/IP và mô hình OSI*

### 1.2.2. Mô hình kiến trúc TCP/IP

Mô hình TCP/IP được phần làm 4 tầng:

- Tầng ứng dụng (Application Layer)

- Tầng vận chuyển (Transport Layer)

- Tầng mạng (Internet Layer)

- Tầng truy cập mạng (Network Access Layer)

#### a) Tầng ứng dụng

Tầng này tương ứng với các tầng Application, Presentation và Session trong mô hình OSI. Cung cấp giao diện ứng dụng cho đối tượng sử dụng mô hình TCP/IP. Các giao thức tầng này bao gồm: FTP, Telnet, SMTP,…

#### b) Tầng vận chuyển

Tầng này tương ứng với tầng vận chuyển trong mô hình OSI. Tầng này thực hiện những kết nối giữa hai đối tượng trên mạng bằng 2 giao thức: TCP (Transmission Control Protocol) và UDP (User Datagram Protocol). Giao thức TCP là giao thức hướng kết nối, chịu trách nhiệm đảm bảo tính chính xác và độ tin cậy cao trong việc trao đổi thông tin giữa các đối tượng trên mạng (giao thức này sẽ kiểm tra lỗi bằng cách truyền lại các gói tin bị lỗi), tính đồng thời và kết nối song công (Full Duplex). Giao thức UDP được sử dụng trong những trường hợp không đòi hỏi độ tin cậy cao.

> *Hình 1.4. Các tầng trong chồng giao thức của họ giao thức TCP/IP*

#### c) Tầng mạng

Tương ứng với tầng mạng (Network Layer) của mô hình OSI. Tầng này cung cấp một địa chỉ logic cho giao diện vật lý mạng. Tầng mạng sử dụng giao thức IP kết nối không liên kết. Cùng với các giao thức định tuyến RIP, OSPF, BGP,… tầng mạng cho phép kết nối mềm dẻo và linh hoạt các loại mạng vật lý khác nhau: Token Ring, Ethernet,… Tầng này còn hỗ trợ ánh xạ giữa địa chỉ MAC do tầng Network Access Layer cung cấp với địa chỉ logic bằng các giao thức ARP (Address Resolution - Phân giải địa chỉ) và RARP (Reverse Address Resolution Protocol - Phân giải địa chỉ ngược). Giao thức ICMP (Internet Control Message Protocol) có nhiệm vụ thống kê và báo cáo các vấn đề liên quan đến chuẩn đoán lỗi và các tính huống bất thường liên quan đến IP.

#### d) Tầng truy cập mạng

Tương ứng với tầng Data Link và Physical của mô hình OSI. Tầng truy cập mạng cung cấp các phương tiện kết nối vật lý như: bộ chuyển, cáp, card mạng, giao thức kết nối, giao thức truy cập đường truyền,… Ngoài ra, tầng này còn cung cấp các dịch vụ cho tầng mạng phân đoạn dữ liệu thành các khung.

#### e) Quá trình đóng gói dữ liệu

Tương tự như mô hình OSI, mỗi tầng trong kiến trúc TCP/IP đều có một cấu trúc dữ liệu riêng. Khi dữ liệu được truyền đi từ tầng ứng dụng, tại mỗi tầng được thêm phần thông tin điều khiển (Header) đặt trước phần dữ liệu được truyền, điều này đảm bảo cho việc truyền dữ liệu chính xác. Quá trình thêm các Header vào đầu các gói tin được gọi là đóng gói (Encapsulation). Quá trình nhận dữ liệu sẽ diễn ra ngược lại, khi đi qua mỗi tầng các gói tin sẽ tách phần Header thuộc về tầng đó trước khi chuyển lên tầng trên.

> *Hình 1.5.Quá trình đóng gói dữ liệu trong kiến trúc TCP/IP*

### 1.2.3. Quá trình phân đoạn dữ liệu

Trong suốt quá trình đóng gói, nếu gói tin có kích thước lớn hơn quy định (kích thước quy định lớn nhất gọi là đơn vị truyền cực đại MTU - Maximum transmission Unit), gói tin đó sẽ được tự động chia thành nhiều gói tin nhỏ hơn và mỗi gói tin nhỏ sẽ được bổ sung thêm thông tin điều khiển. Trong quá trình giao tiếp giữa hai mạng khác nhau, nếu kích thước một gói tin vượt quá kích thước của MTU, thì gói tin đó sẽ được phân đoạn thành các gói tin nhỏ hơn để chuyển tiếp. Quá trình đó được gọi là phân đoạn dữ liệu (Fragment). Quá trình phân đoạn sẽ làm giảm hiệu suất của mạng và tốc độ trao đổi dữ liệu trong mạng. Vì vậy việc truyền dữ liệu cho các gói tin bị phân đoạn sẽ chậm hơn so với các gói tin không phân đoạn.

### 1.2.4. Các giao thức cơ bản của TCP/IP

#### a) Giao thức TCP (Transmission Control Protocol)

Giao thức TCP là giao thức hướng kết nối. Khi có sự trao đổi dữ liệu giữa hai đối tượng mạng, đối tượng gửi và đối tượng nhận sẽ tiến hành thương lượng và thiết lập một kết nối để tiến hành truyền dữ liệu. Giao thức TCP sẽ tiến hành phân đoạn dữ liệu thành các gói tin nhỏ theo kích thước quy định và chuyển tiếp các gói tin đó cho tầng IP để định tuyến đường đi của dữ liệu. Các gói tin gửi đến bên nhận sẽ được xác nhận lại, nếu không có xác nhận thì gói tin đó sẽ được gửi lại. Bên nhận sẽ tiến hành phục hồi lại gói dữ liệu ban đầu bằng cách dựa vào số thứ tự gói tin và chuyển lên các tầng cao hơn. Giao thức TCP cung cấp truyền dữ liệu an toàn giữa các đối tượng liên mạng, cung cấp cơ chế: kiểm tra tính chính xác của dữ liệu và truyền lại gói tin dữ liệu khi có lỗi xảy ra. Các chức năng chính của giao thức TCP:

- Thiết lập, duy trì và hủy bỏ các liên kết giữa các đối tượng liên mạng.

- Truyền dữ liệu an toàn.

- Điều khiển lỗi của các gói tin bằng cách đánh số thứ tự.

- Truyền dữ liệu theo cơ chế song công (Full-Duplex) Một số đặc điểm của giao thức TCP:

- Hai đối tượng cần trao đổi dữ liệu sẽ tiến hành thỏa thuận về thông tin liên kết, trao đổi và thỏa thuận để tránh hiện tượng tràn ngập và mất dữ liệu.

- Đối tượng nhận sẽ gửi xác nhận cho đối tượng gửi khi nhận được gói tin.

- Đối tượng nhận sẽ tiến hành sắp xếp lại thứ tự các gói tin vì các gói tin có thể đến bên nhận không theo thứ tự.

- Đối tượng gửi có nhiệm vụ gửi lại các gói tin bị lỗi hoặc không nhận được phản hồi từ bên nhận.

> *Hình 1.6. Cấu trúc một gói tin TCP*

> *Hình 1.6 biểu diễn cấu trúc của một gói tin TCP. Cấu trúc này bao gồm:*

- Source port: số hiệu cổng nguồn (16 bit)

- Destination Port: số hiệu cổng đích (16 bit)

- Sequence Number: số thứ tự gói tin khi gửi (32 bit)

- Data Offset: độ dài của Header của gói tin (4 bit)

- Reserved: có giá trị là 0

- Flags bao gồm các trường:

- URG: vùng con trỏ khẩn, dùng để đánh dấu dữ liệu có mức ưu tiên cao.

- ACK: vùng báo nhận

- PSH: cung cấp chức năng PUSH, dữ liệu được gửi trực tiếp đến ứng dụng mà không thông qua vùng đệm.

- RST: thiết lập lại kết nối

- SYN: đồng bộ hóa hai đối tượng trước khi truyền dữ liệu

- FIN: ngắt kết nối.

- Window: số byte dữ liệu có thể nhận (16 bit)

- Checksum: mã kiểm tra lỗi (16 bit)

- Urgent Pointer: số thứ tự của byte dữ liệu khẩn (16 bit)

- Option: khai báo độ dài tối đa của dữ liệu trong một phân đoạn.

Giao thức TCP là giao thức hướng kết nối, vì vậy cần phải thiết lập một kết nối giữa hai đối tượng trước khi truyền dữ liệu. Một thiết lập kết nối TCP được thực thi trên cơ sở bắt tay ba bước (Three-way handshake):

**Bước 1.** Đối tượng gửi sẽ tiến hành khởi tạo tiến trình bằng cách gửi một gói tin với giá trị SYN là 1 và chứa số hiệu cổng của dịch vụ mà đối tượng gửi muốn kết nối. Ngoài ra trong gói tin này còn chứa giá trị ISN, giá trị này được tăng lên theo thời gian. Mỗi một đối tượng kết nối TCP đều có một giá trị ISN mới.

**Bước 2.** Khi nhận được thông tin SYN, đối tượng nhận sẽ gửi lại gói SYN, giá trị ISN của mình và thiết lập giá trị ACK là 1 nếu đối tượng nhận đã sẵn sàng cho việc kết nối. Trong trường hợp đối tượng nhận chưa sẵn sàng kết nối, thì một gói tin RST/ACK sẽ được phản hồi đến đối tượng gửi.

**Bước 3.** Khi đối tượng gửi nhận được phản hồi SYN/ACK thì sẽ gửi một thông điệp ACK đến đối tượng nhận để báo cho rằng đã nhận được thông tin chấp nhận kết nối. Khi đó, kết nối sẽ được thiết lập bắt đầu quá trình trao đổi dữ liệu.

> *Hình 1.7. Quá trình thiết lập kết nối TCP*

Sau khi kết nối giữa hai đối tượng được thiết lập, các đối tượng đã có thể tiến hành truyền và nhận dữ liệu. Khi một gói dữ liệu được chuyển đi, gói dữ liệu đó sẽ được lưu vào vùng nhớ đệm. Khi giá trị PUST được thiết lập thì các dữ liệu bên trong vùng nhớ đệm sẽ được truyền đi bằng phương pháp phân đoạn. Ngược lại, các gói dữ liệu trong vùng nhớ đệm vẫn ở chế độ chờ cho đến khi có điều kiện thích hợp. Đối với bên nhận, toàn bộ dữ liệu khi nhận được đưa vào vùng nhớ đệm. Nếu dữ liệu trong vùng nhớ đệm được đánh dấu bởi giá trị PUST thì toàn bộ dữ liệu sẽ được chuyển đến đối tượng sử dụng. Ngược lại dữ liệu vẫn đặt ở vùng nhớ đệm. Nếu dữ liệu đây là dữ liệu có độ ưu tiên cao thì giá trị của cờ URGENT sẽ được thiết lập để thông báo rằng đây là dữ liệu khẩn có độ ưu tiên cao. Khi có yêu cầu kết thúc một kết nối, thì một bên (giả sử là bên A) sẽ gửi một gói FIN với giá trị là 1. Tuy nhiên, tại thời điểm này, bên còn lại (giả sử là bên B) vẫn có thể tiếp tục truyền dữ liệu cho đến khi không còn dữ liệu truyền và khi này bên B sẽ gửi yêu cầu kết thúc cho bên A với giá trị FIN là 1. Tại thời điểm này, kết nối thực sự kết thúc. Điều này nói lên rằng để một kết nối thực sự kết thúc thì khi phải có sự đồng ý của cả hai đối tượng truyền thông để tránh tình trạng dữ liệu bị thất lạc.

> *Hình 1.8. Sơ đồ trạng thái của TCP - Phiên bản đơn giản hóa*

#### b) Giao thức UDP (User Datagram Protocol)

Giao thức UDP là giao thức không kết nối, và được sử dụng cho các tác vụ không yêu cầu độ tin cậy cao, không có cơ chế ACK, không quan tâm đến việc truyền dữ liệu đến đích, đồng thời cũng không có cơ chế loại bỏ các gói tin trùng lắp. Giao thức UDP cung cấp cơ chế thiết lập và quản lý các cổng để định danh duy nhất cho các ứng dụng trên một đối tượng mạng, và đồng thời cũng thực hiện việc ghép kênh. Giao thức UDP thường được sử dụng kết hợp với các giao thức khác, và được sử dụng nhiều trong các trường hợp đòi hỏi yêu cầu xử lý nhanh như: SNMP - Simple Network Management Protocol và VoIP - Voice over IP.

> *Hình 1.9. Giao thức UDP*

#### c) Giao thức ICMP (Internet Control Message Protocol)

Trong một hệ thống mạng, các nút mạng cần phải biết tình trạng các nút khác trong mạng, các gói dữ liệu được gửi đi thành công hay thất bại,… ICMP là giao thức điều khiển tại tầng IP, được sử dụng để trao đổi các thông tin điều khiển luồng dữ liệu, các thông báo lỗi, và các thông tin khác của họ giao thức TCP/IP. Giao thức ICMP có các chức năng chính như sau:

- Kiểm soát lưu lượng: khi các gói dữ liệu được gửi đến quá nhanh, thiết bị nhận hoặc thiết bị định tuyến sẽ gửi một thông điệp ICMP đến đối tượng gửi để yêu cầu tạm thời dừng việc gửi dữ liệu.

- Thông báo lỗi: một thông báo lỗi sẽ được gửi đi từ hệ thống trong trường hợp gói dữ liệu không gửi được đến địa chỉ nhận.

- Tái định tuyến: bộ định tuyến sẽ gửi một thông điệp ICMP cho máy trạm thông báo việc sử dụng một bộ định tuyến khác. Trường hợp này chỉ xảy ra khi máy trạm cùng một mạng với hai bộ định tuyến.

- Kiểm tra trạng thái nút mạng: một nút mạng có thể gửi một thông điệp đến một nút mạng khác để kiểm tra tình trạng (có đang hoạt động hay không?) của nút mạng đó. Giao thức ICMP được chia làm hai nhóm thông điệp:

- Truy vấn: hỗ trợ trong việc xác định thông tin từ một đối tượng mạng.

- Thông điệp yêu cầu và phản hồi (Echo Request và Echo Reply)

- Thông điệp yêu cầu và phản hồi nhãn thời gian (TimeStamp Request và TimeStamp Reply)

- Thông điệp yêu cầu và phản hồi mặt nạ địa chỉ (Address Mask Request và Address Mask Reply)

- Thông điệp yêu cầu định tuyến và quảng bá định tuyến (Router Solicitation và

```ios
Router Advertising)
```

- Thông báo lỗi: hỗ trợ xác định lỗi phát sinh khi xử lý gói IP.

- Không thể gởi đến địa chỉ nhận (Destination Unreachable).

- Ngừng hoặc giảm tốc độ gửi (Source Quench)

- Chuyển hướng (Redirection)

- Quá thời gian quy định (Time Exceeded)

> *Hình 1.10. Giao thức ICMP*

#### d) Giao thức ARP (Address Resolution Protocol)

Mỗi một đối tượng khi tham gia vào hệ thống mạng đều được cấp phát một địa chỉ quy ước như: IP và địa chỉ này có thể thay đổi được. Địa chỉ này được sử dụng để cho việc tìm ra các kết nối giữa các hệ thống mạng được dễ dàng và đơn giản hơn. Ngoài ra, mỗi một nút mạng trong hệ thống đều có một card mạng và mỗi card mạng đều có một địa chỉ MAC cố định và duy nhất. Các card mạng nối kết với nhau theo địa chỉ MAC này. Vì vậy, giao thức ARP được sử dụng để chuyển đổi qua lại giữa các dạng địa chỉ này. Trong một hệ thống mạng cục bộ, khi một đối tượng gửi (giả sử gọi là A) cần truyền dữ liệu cho một đối tượng nhận (giả sử gọi là B) mà chỉ biết được địa chỉ IP của đối tượng nhận, quá trình truyền nhận sẽ được thực hiện như sau:

- A sẽ thông qua bảng ARP Cache để tìm kiếm địa chỉ MAC của B dựa vào IP của B.

- Nếu không tìm thấy, A sẽ gửi một gói tin ARP Broadcast bao gồm địa chỉ MAC của A và địa chỉ IP của B cho toàn mạng.

- Khi B nhận được gói tin này, B sẽ so sánh địa chỉ IP của mình và IP trong gói tin.

- Nếu địa chỉ IP trong gói tin trùng khớp với địa chỉ IP của B thì B sẽ gửi một gói tin (trong đó có chứa địa chỉ MAC của B) phản hồi cho A.

- Khi nhận được gói tín phản hồi từ B, A sẽ tiến hành truyền dữ liệu cho B.

> *Hình 1.11. Giao thức ARP*

#### e) Giao thức RARP (Reverse Address Resolution Protocol)

Giao thức RARP hoạt động ngược lại so với giao thức ARP. Đối tượng gửi đã biết địa chỉ MAC của máy nhận và cần tìm kiếm địa chỉ IP tương ứng của máy đó.

> *Hình 1.12. Giao thức RARP*

#### f) Giao thức IPv4 (Internet Protocol version 4)

IP là một dạng giao thức không kết nối và là một trong những giao thức quan trọng nhất của họ giao thức TCP/IP. Chức năng chính của IP là khả năng kết nối các mạng con thành liên mạng để truyền dữ liệu, thực hiện việc định địa chỉ và định tuyến. Trước khi dữ liệu được chuyển xuống tầng dưới, các thông tin điều khiển (IP Header) sẽ được thêm vào đầu mỗi gói tin. Đơn vị thông tin IP truyền đi được gọi là Datagram, khi thông tin này được truyền trên mạng thì được gọi là gói.

> *Hình 1.13. Cấu trúc gói tin IP*

Trong đó:

- Version: xác định phiên bản của giao thức đang được sử dụng.

- IHL - IP Header Length: xác định chiều dài của tiêu đề của gói tin, tính theo đơn vị từ (32 bit).

- Type of Service: mô tả thông tin của dịch vụ và độ ưu tiên của của gói tin IP.

- Total Length: tổng chiều dài của một gói tin IP.

- Identification: dùng để định danh cho một gói tin IP.

- Flags: dùng để xác định sự phân đoạn của gói tin.

- Fragement Offset: chỉ định vị trí của phân đoạn trong gói tin gốc.

- Time-to-live: thời gian sống của một gói tin. Khi bộ đếm trở về 0 gói tin sẽ bị xóa.

- Protocol: chỉ định giao thức được sử dụng (TCP hoặc UDP).

- Header checksum: mã kiểm tra lỗi.

- Source address: địa chỉ của đối tượng nguồn.

- Destination address: địa chỉ của đối tượng đích.

- Option: tùy chọn trong hỗ trợ trong một số vấn đề như bảo mật,…

- Data: chứa dữ liệu.

Mỗi một trạm (Host) được gán một địa chỉ duy nhất gọi là địa chỉ IP. Mỗi địa chỉ IP có độ dài 32 bit được phân thành 4 byte và phân cách nhau bởi dấu chấm (.). Loại địa chỉ này gọi là địa chỉ IPv4. Địa chỉ IPv4 có thể được biểu diễn dưới dạng nhị phân, thập phân, thập lục phân,… trong đó phổ biến nhất là biểu diễn dưới dạng thập phân. Giá trị hợp lệ của mỗi byte nằm trong khoảng từ 0-255.

> *Hình 1.14. Ví dụ về cấu trúc địa chỉ IPv4*

Địa chỉ IPv4 được chia làm hai phần chính: phần dùng để định danh mạng (Network ID) và phần dùng để định danh máy (Host ID). Phần định danh mạng dùng để xác định một mạng, phần định danh máy dùng để xác định một máy trong một mạng.

> *Hình 1.15. Phân lớp địa chỉ IP*

Địa chỉ IPv4 được chia thành 5 lớp và được ký hiệu lần lượt là: A, B, C, D, E với cấu trúc mỗi lớp được xác định rõ ràng.

- Lớp A có thể định danh tối đa 126 mạng con và số lượng máy trên mạng là trên dưới 16 triệu máy cho mỗi mạng. Lớp này thường được dùng cho các mạng có số máy trạm cực lớn.

- Lớp B có thể định danh tối đa 16,384 mạng con và tối đa 65,535 máy trên mỗi mạng con.

- Lớp C cho phép định danh 2,097,152 mạng con và có tối đa 254 máy trên mỗi mạng con.

- Lớp D được dùng để gửi các gói tin IP đến một nhóm các máy trên một mạng. Tất cả các máy có trường đầu tiên lớn hơn 223 đều thuộc lớp D.

- Lớp E là lớp dành cho tương lai.

| Lớp | Byte đầu tiên | Số lượng mạng | Số lượng máy trên<br>mạng |
| --- | --- | --- | --- |
| A | 1 - 127 | 126 | 16,777,214 |
| B | 128 - 191 | 16,384 | 65,535 |
| C | 192 - 223 | 2,097,152 | 254 |

Ngoài những địa chỉ IP nói trên, còn một số địa chỉ IP đặc biệt như sau:

- Địa chỉ mạng: là những địa chỉ IP mà có giá trị phần định danh máy là 0. Ví dụ như:

10.0.0.0, 172.16.0.0, 192.168.1.0

- Địa chỉ quảng bá: là những địa chỉ IP có giá trị phần định danh máy là 1. Ví dụ:

10.255.255.255, 172.16.255.255, 192.168.1.255. Địa chỉ này được sử dụng để gửi thông điệp đến tất cả các máy trong mạng.

- Địa chỉ 127.0.0.0 được sử dụng cục bộ trong một máy tính. Thông thường máy tính có địa chỉ cục bộ là 127.0.0.1, địa chỉ này được sử dụng để kiểm tra sự hoạt động của giao thức IP trên máy tính đó.

- Các địa chỉ dành cho hệ thống mạng cục bộ (không kết nối trực tiếp với Internet):

- Lớp A: 10.0.0.0

- Lớp B: 172.16.0.0 - 172.32.0.0

- Lớp C: 192.168.0.0

**i. Mạng con**

Một mạng con (Subnet) là một phần của mạng. Từ một mạng, tiến hành phân tách thành các mạng con bằng cách sử dụng một hoặc nhiều bộ vạch đường. Khi chia nhỏ một mạng thành các mạng con sẽ tạo ra một ID duy nhất cho mỗi mạng con được sinh ra từ Network ID chính. Những đặc điểm chính của việc phân chia mạng con:

- Sử dụng duy nhất một lớp mạng cho nhiều địa điểm vật lý.

- Giảm thiểu việc nghẽn mạng bằng cách phân chia lưu lượng và tránh tình trạng gửi quảng bá trên mỗi phân đoạn

- Quản lý mạng đơn giản hơn, dễ kiểm tra và xác định nguyên nhân khi có sự cố mạng xảy ra.

- Tránh lãng phí địa chỉ IP.

**ii. Mặt nạ mạng con**

Mặt nạ mạng con có thể được sử dụng để phân chia một mạng thành nhiều mạng con. Một mặt nạ mạng con (Subnet Mask) quy định cụ thể phần nào của địa chỉ IPv4 là Network ID (gồm n bit có giá trị là 1) và phần nào là Host ID (gồm m bit có giá trị là 0). Một mặt nạ mạng con có 4 byte tương tự như một địa chỉ IPv4. Trước khi định nghĩa một mặt nạ mạng con, cần phải ước lượng số phân đoạn cần có và số lượng máy cho mỗi phân đoạn được yêu cầu. Việc này giúp cho việc sử dụng số bit thích hợp cho mặt nạ mạng con. Các mặt nạ mạng con mặc định dành cho mỗi lớp được thể hiện như sau:

| Lớp | Mặt nạ mạng con mặc định |
| --- | --- |
| A | 255.0.0.0 |
| B | 255.255.0.0 |
| C | 255.255.255.0 |

> *Bảng 1.1. Các lớp mặc nạ con mặc định*

Trong thực tế, để dễ quản lý hệ thống mạng, một mạng lớn trong các lớp (A, B, C) sẽ được chia thành các mạng con nhỏ hơn. Quá trình này được thực hiện bằng cách lấy một số bit ở phần định danh máy để sử dụng cho việc đánh địa chỉ mạng. Tùy vào người quản trị (số lượng subnet và số lượng máy trong mỗi subnet) mà số lượng bit lấy ở phần định danh máy sẽ nhiều ít khác nhau. CIDR (Classless Inter-Domain Routing) biểu diễn số bit mạng bằng dấu gạch chéo, ví dụ /24 tương ứng subnet mask 255.255.255.0. Hai thiết bị chỉ trao đổi trực tiếp ở lớp 2 khi địa chỉ của chúng thuộc cùng một subnet; nếu khác subnet, chúng gửi gói đến default gateway.

| CIDR | Subnet mask | Tổng địa chỉ | Địa chỉ thiết bị thường |
| --- | --- | --- | --- |
|  |  |  | dùng |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

> *Bảng 1.2. Một số prefix IPv4 thường gặp*

#### g) Giao thức IPv6 (Internet Protocol version 6)

Do địa chỉ IPv4 chỉ dùng 32 bit để lập địa chỉ nên không gian địa chỉ IPv4 chỉ có thể chứa 232 địa chỉ. Với sự bùng nổ của của công nghệ thông minh, Internet và Internet of Thing (IoT) đã dẫn đến tính trạng cạn kiệt địa chỉ IPv4. Từ tình trạng cạn kiệt không gian địa chỉ IPv4, nên cần có một hệ thống giao thức khác thay thế. Đó là nguyên nhân ra đời của IPv6. IPv6 không những giải quyết được vấn đề cạn kiệt không gian địa chỉ của IPv4 mà còn chỉ ra nhiều hạn chế của IPv4. Một số tính năng của IPv6 gồm:

- Không gian địa chỉ lớn: IPv6 sử dụng 128 bit để lập địa chỉ IP, vì vậy IPv6 cung cấp một không gian địa chỉ lớn hơn rất nhiều lần so với IPv4.

- Khả năng định tuyến hiệu quả hơn: IPv6 làm giảm kích thước của bảng định tuyến giúp cho làm giảm số lượng đường đi phải xử lý. Điều đó giúp cho cải thiện hiệu quả vạch đường.

- Xử lý các gói tin hiệu quả hơn: IPv6 được đơn giản hóa tiêu đề của các gói tin giúp cho việc xử lý được hiệu quả hơn. So với IPv4, IPv6 không có chứa các mã kiểm tra lỗi mức IP, vì vậy việc kiểm tra lỗi là không cần thiết tại mỗi nút định tuyến.

> *Hình 1.16. Tiêu đề của gói tin IPv6*

- Hỗ trợ chuyển giao gói tin theo độ ưu tiên: trong tiêu đề gói tin được bổ sung thêm trường nhãn để cung cấp và chuyển giao gói tin theo độ ưu tiên.

- Đơn giản hóa việc cấu hình mạng: hỗ trợ cấp phát địa chỉ IPv6 động cho các máy trạm với dịch vụ DHCPv6.

> *Hình 1.17. Đơn giản hóa cấu hình với IPv6*

- Tính năng bảo mật được xây dựng sẵn: IPv6 hỗ trợ bảo mật với IPSec giúp mã hóa dữ liệu trước khi truyền.

> *Hình 1.18. Cơ chế bảo mật trong IPv6*

**i. Cấu trúc địa chỉ IPv6**

IPv6 sử dụng 128 bit nên có không gian địa chỉ lớn hơn rất nhiều lần so với 32 bit trong IPv4. IPv6 sử dụng 64 bit là Network ID và 64 bit còn lại làm Host ID. IPv6 được biểu diễn dưới dạng thập lục phân với dấu 2 chấm (:) được sử dụng để phân cách mỗi bộ bốn chữ số. Mỗi chữ số thập lục phân biểu diễn cho 4 bit.

> *Hình 1.19. Biểu diễn địa chỉ IPv6*

Trong địa chỉ IPv6, một nhóm liên tiếp các số 0 có thể được viết rút gọn bằng dấu "::". Trong một địa chỉ, chỉ được áp dụng quy tắc này một lần duy nhất Ví dụ: Cho trước địa chỉ IPv6 như sau: 2001:0DB8:AC10:FE01:0000:0000:0000:0000

- Viết rút gọn: 2001:0DB8:AC10:FE01:0:0:0:0

- Hoặc có thể viết: 2001:0DB8:AC10:FE01::

**ii. Các loại địa chỉ IPv6**

Địa chỉ IPv6 được phân chia thành các loại sau:

- Địa chỉ Unicast: được sử dụng để phân biệt các host trên mạng và được phân loại dựa vào phạm vi. Một phạm vi có nghĩa là một vùng ứng dụng.

- Global: là dãy IP được cấp phát và sử dụng trên Internet. Địa chỉ này giống như địa chỉ public của của IPv4. Tất cả địa chỉ IP của dãy này đều bắt đầu bằng 3 bit:

001. Dãy này bao gồm các địa chỉ từ: 2000:: - 3FFF:: và được ký hiệu là:

2000::/3.

> *Hình 1.20. Định dạng của Global Unicast*

- Link local: là địa chỉ IP được sử dụng cục bộ trên một đường liên kết. Các gói tin với địa chỉ này không thể truyền đi qua lại giữa các interface. Vì vậy các địa chỉ loại này có thể được trùng nhau với điều kiện là khác liên kết. Địa chỉ Link-local bao gồm dãy FE80::/10.

> *Hình 1.21. Định dạng của Link local*

- Unique - Local: tương đương với dãy IP private trong không gian địa chỉ IPv4. Địa chỉ này chỉ được sử dụng trong nội bộ một đơn vị tổ chức. Địa chỉ này bao gồm toàn bộ dãy: FC00::/7.

- Địa chỉ Multicast: bao gồm toàn bộ dãy: FF00::/8. Một địa chỉ Multicast có byte đầu tiên luôn luôn là FF. Địa chỉ multicast được sử dụng để gán cho một nhóm các nút mạng. Khi một nút truyền dữ liệu thì chỉ có những nút nằm trong nhóm multicast mới nhận được dữ liệu.

- Địa chỉ Anycast: đây là dạng địa chỉ mới, chỉ có trong IPv6. Thay vì gửi gói tin đến mọi nút mạng, thì anycast sẽ gửi gói tin đến nút gần nhất (tính theo quy trình định tuyến) trong nhóm.

## 1.3. Phương pháp phân hoạch nhánh mạng con

Ngày nay, số lượng các máy tính truy cập vào mạng đang ngày càng gia tăng. Ngoài ra, để tăng cường khả năng an toàn – an ninh và dễ dàng quản lý hệ thống thì một phương pháp đơn giản là chia hệ thống mạng thành nhiều nhánh mạng con bằng cách chia nhỏ địa chỉ IP. Phương pháp phân hoạch nhánh mạng con dựa trên việc chia nhỏ địa chỉ IP về cơ bản có hai cách: classfull và VLSM.

### 1.3.1. Phương pháp classfull

Quy tắc của phương pháp này được thể hiện như sau:

- Tìm n với giá trị thỏa mãn điều kiện:

```text
2n ≥ số nhánh mạng con (Với n là số bit mượn để chia IP)
```

- Tính Subnet Mask mới theo công thức:

```text
Subnet Mask mới = Subnet Mask mặc định của lớp IP + số bit mượn
```

- Tính IP cho nhánh mạng tiếp theo bằng cách sử dụng bước nhảy: 2k. Trong đó, m là số bit còn lại sau khi đã mượn và được tính theo công thức:

```text
k = 32 - số bit Net ID mới
```

- Tính số host trên mỗi mạng con theo công thức (2x - 2). Trong đó, x được tính theo công thức:

```text
x = 32 - số bit Net ID mới
```

**Ví dụ 3.1:** Giả sử, cần phân chia địa chỉ IP: 192.168.1.0/24 thành 5 nhánh mạng con. Các bước chúng ta cần thực hiện như sau:

**Bước 1.** Tính n, ta có 2n ≥ 5 → n = 3

**Bước 2.** Tính Subnet mask mới:

```text
Subnet mask mặc định: 111111111.111111111.11111111.00000000
Số bit mượn: 3
Subnet mask mới = 11111111.11111111.11111111.11100000
→ 255.255.255.224
Địa chỉ IP mới: 192.168.1.0/27
```

**Bước 3.** Tính IP cho các nhánh mạng tiếp theo

```text
k= 32 - 27 = 5 → 25 = 32
```

**Bước 4.** Từ giá trị bước nhảy, ta tính ra được dãy IP cho các nhánh mạng con

**như sau:**

- Nhánh 1:

- IP: 192.168.1.0

- Subnet mask: 255.255.255.224

- Nhánh 2:

- IP: 192.168.1.32

- Subnet mask: 255.255.255.224

- Nhánh 3:

- IP: 192.168.1.64

- Subnet mask: 255.255.255.224

- Nhánh 4:

- IP: 192.168.1.96

- Subnet mask: 255.255.255.224

- Nhánh 5:

- IP 192.168.1.128

- Subnet mask: 255.255.255.224

**Bước 5.** Tính số host trên mỗi nhánh mạng con (Không tính IP đầu và IP cuối

**dãy):**

```text
x = 32 - 27 = 5
25 - 2 = 30
→ Số máy trên mỗi nhánh mạng con là: 30
```

### 1.3.2. Phương pháp VLSM

Quy tắc của phương pháp này được thể hiện như sau:

- Giả sử gọi X là địa chỉ IP ban đầu.

- Sắp xếp số host cho mỗi nhánh mạng theo thứ tự giảm dần

- Phân hoạch IP cho từng nhánh mạng, các bước được thực hiện như sau:

- Thực hiện việc chia X cho nhánh mạng đầu tiên.

- Tìm n (n là số bit làm host) với giá trị thỏa mãn điều kiện:

```text
2n - 2 ≥ số host của nhánh đang xét
```

- Tính số bit mượn theo công thức sau:

```text
Số bit mượn = 32 - số bit thuộc Net ID đã cho - số bit làm host
```

- Tính Subnet Mask mới theo công thức:

```text
Subnet Mask mới = Subnet Mask mặc định của lớp IP + số bit mượn
```

- Thực hiện lặp lại để tính cho các nhánh mạng còn lại

**Ví dụ 3.2:** Giả sử, ta có địa chỉ IP ban đầu như sau: 172.18.0.0/16. Ta cần chia nhanh mạng cho như sau:

- Nhánh 1: 320 host

- Nhánh 2: 115 host

- Nhánh 3: 58 host

- Nhánh 4: 30 host

- Nhánh 5: 2 host

**Bước 1.** Sắp xếp thứ tự các nhánh theo chiều giảm dần dựa trên số lượng host

**(Trong ví dụ này đã được sắp xếp trước)**

**Bước 2.** Tính cho nhánh 1

- Tính n (số bit làm host) theo công thức:

```text
2n - 2 ≥ 320 → n = 9
```

- Tính số bit mượn:

```text
Số bit mượn = 32 - 16 - 9 = 7
```

- Tính Subnet mask mới:

```text
Subnet mask mặc định: 111111111.111111111.00000000.00000000
Số bit mượn: 7
Subnet mask mới = 11111111.11111111.11111110.00000000
→ 255.255.254.0
```

- Kết quả thu được:

- IP: 172.18.00000000.00000000 (172.18.0.0/23)

- Dãy IP gán cho host:

- 172.18.00000000.00000001(172.18.0.1/23)

- 172.18.00000000.00000010 (172.18.0.2/23) o….

- 172.18.00000001.11111110 (172.18.1.254/23)

- Broadcast: 172.18.00000001.11111111 (172.18.1.255/23)

**Bước 3.** Tính cho nhánh 2

- Tính n (số bit làm host) theo công thức:

```text
2n - 2 ≥ 115 → n = 7
```

- Tính số bit mượn:

```text
Số bit mượn = 32 - 16 - 7 = 9
```

- Tính Subnet mask mới:

```text
Subnet mask mặc định: 111111111.111111111.00000000.00000000
Số bit mượn: 9
Subnet mask mới = 11111111.11111111.11111111.10000000
→ 255.255.255.128
```

- Kết quả thu được:

- IP: 172.18.00000010.00000000 (172.18.2.0/25)

- Dãy IP gán cho host:

- 172.18.00000010.00000001(172.18.2.1/25)

- 172.18.00000010.00000010 (172.18.2.2/25) o….

- 172.18.00000010.01111110 (172.18.2.126/25)

- Broadcast: 172.18.00000010.01111111 (172.18.2.127/25)

**Bước 4.** Tính cho nhánh 3

- Tính n (số bit làm host) theo công thức:

```text
2n - 2 ≥ 58 → n = 6
```

- Tính số bit mượn:

```text
Số bit mượn = 32 - 16 - 6 = 10
```

- Tính Subnet mask mới:

```text
Subnet mask mặc định: 111111111.111111111.00000000.00000000
Số bit mượn: 10
Subnet mask mới = 11111111.11111111.11111111.11000000
→ 255.255.255.192
```

- Kết quả thu được:

- IP: 172.18.00000010.10000000 (172.18.2.128/26)

- Dãy IP gán cho host:

- 172.18.00000010.10000001(172.18.2.129/26)

- 172.18.00000010.10000010 (172.18.2.130/26) o….

- 172.18.00000010.10111110 (172.18.2.190/26)

- Broadcast: 172.18.00000010.10111111 (172.18.2.191/26)

**Bước 5.** Tính cho nhánh 4

- Tính n (số bit làm host) theo công thức:

```text
2n - 2 ≥ 30 → n = 5
```

- Tính số bit mượn:

```text
Số bit mượn = 32 - 16 - 5 = 11
```

- Tính Subnet mask mới:

```text
Subnet mask mặc định: 111111111.111111111.00000000.00000000
Số bit mượn: 11
Subnet mask mới = 11111111.11111111.11111111.11100000
→ 255.255.255.224
```

- Kết quả thu được:

- IP: 172.18.00000010.11000000 (172.18.2.192/27)

- Dãy IP gán cho host:

- 172.18.00000010.11000001(172.18.2.193/27)

- 172.18.00000010.11000010 (172.18.2.194/27) o….

- 172.18.00000010.11011110 (172.18.2.222/27)

- Broadcast: 172.18.00000010.11011111 (172.18.2.223/27)

**Bước 6.** Tính cho nhánh 5

- Tính n (số bit làm host) theo công thức:

```text
2n - 2 ≥ 2 → n = 2
```

- Tính số bit mượn:

```text
Số bit mượn = 32 - 16 - 2 = 14
```

- Tính Subnet mask mới:

```text
Subnet mask mặc định: 111111111.111111111.00000000.00000000
Số bit mượn: 14
Subnet mask mới = 11111111.11111111.11111111.11111100
→ 255.255.255.252
```

- Kết quả thu được:

- IP: 172.18.00000010.11100000 (172.18.2.224/30)

- Dãy IP gán cho host:

- 172.18.00000010.11100001(172.18.2.225/30)

- 172.18.00000010.11100010 (172.18.2.226/30)

- Broadcast: 172.18.00000010.11100011 (172.18.2.227/30)

**Bước 7.** Tính cho nhánh mạng 6

- Tính n (số bit làm host) theo công thức:

```text
2n - 2 ≥ 2 → n = 2
```

- Tính số bit mượn:

```text
Số bit mượn = 32 - 16 - 2 = 14
```

- Tính Subnet mask mới:

```text
Subnet mask mặc định: 111111111.111111111.00000000.00000000
Số bit mượn: 14
Subnet mask mới = 11111111.11111111.11111111.11111100
→ 255.255.255.252
```

- Kết quả thu được:

- IP: 172.18.00000010.11100100 (172.18.2.228/30)

- Dãy IP gán cho host:

- 172.18.00000010.11100101(172.18.2.229/30)

- 172.18.00000010.11100110 (172.18.2.230/30)

- Broadcast: 172.18.00000010.11100111 (172.18.2.231/30)

## 1.4. Kỹ thuật NAT (Static NAT, Dynamic NAT, PAT) và ứng dụng thực

### 1.4.1. Kỹ thuật NAT

NAT (Network Address Translation – chuyển đổi địa chỉ mạng) là kỹ thuật thay đổi thông tin địa chỉ IP trong phần tiêu đề của gói tin khi lưu lượng đi qua thiết bị biên, chẳng hạn như router hoặc firewall. NAT thường được sử dụng để kết nối mạng nội bộ sử dụng địa chỉ IP riêng với mạng bên ngoài. Các hình thức NAT phổ biến gồm:

- Static NAT: Thiết lập ánh xạ cố định theo tỷ lệ 1:1 giữa một địa chỉ IP nội bộ và một địa chỉ IP bên ngoài. Hình thức này phù hợp với máy chủ nội bộ cần được truy cập từ Internet thông qua một địa chỉ công khai ổn định.

- Dynamic NAT: Tự động lựa chọn địa chỉ IP bên ngoài từ một nhóm địa chỉ được cấu hình sẵn (NAT pool) để ánh xạ cho thiết bị nội bộ khi phát sinh kết nối. Ánh xạ thường chỉ tồn tại trong thời gian phiên giao tiếp hoạt động.

- PAT (Port Address Translation), hay NAT Overload: Cho phép nhiều thiết bị trong mạng nội bộ cùng chia sẻ một hoặc một số địa chỉ IP bên ngoài. Thiết bị NAT phân biệt các phiên kết nối dựa trên số hiệu cổng nguồn, qua đó sử dụng hiệu quả địa chỉ IPv4 công cộng và là hình thức được triển khai phổ biến nhất hiện nay.

| Hình thức | Ánh xạ | Tình huống phù hợp | Lưu ý |
| --- | --- | --- | --- |
| Static NAT | Một-một, cố định | Công bố dịch vụ nội bộ có<br>kiểm soát | Cần route và chính sách<br>firewall phù hợp |
| Dynamic NAT | Tạm thời từ pool | Có nhiều địa chỉ công cộng<br>nhưng ít hơn số máy | Có thể hết pool |
| PAT | Nhiều-một hoặc<br>nhiều-ít theo cổng | Người dùng nội bộ truy cập<br>Internet | Không tự động cho phép<br>kết nối từ ngoài vào |

> *Bảng 1.3 So sánh các hình thức dịch địa chỉ*

Sơ đồ dưới đây được dựng từ cùng topology với các tệp Cisco Packet Tracer đi kèm. Ba switch 2960 đại diện ba vùng lớp 2; router 2911 dùng ba cổng vật lý làm gateway cho ba subnet VLSM và cấp DHCP; DNS/Application Server ở mạng Quản trị cung cấp dịch vụ để kiểm thử bằng IP và bằng tên.

> *Hình 1.22. Mô hình Packet Tracer cho IP Plan VLSM, DHCP và DNS*

### 1.4.2. Ứng dụng

NAT được triển khai phổ biến trên router hoặc firewall tại biên mạng nhằm kết nối mạng nội bộ sử dụng địa chỉ IP riêng với Internet hoặc các mạng bên ngoài. Một số ứng dụng tiêu biểu gồm:

1. Chia sẻ kết nối Internet PAT cho phép nhiều máy tính, điện thoại, camera và thiết bị IoT trong cùng một mạng sử dụng chung một địa chỉ IP công cộng để truy cập Internet. Thiết bị NAT sử dụng số hiệu cổng để nhận diện từng phiên kết nối và chuyển dữ liệu phản hồi về đúng thiết bị nội bộ. Ví dụ: Các thiết bị trong mạng 192.168.1.0/24 cùng truy cập Internet thông qua địa chỉ công cộng 203.0.113.10.

2. Tiết kiệm địa chỉ IPv4 công cộng Thay vì cấp một địa chỉ IP công cộng cho từng thiết bị, tổ chức có thể sử dụng địa chỉ IP riêng trong mạng nội bộ và chỉ cần một hoặc một số địa chỉ công cộng tại thiết bị biên. Đây là một trong những giải pháp quan trọng giúp kéo dài thời gian sử dụng IPv4 trong điều kiện nguồn địa chỉ công cộng ngày càng hạn chế.

3. Công bố máy chủ nội bộ ra Internet Static NAT thiết lập ánh xạ cố định giữa địa chỉ IP riêng của máy chủ nội bộ và một địa chỉ IP công cộng. Nhờ đó, người dùng bên ngoài có thể truy cập máy chủ thông qua một địa chỉ ổn định. Ví dụ: Máy chủ web nội bộ có địa chỉ 192.168.1.10 được ánh xạ với địa chỉ công cộng 203.0.113.20.

4. Công bố từng dịch vụ bằng chuyển tiếp cổng Khi tổ chức không có nhiều địa chỉ IP công cộng, PAT có thể chuyển tiếp từng cổng trên địa chỉ công cộng đến các dịch vụ khác nhau trong mạng nội bộ. Ví dụ:

- Cổng 80 và 443 được chuyển đến máy chủ web.

- Cổng 25 được chuyển đến máy chủ thư điện tử.

- Một cổng được cấu hình riêng có thể chuyển đến hệ thống camera, máy chủ VPN hoặc ứng dụng nội bộ.

5. Cấp phát địa chỉ công cộng theo nhu cầu Dynamic NAT sử dụng một nhóm địa chỉ IP công cộng được cấu hình sẵn. Khi thiết bị nội bộ phát sinh kết nối, router lựa chọn một địa chỉ còn trống trong nhóm để tạo ánh xạ tạm thời. Khi phiên kết thúc, địa chỉ đó được trả lại nhóm để cấp cho thiết bị khác. Hình thức này phù hợp khi tổ chức có nhiều thiết bị nội bộ nhưng chỉ một số thiết bị cần truy cập mạng bên ngoài tại cùng một thời điểm.

6. Che giấu cấu trúc địa chỉ mạng nội bộ NAT làm cho các thiết bị bên ngoài chỉ nhìn thấy địa chỉ IP công cộng của router hoặc firewall, thay vì địa chỉ IP riêng của từng thiết bị. Điều này giúp hạn chế việc công khai sơ đồ địa chỉ nội bộ. Tuy nhiên, NAT không thay thế tường lửa. Việc kiểm soát truy cập, lọc lưu lượng và ngăn chặn tấn công vẫn cần được thực hiện bằng firewall và các cơ chế bảo mật chuyên dụng.

7. Hỗ trợ kết nối các mạng có địa chỉ trùng lặp Khi hai doanh nghiệp sáp nhập hoặc hai chi nhánh thiết lập kết nối VPN nhưng cùng sử dụng một dải địa chỉ IP riêng, NAT có thể chuyển đổi một trong các dải địa chỉ sang dải trung gian để tránh xung đột định tuyến. Ví dụ: Hai mạng đều sử dụng 192.168.1.0/24; một phía có thể được biểu diễn thành một dải địa chỉ khác khi truyền qua VPN.

8. Hỗ trợ thay đổi nhà cung cấp dịch vụ Internet Do hệ thống nội bộ sử dụng địa chỉ IP riêng, khi thay đổi nhà cung cấp Internet, tổ chức chủ yếu chỉ cần điều chỉnh địa chỉ và quy tắc NAT trên thiết bị biên. Các máy trạm và máy chủ nội bộ thường không phải thay đổi địa chỉ IP, giúp giảm thời gian cấu hình lại hệ thống.

## 1.5. Các giao thức dịch vụ nền tảng

### 1.5.1. ARP và ICMP

ARP (Address Resolution Protocol) ánh xạ địa chỉ IPv4 sang địa chỉ MAC trong cùng broadcast domain. Thiết bị phát ARP Request dạng broadcast và nhận ARP Reply dạng unicast. ARP không tìm MAC của máy ở mạng xa; máy trạm chỉ tìm MAC của default gateway. Bảng ARP được lưu tạm và có thể xem bằng arp -a trên Windows hoặc ip neigh trên Linux. ICMP (Internet Control Message Protocol) mang thông báo điều khiển và lỗi. Ping thường sử dụng Echo Request/Echo Reply để kiểm tra khả năng tiếp cận; traceroute/tracert dựa vào việc TTL giảm về 0 để nhận phản hồi từ từng hop. Ping thất bại không luôn đồng nghĩa đường truyền hỏng vì firewall có thể chặn ICMP. Ngược lại, ping thành công chỉ chứng minh đường IP và ICMP hoạt động, không bảo đảm dịch vụ ứng dụng đang sẵn sàng.

### 1.5.2. DHCP

DHCP (Dynamic Host Configuration Protocol) tự động cấp địa chỉ IP và các tham số như subnet mask, default gateway, DNS server và thời hạn thuê. Trao đổi ban đầu thường được mô tả bằng DORA: Discover, Offer, Request, Acknowledge. Vì client chưa có địa chỉ, các bản tin đầu có thể dùng broadcast; nếu DHCP server ở subnet khác, router hoặc switch lớp 3 phải chuyển tiếp bằng DHCP relay.

- Scope hoặc pool phải đúng subnet và không bao gồm địa chỉ đã dùng tĩnh.

- Excluded address dành cho gateway, thiết bị mạng, máy in hoặc server không được cấp động.

- Reservation gắn địa chỉ cố định với định danh của thiết bị, thường là MAC address hoặc client identifier.

- Lease quá ngắn làm tăng lưu lượng gia hạn; lease quá dài làm chậm thu hồi địa chỉ trong mạng có người dùng thay đổi nhiều.

### 1.5.3. DNS

DNS (Domain Name System) phân giải tên thành địa chỉ và cung cấp nhiều loại bản ghi. Client thường gửi truy vấn đến DNS resolver đã cấu hình. DNS forwarder nhận truy vấn mà nó không trả lời được rồi chuyển đến DNS khác. Khi kiểm tra, cần phân biệt lỗi kết nối đến DNS, lỗi tên không tồn tại, dữ liệu cache cũ và lỗi ứng dụng. Công cụ nslookup hoặc dig giúp chỉ định DNS server và quan sát câu trả lời.

---

[← Mục lục Giáo trình](README.md) | [← Trang chủ Repo](../README.md) | [Chương 02 →](Chuong-02.md)
