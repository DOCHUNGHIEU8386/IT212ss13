# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## HỆ THỐNG QUẢN LÝ KHÁCH SẠN (HOTEL MANAGEMENT SYSTEM - HMS)

**Mã tài liệu:** HMS-SRS-V1.0  
**Phiên bản:** 1.0  
**Ngày phát hành:** 06/07/2026  
**Trạng thái:** Hoàn thiện (Final)  
**Tác giả:** Senior System Analyst & IT Consultant  

---

## MỤC LỤC
1. [GIỚI THIỆU (INTRODUCTION)](#1-giới-thiệu-introduction)
   - 1.1 Mục đích (Purpose)
   - 1.2 Quy ước tài liệu (Document Conventions)
   - 1.3 Đối tượng độc giả và Gợi ý đọc (Intended Audience and Reading Suggestions)
   - 1.4 Phạm vi sản phẩm (Product Scope)
   - 1.5 Tài liệu tham khảo (References)
2. [MÔ TẢ TỔNG QUAN (OVERALL DESCRIPTION)](#2-mô-tả-tổng-quan-overall-description)
   - 2.1 Góc nhìn sản phẩm (Product Perspective)
   - 2.2 Các mục tiêu kinh doanh (Business Objectives)
   - 2.3 Các nhóm người dùng và Đặc điểm (User Classes and Characteristics)
   - 2.4 Môi trường vận hành (Operating Environment)
   - 2.5 Ràng buộc thiết kế và triển khai (Design and Implementation Constraints)
   - 2.6 Giả định và Phụ thuộc (Assumptions and Dependencies)
3. [TÁC NHÂN HỆ THỐNG (ACTORS)](#3-tác-nhân-hệ-thống-actors)
   - 3.1 Khách hàng (Guest)
   - 3.2 Nhân viên lễ tân (Receptionist)
   - 3.3 Quản lý khách sạn (Hotel Manager)
4. [PHÂN HỆ HỆ THỐNG (MODULES)](#4-phân-hệ-hệ-thống-modules)
   - 4.1 Phân hệ Đặt phòng & Quản lý phòng (Room Booking & Management Module)
   - 4.2 Phân hệ Dịch vụ & Thanh toán (Service & Billing Module)
   - 4.3 Phân hệ Báo cáo & Thống kê (Reporting & Analytics Module)
5. [YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)](#5-yêu-cầu-chức-năng-functional-requirements)
   - 5.1 Các tính năng chính của Phân hệ Đặt phòng
   - 5.2 Các tính năng chính của Phân hệ Dịch vụ & Thanh toán
   - 5.3 Các tính năng chính của Phân hệ Báo cáo & Thống kê
6. [DANH SÁCH USER STORIES](#6-danh-sách-user-stories)
7. [SƠ ĐỒ HỆ THỐNG (DIAGRAMS)](#7-sơ-đồ-hệ-thống-diagrams)
   - 7.1 Sơ đồ Use Case (Use Case Diagram)
   - 7.2 Sơ đồ hoạt động (Activity Diagram - Đặt phòng & Check-in)
   - 7.3 Sơ đồ tuần tự (Sequence Diagram - Check-out & Thanh toán)
   - 7.4 Sơ đồ lớp (Class Diagram)
   - 7.5 Sơ đồ mối quan hệ thực thể (Entity Relationship Diagram - ERD)
   - 7.6 Sơ đồ kiến trúc hệ thống (System Architecture Diagram)
8. [YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)](#8-yêu-cầu-phi-chức-năng-non-functional-requirements)
   - 8.1 Hiệu năng (Performance)
   - 8.2 An toàn và Bảo mật (Safety & Security)
   - 8.3 Thuộc tính chất lượng phần mềm (Software Quality Attributes)
   - 8.4 Yêu cầu cơ sở dữ liệu (Database Requirements)
9. [KẾT LUẬN (CONCLUSION)](#9-kết-luận-conclusion)

---

## 1. GIỚI THIỆU (INTRODUCTION)

### 1.1 Mục đích (Purpose)
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này định nghĩa các yêu cầu chức năng và phi chức năng cho hệ thống **Hotel Management System (HMS)**. Tài liệu được thiết kế nhằm cung cấp một cái nhìn chi tiết và nhất quán cho đội ngũ phát triển phần mềm, quản trị dự án, các bên liên quan (stakeholders) và đối tác kiểm thử nhằm đảm bảo hệ thống được xây dựng đúng mục tiêu kinh doanh và kỹ thuật.

### 1.2 Quy ước tài liệu (Document Conventions)
Tài liệu tuân thủ các chuẩn trình bày kỹ thuật phần mềm quốc tế:
- **Chuẩn cấu trúc:** IEEE Std 830-1998 (Software Requirements Specifications).
- **Mã hóa yêu cầu:** Mỗi yêu cầu chức năng sẽ được định danh theo định dạng `FR-[Module]-[STT]`. Ví dụ: `FR-BOOK-01`.
- **Mã hóa yêu cầu phi chức năng:** Định dạng `NFR-[Loại]-[STT]`. Ví dụ: `NFR-SEC-01`.
- **Từ khóa bắt buộc:** "Phải" (Must) chỉ các yêu cầu bắt buộc thực thi; "Nên" (Should) chỉ các yêu cầu khuyến nghị tối ưu hóa; "Có thể" (May) chỉ các tính năng bổ sung không bắt buộc.

### 1.3 Đối tượng độc giả và Gợi ý đọc (Intended Audience and Reading Suggestions)
- **Đội ngũ Phát triển (Developers/Architects):** Tập trung vào Phần 4 (Modules), Phần 5 (Yêu cầu chức năng), Phần 7 (Các sơ đồ kỹ thuật) và Phần 8 (Yêu cầu phi chức năng) để thiết kế cơ sở dữ liệu và viết mã nguồn.
- **Đội ngũ Kiểm thử (QA/QC):** Tập trung vào Phần 5 (Yêu cầu chức năng), Phần 6 (User Stories) để thiết kế các kịch bản kiểm thử (Test Cases).
- **Quản lý dự án & Khách hàng (Project Managers / Clients):** Tập trung vào Phần 1, 2 (Giới thiệu, Tổng quan và Mục tiêu) để đánh giá mức độ đáp ứng mục tiêu kinh doanh và tiến độ dự án.

### 1.4 Phạm vi sản phẩm (Product Scope)
Hệ thống HMS là một nền tảng quản lý khách sạn toàn diện chạy trên môi trường Web và Mobile. Hệ thống hỗ trợ tối ưu hóa quy trình từ khâu tìm kiếm, đặt phòng của khách hàng trực tuyến, đến quản lý vận hành nội bộ của lễ tân (nhận phòng, trả phòng, gọi dịch vụ phòng) và cung cấp các công cụ báo cáo phân tích nâng cao cho ban quản lý khách sạn. Hệ thống không bao gồm các chức năng quản lý chuỗi cung ứng vật tư lớn hoặc hệ thống kế toán doanh nghiệp chuyên sâu (sẽ được tích hợp qua API bên thứ ba).

### 1.5 Tài liệu tham khảo (References)
- IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements Specifications.
- Tài liệu khảo sát quy trình vận hành khách sạn tiêu chuẩn 4-5 sao.
- Các tài liệu API tích hợp cổng thanh toán VNPay/Stripe và hệ thống gửi Mail (SendGrid).

---

## 2. MÔ TẢ TỔNG QUAN (OVERALL DESCRIPTION)

### 2.1 Góc nhìn sản phẩm (Product Perspective)
HMS là một hệ thống phần mềm độc lập tích hợp hướng dịch vụ (SOA). Hệ thống sẽ tương tác với các hệ thống bên ngoài bao gồm:
- **Cổng thanh toán điện tử:** VNPay, MoMo, Stripe để xử lý giao dịch đặt cọc và thanh toán hóa đơn trực tuyến.
- **Hệ thống gửi thông báo:** SendGrid API (Email) và Twilio (SMS/Zalo ZNS) để tự động gửi thông tin xác nhận đặt phòng và mã khóa điện tử.

```
+-------------------------------------------------------------+
|               Hotel Management System (HMS)                 |
|                                                             |
|   +---------------+     +---------------+     +---------+   |
|   | Room Booking  |     |  Billing &    |     | Report  |   |
|   |  & Inventory  |     |   Services    |     |  System |   |
|   +-------+-------+     +-------+-------+     +----+----+   |
+-----------|---------------------|------------------|--------+
            |                     |                  |
   [Third-Party Mail]      [Payment Gateway]   [Local Database]
```

### 2.2 Các mục tiêu kinh doanh (Business Objectives)
- **Tự động hóa vận hành:** Giảm thời gian thực hiện thủ tục Check-in/Check-out của lễ tân xuống dưới 2 phút/khách hàng.
- **Tối ưu doanh thu:** Tăng tỷ lệ lấp đầy phòng (Occupancy Rate) thông qua hệ thống đặt phòng trực tuyến 24/7 mượt mà và cập nhật trạng thái thời gian thực (Real-time).
- **Nâng cao trải nghiệm khách hàng:** Cung cấp giải pháp tự chọn dịch vụ phòng (spa, ẩm thực, giặt là) ngay trên ứng dụng di động của khách hàng.
- **Quản lý minh bạch:** Cung cấp số liệu báo cáo doanh thu và công suất phòng chính xác tuyệt đối theo thời gian thực cho nhà quản lý.

### 2.3 Các nhóm người dùng và Đặc điểm (User Classes and Characteristics)
- **Khách hàng (Guest):** Chiếm số lượng lớn nhất. Yêu cầu giao diện thân thiện trên thiết bị di động, thao tác nhanh gọn, bảo mật thông tin cá nhân và thẻ tín dụng.
- **Nhân viên lễ tân (Receptionist):** Sử dụng hệ thống liên tục hàng ngày trên máy tính bàn hoặc tablet. Cần giao diện trực quan, hiển thị trực quan sơ đồ phòng dưới dạng lưới (Grid), thao tác nhanh và phản hồi tức thời.
- **Quản lý khách sạn (Hotel Manager):** Truy cập hệ thống để xem các báo cáo trực quan, cấu hình giá phòng và quản lý nhân sự. Cần các biểu đồ phân tích xu hướng trực quan và độ chính xác dữ liệu cao.

### 2.4 Môi trường vận hành (Operating Environment)
- **Hệ điều hành máy chủ:** Ubuntu Server 22.04 LTS trở lên hoặc AWS Managed Container Service.
- **Ứng dụng phía Khách hàng:** Chạy tốt trên các trình duyệt phổ biến (Chrome, Safari, Firefox, Edge) và ứng dụng di động trên iOS 15+, Android 10+.
- **Ứng dụng phía Nội bộ (Lễ tân/Quản lý):** Web Responsive tối ưu hóa tốt nhất trên màn hình Desktop (độ phân giải từ 1920x1080) và máy tính bảng (Tablet).

### 2.5 Ràng buộc thiết kế và triển khai (Design and Implementation Constraints)
- **Ngôn ngữ phát triển:** Backend sử dụng Node.js (TypeScript) hoặc Java Spring Boot. Frontend sử dụng React/Next.js.
- **Cơ sở dữ liệu:** Hệ quản trị cơ sở dữ liệu quan hệ PostgreSQL để lưu trữ thông tin giao dịch, kết hợp với Redis làm bộ nhớ đệm (Cache) cho danh mục phòng trống.
- **Tuân thủ quy định:** Phải tuân thủ tiêu chuẩn an toàn dữ liệu thẻ PCI-DSS khi tích hợp thanh toán và luật an toàn thông tin mạng của Việt Nam.

### 2.6 Giả định và Phụ thuộc (Assumptions and Dependencies)
- Giả định rằng hệ thống điện lưới và mạng Internet tại khách sạn luôn hoạt động ổn định với băng thông tối thiểu 100 Mbps.
- Phụ thuộc vào sự ổn định của API các cổng thanh toán bên thứ ba. Nếu các cổng này bảo trì, tính năng thanh toán trực tuyến sẽ tạm thời chuyển hướng sang thanh toán tại quầy.

---

## 3. TÁC NHÂN HỆ THỐNG (ACTORS)

Hệ thống quản lý khách sạn HMS xác định 3 tác nhân chính tương tác trực tiếp với hệ thống:

| STT | Tác nhân (Actor) | Mô tả vai trò | Quyền hạn chính trên hệ thống |
| :--- | :--- | :--- | :--- |
| 1 | **Khách hàng (Guest)** | Người sử dụng dịch vụ của khách sạn | - Tìm kiếm phòng trống.<br>- Thực hiện đặt phòng trực tuyến.<br>- Gọi dịch vụ phòng (ẩm thực, spa, giặt là).<br>- Xem lịch sử đặt phòng & hóa đơn.<br>- Đánh giá chất lượng dịch vụ. |
| 2 | **Nhân viên lễ tân (Receptionist)** | Nhân viên trực tiếp xử lý thủ tục hành chính tại khách sạn | - Tạo và điều chỉnh đặt phòng tại quầy.<br>- Xử lý thủ tục nhận phòng (Check-in) & trả phòng (Check-out).<br>- Gán phòng trực tiếp cho khách.<br>- Tiếp nhận và cập nhật yêu cầu dịch vụ của khách hàng.<br>- Thu tiền và in hóa đơn thanh toán. |
| 3 | **Quản lý khách sạn (Hotel Manager)** | Người giám sát toàn bộ hoạt động kinh doanh của khách sạn | - Quản lý cấu hình phòng (số lượng, loại phòng, giá bán theo mùa).<br>- Quản lý danh mục dịch vụ & giá dịch vụ.<br>- Quản lý tài khoản và phân quyền nhân viên.<br>- Truy cập các báo cáo doanh thu, công suất phòng và hiệu suất làm việc của nhân viên. |

---

## 4. PHÂN HỆ HỆ THỐNG (MODULES)

Hệ thống được thiết kế dạng module hóa cao nhằm đảm bảo tính dễ bảo trì và mở rộng. Có 3 phân hệ cốt lõi:

```
                      +-----------------------------+
                      |    Hệ thống HMS Core        |
                      +--------------+--------------+
                                     |
         +---------------------------+---------------------------+
         |                           |                           |
+--------v--------+         +--------v--------+         +--------v--------+
|  Phân hệ 1:     |         |  Phân hệ 2:     |         |  Phân hệ 3:     |
|  Đặt phòng &    |         |  Dịch vụ &      |         |  Báo cáo &      |
|  Quản lý phòng  |         |  Thanh toán     |         |  Thống kê       |
+-----------------+         +-----------------+         +-----------------+
```

### 4.1 Phân hệ Đặt phòng & Quản lý phòng (Room Booking & Management Module)
Chịu trách nhiệm quản lý vòng đời của phòng khách sạn và các giao dịch đặt phòng.
- **Trạng thái phòng:** Quản lý tự động các trạng thái: *Trống sạch (Available/Clean)*, *Đang ở (Occupied)*, *Trống bẩn cần dọn (Dirty)*, *Bảo trì (Maintenance)*.
- **Đặt phòng:** Tiếp nhận thông tin ngày nhận/trả phòng, số lượng khách, loại phòng yêu cầu. Hệ thống tự động khóa phòng tạm thời để tránh xung đột đặt phòng trùng (Overbooking).
- **Check-in/Check-out:** Xác thực thông tin khách hàng, chụp ảnh giấy tờ tùy thân (CCCD/Hộ chiếu), gán phòng thực tế và kích hoạt thẻ từ phòng (hoặc mã khóa số).

### 4.2 Phân hệ Dịch vụ & Thanh toán (Service & Billing Module)
Quản lý các dịch vụ gia tăng khách sạn cung cấp và tích hợp xử lý giao dịch tài chính.
- **Quản lý dịch vụ:** Cung cấp menu số cho khách hàng đặt đồ ăn tại phòng (Room Service), đặt lịch spa, đặt xe đưa đón, giặt là.
- **Hóa đơn tổng hợp (Folio):** Tự động gom tất cả các khoản chi phí phát sinh (tiền phòng, tiền dịch vụ, phí tổn thất nếu có) vào một hóa đơn duy nhất liên kết với mã đặt phòng.
- **Cổng thanh toán:** Liên kết trực tiếp các API ngân hàng và ví điện tử, cập nhật trạng thái thanh toán thời gian thực và tự động tạo file hóa đơn điện tử PDF.

### 4.3 Phân hệ Báo cáo & Thống kê (Reporting & Analytics Module)
Cung cấp bức tranh toàn cảnh về hoạt động kinh doanh cho cấp quản lý.
- **Báo cáo tài chính:** Thống kê doanh thu theo ngày, tuần, tháng, quý; chi tiết doanh thu theo từng mảng (phòng, nhà hàng, spa).
- **Báo cáo vận hành:** Công suất sử dụng phòng trung bình (Occupancy Rate), chỉ số doanh thu trên mỗi phòng sẵn có (RevPAR), thời gian xử lý thủ tục trung bình của nhân viên.
- **Trực quan hóa dữ liệu:** Hiển thị biểu đồ cột, biểu đồ đường trực quan sinh động trên dashboard quản trị.

---

## 5. YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)

### 5.1 Các tính năng chính của Phân hệ Đặt phòng & Quản lý phòng

#### FR-BOOK-01: Tìm phòng trống trực tuyến (Khách hàng)
- **Mô tả:** Khách hàng nhập ngày Check-in, Check-out và số lượng khách để tìm kiếm các phòng còn trống.
- **Đầu vào:** Ngày nhận phòng (Date), Ngày trả phòng (Date), Số lượng người lớn (Int), Số lượng trẻ em (Int).
- **Xử lý:** Hệ thống truy vấn cơ sở dữ liệu phòng, đối chiếu với lịch đặt phòng hiện có để lọc ra danh sách loại phòng phù hợp còn chỗ sạch.
- **Đầu ra:** Danh sách các phòng trống kèm theo ảnh, mô tả chi tiết, tiện ích và giá tiền tương ứng.

#### FR-BOOK-02: Đặt phòng trực tuyến & Thanh toán cọc (Khách hàng / Hệ thống)
- **Mô tả:** Khách hàng tiến hành giữ phòng và thanh toán đặt cọc 50% hoặc 100% giá trị phòng để hoàn tất đặt chỗ.
- **Đầu vào:** Loại phòng đã chọn, thông tin cá nhân khách hàng (họ tên, số điện thoại, email, số định danh), phương thức thanh toán.
- **Xử lý:** 
  1. Giữ phòng tạm thời trong 10 phút.
  2. Tạo mã giao dịch và gọi API cổng thanh toán.
  3. Sau khi nhận phản hồi thanh toán thành công, cập nhật trạng thái phòng thành "Đã đặt trước" (Reserved).
- **Đầu ra:** Mã đặt phòng (Booking Code) gửi qua Email và SMS kèm hóa đơn đặt cọc.

#### FR-BOOK-03: Nhận phòng tại quầy - Check-in (Lễ tân)
- **Mô tả:** Lễ tân tiếp đón khách hàng, thực hiện quét giấy tờ tùy thân và bàn giao phòng.
- **Đầu vào:** Mã đặt phòng hoặc số điện thoại của khách, Số định danh cá nhân (CCCD/Hộ chiếu).
- **Xử lý:** 
  1. Tìm kiếm thông tin đặt phòng trên hệ thống.
  2. Xác minh thông tin khớp với giấy tờ tùy thân.
  3. Gán số phòng cụ thể (Room Assignment) từ danh sách phòng "Trống sạch".
  4. Cập nhật trạng thái đặt phòng thành "Đã nhận phòng" (Checked-in) và trạng thái phòng thành "Đang ở" (Occupied).
- **Đầu ra:** Cấp thẻ khóa phòng vật lý hoặc gửi mã PIN mở cửa phòng cho khách.

---

### 5.2 Các tính năng chính của Phân hệ Dịch vụ & Thanh toán

#### FR-SERV-01: Yêu cầu dịch vụ phòng trực tuyến (Khách hàng)
- **Mô tả:** Khách hàng tại phòng quét mã QR hoặc đăng nhập app để gọi đồ ăn, đồ uống hoặc dịch vụ dọn phòng.
- **Đầu vào:** Số phòng, mã dịch vụ chọn từ menu số, số lượng.
- **Xử lý:** Hệ thống kiểm tra số phòng đang ở, tạo Order dịch vụ và chuyển tiếp yêu cầu đến màn hình xử lý của bộ phận tương ứng (Nhà bếp/Buồng phòng).
- **Đầu ra:** Xác nhận đơn đặt dịch vụ thành công, thông báo thời gian dự kiến hoàn thành.

#### FR-SERV-02: Check-out và Tính hóa đơn tổng hợp (Lễ tân / Hệ thống)
- **Mô tả:** Tổng hợp toàn bộ chi phí tiền phòng và các dịch vụ phát sinh trong quá trình lưu trú của khách hàng để thanh toán và trả phòng.
- **Đầu vào:** Số phòng cần Check-out.
- **Xử lý:**
  1. Truy vấn các đơn hàng dịch vụ chưa thanh toán liên kết với mã đặt phòng này.
  2. Cộng dồn tiền phòng thực tế và các phụ thu (nếu có, ví dụ: check-out muộn, hỏng đồ dùng).
  3. Áp dụng mã giảm giá/khấu trừ đặt cọc ban đầu.
  4. Tính toán tổng số tiền cần thanh toán cuối cùng.
- **Đầu ra:** Hóa đơn chi tiết (Invoice Folio) hiển thị trên màn hình lễ tân và gửi bản nháp điện tử cho khách hàng xác nhận.

#### FR-SERV-03: Xác nhận thanh toán & In hóa đơn (Lễ tân / Hệ thống)
- **Mô tả:** Ghi nhận khoản thanh toán cuối cùng từ khách hàng và xuất hóa đơn VAT điện tử.
- **Đầu vào:** Phương thức thanh toán (Tiền mặt, thẻ ngân hàng, cổng thanh toán trực tuyến).
- **Xử lý:** Hệ thống ghi nhận trạng thái hóa đơn là "Đã thanh toán" (Paid), chuyển trạng thái đặt phòng thành "Đã hoàn thành" (Completed), đồng thời đổi trạng thái phòng vật lý thành "Trống bẩn cần dọn" (Dirty).
- **Đầu ra:** Hóa đơn VAT in nhiệt tại quầy và hóa đơn điện tử gửi về email khách hàng.

---

### 5.3 Các tính năng chính của Phân hệ Báo cáo & Thống kê

#### FR-REP-01: Báo cáo công suất sử dụng phòng (Quản lý)
- **Mô tả:** Cung cấp thông tin chi tiết về tỷ lệ lấp đầy phòng theo thời gian thực hoặc theo khoảng ngày lựa chọn.
- **Đầu vào:** Khoảng thời gian cần báo cáo (Từ ngày ... Đến ngày ...).
- **Xử lý:** Tính công thức: `Tỷ lệ lấp đầy (%) = (Tổng số đêm phòng đã bán / Tổng số đêm phòng sẵn có) * 100`.
- **Đầu ra:** Báo cáo dạng bảng dữ liệu kèm biểu đồ đường (Line Chart) thể hiện xu hướng biến động.

#### FR-REP-02: Báo cáo doanh thu tài chính (Quản lý)
- **Mô tả:** Thống kê doanh thu của khách sạn phân tích theo các nguồn thu khác nhau.
- **Đầu vào:** Khoảng thời gian báo cáo, bộ lọc theo phân loại doanh thu (Tiền phòng, nhà hàng, spa, dịch vụ khác).
- **Xử lý:** Truy vấn toàn bộ hóa đơn trạng thái "Đã thanh toán" trong kỳ để tính tổng tiền và chi tiết hóa theo danh mục.
- **Đầu ra:** Biểu đồ tròn (Pie Chart) thể hiện tỷ trọng doanh thu và báo cáo xuất ra định dạng Excel/PDF.

---

## 6. DANH SÁCH USER STORIES

Dưới đây là các User Story đại diện cho các nhu cầu nghiệp vụ thực tế của các tác nhân:

### 6.1 Nhóm User Stories của Khách hàng (Guest)
*   **US-GUEST-01: Đặt phòng từ xa mượt mà**
    *   *Là một* Khách hàng bận rộn,
    *   *Tôi muốn* có thể tìm kiếm và đặt phòng trực tuyến bằng điện thoại di động trong vòng chưa đầy 5 phút,
    *   *Để tôi* chắc chắn có chỗ ở ưng ý trước chuyến đi mà không cần gọi điện thoại xác nhận.
    *   **Tiêu chí nghiệm thu (Acceptance Criteria):**
        *   Giao diện hiển thị danh sách phòng trống chính xác theo bộ lọc ngày nhập vào.
        *   Hệ thống cho phép thanh toán cọc bằng mã QR ngân hàng tiện lợi.
        *   Hệ thống gửi ngay email xác nhận đặt phòng kèm mã đặt chỗ dạng QR Code trong vòng 30 giây sau khi thanh toán thành công.

*   **US-GUEST-02: Tự đặt đồ ăn/dịch vụ tại phòng**
    *   *Là một* Khách hàng đang lưu trú tại phòng,
    *   *Tôi muốn* quét mã QR tại phòng để truy cập menu số và đặt món ăn hoặc gọi dịch vụ dọn phòng trực tiếp trên điện thoại của mình,
    *   *Để tôi* không phải gọi điện cho tổng đài nội bộ hoặc đợi nhân viên lên ghi phiếu.
    *   **Tiêu chí nghiệm thu:**
        *   Khách hàng không cần cài đặt app, chỉ cần quét mã QR tại phòng là tự động đăng nhập và xác định đúng số phòng.
        *   Sau khi gửi yêu cầu, khách hàng có thể theo dõi trạng thái đơn hàng (Đang chế biến -> Đang giao).

### 6.2 Nhóm User Stories của Nhân viên Lễ tân (Receptionist)
*   **US-RECP-01: Check-in nhanh giảm hàng chờ**
    *   *Là một* Nhân viên lễ tân trong khung giờ cao điểm,
    *   *Tôi muốn* hệ thống tự động tìm kiếm thông tin khách hàng bằng cách quét mã QR đặt phòng và trích xuất thông tin từ ảnh chụp căn cước công dân (OCR),
    *   *Để tôi* có thể thực hiện thủ tục nhận phòng (Check-in) nhanh chóng dưới 2 phút, giảm ùn tắc tại quầy.
    *   **Tiêu chí nghiệm thu:**
        *   Có chức năng quét mã QR trên màn hình quản lý lễ tân.
        *   Tích hợp công cụ chụp ảnh giấy tờ tùy thân của khách hàng và tự điền thông tin vào form lưu trú.
        *   Hiển thị danh sách phòng trống thực tế để kéo thả gán phòng chỉ bằng 1 click.

*   **US-RECP-02: Xem sơ đồ phòng trực quan**
    *   *Là một* Nhân viên lễ tân,
    *   *Tôi muốn* xem sơ đồ tổng thể toàn bộ các phòng của khách sạn dưới dạng lưới màu sắc phân loại theo trạng thái (Trống sạch, Trống bẩn, Đang ở, Bảo trì),
    *   *Để tôi* lập tức tư vấn phòng phù hợp nhất cho khách vãng lai (walk-in guest).
    *   **Tiêu chí nghiệm thu:**
        *   Sơ đồ trực quan cập nhật trạng thái phòng ngay lập tức khi có thay đổi (Real-time).
        *   Cho phép lọc nhanh các phòng theo tầng và theo loại phòng.

### 6.3 Nhóm User Stories của Quản lý Khách sạn (Hotel Manager)
*   **US-MGR-01: Điều chỉnh giá phòng linh hoạt**
    *   *Là một* Quản lý khách sạn,
    *   *Tôi muốn* thiết lập bảng giá phòng khác nhau cho các ngày trong tuần, cuối tuần và các dịp lễ Tết,
    *   *Để tôi* tối ưu hóa doanh thu theo quy luật cung cầu thị trường.
    *   **Tiêu chí nghiệm thu:**
        *   Có giao diện cấu hình lịch giá phòng (Dynamic Pricing Engine) trực quan.
        *   Hệ thống tự động áp dụng giá mới cho các lượt đặt phòng mới thực hiện trong khung ngày đã cấu hình.

*   **US-MGR-02: Báo cáo công suất phòng trực quan**
    *   *Là một* Quản lý khách sạn cần báo cáo số liệu cho ban hội đồng quản trị,
    *   *Tôi muốn* xuất báo cáo công suất sử dụng phòng và doanh thu chi tiết ra các biểu đồ trực quan,
    *   *Để tôi* đánh giá nhanh hiệu quả kinh doanh của tháng hiện tại so với cùng kỳ năm ngoái.
    *   **Tiêu chí nghiệm thu:**
        *   Dashboard hiển thị biểu đồ so sánh công suất phòng trực quan.
        *   Cho phép xuất file PDF chất lượng cao để in ấn hoặc gửi báo cáo trực tiếp qua email.

---

## 7. SƠ ĐỒ HỆ THỐNG (DIAGRAMS)

### 7.1 Sơ đồ Use Case (Use Case Diagram)
*Mô tả các mối quan hệ tương tác giữa 3 Tác nhân chính (Guest, Receptionist, Manager) với các tính năng nghiệp vụ cốt lõi trong hệ thống.*

```mermaid
graph LR
    %% Actors
    subgraph Actors [Các Tác nhân]
        Guest((Khách hàng))
        Receptionist((Lễ tân))
        Manager((Quản lý khách sạn))
    end

    %% System Boundary
    subgraph System [Hệ thống Quản lý Khách sạn - HMS]
        UC_Search[Tìm phòng trực tuyến]
        UC_Book[Đặt phòng & Đặt cọc]
        UC_CheckIn[Làm thủ tục Check-in]
        UC_CheckOut[Check-out & Thanh toán]
        UC_OrderService[Yêu cầu dịch vụ phòng]
        UC_ManageRooms[Quản lý sơ đồ phòng]
        UC_PriceConfig[Cấu hình giá & Dịch vụ]
        UC_Report[Xem báo cáo doanh thu]
    end

    %% Relations for Guest
    Guest --> UC_Search
    Guest --> UC_Book
    Guest --> UC_OrderService

    %% Relations for Receptionist
    Receptionist --> UC_Book
    Receptionist --> UC_CheckIn
    Receptionist --> UC_CheckOut
    Receptionist --> UC_OrderService
    Receptionist --> UC_ManageRooms

    %% Relations for Manager
    Manager --> UC_PriceConfig
    Manager --> UC_Report
    Manager --> UC_ManageRooms

    %% Styling
    style Guest fill:#f9f,stroke:#333,stroke-width:2px
    style Receptionist fill:#9f9,stroke:#333,stroke-width:2px
    style Manager fill:#9ff,stroke:#333,stroke-width:2px
    style UC_Search fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style UC_Book fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style UC_CheckIn fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style UC_CheckOut fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style UC_OrderService fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style UC_ManageRooms fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style UC_PriceConfig fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style UC_Report fill:#fff,stroke:#333,stroke-dasharray: 5 5
```

---

### 7.2 Sơ đồ hoạt động (Activity Diagram - Đặt phòng & Check-in)
*Mô tả luồng nghiệp vụ từ khi khách hàng tìm kiếm đặt phòng trực tuyến cho đến khi tới nhận phòng tại quầy lễ tân.*

```mermaid
graph TD
    Start([Bắt đầu]) --> Search[Khách hàng tìm kiếm phòng trống]
    Search --> CheckAvailable{Còn phòng trống?}
    
    CheckAvailable -- Không --> Suggest[Gợi ý phòng khác / Thay đổi ngày]
    Suggest --> Search
    
    CheckAvailable -- Có --> EnterInfo[Nhập thông tin đặt phòng & Chọn dịch vụ đi kèm]
    EnterInfo --> PayDeposit[Thực hiện thanh toán đặt cọc trực tuyến]
    
    PayDeposit --> PayVerify{Thanh toán thành công?}
    PayVerify -- Không --> NotifyFail[Thông báo giao dịch thất bại]
    NotifyFail --> PayDeposit
    
    PayVerify -- Có --> ConfirmBooking[Hệ thống xác nhận & Gửi Email mã QR Code]
    ConfirmBooking --> WaitArrival[Khách hàng tới khách sạn vào ngày Check-in]
    
    WaitArrival --> PresentQR[Khách xuất trình mã QR Code hoặc giấy tờ tùy thân]
    PresentQR --> RecScan[Lễ tân quét mã & Chụp ảnh CCCD xác thực]
    RecScan --> AssignRoom[Lễ tân chọn gán số phòng thực tế trống sạch]
    
    AssignRoom --> SystemUpdate[Hệ thống cập nhật trạng thái phòng: Đang ở]
    SystemUpdate --> IssueKey[Bàn giao khóa phòng cho Khách hàng]
    IssueKey --> End([Hoàn thành Check-in])
```

---

### 7.3 Sơ đồ tuần tự (Sequence Diagram - Check-out & Thanh toán)
*Mô tả luồng tương tác tuần tự theo thời gian giữa Khách hàng, Lễ tân, Hệ thống HMS và Cổng thanh toán trong quá trình trả phòng.*

```mermaid
sequenceDiagram
    autonumber
    actor Guest as Khách hàng
    actor Receptionist as Nhân viên Lễ tân
    participant System as Hệ thống HMS Core
    participant Gateway as Cổng Thanh Toán (VNPay/Stripe)

    Guest->>Receptionist: Yêu cầu trả phòng (Check-out) & Bàn giao khóa
    Receptionist->>System: Gửi yêu cầu check-out cho Số phòng (Room No)
    activate System
    System->>System: Tính toán tổng chi phí phòng lưu trú
    System->>System: Quét & gom các hóa đơn dịch vụ phòng chưa thanh toán
    System-->>Receptionist: Hiển thị hóa đơn chi tiết (Room charges, Mini-bar, Spa...)
    deactivate System
    
    Receptionist->>Guest: Trình hóa đơn chi tiết để Khách xác nhận
    Guest->>Receptionist: Xác nhận hóa đơn & Yêu cầu thanh toán qua Thẻ/QR
    
    Receptionist->>System: Chọn phương thức thanh toán điện tử & Tạo giao dịch
    activate System
    System->>Gateway: Gửi yêu cầu trừ tiền / Tạo mã QR thanh toán động
    activate Gateway
    Gateway-->>System: Trả về trạng thái: Giao dịch thành công (Paid)
    deactivate Gateway
    
    System->>System: Cập nhật trạng thái Booking là 'Hoàn thành'
    System->>System: Cập nhật trạng thái phòng vật lý là 'Cần dọn dẹp'
    System-->>Receptionist: Gửi tín hiệu hoàn tất & Cho phép in hóa đơn
    deactivate System
    
    Receptionist->>Guest: Gửi hóa đơn VAT điện tử & Chào tạm biệt
    Guest-->>Receptionist: Nhận hóa đơn & Rời khách sạn
```

---

### 7.4 Sơ đồ lớp (Class Diagram)
*Mô tả cấu trúc lớp dữ liệu bên trong hệ thống, bao gồm các thuộc tính, phương thức và mối quan hệ giữa chúng.*

```mermaid
classDiagram
    class User {
        +int userId
        +string username
        +string passwordHash
        +string role
        +login() bool
        +logout() bool
    }
    
    class Guest {
        +string fullName
        +string email
        +string phone
        +string identityCard
        +string address
        +viewBookingHistory() List~Booking~
        +makeBooking() Booking
    }
    
    class Staff {
        +string employeeCode
        +string position
        +double salary
        +performCheckIn(bookingId) bool
        +performCheckOut(bookingId) bool
    }
    
    class Room {
        +int roomId
        +string roomNumber
        +string roomType
        +double pricePerNight
        +string status
        +updateStatus(newStatus) bool
    }
    
    class Booking {
        +int bookingId
        +date checkInDate
        +date checkOutDate
        +double totalAmount
        +string status
        +createBooking() bool
        +cancelBooking() bool
    }
    
    class Invoice {
        +int invoiceId
        +date invoiceDate
        +double paymentAmount
        +string paymentMethod
        +string status
        +generateInvoice() FilePDF
        +processPayment() bool
    }
    
    class Service {
        +int serviceId
        +string serviceName
        +double price
        +string category
    }
    
    class ServiceOrder {
        +int orderId
        +int quantity
        +date orderDate
        +double totalCost
        +calculateTotal() double
    }

    %% Inheritance Relationships
    User <|-- Guest
    User <|-- Staff

    %% Association Relationships
    Guest "1" --> "*" Booking : thực hiện
    Staff "1" --> "*" Booking : quản lý
    Booking "1" --> "1..*" Room : bao gồm
    Booking "1" --> "1" Invoice : tạo ra
    Booking "1" --> "*" ServiceOrder : yêu cầu
    Service "1" --> "*" ServiceOrder : thuộc về
```

---

### 7.5 Sơ đồ mối quan hệ thực thể (Entity Relationship Diagram - ERD)
*Thiết kế cơ sở dữ liệu quan hệ cho HMS, định nghĩa cấu trúc bảng, khóa chính (PK), khóa ngoại (FK) và các quan hệ 1-n, 1-1.*

```mermaid
erDiagram
    USERS ||--o| GUESTS : "kết nối (is_a)"
    USERS ||--o| STAFFS : "kết nối (is_a)"
    GUESTS ||--o{ BOOKINGS : "thực hiện"
    STAFFS ||--o{ BOOKINGS : "quản lý"
    BOOKINGS ||--|{ BOOKING_DETAILS : "bao gồm"
    ROOMS ||--o{ BOOKING_DETAILS : "được đặt"
    BOOKINGS ||--|| INVOICES : "xuất hóa đơn"
    BOOKINGS ||--o{ SERVICE_ORDERS : "phát sinh"
    SERVICES ||--o{ SERVICE_ORDERS : "được gọi"

    USERS {
        int user_id PK
        string username
        string password_hash
        string role
        datetime created_at
    }
    GUESTS {
        int guest_id PK, FK
        string full_name
        string email
        string phone
        string identity_card
        string address
    }
    STAFFS {
        int staff_id PK, FK
        string employee_code
        string full_name
        string position
        string phone
        double salary
    }
    ROOMS {
        int room_id PK
        string room_number
        string room_type
        double price_per_night
        string status
        string description
    }
    BOOKINGS {
        int booking_id PK
        int guest_id FK
        int staff_id FK
        date booking_date
        date check_in_date
        date check_out_date
        double total_amount
        string status
    }
    BOOKING_DETAILS {
        int booking_detail_id PK
        int booking_id FK
        int room_id FK
        double actual_price
    }
    INVOICES {
        int invoice_id PK
        int booking_id FK
        date invoice_date
        double payment_amount
        string payment_method
        string status
    }
    SERVICES {
        int service_id PK
        string service_name
        double price
        string category
    }
    SERVICE_ORDERS {
        int order_id PK
        int booking_id FK
        int service_id FK
        int quantity
        date order_date
        double total_price
    }
```

---

### 7.6 Sơ đồ kiến trúc hệ thống (System Architecture Diagram)
*Bản thiết kế kiến trúc phần mềm 4 lớp (Multi-tier Architecture) đảm bảo khả năng chịu tải, mở rộng và bảo mật thông tin.*

```mermaid
graph TB
    subgraph Client_Layer [Lớp Giao Diện - UI Clients]
        GuestApp[Web/Mobile App cho Khách hàng]
        StaffPortal[Cổng thông tin Lễ tân - Desktop/Web]
        ManagerDashboard[Dashboard Quản trị & Báo cáo]
    end

    subgraph Security_Layer [Lớp Bảo mật & Định tuyến]
        LoadBalancer[Nginx Load Balancer]
        AuthService[Auth Service - OAuth2/JWT/Keycloak]
    end

    subgraph Service_Layer [Lớp Dịch vụ - Microservices]
        BookingService[Booking & Room Service]
        BillingService[Billing & Payment Service]
        ReportingService[Reporting & Analytics Service]
        NotifyService[Notification Service - Mail/SMS]
    end

    subgraph Data_Layer [Lớp Dữ liệu & Tích hợp]
        PostgreSQL[(Cơ sở dữ liệu - PostgreSQL)]
        Redis[(Bộ nhớ đệm - Redis Cache)]
        PaymentGateway[Cổng Thanh Toán - VNPay/Stripe]
    end

    %% Routing Flow
    GuestApp --> LoadBalancer
    StaffPortal --> LoadBalancer
    ManagerDashboard --> LoadBalancer

    LoadBalancer --> AuthService
    LoadBalancer --> BookingService
    LoadBalancer --> BillingService
    LoadBalancer --> ReportingService

    %% Service Interaction
    BookingService --> PostgreSQL
    BookingService --> Redis
    BillingService --> PostgreSQL
    BillingService --> PaymentGateway
    ReportingService --> PostgreSQL
    NotifyService --> PostgreSQL

    %% Service communication
    BookingService -.-> |Event-driven message| NotifyService
```

---

## 8. YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)

### 8.1 Hiệu năng (Performance)
*   **NFR-PER-01 (Thời gian phản hồi):** Hệ thống phải phản hồi các yêu cầu tìm kiếm phòng trống trong vòng dưới 2 giây với số lượng kết nối đồng thời lên tới 1,000 người dùng.
*   **NFR-PER-02 (Thời gian xử lý giao dịch):** Việc xử lý giao dịch thanh toán thông qua API cổng thanh toán bên thứ ba phải được thực thi và phản hồi kết quả về giao diện người dùng không quá 5 giây (phụ thuộc vào mạng của cổng thanh toán).
*   **NFR-PER-03 (Tối ưu hóa tài nguyên):** Giao diện quản trị của lễ tân phải tải các dữ liệu dạng lưới sơ đồ phòng (Grid layout) trong thời gian dưới 1 giây để đảm bảo thao tác nhanh.

### 8.2 An toàn và Bảo mật (Safety & Security)
*   **NFR-SEC-01 (Bảo mật đường truyền):** Tất cả các kết nối Client-Server bắt buộc phải được mã hóa bằng giao thức HTTPS với chứng chỉ SSL/TLS tối thiểu TLS 1.3.
*   **NFR-SEC-02 (Bảo mật cơ sở dữ liệu):** Mật khẩu của tất cả người dùng (Khách hàng, Lễ tân, Quản lý) phải được băm (hashing) bằng thuật toán mã hóa mạnh BCrypt trước khi lưu trữ vào cơ sở dữ liệu.
*   **NFR-SEC-03 (Phân quyền truy cập):** Hệ thống áp dụng cơ chế phân quyền dựa trên vai trò (Role-Based Access Control - RBAC). Lễ tân tuyệt đối không thể truy cập vào mô-đun báo cáo doanh thu tổng hoặc thay đổi cấu hình giá phòng của Quản lý.

### 8.3 Thuộc tính chất lượng phần mềm (Software Quality Attributes)
*   **NFR-QUA-01 (Độ khả dụng - Availability):** Hệ thống phải hoạt động ổn định với chỉ số Uptime tối thiểu là 99.9% (cho phép tối đa 8.76 giờ ngừng hoạt động trong một năm cho việc bảo trì định kỳ).
*   **NFR-QUA-02 (Khả năng bảo trì - Maintainability):** Mã nguồn hệ thống phải được tổ chức theo chuẩn kiến trúc sạch (Clean Architecture) hoặc Microservices để dễ dàng kiểm thử đơn vị (Unit Test) và nâng cấp mà không ảnh hưởng đến các phân hệ khác.
*   **NFR-QUA-03 (Độ tin cậy - Reliability):** Hệ thống phải triển khai cơ chế tự động sao lưu cơ sở dữ liệu hàng ngày (Daily Auto-Backup) vào lúc 02:00 sáng và lưu trữ bản sao lưu tại Cloud Storage độc lập để đảm bảo khôi phục dữ liệu khi xảy ra sự cố (RTO < 2 giờ, RPO < 24 giờ).

### 8.4 Yêu cầu cơ sở dữ liệu (Database Requirements)
*   **NFR-DB-01 (Tính toàn vẹn dữ liệu):** Ràng buộc khóa ngoại và Transaction ACID phải được áp dụng tuyệt đối trên các bảng liên quan đến đặt phòng (`BOOKINGS`), hóa đơn (`INVOICES`), nhằm tránh tình trạng một phòng bị bán trùng cho hai người vào cùng thời điểm.
*   **NFR-DB-02 (Lịch sử thay đổi):** Mọi hành động sửa đổi thông tin đặt phòng, giá phòng, trạng thái hóa đơn của nhân viên bắt buộc phải được ghi lại trong bảng nhật ký hệ thống (Audit Logs) để phục vụ công tác đối soát tài chính.

---

## 9. KẾT LUẬN (CONCLUSION)

Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này đã mô tả chi tiết toàn bộ các khía cạnh nghiệp vụ, thiết kế kiến trúc và kỹ thuật của hệ thống **Hotel Management System (HMS)**. Bằng việc định nghĩa rõ ràng 3 tác nhân cốt lõi (Khách hàng, Lễ tân, Quản lý) và phân chia thành 3 phân hệ độc lập (Đặt phòng, Thanh toán & Dịch vụ, Báo cáo & Thống kê), tài liệu đảm bảo một khung phát triển vững chắc cho đội ngũ kỹ thuật. 

Các sơ đồ thiết kế hệ thống sử dụng ngôn ngữ mô hình hóa trực quan Mermaid cung cấp một cái nhìn tổng quát nhưng chi tiết từ mức cơ sở dữ liệu, kiến trúc phần mềm, cho đến quy trình tương tác nghiệp vụ. Khi được phê duyệt, tài liệu này sẽ trở thành kim chỉ nam chính thức để triển khai các giai đoạn tiếp theo của dự án: Thiết kế chi tiết, Lập trình, Kiểm thử và Bàn giao hệ thống.
