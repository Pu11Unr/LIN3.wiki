## [001_NTP] NTP Server Installation
#### Install the NTP service on the designated Linux server.
```powershell
sudo apt update
```
```powershell
#Input
sudo apt install ntpsec -Y #Si ntpsec est à installer, l'outil par défaut devra être supprimer
#Output
Installation de :
  ntpsec

Installation de dépendances :
  python3-ntp

Paquets suggérés :
  certbot  ntpsec-doc  ntpsec-ntpviz

SUPPRESSION :
  systemd-timesyncd

Sommaire :
  Mise à niveau de : 0. Installation de : 2Supprimé : 1. Non mis à jour : 0
Taille du téléchargement : 437 kB
  Espace nécessaire : 1’091 kB / 28.9 GB disponible
```
#### Ensure the NTP service is running and enabled at startup.
```powershell
#Input
sudo systemctl enable --now ntpsec #Permet d'activer automatiquement le service au démarrage
#Output
Synchronizing state of ntpsec.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable ntpsec
```
```powershell
#Input
systemctl status ntpsec --no-pager #Permet de voir si le service est "active"
#Output
ntpsec.service - Network Time Service
     Loaded: loaded (/usr/lib/systemd/system/ntpsec.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-11-11 15:24:59 CET; 57s ago
```
```powershell
#Input
systemctl is-active ntpsec #La sortie devrait être "active"
#Output
userntp@NTP-SRV-LIN:~$ systemctl is-active ntpsec
active
```
```powershell
#Input
systemctl is-enabled ntpsec #La sortie devrait être "enabled"
#Output
userntp@NTP-SRV-LIN:~$ systemctl is-enabled ntpsec
enabled
```
#### Verify that the service is listening on UDP port 123.
```powershell
#Input
sudo ss -ulnp | grep ':123'
#Output
userntp@NTP-SRV-LIN:~$ sudo ss -ulnp | grep ':123'
UNCONN 0      0                          10.229.38.101:123       0.0.0.0:*    users:(("ntpd",pid=914,fd=19))
UNCONN 0      0                              127.0.0.1:123       0.0.0.0:*    users:(("ntpd",pid=914,fd=18))
UNCONN 0      0                                0.0.0.0:123       0.0.0.0:*    users:(("ntpd",pid=914,fd=17))
UNCONN 0      0      [fe80::be24:11ff:fec4:bc53]%ens18:123          [::]:*    users:(("ntpd",pid=914,fd=21))
UNCONN 0      0                                  [::1]:123          [::]:*    users:(("ntpd",pid=914,fd=20))
UNCONN 0      0                                   [::]:123          [::]:*    users:(("ntpd",pid=914,fd=16))
```