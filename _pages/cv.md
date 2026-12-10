---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

**Julian Sidik**  
[github.com/jsidik](https://github.com/jsidik) | [linkedin.com/in/jsidik](https://linkedin.com/in/jsidik) | [julianksidik@gmail.com](mailto:julianksidik@gmail.com)  
Santa Clara, CA | U.S. Permanent Resident

Education
======
**Georgia Institute of Technology** — Atlanta, GA  
*Master of Science in Computer Science (Specialization in Artificial Intelligence)* — 2026 — GPA 4.0/4.0  
• Relevant Courses: Artificial Intelligence, Natural Language Processing, Special Topics

**University of California, Davis** — Davis, CA  
*Bachelor of Science in Computer Science & Engineering* — 2025  
• Relevant Courses: Machine Learning, Embedded Systems, Computer Architecture, Operating Systems

Experience
======
**AI/ML Software Engineer** — 2026 – Present  
*Palo Alto Networks, Prisma AIRS* — Santa Clara, CA  
• Fine-tune transformer-based LLM safeguard models in PyTorch using supervised fine-tuning (SFT) to detect prompt injection, jailbreak, and toxic content, improving detection recall by 12% while holding production false-positive rate thresholds  
• Serve classifiers as containerized inference services on Kubernetes (Triton, vLLM) within a scan API handling ~250 requests/second on average (500+ peak), 20M+ scans/day, with 100% data-plane availability  
• Build adversarial training data pipelines with attack taxonomy classification, synthetic data generation, and automated labeling over curated attack datasets  
• Develop customer-facing REST APIs and backend microservices in Go for security scanning, policy configuration, and threat reporting, improving API reliability, request validation, error handling, and automated test coverage across distributed services

**Software Engineering Intern** — Spring 2026  
*Visa Inc.* — Foster City, CA  
• Received return offer for full-time Software Engineer role  
• Contributed to the Integrated Risk Platform, a shared platform for Decision Manager, building Java and Spring Boot microservices with REST/gRPC APIs, SQL/NoSQL data stores, and event-driven messaging, deployed on AWS with Docker and CI/CD  
• Collaborated on fraud and risk management platform features, implementing GenAI use cases with Python, transformer and LLM APIs, retrieval-augmented generation (RAG) and prompt orchestration patterns, and offline evaluation aligned to risk workflows

**Software Engineer Intern** — May 2025 – Sep 2025  
*PT Telindo Nusantara* — Jakarta, Indonesia  
• Developed and deployed backend services supporting the TN-CLOUD cloud-based telephony platform, implementing SIP call event logging, user provisioning APIs, and call detail record (CDR) processing pipelines for enterprise clients  
• Built an internal provisioning dashboard (React + Node.js) to automate IP-PBX configuration and user onboarding workflows, improving deployment turnaround across 5+ enterprise accounts

**Undergraduate Student Researcher** — Mar 2025 – Jun 2025  
*Visualization and Interface Design Innovation Lab, UC Davis* — Davis, CA  
• Architected and implemented a Graph Neural Network (GNN) system on 10K+ node heterogeneous graphs from EHR datasets, using attention-based embeddings to improve cancer patient survival prediction accuracy  
• Built interpretability framework using graphlet frequency analysis to explain model predictions on Cancer Genome Atlas (TCGA) datasets, enabling clinicians to understand feature importance

**Computer Science Tutor** — Jan 2024 – Jun 2025  
*Department of Computer Science, UC Davis* — Davis, CA  
• Delivered technical instruction to 50+ students on advanced algorithms (graph traversal, dynamic programming, divide-and-conquer) and data structures (BSTs, hash tables, heaps)

Projects
======
**(ECS 193 Senior Design Project) AI-Powered Surgical Instrument Counting System** — *PyTorch, Swift, REST APIs*  
• Engineered end-to-end ML system detecting 30+ surgical instrument types, processing 600+ instruments/hour to eliminate counting errors in OR workflows  
• Built scalable RESTful API backend with PostgreSQL, implementing caching layer to serve 500+ concurrent users at under 100ms latency for real-time inference  
• Developed and published iOS and Android app with CoreML model compression, enabling offline prediction and auto-syncing discrepancy alerts to hospital inventory systems

**Multi-Modal LLM Benchmarking Framework** — *InstructBLIP, CLIP, Transformers*  
• Fine-tuned 4 vision-language models (InstructBLIP variants, CLIP, custom ResNet-LSTM) on MS-COCO, achieving a 145.8 CIDEr score with improved inference speed  
• Implemented comparative evaluation pipeline using SPICE, CIDEr, BLEU, and METEOR metrics across 10K+ image-caption pairs, identifying the optimal model for medical image description tasks

Technical Skills
======
* **Programming Languages:** Python, Go, Java, C++, JavaScript/TypeScript, SQL  
* **LLM & ML:** PyTorch, TensorFlow, Hugging Face Transformers, LLMs, supervised fine-tuning (SFT), RAG, prompt orchestration, GNNs, inference serving, CUDA, Computer Vision  
* **Backend & Data:** REST/gRPC APIs, Spring Boot, Express.js, ReactJS, PostgreSQL, Spanner, MongoDB, Redis  
* **Cloud & Infrastructure:** Kubernetes, Docker, GCP, AWS (EC2, S3, Lambda), CI/CD, Git/GitHub, Unix/Linux  
* **Spoken Languages:** English (Fluent), Indonesian (Fluent), Chinese (Conversational)
