# Инструкция. Задание 5 — Upgrade и rollback

**Цель:** выпустить новую версию через `helm upgrade`, словить
плохой релиз и откатиться. История ревизий — главный козырь Helm.

---

## Ход работы

### Шаг 1. Зафиксируйте текущее состояние

```bash
helm history calc-prod -n demo-prod
curl -s http://localhost:8091/version       # port-forward из задания 3 жив?
```

### Шаг 2. Выпустите версию 6.1

Поднимите `appVersion` в `templates/calc-chart/Chart.yaml`
с `"6.0"` на `"6.1"` и обновите релиз:

```bash
helm upgrade calc-prod templates/calc-chart/ \
  -f templates/calc-chart/values-prod.yaml -n demo-prod
kubectl rollout status deploy/calc-prod-calc -n demo-prod
curl -s http://localhost:8091/version       # version: 6.0 — СТАРАЯ?!
kubectl get pods -n demo-prod               # поды не пересоздавались
```

(port-forward молчит или показывает странное после rollout —
переподнимите: он выбирает один под при старте и не переключается.)

APP_VERSION приезжает из ConfigMap через `envFrom`, а ConfigMap
обновился молча — вспомните главное противопоставление блока 2:
env из ConfigMap не обновляется без пересоздания подов. Чиним:

```bash
kubectl rollout restart deploy/calc-prod-calc -n demo-prod
kubectl rollout status deploy/calc-prod-calc -n demo-prod
curl -s http://localhost:8091/version       # version: 6.1
helm history calc-prod -n demo-prod         # уже 2 ревизии
```

### Шаг 3. Сломайте релиз

```bash
helm upgrade calc-prod templates/calc-chart/ \
  -f templates/calc-chart/values-prod.yaml \
  --set image.tag=v9.9 -n demo-prod         # такого образа нет
kubectl get pods -n demo-prod               # новые поды в ImagePullBackOff
kubectl rollout status deploy/calc-prod-calc -n demo-prod
# висит… Ctrl+C
```

### Шаг 4. Откатитесь

```bash
helm history calc-prod -n demo-prod
helm rollback calc-prod -n demo-prod        # к предыдущей ревизии
kubectl rollout status deploy/calc-prod-calc -n demo-prod
curl -s http://localhost:8091/version       # version: 6.1
curl -s http://localhost:8091/history | grep -o '"count":[0-9]*'
```

✔ **Контрольная точка:** после отката приложение работает,
а история вычислений НЕ потерялась (PVC из задания 3).

### Шаг 5. Подумайте и ответьте письменно

1. В шаге 2 поды НЕ пересоздались, хотя ConfigMap обновился:
   env из ConfigMap застывает на момент старта пода (блок 2),
   а Deployment не изменился — Helm не о чем объявлять rollout.
   Лечится `rollout restart`; у kustomize эта боль снята
   хэш-суффиксами ConfigMap (задание 9) — сравните.
2. Почему в шаге 3 старые поды продолжали отвечать, пока новые
   не стали Ready? Какая стратегия обновления по умолчанию?
3. `helm rollback` откатывает МАНИФЕСТЫ. А данные в PVC он
   откатывает? Почему это правильно?

## Что сдать в отчёте

`helm history` до и после отката, `/version` после отката,
ответы из шага 5.
