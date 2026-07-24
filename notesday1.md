# 📚 Git & GitHub Notes — Day 1

## 🎯 Objective
Learn the basics of Git and GitHub and upload my first local project to GitHub.

---

# What is Git?

Git is a **Version Control System (VCS)**.

It helps developers:
- Track file changes
- Save project history
- Collaborate with others
- Restore previous versions

---

# What is GitHub?

GitHub is a cloud platform that hosts Git repositories.

It is used for:
- Project backup
- Collaboration
- Portfolio
- Open Source Contributions

---

# Important Terminologies

## Repository (Repo)
A folder that contains project files and is managed by Git.

### Local Repository
Repository stored on my computer.

### Remote Repository
Repository stored on GitHub.

---

## Version Control

A system that records every change made in a project.

---

## Commit

A snapshot of the project at a particular point in time.

Think of it as:
> Saving the game's progress.

---

## Branch

A separate line of development.

Examples:
- main
- master
- feature-login

---

## main

The default branch in modern Git repositories.

---

## master

Older default branch used in Git repositories.

---

## origin

The default name of the remote GitHub repository.

Example:

origin → GitHub Repository

---

## Push

Uploads local commits to GitHub.

Direction:

Local → GitHub

---

## Pull

Downloads changes from GitHub.

Direction:

GitHub → Local

---

## Clone

Downloads an existing GitHub repository to a new computer.

---

## README.md

The documentation file of a project.

It usually contains:
- Project name
- Description
- Features
- Installation steps
- Usage

---

## .gitignore

A file that tells Git which files or folders should NOT be uploaded.

Examples:
- venv/
- __pycache__/
- .env

---

# Git Workflow

Working Directory
↓
Staging Area
↓
Commit
↓
Local Repository
↓
Push
↓
GitHub Repository

---

# Commands Learned Today

```bash
git status
```

Shows the current status of the repository.

---

```bash
git remote -v
```

Shows connected remote repositories.

---

```bash
git remote add origin <repository-url>
```

Connects the local repository with GitHub.

---

```bash
git push -u origin master
```

Uploads the local project to GitHub.

---

# Project Created

Repository:
data-analysis-journey

Project:
analyst-kickoff

Files:
- README.md
- hello.py
- .gitignore

---

# Key Learnings

✅ Git is a Version Control System.

✅ GitHub is a cloud platform for Git repositories.

✅ A repository stores project files.

✅ Commits create project history.

✅ Push uploads local changes.

✅ Pull downloads remote changes.

✅ README.md explains the project.

✅ .gitignore prevents unnecessary files from being uploaded.

---

# Day 1 Achievement

🎉 Successfully connected Git with GitHub and uploaded my first project.
