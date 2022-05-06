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
* PHP: v8.1 + zip + opcache + gd + imagick + gettext + mbstring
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
