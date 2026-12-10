# System Monitor

React displays CPU, memory, and disk metrics from a Flask API. Metrics are fetched when the page loads. Values reflect the container's view of system resources.

## Docker setup

Install Docker with the Compose plugin, then run from the repository root.

```bash
docker compose up -d --build
docker compose ps
curl -f http://localhost:3000/
curl -f http://localhost:3000/api/stats
```

Open http://localhost:3000 in a browser. Nginx serves the React production build, falls back to index.html for SPA routes, and forwards /api/ requests to backend:5000 with the original path preserved. The backend is reachable on the Compose network through Nginx.

```bash
docker compose logs frontend backend
docker compose down
```

## Docker files

- `docker/backend.Dockerfile` installs Python dependencies in a build stage and copies them into the runtime stage.
- `docker/frontend.Dockerfile` builds React with Node and copies the build output into Nginx. Its build context is the repository root so it can include the Nginx config.
- `docker/nginx.conf` configures static serving and API proxying.
- `docker-compose.yml` builds and connects both services, mapping host port 3000 to Nginx port 80.

## GitHub Actions

Both workflows run on pushes to main and all pull requests. Each uses Docker Buildx and builds images with pushing disabled.

- `.github/workflows/docker-ci-nomatrix.yml` uses separate backend and frontend jobs.
- `.github/workflows/docker-ci-matrix.yml` uses one job with a matrix containing both services and their build contexts.

Fork this repository into your GitHub account and push these changes to main. Open the fork's Actions tab and verify both workflows succeed. Share the fork URL and links to the successful runs for the workshop submission.

## Local development

Start the backend in a Python virtual environment.

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

In another terminal, start React with the backend URL.

```bash
cd frontend
npm install
REACT_APP_API_URL=http://localhost:5000 npm start
```

The API endpoint is `GET /api/stats`. A production frontend build uses `npm run build` and writes to `frontend/build/`.
