# 📄 Agentic RAG System using PageIndex + Gemini

A simple **Retrieval-Augmented Generation (RAG)** system that allows you to:

- 📄 Upload PDF documents  
- 🔍 Retrieve relevant content using **PageIndex (vectorless retrieval)**  
- 🤖 Generate answers using **Google Gemini API**  

---

## 🚀 Features

- ✅ No embeddings / vector DB required  
- ✅ Structured retrieval using PageIndex tree-based indexing  
- ✅ Simple and modular pipeline  
- ✅ Easy to switch LLMs (Gemini / OpenAI / LangChain / etc.)  

---

## 🧠 Architecture
##### PDF → PageIndex (Tree Indexing)
- Retrieval (relevant sections)
- Context Extraction
- LLM (Gemini)
- Final Answer


---

## ⚙️ Installation

```bash
pip install google-genai pageindex
```