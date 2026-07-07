---
title: "Event 2"
date: 2026-06-06
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch "AWS Community Day"

### Mục đích của sự kiện

- Chia sẻ kiến thức thực tế về nền tảng containerization (Docker).
- Giới thiệu một dự án AI/an ninh mạng do sinh viên xây dựng, kết hợp AWS WAF và Machine Learning.
- Trình diễn kiến trúc game multiplayer thời gian thực được xây dựng trên các dịch vụ serverless của AWS.
- Củng cố các nguyên tắc làm việc nhóm cốt lõi khi làm project.
- Giới thiệu GraphRAG như một cách kết hợp knowledge graph với generative AI trên AWS.
- Chia sẻ một hành trình sự nghiệp thực tế từ IT Helpdesk lên Cloud/DevOps, kèm lời khuyên nghề nghiệp thiết thực.

### Danh sách diễn giả

- **Bảo Huỳnh** - Junior Cloud Native Developer tại Endava Vietnam / Founder tại ITea Lab - "Docker – A Containerization Technology"
- **Lê Hoàng Gia Đại** - Sinh viên năm cuối Đại học HUTECH, Đội AWS G3 - "Machine Learning-based Network Intrusion Detection System (NIDS) on AWS"
- **Nguyễn Quốc Bảo** - "Multiplayer in the Cloud: Connecting Godot Clients with AWS WebSockets"
- **Trương Huy Phước** - "The Art of Effective Teamwork"
- **Việt Phát** - Sinh viên chuyên ngành AI tại Đại học Công nghệ Swinburne - "GraphRAG: Build GraphRAG Applications Using Amazon Bedrock and Amazon Neptune"
- **Trần Trung Vinh** - System Administrator tại Central Retail Group - "A Practical Career Journey from IT Helpdesk to Senior Sysadmin and the First Steps Toward Cloud and DevOps"

### Nội dung nổi bật

#### Docker – A Containerization Technology
- So sánh **Ảo hóa (Virtualization)** và **Đóng gói (Containerization)**, nêu bật nhược điểm của VM truyền thống: nặng nề, tốn tài nguyên (CPU, RAM, ổ cứng) vì mỗi VM phải chạy một hệ điều hành riêng.
- Giới thiệu Docker: giải pháp đóng gói ứng dụng kèm tất cả thư viện cần thiết để chạy đồng nhất trên mọi môi trường ("Build once, run anywhere"), giúp tối ưu tài nguyên và khởi động cực nhanh so với VM.
- Giải thích các cấu trúc cốt lõi: **Dockerfile** (tệp chỉ dẫn xây dựng layer cho image), **Docker Images** (hình ảnh đóng gói) và **Docker Containers** (ứng dụng đang chạy thực tế).
- Giới thiệu các câu lệnh Docker CLI cơ bản và ứng dụng thực tế trong CI/CD, kiến trúc Microservices, môi trường Cloud-native.

#### Machine Learning-based Network Intrusion Detection System (NIDS) on AWS
- Nêu hạn chế của **AWS WAF** truyền thống: dựa trên các quy tắc định sẵn (rule-based) nên khó chống lại các cuộc tấn công mới (zero-day) hoặc hành vi bất thường phức tạp.
- Đề xuất giải pháp **NIDS kết hợp Machine Learning**: phát hiện xâm nhập mạng dựa trên phân tích hành vi để chủ động thích ứng với các mối đe dọa mới.
- Huấn luyện mô hình sử dụng tập dữ liệu **CSE-CIC-IDS2018**, trải qua các bước tiền xử lý (làm sạch, cân bằng nhãn dữ liệu tấn công) và đánh giá mô hình bằng thuật toán **LightGBM**.
- Kiến trúc trên AWS kết hợp nhiều dịch vụ: VPC, EC2, ALB, AWS WAF, Lambda, Kinesis, CloudWatch, đi kèm dashboard giám sát theo thời gian thực.

#### Multiplayer in the Cloud: Connecting Godot Clients with AWS WebSockets
- So sánh các lựa chọn giao thức mạng: **UDP/ENet** (độ trễ thấp, hợp game bắn súng/đua xe), **HTTP Polling** (stateless, hợp cho BXH/đăng nhập) và **WebSocket** (kết nối hai chiều liên tục, hợp game theo lượt/chat).
- Kiến trúc trên AWS: **Godot Client** kết nối qua **API Gateway WebSocket**, điều hướng qua các hàm **Lambda** để xử lý logic, lưu trữ thông tin phòng/trạng thái người chơi vào **DynamoDB**.
- Phía Client (Godot): cách sử dụng lớp `WebSocketPeer` trong Godot 4 để mở kết nối, thiết lập vòng lặp game (`_process` và `poll()`), gửi dữ liệu JSON và nhận phản hồi từ server.
- Thách thức & giải pháp: xử lý kết nối "rác" (stale connections), tối ưu chi phí quét DynamoDB, đặc tính stateless của Lambda, và định hướng tương lai dịch chuyển sang **AWS GameLift** cho các tựa game thời gian thực nặng hơn.

