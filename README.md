# Репозиторий к задаче 2 занятия 6 «Оркестрация кластером Docker контейнеров на примере Docker Swarm»

За основу был взят репозиторий с [домашнего задания занятия 5 «Практическое применение Docker»](https://github.com/pmymaxi/hw_05_repo).

Целью задачи to deploy python-fork в предварительно подготовленный кластер Docker Swarm.

Метод и требование deploy в кластерe с использованием инструмента Docker Swarm, а именно deploy stack, репозиторий с предыдущего домашнего занятия 5 частично не соответствуют требованием. Поэтому сама методика и файлы были изменены. 

## Dockerfile.python
Метод multi-stage, точка входа ENTRYPOINT bash скрипт checkdb.sh на сервисе web. 

Cкрипт проверят состояние сервиса mysql на db контейнере. Если код завершения exit 0, тогда считается проверка пройдённой и скрипт запускает uvicorn и приложение на порту 5000. Данная методика была выбрана из-за отсутствие поддержки Swarm depens-on. 

Данное решение также можно было реализовать с использованием healthcheck в compose файле на сервисе web.
```bash
healthcheck:
test: ["CMD-SHELL", "mysqladmin ping -h db -u <userdb> -p$DB_PASSWORD"]
interval: 10s
timeout: 5s
retries: 5
```
Решение с использованием bash скрипта было выбрано с целю практики ENTRYPOINT и процесса работы написанного скрипта в контейнере.

## compose.yaml 
Данный файл частично переработан под требование Swarm. 

В сервисах web и reverse-proxy были установлены ограничения constraints deploy для запуска на node с ролью worker, c целью практики разграничения управляющей node manager и node worker. Также основанием для разграничение стало решение размещение локального сервиса хранения репозитория local registry. Он необходим для build images и дальнейшего deploy на контейнерах worker. Swarm не поддерживает build в compose файле, он его игнорирует, поэтому образ собираем отдельно с последующем указанием его в compose файле в service db.

Добавлен healthcheck проверки сервиса HAproxy (reverse-proxy) на сервисе ingress-proxy. 

В сервисах reverse-proxy и ingress-proxy переписаны volume bind-mounts на configs с их объявлением, так как bind-mounts в Swarm игнорируется.

Сервис ingress-proxy работает в двух сетях, overlay (backend) для взаимодействия с reverse-proxy по dns имени, необходимо для пересыла запроса на порт 8080 в overlay сети, и порт 8090 опубликован на хосте worker (за пределами Swarm сети) для принимающих запросов за сегментом сети overlay.

На сервисе db установлено ограничение constraints deploy в виде определения роли node.labels.<name_service> == true, на заранее определенной node по label. 
```bash
docker node update --label-add db=true <name_service>
```
Данный сервис будет разворачиваться там где указана роль, в нашем случае на node db. Данное ограничение необходимо для согласованности и целостности данных. Если db будет мигрировать или масштабироваться по кластеру, мы рискуем потерять данные или получить их несогласованность. Можно использовать общее хранилище, но заданием и ресурсами это не предусмотрено.    

Сама концепция тестового стенда и работы приложения домашнего задания 5 не искажена и работает с применением Swarm кластера. Если рассматривать теорему CAP, было выбрано два условия из трех, это Availability (доступность) и Partition tolerance (устойчивость к разделению)

## Deploy 
1. Подготовка local registry. 
- Разворачиваем контейнер из образа registry:2
- Для практического применения, если не нужно настраивать работу registry с TLS, можно добавить параметр взаимодействия Docker c реестром не обеспечивающие безопасность по TLS (HTTPS) в файле конфигурации daemon.json (/etc/docker/ daemon.json). Выполняется на каждой node. 
```json
{
  "insecure-registries": ["IP_local_ registry:5000"]
}
```
Параметры запуска
```bash
docker run -d -p 5000:5000 --name registry registry:2
```

2. Запускаем сборку image с web приложением из Dockerfile.python
```bash
docker build -f Dockerfile.python -t <IP_local_ registry>:5000/web:1.0.0
```
4. Далее отправляем собранный образ в local registry
```bash
docker push <IP_local_ registry>::5000/web:1.0.0
```
- Переименовать образ можно через Docker tag
```bash
docker tag t <IP_local_ registry>:5000/web:1.0.0 <IP_local_ registry>:5000/web:1.0.1
```
4. Запускаем процедуру deploy на Swarm кластере compose файла из текущей директории проекта.
```bash
docker stack deploy --compose-file compose.yaml <name_project> 
```
## Результат вывода stdout
Список участников кластера Swarm

<img width="952" height="325" alt="изображение" src="https://github.com/user-attachments/assets/73baeb32-93d3-45e8-8121-4c55f1089037" />

Общий stdout

<img width="1882" height="1283" alt="изображение" src="https://github.com/user-attachments/assets/174d5070-e0a4-4fc5-9e2c-a3ad9cd16a60" />






