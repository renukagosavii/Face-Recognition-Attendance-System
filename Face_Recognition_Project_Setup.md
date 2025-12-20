# 🧠 Face Recognition Using AI – Windows Setup Guide

## 📁 Project Structure

```
face-recognition-attendance/
│── backend/          # Flask API with AI model + database
│   ├── app.py
│   ├── requirements.txt
│   └── database.db
│
│── frontend/         # React dashboard (single page UI)
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
└── README.md         # Setup guide
```

---

## ⚙️ System Requirements

* **Windows 10 / 11 (64-bit)**
* **Python 3.8 – 3.11**
* **Node.js 16+ & npm**
* **Camera / webcam enabled**
* **Administrator access (required for venv permissions)**

---

## 🧰 Prerequisite Installations (Windows)

### 1. Install **Python**

* Download from: [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)
* During installation:

  * ✅ Check **“Add Python to PATH”**
  * ✅ Enable **pip**
  * ✅ Enable **venv**

---

### 2. Install **CMake** (manually)

DeepFace (and dlib fallback) require CMake for building dependencies.

* Download the Windows Installer (.msi) from:
  👉 [https://cmake.org/download/](https://cmake.org/download/)
* During setup:

  * ✅ Choose **Add CMake to system PATH for all users**
  * Finish installation and verify:

    ```bash
    cmake --version
    ```

---

### 3. Install **Visual Studio C++ Build Tools**

* Download: [https://visualstudio.microsoft.com/visual-cpp-build-tools/](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
* During setup:

  * Select **Desktop development with C++**
  * Ensure **Windows 10 SDK** and **MSVC compiler** are checked.

---

### 4. Install **Node.js**

* Download: [https://nodejs.org/en/download/](https://nodejs.org/en/download/)
* Verify installation:

  ```bash
  node -v
  npm -v
  ```

---

## 🧩 Backend Setup (Flask + DeepFace)

1. **Open Command Prompt (as Administrator)**

   > ⚠️ Important: Some systems block `venv` activation unless run with admin privileges.

2. **Navigate to backend folder:**

   ```bash
   cd face-recognition-attendance\backend
   ```

3. **Create and activate a virtual environment:**

   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

   > ⚠️ **Warning:**
   > If activation fails due to system restrictions, run the following command first:

   ```bash
   Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

   Then try activating again.

4. **Install dependencies:**

   * First, upgrade pip and wheel:

     ```bash
     python -m pip install --upgrade pip wheel setuptools
     ```
   * Install required packages:

     ```bash
     pip install -r requirements.txt
     ```
   * Replace `face_recognition` dependencies with **DeepFace**:

     ```bash
     pip install deepface
     ```
   * If CORS errors occur:

     ```bash
     pip install flask-cors
     ```

5. **Run the backend:**

   ```bash
   python app.py
   ```

   Backend runs at:
   👉 `http://127.0.0.1:5000`

---

## 💻 Frontend Setup (React + Vite)

1. **Open a new terminal** (not inside venv)
   Navigate to the frontend folder:

   ```bash
   cd face-recognition-attendance\frontend
   ```

2. **Install frontend dependencies:**

   ```bash
   npm install
   ```

3. **Run the frontend:**

   ```bash
   npm run dev
   ```

   Frontend runs at:
   👉 `http://127.0.0.1:5173`

---

## 🔗 Connecting Frontend & Backend

* The React app communicates with Flask through API endpoints like:

  * `/api/register`
  * `/api/recognize`
  * `/api/logs`
* **Always start the backend first**, then launch the frontend.

---

## 🧠 Usage

1. Open the dashboard in your browser (`http://127.0.0.1:5173`).
2. Allow webcam permissions when prompted.
3. **Register** a user → embedding stored in database.
4. **Recognize** user → matches live feed with stored embeddings.
5. **Logs** appear in real-time in the dashboard.

---

## 🔒 Security Notes

* Faces are stored as **embeddings (vector data)**, **not raw images**.
* Improves privacy and reduces data misuse risk.

---

## 🧯 Troubleshooting
| Issue                            | Fix                                                                                    |
| -------------------------------- | -------------------------------------------------------------------------------------- |
| **venv fails to activate**       | Run CMD as Administrator, or set execution policy (`Set-ExecutionPolicy RemoteSigned`) |
| **CMake not found**              | Reinstall CMake and ensure “Add to PATH” was selected                                  |
| **CORS error in browser**        | `pip install flask-cors` and restart backend                                           |
| **Camera not loading**           | Allow webcam permission in browser settings                                            |
| **DeepFace error loading model** | Ensure `opencv-python` and `tensorflow` are installed inside venv                      |

