# Integration Testing – Failover

## 1. Description

L'objectif de ce scénario est de démontrer que notre infrastructure NTP reste fonctionnelle lorsque le serveur de temps principal devient indisponible.

Nous allons vérifier la synchronisation des clients Windows et Linux, simuler une panne du serveur principal, observer le basculement vers les sources de secours, puis rétablir le fonctionnement normal.

## 2. Infrastructure

| Machine | Adresse IP | Service | Rôle |
| --- | --- | --- | --- |
| NTP-SRV-LIN | 10.0.2.10 | NTPsec | Serveur principal |
| NTP-CLI-WIN | 10.0.2.11 | W32Time | Client et serveur secondaire |
| NTP-CLI-LIN | 10.0.2.12 | Chrony | Client Linux |

L'infrastructure est hébergée dans la région AWS Europe (Irlande), eu-west-1.

## 3. Scenario – Failover

### Given

- Nous sommes authentifiés sur les trois machines.
- Les services NTP sont actifs.
- Les deux clients utilisent notre serveur principal.
- Les sources de secours sont configurées et accessibles.

### When

Nous arrêtons volontairement le service NTPsec sur notre serveur principal.

### Then

- Windows sélectionne une source NTP de secours.
- Linux sélectionne le serveur Windows.
- Les clients disposent d'une synchronisation valide.
- Les échanges NTP sont confirmés par des captures réseau.
- Les journaux permettent de documenter le changement de source.
- Après restauration, nous vérifions le retour au serveur principal.

---

## 4. Phase 1 – Normal Operation

Avant de simuler une panne, nous vérifions que l'ensemble de notre infrastructure fonctionne correctement.

### 4.1 Primary NTP Server

**Machine : NTP-SRV-LIN**

**Input**

```bash
systemctl is-active ntpsec
ntpq -pn
ntpq -c rv
```

**Explanation**

- `systemctl is-active ntpsec` : vérifie que le service NTPsec est actif.
- `ntpq -pn` : affiche les sources NTP utilisées par notre serveur, leur stratum et leur accessibilité.
- `ntpq -c rv` : affiche les variables internes du serveur, notamment son stratum et son état de synchronisation.

**Output – Expected example**

```text
active

     remote           refid      st t when poll reach
=====================================================
*Source NTP 1         ...         1 u   12   64   377
+Source NTP 2         ...         2 u   24   64   377
+Source NTP 3         ...         2 u   35   64   377

leap=00, stratum=2
```

**Result**

Le service NTPsec est actif et utilise une source horaire externe.

L'astérisque `*` indique la source sélectionnée. La valeur `377` dans la colonne Reach signifie que les huit dernières interrogations ont obtenu une réponse valide.

La valeur `leap=00` indique un état de synchronisation normal.

Le stratum 2 est donné à titre d'exemple et dépend de la source sélectionnée.

### 4.2 Windows Client

**Machine : NTP-CLI-WIN**

**Input**

```powershell
Get-Service W32Time
w32tm /query /source
w32tm /query /status
```

**Explanation**

- `Get-Service W32Time` : vérifie que le service Windows Time est démarré.
- `w32tm /query /source` : affiche la source horaire actuellement sélectionnée.
- `w32tm /query /status` : affiche le stratum, la dernière synchronisation et les informations relatives à la qualité de la synchronisation.

**Output – Expected example**

```text
Status   Name
------   ----
Running  W32Time

10.0.2.10,0x8

Leap Indicator: 0(no warning)
Stratum: 3
Source: 10.0.2.10,0x8
Last Successful Sync Time: ...
```

**Result**

Windows utilise notre serveur principal 10.0.2.10.

Si le serveur principal possède un stratum de 2, le client Windows doit avoir un stratum de 3.

### 4.3 Linux Client

**Machine : NTP-CLI-LIN**

**Input**

```bash
systemctl is-active chrony
chronyc -n sources -v
chronyc tracking
```

