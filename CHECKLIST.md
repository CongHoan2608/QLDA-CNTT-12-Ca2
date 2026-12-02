# Checklist Phạm Vi Đồ Án Tốt Nghiệp (v1.0)

**Đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter  
**GVHD:** TS. Đỗ Oanh Cương – Khoa CNTT, Trường ĐH Thủy Lợi  
**Tài liệu đầu vào:** [`docs/de-cuong-mau.md`](./docs/de-cuong-mau.md)

---

## Bước 1: Trích xuất mục tiêu cốt lõi từ Đề cương

1. **Xây dựng website chuyên nghiệp, hấp dẫn:** Giao diện trực quan, thân thiện, dễ sử dụng, dễ tìm kiếm và tương thích trên nhiều thiết bị/trình duyệt.
2. **Xây dựng hệ thống quản lý sản phẩm & bán hàng hiệu quả:** Quản lý đầy đủ thông tin sản phẩm, danh mục, giá cả, số lượng hàng tồn kho và đơn hàng.
3. **Tăng cường trải nghiệm mua sắm trực tuyến:** Đảm bảo luồng mua sắm thuận tiện và an toàn (xem danh sách, hình ảnh, mô tả, thông số kỹ thuật, tìm kiếm, đánh giá, giỏ hàng, thanh toán, quản lý tài khoản).
4. **Xây dựng kênh tương tác và hỗ trợ khách hàng:** Hỗ trợ qua chat trực tuyến, email hoặc điện thoại.

> **Lưu ý chuẩn hóa kỹ thuật:** Đề cương gốc ghi *"sử dụng cơ sở dữ liệu phpMyAdmin"*. Thực tế **phpMyAdmin** là công cụ quản trị web, hệ quản trị CSDL phía dưới là **MySQL / MariaDB**.

---

## Bước 2: Checklist 3 Trụ Cột

### Trụ cột 1: Công nghệ & Cơ sở dữ liệu (Tech Stack & Database)
- [ ] Khởi tạo project **Flutter (Dart)** hỗ trợ target Web (`flutter_web`), tổ chức thư mục rõ ràng (`models`, `services`, `providers`, `screens`, `widgets`).
- [ ] Lựa chọn giải pháp quản lý trạng thái (`Provider` / `Riverpod` / `Bloc`) và thư viện gọi HTTP (`http` hoặc `dio`).
- [ ] Khởi tạo backend **PHP** theo mô hình RESTful API trả về JSON.
- [ ] Thiết kế và tạo CSDL **MySQL / MariaDB** trên **phpMyAdmin** gồm các bảng tối thiểu:
  - `users` (tài khoản, mật khẩu, thông tin cá nhân, vai trò `customer` / `admin`)
  - `categories` (danh mục sản phẩm công nghệ)
  - `products` (tên, giá, số lượng tồn kho, mô tả, thông số kỹ thuật, hình ảnh, `category_id`)
  - `cart_items` (giỏ hàng gắn với người dùng)
  - `orders` & `order_items` (đơn hàng, tổng tiền, trạng thái đơn, chi tiết mặt hàng)
  - `reviews` (đánh giá số sao, bình luận theo sản phẩm)
  - `support_requests` / `messages` (lưu yêu cầu hỗ trợ hoặc tin nhắn chat)
- [ ] Bảo mật cơ bản: Dùng `PDO` (Prepared Statements) chống SQL Injection, mã hóa mật khẩu bằng `password_hash`, xác thực token/session.
- [ ] Cấu hình **CORS** trên PHP để Flutter Web gọi API không bị trình duyệt chặn.
- [ ] Triển khai (deploy) website và backend lên môi trường chạy thực tế có thể truy cập được.

### Trụ cột 2: Hạ tầng API (Backend Endpoints)
- [ ] Chuẩn hóa format JSON trả về (`status`, `message`, `data`) và HTTP status code (`200`, `201`, `400`, `401`, `404`, `500`).
- [ ] **Nhóm Auth & Tài khoản:**
  - `POST /api/auth/register` – Đăng ký tài khoản
  - `POST /api/auth/login` – Đăng nhập, trả về thông tin user + token
  - `GET / PUT /api/users/profile` – Xem và cập nhật thông tin tài khoản
- [ ] **Nhóm Sản phẩm & Danh mục:**
  - `GET /api/categories` – Lấy danh sách danh mục
  - `GET /api/products` – Lấy danh sách sản phẩm (hỗ trợ tìm kiếm theo từ khóa, lọc danh mục, phân trang)
  - `GET /api/products/{id}` – Chi tiết sản phẩm (ảnh, mô tả, thông số kỹ thuật, tồn kho)
  - `POST / PUT / DELETE /api/products` & `/api/categories` – API quản trị cho Admin
- [ ] **Nhóm Giỏ hàng:**
  - `GET /api/cart` – Lấy danh sách sản phẩm trong giỏ
  - `POST /api/cart/add` – Thêm sản phẩm vào giỏ (kiểm tra tồn kho)
  - `PUT /api/cart/update` & `DELETE /api/cart/remove` – Cập nhật số lượng / xóa khỏi giỏ
