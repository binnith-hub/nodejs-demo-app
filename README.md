# nodejs-demo-app
# nodejs-demo-app

A small Node.js (Express) app with a CI/CD pipeline built on GitHub Actions. Every push to `main` runs the tests, builds a Docker image and pushes it to Docker Hub.

This is my submission for Task 1 of the DevOps Internship (Elevate Labs).

## What the pipeline does

The workflow is defined in `.github/workflows/main.yml` and runs on every push to `main`.

1. **test** job
   - checks out the code
   - sets up Node.js 24 (with npm cache)
   - installs dependencies with `npm ci`
   - runs the Jest tests with `npm test`
2. **build-and-push** job (runs only if `test` passes, using `needs: test`)
   - logs in to Docker Hub using repository secrets
   - builds the image from the `Dockerfile` with Docker Buildx
   - pushes it to Docker Hub with two tags: `latest` and the commit SHA

If the tests fail, the image is never built or pushed.

## Tech stack

- Node.js 24, Express
- Jest and Supertest for tests
- Docker (`node:24-alpine` base image)
- GitHub Actions
- Docker Hub

## Project structure

```
.github/workflows/main.yml   CI/CD pipeline
src/app.js                   Express app (routes)
src/server.js                Starts the server
test/app.test.js             Tests for the routes
Dockerfile                   Image definition
.dockerignore                Files excluded from the image
screenshots/                 Proof of a successful run
```

`app.js` and `server.js` are kept separate so the tests can import the app without opening a port.

## Endpoints

| Route | Response |
|---|---|
| `GET /` | Greeting message |
| `GET /health` | `{"status":"ok"}` |

## Run locally

```bash
npm install
npm test
npm start
```

The app runs on http://localhost:3000 (set the `PORT` environment variable to change it).

## Run with Docker

The image is published on Docker Hub:

```bash
docker pull binnithreddypeddi/nodejs-demo-app:latest
docker run -p 3000:3000 binnithreddypeddi/nodejs-demo-app:latest
```

## Secrets used

Credentials are not stored in the repo. They are added under **Settings > Secrets and variables > Actions**:

- `DOCKERHUB_USERNAME`: my Docker Hub username
- `DOCKERHUB_TOKEN`: a Docker Hub access token with Read & Write permission

## Screenshots

**Pipeline run (test and build-and-push both passed)**

**Pipeline run (test and build-and-push both passed)**

![Actions success 1](screenshots/01a-actions-success.png)

![Actions success 2](screenshots/01b-actions-success.png)

**Docker build and push step**

![Docker push log](screenshots/02-docker-push-log.png)

**Image on Docker Hub**

![Docker Hub tags](screenshots/03-dockerhub-tags.png)

## Notes

- The Dockerfile copies `package*.json` first and installs dependencies before copying the source, so Docker can reuse the cached layer when only the code changes.
- `npm ci --omit=dev` keeps Jest and Supertest out of the final image.
- The container runs as the non-root `node` user.
- Tagging with the commit SHA makes it easy to trace an image back to the code that produced it.![alt text](image.png)