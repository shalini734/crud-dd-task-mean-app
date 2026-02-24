# CRUD DD Task - MEAN App

This repository contains a MEAN stack example (Angular frontend, Express/Node backend, MongoDB) and containerization artifacts to build and run the application with Docker Compose.

Files added in this commit:
- `backend/Dockerfile` - Node production container for the API
- `frontend/Dockerfile` - Multi-stage build; serves Angular production build with Nginx
- `nginx/proxy.conf` - Nginx reverse-proxy config routing `/api` to the backend
- `docker-compose.yml` - Compose manifest to run `mongo`, `backend`, `frontend`, and `nginx`

Quick start (on a Linux host with Docker and Docker Compose v2):

```bash
# from repo root (where docker-compose.yml lives)
docker compose build
docker compose up -d

# show services
docker compose ps
```

Access the app in a browser at `http://<VM_PUBLIC_IP>/`.

Notes:
- The backend reads MongoDB connection from the `MONGO_URI` environment variable (defaults to `mongodb://mongo:27017/dd_db`).
- The frontend was adjusted to use relative API paths (`/api/...`) so the nginx proxy can route requests to the backend.
- If building the frontend fails due to memory or build tools, change the build image to `node:18-bullseye` in `frontend/Dockerfile`.

Next steps (CI/CD): add GitHub Actions or Jenkins pipeline to build images and deploy to the VM.
