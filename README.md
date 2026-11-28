# NeuroPrep AI
### An AI-Powered Interview Preparation Platform

NeuroPrep AI is a web-based interview preparation platform designed to help students prepare for technical and professional interviews through AI-assisted practice, coding exercises, interview simulations, and personalized performance feedback.

---

## Project Information

**Project Title:** NeuroPrep AI: An AI-Powered Interview Preparation Platform

**Degree:** Bachelor of Technology (B.Tech)

**Department:** Computer Science & Engineering

**Institute:** Meerut Institute of Technology, Meerut

**Affiliated University:** Dr. A.P.J. Abdul Kalam Technical University, Uttar Pradesh, Lucknow

### Project Team

| S. No. | Name | University Roll Number |
|---|---|---|
| 1 | MD SAIF ALI | 2302920100072 |
| 2 | MD ISLAM | 2302920100071 |
| 3 | MD SHAHWAZ ALAM | 2302920100073 |
| 4 | MILAN | 2302920100074 |

**Project Supervisor:** Ms. Srishti Agarwal  
**Department:** Computer Science & Engineering

---

## Abstract

NeuroPrep AI is an AI-powered web application developed to provide students with an integrated platform for interview preparation. Traditional interview preparation often involves multiple disconnected resources for practicing technical questions, solving coding problems, and participating in mock interviews. This project aims to bring these activities together in a single application.

The platform provides AI-generated multiple-choice questions, coding practice through an online compiler, and face-to-face interview simulation. It uses generative AI services to create topic-oriented questions and provide feedback on user responses. Authentication and backend services support user accounts, application workflows, and performance tracking. The platform also includes a dashboard to help users review their practice activities and identify areas requiring improvement.

NeuroPrep AI is developed using React, Node.js, Express.js, and MongoDB, with Firebase Authentication and external AI and code-execution services. The system is intended to make interview practice more organized, accessible, and interactive. It serves as a learning and practice aid; its AI-generated feedback is formative and should not be treated as a certified measure of interview ability or employability.

---

## Key Features

### 1. AI-Powered Interview Preparation
- AI-generated multiple-choice questions.
- Topic-specific interview practice.
- Different difficulty levels: Easy, Medium, and Hard.
- AI-assisted question generation and answer evaluation.
- Support for technical and role-oriented preparation.

### 2. Face-to-Face Interview Simulation
- Simulated interview sessions with AI-generated questions.
- Interview configuration based on role, topic, and difficulty.
- Webcam-based interview interface.
- Voice input and text-to-speech capabilities, where supported.
- Interview transcript and feedback.

### 3. Online Coding Workspace
- Integrated code editor using Monaco Editor.
- Support for programming practice.
- Code execution through the Judge0 service.
- Multiple programming language support, depending on compiler configuration.

### 4. Personal Performance Tracking
- Dashboard for reviewing practice activities.
- Topic-wise performance information.
- Identification of strengths and areas requiring improvement.
- AI-assisted learning guidance and recommendations, where enabled.
- Storage of learning interactions for performance analysis.

### 5. Resume Analyzer
- Resume upload and analysis.
- Skill identification and resume-related feedback.
- ATS-oriented score and improvement suggestions, where supported by the configured analyzer.

### 6. User Authentication
- User registration and login.
- Firebase Authentication integration.
- Google sign-in, where configured.
- Protected application routes.

---

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Animations | Framer Motion |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | Firebase Authentication |
| AI Integration | Google Gemini API |
| Local AI / Fallback | Ollama and Groq, where configured |
| Code Editor | Monaco Editor |
| Code Execution | Judge0 CE via RapidAPI |
| Face Detection | TensorFlow.js, BlazeFace |
| AI Avatar | SadTalker integration, where configured |
| Programming Language for ML Engine | Python |
| Deployment | Frontend and backend hosting services |

---

## Project Structure

```text
neuroprepai/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── performance/
│   │   │       ├── PerformanceDashboard.jsx
│   │   │       └── AIGuidanceWidget.jsx
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   │   └── usePerformanceTracker.js
│   │   └── utils/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   │   └── mlController.cjs
│   ├── models/
│   │   └── StudentPerformance.cjs
│   ├── routes/
│   │   └── ml.cjs
│   ├── server.js
│   └── package.json
│
├── ml_engine/
│   ├── app.py
│   ├── dkt_model.py
│   ├── rl_agent.py
│   ├── train.py
│   ├── requirements.txt
│   ├── start.ps1
│   ├── start.sh
│   └── models/
│
├── docs/
│   ├── BACKEND_PRODUCTION_CONFIG.md
│   ├── FIREBASE_SETUP.md
│   ├── JUDGE0_SETUP.md
│   ├── FACE_DETECTION_DOCUMENTATION.md
│   └── DATA_STORAGE_DOCUMENTATION.md
│
├── SETUP_GUIDE.md
├── PROJECT_DOCUMENTATION.md
├── PERSONAL_AI_SYSTEM.md
├── PERSONAL_AI_QUICK_REFERENCE.md
└── README.md
```

