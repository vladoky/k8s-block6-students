# Инструкция. Задание 6 — Разминка: игровой издатель

**Что делаем:** упаковываем браузерные игры в чарт и выпускаем
ДВА релиза из одного шаблона — 2048 и Hextris. Как в docker-лабе
было «два контейнера из одного nginx», так теперь «два релиза
из одного чарта».

**Зачем:** почувствовать главную идею Helm: чарт — это продукт,
values — это экземпляр.

---

## Часть 1. Образы игр

Образ 2048 мог остаться с блока 5 — проверьте:

```bash
minikube image ls | grep game-2048 || {
  cd app/game
  # статика уже лежит в app/game/2048; если нет:
  # git clone https://github.com/gabrielecirulli/2048.git
  docker build -t game-2048:v1 . && minikube image load game-2048:v1 && cd ../..
}
```

Соберите вторую игру:

```bash
cd app/game
# статика уже лежит в app/game/hextris; если нет:
# git clone https://github.com/Hextris/hextris.git
docker build -t game-hextris:v1 -f Dockerfile-hextris .
minikube image load game-hextris:v1
cd ../..
```

(`app/game/Dockerfile-hextris` — тот же nginx-рецепт, но копирует
каталог `hextris/`).

## Часть 2. Чарт игры

Заполните скелет `templates/game-chart/` (Chart.yaml, values.yaml,
templates/deployment.yaml, templates/service.yaml, values-hextris.yaml).
Имена объектов — имя РЕЛИЗА: это позволит ставить чарт много раз.

Проверка рендера:

```bash
helm template game-2048 templates/game-chart/ | grep -E "name:|image:"
```

## Часть 3. Два релиза одного чарта

```bash
helm install game-2048 templates/game-chart/ -n games --create-namespace
helm install hextris templates/game-chart/ \
  -f templates/game-chart/values-hextris.yaml -n games
helm list -n games                          # два релиза
minikube service game-2048 -n games         # первая игра
minikube service hextris -n games           # вторая игра
```

Откройте обе игры в двух вкладках. Работают одновременно,
имена не конфликтуют.

## Часть 4. Релиз — это объект

```bash
helm uninstall hextris -n games
kubectl get all -n games
```

Всё, что принадлежало релизу, убрано одной командой — сравните
с заданием 1, где за «prod-окружением» пришлось бы подчищать
руками.

## Часть 5. Подумайте и ответьте письменно

1. Почему имена объектов в этом чарте — `.Release.Name`, а не
   `include "calc.fullname"`, как в чарте калькулятора? В чём
   разница подходов?
2. Где в этой схеме «docker run -p 8081:80» из docker-лабы —
   что теперь играет роль «разных портов для двух экземпляров»?

## Что сдать в отчёте

Скриншоты двух игр, `helm list -n games` до и после uninstall,
ответы из части 5.
