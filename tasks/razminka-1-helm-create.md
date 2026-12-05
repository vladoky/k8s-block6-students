# Разминка 1 (после задания 2) — `helm create` против нашего чарта

**Зачем:** 5 минут, чтобы увидеть, сколько boilerplate делает
генератор — и полюбить наш минимальный чарт.

```bash
helm create demo-chart
find demo-chart -type f | wc -l
find demo-chart -type f | sort
```

Сравните с нашим `templates/calc-chart/` (5–6 файлов). Загляните
в `demo-chart/templates/deployment.yaml` — узнаете ли probes,
resources, serviceAccount из прошлых блоков?

Удалите за собой: `rm -rf demo-chart`.

Ответьте письменно:

1. Какие файлы генератора вы бы оставили в настоящем проекте,
   а какие удалили? Почему?
2. Чем `helm create` полезен, даже если вы пишете чарт с нуля?

**В отчёт:** список файлов demo-chart и ответы.
