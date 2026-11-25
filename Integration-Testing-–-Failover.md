# [006_NTP] Integration Testing – Failover

## 1. Description

L'objectif de ce scénario est de démontrer que notre infrastructure NTP continue à fonctionner lorsque le serveur principal devient indisponible.

Nous vérifions le fonctionnement normal, simulons une panne, observons le basculement vers les sources secondaires et rétablissons le serveur principal.

## 2. Infrastructure

| Machine | Adresse IP | Service | Rôle |
| --- | --- | --- | --- |
| NTP-SRV-LIN | 10.0.2.10 | NTPsec | Serveur principal |
| NTP-CLI-WIN | 10.0.2.11 | W32Time | Client et serveur secondaire |
| NTP-CLI-LIN | 10.0.2.12 | Chrony | Client Linux |

Localisation : AWS Europe (Irlande), eu-west-1.

## 3. Scenario – Failover

### Given

- Nous sommes connectés aux trois machines.
- Les services NTP sont actifs.
- Les clients sont synchronisés sur notre serveur principal.
- Les sources de secours sont configurées et accessibles.

### When

Nous arrêtons le service NTPsec sur le serveur principal.

### Then

- Windows sélectionne une source NTP externe de secours.
- Linux sélectionne notre serveur Windows secondaire.
- Les clients retrouvent une synchronisation valide.
- Les communications NTP sont confirmées par les captures réseau et les journaux.
- Le retour au serveur principal est vérifié après sa restauration.

---

## 4. Phase 1 – Normal Operation

### 4.1 Primary NTP Server

**Machine : NTP-SRV-LIN – 10.0.2.10**

**Input**

```bash
systemctl is-active ntpsec
systemctl is-enabled ntpsec
ntpq -pn
ntpq -c rv
```

**Explanation**

- `systemctl is-active ntpsec` : vérifie que le service est actif.
- `systemctl is-enabled ntpsec` : vérifie son démarrage automatique.
- `ntpq -pn` : affiche les sources NTP avec leurs adresses IP, leur stratum et leur accessibilité.
- `ntpq -c rv` : affiche les variables internes du serveur, notamment le stratum et l'état de synchronisation.

**Output – Expected example**

```text
active
enabled

remote          refid       st t when poll reach
=================================================
*Source NTP 1   ...          1 u   12   64   377
+Source NTP 2   ...          1 u   24   64   377
+Source NTP 3   ...          2 u   35   64   377

leap=00, stratum=2
```

**Result**

Le serveur principal est actif et synchronisé.

- `*` : source sélectionnée.
- `+` : source candidate.
- `reach 377` : les huit dernières interrogations ont obtenu une réponse valide.
- `leap=00` : état normal.
- `stratum=2` : serveur synchronisé avec une source de stratum 1 dans cet exemple.

### 4.2 Windows Client and Secondary Server

**Machine : NTP-CLI-WIN – 10.0.2.11**

**Input – PowerShell**

```powershell
Get-Service W32Time | Select-Object Name, Status, StartType
w32tm /query /status
w32tm /query /peers
```

**Explanation**

- `Get-Service W32Time` : vérifie l'état et le type de démarrage du service Windows Time.
- `w32tm /query /status` : affiche la source sélectionnée, le stratum et la dernière synchronisation.
- `w32tm /query /peers` : affiche les sources NTP configurées.

**Output – Expected example**

```text
Name     Status    StartType
----     ------    ---------
W32Time  Running   Automatic

Leap Indicator: 0(no warning)
Stratum: 3
Source: 10.0.2.10,0x8
Last Successful Sync Time: ...

Peer: 10.0.2.10,0x8
Peer: ie.pool.ntp.org,0xA
```

**Result**

Windows utilise notre serveur principal et dispose de sources de secours.

Son stratum correspond au stratum du serveur principal + 1.

Le flag `0x8` indique le mode client NTP. Le flag `0xA` indique le mode client avec utilisation comme source de secours uniquement.

Les autres sources de secours configurées peuvent également apparaître.

### 4.3 Secondary NTP Server Configuration

**Machine : NTP-CLI-WIN – 10.0.2.11**

**Input**

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer' |
    Select-Object Enabled
