# IRC Stack Demo

Ce dépôt permet d'assembler une stack Docker avec :
- **Ergo** en tant que serveur IRC,
- **The Lounge** en client web,
- **Caddy** comme reverse proxy HTTPS.

## Prérequis
- Docker + Docker Compose v2 installés.
- Ajouter `chat.example.com` (ou `chat.localhost`) à votre fichier `hosts`, par exemple `127.0.0.1 chat.example.com`, afin que le navigateur pointe vers la stack locale.

## Mise en route rapide
```bash
docker compose up -d
```
Lors du premier démarrage, chaque service initialise ses données dans des volumes nommés : Ergo crée sa base et ses certificats, The Lounge prépare son dossier utilisateur et Caddy génère une AC interne.

## Accéder au chat
- **Depuis un navigateur :** aller sur `https://chat.example.com` (ou `https://chat.localhost`). Caddy émet un certificat local ; acceptez l’avertissement si votre navigateur n’a pas encore confiance dans l’AC interne.
- **Depuis un client IRC classique :**
  - Serveur : `irc.example.com`
  - Ports : `6697` (TLS recommandé) ou `6667` (ok pour tests)
  - Canal de bienvenue : `#general`
  - L’inscription de comptes est activée via NickServ, ce qui permet de garder son pseudo.

## Arrêt
- `docker compose down` pour arrêter la stack.
- `docker compose down -v` pour tout arrêter **et** supprimer les volumes.



private to public from code.up8.edu/
