# [002_NTP] Client Linux (Ubuntu) : déploiement NTP avec chrony
 
| | |
|---|---|
| Hôte | `ntp-cli-lin` |
| OS | Ubuntu Server 26.04.1 LTS (noyau 7.0.0-43-generic) |
| IP | `10.229.38.104/20` |
| Hyperviseur | Proxmox (KVM / QEMU) |
| Démon NTP | `chrony` 4.8 (piloté avec `chronyc`) |
| Serveur NTP principal | `NTP-SRV-LIN` (Debian 13, ntpsec) : `10.229.38.101` |
| Serveur NTP secondaire | `10.229.38.103` (Windows Server) |
| Fuseau horaire | `Europe/Zurich` |
| Date | 19.11.2026 |
 
**Convention de ce document :** pour chaque étape, le bloc **Entrée** contient les commandes à saisir et le bloc **Sortie** le résultat obtenu. Chaque commande est ensuite expliquée.
 
## 0. Machines de l'infrastructure
 
| Machine | OS | IP | Rôle |
|---|---|---|---|
| NTP-SRV-LIN | Debian 13 (ntpsec) | 10.229.38.101 | Serveur NTP principal (synchronisé sur `ntp11/12/13.metas.ch`) |
| ntp-cli-lin | Ubuntu 26.04 LTS | 10.229.38.104 | Client Linux (ce document) |
| Windows | Windows Server | 10.229.38.103 | Serveur NTP secondaire / client Windows |
 
---
 
## User story #21 : Ubuntu client deployment
 
> Créer une VM Ubuntu 26.04 LTS sur Proxmox, configurer les ressources (CPU, RAM, disque) et le réseau, vérifier la connectivité avec l'infrastructure.
 
### 1. Système et ressources de la VM
 
**Entrée**
 
```bash
cat /etc/os-release | head -4
hostnamectl
nproc
free -h
lsblk
```
 
**Sortie**
 
```text
PRETTY_NAME="Ubuntu 26.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04.1 LTS (Resolute Raccoon)"
 Static hostname: ntp-cli-lin
       Icon name: computer-vm
         Chassis: vm 🖴
      Machine ID: 970fb1ddfc1746fcb7832aa362162be9
         Boot ID: fc75166bc6c04d98a98cf0eee6aa9f56
  Virtualization: kvm
Operating System: Ubuntu 26.04.1 LTS
          Kernel: Linux 7.0.0-43-generic
    Architecture: x86-64
 Hardware Vendor: QEMU
  Hardware Model: Standard PC _i440FX + PIIX, 1996_
Hardware Version: pc-i440fx-11.0
Firmware Version: rel-1.17.0-0-gb52ca86e094d-prebuilt.qemu.org
   Firmware Date: Tue 2014-04-01
    Firmware Age: 12y 7month 2w 5d
1
               total        used        free      shared  buff/cache   available
Mem:           1.6Gi       372Mi       628Mi       4.9Mi       801Mi       1.2Gi
Swap:          2.0Gi          0B       2.0Gi
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
loop0                       7:0    0 66.8M  1 loop /snap/core24/1643
loop1                       7:1    0  1.5M  1 loop /snap/hwctl/123
loop2                       7:2    0 50.1M  1 loop /snap/snapd/27710
loop3                       7:3    0  1.5M  1 loop /snap/hwctl/131
sda                         8:0    0   32G  0 disk
├─sda1                      8:1    0    1M  0 part
├─sda2                      8:2    0    2G  0 part /boot
└─sda3                      8:3    0   30G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0   15G  0 lvm  /
sr0                        11:0    1  2.7G  1 rom
```
 
**Explication des commandes**
 
- `cat /etc/os-release | head -4` : affiche l'identité de la distribution (les 4 premières lignes). Confirme **Ubuntu 26.04.1 LTS**.
- `hostnamectl` : affiche le nom d'hôte (`ntp-cli-lin`), le noyau, l'architecture et le type de virtualisation (`kvm`, matériel émulé par QEMU, donc une VM Proxmox).
- `nproc` : nombre de processeurs virtuels disponibles (**1 vCPU**).
- `free -h` : mémoire en format lisible (**~1.6 Gi** visibles, swap 2 Gi).
- `lsblk` : disques et partitions (**32 Go**, dont 15 Go alloués au volume LVM racine `/`). Les `loop*` sont des paquets snap montés.

| Ressource | Valeur |
|---|---|
| CPU | 1 vCPU |
| RAM | ~2 Go (1.6 Gi visibles) |
| Disque | 32 Go (`/` : 15 Go en LVM, `/boot` : 2 Go) |
 
### 2. Configuration réseau
 
**Entrée**
 
```bash
ip -br a
ip route
resolvectl status
```
 
**Sortie**
 
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens18            UP             10.229.38.104/20 fe80::be24:11ff:fe73:e77f/64
default via 10.229.32.1 dev ens18 proto static
10.229.32.0/20 dev ens18 proto kernel scope link src 10.229.38.104
Global
         Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
  resolv.conf mode: stub
 
Link 2 (ens18)
    Current Scopes: DNS
         Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
Current DNS Server: 10.229.60.22
       DNS Servers: 10.229.60.22
     Default Route: yes
