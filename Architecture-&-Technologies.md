# 🛠 Architecture & Technologies

**Tech Stack**  
- Backend: Python (Flask)  
- Frontend: HTML, CSS, JavaScript  
- Database: SQLite (final version), JSON (initial)  
- Charts: Chart.js  
- Authentication: Flask-Login  
- DevOps: GitHub Actions, Docker, Vercel (frontend), Heroku (backend)

**Architecture Flow**  
1. User interacts via browser (form inputs)
2. Frontend sends data to Flask API
3. Flask stores data in SQLite based on logged-in user
4. Charts and balances rendered dynamically
5. CI/CD automates deployment

**Folder Structure**
```
/templates
/static
/app.py
/requirements.txt
/.github/workflows
```