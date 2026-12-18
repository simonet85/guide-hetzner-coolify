# Benchmark — Hostinger VPS vs Hetzner Cloud (décembre 2026)

> **But :** comparer objectivement les deux hébergeurs utilisés dans les guides [`GUIDE_VPS_CLAUDE_CODE.md`](GUIDE_VPS_CLAUDE_CODE.md) (Hostinger KVM + plugin Claude Code) et [`GUIDE_HETZNER_COOLIFY.md`](GUIDE_HETZNER_COOLIFY.md) (Hetzner + Coolify), pour choisir selon son profil, son budget et son niveau d'automatisation.
> **Sources :** prix et configurations relevés dans les deux vidéos et guides (offres Black Friday Hostinger de la vidéo 2 ; grille Hetzner Cloud Cost-Optimized du guide 1), complétés par les caractéristiques publiques des deux offres. **Les tarifs évoluent** (promotions, TVA, IPv4, backups) : vérifiez toujours le prix affiché au moment de la commande.
> **Conventions :** les prix Hetzner sont **hors TVA** (ajoutez 20 % si elle s'applique à vous) et **hors IPv4** (≈ 0,30 € HT/mois) et hors backups (+20 %). Les prix Hostinger affichés en promotion sont donnés pour un engagement 12/24 mois ; le panier ajoute la TVA (exemple vidéo : 91,68 € HT + 18,34 € de taxes = 110,03 € TTC).

---

## 1. Résumé exécutif

| Besoin | Gagnant | Pourquoi |
|---|---|---|
| **Prix d'appel / promo** | **Hostinger** | KVM 2 Black Friday ≈ 7,79 €/mois (≈ 9,17 € TTC/mois sur 12 mois) avec domaine offert 1 an |
| **Coût sur la durée (renouvellement)** | **Hetzner** | Tarifs stables, pas de hausse promo → plein tarif ; CX33 8 Go ≈ 9,29 € HT/mois |
| **CPU et RAM par euro (plein tarif)** | **Hetzner** | CX33 = 4 vCPU / 8 Go à 8,99 € HT (~1,12 € HT/Go) contre KVM 2 = 2 vCPU / 8 Go à 16,99 € au renouvellement (~2,12 €/Go) |
| **Pilotage par agent IA (Claude Code)** | **Hostinger** | Plugin + MCP officiels (`hostinger@claude-plugins-official`) : flotte, DNS/domaine, clé SSH, hPanel en un prompt |
| **Confort / simplicité** | **Hostinger** | hPanel lisible, Ubuntu préinstallé, domaine offert, support grand public |
| **Fiabilité, réseau, API** | **Hetzner** | Référence du marché, API/hcloud CLI solides, datacenters européens matures, snapshots et backups intégrés |
| **Grosse compilation Docker (ex. Cal.diy)** | **Hetzner** | Plus de RAM et de vCPU pour le même prix ; CX43 16 Go ≈ 16,49 € HT/mois contre KVM 4 16 Go à 21,99 € au renouvellement |

**Verdict court :** Hostinger est intéressant **pendant la promo** et pour le **confort piloté par Claude Code** (plugin/MCP, domaine offert) ; Hetzner reste le meilleur choix **sur la durée**, pour la **puissance par euro** et pour un usage **Coolify + plusieurs applications** — à condition d'accepter SSH/API plutôt que le plugin Hostinger.

---

## 2. Offres comparées

### 2.1 Hostinger — VPS KVM (offres Black Friday de la vidéo 2)

| Plan | Prix promo affiché | Prix renouvellement | vCPU | RAM | Disque NVMe | Trafic |
|---|---|---|---|---|---|---|
| KVM 1 | 5,49 €/mois | 11,99 €/mois | 1 | 4 Go | 50 Go | 4 To |
| **KVM 2** (le plus populaire) | **7,79 €/mois** (7,64 € HT/mois dans le panier 12 mois) | 16,99 €/mois | 2 | 8 Go | 100 Go | 8 To |
| KVM 4 | 10,99 €/mois | 21,99 €/mois | 4 | 16 Go | 200 Go | 16 To |
| KVM 8 | 21,99 €/mois | 43,99 €/mois | 8 | 32 Go | 400 Go | 32 To |

Extras observés dans le panier de la vidéo : domaine offert 1 an, protection confidentialité 0 €, sauvegarde automatique quotidienne **5,99 €/mois** (option, non cochée), emplacement France–Paris (19 ms), renouvellement automatique activé, code promo `SHUBHAMSHARMA` (−30,10 € sur 12/24 mois).

### 2.2 Hetzner Cloud — Cost-Optimized x86 (guide 1, prix HT/mois, 20 To de trafic inclus)

| Plan | vCPU | RAM | Disque NVMe | Prix HT/mois | Remarque |
|---|---|---|---|---|---|
| CX22 (ancienne gamme vidéo 1) | 2 | 4 Go | 40 Go | ≈ 3,95 € (≈ 4,55 € TTC avec TVA + IPv4) | Remplacé par CX23 |
| CX23 | 2 | 4 Go | 40 Go | 5,99 € | Insuffisant pour Supabase + autres apps |
| **CX33** | 4 | 8 Go | 80 Go | **8,99 €** | Minimum « juste » pour Coolify + plusieurs apps |
| **CX43** | 8 | 16 Go | 160 Go | **16,49 €** | **Recommandé** pour les 5 apps du guide 1 + Coolify |
| CX53 | 16 | 32 Go | 320 Go | 29,99 € | Confortable / fort trafic |
| CPX32 | 4 | 8 Go | 80 Go (Regular) | 30,49 € | Plus cher sans bénéfice ici |
| CPX42 | 8 | 16 Go | 160 Go (Regular) | 59,49 € | Plus cher sans bénéfice ici |
| CAX21 / CAX31 (Arm) | 4 / 8 | 8 / 16 Go | 80 / 160 Go | 10,99 € / 21,49 € | Déconseillé : cal.diy et Supabase sont amd64 |

Extras Hetzner : IPv4 ≈ 0,30 € HT/mois, trafic supplémentaire 1 €/To, **backups automatiques = +20 %** du prix du serveur (≈ 3,30 €/mois sur CX43), snapshots 0,0143 €/Go/mois, facturation horaire avec plafond mensuel. TVA 20 % en sus si applicable.

---

## 3. Prix normalisés (€ par Go de RAM, par vCPU)

Calculs indicatifs : Hetzner = prix HT + 0,30 € IPv4, hors TVA, hors backups. Hostinger promo = prix affiché + 20 % de TVA estimée (le panier vidéo donne 110,03 € TTC / 12 = **9,17 € TTC/mois** pour KVM 2). Renouvellement Hostinger = prix affiché au renouvellement (TVA non précisée à l'écran).

| Offre | Prix mensuel normalisé | €/Go RAM | €/vCPU | RAM/vCPU |
|---|---|---|---|---|
| Hostinger KVM 1 — promo | 5,49 € → ≈ 6,59 € TTC | 1,37 → 1,65 | 5,49 → 6,59 | 4 Go |
| Hetzner CX23 | 6,29 € HT | 1,57 | 3,15 | 2 Go |
| **Hostinger KVM 2 — promo** | **9,17 € TTC** (panier) | **1,15** | 4,59 | 4 Go |
| Hostinger KVM 2 — renouvellement | 16,99 € | 2,12 | 8,50 | 4 Go |
| **Hetzner CX33** | **9,29 € HT** (≈ 11,15 € TTC) | **1,16** | **2,32** | 2 Go |
| Hostinger KVM 4 — promo | 10,99 € → ≈ 13,19 € TTC | 0,82 | 3,30 | 4 Go |
| Hostinger KVM 4 — renouvellement | 21,99 € | 1,37 | 5,50 | 4 Go |
| **Hetzner CX43** | **16,79 € HT** (≈ 20,15 € TTC) | **1,05** | **2,10** | 2 Go |
| Hostinger KVM 8 — promo | 21,99 € → ≈ 26,39 € TTC | 0,82 | 3,30 | 4 Go |
| Hetzner CX53 | 30,29 € HT | 0,95 | 1,89 | 2 Go |

**Lecture :**

- **À l'achat en promo**, Hostinger KVM 2 est au même niveau que Hetzner CX33 en RAM/€, avec un domaine offert en plus — mais **2 vCPU contre 4** et seulement 8 To de trafic (CX33 inclut 20 To).
- **Au renouvellement**, Hetzner reprend l'avantage : KVM 2 passe à ~2,12 €/Go contre ~1,16 €/Go pour CX33, et le CX43 (16 Go, 8 vCPU) coûte ~16,79 € HT contre 21,99 € pour le KVM 4 (16 Go, 4 vCPU).
- Les offres promo Hostinger les plus intéressantes en €/Go sont **KVM 4 et KVM 8**, à condition d'accepter l'engagement et le tarif de renouvellement.

---

## 4. Fonctionnalités et écosystème

| Critère | Hostinger | Hetzner Cloud |
|---|---|---|
| **Panneau** | hPanel simple (aperçu, infos VPS, API, sauvegardes) | Console Cloud + API REST + CLI `hcloud` |
| **OS** | Ubuntu (26.04 LTS dans la vidéo), templates | Toutes images cloud (Ubuntu, Debian, Alpine…), snapshots et images personnalisées |
| **Claude Code / agents IA** | **Plugin `hostinger@claude-plugins-official` + MCP** : lister/renommer les VPS, ajouter une clé SSH, gérer le compte via API | **Pas de plugin officiel** : SSH directement, `hcloud` CLI/API, ou Coolify ; très bien outillé pour un agent via terminal |
| **Domaine** | Offert 1 an avec le VPS (panier vidéo) | À acheter ou déléguer séparément (OVH, Cloudflare…) |
| **DNS** | Intégré au compte hPanel | Externe (zone gérée chez le registrar) |
| **Sauvegardes** | Option quotidienne 5,99 €/mois ; planification hebdo par défaut dans la vidéo | Backups auto +20 % du prix, snapshots 0,0143 €/Go/mois, Storage Box/S3 disponibles |
| **Pare-feu** | Groupes de pare-feu optionnels (aucun attaché dans la vidéo) | Cloud Firewall inclus ; + ufw/fail2ban côté serveur dans tous les cas |
| **Facturation** | Engagement 12/24 mois, renouvellement plein tarif | Horaire avec plafond mensuel, pas d'engagement |
| **Réseau / localisation** | France–Paris (19 ms dans la vidéo), autres régions | Allemagne (Nuremberg/Falkenstein), Finlande, + autres ; pas de Paris à ce jour |
| **Architecture** | x86_64 | x86_64 (CX/CPX) et Arm (CAX) |
| **Sécurité serveur** | À faire soi-même (ssh clé, ufw, fail2ban) | À faire soi-même (ssh clé, ufw, fail2ban) — identique |

---

## 5. Coût total illustratif sur 24 mois

Hypothèses : TVA 20 % incluse, Hostinger KVM 2 pris en promo 12 mois puis renouvelé 12 mois au tarif affiché (hors TVA, à vérifier), domaine offert la 1re année puis renouvelé à ≈ 10–15 €/an non compté ; Hetzner CX33 avec IPv4 et backups +20 % (≈ 1,80 € HT/mois), TVA 20 %.

| Poste | Hostinger KVM 2 | Hetzner CX33 |
|---|---|---|
| Année 1 | 110,03 € TTC (panier vidéo, 12 mois) | (8,99 + 0,30 + 1,80) × 12 = 133,08 € HT ≈ 159,70 € TTC |
| Année 2 | 16,99 × 12 = 203,88 € (à majorer TVA si applicable) | 133,08 € HT ≈ 159,70 € TTC |
| **Total 24 mois** | **≈ 314 €** (≈ 293 € si le renouvellement est TTC, ≈ 355 € s'il est HT) | **≈ 319 € TTC** |
| Ressources | 2 vCPU / 8 Go / 100 Go / 8 To | 4 vCPU / 8 Go / 80 Go / 20 To |
| Remise incluse | domaine offert 1 an + support | backups automatiques +20 % incluses ci-dessus |

**Lecture :** sur 24 mois, les deux formules se rejoignent en prix, mais **Hetzner offre 2 fois plus de vCPU** et des backups automatiques ; Hostinger compense par le domaine offert, 20 Go de disque en plus et le confort du plugin. Sur des durées plus longues, l'écart se creuse en faveur de Hetzner (pas de renouvellement à plein tarif).

---

## 6. Quel hébergeur pour quel usage ?

| Profil | Recommandation |
|---|---|
| **Débutant, veut tout piloter depuis Claude Code sans SSH** | Hostinger KVM 2 (engagement 12 mois max pour limiter l'effet renouvellement) |
| **Vitrine / petit projet perso avec domaine offert** | Hostinger KVM 1 ou KVM 2 en promo |
| **Coolify + Supabase, Umami, DocuSeal, ExcaliDash, cal.diy** | **Hetzner CX43** (8 vCPU / 16 Go / 160 Go) — voir guide 1 |
| **Build local lourd (Cal.diy) sur un seul VPS** | Hetzner CX43 ou KVM 4 ; dans tous les cas prévoir swap ou image préconstruite |
| **Longue durée, budget maîtrisé** | Hetzner (tarifs stables, facturation horaire) |
| **Multi-serveurs, API/automatisation avancée** | Hetzner (API, CLI `hcloud`, Terraform, snapshots) |
| **Besoin d'un datacenter en France** | Hostinger (Paris) ; Hetzner est en Allemagne/Finlande |
| **Test rapide du plugin Hostinger / serveur jetable** | Hostinger (domaine offert, plugin MCP) |

---

## 7. Méthodologie et limites

- Les prix Hostinger proviennent de la page **Black Friday** et du panier de la vidéo 2 ; ils incluent une réduction promotionnelle conditionnée à un engagement 12 ou 24 mois et un code promo (`SHUBHAMSHARMA`). Le tarif de renouvellement affiché à l'écran (16,99 €/mois pour KVM 2) n'indique pas clairement HT/TTC : considérez-le comme un ordre de grandeur.
- Les prix Hetzner proviennent de la grille **Cost-Optimized** du guide 1 (prix HT) ; la gamme a évolué depuis la vidéo (CX22 → CX23, tarifs revus). L'IPv4 (≈ 0,30 € HT/mois) et les backups (+20 %) sont à ajouter.
- Les performances pures (CPU single-core, I/O disque, latence réseau) ne sont pas mesurées ici : ce benchmark compare **offre, prix, ressources et écosystème**, pas des bancs d'essai. Les deux hébergeurs utilisent du NVMe et des CPU partagés ; Hetzner propose aussi des plans « Regular Performance » (CPX) pour des CPU dédiés plus stables.
- Les besoins RAM/CPU indiqués (Supabase, build Cal.diy) sont ceux observés dans les deux vidéos/guides, pas des minimums officiels.

---

## 8. Conclusion

- **Choisissez Hostinger** si vous voulez le confort maximal avec Claude Code (plugin + MCP officiels), un domaine offert et un prix d'entrée très bas — en restant lucide sur le renouvellement et en prenant un engagement court.
- **Choisissez Hetzner** si vous hébergez plusieurs applications ou une stack Coolify, si vous voulez le meilleur rapport puissance/prix dans le temps et une API propre — le plugin Hostinger n'existe pas chez Hetzner, mais un agent IA connecté en SSH (ou via `hcloud` / Coolify) fait le même travail.
- **Combinaison pragmatique :** un petit VPS Hostinger (promo, domaine offert) pour tester/les projets légers, et un Hetzner CX33/CX43 pour la production et les données. La procédure pour déménager d'Hostinger vers Hetzner sans perdre applications ni données est dans [`GUIDE_VPS_CLAUDE_CODE.md`](GUIDE_VPS_CLAUDE_CODE.md#14-migrer-un-serveur-hostinger-vers-hetzner-en-gardant-applications-et-données).
