# 🏋️ AI Real-Time Gym Coach

An AI-powered virtual fitness coach that performs **real-time exercise tracking, posture correction, repetition counting, and voice-based coaching** using **MediaPipe Pose Estimation**, **Streamlit**, and **Groq LLM**. The application analyzes body movements through a webcam, provides instant feedback on exercise form, and stores workout history for progress tracking.

---

## ✨ Features

- 🎥 Real-time webcam-based pose estimation
- 💪 Supports **5 exercises**
  - Squats
  - Push-ups
  - Biceps Curls
  - Shoulder Press
  - Lunges
- 📊 Automatic repetition and set counting
- 📐 Live joint angle calculation for form analysis
- 🤖 AI voice coach powered by Groq LLM
- 🔊 Text-to-Speech motivational feedback
- 📈 Workout history and progress tracking
- 🔐 User authentication
- ⚡ Interactive Streamlit interface

---

## 🛠 Tech Stack

- **Frontend:** Streamlit
- **Backend:** Python
- **Pose Detection:** MediaPipe
- **Computer Vision:** OpenCV
- **AI Coach:** Groq LLM
- **Voice Feedback:** gTTS
- **Database:** SQLite
- **Data Processing:** Pandas

---

## 📂 Project Structure

```
Main App/
│── detectors/              # Exercise detection algorithms
│── services/
│   ├── auth/
│   ├── coaching/
│   ├── config/
│   ├── persistence/
│   ├── tracking/
│   └── vision/
│── static/
│── main.py
│── requirements.txt

LandingPage/
```

---

## 🧠 How It Works

1. User selects an exercise, number of sets, and repetitions.
2. Webcam captures live video using Streamlit WebRTC.
3. MediaPipe detects body landmarks in real time.
4. Exercise-specific algorithms calculate joint angles and monitor posture.
5. Correct repetitions and completed sets are counted automatically.
6. Detected form mistakes are sent to the Groq LLM.
7. The AI coach generates short corrective feedback, which is converted to speech.
8. Workout statistics are saved for future tracking.

---

## 📌 Supported Exercise Metrics

| Exercise | Metrics Monitored |
|----------|-------------------|
| Squats | Knee Angle, Back Angle, Depth |
| Push-ups | Elbow Angle, Body Alignment, Hip Position |
| Biceps Curls | Elbow Angle, Shoulder Stability, Swing Detection |
| Shoulder Press | Elbow Angle, Arm Extension, Back Arch |
| Lunges | Front Knee Angle, Torso Angle, Balance |

---

## 🚀 Installation

```bash
git clone https://github.com/your-username/ai-gym-coach.git

cd ai-gym-coach/Main\ App

pip install -r requirements.txt

streamlit run main.py
```

---

## 📦 Requirements

- Python 3.10+
- Webcam
- Groq API Key

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key
```

---

## 🔮 Future Improvements

- Exercise recommendation system
- Personalized workout plans
- Multi-person pose tracking
- Performance analytics dashboard
- Mobile application support

---

## 👨‍💻 Author

**Shashank Jonwal**

Third-Year Integrated B.Tech/M.Tech  
Industrial & Systems Engineering  
IIT Kharagpur

---
