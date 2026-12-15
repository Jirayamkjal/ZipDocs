---
title: "Génération de trafic dans le lab LGTM : VM Debian légères (BD, Apache, Kestrel) pour plusieurs équipes"
subtitle: "otelcol-contrib 0.164.0 + node_exporter → otel-gw.spd.lab → Kafka → Mimir / Loki / Tempo — Debian 13, hors ligne"
lang: fr-FR
---

# Génération de trafic dans le lab LGTM : VM Debian légères (BD, Apache, Kestrel) pour plusieurs équipes

Ce runbook complète le runbook LGTM (`Runbook_LGTM_Kafka_Offline_Debian13_DNS-Simple.md`) et le runbook Grafana (`Runbook_Grafana_Dashboards_Groupes_AD.md`, §11 « Cloisonnement par équipe »). Il **ne modifie aucune VM existante** : il ajoute cinq petites VM Debian 13 qui fabriquent des journaux, des métriques et des traces réalistes pour **plusieurs équipes fictives**, sans aucune VM Windows (trop gourmande en mémoire).

**Ce que tu vas mettre en place :**

1. **bd01** : PostgreSQL 17 et MariaDB 11.8, avec journaux de requêtes lentes et exporteurs ;
2. **app01, fact01, rh01** : un Apache en proxy inverse devant des applications **ASP.NET Core (Kestrel)** instrumentées avec OpenTelemetry, une VM par équipe ;
3. **gen01** : un générateur de trafic **k6** piloté par des minuteries systemd (profils normal, pointe, erreurs, BD lente, Apache 404/5xx, chaîne d'appels) ;
4. un **collecteur `otelcol-contrib` par VM** (le même agent que sur la VM ELK, §6.1 du runbook LGTM), qui envoie tout en OTLP à **otel-gw**, plus **node_exporter** et des **exporteurs locaux** (apache, postgres, mariadb) ;
5. des **étiquettes cohérentes** (`team`, `app`, `env`, `service.name`, `service.namespace`) pour que le cloisonnement par équipe du runbook Grafana (un locataire et une organisation par équipe) fonctionne avec ces données.

**Légende.** « **testé** » = exécuté sur la machine de rédaction (Debian 13, **pas** ton lab) avec les binaires exacts : otelcol-contrib 0.164.0 (`validate` et exécution réelle avec un exportateur `debug`), PostgreSQL 17.12 et Apache 2.4.71 extraits des paquets Debian 13, postgres_exporter 0.21.1, apache_exporter 1.1.3, k6 2.4.0, SDK .NET 10.0.405 (compilation et exécution de l'application d'exemple). « **non testé** » = rédigé d'après la documentation, **jamais exécuté** : Hyper-V, AD et DNS, unités systemd, nftables, MariaDB et mysqld_exporter, dépôt APT local, et surtout **tout ce qui passe par ton otel-gw, Kafka, Mimir, Loki, Tempo et Grafana**. Les requêtes du §9 sont donc à confirmer sur ton lab.

**Règles de sécurité appliquées partout :**

- aucun mot de passe sur une ligne de commande ni dans l'historique du shell : mots de passe **générés** (`openssl rand`) ou lus avec `read -rsp`, écrits dans des fichiers **0600**, passés aux bases par l'entrée standard (`printf … | psql`), jamais en argument ;
- les applications lisent leur mot de passe de base dans un `EnvironmentFile` systemd **0600** ;
- l'exporteur PostgreSQL et l'agent n'ont **aucun** mot de passe (authentification `peer` par socket) ; mysqld_exporter lit un fichier `my.cnf` 0600 ;
- aucune commande de ce runbook n'affiche un secret. Si un secret apparaît à l'écran, dans un journal ou sur une photo, **fais-le tourner**.

---

## 1. Objectif et architecture

### 1.1 Décisions reprises

| Sujet | Choix | Origine |
|---|---|---|
| Agent de collecte | **un seul collecteur `otelcol-contrib` (0.164.0) par VM**, plus `node_exporter` et des exporteurs locaux | runbook LGTM §5.0 et §6 |
| Chemin des données | VM → **otel-gw :4317** (OTLP gRPC, sans TLS) → Kafka (sujets par équipe) → consommateurs → Mimir, Loki, Tempo | runbook LGTM, runbook Grafana §11.4 |
| Locataire (équipe) | décidé **sur otel-gw** d'après `host.name`, jamais par l'agent | runbook Grafana §11.1 et §11.6 |
| Métriques du nœud | `node_exporter` `:9100`, **scrapé par le Prometheus agent d'otel-gw** (job `node`, étiquette `vm`) | runbook Grafana §11.6.1 |
| Système | Debian 13, **hors ligne** | runbook LGTM |
| Production | Rancher K8s ; ici, **VM de lab** uniquement | décision d'architecture |

### 1.2 Contrainte qui dicte le plan : un serveur = une équipe

Le locataire est choisi d'après `host.name` : **tout ce qui sort d'une VM appartient à une seule équipe**. Deux équipes ne peuvent donc pas partager une VM sans partager leurs données. Le plan en découle :

- **une VM web par équipe d'applications** (Apache + Kestrel de cette équipe) ;
- **une VM de bases de données tenue par l'équipe BD** (cas réel d'une équipe de DBA : elle voit les métriques et les requêtes lentes de **toutes** les bases, mais pas les journaux applicatifs des autres équipes) ;
- **gen01** n'est dans aucune équipe : ses données vont au locataire **plateforme** (organisation 1).

### 1.3 Schéma

```mermaid
flowchart LR
  subgraph GEN["gen01 (plateforme)"]
    K6["k6<br/>minuteries systemd"]
  end
  subgraph APP["app01 — équipe app"]
    AP1["Apache :80"] --> P1["portail :5101"]
    AP1 --> C1["catalogue :5102"]
    OC1["otelcol-contrib<br/>node_exporter<br/>apache_exporter"]
  end
  subgraph FACT["fact01 — équipe fact"]
    AP2["Apache :80"] --> F1["factures :5201"]
    AP2 --> F2["paiements :5202"]
    OC2["otelcol-contrib<br/>node_exporter<br/>apache_exporter"]
  end
  subgraph RH["rh01 — équipe rh"]
    AP3["Apache :80"] --> R1["conges :5301"]
    OC3["otelcol-contrib<br/>node_exporter<br/>apache_exporter"]
  end
  subgraph BD["bd01 — équipe bd"]
    PG[("PostgreSQL 17 :5432")]
    MA[("MariaDB 11.8 :3306")]
    OC4["otelcol-contrib<br/>node_exporter<br/>postgres_exporter<br/>mysqld_exporter"]
  end
  K6 -->|"HTTP :80 + traceparent"| AP1
  K6 --> AP2
  K6 --> AP3
  P1 -->|SQL| PG
  C1 -->|SQL| PG
  F1 -->|SQL| PG
  F2 -->|SQL| MA
  R1 -->|SQL| MA
  F1 -.->|"/api/chaine (inter-équipes)"| AP1
  OC1 -->|"OTLP gRPC 4317"| GW["otel-gw.spd.lab"]
  OC2 --> GW
  OC3 --> GW
  OC4 --> GW
  PROM["Prometheus agent d'otel-gw"] -->|"scrape node_exporter :9100"| OC1
  PROM --> OC2
  PROM --> OC3
  PROM --> OC4
  GW --> KAFKA["kafka01<br/>sujets par équipe"]
  KAFKA --> ST["Mimir, Loki, Tempo<br/>un locataire par équipe"]
  ST --> GF["grafana01<br/>une organisation par équipe"]
```

### 1.4 Les VM

| VM | Rôle | Équipe (locataire) | vCPU | RAM démarrage | RAM min / max (dynamique) | Disque (VHDX dynamique) |
|---|---|---|---|---|---|---|
| **bd01** | PostgreSQL 17, MariaDB 11.8, postgres_exporter, mysqld_exporter, node_exporter, otelcol-contrib | `bd` | 1 | 1,5 Go | 1 Go / 2 Go | 20 Go |
| **app01** | Apache, 2 applications Kestrel, apache_exporter, node_exporter, otelcol-contrib | `app` | 1 | 1 Go | 1 Go / 1,5 Go | 12 Go |
| **fact01** | idem, 2 applications | `fact` | 1 | 1 Go | 1 Go / 1,5 Go | 12 Go |
| **rh01** | idem, 1 application | `rh` | 1 | 1 Go | 1 Go / 1,5 Go | 12 Go |
| **gen01** | k6, minuteries systemd, node_exporter (collecteur facultatif) | `plateforme` (non déclarée) | 1 | 0,75 Go | 0,5 Go / 1 Go | 8 Go |
| **Total** | | | **5** | **5,25 Go** | **4,5 Go / 7,5 Go** | **64 Go** (maximum) |

> Valeurs **de départ**, à mesurer (§9, contrôle 12). Mesures faites sur la machine de rédaction, hors VM : otelcol-contrib ≈ **222 Mo** de RSS dans le cas défavorable (otel-gw injoignable, 10 requêtes/s), une application Kestrel ≈ **122 Mo** avec `DOTNET_GCHeapHardLimit` à 100 Mio, apache_exporter ≈ 15 Mo, postgres_exporter ≈ 13 Mo. Le budget global et la comparaison avec les ressources du lab sont au §12.

---

## 2. Équipes, applications et étiquettes

### 2.1 Les équipes

Les noms `app` et `bd` (et leurs groupes AD) sont **ceux du runbook Grafana** (§11.1 et §11.12.1) ; `fact` et `rh` sont des équipes **fictives ajoutées ici**. Les identifiants respectent la règle de l'inventaire (`^[a-z][a-z0-9]{1,14}$`).

| Identifiant (= locataire) | Organisation Grafana | Groupe AD | Serveur | Utilisateur de test |
|---|---|---|---|---|
| `app` | Equipe App | `GG-Grafana-Equipe-App` (runbook Grafana §11.12.1) | `app01` | `gf-app` (existant) |
| `bd` | Equipe BD | `GG-Grafana-Equipe-BD` (runbook Grafana §11.12.1) | `bd01` | `gf-bd` (existant) |
| `fact` | Equipe Facturation | `GG-Grafana-Equipe-Fact` (à créer, §4.3) | `fact01` | `gf-fact` (à créer) |
| `rh` | Equipe RH | `GG-Grafana-Equipe-RH` (à créer, §4.3) | `rh01` | `gf-rh` (à créer) |

Si l'équipe `app` ou `bd` existe déjà dans l'inventaire avec d'autres serveurs (`app02`, `bd02`…), **ne la recrée pas** : ajoute seulement `app01` ou `bd01` (§4.4).

Dans chaque organisation d'équipe, le runbook Grafana provisionne les dossiers **Systèmes** (`lab-systemes`) et **Journaux** (`lab-journaux`), réutilisés tels quels : le tableau « Nœuds » filtre sur `job="node"` et la variable `vm`, que ces VM fournissent.

### 2.2 Équipe → applications → serveur → port → base

| Équipe | Application (`service.name`) | Serveur | Port Kestrel (127.0.0.1) | URL via Apache | Base | Rôle SQL | `/api/chaine` appelle |
|---|---|---|---|---|---|---|---|
| app | `portail` | app01 | 5101 | `http://app01.spd.lab/portail/` | PostgreSQL `portail` | `portail_app` | `catalogue` (même équipe) |
| app | `catalogue` | app01 | 5102 | `http://app01.spd.lab/catalogue/` | PostgreSQL `catalogue` | `catalogue_app` | `portail` (même équipe) |
| fact | `factures` | fact01 | 5201 | `http://fact01.spd.lab/factures/` | PostgreSQL `factures` | `factures_app` | `catalogue` d'**app01** (inter-équipes) |
| fact | `paiements` | fact01 | 5202 | `http://fact01.spd.lab/paiements/` | MariaDB `paiements` | `paiements_app` | `factures` (même équipe) |
| rh | `conges` | rh01 | 5301 | `http://rh01.spd.lab/conges/` | MariaDB `conges` | `conges_app` | `paiements` de **fact01** (inter-équipes) |

Les appels inter-équipes servent à vérifier le cloisonnement : la trace d'une requête est **coupée par ressource**, chaque équipe ne voit que ses propres spans (runbook Grafana §11.3, ligne « Trace qui traverse app01 et bd01 »).

### 2.3 Étiquettes : ce qui est imposé, où ça atterrit

Les applications ne choisissent **pas** leur équipe : le collecteur de la VM écrase `service.namespace`, `team` et `deployment.environment` (modèle `{{EQUIPE}}` / `{{ENV}}` rempli une fois par VM, §5.3).

| Clé | Valeur | Loki | Mimir | Tempo |
|---|---|---|---|---|
| `service.name` | application (`portail`…) ou composant (`httpd`, `postgresql`, `mariadb`, `journald`) | étiquette `service_name` | `job` (applications : `<équipe>/<appli>` ; infra : `apache`, `postgres`, `mariadb`) | `resource.service.name` |
| `service.namespace` | **identifiant d'équipe** (`app`, `fact`, `rh`, `bd`) | étiquette `service_namespace` | préfixe de `job` (applications seulement) | `resource.service.namespace` |
| `deployment.environment` | `lab` | étiquette `deployment_environment` | via `env` | `resource.deployment.environment` |
| `team`, `app` | équipe, application | métadonnée structurée (filtre `\| team="app"`) | **étiquettes de série** `team`, `app` | `resource.team`, `resource.app` |
| `env`, `vm` | `lab`, nom court de la VM | — | **étiquettes de série** | — |
| `host.name` | nom court de la VM | métadonnée structurée | `target_info` | `resource.host.name` |

> **À confirmer sur ton Loki.** Les étiquettes d'index `service_name`, `service_namespace` et `deployment_environment` viennent de la liste par défaut de l'ingestion OTLP de Loki ; `team` et `app` n'y figurent pas et restent des **métadonnées structurées** (filtrables, pas indexées). Le contrôle 6 du §9 liste les étiquettes réelles.

---

## 3. Prérequis et préparation hors ligne

### 3.1 Valeurs à remplir

| Variable | Exemple / valeur | Où |
|---|---|---|
| Domaine du lab | `spd.lab` (utilisé par le runbook Grafana) | partout |
| Passerelle OTLP | `otel-gw.spd.lab:4317` | collecteurs |
| `<RESEAU_LAB>` | réseau du lab, ex. `192.0.2.0/24` (plage de documentation du runbook LGTM) | nftables, `pg_hba` |
| `<RESEAU_LAB_SQL>` | même réseau au format MariaDB, ex. `192.0.2.%` | comptes MariaDB |
| `<IP_OTEL_GW>`, `<IP_APP01>`, `<IP_FACT01>`, `<IP_RH01>`, `<IP_BD01>`, `<IP_GEN01>` | à choisir | DNS, nftables |
| `<COMMUTATEUR_LAB>`, `<ISO_DEBIAN>`, `<DOSSIER_VHDX>` | ceux du §4.3 du runbook LGTM | Hyper-V |
| Compte d'administration des VM | `admin` (sudo), comme le runbook LGTM | SSH |

### 3.2 Versions