**Explanation**

- `systemctl is-active chrony` : vérifie que le service Chrony fonctionne.
- `chronyc -n sources -v` : affiche les sources NTP, leur accessibilité et la source sélectionnée.
- `chronyc tracking` : affiche les informations de synchronisation du client Linux.

**Output – Expected example**

```text
active

MS Name/IP address    Stratum Poll Reach LastRx
================================================
^* 10.0.2.10                2    6   377     15
^+ 10.0.2.11                3    6   377     20
```

```text
Reference ID    : 0A00020A (10.0.2.10)
Stratum         : 3
Leap status     : Normal
```

**Result**

Linux utilise notre serveur principal.

Le symbole `^*` indique la source sélectionnée. Le serveur Windows est configuré comme source secondaire. Son symbole peut varier selon son état et les critères de sélection de Chrony.

### 4.4 Configuration and Time Zone

Nous vérifions que les sources de secours sont correctement configurées et que les machines utilisent le fuseau horaire correspondant à leur localisation.

#### Windows Client

**Input**

```powershell
Get-TimeZone
w32tm /query /peers
```

**Explanation**

- `Get-TimeZone` : affiche le fuseau horaire de Windows.
- `w32tm /query /peers` : affiche les sources NTP configurées.

**Output – Expected example**

```text
Id: GMT Standard Time

Peer: 10.0.2.10,0x8
Peer: ie.pool.ntp.org,0xA
...
```

Le résultat doit correspondre aux sources réellement configurées par notre script Windows.

#### Linux Client

**Input**

```bash
timedatectl
cat /etc/chrony/sources.d/local-ntp.sources
```

**Explanation**

- `timedatectl` : affiche le fuseau horaire et l'état de synchronisation.
- `cat` : affiche le fichier contenant les deux sources NTP internes.

**Output – Expected**

```text
Time zone: Europe/Dublin
System clock synchronized: yes
```

```text
server 10.0.2.10 iburst prefer minpoll 4 maxpoll 6
server 10.0.2.11 iburst minpoll 4 maxpoll 6
```

#### Primary NTP Server

**Input**

```bash
timedatectl
grep -E '^[[:space:]]*(server|pool)[[:space:]]' /etc/ntpsec/ntp.conf
```

**Explanation**

- `timedatectl` : vérifie le fuseau horaire du serveur.
- `grep -E` : affiche uniquement les lignes actives définissant les sources NTP.

**Output – Expected**

```text
Time zone: Europe/Dublin
```

```text
server 0.ie.pool.ntp.org
server 1.ie.pool.ntp.org
server 2.ie.pool.ntp.org
server 3.ie.pool.ntp.org
```

### 4.5 Proof of Client Communication

Nous vérifions que les deux clients communiquent réellement avec notre serveur de temps.

**Machine : NTP-SRV-LIN**

**Input**

```bash
sudo tcpdump -ni any 'udp port 123 and (host 10.0.2.11 or host 10.0.2.12)'
```

**Explanation**

- `tcpdump` : capture les paquets réseau.
- `-n` : affiche les adresses IP sans résolution DNS.
- `-i any` : surveille toutes les interfaces réseau.
- `udp port 123` : sélectionne uniquement le trafic NTP.
- `host` : limite la capture aux deux clients.

Nous laissons la capture active pendant que les clients interrogent automatiquement notre serveur.

**Output – Expected example**

```text
10.0.2.11.123 > 10.0.2.10.123: NTPv4, Client
10.0.2.10.123 > 10.0.2.11.123: NTPv4, Server

10.0.2.12.45678 > 10.0.2.10.123: NTPv4, Client
10.0.2.10.123 > 10.0.2.12.45678: NTPv4, Server
```

**Result**

Les deux clients envoient des requêtes NTP au serveur principal, qui leur transmet des réponses.

Cette capture constitue une preuve de communication entre les trois machines.

Si nécessaire, nous pouvons générer des requêtes de test depuis Windows.

