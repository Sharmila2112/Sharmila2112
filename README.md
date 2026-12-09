<p align="center">
  <img src="assets/banner.svg" alt="Sharmila Abdulrazak · AI/ML Engineer · Generative AI · LLM Applications" width="100%">
</p>

<p align="center">
  <a href="https://portfolio-blush-one-fekkbazkqg.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0B0F19?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/sharmila-a-abdul-razak"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:sharmila949231@gmail.com"><img src="https://img.shields.io/badge/Email-111827?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center"><b>I build LLM applications that are grounded, measured and tested: RAG systems, AI agents and automation, with practical computer vision on the side.</b></p>

---

### Highlights

- 📈 **Improved RAG retrieval by measurement.** Built a 38-question benchmark over real papers, then used hybrid BM25 + dense search and chunk-size tuning to raise top-1 retrieval accuracy from **63% to 71%** (MRR **0.703 → 0.765**). [Results →](https://github.com/Sharmila2112/ai-research-paper-assistant#evaluation)
- 🚀 **Production-style delivery.** FastAPI service, Docker Compose, and GitHub Actions CI that builds the container and smoke-tests the API.
- ✅ **69 automated tests** across my Python projects, with LLMs and vector stores faked so they run free and offline. End-to-end tests use the real embedding model.
- 🔐 **Security-minded.** Found and fixed CSRF, open-redirect and localhost cross-site request issues, and wrote regression tests for each.
- 🤖 **LLM evaluation experience.** As an AI Quality Analyst at Turing I evaluate model outputs professionally, and I apply the same discipline to my own systems.

---

### About me

- 🎓 **B.Tech in Artificial Intelligence & Data Science**, SNS College of Engineering (2026)
- 🧪 **AI Quality Analyst at Turing**: evaluating AI outputs for quality, instruction-following and personalisation
- 🧠 **LLM training and evaluation** through Handshake AI
- ⚙️ I build end-to-end: document ingestion → retrieval → generation, and LLM extraction → deterministic validation → database → email
- 🧩 200+ LeetCode problems solved
- 📍 Open to **AI Engineer · ML Engineer · GenAI Engineer · Python / SDE** roles in **Chennai, Bangalore or remote**

**How I build**

1. **Measure before tuning.** Retrieval gets a labelled benchmark before I change chunking or ranking.
2. **LLM for language, code for rules.** Models extract and phrase. Deterministic code does arithmetic, validation and anything that writes to a database.
3. **Ground and cite.** Answers come from retrieved sources and say where they came from.
4. **Tests that don't need a live model.** Fakes for LLMs and vector stores keep CI fast, free and deterministic.

---

### Featured projects

#### ⭐ [AI Research Paper Assistant](https://github.com/Sharmila2112/ai-research-paper-assistant): flagship

RAG over research PDFs, with answers grounded in the text and **cited by page**. It also writes structured summaries, explains methodology, compares papers and drafts literature reviews.

`LangChain` `ChromaDB` `BGE embeddings` `BM25 + RRF hybrid search` `Gemini` `FastAPI` `Streamlit` `Docker` `pytest` `GitHub Actions`

- Retrieval quality is **benchmarked** (hit@k, MRR) across chunk sizes and dense, BM25 and hybrid modes, and the defaults are chosen from the data.
- REST API with upload validation, clear error codes, and a `/search` endpoint that works without an LLM key.
- 38 tests, including end-to-end upload → embed → retrieve through the API.

| Project | What it solves | Stack |
|---|---|---|
| **[AI Laptop Customer Support Agent](https://github.com/Sharmila2112/ai-laptop-customer-support-agent)** | Reads customer emails, extracts budget, RAM and storage with an LLM, queries inventory with parameterised SQL, and replies automatically | n8n · OpenAI · PostgreSQL · Gmail · JavaScript |
| **[Anime AirDraw](https://github.com/Sharmila2112/anime-airdraw)** | Real-time gesture-controlled drawing: adaptive landmark smoothing, gesture debouncing, GPU bloom, browser control panel | MediaPipe · OpenCV · ModernGL · Python |
| **[AI Task Manager](https://github.com/Sharmila2112/ai-task-manager)** | Multi-user Flask app where a Gemini assistant turns plain English into tasks using **schema-constrained JSON** | Flask · SQLAlchemy · PostgreSQL · Gemini · pytest |
| **[Notes to Action](https://github.com/Sharmila2112/Notes-to-Action)** | Meeting notes → owned, prioritised tasks with retries, a JSON-repair fallback and replayable run history | TypeScript · Express · PostgreSQL · OpenAPI · React · Playwright |
| **[n8n AI Research Agent](https://github.com/Sharmila2112/n8n-ai-research-agent)** | Tool-using agent that searches the live web through MCP and emails a cited Word report | n8n · OpenAI · Tavily MCP · Gmail |
| **[Google Sheets Task Agent](https://github.com/Sharmila2112/n8n-data-analyst-agent)** | Chat agent that reads and updates a Google Sheets task tracker through tool calls and flags overdue work | n8n · OpenAI · Google Sheets |
| **[Real-Time Object Detection](https://github.com/Sharmila2112/Object-detection-using-yolo)** | Detects 80 COCO classes from webcam or video with YOLOv3-tiny on OpenCV DNN, with NMS and a tested CLI | YOLO · OpenCV · Python |

---

### Technical toolkit

**Languages**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C">
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
<img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">

**Generative AI and LLMs**<br>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
<img src="https://img.shields.io/badge/RAG-4B5563?style=flat-square" alt="RAG">
<img src="https://img.shields.io/badge/ChromaDB-FF6F00?style=flat-square" alt="ChromaDB">
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face">
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini">
<img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI">
<img src="https://img.shields.io/badge/MCP-000000?style=flat-square" alt="MCP">
<img src="https://img.shields.io/badge/LLM%20Evaluation-4B5563?style=flat-square" alt="LLM Evaluation">

**Machine learning, deep learning and computer vision**<br>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow">
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square" alt="MediaPipe">
<img src="https://img.shields.io/badge/YOLO-00FFFF?style=flat-square" alt="YOLO">
<img src="https://img.shields.io/badge/NLP-4B5563?style=flat-square" alt="NLP">

**Backend and databases**<br>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
<img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">

**Automation, infrastructure and tools**<br>
<img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">

---

### Experience

**AI Quality Analyst, Turing**<br>
Evaluating AI model outputs for quality, instruction-following and personalisation.

**LLM Training and Evaluation, Handshake AI**<br>
Training and evaluation work on large language model outputs.

**AI & Robotics Intern, Yoi Robotics Laboratory** · Aug – Dec 2024<br>
Vision-based navigation and obstacle detection with Python and OpenCV; embedded AI deployment and sensor data processing.

**Electronics & Testing Intern, Scanners Electro Lab** · Jun – Jul 2023<br>
Circuit testing, hardware calibration and QA for sensor modules.

---

### Let's connect

I'm actively looking for AI/ML and software engineering roles. The fastest way to reach me is **[email](mailto:sharmila949231@gmail.com)** or **[LinkedIn](https://www.linkedin.com/in/sharmila-a-abdul-razak)**. You can see more on my **[portfolio](https://portfolio-blush-one-fekkbazkqg.vercel.app/)**.
