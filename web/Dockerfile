# Page du jeu 2048 (image jrgames/2048-web) : nginx sert le jeu — HTML, styles et script
ARG NGINX_IMAGE=nginx:1.29-alpine
FROM ${NGINX_IMAGE}

LABEL org.opencontainers.image.title="2048 web" \
      org.opencontainers.image.description="Page du jeu 2048 avec tableau des records (nginx, port 80) ; les records sont gérés par le serveur des records sur le port 3000 du même ordinateur" \
      org.opencontainers.image.licenses="MIT"

COPY nginx.conf /etc/nginx/nginx.conf
COPY default.conf /etc/nginx/conf.d/default.conf
COPY html/ /usr/share/nginx/html/

# le port 80, la commande et docker-entrypoint.sh viennent de nginx:alpine
