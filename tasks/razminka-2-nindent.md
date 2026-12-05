# Разминка 2 (после задания 4) — Поймай отступ

**Зачем:** 5 минут, чтобы руки сами почувствовали `nindent`.

Сломайте намеренно. В `templates/calc-chart/templates/service.yaml`
замените:

```
    {{- include "calc.selectorLabels" . | nindent 4 }}
```

на

```
    {{ include "calc.selectorLabels" . }}
```

(убран минус и nindent) и посмотрите на рендер:

```bash
helm template calc-dev templates/calc-chart/
# Error: YAML parse error … / или кривой YAML в выводе
```

Почините обратно и убедитесь, что рендер снова чистый.

Ответьте письменно:

1. Что именно сломалось в YAML без `nindent 4`? Покажите кривой
   фрагмент.
2. Почему helm не может «просто догадаться» про отступ?

**В отчёт:** текст ошибки/кривой фрагмент и ответы.
