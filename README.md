# Visual Acuity Screening Web App (AI Distance Calibrated)

A modern, clinical, single-file interactive web application for visual acuity screening (Snellen optotype scale) featuring real-time webcam-based 2-meter distance calibration powered by MediaPipe Face Mesh.

## Features

- **Standardized Snellen Optotype Testing**: Descending optotype sizes from 6/60 (20/200) down to 6/6 (20/20).
- **AI-Powered Distance Calibration**:
  - Uses MediaPipe Face Mesh running 100% in-browser (zero backend).
  - Calculates real-world distance via interpupillary and canthal biometric models.
  - Interactive 2-second hold gauge at exactly 2 meters (~200 cm) to unlock the exam.
- **In-Exam Safety Guard**:
  - Floating PIP (Picture-In-Picture) webcam monitor during the test.
  - Automatically pauses exam if user steps closer than 175 cm or farther than 225 cm.
- **Cross-Platform Responsive UI**:
  - Mobile-friendly touch keypad + physical keyboard support for desktop.
  - Multi-eye tracking (Right Eye OD / Left Eye OS) with clinical summary.

## Running Locally

Simply open `index.html` in any modern web browser or serve it with Python:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Disclaimer

This application is for basic screening and educational demonstration purposes only and does not replace a comprehensive clinical eye exam or prescription by a licensed eye care professional.
