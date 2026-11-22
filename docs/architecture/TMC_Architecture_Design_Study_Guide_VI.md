# TMC Attendance & Access Control System

*Hướng dẫn tự học về kiến trúc và thiết kế hệ thống, dựa trên báo cáo Milestone 2 và source code chốt ngày 22/11/2026*

Tài liệu này đi theo một tình huống quen thuộc: nhân viên đến nhà máy, mở mã QR và quét để vào cổng. Từ tình huống đó, ta sẽ lần lượt hiểu yêu cầu của hệ thống, cách backend xử lý, vì sao code được chia thành các module và interface như hiện tại, rồi thử đặt những câu hỏi khó hơn để xem thiết kế có còn hợp lý không.

Bạn nên đọc theo thứ tự trong lần đầu. Những phần sau có dùng lại khái niệm đã giải thích ở phần trước, nhưng sẽ đi sâu hơn thay vì lặp lại định nghĩa. Khi cần ôn, bạn có thể mở thẳng đến từng mục.

**Lộ trình đọc:** [1. Hệ thống và kiến trúc](#1-hiểu-bài-toán-trước-khi-đánh-giá-kiến-trúc) → [2. Một lần quét được xử lý thế nào](#2-đi-theo-một-lần-quét-qr-trong-implementation) → [3. SOLID và design patterns](#3-hiểu-solid-và-design-patterns-từ-code-của-nhóm) → [4. Đánh giá và bảo vệ thiết kế](#4-đánh-giá-thiết-kế-và-tự-bảo-vệ-một-quyết-định).

Bản source được dùng làm mốc là frontend commit `45ad820` và backend commit `60b8d1d`. Báo cáo mô tả cả kiến trúc mong muốn và hướng phát triển; source cho biết những gì đã có tại hai commit này. Kết quả test được nhắc đến là kết quả ghi trong tài liệu của repository, không phải kết quả chạy lại độc lập khi biên soạn hướng dẫn.

## 1. Hiểu bài toán trước khi đánh giá kiến trúc

### 1.1 Bắt đầu từ cổng nhà máy, chưa cần nghĩ đến framework

Hãy tưởng tượng một nhân viên đến nhà máy TMC ở Bình Dương vào đầu ca. Người đó mở mã QR trên ứng dụng; kiosk ở cổng quét mã; nếu đủ điều kiện, hệ thống gửi lệnh để turnstile mở. Cùng lúc, TMC phải lưu được chuyện gì đã xảy ra: ai quét, quét ở đâu, vào lúc nào, kết quả kiểm tra ra sao và bộ điều khiển cổng phản hồi thế nào.

Bản ghi này không chỉ phục vụ màn hình hiển thị tức thời. Sau vài tuần, nhân viên có thể thắc mắc vì sao hệ thống không ghi nhận giờ vào. Bộ phận HR/Payroll cũng cần dữ liệu thô để xử lý chấm công hằng tháng. Theo yêu cầu trong báo cáo, dữ liệu tháng trước phải được bàn giao trước 12 giờ trưa ngày đầu tiên của tháng tiếp theo. Vì vậy, một lần quét QR là một thao tác nhỏ nhưng có hậu quả lâu dài.

Nếu chỉ làm demo, ta có thể đọc chuỗi QR, kiểm tra một điều kiện đơn giản rồi hiện “Access granted”. Nhưng trong thực tế, còn rất nhiều chuyện phải xác định. QR này có đúng do hệ thống phát hành không? Nó đã hết hạn hoặc từng được dùng chưa? Nhân viên còn đang làm việc không? Có thuộc đúng nhà máy của cổng đang quét không? Backend đã lưu kết quả chưa? Turnstile đã xác nhận nhận lệnh hay chưa? Nếu mạng mất ngay sau khi xử lý thành công, gửi lại request có tạo thêm event hay thêm một lệnh mở cổng không?

Những câu hỏi đó dẫn đến hai trách nhiệm cần phân biệt. **Access control** quyết định một lần thử đi qua cổng có được chấp nhận hay không. **Attendance recording** lưu bằng chứng về lần thử đó. Hai việc có liên quan, nhưng không đồng nghĩa với nhau.

Ví dụ, một QR có chữ ký hợp lệ vẫn có thể bị từ chối ở một cổng không đúng nhà máy. Ngược lại, backend có thể chấp thuận quyền vào nhưng turnstile gặp lỗi cơ khí. Khi ấy, *quyết định cho phép truy cập* đã có, nhưng ta chưa thể kết luận *cổng đã mở*. Nếu gộp hai kết quả thành một trạng thái “thành công”, hệ thống sẽ khó giải thích các trường hợp có tranh chấp.

TMC có hai nhà máy: Bình Dương khoảng 800 nhân viên và Long An khoảng 600 nhân viên. Những người sử dụng phần mềm gồm nhân viên, bảo vệ, supervisor, HR staff và administrator. Hệ thống điều khiển turnstile của nhà cung cấp và hệ thống HR/Payroll là những hệ thống bên ngoài. Nhóm không xây dựng phần cứng turnstile, cũng không tính lương thay HR/Payroll. Phần mềm của mình phải giao tiếp với chúng, nhưng không thể mặc định rằng mình kiểm soát được hành vi bên trong của chúng.

Tám use case trong báo cáo có thể được hiểu theo một dòng công việc chung. Nhân viên nhận và hiển thị QR. Người quản trị quản lý tài khoản, credential và gate station. Kiosk xử lý check-in hoặc check-out. Bảo vệ và các vai trò được phép xem event gần đây hoặc tra cứu lịch sử. HR lấy dữ liệu cần thiết. Người quản trị kiểm tra tình trạng hệ thống và các thiết lập liên quan. Một lần quét ở cổng nằm giữa các chức năng này vì nó nối thông tin nhân viên, cấu hình trạm, quyết định truy cập, database và phần cứng.

### 1.2 Từ yêu cầu nghiệp vụ đến các ưu tiên kiến trúc

*Functional requirements* nói hệ thống cần làm được những gì. Ví dụ, phát QR, quản lý cổng, lưu access event hay xuất dữ liệu cho HR. Còn *quality attributes* nói hệ thống phải thực hiện những chức năng đó như thế nào, nhất là khi tải cao hoặc gặp lỗi.

Báo cáo chọn bốn thuộc tính ưu tiên hàng đầu: **Data Integrity, Reliability, Performance và Security**. Bốn thuộc tính hỗ trợ là **Interoperability, Maintainability, Auditability và Recoverability**.

Các thuật ngữ này dễ bị đọc như một danh sách mục tiêu chung chung. Cách hiểu tốt hơn là gắn mỗi thuộc tính với một tình huống ở cổng.

**Data Integrity** nghĩa là dữ liệu phản ánh nhất quán điều đã được hệ thống xử lý. Một request đã commit không nên tự nhiên biến mất khi restart. Hai lần gửi lại cùng một request không được tạo hai event độc lập. QR chỉ dùng một lần không thể bị tiêu thụ thành công hai lần vì hai HTTP request đến đồng thời.

**Reliability** liên quan đến hành vi khi xảy ra lỗi. Khi turnstile timeout, hệ thống có cách ghi nhận trạng thái không chắc chắn thay vì tự ý gửi lệnh mở cổng lần nữa. Khi client mất phản hồi, backend vẫn nhận ra request cũ để không xử lý trùng. Reliability ở đây không có nghĩa là mọi thao tác đều luôn thành công; điều quan trọng là khi thất bại, hệ thống vẫn hành xử có kiểm soát.

**Performance** quan trọng vì công nhân đi qua cổng theo ca, không thể đứng chờ lâu chỉ để biết mình được vào hay bị từ chối. Báo cáo đặt mục tiêu tối đa **2,0 giây** cho tín hiệu mở cổng hoặc kết quả từ chối cuối cùng của gate station, với tải tham chiếu khoảng **800 giao dịch trong 30 phút tại mỗi nhà máy**. Đây là *mục tiêu yêu cầu*, chưa phải kết quả kiểm thử production. Nó cũng không đồng nghĩa với bảo đảm rằng phần cơ khí của cổng chuyển động xong trong hai giây. Đối với truy vấn vận hành thông thường trên dữ liệu ba tháng gần nhất, báo cáo còn có mục tiêu khoảng năm giây.

**Security** phải ngăn mã QR bị giả mạo hoặc lợi dụng. Một chuỗi QR nhìn đúng định dạng chưa đủ. Backend cần xác minh chữ ký, thời hạn, trạng thái của credential và nhân viên, quyền truy cập theo nhà máy, cũng như khả năng QR đã được sử dụng. Ngoài ra, ai được xem dữ liệu chấm công của ai cũng là một vấn đề bảo mật.

Bốn mục tiêu trên có thể kéo thiết kế theo những hướng trái nhau. Chẳng hạn, lưu danh sách request đã xử lý trong RAM có vẻ nhanh và đơn giản, nhưng khi backend restart thì danh sách mất. Gửi lệnh mở cổng trước rồi mới ghi database có thể rút ngắn cảm giác chờ, nhưng nếu database lỗi thì có thể đã mở cổng mà không còn bản ghi phù hợp. Chấp nhận mọi event offline do client tự gửi lên giúp nhập dữ liệu dễ hơn, nhưng lại tạo cơ hội làm giả giờ chấm công.

Vì thế, đánh giá kiến trúc không phải là hỏi “cách nào nhanh nhất?” hoặc “cách nào viết ít code nhất?”. Ta phải biết cách nào thỏa được những yêu cầu quan trọng, và nó đánh đổi điều gì.

Trong bảng so sánh architecture style, nhóm chia **70% trọng số** cho bốn thuộc tính chính, mỗi thuộc tính **17,5%**. Bốn thuộc tính hỗ trợ chiếm **30%**, mỗi thuộc tính **7,5%**. Điểm tổng hợp lần lượt là **Layered Monolith 4,20; Modular Monolith 4,68; Service-Based Architecture 4,23; Microservices 3,80**. Báo cáo còn yêu cầu mỗi thuộc tính chính phải đạt ít nhất 4 điểm theo thang đánh giá đã chọn.

Các con số đó cho biết nhóm ưu tiên điều gì khi lựa chọn, chứ không phải benchmark chứng minh Modular Monolith nhanh hơn mọi kiểu kiến trúc khác. Nếu thay đổi workload, nguồn lực vận hành hoặc mức ưu tiên, bảng đánh giá có thể cho kết quả khác.

### 1.3 Vì sao chọn Modular Monolith?

Trước hết cần hiểu **Monolith** chỉ có nghĩa là phần ứng dụng chính được triển khai thành một đơn vị. Từ đó chưa thể kết luận code bên trong được tổ chức tốt hay xấu. Một monolith vẫn có thể có module rõ ràng và dependency được kiểm soát. Ngược lại, một hệ thống gồm nhiều service vẫn có thể bị coupling nặng nếu các service phụ thuộc lẫn nhau không hợp lý.

Ở **Layered Monolith**, code thường chia theo tầng kỹ thuật như presentation, business logic và data access. Cách này gần gũi, dễ triển khai khi hệ thống nhỏ. Tuy nhiên, khi chức năng ngày càng nhiều, trách nhiệm nghiệp vụ có thể bị phân tán trên các tầng lớn. Một thay đổi trong QR credential đôi khi phải đi xuyên qua các nhóm file dùng chung, và ranh giới sở hữu của từng feature không còn rõ.

**Modular Monolith** vẫn là một ứng dụng được triển khai chung, nhưng bên trong chia theo trách nhiệm nghiệp vụ. Chẳng hạn, quản lý danh tính và QR, quản lý gate station, xử lý access, truy vấn event, xuất dữ liệu và giao tiếp với turnstile có những lý do thay đổi khác nhau. Mỗi phần nên có API và trách nhiệm đủ rõ để không phải can thiệp tùy tiện vào bên trong phần khác.

Điểm có lợi cho TMC là những phần cần phối hợp trong một lần quét vẫn chạy trong cùng backend. Chúng có thể gọi nhau trong process và dùng chung database transaction khi thật sự cần. Ta chưa phải đưa một request qua nhiều network hop chỉ để kiểm tra QR, kiểm tra user rồi ghi event.

Đối với **Service-Based Architecture**, một số chức năng được tách thành service vận hành riêng, thường ở mức hạt lớn hơn Microservices. Việc tách này hữu ích khi một nhóm chức năng có chu kỳ triển khai hoặc tải riêng, nhưng cũng tạo ra thêm chỗ có thể mất kết nối.

Với **Microservices**, các service có thể phát hành phiên bản, mở rộng và sở hữu dữ liệu độc lập hơn. Điều đó rất có giá trị nếu TMC lớn hơn nhiều, có đội vận hành riêng cho các domain, hoặc những phần như reporting và identity cần scale rất khác nhau. Tuy nhiên, hãy thử tách QR validation, access processing và event persistence thành ba service dùng ba database riêng. Một lần quét sẽ không còn nằm trong cùng một PostgreSQL transaction. Khi một service đã ghi thành công còn service khác timeout, nhóm phải xử lý partial failure bằng message, retry, eventual consistency, saga hoặc những cơ chế phối hợp tương đương.

*Eventual consistency* có nghĩa là những phần khác nhau có thể chưa thấy cùng một trạng thái tại cùng một thời điểm, nhưng sẽ tiến đến nhất quán nếu quá trình đồng bộ thành công. Với một số báo cáo tổng hợp, sự chậm trễ ngắn có thể chấp nhận được. Còn với QR chỉ dùng một lần và quyết định mở cổng, ta phải rất thận trọng vì một dữ liệu chưa đồng bộ có thể dẫn đến quyết định sai ngay tại thời điểm quét.

Microservices không phải lựa chọn sai về nguyên tắc. Nó giải quyết các vấn đề khác, nhưng đồng thời làm chi phí phối hợp tăng lên. Ở quy mô hai nhà máy, một nhóm phát triển nhỏ và một workflow cần transaction chặt chẽ, nhóm chọn giữ phần core trong Modular Monolith. Đó là lý do cụ thể, chứ không phải vì monolith “hiện đại” hay “lạc hậu” hơn.

Tất nhiên, Modular Monolith cũng có nhược điểm. Nếu một lỗi nghiêm trọng làm backend dừng, nhiều chức năng có thể bị ảnh hưởng cùng lúc. Các module dùng chung tài nguyên CPU, memory và database; một tác vụ export nặng có thể tranh tài nguyên với request tại cổng. Triển khai và mở rộng instance thường diễn ra cho cả ứng dụng thay vì từng module. Và rủi ro lớn về lâu dài là **module boundary erosion**: code có chia thư mục nhưng mọi phần vẫn đọc sửa model của nhau, khiến ranh giới nghiệp vụ mất ý nghĩa.

Vì vậy, Modular Monolith không chỉ là đặt sáu `@Module` trong NestJS rồi xem như xong. Nó đòi hỏi trách nhiệm rõ ràng, cách gọi qua interface hợp lý, ownership dữ liệu và test bảo vệ những quy tắc quan trọng. Nếu một ngày hệ thống tăng lên nhiều nhà máy hoặc reporting trở thành workload độc lập rất lớn, nhóm có thể xem xét tách riêng phần đó mà chưa cần chia toàn bộ hệ thống thành Microservices.

### 1.4 Logical modules, module trong code và deployment là ba góc nhìn khác nhau

Trong báo cáo có **chín logical modules**, còn source backend có **sáu NestJS modules**. Đây không phải là phép đếm sai. Hai con số đang mô tả kiến trúc ở những mức khác nhau.

Chín trách nhiệm ở mức logical view gồm: **Identity & Credential Management; Gate Management; Access Control; Reporting & Export; Turnstile Adapter; HR/Payroll Adapter; Security & Authorization; Audit & Traceability; System Operations**. Mục đích của sơ đồ này là nói hệ thống cần những nhóm trách nhiệm nào và nên đặt ranh giới ở đâu. Nó không yêu cầu mỗi nhóm phải biến thành một NestJS module hoặc một service triển khai riêng.

Source thực tế có `AuthModule`, `UsersModule`, `UserQRModule`, `GateStationModule`, `AttendanceEventModule` và `TurnstileModule`. Một module trong code có thể đảm nhận vài trách nhiệm logical. Ví dụ, `AttendanceEventModule` chứa việc xử lý scan trực tiếp, tra cứu event, đồng bộ offline và chuẩn bị export cho HR. Security được phân bổ qua guards và providers; audit dựa nhiều vào bản ghi và trạng thái lưu trong database, chứ không nhất thiết có một module tên `AuditModule`.

Đây là lý do kiến trúc phần mềm thường được nhìn qua nhiều **architecture views**:

- *Logical view* trả lời: mỗi trách nhiệm thuộc về ai, phần nào quản lý quy tắc và dữ liệu nào?
- *Runtime hay component-and-connector view* trả lời: khi một request xảy ra, những thành phần nào gọi nhau, dữ liệu và kết quả đi theo đường nào?
- *Deployment hay allocation view* trả lời: ứng dụng, database, kiosk và các hệ thống ngoài chạy ở đâu, kết nối với nhau như thế nào?

Một sơ đồ sáu module không thay thế được deployment diagram. Và hình Render kết nối PostgreSQL cũng chưa giải thích được ai có trách nhiệm kiểm tra QR đã sử dụng hay chưa.

Ở mức tổng quan, luồng triển khai trong code có thể hình dung như sau:

```text
Nhân viên hiển thị QR                Kiosk chạy Flutter
          |                                  |
          +--------- QR presentation ------>|
                                             |
                                             | HTTP scan request
                                             v
                                       NestJS REST API
                                             |
                         +-------------------+-----------------+
                         |                   |                 |
                    UserQR / Gate      AccessScanService    Auth / RBAC
                         |                   |
                         +-------------------+
                                             |
                                       PostgreSQL
                                             |
                                      ITurnstilePort
                                             |
                                    Simulator hiện tại

                 HR export: đọc access events -> mock receipt
```

Frontend cũng có cách tổ chức riêng. UI screen và widget chịu trách nhiệm hiển thị. Riverpod controller/provider quản lý state và tương tác. Repository gửi HTTP request, nhận response rồi chuyển dữ liệu thành model phù hợp. Những interface hẹp như `DynamicQRSource` giúp controller chỉ biết khả năng mà nó cần. Flutter không tự quyết định quyền vào cổng thay backend.

Slide của nhóm mô tả ứng dụng Flutter chạy Android, backend trên Render và PostgreSQL được triển khai riêng. Source Flutter hỗ trợ nhiều nền tảng, còn bằng chứng tích hợp sau đó ghi nhận build Windows thành công. Báo cáo, đặc biệt ADR-006, chưa chốt toàn bộ topology production và High Availability. Nên phân biệt sơ đồ triển khai dự kiến hoặc môi trường đã demo với bằng chứng rằng hệ thống thật đã chạy ổn định ở hai nhà máy. Source code không tự chứng minh được một APK đã được triển khai thực tế hay một cấu hình failover đang hoạt động.

Các công nghệ được chọn có vai trò khá rõ. Flutter giúp phát triển UI nhiều nền tảng và quản lý state theo hướng reactive. NestJS cung cấp module, HTTP controller, guards và dependency injection. Sequelize giúp truy cập PostgreSQL bằng model và transaction. PostgreSQL hỗ trợ transaction, row lock và unique constraint. Chính những khả năng cuối cùng này mới là lý do kiến trúc quan trọng đối với xử lý request trùng và QR dùng một lần. Chỉ nêu tên framework sẽ không giải thích được điều đó.

### 1.5 Tám ADR nên được hiểu như một chuỗi quyết định

**Architecture Decision Record (ADR)** là bản ghi giải thích một quyết định kiến trúc: bối cảnh nào dẫn đến nó, nhóm chọn gì, vì sao chọn và hệ quả ra sao. ADR giúp người đọc sau này hiểu thiết kế hiện tại mà không phải đoán từ các class hoặc Git commit.

| ADR | Nhóm quyết định gì? | Vấn đề mà quyết định hướng đến |
| --- | --- | --- |
| ADR-001 | Dùng Modular Monolith, giữ module boundary rõ ràng | Dễ bảo trì, phối hợp các nghiệp vụ liên quan |
| ADR-002 | QR hợp lệ vẫn phải kiểm tra user và quyền vào đúng gate | Đúng người, đúng cổng, đúng quyền |
| ADR-003 | Dùng Request ID ổn định; commit access decision trước khi dispatch | Toàn vẹn dữ liệu, xử lý retry và side effect |
| ADR-004 | Thiết kế HR export theo batch có danh tính ổn định và trạng thái retry bền vững | Giao dữ liệu cho hệ thống ngoài đáng tin cậy, hiện là mục tiêu thiết kế |
| ADR-005 | Dùng các quy tắc chung cho security, privacy và audit | Tránh các feature kiểm tra quyền không nhất quán |
| ADR-006 | Giữ một core deployment boundary; chưa chốt chi tiết hạ tầng vật lý | Không cam kết sớm một topology chưa đủ bằng chứng |
| ADR-007 | Quy định rõ dynamic QR và replay prevention | Giảm nguy cơ giả mạo hoặc tái sử dụng QR |
| ADR-008 | Tách offline evidence khỏi live gate decision | Đồng bộ lịch sử mà không mở cổng lại ngoài ý muốn |

Các ADR liên kết với nhau. Vì cần dữ liệu nhất quán, nhóm ưu tiên một transactional core. Vì một quyết định truy cập có thể gây tác động vật lý, nhóm tách transaction khỏi controller dispatch. Vì QR có thể bị sao chép, nhóm thêm expiration và single-use check. Vì offline không có thông tin trung tâm tức thời, dữ liệu lịch sử cần một cơ chế tin cậy riêng.

Riêng ADR-004 phải đọc đúng mức độ hoàn thành. Báo cáo định hướng dùng **durable outbox**, batch ID ổn định và cơ chế retry cho HR export, nhưng `HrExportService` hiện trả về kết quả mô phỏng. Quyết định được ghi trong ADR không tự động biến thành tính năng đã hoàn thiện.

Như vậy, kiến trúc đã cho ta một bức tranh tổng thể. Bây giờ hãy theo đúng một lần quét trong code để hiểu các cơ chế kỹ thuật xuất hiện vì lý do gì.

## 2. Đi theo một lần quét QR trong implementation

### 2.1 QR là thông tin để kiểm tra, chưa phải quyết định cho vào cổng

Khi nhân viên đưa QR cho kiosk quét, đó mới là lúc hệ thống nhận được một *credential presentation*, tức một thông tin mà người dùng đưa ra để chứng minh danh tính hoặc quyền liên quan. Kiosk không nên tự kết luận “QR đọc được thì cho vào”. Quyết định cuối cùng phải dựa trên các điều kiện được backend kiểm tra.

Giả sử một nhân viên của nhà máy Bình Dương có QR đúng chữ ký và vẫn còn hạn. Nếu người đó đem mã đến quét ở cổng Long An, QR vẫn có thể là mã thật nhưng yêu cầu vào cổng không hợp lệ. Một ví dụ khác: QR được cấp khi tài khoản còn active, nhưng sau đó nhân viên bị vô hiệu hóa. Việc QR chưa hết hạn không có nghĩa backend phải bỏ qua trạng thái tài khoản hiện tại.

Cần tách hai câu hỏi:

1. **Credential validity:** Mã này có đáng tin, còn hạn, chưa bị dùng lại và có liên hệ với đúng người không?
2. **Access authorization:** Người này, ở thời điểm hiện tại, có được phép đi qua *gate station cụ thể* này không?

Việc xác thực credential là đầu vào cho việc xét quyền truy cập; hai bước không thay thế nhau. Chính sự phân biệt đó giải thích ADR-002 và cách `AccessScanService` phối hợp với các service khác.

Trên Flutter, `GateStationNotifier` chuẩn bị scan request gồm `requestId`, station ID, QR payload và thời điểm ghi nhận ở thiết bị. Nó chuyển request cho `GateStationRepository`, rồi repository dùng Dio gọi backend. Response chứa kết quả quyết định của server cùng thông tin về controller outcome. Kiosk có thể hiện thông báo khác nhau giữa trường hợp “backend cho phép nhưng controller chưa xác nhận” và “controller đã xác nhận mở cổng”. Đây không phải khác biệt chỉ về UI; nó là khác biệt về trạng thái nghiệp vụ.

Ở NestJS, `AttendanceEventController` nhận `POST /api/access/scan` và gọi `AccessScanService`. Service kiểm tra trạm qua `GateStationService`, dùng contract `ScanCredentialValidator` để kiểm tra QR, xét trạng thái nhân viên và nhà máy, rồi ghi nhận kết quả. Controller không cần biết thuật toán xác minh chữ ký; service không cần biết kiosk hiển thị màu gì; validator không quyết định thay toàn bộ access workflow.

Có một điểm chưa hoàn thiện ở ranh giới bảo mật: **endpoint scan trực tiếp hiện không yêu cầu JWT của backend hoặc bằng chứng xác thực riêng cho thiết bị kiosk**. Backend vẫn kiểm tra station ID có tồn tại, có active hay không và credential có hợp lệ hay không. Tuy nhiên, biết một station ID không đồng nghĩa với chứng minh request đến từ kiosk vật lý đáng tin. Nếu đưa vào production, cần bổ sung device authentication, giới hạn credential theo trạm/nhà máy và cơ chế thu hồi, chẳng hạn credential cấp riêng cho thiết bị hoặc mutual TLS. Việc khóa màn hình kiosk ở frontend không thay thế cho kiểm tra danh tính thiết bị ở server.

### 2.2 Vì sao retry lại phức tạp hơn tưởng tượng?

Hãy đặt mình vào vị trí kiosk. Một nhân viên quét QR; backend đã lưu event và xử lý xong. Ngay trước khi response về tới ứng dụng, mạng bị mất. Kiosk chỉ nhìn thấy request thất bại hoặc timeout. Nó không biết backend đã xử lý hay chưa.

Gửi lại request nghe rất hợp lý. Nhưng nếu backend cứ thấy một HTTP request mới là tạo một attendance event mới, một lần quét có thể bị ghi nhận hai lần. Với yêu cầu được cho phép, tình huống xấu hơn là backend gửi thêm lệnh mở cổng. Vấn đề không nằm ở việc HTTP request được gửi nhiều lần; vấn đề nằm ở việc cùng một *logical operation* bị thực hiện lại những tác động đã có.

Đó là lý do cần **idempotency**. Trong workflow này, một request được retry phải cho ra cùng kết quả đã commit, thay vì tạo thêm event hoặc thêm dispatch. Khái niệm này không cấm một nhân viên quét cổng nhiều lần trong ngày. Hai lần quét thật sự phải có hai request identity khác nhau. Chỉ những lần gửi lại cùng một thao tác mới cần dùng chung danh tính.

Backend sử dụng `requestId` ổn định. Ngoài ra, nó tính **payload fingerprint** bằng SHA-256 từ station ID, QR payload và device timestamp. Hai thông tin này giải quyết hai câu hỏi khác nhau:

- `requestId` cho backend biết liệu đã gặp logical request này chưa.
- Fingerprint giúp kiểm tra request mới đến có đúng cùng nội dung như request đã gắn với ID đó không.

Nếu `requestId` đã có và nội dung khớp, backend có thể lấy lại kết quả cũ. Nếu ai đó dùng lại ID đó nhưng thay station, QR hoặc timestamp, backend trả conflict chứ không lặng lẽ nhận nội dung mới là request cũ.

Vì sao không lưu danh sách `requestId` trong một `Set` ở RAM? Vì khi process restart, RAM mất. Nếu triển khai nhiều backend instances, mỗi instance còn có một danh sách riêng. Hai request đến hai instance khác nhau vẫn có thể cùng được xem là “chưa từng xử lý”. Trong source hiện tại, request claim được lưu ở PostgreSQL. Unique constraint và transaction giúp nhiều request cạnh tranh trên cùng ID không tạo ra nhiều claim độc lập đã commit.

Khi xử lý đồng thời, backend dùng cơ chế insert với `ON CONFLICT DO NOTHING` để phân biệt claim mới và claim đã tồn tại. Database trở thành nơi phối hợp chung, thay vì trông chờ hai request phải đến đúng một process.

Nhưng có một điều kiện phía client: **khi retry, phải giữ nguyên `requestId` ban đầu**. Nếu mạng timeout mà ứng dụng tự tạo ID mới rồi gửi lại, backend không thể biết hai ID khác nhau thực chất do cùng một lần quét. `GateStationNotifier` tạo ID mới khi bắt đầu một thao tác `submitScan` mới; còn request đã được giữ trong queue thì mang theo ID cũ khi được gửi lại để reconcile. Vì vậy idempotency không phải một đặc tính chỉ cần backend làm là đủ. Client phải giữ đúng danh tính của logical operation.

Cũng cần phân biệt những loại từ chối. Trạm không tồn tại hoặc không active có thể bị từ chối trước transaction chính ghi access event. Với QR hoàn toàn không nhận diện được là credential của công ty, backend có thể commit request claim dưới trạng thái `REJECTED_NO_EVENT` nhưng không tạo employee attendance event. Với một credential đã nhận diện được nhưng không hợp lệ, hoặc nhân viên không có quyền qua nhà máy này, backend lưu denied access event để phục vụ audit.

Cách làm đó giải quyết một vấn đề về dữ liệu và privacy: phải lưu được những lần từ chối liên quan đến danh tính có thể xác định, nhưng không nên biến mọi chuỗi QR bất kỳ mà người ta đưa vào kiosk thành dữ liệu chấm công của nhân viên.

### 2.3 Database transaction là ranh giới giữ dữ liệu nhất quán

Bây giờ ta đã biết vì sao request cần một danh tính ổn định. Nhưng khi xử lý một request, backend không chỉ tạo một dòng dữ liệu. Nó phải claim ID, kiểm tra credential, đánh dấu QR presentation đã dùng, tạo event và liên kết event với request. Nếu thực hiện được ba bước đầu rồi lỗi ở bước tạo event, ta có nên giữ QR ở trạng thái đã dùng nhưng không có bản ghi kết quả không? Không nên.

**Database transaction** là cách nhóm các thay đổi có liên quan vào cùng một đơn vị commit. Nếu transaction thành công, các thay đổi được commit cùng nhau. Nếu một bước thất bại trước commit, PostgreSQL có thể rollback những thay đổi trong transaction đó. Mục tiêu không phải làm request không bao giờ lỗi, mà là tránh trạng thái dữ liệu bị cập nhật dở dang.

Trong đường xử lý QR dùng database, `AccessScanService` mở một PostgreSQL transaction. Bên trong đó, backend claim `requestId`, kiểm tra và consume QR presentation, ghi approved hoặc denied access event, rồi liên kết event với claim. Quan trọng là `ScanCredentialValidator` cũng nhận cùng Sequelize transaction để thao tác với QR presentation. Nếu mỗi service tự mở một transaction riêng, ta sẽ khó bảo đảm việc consume QR và ghi event cùng thành công hoặc cùng rollback.

Một chi tiết dễ bị bỏ qua là **row lock**. Giả sử hai kiosk hoặc hai request gần như đồng thời dùng đúng một QR presentation. Nếu cả hai cùng đọc “chưa sử dụng” rồi mới cập nhật, cả hai có thể tưởng mình được phép dùng mã đó. Khi backend lock dòng presentation và kiểm tra/đánh dấu trong cùng transaction, việc consume được phối hợp qua trạng thái database dùng chung. Một request có thể consume hợp lệ, request còn lại thấy presentation không còn đủ điều kiện.

JWT có `jti` riêng không tự giải quyết trường hợp này. `jti` giúp nhận diện token; chữ ký giúp xác minh nội dung; nhưng quy tắc *chỉ dùng một lần* cần một trạng thái dùng chung có thể cập nhật atomically. Ở đây PostgreSQL chịu trách nhiệm đó.

Điều gì xảy ra nếu phần ghi event thất bại sau khi backend đã đánh dấu QR là consumed? Nếu các thao tác nằm trong cùng transaction, rollback sẽ phục hồi trạng thái phù hợp. Test PostgreSQL trong repository có kiểm tra những tình huống consume và rollback như vậy. Một lần thử không nên bị mất credential mà lại không có quyết định đã commit tương ứng.

Đổi lại, `AccessScanService` hiện có coupling với Sequelize models, còn contract validation cũng nhận Sequelize transaction. Về mặt thiết kế thuần túy, một domain core hoàn toàn độc lập với persistence framework có thể đẹp hơn. Nhưng nếu trừu tượng hóa database quá xa mà làm mờ row lock và transaction sharing, ta lại có nguy cơ làm yếu đi yêu cầu data integrity. Ở phiên bản hiện tại, nhóm chấp nhận một mức phụ thuộc vào PostgreSQL/Sequelize để diễn đạt rõ những thao tác cần atomicity.

Một điều nữa: QR presentation có thể bị consume trong bước validation, sau đó request vẫn bị từ chối vì sai nhà máy hoặc không đủ quyền. Việc đó phù hợp với chính sách presentation chỉ dùng một lần: mã đã được đưa vào một access attempt và không nên tiếp tục được tái sử dụng. Nhân viên có thể phải lấy QR mới trước khi thử lại ở cổng đúng. Không nên hiểu nhầm rằng consume QR chỉ xảy ra khi turnstile mở thành công.

### 2.4 Vì sao không đặt lệnh mở turnstile trong database transaction?

Sau khi access decision được chấp thuận và lưu thành công, backend còn phải yêu cầu turnstile mở. Tại sao không giữ transaction đang mở, gọi controller rồi commit tất cả một lần?

Lý do là **PostgreSQL có thể rollback dữ liệu, nhưng không thể rollback một hành động vật lý**. Nếu controller nhận lệnh mở cổng rồi database gặp lỗi, cổng có thể đã mở dù transaction bị rollback. Khi đó database báo không có kết quả nhưng thực tế người đi qua có thể đã được cho vào. Giữ lock trong lúc chờ thiết bị cũng làm transaction kéo dài theo thời gian phản hồi của controller.

Bởi vậy, nhóm tách **access decision** và **controller outcome** thành hai phần. Backend trước hết ghi approved access event với trạng thái `CONTROLLER_PENDING`, rồi commit. Sau đó, nó thực hiện một bước cập nhật database có điều kiện để *claim quyền dispatch* cho event này. Request nào claim thành công thì đặt `dispatchClaimedAt`, chuyển trạng thái sang `CONTROLLER_UNKNOWN`, rồi mới gọi `ITurnstilePort.unlockTurnstile(...)`.

Tại sao lại ghi `CONTROLLER_UNKNOWN` trước khi gửi lệnh? Vì ngay sau khi claim, process có thể crash hoặc mất kết nối. Khi server chạy lại, ta không thể biết chắc lệnh đã đến turnstile hay chưa. Ghi nhận trạng thái unknown từ sớm giúp hệ thống tránh giả định rằng chưa gửi lệnh và tự động gửi lại.

Khi adapter trả kết quả, backend cập nhật tiếp. Nếu được xác nhận, trạng thái chuyển sang `CONTROLLER_CONFIRMED`. Nếu controller báo lỗi cơ khí, chuyển sang `CONTROLLER_FAILED`. Nếu timeout hoặc phát sinh exception mà không có xác nhận chắc chắn, trạng thái vẫn là `CONTROLLER_UNKNOWN`. Request khác phát hiện dispatch đã được claim thì không được phát thêm lệnh cho event đó.

```text
Transaction A: PostgreSQL
  claim Request ID
  validate / consume QR presentation
  ghi approved hoặc denied access event
  liên kết request với event
  COMMIT
         |
         v
Cập nhật database có điều kiện, tách khỏi transaction A
  chỉ một request claim được dispatch
  đánh dấu outcome UNKNOWN trước khi gọi controller
         |
         v
Turnstile adapter bên ngoài
  controller xác nhận  -> lưu CONFIRMED
  lỗi cơ khí          -> lưu FAILED
  timeout / không rõ  -> giữ UNKNOWN
```

Hãy thử xem ba thời điểm có thể xảy ra crash.

**Trước khi transaction A commit:** PostgreSQL rollback các thay đổi chưa hoàn tất. Đây là một lỗi dữ liệu có thể xử lý lại theo transaction semantics.

**Sau khi commit nhưng trước khi claim dispatch:** Access event đã tồn tại, nhưng có thể vẫn ở trạng thái pending. Trong đường xử lý hiện tại, source chưa chứng minh có một background worker tự động khôi phục và hoàn tất mọi dispatch pending. Nói “backend đảm bảo cuối cùng mọi cổng đều được mở” sẽ là kết luận quá mạnh.

**Sau khi claim dispatch nhưng trước hoặc trong lúc gọi controller:** Bản ghi có thể vẫn là unknown. Có khi controller đã mở; cũng có khi chưa hề nhận được lệnh. Nhưng backend tránh gửi lại một cách mù quáng, vì một lần retry không kiểm soát có thể khiến lệnh vật lý bị thực hiện thêm lần nữa.

Đây là một trade-off có chủ đích. Nhóm ưu tiên **không lặp một lệnh mở cổng có thể đã được thực hiện** hơn là cố bảo đảm mở cổng bằng mọi giá sau timeout. Hệ quả là đôi khi event tồn tại với outcome không chắc chắn và cần nhân viên vận hành kiểm tra hoặc một quy trình recovery có kiểm soát.

Thuật ngữ cần dùng chính xác là **at-most-once application-level dispatch attempt**: ở mức ứng dụng, mỗi event chỉ được claim để dispatch một lần theo cơ chế hiện tại. Điều này không chứng minh **exactly-once physical actuation**. Muốn khẳng định hành động vật lý xảy ra chính xác một lần, ta cần thêm cam kết từ bộ điều khiển, ví dụ controller nhận một command ID ổn định, lưu trạng thái lệnh và có khả năng trả lại kết quả khi truy vấn hoặc retry.

Ngay cả `CONTROLLER_CONFIRMED` cũng cần hiểu đúng: adapter hoặc controller báo đã xác nhận. Nó chưa phải bằng chứng độc lập rằng một con người thật sự đã bước qua cổng. Muốn chứng minh passage vật lý, cần thêm cảm biến hoặc acknowledgement semantics phù hợp với phần cứng.

Ở source, lệnh gọi turnstile có timeout mức component là khoảng **800 ms**. Đó không phải bằng chứng toàn bộ từ Flutter đến backend rồi trở lại luôn xong trong **2 giây**. Tổng thời gian còn phụ thuộc mạng, authorization, transaction và client rendering.

### 2.5 Dynamic QR: chữ ký hợp lệ vẫn chưa đủ

Một static QR có thể bị chụp ảnh rồi đưa cho người khác dùng. Dynamic QR giảm rủi ro này bằng cách thay mã thường xuyên. Nhưng “mã thay đổi liên tục” chưa đủ để bảo mật. Ta vẫn cần biết mã do ai tạo, còn hạn hay không, đã bị dùng chưa, và người giữ mã có quyền qua cổng đang quét không.

Trong database mode, `SequelizeQrCredentials` phát hành một JWT presentation có `jti` riêng, thời hạn mặc định **30 giây**, tham chiếu đến credential nền và chữ ký dựa trên `QR_JWT_SECRET`. Bên cạnh token gửi về client, backend lưu presentation tương ứng trong database.

Khi quét, backend xác minh chữ ký và thời hạn; kiểm tra presentation có tồn tại, còn hợp lệ và chưa bị consume; kiểm tra credential và user hiện tại; sau đó xét điều kiện station và nhà máy. Việc consume dùng transaction và row lock như đã giải thích. Mỗi cơ chế giải quyết một vấn đề khác nhau.

- **Signature** giúp phát hiện token bị sửa hoặc bị làm giả bởi người không nắm secret.
- **Expiration** giới hạn thời gian token bị đánh cắp còn có thể sử dụng.
- **`jti` và consumed state** cho backend nhận diện từng presentation và ngăn presentation đó được chấp nhận lần thứ hai trong database mode.
- **Kiểm tra credential/user hiện tại** giúp một token từng được phát hành hợp lệ không tự động vượt qua tình trạng đã bị revoke hoặc vô hiệu hóa.
- **Gate authorization** kiểm tra người đó có phù hợp với trạm và nhà máy cụ thể không.

Các lớp kiểm tra này bổ sung cho nhau. Không nên nói “dùng JWT nên đã chống replay” vì một JWT hợp lệ vẫn có thể được gửi lại trước khi hết hạn nếu backend không lưu và kiểm tra trạng thái sử dụng. Cũng không nên nói mã đúng chữ ký là được vào, vì chữ ký không tự kiểm tra nhà máy.

Ở Flutter, `DynamicQRController` gọi `DynamicQRSource` để lấy presentation mới, dùng thời hạn do server trả về để hiện countdown và refresh khi cần. Controller còn theo dõi thế hệ request để response HTTP đến muộn của một lần tải cũ không ghi đè lên QR mới. Đây là trách nhiệm của UI state management: hiển thị đúng và tránh dữ liệu cũ. Nó không thay thế kiểm tra chữ ký và single-use ở backend.

Code hiện vẫn chứa **legacy compatibility mode**. Ở chế độ này, payload động có dạng `TMC:DYN:...`, dùng HMAC với khoảng thời gian chấp nhận xấp xỉ **60 giây** và theo dõi nonce trong memory của process. Đây **không phải RFC 6238 TOTP**, và cơ chế chống replay trong RAM không tương đương một bản ghi consumed bền vững ở PostgreSQL. Database mode chủ động từ chối legacy TMC payload. Màn hình employee của Flutter vẫn có tùy chọn static/demo từ giai đoạn M1, nhưng không có nghĩa mã demo đó được database mode chấp nhận.

Việc giữ legacy mode có thể hiểu trong bối cảnh nhóm cần tương thích demo và phát triển qua nhiều milestone. Tuy nhiên, hai mode có mức bảo đảm bảo mật khác nhau. Nếu triển khai thật, nhóm nên giảm hoặc loại bỏ bề mặt legacy thay vì coi chúng hoàn toàn thay thế được cho nhau.

### 2.6 Offline có hai giao thức, vì chúng giải quyết hai việc khác nhau

Giả sử mạng tại nhà máy mất ngay lúc chuyển ca. Ý tưởng đầu tiên thường là lưu các lần quét vào máy rồi gửi lên server khi có mạng. Nhưng dữ liệu `QR + timestamp` do một client tự khai không chứng minh rằng ở thời điểm offline, nhân viên còn quyền vào, QR chưa hết hạn, hoặc turnstile thật sự đã mở. Khi mất kết nối, kiosk cũng không thể liên tục hỏi database trung tâm về người vừa bị revoke hay trạm vừa bị disable.

Vì vậy, offline là bài toán về **độ tin cậy của bằng chứng và quyền quyết định**, không chỉ là bài toán lưu queue.

Trong báo cáo, nhóm đề xuất **Edge Transaction Agent** với local policy cache có giới hạn hiệu lực, một **durable store-and-forward journal** và quá trình reconcile khi có mạng. Nếu thiết kế đó được xây dựng đầy đủ, thiết bị ở nhà máy có thể áp dụng chính sách đã được tin cậy trong một khoảng thời gian được cho phép, ghi lại quyết định và dấu vết vào local storage bền vững, rồi gửi bằng chứng lên trung tâm. Nhưng để an toàn, nó phải có cơ chế bảo vệ private key, kiểm soát thời hạn policy, ghi nhật ký không mất khi restart, xử lý sequence, và có quy tắc rõ khi cache đã cũ. Đây là kiến trúc mục tiêu, chưa phải một Flutter feature hoàn chỉnh trong source.

Implementation hiện tại có hai luồng khác nhau.

**Mode 1: Flutter raw-scan reconciliation.** Khi giả lập offline, `GateStationNotifier` giữ `SubmitScanRequest` trong một queue ở memory. Entry có request ID, station, backend endpoint, QR payload và device timestamp. Khi kết nối trở lại, Flutter gửi một batch qua compatibility sync endpoint.

Điểm đặc biệt nằm ở cách backend xử lý. `LegacyOfflineSyncService` trong snapshot mới **chỉ reconcile theo kiểu read-only**. Nó kiểm tra request ID và fingerprint có khớp với một live request đã commit trước đó hay không. Nếu có, backend có thể xác nhận request trùng. Nếu chưa từng thấy request đó, backend trả `PENDING` cùng `SIGNED_EVIDENCE_REQUIRED`, thay vì tạo một attendance event mới được chấp thuận. Nếu cùng identity nhưng nội dung mâu thuẫn, hệ thống trả lỗi. Flutter chỉ bỏ những entry được xác nhận đã kết thúc và tiếp tục giữ entry pending.

Điều này có nghĩa Mode 1 hữu ích cho trường hợp backend đã commit nhưng client mất response. Khi mạng trở lại, client có thể kiểm tra lại kết quả mà không tạo event trùng. Nhưng Mode 1 **không tự bổ sung những lần chấm công offline mới chỉ dựa trên dữ liệu chưa ký**. Queue hiện nằm trong application memory nên cũng có thể mất nếu process bị tắt. Gọi nó là offline buffer thì đúng; gọi nó là edge agent hoàn chỉnh, hoạt động độc lập và lưu dữ liệu bền vững thì chưa đúng.

**Mode 2: Signed historical import.** `OfflineSyncService` nhận một định dạng batch khác, chứa bằng chứng sự kiện đã được ký. Backend lấy cấu hình các trạm tin cậy từ `OFFLINE_SYNC_TRUST_JSON`, xác minh chữ ký Ed25519 của batch và event, kiểm tra digest, identity, policy snapshot và khoảng thời gian policy còn hiệu lực. Những unique constraint trong PostgreSQL giúp ngăn nhập trùng batch, request hoặc event.

Event được import mang thông tin về access decision và controller outcome như **bằng chứng lịch sử**. Vì đây là dữ liệu mô tả việc đã diễn ra trong lúc offline, import không được phát thêm lệnh mở cổng. Nếu gửi lại batch, backend cần trả trạng thái đã có hoặc conflict phù hợp, chứ không biến hành động đồng bộ thành một lần access mới. Kết quả có thể là accepted, duplicate, rejected hoặc conflict tùy dữ liệu.

Chữ ký Ed25519 chứng minh rằng bằng chứng được tạo bởi thực thể nắm private key tin cậy theo cấu hình xác minh. Nó không tự chứng minh nội dung của event chắc chắn phản ánh đúng điều đã xảy ra ngoài đời. Nếu private key bị lộ, thiết bị giả mạo hoặc policy cache sai, chữ ký vẫn có thể xác minh thành công cho dữ liệu không đáng tin. Bởi vậy, quản lý khóa và bảo vệ thiết bị edge là phần không thể bỏ qua.

Flutter kiosk hiện tại **không tạo được signed evidence của Mode 2**. Backend có khả năng xác minh và import, nhưng hai nửa đó chưa tạo thành một offline pipeline hoàn chỉnh từ kiosk thật đến database trung tâm.

Tại sao backend lại không cho phép mọi raw offline scan được ghi vào attendance để “đỡ mất dữ liệu”? Vì một endpoint chấp nhận lịch sử chưa xác thực có thể bị lợi dụng để tự tạo giờ vào/ra trong quá khứ. Việc từ chối unknown unsigned scan là **quyết định về trust boundary**, không đơn giản là chưa viết xong tính năng import.

Nhưng nếu TMC đặt yêu cầu cứng rằng cổng phải tiếp tục cho công nhân hợp lệ ra vào trong nhiều giờ mất mạng, mô hình hiện tại chưa đáp ứng được đầy đủ. Khi ấy phải hiện thực Edge Transaction Agent thực sự, có policy hợp lệ, journal bền vững, signing key bảo vệ tốt và khả năng xử lý gate tại chỗ. Đánh đổi ở đây là giữa availability khi mất mạng, độ mới của chính sách trung tâm và khả năng chống giả mạo dữ liệu.

### 2.7 Authentication, authorization và quyền xem dữ liệu

Từ đầu đến đây, ta chủ yếu nói về danh tính *nhân viên đang quét QR*. Nhưng ứng dụng quản lý còn một bài toán danh tính khác: **ai đang đăng nhập hệ thống và người đó được phép làm gì?**

Backend dùng JWT cho authentication, kết hợp session persistence và role checks. Một JWT có chữ ký cho biết token không bị sửa trái phép, nhưng điều đó không có nghĩa session phải luôn được chấp nhận đến hết hạn. Code authentication có các abstraction để đọc identity và quản lý token session. `JwtAuthGuard` còn kiểm tra session có active hay không, nhờ vậy logout hoặc thu hồi session có thể ảnh hưởng đến các request tiếp theo. Refresh-token rotation được phối hợp bằng transaction nhằm hạn chế việc tái sử dụng đồng thời.

**Authentication** trả lời “request này đang đại diện cho ai?”. **Authorization** trả lời “người đó có quyền thực hiện thao tác này không?”. Hai bước khác nhau. Một người đăng nhập thành công vẫn không mặc nhiên được xem toàn bộ dữ liệu nhân sự hoặc quản lý mọi cổng.

Các endpoint trong code dùng **RBAC (Role-Based Access Control)** cùng những kiểm tra ownership khi cần. Nhân viên chỉ nên lấy QR của chính mình, không được lấy tùy ý QR của người khác. Admin và HR có quyền xem các nhóm dữ liệu attendance rộng hơn; những vai trò khác có giới hạn theo nhân viên hoặc nhiệm vụ của mình. Truy vấn recent station events chỉ dành cho các vai trò vận hành phù hợp. Export dữ liệu HR được giới hạn cho admin hoặc HR staff. Quyền ghi thay đổi cấu hình trạm được kiểm soát riêng.

RBAC hữu ích nhưng không giải quyết mọi thứ. Nếu hai người cùng có role `EMPLOYEE`, điều đó vẫn không cho phép người A xem hồ sơ riêng của người B. Khi yêu cầu phụ thuộc “đối tượng dữ liệu này thuộc ai?”, backend còn cần ownership check. Nhìn theo thiết kế, role kiểm soát *loại hành động*, còn ownership kiểm soát *phạm vi đối tượng*.

Frontend có một tình huống đáng chú ý: ứng dụng có thể đổi **API endpoint**. Nếu user từng đăng nhập vào backend A rồi chuyển sang backend B, ứng dụng không được đính bearer token do A phát hành vào request gửi sang B. Source Flutter gắn token với endpoint đã phát hành, so sánh scheme, host, port và base path ở dạng chuẩn hóa, rồi chỉ thêm header khi request thuộc đúng phạm vi đó. Khi endpoint đổi, ứng dụng cũng xóa authentication state liên quan. Điều này cho thấy yêu cầu bảo mật tác động đến cả kiến trúc phía client, không chỉ NestJS guards.

Tuy nhiên, đường live scan `/api/access/scan` và compatibility sync endpoint chưa dùng authenticated device session. Chữ ký Ed25519 trong signed offline mode là một trust mechanism riêng, không giải quyết danh tính kiosk cho raw online endpoint. Đưa hệ thống vào production sẽ cần xác định rõ station là thực thể nào, được cấp credential ra sao, được phép thao tác cho nhà máy và hướng đi nào, và phải xử lý thế nào khi khóa thiết bị bị lộ hoặc cần revoke.

### 2.8 HR export là một bài toán reliability khác

Tác vụ HR export không cần mở turnstile. Nó cần lấy đúng các access event thuộc một kỳ, xuất theo định dạng phía HR sử dụng và bảo đảm dữ liệu được nhận mà không bị mất hoặc nhập trùng. Nó không nhất thiết phải chạy trong HTTP scan path vốn nhạy với thời gian phản hồi.

Đối với tích hợp production, ADR-004 đề xuất dùng **stable Batch ID** và **durable outbox**. Hãy hiểu outbox như một bảng công việc cần gửi ra ngoài: “Batch này đã được chuẩn bị, nhưng hệ thống nhận chưa xác nhận.” Sau khi transaction commit, một background worker có thể lấy batch, gửi cho HR, lưu acknowledgement và retry nếu mạng lỗi. Vì trạng thái được lưu trong database, restart backend không làm mất toàn bộ công việc đang chờ.

Nhưng chỉ có outbox ở phía mình vẫn chưa đủ. Giả sử HR đã nhận batch, rồi mạng rớt trước khi backend nhận được ACK. Backend không biết HR đã nhập chưa. Khi gửi lại, HR phải nhận ra cùng một Batch ID và không nhập trùng. Do đó, *reliable retry* cần cả trạng thái gửi bền vững ở bên mình và cơ chế idempotency/deduplication ở hệ thống nhận.

Source hiện tại chưa làm đủ pipeline đó. `HrExportService` đọc access events theo tháng bằng khoảng thời gian UTC **[đầu tháng, đầu tháng tiếp theo)**, tức lấy thời điểm bắt đầu và loại trừ thời điểm đầu tháng kế. Service tạo batch identifier, đếm số event, trả về mẫu tối đa mười event cùng kết quả `MOCK_ACKNOWLEDGED` và delivery `SIMULATED`. Nó **chưa gửi batch thật** cho HR/Payroll, chưa lưu durable outbox và chưa lấy acknowledgement thực từ hệ thống bên ngoài. Batch identifier được tạo trong lần gọi hiện tại cũng không phải danh tính retry ổn định đã được persist.

Vậy tại sao phần thiết kế vẫn bàn đến outbox? Vì nếu chỉ query database rồi gọi một HTTP endpoint một lần, tháng nào HR bị outage đúng lúc export thì sẽ khó biết dữ liệu đã gửi đến đâu. Outbox giải quyết việc *nhớ công việc chưa giao xong*. Batch identity và cơ chế deduplication phía HR giải quyết trường hợp *bên nhận có thể đã nhận nhưng bên gửi chưa biết*. Đó là một hướng kiến trúc có lý do, nhưng không nên nói đã hoàn thiện nếu code vẫn đang mô phỏng.

### 2.9 Test đã kiểm chứng những gì, và chưa kiểm chứng những gì?

Trong repository mới, tài liệu tích hợp ghi nhận **67 backend unit tests** qua **10 suites** và **16 HTTP end-to-end tests** qua **2 suites** đã pass. Test PostgreSQL kiểm tra các trường hợp như request lặp, request cạnh tranh đồng thời, QR consume/rollback, authentication, offline import và tái tạo application process. Test thay thế turnstile port bằng adapter có thể kiểm soát hành vi, nhờ vậy kiểm tra được các trường hợp confirmed, failed và unknown mà không cần phần cứng thật.

Đây là bằng chứng tốt hơn việc chỉ chạy demo và nhìn thấy một màn hình thành công. Nhưng cũng phải hiểu ranh giới của nó. Các con số trên được **ghi trong tài liệu của repository**, không phải test suite được chạy lại độc lập khi viết hướng dẫn này. Test dùng adapter giả không khẳng định một turnstile thật sẽ phản hồi và xử lý timeout giống hệt. Một HTTP E2E test trên môi trường kiểm thử cũng chưa chứng minh hệ thống triển khai tại nhà máy với tải thật đã đạt mọi mục tiêu.

Ở Flutter, tài liệu ghi nhận build Windows release thành công và quá trình static analysis có warning/information. Test runner Flutter bị chặn bởi Windows Application Control ở môi trường được ghi lại. Việc test không chạy được không đồng nghĩa test thất bại, nhưng cũng không thể từ đó tuyên bố toàn bộ Flutter tests đã pass ở revision cuối. Build thành công chỉ xác nhận một mức độ tương thích build; nó chưa chứng minh đường kiosk đến turnstile thật đã chạy end-to-end.

Về performance, source evidence có thử nghiệm synthetic gồm **50 lần gọi tuần tự**, mock persistence và turnstile simulator delay **120 ms**, với **P95 khoảng 135,74 ms**. Kết quả này hữu ích để hiểu thời gian xử lý trong kịch bản giả lập hẹp. Nó không đo đầy đủ network, PostgreSQL thực, nhiều request đồng thời hoặc hardware thật. Vì vậy, không thể lấy P95 đó làm bằng chứng đã đạt yêu cầu **2 giây ở tải 800 giao dịch/30 phút mỗi nhà máy**. Muốn chứng minh yêu cầu đó, cần đo một luồng end-to-end có representative load, database thật, network và controller thật hoặc bộ giả lập có giới hạn sát thực tế.

Từ đây nên hình thành một thói quen khi đọc kiến trúc: luôn phân biệt **design intent**, **implemented behavior** và **verified behavior**. ADR có thể đưa ra hướng đúng nhưng chưa đủ code. Code có thể tồn tại nhưng chưa có integration test thích hợp. Một synthetic test pass có thể vẫn chưa chứng minh được SLA production. Phân biệt ba mức đó giúp nhóm đánh giá công bằng cả thành tựu lẫn phần chưa hoàn thành.

Sau khi hiểu cách request được xử lý, câu hỏi tiếp theo là: vì sao nhóm không viết tất cả trong một service lớn? Vì sao lại có interface cho turnstile, source cho dynamic QR, repository cho Flutter? Đó là chỗ SOLID và design patterns trở nên hữu ích.

## 3. Hiểu SOLID và design patterns qua những lựa chọn trong code

### 3.1 Design principle, design pattern và framework không phải cùng một thứ

Khi nhìn vào một đoạn code có interface, rất dễ nói rằng nhóm đã áp dụng DIP, Strategy hoặc Adapter. Nhưng ba khái niệm đó không đồng nghĩa với nhau. Muốn nhận diện đúng, trước tiên phải hiểu mỗi khái niệm trả lời câu hỏi gì.

**Design principle** là nguyên tắc giúp ta đánh giá cách phân chia trách nhiệm và tổ chức dependency. Chẳng hạn, **Dependency Inversion Principle (DIP)** nói rằng logic nghiệp vụ ở tầng cao không nên bị ràng buộc trực tiếp với một implementation ở tầng thấp. **Design pattern** là cách tổ chức các thành phần để giải quyết một vấn đề thiết kế thường gặp. **Adapter Pattern** giúp ứng dụng làm việc với hệ thống bên ngoài có interface khác với interface mà ứng dụng muốn sử dụng. Còn **Dependency Injection (DI)** của NestJS là cơ chế framework cung cấp implementation cho một dependency.

Trong hệ thống TMC, ba thứ này gặp nhau ở chỗ điều khiển turnstile. `AccessScanService` cần gửi lệnh mở cổng, nhưng không nên phải biết một controller cụ thể dùng giao thức gì. `ITurnstilePort` là abstraction; adapter hiện thực khả năng đó; NestJS provider chịu trách nhiệm nối chúng lại. DIP giải thích *vì sao* ta tổ chức dependency như vậy, Adapter giải thích *cách tách giao diện*, còn DI giải thích *implementation được đưa vào service bằng cách nào*.

Điều này cũng có nghĩa: **cứ có interface thì chưa chắc có Strategy, Adapter hay Factory**. Một pattern phải được nhận diện từ mục đích và cách các thành phần phối hợp, chứ không phải từ tên class.

SOLID cũng không yêu cầu mỗi method phải nằm trong một class riêng. Việc chia code thành quá nhiều file có thể khiến luồng xử lý khó đọc và khó debug hơn. Chúng ta chỉ nên tách khi có một ranh giới trách nhiệm hoặc một loại thay đổi thực sự cần được cô lập.

### 3.2 SRP: mỗi phần nên có một trách nhiệm nhất quán

**Single Responsibility Principle (SRP)** thường được giải thích là “một class chỉ có một trách nhiệm”. Nhưng hiểu như vậy dễ dẫn đến việc tách class quá mức. Cách hiểu thực tế hơn là: một class nên có **một lý do chính để thay đổi**. Những method bên trong có thể nhiều, miễn chúng cùng phục vụ một công việc nhất quán.

Giả sử toàn bộ nghiệp vụ attendance nằm trong một `AttendanceEventService`: nhận scan, kiểm tra QR, ghi event, xuất báo cáo, đồng bộ offline và gửi dữ liệu cho HR. Lúc mới làm, cấu trúc này có vẻ tiện vì chỉ có một chỗ để gọi. Nhưng khi HR thay đổi định dạng file export, người sửa phải đụng vào cùng class đang xử lý cửa ra vào. Các dependency và test cũng trộn lẫn. Một thay đổi trong chức năng báo cáo có thể ảnh hưởng đến đường xử lý scan vốn cần ổn định.

Backend hiện tại đã tách theo các use case khác nhau. `AccessScanService` xử lý một lần quét trực tiếp tại cổng. `AttendanceQueryService` phục vụ truy vấn event và tổng hợp dữ liệu. `OfflineSyncService` kiểm tra và nhập signed offline evidence. `LegacyOfflineSyncService` đối chiếu raw request với những lần scan đã được backend ghi nhận. `HrExportService` chuẩn bị kết quả export mô phỏng. Các service nằm trong cùng module attendance nhưng không phải cùng làm một việc.

Việc tách này phản ánh các yêu cầu khác nhau. Scan trực tiếp phải ra quyết định nhanh, giữ transaction nhất quán và kiểm soát lệnh mở cổng. Offline import phải kiểm tra bằng chứng lịch sử và tuyệt đối không tự gửi lệnh mở cổng cho event cũ. HR export lại quan tâm đến việc gom đúng dữ liệu theo kỳ và giao dữ liệu đáng tin cậy cho một hệ thống ngoài.

Vậy `AccessScanService` vừa kiểm tra request, phối hợp transaction, ghi event, vừa điều phối dispatch thì có vi phạm SRP không? Không nhất thiết. Trách nhiệm của nó là **điều phối use case xử lý một lần scan**. Nó được phép phối hợp nhiều bước liên quan đến use case đó. Điều quan trọng là nó không tự trở thành nơi triển khai mọi quy tắc QR và mọi giao thức phần cứng. Những phần có lý do thay đổi riêng được đẩy sang collaborator phù hợp.

Frontend cũng có ví dụ tương tự. `DynamicQRController` quản lý trạng thái tải QR, thời điểm hết hạn và refresh. `GateStationRepository` xử lý giao tiếp HTTP và chuyển đổi dữ liệu. Widget tập trung hiển thị trạng thái ra màn hình. Khi giao diện đổi, ta không phải viết lại logic gọi API; khi API đổi, không cần nhồi thêm request logic vào widget.

Nếu cứ chia mỗi method thành một service thì sao? Có thể ta sẽ tạo ra nhiều class chỉ chuyển tiếp lời gọi, buộc người đọc mở hàng chục file để hiểu một thao tác. SRP nên giúp code **dễ thay đổi và dễ hiểu hơn**, không phải biến số lượng class thành mục tiêu.

### 3.3 DIP: logic nghiệp vụ phụ thuộc vào contract, không phụ thuộc implementation cụ thể

Giả sử `AccessScanService` khởi tạo trực tiếp `new TurnstileSimulatorAdapter()`. Khi đó service biết rõ mình đang sử dụng simulator nào. Sau này muốn thay bằng controller thật, ta phải sửa service. Muốn test tình huống controller bị lỗi, cũng phải tìm cách can thiệp vào instance đã bị hardcode.

Vấn đề nằm ở hướng dependency. Quy tắc cấp quyền truy cập là logic nghiệp vụ quan trọng; việc một hãng controller nhận lệnh qua HTTP, gateway hay giao thức riêng chỉ là chi tiết triển khai. Theo **DIP**, phần logic quan trọng không nên bị chi tiết triển khai quyết định cấu trúc.

Code hiện tại dùng `ITurnstilePort` và token `TURNSTILE_PORT`. `AccessScanService` gửi yêu cầu qua method `unlockTurnstile` của port. `TurnstileModule` cấu hình NestJS để inject `TurnstileSimulatorAdapter`. Khi test, implementation được thay bằng adapter kiểm soát kết quả. Khi tích hợp hardware thật, nhóm có thể viết adapter khác và thay provider binding.

```text
AccessScanService
        |
        | chỉ biết contract
        v
   ITurnstilePort
        ^
        | implementation
        |
TurnstileSimulatorAdapter
  / test adapter
  / future hardware adapter
```

Service nghiệp vụ quyết định *ai được phép vào và cần ghi nhận gì*. Adapter quyết định *cách giao tiếp với thiết bị*. Nhờ phân vai rõ ràng, việc thay controller không cần kéo theo việc viết lại chính sách nhân viên.

Một ví dụ khác là QR validation. `AccessScanService` chỉ cần khả năng `validateCredential`, vì vậy nó phụ thuộc vào `ScanCredentialValidator` thông qua `SCAN_CREDENTIAL_VALIDATOR`. `UserQRService` hiện thực contract đó. Scan service không cần thấy các method tạo, cấp lại hoặc thu hồi QR để làm việc của mình.

Ở phần authentication, `JwtAuthGuard` sử dụng contract hẹp `AccessSessionReader.hasActiveAccess()` thay vì phụ thuộc vào toàn bộ service quản lý người dùng. `AuthService` có các abstraction riêng cho identity và session. Nhờ thế, test có thể thay các nguồn dữ liệu bằng fake phù hợp mà không phải thay logic đang được kiểm tra.

DIP không miễn phí. Mỗi interface, provider token và binding đều khiến code có thêm một bước gián tiếp. Với một thao tác rất đơn giản, không có khả năng thay implementation và không nằm ở ranh giới quan trọng, dùng concrete dependency trực tiếp có thể dễ hiểu hơn. Nhưng hardware, credential validation và session persistence là các ranh giới có lý do rõ ràng để đặt contract.

Cũng không nên nói backend của nhóm đã đạt **pure Hexagonal Architecture**. `AccessScanService` và signed offline importer vẫn làm việc trực tiếp với Sequelize model và transaction. Nếu muốn cô lập hoàn toàn persistence, nhóm cần thêm repository hoặc Unit of Work boundary, đồng thời giữ được row lock, uniqueness và atomic QR consumption. Thiết kế hiện tại áp dụng DIP có chọn lọc tại những nơi thay đổi implementation là nhu cầu thực tế.

### 3.4 OCP: thêm cách triển khai mới mà không phải sửa lại luồng nghiệp vụ

**Open/Closed Principle (OCP)** nói rằng một thành phần nên dễ mở rộng hành vi, đồng thời hạn chế phải sửa logic ổn định mỗi khi xuất hiện một biến thể mới.

Giả sử nhà máy Bình Dương dùng controller hãng A, còn Long An sau này dùng hãng B. Hai controller có thể có định dạng command và response khác nhau. Nếu tích hợp trực tiếp trong scan service, mỗi lần thêm hãng mới ta lại thêm nhánh điều kiện vào luồng xử lý quyết định truy cập. Code nghiệp vụ vì thế phải thay đổi theo danh sách phần cứng.

Với `ITurnstilePort`, ta có thể bổ sung adapter cho hãng B và thay cách wiring. Phần kiểm tra nhân viên, lưu access event và xử lý request retry không cần biết khác biệt giữa hai hãng. Đây là OCP trong thực tế: **giữ ổn định chính sách, mở rộng phần thay đổi được**.

Nhưng OCP không nói rằng thêm tính năng thì tuyệt đối không sửa một dòng code nào. Cấu hình provider, dependency hoặc test mới vẫn có thể phải cập nhật. Mục tiêu là không để sự thay đổi ở một chi tiết bên ngoài buộc ta sửa những phần nghiệp vụ không liên quan.

Một hiểu nhầm khác là cứ thấy `if` thì coi là vi phạm OCP. Business rule có điều kiện là chuyện bình thường. Ta chỉ cần cân nhắc một abstraction khi mỗi biến thể mới liên tục khiến code cũ bị sửa ở những chỗ không nên thay đổi. Với hai QR compatibility mode hiện tại, conditional delegation vẫn có lý; khi xuất hiện nhiều phương pháp xác thực độc lập thì Strategy có thể phù hợp hơn.

### 3.5 LSP: thay được implementation thì phải giữ đúng ý nghĩa hành vi

**Liskov Substitution Principle (LSP)** thường khó hình dung hơn OCP hay DIP. Có thể hiểu đơn giản: nếu một implementation được dùng thay cho implementation khác qua cùng một contract, phần code gọi nó không được bất ngờ nhận một hành vi trái với điều đã được hứa.

Ví dụ `ITurnstilePort.unlockTurnstile` trả về các loại kết quả như `UNLOCK_CONFIRMED`, `MECHANICAL_FAULT` hoặc `TIMEOUT_UNKNOWN`. Một adapter mới hoàn toàn có thể khớp TypeScript interface nhưng vẫn sai về mặt nghiệp vụ. Chẳng hạn nó trả `UNLOCK_CONFIRMED` ngay khi controller nhận HTTP request, dù motor chưa xác nhận đã mở khóa. `AccessScanService` sẽ hiểu kết quả đó là controller đã xác nhận và lưu sai trạng thái thực tế.

Hoặc adapter tự động gửi lại lệnh sau timeout. Ở bên ngoài, method vẫn mang tên `unlockTurnstile`. Nhưng contract mà access service dựa vào là một dispatch được kiểm soát; adapter đã âm thầm gửi hai command. Interface có vẻ đúng, hành vi lại sai.

Đó là lý do LSP không dừng ở chữ ký method. Nó còn bao gồm ý nghĩa của result, các điều kiện đầu vào, cách xử lý lỗi, ngoại lệ và side effects. Repository có contract tests chạy trên simulator và deterministic test adapter để kiểm tra các trường hợp thành công, mechanical fault và timeout. Các test này chưa bảo đảm mọi controller thật sẽ tuân thủ contract, nhưng cho thấy cách biến một nguyên tắc thiết kế thành các điều kiện có thể kiểm tra.

LSP cũng giúp hiểu vì sao hai QR mode không nên bị xem là hai security strategy hoàn toàn tương đương. Mode legacy có giới hạn replay tracking khác với database-backed mode, trong đó QR presentation được consume trong transaction. Nếu caller mặc định mọi validator đều chống replay bền vững qua restart và nhiều instance, thay database validator bằng legacy validator sẽ phá vỡ giả định đó. Muốn thay thế an toàn, contract phải mô tả đúng mức bảo đảm chung, hoặc các mode phải được phân biệt về phạm vi an toàn.

OCP làm cho việc thay implementation trở nên thuận tiện. **LSP quyết định liệu việc thay đó có thực sự an toàn hay không.**

### 3.6 ISP: mỗi consumer chỉ nên phụ thuộc vào phần nó cần

**Interface Segregation Principle (ISP)** giải quyết một vấn đề khác: interface quá lớn. Nếu một consumer chỉ cần một chức năng nhưng bị buộc phải biết và phụ thuộc vào cả chục chức năng khác, nó sẽ bị coupling với những thứ không liên quan.

Hãy tưởng tượng `AccessScanService` phải inject một interface có đủ `generateQR`, `listCredentials`, `revokeCredential`, `validateCredential` và `deleteEmployee`. Luồng scan thực tế chỉ cần validation. Các method còn lại vừa tăng dependency không cần thiết, vừa khiến test fake phải tạo thêm các method không dùng đến.

Code của nhóm sử dụng `ScanCredentialValidator` chỉ có `validateCredential`. `JwtAuthGuard` chỉ cần `AccessSessionReader.hasActiveAccess()`. Ở Flutter, `DynamicQRSource` cung cấp `fetchDynamicQR`, `RecentGateEventsSource` chỉ phục vụ đọc event gần đây, còn `ApiEndpointStore` tập trung vào cấu hình endpoint. Mỗi consumer có một contract gần với nhu cầu thực tế.

Điều này cũng có lợi về thiết kế bảo mật: một thành phần chỉ cần kiểm tra QR thì không nên được cấp sẵn API quản trị credential. Dĩ nhiên, ISP tự nó không phải cơ chế phân quyền runtime, nhưng nó giúp thể hiện ranh giới trách nhiệm ngay trong dependency.

ISP không bắt buộc mỗi method phải thành một interface. Nếu hai method luôn đi cùng nhau để phục vụ một use case thống nhất, chúng có thể ở chung. Vấn đề cần nhìn là liệu các consumer có nhu cầu khác nhau và có bị kéo theo thay đổi không liên quan hay không.

### 3.7 Adapter và Ports and Adapters: vì sao phần cứng được đặt sau một contract?

**Adapter Pattern** giải quyết tình huống ứng dụng muốn làm việc qua một interface ổn định, còn hệ thống bên ngoài có interface, giao thức hoặc cách biểu diễn kết quả riêng.

`ITurnstilePort` nói bằng ngôn ngữ của ứng dụng TMC: hãy thử mở khóa và trả kết quả theo những trạng thái mà business logic hiểu được. `TurnstileSimulatorAdapter` cung cấp implementation tương ứng với simulator. Sau này, một adapter cho controller hãng khác sẽ chuyển request sang API của hãng đó và chuyển response về contract chung.

Ta có thể nhìn đây là một phần của cách tiếp cận **Ports and Adapters**, thường được liên hệ với Hexagonal Architecture. Port mô tả năng lực ứng dụng cần. Adapter nối năng lực đó với công nghệ hoặc bên thứ ba. Tuy nhiên, sử dụng một số port và adapter không tự động biến toàn bộ backend thành một hệ thống hexagonal hoàn chỉnh, bởi persistence của nhóm vẫn gắn trực tiếp với Sequelize ở nhiều vị trí.

Adapter khác **Strategy** ở mục đích chính. Adapter giải quyết sự không tương thích của giao diện và cách giao tiếp. Strategy đóng gói những cách thực hiện khác nhau của cùng một hành vi để có thể chọn hoặc thay chúng. Một adapter có thể chứa Strategy ở bên trong, nhưng không nên gọi mọi lớp implement interface là Strategy.

Điều thú vị là cả Adapter lẫn Strategy đều có thể hỗ trợ OCP và DIP. Vì vậy, lúc so sánh pattern, ta phải hỏi: *vấn đề đang cần xử lý là khác biệt giao thức, hay là nhiều thuật toán/chính sách có thể thay thế nhau?* Chọn đúng ranh giới quan trọng hơn chọn một tên pattern nghe có vẻ quen thuộc.

### 3.8 Repository: không để widget tự xử lý toàn bộ HTTP

Ở Flutter, `GateStationRepository` là một ví dụ rõ về **Repository Pattern** theo nghĩa data-access layer của ứng dụng. Nếu mỗi screen trực tiếp dùng Dio để tạo request, gắn header, xử lý lỗi và đọc JSON, cùng một API có thể được viết lặp ở nhiều chỗ. Khi backend thay endpoint hoặc response shape, ta phải sửa nhiều widget.

Repository gom việc giao tiếp API và chuyển đổi dữ liệu vào một nơi. Controller gọi qua source hoặc repository, nhận model/trạng thái cần thiết rồi quyết định sẽ hiển thị gì. `DynamicQRController` cũng có thể nhận một fake `DynamicQRSource` để test countdown hoặc expiry mà không cần chạy HTTP server.

Điểm cần phân biệt là Repository trong Flutter không giống hoàn toàn một Domain-Driven Design repository giấu mọi chi tiết persistence của domain. `GateStationRepository` là abstraction thực dụng cho API và dữ liệu. Trong backend, Sequelize models vẫn được dùng trực tiếp ở những use case nhạy với transaction. Cùng là tách data access, nhưng mức độ cô lập và mục tiêu khác nhau.

Nếu app chỉ có một màn hình nhỏ và một request duy nhất, gọi Dio trực tiếp có thể là lựa chọn chấp nhận được. Với nhiều màn hình, trạng thái và chức năng như TMC, tách Repository giúp code ổn định hơn khi API thay đổi, đồng thời test UI và business state dễ hơn.

### 3.9 Riverpod và ý tưởng Observer: UI cập nhật khi state thay đổi

`DynamicQRController` không chỉ fetch một QR rồi kết thúc. Nó còn phải cho UI biết lúc nào đang tải, lúc nào QR sẵn sàng, còn bao lâu thì hết hạn và khi nào cần refresh. Nếu mỗi widget tự giữ một bản sao state và tự yêu cầu cập nhật thủ công, rất dễ xuất hiện tình huống hai phần UI hiển thị thông tin khác nhau.

Riverpod cung cấp mô hình reactive: controller hoặc provider phát ra state mới; widget đang `watch` provider tương ứng sẽ cập nhật. Về ý tưởng, đây là cách sử dụng **Observer-style notification**, trong đó consumer quan tâm đến thay đổi của một nguồn dữ liệu. Nhưng Riverpod là một framework quản lý state và dependency có cơ chế riêng. Ta không cần nói nhóm đã tự viết một GoF Observer Pattern thủ công.

Một thiết kế khác có thể dùng callback truyền qua nhiều lớp widget hoặc state management thủ công. Với UI nhỏ, cách đó có thể đơn giản. Khi QR liên tục đổi trạng thái, nhiều màn hình cùng phụ thuộc vào authentication và endpoint configuration, provider giúp rõ nguồn state hơn. Đánh đổi là phải quản lý lifecycle, invalidation và tránh giữ state cũ khi backend endpoint đổi.

### 3.10 Strategy, Facade và Abstract Factory: khi nào đáng dùng?

Ba pattern này thường dễ bị nhầm với các abstraction hiện có trong code. Cách hiểu tốt nhất là nhìn xem mỗi pattern giải quyết vấn đề nào.

**Strategy Pattern** phù hợp khi cùng một nhiệm vụ có nhiều cách thực hiện, và caller chỉ cần biết contract chung. QR có một nét tương tự như vậy. `UserQRService` chọn giữa `LegacyQrCredentials` và `SequelizeQrCredentials` tùy theo cấu hình. Nhưng code hiện tại chủ yếu dùng conditional delegation và optional injection; chưa phải một Strategy family được chuẩn hóa hoàn toàn. Quan trọng hơn, hai mode có bảo đảm bảo mật khác nhau. Nếu muốn chuyển sang Strategy chính thức, nhóm phải thiết kế interface sao cho không vô tình hứa rằng mọi mode đều có replay prevention giống database-backed mode.

Một tình huống Strategy trở nên hợp lý hơn là sau này TMC hỗ trợ nhiều loại credential như QR, NFC hay employee badge. Khi đó nhóm có thể tổ chức các validator theo một contract chung, nhưng output phải thể hiện đủ assurance level và context. Không nên đơn giản hóa mọi phương pháp thành một cờ `isValid`, vì kết quả hợp lệ về mặt chữ ký chưa chắc đủ để quyết định vào cổng.

**Facade Pattern** cung cấp một cửa vào đơn giản cho một subsystem phức tạp. Khi một consumer phải tự gọi liên tiếp năm service để hoàn thành một use case, Facade có thể gom sự phối hợp đó vào một API rõ ràng. Trong dự án hiện tại, controller đã route các endpoint tới những service chuyên biệt; `UserQRService` cũng tạo một bề mặt dùng chung cho hai credential mode. Chúng có vai trò *facade-like*, nhưng không cần tuyên bố đã triển khai một `AttendanceFacade` theo sách. Thêm một facade mà chỉ chuyển tiếp cùng một lời gọi sẽ tạo thêm tầng code không có giá trị đáng kể.

**Abstract Factory** phục vụ việc tạo ra *một họ các object liên quan và tương thích với nhau*. Giả sử mỗi hãng turnstile cung cấp một command adapter, một health reader, một configuration validator và một maintenance client. Nếu các object đó phải đi cùng đúng phiên bản của cùng một hãng, Abstract Factory có thể tạo ra bộ implementation đồng nhất. Hiện tại, TMC mới có một `ITurnstilePort` runtime cần inject qua NestJS. Provider binding là DI, chưa phải một Abstract Factory hoàn chỉnh. Với một simulator, tạo factory chỉ để thêm tên pattern vào báo cáo sẽ làm thiết kế khó đọc hơn.

Nhìn nhanh vào mục đích của các lựa chọn:

| Cách tiếp cận | Vấn đề giải quyết chính | Vị trí trong TMC |
| --- | --- | --- |
| Adapter | Nối interface của ứng dụng với giao thức của hệ thống ngoài | `ITurnstilePort` và simulator adapter được triển khai rõ |
| Strategy | Chọn giữa những cách thực hiện có contract chung | QR delegation có tính chất tương tự, chưa phải Strategy chuẩn hóa hoàn toàn |
| Facade | Che bớt độ phức tạp của subsystem phía sau một API đơn giản | Controller và `UserQRService` có vai trò tương tự; chưa cần một Facade độc lập |
| Abstract Factory | Tạo một họ implementation tương thích với nhau | Phương án tương lai nếu có nhiều bộ controller vendor |
| Repository | Tách logic lấy/lưu/chuyển đổi dữ liệu khỏi consumer | Có trong Flutter data layer; backend có một số persistence adapter |
| Observer-style reactive state | Cập nhật consumer khi state nguồn thay đổi | Riverpod hỗ trợ ở frontend |

Có thêm một pattern thuộc nhóm reliability đáng nhớ: **Transactional Outbox**. Nếu xuất dữ liệu HR cần retry đáng tin cậy, backend có thể commit một bản ghi công việc cần gửi cùng transaction với dữ liệu liên quan, sau đó worker gửi cho HR và lưu trạng thái ACK. Đây là pattern được đề xuất trong ADR-004, **chưa phải pipeline export đã hoàn thiện trong source hiện tại**. Ta có thể giải thích vì sao một pattern phù hợp cho tương lai mà không nói rằng nhóm đã implement nó.

### 3.11 SOLID liên quan với nhau như thế nào?

Lấy lại ví dụ turnstile để kết nối các nguyên lý. `AccessScanService` điều phối một lần truy cập, còn adapter chịu trách nhiệm tương tác với controller. Đó là cách phân chia trách nhiệm phù hợp với **SRP**.

Service phụ thuộc vào `ITurnstilePort` chứ không phụ thuộc một simulator cụ thể. Đây là **DIP**. Nhờ contract đó, ta có thể thêm adapter mới mà không sửa chính sách truy cập. Đó là lợi ích liên quan đến **OCP**. Nhưng adapter mới phải giữ đúng semantics của success, mechanical fault và timeout; nếu không, việc thay implementation sẽ phá logic. Đây là **LSP**. Interface turnstile chỉ chứa khả năng mà scan flow cần, thay vì bắt mọi adapter phải triển khai cả quản lý nhân sự hoặc báo cáo. Đó là **ISP**.

Adapter là cấu trúc giúp hiện thực một phần các nguyên lý này, còn NestJS DI là cách nối implementation vào đúng chỗ. Không nguyên lý nào tự động được thỏa mãn chỉ vì có một interface. Ta phải xem trách nhiệm thực sự nằm đâu, consumer cần gì, thay thế có an toàn không, và một thay đổi có lan sang những phần không liên quan không.

Đây cũng là cách nên nhìn vào mọi design pattern trong hệ thống. Pattern là công cụ; chất lượng kiến trúc được quyết định bởi những vấn đề thực tế mà công cụ đó giải quyết. Một thiết kế có ít pattern nhưng có ranh giới rõ và hành vi đáng tin cậy vẫn tốt hơn một thiết kế dùng quá nhiều abstraction mà không rõ mục đích.

## 4. Đánh giá thiết kế và học cách bảo vệ một quyết định kiến trúc

### 4.1 Không có kiến trúc tốt nhất nếu chưa nói rõ điều kiện

Khi học Software Architecture, ta thường thấy các bảng so sánh Monolith với Microservices, SQL với NoSQL, hoặc một pattern với pattern khác. Những bảng này hữu ích, nhưng chúng dễ khiến người đọc nghĩ rằng luôn có một lựa chọn tốt nhất. Trong thực tế, một lựa chọn chỉ có ý nghĩa khi ta biết **hệ thống đang phải giải quyết bài toán gì, với những ràng buộc nào**.

TMC ở giai đoạn hiện tại phục vụ hai nhà máy, có một nhóm phát triển nhỏ và một luồng scan cần phối hợp chặt chẽ giữa xác thực QR, kiểm tra quyền, claim request và ghi access event. Modular Monolith phù hợp vì các thao tác quan trọng này có thể được tổ chức trong cùng một application và cùng một transactional database. Nhóm vẫn có ranh giới module để quản lý code, nhưng chưa phải vận hành nhiều deployment và nhiều giao tiếp mạng nội bộ.

Nếu sau này TMC có nhiều chục nhà máy ở các vùng khác nhau, một nhóm chuyên reporting riêng, một nhóm vận hành access riêng, và tải phân tích dữ liệu lớn hơn nhiều so với scan trực tiếp, những giả định ban đầu đã thay đổi. Có thể ta sẽ tách reporting thành background worker hoặc một service độc lập, trong khi vẫn giữ phần quyết định scan và các thao tác transaction-sensitive ở cùng một boundary.

Đó là cách thay đổi kiến trúc có cơ sở. Không phải cứ tăng số nhà máy thì lập tức đổi sang Microservices, và cũng không phải Modular Monolith mãi mãi phù hợp. Ta nên tìm xem điểm nghẽn thật nằm ở đâu: CPU của export, khả năng deploy độc lập, database contention, network latency, hay đội ngũ cần sở hữu các phần mềm khác nhau.

Tương tự với PostgreSQL. Hệ thống dùng transaction, row lock và unique constraint để xử lý QR single-use và request claim. Một database khác có thể có ưu điểm về scale hoặc mô hình dữ liệu, nhưng muốn thay thì phải chứng minh nó vẫn đáp ứng được các thao tác atomic mà hệ thống đang dựa vào. Nếu chưa có vấn đề cụ thể, thay database chỉ để chạy theo xu hướng sẽ tạo rủi ro không cần thiết.

### 4.2 Đánh giá một phương án bằng tình huống lỗi thực tế

Giả sử có ý kiến: “Turnstile timeout thì cứ retry, như vậy hệ thống reliable hơn.” Nếu chỉ nghĩ về request HTTP bình thường, ý kiến này có vẻ hợp lý. Nhưng ở đây request liên quan đến một tác động vật lý. Timeout không chứng minh lệnh thất bại; nó chỉ chứng minh caller chưa nhận được kết quả rõ ràng. Cổng có thể đã mở rồi. Retry có thể làm lặp thao tác mở khóa.

Thiết kế hiện tại chọn lưu trạng thái chưa xác định và không tự phát lại command sau khi dispatch đã được claim. Đánh đổi là đôi lúc một request hợp lệ phải được kiểm tra hoặc xử lý thủ công. Nhưng lựa chọn này tránh việc dùng retry để tạo ra một hành động vật lý thứ hai trong lúc ta không biết hành động thứ nhất đã xảy ra chưa.

Vậy tự động retry luôn sai sao? Không. Nếu controller thật hỗ trợ **idempotent command ID**, nghĩa là nhiều lần gửi cùng command ID chỉ có thể tạo một tác động vật lý theo một hợp đồng đã được kiểm chứng, ta có thể cân nhắc bounded retry. Khi đó cần xác định rõ cách nhận ACK, timeout, trạng thái durable và điều kiện dừng retry. Thiết kế sẽ thay đổi vì **contract của hệ thống bên ngoài đã thay đổi**, không phải vì retry bỗng dưng trở thành một kỹ thuật tốt hơn.

Một đề xuất khác là đưa command mở cổng vào message queue. Queue có thể tách HTTP scan khỏi controller chậm và giúp worker tiếp tục xử lý sau restart. Nhưng message queue thường có thể giao lại message. Nếu controller không hỗ trợ idempotency, worker nhận lại message vẫn có thể gửi một lệnh mở khóa thứ hai. Queue giúp lưu ý định gửi lệnh bền vững hơn; nó **không tự giải quyết bài toán physical side effect chưa rõ kết quả**. Ngoài ra, hệ thống phải xem thời gian chờ queue có phù hợp yêu cầu phản hồi của kiosk hay không.

Tương tự, có người có thể đề nghị cứ nhận mọi offline scan và kiểm tra khi có mạng. Cách đó nghe như giúp không mất công, nhưng dữ liệu gửi lên sau có thể chứa timestamp tùy ý và không có chứng cứ về quyền truy cập tại thời điểm cũ. Backend của nhóm cố tình không biến unknown unsigned raw scan thành attendance event mới. Signed offline import giải quyết phần trust bằng cryptographic evidence và policy, nhưng để vận hành offline hoàn chỉnh vẫn cần một edge device được quản lý tốt.

Điểm chung của các ví dụ này là **hãy lần theo đường đi khi có lỗi**. Một sơ đồ happy path chỉ cho thấy thành phần nào gọi thành phần nào. Tình huống mất mạng, crash, controller timeout hoặc duplicate request mới cho thấy lựa chọn đó có giữ đúng điều kiện an toàn hay không.

### 4.3 Khi nào nên đổi pattern hoặc tăng mức abstraction?

Với turnstile, nếu từ simulator chuyển sang một hãng controller thật, **Adapter** vẫn phù hợp. Nhóm bổ sung adapter mới, kiểm tra cách nó map response sang các trạng thái chung, rồi đổi provider binding. Nhưng nếu controller chỉ xác nhận “đã nhận command”, không thể xác nhận “đã mở khóa”, ta phải xem lại `ITurnstilePort` và ý nghĩa của `UNLOCK_CONFIRMED`. Không nên ép dữ liệu của vendor vào contract cũ nếu điều đó làm sai nghĩa.

Nếu có nhiều hãng hardware và mỗi hãng đi kèm command client, health reader, configuration validator và maintenance client phải tương thích với nhau, **Abstract Factory** có thể có ích. Nó giúp tạo đúng một bộ object cùng họ. Nhưng nếu vẫn chỉ có một khả năng `unlockTurnstile`, một NestJS provider đơn giản thường đủ. Factory không có giá trị chỉ vì ta có thể viết thêm một class tên `Factory`.

Với QR, nếu chỉ có legacy compatibility và database-backed mode, conditional delegation còn chấp nhận được. Nếu TMC mở rộng sang NFC, employee badge hay những phương thức có challenge-response, **Strategy** có thể giúp tách từng cách kiểm tra credential. Nhưng trước khi thiết kế common interface, phải xác định rõ output và mức độ tin cậy của từng credential. Không được đánh đồng “chữ ký đúng” với “được phép vào”, hoặc coi mọi implementation đều có replay guarantee giống nhau.

**Facade** trở nên hữu ích khi nhiều consumer khác nhau phải tự điều phối cùng một chuỗi service để hoàn thành use case. Lúc đó facade giảm sự trùng lặp và tập trung orchestration. Nếu hiện tại controller gọi thẳng một service đã rõ nhiệm vụ, thêm một lớp `Facade` chỉ chuyển tiếp lời gọi thì chưa giúp gì nhiều.

**Repository hoặc Unit of Work** sâu hơn có thể hữu ích nếu backend thực sự muốn tách domain logic khỏi Sequelize hoặc hỗ trợ nhiều persistence engine. Tuy nhiên, điều đó đòi hỏi abstraction phải biểu diễn được transaction, row locking và atomic consume. Một repository interface quá chung chung nhưng không giữ được tính nguyên tử lại làm thiết kế yếu đi. Vấn đề không phải tách được bao nhiêu dependency, mà là tách đúng chỗ và không đánh mất những guarantee đang cần.

### 4.4 Những giới hạn hiện tại cũng là một phần của thiết kế

Một thiết kế tốt cần được đánh giá bằng những gì nó thực sự làm được. Với TMC, các ranh giới hiện tại khá rõ:

| Chủ đề | Code hiện tại cho thấy | Muốn tuyên bố production-ready cần thêm gì? |
| --- | --- | --- |
| Online scan | Request claim bền vững, transaction cho QR và access event, dispatch claim riêng | Test trên deployment thực, concurrency và controller thật |
| Dynamic QR | JWT presentation ngắn hạn, có chữ ký và consume một lần trong database mode | Quản lý và rotate signing key, thiết lập credential an toàn, giám sát clock |
| Physical gate | `ITurnstilePort` cùng simulator | Adapter thật, protocol ACK rõ nghĩa, thử nghiệm lỗi phần cứng |
| Kiosk authentication | Kiểm tra station/QR, nhưng live scan API chưa có authenticated device guard | Cấp danh tính và credential cho kiosk, scope theo station, revoke khi cần |
| Flutter offline queue | Lưu raw request trong memory, giữ context station và endpoint | Durable local journal và edge workflow đáng tin cậy |
| Signed offline import | Ed25519 verification, policy checks, deduplication trong backend | Trusted edge signer, bảo vệ khóa và nhật ký sequence thực tế |
| HR export | Truy vấn theo tháng và mock acknowledgement | Durable outbox, HR adapter thật, Batch ID ổn định và dedup phía nhận |
| Performance | Synthetic timing và các test backend đã được ghi lại | End-to-end load test sát điều kiện hai nhà máy và controller thật |
| Recovery/deployment | Một core deployment boundary và state quan trọng lưu trong database | Kiểm chứng backup, restore, monitoring, availability và site outage |

Các giới hạn này không phủ nhận giá trị của phần đã làm. Chúng giúp ta nói chính xác phần nào là **design intent**, phần nào là **implemented behavior**, và phần nào đã có **verification evidence**. Một ADR có thể đưa ra lựa chọn kiến trúc hợp lý dù code chưa hiện thực hết. Một test pass có thể xác nhận transaction logic nhưng chưa xác nhận hardware thật. Nói đúng ranh giới là cách đánh giá chuyên nghiệp hơn việc gộp tất cả thành “đã hoàn thành”.

Cần đặc biệt phân biệt **thiếu implementation** với **quyết định cố ý**. `LegacyOfflineSyncService` không cho phép raw request chưa được xác thực tạo attendance event mới; đó là một trust policy có chủ đích. Ngược lại, Flutter chưa có durable edge journal là một khoảng thiếu so với kiến trúc offline mục tiêu. Hai chuyện này khác nhau và cần được giải thích khác nhau.

### 4.5 Tự suy luận khi gặp một câu hỏi kiến trúc chưa từng chuẩn bị

Giả sử có người hỏi: “Sao không dùng Microservices?” Đừng bắt đầu bằng câu “vì Microservices phức tạp”. Hãy xác định lợi ích mà người hỏi muốn có: độc lập deployment, scaling hay ownership. Sau đó liên hệ với hệ thống đang thiết kế. Access scan cần nhiều bước database phối hợp nguyên tử; tách các bước đó thành network service sẽ phải giải quyết distributed consistency và nhiều failure mode hơn. Với yêu cầu hiện tại, Modular Monolith đủ khả năng tách trách nhiệm trong code mà chưa phát sinh chi phí vận hành phân tán. Nếu quy mô hoặc tổ chức thay đổi, quyết định có thể được xem xét lại.

Nếu được hỏi: “Chỉ có một simulator thì cần interface làm gì?”, hãy trả lời dựa trên boundary. Đây là điểm tích hợp với hardware ngoài, một thành phần được kỳ vọng sẽ thay khi triển khai thật. Interface giúp giữ ổn định access policy, thay adapter và kiểm tra controller outcome trong test. Nhưng thay adapter phải tuân thủ behavioral contract. Đó là lúc câu trả lời nối được Adapter với DIP, OCP và LSP.

Nếu có người hỏi: “Mất mạng thì sao không nhận offline scan trước, xác minh sau?”, hãy bắt đầu từ nguồn tin cậy. Một raw request được gửi lên muộn không tự chứng minh nó được tạo đúng lúc, từ đúng station hay dựa trên policy hợp lệ. Backend đang phân biệt việc reconcile request đã commit với việc import signed historical evidence. Offline đầy đủ cần edge component có policy giới hạn thời gian, trusted key và journal bền vững. Đây là một lựa chọn security và reliability, đồng thời còn là một phần cần xây thêm.

Nếu câu hỏi là: “JWT có chữ ký rồi sao còn cần database consume?”, cần chỉ ra rằng chữ ký bảo vệ authenticity và integrity của token, **không tự chống được việc phát lại một token hợp lệ**. Database-backed QR dùng expiry, unique `jti`, single-use consume và kiểm tra quyền truy cập tại thời điểm scan. Ngay cả như vậy, người lấy được token trước chủ sở hữu vẫn có thể cố sử dụng nó trong thời gian token còn hiệu lực. Không nên diễn đạt QR security như một cơ chế tuyệt đối chỉ nhờ một thuật toán.

Nếu được hỏi: “Đã đạt yêu cầu dưới hai giây chưa?”, nên tách target và evidence. Hai giây là mục tiêu với tải cụ thể và bao gồm kết quả trả về cho kiosk. Benchmark synthetic hiện tại dùng mock persistence và delay giả lập nên không chứng minh được toàn bộ SLA ở nhà máy. Muốn xác nhận, phải đo end-to-end dưới representative load, database, network và controller phù hợp. Nói rõ phạm vi test cho thấy nhóm hiểu cả kỹ thuật lẫn giới hạn của bằng chứng.

Có một cách suy nghĩ có thể dùng cho nhiều câu hỏi: **xác định yêu cầu, nêu cơ chế hiện tại, so sánh phương án khả thi, phân tích trường hợp lỗi và đánh đổi, rồi chỉ ra điều kiện khiến lựa chọn phải thay đổi**. Đó không phải một đoạn trả lời cần học thuộc; đó là trình tự giúp ta tự xây lập luận.

### 4.6 Nhìn toàn bộ kiến trúc như một lời giải thích liền mạch

TMC cần kiểm soát người ra vào ở hai nhà máy và giữ được dữ liệu attendance đáng tin cậy, kể cả khi kiosk gửi lại request hoặc hệ thống bên ngoài gặp lỗi. Nhóm chọn Modular Monolith vì luồng xử lý scan có nhiều bước cần phối hợp trực tiếp với PostgreSQL, trong khi nhu cầu deployment và scaling độc lập của từng module chưa đủ lớn để biện minh cho Microservices.

Khi nhận scan, backend kiểm tra station, credential và quyền truy cập. Mỗi request có danh tính ổn định để các lần retry không trở thành những transaction mới. Các thay đổi quan trọng như QR consume và access-event persistence nằm trong database transaction. Sau khi commit, backend mới claim và gửi lệnh điều khiển turnstile. Kết quả chưa rõ sẽ được giữ là chưa rõ, thay vì tùy tiện retry một tác động vật lý có thể đã xảy ra.

Code được chia thành những service với trách nhiệm khác nhau: live scan, query, offline sync và HR export. Những điểm tích hợp dễ thay đổi được đặt sau interface phù hợp, nhất là turnstile control và credential validation. Cách làm này hỗ trợ DIP và OCP; ISP giúp contract vừa với nhu cầu của từng consumer; LSP nhắc rằng thay implementation phải giữ đúng ý nghĩa hành vi. Frontend áp dụng sự phân tách tương tự bằng controller, repository, narrow source interface và Riverpod.

Hệ thống vẫn có những phần giới hạn. Database-backed dynamic QR có cơ chế an toàn mạnh hơn legacy demo mode. Signed offline import khác với raw Flutter queue; queue hiện tại chưa phải một edge agent có durable journal. HR/Payroll delivery và turnstile thật vẫn được mô phỏng. Test đã chứng minh một số hành vi nhất quán và bảo mật, nhưng chưa chứng minh toàn bộ điều kiện production về hardware, offline availability hay peak-load performance.

Nếu yêu cầu thay đổi, kiến trúc cũng phải được đánh giá lại đúng chỗ. Reporting nặng và vận hành độc lập có thể cần worker hoặc service riêng. Nhiều hãng turnstile có thể cần thêm adapter hoặc một factory family. Offline gate operation thực sự cần trusted edge agent và evidence bền vững. Nhưng dù đổi giải pháp, một nguyên tắc vẫn cần giữ: **mỗi lần truy cập phải có danh tính request đáng tin, quyết định được ghi nhận nhất quán, và tác động vật lý chưa rõ kết quả không được xử lý như một database write có thể retry tùy ý**.

---

### Nguồn để đối chiếu khi cần

Tài liệu này dựa trên Milestone 2 report và snapshot source mới nhất mà nhóm đã tải lên. Những file dưới đây giúp tìm lại đúng implementation khi cần kiểm chứng một khái niệm. Đường dẫn là đường dẫn tương đối trong từng repository.

| Chủ đề | Nguồn chính |
| --- | --- |
| Requirements, architecture views, ADR, so sánh architecture styles | Milestone 2 report, phần 1 đến 7 |
| Live scan, transaction, idempotency, dispatch | `backend/src/modules/attendance-event/access-scan.service.ts`, `scan-request-fingerprint.ts` |
| Database claims và event storage | `backend/sequelize/migrations/010-create-access-events.js`, `011-create-access-scan-requests.js`, `012-add-turnstile-dispatch-claim.js` |
| Dynamic QR và legacy QR | `backend/src/modules/user-qr/sequelize-qr-credentials.ts`, `legacy-qr-credentials.ts`, `user-qr.service.ts` |
| Turnstile abstraction và contract tests | `backend/src/adapters/turnstile/turnstile.port.ts`, `turnstile-simulator.adapter.ts`, `turnstile.contract.spec.ts` |
| Hai offline protocols | `backend/src/modules/attendance-event/offline-sync.service.ts`, `legacy-offline-sync.service.ts`, `offline-evidence.ts` |
| Backend security | `backend/src/modules/auth/`, `backend/src/modules/users/` |
| HR export | `backend/src/modules/attendance-event/hr-export.service.ts` |
| PostgreSQL E2E evidence | `backend/test/attendance-postgres.e2e-spec.ts`, `backend/docs/architecture/M2_INTEGRATION_FIX_EVIDENCE.md` |
| Flutter controller, repository, providers | `frontend/lib/`, đặc biệt các phần dynamic QR, gate station, networking và endpoint settings |
| SOLID evidence notes | `backend/docs/architecture/SOLID_BACKEND_EVIDENCE.md` |

Bản hướng dẫn này dùng snapshot frontend `45ad820` và backend `60b8d1d`. Những claim về test được hiểu là kết quả ghi nhận trong repository, không phải kết quả chạy lại độc lập khi biên soạn tài liệu.
