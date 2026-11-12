# [002_NTP] Ubuntu client deployment (Linux)

| | |
|---|---|
| Hôte | `ntp-cli-lin` |
| OS | Ubuntu Server 26.04.1 LTS (noyau 7.0.0-43-generic) |
| IP | `10.229.38.104/20` |
| Hyperviseur | Proxmox |
| Démon NTP | `systemd-timesyncd` 259.9-0ubuntu0.1 (piloté avec `timedatectl`) |
| Serveur NTP primaire | `NTP-SRV-LIN` (Debian 13) : `10.229.38.101` |
| Date | 12.11.2026 |

## 0. Machines de l'infrastructure

| Machine | Hostname | OS | IP | Authentification vérifiée | Source de temps initiale |
|---|---|---|---|---|---|
| Serveur de temps | NTP-SRV-LIN | Debian 13 | 10.229.38.101 | Oui (SSH) | NTP (actif / non sync.) |
| Client Linux | ntp-cli-lin | Ubuntu 26.04 LTS | 10.229.38.104 | Oui (SSH) | NTP (actif / non sync.) |
| Client Windows | NTP-SRV-WIN | Windows Server 2025 | 10.229.38.103 | Oui (RDP) | time.windows.com (non synchronisé) |

## 1. Machine virtuelle

```bash
nproc
free -h
lsblk
```

```
1
               total        used        free      shared  buff/cache   available
Mem:           1.6Gi       332Mi       1.2Gi       4.9Mi       225Mi       1.3Gi
Swap:          2.0Gi          0B       2.0Gi
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
loop0                       7:0    0 66.8M  1 loop /snap/core24/1643
loop1                       7:1    0  1.5M  1 loop /snap/hwctl/123
loop2                       7:2    0 50.1M  1 loop /snap/snapd/27710
sda                         8:0    0   32G  0 disk
├─sda1                      8:1    0    1M  0 part
├─sda2                      8:2    0    2G  0 part /boot
└─sda3                      8:3    0   30G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0   15G  0 lvm  /
sr0                        11:0    1  2.7G  1 rom
```

- `nproc` : nombre de vCPU (**1**).
- `free -h` : mémoire en format lisible (**~1.6 Go** disponibles pour le système).
- `lsblk` : disques et partitions (**32 Go**, dont 15 Go alloués au volume LVM racine `/`). Les `loop*` sont les paquets snap montés.

| Ressource | Valeur |
|---|---|
| CPU | 1 vCPU |
| RAM | ~2 Go (1.6 Gi visibles) |
| Disque | 32 Go (`/` : 15 Go en LVM, `/boot` : 2 Go) |

Connexion à la VM depuis le poste d'administration :

```bash
ssh cpnv@10.229.38.104
```

```
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-43-generic x86_64)
```

`ssh` ouvre une session distante chiffrée : la VM est démarrée et joignable.

## 2. Configuration réseau

```bash
ip -br a
ip route
resolvectl status
```

```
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

- `ip -br a` : interfaces et adresses IP (`ens18` = `10.229.38.104/20`).
- `ip route` : table de routage ; passerelle par défaut `10.229.32.1`.
- `resolvectl status` : serveurs DNS réellement utilisés (`10.229.60.22`). Le `nameserver 127.0.0.53` de `/etc/resolv.conf` n'est que le résolveur local `systemd-resolved`.

| Paramètre | Valeur |
|---|---|
| Interface | `ens18` |
| Adresse | `10.229.38.104/20` |
| Passerelle | `10.229.32.1` |
| DNS | `10.229.60.22` |

## 3. Connectivité avec l'infrastructure

```bash
ping -c 4 10.229.32.1
ping 10.229.38.101
ping 10.229.38.103
```

```
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 5.749/8.782/11.412/2.020 ms

4 packets transmitted, 4 received, 0% packet loss, time 3103ms
rtt min/avg/max/mdev = 0.548/0.688/0.787/0.096 ms

