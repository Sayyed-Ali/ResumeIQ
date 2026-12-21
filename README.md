# ResumeIQ — ATS Resume Scorer

ResumeIQ helps job seekers review how well their resume aligns with a job description. It analyzes resume content, calculates an ATS-style score, highlights strengths and gaps, and provides actionable suggestions.

**Live frontend:** [resumeiq2026.streamlit.app](https://resumeiq2026.streamlit.app/)

> **Deployment note:** The Streamlit frontend is live, but the backend is not currently hosted. Features that require the backend API are therefore unavailable on the public site.

## Features

- Upload resumes in PDF, DOC, or DOCX format.
- Analyze a resume on its own or compare it with a job description.
- View an overall score and category-level feedback.
- Review extracted skills, strengths, gaps, and improvement suggestions.
- Generate a downloadable PDF report.
- Sign in and revisit saved analyses.
- Use email/password authentication and Google OAuth through Supabase.

## Technology

| Area | Technologies |
| --- | --- |
| Frontend | Streamlit |
| Backend API | FastAPI, Uvicorn |
| Resume and document parsing | spaCy, pdfplumber, PyPDF2, python-docx |
| Semantic similarity | Sentence Transformers, `all-MiniLM-L6-v2` |
| Language processing | spaCy, `en_core_web_md` |
| LLM suggestions | Groq API |
| Authentication and database | Supabase |
| PDF reports | WeasyPrint, Jinja2 |

## Repository layout

```text
.
├── backend/              FastAPI app, API routes, scoring and report services
├── frontend/             Streamlit app, views, components and styles
├── jupyter notebooks/    Research and model experiments
├── ml model/             ML artifacts, if included in the repository
├── requirements.txt      Python dependencies
└── .env.example          Environment variable template, if included
```

## Run locally

### 1. Clone the repository and create a virtual environment

```bash
git clone <repository-url>
cd <repository-directory>

python -m venv venv
source venv/bin/activate
```

### 2. Install Python dependencies and the spaCy model

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_md
```

### 3. Install system libraries for PDF generation
WeasyPrint requires operating-system libraries in addition to its Python package.

Debian/Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y \
  libcairo2 \
  libpango-1.0-0 \
  libpangoft2-1.0-0 \
  libffi-dev
```

Fedora:

```bash
sudo dnf install -y cairo pango gdk-pixbuf2 libffi
```

macOS:

```bash
brew install glib pango cairo gdk-pixbuf libffi
```

### 4. Configure environment variables
Create a local .env file from the example, if the repository includes one:

```bash
cp .env.example .env
```

Add the values required by the backend, for example:

```bash
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_service_role_key
SUPABASE_ANON_KEY=your_supabase_anon_key
```
Use the actual variable names documented in .env.example and the backend configuration. Keep secret values private.

The Streamlit frontend uses its own configuration file:

```bash
frontend/.streamlit/secrets.toml
```

Configure the frontend’s backend API URL there, using the key expected by frontend/services/api_client.py.

### 5. Start the backend
From the repository root, run:

```bash
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

The local API will be available at http://localhost:8000.

### 6. Start the frontend
Open a second terminal, activate the same virtual environment, and run:

```bash
streamlit run frontend/streamlit_app.py
```

The frontend will be available at http://localhost:8501.


## Backend deployment status
The frontend is deployed on Streamlit Community Cloud. The backend is not currently deployed.

Deployment was attempted on Render. Its native Python build environment rejected apt-get because the package-list directory was read-only, preventing installation of the Linux libraries required by WeasyPrint. A Docker-based Render build installed the dependencies and models, but the backend then exceeded the free instance’s 512 MB RAM limit while loading spaCy and Sentence Transformers.

Hugging Face Spaces was also considered, but Docker Spaces are marked as paid for personal accounts in the current Space creation flow. The project is therefore kept on GitHub without a hosted backend for now.


## Security
- Never commit .env or secrets.toml.
- Keep service-role keys and API keys out of frontend code and public repositories.
- Use .env.example only for variable names and placeholder values.
- Rotate any secret that may have been exposed.

## License
No license is specified yet. Unless a license is added, the repository is not automatically open for reuse.