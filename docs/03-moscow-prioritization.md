03- Phân loại các hạng mục theo phương pháp MOSCOW
# 03. Phân loại các hạng mục theo phương pháp MoSCoW

Để đảm bảo dự án khả thi trong thời gian thực hiện (8–12 tuần) và tránh rủi ro phình to phạm vi (*Scope Creep*), toàn bộ **20 hạng mục** đã liệt kê ở [`02-work-items-requirements.md`](02-work-items-requirements.md) được phân loại vào 4 nhóm ưu tiên theo phương pháp **MoSCoW** như sau:

---

## 1. Must have (Bắt buộc phải có)

> **Tiêu chí:** Những hạng mục tối quan trọng tạo nên giá trị cốt lõi của hệ thống AI Agent phân tích xu hướng ngành nghề. Nếu thiếu bất kỳ hạng mục nào trong nhóm này, sản phẩm không thể hoạt động đúng mục tiêu hoặc không đủ điều kiện nghiệm thu.

| Mã | Tên hạng mục | Lý do xếp vào nhóm Must have |
| :--- | :--- | :--- |
| **REQ-01** | Thu thập và chuẩn hóa bộ dữ liệu xu hướng ngành nghề | Là nền tảng dữ liệu thực tế; không có dữ liệu chuẩn thì Agent không thể phân tích xu hướng chính xác. |
| **REQ-02** | Xây dựng cơ sở tri thức vector (Vector DB / RAG) | Đảm bảo AI Agent truy xuất đúng dữ liệu ngành nghề đã chuẩn hóa thay vì suy đoán cảm tính. |
| **REQ-04** | Thiết kế kiến trúc AI Agent và quy trình suy luận (Workflow) | Thành phần cốt lõi định danh đề tài là "hệ thống AI Agent" (biết phân tích yêu cầu, gọi tool tra cứu và tổng hợp). |
| **REQ-05** | Module phân loại & thu thập hồ sơ người dùng (THPT / Sinh viên) | Phân tách rõ hai nhóm đối tượng mục tiêu của đề tài để đưa ra tư vấn phù hợp với từng cấp học. |
| **REQ-06** | Chức năng phân tích xu hướng & mức độ cạnh tranh ngành | Thực hiện đúng chức năng chính nêu trong tên đề tài ("phân tích xu hướng ngành nghề"). |
| **REQ-07** | Chức năng gợi ý ngành nghề phù hợp & phân tích Skill Gap | Tạo giá trị thực tiễn trực tiếp cho người học khi kết nối xu hướng thị trường với năng lực bản thân. |
| **REQ-09** | Trích dẫn nguồn dữ liệu trong câu trả lời (Citation & Guardrails) | Đảm bảo tính tin cậy khoa học, minh bạch nguồn số liệu và kiểm soát AI không trả lời sai lệch phạm vi. |
| **REQ-10** | Giao diện web hội thoại (Chat UI) tương tác với AI Agent | Kênh giao tiếp tối thiểu để người dùng sử dụng và giảng viên kiểm thử sản phẩm. |
| **REQ-19** | Kiểm thử độ chính xác, ảo giác AI và bảo mật dữ liệu | Bắt buộc để chứng minh chất lượng và độ an toàn của hệ thống AI trước khi nộp/bảo vệ. |
| **REQ-20** | Triển khai hệ thống (Deployment) & Giám sát hiệu năng | Hệ thống phải chạy ổn định ở môi trường demo/production thực tế để nghiệm thu. |

---

## 2. Should have (Nên có)

> **Tiêu chí:** Những hạng mục quan trọng giúp nâng cao trải nghiệm người dùng và giá trị ứng dụng, nhưng không làm tê liệt luồng hoạt động chính nếu tạm thời chưa hoàn thiện trong bản MVP đầu tiên.

