# 01. Chọn đề tài và xác định phạm vi đề tài (Project Scope)

> **Đề tài:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên

---

## 1. Lý do chọn đề tài & Mục tiêu

### 1.1. Bối cảnh
- **Đối với học sinh THPT (lớp 10–12):** Khi đứng trước ngưỡng cửa chọn tổ hợp môn, ngành học và trường đại học/cao đẳng, học sinh thường thiếu thông tin cập nhật về nhu cầu nhân lực thực tế, dẫn đến chọn ngành theo cảm tính hoặc xu hướng đám đông.
- **Đối với sinh viên đại học/cao đẳng:** Thị trường lao động trong kỷ nguyên AI thay đổi rất nhanh; sinh viên dễ gặp tình trạng thiếu hụt kỹ năng thực tế (Skill Gap) hoặc chưa định hướng được chuyên ngành hẹp phù hợp cho giai đoạn thực tập và tốt nghiệp.

### 1.2. Mục tiêu đề tài
Xây dựng một hệ thống **AI Agent** có khả năng tự động truy xuất dữ liệu thị trường lao động, lập luận đa bước và kết hợp với hồ sơ năng lực của người học để:
1. Phân tích, trực quan hóa xu hướng tăng trưởng hoặc bão hòa của các ngành nghề.
2. Gợi ý ngành nghề phù hợp với sở thích, học lực/kỹ năng hiện có và chỉ ra khoảng trống kỹ năng (**Skill Gap**).
3. Đề xuất lộ trình học tập và phát triển kỹ năng cá nhân hóa theo từng nhóm đối tượng (THPT vs. Sinh viên).

---

## 2. Đối tượng sử dụng mục tiêu (Target Users)

1. **Học sinh THPT:** Cần định hướng chọn tổ hợp môn, ngành đại học/cao đẳng phù hợp với năng lực và dự báo thị trường trong 4–5 năm tới.
2. **Sinh viên đại học/cao đẳng:** Cần định hướng chuyên ngành hẹp, kỹ năng bổ trợ, chứng chỉ và xu hướng tuyển dụng thực tập/fresher trong 1–3 năm tới.

---

## 3. Phân tích phạm vi đề tài (Scope Definition)

### 3.1. Trong phạm vi (In-Scope)
- **Phạm vi dữ liệu ngành nghề:** Tập trung vào **5–8 nhóm ngành trọng điểm** có nhu cầu nhân lực lớn và biến động rõ nét tại Việt Nam (ví dụ: Công nghệ thông tin & AI, Khoa học dữ liệu, Kinh tế - Tài chính, Marketing số, Kỹ thuật - Tự động hóa, Y tế - Chăm sóc sức khỏe, Logistics & Chuỗi cung ứng).
- **Chức năng cốt lõi của AI Agent:**
  - Tiếp nhận và phân loại hồ sơ người dùng (THPT hoặc Sinh viên, sở thích, môn thế mạnh/kỹ năng hiện tại, mục tiêu).
  - Áp dụng kiến trúc **RAG (Retrieval-Augmented Generation)** kết hợp **Tool Calling** để truy xuất dữ liệu báo cáo nhân lực, mô tả công việc và kỹ năng tuyển dụng đã tổng hợp/làm sạch, hạn chế tình trạng AI suy đoán sai lệch (hallucination).
  - Phân tích xu hướng ngành nghề (nhu cầu tuyển dụng, mức lương tham khảo, kỹ năng cốt lõi đang tăng trưởng, mức độ ảnh hưởng của tự động hóa/AI).
  - Đề xuất ngành nghề phù hợp, chỉ ra kỹ năng còn thiếu và gợi ý lộ trình học tập theo từng giai đoạn.
- **Nền tảng triển khai:** Ứng dụng Web (Responsive trên trình duyệt máy tính và điện thoại) tích hợp khung hội thoại (Chat UI) và biểu đồ trực quan hóa xu hướng.
- **Quy mô & thời gian:** Phiên bản **MVP (Minimum Viable Product)** hoàn thành trong khuôn khổ môn học/đồ án (dự kiến 8–12 tuần).

### 3.2. Ngoài phạm vi (Out-of-Scope)
- **Không thay thế chuyên gia tâm lý/hướng nghiệp chuyên sâu hoặc cam kết việc làm:** Kết quả của hệ thống mang tính tham khảo dựa trên dữ liệu, không thay thế tư vấn tâm lý học đường và không đảm bảo đầu ra tuyển dụng.
- **Không thu thập trái phép dữ liệu nhạy cảm hoặc vi phạm bản quyền:** Không kết nối trực tiếp vào hệ thống học bạ/điểm số chính thức của trường học hay Bộ GD&ĐT; không crawl trái phép các website có cơ chế chặn hoặc ràng buộc bản quyền nghiêm ngặt.
- **Không xây dựng hệ thống đào tạo (LMS) hay sàn tuyển dụng:** Hệ thống chỉ gợi ý lộ trình và kỹ năng cần trang bị, không tự tổ chức khóa học, thi cấp chứng chỉ hay làm trung gian nộp hồ sơ ứng tuyển.
- **Không phát triển ứng dụng di động native (iOS/Android) và cổng thanh toán thương mại** trong giai đoạn này.

---

## 4. Giả định & Ràng buộc (Assumptions & Constraints)

- **Ràng buộc (Constraints):**
  - Giới hạn ngân sách gọi API mô hình ngôn ngữ lớn (LLM) và hạ tầng lưu trữ.
  - Dữ liệu thị trường lao động mang tính thời điểm, phụ thuộc vào các nguồn báo cáo công khai (TopDev, VietnamWorks, Navigos, Tổng cục Thống kê, WEF...).
  - Thời gian triển khai giới hạn trong khung thời gian học phần/đồ án.
- **Giả định (Assumptions):**
  - Người dùng cung cấp trung thực các thông tin về học lực, sở thích và kỹ năng cá nhân để hệ thống phân tích sát thực tế.
  - Các nguồn dữ liệu tham chiếu công khai vẫn duy trì khả năng truy cập ổn định trong quá trình xây dựng bộ tri thức.