```

**Explanation**

Vérifie directement dans le registre Windows que le fournisseur NTP Server est activé.

**Output – Expected**

```text
Enabled
-------
      1
```

**Result**

Windows est configuré pour jouer le rôle de serveur NTP secondaire.

**Input**

```powershell
Get-NetUDPEndpoint -LocalPort 123
```

**Explanation**

Vérifie qu'un processus écoute sur le port UDP 123, utilisé par NTP.

**Output – Expected example**

```text
LocalAddress    LocalPort
------------    ---------
0.0.0.0         123
```

**Input**

```powershell
Get-NetFirewallPortFilter |
    Where-Object {
        $_.Protocol -eq 'UDP' -and $_.LocalPort -eq '123'
    } |
    Get-NetFirewallRule |
    Where-Object {
        $_.Direction -eq 'Inbound' -and
        $_.Enabled -eq 'True' -and
        $_.Action -eq 'Allow'
    } |
    Get-NetFirewallAddressFilter
```

**Explanation**

Recherche les règles actives du pare-feu autorisant les connexions entrantes sur UDP 123 et affiche les adresses distantes autorisées.

**Output – Expected example**

```text
LocalAddress  : Any
RemoteAddress : LocalSubnet
```

**Result**

Windows est configuré pour recevoir des requêtes NTP provenant du réseau local.

La capture réseau permettra de confirmer que les clients reçoivent effectivement des réponses.

### 4.4 Linux Client

**Machine : NTP-CLI-LIN – 10.0.2.12**

**Input**

```bash
systemctl is-active chrony
systemctl is-enabled chrony
cat /etc/chrony/sources.d/local-ntp.sources
chronyc -n sources -v
chronyc tracking
```

**Explanation**

- `systemctl is-active chrony` : vérifie que Chrony fonctionne.
- `systemctl is-enabled chrony` : vérifie son démarrage automatique.
- `cat` : affiche les sources internes configurées.
- `chronyc -n sources -v` : affiche les sources et leur état.
- `chronyc tracking` : affiche l'état de synchronisation du client.

**Output – Expected example**

```text
active
enabled

server 10.0.2.10 iburst prefer minpoll 4 maxpoll 6
server 10.0.2.11 iburst minpoll 4 maxpoll 6
```

```text
MS Name/IP address    Stratum Poll Reach LastRx
================================================
^* 10.0.2.10                2    6   377     12
^+ 10.0.2.11                3    6   377     15
```

```text
Reference ID    : 0A00020A (10.0.2.10)
Stratum         : 3
Leap status     : Normal
```

**Result**

Le client Linux utilise notre serveur principal et possède Windows comme source secondaire.

- `prefer` : privilégie le serveur principal lorsqu'il est sélectionnable.
- `iburst` : accélère l'acquisition initiale des mesures.
- `minpoll 4` : intervalle minimum de 16 secondes.
- `maxpoll 6` : intervalle maximum de 64 secondes.
- `^*` : source sélectionnée.
- `^+` : source acceptable participant à la synchronisation.
- `^?` : source non sélectionnable.

Le symbole de la source secondaire peut varier selon les mesures de Chrony.

### 4.5 Time Zone

Notre infrastructure étant hébergée en Irlande, les fuseaux horaires doivent correspondre à Dublin.

**Machine : NTP-SRV-LIN et NTP-CLI-LIN**

**Input**

```bash
timedatectl
```

**Output – Expected**

```text
Time zone: Europe/Dublin
System clock synchronized: yes
```

**Machine : NTP-CLI-WIN**

**Input**

```powershell
tzutil /g
```

**Output – Expected**

```text
GMT Standard Time
```

**Explanation**

Ces commandes affichent le fuseau horaire configuré sur les machines.

### 4.6 Proof of Client Communication

**Machine : NTP-SRV-LIN – 10.0.2.10**

**Input**

```bash
sudo ntpq -c mrulist
```

**Explanation**

`mrulist` signifie Most Recently Used List.

Cette commande affiche les clients ayant récemment communiqué avec notre serveur NTP.

- `lstint` : temps écoulé depuis le dernier paquet.
- `avgint` : intervalle moyen entre les paquets.
- `ct` : nombre de paquets enregistrés.
- `remote address` : adresse du client.

**Output – Expected example**

```text
lstint avgint ... ct ... remote address
    12     64 ... 15 ... 10.0.2.11
     5     64 ... 18 ... 10.0.2.12
