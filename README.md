# AI Test Case Generator Agent

A local-first **Agentic AI Software Testing Workbench** built for QA engineers, developers, and students to transform plain-English software requirements into structured, reviewable manual test suites using **Python**, **Streamlit**, **LangChain**, **Ollama**, **SQLite**, and **Pandas**.

---

## 1. Project Overview

The **AI Test Case Generator Agent** analyzes natural-language software feature descriptions through a structured 5-stage AI agent pipeline. Rather than dumping unverified text, it understands the feature, selects relevant testing scenario categories (`Positive`, `Negative`, `Boundary`, `Edge Case`, `Validation`, `Functional`), generates structured JSON test cases, validates every field in Python, persists sessions in SQLite, and provides full human-in-the-loop review, editing, deletion, history tracking, and CSV export.

---

## 2. Problem Statement

Writing comprehensive manual test cases for every feature is repetitive and time-consuming. Testers frequently miss negative, boundary, and edge-case scenarios under tight release schedules. Traditional LLM chat prompts also produce inconsistent formatting, invented business rules, or unvalidated outputs that cannot be directly tracked or exported. This project solves these issues by wrapping a local LLM inside a deterministic, multi-stage Python/LangChain agent workflow with strict schema validation and persistent storage.

---

## 3. Project Objectives

- Accept plain-English software requirements via a modern QA dashboard.
- Understand the feature, inputs, conditions, and missing details before generating cases.
- Select only relevant testing scenario categories.
- Generate concise, non-duplicate test cases with IDs, preconditions, numbered steps, test data, expected results, and priorities (`High`, `Medium`, `Low`).
- Validate and normalize LLM JSON responses in Python (with one controlled repair retry on malformed output).
- Support human review, editing, adding, and deleting of test cases.
- Persist requirements and test cases across restarts using SQLite.
- Export the latest reviewed test cases to UTF-8 CSV via Pandas.

---

## 4. Key Features

- **Dark Navy & Violet QA Dashboard**: Live SQLite KPIs, priority distribution chart, and recent session shortcuts.
- **5-Stage Agentic Workflow**: Requirement Understanding → Scenario Selection → Test Case Generation → Python JSON Validation → Human Review.
- **Smart Input Guardrails**: Rejects empty, overly brief, or ambiguous/unclear requirements instead of fabricating random test cases.
- **Configurable Local Ollama LLM**: Supports any locally installed Ollama model (e.g., `qwen2.5:3b`, `llama3.2:3b`, `mistral:7b`, `phi3:mini`) with live connection & model status checks.
- **Interactive Review, Edit & Delete**: Modify any field, change priorities, delete individual cases, or add custom test cases with instant metric recalculation.
- **Persistent SQLite History**: Browse past sessions, reopen them, edit or delete saved test cases, delete sessions with confirmation, and re-export CSVs.
- **Clean CSV Export**: One-click Pandas CSV export reflecting the latest edits with meaningful filenames (e.g., `user_registration_test_cases.csv`).

---

## 5. Technology Stack

| Technology | Purpose |
| --- | --- |
| **Python 3.10+** | Core application logic, agent orchestration, and validation |
| **Streamlit** | Multi-page dark QA dashboard interface |
| **Ollama** | Local LLM runtime for private, offline-capable inference |
| **LangChain** | Prompt templates (`ChatPromptTemplate`) and Ollama chat integration |
| **SQLite** | Relational persistence for requirements and test cases |
| **Pandas** | Structured tabular display and CSV export |
| **Pytest** | Automated unit & integration testing with mock LLM responses |

---

## 6. System Architecture & Agent Workflow

```text
User Requirement (Streamlit UI)
        │
        ▼
[Pre-flight Input Validator] ──(Empty / Too Short / Gibberish)──▶ Helpful Guidance
        │ Valid
        ▼
[Stage 1: Requirement Understanding] (LangChain + Ollama)
        │ Extracts feature, inputs, conditions, missing info, assumptions
        ├──(is_clear = false)──▶ Ask User for Clarification
        ▼
[Stage 2: Scenario Selection] (LangChain + Ollama)
        │ Picks applicable categories (Positive, Negative, Boundary, Edge Case, Validation, Functional)
        ▼
[Stage 3: Test Case Generation] (LangChain + Ollama, JSON mode)
        │
        ▼
[Stage 4: Python JSON Validator] ──(Invalid JSON/Schema)──▶ 1 Controlled Repair Retry
        │ Validated & Normalized
        ▼
[Stage 5: Human QA Review] (Edit / Delete / Add)
        ├──▶ SQLite Database (requirements + test_cases)
        └──▶ Pandas CSV Download
```

