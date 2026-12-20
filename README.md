# AI Resume Analyzer and Smart Job Recommendation System

Final Year Project — Muhammad Waleed (S23BINFT1M01100), The Islamia University of Bahawalpur.
Supervisor: Prof. Dr. Dost Muhammad Khan.

## Technologies
- **Node.js** backend — `index.js` (Express)
- **HTML, CSS, JavaScript** frontend — `public/`
- **JSON** data — `data/` (skills, jobs, knowledge, users, alerts, notifications, sessions)
- Chrome extension (Manifest V3 side panel) — `extension/`

## Run
```
npm install
npm start
```
Open http://localhost:3000

Optional: put `GROQ_API_KEY=...` in a `.env` file for AI Assistant answers.
Without a key, the built-in trained local engine answers.

## Structure
- `index.js` — backend API (parse, analyze, assistant, recommend, alerts, register/login)
- `public/` — Home, About, Assistant, CV Check, Extension, Login pages
- `data/` — all JSON data
- `extension/` — Chrome side-panel extension (also downloadable from the Extension page)
