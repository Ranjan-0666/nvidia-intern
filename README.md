# ⚡ QuizCraft AI — Smart Assessment & Quiz Platform

> **AI-Powered Psychometric Assessment Generation via Retrieval-Augmented Generation (RAG) with Gemini 1.5 Flash & FAISS Vector Indexing.**

---

## 📌 Overview

**QuizCraft AI** is an advanced assessment generation platform designed to transform educational PDFs and course materials into psychometrically sound, high-yield quizzes. Utilizing **FAISS Vector Indexing** for semantic RAG (Retrieval-Augmented Generation) and **Google Gemini 1.5 Flash**, QuizCraft AI extracts key concepts, formulates rigorous multiple-choice questions, and provides detailed distractor breakdowns for deep learning feedback.

---

## ✨ Features

- 📄 **Dual Document Ingestion**: Upload local course PDFs via drag-and-drop or load documents directly via **Google Drive share links**.
- 🧠 **FAISS RAG Pipeline**: Uses `sentence-transformers` (`all-MiniLM-L6-v2`) and FAISS vector stores to perform contextual chunking and semantic document retrieval.
- 🎯 **Custom Assessment Parameters**:
  - **Question Count**: 3 (Quick Check), 5 (Standard), or 10 (Comprehensive).
  - **Rigor Levels**: *Concept Check* (Definitions), *Medium Rigor* (Application), and *Advanced Edge Cases* (Inverted logic & edge conditions).
  - **Topic Focus Filter**: Target specific sub-topics or chapters.
- 💡 **Psychometric Distractor Rationales**: Provides line-by-line explanations for why each distractor is incorrect and why the correct answer is right.
- 🔐 **Supabase Cloud Sync & Auth**: Complete user authentication (Sign In / Sign Up) and real-time syncing of completed assessment history across devices.
- 📊 **Built-in Presentation Deck**: Includes an interactive presentation ([Presentation.html](Presentation.html)) showcasing project architecture, psychometric framework, and benchmark results.

---

## 🏗️ Architecture & RAG Pipeline

```mermaid
graph TD
    A[Course PDF / Google Drive Document] --> B[Text Extraction & Chunking]
    B --> C[FAISS Vector Store Indexing]
    C --> D[Contextual Semantic Retrieval]
    D --> E[Gemini 1.5 Flash / Llama LLM Engine]
    E --> F[Structured JSON Quiz Generation]
    F --> G[Interactive Frontend Player]
    G --> H[Supabase Cloud History Sync]
```

1. **Document Processing**: PDFs are parsed, extracted, and split into overlapping text chunks.
2. **Embedding & Indexing**: Text chunks are embedded into high-dimensional vectors and indexed via FAISS for fast similarity search.
3. **Contextual Retrieval**: User parameters (difficulty, question count, focus topic) query the FAISS index to retrieve pertinent reference passages.
4. **LLM Synthesis**: Gemini 1.5 Flash processes the retrieved context and outputs structured JSON containing questions, correct answers, and distractor rationales.
5. **Interactive Player & Cloud Sync**: The frontend renders an interactive quiz player with progress tracking, score calculation, and persistent storage via Supabase.

---

## 📁 Repository Structure

```
ranjan-ai/
├── capstone.ipynb           # Jupyter/Google Colab Notebook (FastAPI/Flask + FAISS + Gemini API Backend)
├── index.html               # Main QuizCraft AI Web Application UI & Interactive Player
├── login.html               # User Sign-In Page (Supabase Auth Integration)
├── register.html            # User Account Registration Page (Supabase Auth Integration)
├── Presentation.html        # Interactive HTML Slide Presentation Deck
├── styles.css               # Modern Glassmorphic Dark-Mode Design System & Components
└── .gitignore               # Ignored report artifacts & python cache files
```

---

## 🚀 Getting Started

### 1. Backend Setup (Jupyter / Google Colab)

1. Open `capstone.ipynb` in **Jupyter Notebook** or **Google Colab**.
2. Install required dependencies:
   ```bash
   pip install fastapi uvicorn pyngrok pypdf sentence-transformers faiss-cpu google-generativeai supabase
   ```
3. Set your Google Gemini API Key:
   ```python
   import os
   os.environ["GEMINI_API_KEY"] = "YOUR_GEMINI_API_KEY"
   ```
4. Run all notebook cells to start the backend server and initiate the `ngrok` tunnel.
5. Note the generated public `ngrok` URL (e.g., `https://xxxx.ngrok-free.dev`).

### 2. Frontend Setup

1. Open `index.html` in any web browser or serve it using a local HTTP server (e.g. VS Code Live Server or `npx serve`).
2. Ensure the backend URL in `index.html` matches your running `ngrok` tunnel endpoint.
3. Upload a PDF or paste a Google Drive file ID, select your assessment options, and click **⚡ Generate AI Assessment**.

---

## 🛠️ Tech Stack

- **Frontend**: HTML5, Vanilla CSS3 (Custom Glassmorphism Tokens & JetBrains Mono / Inter Typography), Modern JavaScript (ES6+), Supabase JS Client.
- **Backend Runtime**: Python 3.10+, FastAPI / Flask, Pyngrok.
- **AI & RAG Engines**: Google Gemini 1.5 Flash API, `sentence-transformers`, FAISS Vector Search.
- **Database & Auth**: Supabase Auth & PostgreSQL Database.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
