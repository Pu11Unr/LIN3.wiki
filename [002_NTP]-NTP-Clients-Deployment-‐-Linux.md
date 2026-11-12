# [002_NTP] Ubuntu client deployment (Linux)

| | |
|---|---|
| Hôte | `ntp-cli-lin` |
| OS | Ubuntu Server 26.04.1 LTS (noyau 7.0.0-43-generic) |
| IP | `10.229.38.104/20` |
| Hyperviseur | Proxmox |
| Démon NTP | `chrony` 4.8-2ubuntu1 |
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
sda                         8:0    0   32G  0 disk
├─sda1                      8:1    0    1M  0 part
├─sda2                      8:2    0    2G  0 part /boot
└─sda3                      8:3    0   30G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0   15G  0 lvm  /
sr0                        11:0    1  2.7G  1 rom
```

- `nproc` : nombre de vCPU (**1**).
- `free -h` : mémoire en format lisible (**~1.6 Go** disponibles pour le système).
- `lsblk` : disques et partitions (**32 Go**, dont 15 Go alloués au volume LVM racine `/`).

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
Link 2 (ens18)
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

## 4. Installation de chrony (issue #9)

```bash
sudo apt update
sudo apt install -y chrony
```

```
chrony is already the newest version (4.8-2ubuntu1).
chrony set to manually installed.
```

- `apt update` : rafraîchit la liste des paquets.
- `apt install -y chrony` : installe chrony (`-y` = confirmation automatique). Il était déjà présent.

### Désactivation des mécanismes concurrents

```bash
sudo systemctl disable --now systemd-timesyncd
sudo systemctl mask systemd-timesyncd
timedatectl set-ntp false
sudo apt purge -y ntp openntpd
```

```
Unit systemd-timesyncd.service does not exist, proceeding anyway.
Created symlink '/etc/systemd/system/systemd-timesyncd.service' → '/dev/null'.
Package 'ntp' is not installed, so not removed
Package 'openntpd' is not installed, so not removed
```

- `systemctl disable --now` : arrête le service et le retire du démarrage (il n'existe pas sur cette image minimisée).
- `systemctl mask` : lie l'unité à `/dev/null`, ce qui empêche tout démarrage.
- `timedatectl set-ntp false` : le système ne gère plus lui-même la synchro NTP.
- `apt purge ntp openntpd` : retire d'autres démons NTP (aucun installé).

### Activation et démarrage

```bash
sudo systemctl enable --now chrony
```

```
Created symlink '/etc/systemd/system/multi-user.target.wants/chrony.service' → '/usr/lib/systemd/system/chrony.service'.
```

`enable` lance chrony à chaque démarrage, `--now` le démarre immédiatement.

### Vérifications

```bash
systemctl status chrony
systemctl is-enabled chrony
systemctl is-active systemd-timesyncd
systemctl is-enabled systemd-timesyncd
```

```
● chrony.service - chrony, an NTP client/server
     Loaded: loaded (/usr/lib/systemd/system/chrony.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-11-12 13:32:41 UTC
enabled      # chrony
inactive     # systemd-timesyncd
masked       # systemd-timesyncd
```

- `status` : état détaillé (`active (running)`).
- `is-enabled` : démarre-t-il au boot ? (`enabled`)
- `is-active` : tourne-t-il maintenant ? (`inactive` pour timesyncd, voulu)

### Test de survie au reboot

```bash
sudo reboot
# reconnexion SSH
systemctl is-active chrony && systemctl is-enabled chrony
systemctl is-enabled systemd-timesyncd
```

```
active
enabled
masked
```

Après redémarrage, chrony est actif et activé, et `systemd-timesyncd` reste masqué.

## 5. Configuration de chrony (issue #10)

### État initial

```bash
sudo cp -a /etc/chrony/chrony.conf /etc/chrony/chrony.conf.bak
grep -vE '^\s*(#|$)' /etc/chrony/chrony.conf
ls -la /etc/chrony/conf.d /etc/chrony/sources.d
```

- `cp -a` : sauvegarde le fichier d'origine en conservant ses attributs.
- `grep -vE '^\s*(#|$)'` : affiche le fichier sans commentaires ni lignes vides.
- `ls -la` : liste les dossiers qui chargent des sources supplémentaires.

```
sourcedir /run/chrony-dhcp
sourcedir /etc/chrony/sources.d
keyfile /etc/chrony/chrony.keys
driftfile /var/lib/chrony/chrony.drift
ntsdumpdir /var/lib/chrony
logdir /var/log/chrony
maxupdateskew 100.0
rtcsync
makestep 1 3
leapseclist /usr/share/zoneinfo/leap-seconds.list
confdir /etc/chrony/conf.d

/etc/chrony/conf.d:    README, ubuntu-nts.conf
/etc/chrony/sources.d: README, ubuntu-ntp-pools.sources
```

Les pools Ubuntu venaient donc de `sources.d` et `conf.d`, pas seulement de `chrony.conf`.

### Nettoyage des sources résiduelles

```bash
sudo mkdir -p /root/chrony-old
sudo mv /etc/chrony/sources.d/* /root/chrony-old/
sudo mv /etc/chrony/conf.d/* /root/chrony-old/
ls /etc/chrony/sources.d /etc/chrony/conf.d
```

```
/etc/chrony/conf.d:

/etc/chrony/sources.d:
```

Les fichiers sont déplacés (pas supprimés) vers `/root/chrony-old`.

### Nouveau fichier `/etc/chrony/chrony.conf`

```conf
# Source de temps unique : serveur NTP du projet LIN3
server 10.229.38.101 iburst

# Dérive de l'horloge
driftfile /var/lib/chrony/chrony.drift

# Correction par saut si l'écart dépasse 1 s (3 premières mises à jour)
makestep 1.0 3

# Synchronise l'horloge matérielle (RTC)
rtcsync

# Journalisation
logdir /var/log/chrony
log tracking measurements statistics
```

| Directive | Rôle |
|---|---|
| `server 10.229.38.101 iburst` | Source unique ; `iburst` envoie plusieurs requêtes au démarrage pour synchroniser plus vite |
| `driftfile` | Mémorise la dérive de l'horloge entre deux redémarrages |
| `makestep 1.0 3` | Autorise un saut d'horloge si l'écart dépasse 1 s, pour les 3 premières mises à jour |
| `rtcsync` | Synchronise l'horloge matérielle (RTC) avec l'horloge système |
| `logdir` / `log` | Active les journaux `tracking`, `measurements` et `statistics` |

### Vérification finale

```bash
sudo systemctl restart chrony
sleep 15
cat /etc/chrony/chrony.conf
chronyc sources -v
chronyc tracking
sudo ls -la /var/log/chrony
```

```
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* 10.229.38.101                 2   6    17     8    +34us[ +115us] +/-   17ms
```

```
Reference ID    : 0AE52665 (10.229.38.101)
Stratum         : 3
Ref time (UTC)  : Thu Nov 12 13:48:01 2026
System time     : 0.000000273 seconds slow of NTP time
Last offset     : +0.000081468 seconds
RMS offset      : 0.000081468 seconds
Frequency       : 2.940 ppm fast
Skew            : 242.183 ppm
Root delay      : 0.009188546 seconds
Update interval : 2.0 seconds
Leap status     : Normal
```

```
-rw-r--r-- 1 _chrony _chrony  959 Nov 12 13:48 measurements.log
-rw-r--r-- 1 _chrony _chrony  585 Nov 12 13:48 statistics.log
-rw-r--r-- 1 _chrony _chrony 2380 Nov 12 13:48 tracking.log
```

- `cat` : confirme le fichier final, une seule directive `server`, sans reste de test.
- `chronyc sources -v` : une seule source, `10.229.38.101`. `^*` = serveur sélectionné ; `Reach 17` (octal) = 4 réponses reçues sur 4.
- `chronyc tracking` : `Reference ID` = IP du serveur, `Leap status : Normal` = horloge synchronisée, offset ≈ 81 µs. Stratum 3 = serveur (Stratum 2) + 1. Le `Skew` élevé est normal juste après le démarrage (peu d'échantillons).
- `ls /var/log/chrony` : les trois journaux demandés sont créés (`sudo` requis, le dossier est protégé).

### État de l'horloge

```bash
timedatectl
```

```
               Local time: Thu 2026-11-12 13:50:02 UTC
           Universal time: Thu 2026-11-12 13:50:02 UTC
                 RTC time: Thu 2026-11-12 13:50:01
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

`timedatectl` affiche l'heure, le fuseau (`Etc/UTC`) et l'état de la synchronisation NTP.

## Critères d'acceptation

- [x] La VM Ubuntu est installée et fonctionne
- [x] Configuration réseau valide (`10.229.38.104/20`, passerelle `10.229.32.1`, DNS `10.229.60.22`)
- [x] Communication avec l'infrastructure (passerelle, `10.229.38.101`, `10.229.38.103`)
- [x] chrony installé, actif et enabled, survit au reboot (#9)
- [x] `chrony.conf` : source unique `10.229.38.101`, sans reste de test, avec journalisation (#10)
- [x] Client synchronisé sur le serveur NTP (`Leap status : Normal`)
- [ ] Revue par les pairs du fichier (#10, en attente)