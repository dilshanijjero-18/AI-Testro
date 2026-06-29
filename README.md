# AI Testro

AI Testro is a forensic-oriented web application designed to analyze and detect AI-generated content across text, audio, video, image, and file formats.

## Features

- User signup, login, password reset, and logout
- Secure authenticated access to analysis modules
- Analysis options for Text, Audio, Video, Image, and File
- Metadata extraction and hash generation
- Report downloads in HTML, PDF, and DOCX
- Dashboard with counts and visual trends

## Setup

1. Create a Python environment and install dependencies:

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

2. Run the application:

```bash
python app.py
```

3. Open `http://127.0.0.1:5000` in your browser.

## Notes

- This application uses SQLite for user and analysis storage.
- The password reset feature uses a generated reset token for demonstration.
- The interface is designed with a dark cybersecurity-inspired theme.