| Mã | Tên hạng mục | Lý do xếp vào nhóm Should have |
| :--- | :--- | :--- |
| **REQ-08** | Sinh lộ trình học tập cá nhân hóa (Learning Roadmap) | Giúp biến kết quả phân tích xu hướng thành hành động cụ thể cho học sinh/sinh viên, rất hữu ích nhưng triển khai sau bước phân tích cốt lõi. |
| **REQ-11** | Bảng điều khiển trực quan hóa xu hướng (Dashboard / Charts) | Biểu đồ giúp học sinh THPT và sinh viên dễ hình dung xu hướng hơn đọc chữ thuần túy; có thể triển khai song song sau khi xong luồng Chat. |
| **REQ-12** | Đăng ký / Đăng nhập và lưu lịch sử tư vấn cá nhân | Giúp người dùng quay lại xem lộ trình và so sánh theo thời gian, nhưng bản demo vẫn test được qua phiên làm việc tạm thời (session). |
| **REQ-13** | Bài trắc nghiệm hướng nghiệp nhanh tích hợp (Holland / RIASEC) | Hỗ trợ rất tốt cho học sinh THPT chưa biết sở thích, dù trước mắt Agent vẫn có thể hỏi trực tiếp qua hội thoại. |

---

## 3. Could have (Có thể có)

> **Tiêu chí:** Những tính năng mang tính "điểm cộng" (*nice-to-have*), giúp tăng độ tiện lợi cho người dùng, chỉ thực hiện nếu còn dư thời gian và nguồn lực sau khi hoàn thành nhóm Must have và Should have.

| Mã | Tên hạng mục | Lý do xếp vào nhóm Could have |
| :--- | :--- | :--- |
| **REQ-03** | Cơ chế cập nhật dữ liệu định kỳ tự động (Scheduled Pipeline) | Giai đoạn đầu có thể cập nhật dữ liệu bán tự động/theo đợt; tự động hóa hoàn toàn sẽ làm khi có thời gian dư. |
| **REQ-14** | Xuất báo cáo phân tích & lộ trình ra file PDF | Tiện lợi cho việc lưu trữ/in ấn, nhưng người dùng vẫn xem được trực tiếp trên giao diện web. |
| **REQ-15** | Phân tích CV / Bảng điểm tải lên (PDF Upload) | Rất tiện cho sinh viên, tuy nhiên việc nhập thông tin qua form/chat đã đáp ứng đủ yêu cầu tối thiểu. |

---

## 4. Won't have (Sẽ không làm trong giai đoạn này)

> **Tiêu chí:** Những hạng mục nằm ngoài phạm vi của phiên bản hiện tại (hoặc không phù hợp với ràng buộc thời gian/chi phí của đồ án), được đưa vào định hướng phát triển tương lai.

| Mã | Tên hạng mục | Lý do xếp vào nhóm Won't have |
| :--- | :--- | :--- |
| **REQ-16** | Gợi ý khóa học cụ thể từ các nền tảng (Coursera, Udemy...) | Phụ thuộc API đối tác bên thứ ba và dễ làm lệch trọng tâm đề tài sang nền tảng tiếp thị khóa học. |
| **REQ-17** | Kết nối Mentor / Chuyên gia hướng nghiệp trực tiếp | Đòi hỏi xây dựng thêm quy trình vận hành nhân sự, đặt lịch và kiểm duyệt con người, vượt quá phạm vi hệ thống AI Agent. |
| **REQ-18** | Phát triển ứng dụng di động riêng (Mobile App iOS/Android) | Tốn gấp đôi nguồn lực phát triển giao diện; bản Web Responsive đã đáp ứng tốt khả năng truy cập trên điện thoại. |

---

## 5. Bảng tổng hợp phân bổ nguồn lực theo MoSCoW

| Phân nhóm MoSCoW | Số lượng hạng mục | Tỷ lệ | Các mã hạng mục |
| :--- | :---: | :---: | :--- |
| **Must have (M)** | 10 | 50% | REQ-01, REQ-02, REQ-04, REQ-05, REQ-06, REQ-07, REQ-09, REQ-10, REQ-19, REQ-20 |
| **Should have (S)** | 4 | 20% | REQ-08, REQ-11, REQ-12, REQ-13 |
| **Could have (C)** | 3 | 15% | REQ-03, REQ-14, REQ-15 |
| **Won't have (W)** | 3 | 15% | REQ-16, REQ-17, REQ-18 |
| **Tổng cộng** | **20** | **100%** | **Ánh xạ 100% các hạng mục đã liệt kê ở Mục 02** |
