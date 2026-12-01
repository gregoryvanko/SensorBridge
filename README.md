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
| `.envTemp` | Modèle du fichier `.env` avec les 9 variables à renseigner. |
| `data/flows.json` | Les flows Node-RED (onglets Hydro1, SemX et Telegram). |
| `data/flows_cred.json` | Les identifiants des nœuds. Ils ne contiennent que des références `${VARIABLE}` vers l'environnement, aucun secret. |
| `data/settings.js` | Configuration de Node-RED (fichier de flows, login de l'éditeur, etc.). |
| `data/package.json` | Nœuds additionnels : `node-red-contrib-influxdb` et `node-red-contrib-telegrambot`. |

## Les flows

### Hydro1 (bucket InfluxDB `HydroponX`)

Abonnement au topic **`hydro1/#`**. Le nom de la métrique est le deuxième segment du topic (`hydro1/<métrique>`). Le payload est lu en JSON s'il en est, sinon il est gardé tel quel.

| Topic | Traitement | Destination |
|---|---|---|
| `hydro1/waterTemp` | Moyenne par paquet de 10 messages, arrondie à 2 décimales | InfluxDB, measurement `Temperature`, champ `EauCuve` |
| `hydro1/waterEc` | Moyenne par paquet de 10 messages, arrondie à 2 décimales | InfluxDB, measurement `EC`, champ `EauCuve` |
| `hydro1/waterLevelPct` | Moyenne par paquet de 10 messages, arrondie à 2 décimales | InfluxDB, measurement `Level`, champ `EauCuve` |
| `hydro1/status` | Message « Gateway status: … » | Telegram |
| `hydro1/error` | Message « CAN: … » | Telegram |
| `hydro1/waterPresent` | `0` donne « Flux d'eau arrêté », `1` donne « Flux d'eau détecté » | Telegram |
| tout autre sous-topic | Message « Topic non géré: … » | Telegram |

Les nœuds « Moyenne sur 10 messages » accumulent les valeurs reçues dans un tampon. Au 10e message, ils calculent la moyenne, l'envoient à InfluxDB puis vident le tampon. Il s'agit donc d'une moyenne **par paquets de 10 messages**, et non d'une moyenne glissante : une seule valeur est écrite tous les 10 messages. La durée couverte par un paquet dépend de la fréquence de publication du capteur. Les tampons sont gardés dans le contexte global (`BufTemperature`, `BufEC`, `BufLevel`) et ne sont pas persistés : un redémarrage de Node-RED perd un paquet en cours *(déduit : le stockage de contexte par défaut de Node-RED est en mémoire, et `settings.js` n'en configure pas d'autre)*.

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
| `semix/status` | Message « Gateway status: … », filtré pour bloquer les doublons | Telegram |

Comme pour Hydro1, un filtre (nœud `rbe`, par topic) bloque un message de statut identique au précédent. Les messages Telegram portent l'en-tête **Semix**. Les autres topics `semix/…` sont ignorés sans message.

### Telegram

Point d'entrée commun pour les alertes, atteint par un lien depuis Hydro1 et depuis SemX. Les messages passent par une file d'attente limitée à **2 messages par seconde**, puis sont mis en forme en HTML (nom de l'application en gras souligné, puis le texte) et envoyés par le bot au chat défini par `TELEGRAM_CHATID`. Un nœud `Test msg` permet d'envoyer un message de test à la main depuis l'éditeur.

## Installation

Prérequis : Docker avec Docker Compose, un broker MQTT, une instance InfluxDB 2 avec les buckets `HydroponX` et `Semix`, et un bot Telegram.

1. Cloner le dépôt.
2. Copier le modèle de configuration :
   ```bash
   cp .envTemp .env
   ```
3. Renseigner les 9 variables dans `.env` :

   | Variable | Utilisation |
   |---|---|
   | `TELEGRAM_TOKEN` | Token du bot Telegram |
   | `TELEGRAM_CHATID` | Identifiant du chat qui reçoit les alertes |
   | `INFLUX_TOKEN` | Token d'accès InfluxDB 2 |
   | `INFLUX_URL` | URL du serveur InfluxDB |
   | `INFLUX_ORGA` | Organisation InfluxDB |
   | `MQTT_URL` | Adresse du broker MQTT |
   | `MQTT_PORT` | Port du broker MQTT |
   | `MQTT_USER` | Utilisateur MQTT |
   | `MQTT_PASSWORD` | Mot de passe MQTT |

   Toutes les variables sont obligatoires : `docker compose` refuse de démarrer si l'une d'elles manque.

   > **Mise à jour d'une installation existante :** la variable `MQTT_PASSWORD` s'appelait auparavant `MQTT_PAASSWORD` (avec deux A). Dans un `.env` existant, il faut la renommer en `MQTT_PASSWORD`, sinon `docker compose` refusera de démarrer. La variable `INFLUX_BUCKET` n'est plus utilisée et peut être supprimée du `.env` : les buckets `HydroponX` et `Semix` sont écrits en dur dans les flows.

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
