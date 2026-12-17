# Deployment & Testing Guide

## 1. Local Development

```bash
# Backend
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Frontend
cd frontend
npm install
npm run dev
```

## 2. Docker Compose (PostgreSQL + FastAPI + Nginx)

```bash
cp .env.example .env
docker compose up --build
```

## 3. Automated Testing

```bash
# Backend & AI Engine Tests (Pytest)
python -m pytest tests/backend -v

# Frontend Unit Tests (Vitest)
cd frontend && npm test

# Frontend TypeScript + Production Build
cd frontend && npm run build
```

## 4. Pushing This Wiki to GitHub

```bash
cd wiki
git status
git add .
git commit -m "Add complete StrapCheck AI Wiki, 22 visual plates, charts, datasets & research paper"
git push origin master
```
