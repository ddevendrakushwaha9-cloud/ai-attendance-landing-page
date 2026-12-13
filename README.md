# SnapClass Frontend

SnapClass is an AI-powered classroom management and attendance web interface for teachers and students.

The frontend presents a modern landing page, teacher and student workflows, face attendance, voice attendance, QR-based course enrollment, and stored attendance records. It is built with Flask and connects users to the live AI attendance application.

## Live Demo

- **SnapClass Landing Page:** [SnapClass | AI powered Attendance System](https://ai-attendance-landing-page-ifhnd02mh-ddevendrakushwaha9-2280.vercel.app/)
- **AI Attendance Application:** https://snapclass-attendancesystem.streamlit.app/

## Features

### For Teachers

- Secure login interface
- Interactive teacher dashboard
- Course creation and management
- QR code and course-link sharing
- Face ID attendance using a class photo
- Sequential voice ID attendance
- Stored attendance records and reports
- Downloadable CSV attendance data

### For Students

- Quick course enrollment with QR codes or links
- Face and voice biometric registration
- Personal attendance dashboard
- Subject-wise attendance tracking

### General

- AI face recognition
- Voice biometric matching
- Responsive classroom-focused UI
- Supabase-backed real-time data presentation

## Tech Stack

- **Backend:** Python, Flask
- **Frontend:** HTML, CSS
- **Attendance Platform:** Streamlit
- **Face Recognition:** FaceRecognition and Dlib
- **Voice Recognition:** Resemblyzer and Librosa
- **Database and Authentication:** Supabase

## Screenshots

<p align="center">
  <img src="static/img/demo/snap-landing.png" alt="SnapClass Landing Page" width="800">
</p>

<p align="center">
  <img src="static/img/demo/snap-teacher-flow-2-dashboard.png" alt="SnapClass Teacher Dashboard" width="800">
</p>

<p align="center">
  <img src="static/img/demo/snap-student-flow-3-dashboard.png" alt="SnapClass Student Dashboard" width="800">
</p>

## Getting Started

### Prerequisites

- Python 3.9 or later
- pip

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-github-username>/snapclass-frontend.git
   cd snapclass-frontend
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   **Windows:**

   ```bash
   .venv\Scripts\activate
   ```

   **Linux/macOS:**

   ```bash
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start the Flask development server:

   ```bash
   python app.py
   ```

5. Open http://127.0.0.1:5002 in your browser.

## Project Structure

```text
.
├── app.py
├── requirements.txt
├── README.md
├── static
│   ├── css
│   │   └── styles.css
│   └── img
│       ├── app_logo.png
│       └── demo
└── templates
    └── index.html
```

## Deployment

This Flask application can be deployed on platforms that support Python web applications, such as Render or PythonAnywhere.

Before deploying:

- Set `debug=True` to `debug=False`
- Configure the host and deployment-specific environment settings
- Add a production WSGI server such as Gunicorn if the hosting platform requires it

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a pull request.

