loan-eligibility-bot/
├── app/
│   ├── main.py                  # FastAPI entry point
│   ├── api/
│   │   ├── routes.py            # /chat, /history, /report endpoints
│   │   └── schemas.py           # Pydantic request/response models
│   ├── agent/
│   │   ├── graph.py             # LangGraph StateGraph definition
│   │   ├── nodes.py             # Each node as a function
│   │   ├── state.py             # LoanState TypedDict
│   │   └── prompts.py           # All LLM prompts (centralized)
│   ├── rag/
│   │   ├── loader.py            # Load & chunk policy PDFs
│   │   ├── embedder.py          # Create FAISS index
│   │   └── retriever.py         # Query FAISS, return chunks
│   ├── tools/
│   │   ├── calculator.py        # EMI, FOIR, LTV, DTI functions
│   │   └── report_gen.py        # FPDF report generator
│   └── db/
│       ├── models.py            # SQLite session/message models
│       └── crud.py              # DB operations
├── data/
│   └── policies/                # Bank policy PDFs (your RAG source)
│       ├── home_loan_policy.pdf
│       ├── personal_loan_policy.pdf
│       ├── car_loan_policy.pdf
│       └── education_loan_policy.pdf
├── vector_store/                # FAISS index files (auto-generated)
├── tests/
│   ├── test_rag.py
│   ├── test_tools.py
│   └── test_agent.py
├── .env                         # API keys, model names
├── requirements.txt
└── Dockerfile
