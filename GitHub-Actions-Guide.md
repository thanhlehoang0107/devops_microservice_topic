# GitHub Actions Guide & Migration from GitLab 🐙

## 🎯 Mục tiêu
Chuyển đổi pipeline từ GitLab CI (`.gitlab-ci.yml`) sang GitHub Actions (`.github/workflows/ci-cd.yml`).

---

## 📂 Cấu trúc thư mục
GitHub yêu cầu cấu trúc thư mục cụ thể:

```
devops_exercise/
├── .github/
│   └── workflows/
│       └── ci-cd.yml   <-- File cấu hình chính (thay thế .gitlab-ci.yml)
├── go-service/
├── python-service/
└── ...
```

---

## 🔄 So sánh cú pháp (Syntax Mapping)

| GitLab CI (`.gitlab-ci.yml`) | GitHub Actions (`ci-cd.yml`) |
| :--- | :--- |
| `stages:` | `jobs:` (liệt kê các job) |
| `script:` | `steps: - run:` |
| `image:` | `runs-on: ubuntu-latest` hoặc `container:` |
| `variables:` | `env:` |
| `only: - main` | `on: push: branches: [ main ]` |
| `artifacts:` | `uses: actions/upload-artifact@v3` |
| `dependencies:` | `needs:` |

---

## 🛠️ GitHub Actions Workflow đầy đủ

Dưới đây là nội dung file `.github/workflows/ci-cd.yml` để build, test và push Docker image (tương đương bài Lab hiện tại).

### Setup
1. Tạo thư mục: `mkdir -p .github/workflows`
2. Tạo file: `touch .github/workflows/ci-cd.yml`
3. Copy nội dung sau:

```yaml
name: DevOps Exercise Pipeline

# Trigger: Chạy khi push vào nhanh main hoặc tạo Pull Request
on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

# Định nghĩa các biến môi trường chung
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # === JOB 1: TEST ===
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.10"]
        go-version: ["1.21"]
    
    steps:
      - uses: actions/checkout@v3
      
      # Setup Python environment
      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v4
        with:
          python-version: ${{ matrix.python-version }}
          
      - name: Install Python dependencies
        run: |
          cd python-service
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          # pip install pytest (nếu có test)
          
      # Setup Go environment
      - name: Set up Go ${{ matrix.go-version }}
        uses: actions/setup-go@v4
        with:
          go-version: ${{ matrix.go-version }}
          
      - name: Test Go Service
        run: |
          cd go-service
          go test ./...

  # === JOB 2: BUILD & PUSH DOCKER IMAGES ===
  build-and-push:
    needs: test  # Chỉ chạy sau khi Test thành công
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write # Cấp quyền ghi vào GitHub Packages
      
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Log in to the Container registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # Build & Push Go Service
      - name: Build and push Go Service
        uses: docker/build-push-action@v4
        with:
          context: ./go-service
          push: true
          tags: ${{ env.REGISTRY }}/${{ github.repository }}/go-service:latest
          
      # Build & Push Python Service
      - name: Build and push Python Service
        uses: docker/build-push-action@v4
        with:
          context: ./python-service
          push: true
          tags: ${{ env.REGISTRY }}/${{ github.repository }}/python-service:latest

  # === JOB 3: DEPLOY (Ví dụ Manual hoặc Auto) ===
  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' # Chỉ deploy khi ở branch main
    
    steps:
      - name: Deploy to Production
        run: echo "Executing deployment script..."
        # Thêm các lệnh deploy ở đây (VD: SSH vào server, kubectl apply...)
```

---

## 🔐 Config Secrets trên GitHub

Nếu bạn cần dùng các biến bí mật (như SSH Key, Cloud Credentials):

1. Vào Repository trên GitHub.
2. Chọn **Settings** (bánh răng).
3. Sidebar trái: **Secrets and variables** → **Actions**.
4. Chọn **New repository secret**.
5. Ví dụ:
   - Name: `AWS_ACCESS_KEY_ID`
   - Secret: `AKIA...`

---

## 📦 Container Registry (GHCR)

GitHub có sẵn Registry miễn phí (cho public repo) là **ghcr.io**.
- Workflow trên đã tự động cấu hình login vào `ghcr.io` dùng `GITHUB_TOKEN` (không cần set secret user/pass thủ công như GitLab).
- Image sẽ xuất hiện ở trang chính của Repo, mục **Packages**.

---

## ✅ Best Practices cho GitHub Actions

1. **Sử dụng Matrix Strategy**: Để test trên nhiều version ngôn ngữ (như ví dụ trên).
2. **Caching**: GitHub Actions tính tiền theo phút (với private repo), nên dùng cache để build nhanh hơn.
   ```yaml
   - uses: actions/cache@v3
     with:
       path: ~/.cache/pip
       key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
   ```
3. **Paths Filter**: Chỉ chạy workflow khi code liên quan thay đổi.
   ```yaml
   on:
     push:
       paths:
         - 'python-service/**'
         - 'go-service/**'
   ```
