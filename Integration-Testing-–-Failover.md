# Integration Testing – Failover

## 1. Infrastructure

| Machine | Adresse IP | Rôle |
| --- | --- | --- |
| NTP-SRV-LIN | 10.0.2.10 | Serveur NTP principal |
| NTP-CLI-WIN | 10.0.2.11 | Client et serveur NTP secondaire |
| NTP-CLI-LIN | 10.0.2.12 | Client NTP Linux |

## 2. Scenario – Failover

### Given

Les trois machines sont accessibles, les services NTP sont actifs et les deux clients sont synchronisés sur notre serveur principal.

### When

Nous arrêtons le service NTPsec sur le serveur principal.

### Then

Windows bascule vers une source externe de secours et le client Linux se synchronise sur Windows. Nous vérifions ensuite le retour à la normale.

---

## 3. Avant la panne – Normal Operation

### 3.1 Serveur principal – 10.0.2.10

```bash
systemctl is-active ntpsec
ntpq -pn
ntpq -c rv
```

- `systemctl is-active` : vérifie que le service NTPsec est actif.
- `ntpq -pn` : affiche les sources NTP et leurs adresses IP.
- `ntpq -c rv` : affiche le stratum et l'état de synchronisation.

Résultat attendu : `active`, une source sélectionnée avec `*`, `leap=00` et un stratum valide.

### 3.2 Windows – 10.0.2.11

```powershell
Get-Service W32Time
w32tm /query /status
w32tm /query /peers
```

- `Get-Service` : vérifie que Windows Time est démarré.
- `/status` : affiche la source actuelle, le stratum et la dernière synchronisation.
- `/peers` : affiche les sources principales et secondaires configurées.

Résultat attendu : `Running`, source `10.0.2.10` et stratum du serveur principal + 1.

### 3.3 Vérification du rôle secondaire Windows

**Machine : Windows – 10.0.2.11**

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer' | Select-Object Enabled
```

Vérifie que le fournisseur NTP Server est activé dans le registre Windows.

Résultat attendu : `Enabled = 1`.
1 = Serveur NTP activé

```powershell
Get-NetUDPEndpoint -LocalPort 123
```

Vérifie que Windows écoute sur le port UDP 123.

## Vérifications complémentaires

### Capture du trafic NTP sur Windows

**Machine : Windows – 10.0.2.11**

Exécuter PowerShell en administrateur.

```powershell
pktmon filter remove
pktmon filter add -p 123 -t UDP
pktmon start --capture --pkt-size 0 --comp nics -m real-time
```

Cette commande permet de visualiser en temps réel les échanges NTP sur Windows.

**Résultat attendu :**

- Avant la panne : échanges avec le serveur principal (10.0.2.10).
- Pendant la panne : échanges avec le serveur NTP externe de secours.
- Pendant le failover : requêtes et réponses entre Windows et le client Linux (10.0.2.12).
- Après la restauration : reprise des échanges avec le serveur principal.

Pour arrêter la capture, effectuer Ctrl+C puis :

```powershell
pktmon stop
```

Cette vérification permet de confirmer les échanges réseau sans modifier la configuration NTP ni forcer une synchronisation.

### 3.4 Client Linux – 10.0.2.12

```bash
chronyc -n sources -v
chronyc tracking
```

- `sources -v` : affiche les sources NTP et leur état.
- `-n` : affiche les adresses IP sans résolution DNS.
- `tracking` : affiche la source de référence, le stratum et l'état de synchronisation.

Résultat attendu :

```text
^* 10.0.2.10
```

Le symbole `^*` indique la source sélectionnée. Le serveur secondaire `10.0.2.11` doit également apparaître.

Dans `tracking`, vérifier `Leap status: Normal` et le stratum du serveur principal + 1.

```bash
chronyc ntpdata 10.0.2.11
```

Vérifie que Windows fournit déjà des réponses NTP au client Linux avant la panne.

### 3.5 PREUVE – Communication avec le serveur principal

**Machine : Serveur principal – 10.0.2.10**

```bash
sudo tcpdump -ni any 'udp port 123 and (host 10.0.2.11 or host 10.0.2.12)'
```

Capture les échanges NTP avec les deux clients.

- `-n` : désactive la résolution DNS.
- `-i any` : écoute toutes les interfaces.
- `udp port 123` : filtre le trafic NTP.
- `host` : sélectionne les deux clients.

Résultat attendu :

```text
10.0.2.11.123 > 10.0.2.10.123
10.0.2.10.123 > 10.0.2.11.123

