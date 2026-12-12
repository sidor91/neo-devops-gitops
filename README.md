# neo-devops-gitops

GitOps-репозиторій для домашнього завдання 8–9 курсу DevOps CI/CD.

Тут лежить Helm-чарт `charts/django-app`, за яким стежить Argo CD у кластері EKS. Код застосунку, Terraform і `Jenkinsfile` знаходяться в репозиторії [neo-devops-ci-cd](https://github.com/sidor91/neo-devops-ci-cd/tree/lesson-8-9/lesson-8-9), гілка `lesson-8-9`.

## Як змінюється цей репозиторій

1. Jenkins збирає Docker-образ Django через Kaniko і пушить його в Amazon ECR з тегом `<номер збірки>-<короткий SHA>`.
2. Jenkins оновлює `image.tag` у `charts/django-app/values.yaml` і пушить коміт у `main`.
3. Argo CD помічає новий коміт і синхронізує застосунок у кластері.

`image.repository` (URL ECR) і `secrets.existingSecret` передає Argo CD Application, створений Terraform, тому номер AWS-акаунта в репозиторій не потрапляє.
