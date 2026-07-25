---
title: "Event 5"
date: 2026-07-25
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Bài thu hoạch "Agentic AI Build Week Hackathon"

### Thông tin sự kiện

- **Sự kiện:** Agentic AI Build Week Hackathon
- **Thời gian:** 25/07/2026
- **Vai trò:** Người tham dự

### Mục đích của sự kiện

- Trình diễn các sản phẩm AI đổi mới được xây dựng dưới áp lực thời gian hackathon.
- Minh họa các kiến trúc cloud thực tế (dựa trên AWS) giải quyết các bài toán kinh doanh thực tế.
- Chia sẻ bài học từ 24 giờ cộng tác nhóm, quản lý phạm vi và demo trực tiếp.
- Truyền cảm hứng cho người tham dự coi hackathon là công cụ học tập liên tục và xây dựng mạng lưới.

### Diễn giả và các nhóm tham gia

- **Ngài J** (Head of Technology, Amazon Asia) - Keynote về đổi mới, AI và tư duy nghề nghiệp
- **One Team** - AI-Powered Conversational Ordering for KFC
- **Signal Scout Team** - Business Strategy Analytics with AI
- **Team 3KA** - Real-Time Crowd Monitoring and Management System
- **Six Piller Team** - Adaptive Workflow Engine for Anti-Money Laundering (AML)

### Nội dung nổi bật

#### Keynote khai mạc - Ngài J (Amazon Asia)

- Nhìn lại 20 năm sự nghiệp công nghệ: các đợt deploy hàng quý trước đây đã được thay thế bằng continuous integration cho phép release mỗi phút - tốc độ thay đổi đòi hỏi sự thích nghi liên tục.
- Các mental model mới từ những người trẻ thách thức các mô hình cũ và có thể chuyển đổi ngành trong vòng 2-3 năm.
- **AI và tự động hóa rất quan trọng để quản lý độ phức tạp ở quy mô lớn**, nhưng phán đoán của con người vẫn thiết yếu với vai trò "human in the loop."
- Đầu tư liên tục vào bản thân và đón nhận công nghệ mới là nền tảng cho thành công nghề nghiệp dài hạn.
- Khuyến khích người tham dự thách thức sự hoài nghi, đổi mới dũng cảm và xây dựng tương lai của Việt Nam và châu Á.

#### One Team - AI-Powered Conversational Ordering for KFC

