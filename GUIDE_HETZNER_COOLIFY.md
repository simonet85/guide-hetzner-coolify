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
