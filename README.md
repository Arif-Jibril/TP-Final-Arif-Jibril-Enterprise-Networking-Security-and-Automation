# TP Final — Enterprise Networking, Security, and Automation
**Auteur :** Arif Jibril
**Date :** 10.11.2026

---

## Réponses aux 100 questions à choix multiples

### Module 9 — Concepts QoS
*   **Q1:** b) Perte de paquets et augmentation du délai
*   **Q2:** b) la variation du délai entre paquets consécutifs
*   **Q3:** b) EF
*   **Q4:** b) Type de service (ToS)
*   **Q5:** a) l'en-tête 802.1Q de la trame Ethernet
*   **Q6:** c) LLQ
*   **Q7:** b) WFQ
*   **Q8:** b) une seule file existe, le premier arrivé est le premier servi
*   **Q9:** b) IntServ
*   **Q10:** b) classification de chaque paquet selon son marquage, puis traitement par classe
*   **Q11:** b) RED (Random Early Detection)
*   **Q12:** b) rejette ou remarque les paquets qui dépassent le débit configuré
*   **Q13:** b) met en mémoire tampon le trafic en excès pour lisser le débit
*   **Q14:** b) CoS 3 (Note: la voix est CoS 5, la signalisation est généralement CoS 3)
*   **Q15:** a) class-map

### Module 10 — Gestion réseau
*   **Q16:** b) propriétaire Cisco
*   **Q17:** b) 802.1AB
*   **Q18:** b) show cdp neighbors detail
*   **Q19:** b) 60 secondes
*   **Q20:** a) no cdp run
*   **Q21:** a) lldp run
*   **Q22:** a) NTP (UDP 123)
*   **Q23:** a) est connecté directement à une source de référence
*   **Q24:** a) ntp server adresse
*   **Q25:** c) TRAP
*   **Q26:** c) SNMPv3
*   **Q27:** a) 161
*   **Q28:** a) 0
*   **Q29:** b) UDP 514
*   **Q30:** a) show version
*   **Q31:** a) copy running-config tftp:
*   **Q32:** b) la NVRAM (startup-config)

### Module 11 — Conception du réseau
*   **Q33:** b) distribution
*   **Q34:** c) cœur
*   **Q35:** b) accès
*   **Q36:** b) aux petits réseaux
*   **Q37:** b) STP
*   **Q38:** a) EtherChannel / LACP
*   **Q39:** b) suppression de tout point de défaillance unique
*   **Q40:** a) relier l'entreprise à Internet ou aux sites distants (WAN)
*   **Q41:** b) la capacité de ports et de montée en charge
*   **Q42:** a) PoE ou PoE+
*   **Q43:** a) VLAN
*   **Q44:** a) des interfaces Ethernet et série modulaires
*   **Q45:** a) des commutateurs empilables ou modulaires
*   **Q46:** b) produire la documentation
*   **Q47:** b) être stable, redondant et très rapide

### Module 12 — Dépannage du réseau
*   **Q48:** b) la couche physique
*   **Q49:** a) la couche application
*   **Q50:** a) couche 1
*   **Q51:** b) couche 2
*   **Q52:** c) couche 3
*   **Q53:** a) traceroute
*   **Q54:** a) show interfaces
*   **Q55:** a) show arp
*   **Q56:** a) la liste d'accès, son sens (in/out) et l'interface d'application
*   **Q57:** a) show ip nat translations
*   **Q58:** a) couches 4 à 7 (port bloqué ou service arrêté)
*   **Q59:** a) show vlan brief
*   **Q60:** a) show interfaces trunk
*   **Q61:** a) des erreurs de collision et des CRC tardifs
*   **Q62:** a) schémas, plans de VLAN et inventaires
*   **Q63:** a) un ping vers la passerelle locale
*   **Q64:** a) la description du symptôme, la portée et l'impact

