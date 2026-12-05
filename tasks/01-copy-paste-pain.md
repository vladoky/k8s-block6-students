# Инструкция. Задание 1 — Боль копипасты: dev и prod руками

**Цель:** развернуть калькулятор в двух окружениях «голыми»
манифестами и на собственной шкуре почувствовать, зачем нужны
пакетные менеджеры.

---

## Ход работы

### Шаг 1. Поднимите dev

Заполните пропуски в `templates/raw/deployment-dev.yaml` и
`templates/raw/service-dev.yaml`, примените:

```bash
kubectl apply -f templates/raw/deployment-dev.yaml
kubectl apply -f templates/raw/service-dev.yaml
kubectl port-forward svc/calc-app 8081:80 -n demo-dev &
curl -s http://localhost:8081/version        # env: dev
```

### Шаг 2. Сделайте prod — копипастой

Скопируйте оба файла в `deployment-prod.yaml` / `service-prod.yaml`
и от руки поменяйте: namespace → `demo-prod`, replicas → 3,
APP_ENV → `prod`. Примените и проверьте:

```bash
kubectl apply -f deployment-prod.yaml
kubectl apply -f service-prod.yaml
kubectl port-forward svc/calc-app 8082:80 -n demo-prod &
curl -s http://localhost:8082/version        # env: prod
```

### Шаг 3. «Изменение требований»

Представьте, что пришла задача: приложению нужна переменная
`DATA_DIR=/data` и порт контейнера надо явно назвать `http`.
Внесите правку СНАЧАЛА в dev-файл, потом — в prod-файл.
Примените оба.

А теперь честно: вы точно внесли ОДИНАКОВУЮ правку в оба файла?
Сравните:

```bash
diff <(kubectl get deploy calc-app -n demo-dev -o yaml) \
     <(kubectl get deploy calc-app -n demo-prod -o yaml) | head -40
```

### Шаг 4. Подумайте и ответьте письменно

1. Сколько мест пришлось трогать для одного «маленького»
   изменения? Что будет при пяти окружениях?
2. Как называется состояние, когда окружения «разъехались»
   из-за ручных правок? (подсказка: configuration …)
3. Чем отличаются «что должно меняться между окружениями»
   (реплики, env) и «что должно совпадать» (образ, пробы)?
   Куда бы вы положили первые, а куда вторые?

## Что сдать в отчёте

Вывод `/version` из обоих окружений, ответы из шага 4.
