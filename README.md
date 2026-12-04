# Wenfeng Song

### Senior Full-Stack Engineer | AI Integration & RAG

### Email: vincentsong2008@gmail.com

### Mobile: 0433299887

## Summary

Senior Full-Stack Engineer in Sydney, most recently at Seven Network.
Core stack is React / TypeScript on the front end and Node.js / NestJS
on the back end, with Java / Kotlin mainly from Android development.
Recent work has focused on AI integration: RAG systems, AI agents and
LLM-powered features in production products. Microsoft Certified: AI Engineer.
Mobile experience (React Native, iOS, Android) supports the full-stack
work rather than standing as a separate direction.

---

## Experience

### Seven News

**Senior Full-Stack Engineer**

January 2025 – December 2026

- Designed and built a RAG-based news chatbot on AWS Bedrock and OpenSearch: paragraph-based chunking (256-token child / 800-token parent, chosen over 500-token child chunks after a head-to-head RAGAS evaluation), top-k 50 retrieval with a reranker and deduplication, grounded answers with citations to sources, and parallel Lambda generation for answers and recommended questions (about 1–3 seconds).
- Designed and built a production-ready AWS Polly text-to-speech service that turns news articles into audio on article updates: SNS → SQS FIFO queue, a Lambda orchestrator that builds SSML with custom pronunciation lexicons, Polly synthesis of MP3 plus word-level Speech Marks for real-time word highlighting in the player, audio stored in S3 (SSE-KMS, signed URLs) with metadata in PostgreSQL, and idempotency by content checksum to avoid re-synthesis. Recommended a 20% Neural / 80% Standard engine mix on cost versus quality (about $48/month at ~7.5M characters/month, versus $120 all-Neural). Release was pending a leadership cost/benefit decision.
- Built a proof of concept for video and text sentiment analysis using AI agents built with LangGraph and LLMs.
- Developing AI agents with LangGraph, including agent prototypes at Seven (video and text sentiment analysis), and starting an open-source AI Agent and RAG project.
- Developed and maintained full-stack solutions for 7NEWS platforms on AWS, including React Native on mobile.

### Dolby Laboratories

**Staff Engineer / Senior Software Engineer**

February 2020 – November 2024

- WebRTC SDK (Millicast) and low-code React SDK for Dolby.io.
- Multi-tenant SaaS portal and dashboard for Dolby.io.
- Led local and overseas engineering teams.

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

- Full Stack: ReactJS, NextJS, Node.js, NestJS, TypeScript, TailwindCSS
- AI/ML: LangGraph, Large Language Models, RAG systems, Amazon Polly, SSML, Speech Marks, Sentiment Analysis, Azure AI, Natural Language Processing
- Cloud: AWS, Azure, GCP
- Mobile (supporting): React Native, iOS, Android
- Leadership: Team management, developer coaching
