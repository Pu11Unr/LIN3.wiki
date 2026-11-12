# Configurations de base
Machine | Nom d'hôte (Hostname) | Système d'exploitation (OS) | Version | Adresse IP | Authentification vérifiée ? | Source de temps initiale
-- | -- | -- | -- | -- | -- | --
Serveur de temps |NTP-SRV-LIN|Debian|13|10.229.38.101|Oui (ssh)|NTP (actif / non sync.) 
Client Linux |NTP-SRV-LIN|Ubuntu|26.04LTS|10.229.38.104|Oui (ssh)|NTP (actif / non sync.) 
Client Windows |NTP-SRV-WIN|WIN|2k25 base|10.229.38.103|Oui (RDP)|time.windows.com (non synchronisé actuellement)

# Serveur de temps
## Configuration adressage IP
```powershell
cd /etc/network
sudo nano interfaces
```
```powershell
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
#auto lo
#iface lo inet loopback

# The primary network interface
auto ens18
iface ens18 inet static
        address 10.229.38.101 #adresse IP choisie à partir du plan de class
        netmask 255.255.240.0
        gateway 10.229.32.1 #gateway du cpnv
        dns-nameservers 10.229.60.22 10.229.28.22 #dns du CPNV
```
```powershell
sudo systemctl restart networking
```