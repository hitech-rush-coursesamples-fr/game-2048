# 2048 avec tableau des records

Le casse-tête 2048 dans le navigateur, avec un tableau des records commun : joue avec tes collègues pendant la pause déjeuner et découvre qui marquera le plus de points. Les tuiles se déplacent avec les flèches du clavier ou d'un glissement du doigt, et les nombres identiques s'additionnent. Après la partie, saisis ton nom : ton résultat entrera dans le tableau.

Le projet se compose de trois parties :

- `web` — la page du jeu, servie par le serveur web nginx ;
- `scores` — le serveur des records en Node.js : il reçoit les points après chaque partie et renvoie les meilleurs ;
- `redis` — le stockage des records, Redis ; seul `scores` communique avec lui.

## Lancement avec Docker

### Prérequis

- Docker Desktop (sous Linux, Docker Engine avec Docker Compose) ;
- 1 Go de mémoire libre.

### Lancement

Exécute `docker compose up` dans le dossier du projet et ouvre http://localhost:8080 dans le navigateur

Pour garder le terminal libre, lance le projet en arrière-plan : `docker compose up -d`.

### Arrêt

Pour arrêter le projet et supprimer ses conteneurs : `docker compose down` dans le dossier du projet.

Les records sont stockés dans le conteneur `redis`. Après un arrêt avec le bouton Stop de Docker Desktop ou la commande `docker compose stop`, le tableau est conservé jusqu'au prochain lancement ; après `docker compose down`, il repart de zéro.

## Lancement sans Docker

1. Installe Node.js 24 ou une version plus récente.
2. Installe Redis 8 et lance-le sur le port 6379.
3. Crée le fichier de configuration du serveur des records : copie `scores/.env.example` vers `scores/.env` et corrige-y l'adresse de Redis s'il ne tourne pas sur cet ordinateur.
4. Lance le serveur des records : dans le dossier `scores`, exécute `node --env-file=.env server.js`. Il répond par la ligne `Scores server listening on port 3000`.
5. Sers le dossier `web/html` avec n'importe quel serveur web sur le port 8080, par exemple nginx avec la configuration de `web/default.conf`.
6. Ouvre http://localhost:8080 dans le navigateur

## Fonctionnement

La page du jeu s'adresse au serveur des records sur le même ordinateur, sur le port 3000 : c'est pourquoi `scores` a un port ouvert vers l'extérieur, et `redis` non. Le serveur des records trouve le stockage par son nom, `redis` : c'est le nom de cette partie dans `compose.yaml`.

Adresses du serveur des records :

- `GET /scores` — les dix meilleurs résultats, par exemple `[{"name":"Anna","score":2048}]` ;
- `POST /scores` avec le corps `{"name":"Anna","score":2048}` — enregistrer un résultat ; dans le tableau, chaque joueur ne garde que son meilleur.

Les images `jrgames/2048-web` et `jrgames/2048-scores` sont construites à partir des dossiers `web` et `scores`.

## Licence

MIT, le texte se trouve dans le fichier `LICENSE`.
