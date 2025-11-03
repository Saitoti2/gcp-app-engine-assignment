# GitHub Assignment - Step-by-Step Instructions

## Your GitHub Username: **Saitoti2**

## Step 1: Create a GitHub Repository (Web Interface)

1. Go to https://github.com and sign in with your account (Saitoti2)
2. Click the **"+"** icon in the top right corner
3. Select **"New repository"**
4. Fill in the repository details:
   - **Repository name:** `gcp-app-engine-assignment` (or any name you prefer)
   - **Description:** "Python Flask Application deployed on Google Cloud App Engine - CPP 3102 Assignment"
   - **Visibility:** Choose **Public** or **Private** (Public recommended for assignment)
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)
5. Click **"Create repository"**

## Step 2: Push Your Code Using Git Bash

After creating the repository, GitHub will show you commands. Use these commands:

### Option A: If repository is empty (no README initialized)

```bash
# Navigate to your project directory
cd "/Users/saitoti/Downloads/23:05817 SAITOTI NJAPIT"

# Make initial commit (if not already done)
git commit -m "Initial commit: GCP App Engine Assignment"

# Add the remote repository (replace YOUR_REPO_NAME with your actual repo name)
git remote add origin https://github.com/Saitoti2/YOUR_REPO_NAME.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

### Option B: If you already have commits

```bash
# Navigate to your project directory
cd "/Users/saitoti/Downloads/23:05817 SAITOTI NJAPIT"

# Add the remote repository
git remote add origin https://github.com/Saitoti2/YOUR_REPO_NAME.git

# Push to GitHub
git push -u origin main
```

## Step 3: Verify Your Repository

1. Go to your GitHub repository page: `https://github.com/Saitoti2/YOUR_REPO_NAME`
2. Verify that all files are uploaded:
   - ✅ `README.md` (main repository description)
   - ✅ `helloworld/` folder with all application files
   - ✅ `ASSIGNMENT_REPORT.md`
   - ✅ `DEPLOYMENT_INSTRUCTIONS.md`
   - ✅ Other documentation files

## Common Issues and Solutions

### Issue: "fatal: remote origin already exists"
**Solution:**
```bash
git remote remove origin
git remote add origin https://github.com/Saitoti2/YOUR_REPO_NAME.git
```

### Issue: Authentication failed
**Solution:**
- Use a Personal Access Token instead of password
- Go to GitHub Settings → Developer settings → Personal access tokens
- Generate new token with `repo` permissions
- Use the token as password when prompted

### Issue: "branch main does not exist"
**Solution:**
```bash
git branch -M main
# or
git checkout -b main
```

### Issue: Need to configure Git user (first time)
**Solution:**
```bash
git config --global user.name "Saitoti2"
git config --global user.email "your-email@example.com"
```

## Quick Reference Commands

```bash
# Check repository status
git status

# See what files will be committed
git status

# Add all changes
git add .

# Commit changes
git commit -m "Your commit message"

# Push to GitHub
git push origin main

# View remote repositories
git remote -v

# Clone a repository (for reference)
git clone https://github.com/Saitoti2/YOUR_REPO_NAME.git
```

## Your Repository Link Format

After completing the steps, your repository link will be:
```
https://github.com/Saitoti2/YOUR_REPO_NAME
```

**Copy this link and submit it in your assignment submission box.**

## What Files Are Included

Your repository contains:
- ✅ Complete Flask application (`helloworld/` folder)
- ✅ Assignment report with all sections
- ✅ Deployment instructions
- ✅ Comprehensive README.md with project description
- ✅ All documentation files

## Next Steps

1. ✅ Create repository on GitHub
2. ✅ Push code using Git Bash commands above
3. ✅ Verify all files are uploaded
4. ✅ Copy your repository URL
5. ✅ Submit the URL in your assignment submission

---

**Note:** Make sure to replace `YOUR_REPO_NAME` with the actual name of the repository you created on GitHub.

