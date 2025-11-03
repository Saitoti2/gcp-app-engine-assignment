# Screenshot Guide for Assignment Report

This guide helps you capture the required screenshots for your assignment report.

## Screenshot 1: Local Development Environment

**What to capture:**
- Your browser showing the application running at `http://localhost:8080`
- The terminal/command prompt showing `python main.py` running

**Steps:**
1. Open terminal
2. Navigate to `helloworld` directory
3. Run `python main.py`
4. Open browser to `http://localhost:8080`
5. Take screenshot showing both the browser and terminal

**What it should show:**
- Browser displaying the colorful application page
- Terminal showing Flask server running

---

## Screenshot 2: Google Cloud Console - Project Overview

**What to capture:**
- Google Cloud Console dashboard showing your project

**Steps:**
1. Go to https://console.cloud.google.com
2. Select your project
3. Navigate to Dashboard or Project Overview
4. Take a screenshot showing:
   - Project name/ID at the top
   - Project dashboard/home page

**What it should show:**
- Your GCP project information
- Project dashboard overview

---

## Screenshot 3: App Engine Deployment Process

**What to capture:**
- Terminal/Cloud Shell showing the deployment command and output

**Steps:**
1. Open terminal or Cloud Shell
2. Navigate to `helloworld` directory
3. Run `gcloud app deploy`
4. Take screenshot showing:
   - The command being executed
   - Deployment progress/output
   - "Deployment successful" message

**What it should show:**
- Deployment command output
- Success confirmation

---

## Screenshot 4: Deployed Application on App Engine

**What to capture:**
- Your browser showing the live application from App Engine

**Steps:**
1. After deployment, get your App Engine URL:
   ```bash
   gcloud app browse
   ```
   Or visit: `https://YOUR_PROJECT_ID.appspot.com`
2. Open the URL in your browser
3. Take screenshot showing the deployed application

**What it should show:**
- The same application interface but running on App Engine
- URL bar showing the App Engine domain (appspot.com)

---

## Screenshot 5: App Engine Versions in Console

**What to capture:**
- Google Cloud Console showing App Engine versions

**Steps:**
1. Go to Google Cloud Console
2. Navigate to: **App Engine** → **Versions**
3. Take screenshot showing:
   - List of deployed versions
   - Version details (traffic allocation, instances, etc.)

**What it should show:**
- App Engine versions page
- Your deployed version(s)
- Version information and status

---

## Tips for Better Screenshots:

1. **Use full screen** or large windows for clarity
2. **Include relevant context** (URL bar, menu items, etc.)
3. **Use browser zoom** if text is too small
4. **Crop unnecessary parts** but keep important information
5. **Save as PNG or JPG** with clear filenames
6. **Label screenshots** if needed (e.g., "Screenshot 1: Local Development")

## Adding Screenshots to Report:

### Option 1: Insert Images Directly
- Save screenshots in the same directory
- Reference them in markdown: `![Description](screenshot1.png)`

### Option 2: Use Image Markers
- Add screenshots to the report document
- Update `ASSIGNMENT_REPORT.md` replacing `[INSERT SCREENSHOT HERE]`

### Option 3: Convert to PDF
- If submitting as PDF, you can paste screenshots directly into the document

---

## Quick Checklist:

- [ ] Local development screenshot
- [ ] GCP Console project screenshot
- [ ] Deployment process screenshot
- [ ] Deployed application screenshot
- [ ] App Engine versions screenshot

All screenshots should be clear, readable, and show the relevant information!

