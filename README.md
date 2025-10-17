# MediBot_Doc
# Software Requirements Specification (SRS)
## for **MediBot**
**Version 1.0 (Approved)**

**Prepared by:**  
Awanish Gupta  
Adarsh Raj  
*Indian Institute of Information Technology Allahabad*

**Date:** 15 April, 2025

> Copyright© 1999 by Karl E. Wiegers.
> Permission is granted to use, modify, and distribute this document.

---

## Table of Contents
- [Revision History](#revision-history)
- [1. Introduction](#1-introduction)
  - [1.1 Purpose](#11-purpose)
  - [1.2 Document Conventions](#12-document-conventions)
  - [1.3 Intended Audience and Reading Suggestions](#13-intended-audience-and-reading-suggestions)
  - [1.4 Product Scope](#14-product-scope)
  - [1.5 References](#15-references)
- [2. Overall Description](#2-overall-description)
  - [2.1 Product Perspective](#21-product-perspective)
  - [2.2 Product Functions](#22-product-functions)
  - [2.3 User Classes and Characteristics](#23-user-classes-and-characteristics)
  - [2.4 Operating Environment](#24-operating-environment)
  - [2.5 Design and Implementation Constraints](#25-design-and-implementation-constraints)
  - [2.6 User Documentation](#26-user-documentation)
  - [2.7 Assumptions and Dependencies](#27-assumptions-and-dependencies)
- [3. External Interface Requirements](#3-external-interface-requirements)
  - [3.1 User Interfaces](#31-user-interfaces)
  - [3.2 Hardware Interfaces](#32-hardware-interfaces)
  - [3.3 Software Interfaces](#33-software-interfaces)
  - [3.4 Communications Interfaces](#34-communications-interfaces)
- [4. System Features](#4-system-features)
  - [4.1 System Feature 1](#41-system-feature-1)
  - [4.2 System Feature 2](#42-system-feature-2-and-so-on)
- [5. Other Nonfunctional Requirements](#5-other-nonfunctional-requirements)
  - [5.1 Performance Requirements](#51-performance-requirements)
  - [5.2 Safety Requirements](#52-safety-requirements)
  - [5.3 Security Requirements](#53-security-requirements)
  - [5.4 Software Quality Attributes](#54-software-quality-attributes)
  - [5.5 Business Rules](#55-business-rules)
- [6. Other Requirements](#6-other-requirements)
- [Appendix A: Glossary](#appendix-a-glossary)
- [Appendix B: Analysis Models](#appendix-b-analysis-models)
- [Appendix C: To Be Determined List](#appendix-c-to-be-determined-list)

---

## Revision History
| Name | Date | Reason For Changes | Version |
|------|------|---------------------|---------|
| — | — | — | — |

---

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) defines the overall software requirements for the **MediBot** project. MediBot is a medical chatbot powered by AI providing question–answering capability from a fixed set of knowledge. It is developed using **Streamlit, LangChain, FAISS**, and transformer-based LLMs.  
This SRS defines the backend document processing pipeline, vector-based retrieval system, and chat-based frontend.

### 1.2 Document Conventions
- Requirements are labeled as **REQ-#** (e.g., REQ-1, REQ-2).  
- Major sections are numbered.  
- Appendices contain supporting models and definitions.

### 1.3 Intended Audience and Reading Suggestions
This document is intended for:
- **Developers** who implement and maintain the system.  
- **Testers** creating test cases.  
- **End-users** as technical reference.

**Reading flow:** Start with *Overall Description* and *System Features* for a high-level understanding, then proceed to technical sections and appendices.

### 1.4 Product Scope
**MediBot** supports medical students and researchers by answering questions from academic PDF material via a chatbot interface. The architecture consists of **document loading, chunking, embedding, FAISS storage**, and **LLM-based generation** presented through a **Streamlit** frontend.

### 1.5 References
- **LangChain Documentation**  
- **Hugging Face API Documentation**  
- **Streamlit Library**  
- **FAISS (Facebook AI Similarity Search)**

---

## 2. Overall Description

### 2.1 Product Perspective
MediBot is a standalone chatbot platform that converts documents into vector embeddings and provides natural language Q&A via a **Streamlit**-based frontend. It is to be developed with open-source tools for information and educational purposes.

### 2.2 Product Functions
> **High-level summary (detailed requirements in Section 4):**
- Ingest PDFs/TXTs and **chunk** them.  
- Generate **embeddings** and store in **FAISS**.  
- Retrieve top-k relevant chunks for a user query.  
- Compose a prompt with retrieved context and generate an answer via **LLM**.  
- Provide a chat UI with conversation history and source citations.

### 2.3 User Classes and Characteristics
- **Student/Researcher:** Frequent use; moderate technical expertise; needs accurate, cited answers.  
- **Maintainer/Operator:** Low-frequency use; high technical expertise; manages data ingestion and updates.  
- **Guest User (optional):** Limited access; basic usage.

### 2.4 Operating Environment
- **Frontend:** Streamlit (Python 3.10+).  
- **Backend:** Python services (LangChain, FAISS).  
- **OS:** Linux/Windows/macOS.  
- **Hardware:** CPU (GPU optional for embedding/LLM acceleration).  
- **Dependencies:** Hugging Face models (local or cached), FAISS library.

### 2.5 Design and Implementation Constraints
- Use **Python 3.10+**.  
- Use **FAISS** for vector store; **LangChain** for orchestration.  
- Local/offline capability preferred (models cached).         
- Conform to coding standards (PEP 8).  
- Privacy: No PHI storage unless explicitly anonymized.

### 2.6 User Documentation
- **User Guide:** Setup, ingestion, querying, exporting citations.  
- **Admin Guide:** Model/config management, index rebuilds, backups.  
- **FAQ/Troubleshooting**: Common errors and fixes.

### 2.7 Assumptions and Dependencies
- Academic PDFs are legally usable and in supported formats.  
- Embedding and LLM models are available locally or via configured endpoints.  
- Adequate disk for vector indices and cached models.

---

## 3. External Interface Requirements

### 3.1 User Interfaces
- **Chat UI:** Input box, message stream, answer with cited sources.  
- **Ingestion UI:** Upload PDFs, show ingestion status, document list.  
- **Settings:** Model selection, top-k, temperature, max tokens.

### 3.2 Hardware Interfaces
- Standard file storage for documents and FAISS index.  
- (Optional) GPU for acceleration (CUDA/Metal).

### 3.3 Software Interfaces
- **FAISS** vector store (read/write).  
- **Embedding Model** (e.g., Sentence Transformers).  
- **LLM Interface** (local or API).  
- **File I/O** for PDFs/TXTs.

### 3.4 Communications Interfaces
- Localhost HTTP for Streamlit app.  
- (If using remote APIs) HTTPS with authentication tokens.

---

## 4. System Features

### 4.1 System Feature 1
**Name:** Document Ingestion & Indexing  
**Priority:** High

#### 4.1.1 Description and Priority
Load PDFs/TXTs, chunk them, compute embeddings, and store vectors with metadata in FAISS. **Priority: High.**

#### 4.1.2 Stimulus/Response Sequences
1. User uploads documents →  
2. System extracts text & chunks →  
3. System embeds chunks →  
4. System stores vectors & metadata →  
5. UI shows ingestion success/fail.

#### 4.1.3 Functional Requirements
- **REQ-1:** System SHALL accept PDF/TXT uploads up to a configured size limit.  
- **REQ-2:** System SHALL chunk documents using a configurable chunk size/overlap.  
- **REQ-3:** System SHALL compute embeddings and store in FAISS with doc/source IDs.  
- **REQ-4:** System SHALL report ingestion status/errors to the user.

---

### 4.2 System Feature 2 (and so on)
**Name:** Retrieval-Augmented Q&A  
**Priority:** High

#### 4.2.1 Description and Priority
Perform similarity search over FAISS, assemble top-k chunks into a prompt, and generate an answer with citations via LLM. **Priority: High.**

#### 4.2.2 Stimulus/Response Sequences
1. User asks a question →  
2. System embeds query →  
3. System retrieves top-k chunks →  
4. System builds prompt with context →  
5. LLM generates answer + citations →  
6. UI displays response.

#### 4.2.3 Functional Requirements
- **REQ-5:** System SHALL embed queries using the same embedding model as the index.  
- **REQ-6:** System SHALL return top-k (configurable) relevant chunks with sources.  
- **REQ-7:** System SHOULD include citations (document name + page/section).  
- **REQ-8:** System SHOULD allow parameters (k, temperature, max tokens) in UI.  
- **REQ-9:** System SHALL handle empty or out-of-scope queries gracefully.

---

## 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements
- Average retrieval latency **< 500 ms** for 100k-chunk index on CPU (target).  
- Ingestion throughput **≥ 50 pages/min** on baseline CPU (target).

### 5.2 Safety Requirements
- Back up vector store and documents periodically.  
- Validate file types to prevent malicious uploads.

### 5.3 Security Requirements
- Local mode by default; if remote APIs used, store tokens securely.  
- Restrict access to uploaded documents to authorized users.

### 5.4 Software Quality Attributes
- **Usability:** Minimal, clean chat UI.  
- **Reliability:** Graceful error handling; retry on transient failures.  
- **Maintainability:** Modular pipeline; configuration in one place.  
- **Portability:** Runs on Windows/macOS/Linux via Python env.  
- **Testability:** Unit tests for chunking, retrieval, prompt assembly.

### 5.5 Business Rules
- Content used MUST be academic/authorized.  
- Generated answers SHOULD include source citations where possible.

---

## 6. Other Requirements
- Internationalization (i18n) optional.  
- Logging for ingestion, retrieval, and errors.  
- Export conversation with cited sources as Markdown/HTML.

---

## Appendix A: Glossary
- **LLM:** Large Language Model.  
- **FAISS:** Facebook AI Similarity Search (vector store).  
- **Embedding:** Numeric vector representation of text for similarity.  
- **RAG:** Retrieval-Augmented Generation.

---

## Appendix B: Analysis Models
- (Optional) Data flow diagram for ingestion and retrieval.  
- (Optional) Sequence diagram for Q&A cycle.

---

## Appendix C: To Be Determined List
1. Exact embedding model name/version.  
2. LLM choice (local vs API) and parameters.  
3. Max upload size and supported MIME types.  
4. Target hardware profile for performance SLAs.