| Composant | Version | Source | État |
|---|---|---|---|
| otelcol-contrib | **0.164.0** | **déjà dans le lot du lab** : `/opt/lgtm-bundle/otelcol-contrib/otelcol-contrib_0.164.0_linux_amd64.deb` sur otel-gw | pinné par le lab |
| node_exporter | **1.12.1** | déjà dans `/opt/lgtm-bundle/node_exporter/` | pinné par le lab |
| postgres_exporter | **0.21.1** | GitHub `prometheus-community/postgres_exporter` | dernière version relevée le 15 déc. 2026 |
| apache_exporter | **1.1.3** | GitHub `Lusitaniae/apache_exporter` | idem |
| mysqld_exporter | **0.21.0** | GitHub `prometheus/mysqld_exporter` | idem |
| k6 | **2.4.0** | GitHub `grafana/k6` | idem |
| ASP.NET Core Runtime | **10.0.16** (.NET 10 LTS) | `builds.dotnet.microsoft.com` | idem. Le SDK 10.0.405 a servi à compiler l'exemple. La version 11.0 (STS) existe aussi : si tu l'utilises, change le moteur d'exécution **et** le SDK ensemble |
| PostgreSQL / MariaDB / Apache | 17.12 / 11.8.9 / 2.4.71 | dépôt Debian 13 « trixie » (index du 15 déc. 2026) | via le dépôt APT local (§3.4) |

> Ces versions sont celles de la machine de rédaction le 15 déc. 2026 : **relis-les** sur les pages des projets au moment du téléchargement et adapte les variables du script §3.3. Le runbook LGTM épingle volontairement 0.164.0 et 1.12.1 : ne les change pas ici.

### 3.3 Lot à télécharger sur le poste Windows

Même méthode que le §3 du runbook LGTM : le poste Windows **télécharge, empaquette et copie** ; la vérification se fait sous Linux (§3.5).

```powershell
# Poste Windows, PowerShell - Telecharger-Trafic.ps1 (non teste)
$Sortie = 'C:\lgtm-trafic'
$Pg  = '0.21.1'; $Ap = '1.1.3'; $My = '0.21.0'; $K6 = '2.4.0'; $Net = '10.0.16'
New-Item -ItemType Directory -Force -Path "$Sortie\exporters","$Sortie\k6","$Sortie\dotnet" | Out-Null
$Fichiers = @(
  @{ D='exporters'; U="https://github.com/prometheus-community/postgres_exporter/releases/download/v$Pg/postgres_exporter-$Pg.linux-amd64.tar.gz" }
  @{ D='exporters'; U="https://github.com/prometheus-community/postgres_exporter/releases/download/v$Pg/sha256sums.txt"; Nom="postgres_exporter-$Pg.sha256sums.txt" }
  @{ D='exporters'; U="https://github.com/Lusitaniae/apache_exporter/releases/download/v$Ap/apache_exporter-$Ap.linux-amd64.tar.gz" }
  @{ D='exporters'; U="https://github.com/Lusitaniae/apache_exporter/releases/download/v$Ap/sha256sums.txt"; Nom="apache_exporter-$Ap.sha256sums.txt" }
  @{ D='exporters'; U="https://github.com/prometheus/mysqld_exporter/releases/download/v$My/mysqld_exporter-$My.linux-amd64.tar.gz" }
  @{ D='exporters'; U="https://github.com/prometheus/mysqld_exporter/releases/download/v$My/sha256sums.txt"; Nom="mysqld_exporter-$My.sha256sums.txt" }
  @{ D='k6';        U="https://github.com/grafana/k6/releases/download/v$K6/k6-v$K6-linux-amd64.tar.gz" }
  @{ D='k6';        U="https://github.com/grafana/k6/releases/download/v$K6/k6-v$K6-checksums.txt" }
  @{ D='dotnet';    U="https://builds.dotnet.microsoft.com/dotnet/aspnetcore/Runtime/$Net/aspnetcore-runtime-$Net-linux-x64.tar.gz" }
)
foreach ($f in $Fichiers) {
  $nom = if ($f.Nom) { $f.Nom } else { Split-Path $f.U -Leaf }
  Invoke-WebRequest -UseBasicParsing -Uri $f.U -OutFile "$Sortie\$($f.D)\$nom"
}
# Manifeste de transfert : sert seulement a prouver, cote Linux, que la copie n'a rien altere
Get-ChildItem -Recurse $Sortie -File | Get-FileHash -Algorithm SHA256 | ForEach-Object { "$($_.Hash.ToLower())  $($_.Path.Substring($Sortie.Length+1).Replace('\','/'))" } | Set-Content "$Sortie\MANIFEST-SHA256.txt"
Get-Content "$Sortie\MANIFEST-SHA256.txt"
```

L'empreinte du runtime .NET est publiée sur la page de la version (`https://dotnet.microsoft.com/download/dotnet/10.0`, fichier `releases.json` du canal, champ `hash` en SHA-512) : elle sera comparée sous Linux au §3.5.

Ajoute dans `C:\lgtm-trafic` : `LabApi.tgz` (l'application publiée, §7.3) et `depot-lab.tgz` (le dépôt APT local, §3.4).

### 3.4 Paquets Debian : dépôt APT local (non testé)

Les paquets Debian (Apache, PostgreSQL, MariaDB, `curl`, `jq`, `nftables`) ont beaucoup de dépendances. Le plus fiable hors ligne : les télécharger **une fois** sur une VM de préparation qui a Internet temporairement, puis en faire un dépôt local.

1. Crée une VM Debian 13 **jetable**, installée **exactement comme** les VM du lab (§4.5 du runbook LGTM : mêmes tâches cochées), branchée un moment sur un commutateur avec accès Internet (par exemple « Default Switch »). Elle doit être **fraîche** : `--download-only` ne télécharge que ce qui **manque** par rapport à son état.
2. Dessus :

```bash
# VM de préparation (Internet), en root
apt-get update
apt-get install -y --download-only --no-install-recommends apache2 postgresql mariadb-server curl jq nftables
mkdir -p /root/depot && cp /var/cache/apt/archives/*.deb /root/depot/
apt-get install -y apt-utils            # APRÈS la copie : ses dépendances n'ont pas à figurer dans le dépôt
cd /root/depot
apt-ftparchive packages . > Packages && gzip -kf Packages
apt-ftparchive release . > Release
ls -1 *.deb | wc -l; du -sh .
tar -czf /root/depot-lab.tgz -C /root depot
sha256sum /root/depot-lab.tgz
```

3. Récupère `depot-lab.tgz` (SFTP) vers `C:\lgtm-trafic`. **Éteins et supprime** la VM de préparation.

Sur chaque VM qui en a besoin (bd01 et les VM web), le dépôt est utilisé **sans toucher** à la configuration APT du système :

```bash
# Sur la VM cible, en root, après réception du lot (§3.6)
mkdir -p /opt/depot-lab && tar -xzf /var/tmp/lgtm-trafic/depot-lab.tgz -C /opt/depot-lab --strip-components=1
echo 'deb [trusted=yes] file:/opt/depot-lab ./' > /etc/apt/sources.list.d/depot-lab.list
cat > /usr/local/sbin/apt-lab <<'EOF2'
#!/bin/sh
# apt-get qui n'utilise QUE le dépôt local (aucune tentative de connexion Internet)
exec apt-get -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/depot-lab.list -o Dir::Etc::sourceparts=- -o APT::Get::List-Cleanup=0 "$@"
EOF2
chmod 0755 /usr/local/sbin/apt-lab
apt-lab update 2>&1 | tail -3
```

> `[trusted=yes]` désactive la signature du dépôt : l'intégrité vient de l'empreinte SHA-256 de `depot-lab.tgz` (§3.5). Pour un dépôt signé, signe `Release` avec une clé GPG du lab ; ce n'est pas nécessaire ici. Si `apt-lab update` refuse le dépôt, lis son message : l'erreur la plus courante est un `Release` vide (`apt-utils` absent au moment de la génération).

### 3.5 Transfert et vérification sur otel-gw

Même chaîne que les §3.6 à §3.8 du runbook LGTM : copie vers **otel-gw**, qui vérifie, range et distribue.

```powershell
# Poste Windows (non teste)
scp.exe -r C:\lgtm-trafic admin@otel-gw.spd.lab:/var/tmp/
```

```bash
# Sur otel-gw, en root
cd /var/tmp/lgtm-trafic
sha256sum -c MANIFEST-SHA256.txt                         # attendu : « OK » pour chaque fichier (transfert intact)
# Empreintes publiées par les projets (récupérées avec les archives)
for t in postgres_exporter apache_exporter mysqld_exporter; do (cd exporters && sha256sum -c --ignore-missing "$t"-*.sha256sums.txt); done
(cd k6 && sha256sum -c --ignore-missing k6-v*-checksums.txt)
# Runtime .NET : SHA-512 à comparer à la main avec le champ « hash » de la page de la version
sha512sum dotnet/aspnetcore-runtime-*-linux-x64.tar.gz | cut -c1-32
```

Attendu : uniquement des lignes `OK` ; pour le runtime, les 32 premiers caractères doivent correspondre à ceux de la page (comparaison **manuelle**). Une fois tout contrôlé, range le lot et fabrique le fichier d'empreintes que les VM recontrôleront (même principe que `lgtm-sha256-attendus`) :

```bash
# Sur otel-gw, en root
test ! -e /opt/lgtm-trafic
install -d -o root -g root -m 0755 /opt/lgtm-trafic
cp -a /var/tmp/lgtm-trafic/. /opt/lgtm-trafic/
cd /opt/lgtm-trafic
find . -type f ! -name 'lgtm-sha256-trafic' ! -name 'MANIFEST-SHA256.txt' ! -name '*sha256sums.txt' ! -name '*checksums.txt' -print0 | sort -z | xargs -0 sha256sum | sed 's# \./# #' > lgtm-sha256-trafic
chmod -R go-w /opt/lgtm-trafic; wc -l lgtm-sha256-trafic
```

### 3.6 Distribution aux VM (depuis otel-gw)

Sur le modèle de `distribuer-lot.sh` (§3.9 du runbook LGTM) : chaque VM ne reçoit que ses fichiers et les **recontrôle elle-même**. Les fichiers déjà pinnés par le lab (otelcol-contrib, node_exporter) viennent de `/opt/lgtm-bundle`. Les VM doivent être installées (§4.2) et joignables en SSH ; le mot de passe SSH est demandé par `ssh`, jamais passé en argument.

```bash
cat > /var/tmp/distribuer-trafic.sh <<'EOF2'
#!/bin/bash
# distribuer-trafic.sh (VM otel-gw, root) - envoie à chaque VM de trafic seulement ses fichiers,
# puis recontrôle les empreintes SUR la VM de destination.
set -euo pipefail
BUN=/opt/lgtm-bundle ; TRA=/opt/lgtm-trafic
SSH=${SSH:-ssh} ; UTIL=${UTIL:-admin}
DOM=spd.lab
NE=node_exporter/node_exporter-1.12.1.linux-amd64.tar.gz
OC=otelcol-contrib/otelcol-contrib_0.164.0_linux_amd64.deb
PGE=$(cd $TRA && ls exporters/postgres_exporter-*.linux-amd64.tar.gz)
APE=$(cd $TRA && ls exporters/apache_exporter-*.linux-amd64.tar.gz)
MYE=$(cd $TRA && ls exporters/mysqld_exporter-*.linux-amd64.tar.gz)
K6=$(cd $TRA && ls k6/k6-v*-linux-amd64.tar.gz)
NET=$(cd $TRA && ls dotnet/aspnetcore-runtime-*-linux-x64.tar.gz)
declare -A BASE=( [bd01]="$NE $OC" [app01]="$NE $OC" [fact01]="$NE $OC" [rh01]="$NE $OC" [gen01]="$NE $OC" )
declare -A TRAF=(
  [bd01]="$PGE $MYE depot-lab.tgz"
  [app01]="$APE $NET LabApi.tgz depot-lab.tgz"
  [fact01]="$APE $NET LabApi.tgz depot-lab.tgz"
  [rh01]="$APE $NET LabApi.tgz depot-lab.tgz"
  [gen01]="$K6"
)
# fichier d'empreintes combiné (lot du lab + lot trafic)
COMB=$(mktemp); cat $BUN/lgtm-sha256-attendus $TRA/lgtm-sha256-trafic > "$COMB"
for vm in "${!BASE[@]}"; do
  [ -n "${1:-}" ] && [ "$1" != "$vm" ] && continue
  echo "== $vm ($vm.$DOM)"
  STAGE=$(mktemp -d); mkdir -p "$STAGE/lgtm-trafic"
  for f in ${BASE[$vm]}; do mkdir -p "$STAGE/lgtm-trafic/$(dirname $f)"; cp "$BUN/$f" "$STAGE/lgtm-trafic/$f"; done
  for f in ${TRAF[$vm]};  do mkdir -p "$STAGE/lgtm-trafic/$(dirname $f)"; cp "$TRA/$f" "$STAGE/lgtm-trafic/$f"; done
  cp "$COMB" "$STAGE/lgtm-trafic/lgtm-sha256-attendus"
  tar -C "$STAGE" -cf - lgtm-trafic | \
    $SSH "$UTIL@$vm.$DOM" 'rm -rf /var/tmp/lgtm-trafic && tar -xf - -C /var/tmp && cd /var/tmp/lgtm-trafic && sha256sum -c --ignore-missing lgtm-sha256-attendus'
  rm -rf "$STAGE"
done
rm -f "$COMB"
echo "Distribution terminée : chaque VM a recontrôlé ses fichiers (lignes OK ci-dessus)."
EOF2
bash /var/tmp/distribuer-trafic.sh            # toutes les VM ; ou : bash /var/tmp/distribuer-trafic.sh app01
```

> **Non testé** (aucune VM sous la main). Les fichiers arrivent dans `/var/tmp/lgtm-trafic` de chaque VM. `sha256sum --ignore-missing` échoue si **aucun** fichier du manifeste n'est présent : c'est le contrôle voulu. `LabApi.tgz` et `depot-lab.tgz` doivent être dans `/opt/lgtm-trafic` (ajoute-les au lot avant l'étape de fabrication de `lgtm-sha256-trafic`).

---

## 4. Création des VM, DNS, AD et déclaration des équipes

### 4.1 Avant de commencer

- **Checkpoint** Hyper-V d'otel-gw (nftables, §4.4) et de grafana01 (formulaire d'équipes), comme au §4.3 du runbook LGTM.
- Vérifie la mémoire de l'hôte avant de créer quoi que ce soit : **§12**. Le lab actuel atteint déjà 26 Go au maximum sur 32 Go.

### 4.2 VM Hyper-V (PowerShell en administrateur, sur l'hôte, non testé)

```powershell
# Cree les 5 VM de trafic (generation 2, memoire dynamique, VHDX dynamique). Ne modifie aucune VM existante.
$Switch = '<COMMUTATEUR_LAB>'        # Get-VMSwitch
$Dossier = '<DOSSIER_VHDX>'          # ex. C:\Hyper-V
$Iso = '<ISO_DEBIAN>'                # ex. C:\lgtm-iso\debian-13.7.0-amd64-netinst.iso
$Vms = @(
  @{ Nom='bd01';   Cpu=1; Dem=1.5GB; Min=1GB;   Max=2GB;   Disque=20GB }
  @{ Nom='app01';  Cpu=1; Dem=1GB;   Min=1GB;   Max=1.5GB; Disque=12GB }
  @{ Nom='fact01'; Cpu=1; Dem=1GB;   Min=1GB;   Max=1.5GB; Disque=12GB }
  @{ Nom='rh01';   Cpu=1; Dem=1GB;   Min=1GB;   Max=1.5GB; Disque=12GB }
  @{ Nom='gen01';  Cpu=1; Dem=768MB; Min=512MB; Max=1GB;   Disque=8GB }
)
foreach ($v in $Vms) {
  if (Get-VM -Name $v.Nom -ErrorAction SilentlyContinue) { Write-Host "$($v.Nom) existe deja : ignoree"; continue }
  New-VM -Name $v.Nom -Generation 2 -MemoryStartupBytes $v.Dem -SwitchName $Switch -NewVHDPath "$Dossier\$($v.Nom)\$($v.Nom).vhdx" -NewVHDSizeBytes $v.Disque | Out-Null
  Set-VMProcessor -VMName $v.Nom -Count $v.Cpu
  Set-VMMemory   -VMName $v.Nom -DynamicMemoryEnabled $true -StartupBytes $v.Dem -MinimumBytes $v.Min -MaximumBytes $v.Max
  Set-VMFirmware -VMName $v.Nom -SecureBootTemplate MicrosoftUEFICertificateAuthority
  Add-VMDvdDrive -VMName $v.Nom -Path $Iso
  Set-VMFirmware -VMName $v.Nom -FirstBootDevice (Get-VMDvdDrive -VMName $v.Nom)
  Set-VM -Name $v.Nom -AutomaticCheckpointsEnabled $false -AutomaticStartAction Nothing
  Write-Host "$($v.Nom) creee"
}
```

`AutomaticStartAction Nothing` : ces VM ne démarrent **pas** avec l'hôte ; tu les allumes pour les tests (économie de mémoire).

Installe Debian 13 sur chacune comme au §4.5 du runbook LGTM (netinst, sans environnement graphique, serveur SSH et utilitaires usuels), avec le **nom d'hôte court** `bd01`, `app01`, `fact01`, `rh01`, `gen01` (c'est lui qui devient `host.name`), puis applique la section 5.0 du runbook LGTM : contrôle DNS, **node_exporter** (étape 2), journal plafonné (étape 3) et la fonction `set_limits` (étape 4). Dans cette section, remplace `lab.example.test` par `spd.lab` et lis les fichiers dans `/var/tmp/lgtm-trafic` (même contenu que `/var/tmp/lgtm-lot` pour node_exporter).

