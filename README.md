# deploy-templates

Единый переиспользуемый GitHub Actions workflow для деплоя Docker-проектов на сервер в `/srv/apps/<repo-name>` под управление **Dockge**.

## Как подключить новый проект

1. Добавь в корень репозитория `compose.yaml`:

```yaml
services:
  bot:
    image: ghcr.io/faustyu1/<имя-репо>:latest
    restart: unless-stopped
    env_file:
      - .env
```

2. Добавь `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    uses: faustyu1/deploy-templates/.github/workflows/deploy-docker.yml@main
    secrets: inherit
```

3. Добавь секреты репозитория (или организации):
   - `SSH_HOST` — IP сервера
   - `SSH_PORT` — SSH-порт сервера (если не `22`, либо передай `with: { ssh_port: "..." }`)
   - `SSH_USER` — `githubpull`
   - `SSH_KEY` — приватный SSH-ключ для `githubpull`

4. После первого пуша стек автоматически появится в **Dockge** (`/srv/apps/<имя-репо>`). Переменные окружения `.env` можно заполнить и перезапустить контейнер прямо в веб-интерфейсе Dockge.
