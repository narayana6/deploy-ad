# Git & GitHub – Complete Professional DevOps Guide

**Level:** Beginner to Advanced  
**Focus:** Real-time DevOps, Cloud Engineering, CI/CD and GitOps  
**Tools:** Git, GitHub, Jenkins, GitLab, GitHub Actions, Docker, Terraform, Kubernetes, Argo CD

---

# 1. Introduction to Git

## What is Git?

Git is a distributed version control system (DVCS) used to track changes in source code, configuration files, infrastructure code, and application files.

### Why do we use Git?

- Track source code changes.
- Maintain different versions of applications.
- Collaborate with multiple developers.
- Create feature and release branches.
- Review and merge code.
- Recover previous versions.
- Integrate code with CI/CD pipelines.
- Maintain infrastructure and Kubernetes configurations.

## What is GitHub?

GitHub is a cloud-based platform for hosting Git repositories and collaborating with development teams.

GitHub provides:

- Remote repositories.
- Pull Requests.
- Code Reviews.
- Branch Protection.
- GitHub Actions.
- Issues and Projects.
- Release Management.
- Security Scanning.

## Git vs GitHub vs GitLab

| Feature | Git | GitHub | GitLab |
|---|---|---|---|
| Type | Version control system | Git hosting platform | DevOps platform |
| Repository | Local repository | Remote repository | Remote repository |
| Branching | Yes | Yes | Yes |
| Pull/Merge Requests | No hosting UI | Pull Requests | Merge Requests |
| CI/CD | External integration | GitHub Actions | GitLab CI/CD |
| Code Review | Through Git workflow | Yes | Yes |

---

# 2. Git Architecture

Git stores project history using objects and references.

### Important Git components

1. Working Directory – Where files are created and modified.
2. Staging Area – Where changes are prepared for commit.
3. Local Repository – Stores committed project history.
4. Remote Repository – Shared repository hosted on GitHub or GitLab.

### Git workflow

```text
          Developer
              |
              v
       Working Directory
              |
              | git add
              v
         Staging Area
              |
              | git commit
              v
       Local Repository
              |
              | git push
              v
       Remote Repository
          GitHub/GitLab
```

### Important Git internal objects

| Object | Description |
|---|---|
| Blob | Stores file contents |
| Tree | Stores directory structure and references to files |
| Commit | Stores a snapshot reference, parent commit(s), author and metadata |
| Tag | Names a particular commit, often for a release |

Git identifies objects using content-based hashes. Modern Git repositories can use SHA-1 or SHA-256 object formats.

---

# 3. Install Git

### Amazon Linux / RHEL

```bash
sudo dnf install git -y
```

Older distributions:

```bash
sudo yum install git -y
```

### Ubuntu

```bash
sudo apt update
sudo apt install git -y
```

### Windows

Download:

https://git-scm.com/downloads

### Verify installation

```bash
git --version
```

---

# 4. Configure Git

Configure your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Verify:

```bash
git config --list
```

View configuration:

```bash
git config user.name
git config user.email
```

### Configuration levels

| Level | Command | Scope |
|---|---|---|
| System | `git config --system` | All users |
| Global | `git config --global` | Current OS user |
| Local | `git config --local` | Current repository |

Local configuration overrides global configuration, which overrides system configuration.

---

# 5. Create a Git Repository

Create a project:

```bash
mkdir expense-project
cd expense-project
```

Initialize Git:

```bash
git init
```

Check repository status:

```bash
git status
```

View hidden Git directory:

```bash
ls -la
```

The `.git` directory stores repository metadata, object databases, references, and configuration.

---

# 6. Essential Git Commands

### Create a file

```bash
echo "Welcome to Expense DevOps Project" > README.md
```

### Check status

```bash
git status
```

### Add files to staging

```bash
git add README.md
```

Add all changes:

```bash
git add .
```

### Commit changes

```bash
git commit -m "Initial commit"
```

### View history

```bash
git log
git log --oneline
git log --oneline --graph --all
```

### View differences

```bash
git diff
```

Staged changes:

```bash
git diff --staged
```

