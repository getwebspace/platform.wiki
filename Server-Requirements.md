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

* Web-server: Nginx + Push Stream Module
* PHP: v8.1 (php8.1-cli php8.1-common php8.1-curl php8.1-gd php8.1-intl php8.1-mbstring php8.1-opcache php8.1-readline php8.1-soap php8.1-xml php8.1-yaml php8.1-zip [php8.1-mysql php8.1-sybase])
* Database: PDO-compliant (SQLite, MySQL/MariaDB)
* Composer: +
* Redis: +

The detailed setting can be seen in the file [Dockerfile](https://github.com/0x12f/docker-service/blob/master/Dockerfile) container.

<a name="server-recommendation"><h2>Cloud servers</h2></a>

|        #        |             vds.selectel.ru             |                                                           digitalocean                                                           |
|:---------------:|:---------------------------------------:|:--------------------------------------------------------------------------------------------------------------------------------:|
|     Location    | Moscow, Russia/Saint-Petersburg, Russia | Amsterdam, Netherlands/Bangalore, India/Frankfurt, Germany/London, UK/New York, USA/San Francisco, USA/Toronto, Canada/Singapore |
|       CPU       |                  1 Core                 |                                                              1 Core                                                              |
|       RAM       |                  512 MB                 |                                                               1 GB                                                               |
|       SSD       |                  20 GB                  |                                                               25 GB                                                              |
|      Other      |       Backup, DNS, Live Stat, API       |                  Database, Unlimited storage, Backup, Snapshots DNS, Load balancers, Firewalls, Monitoring, API                  |
| Price per month |                 200 RUB                 |                                                               5 USD                                                              |
|       Link      |      [vds.selectel.ru](https://vds.selectel.ru)     |                                          [DigitalOcean](https://m.do.co/c/742331c6c425)                                          |
