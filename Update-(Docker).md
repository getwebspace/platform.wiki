1. Turn off the container

2. Execute:
```bash
docker pull getwebspace/platform:latest
```

3. Check write permissions:
```bash
chmod -R 0777 plugin 
chmod -R 0777 resource 
chmod -R 0777 theme 
chmod -R 0777 var
```

4. Include container

5. Update the database:
 - Open the system page of the site in a browser (eg. `https://example.com/cup/system`);
 - Check your user details and take action.
