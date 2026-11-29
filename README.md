# Pare-feu open source avec OPNsense

Déploiement et configuration d'un pare-feu **OPNsense** dans un environnement virtualisé **VirtualBox** : séparation des réseaux WAN et LAN, distribution d'adresses par DHCP, règles de filtrage et accès distant par VPN. Une machine **Kali Linux** joue le rôle de client du réseau interne.

> Projet réalisé dans le cadre de ma formation en ingénierie informatique (spécialité **Systèmes et Réseaux**), ISI Kef – Université de Jendouba.

## Objectifs

- Installer et configurer OPNsense comme pare-feu
- Configurer les interfaces WAN et LAN
- Créer des règles de filtrage
- Configurer le serveur DHCP du réseau LAN
- Mettre en place un accès distant par VPN (OpenVPN)

## Technologies utilisées

| Outil | Version | Rôle |
|---|---|---|
| OPNsense | 26.1.6 | Pare-feu open source |
| FreeBSD | 14.3 | Système de base d'OPNsense |
| OpenSSL | 3.0.20 | Chiffrement |
| VirtualBox | 7.x | Virtualisation |
| Kali Linux | 2025 | Machine cliente du réseau LAN |

## Architecture réseau

```
Internet
   |
   |  WAN : em0  (DHCP, carte VirtualBox en NAT)
   |
OPNsense (pare-feu)
   |
   |  LAN : em1  192.168.1.1/24
   |
Réseau interne VirtualBox (intnet)
   |
Kali Linux (client) : 192.168.1.x
```

## Étapes de réalisation

### 1. Préparation de la VM VirtualBox

- CPU : 2 cœurs
- RAM : ~3 Go (3 365 Mo affichés par le tableau de bord)
- Stockage : 11 Go
- Carte 1 : NAT (WAN)
- Carte 2 : réseau interne `intnet` (LAN)

### 2. Installation d'OPNsense

- Téléchargement de l'ISO depuis opnsense.org
- Installation avec les options par défaut
- Affectation des interfaces : WAN = `em0`, LAN = `em1`

![Console OPNsense](captures/opnsense-console.png)
*Menu de la console après installation : interface LAN en `192.168.1.1/24`, interface WAN en DHCP, et interface `WGLab` (`wg0`) en `10.0.0.1/24`.*

![Tableau de bord OPNsense](captures/opnsense-dashboard.png)
*Tableau de bord accessible depuis Kali Linux à l'adresse `https://192.168.1.1` : OPNsense 26.1.6, FreeBSD 14.3, OpenSSL 3.0.20.*

### 3. Interfaces WAN et LAN

![Interfaces](captures/opnsense-interfaces.png)
*Vue d'ensemble des interfaces : `WAN (em0)` en DHCP et `LAN (em1)` en adresse statique `192.168.1.1`.*

### 4. Serveur DHCP (Kea DHCPv4)

- Service : Kea DHCPv4, activé sur l'interface LAN
- Réseau : `192.168.1.0/24`, plage d'adresses à partir de `192.168.1.100`

![Paramètres DHCP](captures/opnsense-dhcp.png)
*Kea DHCPv4 activé sur l'interface LAN.*

![Sous-réseau DHCP](captures/opnsense-dhcp-subnets.png)
*Sous-réseau « LAN Network » `192.168.1.0/24` avec sa plage d'adresses.*

### 5. Règles de pare-feu

Règles de l'interface LAN :

| Règle | Action | Description |
|---|---|---|
| IPv4 / IPv6 `*` depuis LAN net | Autoriser | Règles par défaut : le LAN peut accéder à tout |
| IPv4 TCP/UDP depuis LAN net | **Bloquer** | « Bloquer TikTok » : filtrage d'un service précis |
| IPv4 TCP depuis LAN net | Autoriser | « Autoriser SSH LAN » |

Côté WAN, OPNsense **bloque par défaut** le trafic entrant non sollicité. Le NAT sortant est en mode automatique.

![Règles de pare-feu](captures/opnsense-firewall-rules.png)
*Règles de l'interface LAN dans « Firewall > Rules > LAN ».*

### 6. VPN

Un serveur **OpenVPN** nommé `VPN-Lab` (mode TUN) a été créé :

- Protocole : UDP, port `1194`
- Réseau du tunnel : `10.0.8.0/24`

![VPN OpenVPN](captures/opnsense-vpn.png)
*Instance OpenVPN `VPN-Lab` (rôle Server, type TUN) activée.*

## Problèmes rencontrés et solutions

### Problème 1 : VM bloquée en état « Guru Meditation »

**Symptôme :** la VM OPNsense reste bloquée et le bouton « Arrêter » est inactif.
**Solution :** fermer le processus VirtualBox dans le Gestionnaire des tâches de Windows, puis relancer VirtualBox.

## Résultat final

- OPNsense déployé et fonctionnel
- Interfaces WAN et LAN configurées
- DHCP actif sur le réseau LAN
- Règles de pare-feu en place (blocage d'un service, autorisation SSH)
- Serveur OpenVPN configuré
- Interface web accessible depuis Kali Linux

## Compétences acquises

- Administration d'un pare-feu open source (OPNsense)
- Segmentation réseau WAN/LAN
- Configuration DHCP et NAT
- Règles de filtrage
- VPN OpenVPN
- Virtualisation réseau (VirtualBox)

## Pistes d'amélioration

- Tester et documenter la règle de blocage (capture d'un accès refusé depuis Kali)
- Ajouter un certificat et un utilisateur pour tester une connexion OpenVPN complète depuis un client
- Activer la détection d'intrusion intégrée à OPNsense (Services > Intrusion Detection)

## Auteure

**Fatma Benmaaouia** – étudiante en ingénierie informatique (Systèmes et Réseaux), ISI Kef, Université de Jendouba
GitHub : [benmaaouiafatma23-commits](https://github.com/benmaaouiafatma23-commits)