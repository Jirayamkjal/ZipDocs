<!-- docx
subject: Procédures d'installation, de validation, de sauvegarde, de mise à niveau et de dépannage
keywords: AppDynamics; Virtual Appliance; runbook; appdctl; appdcli; VMware Aria Automation
header: Runbook AppDynamics Virtual Appliance
cover_title: Splunk AppDynamics On-Premises Virtual Appliance
cover_subtitle: Runbook d'installation et d'exploitation
version: 0.4
-->

# Runbook d'installation et d'exploitation – Splunk AppDynamics On-Premises Virtual Appliance

*Runbook d'installation et d'exploitation*

<!-- table widths=4,12 size=9 -->
| Champ | Valeur |
|---|---|
| Type | Runbook |
| Auteur | Mustapha Karim Jalal, architecte technologique |
| Unité | Équipe surveillance / monitoring, Revenu Québec |
| Version | 0.4 – brouillon pour revue |
| Date | 25 novembre 2026 |
| Document lié | Document d'architecture – AppDynamics Virtual Appliance |
| Version produit visée | Virtual Appliance 26.7.1 |

### Historique des versions

<!-- table widths=2,3.5,4,7.5 size=9 -->
| Version | Date | Auteur | Description |
|---|---|---|---|
| 0.1 | 25 novembre 2026 | Mustapha Karim Jalal | Version initiale : provisionnement, installation, validation, exploitation, sauvegarde, mise à niveau, dépannage et listes de vérification. |
| 0.2 | 30 novembre 2026 | Mustapha Karim Jalal | Provisionnement par le formulaire de l'équipe infra (Aria), une demande par nœud (méthode retenue, à confirmer) ; vérification d'une VM livrée (disques, horloge) ; état observé de la VM du POC complété ; retrait des variantes de provisionnement non retenues. |
| 0.3 | 1er décembre 2026 | Mustapha Karim Jalal | Secrets (sections à personnaliser, coffre) ; nom local appd-poc.local par /etc/hosts au POC, vérification par getent ; correction de /etc/hosts ; accès SSH ; exécution en appduser ; état observé complété ; question Q32. |
| 0.4 | 2 décembre 2026 | Mustapha Karim Jalal | Transfert de fichiers vers la VM isolée par l'équipe infra (section 4.4) ; certificat auto-signé au POC, AC de Revenu Québec en ACCP et PROD (7.3) ; licence applicable après le démarrage des services (7.4) ; état observé complété ; questions ouvertes et contraintes (section 15). |

## 1. Objet, portée et conventions

Ce runbook décrit les opérations d'installation et d'exploitation de la Virtual Appliance AppDynamics sur VMware, provisionnée par VMware Aria Automation. Il s'applique au POC (1 nœud, phase 0) et aux environnements UNIT, ACCP et PROD (phase 2 ; 3 nœuds pour ACCP et PROD). Les choix d'architecture et le dimensionnement sont décrits dans le document d'architecture.

- Les commandes s'exécutent sur la console d'un nœud, connecté avec le compte `appduser`, sauf mention contraire.
- Les valeurs entre chevrons (par exemple `<NODE_2_IP>`) sont à remplacer par les valeurs de l'environnement.
- Les étapes propres au mode HA (ACCP, PROD) sont signalées ; au POC, elles sont sautées.
- Les éléments non documentés par Splunk sont marqués **« à confirmer »** et doivent être validés au POC.

> **Note** : POC : la VM attribuée a 16 vCPU / 32 Go / 695 Go, sous l'exigence de 64 Go du profil Demo Tier-1 en 26.7 (32 Go suffisaient en 25.1 / 25.4). La version à déployer au POC suit la décision prise sur le risque R1 du document d'architecture : OVA 25.x, ou 26.7.1 avec les seuls services standard. Dans les deux cas, aucun service optionnel (aiops, secureapp, atd, log-connect, mcp, ai-insights) n'est activé au POC.

## 2. Prérequis

<!-- table widths=3.5,9,4.5 size=9 bold=1 -->
| Prérequis | Détail | Source |
|---|---|---|
| **Hyperviseur** | VMware ESXi et vSphere 8.0.1 ou plus | VA267/get-started |
| **Réseau** | IP du DNS, IP de la passerelle, une IP statique par nœud (3 en HA), domaine | VA267/get-started |
| **DNS** | FQDN de la VA et FQDN de chaque nœud résolus par le DNS d'entreprise (ACCP, PROD : nom de domaine à demander tôt). POC : nom local `appd-poc.local` par le fichier hosts (section 7.2) | Prepare the Virtual Appliance |
| **Image** | OVA téléchargée depuis l'onglet Virtual Appliance du portail Downloads | VA267/get-started |
| **Ressources POC** | 1 VM : 16 vCPU / 32 Go / 695 Go (ZOLPRA20026, réseau ZOLCSC-VL3599) | Aria Automation |
| **Ressources PROD** | 3 VM Medium : 32 vCPU / 128 Go / OS 200 Go + données 3 To SSD chacune (total 96 vCPU / 384 Go / environ 9,6 To) ; capacité hôte pour 3 VM supplémentaires | VA267/get-started |
| **Ressources ACCP** | 3 VM Small : 16 vCPU / 64 Go / OS 200 Go + données 500 Go SSD (Medium à décider pour aligner sur PROD) | VA267/get-started |
| **Certificat** | ingress.key (PEM) et ingress.crt (feuille, intermédiaires, racine) émis par la PKI, SAN couvrant tous les dnsNames | VA267, globals.yaml.gotmpl |
| **Licence** | license.lic du Controller (Splunk ou détenteur du contrat) ; licence EUM en ACCP et PROD. Applicable après le démarrage des services (section 7.4) | Apply Licenses |
| **Clients de test (POC)** | 1 VM Windows Server 2022 et 1 VM RHEL 9 (fiche de demande séparée) | Fiche de demande |
| **Stockage de sauvegarde** | Serveur NFS sur le même sous-réseau que les nœuds (requis pour la DR et la migration). Tenant S3 interne de l'équipe solution en option (sauvegardes des datastores) | VA267/set-up-disaster-recovery ; information de l'équipe, 26 novembre 2026 |
| **Elasticsearch** | Intégré à la VA ; aucun Elasticsearch externe (section 7.5) | Architecture, D10 |

### 2.1 Liste de vérification avant déploiement

