##### Содержание  
[Подготовка сервера](#prepare)  
[Переменные окружения](#env)  
[Установка движка](#installing)  

<a name="prepare"><h2>Подготовка сервера</h2></a>

1. Обновите существующий список пакетов:
```bash
apt update
```

2. Установите несколько необходимых пакетов:
```bash
apt install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
```

3. Добавьте ключ GPG для официального репозитория Docker в вашу систему:

**Debian**
```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
```
**Ubuntu**
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

4. Добавьте репозиторий Docker в источники APT:

**Debian**
```bash
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
```
**Ubuntu**
```bash
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

5. Еще раз обновите базу данных пакетов:
```bash
apt update
```

6. Установите Docker и Docker Compose:
```bash
apt install docker-ce docker-ce-cli docker-compose
```

<a name="env"><h2>Переменные окружения</h2></a>
`DEBUG` - режим отладки;  
`SALT` - секретная комбинация для безопасности;  
`SIMPLE_ORDER_SERIAL` - упрощенный идентификатор заказа;  
`SIMPLE_PHONE_CHECK` - упрощенная проверка телефона;  
`DATABASE` - DSN для подключения к базе данных;  
`SENTRY` - DSN для [Sentry.io](https://sentry.io);  

<a name="installing"><h2>Установка движка</h2></a>

1. Cклонируйте репозиторий-шаблон:
```bash
git clone https://github.com/0x12f/platform-template.git mysite
```
_Обратите внимание, что `mysite` должно быть изменено на удобное название._

2. Установите права для записи:
```bash
chmod -R 0777 plugins
chmod -R 0777 resource
chmod -R 0777 theme
chmod -R 0777 var
```

3. Запустите контейнер:
```bash
docker run --detach \
--name mysite \
--publish 80:80 \
--restart always \
--volume $PWD/resource:/var/container/public/resource:ro \
--volume $PWD/theme:/var/container/theme:ro \
--volume $PWD/var:/var/container/var:rw \
--volume $PWD/var/upload:/var/container/public/uploads:rw \
0x12f/platform:latest
```
Или модифицируйте файл `docker-compose.yml` под свои нужды.

4. Инициализируйте схему базы данных:
```bash
docker-compose run platform vendor/bin/doctrine orm:schema-tool:create
```

5. Установите права для записи на файл базы данных:
```bash
chmod 0777 var/database.sqlite
```

6. **Опционально!**
Добавьте пользователя с правами администратора:

insert session:
```bash
docker-compose run platform vendor/bin/doctrine dbal:run-sql "INSERT INTO user_session (uuid) VALUES ('00000000-0000-0000-0000-000000000000');"
```

insert user:
```bash
docker-compose run platform vendor/bin/doctrine dbal:run-sql "INSERT INTO user (uuid, username, email, password, status, level) VALUES ('00000000-0000-0000-0000-000000000000', 'admin', 'admin@example.com', '4b60602435c81eca6516601b68219c37f93de49c1192660aaa16066070e23b352fb0578b30cb588bb416b5138f03511a809f8b6610d20d90bf72d2a4d9e9548e06cd3eec8ed6', 'work', 'admin');"
```
