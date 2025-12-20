Face Recognition Attendance System

React frontend + Flask backend.A web-based attendance system using face recognition. Users can register their faces and mark attendance automatically.

Features:-
Face Recognition using face_recognition and dlib.
Backend: Flask API with SQLite storage.
Frontend: React (Vite) SPA with:
Dark mode toggle
Circular camera preview
Register & recognize faces
Display logs in-page

Tech Stack:-
Frontend: React, Vite, JavaScript, CSS
Backend: Flask, Python, SQLite
Face Recognition: face_recognition library, dlib
Other: npm, pip

Project Structure:-
Face-Recognition-Attendance-System/
│
├─ backend/        
├─ frontend/       
├─ README.md
├─ LICENSE
└─ .gitignore

1. Backend Setup
cd backend
python -m venv .venv
# Activate virtual environment
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python app.py
Backend runs on: http://127.0.0.1:5000

2. Frontend Setup
 cd frontend
npm install
npm run dev
Frontend runs on: http://localhost:5173
Connects to backend API at: http://127.0.0.1:5000/api

Notes & Caveats
Face Recognition: face_recognition depends on dlib.
Windows: Use prebuilt wheels or install Visual Studio Build Tools.
Linux/macOS: Make sure CMake and build dependencies are installed.
Threshold Tuning: Modify FACE_MATCH_THRESHOLD in backend/app.py to adjust recognition sensitivity.
Security: This is a demo; add HTTPS and authentication before production use.



   



