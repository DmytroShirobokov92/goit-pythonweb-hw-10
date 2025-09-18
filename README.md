# 📘 Project Guide

Welcome! This guide provides step-by-step instructions for building, running, and working with the project.

---

## 🚀 Build and Run Docker
To build the containers and start them in the background:
```bash
docker compose up --build -d
```
# Alternative (without -d, to see logs in real time):
```bash
docker compose up --build
```
## 🛠 Database Migrations with Alembic

# Enter the running container:

```bash
docker compose exec web bash
```
#Create a new migration:

```bash
poetry run alembic revision --autogenerate -m "Create contacts table"
```
#Apply the migration:

```bash
poetry run alembic upgrade head
```

## 📑 Swagger Documentation

# Once the server is running, open in your browser:
# 👉 http://localhost:8000/docs

## ⚡ Redis

# Start Redis:

```bash
docker compose up --build -d
```

# Check container status:

```bash
docker compose ps
```

## 🎨 Code Formatting (Black)

# Format the codebase with Black:

```bash
poetry run black .
```