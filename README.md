# 🚀 Git Practice Project

This repository documents my complete hands-on journey of learning **Git and GitHub** using **Visual Studio Code**.

---

## 📌 What I Learned

* Initializing a Git repository
* Tracking files and making commits
* Understanding Git workflow
* Creating and switching branches
* Merging branches
* Handling merge conflicts
* Connecting to GitHub
* Pushing code to a remote repository

---

## 🧠 Git Workflow (Core Concept)

Every Git operation follows this cycle:

```
Edit → git status → git add → git commit
```

---

## ⚙️ Step-by-Step Commands Used

### 🔹 1. Initialize Git Repository

```bash
git init
```

👉 Starts a new Git repository in the folder.

---

### 🔹 2. Check Repository Status

```bash
git status
```

👉 Shows current state (modified, staged, committed files).

---

### 🔹 3. Add Files to Staging Area

```bash
git add .
```

👉 Adds all files to staging (ready to commit).

```bash
git add hello.txt
```

👉 Adds a specific file.

---

### 🔹 4. Commit Changes

```bash
git commit -m "First commit"
```

👉 Saves a snapshot of changes.

---

### 🔹 5. View Commit History

```bash
git log --oneline
```

👉 Shows concise commit history.

---

### 🔹 6. Create a Branch

```bash
git branch feature1
```

👉 Creates a new branch.

---

### 🔹 7. Switch Branch

```bash
git checkout feature1
```

👉 Moves to another branch.

OR (modern way):

```bash
git checkout -b feature1
```

👉 Creates + switches in one step.

---

### 🔹 8. Merge Branch

```bash
git checkout main
git merge feature1
```

👉 Merges feature branch into main.

---

### 🔹 9. Handle Merge Conflict ⚔️

When conflict occurs:

```bash
git merge feature2
```

Git shows conflict markers:

```
<<<<<<< HEAD
(Main branch code)
=======
(Feature branch code)
>>>>>>> feature2
```

👉 Fix manually, then:

```bash
git add .
git commit -m "resolved merge conflict"
```

---

### 🔹 10. Connect to GitHub

```bash
git remote add origin https://github.com/JiveshCodes/Git-prac.git
```

👉 Links local repo to GitHub.

---

### 🔹 11. Push to GitHub 🌍

```bash
git push -u origin main
```

👉 Uploads code to GitHub.

---

## ⚠️ Mistakes & Learnings

### ❌ Wrong Command

```bash
git add.hello.txt
```

👉 Error: not a valid command

✅ Correct:

```bash
git add hello.txt
```

---

### ❌ Missing Space

```bash
git add.
```

✅ Correct:

```bash
git add .
```

---

### 🔴 Merge Conflict Confusion

* Learned how Git marks conflicts
* Understood how to manually resolve them
* Used VS Code merge tools

---

## 🌿 Branching Concept

* `main` → stable version
* `feature1`, `feature2` → development branches

👉 Changes in branches do not affect main until merged.

---

## 🔀 Merge Types

* **Fast-forward merge** → when no conflict
* **Manual merge** → when conflict occurs

---

## 📂 Project Structure

```
Git-prac/
│── hello.txt
│── README.md
```

---

## 📈 Final Outcome

* Successfully created a Git project
* Practiced real-world branching workflow
* Resolved merge conflicts
* Pushed project to GitHub

---

## 🙌 Author

**JiveshCodes**

---

## 💡 Future Improvements

* Learn Pull Requests (PR)
* Explore Git rebase
* Work on real collaborative projects

---

## ⭐ Conclusion

This project helped me move from **Git beginner → confident user** by practicing real-world workflows step-by-step.

---
