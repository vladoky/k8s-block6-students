# Инструкция. Задание 0 — проверка окружения

**Цель:** убедиться, что кластер жив, установить Helm и собрать
образ v6 (калькулятор, который показывает свою версию).

---

## Шаги

```bash
kubectl get nodes                          # minikube Ready
```

Установите Helm (выберите свой вариант):

```bash
brew install helm
# или скриптом:
# curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

helm version --short                       # v3.x или v4.x
```

Сборка и загрузка образа v6 (из папки блока 6):

```bash
docker build -t calc-app:v6 app/
minikube image load calc-app:v6
kubectl create namespace demo-dev          # если не существует
kubectl create namespace demo-prod
```

✔ **Контрольная точка:** `helm version` отвечает;
`minikube image ls | grep calc-app` показывает `v6`.

## Частые проблемы

| Симптом | Решение |
|---|---|
| кластер остановлен | `minikube start --driver=docker` |
| brew недоступен | вариант со скриптом (см. выше) |
| образ не собирается | вы в папке блока 6? там должен быть `app/` |
