# Lab 02 – Advanced Git and GitHub

## 1. Lab Overview

**Objective:** Understand advanced Git operations and collaborative development workflows using GitHub.

In this lab, we practiced creating branches, modifying files, committing changes, opening pull requests, merging changes, and resolving merge conflicts.

**Environment:**
- OS: openSUSE Leap 15.5 (KodeKloud Sandbox)
- Git version: 2.35.3
- Platform: GitHub
- Repository: `maheshi-netlab/network-cloud-devops-labs`

## 2. Git Branching

### What is a Git Branch?

A branch is an independent line of development. It allows engineers to work on new features or configuration changes without directly modifying the main branch.

### Important Branch Commands

Create a branch:

```bash
git branch feature/lab02-git-workflow
```

Switch to a branch:

```bash
git checkout feature/lab02-git-workflow
```

Create and switch in one command:

```bash
git checkout -b feature/lab02-git-workflow
```

List branches:

```bash
git branch
```

Switch back to main:

```bash
git checkout main
```

### Network Security Use Case

Suppose an engineer needs to update firewall rules.

Instead of directly changing the production configuration in `main`, create a separate branch:

```bash
git checkout -b feature/firewall-policy-update
```

Make and test the changes, then submit a pull request for review.

## 3. Git Commit Workflow

A commit records a snapshot of changes in the repository.

### Commands

Check working-tree status:

```bash
git status
```

Stage a specific file:

```bash
git add network-security.conf
```

