# Basic Git Commands Cheat Sheet

This README provides an overview of essential Git commands for beginners. Each command includes a brief description and example usage.

---

## 1. `git status`
**Description:**  
Shows the current state of the working directory and staging area. Use this to see what files are changed, staged, or untracked.

**Example:**
```sh
git status
```

---

## 2. `git init`
**Description:**  
Initializes a new Git repository in the current directory.

**Example:**
```sh
git init
```

---

## 3. `git clone`
**Description:**  
Creates a copy of an existing remote repository on your local machine.

**Example:**
```sh
git clone https://github.com/octocat/Hello-World.git
```

---

## 4. `git add`
**Description:**  
Stages changes in your working directory for the next commit.

**Example:**
```sh
git add README.md        # Add a specific file
git add .                # Add all changes in the current directory
```

---

## 5. `git commit`
**Description:**  
Records staged changes to the repository history. Always use a meaningful commit message.

**Example:**
```sh
git commit -m "Update README with installation instructions"
```

---

## 6. `git push`
**Description:**  
Uploads local commits to a remote repository.

**Example:**
```sh
git push origin main
```

---

## 7. `git pull`
**Description:**  
Fetches and merges changes from a remote repository into your current branch.

**Example:**
```sh
git pull origin main
```

---

## Summary Table

| Command        | Purpose                                              | Example Usage                       |
|----------------|------------------------------------------------------|-------------------------------------|
| `git status`   | Show current repo status                             | `git status`                        |
| `git init`     | Initialize a new repo                                | `git init`                          |
| `git clone`    | Clone a repo from remote                             | `git clone https://github.com/...`  |
| `git add`      | Stage changes for commit                             | `git add file.txt`                  |
| `git commit`   | Save staged changes with a message                   | `git commit -m "message"`           |
| `git push`     | Upload changes to remote                             | `git push origin main`              |
| `git pull`     | Download & merge changes from remote                 | `git pull origin main`              |

---

## Need More Help?
Refer to the [official Git documentation](https://git-scm.com/doc) for advanced commands and workflows.
