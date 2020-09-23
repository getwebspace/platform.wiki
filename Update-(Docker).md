1. Turn off the container

2. Execute:
```bash
docker pull 0x12f/platform:latest
```

3. Check write permissions:
```bash
chmod -R 0666 resource chmod -R 0666 theme chmod -R 0777 var
```

4. Include container

5. Update the database schema:
```bash
docker-compose run platform vendor/bin/doctrine orm:schema-tool:update --force
```

6. Check the write permissions for the database file:
```bash
chmod 0777 var/database.sqlite
```