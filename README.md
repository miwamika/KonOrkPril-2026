[![CI](https://github.com/miwamika/KonOrkPril-2026/actions/workflows/ci.yml/badge.svg?branch=lab-6)](https://github.com/miwamika/KonOrkPril-2026/actions/workflows/ci.yml?query=branch%3Alab-6)

# Personal Assistant · Лабораторная № 6

FastAPI-приложение с заметками в PostgreSQL и кэшем запросов к Open-Meteo в Redis. Код, зависимости и Dockerfile находятся в [solutions/assist-py](solutions/assist-py/), манифесты — в [k8s](solutions/assist-py/k8s/).

## CI/CD и кластер

| Узел | Роль | Нагрузка |
| --- | --- | --- |
| `arzumanyan-master` | k3s server, `role=db` | control plane, PostgreSQL с локальным PVC, реплики приложения |
| `arzumanyan-worker` | k3s agent, `role=app` | реплики приложения |

Две Linux-ВМ в одной сети VirtualBox (Bridged). Четыре реплики приложения распределяются по именам узлов. PostgreSQL закреплён за master: том `local-path` хранится на локальном диске узла и не перемещается вместе с подом. Сервис доступен через NodePort `30041` на обоих узлах, приложение слушает порт `8041`.

GitHub Actions устанавливает зависимости и проверяет синтаксис Python, затем собирает образы для `linux/amd64` и `linux/arm64` и отправляет их в GHCR. Для развёртывания берём тег `sha-…` из успешной сборки, не `latest`.

### Первое развёртывание

Из корня репозитория:

```bash
cd solutions/assist-py
cp -n k8s/app-secret.yaml.example k8s/app-secret.yaml
```

Заполни два поля учебными значениями локально. `app-secret.yaml` исключён из Git; токен k3s также не добавляется в репозиторий. Перед применением манифестов проверь, что обе ВМ `Ready`, метки узлов выставлены и в `app-deployment.yaml` записан существующий SHA-тег из GHCR.

```bash
kubectl get nodes -o wide --show-labels
kubectl apply -f k8s/
kubectl rollout status deployment/arzumanyan-app
kubectl get pods -o wide
```

### Обновление и откат

После коммита с изменением приложения дождись успешной сборки. Подставь опубликованный тег вместо `sha-NEW`:

```bash
kubectl set image deployment/arzumanyan-app app=ghcr.io/miwamika/konorkpril-2026:sha-NEW
kubectl rollout status deployment/arzumanyan-app
kubectl rollout history deployment/arzumanyan-app
```

Для отката:

```bash
kubectl rollout undo deployment/arzumanyan-app
kubectl rollout status deployment/arzumanyan-app
```

### Проверка

На обоих узлах проверь `/` (включая разные `hostname` при повторных запросах) и `/health`. Два запроса к `/weather/Moscow` в пределах TTL должны дать сначала `api`, затем `cache` при пустом кэше и доступном Open-Meteo. Создай заметку через один узел и прочитай через другой.
