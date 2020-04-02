1. Выключите контейнер

2. Выполните:
```bash
docker pull 0x12f/platform:latest
```

3. Проверьте права для записи:
```bash
chmod -R 0666 resource chmod -R 0666 theme chmod -R 0777 var
```

4. Включите контейнер

5. Обновите схему базы данных:
```bash
docker-compose run platform vendor/bin/doctrine orm:schema-tool:update --force
```

6. Проверьте права для записи на файл базы данных:
```bash
chmod 0777 var/database.sqlite
```