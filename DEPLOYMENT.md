# Deployment Guide

This document describes the automated deployment process for the pi-mono monorepo.

## Overview

The repository uses GitHub Actions for fully automated deployment when version tags are pushed. The deployment process handles:

- **NPM Publishing:** All workspace packages published to npm registry
- **Binary Builds:** Cross-platform binaries for pi-coding-agent (macOS, Linux, Windows)
- **GitHub Releases:** Automatic release creation with binaries and changelog

## Automated Deployment

### Option 1: Automatic Deployment on Tag Push (Recommended)

When you push a version tag, GitHub Actions automatically deploys everything:

```bash
# Use the release script (recommended)
npm run release:patch   # 0.30.2 → 0.30.3
npm run release:minor   # 0.30.2 → 0.31.0
npm run release:major   # 0.30.2 → 1.0.0
```

The `release.mjs` script handles:
1. Version bumping across all packages
2. Changelog updates
3. Git commit and tag creation
4. NPM publishing
5. Git push (triggers GitHub Actions for binary builds)

**What happens automatically:**

```mermaid
graph LR
    A[Tag Push] --> B[deploy-on-tag.yml]
    B --> C[publish.yml]
    B --> D[build-binaries.yml]
    C --> E[NPM Registry]
    D --> F[GitHub Release]
```

**Workflow triggered:** `.github/workflows/deploy-on-tag.yml`

This workflow:
- Extracts version from tag
- Runs `publish.yml` to publish to NPM
- Runs `build-binaries.yml` to create GitHub release
- Provides deployment summary

### Option 2: Manual Deployment via GitHub UI

For manual control or re-publishing:

1. Go to **Actions** → **Deploy Release**
2. Click **Run workflow**
3. Enter version (e.g., `0.30.3`)
4. Optionally skip NPM or binaries
5. Click **Run workflow**

**Workflow:** `.github/workflows/deploy.yml`

This allows:
- Deploying existing tags
- Skipping NPM or binary builds
- Re-publishing if needed

## Workflows

### 1. CI Workflow (`.github/workflows/ci.yml`)

**Triggers:** Push to `main`, Pull Requests

**Jobs:**
- Install dependencies
- Build all packages
- Run linting and type checking
- Run tests

**Purpose:** Ensure code quality before merging

### 2. Deploy on Tag (`.github/workflows/deploy-on-tag.yml`)

**Triggers:** Tag push matching `v*`

**Jobs:**
- `extract-version`: Parse tag and version
- `publish-npm`: Publish packages to NPM
- `build-binaries`: Create binaries and GitHub release
- `announce`: Create deployment summary

**Purpose:** Fully automated deployment

### 3. Publish to NPM (`.github/workflows/publish.yml`)

**Triggers:**
- Tag push matching `v*`
- Manual dispatch
- Called by other workflows

**Jobs:**
- Checkout code at tag
- Install dependencies
- Build and test
- Verify package versions
- Publish to NPM with provenance

**Requirements:**
- `NPM_TOKEN` secret configured
- All package versions must match tag

### 4. Build Binaries (`.github/workflows/build-binaries.yml`)

**Triggers:**
- Tag push matching `v*`
- Manual dispatch
- Called by other workflows

**Jobs:**
- Build binaries for all platforms:
  - macOS (ARM64, x64)
  - Linux (x64, ARM64)
  - Windows (x64)
- Create release archives
- Extract changelog
- Create GitHub release
- Upload binaries

**Platforms:**
- `pi-darwin-arm64.tar.gz`
- `pi-darwin-x64.tar.gz`
- `pi-linux-x64.tar.gz`
- `pi-linux-arm64.tar.gz`
- `pi-windows-x64.zip`

### 5. Manual Deploy (`.github/workflows/deploy.yml`)

**Triggers:** Manual dispatch only

**Jobs:**
- `validate`: Check version format and tag existence
- `publish-npm`: Conditionally publish to NPM
- `build-binaries`: Conditionally build binaries
- `summary`: Create deployment summary

**Use cases:**
- Re-publish existing version
- Deploy without NPM publish
- Deploy without binaries
- Manual control over deployment

## Setup Requirements

### GitHub Secrets

Configure these secrets in your repository settings:

| Secret | Description | Required For |
|--------|-------------|--------------|
| `NPM_TOKEN` | NPM access token with publish permissions | NPM publishing |
| `GITHUB_TOKEN` | Automatically provided by GitHub | GitHub releases |

### NPM Token Setup

