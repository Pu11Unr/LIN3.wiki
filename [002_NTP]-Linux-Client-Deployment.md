<html><body>
<!--StartFragment--><h1 data-lfile-container="7fd7d9ca-09ec-4f79-ba15-9d7de22eedf1" data-pm-slice="1 3 []">[002_NTP] Ubuntu client deployment (Linux)</h1>
  |  
-- | --
Hôte | ntp-cli-lin
OS | Ubuntu Server 26.04.1 LTS (noyau 7.0.0-43-generic)
IP | 10.229.38.104/20
Hyperviseur | Proxmox
Démon NTP | systemd-timesyncd 259.9-0ubuntu0.1 (piloté avec timedatectl)
Serveur NTP primaire | NTP-SRV-LIN (Debian 13) : 10.229.38.101
Date | 12.11.2026

<h3>Activation et démarrage</h3><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-bash">sudo timedatectl set-ntp true
sudo systemctl enable --now systemd-timesyncd
sudo systemctl restart systemd-timesyncd</code></pre><ul><li><code spellcheck="false" autocorrect="off" autocapitalize="off">timedatectl set-ntp true</code> : active la synchronisation NTP gérée par le système.</li><li><code spellcheck="false" autocorrect="off" autocapitalize="off">systemctl enable --now</code> : lance le service à chaque démarrage (<code spellcheck="false" autocorrect="off" autocapitalize="off">enable</code>) et le démarre immédiatement (<code spellcheck="false" autocorrect="off" autocapitalize="off">--now</code>).</li><li><code spellcheck="false" autocorrect="off" autocapitalize="off">systemctl restart</code> : redémarre le service pour qu'il relise la configuration.</li></ul><h3>Vérifications</h3><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-bash">timedatectl
timedatectl timesync-status
timedatectl show-timesync --all
systemctl is-active systemd-timesyncd
systemctl is-enabled systemd-timesyncd
journalctl -u systemd-timesyncd --no-pager -n 20</code></pre><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>               Local time: Thu 2026-11-12 14:28:24 UTC
           Universal time: Thu 2026-11-12 14:28:24 UTC
                 RTC time: Thu 2026-11-12 14:28:24
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no</code></pre><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>       Server: 10.229.38.101 (10.229.38.101)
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
    Frequency: +0.659ppm</code></pre><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>LinkNTPServers=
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
Frequency=43220</code></pre><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>active
enabled</code></pre><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>Nov 12 14:28:00 ntp-cli-lin systemd[1]: Starting systemd-timesyncd.service - Network Time Synchronization...
Nov 12 14:28:00 ntp-cli-lin systemd[1]: Started systemd-timesyncd.service - Network Time Synchronization.
Nov 12 14:28:00 ntp-cli-lin systemd-timesyncd[3110]: Contacted time server 185.125.190.58:123 (ntp.ubuntu.com).
Nov 12 14:28:00 ntp-cli-lin systemd-timesyncd[3110]: Initial clock synchronization to Thu 2026-11-12 14:28:00.803821 UTC.
Nov 12 14:28:17 ntp-cli-lin systemd[1]: Stopping systemd-timesyncd.service - Network Time Synchronization...
Nov 12 14:28:17 ntp-cli-lin systemd[1]: systemd-timesyncd.service: Deactivated successfully.
Nov 12 14:28:17 ntp-cli-lin systemd[1]: Stopped systemd-timesyncd.service - Network Time Synchronization.
Nov 12 14:28:17 ntp-cli-lin systemd[1]: Starting systemd-timesyncd.service - Network Time Synchronization...
Nov 12 14:28:17 ntp-cli-lin systemd[1]: Started systemd-timesyncd.service - Network Time Synchronization.
Nov 12 14:28:17 ntp-cli-lin systemd-timesyncd[3223]: Contacted time server 10.229.38.101:123 (10.229.38.101).
Nov 12 14:28:17 ntp-cli-lin systemd-timesyncd[3223]: Initial clock synchronization to Thu 2026-11-12 14:28:17.445405 UTC.</code></pre><ul><li><code spellcheck="false" autocorrect="off" autocapitalize="off">timedatectl</code> : <code spellcheck="false" autocorrect="off" autocapitalize="off">System clock synchronized: yes</code> = horloge synchronisée ; <code spellcheck="false" autocorrect="off" autocapitalize="off">NTP service: active</code> = la synchronisation NTP est activée. Le fuseau est <code spellcheck="false" autocorrect="off" autocapitalize="off">Etc/UTC</code>.</li><li><code spellcheck="false" autocorrect="off" autocapitalize="off">timedatectl timesync-status</code> : <code spellcheck="false" autocorrect="off" autocapitalize="off">Server</code> = <code spellcheck="false" autocorrect="off" autocapitalize="off">10.229.38.101</code>, <code spellcheck="false" autocorrect="off" autocapitalize="off">Leap: normal</code>. <code spellcheck="false" autocorrect="off" autocapitalize="off">Stratum: 2</code> est le stratum du <strong>serveur</strong> (un client <code spellcheck="false" autocorrect="off" autocapitalize="off">timesyncd</code> affiche celui de sa source, contrairement à <code spellcheck="false" autocorrect="off" autocapitalize="off">chronyc tracking</code>). L'écart (<code spellcheck="false" autocorrect="off" autocapitalize="off">Offset</code>) est de +931 µs.</li><li><code spellcheck="false" autocorrect="off" autocapitalize="off">timedatectl show-timesync --all</code> : <code spellcheck="false" autocorrect="off" autocapitalize="off">SystemNTPServers=10.229.38.101</code> confirme que la configuration est bien prise en compte, et <code spellcheck="false" autocorrect="off" autocapitalize="off">FallbackNTPServers=</code> est vide.</li><li><code spellcheck="false" autocorrect="off" autocapitalize="off">systemctl is-active</code> / <code spellcheck="false" autocorrect="off" autocapitalize="off">is-enabled</code> : le service tourne (<code spellcheck="false" autocorrect="off" autocapitalize="off">active</code>) et démarre au boot (<code spellcheck="false" autocorrect="off" autocapitalize="off">enabled</code>).</li><li><code spellcheck="false" autocorrect="off" autocapitalize="off">journalctl -u systemd-timesyncd</code> : la première synchronisation (14:28:00) a contacté <code spellcheck="false" autocorrect="off" autocapitalize="off">ntp.ubuntu.com</code> ; après le <code spellcheck="false" autocorrect="off" autocapitalize="off">restart</code> (14:28:17), le client contacte uniquement <code spellcheck="false" autocorrect="off" autocapitalize="off">10.229.38.101</code>.</li></ul><p><code spellcheck="false" autocorrect="off" autocapitalize="off">systemd-timesyncd</code> est un client SNTP simple : il ne produit pas de fichiers de statistiques dédiés, ses messages sont consultables avec <code spellcheck="false" autocorrect="off" autocapitalize="off">journalctl</code>.</p><h2>6. Test de survie au reboot</h2><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-bash">sudo reboot
# reconnexion SSH
systemctl is-active systemd-timesyncd &amp;&amp; systemctl is-enabled systemd-timesyncd
timedatectl timesync-status</code></pre><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>active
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
    Frequency: +0.000ppm</code></pre><p>Après redémarrage, <code spellcheck="false" autocorrect="off" autocapitalize="off">systemd-timesyncd</code> est actif et activé, et il se synchronise sur <code spellcheck="false" autocorrect="off" autocapitalize="off">10.229.38.101</code> (<code spellcheck="false" autocorrect="off" autocapitalize="off">Leap: normal</code>). L'écart de ~21 ms est très faible.</p><h2>Critères d'acceptation</h2><ul data-kind="check"><li data-checked="true">La VM Ubuntu est installée et fonctionne</li><li data-checked="true">Configuration réseau valide (<code spellcheck="false" autocorrect="off" autocapitalize="off">10.229.38.104/20</code>, passerelle <code spellcheck="false" autocorrect="off" autocapitalize="off">10.229.32.1</code>, DNS <code spellcheck="false" autocorrect="off" autocapitalize="off">10.229.60.22</code>)</li><li data-checked="true">Communication avec l'infrastructure (passerelle, <code spellcheck="false" autocorrect="off" autocapitalize="off">10.229.38.101</code>, <code spellcheck="false" autocorrect="off" autocapitalize="off">10.229.38.103</code>)</li><li data-checked="true"><code spellcheck="false" autocorrect="off" autocapitalize="off">systemd-timesyncd</code> installé, actif et enabled, survit au reboot (#9)</li><li data-checked="true">Configuration : source unique <code spellcheck="false" autocorrect="off" autocapitalize="off">10.229.38.101</code>, sans serveur de secours, journalisation via <code spellcheck="false" autocorrect="off" autocapitalize="off">journalctl</code> (#10)</li><li data-checked="true">Client synchronisé sur le serveur NTP (<code spellcheck="false" autocorrect="off" autocapitalize="off">System clock synchronized: yes</code>, <code spellcheck="false" autocorrect="off" autocapitalize="off">Leap: normal</code>)</li><li data-checked="false">Revue par les pairs du fichier (#10, en attente)</li></ul><!--EndFragment-->
</body>
</html>