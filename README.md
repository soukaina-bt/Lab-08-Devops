# Lab 08 : Prise en main de Docker

Ce dépôt contient mon rapport du Lab 08 sur Docker.
Dans ce TP, nous avons découvert les commandes de base de Docker et testé chacune d'elles avec une capture d'écran.

## Contenu du dépôt

- `Lab08-Docker-rapport.docx` : le rapport avec toutes les captures d'écran et une phrase d'explication pour chacune.
- `README.md` : ce fichier.

## Ce qu'on a fait dans le lab

1. Installer Docker et vérifier la version (`docker --version`, `docker info`)
2. Chercher et télécharger une image Nginx (`docker search`, `docker pull`)
3. Lancer un conteneur (`docker run`, `--name`)
4. Lancer un conteneur en arrière-plan (`-d`) et vérifier avec `docker ps`
5. Gérer les conteneurs (`docker ps -a`, `stop`, `start`, `rm -f`)
6. Lister les images (`docker images`)
7. Publier des ports (`-p 8083:80`, `-P`)
8. Garder les données avec un volume (`docker volume create`, `-v`, `docker cp`) et un bind mount
9. Utiliser les variables d'environnement (`-e`), `docker inspect`, `docker logs` et `docker exec`

## Environnement

- Système : Windows avec Docker Desktop (WSL 2)
- Image utilisée : `nginx:latest`

## Ce que j'ai appris

- Une **image** est un modèle en lecture seule, et un **conteneur** est une instance de cette image.
- On peut lancer un conteneur au premier plan ou en arrière-plan (`-d`).
- Le port d'un conteneur n'est accessible depuis le navigateur que si on le publie avec `-p`.
- Les données d'un conteneur disparaissent avec lui, sauf si on utilise un volume.
- `docker inspect`, `docker logs` et `docker exec` permettent de voir ce qui se passe dans un conteneur.


