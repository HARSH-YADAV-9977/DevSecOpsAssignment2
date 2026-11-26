# Assignment 2: Dockerize a Small App with a Basic CI Check

## Files

- `app.py`: Flask web application exposing `/` and `/health` on port `5000`.
- `requirements.txt`: Python dependencies (`flask`).
- `Dockerfile`: Containerizes the Flask app using `python:3.12-slim` and runs as a non-root user (`appuser`).
- `.dockerignore`: Excludes unnecessary files from the Docker build context.
- `.github/workflows/build.yml`: GitHub Actions workflow that builds the Docker image on every push, runs the container, and verifies `/health`.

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

The GitHub Actions workflow in `.github/workflows/build.yml` runs on every `push` to any branch and:

1. Builds the Docker image:
   ```bash
   docker build -t devops-flask-app:${{ github.sha }} .
   ```
2. Runs the container and verifies `http://localhost:5000/health` responds successfully.

## Task 4: Find and Fix the Bugs

Teammate's broken `Dockerfile` and run command:

```dockerfile
FORM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirement.txt
CMD ["python", "app.py"]
```

```bash
docker run -p 5000:8080 myapp
```

### Problems and Fixes

1. **`FORM python:3.12-slim` (Invalid Dockerfile instruction)**
   - **Problem:** `FORM` is a typo; Docker does not recognize it and fails to build (`unknown instruction: FORM`).
   - **Fix:** Change `FORM` to `FROM`:
     ```dockerfile
     FROM python:3.12-slim
     ```

2. **`RUN pip install -r requirement.txt` (Wrong filename)**
   - **Problem:** `requirement.txt` is singular, whereas the project file is `requirements.txt` (plural). `pip` fails with `No such file or directory`.
   - **Fix:** Use the correct filename `requirements.txt`:
     ```dockerfile
     RUN pip install --no-cache-dir -r requirements.txt
     ```

3. **`docker run -p 5000:8080 myapp` (Container port mismatch)**
   - **Problem:** `app.py` listens on port `5000` (`app.run(host="0.0.0.0", port=5000)`), not `8080`. Forwarding host port `5000` to container port `8080` sends traffic to a port where nothing is listening, so the app cannot be reached.
   - **Fix:** Map host port `5000` to container port `5000` (and document `EXPOSE 5000` in the `Dockerfile`):
     ```bash
     docker run -p 5000:5000 myapp
     ```

## Pushing to GitHub

This folder is initialized as a Git repository. To push to a public GitHub repository:

```bash
git remote add origin https://github.com/<your-username>/<your-repo>.git
git branch -M main
git push -u origin main
```