**Heure.** Mimir et Loki rejettent les échantillons trop anciens ou futurs, et Kerberos tolère 5 minutes d'écart. Sur chaque VM : `timedatectl show -p NTPSynchronized` doit répondre `NTPSynchronized=yes` (source : dc01, comme le reste du lab). Sinon règle d'abord l'heure.

### 4.3 DNS et AD (dc01, PowerShell en administrateur du domaine, non testé)

```powershell
# DNS : un enregistrement A + PTR par VM (zone spd.lab) - adresses à choisir
Add-DnsServerResourceRecordA -ZoneName 'spd.lab' -Name 'bd01'   -IPv4Address '<IP_BD01>'   -CreatePtr
Add-DnsServerResourceRecordA -ZoneName 'spd.lab' -Name 'app01'  -IPv4Address '<IP_APP01>'  -CreatePtr
Add-DnsServerResourceRecordA -ZoneName 'spd.lab' -Name 'fact01' -IPv4Address '<IP_FACT01>' -CreatePtr
Add-DnsServerResourceRecordA -ZoneName 'spd.lab' -Name 'rh01'   -IPv4Address '<IP_RH01>'   -CreatePtr
Add-DnsServerResourceRecordA -ZoneName 'spd.lab' -Name 'gen01'  -IPv4Address '<IP_GEN01>'  -CreatePtr

# Groupes AD des deux nouvelles equipes (app et bd existent deja : runbook Grafana §11.12.1)
Import-Module ActiveDirectory
foreach ($n in 'GG-Grafana-Equipe-Fact','GG-Grafana-Equipe-RH') {
  if (-not (Get-ADGroup -Filter "Name -eq '$n'")) {
    New-ADGroup -Name $n -GroupScope Global -GroupCategory Security -Path 'CN=Users,DC=spd,DC=lab' -Description 'Organisation Grafana d''equipe (cloisonnement)'
  }
}
# Utilisateurs de test : mot de passe saisi masque, jamais sur la ligne de commande
foreach ($u in 'gf-fact','gf-rh') {
  if (-not (Get-ADUser -Filter "SamAccountName -eq '$u'")) {
    $pw = Read-Host "Mot de passe de $u" -AsSecureString
    New-ADUser -Name $u -SamAccountName $u -UserPrincipalName "$u@spd.lab" -Path 'CN=Users,DC=spd,DC=lab' -AccountPassword $pw -Enabled $true
    Remove-Variable pw
  }
}
Add-ADGroupMember -Identity 'GG-Grafana-Equipe-Fact' -Members 'gf-fact'
Add-ADGroupMember -Identity 'GG-Grafana-Equipe-RH'   -Members 'gf-rh'
Get-ADGroup -Filter "Name -like 'GG-Grafana-Equipe-*'" | Select-Object Name, DistinguishedName
```

Les DN affichés sont ceux à recopier dans le formulaire du §4.4. Un membre d'équipe ne doit être dans **aucun** autre groupe `GG-Grafana-*` (contrôle du §11.12.1 du runbook Grafana).

### 4.4 Déclarer les équipes **avant** d'envoyer des données

> **Ordre important.** Tant qu'un serveur n'est pas dans l'inventaire, ses données vont au locataire **plateforme** (sujets Kafka existants, runbook Grafana §11.6). Déclare les équipes **avant** de démarrer les collecteurs ; sinon les premières données restent dans `plateforme` et ne bougent plus.

Ouvre `https://grafana01.spd.lab/lgtm-admin/` (avec la barre finale `/`) et ajoute, une équipe à la fois (§11.9.6 du runbook Grafana), en attendant « ok » entre chaque :

| Identifiant | Nom | Groupe AD (DN) | Serveurs |
|---|---|---|---|
| `app` | Equipe App | `CN=GG-Grafana-Equipe-App,CN=Users,DC=spd,DC=lab` | `app01` (+ ceux déjà déclarés) |
| `bd` | Equipe BD | `CN=GG-Grafana-Equipe-BD,CN=Users,DC=spd,DC=lab` | `bd01` (+ ceux déjà déclarés) |
| `fact` | Equipe Facturation | `CN=GG-Grafana-Equipe-Fact,CN=Users,DC=spd,DC=lab` | `fact01` |
| `rh` | Equipe RH | `CN=GG-Grafana-Equipe-RH,CN=Users,DC=spd,DC=lab` | `rh01` |

Chaque passage prend 1 à 3 minutes. Contrôles (runbook Grafana §11.13, points 1 et 14) : sur kafka01, `kafka-topics.sh --list | grep -E '_(fact|rh)$'` montre trois sujets par nouvelle équipe ; sur grafana01, `journalctl -u lgtm-equipes-generer -n 30` se termine par « Terminé : OK ». Le générateur ajoute aussi les adresses de ces serveurs au jeu nftables `agents_otlp` d'otel-gw (§11.7.3) : **les enregistrements DNS du §4.3 doivent donc exister avant**.

**gen01** n'est pas déclarée. Si tu veux ses journaux (collecteur facultatif, §8.4), ajoute **à la main** son adresse dans `/etc/nftables.conf` d'otel-gw, dans les `elements` du jeu `agents_otlp` à côté du DC et d'ELK (§11.7.3 : une règle ajoutée seulement en mémoire est perdue au premier passage), puis `nft -c -f /etc/nftables.conf` et recharge nftables comme tu le fais déjà.

### 4.5 Pare-feu des VM de trafic (nftables, non testé)

```bash
# /etc/nftables.conf sur app01, fact01, rh01 - EXEMPLE (console Hyper-V ouverte : une erreur sur le port 22 coupe SSH)
cat > /etc/nftables.conf <<'EOF2'
#!/usr/sbin/nft -f
flush ruleset
table inet filtre {
  chain entree {
    type filter hook input priority filter; policy drop;
    iif lo accept
    ct state established,related accept
    ct state invalid drop
    meta l4proto { icmp, ipv6-icmp } accept
    tcp dport 22 accept
    ip saddr <RESEAU_LAB> tcp dport 80 accept          # Apache : k6 (gen01) et appels inter-équipes
    ip saddr <IP_OTEL_GW> tcp dport 9100 accept        # node_exporter, scrapé par Prometheus (otel-gw)
  }
}
EOF2
nft -c -f /etc/nftables.conf && systemctl enable --now nftables && nft -f /etc/nftables.conf && nft list ruleset | head -20
```

Sur **bd01**, remplace la ligne du port 80 par :

```text
    ip saddr { <IP_APP01>, <IP_FACT01>, <IP_RH01> } tcp dport { 5432, 3306 } accept   # bases : serveurs web seulement
```

Sur **gen01** : le port 22, et `9100` depuis otel-gw. Les collecteurs et les exporteurs écoutent en **127.0.0.1** seulement (OTLP, `8888`, `9117`, `9187`, `9104`) : rien à ouvrir pour eux.

---

## 5. Socle commun : otelcol-contrib sur chaque VM

À faire sur **bd01, app01, fact01, rh01** (et gen01 si tu veux son collecteur). node_exporter est déjà installé (§4.2, étape 2 de la section 5.0 du runbook LGTM) ; il écoute en `:9100` et c'est **Prometheus, sur otel-gw, qui le scrape** : le collecteur local ne le lit pas, pour ne pas dupliquer les séries `node_*`.

### 5.1 Installer le collecteur (comme le §6.1 du runbook LGTM)

```bash
# Sur la VM, en root. Le paquet démarre le service avec sa configuration d'exemple (qui ouvre 4317/4318) : on l'arrête aussitôt.
dpkg -i /var/tmp/lgtm-trafic/otelcol-contrib/otelcol-contrib_0.164.0_linux_amd64.deb
systemctl stop otelcol-contrib
usermod -aG adm,systemd-journal otelcol-contrib      # adm : /var/log/apache2, /var/log/postgresql, /var/log/mysql ; systemd-journal : récepteur journald
id otelcol-contrib
install -d -m 0755 /etc/otelcol-contrib/modeles
# limites mémoire identiques à celles de l'agent ELK (runbook LGTM §6.1)
mkdir -p /etc/systemd/system/otelcol-contrib.service.d
printf '[Service]\nMemoryHigh=288M\nMemoryMax=320M\nEnvironment=GOMEMLIMIT=256MiB\n' > /etc/systemd/system/otelcol-contrib.service.d/limits.conf
systemctl daemon-reload
```

### 5.2 Script de rendu : un modèle par type de VM

Les modèles utilisent la syntaxe `{{NOM}}` du runbook Grafana (§11.6.5). Le script remplit `{{EQUIPE}}`, `{{ENV}}` et `{{PASSERELLE}}`, **refuse** toute variable restante, **valide** avec `otelcol-contrib validate`, sauvegarde l'ancienne configuration, puis redémarre.

```bash
cat > /usr/local/sbin/rendre-collecteur <<'EOF2'
#!/bin/bash
# rendre-collecteur <web|bd|gen> <équipe> [env] - rend /etc/otelcol-contrib/config.yaml depuis /etc/otelcol-contrib/modeles/<type>.yaml
set -euo pipefail
TYPE=$1; EQUIPE=$2; ENVL=${3:-lab}
PASSERELLE=${PASSERELLE:-otel-gw.spd.lab:4317}
M=/etc/otelcol-contrib/modeles/$TYPE.yaml
[ -f "$M" ] || { echo "modèle absent : $M"; exit 1; }
[[ $EQUIPE =~ ^[a-z][a-z0-9]{1,14}$ ]] || { echo "identifiant d'équipe invalide : $EQUIPE"; exit 1; }
T=$(mktemp /etc/otelcol-contrib/.config.XXXXXX)
sed -e "s/{{EQUIPE}}/$EQUIPE/g" -e "s/{{ENV}}/$ENVL/g" -e "s/{{PASSERELLE}}/$PASSERELLE/g" "$M" > "$T"
if grep -q '{{' "$T"; then echo "variable non remplacée dans $M"; rm -f "$T"; exit 1; fi
otelcol-contrib validate --config="$T" || { rm -f "$T"; exit 1; }
[ -f /etc/otelcol-contrib/config.yaml ] && cp -a /etc/otelcol-contrib/config.yaml "/etc/otelcol-contrib/config.yaml.avant-$(date +%Y%m%d-%H%M%S)"
install -o root -g otelcol-contrib -m 0640 "$T" /etc/otelcol-contrib/config.yaml; rm -f "$T"
systemctl enable otelcol-contrib >/dev/null 2>&1; systemctl restart otelcol-contrib; sleep 3
systemctl is-active otelcol-contrib && journalctl -u otelcol-contrib -n 15 --no-pager
EOF2
chmod 0755 /usr/local/sbin/rendre-collecteur
```

### 5.3 Ce que font les modèles (à lire une fois)

- **Applications Kestrel** (VM web) : le récepteur `otlp` n'écoute qu'en `127.0.0.1:4317/4318`. Le processeur `resource_detection` pose `host.name` (nom court de la VM, **ce que lit otel-gw pour choisir le locataire**). Le processeur `transform/app` **écrase** `service.namespace` (= équipe), `deployment.environment`, `team` et `app`, et **copie** `team`, `app`, `env`, `vm` sur chaque point de métrique : ce sont alors de vraies étiquettes Prometheus dans Mimir.
- **Infrastructure** (Apache, PostgreSQL, MariaDB, journald) : `filelog` lit les journaux, `prometheus` scrape les exporteurs locaux, `transform/infra` ajoute les mêmes étiquettes. Les métriques gardent `job` = `apache`, `postgres`, `mariadb` (pas de `service.namespace`, sinon `job` deviendrait `app/apache`).
- **Sortie unique** : l'exportateur `otlp_grpc/otel-gw` (même nom que sur la VM ELK, runbook LGTM §6.1), sans TLS comme les autres agents du lab.
- `start_at: end` : au premier démarrage on ne rejoue pas les vieux journaux. Après un redémarrage du collecteur, les lignes écrites pendant l'arrêt sont perdues (pas de `file_storage` ici : choix de simplicité pour le lab).

---

## 6. bd01 : PostgreSQL, MariaDB et leurs exporteurs

Fais d'abord sur bd01 : réception du lot (§3.6), dépôt local (§3.4), node_exporter (§4.2) et socle (§5.1).

### 6.1 Installation et configuration des bases

```bash
# bd01, en root
RESEAU_LAB=192.0.2.0/24            # À ADAPTER : réseau du lab (<RESEAU_LAB>)
SQLNET='192.0.2.%'                 # À ADAPTER : même réseau au format MariaDB (<RESEAU_LAB_SQL>)

apt-lab install -y postgresql mariadb-server curl jq nftables
pg_lsclusters                      # attendu : 17 main ... online

# --- PostgreSQL ---
cat > /etc/postgresql/17/main/conf.d/lab.conf <<'EOF2'
listen_addresses = '*'
max_connections = 40
shared_buffers = 64MB
work_mem = 4MB
log_min_duration_statement = 250        # ms : toute requête plus lente est journalisée (requêtes lentes)
log_line_prefix = '%m [%p] %q%u@%d '
EOF2

# --- MariaDB ---
cat > /etc/mysql/mariadb.conf.d/99-lab.cnf <<'EOF2'
[mysqld]
bind-address = 0.0.0.0
max_connections = 40
innodb_buffer_pool_size = 64M
slow_query_log = 1
slow_query_log_file = /var/log/mysql/mariadb-slow.log
long_query_time = 0.25
EOF2
systemctl restart mariadb
ls -ld /var/log/mysql              # attendu : propriétaire mysql, groupe adm (le collecteur lit le journal lent par le groupe adm)
```

### 6.2 Bases, comptes et mots de passe (aucun secret affiché)

Les mots de passe sont **générés**, écrits dans `/root/lab-db/<appli>.pwd` (0600), appliqués aux bases par l'entrée standard (jamais en argument), puis copiés vers le serveur web concerné (§7.5).

