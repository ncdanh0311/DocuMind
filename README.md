Phases 3–4: Neon storage, document reading/history, and online flashcard review, with AI paused. See [operations](docs/PHASE3_OPERATIONS_VI.md), [reading](docs/PHASE3_READING_VI.md), and [study features](docs/PHASE4_STUDY_VI.md).

## Try the beta

[Try DocuMind on the web](https://docu-mind-eight-sable.vercel.app/) · [Download the Android APK (build 1047)](https://github.com/ncdanh0311/DocuMind/releases/download/v1.0.0-beta.1-build.1047/DocuMind-1.0.0-beta.1-1047.apk)

AI features, including chat and summarization, are temporarily disabled. APK installation, in-place updates, and document and flashcard sync with the web are still awaiting verification on a physical Android device.

> Phase 1 uses a fresh Alembic baseline. Before running the backend, follow [the Phase 1 setup guide](docs/PHASE1_IMPLEMENTATION_VI.md) to configure a unique SECRET_KEY and a new PostgreSQL/pgvector database. Existing databases are not migrated by this baseline.

<div align="center">
<h1>
  <img src="./assets/logo.png" alt="DocuMind Logo" width="250" /><br>
  DOCUMIND
</h1>

**IBM Docling • BARTpho & ViT5 • PhoBERT & XLM-RoBERTa • Sentence Transformers**

---

[![Flutter](https://img.shields.io/badge/Flutter-3.24+-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-Latest-005571?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![License](https://img.shields.io/badge/License-MIT-4fb320?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-iOS%20|%20Android%20|%20Web-9944FF?style=for-the-badge)](#)
[![Stars](https://img.shields.io/badge/Stars-21-ffcc33?style=for-the-badge&logo=github&logoColor=white)](#)

<br/>

> [!NOTE]
> **Project Attribution & Reference:**
> This repository is referenced and developed based on the project by **Doan Tan Minh Tan** ([@TanDoan1234](https://github.com/TanDoan1234)).

<br/>

> *DocuMind is an AI-powered personal notebook assistant designed to help students and researchers manage and summarize their documents efficiently using state-of-the-art Deep Learning models.*

<br/>

[**Get Started**](#development-setup) · [**AI Stack**](#ai--deep-learning-stack) · [**Features**](#product-demo) · [**Docs**](#documentation)
</div>

<div align="center">
  🌍 <b><a href="./README_VN.md">Vietnamese Version</a></b>
</div>

---

## Product Demo

<table align="center">
  <tr>
    <td align="center"><img src="./assets/onboarding.png" width="200px"/><br/><b>Onboarding</b></td>
    <td align="center"><img src="./assets/login.png" width="200px"/><br/><b>Login</b></td>
    <td align="center"><img src="./assets/register.png" width="200px"/><br/><b>Register</b></td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/home.png" width="200px"/><br/><b>Home Screen</b></td>
    <td align="center"><img src="./assets/notebook_list.png" width="200px"/><br/><b>Notebook List</b></td>
    <td align="center"><img src="./assets/notebook_detail.png" width="200px"/><br/><b>Notebook Detail</b></td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/ai_chat.png" width="200px"/><br/><b>AI Chat</b></td>
    <td align="center"><img src="./assets/summary.png" width="200px"/><br/><b>Summary</b></td>
    <td align="center"><img src="./assets/personal.png" width="200px"/><br/><b>Profile</b></td>
  </tr>
</table>

<p align="center"><i>And more features like Settings, Notifications...</i></p>

---

## Purpose

**DocuMind** is an AI-powered personal notebook assistant designed to help students and researchers manage and summarize their documents efficiently. By leveraging advanced **Deep Learning** techniques, DocuMind allows users to upload documents (PDF, Docx) and receive high-quality summaries and context-aware insights, ensuring accurate information processing.

---

## 🧠 AI & Deep Learning Stack

The project applies state-of-the-art Deep Learning techniques to optimize Vietnamese document processing:

- **Document Processing:** Uses [IBM Docling](https://github.com/DS4SD/docling) for advanced layout analysis and high-quality Markdown extraction from complex documents (PDF, Docx, Pptx).
- **Large Language Models (LLM):** 
  - **Summarization:** Evaluated using both [BARTpho](https://huggingface.co/vinai/bartpho-word) and [ViT5](https://huggingface.co/VietAI/vit5-base) for optimal performance.
  - **Question Answering:** Comparative implementation of [PhoBERT](https://huggingface.co/vinai/phobert-base) and [XLM-RoBERTa](https://huggingface.co/facebook/xlm-roberta-base) for context-aware extraction.

---

## 📂 Directory layout

```text
DocuMind/
├── mobile/                      ← Flutter mobile application
├── backend/                     
│   ├── app/                     ← Application logic (API, Core, Models)
│   ├── processor/               ← AI Pipeline (Docling, Embedding, Summarizer)
│   ├── main.py                  ← FastAPI entry point
│   └── Dockerfile               ← Backend container definition
├── docs/                        ← Setup guides and documentation
├── tests/                       ← Backend & AI testing scripts
├── ai/                          ← Pre-trained models and training results
├── assets/                      ← Project assets (logos, demo screenshots)
├── docker-compose.yml           ← Service orchestration (Backend & DB)
├── pyproject.toml               ← Dependency management (uv)
└── .env                         ← Environment variables (DB, Keys)
```

---

## 🛠️ Development Setup

We provide two ways to set up the DocuMind development environment. Choose the one that best fits your workflow:

*   🚀 **[Docker Setup Guide (Recommended)](./docs/docker_setup.md)**: Get up and running in minutes with a fully containerized environment (Backend + Database).
*   🔧 **[Local Setup Guide](./docs/local_setup.md)**: Manual installation for those who want to run services directly on their machine.

### Prerequisites
- Python 3.12+
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Flutter SDK (for mobile)

### Backend Setup & Testing
1. Install dependencies and sync the environment:
   ```bash
   uv sync
   ```
2. Run AI validation tests (Models will be downloaded on first run):
   - **Document Processing:** `uv run python tests/test_docling_processor.py`
   - **Semantic Similarity:** `uv run python tests/test_embedding_service.py`
   - **Summarization:** `uv run python tests/test_summarization.py`
   - **AI Question Answering:** `uv run python tests/test_qa.py`

3. Start the main server:
   ```bash
   uv run python backend/main.py
   ```

### Mobile Setup
1. Run the application:
   ```bash
   cd mobile
   flutter run
   ```

---

## 📚 Documentation

### Getting Started
- 📖 **[Introduction](./docs/en/INSTALLATION.md#introduction)** - Learn what DocuMind offers.
- ⚡ **[Quick Start](./docs/en/INSTALLATION.md#quick-start)** - Get up and running in 5 minutes.
- 🔧 **[Installation](./docs/en/INSTALLATION.md#installation)** - Comprehensive setup guide.

### User Guide
- 📱 **[Interface Overview](./docs/en/FEATURES.md#interface-overview)** - Understanding the layout.
- 📚 **[Notebooks](./docs/en/FEATURES.md#notebooks)** - Organizing your research.
- ✍️ **[Summarization](./docs/en/FEATURES.md#summarization)** - Document summary features.
- 💬 **[AI Chat](./docs/en/FEATURES.md#chat)** - AI conversations with your files.

### Advanced Topics
- ⚙️ **[Document Processor](./docs/en/DOCUMENT_PROCESSOR.md)** - Technical deep-dive into document processing.
- 🤖 **[AI Models](./docs/en/AI_MODELS.md)** - AI model configuration and details.
- 📂 **[AI Directory](./docs/en/AI_DIRECTORY.md)** - Understanding the AI research folder.
- 🚀 **[Deployment](./docs/en/DOCUMENT_PROCESSOR.md#deployment)** - Production deployment guides.

---

Phase 2 implementation, worker setup, offline models and benchmark: [docs/PHASE2_IMPLEMENTATION_VI.md](docs/PHASE2_IMPLEMENTATION_VI.md).
