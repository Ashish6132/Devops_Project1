# College Complaint Management System

A web-based College Complaint Management System
developed using Python Flask, SQLite, HTML,
CSS, JavaScript, Docker, and GitHub Actions.

## Project Overview

The College Complaint Management System helps
students register complaints and track their
resolution status online.

Administrators can view student complaints,
manage them, and update their status.

## Features

### Student Features
- Student registration
- Secure login and logout
- Student dashboard
- Submit complaints
- View complaint history
- Track complaint status

### Admin Features
- Admin authentication
- Admin dashboard
- View submitted complaints
- Filter complaints by status
- Update complaint status
- Monitor complaint statistics

## Technologies Used

| Component | Technology |
|-----------|------------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Database | SQLite |
| Testing | Pytest |
| Containerization | Docker |
| Version Control | Git, GitHub |
| CI Pipeline | GitHub Actions |

## System Architecture

The College Complaint Management System follows
a three-tier web application architecture.

```mermaid
flowchart TD
    S[Student]
    A[Admin]

    F[Frontend - HTML, CSS, JavaScript]
    B[Backend - Python Flask]
    D[(SQLite Database)]

    S --> F
    A --> F
    F -->|HTTP Requests| B
    B -->|SQL Queries| D
    D -->|Query Results| B
    B -->|HTML Responses| F

    subgraph DevOps
        G[GitHub Repository]
        CI[GitHub Actions CI]
        T[Pytest Automated Tests]
        DK[Docker Image Build]
    end

    G --> CI
    CI --> T
    T -->|Tests Pass| DK
```

### Architecture Components

**Frontend:** Provides student registration,
login, dashboards, complaint submission,
and complaint tracking interfaces.

**Backend:** Flask handles authentication,
complaint management, access control,
and status updates.

**Database:** SQLite stores student accounts,
password hashes, complaints, and statuses.

**Docker:** Packages the Flask application
into a container for consistent execution.

**GitHub Actions:** Runs automated tests
and verifies the Docker image build.
## Installation

### 1. Clone Repository

```bash
git clone https://github.com/Ashish6132/Devops_Project1.git
cd Devops_Project1/devops-portfolio
```

### 2. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Run Application

```bash
python app.py
```

Open:

http://127.0.0.1:5000

## Run with Docker

### Build Image

```bash
docker build -t college-complaint-system .
```

### Create Persistent Volume

```bash
docker volume create college-complaints-data
```

### Run Container

Set a strong SECRET_KEY in your environment.

```bash
docker run -d \
  --name college-complaint-app \
  -p 127.0.0.1:5000:5000 \
  -e DATABASE_PATH=/app/data/complaints.db \
  -e SECRET_KEY="$SECRET_KEY" \
  -v college-complaints-data:/app/data \
  college-complaint-system
```

The example above uses a Bash environment variable.
For PowerShell, use $env:SECRET_KEY instead.

## Automated Testing

Run:

```bash
python -m pytest test/test_app.py -v
```

The project currently includes 13 automated
tests covering authentication, dashboard access,
complaint submission, status updates, and logout.

## GitHub Actions CI

The CI pipeline runs when code is pushed
or a pull request is opened against main.

Pipeline stages:

1. Checkout repository
2. Setup Python
3. Install dependencies
4. Run automated tests
5. Build Docker image
6. Perform application smoke test

## Complaint Workflow

1. Student registers and logs in.
2. Student submits a complaint.
3. Complaint is saved in SQLite.
4. Admin views the complaint.
5. Admin updates complaint status.
6. Student tracks the updated status.

## Complaint Status

- Pending
- In Progress
- Resolved

## Security Notes

- Passwords are stored as hashes.
- Student and admin routes are protected.
- SQL queries use parameterized statements.
- Database and secret files should not be committed.
- Additional security hardening is required
  before public production deployment.

## Future Improvements

- Email notifications
- Complaint priority management
- File attachments
- Advanced search and filtering
- Cloud deployment
- Analytics dashboard

## Project Author

Ashish Rai

## Project Status

Frontend: Working
Backend: Working
Database: Working
Automated Tests: 13 passed locally
Docker: Tested locally
GitHub Actions: Workflow completed successfully
Cloud Deployment: Pending
```