### Module 13 — Virtualisation du réseau
*   **Q65:** a) s'installe directement sur le matériel (bare-metal)
*   **Q66:** b) s'exécute au-dessus d'un système d'exploitation hôte
*   **Q67:** b) une infrastructure partagée, louée à la demande
*   **Q68:** b) une infrastructure virtualisée (serveurs, stockage, réseau)
*   **Q69:** a) le plan de données du plan de contrôle
*   **Q70:** a) OpenFlow
*   **Q71:** a) de la prise de décision (routage, politiques)
*   **Q72:** b) du transfert des paquets selon les décisions reçues
*   **Q73:** a) fonctionne dans l'hyperviseur et relie les machines virtuelles
*   **Q74:** a) d'étendre des réseaux de couche 2 au-dessus d'une infrastructure de couche 3
*   **Q75:** a) d'isoler plusieurs tables de routage sur un même équipement
*   **Q76:** a) une solution SDN centrée datacenter, pilotée par une politique
*   **Q77:** a) remplacer des fonctions réseau matérielles par des fonctions logicielles (VNF)
*   **Q78:** a) une infrastructure réservée à une seule organisation
*   **Q79:** a) une application accessible comme service (messagerie en ligne, CRM)
*   **Q80:** a) à un datacenter
*   **Q81:** a) figer son état à un instant donné pour un retour arrière
*   **Q82:** a) centralise la logique de contrôle et programme les équipements

### Module 14 — Automatisation réseau
*   **Q83:** a) réduire les erreurs humaines et répéter les tâches de manière fiable
*   **Q84:** a) XML
*   **Q85:** a) d'objets clé-valeur et de tableaux
*   **Q86:** a) sa lisibilité grâce à l'indentation
*   **Q87:** a) une interface permettant à des programmes de communiquer entre eux
*   **Q88:** a) HTTP avec les méthodes GET, POST, PUT, DELETE
*   **Q89:** a) succès (OK)
*   **Q90:** a) ressource introuvable
*   **Q91:** a) non authentifié
*   **Q92:** a) manuellement en CLI sur chaque équipement
*   **Q93:** a) Ansible
*   **Q94:** a) Chef
*   **Q95:** a) le provisionnement déclaratif d'infrastructure
*   **Q96:** a) décrire une intention métier que le système traduit en configuration
*   **Q97:** a) un contrôleur central pour la conception, le provisionnement et l'assurance
*   **Q98:** a) la configuration initiale et la mise en service
*   **Q99:** a) lire une ressource
*   **Q100:** a) JSON

---

# 1. Plan d'adressage IP et Plan de câblage PNETLab

## 1.1 Tableau des VLANs et Sous-réseaux

| VLAN / Liaison | Rôle | Sous-réseau | Passerelle / IP |
| :--- | :--- | :--- | :--- |
| **VLAN 20** | Postes et Données (`PC-USER`) | `10.0.20.0/24` | `10.0.20.254` (HSRP) |
| **VLAN 30** | ERP Critique (`PC-ERP`) | `10.0.30.0/24` | `10.0.30.254` (HSRP) |
| **VLAN 40** | Voix sur IP (`TEL-IP`) | `10.0.40.0/24` | `10.0.40.254` (HSRP) |
| **VLAN 60** | Sauvegardes & Serveurs (`SRV-HYP`) | `10.0.60.0/24` | `10.0.60.254` (HSRP) |
| **VLAN 99** | Management (`NMS-01`, `AUT-01`) | `10.0.99.0/24` | `10.0.99.254` (HSRP) |
| **Liaison WAN Série** | `EDGE-R1` ↔ `BR-LSN-R1` | `10.255.255.0/30` | EDGE: `.1` / LSN: `.2` |
| **Liaison Internet** | `EDGE-R1` ↔ `FAI-1` | `203.0.113.0/30` | FAI: `.1` / EDGE: `.2` |

## 1.2 Interconnexions et Ports GNS3

