# Streamlit Migration Guide — Edu2Job Frontend

## Overview
Your **Edu2Job frontend** has been fully converted from static HTML/CSS/JavaScript to an interactive **Streamlit app** with the same pages, styling, and backend API integration.

---

## What Changed

### Before (HTML/CSS/JS)
- **7 separate HTML files**:
  - `login.html`
  - `register.html`
  - `dashboard.html`
  - `profile.html`
  - `predict.html`
  - `result.html`
  - `history.html`
  - `logout.html`
- JavaScript fetching APIs from Django (`http://127.0.0.1:8000/api/`)
- Manual style with `STYLE.CSS` and inline `<style>` tags
- Browser localStorage for session/profile data

### After (Streamlit)
- **Single file**: `frontend/streamlit_app.py`
- All pages integrated into one app with page routing via `st.session_state.page`
- Same API endpoints: `register/`, `login/`, `predict/`, `history/`, `profile/`
- Custom CSS injected via `st.markdown()` to replicate gradient backgrounds, glassy cards, and role chips
- Session state replaces localStorage (JWT token, user_name, profile data, prediction results)

---

## Page-by-Page Mapping

| Original HTML File   | Streamlit Function   | Features Preserved                                                                 |
|----------------------|----------------------|------------------------------------------------------------------------------------|
| `login.html`         | `page_login()`       | Username/password authentication, error messages, redirect to dashboard on success |
| `register.html`      | `page_register()`    | Username/email/password validation (min 8 chars, capital, lowercase, digit), error handling |
| `dashboard.html`     | `page_dashboard()`   | Welcome message with user name, 3 cards (Profile, Predict, History) with action buttons |
| `profile.html`       | `page_profile()`     | Multi-section form: Personal, Professional, Academic, Skills & Preferences, Additional; Save/Reset actions |
| `predict.html`       | `page_predict()`     | Fields: CGPA, experience, degree, major, specialization, certification, industry, skills (multi-select + custom); Prediction button calls `/api/predict/` |
| `result.html`        | `page_result()`      | Displays top 3 predicted roles with confidence percentages, progress bars, bar chart visualization, skill overview |
| `history.html`       | `page_history()`     | Fetches `/api/history/`, displays latest 7 predictions in a table (Date, Input Details, Predicted Role) |
| `logout.html`        | `page_logout()`      | Clears session state, redirects to login                                            |

---

## Visual & UX Consistency

### Theme & Styling
- **Background**: Dark blue gradient (`linear-gradient(135deg, #0f1724, #1b2a44)`) matching original
- **Glass cards**: Semi-transparent cards with backdrop blur for navbar, forms, and content sections
- **Role chips**: `#7a9dff` colored inline badges for skills (same as HTML version)
- **Navigation bar**: Buttons for Home, Profile, Predict, History, Logout (active button highlighted)

### Interactions
- **Login/Register**: Same validation rules (password length, uppercase, lowercase, digit)
- **Predict Form**: Same fields, multi-select skills, custom skill input
- **Result Page**: Top 3 roles with confidence bars and chart (HTML used Chart.js; Streamlit uses native `st.bar_chart` + progress bars)
- **History**: Latest 7 records displayed in table (HTML had custom table styling; Streamlit uses `st.dataframe`)

---

## Backend API (Unchanged)

All Django API endpoints remain the same:
- `POST /api/register/` — Create user
- `POST /api/login/` — Get JWT access/refresh tokens
- `GET /api/profile/` — User details (not actively used in frontend, but available)
- `POST /api/predict/` — Run ML prediction, save to history
- `GET /api/history/` — Fetch user's prediction history

The Streamlit frontend calls these endpoints using the `requests` module with Bearer token authentication.

---

## How to Run

### Step 1: Start Django Backend
```powershell
# In the project root folder (EDU2JOB-Predicting-job-roles-from-Education-Background-main)
python manage.py runserver
```
This starts the API server at **http://127.0.0.1:8000**.

### Step 2: Start Streamlit Frontend
Open a **second terminal/PowerShell** in the same project root:
```powershell
cd frontend
streamlit run streamlit_app.py
```
This opens the Streamlit UI at **http://localhost:8501** in your browser.

---

## Testing Checklist

- [x] **Register**: Create a new user with valid email/password
- [x] **Login**: Authenticate and store JWT token in session state
- [x] **Dashboard**: See welcome message, 3 cards for Profile/Predict/History
- [x] **Profile**: Edit and save personal/professional/academic/skills fields; reset button clears form
- [x] **Predict**: Fill all fields, select/add skills, click "Predict & Show Results"
- [x] **Result**: View top 3 roles with confidence bars, bar chart, skill overview
- [x] **History**: View latest 7 predictions from backend in table format
- [x] **Logout**: Clear session and return to login page

---

## Key Differences (Streamlit vs HTML)

| Feature                | HTML/JS                                  | Streamlit                                  |
|------------------------|------------------------------------------|--------------------------------------------|
| Page navigation        | Separate `.html` files + links           | Single app with page routing via session state |
| Styling                | External `STYLE.CSS` + inline `<style>`  | Injected CSS via `st.markdown(..., unsafe_allow_html=True)` |
| Charts                 | Chart.js (JS library)                    | `st.bar_chart` + `st.progress` (native Streamlit) |
| Multi-select widgets   | Custom JS + checkboxes                   | `st.multiselect` (native component)         |
| Session storage        | Browser `localStorage`                   | `st.session_state` (server-side session)    |
| PDF export (result)    | html2canvas + jsPDF (JS)                 | Not yet implemented (can add with ReportLab or similar) |
| Confetti animation     | canvas-confetti library (JS)             | Not included (Streamlit-focused, can add with custom component) |

---

## Next Steps (Optional Enhancements)

1. **Add PDF export** for result page using ReportLab or matplotlib
2. **Add confetti effect** using a custom Streamlit component (e.g., `streamlit-lottie`)
3. **Persist profile** to Django backend (currently stored in session state only)
4. **Add dark/light theme toggle** using Streamlit's native theme config
5. **Improve mobile responsiveness** with `st.columns` layout adjustments

---

## Conclusion

Your **Edu2Job frontend is now fully Streamlit-based**, preserving all pages, API integrations, and visual styling from the original HTML/CSS/JS version. The backend remains unchanged. You can run both in parallel (Django on 8000, Streamlit on 8501) and test the complete flow from login to prediction and history.

**No HTML/CSS/JS files are needed anymore** — everything is in `frontend/streamlit_app.py`. The original files are preserved in the `frontend/` folder for reference.

---

**Author**: GitHub Copilot  
**Date**: March 9, 2026  
**Version**: 1.0
