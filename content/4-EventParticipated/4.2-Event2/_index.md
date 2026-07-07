---
title: "Event 2"
date: 2026-06-06
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: "AWS Community Day"

### Event Objectives

- Share practical knowledge on containerization fundamentals (Docker).
- Showcase a student-built AI/security project combining AWS WAF and Machine Learning.
- Demonstrate a real-time multiplayer game architecture built on AWS serverless services.
- Reinforce essential teamwork principles for project-based work.
- Introduce GraphRAG as an advanced way to combine knowledge graphs with generative AI on AWS.
- Share a real career journey from IT Helpdesk into Cloud/DevOps, with practical career advice.

### Speakers

- **Bao Huynh** - Junior Cloud Native Developer at Endava Vietnam / Founder at ITea Lab - "Docker – A Containerization Technology"
- **Le Hoang Gia Đai** - Final-year student at HUTECH, AWS G3 Team - "Machine Learning-based Network Intrusion Detection System (NIDS) on AWS"
- **Nguyen Quoc Bao** - "Multiplayer in the Cloud: Connecting Godot Clients with AWS WebSockets"
- **Truong Huy Phuoc** - "The Art of Effective Teamwork"
- **Viet Phat** - AI student at Swinburne University of Technology - "GraphRAG: Build GraphRAG Applications Using Amazon Bedrock and Amazon Neptune"
- **Tran Trung Vinh** - System Administrator at Central Retail Group - "A Practical Career Journey from IT Helpdesk to Senior Sysadmin and the First Steps Toward Cloud and DevOps"

### Key Highlights

#### Docker – A Containerization Technology
- Compared **Virtualization vs. Containerization**, highlighting how traditional VMs are heavy and resource-intensive (CPU, RAM, disk) since each VM must run its own OS.
- Introduced Docker as a way to package an application together with all required dependencies so it runs consistently everywhere ("Build once, run anywhere"), with much faster startup and lower resource usage than VMs.
- Explained the core building blocks: **Dockerfile** (instructions for building image layers), **Docker Images** and **Docker Containers** (the actual running application).
- Covered basic Docker CLI commands and real-world use cases in CI/CD pipelines, Microservices architecture and Cloud-native environments.

#### Machine Learning-based Network Intrusion Detection System (NIDS) on AWS
- Pointed out the limitation of traditional **AWS WAF**: being rule-based makes it hard to defend against new (zero-day) attacks or complex anomalous behavior.
- Proposed a **NIDS + Machine Learning** approach: detecting intrusions by analyzing behavior patterns with ML so the system can proactively adapt to new threats.
- Model training used the **CSE-CIC-IDS2018** dataset, going through preprocessing (data cleaning, balancing attack labels) and evaluating the model with the **LightGBM** algorithm.
- The AWS architecture combined multiple services - VPC, EC2, ALB, AWS WAF, Lambda, Kinesis, CloudWatch - along with a real-time monitoring dashboard.

#### Multiplayer in the Cloud: Connecting Godot Clients with AWS WebSockets
- Compared network protocol choices: **UDP/ENet** (low latency, good for shooters/racing games), **HTTP Polling** (stateless, good for leaderboards/login) and **WebSocket** (continuous two-way connection, good for turn-based games/chat).
- Architecture: a **Godot Client** connects through **API Gateway WebSocket**, routed to **Lambda** functions for game logic, with room/player state stored in **DynamoDB**.
- On the client side (Godot), showed how to use the `WebSocketPeer` class in Godot 4 to open a connection, set up the game loop (`_process` and `poll()`), send JSON data and receive responses from the server.
- Challenges & solutions: handling stale connections, optimizing the cost of DynamoDB scans, dealing with Lambda's stateless nature and a future direction of moving to **AWS GameLift** for heavier real-time games.

#### The Art of Effective Teamwork
- Emphasized the idea that "Many hands make light work" to highlight how collaboration boosts productivity.
- Presented **4 Golden Rules** for effective teamwork:
  1. Clear & Shared Goals
  2. Right Person, Right Place
  3. Open Communication & Active Listening
  4. Personal Accountability
- Introduced common digital tools that support teamwork: **Trello, ClickUp, Google Workspace, Slack and Discord**.

