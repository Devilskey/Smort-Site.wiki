# How to install

Install Ubuntu from microsoft store.

Read documentation:
https://docs.docker.com/desktop/install/windows-install/

We are going to use the following docker images this project.

- Mysql.

When there are docker images of the site and the api they can be added to the docker compose.

```.yml
version: '3'
services:
  database:
    container_name: Smort_Database
    image: "mysql"
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: SmortTestDb
    ports:
      - "3306:3306"
    restart: always

```

(‼️ list wil be updated)