- **Vấn đề:** Đặt đồ ăn trực tuyến hiện tại buộc người dùng chuyển app, phải tạo tài khoản và điều hướng menu phức tạp. Các thử nghiệm AI trước đây (ví dụ: drive-through của McDonald's) gặp khó khăn với việc hiểu hội thoại tự nhiên.
- **Giải pháp:** AI conversational agent đa kênh để đặt hàng trực tiếp trong Zalo hoặc WhatsApp - không cần chuyển app, không cần tạo tài khoản. AI hiểu ý định khách hàng và có bước xác nhận để tránh đơn hàng sai.
- **Điểm nổi bật về kiến trúc:**
  - Channel Adapter chuẩn hóa tin nhắn từ các nền tảng khác nhau.
  - **Ascent Core** lưu trữ bộ nhớ phiên hội thoại (khác với AWS Lambda stateless).
  - TinyFish data scraping lấy menu và khuyến mãi KFC theo thời gian thực (do không có API chính thức).
  - Dashboard thời gian thực cho nhân viên nhà hàng theo dõi và sửa đơn hàng.
- **Chi phí và hiệu năng:** khoảng $0.006/đơn hàng; hạ tầng ~$88/tháng cho 500 đơn hàng/ngày; thời gian phản hồi 3-4 giây.

#### Signal Scout Team - Business Strategy Analytics with AI

- **Ý tưởng cốt lõi:** Tổng hợp dữ liệu công khai phân tán (báo cáo tài chính, tóm tắt nhà đầu tư) từ các công ty cạnh tranh, sau đó dùng AI để trực quan hóa tác động chiến lược và dự kiến ROI nếu một công ty áp dụng chiến lược của đối thủ.
- **Đối tượng mục tiêu:** Nhóm chiến lược kinh doanh, quản lý rủi ro, quản trị doanh nghiệp.
- **Kiến trúc:** React frontend trên AWS Amplify với xác thực Cognito; backend Agent Core điều phối analyzer và crawler; chấm điểm chất lượng dữ liệu với thử lại và human review fallback.
- **Chi phí:** $35-$130/tháng tùy theo mức sử dụng.
- **Bài học chính:** Tạo và cung cấp giá trị quan trọng hơn mô hình doanh thu ở giai đoạn demo - pitch giá trị giải quyết vấn đề cốt lõi, không phải toàn bộ kế hoạch kinh doanh.

#### Team 3KA - Real-Time Crowd Monitoring and Management System

- **Vấn đề:** Quản lý mật độ đám đông tại sân bay, siêu thị và sự kiện đòi hỏi nhận thức thời gian thực mà quan sát thủ công không thể cung cấp.
- **Giải pháp:** Stream camera qua **Amazon Fargate**; YOLO (model nhỏ v2.6) để phát hiện và theo dõi người nhẹ tải; giám sát theo vùng để đếm số người; AI agent cung cấp cảnh báo tự động và cộng tác với người vận hành.
- **Thách thức demo:** Độ trễ mạng và bất ổn định stream video phát sinh trong demo trực tiếp - phản ánh độ phức tạp triển khai thực tế thay vì chỉ là thiết kế lý thuyết.
- **Lời khuyên thực tế từ nhóm:** Giữ phạm vi dự án có thể quản lý, xác định vai trò rõ ràng, ưu tiên demo-readiness hơn tính năng hoàn hảo và đón nhận cộng đồng để phát triển.

#### Six Piller Team - Adaptive Workflow Engine for AML in Financial Services

- **Vấn đề nghiệp vụ:** Các tổ chức tài chính đối mặt với tình trạng mệt mỏi cảnh báo - **90-95% cảnh báo là false positive** - và review thủ công mỗi giao dịch đáng ngờ tốn ~$20-25 và mất nhiều giờ.
- **Giải pháp:** AI agent chuyên biệt cho từng giai đoạn điều tra (ưu tiên cảnh báo, phân tích giao dịch, xây dựng bằng chứng); tổng hợp dữ liệu từ core banking và KYC; log lý luận minh bạch cho tuân thủ và audit; human decision-making được giữ làm trung tâm trong khi tối ưu khối lượng công việc của analyst.
- **Tác động:** Tiềm năng rút ngắn quá trình review 3 giờ thủ công xuống còn đáng kể ngắn hơn; thiết kế cho scalability để analyst xử lý nhiều case hơn mà không bị burnout.

### Những gì học được

- **Tập trung vào vấn đề thực tế là không thể thiếu:** Mỗi dự án thành công đều nhắm vào một pain point cụ thể - ma sát khi đặt hàng, tình báo cạnh tranh, an toàn đám đông, mệt mỏi cảnh báo AML. Định nghĩa vấn đề mơ hồ tạo ra demo yếu.
- **AWS và dịch vụ cloud-native cho phép iteration nhanh:** Tất cả các nhóm tận dụng các thành phần serverless (Lambda, Fargate, Amplify, Cognito) để đạt được kiến trúc cost-efficient, scalable trong vòng 24 giờ.
- **Human in the loop vẫn thiết yếu:** Trên cả 4 dự án - bước xác nhận chatbot, AI confidence scoring, cảnh báo người vận hành đám đông, human review AML - phán đoán của con người được giữ có chủ ý trong workflow, không bị thay thế.
- **Quản lý phạm vi là kỹ năng hackathon cốt lõi:** Bất ổn mạng của Team 3KA, chi phí của Signal Scout và giải pháp scraping của One Team đều phản ánh thực tế rằng một MVP tập trung tốt hơn một sản phẩm tham vọng nhưng chưa hoàn chỉnh.
- **Demo-readiness và kỹ năng trình bày phân biệt các nhóm** vượt ra ngoài xuất sắc kỹ thuật thuần túy - khả năng giải thích tại sao vấn đề quan trọng và demo được luồng cốt lõi là điều ban giám khảo thực sự đánh giá.
- **Áp lực hackathon tạo ra học hỏi không thể thay thế:** Nhiều nhóm nhắc đến việc học sâu chỉ đến từ việc ship sản phẩm dưới áp lực thời gian - trải nghiệm mà coursework và side project không thể tái hiện.

### Ứng dụng vào công việc

- Kiến trúc chatbot **One Team KFC** - Channel Adapter + Ascent Core session memory + bước xác nhận - là một pattern cụ thể cho xây dựng AI hội thoại cấp production, tinh tế hơn cách tiếp cận đơn giản "gọi LLM API" mình quen thuộc trước đây.
- **Trải nghiệm demo không ổn định của Team 3KA** gợi nhắc trực tiếp công việc QA của mình cho EAM Workspace: các lỗi seed data và merge conflict mình gặp trước demo có cùng bản chất - những thứ hoạt động trong development lại gãy theo cách bất ngờ trong điều kiện thực tế.
- **Workflow AML của Six Piller** - alert scoring → aggregation → AI agent → human review → audit log - là mô hình tư duy hữu ích cho bất kỳ hệ thống ra quyết định có AI hỗ trợ nào, áp dụng rộng hơn nhiều so với fintech.
- Điểm của ngài J rằng **mental model mới từ người trẻ có thể chuyển đổi ngành trong 2-3 năm** rất truyền cảm hứng khi nghe vào cuối kỳ thực tập, củng cố rằng các kỹ năng mình xây dựng trong FCAJ liên quan trực tiếp đến hướng ngành đang đi.
- Sự nhấn mạnh nhất quán về **human in the loop** trên cả 4 nhóm phù hợp với những gì mình học từ AWS Well-Architected Framework trước đó trong kỳ thực tập - kiến trúc tốt dự đoán thất bại và giữ con người chịu trách nhiệm cho các quyết định quan trọng.

### Trải nghiệm trong sự kiện

Agentic AI Build Week Hackathon là một sự kiện dày đặc, năng lượng cao, đóng gói 4 showcase dự án hoàn chỉnh cộng với keynote vào một buổi duy nhất. Một vài suy nghĩ cụ thể:

- Điểm mở đầu của ngài J - release đã đi từ hàng quý đến mỗi phút - đặt khung cho toàn bộ sự kiện rất tốt: tốc độ các nhóm ship sản phẩm AI hoạt động trong 24 giờ cảm giác như một minh chứng trực tiếp cho đúng sự thay đổi đó.
- Demo chatbot KFC là phần trình bày được đánh bóng nhất và cho thấy bao nhiêu tư duy production-readiness (bước xác nhận, dashboard nhân viên, mô hình chi phí theo đơn hàng) đi vào một sản phẩm AI trông đơn giản từ bên ngoài.
- Cuộc thảo luận thẳng thắn của Team 3KA về bất ổn demo là phần trung thực và hữu ích nhất của sự kiện - nó bình thường hóa thực tế rằng demo trực tiếp rất khó và xử lý thất bại khéo léo tự nó là một kỹ năng.
- Dự án AML của Six Piller phức tạp kỹ thuật và domain-specific nhất và nó cho thấy vấn đề trở nên sâu hơn nhiều như thế nào khi tính đến tuân thủ, audit trail và burnout của analyst - những vấn đề mà cách tiếp cận "AI thay thế con người" thuần túy hoàn toàn bỏ qua.

#### Một số ảnh chụp màn hình khi tham gia sự kiện
![Hình ảnh chứng minh](/images/4-EventParticipated/Event05-01.jpg)
![Hình ảnh chứng minh](/images/4-EventParticipated/Event05-02.jpg)
![Hình ảnh chứng minh](/images/4-EventParticipated/Event05-03.jpg)
![Hình ảnh chứng minh](/images/4-EventParticipated/Event05-04.jpg)

> Tổng thể, Agentic AI Build Week Hackathon cho thấy 4 cách khác nhau AI có thể được áp dụng vào các bài toán kinh doanh thực tế - đặt hàng hội thoại, tình báo cạnh tranh, quản lý đám đông và tuân thủ tài chính - tất cả được xây dựng nhanh chóng trên hạ tầng cloud và tất cả đều giữ con người có chủ ý trong vòng lặp. Đây là một sự kiện kết thúc phù hợp cho kỳ thực tập, củng cố cả chiều rộng ứng dụng AI lẫn các nguyên tắc kỹ thuật nhất quán giúp các hệ thống AI đáng tin cậy trong thực tế.