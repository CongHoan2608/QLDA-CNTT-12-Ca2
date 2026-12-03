# 02. Danh sách các hạng mục công việc và yêu cầu liên quan

> Danh sách dưới đây gồm **20 hạng mục** (`REQ-01` đến `REQ-20`), bao quát đầy đủ các khía cạnh: Dữ liệu & Tri thức, Lõi AI Agent, Giao diện người dùng, Tích hợp mở rộng và Yêu cầu phi chức năng/Vận hành.

---

## Bảng tổng hợp các hạng mục công việc / yêu cầu

| Mã | Nhóm hạng mục | Tên hạng mục / Yêu cầu | Mô tả chi tiết |
| :--- | :--- | :--- | :--- |
| **REQ-01** | Dữ liệu & Tri thức | Thu thập và chuẩn hóa bộ dữ liệu xu hướng ngành nghề | Tổng hợp dữ liệu báo cáo thị trường lao động, mô tả công việc, kỹ năng yêu cầu và mức lương tham khảo cho 5–8 nhóm ngành trọng điểm. |
| **REQ-02** | Dữ liệu & Tri thức | Xây dựng cơ sở tri thức vector (Vector DB / RAG) | Lưu trữ và đánh chỉ mục dữ liệu ngành nghề, lộ trình học tập để AI Agent truy xuất thông tin có căn cứ. |
| **REQ-03** | Dữ liệu & Tri thức | Cơ chế cập nhật dữ liệu định kỳ tự động (Scheduled Pipeline) | Lập lịch tự động thu thập, làm sạch và cập nhật dữ liệu tuyển dụng mới hàng tuần/tháng từ các nguồn mở. |
| **REQ-04** | Lõi AI Agent | Thiết kế kiến trúc AI Agent và quy trình suy luận (Workflow) | Xây dựng Agent có khả năng phân tích ý định, lập kế hoạch truy xuất dữ liệu (Tool Calling) và tổng hợp câu trả lời theo ngữ cảnh. |
| **REQ-05** | Lõi AI Agent | Module phân loại & thu thập hồ sơ người dùng (THPT / Sinh viên) | Giao diện/hội thoại ngắn thu thập thông tin đầu vào: cấp học, môn học mạnh/chuyên ngành, sở thích, mục tiêu nghề nghiệp. |
| **REQ-06** | Lõi AI Agent | Chức năng phân tích xu hướng & mức độ cạnh tranh ngành | Agent tổng hợp và giải thích xu hướng tăng/giảm nhu cầu nhân lực, kỹ năng nổi bật và tác động của tự động hóa/AI. |
| **REQ-07** | Lõi AI Agent | Chức năng gợi ý ngành nghề phù hợp & phân tích Skill Gap | Đối chiếu hồ sơ người dùng với yêu cầu thị trường để đề xuất top ngành phù hợp và liệt kê các kỹ năng còn thiếu. |
| **REQ-08** | Lõi AI Agent | Sinh lộ trình học tập cá nhân hóa (Learning Roadmap) | Tạo lộ trình theo mốc thời gian (chọn tổ hợp/ôn thi cho THPT; học kỹ năng/chứng chỉ/dự án cho Sinh viên). |
| **REQ-09** | Lõi AI Agent | Trích dẫn nguồn dữ liệu trong câu trả lời (Citation & Guardrails) | Đảm bảo AI Agent đính kèm nguồn tham khảo khi đưa số liệu và từ chối trả lời các nội dung ngoài phạm vi hướng nghiệp. |
| **REQ-10** | Giao diện & UX | Giao diện web hội thoại (Chat UI) tương tác với AI Agent | Trang web cho phép người dùng đặt câu hỏi tự nhiên, xem câu trả lời có định dạng rõ ràng (bảng, danh sách). |
| **REQ-11** | Giao diện & UX | Bảng điều khiển trực quan hóa xu hướng (Dashboard / Charts) | Hiển thị biểu đồ so sánh nhu cầu tuyển dụng, mức lương tham khảo và top kỹ năng theo từng nhóm ngành. |
| **REQ-12** | Giao diện & UX | Đăng ký / Đăng nhập và lưu lịch sử tư vấn cá nhân | Cho phép người dùng tạo tài khoản để lưu lại hồ sơ năng lực, các phiên chat và lộ trình đã tạo. |
| **REQ-13** | Giao diện & UX | Bài trắc nghiệm hướng nghiệp nhanh tích hợp (Holland / RIASEC) | Cung cấp bộ câu hỏi trắc nghiệm chuẩn hóa để hỗ trợ học sinh THPT chưa rõ sở thích xác định nhóm tính cách nghề nghiệp. |
| **REQ-14** | Giao diện & UX | Xuất báo cáo phân tích & lộ trình ra file PDF | Cho phép người dùng tải về bản tổng hợp phân tích ngành và lộ trình học tập dưới dạng PDF để lưu trữ hoặc chia sẻ. |
| **REQ-15** | Tích hợp mở rộng | Phân tích CV / Bảng điểm tải lên (PDF Upload) | Cho phép sinh viên tải lên CV hoặc bảng điểm hiện tại để Agent tự động trích xuất kỹ năng thay vì nhập tay. |
| **REQ-16** | Tích hợp mở rộng | Gợi ý khóa học cụ thể từ các nền tảng (Coursera, Udemy...) | Liên kết API/dữ liệu khóa học thực tế tương ứng với từng kỹ năng trong lộ trình gợi ý. |
| **REQ-17** | Tích hợp mở rộng | Kết nối Mentor / Chuyên gia hướng nghiệp trực tiếp | Tính năng đặt lịch chat hoặc video call với cố vấn nghề nghiệp là người thật trong hệ thống. |
| **REQ-18** | Tích hợp mở rộng | Phát triển ứng dụng di động riêng (Mobile App iOS/Android) | Xây dựng app native trên điện thoại và hệ thống thông báo đẩy (Push Notification). |
| **REQ-19** | Phi chức năng & QA | Kiểm thử độ chính xác, ảo giác AI và bảo mật dữ liệu | Đánh giá chất lượng câu trả lời của Agent bằng bộ test case (THPT & Sinh viên), đảm bảo không rò rỉ dữ liệu cá nhân. |
| **REQ-20** | Phi chức năng & QA | Triển khai hệ thống (Deployment) & Giám sát hiệu năng | Đưa hệ thống web lên môi trường server/cloud, tối ưu thời gian phản hồi (< 5–8 giây/lượt) và ghi log lỗi. |