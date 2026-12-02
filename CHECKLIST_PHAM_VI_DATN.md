# CHECKLIST PHẠM VI DỰ ÁN ĐỒ ÁN TỐT NGHIỆP (DATN)

> **Đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter  
> **Nguồn đầu vào:** Đề cương tóm tắt ĐATN (`TomTatDeCuongDATN.docx`) & Yêu cầu bài tập thực hành nhóm (`Nhiệm Vụ: Checklist Đề Cương ĐATN`)  
> **Phiên bản tài liệu:** 1.0  
> **Trạng thái:** Sẵn sàng rà soát và lưu trữ trên GitHub

---

## Mục lục

1. [Giới thiệu dự án](#1-giới-thiệu-dự-án)
2. [Tóm tắt và phân tích đề cương](#2-tóm-tắt-và-phân-tích-đề-cương)
3. [Mục tiêu và phạm vi dự án](#3-mục-tiêu-và-phạm-vi-dự-án)
4. [Danh sách đối tượng sử dụng](#4-danh-sách-đối-tượng-sử-dụng)
5. [Checklist Technology](#5-checklist-technology)
6. [Checklist API Integration](#6-checklist-api-integration)
7. [Checklist UI](#7-checklist-ui)
8. [Bảng phân loại MoSCoW](#8-bảng-phân-loại-moscow)
9. [Phạm vi triển khai phiên bản v1.0](#9-phạm-vi-triển-khai-phiên-bản-v10)
10. [Tiêu chí nghiệm thu](#10-tiêu-chí-nghiệm-thu)
11. [Các vấn đề còn cần xác nhận](#11-các-vấn-đề-còn-cần-xác-nhận)
12. [Kết luận](#12-kết-luận)

---

## 1. Giới thiệu dự án

### 1.1. Bối cảnh và thông tin chung

Tài liệu này được xây dựng trong khuôn khổ **Bài tập thực hành nhóm (3–4 sinh viên)** sử dụng công cụ **AI IDE Antigravity** nhằm phân tích toàn bộ đề cương đồ án tốt nghiệp và thiết lập **Checklist phạm vi dự án** phục vụ quản lý tiến độ và nộp bài trên GitHub.

Thông tin hành chính trích xuất từ bản tóm tắt đề cương gốc (`TomTatDeCuongDATN.docx`):

| Thông tin | Nội dung theo đề cương | Ghi chú |
| :--- | :--- | :--- |
| **Đơn vị đào tạo** | Trường Đại học Thủy Lợi – Khoa Công nghệ Thông tin | Ghi nhận trực tiếp từ đề cương |
| **Tên đề tài** | Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter | Giữ nguyên theo đề cương |
| **Giáo viên hướng dẫn** | TS. Đỗ Oanh Cương | Ghi nhận trực tiếp từ đề cương |
| **Sinh viên thực hiện** | `…` *(chưa điền trong đề cương mẫu)* | Cần cập nhật danh sách thành viên nhóm (3–4 SV) |
| **Lĩnh vực** | Thương mại điện tử B2C chuyên cung cấp sản phẩm công nghệ | Điện thoại, máy tính, gia dụng thông minh, phụ kiện |

### 1.2. Mục đích của tài liệu

- Chuẩn hóa và đối chiếu toàn bộ yêu cầu từ đề cương gốc thành các đầu việc kiểm soát được theo **3 trụ cột**: **Technology (Công nghệ)**, **API Integration (Tích hợp API)** và **UI (Giao diện người dùng)**.
- Phân tách rạch ròi giữa **yêu cầu chính thức có trong đề cương**, **yêu cầu suy luận kỹ thuật cần thiết để hệ thống vận hành**, và **đề xuất mở rộng**.
- Chốt thứ tự ưu tiên theo mô hình **MoSCoW** và xác định phạm vi thực tế cho phiên bản đầu tiên (**v1.0**), kèm bộ **tiêu chí nghiệm thu** đo kiểm được.

---

## 2. Tóm tắt và phân tích đề cương

### 2.1. Bảng tổng hợp nội dung đề cương

| Hạng mục phân tích | Nội dung trích xuất từ đề cương gốc | Phân tích & làm rõ |
| :--- | :--- | :--- |
| **Tên đề tài** | Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter | Mô hình B2C (Business-to-Consumer) bán lẻ trực tuyến. |
| **Mục tiêu dự án** | 1. Phát triển trang web chuyên nghiệp, trực quan, thân thiện, dễ tìm kiếm thông tin.<br>2. Xây dựng hệ thống quản lý sản phẩm hiệu quả (thông tin, danh mục, giá cả, tồn kho, đơn hàng).<br>3. Tăng cường trải nghiệm mua sắm trực tuyến thuận tiện và an toàn.<br>4. Xây dựng kênh tương tác và hỗ trợ khách hàng (chat trực tuyến, email, điện thoại). | Đề cương đặt trọng tâm vào cả kênh bán hàng cho khách và phân hệ quản lý bán hàng nội bộ. |
| **Bài toán cần giải quyết** | - Thiết kế giao diện người dùng trực quan, thân thiện, dễ sử dụng.<br>- Tích hợp tìm kiếm, thêm vào giỏ hàng, đánh giá sản phẩm.<br>- Quản lý giỏ hàng, quản lý đơn hàng, đăng ký, đăng nhập.<br>- Xử lý và hiển thị dữ liệu thông tin sản phẩm, thông tin người dùng. | Tập trung vào chuỗi nghiệp vụ cốt lõi của một hệ thống thương mại điện tử và khả năng xử lý dữ liệu đồng bộ giữa frontend – backend – CSDL. |
| **Đối tượng sử dụng** | - **Người tiêu dùng / Khách hàng:** tìm kiếm, xem thông tin, đánh giá và mua sản phẩm công nghệ.<br>- **Doanh nghiệp / Nhà cung cấp (Quản trị viên):** trưng bày sản phẩm, quản lý sản phẩm, danh mục, giá, tồn kho, đơn hàng và hỗ trợ khách hàng. | Đề cương nêu trực tiếp khách hàng và doanh nghiệp/nhà cung cấp; vai trò Quản trị viên (Admin) được xác định rõ qua nhóm chức năng quản trị. |
| **Các chức năng được đề cập** | - Hiển thị danh sách, hình ảnh, mô tả, thông số kỹ thuật sản phẩm.<br>- Tìm kiếm sản phẩm.<br>- Đăng ký, đăng nhập, quản lý tài khoản người dùng.<br>- Thêm vào giỏ hàng, quản lý giỏ hàng.<br>- Đặt hàng, quản lý đơn hàng, thanh toán.<br>- Đánh giá sản phẩm.<br>- Quản lý sản phẩm, danh mục, giá cả, số lượng tồn kho.<br>- Hỗ trợ khách hàng qua chat trực tuyến, email hoặc điện thoại. | Các nhóm chức năng mới được nêu ở mức khái niệm, chưa có đặc tả chi tiết luồng xử lý, quy tắc nghiệp vụ hay phương thức thanh toán cụ thể. |
| **Công nghệ và nền tảng** | - Frontend: Ngôn ngữ **Dart**, framework **Flutter**.<br>- Backend: Ngôn ngữ **PHP**.<br>- Cơ sở dữ liệu: Ghi trong đề cương là *"cơ sở dữ liệu phpMyAdmin"*.<br>- Tham khảo chính thức: 2/5 tài liệu tham khảo nói về **Flutter Web**. | Cần lưu ý kỹ thuật: `phpMyAdmin` là công cụ quản trị CSDL trên nền web, còn hệ quản trị CSDL thực tế bên dưới là **MySQL** hoặc **MariaDB**. Đồng thời cần xác nhận việc build tập trung cho Flutter Web hay có kèm Mobile App. |
| **Sản phẩm dự kiến** | Nền tảng trực tuyến (trang web) trưng bày và bán sản phẩm công nghệ (điện thoại thông minh, máy tính, thiết bị gia dụng thông minh, phụ kiện đi kèm). | Cho phép duyệt danh sách, xem chi tiết thông số kỹ thuật, chọn mua thuận tiện. |
| **Kết quả đầu ra mong muốn** | - **Website hoạt động:** Hoàn chỉnh, đã triển khai và có thể truy cập.<br>- **Thiết kế giao diện:** Trực quan, hấp dẫn, tương thích nhiều thiết bị và trình duyệt.<br>- **Tính năng hoạt động:** Tìm kiếm, xem chi tiết, giỏ hàng, thanh toán, quản lý tài khoản,... | Yêu cầu sản phẩm chạy thực tế (deployed & accessible), không chỉ dừng ở giao diện tĩnh. |

### 2.2. Phân tách nguồn gốc yêu cầu

Để tránh biến đề xuất thành yêu cầu bắt buộc hoặc bỏ sót phần kỹ thuật ngầm định, mọi hạng mục trong tài liệu này được gắn nhãn nguồn gốc theo 3 mức:

| Nhãn phân loại | Định nghĩa | Ví dụ điển hình trong dự án |
| :--- | :--- | :--- |
| **`Trực tiếp`** | Được ghi rõ trong văn bản `TomTatDeCuongDATN.docx`. | Dart, Flutter, PHP, phpMyAdmin, tìm kiếm sản phẩm, chi tiết sản phẩm, giỏ hàng, đăng ký, đăng nhập, quản lý tài khoản, đặt hàng, thanh toán, đánh giá sản phẩm, quản lý sản phẩm/danh mục/giá/tồn kho/đơn hàng, hỗ trợ qua chat/email/điện thoại. |
| **`Suy luận cần thiết`** | Đề cương không viết thành câu chữ nhưng **bắt buộc phải có** về mặt kỹ thuật/nghiệp vụ để các yêu cầu `Trực tiếp` chạy được. | Hệ quản trị CSDL MySQL/MariaDB phía dưới phpMyAdmin; kiến trúc RESTful API (HTTP + JSON) giữa Flutter và PHP; cấu hình CORS cho Flutter Web; băm mật khẩu (`password_hash`); cơ chế xác thực Token/Session; chức năng đăng xuất; lọc theo danh mục; giao diện quản trị Admin; trừ tồn kho khi đặt hàng; xử lý trạng thái Loading/Empty/Error. |
| **`Đề xuất bổ sung`** | Chưa được đề cập trong đề cương, là tính năng gia tăng giá trị hoặc tối ưu vận hành. **Không tự động coi là yêu cầu bắt buộc.** | Tích hợp cổng thanh toán trực tuyến bên thứ ba (VNPay/MoMo/Stripe), quên mật khẩu qua OTP/Email, mã giảm giá/voucher, chat thời gian thực qua WebSocket/Firebase, dashboard thống kê doanh thu, xuất hóa đơn PDF, ứng dụng Android/iOS độc lập ngoài Web, CI/CD. |

---

## 3. Mục tiêu và phạm vi dự án

### 3.1. Bốn mục tiêu cốt lõi từ đề cương

1. **Phát triển giao diện chuyên nghiệp và hấp dẫn:** Xây dựng giao diện trực quan, thân thiện, dễ sử dụng, dễ tìm kiếm thông tin và tương thích trên nhiều kích thước màn hình/trình duyệt.
2. **Xây dựng hệ thống quản lý sản phẩm và bán hàng hiệu quả:** Quản lý đầy đủ thông tin sản phẩm công nghệ, danh mục, giá cả, số lượng tồn kho và vòng đời đơn hàng.
3. **Tăng cường trải nghiệm mua sắm trực tuyến:** Đảm bảo luồng xem – chọn – đặt mua sản phẩm diễn ra thuận tiện, nhất quán và an toàn dữ liệu.
4. **Xây dựng kênh tương tác và hỗ trợ khách hàng:** Cung cấp các kênh kết nối với bộ phận bán hàng thông qua chat trực tuyến, email hoặc điện thoại.

### 3.2. Định hướng phạm vi tổng thể

- **Lĩnh vực hàng hóa:** Sản phẩm công nghệ (điện thoại thông minh, máy tính, thiết bị gia dụng thông minh, phụ kiện đi kèm).
- **Mô hình kinh doanh:** Thương mại điện tử B2C một gian hàng (doanh nghiệp/cửa hàng tự quản lý kho và bán trực tiếp đến người tiêu dùng cuối), **không** phải sàn đa người bán (Marketplace C2C/B2B2C).
- **Kiến trúc mục tiêu:** Ứng dụng Frontend viết bằng **Flutter (Dart)** giao tiếp qua **HTTP/JSON REST API** với Backend viết bằng **PHP**, lưu trữ dữ liệu trên **MySQL/MariaDB** quản trị bằng **phpMyAdmin**.

---

## 4. Danh sách đối tượng sử dụng

| Đối tượng | Mô tả vai trò | Phạm vi quyền hạn & nhu cầu chính | Nguồn gốc |
| :--- | :--- | :--- | :--- |
| **1. Khách vãng lai (Guest)** | Người dùng truy cập nền tảng nhưng chưa đăng nhập tài khoản. | - Xem trang chủ, danh mục, danh sách và chi tiết sản phẩm.<br>- Tìm kiếm sản phẩm.<br>- Xem đánh giá của người mua khác và thông tin hỗ trợ.<br>- Đăng ký tài khoản hoặc đăng nhập để thực hiện mua hàng. | `Suy luận cần thiết` |
| **2. Khách hàng đã đăng nhập (Customer)** | Người tiêu dùng đã có tài khoản xác thực trên hệ thống. | - Toàn bộ quyền của Khách vãng lai.<br>- Quản lý giỏ hàng (thêm, sửa số lượng, xóa).<br>- Đặt hàng, chọn phương thức thanh toán và theo dõi lịch sử đơn hàng.<br>- Đánh giá sản phẩm.<br>- Xem/cập nhật thông tin cá nhân và sử dụng kênh hỗ trợ khách hàng. | `Trực tiếp` |
| **3. Quản trị viên / Nhân viên vận hành (Admin)** | Đại diện doanh nghiệp/nhà cung cấp vận hành hệ thống bán hàng. | - Đăng nhập khu vực quản trị.<br>- Thêm, sửa, xóa/ẩn sản phẩm, cập nhật giá và thông số kỹ thuật.<br>- Quản lý danh mục sản phẩm.<br>- Quản lý và cập nhật số lượng hàng tồn kho.<br>- Xem và cập nhật trạng thái xử lý đơn hàng.<br>- Tiếp nhận/phản hồi yêu cầu hỗ trợ khách hàng. | `Suy luận cần thiết` *(từ mục tiêu quản lý sản phẩm, tồn kho, đơn hàng của doanh nghiệp)* |

---

## 5. Checklist Technology

Trụ cột **Technology** kiểm soát nền tảng ngôn ngữ, framework, cơ sở dữ liệu, môi trường phát triển, kiểm thử, quản lý mã nguồn, bảo mật và triển khai.

### 5.1. Ngôn ngữ & Framework Frontend

- [ ] **TECH-01** Cài đặt và thống nhất phiên bản **Dart SDK** & **Flutter SDK** (stable channel) cho toàn bộ thành viên nhóm. *(Nguồn: `Trực tiếp` | MoSCoW: `MUST`)*
- [ ] **TECH-02** Khởi tạo cấu trúc dự án **Flutter** với mục tiêu chính là **Flutter Web** (`web/` enabled) theo định hướng "trang web" và tài liệu tham khảo của đề cương. *(Nguồn: `Trực tiếp` | MoSCoW: `MUST`)*
- [ ] **TECH-03** Thiết lập cấu trúc thư mục mã nguồn Flutter rõ ràng theo module/feature (`models`, `services/api`, `providers/controllers`, `screens`, `widgets`, `utils/constants`). *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-04** Lựa chọn và tích hợp thư viện quản lý trạng thái (**State Management**, ví dụ: `Provider` hoặc `Riverpod`) thống nhất cho giỏ hàng, phiên đăng nhập và tải dữ liệu. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-05** Tích hợp thư viện giao tiếp HTTP cho Flutter (ví dụ: `http` hoặc `dio`) và cấu hình `API_BASE_URL` theo môi trường. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-06** Tích hợp thư viện định tuyến điều hướng URL (ví dụ: `go_router` hoặc `Navigator 2.0`) hỗ trợ back/forward trình duyệt và bảo vệ route (Route Guard). *(Nguồn: `Suy luận cần thiết` | MoSCoW: `SHOULD`)*
- [ ] **TECH-07** Tích hợp lưu trữ cục bộ phía trình duyệt (ví dụ: `shared_preferences` hoặc `flutter_secure_storage`) để lưu token đăng nhập an toàn. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-08** Đóng gói build thử nghiệm đa nền tảng Mobile (**Android/iOS**) từ cùng codebase Flutter nếu giảng viên yêu cầu mở rộng ngoài Web. *(Nguồn: `Đề xuất bổ sung` | MoSCoW: `WON'T`)*

### 5.2. Ngôn ngữ & Công nghệ Backend

- [ ] **TECH-09** Thống nhất phiên bản **PHP** (khuyến nghị PHP 8.1+ hoặc 8.2+) trên toàn bộ máy phát triển và server triển khai. *(Nguồn: `Trực tiếp` | MoSCoW: `MUST`)*
- [ ] **TECH-10** Xây dựng kiến trúc Backend **PHP REST API** (sử dụng PHP thuần chuẩn hóa theo mô hình Router – Controller – Model/Service hoặc micro-framework được GVHD đồng ý). *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-11** Sử dụng **PDO (PHP Data Objects)** kết hợp **Prepared Statements** cho mọi truy vấn CSDL nhằm chống SQL Injection. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-12** Cấu hình xử lý **CORS** (`Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, xử lý `OPTIONS` preflight) để Flutter Web gọi được API PHP khác cổng/tên miền. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-13** Cấu hình cơ chế upload và lưu trữ file hình ảnh sản phẩm phía PHP (giới hạn định dạng `jpg/jpeg/png/webp`, giới hạn dung lượng, đổi tên file an toàn). *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*

### 5.3. Cơ sở dữ liệu & Công cụ quản trị

- [ ] **TECH-14** Thiết lập hệ quản trị cơ sở dữ liệu **MySQL** hoặc **MariaDB** (làm rõ vai trò máy chủ CSDL bên dưới công cụ phpMyAdmin). *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-15** Cài đặt và cấu hình **phpMyAdmin** để tạo, quản trị, kiểm tra dữ liệu và xuất/nhập script SQL. *(Nguồn: `Trực tiếp` | MoSCoW: `MUST`)*
- [ ] **TECH-16** Thiết kế lược đồ cơ sở dữ liệu quan hệ (ERD & SQL schema) chuẩn hóa tối thiểu gồm các bảng: `users`, `categories`, `products`, `product_images` (hoặc cột ảnh), `carts` / `cart_items`, `orders`, `order_items`, `reviews`, `support_tickets` (nếu có). *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-17** Tạo script `database/schema.sql` và `database/seed.sql` (dữ liệu mẫu sản phẩm công nghệ, danh mục, tài khoản admin test) để cả nhóm đồng bộ nhanh. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*

### 5.4. Môi trường phát triển, Kiểm thử & Triển khai

- [ ] **TECH-18** Chuẩn bị bộ công cụ phát triển đồng bộ cho nhóm 3–4 sinh viên: **VS Code / AI IDE Antigravity**, **XAMPP / Laragon / Docker** (Apache/Nginx + PHP + MySQL + phpMyAdmin), trình duyệt **Chrome/Edge**. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-19** Thiết lập bộ collection kiểm thử API bằng **Postman** hoặc **Thunder Client** (lưu file JSON vào repo để test lại sau mỗi thay đổi backend). *(Nguồn: `Suy luận cần thiết` | MoSCoW: `SHOULD`)*
- [ ] **TECH-20** Viết kiểm thử tự động cơ bản phía Flutter (`flutter test`: unit test cho logic tính tiền giỏ hàng/model và widget test cho màn hình chính) và chạy `flutter analyze`. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `SHOULD`)*
- [ ] **TECH-21** Kiểm thử tương thích trình duyệt và kích thước màn hình (Chrome, Edge, Mobile viewport, Tablet, Desktop) bằng DevTools. *(Nguồn: `Trực tiếp` | MoSCoW: `SHOULD`)*
- [ ] **TECH-22** Thiết lập **Git & GitHub repository**: cấu hình `.gitignore` (bỏ qua `.dart_tool/`, `build/`, `.env`, file cấu hình DB nhạy cảm), quy ước nhánh (`main`, `dev`, `feature/*`) và mẫu file `.env.example` / `config.example.php`. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-23** Chuẩn bị kịch bản build và triển khai (**Deployment**): build Flutter Web (`flutter build web`), triển khai cùng PHP Backend và MySQL lên hosting/VPS/máy chủ demo để đáp ứng kết quả đầu ra *"Website đã được triển khai và có thể truy cập"*. *(Nguồn: `Trực tiếp` | MoSCoW: `MUST`)*
- [ ] **TECH-24** Thiết lập pipeline **CI/CD tự động** (GitHub Actions chạy `flutter analyze`, `flutter test` và deploy tự động). *(Nguồn: `Đề xuất bổ sung` | MoSCoW: `WON'T`)*

### 5.5. Yêu cầu kỹ thuật & Bảo mật cốt lõi

- [ ] **TECH-25** Mã hóa mật khẩu bằng `password_hash()` (BCrypt/Argon2) và xác thực bằng `password_verify()`, tuyệt đối không lưu mật khẩu dạng plain-text. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-26** Triển khai cơ chế xác thực API (Token/JWT kèm thời hạn hết hạn và middleware kiểm tra quyền `customer` vs `admin`). *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-27** Chuẩn hóa kiểm tra hợp lệ dữ liệu đầu vào (Validation) và chống XSS (escape/sanitize đầu vào bình luận, tên sản phẩm) ở cả PHP và Flutter. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*
- [ ] **TECH-28** Đảm bảo tính toàn vẹn giao dịch (**Database Transaction** + khóa dòng/kiểm tra điều kiện) khi tạo đơn hàng và trừ tồn kho để tránh bán âm số lượng. *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*

---

## 6. Checklist API Integration

### 6.1. Cơ chế giao tiếp giữa Flutter Frontend và PHP Backend

> **Lưu ý quan trọng:** Đề cương gốc không quy định sẵn tên endpoint hay định dạng cụ thể của API. Toàn bộ thiết kế endpoint, phương thức HTTP và cấu trúc JSON dưới đây là **thiết kế đề xuất suy luận cần thiết** để kết nối Flutter Frontend với PHP Backend.

- [ ] **API-00** Thống nhất quy chuẩn giao tiếp **RESTful API over HTTP/HTTPS** giữa Flutter và PHP:
  - **Định dạng trao đổi dữ liệu:** `JSON` (`Content-Type: application/json; charset=utf-8`), ngoại trừ API upload ảnh sản phẩm dùng `multipart/form-data`.
  - **Cấu trúc JSON phản hồi chuẩn hóa:**
    ```json
    {
      "success": true,
      "message": "Mô tả kết quả",
      "data": {},
      "meta": { "page": 1, "limit": 12, "total": 48 }
    }
    ```
  - **Quy chuẩn mã trạng thái HTTP:** `200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `422 Unprocessable Entity`, `500 Internal Server Error`.
  - **Xử lý lỗi phía Flutter:** Thiết kế lớp `ApiClient` tập trung xử lý timeout, mất kết nối mạng, token hết hạn (`401` tự điều hướng về đăng nhập) và parse thông báo lỗi thân thiện cho người dùng.
  - *(Nguồn: `Suy luận cần thiết` | MoSCoW: `MUST`)*

### 6.2. Checklist chi tiết các nhóm API

> Các endpoint sử dụng tiền tố dự kiến `/api/v1/...` để dễ quản lý phiên bản.

#### Nhóm 1: API Xác thực và Quản lý tài khoản

- [ ] **API-01: Đăng ký tài khoản** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Tạo tài khoản khách hàng mới trên hệ thống.
  - **HTTP & Endpoint dự kiến:** `POST /api/v1/auth/register`
  - **Đầu vào chính:** `full_name`, `email`, `password`, `phone` (tùy chọn/bắt buộc theo quy tắc).
  - **Đầu ra chính:** `201 Created` – thông tin user (không gồm mật khẩu) + thông báo thành công (hoặc kèm token đăng nhập). Trả `422`/`409` nếu email đã tồn tại hoặc dữ liệu sai định dạng.

- [ ] **API-02: Đăng nhập** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Xác thực người dùng (Khách hàng hoặc Admin) và cấp token truy cập.
  - **HTTP & Endpoint dự kiến:** `POST /api/v1/auth/login`
  - **Đầu vào chính:** `email`, `password`.
  - **Đầu ra chính:** `200 OK` – `access_token`, thông tin cơ bản user (`id`, `full_name`, `email`, `role`). Trả `401` nếu sai thông tin.

- [ ] **API-03: Đăng xuất** (`Suy luận cần thiết` | `MUST`)
  - **Mục đích:** Hủy phiên/thu hồi token phía server (nếu dùng token blacklist/session) và xóa phiên phía client.
  - **HTTP & Endpoint dự kiến:** `POST /api/v1/auth/logout` *(Header: `Authorization: Bearer <token>`)*
  - **Đầu vào chính:** Token xác thực ở Header.
  - **Đầu ra chính:** `200 OK` – xác nhận đăng xuất thành công.

- [ ] **API-04: Đổi mật khẩu** (`Suy luận cần thiết` | `SHOULD`)
  - **Mục đích:** Cho phép người dùng đã đăng nhập thay đổi mật khẩu hiện tại.
  - **HTTP & Endpoint dự kiến:** `PUT /api/v1/auth/change-password`
  - **Đầu vào chính:** `current_password`, `new_password`, `confirm_password`.
  - **Đầu ra chính:** `200 OK` – xác nhận cập nhật mật khẩu.

- [ ] **API-05: Quên / Khôi phục mật khẩu qua Email hoặc OTP** (`Đề xuất bổ sung` | `WON'T`)
  - **Mục đích:** Gửi liên kết/mã OTP đặt lại mật khẩu khi người dùng quên.
  - **HTTP & Endpoint dự kiến:** `POST /api/v1/auth/forgot-password`, `POST /api/v1/auth/reset-password`
  - **Đầu vào / Đầu ra chính:** `email` -> gửi mã xác nhận; `token/otp`, `new_password` -> cập nhật mật khẩu. *(Cần SMTP server nên đề xuất để sau v1.0).*

#### Nhóm 2: API Sản phẩm, Tìm kiếm & Danh mục

- [ ] **API-06: Lấy danh sách sản phẩm** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Trả về danh sách sản phẩm công nghệ có phân trang và sắp xếp cho Trang chủ / Danh sách sản phẩm.
  - **HTTP & Endpoint dự kiến:** `GET /api/v1/products?page=1&limit=12&sort=newest`
  - **Đầu vào chính:** Query params `page`, `limit`, `sort` (`newest`, `price_asc`, `price_desc`).
  - **Đầu ra chính:** Mảng sản phẩm (`id`, `name`, `slug`, `price`, `stock_quantity`, `thumbnail_url`, `category_id`, `avg_rating`) + `meta` phân trang.

- [ ] **API-07: Xem chi tiết sản phẩm** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Lấy đầy đủ thông tin, hình ảnh, mô tả, thông số kỹ thuật và tồn kho của một sản phẩm.
  - **HTTP & Endpoint dự kiến:** `GET /api/v1/products/{id}`
  - **Đầu vào chính:** Path param `id`.
  - **Đầu ra chính:** Chi tiết sản phẩm (`id`, `name`, `description`, `specifications`, `price`, `stock_quantity`, `images[]`, `category`, `avg_rating`, `review_count`). Trả `404` nếu không tồn tại.

- [ ] **API-08: Tìm kiếm và lọc sản phẩm** (`Trực tiếp` - tìm kiếm; `Suy luận cần thiết` - lọc nâng cao | `MUST` cho tìm kiếm theo tên/danh mục; `SHOULD` cho lọc khoảng giá/thông số)
  - **Mục đích:** Tìm kiếm sản phẩm theo từ khóa và lọc theo danh mục, khoảng giá, sắp xếp.
  - **HTTP & Endpoint dự kiến:** `GET /api/v1/products?keyword=...&category_id=...&min_price=...&max_price=...&sort=...` *(hoặc endpoint tách riêng `GET /api/v1/products/search`)*
  - **Đầu vào chính:** `keyword`, `category_id`, `min_price`, `max_price`, `sort`, `page`, `limit`.
  - **Đầu ra chính:** Danh sách sản phẩm khớp điều kiện + `meta` phân trang.

- [ ] **API-09: Lấy danh sách danh mục sản phẩm (Public)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cung cấp danh mục sản phẩm công nghệ (Điện thoại, Laptop, Gia dụng thông minh, Phụ kiện...) cho thanh điều hướng và bộ lọc.
  - **HTTP & Endpoint dự kiến:** `GET /api/v1/categories`
  - **Đầu vào chính:** Không bắt buộc (hoặc filter `active=1`).
  - **Đầu ra chính:** Danh sách danh mục (`id`, `name`, `description`, `image_url`, `product_count`).

- [ ] **API-10: Quản lý danh mục phía Quản trị viên (CRUD)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Admin thêm mới, chỉnh sửa, xóa/ẩn danh mục sản phẩm.
  - **HTTP & Endpoint dự kiến:**
    - `POST /api/v1/admin/categories`
    - `PUT /api/v1/admin/categories/{id}`
    - `DELETE /api/v1/admin/categories/{id}`
  - **Đầu vào chính:** Token Admin + `name`, `description`, `image_url`.
  - **Đầu ra chính:** Đối tượng danh mục vừa tạo/cập nhật hoặc xác nhận xóa (chặn xóa cứng nếu đang có sản phẩm phụ thuộc).

#### Nhóm 3: API Giỏ hàng

- [ ] **API-11: Lấy thông tin giỏ hàng hiện tại** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Hiển thị các sản phẩm đã chọn, số lượng, đơn giá, tồn kho hiện hành và tổng tiền tạm tính của khách hàng.
  - **HTTP & Endpoint dự kiến:** `GET /api/v1/cart` *(Header: `Authorization: Bearer <token>`)*
  - **Đầu vào chính:** Token xác thực khách hàng.
  - **Đầu ra chính:** Danh sách `items[]` (`cart_item_id`, `product_id`, `product_name`, `price`, `quantity`, `stock_quantity`, `thumbnail_url`, `subtotal`) và `total_amount`.

- [ ] **API-12: Thêm sản phẩm vào giỏ hàng** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Thêm mới sản phẩm hoặc cộng dồn số lượng nếu sản phẩm đã có trong giỏ (có kiểm tra không vượt quá `stock_quantity`).
  - **HTTP & Endpoint dự kiến:** `POST /api/v1/cart/items`
  - **Đầu vào chính:** `product_id`, `quantity`.
  - **Đầu ra chính:** Giỏ hàng sau cập nhật hoặc item vừa thêm; trả `400`/`422` nếu hết hàng hoặc vượt tồn kho.

- [ ] **API-13: Cập nhật số lượng / Xóa sản phẩm trong giỏ hàng** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Thay đổi số lượng mua hoặc loại bỏ sản phẩm khỏi giỏ.
  - **HTTP & Endpoint dự kiến:**
    - `PUT /api/v1/cart/items/{item_id}` (cập nhật `quantity`)
    - `DELETE /api/v1/cart/items/{item_id}` (xóa 1 dòng)
    - `DELETE /api/v1/cart` (xóa toàn bộ giỏ - tùy chọn)
  - **Đầu vào chính:** `item_id`, `quantity` (nguyên dương `>= 1` và `<= stock_quantity`).
  - **Đầu ra chính:** Trạng thái giỏ hàng mới sau cập nhật.

#### Nhóm 4: API Đặt hàng, Quản lý đơn hàng & Thanh toán

- [ ] **API-14: Tạo đơn hàng (Checkout)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Chuyển giỏ hàng thành đơn hàng chính thức, lưu thông tin người nhận, kiểm tra & trừ tồn kho trong transaction và làm trống giỏ hàng.
  - **HTTP & Endpoint dự kiến:** `POST /api/v1/orders`
  - **Đầu vào chính:** `shipping_name`, `shipping_phone`, `shipping_address`, `payment_method` (ví dụ: `cod`, `bank_transfer`), `note` (tùy chọn).
  - **Đầu ra chính:** `201 Created` – `order_id`, `order_code`, `total_amount`, `status` (`pending`), `payment_status`. Trả `409`/`422` nếu giỏ trống hoặc tồn kho không đủ.

- [ ] **API-15: Xem lịch sử & chi tiết đơn hàng của khách hàng** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Khách hàng theo dõi danh sách đơn hàng đã đặt và xem chi tiết từng đơn.
  - **HTTP & Endpoint dự kiến:**
    - `GET /api/v1/orders`
    - `GET /api/v1/orders/{id}`
  - **Đầu vào chính:** Token khách hàng + `id` đơn hàng (kiểm tra đúng chủ sở hữu đơn hàng).
  - **Đầu ra chính:** Danh sách đơn hoặc chi tiết đơn kèm `items[]`, tổng tiền, địa chỉ giao hàng, phương thức thanh toán, trạng thái đơn.

- [ ] **API-16: Khách hàng hủy đơn hàng (khi đang chờ xác nhận)** (`Suy luận cần thiết` | `SHOULD`)
  - **Mục đích:** Cho phép hủy đơn ở trạng thái `pending` và hoàn lại số lượng tồn kho.
  - **HTTP & Endpoint dự kiến:** `PUT /api/v1/orders/{id}/cancel`
  - **Đầu vào chính:** `id` đơn hàng, lý do hủy (tùy chọn).
  - **Đầu ra chính:** Trạng thái đơn cập nhật thành `cancelled`. Từ chối nếu đơn đã chuyển sang giao hàng/hoàn thành.

- [ ] **API-17: Quản lý đơn hàng phía Quản trị viên** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Admin xem danh sách toàn bộ đơn hàng (lọc theo trạng thái) và cập nhật trạng thái xử lý (`pending` -> `confirmed` -> `shipping` -> `completed` / `cancelled`).
  - **HTTP & Endpoint dự kiến:**
    - `GET /api/v1/admin/orders?status=...&page=...`
    - `PUT /api/v1/admin/orders/{id}/status`
  - **Đầu vào chính:** Token Admin + `status` hợp lệ (nếu hủy từ trạng thái đã trừ kho thì hoàn lại tồn kho).
  - **Đầu ra chính:** Danh sách đơn hàng / đơn hàng sau khi đổi trạng thái.

- [ ] **API-18: Xử lý thông tin thanh toán cơ bản (COD / Chuyển khoản ghi nhận)** (`Trực tiếp` nhắc *"thanh toán"* nhưng chưa chỉ định cổng | `MUST`)
  - **Mục đích:** Ghi nhận lựa chọn phương thức thanh toán và trạng thái thanh toán (`unpaid` / `paid`) gắn với đơn hàng.
  - **HTTP & Endpoint dự kiến:** Tích hợp trong `POST /api/v1/orders` và cập nhật trạng thái bởi Admin qua `PUT /api/v1/admin/orders/{id}/payment-status`.
  - **Đầu vào chính:** `payment_method`, `payment_status`.
  - **Đầu ra chính:** Thông tin thanh toán cập nhật của đơn hàng.

- [ ] **API-19: Tích hợp cổng thanh toán trực tuyến bên thứ ba & Webhook IPN** (`Đề xuất bổ sung` – chưa có tên cổng thanh toán trong đề cương | `WON'T`)
  - **Mục đích:** Tạo URL thanh toán online (VNPay / MoMo / Stripe Sandbox) và nhận callback xác nhận giao dịch tự động.
  - **HTTP & Endpoint dự kiến:** `POST /api/v1/payments/create-url`, `GET/POST /api/v1/payments/callback`
  - **Đầu vào / Đầu ra chính:** `order_id`, chữ ký bảo mật -> `payment_url`; callback xác thực chữ ký -> cập nhật `payment_status = paid`. *(Chưa xác nhận từ GVHD và yêu cầu tài khoản sandbox bên thứ ba).*

#### Nhóm 5: API Đánh giá sản phẩm

- [ ] **API-20: Xem và gửi đánh giá sản phẩm** (`Trực tiếp` | `SHOULD`)
  - **Mục đích:** Hiển thị các đánh giá/số sao của sản phẩm và cho phép khách hàng đã đăng nhập gửi đánh giá (1–5 sao + bình luận).
  - **HTTP & Endpoint dự kiến:**
    - `GET /api/v1/products/{id}/reviews`
    - `POST /api/v1/products/{id}/reviews`
  - **Đầu vào chính:** `rating` (1–5), `comment`.
  - **Đầu ra chính:** Danh sách đánh giá + điểm trung bình mới của sản phẩm. *(Cần xác nhận thêm quy tắc: mọi user đăng nhập đều được đánh giá hay chỉ user đã mua hàng).*

#### Nhóm 6: API Quản lý thông tin người dùng

- [ ] **API-21: Xem và cập nhật hồ sơ cá nhân** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Khách hàng xem và chỉnh sửa thông tin cá nhân (họ tên, số điện thoại, địa chỉ giao hàng mặc định).
  - **HTTP & Endpoint dự kiến:**
    - `GET /api/v1/users/profile`
    - `PUT /api/v1/users/profile`
  - **Đầu vào chính:** `full_name`, `phone`, `address`.
  - **Đầu ra chính:** Thông tin hồ sơ mới nhất (không trả về trường nhạy cảm như `password_hash`).

- [ ] **API-22: Quản lý danh sách người dùng phía Quản trị viên** (`Đề xuất bổ sung` | `COULD`)
  - **Mục đích:** Admin xem danh sách khách hàng, khóa/mở khóa tài khoản vi phạm.
  - **HTTP & Endpoint dự kiến:** `GET /api/v1/admin/users`, `PATCH /api/v1/admin/users/{id}/status`
  - **Đầu vào / Đầu ra chính:** Token Admin, `status` (`active` / `blocked`) -> thông tin user cập nhật.

#### Nhóm 7: API Quản lý sản phẩm và tồn kho phía Quản trị viên

- [ ] **API-23: Quản lý sản phẩm phía Quản trị viên (CRUD + Upload ảnh)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Admin thêm mới, chỉnh sửa thông tin/giá/thông số kỹ thuật, xóa/ẩn sản phẩm và upload ảnh sản phẩm.
  - **HTTP & Endpoint dự kiến:**
    - `GET /api/v1/admin/products`
    - `POST /api/v1/admin/products`
    - `PUT /api/v1/admin/products/{id}`
    - `DELETE /api/v1/admin/products/{id}`
    - `POST /api/v1/admin/upload` (`multipart/form-data`)
  - **Đầu vào chính:** Token Admin + `name`, `category_id`, `price`, `stock_quantity`, `description`, `specifications`, `image_url`.
  - **Đầu ra chính:** Dữ liệu sản phẩm sau thao tác / URL ảnh đã lưu.

- [ ] **API-24: Cập nhật nhanh tồn kho sản phẩm** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cho phép Admin điều chỉnh trực tiếp số lượng hàng tồn kho của từng sản phẩm (nhập thêm / điều chỉnh kiểm kê).
  - **HTTP & Endpoint dự kiến:** `PATCH /api/v1/admin/products/{id}/stock`
  - **Đầu vào chính:** Token Admin + `stock_quantity` (`>= 0`).
  - **Đầu ra chính:** Số lượng tồn kho mới và trạng thái còn hàng/hết hàng.

#### Nhóm 8: API Hỗ trợ khách hàng

- [ ] **API-25: Gửi yêu cầu hỗ trợ / liên hệ khách hàng** (`Trực tiếp` ở mục tiêu hỗ trợ qua email/điện thoại/chat | `SHOULD`)
  - **Mục đích:** Lưu yêu cầu hỗ trợ (họ tên, email/SĐT, tiêu đề, nội dung) vào CSDL để Admin tiếp nhận và phản hồi (kèm hiển thị thông tin email/hotline cửa hàng).
  - **HTTP & Endpoint dự kiến:**
    - `POST /api/v1/support/tickets` (Khách hàng gửi yêu cầu)
    - `GET /api/v1/admin/support/tickets`, `PATCH /api/v1/admin/support/tickets/{id}` (Admin xem & đánh dấu đã xử lý)
  - **Đầu vào chính:** `name`, `email`, `phone`, `subject`, `message`.
  - **Đầu ra chính:** Mã yêu cầu hỗ trợ đã tiếp nhận.

- [ ] **API-26: API Chat trực tuyến thời gian thực** (`Trực tiếp` ở mức ý tưởng *"chat trực tuyến"*, chưa rõ giải pháp kỹ thuật | `COULD`)
  - **Mục đích:** Trao đổi tin nhắn trực tiếp giữa khách hàng và nhân viên hỗ trợ (qua polling PHP hoặc WebSocket/Firebase).
  - **HTTP & Endpoint dự kiến:** `GET /api/v1/chats/messages`, `POST /api/v1/chats/messages` *(hoặc dịch vụ realtime nếu được xác nhận)*
  - **Đầu vào / Đầu ra chính:** `conversation_id`, `sender_id`, `content`, `created_at`. *(Cần GVHD chốt rõ yêu cầu live chat realtime hay form/widget liên hệ ở mục 11).*

---

## 7. Checklist UI

Trụ cột **UI** kiểm soát toàn bộ màn hình phía **Khách hàng**, phía **Quản trị viên** và khả năng **tương thích đa thiết bị**.

### 7.1. Phân hệ Khách hàng (Storefront / Customer UI)

- [ ] **UI-01: Trang chủ (`Home`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Điểm tiếp xúc đầu tiên giới thiệu sản phẩm công nghệ nổi bật, danh mục chính và dẫn hướng mua sắm.
  - **Thành phần chính:** Header/AppBar (logo, thanh tìm kiếm nhanh, nút danh mục, biểu tượng giỏ hàng kèm badge số lượng, nút đăng nhập/tài khoản), Banner giới thiệu, dải Danh mục nổi bật, lưới Sản phẩm mới/nổi bật, Footer (thông tin cửa hàng, kênh hỗ trợ email/SĐT).
  - **Thao tác người dùng:** Tìm kiếm nhanh từ header, chọn danh mục, bấm vào thẻ sản phẩm để xem chi tiết, thêm nhanh vào giỏ (nếu hỗ trợ), chuyển sang trang giỏ hàng/đăng nhập.
  - **Trạng thái giao diện cần xử lý:** `Loading` (skeleton/spinner khi tải danh mục và sản phẩm), `Empty` (khi chưa có sản phẩm), `Error` (mất kết nối API kèm nút "Thử lại"), `Authenticated` vs `Guest` trên thanh điều hướng.
  - **Tiêu chí nghiệm thu:** Tải và hiển thị đúng danh mục + tối thiểu 1 danh sách sản phẩm từ API; badge giỏ hàng cập nhật ngay khi số lượng thay đổi; không tràn khung (overflow) ở kích thước Desktop (1280px+) và Mobile (375px).

- [ ] **UI-02: Trang danh sách sản phẩm (`Product List`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Hiển thị toàn bộ hoặc danh sách sản phẩm theo nhóm/bộ lọc để khách hàng duyệt và so sánh nhanh.
  - **Thành phần chính:** Bộ lọc (theo danh mục, khoảng giá), thanh sắp xếp (mới nhất, giá tăng/giảm), lưới thẻ sản phẩm (ảnh, tên, giá, đánh giá sao, trạng thái còn/hết hàng), thanh phân trang hoặc nút "Xem thêm".
  - **Thao tác người dùng:** Chọn tiêu chí sắp xếp, lọc theo danh mục/giá, chuyển trang, bấm xem chi tiết sản phẩm.
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Empty` ("Không có sản phẩm phù hợp"), `Error`, `Out-of-stock` (nhãn "Hết hàng" trên thẻ).
  - **Tiêu chí nghiệm thu:** Thay đổi sắp xếp hoặc trang gọi đúng API tương ứng và cập nhật lưới sản phẩm chính xác; hiển thị rõ giá tiền (định dạng VNĐ) và trạng thái hết hàng.

- [ ] **UI-03: Trang danh mục sản phẩm (`Categories`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Hiển thị đầy đủ các nhóm sản phẩm công nghệ (điện thoại thông minh, máy tính, thiết bị gia dụng thông minh, phụ kiện...) giúp khách hàng điều hướng theo nhu cầu.
  - **Thành phần chính:** Lưới/danh sách thẻ danh mục (hình ảnh, tên danh mục, mô tả ngắn, số lượng sản phẩm nếu có).
  - **Thao tác người dùng:** Chọn một danh mục để mở danh sách sản phẩm thuộc danh mục đó.
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Empty`, `Error`.
  - **Tiêu chí nghiệm thu:** Hiển thị đúng toàn bộ danh mục đang hoạt động từ CSDL; nhấp vào danh mục bất kỳ điều hướng tới danh sách sản phẩm đã lọc đúng `category_id`.

- [ ] **UI-04: Trang chi tiết sản phẩm (`Product Detail`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cung cấp thông tin đầy đủ nhất về sản phẩm công nghệ để khách hàng quyết định mua.
  - **Thành phần chính:** Ảnh sản phẩm (gallery nếu nhiều ảnh), tên sản phẩm, giá bán, tình trạng tồn kho (số lượng còn lại / hết hàng), bộ chọn số lượng, nút **"Thêm vào giỏ hàng"**, mô tả chi tiết, bảng **thông số kỹ thuật**, khu vực hiển thị điểm & danh sách đánh giá sản phẩm.
  - **Thao tác người dùng:** Xem ảnh/thông số, tăng/giảm số lượng cần mua, bấm "Thêm vào giỏ hàng", chuyển xuống phần đánh giá.
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Error` (sản phẩm không tồn tại 404), `Out-of-stock` (khóa nút "Thêm vào giỏ hàng" khi `stock_quantity == 0`), `Success feedback` (Snackbar/Toast xác nhận đã thêm vào giỏ).
  - **Tiêu chí nghiệm thu:** Hiển thị đầy đủ ảnh, giá, mô tả, thông số kỹ thuật và tồn kho khớp DB; không cho chọn số lượng vượt tồn kho; bấm "Thêm vào giỏ hàng" cập nhật giỏ hàng và hiện thông báo phản hồi.

- [ ] **UI-05: Trang tìm kiếm sản phẩm (`Search`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cho phép người dùng nhập từ khóa tìm nhanh thiết bị công nghệ mong muốn.
  - **Thành phần chính:** Ô nhập từ khóa + nút tìm/xóa từ khóa, bộ lọc kết hợp (danh mục, giá), danh sách kết quả sản phẩm và tổng số kết quả tìm thấy.
  - **Thao tác người dùng:** Nhập từ khóa, nhấn Enter/Tìm kiếm, điều chỉnh bộ lọc, xóa từ khóa để tìm lại.
  - **Trạng thái giao diện cần xử lý:** `Initial` (gợi ý nhập từ khóa), `Loading`, `Empty` ("Không tìm thấy sản phẩm khớp với từ khóa ..."), `Error`.
  - **Tiêu chí nghiệm thu:** Nhập từ khóa hợp lệ trả về các sản phẩm có tên/mô tả phù hợp; từ khóa không tồn tại hiển thị thông báo rỗng rõ ràng, không crash ứng dụng.

- [ ] **UI-06: Trang giỏ hàng (`Cart`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cho phép khách hàng rà soát các sản phẩm đã chọn trước khi đặt hàng.
  - **Thành phần chính:** Danh sách dòng sản phẩm (ảnh nhỏ, tên, đơn giá, nút `-`/`+` chỉnh số lượng, thành tiền từng dòng, nút xóa), khung tóm tắt tổng tiền tạm tính, nút **"Tiến hành đặt hàng"**.
  - **Thao tác người dùng:** Tăng/giảm số lượng, xóa sản phẩm khỏi giỏ, bấm sang sản phẩm hoặc bấm đặt hàng.
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Empty` ("Giỏ hàng của bạn đang trống" kèm nút "Tiếp tục mua sắm"), `Error` (lỗi đồng bộ API hoặc vượt tồn kho), `Unauthenticated` (nhắc đăng nhập nếu yêu cầu đăng nhập mới dùng giỏ).
  - **Tiêu chí nghiệm thu:** Thêm/sửa/xóa sản phẩm cập nhật ngay thành tiền và tổng tiền trên UI và lưu bền vững qua F5/tải lại trang; không cho đặt hàng khi giỏ trống.

- [ ] **UI-07: Trang đặt hàng và thanh toán (`Checkout & Payment`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Thu thập thông tin giao hàng, lựa chọn phương thức thanh toán và xác nhận tạo đơn hàng.
  - **Thành phần chính:** Form thông tin người nhận (họ tên, SĐT, địa chỉ giao hàng, ghi chú – tự động điền sẵn từ hồ sơ nếu có), danh sách tóm tắt sản phẩm & tổng tiền, lựa chọn phương thức thanh toán (v1.0: COD / Chuyển khoản hiển thị thông tin hướng dẫn), nút **"Xác nhận đặt hàng"**, màn hình xác nhận đặt hàng thành công (hiển thị mã đơn).
  - **Thao tác người dùng:** Kiểm tra/chỉnh sửa địa chỉ nhận, chọn phương thức thanh toán, gửi đơn hàng.
  - **Trạng thái giao diện cần xử lý:** `Form Validation Error` (trường trống, SĐT sai định dạng), `Submitting/Loading` (khóa nút tránh bấm đúp tạo 2 đơn), `Error` (hết tồn kho giữa chừng), `Success` (chuyển màn xác nhận + làm trống giỏ).
  - **Tiêu chí nghiệm thu:** Chặn submit nếu thiếu thông tin bắt buộc; bấm xác nhận chỉ tạo đúng 1 đơn hàng trong DB, trừ tồn kho tương ứng và xóa sạch giỏ hàng.

- [ ] **UI-08: Trang đăng ký (`Register`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cho phép khách hàng mới tạo tài khoản trên hệ thống.
  - **Thành phần chính:** Form gồm Họ tên, Email, Số điện thoại, Mật khẩu, Nhập lại mật khẩu, nút "Đăng ký", liên kết chuyển sang "Đăng nhập".
  - **Thao tác người dùng:** Nhập thông tin, ẩn/hiện mật khẩu, bấm đăng ký.
  - **Trạng thái giao diện cần xử lý:** `Validation Error` (email sai, mật khẩu ngắn, không khớp), `Submitting`, `API Error` (email đã tồn tại), `Success` (thông báo và chuyển hướng sang đăng nhập hoặc trang chủ).
  - **Tiêu chí nghiệm thu:** Kiểm tra lỗi ngay trên form trước khi gọi API; đăng ký hợp lệ tạo bản ghi mới trong bảng `users` với mật khẩu đã mã hóa.

- [ ] **UI-09: Trang đăng nhập (`Login`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Xác thực người dùng để sử dụng giỏ hàng, đặt hàng, đánh giá và quản trị (nếu là Admin).
  - **Thành phần chính:** Form Email và Mật khẩu, nút ẩn/hiện mật khẩu, nút "Đăng nhập", liên kết tới "Đăng ký".
  - **Thao tác người dùng:** Nhập thông tin đăng nhập, bấm đăng nhập.
  - **Trạng thái giao diện cần xử lý:** `Validation Error`, `Submitting`, `Auth Error` ("Email hoặc mật khẩu không đúng"), `Success` (chuyển về Trang chủ hoặc Trang quản trị theo vai trò).
  - **Tiêu chí nghiệm thu:** Đăng nhập đúng tài khoản lưu token và giữ trạng thái đăng nhập sau khi reload trình duyệt; sai mật khẩu hiển thị thông báo rõ ràng mà không reset trắng form email.

- [ ] **UI-10: Trang thông tin cá nhân (`Profile`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cho phép người dùng xem/cập nhật thông tin tài khoản, đổi mật khẩu và đăng xuất.
  - **Thành phần chính:** Form thông tin cá nhân (Họ tên, Email chỉ đọc, SĐT, Địa chỉ), nút "Lưu thay đổi", tab/mục "Đổi mật khẩu" (`SHOULD`), nút "Đăng xuất", lối tắt sang "Lịch sử đơn hàng".
  - **Thao tác người dùng:** Chỉnh sửa thông tin, lưu cập nhật, đăng xuất.
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Saving`, `Validation Error`, `Success feedback`, `Unauthenticated` (redirect về Login).
  - **Tiêu chí nghiệm thu:** Thông tin cập nhật được lưu vào DB và hiển thị lại đúng sau khi tải lại trang; bấm "Đăng xuất" xóa token và quay về trạng thái Khách vãng lai.

- [ ] **UI-11: Trang lịch sử đơn hàng (`Order History & Order Detail`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cho phép khách hàng theo dõi tất cả đơn hàng đã đặt và tiến độ xử lý từng đơn.
  - **Thành phần chính:** Danh sách thẻ đơn hàng (mã đơn, ngày đặt, tổng tiền, trạng thái đơn, trạng thái thanh toán), bộ lọc theo trạng thái, hộp thoại/trang Chi tiết đơn hàng (danh sách sản phẩm đã mua, địa chỉ giao hàng, nút "Hủy đơn" khi đang chờ xác nhận).
  - **Thao tác người dùng:** Xem danh sách đơn, bấm xem chi tiết 1 đơn, lọc theo trạng thái, hủy đơn đang ở trạng thái `pending` (`SHOULD`).
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Empty` ("Bạn chưa có đơn hàng nào"), `Error`.
  - **Tiêu chí nghiệm thu:** Chỉ hiển thị đơn hàng thuộc về tài khoản đang đăng nhập; khi Admin đổi trạng thái đơn hàng, giao diện khách hàng phản ánh đúng trạng thái mới sau khi làm mới.

- [ ] **UI-12: Giao diện đánh giá sản phẩm (`Product Reviews`)** (`Trực tiếp` | `SHOULD`)
  - **Mục đích:** Cho phép khách hàng xem nhận xét từ người dùng khác và gửi đánh giá sao/bình luận cho sản phẩm (tích hợp trong trang Chi tiết sản phẩm hoặc mở rộng thành tab/trang riêng).
  - **Thành phần chính:** Điểm trung bình sao + tổng số lượt đánh giá, form gửi đánh giá (chọn 1–5 sao, ô nhập bình luận, nút gửi), danh sách đánh giá hiện có (tên người dùng, số sao, nội dung, ngày đăng).
  - **Thao tác người dùng:** Chọn số sao, nhập bình luận, gửi đánh giá; đọc các đánh giá trước đó.
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Empty` ("Chưa có đánh giá nào cho sản phẩm này"), `Unauthenticated` (nhắc đăng nhập để đánh giá), `Submitting`, `Error`.
  - **Tiêu chí nghiệm thu:** Người dùng đã đăng nhập gửi đánh giá thành công, bình luận xuất hiện trong danh sách và điểm trung bình sao được tính lại chính xác.

- [ ] **UI-13: Giao diện hỗ trợ khách hàng (`Customer Support`)** (`Trực tiếp` | `SHOULD` cho form liên hệ/email/điện thoại; `COULD` cho live chat)
  - **Mục đích:** Cung cấp kênh tương tác để khách hàng liên hệ cửa hàng khi cần tư vấn kỹ thuật hoặc hỗ trợ đơn hàng.
  - **Thành phần chính:** Thẻ thông tin liên hệ trực tiếp (Hotline `tel:`, Email `mailto:`, giờ làm việc), biểu mẫu gửi yêu cầu hỗ trợ (Họ tên, Email/SĐT, Tiêu đề, Nội dung), nút/widget mở khung chat trực tuyến (nếu triển khai ở mức `COULD`).
  - **Thao tác người dùng:** Nhấn gọi/gửi email nhanh hoặc điền form gửi yêu cầu hỗ trợ.
  - **Trạng thái giao diện cần xử lý:** `Validation Error`, `Submitting`, `Success` ("Đã ghi nhận yêu cầu hỗ trợ"), `Error`.
  - **Tiêu chí nghiệm thu:** Thông tin hotline và email hiển thị đúng, bấm được trên thiết bị hỗ trợ; gửi form thành công lưu yêu cầu vào CSDL và hiển thị thông báo xác nhận.

### 7.2. Phân hệ Quản trị viên (Admin UI)

> Toàn bộ màn hình Quản trị viên chỉ cho phép tài khoản có quyền `admin` truy cập (bắt buộc kiểm tra quyền ở cả Flutter Route Guard và PHP API Middleware).

- [ ] **UI-14: Giao diện quản trị sản phẩm (`Admin Products`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cho phép Admin quản lý toàn bộ danh mục sản phẩm công nghệ đang kinh doanh.
  - **Thành phần chính:** Thanh điều hướng Admin (Sidebar/Drawer), ô tìm kiếm nhanh sản phẩm, bảng/danh sách sản phẩm (ảnh, tên, danh mục, giá, tồn kho, nút Sửa/Xóa), nút **"Thêm sản phẩm mới"**, form Thêm/Sửa sản phẩm (tên, danh mục, giá, tồn kho ban đầu, mô tả, thông số kỹ thuật, upload ảnh).
  - **Thao tác người dùng:** Xem danh sách, thêm sản phẩm mới, chỉnh sửa sản phẩm, xóa/ẩn sản phẩm có hộp thoại xác nhận.
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Empty`, `Form Validation Error`, `Upload Error`, `Confirm Delete Dialog`, `Success`.
  - **Tiêu chí nghiệm thu:** Thêm/sửa/xóa sản phẩm từ giao diện Admin phản ánh ngay sang CSDL và hiển thị đồng bộ ở Trang chủ/Danh sách sản phẩm phía khách hàng.

- [ ] **UI-15: Giao diện quản lý danh mục (`Admin Categories`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cho phép Admin tạo và duy trì hệ thống phân loại sản phẩm công nghệ.
  - **Thành phần chính:** Bảng danh sách danh mục (tên, mô tả, số sản phẩm trực thuộc, nút Sửa/Xóa), nút **"Thêm danh mục"**, form/modal Thêm & Sửa danh mục.
  - **Thao tác người dùng:** Tạo mới, đổi tên/mô tả, xóa danh mục (có cảnh báo nếu danh mục đang chứa sản phẩm).
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Empty`, `Validation Error`, `Conflict Error` (khi xóa danh mục đang có sản phẩm), `Success`.
  - **Tiêu chí nghiệm thu:** Thêm/sửa/xóa danh mục lưu thành công vào DB; không làm lỗi dữ liệu các sản phẩm đang liên kết.

- [ ] **UI-16: Giao diện quản lý đơn hàng (`Admin Orders`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cho phép Admin theo dõi đơn hàng khách đặt và cập nhật trạng thái xử lý/thanh toán.
  - **Thành phần chính:** Bộ lọc theo trạng thái đơn (`Tất cả`, `Chờ xác nhận`, `Đã xác nhận`, `Đang giao`, `Hoàn thành`, `Đã hủy`), bảng đơn hàng (mã đơn, khách hàng, SĐT, tổng tiền, phương thức thanh toán, trạng thái, ngày đặt), màn/modal Chi tiết đơn & Dropdown đổi trạng thái.
  - **Thao tác người dùng:** Lọc đơn hàng, mở xem chi tiết các sản phẩm trong đơn, cập nhật trạng thái đơn và trạng thái thanh toán.
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Empty`, `Error`, `Updating Status`, `Success`.
  - **Tiêu chí nghiệm thu:** Admin đổi trạng thái đơn thành công, DB cập nhật tức thì; nếu chuyển sang `Đã hủy` từ trạng thái hợp lệ thì số lượng tồn kho được hoàn lại chính xác.

- [ ] **UI-17: Giao diện quản lý tồn kho (`Admin Inventory`)** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Cho phép Admin theo dõi nhanh số lượng hàng còn lại và điều chỉnh tồn kho từng sản phẩm mà không cần mở lại toàn bộ form chi tiết sản phẩm.
  - **Thành phần chính:** Bảng kiểm kê tồn kho (mã/tên sản phẩm, danh mục, số lượng tồn hiện tại, cảnh báo sắp hết hàng ví dụ `<= 5`, cảnh báo hết hàng `= 0`), ô/modal nhập số lượng mới và nút cập nhật nhanh.
  - **Thao tác người dùng:** Lọc sản phẩm sắp hết/hết hàng, nhập và lưu số lượng tồn kho mới.
  - **Trạng thái giao diện cần xử lý:** `Loading`, `Empty`, `Validation Error` (không cho nhập số âm), `Low-stock Highlight`, `Success`.
  - **Tiêu chí nghiệm thu:** Nhập số lượng hợp lệ (`>= 0`) cập nhật cột `stock_quantity` trong DB; nếu sản phẩm từ `0` được nhập lên `> 0`, trang Chi tiết sản phẩm phía khách hàng tự động mở khóa nút "Thêm vào giỏ hàng".

### 7.3. Yêu cầu giao diện chung & Tương thích thiết bị

- [ ] **UI-18: Hệ thống bố cục Responsive & Điều hướng đa thiết bị** (`Trực tiếp` | `MUST`)
  - **Mục đích:** Đảm bảo giao diện hoạt động mạch lạc trên Desktop (`>= 1024px`), Tablet (`600px–1023px`) và Mobile browser (`< 600px`).
  - **Thành phần chính:** Breakpoint chuẩn hóa (`LayoutBuilder` / `MediaQuery`), menu ngang cho Desktop thu gọn thành `Drawer` / `BottomNavigationBar` cho Mobile, hình ảnh và lưới thẻ tự co giãn số cột (ví dụ: 4 cột Desktop, 2–3 cột Tablet, 1–2 cột Mobile).
  - **Thao tác người dùng:** Thay đổi kích thước trình duyệt hoặc mở trên màn hình điện thoại và thực hiện đầy đủ các thao tác mua hàng/quản trị.
  - **Trạng thái giao diện cần xử lý:** Kiểm tra tràn ngang (`RenderFlex overflow`), nút bấm bị che khuất, bảng dữ liệu Admin cuộn ngang mượt trên màn hình nhỏ.
  - **Tiêu chí nghiệm thu:** Toàn bộ các màn hình MUST HAVE hiển thị không bị lỗi `RenderFlex overflow` và vẫn bấm được đầy đủ các nút hành động chính ở 3 mức chiều rộng `375px`, `768px`, `1280px`.

---

## 8. Bảng phân loại MoSCoW

Phân loại dưới đây bao phủ **toàn bộ 73 hạng mục checklist** ở 3 trụ cột (28 `TECH`, 27 `API` gồm `API-00`..`API-26`, 18 `UI`), đảm bảo ưu tiên dựng hoàn chỉnh một hệ thống thương mại điện tử B2C chạy được end-to-end trong phiên bản v1.0.

### 8.1. Tổng hợp phân loại

| Mức MoSCoW | Mã hạng mục thuộc nhóm | Số lượng | Lý do phân loại |
| :--- | :--- | :---: | :--- |
| **MUST HAVE** *(Bắt buộc cho v1.0)* | **Technology:** `TECH-01`, `TECH-02`, `TECH-03`, `TECH-04`, `TECH-05`, `TECH-07`, `TECH-09`, `TECH-10`, `TECH-11`, `TECH-12`, `TECH-13`, `TECH-14`, `TECH-15`, `TECH-16`, `TECH-17`, `TECH-18`, `TECH-22`, `TECH-23`, `TECH-25`, `TECH-26`, `TECH-27`, `TECH-28`<br>**API Integration:** `API-00`, `API-01`, `API-02`, `API-03`, `API-06`, `API-07`, `API-08` *(tìm kiếm cơ bản)*, `API-09`, `API-10`, `API-11`, `API-12`, `API-13`, `API-14`, `API-15`, `API-17`, `API-18`, `API-21`, `API-23`, `API-24`<br>**UI:** `UI-01`, `UI-02`, `UI-03`, `UI-04`, `UI-05`, `UI-06`, `UI-07`, `UI-08`, `UI-09`, `UI-10`, `UI-11`, `UI-14`, `UI-15`, `UI-16`, `UI-17`, `UI-18` | **57** | Tập hợp nền tảng kỹ thuật bắt buộc (Flutter Web + PHP + MySQL/phpMyAdmin + bảo mật) và trọn vẹn luồng nghiệp vụ B2C cốt lõi theo đề cương: xác thực, xem/tìm sản phẩm, giỏ hàng, đặt hàng + thanh toán cơ bản, lịch sử đơn, quản lý hồ sơ, và quản trị sản phẩm/danh mục/tồn kho/đơn hàng. Thiếu bất kỳ hạng mục nào thì hệ thống không vận hành thành sản phẩm B2C hoàn chỉnh được. |
| **SHOULD HAVE** *(Nên có, triển khai sau nhóm MUST)* | **Technology:** `TECH-06`, `TECH-19`, `TECH-20`, `TECH-21`<br>**API Integration:** `API-04`, `API-16`, `API-20`, `API-25`<br>**UI:** `UI-12`, `UI-13` | **10** | Đều là các chức năng quan trọng được đề cương nhắc đến (*đánh giá sản phẩm*, *kênh hỗ trợ khách hàng qua email/điện thoại*) hoặc bổ trợ chất lượng kỹ thuật (*lọc/định tuyến nâng cao, đổi mật khẩu, hủy đơn hàng đang chờ, kiểm thử Postman/Flutter Test, kiểm tra đa trình duyệt*). Có thể phát triển ngay sau khi luồng mua bán MUST HAVE chạy ổn định. |
| **COULD HAVE** *(Có thể bổ sung nếu còn thời gian)* | **API Integration:** `API-22`, `API-26` | **2** | Gồm *Quản lý người dùng phía Admin* (đề xuất bổ sung) và *Chat trực tuyến thời gian thực* (đề cương nhắc khái niệm *"chat trực tuyến"* nhưng phức tạp hơn nhiều so với kênh email/điện thoại/ticket ở mức `SHOULD`, nên chỉ làm nếu nhóm còn dư thời gian sau khi chốt xong các tính năng cốt lõi). |
| **WON'T HAVE (THIS TIME)** *(Chưa thực hiện trong v1.0)* | **Technology:** `TECH-08`, `TECH-24`<br>**API Integration:** `API-05`, `API-19` | **4** | Toàn bộ là đề xuất mở rộng chưa có căn cứ kỹ thuật trong đề cương hoặc vượt phạm vi nhóm đồ án v1.0: *build Mobile App Android/iOS riêng*, *CI/CD tự động*, *quên mật khẩu qua OTP/Email SMTP*, *tích hợp cổng thanh toán trực tuyến bên thứ ba (VNPay/MoMo/Stripe)*. |

### 8.2. Nguyên tắc nhất quán khi phân loại

- Không xếp bất kỳ chức năng cốt lõi nào (đăng ký, đăng nhập, xem/tìm sản phẩm, giỏ hàng, đặt hàng, quản trị sản phẩm/danh mục/tồn kho/đơn hàng) xuống `COULD` hoặc `WON'T`.
- Phân biệt rạch ròi: **ghi nhận thanh toán trên đơn hàng** (`COD` / chuyển khoản thủ công) nằm ở `MUST HAVE` (`API-18`), còn **tích hợp cổng thanh toán trực tuyến bên thứ ba** nằm ở `WON'T HAVE` (`API-19`) do đề cương không chỉ định cổng thanh toán cụ thể.
- Kênh **hỗ trợ khách hàng** chia làm 2 lớp: hiển thị hotline/email + biểu mẫu gửi yêu cầu hỗ trợ nằm ở `SHOULD HAVE` (`API-25`, `UI-13`), còn **chat trực tuyến thời gian thực** nằm ở `COULD HAVE` (`API-26`) để tránh rủi ro trễ tiến độ vì hạ tầng realtime.

---

## 9. Phạm vi triển khai phiên bản v1.0

### 9.1. Bảng tổng hợp phạm vi v1.0

| Hạng mục | Nhóm chức năng | Mức MoSCoW | Thuộc v1.0? | Lý do | Tiêu chí hoàn thành |
| :--- | :--- | :---: | :---: | :--- | :--- |
| Hạ tầng Flutter Web + PHP API + MySQL/phpMyAdmin + Git/Deploy (`TECH-01..05, 07, 09..18, 22, 23, 25..28`) | Nền tảng công nghệ & Bảo mật | `MUST` | **Có (Bắt buộc)** | Điều kiện tiên quyết theo đúng đề cương để chạy và triển khai web. | Chạy được local và môi trường deploy; schema SQL đầy đủ; mật khẩu mã hóa; CORS & JWT/Session hoạt động. |
| Quy chuẩn REST API JSON & xử lý lỗi tập trung (`API-00`) | Giao tiếp hệ thống | `MUST` | **Có (Bắt buộc)** | Đảm bảo mọi API nhất quán, Flutter xử lý lỗi không crash. | Mọi endpoint trả JSON đúng định dạng chuẩn và mã HTTP tương ứng. |
| Đăng ký, Đăng nhập, Đăng xuất, Hồ sơ cá nhân (`API-01..03, 21`, `UI-08..10`) | Tài khoản & Xác thực | `MUST` | **Có (Bắt buộc)** | Định danh khách hàng mua hàng và Admin quản trị. | Đăng ký/đăng nhập/đăng xuất thành công; sửa hồ sơ lưu DB; phân quyền Customer/Admin chính xác. |
| Trang chủ, Danh mục, Danh sách, Chi tiết, Tìm kiếm sản phẩm (`API-06..09`, `UI-01..05`) | Trưng bày & Tìm kiếm | `MUST` | **Có (Bắt buộc)** | Tính năng cốt lõi giúp khách xem thông số kỹ thuật và chọn sản phẩm công nghệ. | Hiển thị đúng sản phẩm, ảnh, giá, mô tả, thông số, tồn kho; tìm kiếm theo từ khóa và lọc danh mục chính xác. |
| Giỏ hàng (`API-11..13`, `UI-06`) | Mua sắm | `MUST` | **Có (Bắt buộc)** | Cầu nối trực tiếp từ xem sản phẩm sang đặt hàng. | Thêm, sửa số lượng (không vượt tồn kho), xóa sản phẩm; tính đúng tổng tiền và lưu bền vững. |
| Đặt hàng, Thanh toán cơ bản, Lịch sử đơn hàng (`API-14, 15, 18`, `UI-07, 11`) | Đơn hàng & Thanh toán | `MUST` | **Có (Bắt buộc)** | Hoàn tất chu trình mua hàng B2C và lưu đơn vào CSDL. | Tạo đơn hàng atomic, trừ tồn kho đúng, làm trống giỏ, ghi nhận phương thức thanh toán và xem lại được lịch sử đơn. |
| Quản trị Danh mục, Sản phẩm, Tồn kho, Đơn hàng (`API-10, 17, 23, 24`, `UI-14..17`) | Quản trị hệ thống (Admin) | `MUST` | **Có (Bắt buộc)** | Đáp ứng mục tiêu *"hệ thống quản lý sản phẩm, danh mục, giá cả, tồn kho, đơn hàng"*. | Admin CRUD được danh mục/sản phẩm, upload ảnh, sửa tồn kho và cập nhật trạng thái đơn hàng đồng bộ về phía khách. |
| Responsive đa màn hình (`UI-18`) | Tương thích UI | `MUST` | **Có (Bắt buộc)** | Đề cương yêu cầu tương thích nhiều thiết bị và trình duyệt. | Không vỡ giao diện ở 375px, 768px, 1280px trên Chrome/Edge. |
| Đánh giá sản phẩm (`API-20`, `UI-12`) | Tương tác sản phẩm | `SHOULD` | **Có (Pha 2 trong v1.0)** | Có trong đề cương; triển khai ngay sau khi luồng mua hàng ổn định. | Khách đăng nhập gửi được số sao (1–5) + bình luận; cập nhật điểm trung bình sản phẩm. |
| Hỗ trợ khách hàng qua Email/SĐT/Form (`API-25`, `UI-13`) | Chăm sóc khách hàng | `SHOULD` | **Có (Pha 2 trong v1.0)** | Đáp ứng mục tiêu hỗ trợ qua email/điện thoại ở mức khả thi trong v1.0. | Hiển thị hotline/email hoạt động và gửi form hỗ trợ lưu vào bảng `support_tickets`. |
| Đổi mật khẩu, Hủy đơn chờ xác nhận, Định tuyến URL, Bộ test Postman/Flutter (`TECH-06, 19..21`, `API-04, 16`) | Hoàn thiện trải nghiệm & QA | `SHOULD` | **Có (Pha 2 trong v1.0)** | Nâng độ hoàn thiện và độ tin cậy trước khi bảo vệ đồ án. | Đổi mật khẩu thành công; hủy đơn `pending` hoàn kho; collection Postman & `flutter test` pass. |
| Chat trực tuyến realtime, Quản lý user phía Admin (`API-22, 26`) | Mở rộng hỗ trợ & quản trị | `COULD` | **Tùy tiến độ (Có thể để sau v1.0)** | Phát sinh độ phức tạp hạ tầng realtime hoặc nằm ngoài phạm vi đề cương. | Nếu làm: gửi/nhận tin nhắn 2 chiều; Admin khóa/mở tài khoản khách. |
| Cổng thanh toán trực tuyến, Quên mật khẩu OTP, Mobile App riêng, CI/CD (`TECH-08, 24`, `API-05, 19`) | Mở rộng tương lai | `WON'T` | **Không (Sau v1.0)** | Chưa có đặc tả trong đề cương, cần dịch vụ bên thứ ba/thời gian ngoài v1.0. | Giữ lại dưới dạng hướng phát triển trong báo cáo đồ án. |

### 9.2. Tóm tắt lộ trình phạm vi v1.0

1. **Những chức năng chắc chắn phải hoàn thành (MVP v1.0 – MUST HAVE):**
   - Thiết lập hoàn chỉnh môi trường **Flutter Web + PHP REST API + MySQL/phpMyAdmin**, bảo mật mật khẩu/token và triển khai truy cập được qua web.
   - Phân hệ khách hàng: Đăng ký, Đăng nhập, Đăng xuất, Xem/Cập nhật hồ sơ, Trang chủ, Danh mục, Danh sách sản phẩm, Chi tiết sản phẩm (kèm thông số kỹ thuật), Tìm kiếm sản phẩm, Giỏ hàng, Đặt hàng (thanh toán COD/chuyển khoản ghi nhận) và Lịch sử đơn hàng.
   - Phân hệ quản trị (Admin): Quản lý danh mục, Quản lý sản phẩm (kèm ảnh, giá, thông số), Quản lý tồn kho, Quản lý và cập nhật trạng thái đơn hàng.
2. **Những chức năng có thể triển khai sau nhóm MUST trong v1.0 hoặc bản cập nhật kế tiếp (SHOULD & COULD):**
   - Ngay trong giai đoạn hoàn thiện v1.0 (`SHOULD`): Đánh giá sản phẩm, Kênh hỗ trợ khách hàng (form ticket + hotline/email), Đổi mật khẩu, Hủy đơn hàng khi chờ xác nhận, bộ test Postman + `flutter test`.
   - Chỉ bổ sung nếu dư thời gian (`COULD`): Chat trực tuyến thời gian thực, Quản lý danh sách người dùng phía Admin.
3. **Những chức năng chưa thực hiện trong phiên bản đầu tiên (WON'T HAVE):**
   - Tích hợp cổng thanh toán trực tuyến bên thứ ba (VNPay, MoMo, Stripe) và webhook tự động.
   - Quên mật khẩu gửi OTP/Email tự động.
   - Phát hành ứng dụng di động Android/iOS riêng biệt và thiết lập CI/CD tự động.
4. **Những vấn đề cần xác nhận thêm với giảng viên / GVHD:** Chi tiết tại [Mục 11](#11-các-vấn-đề-còn-cần-xác-nhận).

---

## 10. Tiêu chí nghiệm thu

Mọi hạng mục trong v1.0 chỉ được đánh dấu hoàn thành khi vượt qua các kịch bản kiểm thử (Pass/Fail) dưới đây:

### 10.1. Nghiệm thu nền tảng kỹ thuật & Bảo mật

| Mã TC | Hạng mục kiểm tra | Điều kiện & Thao tác kiểm thử | Kết quả nghiệm thu mong đợi |
| :--- | :--- | :--- | :--- |
| **AC-TECH-01** | Lưu trữ mật khẩu an toàn | Đăng ký tài khoản mới và mở bảng `users` trong phpMyAdmin. | Trường `password` lưu chuỗi hash (`$2y$...` / Argon2), không đọc được mật khẩu gốc. |
| **AC-TECH-02** | Bảo vệ quyền truy cập Admin | Dùng token tài khoản `customer` gọi API `POST /api/v1/admin/products` hoặc mở URL màn hình Admin. | API trả về `403 Forbidden`; UI không hiển thị chức năng Admin và điều hướng ra khỏi trang quản trị. |
| **AC-TECH-03** | Giao tiếp CORS trên Flutter Web | Chạy Flutter Web ở domain/port khác với PHP API và thực hiện đăng nhập, tải sản phẩm. | Trình duyệt không báo lỗi CORS; mọi request HTTP hợp lệ nhận JSON chuẩn. |
| **AC-TECH-04** | Khả năng triển khai truy cập | Truy cập URL bản build Flutter Web đã triển khai từ trình duyệt mới (ẩn danh). | Trang web tải hoàn tất, hiển thị sản phẩm từ CSDL thật và thực hiện được luồng đăng nhập – đặt hàng. |

### 10.2. Nghiệm thu nghiệp vụ Khách hàng

| Mã TC | Hạng mục kiểm tra | Điều kiện & Thao tác kiểm thử | Kết quả nghiệm thu mong đợi |
| :--- | :--- | :--- | :--- |
| **AC-CUS-01** | Đăng ký tài khoản hợp lệ | Nhập đầy đủ họ tên, email chưa tồn tại, SĐT, mật khẩu khớp và bấm Đăng ký; thử lại với email đã tồn tại. | Lần 1: tạo user trong bảng `users`, trả `201`. Lần 2: báo lỗi trùng email, không tạo bản ghi trùng. |
| **AC-CUS-02** | Đăng nhập và Đăng xuất | Nhập đúng email/mật khẩu -> tải lại trang (F5) -> bấm Đăng xuất. | Sau F5 vẫn giữ trạng thái đăng nhập; sau Đăng xuất xóa token, không còn truy cập được trang Hồ sơ/Lịch sử đơn. |
| **AC-CUS-03** | Hiển thị danh mục & chi tiết sản phẩm | Chọn một danh mục, sau đó mở chi tiết một sản phẩm công nghệ bất kỳ. | Hiển thị đúng ảnh, tên, giá, mô tả, thông số kỹ thuật và số lượng tồn kho khớp 100% với bản ghi trong phpMyAdmin. |
| **AC-CUS-04** | Tìm kiếm sản phẩm | Nhập từ khóa có trong tên sản phẩm (VD: `"iPhone"` hoặc `"Laptop"`), sau đó nhập chuỗi không tồn tại (`"xyz999"`). | Trường hợp 1: trả đúng các sản phẩm khớp từ khóa. Trường hợp 2: hiển thị trạng thái rỗng rõ ràng, không lỗi giao diện. |
| **AC-CUS-05** | Thêm, sửa, xóa giỏ hàng | Thêm sản phẩm A vào giỏ, tăng số lượng từ 1 lên 2, thử tăng vượt `stock_quantity`, rồi xóa sản phẩm khỏi giỏ. | Số lượng và tổng tiền tính đúng; hệ thống chặn khi vượt tồn kho; xóa sản phẩm làm giỏ hàng rỗng cả trên UI lẫn DB. |
| **AC-CUS-06** | Tạo đơn hàng & Trừ tồn kho | Với sản phẩm có `stock_quantity = 5`, đặt mua số lượng `2` với đầy đủ địa chỉ nhận và bấm Xác nhận đặt hàng. | Hệ thống trả mã đơn hàng, lưu bản ghi vào `orders` và `order_items`, trừ `stock_quantity` còn `3`, và xóa sạch giỏ hàng. |
| **AC-CUS-07** | Lịch sử đơn hàng | Mở trang Lịch sử đơn hàng sau khi đặt hàng thành công. | Hiển thị đơn vừa tạo với đúng mã đơn, tổng tiền, sản phẩm đã mua và trạng thái `pending`. |
| **AC-CUS-08** | Đánh giá sản phẩm *(SHOULD)* | Đăng nhập tài khoản khách hàng, vào Chi tiết sản phẩm, chọn 5 sao + nhập bình luận và gửi. | Đánh giá hiển thị trong danh sách ngay lập tức, lưu vào bảng `reviews` và cập nhật điểm trung bình sản phẩm. |
| **AC-CUS-09** | Hỗ trợ khách hàng *(SHOULD)* | Mở trang Hỗ trợ khách hàng, kiểm tra link SĐT/Email và điền form gửi yêu cầu. | Hotline/Email hiển thị rõ; form lưu thành công yêu cầu vào bảng `support_tickets` và thông báo xác nhận cho người dùng. |

### 10.3. Nghiệm thu nghiệp vụ Quản trị viên & UI

| Mã TC | Hạng mục kiểm tra | Điều kiện & Thao tác kiểm thử | Kết quả nghiệm thu mong đợi |
| :--- | :--- | :--- | :--- |
| **AC-ADM-01** | Quản lý danh mục & sản phẩm | Đăng nhập Admin, tạo 1 danh mục mới, thêm 1 sản phẩm thuộc danh mục đó kèm ảnh và thông số, sau đó sửa giá. | Sản phẩm và giá mới hiển thị ngay trên trang khách hàng; ảnh tải được không lỗi 404. |
| **AC-ADM-02** | Quản lý tồn kho | Cập nhật tồn kho sản phẩm đang có `stock_quantity = 0` lên `10` tại màn hình Quản lý tồn kho. | CSDL cập nhật thành `10`; nút "Thêm vào giỏ hàng" ở trang Chi tiết sản phẩm phía khách chuyển từ khóa sang hoạt động. |
| **AC-ADM-03** | Quản lý trạng thái đơn hàng | Admin chuyển đơn hàng vừa đặt từ `pending` sang `confirmed` và `shipping` (và thử hủy 1 đơn khác). | Khách hàng xem lại đơn thấy đúng trạng thái mới; đơn bị hủy hoàn trả đúng số lượng tồn kho về sản phẩm. |
| **AC-UI-01** | Tương thích kích thước màn hình | Kiểm tra các màn hình chính (Trang chủ, Chi tiết, Giỏ hàng, Checkout, Admin) ở độ rộng `375px`, `768px`, `1280px`. | Không xuất hiện lỗi `RenderFlex overflow`, chữ không bị cắt mất nội dung, các nút hành động chính bấm được bình thường. |

---

## 11. Các vấn đề còn cần xác nhận

Trước khi chốt thiết kế chi tiết và phân công code cho nhóm 3–4 sinh viên, cần trao đổi và xác nhận lại với **TS. Đỗ Oanh Cương / giảng viên hướng dẫn** 7 điểm sau:

1. **Nền tảng mục tiêu của Flutter:** Đề tài ghi *"trên nền tảng Flutter"*, nhưng toàn bộ phần nội dung, kết quả dự kiến và tài liệu tham khảo lại mô tả *"trang web"*, *"Flutter Web"*. Cần xác nhận: chỉ cần nộp bản **Flutter Web** chạy trên trình duyệt đa thiết bị hay bắt buộc phải build thêm ứng dụng **Android/iOS**?
2. **Phạm vi chức năng Thanh toán:** Mục Kết quả dự kiến chỉ ghi *"thanh toán"*. Cần xác nhận: phiên bản v1.0 dùng **COD / chuyển khoản ghi nhận đơn hàng** là đạt yêu cầu, hay bắt buộc phải tích hợp **cổng thanh toán trực tuyến Sandbox (VNPay / MoMo)**?
3. **Cơ chế Hỗ trợ khách hàng:** Đề cương nêu *"chat trực tuyến, hỗ trợ qua email hoặc điện thoại"*. Cần xác nhận: chat trực tuyến có bắt buộc xử lý **realtime (WebSocket/Firebase)** không, hay dùng **hệ thống gửi yêu cầu hỗ trợ (Ticket/Form) + liên kết Email/Hotline** là phù hợp với kiến trúc PHP?
4. **Kiến trúc PHP Backend:** Nhóm được tổ chức **PHP REST API thuần (PDO)** hay khuyến khích sử dụng framework PHP (như **Laravel / Slim**)?
5. **Làm rõ thuật ngữ Cơ sở dữ liệu:** Đề cương ghi *"cơ sở dữ liệu phpMyAdmin"*. Cần thống nhất ghi chuẩn trong báo cáo chính thức là **Hệ quản trị CSDL MySQL (hoặc MariaDB), quản trị thông qua công cụ phpMyAdmin**.
6. **Phạm vi phân hệ Quản trị viên (Admin):** Admin có cần tách thành **web portal riêng** hay tích hợp chung trong cùng ứng dụng Flutter Web (phân quyền theo vai trò khi đăng nhập)? Có yêu cầu thêm chức năng quản lý danh sách người dùng phía Admin hay không?
7. **Thông tin hành chính trên đề cương:** Đề cương mẫu đang để trống phần *"Sinh viên thực hiện: …"*, trong khi bài tập thực hành làm theo **nhóm 3–4 sinh viên**. Cần cập nhật đầy đủ danh sách thành viên nhóm và phân chia đầu việc theo checklist này.

---

## 12. Kết luận

Tài liệu `CHECKLIST_PHAM_VI_DATN.md` đã tổng hợp đầy đủ đề cương tóm tắt của đề tài **"Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter"** và chuyển hóa thành **73 đầu việc cụ thể** trên cả 3 trụ cột **Technology – API Integration – UI**, phân loại rõ ràng theo **MoSCoW** và gắn **tiêu chí nghiệm thu kiểm chứng được**.

Với phạm vi **v1.0** đã chốt:
- Nhóm phát triển có lộ trình an toàn, tập trung hoàn thành chắc chắn **57 hạng mục MUST HAVE** để sớm có sản phẩm thương mại điện tử B2C hoàn chỉnh từ giao diện Flutter Web, PHP REST API đến cơ sở dữ liệu MySQL/phpMyAdmin.
- **10 hạng mục SHOULD HAVE** (gồm đánh giá sản phẩm, hỗ trợ khách hàng qua form/email/SĐT, đổi mật khẩu, hủy đơn hàng và kiểm thử) đóng vai trò hoàn thiện chất lượng sản phẩm ngay sau khi xong luồng lõi.
- Các phần phức tạp hoặc chưa có căn cứ trong đề cương đã được tách rõ sang **COULD HAVE** và **WON'T HAVE (THIS TIME)** kèm danh sách câu hỏi xác nhận giảng viên, giúp kiểm soát rủi ro trượt tiến độ đồ án.
