---
title: "Worklog Tuần 9"
date: 2026-06-15
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Thời gian: 15/06/2026 - 21/06/2026

### Mục tiêu tuần 9:

* Tìm hiểu về di chuyển workload và phục hồi sau thảm họa (disaster recovery) trên AWS.
* Bắt đầu chuẩn bị triển khai dự án nhóm lên AWS, và bắt đầu hệ thống hóa nội dung worklog/workshop cho báo cáo cuối kỳ.

### Các công việc đã thực hiện trong tuần:

* Thực hành và tìm hiểu về Virtual Machine Import/Export.
* Tìm hiểu khôi phục dữ liệu với Elastic Disaster Recovery (AWS DRS).
* Tìm hiểu các kỹ thuật tối ưu chi phí EC2 bằng Lambda.
* Tìm hiểu cách deploy dự án nhóm EAM Workspace lên AWS.
* Bắt đầu hệ thống hóa nội dung worklog và workshop cho báo cáo thực tập cuối kỳ.
* Tiếp tục công việc localization phần frontend/auth: thêm bản dịch cho luồng auth và khôi phục mật khẩu ([commit](https://github.com/dungg-z04/quanlidoanhnghiep/commit/e6bf14ea3798976470f4a2e63e1960ee48eb0f62)) và cải thiện thêm tính đồng bộ của bản dịch tiếng Anh trong toàn ứng dụng ([commit](https://github.com/dungg-z04/quanlidoanhnghiep/commit/e577f685b72c6c3201b504f3d2c427b9ed5bb04c)).
* Làm việc trên nhánh `feature/settings-report-feedback`, chuẩn bị merge vào `master`.

### Kết quả đạt được tuần 9:

* Hiểu được vai trò của AWS Elastic Disaster Recovery (DRS) trong việc duy trì hoạt động kinh doanh, và cách VM Import/Export hỗ trợ di chuyển máy ảo hiện có vào AWS.
* Xác định được một số cách thực tế để giảm chi phí EC2 bằng tự động hóa với Lambda.
* Hoàn thành đầy đủ bản dịch tiếng Anh cho luồng đăng nhập/xác thực và khôi phục mật khẩu, đồng thời tăng tính đồng bộ của bản dịch trong toàn ứng dụng.
* Lập kế hoạch rõ ràng để hệ thống hóa worklog từ Tuần 1-12 và phần Workshop cá nhân trước hạn nộp báo cáo cuối kỳ.
* Có tiến triển trong việc merge nhánh `feature/settings-report-feedback` vào `master`, giữ ổn định các tính năng phía nhân viên cho buổi demo sắp tới.