#### The Art of Effective Teamwork
- Nhấn mạnh câu nói "Many hands make light work" (đồng lòng hiệp lực làm nên chuyện) để tăng hiệu suất công việc.
- Trình bày **4 Nguyên tắc Vàng**:
  1. Mục tiêu rõ ràng và được chia sẻ chung (Clear & Shared Goals)
  2. Đúng người, đúng việc/đúng vị trí (Right Person, Right Place)
  3. Giao tiếp cởi mở và chủ động lắng nghe (Open Communication & Active Listening)
  4. Tinh thần trách nhiệm cá nhân (Personal Accountability)
- Giới thiệu các công cụ kỹ thuật số phổ biến hỗ trợ làm việc nhóm: **Trello, ClickUp, Google Workspace, Slack và Discord**.

#### GraphRAG: Build GraphRAG Applications Using Amazon Bedrock and Amazon Neptune
- Giải thích khái niệm và hạn chế của **RAG** truyền thống: giúp bổ sung kiến thức bên ngoài cho LLM tại thời điểm chạy để câu trả lời chính xác hơn, nhưng gặp hạn chế với câu hỏi cần suy luận qua nhiều bước (multi-hop) hoặc hiểu sâu mối quan hệ giữa các thực thể.
- Giới thiệu sức mạnh của **GraphRAG**: kết hợp **Knowledge Graph** để lưu trữ tường minh các thực thể (Nodes) và mối quan hệ (Edges), cho phép duyệt đồ thị để suy luận đa bước phức tạp.
- Hai cách triển khai trên AWS:
  - **Fully Managed**: kết hợp **Amazon Bedrock Knowledge Bases** (trích xuất thực thể, tạo nhúng) và **Amazon Neptune Analytics** (lưu trữ và khám phá mối quan hệ đồ thị).
  - **Custom Route**: dùng pipeline tùy biến với **LlamaIndex** để chuẩn bị dữ liệu và **Amazon Neptune** để thực hiện các truy vấn Cypher nâng cao.

#### A Practical Career Journey from IT Helpdesk to Senior Sysadmin
- Chia sẻ hành trình sự nghiệp thực tế: từ vị trí **IT Helpdesk** (không xuất thân từ trường đại học top đầu) tiến lên thành **Senior Sysadmin** nhờ nỗ lực tự học và tư duy muốn hiểu sâu cách hệ thống vận hành, thay vì chỉ hỗ trợ kỹ thuật đơn thuần.
- Mô tả công việc của một Sysadmin: quản lý máy chủ, mạng, vá lỗi bảo mật, giám sát, và các bài học xương máu (tự động hóa tác vụ lặp lại, viết tài liệu chỉ dẫn đầy đủ, tuyệt đối không thử nghiệm trực tiếp trên Production).
- Mô tả sự chuyển dịch sang **Cloud & DevOps**: từ hạ tầng vật lý (On-Premise) sang hạ tầng đám mây (AWS, cấp phát linh hoạt, dùng bao nhiêu trả bấy nhiêu), ứng dụng **Infrastructure as Code (Terraform)** và văn hóa DevOps (CI/CD, Docker).
- Lời khuyên nghề nghiệp: tập trung vào các dự án thực tế khi chuẩn bị phỏng vấn; nên đi sâu vào 1-2 kỹ năng cốt lõi trước khi học quá nhiều thứ cùng lúc; một portfolio sản phẩm thực tế luôn có giá trị hơn chỉ có chứng chỉ lý thuyết.

### Những gì học được

