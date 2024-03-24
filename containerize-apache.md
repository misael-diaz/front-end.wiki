Dockerfile:

```
FROM alpine:latest
RUN apk add git apache2 --no-cache
RUN rm /var/www/localhost/htdocs/index.html
RUN git clone https://github.com/misael-diaz/front-end.git /var/www/localhost/htdocs
ADD ./assets /var/www/localhost/htdocs
CMD httpd -D FOREGROUND
```

build the image (we are assuming that the Dockerfile and assets directory are at the same level): 

```sh
docker build -t apache .
```

and start the apache server:

```sh
docker container run -dit -p 8081:80 --name http-server apache
```

if you ever need to login to the server do so via the following command:

```sh
docker container exec -it http-server /bin/sh
```