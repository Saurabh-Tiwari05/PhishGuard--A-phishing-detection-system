@'
# ZeroPhish

### Multimodal AI-Based Phishing and Zero-Day Phishing Detection System

ZeroPhish is a multimodal phishing detection system designed to identify known and previously unseen phishing websites by analysing URLs, domain infrastructure, website content, HTML/DOM structure, and visual brand impersonation.

## Project Objectives

- Detect phishing URLs using machine learning and deep learning.
- Analyse domain and hosting infrastructure.
- Inspect website HTML, DOM, forms, redirects, and suspicious behaviour.
- Detect visual impersonation of legitimate brands.
- Combine multiple detection branches using a risk-fusion architecture.
- Provide explainable detection results and supporting evidence.
- Evaluate generalisation against unseen domains and zero-day phishing samples.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Main Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL 18 |
| ORM | Prisma 6 |
| ML and Data Processing | Python |
| Browser Automation | Playwright |
| HTML Analysis | BeautifulSoup |
| Browser Isolation | Docker |
| Version Control | Git and GitHub |

## System Architecture

```text
React Frontend
      |
      v
Node.js + Express Backend
      |
      +----------------------+
      |          |           |
      v          v           v
 URL Analysis  Domain     Website Analysis
               Analysis   and Risk Evidence
      |          |           |
      +----------+-----------+
                 |
                 v
          Risk Fusion Engine
                 |
          +------+------+
          |             |
          v             v
      PostgreSQL    Scan Results

Development Setup
1. Clone the repository
git clone YOUR_REPOSITORY_URL
cd ZeroPhish


2. Frontend setup
cd frontend
npm install
npm run dev


3. Backend setup
cd backend
npm install


Create your local .env using the configuration in backend/.env.example. Set your own PostgreSQL credentials.
4. Python environment
From the project root:
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt


5. Database
PostgreSQL must be running. Prisma will manage the database schema and migrations through the backend.

Database migration instructions will be documented as the schema is implemented.
Team Development Guidelines
- main contains stable project versions.
- develop is the integration branch.
- Every member works on a separate feature branch.
- Never push directly to main or develop.
- Use Pull Requests to merge completed work into develop.
- Test changes before requesting a merge.
- Never commit .env files, credentials, datasets, or generated model binaries.
- Discuss shared API contracts before changing them.
Security Considerations
- Suspicious websites must be analysed in an isolated environment.
- Protect against SSRF and access to private or internal network addresses.
- Apply network restrictions, timeouts, and resource limits to browser workers.
- Validate and sanitise all user inputs.
- Never store credentials or secrets in source control.
Project Status
Currently in the initial development and architecture setup phase.

More documentation, model details, datasets, API specifications, and evaluation results will be added as development progresses.
Contributors
ZeroPhish Development Team
'@ | Set-Content -Path .\README.md -Encoding utf8

This README is our initial project documentation. We'll expand it with research papers, datasets, model architecture, API documentation, and evaluation results as those modules are implemented.

## 6. Verify everything before Git commit

Run these commands from `ZeroPhish` root:

```powershell
Get-ChildItem -Force |
Select-Object Name, Mode, Length