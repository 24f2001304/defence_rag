# 🛡 Defence Intelligence RAG System

An AI-powered **Explainable Document Intelligence System** built using Retrieval-Augmented Generation (RAG).
This system allows users to upload documents and ask questions, generating answers strictly based on the uploaded content with source references.

---

## 🚀 Features

* 📂 Upload documents (TXT, PDF)
* 🔍 Retrieval-Augmented Generation (RAG pipeline)
* 🧠 Context-aware question answering
* 📄 Source-based explainability
* ⚡ FastAPI backend
* 💻 Interactive chat-based UI (Bootstrap-based)
* 🔐 Secure API integration (AI Pipe / OpenRouter)

---

## 🧠 How It Works

1. Upload a document
2. Text is extracted and split into chunks
3. Chunks are converted into embeddings
4. Stored in FAISS vector database
5. User asks a query
6. Relevant chunks are retrieved
7. LLM generates answer using only retrieved context

---

## 🏗 Architecture

```
User → Frontend (HTML/JS)
     → FastAPI Backend
     → FAISS Vector DB
     → AI Pipe (LLM API)
```

---

## 📁 Project Structure

```
defencerag/
│
├── backend/
│   ├── app/
│   │   ├── routes/
│   │   ├── services/
│   │   └── main.py
│   │
│   ├── vector_db/
│   │   ├── index.faiss
│   │   └── meta.pkl
│   │
│   ├── .env
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   └── app.js
│
└── README.md
```

---

## ⚙️ Tech Stack

* **Backend:** FastAPI (Python)
* **Frontend:** HTML, Bootstrap, JavaScript
* **Vector DB:** FAISS
* **Embeddings:** SentenceTransformers
* **LLM:** AI Pipe (OpenRouter)
* **File Processing:** PyPDF

---

## 🔧 Installation

### 1. Clone the repository

```
git clone https://github.com/your-username/defence-rag.git
cd defence-rag
```

---

### 2. Setup backend

```
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

---

### 3. Add environment variables

Create `.env` file inside backend:

```
AIPIPE_TOKEN=your_api_key_here
```

---

### 4. Run backend

```
uvicorn app.main:app --reload
```

---

### 5. Run frontend

```
cd ../frontend
python -m http.server 5500
```

Open:

```
http://localhost:5500
```

---

## 🧪 Usage

1. Click **Intel Upload** and upload a document
2. Ask questions in the chat
3. Get answers with source references

---

## ⚠️ Notes

* Answers are generated strictly from uploaded documents
* No external knowledge is used (reduces hallucination)
* Model downloads may occur on first run

---

## 🔥 Future Improvements

* Multi-document filtering
* Authentication system
* Chat history
* Better ranking and summarization
* Deployment (Render / AWS)

---

## 📌 Author

Sushovan Soren

---

## ⭐ If you like this project

Give it a star on GitHub!
