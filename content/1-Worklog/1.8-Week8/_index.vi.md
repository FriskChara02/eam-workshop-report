---
title: "Worklog Tuần 8"
date: 2026-06-08
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Thời gian: 08/06/2026 - 14/06/2026

### Mục tiêu tuần 8:

* Mở rộng kiến thức AWS về database, scaling, networking và serverless edge computing.
* Tiếp tục xây dựng các tính năng phía nhân viên cho dự án EAM Workspace (Settings, Report, Feedback).

### Các công việc đã thực hiện trong tuần:

* Hoàn thành lộ trình học Cloud Quest - Cloud Citizen.
* Tìm hiểu database với Amazon Relational Database Service (RDS).
* Làm quen Amazon Lightsail (triển khai WordPress, PrestaShop và Akaunting).
* Tìm hiểu Amazon Lightsail Containers.
* Thực hành EC2 Auto Scaling kết hợp Application Load Balancer (ALB), kiểm thử các kiểu scaling (Manual, Scheduled, Dynamic, Predictive Scaling).
* Thực hành Amazon CloudWatch (Metric, Logs, Alarms).
* Làm quen DNS hybrid với Amazon Route 53 Resolver.
* Làm quen với AWS CLI.
* Trải nghiệm NoSQL database với Amazon DynamoDB.
* Thực hành Amazon ElastiCache for Redis (cluster).
* Tìm hiểu sâu hơn về AWS Networking.
* Thực hành kết hợp Amazon S3 với Amazon CloudFront.
* Thực hành tạo hàm Lambda@Edge tích hợp với CloudFront và tìm hiểu CloudFront Distribution.
* Phát triển các tính năng **Settings, Report và Feedback** cho dự án EAM Workspace.

### Kết quả đạt được tuần 8:

* Xây dựng và hoàn thành các tính năng **Settings, Export options, Feedback portal, FAQ, Check-in/out và Login History** cho dự án ([commit](https://github.com/dungg-z04/quanlidoanhnghiep/commit/676c2d6c78b5a8dd1e8313452ce280e15d37a01b)).
* Cải thiện **UI của Support Chatbox** và bổ sung bản dịch tiếng Anh cho tính năng này.
* Bổ sung các bản dịch tiếng Anh còn thiếu cho trang quản lý, form, dialog, table, placeholder, nội dung FAQ, mô tả seed data và phần profile, giúp localization của ứng dụng đồng bộ hơn.
* Xử lý các xung đột migration và lỗi trùng bảng/seed data phát sinh trong quá trình tích hợp với team, đồng thời cập nhật lại seed records.
* Xử lý các merge conflicts về routing, layout và trang employee khi tích hợp với nhánh của đồng đội.
* Hiểu rõ hơn về các chiến lược Auto Scaling (manual, scheduled, dynamic, predictive) và cách ALB phân phối traffic giữa các instance.
* Hiểu khi nào nên dùng DynamoDB thay cho RDS, và cách ElastiCache for Redis giúp giảm tải cho database.