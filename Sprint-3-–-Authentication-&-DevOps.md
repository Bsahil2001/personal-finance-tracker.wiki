#  Sprint 3 – Authentication & DevOps

**Duration:** April 8 – April 14, 2025  
**Sprint Goal:**  Implement secure login functionality using Flask-Login, migrate from JSON to SQLite for persistent data storage, and integrate GitHub Actions for CI/CD automation with Docker support.

---

##  Objectives
- Add user login and registration functionality
- Ensure each user sees only their data
- Migrate storage from JSON to SQLite
- Dockerize backend with Dockerfile and Compose
- Set up GitHub Actions for CI/CD (auto test + deploy)
- Finalize deployment to Heroku (backend) and Vercel (frontend)
- Document DevOps setup and prepare final reports

---

##  Task Breakdown

| Task | Assignee | Notes |
|------|----------|-------|
| Implement Flask-Login | Sahil Bhatia | Session management and protection |
| SQLite integration | Sahil Bhatia | User-specific transactions |
| Docker setup | Karan Golwala | Backend Dockerfile and Compose |
| GitHub Actions config | Karan Golwala | YAML script for CI/CD |
| Deployment testing | Karan Golwala | Validate deploy on Heroku and Vercel |
| Login flow testing | Nishit Rathod | Check invalid, missing sessions |
| Sprint 3 retrospective | Manjeet Singh | Wrap-up and presentation prep |

---

##  Definition of Ready (DoR)
- DB schema defined for SQLite
- Auth flow storyboarded
- DevOps plan approved
- Test credentials created

---

##  Definition of Done (DoD)
- Users can register and log in securely
- SQLite stores data per user
- Docker build works locally
- GitHub Actions deploys to cloud on push
- Final retrospective completed and all tasks reviewed