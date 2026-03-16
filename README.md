# Домашнее задание к занятию 16.4 "`Оркестрация группой Docker контейнеров на примере Docker Compose`" - `Маховский Виктор`

### Инструкция к выполению

1. Для выполнения заданий обязательно ознакомьтесь с [инструкцией](https://github.com/netology-code/devops-materials/blob/master/cloudwork.MD) по экономии облачных ресурсов. Это нужно, чтобы не расходовать средства, полученные в результате использования промокода.
2. Практические задачи выполняйте на личной рабочей станции или созданной вами ранее ВМ в облаке.
3. Своё решение к задачам оформите в вашем GitHub репозитории в формате markdown!!!
4. В личном кабинете отправьте на проверку ссылку на .md-файл в вашем репозитории.

## Задача 1

Сценарий выполнения задачи:
- Установите docker и docker compose plugin на свою linux рабочую станцию или ВМ.
- Если dockerhub недоступен создайте файл /etc/docker/daemon.json с содержимым: ```{"registry-mirrors": ["https://mirror.gcr.io", "https://daocloud.io", "https://c.163.com/", "https://registry.docker-cn.com"]}```
- Зарегистрируйтесь и создайте публичный репозиторий  с именем "custom-nginx" на https://hub.docker.com (ТОЛЬКО ЕСЛИ У ВАС ЕСТЬ ДОСТУП);
- скачайте образ nginx:1.29.0;
- Создайте Dockerfile и реализуйте в нем замену дефолтной индекс-страницы(/usr/share/nginx/html/index.html), на файл index.html с содержимым:
```
<html>
<head>
Hey, Netology
</head>
<body>
<h1>I will be DevOps Engineer!</h1>
</body>
</html>
```
- Соберите и отправьте созданный образ в свой dockerhub-репозитории c tag 1.0.0 (ТОЛЬКО ЕСЛИ ЕСТЬ ДОСТУП). 
- Предоставьте ответ в виде ссылки на https://hub.docker.com/<username_repo>/custom-nginx/general .

### Ответ:

1. Установка Docker Engine на Ubuntu
```
Для установки докера потребуется дополнительно загрузить 4 пакета, а именно:
•	curl — необходим для работы с веб-ресурсами;
•	software-properties-common — пакет для управления ПО с помощью скриптов;
•	ca-certificates — содержит информацию о центрах сертификации;
•	apt-transport-https — необходим для передачи данных по протоколу HTTPS.

# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Для запуск без root
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker

# Проверяем
docker --version
docker compose version

```

![docker-task 1-1](img/HW-16-4-1-1.png)

2. Скачиваем образ nginx:1.29.0
```
docker pull nginx:1.29.0
docker images
```

3. Создайте директорию и index.html
```
mkdir -p ~/custom-nginx && cd ~/custom-nginx

cat > index.html <<'EOF'
<html>
<head>
Hey, Netology
</head>
<body>
<h1>I will be DevOps Engineer!</h1>
</body>
</html>
EOF
```

4. Создайте Dockerfile:
```
# Dockerfile
FROM nginx:1.29.0

# Копируем кастомную страницу в нужную директорию
COPY index.html /usr/share/nginx/html/index.html

# Опционально: метаданные
LABEL maintainer="Viktor M <mbrhard.devops@gmail.com>"
LABEL description="Custom nginx image for Netology task"
```

5. Сборка и тестирование образа
```
docker build -t mbrhard/custom-nginx:1.0.0 .
docker run -d -p 8080:80 --name test-nginx mbrhard/custom-nginx:1.0.0
docker ps
curl http://localhost:8080

# Остановим и удалим
docker stop test-nginx && docker rm test-nginx
```

![docker-task 1-2](img/HW-16-4-1-2.png)

6. Заливка на dockerhub
```
docker login
docker push mbrhard/custom-nginx:1.0.0

# Посмотреть данные подключения
cat ~/.docker/config.json
docker logout
```

![docker-task 1-3](img/HW-16-4-1-3.png)

https://hub.docker.com/repository/docker/mbrhard/custom-nginx/general

---


## Задача 2
1. Запустите ваш образ custom-nginx:1.0.0 командой docker run в соответвии с требованиями:
- имя контейнера "ФИО-custom-nginx-t2"
- контейнер работает в фоне
- контейнер опубликован на порту хост системы 127.0.0.1:8080
2. Не удаляя, переименуйте контейнер в "custom-nginx-t2"
3. Выполните команду ```date +"%d-%m-%Y %T.%N %Z" ; sleep 0.150 ; docker ps ; ss -tlpn | grep 127.0.0.1:8080  ; docker logs custom-nginx-t2 -n1 ; docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html```
4. Убедитесь с помощью curl или веб браузера, что индекс-страница доступна.

В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.

### Ответ:

1. Запустите ваш образ custom-nginx:1.0.0 командой docker run в соответвии с требованиями
```
# --name: имя контейнера
# -d: фон (detached mode)
# -p 127.0.0.1:8080:80: публикация только на localhost:8080
docker run -d \
  --name viktor-m-custom-nginx-t2 \
  -p 127.0.0.1:8080:80 \
  mbrhard/custom-nginx:1.0.0
  
docker ps
```

![docker-task 2-1](img/HW-16-4-2-1.png)

2. Не удаляя, переименуйте контейнер в "custom-nginx-t2"
```
docker rename viktor-m-custom-nginx-t2 custom-nginx-t2
docker ps
```

![docker-task 2-2](img/HW-16-4-2-2.png)

3 - 4. Выполните команду.... Убедитесь с помощью curl или веб браузера, что индекс-страница доступна.
```
date +"%d-%m-%Y %T.%N %Z" ; sleep 0.150 ; docker ps ; ss -tlpn | grep 127.0.0.1:8080 ; docker logs custom-nginx-t2 -n1 ; docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html
curl http://127.0.0.1:8080

```

![docker-task 2-3](img/HW-16-4-2-3.png)

---


## Задача 3
1. Воспользуйтесь docker help или google, чтобы узнать как подключиться к стандартному потоку ввода/вывода/ошибок контейнера "custom-nginx-t2".
2. Подключитесь к контейнеру и нажмите комбинацию Ctrl-C.
3. Выполните ```docker ps -a``` и объясните своими словами почему контейнер остановился.
4. Перезапустите контейнер
5. Зайдите в интерактивный терминал контейнера "custom-nginx-t2" с оболочкой bash.
6. Установите любимый текстовый редактор(vim, nano итд) с помощью apt-get.
7. Отредактируйте файл "/etc/nginx/conf.d/default.conf", заменив порт "listen 80" на "listen 81".
8. Запомните(!) и выполните команду ```nginx -s reload```, а затем внутри контейнера ```curl http://127.0.0.1:80 ; curl http://127.0.0.1:81```.
9. Выйдите из контейнера, набрав в консоли  ```exit``` или Ctrl-D.
10. Проверьте вывод команд: ```ss -tlpn | grep 127.0.0.1:8080``` , ```docker port custom-nginx-t2```, ```curl http://127.0.0.1:8080```. Кратко объясните суть возникшей проблемы.
11. * Это дополнительное, необязательное задание. Попробуйте самостоятельно исправить конфигурацию контейнера, используя доступные источники в интернете. Не изменяйте конфигурацию nginx и не удаляйте контейнер. Останавливать контейнер можно. [пример источника](https://www.baeldung.com/linux/assign-port-docker-container)
12. Удалите запущенный контейнер "custom-nginx-t2", не останавливая его.(воспользуйтесь --help или google)

В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.

### Ответ:

1 - 4.
```
docker attach custom-nginx-t2  
docker ps
docker ps -a
docker start custom-nginx-t2
```
Команда docker attach подключает терминал к основному процессу (PID 1) контейнера Nginx. И если мы завершаем просмотр логов через Ctrl+C или закрываете терминал, Docker отправляет сигнал SIGKILL/SIGTERM основному процессу, из-за чего Nginx останавливается.
Контейнер работает, пока работает его главный процесс.
Видел, что есть возможность завершаем просмотр логов через Ctrl+P... и тогда процесс не будет остановлен, но вот лично у меня не получилось.

![docker-task 3-1](img/HW-16-4-3-1.png)

5 - 10.
```
# Вход в интерактивный терминал с bash
docker exec -it custom-nginx-t2 bash

# Обновим и установим nano
apt update && apt upgrade
apt install nano

# Отредактируем default.conf
nano /etc/nginx/conf.d/default.conf

# Перезапуск nginx
nginx -s reload

curl http://127.0.0.1:81

curl http://127.0.0.1:8080
```

Ну объяснять нечего, Docker по-прежнему направляет трафик с 8080 на 80.

![docker-task 3-2](img/HW-16-4-3-2.png)
 
11 - 12.
```
docker stop custom-nginx-t2

docker run -d \
  --name viktor-m-custom-nginx-t2 \
  -p 127.0.0.1:8080:81 \
  mbrhard/custom-nginx:1.0.0
  
docker rm -f custom-nginx-t2
```

## Задача 4


- Запустите первый контейнер из образа ***centos*** c любым тегом в фоновом режиме, подключив папку  текущий рабочий каталог ```$(pwd)``` на хостовой машине в ```/data``` контейнера, используя ключ -v.
- Запустите второй контейнер из образа ***debian*** в фоновом режиме, подключив текущий рабочий каталог ```$(pwd)``` в ```/data``` контейнера. 
- Подключитесь к первому контейнеру с помощью ```docker exec``` и создайте текстовый файл любого содержания в ```/data```.
- Добавьте ещё один файл в текущий каталог ```$(pwd)``` на хостовой машине.
- Подключитесь во второй контейнер и отобразите листинг и содержание файлов в ```/data``` контейнера.


В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.

### Ответ:

1 - 2. Запускаем контейнер из образа ***centos*** и ***debian***
```
# Посмотреть текущий каталог
pwd

# Запуск CentOS в фоновом режиме с монтированием текущей директории в /data
# sleep infinity - Контейнер не завершится сразу, а будет "висеть" в фоне
docker run -d \
  --name centos-vol \
  -v "$(pwd)":/data \
  centos:7 \
  sleep infinity

# Запуск Debian
docker run -d \
  --name debian-vol \
  -v "$(pwd)":/data \
  debian:latest \
  sleep infinity
  
docker ps
```

![docker-task 4-1](img/HW-16-4-4-1.png)

3. Подключитесь к первому контейнеру и добавляем файл
```
docker exec -it centos-vol bash

echo "Created from CentOS container" > /data/from_centos.txt

exit
  
docker ps
```

![docker-task 4-2](img/HW-16-4-4-2.png)


4 - 5. Добавьте ещё один файл в текущий каталог и смотрим его в data второй машины
```
echo "Created on host machine" > "$(pwd)/from_host.txt"

tree

docker exec -it debian-vol bash
```

![docker-task 4-3](img/HW-16-4-4-3.png)

---


## Задача 5

1. Создайте отдельную директорию(например /tmp/netology/docker/task5) и 2 файла внутри него.
"compose.yaml" с содержимым:
```
version: "3"
services:
  portainer:
    network_mode: host
    image: portainer/portainer-ce:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```
"docker-compose.yaml" с содержимым:
```
version: "3"
services:
  registry:
    image: registry:2

    ports:
    - "5000:5000"
```

И выполните команду "docker compose up -d". Какой из файлов был запущен и почему? (подсказка: https://docs.docker.com/compose/compose-application-model/#the-compose-file )

2. Отредактируйте файл compose.yaml так, чтобы были запущенны оба файла. (подсказка: https://docs.docker.com/compose/compose-file/14-include/)

3. Выполните в консоли вашей хостовой ОС необходимые команды чтобы залить образ custom-nginx как custom-nginx:latest в запущенное вами, локальное registry. Дополнительная документация: https://distribution.github.io/distribution/about/deploying/
4. Откройте страницу "https://127.0.0.1:9000" и произведите начальную настройку portainer.(логин и пароль адмнистратора)
5. Откройте страницу "http://127.0.0.1:9000/#!/home", выберите ваше local  окружение. Перейдите на вкладку "stacks" и в "web editor" задеплойте следующий компоуз:

```
version: '3'

services:
  nginx:
    image: 127.0.0.1:5000/custom-nginx
    ports:
      - "9090:80"
```
6. Перейдите на страницу "http://127.0.0.1:9000/#!/2/docker/containers", выберите контейнер с nginx и нажмите на кнопку "inspect". В представлении <> Tree разверните поле "Config" и сделайте скриншот от поля "AppArmorProfile" до "Driver".

7. Удалите любой из манифестов компоуза(например compose.yaml).  Выполните команду "docker compose up -d". Прочитайте warning, объясните суть предупреждения и выполните предложенное действие. Погасите compose-проект ОДНОЙ(обязательно!!) командой.

В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод, файл compose.yaml , скриншот portainer c задеплоенным компоузом.

### Ответ:

1. Создадим файлы и выполним команду "docker compose up -d"

Будет использован файл compose.yaml. Приоритет поиска: (compose.yaml, compose.yml, docker-compose.yaml, docker-compose.yml)
```
tree
docker compose up -d
```

![docker-task 5-1](img/HW-16-4-5-1.png)

2. Отредактируем файл compose.yaml

```
version: "3"

include:
  - docker-compose.yaml

services:
  portainer:
    network_mode: host
    image: portainer/portainer-ce:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

![docker-task 5-2](img/HW-16-4-5-2.png)

3. Выполните в консоли вашей хостовой ОС необходимые команды чтобы залить образ custom-nginx как custom-nginx:latest

Образ мы уже заливали
```
# Тагим образ как latest для локального реестра
docker tag mbrhard/custom-nginx:1.0.0 127.0.0.1:5000/custom-nginx:latest

docker push 127.0.0.1:5000/custom-nginx:latest
```

![docker-task 5-3](img/HW-16-4-5-3.png)

4 - 6. Выполнить действия

![docker-task 5-4](img/HW-16-4-5-4.png)

7. Удалите любой из манифестов

Docker Compose обнаружил файл с поддерживаемым именем (docker-compose.yaml), но не нашёл файл с наивысшим приоритетом (compose.yaml). Compose автоматически выбирает первый доступный файл, но сообщает о своем выборе.
```
rm compose.yaml

docker compose up -d

docker compose -f docker-compose.yaml down

docker rm -f $(docker ps -aq)
```

![docker-task 5-5](img/HW-16-4-5-5.png)

### Правила приема

Домашнее задание выполните в файле readme.md в GitHub-репозитории. В личном кабинете отправьте на проверку ссылку на .md-файл в вашем репозитории.

---