```
 
**Explication des commandes**
 
- `ip -br a` : liste les interfaces et leurs adresses (format court). `ens18` est `UP` avec `10.229.38.104/20`.
- `ip route` : affiche la table de routage. La passerelle par défaut est `10.229.32.1`.
- `resolvectl status` : affiche les serveurs DNS réellement utilisés (`10.229.60.22`).
| Paramètre | Valeur |
|---|---|
| Interface | `ens18` |
| Adresse | `10.229.38.104/20` |
| Passerelle | `10.229.32.1` |
| DNS | `10.229.60.22` |
 
### 3. Connectivité avec l'infrastructure
 
**Entrée**
 
```bash
ping -c 4 10.229.32.1
ping -c 4 10.229.38.101
ping -c 4 10.229.38.103
```
 
**Sortie**
 
```text
PING 10.229.32.1 (10.229.32.1) 56(84) bytes of data.
64 bytes from 10.229.32.1: icmp_seq=1 ttl=255 time=0.463 ms
64 bytes from 10.229.32.1: icmp_seq=2 ttl=255 time=0.438 ms
64 bytes from 10.229.32.1: icmp_seq=3 ttl=255 time=0.397 ms
64 bytes from 10.229.32.1: icmp_seq=4 ttl=255 time=0.619 ms
 
--- 10.229.32.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3078ms
rtt min/avg/max/mdev = 0.397/0.479/0.619/0.084 ms
PING 10.229.38.101 (10.229.38.101) 56(84) bytes of data.
64 bytes from 10.229.38.101: icmp_seq=1 ttl=64 time=0.422 ms
64 bytes from 10.229.38.101: icmp_seq=2 ttl=64 time=0.646 ms
64 bytes from 10.229.38.101: icmp_seq=3 ttl=64 time=0.507 ms
64 bytes from 10.229.38.101: icmp_seq=4 ttl=64 time=0.473 ms
 
--- 10.229.38.101 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3064ms
rtt min/avg/max/mdev = 0.422/0.512/0.646/0.083 ms
PING 10.229.38.103 (10.229.38.103) 56(84) bytes of data.
64 bytes from 10.229.38.103: icmp_seq=1 ttl=128 time=0.883 ms
64 bytes from 10.229.38.103: icmp_seq=2 ttl=128 time=1.40 ms
64 bytes from 10.229.38.103: icmp_seq=3 ttl=128 time=1.36 ms
64 bytes from 10.229.38.103: icmp_seq=4 ttl=128 time=1.16 ms
 
--- 10.229.38.103 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3019ms
rtt min/avg/max/mdev = 0.883/1.198/1.398/0.203 ms
```
 
**Explication des commandes**
 
- `ping -c 4 <IP>` : envoie 4 requêtes ICMP et mesure le temps de réponse. Résultat : **0 % de perte** vers la passerelle (`10.229.32.1`), le serveur NTP (`10.229.38.101`) et la machine Windows (`10.229.38.103`).
### Critères d'acceptation #21
 
- [x] La VM Ubuntu est installée et fonctionne
- [x] Le client a une configuration réseau valide (`10.229.38.104/20`, passerelle `10.229.32.1`, DNS `10.229.60.22`)
- [x] Le client communique avec les machines requises de l'infrastructure (0 % de perte)
---
 
## User story #9 : Linux client, install NTP and run it as a service
 
> Installer le démon NTP (chrony), désactiver les mécanismes concurrents (`systemd-timesyncd`), l'activer au démarrage et le démarrer. Le service doit être `active`, `enabled` et survivre à un reboot.
 
### 1. Installation de chrony
 
**Entrée**
 
```bash
systemctl is-active systemd-timesyncd
systemctl is-enabled systemd-timesyncd
sudo apt update
sudo apt install -y chrony tcpdump
```
 
**Sortie**
 
```text
inactive
not-found
Hit:1 http://ch.archive.ubuntu.com/ubuntu resolute InRelease
Hit:2 http://ch.archive.ubuntu.com/ubuntu resolute-updates InRelease
Hit:3 http://ch.archive.ubuntu.com/ubuntu resolute-backports InRelease
Hit:4 http://security.ubuntu.com/ubuntu resolute-security InRelease
1 package can be upgraded. Run 'apt list --upgradable' to see it.
chrony is already the newest version (4.8-2ubuntu1).
tcpdump is already the newest version (4.99.6-1).
The following package was automatically installed and is no longer required:
  python3-ntp
