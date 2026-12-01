# SensorBridge

SensorBridge est une instance **Node-RED** packagée en conteneur **Docker**. Elle écoute des capteurs sur un broker **MQTT**, enregistre leurs mesures dans **InfluxDB 2** et envoie des alertes sur **Telegram**.

```
capteurs ──MQTT──▶ SensorBridge (Node-RED) ──▶ InfluxDB 2 (buckets HydroponX, Semix)
                                           └──▶ Telegram (bot d'alertes)
```

> Les passages marqués *(déduit)* ne sont pas écrits tels quels dans le code : ils sont tirés de la lecture des flows et peuvent être inexacts.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `docker-compose.yml` | Définit le conteneur `SensorBridge` (image `nodered/node-red:latest`) et passe les variables d'environnement. |
| `.envTemp` | Modèle du fichier `.env` avec les 10 variables à renseigner. |
| `data/flows.json` | Les flows Node-RED (onglets Hydro1, SemX et Telegram). |
| `data/flows_cred.json` | Les identifiants des nœuds. Ils ne contiennent que des références `${VARIABLE}` vers l'environnement, aucun secret. |
| `data/settings.js` | Configuration de Node-RED (fichier de flows, login de l'éditeur, etc.). |
| `data/package.json` | Nœuds additionnels : `node-red-contrib-influxdb` et `node-red-contrib-telegrambot`. |

## Les flows

### Hydro1 (bucket InfluxDB `HydroponX`)

Abonnement au topic **`hydro1/#`**. Le nom de la métrique est le deuxième segment du topic (`hydro1/<métrique>`). Le payload est lu en JSON s'il en est, sinon il est gardé tel quel.

| Topic | Traitement | Destination |
|---|---|---|
| `hydro1/waterTemp` | Moyenne de 10 valeurs, arrondie à 2 décimales | InfluxDB, measurement `Temperature`, champ `EauCuve` |
| `hydro1/waterEc` | Moyenne de 10 valeurs | InfluxDB, measurement `EC`, champ `EauCuve` |
| `hydro1/waterLevelPct` | Moyenne de 10 valeurs | InfluxDB, measurement `Level`, champ `EauCuve` |
| `hydro1/status` | Message « Gateway status: … » | Telegram |
| `hydro1/error` | Message « CAN: … » | Telegram |
| `hydro1/waterPresent` | `0` donne « Flux d'eau arrêté », `1` donne « Flux d'eau détecté » | Telegram |
| tout autre sous-topic | Message « Topic non géré: … » | Telegram |

Les nœuds de moyenne s'appellent « Moyenne sur 10 min ». Le code fait en réalité la moyenne des **10 derniers messages reçus**. Cela correspond à 10 minutes seulement si le capteur publie une fois par minute *(déduit)*. Les tampons sont gardés dans le contexte global (`BufTemperature`, `BufEC`, `BufLevel`).

Avant l'envoi vers Telegram, un filtre (nœud `rbe`, par topic) bloque un message identique au précédent. Une alerte n'est donc envoyée qu'au changement de valeur. Les messages Telegram portent l'en-tête **HydroponX**.

### SemX (bucket InfluxDB `Semix`)

Abonnement au topic **`semix/#`**. La métrique est tout ce qui suit `semix/`.

| Topic | Traitement | Destination |
|---|---|---|
| `semix/temperature/Air` | Valeur brute | measurement `Temperature`, champ `Air` |
| `semix/temperature/Semi` | Valeur brute | measurement `Temperature`, champ `Semi` |
| `semix/moisture/percent` | Valeur brute | measurement `Moisture`, champ `Moisture1` |
| `semix/light/state` | `ON` donne 1, `OFF` donne 0 | measurement `State`, champ `Light` |
| `semix/pump/state` | `ON` donne 1, `OFF` donne 0 | measurement `State`, champ `Pump` |
| `semix/status` | Reconnu, mais relié à aucun nœud : ignoré | aucune |

Les autres topics `semix/…` sont ignorés sans message. SemX n'envoie rien vers Telegram.

### Telegram

Point d'entrée commun pour les alertes, atteint par un lien depuis Hydro1. Les messages passent par une file d'attente limitée à **2 messages par seconde**, puis sont mis en forme en HTML (nom de l'application en gras souligné, puis le texte) et envoyés par le bot au chat défini par `TELEGRAM_CHATID`. Un nœud `Test msg` permet d'envoyer un message de test à la main depuis l'éditeur.

## Installation

Prérequis : Docker avec Docker Compose, un broker MQTT, une instance InfluxDB 2 avec les buckets `HydroponX` et `Semix`, et un bot Telegram.

1. Cloner le dépôt.
2. Copier le modèle de configuration :
   ```bash
   cp .envTemp .env
   ```
3. Renseigner les 10 variables dans `.env` :

   | Variable | Utilisation |
   |---|---|
   | `TELEGRAM_TOKEN` | Token du bot Telegram |
   | `TELEGRAM_CHATID` | Identifiant du chat qui reçoit les alertes |
   | `INFLUX_TOKEN` | Token d'accès InfluxDB 2 |
   | `INFLUX_URL` | URL du serveur InfluxDB |
   | `INFLUX_ORGA` | Organisation InfluxDB |
   | `INFLUX_BUCKET` | Exigée par `docker-compose.yml`, mais **pas utilisée par les flows** : les buckets `HydroponX` et `Semix` sont écrits en dur |
   | `MQTT_URL` | Adresse du broker MQTT |
   | `MQTT_PORT` | Port du broker MQTT |
   | `MQTT_USER` | Utilisateur MQTT |
   | `MQTT_PAASSWORD` | Mot de passe MQTT. Le nom s'écrit bien avec **deux A** : c'est l'orthographe utilisée dans `docker-compose.yml` et dans `flows_cred.json`, il faut la garder telle quelle. |

   Toutes les variables sont obligatoires : `docker compose` refuse de démarrer si l'une d'elles manque.

4. Démarrer le conteneur :
   ```bash
   docker compose up -d
   ```
   Au démarrage, le conteneur lance `npm install` dans `/data` pour installer les nœuds de `package.json`, puis démarre Node-RED. Le fuseau horaire est `Europe/Brussels`.

5. Ouvrir l'éditeur sur **http://localhost:1881** (le port 1880 de Node-RED est publié sur le port 1881 de l'hôte).

### Login de l'éditeur

L'éditeur est protégé par mot de passe (`adminAuth` dans `data/settings.js`). L'utilisateur est `gregory`. Le mot de passe n'est pas dans le dépôt, seul son hash bcrypt y est. Pour le changer, générer un nouveau hash avec `node-red admin hash-pw` et le placer dans `data/settings.js` *(procédure standard de Node-RED, pas décrite dans le dépôt)*.

## Le `.gitignore`

Le `.gitignore` fonctionne en liste blanche : il ignore **tout** (`*`), puis réautorise seulement les fichiers listés :

- `.envTemp`
- `data/package.json`, `data/flows.json`, `data/settings.js`, `data/flows_cred.json`

La ligne `!*/` permet à Git de parcourir les dossiers, sans quoi les fichiers de `data/` ne pourraient pas être réautorisés.

Conséquences :

- `.env` (les vrais secrets), `data/node_modules/`, les sauvegardes et fichiers d'exécution que Node-RED écrit dans `data/` ne sont jamais versionnés.
- `README.md`, `LICENSE`, `docker-compose.yml` et `.gitignore` ne sont pas dans la liste blanche. Ils restent suivis parce qu'ils étaient déjà dans le dépôt, mais **un nouveau fichier** devra être ajouté avec `git add -f` ou ajouté à la liste *(déduit du fonctionnement de Git)*.

## Licence

Ce projet est distribué sous licence **Apache 2.0**. Voir le fichier [LICENSE](LICENSE).
