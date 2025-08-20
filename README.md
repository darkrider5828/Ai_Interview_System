
# 🤖 AI-Powered Automated Interview Platform

![Python](https://img.shields.io/badge/Python-3.11-3776AB.svg?style=flat&logo=python)
![Django](https://img.shields.io/badge/Django-5.2-092E20.svg?style=flat&logo=django)
![Google Gemini](https://img.shields.io/badge/Google-Gemini_1.5-4285F4.svg?style=flat&logo=google)
![Whisper](https://img.shields.io/badge/OpenAI-Whisper-412991.svg?style=flat&logo=openai)
![YOLOv8](https://img.shields.io/badge/YOLO-v8-00FFFF.svg?style=flat)

An **intelligent, end-to-end web application** that automates and enhances the initial technical and behavioral screening process for job candidates.  

This platform leverages powerful **AI models** to create, conduct, proctor, and evaluate interviews — providing recruiters with **deep, data-driven insights** to make better hiring decisions.  

---

## 📸 Dashboard Preview
![Dashboard Screenshot](https://github.com/your-username/your-repo-name/blob/main/docs/dashboard.png?raw=true)

> *(Replace the image URL with a screenshot of your actual dashboard)*

---

## 🚀 Problem It Solves
Traditional first-round interviews are:
- ⏱️ Time-consuming  
- 🌍 Hard to schedule across time zones  
- ⚖️ Prone to human bias  

This project solves these issues by providing a **consistent, unbiased, and highly scalable screening solution** that delivers richer data than a standard phone call.

---

## ✨ Features

### 👨‍💼 Recruiter (Control Center)
- 🔒 **Secure Dashboard** – Manage all interview sessions and track candidate status (Scheduled, Completed, Expired).  
- 🤖 **AI-Powered Interview Creation** – Upload a candidate’s resume & JD → Gemini generates tailored technical & behavioral questions.  
- ⏳ **Time-Bound Scheduling** – Interviews links expire outside a strict time window.  
- 📊 **Comprehensive AI Reports** – Auto-generated with:
  - Overall score & hiring recommendation  
  - Resume vs. JD analysis  
  - Interview performance feedback  
  - Full transcription (Whisper)  
  - Proctoring summary (YOLOv8 detections)  
  - Downloadable PDF reports  

### 👩‍💻 Candidate (Interview Experience)
- 📧 **Email Invitations** – Professional invite with unique secure link.  
- 🖥️ **Pre-Interview Checks** – Camera/mic test & countdown timer.  
- 🪪 **Secure ID Verification** – YOLOv8 ensures candidate face matches ID.  
- 🎤 **AI Interview Flow** – Natural-sounding voice (gTTS) asks questions.  
- 🔄 **Adaptive Follow-ups** – AI rephrases when candidates struggle.  
- ⏱️ **Smart Pacing** – Automatically moves forward after silence.  

---

## 🏗️ Technical Architecture & Stack

### Backend
- Framework: **Django**  
- Database: **SQLite (dev)**, **PostgreSQL (prod)**  
- AI/ML:
  - **Gemini 1.5 Flash** – Question generation & analysis  
  - **Whisper** – Speech-to-text  
  - **YOLOv8** – Face detection & proctoring  
  - **OpenCV, Pillow** – Image & video processing  
  - **gTTS** – Text-to-speech  
  - **WeasyPrint** – PDF generation  

### Frontend
- **Vanilla JavaScript (ES6+)** – WebRTC, audio recording, timers  
- **HTML5 + CSS3** – Styling & UI  

---

## ⚡ Local Setup & Installation

### 1️⃣ Prerequisites
- Python **3.10+**  
- NVIDIA GPU with **>= 10GB VRAM** (recommended)  
- NVIDIA **CUDA Toolkit + cuDNN**  
- System dependencies: `ffmpeg`, `gtk`, `pkg-config`  

### 2️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
````

### 3️⃣ Install System Dependencies

**Linux (Ubuntu/Debian):**

```bash
sudo apt update && sudo apt install -y \
    ffmpeg \
    libgtk2.0-dev \
    pkg-config \
    libavcodec-dev \
    libavformat-dev \
    libswscale-dev \
    libgl1-mesa-glx
```

**macOS (Homebrew):**

```bash
brew install ffmpeg gtk+ pkg-config
```

### 4️⃣ Set Up Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 5️⃣ Install Python Dependencies

Install **PyTorch with CUDA support** (choose version from [PyTorch](https://pytorch.org/get-started/locally/)):

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

Then install project requirements:

```bash
pip install -r requirements.txt
```

### 6️⃣ Configure Environment Variables

Create `.env` file:

```bash
cp .env.example .env
```

Add your credentials:

```env
# Google API Key for Gemini
GEMINI_API_KEY="your_google_ai_studio_api_key"

# Gmail credentials (App Password required)
EMAIL_HOST_USER="your_gmail_address@gmail.com"
EMAIL_HOST_PASSWORD="your_16_digit_gmail_app_password"

# Hugging Face Token (for speaker diarization)
HF_TOKEN="your_hugging_face_read_token"
```

### 7️⃣ Run the Application

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

App will be live at 👉 **[http://127.0.0.1:8000](http://127.0.0.1:8000)**

---

## 🛣️ Roadmap & Future Work

* 🔄 Transition self-hosted models → API-based (OpenAI, Google Vision)
* 📊 Enhanced recruiter dashboard (search, filtering, sharing)
* 🧑‍💻 Candidate practice sessions (“Test Your Setup”)
* 🐳 Containerization with **Docker & docker-compose**

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 💡 Contribution

Contributions are welcome! Please fork the repo and create a PR.

---

```

---

Do you also want me to **add badges for License, Contributions, and Deployment (Docker, AWS, etc.)** at the top for extra polish?
```
