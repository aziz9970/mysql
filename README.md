MySQL Docker

This project demonstrates how to run a MySQL database using Docker.

Dockerfile

```dockerfile
FROM mysql:8.0

LABEL maintainer="Md. Aziz Ansari"

EXPOSE 3306
```

Build Docker Image

```bash
docker build -t simple-mysql:latest .
```

 Verify Docker Image

```bash
docker images
```

 Run MySQL Container

```bash
docker run -d \
--name mysql-server \
-e MYSQL_ROOT_PASSWORD=root123 \
-p 3306:3306 \
simple-mysql:latest
```

Verify Running Container

```bash
docker ps
```

Connect to MySQL

```bash
docker exec -it mysql-server mysql -u root -p
```

Enter the password:

```
root123
```

Verify Databases

```sql
SHOW DATABASES;
```
