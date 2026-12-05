# Wenfeng Song

### Staff Engineer | Enterprise AI Platform — LLM, RAG & AI Agents

### Email: vincentsong2008@gmail.com

### Mobile: 0433299887

### Sydney, Australia — available January 2027

## Summary

Staff-level full-stack / platform engineer in Sydney, most recently at Seven Network.
Core strength is building and operating LLM-powered systems in production: RAG,
AI agents, tool integration and orchestration on AWS Bedrock, with platform
engineering across distributed systems, APIs and cloud-native architecture.

Recent work: a RAG-based news chatbot on AWS Bedrock and OpenSearch, LangGraph
AI agents for sentiment analysis, and a production-ready AWS Polly text-to-speech
service. 15+ years across full-stack engineering, architecture and technical
leadership, including leading local and overseas teams.

Target role: Macquarie — Staff Engineer, Enterprise AI Platform (job 23571).

---

## Experience

### Seven News

**Senior Full-Stack Engineer**

January 2025 – December 2026

- Designed and built a RAG-based news chatbot on AWS Bedrock and OpenSearch, serving news content with cited answers. Custom paragraph-based chunking (child 256 tokens / parent 800 tokens, chosen over a 500-token child after a head-to-head RAGAS evaluation); retrieval top-k 50 → reranker + deduplication → top 3–5 passages to the LLM; answers grounded in retrieved content with citations; answer generation and recommended-question generation run as two parallel Lambdas (~1–3 seconds total).
- Built a proof of concept for video and text sentiment analysis using AI agents built with LangGraph and LLMs, with tool calling and multi-step reasoning.
- Designed and built a production-ready AWS Polly text-to-speech service that turns news articles into audio on article updates (SNS → SQS FIFO → Lambda orchestrator, SSML with custom pronunciation lexicons, MP3 plus word-level Speech Marks for real-time highlighting, S3 SSE-KMS storage). Release was pending a leadership cost/benefit decision.
- Designed event-driven ingestion for the RAG system: article updates via SNS fan-out and SQS queues with retries and dead-letter queues; S3 as the source of truth with periodic reconciliation against OpenSearch.
- Developed and maintained full-stack solutions for 7NEWS platforms on AWS, including React Native on mobile.

### Dolby Laboratories

**Staff Engineer / Senior Software Engineer**

February 2020 – November 2024

- WebRTC SDK (Millicast) and low-code React SDK for Dolby.io.
- Multi-tenant SaaS portal and dashboard for Dolby.io — platform engineering across distributed systems, APIs and cloud-native architecture.
- Led local and overseas engineering teams; set technical direction and engineering standards across teams.

### ResMed

**Senior Software Engineer**

May 2015 – February 2020

- Built web and mobile applications for ResMed's CPAP solution, including a proof of concept for a mask recommendation system using Apple's Vision and CoreML frameworks.

### Yahoo7 (Sydney)

**Senior Software Engineer**

October 2014 – April 2015

- Developed web and mobile applications.

---

## Certifications

- Microsoft Certified: AI Engineer (Azure AI Language). Credential ID: 642727313092AFDB
- Microsoft Applied Skills: Build a natural language processing solution with Azure AI Language. Credential ID 10F405928B7DC161
- AIM Certified New Leader, Australian Institute of Management. Credential ID 3f92b682-ef22-473b-907f-f3ed2effd4b8

---

## Skills

- AI / LLM: RAG systems, LangGraph, AI agents, tool calling, orchestration, MCP, Large Language Models, Amazon Bedrock, OpenSearch / vector databases, RAGAS evaluation, Azure AI, Natural Language Processing
- Languages: Python, TypeScript, JavaScript, Java / Kotlin (mainly Android), Node.js
- Full Stack: ReactJS, Node.js, TypeScript, Python, FastAPI, NestJS, Next.js
- Cloud & Platform: AWS, Azure, GCP; microservices, event-driven architecture (SNS / SQS), serverless (Lambda), APIs (REST / GraphQL), distributed systems
- Leadership: Technical direction across teams, team management, developer coaching, mentoring
- Mobile: React Native, iOS, Android