### Show a commit

```bash
git show <commit-id>
```

### View file history

```bash
git log --follow -- README.md
```

---

# 7. Git Clone and Remote Repository

## Create GitHub Repository

Create an empty repository on GitHub.

Example:

`expense-project`

Connect your local repository:

```bash
git remote add origin https://github.com/USERNAME/expense-project.git
```

Verify remote:

```bash
git remote -v
```

Rename branch:

```bash
git branch -M main
```

Push:

```bash
git push -u origin main
```

### Clone an existing repository

```bash
git clone https://github.com/USERNAME/expense-project.git
```

Clone a specific branch:

```bash
git clone -b dev https://github.com/USERNAME/expense-project.git
```

### Remote management

```bash
git remote -v
git remote add upstream <repository-url>
git remote set-url origin <repository-url>
git remote remove upstream
git remote rename origin upstream
```

---

# 8. Git Branching

Branches allow developers to work independently without directly changing the main branch.

### List branches

```bash
git branch
```

### Create a branch

```bash
git branch dev
```

### Switch branches

```bash
git switch dev
```

### Create and switch

```bash
git switch -c feature-login
```

### Older checkout syntax

```bash
git checkout -b feature-login
```

### Delete branch

```bash
git branch -d feature-login
```

Force-delete:

```bash
git branch -D feature-login
```

### List all branches

```bash
git branch -a
```

### Branch naming standards

```text
main
develop
feature/login
feature/payment
bugfix/database-connection
hotfix/production-error
release/v1.0.0
```

---

# 9. Git Merge

Merge integrates changes from one branch into another.

Example:

```bash
git switch main
git merge dev
```

Push changes:

```bash
git push origin main
```

### Types of merge

**Fast-forward merge:** Moves the branch reference forward when no divergent history exists.

**Three-way merge:** Combines changes using a common ancestor and creates a merge commit when appropriate.

**Squash merge:** Combines the changes from multiple commits into one commit.

Example:

```bash
git merge --squash feature-login
git commit -m "Merge login feature"
```

---

# 10. Git Merge Conflict

A merge conflict happens when Git cannot automatically combine changes.

Example:

```text
<<<<<<< HEAD
replicas: 2
=======
replicas: 4
>>>>>>> dev
```

Resolve the file:

```yaml
replicas: 4
```

Complete merge:

```bash
git add .
git commit -m "Resolve merge conflict"
```

Verify:

```bash
git status
```

### Abort merge

```bash
git merge --abort
```

### Real-time scenario

- Developer A changes replicas from 2 to 3.
- Developer B changes replicas from 2 to 5.
- Both changes affect the same YAML line.
- Git may report a merge conflict.
- The team decides the correct replica count.
- The developer resolves and commits the result.

---

# 11. Git Fetch vs Pull

### Git Fetch

Downloads remote changes without integrating them into the current branch.

```bash
git fetch origin
```

Review changes:

```bash
git log --oneline HEAD..origin/main
```

### Git Pull

Fetches remote changes and integrates them into the current branch.

```bash
git pull origin main
```

### Comparison

| Fetch | Pull |
|---|---|
| Downloads remote changes | Downloads and integrates changes |
| Does not merge into current branch | Usually fetches and merges |
| Useful for reviewing updates | Useful for updating local code |

Pull behavior can be configured to merge or rebase.

---

# 12. Git Push

Push local commits to the remote repository.

```bash
git push origin main
```

Push a new branch:

```bash
git push -u origin feature-login
```

Push all branches:

```bash
git push --all origin
```

Push tags:

```bash
git push origin --tags
```

---

# 13. Git Reset vs Revert

## Git Reset

Reset moves the current branch reference to another commit.

### Soft reset

```bash
git reset --soft HEAD~1
```

Removes the latest commit from the current branch while keeping its changes staged.

### Mixed reset

```bash
git reset --mixed HEAD~1
```

Removes the latest commit and unstages its changes while keeping the file modifications.

### Hard reset

```bash
git reset --hard HEAD~1
```

Removes the latest commit from the current branch and discards tracked working-tree changes introduced after the target commit.

