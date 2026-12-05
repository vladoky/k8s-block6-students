# Разминка 4 (после задания 9) — diff до применения

**Зачем:** 5 минут с `kubectl diff -k` — «helm template | diff»
встроен в kubectl.

Overlay prod уже применён. Поменяйте в
`templates/kustomize/overlays/prod/patch-replicas.yaml` реплики
с 3 на 5 — и спросите у кластера, что БЫЛО БЫ применено:

```bash
kubectl diff -k templates/kustomize/overlays/prod/ | head -30
```

Откатите правку (верните 3) и убедитесь, что diff пуст:

```bash
kubectl diff -k templates/kustomize/overlays/prod/
# пусто = кластер соответствует желаемому состоянию
```

Ответьте письменно:

1. Что именно показал diff (какие объекты, какие поля)?
2. А если поменять APP_ENV в `configMapGenerator`, какие объекты
   появятся в diff и почему? (Подсказка: хэш-суффикс.)
3. Где в CI вы бы поставили `kubectl diff -k`?

**В отчёт:** фрагмент diff и ответы.