```

**Result**

Les adresses des deux clients apparaissent dans la liste des machines ayant communiqué avec notre serveur.

Cette commande dépend des paramètres de monitoring et des restrictions NTPsec. Si elle est indisponible, nous utilisons la capture réseau ci-dessous.

**Input**

```bash
sudo tcpdump -ni any 'udp port 123 and (host 10.0.2.11 or host 10.0.2.12)'
```

**Explanation**

- `tcpdump` : capture les paquets réseau.
- `-n` : désactive la résolution DNS.
- `-i any` : écoute toutes les interfaces réseau.
- `udp port 123` : filtre uniquement les communications NTP.
- `host` : sélectionne les communications avec nos deux clients.

**Output – Expected example**

```text
10.0.2.11.123 > 10.0.2.10.123: NTPv4, Client
10.0.2.10.123 > 10.0.2.11.123: NTPv4, Server

10.0.2.12.45678 > 10.0.2.10.123: NTPv4, Client
10.0.2.10.123 > 10.0.2.12.45678: NTPv4, Server
```

**Result**

Les clients Windows et Linux envoient des requêtes NTP au serveur principal, qui leur transmet des réponses.

Nous avons ainsi une preuve réseau de la communication entre les trois machines.

Arrêter la capture avec Ctrl+C.

### 4.7 Normal Operation Logs

**Machine : NTP-CLI-WIN**

**Input**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Microsoft-Windows-Time-Service'
} -MaxEvents 10 |
    Format-List TimeCreated, Id, Message
```

**Explanation**

Récupère les dix derniers événements Windows Time avec leur date, leur identifiant et leur message.

**Output – Possible example**

```text
Id      : 35
Message : The time service is now synchronizing
          the system time with the time source
          10.0.2.10.

Id      : 37
Message : The time provider NtpClient is currently
          receiving valid time data from 10.0.2.10.
```

**Machine : NTP-CLI-LIN**

**Input**

```bash
sudo journalctl -u chrony -n 20 --no-pager
```

**Explanation**

- `-u chrony` : sélectionne les journaux Chrony.
- `-n 20` : affiche les vingt dernières lignes.
- `--no-pager` : affiche directement les résultats.

**Output – Possible example**

```text
chronyd: Selected source 10.0.2.10
```

**Result**

Les journaux disponibles documentent la synchronisation des clients avec notre serveur principal.

---

## 5. Phase 2 – Failover

### 5.1 Stop the Primary NTP Server

**Machine : NTP-SRV-LIN – 10.0.2.10**

**Input**

```bash
date
sudo systemctl stop ntpsec
systemctl is-active ntpsec
```

**Explanation**

- `date` : relève l'heure de la panne.
- `systemctl stop ntpsec` : arrête volontairement le serveur NTP.
- `systemctl is-active ntpsec` : vérifie que le service est arrêté.

**Output – Expected**

```text
inactive
```

**Result**

Le serveur principal ne distribue plus l'heure.

La machine reste accessible en SSH et sa configuration reste inchangée.

### 5.2 Proof of Primary Server Failure

**Machine : NTP-CLI-WIN – 10.0.2.11**

**Input**

```powershell
w32tm /stripchart /computer:10.0.2.10 /dataonly /samples:3
```

**Explanation**

- `/stripchart` : interroge un serveur NTP et mesure le décalage horaire.
- `/computer` : définit le serveur à interroger.
- `/dataonly` : affiche les mesures.
- `/samples:3` : effectue trois tentatives.

**Output – Possible example**

```text
Tracking 10.0.2.10 [10.0.2.10:123].

error: 0x800705B4
error: 0x800705B4
error: 0x800705B4
```

**Result**

Le serveur principal ne répond plus aux requêtes NTP.

L'erreur 0x800705B4 correspond à un délai d'attente dépassé.

### 5.3 Primary Server Logs

**Machine : NTP-SRV-LIN – 10.0.2.10**

**Input**

```bash
sudo journalctl -u ntpsec -n 15 --no-pager
```