| Équipement A | Port A | Équipement B | Port B | Type de liaison / Rôle |
| :--- | :--- | :--- | :--- | :--- |
| **EDGE-R1** | `Gi0/0` | **FAI-1** | `Gi0/0` | GigabitEthernet (Internet) |
| **EDGE-R1** | `Se6/0` | **BR-LSN-R1** | `Se6/0` | Série WAN (Agence Lausanne) |
| **EDGE-R1** | `Gi1/0` | **CORE-SW1** | `f1/0` | GigabitEthernet / FastEthernet (LAN) |
| **CORE-SW1** | `f1/1` & `f1/2` | **DIST-SW1** | `f1/1` & `f1/2` | EtherChannel LACP (Trunk 802.1Q) |
| **DIST-SW1** | `f1/3` | **ACC-SW1** | `f1/0` | Trunk 802.1Q |
| **ACC-SW1** | `f1/1` | **PC-USER (VPCS)** | `eth0` | Access VLAN 20 (`10.0.20.10`) |
| **ACC-SW1** | `f1/2` | **PC-ERP (VPCS)** | `eth0` | Access VLAN 30 (`10.0.30.10`) |
| **ACC-SW1** | `f1/3` | **TEL-IP (VPCS)** | `eth0` | Access VLAN 40 (`10.0.40.10`) |
| **CORE-SW1** | `f1/10` | **SRV-HYP (VPCS)** | `eth0` | Access VLAN 60 (`10.0.60.10`) |
| **CORE-SW1** | `f1/11` | **NMS-01 (VPCS)** | `eth0` | Access VLAN 99 (`10.0.99.10`) |
| **CORE-SW1** | `f1/12` | **AUT-01 (VPCS)** | `eth0` | Access VLAN 99 (`10.0.99.11`) |

