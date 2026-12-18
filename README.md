# Hi, I'm Aditya 👋

**AI Engineer · building LLM apps, RAG systems and agents on a data engineering foundation**

I've spent 6 years in software and IT services delivery, mostly in data engineering and analytics. Day to day that means Python, SQL, Apache Spark and ETL pipelines that move and clean large datasets, and Power BI and Tableau dashboards that turn the results into something people can act on. I like the whole journey from raw, messy data to a decision someone can actually make with it.

Lately I've been going deep on generative AI. Rather than just calling an API and moving on, I'm building small, hands-on projects to understand how LLMs work under the hood: training a GPT from scratch, building RAG systems piece by piece, and writing an agent without any framework. From there I moved on to the parts that matter once LLMs are in production: a gateway to run and monitor them, evals that catch agents getting worse, and a router that sends each request to the right model. Everything is open source below, and each README explains what I learned along the way.

I enjoy deep work, keep learning, and work best in a team that iterates quickly. Always happy to connect with people working on data, ML or LLM applications.

🔗 [LinkedIn](https://www.linkedin.com/in/aditya119856/)

---

## 🤖 What I've been building

Fourteen finished projects so far, roughly from the biggest to where it all started, and three more on the way.

**LLM systems in production**

| Project | What it is |
|---|---|
| [llmops](https://github.com/adityarajsingh1/llmops) | A self-hosted, OpenAI-compatible gateway for LLM apps: per-team keys and budgets, versioned prompts, provider failover, cost tracking and alerts when answer quality slips. |
| [agent-evals](https://github.com/adityarajsingh1/agent-evals) | Something like pytest for AI agents. It scores answers, tool use, hallucinations and cost, and fails CI when an agent gets worse than its last good run. |
| [llm-router](https://github.com/adityarajsingh1/llm-router) | Picks the cheapest model that's good enough for each request, with rule-based and trained routers, escalation on failure and an OpenAI-compatible proxy. |

**Building models and RAG from the ground up**

| Project | What it is |
|---|---|
| [offshore-wind-gpt](https://github.com/adityarajsingh1/offshore-wind-gpt) | A GPT built from scratch in plain PyTorch (my own BPE tokenizer, transformer, pretraining and fine-tuning), trained only on offshore wind text. |
| [llama-finetune](https://github.com/adityarajsingh1/llama-finetune) | Small, readable scripts to fine-tune Llama 3.2 with LoRA or QLoRA on your own JSONL data, then evaluate, merge and chat with the result. |
| [local-pdf-rag](https://github.com/adityarajsingh1/local-pdf-rag) | Chat with your PDFs fully offline using Ollama and ChromaDB. Nothing leaves your machine, and every answer cites file and page. |
| [chat-with-pdfs](https://github.com/adityarajsingh1/chat-with-pdfs) | RAG built by hand in four small files: PDF chunking, embeddings, numpy search, and answers from Claude or GPT with page citations. |
| [research-agent](https://github.com/adityarajsingh1/research-agent) | A tool-using research agent in about 100 lines, no LangChain. It searches the web, reads the pages and writes a sourced report. |
| [langchain-gpt5](https://github.com/adityarajsingh1/langchain-gpt5) | A tested LangChain wrapper for GPT-5 with session memory, personas, streaming, safe tools and structured output into Pydantic models. |

**Machine learning foundations**

| Project | What it is |
|---|---|
| [mnist-classifier](https://github.com/adityarajsingh1/mnist-classifier) | Handwritten digit recognition from a plain MLP up to a CNN at 99.6%, plus a script to test it on my own handwriting. |
| [sentiment-analysis](https://github.com/adityarajsingh1/sentiment-analysis) | Sentiment on 2,000 movie reviews, step by step in a notebook: a lexicon baseline, classic ML models and an error analysis of what's still wrong. |

**First steps with LLM APIs**

| Project | What it is |
|---|---|
| [local-cloud-assistant](https://github.com/adityarajsingh1/local-cloud-assistant) | A Streamlit chat app that switches between a local Ollama model and Claude or GPT, even mid-conversation. |
| [model-face-off](https://github.com/adityarajsingh1/model-face-off) | Ask Claude, GPT and Gemini the same question and compare answers, speed and token usage side by side. |
| [terminal-chat](https://github.com/adityarajsingh1/terminal-chat) | A small terminal chatbot for Claude, OpenAI, Gemini or a local model. Where this whole series started. |

**🚧 Building next (December 2026 to January 2027)**

| Project | What it will be |
|---|---|
| [semantic-cache](https://github.com/adityarajsingh1/semantic-cache) | A cache in front of any LLM that recognises questions meaning the same thing in different words, serves the saved answer, and measures what that really saves in hit rate, wrong hits, latency and cost. |
| [llm-judge-bias](https://github.com/adityarajsingh1/llm-judge-bias) | A toolkit for running LLM-as-a-judge and testing judges for position, length and self-preference bias before trusting their scores, plus mitigations with before and after numbers. |
| [rag-security-eval](https://github.com/adityarajsingh1/rag-security-eval) | Attacks a RAG app with prompt injection, poisoned documents and data exfiltration, measures how many succeed, then adds defences and measures again. |

---

## 🛠️ Tech stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logoColor=white)

**LLMs and GenAI**

![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

**ML and deep learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)

**Data engineering and big data**

![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![Pub/Sub](https://img.shields.io/badge/Pub%2FSub-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

**Databases**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)

**Data analysis and visualization**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![SAP Analytics Cloud](https://img.shields.io/badge/SAP%20Analytics%20Cloud-0FAAFF?style=for-the-badge&logo=sap&logoColor=white)

**Containers, web and tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logoColor=white)
![PyCharm](https://img.shields.io/badge/PyCharm-000000?style=for-the-badge&logo=pycharm&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)

**Microsoft Power Platform**

![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white)
![Power Apps](https://img.shields.io/badge/Power%20Apps-742774?style=for-the-badge&logo=powerapps&logoColor=white)
![Microsoft Office](https://img.shields.io/badge/Microsoft%20Office-D83B01?style=for-the-badge&logoColor=white)