46 packets transmitted, 46 received, 0% packet loss, time 45113ms
rtt min/avg/max/mdev = 0.852/1.258/2.019/0.217 ms
```

`ping` envoie des requêtes ICMP et mesure la réponse. Résultat : **0 % de perte** vers la passerelle (`10.229.32.1`), le serveur NTP (`10.229.38.101`) et le client Windows (`10.229.38.103`).

## 4. Installation de systemd-timesyncd (issue #9)

Le client utilise le démon NTP intégré à systemd, `systemd-timesyncd`, piloté avec la commande `timedatectl`. Il n'est pas préinstallé sur cette image Ubuntu Server minimisée : il faut l'installer.

```bash
sudo apt update
sudo apt install -y systemd-timesyncd
```

```
Hit:1 http://ch.archive.ubuntu.com/ubuntu resolute InRelease
Hit:2 http://ch.archive.ubuntu.com/ubuntu resolute-updates InRelease
Hit:3 http://ch.archive.ubuntu.com/ubuntu resolute-backports InRelease
Hit:4 http://security.ubuntu.com/ubuntu resolute-security InRelease
1 package can be upgraded. Run 'apt list --upgradable' to see it.

Installing:
  systemd-timesyncd

Get:1 http://ch.archive.ubuntu.com/ubuntu resolute-updates/main amd64 systemd-timesyncd amd64 259.9-0ubuntu0.1 [41.2 kB]
Fetched 41.2 kB in 0s (1170 kB/s)
Selecting previously unselected package systemd-timesyncd.
Preparing to unpack .../systemd-timesyncd_259.9-0ubuntu0.1_amd64.deb ...
Unpacking systemd-timesyncd (259.9-0ubuntu0.1) ...
Setting up systemd-timesyncd (259.9-0ubuntu0.1) ...
Creating group 'systemd-timesync' with GID 986.
Creating user 'systemd-timesync' (systemd Time Synchronization) with UID 986 and GID 986.
Created symlink '/etc/systemd/system/dbus-org.freedesktop.timesync1.service' → '/usr/lib/systemd/system/systemd-timesyncd.service'.
Created symlink '/etc/systemd/system/sysinit.target.wants/systemd-timesyncd.service' → '/usr/lib/systemd/system/systemd-timesyncd.service'.
```

- `apt update` : rafraîchit la liste des paquets.
- `apt install -y systemd-timesyncd` : installe le démon (`-y` = confirmation automatique). L'installation crée l'utilisateur système `systemd-timesync` et active le service au démarrage (lien `sysinit.target.wants`).

## 5. Configuration de la synchronisation (issue #10)

### Fichier de configuration

La configuration se place dans un fichier « drop-in » qui surcharge les valeurs par défaut, sans modifier le fichier principal.

```bash
sudo mkdir -p /etc/systemd/timesyncd.conf.d
sudo tee /etc/systemd/timesyncd.conf.d/ntp.conf > /dev/null <<'EOF'
[Time]
NTP=10.229.38.101
FallbackNTP=
EOF
```

Contenu de `/etc/systemd/timesyncd.conf.d/ntp.conf` :

```conf
[Time]
NTP=10.229.38.101
FallbackNTP=
```

| Directive | Rôle |
|---|---|
| `NTP=10.229.38.101` | Source de temps unique : le serveur NTP du projet LIN3 |
| `FallbackNTP=` | Vide : aucun serveur de secours (évite d'utiliser les serveurs Ubuntu par défaut) |

### Activation et démarrage

```bash
sudo timedatectl set-ntp true
sudo systemctl enable --now systemd-timesyncd
sudo systemctl restart systemd-timesyncd
```

- `timedatectl set-ntp true` : active la synchronisation NTP gérée par le système.
- `systemctl enable --now` : lance le service à chaque démarrage (`enable`) et le démarre immédiatement (`--now`).
- `systemctl restart` : redémarre le service pour qu'il relise la configuration.

### Vérifications

```bash
timedatectl
timedatectl timesync-status
timedatectl show-timesync --all
systemctl is-active systemd-timesyncd
systemctl is-enabled systemd-timesyncd
journalctl -u systemd-timesyncd --no-pager -n 20
```

```
               Local time: Thu 2026-11-12 14:28:24 UTC
           Universal time: Thu 2026-11-12 14:28:24 UTC
                 RTC time: Thu 2026-11-12 14:28:24
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

