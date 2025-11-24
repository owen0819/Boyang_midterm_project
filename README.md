# Boyang Midterm Docker Project

This project runs a simple Flask backend and an Nginx frontend using Docker Compose.

## Project Structure

- `backend/`
  - `app.py` – Flask application
  - `Dockerfile` – Backend image build
  - `requirements.txt` – Python dependencies
- `frontend/`
  - `index.html` – Static HTML page
  - `nginx.conf` – Nginx config (static + reverse proxy)
- `docker-compose.yml` – Defines backend + frontend services

## How to Run

```bash
docker compose up --build
