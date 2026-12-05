# Инструкция. Задание 9 — Overlays: dev и prod из одной базы

**Цель:** получить два окружения из одной базы — через наложение
патчей, а не копирование файлов.

---

## Ход работы

### Шаг 1. Заполните overlay'и

`templates/kustomize/overlays/dev/` и `…/overlays/prod/`:
namespace, префикс имён, путь к базе, реплики, APP_ENV в
configMapGenerator; у prod — ещё `images:` с явным тегом.

### Шаг 2. Соберите и сравните окружения

```bash
kubectl kustomize templates/kustomize/overlays/dev/ > /tmp/kdev.yaml
kubectl kustomize templates/kustomize/overlays/prod/ > /tmp/kprod.yaml
diff /tmp/kdev.yaml /tmp/kprod.yaml | head -50
```

Найдите в выводе: префиксы `dev-`/`prod-`, разные namespace,
разное число реплик, ConfigMap с хэш-суффиксом в имени.

### Шаг 3. Примените оба окружения

```bash
kubectl create namespace demo-dev demo-prod 2>/dev/null
kubectl apply -k templates/kustomize/overlays/dev/
kubectl apply -k templates/kustomize/overlays/prod/
kubectl get pods -n demo-prod
kubectl port-forward svc/prod-calc-app 8092:80 -n demo-prod &
curl -s http://localhost:8092/version      # env: prod
```

### Шаг 4. Хэш-суффикс ConfigMap

```bash
kubectl get configmap -n demo-prod
```

Имя вида `prod-calc-config-abc12`. Поменяйте в overlay prod
`APP_ENV=prod` на `APP_ENV=production`, примените снова и
посмотрите ещё раз:

```bash
kubectl apply -k templates/kustomize/overlays/prod/
kubectl get configmap -n demo-prod         # имя изменилось!
kubectl get pods -n demo-prod              # поды пересоздались!
```

Верните `APP_ENV=prod` обратно.

### Шаг 5. Подумайте и ответьте письменно

2. Зачем kustomize добавляет хэш к имени ConfigMap и зачем ему
   пересоздавать поды? Вспомните главную боль ConfigMap
   из блока 2.
3. Чем `patches` (strategic merge) отличается от `--set` у Helm?
   Что проще читать в код-ревью?
4. В задании 1 вы делали prod копипастой, здесь — overlay'ем.
   Где теперь живёт «истина» о том, чем prod отличается от dev?

## Что сдать в отчёте

Фрагмент diff из шага 2, вывод `/version` из prod, ответы
из шага 5.
