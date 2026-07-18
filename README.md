# Pare-feu Open Source avec OPNsense

## Description
Déploiement et configuration d'un pare-feu open source OPNsense
dans un environnement virtualisé VirtualBox 
## Objectifs
- Installer et configurer OPNsense comme pare-feu
- Configurer les interfaces WAN et LAN
- Créer des règles de filtrage firewall
- Configurer le serveur DHCP pour le réseau LAN
- Mettre en place un VPN OpenVPN

## Technologies utilisées
| Outil | Version | Rôle |
|-------|---------|------|
| OPNsense | 26.1.6 | Pare-feu open source |
| FreeBSD | 14.3 | Système de base |
| OpenSSL | 3.0.20 | Chiffrement |
| VirtualBox | 7.x | Virtualisation |
| Kali Linux | 2025 | Machine cliente |

## Architecture réseau
Internet (WAN)
|
OPNsense (Pare-feu)
WAN : em0 → DHCP
LAN : em1 → 192.168.1.1/24
|
Réseau interne (intnet)
|
Kali Linux (Client)
IP : 192.168.1.x

## Étapes d'installation

### 1. Préparation VM VirtualBox
- CPU : 2 cœurs
- RAM : 2 Go
- Stockage : 11 Go
- Carte 1 : NAT (WAN)
- Carte 2 : Réseau interne intnet (LAN)

### 2. Installation OPNsense
- Téléchargement ISO depuis opnsense.org
- Installation avec options par défaut
- Configuration interfaces WAN (em0) et LAN (em1)

### 3. Configuration DHCP
- Service : Kea DHCPv4
- Interface : LAN
- Plage : 192.168.1.100 → 192.168.1.200

### 4. Règles Firewall
- LAN → WAN : autoriser trafic HTTP/HTTPS
- WAN : bloquer tout trafic entrant non sollicité
- NAT Outbound : automatique

### 5. VPN OpenVPN
- Interface : WAN
- Protocol : UDP
- Port : 1194
- Tunnel : 10.0.8.0/24

##  Problèmes rencontrés et solutions

### Problème 1 — VM en état Méditation profonde
**Symptôme :** VM pfSense/OPNsense bloquée, bouton Stop inactif.
**Solution :** Gestionnaire des tâches Windows → fin de tâche VirtualBox → redémarrer VirtualBox.

##  Captures d'écran
| Capture | Description |
|---------|-------------|
| opnsense-dashboard.png | Dashboard principal OPNsense |
| opnsense-interfaces.png | Configuration WAN/LAN |
| opnsense-firewall-rules.png | Règles de filtrage |
| opnsense-dhcp.png | Configuration DHCP |
| opnsense-vpn.png | Configuration OpenVPN |

## Résultat final
- OPNsense déployé et fonctionnel
- Interfaces WAN/LAN configurées
- DHCP actif sur le réseau LAN
- Règles firewall configurées
- VPN OpenVPN configuré
- Interface web accessible depuis Kali Linux

## Compétences acquises
- Administration pare-feu open source (OPNsense)
- Segmentation réseau WAN/LAN
- Configuration DHCP
- Règles de filtrage et NAT
- VPN OpenVPN
- Virtualisation réseau (VirtualBox)

## Auteur
**Fmaouia** — Étudiante en Administration Réseau & Système
Institut Supérieur d'Informatique du Kef (ISI Kef)