---

## 7. Project Folder Structure

```text
ai-test-case-generator-agent/
│
├── app.py                   # Main Streamlit application & 4-page dashboard UI
├── agent.py                 # 5-stage Agentic AI workflow & statistics helpers
├── test_case_generator.py   # LangChain + Ollama integration, health checks & retry logic
├── prompts.py               # System & stage-specific ChatPromptTemplate definitions
├── validator.py             # Input guardrails, JSON extraction & strict schema validator
├── database.py              # SQLite schema initialization & parameterized CRUD operations
├── export_utils.py          # Pandas DataFrame conversion & CSV export utilities
├── config.py                # Configurable Ollama settings, theme palette & example inputs
├── requirements.txt         # Python package dependencies
├── README.md                # Project documentation
├── .gitignore               # Excludes SQLite DBs, venvs, caches & secrets
│
├── .streamlit/
│   └── config.toml          # Streamlit dark navy & violet theme settings
│
├── assets/
│   └── logo.png             # Application badge logo
│
└── tests/
    ├── conftest.py          # Pytest path setup
    ├── test_generator.py    # Mocked LLM workflow, retry & CSV export tests
    ├── test_validator.py    # Input & JSON schema validation tests
    └── test_database.py     # SQLite persistence, CRUD & stats tests
```

---

## 8. Installation & Ollama Setup

### Step 1: Clone or Navigate to the Project
```bash
cd ai-test-case-generator-agent
```

