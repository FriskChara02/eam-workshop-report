---
title: "Event 5"
date: 2026-07-25
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Summary Report: "Agentic AI Build Week Hackathon"

### Event Overview

- **Event:** Agentic AI Build Week Hackathon
- **Date:** July 25, 2026
- **Role:** Attendee

### Event Objectives

- Showcase AI-driven product innovations built under intense hackathon time pressure.
- Demonstrate practical cloud architectures (AWS-based) solving real-world business problems.
- Share lessons learned from 24-hour team collaboration, scoping and live demos.
- Inspire participants to embrace hackathons as a continuous learning and networking tool.

### Speakers and Teams

- **Mr. J** (Head of Technology, Amazon Asia) - Opening keynote on innovation, AI and career mindset
- **One Team** - AI-Powered Conversational Ordering for KFC
- **Signal Scout Team** - Business Strategy Analytics with AI
- **Team 3KA** - Real-Time Crowd Monitoring and Management System
- **Six Piller Team** - Adaptive Workflow Engine for Anti-Money Laundering (AML)

### Key Highlights

#### Opening Keynote - Mr. J (Amazon Asia)

- Reflected on a 20-year technology career: early quarterly deployments have been replaced by continuous integration enabling releases every minute - the pace of change demands constant adaptation.
- New mental models from young technologists challenge old paradigms and can transform industries within 2-3 years.
- **AI and automation are critical for managing complexity at scale**, but human judgment remains essential as the "human in the loop."
- Continuous self-investment and embracing new technologies are the foundations of long-term career success.
- Encouraged participants to challenge skepticism, innovate bravely and build the future of Vietnam and Asia.

#### One Team - AI-Powered Conversational Ordering for KFC

