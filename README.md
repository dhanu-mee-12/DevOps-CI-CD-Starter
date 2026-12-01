# DevOps CI/CD Starter

A small production-style Node.js API demonstrating the complete DevOps workflow:

> **GitHub → Build → Test → Docker → Deploy → Monitor**

## Learning goals

- Understand DevOps culture and shared ownership.
- Use Git branches, pull requests, reviews, and protected branches.
- Automate linting, testing, building, and Docker image publishing with GitHub Actions.
- Deploy a versioned container image to a Linux host.
- Manage environment configuration and secrets safely.
- Monitor application health and inspect structured logs.

## Repository structure

```text
.
├── .github/workflows/
│   ├── ci.yml              # Pull-request and main-branch validation
│   ├── docker-publish.yml  # Build and publish image to GHCR
│   └── deploy.yml          # Deploy a selected image to a server
├── docs/
│   └── architecture.md
├── src/server.js
├── test/server.test.js
├── Dockerfile
├── docker-compose.yml
├── package.json
└── .env.example
```

## Run locally

Requirements: Node.js 20+ and npm.

```bash
npm ci
npm test
npm start
```

The API runs on `http://localhost:3000`.

```bash
curl http://localhost:3000/health
curl http://localhost:3000/
```

## Run with Docker

```bash
docker compose up --build
```

Then open `http://localhost:3000/health`.

## GitHub workflow

1. Create a feature branch:

   ```bash
   git switch -c feature/my-change
   ```

2. Make changes and run checks locally:

   ```bash
   npm test
   npm run lint
   ```

3. Push the branch and open a pull request.
4. GitHub Actions runs tests and the build.
5. Review and merge into `main`.
6. The Docker workflow publishes an image tagged with the commit SHA.
7. The deployment workflow can deploy that immutable image to development or production.

Protect `main` in **Settings → Branches → Branch protection rules**. Require pull requests, code review, and successful `CI` checks.

## GitHub Container Registry

The `docker-publish.yml` workflow publishes to:

```text
ghcr.io/<owner>/<repository>:<commit-sha>
ghcr.io/<owner>/<repository>:latest
```

The commit SHA tag makes every deployment traceable to a specific source revision.

## Deployment secrets

For the SSH deployment workflow, configure these GitHub repository or environment secrets:

- `SERVER_HOST`
- `SERVER_USER`
- `SERVER_SSH_KEY`
- `GHCR_TOKEN` (a GitHub token with permission to read packages)
- `APP_PORT` (optional; defaults to `80`)

The target server must have Docker installed and permission to pull the image. Configure a GitHub Environment named `development` or `production` and put environment-specific secrets there. Production should require an approval.

## Monitoring

The application provides:

- `GET /health` for deployment and uptime checks.
- JSON logs with timestamp, level, event, and metadata.
- Graceful shutdown handling for container orchestration.

Useful commands:

```bash
docker ps
docker logs --follow devops-cicd-starter
docker stats devops-cicd-starter
curl --fail http://localhost:3000/health
```

Do not log passwords, tokens, private keys, or sensitive personal data.

## CI/CD stages

```text
Pull request
  └─ checkout → npm ci → lint → test → build

Merge to main
  └─ CI → Docker build → push to GHCR → deploy → health check
```

## License

MIT
