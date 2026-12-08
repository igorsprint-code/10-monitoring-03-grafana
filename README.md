# Домашнее задание к занятию 14 «Средство визуализации Grafana» Дедяхин Игорь


## Обязательные задания

### Задание 1

1. Используя директорию [help](./help) внутри этого домашнего задания, запустите связку prometheus-grafana.
1. Зайдите в веб-интерфейс grafana, используя авторизационные данные, указанные в манифесте docker-compose.
1. Подключите поднятый вами prometheus, как источник данных.
1. Решение домашнего задания — скриншот веб-интерфейса grafana со списком подключенных Datasource.


### Решение

1. Связка prometheus-grafana запущена:

![compose_up](screenshots/1.png)

2. Веб-интерфейс grafana:

![compose_up](screenshots/2.png)

3. Подключаем prometheus, как источник данных:

![compose_up](screenshots/3.png)

Список подключенных Datasource:

![compose_up](screenshots/4.png)




## Задание 2

Изучите самостоятельно ресурсы:

1. [PromQL tutorial for beginners and humans](https://valyala.medium.com/promql-tutorial-for-beginners-9ab455142085).
1. [Understanding Machine CPU usage](https://www.robustperception.io/understanding-machine-cpu-usage).
1. [Introduction to PromQL, the Prometheus query language](https://grafana.com/blog/2020/02/04/introduction-to-promql-the-prometheus-query-language/).

Создайте Dashboard и в ней создайте Panels:

- утилизация CPU для nodeexporter (в процентах, 100-idle);
- CPULA 1/5/15;
- количество свободной оперативной памяти;
- количество места на файловой системе.

Для решения этого задания приведите promql-запросы для выдачи этих метрик, а также скриншот получившейся Dashboard.


### Решение

Утилизация CPU для nodeexporter (в процентах, 100-idle);

![cpu](screenshots/5.png)

CPULA 1/5/15:

![CPULA](screenshots/6.png)

количество свободной оперативной памяти:

![mem](screenshots/7.png)

количество места на файловой системе:


![fs](screenshots/8.png)

Итоговый дашборд:

![fs](screenshots/9.png)

## Задание 3

1. Создайте для каждой Dashboard подходящее правило alert — можно обратиться к первой лекции в блоке «Мониторинг».
1. В качестве решения задания приведите скриншот вашей итоговой Dashboard.


### Решение

Дашборд с алертами

![fs](screenshots/10.png)

## Задание 4

1. Сохраните ваш Dashboard.Для этого перейдите в настройки Dashboard, выберите в боковом меню «JSON MODEL». Далее скопируйте отображаемое json-содержимое в отдельный файл и сохраните его.
1. В качестве решения задания приведите листинг этого файла.

### Решение

Дашборд сохранен в [dashboard.json](dashboard.json)



