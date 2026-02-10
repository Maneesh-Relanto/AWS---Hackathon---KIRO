# Git Commands for Hackathon Submission

## Quick Reference Guide

---

## Step 1: Initialize Git Repository

```bash
# Navigate to your project folder (if not already there)
cd path/to/your/project

# Initialize git
git init

# Check status
git status
```

---

## Step 2: Add Files to Git

```bash
# Add all files
git add .

# Or add specific files
git add requirements.md design.md README.md

# Verify files are staged
git status
```

---

## Step 3: Create First Commit

```bash
# Commit with meaningful message
git commit -m "Initial submission: AI for Retail, Commerce & Market Intelligence - AI for Bharat 2026"

# Verify commit
git log
```

---

## Step 4: Create GitHub Repository

### Option A: Using GitHub Website
1. Go to https://github.com
2. Click "+" icon → "New repository"
3. Repository name: `ai-for-retail-bharat-2026` (or your choice)
4. Description: "AI-powered platform for Indian retail - AI for Bharat Hackathon 2026"
5. Choose "Public"
6. **DO NOT** initialize with README (we already have one)
7. Click "Create repository"
8. Copy the repository URL (e.g., `https://github.com/yourusername/ai-for-retail-bharat-2026.git`)

### Option B: Using GitHub CLI (if installed)
```bash
gh repo create ai-for-retail-bharat-2026 --public --description "AI-powered platform for Indian retail - AI for Bharat Hackathon 2026"
```

---

## Step 5: Connect Local Repository to GitHub

```bash
# Add remote origin (replace with your actual GitHub URL)
git remote add origin https://github.com/yourusername/ai-for-retail-bharat-2026.git

# Verify remote
git remote -v

# Rename branch to main (if needed)
git branch -M main
```

---

## Step 6: Push to GitHub

```bash
# Push to GitHub
git push -u origin main

# If you encounter authentication issues, you may need to:
# 1. Use GitHub Personal Access Token instead of password
# 2. Or use SSH key authentication
```

---

## Step 7: Verify on GitHub

1. Go to your repository URL in browser
2. Verify all files are visible:
   - requirements.md
   - design.md
   - README.md
   - PRESENTATION_OUTLINE.md
   - SUBMISSION_CHECKLIST.md
   - PROJECT_SUMMARY.md
   - GIT_COMMANDS.md
3. Check that README.md displays properly on the main page
4. Verify all markdown formatting is correct

---

## Common Issues & Solutions

### Issue 1: Authentication Failed
**Solution**: Use Personal Access Token
```bash
# Generate token at: https://github.com/settings/tokens
# Use token as password when prompted
```

### Issue 2: Remote Already Exists
**Solution**: Remove and re-add
```bash
git remote remove origin
git remote add origin https://github.com/yourusername/your-repo.git
```

### Issue 3: Branch Name Mismatch
**Solution**: Rename branch
```bash
git branch -M main
```

### Issue 4: Large Files
**Solution**: Check file sizes
```bash
# List file sizes
ls -lh

# If any file > 100MB, consider compressing or using Git LFS
```

---

## Additional Git Commands (If Needed)

### Make Changes After Initial Push
```bash
# Make your changes to files

# Stage changes
git add .

# Commit changes
git commit -m "Update: [describe your changes]"

# Push changes
git push
```

### Create .gitignore (Optional)
```bash
# Create .gitignore file
echo "node_modules/" > .gitignore
echo ".env" >> .gitignore
echo "*.log" >> .gitignore

# Add and commit
git add .gitignore
git commit -m "Add .gitignore"
git push
```

### View Commit History
```bash
# View all commits
git log

# View compact history
git log --oneline

# View last 5 commits
git log -5
```

### Check Repository Status
```bash
# Check current status
git status

# Check remote URL
git remote -v

# Check branch
git branch
```

---

## GitHub Repository Setup Checklist

After pushing to GitHub, verify:

- [ ] All 7 files are visible in repository
- [ ] README.md displays properly on main page
- [ ] Repository is set to "Public"
- [ ] Repository has a description
- [ ] Repository has relevant tags (ai, retail, hackathon, india)
- [ ] All markdown files render correctly
- [ ] No sensitive information (API keys, passwords) in files
- [ ] Repository URL is accessible

---

## Enhancing Your GitHub Repository (Optional)

### Add Topics/Tags
1. Go to repository page
2. Click "Add topics"
3. Add: `ai`, `machine-learning`, `retail`, `india`, `hackathon`, `ai-for-bharat`

### Add Repository Description
1. Go to repository page
2. Click "Edit" next to About section
3. Add: "AI-powered platform empowering 12M+ Indian kirana stores with intelligent inventory management, market intelligence, and customer insights. Built for AI for Bharat 2026 Hackathon."

### Create Repository Banner (Optional)
1. Create an image (1280x640px) with project name and key features
2. Add to repository as `banner.png`
3. Reference in README.md: `![Banner](banner.png)`

---

## Final Submission Steps

1. **Copy Repository URL**
   ```
   https://github.com/yourusername/ai-for-retail-bharat-2026
   ```

2. **Test URL in Incognito/Private Browser**
   - Ensure repository is publicly accessible
   - Verify all files are visible

3. **Submit on Hackathon Portal**
   - Go to: https://vision.hack2skill.com/event/ai-for-bharat/dashboard/submissions
   - Paste GitHub repository URL
   - Upload presentation PDF
   - Fill in all required fields
   - Submit!

---

## Quick Command Summary

```bash
# Complete workflow in one go
git init
git add .
git commit -m "Initial submission: AI for Retail - AI for Bharat 2026"
git remote add origin https://github.com/yourusername/your-repo.git
git branch -M main
git push -u origin main
```

---

## Troubleshooting

### Can't Push to GitHub?
1. Check internet connection
2. Verify GitHub credentials
3. Ensure repository exists on GitHub
4. Check if remote URL is correct: `git remote -v`

### Files Not Showing on GitHub?
1. Verify files are committed: `git log`
2. Check if push was successful
3. Refresh GitHub page
4. Clear browser cache

### Need to Update Files?
```bash
# Edit your files
git add .
git commit -m "Update: [what you changed]"
git push
```

---

## Support Resources

- **Git Documentation**: https://git-scm.com/doc
- **GitHub Guides**: https://guides.github.com
- **GitHub Support**: https://support.github.com

---

**You're all set! Follow these steps and your submission will be on GitHub in minutes.** 🚀

**Pro Tip**: Take a screenshot of your GitHub repository after pushing - it's proof of submission timestamp!
