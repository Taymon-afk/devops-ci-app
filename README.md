# devops-ci-app

ПР №10. Болотаев А. Д., ЭФБО-05-24.

Pylint → pytest → Docker build → smoke-test → GHCR.
Публикация только из main.
Образ: ghcr.io/taymon-afk/devops-ci-app

КР №3: после merge в main проверенный SHA разворачивается через Ansible; deploy пропускается в PR.
Деплой проверяет /health через Nginx и передаёт app_tag из GITHUB_SHA; параллельные деплои запрещены.
