# Инструкция. Задание 7 — helm template, lint и diff

**Цель:** научиться проверять релиз ДО кластера: отрендерить,
сравнить окружения, поймать ошибку без установки.

---

## Ход работы

### Шаг 1. Рендер без установки

```bash
helm template calc-prod templates/calc-chart/ \
  -f templates/calc-chart/values-prod.yaml > /tmp/prod.yaml
helm template calc-dev templates/calc-chart/ \
  -f templates/calc-chart/values-dev.yaml > /tmp/dev.yaml
diff /tmp/dev.yaml /tmp/prod.yaml
```

Все различия двух окружений — на одном экране. Это и есть
«окружения как код».

### Шаг 2. Статическая проверка чарта

```bash
helm lint templates/calc-chart/
```

### Шаг 3. Поймайте ошибку без кластера

Временно испортите `templates/calc-chart/values-prod.yaml`:
`replicaCount: три` (словом). Затем:

```bash
helm lint templates/calc-chart/ -f templates/calc-chart/values-prod.yaml
helm template calc-prod templates/calc-chart/ \
  -f templates/calc-chart/values-prod.yaml
```

Что сказал lint? Что сказал template? Верните файл обратно.

### Шаг 4. Подумайте и ответьте письменно

1. Где в CI-пайплайне вы поставите `helm lint` и `helm template`?
   Что каждый из них ловит?
2. Почему `helm template` НЕ гарантирует, что манифесты применятся
   (приведите пример из прошлых блоков — что рендерится, но не
   работает)?
3. Чем `diff` двух рендеров лучше «вычитки глазами» двух
   values-файлов?

## Что сдать в отчёте

Фрагмент `diff` из шага 1, вывод lint/template из шага 3,
ответы из шага 4.
