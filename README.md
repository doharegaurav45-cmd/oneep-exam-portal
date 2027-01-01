
# ONEEP — Online National Entrance Examination Portal

A self-contained, web-based Computer-Based Test (CBT) simulation built for **CD16002: Software Engineering** (MCA Semester II, 2026–2027) at NIT Warangal.

- **Live Demo URL:** `https://<your-deployed-url-here>`
- **SRS Baseline:** `ONEEP-SRS-1.0`
- **Scope:** Category A (Mandatory) CBT features; 3 sections (Aptitude, English, Computer Fundamentals), 30 MCQs, 120-minute authoritative server timer, `+4 / -1 / 0` marking scheme.

---

## Team Roles

| Role | Name | GitHub Handle |
| :--- | :--- | :--- |
| Software Architect / Lead | Jayant | `@jayant20mishra` |
| Frontend Developer | Dinesh Meena | `@DineshMeena-Mungda` |
| Backend Developer | Jaivik | `@Jaivik989` |
| DevOps Engineer | Gaurav Dohare | `@doharegaurav45-cmd` |
| Software Tester | Hari Deepika | `@` |

---

## Repository Structure

- `/frontend` — Candidate & Admin web interface (desktop viewport `>= 1024x768`)
- `/backend` — REST API, RBAC session guards, UTC timer, atomic submission & scoring
- `/seed` — Structured question bank (`>= 30` MCQs) and account seeding script
- `/docs` — HLD, LLD, UML/Deployment diagrams, Test Plan, and Execution Report

---

## Tech Stack

- **Frontend:** `<e.g., React / HTML-CSS-JS>`
- **Backend:** `<e.g., Node.js + Express / Python + Flask>`
- **Database / Storage:** `<e.g., PostgreSQL / MongoDB / SQLite>`
- **Hosting:** `<e.g., Vercel (FE) + Render (BE)>`

---

## Local Setup & Run Instructions

### Prerequisites
- `<e.g., Node.js v20+ / Python 3.11+>`
- Git
- `<Database, if applicable>`

### 1. Clone the Repository
```bash
git clone [https://github.com/doharegaurav45-cmd/oneep-exam-portal.git](https://github.com/doharegaurav45-cmd/oneep-exam-portal.git)
cd oneep-exam-portal