**Input – NTP-CLI-WIN**

```powershell
w32tm /stripchart /computer:10.0.2.10 /dataonly /samples:5
```

**Explanation**

- `/stripchart` : mesure le décalage horaire avec un serveur NTP.
- `/computer` : définit le serveur à interroger.
- `/dataonly` : affiche uniquement les mesures.
- `/samples:5` : effectue cinq mesures.

**Output – Expected example**

```text
Tracking 10.0.2.10 [10.0.2.10:123].
Collecting 5 samples.

16:05:01, +00.0021567s
16:05:03, +00.0019234s
16:05:05, +00.0023012s
16:05:07, +00.0018763s
16:05:09, +00.0020451s
```

**Result**

Windows reçoit des réponses NTP depuis notre serveur principal.

La commande `w32tm /query /status` permet de confirmer que Windows utilise effectivement ce serveur pour synchroniser son horloge.

Nous arrêtons la capture avec Ctrl+C.

---

## 5. Phase 2 – Failover

### 5.1 Start Log Monitoring

Avant de provoquer la panne, nous préparons le suivi des journaux.

**Machine : NTP-CLI-WIN**

**Input**

```powershell
$TestStart = Get-Date
```

**Explanation**

Cette commande enregistre l'heure de début du test dans une variable PowerShell. Elle sera utilisée pour filtrer les journaux Windows.

Nous conservons la même session PowerShell pendant le scénario.

**Machine : NTP-CLI-LIN**

**Input – Second terminal**

```bash
sudo journalctl -fu chrony
```

**Explanation**

- `journalctl` : consulte les journaux système.
- `-f` : affiche les nouveaux événements en temps réel.
- `-u chrony` : sélectionne uniquement le service Chrony.

Ce terminal reste ouvert pendant toute la durée du failover.

### 5.2 Stop the Primary NTP Server

**Machine : NTP-SRV-LIN**

**Input**

```bash
sudo systemctl stop ntpsec
systemctl is-active ntpsec
```

**Explanation**

- `systemctl stop ntpsec` : arrête volontairement le service NTPsec afin de simuler une panne.
- `systemctl is-active ntpsec` : vérifie que le service est effectivement arrêté.

**Output – Expected**

```text
inactive
```

**Result**

Le serveur principal ne peut plus distribuer l'heure.

La machine reste accessible en SSH. Aucune modification permanente de sa configuration n'est effectuée.

### 5.3 Proof of Primary Server Failure

**Machine : NTP-CLI-WIN**

**Input**

```powershell
w32tm /stripchart /computer:10.0.2.10 /dataonly /samples:3
```

**Explanation**

Nous envoyons trois requêtes NTP au serveur principal afin de vérifier qu'il ne répond plus.

**Output – Possible example**

```text
Tracking 10.0.2.10 [10.0.2.10:123].

error: 0x800705B4
error: 0x800705B4
error: 0x800705B4
```

**Result**

Le serveur principal ne fournit plus de réponse NTP.

L'erreur 0x800705B4 correspond à un délai d'attente dépassé.

### 5.4 Primary Server Logs

**Machine : NTP-SRV-LIN**

**Input**

```bash
sudo journalctl -u ntpsec --since "5 minutes ago" --no-pager
```

**Explanation**

- `-u ntpsec` : sélectionne les journaux du service NTPsec.
- `--since` : limite les résultats aux cinq dernières minutes.
- `--no-pager` : affiche directement les résultats dans le terminal.

**Output – Expected example**

```text
systemd[1]: Stopping ntpsec.service...
systemd[1]: ntpsec.service: Deactivated successfully.
systemd[1]: Stopped ntpsec.service.
```

**Result**

Les journaux confirment l'arrêt volontaire du service NTPsec.

### 5.5 Windows Automatic Failover

**Machine : NTP-CLI-WIN**

**Input**