*Note: The structure above represents the main project modules. Some files and folders may vary depending on the current source-code version.*

---

## System Requirements

### Hardware Requirements
- Computer or laptop.
- Minimum 4 GB RAM recommended.
- Stable internet connection.
- Webcam and microphone for face-to-face interview practice.

### Software Requirements
- Node.js (v16 or higher).
- npm or yarn.
- Python 3.8 or higher (for the optional ML engine).
- MongoDB local installation or MongoDB Atlas account.
- Modern web browser.
- Required API credentials for external services.

---

## Installation and Setup

Follow the steps below to run NeuroPrep AI locally.

### 1. Clone the Repository

```bash
git clone https://github.com/saifff11/NeuroPrep-AI.git

cd NeuroPrep-AI
```

### 2. Backend Setup

Open a terminal and navigate to the backend directory.

```bash
cd backend

npm install
```

Create a `.env` file inside the `backend` directory and configure the required environment variables.

Example:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string

GEMINI_API_KEY=your_gemini_api_key
GEMINI_API_URL=https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash-001:generateContent
```

Add the Firebase Admin credentials and other environment variables required by your backend configuration.

Start the backend:

```bash
npm run dev
```

If your backend uses a different start script, use the command defined in `backend/package.json`.

### 3. ML Engine Setup (Optional)

If the Python ML engine is included and enabled in your current project version, open another terminal.

```bash
cd ml_engine
```

Create and activate a virtual environment.

**Windows:**

```bash
python -m venv venv

venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv

source venv/bin/activate
```

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

If model training is required for your configured implementation:

```bash
python train.py
```

Start the ML service:

```bash
python app.py
```

Configure the ML service URL and port consistently with the backend environment settings. The ML service must use a different port from the Node.js backend if both services run on the same machine.

### 4. Frontend Setup

Open another terminal and navigate to the frontend directory.

```bash
cd frontend

npm install
```

Create a `.env` file inside the `frontend` directory.

Example:

```env
VITE_API_URL=http://localhost:5000/api
VITE_API_BASE_URL=http://localhost:5000
```

Add any other frontend environment variables required by your Firebase and API configuration.

Start the frontend development server:

```bash
npm run dev
```

The frontend will generally be available at:

```text
http://localhost:5173
```

---

## Environment Configuration

The application uses environment variables to manage API credentials and service configuration.

| Variable | Purpose |
|---|---|
| `PORT` | Backend server port |
| `MONGODB_URI` | MongoDB connection string |
| `GEMINI_API_KEY` | Google Gemini API key |
| `GEMINI_API_URL` | Gemini API endpoint |
| `VITE_API_URL` | Frontend API endpoint |
| `VITE_API_BASE_URL` | Backend base URL |

Additional Firebase, Judge0, AI-provider, and ML-engine variables may be required depending on the selected configuration.

**Security Note:** Never commit `.env` files, API keys, Firebase service-account credentials, or other private credentials to a public repository.

---

## Documentation

The following documentation files provide additional information about project configuration and implementation:

- [Setup Guide](SETUP_GUIDE.md)
- [Project Documentation](PROJECT_DOCUMENTATION.md)
- [Personal AI System Documentation](PERSONAL_AI_SYSTEM.md)
- [Personal AI Quick Reference](PERSONAL_AI_QUICK_REFERENCE.md)
- [Backend Production Configuration](docs/BACKEND_PRODUCTION_CONFIG.md)
- [Firebase Setup](docs/FIREBASE_SETUP.md)
- [Judge0 Setup](docs/JUDGE0_SETUP.md)
- [Face Detection Documentation](docs/FACE_DETECTION_DOCUMENTATION.md)
- [Data Storage Documentation](docs/DATA_STORAGE_DOCUMENTATION.md)

---

## Future Scope

The project can be extended with the following improvements:

- Further improvement of personalized learning recommendations.
- More comprehensive evaluation of AI-generated interview feedback.
- Additional interview categories and company-specific preparation.
- Improved speech recognition and interview interaction.
- Enhanced analytics and progress visualization.
- Better scalability, security, and performance optimization.
- Evaluation of learning outcomes through structured user studies.

---

## Limitations

- AI-generated questions and feedback may occasionally be inaccurate or inconsistent.
- Some features depend on the availability and configuration of external APIs.
- Code execution requires a working Judge0 service and valid credentials.
- Webcam, microphone, and avatar functionality depend on browser permissions and system resources.
- Performance indicators are intended for practice and guidance, not as validated measures of employability.

---

## Contributors

**Project Team – Department of Computer Science & Engineering**

- MD SAIF ALI
- MD ISLAM
- MD SHAHWAZ ALAM
- MILAN

**Project Supervisor:** Ms. Srishti Agarwal

**Meerut Institute of Technology, Meerut**

---

## License

This project is intended for academic and educational purposes. The repository currently specifies the MIT License. Refer to the `LICENSE` file in the repository for the applicable terms.

---

**Developed as a B.Tech Final Year Project at Meerut Institute of Technology, Meerut.**