**Warning:** Hard reset can permanently discard work. Do not use it without checking your changes and backups.

## Git Revert

Creates a new commit that reverses an earlier commit.

```bash
git revert <commit-id>
```

### Reset vs Revert

| Reset | Revert |
|---|---|
| Moves branch reference | Creates a new commit |
| Can rewrite history | Preserves shared history |
| Commonly used for local cleanup | Useful for shared branches |
| Can discard changes | Reverses changes through a new commit |

For shared production branches, revert is generally safer than rewriting published history.

---

# 14. Git Stash

Stash temporarily saves uncommitted changes.

### Save changes

```bash
git stash
```

### Save with message

```bash
git stash push -m "Temporary backend changes"
```

### List stashes

```bash
git stash list
```

### Apply latest stash

```bash
git stash apply
```

### Apply and remove stash

```bash
git stash pop
```

### Delete stash

```bash
git stash drop
```

### Delete all stashes

```bash
git stash clear
```

---

# 15. Git Rebase

Rebase replays commits onto a new base commit.

Example:

```bash
git switch feature-login
git rebase main
```

Resolve conflicts and continue:

```bash
git add .
git rebase --continue
```

Abort:

```bash
git rebase --abort
```

### Merge vs Rebase

| Merge | Rebase |
|---|---|
| Integrates branch histories | Replays commits onto another base |
| Can create a merge commit | Usually produces linear history |
| Preserves original ancestry | Rewrites commit IDs |
| Useful for shared integration | Useful for cleaning private feature branches |

**Best practice:** Avoid rebasing commits that have already been shared with other developers unless your team has an agreed workflow.

---

# 16. Git Cherry-Pick

Cherry-pick applies a specific commit from another branch.

```bash
git cherry-pick <commit-id>
```

Example:

```bash
git switch main
git cherry-pick abc1234
```

### Use cases

- Apply a particular bug fix.
- Bring one commit into a release branch.
- Avoid merging an entire feature branch.

---

# 17. Git Tags and Release Management

Tags identify important versions.

### Create tag

```bash
git tag v1.0.0
```

### Annotated tag

```bash
git tag -a v1.0.0 -m "Expense application release 1.0.0"
```

### List tags

```bash
git tag
```

### Push tag

```bash
git push origin v1.0.0
```

### Delete tag

```bash
git tag -d v1.0.0
```

### Create release workflow

```text
Code Development
       |
       v
Code Review
       |
       v
Merge into Main
       |
       v
Create Git Tag v1.0.0
       |
       v
Build Application
       |
       v
Publish Release Artifact
```

---

# 18. Git Reflog

Reflog records local updates to references such as HEAD and branch pointers.

View reflog:

```bash
git reflog
```

Example recovery:

```bash
git reflog
git reset --hard <recovery-commit-id>
```

**Important:** Use this only after identifying the correct recovery commit. A hard reset can discard current changes.

Reflog is particularly useful when recovering commits after accidental reset or branch deletion.

---

# 19. Git Interactive Rebase

Interactive rebase allows you to edit, reorder, squash, or remove commits.

```bash
git rebase -i HEAD~3
```

Common options:

| Option | Purpose |
|---|---|
| pick | Keep commit |
| reword | Change commit message |
| edit | Stop to modify commit |
| squash | Combine with previous commit |
| fixup | Combine and discard commit message |
| drop | Remove commit |

Example:

```text
pick abc123 Initial setup
squash def456 Update configuration
squash ghi789 Fix deployment
```

This combines commits into a cleaner commit history.

---

# 20. Git .gitignore

`.gitignore` specifies untracked files that Git should ignore.

Example for DevOps:

```gitignore
# Terraform
.terraform/
*.tfstate
*.tfstate.*
*.tfplan

# Environment variables
.env
.env.*

# Credentials and keys
*.pem
*.key

# Logs
*.log

# IDE
.vscode/
.idea/

# OS files
.DS_Store
Thumbs.db
```

Important:

