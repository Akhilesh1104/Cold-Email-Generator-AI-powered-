# 📧 Cold Mail Generator

This project is an AI-powered **Cold Email Generator** that scrapes job descriptions from company career pages and generates personalized emails for outreach. It uses **LangChain**, **GROQ’s LLaMA 3.1** model, and **ChromaDB** for document search.

---

## 🚀 Features

- 🔗 **Scrape job postings** from any URL
- 🧠 **Extract job roles, skills, experience** using LLaMA 3.1
- 📂 **Match portfolio projects** using vector search (ChromaDB)
- ✉️ **Generate customized cold emails** using prompt chaining
- 🖥️ Fully interactive via **Streamlit UI**

---

## 🧱 Tech Stack

- [Streamlit](https://streamlit.io/)
- [LangChain](https://www.langchain.com/)
- [GROQ API (LLaMA 3.1)](https://console.groq.com/)
- [ChromaDB](https://www.trychroma.com/)
- [BeautifulSoup / LangChain Web Loader](https://python.langchain.com/docs/modules/data_connection/document_loaders/)
- Python (3.9+)
- pandas, uuid, dotenv

---

## 📁 Folder Structure

```bash
project/
│
├── main.py              # Main Streamlit app
├── chains.py           # LLM logic to extract jobs and write emails
├── vectordb.py         # ChromaDB vector store logic
├── utils.py            # Text cleanup utilities
├── my_portfolio.csv    # Portfolio examples (tech stack + links)
├── vectorstores/       # Persistent ChromaDB storage
├── .env                # GROQ_API_KEY here
└── README.md           # This file
