# FROM debian:stable-slim

# LABEL version = "1.0" maintainer = "Machiavelli"

# ARG APT_FLAGS="-q -y"

# ARG DOCUMENTROOT="/var/www/html"

# RUN apt-get update && apt-get install ${APT_FLAGS} \
#     apache2 

# RUN apt-get install ${APT_FLAGS} \
#     mariadb-server 

# COPY db/articles.sql /

# RUN apt-get install ${APT_FLAGS} \
#     php && rm -rf ${DOCUMENTROOT}/index.html && apt-get autoclean> /dev/null

#couche os
FROM debian:stable-slim
#FIN couche os
 
#METADATA
LABEL version="1.0" maintainer="moi"
 
 
#variables temporaires
ARG APT_FLAGS="-q -y"
ARG DOCUMENTROOT="/var/www/html"
 
#couche apache
RUN apt-get update -y && \
    apt-get install ${APT_FLAGS} apache2
#fin couche apache
 
#mysql
RUN apt-get install ${APT_FLAGS} mariadb-server
COPY db/articles.sql /
 
#couche php
RUN apt-get install ${APT_FLAGS} \
    php-mysql \
    php && \
    rm -rf ${DOCUMENTROOT}/index.html && \
    apt-get autoclean -y
 
COPY app ${DOCUMENTROOT}
#fin couche php
 
#ouverture port http
EXPOSE 80
 
WORKDIR ${DOCUMENTROOT}
 
#demarrage services
ENTRYPOINT service mariadb start && mysql < /articles.sql && apache2ctl -D FOREGROUND