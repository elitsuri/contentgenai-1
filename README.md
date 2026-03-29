# ContentGenAI

> AI content generation platform for blogs, social media, and ads

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Python, TensorFlow, FastAPI, PostgreSQL

## 🏗️ Architecture
Backend service with Python, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/contentgenai
cd contentgenai

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
