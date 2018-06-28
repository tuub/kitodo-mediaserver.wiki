## Prerequisites

* Linux operating system (tested on Ubuntu 16.04 and 18.04)
* Docker

## Install

The Mediaserver Docker image contains everything you need for running the Mediaserver except the database. You can use an already existing database or run a new database container explicitly for Mediaserver.

By default the fileserver listens on port 8980 and the UI on port 8981.

### Using docker-compose

Docker-compose bundles the steps needed to run multiple docker containers with there settings and links in a simple YAML file. This is a sample configuration using the Mediaserver and a MySQL database.

* Change the username and password for your database!
* You need to configure the volumes to your needs to make the data persistent.
* `MS_CREATE_TABLES=1` creates the database tables. Remove this variable afterwards.

For more information how to configure the Mediaserver see [[Install manually]] and [[Configuration file]].

```yaml
version: "2.2"

services:

  mediaserver:
    image: kitodo-mediaserver:1.0-SNAPSHOT
    ports:
      - 8980:8980
      - 8981:8981
    volumes:
      # the configuration is stored in /usr/local/kitodo-mediaserver/config
      - /usr/local/kitodo-mediaserver/config:/usr/local/kitodo-mediaserver/config
      - /srv/kitodo/mediaserver/cache
      - /srv/kitodo/mediaserver/hotfolder
      - /srv/kitodo/mediaserver/importing
      - /srv/kitodo/mediaserver/import_error
    depends_on:
      database:
        condition: service_healthy
    environment:
      # MS_CREATE_TABLES=1 - create the database tables
      - MS_CREATE_TABLES=1

  database:
    image: mysql:5.7
    healthcheck:
      test: ["CMD", "mysqladmin" ,"ping", "-h", "localhost"]
      timeout: 20s
      retries: 10
    volumes:
      - /var/lib/mysql
    environment:
      - MYSQL_DATABASE=mediaserver
      - MYSQL_USER=kitodo
      - MYSQL_PASSWORD=kitodo
      - MYSQL_RANDOM_ROOT_PASSWORD=yes

#  phpmyadmin:
#    image: phpmyadmin/phpmyadmin
#    depends_on:
#      - database
#    environment:
#      PMA_HOST: database
#      PMA_PORT: 3306
#    ports:
#      - '8080:80'
```