![image](https://hackmd.io/_uploads/BkXhmMQCGg.png)

---

# 2. CDC-09 — Qualité de Service (QoS) sur les liaisons WAN

## 2.1 Tableau de classification du trafic

| Flux | VLAN | Marquage DSCP | Marquage CoS | Traitement (File) |
| :--- | :--- | :--- | :--- | :--- |
| **Voix** | 40 | EF | 5 | LLQ (File prioritaire 30%) |
| **ERP** | 30 | AF31 | 3 | WFQ (Garantie 40%) |
| **Sauvegarde** | 60 | CS1 | 1 | WFQ + Shaping WAN (512 Kbps) |
| **Default** | 20 | BE | 0 | Fair-queue |

## 2.2 Configurations CLI QoS

Configuration ACC-SW1 (Marquage à l'entrée)
```text
conf t
class-map match-any C-VOIP
 match vlan 40
class-map match-any C-ERP
 match vlan 30

policy-map PM-MARKING
 class C-VOIP
  set dscp ef
 class C-ERP
  set dscp af31

interface GigabitEthernet0/2
 service-policy input PM-MARKING
exit
write memory
```

Configuration EDGE-R1 (MQC LLQ + Shaping en sortie)

```Plaintext
conf t
class-map match-any VOIP
 match dscp ef
class-map match-any ERP
 match dscp af31
class-map match-any BACKUP
 match dscp cs1

policy-map QOS-WAN
 class VOIP
  priority percent 30
 class ERP
  bandwidth percent 40
 class BACKUP
  shape average 512000
 class class-default
  fair-queue

interface Serial0/0/0
 service-policy output QOS-WAN
exit
write memory
```

## 2.3 Preuves de Fonctionnement

Protection de la voix pendant la saturation du lien WAN : 

![image](https://hackmd.io/_uploads/H1xdWZm0Gl.png)


# 3. CDC-10 — Supervision (Grafana), Découverte et Maintenance

## 3.1 Découverte (CDP / LLDP) et Synchronisation NTP

Configuration EDGE-R1 (Serveur NTP Master)


```Plaintext
conf t
ntp master 2
clock timezone CET 1 0
exit
```

Configuration CORE-SW1 & ACC-SW1 (CDP/LLDP + Client NTP)

```Plaintext
conf t
cdp run
lldp run

ntp server 10.0.99.1
clock timezone CET 1 0

interface GigabitEthernet0/2
 lldp transmit
 lldp receive
exit
write memory
```


## 3.2 SNMPv3 et Syslog

Configuration CORE-SW1

```Plaintext
conf t
! Config SNMPv3
snmp-server group GRP-ADMIN v3 priv
snmp-server user USR-GRAFANA GRP-ADMIN v3 auth sha <SECRET_MASQUE> priv aes 128 <SECRET_MASQUE>
snmp-server host 10.0.99.10 v3 priv USR-GRAFANA

! Config Syslog
logging host 10.0.99.10
logging trap informational
logging on
exit
write memory
```



## 3.3 Commandes Docker NMS-01 (Grafana / Prometheus simple)

```Bash
docker run -d -p 3000:3000 --name=grafana grafana/grafana
```


## 3.4 Preuves de Fonctionnement (CDC 10)

A. Découverte du parc (CDP / LLDP)

![image](https://hackmd.io/_uploads/SJuxFbXRGe.png)

B. Synchronisation NTP

![image](https://hackmd.io/_uploads/SyzHKWXCfe.png)

C. Dashboard Grafana & Alerte Syslog

![image](https://hackmd.io/_uploads/Skg1HwMQAMe.png)
![image](https://hackmd.io/_uploads/ryJczGQRfl.png)
![image](https://hackmd.io/_uploads/B1Qx6f7Afg.png)
![image](https://hackmd.io/_uploads/BJv4x4QCMe.png)

D. Sauvegarde de configuration TFTP et Vérification des versions IOS

![image](https://hackmd.io/_uploads/BkHTxmmRze.png)


# 4. CDC-11 — Conception Hiérarchique et Redondance


## 4.1 Choix du matériel (Évolutivité & PoE)

| Couche | Gamme recommandée | Justification |
| :--- | :--- | :--- |
| **Cœur** | Cisco Catalyst 9500 | Commutation haut débit, alimentation redondante, modules 10/40G |
| **Distribution** | Cisco Catalyst 9300 | Agrégation EtherChannel, support StackWise, routage HSRP |
| **Accès** | Cisco Catalyst 9200L | Budget PoE+ pour bornes Wi-Fi et téléphones IP, sécurité 802.1X |


## 4.2 Configurations LACP, STP et HSRP

Configuration CORE-SW1 (Racine STP + LACP)

```Plaintext
conf t
spanning-tree mode rapid-pvst
spanning-tree vlan 20,30,40,60,99 root primary

! Agrégation LACP vers DIST-SW1
interface range FastEthernet1/1 - 2
 channel-group 1 mode active
exit

interface Port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 20,30,40,60,99
exit
write memory
```


Configuration DIST-SW1 (Passerelle redondante HSRP)

```Plaintext
conf t
spanning-tree mode rapid-pvst
spanning-tree vlan 20,30,40,60,99 root secondary

interface range FastEthernet1/1 - 2
 channel-group 1 mode active
exit

interface Port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 20,30,40,60,99
exit

! Configuration HSRP (Exemple VLAN 30 ERP)
interface Vlan30
 ip address 10.0.30.252 255.255.255.0
 standby 30 ip 10.0.30.254
 standby 30 priority 110
 standby 30 preempt
exit
write memory
```


## 4.3 Preuves de Fonctionnement (CDC 11)


A. État EtherChannel LACP

![image](https://hackmd.io/_uploads/S1JMSImRzx.png)


B. Racine Spanning-Tree

![image](https://hackmd.io/_uploads/B10L-QQAfl.png)

C. État HSRP et Test de Basculement (Failover)

![image](https://hackmd.io/_uploads/SkRqWmmCfg.png)


# 5. CDC-12 — Dépannage


## 5.1 Synthèse de résolution des 3 pannes


| Panne | Couche OSI | Symptôme / Diagnostic | Commande de correction CLI |
| :--- | :--- | :--- | :--- |
| **Panne 1** | Couche 2 | Port en `err-disabled` (BPDU Guard) | `interface Gi0/1`<br>`shutdown`<br>`no shutdown` |
| **Panne 2** | Couche 2 | VLAN 30 non transmis sur le Trunk | `interface Port-channel 1`<br>`switchport trunk allowed vlan add 30` |
| **Panne 3** | Couche 3/4 | ACL bloquant le port HTTPS (443) | `ip access-list extended ACL-SION`<br>`permit tcp any any eq 443` |


## 5.2 Preuves de Résolution (CDC 12)

A. Diagnostic et état initial de la panne 1

![image](https://hackmd.io/_uploads/H1EgQ4mCfe.png)

B. Rétablissement complet du service

![image](https://hackmd.io/_uploads/rkZVQ4QCzg.png)

A. Diagnostic et état initial de la panne 2

![image](https://hackmd.io/_uploads/BJFyNNX0fe.png)

B. Rétablissement complet du service

![image](https://hackmd.io/_uploads/H1dGVVXRGe.png)

A. Diagnostic et état initial de la panne 3

![image](https://hackmd.io/_uploads/r1MtEVmRGe.png)

B. Rétablissement complet du service

![image](https://hackmd.io/_uploads/SyiiVVQRzg.png)


# 6. CDC-13 — Virtualisation et SDN

## 6.1 Choix de l'hyperviseur pour le datacenter

### Comparatif Type 1 (Bare-Metal) vs Type 2 (Hosted)

| Critère | Hyperviseur Type 1 (Bare-Metal) | Hyperviseur Type 2 (Hosted) |
| :--- | :--- | :--- |
| **Architecture** | Installé directement sur le matériel physique (`SRV-HYP-01`) sans OS hôte intermédiaire. | Installé comme une application au-dessus d'un OS hôte (Windows, Linux, macOS). |
| **Exemples** | VMware ESXi, Proxmox VE, Microsoft Hyper-V Server. | VMware Workstation, Oracle VirtualBox. |
| **Performances** | Optimales (accès direct au CPU, à la RAM et aux cartes réseau). | Réduites par la surcharge de l'OS hôte (*overhead*). |
| **Haute disponibilité** | Native (migration à chaud vMotion, clustering HA, tolérance aux pannes). | Absente ou très limitée (dépend de la stabilité de l'OS hôte). |
| **Sécurité** | Surface d'attaque minimale (noyau hyperviseur dédié et durci). | Dépend des failles de l'OS hôte et des logiciels installés dessus. |

---

## 6.2 Conception réseau virtuelle (vSwitch, VLANs et LACP)

Sur l'hôte **`SRV-HYP-01`** (relié au cœur de réseau **`CORE-SW1`** via la liaison n°8 sur `Gi1/0/4` et un lien redondant `Gi1/0/5`), la connectivité des machines virtuelles repose sur un **vSwitch distribué (`vSwitch0-PROD`)** :

* **Agrégation de liens (NIC Teaming LACP — IEEE 802.3ad) :** Les cartes réseau physiques `vmnic0` et `vmnic1` de l'hyperviseur sont regroupées dans une équipe de cartes réseau (*Uplink Team*) en mode **LACP actif** vers un `Port-Channel` configuré en `trunk` 802.1Q sur `CORE-SW1`. Cela double la bande passante (2 × 1 Gbps = 2 Gbps) et assure une tolérance de panne matérielle sans coupure.
* **Groupes de ports (*Port Groups*) par VLAN :**
  * **`PG-VLAN60-SERVEURS`** (`VLAN ID : 60`, sous-réseau `10.0.60.0/24`) : Héberge les serveurs internes (ERP, base de données, serveur de fichiers et sauvegardes).
  * **`PG-VLAN70-DMZ-CLOUD`** (`VLAN ID : 70`, sous-réseau `10.0.70.0/24`) : Zone démilitarisée isolée hébergeant les passerelles de réplication cloud et les proxys inverses.
  * **`PG-VLAN99-MGMT`** (`VLAN ID : 99`, sous-réseau `10.0.99.0/24`) : Interface de gestion (`vmk0`) réservée à l'administration de l'hyperviseur.

---

## 6.3 Preuve de Snapshot et restauration

Afin de sécuriser les opérations de maintenance avant toute mise à jour applicative ou système sur les serveurs virtuels, une procédure de sauvegarde instantanée (*Snapshot*) a été validée sur une VM Linux de test :

A. **État initial :** Création du fichier de configuration critique `~/config_prod.txt` vérifié en ligne de commande.
![image](https://hackmd.io/_uploads/Sk3T8V7Afx.png)

B. **Prise du snapshot :** Capture de l'état complet (disque et mémoire) sous le nom `Avant_Mise_A_Jour_NovaTrans`.
![Capture d'écran 2026-11-12 135014](https://hackmd.io/_uploads/B17sLVXRze.png)

C. **Simulation d'incident :** Suppression volontaire du fichier critique (`rm -f ~/config_prod.txt`) entraînant l'indisponibilité du service.
![image](https://hackmd.io/_uploads/HytQPVQ0zg.png)

D. **Restauration :** Retour au snapshot initial via le gestionnaire de snapshots et vérification de l'intégrité du fichier restauré.
![image](https://hackmd.io/_uploads/SyvOvVQCfe.png)


# 7. CDC-14 — Automatisation (Ansible & API REST)

## 7.1 Comparatif des Outils

| Outil | Mode d'opération | Langage | Choix & Justification |
| :--- | :--- | :--- | :--- |
| **Ansible** | **Sans agent (SSH)** | **YAML** | **Retenu.** Aucun agent requis sur les switchs Cisco, déploiement simple et lisible, configuration idempotente. |
| **Puppet** | Avec agent | DSL | Déploiement plus lourd, nécessite un démon client sur l'équipement. |
| **Chef** | Avec agent | Ruby | Nécessite des compétences de développement avancées. |
| **Terraform**| Sans agent (API) | HCL | Principalement orienté provisionnement d'infrastructures Cloud (IaaS) plutôt que configuration IOS. |

## 7.2 Fichiers de Déploiement Ansible (`AUT-01`)

Fichier de variables `vlans.yaml`
```yaml
vlans:
  - id: 20
    name: "DONNEES_USERS"
    ports:
      - FastEthernet1/1
  - id: 30
    name: "ERP_CRITIQUE"
    ports:
      - FastEthernet1/2
  - id: 40
    name: "VOIP"
    ports:
      - FastEthernet1/3
```
      
      
Playbook idempotent `deploy_vlans.yml`

```yaml
---
- name: Deploiement automatise des VLANs NovaTrans
  hosts: switches
  gather_facts: no
  vars_files:
    - vlans.yaml

  tasks:
    - name: Verification des VLANs existants
      cisco.ios.ios_command:
        commands: show vlan-switch brief
      register: vlan_out
      changed_when: false

    - name: Creation des VLANs dans la base VLAN
      cisco.ios.ios_command:
        commands:
          - vlan database
          - "vlan {{ item.id }} name {{ item.name }}"
          - apply
          - exit
      loop: "{{ vlans }}"
      when: "(item.id | string) not in vlan_out.stdout[0]"
      changed_when: true

    - name: Attribution des ports d'acces aux VLANs
      cisco.ios.ios_config:
        parents: "interface {{ item.1 }}"
        lines:
          - "switchport access vlan {{ item.0.id }}"
      loop: "{{ vlans | subelements('ports') }}"
```

## 7.3 Exécution Ansible et Idempotence

```Bash
# Première exécution (Déploiement initial - changed=2)
ansible-playbook -i inventory.ini deploy_vlans.yml

# Deuxième exécution (Preuve d'idempotence parfaite - changed=0)
ansible-playbook -i inventory.ini deploy_vlans.yml
```


## 7.4 Lecture de données via API REST

```Bash
# Interrogation GET locale de l'API de supervision en lecture seule
curl -i [http://127.0.0.1:9090/api/v1/targets](http://127.0.0.1:9090/api/v1/targets) | head -n 25
```


## 7.5 Preuves de Fonctionnement (CDC 14)

A. Exécution initiale Ansible (Création des VLANs et affectation des ports)

![image](https://hackmd.io/_uploads/B1bkyIm0Me.png)

B. Seconde exécution Ansible (Preuve d'idempotence à 100% avec `changed=0`)

![image](https://hackmd.io/_uploads/SJ4SJIm0fe.png)

C. Requête API REST et Réponse JSON (`HTTP 200 OK`)

![Capture d'écran 2026-11-12 154228](https://hackmd.io/_uploads/HklcgUmCMg.png)
