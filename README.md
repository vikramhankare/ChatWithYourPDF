# 📄 Chat With Your PDF

An AI-powered PDF question-answering application built using **Retrieval-Augmented Generation (RAG)**.

Upload a PDF, ask questions about its contents, and receive answers grounded in the document rather than relying only on the language model's general knowledge. The application also provides page references for the retrieved context.

---

## ✨ Features

* 📄 Upload and process PDF documents
* 🔍 Semantic search over document content
* ✂️ Automatic document chunking
* 🧠 Local text embeddings using Hugging Face
* 🗄️ Vector storage and similarity search with Chroma
* 🤖 LLM-powered question answering using Groq
* 📑 Page-aware context retrieval
* 💬 Interactive chat interface using Gradio
* 🚫 Reduces unsupported answers by restricting responses to retrieved context
* 🔄 Re-index documents when a new PDF is uploaded
* 🧪 Separate examples for embeddings, indexing, RAG, and reranking
* 📚 Designed as both a learning project and a working RAG application

---

# 🧠 How It Works

The application follows a standard **Retrieval-Augmented Generation (RAG)** pipeline:

```text
                     PDF Document
                          │
                          ▼
                  ┌─────────────────┐
                  │   PDF Loader    │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Text Chunking   │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │   Embeddings    │
                  │ Hugging Face    │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Chroma Vector   │
                  │     Store       │
                  └────────┬────────┘
                           │
                     User Question
                           │
                           ▼
                  ┌─────────────────┐
                  │ Semantic Search │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Relevant Chunks │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │      LLM        │
                  │  Groq / Llama   │
                  └────────┬────────┘
                           │
                           ▼
                       Answer
```

The main application loads the PDF with `PyPDFLoader`, splits it using `RecursiveCharacterTextSplitter`, generates embeddings with `all-MiniLM-L6-v2`, stores them in Chroma, retrieves the most relevant chunks, and passes those chunks to the LLM as context.

---

# 🔄 RAG Pipeline

## 1. PDF Loading

The uploaded document is processed using LangChain's PDF loader.

```python
PyPDFLoader(pdf_path).load()
```

The loader preserves page-level document metadata, which can later be used when presenting source pages.

---

## 2. Document Chunking

Large documents are split into smaller chunks before embedding.

The current application uses:

```text
Chunk size:    800
Chunk overlap: 100
```

using `RecursiveCharacterTextSplitter`.

Chunking allows the retrieval system to search smaller, semantically meaningful sections rather than processing the entire document for every question.

---

## 3. Text Embeddings

Each chunk is converted into a numerical vector using:

```text
all-MiniLM-L6-v2
```

through Hugging Face / Sentence Transformers.

Conceptually:

```text
Text
 ↓
Embedding Model
 ↓
Vector
```

The repository also contains a standalone `embeddings.py` example demonstrating how text is converted into embeddings and how cosine similarity can be used to compare vectors.

---

## 4. Vector Storage

The generated embeddings are stored using **Chroma**.

```text
Document Chunks
      │
      ▼
Embeddings
      │
      ▼
Chroma
      │
      ▼
Vector Database
```

The indexing example persists the vector store to:

```text
./chroma_db
```

so it can be reused during later retrieval steps.

---

## 5. Semantic Retrieval

When the user asks a question, the application performs similarity search against the vector store.

The current application retrieves:

```text
Top 4 relevant chunks
```

and uses them as the context for the LLM.

The standalone RAG example demonstrates the same concept with a persisted Chroma database and retrieves the top 3 chunks.

---

## 6. Context-Grounded Generation

The retrieved document chunks are passed to the language model along with the user's question.

The prompt instructs the model to:

* Use only the supplied context
* Avoid inventing information
* Indicate when the answer cannot be found
* Provide source page references in the application flow

This creates the following pipeline:

```text
Question
   │
   ▼
Vector Search
   │
   ▼
Relevant PDF Chunks
   │
   ▼
Prompt + Context
   │
   ▼
LLM
   │
   ▼
Grounded Answer
```

The application uses Groq's `llama-3.3-70b-versatile` model with temperature set to `0`.

---

# 📑 Page-Level Sources

One of the useful aspects of the application is that PDF page metadata is retained during retrieval.

Retrieved chunks are formatted with their page number:

```text
[page 3] Relevant document content...
[page 7] Another relevant section...
```

The LLM can then use this information when producing the answer.

