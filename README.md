<p align="center">
  <img src="assets/banner.svg" alt="Jenovi Dandou — administration systèmes, réseaux et cybersécurité" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jenovi-dandou"><img src="https://img.shields.io/badge/LinkedIn-jenovi--dandou-E37229?style=flat-square&logo=linkedin&logoColor=F8FAFC&labelColor=0B0F14" alt="LinkedIn"></a>
  <a href="mailto:dandoujenovi@gmail.com"><img src="https://img.shields.io/badge/Email-dandoujenovi@gmail.com-D65A27?style=flat-square&logo=gmail&logoColor=F8FAFC&labelColor=0B0F14" alt="Email"></a>
  <a href="https://jenov-i.github.io/portfolio-dandou/"><img src="https://img.shields.io/badge/Portfolio-jenov--i.github.io-F4A338?style=flat-square&logo=githubpages&logoColor=F8FAFC&labelColor=0B0F14" alt="Portfolio"></a>
</p>

<p align="center">
  <img src="assets/ribbon.svg" alt="" width="100%">
</p>

**Technicien systèmes & réseaux** à Brazzaville (Congo). J'apprends mon métier en construisant : je monte des laboratoires virtualisés, je les casse, je les répare, et je documente chaque étape jusqu'à la preuve vérifiable — configuration, capture, journal.

