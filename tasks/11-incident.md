# Инструкция. Задание 11 — Инцидент: «релизная ночь»

**Цель:** найти и починить три поломки упаковки — на каждом
этапе пути манифеста в кластер.

---

## Легенда

Ночной релиз. Дежурный обновил чарт и ушёл спать. Утром:

- CI падает: чарт не рендерится;
- «запасной» выкат в prod сделали вручную со старым чартом —
  поды не стартуют;
- на всякий случай попробовали kustomize-вариант — он тоже
  не собирается.

## Диагностика — по этапам конвейера

Фиксируйте каждую находку письменно (что → где → как починили):

1. **Рендер.** `helm template calc-prod templates/broken/calc-chart/`
   падает с ошибкой парсинга. Найдите строку и место.
2. **Значения.** Возьмите рабочий чарт (`templates/calc-chart/`,
   он уже починен вами в шаге 1 — или скопируйте из completed/)
   и поставьте релиз с `templates/broken/calc-chart/values-prod.yaml`:

   ```bash
   helm upgrade calc-prod templates/calc-chart/ \
     -f templates/broken/calc-chart/values-prod.yaml -n demo-prod
   kubectl get pods -n demo-prod
   ```

   Чарт валиден, но поды не стартуют. Почему? Что именно лежит
   в values? Как это поймать ДО кластера?
3. **Сборка kustomize.** `kubectl kustomize templates/broken/kustomize-prod/`
   не собирается. Читайте текст ошибки — он точный.

## Критерий победы

```bash
helm lint templates/calc-chart/                                   # 0 ошибок
helm upgrade calc-prod templates/calc-chart/ \
  -f templates/calc-chart/values-prod.yaml -n demo-prod
kubectl rollout status deploy/calc-prod-calc -n demo-prod         # OK
kubectl kustomize templates/broken/kustomize-prod/ >/dev/null && echo OK
# после исправления пути в kustomization.yaml
curl -s http://localhost:8091/version                             # env: prod
```

## Подумайте и ответьте письменно

1. Какая из трёх поломок была «ошибкой рендера», какая — «ошибкой
   значений», какая — «ошибкой структуры»? Каким инструментом
   ловится каждая до прода?
2. Почему `helm upgrade` с битым образом НЕ упал сам, а повесил
   rollout? Какой флаг заставил бы upgrade ждать и падать?

## Что сдать в отчёте

Три находки (что/где/как починили), вывод критерия победы,
ответы на вопросы.
