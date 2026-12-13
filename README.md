# Hi, I'm Hemanth Venkata Satya Sai Makinedi 👋

Computer Science & Engineering graduate and **AI Intern** passionate about building practical AI-powered applications, Generative AI systems, RAG architecture, and scalable backend infrastructure.

---

## 💡 About Me

* **Focus Areas**: Generative AI, Retrieval-Augmented Generation (RAG), LLM Application Engineering, Backend Systems, and Cloud Architectures.
* **Current Work**: Working as an AI Intern building and evaluating AI solutions, LLM orchestration pipelines, and cloud contact center integration tools.
* **Background**: B.Tech in Computer Science & Engineering with research publications in computer vision and real-time monitoring applications.

---

## 🛠️ Tech Stack

| Category | Technologies & Tools |
| :--- | :--- |
| **Languages** | Python, Java, C, C++, SQL |
| **Backend & Web** | FastAPI, REST APIs, PostgreSQL, React, TypeScript |
| **GenAI & RAG** | RAG Architecture, Hybrid Retrieval, LangChain, LangGraph, CrewAI, Prompt Engineering, AI Evals, MCP |
| **AI & Machine Learning** | Machine Learning, Deep Learning, Computer Vision, CNNs, HuggingFace Transformers |
| **Cloud & Infrastructure** | AWS (Amazon Bedrock, Amazon Connect, Amazon Lex, Amazon S3, Amazon EC2, Amazon CloudWatch, AWS Lambda), Genesys Cloud, Docker |
| **Developer Tools** | Git, GitHub, VS Code, Postman |

---

## 📁 Featured Projects

### 🏗️ AI Engineering Systems Triad (Operate → Evaluate → Optimize)

| Stage | Platform | Focus & Verified Highlights |
| :--- | :--- | :--- |
| **1. Operate AI Systems** | **[LLMOps Platform](https://github.com/HemanthMakinedi/llmops-platform)** | Provider-independent FastAPI LLM Gateway with `request_id`/`trace_id` correlation, pooled HTTPX connections, jittered retry backoff, recursive secret redaction, SQL-aggregated `P50`/`P95`/`P99` monitoring, versioned cost tracking (`cache_cost_saved` on Redis hits), OpenTelemetry, Prometheus, & Grafana (`78` tests, `94%` cov). |
| **2. Evaluate AI Systems** | **[Agent Evaluation Platform](https://github.com/HemanthMakinedi/agent-evaluation-platform)** | Full-lifecycle AI Agent Evaluation studio with immutable chronological trace replay, side-by-side `RuleBased`/`DeepEval`/`RAGAS` scoring (`mock` & `live` modes), 5-category hallucination analytics, `v1` vs `v2` regression deltas, versioned benchmarks, & Human Review overrides (`41` tests, `94%` cov). |
| **3. Optimize AI Systems** | **[AI Auto-Routing Platform](https://github.com/HemanthMakinedi/ai-auto-routing-platform)** | Explainable query complexity classifier (`simple`/`medium`/`complex`) + `RuleBased`/`Scoring`/`Hybrid` routers across `small`/`medium`/`large` tiers, observational **Shadow Routing**, tier-escalation fallbacks, A/B Experiment Lab, & `100`/`500`/`1000`-request offline simulation vs `always_large_model` (`33` tests, `95%` cov). |

### 🤖 [IntelliRetrieve – Hybrid RAG Document Assistant](https://github.com/HemanthMakinedi/IntelliRetrieve)
An enterprise-style, full-stack RAG application featuring dual lexical and dense vector search:
* **Core Pipeline**: PDF/DOCX/TXT/MD document parsing, `RecursiveCharacterTextSplitter` metadata chunking, `SentenceTransformers` embeddings (`all-MiniLM-L6-v2`), ChromaDB vector store, and `RankBM25Okapi` keyword search.
* **Hybrid Fusion & Reranking**: Combines BM25 and vector search using Reciprocal Rank Fusion ($k=60$) and Min-Max score normalization with optional Cross-Encoder reranking (`ms-marco-MiniLM-L-6-v2`).
* **LLM & Citations**: Connects to Google Gemini (via OpenAI-compatible API) or OpenAI, producing grounded answers with verified source citations (`Document · Page X`) and collapsible retrieval latency diagnostics.
* **Dashboard & Benchmark**: Built with FastAPI backend, React + TypeScript frontend (Dark/Light theme toggle), and automated RAGAS benchmark evaluation.

### 👁️ [Driver Drowsiness Detection System](https://github.com/HemanthMakinedi/driver-drowsiness-detection)
A real-time computer vision system built as a B.Tech team project:
* Utilizes Haar Cascade classifiers for facial and eye region tracking.
* Employs a CNN-based deep learning classification model to detect eye closure and alert drivers in real time.
* Published research paper in *International Research Journal of Engineering and Technology (IRJET)*.

### 🔒 Online Exam Proctoring System
A browser-based automated proctoring application:
* Leverages computer vision models for multi-face detection, gaze aversion tracking, and tab-switch monitoring.
* Published research paper in *International Journal of Innovative Science and Research Technology (IJISRT)*.

### ⚡ Hybrid RAG Application Engine
A custom RAG pipeline built with LangChain exploring advanced chunking strategies:
* Integrates BM25 lexical search with open-source vector databases.
* Evaluates retrieval accuracy, context precision, and generation relevancy using the RAGAS framework.

### 🧭 [IntelliTravel – Multi-Agent Travel Recommendation System](https://github.com/HemanthMakinedi/IntelliTravel)
A multi-agent recommendation application built with CrewAI, FastAPI, Pydantic v2, React, and TypeScript:
* Orchestrates **7 specialized CrewAI agents** across destination research, itemized budget planning, day-by-day timelines, and feasibility review—backed by Docker Compose, CI checks, and a zero-cost demo mode (`/api/travel/sample`).

---

## 🎯 AI & RAG Focus Areas

* **Hybrid Retrieval Architecture**: Blending exact BM25 keyword matching with dense vector semantics via Reciprocal Rank Fusion (RRF).
* **LLM Orchestration & Agents**: Building structured multi-agent workflows using CrewAI and LangGraph.
* **AI Evaluation Frameworks**: Evaluating context precision, recall, faithfulness, and relevancy using RAGAS.
* **Cloud-Native AI Backend Integration**: Deploying LLM services, vector indexing, and serverless functions on AWS.

---

## 📜 Certifications & Publications

### Certifications
* **Oracle Cloud Infrastructure Certified Architect Associate**
* **Microsoft Azure Fundamentals (AZ-900)**

### Academic Publications
* **"Driver Drowsiness Detection using Deep Learning"** — *International Research Journal of Engineering and Technology (IRJET)*, Dec 2023.
* **"Online Exam Proctoring System"** — *International Journal of Innovative Science and Research Technology (IJISRT)*, Apr 2025.

---

## 📬 Connect With Me

* **LinkedIn**: [Hemanth Venkata Satya Sai Makinedi](https://www.linkedin.com/in/hemanth-venkata-satya-sai-makinedi-784583417)
* **Email**: `hemanthmakinedi143@gmail.com`
* **GitHub**: [HemanthMakinedi](https://github.com/HemanthMakinedi)
