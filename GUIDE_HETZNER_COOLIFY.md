# Guide complet — Installer et utiliser Coolify sur un serveur Hetzner

> **Source :** vidéo `AhaConvert_1797608728_UqT3gMWu1ScTt8SgrnzV.mp4` (3 min 27, en français, réalisée par Mayas Nova — mayasnova.com).
> **Objectif de la vidéo :** montrer qu'avec un petit VPS Hetzner et Coolify (open source, auto-hébergé), on peut déployer bases de données et services sans payer 10–20 €/mois à des plateformes SaaS.
> **Contexte technique visible à l'écran :** Ubuntu 24.04.2 LTS, Docker 27.0, Coolify `4.0.0-beta.420.1`, serveur de test `ubuntu-4gb-nbg1-2` (IP `49.12.205.153`, détruit par l'auteur après la vidéo).
> **Compagnon du guide :** les 29 captures d'écran extraites de la vidéo sont dans le dossier [`captures/`](captures/). Les références d'horodatage sont données dans l'[annexe](#annexe--index-des-captures).

---

## Sommaire

1. [Ce dont vous avez besoin](#1-ce-dont-vous-avez-besoin)
2. [Créer le serveur sur Hetzner](#2-créer-le-serveur-sur-hetzner)
3. [Se connecter en SSH](#3-se-connecter-en-ssh)
4. [Installer Coolify](#4-installer-coolify)
5. [Créer le compte administrateur](#5-créer-le-compte-administrateur)
6. [Comprendre l'interface et créer un projet](#6-comprendre-linterface-et-créer-un-projet)
7. [Ajouter une ressource : vue d'ensemble](#7-ajouter-une-ressource--vue-densemble)
8. [Déployer PostgreSQL 17](#8-déployer-postgresql-17)
9. [Déployer un service open source : Glances](#9-déployer-un-service-open-source--glances)
10. [Activer les sauvegardes automatiques (S3)](#10-activer-les-sauvegardes-automatiques-s3)
11. [Après la vidéo : bonnes pratiques pour la production](#11-après-la-vidéo--bonnes-pratiques-pour-la-production)
12. [Récapitulatif express](#12-récapitulatif-express)
13. [Ajouter les applications : Supabase, Umami, DocuSeal, ExcaliDash, cal.diy, Dub et Shlink](#13-ajouter-les-applications--supabase-umami-docuseal-excalidash-caldiy-dub-et-shlink)
14. [Redimensionner le serveur CX22 vers CX43 sans perdre Coolify](#14-redimensionner-le-serveur-cx22-vers-cx43-sans-perdre-coolify)
15. [Déployer une application avec Docker Compose et lui attribuer un domaine](#15-déployer-une-application-avec-docker-compose-et-lui-attribuer-un-domaine)
16. [Sécuriser le serveur Hetzner et Coolify (pare-feu, SSH, sauvegardes)](#16-sécuriser-le-serveur-hetzner-et-coolify-pare-feu-ssh-sauvegardes)
17. [Sauvegarder et restaurer les données de chaque application](#17-sauvegarder-et-restaurer-les-données-de-chaque-application)
- [Annexe — index des captures](#annexe--index-des-captures)

---

## 1. Ce dont vous avez besoin

- Un **compte Hetzner Cloud** (console : `console.hetzner.com`).
- Une **paire de clés SSH** : la clé privée reste sur votre poste, la clé publique sera envoyée à Hetzner lors de la création du serveur.
- Un **terminal** sur votre poste (la vidéo utilise PowerShell sous Windows ; Git Bash, Terminal macOS ou un shell Linux conviennent aussi).
- Une **carte bancaire / moyen de paiement** pour Hetzner (le serveur de démo coûte ≈ 4,55 €/mois TTC).
- Optionnel pour plus tard : un **nom de domaine** et un **bucket S3** (AWS S3, Cloudflare R2 ou tout autre stockage compatible S3).

---

## 2. Créer le serveur sur Hetzner

### 2.1 Ouvrir le formulaire de création

Dans la console Hetzner, allez dans **Servers** → **Create Server** (ou **+ Add Server**). Le formulaire s'ouvre sur l'URL `console.hetzner.com/projects/<votre-projet>/servers/create`.

**Location** : sélectionnez un datacenter **européen**. La narration dit « je mets ça en Allemagne » ; à l'écran, c'est **Nuremberg** qui apparaît sélectionné au début, puis **Helsinki** est mis en évidence. Peu importe pour ce tutoriel : choisissez l'emplacement européen le plus proche de vos utilisateurs.

![Hetzner — formulaire Create a Server, étape 1 Name/Location](captures/01-hetzner-create-server.jpg)

### 2.2 Choisir l'image (système d'exploitation)

Dans **Image**, sélectionnez **Ubuntu** — la vidéo utilise **Ubuntu 24.04**. Restez sur l'image standard proposée (pas de snapshot, pas d'app).

![Hetzner — Image Ubuntu 24.04 sélectionnée](captures/02-hetzner-image-ubuntu.jpg)

### 2.3 Choisir le type et le plan (Shared vCPU)

Ouvrez la section **Type**. L'auteur choisit :

- **Shared vCPU** (les vCPU sont mutualisées : le moins cher) ;
- architecture **x86 (Intel/AMD)** (pas Arm) ;
- le **plan le plus petit et le moins cher** : **CX22**.

Le plan **CX22** affiché dans la vidéo : **2 vCPU, 4 Go de RAM, 40 Go de disque SSD, 20 To de trafic**, pour **≈ 3,95 €/mois** (3,49 € affichés hors TVA + 20 % de TVA = 4,19 €, plus IPv4 ≈ 0,30 € HT → **total ≈ 4,55 €/mois TTC** dans le récapitulatif en bas de page).

> L'auteur souligne que ce serveur ne sert que pour la démo : « de toute façon, je vais le détruire juste après cette vidéo ».

![Hetzner — Type Shared vCPU, plan CX22 sélectionné, total 4,55 €/mois](captures/03-hetzner-type-plans-cx22.jpg)

### 2.4 Associer la clé SSH

Dans **SSH keys**, cliquez sur la clé déjà enregistrée sur votre compte (dans la vidéo : une clé personnelle `amaya@Victus-Amayas`). Si vous n'avez pas encore de clé dans Hetzner, créez-la d'abord (Add SSH key → coller le contenu de `~/.ssh/id_rsa.pub` ou `~/.ssh/id_ed25519.pub`).

Laissez **Volumes** et **Firewalls** non activés (état par défaut dans la vidéo) ; **Networking** reste par défaut (1 serveur, 1 IPv4, réseau public).

![Hetzner — SSH keys : clé sélectionnée](captures/04-hetzner-ssh-keys.jpg)

### 2.5 Nommer le serveur et valider

En haut du formulaire, donnez un **nom** au serveur (dans la vidéo : `ubuntu-4gb-nbg1-2`, nom généré par Hetzner qui indique Ubuntu / 4 Go / Nuremberg / emplacement 2). Vérifiez le récapitulatif en bas à droite (« 1 Server · 1 IPv4 · TOTAL **4,55 €** »), puis cliquez sur **Create & Buy now**.

![Hetzner — Nom du serveur et bouton Create & Buy now](captures/05-hetzner-name-create-buy.jpg)

La section **Labels / Cloud config** est laissée vide (elle sert à étiqueter le serveur ou à injecter une configuration cloud-init — inutile ici).

![Hetzner — Labels et Cloud config laissés vides](captures/06-hetzner-labels-cloud-config.jpg)

La création prend quelques secondes. Une fois le serveur prêt, Hetzner affiche son **adresse IPv4** (dans la vidéo : `49.12.205.153`) : notez-la, elle servira pour le SSH et pour accéder à Coolify.

### 2.6 Récapitulatif de la configuration Hetzner

| Paramètre | Valeur choisie dans la vidéo |
|---|---|
| Projet | Projet personnel (`mastodonte`) |
| Location | Europe (Allemagne / Helsinki à l'écran) |
| Image | Ubuntu 24.04 |
| Type | Shared vCPU, x86 (Intel/AMD) |
| Plan | CX22 — 2 vCPU, 4 Go RAM, 40 Go SSD, 20 To trafic, 3,95 €/mois |
| IPv4 | 1 (inclus dans le total) |
| Clé SSH | Clé publique du compte associée |
| Volumes / Firewalls | Aucun |
| Labels / Cloud config | Vides |
| Coût total affiché | ≈ 4,55 €/mois TTC (TVA 20 % incluse) |
| Nom du serveur | `ubuntu-4gb-nbg1-2` |

---

## 3. Se connecter en SSH

Ouvrez votre terminal et lancez la commande `ssh` avec votre clé et l'IP du serveur :

```bash
ssh -i ~/.ssh/id_rsa root@<IP_DU_SERVEUR>
```

Dans la vidéo (PowerShell Windows), la commande tapée est :

```powershell
ssh -i "C:\Users\amaya\.ssh\id_rsa_without_pp" root@49.12.205.153
```

![PowerShell — commande SSH vers le serveur Hetzner](captures/07-ssh-command-powershell.jpg)

Au premier contact, SSH affiche l'empreinte **ED25519** de l'hôte et demande :

```
The authenticity of host '49.12.205.153' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Tapez **`yes`** puis Entrée. Vous êtes connecté en `root`. Le serveur affiche le message de bienvenue Ubuntu (ici **Ubuntu 24.04.2 LTS**, noyau 6.8.0), le nom d'hôte `ubuntu-4gb-nbg1-2`, l'usage disque (3,0 Go sur 37,23 Go) et l'IP `49.12.205.153` sur `eth0`.

![Terminal — connexion SSH réussie sur Ubuntu 24.04](captures/08-ssh-ubuntu-connected.jpg)

Vous obtenez l'invite `root@ubuntu-4gb-nbg1-2:~#` : vous êtes prêt à installer Coolify.

---

## 4. Installer Coolify

### 4.1 Récupérer la commande d'installation

Sur le site de documentation Coolify (`coolify.io/docs/get-started/installation`, onglet **Installation → Self-hosted Installation**), la section **"Quick Installation (recommended)"** donne la commande unique :

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash
```

Le site précise que le script installe Coolify automatiquement et renvoie vers l'onglet *guide* pour la configuration du pare-feu et les prérequis.

![Coolify Docs — section Self-hosted Installation et commande curl](captures/09-coolify-docs-install-command.jpg)

### 4.2 Lancer l'installation sur le serveur

Copiez-collez la commande dans votre terminal SSH et validez. Le script s'affiche :

```
Welcome to Coolify Installer!
This script will install everything for you. Sit back and relax.
Source code: https://github.com/coollabsio/coolify/blob/main/scripts/install.sh

Using default registry URL: ghcr.io
```

Il affiche ensuite le tableau de ce qu'il va installer :

| Composant | Version installée dans la vidéo |
|---|---|
| Operating System | ubuntu 24.04 |
| Docker | 27.0 |
| Coolify | 4.0.0-beta.420.1 |
| Helper | 1.0.8 |
| Realtime | 1.0.9 |
| Docker Pool | 10.0.0.0/8 (size 24) |
| Registry URL | ghcr.io |

Puis il exécute les étapes 1 à 10. **Vous n'avez rien à faire** : l'auteur indique n'avoir jamais eu d'erreur avec cette commande et qu'il suffit de patienter (quelques minutes selon la vitesse du serveur).

![Terminal — lancement du script d'installation Coolify et tableau des versions](captures/10-install-script-start.jpg)

Les étapes visibles dans la sortie de la vidéo :

1. **Installing required packages** (`curl`, `wget`, `git`, `jq`, `openssl`).
2. Installation de **Docker**.
3. Configuration de Docker.
4. **Check Docker Configuration** : ajuste le réseau Docker (`10.0.0.0/8`), redémarre le démon Docker si besoin.
5. **Docker cleanup** : `successfully`.
6. **Download required files from CDN**.
7. **Make backup of .env** : copie `/data/coolify/source/.env` vers un fichier horodaté (dans la vidéo : `.env-20250702-113822`).
8. **Check for SSH key for localhost access** → génère une clé SSH si absente.
9. **Installing Coolify (4.0.0-beta.420.1)** : « It could take a while based on your server's performance, network speed, stars, etc. Please wait. » (avec quelques blagues de circonstance…).
10. **Waiting for 20 seconds for Coolify (database migrations) to be ready.**

### 4.3 Message de fin : « Congratulations! »

À la fin, le script affiche un grand **Congratulations!** puis :

```
Your instance is ready to use!

You can access Coolify through your Public IPv4: http://<IP_DU_SERVEUR>:8000
You can access Coolify through your Public IPv6: http://[<IPv6>]:8000

If your Public IP is not accessible, you can use the following Private IPs:
http://10.0.0.1:8000
http://10.0.1.1:8000
...

WARNING: It is highly recommended to backup your Environment variables file (/data/coolify/source/.env) to a safe location, outside of this server (e.g. into a Password Manager).
```

Dans la vidéo, l'URL publique est `http://49.12.205.153:8000`.

> **À faire impérativement :** copiez le fichier `/data/coolify/source/.env` hors du serveur (gestionnaire de mots de passe). Il contient les secrets applicatifs de votre instance ; sans lui, une restauration serait compliquée.

![Terminal — fin d'installation : Congratulations! et URL d'accès sur le port 8000](captures/11-install-congratulations.jpg)

---

## 5. Créer le compte administrateur

Ouvrez l'URL affichée dans votre navigateur :

```
http://<IP_DU_SERVEUR>:8000
```

Dans la vidéo, le navigateur redirige vers `49.12.205.153:8000/register`. Le navigateur affiche « Non sécurisé » car l'accès se fait en HTTP sur l'IP : c'est normal à ce stade.

La page **Coolify → Create an account** précise : *« This user will be the root user (full admin access). »* — le premier compte créé est **administrateur racine**.

Renseignez :

- **Name** — dans la vidéo : `Mayas Nova` ;
- **Email** — dans la vidéo : `code@mayasnova.com` (utilisez votre propre e-mail) ;
- **Password** et **Password again** — le formulaire impose : *« Your password should be min 8 characters long and contain at least one uppercase letter, one lowercase letter, one number, and one symbol. »*

![Coolify — formulaire d'inscription Create an account](captures/12-coolify-register-form.jpg)

Cliquez sur **Register** (un lien *Already registered?* permet d'aller à la connexion si le compte existe déjà).

![Coolify — formulaire d'inscription rempli (nom et e-mail)](captures/13-coolify-register-filled.jpg)

Vous êtes alors sur la page **Onboarding** intitulée *« What is Coolify? »* (version affichée : `4.0.0-beta.420.1`). Elle présente les fonctions de l'outil :

- **Automate tasks** — configuration de déploiements via API / webhooks ;
- **No vendor lock-in** — migration simplifiée de vos applications ;
- **Server connectivity** — analyse et gestion par serveur ;
- **Database connectivity** — connexion rapide à une base de données ;
- **Domain connectivity** — configuration par domaine ;
- **Coolify auto-update** — maintenance automatique de Coolify et des applications ;
- **Monitoring** — notifications de votre état de santé (Discord, Telegram, Email) ;
- **Pre/Post deployment commands** — commandes exécutées avant/après le déploiement ;
- **Scheduled tasks** — tâches automatisées sur votre serveur ;
- **Back up to S3** — sauvegardes de bases de données et applications vers un stockage compatible S3 ;
- **Audit logs** — historique des actions de votre équipe.

Deux boutons en bas : **Skip onboarding** (passer) et **Get Started** (suivre la présentation). Dans la vidéo, l'auteur fait **Skip onboarding** — vous pouvez aussi suivre l'onboarding pour découvrir l'outil.

![Coolify — écran d'onboarding « What is Coolify? »](captures/14-coolify-onboarding.jpg)

---

## 6. Comprendre l'interface et créer un projet

### 6.1 Le Dashboard

Vous arrivez sur le **Dashboard** (« Your self-hosted infrastructure. »). Il contient trois blocs :

- **Projects** — la liste de vos projets (vide au départ) ;
- **Servers** — un serveur `localhost` déjà enregistré avec le libellé *« This is the server where Coolify is running on. Don't delete this! »* (ne le supprimez pas) ;
- **Deployments** — les déploiements en cours, avec un bouton **Cleanup Queues**.

![Coolify — Dashboard initial, projet vide et serveur localhost](captures/15-coolify-dashboard-empty.jpg)

### 6.2 La barre latérale

La navigation de gauche donne accès à :

| Entrée | Rôle |
|---|---|
| **Dashboard** | Vue d'ensemble |
| **Projects** | Projets et environnements (par défaut `production`) |
| **Servers** | Serveurs gérés par Coolify |
| **Sources** | Connexions Git (GitHub, GitLab, Gitea…) |
| **Destinations** | Cibles de déploiement (Docker réseaux, Swarm…) |
| **S3 Storages** | Buckets S3 pour les sauvegardes |
| **Shared Variables** | Variables partagées entre ressources |
| **Notifications** | Canaux d'alerte (Discord, Telegram, Email…) |
| **Keys & Tokens** | Clés SSH et jetons API |
| **Tags** | Étiquettes |
| **Terminal** | Terminal web sur le serveur |
| **Profile** | Profil utilisateur |
| **Teams** | Équipes (ici `Root Team`) |
| **Settings** | Réglages de l'instance |
| **Sponsor us / Feedback / Logout** | Liens annexes |

### 6.3 Créer un projet

1. Allez dans **Projects** (ou depuis le Dashboard, bouton d'ajout de projet).
2. Le modal **New Project** s'ouvre :
   - **Name \*** — dans la vidéo : `Test` ;
   - **Description** (facultative) ;
   - note affichée : *« New project will have a default **production** environment. »*
3. Cliquez sur **Continue**.

![Coolify — modal New Project avec le nom Test](captures/16-coolify-new-project-modal.jpg)

4. Vous êtes redirigé vers la page **Resources** du projet `Test`, environnement `production`, avec un grand bouton **+ Add New Resource** (et en haut : **+ New**, **Clone**, **Delete Environment**).

![Coolify — page Resources du projet Test / production](captures/17-project-production-resources.jpg)

---

## 7. Ajouter une ressource : vue d'ensemble

Cliquez sur **+ Add New Resource** (ou **+ New**). La page **New Resource** (*« Deploy resources, like Applications, Databases, Services… »*) propose un champ **Type / to search…** et les catégories suivantes :

### Applications — Git Based

- **Public Repository** — déployer n'importe quel dépôt public (GitHub, GitLab, Gitea…) ;
- **Private Repository (with GitHub App)** — dépôts privés via l'application GitHub de Coolify ;
- **Private Repository (with Deploy Key)** — dépôts privés via une clé de déploiement.

### Docker Based

- **Dockerfile** — déployer un simple Dockerfile (sans Git) ;
- **Docker Compose Empty** — déployer une stack Docker Compose personnalisée ;
- **Docker Image** — déployer une image Docker existante depuis n'importe quel registre.

### Databases

- **PostgreSQL**, **MySQL**, **MariaDB**, **Redis**, **KeyDB**, **Dragonfly**, **MongoDB**, **ClickHouse** — bases de données prêtes à l'emploi (un clic, Coolify gère le conteneur, les identifiants, le stockage).

### Services

- Catalogue de services open source prêts à déployer (activepieces, Actualbudget, Affine, AnythingLLM, …) avec un moteur de recherche, un bouton **Reload List** et le lien *« Find more services here »*.

> L'auteur insiste : c'est l'intérêt du **open source / pas de vendor lock-in** — toutes ces briques sont déployables chez vous en quelques clics, et vos applications privées peuvent être connectées à vos dépôts Git.

![Coolify — New Resource, catégories Git Based et Docker Based](captures/18-new-resource-overview.jpg)

![Coolify — New Resource, bases de données et catalogue de services](captures/19-new-resource-databases-services.jpg)

---

## 8. Déployer PostgreSQL 17

### 8.1 Sélectionner le type de PostgreSQL

Dans **New Resource → Databases**, cliquez sur **PostgreSQL**. L'écran **Select a Postgresql type** s'affiche :

- **PostgreSQL 17 (default)** — « PostgreSQL is a powerful, open-source object-relational database system (no extensions). » ;
- **Supabase PostgreSQL (with extensions)** — alternative PostgreSQL avec beaucoup d'extensions ;
- **PostGIS (AMD only)** — extension géographique ;
- **PGVector (17)** — extension pour les données vectorielles.

L'énoncé précise : *« If you need extra extensions, you can select Supabase PostgreSQL (or others), otherwise select PostgreSQL 17 (default). »*

Dans la vidéo, l'auteur clique sur **PostgreSQL 17 (default)**.

![Coolify — écran Select a Postgresql type (PostgreSQL 17 par défaut)](captures/20-postgresql-select-type.jpg)

### 8.2 Démarrer la base

Un panneau latéral **Database Startup** s'ouvre à droite : *« Waiting for the process to start… »* avec un spinner. Coolify crée le conteneur et initialise la base ; aucune action de votre part.

![Coolify — panneau Database Startup](captures/21-database-startup.jpg)

### 8.3 Vérifier le résultat

Le panneau se ferme et la ressource apparaît dans **Resources** du projet, section **Databases**, sous le nom `postgresql-database-<identifiant>` (dans la vidéo : `postgresql-database-xcgjkscowk4k800g04c404cs`) avec une **pastille verte** en haut à droite de la carte (statut *Running*).

Vous pouvez cliquer sur la carte pour ouvrir sa **Configuration** : onglets **Configuration / Logs / Terminal / Backups**, avec le menu latéral *General, Environment Variables, Persistent Storage, Import Backups, Webhooks, Resource Limits, Resource Operations, Metrics, Tags, Danger Zone*. Le mot de passe et l'URL internes y sont masqués (icônes œil) ; l'image utilisée est du type `postgres:17-...`.

![Coolify — carte de la base PostgreSQL créée dans Resources (pastille verte)](captures/22-resource-postgresql-running.jpg)

---

## 9. Déployer un service open source : Glances

### 9.1 Rechercher le service

Retournez sur **+ New Resource** (Add New Resource) et tapez `glanc` dans le champ de recherche. Deux résultats apparaissent :

- **Glance** — *« A self-hosted dashboard that puts all your feeds in one place. »* ;
- **Glances** — *« An eye on your system »* (monitoring système léger en mode terminal).

L'auteur choisit **Glances** (outil de monitoring minimaliste côté serveur).

![Coolify — recherche « glanc » : Glance et Glances](captures/23-service-search-glances.jpg)

### 9.2 Déployer

Cliquez sur **Glances** puis sur **Deploy**. Un panneau **Service Startup** (« Logs ») s'ouvre et montre le démarrage des conteneurs du service.

![Coolify — panneau Service Startup (logs) après Deploy](captures/24-service-startup.jpg)

### 9.3 Récupérer l'URL générée

Une fois le service démarré, la page **Configuration** du service s'affiche :

- **Service Name** : `glances-e8o8kk88ck444gokg8ooggw0` ;
- **Services** : `Glances (nicolargo/glances:latest)` avec l'état **running (healthy)** ;
- un **domaine auto-généré** : `https://glances-e8o8kk88ck444gokg8ooggw0.49.12.205.153.sslip.io` (l'IP de votre serveur est intégrée dans le nom `sslip.io`) ;
- statut global **Running** en haut de la page.

L'auteur commente : « Coolify me génère automatiquement un nom de domaine. Bon, c'était un nom de domaine bidon, mais c'est pratique pour le début. »

![Coolify — service Glances Running, URL https://...sslip.io générée](captures/25-service-glances-running-url.jpg)

### 9.4 Ouvrir le dashboard Glances

Cliquez sur l'URL : le tableau de bord **Glances** (interface terminal dans le navigateur) s'ouvre :

- en-tête : distribution, uptime, date/heure, CPU modèle ;
- **LOAD** (1 min / 5 min / 15 min), **CPU** (user, system, idle, iowait…), **MEM** (utilisé, libre, cache, actif…), **SWAP** ;
- **NETWORK** (Rx/s, Tx/s par interface), **DISK I/O** (lectures/écritures par disque), **FILE SYSTEM** (usage par point de montage) ;
- **CONTAINERS** (8 conteneurs triés par consommation CPU : `coolify-redis`, `coolify-realtime`, `glances-…`, `coolify`, `postgresql-database-…`, `coolify-db`, `coolify-proxy`, `coolify-sentinel`…) ;
- la liste détaillée des **processus** (TASKS, PID, USER, MEM, CPU, COMMAND).

C'est le monitoring minimaliste « côté serveur » promis par la vidéo.

![Glances — dashboard de monitoring du serveur (CPU, mémoire, conteneurs, processus)](captures/26-glances-dashboard.jpg)

Retour sur le **Dashboard** de Coolify : le projet `Test` figure dans *Projects*, le serveur `localhost` dans *Servers*, et *Deployments* indique *« No deployments running. »*

![Coolify — Dashboard final avec le projet Test](captures/29-coolify-dashboard-final.jpg)

---

## 10. Activer les sauvegardes automatiques (S3)

### 10.1 Ouvrir la configuration de la base de données

Dans le projet, ouvrez la base PostgreSQL, puis l'onglet **Backups** (à côté de **Configuration / Logs / Terminal**). Le panneau latéral rappelle les sections disponibles : *General, Environment Variables, Persistent Storage, **Import Backups**, Webhooks, Resource Limits, Resource Operations, Metrics, Tags, Danger Zone*.

![Coolify — page Configuration d'une base PostgreSQL, onglet Backups](captures/27-database-configuration-backups-tab.jpg)

### 10.2 Ajouter une sauvegarde planifiée

Cliquez sur **Add** (dans la section **Scheduled Backups**). Le modal **New Scheduled Backup** s'ouvre avec :

- **Frequency \*** — expression **cron** (exemple indicatif : `0 0 * * *` ou `daily`) ; c'est ici que vous définissez « tous les X heures » ;
- **S3** — message rouge affiché tant qu'aucun stockage n'est configuré : **« No validated S3 Storages found. »** ;
- bouton **Save**.

![Coolify — modal New Scheduled Backup : champ Frequency et avertissement S3](captures/28-new-scheduled-backup-modal.jpg)

### 10.3 Connecter un stockage S3 puis valider

Pour que le bouton Save fonctionne, il faut d'abord un **stockage compatible S3** :

1. Créez un bucket chez un fournisseur compatible S3 : **AWS S3**, **Cloudflare R2** (que l'auteur cite/utilise), ou tout autre (MinIO, Scaleway, OVH, Backblaze B2…) ;
2. Récupérez les identifiants (endpoint, clé d'accès, secret, nom du bucket, région) ;
3. Dans Coolify, barre latérale → **S3 Storages** → **New Storage** : renseignez et validez le stockage ;
4. Revenez dans **Database → Backups → Add** : la liste S3 propose désormais le stockage validé ; choisissez-le, définissez la **fréquence cron** et cliquez sur **Save**.

L'auteur rappelle l'intérêt économique : ce service de sauvegarde gérée est facturé 5 à 10 €/mois chez un hébergeur classique ; ici, vous ne payez que le stockage S3 utilisé.

---

## 11. Après la vidéo : bonnes pratiques pour la production

La vidéo est un tutoriel de démarrage : voici les compléments utiles avant d'utiliser ce serveur en production.

- **Sauvegardez `/data/coolify/source/.env`** hors du serveur (gestionnaire de mots de passe), comme le script le recommande. C'est aussi ce fichier qui contient le mot de passe chiffré de Coolify.
- **HTTPS et nom de domaine** : en HTTP sur l'IP avec le port 8000, ce n'est pas adapté à l'exposition publique. Associez un vrai domaine à vos services (Coolify embarque Traefik + Let's Encrypt : ajoutez le domaine dans la configuration de la ressource et activez SSL) et restreignez l'accès à l'interface Coolify.
- **Pare-feu Hetzner** : ajoutez un Firewall (ou UFW) n'ouvrant que le nécessaire : 22 (SSH), 80/443 (services web). Ouverture de 8000 à restreindre ou fermer après avoir configuré un accès sécurisé à l'interface.
- **SSH par clé uniquement** : c'est déjà le cas (pas de mot de passe root) ; envisagez un utilisateur non-root avec `sudo`.
- **Mises à jour** : `sudo apt update && sudo apt upgrade -y` régulièrement, et suivre les mises à jour de Coolify depuis l'interface.
- **Dimensionnement** : le CX22 (2 vCPU / 4 Go / 40 Go) suffit pour quelques services ; augmentez le plan si vous empilez des bases et des applications.
- **Réseau sslip.io** : les domaines generés sont pratiques pour tester, mais remplacez-les par vos propres domaines en production.
- **Nettoyage** : comme l'auteur, supprimez le serveur de démonstration dans la console Hetzner lorsque vous avez terminé (`Delete` dans la console, en veillant à ne pas supprimer un serveur conservé), pour ne plus être facturé.

---

## 12. Récapitulatif express

```text
1) HETZNER (console.hetzner.com)
   Create Server → Location Europe · Image Ubuntu 24.04
   · Type Shared vCPU (x86) · Plan CX22 (2 vCPU / 4 Go / 40 Go, ~3,95 €/mois)
   · SSH key : associer votre clé · Name : libre
   · Create & Buy now → noter l'IPv4 (total ≈ 4,55 €/mois TTC)

2) SSH
   ssh -i ~/.ssh/id_rsa root@<IP>
   → répondre « yes » à l'empreinte → invite root@ubuntu-...:~#

3) INSTALLATION COOLIFY
   curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash
   → attendre « Congratulations! »
   → sauvegarder /data/coolify/source/.env hors du serveur

4) COMPTE ADMIN
   http://<IP>:8000 → Create an account (Name / Email / Password 8+ car.)
   → Register → Skip onboarding (ou Get Started)

5) PROJET
   Dashboard → New Project (ex. « Test ») → Continue
   → Resources → + Add New Resource

6) BASE POSTGRESQL
   New Resource → Databases → PostgreSQL
   → Select a Postgresql type → PostgreSQL 17 (default)
   → Database Startup → carte « postgresql-database-… » avec pastille verte

7) SERVICE DE MONITORING
   New Resource → rechercher « glanc » → choisir Glances → Deploy
   → Service Startup → Configuration Running
   → ouvrir l'URL https://glances-…sslip.io

8) SAUVEGARDES
   Database → onglet Backups → Add
   → Frequency (cron, ex. « 0 0 * * * ») + S3 Storage validé
   (créer d'abord le stockage via S3 Storages → New Storage : AWS S3, Cloudflare R2, etc.)
   → Save
```

---

## 13. Ajouter les applications : Supabase, Umami, DocuSeal, ExcaliDash, cal.diy, Dub et Shlink

Cette section complète le guide pour héberger six applications sur le même serveur Hetzner + Coolify : **Supabase**, **ExcaliDash**, **Dub (dub.link)**, **Umami**, **DocuSeal** et **cal.diy**. État du catalogue de services Coolify (vérifié en décembre 2026, dépôt `coollabsio/coolify`) :

| Application | Déploiement dans Coolify | RAM estimée | Disque | Difficulté |
|---|---|---|---|---|
| Supabase | Template **Supabase** (Services) — 15 conteneurs | 2,5 – 4 Go | 5 – 10 Go | Facile (mais lourd) |
| Umami | Template **Umami** (Umami 3.5.0 + Postgres 16) | 0,2 – 0,4 Go | < 1 Go | Très facile |
| DocuSeal | Template **DocuSeal** (SQLite) ou **DocuSeal with Postgres** | 0,3 – 0,6 Go | ~1 Go + documents | Très facile |
| ExcaliDash | Pas de template → **Docker Compose Empty** (recette officielle) | 0,2 – 0,4 Go | < 1 Go | Facile |
| cal.diy | Pas de template actif (`calcom` masqué) → **Docker Compose / Git**, x86 uniquement | 1,5 – 2,5 Go | 4 – 6 Go | Difficile, édition communautaire |
| Dub (dub.link) | **Non supporté** en Docker/Coolify (Vercel + Tinybird + Upstash + PlanetScale + R2) | — | — | À éviter en auto-hébergé |

### 13.1 Préparer le serveur, le DNS et les sous-domaines

#### Dimensionnement

Le CX22 de la vidéo (2 vCPU / 4 Go / 40 Go) ne suffit pas : Supabase seul demande 4 Go minimum, et il faut ajouter le socle Coolify (≈ 1 Go) + les quatre autres applications. Plans Hetzner Cloud **Cost-Optimized** (prix HT/mois, Europe, 20 To de trafic inclus) :

| Plan | vCPU / RAM / Disque NVMe | Prix HT/mois | Verdict |
|---|---|---|---|
| CX23 | 2 / 4 Go / 40 Go | 5,99 € | Insuffisant |
| **CX33** | 4 / 8 Go / 80 Go | **8,99 €** | Minimum « juste » (Supabase + le reste, peu de marge) |
| **CX43** | 8 / 16 Go / 160 Go | **16,49 €** | **Recommandé** pour les 5 applications + Coolify |
| CX53 | 16 / 32 Go / 320 Go | 29,99 € | Confortable / trafic élevé |
| CAX21 (Arm) | 4 / 8 Go / 80 Go | 10,99 € | Déconseillé (cal.diy amd64 uniquement) |
| CAX31 (Arm) | 8 / 16 Go / 160 Go | 21,49 € | Plus cher que CX43 et Arm → à éviter |

La gamme **Regular Performance** (CPX) est plus chère sans bénéfice ici (CPX32 8 Go : 30,49 € HT ; CPX42 16 Go : 59,49 € HT). La gamme a évolué depuis la vidéo (CX22 remplacé par CX23, tarifs revus) : vérifiez le prix affiché à la commande.

**Passer du CX22 au CX43** : l'opération conserve toutes les données (disque, Coolify, volumes Docker) ; procédure détaillée pas à pas en [section 14](#14-redimensionner-le-serveur-cx22-vers-cx43-sans-perdre-coolify).

#### Sous-domaines DNS

Créez un enregistrement **A** par application, pointant vers l'IPv4 du serveur :

| Sous-domaine (exemple) | Cible | Usage |
|---|---|---|
| `supabase.exemple.com` | IP du serveur | Passerelle Supabase (API + Studio) — port 8000 du conteneur Envoy |
| `umami.exemple.com` | IP du serveur | Umami — port 3000 |
| `docuseal.exemple.com` | IP du serveur | DocuSeal — port 3000 |
| `excalidash.exemple.com` | IP du serveur | ExcaliDash — frontend port 8080 |
| `cal.exemple.com` | IP du serveur | cal.diy — port 3000 |
| `liens.exemple.com` | IP du serveur | Shlink (domaine des liens courts) — port 8080 |
| `shlink.exemple.com` | IP du serveur | Console web Shlink — port 8080 |

Sans nom de domaine, Coolify génère des URL `…sslip.io` : pratique pour tester, à remplacer en production. Coolify (Traefik + Let's Encrypt) délivre le certificat HTTPS automatiquement dès que le domaine pointe sur le serveur.

#### Règles communes à tous les déploiements

1. **Pare-feu** : n'ouvrir que 22 (SSH), 80 et 443 (web). Restreindre ou fermer 8000 (interface Coolify) après avoir sécurisé l'accès.
2. **Ordre conseillé** : Umami → DocuSeal → ExcaliDash → Supabase → cal.diy (du plus léger au plus lourd).
3. **Où se configure le domaine** : pour les templates, la variable `SERVICE_URL_<SERVICE>_<PORT>` (par ex. `SERVICE_URL_UMAMI_3000`) contient l'URL générée `…sslip.io`. Remplacez-la par `https://umami.exemple.com` dans **Environment Variables** avant **Deploy**, ou modifiez-la après coup dans onglet **Domains** / **Environment Variables** puis **Redeploy**. Les templates utilisent aussi des variables magiques générées par Coolify : `SERVICE_PASSWORD_*`, `SERVICE_USER_*`, `SERVICE_BASE64_*`, `SERVICE_FQDN_*` — ne les inventez pas, Coolify les remplit.
4. **Emplacement** : projet → environnement **Production** → **+ New Resource** → catégorie **Services** (ou **Docker Based** pour ExcaliDash/cal.diy).
5. **Vérification** : après **Deploy**, le panneau **Service Startup** montre les logs ; attendez le statut **Running** et les healthchecks verts. En cas d'échec : **Logs** du service.
6. **Sauvegardes** : configurez d'abord un stockage S3 (voir section 10), puis sauvegardez les volumes/persistances et bases. Pour les services Compose, faites en plus des sauvegardes de volumes (S3/Snapshots Hetzner) ou un `pg_dump` planifié.

---

### 13.2 Supabase (template en un clic)

Dans **New Resource → Services**, tapez `supabase` : le template **Supabase** (« The open source Firebase alternative ») demande Coolify **≥ 4.0.0-beta.228** (mettre Coolify à jour si nécessaire via **Settings → Update**).

1. **+ New Resource → Services** → tapez `supabase` → choisissez **Supabase**.
2. Coolify prépare la stack de **15 conteneurs** : `supabase-envoy` (passerelle API, port 8000), `supabase-studio`, `supabase-db` (Postgres 17), `supabase-auth`, `supabase-rest`, `realtime-dev`, `supabase-storage`, `supabase-minio` (Silo), `minio-createbucket`, `imgproxy`, `supabase-meta`, `supabase-edge-functions`, `supabase-supavisor`, `supabase-analytics` (Logflare), `supabase-vector`.
3. **Environment Variables** :
   - tous les secrets (mot de passe Postgres, JWT, clés anon/service_role, identifiants dashboard) sont générés automatiquement — ne les modifiez pas sauf besoin ;
   - optionnel mais recommandé sur un serveur partagé : passez `FUNCTIONS_MEMORY_LIMIT` de sa valeur par défaut (`2g`) à `512m` pour éviter qu'Edge Functions réclame 2 Go.
4. **Domaine** : remplacez l'URL du service `supabase-envoy` (`SERVICE_URL_SUPABASEENVOY_8000`) par `https://supabase.exemple.com`. Une seule URL publique suffit : elle sert de passerelle (API REST `/rest/v1`, Auth `/auth/v1`, Storage `/storage/v1`, Realtime `/realtime/v1`, Edge Functions `/functions/v1`, et Studio à la racine).
5. Cliquez **Deploy**. Le démarrage est long (plusieurs minutes, 15 conteneurs). Suivez **Service Startup** jusqu'à **Running** avec healthchecks verts.
6. Récupérez dans **Environment Variables** du service :
   - **login dashboard** : `SERVICE_USER_ADMIN` / `SERVICE_PASSWORD_ADMIN` (valeurs injectées dans `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD` d'Envoy) ;
   - **URL publique** : `SERVICE_URL_SUPABASEENVOY` ;
   - **clés API** : `SERVICE_SUPABASEANON_KEY` (clé `anon`, côté client) et `SERVICE_SUPABASESERVICE_KEY` (clé `service_role`, confidentielle, jamais dans un navigateur).
7. Ouvrez `https://supabase.exemple.com` → page de connexion du Studio Dashboard → connectez-vous avec les identifiants ci-dessus.
8. **Post-déploiement** :
   - créez vos tables via le **Table Editor** / **SQL Editor** du Studio (ou migrations `supabase` CLI avec l'URL publique et la clé anon) ;
   - ne publiez jamais le port Postgres 5432 : passez par la passerelle HTTPS ;
   - **sauvegardes** : la base vit dans le service Compose. Faites un `pg_dump` planifié (cron sur le serveur, utilisateur `postgres`/mot de passe `SERVICE_PASSWORD_POSTGRES`) vers un bucket S3, et/ou des snapshots Hetzner ; sauvegardez aussi le volume Storage/MinIO ;
   - **si la mémoire manque** : l'installation officielle minimale de Supabase exclut Logs & Analytics (Logflare/Vector). Le template Coolify les inclut ; en cas de manque de RAM sur CX33, réduisez `FUNCTIONS_MEMORY_LIMIT`, voire repartez du `docker-compose.yml` officiel Supabase (sans analytics) via **Docker Compose Empty**.
9. **Mise à jour** : les versions d'images sont figées dans le template ; pour les faire évoluer, créez un nouveau service depuis le template mis à jour ou adaptez le compose (les volumes de données conservent la base).

---

### 13.3 Umami (template en un clic)

Le template déploie `ghcr.io/umami-software/umami:3.5.0` + `postgres:16-alpine` (base `umami`), avec santé vérifiée sur `/api/heartbeat`.

1. **+ New Resource → Services** → recherchez `umami` → choisissez **Umami**.
2. Coolify génère automatiquement : `SERVICE_USER_POSTGRES`, `SERVICE_PASSWORD_POSTGRES`, `SERVICE_PASSWORD_64_UMAMI` (`APP_SECRET`), `POSTGRES_DB=umami`.
3. **Domaine** : remplacez `SERVICE_URL_UMAMI_3000` par `https://umami.exemple.com`.
4. **Deploy** → attendre **Running** (healthcheck vert).
5. Ouvrez `https://umami.exemple.com` → connectez-vous avec le compte par défaut **`admin` / `umami`** → changez immédiatement le mot de passe (menu **Settings / Profile** — Umami 3.x peut imposer ce changement).
6. **Settings → Websites → Add website** : nom (ex. `monsite`), domaine (ex. `exemple.com`). Copiez le script de suivi :
   ```html
   <script defer src="https://umami.exemple.com/script.js" data-website-id="<ID_AFFICHE>"></script>
   ```
   et collez-le dans le `<head>` de votre site. Vérifiez qu'une visite apparaît dans **Realtime / Dashboard**.
7. **Sauvegardes** : volume `postgresql-data` + base `umami` (petite) ; sauvegarde S3 du volume ou `pg_dump` planifié.
8. **Mise à jour** : tirez une version plus récente de l'image `umami-software/umami` dans le compose / redéployez.

---

### 13.4 DocuSeal (template en un clic)

Deux templates disponibles : **DocuSeal** (image `docuseal/docuseal:3.3.6`, base SQLite dans le volume `/data`) et **DocuSeal with Postgres** (base `postgres:18-alpine`, recommandé pour un usage multi-utilisateurs ou volumineux).

1. **+ New Resource → Services** → recherchez `docuseal` → choisissez **DocuSeal** (perso) ou **DocuSeal with Postgres** (équipe).
2. Le template définit automatiquement `SERVICE_URL_DOCUSEAL_3000` et `HOST=${SERVICE_URL_DOCUSEAL}`.
3. **Domaine** : remplacez `SERVICE_URL_DOCUSEAL_3000` par `https://docuseal.exemple.com`.
4. **Deploy** → attendre **Running** (healthcheck `wget` sur le port 3000).
5. Ouvrez l'URL : au premier lancement, **créez le compte administrateur** (le premier inscrit devient admin). Ajoutez ensuite vos utilisateurs et rôles.
6. **Email (SMTP)** indispensable pour envoyer les demandes de signature : dans **Environment Variables**, ajoutez (valeurs selon votre fournisseur — Brevo, Resend, Mailgun… ont des paliers gratuits) :
   ```text
   SMTP_ADDRESS=smtp.brevo.com
   SMTP_PORT=587
   SMTP_USERNAME=<login>
   SMTP_PASSWORD=<mot de passe SMTP>
   SMTP_FROM=documents@exemple.com
   ```
   puis **Redeploy**. (Voir la page de configuration DocuSeal pour les variantes TLS/AUTH ; certains réglages sont aussi accessibles dans les paramètres de l'application.)
7. **Modèles et signature** : **Templates → New** → importez un PDF (ou partez de zéro) → placez les champs (Signature, Nom, Date, Texte…, rôles des signataires) → **Save**. Envoyez ensuite une demande via le formulaire de soumission ou l'API ; les signataires reçoivent l'email, signent dans le navigateur, le PDF signé et les événements sont tracés.
8. **Stockage / sauvegardes** : tout est dans le volume `/data` (base SQLite + PDF). Configurez une sauvegarde S3/snapshot du volume ; en version Postgres, sauvegardez en plus la base. Les documents restent privés (ne les stockez pas dans un bucket public).
9. **Édition** : licence AGPL, édition Community gratuite ; certaines fonctions avancées (marque blanche, SMS, vérifications d'identité) nécessitent l'édition Pro payante. Les marques/couleurs de base restent configurables dans l'application.

---

### 13.5 ExcaliDash (Docker Compose Empty)

ExcaliDash n'a pas de template Coolify, mais la doc officielle fournit une recette Coolify/Portainer prête à coller (v0.7.0 ; une v0.7.1 existe déjà sur GitHub — vérifiez sur la page Releases avant de figer les tags).

1. **+ New Resource → Docker Based → Docker Compose Empty** (ou dans **New Resource**, cherchez « Docker Compose Empty »).
2. Nommez la ressource `excalidash` et collez le compose suivant dans l'éditeur :

```yaml
services:
  backend:
    image: zimengxiong/excalidash-backend:0.7.0
    init: true
    environment:
      DATABASE_PROVIDER: sqlite
      DATABASE_URL: file:/app/prisma/dev.db
      PORT: 8000
      NODE_ENV: production
      AUTH_MODE: local
      FRONTEND_URL: ${SERVICE_URL_FRONTEND}
      TRUST_PROXY: "1"
      JWT_SECRET: ${SERVICE_PASSWORD_64_JWT}
      CSRF_SECRET: ${SERVICE_PASSWORD_64_CSRF}
    volumes:
      - backend-data:/app/prisma
    restart: unless-stopped
    healthcheck:
      test:
        [
          "CMD",
          "node",
          "-e",
          "require('http').get('http://127.0.0.1:8000/health', (r) => process.exit(r.statusCode === 200 ? 0 : 1))",
        ]
      interval: 30s
      timeout: 10s
      retries: 3
  frontend:
    image: zimengxiong/excalidash-frontend:0.7.0
    environment:
      - SERVICE_FQDN_FRONTEND_8080
    depends_on:
      - backend
    restart: unless-stopped
volumes:
  backend-data:
```

3. Les secrets `${SERVICE_PASSWORD_64_JWT}` et `${SERVICE_PASSWORD_64_CSRF}` sont générés automatiquement par Coolify ; `${SERVICE_URL_FRONTEND}` est résolu à partir du domaine du frontend.
4. **Environnement / Domaines** : le seul service exposé est **frontend** sur le port **8080** (nginx proxifie `/api/*` et `/socket.io/*` vers `backend:8000`, qui reste interne). Renseignez `SERVICE_FQDN_FRONTEND_8080=https://excalidash.exemple.com` ou, dans l'onglet **Domains**, associez `https://excalidash.exemple.com` à `frontend` port `8080`. **N'exposez jamais** le backend en 8000.
5. **Deploy** → vérifiez que le healthcheck backend (`/health`) passe et que le frontend répond.
6. Ouvrez `https://excalidash.exemple.com` : `AUTH_MODE=local` affiche la création de compte/connexion locale. Créez un compte, dessinez un tableau, rechargez la page pour vérifier la persistance (volume `backend-data`, fichier SQLite `/app/prisma/dev.db`).
7. **Collaboration temps réel** : elle passe par Socket.IO via le frontend ; Traefik gère le WebSocket sans réglage supplémentaire grâce à `TRUST_PROXY=1` et à l'URL HTTPS correcte.
8. **Sauvegardes** : sauvegardez le volume `backend-data` (S3/snapshot), c'est toute votre base. Pour une sauvegarde à chaud, arrêtez brièvement la stack ou copiez le fichier SQLite via le Terminal du conteneur.
9. **Évolutions** : pour passer à Postgres, S3 ou OIDC plus tard, changez les variables d'environnement du backend selon la documentation ExcaliDash ; mettez à jour les tags d'images des deux services ensemble.

---

### 13.6 cal.diy (Docker Compose / Git — édition communautaire)

**Avertissements** (README officiel) : cal.diy est l'édition communautaire open source (MIT) de Cal.com, avec tout le code commercial/entreprise retiré. Elle est **strictement recommandée pour un usage personnel, non-production** ; il n'y a pas de version hébergée. Les images sont **amd64 uniquement** : serveur x86 (CX/CPX) obligatoire, pas de CAX Arm. Le template Coolify `calcom` existe mais est **masqué** (`ignore: true`) et ne correspond pas à cal.diy : ne l'utilisez pas.

La stack requiert 4 conteneurs : **Postgres 16**, **Redis**, **calcom** (web Next.js, port 3000) et **calcom-api** (API v2, port 80). Comptez 1,5 – 2,5 Go de RAM et 4 – 6 Go de disque (build compris).

#### Étapes

1. **Prérequis** : serveur CX43 ou plus, SMTP (Brevo/Resend), accès SSH possible. Générez les secrets sur votre poste ou via le Terminal Coolify :
   ```bash
   openssl rand -base64 32          # NEXTAUTH_SECRET
   openssl rand -hex 32             # CALENDSO_ENCRYPTION_KEY (32 octets pour AES256)
   npx web-push generate-vapid-keys # NEXT_PUBLIC_VAPID_PUBLIC_KEY + VAPID_PRIVATE_KEY
   ```
2. **Créer la ressource** : **+ New Resource → Public Repository** → URL `https://github.com/calcom/cal.diy` → branche `main` → **Build Pack : Docker Compose** → Base Directory `/` → Compose file `/docker-compose.yml` → **Continue**. (L'image web préconstruite `calcom.docker.scarf.sh/calcom/cal.diy` existe dans le compose ; l'API v2 nécessite un build depuis `apps/api/v2/Dockerfile`.)
3. **Adapter le compose** (éditeur **Edit Compose**) :
   - supprimez le service `studio` (Prisma Studio, inutile et risqué en production) ;
   - supprimez les mappings `ports:` publics (calcom `3000:3000`, redis `127.0.0.1:6379:6379`, API `80:80`) : l'accès public passe par Traefik/Coolify, les autres services restent sur le réseau interne `stack` ;
   - remplacez les identifiants en dur de la base (`unicorn_user` / `magical_password`) par des variables :
     ```yaml
     database:
       environment:
         POSTGRES_USER: ${SERVICE_USER_POSTGRES}
         POSTGRES_PASSWORD: ${SERVICE_PASSWORD_POSTGRES}
         POSTGRES_DB: calendso
     ```
   - construisez `DATABASE_URL` avec ces identifiants : `postgresql://${SERVICE_USER_POSTGRES}:${SERVICE_PASSWORD_POSTGRES}@database:5432/calendso` et reportez-la dans `DATABASE_URL`, `DATABASE_DIRECT_URL`, `DATABASE_READ_URL`, `DATABASE_WRITE_URL` ;
   - supprimez `env_file: .env` et listez dans `environment:` de `calcom` et `calcom-api` les variables ci-dessous en `${...}` (elles viennent de l'onglet **Environment Variables** de Coolify) ;
   - conservez les volumes `database-data` et `redis-data`.
4. **Environment Variables Coolify** (tableau ci-dessous) : renseignez au minimum `NEXT_PUBLIC_WEBAPP_URL`, `NEXTAUTH_URL`, `NEXT_PUBLIC_API_V2_URL`, `NEXTAUTH_SECRET`, `CALENDSO_ENCRYPTION_KEY`, les clés VAPID et le SMTP.

   | Variable | Valeur |
   |---|---|
   | `NEXT_PUBLIC_WEBAPP_URL` | `https://cal.exemple.com` |
   | `NEXTAUTH_URL` | `https://cal.exemple.com` |
   | `NEXT_PUBLIC_API_V2_URL` | `https://cal.exemple.com/api/v2` (ou sous-domaine dédié si vous exposez `calcom-api`) |
   | `NEXTAUTH_SECRET` | `openssl rand -base64 32` |
   | `CALENDSO_ENCRYPTION_KEY` | `openssl rand -hex 32` |
   | `DATABASE_URL` / `DATABASE_DIRECT_URL` | `postgresql://…@database:5432/calendso` |
   | `REDIS_URL` | `redis://redis:6379` |
   | `NEXT_PUBLIC_VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` | clés web-push générées |
   | `CALCOM_TELEMETRY_DISABLED` | `1` |
   | `EMAIL_FROM` | `cal@exemple.com` |
   | `EMAIL_SERVER_HOST` / `EMAIL_SERVER_PORT` / `EMAIL_SERVER_USER` / `EMAIL_SERVER_PASSWORD` | réglages SMTP (Brevo, Resend…) |
   | `SERVICE_USER_POSTGRES` / `SERVICE_PASSWORD_POSTGRES` | générées par Coolify (ou valeurs choisies) |

5. **Domaine** : dans l'onglet **Domains**, associez `https://cal.exemple.com` au service **`calcom`**, port **3000** uniquement. (`calcom-api` reste interne ; l'API v2 est servie via la réécriture `/api/v2` du web app, `REWRITE_API_V2_PREFIX=true` dans le compose.)
6. **Deploy** : le build du monorepo est **long** (souvent 10–30 min et gourmand en RAM/CPU). Points de vigilance connus par le README :
   - le dépôt utilise des **sous-modules** (`git clone --recursive`) : si le build échoue sur un sous-module, clonez le dépôt en SSH avec `--recursive` puis construisez l'image sur le serveur ;
   - une **base de données doit être disponible pendant le build** (build Next.js) ;
   - `DOCKER_BUILDKIT=0 docker compose build calcom` est parfois requis (cf. README « Building from source with Docker »). Dans ce cas, construisez l'image manuellement en SSH et faites pointer un **Docker Compose Empty** vers l'image locale (`image: caldi/web:local` + `pull_policy: never`), ou utilisez l'image préconstruite pour `calcom`.
7. **Premier démarrage** : ouvrez `https://cal.exemple.com` → un **assistant de configuration** crée le premier utilisateur. Si l'étape « Connect your Calendar » bloque, allez directement sur `https://cal.exemple.com/event-types` : les intégrations calendrier s'ajoutent plus tard dans **Settings → Integrations**. Vérifiez que la base est bien migrate/seedée (sinon suivez les commandes Prisma du README dans le Terminal du conteneur `calcom`).
8. **Sauvegardes** : volume `database-data` (toute la base) + `redis-data` (cache) ; planifiez un `pg_dump` vers S3 ou un snapshot Hetzner avant chaque mise à jour.
9. **Mise à jour** : sauvegarde → changement de commit/tag → Redeploy. Testez d'abord sur une copie si possible.
10. **Limites** : édition communautaire, fonctions entreprise retirées, pas de support commercial ; pour un usage professionnel critique, préférez Cal.com hébergé ou on-prem enterprise.

---

### 13.7 Dub (dub.link) : non supporté — alternatives Dub Cloud et Shlink

La documentation Dub indique explicitement que **Docker n'est pas supporté**. L'auto-hébergement officiel exige : **Vercel** (Next.js), **Tinybird** (ClickHouse pour l'analytique), **Upstash Redis + QStash**, **PlanetScale MySQL**, **Cloudflare R2 / AWS S3**, OAuth GitHub et un SMTP. Ce n'est pas déployable « tel quel » sur Hetzner + Coolify.

#### Option A — Dub Cloud (recommandé si vous voulez Dub)

- **Free** : 0 $ — 25 nouveaux liens/mois, 1 000 événements suivis/mois, 1 utilisateur, 3 domaines personnalisés, API, QR codes, usage commercial autorisé (fair use).
- **Pro** : 30 $/mois (1 000 liens/mois, 50 000 événements, 10 domaines, 3 utilisateurs) ; **Business** : 90 $/mois (10 000 liens, 250 000 événements) ; essai 14 jours.

#### Option B — Auto-hébergement officiel (coûteux et complexe)

- PlanetScale MySQL : offre gratuite supprimée ; le moins cher ≈ **30 – 39 $/mois** (Neki PS-10, 1/8 vCPU, 1 Go).
- Vercel Pro : **20 $/utilisateur/mois** en usage commercial (Hobby gratuit mais non commercial).
- Tinybird, Upstash, R2 : paliers gratuits ou facturation à l'usage (quelques dollars/mois au début).
- Total réaliste : **≥ 50 – 80 $/mois**, plus cher que Dub Pro, avec une pile hétérogène à maintenir. À réserver si un besoin de conformité impose l'auto-hébergement complet.

#### Option C — Shlink dans Coolify (alternative 100 % auto-hébergée)

Le template **Shlink** (liens courts + statistiques + API + QR codes) est dans le catalogue Coolify et tient dans quelques centaines de Mo. Moins riche que Dub (pas d'A/B testing, pas de ciblage géo/appareil), mais gratuit et intégré au serveur.

1. **+ New Resource → Services** → recherchez `shlink` → **Shlink** (image `shlinkio/shlink:5.1.8` + console web `shlinkio/shlink-web-client:4.9.0`).
2. Coolify génère la clé API initiale `SERVICE_BASE64_SHLINKAPIKEY` et définit `DEFAULT_DOMAIN=${SERVICE_FQDN_SHLINK}`.
3. **Domaines** :
   - `SERVICE_URL_SHLINK_8080` → `https://liens.exemple.com` (domaine court des liens générés) ;
   - `SERVICE_URL_SHLINKWEB_8080` → `https://shlink.exemple.com` (console web, pré-configurée avec l'URL et la clé API du serveur).
4. Dans **Environment Variables**, passez `IS_HTTPS_ENABLED=true` puis **Redeploy** pour que les liens générés soient en `https://` (le template le met à `false` par défaut).
5. Ouvrez la console web `https://shlink.exemple.com` → créez vos liens, QR codes, tags ; consultez les statistiques de clics.
6. **Sauvegardes** : volume `shlink-data` (base SQLite) ; ou basculez vers Postgres selon la doc Shlink.

---

### 13.8 Coûts mensuels récapitulatifs

| Poste | Coût |
|---|---|
| Serveur CX43 (16 Go, 8 vCPU, 160 Go) — recommandé | 16,49 € HT |
| IPv4 publique | ≈ 0,5 – 0,6 € HT |
| Backups automatiques Hetzner (option, +20 %) | ≈ 3,30 € HT |
| Domaines / SSL / Let's Encrypt | 0 € (hors achat du nom de domaine) |
| Licences Supabase, Umami, DocuSeal (Community), ExcaliDash, cal.diy | 0 € |
| SMTP (Brevo / Resend paliers gratuits) | 0 € |
| Shlink (alternative à Dub) | 0 € (inclus) |
| Dub Cloud (si retenu) | 0 € (Free) ou ≈ 28 € HT (~30 $) Pro/mois |

**Total** : ≈ **17 – 20 € HT/mois** pour les 5 applications auto-hébergées + Coolify (≈ **20 – 24 € TTC** si TVA 20 % applicable à votre compte). Version économe **CX33 8 Go** : ≈ **9,5 – 11,5 € HT/mois**, mais peu de marge mémoire. Les prix Hetzner sont donnés hors TVA (la vidéo affichait 4,55 € TTC pour 3,79 € HT). Ajoutez le coût Dub Cloud uniquement si vous choisissez cette option à la place de Shlink.

---

## 14. Redimensionner le serveur CX22 vers CX43 sans perdre Coolify

Le passage de **CX22** (2 vCPU / 4 Go / 40 Go) à **CX43** (8 vCPU / 16 Go / 160 Go) est une opération de **Rescale** (anciennement « Resize ») Hetzner : elle ne réinstalle pas le serveur. Le disque, `/data/coolify`, `/var/lib/docker/volumes`, les bases de données, l'IP publique, les DNS et les clés SSH sont **conservés**. Seules les ressources augmentent. Contraintes : le serveur doit être **éteint** pendant l'opération (coupure de quelques minutes) et le disque ne peut que grandir (pas de retour possible vers CX22).

### 14.1 Sauvegardes de sécurité

1. **Sauvegarder la configuration Coolify** :
   ```bash
   ssh root@<IP>
   cat /data/coolify/source/.env
   ```
   Copiez le contenu dans votre gestionnaire de mots de passe (ou `scp root@<IP>:/data/coolify/source/.env .`).
2. **Snapshot Hetzner** (optionnel mais recommandé) : console Hetzner → serveur → onglet **Snapshots** → **Create snapshot** (≈ 0,0143 €/Go/mois, quelques centimes pour 40 Go). À supprimer une fois le redimensionnement validé. Il permet de restaurer l'état exact en cas de problème.
3. Vérifiez que les sauvegardes S3 Coolify (section 10) des éventuelles bases sont à jour.

### 14.2 Arrêt propre du serveur

Ne coupez pas brutalement l'alimentation : faites un arrêt système pour que Docker, Coolify et PostgreSQL s'arrêtent proprement.

```bash
ssh root@<IP>
sudo shutdown -h now
```

Attendez dans la console Hetzner que le statut du serveur passe à **Off / Stopped** (la session SSH se ferme, c'est normal).

### 14.3 Rescale vers CX43

1. Console Hetzner → votre serveur → menu **Rescale** (ou **Resize** selon l'interface).
2. Choisissez le plan **CX43** (8 vCPU / 16 Go / 160 Go, 16,49 € HT/mois) — même localisation et même architecture x86, donc compatible.
3. Confirmez. Le disque passe de 40 à 160 Go et l'IP reste inchangée.
4. Démarrez le serveur (**Power on**).

### 14.4 Vérifications après redémarrage

```bash
ssh root@<IP>
nproc                  # doit afficher 8
free -h                # doit afficher ~16 Gi
lsblk && df -h /
```

- **RAM / CPU** : immédiats, aucune action.
- **Disque** : si `df -h /` affiche toujours 40 Go, développez la partition et le système de fichiers (fréquent sur les images cloud) :
  ```bash
  growpart /dev/sda 1     # remplacez sda1 par la partition réelle vue dans lsblk
  resize2fs /dev/sda1     # si système de fichiers ext4
  # ou : xfs_growfs /     # si XFS
  ```
  En cas de doute : `df -T /` donne le type de système de fichiers.

### 14.5 Vérifier Coolify et les applications

```bash
docker ps                # conteneurs Coolify, Traefik, bases et services doivent être Up
```

Puis ouvrez l'interface Coolify et chaque URL d'application :

- Coolify retrouve exactement ses projets, ressources et volumes (rien à réinstaller ni reconnecter) ;
- les certificats HTTPS et domaines continuent de fonctionner (même IP) ;
- si un conteneur ne redémarre pas : `docker logs <conteneur>` ou onglet **Logs** dans Coolify, puis **Redeploy**.

### 14.6 En cas de problème

- Console Hetzner → serveur → **Snapshots** → **Restore** sur le snapshot pris en 14.1 pour revenir à l'état d'avant le rescale.
- Le downgrade n'est pas possible en place : il faudrait recréer un serveur plus petit et migrer les données. Le CX43 est donc le palier recommandé pour héberger Supabase + cal.diy + les autres applications.

### 14.7 Coût

La facturation Hetzner est horaire avec plafond mensuel : après bascule, vous êtes facturé au tarif **CX43** (16,49 € HT/mois, hors IPv4 et backups) au prorata, au lieu du tarif CX22. La coupure dure typiquement 5 à 15 minutes.

---

## 15. Déployer une application avec Docker Compose et lui attribuer un domaine

### 15.1 Deux chemins pour créer la ressource

| Chemin | Quand l'utiliser | Où modifier le compose |
|---|---|---|
| **Docker Compose Empty** (**+ New → Docker Based**) | Le compose est collé directement dans Coolify (pas de dépôt Git) | **Edit Compose File** dans la configuration du service |
| **Public Repository** + Build strategy **Compose** | Le compose est dans un dépôt Git (mises à jour par commit/webhook) | Dans le dépôt Git (renseigner **Base Directory** + **Docker Compose Location**) |

Avec **Docker Compose Empty**, Coolify crée un *service défini par l'utilisateur* (user-defined Service) : pas de webhooks ni de previews de branches, mais tout le reste (variables, domaines, stockage, logs, terminal) fonctionne comme pour un template.

### 15.2 Docker Compose Empty : pas à pas

1. Projet → environnement (ex. `production`) → **+ New** → **Docker Compose Empty**.
2. Choisissez le **serveur** et la **destination**, puis collez le YAML dans **Docker Compose file**. Exemple minimal (application + base) :

```yaml
services:
  app:
    image: monimage/app:1.0
    environment:
      - DATABASE_URL=postgres://app:${SERVICE_PASSWORD_DB}@db:5432/app
      - APP_SECRET=${SERVICE_PASSWORD_64_APPSECRET}
    depends_on:
      - db
    restart: unless-stopped
  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=app
      - POSTGRES_PASSWORD=${SERVICE_PASSWORD_DB}
      - POSTGRES_DB=app
    volumes:
      - db-data:/var/lib/postgresql/data
volumes:
  db-data:
```

3. **Save** : Coolify analyse le YAML et crée la ressource (services détectés, variables d'environnement, stockage, domaines).
4. Dans **Environment Variables**, complétez les `${...}` déclarées. Les variables magiques `SERVICE_PASSWORD_*`, `SERVICE_USER_*`, etc. sont générées automatiquement (voir 15.4).
5. **Deploy** → suivez **Deployment Logs** jusqu'au statut **Running** (et healthchecks verts).

### 15.3 Règles d'écriture du compose

- **N'écrivez pas de section `ports:`** (sauf besoin très particulier) : elle publierait le port directement sur l'hôte et contournerait le proxy. Les services se parlent par leur nom (`db:5432`) sur le réseau interne créé par Coolify.
- Pour être accessible de l'extérieur, l'application doit écouter sur `0.0.0.0` dans le conteneur (pas seulement `127.0.0.1`).
- Les volumes nommés (`db-data`) sont gérés par Coolify et visibles dans **Persistent Storage** ; pensez à les sauvegarder.
- Si un service n'a pas de clé `restart`, Coolify ajoute `restart: unless-stopped` par défaut ; pour une tâche unique (migration/seed), mettez `restart: "no"`.
- Les variables `${VAR}` du YAML deviennent des variables éditables dans Coolify ; `${VAR:-défaut}` crée la variable avec une valeur initiale ; `${VAR:?}` la rend obligatoire avant déploiement.

### 15.4 Variables magiques générées par Coolify

Coolify génère domaine, identifiants et secrets à partir des noms de variables :

| Motif | Valeur générée |
|---|---|
| `SERVICE_URL_<SERVICE>_<PORT>` | URL complète (avec `https://`) routée vers le service et son port interne |
| `SERVICE_FQDN_<SERVICE>_<PORT>` | Nom de domaine seul (sans schéma) |
| `SERVICE_USER_<ID>` / `SERVICE_PASSWORD_<ID>` | Identifiant / mot de passe aléatoires (32 car.) |
| `SERVICE_PASSWORD_64_<ID>` | Mot de passe de 64 caractères |
| `SERVICE_BASE64_<ID>` / `SERVICE_HEX_<ID>` | Chaîne aléatoire (clé API, secret) |

Dans le nom d'une variable de domaine, le service Compose s'écrit en majuscules avec `-` et `.` remplacés par `_` (ex. `my-api` → `MY_API_3000`). Le dernier segment numérique est le port interne du conteneur.

### 15.5 Attribuer un nom de domaine

**Étape A — DNS.** Chez votre registrar/DNS, créez un enregistrement **A** : `app.exemple.com` → IPv4 de votre serveur Hetzner. Sans domaine personnalisé, Coolify génère une URL `https://…sslip.io` pour tester.

**Étape B — Déclarer le domaine dans Coolify.**

1. Ouvrez la ressource → onglet **Domains** → **Add domain**.
2. Choisissez le **Service** qui reçoit le trafic (ex. `app`, `frontend`…).
3. Saisissez l'URL avec **le port interne du conteneur** en suffixe :
   - port interne 3000 → `https://app.exemple.com:3000`
   - port interne 8080 → `https://excalidash.exemple.com:8080`
   - port interne 80 → `https://app.exemple.com` (sans suffixe)
4. Facultatif : un **chemin** (ex. `https://exemple.com/app:3000`).
5. **Save** puis **Deploy / Redeploy**.

Le suffixe `:3000` ou `:8080` n'est **pas** le port public visité : le navigateur utilise toujours `https://app.exemple.com` (ports 80/443). Ce suffixe indique uniquement à Traefik vers quel port **du conteneur** router la requête. Coolify configure Traefik et Let's Encrypt : le certificat HTTPS est délivré automatiquement dès que le DNS pointe sur le serveur.

**Méthode alternative — variable magique dans le compose.** Dans le service concerné, ajoutez dans `environment:` :

```yaml
services:
  frontend:
    image: zimengxiong/excalidash-frontend:0.7.0
    environment:
      - SERVICE_FQDN_FRONTEND_8080
```

ou, avec votre domaine explicite :

```yaml
      - SERVICE_URL_FRONTEND_8080=https://excalidash.exemple.com
```

Coolify génère l'URL (ou utilise celle fournie), la rend visible dans **Environment Variables** et crée le routage vers le port 8080. C'est le mécanisme utilisé par les templates (Umami, DocuSeal…) et la recette ExcaliDash : `SERVICE_URL_FRONTEND` peut ensuite être réutilisée dans une autre variable (ex. `FRONTEND_URL`).

### 15.6 Vérifier et dépanner

- **Plusieurs domaines** : ajoutez plusieurs entrées dans **Domains** pour le même service (autant de certificats gérés).
- **Plusieurs services publics** (ex. frontend + API) : une entrée **Add domain** par service, chacune avec son sous-domaine et son port interne.
- **« No Available Server »** : vérifiez que le service est *Running*, que le port interne indiqué est le bon, que l'application écoute sur `0.0.0.0`, et consultez **Deployment Logs** / **Runtime Logs**.
- **Application Git + Compose** : les domaines se configurent de la même façon dans **Domains** ; Coolify les ajoute via des labels proxy au déploiement.
- **URL publique connue de l'application** (redirections OAuth, liens dans les emails) : renseignez-la explicitement dans les variables d'environnement (ex. `NEXT_PUBLIC_WEBAPP_URL=https://app.exemple.com`, `HOST=https://app.exemple.com`) en plus du domaine déclaré.
- **Exemple concret (ExcaliDash)** : compose collé en **Docker Compose Empty** → **Domains → Add domain** → service `frontend`, URL `https://excalidash.exemple.com:8080` → Deploy. Le backend reste interne sur 8000.

---

## 16. Sécuriser le serveur Hetzner et Coolify (pare-feu, SSH, sauvegardes)

### 16.1 Pare-feu : Hetzner Cloud Firewall (première couche, gratuit)

Utilisez le **pare-feu réseau Hetzner** (console → **Firewalls** → **Create Firewall**) plutôt que UFW seul : il filtre avant que le trafic n'atteigne le serveur, et les ports publiés par Docker (`ports:` dans un compose) ne le contournent pas — contrairement à UFW qui laisse passer les ports Docker.

Règles **Inbound** recommandées :

| Protocole / Port | Source | Rôle |
|---|---|---|
| TCP 22 (SSH) | Votre IP publique `/32` (ou « Any » si IP dynamique, protégé par clé + fail2ban) | Administration SSH |
| TCP 80 | `0.0.0.0/0`, `::/0` | Redirection HTTP → HTTPS (Let's Encrypt) |
| TCP 443 | `0.0.0.0/0`, `::/0` | Applications HTTPS |
| ICMP (option) | `0.0.0.0/0` | Ping / diagnostic |
| **Tout le reste** | — | **Refusé** (dont 8000, 5432, 6379, etc.) |

- **Outbound** : laissez autoriser (nécessaire pour `apt`, pulls Docker, SMTP, S3).
- Appliquez le firewall au serveur (onglet **Servers** du firewall).
- Vérifiez depuis l'extérieur : `nmap -Pn <IP>` ne doit montrer que 22, 80, 443.

### 16.2 Protéger l'interface Coolify (port 8000)

Le dashboard Coolify sur `http://<IP>:8000` ne doit pas rester ouvert au public (il contrôle tout Docker sur le serveur). Trois options :

1. **Restreindre 8000 à votre IP** dans le firewall Hetzner (règle TCP 8000 → votre IP/32). Le plus simple.
2. **Fermer 8000** et passer par un **tunnel SSH** :
   ```bash
   ssh -L 8000:127.0.0.1:8000 root@<IP>
   ```
   puis ouvrir `http://localhost:8000` depuis votre poste.
3. **Mettre Coolify derrière HTTPS** : dans Coolify, renseignez **Instance's Domain** (ex. `https://coolify.exemple.com`, enregistrement DNS A préalable) pour que Traefik le serve avec Let's Encrypt, puis fermez 8000. (Un VPN type Tailscale/WireGuard fonctionne aussi très bien.)

**Compte Coolify** : mot de passe long et unique, activez la 2FA (TOTP) si votre version la propose, ne partagez pas le compte admin (créez un utilisateur par personne), révoquez les sessions/invitations inutilisées.

### 16.3 Durcir SSH

Hetzner Cloud installe généralement une clé SSH avec `PasswordAuthentication no` — vérifiez :

```bash
sshd -T | grep -E 'passwordauthentication|permitrootlogin|kbdinteractive|pubkeyauthentication'
```

- **Créez un utilisateur non-root** avec `sudo` et testez-le **avant** de désactiver root :
  ```bash
  adduser deploy
  usermod -aG sudo deploy
  rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy
  # test dans un nouveau terminal (gardez la session actuelle ouverte) :
  ssh deploy@<IP>
  ```
- **Fichier de durcissement** `/etc/ssh/sshd_config.d/99-hardening.conf` :
  ```
  PermitRootLogin no
  PasswordAuthentication no
  KbdInteractiveAuthentication no
  PubkeyAuthentication yes
  MaxAuthTries 3
  X11Forwarding no
  ```
  Validez puis rechargez : `sudo sshd -t && sudo systemctl reload ssh`. Testez une nouvelle connexion avant de fermer la session courante.
- **fail2ban** (utile surtout si 22 est ouvert à tous) :
  ```bash
  sudo apt install -y fail2ban
  ```
  `/etc/fail2ban/jail.local` :
  ```ini
  [sshd]
  enabled = true
  port = ssh
  maxretry = 5
  bantime = 1h
  ```
  puis `sudo systemctl enable --now fail2ban` et contrôle `sudo fail2ban-client status sshd`.
- **Clé privée** protégée par phrase de passe ; supprimez les anciennes clés de votre compte Hetzner et n'ajoutez à `authorized_keys` que les clés utiles.
- **Compte Hetzner** : activez la 2FA, utilisez des tokens API à portée minimale, supprimez serveurs/snapshots/IP inutilisés.

### 16.4 Mises à jour et surface d'attaque

- **Système** : activez les mises à jour de sécurité automatiques :
  ```bash
  sudo apt update && sudo apt upgrade -y
  sudo apt install -y unattended-upgrades
  sudo dpkg-reconfigure -plow unattended-upgrades
  ```
  Planifiez un reboot après les mises à jour de noyau (`needrestart` le signale).
- **Coolify** : gardez Coolify à jour (Settings → Update), mais lisez les notes de version avant une montée majeure et faites une sauvegarde préalable.
- **Applications** : mettez à jour volontairement les images (tags épinglés, ex. `umami:3.5.0`), pas de Watchtower qui met à jour à l'aveugle ; mettez à jour les services seulement après sauvegarde.
- **Réseau des applis** : aucune section `ports:` dans les composes (tout passe par Traefik) ; bases et Redis restent internes. Ne montez jamais `/var/run/docker.sock` ni `privileged: true` dans un conteneur non fiable.
- **HTTPS partout** : remplacez les URL `sslip.io` par vos domaines (Let's Encrypt automatique, redirection HTTP→HTTPS). Pour les applis avec login : changez les mots de passe par défaut (Umami `admin/umami`), créez les admins avec des mots de passe forts et uniques.
- **Limites de ressources** : dans Coolify, onglet **Resource Limits** des services (RAM/CPU) pour éviter qu'une app (cal.diy, Supabase Edge Functions) fasse tomber tout le serveur par OOM.
- **Stockage S3** : jeton limité au seul bucket de sauvegarde, bucket privé, chiffrement côté fournisseur activé, jamais réutilisé pour une application publique.

### 16.5 Sauvegardes : appliquer la règle 3-2-1

#### Ce qu'il faut sauvegarder

1. **`/data/coolify/source/.env`** (contient `APP_KEY` et les clés internes de Coolify) → copie hors serveur, dans votre gestionnaire de mots de passe. Sans lui, la base Coolify restaurée peut être indéchiffrable.
2. **La base interne Coolify** (`coolify-db`) et les **volumes Docker** des applications.
3. **Les bases des applications** : PostgreSQL Coolify, Supabase (Postgres + Storage/MinIO), Umami, DocuSeal (`/data` ou Postgres), ExcaliDash (`backend-data` SQLite), cal.diy (Postgres + Redis), Shlink (`shlink-data`).

#### Couches de sauvegarde recommandées

| Couche | Ce que ça couvre | Fréquence | Coût |
|---|---|---|---|
| **S3 depuis Coolify** (section 10) : **Database → Backups → Add** | Bases gérées par Coolify (schéma SQL + restauration guidée) | Cron quotidien, ex. `0 3 * * *` | Stockage seul (R2/B2/S3, quelques centimes/mois) |
| **Backups automatiques Hetzner** (option serveur, +20 % du prix) ou **Snapshots** manuels (0,0143 €/Go/mois) | Tout le disque : Coolify, `coolify-db`, volumes Compose, `.env` | Quotidien auto / avant toute mise à jour | ≈ 3,30 €/mois en CX43 pour les backups |
| **Scripts pour les services Compose** (non couverts par le S3 Coolify) : `pg_dump` + archive de volumes envoyés sur S3/R2 via `rclone` | Bases et fichiers des stacks Compose (Supabase, cal.diy, ExcaliDash, DocuSeal, Shlink) | Quotidien/hebdo | Inclus |

Exemple de script `/usr/local/bin/coolify-backup.sh` (à adapter aux noms de conteneurs donnés par `docker ps`) :

```bash
#!/usr/bin/env bash
set -euo pipefail
STAMP=$(date +%F-%H%M)
DIR=/root/backups
mkdir -p "$DIR"

# Base interne Coolify
docker exec coolify-db pg_dump -U coolify coolify | gzip > "$DIR/coolify-$STAMP.sql.gz"

# Exemple base Postgres d'une stack Compose (remplacer le nom du conteneur)
# docker exec <conteneur-postgres> pg_dump -U <user> <db> | gzip > "$DIR/<app>-$STAMP.sql.gz"

# Exemple volume SQLite (ExcaliDash / Shlink / DocuSeal)
# tar czf "$DIR/excalidash-$STAMP.tar.gz" -C /var/lib/docker/volumes/<nom-volume>/_data .

# Envoi hors site (config rclone préalable : rclone config)
rclone copy "$DIR" r2:mes-sauvegardes/hetzner --include "*.gz"

# Rétention locale 7 jours
find "$DIR" -type f -name "*.gz" -mtime +7 -delete
```

Cron `/etc/cron.d/coolify-backup` :
```
0 3 * * * root /usr/local/bin/coolify-backup.sh >> /var/log/coolify-backup.log 2>&1
```

#### Bonnes pratiques de sauvegarde

- **Hors site** : une copie chez un autre fournisseur (Cloudflare R2, Backblaze B2, Scaleway…) pour survivre à un incident lié au compte/serveur Hetzner.
- **Rétention** : règle de cycle de vie sur le bucket (ex. supprimer après 30/90 jours) et chiffrement ; pour les données sensibles, `rclone crypt` ou chiffrement au repos.
- **Tester les restaurations** : restaurez un snapshot sur un serveur temporaire ou importez un dump dans un conteneur Postgres de test au moins 1–2 fois par an. Une sauvegarde non testée n'est pas une sauvegarde.
- **Avant chaque opération risquée** (resize, mise à jour majeure, changement de compose) : snapshot Hetzner + backup S3 manuel.

### 16.6 Surveillance et alertes

- Configurez les **notifications Coolify** (Settings → Notifications : email, Discord, Telegram, Slack…) pour être averti des échecs de déploiement.
- Gardez **Glances** (ou une supervision externe type Uptime Kuma sur le serveur) pour suivre CPU/RAM/disque et les redémarrages.
- Surveillez l'espace disque (`df -h` / Glances) : 160 Go sur CX43, sature vite avec les images Docker et les logs (`docker system df`).
- Testez régulièrement `docker ps` et les URLs publiques ; une alerte disque > 80 % évite les pannes.

### 16.7 Checklist express

- [ ] Firewall Hetzner : 22 (votre IP), 80, 443 seulement ; 8000 fermé ou restreint
- [ ] SSH : clé uniquement, `PermitRootLogin no` avec utilisateur `sudo`, fail2ban
- [ ] `unattended-upgrades` activé, Coolify à jour, images des apps épinglées et mises à jour
- [ ] `.env` Coolify archivé hors serveur (gestionnaire de mots de passe)
- [ ] Backups Hetzner activés + S3 Coolify configuré + script volumes/bases Compose vers R2/B2
- [ ] Restauration testée au moins une fois
- [ ] Notifications Coolify activées, mots de passe par défaut changés, HTTPS sur tous les domaines

---

## 17. Sauvegarder et restaurer les données de chaque application

Cette section détaille, application par application, où vivent les données déployées avec Coolify (Supabase, Umami, DocuSeal, ExcaliDash, cal.diy, Shlink…) et comment les sauvegarder puis les restaurer.

### 17.1 Principes généraux

Chaque application déployée par Coolify vit dans des **conteneurs Docker** avec des données réparties en deux familles :

- **Bases PostgreSQL** → sauvegarde logique avec `pg_dump` (cohérente à chaud), restauration avec `pg_restore`/`psql` dans une base vide recréée.
- **Volumes (SQLite, fichiers, MinIO)** → sauvegarde par archive `tar` du volume, idéalement **conteneur/appli arrêté** (surtout pour SQLite, pour éviter une copie incohérente).

Deux règles d'or :

1. **Sauvegarder aussi les variables d'environnement** de la ressource (Coolify → service → **Environment Variables**) : certaines clés chiffrent/décodent les données (`CALENDSO_ENCRYPTION_KEY`, secrets JWT, clés Supabase…).
2. **Tester la restauration** dans un conteneur temporaire ou une instance neuve ; en cas de sinistre complet, le **snapshot/backup Hetzner** du disque reste le filet de sécurité le plus simple (restauration de tout le serveur).

#### Identifier les conteneurs et volumes (noms générés par Coolify)

```bash
# Conteneurs : retrouver les noms réels (suffixés par l'identifiant Coolify)
docker ps --format 'table {{.Names}}\t{{.Image}}'

# Volumes montés dans un conteneur (nom du volume -> point de montage)
docker inspect <conteneur> \
  --format '{{range .Mounts}}{{.Type}} {{if .Name}}{{.Name}}{{else}}{{.Source}}{{end}} -> {{.Destination}}{{println}}{{end}}'

# Lister les volumes
docker volume ls
```

Dans les commandes ci-dessous, `<conteneur>` désigne le nom exact (souvent préfixé/suffixé par Coolify) et les identifiants SQL sont lus depuis les variables d'environnement du conteneur lui-même.

### 17.2 Supabase

**Où sont les données :**

- base PostgreSQL dans le conteneur **`supabase-db`** (volume **`supabase-db-data`**), avec deux bases : `postgres` (données utilisateur, schémas `auth`, `storage`…) et `_supabase` (métadonnées Supavisor) ;
- fichiers Storage dans **`supabase-minio`** (volume **`supabase-minio-data`**) ;
- fonctions Edge / snippets dans `volumes/functions` et `volumes/snippets` (montages liés au service Compose) ;
- secrets : `SERVICE_PASSWORD_POSTGRES`, `SERVICE_PASSWORD_JWT`, `ANON_KEY`, `SERVICE_ROLE_KEY` (à conserver absolument).

**Sauvegarde :**

```bash
STAMP=$(date +%F-%H%M)
# 1) Dumps logiques des deux bases
docker exec <supabase-db> sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" pg_dump -U postgres -d postgres -Fc' > /root/backups/supabase-postgres-$STAMP.dump
docker exec <supabase-db> sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" pg_dump -U postgres -d _supabase -Fc' > /root/backups/supabase-supavisor-$STAMP.dump

# 2) Volumes DB + Storage (arrêt bref de la stack pour un état cohérent)
#    Récupérez les noms de volumes avec docker inspect sur supabase-db et supabase-minio
docker stop <supabase-db> <supabase-minio>
tar czf /root/backups/supabase-minio-$STAMP.tar.gz -C /var/lib/docker/volumes/<volume-minio>/_data .
tar czf /root/backups/supabase-dbdata-$STAMP.tar.gz -C /var/lib/docker/volumes/<volume-db>/_data .
docker start <supabase-db> <supabase-minio>
```

Sauvegardez aussi le dossier des fonctions Edge (`volumes/functions`) et les variables d'environnement du service.

**Restauration — méthode 1 (recommandée, fidélité maximale) : volumes + env**

1. Redéployez le template Supabase **avec les mêmes versions d'images et les mêmes secrets** (mêmes `SERVICE_PASSWORD_JWT`, `ANON_KEY`, etc., sinon les tokens/clés côté clients changent).
2. Arrêtez la stack.
3. Videz les volumes cibles puis extraidez les archives (`supabase-db-data`, `supabase-minio-data`) :
   ```bash
   docker run --rm -v <nouveau-volume-db>:/data -v /root/backups:/backup alpine sh -c 'rm -rf /data/* && tar xzf /backup/supabase-dbdata-<STAMP>.tar.gz -C /data'
   docker run --rm -v <nouveau-volume-minio>:/data -v /root/backups:/backup alpine sh -c 'rm -rf /data/* && tar xzf /backup/supabase-minio-<STAMP>.tar.gz -C /data'
   ```
4. Démarrez la stack (ou **Redeploy**) et vérifiez : dashboard, tables, utilisateurs Auth, upload via Storage.

**Restauration — méthode 2 (logique, pour migrer vers une stack neuve) :**

1. Déployez une stack Supabase neuve et saine.
2. Restaurez la base `postgres` dans le conteneur `supabase-db` :
   ```bash
   docker exec -i <supabase-db> \
     sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" pg_restore -U postgres -d postgres --no-owner --clean --if-exists --role=postgres' \
     < /root/backups/supabase-postgres-<STAMP>.dump
   ```
   (sur une stack neuve, certains avertissements liés aux extensions Supabase sont normaux ; testez sur une copie avant la production).
3. Restaurez le volume MinIO (fichiers Storage) comme ci-dessus.
4. Remettez les mêmes secrets d'environnement, redémarrez et vérifiez.

### 17.3 Umami

**Où sont les données :** uniquement dans PostgreSQL (conteneur **`postgresql`** du service Umami, base `umami`) : sites, stats, utilisateurs. Aucun fichier persistant.

**Sauvegarde :**

```bash
STAMP=$(date +%F-%H%M)
docker exec <conteneur-postgres-umami> sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' \
  > /root/backups/umami-$STAMP.dump
```

**Restauration :**

```bash
# 1) Recréer une base vide
docker exec <conteneur-postgres-umami> sh -c \
  'psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE IF EXISTS \"$POSTGRES_DB\" WITH (FORCE);"'
docker exec <conteneur-postgres-umami> sh -c \
  'psql -U "$POSTGRES_USER" -d postgres -c "CREATE DATABASE \"$POSTGRES_DB\" OWNER \"$POSTGRES_USER\";"'
# 2) Restaurer le dump
docker exec -i <conteneur-postgres-umami> \
  sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner --if-exists' \
  < /root/backups/umami-<STAMP>.dump
```

Arrêtez le conteneur `umami` pendant l'opération, puis redémarrez ; l'image Umami applique ses migrations au démarrage si besoin. Les IDs de tracking et les dashboards sont conservés.

### 17.4 DocuSeal

**Où sont les données :**

- version **SQLite** (template « DocuSeal ») : volume **`docuseal-data`** monté sur `/data` — base SQLite + documents PDF ;
- version **avec Postgres** : base Postgres (dumps) **et** volume `/data` (fichiers).

**Sauvegarde (SQLite) — stack arrêtée pour un état cohérent :**

```bash
STAMP=$(date +%F-%H%M)
VOL=$(docker inspect <conteneur-docuseal> --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Name}}{{end}}{{end}}')
docker stop <conteneur-docuseal>
docker run --rm -v "$VOL":/data -v /root/backups:/backup alpine \
  tar czf /backup/docuseal-$STAMP.tar.gz -C /data .
docker start <conteneur-docuseal>
```

(En version Postgres : ajoutez un `pg_dump` classique en complément.)

**Restauration :**

1. Redéployez le template avec la même image (le volume est recréé).
2. Arrêtez le conteneur, videz le volume et extrayez l'archive :
   ```bash
   VOL=$(docker inspect <nouveau-conteneur-docuseal> --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Name}}{{end}}{{end}}')
   docker stop <nouveau-conteneur-docuseal>
   docker run --rm -v "$VOL":/data -v /root/backups:/backup alpine \
     sh -c 'rm -rf /data/* && tar xzf /backup/docuseal-<STAMP>.tar.gz -C /data'
   docker start <nouveau-conteneur-docuseal>
   ```
3. Vérifiez : connexion admin, modèles existants, téléchargement d'un document signé.

### 17.5 ExcaliDash

**Où sont les données :** volume **`backend-data`** monté sur `/app/prisma` dans le conteneur backend (fichier SQLite `dev.db`). Aucune autre donnée (sauf stockage S3 optionnel si vous l'avez activé).

**Sauvegarde :**

```bash
STAMP=$(date +%F-%H%M)
VOL=$(docker inspect <conteneur-backend-excalidash> --format '{{range .Mounts}}{{if eq .Destination "/app/prisma"}}{{.Name}}{{end}}{{end}}')
docker stop <conteneur-backend-excalidash>
docker run --rm -v "$VOL":/app/prisma -v /root/backups:/backup alpine \
  tar czf /backup/excalidash-$STAMP.tar.gz -C /app/prisma .
docker start <conteneur-backend-excalidash>
```

**Restauration :**

```bash
VOL=$(docker inspect <nouveau-conteneur-backend> --format '{{range .Mounts}}{{if eq .Destination "/app/prisma"}}{{.Name}}{{end}}{{end}}')
docker stop <nouveau-conteneur-backend>
docker run --rm -v "$VOL":/app/prisma -v /root/backups:/backup alpine \
  sh -c 'rm -rf /app/prisma/* && tar xzf /backup/excalidash-<STAMP>.tar.gz -C /app/prisma'
docker start <nouveau-conteneur-backend>
```

Conservez les mêmes `JWT_SECRET`/`CSRF_SECRET` si vous restaurez sur une nouvelle instance (sinon les sessions existantes sont invalidées, sans perte de comptes ni de dessins).

### 17.6 cal.diy

**Où sont les données :**

- base PostgreSQL : conteneur **`database`** (db `calendso`, volume **`database-data`**) — utilisateurs, événements, réservations, intégrations ;
- Redis (`redis-data`) : cache/file d'attente, **non critique** (peut être recréé vide) ;
- secrets critiques dans les variables d'environnement : **`CALENDSO_ENCRYPTION_KEY`** (chiffre les identifiants calendrier/visio stockés en base — sans elle, données indéchiffrables), `NEXTAUTH_SECRET`, clés VAPID.

**Sauvegarde :**

```bash
STAMP=$(date +%F-%H%M)
docker exec <conteneur-database> sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' \
  > /root/backups/caldiy-$STAMP.dump
```

Sauvegardez aussi les variables d'environnement du service (au minimum `CALENDSO_ENCRYPTION_KEY`, `NEXTAUTH_SECRET`, les clés VAPID, le SMTP).

**Restauration :**

1. Redéployez la stack cal.diy (mêmes versions ou plus récentes) avec **les mêmes secrets**, notamment `CALENDSO_ENCRYPTION_KEY`.
2. Recréez la base et restaurez :
   ```bash
   docker exec <conteneur-database> sh -c \
     'psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE IF EXISTS \"$POSTGRES_DB\" WITH (FORCE);"'
   docker exec <conteneur-database> sh -c \
     'psql -U "$POSTGRES_USER" -d postgres -c "CREATE DATABASE \"$POSTGRES_DB\" OWNER \"$POSTGRES_USER\";"'
   docker exec -i <conteneur-database> \
     sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner --if-exists' \
     < /root/backups/caldiy-<STAMP>.dump
   ```
3. Redémarrez `calcom` et `calcom-api` ; si la version a changé, suivez la procédure de migration Prisma du README. Vérifiez : connexion, types d'événements, réservations, intégrations.

### 17.7 Shlink

**Où sont les données :** volume **`shlink-data`** monté sur `/etc/shlink/data` (base SQLite avec liens, clés API et statistiques).

**Sauvegarde / restauration** — même schéma que DocuSeal/ExcaliDash :

```bash
STAMP=$(date +%F-%H%M)
VOL=$(docker inspect <conteneur-shlink> --format '{{range .Mounts}}{{if eq .Destination "/etc/shlink/data"}}{{.Name}}{{end}}{{end}}')
docker stop <conteneur-shlink>
docker run --rm -v "$VOL":/data -v /root/backups:/backup alpine \
  tar czf /backup/shlink-$STAMP.tar.gz -C /data .
docker start <conteneur-shlink>
```

Restauration : redéployer la stack, arrêter, vider le volume, extraire l'archive, redémarrer. Conservez la même clé API ou réutilisez celle enregistrée en base.

### 17.8 Coolify lui-même (pour un sinistre complet)

- **Base interne** : `docker exec coolify-db pg_dump -U coolify coolify | gzip > /root/backups/coolify-db-$(date +%F).sql.gz`
- **Configuration** : `/data/coolify/source/.env` (contient `APP_KEY`) + `/data/coolify/` (clés, sources, données de services à bind mounts) → `tar czf coolify-data-$(date +%F).tar.gz /data/coolify`
- **Tout le serveur** : backups automatiques ou snapshot Hetzner (couvre Coolify + `coolify-db` + volumes Docker + `.env`). Restauration propre : restaurer le snapshot sur un serveur neuf, vérifier, puis basculer le DNS.
- Pour les bases créées via **Databases** dans Coolify, utilisez directement **Backups → Add** (S3) et **Import Backups** pour restaurer (section 10 du guide).

### 17.9 Bonnes pratiques de restauration

1. **Toujours déployer une stack saine d'abord** (mêmes images/compose, Coolify recrée conteneurs et volumes), puis injecter les données.
2. **Arrêter les services qui écrivent** (appli, API) pendant la restauration d'un volume ou d'une base ; redémarrer ensuite et contrôler les logs.
3. **Conserver les secrets d'environnement** : clés JWT, `CALENDSO_ENCRYPTION_KEY`, clés Supabase, clés de chiffrement DocuSeal… Sans elles, les données restaurées peuvent être illisibles ou les sessions/API cassées.
4. **Tester les dumps** régulièrement dans un conteneur jetable :
   ```bash
   docker run --rm -d --name pg-test -e POSTGRES_PASSWORD=test postgres:16-alpine
   docker exec -i pg-test pg_restore -U postgres -d postgres --no-owner < /root/backups/umami-<STAMP>.dump
   docker exec pg-test psql -U postgres -c '\dt'
   docker rm -f pg-test
   ```
   Pour SQLite : extraire l'archive dans un dossier temporaire et ouvrir le fichier avec `sqlite3` ou un outil graphique.
5. **Automatiser** : un cron quotidien (script de la section 16) qui produit dumps + archives de volumes puis `rclone copy` vers R2/B2/S3, avec rétention 7–30 jours ; et un **snapshot Hetzner** avant toute mise à jour ou changement de compose.

---

## Annexe — index des captures

Toutes les images sont dans [`captures/`](captures/) ; les horodatages sont approximatifs (extraits à 1 image/seconde de la vidéo de 3 min 27).

| # | Fichier | Instant | Contenu |
|---|---|---|---|
| 01 | `01-hetzner-create-server.jpg` | ~0:15 | Hetzner — formulaire de création (Location, Name) |
| 02 | `02-hetzner-image-ubuntu.jpg` | ~0:16 | Hetzner — Image Ubuntu 24.04 sélectionnée |
| 03 | `03-hetzner-type-plans-cx22.jpg` | ~0:20 | Hetzner — Shared vCPU, plan CX22, total 4,55 € |
| 04 | `04-hetzner-ssh-keys.jpg` | ~0:24 | Hetzner — SSH keys sélectionnée |
| 05 | `05-hetzner-name-create-buy.jpg` | ~0:26 | Hetzner — nom du serveur + Create & Buy now |
| 06 | `06-hetzner-labels-cloud-config.jpg` | ~0:28 | Hetzner — Labels / Cloud config vides |
| 07 | `07-ssh-command-powershell.jpg` | ~0:31 | PowerShell — commande `ssh -i ... root@IP` |
| 08 | `08-ssh-ubuntu-connected.jpg` | ~0:46 | Terminal — SSH connecté sur Ubuntu 24.04 |
| 09 | `09-coolify-docs-install-command.jpg` | ~0:38 | Docs Coolify — commande d'installation rapide |
| 10 | `10-install-script-start.jpg` | ~0:50 | Terminal — démarrage du script (Ubuntu/Docker/Coolify) |
| 11 | `11-install-congratulations.jpg` | ~1:00 | Terminal — « Congratulations! » et URL :8000 |
| 12 | `12-coolify-register-form.jpg` | ~1:06 | Coolify — formulaire Create an account |
| 13 | `13-coolify-register-filled.jpg` | ~1:15 | Coolify — formulaire rempli (Name, Email) |
| 14 | `14-coolify-onboarding.jpg` | ~1:18 | Coolify — écran d'onboarding « What is Coolify? » |
| 15 | `15-coolify-dashboard-empty.jpg` | ~1:24 | Coolify — Dashboard initial (vide) |
| 16 | `16-coolify-new-project-modal.jpg` | ~1:29 | Coolify — modal New Project (nom « Test ») |
| 17 | `17-project-production-resources.jpg` | ~1:34 | Coolify — Resources du projet Test / production |
| 18 | `18-new-resource-overview.jpg` | ~1:37 | Coolify — New Resource (Git Based, Docker Based) |
| 19 | `19-new-resource-databases-services.jpg` | ~1:41 | Coolify — New Resource (Databases, Services) |
| 20 | `20-postgresql-select-type.jpg` | ~1:48 | Coolify — Select a Postgresql type (17 par défaut) |
| 21 | `21-database-startup.jpg` | ~1:52 | Coolify — panneau Database Startup |
| 22 | `22-resource-postgresql-running.jpg` | ~1:54 | Coolify — carte PostgreSQL Running (pastille verte) |
| 23 | `23-service-search-glances.jpg` | ~2:01 | Coolify — recherche « glanc » (Glance vs Glances) |
| 24 | `24-service-startup.jpg` | ~2:09 | Coolify — panneau Service Startup (logs) |
| 25 | `25-service-glances-running-url.jpg` | ~2:16 | Coolify — Glances Running + URL sslip.io |
| 26 | `26-glances-dashboard.jpg` | ~2:20 | Glances — dashboard de monitoring du serveur |
| 27 | `27-database-configuration-backups-tab.jpg` | ~2:30 | Coolify — configuration PostgreSQL, onglet Backups |
| 28 | `28-new-scheduled-backup-modal.jpg` | ~2:34 | Coolify — modal New Scheduled Backup (Frequency / S3) |
| 29 | `29-coolify-dashboard-final.jpg` | ~2:27 | Coolify — Dashboard final avec le projet Test |

---

*Guide établi par transcription audio intégrale + lecture image par image de la vidéo. Les libellés et versions (Hetzner, Coolify `4.0.0-beta.420.1`) évoluent : adaptez si l'interface actuelle diffère légèrement.*
