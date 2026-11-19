# [001_NTP] NTP server deployment (Linux)
 
| | |
|---|---|
| Hôte | `NTP-SRV-LIN` |
| OS | Debian 13 (noyau 6.12.116+deb13-amd64) |
| IP | `10.229.38.101` |
| Hyperviseur | Proxmox |
| Démon NTP | `ntpsec` 1.2.3 (`ntpd`, piloté avec `ntpq`) |
| Sources NTP | `0à3.ie.pool.ntp.org` (server) |
| Fuseau horaire | `Irlande/Dublin` |
| Date | 11.11.2026 (installation), 18.11.2026 (vérification) |
 
#### Install the NTP service on the designated Linux server
 
Le serveur utilise `ntpsec`, une implémentation sécurisée de `ntpd`. Si `ntpsec` est à installer, l'outil par défaut (`systemd-timesyncd`) est supprimé par `apt`.
 
```bash
sudo apt update
sudo apt install ntpsec -y
```
 
```
Installation de :
  ntpsec
 
Installation de dépendances :
  python3-ntp
 
Paquets suggérés :
  certbot  ntpsec-doc  ntpsec-ntpviz
 
SUPPRESSION :
  systemd-timesyncd
 
Sommaire :
  Mise à niveau de : 0. Installation de : 2Supprimé : 1. Non mis à jour : 0
Taille du téléchargement : 437 kB
  Espace nécessaire : 1’091 kB / 28.9 GB disponible
```
 
- `apt update` : rafraîchit la liste des paquets.
- `apt install ntpsec -y` : installe le démon NTP (`-y` = confirmation automatique). Le paquet `python3-ntp` est installé en dépendance et `systemd-timesyncd` est supprimé pour éviter deux services de synchronisation concurrents.
#### Ensure the NTP service is running and enabled at startup
 
```bash
sudo systemctl enable --now ntpsec
systemctl status ntpsec --no-pager
systemctl is-active ntpsec
systemctl is-enabled ntpsec
```
 
```
Synchronizing state of ntpsec.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable ntpsec
```
 
```
ntpsec.service - Network Time Service
     Loaded: loaded (/usr/lib/systemd/system/ntpsec.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-11-11 15:24:59 CET; 57s ago
```
 
```
active
enabled
```
 
- `systemctl enable --now` : active le service à chaque démarrage (`enable`) et le démarre immédiatement (`--now`).
- `systemctl status` : `Active: active (running)` confirme que le service tourne et `enabled` qu'il démarre au boot.
- `systemctl is-active` / `is-enabled` : la sortie attendue est `active` puis `enabled`.
#### Verify that the service is listening on UDP port 123
 
```bash
sudo ss -ulnp | grep ':123'
```
 
```
UNCONN 0      0                          10.229.38.101:123       0.0.0.0:*    users:(("ntpd",pid=914,fd=19))
UNCONN 0      0                              127.0.0.1:123       0.0.0.0:*    users:(("ntpd",pid=914,fd=18))
UNCONN 0      0                                0.0.0.0:123       0.0.0.0:*    users:(("ntpd",pid=914,fd=17))
UNCONN 0      0      [fe80::be24:11ff:fec4:bc53]%ens18:123          [::]:*    users:(("ntpd",pid=914,fd=21))
UNCONN 0      0                                  [::1]:123          [::]:*    users:(("ntpd",pid=914,fd=20))
UNCONN 0      0                                   [::]:123          [::]:*    users:(("ntpd",pid=914,fd=16))
```
 
- `ss -ulnp` : liste les sockets UDP en écoute (`-u` UDP, `-l` écoute, `-n` numérique, `-p` processus).
- `ntpd` écoute sur le port UDP 123, en IPv4 (`10.229.38.101`, `127.0.0.1`, `0.0.0.0`) et en IPv6.
# [001_NTP] NTP Sources Configuration

#### Identify NTP sources appropriate for the geographical location.
```powershell
#Input
grep -E '^\s*(pool|server)' /etc/ntpsec/ntp.conf
```
```powershell
#Output
pool 0.debian.pool.ntp.org iburst
pool 1.debian.pool.ntp.org iburst
pool 2.debian.pool.ntp.org iburst
pool 3.debian.pool.ntp.org iburst
```
Pourquoi cette commande ? 
> Dans cette sub-issue, on essaye de vérifier d'où viennent les sources de temps. Si elles viennent bien de la même région/même pays que le seveur.

