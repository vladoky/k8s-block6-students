# Разминка 3 (после задания 6) — Гонка откатов

**Зачем:** 5 минут сравнить два механизма отката, которые у вас
уже есть.

На релизе game-2048 (он в namespace games):

```bash
# сделайте «плохой» апгрейд:
helm upgrade game-2048 templates/game-chart/ \
  --set image.tag=missing -n games
kubectl get pods -n games          # новый под не встаёт

# откат двумя способами — по очереди, засеките ощущения:
helm rollback game-2048 -n games
kubectl get pods -n games
```

А теперь второй круг: снова сделайте плохой upgrade, но откатите
по-куберовски:

```bash
helm upgrade game-2048 templates/game-chart/ --set image.tag=missing -n games
kubectl rollout undo deploy/game-2048 -n games
kubectl get pods -n games
```

Ответьте письменно:

1. Что покажет `helm history` после `rollout undo` — появилась
   ли новая ревизия? Почему?
2. Когда `kubectl rollout undo` достаточно, а когда нужен именно
   `helm rollback` (подсказка: что, если менялся не только образ,
   но и values/ConfigMap)?

**В отчёт:** `helm history` после обоих кругов и ответы.
