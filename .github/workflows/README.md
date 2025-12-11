# 🚀 CI/CD Workflows Documentation

This directory contains GitHub Actions workflows for automated CI/CD pipelines.

## 📋 Available Workflows

### 1. **CI Pipeline** (`ci.yml`)

**Trigger**: Push to `main`/`develop`, Pull Requests, Manual

**Jobs**:

- ✅ **Code Quality**: Prettier formatting & ESLint checks
- 🏗️ **Build**: Compile TypeScript and build application
- 🧪 **Tests**: Run unit tests with coverage on Node 18 & 20
- 🔍 **E2E Tests**: Integration tests with MySQL and Redis
- 🔒 **Security Audit**: npm audit for vulnerabilities

**Duration**: ~5-8 minutes

---

### 2. **Docker Build & Push** (`docker-build.yml`)

**Trigger**: Push to `main`, Version tags, Manual

**Features**:

- 🐳 Builds Docker image using `Dockerfile.agent-worker`
- 📦 Pushes to GitHub Container Registry (ghcr.io)
- 🏷️ Tags: branch name, semver, commit SHA, latest
- 🔍 Vulnerability scanning with Trivy
- 💾 Layer caching for faster builds
- 🌍 Multi-platform builds (amd64, arm64)

**Duration**: ~8-12 minutes

---

### 3. **Deploy** (`deploy.yml`)

**Trigger**: After successful CI & Docker workflows, Manual

**Deployment Options**:

- ☁️ **AWS**: EC2, ECS, Elastic Beanstalk
- 🔧 **SSH**: VPS or dedicated servers
- ☸️ **Kubernetes**: K8s cluster deployments
- 🟣 **Heroku**: Platform-as-a-Service
- 🌊 **DigitalOcean**: App Platform

**Environments**: `staging`, `production`

**Features**:

- 🗄️ Database migrations
- 🏥 Health checks
- 📢 Deployment notifications

**Duration**: ~3-5 minutes

---

### 4. **Pull Request Checks** (`pr-check.yml`)

**Trigger**: PR opened, synchronized, reopened

**Features**:

- 📊 PR statistics and information
- 🤖 Automated code review
- 🏷️ Auto-labeling by PR size
- 💬 Automated PR comments
- 📏 Lines changed analysis

**Duration**: ~2-4 minutes

---

### 5. **Scheduled Health Checks** (`cron-health-check.yml`)

**Trigger**: Hourly cron job, Manual

**Features**:

- 🏥 Production endpoint monitoring
- 🗄️ Database backup verification
- 🚨 Failure notifications

**Duration**: ~1 minute

---

## 🔧 Setup Instructions

### 1. **Configure GitHub Secrets**

Go to: `Settings` → `Secrets and variables` → `Actions` → `New repository secret`

#### Required Secrets:

**For Docker Registry:**

- `GITHUB_TOKEN` (automatically provided)

**For Deployment (choose based on your platform):**

**AWS:**

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`

**SSH Deployment:**

- `SSH_HOST`
- `SSH_USERNAME`
- `SSH_PRIVATE_KEY`
- `SSH_PORT` (optional, default: 22)

**Heroku:**

- `HEROKU_API_KEY`
- `HEROKU_APP_NAME`
- `HEROKU_EMAIL`

**DigitalOcean:**

- `DO_TOKEN`
- `DO_APP_NAME`

**Application Secrets:**

- `DATABASE_URL`
- `JWT_SECRET`
- `OPENAI_API_KEY` (if used)
- `AWS_S3_BUCKET` (if used)
- Any other API keys your app needs

**Optional:**

- `CODECOV_TOKEN` (for code coverage reports)
- `SLACK_WEBHOOK_URL` (for notifications)

---

### 2. **Configure GitHub Variables**

Go to: `Settings` → `Secrets and variables` → `Actions` → `Variables` tab

**Required Variables:**

- `DEPLOY_PLATFORM`: `aws` | `ssh` | `kubernetes` | `heroku` | `digitalocean`
- `PRODUCTION_URL`: Your production app URL (e.g., https://api.taskhive.com)
- `APP_URL`: Staging or production URL for health checks

---

### 3. **Enable GitHub Actions**

1. Go to `Settings` → `Actions` → `General`
2. Under "Actions permissions", select "Allow all actions and reusable workflows"
3. Under "Workflow permissions", select "Read and write permissions"
4. Check "Allow GitHub Actions to create and approve pull requests"

---

### 4. **Configure Dependabot**

Dependabot is configured in `.github/dependabot.yml` and will:

- Check for npm dependency updates weekly
- Check for GitHub Actions updates weekly
- Check for Docker base image updates weekly
- Create PRs automatically with security updates

To enable:

1. Go to `Settings` → `Security` → `Code security and analysis`
2. Enable "Dependabot alerts"
3. Enable "Dependabot security updates"

---

## 🎯 Workflow Badges

Add these to your README.md:

```markdown
[![CI Pipeline](https://github.com/YOUR_USERNAME/TaskHive-Backend/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR_USERNAME/TaskHive-Backend/actions/workflows/ci.yml)
[![Docker Build](https://github.com/YOUR_USERNAME/TaskHive-Backend/actions/workflows/docker-build.yml/badge.svg)](https://github.com/YOUR_USERNAME/TaskHive-Backend/actions/workflows/docker-build.yml)
[![Deploy](https://github.com/YOUR_USERNAME/TaskHive-Backend/actions/workflows/deploy.yml/badge.svg)](https://github.com/YOUR_USERNAME/TaskHive-Backend/actions/workflows/deploy.yml)
```

---

## 🐛 Troubleshooting

### Tests Failing

- Check if all environment variables are set
- Verify database services are running
- Check test timeout settings

### Docker Build Failing

- Verify Dockerfile path is correct
- Check if all dependencies are in package.json
- Verify build context

### Deployment Failing

- Check if secrets are configured correctly
- Verify server accessibility
- Check deployment platform credentials
- Review health check endpoint

### E2E Tests Timing Out

- Increase timeout in jest config
- Check if database services started properly
- Verify network connectivity

---

## 📚 Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [NestJS Deployment Guide](https://docs.nestjs.com/deployment)

---

## 🤝 Contributing

When modifying workflows:

1. Test changes in a feature branch first
2. Use `workflow_dispatch` for manual testing
3. Document any new secrets or variables needed
4. Update this README with changes

---

## 📞 Support

If you encounter issues with CI/CD pipelines:

1. Check workflow run logs in the "Actions" tab
2. Review secrets and variables configuration
3. Open an issue with the `ci/cd` label
