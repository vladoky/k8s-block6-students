# Инструкция. Задание 4 — Шаблонизация: как устроены {{ }}

**Цель:** разобрать язык шаблонов Helm на живых примерах:
вставки, пайпы, условия, именованные шаблоны.

---

## Ход работы

### Шаг 1. Вставка значения

В `templates/deployment.yaml` найдите:

```
replicas: {{ .Values.replicaCount }}
```

Прогоните рендер с разными значениями:

```bash
helm template calc-dev templates/calc-chart/ | grep -n "replicas"
helm template calc-dev templates/calc-chart/ --set replicaCount=5 | grep -n "replicas"
```

### Шаг 2. Пайпы и default

Тег образа в deployment.yaml:

```
{{ .Values.image.tag | default .Chart.AppVersion }}
```

```bash
helm template calc-dev templates/calc-chart/ | grep "image:"
helm template calc-dev templates/calc-chart/ --set image.tag="" | grep "image:"
```

Вторая команда: пустой тег → подставилось значение из
`Chart.yaml` (appVersion).

### Шаг 3. Условие

`templates/pvc.yaml` целиком обёрнут в `{{- if .Values.persistence.enabled }}`:

```bash
helm template calc-dev templates/calc-chart/ | grep -c PersistentVolumeClaim     # 0
helm template calc-dev templates/calc-chart/ \
  -f templates/calc-chart/values-prod.yaml | grep -c PersistentVolumeClaim       # 1
```

### Шаг 4. Именованные шаблоны (define/include)

Откройте `templates/_helpers.tpl` и найдите `define "calc.fullname"`.
Найдите все места, где он подключается:

```bash
grep -rn 'include "calc.fullname"' templates/calc-chart/
```

Переименуйте релиз в рендере и посмотрите, как меняются имена:

```bash
helm template demo-release templates/calc-chart/ | grep -m3 "name:"
```

### Шаг 5. Подумайте и ответьте письменно

1. Почему `include "calc.selectorLabels"` используется и в
   `spec.selector.matchLabels`, и в `template.metadata.labels`?
   Что сломается, если в одном месте поменять, а в другом — нет?
2. Что делает `nindent 4` и почему в YAML-шаблонах без него
   легко получить невалидный отступ?
3. Чем `{{- ` с минусом отличается от `{{ `? Когда минус опасен?

## Что сдать в отчёте

Вывод трёх экспериментов (шаги 1, 3, 4), ответы из шага 5.
