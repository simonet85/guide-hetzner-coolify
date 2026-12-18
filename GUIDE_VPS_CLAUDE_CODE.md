# Guide complet — Gérer ses VPS avec Claude Code et le plugin Hostinger

> **Source :** vidéo `AhaConvert_1797614203_UxUpii07UXkxX189k9A5.mp4` (15 min 25, en français, réalisée par Shubham Sharma — notionfacile.fr ; la vidéo contient une mention et un lien sponsorisés Hostinger, avec un code promo `SHUBHAMSHARMA`).
> **Objectif de la vidéo :** montrer comment remplacer les intermédiaires habituels (terminal, SSH, Docker, pare-feu, puis Coolify ou Dokploy) par une simple conversation avec un agent IA (Claude Code, Codex ou Antigravity) connecté à son compte Hostinger via un plugin + MCP : il sécurise le serveur, installe Docker et déploie une application open source (Cal.diy, l'ex-Cal.com open source) à partir d'un prompt.
> **Contexte technique visible à l'écran :** Claude Code Desktop (modèle affiché « Opus 5.5 », effort « Élevé »), plugin `hostinger@claude-plugins-official`, Hostinger hPanel, VPS KVM 2 (2 vCPU, 8 Go de RAM, 100 Go NVMe, France – Paris), Ubuntu 26.04.1 LTS (noyau `7.0.0-38`), Docker 29.1.3, Docker Compose 2.40.3, ufw, fail2ban, Caddy, Doppler, OVH (DNS), Cal.diy / image officielle `calcom/cal.com:v6.2.0`.
> **Compagnon du guide :** les 40 captures d'écran extraites de la vidéo sont dans le dossier [`captures-vps-claude-code/`](captures-vps-claude-code/). Les horodatages sont donnés dans l'[annexe](#annexe--index-des-captures).
> **Guide complémentaire :** pour l'approche « classique » (Hetzner + Coolify, sans agent IA), voir [`GUIDE_HETZNER_COOLIFY.md`](GUIDE_HETZNER_COOLIFY.md).
> **Comparatif des hébergeurs :** prix, ressources et écosystème Hostinger vs Hetzner dans [`BENCHMARK_HOSTINGER_HETZNER.md`](BENCHMARK_HOSTINGER_HETZNER.md).

---

## Sommaire

1. [Ce dont vous avez besoin](#1-ce-dont-vous-avez-besoin)
2. [Contexte : avant et après les agents IA](#2-contexte--avant-et-après-les-agents-ia)
3. [À quoi sert un VPS et quelles applis open source héberger](#3-à-quoi-sert-un-vps-et-quelles-applis-open-source-héberger)
4. [Commander le VPS (démo Hostinger et alternatives)](#4-commander-le-vps-démo-hostinger-et-alternatives)
5. [Récupérer les informations du VPS dans hPanel](#5-récupérer-les-informations-du-vps-dans-hpanel)
6. [Installer Claude Code et le plugin Hostinger](#6-installer-claude-code-et-le-plugin-hostinger)
7. [Autoriser le connecteur MCP Hostinger](#7-autoriser-le-connecteur-mcp-hostinger)
8. [Lister sa flotte de VPS et renommer le serveur](#8-lister-sa-flotte-de-vps-et-renommer-le-serveur)
9. [Se connecter en SSH : ajouter la clé manquante](#9-se-connecter-en-ssh--ajouter-la-clé-manquante)
10. [Auditer et sécuriser le serveur en un prompt](#10-auditer-et-sécuriser-le-serveur-en-un-prompt)
11. [Déployer une application open source : Cal.diy (ex-Cal.com)](#11-déployer-une-application-open-source-caldiy-ex-calcom)
12. [Coûts et limites observés](#12-coûts-et-limites-observés)
13. [Bonnes pratiques et check-list](#13-bonnes-pratiques-et-check-list)
14. [Migrer un serveur Hostinger vers Hetzner en gardant applications et données](#14-migrer-un-serveur-hostinger-vers-hetzner-en-gardant-applications-et-données)
- [Annexe — index des captures](#annexe--index-des-captures)

---

## 1. Ce dont vous avez besoin

- Un **VPS** (Virtual Private Server) : un ordinateur distant allumé 24 h/24 sur lequel on installe ce que l'on veut. Dans la démo, il est commandé chez **Hostinger**, mais un VPS OVH, Hetzner ou Scaleway convient : seule la partie « plugin Hostinger » est spécifique.
- Un **compte Hostinger** (accès à hPanel) : c'est ce compte que Claude Code va piloter via le plugin et le serveur MCP (liste des VPS, renommage, ajout de clé SSH, etc.).
- **Claude Code** sur votre ordinateur (dans la vidéo : l'application de bureau avec la version « code » et des environnements de travail). La narration précise que **Codex** ou **Antigravity** fonctionnent aussi : « tant que c'est un agent sur votre ordinateur qui sait utiliser un terminal ».
- Un **nom de domaine** (ou un sous-domaine) pour exposer une application en HTTPS. Dans la vidéo : `cal.shubham-sharma.fr`, avec une zone DNS gérée chez **OVH** (la narration évoque Cloudflare, l'écran affiche OVH — peu importe le fournisseur, tant que l'agent a un accès/une compétence pour piloter sa zone DNS).
- Optionnel mais recommandé par l'auteur : un **compte Doppler** pour ranger les clés API et variables d'environnement hors du poste local (l'alternative simple est un fichier `.env` en `chmod 600` sur le serveur).
- Une **carte bancaire** (le KVM 2 Black Friday de la démo revient à ≈ 7,79 €/mois, facturé 110,03 € TTC pour 12 mois avec le domaine offert et le code promo).
- Un peu de **RAM et de CPU** à prévoir si vous voulez construire des images Docker lourdes comme Cal.diy (voir section 11.4 : un KVM 2 2 vCPU / 8 Go est juste pour un build local de Cal.com).

> **Note de transcription :** l'audio français dit « Cloud Code » ; il s'agit bien de **Claude Code** (anthropic.com/claude-code).

---

## 2. Contexte : avant et après les agents IA

### 2.1 Avant l'IA : le VPS réservé aux administrateurs système

Pour l'auteur, un VPS est un outil formidable mais longtemps resté inaccessible :

- il fallait **se connecter en terminal via SSH**, comprendre les clés SSH, utiliser **Docker**, ouvrir/fermer des **ports**, configurer un **pare-feu** ;
- il fallait se demander en permanence « est-ce que c'est assez sécurisé ? », « est-ce que je peux installer n8n à côté sans casser quelque chose ? » ;
- pour installer un logiciel open source, il fallait suivre des docs techniques, écrire un `docker-compose.yml`, gérer le HTTPS soi-même.

![Terminal : ssh root@mon-vps, erreur Permission denied (publickey), puis ssh-keygen -t ed25519](captures-vps-claude-code/02-terminal-ssh.jpg)

L'auteur a ensuite utilisé deux intermédiaires « en un clic » :

- **Coolify** — une sorte d'« App Store » des logiciels open source (self-hosted) ;
- **Dokploy** — pour déployer ses propres applications vibe-codées (projets, déploiements dans une interface web).

Mais c'était toujours **l'humain** qui cliquait, configurait chaque service, gérait les clés API et regardait quand ça buguait. La narration cite aussi les VPS déjà en production (début de la vidéo : « environ 5 VPS utilisés au quotidien depuis un an »).

### 2.2 Après la conversation avec Simo : on ne parle plus qu'à Claude

Un ami plus technique, **Simo**, lui montre sa méthode : **supprimer complètement les intermédiaires** et donner à Claude Code les accès aux VPS.

> « Moi, je ne parle qu'à Claude. Il ne me parle pas de clé API, il ne me parle pas de SSH, il ne me parle pas de quoi que ce soit. C'est lui qui fait sa tambouille pour configurer mes applications, installer un logiciel open source, gérer les DNS, les noms de domaine, les ports, le pare-feu… Et moi, j'ai juste à le prompter avec ce que je veux sur mon VPS. »

![Animation : Claude Code au centre, relié à trois cartes VPS](captures-vps-claude-code/03-claude-code-3-vps.jpg)

Points importants à retenir :

- l'agent peut être **Claude Code**, **Codex** ou **Antigravity** — le critère est qu'il sache utiliser un terminal/des outils ;
- Claude Code ne parle pas directement au VPS : il est branché à votre **compte Hostinger** (via le plugin + MCP), et agit ensuite sur les VPS de ce compte (ou via SSH) ;
- la méthode fonctionne aussi pour configurer **n'importe quel serveur ou ordinateur distant** (l'auteur indique qu'il peut piloter de la même façon un MacBook/Mac mini à distance) ;
- l'agent est **proactif** : il lance un audit et propose de sécuriser le serveur sans qu'on le lui demande (voir section 10).

---

## 3. À quoi sert un VPS et quelles applis open source héberger

### 3.1 Les trois familles de VPS de l'auteur

Dans son tableau blanc, l'auteur répartit sa flotte en catégories :

| Catégorie | Rôle | Exemples |
|---|---|---|
| **Apps prod** | Applications et sites en production (sites, blogs comme Notion Facile) | applications vibe-codées, sites clients |
| **Open source** | Outils open source qui remplacent des SaaS payants, testés ou utilisés au quotidien | Umami, Dub, ExcaliDash, DocuSeal, Cal.diy |
| **Hermes** | VPS dédié à un agent IA qui tourne 24 h/24 (Hermes Agent, OpenClaw…) | configuré de zéro par Claude, sans intervention humaine |
| *(Préprod)* | Staging : copie de test d'une application avant la mise en production, à faire tester à des clients | — |

L'auteur précise qu'il a **un projet Claude qui connaît toute son infrastructure** : c'est lui qui range chaque application dans le bon VPS (prod, open source, Hermes), qui gère la redondance, les sauvegardes, la surveillance (« dès qu'un service tombe, il me prévient ») et la sécurité.

![Tableau blanc : Apps prod, Open source, Hermes, avec Claude Code qui alimente les trois](captures-vps-claude-code/05-whiteboard-usages-vps.jpg)

### 3.2 Le mapping SaaS payant → alternative open source

L'animation de la vidéo résume la promesse : remplacer des abonnements par des logiciels open source hébergés sur son VPS.

![Mapping : Google Analytics → Umami, Bitly → Dub, Calendly → cal.com, DocuSign → DocuSeal](captures-vps-claude-code/01-mapping-alternatives.jpg)

| Besoin | SaaS payant | Alternative auto-hébergée | Ce qu'on voit dans la vidéo |
|---|---|---|---|
| Analytics web | Google Analytics | **Umami** | tableau de bord `analytics.shubham.fr` (Visitors 631, Visits 702, Views 1.25k, Bounce rate 70 %, durée 1m31s) |
| Liens courts / lead magnets | Bitly | **Dub** | suivi des liens de lead magnets (clics, fréquence) |
| Réservation de rendez-vous | Calendly | **Cal.com** / **Cal.diy** | landing cal.com et déploiement Cal.diy (section 11) |
| Signature électronique | DocuSign | **DocuSeal** | page « Signature de documents pour tous » |
| Tableau blanc collaboratif | — | **ExcaliDash** (Excalidraw auto-hébergé) | interface « All Drawings » |

![Umami — tableau de bord d'analytics auto-hébergé](captures-vps-claude-code/04-umami-dashboard.jpg)

![ExcaliDash — interface All Drawings](captures-vps-claude-code/06-excalidash-dashboard.jpg)

![ExcaliDash — dépôt GitHub ZimengXiong/ExcaliDash et instructions Docker](captures-vps-claude-code/07-excalidash-github.jpg)

![DocuSeal — page d'accueil de la signature de documents open source](captures-vps-claude-code/08-docuseal.jpg)

![Cal.com — page d'accueil française « Le meilleur moyen de planifier vos réunions »](captures-vps-claude-code/09-cal-com.jpg)

Pour l'auteur, ces installations étaient **fastidieuses** avant : chaque projet open source a ses docs techniques, son `docker-compose.yml`, ses variables d'environnement, son HTTPS. « On n'est pas tous des pros de Docker Compose. » Demander tout ça à un agent connecté au VPS rend l'installation accessible.

> Les procédures détaillées d'installation de Umami, DocuSeal, ExcaliDash et Cal.diy via Coolify sont aussi dans le [guide compagnon](GUIDE_HETZNER_COOLIFY.md#13-ajouter-les-applications--supabase-umami-docuseal-excalidash-caldiy-dub-et-shlink) (section 13).

---

## 4. Commander le VPS (démo Hostinger et alternatives)

### 4.1 La flotte existante dans hPanel

Dans la démo, l'auteur ouvre hPanel → **VPS** : on y voit sa flotte existante, avec pour chaque VPS le nom, le plan, le statut « En cours d'exécution » et la date d'expiration.

![Hostinger hPanel — liste des VPS existants](captures-vps-claude-code/10-hostinger-vps-list.jpg)

### 4.2 Les offres Black Friday

La vidéo est tournée pendant le Black Friday. La page Hostinger affiche quatre packs KVM :

| Pack | Prix affiché | Configuration | Renouvellement (24 mois) |
|---|---|---|---|
| **KVM 1** | 5,49 €/mois | 1 vCPU · 4 Go RAM · 50 Go NVMe · 4 To de trafic | 11,99 €/mois |
| **KVM 2** (le plus populaire) | **7,79 €/mois** | 2 vCPU · 8 Go RAM · 100 Go NVMe · 8 To de trafic | 16,99 €/mois |
| **KVM 4** | 10,99 €/mois | 4 vCPU · 16 Go RAM · 200 Go NVMe · 16 To de trafic | 21,99 €/mois |
| **KVM 8** | 21,99 €/mois | 8 vCPU · 32 Go RAM · 400 Go NVMe · 32 To de trafic | 43,99 €/mois |

![Hostinger — page Black Friday « Choisissez votre pack » avec KVM 1, KVM 2, KVM 4, KVM 8](captures-vps-claude-code/11-hostinger-black-friday.jpg)

La narration recommande le **KVM 2** : « 8 Go de RAM, assez large pour ce que vous voulez faire ». Le prix promotionnel suppose un engagement (12 ou 24 mois selon l'offre) et le tarif affiché en petit est le **prix de renouvellement** à l'issue de la période.

### 4.3 Quel système d'exploitation installer ?

Point clé de la méthode : **on n'installe rien d'autre que l'OS**.

- Dans hPanel, choisissez **Système d'exploitation seul** (pas « Control panel » ni « Applications ») et sélectionnez **Ubuntu**.
- La narration : « On va juste installer un système d'exploitation comme Ubuntu, qui est très bien géré par Claude Code. »
- On ne coche donc **pas** la case qui installe n8n, Hermes ou une application Hostinger : l'agent fera le reste lui-même.

### 4.4 Panier et validation

![Hostinger — panier : Pack KVM 2 12 mois, domaine offert, code SHUBHAMSHARMA, total 110,03 €](captures-vps-claude-code/12-hostinger-panier.jpg)

Ce que montre le panier de la démo :

- **Pack KVM 2, pack de 12 mois** : 91,68 € (soit 7,64 €/mois au lieu de 142,21 €) ;
- **Nom de domaine offert 1 an** : 0 € — un domaine gratuit est inclus « peu importe le VPS choisi », et servira dès qu'on héberge un service (sous-domaine, HTTPS) ;
- **Protection confidentialité** : 0 € ;
- **Taxes** : 18,34 € ;
- **Code promo `SHUBHAMSHARMA`** : réduction supplémentaire de 30,10 € (valable sur les plans 12 et 24 mois) ;
- **Total affiché** : 110,03 € ;
- **Emplacement** : France – Paris (latence 19 ms) ;
- **Sauvegarde automatique quotidienne** : proposée en option à **5,99 €/mois** — **non cochée** dans la vidéo (l'agent n'active pas de sauvegarde pour l'instant ; voir section 12 pour les sauvegardes).

### 4.5 Alternatives à Hostinger

- **OVH** : l'auteur y gère justement son nom de domaine `cal.shubham-sharma.fr` ; un VPS OVH fonctionne de la même façon, à condition de connecter l'agent en SSH ou via un connecteur adapté.
- **Hetzner** : c'est l'objet du [guide compagnon](GUIDE_HETZNER_COOLIFY.md) (CX22 ≈ 4,55 €/mois TTC, CX43 ≈ 16,49 €/mois HT) ; moins cher sur la durée que le KVM 2 mais le plugin Hostinger/MCP de cette vidéo n'existe pas chez Hetzner — on passe alors par la méthode SSH + agent. Comparatif chiffré dans [`BENCHMARK_HOSTINGER_HETZNER.md`](BENCHMARK_HOSTINGER_HETZNER.md) ; procédure de déménagement en [section 14](#14-migrer-un-serveur-hostinger-vers-hetzner-en-gardant-applications-et-données).
- Le plugin **Hostinger** et le serveur MCP associé sont spécifiques à Hostinger : sur un autre hébergeur, demandez simplement à Claude Code de se connecter en SSH (avec votre clé) ou de créer un playbook Ansible/uv.

---

## 5. Récupérer les informations du VPS dans hPanel

Une fois la commande validée, Hostinger crée le VPS (quelques minutes). Dans hPanel, sélectionnez-le (dans la démo : `srv1364770.hstgr.cloud`) et ouvrez **Aperçu général** :

![Hostinger hPanel — Aperçu général du VPS srv1364770.hstgr.cloud (Ubuntu 26.04 LTS, France - Paris, KVM 2)](captures-vps-claude-code/15-hostinger-hpanel-vps.jpg)

Puis la fiche **Informations du VPS** :

![Hostinger hPanel — Informations du VPS : plan KVM 2, France - Paris, Ubuntu 26.04 LTS, hostname srv1364770.hstgr.cloud, utilisateur SSH root](captures-vps-claude-code/16-hostinger-vps-infos.jpg)

| Champ | Valeur visible dans la vidéo |
|---|---|
| Plan actuel | **KVM 2** (2 vCPU, 8 Go RAM, 100 Go) |
| Emplacement du serveur | France – Paris |
| Système d'exploitation | **Ubuntu 26.04 LTS** |
| Nom d'hôte | `srv1364770.hstgr.cloud` |
| Date d'expiration | 2027-02-11 |
| Utilisateur SSH | `root` |
| Trafic / IPv4 | IPv4 française (masquée à l'écran par l'auteur) |
| Sauvegardes | Planification actuelle : hebdomadaire |
| Renouvellement automatique | Activé |

À ce stade :

- **aucun logiciel n'est installé** en dehors du système de base (pas de Docker, pas de nginx, pas de fail2ban) ;
- l'accès SSH root se fait **par mot de passe** au départ (l'audit de la section 10 le confirmera) ;
- vous n'avez pas besoin de noter ce mot de passe : l'agent va installer votre **clé SSH** via l'API Hostinger.

> Le hostname technique `srv1364770.hstgr.cloud` sera renommé `serveur.shubham` par l'agent à la section 8.

---

## 6. Installer Claude Code et le plugin Hostinger

### 6.1 Créer un environnement Claude Code dédié « VPS »

Dans l'application **Claude Code** (version « code », pas le chat), cliquez sur **Nouvelle session** puis **Choisir un environnement** :

![Claude Code — Nouvel environnement : onglets Local, Cloud, SSH, Remote Control, nom « VPS »](captures-vps-claude-code/13-claude-code-nouvel-env.jpg)

- **Nouvel environnement** → nommez-le par exemple **VPS** → **Créer**.
- L'environnement se comporte comme un dossier de travail local dédié, dans lequel l'agent connaît votre infrastructure.

![Claude Code — sélecteur d'environnement : l'environnement VPS apparaît à côté des autres](captures-vps-claude-code/14-claude-code-env-vps.jpg)

> Important : **on n'est pas encore sur le VPS**. On travaille depuis son ordinateur, dans un environnement Claude Code spécialisé pour gérer les serveurs. C'est le plugin/MCP qui donnera à l'agent l'accès à Hostinger.

La narration précise que d'autres environnements cohabitent dans l'application (dans la démo : `new_vps`, `immo`, `Compta`, et l'import des sessions Claude Code CLI).

### 6.2 Connecter Claude Code depuis hPanel (API)

Dans hPanel, ouvrez la page **API** (barre latérale → **API**), onglet **Claude Code** :

![Hostinger hPanel — page API, « Connecter Claude Code » : installation en un clic du plugin Hostinger](captures-vps-claude-code/17-hostinger-connecter-claude.jpg)

- La page « Connecter vos outils » propose **Claude Code**, **Cursor**, **Codex**, **VS Code**, **Devin Desktop**, **Antigravity**, **Terminal**, **Autre**.
- Section **Installation en un clic** : « Ouvrez Claude Code avec une invite qui installe le plugin Hostinger. Auto-détecte macOS, Windows et Linux. » → bouton **Ouvrir Claude Code et installer l'extension**.
- Une popup du navigateur demande d'autoriser le MCP Hostinger (« Authorize Hostinger MCP to access » / `agent-hostinger.com` veut ouvrir cette application) → **Ouvrir Claude Code**.

![Navigateur — popup « Authorize Hostinger MCP » : agent-hostinger.com veut ouvrir Claude Code](captures-vps-claude-code/18-hostinger-oauth-ouvrir-claude.jpg)

Claude Code reçoit alors automatiquement la consigne :

![Claude Code — prompt « Install the Hostinger plugin from the official marketplace: hostinger@claude-plugins-official »](captures-vps-claude-code/19-claude-plugin-prompt.jpg)

```
Install the Hostinger plugin from the official marketplace: hostinger@claude-plugins-official
```

Réponse : le plugin `hostinger@claude-plugins-official` est installé (portée utilisateur) ; il sera actif dans les prochaines sessions. **Relancez Claude Code** (fermer/rouvrir, ou `Cmd+R` / `Ctrl+R`).

### 6.3 Vérifier l'installation du plugin

Demandez à Claude Code : `c bon ?`

![Claude Code — « Plugin chargé : les 7 skills Hostinger sont dispo » ; reste l'authentification du serveur MCP via /mcp](captures-vps-claude-code/20-claude-plugin-installe.jpg)

La réponse détaille :

- **7 skills Hostinger** chargés : déploiement Node.js, static, PHP, WordPress (site / thème / plugin) ;
- il reste **une étape** : le serveur **MCP `hostinger`** demande une authentification. Les outils MCP restent inactifs tant qu'on ne l'a pas autorisé via **`/mcp`** dans un terminal `claude` interactif.

> **Skill** = compétence/recette embarquée que l'agent peut invoquer (ex. `/ovh` pour gérer le DNS OVH, section 11.2).
> **MCP** (Model Context Protocol) = « une prise standard qui branche des outils à un agent IA » : ici, les outils Hostinger (lister/renommer des VPS, ajouter une clé SSH, etc.).

---

## 7. Autoriser le connecteur MCP Hostinger

Deux façons d'ouvrir l'écran des connecteurs : taper **`/mcp`** dans Claude Code (ou dans un terminal `claude` interactif si l'application de bureau ne suffit pas), ou passer par l'icône de connecteurs.

![Claude Code — modal « Serveurs MCP » : hostinger (Web, Plugin) à connecter ; Gmail, Google Calendar, Google Drive, Granola, Interactive Brokers déjà connectés](captures-vps-claude-code/21-claude-mcp-connecteurs.jpg)

1. Dans **Serveurs MCP**, repérez la ligne **hostinger** (type Web / Plugin, fourni par le plugin Hostinger) ; les lignes `stripe` et `vercel` sont aussi proposées (non connectées dans la démo), et Gmail, Google Calendar, Google Drive, Granola, Interactive Brokers (IBKR) sont déjà connectés.
2. Cliquez sur **Connecter** à droite de `hostinger`.
3. Une popup demande : **« Donner accès à hostinger pour utiliser ses outils ? »** → **Autoriser**.
4. Claude Code ouvre la page Hostinger pour finaliser la connexion au compte ; acceptez.

Résultat :

- Claude Code n'est pas seulement connecté « à un VPS » : il est connecté à **tout votre compte Hostinger** (via l'API/MCP) et a donc accès à **tous vos produits Hostinger** ;
- il peut lister vos serveurs, les renommer, gérer les clés SSH, créer des ressources, etc. ;
- c'est cette connexion qui rend possible la suite : demander « liste moi mes serveurs » ou « sécurise ce VPS ».

> **Sécurité :** un connecteur MCP qui lit/écrit sur tout votre compte hébergeur mérite réflexion. Gardez la main sur les autorisations OAuth (ne les accordez qu'à un agent de confiance), privilégiez un compte Hostinger dédié ou des **jetons API** à portée limitée quand l'interface le permet, et vérifiez chaque action proposée (l'agent demande confirmation avant les opérations sensibles).

---

## 8. Lister sa flotte de VPS et renommer le serveur

### 8.1 « Liste moi mes serveurs »

Dans Claude Code, tapez simplement : `liste moi mes serveurs`. L'agent interroge l'API Hostinger et renvoie un tableau. Dans la démo (IPv4 masquées volontairement par l'auteur) :

![Claude Code — tableau des 6 VPS de la flotte renvoyé par l'agent après « liste moi mes serveurs »](captures-vps-claude-code/22-claude-flotte-vps.jpg)

| Hostname | Plan | CPU / RAM / Disque | OS | Date (colonne visible) |
|---|---|---|---|---|
| `work.shubham` | KVM 4 | 4 / 16 Go / 200 Go | Ubuntu 26.04 | 2025-01-28 |
| `dokploy.shubham` | KVM 2 | 2 / 8 Go / 100 Go | Ubuntu 24.04 + **Dokploy** | 2025-09-03 |
| `apps.shubham` | KVM 2 | 2 / 8 Go / 100 Go | Ubuntu 26.04 | 2025-09-03 |
| `srv1301621.hstgr.cloud` | KVM 2 | 2 / 8 Go / 100 Go | Ubuntu 24.04 + **Easypanel** | 2026-01-27 |
| `srv1364770.hstgr.cloud` (le nouveau) | KVM 2 | 2 / 8 Go / 100 Go | Ubuntu 26.04 | 2026-02-11 |
| `hermes.shubham` | KVM 4 | 4 / 16 Go / 200 Go | Ubuntu 24.04 | 2026-06-23 |

L'agent ajoute deux remarques utiles :

- deux VPS n'ont pas de hostname personnalisé : `srv1301621` (avec Easypanel, et c'est le seul dans un autre datacenter) et surtout notre nouveau `srv1364770` ;
- **aucun VPS n'a de groupe de pare-feu Hostinger attaché** → le pare-feu sera géré directement sur le serveur (ufw, section 10).

> Note : dans hPanel (capture 10), on voyait aussi un VPS `vps-ai.shubham` (KVM 2) qui n'apparaît pas dans cette liste MCP de 6 VPS ; inutile de reproduire exactement cette flotte, le principe est que l'agent lit l'état réel de votre compte.

### 8.2 Renommer le nouveau serveur

L'agent peut renommer le VPS via l'API. Dans la vidéo, `srv1364770.hstgr.cloud` devient **`serveur.shubham`**. Demandez ensuite à nouveau `liste moi mes serveurs` pour vérifier :

![Claude Code — liste relancée : srv1364770 s'appelle maintenant serveur.shubham, les 6 VPS sont running](captures-vps-claude-code/23-claude-renommage-serveur.jpg)

L'agent confirme : « Tu as toujours 6 VPS, tous *running*, et plus aucun n'est verrouillé. Le seul changement : `srv1364770` s'appelle maintenant `serveur.shubham`. Le verrou que j'avais vu tout à l'heure venait de ce renommage, et il est terminé. `srv1301621` (celui avec Easypanel) n'a toujours pas de hostname perso. »

---

## 9. Se connecter en SSH : ajouter la clé manquante

Prompt suivant dans la vidéo :

```
Est-ce que tu peux te connecter dessus et voir si tu as bien accès à tout ce qu'il faut sur ce serveur.shubham ?
```

Ce que fait l'agent :

1. il configure/config vérifie votre accès SSH (dans `~/.ssh/config`) ;
2. il teste la connexion ; si c'est la première fois, il peut vous proposer de **générer une clé SSH** — dites oui et laissez-vous guider ;
3. dans la démo, le serveur sort d'une réinstallation et **refuse la clé** : `Permission denied (publickey,password)`.

![Claude Code — « Permission denied (publickey,password) » : l'agent propose d'ajouter la clé au compte root via l'API Hostinger, réponse « Oui, ajoute-la »](captures-vps-claude-code/24-claude-cle-ssh-ajout.jpg)

L'agent pose alors une question explicite : « Clé serveur vérifiée et enregistrée, mais SSH refuse l'accès : `Permission denied (publickey,password)`. Depuis la réinstallation, ta clé SSH n'est plus autorisée sur `serveur.shubham`. J'ajoute ta clé [masquée] au compte root via l'API Hostinger ? » → répondez **Oui, ajoute-la**.

Ensuite, l'agent enchaîne : **« Ajouter la clé [masquée] via l'API »**, **« Tester la connexion SSH »**, **« Vérifier droits, outils et services »**, puis il exécute les commandes d'audit.

### 9.1 L'état du serveur renvoyé par l'agent

![Claude Code — état du serveur serveur.shubham : Ubuntu 26.04.1 LTS, 2 CPU, 7,7 Go RAM, 96 Go disque, seuls sudo/git/curl/wget/python3/ufw installés, port 22 uniquement](captures-vps-claude-code/25-claude-etat-serveur.jpg)

| Élément | État constaté |
|---|---|
| Système | **Ubuntu 26.04.1 LTS**, noyau `7.0.0-38`, allumé depuis 3 minutes |
| Ressources | 2 CPU, 7,7 Go de RAM (7,4 Go libres), 96 Go de disque (95 Go libres) |
| Outils installés | `sudo`, `git`, `curl`, `wget`, `python3`, `ufw` |
| Outils absents | **Docker, Docker Compose**, Node/npm, nginx, caddy, **fail2ban** |
| Ports ouverts | seulement le **22** (SSH) |
| Mises à jour en attente | aucune |
| Accès Internet sortant | OK (GitHub répond) |
| Utilisateurs | **root uniquement** |

L'agent résume : « Tu as donc bien accès à tout : root, sudo, internet. Mais c'est un serveur vierge, rien de ce qui tournait avant la réinstallation n'est revenu. »

---

## 10. Auditer et sécuriser le serveur en un prompt

### 10.1 Les points de sécurité signalés (audit proactif)

Sans qu'on lui ait rien demandé, l'agent liste les failles à corriger :

![Claude Code — points de sécurité : connexion SSH par mot de passe autorisée pour root (passwordauthentication yes), pare-feu ufw installé mais pas activé](captures-vps-claude-code/26-claude-audit-securite.jpg)

- **La connexion SSH par mot de passe est autorisée pour root** (`PasswordAuthentication yes`). Maintenant que la clé fonctionne, il vaut mieux la désactiver ;
- **le pare-feu `ufw` est installé mais pas activé**.

Puis il propose : **« Je sécurise le serveur et j'installe Docker ? »** avec deux boutons : **Oui, vas-y** / **Pas maintenant**. Dans la vidéo : **Oui, vas-y**.

### 10.2 Ce que l'agent exécute

![Claude Code — « Mot de passe SSH coupé », liste des tâches : désactiver l'auth SSH par mot de passe, activer ufw (22, 80, 443), installer fail2ban, installer Docker et Compose, vérifier l'ensemble](captures-vps-claude-code/27-claude-securisation-ssh.jpg)

Les étapes enchaînées par l'agent :

1. **Désactiver l'authentification SSH par mot de passe** ;
2. **Activer `ufw`** en autorisant uniquement **22 (SSH), 80 (HTTP) et 443 (HTTPS)** ;
3. **Installer `fail2ban`** ;
4. **Installer Docker et Docker Compose** ;
5. **Vérifier l'ensemble** (dont un test `hello-world`).

![Claude Code — résultat : Docker 29.1.3 et Compose 2.40.3 installés, conteneur hello-world testé, avertissement sur le contournement d'ufw par Docker](captures-vps-claude-code/28-claude-docker-ufw-installes.jpg)

Le compte rendu de l'agent :

- **Docker 29.1.3** et **Compose 2.40.3**, installés via `apt` ; le conteneur de test `hello-world` a tourné ;
- **`ufw`, `fail2ban` et Docker démarrent automatiquement au boot** ;
- **SSH** : « j'ai ajouté le fichier `/etc/ssh/sshd_config.d/00-hardening.conf`. Il passe avant celui de `cloud-init`, qui autorisait le mot de passe. »

> **Avertissement important sur Docker et ufw :** « un port publié avec `-p 8080:80` contourne `ufw` et devient accessible depuis Internet, même s'il n'est pas autorisé dans le pare-feu. Pour un service interne, publie-le sur `127.0.0.1:8080:80`, ou fais tout passer par un reverse proxy sur 80/443. »
> C'est un piège classique : Docker manipule directement `iptables` et ajoute ses propres règles avant/à côté d'ufw. Retenez la règle : **les services qui ne doivent pas être publics s'écoutent sur `127.0.0.1`**, seul le reverse proxy (Caddy/Traefik) est exposé sur 80/443.

### 10.3 Récapitulatif

![Claude Code — tableau récapitulatif : ufw activé (sauf 22/80/443), fail2ban 5 échecs = 1 h de bannissement, Docker 29.1.3 + Compose 2.40.3, démarrage automatique](captures-vps-claude-code/29-claude-recap-securisation.jpg)

| Élément | État final |
|---|---|
| **Pare-feu ufw** | Activé ; bloque toutes les connexions entrantes sauf **22, 80, 443**, en IPv4 et IPv6 |
| **fail2ban** | Activé sur SSH : **5 échecs = bannissement 1 h** |
| **Docker** | Docker **29.1.3** + Compose **2.40.3** (apt) ; test `hello-world` OK |
| **Redémarrage** | `ufw`, `fail2ban` et Docker démarrent automatiquement au boot |
| **SSH** | Mot de passe désactivé via `/etc/ssh/sshd_config.d/00-hardening.conf` ; clé uniquement |

La narration insiste sur le fait que l'agent est **proactif** : « je ne lui ai rien dit, il me le propose ». Et que cette partie n'est pas réservée à Hostinger : elle vaut pour **tous les serveurs** et même pour un ordinateur distant (MacBook, Mac mini) que Claude Code peut configurer à distance.

---

## 11. Déployer une application open source : Cal.diy (ex-Cal.com)

### 11.1 Le prompt et le plan proposé par l'agent

Dans Claude Code, l'auteur demande :

```
Est-ce que tu peux installer s'il te plaît la version open source de cal.com ?
```

L'agent va chercher l'information sur GitHub (Cal.com open source s'appelle aujourd'hui **Cal.diy**, image `calcom/cal.diy`), réfléchit, puis répond :

> « Cal.com open source s'appelle maintenant **Cal.diy** (image `calcom/cal.diy`). Comme l'URL publique est intégrée au moment du build, il faut construire l'image sur le serveur. Rien n'est installé pour l'instant, j'attends le domaine pour commencer. »

Le plan détaillé qu'il affiche (la checklist complète apparaît dès qu'on répond au domaine, section 11.2) :

1. **DNS** : créer l'enregistrement de `cal.shubham-sharma.fr` vers l'IP du VPS ;
2. **Secrets** : générer les secrets dans **Doppler** (config `prd_calcom`, puis finalement `stg_calcom`) ;
3. **Build** : cloner `cal.diy` et ajouter du **swap**, puis **builder l'image avec l'URL** (prévoir 15 à 30 min) ;
4. **Démarrage** : Docker Compose avec **Postgres** et l'application ; « l'app écoute seulement sur `127.0.0.1:3000`, ce qui évite le contournement d'ufw par Docker » ;
5. **HTTPS** : **Caddy** en reverse proxy sur 80/443, avec un certificat **Let's Encrypt** automatique ;
6. **Vérification** : la page s'ouvre en HTTPS, puis on crée le premier compte admin via l'assistant.

Et une limite assumée : « Les e-mails (confirmation de rendez-vous) demandent un SMTP. Je le laisse de côté pour l'instant, on l'ajoutera quand tu auras choisi un fournisseur. »

![Claude Code — plan d'installation Cal.diy (étapes 4 à 6) et question « Sur quel domaine j'installe Cal.diy ? »](captures-vps-claude-code/30-claude-plan-cal-diy.jpg)

### 11.2 Domaine et DNS

L'agent demande : **« Sur quel domaine j'installe Cal.diy ? »** → options `cal.shubham-sharma.fr` / `Autre domaine`. L'auteur répond `cal.shubham-sharma.fr`.

![Claude Code — domaine saisi, checklist des 7 étapes, recherche du fournisseur DNS (« Finding DNS provider for the domain »)](captures-vps-claude-code/31-claude-domaine-cal.jpg)

- La checklist de tâches s'affiche : créer le DNS, générer les secrets dans Doppler, cloner cal.diy + swap, builder l'image avec l'URL, lancer Postgres et Cal.diy, configurer Caddy en HTTPS, vérifier le site en ligne.
- L'agent cherche où est le domaine (`Finding DNS provider for the domain`, ≈ 14 s), trouve **OVH**, et indique : « DNS chez OVH. Je charge le skill `/ovh` pour utiliser `ovh-dns` correctement. »

![Claude Code — « Found DNS provider » : DNS chez OVH, chargement du skill /ovh ; tâche DNS cochée, génération des secrets en cours](captures-vps-claude-code/32-claude-dns-ovh.jpg)

Ce que la narration explique à ce moment :

- le domaine peut être géré **n'importe où** (Cloudflare dans son souvenir, Hostinger, OVH…) ; l'ancien réflexe d'atterrir dans la console du registrar est remplacé par un **skill** que l'agent charge pour piloter la zone DNS (ici `/ovh` avec `ovh-dns`) ;
- l'agent ajoute un **enregistrement DNS** (la narration parle de CNAME ; pour pointer un sous-domaine vers le VPS, c'est en général un **A** vers l'IPv4, ou un CNAME vers un hostname) ;
- point important : « il lui faut **l'accès au nom de domaine** » — sans identifiants/API de la zone DNS, l'agent ne peut pas créer l'enregistrement ;
- `blog.notionfacile.fr` est justement un sous-domaine de `notionfacile.fr` ; `cal.shubham-sharma.fr` peut être remplacé par n'importe quel autre sous-domaine libre.

> **Cohérence écran/audio :** la narration dit « mon nom de domaine, il est géré chez Cloudflare », mais l'écran affiche clairement « DNS chez OVH » et le skill `/ovh` — c'est ce qu'il faut retenir : c'est le fournisseur réel de la zone DNS qui détermine le skill utilisé.

### 11.3 Secrets et variables d'environnement : Doppler

Pendant que le DNS se propage, l'agent passe à l'étape secrets. La vidéo en profite pour présenter **Doppler** :

![Illustration — fichier .env avec API_KEY_1=sk-xxxxxxxx, API_KEY_2, API_KEY_3](captures-vps-claude-code/34-doppler-env-illustration.jpg)

- Par défaut, Claude Code (comme beaucoup d'outils) range les clés API dans un fichier **`.env`** local ou sur le serveur. « Ce n'est pas idéal de les ranger là » (risque de fuite, de commit, de machine volée) ;
- **Doppler** est présenté comme « le 1Password des clés API » : un coffre-fort en ligne où l'agent range toutes les variables d'environnement, sans qu'aucune clé ne traîne sur l'ordinateur ;
- la narration indique qu'un palier gratuit suffit pour un usage personnel (elle cite « jusqu'à 10 ou 40 clés API », ordre de grandeur à vérifier sur le site de Doppler) ;
- avantage concret : dans la démo, l'agent a enregistré les variables directement dans Doppler sans que l'auteur ait à s'en occuper ; si son ordinateur est volé, aucune clé n'est exposée.

![Doppler — site officiel « One platform. Every secret. Human or AI. »](captures-vps-claude-code/35-doppler-site.jpg)

#### Le détail qui coince : plus de place dans `prd` / `svc`

L'agent voulait créer la configuration `prd_calcom`, mais :

![Claude Code — Doppler : les environnements prd et svc sont pleins (10/10 configs), impossible de créer prd_calcom ; question « Où je range les secrets de Cal.diy ? » → réponse « Dans stg_calcom »](captures-vps-claude-code/33-claude-secrets-doppler.jpg)

- les environnements Doppler **`prd`** et **`svc`** sont **pleins (10/10 configurations)** : impossible de créer `prd_calcom` ;
- aucun secret n'a été généré, rien n'est lancé ;
- l'agent demande : **« Où je range les secrets de Cal.diy ? »** → l'auteur répond **« Dans stg_calcom »**.

L'agent crée alors la configuration `stg_calcom`, y stocke les secrets, puis :

![Claude Code — « Created stg_calcom config and store secrets » : secrets créés, .env envoyé sur le serveur (lecture root uniquement), compose Postgres + Cal.diy + Caddy](captures-vps-claude-code/36-claude-doppler-stg-calcom.jpg)

> « Secrets créés dans `stg_calcom`. J'envoie le `.env` sur le serveur (**lecture root uniquement**) et j'écris le compose : Postgres, Cal.diy et Caddy, avec seulement Caddy exposé. »
> « Pushed `.env` and wrote compose + Caddyfile on server. »
> « Je télécharge les images et je lance la stack (l'image Cal.diy est lourde). »

L'agent lance ensuite `Probing registries for a published cal.diy image` (plus d'une minute) : il cherche une **image Docker publiée** de Cal.diy pour éviter le build local.

> **Doppler n'est pas magique :** c'est un coffre central. Si le compte Doppler est compromis, **toutes les clés sont exposées** — activez la 2FA, limitez les droits et les configurations (c'est d'ailleurs pourquoi l'agent s'est rabattu sur `stg_calcom` faute de place). L'alternative sans dépendance externe reste un `.env` sur le serveur en `chmod 600` (root uniquement), comme le fait l'agent ici pour le conteneur.

### 11.4 Ce qui s'est réellement passé : build local ou image officielle

Après `Probing registries for a published cal.diy image` (aucune image publiée utilisable sous `calcom/cal.diy`), l'agent ne lance pas le build tête baissée : il compare les deux options dans un tableau.

![Claude Code — tableau comparatif Builder Cal.diy vs Image cal.com v6.2.0 : 30 à 60 min de build contre quelques minutes, ~6 Go de RAM + 4 Go de swap, image bloquée en v6.2.0](captures-vps-claude-code/38-claude-cal-diy-ram.jpg)

| Critère | Builder Cal.diy | Image `cal.com` v6.2.0 |
|---|---|---|
| **Version** | à jour (dépôt actuel) | 8 mois de retard, plus mise à jour |
| **Temps** | 30 à 60 min de build | quelques minutes |
| **Risque** | le build Next.js demande ~6 Go de RAM ; l'agent ajoute **4 Go de swap** | aucun au lancement, mais pas de correctifs de sécurité |
| **Mises à jour** | on rebuild à chaque nouvelle version | bloqué en v6.2.0 |

> « Je recommande le build : c'est la vraie version open source actuelle, et le seul coût est le temps de build. »

Une fois le build lancé, l'agent détaille pourquoi c'est long :

![Claude Code — « Le build tourne vraiment cette fois » : premier essai échoué faute de buildx, puis explication « Pourquoi c'est long » (4 étapes, 6 Go de RAM pour Node, 20 à 40 min sur 2 CPU)](captures-vps-claude-code/37-claude-cal-diy-build.jpg)

> « Le build tourne vraiment cette fois. Le premier essai avait échoué tout de suite parce qu'il manquait **`buildx`**. Je l'ai installé et j'ai relancé. »
>
> **Pourquoi c'est long.** Cal.com est un très gros monorepo Next.js. Le Dockerfile enchaîne plusieurs étapes :
> 1. **`yarn install`** : plusieurs milliers de paquets npm (environ **2 Go**) à télécharger et installer ;
> 2. le build de **`@calcom/trpc`**, puis de l'embed (`embed-core`) ;
> 3. le build de l'**app web Next.js** : la grosse étape. Elle compile des centaines de pages et toutes les intégrations de l'App Store, et le Dockerfile réserve jusqu'à **6 Go de RAM** à Node (`--max-old-space-size=6144`) ;
> 4. la copie dans l'image finale et le remplacement de l'URL.
>
> « Sur un VPS avec 2 CPU, l'étape 3 prend à elle seule **20 à 40 minutes**. Cal.com publie normalement des images toutes faites justement pour éviter ça, mais il n'en existe pas pour Cal.diy. […] Si tu préfères l'image officielle **`calcom/cal.com:v6.2.0`** (de mars 2026, en ligne en quelques minutes), dis-le et j'arrête le build. Sinon je laisse tourner, je suis prévenu à la fin, puis je lance la stack et je vérifie `https://cal.shubham-sharma.fr`. »

Autrement dit, l'agent demande l'autorisation avant de basculer sur l'image officielle et laisse le build continuer en attendant. La narration, elle, résume simplement : « ça prend un petit peu de temps, mais une fois que c'est terminé, vous avez votre Cal.com disponible sur votre serveur » — en ajoutant qu'« évidemment, il vous faut de la RAM, il faut du CPU ». Elle cite aussi le prix du SaaS équivalent : **16 $/mois en version Team** (la page de tarifs Cal.com affichée plus loin confirme Teams à 16 $, Organizations à 37 $).

> **À retenir pour vos propres déploiements par prompt :** demandez à l'agent d'**estimer RAM/CPU/temps** avant de lancer un build ; pour un KVM 2 (2 vCPU, 8 Go), un build local de Cal.diy demande 30 à 60 min, ~6 Go pour Node et 4 Go de swap ajoutés par l'agent. L'image officielle `calcom/cal.com:v6.2.0` est en ligne en quelques minutes, mais reste 8 mois en retard et sans correctifs de sécurité : à vous de choisir entre fraîcheur du code et rapidité.

### 11.5 Après le déploiement

Une fois la stack lancée (Postgres + Cal.diy/Cal.com + Caddy) :

- l'application écoute sur `127.0.0.1:3000` uniquement ;
- **Caddy** publie `https://cal.shubham-sharma.fr` sur 80/443 avec un certificat **Let's Encrypt** automatique ;
- on ouvre l'URL et on crée le **premier compte administrateur** via l'assistant ;
- il reste à configurer un **SMTP** pour les e-mails de confirmation de rendez-vous (non fait dans la vidéo).

![Cal.com — page de tarifs : Individual Free, Teams 16 $/mois, Organizations 37 $/mois, Enterprise sur devis (rappel de la narration : 16 $/mois en Team)](captures-vps-claude-code/39-cal-com-pricing.jpg)

La vidéo revient ensuite sur le tableau blanc pour élargir le propos : au-delà des outils open source, un VPS piloté par Claude Code peut héberger **vos propres applications**. L'auteur raconte qu'il a « un serveur VPS spécialisé juste pour déployer [s]es applications » et un autre pour le **staging / pré-production**, afin de les montrer à ses clients avant mise en ligne — « c'est un peu infini tout ce qu'on peut faire ».

![Tableau blanc — Apps prod, Open source, Hermes : le VPS peut héberger des outils open source comme ses propres applications](captures-vps-claude-code/40-whiteboard-recap.jpg)

---

## 12. Coûts et limites observés

### 12.1 Coût de la démo

| Poste | Montant |
|---|---|
| Hostinger **KVM 2** Black Friday | **7,79 €/mois** (7,64 €/mois dans le panier sur 12 mois) |
| Pack 12 mois | 91,68 € + 18,34 € de taxes = **110,03 € TTC** à payer |
| Code promo `SHUBHAMSHARMA` | **-30,10 €** (plans 12 et 24 mois) |
| Nom de domaine | **offert 1 an** avec le VPS |
| Sauvegarde automatique quotidienne Hostinger (option) | 5,99 €/mois — **non activée** dans la vidéo |
| Renouvellement après promo | 16,99 €/mois |
| Doppler | palier gratuit suffisant selon l'auteur (ordre de grandeur « 10 à 40 clés API », à vérifier) |
| Alternative : Hetzner CX22 (guide 1) | ≈ 4,55 €/mois TTC (2 vCPU, 4 Go, 40 Go) |
| Équivalent SaaS Cal.com | 16 $/mois en version Team (coût cité par la narration) |

### 12.2 Limites et points de vigilance

- **La promesse « ça se fait en deux secondes » vaut pour l'orchestration**, pas pour le calcul : le build local de Cal.diy sur 2 vCPU / 8 Go prend 30 à 60 min (20 à 40 min pour la seule étape Next.js), demande ~6 Go de RAM pour Node et 4 Go de swap ajoutés par l'agent → prévoir un plan plus gros ou l'image officielle.
- **L'agent a besoin d'accès larges** : plugin + MCP Hostinger = accès à tout le compte Hostinger (API), plus la clé SSH root sur chaque serveur, plus les tokens DNS (OVH/Cloudflare) et Doppler. C'est ce qui le rend puissant et ce qui impose de **relire ses actions** (les boutons « Oui, vas-y », « Oui, ajoute-la », « Autoriser » sont des garde-fous utiles).
- **Le pare-feu Hostinger n'est pas attaché** aux VPS dans la démo (aucun groupe de pare-feu) : la sécurité repose sur `ufw` sur le serveur, plus le hardening SSH et fail2ban.
- **Docker contourne ufw** pour les ports publiés : liez les services internes à `127.0.0.1` et exposez seulement le reverse proxy sur 80/443.
- **Sauvegardes** : dans la vidéo, la sauvegarde quotidienne Hostinger n'est pas activée et l'agent ne met pas en place de sauvegarde de la base Postgres. Pensez à activer les sauvegardes/snapshots et à exporter la base (voir section 17 du [guide compagnon](GUIDE_HETZNER_COOLIFY.md#17-sauvegarder-et-restaurer-les-données-de-chaque-application)).
- **SMTP** : sans serveur mail, pas d'e-mails de confirmation pour Cal.diy (Brevo, Resend, SES, Mailgun…).
- **Le fournisseur de VPS** : Hostinger est pratique avec le plugin pour tout gérer depuis Claude Code, mais plus cher qu'Hetzner à configuration comparable ; le plugin/MCP est spécifique Hostinger.
- **La narration omet les limites du build** : l'écran montre un premier essai échoué (`buildx` manquant), une comparaison build (30 à 60 min, risque mémoire) contre image officielle (quelques minutes mais 8 mois de retard, sans correctifs de sécurité), et l'agent qui propose d'arrêter le build — alors que l'audio dit simplement « une fois que c'est terminé, vous avez votre Cal.com ». Gardez en tête qu'un déploiement par prompt peut prendre du temps et que l'agent vous rend la main.

---

## 13. Bonnes pratiques et check-list

### 13.1 Prompts réutilisables

- « Liste-moi mes VPS Hostinger » / « Renomme `srv1364770` en `serveur.shubham` ».
- « Connecte-toi en SSH à `serveur.shubham` et vérifie que tu as bien accès à tout. »
- « Audite la sécurité de ce serveur et propose-moi un plan pour le sécuriser. »
- « Sécurise le serveur (SSH par clé uniquement, ufw 22/80/443, fail2ban) et installe Docker + Compose. »
- « Installe la version open source de Cal.com sur `cal.mondomaine.fr` : DNS, secrets, reverse proxy HTTPS, Postgres, et préviens-moi si les ressources du VPS ne suffisent pas. »
- « Estime la RAM, le CPU et le temps nécessaires avant de lancer un build Docker. »
- « Configure une sauvegarde quotidienne de la base et envoie-la vers [stockage]. »

### 13.2 Check-list finale

1. **VPS** commandé avec **Ubuntu seul** (pas d'application préinstallée), localisation proche, **sauvegarde automatique** activée si vous y tenez.
2. **Claude Code** installé, environnement dédié « VPS » créé.
3. **Plugin Hostinger** installé depuis hPanel → API (ou via `/plugin` prompt `hostinger@claude-plugins-official`) ; Claude Code relancé.
4. **MCP `hostinger`** autorisé via `/mcp` → Connecter → Autoriser (OAuth).
5. **Flotte listée** ; serveur renommé lisiblement (`serveur.shubham`).
6. **Clé SSH** ajoutée via l'API, connexion root testée ; mot de passe SSH désactivé (`00-hardening.conf`).
7. **Pare-feu ufw** : 22, 80, 443 seulement (IPv4 + IPv6) ; **fail2ban** actif (5 échecs = 1 h).
8. **Docker + Compose** installés et testés (`hello-world`), démarrage auto.
9. **DNS** : sous-domaine → IP du VPS (skill du registrar : `/ovh`, Cloudflare, etc.) ; vérifier la propagation.
10. **Secrets** dans Doppler (ou `.env` `chmod 600` root) ; jamais de clé dans un prompt en clair ; 2FA sur Doppler.
11. **Déploiement** : app sur `127.0.0.1`, **Caddy** en reverse proxy HTTPS (Let's Encrypt), compte admin créé, **SMTP** ajouté pour les e-mails.
12. **Ressources** : swap activé ou plan supérieur si build local ; sinon image officielle.
13. **Sauvegardes** : snapshots Hostinger + dumps de base réguliers ; testez une restauration.
14. **Revue humaine** : relisez les actions de l'agent avant de cliquer « Oui, vas-y ».

---

## 14. Migrer un serveur Hostinger vers Hetzner en gardant applications et données

Objectif : déplacer les applications et **toutes leurs données** (bases, volumes, fichiers, secrets) d'un VPS Hostinger (hPanel) vers un serveur Hetzner Cloud, sans réinstaller de zéro et sans perdre d'utilisateurs, de rendez-vous ou de fichiers. On ne copie pas le disque brut (impossible entre deux hébergeurs) : on **sauvegarde, on recrée à l'identique sur Hetzner, on restaure, puis on bascule le DNS**.

> **Durée et coupure :** la préparation se fait à chaud sans interruption ; la bascule finale (gel des écritures → derniers dumps → DNS) prend en général **15 à 60 minutes** selon la taille des données et le TTL DNS. L'ancien serveur Hostinger reste intact au moins 48 à 72 h comme filet de sécurité.

### 14.1 Inventaire du serveur source (Hostinger)

Avant de toucher à quoi que ce soit, listez tout ce qui tourne et ce qui doit être conservé. Depuis Claude Code connecté en SSH au VPS Hostinger (ou via le plugin Hostinger) :

```bash
# Conteneurs, images, réseaux, volumes et tailles
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
docker compose ls
docker volume ls
df -h && du -sh /var/lib/docker/volumes/* 2>/dev/null

# Fichiers de déploiement et configuration
find /opt /srv /home /root -maxdepth 3 \( -name "docker-compose*.yml" -o -name "compose*.yaml" -o -name "Caddyfile" -o -name ".env*" \) 2>/dev/null
crontab -l 2>/dev/null; systemctl list-units --type=service --state=running | grep -v "systemd\|dbus\|ssh\|cron"

# Réseau et sécurité
ufw status numbered
ss -tulpn | grep LISTEN
```

À noter dans un tableau :

| À inventorier | Pourquoi |
|---|---|
| Domaines et sous-domaines (`cal.exemple.fr`, etc.) | Chaque enregistrement DNS **A** est à repointer vers l'IP Hetzner |
| Images Docker et **versions/tags précises** | Éviter que `latest` change entre-temps ; noter les digests (`docker inspect --format '{{.Config.Image}}' <conteneur>`) |
| Bases de données | PostgreSQL, MySQL/MariaDB, Redis, SQLite : à dumper séparément des volumes |
| Volumes nommés / bind mounts | Uploads, stockage Supabase, données Cal.com, média Umami… |
| Secrets | Fichiers `.env`, Doppler (`stg_calcom`…), clés SMTP |
| Reverse proxy et certificats | `Caddyfile` (ou configuration Traefik/Traefik labels de Coolify) |
| Ports exposés | Confirmer que seuls 22/80/443 sont publics et que les apps écoutent sur `127.0.0.1` |
| Tâches planifiées | Cron, systemd timers, jobs de sauvegarde |

Prompt Claude Code possible :

```
Fais l'inventaire complet de ce serveur : conteneurs, images et versions,
volumes avec leur taille, bases de données, fichiers compose/.env/Caddyfile,
crons, ports ouverts. Écris-le dans /root/inventaire.md et propose un plan
de sauvegarde pour tout restaurer sur un autre serveur.
```

### 14.2 Préparer le serveur Hetzner cible

1. **Choisir le plan** : restez en **x86_64** (CX/CPX) pour rester compatible avec les images amd64 (Supabase, cal.diy). Dimensionnement : CX33 (4 vCPU / 8 Go / 80 Go) pour reprendre un KVM 2 sans marge, **CX43 (8 vCPU / 16 Go / 160 Go)** si vous empilez plusieurs applications (voir grille dans le [guide 1](GUIDE_HETZNER_COOLIFY.md#131-préparer-le-serveur-le-dns-et-les-sous-domaines)).
2. **Créer le serveur** dans le projet Hetzner Cloud : localisation proche de vos utilisateurs (Nuremberg/Falkenstein/Helsinki ; pas de Paris chez Hetzner), image **Ubuntu 26.04 LTS** (idéalement la même version que la source), **clé SSH** ajoutée, IPv4 publique. Ajoutez le **Cloud Firewall** (22, 80, 443) — il ne remplace pas `ufw` (Docker publie les ports en contournant ufw), mais limite déjà l'extérieur.
3. **Provisionner le socle** comme sur Hostinger (section 10) : utilisateur `root` par clé SSH, `ufw` (22/80/443), `fail2ban`, Docker + Compose (même versions majeures que la source), swap si build local, `git`, `rsync`, `curl`.
4. **Installer l'outillage de migration** : `rsync`, `tar`, `gzip`, éventuellement `restic`/`rclone` pour un stockage hors site.
5. Si vous utilisez **Coolify**, réinstallez sur Hetzner **la même version** que sur Hostinger (script d'installation Coolify, voir guide 1) — vous choisirez en 14.7 entre restauration complète et redéploiement propre.

Pour toute la préparation, demandez à Claude Code de se connecter **en SSH** au nouveau serveur (le plugin Hostinger ne gère que les VPS Hostinger ; chez Hetzner, on utilise SSH ou l'API `hcloud`) :

```
Crée-moi un fichier de connexion SSH pour le serveur Hetzner <IP> (clé ~/.ssh/hetzner).
Ensuite, prépare-le comme le serveur Hostinger : ufw 22/80/443, fail2ban,
SSH par clé uniquement, Docker + Compose versions identiques, swap si < 16 Go.
```

### 14.3 Sauvegarder toutes les données sur Hostinger (à chaud, une première fois)

Créez un dossier de sauvegarde horodaté, par exemple `/root/migration-$(date +%F)/`, avec les sous-dossiers `db/`, `volumes/`, `config/`.

**a) Bases de données** — dump logique, toujours préférable à une copie de fichiers de données à chaud :

```bash
# PostgreSQL (une base ou toutes)
docker exec <conteneur_pg> pg_dump -U postgres -Fc <base> > db/<base>.dump
docker exec <conteneur_pg> pg_dumpall -U postgres | gzip > db/pg_all.sql.gz

# MySQL / MariaDB
docker exec <conteneur_mysql> sh -c 'mysqldump --single-transaction --routines --triggers --all-databases -uroot -p"$MYSQL_ROOT_PASSWORD"' | gzip > db/mysql_all.sql.gz

# Redis : dump RDB si des données doivent être conservées
docker exec <conteneur_redis> redis-cli SAVE && docker cp <conteneur_redis>:/data/dump.rdb db/redis.rdb

# SQLite (copier le fichier après avoir arrêté l'app, ou via .backup)
```

**b) Volumes Docker** (uploads, stockage Supabase/Cal.com, données Umami éventuelles) :

```bash
for v in $(docker volume ls -q); do
  docker run --rm -v "$v":/src:ro -v /root/migration:/backup alpine \
    tar czf "/backup/volumes/$(echo "$v" | tr '/' '_').tar.gz" -C /src .
done
```

Pour les bind mounts (`/opt/app/data`, `/var/www/...`), un simple `tar czf config/app-data.tar.gz -C /opt/app data` ou `rsync -a` suffit.

**c) Configuration** : fichiers `docker-compose*.yml`, `.env` (à conserver en `chmod 600`), `Caddyfile`, Dockerfiles éventuels, unités systemd, crontabs, et le dossier projet complet (`/opt/<app>`, `/srv/<app>`). Pour **Coolify**, sauvegardez aussi sa propre base et sa configuration (voir 14.7).

**d) Vérifiez les archives** (`tar tzf`, `gzip -t`) et copiez tout **hors site** (Hetzner Storage Box, S3, `restic`/`rclone`) : une sauvegarde qui ne vit que sur le serveur à migrer n'est pas une sauvegarde.

> **Spécificités Supabase** (si vous l'hébergez) : le dump PostgreSQL seul ne contient pas les fichiers du **Storage** (ils sont dans un volume) ni forcément les rôles/extensions. Sauvegardez la base + le volume de stockage + `.env`, et suivez la procédure de sauvegarde/restauration du [guide 1](GUIDE_HETZNER_COOLIFY.md#17-sauvegarder-et-restaurer-les-données-de-chaque-application) pour le remontage complet.

### 14.4 Transférer les sauvegardes vers Hetzner

```bash
# Depuis Hostinger vers Hetzner (clé SSH dédiée conseillée)
rsync -avP --numeric-ids -e "ssh -i ~/.ssh/hetzner" \
  /root/migration/ root@<IP_HETZNER>:/root/migration/

# Contrôle d'intégrité
cd /root/migration && sha256sum $(find . -type f) > SHA256SUMS
ssh -i ~/.ssh/hetzner root@<IP_HETZNER> "cd /root/migration && sha256sum -c SHA256SUMS"
```

`--numeric-ids` évite que les UID/GID numériques (postgres 999, www-data 33, etc.) soient écrasés lors de la copie.

### 14.5 Restaurer sur Hetzner et tester avant la bascule

1. **Recréer l'arborescence et les volumes** avec les mêmes noms de projet Compose : placez le `docker-compose.yml` dans le même chemin relatif (ex. `/opt/calcom`), ce qui garantit des volumes `<projet>_<service>` identiques. Sinon, déclarez `name:` dans le compose ou renommez les volumes (`docker volume create --name <vol>` puis extraction) :

```bash
docker volume create <volume>
docker run --rm -v <volume>:/dst -v /root/migration/volumes:/backup alpine \
  sh -c 'tar xzf /backup/<volume>.tar.gz -C /dst'
```

2. **Restaurer les bases** : démarrez uniquement les conteneurs de base de données (ou la base avec l'application arrêtée), puis :

```bash
# PostgreSQL
docker exec -i <conteneur_pg> pg_restore -U postgres -d <base> --no-owner < db/<base>.dump
# ou pour un dumpall :
gunzip -c db/pg_all.sql.gz | docker exec -i <conteneur_pg> psql -U postgres

# MySQL / MariaDB
gunzip -c db/mysql_all.sql.gz | docker exec -i <conteneur_mysql> mysql -uroot -p"$MYSQL_ROOT_PASSWORD"
```

Vérifiez ensuite : `\l` / `SHOW DATABASES`, nombre de lignes des tables importantes, présence des fichiers uploadés dans les volumes, et les rôles/owner attendus.

3. **Redéployer les applications** : clonez le dépôt au **même commit** ou réutilisez la même image taguée, remettez les `.env` (`chmod 600`, `chown` adapté), le `Caddyfile`, puis `docker compose up -d`. Pour **Cal.diy** : l'URL publique est intégrée au build ; comme le domaine ne change pas, l'image construite reste valable — mais si vous switchiez un jour l'image officielle `calcom/cal.com:v6.2.0`, les données de base reprennent comme prévu. Les services doivent continuer d'écouter sur `127.0.0.1`.

4. **Tester avant de toucher au DNS** :

```bash
# Test applicatif local en contournant le reverse proxy
curl -I http://127.0.0.1:3000
curl -H "Host: cal.exemple.fr" -I http://127.0.0.1:3000

# Test à travers Caddy en forçant la résolution vers l'IP Hetzner
curl --resolve cal.exemple.fr:443:<IP_HETZNER> -I https://cal.exemple.fr
```

Le dernier test peut échouer sur le certificat tant que le DNS pointe encore vers Hostinger : Caddy ne peut pas forcément valider le challenge ACME. Contentez-vous des tests locaux avant la bascule, ou servez un certificat temporaire (auto-signé / Let's Encrypt staging) — ne faites pas de nombreux essais de certificat réels, Let's Encrypt limite les certificats renouvelés pour un même domaine.

### 14.6 Bascule finale (coupure contrôlée)

Préparez la fenêtre à l'avance et abaissez le **TTL DNS** à 60–300 s au moins 24 h avant (cela réduit la propagation lors du changement d'IP).

1. **Geler les écritures sur Hostinger** : passez l'application en maintenance ou `docker compose stop` pour les conteneurs applicatifs (les volumes restent intacts). Idéalement, basculez le DNS pour une plage horaire creuse et prévenez les utilisateurs.
2. **Dernier différentiel** : refaites les dumps de bases (les données ont évolué depuis 14.3), les volumes modifiés, et `rsync` le delta vers Hetzner.
3. **Restaurer le dernier delta** sur Hetzner, puis démarrer toute la stack (`docker compose up -d`, ou les applications dans Coolify). Vérifiez les logs (`docker compose logs -f`) et les tests locaux de 14.5.
4. **Repointez le DNS** : mettez à jour chaque enregistrement **A** concerné vers l'IPv4 Hetzner — dans hPanel/registrar ou, comme dans la vidéo 2, en demandant à Claude Code de charger le skill du fournisseur (`/ovh`, Cloudflare…) pour modifier la zone. Si les sous-domaines sont gérés par le fournisseur de domaine offert Hostinger, utilisez sa zone DNS : rien n'oblige à changer de registrar, seule l'IP change.
5. **Vérifiez la propagation** : `dig +short cal.exemple.fr @1.1.1.1` et `@8.8.8.8` doivent renvoyer l'IP Hetzner.
6. **Caddy obtient automatiquement** de nouveaux certificats Let's Encrypt (les noms de domaine n'ont pas changé ; l'ancien certificat et sa clé peuvent aussi être copiés depuis le volume Caddy si vous voulez éviter une réémission).
7. **Tests fonctionnels** : ouverture HTTPS, connexion admin, création d'un enregistrement/rendez-vous (test d'écriture), téléchargement d'un fichier uploadé, envoi d'e-mail si SMTP configuré, webhooks/API (pensez à mettre à jour les listes blanches d'IP et les `AA`/DNS si pointés en dur), stats Umami, etc.

En cas de problème bloquant : **rollback immédiat** = remettre les enregistrements A sur l'IP Hostinger, redémarrer les conteneurs source (`docker compose start`). Tant que vous n'avez pas supprimé Hostinger, ce retour arrière prend le temps de la propagation DNS.

### 14.7 Cas particulier : Coolify

Si les applications sont gérées par **Coolify** sur Hostinger, deux approches :

| Approche | Quand | Étapes clés |
|---|---|---|
| **A. Redéploiement propre (recommandée)** | Apps versionnées dans Git, peu de réglages manuels | 1) Installer Coolify **même version** sur Hetzner ; 2) reconnecter Coolify à son serveur local (Clé SSH gérée par Coolify, IP mise à jour) ; 3) recréer les projets/apps depuis Git ou `docker compose` ; 4) déployer une première fois pour créer les volumes, puis y restaurer les données (dumps + volumes) selon 14.5 ; 5) vérifier domaines/Traefik et HTTPS. |
| **B. Restauration complète (lift & shift)** | Beaucoup d'apps/réglages à conserver à l'identique | Sauvegarder sur Hostinger : base `coolify-db` (`docker exec coolify-db pg_dump -U coolify ...`), dossier `/data/coolify` (dont `/data/coolify/source/.env` avec `APP_KEY`), et volumes des applications + dumps. Installer Coolify sur Hetzner, restaurer `coolify-db` + `/data/coolify` (même chemin), puis redémarrer les conteneurs Coolify ; mettre à jour l'IP du serveur local dans Coolify et relancer les proxies. |

**Pièges Coolify à connaître :**

- Le fichier `.env` de Coolify (`/data/coolify/source/.env`) contient la clé `APP_KEY` qui **chiffre les variables d'environnement stockées en base** : sans lui, restaurer `coolify-db` ne suffit pas à récupérer les secrets des applications.
- Les volumes Docker des applications Coolify portent des noms liés au projet/identifiant interne : restaurez les données dans les volumes recréés par Coolify (approche A) plutôt que de deviner les noms.
- Les certificats et la configuration du proxy (Traefik) sont gérés par Coolify : après changement d'IP, vérifiez que les certificats sont réémis et que les URLs des applications n'utilisent pas l'ancienne IP.
- La base `coolify-db` contient aussi les clés SSH/paramètres du « localhost » (serveur intégré) : après restauration, vérifiez que Coolify voit bien son serveur et ses applications (`Settings` / `Servers`), sinon approche A.

### 14.8 Check-list post-migration et décommissionnement

- [ ] DNS : tous les sous-domaines pointent vers l'IP Hetzner (`dig`), TTL remis à 3600 après validation.
- [ ] HTTPS valide sur chaque domaine (certificats émis, renouvellement automatique Caddy/Traefik).
- [ ] Conteneurs `healthy`, redémarrage automatique (`restart: unless-stopped`), aucune erreur dans les logs.
- [ ] Bases : comptages/tables vérifiés, écritures et lectures OK depuis l'interface.
- [ ] Fichiers/volumes : uploads anciens et nouveaux accessibles.
- [ ] SMTP, crons, webhooks, intégrations (API externes) revisités.
- [ ] Sécurité : SSH par clé uniquement, `ufw` 22/80/443, fail2ban, Docker mis à jour, apps internes sur `127.0.0.1`, Cloud Firewall Hetzner en place.
- [ ] Sauvegardes : backups automatiques Hetzner (+20 %) ou snapshots activés, dumps planifiés, **test de restauration** effectué.
- [ ] Surveillance : uptime/monitoring pointé sur les nouvelles IP (ping/HTTP).
- [ ] Si Coolify/apps lancés par Claude Code : reconnecter l'agent en SSH sur Hetzner (le plugin Hostinger ne gère pas Hetzner), créer un environnement Claude Code « Hetzner », documenter l'IP et les accès.
- [ ] Après **7 jours** de fonctionnement stable et une dernière archive complète conservée hors ligne : résiliez/supprimez le VPS Hostinger (récupérez le domaine offert s'il doit être conservé et son transfert).

### 14.9 Prompts Claude Code réutilisables

```
Inventorie le serveur Hostinger (<IP>) en SSH : conteneurs, images et versions,
volumes, bases de données, .env, compose/Caddyfile, crons. Écris /root/inventaire.md
et un script de sauvegarde complet vers /root/migration.
```

```
Prépare le serveur Hetzner <IP> (clé ~/.ssh/hetzner) : Ubuntu à jour, SSH par clé,
ufw 22/80/443, fail2ban, Docker + Compose, swap si nécessaire.
```

```
Restaure sur Hetzner les volumes et bases du dossier /root/migration, démarre la stack,
puis teste chaque application en local (curl 127.0.0.1 et en-tête Host) sans toucher au DNS.
```

```
Prépare la bascule : gèle les applications sur Hostinger, refais les dumps et le rsync
différentiel, restaure sur Hetzner, puis change l'enregistrement DNS A <domaine> vers <IP_HETZNER>
via le skill du fournisseur DNS. Vérifie et fais un rapport.
```

> **À retenir :** une migration réussie n'est pas « copier le disque », c'est **sauvegarder proprement (dumps + volumes + secrets + configs), restaurer et tester sur la cible avant de basculer le DNS, puis garder l'ancien serveur comme retour arrière**. Avec Claude Code en SSH, l'inventaire, les sauvegardes et la restauration se scriptent en quelques prompts — mais relisez toujours les commandes qui touchent aux volumes et au DNS.

---

## Annexe — index des captures

Toutes les images sont dans [`captures-vps-claude-code/`](captures-vps-claude-code/) ; les horodatages sont approximatifs (extraits à 1 image/seconde de la vidéo de 15 min 25). La capture 16 (fiche hPanel détaillée) est un arrêt sur image pris plus tard (≈ 10:14), d'où son horodatage qui se chevauche avec les captures suivantes.

| # | Fichier | Instant | Contenu |
|---|---|---|---|
| 01 | `01-mapping-alternatives.jpg` | ~0:21 | Mapping SaaS payants → Umami, Dub, Cal.com, DocuSeal |
| 02 | `02-terminal-ssh.jpg` | ~1:16 | Terminal : `ssh root@mon-vps`, `Permission denied (publickey)`, `ssh-keygen -t ed25519` |
| 03 | `03-claude-code-3-vps.jpg` | ~2:13 | Animation : Claude Code pilotant 3 VPS |
| 04 | `04-umami-dashboard.jpg` | ~5:09 | Umami — tableau de bord d'analytics auto-hébergé |
| 05 | `05-whiteboard-usages-vps.jpg` | ~5:49 | Tableau blanc : Apps prod, Open source, Hermes, alimentés par Claude |
| 06 | `06-excalidash-dashboard.jpg` | ~6:01 | ExcaliDash — interface « All Drawings » |
| 07 | `07-excalidash-github.jpg` | ~6:14 | ExcaliDash — dépôt GitHub et README d'installation |
| 08 | `08-docuseal.jpg` | ~6:35 | DocuSeal — accueil « Signature de documents » |
| 09 | `09-cal-com.jpg` | ~7:16 | Cal.com — accueil français « Le meilleur moyen de planifier vos réunions » |
| 10 | `10-hostinger-vps-list.jpg` | ~7:29 | Hostinger hPanel — liste des VPS existants |
| 11 | `11-hostinger-black-friday.jpg` | ~7:44 | Hostinger — offres Black Friday KVM 1/2/4/8 |
| 12 | `12-hostinger-panier.jpg` | ~8:24 | Panier : Pack KVM 2 12 mois, domaine offert, code SHUBHAMSHARMA, total 110,03 € |
| 13 | `13-claude-code-nouvel-env.jpg` | ~8:59 | Claude Code — création de l'environnement « VPS » |
| 14 | `14-claude-code-env-vps.jpg` | ~9:06 | Claude Code — l'environnement « VPS » dans le sélecteur |
| 15 | `15-hostinger-hpanel-vps.jpg` | ~9:09 | hPanel — Aperçu général du VPS `srv1364770.hstgr.cloud` (Ubuntu 26.04 LTS) |
| 16 | `16-hostinger-vps-infos.jpg` | ~10:14 | hPanel — Informations du VPS (KVM 2, Paris, Ubuntu 26.04 LTS, SSH root, expiration) |
| 17 | `17-hostinger-connecter-claude.jpg` | ~9:13 | hPanel API — « Connecter Claude Code », installation en un clic |
| 18 | `18-hostinger-oauth-ouvrir-claude.jpg` | ~9:19 | Navigateur — popup « Authorize Hostinger MCP » / Ouvrir Claude Code |
| 19 | `19-claude-plugin-prompt.jpg` | ~9:23 | Claude Code — prompt d'installation `hostinger@claude-plugins-official` |
| 20 | `20-claude-plugin-installe.jpg` | ~9:49 | Claude Code — plugin installé (7 skills), MCP à autoriser via `/mcp` |
| 21 | `21-claude-mcp-connecteurs.jpg` | ~9:44 | Claude Code — serveurs MCP, bouton Connecter pour `hostinger` |
| 22 | `22-claude-flotte-vps.jpg` | ~9:54 | Claude Code — tableau des 6 VPS de la flotte |
| 23 | `23-claude-renommage-serveur.jpg` | ~10:19 | Claude Code — `srv1364770` renommé `serveur.shubham` |
| 24 | `24-claude-cle-ssh-ajout.jpg` | ~10:45 | Claude Code — `Permission denied`, ajout de la clé via l'API Hostinger |
| 25 | `25-claude-etat-serveur.jpg` | ~11:04 | Claude Code — état du serveur : Ubuntu 26.04.1, 2 CPU, 7,7 Go RAM, port 22 |
| 26 | `26-claude-audit-securite.jpg` | ~11:17 | Claude Code — points de sécurité (mot de passe SSH root, ufw inactif) |
| 27 | `27-claude-securisation-ssh.jpg` | ~11:31 | Claude Code — mot de passe SSH coupé, tâches de sécurisation |
| 28 | `28-claude-docker-ufw-installes.jpg` | ~11:55 | Claude Code — Docker 29.1.3, Compose 2.40.3, avertissement ufw/Docker |
| 29 | `29-claude-recap-securisation.jpg` | ~12:05 | Claude Code — récap ufw, fail2ban, Docker, démarrage auto |
| 30 | `30-claude-plan-cal-diy.jpg` | ~12:26 | Claude Code — plan Cal.diy (Docker Compose, Caddy HTTPS, SMTP reporté) |
| 31 | `31-claude-domaine-cal.jpg` | ~12:39 | Claude Code — domaine `cal.shubham-sharma.fr` saisi, checklist, recherche DNS |
| 32 | `32-claude-dns-ovh.jpg` | ~12:49 | Claude Code — DNS chez OVH, skill `/ovh` chargé |
| 33 | `33-claude-secrets-doppler.jpg` | ~13:04 | Claude Code — Doppler `prd`/`svc` pleins (10/10), réponse « Dans stg_calcom » |
| 34 | `34-doppler-env-illustration.jpg` | ~13:27 | Animation — fichier `.env` avec `API_KEY_1`, `API_KEY_2`, `API_KEY_3` |
| 35 | `35-doppler-site.jpg` | ~13:39 | Doppler — page d'accueil « One platform. Every secret. » |
| 36 | `36-claude-doppler-stg-calcom.jpg` | ~13:54 | Claude Code — secrets créés dans `stg_calcom`, `.env` root, compose + Caddyfile |
| 37 | `37-claude-cal-diy-build.jpg` | ~14:14 | Claude Code — « Le build tourne vraiment cette fois » : `buildx` manquant, « Pourquoi c'est long » (4 étapes, 6 Go RAM, 20-40 min) |
| 38 | `38-claude-cal-diy-ram.jpg` | ~13:57 | Claude Code — tableau comparatif Builder Cal.diy vs image `cal.com:v6.2.0` (temps, RAM/swap, mises à jour) |
| 39 | `39-cal-com-pricing.jpg` | ~14:28 | Cal.com — page de tarifs (Teams 16 $, Organizations 37 $) |
| 40 | `40-whiteboard-recap.jpg` | ~14:37 | Tableau blanc final — Apps prod, Open source, Hermes |

---

*Guide établi par transcription audio intégrale + lecture image par image de la vidéo. Les interfaces et versions (Hostinger hPanel, Claude Code, plugin `hostinger@claude-plugins-official`, Ubuntu 26.04 LTS, Cal.diy) évoluent : adaptez les libellés si elles diffèrent légèrement. Certains détails sont tirés des captures (écran) et peuvent compléter la narration, comme signalé dans le texte.*