**Explanation**

Affiche les quinze derniers événements du service NTPsec afin de retrouver les traces de son arrêt.

**Output – Expected example**

```text
systemd: Stopping ntpsec.service...
systemd: ntpsec.service: Deactivated successfully.
systemd: Stopped ntpsec.service.
```

**Result**

Les journaux confirment l'arrêt volontaire de notre serveur NTP principal.

### 5.4 Windows Automatic Failover

**Machine : NTP-CLI-WIN – 10.0.2.11**

**Input**

```powershell
while ($true) {
    Get-Date -Format "HH:mm:ss"
    w32tm /query /source
    Start-Sleep -Seconds 5
}
```

**Explanation**

Cette boucle affiche toutes les cinq secondes l'heure actuelle et la source utilisée par Windows.

Elle permet d'observer le changement de source sans forcer la resynchronisation.

**Output – Expected example**

```text
16:10:00
10.0.2.10,0x8

16:10:05
10.0.2.10,0x8

...

16:13:30
ie.pool.ntp.org,0xA
```

**Result**

Windows sélectionne une source NTP de secours après avoir détecté l'indisponibilité du serveur principal.

La source sélectionnée peut être le pool irlandais ou une autre source de secours configurée.

Arrêter la boucle avec Ctrl+C.

**Input – Verification**

```powershell
w32tm /query /status
w32tm /query /peers
```

**Explanation**

Vérifie la nouvelle source, le stratum, l'état des pairs et la dernière synchronisation réussie.

**Output – Expected example**

```text
Leap Indicator: 0(no warning)
Stratum: 3
Source: ie.pool.ntp.org,0xA
Last Successful Sync Time: ...
```

**Result**

Windows a sélectionné une source externe de secours.

La dernière synchronisation réussie doit être postérieure à l'heure de la panne.

### 5.5 Windows Failover Logs

**Machine : NTP-CLI-WIN – 10.0.2.11**

**Input**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Microsoft-Windows-Time-Service'
} -MaxEvents 10 |
    Format-List TimeCreated, Id, Message
```

**Explanation**

Affiche les derniers événements Windows Time afin de retrouver les messages liés à la perte du serveur principal et à la sélection de la nouvelle source.

**Output – Possible example**

```text
Id      : 37
Message : The time provider NtpClient is currently
          receiving valid time data from
          ie.pool.ntp.org.

Id      : 35
Message : The time service is now synchronizing
          the system time with the time source
          ie.pool.ntp.org.
