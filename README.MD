# Edu2Job - Django + RandomForest Job Role Predictor

## Overview
This project trains a RandomForest model on your JobRole dataset and serves predictions via Django REST API with JWT auth. Frontend is **Streamlit** (replicating the same UI/flow as the original HTML/CSS/JS frontend).

## Dataset
Uploaded dataset path: `/mnt/data/JobRole.xlsx`
(if running locally on Windows, copy `JobRole.xlsx` into project root or change `DATA_PATH` in `train_pipeline.py`)

## Steps to reproduce

1. Create and activate virtualenv:
   - Windows (PowerShell):
     ```
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     pip install -r requirements.txt
     ```
   - Linux/Mac:
     ```
     python3 -m venv venv
     source venv/bin/activate
     pip install -r requirements.txt
     ```

2. Train pipeline & generate artifacts:   ```
   python train_pipeline.py
   ```
   This creates `artifacts/pipeline.pkl`, `artifacts/label_encoder.pkl`, and a preview report.

3. Apply Django database migrations:
   ```
   python manage.py makemigrations
   python manage.py migrate
   ```

4. (Optional) Create a superuser for Django admin:
   ```
   python manage.py createsuperuser
   ```

5. Start Django backend on **http://127.0.0.1:8000**:
   ```
   python manage.py runserver
   ```

6. In a **second terminal** (or PowerShell), start the Streamlit frontend:
   ```
   cd frontend
   streamlit run streamlit_app.py
   ```
   The Streamlit app will open in your browser (typically **http://localhost:8501**).

## Usage

1. **Register** a new account using the Streamlit UI (Register page).
2. **Login** with your credentials (Login page).
3. **Dashboard** displays links to Profile, Predict, and History.
4. **Profile** allows editing personal, professional, academic, skills, and additional info (stored in browser session state).
5. **Predict** page: fill in CGPA, experience, degree, skills, etc., then click "Predict & Show Results" to get top 3 recommended job roles with confidence percentages.
6. **Result** page: displays the prediction result with:
   - Top 3 roles and confidence bars
   - Bar chart comparison
   - Skill overview
7. **History** page: shows the latest 7 predictions from the backend.
8. **Logout** clears session and returns you to the login page.

## Project Structure