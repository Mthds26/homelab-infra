# Homelab Infra

Homelab d'administration systèmes et réseaux : un mini système d'information d'entreprise virtualisé, documenté étape par étape.

## Objectifs
- Annuaire et gestion centralisée (Active Directory)
- Accès distant sécurisé (VPN)
- Supervision et alertes
- Sauvegarde et restauration
- Sécurisation (durcissement, pare-feu, segmentation)

## Architecture cible
| Rôle | Solution | VM |
|---|---|---|
| Hyperviseur | Proxmox VE ou VirtualBox | hôte |
| Pare-feu / routeur | pfSense | fw01 |
| Contrôleur de domaine | Windows Server 2022 (AD DS, DNS, DHCP) | dc01 |
| VPN | WireGuard ou OpenVPN (sur pfSense) | fw01 |
| Supervision | Zabbix + Grafana | mon01 |
| Sauvegarde | Veeam Community ou Proxmox Backup Server | bkp01 |
| Poste client | Windows 10/11 joint au domaine | pc01 |

## Plan d'adressage (exemple)
- LAN serveurs : 192.168.10.0/24
- LAN utilisateurs : 192.168.20.0/24
- VPN : 10.8.0.0/24
- DMZ / management : 192.168.99.0/24

## Avancement
- [ ] 01 - Infrastructure de base (hyperviseur, pfSense, VLAN)
- [ ] 02 - Active Directory (domaine, OU, GPO, DNS, DHCP)
- [ ] 03 - VPN
- [ ] 04 - Supervision
- [ ] 05 - Sauvegarde
- [ ] 06 - Sécurisation

Chaque dossier contient un README avec objectifs, étapes, commandes, captures et problèmes rencontrés.