10.0.2.12.45678 > 10.0.2.10.123
10.0.2.10.123 > 10.0.2.12.45678
```

Les requêtes et les réponses prouvent que les machines communiquent entre elles. Les ports sources peuvent varier.

Arrêt avec `Ctrl+C`.

---

## 4. Pendant la panne – Failover

### 4.1 Arrêt du serveur principal

**Machine : Serveur principal – 10.0.2.10**

```bash
date
sudo systemctl stop ntpsec
systemctl is-active ntpsec
```

- `date` : relève l'heure de la panne.
- `stop ntpsec` : arrête volontairement le service NTP.
- `is-active` : vérifie que le service est arrêté.

Résultat attendu :

```text
inactive
```

### 4.2 Logs de la panne

**Machine : Serveur principal – 10.0.2.10**

```bash
sudo journalctl -u ntpsec -n 10 --no-pager
```

Affiche les dix derniers événements du service NTPsec.

- `-u` : sélectionne le service.
- `-n 10` : affiche les dix dernières lignes.
- `--no-pager` : affiche directement les résultats.

Résultat attendu : événement confirmant l'arrêt du service.

```text
Stopped ntpsec.service.
```

### 4.3 PREUVE – Le serveur principal ne répond plus

**Machine : Windows – 10.0.2.11**

```powershell
w32tm /stripchart /computer:10.0.2.10 /samples:3 /dataonly
```

Envoie trois requêtes NTP au serveur principal pour vérifier son indisponibilité.

Résultat possible :

```text
error: 0x800705B4
```

Cette erreur correspond à un délai d'attente dépassé.

### 4.4 Basculement Windows

**Machine : Windows – 10.0.2.11**

```powershell
while ($true) {
    Get-Date -Format "HH:mm:ss"
    w32tm /query /source
    Start-Sleep -Seconds 5
}
```

Affiche toutes les cinq secondes la source NTP utilisée par Windows, sans forcer la synchronisation.

Résultat attendu : passage de `10.0.2.10` à une source externe de secours configurée.

Arrêt avec `Ctrl+C`.

```powershell
w32tm /query /status
```

Vérifie que Windows est synchronisé sur sa nouvelle source.

Champs importants :

- `Source` : source externe de secours.
- `Stratum` : stratum valide.
- `Leap Indicator` : 0, aucune alerte.
- `Last Successful Sync Time` : synchronisation réussie après la panne.

### 4.5 Logs du basculement Windows

**Machine : Windows – 10.0.2.11**

```powershell
Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Microsoft-Windows-Time-Service'} -MaxEvents 10 | Format-List TimeCreated,Id,Message
```

Affiche les dix derniers événements Windows Time avec leur date, leur identifiant et leur message.

Événements possibles :

- ID 35 : sélection d'une source de synchronisation.
- ID 37 : réception de données horaires valides.

Vérifier que les événements concernent la nouvelle source et sont postérieurs à la panne.

### 4.6 Basculement Linux

**Machine : Client Linux – 10.0.2.12**

```bash
watch -n 5 'chronyc -n sources -v'
```

Actualise toutes les cinq secondes l'état des sources NTP.

Résultat attendu après le basculement :

```text
^? 10.0.2.10
^* 10.0.2.11
```

- `^?` : source non sélectionnable.
- `^*` : source sélectionnée.
- `Reach` : historique des réponses reçues. Celui du serveur principal diminue progressivement.

Arrêt avec `Ctrl+C`.

```bash
chronyc tracking
```

Vérifie que Linux est synchronisé sur Windows.

Résultat attendu :

```text
Reference ID : 0A00020B (10.0.2.11)
Leap status  : Normal
```

Le stratum Linux doit correspondre au stratum Windows + 1.

### 4.7 PREUVE – Communication Linux et Windows

**Machine : Client Linux – 10.0.2.12**

```bash
sudo tcpdump -ni any 'udp port 123 and host 10.0.2.11'
```

Capture uniquement les échanges NTP entre Linux et Windows.

Résultat attendu :

```text
10.0.2.12.45678 > 10.0.2.11.123
10.0.2.11.123 > 10.0.2.12.45678
```

Linux envoie une requête et Windows répond malgré l'arrêt du serveur principal.

Arrêt avec `Ctrl+C`.

```bash
chronyc ntpdata 10.0.2.11
```

Affiche les détails des échanges NTP avec Windows.

- `Total TX` : paquets envoyés.
- `Total RX` : paquets reçus.
- `Total valid RX` : réponses valides.

Les compteurs doivent continuer à augmenter pendant la panne.

### 4.8 Logs du basculement Linux

**Machine : Client Linux – 10.0.2.12**

```bash
sudo journalctl -u chrony -n 20 --no-pager
```

Affiche les vingt derniers événements Chrony.

Message possible :

```text
Selected source 10.0.2.11
```

Ce message confirme le changement de source lorsqu'il est présent dans les journaux.

---

## 5. Retour à la normale – Recovery

### 5.1 Redémarrage du serveur principal

**Machine : Serveur principal – 10.0.2.10**

```bash
sudo systemctl start ntpsec
systemctl is-active ntpsec
ntpq -pn
ntpq -c rv
```

Redémarre le service et vérifie son état de synchronisation.

Résultat attendu : `active`, une source sélectionnée avec `*` et `leap=00`.

Attendre que le serveur soit synchronisé avant de poursuivre.

```bash
sudo journalctl -u ntpsec -n 10 --no-pager
```

Affiche les logs confirmant le redémarrage du service.

### 5.2 Retour Windows

**Machine : Windows – 10.0.2.11**

```powershell
w32tm /query /status
```

Vérifie le retour vers notre serveur principal.

Résultat attendu :

```text
Source: 10.0.2.10,0x8
```

Vérifier également que la dernière synchronisation est récente.

### 5.3 Retour Linux

**Machine : Client Linux – 10.0.2.12**

```bash
chronyc -n sources -v
chronyc tracking
```

Vérifie le retour à la source principale.

Résultat attendu :

```text
^* 10.0.2.10
```

Le champ `Leap status` doit indiquer `Normal`.

```bash
sudo journalctl -u chrony -n 10 --no-pager
```

Vérifie les événements récents liés au changement de source.

### 5.4 PREUVE – Communication rétablie

**Machine : Serveur principal – 10.0.2.10**

```bash
sudo tcpdump -ni any 'udp port 123 and (host 10.0.2.11 or host 10.0.2.12)'
```

Vérifie que les deux clients échangent de nouveau des requêtes et des réponses NTP avec le serveur principal.

Arrêt avec `Ctrl+C`.

---

## 6. Commande de secours – Uniquement si nécessaire

**Machine : Windows – 10.0.2.11**

```powershell
w32tm /resync /rediscover
```

- `/resync` : demande une nouvelle synchronisation.
- `/rediscover` : relance la découverte des sources NTP.

À utiliser uniquement si Windows ne bascule pas ou ne revient pas sur le serveur principal.

Si cette commande est nécessaire, le changement de source doit être considéré comme déclenché manuellement.

---

## 7. Résultats attendus

| Phase | Serveur principal | Source Windows | Source Linux |
| --- | --- | --- | --- |
| Normal Operation | Actif | 10.0.2.10 | 10.0.2.10 |
| Failover | Arrêté | Source externe | 10.0.2.11 |
| Recovery | Actif | 10.0.2.10 | 10.0.2.10 |

## 8. Conclusion

Le scénario permet de vérifier la redondance de notre infrastructure NTP.

Les sources sélectionnées, les journaux et les captures réseau permettent de confirmer son fonctionnement avant, pendant et après la panne.

La validation finale dépend des résultats réellement obtenus pendant la démonstration.