- **Kiến thức nền về containerization rất quan trọng**: hiểu Docker image/container là nền tảng trước khi làm với các dịch vụ điều phối container (ECS, EKS,...).
- **Bảo mật cần vượt ra ngoài các rule tĩnh**: kết hợp WAF rule-based với phân tích hành vi bằng ML có thể bắt được các mối đe dọa mà hệ thống rule-based bỏ lỡ.
- **Serverless có thể vận hành hệ thống thời gian thực**, nhưng các dịch vụ stateless như Lambda và mô hình tính phí theo request (DynamoDB) đòi hỏi thiết kế cẩn thận về trạng thái kết nối và chi phí.
- **Làm việc nhóm có các nguyên tắc cụ thể, có thể áp dụng lại** (mục tiêu rõ ràng, đúng người đúng việc, giao tiếp cởi mở, trách nhiệm cá nhân) - không chỉ là lời khuyên "soft" mơ hồ.
- **GraphRAG mở rộng khả năng của RAG** bằng cách thêm suy luận quan hệ tường minh, rất giá trị cho các hệ thống cần câu trả lời đa bước, có liên quan đến mối quan hệ giữa thực thể.
- **Phát triển sự nghiệp trong ngành công nghệ không cần điểm khởi đầu "hoàn hảo"** - đi sâu vào 1-2 kỹ năng, có dự án thực tế, và tư duy hiểu "tại sao" thay vì chỉ "làm thế nào" quan trọng hơn xuất phát điểm.

### Ứng dụng vào công việc

- Dùng kiến thức Docker để hiểu rõ hơn việc backend của EAM Workspace có thể được container hóa trong tương lai để triển khai nhất quán hơn giữa các môi trường.
- Áp dụng trực tiếp **4 Nguyên tắc Vàng về Teamwork** vào dự án nhóm EAM Workspace - đặc biệt là "đúng người, đúng việc", giống với cách nhóm đã phân chia trách nhiệm (Person 1-5).
- Học theo các bài học xương máu của Sysadmin - "viết tài liệu đầy đủ" và "không bao giờ test trực tiếp trên production" - khi chuẩn bị deployment notes AWS và buổi demo cuối kỳ cho dự án.
- Ghi nhớ các phần GraphRAG/NIDS như nguồn cảm hứng cho các ý tưởng kiến trúc AWS nâng cao hơn cho các dự án cá nhân trong tương lai, vượt ra ngoài nhu cầu hiện tại của EAM Workspace.

### Trải nghiệm trong sự kiện

Buổi Community Day này tổng hợp rất nhiều chủ đề đa dạng - từ công nghệ container ở mức nền tảng, đến bảo mật ứng dụng AI, kiến trúc game multiplayer thời gian thực, nguyên tắc làm việc nhóm, GraphRAG, và một câu chuyện sự nghiệp rất thật. Một vài điều mình rút ra:

- Phần **Docker** giúp mình có mô hình tư duy rõ ràng hơn về việc tại sao container lại nhẹ hơn VM, từ đó hiểu hơn các trao đổi trong nhóm về deployment và tính nhất quán giữa các môi trường.
- Phần **NIDS + ML** cho thấy một ví dụ cụ thể về việc vượt ra ngoài các rule mặc định của AWS WAF, liên hệ tốt với các rủi ro bảo mật đã được đề cập trong phần đánh giá rủi ro của dự án nhóm mình.
- Phần **Godot + AWS WebSockets** là một góc nhìn thú vị về cách các thành phần serverless stateless (Lambda, DynamoDB) vẫn có thể phục vụ một trải nghiệm thời gian thực, có trạng thái như game multiplayer, miễn là thiết kế đúng để khắc phục hạn chế của chúng.
- Phần **Teamwork** củng cố những bài học mình đã áp dụng trong dự án EAM Workspace - đặc biệt là tầm quan trọng của mục tiêu rõ ràng, chung và việc phân đúng người vào đúng phần của hệ thống.
- Phần chia sẻ hành trình sự nghiệp của một **Sysadmin** mang tính động viên cá nhân rất lớn: nhắc mình rằng việc tự học đều đặn và sự tò mò muốn hiểu "cách mọi thứ thực sự hoạt động" quan trọng hơn một xuất phát điểm học thuật hoàn hảo.

#### Một số hình ảnh khi tham gia sự kiện
![Hình ảnh chứng minh](/images/4-EventParticipated/Event02-01.png)
![Hình ảnh chứng minh](/images/4-EventParticipated/Event02-02.png)
![Hình ảnh chứng minh](/images/4-EventParticipated/Event02-03.png)

> Tổng thể, sự kiện này kết hợp nội dung kỹ thuật sâu (container, bảo mật ML, hệ thống serverless thời gian thực, GraphRAG) với các hướng dẫn về kỹ năng mềm và sự nghiệp thực tế, giúp mình có thêm ý tưởng kỹ thuật mới và một góc nhìn rõ ràng hơn về cách phát triển bản thân trong lĩnh vực cloud.