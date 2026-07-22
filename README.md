# 🤖 C++ AI Assistant using RAG (Retrieval-Augmented Generation)

## 📌 Project Overview

This project implements an AI-powered **C++ Question Answering System** using **Retrieval-Augmented Generation (RAG)**.

Instead of depending only on a Large Language Model (LLM), the system first searches a C++ knowledge base, retrieves the most relevant information, and then uses that context to answer user queries accurately.

The project demonstrates the complete RAG pipeline using LangChain, Hugging Face Embeddings, and FAISS Vector Database.

---

# 🎯 Objectives

- Build a C++ intelligent assistant.
- Understand Retrieval-Augmented Generation (RAG).
- Store documents as vector embeddings.
- Retrieve relevant knowledge using semantic search.
- Answer C++ programming questions with contextual information.

---

# 🛠 Technologies Used

- Python
- Jupyter Notebook
- LangChain
- Hugging Face Embeddings
- FAISS
- Sentence Transformers

---

# 📂 Dataset

The project uses a custom C++ knowledge dataset:

```
cpp.txt
```

The dataset contains C++ programming concepts, examples, syntax, and explanations that serve as the knowledge base for retrieval.

---

# ⚙ Project Workflow

```
cpp.txt
    │
    ▼
Document Loader
    │
    ▼
RecursiveCharacterTextSplitter
    │
    ▼
Text Chunks
    │
    ▼
HuggingFace Embeddings
    │
    ▼
Vector Embeddings
    │
    ▼
FAISS Vector Database
    │
    ▼
User Question
    │
    ▼
Similarity Search
    │
    ▼
Relevant Chunks
    │
    ▼
AI Response
```

---

# 🔍 Working Process

## Step 1 – Load Dataset

The C++ dataset (`cpp.txt`) is loaded into LangChain as a collection of documents.

---

## Step 2 – Split Documents

Large documents are divided into smaller chunks using:

- Chunk Size = 200
- Chunk Overlap = 20

This improves retrieval accuracy.

---

## Step 3 – Generate Embeddings

Each chunk is converted into a dense vector using the Hugging Face model:

```
all-MiniLM-L6-v2
```

These vectors capture the semantic meaning of the text.

---

## Step 4 – Create FAISS Vector Store

All embeddings are stored inside a FAISS vector database for efficient similarity search.

---

## Step 5 – User Query

The user enters a C++ programming question.

Example:

```
What is polymorphism in C++?
```

---

## Step 6 – Similarity Search

FAISS compares the query embedding with stored document embeddings and retrieves the most relevant text chunks.

---

## Step 7 – Generate Response

The retrieved content is presented to the user as the answer (or can be passed to an LLM in a complete RAG pipeline).

---

# 📦 Libraries Used

- langchain
- langchain-community
- langchain-text-splitters
- langchain-huggingface
- sentence-transformers
- faiss-cpu
- pandas
- numpy

---

# 📁 Project Structure

```
cpp/
│
├── cpp.ipynb
├── cpp.txt
├── README.md
└── requirements.txt
```

---

# ✨ Features

- Retrieval-Augmented Generation (RAG)
- Semantic Search
- Document Chunking
- Hugging Face Embeddings
- FAISS Vector Database
- Fast Question Answering
- Easy to Extend

---

# 🚀 Future Scope

- Integrate Ollama or other local LLMs for complete RAG responses.
- Add Streamlit web interface.
- Support PDF, DOCX, and Markdown documents.
- Store chat history.
- Add code explanation and debugging support.
- Extend to multiple programming languages.

---

# 📚 Applications

- C++ Learning Assistant
- Programming Tutor
- Educational Chatbot
- Semantic Document Search
- AI-based Knowledge Retrieval

---

# 👨‍💻 Author

**Ajay Bhimrao Rathod**

B.Tech Electronics Engineering (VLSI Design & Technology)

Yeshwantrao Chavan College of Engineering, Nagpur

---

# ⭐ Acknowledgements

- LangChain
- Hugging Face
- FAISS
- Sentence Transformers
