# Inbound-Triage-RAG
AI triage for an accounting firm's inbox: classifies inbound email (invoices, support, recruiting, contract questions, spam), extracts fields from PDF invoices, drafts cited answers from a knowledge base with RAG, and syncs to HubSpot. 

Technology stack: FastAPI, Qdrant, Airflow, LangGraph, LangChain, QLoRA

```
Inbound-Triage-RAG/
├── .github/workflows/   CI workflows
├── backend/             FastAPI service: app/, tests/, Dockerfile, pyproject.toml
├── frontend/            accountant review dashboard
├── pipelines/           Airflow project: dags/, include/, tests/
├── ml/                  fine-tuning code and notebooks
├── eval/                eval harness and golden test set
├── data/                raw/ and processed/ (gitignored)
├── docs/decisions/      ADRs
├── compose.yaml          Docker Compose for local services
├── .env.example         variable names only, no secrets
└── README.md, LICENSE, .gitignore
```
