
# Git & GitLab Practical Assignment
---

# Assignment Overview

This assignment is an overview of Git, GitHub, and GitLab practical execution. It explains all tasks from basic to advanced levels in a step-by-step manner. The commands used and screenshots provided make it easy to understand and reproduce each operation.

---


# Task 1: Create GitHub Repository

Created a public GitHub repository named **git-practice-task**.

Initialize the repository with a README file.

Keep the repository public


### Screenshot

![Task 3](screenshots/task3.png)
---

# Task 2: Clone Repository

Cloned the repository to the local machine.

Verify that the repository is successfully cloned.

Navigate into the project directory.

### Commands Used

```bash
git clone <repository-url>
cd git-practice-task
```

### Screenshot

![Task 2](screenshots/task1.png)

---

# Task 3: Update README

Updated README.md with assignment information.

Commit the changes with an appropriate commit message.

Push the changes to GitHub.

### Commands Used

```bash
git add README.md
git commit -m "Updated README file"
git push origin main
```
### Screenshot

![Task 4](screenshots/task4.png)

---

# Task 4: Create feature-A Branch

Created feature-A branch and added index.html.

Commit the changes.

Push the branch to GitHub

### Commands Used

```bash
git checkout -b feature-A
git add index.html
git commit -m "Added index.html"
git push origin feature-A
```


---

# Task 5: Create Pull Request

Created Pull Request from feature-A to main.

### Screenshot

![Task 8](screenshots/task8.png)

---

# Task 6: Create feature-B Branch

Modified index.html in feature-B branch.

Commit the changes.

Push the branch to GitHub.

Create another Pull Request:

### Commands Used

```bash
git checkout main
git checkout -b feature-B
git add index.html
git commit -m "Modified index.html"
git push origin feature-B
```

### Screenshot

![Task 6](screenshots/task6.png)

---

# Task 7: Merge feature-A

Review the Pull Request.

Merged feature-A into main branch.

Verify the changes in the main branch

### Screenshot

![Task 7](screenshots/task9.png)

---

# Task 8: Resolve Merge Conflict

Attempt to merge feature-B.

Observe the merge conflict.

Pull the latest changes locally.

Resolve the conflict manually.

Commit the resolved code.

Push the updated branch

### Commands Used

```bash
git pull origin main
git add index.html
git commit -m "Resolved merge conflict"
git push origin feature-B
```

### Screenshot

![Task 12](screenshots/task12.png)

![Task 13](screenshots/task13.png)

---

# Task 9: Merge feature-B

Merge the feature-B Pull Request.

Verify that both feature changes are available in the main 

branch.

### Screenshot

![Task 14](screenshots/task14.png)

---

# Task 10: Fork Repository

Fork any public GitHub repository.

Clone the fork locally.

Make a small change in the README file.

Push the changes to your fork.

Create a Pull Request to your fork repository.

### Commands Used

```bash
git clone <fork-url>
git add README.md
git commit -m "Updated README"
git push origin main
```

### Screenshot

![Task 10](screenshots/task10.png)

---

# Task 11: GitLab Repository Setup

Create a private repository on GitLab.

Clone it locally using SSH.

Create the following structure:

Commit and push the project structure.

### Commands Used

```bash
git clone git@gitlab.com:username/project.git
mkdir src docs
touch README.md
git add .
git commit -m "Initial project structure"
git push origin main
```

### Screenshot

![Task 11](screenshots/task20.png)

---

# Task 12: Repository Mirroring

Configure repository mirroring between GitLab and GitHub.

Use the GitHub repository created earlier as the mirror target.

Push changes to GitLab.

Verify that changes automatically appear in GitHub

---
### Screenshot

![Task 11](screenshots/task20.png)

![Task 11](screenshots/task23.png)

# Task 13: Branch Protection

Configure branch protection on the main branch.

Ensure direct pushes to main are restricted.

Allow changes only through Pull Requests.

Verify that direct push attempts are blocked
### Screenshot

![Task 11](screenshots/task24.png)
---

# Task 14: Final Verification

Completed all required tasks successfully.

## Completed Tasks

* Repository Created
* Repository Cloned
* Feature Branches Created
* Pull Requests Created
* Merge Conflicts Resolved
* Fork Repository Created
* GitLab Repository Configured
* Repository Mirroring Configured
* Branch Protection Enabled

---
# Troubleshooting

Problem: Repository Mirroring 
Issue

1. While configuring repository mirroring between GitLab and GitHub, the mirror operation failed and changes were not automatically synchronized to GitHub.
 
 Problem: Branch Protection
Issue

1. After enabling branch protection on the main branch, direct push operations were blocked.