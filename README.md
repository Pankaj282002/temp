# Lab on DevOps (MCA-517(B)) — Practical Commands Cheat Sheet

---

## Practical 01: Demonstrate how to create a GitHub account
*No CLI commands required.*
1. Visit [https://github.com](https://github.com) and click **Sign up**.
2. Enter your email, password, and username, then complete verification.
3. Select the **Free** plan, verify your email address, and sign in.

---

## Practical 02: Exploring Git Commands through Collaborative Coding

### 1. Setup & Configuration
```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "xyz@gmail.com"
mkdir my-project && cd my-project
git init
```

### 2. Staging, Committing & History
```bash
git status
git add .
git commit -m "Initial commit"
git log --oneline
```

### 3. Branching & Merging
```bash
git branch
git checkout -b feature1
# Make changes, then stage & commit
git add .
git commit -m "Added new feature"
git checkout main
git merge feature1
```

---

## Practical 03: Implement GitHub Operations using Git

### 1. Clone Repository
```bash
git clone <repository-url>
cd GitDemo
```

### 2. Create Branch & Commit Changes
```bash
git checkout -b feature
echo "<h1>Welcome to My Git Project</h1>" > index.html
git add .
git commit -m "Added index.html file"
```

### 3. Push & Pull Changes
```bash
git push -u origin feature
# Create and merge Pull Request on GitHub, then update local main:
git checkout main
git pull origin main
git log --oneline
```

---

## Practical 04: Create account on Docker step by step
*No CLI commands required.*
1. Visit [https://hub.docker.com](https://hub.docker.com) and click **Sign up**.
2. Enter your email, unique Docker ID (username), and password.
3. Verify your email address and sign in to explore the Docker Hub dashboard.

---

## Practical 05: Demonstrate a practical on Version Control Tools

### 1. Git (Distributed VCS)
```bash
git init
git status
git add file1.txt
git commit -m "First commit"
git branch new-feature
git checkout new-feature
git checkout master
git merge new-feature
git push -u origin master
git pull origin master
```

### 2. SVN (Centralized VCS)
```bash
svn --version
svnadmin create /path/to/svn-repo
svn checkout file:///path/to/svn-repo myproject
svn add file1.txt
svn commit -m "First commit"
svn log
```

### 3. Mercurial (Distributed VCS)
```bash
hg --version
hg init
hg add file1.txt
hg commit -m "First commit"
hg log
```

---

## Practical 06: Create a merge request on GitLab and Review the merge request

### Git Commands (GitLab Workflow)
```bash
git clone <repository-url>
cd <repository-name>
git checkout -b feature/my-feature
git add .
git commit -m "Add feature XYZ"
git push origin feature/my-feature
```

### GitLab Web UI Steps
1. Open your project on GitLab → **Merge Requests** → **New merge request**.
2. Select **Source branch** (`feature/my-feature`) and **Target branch** (`main`).
3. Add a title and description, then click **Create merge request**.
4. Open the **Changes** tab to review, click **Approve**, and click **Merge**.

---

## Practical 07: Study Dockerfile instructions and build an image for a sample web application

### 1. Dockerfile Instructions
```dockerfile
FROM python:3.10
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
EXPOSE 5000
CMD ["python", "app.py"]
```

### 2. Build, Run & Manage Container
```bash
docker --version
docker build -t my-docker-app .
docker images
docker run -d -p 8080:5000 my-docker-app
docker ps
# Open http://localhost:8080 in browser
docker stop <container_id>
docker rm <container_id>
```
