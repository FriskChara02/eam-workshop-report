---
title: "Tự đánh giá"
date: 2026-06-15
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

## Kỳ thực tập tại Amazon Web Services Vietnam

**Thời gian thực tập:** 05/05/2026 - 30/07/2026

**Chương trình:** First Cloud AI Journey - Workforce Bootcamp

**Dự án:** EAM Workspace (Enterprise Asset Management System)

---

### 1. Tóm tắt chung

Trong 12 tuần thực tập tại Công ty TNHH Amazon Web Services Việt Nam, mình đã có cơ hội áp dụng kiến thức học thuật vào môi trường cloud và phát triển phần mềm thực tế. Mình đóng góp vào dự án nhóm **EAM Workspace** với vai trò chịu trách nhiệm toàn bộ portal phía nhân viên, quản lý QA thủ công, thiết kế seed data và chuẩn bị dự án cho buổi demo cuối kỳ - đồng thời hoàn thành lộ trình học AWS của chương trình FCAJ với hơn 15 dịch vụ.

Mình tiếp cận mỗi tuần với thái độ chủ động, hoàn thành các bài tập, nhiệm vụ của mình đúng hạn và tích cực hỗ trợ nhóm vượt qua các vấn đề tích hợp. Kỳ thực tập vượt ngoài kỳ vọng ban đầu của mình về kỹ thuật lẫn sự phát triển chuyên nghiệp.

---

### 2. Thành tựu nổi bật

**Ngữ cảnh:** Nhóm EAM Workspace cần một Employee Portal hoàn chỉnh, demo, song song với Admin Portal, cùng với hỗ trợ song ngữ (Việt/Anh) nhất quán trên toàn ứng dụng.

**Nhiệm vụ:** Mình là người chịu trách nhiệm cho employee portal, localization, QA, seed data và chuẩn bị demo - trong khi 5 mảng tính năng lớn khác được phụ trách bởi các thành viên còn lại.

**Hành động:**
- Xây dựng **hơn 8 màn hình Employee Portal** từ đầu: Profile, Đổi mật khẩu, Tài sản được cấp, Chi tiết tài sản, Báo cáo tài sản hỏng, Theo dõi yêu cầu bảo trì, Lịch sử bàn giao & bảo trì và Settings/Report/Feedback/FAQ/Check-in/Login History.
- Thực hiện **3 commit lớn** ảnh hưởng trực tiếp đến codebase của nhóm:
  - `feat: add settings, export options, feedback portal, FAQ, check-in/out and login history`
  - `feat(auth): add translations for auth and password recovery flow`
  - `Improved English localization consistency across the application`
- Xử lý **nhiều migration conflict và lỗi duplicate seed data** phát sinh trong quá trình tích hợp liên nhánh.
- Chuẩn bị manual QA checklist bao gồm các luồng **authentication, CRUD, bàn giao tài sản, bảo trì, kiểm kê và báo cáo**.
- Viết và duy trì script seed data cho **hơn 6 loại thực thể**: tài khoản admin, tài khoản nhân viên, phòng ban, danh mục tài sản, tài sản và bàn giao.

**Kết quả:**
- Employee Portal demo được end-to-end hoàn chỉnh trong buổi báo cáo cuối kỳ.
- Toàn bộ ứng dụng đạt được hỗ trợ song ngữ nhất quán trên tất cả màn hình.
- Seed data ổn định, tái sử dụng được qua tất cả các lần demo mà không có lỗi duplicate record.
- Hoàn thành lộ trình học AWS trong **12 tuần** với **hơn 15 dịch vụ**: EC2, IAM, VPC, S3, RDS, CloudFront, Auto Scaling, CloudWatch, DynamoDB, ElastiCache, Lambda, Elastic Beanstalk, Amplify, AWS Backup, IAM Identity Center và tích hợp Grafana + CloudWatch.
- Đăng **3 bài blog kỹ thuật** lên AWS Study Group VN và tham dự **5 sự kiện cộng đồng**.

---

### 3. Điểm mạnh

**Kiến thức và kỹ năng chuyên môn được áp dụng thực tế:**

Mình vào thực tập với nền tảng React và nhanh chóng mở rộng sang bối cảnh dự án production - xử lý API integration, i18n context, routing guards và dark/light mode responsive đồng thời.

**Tính chủ động:**

Trong suốt chương trình, mình tự định hướng lộ trình học AWS, phát hiện các vấn đề tích hợp trước khi chúng trở thành điểm nghẽn và chủ động đảm nhận các mảng việc (localization, seed data) không được phân công chính thức cho bất kỳ ai.

**Tinh thần trách nhiệm:**

Mọi deliverable mình đã cam kết - bài blog, màn hình nhân viên, QA checklist, seed data, demo script - đều được hoàn thành và sẵn sàng trước deadline tương ứng, không cần team hay mentor nhắc nhở.

**Hợp tác nhóm:**