#### GraphRAG: Build GraphRAG Applications Using Amazon Bedrock and Amazon Neptune
- Explained the concept and limitations of traditional **RAG**: it enriches an LLM with external knowledge at runtime for more accurate answers, but struggles with **multi-hop reasoning** or questions requiring a deep understanding of relationships between entities.
- Introduced the power of **GraphRAG**: combining a **Knowledge Graph** to explicitly store entities (Nodes) and relationships (Edges), enabling graph traversal for complex multi-step reasoning.
- Two implementation paths on AWS:
  - **Fully Managed**: combining **Amazon Bedrock Knowledge Bases** (entity extraction, embeddings) with **Amazon Neptune Analytics** (storing and exploring graph relationships).
  - **Custom Route**: using a custom pipeline with **LlamaIndex** for data preparation and **Amazon Neptune** for advanced Cypher queries.

#### A Practical Career Journey from IT Helpdesk to Senior Sysadmin
- Shared a real career story: starting from an **IT Helpdesk** role (without a degree from a top university) and growing into a **Senior Sysadmin** through self-study and a mindset focused on deeply understanding how systems work, rather than just providing surface-level technical support.
- Described the day-to-day work of a Sysadmin: managing servers and networks, patching security issues, monitoring systems and hard-earned lessons (e.g., automate repetitive tasks, write thorough documentation, never test directly in Production).
- Described the shift toward **Cloud & DevOps**: moving away from On-Premise infrastructure toward cloud infrastructure (AWS, elastic provisioning, pay-as-you-go), adopting **Infrastructure as Code (Terraform)** and embracing DevOps culture (CI/CD, Docker).
- Career advice: focus on real projects when preparing for interviews; build depth in 1-2 core skills before spreading across too many topics; a real product portfolio is always more valuable than certificates alone.

### Key Takeaways

- **Containerization fundamentals matter**: understanding Docker images/containers is foundational before working with any container orchestration service (ECS, EKS, etc.).
- **Security needs to evolve beyond static rules**: combining traditional WAF rules with ML-based behavior analysis can catch threats that rule-based systems miss.
- **Serverless can power real-time systems**, but stateless services like Lambda and per-request pricing models (DynamoDB) require careful architecture decisions around connection state and cost.
- **Teamwork has concrete, repeatable principles** (clear goals, right people, open communication, accountability) - it isn't just "soft" or vague advice.
- **GraphRAG extends what RAG can do** by adding explicit relationship reasoning, which is valuable for any system that needs multi-step, relationship-aware answers.
- **Career growth in tech doesn't require a "perfect" starting point** - depth in 1-2 skills, real projects and a mindset of understanding "why," not just "how," matter more than where you started.

### Applying to Work

- Use Docker concepts to better understand how the EAM Workspace backend could eventually be containerized for more consistent deployment across environments.
- Apply the **4 Golden Rules of Teamwork** directly to the EAM Workspace team project - especially "Right Person, Right Place," which mirrors how our team already split responsibilities (Person 1-5).
- Borrow the Sysadmin's hard-earned lessons - "write full documentation" and "never test directly in production" - when preparing the AWS deployment notes and the final demo for our project.
- Keep the GraphRAG/NIDS sessions in mind as inspiration for more advanced AWS architecture ideas for future personal projects, beyond what EAM Workspace currently needs.

### Event Experience

This Community Day brought together a wide range of topics - from low-level container technology to AI-powered security, real-time multiplayer architecture, teamwork principles, GraphRAG and an honest career story. A few personal takeaways:

- The **Docker session** gave me a clearer mental model of why containers are lighter than VMs, which helped me better understand discussions in the team about deployment and environment consistency.
- The **NIDS + ML talk** showed a concrete example of going beyond default AWS WAF rules, which connected well with the security-related risks discussed in our own project's risk assessment.
- The **Godot + AWS WebSockets talk** was a fun look at how stateless serverless components (Lambda, DynamoDB) can still support a real-time, stateful experience like a multiplayer game, as long as you design around their limitations.
- The **Teamwork talk** reinforced lessons I was already applying in the EAM Workspace project - particularly the importance of clear, shared goals and assigning the right person to the right part of the system.
- The **career journey talk** from a Sysadmin was personally motivating: it reminded me that consistent self-study and curiosity about "how things really work" matter more than a perfect academic background.

#### Some event photos
![Image proof](/images/4-EventParticipated/Event02-01.png)
![Image proof](/images/4-EventParticipated/Event02-02.png)
![Image proof](/images/4-EventParticipated/Event02-03.png)

> Overall, this event combined deep technical content (containers, ML security, serverless real-time systems, GraphRAG) with practical soft-skill and career guidance, giving me both new technical ideas and a clearer view of how to grow as a developer in the cloud space.