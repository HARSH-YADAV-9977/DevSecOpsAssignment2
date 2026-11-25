# Assignment 2: Dockerize a Small App with a Basic CI Check

## Files

- `app.py`: Flask web application exposing `/` and `/health` on port `5000`.
- `requirements.txt`: Python dependencies (`flask`).
- `Dockerfile`: Containerizes the Flask app using `python:3.11-slim`.
- `.dockerignore`: Excludes unnecessary files from the Docker build context.
- `.github/workflows/build.yml`: GitHub Actions workflow that builds the Docker image on every push.

## Running with Docker

Build the Docker image:

```bash
docker build -t devops-flask-app .
```

Run the container, mapping port `5000` on the host to port `5000` in the container:

```bash
docker run -d -p 5000:5000 --name flask-app devops-flask-app
```

Verify the health endpoint:

```bash
curl http://localhost:5000/health
```

Expected output (verified locally against `app.py`):

```json
{"status":"ok"}
```

Root endpoint check (`curl http://localhost:5000/`):

```text
Hello from DevOps!
```

## CI Workflow

The GitHub Actions workflow in `.github/workflows/build.yml` runs on every `push` to any branch and executes:

```bash
docker build -t devops-flask-app:${{ github.sha }} .
```

## Task 4: Find and Fix the Bugs

> **Note:** In the provided assignment PDF, the teammate's broken code/Dockerfile snippet for Task 4 was omitted.

Common reasons a Dockerized Flask app cannot be reached (and their fixes) include:

1. **Flask bound to `127.0.0.1` instead of `0.0.0.0`**: Inside a container, `127.0.0.1` only listens on the container's loopback interface, making it unreachable from the host. **Fix:** `app.run(host="0.0.0.0", port=5000)`.
2. **Missing port publishing (`-p 5000:5000`)**: Running `docker run` without `-p` does not forward host traffic to the container. **Fix:** `docker run -p 5000:5000 ...`.
3. **Port mismatch between `app.py`, `EXPOSE`, and `-p`**: E.g., Flask listening on `5000` while `-p 8000:8000` is used. **Fix:** Ensure the container port in `-p <host>:<container>` matches Flask's port (`5000`).

## Pushing to GitHub

This folder is initialized as a Git repository. To push to a public GitHub repository:

```bash
git remote add origin https://github.com/<your-username>/<your-repo>.git
git branch -M main
git push -u origin main
```