- `.gitignore` does not remove files already tracked by Git.
- Use `git rm --cached <file>` to stop tracking a file.
- Never commit credentials, private keys, or production state files.

---

# 21. GitHub Pull Request Workflow

Pull Requests are used to propose changes from one branch into another.

### Workflow

```text
Developer
    |
    v
Create Feature Branch
    |
    v
Modify Code
    |
    v
Git Add and Commit
    |
    v
Push Feature Branch
    |
    v
Create Pull Request
    |
    v
Code Review
    |
    v
CI Checks
    |
    v
Approval
    |
    v
Merge into Main
```

### Pull Request best practices

- Use meaningful PR titles.
- Explain what changed and why.
- Link related issues.
- Add test evidence.
- Require review for production changes.
- Ensure CI checks pass.
- Avoid merging unrelated changes.

### Branch protection

Recommended main branch rules:

- Require Pull Request before merging.
- Require at least one approval.
- Require successful CI checks.
- Prevent force pushes.
- Restrict deletion of protected branches.

---

# 22. Git Authentication and Security

## HTTPS Authentication

GitHub supports Personal Access Tokens (PATs) for HTTPS Git operations.

Use an approved token through a secure credential manager or CI/CD credential store.

Do not place tokens directly in Git remote URLs or shell scripts.

## SSH Authentication

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Start SSH agent:

```bash
eval "$(ssh-agent -s)"
```

Add private key:

```bash
ssh-add ~/.ssh/id_ed25519
```

Display public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to GitHub:

https://github.com/settings/keys

Test connection:

```bash
ssh -T git@github.com
```

Clone using SSH:

```bash
git clone git@github.com:USERNAME/expense-project.git
```

### Security best practices

1. Never commit AWS access keys.
2. Never commit passwords or tokens.
3. Use SSH keys or approved credential managers.
4. Enable secret scanning.
5. Rotate exposed credentials immediately.
6. Restrict repository permissions.
7. Protect production branches.
8. Keep sensitive Terraform state outside Git.

If a secret is committed, removing it from the latest commit is not enough. Revoke or rotate the secret and follow a Git history cleanup process if required.

---

# 23. Git Troubleshooting

## Problem 1: Authentication failed

Possible causes:

- Invalid token.
- Expired credentials.
- Incorrect repository permissions.
- SSH key not configured.

Solution: Verify credentials and repository access. Use an approved PAT or SSH authentication.

## Problem 2: Push rejected

Error:

```text
! [rejected] main -> main (fetch first)
```

Solution:

```bash
git fetch origin
git pull --rebase origin main
git push origin main
```

Resolve conflicts before pushing.

## Problem 3: Nothing to commit

```text
nothing to commit, working tree clean
```

Meaning: No uncommitted changes are present.

## Problem 4: Wrong commit message

If the commit is the latest local commit and has not been shared:

```bash
git commit --amend -m "Correct commit message"
```

## Problem 5: Accidentally deleted a branch

Check:

```bash
git reflog
```

Recover using the correct commit:

```bash
git switch -c recovered-branch <commit-id>
```

## Problem 6: Accidentally committed a file

If the file should no longer be tracked:

```bash
git rm --cached filename
git commit -m "Stop tracking unwanted file"
```

For exposed secrets, revoke the credential immediately.

---

# 24. Git Branching Strategies in DevOps

## GitFlow

Common branches:

```text
main
develop
feature/*
release/*
hotfix/*
```

Used in teams that need structured release management.

## Trunk-Based Development

Developers integrate small changes frequently into a shared main branch, usually using short-lived feature branches.

Useful for continuous integration.

## Feature Branch Workflow

Each developer creates a feature branch, opens a Pull Request, and merges after review and CI checks.

### Comparison

| Strategy | Common use |
|---|---|
| GitFlow | Structured release cycles |
| Trunk-based | Continuous integration |
| Feature branch | Collaborative development |
| Release branches | Version-specific maintenance |

---

# 25. Git with Jenkins – CI/CD Integration

Jenkins uses Git to retrieve source code from GitHub or GitLab.