Stage all changes:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Update network security configuration"
```

View commit history:

```bash
git log --oneline
```

### Recommended Workflow

1. Create a feature branch.
2. Modify configuration or script files.
3. Review changes.
4. Stage the changes.
5. Commit with a meaningful message.
6. Push the branch to GitHub.

## 4. GitHub Pull Requests

### What is a Pull Request?

A Pull Request (PR) is a request to merge changes from one branch into another branch.

It allows other engineers to review changes before they become part of the main codebase.

### Pull Request Workflow

1. Push the feature branch to GitHub.
2. Open the GitHub repository.
3. Select Compare & pull request.
4. Select the target branch (`main`).
5. Add a title and description.
6. Review the changed files.
7. Request approval or review.
8. Merge the pull request.

### Why Pull Requests Matter in Network Security

Pull requests provide a controlled process for reviewing:
- Firewall policy modifications.
- Routing configuration changes.
- Security group updates.
- Terraform infrastructure changes.
- Network automation scripts.

This reduces the risk of unreviewed changes entering the main branch.

## 5. Git Merge

### What is Git Merge?

Git merge combines changes from one branch into another branch.

Example:

```bash
git checkout main
git merge feature/lab02-git-workflow
```

In our lab, changes were merged into the main branch through GitHub Pull Requests.

## 6. Merge Conflict Resolution

### What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes from different branches.

For example, two engineers modify the same firewall configuration line differently.

### Example Conflict

```text
<<<<<<< HEAD
ALLOW_HTTP=false
=======
ALLOW_HTTP=true
>>>>>>> feature/firewall-update
```

Explanation:

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Beginning of the current branch's content |
| `=======` | Separates the competing changes |
| `>>>>>>> branch-name` | End of the incoming branch's content |

### Resolution Process

1. Identify the conflicting file.
2. Open the file.
3. Review both versions.
4. Decide which configuration should be retained.
5. Remove Git conflict markers.
6. Save the corrected file.
7. Stage the resolved file.
8. Commit the resolution.

Commands:

```bash
git status
git add network-security.conf
git commit -m "Resolve network security configuration conflict"
```

### Our Lab Scenario

We simulated a conflict involving network security configuration.

The final configuration retained the stricter firewall policy:

```text
HTTPS=true
HTTP=false
DEBUG=false
```

The objective was to preserve secure settings while resolving competing changes.

**Security lesson:** Never accept a conflicting firewall or network configuration blindly. Review the security impact before resolving the conflict.

## 7. Git Remote and Push Operations

### What is a Remote Repository?

A remote repository is a version of the repository hosted on a platform such as GitHub.

View configured remotes:

```bash
git remote -v
```

Push a branch:

```bash
git push -u origin feature/lab02-git-workflow
```

Push the main branch:

```bash
git push origin main
```

Pull the latest changes:

```bash
git pull origin main
```

The `-u` option sets the upstream branch for future push and pull operations.

## 8. GitHub Wiki Documentation

During this learning journey, we also started maintaining a GitHub Wiki as a technical knowledge base.

The Wiki is useful for documenting:
- Lab objectives and procedures.
- Network engineering concepts.
- Troubleshooting steps.
- Commands and examples.
- Interview and knowledge-transfer questions.

**Repository Wiki:**

https://github.com/maheshi-netlab/network-cloud-devops-labs/wiki

## 9. Important Git Commands Reference

| Command | Purpose |
|---|---|
| `git branch` | List branches |
| `git checkout -b branch-name` | Create and switch to a branch |
| `git checkout main` | Switch to main |
| `git status` | Check working-tree status |
| `git add .` | Stage changes |
| `git commit -m "message"` | Create a commit |
| `git log --oneline` | View commit history |
| `git merge branch-name` | Merge a branch |
| `git remote -v` | View remote repositories |
| `git push` | Upload local commits |
| `git pull` | Fetch and integrate remote changes |

## 10. Common Troubleshooting

### Issue 1: Git identity is not configured

Error:

```text
Author identity unknown
```

Solution:

```bash
git config --global user.name "maheshi-netlab"
git config --global user.email "YOUR_GITHUB_EMAIL"
```

Use the email associated with your GitHub account.

### Issue 2: Push rejected

Possible reason: The remote branch contains changes that are not present locally.

Solution:

```bash
git pull --rebase origin main
git push origin main
```

Review conflicts carefully if the rebase stops.

### Issue 3: Merge conflict

Solution:

```bash
git status
```

Open the conflicting files, resolve the content, and then:

```bash
git add .
git commit -m "Resolve merge conflict"
```

### Issue 4: Authentication failed

For HTTPS Git operations, use an appropriately scoped GitHub Personal Access Token (PAT) when prompted for a password. Never share your PAT in scripts, chat, or repository files.

## 11. Key Learning Outcomes

After completing Lab 02, I learned:

- How Git branches work.
- How to create and switch between branches.
- How to commit and push changes.
- How to create and review GitHub Pull Requests.
- How to merge branches.
- How to identify and resolve merge conflicts.
- How to maintain secure configuration changes.
- How to use GitHub Wiki for technical documentation.

## 12. Interview and KT Questions

**Q1. What is the difference between Git and GitHub?**

Git is a version-control system. GitHub is a platform for hosting Git repositories and collaborating with other developers.

**Q2. Why do we use branches?**

Branches allow independent development without directly affecting the main branch.

**Q3. What is a Pull Request?**

A Pull Request proposes merging changes from one branch into another and enables review before merging.

**Q4. What causes a merge conflict?**

A conflict occurs when Git cannot automatically reconcile competing changes.

**Q5. How do you resolve a merge conflict?**

Review the conflicting content, select the correct result, remove conflict markers, stage the file, and commit the resolution.

**Q6. Why should firewall configuration changes go through Pull Requests?**

They provide visibility, peer review, and a controlled process for security-sensitive changes.

**Q7. What is the difference between `git fetch` and `git pull`?**

`git fetch` downloads remote updates without integrating them into the current branch. `git pull` fetches and integrates those updates.

## 13. Lab Completion

**Status:** Completed

**Key activities:** Branching, Pull Requests, merging, conflict resolution, and GitHub Wiki documentation.

**Next Lab:** Lab 03 – GitHub Actions and CI/CD

**Learning Path:**

Linux → Git → Bash → JSON → Python → REST APIs → Terraform → Cloud Networking → CI/CD → DevSecOps
