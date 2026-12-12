# devops-ci-app

Учебное Flask-приложение для практической работы № 10 и контрольной работы № 3.

CI/CD: Pylint → pytest → Docker build → smoke-test → GHCR → Ansible deploy.

Публикация образа и деплой выполняются только из `main`. В Pull Request выполняются проверки без push и без деплоя.

- health endpoint: `/health`;
- образ: `ghcr.io/earthownerhell/devops-ci-app`;
- основной workflow: `.github/workflows/ci.yml`.
