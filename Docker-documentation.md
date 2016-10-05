# Docker documentation

This page explains the Docker configuration used in this project.

## Dockerfile

In this section, we'll explain the Dockerfile

```Dockerfile
FROM ubuntu:12.04
```

We're using the Ubuntu 12.04 base image.

```Dockerfile
MAINTAINER Guillaume Petitpierre
```

This line describes the image's maintainer, which is me.

```Dockerfile
RUN apt-get update
```

Updates the Ubuntu's repository

```Dockerfile
EXPOSE 5000
```

This line tells Docker that the container uses the port 5000.

```Dockerfile
RUN apt-get -y install nginx php5-fpm php5-cli php5-mcrypt git
```

Installing required packages

```Dockerfile
RUN mkdir -p /var/www/laravel
```

Creates the working directory

```Dockerfile
ADD ./configs/nginx /etc/nginx/sites-available/default
```

Pushing the nginx's configuration into the container

```Dockerfile
RUN sed -i -e 's/;cgi.fix_pathinfo=0/cgi.fix_pathinfo=1/g' /etc/php5/fpm/php.ini
RUN sed -i -e 's/listen = 127.0.0.1:9000/listen = \/var\/run\/php5-fpm.sock/g' /etc/php5/fpm/pool.d/www.conf
```

Modifying some configuration files with sed's magic.

```Dockerfile
RUN mkdir -p /opt/scripts
ADD ./configs/start.sh /opt/scripts/start.sh
```

Creating directory and pushing the start script.

```Dockerfile
ADD ./code /var/www/laravel
```

Pushing the code in the container

## start.sh

```sh
#!/bin/sh
service php5-fpm start
service nginx start
tail -f /dev/null
```

This script starts the container's services, and uses a little trick to keep the container alive.

## launch.sh

```sh
#!/bin/sh
echo "Killing container..."
docker kill devenv &> /dev/null
echo "Removing container..."
docker rm devenv &> /dev/null
echo "Building container..."
docker build -t dlm3-laravel . &> /dev/null
docker run --name devenv -d -p 5000:5000 dlm3-laravel sh /opt/scripts/start.sh &> /dev/null
echo "Container started. Access on http://localhost:5000"
```

This scripts kills and removes the container (Useful if it's running), rebuilds the container and starts it.

All the commands' output is trashed to keep your console clean.

# nginx Configuration

```
server {
        listen   5000 default_server;

        root /var/www/laravel/public/;
        index index.php index.html index.htm;

        location / {
             try_files $uri $uri/ /index.php$is_args$args;
        }

        # pass the PHP scripts to FastCGI server listening on /var/run/php5-fpm.sock
        location ~ \.php$ {
                try_files $uri /index.php =404;
                fastcgi_pass unix:/var/run/php5-fpm.sock;
                fastcgi_index index.php;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                include fastcgi_params;
        }
}
```

This is the default configuration file for nginx to use Laravel.

The only change is the listening port, changed from 80 to 5000.
