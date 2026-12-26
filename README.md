#  AI Code Review Assistant

AI Code Review Assistant is an AI-powered full-stack web application that helps developers and students automatically analyze Python source code.

The application combines **static code analysis** and **AI-powered review** to detect code quality issues, security vulnerabilities, complexity, and maintainability.

---

#  Project Objective

The objective of this project is to build a production-ready AI Code Review platform using modern full-stack technologies.

Users can:

- Register and login securely
- Upload Python (.py) files
- Analyze code using multiple analysis tools
- View previous reports
- Review code with AI-powered recommendations using OpenAI

---

#  Features

## Authentication

- User Registration
- User Login
- JWT Authentication
- Protected API Routes

---

## File Upload

- Upload Python (.py) files
- Secure upload endpoint
- Store uploaded files
- Upload history

---

## Static Code Analysis

### Pylint

Checks:

- Code Quality
- Coding Standards
- Errors
- Warnings
- Conventions

---

### Bandit

Checks:

- Security Vulnerabilities
- Unsafe Functions
- Dangerous Python Patterns

---

### Radon

Checks:

- Cyclomatic Complexity
- Maintainability Index

---

## Reports

- Save reports in PostgreSQL
- Report History
- View previous reports
- Report Summary
- Security Summary
- Complexity Summary

---

# 🛠 Tech Stack

## Backend

- FastAPI
- Python
- SQLAlchemy
- PostgreSQL
- JWT Authentication

---

## Frontend

- React.js
- React Router
- Axios
- HTML5
- CSS3
- JavaScript (ES6+)

---

## Static Analysis

- Pylint
- Bandit
- Radon

---

## AI

- OpenAI API

---

#  Project Structure

```text
AI-Code-Review-Assistant/

backend/
│
├── app/
│   ├── config.py
│   ├── database.py
│   ├── main.py
│   │
│   ├── models/
│   │   ├── user.py
│   │   ├── upload.py
│   │   └── analysis_report.py
│   │
│   ├── routes/
│   │   ├── auth.py
│   │   ├── upload.py
│   │   └── reports.py
│   │
│   ├── schemas/
│   ├── services/
│   │   ├── pylint_service.py
│   │   ├── bandit_service.py
│   │   └── radon_service.py
│   │
│   ├── utils/
│   └── uploads/
│
└── requirements.txt

frontend/
│
├── src/
│   ├── layouts/
│   ├── pages/
│   ├── routes/
│   ├── services/
│   ├── App.jsx
│   └── main.jsx
│
└── package.json
```

---

#  Database Tables

- users
- uploaded_files
- analysis_reports

---

#  API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/` | Welcome API |
| GET | `/health` | Health Check |
| POST | `/auth/register` | Register User |
| POST | `/auth/login` | User Login |
| GET | `/auth/me` | Current User |
| POST | `/upload/code` | Upload & Analyze Python File |
| GET | `/upload/history` | Upload History |
| GET | `/reports` | List Saved Reports |
| GET | `/reports/{report_id}` | Report Details |

---

# ⚙ Environment Variables

Create a `.env` file inside the backend directory.

```env
DATABASE_URL=postgresql://username:password@localhost/ai_code_review_db

SECRET_KEY=your_secret_key

ALGORITHM=HS256

ACCESS_TOKEN_EXPIRE_MINUTES=30

AI_PROVIDER=auto

HF_TOKEN=your_hugging_face_token_here

HUGGINGFACE_MODEL=Qwen/Qwen2.5-Coder-32B-Instruct:cheapest

HUGGINGFACE_BASE_URL=https://router.huggingface.co/v1

OPENAI_API_KEY=your_openai_api_key_here

OPENAI_MODEL=gpt-4.1-mini
```

`AI_PROVIDER=auto` prefers Hugging Face when `HF_TOKEN` is configured and
uses OpenAI as an optional fallback. Create the Hugging Face token with the
**Make calls to Inference Providers** permission.

---

# ▶ Running the Backend

```bash
cd backend

python3 -m venv venv

source venv/bin/activate

pip install -r requirements.txt

uvicorn app.main:app --reload
```

Backend:

```
http://127.0.0.1:8000
```

Swagger:

```
http://127.0.0.1:8000/docs
```

---

# ▶ Running the Frontend

