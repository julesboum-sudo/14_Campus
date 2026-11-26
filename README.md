cat << 'EOF' > README.md
# 🏛️ Architecture Réseau de Campus, Supervision & Double Accès FAI

![Cisco IOS](https://img.shields.io/badge/Cisco_IOS-17.12-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![EVE-NG](https://img.shields.io/badge/Simulation-EVE--NG-00A86B?style=for-the-badge)
![Routage](https://img.shields.io/badge/IGP-EIGRP_10-FF6B00?style=for-the-badge)
![Services](https://img.shields.io/badge/Services-Windows_DHCP_%7C_LibreNMS-8A2BE2?style=for-the-badge)

Conception, implémentation et validation d'une infrastructure réseau hiérarchique complète pour le campus **ACDENSPY** (`acadenspy.lab`) sous **EVE-NG**, intégrant la redondance WAN multi-FAI, le routage dynamique **EIGRP 10**, la haute disponibilité L2/L3 (**HSRP**, **VRRP**, **LACP**, **PAgP**, **MSTP**), le cloisonnement multi-**VRF**, un serveur **DHCP Windows Server** et la supervision centralisée via **LibreNMS**.

---

## 🗺️ Topologie du Réseau

![Schéma de la topologie Campus TPE 14](topologie.jpeg)

---

## 🏗️ Architecture Hiérarchique & Technologies

L'infrastructure repose sur **4 couches réseau** et une **zone serveurs isolée par VRF** :

* **Couche Routeurs de Bordure / FAI (`R1`, `R2`) :** Double interconnexion vers le cœur de réseau, routage **EIGRP 10** avec redistribution de route par défaut et traduction **NAT/PAT (`overload`)** vers Internet.
* **Couche Cœur (`CORE3`, `CORE4`) :** Commutation/routage L3 haute capacité, agrégation de liens **LACP (`Port-channel 12`)** et hébergement des passerelles vers les **VRF serveurs** (`HN` et `AH`).
* **Couche Distribution (`DS1`–`DS4`) :**
  * **Bloc 1 (`DS1`, `DS2`) :** Passerelles redondantes **HSRP** avec répartition de charge, **EtherChannel PAgP (`Port-channel 10`)**, **MSTP** et **Relais DHCP**.
  * **Bloc 2 (`DS3`, `DS4`) :** Passerelles redondantes **VRRP**, **EtherChannel PAgP (`Port-channel 11`)**, **MSTP**, **Relais DHCP** et cloisonnement des départements académiques dans la **VRF `ACAD`** (`RD 30:31`).
* **Couche Accès (`SW-ACC9` à `SW-ACC12`) :** Commutateurs **VTP** (domaine `ACDENSPY`), **PortFast**, **BPDU Guard**, **Port-Security** (`maximum 2`, `sticky`, mode `restrict`) et désactivation des ports inutilisés dans des VLANs `PARC`.
* **Zone Serveurs (Isolée par VRF) :**
  * **Serveur DHCP Windows (`WSVR` — `172.17.25.250`, VRF `HN`) :** Attribution dynamique centralisée sur 8 étendues (scopes) IPv4 pour l'ensemble des VLANs clients.
  * **Serveur de Supervision (`SRUB` — `172.17.26.250`, VRF `AH`) :** Plateforme **LibreNMS** supervisant les 12 équipements Cisco via **SNMPv2c** (communauté `Campus_LAN` filtrée par ACL).

---

## 📊 Plan des VLANs & Passerelles Redondantes

| Bloc | VLAN | Nom | Sous-réseau | Passerelle Virtuelle (VIP) | Protocole FHRP | VRF |
| :---: | :---: | :--- | :--- | :--- | :---: | :---: |
| **Bloc 1** | **20** | `NATIF` | — | — | Trunks 802.1Q | Global |
| **Bloc 1** | **21** | `MGMT` | `172.17.21.0/24` | `172.17.21.254` (`DS1` Active) | HSRP | Global |
| **Bloc 1** | **22** | `PARC` | — | — | Ports désactivés | Global |
| **Bloc 1** | **34** | `CIN` | `172.17.34.0/24` | `172.17.34.254` (`DS1` Active) | HSRP | Global |
| **Bloc 1** | **35** | `MSI` | `172.17.35.0/24` | `172.17.35.254` (`DS1` Active) | HSRP | Global |
| **Bloc 1** | **36** | `LSI` | `172.17.36.0/24` | `172.17.36.254` (`DS2` Active) | HSRP | Global |
| **Bloc 1** | **37** | `MSP` | `172.17.37.0/24` | `172.17.37.254` (`DS2` Active) | HSRP | Global |
| **Bloc 2** | **30** | `NATIF` | — | — | Trunks 802.1Q | Global |
| **Bloc 2** | **31** | `MGMT` | `192.168.31.0/24` | `192.168.31.254` (`DS3` Master) | VRRP | Global |
| **Bloc 2** | **32** | `PARC` | — | — | Ports désactivés | Global |
| **Bloc 2** | **44** | `METEO` | `192.168.44.0/24` | `192.168.44.254` (`DS3` Master) | VRRP | `ACAD` |
| **Bloc 2** | **45** | `ACTURIAT` | `192.168.45.0/24` | `192.168.45.254` (`DS3` Master) | VRRP | `ACAD` |
| **Bloc 2** | **46** | `ICD` | `192.168.46.0/24` | `192.168.46.254` (`DS4` Master) | VRRP | `ACAD` |
| **Bloc 2** | **47** | `DATASCI` | `192.168.47.0/24` | `192.168.47.254` (`DS4` Master) | VRRP | `ACAD` |

---

## 📂 Structure du Dépôt

```text
14_Campus/
├── TP14.unl                          # Topologie et laboratoire complet EVE-NG
├── DAT_TPE_14.vsdx                   # Schéma d'architecture Visio / Draw.io
├── topologie.jpeg                    # Aperçu visuel de la topologie
├── RAPPORT_TPE_14_BOUM_REINA.pdf     # Rapport technique complet & validations
├── README.md                         # Documentation du dépôt
└── configs/                          # Configurations Cisco IOS des 12 équipements