This makes the generated response easier to trace back to the original document.

---

# 💬 Gradio Interface

The final application uses **Gradio** to provide a simple interactive interface.

The UI provides:

```text
┌──────────────────────────────────────┐
│       📄 Chat with your PDF          │
├──────────────────────────────────────┤
│                                      │
│  Upload PDF                          │
│  ┌──────────────────────────────┐    │
│  │        Choose PDF            │    │
│  └──────────────────────────────┘    │
│                                      │
│  ──────────────────────────────────  │
│                                      │
│  Chat                                │
│                                      │
│  You: What is this document about?   │
│                                      │
│  AI: The document discusses...       │
│                                      │
└──────────────────────────────────────┘
```

Uploading a PDF triggers indexing, after which the user can interact with the document through the chat interface.

---

# 🛠️ Tech Stack

| Technology            | Purpose                            |
| --------------------- | ---------------------------------- |
| Python                | Application development            |
| LangChain             | RAG pipeline and LLM orchestration |
| PyPDF                 | PDF document loading               |
| Hugging Face          | Text embeddings                    |
| Sentence Transformers | Embedding and reranking models     |
| Chroma                | Vector database                    |
| Groq                  | LLM inference                      |
| Llama 3.3             | Language model                     |
| Gradio                | User interface                     |
| python-dotenv         | Environment variable management    |

The project's dependencies are defined in `requirements.txt`.

---

# 📁 Project Structure

```text
ChatWithYourPDF/
│
├── chroma_db/
│   └── Persistent vector store
│
├── embeddings.py
│   └── Embedding fundamentals
│
├── chunk.py
│   └── Document chunking example
│
├── index.py
│   └── Build and persist Chroma index
│
├── rag.py
│   └── Basic RAG pipeline
│
├── rerank.py
│   └── Retrieval + reranking example
│
├── pdf_chat.py
│   └── Complete Gradio PDF chat application
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```

The repository intentionally contains both individual RAG-learning examples and the final `pdf_chat.py` application.

---

# 🧩 File Responsibilities

## `embeddings.py`

Demonstrates:

* Loading an embedding model
* Converting text into vectors
* Comparing embeddings
* Cosine similarity

The example uses `all-MiniLM-L6-v2`.

---

## `chunk.py`

Demonstrates document chunking using LangChain's text splitter.

Chunking is an important preprocessing step in RAG systems because it determines the granularity of the information available to the retrieval system.

---

## `index.py`

Builds the vector index.

```text
Documents
    ↓
Chunking
    ↓
Embeddings
    ↓
Chroma
    ↓
./chroma_db
```

The current example uses a small set of sample documents and persists the resulting Chroma database locally.

---

## `rag.py`

Demonstrates the core RAG workflow:

```text
Question
   ↓
Vector Search
   ↓
Top Relevant Chunks
   ↓
Prompt
   ↓
LLM
   ↓
Answer
```

It loads the persisted Chroma database and performs semantic retrieval before sending the context to the Groq model.

---

## `rerank.py`

Demonstrates a more advanced retrieval technique.

Instead of immediately selecting the final results:

```text
Question
   ↓
Vector Search
   ↓
Top 25 Candidates
```

a cross-encoder evaluates the question-document pairs:

```text
Question + Candidate
        ↓
Cross Encoder
        ↓
Relevance Score
```

The highest-scoring results are then selected.

The example uses:

```text
cross-encoder/ms-marco-MiniLM-L6-v2
```

and reduces the 25 candidates to the final top 3 results.

---

## `pdf_chat.py`

This is the main application.

It combines:

```text
PDF Loading
     +
Chunking
     +
Embeddings
     +
Chroma
     +
Semantic Retrieval
     +
Groq LLM
     +
Gradio UI
```

into a single interactive PDF question-answering application.

---

# ⚡ Getting Started

## Prerequisites

Install:

* Python 3.9+
* pip
* A Groq API key

---

## 1. Clone the Repository

```bash
git clone https://github.com/vikramhankare/ChatWithYourPDF.git
```

```bash
cd ChatWithYourPDF
```

---

## 2. Create a Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

The repository's dependency list includes LangChain, LangChain-Groq, LangChain-Chroma, LangChain-HuggingFace, LangChain Community, PyPDF, Sentence Transformers, Gradio, and python-dotenv.

---

# 🔑 Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

The application loads environment variables using `python-dotenv`.

> Never commit your `.env` file or API keys to GitHub.

