
# 🚀 Git & GitHub Collaboration Guide

## 1️⃣ Initial Setup (Only Done Once Per Person)
Each teammate must set up Git on their machine.

### Step 1: Create a project folder and clone the Repository (Only do this once)
#### Xampp should be installed in C:\xampp
#### Composer should be installed
```sh
cd C:\xampp\htdocs
git clone https://github.com/PrinceKumar101/ca2_project.git 
cd ca2_project
npm install
composer install
touch .env (Or just create a file .env in root directory)
npm run dev (To start your script for Tailwind css)
"<link href="./assets/css/output.css" rel="stylesheet">" must add this line inside your files to use
 tailwind css this path is relative to index.php must adjust according to file location
```

### Step 2: Set Your Name and Email (Git needs this for commits)
```sh
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

## 2️⃣ Adding Code (Feature Development)
Whenever you start working on a new task, follow these steps:

### Step 1: Pull the Latest Code from `main`
Always make sure you are working with the most up-to-date version of `main` before starting new work.
```sh
git checkout main
git pull origin main  # Pull the latest changes from GitHub
```

### Step 2: Create a New Branch for Your Task
Never work directly on `main`. Instead, create a feature branch:
```sh
git checkout -b feature-branch-name
```
Replace `feature-branch-name` with something descriptive, like `feature-login`.

### Step 3: Write Code and Save Changes
Modify files as needed. Then, check which files were changed:
```sh
git status
```

### Step 4: Stage and Commit Changes
Once you're happy with the changes:
```sh
git add .  # Stage all modified files
git commit -m "Short description of changes"
```

### Step 5: Push Your Branch to GitHub
```sh
git push origin feature-branch-name
```
Now your branch is on GitHub, and you can create a Pull Request (PR).

---

## 3️⃣ Creating a Pull Request (PR)
1. Go to **GitHub → Your Repo → "Pull Requests"**
2. Click **"New Pull Request"**
3. Select **feature-branch-name** and compare it with **main**
4. Add a title and a description of the changes
5. Click **"Create Pull Request"**

Now, other teammates can review your code before merging.

---

## 4️⃣ Merging the PR to `main`
1. Wait for at least one teammate to review the PR.
2. If no conflicts exist, click **"Merge Pull Request"** on GitHub.
3. After merging, delete the old feature branch:
```sh
git branch -d feature-branch-name  # Delete locally
git push origin --delete feature-branch-name  # Delete on GitHub
```

---

## 5️⃣ Keeping Your Local Code Updated (Avoiding Conflicts)
Every time before starting new work or pushing code, update your local `main` branch:

### Step 1: Switch to `main` and Pull Latest Code
```sh
git checkout main
git pull origin main
```

### Step 2: Update Your Feature Branch
If you've already started working and `main` has new changes, bring them into your branch:
```sh
git checkout feature-branch-name
git merge main  # Merge the latest main into your branch
```
If there’s a conflict, Git will show you which files need to be fixed manually.

---

## 6️⃣ Handling Merge Conflicts
If a conflict happens:
1. Open the conflicting file. Git marks the conflicting lines like this:
```txt
<<<<<<< HEAD
Your version of the code
=======
Someone else's version
>>>>>>> main
```
2. Manually keep the correct code and delete the Git markers (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Stage and commit the resolved file:
```sh
git add conflict-file.txt
git commit -m "Resolved merge conflict in conflict-file.txt"
```
4. Push the branch again:
```sh
git push origin feature-branch-name
```

---

## 7️⃣ Summary of Precautions
- **Always create a new branch for a feature** — never work directly on `main`.
- **Always pull the latest `main` before starting or merging work.**
- **Always push to GitHub before creating a PR.**
- **Always resolve merge conflicts locally before pushing.**
- **Delete old branches after merging to keep the repo clean.**

---

## 8️⃣ Quick Command Cheat Sheet

| Action                           | Command                                         |
|----------------------------------|-------------------------------------------------|
| **Clone repo**                   | `git clone <repo-url>`                          |
| **Create branch**                | `git checkout -b branch-name`                   |
| **Switch branch**                | `git checkout branch-name`                      |
| **Add files**                    | `git add .`                                     |
| **Commit changes**               | `git commit -m "message"`                       |
| **Push branch**                  | `git push origin branch-name`                   |
| **Pull latest `main`**           | `git checkout main && git pull origin main`     |
| **Merge `main` into your branch**| `git checkout feature-branch && git merge main` |
| **Delete local branch**          | `git branch -d branch-name`                     |
| **Delete remote branch**         | `git push origin --delete branch-name`          |
| **Stash changes without commit** | `git stash`                                     |
| **Bring back stashed changes**   | `git stash pop`                                 |
| **Stash untracked files**        | `git stash -u`                                  |
| **Apply specific stash with current changes**         | `git stash apply`                               |
| **hello there|huu
