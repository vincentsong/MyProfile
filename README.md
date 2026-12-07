# Vincent Song

**Senior Full-Stack Engineer | AI & Cloud Solutions**

Sydney, NSW | 0433 299887 | vincentsong2008@gmail.com | [LinkedIn](https://www.linkedin.com/in/vsong/)

## Professional Summary

Senior Full-Stack Engineer in Sydney with 15+ years building web, mobile and cloud products across media, healthcare and technology. Core stack is React / TypeScript on the front end and Node.js / Express on the back end, with Python for AI work — RAG systems, LangGraph agents and LLM-powered features on AWS Bedrock.

Most recently at Seven Network, where I built a production RAG news chatbot and a production-ready AWS Polly text-to-speech service. Previously at Dolby, I built SDKs and a multi-tenant SaaS platform and led local and overseas engineering teams. Microsoft Certified AI Engineer, focused on putting generative AI into real products.

Available at short notice, and open to both permanent and contracting opportunities.

## Skills & Expertise

| Full-Stack Software Engineering | Artificial Intelligence & Machine Learning |
| --- | --- |
| React, React Native & TypeScript<br>Node.js, Express & NestJS<br>Python<br>REST API Development<br>Web & Mobile Application Development<br>SaaS Platforms & SDK Development | Generative AI & Large Language Models (LLMs)<br>Retrieval-Augmented Generation (RAG)<br>AI Agents & LangGraph<br>Natural Language Processing (NLP)<br>AWS Bedrock, Azure AI & OpenSearch / Vector Search<br>RAGAS Evaluation |
| **Cloud & Platform Engineering** | **Technical Leadership & Delivery** |
| Amazon Web Services (AWS)<br>Microsoft Azure & Google Cloud Platform<br>Serverless & Event-Driven Architecture (Lambda, SNS / SQS)<br>Cloud-Based Application Development<br>Multi-Tenant SaaS Architecture | Technical Design & Solution Development<br>Engineering Team Leadership<br>Distributed & Offshore Team Collaboration<br>Developer Coaching & Mentoring<br>Software Development & Delivery |

## Professional Experience

### Seven News | January 2025 – December 2026

**Senior Full-Stack Engineer**

Senior engineer on 7NEWS digital platforms, with recent work focused on AI features built on AWS Bedrock — RAG, agents and text-to-speech — alongside full-stack delivery across web and React Native mobile.

- Designed and built a RAG news chatbot on AWS Bedrock and OpenSearch, serving cited answers from news content. Custom paragraph chunking (child 256 tokens / parent 800 tokens, chosen over a 500-token child after a head-to-head RAGAS evaluation); retrieval top-k 50 → reranker + deduplication → top 3–5 passages to the LLM; answer and recommended-question generation run as two parallel Lambdas in about 1–3 seconds.
- Designed and built a production-ready AWS Polly text-to-speech service that turns news articles into audio on article updates (SNS → SQS FIFO → Lambda orchestrator, SSML with custom pronunciation lexicons, MP3 plus word-level Speech Marks, S3 SSE-KMS storage). Release was pending a leadership cost / benefit decision.
- Built event-driven ingestion for the RAG system: article updates via SNS fan-out and SQS queues with retries and dead-letter queues, with S3 as the source of truth and periodic reconciliation against OpenSearch.
- Developed a proof of concept for video and text sentiment analysis using AI agents built with LangGraph and LLMs.
- Developed and maintained full-stack solutions across 7NEWS digital platforms on AWS, including React Native on mobile.

### Dolby Laboratories | February 2020 – November 2024

**Staff Engineer / Senior Software Engineer**

Worked within Dolby's engineering organisation developing software development kits, cloud-based platforms and developer tools supporting the Dolby.io technology ecosystem.

- Contributed to the development of the WebRTC SDK (Millicast), supporting real-time audio and video streaming capabilities.
- Developed a low-code React SDK for Dolby.io, enabling developers to integrate Dolby technologies and capabilities into their own applications.
- Designed and developed a multi-tenant SaaS portal and dashboard for the Dolby.io platform.
- Led and coordinated local and overseas engineering teams, supporting technical delivery and collaboration across distributed development environments.

### ResMed | May 2015 – February 2020

**Senior Software Engineer**

Developed web and mobile applications supporting ResMed's connected healthcare and CPAP solutions, contributing to digital products designed to improve patient experiences and support respiratory care.

- Designed and developed web and mobile applications supporting ResMed's CPAP product ecosystem.
- Contributed to the development of a proof of concept for a mask recommendation system, leveraging Apple's Vision and CoreML frameworks.
- Applied full-stack software engineering capabilities to develop and enhance digital healthcare applications across mobile and web environments.

### Yahoo7 | October 2014 – April 2015

**Senior Software Engineer**

Developed and maintained web and mobile applications within Yahoo7's digital media environment, contributing to the delivery of online products and services.

## Certifications & Professional Development

- Microsoft Certified: AI Engineer – Azure AI Language
- Microsoft Applied Skills: Build a Natural Language Processing Solution with Azure AI Language
- AIM Certified New Leader – Australian Institute of Management