---

# ▶️ Run the Application

The main application can be started with:

```bash
python pdf_chat.py
```

The application launches a Gradio interface and enables the public sharing option configured in the current implementation.

---

# 🔬 Run the Individual RAG Examples

The repository can also be explored step-by-step.

### 1. Embeddings

```bash
python embeddings.py
```

### 2. Build the Vector Index

```bash
python index.py
```

This creates:

```text
chroma_db/
```

### 3. Run Basic RAG

```bash
python rag.py
```

### 4. Run the PDF Chat Application

```bash
python pdf_chat.py
```

The repository README currently documents this progression from embeddings → indexing → RAG → the final Gradio application.

---

# 🔐 Security

API credentials should be stored using environment variables.

Recommended:

```text
.env
```

and:

```env
GROQ_API_KEY=...
```

Do not place API keys directly inside Python source files.

The `.gitignore` should also exclude:

```text
.env
```

---

# ⚠️ Current Limitations

The current implementation is intentionally lightweight.

Some areas that could be improved include:

* Single-document/session-oriented workflow
* No persistent chat history
* No user authentication
* No multi-user document isolation
* No document management interface
* No production database for metadata
* Limited error handling
* No streaming token responses
* No automated evaluation of retrieval quality
* Reranking exists as a separate example rather than being integrated into the main application
* No automated deployment configuration

These are natural next steps if the project is evolved from a learning/demo application into a production-ready document intelligence system.

---

# 📈 Future Improvements

* [ ] Support multiple PDFs
* [ ] Add document management
* [ ] Add conversation history
* [ ] Add streaming responses
* [ ] Integrate reranking into the main pipeline
* [ ] Add hybrid search
* [ ] Add configurable chunking strategies
* [ ] Add metadata filtering
* [ ] Add retrieval evaluation metrics
* [ ] Add answer confidence indicators
* [ ] Add authentication
* [ ] Add multi-user document isolation
* [ ] Add persistent conversation storage
* [ ] Add Docker support
* [ ] Add deployment configuration
* [ ] Add automated tests
* [ ] Add observability and logging

---

# 🧠 Key Concepts Demonstrated

This project covers several important concepts in modern AI application development:

### Retrieval-Augmented Generation

Combining document retrieval with an LLM to generate answers grounded in external information.

### Embeddings

Representing text as vectors so semantically similar content can be retrieved.

### Vector Search

Finding document chunks that are semantically related to a user's question.

### Vector Databases

Using Chroma to store and search embeddings.

### Chunking

Breaking large documents into smaller units suitable for embedding and retrieval.

### Reranking

Using a cross-encoder to improve the ordering of retrieved candidates.

### Prompt Grounding

Providing retrieved document content to the LLM as context and instructing it to answer from that context.

---

# 🔄 Complete Pipeline

```text
                         PDF
                          │
                          ▼
                  ┌──────────────┐
                  │ PDF Loader   │
                  └──────┬───────┘
                         │
                         ▼
                  ┌──────────────┐
                  │   Chunking   │
                  └──────┬───────┘
                         │
                         ▼
                  ┌──────────────┐
                  │  Embeddings  │
                  └──────┬───────┘
                         │
                         ▼
                  ┌──────────────┐
                  │    Chroma    │
                  │ Vector Store │
                  └──────┬───────┘
                         │
                  User Question
                         │
                         ▼
                  ┌──────────────┐
                  │   Semantic   │
                  │    Search    │
                  └──────┬───────┘
                         │
                         ▼
                  Relevant Chunks
                         │
                         ▼
                  ┌──────────────┐
                  │    Prompt    │
                  │ + Context    │
                  └──────┬───────┘
                         │
                         ▼
                  ┌──────────────┐
                  │  Groq / LLM  │
                  └──────┬───────┘
                         │
                         ▼
                       Answer
                         │
                         ▼
                  📑 Page Sources
```

---

# 🎯 Learning Objectives

This project provides a practical introduction to building a RAG application from the ground up.

It demonstrates the progression from:

```text
Text Embeddings
      ↓
Document Chunking
      ↓
Vector Database
      ↓
Semantic Retrieval
      ↓
RAG
      ↓
Reranking
      ↓
Interactive AI Application
```

Rather than treating RAG as a black box, the repository breaks the major components into individual examples before combining them into the final PDF-chat application.

---

## 🔗 Repository

https://github.com/vikramhankare/ChatWithYourPDF
