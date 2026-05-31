# Git Help

## Initial Setup

Configure your Git username and email:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## Create Repository

Initialize a new Git repository:

```bash
git init
```

---

## Clone Repository

Clone an existing repository from GitHub:

```bash
git clone <repository-url>
```

Example:

```bash
git clone https://github.com/user/project.git
```

---

## Check Status

View the current status of your repository:

```bash
git status
```

---

## Add Files

Add files to the staging area:

```bash
git add .
git add <file-name>
```

Examples:

```bash
git add .
git add app.rb
```

---

## Commit Changes

Save staged changes to Git history:

```bash
git commit -m "Your message"
```

Example:

```bash
git commit -m "Added user authentication"
```

---

## Connect Remote Repository

Connect your local repository to GitHub:

```bash
git remote add origin <repository-url>
```

Example:

```bash
git remote add origin https://github.com/user/project.git
```

---

## Push Changes

Push code to GitHub:

```bash
git push -u origin main
```

After the first push:

```bash
git push
```

---

## Pull Latest Changes

Download and merge the latest changes from GitHub:

```bash
git pull origin main
```

---

## Branches

Create and switch branches:

```bash
git branch
git checkout -b feature-branch
git switch feature-branch
```

---

## Merge Branches

Merge a feature branch into main:

```bash
git checkout main
git merge feature-branch
```

---

## View History

Display commit history:

```bash
git log --oneline
```

Detailed history:

```bash
git log
```

---

## Undo Last Commit (Keep Changes)

Remove the last commit but keep the changes:

```bash
git reset --soft HEAD~1
```

---

## Discard Local Changes

Discard uncommitted changes:

```bash
git restore <file-name>
```

Discard all changes:

```bash
git restore .
```

---

## Helpful Workflow

Daily Git workflow:

```bash
git status
git add .
git commit -m "message"
git push
```