```
       Server: 10.229.38.101 (10.229.38.101)
Poll interval: 1min 4s (min: 32s; max 34min 8s)
         Leap: normal
      Version: 4
      Stratum: 2
    Reference: 55C3D27D
    Precision: 1us (-24)
Root distance: 33.927ms (max: 5s)
       Offset: +931us
        Delay: 618us
       Jitter: 0
 Packet count: 1
    Frequency: +0.659ppm
```

```
LinkNTPServers=
SystemNTPServers=10.229.38.101
RuntimeNTPServers=
FallbackNTPServers=
ServerName=10.229.38.101
ServerAddress=10.229.38.101
RootDistanceMaxUSec=5s
PollIntervalMinUSec=32s
PollIntervalMaxUSec=34min 8s
PollIntervalUSec=1min 4s
NTPMessage={ Leap=0, Version=4, Mode=4, Stratum=2, Precision=-24, RootDelay=7.461ms, RootDispersion=30.197ms, Reference=55C3D27D, OriginateTimestamp=Thu 2026-11-12 14:28:17 UTC, ReceiveTimestamp=Thu 2026-11-12 14:28:17 UTC, TransmitTimestamp=Thu 2026-11-12 14:28:17 UTC, DestinationTimestamp=Thu 2026-11-12 14:28:17 UTC, Ignored=no, PacketCount=1, Jitter=0 }
Frequency=43220
```

```
active
enabled
```

```
Nov 12 14:28:00 ntp-cli-lin systemd[1]: Starting systemd-timesyncd.service - Network Time Synchronization...
Nov 12 14:28:00 ntp-cli-lin systemd[1]: Started systemd-timesyncd.service - Network Time Synchronization.
Nov 12 14:28:00 ntp-cli-lin systemd-timesyncd[3110]: Contacted time server 185.125.190.58:123 (ntp.ubuntu.com).
Nov 12 14:28:00 ntp-cli-lin systemd-timesyncd[3110]: Initial clock synchronization to Thu 2026-11-12 14:28:00.803821 UTC.
Nov 12 14:28:17 ntp-cli-lin systemd[1]: Stopping systemd-timesyncd.service - Network Time Synchronization...
Nov 12 14:28:17 ntp-cli-lin systemd[1]: systemd-timesyncd.service: Deactivated successfully.
Nov 12 14:28:17 ntp-cli-lin systemd[1]: Stopped systemd-timesyncd.service - Network Time Synchronization.
Nov 12 14:28:17 ntp-cli-lin systemd[1]: Starting systemd-timesyncd.service - Network Time Synchronization...
Nov 12 14:28:17 ntp-cli-lin systemd[1]: Started systemd-timesyncd.service - Network Time Synchronization.
Nov 12 14:28:17 ntp-cli-lin systemd-timesyncd[3223]: Contacted time server 10.229.38.101:123 (10.229.38.101).
Nov 12 14:28:17 ntp-cli-lin systemd-timesyncd[3223]: Initial clock synchronization to Thu 2026-11-12 14:28:17.445405 UTC.
```

