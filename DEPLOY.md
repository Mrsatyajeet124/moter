# Deploying Your Website to GitHub

It seems that **Git is not installed** on your computer, so I couldn't automatically push the code for you.

To upload your website to GitHub, follow these steps:

## Step 1: Install Git
1. Download Git from [git-scm.com](https://git-scm.com/downloads).
2. Install it (just click "Next", "Next", ... "Finish").
3. Restart your computer (or close and reopen your terminal/VS Code).

## Step 2: Initialize and Push
Once Git is installed, open your terminal (Command Prompt or PowerShell) in the `Moter` folder and run these commands one by one:

```powershell
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/Mrsatyajeet124/moter.git
git push -u origin main
```

> [!NOTE]
> When you run `git push`, it might ask for your GitHub username and password (or a Personal Access Token).

## Troubleshooting
- If `git remote add origin` says "remote origin already exists", run:
  ```powershell
  git remote set-url origin https://github.com/Mrsatyajeet124/moter.git
  ```
- If you see any errors, make sure you are in the correct folder: `c:\Users\s s\Desktop\Moter`.