### Jenkins pipeline example

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/USERNAME/expense-project.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Expense application'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
            }
        }
    }
}
```

For private repositories, configure Jenkins credentials and reference the credential ID.

### CI workflow

```text
Developer Push
      |
      v
GitHub
      |
      v
Jenkins Webhook
      |
      v
Checkout Source Code
      |
      v
Build and Test
      |
      v
Docker Image Build
      |
      v
Push Image to ECR
```

---

# 26. Git with GitLab CI/CD

GitLab provides integrated Git repositories and CI/CD pipelines.

Pipeline configuration file:

`.gitlab-ci.yml`

Example:

```yaml
stages:
  - build
  - test

build:
  stage: build
  script:
    - echo "Building Expense application"

test:
  stage: test
  script:
    - echo "Running application tests"
```

Workflow:

```text
Git Push
   |
   v
GitLab Repository
   |
   v
GitLab Runner
   |
   v
Build
   |
   v
Test
```

---

# 27. Git with GitHub Actions

GitHub Actions automates workflows based on repository events.

Example `.github/workflows/ci.yaml`:

```yaml
name: Expense CI

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Build
        run: echo "Building Expense application"

      - name: Test
        run: echo "Running application tests"
```

---

# 28. GitOps with Argo CD and Flux

GitOps uses Git as the source of truth for desired infrastructure and application configuration.

### GitOps workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Kubernetes YAML / Helm / Kustomize
    |
    v
Argo CD or Flux
    |
    v
Amazon EKS
    |
    v
Running Application
```

### Important concepts

- Git stores the desired state.
- GitOps controllers continuously reconcile the cluster.
- Changes are reviewed through Pull Requests.
- Rollback can be performed by reverting a Git change.
- Automated synchronization reduces manual deployment operations.

---

# 29. Real-time Expense Project – Git Workflow

Use the Expense project to practise Git in a realistic DevOps environment.

### Suggested repository structure

```text
expense-project/
│
├── backend/
├── frontend/
├── mysql/
│
├── terraform/
│   ├── 00-vpc/
│   ├── 10-sg/
│   ├── 20-bastion/
│   ├── 30-db/
│   ├── 40-eks/
│   ├── 50-acm/
│   ├── 60-ingress-alb/
│   └── 70-ecr/
│
├── helm/
├── kustomize/
│   ├── base/
│   └── overlays/
│
├── Jenkinsfile
├── .gitignore
└── README.md
```

### Practical development workflow

```bash
# Clone repository
git clone <expense-repository-url>

# Enter project
cd expense-project

# Create feature branch
git switch -c feature/backend-update

# Modify application files
# Review changes
git status
git diff

# Stage and commit
git add .
git commit -m "Update Expense backend"

# Push feature branch
git push -u origin feature/backend-update
```

Next:

1. Create a Pull Request.
2. Review and approve changes.
3. Merge into main.
4. Trigger Jenkins CI.
5. Build and test the application.
6. Build the Docker image.
7. Push the image to Amazon ECR.
8. Update the GitOps repository with the new image tag.
9. Allow Argo CD to reconcile the EKS deployment.

---

# 30. Important Git Commands – Quick Reference

| Command | Description |
|---|---|
| `git init` | Initialize repository |
| `git clone` | Clone repository |
| `git status` | Check working tree |
| `git add` | Stage changes |
| `git commit` | Save changes |
| `git log` | View commit history |
| `git diff` | View changes |
| `git show` | Inspect a commit |
| `git branch` | Manage branches |
| `git switch` | Switch branches |
| `git merge` | Merge branches |
| `git rebase` | Replay commits |
| `git fetch` | Download remote changes |
| `git pull` | Integrate remote changes |
| `git push` | Upload commits |
| `git stash` | Temporarily save changes |
| `git reset` | Move branch reference |
| `git revert` | Reverse a commit |
| `git cherry-pick` | Apply a specific commit |
| `git tag` | Manage versions |
| `git reflog` | Inspect local reference history |
| `git remote` | Manage remote repositories |
| `git rm` | Remove tracked files |
| `git clean` | Remove untracked files |
| `git blame` | Inspect line history |

