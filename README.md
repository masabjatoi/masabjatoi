# Hi, I'm Masab

AI Engineer in Lahore, Pakistan. I build LangGraph multi-agent systems and RAG pipelines, and connect them to business systems like Odoo ERP.

## What I'm working on

- **AI sales agents in Odoo ERP:** three production LangGraph agents (cross-sell, quote follow-up, win-back) covering 10,000+ B2B customers and drafting 700 to 1,000 follow-ups a day. The code is private to my employer, but I write about the engineering behind it.
- **[ConnectIQ](https://github.com/masabjatoi/connectiq):** a privacy-first app to organize, categorize and search your LinkedIn connections from the CSV export.

## Lessons from production

- Use the LLM for judgment and plain Python for everything predictable. Moving orchestration out of the LLM cut one of our agents from 15K+ to about 2K tokens per lead. [Read more](https://medium.com/@jatoimasab/we-cut-our-ai-sales-agent-from-15k-tokens-per-lead-to-2k-the-model-wasnt-the-problem-1a3f09395018)
- Check the retrieved passages before you grade a RAG answer. [Read more](https://medium.com/@jatoimasab/check-the-evidence-before-the-answer-a-simple-habit-for-evaluating-rag-af99c857a536)

## Tech I use

| Area | Tools |
|---|---|
| Agents | LangGraph, LangChain, LangMem, LangSmith |
| LLMs | OpenAI, Gemini, Hugging Face |
| RAG | ChromaDB, FAISS, Sentence Transformers, DeepEval |
| Backend | Python, FastAPI, PostgreSQL, Celery, Redis, Docker, AWS |
| ERP | Odoo (XML-RPC) |

## Public projects

- [connectiq](https://github.com/masabjatoi/connectiq): LinkedIn connections organizer
- [Heart-Health-Insights-RAG-Based-AI-Application](https://github.com/masabjatoi/Heart-Health-Insights-RAG-Based-AI-Application): RAG over cardiology documents
- [medibot](https://github.com/masabjatoi/medibot): healthcare RAG chatbot over medical PDFs
- [sql-data-warehousing-project](https://github.com/masabjatoi/sql-data-warehousing-project): star schema data warehouse in SQL

## Find me

[Portfolio](https://portfolio-jatoimasab-3161s-projects.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/masab-jatoi) · [Medium](https://medium.com/@jatoimasab) · [X](https://x.com/masab_j) · jatoimasab@gmail.com

Open to freelance projects on Odoo + AI agent integration.