```

**Result**

Les journaux permettent de dater et de documenter la sélection de la source de secours.

Les événements affichés doivent être postérieurs à la panne.

### 5.6 Linux Automatic Failover

**Machine : NTP-CLI-LIN – 10.0.2.12**

**Input**

```bash
watch -n 5 'chronyc -n sources -v'
```

**Explanation**

- `watch` : répète automatiquement une commande.
- `-n 5` : actualise l'affichage toutes les cinq secondes.
- `chronyc -n sources -v` : affiche les sources NTP et leur état.

Cette commande permet d'observer le basculement automatique de Linux.

**Output – Expected example**

```text
MS Name/IP address    Stratum Poll Reach LastRx
================================================
^? 10.0.2.10                2    6     0    520
^* 10.0.2.11                3    6   377     12
```

**Result**

- Le serveur principal devient non sélectionnable.
- Son compteur Reach diminue progressivement.
- Le serveur Windows devient la source sélectionnée.

Arrêter watch avec Ctrl+C.

### 5.7 Linux Synchronization Verification

**Machine : NTP-CLI-LIN – 10.0.2.12**

**Input**

```bash
chronyc tracking
chronyc ntpdata 10.0.2.11
```

**Explanation**

- `chronyc tracking` : affiche le stratum, la source de référence et l'état de synchronisation.
- `chronyc ntpdata` : affiche les détails des échanges NTP avec le serveur Windows.

**Output – Expected example**

```text
Reference ID    : 0A00020B (10.0.2.11)
Stratum         : 4
Leap status     : Normal
```

```text
Remote address : 10.0.2.11
Remote port    : 123
Total TX       : 15
Total RX       : 15
Total valid RX : 15
```

**Result**

Linux utilise notre serveur Windows secondaire.

- `Total TX` : nombre de paquets envoyés.
- `Total RX` : nombre de paquets reçus.
- `Total valid RX` : nombre de paquets reçus et considérés comme valides.
- `Leap status: Normal` : état de synchronisation normal.

Le stratum du client Linux correspond au stratum de Windows + 1.

Nous vérifions que les compteurs continuent à augmenter après la panne.

### 5.8 Proof of Failover Communication

**Machine : NTP-CLI-LIN – 10.0.2.12**

**Input**

```bash
sudo tcpdump -ni any 'udp port 123 and host 10.0.2.11'
```

**Explanation**

Capture les échanges NTP entre le client Linux et notre serveur Windows secondaire.

**Output – Expected example**

```text
10.0.2.12.45678 > 10.0.2.11.123: NTPv4, Client
10.0.2.11.123 > 10.0.2.12.45678: NTPv4, Server
```

**Result**

Le client Linux envoie une requête NTP à Windows.

Windows répond et distribue l'heure malgré l'indisponibilité du serveur principal.

La capture réseau, les compteurs NTP et la source sélectionnée prouvent le fonctionnement du serveur secondaire.

Arrêter la capture avec Ctrl+C.

### 5.9 Linux Failover Logs

**Machine : NTP-CLI-LIN – 10.0.2.12**

**Input**

```bash
sudo journalctl -u chrony -n 20 --no-pager
```

**Explanation**

Affiche les vingt dernières lignes du journal Chrony afin de retrouver les événements liés au changement de source.

**Output – Possible example**

```text
chronyd: Selected source 10.0.2.11
```

**Result**

Le journal confirme la sélection de Windows comme nouvelle source horaire lorsque cet événement est disponible.

---

## 6. Phase 3 – Recovery

### 6.1 Restore the Primary NTP Server

**Machine : NTP-SRV-LIN – 10.0.2.10**

**Input**

```bash
sudo systemctl start ntpsec
systemctl is-active ntpsec
ntpq -pn
ntpq -c rv
```

**Explanation**

- `systemctl start ntpsec` : redémarre le service NTP.
- `systemctl is-active ntpsec` : vérifie son fonctionnement.
- `ntpq -pn` : vérifie la sélection d'une source externe.
- `ntpq -c rv` : vérifie le stratum et l'état de synchronisation.

**Output – Expected after synchronization**

```text
active

*Source NTP 1 ...

leap=00, stratum=2
```

**Result**

Le serveur principal est de nouveau actif et synchronisé.

Nous attendons qu'une source valide soit sélectionnée avant de vérifier les clients.

### 6.2 Windows Recovery

**Machine : NTP-CLI-WIN – 10.0.2.11**

**Input**

```powershell
w32tm /query /status
```

**Explanation**

Vérifie la source sélectionnée, le stratum et la dernière synchronisation réussie après la restauration du serveur principal.

**Output – Expected example**

```text
Leap Indicator: 0(no warning)
Stratum: 3
Source: 10.0.2.10,0x8
Last Successful Sync Time: ...
```

**Result**

Windows retrouve notre serveur principal comme source NTP lorsque le processus de sélection le permet.

### 6.3 Linux Recovery

**Machine : NTP-CLI-LIN – 10.0.2.12**

**Input**

```bash
chronyc -n sources -v
chronyc tracking
```

**Explanation**

Vérifie que Chrony sélectionne de nouveau le serveur principal et que l'horloge reste synchronisée.

**Output – Expected example**

```text
MS Name/IP address    Stratum Poll Reach LastRx
================================================
^* 10.0.2.10                2    6   377     12
^+ 10.0.2.11                3    6   377     15
```

```text
Reference ID    : 0A00020A (10.0.2.10)
Stratum         : 3
Leap status     : Normal
```

**Result**

Le client Linux retrouve notre serveur principal comme source préférée lorsque celui-ci redevient sélectionnable.

### 6.4 Proof of Restored Communication

**Machine : NTP-SRV-LIN – 10.0.2.10**

**Input**

```bash
sudo tcpdump -ni any 'udp port 123 and (host 10.0.2.11 or host 10.0.2.12)'
```

**Output – Expected example**

```text
10.0.2.11.123 > 10.0.2.10.123: NTPv4, Client
10.0.2.10.123 > 10.0.2.11.123: NTPv4, Server

