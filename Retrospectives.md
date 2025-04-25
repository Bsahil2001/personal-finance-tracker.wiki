# 🔁 Sprint Retrospectives

---

## 📅 Sprint 1 – MVP (March 25 – March 31, 2025)

### ✅ What Went Well
- Basic frontend form and backend API connection completed on time.
- JSON storage setup worked smoothly for the MVP.
- Daily standups helped catch small bugs early.
- Postman testing found critical backend field validation issues before final testing.

### ⚠️ Challenges Faced
- Coordination between frontend and backend was slightly delayed.
- Postman setup and sharing collections were delayed.

### 💡 Improvements Suggested
- Set stricter mid-sprint demo deadlines to sync backend and frontend earlier.
- Assign a mini-review checkpoint mid-week.

---

## 📅 Sprint 2 – UI Enhancements & Features (April 1 – April 7, 2025)

### ✅ What Went Well
- Successful integration of Chart.js for expenses visualization.
- Filter by income/expense was implemented effectively with clear UI.
- Manual frontend testing helped catch UI glitches early.
- CSS responsiveness improved the mobile view significantly.
- Retrospective feedback from Sprint 1 was considered in planning.

### ⚠️ Challenges Faced
- Dynamic updates in Chart.js needed multiple rework iterations.
- Sorting transactions correctly by date required backend changes.
- Initial Chart.js integration caused frontend conflicts.

### 💡 Improvements Suggested
- Plan more time for integrating third-party libraries like Chart.js.
- Backend & frontend sync meeting should be held after major UI features are merged.
- Begin writing unit tests for frontend JS functions (for future quality).

---

## 📅 Sprint 3 – Authentication & DevOps (April 8 – April 14, 2025)

### ✅ What Went Well
- Successful implementation of Flask-Login with session management.
- SQLite integration made the app more scalable and production-ready.
- GitHub Actions CI/CD automation worked correctly on push events.
- Dockerfile was correctly built and tested for local environments.
- Final deployments to Heroku (backend) and Vercel (frontend) were done with minor issues.
- Retrospectives were conducted consistently each sprint.

### ⚠️ Challenges Faced
- Flask-Login required more debugging due to session persistence issues.
- Dockerizing the app with SQLite initially caused permission errors.
- CI/CD test failures on GitHub Actions due to missing environment variables.

### 💡 Improvements Suggested
- Start backend authentication modules earlier to allow more testing time.
- Maintain `.env.example` files for easy environment replication during deployment.
- Automate test coverage reporting in CI pipeline for future projects.
- Create pre-deployment checklists for Heroku/Vercel to catch missing configs early.

---

## 🌟 Overall Team Reflection
- Communication improved significantly after Sprint 1.
- Retrospective actions were implemented sprint-to-sprint (real improvement!).
- Agile Scrum approach helped break down complex goals into manageable tasks.
- TDD mindset became stronger by Sprint 3, improving code quality.

---

✅ **Action Points for Future Projects:**
- Always plan mid-sprint demo checkpoints.
- Integrate frontend/backend early to avoid last-minute sync issues.
- Automate everything (tests, deploys, config checks) to reduce human error.
- Start documenting setup steps for smoother DevOps handoffs.

---

### 🚀 Final Note
The iterative Agile development model greatly helped evolve Personal Financial Tracker from a simple form app into a fully deployed cloud-based financial tracker. Each sprint improved the product, the process, and the team collaboration significantly.