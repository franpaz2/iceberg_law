# Iceberg Law
**Automated Legal Extraction & Auditing System for Notarial Documentation**

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_3_Flash-1A73E8?style=for-the-badge&logo=google&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scraping](https://img.shields.io/badge/BeautifulSoup_&_Requests-FF9900?style=for-the-badge&logo=python&logoColor=white)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF_&_pdfplumber-CC0000?style=for-the-badge&logo=adobe-acrobat-reader&logoColor=white)

> **Iceberg Law** is a B2B SaaS document processing engine designed to transform unstructured legal jargon into actionable databases. It combines state-of-the-art multimodal LLMs with real-time web scraping to extract, standardize, and audit real estate assets and billing in milliseconds.

---

## The Legal & Administrative Problem
Law firms, notary offices, and administrative agencies lose hundreds of billable hours reading and manually transcribing deeds, inventories, and invoices in PDF format. 

This process is exacerbated when dealing with non-standardized data, archaic units of measurement (e.g., *hanegadas*, *brazas*), and human typographical errors in official references. The result is a severe administrative bottleneck, a lack of traceability, and obsolete databases that hinder the financial analysis of assets.

## The Solution
Iceberg Law automates the extraction of complex data and its governmental validation through a hybrid workflow. It eliminates human transcription errors, standardizes metrics, and converts static files (PDFs) into dynamic business intelligence.

---

## Technical Architecture (4-Phase Pipeline)

The project operates through a robust data engineering pipeline in Python that orchestrates Artificial Intelligence, computer vision, and web scraping.

### Phase 1: Hybrid Ingestion & Multimodal Extraction
The system receives raw documents (multi-page PDFs or text files). **pdfplumber** is used for structured text extraction and **PyMuPDF** to isolate images. The entire context is sent to **Gemini 3 Flash Preview** (via OpenRouter) using highly restrictive *Prompt Engineering* to force a deterministic JSON output.

### Phase 2: Real-Time Auditing (Official Scraping)
The engine isolates critical entities (such as the Cadastral Reference) and executes an automatic Web Scraping script using **Requests** and **BeautifulSoup** against the Electronic Headquarters of the Cadastre (Spanish Land Registry). The official raw HTML is extracted to validate the existence, ownership, and actual characteristics of the plot against what is dictated by the notary.

### Phase 3: Algorithmic Engine & Business Transformation
The system processes the validated JSON and executes algorithmic conversion scripts. 
- Normalizes historical surface units (e.g., converting *Hanegadas* to square meters).
- Calculates percentage deviations between the surface area registered in the deed and the actual surface area reported by the Cadastre.
- Classifies the nature of the asset and the economic regime.

### Phase 4: Structured Dump (ETL)
Using **Pandas** and regular expressions (Regex) for final cleaning, the audited information is automatically dumped into local databases (structured Excel files), automatically identifying whether an asset is a new insertion, a historical update, or a duplicate record.

---

## Impact & Results

| Metric | Traditional Process | With Iceberg Law |
| :--- | :--- | :--- |
| **Processing Time** | Hours per file | **< 3 seconds per document** |
| **Asset Validation** | Blind trust in the deed | **Real-time cross-auditing (Cadastre)** |
| **Data Format** | Static PDFs and paper | **Relational databases and dynamic JSONs** |

## Tech Stack
* **Backend & Data Engineering:** Python 3.10+, Pandas, Regex.
* **AI & NLP:** Gemini 3 Flash Preview (OpenRouter API), strict Prompt Engineering.
* **Computer Vision:** PyMuPDF (fitz), pdfplumber.
* **Web Scraping:** Requests, BeautifulSoup 4.

---
*Privacy Notice: The source code is private as it is the intellectual property of Iceberg Datum.*
