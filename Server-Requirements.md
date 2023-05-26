##### Table of Contents  
[Server Requirements (Docker)](#spec-docker)  
[Server Requirements (Manual)](#spec-manual)  
[Cloud servers](#server-recommendation) 

<a name="spec-docker"><h2>Server Requirements (Docker)</h2></a>

* Linux: Ubuntu/Debian
* RAM: 128MB+
* HDD: 1GB+
* Docker: +

<a name="spec-manual"><h2>Server Requirements (Manual)</h2></a>

* Web-server: Nginx
* PHP: v8.1 (php8.1-cli php8.1-common php8.1-curl php8.1-gd php8.1-intl php8.1-mbstring php8.1-opcache php8.1-readline php8.1-soap php8.1-xml php8.1-yaml php8.1-zip [php8.1-mysql php8.1-sybase])
* Database: PDO-compliant (SQLite, MySQL/MariaDB, MSSQL)
* Composer: +
* Redis: +

The detailed setting can be seen in the file [Dockerfile](https://github.com/0x12f/docker-service/blob/master/Dockerfile) container.

<a name="server-recommendation"><h2>Cloud servers</h2></a>

|        #        |                                                                                                                     digitalocean |
|:---------------:|---------------------------------------------------------------------------------------------------------------------------------:|
|    Location     | Amsterdam, Netherlands/Bangalore, India/Frankfurt, Germany/London, UK/New York, USA/San Francisco, USA/Toronto, Canada/Singapore |
|       CPU       |                                                                                                                           1 Core |
|       RAM       |                                                                                                                           512 MB |
|       SSD       |                                                                                                                            10 GB |
|      Other      |                                   Database, Unlimited storage, Backup, Snapshots DNS, Load balancers, Firewalls, Monitoring, API |
| Price per month |                                                                                                                            4 USD |
|      Link       |                                                                                   [DigitalOcean](https://m.do.co/c/742331c6c425) |
