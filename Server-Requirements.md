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
* PHP: v8.2 (php8.2-cli php8.2-common php8.2-curl php8.2-gd php8.2-intl php8.2-mbstring php8.2-opcache php8.2-readline php8.2-soap php8.2-xml php8.2-yaml php8.2-zip)
* Database: PDO-compliant (SQLite, MySQL/MariaDB, MSSQL)
* Composer: +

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