---

# 31. Senior DevOps Engineer – Git Interview Questions

### Q1. What is Git?

Git is a distributed version control system used to manage source code and track changes.

### Q2. What is the difference between Git and GitHub?

Git is a version control system. GitHub hosts Git repositories and provides collaboration features.

### Q3. What is the staging area?

The staging area is where changes are prepared before committing them.

### Q4. What is the difference between Git merge and rebase?

Merge combines branch histories. Rebase replays commits onto another base.

### Q5. How do you recover a deleted branch?

Use `git reflog` to find its previous commit and recreate the branch.

### Q6. What is Git cherry-pick?

It applies an individual commit from another branch.

### Q7. How do you undo a commit safely on a shared branch?

Use `git revert` to create a new commit that reverses the original change.

### Q8. How do you resolve merge conflicts?

Inspect conflicting files, edit the conflict markers, stage the resolved files, and complete the merge or rebase.

### Q9. What is Git stash?

It temporarily saves uncommitted changes.

### Q10. What is Git reflog?

It records local updates to Git references and can help recover lost commits.

### Q11. What is a detached HEAD?

It means HEAD points directly to a commit instead of a branch reference.

### Q12. What is a shallow clone?

A clone that retrieves limited commit history, commonly using:

```bash
git clone --depth 1 <repository-url>
```

### Q13. How do you remove a secret committed to Git?

Revoke or rotate the secret immediately, then clean the Git history if required. Also check all affected clones and artifacts.

### Q14. What is the difference between a fork and a clone?

A fork creates a separate remote repository under another account or organization. A clone copies a repository to a local machine.

### Q15. What is GitOps?

GitOps is an operational model where Git stores the desired state and automated controllers reconcile the environment to match it.

---

# 32. Hands-on Git Lab Checklist

## Beginner

- [ ] Install Git.
- [ ] Configure username and email.
- [ ] Initialize a repository.
- [ ] Add and commit files.
- [ ] View Git history.
- [ ] Create a GitHub repository.
- [ ] Push local code.

## Intermediate

- [ ] Create feature branches.
- [ ] Merge branches.
- [ ] Resolve merge conflicts.
- [ ] Practice fetch and pull.
- [ ] Practice stash.
- [ ] Create tags.
- [ ] Create Pull Requests.

## Advanced

- [ ] Practice rebase.
- [ ] Practice cherry-pick.
- [ ] Practice reset and revert.
- [ ] Recover using reflog.
- [ ] Configure SSH authentication.
- [ ] Configure branch protection.
- [ ] Integrate Git with Jenkins.
- [ ] Build a GitLab CI/CD pipeline.
- [ ] Create a GitHub Actions workflow.
- [ ] Implement GitOps with Argo CD.

---

# 33. Git Best Practices

1. Use meaningful commit messages.
2. Keep commits focused and small.
3. Create feature branches for development.
4. Review code through Pull Requests.
5. Protect the main branch.
6. Avoid force-pushing shared branches.
7. Never commit passwords, tokens, or private keys.
8. Maintain a proper `.gitignore`.
9. Use tags for application releases.
10. Keep documentation updated.
11. Use automated tests and CI checks.
12. Keep production changes traceable through Git history.
13. Use GitOps for controlled Kubernetes deployments.
14. Back up important repositories and protect access.

---

# 34. Complete DevOps Workflow

```text
        Developer
            |
            v
       Git / GitHub
            |
            v
      Pull Request
            |
            v
       Code Review
            |
            v
      Jenkins / CI
            |
            v
       Build and Test
            |
            v
       Docker Build
            |
            v
       Amazon ECR
            |
            v
      GitOps Repository
            |
            v
       Argo CD / Flux
            |
            v
        Amazon EKS
            |
            v
     Running Application
            |
            v
       Monitoring
```

## Conclusion

Git is a fundamental skill for DevOps and Platform Engineering. It connects source code management, collaboration, infrastructure automation, CI/CD, container delivery, and GitOps deployments.

The goal is not just to memorize Git commands. It is to understand how to use Git safely in a real production engineering workflow.
