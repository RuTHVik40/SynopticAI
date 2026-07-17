# Synoptic AI

Synoptic AI is an intelligent multi-agent analytics platform that enables users to upload structured datasets (CSV/Excel) and unstructured documents (PDF, Word, TXT) into a workspace. The system automatically cleans and analyzes datasets, retrieves relevant information from uploaded documents, generates visualizations when required, and provides context-aware answers through an AI-powered conversational interface.

---

# Architecture

Every user query is processed through a coordinated pipeline of specialized agents.

```text
Planner Agent
     │
     ├──► Data Analysis Agent ─────┐
     │                             │
     └──► Document Retrieval Agent ├──► Knowledge Fusion Agent ───► Insight Generation Agent ───► Response
                    │              │
                    └──► Visualization Agent (if required)
```

## Agent Responsibilities

### Planner Agent
- Interprets the user's query.
- Determines which uploaded files are relevant.
- Decides whether dataset analysis, document retrieval, visualization, or a combination is required.

### Data Preprocessing Service
- Cleans uploaded CSV and Excel datasets before analysis.
- Detects file encodings automatically.
- Converts incorrect data types.
- Handles missing values.
- Removes duplicate records.
- Detects and treats outliers.
- Saves a cleaned dataset while preserving the original file.

### Data Analysis Agent
- Performs statistical analysis using Pandas.
- Computes descriptive statistics and aggregations.
- Filters and summarizes structured data according to the user's request.

### Document Retrieval Agent
- Processes uploaded documents into searchable chunks.
- Generates embeddings using Sentence Transformers.
- Stores embeddings in FAISS vector indexes.
- Retrieves the most relevant document passages for user queries.

### Visualization Agent
- Creates interactive Plotly charts whenever graphical representation improves understanding.
- Supports multiple chart types such as bar, line, scatter, histogram, and pie charts.

### Knowledge Fusion Agent
- Combines insights obtained from structured datasets and retrieved document content into a unified context.

### Insight Generation Agent
- Uses Google's Gemini model to convert the fused context into clear, natural-language explanations.

### Report Agent
- Produces exportable PDF reports containing analytical summaries, visualizations, and AI-generated insights.

---

# Technology Stack

| Layer | Technologies |
|-------|--------------|
| **Backend** | FastAPI, Motor (Async MongoDB), Pandas, LangChain, FAISS, Sentence Transformers, Plotly, ReportLab |
| **LLM** | Google Gemini (`google-genai`) |
| **Database** | MongoDB (Atlas or Local) |
| **Frontend** | React 18, Vite, Tailwind CSS, Zustand, React Router, Plotly.js |

---

# Prerequisites

Before running Synoptic AI, ensure you have the following installed:

- Python 3.11+
- Node.js 18+
- MongoDB (Atlas or Local Instance)
- Google Gemini API Key from Google AI Studio

---

# Installation

## 1. Configure Environment Variables

```bash
cd backend
cp .env.example .env
```

Update `backend/.env` with your own credentials.

```env
MONGODB_URL=mongodb://localhost:27017
MONGODB_DB_NAME=synoptic_ai

GEMINI_API_KEY=your-gemini-api-key
GEMINI_MODEL=gemini-2.5-flash
```

> **Note:** Never reuse credentials from sample configuration files. Always use your own MongoDB connection string and Gemini API key.

---

## 2. Backend Setup

```bash
cd backend

python -m venv venv

venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux

pip install -r requirements.txt
```

---

## 3. Frontend Setup

```bash
cd frontend

npm install
```

---

# Running the Application

Start the backend and frontend in separate terminals.

## Backend

```bash
cd backend

python run.py
```

The backend API will be available at:

```
http://localhost:8000
```

Swagger documentation:

```
http://localhost:8000/docs
```

During the first execution, the application downloads the **all-MiniLM-L6-v2** embedding model (approximately 90 MB).

---

## Frontend

```bash
cd frontend

npm run dev
```

The frontend will be available at:

```
http://localhost:5173
```

Open the above URL in your browser to start using Synoptic AI.

---

# Project Structure

```text
backend/
│
├── app/
│   ├── agents/          # AI agents for planning, analysis, retrieval, visualization, reporting, and insights
│   ├── api/v1/          # FastAPI route definitions
│   ├── core/            # Database configuration, embeddings, vector store, storage
│   ├── models/          # Domain models
│   ├── repositories/    # MongoDB data access layer
│   ├── services/        # Business logic and orchestration
│   └── schemas/         # Pydantic request/response models
│
├── storage/
│   ├── uploads/
│   ├── cleaned/
│   ├── indexes/
│   ├── charts/
│   └── reports/
│
└── run.py               # FastAPI entry point

frontend/
│
└── src/
    ├── components/      # Reusable UI components
    ├── pages/           # Application pages
    ├── hooks/           # Custom React hooks
    └── services/        # API communication layer
```

---

# Features

- Multi-agent AI architecture for intelligent workflow orchestration.
- Automatic preprocessing and cleaning of uploaded datasets.
- Statistical analysis powered by Pandas.
- Retrieval-Augmented Generation (RAG) using FAISS and Sentence Transformers.
- Interactive Plotly visualizations generated on demand.
- Fusion of structured and unstructured knowledge for richer responses.
- AI-powered insight generation using Google Gemini.
- Exportable PDF reports containing analysis results and visualizations.
- Workspace-based management of datasets, documents, charts, and reports.

---

# Notes

- Original uploaded datasets are never modified. Cleaned versions are stored separately to preserve the source files.
- Files with a `.xls` extension that actually contain CSV or HTML data are automatically detected and parsed correctly.
- FAISS indexes and embeddings are generated locally and reused to improve document retrieval performance.
- The modular multi-agent architecture allows additional analysis agents and capabilities to be integrated with minimal changes.