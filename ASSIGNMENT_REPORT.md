# Assignment Report: Deploying a Python Web Application on Google Cloud App Engine

**Student Name:** SAITOTI NJAPIT  
**Registration Number:** 23/05817  
**Course:** CPP 3102 - General  
**Assignment:** Deploying a Python Web Application on Google Cloud App Engine  
**Date:** November 2025

---

## 1. Application Description

This assignment involves deploying a Python Flask web application to Google Cloud Platform's App Engine. The application is a simple but functional web service that displays information about the deployment and demonstrates cloud computing concepts.

### Application Features:

- **Web Interface:** A modern, responsive HTML interface with CSS styling
- **Student Information Display:** Shows student name, registration number, and course details
- **Real-time Information:** Displays current server time and deployment environment
- **Health Check Endpoint:** Provides a `/health` endpoint for monitoring application status
- **Environment Detection:** Automatically detects whether running in development or production (App Engine)

### Technical Stack:

- **Backend Framework:** Python Flask 3.0.2
- **Runtime:** Python 3.12
- **Platform:** Google App Engine Standard Environment
- **Configuration:** YAML-based app configuration

### Application Structure:

```
helloworld/
├── main.py          # Flask application with routes
├── app.yaml         # App Engine configuration
└── requirements.txt # Python dependencies
```

---

## 2. Challenges Faced During Deployment and Solutions

### Challenge 1: Understanding App Engine Configuration

**Problem:** Initially, understanding the `app.yaml` file structure and required configurations was confusing.

**Solution:** 
- Referenced the official Google Cloud documentation for App Engine Python 3 standard environment
- Studied the codelab tutorial examples
- Configured proper runtime (python312), scaling settings, and environment variables

### Challenge 2: Local Testing vs. Production Differences

**Problem:** Ensuring the application works both locally and in the production environment.

**Solution:**
- Used environment variable detection (`GAE_ENV`) to distinguish between local and production
- Tested locally using Flask's development server before deployment
- Implemented proper error handling and graceful degradation

### Challenge 3: Flask Route Decorators

**Problem:** Understanding the difference between `@app.route()` and `@app.get()` decorators.

**Solution:**
- Used `@app.route()` for broader compatibility across Flask versions
- Ensured routes are properly defined for both GET requests and health checks

### Challenge 4: Deployment Process

**Problem:** Understanding the complete deployment workflow from local development to production.

**Solution:**
- Followed the step-by-step codelab tutorial
- Used `gcloud app deploy` command with proper project configuration
- Verified deployment status using `gcloud app describe`

### Challenge 5: HTML Content Rendering

**Problem:** Ensuring proper HTML rendering with embedded CSS and dynamic content.

**Solution:**
- Used Python string formatting to inject dynamic values (time, environment)
- Implemented inline CSS for better portability
- Tested HTML output in different browsers

---

## 3. Screenshots

### Screenshot 1: Local Development Environment

**[INSERT SCREENSHOT HERE]**
- *Screenshot showing the application running locally on localhost:8080*
- *To capture: Run `python main.py` and take a screenshot of the browser showing the application*

### Screenshot 2: Google Cloud Console - Project Overview

**[INSERT SCREENSHOT HERE]**
- *Screenshot of the GCP Console showing the project dashboard*
- *To capture: Go to Google Cloud Console → Your Project → Dashboard*

### Screenshot 3: App Engine Deployment

**[INSERT SCREENSHOT HERE]**
- *Screenshot showing the deployment process in Cloud Shell or terminal*
- *To capture: Run `gcloud app deploy` and capture the deployment output*

### Screenshot 4: Deployed Application on App Engine

**[INSERT SCREENSHOT HERE]**
- *Screenshot of the live application running on App Engine URL*
- *To capture: Visit the deployed URL (e.g., https://YOUR_PROJECT_ID.appspot.com) and take a screenshot*

### Screenshot 5: App Engine Versions in Console

**[INSERT SCREENSHOT HERE]**
- *Screenshot of App Engine versions page showing the deployed version*
- *To capture: Go to App Engine → Versions in Google Cloud Console*

---

## 4. Summary of Learning

### Technical Skills Acquired:

1. **Google Cloud Platform Setup:**
   - Created and configured a GCP project
   - Installed and configured Google Cloud SDK
   - Authenticated using `gcloud auth login`

2. **App Engine Configuration:**
   - Learned YAML configuration syntax for App Engine
   - Understood runtime versions and environment settings
   - Configured automatic scaling and instance classes

3. **Flask Web Development:**
   - Built a web application using Python Flask framework
   - Implemented routes and HTTP handlers
   - Created dynamic HTML content with embedded CSS

4. **Deployment Process:**
   - Deployed applications to cloud platforms
   - Used command-line tools for deployment (`gcloud app deploy`)
   - Monitored deployment status and logs

5. **Cloud Computing Concepts:**
   - Understood Platform-as-a-Service (PaaS) model
   - Learned about serverless application deployment
   - Experienced automatic scaling and load balancing

### Key Takeaways:

- **Cloud Deployment is Accessible:** Modern cloud platforms like Google App Engine make it relatively straightforward to deploy web applications without managing servers directly.

- **Configuration is Critical:** The `app.yaml` file is essential for defining how the application runs in the cloud environment, including scaling, resources, and environment variables.

- **Local Testing is Important:** Testing applications locally before deployment saves time and helps catch errors early.

- **Documentation is Your Friend:** The Google Cloud documentation and codelabs provide excellent step-by-step guidance for beginners.

- **Version Control:** Keeping track of application versions and configurations helps in debugging and rollback scenarios.

### Challenges Overcome:

- Initial confusion with cloud platform concepts was resolved through hands-on practice
- Understanding the deployment workflow required multiple iterations
- Learning to read and interpret deployment logs was crucial for troubleshooting

### Future Improvements:

- Add database integration (Cloud Firestore or Cloud SQL)
- Implement user authentication
- Add more interactive features and endpoints
- Implement proper logging and monitoring
- Add unit tests and CI/CD pipeline

---

## 5. Deployment Instructions

### Prerequisites:
1. Google Cloud Platform account
2. Google Cloud SDK installed
3. Python 3.12 installed locally

### Steps to Deploy:

1. **Set up GCP Project:**
   ```bash
   gcloud config set project YOUR_PROJECT_ID
   ```

2. **Navigate to Application Directory:**
   ```bash
   cd helloworld
   ```

3. **Test Locally:**
   ```bash
   python main.py
   ```
   Visit `http://localhost:8080` to verify the application works

4. **Deploy to App Engine:**
   ```bash
   gcloud app deploy
   ```

5. **View Deployed Application:**
   ```bash
   gcloud app browse
   ```

### Application URL:
After deployment, the application will be available at:
```
https://YOUR_PROJECT_ID.appspot.com
```

---

## Conclusion

This assignment provided hands-on experience with cloud deployment using Google Cloud Platform's App Engine. Through this project, I gained practical knowledge of deploying web applications to the cloud, configuring cloud services, and understanding the deployment workflow. The experience has been valuable in understanding modern cloud computing practices and will serve as a foundation for more advanced cloud development projects.

---

**End of Report**

