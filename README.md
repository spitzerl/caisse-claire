# Caisse claire

Petit compteur de caisse autonome, sans compte et sans connexion. Il tient dans un seul fichier `index.html`.

## Lancer l'application

Ouvre `index.html` dans un navigateur récent. Aucun serveur ni installation n'est nécessaire.

## Déploiement Docker

Le dépôt contient une image Nginx non privilégiée et un fichier `docker-compose.yml` prévu pour un VPS avec **Nginx Proxy Manager** et le réseau Docker externe `proxy`.

```bash
docker network create proxy   # uniquement si le réseau n'existe pas déjà
docker compose up -d --build
```

Le conteneur s'appelle `caisse`, écoute sur le port interne `8080` et ne publie aucun port sur l'hôte.

Guide complet Dockhand, DNS, NPM et certificat Let's Encrypt : **[DEPLOY.md](DEPLOY.md)**.

## Fonctionnalités

- Saisie du nombre de pièces et de billets (de 1 centime à 500 €).
- Total de la caisse mis à jour instantanément.
- Fond de caisse de **100 €** composé en priorité avec les pièces, puis les billets de 5 € et 10 €.
- Prélèvement détaillé, coupure par coupure.
- Comparaison avec les encaissements du ticket de contrôle : le ticket est saisi **hors fond de caisse**, et le total attendu en caisse est calculé en ajoutant les 100 € du fond.
- Thème clair par défaut et thème sombre mémorisé.
- Sauvegarde locale du comptage et du ticket dans le navigateur.
- Interface responsive et accessible, sans dépendance externe.

## Principe de répartition

L'application cherche une combinaison **exacte** de 100 € parmi les coupures présentes. Elle privilégie les pièces, puis les billets de 5 €, puis de 10 €, et n'utilise les grosses coupures qu'en dernier recours. Le reste du comptage constitue le prélèvement.

Si aucune combinaison exacte n'est possible, l'application l'indique au lieu de proposer un fond de caisse approximatif.

## Données

Aucune donnée n'est envoyée. Le comptage, le ticket et le choix du thème sont conservés uniquement dans le stockage local du navigateur.