<!-- table widths=1.0,8.0,8.0 size=9 -->
| ✓ | Vérification | Commande / preuve attendue |
|---|---|---|
| ☐ | Sous-réseau du VLAN confirmé sans chevauchement avec 10.1.0.0/16 | Réponse de l'équipe réseau (sinon section 13.3) |
| ☐ | Enregistrements DNS créés pour la VA et chaque nœud (POC : entrée du fichier hosts) | `nslookup <fqdn>` ou `getent hosts <nom>` depuis un poste du réseau |
| ☐ | Hostnames choisis en minuscules | Plan d'adressage |
| ☐ | Certificat PKI émis, racine incluse | Fichiers ingress.key et ingress.crt disponibles |
| ☐ | Mots de passe cibles définis, un par compte (nœud, Controller, secrets.yaml) | Entrées créées dans `<coffre>` |
| ☐ | Flux réseau ouverts (document d'architecture, section 8) | Demande de flux approuvée |
| ☐ | Version de l'OVA retenue pour le POC (risque R1) | Décision consignée |
| ☐ | Serveur NFS disponible sur le même sous-réseau, chemin exporté connu | Réponse de l'Admin Linux (IP, chemin, capacité) |
| ☐ | Demande adressée à l'équipe solution pour le tenant S3, si l'option est retenue | Bucket, compte de service, point d'accès, certificat (section 11.4) |

## 3. Provisionnement par le formulaire de l'équipe infra (Aria)

**Méthode retenue (à confirmer).** Chaque VM de la VA fait l'objet d'une demande au formulaire de l'équipe infra dans VMware Aria Automation, **une VM à la fois**. La demande donne le lien de l'OVA et un tableau d'interfaces réseau. L'équipe infra déploie l'OVA dans vSphere ; le mécanisme probable est Ansible et ses modules VMware (par exemple `community.vmware.vmware_deploy_ovf`), sans confirmation de l'outil réellement utilisé. Chaque VM est un nœud Ubuntu + MicroK8s posé sur l'ESXi existant.

<!-- table widths=3,5.5,8.5 size=9 bold=1 -->
| Environnement | Demandes | Ressources par VM |
|---|---|---|
| **POC** | 1 demande (déjà livrée : section 5.2) | 16 vCPU / 32 Go / 695 Go |
| **ACCP** | 3 demandes, une par nœud | Small : 16 vCPU / 64 Go / OS 200 Go + données 500 Go SSD (Medium à décider) |
| **PROD** | 3 demandes, une par nœud | Medium : 32 vCPU / 128 Go / OS 200 Go + données 3 To SSD |

<!-- figure width=16.5 -->
![Figure 1 – Chaîne de provisionnement : formulaire de l'équipe infra (Aria), vCenter / ESXi, OVA, amorçage appdctl et installation des services appdcli.](../assets/diag-d-provisionnement.png)

*Figure 1 – Chaîne de provisionnement : formulaire de l'équipe infra (Aria), vCenter / ESXi, OVA, amorçage appdctl et installation des services appdcli.*

### 3.1 Préparer le lien de l'OVA

1. Télécharger l'OVA de la version retenue (risque R1 du document d'architecture) depuis l'onglet Virtual Appliance du portail Downloads de Splunk.
2. La déposer à l'emplacement convenu avec l'équipe infra et noter le lien : `<URL_OVA>`. Utiliser la même OVA pour tous les nœuds d'un environnement.
3. Relever les clés des propriétés OVF (non publiées par Splunk) pour les donner à l'équipe infra :

```bash
tar -xvf <fichier>.ova '*.ovf'      # puis lire <ProductSection> / ovf:key
ovftool <fichier>.ova                # propriétés et deployment options
```

### 3.2 Remplir le formulaire, par nœud

Avant chaque demande : contrôler que l'IP du nœud n'est pas dans 10.1.0.0/16 (section 4.3). Champs à fournir :

<!-- table widths=5,12 size=9 bold=1 -->
| Champ | Valeur |
|---|---|
| **Lien de l'OVA** | `<URL_OVA>` |
| **Nom de la VM** | `<NOM_VM>` |
| **Ressources** | Selon le tableau de la section 3 ; deployment configuration du profil : `<PROFIL_OVA>` |
| **Interfaces réseau (tableau)** | Par interface : réseau ou VLAN `<VLAN>`, IP `<IP_NOEUD>`, masque `<MASQUE>`, passerelle `<PASSERELLE>` |
| **Propriétés OVF, si le formulaire le permet (Q30)** | Hostname en minuscules `<HOSTNAME>`, IP `<IP_NOEUD>`, masque `<MASQUE>`, passerelle `<PASSERELLE>`, DNS `<IP_DNS>`, domaine `<DOMAINE>`, NTP `<NTP>` ; transport OVF : VMware Tools |

En ACCP et en PROD, déposer les 3 demandes (nœuds 1, 2 et 3) avec les mêmes OVA, profil et réseau ; seuls le nom, le hostname et l'IP changent.

### 3.3 Après la livraison

<!-- table widths=5,12 size=9 bold=1 -->
| Cas | Action |
|---|---|
| **Propriétés OVF passées par le formulaire** | La VM démarre déjà configurée, comme la VM du POC (variante A1). Passer à la validation (section 5). |
| **Propriétés OVF non passées** | Configurer le réseau du nœud par la console Aria (bouton Action), avec `sudo appdctl host init` (section 4.1, variante A3), puis valider (section 5). |

Une fois les 3 nœuds validés (ACCP, PROD) : `appdctl cluster init` (section 6).

> **Note** : La console des VM est en clavier anglais US. Ne pas le changer ; vérifier les caractères spéciaux des mots de passe saisis à la console.

## 4. Configuration initiale du nœud

### 4.1 Amorçage en console (sans propriétés OVF)

Méthode documentée pour ESXi (VA267/deploy-the-virtual-appliance/vmware-esxi) ; applicabilité à l'OVA vSphere à confirmer (même image OVA).

1. Ouvrir la console de la VM dans Aria (bouton Action) et se connecter avec `appduser` (mot de passe par défaut `changeme`), puis le changer.
2. Lancer l'initialisation et répondre aux questions : hostname (en minuscules), IP en notation CIDR, passerelle, DNS, domaine.

```bash
sudo appdctl host init
```

### 4.2 Accès SSH

Accès au nœud depuis le poste d'administration, avec le compte `appduser` (au POC : 192.168.10.50) :

```bash
ssh appduser@<IP_NOEUD>                 # POC : ssh appduser@192.168.10.50
sudo systemctl status ssh               # sur le nœud (console Aria) : service sshd actif
sudo ss -tlnp | grep ':22 '             # port 22 à l'écoute
sudo ufw status                         # règle du pare-feu local pour le port 22
Test-NetConnection <IP_NOEUD> -Port 22   # depuis le poste Windows (PowerShell)
```

Si le service écoute mais que la connexion échoue, un pare-feu réseau entre le poste et le nœud est possible : vérifier avec l'équipe réseau. Au POC, la VM est en environnement isolé : SSH n'est pas fonctionnel depuis le poste (section 4.4).

### 4.3 Contrôles obligatoires : CIDR des pods et mot de passe changeme

**CIDR des pods.** Par défaut, les pods utilisent **10.1.0.0/16**. Si l'IP des hôtes est dans cette plage : choisir un autre sous-réseau pour les VM, ou mettre à jour le CIDR des pods après le déploiement (section 13.3). Contrôle avant le déploiement, depuis un poste d'administration (commande Python standard, hors VA) :

```bash
python3 -c "import ipaddress as i; print(i.ip_address('<IP_NOEUD>') in i.ip_network('10.1.0.0/16'))"
# True = chevauchement : changer de sous-réseau (équipe réseau) ou prévoir la section 13.3
```

Contrôle après le démarrage, sur chaque nœud (commande Linux standard) :

```bash
ip -4 addr show      # l'adresse du nœud ne doit pas être dans 10.1.0.0/16
```

**Mot de passe** `changeme`. Après le déploiement, se connecter à **chaque** nœud avec `appduser` et réinitialiser le mot de passe (commande Linux standard ; règles de complexité de la Sécurité). Ne consigner aucun mot de passe dans ce runbook.

```bash
passwd               # sur le nœud 1, puis le nœud 2, puis le nœud 3
```

> **À confirmer** : La page vSphere 25.7.0 exige la réinitialisation de `changeme` sur chaque nœud. La page vSphere 26.7.0 ne le mentionne plus (elle renvoie au changement du mot de passe administrateur du Controller), mais la page ESXi 26.7.0 indique toujours `changeme`. Nous gardons la réinitialisation sur chaque nœud, plus le changement du mot de passe du Controller (section 7.1) ; confirmation demandée à Splunk (Q28).

### 4.4 Transfert de fichiers vers la VM

La VM du POC est dans un **environnement isolé** : ni SSH ni copier-coller fonctionnels depuis le poste, aucun accès réseau sortant. Les fichiers à déposer (par exemple `license.lic`) passent par l'équipe infra.

<!-- table widths=3,9.5,4.5 size=8.5 bold=1 -->
| Ordre | Méthode | Conditions |
|---|---|---|
| **1 (retenue au POC)** | Demande à l'équipe infra (formulaire) avec le fichier joint ; l'équipe infra monte un ISO contenant le fichier sur le lecteur CD de la VM (vSphere ou Aria). | Environnement isolé |
| **2** | Dépôt par l'équipe infra par les VMware Tools : `govc guest.upload` ou PowerCLI `Copy-VMGuestFile`. | open-vm-tools actif sur la VM |
| **3** | `scp` ou WinSCP vers `appduser`, puis `sudo cp` vers le répertoire cible. | Hors environnement isolé (ACCP, PROD selon le réseau) ; SSH joignable (section 4.2) |
| **4 (dernier recours)** | Saisie manuelle à la console. | Risque d'erreur de saisie : clavier anglais US |

**Méthode 1, sur la VM** (console Aria) :

```bash
sudo mount /dev/sr0 /mnt && sudo cp /mnt/license.lic /var/appd/config/ && sudo umount /mnt
md5sum /var/appd/config/license.lic        # comparer avec l'empreinte calculée sur le poste
```

Sur le poste Windows, l'empreinte se calcule avec `Get-FileHash <fichier> -Algorithm MD5` ; les deux valeurs doivent être identiques.

**Méthode 2, préalable** : vérifier que les VMware Tools sont actifs.

```bash
systemctl status open-vm-tools           # attendu : active (running)
```

## 5. Validation du démarrage

Appliquer la vérification de la section 5.1 à la VM du POC et à chaque nœud livré, avant toute étape suivante. Elle ne modifie rien sur la VM, sauf le mot de passe par défaut à l'étape 1.

### 5.1 Vérification de l'état de la VM

<!-- table widths=0.7,6.0,5.0,5.3 size=8 -->
| # | Étape | Commande | Résultat attendu |
|---|---|---|---|
| 1 | Ouvrir la console de la VM dans Aria (bouton Action) ; se connecter avec `appduser`. Si le mot de passe par défaut est encore actif, le changer (règles de la Sécurité ; aucun mot de passe consigné). | `passwd` | Nouveau mot de passe accepté ; l'ancien ne fonctionne plus. |
| 2 | Vérifier le nom d'hôte et l'adresse IP. | `hostname -f`<br>`ip a` | Hostname en minuscules, celui demandé ; IP, masque et interface conformes à la demande. |
| 3 | Vérifier les étapes de démarrage de l'appliance. Une erreur passagère est possible : relancer après quelques minutes. | `appdctl show boot` | Toutes les étapes à `Succeeded` (firewall-setup, hostname, netplan, ssh-setup, storage-setup, cert-setup, enable-time-sync, microk8s-setup, cloud-init-config). |
| 4 | Vérifier l'état de MicroK8s. | `microk8s status` | « microk8s is running » ; pas de haute disponibilité à 1 nœud. |
| 5 | Vérifier le nœud Kubernetes. | `kubectl get nodes`<br>(ou `sudo microk8s kubectl get nodes`) | Nœud `Ready` ; le rôle `<none>` est normal sur MicroK8s. |
| 6 | Lister les pods et les interpréter (tableau ci-dessous). | `kubectl get pods -A`<br>(ou `sudo microk8s kubectl get pods -A`) | Pods de base seulement, tous `Running`, tant qu'AppDynamics n'est pas installé. |
| 7 | Vérifier les disques. | `lsblk` | 2 disques : système et données, aux tailles du profil ; aucun disque supplémentaire. |
| 8 | Vérifier l'horloge. | `timedatectl` | « System clock synchronized: yes ». |
| 9 | Vérifier le CIDR des pods face au sous-réseau du nœud. | `grep -A1 CALICO_IPV4POOL_CIDR /var/snap/microk8s/current/args/cni-network/cni.yaml`<br>`grep cluster-cidr /var/snap/microk8s/current/args/kube-proxy`<br>`ip -4 addr show` | CIDR des pods 10.1.0.0/16 (défaut) ; l'adresse du nœud n'est **pas** dans cette plage. Sinon : section 13.3 avant toute installation. |

**Interprétation de** `kubectl get pods -A`.

<!-- table widths=5.2,6.8,5.0 size=8 -->
| Pods observés | Signification | Suite |
|---|---|---|
| Seulement `appd-registry`, `calico-kube-controllers`, `calico-node`, `coredns` et `hostpath-provisioner` | Pods de base : registre d'images local, réseau Calico, DNS du cluster et stockage local. **Aucun service AppDynamics n'est installé** et aucun profil n'est appliqué. | Sections 7 (configuration) et 8 (installation). |
| Pods de services AppDynamics (par exemple opérateurs, `appd-mysql`, `authn-mysql`, Controller, Events, Elasticsearch, Kafka) | **Une installation a déjà été lancée**, avec un profil appliqué. | Ne rien relancer : vérifier `appdcli status application`, identifier le profil utilisé et décider avec l'équipe. |
| Pods de base en erreur (`CrashLoopBackOff`, `Pending`) | Démarrage de l'appliance incomplet. | Revoir `appdctl show boot` ; section 13.2. |

### 5.2 État observé de la VM du POC

VM `appd-controllerdemo01`, vérifiée le 26 novembre 2026 avec la section 5.1 ; disques, horloge et clavier consignés le 30 novembre 2026 ; DNS, /etc/hosts et compte d'exécution, le 1er décembre 2026 ; environnement, certificat et licence, le 2 décembre 2026.

<!-- table widths=4.0,13.0 size=8.5 bold=1 -->
| Élément | Constat |
|---|---|
| **Déploiement** | OVA déployée par l'équipe VMware, propriétés OVF appliquées (cas de la variante A1). Façon exacte dont la VM a été créée : réponse attendue de l'équipe Aria (Q31 du document d'architecture). |
| **Nom d'hôte et IP** | `appd-controllerdemo01` ; 192.168.10.50/24, hors de 10.1.0.0/16. |
| **`appdctl show boot`** | Toutes les étapes à `Succeeded`. |
| **`kubectl get nodes`** | 1 nœud `Ready`, rôle `<none>`, version v1.34.9 ; âge du nœud d'environ 77 jours au 26 novembre 2026 (date de création exacte à confirmer avec l'équipe VMware). |
| **`kubectl get pods -A`** | 5 pods de base (`appd-registry`, `calico-kube-controllers`, `calico-node`, `coredns`, `hostpath-provisioner`) : **AppDynamics n'est pas installé** ; aucun profil n'est figé. |
| **Disques** | sda 195,3 Go (système) ; sdb 500 Go (données). |
| **Horloge** | UTC, synchronisée par NTP (« System clock synchronized: yes »). |
| **Clavier de la console** | Anglais US (et non français canadien). À ne pas changer ; attention aux caractères spéciaux des mots de passe saisis à la console. |
| **DNS (1er décembre 2026)** | Script `check-dns.sh` de la documentation 26.7 absent : vérification par `getent hosts` (section 7.2). nip.io bloqué par le réseau de Revenu Québec. DNS d'entreprise reporté : nom local `appd-poc.local` par `/etc/hosts`. |
| **/etc/hosts (1er décembre 2026)** | Ligne `127.0.1.1 ubuntu-server` (nom d'origine de l'image) encore présente ; hostname non repris. Correction : section 7.2. |
| **Compte d'exécution (1er décembre 2026)** | Commandes lancées en `root` ; la documentation utilise `appduser` pour `appdcli` et les fichiers Helm. |
| **Environnement (2 décembre 2026)** | Environnement isolé : ni SSH ni copier-coller fonctionnels depuis le poste, aucun accès réseau sortant. Transfert de fichiers par l'équipe infra (section 4.4). |
| **Certificat et licence (2 décembre 2026)** | Aucun certificat d'entreprise au POC : certificat auto-signé de la VA (section 7.3). Fichier `license.lic` à obtenir de Splunk ou du détenteur du contrat (section 7.4). |
| **À consigner** | Changement du mot de passe par défaut, `microk8s status`, CIDR dans cni.yaml (section 5.1, étapes 1, 4 et 9). |

**Avancement.** Fin de l'étape 4 de la chaîne de provisionnement (figure 1) : OVA déployée, démarrage validé ; services non installés.

**Prochaines étapes.**

1. Corriger `/etc/hosts`, puis personnaliser `secrets.yaml` et `globals.yaml.gotmpl` (nom local `appd-poc.local`) et le certificat, en `appduser` (section 7).
2. Obtenir de Splunk la confirmation de la syntaxe du profil Demo en 26.7.x et du démarrage partiel du groupe `appd` (Q26 du document d'architecture).
3. Seulement ensuite, lancer `appdcli start appd <profil>` (section 8).
4. Obtenir `license.lic`, le faire déposer par l'équipe infra (ISO, section 4.4), puis l'appliquer (section 7.4).

> **Attention** : Le profil appliqué par `appdcli start appd <profil>` est **irréversible** : aucune procédure de changement de profil sur place n'a été trouvée. Ne pas lancer la commande avant la réponse de Splunk à Q26.

## 6. Constitution du cluster (ACCP et PROD seulement)

Source : VA267, Prepare the Virtual Appliance. Au POC (1 nœud), on ne lance pas `cluster init` ; on installe directement les services sur le nœud (procédure mono-nœud à confirmer dans la documentation 26.7).

```bash
# Sur le nœud primaire
cd /home/appduser
appdctl cluster init <NODE_2_IP> <NODE_3_IP>
appdctl show cluster      # 3 nœuds control-plane, HA ROLE = voter, READY / SCHEDULABLE = true
microk8s status
```

<!-- figure width=16 -->
![Figure 2 – Topologie cible à 3 nœuds (ACCP et PROD) une fois le cluster constitué, avec les cibles externes de sauvegarde : serveur NFS et tenant S3 interne (option).](../assets/diag-a-topologie-ha.png)

*Figure 2 – Topologie cible à 3 nœuds (ACCP et PROD) une fois le cluster constitué, avec les cibles externes de sauvegarde : serveur NFS et tenant S3 interne (option).*

> **Attention**
>
> - Garder au moins 2 nœuds actifs : avec 2 nœuds indisponibles, le cluster peut perdre des données.
> - Message « Insufficient Permissions to Access Microk8s » : se déconnecter puis se reconnecter.

## 7. Configuration avant l'installation des services

Sources : help.splunk.com, Virtual Appliance 26.7.0, *Edit the secrets.yaml File* et *Edit the globals.yaml.gotmpl File*. Les commandes `appdcli` et l'édition des fichiers Helm se font avec le compte `appduser`, pas en `root` (au POC, les premières commandes ont été lancées en `root`). Ordre :

1. `secrets.yaml` (section 7.1) ;
2. `globals.yaml.gotmpl` : `dnsDomain`, `dnsNames`, ingress (sections 7.2 et 7.3) ;
3. `appdcli start appd <profil>` (section 8) : **irréversible**, attendre la réponse de Splunk à Q26 ;
4. `appdcli ping` et `kubectl get pods -A` ;
5. licence (section 7.4), dès que le fichier est disponible.

### 7.1 Secrets

Modifier `/var/appd/config/secrets.yaml` **avant le premier** `appdcli start appd`. Le fichier est ensuite chiffré en `secrets.yaml.encrypted` ; pour le modifier :

```bash
helm secrets edit /var/appd/config/secrets.yaml.encrypted
```

<!-- table widths=3,9,5 size=8.5 bold=1 -->
| Section | Clés à personnaliser | Référence dans le coffre |
|---|---|---|
| **appdController** | `rootPassword` ; `adminUsername`, `adminPassword` ; `monitoringAgentUsername`, `monitoringAgentPassword` (valeurs par défaut `admin` et `welcome`) | `<coffre>` / `<entrée>` |
| **mysql** | `secret.rootPassword`, `secret.eumDbPassword` | `<coffre>` / `<entrée>` |
| **postgres** | `users.postgres.password`, `users.pgtest.password` | `<coffre>` / `<entrée>` |
| **tls** | `keyStorePassword` | `<coffre>` / `<entrée>` |
| **kafka** | `controllerUser.password` | `<coffre>` / `<entrée>` |
| **hybrid** | Non applicable : pas de mode hybride (`hybrid.enable: false` dans globals.yaml.gotmpl) | – |

La page liste aussi `elasticsearch.secret.keystorePassword` et `events.secret` : traitement à confirmer.

> **Attention** : Un mot de passe distinct par compte, conservé dans le coffre de mots de passe de l'organisation (`<coffre>`). La documentation ne contient que les références des entrées ; aucune copie en clair hors de la VM.

### 7.2 globals.yaml.gotmpl et DNS

Fichier : `/var/appd/config/globals.yaml.gotmpl`. `dnsNames` contient `localhost` (accès de `appdcli` au cluster) et `dnsDomain`. `enableIngressHttp: false` (défaut, à conserver). Analytics Agent vers Events Service : `events.externalUrl`, NodePort 32105 (`sudo ufw allow 32105/tcp` si utilisé).

**POC : nom local, DNS reporté.** Le nom `appd-poc.local` est résolu par `/etc/hosts` ; nip.io est bloqué par le réseau de Revenu Québec.

```yaml
dnsDomain: appd-poc.local
dnsNames: &dnsNames
  - localhost
  - appd-poc.local
# boucle « range split ... nip.io » : commentée
```

**Correction de** `/etc/hosts` **sur la VM.** Le fichier contient encore `127.0.1.1 ubuntu-server` (nom d'origine de l'image) : retirer ou commenter cette ligne et associer les noms à l'IP réelle, sur une seule ligne.

```bash
sudo cp /etc/hosts /etc/hosts.bak
sudo sed -i 's/^127\.0\.1\.1[[:space:]]\+ubuntu-server/# &/' /etc/hosts
echo '192.168.10.50  appd-controllerdemo01 appd-poc.local' | sudo tee -a /etc/hosts
grep -n 'appd-controllerdemo01\|appd-poc.local\|ubuntu-server' /etc/hosts   # une seule ligne active
```

**Postes et VM clientes.** Ajouter la même entrée dans le fichier hosts du poste (Windows : `C:\Windows\System32\drivers\etc\hosts`, droits d'administrateur requis ; sinon, passer par un serveur de rebond) et des VM clientes de test dont les agents visent `appd-poc.local`.

**Vérification DNS.** Le script `check-dns.sh` cité par la documentation 26.7 est absent de la VM du POC. Vérification manuelle, pour chaque entrée de `dnsNames` :

```bash
getent hosts appd-poc.local            # attendu : 192.168.10.50
getent hosts appd-controllerdemo01     # attendu : 192.168.10.50
```

> **À confirmer**
>
> - cloud-init pourrait réécrire `/etc/hosts` au redémarrage : revérifier le fichier après un redémarrage de la VM.
> - ACCP et PROD : un vrai nom DNS d'entreprise est requis dès l'installation ; la demande de création du nom de domaine est à lancer tôt.
> - Changement de `dnsDomain`, de `dnsNames` et du certificat d'ingress après `appdcli start appd` : procédure demandée à Splunk (Q32, avec Q26).

### 7.3 Certificat de l'ingress

**POC.** Aucun certificat d'entreprise (ni clé PEM ni .crt) : conserver `ingress.defaultCert: true` (certificat auto-signé généré par la VA). Le navigateur affiche un avertissement ; les agents de test peuvent devoir faire confiance à ce certificat (section 9).

**ACCP et PROD.** Certificat signé par l'AC de Revenu Québec :

1. Le SAN du certificat doit couvrir tous les noms de `dnsNames`.
2. Déposer `/var/appd/config/ingress.key` (PEM) et `/var/appd/config/ingress.crt` (feuille, intermédiaires et racine).
3. Désactiver le certificat auto-signé dans globals.yaml.gotmpl (`ingress.defaultCert`).
4. Vérifier les SAN :

```bash
bash /home/appduser/appd-charts/utils/list-ingress-sans.sh            # si le script est présent
openssl x509 -in /var/appd/config/ingress.crt -noout -ext subjectAltName
```

### 7.4 Licences

Un fichier `license.lic` est requis pour l'exploitation ; il est à obtenir de Splunk ou du détenteur du contrat. La page *Apply Licenses to Splunk AppDynamics Services* (26.7.0) applique la licence **après** l'installation des services : les services peuvent donc être démarrés sans licence, puis la licence appliquée (fichier déposé dans `/var/appd/config/`, section 4.4) :

```bash
cd /var/appd/config
appdcli license controller license.lic
appdcli license eum license.lic          # ACCP, PROD seulement
```

**Avant** `appdcli start` **sans licence**, vérifier comment `globals.yaml.gotmpl` lit le fichier :

```bash
grep -n -i licen /var/appd/config/globals.yaml.gotmpl
```

Dans l'exemple de la documentation, la lecture (`readFile`) est encadrée par `if isFile "/var/appd/config/license.lic"`. Si elle n'est pas conditionnelle sur la VM, le démarrage pourrait échouer sans le fichier (à valider).

- Aucune période d'essai n'est documentée pour la VA : la remontée de données par les agents sans licence n'est pas garantie (question à Splunk, Q33 du document d'architecture).
- EUM : non applicable au POC (groupe `appd` seulement).
- Une licence liée à une adresse MAC exige `appdController.nodeLocked: true` (VA267/virtual-appliance-cli).

### 7.5 Elasticsearch externe : non applicable

La VA déployée par OVA utilise son **Elasticsearch intégré** (décision D10 du document d'architecture). Aucune configuration d'Elasticsearch externe n'est à faire : ce mode est réservé à la VA sur Kubernetes (OpenShift 4.18 à 4.22), en mode tout ou rien, et la plateforme ELK n'en remplit pas les exigences (architecture, section 4.3). Cela ne concerne que le stockage de la VA : les **journaux des agents** AppDynamics sont, eux, envoyés à ELK par Beats et Logstash (port 5044). Au raccordement des agents (phase 2), cet envoi reste dirigé vers l'ELK actuel ; il sera redirigé vers la nouvelle plateforme ELK en phase 3 (section 9 ; architecture, section 13.3).

## 8. Installation des services

Sources : VA267, Install Services ; VA267/virtual-appliance-cli. Utiliser **le même profil** que celui des VM.

```bash
appdcli start appd medium       # PROD (profil Medium retenu)
appdcli start appd small        # ACCP (profil Small, sauf décision d'aligner sur PROD)
# Profils acceptés : small | medium | large | xlarge – Controller, Events, EUM, Synthetic, MySQL, ES, Kafka...
appdcli ping
kubectl get pods -A
appdcli status application                       # endpoints applicatifs
appdcli status infrastructure                    # composants d'infrastructure
```

Services optionnels (UNIT, ACCP, PROD selon les besoins ; jamais au POC) :

```bash
appdcli start aiops <profil>          # Anomaly Detection / RCA
appdcli start secureapp <profil>      # Cisco Secure Application
appdcli start atd <profil>            # Automated Transaction Diagnostics
appdcli start log-connect <profil>    # Splunk Log Observer Connect
appdcli start mcp <profil>            # serveur MCP
appdcli start ai-insights <profil>    # AI Insights / Assistant
```

**POC : services réduits.** Au POC (32 Go), ne démarrer que le groupe de services de base `appd`, et **aucun** groupe optionnel ci-dessous (décision D4 du document d'architecture) :

```bash
appdcli start appd <profil-demo>     # groupe de base seulement (profil : voir encadré)
appdcli status application          # vérifier les services démarrés
appdcli ping                        # services joignables
kubectl get pods -A                 # surveiller les redémarrages (mémoire)
free -g                             # mémoire disponible sur le nœud
```

La CLI démarre et arrête les services **par groupe** (`appdcli start <service> [profile]`, `appdcli stop <service>`). Démarrer une partie seulement du groupe `appd` (par exemple sans EUM ni Synthetic) n'est pas documenté : ne pas improviser de commande ; attendre la réponse de Splunk (question Q26 de l'architecture).

> **À confirmer** : Syntaxe du profil Demo au POC en 26.7.x : la page Install Services 26.7 montre `appdcli start atd demo`, la documentation 25.4 montre `appdcli start appd demo` ; la référence de la CLI 26.7 ne liste que small, medium, large et xlarge. Vérifier avec `appdcli start --help` sur l'appliance.

### 8.1 Variante : installation par l'interface graphique (On-Premises Manager)

Prérequis : mot de passe `changeme` réinitialisé sur chaque nœud et `appdctl show boot` validé (VA267/install-virtual-appliance-using-gui). Étapes de la page *Deploy in a New Environment (Standard)* :

1. Ouvrir `https://<IP-nœud>:8443`, sélectionner **Get Started**, puis **Deploy in New Environment**.
2. Optionnel : saisir le nom de domaine du cluster et l'Ingress DNS Name (URL du répartiteur), puis déposer la clé et le certificat dans **Ingress CA Certificates** et cliquer sur **Add Key & Certificate**. Optionnel : **Enable VA Cluster monitoring**.
3. Page **License & Services** : téléverser le fichier de licence (Controller, Events, EUM et Synthetic sont inclus). Au POC, n'activer aucun service supplémentaire.
4. Page **Deployment Profile** : vérifier le profil suggéré (matériel, nombre d'agents, métriques par minute) et sélectionner **Medium** en PROD. **Le profil ne peut plus être changé après confirmation.**
5. Page **Node Details** : saisir l'IP et le mot de passe du nœud primaire, puis des nœuds pairs (au moins trois nœuds requis par l'assistant ; comportement avec un seul nœud au POC à confirmer).
6. Page **Summary** : relire, copier le résumé au besoin, puis **Deploy**. Suivre la progression avec **View Details** et, en cas d'échec d'un service, **View Logs**.
7. À la fin du déploiement, cliquer sur **View Controller**.

<!-- shot width=12 -->
![Figure 3 – Assistant On-Premises Manager : dépôt de la clé et du certificat de l'ingress (Ingress CA Certificates).](../shots/gui-1.png)

*Figure 3 – Assistant On-Premises Manager : dépôt de la clé et du certificat de l'ingress (Ingress CA Certificates).* Source : https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/26.7.0/install-virtual-appliance-using-gui/deploy-in-a-new-environment-standard

<!-- shot width=15 -->
![Figure 4 – Assistant On-Premises Manager : choix du profil de déploiement (Demo à Extra Large).](../shots/gui-2.png)

*Figure 4 – Assistant On-Premises Manager : choix du profil de déploiement (Demo à Extra Large).* Source : https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/26.7.0/install-virtual-appliance-using-gui/deploy-in-a-new-environment-standard

<!-- shot width=13 -->
![Figure 5 – Assistant On-Premises Manager : saisie des nœuds primaire et pairs (Node Details).](../shots/gui-3.png)

*Figure 5 – Assistant On-Premises Manager : saisie des nœuds primaire et pairs (Node Details).* Source : https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/26.7.0/install-virtual-appliance-using-gui/deploy-in-a-new-environment-standard

<!-- shot width=8.5 -->
![Figure 6 – Suivi du déploiement (View Details) : étapes de constitution du cluster.](../shots/gui-4.png)

*Figure 6 – Suivi du déploiement (View Details) : étapes de constitution du cluster.* Source : https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/26.7.0/install-virtual-appliance-using-gui/deploy-in-a-new-environment-standard

<!-- shot width=8.5 -->
![Figure 7 – Déploiement terminé : services Controller, Events, EUM, Synthetic déployés et bouton View Controller.](../shots/gui-6.png)

*Figure 7 – Déploiement terminé : services Controller, Events, EUM, Synthetic déployés et bouton View Controller.* Source : https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/26.7.0/install-virtual-appliance-using-gui/deploy-in-a-new-environment-standard

## 9. Validation fonctionnelle et raccordement des agents

<!-- figure width=16 -->
![Figure 8 – Topologie du POC : nœud unique appd-controllerdemo01 (nom local appd-poc.local) et VM clientes Windows Server 2022 et RHEL 9, avec les ports à ouvrir.](../assets/diag-b-poc.png)

*Figure 8 – Topologie du POC : nœud unique appd-controllerdemo01 (nom local appd-poc.local) et VM clientes Windows Server 2022 et RHEL 9, avec les ports à ouvrir.*

1. Tous les pods sont en état Running et `appdcli status application` affiche les endpoints.
2. Se connecter à l'interface du Controller (`https://<fqdn-va>/controller` ; au POC, `https://appd-poc.local/controller`) avec le compte administrateur défini dans secrets.yaml.
3. Sur les VM clientes, installer les agents (Java Agent et Machine Agent sur RHEL 9 ; .NET Agent et Machine Agent sur Windows Server 2022, avec le .NET Compatibility Mode si le Machine Agent est sur la même machine).
4. Configurer les agents vers la VA : `controller-host` = FQDN de la VA, `controller-port` = 443, `controller-ssl-enabled` = true, et faire confiance à la CA de l'ingress (au POC : certificat auto-signé de la VA, section 7.3).
5. Vérifier que les applications, tiers et nœuds apparaissent dans le Controller et que les métriques arrivent.
6. Journaux des agents vers ELK : conserver leur envoi par Beats vers le Logstash de l'ELK actuel (port 5044) ; la redirection vers la nouvelle plateforme ELK se fait en phase 3. Vérifier leur arrivée dans Kibana (index à confirmer). Corriger la configuration du profileur si les messages `AppDynamics.AgentProfiler` / `Loading profiler failed` apparaissent (agent .NET, à confirmer).
7. Si l'interface graphique est utilisée, contrôler l'état des nœuds dans le tableau de bord de santé (Infrastructure Status : CPU, RAM, systèmes de fichiers, pods en échec).

<!-- shot width=9 -->
![Figure 9 – Tableau de bord de santé de l'On-Premises Manager : état de l'infrastructure et utilisation des ressources par nœud.](../shots/health-1.png)

*Figure 9 – Tableau de bord de santé de l'On-Premises Manager : état de l'infrastructure et utilisation des ressources par nœud.* Source : https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/26.7.0/install-virtual-appliance-using-gui/health-dashboard

## 10. Arrêt et démarrage propres

Source : VA267/administer-your-virtual-appliance/standard-deployment.

```bash
# Arrêt
appdcli stop aiops ; appdcli stop secureapp ; appdcli stop atd   # si installés
appdcli stop appd
appdcli stop operators
sudo microk8s stop                                               # sur chaque nœud
# Démarrage : ordre inverse
```

> **Attention** : Après le redémarrage d'une VM, le service MySQL peut ne pas revenir tout seul : appliquer la procédure *Restore the MySQL Service* (VA267, Install Services) et la section 13.1.

## 11. Sauvegarde et restauration

Datastores sauvegardés : MySQL, Elasticsearch et PostgreSQL, vers un **serveur NFS** (cible principale, requise pour la DR et la migration) ou un **S3 compatible** (option : tenant S3 interne de l'équipe solution, section 11.4). Emplacement du NFS et RPO / RTO : à confirmer.

### 11.1 Serveur NFS

Exemple de la documentation pour un serveur Ubuntu (VA267/back-up-and-restore-virtual-appliance/back-up-and-restore-using-an-nfs-server) :

```bash
sudo apt install nfs-kernel-server
sudo mkdir -p /mnt/nfs_share
sudo chown nobody:nogroup /mnt/nfs_share
# /etc/exports : /mnt/nfs_share <sous-réseau des nœuds>(rw,sync,no_subtree_check,no_root_squash)
sudo systemctl restart nfs-server
sudo systemctl status nfs-server
```

### 11.2 Paramètres sur la VA (globals.yaml.gotmpl)

```yaml
nfs:
  enabled: true
  server: <IP du serveur NFS>
  path: /mnt/nfs_share
backup:
  elasticsearch:
    fs: { enabled: true }
  postgresql:
    fs: { enabled: true, repoName: repo3 }
  mysql:
    fs: { enabled: true, repoName: repo3 }
    backupType: xtrabackup
```

### 11.3 Commandes

<!-- table widths=4,13 size=9 bold=1 -->
| Objet | Commandes |
|---|---|
| **Plateforme** | `appdcli platform backup`<br>`appdcli platform restore <fichier>` |
| **MySQL (XtraBackup)** | `appdcli backup mysql full`<br>`appdcli backup mysql incr`<br>`appdcli backup mysql list`, `list-chains`, `delete-chain`, `restore` |
| **Elasticsearch** | `appdcli backup elasticsearch create-fs-repo` ou `create-s3-repo`<br>`appdcli backup elasticsearch create-snapshot`, `restore-snapshot` |
| **PostgreSQL** | `appdcli backup postgres create-snapshot`<br>`appdcli backup postgres restore-snapshot <repo>` |

Reprise après sinistre : créer une VA de destination identique, tous services démarrés, puis restaurer depuis le NFS (VA267/set-up-disaster-recovery).

### 11.4 Tenant S3 interne de l'équipe solution (option)

Tenant S3 interne géré par l'équipe solution, qui peut nous accorder les droits nécessaires (information de l'équipe, 26 novembre 2026). Usage documenté par la VA : sauvegardes MySQL, Elasticsearch et PostgreSQL ; la DR et la migration restent sur le NFS.

1. Adresser la demande à l'**équipe solution** : point d'accès et port, région si exigée, buckets et convention de nommage (un par environnement ou par datastore : Elasticsearch, PostgreSQL, MySQL), **compte de service dédié**, certificat TLS ou CA, quotas, interlocuteur nommé.
2. Ramener les droits au **moindre privilège** (compte limité à ses buckets, sans gestion des buckets), comme le recommande la Sécurité, et définir avec l'équipe solution la rétention et la politique de cycle de vie, compatibles avec la rotation `retentionMaxFull` qui supprime les anciennes sauvegardes.
3. Déposer la CA du tenant S3 dans `/var/appd/config/` : `es-s3-ca.jks` (Elasticsearch), `postgres-s3-ca.crt` (PostgreSQL), `mysql-s3-ca.crt` (MySQL).
4. Renseigner les blocs `s3` de la section `backup` de globals.yaml.gotmpl (exemple ci-dessous). L'emplacement des clés d'accès S3 n'est pas décrit dans les pages consultées : à confirmer avec Splunk.
5. Créer le dépôt Elasticsearch, puis lancer et lister une première sauvegarde de chaque datastore (section 11.3).

```yaml
backup:
  elasticsearch:
    s3:
      enabled: true
      repoName: <dépôt>
      endpoint: https://<point-d-accès-s3>:<port>
      protocol: https
      bucket: <bucket-elasticsearch>
      region: <région>
  postgresql:
    s3:
      enabled: true
      repoName: <dépôt>
      endpoint: https://<point-d-accès-s3>:<port>
      bucket: <bucket-postgresql>
      region: <région>
  mysql:
    s3:
      enabled: true
      repoName: <dépôt>
      endpoint: https://<point-d-accès-s3>:<port>
      bucket: <bucket-mysql>
      region: <région>
    backupType: xtrabackup
    xtrabackup:
      retentionMaxFull: 3     # à valider avec les options WORM et rétention

appdcli backup elasticsearch create-s3-repo <dépôt>
appdcli backup elasticsearch list-repos
appdcli backup mysql full && appdcli backup mysql list
```

## 12. Mise à niveau et correctifs (VMware)

Source : VA267/upgrade-the-virtual-appliance/vmware. Une coupure est à prévoir : planifier une fenêtre de maintenance.

1. Vérifier que le mot de passe admin du Controller est à jour dans `/var/appd/config/secrets.yaml.encrypted`.
2. Arrêter les services : `appdcli stop secureapp`, `appdcli stop aiops`, `appdcli stop appd`, puis `appdcli stop operators`.
3. Lancer `appdcli run backup` et copier le fichier .tar **hors du cluster**, avec les certificats personnalisés.
4. Éteindre les VM, les renommer, **noter puis détacher « Hard Disk 2 »**. Ne pas supprimer ces disques.
5. Déployer 3 nouvelles VM depuis la nouvelle OVA, retirer leur Hard Disk 2, rattacher les anciens disques de données, activer VMware Tools (vApp Options) et démarrer.
6. Relancer le cluster et restaurer :

```bash
appdctl show boot
appdctl cluster init <IP2> <IP3>
appdcli platform restore <backup_tar>
kubectl get pvc -A                 # toutes les PVC doivent être Bound
appdcli start appd medium         # PROD (small en ACCP), puis les services optionnels
```

- Correctifs critiques : `appdcli upgrade <fichier>.patch`.
- Vers 26.7.1 : mise à niveau supportée depuis 25.10.0, 26.1.0 et 26.7.0, après préparation Kafka (KRaft) (VA267/prepare-the-appliance-for-the-26.7.1-upgrade).
- Le redéploiement des VM avec rattachement des disques de données est à valider avec l'équipe infra (formulaire ou vCenter).

### 12.1 Liste de vérification de mise à niveau

<!-- table widths=1.0,8.0,8.0 size=9 -->
| ✓ | Vérification | Commande / preuve attendue |
|---|---|---|
| ☐ | Fenêtre de maintenance approuvée | Avis de changement |
| ☐ | Mot de passe admin vérifié dans secrets.yaml.encrypted | `helm secrets edit` (lecture) |
| ☐ | Sauvegarde .tar copiée hors du cluster, avec les certificats | Fichier présent sur le stockage externe |
| ☐ | Hard Disk 2 de chaque VM noté et détaché, non supprimé | Inventaire vCenter |
| ☐ | PVC toutes Bound après restauration | `kubectl get pvc -A` |
| ☐ | Services et agents revenus | `appdcli status application` ; agents visibles dans le Controller |

## 13. Dépannage

### 13.1 Pods appd-mysql ou authn-mysql en état UNKNOWN

Cause : basculement ou reprise récente d'un nœud ; `kubectl get innodbcluster` affiche UNKNOWN (VA267/troubleshoot-virtual-appliance-issues).

```bash
kubectl patch pod <STUCK_POD_NAME> -n authn --type merge -p '{"metadata":{"finalizers":null}}'
kubectl delete pod <STUCK_POD_NAME> -n mysql --force --grace-period=0     # appd-mysql
kubectl delete pod <STUCK_POD_NAME> -n authn --force --grace-period=0     # authn-mysql
```

L'opérateur MySQL recrée le pod. Attendre l'état Running, identifier le primaire du groupe, réintégrer l'instance hors ligne depuis un pod sain (mysqlsh), puis vérifier la réplication : MEMBER_STATE = ONLINE pour tous les membres, un PRIMARY et des SECONDARY.

### 13.2 Problèmes fréquents

<!-- table widths=5,5.5,6.5 size=8.5 -->
| Symptôme | Cause | Action |
|---|---|---|
| Étape en erreur dans `appdctl show boot` | Erreur passagère au démarrage | Relancer la commande après quelques minutes. |
| « Insufficient Permissions to Access Microk8s » | Session ouverte avant l'ajout des droits | Se déconnecter puis se reconnecter. |
| Échec de `appdcli start appd` (26.7.0) | Casse différente entre hostname et nom du nœud K8s (NEXUSOP-3683) | Hostnames en minuscules ; version 26.7.1. |
| Expiration de l'installation graphique sur 1 nœud (26.7.0) | Manque de CPU avec AI Ops et ATD (NEXUSOP-3703) | Version 26.7.1 ; ne pas activer aiops ni atd au POC. |
| `getent hosts <nom>` ne renvoie pas l'IP du nœud | Enregistrement DNS manquant, nip.io bloqué, ou /etc/hosts réécrit | Créer l'enregistrement dans le DNS d'entreprise ou corriger /etc/hosts (section 7.2). |
| MySQL absent après redémarrage d'une VM | Le service ne revient pas tout seul | Procédure *Restore the MySQL Service* ; section 13.1. |
| Options JVM du Controller à modifier | Pas de domain.xml | Modifier `~/appd-charts/charts/controller/templates/controller-configmap.yml`. |
| Fichiers ADRUM JS à héberger | Non hébergeables dans le pod EUM | Serveur web interne. |

### 13.3 Modifier le CIDR des pods

Si le sous-réseau des hôtes chevauche 10.1.0.0/16 (VA267/troubleshoot-virtual-appliance-issues, *Update the Pod CIDR*) :

1. Arrêter les services : `appdcli stop appd`, puis `appdcli stop operators`.
2. Sauvegarder `/var/snap/microk8s/current/args/cni-network/cni.yaml` et `/var/snap/microk8s/current/args/kube-proxy`.
3. Dans cni.yaml, remplacer la valeur de `CALICO_IPV4POOL_CIDR` (10.1.0.0/16) par une plage libre, par exemple 10.2.0.0/16.
4. Dans kube-proxy, remplacer `--cluster-cidr=10.1.0.0/16` par la même plage.
5. Appliquer, puis redémarrer MicroK8s :

```bash
microk8s kubectl apply -f /var/snap/microk8s/current/args/cni-network/cni.yaml
```

### 13.4 Certificats

```bash
appdcli platform certificates audit
appdcli platform certificates rotate-leaf
appdcli platform certificates rotate-root-ca     # coupe les agents jusqu'à distribution de la nouvelle ancre
appdcli platform certificates rotate-leaf        # après renouvellement de l'ancre de confiance
```

Les certificats de la VA expirent après 5 ans (VA267/administer-your-virtual-appliance/manage-virtual-appliance-certificates).

<!-- shot width=15 -->
![Figure 10 – Exemple de sortie de appdcli platform certificates audit.](../shots/cert-1.png)

*Figure 10 – Exemple de sortie de appdcli platform certificates audit.* Source : https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/26.7.0/administer-your-virtual-appliance/manage-virtual-appliance-certificates

## 14. Listes de vérification

### 14.1 Après déploiement des VM

<!-- table widths=1.0,8.0,8.0 size=9 -->
| ✓ | Vérification | Commande / preuve attendue |
|---|---|---|
| ☐ | Étapes de démarrage toutes Succeeded sur chaque nœud | `appdctl show boot` |
| ☐ | Disques système et données aux tailles du profil, sans disque superflu | `lsblk` |
| ☐ | Horloge synchronisée par NTP | `timedatectl` : System clock synchronized: yes |
| ☐ | Mot de passe `changeme` changé sur chaque nœud | Connexion avec le nouveau mot de passe |
| ☐ | Cluster à 3 nœuds voter, READY (ACCP, PROD) | `appdctl show cluster` |

### 14.2 Après installation des services

<!-- table widths=1.0,8.0,8.0 size=9 -->
| ✓ | Vérification | Commande / preuve attendue |
|---|---|---|
| ☐ | secrets.yaml personnalisé : un mot de passe distinct par compte, référencé dans `<coffre>` | Revue du fichier avant le premier `appdcli start appd` |
| ☐ | Chaque entrée de dnsNames résolue vers l'IP du nœud | `getent hosts <nom>` |
| ☐ | Certificat en place, SAN couvrant dnsNames | `openssl x509 ... -ext subjectAltName` ; navigateur sans alerte |
| ☐ | Licence appliquée (EUM : ACCP, PROD) | `appdcli license controller license.lic` ; `appdcli license eum license.lic` |
| ☐ | Pods Running et endpoints exposés | `kubectl get pods --all-namespaces` ; `appdcli status application` |
| ☐ | Aucun service optionnel actif au POC | `appdcli status application` |
| ☐ | Agents Windows et Linux visibles dans le Controller | Interface du Controller |
| ☐ | Journaux des agents reçus dans ELK, sans bruit du profileur | Kibana (index à confirmer) |
| ☐ | Sauvegarde initiale effectuée vers le NFS (tenant S3 en plus, si l'option est retenue) | `appdcli backup mysql list` ; `appdcli backup elasticsearch list-repos` |

## 15. Questions ouvertes et contraintes

<!-- table widths=2.2,11.3,3.5 size=8.5 bold=1 -->
| Réf. | Question ou contrainte | Destinataire |
|---|---|---|
| **Q26** | Syntaxe du profil Demo en 26.7.x et démarrage partiel du groupe `appd`, avant `appdcli start appd` (profil irréversible). | Splunk |
| **Q28** | Mot de passe par défaut du nœud en 26.7.x (`changeme`) ; `appdctl host init` sur une VM vSphere sans propriétés OVF. | Splunk |
| **Q30** | Passage des propriétés OVF par le formulaire de l'équipe infra. | Équipe infra |
| **Q31** | Façon dont la VM du POC a été créée. | Équipe Aria |
| **Q32** | Procédure pour changer `dnsDomain`, `dnsNames` et le certificat d'ingress après `appdcli start appd`. | Splunk |
| **Q33** | Comportement du Controller de la VA sans licence (accès à l'interface, connexion et données des agents) ; existence d'une licence d'essai. | Splunk |
| **Contrainte** | POC en environnement isolé : tout transfert de fichiers vers la VM dépend de l'équipe infra (section 4.4 ; risque R19 du document d'architecture). | Équipe infra |
| **À valider** | Lecture conditionnelle de `license.lic` dans `globals.yaml.gotmpl` avant un démarrage sans licence (section 7.4) ; `/etc/hosts` après un redémarrage (section 7.2). | Notre équipe |

## Annexe – Références

<!-- para size=9.5 -->
Documentation Splunk AppDynamics Virtual Appliance 26.7.0 : https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/26.7.0/ (les mentions « VA267/… » renvoient aux pages de cette arborescence). Documentation Aria Automation : https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-automation/all/vsphere-resource-examples.html. Elasticsearch externe (VA sur Kubernetes 26.7.0) : https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-on-your-kubernetes-cluster/26.7.0/self-managed-external-stateful-services et https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-on-your-kubernetes-cluster/26.7.0/self-managed-external-stateful-services/configure-external-elasticsearch.

Page *VMware vSphere* 25.7.0, comparée à la 26.7.0 (section 4.3) : https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/25.7.0/deploy-splunk-appdynamics-on-premises-virtual-appliance/vmware-vsphere