- **Problem:** Existing food ordering forces users into app-switching, requiring account creation and complex menu navigation. Prior AI attempts (e.g., McDonald's drive-through) suffered from poor natural conversation understanding.
- **Solution:** A multichannel conversational AI agent for ordering directly within Zalo or WhatsApp - no app-switching, no account needed. AI understands customer intent dynamically and includes a confirmation step to prevent incorrect orders.
- **Architecture highlights:**
  - Channel Adapter normalizes incoming messages from different platforms.
  - **Ascent Core** holds conversational session memory (distinct from stateless AWS Lambda).
  - TinyFish data scraping retrieves real-time KFC menu and promotions (no official API available).
  - Real-time dashboard for restaurant staff to monitor and correct orders.
- **Cost and performance:** approx. $0.006 per order; infrastructure ~$88/month for 500 daily orders; 3-4 seconds end-to-end response time.

#### Signal Scout Team - Business Strategy Analytics with AI

- **Core concept:** Aggregate fragmented public data (financial reports, investor briefings) from competitor companies, then use AI to visualize strategy impact and project ROI if a company adapts those strategies.
- **Target users:** Strategic business teams, risk management, corporate governance.
- **Architecture:** React frontend on AWS Amplify with Cognito authentication; backend Agent Core orchestrating analyzers and crawlers using TinyFish and AI tools; data quality scoring with retries and human review fallback.
- **Cost:** $35-$130/month depending on usage tier.
- **Key lesson:** Value creation and delivery matter more than revenue modeling at the demo stage - pitch the core problem-solving value, not the full business plan.

#### Team 3KA - Real-Time Crowd Monitoring and Management System

- **Problem:** Managing crowd density in airports, supermarkets and events requires real-time awareness that manual observation cannot provide.
- **Solution:** Camera streaming through **Amazon Fargate**; YOLO (v2.6 small model) for lightweight object detection and person tracking; zone-based monitoring to count people per area; AI agent providing autonomous alerts and operator collaboration.
- **Demo challenges:** Network latency and video streaming instability surfaced during the live demo - reflecting real-world deployment complexity rather than just theoretical design.
- **Team experience:** Worked through early morning hours under intense time pressure; emphasized mutual support and the unique learning value of pressure-driven hackathon collaboration.
- **Practical advice shared:** Keep scope manageable, define roles clearly, prioritize demo readiness over perfect features, embrace community for growth.

#### Six Piller Team - Adaptive Workflow Engine for AML in Financial Services

- **Business pain point:** Financial institutions face alert fatigue - **90-95% of alerts are false positives** - and manual review of each suspicious transaction costs ~$20-25 and takes hours.
- **Solution:** Specialized AI agents for each investigation phase (alert prioritization, transaction analysis, evidence building); unified data aggregation from core banking and KYC systems; transparent reasoning logs for compliance and audit; human decision-making kept central while optimizing analyst workload.
- **Impact:** Potential to compress a 3-hour manual review into significantly shorter workflows; designed for scalability so analysts handle more cases without burnout.
- **Architecture:** ML scoring → Data aggregation → AI analysis agents → Human review → Audit logs.

### Key Takeaways

- **Real-world problem focus is non-negotiable:** Every successful project targeted a concrete pain point - ordering friction, competitor intelligence, crowd safety, AML alert fatigue. Vague problem definitions produce weak demos.
- **AWS and cloud-native services enable rapid iteration:** All teams leveraged serverless components (Lambda, Fargate, Amplify, Cognito) to achieve cost-efficient, scalable architectures in under 24 hours.
- **Human in the loop remains critical:** Across all four projects - chatbot confirmation, AI confidence scoring, crowd operator alerts, AML human review - human judgment was deliberately kept in the workflow, not replaced by it.
- **Scope management is a core hackathon skill:** Team 3KA's network instability, Signal Scout's cost considerations and One Team's scraping workaround all reflect the reality that a focused MVP beats an ambitious but incomplete product.
- **Demo readiness and pitching distinguish teams** beyond pure technical excellence - the ability to explain why the problem matters and show a working core flow is what judges actually evaluate.
- **Hackathon pressure creates irreplaceable learning:** Multiple teams mentioned the deep learning that comes specifically from shipping something under time pressure - experience that coursework and side projects cannot replicate.

### Applying to Work

- The **One Team KFC chatbot** architecture - Channel Adapter + Ascent Core session memory + confirmation step - is a concrete pattern for building production-grade conversational AI, more nuanced than the simple "call an LLM API" approach I was familiar with before.
- **Team 3KA's experience with demo instability** resonated directly with my own QA work on EAM Workspace: the seed data failures and merge conflicts I encountered before our demo had the same character - things that work in development break in unexpected ways under real conditions.
- The **Six Piller AML workflow** - alert scoring → aggregation → AI agent → human review → audit log - is a useful mental model for any AI-assisted decision system, applicable well beyond fintech.
- Mr. J point that **new mental models from young technologists can transform industries in 2-3 years** was motivating to hear at the end of the internship, reinforcing that the skills I have been building during FCAJ are directly relevant to where the industry is heading.
- The consistent emphasis on **human in the loop** across all four teams aligns with what I learned from the AWS Well-Architected Framework earlier in the internship - good architecture anticipates failure and keeps humans accountable for critical decisions.

### Event Experience

The Agentic AI Build Week Hackathon was a dense, high-energy event that packed four complete project showcases plus a keynote into a single session. A few specific reflections:

- Mr. J opening point - that releases have gone from quarterly to every minute - framed the entire event well: the speed at which teams shipped working AI products in 24 hours felt like a live demonstration of exactly that shift.
- The KFC chatbot demo was the most polished presentation and showed how much production-readiness thinking (confirmation steps, staff dashboards, cost modeling per order) goes into an AI product that looks simple from the outside.
- Team 3KA's candid discussion of their demo instability was the most honest and useful part of the event - it normalized the reality that live demos are hard and that handling failure gracefully is itself a skill.
- The AML project from Six Piller was the most technically complex and domain-specific and it showed how much deeper the problem becomes when you factor in compliance, audit trails and analyst burnout - problems that a pure "AI replaces humans" framing completely misses.

#### Some event screenshots
![Image proof](/images/4-EventParticipated/Event05-01.jpg)
![Image proof](/images/4-EventParticipated/Event05-02.jpg)
![Image proof](/images/4-EventParticipated/Event05-03.jpg)
![Image proof](/images/4-EventParticipated/Event05-04.jpg)

> Overall, the Agentic AI Build Week Hackathon showed four different ways that AI can be applied to real business problems - conversational ordering, competitive intelligence, crowd management and financial compliance - all built rapidly on cloud infrastructure and all keeping humans deliberately in the loop. It was a fitting final event for the internship, reinforcing both the breadth of AI application and the consistent engineering principles that make AI systems trustworthy in practice.