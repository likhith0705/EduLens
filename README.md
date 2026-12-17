# EduLens – AI-Powered Smart Campus ERP

<p align="center">
  <strong>Intelligent Attendance Management Using Facial Recognition</strong>
</p>

<p align="center">
  An AI-powered campus management platform designed to automate classroom attendance, simplify academic tracking, and improve institutional efficiency.
</p>

---

## Overview

**EduLens** is an AI-powered Smart Campus ERP application that uses facial recognition and cloud-based technologies to modernize academic management.

The system enables teachers to capture classroom photographs, identify registered students through facial recognition, and maintain digital attendance records. Students can access their profiles, attendance statistics, academic performance, and face registration through a mobile application.

EduLens combines Artificial Intelligence, Computer Vision, Cloud Computing, and Mobile Application Development to create an integrated campus management solution.

## Key Features

### 1. AI-Based Facial Recognition
- Detects multiple faces from classroom photographs.
- Generates facial embeddings using InsightFace.
- Uses the Buffalo_L recognition model.
- Compares facial embeddings to identify registered students.
- Identifies unrecognized faces without assigning false identities.

### 2. Automated Attendance Management
- Fetches the student roster based on department, semester, and section.
- Matches recognized students against registered student records.
- Allows teachers to review attendance before confirmation.
- Maintains Present and Absent records.
- Updates subject-wise and overall attendance percentages.
- Prevents duplicate attendance sessions for the same class, subject, hour, section, and date.

### 3. Student Portal
- Google Sign-In authentication.
- Student profile with USN and academic details.
- Face registration and status tracking.
- Subject-wise attendance monitoring.
- Overall attendance percentage.
- Academic performance dashboard.

### 4. Teacher Portal
- Teacher authentication and role-based access.
- Classroom attendance sessions.
- Classroom image capture and recognition.
- Student roster management.
- Attendance confirmation.
- Historical attendance session management.

### 5. Cloud-Based Backend
- RESTful APIs using FastAPI.
- Firebase Firestore for structured application data.
- Firebase Cloud Storage for student face images.
- Google Cloud Run for backend deployment.
- Secure authentication and role verification.

---

## System Architecture

```mermaid
flowchart TD
    A[Flutter Mobile Application]

    A --> B[Google Sign-In]
    B --> C[FastAPI Backend - Cloud Run]

    C --> D[Student Portal]
    C --> E[Teacher Portal]

    D --> F[Face Registration]
    E --> G[Classroom Recognition]

    F --> H[InsightFace]
    G --> H

    H --> I[Face Detection]
    I --> J[Face Embedding Generation]
    J --> K[Face Matching]

    K --> L[Recognized Students]

    L --> M[Attendance Review]
    M --> N[Attendance Confirmation]

    C <--> O[Firebase Firestore]
    C <--> P[Firebase Cloud Storage]

    N --> O
    O --> Q[Student Attendance Dashboard]
```

## Facial Recognition Methodology

EduLens uses the InsightFace framework with the `buffalo_l` model for facial analysis and recognition.

The recognition workflow consists of:

1. **Image Acquisition:** A classroom photograph is captured using the teacher's mobile application.
2. **Face Detection:** The system detects individual faces present in the photograph.
3. **Face Alignment:** Detected facial regions are aligned for consistent processing.
4. **Embedding Generation:** The recognition model converts each face into a numerical feature vector.
5. **Face Matching:** The generated embeddings are compared with previously registered student embeddings using cosine similarity.
6. **Identity Verification:** Students are identified when their similarity scores satisfy the configured recognition threshold. Otherwise, they are classified as unknown.
7. **Attendance Review:** The teacher reviews the recognized student list and attendance status.
8. **Attendance Confirmation:** The backend saves the attendance session and updates student attendance summaries in Firestore.

**Important:** Facial recognition identifies students; attendance is recorded only after teacher confirmation.

## Technology Stack

| Component | Technology |
|---|---|
| Mobile application | Flutter, Dart |
| Backend framework | Python, FastAPI |
| Face recognition | InsightFace |
| Recognition model | Buffalo_L |
| Image processing | OpenCV |
| Numerical computation | NumPy |
| Database | Firebase Firestore |
| Image storage | Firebase Cloud Storage |
| Authentication | Google Sign-In |
| Backend deployment | Google Cloud Run |
| API documentation | FastAPI / Swagger UI |
| Version control | Git and GitHub |

## Project Structure

