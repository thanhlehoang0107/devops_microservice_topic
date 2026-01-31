# DevOps Learning Journey - Hướng dẫn chi tiết 📚

**Repository**: [devops_exercise](https://gitlab.com/thanh.lehoang0107-group/devops_exercise)

---

## 🎯 Mục tiêu tổng thể

Học DevOps từ cơ bản đến nâng cao thông qua các bài thực hành, với repository GitLab để lưu trữ code và kết quả.

---

## 📋 Danh sách bài học

### ✅ Bài 0: Setup & Kết nối GitLab

#### Mục tiêu
- Cài đặt Git (version 2.52.0)
- Cấu hình Git user (ThanhRòm / thanhlehoang0107@gmail.com)
- Tạo SSH key cho GitLab
- Kết nối GitLab thành công
- Clone repository `devops_exercise`

---

### 🔄 Bài 1: GitLab CI/CD - Hello World Pipeline
**Độ khó**: ⭐⭐☆☆☆

#### Mục tiêu
- Hiểu cơ bản về GitLab CI/CD
- Tạo file `.gitlab-ci.yml` đầu tiên
- Chạy pipeline thành công
- Hiểu về stages, jobs, và runners

#### Nội dung chi tiết

##### 1. GitLab CI/CD là gì?

**GitLab CI/CD** (Continuous Integration / Continuous Deployment) là hệ thống tự động hóa:
- **CI (Continuous Integration)**: Tự động build và test code mỗi khi có commit
- **CD (Continuous Deployment)**: Tự động deploy code lên server

**Workflow**:
```
Code Push → GitLab detects → Runner executes → Pipeline runs → Results
```

##### 2. Các khái niệm cơ bản

**Pipeline**: Toàn bộ quy trình CI/CD
**Stage**: Giai đoạn trong pipeline (build, test, deploy)
**Job**: Công việc cụ thể trong stage
**Runner**: Máy chạy các jobs (GitLab cung cấp shared runners miễn phí)

##### 3. Cấu trúc file `.gitlab-ci.yml`

File này nằm ở **root của repository** và định nghĩa pipeline.

**Cấu trúc cơ bản**:
```yaml
stages:           # Định nghĩa các stages
  - build
  - test
  - deploy

job_name:         # Tên job
  stage: build    # Thuộc stage nào
  script:         # Commands để chạy
    - echo "Hello"
```

##### 4. Bài thực hành: Hello World Pipeline

**Bước 1**: Tạo file `.gitlab-ci.yml` trong repo

```yaml
# File: .gitlab-ci.yml

# Định nghĩa các stages (chạy tuần tự)
stages:
  - build
  - test
  - deploy

# Job 1: Build
build-job:
  stage: build
  script:
    - echo "Compiling the code..."
    - echo "Build completed successfully!"

# Job 2: Test
test-job:
  stage: test
  script:
    - echo "Running tests..."
    - echo "All tests passed!"

# Job 3: Deploy
deploy-job:
  stage: deploy
  script:
    - echo "Deploying application..."
    - echo "Application deployed!"
```

**Giải thích**:
- `stages`: Định nghĩa 3 giai đoạn: build → test → deploy
- `build-job`: Job chạy trong stage build
- `script`: Danh sách commands sẽ được thực thi
- Jobs trong cùng stage chạy **song song**, các stages chạy **tuần tự**

**Bước 2**: Commit và push

```bash
cd /Users/elsa/DevOps/devops_exercise

# Tạo file .gitlab-ci.yml (dùng editor hoặc command)
cat > .gitlab-ci.yml << 'EOF'
stages:
  - build
  - test
  - deploy

build-job:
  stage: build
  script:
    - echo "Compiling the code..."
    - echo "Build completed successfully!"

test-job:
  stage: test
  script:
    - echo "Running tests..."
    - echo "All tests passed!"

deploy-job:
  stage: deploy
  script:
    - echo "Deploying application..."
    - echo "Application deployed!"
EOF

# Add và commit
git add .gitlab-ci.yml
git commit -m "Add initial CI/CD pipeline"

# Push lên GitLab
git push origin main
```

**Bước 3**: Xem pipeline chạy trên GitLab

1. Mở browser, vào: https://gitlab.com/thanh.lehoang0107-group/devops_exercise
2. Click vào **CI/CD** → **Pipelines** (menu bên trái)
3. Bạn sẽ thấy pipeline đang chạy hoặc đã hoàn thành
4. Click vào pipeline để xem chi tiết từng job

**Kết quả mong đợi**:
- ✅ Pipeline status: **Passed** (màu xanh)
- ✅ 3 jobs đều passed: build-job, test-job, deploy-job
- ✅ Có thể xem logs của từng job

##### 5. Thêm variables và artifacts

**Bước 4**: Cải tiến pipeline với variables

```yaml
# File: .gitlab-ci.yml (version 2)

variables:
  APP_NAME: "DevOps Exercise App"
  VERSION: "1.0.0"

stages:
  - build
  - test
  - deploy

build-job:
  stage: build
  script:
    - echo "Building $APP_NAME version $VERSION..."
    - mkdir -p build
    - echo "Build artifact" > build/app.txt
    - echo "Build completed!"
  artifacts:
    paths:
      - build/
    expire_in: 1 hour

test-job:
  stage: test
  script:
    - echo "Running tests for $APP_NAME..."
    - ls build/  # Kiểm tra artifact từ build-job
    - echo "Tests passed!"
  dependencies:
    - build-job

deploy-job:
  stage: deploy
  script:
    - echo "Deploying $APP_NAME version $VERSION..."
    - ls build/  # Sử dụng artifact
    - echo "Deployed successfully!"
  dependencies:
    - build-job
```

**Giải thích mới**:
- `variables`: Định nghĩa biến môi trường
- `artifacts`: Lưu files/folders để dùng cho jobs sau
- `expire_in`: Artifacts tự động xóa sau 1 giờ
- `dependencies`: Job này cần artifacts từ job nào

**Commit và push**:
```bash
git add .gitlab-ci.yml
git commit -m "Add variables and artifacts to pipeline"
git push origin main
```

##### 6. Thêm điều kiện chạy jobs

**Bước 5**: Chỉ deploy khi push lên branch main

```yaml
# File: .gitlab-ci.yml (version 3)

variables:
  APP_NAME: "DevOps Exercise App"
  VERSION: "1.0.0"

stages:
  - build
  - test
  - deploy

build-job:
  stage: build
  script:
    - echo "Building $APP_NAME version $VERSION..."
    - mkdir -p build
    - echo "Build artifact" > build/app.txt
    - echo "Build completed!"
  artifacts:
    paths:
      - build/
    expire_in: 1 hour

test-job:
  stage: test
  script:
    - echo "Running tests for $APP_NAME..."
    - ls build/
    - echo "Tests passed!"
  dependencies:
    - build-job

deploy-job:
  stage: deploy
  script:
    - echo "Deploying $APP_NAME version $VERSION..."
    - ls build/
    - echo "Deployed successfully!"
  dependencies:
    - build-job
  only:
    - main  # Chỉ chạy khi push lên branch main
```

**Giải thích**:
- `only`: Job chỉ chạy khi điều kiện thỏa mãn
- `only: - main`: Chỉ chạy trên branch main

**Test**: Tạo branch mới và push
```bash
git checkout -b feature/test-pipeline
git add .gitlab-ci.yml
git commit -m "Add only condition to deploy job"
git push origin feature/test-pipeline
```

→ Pipeline sẽ chạy build và test, **KHÔNG chạy deploy**

##### 7. Thêm manual deployment

**Bước 6**: Deploy cần approval thủ công

```yaml
deploy-job:
  stage: deploy
  script:
    - echo "Deploying $APP_NAME version $VERSION..."
    - ls build/
    - echo "Deployed successfully!"
  dependencies:
    - build-job
  only:
    - main
  when: manual  # Cần click manual để chạy
```

**Giải thích**:
- `when: manual`: Job không tự động chạy, cần click "Play" button trên GitLab UI

#### Deliverables

Sau khi hoàn thành bài 1, repo của bạn cần có:

- ✅ File `.gitlab-ci.yml` với ít nhất 3 stages
- ✅ Pipeline chạy thành công (status: passed)
- ✅ Sử dụng variables
- ✅ Sử dụng artifacts
- ✅ Có điều kiện chạy jobs (only/except hoặc rules)
- ✅ File `README.md` mô tả pipeline

#### Câu hỏi kiểm tra

1. Pipeline, Stage, và Job khác nhau như thế nào?
2. Artifacts dùng để làm gì?
3. Sự khác biệt giữa `when: manual` và `when: always`?
4. GitLab Runner là gì?
5. Làm thế nào để job chỉ chạy trên branch cụ thể?

---

### 🔄 Bài 2: Microservices với Python & Go
**Độ khó**: ⭐⭐⭐☆☆

#### Mục tiêu
- Tạo 2 microservices: Python (API Gateway) và Go (Backend)
- Giao tiếp HTTP giữa các services
- Implement timeout handling (30s)
- Event management với auto-increment ID
- In-memory storage với thread-safe operations

#### Kiến trúc hệ thống

```
User (curl) → Python Service (Flask:5000) → Go Service (Golang:8080)
                    ↓                              ↓
              API Gateway                   Event Storage (RAM)
              - Health check                - Ping/pong counter
              - Ping với timeout            - Events với ID tự tăng
              - Event CRUD proxy            - Thread-safe với mutex
              - Statistics                  - Timestamps
```

#### Phần 1: Tạo Go Service (Backend)

**Bước 1**: Tạo cấu trúc thư mục

```bash
cd /Users/elsa/DevOps/devops_exercise
mkdir go-service
cd go-service
```

**Bước 2**: Tạo `go.mod`

```bash
go mod init go-service
```

**Bước 3**: Tạo file `main.go`

```go
package main

import (
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"os"
	"strconv"
	"sync"
	"time"

	"github.com/gorilla/mux"
)

// Event represents an event stored in memory
type Event struct {
	ID        int       `json:"id"`
	Name      string    `json:"name"`
	Timestamp time.Time `json:"timestamp"`
}

// EventStore manages events in memory
type EventStore struct {
	mu         sync.RWMutex
	events     map[int]Event
	nextID     int
	pingCount  int
}

var store = &EventStore{
	events: make(map[int]Event),
	nextID: 1,
}

// Ping endpoint - responds with pong
func pingHandler(w http.ResponseWriter, r *http.Request) {
	store.mu.Lock()
	store.pingCount++
	currentCount := store.pingCount
	store.mu.Unlock()
	
	log.Printf("🏓 Ping received! Count: %d", currentCount)
	
	response := map[string]interface{}{
		"message":   "pong",
		"ping_count": currentCount,
		"timestamp": time.Now(),
	}
	
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(response)
}

// Add event endpoint
func addEventHandler(w http.ResponseWriter, r *http.Request) {
	var input struct {
		Name string `json:"name"`
	}
	
	if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
		http.Error(w, "Invalid request", http.StatusBadRequest)
		return
	}
	
	// Create new event with auto-incrementing ID
	store.mu.Lock()
	event := Event{
		ID:        store.nextID,
		Name:      input.Name,
		Timestamp: time.Now(),
	}
	store.events[event.ID] = event
	store.nextID++
	store.mu.Unlock()
	
	log.Printf("✅ Event added: ID=%d, Name=%s", event.ID, event.Name)
	
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(map[string]interface{}{
		"status":  "success",
		"message": "Event added successfully",
		"event":   event,
	})
}

// Get all events endpoint
func getEventsHandler(w http.ResponseWriter, r *http.Request) {
	store.mu.RLock()
	events := make([]Event, 0, len(store.events))
	for _, event := range store.events {
		events = append(events, event)
	}
	store.mu.RUnlock()
	
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"events": events,
		"count":  len(events),
	})
}

// Delete event by ID endpoint
func deleteEventHandler(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	id, _ := strconv.Atoi(vars["id"])
	
	store.mu.Lock()
	_, exists := store.events[id]
	if !exists {
		store.mu.Unlock()
		http.Error(w, "Event not found", http.StatusNotFound)
		return
	}
	delete(store.events, id)
	store.mu.Unlock()
	
	log.Printf("🗑️  Event deleted: ID=%d", id)
	
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"status":  "success",
		"message": fmt.Sprintf("Event %d deleted", id),
	})
}

func main() {
	r := mux.NewRouter()
	
	r.HandleFunc("/ping", pingHandler).Methods("GET")
	r.HandleFunc("/events", addEventHandler).Methods("POST")
	r.HandleFunc("/events", getEventsHandler).Methods("GET")
	r.HandleFunc("/events/{id}", deleteEventHandler).Methods("DELETE")
	
	port := os.Getenv("PORT")
	if port == "" {
		port = "8080"
	}
	
	log.Printf("🚀 Go service starting on port %s", port)
	http.ListenAndServe(":"+port, r)
}
```

**Bước 4**: Install dependencies

```bash
go get github.com/gorilla/mux
go mod tidy
```

**Bước 5**: Test Go service

```bash
# Terminal 1: Run Go service
go run main.go

# Terminal 2: Test
curl http://localhost:8080/ping
curl -X POST http://localhost:8080/events -H "Content-Type: application/json" -d '{"name": "Test Event"}'
curl http://localhost:8080/events
```

#### Phần 2: Tạo Python Service (API Gateway)

**Bước 1**: Tạo thư mục

```bash
cd /Users/elsa/DevOps/devops_exercise
mkdir python-service
cd python-service
```

**Bước 2**: Tạo `requirements.txt`

```txt
flask==3.0.0
requests==2.31.0
```

**Bước 3**: Tạo file `app.py`

```python
from flask import Flask, jsonify, request
import requests
import os
from datetime import datetime

app = Flask(__name__)

GO_SERVICE_URL = os.getenv('GO_SERVICE_URL', 'http://localhost:8080')
TIMEOUT = 30  # seconds
ping_count = 0

@app.route('/ping', methods=['GET'])
def ping_go_service():
    """Ping Go service với timeout 30s"""
    global ping_count
    
    try:
        response = requests.get(
            f"{GO_SERVICE_URL}/ping",
            timeout=TIMEOUT
        )
        
        if response.status_code == 200:
            ping_count += 1
            data = response.json()
            
            return jsonify({
                'status': 'success',
                'message': 'Pong received from Go service!',
                'ping_count': ping_count,
                'go_response': data,
                'timestamp': datetime.now().isoformat()
            }), 200
            
    except requests.exceptions.Timeout:
        return jsonify({
            'status': 'error',
            'message': 'Go service did not respond within 30 seconds',
            'timestamp': datetime.now().isoformat()
        }), 504
        
    except Exception as e:
        return jsonify({
            'status': 'error',
            'message': str(e),
            'timestamp': datetime.now().isoformat()
        }), 500

@app.route('/events', methods=['POST'])
def add_event():
    """Add event to Go service"""
    data = request.get_json()
    
    if not data or 'name' not in data:
        return jsonify({'status': 'error', 'message': 'Event name required'}), 400
    
    try:
        response = requests.post(
            f"{GO_SERVICE_URL}/events",
            json={'name': data['name']},
            timeout=TIMEOUT
        )
        
        if response.status_code == 201:
            return jsonify({
                'status': 'success',
                'event': response.json(),
                'timestamp': datetime.now().isoformat()
            }), 201
            
    except Exception as e:
        return jsonify({'status': 'error', 'message': str(e)}), 500

@app.route('/events', methods=['GET'])
def get_events():
    """Get all events from Go service"""
    try:
        response = requests.get(f"{GO_SERVICE_URL}/events", timeout=TIMEOUT)
        
        if response.status_code == 200:
            return jsonify({
                'status': 'success',
                'data': response.json(),
                'timestamp': datetime.now().isoformat()
            }), 200
            
    except Exception as e:
        return jsonify({'status': 'error', 'message': str(e)}), 500

@app.route('/events/<int:event_id>', methods=['DELETE'])
def delete_event(event_id):
    """Delete event from Go service"""
    try:
        response = requests.delete(
            f"{GO_SERVICE_URL}/events/{event_id}",
            timeout=TIMEOUT
        )
        
        if response.status_code == 200:
            return jsonify({
                'status': 'success',
                'message': f'Event {event_id} deleted',
                'timestamp': datetime.now().isoformat()
            }), 200
        elif response.status_code == 404:
            return jsonify({'status': 'error', 'message': 'Event not found'}), 404
            
    except Exception as e:
        return jsonify({'status': 'error', 'message': str(e)}), 500

if __name__ == '__main__':
    port = int(os.getenv('PORT', 5000))
    print(f"🚀 Python service starting on port {port}")
    print(f"🔗 Go service URL: {GO_SERVICE_URL}")
    app.run(host='0.0.0.0', port=port, debug=True)
```

**Bước 4**: Setup Python environment

```bash
# Tạo virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

**Bước 5**: Test Python service

```bash
# Terminal 1: Go service (đã chạy)
# Terminal 2: Python service
export GO_SERVICE_URL=http://localhost:8080
export PORT=5001  # Nếu port 5000 bị chiếm
python app.py

# Terminal 3: Test
curl http://localhost:5001/ping
curl -X POST http://localhost:5001/events -H "Content-Type: application/json" -d '{"name": "User Login"}'
curl http://localhost:5001/events
curl -X DELETE http://localhost:5001/events/1
```

#### Phần 3: Test Scenarios

**Scenario 1: Ping/Pong Test**

```bash
# Ping 5 lần và xem counter tăng
for i in {1..5}; do
  echo "=== Ping #$i ==="
  curl http://localhost:5001/ping
  echo -e "\n"
  sleep 1
done
```

**Kết quả mong đợi**:
- `ping_count` tăng từ 1 → 5
- Go service `ping_count` cũng tăng
- Response time < 30s

**Scenario 2: Event Management**

```bash
# Add 3 events
curl -X POST http://localhost:5001/events -H "Content-Type: application/json" -d '{"name": "User Login"}'
curl -X POST http://localhost:5001/events -H "Content-Type: application/json" -d '{"name": "Data Updated"}'
curl -X POST http://localhost:5001/events -H "Content-Type: application/json" -d '{"name": "User Logout"}'

# Get all events
curl http://localhost:5001/events | jq

# Delete event ID 2
curl -X DELETE http://localhost:5001/events/2

# Verify
curl http://localhost:5001/events | jq
```

**Kết quả mong đợi**:
- Events có ID 1, 2, 3 (auto-increment)
- Mỗi event có timestamp
- Sau khi xóa ID 2, chỉ còn ID 1 và 3

**Scenario 3: Timeout Test**

```bash
# Stop Go service (Ctrl+C)
# Ping từ Python
time curl http://localhost:5001/ping

# Kết quả: Sau 30s sẽ báo timeout error
```

#### Deliverables

- ✅ Go service với ping/pong và event CRUD
- ✅ Python service với timeout handling
- ✅ Auto-incrementing IDs
- ✅ Thread-safe operations (mutex)
- ✅ Test scenarios passed

#### Câu hỏi kiểm tra

1. Tại sao cần sử dụng mutex trong Go service?
2. Timeout 30s được implement ở đâu?
3. Auto-increment ID hoạt động như thế nào?
4. Điều gì xảy ra khi Go service restart?
5. Làm thế nào để test timeout scenario?

---

### 🔄 Bài 3: Docker Integration 
**Độ khó**: ⭐⭐⭐☆☆

#### Mục tiêu
- Containerize Python và Go services
- Tạo Dockerfile cho mỗi service
- Docker Compose để orchestrate
- Networking giữa containers
- Health checks

#### Phần 1: Dockerfile cho Go Service

**Tạo file `go-service/Dockerfile`**:

```dockerfile
# Multi-stage build
FROM golang:1.21-alpine AS builder

WORKDIR /app

# Copy go mod files
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY main.go ./

# Build
RUN CGO_ENABLED=0 GOOS=linux go build -o main .

# Final stage - minimal image
FROM alpine:latest

RUN apk --no-cache add ca-certificates

WORKDIR /root/

# Copy binary from builder
COPY --from=builder /app/main .

EXPOSE 8080

CMD ["./main"]
```

**Giải thích**:
- **Multi-stage build**: Build trong golang image, chạy trong alpine (nhỏ hơn)
- **CGO_ENABLED=0**: Static binary, không cần C libraries
- **alpine:latest**: Image nhỏ (~5MB)

**Test build**:

```bash
cd go-service
docker build -t go-service:1.0 .
docker run -p 8080:8080 go-service:1.0
```

#### Phần 2: Dockerfile cho Python Service

**Tạo file `python-service/Dockerfile`**:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Copy requirements first (better caching)
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY app.py .

EXPOSE 5000

# Run with production server
CMD ["python", "app.py"]
```

**Giải thích**:
- **python:3.11-slim**: Smaller than full Python image
- **--no-cache-dir**: Reduce image size
- **COPY requirements first**: Docker layer caching

**Test build**:

```bash
cd python-service
docker build -t python-service:1.0 .
docker run -p 5000:5000 -e GO_SERVICE_URL=http://host.docker.internal:8080 python-service:1.0
```

#### Phần 3: Docker Volumes - Data Persistence

**Vấn đề**: Khi container bị xóa, data bên trong cũng mất theo!

**Giải pháp**: Docker Volumes - lưu trữ data bên ngoài container

##### 3.1. Tại sao cần Volumes?

Hiện tại, Go service lưu events trong RAM:
- ✅ Fast
- ❌ Data mất khi container restart
- ❌ Không share được data giữa containers

**Demo vấn đề**:

```bash
# Start Go service
docker run -d -p 8080:8080 --name go-test go-service:1.0

# Add event
curl -X POST http://localhost:8080/events -H "Content-Type: application/json" -d '{"name": "Test Event"}'

# Get events - có data
curl http://localhost:8080/events

# Restart container
docker restart go-test

# Get events - data mất!
curl http://localhost:8080/events
# → events: []
```

##### 3.2. Các loại Volumes

**1. Named Volumes** (Khuyến nghị):
```bash
# Tạo volume
docker volume create go-data

# List volumes
docker volume ls

# Inspect volume
docker volume inspect go-data

# Sử dụng volume
docker run -d -p 8080:8080 \
  -v go-data:/data \
  --name go-test \
  go-service:1.0
```

**2. Bind Mounts** (Development):
```bash
# Mount thư mục local vào container
docker run -d -p 8080:8080 \
  -v $(pwd)/data:/data \
  --name go-test \
  go-service:1.0
```

**3. Anonymous Volumes**:
```bash
# Docker tự tạo volume
docker run -d -p 8080:8080 \
  -v /data \
  --name go-test \
  go-service:1.0
```

##### 3.3. Thực hành: Persist Events với Volume

**Bước 1**: Cập nhật Go service để lưu vào file

Tạo file `go-service/storage.go`:

```go
package main

import (
	"encoding/json"
	"io/ioutil"
	"log"
	"os"
	"sync"
)

const dataFile = "/data/events.json"

type Storage struct {
	mu     sync.RWMutex
	events map[int]Event
	nextID int
}

func NewStorage() *Storage {
	s := &Storage{
		events: make(map[int]Event),
		nextID: 1,
	}
	s.loadFromFile()
	return s
}

func (s *Storage) loadFromFile() {
	s.mu.Lock()
	defer s.mu.Unlock()
	
	// Tạo thư mục nếu chưa có
	os.MkdirAll("/data", 0755)
	
	data, err := ioutil.ReadFile(dataFile)
	if err != nil {
		log.Printf("No existing data file, starting fresh")
		return
	}
	
	var saved struct {
		Events map[int]Event `json:"events"`
		NextID int           `json:"next_id"`
	}
	
	if err := json.Unmarshal(data, &saved); err != nil {
		log.Printf("Error loading data: %v", err)
		return
	}
	
	s.events = saved.Events
	s.nextID = saved.NextID
	log.Printf("✅ Loaded %d events from disk", len(s.events))
}

func (s *Storage) saveToFile() {
	s.mu.RLock()
	defer s.mu.RUnlock()
	
	data := struct {
		Events map[int]Event `json:"events"`
		NextID int           `json:"next_id"`
	}{
		Events: s.events,
		NextID: s.nextID,
	}
	
	jsonData, err := json.MarshalIndent(data, "", "  ")
	if err != nil {
		log.Printf("Error marshaling data: %v", err)
		return
	}
	
	if err := ioutil.WriteFile(dataFile, jsonData, 0644); err != nil {
		log.Printf("Error saving data: %v", err)
		return
	}
	
	log.Printf("💾 Saved %d events to disk", len(s.events))
}
```

**Bước 2**: Update Dockerfile để tạo volume mount point

```dockerfile
FROM golang:1.21-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY *.go ./
RUN CGO_ENABLED=0 GOOS=linux go build -o main .

FROM alpine:latest

RUN apk --no-cache add ca-certificates
WORKDIR /root/

# Tạo thư mục cho data
RUN mkdir -p /data

COPY --from=builder /app/main .

# Declare volume
VOLUME ["/data"]

EXPOSE 8080
CMD ["./main"]
```

**Bước 3**: Test với volume

```bash
# Build image mới
docker build -t go-service:2.0 ./go-service

# Tạo named volume
docker volume create go-events-data

# Run với volume
docker run -d -p 8080:8080 \
  -v go-events-data:/data \
  --name go-service \
  go-service:2.0

# Add events
curl -X POST http://localhost:8080/events -H "Content-Type: application/json" -d '{"name": "Event 1"}'
curl -X POST http://localhost:8080/events -H "Content-Type: application/json" -d '{"name": "Event 2"}'

# Verify
curl http://localhost:8080/events

# Restart container
docker restart go-service

# Check data - vẫn còn!
curl http://localhost:8080/events
```

**Bước 4**: Inspect volume data

```bash
# Xem volume location
docker volume inspect go-events-data

# Xem data file (trên Mac với Docker Desktop)
docker run --rm -v go-events-data:/data alpine cat /data/events.json
```

##### 3.4. Volume Management Commands

```bash
# List volumes
docker volume ls

# Create volume
docker volume create my-volume

# Inspect volume
docker volume inspect my-volume

# Remove volume
docker volume rm my-volume

# Remove all unused volumes
docker volume prune

# Remove volume khi xóa container
docker run --rm -v my-volume:/data alpine
```

##### 3.5. Bind Mounts cho Development

**Use case**: Muốn edit code và thấy changes ngay lập tức

```bash
# Mount source code vào container
docker run -d -p 5000:5000 \
  -v $(pwd)/python-service:/app \
  -e GO_SERVICE_URL=http://host.docker.internal:8080 \
  --name python-dev \
  python-service:1.0

# Edit app.py → changes reflect ngay
```

**Lưu ý**:
- Bind mounts dùng cho development
- Named volumes dùng cho production
- Bind mounts performance kém hơn trên Mac/Windows

##### 3.6. Volume Best Practices

✅ **DO**:
- Sử dụng named volumes cho production data
- Backup volumes thường xuyên
- Document volumes trong README
- Sử dụng volume drivers cho cloud storage

❌ **DON'T**:
- Lưu sensitive data không encrypt
- Dùng bind mounts trong production
- Quên cleanup unused volumes
- Hardcode paths trong code

##### 3.7. Volume Backup & Restore

**Backup volume**:

```bash
# Backup volume to tar file
docker run --rm \
  -v go-events-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/events-backup.tar.gz -C /data .

# Verify backup
ls -lh events-backup.tar.gz
```

**Restore volume**:

```bash
# Create new volume
docker volume create go-events-data-restored

# Restore from backup
docker run --rm \
  -v go-events-data-restored:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/events-backup.tar.gz -C /data

# Verify
docker run --rm -v go-events-data-restored:/data alpine ls -la /data
```

#### Phần 4: Docker Compose

**Tạo file `docker-compose.yml` ở root**:

```yaml
version: '3.8'

services:
  go-service:
    build:
      context: ./go-service
      dockerfile: Dockerfile
    container_name: go-service
    ports:
      - "8080:8080"
    environment:
      - PORT=8080
    networks:
      - microservices-net
    restart: unless-stopped

  python-service:
    build:
      context: ./python-service
      dockerfile: Dockerfile
    container_name: python-service
    ports:
      - "5000:5000"
    environment:
      - PORT=5000
      - GO_SERVICE_URL=http://go-service:8080
    depends_on:
      - go-service
    networks:
      - microservices-net
    restart: unless-stopped

networks:
  microservices-net:
    driver: bridge
```

**Giải thích**:
- **networks**: Containers có thể giao tiếp qua tên service
- **depends_on**: Python service đợi Go service start
- **GO_SERVICE_URL=http://go-service:8080**: Dùng service name làm hostname

#### Phần 5: Chạy với Docker Compose

**Bước 1**: Build và start

```bash
# Build images
docker-compose build

# Start services
docker-compose up -d

# View logs
docker-compose logs -f
```

**Bước 2**: Test

```bash
# Ping
curl http://localhost:5000/ping

# Add event
curl -X POST http://localhost:5000/events \
  -H "Content-Type: application/json" \
  -d '{"name": "Docker Test"}'

# Get events
curl http://localhost:5000/events
```

**Bước 3**: Stop

```bash
docker-compose down
```

#### Phần 6: Advanced - Health Checks

**Cập nhật `docker-compose.yml`**:

```yaml
services:
  go-service:
    # ... existing config ...
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8080/ping"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 5s

  python-service:
    # ... existing config ...
    depends_on:
      go-service:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import requests; requests.get('http://localhost:5000/ping')"]
      interval: 30s
      timeout: 3s
      retries: 3
```

**Giải thích**:
- Python service chỉ start khi Go service healthy
- Health check chạy mỗi 30s
- Retry 3 lần nếu fail

#### Phần 7: GitLab CI/CD với Docker

**Cập nhật `.gitlab-ci.yml`**:

```yaml
variables:
  APP_NAME: "DevOps Microservices"
  VERSION: "2.0.0"

stages:
  - build
  - test
  - docker-build

# Build Go
build-go:
  stage: build
  image: golang:1.21-alpine
  script:
    - cd go-service
    - go mod download
    - go build -o main .

# Build Python
build-python:
  stage: build
  image: python:3.11-slim
  script:
    - cd python-service
    - pip install -r requirements.txt

# Docker Build - Go
docker-build-go:
  stage: docker-build
  image: docker:24-dind
  services:
    - docker:24-dind
  script:
    - cd go-service
    - docker build -t go-service:$VERSION .
  only:
    - main

# Docker Build - Python
docker-build-python:
  stage: docker-build
  image: docker:24-dind
  services:
    - docker:24-dind
  script:
    - cd python-service
    - docker build -t python-service:$VERSION .
  only:
    - main
```

#### Deliverables

- ✅ Dockerfile cho Go service (multi-stage)
- ✅ Dockerfile cho Python service
- ✅ docker-compose.yml với networking
- ✅ Health checks
- ✅ GitLab CI/CD builds Docker images
- ✅ Services chạy thành công trong containers

#### Câu hỏi kiểm tra

1. Multi-stage build có lợi ích gì?
2. Tại sao dùng `alpine` image?
3. Docker networking hoạt động như thế nào?
4. Health check khác gì với depends_on?
5. Làm thế nào để debug container đang chạy?

---

## 📖 Tài liệu tham khảo

### GitLab CI/CD
- [GitLab CI/CD Documentation](https://docs.gitlab.com/ee/ci/)
- [GitLab CI/CD Quick Start](https://docs.gitlab.com/ee/ci/quick_start/)
- [.gitlab-ci.yml Reference](https://docs.gitlab.com/ee/ci/yaml/)

### Microservices & APIs
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Go Web Development](https://go.dev/doc/articles/wiki/)
- [Gorilla Mux Router](https://github.com/gorilla/mux)
- [Python Requests Library](https://requests.readthedocs.io/)
- [RESTful API Design](https://restfulapi.net/)

### Docker
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Dockerfile Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Multi-stage Builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker Networking](https://docs.docker.com/network/)

### Go Programming
- [A Tour of Go](https://go.dev/tour/)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go by Example](https://gobyexample.com/)
- [Go Concurrency Patterns](https://go.dev/blog/pipelines)

### Python Programming
- [Python Official Documentation](https://docs.python.org/3/)
- [Real Python Tutorials](https://realpython.com/)
- [Flask Mega-Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world)

---

## 💡 Tips & Best Practices

### Git & GitLab
- Commit messages nên rõ ràng và mô tả được thay đổi
- Sử dụng branches cho features mới
- Review code trước khi merge
- Tag versions cho releases

### Microservices
- Mỗi service nên có một responsibility rõ ràng
- Implement health checks cho tất cả services
- Handle timeouts và retries
- Log đầy đủ để debug
- Sử dụng environment variables cho config

### Docker
- Sử dụng .dockerignore để giảm image size
- Multi-stage builds cho production
- Không hardcode secrets trong Dockerfile
- Tag images với version cụ thể
- Clean up unused images và containers

### Security
- Không commit secrets vào Git
- Sử dụng environment variables cho sensitive data
- Update dependencies thường xuyên
- Scan images cho vulnerabilities
- Implement rate limiting

---

---

## 🎯 Bài tiếp theo

---

### 🔄 Bài 4: Kubernetes Basics
**Độ khó**: ⭐⭐⭐⭐☆

#### Mục tiêu
- Hiểu kiến trúc Kubernetes
- Setup Kubernetes local (minikube/kind)
- Deploy microservices lên K8s
- Pods, Deployments, Services
- ConfigMaps và Secrets
- Scaling và Load Balancing

#### Kiến trúc Kubernetes

```
┌─────────────────────────────────────────┐
│         Kubernetes Cluster              │
│  ┌───────────────────────────────────┐  │
│  │      Control Plane (Master)       │  │
│  │  - API Server                     │  │
│  │  - Scheduler                      │  │
│  │  - Controller Manager             │  │
│  │  - etcd (database)                │  │
│  └───────────────────────────────────┘  │
│                                          │
│  ┌───────────────────────────────────┐  │
│  │         Worker Nodes              │  │
│  │  ┌─────────────────────────────┐  │  │
│  │  │  Pod (Go Service)           │  │  │
│  │  │  - Container: go-service    │  │  │
│  │  │  - Volume: events-data      │  │  │
│  │  └─────────────────────────────┘  │  │
│  │  ┌─────────────────────────────┐  │  │
│  │  │  Pod (Python Service)       │  │  │
│  │  │  - Container: python-svc    │  │  │
│  │  └─────────────────────────────┘  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

#### Phần 1: Setup Kubernetes Local

**Option 1: Minikube** (Khuyến nghị cho Mac)

```bash
# Install minikube
brew install minikube

# Start cluster
minikube start --driver=docker

# Verify
kubectl cluster-info
kubectl get nodes

# Enable dashboard
minikube dashboard
```

**Option 2: Kind** (Kubernetes in Docker)

```bash
# Install kind
brew install kind

# Create cluster
kind create cluster --name devops-cluster

# Verify
kubectl cluster-info
kubectl get nodes
```

**Install kubectl** (nếu chưa có):

```bash
brew install kubectl

# Verify
kubectl version --client
```

#### Phần 2: Kubernetes Basics

##### 2.1. Pods - Đơn vị nhỏ nhất

**Pod** = 1 hoặc nhiều containers chạy cùng nhau

**Tạo file `k8s/go-pod.yaml`**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: go-service-pod
  labels:
    app: go-service
spec:
  containers:
  - name: go-service
    image: go-service:2.0
    ports:
    - containerPort: 8080
    env:
    - name: PORT
      value: "8080"
```

**Deploy pod**:

```bash
# Build image và load vào minikube
eval $(minikube docker-env)
docker build -t go-service:2.0 ./go-service

# Apply pod
kubectl apply -f k8s/go-pod.yaml

# Check pod
kubectl get pods
kubectl describe pod go-service-pod

# View logs
kubectl logs go-service-pod

# Port forward để test
kubectl port-forward go-service-pod 8080:8080

# Test
curl http://localhost:8080/ping
```

**Xóa pod**:

```bash
kubectl delete pod go-service-pod
```

##### 2.2. Deployments - Quản lý Pods

**Deployment** = Quản lý nhiều Pods, auto-restart, rolling updates

**Tạo file `k8s/go-deployment.yaml`**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-service
  labels:
    app: go-service
spec:
  replicas: 2  # Chạy 2 pods
  selector:
    matchLabels:
      app: go-service
  template:
    metadata:
      labels:
        app: go-service
    spec:
      containers:
      - name: go-service
        image: go-service:2.0
        ports:
        - containerPort: 8080
        env:
        - name: PORT
          value: "8080"
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
```

**Deploy**:

```bash
# Apply deployment
kubectl apply -f k8s/go-deployment.yaml

# Check deployment
kubectl get deployments
kubectl get pods

# Scale up/down
kubectl scale deployment go-service --replicas=3
kubectl get pods

# Update image
kubectl set image deployment/go-service go-service=go-service:3.0

# Rollback
kubectl rollout undo deployment/go-service

# Check rollout status
kubectl rollout status deployment/go-service
```

##### 2.3. Services - Networking

**Service** = Load balancer cho Pods

**Tạo file `k8s/go-service.yaml`**:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: go-service
spec:
  selector:
    app: go-service
  ports:
  - protocol: TCP
    port: 8080        # Service port
    targetPort: 8080  # Container port
  type: ClusterIP     # Internal only
```

**3 loại Services**:

1. **ClusterIP** (default): Internal only
2. **NodePort**: Expose trên node IP
3. **LoadBalancer**: External load balancer (cloud)

**Deploy service**:

```bash
# Apply service
kubectl apply -f k8s/go-service.yaml

# Check service
kubectl get services
kubectl describe service go-service

# Test từ bên trong cluster
kubectl run test-pod --image=alpine --rm -it -- sh
# Trong pod:
wget -qO- http://go-service:8080/ping
```

**NodePort example**:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: go-service-nodeport
spec:
  selector:
    app: go-service
  ports:
  - protocol: TCP
    port: 8080
    targetPort: 8080
    nodePort: 30080  # External port (30000-32767)
  type: NodePort
```

```bash
# Apply
kubectl apply -f k8s/go-service-nodeport.yaml

# Get URL (minikube)
minikube service go-service-nodeport --url

# Test
curl $(minikube service go-service-nodeport --url)/ping
```

#### Phần 3: ConfigMaps và Secrets

##### 3.1. ConfigMaps - Configuration

**Tạo file `k8s/app-config.yaml`**:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  GO_SERVICE_URL: "http://go-service:8080"
  LOG_LEVEL: "info"
  APP_NAME: "DevOps Microservices"
```

**Sử dụng trong Deployment**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: python-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: python-service
  template:
    metadata:
      labels:
        app: python-service
    spec:
      containers:
      - name: python-service
        image: python-service:1.0
        ports:
        - containerPort: 5000
        envFrom:
        - configMapRef:
            name: app-config
        # Hoặc từng env var:
        # env:
        # - name: GO_SERVICE_URL
        #   valueFrom:
        #     configMapKeyRef:
        #       name: app-config
        #       key: GO_SERVICE_URL
```

**Commands**:

```bash
# Create from file
kubectl create configmap app-config --from-file=config.properties

# Create from literal
kubectl create configmap app-config \
  --from-literal=GO_SERVICE_URL=http://go-service:8080 \
  --from-literal=LOG_LEVEL=info

# View
kubectl get configmaps
kubectl describe configmap app-config

# Edit
kubectl edit configmap app-config
```

##### 3.2. Secrets - Sensitive Data

**Tạo file `k8s/app-secrets.yaml`**:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  # Base64 encoded values
  DB_PASSWORD: cGFzc3dvcmQxMjM=  # password123
  API_KEY: bXktc2VjcmV0LWtleQ==    # my-secret-key
```

**Encode/Decode**:

```bash
# Encode
echo -n "password123" | base64

# Decode
echo "cGFzc3dvcmQxMjM=" | base64 -d
```

**Sử dụng trong Deployment**:

```yaml
spec:
  containers:
  - name: go-service
    image: go-service:2.0
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: app-secrets
          key: DB_PASSWORD
    # Mount as files
    volumeMounts:
    - name: secret-volume
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: secret-volume
    secret:
      secretName: app-secrets
```

**Commands**:

```bash
# Create from literal
kubectl create secret generic app-secrets \
  --from-literal=DB_PASSWORD=password123 \
  --from-literal=API_KEY=my-secret-key

# View (data hidden)
kubectl get secrets
kubectl describe secret app-secrets

# View actual data
kubectl get secret app-secrets -o yaml
```

#### Phần 4: Deploy Full Microservices Stack

**Tạo thư mục `k8s/`**:

```
k8s/
├── namespace.yaml
├── configmap.yaml
├── go-deployment.yaml
├── go-service.yaml
├── python-deployment.yaml
├── python-service.yaml
└── ingress.yaml
```

**1. Namespace** (`k8s/namespace.yaml`):

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: devops-microservices
```

**2. ConfigMap** (`k8s/configmap.yaml`):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: devops-microservices
data:
  GO_SERVICE_URL: "http://go-service:8080"
  LOG_LEVEL: "info"
```

**3. Go Deployment** (`k8s/go-deployment.yaml`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-service
  namespace: devops-microservices
spec:
  replicas: 2
  selector:
    matchLabels:
      app: go-service
  template:
    metadata:
      labels:
        app: go-service
    spec:
      containers:
      - name: go-service
        image: go-service:2.0
        ports:
        - containerPort: 8080
        env:
        - name: PORT
          value: "8080"
        livenessProbe:
          httpGet:
            path: /ping
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ping
            port: 8080
          initialDelaySeconds: 3
          periodSeconds: 5
```

**4. Go Service** (`k8s/go-service.yaml`):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: go-service
  namespace: devops-microservices
spec:
  selector:
    app: go-service
  ports:
  - protocol: TCP
    port: 8080
    targetPort: 8080
  type: ClusterIP
```

**5. Python Deployment** (`k8s/python-deployment.yaml`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: python-service
  namespace: devops-microservices
spec:
  replicas: 2
  selector:
    matchLabels:
      app: python-service
  template:
    metadata:
      labels:
        app: python-service
    spec:
      containers:
      - name: python-service
        image: python-service:1.0
        ports:
        - containerPort: 5000
        envFrom:
        - configMapRef:
            name: app-config
        livenessProbe:
          httpGet:
            path: /ping
            port: 5000
          initialDelaySeconds: 10
          periodSeconds: 15
```

**6. Python Service** (`k8s/python-service.yaml`):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: python-service
  namespace: devops-microservices
spec:
  selector:
    app: python-service
  ports:
  - protocol: TCP
    port: 5000
    targetPort: 5000
  type: NodePort
```

**Deploy toàn bộ stack**:

```bash
# Build images
eval $(minikube docker-env)
docker build -t go-service:2.0 ./go-service
docker build -t python-service:1.0 ./python-service

# Apply all manifests
kubectl apply -f k8s/

# Check everything
kubectl get all -n devops-microservices

# Get service URL
minikube service python-service -n devops-microservices --url

# Test
curl $(minikube service python-service -n devops-microservices --url)/ping
```

#### Phần 5: Persistent Volumes

**PersistentVolume (PV)** = Storage resource  
**PersistentVolumeClaim (PVC)** = Request for storage

**Tạo file `k8s/pv-pvc.yaml`**:

```yaml
# PersistentVolume
apiVersion: v1
kind: PersistentVolume
metadata:
  name: go-events-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/go-events
---
# PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: go-events-pvc
  namespace: devops-microservices
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

**Sử dụng trong Deployment**:

```yaml
spec:
  template:
    spec:
      containers:
      - name: go-service
        volumeMounts:
        - name: events-storage
          mountPath: /data
      volumes:
      - name: events-storage
        persistentVolumeClaim:
          claimName: go-events-pvc
```

#### Phần 6: Useful Commands

```bash
# Pods
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs -f <pod-name>  # Follow logs
kubectl exec -it <pod-name> -- sh

# Deployments
kubectl get deployments
kubectl scale deployment <name> --replicas=3
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>

# Services
kubectl get services
kubectl describe service <name>

# ConfigMaps & Secrets
kubectl get configmaps
kubectl get secrets
kubectl describe configmap <name>

# Namespaces
kubectl get namespaces
kubectl get all -n <namespace>

# Debug
kubectl describe <resource> <name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- sh
kubectl port-forward <pod-name> 8080:8080

# Cleanup
kubectl delete -f k8s/
kubectl delete namespace devops-microservices
```

#### Deliverables

- ✅ Kubernetes cluster running (minikube/kind)
- ✅ Deployments cho Go và Python services
- ✅ Services cho networking
- ✅ ConfigMaps cho configuration
- ✅ Secrets cho sensitive data
- ✅ PersistentVolumes cho data
- ✅ Full stack chạy thành công trên K8s

#### Câu hỏi kiểm tra

1. Pod và Deployment khác nhau như thế nào?
2. 3 loại Services là gì? Khi nào dùng loại nào?
3. ConfigMap và Secret khác nhau gì?
4. Liveness probe và Readiness probe khác nhau thế nào?
5. Làm thế nào để scale deployment?

---


**Độ khó**: ⭐⭐⭐⭐☆

#### Mục tiêu
- Setup Prometheus cho metrics collection
- Grafana cho visualization
- Loki cho logging
- Alertmanager cho notifications
- Monitor microservices trên Kubernetes

#### Kiến trúc Monitoring Stack

```
┌─────────────────────────────────────────────────┐
│           Monitoring Stack                      │
│                                                 │
│  ┌──────────────┐      ┌──────────────┐        │
│  │  Go Service  │      │ Python Svc   │        │
│  │  :8080       │      │ :5000        │        │
│  └──────┬───────┘      └──────┬───────┘        │
│         │ metrics             │ metrics         │
│         │ logs                │ logs            │
│         ▼                     ▼                 │
│  ┌──────────────────────────────────┐          │
│  │        Prometheus :9090          │          │
│  │  - Scrape metrics                │          │
│  │  - Store time-series data        │          │
│  │  - Alerting rules                │          │
│  └──────────┬───────────────────────┘          │
│             │                                   │
│             ▼                                   │
│  ┌──────────────────────────────────┐          │
│  │         Grafana :3000            │          │
│  │  - Dashboards                    │          │
│  │  - Visualizations                │          │
│  │  - Alerts                        │          │
│  └──────────────────────────────────┘          │
│                                                 │
│  ┌──────────────────────────────────┐          │
│  │         Loki :3100               │          │
│  │  - Log aggregation               │          │
│  │  - Query logs                    │          │
│  └──────────────────────────────────┘          │
└─────────────────────────────────────────────────┘
```

#### Phần 1: Prometheus - Metrics Collection

##### 1.1. Cài đặt Prometheus trên Kubernetes

**Tạo file `monitoring/prometheus-config.yaml`**:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
  namespace: devops-microservices
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
      evaluation_interval: 15s
    
    scrape_configs:
      # Prometheus itself
      - job_name: 'prometheus'
        static_configs:
          - targets: ['localhost:9090']
      
      # Go service
      - job_name: 'go-service'
        kubernetes_sd_configs:
          - role: pod
            namespaces:
              names:
                - devops-microservices
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_label_app]
            regex: go-service
            action: keep
          - source_labels: [__meta_kubernetes_pod_ip]
            target_label: __address__
            replacement: ${1}:8080
      
      # Python service
      - job_name: 'python-service'
        kubernetes_sd_configs:
          - role: pod
            namespaces:
              names:
                - devops-microservices
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_label_app]
            regex: python-service
            action: keep
          - source_labels: [__meta_kubernetes_pod_ip]
            target_label: __address__
            replacement: ${1}:5000
```

**Tạo file `monitoring/prometheus-deployment.yaml`**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
  namespace: devops-microservices
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      containers:
      - name: prometheus
        image: prom/prometheus:v2.45.0
        args:
          - '--config.file=/etc/prometheus/prometheus.yml'
          - '--storage.tsdb.path=/prometheus'
          - '--web.console.libraries=/usr/share/prometheus/console_libraries'
          - '--web.console.templates=/usr/share/prometheus/consoles'
        ports:
        - containerPort: 9090
        volumeMounts:
        - name: config-volume
          mountPath: /etc/prometheus
        - name: storage-volume
          mountPath: /prometheus
      volumes:
      - name: config-volume
        configMap:
          name: prometheus-config
      - name: storage-volume
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus
  namespace: devops-microservices
spec:
  selector:
    app: prometheus
  ports:
  - port: 9090
    targetPort: 9090
  type: NodePort
```

**Deploy Prometheus**:

```bash
# Apply configs
kubectl apply -f monitoring/prometheus-config.yaml
kubectl apply -f monitoring/prometheus-deployment.yaml

# Check
kubectl get pods -n devops-microservices | grep prometheus

# Access Prometheus UI
minikube service prometheus -n devops-microservices
```

##### 1.2. Thêm Metrics vào Go Service

**Update `go-service/main.go`**:

```go
package main

import (
	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promhttp"
	// ... existing imports
)

var (
	// Counter: số lần ping
	pingCounter = prometheus.NewCounter(
		prometheus.CounterOpts{
			Name: "go_service_ping_total",
			Help: "Total number of pings received",
		},
	)
	
	// Gauge: số events hiện tại
	eventsGauge = prometheus.NewGauge(
		prometheus.GaugeOpts{
			Name: "go_service_events_count",
			Help: "Current number of events stored",
		},
	)
	
	// Histogram: response time
	responseTime = prometheus.NewHistogramVec(
		prometheus.HistogramOpts{
			Name:    "go_service_response_time_seconds",
			Help:    "Response time in seconds",
			Buckets: prometheus.DefBuckets,
		},
		[]string{"endpoint"},
	)
)

func init() {
	// Register metrics
	prometheus.MustRegister(pingCounter)
	prometheus.MustRegister(eventsGauge)
	prometheus.MustRegister(responseTime)
}

func pingHandler(w http.ResponseWriter, r *http.Request) {
	timer := prometheus.NewTimer(responseTime.WithLabelValues("/ping"))
	defer timer.ObserveDuration()
	
	pingCounter.Inc()  // Increment counter
	
	// ... existing code ...
}

func addEventHandler(w http.ResponseWriter, r *http.Request) {
	timer := prometheus.NewTimer(responseTime.WithLabelValues("/events"))
	defer timer.ObserveDuration()
	
	// ... existing code ...
	
	eventsGauge.Set(float64(len(store.events)))  // Update gauge
}

func main() {
	r := mux.NewRouter()
	
	// Existing routes
	r.HandleFunc("/ping", pingHandler).Methods("GET")
	r.HandleFunc("/events", addEventHandler).Methods("POST")
	// ...
	
	// Metrics endpoint
	r.Handle("/metrics", promhttp.Handler())
	
	// ... rest of main
}
```

**Update `go-service/go.mod`**:

```bash
go get github.com/prometheus/client_golang/prometheus
go get github.com/prometheus/client_golang/prometheus/promhttp
go mod tidy
```

##### 1.3. Thêm Metrics vào Python Service

**Update `python-service/app.py`**:

```python
from flask import Flask, jsonify, request
from prometheus_client import Counter, Gauge, Histogram, generate_latest
import time

app = Flask(__name__)

# Metrics
ping_counter = Counter('python_service_ping_total', 'Total pings to Go service')
request_duration = Histogram('python_service_request_duration_seconds', 
                             'Request duration', ['endpoint'])
events_counter = Counter('python_service_events_total', 
                        'Total events processed', ['operation'])

@app.route('/ping', methods=['GET'])
@request_duration.labels(endpoint='/ping').time()
def ping_go_service():
    ping_counter.inc()
    # ... existing code ...

@app.route('/events', methods=['POST'])
@request_duration.labels(endpoint='/events').time()
def add_event():
    events_counter.labels(operation='add').inc()
    # ... existing code ...

@app.route('/metrics', methods=['GET'])
def metrics():
    return generate_latest()

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**Update `python-service/requirements.txt`**:

```txt
flask==3.0.0
requests==2.31.0
prometheus-client==0.17.1
```

**Test metrics**:

```bash
# Rebuild images
docker build -t go-service:2.0 ./go-service
docker build -t python-service:1.0 ./python-service

# Redeploy
kubectl rollout restart deployment/go-service -n devops-microservices
kubectl rollout restart deployment/python-service -n devops-microservices

# Test metrics endpoints
kubectl port-forward deployment/go-service 8080:8080 -n devops-microservices
curl http://localhost:8080/metrics

kubectl port-forward deployment/python-service 5000:5000 -n devops-microservices
curl http://localhost:5000/metrics
```

#### Phần 2: Grafana - Visualization

##### 2.1. Deploy Grafana

**Tạo file `monitoring/grafana-deployment.yaml`**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
  namespace: devops-microservices
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
      - name: grafana
        image: grafana/grafana:10.0.0
        ports:
        - containerPort: 3000
        env:
        - name: GF_SECURITY_ADMIN_PASSWORD
          value: "admin123"
        - name: GF_USERS_ALLOW_SIGN_UP
          value: "false"
        volumeMounts:
        - name: grafana-storage
          mountPath: /var/lib/grafana
      volumes:
      - name: grafana-storage
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: grafana
  namespace: devops-microservices
spec:
  selector:
    app: grafana
  ports:
  - port: 3000
    targetPort: 3000
  type: NodePort
```

**Deploy**:

```bash
kubectl apply -f monitoring/grafana-deployment.yaml

# Access Grafana
minikube service grafana -n devops-microservices

# Login: admin / admin123
```

##### 2.2. Configure Prometheus Data Source

1. **Login to Grafana** (admin/admin123)
2. **Add Data Source**:
   - Click ⚙️ → Data Sources → Add data source
   - Select **Prometheus**
   - URL: `http://prometheus:9090`
   - Click **Save & Test**

##### 2.3. Create Dashboard

**Tạo file `monitoring/grafana-dashboard.json`**:

```json
{
  "dashboard": {
    "title": "Microservices Monitoring",
    "panels": [
      {
        "id": 1,
        "title": "Go Service - Ping Count",
        "type": "graph",
        "targets": [
          {
            "expr": "go_service_ping_total",
            "legendFormat": "Pings"
          }
        ]
      },
      {
        "id": 2,
        "title": "Go Service - Events Count",
        "type": "stat",
        "targets": [
          {
            "expr": "go_service_events_count"
          }
        ]
      },
      {
        "id": 3,
        "title": "Response Time (95th percentile)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(go_service_response_time_seconds_bucket[5m]))",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "id": 4,
        "title": "Python Service - Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(python_service_ping_total[1m])",
            "legendFormat": "Requests/sec"
          }
        ]
      }
    ]
  }
}
```

**Import Dashboard**:
1. Click **+** → Import
2. Upload `grafana-dashboard.json`
3. Select Prometheus data source
4. Click **Import**

##### 2.4. Key Metrics to Monitor

```promql
# Request rate
rate(go_service_ping_total[5m])

# Error rate
rate(go_service_errors_total[5m])

# Response time (95th percentile)
histogram_quantile(0.95, rate(go_service_response_time_seconds_bucket[5m]))

# Active events
go_service_events_count

# Memory usage
go_memstats_alloc_bytes

# CPU usage
rate(process_cpu_seconds_total[5m])
```

#### Phần 3: Loki - Log Aggregation

##### 3.1. Deploy Loki

**Tạo file `monitoring/loki-deployment.yaml`**:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: loki-config
  namespace: devops-microservices
data:
  loki.yaml: |
    auth_enabled: false
    
    server:
      http_listen_port: 3100
    
    ingester:
      lifecycler:
        ring:
          kvstore:
            store: inmemory
          replication_factor: 1
      chunk_idle_period: 5m
      chunk_retain_period: 30s
    
    schema_config:
      configs:
        - from: 2020-10-24
          store: boltdb
          object_store: filesystem
          schema: v11
          index:
            prefix: index_
            period: 24h
    
    storage_config:
      boltdb:
        directory: /loki/index
      filesystem:
        directory: /loki/chunks
    
    limits_config:
      enforce_metric_name: false
      reject_old_samples: true
      reject_old_samples_max_age: 168h
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: loki
  namespace: devops-microservices
spec:
  replicas: 1
  selector:
    matchLabels:
      app: loki
  template:
    metadata:
      labels:
        app: loki
    spec:
      containers:
      - name: loki
        image: grafana/loki:2.8.0
        args:
          - -config.file=/etc/loki/loki.yaml
        ports:
        - containerPort: 3100
        volumeMounts:
        - name: config
          mountPath: /etc/loki
        - name: storage
          mountPath: /loki
      volumes:
      - name: config
        configMap:
          name: loki-config
      - name: storage
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: loki
  namespace: devops-microservices
spec:
  selector:
    app: loki
  ports:
  - port: 3100
    targetPort: 3100
```

**Deploy**:

```bash
kubectl apply -f monitoring/loki-deployment.yaml
```

##### 3.2. Deploy Promtail (Log Shipper)

**Tạo file `monitoring/promtail-daemonset.yaml`**:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: promtail-config
  namespace: devops-microservices
data:
  promtail.yaml: |
    server:
      http_listen_port: 9080
    
    positions:
      filename: /tmp/positions.yaml
    
    clients:
      - url: http://loki:3100/loki/api/v1/push
    
    scrape_configs:
      - job_name: kubernetes-pods
        kubernetes_sd_configs:
          - role: pod
            namespaces:
              names:
                - devops-microservices
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_label_app]
            target_label: app
          - source_labels: [__meta_kubernetes_namespace]
            target_label: namespace
          - source_labels: [__meta_kubernetes_pod_name]
            target_label: pod
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: promtail
  namespace: devops-microservices
spec:
  selector:
    matchLabels:
      app: promtail
  template:
    metadata:
      labels:
        app: promtail
    spec:
      containers:
      - name: promtail
        image: grafana/promtail:2.8.0
        args:
          - -config.file=/etc/promtail/promtail.yaml
        volumeMounts:
        - name: config
          mountPath: /etc/promtail
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      volumes:
      - name: config
        configMap:
          name: promtail-config
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

**Deploy**:

```bash
kubectl apply -f monitoring/promtail-daemonset.yaml
```

##### 3.3. Add Loki to Grafana

1. **Add Data Source**:
   - ⚙️ → Data Sources → Add data source
   - Select **Loki**
   - URL: `http://loki:3100`
   - Save & Test

2. **Query Logs**:
   - Go to **Explore**
   - Select **Loki** data source
   - Query: `{app="go-service"}`
   - Query: `{app="python-service"} |= "error"`

##### 3.4. Useful LogQL Queries

```logql
# All logs from go-service
{app="go-service"}

# Errors only
{app="python-service"} |= "error"

# Logs with specific text
{app="go-service"} |= "Event added"

# Rate of errors
rate({app="python-service"} |= "error" [5m])

# Count by level
sum by (level) (count_over_time({app="go-service"}[5m]))
```

#### Phần 4: Alerting

##### 4.1. Prometheus Alert Rules

**Tạo file `monitoring/alert-rules.yaml`**:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-rules
  namespace: devops-microservices
data:
  alerts.yml: |
    groups:
      - name: microservices
        interval: 30s
        rules:
          # High error rate
          - alert: HighErrorRate
            expr: rate(go_service_errors_total[5m]) > 0.05
            for: 5m
            labels:
              severity: warning
            annotations:
              summary: "High error rate detected"
              description: "Error rate is {{ $value }} errors/sec"
          
          # Service down
          - alert: ServiceDown
            expr: up{job="go-service"} == 0
            for: 1m
            labels:
              severity: critical
            annotations:
              summary: "Go service is down"
              description: "Go service has been down for 1 minute"
          
          # High response time
          - alert: HighResponseTime
            expr: histogram_quantile(0.95, rate(go_service_response_time_seconds_bucket[5m])) > 1
            for: 5m
            labels:
              severity: warning
            annotations:
              summary: "High response time"
              description: "95th percentile response time is {{ $value }}s"
          
          # Low events count
          - alert: NoEvents
            expr: go_service_events_count == 0
            for: 10m
            labels:
              severity: info
            annotations:
              summary: "No events in storage"
              description: "Event count has been 0 for 10 minutes"
```

**Update Prometheus config để load rules**:

```yaml
# Add to prometheus-config.yaml
rule_files:
  - /etc/prometheus/alerts.yml
```

##### 4.2. Grafana Alerts

**Create Alert in Dashboard**:
1. Edit panel
2. Click **Alert** tab
3. Create alert rule:
   - Name: High Response Time
   - Condition: `WHEN avg() OF query(A, 5m, now) IS ABOVE 1`
   - Evaluate every: 1m
   - For: 5m

#### Phần 5: Complete Monitoring Stack

**Deploy toàn bộ stack**:

```bash
# Create namespace
kubectl create namespace devops-microservices

# Deploy monitoring stack
kubectl apply -f monitoring/prometheus-config.yaml
kubectl apply -f monitoring/prometheus-deployment.yaml
kubectl apply -f monitoring/grafana-deployment.yaml
kubectl apply -f monitoring/loki-deployment.yaml
kubectl apply -f monitoring/promtail-daemonset.yaml
kubectl apply -f monitoring/alert-rules.yaml

# Deploy microservices (with metrics)
kubectl apply -f k8s/

# Check all pods
kubectl get pods -n devops-microservices

# Access services
minikube service prometheus -n devops-microservices
minikube service grafana -n devops-microservices
```

**Generate traffic for testing**:

```bash
# Get Python service URL
URL=$(minikube service python-service -n devops-microservices --url)

# Generate requests
for i in {1..100}; do
  curl $URL/ping
  curl -X POST $URL/events -H "Content-Type: application/json" -d "{\"name\": \"Event $i\"}"
  sleep 1
done
```

#### Phần 6: Best Practices

##### Metrics Best Practices

✅ **DO**:
- Use Counter for cumulative values (requests, errors)
- Use Gauge for current values (memory, connections)
- Use Histogram for distributions (response time)
- Label metrics appropriately
- Keep cardinality low (avoid high-cardinality labels)

❌ **DON'T**:
- Don't use timestamps in labels
- Don't create too many metrics
- Don't use Gauge for counters
- Don't expose sensitive data in metrics

##### Logging Best Practices

✅ **DO**:
- Use structured logging (JSON)
- Include context (request ID, user ID)
- Log at appropriate levels (DEBUG, INFO, WARN, ERROR)
- Log errors with stack traces
- Include timestamps

❌ **DON'T**:
- Don't log sensitive data (passwords, tokens)
- Don't log too much (performance impact)
- Don't use string concatenation for logs
- Don't ignore log rotation

##### Dashboard Best Practices

✅ **DO**:
- Group related metrics
- Use appropriate visualization types
- Set meaningful time ranges
- Add descriptions to panels
- Use variables for flexibility

❌ **DON'T**:
- Don't overcrowd dashboards
- Don't use too many colors
- Don't forget to set units
- Don't ignore mobile view

#### Deliverables

- ✅ Prometheus collecting metrics
- ✅ Grafana dashboards working
- ✅ Loki aggregating logs
- ✅ Promtail shipping logs
- ✅ Alert rules configured
- ✅ Full monitoring stack on K8s

#### Câu hỏi kiểm tra

1. Counter, Gauge, và Histogram khác nhau như thế nào?
2. Prometheus scrape metrics như thế nào?
3. Loki khác gì với Elasticsearch?
4. LogQL query syntax như thế nào?
5. Làm thế nào để tạo alert trong Grafana?



---

---

### 🔄 Bài 6: Infrastructure as Code (IaC)
**Độ khó**: ⭐⭐⭐⭐⭐

#### Mục tiêu
- Hiểu Infrastructure as Code (IaC)
- Terraform cho infrastructure provisioning
- Ansible cho configuration management
- GitOps workflow
- Manage infrastructure với code

#### Kiến trúc IaC

```
┌─────────────────────────────────────────────────┐
│         Infrastructure as Code                  │
│                                                 │
│  ┌──────────────────────────────────┐          │
│  │         Git Repository           │          │
│  │  - terraform/                    │          │
│  │  - ansible/                      │          │
│  │  - k8s/                          │          │
│  └──────────┬───────────────────────┘          │
│             │ git push                          │
│             ▼                                   │
│  ┌──────────────────────────────────┐          │
│  │      CI/CD Pipeline              │          │
│  │  - Validate                      │          │
│  │  - Plan                          │          │
│  │  - Apply                         │          │
│  └──────────┬───────────────────────┘          │
│             │                                   │
│             ▼                                   │
│  ┌──────────────────────────────────┐          │
│  │    Terraform (Provision)         │          │
│  │  - Create VMs                    │          │
│  │  - Setup networks                │          │
│  │  - Configure cloud resources     │          │
│  └──────────┬───────────────────────┘          │
│             │                                   │
│             ▼                                   │
│  ┌──────────────────────────────────┐          │
│  │    Ansible (Configure)           │          │
│  │  - Install packages              │          │
│  │  - Configure services            │          │
│  │  - Deploy applications           │          │
│  └──────────────────────────────────┘          │
└─────────────────────────────────────────────────┘
```

#### Phần 1: Terraform Basics

##### 1.1. Cài đặt Terraform

```bash
# macOS
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Verify
terraform version
```

##### 1.2. Terraform Fundamentals

**Tạo file `terraform/main.tf`**:

```hcl
# Provider configuration
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

# Docker network
resource "docker_network" "microservices_net" {
  name = "microservices-network"
}

# Go service container
resource "docker_container" "go_service" {
  name  = "go-service"
  image = docker_image.go_service.image_id

  networks_advanced {
    name = docker_network.microservices_net.name
  }

  ports {
    internal = 8080
    external = 8080
  }

  env = [
    "PORT=8080"
  ]
}

# Go service image
resource "docker_image" "go_service" {
  name = "go-service:2.0"
  build {
    context    = "../go-service"
    dockerfile = "Dockerfile"
  }
}

# Python service container
resource "docker_container" "python_service" {
  name  = "python-service"
  image = docker_image.python_service.image_id

  networks_advanced {
    name = docker_network.microservices_net.name
  }

  ports {
    internal = 5000
    external = 5000
  }

  env = [
    "PORT=5000",
    "GO_SERVICE_URL=http://go-service:8080"
  ]

  depends_on = [docker_container.go_service]
}

# Python service image
resource "docker_image" "python_service" {
  name = "python-service:1.0"
  build {
    context    = "../python-service"
    dockerfile = "Dockerfile"
  }
}

# Output
output "go_service_url" {
  value = "http://localhost:${docker_container.go_service.ports[0].external}"
}

output "python_service_url" {
  value = "http://localhost:${docker_container.python_service.ports[0].external}"
}
```

**Terraform Commands**:

```bash
# Initialize
cd terraform
terraform init

# Validate
terraform validate

# Plan (dry-run)
terraform plan

# Apply
terraform apply

# Show current state
terraform show

# Destroy
terraform destroy
```

##### 1.3. Terraform State

**Tạo file `terraform/backend.tf`**:

```hcl
# Local backend (default)
terraform {
  backend "local" {
    path = "terraform.tfstate"
  }
}

# Remote backend (S3 example)
# terraform {
#   backend "s3" {
#     bucket = "my-terraform-state"
#     key    = "microservices/terraform.tfstate"
#     region = "us-east-1"
#   }
# }
```

**State commands**:

```bash
# List resources
terraform state list

# Show resource
terraform state show docker_container.go_service

# Remove resource from state
terraform state rm docker_container.go_service

# Pull state
terraform state pull

# Push state
terraform state push
```

##### 1.4. Terraform Variables

**Tạo file `terraform/variables.tf`**:

```hcl
variable "go_service_port" {
  description = "External port for Go service"
  type        = number
  default     = 8080
}

variable "python_service_port" {
  description = "External port for Python service"
  type        = number
  default     = 5000
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "development"
}

variable "replicas" {
  description = "Number of replicas"
  type        = number
  default     = 1
}
```

**Tạo file `terraform/terraform.tfvars`**:

```hcl
go_service_port     = 8080
python_service_port = 5000
environment         = "production"
replicas            = 2
```

**Sử dụng variables**:

```hcl
resource "docker_container" "go_service" {
  name  = "go-service-${var.environment}"
  # ...
  
  ports {
    internal = 8080
    external = var.go_service_port
  }
}
```

##### 1.5. Terraform Modules

**Tạo module `terraform/modules/service/main.tf`**:

```hcl
variable "service_name" {
  type = string
}

variable "image_name" {
  type = string
}

variable "port" {
  type = number
}

variable "environment_vars" {
  type    = list(string)
  default = []
}

resource "docker_container" "service" {
  name  = var.service_name
  image = var.image_name

  ports {
    internal = var.port
    external = var.port
  }

  env = var.environment_vars
}

output "container_id" {
  value = docker_container.service.id
}
```

**Sử dụng module**:

```hcl
module "go_service" {
  source = "./modules/service"

  service_name = "go-service"
  image_name   = "go-service:2.0"
  port         = 8080
  environment_vars = [
    "PORT=8080"
  ]
}

module "python_service" {
  source = "./modules/service"

  service_name = "python-service"
  image_name   = "python-service:1.0"
  port         = 5000
  environment_vars = [
    "PORT=5000",
    "GO_SERVICE_URL=http://go-service:8080"
  ]
}
```

#### Phần 2: Ansible Basics

##### 2.1. Cài đặt Ansible

```bash
# macOS
brew install ansible

# Verify
ansible --version
```

##### 2.2. Ansible Inventory

**Tạo file `ansible/inventory.ini`**:

```ini
[webservers]
web1 ansible_host=192.168.1.10 ansible_user=ubuntu
web2 ansible_host=192.168.1.11 ansible_user=ubuntu

[databases]
db1 ansible_host=192.168.1.20 ansible_user=ubuntu

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

**Inventory YAML format** (`ansible/inventory.yml`):

```yaml
all:
  children:
    webservers:
      hosts:
        web1:
          ansible_host: 192.168.1.10
          ansible_user: ubuntu
        web2:
          ansible_host: 192.168.1.11
          ansible_user: ubuntu
    databases:
      hosts:
        db1:
          ansible_host: 192.168.1.20
          ansible_user: ubuntu
  vars:
    ansible_python_interpreter: /usr/bin/python3
```

##### 2.3. Ansible Playbooks

**Tạo file `ansible/setup-microservices.yml`**:

```yaml
---
- name: Setup Microservices Environment
  hosts: webservers
  become: yes
  
  vars:
    go_version: "1.21"
    python_version: "3.11"
    app_dir: "/opt/microservices"
  
  tasks:
    # Update system
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600
    
    # Install Docker
    - name: Install Docker dependencies
      apt:
        name:
          - apt-transport-https
          - ca-certificates
          - curl
          - gnupg
          - lsb-release
        state: present
    
    - name: Add Docker GPG key
      apt_key:
        url: https://download.docker.com/linux/ubuntu/gpg
        state: present
    
    - name: Add Docker repository
      apt_repository:
        repo: "deb [arch=amd64] https://download.docker.com/linux/ubuntu {{ ansible_distribution_release }} stable"
        state: present
    
    - name: Install Docker
      apt:
        name:
          - docker-ce
          - docker-ce-cli
          - containerd.io
        state: present
    
    - name: Start Docker service
      service:
        name: docker
        state: started
        enabled: yes
    
    # Install Docker Compose
    - name: Install Docker Compose
      get_url:
        url: "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-linux-x86_64"
        dest: /usr/local/bin/docker-compose
        mode: '0755'
    
    # Create app directory
    - name: Create application directory
      file:
        path: "{{ app_dir }}"
        state: directory
        mode: '0755'
    
    # Copy application files
    - name: Copy docker-compose.yml
      copy:
        src: ../docker-compose.yml
        dest: "{{ app_dir }}/docker-compose.yml"
        mode: '0644'
    
    # Deploy services
    - name: Pull Docker images
      command: docker-compose pull
      args:
        chdir: "{{ app_dir }}"
    
    - name: Start services
      command: docker-compose up -d
      args:
        chdir: "{{ app_dir }}"
    
    # Configure firewall
    - name: Allow ports
      ufw:
        rule: allow
        port: "{{ item }}"
        proto: tcp
      loop:
        - 8080
        - 5000
```

**Run playbook**:

```bash
# Check syntax
ansible-playbook ansible/setup-microservices.yml --syntax-check

# Dry run
ansible-playbook ansible/setup-microservices.yml --check

# Run
ansible-playbook ansible/setup-microservices.yml

# Run with specific hosts
ansible-playbook ansible/setup-microservices.yml --limit web1

# Run with tags
ansible-playbook ansible/setup-microservices.yml --tags docker
```

##### 2.4. Ansible Roles

**Tạo role structure**:

```bash
ansible-galaxy init roles/microservices
```

**Structure**:

```
roles/microservices/
├── defaults/
│   └── main.yml
├── files/
├── handlers/
│   └── main.yml
├── tasks/
│   └── main.yml
├── templates/
│   └── docker-compose.yml.j2
└── vars/
    └── main.yml
```

**`roles/microservices/tasks/main.yml`**:

```yaml
---
- name: Install Docker
  include_tasks: install-docker.yml

- name: Deploy services
  include_tasks: deploy-services.yml

- name: Configure monitoring
  include_tasks: setup-monitoring.yml
```

**`roles/microservices/templates/docker-compose.yml.j2`**:

```yaml
version: '3.8'

services:
  go-service:
    image: {{ go_service_image }}:{{ go_service_version }}
    ports:
      - "{{ go_service_port }}:8080"
    environment:
      - PORT=8080
    restart: unless-stopped

  python-service:
    image: {{ python_service_image }}:{{ python_service_version }}
    ports:
      - "{{ python_service_port }}:5000"
    environment:
      - PORT=5000
      - GO_SERVICE_URL=http://go-service:8080
    depends_on:
      - go-service
    restart: unless-stopped
```

**Use role in playbook**:

```yaml
---
- name: Deploy Microservices
  hosts: webservers
  become: yes
  
  roles:
    - microservices
```

##### 2.5. Ansible Vault (Secrets)

```bash
# Create encrypted file
ansible-vault create ansible/secrets.yml

# Edit encrypted file
ansible-vault edit ansible/secrets.yml

# Encrypt existing file
ansible-vault encrypt ansible/secrets.yml

# Decrypt file
ansible-vault decrypt ansible/secrets.yml

# View encrypted file
ansible-vault view ansible/secrets.yml

# Run playbook with vault
ansible-playbook playbook.yml --ask-vault-pass

# Use vault password file
ansible-playbook playbook.yml --vault-password-file ~/.vault_pass
```

**`ansible/secrets.yml`**:

```yaml
db_password: "super_secret_password"
api_key: "my_api_key_12345"
```

**Use in playbook**:

```yaml
- name: Configure database
  template:
    src: db_config.j2
    dest: /etc/app/db.conf
  vars:
    password: "{{ db_password }}"
```

#### Phần 3: GitOps Workflow

##### 3.1. GitOps Principles

1. **Declarative**: Describe desired state
2. **Versioned**: Everything in Git
3. **Automated**: Auto-sync from Git
4. **Auditable**: Git history = audit log

##### 3.2. GitOps với ArgoCD

**Install ArgoCD**:

```bash
# Create namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Access ArgoCD UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

**Tạo file `argocd/application.yaml`**:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservices
  namespace: argocd
spec:
  project: default
  
  source:
    repoURL: https://gitlab.com/thanh.lehoang0107-group/devops_exercise.git
    targetRevision: main
    path: k8s
  
  destination:
    server: https://kubernetes.default.svc
    namespace: devops-microservices
  
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

**Deploy application**:

```bash
kubectl apply -f argocd/application.yaml

# Check status
kubectl get applications -n argocd

# Sync manually
argocd app sync microservices
```

##### 3.3. GitOps Workflow

```
1. Developer commits code
   ↓
2. CI builds & tests
   ↓
3. CI updates K8s manifests in Git
   ↓
4. ArgoCD detects changes
   ↓
5. ArgoCD syncs to cluster
   ↓
6. Application deployed
```

**Example CI/CD pipeline** (`.gitlab-ci.yml`):

```yaml
stages:
  - build
  - update-manifests

build:
  stage: build
  script:
    - docker build -t go-service:$CI_COMMIT_SHA ./go-service
    - docker push go-service:$CI_COMMIT_SHA

update-manifests:
  stage: update-manifests
  script:
    - |
      # Update image tag in K8s manifest
      sed -i "s|image: go-service:.*|image: go-service:$CI_COMMIT_SHA|" k8s/go-deployment.yaml
      
      # Commit changes
      git config user.email "ci@example.com"
      git config user.name "CI Bot"
      git add k8s/go-deployment.yaml
      git commit -m "Update go-service to $CI_COMMIT_SHA"
      git push origin main
```

#### Phần 4: Complete IaC Example

**Project structure**:

```
devops_exercise/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── backend.tf
│   └── modules/
│       └── service/
├── ansible/
│   ├── inventory.yml
│   ├── setup-microservices.yml
│   ├── roles/
│   │   └── microservices/
│   └── secrets.yml (encrypted)
├── k8s/
│   ├── namespace.yaml
│   ├── go-deployment.yaml
│   ├── python-deployment.yaml
│   └── ...
├── argocd/
│   └── application.yaml
└── .gitlab-ci.yml
```

**Complete workflow**:

```bash
# 1. Provision infrastructure with Terraform
cd terraform
terraform init
terraform plan
terraform apply

# 2. Configure servers with Ansible
cd ../ansible
ansible-playbook setup-microservices.yml

# 3. Deploy to Kubernetes
cd ../k8s
kubectl apply -f .

# 4. Setup GitOps
cd ../argocd
kubectl apply -f application.yaml

# 5. Verify
kubectl get all -n devops-microservices
```

#### Phần 5: Best Practices

##### Terraform Best Practices

✅ **DO**:
- Use modules for reusability
- Store state remotely (S3, Terraform Cloud)
- Use variables for configuration
- Version your providers
- Use workspaces for environments
- Run `terraform fmt` before commit
- Use `terraform validate`

❌ **DON'T**:
- Don't commit `.tfstate` files
- Don't hardcode secrets
- Don't use `terraform apply` without `plan`
- Don't modify state manually
- Don't use `count` with resources that change

##### Ansible Best Practices

✅ **DO**:
- Use roles for organization
- Use Ansible Vault for secrets
- Use handlers for service restarts
- Use tags for selective runs
- Use `--check` mode first
- Document variables
- Use YAML syntax

❌ **DON'T**:
- Don't commit unencrypted secrets
- Don't use shell commands when modules exist
- Don't ignore idempotency
- Don't hardcode values
- Don't skip error handling

##### GitOps Best Practices

✅ **DO**:
- Keep everything in Git
- Use separate repos for app code and config
- Automate sync
- Use pull requests for changes
- Monitor sync status
- Use RBAC properly

❌ **DON'T**:
- Don't manual kubectl apply
- Don't skip code review
- Don't ignore drift detection
- Don't commit directly to main

#### Phần 6: Advanced Topics

##### 6.1. Terraform Cloud

```hcl
terraform {
  cloud {
    organization = "my-org"
    
    workspaces {
      name = "microservices-prod"
    }
  }
}
```

##### 6.2. Ansible AWX (Ansible Tower)

- Web UI for Ansible
- Job scheduling
- RBAC
- Inventory management
- Credential management

##### 6.3. Multi-Environment Setup

**Terraform workspaces**:

```bash
# Create workspaces
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod

# List workspaces
terraform workspace list

# Switch workspace
terraform workspace select prod

# Use in code
resource "docker_container" "app" {
  name = "app-${terraform.workspace}"
}
```

**Ansible inventory per environment**:

```
ansible/
├── inventories/
│   ├── dev/
│   │   └── hosts.yml
│   ├── staging/
│   │   └── hosts.yml
│   └── prod/
│       └── hosts.yml
```

```bash
ansible-playbook playbook.yml -i inventories/prod/hosts.yml
```

#### Deliverables

- ✅ Terraform managing infrastructure
- ✅ Ansible configuring servers
- ✅ GitOps workflow với ArgoCD
- ✅ Secrets management
- ✅ Multi-environment setup
- ✅ CI/CD integration
- ✅ Complete IaC pipeline

#### Câu hỏi kiểm tra

1. Terraform state là gì và tại sao quan trọng?
2. Ansible playbook khác gì với role?
3. GitOps khác gì với traditional CI/CD?
4. Làm thế nào để manage secrets trong IaC?
5. Khi nào nên dùng Terraform, khi nào dùng Ansible?

---

## 🎓 Kết luận

Chúc mừng! Bạn đã hoàn thành 7 bài học DevOps:

- ✅ **Bài 0**: Setup & GitLab
- ✅ **Bài 1**: CI/CD Pipeline
- ✅ **Bài 2**: Microservices (Python + Go)
- ✅ **Bài 3**: Docker Integration + Volumes
- ✅ **Bài 4**: Kubernetes Basics
- ✅ **Bài 5**: Monitoring & Logging
- ✅ **Bài 6**: Infrastructure as Code
- ✅ **Bài 7**: AWS & Cloud Deployment

---

### 🔄 Bài 7: AWS & Cloud Deployment ☁️
**Độ khó**: ⭐⭐⭐⭐⭐

#### Mục tiêu
- Setup AWS account & CLI
- Deploy microservices lên AWS
- EC2, ECS, EKS
- RDS, S3, CloudWatch
- Production deployment workflow
- Cost optimization

#### Kiến trúc AWS Deployment

```
┌─────────────────────────────────────────────────┐
│              AWS Cloud                          │
│                                                 │
│  ┌──────────────────────────────────┐          │
│  │         VPC (10.0.0.0/16)        │          │
│  │                                  │          │
│  │  ┌────────────────────────────┐  │          │
│  │  │  Public Subnet (10.0.1.0)  │  │          │
│  │  │  - ALB (Load Balancer)     │  │          │
│  │  │  - NAT Gateway             │  │          │
│  │  └────────────────────────────┘  │          │
│  │                                  │          │
│  │  ┌────────────────────────────┐  │          │
│  │  │ Private Subnet (10.0.2.0)  │  │          │
│  │  │  - ECS/EKS Cluster         │  │          │
│  │  │  - Go Service              │  │          │
│  │  │  - Python Service          │  │          │
│  │  └────────────────────────────┘  │          │
│  │                                  │          │
│  │  ┌────────────────────────────┐  │          │
│  │  │  Data Subnet (10.0.3.0)    │  │          │
│  │  │  - RDS (PostgreSQL)        │  │          │
│  │  │  - ElastiCache (Redis)     │  │          │
│  │  └────────────────────────────┘  │          │
│  └──────────────────────────────────┘          │
│                                                 │
│  ┌──────────────────────────────────┐          │
│  │      Additional Services         │          │
│  │  - S3 (Storage)                  │          │
│  │  - CloudWatch (Monitoring)       │          │
│  │  - ECR (Container Registry)      │          │
│  │  - Route53 (DNS)                 │          │
│  │  - IAM (Security)                │          │
│  └──────────────────────────────────┘          │
└─────────────────────────────────────────────────┘
```

#### Phần 1: AWS Setup

##### 1.1. Create AWS Account

1. Go to [aws.amazon.com](https://aws.amazon.com)
2. Click **Create an AWS Account**
3. Follow signup process
4. Verify email and payment method
5. Choose **Free Tier** plan

##### 1.2. Install AWS CLI

```bash
# macOS
brew install awscli

# Verify
aws --version
```

##### 1.3. Configure AWS CLI

```bash
# Configure credentials
aws configure

# Enter:
# AWS Access Key ID: <your-access-key>
# AWS Secret Access Key: <your-secret-key>
# Default region: us-east-1
# Default output format: json

# Test
aws sts get-caller-identity
```

**Create IAM User** (Best practice):

1. Go to **IAM** → **Users** → **Add user**
2. Username: `devops-user`
3. Access type: ✅ Programmatic access
4. Permissions: **AdministratorAccess** (for learning)
5. Download credentials CSV
6. Use these credentials in `aws configure`

##### 1.4. AWS Regions

```bash
# List regions
aws ec2 describe-regions --output table

# Common regions:
# us-east-1 (N. Virginia)
# us-west-2 (Oregon)
# ap-southeast-1 (Singapore)
# eu-west-1 (Ireland)
```

#### Phần 2: EC2 Deployment

##### 2.1. Launch EC2 Instance

**Via Console**:
1. Go to **EC2** → **Launch Instance**
2. Name: `microservices-server`
3. AMI: **Ubuntu Server 22.04 LTS**
4. Instance type: **t2.micro** (Free tier)
5. Key pair: Create new → Download `.pem`
6. Network: Default VPC
7. Security group: Allow SSH (22), HTTP (80), Custom (5000, 8080)
8. Launch instance

**Via CLI**:

```bash
# Create key pair
aws ec2 create-key-pair \
  --key-name microservices-key \
  --query 'KeyMaterial' \
  --output text > microservices-key.pem

chmod 400 microservices-key.pem

# Create security group
aws ec2 create-security-group \
  --group-name microservices-sg \
  --description "Security group for microservices"

# Add rules
aws ec2 authorize-security-group-ingress \
  --group-name microservices-sg \
  --protocol tcp --port 22 --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress \
  --group-name microservices-sg \
  --protocol tcp --port 5000 --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress \
  --group-name microservices-sg \
  --protocol tcp --port 8080 --cidr 0.0.0.0/0

# Launch instance
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t2.micro \
  --key-name microservices-key \
  --security-groups microservices-sg \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=microservices-server}]'
```

##### 2.2. Connect to EC2

```bash
# Get public IP
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=microservices-server" \
  --query 'Reservations[0].Instances[0].PublicIpAddress'

# SSH connect
ssh -i microservices-key.pem ubuntu@<PUBLIC_IP>
```

##### 2.3. Setup EC2 Instance

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Verify
docker --version
docker-compose --version
```

##### 2.4. Deploy Application

```bash
# Clone repository
git clone https://gitlab.com/your-username/devops_exercise.git
cd devops_exercise

# Run with Docker Compose
docker-compose up -d

# Check
docker-compose ps
curl http://localhost:5000/ping
```

#### Phần 3: ECS (Elastic Container Service)

##### 3.1. Create ECR Repository

```bash
# Create repository
aws ecr create-repository --repository-name go-service
aws ecr create-repository --repository-name python-service

# Get login command
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  <account-id>.dkr.ecr.us-east-1.amazonaws.com

# Build and push
docker build -t go-service:latest ./go-service
docker tag go-service:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/go-service:latest
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/go-service:latest
```

##### 3.2. Create ECS Cluster

```bash
# Create cluster
aws ecs create-cluster --cluster-name microservices-cluster

# Or via Terraform
```

**Terraform ECS** (`terraform/ecs.tf`):

```hcl
resource "aws_ecs_cluster" "main" {
  name = "microservices-cluster"
}

resource "aws_ecs_task_definition" "go_service" {
  family                   = "go-service"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "256"
  memory                   = "512"
  
  container_definitions = jsonencode([{
    name  = "go-service"
    image = "${aws_ecr_repository.go_service.repository_url}:latest"
    
    portMappings = [{
      containerPort = 8080
      protocol      = "tcp"
    }]
    
    environment = [{
      name  = "PORT"
      value = "8080"
    }]
    
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = "/ecs/go-service"
        "awslogs-region"        = "us-east-1"
        "awslogs-stream-prefix" = "ecs"
      }
    }
  }])
}

resource "aws_ecs_service" "go_service" {
  name            = "go-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.go_service.arn
  desired_count   = 2
  launch_type     = "FARGATE"
  
  network_configuration {
    subnets         = aws_subnet.private[*].id
    security_groups = [aws_security_group.ecs_tasks.id]
  }
  
  load_balancer {
    target_group_arn = aws_lb_target_group.go_service.arn
    container_name   = "go-service"
    container_port   = 8080
  }
}
```

#### Phần 4: EKS (Elastic Kubernetes Service)

##### 4.1. Install eksctl

```bash
# macOS
brew tap weaveworks/tap
brew install weaveworks/tap/eksctl

# Verify
eksctl version
```

##### 4.2. Create EKS Cluster

```bash
# Create cluster (takes ~15 minutes)
eksctl create cluster \
  --name microservices-cluster \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 3 \
  --managed

# Update kubeconfig
aws eks update-kubeconfig \
  --region us-east-1 \
  --name microservices-cluster

# Verify
kubectl get nodes
```

##### 4.3. Deploy to EKS

```bash
# Deploy application
kubectl apply -f k8s/

# Check
kubectl get all -n devops-microservices

# Get LoadBalancer URL
kubectl get svc python-service -n devops-microservices
```

##### 4.4. EKS with Terraform

**Terraform EKS** (`terraform/eks.tf`):

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 19.0"
  
  cluster_name    = "microservices-cluster"
  cluster_version = "1.27"
  
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets
  
  eks_managed_node_groups = {
    general = {
      desired_size = 2
      min_size     = 1
      max_size     = 3
      
      instance_types = ["t3.medium"]
    }
  }
}
```

#### Phần 5: RDS (Database)

##### 5.1. Create RDS Instance

```bash
# Create DB subnet group
aws rds create-db-subnet-group \
  --db-subnet-group-name microservices-db-subnet \
  --db-subnet-group-description "Subnet group for microservices DB" \
  --subnet-ids subnet-xxx subnet-yyy

# Create RDS instance
aws rds create-db-instance \
  --db-instance-identifier microservices-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username admin \
  --master-user-password YourPassword123 \
  --allocated-storage 20 \
  --db-subnet-group-name microservices-db-subnet \
  --vpc-security-group-ids sg-xxx
```

##### 5.2. RDS with Terraform

```hcl
resource "aws_db_instance" "main" {
  identifier = "microservices-db"
  
  engine         = "postgres"
  engine_version = "15.3"
  instance_class = "db.t3.micro"
  
  allocated_storage = 20
  storage_type      = "gp3"
  
  db_name  = "microservices"
  username = "admin"
  password = var.db_password  # Use secrets!
  
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]
  
  backup_retention_period = 7
  skip_final_snapshot     = true
  
  tags = {
    Name = "microservices-db"
  }
}
```

##### 5.3. Connect to RDS

```bash
# Get endpoint
aws rds describe-db-instances \
  --db-instance-identifier microservices-db \
  --query 'DBInstances[0].Endpoint.Address'

# Connect
psql -h <endpoint> -U admin -d microservices
```

#### Phần 6: S3 (Storage)

##### 6.1. Create S3 Bucket

```bash
# Create bucket
aws s3 mb s3://microservices-data-bucket

# Upload file
aws s3 cp file.txt s3://microservices-data-bucket/

# List files
aws s3 ls s3://microservices-data-bucket/

# Download file
aws s3 cp s3://microservices-data-bucket/file.txt ./
```

##### 6.2. S3 with Terraform

```hcl
resource "aws_s3_bucket" "data" {
  bucket = "microservices-data-bucket"
  
  tags = {
    Name = "Microservices Data"
  }
}

resource "aws_s3_bucket_versioning" "data" {
  bucket = aws_s3_bucket.data.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}
```

#### Phần 7: CloudWatch (Monitoring)

##### 7.1. CloudWatch Logs

```bash
# Create log group
aws logs create-log-group --log-group-name /aws/ecs/microservices

# View logs
aws logs tail /aws/ecs/microservices --follow
```

##### 7.2. CloudWatch Metrics

```bash
# Get CPU utilization
aws cloudwatch get-metric-statistics \
  --namespace AWS/ECS \
  --metric-name CPUUtilization \
  --dimensions Name=ServiceName,Value=go-service \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-02T00:00:00Z \
  --period 3600 \
  --statistics Average
```

##### 7.3. CloudWatch Alarms

```hcl
resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "high-cpu-utilization"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "CPUUtilization"
  namespace           = "AWS/ECS"
  period              = "300"
  statistic           = "Average"
  threshold           = "80"
  
  dimensions = {
    ServiceName = aws_ecs_service.go_service.name
  }
  
  alarm_actions = [aws_sns_topic.alerts.arn]
}
```

#### Phần 8: Complete Production Setup

##### 8.1. VPC Architecture

**Terraform VPC** (`terraform/vpc.tf`):

```hcl
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  
  name = "microservices-vpc"
  cidr = "10.0.0.0/16"
  
  azs             = ["us-east-1a", "us-east-1b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]
  
  enable_nat_gateway = true
  enable_vpn_gateway = false
  
  tags = {
    Environment = "production"
  }
}
```

##### 8.2. Application Load Balancer

```hcl
resource "aws_lb" "main" {
  name               = "microservices-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = module.vpc.public_subnets
}

resource "aws_lb_target_group" "python_service" {
  name     = "python-service-tg"
  port     = 5000
  protocol = "HTTP"
  vpc_id   = module.vpc.vpc_id
  
  health_check {
    path                = "/ping"
    healthy_threshold   = 2
    unhealthy_threshold = 10
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"
  
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.python_service.arn
  }
}
```

##### 8.3. Auto Scaling

```hcl
resource "aws_appautoscaling_target" "ecs_target" {
  max_capacity       = 10
  min_capacity       = 2
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.go_service.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "ecs_policy" {
  name               = "scale-up"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.ecs_target.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs_target.scalable_dimension
  service_namespace  = aws_appautoscaling_target.ecs_target.service_namespace
  
  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
    target_value = 70.0
  }
}
```

#### Phần 9: CI/CD with AWS

##### 9.1. GitLab CI/CD to AWS

**`.gitlab-ci.yml`**:

```yaml
stages:
  - build
  - push
  - deploy

variables:
  AWS_REGION: us-east-1
  ECR_REGISTRY: <account-id>.dkr.ecr.us-east-1.amazonaws.com

build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t go-service:$CI_COMMIT_SHA ./go-service
    - docker build -t python-service:$CI_COMMIT_SHA ./python-service

push-to-ecr:
  stage: push
  image: docker:latest
  services:
    - docker:dind
  before_script:
    - apk add --no-cache aws-cli
    - aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
  script:
    - docker tag go-service:$CI_COMMIT_SHA $ECR_REGISTRY/go-service:$CI_COMMIT_SHA
    - docker tag go-service:$CI_COMMIT_SHA $ECR_REGISTRY/go-service:latest
    - docker push $ECR_REGISTRY/go-service:$CI_COMMIT_SHA
    - docker push $ECR_REGISTRY/go-service:latest

deploy-to-ecs:
  stage: deploy
  image: amazon/aws-cli
  script:
    - aws ecs update-service --cluster microservices-cluster --service go-service --force-new-deployment
  only:
    - main
```

##### 9.2. GitHub Actions to AWS

**`.github/workflows/deploy.yml`**:

```yaml
name: Deploy to AWS

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Login to ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
      
      - name: Build and push
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        run: |
          docker build -t $ECR_REGISTRY/go-service:latest ./go-service
          docker push $ECR_REGISTRY/go-service:latest
      
      - name: Deploy to ECS
        run: |
          aws ecs update-service --cluster microservices-cluster --service go-service --force-new-deployment
```

#### Phần 10: Cost Optimization

##### 10.1. Free Tier Resources

- **EC2**: 750 hours/month t2.micro
- **RDS**: 750 hours/month db.t2.micro
- **S3**: 5GB storage
- **CloudWatch**: 10 custom metrics
- **Data Transfer**: 15GB out

##### 10.2. Cost Saving Tips

✅ **DO**:
- Use Reserved Instances for long-term
- Stop EC2 instances when not in use
- Use S3 lifecycle policies
- Enable auto-scaling
- Use Spot Instances for non-critical workloads
- Monitor costs with AWS Cost Explorer

❌ **DON'T**:
- Leave resources running 24/7
- Use large instance types unnecessarily
- Ignore unused resources
- Skip cost alerts

##### 10.3. Cost Monitoring

```bash
# Get cost and usage
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity MONTHLY \
  --metrics BlendedCost
```

**Set up billing alerts**:
1. Go to **Billing** → **Budgets**
2. Create budget
3. Set amount (e.g., $10/month)
4. Add email notification

#### Deliverables

- ✅ AWS account setup
- ✅ EC2 instance running
- ✅ ECS/EKS cluster deployed
- ✅ RDS database configured
- ✅ S3 bucket created
- ✅ CloudWatch monitoring
- ✅ Load balancer configured
- ✅ Auto-scaling enabled
- ✅ CI/CD to AWS working

#### Câu hỏi kiểm tra

1. EC2, ECS, và EKS khác nhau như thế nào?
2. Khi nào nên dùng RDS vs DynamoDB?
3. S3 storage classes khác nhau gì?
4. Làm thế nào để optimize AWS costs?
5. VPC, subnet, security group là gì?

---

### 🚀 Next Steps

1. **Practice**: Deploy microservices lên AWS
2. **Expand**: Thêm CI/CD automation
3. **Production**: Multi-region deployment
4. **Advanced**: 
   - Service Mesh (AWS App Mesh)
   - Serverless (Lambda, Fargate)
   - Multi-cloud (AWS + GCP + Azure)
   - Security (WAF, GuardDuty, Security Hub)

### 📚 Tài liệu tham khảo thêm

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

---

**Chúc bạn thành công trên con đường DevOps! 🚀**