```bash
# bd01, en root (reprend les variables du §6.1 : RESEAU_LAB, SQLNET)
umask 077; install -d -m 0700 /root/lab-db; cd /tmp
pwgen() { [ -s "/root/lab-db/$1.pwd" ] || openssl rand -base64 24 | tr -d '/+=\n' > "/root/lab-db/$1.pwd"; }

# --- PostgreSQL : portail, catalogue (équipe app), factures (équipe fact) ---
for app in portail catalogue factures; do
  pwgen $app
  sudo -u postgres psql -tAc "SELECT 1 FROM pg_roles WHERE rolname='${app}_app'" | grep -q 1 || sudo -u postgres psql -q -c "CREATE ROLE ${app}_app LOGIN"
  sudo -u postgres psql -tAc "SELECT 1 FROM pg_database WHERE datname='$app'" | grep -q 1 || sudo -u postgres psql -q -c "CREATE DATABASE $app OWNER ${app}_app"
  printf "ALTER ROLE %s_app PASSWORD '%s';\n" "$app" "$(cat /root/lab-db/$app.pwd)" | sudo -u postgres psql -q -v ON_ERROR_STOP=1
  sudo -u postgres psql -q -d "$app" -v ON_ERROR_STOP=1 <<SQL
CREATE TABLE IF NOT EXISTS produits (id serial PRIMARY KEY, nom text NOT NULL, prix numeric(10,2) NOT NULL);
INSERT INTO produits (nom, prix) SELECT 'produit-'||g, round(g*1.37,2) FROM generate_series(1,1000) g WHERE NOT EXISTS (SELECT 1 FROM produits);
ALTER TABLE produits OWNER TO ${app}_app;
SQL
  grep -q "^host  $app " /etc/postgresql/17/main/pg_hba.conf || printf 'host  %s  %s_app  %s  scram-sha-256\n' "$app" "$app" "$RESEAU_LAB" >> /etc/postgresql/17/main/pg_hba.conf
done
systemctl restart postgresql@17-main

# --- MariaDB : paiements (équipe fact), conges (équipe rh) ---
for app in paiements conges; do
  pwgen $app
  {
    printf "CREATE DATABASE IF NOT EXISTS %s;\n" "$app"
    printf "CREATE USER IF NOT EXISTS '%s_app'@'%s' IDENTIFIED BY '%s';\n" "$app" "$SQLNET" "$(cat /root/lab-db/$app.pwd)"
    printf "ALTER USER '%s_app'@'%s' IDENTIFIED BY '%s';\n" "$app" "$SQLNET" "$(cat /root/lab-db/$app.pwd)"
    printf "GRANT SELECT ON %s.* TO '%s_app'@'%s';\n" "$app" "$app" "$SQLNET"
    cat <<SQL
USE $app;
CREATE TABLE IF NOT EXISTS produits (id INT AUTO_INCREMENT PRIMARY KEY, nom VARCHAR(80) NOT NULL, prix DECIMAL(10,2) NOT NULL);
INSERT INTO produits (nom, prix) SELECT CONCAT('produit-', seq), ROUND(seq*1.37,2) FROM seq_1_to_1000 WHERE (SELECT COUNT(*) FROM produits) = 0;
SQL
  } | mariadb
done
ls -l /root/lab-db/                # attendu : 5 fichiers, -rw------- root root (le CONTENU ne s'affiche jamais)
```

> Si l'une de ces commandes SQL retourne une **erreur**, la requête fautive peut avoir été journalisée avec le mot de passe : supprime le fichier `/root/lab-db/<appli>.pwd` concerné, relance la boucle (il sera régénéré) et refais la copie du §7.5.

Contrôle (non secret) :

```bash
for app in portail catalogue factures; do echo -n "$app : "; sudo -u postgres psql -d $app -tAc "SELECT count(*) FROM produits"; done     # attendu : 1000 trois fois
for app in paiements conges; do echo -n "$app : "; mariadb -N -e "SELECT count(*) FROM $app.produits"; done                               # attendu : 1000 deux fois
```

### 6.3 Exporteurs : postgres_exporter et mysqld_exporter

- **postgres_exporter** : compte système et rôle SQL du même nom `postgres_exporter`, authentification **peer** par socket, rôle `pg_monitor` : **aucun mot de passe**.
- **mysqld_exporter** : compte MariaDB `mysqld_exporter` en TCP local avec un mot de passe **généré**, rangé dans un `my.cnf` 0600 lisible par son seul utilisateur.

```bash
# bd01, en root
cd /var/tmp/lgtm-trafic/exporters
tar xzf postgres_exporter-*.linux-amd64.tar.gz -C /var/tmp && install -m 0755 /var/tmp/postgres_exporter-*/postgres_exporter /usr/local/bin/ && rm -rf /var/tmp/postgres_exporter-*/
tar xzf mysqld_exporter-*.linux-amd64.tar.gz  -C /var/tmp && install -m 0755 /var/tmp/mysqld_exporter-*/mysqld_exporter  /usr/local/bin/ && rm -rf /var/tmp/mysqld_exporter-*/
for u in postgres_exporter mysqld_exporter; do id $u >/dev/null 2>&1 || useradd --system --no-create-home --shell /usr/sbin/nologin $u; done

# PostgreSQL : rôle de supervision (peer : l'utilisateur système et le rôle portent le même nom)
cd /tmp
sudo -u postgres psql -tAc "SELECT 1 FROM pg_roles WHERE rolname='postgres_exporter'" | grep -q 1 || sudo -u postgres psql -q -c "CREATE ROLE postgres_exporter LOGIN"
sudo -u postgres psql -q -c "GRANT pg_monitor TO postgres_exporter"

# MariaDB : compte de supervision, mot de passe généré et rangé dans le my.cnf (jamais affiché)
umask 077
install -d -o root -g mysqld_exporter -m 0750 /etc/mysqld_exporter
PW=$(openssl rand -base64 24 | tr -d '/+=\n')
printf '[client]\nuser=mysqld_exporter\npassword=%s\n' "$PW" > /etc/mysqld_exporter/my.cnf
printf "CREATE USER IF NOT EXISTS 'mysqld_exporter'@'127.0.0.1' IDENTIFIED BY '%s' WITH MAX_USER_CONNECTIONS 3;\nALTER USER 'mysqld_exporter'@'127.0.0.1' IDENTIFIED BY '%s' WITH MAX_USER_CONNECTIONS 3;\nGRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'mysqld_exporter'@'127.0.0.1';\n" "$PW" "$PW" | mariadb
unset PW
chown root:mysqld_exporter /etc/mysqld_exporter/my.cnf; chmod 0640 /etc/mysqld_exporter/my.cnf
umask 022

cat > /etc/systemd/system/postgres_exporter.service <<'EOF2'
# /etc/systemd/system/postgres_exporter.service - postgres_exporter 0.21.1
[Unit]
Description=Prometheus postgres_exporter
After=postgresql@17-main.service
Wants=postgresql@17-main.service

[Service]
User=postgres_exporter
Group=postgres_exporter
Environment="DATA_SOURCE_NAME=postgresql://postgres_exporter@/postgres?host=/var/run/postgresql&sslmode=disable"
ExecStart=/usr/local/bin/postgres_exporter --web.listen-address=127.0.0.1:9187
Restart=on-failure
MemoryMax=64M
NoNewPrivileges=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target
EOF2
cat > /etc/systemd/system/mysqld_exporter.service <<'EOF2'
# /etc/systemd/system/mysqld_exporter.service - mysqld_exporter 0.21.0
[Unit]
Description=Prometheus mysqld_exporter (MariaDB)
After=mariadb.service
Wants=mariadb.service

[Service]
User=mysqld_exporter
Group=mysqld_exporter
ExecStart=/usr/local/bin/mysqld_exporter --config.my-cnf=/etc/mysqld_exporter/my.cnf --mysqld.address=127.0.0.1:3306 --web.listen-address=127.0.0.1:9104
Restart=on-failure
MemoryMax=64M
NoNewPrivileges=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target
EOF2
systemctl daemon-reload && systemctl enable --now postgres_exporter mysqld_exporter
sleep 3
curl -s http://127.0.0.1:9187/metrics | grep -m1 '^pg_up'        # attendu : pg_up 1
curl -s http://127.0.0.1:9104/metrics | grep -m1 '^mysql_up'     # attendu : mysql_up 1
```

> **Non testé sur MariaDB** : postgres_exporter 0.21.1 a été essayé contre PostgreSQL 17.12 (flags, `DATA_SOURCE_NAME` par socket, `pg_up`, `pg_stat_database_*`). mysqld_exporter 0.21.0 n'a été essayé que pour ses options (`--help`). Si `mysql_up` vaut `0` : `journalctl -u mysqld_exporter -n 20` ; le plus souvent le compte ou l'hôte `127.0.0.1` (et non `localhost`) du `CREATE USER`.

### 6.4 Collecteur de bd01

Le modèle ci-dessous lit les journaux PostgreSQL (`/var/log/postgresql/postgresql-*-main.log`, avec regroupement des requêtes sur plusieurs lignes) et MariaDB (journal lent), scrape les deux exporteurs, et envoie le tout à otel-gw. Les noms d'unités du récepteur `journald` (`postgresql@17-main`, `mariadb`…) sont à vérifier avec `systemctl list-units --type=service`, comme sur la VM ELK.

```bash
cat > /etc/otelcol-contrib/modeles/bd.yaml <<'EOF2'
# /etc/otelcol-contrib/config.yaml (VM bd01) - otelcol-contrib 0.164.0
# Rôle : agent de la VM de bases de données. Journaux PostgreSQL / MariaDB (dont requêtes lentes),
# scrape de postgres_exporter (127.0.0.1:9187) et mysqld_exporter (127.0.0.1:9104), envoi OTLP à otel-gw.
# Variables remplacées par sed (§5.3) : {{EQUIPE}} {{ENV}} {{PASSERELLE}}
receivers:
  filelog/postgres:
    include: ["/var/log/postgresql/postgresql-*-main.log"]
    start_at: end
    resource:
      service.name: postgresql
    # une requête lente peut tenir sur plusieurs lignes : on regroupe d'après l'horodatage de début
    multiline:
      line_start_pattern: '^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}'

  filelog/mariadb:
    include: ["/var/log/mysql/mariadb-slow.log"]
    start_at: end
    resource:
      service.name: mariadb
    # une entrée du journal lent commence par « # Time: »
    multiline:
      line_start_pattern: '^# Time:'

  journald:
    directory: /var/log/journal        # vérifier : ls /var/log/journal (sinon /run/log/journal)
    units: ["postgresql@17-main", mariadb, postgres_exporter, mysqld_exporter, node_exporter, otelcol-contrib]
    priority: info

  prometheus/infra:
    config:
      scrape_configs:
        - job_name: postgres
          scrape_interval: 30s
          static_configs:
            - targets: ["127.0.0.1:9187"]
        - job_name: mariadb
          scrape_interval: 30s
          static_configs:
            - targets: ["127.0.0.1:9104"]

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 200
    spike_limit_mib: 40
  batch: {}

  resource_detection:
    detectors: [system]
    system:
      hostname_sources: [os]
    override: true

  resource/journal:
    attributes:
      - key: service.name
        value: journald
        action: upsert

  transform/infra:
    error_mode: ignore
    log_statements:
      - context: resource
        statements:
          - set(attributes["service.namespace"], "{{EQUIPE}}")
          - set(attributes["deployment.environment"], "{{ENV}}")
          - set(attributes["deployment.environment.name"], "{{ENV}}")
          - set(attributes["team"], "{{EQUIPE}}")
          - set(attributes["app"], attributes["service.name"])
    metric_statements:
      - context: datapoint
        statements:
          - set(attributes["team"], "{{EQUIPE}}")
          - set(attributes["env"], "{{ENV}}")
          - set(attributes["vm"], resource.attributes["host.name"])

exporters:
  otlp_grpc/otel-gw:
    endpoint: "{{PASSERELLE}}"
    tls:
      insecure: true

service:
  telemetry:
    metrics:
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 8888
  pipelines:
    metrics/infra:
      receivers: [prometheus/infra]
      processors: [memory_limiter, resource_detection, transform/infra, batch]
      exporters: [otlp_grpc/otel-gw]
    logs/bd:
      receivers: [filelog/postgres, filelog/mariadb]
      processors: [memory_limiter, resource_detection, transform/infra, batch]
      exporters: [otlp_grpc/otel-gw]
    logs/journal:
      receivers: [journald]
      processors: [memory_limiter, resource/journal, resource_detection, transform/infra, batch]
      exporters: [otlp_grpc/otel-gw]
EOF2
rendre-collecteur bd bd lab
```