```text
EduLens/
│
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   │   ├── attendance.py
│   │   │   ├── face.py
│   │   │   └── ...
│   │   │
│   │   ├── services/
│   │   │   ├── face_embedding.py
│   │   │   ├── face_recognition.py
│   │   │   └── ...
│   │   │
│   │   ├── firebase.py
│   │   └── main.py
│   │
│   ├── Dockerfile
│   └── requirements.txt
│
├── edulens_mobile/
│   ├── android/
│   ├── ios/
│   ├── assets/
│   │   └── images/
│   ├── lib/
│   │   ├── screens/
│   │   ├── services/
│   │   └── main.dart
│   │
│   └── pubspec.yaml
│
└── README.md
```

*Note: The structure above highlights the main project components; individual files may vary as development progresses.*

## API Endpoints

The FastAPI backend exposes RESTful endpoints for authentication, face management, attendance, and student information.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Backend health check |
| GET | `/openapi.json` | API specification |
| POST | `/auth/google` | Google authentication |
| POST | `/face/register/{email}` | Register student face |
| GET | `/face/status/{email}` | Check face registration |
| POST | `/face/recognize` | Recognize classroom faces |
| GET | `/attendance/roster/class` | Retrieve class roster |
| POST | `/attendance/confirm` | Confirm attendance |
| GET | `/attendance/sessions` | Retrieve attendance sessions |
| GET | `/attendance/{email}` | Retrieve student attendance |
| GET | `/performance/{email}` | Retrieve student performance |

Interactive API documentation is available through FastAPI Swagger UI:

`https://YOUR-CLOUD-RUN-URL/docs`

## Installation and Setup

### Prerequisites

- Python 3.11 or compatible version.
- Flutter SDK.
- Android Studio.
- Firebase project.
- Google Cloud project.
- Git.
- Google OAuth Client ID.

### 1. Clone the repository

```bash
git clone https://github.com/likhith0705/edulens.git

cd EduLens
```

### 2. Configure the Backend

```bash
cd backend

python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables and Firebase Admin SDK credentials.

At minimum, configure:

- `GOOGLE_CLIENT_ID`
- Firebase Admin SDK authentication.
- Firebase Storage bucket configuration.

Never commit service account credentials or private keys to GitHub.

### 3. Run the Backend

```bash
uvicorn app.main:app --reload
```

Backend development server:

`http://127.0.0.1:8000`

Swagger documentation:

`http://127.0.0.1:8000/docs`

### 4. Configure the Flutter Application

Open another terminal:

```bash
cd edulens_mobile

flutter pub get
```

Configure the backend base URL in the API service according to your environment.

For a physical Android device, use your deployed Cloud Run URL or an accessible development server address.

### 5. Run the Mobile Application

```bash
flutter run
```

### 6. Build the Release APK

```bash
flutter build apk --release
```

The generated APK is located at:

```text
build/app/outputs/flutter-apk/app-release.apk
```

## Deployment

The backend is designed to run on Google Cloud Run.

Example deployment command:

```bash
gcloud run deploy edulens-backend \
  --source . \
  --project=YOUR_PROJECT_ID \
  --region=asia-south1
```

Ensure the Cloud Run service account has the necessary Firebase and Cloud Storage permissions.

Configure the required environment variables, authentication settings, and storage access before deployment.

## Security Considerations

- Google ID token verification for authentication.
- Role-based access checks for teacher operations.
- Firebase Admin SDK for privileged database access.
- Biometric embeddings are stored separately from publicly accessible student information.
- Face registration endpoints validate image type and size.
- Recognition endpoints do not directly modify attendance.
- Cloud credentials and sensitive configuration must not be committed to source control.

## Future Enhancements

- Real-time classroom attendance recognition.
- Advanced liveness detection to reduce spoofing.
- Improved recognition under different lighting conditions.
- Analytics dashboards for teachers and administrators.
- Timetable and class scheduling integration.
- Notifications for low attendance.
- Comprehensive academic performance analytics.
- Expanded campus ERP modules.

## Project Information

| Field | Details |
|---|---|
| Project Name | EduLens |
| Project Category | AI / Computer Vision / Cloud Computing |
| Project Type | Smart Campus ERP |
| Primary Application | Automated Classroom Attendance |
| Platform | Android Mobile Application |
| Backend | FastAPI |
| Deployment | Google Cloud Run |
| Database | Firebase Firestore |

## Contributors

**Developed as an academic project at Sai Vidya Institute of Technology, Bengaluru.**

Department of Computer Science and Engineering (Data Science).

---

## License

This project is developed for academic and educational purposes. Licensing and usage permissions should be established before external redistribution.

---

<p align="center">
  <strong>EduLens – Making Campus Management Smarter with AI.</strong>
</p>
