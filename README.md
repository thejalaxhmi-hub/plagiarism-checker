# 📄 Plagiarism Checker

> **NLP-based document similarity detection using TF-IDF vectorisation & cosine similarity**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-Natural_Language-3a7a3a?style=flat)
![scikit-learn](https://img.shields.io/badge/scikit--learn-TF--IDF-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-1D9E75?style=flat)
![Domain](https://img.shields.io/badge/Domain-Cyber_Forensics_|_NLP-557C94?style=flat)

---

## 📌 Overview

A Python-based **document similarity and plagiarism detection system** that uses Natural Language Processing to identify content integrity violations. Built as part of my **B.Sc. Cyber Forensics** studies at Mahatma Gandhi University, this tool applies linguistic forensics techniques — the same principles used in **digital evidence analysis** — to verify the authenticity and originality of text documents.

The system converts documents into mathematical vectors using **TF-IDF** and measures their angular similarity using **cosine similarity**, producing a percentage-based plagiarism score for any pair or batch of documents.

---

## 🎯 Problem Statement

Content theft, academic dishonesty, and document forgery are growing concerns in digital environments. Manual comparison across large document sets is time-consuming and error-prone. This system automates:

- **Pairwise similarity detection** between any two documents
- **Batch analysis** across multiple documents simultaneously
- **Threshold-based flagging** of documents that exceed an acceptable similarity score
- **Forensic-quality reporting** for documentation and evidence purposes

---

## 🧠 How It Works

### Core Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Text preprocessing | NLTK | Tokenisation, stopword removal, stemming |
| Vectorisation | TF-IDF (scikit-learn) | Convert text to weighted numeric vectors |
| Similarity measure | Cosine similarity | Compute angular distance between vectors |
| Reporting | pandas + matplotlib | Similarity matrix & visual heatmap |

### The Mathematics

**TF-IDF** (Term Frequency–Inverse Document Frequency) weights words by how important they are to a specific document relative to a corpus — common words like "the" get low weight, distinctive words get high weight.

**Cosine Similarity** measures the angle between two document vectors:

```
similarity = (A · B) / (||A|| × ||B||)

Result: 0.0 = completely different  |  1.0 = identical
```

A similarity score above the set threshold (default: **0.75**) triggers a plagiarism flag.

---

## ⚙️ Processing Pipeline

```
Input Documents (TXT / PDF / DOCX)
          │
          ▼
┌──────────────────────────┐
│   Text Extraction         │  ← read raw content from files
└──────────────────────────┘
          │
          ▼
┌──────────────────────────┐
│   NLP Preprocessing       │  ← lowercase → tokenise → remove stopwords
└──────────────────────────┘    → stem (PorterStemmer) → rejoin
          │
          ▼
┌──────────────────────────┐
│   TF-IDF Vectorisation    │  ← fit TfidfVectorizer on corpus
└──────────────────────────┘
          │
          ▼
┌──────────────────────────┐
│   Cosine Similarity       │  ← compute pairwise similarity matrix
└──────────────────────────┘
          │
          ▼
┌──────────────────────────┐
│   Threshold Evaluation    │  ← flag pairs above similarity threshold
└──────────────────────────┘
          │
          ▼
┌──────────────────────────┐
│   Report & Heatmap        │  ← similarity scores + visual matrix output
└──────────────────────────┘
```

---

## 📁 Project Structure

```
plagiarism-checker/
│
├── documents/
│   ├── sample_docs/            # Sample test documents
│   └── test_cases/             # Known plagiarised pairs for validation
│
├── src/
│   ├── preprocess.py           # NLTK text cleaning pipeline
│   ├── vectorizer.py           # TF-IDF vectorisation
│   ├── similarity.py           # Cosine similarity computation
│   ├── checker.py              # Main plagiarism check logic
│   └── report.py               # Output report & heatmap generation
│
├── notebooks/
│   └── plagiarism_demo.ipynb   # Interactive walkthrough notebook
│
├── outputs/
│   ├── similarity_matrix.csv   # Pairwise scores
│   └── heatmap.png             # Visual similarity heatmap
│
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8+
```

### Installation

```bash
# Clone the repository
git clone https://github.com/thejalakshmi/plagiarism-checker.git
cd plagiarism-checker

# Install dependencies
pip install -r requirements.txt

# Download NLTK data
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords')"
```

### Requirements

```
nltk>=3.7
scikit-learn>=1.2.0
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
PyPDF2>=3.0.0
python-docx>=0.8.11
```

### Usage

#### Check two documents

```bash
python src/checker.py --doc1 documents/file1.txt --doc2 documents/file2.txt
```

#### Batch check a folder of documents

```bash
python src/checker.py --folder documents/sample_docs/ --threshold 0.75
```

#### Example output

```
Plagiarism Detection Report
════════════════════════════════════════
Document Pair                   Similarity    Status
────────────────────────────────────────────────────
essay_A.txt  vs  essay_B.txt      0.91       ⚠ FLAGGED
essay_A.txt  vs  report_C.txt     0.23       ✓ Original
essay_B.txt  vs  report_C.txt     0.18       ✓ Original
════════════════════════════════════════
Flagged pairs: 1 / 3
Threshold used: 0.75
```

---

## 📊 Sample Results

### Similarity Score Interpretation

| Score Range | Interpretation | Status |
|---|---|---|
| 0.00 – 0.30 | Documents are distinct | ✅ Original |
| 0.31 – 0.60 | Partial overlap, shared topic | 🟡 Review |
| 0.61 – 0.74 | Significant similarity | 🟠 Suspicious |
| 0.75 – 1.00 | High similarity — likely plagiarised | 🔴 Flagged |

### Preprocessing Impact

| Stage | Example Text |
|---|---|
| Raw | "The network security systems are protecting data" |
| Lowercased | "the network security systems are protecting data" |
| Stopwords removed | "network security systems protecting data" |
| Stemmed | "network secur system protect data" |
| TF-IDF vector | `[0.0, 0.42, 0.0, 0.61, 0.38, ...]` |

---

## 🔍 Forensics Relevance

This tool directly applies **linguistic forensics** and **document authentication** principles from Cyber Forensics:

- **Content integrity verification** — confirm whether a document has been copied or altered
- **Evidence documentation** — similarity scores provide objective, reproducible forensic evidence
- **Authorship analysis** — stylometric patterns surface through TF-IDF feature weights
- **Digital fraud detection** — identify forged reports, fake credentials, or plagiarised filings
- **Chain of custody** — batch reports can be logged and timestamped for formal investigation records

Skills applied: `NLP` · `text forensics` · `document analysis` · `evidence reporting` · `Python automation`

---

## 🔧 Key NLP Concepts Used

| Concept | Implementation |
|---|---|
| Tokenisation | `nltk.word_tokenize()` |
| Stopword removal | `nltk.corpus.stopwords` |
| Stemming | `nltk.stem.PorterStemmer` |
| TF-IDF | `sklearn.feature_extraction.text.TfidfVectorizer` |
| Cosine similarity | `sklearn.metrics.pairwise.cosine_similarity` |
| Heatmap | `seaborn.heatmap()` on similarity matrix |

---

## 🎓 Academic Context

Built as part of **B.Sc. Cyber Forensics** coursework at Mahatma Gandhi University, Kerala (2022–2025).

Relevant modules: Digital Forensics · Cybercrime Investigation · Python Programming · Database Management

---

## 🚧 Future Improvements

- [ ] Add support for multilingual documents
- [ ] Integrate BERT sentence embeddings for semantic similarity
- [ ] Build a simple web UI with Flask
- [ ] Add source URL comparison (web plagiarism detection)
- [ ] Export forensic PDF reports with timestamps

---

## 👩‍💻 Author

**Thejalakshmi AK**
Cyber Forensics Graduate | SOC Analyst Trainee

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/theja-lakshmi-1b4447362)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat&logo=gmail&logoColor=white)](mailto:thejalaxhmi@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-thejalakshmi-181717?style=flat&logo=github)](https://github.com/thejalakshmi)

---

## 📄 License

This project is open source under the [MIT License](LICENSE).

---

<p align="center">Built with 📄 linguistic curiosity · Kerala, India</p>