Attendu : `active` puis des lignes de journal sans `error` (une ligne « connection refused » vers `:9104` au tout début est possible si mysqld_exporter n'est pas encore prêt). Le fichier a été validé (`otelcol-contrib validate`) avec les variables rendues et essayé en vrai contre PostgreSQL 17.12 et postgres_exporter ; la partie MariaDB (journal lent, `:9104`) n'a jamais tourné.

### 6.5 Tester les journaux de requêtes lentes

```bash
# bd01, en root
cd /tmp
sudo -u postgres psql -qc "SELECT pg_sleep(0.4)" >/dev/null
tail -n 3 /var/log/postgresql/postgresql-17-main.log | cut -c1-160      # attendu : une ligne « LOG:  duration: 40x ms  statement: SELECT pg_sleep(0.4) »
mariadb -N -e "SELECT SLEEP(0.4)" >/dev/null
tail -n 8 /var/log/mysql/mariadb-slow.log                               # attendu : une entrée « # Time: » ... « SELECT SLEEP(0.4); »
```

---

## 7. app01, fact01, rh01 : Apache, Kestrel et collecteur

Fais d'abord sur chaque VM web : réception du lot (§3.6), dépôt local (§3.4), node_exporter (§4.2), socle (§5.1), pare-feu (§4.5).

### 7.1 Apache en proxy inverse (testé : configuration et journaux sur Apache 2.4.71)

```bash
# VM web, en root
apt-lab install -y apache2 curl jq nftables
a2enmod proxy proxy_http headers status
a2dissite 000-default

# Format de journal « lab » : durée en microsecondes (%D) et en-tête traceparent (corrélation avec les traces)
cat > /etc/apache2/conf-available/lab-log.conf <<'EOF2'
LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\" %D \"%{traceparent}i\"" lab
EOF2
a2enconf lab-log

cat > /etc/apache2/sites-available/lab-equipe.conf <<'EOF2'
<VirtualHost *:80>
    ServerName ${LAB_HOTE}
    ErrorLog  ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/lab-access.log lab
    ProxyPreserveHost On
    ProxyTimeout 30
    RequestHeader set X-Forwarded-Proto "http"
    Include /etc/apache2/lab/applis.conf
</VirtualHost>
EOF2
a2ensite lab-equipe
mkdir -p /etc/apache2/lab
```

Remplace `${LAB_HOTE}` par le nom de la VM (`app01.spd.lab`, `fact01.spd.lab` ou `rh01.spd.lab`) : `sed -i 's/${LAB_HOTE}/app01.spd.lab/' /etc/apache2/sites-available/lab-equipe.conf`. Puis, **selon la VM** (`retry=0` : après une panne d'une appli, Apache réessaie aussitôt au lieu d'attendre 60 s) :

```bash
# --- app01 ---
cat > /etc/apache2/lab/applis.conf <<'EOF2'
ProxyPass        "/portail/"   "http://127.0.0.1:5101/" retry=0
ProxyPassReverse "/portail/"   "http://127.0.0.1:5101/"
ProxyPass        "/catalogue/" "http://127.0.0.1:5102/" retry=0
ProxyPassReverse "/catalogue/" "http://127.0.0.1:5102/"
EOF2
# --- fact01 (remplace le contenu ci-dessus) ---
#   /factures/ -> 5201 ; /paiements/ -> 5202
# --- rh01 ---
#   /conges/ -> 5301
apache2ctl configtest && systemctl reload apache2
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1/introuvable          # attendu : 404 (rendu par Apache)
curl -s http://127.0.0.1/server-status?auto | grep -m1 ServerVersion           # attendu : ServerVersion: Apache/2.4.xx (Debian)
```

### 7.2 apache_exporter

```bash
# VM web, en root
cd /var/tmp/lgtm-trafic/exporters
tar xzf apache_exporter-*.linux-amd64.tar.gz -C /var/tmp && install -m 0755 /var/tmp/apache_exporter-*/apache_exporter /usr/local/bin/ && rm -rf /var/tmp/apache_exporter-*/
id apache_exporter >/dev/null 2>&1 || useradd --system --no-create-home --shell /usr/sbin/nologin apache_exporter
cat > /etc/systemd/system/apache_exporter.service <<'EOF2'
# /etc/systemd/system/apache_exporter.service - apache_exporter 1.1.3
[Unit]
Description=Prometheus apache_exporter
After=apache2.service

[Service]
User=apache_exporter
Group=apache_exporter
ExecStart=/usr/local/bin/apache_exporter --scrape_uri=http://127.0.0.1/server-status?auto --web.listen-address=127.0.0.1:9117
Restart=on-failure
MemoryMax=64M
NoNewPrivileges=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target
EOF2
systemctl daemon-reload && systemctl enable --now apache_exporter
sleep 2; curl -s http://127.0.0.1:9117/metrics | grep -m1 '^apache_up'         # attendu : apache_up 1
```

### 7.3 L'application d'exemple (« LabApi ») : code, publication, copie

**Une seule base de code**, déployée cinq fois avec des variables d'environnement différentes (nom, port, base, pair appelé). Points d'accès (via Apache : `http://<serveur>/<appli>/…`) :

| Chemin | Effet | Ce que tu observes |
|---|---|---|
| `/health` | sonde (exclue des traces) | rien |
| `/api/produits`, `/api/produits/{id}` | lecture SQL rapide (`id` inexistant : 404) | trace `GET` + span `db select` ; journal `liste produits` |
| `/api/lent?ms=500` | latence applicative | span `traitement-lent`, journal `LATENCE_SIMULEE` |
| `/api/bd-lente?s=0.8` | requête SQL lente (`pg_sleep` / `SLEEP`) | span `db sleep` long, **ligne dans le journal lent de la base** |
| `/api/erreur?taux=0.3` | 500 aléatoires | statut 500, journal `ERREUR_SIMULEE` |
| `/api/exception` | exception non gérée → 500 | span en erreur, journal `ERREUR_EXCEPTION` avec la pile |
| `/api/chaine` | appelle `PEER_URL` + `/api/produits` | trace distribuée (inter-équipes pour factures et conges) |

Le code a été **compilé et exécuté** (SDK 10.0.405) contre PostgreSQL 17.12, avec un collecteur 0.164.0 : traces (spans serveur, `db …`, exceptions), métriques (`http.server.request.duration`, runtime .NET, `lab_produits_lus`) et journaux (corps formaté, `exception.*`) sont bien sortis, avec les étiquettes du §2.3. La branche MariaDB (`MySqlConnector`) compile mais **n'a pas été exécutée**.

Sur le **poste Windows** (SDK .NET 10 installé, accès Internet pour NuGet) :

```powershell
# Poste Windows, PowerShell - le modèle web du SDK choisit lui-même la bonne version cible
dotnet --version
dotnet new web -n LabApi -o LabApi
cd LabApi
foreach ($p in 'OpenTelemetry.Extensions.Hosting','OpenTelemetry.Exporter.OpenTelemetryProtocol','OpenTelemetry.Instrumentation.AspNetCore','OpenTelemetry.Instrumentation.Http','OpenTelemetry.Instrumentation.Runtime','Npgsql','MySqlConnector') { dotnet add package $p }
# Remplace le contenu de Program.cs par le code ci-dessous (Set-Content ou éditeur), puis :
dotnet publish -c Release -p:UseAppHost=false -o ..\publish\LabApi
dotnet list package | Set-Content ..\versions-paquets.txt          # trace des versions réellement utilisées
tar -czf ..\LabApi.tgz -C ..\publish LabApi
Get-FileHash ..\LabApi.tgz -Algorithm SHA256
```

Compilé ici avec : OpenTelemetry `Extensions.Hosting` et `Exporter.OpenTelemetryProtocol` 1.22.0, `Instrumentation.*` 1.21.0, Npgsql 11.0.0, MySqlConnector 3.0.0. Si le compilateur rejette un appel (`WithLogging`, `UseOtlpExporter`), compare avec `versions-paquets.txt` : ces deux méthodes demandent OpenTelemetry 1.9 ou plus.

```csharp
// Program.cs - LabApi : API minimale qui fabrique du trafic observable (latence, erreurs, exceptions, BD lente)
// Une seule base de code : chaque instance est paramétrée par son fichier d'environnement (/etc/lab-api/<app>.env).
using System.Data.Common;
using System.Diagnostics;
using System.Diagnostics.Metrics;
using Microsoft.AspNetCore.Diagnostics;
using MySqlConnector;
using Npgsql;
using OpenTelemetry;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);
var cfg = builder.Configuration;

var appName = cfg["OTEL_SERVICE_NAME"] ?? "lab-api";
var dbKind  = (cfg["DB_KIND"] ?? "pg").ToLowerInvariant();          // pg | mariadb
var dbName  = cfg["DB_NAME"] ?? "";
var peerUrl = cfg["PEER_URL"] ?? "";                                  // appli appelée par /api/chaine

// ---- OpenTelemetry : traces, métriques, journaux -> OTLP http/protobuf vers le collecteur local (127.0.0.1:4318) ----
// L'endpoint, le protocole et les attributs de ressource viennent de l'environnement :
//   OTEL_EXPORTER_OTLP_ENDPOINT, OTEL_EXPORTER_OTLP_PROTOCOL, OTEL_RESOURCE_ATTRIBUTES, OTEL_SERVICE_NAME
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService(serviceName: appName, serviceVersion: "1.0.0"))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation(o =>
        {
            o.RecordException = true;
            o.Filter = ctx => ctx.Request.Path != "/health";      // pas de bruit pour la sonde de santé
        })
        .AddHttpClientInstrumentation()
        .AddSource(Telemetry.SourceName))
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddMeter(Telemetry.SourceName))
    .WithLogging(configureBuilder: null, configureOptions: o =>
    {
        o.IncludeFormattedMessage = true;                          // corps du journal = message avec les valeurs
        o.IncludeScopes = false;
    })
    .UseOtlpExporter();

builder.Services.AddHttpClient();

DbDataSource ds = dbKind == "mariadb"
    ? new MySqlDataSource(
        $"Server={cfg["DB_HOST"]};Port={cfg["DB_PORT"] ?? "3306"};Database={dbName};User ID={cfg["DB_USER"]};Password={cfg["DB_PASSWORD"]};" +
        "Maximum Pool Size=8;Connection Timeout=5;Default Command Timeout=30")
    : NpgsqlDataSource.Create(
        $"Host={cfg["DB_HOST"]};Port={cfg["DB_PORT"] ?? "5432"};Database={dbName};Username={cfg["DB_USER"]};Password={cfg["DB_PASSWORD"]};" +
        "Maximum Pool Size=8;Timeout=5;Command Timeout=30");

var app = builder.Build();
var rnd = Random.Shared;

// Toute exception non gérée : journal d'erreur (avec l'exception) + 500 JSON
app.UseExceptionHandler(h => h.Run(async ctx =>
{
    var ex = ctx.Features.Get<IExceptionHandlerFeature>()?.Error;
    var log = ctx.RequestServices.GetRequiredService<ILoggerFactory>().CreateLogger("LabApi");
    log.LogError(ex, "ERREUR_EXCEPTION route={Route} message={Message}", ctx.Request.Path.Value, ex?.Message);
    Activity.Current?.SetStatus(ActivityStatusCode.Error, ex?.Message);
    ctx.Response.StatusCode = StatusCodes.Status500InternalServerError;
    await ctx.Response.WriteAsJsonAsync(new { erreur = "erreur interne", app = appName });
}));

// Requête SQL avec son span « db <opération> » (même code pour PostgreSQL et MariaDB)
async Task<List<Dictionary<string, object?>>> Requete(string operation, string sql, params (string Nom, object Valeur)[] ps)
{
    using var act = Telemetry.Source.StartActivity("db " + operation, ActivityKind.Client);
    act?.SetTag("db.system", dbKind == "mariadb" ? "mariadb" : "postgresql");
    act?.SetTag("db.name", dbName);
    act?.SetTag("db.operation", operation);
    act?.SetTag("db.statement", sql);                              // SQL paramétré : aucune valeur dedans
    var lignes = new List<Dictionary<string, object?>>();
    try
    {
        await using var cmd = ds.CreateCommand(sql);
        foreach (var (nom, valeur) in ps)
        {
            var p = cmd.CreateParameter();
            p.ParameterName = nom;
            p.Value = valeur;
            cmd.Parameters.Add(p);
        }
        await using var rd = await cmd.ExecuteReaderAsync();
        while (await rd.ReadAsync())
        {
            var l = new Dictionary<string, object?>();
            for (var i = 0; i < rd.FieldCount; i++) l[rd.GetName(i)] = rd.IsDBNull(i) ? null : rd.GetValue(i);
            lignes.Add(l);
        }
        act?.SetTag("db.rows", lignes.Count);
        return lignes;
    }
    catch (Exception e)
    {
        act?.SetStatus(ActivityStatusCode.Error, e.Message);
        act?.AddEvent(new ActivityEvent("exception", tags: new ActivityTagsCollection
        {
            ["exception.type"] = e.GetType().FullName,
            ["exception.message"] = e.Message
        }));
        throw;
    }
}

app.MapGet("/health", () => Results.Ok(new { ok = true, app = appName }));

// Lecture rapide : 20 lignes à un décalage aléatoire
app.MapGet("/api/produits", async (ILogger<Program> log) =>
{
    var rows = await Requete("select", "SELECT id, nom, prix FROM produits ORDER BY id LIMIT 20 OFFSET @o", ("@o", rnd.Next(0, 980)));
    Telemetry.Lectures.Add(rows.Count, new KeyValuePair<string, object?>("app", appName));
    log.LogInformation("liste produits n={N} app={App}", rows.Count, appName);
    return Results.Ok(rows);
});

app.MapGet("/api/produits/{id:int}", async (int id, ILogger<Program> log) =>
{
    var rows = await Requete("select", "SELECT id, nom, prix FROM produits WHERE id = @id", ("@id", id));
    if (rows.Count == 0)
    {
        log.LogWarning("PRODUIT_ABSENT id={Id}", id);
        return Results.NotFound(new { erreur = "produit absent", id });
    }
    return Results.Ok(rows[0]);
});

// Latence artificielle côté application
app.MapGet("/api/lent", async (int? ms, ILogger<Program> log) =>
{
    var d = Math.Clamp(ms ?? rnd.Next(200, 900), 0, 10000);
    using var act = Telemetry.Source.StartActivity("traitement-lent");
    act?.SetTag("lab.delai_ms", d);
    await Task.Delay(d);
    log.LogWarning("LATENCE_SIMULEE delai_ms={Delai}", d);
    return Results.Ok(new { delai_ms = d });
});

// Requête SQL lente (pg_sleep / SLEEP) : doit apparaître dans le journal des requêtes lentes de la base
app.MapGet("/api/bd-lente", async (double? s, ILogger<Program> log) =>
{
    var sec = Math.Clamp(s ?? 0.5, 0, 10);
    var sql = dbKind == "mariadb" ? "SELECT SLEEP(@s) AS dormi" : "SELECT pg_sleep(@s)::text AS dormi";
    await Requete("sleep", sql, ("@s", sec));
    log.LogWarning("BD_LENTE duree_s={Duree}", sec);
    return Results.Ok(new { duree_s = sec });
});

// 500 aléatoire : ?taux=0.3 => 30 % de réponses 500
app.MapGet("/api/erreur", (double? taux, ILogger<Program> log) =>
{
    var t = Math.Clamp(taux ?? 0.3, 0, 1);
    if (rnd.NextDouble() < t)
    {
        log.LogError("ERREUR_SIMULEE taux={Taux}", t);
        return Results.Problem(detail: "erreur simulée", statusCode: 500);
    }
    return Results.Ok(new { ok = true, taux = t });
});

// Exception non gérée -> UseExceptionHandler -> 500
app.MapGet("/api/exception", () =>
{
    Declencher();
    return Results.Ok();
});

// Appel d'une autre appli (PEER_URL) : trace distribuée, éventuellement entre deux équipes
app.MapGet("/api/chaine", async (IHttpClientFactory f, ILogger<Program> log) =>
{
    if (string.IsNullOrEmpty(peerUrl)) return Results.NotFound(new { erreur = "PEER_URL non défini" });
    var c = f.CreateClient();
    c.Timeout = TimeSpan.FromSeconds(10);
    var r = await c.GetAsync(peerUrl + "/api/produits");
    log.LogInformation("CHAINE pair={Pair} statut={Statut}", peerUrl, (int)r.StatusCode);
    return Results.Ok(new { pair = peerUrl, statut = (int)r.StatusCode });
});

app.Run();

static void Declencher() => throw new InvalidOperationException("EXCEPTION_SIMULEE : opération métier impossible");

static class Telemetry
{
    public const string SourceName = "Lab.Api";
    public static readonly ActivitySource Source = new(SourceName);
    static readonly Meter Meter = new(SourceName);
    public static readonly Counter<long> Lectures = Meter.CreateCounter<long>("lab_produits_lus", "{ligne}", "Lignes lues par /api/produits");
}
```

La publication « portable » (`UseAppHost=false`, sans `-r`) produit des DLL qui tournent avec le runtime ASP.NET Core installé au §7.4, sans paquet supplémentaire à télécharger pour Linux. **Variante autonome** (sans runtime sur les VM) : `dotnet publish -c Release -r linux-x64 --self-contained true`, environ 70 à 100 Mo par déploiement ; le runtime du §7.4 devient inutile et l'unité du §7.4 lance alors `/opt/lab-api/LabApi` au lieu de `dotnet LabApi.dll` (non testé).

Ajoute `LabApi.tgz` à `C:\lgtm-trafic` (avant le §3.5).

### 7.4 Runtime .NET, unité systemd, une instance par application

```bash
# VM web, en root
# 1) Runtime ASP.NET Core hors ligne (archive vérifiée au §3.5)
mkdir -p /opt/dotnet && tar -xzf /var/tmp/lgtm-trafic/dotnet/aspnetcore-runtime-*-linux-x64.tar.gz -C /opt/dotnet
/opt/dotnet/dotnet --list-runtimes             # attendu : Microsoft.AspNetCore.App 10.0.x et Microsoft.NETCore.App 10.0.x

# 2) Application
id labapi >/dev/null 2>&1 || useradd --system --no-create-home --shell /usr/sbin/nologin labapi
mkdir -p /opt/lab-api && tar -xzf /var/tmp/lgtm-trafic/LabApi.tgz -C /opt/lab-api --strip-components=1
ls /opt/lab-api/LabApi.dll

# 3) Unité modèle : une instance par application (lab-api@portail, lab-api@catalogue…)
cat > /etc/systemd/system/lab-api@.service <<'EOF2'
# /etc/systemd/system/lab-api@.service - application Kestrel « %i »
[Unit]
Description=LabApi (Kestrel) %i
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=labapi
Group=labapi
WorkingDirectory=/opt/lab-api
EnvironmentFile=/etc/lab-api/%i.env
ExecStart=/opt/dotnet/dotnet /opt/lab-api/LabApi.dll
Restart=on-failure
RestartSec=3
MemoryHigh=160M
MemoryMax=192M
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF2
systemctl daemon-reload
```

### 7.5 Fichier d'environnement de chaque application (le mot de passe vient de bd01)

D'abord, sur **bd01**, copie le mot de passe de chaque application vers le serveur web concerné (`scp` demande le mot de passe SSH lui-même ; rien n'est passé en argument) :

