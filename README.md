# 🏥 Clinical RAG System – DiReCT (MIMIC-IV-Ext Direct)

A complete **Retrieval-Augmented Generation (RAG)** platform for **clinical question answering** using the **MIMIC-IV-Ext Direct** dataset.

---

# 📋 Overview

**DiReCT — Clinical RAG System** is a full-pipeline **Retrieval-Augmented Generation (RAG)** framework designed to work with the **MIMIC-IV-Ext Direct** dataset. It retrieves clinically relevant evidence from patient records using **Sentence-Transformer embeddings** with **FAISS**, then generates grounded responses using the **Flan-T5 Large** transformer model.

The system provides an end-to-end pipeline including:

- 📄 Automatic document ingestion (JSON/TXT/CSV parsing and chunking)
- 🔍 FAISS-based dense retrieval
- 🤖 Transformer-based answer generation (Flan-T5 Large)
- 📊 Comprehensive evaluation metrics
- 🖥️ Interactive Streamlit web application
- ☁️ Google Colab-compatible embedding, indexing, generation, and evaluation scripts

---

# 🎯 Key Features

| Feature | Description |
| --- | --- |
| 📄 **Automatic Document Processing** | Parses JSON, TXT, and CSV clinical records with automatic chunking |
| 🔍 **Dense Retrieval** | FAISS-powered semantic search using Sentence-Transformer embeddings |
| 🤖 **Grounded Answer Generation** | Generates evidence-based clinical responses using Flan-T5 Large |
| 📊 **Evaluation Suite** | Precision, Recall, BLEU, ROUGE-L, and Semantic Coherence metrics |
| 🖥️ **Interactive Streamlit UI** | User-friendly interface for clinical question answering |
| ☁️ **Google Colab Support** | Fully automated setup, extraction, indexing, and evaluation pipeline |
| ⚡ **Fast Similarity Search** | Optimized FAISS IndexFlatIP for cosine similarity retrieval |
| 📚 **Evidence Display** | Shows retrieved clinical documents alongside generated answers |

---

# 🏗️ Project Structure

| File / Folder | Description |
| --- | --- |
| `direct_app.py` | Streamlit frontend for interactive clinical RAG |
| `main_colab_setup.ipynb` | Complete Google Colab pipeline |
| `documents.pkl` | Serialized chunked document collection |
| `faiss_index.index` | FAISS vector index |
| `data/` | Clinical dataset directory |
| `samples_extracted/` | Extracted JSON, TXT, and CSV files |
| `README.md` | Project documentation |

---

# 🏗️ System Architecture

## Model Details

| Component | Configuration |
| --- | --- |
| **Embedding Model** | `sentence-transformers/all-MiniLM-L6-v2` |
| **Embedding Dimension** | `384` |
| **Vector Database** | FAISS IndexFlatIP |
| **Similarity Metric** | Cosine Similarity (L2 Normalized) |
| **Generator Model** | `google/flan-t5-large` |
| **Maximum Output Tokens** | `256` |
| **Prompt Type** | Retrieval-Augmented Prompting |
| **Inference Mode** | Deterministic (No Sampling) |

---

## Retrieval Pipeline

| Stage | Description |
| --- | --- |
| **Document Loading** | Automatically scans JSON, TXT, and CSV files |
| **Data Cleaning** | Parses and flattens structured clinical records |
| **Chunking** | Splits documents into approximately **800-word** chunks |
| **Embedding Generation** | Creates dense sentence embeddings |
| **Vector Indexing** | Stores embeddings in FAISS |
| **Dense Retrieval** | Returns Top-*k* relevant document chunks |
| **Prompt Construction** | Combines retrieved evidence with user query |
| **Answer Generation** | Generates grounded clinical responses using Flan-T5 |

---

# 📊 Evaluation Metrics

| Category | Metrics |
| --- | --- |
| **Retrieval Evaluation** | Precision, Recall, Keyword Match Count |
| **Generation Evaluation** | BLEU Score |
| **Summarization Evaluation** | ROUGE-L |
| **Semantic Evaluation** | Embedding-based Semantic Coherence |