- `timedatectl` : `System clock synchronized: yes` = horloge synchronisée ; `NTP service: active` = la synchronisation NTP est activée. Le fuseau est `Etc/UTC`.
- `timedatectl timesync-status` : `Server` = `10.229.38.101`, `Leap: normal`. `Stratum: 2` est le stratum du **serveur** (un client `timesyncd` affiche celui de sa source, contrairement à `chronyc tracking`). L'écart (`Offset`) est de +931 µs.
- `timedatectl show-timesync --all` : `SystemNTPServers=10.229.38.101` confirme que la configuration est bien prise en compte, et `FallbackNTPServers=` est vide.
- `systemctl is-active` / `is-enabled` : le service tourne (`active`) et démarre au boot (`enabled`).
- `journalctl -u systemd-timesyncd` : la première synchronisation (14:28:00) a contacté `ntp.ubuntu.com` ; après le `restart` (14:28:17), le client contacte uniquement `10.229.38.101`.

`systemd-timesyncd` est un client SNTP simple : il ne produit pas de fichiers de statistiques dédiés, ses messages sont consultables avec `journalctl`.

## 6. Test de survie au reboot

```bash
sudo reboot
# reconnexion SSH
systemctl is-active systemd-timesyncd && systemctl is-enabled systemd-timesyncd
timedatectl timesync-status
```

```
active
enabled
       Server: 10.229.38.101 (10.229.38.101)
Poll interval: 4min 16s (min: 32s; max 34min 8s)
         Leap: normal
      Version: 4
      Stratum: 2
    Reference: 55C3D27D
    Precision: 1us (-24)
Root distance: 34.522ms (max: 5s)
       Offset: -20.766ms
        Delay: 288us
       Jitter: 0
 Packet count: 1
    Frequency: +0.000ppm
```

Après redémarrage, `systemd-timesyncd` est actif et activé, et il se synchronise sur `10.229.38.101` (`Leap: normal`). L'écart de ~21 ms est très faible.

## 7. Tests de la synchronisation

### Capture du trafic NTP

```bash
sudo tcpdump port 123
```

```
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on ens18, link-type EN10MB (Ethernet), snapshot length 262144 bytes
14:42:51.500258 IP ntp-cli-lin.46497 > 10.229.38.101.ntp: NTPv4, Client, length 48
14:42:51.500944 IP 10.229.38.101.ntp > ntp-cli-lin.46497: NTPv4, Server, length 48
14:43:44.312755 IP ntp-cli-lin.45227 > 10.229.38.101.ntp: NTPv4, Client, length 48
14:43:44.313531 IP 10.229.38.101.ntp > ntp-cli-lin.45227: NTPv4, Server, length 48
```

- `tcpdump port 123` : capture le trafic du port UDP 123 (NTP) sur l'interface `ens18`. `Ctrl+C` arrête la capture.
- Chaque échange est une paire : une requête `Client` du client vers `10.229.38.101`, puis la réponse `Server` envoyée par le serveur quelques centaines de microsecondes plus tard (14:42:51.500258 puis .500944).
- Les deux échanges sont espacés d'environ 53 secondes, ce qui reste dans la plage de sondage affichée par `timedatectl timesync-status` (min : 32 s, max : 34 min 8 s).
- Durant la capture, le client ne parle qu'au serveur `10.229.38.101` : aucune requête vers un autre serveur NTP.

### Redémarrage du service

```bash
sudo systemctl restart systemd-timesyncd.service
```

La commande ne renvoie aucune sortie : le redémarrage s'est déroulé sans erreur. Comme observé en section 5, le service contacte `10.229.38.101` dès son démarrage.

## Critères d'acceptation

- [x] La VM Ubuntu est installée et fonctionne
- [x] Configuration réseau valide (`10.229.38.104/20`, passerelle `10.229.32.1`, DNS `10.229.60.22`)
- [x] Communication avec l'infrastructure (passerelle, `10.229.38.101`, `10.229.38.103`)
- [x] `systemd-timesyncd` installé, actif et enabled, survit au reboot (#9)
- [x] Configuration : source unique `10.229.38.101`, sans serveur de secours, journalisation via `journalctl` (#10)
- [x] Client synchronisé sur le serveur NTP (`System clock synchronized: yes`, `Leap: normal`)
- [ ] Revue par les pairs du fichier (#10, en attente)