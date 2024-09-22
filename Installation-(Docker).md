##### Table of Contents  
[Preparing the server](#prepare)  
[Environment variables](#env)  
[Installing the engine](#installing)  

<a name="prepare"><h2>Preparing the server</h2></a>

1. Update your existing package list:
```bash
sudo apt update
```

2. Install several required packages:
```bash
sudo apt install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
```

3. Add the GPG key for the official Docker repository to your system:

**Debian**
```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
```
**Ubuntu**
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

4. Add the Docker repository to your APT sources:

**Debian**
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
```
**Ubuntu**
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

5. Update the package database again:
```bash
sudo apt update
```

6. Install Docker and Docker Compose:
```bash
sudo apt install docker-ce docker-ce-cli docker-compose
```

<a name="env"><h2>Environment variables</h2></a>
`DEBUG` - debug mode (boolean);  
`TZ` - timezone offset (string);  
`SIMPLE_PHONE_CHECK` - simplified phone check (boolean);  
`DATABASE` - DSN connecting to the database (string);

<a name="installing"><h2>Installing the platform</h2></a>

1. Clone the template repository:
```bash
git clone https://github.com/getwebspace/platform-template.git mysite
```
_Note: `mysite` should be changed to a convenient name._

2. Set write permissions:
```bash
chmod -R 0777 plugin
chmod -R 0777 resource 
chmod -R 0777 theme 
chmod -R 0777 var
```

3. Start the container manual:
```bash
docker run --detach \
--name mysite \
--publish 80:80 \
--restart always \
--volume $PWD/plugin:/var/container/plugin:ro \
--volume $PWD/resource:/var/container/public/resource:ro \
--volume $PWD/theme:/var/container/theme:ro \
--volume $PWD/var:/var/container/var:rw \
--volume $PWD/var/upload:/var/container/public/uploads:rw \
getwebspace/platform:latest
```
Or modify the `docker-compose.yml` file to suit your needs.

4. Initialize the database and create a user with administrator rights:
 - Open the system page of the site in a browser (eg. `https://example.com/cup/system`);
 - Enter your user details and take action.
