##### Table of Contents  
[Server Requirements (Docker)](#spec-docker)  
[Server Requirements (Manual)](#spec-manual)  
[Cloud servers](#server-recommendation) 

<a name="spec-docker"><h2>Server Requirements (Docker)</h2></a>

* Linux: Ubuntu/Debian
* RAM: 64MB+
* HDD: 500MB+
* Docker: +

<a name="spec-manual"><h2>Server Requirements (Manual)</h2></a>

* Web-server: Nginx
* PHP: v8.3 (php8.3-cli php8.3-common php8.3-curl php8.3-gd php8.3-intl php8.3-mbstring php8.3-opcache php8.3-readline php8.3-xml php8.3-zip)
* Database: PDO-compliant (SQLite, MySQL/MariaDB, MSSQL)
* Composer: +

The detailed setting can be seen in the file [Dockerfile](https://github.com/getwebspace/platform/blob/master/docker/Dockerfile) container.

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