10.0.2.12.45678 > 10.0.2.10.123: NTPv4, Client
10.0.2.10.123 > 10.0.2.12.45678: NTPv4, Server
```

**Explanation**

Capture les nouvelles requêtes NTP et les réponses du serveur principal après son redémarrage.

**Result**

Les communications entre le serveur principal et les deux clients sont rétablies.

### 6.5 Recovery Logs

**Machine : NTP-SRV-LIN**

**Input**

```bash
sudo journalctl -u ntpsec -n 20 --no-pager
```

**Machine : NTP-CLI-LIN**

**Input**

```bash
sudo journalctl -u chrony -n 20 --no-pager
```

**Machine : NTP-CLI-WIN**

**Input**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Microsoft-Windows-Time-Service'
} -MaxEvents 10 |
    Format-List TimeCreated, Id, Message
```

**Explanation**

Nous consultons les journaux des trois machines afin de documenter le redémarrage du serveur principal et le retour des clients.

**Output – Possible example**

```text
NTPsec: Started ntpsec.service.

Chrony: Selected source 10.0.2.10

W32Time: The time service is now synchronizing
         with the time source 10.0.2.10.
```

**Result**

Les journaux disponibles permettent de documenter le retour au fonctionnement normal.

---

## 7. Manual Recovery – If Necessary

Si Windows ne sélectionne pas automatiquement une nouvelle source pendant la durée de la démonstration, nous pouvons déclencher une nouvelle découverte.

**Machine : NTP-CLI-WIN**

**Input**

```powershell
w32tm /resync /rediscover
w32tm /query /status
```

**Explanation**

- `/resync` : demande une nouvelle synchronisation.
- `/rediscover` : demande une nouvelle découverte des sources disponibles.

Cette commande est uniquement utilisée si nécessaire.

Un basculement obtenu après cette intervention doit être documenté comme un basculement déclenché manuellement, et non comme un failover automatique.

---

## 8. Acceptance Tests

| Test | Preuve | Validation |
| --- | --- | --- |
| Services NTP actifs | systemctl / Get-Service | A vérifier |
| Serveur Windows secondaire actif | Registre / UDP 123 | A vérifier |
| Pare-feu Windows configuré | RemoteAddress | A vérifier |
| Sources principales et secondaires | w32tm / chronyc | A vérifier |
| Stratum cohérent | ntpq / w32tm / chronyc | A vérifier |
| Fuseaux horaires cohérents | timedatectl / tzutil | A vérifier |
| Communication initiale | mrulist / tcpdump | A vérifier |
| Arrêt du serveur principal | systemctl / stripchart | A vérifier |
| Basculement Windows | w32tm / logs | A vérifier |
| Basculement Linux | chronyc / logs | A vérifier |
| Communication Linux-Windows | tcpdump / ntpdata | A vérifier |
| Restauration du serveur principal | systemctl / ntpq | A vérifier |
| Retour à la source principale | w32tm / chronyc | A vérifier |
| Communication rétablie | tcpdump / logs | A vérifier |

## 9. Summary

| Phase | Serveur principal | Source Windows | Source Linux |
| --- | --- | --- | --- |
| Normal Operation | Active | 10.0.2.10 | 10.0.2.10 |
| Failover | Inactive | Source externe de secours | 10.0.2.11 |
| Recovery | Active | 10.0.2.10 | 10.0.2.10 |

Ce tableau représente le comportement attendu de notre infrastructure.

## 10. Conclusion

Ce scénario permet de démontrer le fonctionnement de notre mécanisme de redondance NTP lors d'une panne du serveur principal.

Les captures réseau, les journaux des services, les compteurs de paquets et les sources sélectionnées permettent de vérifier le fonctionnement de l'infrastructure avant, pendant et après la panne.

Les résultats réels de la démonstration permettront de confirmer la validation du failover et du retour à la normale.

## 11. References

- NTPsec : https://docs.ntpsec.org/
- Chrony : https://chrony-project.org/documentation.html
- Microsoft Windows Time : https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings