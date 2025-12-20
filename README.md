# Face Recognition Attendance (React frontend + Flask backend)

## What you get
- Flask backend (backend/) using `face_recognition` for embeddings, SQLite for storage.
- React frontend (frontend/) built with Vite; single-page, dark-mode toggle, circular camera preview, register & recognize, logs displayed in-page.

## Quick start - Backend
1. Go to `backend/`
2. Create virtual env and install requirements:
   ```
   python -m venv .venv
   source .venv/bin/activate  # or .venv\Scripts\activate on Windows
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
3. Run:
   ```
   python app.py
   ```
   Backend runs on `http://127.0.0.1:5000`

## Quick start - Frontend
1. Go to `frontend/`
2. Install dependencies & run dev server:
   ```
   npm install
   npm run dev
   ```
3. Open `http://localhost:5173` (Vite default). The frontend talks to the backend at `http://localhost:5000/api`.

## Notes & caveats
- `face_recognition` depends on `dlib`. On Windows, use prebuilt wheels or install build tools. On Linux/macOS ensure CMake and build deps are available.
- The recognition threshold may need tuning: modify `FACE_MATCH_THRESHOLD` in `backend/app.py`.
- This is a demo: add HTTPS and proper auth before any real deployment.

## Files
- backend/: Flask API
- frontend/: React (Vite) app
