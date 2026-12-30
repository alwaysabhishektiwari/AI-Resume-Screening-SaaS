# AI Recruitment Intelligence Platform 🚀

An AI-powered recruitment platform designed to streamline the hiring process through intelligent resume screening, candidate-job matching, technical assessments, and AI-driven interviews.

The project is evolving from an **AI Resume Screening SaaS** into a complete recruitment intelligence platform with dedicated portals for recruiters and candidates.

---

## 🎯 Project Overview

Traditional recruitment involves manually reviewing hundreds of resumes, evaluating candidate skills, conducting assessments, and coordinating interviews.

This platform aims to simplify that process using **Generative AI, Machine Learning, Retrieval-Augmented Generation (RAG), and Agentic AI workflows**.

Recruiters will be able to publish job openings, discover suitable candidates, evaluate applications, and manage hiring decisions from a centralized dashboard.

Candidates will be able to create profiles, upload resumes, apply for jobs, complete assessments, and track their application progress.

## ✨ Key Features

### 1. AI Resume Screening
- Upload resumes in PDF format.
- Extract relevant information and technical skills.
- Analyze job descriptions using AI.
- Identify matched and missing skills.
- Calculate a resume-to-job match percentage.
- Generate a candidate fit assessment.

### 2. Recruiter Portal — Planned
- Recruiter registration and authentication.
- Company profile management.
- Create, update, and manage job vacancies.
- View applicants for each job.
- Review AI-generated candidate rankings.
- Access resume evidence and screening reports.
- Shortlist candidates and send assessment invitations.
- Manage the recruitment pipeline.

### 3. Candidate Portal — Planned
- Candidate registration and login.
- Create and manage candidate profiles.
- Upload and update resumes.
- Browse available job opportunities.
- Apply for suitable positions.
- Track application status.
- Receive assessment and interview invitations.

### 4. AI-Powered Candidate Matching — Planned
- Job description analysis.
- Resume skill extraction.
- Semantic similarity matching.
- Skill-gap identification.
- Evidence-based candidate ranking.
- RAG-powered retrieval of relevant candidate information.

### 5. Technical Assessment System — Planned
- Multiple-choice questions (MCQs).
- Programming and coding assessments.
- SQL and technical questions.
- Timed assessment sessions.
- Automated evaluation and reporting.

### 6. AI Voice Interview — Planned
- AI-generated interview questions.
- Voice-based candidate responses.
- Speech-to-text processing.
- AI-assisted answer evaluation.
- Interview transcripts and evaluation reports.

### 7. Recruitment Intelligence Reports — Planned
- Candidate comparison.
- Skill-gap analysis.
- Assessment performance reports.
- Interview evaluation summaries.
- Recruiter-controlled final hiring decisions.

---

## 🧠 AI Architecture

The platform is planned around modular AI agents orchestrated through **LangGraph**.

| AI Component | Responsibility |
|---|---|
| Resume Parsing Agent | Extract structured information from resumes |
| Job Description Agent | Identify required skills and qualifications |
| RAG Agent | Retrieve relevant candidate and job information |
| Candidate Matching Agent | Calculate job-requirement alignment |
| Assessment Agent | Support technical assessment workflows |
| Voice Interview Agent | Manage voice-based interview interactions |
| Evaluation Agent | Evaluate responses against defined rubrics |
| Report Agent | Generate structured recruitment reports |

These components are designed as coordinated workflow nodes rather than necessarily independent AI services.

## 🛠️ Technology Stack

### Frontend
- React.js
- TypeScript
- Vite
- HTML5
- CSS3

### Backend
- Python
- FastAPI
- REST APIs
- Pydantic

### Database & Storage
- PostgreSQL
- pgvector
- Vector embeddings
- Resume document storage

### AI & Machine Learning
- Generative AI
- Groq API
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- LangGraph
- Semantic Search
- Prompt Engineering

### Development & Deployment
- Git
- GitHub
- Docker
- Environment-based configuration

---

## 🏗️ Project Architecture

The target architecture is organized into frontend, backend, and AI-engine modules.

```text
AI-Recruitment-Platform/
│
├── client/
│   └── src/
│       ├── recruiter/
│       ├── candidate/
│       ├── components/
│       ├── pages/
│       └── services/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── middleware/
│   │   ├── database/
│   │   └── core/
│   │
│   └── requirements.txt
│
├── ai_engine/
│   ├── agents/
│   ├── rag/
│   ├── embeddings/
│   ├── interview/
│   ├── assessment/
│   └── evaluation/
│
├── .gitignore
├── README.md
└── .env.example
```

*This represents the planned architecture. The existing Express backend is being migrated to FastAPI incrementally.*

---

## 🔄 Development Status

The project is under active development.

| Module | Status |
|---|---|
| Resume PDF upload | Existing functionality |
| Resume text extraction | Existing functionality |
| AI-based skill extraction | Existing functionality |
| Job description skill extraction | Existing functionality |
| Matched and missing skills | Existing functionality |
| Resume match percentage | Existing functionality |
| FastAPI backend migration | In progress |
| Recruiter authentication and dashboard | Planned |
| Candidate authentication and dashboard | Planned |
| Job management and applications | Planned |
| RAG-based candidate matching | Planned |
| MCQ and coding assessments | Planned |
| AI voice interviews | Planned |
| Recruitment analytics and reports | Planned |

---

## ⚙️ Getting Started

### Prerequisites

Install the following tools:

- Python 3.10+
- Node.js
- npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/alwaysabhishektiwari/AI-Resume-Screening-SaaS.git
```

```bash
cd AI-Resume-Screening-SaaS
```

### 2. Configure Environment Variables

Create a `.env` file in the backend directory.

Example:

```env
DATABASE_URL=your_postgresql_connection_string

GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=your_groq_model
```

Never upload your real API keys, database credentials, or `.env` file to GitHub.

### 3. Set Up the FastAPI Backend

After the FastAPI backend structure is available:

```bash
cd backend
```

```bash
pip install -r requirements.txt
```

Start the development server:

```bash
uvicorn app.main:app --reload --port 8000
```

FastAPI documentation:

```text
http://localhost:8000/docs
```

### 4. Set Up the Frontend

```bash
cd client
```

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

*The FastAPI setup commands apply to the migrated backend. Until the migration is complete, use the existing backend's configured startup process.*

---

## 🔐 Security & Responsible AI

The platform is being designed with the following principles:

- Secure authentication and authorization.
- Company-level data isolation.
- Protected API credentials and environment variables.
- Secure resume document handling.
- Controlled access to candidate information.
- AI-assisted evaluation with human oversight.
- Transparent use of AI during candidate assessments and interviews.

**Important:** AI-generated match scores indicate alignment with job requirements. They are not a definitive measure of a candidate's ability or a substitute for human hiring decisions.

---

## 🚀 Future Enhancements

- Advanced Agentic AI recruitment workflows.
- Hybrid search using PostgreSQL and pgvector.
- Improved semantic resume matching.
- Automated technical assessment generation.
- Secure coding evaluation integration.
- Real-time voice interview experiences.
- Advanced recruiter analytics.
- Scalable background processing.
- Automated testing and CI/CD deployment.

---

## 👨‍💻 Author

**Abhishek Tiwari**

AI Engineer | Backend Developer | Software Development

[GitHub](https://github.com/alwaysabhishektiwari)

[LinkedIn](https://www.linkedin.com/in/abhishek-tiwari-4948a2335/)

---

## ⭐ Support

If you find this project interesting, consider giving the repository a ⭐ on GitHub.

Contributions, suggestions, and feedback are welcome!
