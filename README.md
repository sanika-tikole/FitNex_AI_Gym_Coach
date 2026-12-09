# FitNex AI Gym Coach
<div align="center">

  [![Live Demo](https://img.shields.io/badge/Live%20Demo-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://fitnex-ai-gym-coach.streamlit.app/)

</div>

<div align="center">

![Python](https://img.shields.io/badge/Python-3.13-blue?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.54-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Pose-00A67E?style=for-the-badge&logo=google&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Llama%20AI-F55036?style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

**Real-time computer-vision workout coaching with live pose analysis, rep counting, form feedback, voice guidance, and training history.**

</div>

---

## Overview

FitNex is an interactive gym coaching application built with Streamlit. It streams camera frames through WebRTC, detects full-body pose landmarks with MediaPipe, evaluates exercise form, counts repetitions, and provides AI-generated spoken coaching.

The app includes a username-based local login, configurable sets and reps, exercise-specific metrics, SQLite workout history, Groq-powered coaching text, and text-to-speech playback.

## Key Features

- **Live webcam exercise analysis** through Streamlit WebRTC
- **Rep and set tracking** for complete workout sessions
- **Pose skeleton and landmarks** drawn directly over the video feed
- **Exercise-specific form metrics** and on-screen status overlays
- **AI voice coaching** with Groq and Google Text-to-Speech
- **Automatic form-issue detection** with rate-limited feedback
- **Local user profiles** and persistent workout history
- **Daily aggregated history** for exercise, reps, sets, and duration
- **Five supported workouts**:
  - Squats
  - Push-ups
  - Biceps curls
  - Shoulder press
  - Lunges

---

## System Architecture

```mermaid
flowchart LR
    C["🎥 Camera"] --> W["🌐 Streamlit WebRTC"]
    W --> V["🧠 Exercise Video Processor"]
    V --> M["🦴 MediaPipe Pose Landmarker"]
    M --> D["📐 Exercise Detectors"]

    D --> S["📊 Metrics & Rep State"]
    S --> U["🖥️ Streamlit Dashboard"]

    S --> P["🗄️ SQLite Repository"]
    P --> H["📈 Workout History"]

    S --> VP["🎙️ Voice Pipeline"]
    VP --> AI["🤖 Groq LLM Coach"]
    AI --> T["🔊 gTTS Voice Output"]
    T --> U

    classDef camera fill:#2563eb,stroke:#1e40af,color:#ffffff
    classDef vision fill:#059669,stroke:#047857,color:#ffffff
    classDef state fill:#7c3aed,stroke:#5b21b6,color:#ffffff
    classDef data fill:#d97706,stroke:#b45309,color:#ffffff
    classDef ai fill:#dc2626,stroke:#991b1b,color:#ffffff

    class C,W camera
    class V,M,D vision
    class S,U state
    class P,H data
    class VP,AI,T ai
```

## Exercise Processing Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Streamlit UI
    participant RTC as WebRTC
    participant Video as Video Processor
    participant MP as MediaPipe
    participant Detector as Exercise Detector
    participant Coach as Voice Pipeline
    participant DB as SQLite

    User->>UI: Enter username
    User->>UI: Choose exercise, sets, and reps
    UI->>RTC: Start camera session
    loop Every video frame
        RTC->>Video: Send frame
        Video->>MP: Detect pose landmarks
        MP-->>Video: 33 body landmarks
        Video->>Detector: Process selected exercise
        Detector-->>Video: Reps and form metrics
        Video-->>UI: Annotated frame
        UI-->>Coach: Form and workout events
        Coach-->>UI: Spoken coaching feedback
    end
    Detector->>DB: Save completed sets
    DB-->>UI: Show aggregated workout history
```

---

## Exercise Detectors

| Exercise | Primary metrics | Form checks |
|---|---|---|
| **Squat** | Knee angle, back angle, depth status | Squat depth and forward lean |
| **Push-up** | Elbow angle, body alignment, hip position | Straight body, sagging or raised hips |
| **Biceps curl** | Elbow angle, shoulder stability, swing status | Elbow drift and torso swinging |
| **Shoulder press** | Elbow angle, extension, back arch | Back arch and arm extension |
| **Lunge** | Front knee angle, torso angle, balance | Knee position, torso lean, and balance |

All exercise detectors inherit shared angle and landmark utilities from `core/base_exercise.py`.

---

## Project Structure

```text
FitNex_AI_Gym_Coach/
├── main.py                         # Streamlit app entry point
├── data.db                         # Local SQLite database
├── requirements.txt                # Python dependencies
├── core/
│   └── base_exercise.py            # Shared angle and landmark logic
├── detectors/
│   ├── squat.py
│   ├── pushup.py
│   ├── biceps_curl.py
│   ├── shoulder_press.py
│   └── lunges.py
├── ml_models/
│   └── pose_landmarker_full.task   # MediaPipe pose model
├── services/
│   ├── auth/                       # Username login and session setup
│   ├── coaching/                   # Groq coaching and text-to-speech
│   ├── config/                     # Exercise options and metrics
│   ├── persistence/                # SQLite repositories
│   ├── state/                      # Streamlit session defaults
│   ├── tracking/                   # Metrics synchronization
│   ├── ui/                         # CSS and font loading
│   └── vision/                     # WebRTC video processor
└── static/
    ├── style.css
    └── AdobeClean.otf
```

---

## Installation and Setup

### 1. Prerequisites

- Windows 10 or 11
- Python 3.13 recommended
- A webcam
- Internet access for AI coaching and text-to-speech
- A Groq API key

### 2. Create a Virtual Environment

```powershell
py -3.13 -m venv ai_gym_trainer
.\ai_gym_trainer\Scripts\Activate.ps1
```

If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\ai_gym_trainer\Scripts\Activate.ps1
```

### 3. Install Dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure the Groq API Key

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Alternatively, configure Streamlit secrets:

```toml
# .streamlit/secrets.toml
GROQ_API_KEY = "your_groq_api_key_here"
```

> Keep API keys private. Never commit `.env` or secrets files to Git.

### 5. Run the Application

```powershell
streamlit run main.py
```

Open the local address shown in the terminal, usually `http://localhost:8501`.

---

## How to Use

1. Enter a unique username.
2. Select an exercise from the sidebar.
3. Set the number of sets and repetitions per set.
4. Select **Start Workout**.
5. Allow camera access in the browser.
6. Position your full body or relevant movement area in the camera frame.
7. Follow the live form metrics and spoken AI coaching.
8. Select **End Workout** to finish the session.
9. Review the aggregated workout history below the camera.

---

## Configuration

Core configuration is defined in `services/config/workout_config.py`.

| Setting | Purpose |
|---|---|
| `EXERCISE_OPTIONS` | Exercises available in the sidebar |
| `POSE_CONNECTIONS` | Connections used to draw the pose skeleton |
| `METRICS_FIELDS` | Exercise-specific dashboard values |
| `PROMPT` | System prompt used by the Groq coach |

The application initializes `data.db` automatically when `main.py` starts.

### Database Tables

```text
users
├── id
├── username
└── created_at

exercises
├── id
├── user_id
├── exercise_name
├── reps
├── sets
├── time
└── created_at
```

---

## Common Troubleshooting

### Camera does not appear

- Allow browser camera permissions.
- Close applications that may already be using the webcam.
- Test the camera in Windows Privacy settings.
- Use a modern browser and open `localhost` or a secure HTTPS address.

### Pose is not detected

- Increase room lighting.
- Face the camera and position the full body inside the frame.
- Move farther away when the entire body is cut off.
- Avoid busy or highly reflective backgrounds.

### Groq coaching is unavailable

- Confirm `GROQ_API_KEY` is set in `.env` or Streamlit secrets.
- Restart Streamlit after changing the environment.
- Check that the API key is active and has available quota.

### Audio does not play

- Allow website media or sound permissions.
- Check the browser and system volume.
- Confirm the app can reach Google Text-to-Speech.

---

## Security and Privacy

- No external database is used by the application; workout records are stored locally in SQLite.
- Video frames are processed for live inference and are not configured for permanent recording or cloud upload.
- Keep `.env` and `.streamlit/secrets.toml` private and out of source control.
- Username-only login is intended for local/demo use and is not a secure authentication system.

## License

This project is available for personal and educational use. Add a license file before publishing or distributing the application commercially.

---

<div align="center">

**FitNex AI Gym Coach — Train smarter. Move better.**

</div>