Khi merge conflict phát sinh từ việc tích hợp 5 nhánh riêng biệt, mình tự xử lý thay vì leo thang, giúp tiến độ tích hợp không bị gián đoạn. Mình cũng đóng góp localization cho các màn hình admin nằm ngoài phạm vi chính của mình.

**Ứng xử:**

Mình duy trì giao tiếp tôn trọng, xây dựng với tất cả thành viên trong nhóm và mentor AWS trong suốt 12 tuần, kể cả trong những tuần bị áp lực.

---

### 4. Điểm cần cải thiện

**Giải quyết vấn đề dưới áp lực thời gian:**

Trong Tuần 8, nhiều merge conflict và lỗi migration xuất hiện đồng thời ngay trước một mốc tích hợp quan trọng.

*Mình đã làm gì:* Xử lý tuần tự, nhưng tốn nhiều thời gian debug hơn cần thiết do thiếu chiến lược cô lập hệ thống.

*Mình sẽ làm khác đi:* Áp dụng cách tiếp cận debug có cấu trúc hơn - cô lập từng conflict một, kiểm thử trên nhánh sạch, ghi lại cách giải quyết - thay vì sửa tất cả trong một nhánh dưới áp lực.

**Quản lý thời gian có cấu trúc khi làm song song nhiều mảng:**

Tuần 7-9 yêu cầu tiến độ đồng thời trên employee portal, localization, seed data và lộ trình học AWS.

*Mình đã làm gì:* Xoay sở được, nhưng một số buổi học AWS bị rút ngắn hơn mức lý tưởng do yêu cầu dự án.

*Mình sẽ làm khác đi:* Phân chia thời gian học AWS và làm project thành các khung giờ riêng, được bảo vệ mỗi ngày, tránh để một phần liên tục lấn át phần kia.

### 5. Đóng góp cho tập thể

**Trong nhóm dự án EAM Workspace:**
- Hoàn thành toàn bộ trải nghiệm phía nhân viên - nếu không có phần này, buổi demo cuối kỳ chỉ hiển thị được giao diện admin, bỏ lỡ một nửa giá trị của ứng dụng.
- Công việc localization của mình không chỉ giúp employee portal mà còn một số màn hình admin, giảm nợ kỹ thuật về localization cho cả nhóm.
- Script seed data mình duy trì trở thành nguồn dữ liệu chuẩn chung cho tất cả thành viên trong các lần demo - đóng góp cho nhóm, không chỉ là đóng góp cá nhân.
- Bằng cách chủ động xử lý merge conflict từ nhiều nhánh, mình giảm rủi ro tích hợp cho cả nhóm trong tuần quan trọng nhất trước buổi demo.

**Trong chương trình First Cloud AI Journey:**
- Đăng **3 bài blog kỹ thuật** lên AWS Study Group VN về: định tuyến egress Control Plane của Amazon EKS, tích hợp EKS Auto Mode + Istio Ambient Mesh và AWS Continuum - đóng góp kiến thức trở lại cho cộng đồng học tập FCAJ rộng hơn.
- Tham dự và có bài thu hoạch cho **5 sự kiện cộng đồng** (Community Sharing Day, AWS Community Day, FC Community Day, AWS & Swinburne Vietnam Study Tour, Agentic AI Build Week Hackathon) với bài học cụ thể được ghi lại trong báo cáo workshop.

---

### 6. Bảng tự đánh giá

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Hiểu biết về ngành, áp dụng kiến thức vào thực tế, kỹ năng sử dụng công cụ, chất lượng công việc | ☑ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Tiếp thu kiến thức mới, học hỏi nhanh | ☐ | ☑ | ☐ |
| 3 | **Chủ động** | Tự tìm hiểu, nhận nhiệm vụ mà không chờ chỉ dẫn | ☑ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành công việc đúng hạn, đảm bảo chất lượng | ☑ | ☐ | ☐ |
| 5 | **Kỷ luật** | Tuân thủ giờ giấc, nội quy, quy trình làm việc | ☑ | ☐ | ☐ |
| 6 | **Tính cầu tiến** | Sẵn sàng nhận feedback và cải thiện bản thân | ☐ | ☑ | ☐ |
| 7 | **Giao tiếp** | Trình bày ý tưởng, báo cáo công việc rõ ràng | ☐ | ☑ | ☐ |
| 8 | **Hợp tác nhóm** | Làm việc hiệu quả với đồng nghiệp, tham gia nhóm | ☑ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng đồng nghiệp, đối tác, môi trường làm việc | ☑ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Nhận diện vấn đề, đề xuất giải pháp, sáng tạo | ☐ | ☑ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Hiệu quả công việc, sáng kiến cải tiến, ghi nhận từ team | ☑ | ☐ | ☐ |
| 12 | **Tổng thể** | Đánh giá chung về toàn bộ quá trình thực tập | ☑ | ☐ | ☐ |