```bash
# bd01, en root
scp /root/lab-db/portail.pwd /root/lab-db/catalogue.pwd admin@app01.spd.lab:/var/tmp/
scp /root/lab-db/factures.pwd /root/lab-db/paiements.pwd admin@fact01.spd.lab:/var/tmp/
scp /root/lab-db/conges.pwd admin@rh01.spd.lab:/var/tmp/
```

Puis, sur chaque VM web, le script lit le mot de passe dans `/var/tmp/<appli>.pwd`, écrit `/etc/lab-api/<appli>.env` en **0600** et **efface** le fichier temporaire :

```bash
cat > /usr/local/sbin/creer-app <<'EOF2'
#!/bin/bash
# creer-app <appli> <port> <pg|mariadb> <équipe> [url_pair] - écrit /etc/lab-api/<appli>.env (0600)
# La base porte le nom de l'appli, le rôle SQL s'appelle <appli>_app. Le mot de passe est lu dans /var/tmp/<appli>.pwd, puis détruit.
set -euo pipefail
APP=$1; PORT=$2; KIND=$3; TEAM=$4; PEER=${5:-}
PWF=/var/tmp/$APP.pwd
[ -s "$PWF" ] || { echo "manque $PWF (à copier depuis bd01, §7.5)"; exit 1; }
install -d -m 0755 /etc/lab-api
umask 077
{
  printf 'ASPNETCORE_URLS=http://127.0.0.1:%s\n' "$PORT"
  printf 'OTEL_SERVICE_NAME=%s\n' "$APP"
  printf 'OTEL_RESOURCE_ATTRIBUTES=service.namespace=%s,deployment.environment=lab,team=%s,app=%s\n' "$TEAM" "$TEAM" "$APP"
  printf 'OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318\nOTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf\nOTEL_METRIC_EXPORT_INTERVAL=15000\n'
  printf 'DB_KIND=%s\nDB_HOST=bd01.spd.lab\nDB_NAME=%s\nDB_USER=%s_app\n' "$KIND" "$APP" "$APP"
  printf 'DB_PASSWORD=%s\n' "$(cat "$PWF")"
  printf 'PEER_URL=%s\n' "$PEER"
  printf 'DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1\nDOTNET_GCHeapHardLimit=0x6400000\n'
} > "/etc/lab-api/$APP.env"
chown root:root "/etc/lab-api/$APP.env"; chmod 0600 "/etc/lab-api/$APP.env"
shred -u "$PWF"
echo "OK /etc/lab-api/$APP.env (0600)"
EOF2
chmod 0755 /usr/local/sbin/creer-app
```

Une commande **par application**, sur la VM qui l'héberge (`PEER_URL` : voir le tableau du §2.2) :

```bash
# app01
creer-app portail   5101 pg app  http://127.0.0.1/catalogue
creer-app catalogue 5102 pg app  http://127.0.0.1/portail
# fact01
creer-app factures  5201 pg      fact http://app01.spd.lab/catalogue
creer-app paiements 5202 mariadb fact http://127.0.0.1/factures
# rh01
creer-app conges    5301 mariadb rh   http://fact01.spd.lab/paiements
```

Démarrage et contrôle :

```bash
# app01 : portail et catalogue ; fact01 : factures et paiements ; rh01 : conges
systemctl enable --now lab-api@portail lab-api@catalogue          # adapte la liste à la VM
sleep 5
systemctl is-active lab-api@portail lab-api@catalogue              # attendu : active, active
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:5101/health                 # attendu : 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1/portail/api/produits        # attendu : 200 (Apache -> Kestrel -> PostgreSQL)
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1/portail/api/erreur?taux=1   # attendu : 500
```

Si `api/produits` répond 500 : `journalctl -u lab-api@portail -n 30 --no-pager` (la cause est presque toujours le mot de passe, `pg_hba` ou le pare-feu de bd01).

### 7.6 Collecteur de la VM web

```bash
# VM web, en root. L'identifiant d'équipe : app sur app01, fact sur fact01, rh sur rh01.
cat > /etc/otelcol-contrib/modeles/web.yaml <<'EOF2'
# /etc/otelcol-contrib/config.yaml (VM web : app01, fact01, rh01) - otelcol-contrib 0.164.0
# Rôle : agent de la VM. Reçoit l'OTLP des applications Kestrel (127.0.0.1), lit les journaux Apache,
# scrape apache_exporter (127.0.0.1:9117), puis envoie TOUT en OTLP à otel-gw, qui décide du locataire d'après host.name.
# Variables remplacées par sed (§5.3) : {{EQUIPE}} {{ENV}} {{PASSERELLE}}
# node_exporter (:9100) n'est PAS lu ici : c'est Prometheus, sur otel-gw, qui le scrape (généré par lgtm-equipes).
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: "127.0.0.1:4317"
      http:
        endpoint: "127.0.0.1:4318"

  filelog/apache:
    include:
      - /var/log/apache2/lab-access.log
      - /var/log/apache2/error.log
    start_at: end
    resource:
      service.name: httpd

  journald:
    directory: /var/log/journal        # vérifier : ls /var/log/journal (sinon /run/log/journal)
    units: [apache2, apache_exporter, node_exporter, otelcol-contrib]
    priority: info

  prometheus/infra:
    config:
      scrape_configs:
        - job_name: apache
          scrape_interval: 30s
          static_configs:
            - targets: ["127.0.0.1:9117"]

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 200
    spike_limit_mib: 40
  batch: {}

  # host.name = nom court de la VM : c'est LUI qui décide du locataire sur otel-gw
  resource_detection:
    detectors: [system]
    system:
      hostname_sources: [os]
    override: true

  resource/journal:
    attributes:
      - key: service.name
        value: journald
        action: upsert

  # Applications Kestrel : étiquettes imposées par l'agent (resource ET points de métriques)
  transform/app:
    error_mode: ignore
    trace_statements:
      - context: resource
        statements:
          - set(attributes["service.namespace"], "{{EQUIPE}}")
          - set(attributes["deployment.environment"], "{{ENV}}")
          - set(attributes["deployment.environment.name"], "{{ENV}}")
          - set(attributes["team"], "{{EQUIPE}}")
          - set(attributes["app"], attributes["service.name"])
    log_statements:
      - context: resource
        statements:
          - set(attributes["service.namespace"], "{{EQUIPE}}")
          - set(attributes["deployment.environment"], "{{ENV}}")
          - set(attributes["deployment.environment.name"], "{{ENV}}")
          - set(attributes["team"], "{{EQUIPE}}")
          - set(attributes["app"], attributes["service.name"])
    metric_statements:
      - context: resource
        statements:
          - set(attributes["service.namespace"], "{{EQUIPE}}")
          - set(attributes["deployment.environment"], "{{ENV}}")
          - set(attributes["deployment.environment.name"], "{{ENV}}")
          - set(attributes["team"], "{{EQUIPE}}")
          - set(attributes["app"], attributes["service.name"])
      - context: datapoint
        statements:
          - set(attributes["team"], "{{EQUIPE}}")
          - set(attributes["env"], "{{ENV}}")
          - set(attributes["app"], resource.attributes["service.name"])
          - set(attributes["vm"], resource.attributes["host.name"])

  # Infra (Apache, journaux) : les métriques gardent job = apache (pas de service.namespace)
  transform/infra:
    error_mode: ignore
    log_statements:
      - context: resource
        statements:
          - set(attributes["service.namespace"], "{{EQUIPE}}")
          - set(attributes["deployment.environment"], "{{ENV}}")
          - set(attributes["deployment.environment.name"], "{{ENV}}")
          - set(attributes["team"], "{{EQUIPE}}")
          - set(attributes["app"], attributes["service.name"])
    metric_statements:
      - context: datapoint
        statements:
          - set(attributes["team"], "{{EQUIPE}}")
          - set(attributes["env"], "{{ENV}}")
          - set(attributes["vm"], resource.attributes["host.name"])

exporters:
  otlp_grpc/otel-gw:
    endpoint: "{{PASSERELLE}}"
    tls:
      insecure: true                   # lab : réseau Hyper-V interne, comme les agents ELK et DC (§6 du runbook LGTM)

service:
  telemetry:
    metrics:
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 8888
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource_detection, transform/app, batch]
      exporters: [otlp_grpc/otel-gw]
    metrics/app:
      receivers: [otlp]
      processors: [memory_limiter, resource_detection, transform/app, batch]
      exporters: [otlp_grpc/otel-gw]
    logs/app:
      receivers: [otlp]
      processors: [memory_limiter, resource_detection, transform/app, batch]
      exporters: [otlp_grpc/otel-gw]
    metrics/infra:
      receivers: [prometheus/infra]
      processors: [memory_limiter, resource_detection, transform/infra, batch]
      exporters: [otlp_grpc/otel-gw]
    logs/apache:
      receivers: [filelog/apache]
      processors: [memory_limiter, resource_detection, transform/infra, batch]
      exporters: [otlp_grpc/otel-gw]
    logs/journal:
      receivers: [journald]
      processors: [memory_limiter, resource/journal, resource_detection, transform/infra, batch]
      exporters: [otlp_grpc/otel-gw]
EOF2
rendre-collecteur web app lab        # app01 ; fact01 : « web fact lab » ; rh01 : « web rh lab »
```

Le modèle a été **validé** et **essayé en vrai** (applications → collecteur 0.164.0 → exportateur `debug`, journaux Apache et PostgreSQL, apache_exporter, postgres_exporter, k6 contre Apache) sur la machine de rédaction ; la liaison avec **ton** otel-gw n'a pas été essayée. Attendu : `active` et aucune erreur `otlp` dans les 15 dernières lignes ; sinon `journalctl -u otelcol-contrib -n 30` (une erreur « connection refused » ou « context deadline » vers `otel-gw.spd.lab:4317` = DNS, pare-feu d'otel-gw, ou équipe pas encore déclarée au §4.4).

---

## 8. gen01 : le générateur de trafic (k6)

k6 est un binaire Go unique, sans module à télécharger : le script `trafic.js` n'importe que `k6/http` et `k6`. Il ne contient **aucun secret** et ne parle qu'à Apache (port 80) des trois VM web, avec un en-tête W3C `traceparent` aléatoire (Apache le journalise ; les applications continuent la trace).

### 8.1 Installation

```bash
# gen01, en root (après le §3.6, node_exporter et le pare-feu du §4.5)
tar xzf /var/tmp/lgtm-trafic/k6/k6-v*-linux-amd64.tar.gz -C /var/tmp
install -m 0755 /var/tmp/k6-v*-linux-amd64/k6 /usr/local/bin/k6 && rm -rf /var/tmp/k6-v*-linux-amd64
k6 version
id labtrafic >/dev/null 2>&1 || useradd --system --no-create-home --shell /usr/sbin/nologin labtrafic
install -d -m 0755 /opt/lab-trafic /etc/lab-trafic
```

### 8.2 Script `trafic.js` (testé avec k6 2.4.0 contre Apache 2.4.71 et l'application d'exemple)

```bash
cat > /opt/lab-trafic/trafic.js <<'EOF2'
// /opt/lab-trafic/trafic.js - générateur de trafic k6 (binaire hors ligne, aucun module externe, aucun secret)
// Paramètres (variables d'environnement) : PROFIL, RATE (req/s PAR application), DUREE, EQUIPES, TAUX, CIBLES
import http from 'k6/http';
import { check } from 'k6';

const PROFIL  = __ENV.PROFIL || 'normal';
const RATE    = Number(__ENV.RATE || 1);
const DUREE   = __ENV.DUREE || '10m';
const TAUX    = __ENV.TAUX || '0.5';
const EQUIPES = (__ENV.EQUIPES || 'app,fact,rh').split(',').map((s) => s.trim());
const CIBLES  = JSON.parse(open(__ENV.CIBLES || '/etc/lab-trafic/cibles.json')).filter((c) => EQUIPES.includes(c.equipe));

// Poids de chaque type de requête, par profil
const MIX = {
  normal:  [['lecture', 80], ['lent', 10], ['erreur', 3], ['exception', 1], ['absent', 4], ['chaine', 2]],
  pointe:  [['lecture', 80], ['lent', 10], ['erreur', 3], ['exception', 1], ['absent', 4], ['chaine', 2]],
  erreurs: [['lecture', 40], ['erreur', 40], ['exception', 20]],
  bdlente: [['lecture', 40], ['bdlente', 60]],
  apache:  [['lecture', 25], ['apache404', 40], ['absent', 20], ['exception', 15]],
  chaine:  [['lecture', 30], ['chaine', 70]],
};

// k6 veut un taux entier par unité de temps : on travaille par pas de 10 s (résolution 0,1 req/s)
const par10s = (r) => Math.max(1, Math.round(r * 10));

function scenarios() {
  const s = {};
  for (const c of CIBLES) {
    const base = {
      exec: 'visiter',
      env: { EQUIPE: c.equipe, APP: c.app, HOTE: c.hote, PREFIXE: c.prefixe },
      timeUnit: '10s',
      preAllocatedVUs: 2,
      maxVUs: 40,
    };
    s[c.equipe + '_' + c.app] = PROFIL === 'pointe'
      ? { ...base, executor: 'ramping-arrival-rate', startRate: par10s(RATE), stages: [
          { target: par10s(RATE), duration: '1m' },
          { target: par10s(RATE * 10), duration: '30s' },
          { target: par10s(RATE * 10), duration: '2m' },
          { target: par10s(RATE), duration: '30s' },
          { target: par10s(RATE), duration: '1m' } ] }
      : { ...base, executor: 'constant-arrival-rate', rate: par10s(RATE), duration: DUREE };
  }
  return s;
}

export const options = {
  scenarios: scenarios(),
  discardResponseBodies: true,
  userAgent: 'lab-trafic/' + PROFIL,      // visible dans les journaux Apache : filtre « |= "lab-trafic/erreurs" »
};

const hex = (n) => { let s = ''; for (let i = 0; i < n; i++) s += Math.floor(Math.random() * 16).toString(16); return s; };
const traceparent = () => '00-' + hex(32) + '-' + hex(16) + '-01';   // W3C : les applis continuent cette trace

function pick(mix) {
  const total = mix.reduce((a, m) => a + m[1], 0);
  let r = Math.random() * total;
  for (const [t, w] of mix) { if ((r -= w) < 0) return t; }
  return mix[0][0];
}

function chemin(t) {
  switch (t) {
    case 'lecture':   return Math.random() < 0.5 ? '/api/produits' : '/api/produits/' + (1 + Math.floor(Math.random() * 1000));
    case 'lent':      return '/api/lent?ms=' + (200 + Math.floor(Math.random() * 700));
    case 'bdlente':   return '/api/bd-lente?s=' + (0.3 + Math.random() * 1.2).toFixed(2);
    case 'erreur':    return '/api/erreur?taux=' + TAUX;
    case 'exception': return '/api/exception';
    case 'chaine':    return '/api/chaine';
    default:          return '/absent/' + Math.floor(Math.random() * 1e6);   // 404 rendu par l'application
  }
}

export function visiter() {
  const t = pick(MIX[PROFIL] || MIX.normal);
  const url = t === 'apache404'
    ? __ENV.HOTE + '/introuvable/' + Math.floor(Math.random() * 1e6)          // 404 rendu par Apache lui-même
    : __ENV.HOTE + __ENV.PREFIXE + chemin(t);
  const r = http.get(url, {
    headers: { traceparent: traceparent() },
    tags: { type: t, equipe: __ENV.EQUIPE, app: __ENV.APP },
    timeout: '30s',
  });
  check(r, { 'réponse reçue': (x) => x.status > 0 });
}
EOF2
chmod 0644 /opt/lab-trafic/trafic.js
```