### Step 2: Create a Virtual Environment & Install Dependencies
```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

### Step 3: Install and Configure Ollama (Local LLM)
1. Download and install Ollama from [https://ollama.com/download](https://ollama.com/download).
2. Start the Ollama background service (if not already running):
   ```bash
   ollama serve
   ```
3. Pull a lightweight local model compatible with structured JSON output (recommended: `qwen2.5:3b` or `llama3.2:3b`):
   ```bash
   ollama pull qwen2.5:3b
   ```
4. *(Optional)* Configure environment variables if using a custom host or model:
   ```bash
   # PowerShell example
   $env:OLLAMA_BASE_URL = "http://localhost:11434"
   $env:OLLAMA_MODEL = "qwen2.5:3b"
   ```
   You can also switch models or update the Ollama URL directly from the Streamlit sidebar.

---

## 9. How to Run & Use the Application

### Launch Streamlit
```bash
python -m streamlit run app.py
```

### Using the Application
1. **Dashboard**: View live SQLite metrics (total requirements analyzed, total test cases generated, saved sessions, priority breakdown) and recent generation history.
2. **Generate Test Cases**:
   - Enter an optional title and a plain-English requirement (or click one of the 5 built-in example buttons).
   - Click **Generate Test Cases** and watch the 5-stage agent progress.
   - Review the **Requirement Analysis**, **Test Case Statistics**, **Table**, and expandable test step cards.
   - Use **Review, Edit & Delete Test Cases** to refine test cases or add new ones.
   - Click **Save Session to SQLite** to persist your session and **Download CSV** to export the latest version.
3. **Test Case History**: Open previously saved sessions from SQLite, edit or delete individual test cases, delete an entire session with confirmation, or re-export CSV.
4. **About Project**: Review the system architecture, agent stages, and tech stack summary.

---

## 10. Database Schema (SQLite)

The application automatically creates `data/test_cases.db` on startup with `PRAGMA foreign_keys = ON`.

- **`requirements` table**:
  - `id` (INTEGER PRIMARY KEY AUTOINCREMENT)
  - `requirement_title` (TEXT)
  - `requirement_text` (TEXT NOT NULL)
  - `feature_name` (TEXT NOT NULL)
  - `main_functionality` (TEXT)
  - `identified_conditions` (TEXT, JSON array)
  - `assumptions` (TEXT, JSON array)
  - `selected_categories` (TEXT, JSON array)
  - `created_at`, `updated_at` (TEXT UTC timestamps)
- **`test_cases` table**:
  - `id` (INTEGER PRIMARY KEY AUTOINCREMENT)
  - `requirement_id` (INTEGER FOREIGN KEY → `requirements(id)` `ON DELETE CASCADE`)
  - `test_case_id` (TEXT)
  - `title` (TEXT)
  - `category` (TEXT)
  - `preconditions` (TEXT)
  - `steps` (TEXT, JSON array of ordered step strings)
  - `test_data` (TEXT)
  - `expected_result` (TEXT)
  - `priority` (TEXT, `CHECK(priority IN ('High', 'Medium', 'Low'))`)
  - `is_reviewed` (INTEGER, `0` or `1`)

---

## 11. Sample Input & Output

**Sample Input:**
> "A user should be able to register using their full name, email address, and password. All fields are mandatory, email must follow a valid format, and password must be at least 8 characters long."

**Sample Output Snippet:**
```json
{
  "requirement_analysis": {
    "feature_name": "User Registration",
    "main_functionality": "Register a new user account with name, email, and password",
    "identified_conditions": [
      "Full name, email, and password are mandatory",
      "Email must follow a valid format",
      "Password must be at least 8 characters long"
    ],
    "assumptions": []
  },
  "selected_categories": ["Positive", "Negative", "Boundary", "Validation"],
  "test_cases": [
    {
      "test_case_id": "TC-001",
      "title": "Successful registration with valid details",
      "category": "Positive",
      "preconditions": "User is on the registration page",
      "steps": [
        "Enter valid full name",
        "Enter valid email address",
        "Enter valid 8+ character password",
        "Click Register"
      ],
      "test_data": "Name: John Doe, Email: john@example.com, Password: ValidPass123",
      "expected_result": "User account is created successfully",
      "priority": "High"
    }
  ]
}
```

---

## 12. Testing

Run the automated `pytest` test suite (uses mocked LLM responses so Ollama does not need to be running during unit tests):

```bash
python -m pytest -v
```

Covered scenarios:
- Empty, short, and unclear requirement validation
- Valid JSON extraction and schema normalization
- Missing required fields, invalid priority values, empty steps, duplicate IDs, and duplicate test cases
- Full 5-stage mock agent workflow, unclear requirement clarification stop, controlled retry on invalid JSON, and safe failure handling
- SQLite insertion, retrieval, persistence across connections, individual update/delete, cascade session delete, and live dashboard stats
- Pandas CSV export and reflecting edited test cases

---

## 13. Limitations & Future Enhancements

### Current Limitations
- Output quality and generation latency depend on the capabilities and hardware speed of the chosen local Ollama model.
- Small quantized models (2B–3B) may occasionally require the automatic validation-repair retry on complex multi-module requirements.
- Designed for single-user local execution rather than multi-tenant cloud authentication.

### Future Enhancements
- Export to additional QA formats (Excel `.xlsx`, TestRail/Jira CSV presets, and Markdown test plans).
- Requirement document upload (`.txt`, `.md`, `.pdf`) to extract requirements in batch.
- Automated Playwright/Pytest skeleton code generation alongside manual test cases.

---

## 14. Screenshots

> Add screenshots of your running Streamlit application here before final presentation:
> - `Dashboard` (Live metrics & priority chart)
> - `Generate Test Cases` (Agent workflow & test case table)
> - `Edit & Delete Review Panel`
> - `Test Case History` (SQLite persisted sessions)

---

## 15. GitHub Repository Setup Instructions

Initialize Git locally and push to your own GitHub repository:

```bash
cd ai-test-case-generator-agent
git init
git add .
git commit -m "Initial commit: AI Test Case Generator Agent"
git branch -M main
git remote add origin <YOUR_GITHUB_REPOSITORY_URL>
git push -u origin main
```

`.gitignore` automatically excludes `.db` SQLite databases, virtual environments, `__pycache__`, `.env` files, and temporary test caches.

