# Connectivity Police

Connectivity Police will monitor internet-connected devices. Each device will
send a heartbeat to the service at a configured interval. If a heartbeat is not
received within the configured grace period, the service will notify the
service owner.

The backend is planned in Python and is intended to run on Vercel.

## Project status

This repository is currently in the design phase. The requirements and open
questions are tracked in [TODO.md](TODO.md), and repository development
guidance is in [AGENTS.md](AGENTS.md).

## Local installation

The application dependencies will be installed in a Python virtual
environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For development and testing dependencies, install:

```bash
python -m pip install -r requirements-dev.txt
```

The dependency files will be added when the application implementation begins.

## Testing

Tests will use pytest:

```bash
pytest
```

The project standard is that every testable function has focused unit tests.
See [specifications/python.md](specifications/python.md) for the Python
development requirements.

## Deploying to Vercel with GitHub Actions

Vercel can deploy this Python service from GitHub Actions using the Vercel CLI.
Create a Vercel project first, then obtain the project and organization IDs
from the Vercel project settings or by running `vercel link`.

Add these repository secrets under **Settings → Secrets and variables →
Actions**:

- `VERCEL_TOKEN`: a Vercel personal or team token
- `VERCEL_ORG_ID`: the Vercel organization/team ID
- `VERCEL_PROJECT_ID`: the Vercel project ID

Create `.github/workflows/deploy.yml` with:

```yaml
name: Deploy to Vercel

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          python -m pip install -r requirements-dev.txt

      - name: Run tests
        run: pytest

      - name: Install Vercel CLI
        run: npm install --global vercel@latest

      - name: Pull Vercel configuration
        run: vercel pull --yes --environment=production --token="${{ secrets.VERCEL_TOKEN }}"
        env:
          VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
          VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}

      - name: Build deployment
        run: vercel build --prod --token="${{ secrets.VERCEL_TOKEN }}"
        env:
          VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
          VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}

      - name: Deploy to Vercel
        run: vercel deploy --prebuilt --prod --token="${{ secrets.VERCEL_TOKEN }}"
        env:
          VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
          VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
```

The Vercel entrypoint, runtime configuration, environment variables, and
production database/notification setup still need to be defined before this
workflow can deploy a working service.