### 8.3 Cibles et paramètres

```bash
# Liste des applications visées : modifie ce fichier pour ajouter ou retirer une appli (aucun redémarrage nécessaire)
cat > /etc/lab-trafic/cibles.json <<'EOF2'
[
  { "equipe": "app",  "app": "portail",   "hote": "http://app01.spd.lab",  "prefixe": "/portail"   },
  { "equipe": "app",  "app": "catalogue", "hote": "http://app01.spd.lab",  "prefixe": "/catalogue" },
  { "equipe": "fact", "app": "factures",  "hote": "http://fact01.spd.lab", "prefixe": "/factures"  },
  { "equipe": "fact", "app": "paiements", "hote": "http://fact01.spd.lab", "prefixe": "/paiements" },
  { "equipe": "rh",   "app": "conges",    "hote": "http://rh01.spd.lab",   "prefixe": "/conges"    }
]
EOF2
# Boutons d'intensité (pas de secret ici)
cat > /etc/lab-trafic/trafic.env <<'EOF2'
# RATE   : requêtes par seconde ET PAR APPLICATION (5 applications : RATE=1 => 5 req/s au total ; 0.1 = une toutes les 10 s)
RATE=1
# EQUIPES : équipes visées (parmi celles de cibles.json)
EQUIPES=app,fact,rh
# TAUX : proportion de 500 du profil « erreurs » (0 à 1)
TAUX=0.3
EOF2
chmod 0644 /etc/lab-trafic/cibles.json /etc/lab-trafic/trafic.env
```

### 8.4 Services et minuteries systemd

```bash
cat > /etc/systemd/system/lab-trafic@.service <<'EOF2'
# /etc/systemd/system/lab-trafic@.service - une exécution de k6 pour le profil %i
[Unit]
Description=Trafic de lab (k6), profil %i
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
User=labtrafic
Group=labtrafic
EnvironmentFile=/etc/lab-trafic/trafic.env
Environment=PROFIL=%i
ExecStart=/usr/local/bin/k6 run --quiet --no-usage-report /opt/lab-trafic/trafic.js
MemoryMax=512M
Nice=10
EOF2

declare -A CAL=( [normal]='*:0/10' [pointe]='*-*-* 00/2:15:00' [erreurs]='*:20:00' [bdlente]='*:35:00' [apache]='*:45:00' [chaine]='*:50:00' )
declare -A DUR=( [normal]=9m50s    [pointe]=6m                [erreurs]=3m       [bdlente]=3m       [apache]=3m       [chaine]=3m )
for p in "${!CAL[@]}"; do
  mkdir -p "/etc/systemd/system/lab-trafic@$p.service.d"
  printf '[Service]\nEnvironment=DUREE=%s\n' "${DUR[$p]}" > "/etc/systemd/system/lab-trafic@$p.service.d/duree.conf"
  printf '[Unit]\nDescription=Minuterie du trafic de lab : %s\n\n[Timer]\nOnCalendar=%s\nUnit=lab-trafic@%s.service\nRandomizedDelaySec=0\n\n[Install]\nWantedBy=timers.target\n' "$p" "${CAL[$p]}" "$p" > "/etc/systemd/system/lab-trafic-$p.timer"
done
systemctl daemon-reload
systemd-analyze calendar '*:0/10' '*-*-* 00/2:15:00' '*:20:00' | grep -E 'Normalized|Next elapse'     # contrôle de la syntaxe des horaires
```

| Profil | Minuterie | Durée | Ce que ça produit | Où le voir |
|---|---|---|---|---|
| `normal` | toutes les 10 min | 9 min 50 s | 80 % lectures SQL, 10 % lenteurs applicatives, ~3 % 500, ~4 % 404 applicatifs, ~2 % chaînes inter-appli | tout |
| `pointe` | 1 h sur 2, à :15 | 5 min : 1 min nominal, montée à ×10 en 30 s, 2 min de plateau, retour | pic de débit et de latence | Mimir (débit), Tempo |
| `erreurs` | à :20 de chaque heure | 3 min | 40 % lectures, 40 % 500 aléatoires, 20 % exceptions | Loki `ERREUR_SIMULEE` / `ERREUR_EXCEPTION`, Tempo `status = error` |
| `bdlente` | à :35 | 3 min | 60 % de requêtes SQL de 0,3 à 1,5 s | **journaux lents PostgreSQL/MariaDB** (Loki), spans `db sleep` |
| `apache` | à :45 | 3 min | 404 rendus par Apache (`/introuvable/…`), 404 applicatifs, exceptions (500 passant par Apache) | journal d'accès Apache, `apache_*` |
| `chaine` | à :50 | 3 min | appels en cascade, y compris **entre équipes** | traces à plusieurs services |

### 8.5 Commande `trafic` : démarrer, arrêter, ajuster

```bash
cat > /usr/local/sbin/trafic <<'EOF2'
#!/bin/bash
# trafic start | stop | etat | une <profil> [rate] [durée] | intensite <rate> | equipes <liste> | permanent | temporaire
set -euo pipefail
ENVF=/etc/lab-trafic/trafic.env
PROFILS="normal pointe erreurs bdlente apache chaine"
TIMERS=$(for p in $PROFILS; do printf 'lab-trafic-%s.timer ' "$p"; done)
case "${1:-}" in
  start)      systemctl start $TIMERS; systemctl list-timers 'lab-trafic-*' --no-pager ;;
  stop)       systemctl stop $TIMERS
              for p in $PROFILS; do systemctl stop "lab-trafic@$p.service" 2>/dev/null || true; done
              systemctl stop 'lab-trafic-une-*' 2>/dev/null || true
              echo "trafic arrêté (les minuteries sont arrêtées ; k6 a reçu l'arrêt)" ;;
  etat)       systemctl list-timers 'lab-trafic-*' --no-pager; systemctl list-units 'lab-trafic*' --no-pager --state=active; grep -v '^#' $ENVF ;;
  une)        P=${2:?profil manquant}
              [[ " $PROFILS " == *" $P "* ]] || { echo "profil inconnu : $P ($PROFILS)"; exit 1; }
              set -a; . $ENVF; set +a
              [ -n "${3:-}" ] && RATE=$3
              systemd-run --collect --unit="lab-trafic-une-$P-$(date +%H%M%S)" -p User=labtrafic \
                --setenv=PROFIL=$P --setenv=RATE=$RATE --setenv=DUREE=${4:-3m} --setenv=EQUIPES=$EQUIPES --setenv=TAUX=$TAUX \
                /usr/local/bin/k6 run --quiet --no-usage-report /opt/lab-trafic/trafic.js ;;
  intensite)  [[ ${2:-x} =~ ^[0-9]+(\.[0-9]+)?$ ]] || { echo "usage : trafic intensite <req/s par appli, ex. 0.5>"; exit 1; }
              sed -i "s/^RATE=.*/RATE=$2/" $ENVF; grep '^RATE=' $ENVF ;;
  equipes)    [[ ${2:-x} =~ ^[a-z0-9,]+$ ]] || { echo "usage : trafic equipes app,fact"; exit 1; }
              sed -i "s/^EQUIPES=.*/EQUIPES=$2/" $ENVF; grep '^EQUIPES=' $ENVF ;;
  permanent)  systemctl enable $TIMERS ;;
  temporaire) systemctl disable $TIMERS ;;
  *)          sed -n '2p' "$0"; exit 1 ;;
esac
EOF2
chmod 0755 /usr/local/sbin/trafic
```

| Besoin | Commande (sur gen01, en root) |
|---|---|
| Tout démarrer (**non persistant** : un redémarrage de gen01 arrête le trafic) | `trafic start` |
| Tout arrêter | `trafic stop` |
| Voir l'état et les réglages | `trafic etat` |
| Un scénario tout de suite, 2 req/s par appli, 5 min | `trafic une erreurs 2 5m` |
| Un test léger de l'équipe fact seule | `trafic equipes fact` puis `trafic une normal 0.2 2m` |
| Baisser l'intensité de fond (**prend effet à la prochaine exécution**) | `trafic intensite 0.3` |
| Rendre le démarrage persistant / le retirer | `trafic permanent` / `trafic temporaire` |
| Voir ce que k6 a fait | `journalctl -u 'lab-trafic@*' -n 30 --no-pager` |

Chaque exécution de k6 se termine seule (la durée est fixée par profil) ; `trafic une …` lance une unité temporaire `lab-trafic-une-<profil>-<heure>`.

> **Non testé** : les unités et minuteries systemd, `systemd-run` et le script `trafic`. Le script `trafic.js` a été essayé en ligne de commande avec les mêmes variables (`PROFIL`, `RATE`, `DUREE`, `EQUIPES`, `TAUX`, `CIBLES`).

### 8.6 Collecteur de gen01 (facultatif)

Sans lui, gen01 n'envoie que `node_exporter` (scruté par Prometheus). Avec lui, le journal de k6 part vers Loki (locataire `plateforme`) : utile pour voir quels scénarios ont tourné. Il faut **d'abord** ajouter l'adresse de gen01 à `agents_otlp` (§4.4).

```bash
cat > /etc/otelcol-contrib/modeles/gen.yaml <<'EOF2'
# /etc/otelcol-contrib/config.yaml (VM gen01, FACULTATIF) - sortie de k6 (journal systemd) -> otel-gw
# gen01 n'est dans aucune équipe : ses données vont au locataire plateforme (organisation 1).
receivers:
  journald:
    directory: /var/log/journal        # vérifier : ls /var/log/journal (sinon /run/log/journal)
    units: [lab-trafic, "lab-trafic@normal", "lab-trafic@pointe", "lab-trafic@erreurs", otelcol-contrib]
    priority: info

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 150
    spike_limit_mib: 30
  batch: {}
  resource_detection:
    detectors: [system]
    system:
      hostname_sources: [os]
    override: true
  resource:
    attributes:
      - key: service.name
        value: k6
        action: upsert
      - key: service.namespace
        value: plateforme
        action: upsert
      - key: deployment.environment
        value: "{{ENV}}"
        action: upsert

exporters:
  otlp_grpc/otel-gw:
    endpoint: "{{PASSERELLE}}"
    tls:
      insecure: true

service:
  telemetry:
    metrics:
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 8888
  pipelines:
    logs:
      receivers: [journald]
      processors: [memory_limiter, resource_detection, resource, batch]
      exporters: [otlp_grpc/otel-gw]
EOF2
rendre-collecteur gen plateforme lab
```

---

## 9. Vérifications (tu les fais toi-même ; réponse OK ou KO)

> **Avant** : toutes les VM démarrées, équipes déclarées (§4.4), collecteurs actifs, puis sur gen01 `trafic start` (ou `trafic une normal 1 10m`). **Attends 5 minutes** avant le contrôle 3.
> Pour les contrôles Grafana (3 à 11) : connecte-toi à `https://grafana01.spd.lab` avec **`gf-app`** (organisation Equipe App) ; pour les deux contrôles de cloisonnement, avec `gf-fact` aussi. L'administrateur (organisation 1) voit tous les locataires. Les sources de données ont les noms de **ton** Grafana (ci-dessous : Mimir, Loki, Tempo). Utilise **Explore**, plage « Last 15 minutes ».
> Les noms de métriques OTLP varient selon la conversion de Mimir : le contrôle 4 commence donc par **découvrir** les vrais noms. Les requêtes de ce chapitre n'ont **pas** été exécutées contre ton lab.

| # | Où | Commande ou requête | OK si | KO : voir |
|---|---|---|---|---|
| 1 | chaque VM, shell | `systemctl is-active otelcol-contrib node_exporter` ; selon la VM : `apache2 apache_exporter lab-api@…` ou `postgresql@17-main mariadb postgres_exporter mysqld_exporter` ou `lab-trafic-normal.timer` | une ligne `active` par service | §10 lignes 1, 6 à 10 |
| 2 | chaque VM, shell | `curl -s http://127.0.0.1:8888/metrics \| grep -E '^otelcol_exporter_(sent\|send_failed)_' \| cut -c1-120` | des lignes `sent_…` avec une valeur **> 0** qui augmente (relance après 1 min) ; `send_failed_…` absentes ou à 0 | §10 lignes 1 à 3 |
| 3 | Explore → **Mimir** (`gf-app`) | `up{job="node"}` | **une seule** série : `vm="app01"` = 1. Avec l'administrateur (org. 1) : les 5 VM (`bd01`, `app01`, `fact01`, `rh01`, `gen01`) à 1 | ligne 4 ; si `gf-app` voit d'autres VM : cloisonnement cassé (runbook Grafana §11) |
| 4a | Mimir (`gf-app`) | **Découverte** : `count by (__name__) ({__name__=~"http_server_request_duration.*", team="app"})` | au moins un nom (en général `http_server_request_duration_seconds_count`, `_sum`, `_bucket`) | ligne 12 |
| 4b | Mimir (`gf-app`) | avec le nom trouvé : `sum by (app) (rate(http_server_request_duration_seconds_count{team="app"}[5m]))` | deux séries, `portail` et `catalogue`, **> 0** | ligne 12, 13 |
| 4c | Mimir (`gf-app`) | **erreurs** : même requête avec `{team="app", http_response_status_code="500"}` ; **latence p95** : `histogram_quantile(0.95, sum by (le, app) (rate(http_server_request_duration_seconds_bucket{team="app"}[5m])))` | des 500 > 0 après un passage du profil `erreurs` ; p95 plus haute pendant `bdlente` | ligne 12 |
| 5 | Mimir (`gf-app`, puis admin pour la BD) | `apache_up{team="app"}` (attendu 1) ; `rate(apache_accesses_total{team="app"}[5m])` ; **admin** ou `gf-bd` : `pg_up{team="bd"}`, `mysql_up{team="bd"}` (1) ; `sum by (datname) (rate(pg_stat_database_xact_commit{team="bd"}[5m]))` | `apache_up=1`, débit > 0 ; `pg_up=1` ; `mysql_up=1` ; `datname` = `portail`, `catalogue`, `factures` avec du débit | ligne 7 à 9 |
| 6 | Explore → **Loki** (`gf-app`), sélecteur d'étiquettes | liste des étiquettes | `service_name`, `service_namespace`, `deployment_environment` présentes ; `service_namespace` = `app` seulement ; `service_name` ∈ `httpd`, `portail`, `catalogue`, `journald`. (`team` et `app` : métadonnées structurées, filtre `\| team="app"`) | ligne 13 |
| 7a | Loki (`gf-app`) | `{service_name="httpd", service_namespace="app"}` | des lignes de journal d'accès Apache | ligne 9 |
| 7b | Loki (`gf-app`) | `{service_name="httpd"} \|~ "\" 404 "` puis `\|~ "\" 5[0-9][0-9] "` | des 404 (profil `apache`) et des 500 (profil `erreurs`) ; `\|= "lab-trafic/apache"` isole le profil | ligne 9, 14 |
| 8 | Loki (**`gf-bd`**) | `{service_name="postgresql"} \|= "duration:"` ; `{service_name="mariadb"} \|= "Query_time"` | requêtes lentes après un passage du profil `bdlente` (ou après le test du §6.5) | ligne 11 |
| 9 | Loki (`gf-app`) | `{service_name="portail"} \|= "ERREUR_SIMULEE"` ; `{service_name="catalogue"} \|= "ERREUR_EXCEPTION"` | des lignes avec le message ; l'exception contient une pile | ligne 12 |
| 10a | Explore → **Tempo** (`gf-app`), TraceQL | `{ resource.service.name = "portail" }` ; `{ resource.service.namespace = "app" && status = error }` ; `{ resource.service.namespace = "app" && duration > 500ms }` | des traces ; en ouvrant l'une : spans `GET …` puis `db select` (attributs `db.system=postgresql`, `db.statement`) | ligne 12 |
| 10b | Tempo (**administrateur**, org. 1) | `{ resource.service.name = "factures" } && { resource.service.name = "catalogue" }` après le profil `chaine` | une trace qui traverse **fact** et **app** | ligne 12, 15 |
| 11 | Loki et Tempo avec **`gf-fact`** | `{service_namespace="app"}` ; `{ resource.service.namespace = "app" }` | **aucun résultat** (équipe fact ne voit pas app) ; dans la trace 10b, `gf-fact` ne voit **que** les spans de `factures` | cloisonnement : runbook Grafana §11.13 |
| 12 | chaque VM | `free -m` ; `systemctl show -p MemoryCurrent otelcol-contrib lab-api@portail` ; sur l'hôte : `Get-VM bd01,app01,fact01,rh01,gen01 \| Select Name, MemoryAssigned, MemoryDemand` | collecteur **< 300 Mo**, application **< 180 Mo**, chaque VM sous son maximum du §1.4 | §12 |
| 13 | gen01 | `trafic stop`, attends 5 min, relance 4b | le débit retombe à 0 (les séries sont obsolètes après environ 5 min) | ligne 16 |