```bash
cd frontend

npm install

npm run dev
```

Frontend:

```
http://localhost:5173
```

---

#  Static Analysis Workflow

```text
Upload Python File
        │
        ▼
Store File
        │
        ▼
Run Pylint
        │
        ▼
Run Bandit
        │
        ▼
Run Radon
        │
        ▼
Save Analysis Report
        │
        ▼
Display Report
```

---

#  Current Progress

##  Day 1

- Requirement Analysis
- FastAPI Project Setup
- Initial API
- Documentation

---

##  Day 2

- PostgreSQL Integration
- SQLAlchemy Models
- JWT Authentication
- User Registration
- User Login

---

##  Day 3

- React Frontend
- Login Page
- Register Page
- Dashboard
- Navigation

---

##  Day 4

- File Upload
- Upload History
- Backend–Frontend Integration

---

##  Day 5

- Pylint Integration
- Code Quality Report
- Interactive Report UI

---

##  Day 6

- Bandit Integration
- Radon Integration
- Combined Static Analysis
- Enhanced Upload Reports

---

##  Day 7

- Save Reports in PostgreSQL
- Report History APIs
- Reports Dashboard
- View Previous Reports
- Improved Report UI

---

##  Day 8

- OpenAI API Configuration
- AI Code Review Service
- AI Review Saved with Reports
- AI Review Display on Upload Page
- AI Review Display in Report History

---

##  Day 9

- AI Review Severity Levels
- Severity Summary Counts
- Critical, High, Medium, Low, and Info Labels
- Severity Findings on Upload Page
- Severity Findings in Report History

---

##  Day 10

- Automatic Documentation Generator
- Function Documentation Extraction
- Class Documentation Extraction
- Documentation Saved with Reports
- Documentation Display on Upload Page
- Documentation Display in Report History

---

##  Day 11

- Review History Search
- Report Filtering
- Report Sorting
- Report Count Summary
- Report Type Badges

---

##  Day 12

- Upload Validation
- Registration Validation
- Safer Filename Handling
- Improved Exception Handling
- Validation Test Cases

---

##  Day 13

- Professional application shell with responsive sidebar and top navigation
- Product-focused dashboard with live review statistics and quality overview
- Guided three-step code review workflow with clear analysis progress
- Searchable report library with polished empty, loading, and result states
- Consistent design system, iconography, spacing, and mobile layouts
- Improved login, registration, password reset, and profile experiences
- Protected workspace routes and clearer form feedback

---

##  Day 14

- Secure, time-limited password reset tokens
- Single-use reset behavior after a password change
- Generic recovery responses that prevent account discovery
- Safer production defaults and environment configuration
- Unique private filenames and automatic failed-upload cleanup
- Analysis process timeouts and protected error responses
- Security regression tests for authentication and uploads

---

#  Screenshots

## Dashboard

**Main dashboard** — Review activity, quality metrics, recent uploads, and workspace status at a glance.

![Main Dashboard](docs/screenshots/dashboard.webp)

**Dashboard analytics** — A closer view of review totals, analysis metrics, and recent activity.

![Dashboard Analytics](docs/screenshots/dashboard-analytics.webp)

## Code Review Workflow

**New code review** — Select a Python file and start the guided multi-stage analysis workflow.

![New Code Review](docs/screenshots/new-review.webp)

## Analysis Results

**Code quality findings** — Inspect the Pylint score, issue counts, and detailed code quality findings.

![Code Quality Results](docs/screenshots/code-quality.webp)

## Report Library

**Saved reports** — Search and organize prior reviews, then open summaries and export reports.

![Report Library](docs/screenshots/report-library.webp)

## Authentication

**Login** — Sign in to access the protected code review workspace.

![Login Page](docs/screenshots/login.webp)

**Registration** — Create an account to begin using the review assistant.

![Registration Page](docs/screenshots/register.webp)

---

#  Future Enhancements

- AI Code Suggestions
- Auto Code Fixes
- Review Download (PDF)
- Multi-language Support
- GitHub Repository Integration
- Docker Deployment
- CI/CD Pipeline

---

#  Developer

**Arjun Singh**

AI Code Review Assistant Internship Project

Built using **FastAPI**, **React**, **PostgreSQL**, **Pylint**, **Bandit**, and **Radon**.
