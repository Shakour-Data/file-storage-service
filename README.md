# file-storage-service

## 📋 Description
File storage and management service

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Poetry 1.7+
- Docker & Docker Compose

### Installation

```bash
# 1. Clone repository
git clone https://github.com/gravity/file-storage-service.git
cd file-storage-service

# 2. Create virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux/Mac
source .venv/bin/activate

# 3. Install dependencies
poetry install

# 4. Start infrastructure
docker-compose up -d

# 5. Run migrations (if applicable)
poetry run alembic upgrade head

# 6. Start service
poetry run uvicorn app.main:create_app --factory --reload --port 8004
```

## 📚 API Documentation
Once running, access:
- Swagger UI: http://localhost:8004/docs
- ReDoc: http://localhost:8004/redoc

## 🧪 Testing

```bash
# Run all tests
poetry run pytest

# Run with coverage
poetry run pytest --cov=app --cov-report=html
```

## 🐳 Docker

```bash
# Build image
docker build -t file-storage-service:latest .

# Run container
docker-compose up -d
```

## 📊 Service Information
- **Port:** 8004
- **Database:** file_storage_db
- **Language:** Python 3.11+
- **Framework:** FastAPI

## 📝 License
MIT License
