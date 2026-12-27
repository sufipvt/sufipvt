# Hi, I'm Sufiyan Rizvi

**AI Developer Intern at Click72 | LLM Applications, RAG & Python Backend**

I'm a final-year B.Tech CSE (AI & ML) student at GD Goenka University. I build LLM applications and the Python services behind them, and I'm looking for entry-level **AI Engineer** and **Generative AI Engineer** roles.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white)](https://www.linkedin.com/in/sufiyanrizvi/) [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sufipvt@gmail.com)

## Internship: AI Developer Intern at Click72 (September 2026 – Present)

### [MBBSPathfinder AI Counsellor](https://github.com/sufipvt/AI-COUNSELLOR)
A chatbot for MBBS admission questions, co-developed with the team and now in testing.
- LangGraph routes each question to FAQs, sample college data, official documents or a human counsellor
- Hybrid RAG (ChromaDB, BM25, re-ranking) searches 7 official NMC, NEET and MCC documents
- Answers are grounded in retrieved evidence, with a handoff to a human when none is found

`Python` `LangGraph` `RAG` `ChromaDB` `FastAPI` `Redis` `Docker`

### MBBSPathfinder platform
Team project, in testing. I collaborate on AI-related integration and how the AI Counsellor fits into the existing backend.

### PostUploaders
Team project, in testing: a social media publishing platform. I researched social media APIs and explored their endpoints, and worked alongside the team on publishing and scheduling workflows for YouTube, Instagram, Facebook, Threads and LinkedIn.

## Projects

### [Semantic Cache for LLM Applications](https://github.com/sufipvt/semantic-cache-llm)
Reuses LLM answers for similar questions with Redis vector search. Cache hits averaged **65 ms, against 605 ms** for a direct LLM call, in a 10-run repeated-query benchmark.<br>
`Python` `FastAPI` `Redis` `Sentence Transformers` `Docker` `Pytest`

### [TradeGuard AI](https://github.com/sufipvt/TradeGuard-AI)
Validates trade CSVs, rejects bad or duplicate rows with a reason, and flags risk with four explainable rules. An LLM only rewords the alerts. **[Live demo](https://tradeguard-ai-qv7o.onrender.com)** (synthetic data; may take about a minute to wake up)<br>
`Python` `FastAPI` `Pydantic` `Pandas` `SQLAlchemy` `Docker`

<a href="https://github.com/sufipvt/TradeGuard-AI"><img src="images/tradeguard.png" alt="TradeGuard AI dashboard on synthetic data" width="640"></a>

<details>
<summary><b>Other work</b></summary>

- [Sahayak AI](https://github.com/sufipvt/Sahayak-AI): final-year college team project (Phase 1), a RAG assistant for Indian government schemes
- [Resume Intelligence Platform](https://github.com/sufipvt/resume-intelligence-platform): turns PDF resumes into structured data you can chat with ([live demo](https://resume-intelligence-platform-plum.vercel.app))
- [Mental Health Score Predictor](https://github.com/sufipvt/Mental-Health-Score-Predictor): a scikit-learn model behind a FastAPI service ([live demo](https://mental-health-score-predictor-1-ihnx.onrender.com))

</details>

## What I work with

| Area | Tools |
|---|---|
| Generative AI | LLM APIs (Groq), RAG, LangGraph, LangChain, prompt engineering |
| Search | ChromaDB, FAISS, Redis vector search, BM25, re-ranking |
| Backend | Python, FastAPI, Pydantic, SQLAlchemy, SQL |
| Tools | Docker, Git, Pytest, AI-assisted development |
