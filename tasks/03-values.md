# Инструкция. Задание 3 — Values: два окружения из одного чарта

**Цель:** поставить prod тем же чартом, что и dev, — отличия
только в файле значений.

---

## Ход работы

### Шаг 1. Заполните values окружений

`templates/calc-chart/values-dev.yaml` (1 реплика, env dev,
без PVC) и `templates/calc-chart/values-prod.yaml` (3 реплики,
env prod, `persistence.enabled: true`).

### Шаг 2. Поставьте prod

```bash
helm install calc-prod templates/calc-chart/ \
  -f templates/calc-chart/values-prod.yaml \
  -n demo-prod
kubectl get pods -n demo-prod              # три пода
kubectl get pvc -n demo-prod               # PVC создан шаблоном
```

### Шаг 3. Проверьте, что prod — это prod

```bash
kubectl port-forward svc/calc-prod-calc 8091:80 -n demo-prod &
curl -s http://localhost:8091/version      # env: prod
curl -s "http://localhost:8091/calc?op=add&a=40&b=2"
curl -s http://localhost:8091/history | grep -o '"count":[0-9]*'
```

### Шаг 4. Разовая правка без файла: --set

```bash
helm upgrade calc-dev templates/calc-chart/ \
  -f templates/calc-chart/values-dev.yaml \
  --set replicaCount=2 -n demo-dev
kubectl get pods -n demo-dev               # два пода
```

### Шаг 5. Подумайте и ответьте письменно

1. Чем `-f values-prod.yaml` отличается от `--set`? Что вы
   положите в git, а что нет (например, разовый хотфикс)?
2. PVC в prod создался из чарта. Что с ним будет при
   `helm uninstall`? Проверьте в доке/экспериментом (аккуратно:
   данные!). Подсказка — вспомните reclaim из блока 4.
3. Почему значения по умолчанию лежат в `values.yaml` внутри
   чарта, а окружения — в отдельных файлах рядом?

## Что сдать в отчёте

`helm list -A`, `/version` из prod, ответы из шага 5.
