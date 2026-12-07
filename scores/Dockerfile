# Serveur des records du jeu 2048 (image jrgames/2048-scores)
ARG NODE_IMAGE=node:26-alpine
FROM ${NODE_IMAGE}

LABEL org.opencontainers.image.title="2048 scores" \
      org.opencontainers.image.description="Serveur des records du jeu 2048 : HTTP sur le port 3000, records stockés dans Redis (redis:6379)" \
      org.opencontainers.image.licenses="MIT"

WORKDIR /app
# aucune dépendance — npm install est inutile
COPY package.json server.js ./

# l'adresse de Redis est inscrite dans l'image : dans le compose.yaml du projet, la partie Redis s'appelle redis
ENV PORT=3000 \
    REDIS_HOST=redis \
    REDIS_PORT=6379

EXPOSE 3000
USER node

# sans le docker-entrypoint.sh de l'image de base : le programme du conteneur est node lui-même,
# dans docker ps, la colonne COMMAND affiche "node server.js"
ENTRYPOINT []
CMD ["node", "server.js"]
