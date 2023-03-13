**scrapy_tutorial/Dockerfile**
```
FROM python:3.10

# Set working directory
WORKDIR /app

# Copy project files to working directory
COPY . .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Expose port for MySQL
EXPOSE 3306

# Set environment variables
ENV MYSQL_HOST 172.17.0.1
ENV MYSQL_USER root
ENV MYSQL_PASSWORD root
ENV MYSQL_DATABASE scraped_data
```
The docker image is based on the official Python 3.10 image from Docker Hub.

The Dockerfile sets the working directory to /app using the WORKDIR command, and then copies the entire project directory into the image using the COPY command.

The image is then configured to install the dependencies listed in the requirements.txt file using the RUN pip install command. The --no-cache-dir option tells pip not to use the cache directory during the installation process.

The EXPOSE command is used to expose port 3306, which is the default port for MySQL. This does not actually publish the port; it is just a way to document which ports are intended to be used by the container.

Finally, the image sets environment variables using the ENV command. The variables are used to specify the MySQL host, user, password, and database name that the application will use.

***
**scrapy_tutorial/docker-compose.yml**
```
version: '3'

services:
  scrapy:
    build: .
    volumes:
      - .:/app
    environment:
      MYSQL_HOST: mysql
      MYSQL_USER: root
      MYSQL_PASSWORD: root
      MYSQL_DATABASE: scraped_data
    depends_on:
      - mysql
    command: tail -f /dev/null

  mysql:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: scraped_data
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"

volumes:
  mysql_data:

```
This is a Docker Compose file, which is used to define and run multi-container Docker applications.

The file defines two services, scrapy and mysql.

The scrapy service is defined by the following properties:

* build: . specifies that the service should be built from the Dockerfile in the current directory.
* volumes: - .:/app mounts the current directory as a volume inside the container at the /app directory.
* environment: ... sets the environment variables that the Python application needs to connect to the MySQL database.
* depends_on: - mysql specifies that the mysql service needs to be running before the scrapy service can start.
* command: tail -f /dev/null overrides the default command specified in the Dockerfile with a command that does nothing, so that the container will continue running even after the application has finished executing.

The mysql service is defined by the following properties:

* image: mysql:5.7 specifies that the service should use the official MySQL 5.7 image from Docker Hub.
* environment: ... sets the environment variables needed to configure the MySQL instance.
* volumes: - mysql_data:/var/lib/mysql mounts a volume named mysql_data to persist the MySQL data files.
* ports: - "3306:3306" publishes the MySQL port on the host machine.
Finally, the file defines a volume named mysql_data to persist the data used by the mysql service.