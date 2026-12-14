# 🏢 Company Rules Assistant – Grounded AI Question Answering System

## 📌 Project Overview

The **Company Rules Assistant** is a Python-based document question-answering system that allows employees to ask questions about company policies using an uploaded PDF document.

It extracts information from company rules, retrieves relevant content using vector similarity search, and provides answers with source citations.

The system follows **Grounded Prompting** to ensure answers are based on the available documents.

## 🎯 Project Objective

- Answer employee questions using company policy documents.
- Retrieve relevant information from PDF files.
- Provide source citations such as `[1]`, `[2]`.
- Avoid unsupported or invented information.
- Return a predefined message when information is unavailable.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| PyPDF | Extract text from PDF documents |
| Sentence Transformers | Generate text embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| FAISS | Vector similarity search |
| NumPy | Handle numerical embeddings |

## ⚙️ Project Workflow

1. **PDF Upload:** Upload the company rules PDF.
2. **Text Extraction:** Extract document content using PyPDF.
3. **Text Chunking:** Divide the extracted content into smaller sections.
4. **Embedding Generation:** Convert text into numerical vectors using Sentence Transformers.
5. **Vector Storage:** Store embeddings in a FAISS index.
6. **Information Retrieval:** Retrieve relevant document sections based on the user's question.
7. **Grounded Prompting:** Apply strict instructions to restrict answers to retrieved information.
8. **Citation Generation:** Display the source document name and reference number.
9. **Final Answer:** Generate a response using the retrieved information.

## 🔒 Grounded Prompting Rules

The system follows these rules:

1. Do not use outside knowledge.
2. Do not invent information.
3. Include citations like `[1]`, `[2]`.
4. Use only the available source references.
5. If the answer is unavailable, return:

   `Information not found in the documents.`

## 📂 Project Structure

```text
Company-Rules-Assistant/
│
├── Company_Rules.pdf
├── Company_Rules_Assistant.ipynb
├── README.md
└── requirements.txt
```

## 📦 Installation

Install the required Python libraries:

```bash
pip install pypdf sentence-transformers faiss-cpu numpy
```

## ▶️ How to Run

1. Open Google Colab.
2. Upload the Python notebook.
3. Run the installation cell.
4. Execute the complete Python code.
5. Upload `Company_Rules.pdf`.
6. Enter your question.
7. View the generated answer and source citation.

## 💡 Sample Input

**Question:**

What is the office working time?

## ✅ Expected Output

```text
Question:
What is the office working time?

Answer:
The office working hours are from
9:00 AM to 5:00 PM, Monday to Friday. [1]

Source:
Company_Rules.pdf
```

## 🧠 Concepts Learned

- Retrieval-Augmented Generation (RAG) workflow
- Text embeddings
- Vector similarity search
- FAISS indexing
- PDF text extraction
- Grounded Prompting
- Source-based citations
- Document Question Answering

## 🚀 Future Improvements

- Integrate a local LLM using Ollama.
- Support multiple PDF documents.
- Add a Gradio or Streamlit user interface.
- Improve citation verification.
- Support different types of company documents.
- Add conversational question answering.

## 👨‍💻 Project Information

**Project Name:** Company Rules Assistant

**Domain:** Artificial Intelligence / Generative AI

**Language:** Python

**Environment:** Google Colab

**Approach:** Document-Based Question Answering with Grounded Prompting

---

⭐ This project demonstrates how AI-based document retrieval can help employees quickly find information from company policy documents while maintaining source transparency.
