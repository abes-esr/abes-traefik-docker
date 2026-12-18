# abes-traefik-docker

Reverse proxy [Traefik](https://traefik.io/) partagé par les stacks docker d'une machine qui veulent être exposées.

- `traefik` : reverse proxy HTTP sur le port **80** de la machine. Il route par nom d'hôte et par chemin à partir des labels docker des conteneurs.
- `docker-socket-proxy` : accès filtré, en lecture seule, à l'API docker, pour que Traefik n'ait pas accès directement à `/var/run/docker.sock`.

Le TLS n'est **pas** géré ici : il est terminé par le proxy frontal, qui transmet le trafic en HTTP au port 80.

## Sommaire

- [Prérequis](#prérequis)
- [Installation](#installation)
- [Démarrage et arrêt](#démarrage-et-arrêt)
- [Configuration](#configuration)
- [Exposer une stack derrière Traefik](#exposer-une-stack-derrière-traefik)
- [Tableau de bord](#tableau-de-bord)
- [Supervision](#supervision)
- [Mises à jour](#mises-à-jour)
- [Architecture](#architecture)

## Prérequis

- `docker` et `docker compose` (v2)
- le port **80** de la machine libre
- un **proxy frontal** qui termine le TLS et transmet en HTTP au port 80 de la machine, avec les en-têtes `X-Forwarded-For` et `X-Forwarded-Proto: https`

## Installation

```bash
cd /opt/pod/
git clone https://github.com/abes-esr/abes-traefik-docker.git
cd /opt/pod/abes-traefik-docker/
# réseau partagé entre Traefik et les stacks exposées, à créer une seule fois par machine
docker network create traefik
cp .env-dist .env
# puis personnaliser .env (au minimum TRAEFIK_DASHBOARD_HOST)
docker compose up -d
```

Le réseau `traefik` est déclaré `external: true` : il est créé à la main et ni ce compose ni ceux des stacks ne le suppriment au `docker compose down`.

Démarrer Traefik **avant** les stacks qui en dépendent : leurs composes refusent de démarrer tant que le réseau `traefik` n'existe pas.

## Démarrage et arrêt

```bash
cd /opt/pod/abes-traefik-docker/
# démarrer (ou appliquer une modification de .env ou de docker-compose.yml)
docker compose up -d
# arrêter
docker compose stop
# redémarrer
docker compose restart
```

Arrêter Traefik coupe l'accès à **toutes** les stacks exposées, mais ne les arrête pas. Elles redeviennent accessibles dès que Traefik redémarre.

## Configuration

Les variables sont dans `.env` (modèle versionné : [`.env-dist`](.env-dist), sans secret). Le `.env` ne doit pas être versionné. Toutes ces variables sont modifiables à tout moment (`docker compose up -d`).

| Variable | Rôle |
|---|---|
| `TRAEFIK_DASHBOARD_HOST` | nom d'hôte du tableau de bord, distinct des noms d'hôte des stacks. **Obligatoire** : `docker compose` refuse de démarrer s'il est vide |
| `TRAEFIK_DASHBOARD_ALLOWED_IPS` | plages d'IP des **clients** autorisés à accéder au tableau de bord, séparées par des virgules (voir [Restriction par adresse IP](#restriction-par-adresse-ip)). Défaut : réseaux privés (`10.0.0.0/8,172.16.0.0/12,192.168.0.0/16`) |
| `TRAEFIK_TRUSTED_IPS` | plages d'IP du proxy frontal autorisées à envoyer les en-têtes `X-Forwarded-*`, séparées par des virgules. Défaut : réseaux privés (`10.0.0.0/8,172.16.0.0/12,192.168.0.0/16`) |
| `MEM_LIMIT`, `CPU_LIMIT` | limites mémoire (`mem_limit` et `memswap_limit`, ex. `512m`) et CPU (`cpus`, ex. `1`) de **chaque** conteneur (`traefik`, `docker-socket-proxy`). **Obligatoires** |

**Point d'attention** : ne pas mettre de commentaire en fin de ligne dans le `.env`, il serait intégré à la valeur dans certains environnements.

Le reste de la configuration de Traefik (configuration statique) est passé en ligne de commande dans [`docker-compose.yml`](docker-compose.yml) (`command:`). Pour activer les logs de débogage, y décommenter `--log.level=DEBUG`.

## Exposer une stack derrière Traefik

Traefik n'expose que les conteneurs qui ont le label `traefik.enable=true` (`--providers.docker.exposedbydefault=false`), et il les joint par le réseau `traefik` (`--providers.docker.network=traefik`). Dans le compose de la stack, il faut donc :

1. déclarer le réseau `traefik` comme externe ;
2. y attacher **uniquement** les services à exposer, en plus du réseau `default` de la stack (les bases de données et services internes restent sur `default`) ;
3. leur mettre les labels `traefik.enable=true`, un router et le port du service.

```yaml
services:
  monservice:
    image: ...
    networks:
      - default
      - traefik
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.monservice-router.rule=Host(`monservice.abes.fr`)"
      - "traefik.http.routers.monservice-router.service=monservice"
      - "traefik.http.services.monservice.loadbalancer.server.port=80"

networks:
  traefik:
    external: true
```

Traefik détecte le conteneur dès son démarrage, sans redémarrage de Traefik. Il ne reste qu'à faire pointer le nom d'hôte vers le proxy frontal.

**Points d'attention** :

- les noms de routers, services et middlewares Traefik sont **globaux** à toutes les stacks : les préfixer par le nom du service ou de la stack (`monservice-router`, `monservice-rate-limit`…) pour éviter les collisions ;
- sur le réseau `traefik`, les noms de service docker sont aussi partagés entre toutes les stacks qui y sont attachées : deux stacks qui y attachent un service du même nom (ex. `web` ou `api`) pourraient se répondre l'une à l'autre. Donner des noms distincts aux services exposés ;
- pour un service qui n'est pas en HTTP sur le port déclaré par l'image, toujours préciser `loadbalancer.server.port`.

## Tableau de bord

Le tableau de bord est servi sur `https://<TRAEFIK_DASHBOARD_HOST>/dashboard/` (la racine redirige vers `/dashboard/`). Le proxy frontal doit donc servir aussi ce nom d'hôte. On y voit les routers, services et middlewares détectés, et les erreurs de configuration des labels.

### Restriction par adresse IP

Le tableau de bord, et l'API qui va avec (`/api/...`), ne sont accessibles que depuis les plages d'IP de `TRAEFIK_DASHBOARD_ALLOWED_IPS` (par défaut les réseaux privés `10.0.0.0/8,172.16.0.0/12,192.168.0.0/16`). Les autres requêtes reçoivent une **403**. C'est le middleware `dashboard-allowlist` (`ipAllowList`) des labels de `traefik`.

L'IP vérifiée est celle du **client réel**, pas celle du proxy frontal (`ipstrategy.depth=1`) : c'est la dernière adresse ajoutée à `X-Forwarded-For` par le proxy frontal. Un client ne peut donc pas usurper une IP interne en envoyant son propre `X-Forwarded-For` : le proxy frontal ajoute toujours la vraie adresse à la fin. Deux conditions :

- le proxy frontal doit **ajouter** l'IP du client à `X-Forwarded-For` (comportement par défaut d'Apache `mod_proxy` et de nginx avec `$proxy_add_x_forwarded_for`) ;
- son IP doit être dans `TRAEFIK_TRUSTED_IPS`. Sinon Traefik supprime l'en-tête `X-Forwarded-For` et refuse la requête (403). C'est aussi le cas des requêtes envoyées directement au port 80 sans passer par le proxy frontal : la restriction échoue toujours en refusant l'accès.

## Supervision

```bash
cd /opt/pod/abes-traefik-docker/
# état des conteneurs (et du healthcheck de traefik)
docker compose ps
# logs (dont les logs d'accès, au format common)
docker compose logs -f --tail=100 traefik
```

| Service | Healthcheck |
|---|---|
| `traefik` | `traefik healthcheck --ping` (point d'entrée `--ping`) |
| `docker-socket-proxy` | aucun |

Les logs des deux conteneurs sont envoyés dans le **puits de log de l'Abes** grâce aux labels `co.elastic.logs/*` (convention Abes), avec `abes_appli=traefik` et `abes_middleware=<nom du service>` (`traefik`, `docker-socket-proxy`). Les conteneurs s'appellent `abes-traefik` et `abes-docker-socket-proxy` (`container_name`).

Un service exposé qui n'apparaît pas dans le tableau de bord est en général : arrêté, non attaché au réseau `traefik`, sans `traefik.enable=true`, ou avec un label invalide (l'erreur apparaît dans les logs de `traefik`).

## Mises à jour

Les nouvelles versions des images sont détectées par [WUD (What's Up Docker)](https://getwud.github.io/wud/). Les deux conteneurs portent les labels :

- `wud.watch=true` : WUD surveille le conteneur ;
- `wud.trigger.exclude=docker.upgrade,slack.notif` : ni mise à jour automatique, ni notification Slack. Les mises à jour sont seulement signalées dans l'interface de WUD.

Pour appliquer une mise à jour :

```bash
cd /opt/pod/abes-traefik-docker/
# après avoir modifié le tag dans docker-compose.yml si besoin
docker compose pull
docker compose up -d
```

L'image `traefik:3` suit la dernière version 3.x : `docker compose pull` suffit pour les versions mineures. Un passage en v4 demande de relire les notes de migration (options de ligne de commande, syntaxe des règles). L'image `tecnativa/docker-socket-proxy` est épinglée (`0.3.0`).

## Architecture

```
                                            ┌─────────── compose abes-traefik ──────────┐
                                            │                                           │
Navigateur ─HTTPS─► Proxy frontal ─HTTP:80─►│ traefik ◄── docker-socket-proxy ◄── docker.sock
                    (TLS terminé ici)       │    │    (réseau socket-proxy)   (lecture seule)
                                            └────│──────────────────────────────────────┘
                                                 │ réseau externe traefik
                                                 ├──► stack exposée A
                                                 └──► stack exposée B…
```

Réseaux :

| Réseau | Type | Rôle |
|---|---|---|
| `traefik` | externe (`docker network create traefik`) | partagé avec les stacks exposées : Traefik joint leurs services par ce réseau |
| `socket-proxy` | interne au compose (`internal: true`, sans accès extérieur) | seul lien entre `traefik` et `docker-socket-proxy` |

`docker-socket-proxy` ne laisse passer que les requêtes en lecture sur les conteneurs, les réseaux, les événements et la version (`CONTAINERS=1`, `NETWORKS=1`, `POST=0`). C'est ce dont le provider docker de Traefik a besoin pour lire les labels.

Fichiers :

| Fichier | Rôle |
|---|---|
| `docker-compose.yml` | services `traefik` et `docker-socket-proxy` (projet `abes-traefik`) |
| `.env-dist` | modèle du `.env` (versionné, sans secret) |
| `.env` | configuration locale (non versionné) |
