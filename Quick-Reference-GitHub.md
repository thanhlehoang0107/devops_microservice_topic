# DevOps Quick Reference (GitHub Edition) 🐙

Phần bổ sung cho các bạn sử dụng **GitHub** thay vì GitLab.

---

## ✅ Bài 0: Setup GitHub

```bash
# 1. Tạo repo trên GitHub (Web UI)
# https://github.com/new

# 2. Setup Git CLI
git config --global user.name "Your Name"
git config --global user.email "email@domain.com"

# 3. Clone & Push
git clone https://github.com/username/repo-name.git
cd repo-name
git add .
git commit -m "Initial commit"
git push origin main
```

---

## ✅ Bài 1: GitHub Actions (CI/CD)

**File Path**: `.github/workflows/main.yml`

```yaml
name: CI/CD Pipeline
on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Tests
        run: ./run-tests.sh

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Docker
        run: docker build . -t my-app
```

**Các lệnh thường dùng**:
- **Triggers**: `on: push`, `on: pull_request`, `on: workflow_dispatch` (manual)
- **Checkout code**: `uses: actions/checkout@v3`
- **Upload Artifact**: `uses: actions/upload-artifact@v3`
- **Download Artifact**: `uses: actions/download-artifact@v3`

---

## ✅ Docker Registry (GHCR)

Khác với GitLab Registry, GitHub dùng `ghcr.io`.

```bash
# Login
echo $CR_PAT | docker login ghcr.io -u USERNAME --password-stdin

# Tagging
docker tag my-image:latest ghcr.io/username/my-image:latest

# Pushing
docker push ghcr.io/username/my-image:latest
```

*Note: `CR_PAT` là Personal Access Token (Settings -> Developer settings -> PAT).*

---

## ✅ Secrets Management

**GitLab**: Settings -> CI/CD -> Variables
**GitHub**: Settings -> Secrets and variables -> Actions

Cách dùng trong file YAML:
```yaml
env:
  AWS_KEY: ${{ secrets.AWS_ACCESS_KEY_ID }}
```

---

## 🆚 Bảng chuyển đổi nhanh

| Chức năng | GitLab (`.gitlab-ci.yml`) | GitHub (`workflow.yml`) |
| :--- | :--- | :--- |
| **Định nghĩa Job** | `job_name:` | `jobs: job_name:` |
| **Lệnh chạy** | `script: - echo hi` | `steps: - run: echo hi` |
| **Image hệ thống** | `image: python:3.9` | `runs-on: ubuntu-latest` |
| **Artifacts** | `artifacts: paths: [...]` | `uses: actions/upload-artifact` |
| **Manual Trigger** | `when: manual` | `on: workflow_dispatch` |

---

**Tài liệu tham khảo**:
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Migrating from GitLab CI to GitHub Actions](https://docs.github.com/en/actions/migrating-to-github-actions/migrating-from-gitlab-cicd-to-github-actions)
