# Déploiement sur le VPS

L'application est un site statique servi par Nginx dans un conteneur. Elle ne publie aucun port sur l'hôte : le trafic passe par **Nginx Proxy Manager** (NPM), déjà installé, via le réseau Docker externe `proxy`.

## Architecture

```text
Internet
   │
   ▼
Nginx Proxy Manager (HTTPS, Let's Encrypt)
   │  réseau Docker « proxy »
   ▼
caisse:8080  (Nginx non privilégié, image construite depuis ce dépôt)
```

- Conteneur : `caisse`
- Image : construite localement par Docker Compose (`caisse-claire:local`)
- Port interne : `8080`
- Réseau : `proxy` (externe)
- Sous-domaine public : `caisse.lucafeine.fr`
- Aucun port publié sur l'hôte, aucun volume persistant côté serveur.
- Les données de comptage restent dans le navigateur de l'utilisateur.

## Prérequis

- Docker Engine et le plugin Docker Compose sur le VPS.
- Dockhand connecté à l'environnement Docker du VPS.
- Nginx Proxy Manager opérationnel et connecté au réseau Docker `proxy`.
- Le sous-domaine `caisse.lucafeine.fr` doit pointer vers le VPS.

Vérifier le réseau et NPM :

```bash
docker network inspect proxy >/dev/null && echo "réseau proxy : OK"

# Adapter le nom du conteneur NPM s'il est différent.
docker inspect nginx-proxy-manager \
  --format '{{range $name, $_ := .NetworkSettings.Networks}}{{$name}}{{"\n"}}{{end}}'
```

La sortie doit contenir `proxy`.

## 1. DNS

Créer l'enregistrement chez le fournisseur DNS :

- `caisse.lucafeine.fr` → adresse IPv4 du VPS (type `A`)
- et, si le VPS a une IPv6, un enregistrement `AAAA`.

Laisser le proxy DNS désactivé chez le registrar si NPM doit gérer le certificat Let's Encrypt. Attendre la propagation avant la demande de certificat.

## 2. Déploiement depuis Dockhand

Le dépôt GitHub est la source de vérité. Dockhand clone le dépôt et construit l'image avec le `Dockerfile`.

1. Dans Dockhand : **Stacks → Add stack → From Git**.
2. Renseigner :
   - **Stack name** : `caisse-claire`
   - **Repository URL** : `https://github.com/spitzerl/caisse-claire.git`
   - **Branch** : `main`
   - **Compose path** : `docker-compose.yml`
   - **Environment** : l'environnement Docker du VPS
3. Activer **Build images on deploy**. C'est nécessaire pour construire l'image depuis le `Dockerfile`.
4. Facultatif mais recommandé : activer **Pull base images** pour récupérer les mises à jour de l'image Nginx de base.
5. Déployer.

Le fichier Compose utilise `pull_policy: build`, mais l'option **Build images on deploy** de Dockhand reste la façon explicite de reconstruire l'image à chaque déploiement.

Vérifier sur le VPS :

```bash
docker ps --filter 'name=^/caisse$' --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker inspect caisse --format '{{range $name, $_ := .NetworkSettings.Networks}}{{$name}}{{"\n"}}{{end}}'
docker exec caisse wget -qO- http://127.0.0.1:8080/ | head -n 5
```

Le conteneur doit être `healthy` et attaché à `proxy`. Il ne doit afficher aucun port publié.

### Webhook GitHub (mise à jour automatique)

Dans Dockhand, ouvrir le stack → onglet/section webhook, activer le webhook et éventuellement générer un secret. Copier l'URL fournie.

Dans GitHub : **Settings → Webhooks → Add webhook**

- **Payload URL** : l'URL fournie par Dockhand
- **Content type** : `application/json`
- **Secret** : le secret généré par Dockhand
- **SSL verification** : activée
- **Which events ?** : *Just the push event*

Chaque push sur `main` déclenchera alors la mise à jour du stack. Sans webhook, utiliser le bouton de déploiement de Dockhand après un push.

## 3. Nginx Proxy Manager

Créer un **Proxy Host** :

- **Domain Names** : `caisse.lucafeine.fr`
- **Scheme** : `http`
- **Forward Hostname / IP** : `caisse`
- **Forward Port** : `8080`
- **Block Common Exploits** : activé
- **Websockets Support** : désactivé (inutile pour cette application)

Onglet **SSL** :

- **SSL Certificate** : *Request a new SSL Certificate*
- **Force SSL** : activé
- **HTTP/2 Support** : activé
- **HSTS Enabled** : activé
- Accepter les conditions Let's Encrypt, puis enregistrer.
- **Access List** : laisser public, ou restreindre au besoin le personnel (l'application ne gère pas de compte).

NPM résout `caisse` grâce au DNS interne du réseau Docker partagé `proxy`. Le port `8080` est le port interne de Nginx dans le conteneur ; il n'est pas exposé sur l'hôte.

## 4. Vérifications

```bash
curl -I https://caisse.lucafeine.fr
curl -sS https://caisse.lucafeine.fr | grep -o '<title>[^<]*'
```

Réponse attendue : HTTP 200, certificat valide, titre `Caisse claire — Comptage de caisse`.

Vérifier le chemin interne depuis NPM :

```bash
# Remplacer nginx-proxy-manager par le nom réel du conteneur NPM.
docker exec nginx-proxy-manager getent hosts caisse
```

Résultat attendu : une adresse IP interne Docker.

## 5. Mise à jour de l'application

1. Modifier `index.html` et pousser sur `main`.
2. Dockhand récupère le dépôt via le webhook (ou via **Deploy**).
3. **Build images on deploy** reconstruit l'image avec la nouvelle version.
4. NPM continue de pointer vers `caisse:8080`.

Après un changement de `nginx.conf`, un redéploiement recrée le conteneur et applique la configuration.

## 6. Dépannage

### 502 Bad Gateway dans NPM

```bash
docker ps --filter 'name=^/caisse$'
docker network inspect proxy --format '{{range .Containers}}{{.Name}} {{end}}'
docker logs --tail 100 caisse
```

- Le conteneur doit être `healthy`.
- `caisse` et NPM doivent tous deux apparaître sur le réseau `proxy`.
- Vérifier que NPM pointe bien vers `caisse` et le port `8080`.

### Le certificat SSL échoue

- Vérifier que `caisse.lucafeine.fr` résout vers le VPS.
- Le port 80 doit être accessible depuis Internet pour le challenge Let's Encrypt.
- Vérifier les logs de NPM.

### Le conteneur ne démarre pas

```bash
docker logs caisse
docker inspect caisse --format '{{json .State}}'
```

Le conteneur tourne en lecture seule, sans capabilities et avec `no-new-privileges`. Les répertoires temporaires Nginx sont fournis par `tmpfs` dans `docker-compose.yml`.

## 7. Déploiement manuel (hors Dockhand)

Si le réseau `proxy` n'existe pas encore :

```bash
docker network create proxy
```

Déployer :

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f caisse
```

Arrêter :

```bash
docker compose down
```

## Variables facultatives

Valeurs par défaut dans `docker-compose.yml` :

| Variable | Défaut | Rôle |
|---|---|---|
| `PROXY_NETWORK` | `proxy` | Nom du réseau Docker partagé avec NPM |
| `CAISSE_CONTAINER_NAME` | `caisse` | Nom du conteneur et hostname utilisé dans NPM |
| `CAISSE_IMAGE` | `caisse-claire:local` | Nom local de l'image construite |

Un fichier `.env` peut les surcharger, mais il n'est pas nécessaire pour le déploiement standard.
