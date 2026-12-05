# Инструкция. Задание 2 — Первый чарт

**Цель:** собрать Helm-чарт калькулятора из скелета и установить
его одной командой.

---

## Ход работы

### Шаг 1. Изучите скелет

```
templates/calc-chart/
  Chart.yaml          # паспорт чарта
  values.yaml         # «панель управления»: что можно менять
  templates/          # манифесты с {{ }}-вставками
```

### Шаг 2. Заполните пропуски

В `Chart.yaml` (имя, версии), `values.yaml` (реплики, образ,
порт, env), `templates/deployment.yaml` и `templates/service.yaml`
(шаблонные выражения), `templates/configmap.yaml`,
`templates/_helpers.tpl` (одна вставка), `templates/pvc.yaml`.

### Шаг 3. Проверьте рендер БЕЗ установки

```bash
helm template calc-dev templates/calc-chart/ | head -40
```

Если ругается на синтаксис — читайте номер строки в ошибке,
чините, повторяйте. Это нормальный цикл работы с чартом.

### Шаг 4. Установите релиз

```bash
helm install calc-dev templates/calc-chart/ -n demo-dev
helm list -n demo-dev
kubectl get pods -n demo-dev
```

Поды называются `calc-dev-calc-…`: имя релиза + имя чарта —
это сделал `calc.fullname` из `_helpers.tpl`.

### Шаг 5. Проверьте

```bash
kubectl port-forward svc/calc-dev-calc 8090:80 -n demo-dev &
curl -s http://localhost:8090/version        # env: dev, version: 6.0
```

✔ **Контрольная точка:** релиз в `helm list`, поды Running,
`/version` отвечает.

### Шаг 6. Подумайте и ответьте письменно

1. Что будет, если установить второй релиз ТОГО ЖЕ чарта с именем
   `calc2-dev` в тот же namespace? Почему имена объектов не
   конфликтуют?
2. Зачем `image.tag` в values оставлен пустым, а значение по
   умолчанию берётся из `Chart.yaml` (`appVersion`)? Где удобнее
   менять версию приложения?
3. Что из файлов чарта попадёт в кластер при установке,
   а что нет (посмотрите на `_helpers.tpl`)?

## Что сдать в отчёте

Вывод `helm list -n demo-dev` и `/version`, ответы из шага 6.