```powershell
while ($true) {
    Get-Date -Format "HH:mm:ss"
    w32tm /query /source
    Start-Sleep -Seconds 10
}
```

**Explanation**

- `while ($true)` : exécute une boucle continue.
- `Get-Date` : affiche l'heure actuelle.
- `w32tm /query /source` : affiche la source NTP sélectionnée.
- `Start-Sleep` : attend dix secondes avant la prochaine vérification.

Cette boucle permet d'observer le basculement automatique sans redémarrer le service Windows Time.

**Output – Expected example**

```text
16:10:00
10.0.2.10,0x8

16:10:10
10.0.2.10,0x8

...

16:13:30
ie.pool.ntp.org,0xA
```

La source de secours peut également être une autre source configurée, comme time.cloudflare.com ou 169.254.169.123.

Nous arrêtons la boucle avec Ctrl+C.

**Input – Verification**

```powershell
w32tm /query /status
```

**Output – Expected example**

```text
Leap Indicator: 0(no warning)
Stratum: 3
Source: ie.pool.ntp.org,0xA
Last Successful Sync Time: ...
```

**Result**

Windows sélectionne une nouvelle source horaire.

La dernière synchronisation réussie doit être postérieure à l'arrêt du serveur principal afin de confirmer que Windows reçoit de nouvelles informations horaires.

### 5.6 Windows Failover Logs

**Machine : NTP-CLI-WIN**

**Input – Same PowerShell session**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Microsoft-Windows-Time-Service'
    StartTime = $TestStart
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, Message |
    Format-List
```

**Explanation**

- `Get-WinEvent` : récupère les événements Windows.
- `LogName` : sélectionne le journal système.
- `ProviderName` : filtre les événements du service Windows Time.
- `StartTime` : limite les résultats aux événements générés depuis le début du test.
- `Select-Object` : conserve la date, l'identifiant et le message.
- `Format-List` : affiche les informations sous forme de liste.

**Output – Possible example**

```text
TimeCreated : ...
Id          : 37
Message     : The time provider NtpClient is
              currently receiving valid time data
              from ie.pool.ntp.org.

TimeCreated : ...
Id          : 35
Message     : The time service is now synchronizing
              the system time with the time source
              ie.pool.ntp.org.
