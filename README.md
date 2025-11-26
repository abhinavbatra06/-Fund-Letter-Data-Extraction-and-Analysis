# Fund-Letter-Data-Extraction-and-Analysis

This project automates the ingestion, processing, and analysis of investor letters from Cedar Creek Partners LLC spanning Q1-2022 to Q3-2025.
The core of the project is a Python notebook that uses Large Language Models (LLMs) for intelligent data extraction and integrates market data from external APIs to create a consolidated, structured dataset for downstream analysis.

# Setup & Configuration

This project is built and intended to be run in a Google Colab environment.

**Prerequisites**

OpenAI API Key:
- Add your OpenAI API key to the Colab secrets section.
- The secret must be named OPENAI.

Dependencies: 

Run the following installation commands in your notebook:
bash 
```
!pip install -q gspread pandas requests yfinance
!pip install -U langchain langchain-core langchain-community langchain-openai langchain-text-splitters pypdf 
```

Model & Configuration:
- LM Used: gpt-4o-mini.
- Settings: Temperature is set to 0 for deterministic and reliable extraction.

Input Source: The notebook reads PDF download links from a maintained Google Sheet.
Google Sheet Link: https://docs.google.com/spreadsheets/d/12vKLZX5n5RHTqWJmH5601fUjKVfQiKRy2GSYjfX_o38/edit?gid=0#gid=0

# Pipeline flow 

The automation pipeline consists of several sequential steps:

- Load G-Sheet: Reads quarter labels and the corresponding PDF download links from the specified Google Sheet.

- Download & Process PDFs: Downloads all linked investor letter PDFs into a local directory (/data/raw_pdfs/). The documents are then loaded and split into manageable text chunks (1000 character chunks with 150 character overlap).

- Metadata Extraction (LLM): The initial chunks of each PDF are fed to the LLM to extract key quantitative and qualitative metadata, such as:
  - fund_name
  - fund_performance_qtr
  - date_of_letter
  - manager_name

- Benchmark Index Retrieval: Uses the yfinance library to fetch historical prices for major indices (S&P 500, Nasdaq, Russell 2000) and computes their quarterly returns for comparison.

- Disclaimer Extraction (Hybrid Method): An optimized hybrid LLM + regex approach is used for robust disclaimer extraction. The model semantically detects the start of the disclaimer, and the full text is then locally extracted, ensuring high accuracy.

# Output 
- Final Dataset Generation: All extracted fund metadata, benchmark returns, and disclaimer fields are merged into a final, clean table, which is exported as **output.csv**.
- The schema is as follows

<img width="928" height="266" alt="image" src="https://github.com/user-attachments/assets/6eee2470-8204-4bb4-8d20-4c6f7fbf0eee" />
