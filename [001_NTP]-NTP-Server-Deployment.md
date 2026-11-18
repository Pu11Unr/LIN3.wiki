## [001_NTP] NTP Server Installation
#### Install the NTP service on the designated Linux server.
```powershell
#Input
sudo apt update
```
```powershell
#Input
sudo apt install ntpsec -Y #Si ntpsec est à installer, l'outil par défaut devra être supprimer
```
```powershell
#Output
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
#### Ensure the NTP service is running and enabled at startup.
```powershell
#Input
sudo systemctl enable --now ntpsec #Permet d'activer automatiquement le service au démarrage
```
```powershell
#Output
Synchronizing state of ntpsec.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable ntpsec
```
```powershell
#Input
systemctl status ntpsec --no-pager #Permet de voir si le service est "active"
```
```powershell
#Output
ntpsec.service - Network Time Service
     Loaded: loaded (/usr/lib/systemd/system/ntpsec.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-11-11 15:24:59 CET; 57s ago
```
```powershell
#Input
systemctl is-active ntpsec #La sortie devrait être "active"
```
```powershell
#Output
userntp@NTP-SRV-LIN:~$ systemctl is-active ntpsec
active
```
```powershell
#Input
systemctl is-enabled ntpsec #La sortie devrait être "enabled"
```
```powershell
#Output
userntp@NTP-SRV-LIN:~$ systemctl is-enabled ntpsec
enabled
```
#### Verify that the service is listening on UDP port 123.
```powershell
#Input
sudo ss -ulnp | grep ':123'
```
```powershell
#Output
userntp@NTP-SRV-LIN:~$ sudo ss -ulnp | grep ':123'
UNCONN 0      0                          10.229.38.101:123       0.0.0.0:*    users:(("ntpd",pid=914,fd=19))
UNCONN 0      0                              127.0.0.1:123       0.0.0.0:*    users:(("ntpd",pid=914,fd=18))
UNCONN 0      0                                0.0.0.0:123       0.0.0.0:*    users:(("ntpd",pid=914,fd=17))
UNCONN 0      0      [fe80::be24:11ff:fec4:bc53]%ens18:123          [::]:*    users:(("ntpd",pid=914,fd=21))
UNCONN 0      0                                  [::1]:123          [::]:*    users:(("ntpd",pid=914,fd=20))
UNCONN 0      0                                   [::]:123          [::]:*    users:(("ntpd",pid=914,fd=16))
```
 
## [001_NTP] NTP Synchronization Verification
Vérification de la synchronisation NTP du serveur `NTP-SRV-LIN` (10.229.38.101).
#### Verify that the configured time zone matches the geographical location.
```powershell
#Input
timedatectl status #Affiche l'heure locale, l'heure UTC, le fuseau configuré et l'état de synchronisation. Le serveur est en Suisse, le fuseau attendu est "Europe/Zurich"
```
```powershell
#Output
               Local time: mer 2026-11-18 13:10:50 CET
           Universal time: mer 2026-11-18 12:10:50 UTC
                 RTC time: mer 2026-11-18 12:10:50
                Time zone: Europe/Zurich (CET, +0100)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```
```powershell
#Input
timedatectl show -p Timezone -p NTPSynchronized -p NTP #Affiche uniquement le fuseau, la synchronisation et le service NTP, dans un format lisible par un script
```
```powershell
#Output
Timezone=Europe/Zurich
NTP=yes
NTPSynchronized=yes
```
```powershell
#Input
ls -l /etc/localtime #Confirme que le fichier utilisé par le système pointe vers "Europe/Zurich". Sur Debian 13, /etc/timezone n'existe plus, ce qui est normal
```
```powershell
#Output
lrwxrwxrwx 1 root root 33 11 nov 14:05 /etc/localtime -> /usr/share/zoneinfo/Europe/Zurich
```
```powershell
#Input
date; date -u #Compare l'heure locale et l'heure UTC. En novembre, la Suisse est en CET (UTC+1), soit 1 heure de différence
```
```powershell
#Output
mer 18 nov 2026 13:10:50 CET
mer 18 nov 2026 12:10:50 UTC
```
```powershell
#Input
sudo timedatectl set-timezone Europe/Zurich #À utiliser uniquement si le fuseau est incorrect
```
#### Check the current NTP synchronization status.
```powershell
#Input
timedatectl status | grep -E "synchronized|NTP service" #Vérifie que l'horloge système est synchronisée et que le service NTP est actif
```
```powershell
#Output
System clock synchronized: yes
              NTP service: active
```
```powershell
#Input
systemctl status ntpsec --no-pager #Vérifie que le service ntpsec tourne et qu'il est activé au démarrage
```
```powershell
#Output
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
```powershell
#Input
ntpq -pn #Liste les sources NTP avec leur état
         #"*" = source sélectionnée pour synchroniser l'horloge, "+" = source candidate valide, "-" = source écartée
         #"reach" = historique des réponses en octal (377 = les 8 dernières requêtes ont toutes reçu une réponse)
         #"st" = stratum de la source (16 = non synchronisée)
         #Les 4 lignes ".POOL." sont les entrées "pool" de la configuration, pas des sources réelles (d'où le stratum 16)
```
```powershell
#Output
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
```powershell
#Input
ntpq -c rv #Affiche les variables de synchronisation du système : "leap_none" (pas de seconde intercalaire en attente), "stratum=2", "offset" (écart avec la source, en ms) et "refid" (source actuelle)
```
```powershell
#Output
associd=0 status=0015 leap_none, sync_unspec, 1 event, clock_sync,
leap=00, stratum=2, precision=-24, rootdelay=7.599, rootdisp=28.429, rootdist=12.538,
refid=85.195.210.125, reftime=eea8117c.ac0a8ee0 2026-11-18T11:58:52.672Z, tc=10, peer=17782,
offset=-0.040048, frequency=-10.598, sys_jitter=0.718003, clk_jitter=0.421317,
clock=eea81453.6aa9d11c 2026-11-18T12:10:59.416Z, processor="x86_64", system="Linux",
release="6.12.116+deb13-amd64", version="ntpd ntpsec-1.2.3", clk_wander=0.003909,
daemon_version="ntpd ntpsec-1.2.3", tai=37, leapsec="2017-01-01T00:00Z",
expire="2027-06-28T00:00Z", mintc=0
```
```powershell
#Input
ntpq -c "assoc" #Liste les associations (relations avec chaque source). "sys.peer" = source sélectionnée, "candidate" = sources valides
```
```powershell
#Output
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
```powershell
#Input
ntpq -c "sysstats" #Affiche les statistiques du serveur NTP : paquets reçus, rejetés, limités, etc. Ici, aucun paquet n'est rejeté, refusé ou mal formé
```
```powershell
#Output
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
#### Verify that NTP logs are available and consistent.
```powershell
#Input
sudo mkdir -p /var/log/ntpsec #Crée le dossier de statistiques. Le message "statistics directory /var/log/ntpsec/ does not exist" apparaît dans les logs car il n'existe pas par défaut
sudo chown ntpsec:ntpsec /var/log/ntpsec #Donne les droits au dossier à l'utilisateur ntpsec
```
```powershell
#Input
sudo sed -i 's/^#\(statsdir\|statistics\|filegen\)/\1/' /etc/ntpsec/ntp.conf #Décommente dans ntp.conf les lignes statsdir, statistics et filegen (commentées par défaut)
grep -E '^(statsdir|statistics|filegen)' /etc/ntpsec/ntp.conf #Affiche les lignes activées pour vérification
```
```powershell
#Output
statsdir /var/log/ntpsec/
statistics loopstats peerstats clockstats
filegen loopstats file loopstats type day enable
filegen peerstats file peerstats type day enable
filegen clockstats file clockstats type day enable
```
```powershell
#Input
sudo systemctl restart ntpsec #Redémarre le service pour prendre en compte la nouvelle configuration
```
```powershell
#Input
sudo journalctl -u ntpsec --no-pager -n 50 #Affiche les 50 dernières lignes du journal : démarrage, lecture de la configuration, ports ouverts, résolution DNS des pools et sources retenues
```
```powershell
#Output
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
```powershell
#Input
sudo journalctl -u ntpsec --no-pager -p warning #Affiche uniquement les messages de niveau "warning" et plus
                                                #Les messages observés sont connus et sans gravité : l'adresse IPv6 link-local n'est pas prête au démarrage ("bind ... Cannot assign requested address", ntpd réessaie ensuite et écoute bien dessus) et le dossier de statistiques manquant (corrigé plus haut)
```
```powershell
#Output
nov 12 13:20:20 NTP-SRV-LIN ntpd[666]: IO: bind(21) AF_INET6 fe80::be24:11ff:fec4:bc53%2#123 flags 0x1 failed: Cannot assign requested address
nov 12 13:20:20 NTP-SRV-LIN ntpd[666]: IO: unable to create socket on ens18 (5) for fe80::be24:11ff:fec4:bc53%2#123
nov 12 13:20:20 NTP-SRV-LIN ntpd[666]: statistics directory /var/log/ntpsec/ does not exist or is unwriteable, error No such file or directory
nov 12 13:20:28 NTP-SRV-LIN ntpd[666]: CLOCK: time stepped by -0.191521
```
```powershell
#Input
date #Vérifie la cohérence des horodatages : l'heure système doit correspondre à celle des dernières lignes du journal
sudo journalctl -u ntpsec --no-pager -n 3 --output=short-iso #Affiche les 3 dernières lignes du journal au format ISO, avec le décalage horaire
```
```powershell
#Output
mer 18 nov 2026 13:12:25 CET
2026-11-18T13:11:24+01:00 NTP-SRV-LIN ntpd[4719]: DNS: Pool taking: 62.12.167.109
2026-11-18T13:11:24+01:00 NTP-SRV-LIN ntpd[4719]: DNS: Pool skipping: 84.254.99.155
2026-11-18T13:11:24+01:00 NTP-SRV-LIN ntpd[4719]: DNS: dns_take_status: 3.debian.pool.ntp.org=>good, 8
```
```powershell
#Input
ls -l /var/log/ntpsec/ #Liste les fichiers de statistiques créés par ntpd. "loopstats" = état de la correction d'horloge, "peerstats" = état de chaque source
                       #Les fichiers ".20261118" sont les fichiers du jour (un nouveau fichier par jour)
                       #"clockstats" n'est pas créé : il ne se remplit qu'avec une horloge matérielle de référence (GPS, par exemple)
```
```powershell
#Output
total 24
-rw-r--r-- 2 ntpsec ntpsec   62 18 nov 13:14 loopstats
-rw-r--r-- 2 ntpsec ntpsec   62 18 nov 13:14 loopstats.20261118
-rw-r--r-- 2 ntpsec ntpsec 4587 18 nov 13:14 peerstats
-rw-r--r-- 2 ntpsec ntpsec 4587 18 nov 13:14 peerstats.20261118
```
```powershell
#Input
sudo tail -n 5 /var/log/ntpsec/loopstats #Affiche les dernières lignes de loopstats. Colonnes : jour (MJD), secondes depuis minuit UTC, offset (s), fréquence (ppm), jitter, wander, constante de temps
                                         #Ici, MJD 61362 = 18/11/2026 et 44087 s = 12:14:47 UTC, soit 13:14 CET. Les statistiques sont toujours en UTC
```
```powershell
#Output
61362 44087.678 0.000346752 -10.595612 0.000122596 0.000820 6
```
```powershell
#Input
sudo tail -n 5 /var/log/ntpsec/peerstats #Affiche les dernières lignes de peerstats. Colonnes : jour (MJD), secondes UTC, adresse de la source, statut, offset (s), délai (s), dispersion, jitter
                                         #Chaque ligne prouve un échange avec une source
```
```powershell
#Output
61362 44088.667 217.147.208.1 3014 0.000461195 0.007333862 0.937520901 0.000283149
61362 44089.665 178.194.85.120 3014 -0.000308933 0.005907887 0.437536904 0.001787690
61362 44089.672 31.3.128.55 3414 0.000071165 0.012052921 0.437538743 0.001171117
61362 44090.666 141.227.139.58 3014 -0.000701422 0.006439731 0.937524613 0.000277356
61362 44091.669 85.195.205.172 3014 0.000213205 0.009304777 0.437532159 0.000410239
```
#### Confirm communication with the configured NTP sources.
```powershell
#Input
grep -Ev '^\s*(#|$)' /etc/ntpsec/ntp.conf | grep -E '^(pool|server|peer)' #Affiche les sources configurées dans ntp.conf (lignes non commentées commençant par pool, server ou peer)
```
```powershell
#Output
pool 0.debian.pool.ntp.org iburst
pool 1.debian.pool.ntp.org iburst
pool 2.debian.pool.ntp.org iburst
pool 3.debian.pool.ntp.org iburst
```
```powershell
#Input
sudo apt install ntpsec-ntpdig #Installe l'outil ntpdig, qui permet d'interroger une source NTP manuellement
```
```powershell
#Output
Installation de :
  ntpsec-ntpdig
 
Sommaire :
  Mise à niveau de : 0. Installation de : 1Supprimé : 0. Non mis à jour : 0
Taille du téléchargement : 33.3 kB
  Espace nécessaire : 92.2 kB / 28.9 GB disponible
(...)
Paramétrage de ntpsec-ntpdig (1.2.3+dfsg1-8) ...
```
```powershell
#Input
ntpdig 85.195.210.125 #Interroge directement une source NTP et affiche l'écart (offset) entre son heure et celle du serveur, sans modifier l'horloge
ntpdig time.hb9gun.ch #Un écart de moins de 1 ms confirme que le serveur communique avec les sources et que son heure est exacte
                      #Ne pas utiliser l'option -S, qui tente de modifier l'horloge système
```
```powershell
#Output
2026-11-18 13:12:58.941512 (+0100) +0.000417 +/- 0.003862 85.195.210.125 s1 no-leap
2026-11-18 13:12:59.13119 (+0100) +0.000242 +/- 0.003663 time.hb9gun.ch 85.195.210.125 s1 no-leap
```
```powershell
#Input
sudo tcpdump -ni ens18 -c 10 udp port 123 #Capture les paquets NTP sur l'interface réseau
                                          #Le client 10.229.38.104 envoie une requête ("Client") au serveur et le serveur 10.229.38.101 répond ("Server")
```
```powershell
#Output
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on ens18, link-type EN10MB (Ethernet), snapshot length 262144 bytes
13:13:08.022939 IP 10.229.38.104.54022 > 10.229.38.101.123: NTPv4, Client, length 48
13:13:08.023108 IP 10.229.38.101.123 > 10.229.38.104.54022: NTPv4, Server, length 48
2 packets captured
2 packets received by filter
0 packets dropped by kernel
```
```powershell
#Input
sudo tcpdump -ni ens18 -c 2 udp port 123 #Capture des échanges avec une source amont : le serveur interroge un serveur du pool
```
```powershell
#Output
13:05:41.664034 IP 10.229.38.101.123 > 109.233.182.116.123: NTPv4, Client, length 48
13:05:41.673717 IP 109.233.182.116.123 > 10.229.38.101.123: NTPv4, Server, length 48
2 packets captured
```
```powershell
#Input
sudo ss -ulnp | grep 123 #Vérifie que ntpd écoute bien sur le port UDP 123
```
```powershell
#Output
UNCONN 0      0                          10.229.38.101:123       0.0.0.0:*    users:(("ntpd",pid=4719,fd=19))
UNCONN 0      0                              127.0.0.1:123       0.0.0.0:*    users:(("ntpd",pid=4719,fd=18))
UNCONN 0      0                                0.0.0.0:123       0.0.0.0:*    users:(("ntpd",pid=4719,fd=17))
UNCONN 0      0      [fe80::be24:11ff:fec4:bc53]%ens18:123          [::]:*    users:(("ntpd",pid=4719,fd=21))
UNCONN 0      0                                  [::1]:123          [::]:*    users:(("ntpd",pid=4719,fd=20))
UNCONN 0      0                                   [::]:123          [::]:*    users:(("ntpd",pid=4719,fd=16))
```
#### Verify that the client synchronizes with the NTP server.
```powershell
#Input (client ntp-cli-lin)
sudo mkdir -p /etc/systemd/timesyncd.conf.d #Sur le client, le service utilisé est systemd-timesyncd. On le configure pour utiliser le serveur NTP interne
printf "[Time]\nNTP=10.229.38.101\n" | sudo tee /etc/systemd/timesyncd.conf.d/local.conf
sudo systemctl restart systemd-timesyncd
```
```powershell
#Output
[Time]
NTP=10.229.38.101
```
```powershell
#Input (client ntp-cli-lin)
timedatectl timesync-status #Affiche la source utilisée par le client. Le serveur 10.229.38.101 (stratum 2) est bien la source, avec un délai de 0,5 ms et un offset de quelques microsecondes
```
```powershell
#Output
       Server: 10.229.38.101 (10.229.38.101)
Poll interval: 1min 4s (min: 32s; max 34min 8s)
         Leap: normal
      Version: 4
      Stratum: 2
    Reference: 55C3D27D
    Precision: 1us (-24)
Root distance: 30.562ms (max: 5s)
       Offset: -28us
        Delay: 554us
       Jitter: 0
 Packet count: 1
    Frequency: -10.773ppm
```