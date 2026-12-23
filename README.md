# Frontend app
Здесь проект и CI. Изменение index.html в main запускает GitHub Actions на ARM64 runner.
CI собирает образ из nginx:1.27.5, пушит в Docker Hub с тегом SHA и меняет image в отдельном frontend-gitops-config.
Secrets: DOCKERHUB_USERNAME, DOCKERHUB_TOKEN (push в Docker Hub), CONFIG_REPO_TOKEN (contents read/write только к config repo).
CI использует actions/checkout@v4; GITHUB_TOKEN исходного репозитория имеет только contents:read.
Argo CD смотрит только на config repo. До первого успешного CI там указан базовый nginx.