---

# 📂 Dataset

The project is designed for the **MIMIC-IV-Ext Direct** clinical dataset.

## Dataset Setup

| Step | Description |
| --- | --- |
| **1️⃣ Upload Dataset** | Upload `mimic-iv-ext-direct-1.0.0.zip` to Google Drive |
| **2️⃣ Mount Drive** | Automatically mounted by the Colab notebook |
| **3️⃣ Dataset Extraction** | ZIP and RAR archives extracted automatically |
| **4️⃣ Document Parsing** | JSON, TXT, and CSV files recursively scanned |
| **5️⃣ Index Creation** | Documents chunked, embedded, and indexed in FAISS |

---

# ⚙️ Requirements

## Core Libraries

| Package | Purpose |
| --- | --- |
| `sentence-transformers` | Sentence embeddings |
| `faiss-cpu` | Vector similarity search |
| `transformers` | Hugging Face transformer models |
| `accelerate` | Efficient inference |
| `datasets` | Dataset utilities |
| `streamlit` | Interactive web application |
| `pyngrok` | Public Colab deployment |
| `rouge-score` | ROUGE evaluation |
| `tqdm` | Progress bars |
| `nltk` | BLEU score computation |

---

# 🤖 Models Used

| Task | Model |
| --- | --- |
| **Embedding Model** | `sentence-transformers/all-MiniLM-L6-v2` |
| **Generator Model** | `google/flan-t5-large` |

---

# 🔄 System Workflow

| Step | Description |
| --- | --- |
| **1️⃣ Document Processing** | Load, clean, parse, and chunk clinical documents |
| **2️⃣ Embedding Generation** | Generate normalized sentence embeddings |
| **3️⃣ FAISS Indexing** | Store vectors for efficient retrieval |
| **4️⃣ Dense Retrieval** | Retrieve Top-*k* clinically relevant chunks |
| **5️⃣ Prompt Construction** | Combine retrieved evidence with user query |
| **6️⃣ Answer Generation** | Generate grounded responses using Flan-T5 |
| **7️⃣ Evaluation** | Compute Precision, Recall, BLEU, ROUGE-L, and Coherence |

---

# 🖥️ Running the Application

## Local Machine

```bash
streamlit run direct_app.py
```

## Google Colab

The notebook automatically:

- Mounts Google Drive
- Extracts datasets
- Starts Streamlit
- Creates an ngrok public URL

---

# 💬 Example Clinical Query

**Query**

```text
What are the current vitals and chief complaint of the patient?
```

**Output**

| Component | Description |
| --- | --- |
| 📄 Retrieved Evidence | Most relevant clinical document fragments with similarity scores |
| 🤖 Generated Answer | Grounded clinical response generated by Flan-T5 |
| 📊 Evaluation | BLEU, ROUGE-L, Precision, Recall, and Semantic Coherence |

---

# 📝 Documentation

The project includes comprehensive documentation for every major component.

| Component | Documentation |
| --- | --- |
| Dataset Loading | ✔ |
| ZIP/RAR Extraction | ✔ |
| JSON Parsing | ✔ |
| Document Chunking | ✔ |
| Embedding Generation | ✔ |
| FAISS Indexing | ✔ |
| Dense Retrieval | ✔ |
| Prompt Construction | ✔ |
| Answer Generation | ✔ |
| Streamlit UI | ✔ |
| Evaluation Utilities | ✔ |

---

# 👨‍💻 Authors

| Name | Role | GitHub | LinkedIn |
| --- | --- | --- | --- |
| **Ifrah Rauf** | 7th Semester Computer Science | https://github.com/Ifrah-Rauf09 | https://www.linkedin.com/in/ifrah-rauf-686633351/ |
| **Eman Fatima** | 7th Semester Computer Science | https://github.com/Eman123123 | https://www.linkedin.com/in/eman-fatima-145a86282/ |