1. Log in to [npmjs.com](https://www.npmjs.com/)
2. Go to **Access Tokens** → **Generate New Token**
3. Select **Automation** token type
4. Copy the token
5. Add to GitHub: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**
   - Name: `NPM_TOKEN`
   - Value: `<your-token>`

### GitHub Permissions

The workflows require:
- `contents: write` - For creating releases and tags
- `id-token: write` - For NPM provenance

These are configured in the workflow files.

## Release Process

### Standard Release (Automated)

```bash
# 1. Ensure clean working directory
git status

# 2. Run release script
npm run release:patch  # or minor/major

# The script will:
# - Bump versions
# - Update changelogs
# - Create git commit and tag
# - Publish to NPM
# - Push to GitHub (triggers binary builds)
```

### Manual Release Steps

If you need to do it manually:

```bash
# 1. Bump versions
npm run version:patch  # or minor/major

# 2. Update changelogs
# Replace [Unreleased] with [X.Y.Z] - YYYY-MM-DD

# 3. Commit and tag
git add .
git commit -m "Release vX.Y.Z"
git tag vX.Y.Z

# 4. Push (triggers automated deployment)
git push origin main
git push origin vX.Y.Z
```

## Verification

After deployment, verify:

### 1. NPM Packages

Check [npmjs.com](https://www.npmjs.com/search?q=%40mariozechner%2Fpi-):
- All packages show new version
- Installation works: `npm install -g @mariozechner/pi-coding-agent@X.Y.Z`

### 2. GitHub Release

Check [Releases](https://github.com/badlogic/pi-mono/releases):
- Release created with correct tag
- All binary archives present
- Changelog included

### 3. Binary Downloads

Test downloads:
```bash
# Download and extract
wget https://github.com/badlogic/pi-mono/releases/download/vX.Y.Z/pi-linux-x64.tar.gz
tar -xzf pi-linux-x64.tar.gz
./pi --version
```

## Troubleshooting

### Deployment Failed

1. Check **Actions** tab for error details
2. Common issues:
   - **Version mismatch:** Package versions don't match tag
   - **NPM token expired:** Update `NPM_TOKEN` secret
   - **Tests failed:** Fix issues and create new tag

### Re-running Deployment

If a deployment fails:

**Option 1: Re-run from GitHub Actions**
1. Go to failed workflow run
2. Click **Re-run failed jobs**

**Option 2: Manual workflow**
1. Go to **Actions** → **Deploy Release**
2. Run with the same version

**Option 3: Delete and recreate tag**
```bash
# Delete tag locally and remotely
git tag -d vX.Y.Z
git push origin :refs/tags/vX.Y.Z

# Recreate tag
git tag vX.Y.Z
git push origin vX.Y.Z
```

### Version Mismatch Errors

If packages have wrong versions:

```bash
# Reset to known good state
git reset --hard origin/main

# Ensure all packages have same version
npm run version:set X.Y.Z -ws

# Commit and try again
git add .
git commit -m "Fix package versions"
```

## Workflow Monitoring

Monitor deployments:

1. **GitHub Actions:** Watch real-time progress
2. **Email notifications:** Configure in GitHub settings
3. **Deployment summaries:** Check workflow run summaries for:
   - Published packages list
   - Binary build status
   - Links to NPM and GitHub releases

## Best Practices

1. **Always use the release script** for production releases
2. **Test locally first:** Run `npm run build && npm test` before releasing
3. **Review changelogs:** Ensure all changes are documented
4. **Semantic versioning:**
   - `patch`: Bug fixes, minor updates
   - `minor`: New features, backwards compatible
   - `major`: Breaking changes
5. **Monitor deployments:** Check GitHub Actions for any failures
6. **Verify after deployment:** Test NPM installation and binary downloads

## Emergency Rollback

If a bad version is published:

### NPM Deprecation

```bash
# Deprecate specific version
npm deprecate @mariozechner/pi-coding-agent@X.Y.Z "Please use version X.Y.W instead"

# Or all packages
npm deprecate @mariozechner/pi-ai@X.Y.Z "Please use version X.Y.W instead"
# ... repeat for each package
```

### GitHub Release

1. Go to the release
2. Click **Edit release**
3. Check **Set as a pre-release** or delete the release

### Publish Fixed Version

```bash
# Create patch release
npm run release:patch
```

## Support

For issues with deployment:

1. Check this document
2. Review workflow logs in GitHub Actions
3. Open an issue in the repository
4. Contact maintainers

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Developer Actions                        │
│                                                              │
│  npm run release:patch  →  Tag Push  →  Manual Workflow     │
└─────────────────┬───────────────┬────────────────┬──────────┘
                  │               │                │
                  ▼               ▼                ▼
┌─────────────────────────────────────────────────────────────┐
│                   GitHub Actions Workflows                   │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │deploy-on-tag │  │    deploy    │  │      ci      │      │
│  │   (auto)     │  │  (manual)    │  │   (checks)   │      │
│  └──────┬───────┘  └──────┬───────┘  └──────────────┘      │
│         │                  │                                 │
│         └────────┬─────────┘                                 │
│                  │                                           │
│         ┌────────┴─────────┐                                │
│         ▼                  ▼                                 │
│  ┌──────────────┐  ┌──────────────┐                         │
│  │   publish    │  │build-binaries│                         │
│  │    (npm)     │  │  (releases)  │                         │
│  └──────┬───────┘  └──────┬───────┘                         │
└─────────┼──────────────────┼──────────────────────────────────┘
          │                  │
          ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│                    Deployment Targets                        │
│                                                              │
│  ┌──────────────┐           ┌──────────────┐               │
│  │ NPM Registry │           │GitHub Release│               │
│  │              │           │              │               │
│  │  - pi-ai     │           │  - Binaries  │               │
│  │  - pi-agent  │           │  - Changelog │               │
│  │  - pi-tui    │           │  - Archives  │               │
│  │  - pi-*      │           │              │               │
│  └──────────────┘           └──────────────┘               │
└─────────────────────────────────────────────────────────────┘
```