- [ ] **Nhóm Đơn hàng & Thanh toán:**
  - `POST /api/orders` – Tạo đơn hàng từ giỏ hàng, kiểm tra & trừ tồn kho (transaction)
  - `GET /api/orders` & `GET /api/orders/{id}` – Lịch sử đơn hàng của khách
  - `PUT /api/orders/{id}/status` – Admin cập nhật trạng thái đơn hàng
- [ ] **Nhóm Đánh giá & Hỗ trợ:**
  - `GET / POST /api/products/{id}/reviews` – Xem và gửi đánh giá sản phẩm
  - `POST /api/support` (hoặc API chat) – Gửi yêu cầu hỗ trợ / trao đổi trực tuyến

### Trụ cột 3: Giao diện người dùng (UI/UX – Flutter Web)
- [ ] Thiết kế layout **Responsive** tương thích Desktop, Tablet và Mobile trên các trình duyệt phổ biến.
- [ ] **Header & Footer:** Logo, thanh tìm kiếm, icon giỏ hàng (kèm số lượng), nút đăng nhập/tài khoản, thông tin liên hệ (email, điện thoại).
- [ ] **Trang chủ & Danh sách sản phẩm:** Banner, danh mục sản phẩm công nghệ, lưới sản phẩm, thanh tìm kiếm và bộ lọc.
- [ ] **Trang Chi tiết sản phẩm:** Gallery hình ảnh, giá bán, tình trạng tồn kho, mô tả, bảng thông số kỹ thuật, danh sách/form đánh giá, nút *Thêm vào giỏ hàng*.
- [ ] **Trang Giỏ hàng & Thanh toán:** Tăng/giảm số lượng, xóa sản phẩm, tính tổng tiền, nhập thông tin nhận hàng, chọn phương thức thanh toán và xác nhận đặt hàng.
- [ ] **Trang Tài khoản:** Đăng ký, đăng nhập, chỉnh sửa thông tin cá nhân, xem lịch sử đơn hàng.
- [ ] **Kênh hỗ trợ khách hàng:** Hộp thoại chat trực tuyến / form gửi hỗ trợ qua email và hiển thị số điện thoại hỗ trợ.
- [ ] **Giao diện Quản trị (Admin):** Quản lý danh mục, sản phẩm, giá cả, số lượng tồn kho và xử lý đơn hàng.

---

## Bước 3: Chốt Phạm Vi MoSCoW – Phiên bản v1.0

| Nhóm ưu tiên | Hạng mục | Mô tả chi tiết phạm vi v1.0 |
| :--- | :--- | :--- |
| **M – Must Have**<br>*(Bắt buộc có để nghiệm thu v1.0)* | **Xác thực & Tài khoản** | Đăng ký, đăng nhập, phân quyền Khách hàng / Admin, quản lý thông tin cá nhân. |
| | **Danh mục & Sản phẩm** | Hiển thị danh sách sản phẩm công nghệ, tìm kiếm theo từ khóa, xem chi tiết (ảnh, mô tả, thông số kỹ thuật). |
| | **Giỏ hàng & Đặt hàng** | Thêm/sửa/xóa sản phẩm trong giỏ, đặt hàng (COD / chuyển khoản), kiểm tra & trừ tồn kho. |
| | **Quản trị cơ bản (Admin)** | CRUD sản phẩm, danh mục, giá cả, tồn kho; xem & cập nhật trạng thái đơn hàng. |
| | **Triển khai Web** | Build Flutter Web kết nối thông suốt với PHP + MySQL, chạy ổn định trên trình duyệt. |
| **S – Should Have**<br>*(Nên có để đáp ứng đủ mục tiêu đề cương)* | **Đánh giá sản phẩm** | Khách hàng xem và gửi đánh giá (số sao + bình luận) cho sản phẩm. |
| | **Lịch sử đơn hàng** | Khách hàng theo dõi danh sách và trạng thái các đơn hàng đã đặt. |
| | **Kênh hỗ trợ khách hàng** | Form liên hệ hỗ trợ qua email, hiển thị hotline và hộp thoại chat cơ bản. |
| | **Bộ lọc nâng cao** | Lọc sản phẩm theo khoảng giá, danh mục kết hợp sắp xếp theo giá/mới nhất. |
| **C – Could Have**<br>*(Làm thêm nếu dư thời gian)* | **Chat trực tuyến real-time** | Tích hợp WebSocket hoặc polling để chat tức thời giữa khách và nhân viên hỗ trợ. |
| | **Cổng thanh toán online** | Tích hợp thanh toán sandbox (VNPay / MoMo) thay vì chỉ COD. |
| | **Thống kê doanh thu** | Biểu đồ thống kê đơn hàng và doanh thu cơ bản cho Admin. |
| **W – Won't Have (v1.0)**<br>*(Chưa làm trong v1.0, để mở rộng sau)* | **App Mobile Native riêng** | Đóng gói phát hành lên Google Play / App Store (v1.0 tập trung Web theo đề cương). |
| | **Gợi ý sản phẩm bằng AI** | Hệ thống Recommendation Engine gợi ý cá nhân hóa phức tạp. |
| | **Đa nhà bán (Marketplace)** | Chỉ phục vụ mô hình B2C một nhà bán duy nhất. |