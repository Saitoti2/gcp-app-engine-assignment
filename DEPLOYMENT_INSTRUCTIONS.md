# Deployment Instructions for Google App Engine

## Quick Start Guide

### Step 1: Prerequisites Check

Before deploying, ensure you have:
- ✅ Google Cloud Platform account (free tier available)
- ✅ Google Cloud SDK installed (`gcloud --version`)
- ✅ Python 3.12 installed
- ✅ A GCP project created

### Step 2: Install Google Cloud SDK (if not installed)

**macOS:**
```bash
brew install --cask google-cloud-sdk
```

**Linux:**
```bash
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
```

**Windows:**
Download and install from: https://cloud.google.com/sdk/docs/install

### Step 3: Authenticate and Set Up Project

```bash
# Login to Google Cloud
gcloud auth login

# List available projects
gcloud projects list

# Set your project (replace YOUR_PROJECT_ID with your actual project ID)
gcloud config set project YOUR_PROJECT_ID

# Enable App Engine API
gcloud app create --region=us-central
```

### Step 4: Test Locally

```bash
# Navigate to the application directory
cd helloworld

# Create a virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the application locally
python main.py
```

Visit `http://localhost:8080` in your browser to verify the application works.

### Step 5: Deploy to App Engine

```bash
# Make sure you're in the helloworld directory
cd helloworld

# Deploy the application
gcloud app deploy

# Follow the prompts:
# - Confirm deployment (Y)
# - Wait for deployment to complete
```

### Step 6: View Your Deployed Application

```bash
# Open the application in your browser
gcloud app browse

# Or visit directly:
# https://YOUR_PROJECT_ID.appspot.com
```

### Step 7: View Logs

```bash
# View application logs
gcloud app logs tail -s default

# View specific version logs
gcloud app versions list
gcloud app logs read VERSION_ID
```

## Troubleshooting

### Issue: "Permission denied" error
**Solution:** Ensure you're logged in: `gcloud auth login`

### Issue: "Project not found"
**Solution:** Verify your project ID: `gcloud config get-value project`

### Issue: "App Engine not enabled"
**Solution:** Enable App Engine: `gcloud app create --region=us-central`

### Issue: Deployment fails
**Solution:** 
- Check `app.yaml` syntax
- Verify Python version compatibility
- Review logs: `gcloud app logs tail -s default`

## File Structure

```
helloworld/
├── main.py          # Flask application
├── app.yaml         # App Engine configuration
└── requirements.txt # Python dependencies
```

## Useful Commands

```bash
# View application info
gcloud app describe

# List all versions
gcloud app versions list

# View specific version
gcloud app versions describe VERSION_ID

# Stop a version
gcloud app versions stop VERSION_ID

# Delete a version
gcloud app versions delete VERSION_ID

# View logs
gcloud app logs tail -s default
```

## Next Steps

After successful deployment:
1. Take screenshots of your deployed application
2. Update the report with your application URL
3. Test all endpoints (`/` and `/health`)
4. Monitor logs for any errors

## Support Resources

- [App Engine Python 3 Documentation](https://cloud.google.com/appengine/docs/standard/python3)
- [Codelab Tutorial](https://codelabs.developers.google.com/codelabs/cloud-app-engine-python3#0)
- [Flask Documentation](https://flask.palletsprojects.com/)

