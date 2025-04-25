# **Sprint 1 – MVP**

**Duration:** March 25 – March 31, 2025  
**Sprint Goal:** 
Build a functional MVP of Personal Financial Tracker where users can add income/expense transactions and view them in real-time. Data will be stored using a local JSON file.

---

##  Objectives
- Create a form for adding transactions (Frontend)
- Design and implement backend API using Flask (POST and GET)
- Display transactions dynamically in the frontend
- Calculate total income, expenses, and balance in real-time
- Validate inputs and show meaningful error messages
- Set up and test API using Postman
- Begin unit testing using PyTest

---

##  Task Breakdown

| Task | Assignee | Notes |
|------|----------|-------|
| Build transaction form | Daxkumar Patel | Use HTML, CSS, JS |
| Create Flask API | Sahil Bhatia | POST and GET support |
| Display transaction table | Daxkumar Patel | Connected via JS Fetch |
| Test API with Postman | Nishit Rathod | Validate response and edge cases |
| Write basic PyTest cases | Nishit Rathod | For backend route testing |
| Sprint retrospective | Manjeet Singh | Facilitate feedback discussion |

---

##  Definition of Ready (DoR)
- User stories written and pointed
- Dependencies discussed
- JSON schema designed
- Local Flask setup validated
- Postman test cases outlined

---

##  Definition of Done (DoD)
- User can submit a transaction via form
- Data gets stored in `transactions.json`
- Transactions appear in list below the form
- Total income/expense shown in colored boxes
- Backend passes all defined PyTest cases
- Team retrospective completed and documented