**53 projets publiés** dans [**sysadmin-lab**](https://github.com/jenov-i/sysadmin-lab) · **13 catégories** · **42 labs** détaillés sur [mon portfolio](https://jenov-i.github.io/portfolio-dandou/) · **Master 1 Cybersécurité** en cours

## Ce que je sais faire

| Domaine | En pratique |
|---|---|
| **Systèmes** | Debian 13, Windows Server 2022, Active Directory, systemd, LVM, durcissement |
| **Réseaux** | TCP/IP, VLAN, routage, DNS Bind9, NTP, VPN WireGuard, pfSense |
| **Sécurité** | Segmentation, PKI OpenSSL, 802.1X FreeRADIUS/LDAP, Suricata, Zeek, Wazuh, auditd, réponse à incident |
| **Supervision & sauvegarde** | Zabbix, Prometheus, rsyslog, Graylog, BorgBackup, Bacula |
| **Infrastructure & code** | VMware, Docker, Ansible, Git, Bash, Python, PostgreSQL, MariaDB |

Les expérimentations offensives restent confinées à des laboratoires isolés ou à des plateformes d'entraînement légales.

## Méthode

| Étape | Ce qui est produit |
|---|---|
| **Exécution** | la manipulation tourne dans une VM Debian, Windows Server ou sur le parc VMware |
| **Preuve** | captures réelles et journaux horodatés |
| **Documentation** | README, schéma d'architecture, fichiers de configuration |
| **Contrôle** | liens, images et secrets vérifiés avant publication en CI |

## Labos en avant

Extraits de [**sysadmin-lab**](https://github.com/jenov-i/sysadmin-lab), mon dépôt principal : un projet par dossier, avec configurations, captures et journaux.

| Labo | Ce qu'il montre | Outils |
|---|---|---|
| [**SOC complet de laboratoire**](https://github.com/jenov-i/sysadmin-lab/tree/main/11-cybersecurite-defensive/538-construire-un-soc-complet-de-laboratoire-siem-soar-gestion-de-cas) | SIEM, SOAR et gestion de cas avec un incident réel de bout en bout | Wazuh, n8n, DFIR-IRIS |
| [**Détection avec auditd**](https://github.com/jenov-i/sysadmin-lab/tree/main/11-cybersecurite-defensive/518-detecter-elevation-de-privileges-linux-avec-auditd) | Élévation de privilèges Linux détectée par 19 règles, 10/10 scénarios couverts | auditd, Linux |
| [**Serveur SSH durci**](https://github.com/jenov-i/sysadmin-lab/tree/main/01-linux/08-installer-et-configurer-un-serveur-ssh-avec-banniere-et-logs) | Accès par clé uniquement, bannière, journalisation sshd dédiée | Debian, OpenSSH, rsyslog |
| [**pfSense WAN / LAN / DMZ**](https://github.com/jenov-i/sysadmin-lab/tree/main/04-pare-feu-vpn/151-installer-pfsense-en-vm-avec-interfaces-wan-lan-et-dmz) | Segmentation, règles de filtrage, NAT, accès WebGUI et SSH | pfSense, QEMU/KVM |
| [**VPN WireGuard multi-sites**](https://github.com/jenov-i/sysadmin-lab/tree/main/04-pare-feu-vpn/163-deployer-un-vpn-wireguard-multi-sites-avec-routage) | Tunnel chiffré et routage entre quatre sites | WireGuard, Debian |
| [**PKI à deux niveaux**](https://github.com/jenov-i/sysadmin-lab/tree/main/10-identite-pki/471-mettre-en-place-un-pki-a-deux-niveaux-racine-hors-ligne-intermediaire-en-ligne) | Autorité racine hors ligne, intermédiaire en ligne, mTLS | OpenSSL, Debian |
| [**Active Directory**](https://github.com/jenov-i/sysadmin-lab/tree/main/02-windows/60-installer-active-directory-avec-un-controleur-de-domaine-principal) | Contrôleur de domaine, GPO, jonction des postes | Windows Server 2022 |
| [**Supervision Prometheus**](https://github.com/jenov-i/sysadmin-lab/tree/main/05-supervision/215-mettre-en-place-prometheus-et-node-exporter-sur-plusieurs-serveurs) | Métrologie et alertes sur plusieurs serveurs | Prometheus, node_exporter |

**À côté du lab :** [loba](https://github.com/jenov-i/loba), messagerie auto-hébergée avec appels WebRTC (Node.js, Socket.IO, PeerJS, PostgreSQL, MinIO) · [portfolio](https://jenov-i.github.io/portfolio-dandou/) (42 labs et 11 projets).

## Stack

**Systèmes**<br>
![Linux](https://img.shields.io/badge/Linux-F7BC40?style=flat-square&logo=linux&logoColor=5E1216) ![Debian](https://img.shields.io/badge/Debian-E37229?style=flat-square&logo=debian&logoColor=F3E5BB) ![Windows Server](https://img.shields.io/badge/Windows_Server-D65A27?style=flat-square&logo=windows&logoColor=F3E5BB)

**Réseaux & sécurité**<br>
![Cisco](https://img.shields.io/badge/Cisco-F4A338?style=flat-square&logo=cisco&logoColor=5E1216) ![pfSense](https://img.shields.io/badge/pfSense-C23C25?style=flat-square&logo=pfsense&logoColor=F3E5BB) ![WireGuard](https://img.shields.io/badge/WireGuard-97221F?style=flat-square&logo=wireguard&logoColor=F3E5BB) ![Wazuh](https://img.shields.io/badge/Wazuh-5E1216?style=flat-square) ![Suricata](https://img.shields.io/badge/Suricata-97221F?style=flat-square)

**Infrastructure**<br>
![Docker](https://img.shields.io/badge/Docker-EE8C2F?style=flat-square&logo=docker&logoColor=5E1216) ![Ansible](https://img.shields.io/badge/Ansible-C23C25?style=flat-square&logo=ansible&logoColor=F3E5BB) ![VMware](https://img.shields.io/badge/VMware-D65A27?style=flat-square&logo=vmware&logoColor=F3E5BB) ![Git](https://img.shields.io/badge/Git-E37229?style=flat-square&logo=git&logoColor=F3E5BB)

**Code & données**<br>
![Bash](https://img.shields.io/badge/Bash-5E1216?style=flat-square&logo=gnubash&logoColor=F3E5BB) ![Python](https://img.shields.io/badge/Python-97221F?style=flat-square&logo=python&logoColor=F3E5BB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-C23C25?style=flat-square&logo=postgresql&logoColor=F3E5BB) ![MariaDB](https://img.shields.io/badge/MariaDB-D65A27?style=flat-square&logo=mariadb&logoColor=F3E5BB)

## Formation & certifications

| Année | Parcours | Établissement / émetteur | Statut |
|---|---|---|---|
| Depuis début 2026 | Akamai Network Engineering Professional Certificate | Akamai · Coursera | En cours |
| 2026 — en cours | Master 1 Sciences & Technologies du Numérique, option Cybersécurité | CFI-CIRAS | En cours |
| 2025 | [Licence pro Administration Systèmes & Réseaux](https://jenov-i.github.io/portfolio-dandou/assets/docs/Licence_ASR_ESGAE_2025.pdf) | ESGAE | Obtenue |
| 2025 | CCNA 200-301 | iCONNECT | Formation validée |
| 2025 | [Google IT Support Professional Certificate](https://jenov-i.github.io/portfolio-dandou/assets/docs/Google_IT_Support_Coursera_2025.pdf) | Google · Coursera | Obtenue |

## Me contacter

Ouvert aux opportunités en administration systèmes et réseaux, sécurité réseau et support informatique de niveau 2.

[LinkedIn](https://www.linkedin.com/in/jenovi-dandou) · [dandoujenovi@gmail.com](mailto:dandoujenovi@gmail.com) · [Portfolio](https://jenov-i.github.io/portfolio-dandou/) · [GitHub](https://github.com/jenov-i)

<p align="center"><sub><b>Apprendre · Construire · Tester · Documenter</b></sub></p>
