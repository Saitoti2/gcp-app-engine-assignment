# Google Cloud App Engine - Python Flask Application

## Project Overview

This repository contains a Python Flask web application deployed on Google Cloud Platform's App Engine Standard Environment. This project was completed as part of the CPP 3102 course assignment on cloud deployment.

## Student Information

- **Name:** SAITOTI NJAPIT
- **Registration Number:** 23/05817
- **Course:** CPP 3102 - General
- **Assignment:** Deploying a Python Web Application on Google Cloud App Engine

## Repository Contents

### Application Files
- `helloworld/main.py` - Flask web application with HTML interface
- `helloworld/app.yaml` - App Engine configuration file
- `helloworld/requirements.txt` - Python dependencies (Flask 3.0.2)

### Documentation
- `ASSIGNMENT_REPORT.md` - Complete assignment report (1-2 pages)
- `DEPLOYMENT_INSTRUCTIONS.md` - Step-by-step deployment guide
- `SCREENSHOT_GUIDE.md` - Guide for taking required screenshots
- `SUBMISSION_CHECKLIST.md` - Pre-submission checklist

## Application Features

- **Modern Web Interface:** Responsive HTML page with CSS styling
- **Student Information Display:** Shows student details and course information
- **Real-time Information:** Displays current server time
- **Environment Detection:** Automatically detects development vs production
- **Health Check Endpoint:** `/health` endpoint for monitoring

## Technologies Used

- **Backend:** Python 3.12
- **Web Framework:** Flask 3.0.2
- **Platform:** Google Cloud Platform App Engine
- **Configuration:** YAML-based App Engine configuration

## Local Development

### Prerequisites
- Python 3.12
- pip (Python package manager)

### Setup

1. Clone this repository:
```bash
git clone https://github.com/Saitoti2/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

2. Navigate to the application directory:
```bash
cd helloworld
```

3. Create a virtual environment (recommended):
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

4. Install dependencies:
```bash
pip install -r requirements.txt
```

5. Run the application:
```bash
python main.py
```

6. Open your browser and visit: `http://localhost:8080`

## Deployment to Google App Engine

### Prerequisites
- Google Cloud Platform account
- Google Cloud SDK installed
- GCP project created

### Quick Deployment Steps

1. **Authenticate and set project:**
```bash
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
gcloud app create --region=us-central
```

2. **Deploy the application:**
```bash
cd helloworld
gcloud app deploy
```

3. **View your deployed application:**
```bash
gcloud app browse
```

For detailed deployment instructions, see `DEPLOYMENT_INSTRUCTIONS.md`.

## Application Endpoints

- **GET /** - Main page with application information and student details
- **GET /health** - Health check endpoint (returns JSON: `{"status": "healthy", "service": "app-engine-python"}`)

## Project Structure

```
.
├── helloworld/
│   ├── main.py              # Flask application
│   ├── app.yaml             # App Engine configuration
│   ├── requirements.txt     # Python dependencies
│   └── README.md            # Application documentation
├── ASSIGNMENT_REPORT.md     # Assignment report
├── DEPLOYMENT_INSTRUCTIONS.md
├── SCREENSHOT_GUIDE.md
├── SUBMISSION_CHECKLIST.md
└── README.md                # This file
```

## Learning Outcomes

Through this project, I learned:
- How to set up and configure Google Cloud Platform projects
- How to deploy Python web applications to App Engine
- Understanding of Platform-as-a-Service (PaaS) cloud model
- Flask web development basics
- YAML configuration for cloud services
- Cloud deployment workflows and best practices

## Screenshots

Screenshots of the local development and deployed application are included in the assignment report.

## License

This project is part of an academic assignment and is for educational purposes only.

## Contact

For questions or issues, please refer to the assignment report or deployment instructions.

---

**Repository created for:** GitHub Version Control Assignment  
**GitHub Username:** Saitoti2

