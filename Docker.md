# How to install

Install Ubuntu from microsoft store.

Read documentation:
https://docs.docker.com/desktop/install/windows-install/

We are going to use the following docker images this project.

- Mysql.
- ghcr.io/devilskey/smort-api:latest

When there are docker images of the site and the api they can be added to the docker compose.

```yml
version: '3'
services:
  api:
      container_name: Smort-Api
      image: "ghcr.io/devilskey/smort-api:latest"
      ports:
        - "5244:443"
        - "7244:80"
      restart: always
  db:
    container_name: Smort-Database
    image: "mysql"
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: SmortTestDb
    ports:
      - "3306:3306"
    restart: always
```

when the api launches for the first time it gives 3 errors. Reasons are: Cannot connect to the database. BlackList.json is not found. when container is deleted the blacklist.json is removed. 

(‼️ list wil be updated)