```

**Result**

Les journaux permettent de confirmer la réception de données horaires valides et le changement de source NTP.

Les événements réellement disponibles seront relevés pendant le test.

### 5.7 Linux Automatic Failover

**Machine : NTP-CLI-LIN**

**Input**

```bash
watch -n 5 'chronyc -n sources -v'
```

**Explanation**

- `watch` : répète automatiquement une commande.
- `-n 5` : actualise l'affichage toutes les cinq secondes.
- `chronyc -n sources -v` : affiche les sources NTP et leur état.

Cette commande permet d'observer le basculement automatique du client Linux.

**Output – Expected example**

```text
MS Name/IP address    Stratum Poll Reach LastRx
================================================
^? 10.0.2.10                2    6     0    520
^* 10.0.2.11                3    6   377     12
```

**Result**

- `^?` : le serveur principal n'est plus sélectionnable.
- `^*` : le serveur Windows est désormais sélectionné.
- `Reach 0` : aucune réponse valide lors des huit dernières interrogations.
- `Reach 377` : les huit dernières interrogations ont obtenu une réponse valide.

La valeur Reach du serveur principal diminue progressivement après la panne. Elle ne passe pas immédiatement à zéro.

Nous quittons watch avec Ctrl+C.

### 5.8 Linux Synchronization Verification

**Machine : NTP-CLI-LIN**

**Input**

```bash
chronyc tracking
chronyc ntpdata 10.0.2.11
```

**Explanation**

- `chronyc tracking` : affiche l'état de synchronisation et le stratum du client.
- `chronyc ntpdata 10.0.2.11` : affiche les informations détaillées concernant les échanges NTP avec Windows.

**Output – Expected example**

```text
Reference ID    : 0A00020B (10.0.2.11)
Stratum         : 4
Leap status     : Normal
```

```text
Remote address  : 10.0.2.11
Remote port     : 123
Total TX        : 15
Total RX        : 15
Total valid RX  : 15
```

**Result**

- `Reference ID` : identifie le serveur Windows.
- `Stratum` : correspond au stratum du serveur Windows + 1.
- `Leap status: Normal` : indique un état de synchronisation normal.
- `Total TX` : nombre de paquets envoyés.
- `Total RX` : nombre de paquets reçus.
- `Total valid RX` : nombre de paquets reçus et considérés comme valides.

Les compteurs doivent progresser pendant le test.

### 5.9 Proof of Failover Communication

**Machine : NTP-CLI-LIN**

**Input**

```bash
sudo tcpdump -ni any 'udp port 123 and host 10.0.2.11'
```

**Explanation**

Cette commande capture uniquement les échanges NTP entre le client Linux et le serveur Windows.

Nous laissons la capture ouverte jusqu'à l'apparition d'une requête et de sa réponse.

**Output – Expected example**

```text
10.0.2.12.45678 > 10.0.2.11.123: NTPv4, Client
10.0.2.11.123 > 10.0.2.12.45678: NTPv4, Server
```

**Result**

Le client Linux envoie une requête NTP à Windows, qui lui transmet une réponse.

Malgré l'arrêt du serveur principal, le serveur secondaire continue à distribuer l'heure.

La capture réseau et le résultat de chronyc tracking permettent de confirmer le fonctionnement du failover.

Nous arrêtons la capture avec Ctrl+C.

### 5.10 Linux Failover Logs

**Machine : NTP-CLI-LIN**

**Input**

```bash
sudo journalctl -u chrony --since "15 minutes ago" --no-pager
```

**Explanation**

Cette commande affiche les journaux Chrony des quinze dernières minutes afin de retrouver les événements liés au changement de source.

**Output – Possible example**

```text
chronyd[...]: Selected source 10.0.2.11
```

**Result**

Les journaux permettent de confirmer et de dater la sélection du serveur Windows comme nouvelle source NTP.

---

## 6. Phase 3 – Recovery

### 6.1 Restore the Primary Server

**Machine : NTP-SRV-LIN**

**Input**

```bash
sudo systemctl start ntpsec
systemctl is-active ntpsec
ntpq -pn
ntpq -c rv
```

**Explanation**

- `systemctl start ntpsec` : remet en service notre serveur principal.
- `systemctl is-active ntpsec` : vérifie son démarrage.
- `ntpq -pn` : vérifie qu'une source externe est sélectionnée.
- `ntpq -c rv` : contrôle le stratum et l'état de synchronisation.

**Output – Expected after synchronization**

```text
active

*Source NTP ...

leap=00, stratum=2
```

**Result**

Le serveur principal est de nouveau actif et synchronisé avec une source horaire externe.

Nous attendons que le serveur soit réellement synchronisé avant de poursuivre.

### 6.2 Windows Recovery

**Machine : NTP-CLI-WIN**

**Input**

```powershell
w32tm /query /source
w32tm /query /status
```

**Explanation**

Nous vérifions si Windows sélectionne de nouveau notre serveur principal après sa restauration.

**Output – Expected example**

```text
10.0.2.10,0x8

