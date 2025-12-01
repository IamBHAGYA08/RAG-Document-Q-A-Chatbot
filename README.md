
# 📚 RAG Document Q&A Chatbot with Groq + LLaMA 3 + LangChain + Streamlit

A high-performance **Retrieval-Augmented Generation (RAG)** chatbot using:

- 🧠 **Groq LLaMA3-8B** (Ultra-fast inference)
- 📄 **PDF document ingestion**
- 🧩 **LangChain Retrieval Chains**
- 🔍 **FAISS Vector Database**
- 🖥️ **Streamlit UI**

This application allows you to upload research papers (PDFs), embed them, and then ask any question. The model reads context only from the documents.

---

## 🚀 Features

✔️ Ask questions based only on PDFs  
✔️ Uses **Llama3-8B (Groq)** for superfast responses  
✔️ Automatic PDF loading & splitting  
✔️ FAISS vector store for embeddings  
✔️ HuggingFace or OpenAI embedding support  
✔️ Streamlit interface  
✔️ Document similarity preview  

---

## 📁 Project Structure

```

rag-groq-pdf-chatbot/
│── app.py                  
│── .env                    # API keys
│── requirements.txt
│── README.md
│── research_papers/        

```

---

## 🔐 Required API Keys

Create a `.env` file:

```

GROQ_API_KEY=your_groq_key_here
OPENAI_API_KEY=your_openai_key_here
HF_TOKEN=your_huggingface_token_here

# Optional (LLMOps)

LANGCHAIN_API_KEY=your_langsmith_key_here
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=RAG-with-Groq

````

### 📌 Where to get the keys?

| Service | Purpose | Get Key |
|--------|---------|---------|
| **Groq** | Llama3 model access | https://console.groq.com |
| **OpenAI** | OpenAI embeddings | https://platform.openai.com/api-keys |
| **HuggingFace** | HF embeddings | https://huggingface.co/settings/tokens |
| **LangSmith** (optional) | LLMOps monitoring | https://smith.langchain.com |

---

## 📦 Installation

```bash
pip install -r requirements.txt
````

---

## ▶️ Running the App

```bash
streamlit run app.py
```

Now open:

[http://localhost:8501](http://localhost:8501)

---

## 🧠 How It Works

```
PDFs → Split → Embeddings → FAISS Vector DB
       ↓
User Question → Retriever → Llama3 (Groq) → Answer
```

---

## 🧩 Tech Stack

| Module                              | Usage                          |
| ----------------------------------- | ------------------------------ |
| **LangChain**                       | Prompting, chaining, retrieval |
| **FAISS**                           | Vector search                  |
| **Groq (Llama3)**                   | Fast inference                 |
| **HuggingFace / OpenAI Embeddings** | Text embedding                 |
| **Streamlit**                       | UI                             |
| **LangSmith**                       | (Optional) LLMOps monitoring   |

---

## 📝 Example Query

```
"Explain the main contribution of the research paper?"
```