Que veut dire l'output de cette commande ? Et est-ce qu'elle répond à notre sub-issue ?
> Le **pool** est une directive ntpsec (outil sélectionné pour l'installation du serveur NTP) qui déclare un pool NTP. Les lignes **0-3.debian.pool.ntp.org** sont les 4 serveurs du pool NTP officiel de la distribution Debian, les préfixes résout vers un ensemble de serveurs afin d'éviter que les quatre lignes pointent vers la même machine. Et le **iburst** est une option qui permet d'envoyer une rafale de 8 paquets au démarrage, ce qui permet d'accélérer la synchronisation

> On peut voir que les sources retournées dans l'output ne sont pas choisies par pertinence géographique mais simplement par défaut.
#### Remove unused or default NTP sources.

Modifier la source
1. Se rendre dans le fichier de configuration NTP
```powershell
#Input
sudo nano /etc/ntpsec/ntp.conf
```
```powershell
#Output
pool 0.debian.pool.ntp.org
pool 1.debian.pool.ntp.org
pool 2.debian.pool.ntp.org
pool 3.debian.pool.ntp.org
||
\/
0.ie.pool.ntp.org 
1.ie.pool.ntp.org 
2.ie.pool.ntp.org 
3.ie.pool.ntp.org #Sources de temps Irlande
```
2. Redémarrer le service
```powershell
sudo systemctl restart ntpsec
```
3. Vérifier la source
```powershell
#Input
ntpq -p #le -p est pour peers. Cela permet d'afficher la liste des serveurs qui communiquent avec la machine
```
```powershell
#Output
     remote                                   refid      st t when poll reach   delay   offset   jitter
=======================================================================================================
+193.1.236.75                            172.30.16.11     2 u   33   64  37   1.7179   1.8754   1.2860
*73-9.fttx.dyn.39122.as                  .PPS.            1 u   33   64  37  13.1073   0.7063   0.4926
+meg.magnet.ie                           195.66.241.2     2 u   35   64  37   1.8309   1.1323   0.5466
+ns1.frozen-geek.net                     92.53.240.21     2 u   37   64  37   1.4725   0.9430   0.4569
```
Que nous montre cette commande ? (en se concentrant sur notre source de synchronisation avec * . Les deux autres servent de secours si la principale tombe)
> Le **remote** indique le nom de la source. Le **st** correspond au stratum (1 donc extrêmement proche de l'horloge de référence) . Le **when** montre le nombre de secondes écoulées depuis la dernière réponse. Le **delay** c'est l'aller-retour calculé en milliseconde. L'**offset** montre le décalage entre la source et l'horloge, plus elle est petite mieux c'est. Le **reach** est un indiquant qu'une seule requête a fonctionné. Après vérification, la valeur est montée à 377

```powershell
userntp@NTP-SRV-LIN:~$ ntpq -p
     remote                                   refid      st t when poll reach   delay   offset   jitter
=======================================================================================================
+193.1.236.75                            172.30.16.11     2 u   33   64  377   1.7179   1.8754   1.2860
*73-9.fttx.dyn.39122.as                  .PPS.            1 u   33   64  377  13.1073   0.7063   0.4926
+meg.magnet.ie                           195.66.241.2     2 u   35   64  377   1.8309   1.1323   0.5466
+ns1.frozen-geek.net                     92.53.240.21     2 u   37   64  377   1.4725   0.9430   0.4569
userntp@NTP-SRV-LIN:~$
```
#### Verify the server's NTP stratum.
Le stratum nous permet de voir la précision par rapport à l'horloge de référence. L'exigence est à `stratum=2`
```powershell
#Input
ntpq -c rv # le - exécute la commande rv (readvar=lire les variables), donc l'état du NTP
```
```powershell
#Output
associd=0 status=0015 leap_none, sync_unspec, 1 event, clock_sync,
leap=00, stratum=2
```
Le output nous retourne bel et bien un stratum à valeur de 2
#### Configure the selected primary NTP sources.
1. Réutiliser la commande d'auparavant afin de vérifier que nos sources ont été correctement configurées et qu'elles correspondent aux critères
```powershell
#Input
 grep -E '^\s*(pool|server)' /etc/ntpsec/ntp.conf
```
```powershell
#Output
0.ie.pool.ntp.org 
1.ie.pool.ntp.org 
2.ie.pool.ntp.org 
3.ie.pool.ntp.org
```
> Le **serveur** ici déclare qu'il s'agit bien d'une source primaire unique, ce qui montre le contraire de **pool**. **Grep** permet de voir uniquement les lignes actives


# [001_NTP] NTP Synchronization Verification
#### Verify that the configured time zone matches the geographical location
 
Le serveur est situé en Suisse : le fuseau attendu est `Europe/Zurich`.
 
```bash
timedatectl status
timedatectl show -p Timezone -p NTPSynchronized -p NTP
ls -l /etc/localtime
date; date -u
```
 
```
               Local time: mer 2026-11-18 13:10:50 CET
           Universal time: mer 2026-11-18 12:10:50 UTC
                 RTC time: mer 2026-11-18 12:10:50
                Time zone: Europe/Zurich (CET, +0100)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```
 
```
Timezone=Europe/Zurich
NTP=yes
NTPSynchronized=yes
```
 
```
lrwxrwxrwx 1 root root 33 11 nov 14:05 /etc/localtime -> /usr/share/zoneinfo/Europe/Zurich
```
 
```
mer 18 nov 2026 13:10:50 CET
mer 18 nov 2026 12:10:50 UTC
```
 
- `timedatectl status` : affiche l'heure locale, l'heure UTC, le fuseau configuré et l'état de synchronisation.
- `timedatectl show -p ...` : affiche uniquement le fuseau, la synchronisation et le service NTP, dans un format lisible par un script.
- `ls -l /etc/localtime` : le fichier utilisé par le système pointe vers `Europe/Zurich`. Sur Debian 13, `/etc/timezone` n'existe plus, ce qui est normal.
- `date; date -u` : en novembre, la Suisse est en CET (UTC+1), soit 1 heure de différence avec l'UTC.
Si le fuseau est incorrect, il se corrige avec :
 
```bash
sudo timedatectl set-timezone Europe/Zurich
```
 
| Paramètre | Valeur |
|---|---|
| Fuseau | `Europe/Zurich` (CET, +0100) |
| Horloge synchronisée | `yes` |
| Service NTP | `active` |
 
#### Check the current NTP synchronization status
 
```bash
timedatectl status | grep -E "synchronized|NTP service"
systemctl status ntpsec --no-pager
ntpq -pn
ntpq -c rv
ntpq -c "assoc"
ntpq -c "sysstats"
```
 
```
System clock synchronized: yes
              NTP service: active
```
 
```
● ntpsec.service - Network Time Service
     Loaded: loaded (/usr/lib/systemd/system/ntpsec.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-11-12 13:20:20 CET; 5 days ago
       Docs: man:ntpd(8)
    Process: 623 ExecStart=/usr/libexec/ntpsec/ntp-systemd-wrapper (code=exited, status=0/SUCCESS)
   Main PID: 666 (ntpd)
      Tasks: 1 (limit: 2300)
     Memory: 16.5M (peak: 16.8M)
        CPU: 56.670s
     CGroup: /system.slice/ntpsec.service
             └─666 /usr/sbin/ntpd -p /run/ntpd.pid -c /etc/ntpsec/ntp.conf -g -u ntpsec:ntpsec
```
 
```
     remote                                 refid      st t when poll reach   delay   offset   jitter
=====================================================================================================
 0.debian.pool.ntp.org                 .POOL.          16 p    -   64    0   0.0000   0.0000   0.0001
 1.debian.pool.ntp.org                 .POOL.          16 p    -   64    0   0.0000   0.0000   0.0001
 2.debian.pool.ntp.org                 .POOL.          16 p    -  256    0   0.0000   0.0000   0.0001
 3.debian.pool.ntp.org                 .POOL.          16 p    -  256    0   0.0000   0.0000   0.0001
+83.228.250.108                        75.86.77.0       2 u  420 1024  377   4.9424  -0.7514   0.8348
+109.233.182.116                       85.158.27.30     2 u  317 1024  377   9.7018  -0.2381   1.3347
+31.3.128.55                           .PPS.            1 u  137 1024  377  13.0990  -0.0397   3.8023
+84.16.69.149                          .PPS.            1 u  709 1024  377   5.1126   0.2726   0.8368
+156.106.214.48                        72.31.127.4      2 u  275 1024  377   6.0085  -0.2815   1.6016
*85.195.210.125                        .DTS.            1 u  726 1024  377   7.5991  -0.5747   1.5884
+84.254.99.155                         157.154.138.95   2 u 1027 1024  377  11.2398   0.3055   0.7109
```
 
```
associd=0 status=0015 leap_none, sync_unspec, 1 event, clock_sync,
leap=00, stratum=2, precision=-24, rootdelay=7.599, rootdisp=28.429, rootdist=12.538,
refid=85.195.210.125, reftime=eea8117c.ac0a8ee0 2026-11-18T11:58:52.672Z, tc=10, peer=17782,
offset=-0.040048, frequency=-10.598, sys_jitter=0.718003, clk_jitter=0.421317,
clock=eea81453.6aa9d11c 2026-11-18T12:10:59.416Z, processor="x86_64", system="Linux",
release="6.12.116+deb13-amd64", version="ntpd ntpsec-1.2.3", clk_wander=0.003909,
daemon_version="ntpd ntpsec-1.2.3", tai=37, leapsec="2017-01-01T00:00Z",
expire="2027-06-28T00:00Z", mintc=0
```
 
```
ind assid status  conf reach auth condition  last_event cnt
===========================================================
  1 17767  8811   yes  none  none    reject    mobilize  1
  2 17768  8811   yes  none  none    reject    mobilize  1
  3 17769  8811   yes  none  none    reject    mobilize  1
  4 17770  8811   yes  none  none    reject    mobilize  1
  5 17771  3424    no   yes  none candidate   reachable  2
  6 17773  3424    no   yes  none candidate   reachable  2
  7 17776  34fa    no   yes  none candidate    sys_peer 15
  8 17778  34fa    no   yes  none candidate    sys_peer 15
  9 17781  3424    no   yes  none candidate   reachable  2
 10 17782  36fa    no   yes  none  sys.peer    sys_peer 15
 11 17787  3424    no   yes  none candidate   reachable  2
```
 
```
uptime:                  5D 23:50:38
control requests:                 96
sysstats reset:             00:50:38   5D 23:50:38
packets received:                 92          4925       33.0s/p      105.0s/p
current version:                  23          4783      132.0s/p      108.0s/p
older version:                     0            45                  11508.0s/p
NTPv1 total:                       0             0
 NTPv1 clients:                    0             0
 NTPv1 mode0:                      0             0
 NTPv1 symm act:                   0             0
bad length or format:              0             0
authentication failed:             0             0
declined:                          0             0
restricted:                        0             0
rate limited:                      0             0
KoD responses:                     0             0
processed for time:               91          4924       33.0s/p      105.0s/p
```
 
- `timedatectl status | grep ...` : `System clock synchronized: yes` = horloge synchronisée ; `NTP service: active` = service NTP actif.
- `systemctl status ntpsec` : le service tourne (`active (running)`) et démarre au boot (`enabled`).
- `ntpq -pn` : liste les sources NTP et leur état. `*` = source sélectionnée, `+` = candidate valide, `-` = écartée. `reach 377` = les 8 dernières requêtes ont toutes reçu une réponse. `st` = stratum de la source (16 = non synchronisée). Les 4 lignes `.POOL.` sont les entrées `pool` de la configuration, pas des sources réelles (d'où le stratum 16).
- `ntpq -c rv` : `leap_none` (pas de seconde intercalaire en attente), `stratum=2`, `refid=85.195.210.125` (source actuelle) et `offset=-0.040048` ms.
- `ntpq -c assoc` : liste les associations avec chaque source. `sys.peer` = source sélectionnée, `candidate` = sources valides.
- `ntpq -c sysstats` : statistiques du serveur. Aucun paquet n'est rejeté, refusé ou mal formé.
| Paramètre | Valeur |
|---|---|
| Source sélectionnée | `85.195.210.125` (stratum 1, `.DTS.`) |
| Stratum du serveur | 2 |
| Accessibilité des sources | `reach 377` |
| Seconde intercalaire | `leap_none` |
 
#### Verify that NTP logs are available and consistent
 
##### Activation des statistiques
 
Le message `statistics directory /var/log/ntpsec/ does not exist` apparaît dans les logs car le dossier n'existe pas par défaut. On le crée, puis on active les lignes `statsdir`, `statistics` et `filegen` de `ntp.conf` (commentées par défaut).
 
```bash
sudo mkdir -p /var/log/ntpsec
sudo chown ntpsec:ntpsec /var/log/ntpsec
sudo sed -i 's/^#\(statsdir\|statistics\|filegen\)/\1/' /etc/ntpsec/ntp.conf
grep -E '^(statsdir|statistics|filegen)' /etc/ntpsec/ntp.conf
sudo systemctl restart ntpsec
```
 
```
statsdir /var/log/ntpsec/
statistics loopstats peerstats clockstats
filegen loopstats file loopstats type day enable
filegen peerstats file peerstats type day enable
filegen clockstats file clockstats type day enable
```
 
- `mkdir` / `chown` : crée le dossier de statistiques et en donne la propriété à l'utilisateur `ntpsec`.
- `sed -i ...` : décommente les lignes de statistiques dans `/etc/ntpsec/ntp.conf`.
- `grep` : affiche les 5 lignes activées pour vérification.
- `systemctl restart` : redémarre le service pour relire la configuration.
##### Journal du service
 
```bash
sudo journalctl -u ntpsec --no-pager -n 50
sudo journalctl -u ntpsec --no-pager -p warning
date
sudo journalctl -u ntpsec --no-pager -n 3 --output=short-iso
```
 
```
nov 18 13:11:20 NTP-SRV-LIN systemd[1]: Started ntpsec.service - Network Time Service.
nov 18 13:11:20 NTP-SRV-LIN ntpd[4719]: CONFIG: readconfig: parsing file: /etc/ntpsec/ntp.conf
nov 18 13:11:20 NTP-SRV-LIN ntpd[4719]: CLOCK: leapsecond file ('/usr/share/zoneinfo/leap-seconds.list'): good hash signature
nov 18 13:11:20 NTP-SRV-LIN ntpd[4719]: CLOCK: leapsecond file ('/usr/share/zoneinfo/leap-seconds.list'): loaded, expire=2027-06-28T00:00Z last=2017-01-01T00:00Z ofs=37
nov 18 13:11:20 NTP-SRV-LIN ntpd[4719]: INIT: Using SO_TIMESTAMPNS(ns)
nov 18 13:11:20 NTP-SRV-LIN ntpd[4719]: IO: Listen and drop on 0 v6wildcard [::]:123
nov 18 13:11:20 NTP-SRV-LIN ntpd[4719]: IO: Listen and drop on 1 v4wildcard 0.0.0.0:123
nov 18 13:11:20 NTP-SRV-LIN ntpd[4719]: IO: Listen normally on 2 lo 127.0.0.1:123
nov 18 13:11:20 NTP-SRV-LIN ntpd[4719]: IO: Listen normally on 3 ens18 10.229.38.101:123
nov 18 13:11:20 NTP-SRV-LIN ntpd[4719]: IO: Listen normally on 4 lo [::1]:123
nov 18 13:11:20 NTP-SRV-LIN ntpd[4719]: IO: Listen normally on 5 ens18 [fe80::be24:11ff:fec4:bc53%2]:123
nov 18 13:11:21 NTP-SRV-LIN ntpd[4719]: DNS: dns_probe: 0.debian.pool.ntp.org, cast_flags:8, flags:101
nov 18 13:11:21 NTP-SRV-LIN ntpd[4719]: DNS: Pool taking: 91.214.191.135
nov 18 13:11:21 NTP-SRV-LIN ntpd[4719]: DNS: Pool taking: 195.141.190.190
nov 18 13:11:21 NTP-SRV-LIN ntpd[4719]: DNS: dns_take_status: 0.debian.pool.ntp.org=>good, 8
(...)
nov 18 13:11:24 NTP-SRV-LIN ntpd[4719]: DNS: dns_take_status: 3.debian.pool.ntp.org=>good, 8
```
 
```
nov 12 13:20:20 NTP-SRV-LIN ntpd[666]: IO: bind(21) AF_INET6 fe80::be24:11ff:fec4:bc53%2#123 flags 0x1 failed: Cannot assign requested address
nov 12 13:20:20 NTP-SRV-LIN ntpd[666]: IO: unable to create socket on ens18 (5) for fe80::be24:11ff:fec4:bc53%2#123
nov 12 13:20:20 NTP-SRV-LIN ntpd[666]: statistics directory /var/log/ntpsec/ does not exist or is unwriteable, error No such file or directory
nov 12 13:20:28 NTP-SRV-LIN ntpd[666]: CLOCK: time stepped by -0.191521
```
 
```
mer 18 nov 2026 13:12:25 CET
2026-11-18T13:11:24+01:00 NTP-SRV-LIN ntpd[4719]: DNS: Pool taking: 62.12.167.109
2026-11-18T13:11:24+01:00 NTP-SRV-LIN ntpd[4719]: DNS: Pool skipping: 84.254.99.155
2026-11-18T13:11:24+01:00 NTP-SRV-LIN ntpd[4719]: DNS: dns_take_status: 3.debian.pool.ntp.org=>good, 8
```
 
- `journalctl -u ntpsec -n 50` : les 50 dernières lignes du journal : démarrage, lecture de la configuration, ports ouverts, résolution DNS des pools et sources retenues.
- `journalctl -p warning` : uniquement les messages de niveau `warning` et plus. Ils sont connus et sans gravité : l'adresse IPv6 link-local n'est pas prête au démarrage (`bind ... Cannot assign requested address`, `ntpd` réessaie ensuite et écoute bien dessus) et le dossier de statistiques manquant (corrigé plus haut). `time stepped by -0.191521` est la correction initiale de l'horloge au démarrage.
- `date` + `journalctl --output=short-iso` : les horodatages du journal correspondent à l'heure système (`+01:00` = CET).
##### Fichiers de statistiques
 
```bash
ls -l /var/log/ntpsec/
sudo tail -n 5 /var/log/ntpsec/loopstats
sudo tail -n 5 /var/log/ntpsec/peerstats
```
 
```
total 24
-rw-r--r-- 2 ntpsec ntpsec   62 18 nov 13:14 loopstats
-rw-r--r-- 2 ntpsec ntpsec   62 18 nov 13:14 loopstats.20261118
-rw-r--r-- 2 ntpsec ntpsec 4587 18 nov 13:14 peerstats
-rw-r--r-- 2 ntpsec ntpsec 4587 18 nov 13:14 peerstats.20261118
```
 
```
61362 44087.678 0.000346752 -10.595612 0.000122596 0.000820 6
```
 
```
61362 44088.667 217.147.208.1 3014 0.000461195 0.007333862 0.937520901 0.000283149
61362 44089.665 178.194.85.120 3014 -0.000308933 0.005907887 0.437536904 0.001787690
61362 44089.672 31.3.128.55 3414 0.000071165 0.012052921 0.437538743 0.001171117
61362 44090.666 141.227.139.58 3014 -0.000701422 0.006439731 0.937524613 0.000277356
61362 44091.669 85.195.205.172 3014 0.000213205 0.009304777 0.437532159 0.000410239
```
 
- `ls -l /var/log/ntpsec/` : fichiers créés par `ntpd`. `loopstats` = état de la correction d'horloge, `peerstats` = état de chaque source. Les fichiers `.20261118` sont les fichiers du jour (un nouveau fichier par jour). `clockstats` n'est pas créé : il ne se remplit qu'avec une horloge matérielle de référence (GPS, par exemple).
- `loopstats` : colonnes = jour (MJD), secondes depuis minuit UTC, offset (s), fréquence (ppm), jitter, wander, constante de temps. Ici, MJD 61362 = 18/11/2026 et 44087 s = 12:14:47 UTC, soit 13:14 CET. Les statistiques sont toujours en UTC.
- `peerstats` : colonnes = jour (MJD), secondes UTC, adresse de la source, statut, offset (s), délai (s), dispersion, jitter. Chaque ligne prouve un échange avec une source.
#### Confirm communication with the configured NTP sources
 
```bash
grep -Ev '^\s*(#|$)' /etc/ntpsec/ntp.conf | grep -E '^(pool|server|peer)'
sudo apt install ntpsec-ntpdig
ntpdig 85.195.210.125
ntpdig time.hb9gun.ch
```
 
```
pool 0.debian.pool.ntp.org iburst
pool 1.debian.pool.ntp.org iburst
pool 2.debian.pool.ntp.org iburst
pool 3.debian.pool.ntp.org iburst
```
 
```
Installation de :
  ntpsec-ntpdig
 
Sommaire :
  Mise à niveau de : 0. Installation de : 1Supprimé : 0. Non mis à jour : 0
Taille du téléchargement : 33.3 kB
  Espace nécessaire : 92.2 kB / 28.9 GB disponible
(...)
Paramétrage de ntpsec-ntpdig (1.2.3+dfsg1-8) ...
```
 
```
2026-11-18 13:12:58.941512 (+0100) +0.000417 +/- 0.003862 85.195.210.125 s1 no-leap
2026-11-18 13:12:59.13119 (+0100) +0.000242 +/- 0.003663 time.hb9gun.ch 85.195.210.125 s1 no-leap
```
 
- `grep ... ntp.conf` : affiche les sources configurées (lignes non commentées commençant par `pool`, `server` ou `peer`).
- `apt install ntpsec-ntpdig` : installe l'outil `ntpdig`, qui interroge une source NTP manuellement.
- `ntpdig <source>` : affiche l'écart (offset) entre l'heure de la source et celle du serveur, sans modifier l'horloge. Un écart de moins de 1 ms confirme que le serveur communique avec les sources et que son heure est exacte. Ne pas utiliser l'option `-S`, qui tente de modifier l'horloge système.
### Capture du trafic NTP
 
```bash
sudo tcpdump -ni ens18 -c 10 udp port 123
```
 
```
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on ens18, link-type EN10MB (Ethernet), snapshot length 262144 bytes
13:13:08.022939 IP 10.229.38.104.54022 > 10.229.38.101.123: NTPv4, Client, length 48
13:13:08.023108 IP 10.229.38.101.123 > 10.229.38.104.54022: NTPv4, Server, length 48
2 packets captured
2 packets received by filter
0 packets dropped by kernel
```
 
- `tcpdump -ni ens18 udp port 123` : capture les paquets NTP sur l'interface `ens18`.
- Le client `10.229.38.104` envoie une requête (`Client`) au serveur `10.229.38.101`, qui répond (`Server`) environ 170 µs plus tard.
Capture des échanges avec une source amont (le serveur interroge un serveur du pool) :
 
```bash
sudo tcpdump -ni ens18 -c 2 udp port 123
```
 
```
13:05:41.664034 IP 10.229.38.101.123 > 109.233.182.116.123: NTPv4, Client, length 48
13:05:41.673717 IP 109.233.182.116.123 > 10.229.38.101.123: NTPv4, Server, length 48
2 packets captured
```
 
Le serveur envoie sa requête depuis `10.229.38.101` vers `109.233.182.116` et obtient une réponse : la sortie UDP/123 vers Internet fonctionne.

#### Critères d'acceptation
 
- [x] `ntpsec` installé sur le serveur Debian, actif et `enabled`
- [x] Le service écoute sur le port UDP 123
- [x] Le serveur est synchronisé avec les sources NTP configurées (`*` sur une source, `reach 377`, `leap_none`, `stratum=2`)
- [x] Fuseau horaire correct (`Europe/Zurich`, CET +0100)
- [x] Logs NTP et preuves de synchronisation disponibles (`journalctl`, `loopstats`, `peerstats`, `tcpdump`)
- [x] Communication avec les sources NTP confirmée (`ntpdig`, `tcpdump`)
- [x] Client synchronisé sur le serveur (`Server: 10.229.38.101`, `Leap: normal`)