Leap Indicator: 0(no warning)
Stratum: 3
Source: 10.0.2.10,0x8
```

**Result**

Le retour au serveur principal doit être constaté dans les résultats.

Si Windows conserve sa source de secours, nous attendons le processus de sélection automatique avant d'effectuer une éventuelle intervention manuelle.

### 6.3 Linux Recovery

**Machine : NTP-CLI-LIN**

**Input**

```bash
chronyc -n sources -v
chronyc tracking
```

**Explanation**

Ces commandes permettent de vérifier la source sélectionnée et l'état de synchronisation après le rétablissement du serveur principal.

**Output – Expected example**

```text
MS Name/IP address    Stratum Poll Reach LastRx
================================================
^* 10.0.2.10                2    6   377     15
^+ 10.0.2.11                3    6   377     20
```

```text
Reference ID    : 0A00020A (10.0.2.10)
Stratum         : 3
Leap status     : Normal
```

**Result**

Le client Linux doit retrouver le serveur principal comme source préférée lorsque celui-ci redevient sélectionnable.

### 6.4 Proof of Restored Communication

**Machine : NTP-SRV-LIN**

**Input**

```bash
sudo tcpdump -ni any 'udp port 123 and (host 10.0.2.11 or host 10.0.2.12)'
```

**Explanation**

Nous capturons de nouveau les échanges NTP entre le serveur principal et les deux clients afin de confirmer le rétablissement des communications.

**Output – Expected example**

```text
10.0.2.11.123 > 10.0.2.10.123: NTPv4, Client
10.0.2.10.123 > 10.0.2.11.123: NTPv4, Server

10.0.2.12.45678 > 10.0.2.10.123: NTPv4, Client
10.0.2.10.123 > 10.0.2.12.45678: NTPv4, Server
```

**Result**

Les deux clients communiquent de nouveau avec notre serveur principal.

Les requêtes et les réponses NTP confirment le rétablissement des échanges réseau.

### 6.5 Recovery Logs

**Input – NTP-SRV-LIN**

```bash
sudo journalctl -u ntpsec --since "15 minutes ago" --no-pager
```

**Input – NTP-CLI-LIN**

```bash
sudo journalctl -u chrony --since "15 minutes ago" --no-pager
```

**Input – NTP-CLI-WIN**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Microsoft-Windows-Time-Service'
    StartTime = $TestStart
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, Message |
    Format-List
```

**Explanation**

Nous récupérons les événements des trois services afin de retrouver les traces du redémarrage du serveur principal et des changements de source des clients.

**Output – Possible example**

```text
NTPsec: Started ntpsec.service.

Chrony: Selected source 10.0.2.10

W32Time: The time service is now synchronizing
         with the time source 10.0.2.10.
```

**Result**

Les journaux permettent de documenter le rétablissement de notre infrastructure NTP.

---

## 7. Acceptance Tests

| Test | Preuve | Validation |
| --- | --- | --- |
| Services NTP actifs | systemctl / Get-Service | À vérifier |
| Source principale sélectionnée | w32tm / chronyc | À vérifier |
| Stratum cohérent | ntpq / w32tm / chronyc | À vérifier |
| Sources de secours configurées | Fichiers et peers NTP | À vérifier |
| Fuseaux horaires cohérents | timedatectl / Get-TimeZone | À vérifier |
| Communication initiale | tcpdump | À vérifier |
| Panne du serveur principal | systemctl / stripchart | À vérifier |
| Basculement Windows | w32tm / événements | À vérifier |
| Basculement Linux | chronyc / journalctl | À vérifier |
| Communication Linux-Windows | tcpdump / ntpdata | À vérifier |
| Restauration du serveur | systemctl / ntpq | À vérifier |
| Retour à la source principale | w32tm / chronyc | À vérifier |
| Communication rétablie | tcpdump | À vérifier |

## 8. Summary

| Phase | Source Windows | Source Linux |
| --- | --- | --- |
| Normal Operation | 10.0.2.10 | 10.0.2.10 |
| Failover | Source externe de secours | 10.0.2.11 |
| Recovery | 10.0.2.10 | 10.0.2.10 |

## 9. Conclusion

Ce scénario permet de vérifier le fonctionnement de notre mécanisme de redondance NTP en cas d'indisponibilité du serveur principal.

La validation repose sur la sélection effective des sources de secours, les états de synchronisation, les journaux des services et les captures des échanges réseau.

Le test sera considéré comme réussi lorsque le fonctionnement pendant la panne et après restauration aura été confirmé par les résultats réels.