---

## 10. Dépannage

| # | Symptôme | Cause probable | Vérifier / corriger |
|---|---|---|---|
| 1 | Aucune donnée d'une VM dans Grafana | collecteur arrêté, DNS, pare-feu d'otel-gw | `systemctl status otelcol-contrib` ; `journalctl -u otelcol-contrib -n 30` ; `getent hosts otel-gw.spd.lab` ; `timeout 3 bash -c '</dev/tcp/otel-gw.spd.lab/4317' && echo ouvert` |
| 2 | Les données sont dans `plateforme` et pas dans l'équipe | équipe déclarée **après** le démarrage, ou `host.name` différent du serveur déclaré | `hostname` = nom court déclaré (§4.4) ; `regarde `host.name` dans Loki ; redémarre le collecteur. Les données déjà arrivées **restent** dans `plateforme` |
| 3 | `connection refused` / `context deadline` vers `:4317` | adresse de la VM absente du jeu `agents_otlp` d'otel-gw | §4.4 ; sur otel-gw `nft list set inet <table> agents_otlp` (nom de table : ton `nftables.conf`) |
| 4 | `up{job="node"}` absent | Prometheus (otel-gw) n'atteint pas `:9100` ; VM non déclarée | pare-feu §4.5 ; `curl -s http://<VM>:9100/metrics \| head -3` depuis otel-gw ; inventaire |
| 5 | `otelcol-contrib validate` échoue | indentation, variable `{{…}}` non remplacée | message de `rendre-collecteur` ; l'ancienne configuration est conservée (`config.yaml.avant-*`) |
| 6 | Le collecteur redémarre en boucle (OOM) | `MemoryMax` trop bas pour le débit | `journalctl -k \| grep -i oom` ; baisse `RATE` (§8.5) avant d'augmenter les limites |
| 7 | `apache_up 0` ou pas de `apache_*` | `/server-status` inaccessible | `curl -s http://127.0.0.1/server-status?auto \| head -3` ; module `status` activé (§7.1) |
| 8 | `pg_up 0` | rôle `postgres_exporter` ou socket | `journalctl -u postgres_exporter -n 20` ; §6.3 |
| 9 | Pas de journaux Apache / PostgreSQL / MariaDB | collecteur sans droit de lecture, mauvais chemin | `id otelcol-contrib` doit citer `adm` ; **redémarre** le collecteur après `usermod` ; `ls -l /var/log/apache2 /var/log/postgresql /var/log/mysql` ; `sudo -u otelcol-contrib head -c 100 /var/log/apache2/lab-access.log` |
| 10 | Apache répond 502/503 | application arrêtée | `systemctl status lab-api@<appli>` ; `journalctl -u lab-api@<appli> -n 30 --no-pager` |
| 11 | Pas de requête lente | seuil, MariaDB sans journal lent | `sudo -u postgres psql -tAc 'SHOW log_min_duration_statement'` (250ms) ; `mariadb -e "SHOW VARIABLES LIKE 'slow_query_log'"` (ON) |
| 12 | Journaux ou traces absents mais Apache et node présents | application sans variables OTEL, collecteur sans récepteur OTLP | `sudo grep -c OTEL_ /etc/lab-api/<appli>.env` **(n'affiche pas le contenu)** ; `ss -ltn \| grep -E ':4317\|:4318'` (127.0.0.1) ; redémarre `lab-api@<appli>` après modification |
| 13 | Étiquettes `team` / `app` absentes, `job` inattendu | modèle non rendu avec la bonne équipe | `grep -n 'service.namespace' /etc/otelcol-contrib/config.yaml` ; `rendre-collecteur` à nouveau ; noms de métriques : contrôle 4a |
| 14 | k6 : `dial: connection refused` ou `no such host` | `cibles.json`, DNS, port 80 | `curl -sI http://app01.spd.lab/portail/health` depuis gen01 ; pare-feu §4.5 |
| 15 | Traces non reliées entre équipes | `PEER_URL` vide ou mauvais | `creer-app …` (§7.5) ; l'appel doit passer par Apache du pair |
| 16 | Les séries ne tombent pas à 0 après l'arrêt | normal : séries obsolètes après ~5 min ; ou une minuterie tourne encore | `trafic etat` |
| 17 | Messages « too old » / « out of order » / « timestamp too far » | horloge de la VM | `timedatectl show -p NTPSynchronized` ; §4.2 |
| 18 | `You must install .NET to run this application` | mauvais chemin du runtime | `/opt/dotnet/dotnet --list-runtimes` ; l'unité appelle `/opt/dotnet/dotnet` en chemin complet |
| 19 | Erreur ICU / globalisation au démarrage de .NET | `libicu` absent | `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` est déjà dans l'`.env` (§7.5) |
| 20 | `apt-lab` : paquet introuvable ou dépendance manquante | VM de préparation pas assez « fraîche » (§3.4) | reprends la préparation sur une VM installée comme les VM du lab |

---

## 11. Nettoyage et retour arrière

**Arrêter sans rien supprimer** (le plus courant) : `trafic stop` sur gen01, puis éteindre les VM de trafic (Hyper-V). Les données déjà envoyées restent dans Mimir, Loki et Tempo jusqu'à leur durée de rétention.

**Retirer le trafic d'une VM** (en root) :

```bash
# VM web
systemctl disable --now lab-api@portail lab-api@catalogue apache_exporter otelcol-contrib    # adapte la liste d'applications
rm -rf /etc/lab-api /opt/lab-api /etc/systemd/system/lab-api@.service /etc/systemd/system/apache_exporter.service
# bd01
systemctl disable --now postgres_exporter mysqld_exporter otelcol-contrib
rm -rf /etc/mysqld_exporter /etc/systemd/system/postgres_exporter.service /etc/systemd/system/mysqld_exporter.service
shred -u /root/lab-db/*.pwd 2>/dev/null; rmdir /root/lab-db 2>/dev/null
# gen01
trafic stop; trafic temporaire
rm -f /etc/systemd/system/lab-trafic-*.timer /etc/systemd/system/lab-trafic@.service; rm -rf /etc/systemd/system/lab-trafic@*.service.d
systemctl daemon-reload
```

**Retour complet** (dans cet ordre) : (1) `trafic stop` ; (2) retirer les équipes `fact` et `rh` (et les serveurs `app01`, `bd01` s'ils avaient été ajoutés à des équipes existantes) dans `https://grafana01.spd.lab/lgtm-admin/` — la procédure de retrait d'une équipe est celle du runbook Grafana §11.9 (**à relire** : les données et les sujets Kafka d'une équipe retirée ne sont pas forcément supprimés) ; (3) retirer à la main l'adresse de gen01 du jeu `agents_otlp` d'otel-gw si tu l'avais ajoutée ; (4) supprimer les enregistrements DNS (`Remove-DnsServerResourceRecord`) et les groupes `GG-Grafana-Equipe-Fact` et `GG-Grafana-Equipe-RH` avec les comptes `gf-fact` et `gf-rh` ; (5) `Stop-VM`, `Remove-VM` puis suppression des VHDX ; (6) supprimer `/opt/lgtm-trafic` sur otel-gw. Les points de contrôle (checkpoints) du §4.1 permettent de restaurer otel-gw et grafana01 si besoin.

---

## 12. Budget de ressources

### 12.1 Mémoire et disque

| Poste | Démarrage | Maximum |
|---|---|---|
| bd01 | 1,5 Go | 2 Go |
| app01 + fact01 + rh01 | 3 Go | 4,5 Go |
| gen01 | 0,75 Go | 1 Go |
| **Total des VM de trafic** | **5,25 Go** | **7,5 Go** |
| Disque (VHDX dynamiques) | 64 Go au maximum | |
| vCPU | 5 | |

**Comparaison avec le lab existant** (d'après mes notes du runbook LGTM, à **revérifier** avec `Get-VM` sur ton hôte) : le lab occupe déjà environ **19 Go au démarrage et 26 Go au maximum** de mémoire sur un hôte de 32 Go. Ajouter 7,5 Go au maximum dépasse l'hôte si **tout** monte en même temps. Avant d'aller plus loin, mesure : `Get-VM | Where-Object State -eq Running | Measure-Object -Property MemoryAssigned -Sum`.

Recommandations :

1. **Par phases** : bd01 + app01 + gen01 d'abord (démarrage 3,25 Go, maximum 4,5 Go), puis fact01 et rh01 seulement pour tester le cloisonnement entre équipes.
2. **Ne démarre les VM de trafic que pour les tests** (`AutomaticStartAction Nothing`, §4.2) ; éteins-les ensuite.
3. Éteins temporairement les VM du lab dont tu n'as pas besoin (ELK, par exemple) pendant les tests.
4. Pour tester le cloisonnement, 0,2 req/s par application suffit : `trafic intensite 0.2`.
5. Les vrais chiffres sont ceux du contrôle 12 : ajuste les maximums de §4.2 après quelques heures de trafic.

### 12.2 Volume de données (ordre de grandeur, **hypothèses** à vérifier)

À `RATE=1` (5 req/s au total) : environ 430 000 requêtes par jour. Hypothèses : 250 octets par ligne d'accès Apache, 2 lignes de journal applicatif (150 octets) par requête, 3 spans (500 octets) par requête → de l'ordre de **100 Mo/jour de journaux Apache, 130 Mo/jour de journaux applicatifs et 650 Mo/jour de traces avant compression**, plus des métriques (quelques milliers de séries). **Je ne connais pas la rétention ni la place disque de loki01, tempo01 et mimir01** : vérifie-les avant `trafic permanent`. En cas de doute, reste à `RATE=0.3` ou arrête les minuteries la nuit.

---

## 13. Valeurs à remplir et hypothèses

| Élément | Où | État |
|---|---|---|
| `<RESEAU_LAB>` (ex. `192.0.2.0/24`), `<RESEAU_LAB_SQL>` (`192.0.2.%`) | §4.5, §6.1, §6.2 | **à remplir** (exemples de documentation) |
| `<IP_OTEL_GW>`, `<IP_APP01>`, `<IP_FACT01>`, `<IP_RH01>`, `<IP_BD01>`, `<IP_GEN01>` | §4.3, §4.5 | à choisir |
| `<COMMUTATEUR_LAB>`, `<ISO_DEBIAN>`, `<DOSSIER_VHDX>` | §4.2 | repris de ton Hyper-V |
| Compte SSH `admin`, domaine `spd.lab`, DN `CN=Users,DC=spd,DC=lab` | §3.6, §4.3 | **supposés** (DN de l'unité d'organisation : adapte-le) |
| Équipes `fact` (Equipe Facturation) et `rh` (Equipe RH), groupes et comptes `gf-fact`, `gf-rh` | §2.1 | **inventés pour ce lab** |
| Noms des sources de données Grafana (Mimir, Loki, Tempo) | §9 | à adapter |
| Noms de tables nftables d'otel-gw | §10 ligne 3 | à lire dans ton `nftables.conf` |
| Rétention et disque de Loki, Tempo, Mimir | §12.2 | **inconnus** |
| Étiquettes promues dans Loki, noms de métriques dans Mimir | §2.3, §9 | **à confirmer** (contrôles 4a et 6) |
| Versions des exporteurs, de k6, du runtime .NET | §3.2 | à relire le jour du téléchargement |

**Testé sur la machine de rédaction** (Debian 13, binaires exacts, **pas** ton lab) : validation et exécution des trois modèles de collecteur (0.164.0), application d'exemple (compilation, exécution, traces/métriques/journaux sortis), journal d'accès Apache, postgres_exporter et apache_exporter contre PostgreSQL 17.12 et Apache 2.4.71, k6 contre Apache. **Non testé** : tout Hyper-V, AD, DNS, nftables, unités systemd, MariaDB et mysqld_exporter, dépôt APT local, le script de distribution, `trafic` et les minuteries, et toute la chaîne otel-gw → Kafka → Mimir/Loki/Tempo → Grafana.

---

## 14. Références

- `Runbook_LGTM_Kafka_Offline_Debian13_DNS-Simple.md` : versions pinnées, §3.9 `distribuer-lot.sh`, §4.3 VM Hyper-V, §4.5 installation Debian, §5.0 étapes communes, §5.5 configuration d'otel-gw, §6.1 agent ELK (otelcol-contrib).
- `Runbook_Grafana_Dashboards_Groupes_AD.md` : §11 cloisonnement par équipe (§11.1 principe, §11.6 locataire sur otel-gw, §11.7.3 jeu `agents_otlp`, §11.9 formulaire d'équipes, §11.12.1 groupes AD, §11.13 contrôles).
- Aucun fichier existant n'a été modifié pour produire ce runbook.

---

## 15. Préparation migration Alloy (pour plus tard, **ne rien faire maintenant**)

Le lab utilise **otelcol-contrib**. Quand la migration viendra (document séparé), les blocs de ce runbook se correspondront ainsi :

| Ici (otelcol-contrib) | Plus tard (Alloy) |
|---|---|
| `filelog/apache`, `filelog/…` | `loki.source.file` + `loki.process` |
| `journald` | `loki.source.journal` |
| `prometheus/infra` (apache, postgres, mysqld) | `prometheus.scrape` + `prometheus.remote_write` ou `otelcol.receiver.prometheus` |
| `otlp` (applications Kestrel) | `otelcol.receiver.otlp` |
| `resource_detection`, `transform/app`, `transform/infra`, `memory_limiter`, `batch` | `otelcol.processor.resourcedetection`, `…transform`, `…memory_limiter`, `…batch` |
| `otlp_grpc/otel-gw` | `otelcol.exporter.otlp` |

Rien d'autre ne change : les exporteurs, node_exporter, les applications, les profils k6 et le cloisonnement par équipe restent identiques.