Use 'sudo apt autoremove' to remove it.
 
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 1
```
 
**Explication des commandes**
 
- `systemctl is-active systemd-timesyncd` / `is-enabled systemd-timesyncd` : état du client NTP intégré à systemd avant toute modification. Ici `inactive` et `not-found` : il n'est pas utilisé.
- `sudo apt update` : rafraîchit la liste des paquets.
- `sudo apt install -y chrony tcpdump` : installe le démon NTP `chrony` (`-y` = confirmation automatique) et `tcpdump`, utilisé pour les preuves de l'issue #16. Les paquets étaient déjà installés (`already the newest version`).
### 2. Désactivation du mécanisme concurrent
 
**Entrée**
 
```bash
sudo systemctl disable --now systemd-timesyncd
sudo systemctl mask systemd-timesyncd
```
 
**Sortie**
 
```text
Removed '/etc/systemd/system/dbus-org.freedesktop.timesync1.service'.
Removed '/etc/systemd/system/sysinit.target.wants/systemd-timesyncd.service'.
Failed to stop systemd-timesyncd.service: Unit systemd-timesyncd.service not loaded.
Unit systemd-timesyncd.service does not exist, proceeding anyway.
Created symlink '/etc/systemd/system/systemd-timesyncd.service' → '/dev/null'.
```
 
**Explication des commandes**
 
- `systemctl disable --now systemd-timesyncd` : retire le service du démarrage (`disable`) et l'arrête (`--now`). Le message `not loaded` est normal : il n'était déjà plus chargé.
- `systemctl mask systemd-timesyncd` : lie le service à `/dev/null`, ce qui l'empêche de démarrer, même par dépendance. Cela garantit qu'il ne rentrera pas en conflit avec chrony.
### 3. Activation et démarrage de chrony
 
**Entrée**
 
```bash
sudo systemctl enable --now chrony
```
 
**Sortie**
 
```text
Synchronizing state of chrony.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable chrony
```
 
**Explication de la commande**
 
- `systemctl enable --now chrony` : active le démarrage automatique au boot (`enable`) et lance le service immédiatement (`--now`).
### 4. Vérifications
 
**Entrée**
 
```bash
chronyd --version
systemctl status chrony --no-pager
systemctl is-active chrony
systemctl is-enabled chrony
systemctl is-active systemd-timesyncd
systemctl is-enabled systemd-timesyncd
timedatectl | grep -E "synchronized|NTP service"
```
 
**Sortie**
 
```text
chronyd (chrony) version 4.8 (+CMDMON +REFCLOCK +RTC +PRIVDROP +SCFILTER +SIGND +NTS +SECHASH +IPV6 -DEBUG)
● chrony.service - chrony, an NTP client/server
     Loaded: loaded (/usr/lib/systemd/system/chrony.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-11-19 17:11:12 CET; 3min 27s ago
 Invocation: b1b3ce503db8434ca0ff58844b6cd57f
       Docs: man:chronyd(8)
             man:chronyc(1)
             man:chrony.conf(5)
   Main PID: 14186 (chronyd-starter)
      Tasks: 3 (limit: 1920)
     Memory: 1.5M (peak: 2.1M)
        CPU: 49ms
     CGroup: /system.slice/chrony.service
             ├─14186 /bin/sh /usr/lib/systemd/scripts/chronyd-starter.sh -n -F 1
             ├─14198 /usr/sbin/chronyd -n -F 1
             └─14199 /usr/sbin/chronyd -n -F 1
 
Nov 19 17:11:12 ntp-cli-lin systemd[1]: Starting chrony.service - chrony, an NTP client/server...
Nov 19 17:11:12 ntp-cli-lin chronyd[14198]: chronyd version 4.8 starting (+CMDMON +REFCLOCK +RTC +PRIVDROP +SCFILTER +SIGND +NTS +SECHASH +IPV6 -DEBUG)
Nov 19 17:11:12 ntp-cli-lin chronyd[14198]: Frequency 10.459 +/- 0.230 ppm read from /var/lib/chrony/chrony.drift
Nov 19 17:11:12 ntp-cli-lin chronyd[14198]: Loaded seccomp filter (level 1)
Nov 19 17:11:12 ntp-cli-lin systemd[1]: Started chrony.service - chrony, an NTP client/server.
Nov 19 17:11:16 ntp-cli-lin chronyd[14198]: Selected source 10.229.38.101
Nov 19 17:14:21 ntp-cli-lin chronyd[14198]: System clock was stepped by -0.000003 seconds
active
enabled
inactive
masked
System clock synchronized: yes
              NTP service: active
```
 
**Explication des commandes**
 
- `chronyd --version` : version du démon (**4.8**).
- `systemctl status chrony --no-pager` : état détaillé du service : `enabled` (démarrage au boot) et `active (running)`. Le journal montre la sélection de `10.229.38.101`.
- `systemctl is-active chrony` / `is-enabled chrony` : réponse courte `active` / `enabled`.
- `systemctl is-active systemd-timesyncd` / `is-enabled systemd-timesyncd` : `inactive` / `masked`, il ne peut donc plus entrer en conflit.
- `timedatectl | grep -E "synchronized|NTP service"` : `System clock synchronized: yes` (horloge synchronisée) et `NTP service: active`.
### 5. Test de survie au reboot
 
**Entrée**
 
```bash
sudo reboot
# reconnexion SSH : ssh cpnv@10.229.38.104
systemctl is-active chrony
systemctl is-enabled chrony
chronyc tracking
```
 
**Sortie**
 
```text
active
enabled
Reference ID    : 0AE52665 (10.229.38.101)
Stratum         : 3
Ref time (UTC)  : Thu Nov 19 16:15:16 2026
System time     : 0.000000043 seconds fast of NTP time
Last offset     : -0.000040971 seconds
RMS offset      : 0.000040971 seconds
Frequency       : 10.508 ppm fast
Residual freq   : -4.949 ppm
Skew            : 0.447 ppm
Root delay      : 0.008481344 seconds
Root dispersion : 0.016142653 seconds
Update interval : 2.0 seconds
Leap status     : Normal
```
 
**Explication des commandes**
 
- `sudo reboot` : redémarre la VM pour vérifier que le service repart seul.
- `systemctl is-active chrony` / `is-enabled chrony` : après le reboot, le service est `active` et `enabled`.
- `chronyc tracking` : état de la synchronisation. `Reference ID 0AE52665 (10.229.38.101)` indique la source utilisée, `Stratum 3` est le stratum du client (serveur = 2), `System time` est l'écart à l'heure NTP (43 ns) et `Leap status : Normal` signifie que l'horloge est synchronisée.
### Critères d'acceptation #9
 
- [x] chrony est installé (version 4.8)
- [x] `systemd-timesyncd` est désactivé et masqué (aucun conflit)
- [x] `systemctl status chrony` : `active` et `enabled`
- [x] Le service survit à un reboot
---
 
## User story #10 : Linux client, configure the NTP file
 
> Obtenir un fichier de configuration propre qui ne contient que nos serveurs : supprimer les anciennes sources, déclarer nos serveurs avec `iburst`, retirer toute trace de test, configurer la journalisation (`driftfile`, `logdir`/`log`).
 
### 1. Fuseau horaire et sauvegarde
 
**Entrée**
 
```bash
sudo timedatectl set-timezone Europe/Zurich
sudo cp -a /etc/chrony/chrony.conf /etc/chrony/chrony.conf.bak
```
 
**Sortie**
 
```text
(aucune sortie : les deux commandes s'exécutent sans erreur)
```
 
**Explication des commandes**
 
- `timedatectl set-timezone Europe/Zurich` : règle le fuseau horaire sur `Europe/Zurich`. L'heure UTC reste la référence de NTP, seul l'affichage change.
- `cp -a ... chrony.conf.bak` : sauvegarde le fichier d'origine avant modification (`-a` conserve les droits et dates). La sauvegarde est ensuite déplacée hors de `/etc/chrony` pour ne pas laisser de traces dans le dossier de configuration.
### 2. Suppression des anciennes sources et déclaration de nos serveurs
 
**Entrée**
 
```bash
# Supprimer les anciennes sources (pool/server/peer) et le sourcedir DHCP
sudo sed -i -E '/^[[:space:]]*(pool|server|peer)[[:space:]]/d; \|^[[:space:]]*sourcedir /run/chrony-dhcp|d' /etc/chrony/chrony.conf
 
# Déclarer uniquement nos serveurs
sudo mkdir -p /etc/chrony/sources.d
sudo tee /etc/chrony/sources.d/local-ntp.sources > /dev/null <<'EOF'
server 10.229.38.101 iburst prefer minpoll 4 maxpoll 6
server 10.229.38.103 iburst minpoll 4 maxpoll 6
EOF
 
# Faire lire le dossier sources.d par chrony
echo 'sourcedir /etc/chrony/sources.d' | sudo tee -a /etc/chrony/chrony.conf
 
# Déplacer les sauvegardes hors de /etc/chrony et supprimer le fichier résiduel
sudo mkdir -p /root/chrony-backups
sudo mv /etc/chrony/chrony.conf.bak* /root/chrony-backups/
sudo rm /etc/chrony/conf.d/ntp.conf
 
# Redémarrer et forcer la resynchronisation
sudo systemctl restart chrony
sleep 5
sudo chronyc burst 4/4
sleep 5
sudo chronyc makestep
```
 
**Sortie**
 
```text
sourcedir /etc/chrony/sources.d
200 OK
200 OK
```
 
**Explication des commandes**
 
- `sed -i -E '/.../d'` : supprime de `chrony.conf` toutes les lignes `pool`, `server` et `peer` (anciennes sources) ainsi que `sourcedir /run/chrony-dhcp` (sources reçues par DHCP).
- Fichier `/etc/chrony/sources.d/local-ntp.sources` : contient **uniquement nos serveurs**. Directives :
  - `server <IP>` : déclare un serveur NTP.
  - `iburst` : envoie une salve de paquets au démarrage pour se synchroniser plus vite.
  - `prefer` : `10.229.38.101` est le serveur principal, choisi en priorité.
  - `minpoll 4 maxpoll 6` : intervalle d'interrogation entre 16 s (2⁴) et 64 s (2⁶).
- `echo 'sourcedir ...' | sudo tee -a` : ajoute la ligne `sourcedir /etc/chrony/sources.d` à la fin de `chrony.conf`, pour que chrony lise nos sources. Sans elle, aucun serveur n'est utilisé.
- `mv ... /root/chrony-backups/` et `rm /etc/chrony/conf.d/ntp.conf` : retirent les sauvegardes et un fichier résiduel (une ligne `#server ...` commentée) qui sont des traces de test.
- `systemctl restart chrony` : redémarre le service pour qu'il relise la configuration.
- `chronyc burst 4/4` : envoie une salve de 4 requêtes à chaque source (`200 OK` = commande acceptée).
- `chronyc makestep` : force l'horloge à se recaler immédiatement si un écart existe.
### 3. Vérification du fichier de configuration
 
**Entrée**
 
```bash
grep -vE '^\s*(#|$)' /etc/chrony/chrony.conf
cat /etc/chrony/sources.d/local-ntp.sources
grep -rEn '^\s*(pool|server|peer|sourcedir|confdir)' /etc/chrony/chrony.conf /etc/chrony/conf.d /etc/chrony/sources.d/local-ntp.sources
```
 
**Sortie**
 
```text
driftfile /var/lib/chrony/chrony.drift
logdir /var/log/chrony
log tracking measurements statistics
makestep 1.0 3
rtcsync
sourcedir /etc/chrony/sources.d
server 10.229.38.101 iburst prefer minpoll 4 maxpoll 6
server 10.229.38.103 iburst minpoll 4 maxpoll 6
/etc/chrony/chrony.conf:13:sourcedir /etc/chrony/sources.d
/etc/chrony/sources.d/local-ntp.sources:1:server 10.229.38.101 iburst prefer minpoll 4 maxpoll 6
/etc/chrony/sources.d/local-ntp.sources:2:server 10.229.38.103 iburst minpoll 4 maxpoll 6
```
 
**Explication des commandes**
 
- `grep -vE '^\s*(#|$)' chrony.conf` : affiche le fichier sans les lignes vides ni les commentaires, donc uniquement la configuration réellement active :
  - `driftfile` : fichier où chrony mémorise la dérive de l'horloge.
  - `logdir` et `log tracking measurements statistics` : journalisation dans `/var/log/chrony`.
  - `makestep 1.0 3` : autorise un recalage brutal de l'horloge si l'écart dépasse 1 s, pendant les 3 premières mises à jour.
  - `rtcsync` : synchronise l'horloge matérielle (RTC).
  - `sourcedir` : dossier des sources.
- `cat local-ntp.sources` : affiche nos deux serveurs.
- `grep -rEn ... ` : cherche toutes les lignes `pool|server|peer|sourcedir|confdir` actives. Seuls `sourcedir` et nos 2 serveurs apparaissent : **aucune source Ubuntu ou Debian**, aucune ligne de test.
### 4. Vérification de la synchronisation
 
**Entrée**
 
```bash
sudo systemctl restart chrony; sleep 60
timedatectl | grep -E "synchronized|NTP service"
sudo chronyc sources -v
sudo chronyc sourcestats
chronyc tracking
```
 
**Sortie**
 
```text
System clock synchronized: yes
              NTP service: active
 
  .-- Source mode  '^' = server, '=' = peer, '#' = local clock.
 / .- Source state '*' = current best, '+' = combined, '-' = not combined,
| /             'x' = may be in error, '~' = too variable, '?' = unusable.
||                                                 .- xxxx [ yyyy ] +/- zzzz
||      Reachability register (octal) -.           |  xxxx = adjusted offset,
||      Log2(Polling interval) --.      |          |  yyyy = measured offset,
||                                \     |          |  zzzz = estimated error.
||                                 |    |           \
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* 10.229.38.101                 2   4    17     8    +23us[  +14us] +/-   23ms
^- 10.229.38.103                 3   4    17     8  -1049us[-1049us] +/-   39ms
Name/IP Address            NP  NR  Span  Frequency  Freq Skew  Offset  Std Dev
==============================================================================
10.229.38.101               4   3     6     -9.029    221.531    -68us    30us
10.229.38.103               4   3     6    +16.750    250.451   -958us    39us
Reference ID    : 0AE52665 (10.229.38.101)
Stratum         : 3
Ref time (UTC)  : Thu Nov 19 16:17:32 2026
System time     : 0.000000000 seconds fast of NTP time
Last offset     : -0.000008466 seconds
RMS offset      : 0.000008466 seconds
Frequency       : 10.508 ppm fast
Residual freq   : -9.029 ppm
Skew            : 0.482 ppm
Root delay      : 0.008836323 seconds
Root dispersion : 0.018217081 seconds
Update interval : 1.8 seconds
Leap status     : Normal
```
 
**Explication des commandes**
 
- `sleep 60` : le drapeau « synchronisé » du noyau n'apparaît qu'une à deux minutes après un redémarrage de chrony.
- `timedatectl | grep ...` : `System clock synchronized: yes`, `NTP service: active`.
- `chronyc sources -v` : liste les sources. `^` = serveur ; `*` = source actuellement choisie (`10.229.38.101`) ; `-` = source valide mais non combinée (`10.229.38.103`, secours) ; `Reach 17` (octal) = les dernières requêtes ont toutes abouti.
- `chronyc sourcestats` : statistiques par source (nombre d'échantillons `NP`, décalage `Offset` et écart-type `Std Dev`).
- `chronyc tracking` : synchronisation du système (voir #9). `Leap status : Normal`.
### 5. Journalisation
 
**Entrée**
 
```bash
sudo ls -l /var/log/chrony/ /var/lib/chrony/
sudo tail -n 5 /var/log/chrony/tracking.log
journalctl -u chrony --no-pager -n 15
```
 
**Sortie**
 
```text
/var/lib/chrony/:
total 4
-rw-r--r-- 1 _chrony _chrony 42 Nov 19 17:17 chrony.drift
 
/var/log/chrony/:
total 16
-rw-r--r-- 1 _chrony _chrony 4247 Nov 19 17:17 measurements.log
-rw-r--r-- 1 _chrony _chrony 2691 Nov 19 17:17 statistics.log
-rw-r--r-- 1 _chrony _chrony 3696 Nov 19 17:17 tracking.log
   Date (UTC) Time     IP Address   St   Freq ppm   Skew ppm     Offset L Co  Offset sd Rem. corr. Root delay Root disp. Max. error
===================================================================================================================================
2026-11-19 16:17:27 0.0.0.0          0     10.508      0.447  0.000e+00 ?  0  0.000e+00 -1.579e-17  1.000e+00  1.000e+00  1.500e+00
2026-11-19 16:17:31 10.229.38.101    3     10.508      0.447 -2.289e-05 N  1  3.075e-05 -6.998e-12  8.628e-03  1.811e-02  1.500e+00
2026-11-19 16:17:33 10.229.38.101    3     10.508      0.482 -8.466e-06 N  1  3.274e-05 -2.663e-09  8.836e-03  1.814e-02  2.247e-02
Nov 19 17:15:34 ntp-cli-lin systemd[1]: Started chrony.service - chrony, an NTP client/server.
Nov 19 17:15:39 ntp-cli-lin chronyd[1131]: System clock was stepped by -0.000000 seconds
Nov 19 17:17:27 ntp-cli-lin chronyd[1131]: chronyd exiting
Nov 19 17:17:27 ntp-cli-lin systemd[1]: Stopping chrony.service - chrony, an NTP client/server...
Nov 19 17:17:27 ntp-cli-lin systemd[1]: chrony.service: Deactivated successfully.
Nov 19 17:17:27 ntp-cli-lin systemd[1]: Stopped chrony.service - chrony, an NTP client/server.
Nov 19 17:17:27 ntp-cli-lin systemd[1]: Starting chrony.service - chrony, an NTP client/server...
Nov 19 17:17:27 ntp-cli-lin chronyd[1264]: chronyd version 4.8 starting (+CMDMON +REFCLOCK +RTC +PRIVDROP +SCFILTER +SIGND +NTS +SECHASH +IPV6 -DEBUG)
Nov 19 17:17:27 ntp-cli-lin chronyd[1264]: Frequency 10.508 +/- 0.447 ppm read from /var/lib/chrony/chrony.drift
Nov 19 17:17:27 ntp-cli-lin chronyd[1264]: Loaded seccomp filter (level 1)
Nov 19 17:17:27 ntp-cli-lin chronyd[1264]: Added source 10.229.38.101
Nov 19 17:17:27 ntp-cli-lin systemd[1]: Started chrony.service - chrony, an NTP client/server.
Nov 19 17:17:27 ntp-cli-lin chronyd[1264]: Added source 10.229.38.103
Nov 19 17:17:31 ntp-cli-lin chronyd[1264]: Selected source 10.229.38.101
Nov 19 17:17:37 ntp-cli-lin chronyd[1264]: System clock was stepped by 0.000005 seconds
```
 
**Explication des commandes**
 
- `ls -l /var/log/chrony/ /var/lib/chrony/` : confirme l'existence du `driftfile` (`chrony.drift`) et des journaux `measurements.log`, `statistics.log` et `tracking.log`.
- `tail -n 5 tracking.log` : dernières lignes du journal de suivi (date, source, décalage `Offset`).
- `journalctl -u chrony --no-pager -n 15` : 15 dernières lignes du journal systemd du service : `Added source` pour nos 2 serveurs, puis `Selected source 10.229.38.101`.
### Critères d'acceptation #10
 
- [x] Anciennes sources (pools Ubuntu, DHCP) supprimées
- [x] Seuls nos serveurs sont déclarés (`10.229.38.101` en `prefer`, `10.229.38.103`), avec `iburst`
- [x] Aucune trace de test (fichier résiduel `conf.d/ntp.conf` supprimé, sauvegardes déplacées)
- [x] Journalisation configurée (`driftfile`, `logdir`, `log tracking measurements statistics`)
- [ ] Revue par les pairs du fichier (en attente)
---
 
## User story #16 : Proof of client
 
> Prouver que le client parle réellement à notre serveur : capture réseau UDP/123, associations côté serveur, archivage des captures et sorties.
 
### 1. Côté client : capture réseau et statistiques
 
**Entrée** (terminal 1)
 
```bash
sudo tcpdump -n udp port 123
```
 
**Entrée** (terminal 2, pendant la capture)
 
```bash
sudo chronyc burst 4/4
sudo chronyc sources
sudo chronyc ntpdata 10.229.38.101
sudo chronyc ntpdata 10.229.38.103
sudo chronyc activity
```
 
**Sortie** (terminal 1, `Ctrl+C` pour arrêter)
 
```text
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on ens18, link-type EN10MB (Ethernet), snapshot length 262144 bytes
17:17:49.599545 IP 10.229.38.104.45857 > 10.229.38.101.123: NTPv4, Client, length 48
17:17:49.600419 IP 10.229.38.101.123 > 10.229.38.104.45857: NTPv4, Server, length 48
17:17:49.866796 IP 10.229.38.104.36884 > 10.229.38.103.123: NTPv4, Client, length 48
17:17:49.868354 IP 10.229.38.103.123 > 10.229.38.104.36884: NTPv3, Server, length 48
17:18:05.814219 IP 10.229.38.104.38729 > 10.229.38.101.123: NTPv4, Client, length 48
17:18:05.814769 IP 10.229.38.101.123 > 10.229.38.104.38729: NTPv4, Server, length 48
17:18:06.155552 IP 10.229.38.104.50706 > 10.229.38.103.123: NTPv4, Client, length 48
17:18:06.156848 IP 10.229.38.103.123 > 10.229.38.104.50706: NTPv3, Server, length 48
^C
8 packets captured
8 packets received by filter
0 packets dropped by kernel
```
 
**Sortie** (terminal 2)
 
```text
200 OK
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* 10.229.38.101                 2   4    77     2   -809ns[  +16us] +/-   23ms
^- 10.229.38.103                 3   4    77     1  -1009us[-1009us] +/-   39ms
Remote address  : 10.229.38.101 (0AE52665)
Remote port     : 123
Local address   : 10.229.38.104 (0AE52668)
Leap status     : Normal
Version         : 4
Mode            : Server
Stratum         : 2
Poll interval   : 4 (16 seconds)
Precision       : -23 (0.000000119 seconds)
Root delay      : 0.008072 seconds
Root dispersion : 0.018585 seconds
Reference ID    : C3B01ACD ()
Reference time  : Thu Nov 19 16:01:28 2026
Offset          : -0.000016429 seconds
Peer delay      : 0.000431693 seconds
Peer dispersion : 0.000000184 seconds
Response time   : 0.000108845 seconds
Jitter asymmetry: +0.00
NTP tests       : 111 111 1111
Interleaved     : No
Authenticated   : No
TX timestamping : Kernel
RX timestamping : Kernel
Total TX        : 6
Total RX        : 6
Total valid RX  : 6
Total good RX   : 6
Total kernel TX : 6
Total kernel RX : 6
Total HW TX     : 0
Total HW RX     : 0
Remote address  : 10.229.38.103 (0AE52667)
Remote port     : 123
Local address   : 10.229.38.104 (0AE52668)
Leap status     : Normal
Version         : 3
Mode            : Server
Stratum         : 3
Poll interval   : 4 (16 seconds)
Precision       : -23 (0.000000119 seconds)
Root delay      : 0.008209 seconds
Root dispersion : 0.034393 seconds
Reference ID    : 9C6AD630 ()
Reference time  : Thu Nov 19 16:17:07 2026
Offset          : +0.001009320 seconds
Peer delay      : 0.001277356 seconds
Peer dispersion : 0.000000229 seconds
Response time   : 0.000011300 seconds
Jitter asymmetry: +0.00
NTP tests       : 111 111 1111
Interleaved     : No
Authenticated   : No
TX timestamping : Kernel
RX timestamping : Kernel
Total TX        : 6
Total RX        : 6
Total valid RX  : 6
Total good RX   : 6
Total kernel TX : 6
Total kernel RX : 6
Total HW TX     : 0
Total HW RX     : 0
200 OK
0 sources online
0 sources offline
2 sources doing burst (return to online)
0 sources doing burst (return to offline)
0 sources with unknown address
```
 
**Explication des commandes**
 
- `tcpdump -n udp port 123` : capture le trafic NTP (UDP/123) sans résolution de noms (`-n`), pour voir les IP sources et destinations. Chaque échange est une paire : une requête `Client` de `10.229.38.104` vers le serveur, puis la réponse `Server` quelques centaines de microsecondes plus tard. Les deux serveurs répondent (`.103` répond en NTPv3, comportement de Windows).
- `chronyc burst 4/4` : force l'envoi de 4 requêtes à chaque source, ce qui génère du trafic visible dans la capture.
- `chronyc sources` : liste les sources avec leur état (`^*` = source choisie, `Reach 77` = réponses reçues).
- `chronyc ntpdata <IP>` : détail des échanges avec un serveur : `Local address` / `Remote address` (IP visibles), `Mode : Server`, et surtout `Total TX : 6` / `Total RX : 6` (6 requêtes envoyées, 6 réponses valides reçues).
- `chronyc activity` : nombre de sources en ligne ; ici, les 2 sources sont en salve (`burst`).
### 2. Côté serveur `NTP-SRV-LIN` (10.229.38.101, ntpsec)
 
Le serveur utilise `ntpsec` (et non chrony) : on utilise donc `ntpq` à la place de `chronyc clients`.
 
**Entrée**
 
```bash
systemctl is-active chrony ntpsec ntp
sudo ntpq -c peers
sudo tcpdump -n -c 10 udp port 123 and host 10.229.38.104
sudo ntpq -c mrulist
grep -vE '^\s*(#|$)' /etc/ntpsec/ntp.conf
sudo ss -ulnp | grep ':123'
```
 
**Sortie**
 
```text
inactive
active
active
     remote                                   refid      st t when poll reach   delay   offset   jitter
=======================================================================================================
+ntp11.metas.ch                          .PZF.            1 u   93  128  377   8.0612   0.2742   0.7013
+ntp12.metas.ch                          .PZF.            1 u   38  128  377   8.2871   1.1136   0.4114
*ntp13.metas.ch                          .PZF.            1 u   16  128  377   8.1110   0.5067   1.0346
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on ens18, link-type EN10MB (Ethernet), snapshot length 262144 bytes
17:19:39.019430 IP 10.229.38.104.36664 > 10.229.38.101.123: NTPv4, Client, length 48
17:19:39.019628 IP 10.229.38.101.123 > 10.229.38.104.36664: NTPv4, Server, length 48
17:19:55.120223 IP 10.229.38.104.43004 > 10.229.38.101.123: NTPv4, Client, length 48
17:19:55.120371 IP 10.229.38.101.123 > 10.229.38.104.43004: NTPv4, Server, length 48
^C
4 packets captured
4 packets received by filter
0 packets dropped by kernel
Ctrl-C will stop MRU retrieval and display partial results.
 lstint avgint rstr r m v  count    score   drop rport remote address
=====================================================================
      0     32    0 . 6 2     98    0.100      0 34360 localhost
     11     35   80 . 3 4     92    0.068      0 33756 10.229.38.104
     17     87   c0 . 4 4     37    0.050      0   123 ntp12.metas.ch
     80     85   c0 . 4 4     37    0.050      0   123 ntp11.metas.ch
    124     87   c0 . 4 4     36    0.050      0   123 ntp13.metas.ch
# Collected 5 slots in 0.001 seconds
# Processed 5 slots in 0.025 seconds
# Used 23 megabytes of memory
driftfile /var/lib/ntpsec/ntp.drift
leapfile /usr/share/zoneinfo/leap-seconds.list
statsdir /var/log/ntpsec/
statistics loopstats peerstats clockstats
filegen loopstats file loopstats type day enable
filegen peerstats file peerstats type day enable
filegen clockstats file clockstats type day enable
tos maxclock 11
tos minclock 3 minsane 2
restrict default ignore
restrict source nomodify noquery
restrict 127.0.0.1
restrict ::1
server ntp11.metas.ch
server ntp12.metas.ch
server ntp13.metas.ch
restrict 10.229.38.96 mask 255.255.255.240 nomodify nopeer
UNCONN 0      0                          10.229.38.101:123       0.0.0.0:*    users:(("ntpd",pid=7598,fd=19))
UNCONN 0      0                              127.0.0.1:123       0.0.0.0:*    users:(("ntpd",pid=7598,fd=18))
UNCONN 0      0                                0.0.0.0:123       0.0.0.0:*    users:(("ntpd",pid=7598,fd=17))
UNCONN 0      0      [fe80::be24:11ff:fec4:bc53]%ens18:123          [::]:*    users:(("ntpd",pid=7598,fd=21))
UNCONN 0      0                                  [::1]:123          [::]:*    users:(("ntpd",pid=7598,fd=20))
UNCONN 0      0                                   [::]:123          [::]:*    users:(("ntpd",pid=7598,fd=16))
```
 
**Explication des commandes**
 
- `systemctl is-active chrony ntpsec ntp` : identifie le démon du serveur. Les trois valeurs sont dans l'ordre : `chrony` inactif, `ntpsec` actif, `ntp` actif (alias de ntpsec). Le serveur tourne donc sous **ntpsec**.
- `ntpq -c peers` : liste les **sources amont** du serveur (`ntp11/12/13.metas.ch`, stratum 1, `*` = source choisie). Elle ne montre pas les clients.
- `tcpdump -n -c 10 udp port 123 and host 10.229.38.104` : capture côté serveur uniquement les échanges avec le client Linux (`-c 10` s'arrête après 10 paquets). Les mêmes paquets que côté client apparaissent : la preuve est visible des deux côtés.
- `ntpq -c mrulist` : liste des clients récemment vus par le serveur (équivalent de `chronyc clients` ou de l'ancien `monlist`). La ligne `10.229.38.104` (mode `3` = client, version `4`, `count 92` paquets, intervalle moyen `35` s) prouve que le client Linux est connu du serveur. `localhost` correspond à la commande `ntpq` elle-même, les lignes `metas.ch` sont les sources amont du serveur.
- `grep -vE ... /etc/ntpsec/ntp.conf` : configuration active du serveur : `restrict default ignore` bloque tout par défaut, puis `restrict 10.229.38.96 mask 255.255.255.240 nomodify nopeer` autorise le sous-réseau `10.229.38.96` à `.111` (contient `.103` et `.104`) à interroger le serveur. `statistics` / `filegen` activent les statistiques dans `/var/log/ntpsec/`.
- `ss -ulnp | grep ':123'` : confirme que `ntpd` écoute en UDP sur le port 123, dont `10.229.38.101:123`.
### Critères d'acceptation #16 (client Linux)
 
- [x] Capture réseau UDP/123 montrant les échanges client ↔ serveur, avec IP source et destination visibles (côté client et côté serveur)
- [x] Serveur : le client `10.229.38.104` apparaît dans `ntpq -c mrulist`
- [x] Client : `chronyc ntpdata` montre 6 requêtes envoyées / 6 réponses valides pour `.101`
- [x] Captures et sorties archivées dans l'issue
---
 
## Récapitulatif
 
| User story | Statut |
|---|---|
| #21 Ubuntu client deployment | Validée |
| #9 Install NTP and run it as a service | Validée |
| #10 Configure the NTP file | Validée, en attente de revue par les pairs |
| #16 Proof of client (Linux) | Validée côté client Linux |
