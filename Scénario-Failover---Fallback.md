# LIN3 – Commandes de démonstration NTP (issues #1, #2, #3)

Uniquement des commandes de **vérification** : aucune modification de configuration. Seuls les scénarios demandés (décalage de -10 min, arrêt du serveur) agissent sur le système.

**Hypothèses :** serveur NTP (Linux, ntpsec) = `10.0.2.10`, client Windows = `10.0.2.11` (secondaire des clients Linux), sous-réseau = `10.0.2.0/24`. À adapter.

**Droits :** sur les machines Linux, l'utilisateur n'est pas root : préfixer par `sudo` les commandes `systemctl stop|start`, `date -s`, `tcpdump`, `iptables` (et `ntpq -c mrulist` si refusé).

**Logs ntpsec :** il n'y a pas de fichier `ntp.log`. Les logs sont (1) le journal systemd (`journalctl -u ntpsec`) et (2) les fichiers de statistiques `loopstats` et `peerstats` dans `/var/log/ntpsec/`.

---

# [001] Serveur NTP (ntpsec, Linux)

## NTP est un service

```bash
systemctl is-active ntpsec
```

Affiche `active` si le service tourne. `is-active` : interroge l'état courant de l'unité `ntpsec`.

```bash
systemctl is-enabled ntpsec
```

Affiche `enabled` si le service démarre automatiquement au boot. `is-enabled` : interroge le démarrage automatique.

```bash
systemctl status ntpsec --no-pager
```

Statut détaillé (état, PID, dernières lignes de log). `--no-pager` : affiche tout directement, sans passer par `less`.

## Primaires cohérents avec la position géographique

```bash
grep -E '^\s*(pool|server)' /etc/ntpsec/ntp.conf
```

Liste les sources de temps actives du fichier de config. `-E` : expression régulière étendue. `^\s*` : début de ligne (espaces tolérés). `(pool|server)` : lignes commençant par `pool` ou `server`. Les lignes commentées (`#`) sont exclues.

## Stratum = 2

```bash
ntpq -c rv | grep -o 'stratum=[0-9]*'
```

Affiche le stratum du serveur local. `ntpq -c rv` : exécute la commande `rv` (readvar) qui lit les variables du démon. `grep -o` : n'affiche que la partie qui correspond au motif `stratum=` suivi de chiffres.

```bash
ntpq -pn
```

Tableau des sources. `-p` : liste les pairs (sources). `-n` : adresses IP numériques, sans résolution DNS. Colonnes : `remote` (source), `refid` (source de la source), `st` (stratum de la source, doit être 1 pour avoir stratum 2), `t` (type : u = unicast), `when` (secondes depuis la dernière réponse), `poll` (intervalle d'interrogation), `reach` (historique des réponses en octal, 377 = 8/8 reçues), `delay`, `offset` (écart en ms), `jitter`. Premier caractère : `*` source sélectionnée, `+` candidate, `-` écartée, `x` fausse, espace = rejetée.

## Config du fichier NTP

```bash
grep -nE '^\s*(pool|server|peer)' /etc/ntpsec/ntp.conf
```

Anciennes sources supprimées : seules nos sources doivent apparaître. `-n` : affiche le numéro de ligne.

```bash
grep -n restrict /etc/ntpsec/ntp.conf
```

Restriction par sous-réseau dans la config : affiche toutes les lignes `restrict` avec leur numéro de ligne.

```bash
iptables -L INPUT -n -v --line-numbers
```

Règles pare-feu entrantes. `-L INPUT` : liste la chaîne INPUT. `-n` : numérique. `-v` : détaillé, avec les compteurs de paquets et d'octets. `--line-numbers` : numérote les règles.

```bash
grep -n iburst /etc/ntpsec/ntp.conf
```

Option `iburst` non activée : aucune ligne ne doit s'afficher. `-n` : numéro de ligne.

```bash
grep -vE '^\s*(#|$)' /etc/ntpsec/ntp.conf
```

Affiche la config nettoyée pour prouver qu'elle est propre. `-v` : inverse (affiche les lignes qui ne correspondent PAS). `-E` : regex étendue. `^\s*(#|$)` : lignes vides ou commentées.

```bash
grep -niE 'test|todo' /etc/ntpsec/ntp.conf
```

Aucune trace de test : aucune ligne ne doit s'afficher. `-n` : numéro de ligne. `-i` : insensible à la casse. `-E` : regex étendue.

## Logs disponibles et cohérents

```bash
journalctl -u ntpsec -n 50 --no-pager
```

Journal systemd du service. `-u ntpsec` : filtre sur l'unité `ntpsec`. `-n 50` : les 50 dernières lignes. `--no-pager` : sortie directe.

```bash
ls -la /var/log/ntpsec/
```

Liste les fichiers de statistiques ntpsec (`loopstats`, `peerstats` et leurs archives `.gz` quotidiennes). `-l` : format détaillé. `-a` : inclut les fichiers cachés.

```bash
tail -n 20 /var/log/ntpsec/peerstats
```

Statistiques par source. `tail -n 20` : les 20 dernières lignes. Colonnes : jour (MJD), secondes depuis minuit UTC, adresse de la source, statut (hex), offset (s), délai (s), dispersion (s), jitter (s).

```bash
tail -n 20 /var/log/ntpsec/loopstats
```

Statistiques de la boucle de discipline de l'horloge locale. Colonnes : jour (MJD), secondes depuis minuit UTC, offset (s), dérive de fréquence (ppm), jitter (s), jitter de fréquence (ppm), constante de temps de la boucle.

```bash
grep -E 'statsdir|filegen' /etc/ntpsec/ntp.conf
```

Montre où et comment les statistiques sont générées. `statsdir` : dossier des fichiers. `filegen` : définition de chaque fichier (loopstats, peerstats…).

## Fuseau horaire cohérent

```bash
timedatectl
```

Affiche l'heure locale, l'heure UTC, le fuseau (`Time zone`, doit être `Europe/Zurich`) et `System clock synchronized: yes/no`.

## Serveur secondaire de failover

```bash
ntpq -pn
```

Doit montrer au moins deux sources : une avec `*` (sélectionnée), les autres avec `+` ou `-` (prêtes à prendre le relais). Voir la description des colonnes plus haut.

## PREUVE : le serveur dialogue avec ses upstreams

```bash
ntpq -pn
```

Preuve par `reach` (377 = toutes les requêtes ont reçu une réponse), `when` (récent) et `offset` (petit).

```bash
ntpq -c associations
```

Liste les associations NTP actives. `-c associations` : commande qui affiche, pour chaque source, son identifiant (`assid`), son statut (`status`), son état (`reach`, `sel_*` = sélectionné ou non) et son adresse.

```bash
tcpdump -ni any -c 10 'udp port 123 and not src net 10.0.2.0/24'
```

Capture les paquets échangés avec les upstreams. `-n` : pas de résolution DNS. `-i any` : toutes les interfaces. `-c 10` : s'arrête après 10 paquets. Filtre : `udp port 123` (NTP) `and not src net 10.0.2.0/24` (exclut les clients locaux, ne garde que les serveurs externes).

## PREUVE : requêtes entrantes des clients Win et Lin

```bash
tcpdump -ni any 'udp dst port 123 and src net 10.0.2.0/24'
```

Capture les requêtes des clients. `dst port 123` : paquets à destination du port NTP. `src net 10.0.2.0/24` : provenant du sous-réseau. Arrêt avec `Ctrl+C`. Les IP des clients Win et Lin doivent apparaître.

```bash
ntpq -c mrulist
```

Liste des clients les plus récemment vus par le serveur (MRU = Most Recently Used). Affiche l'adresse du client, le nombre de paquets reçus (`ct`), l'intervalle moyen (`avgint`) et le dernier contact (`lstint`).

```bash
iptables -L INPUT -n -v
```

Les compteurs (`pkts`, `bytes`) de la règle ACCEPT sur UDP/123 augmentent à chaque requête cliente. `-L INPUT` : liste la chaîne. `-n` : numérique. `-v` : compteurs.

## Scénario : -10 min, redémarrage, resynchronisation

```bash
systemctl stop ntpsec
```

Arrête le service. `stop` : arrête l'unité.

```bash
sudo date -s "-10 minutes"
```

Décale l'horloge de 10 minutes en arrière. `date -s` : règle l'heure système. `"-10 minutes"` : durée relative interprétée par `date` à partir de l'heure actuelle. Nécessite `sudo`. On évite `date -s "$(date -d '-10 minutes')"` : en locale française, `date -d` produit un texte (`mar 24 nov 2026…`) que `date -s` refuse (`date incorrecte`).

```bash
date
```

Affiche l'heure système : preuve du décalage.

```bash
systemctl start ntpsec
```

Redémarre le service. `start` : démarre l'unité.

```bash
watch -n 10 'date; ntpq -pn'
```

Rafraîchit l'affichage toutes les 10 secondes. `watch -n 10` : exécute la commande toutes les 10 s. Sans `iburst`, la resynchronisation prend quelques minutes. `Ctrl+C` pour quitter.

```bash
ntpq -c rv | grep -E 'offset|stratum'
```

Confirme l'offset final (proche de 0) et le stratum. `-E 'offset|stratum'` : affiche les champs qui contiennent `offset` ou `stratum`.

---

# [002] Clients NTP

## Client Linux (chrony)

### NTP est un service

```bash
systemctl is-active chrony
```

Affiche `active` si chrony tourne.

```bash
systemctl is-enabled chrony
```

Affiche `enabled` si chrony démarre automatiquement.

### Fuseau horaire cohérent

```bash
timedatectl
```

Fuseau (`Time zone`) et état de synchronisation (`System clock synchronized`).

### Config propre

```bash
grep -vE '^\s*(#|$)' /etc/chrony/chrony.conf
```

Config sans commentaires ni lignes vides. `-v` : inverse. `-E` : regex étendue. `^\s*(#|$)` : lignes vides ou commentées.

```bash
cat /etc/chrony/sources.d/local-ntp.sources
```

Affiche le fichier de sources internes (ici nos serveurs avec `iburst`, toléré pour les clients).

```bash
grep -rnE '^\s*(pool|server)' /etc/chrony/
```

Vérifie qu'aucune ancienne source n'est active. `-r` : récursif dans le dossier. `-n` : numéro de ligne. `-E` : regex étendue. Seules les lignes de `local-ntp.sources` doivent apparaître.

```bash
grep -n iburst /etc/chrony/sources.d/local-ntp.sources
```

`iburst` toléré sur les clients : affiche les lignes qui l'utilisent. `-n` : numéro de ligne.

### Source principale = notre serveur, stratum serveur + 1

```bash
chronyc sources -v
```

Liste les sources de chrony. `-v` : ajoute la légende des colonnes. `^*` = source sélectionnée, `^+` = candidate, `^?` = injoignable. Colonne `Reach` (octal, 377 = ok), `LastRx`, `Last sample` (offset mesuré).

```bash
chronyc tracking
```

État de synchronisation. Champs : `Reference ID` (source utilisée, notre serveur), `Stratum` (doit être 3 si le serveur est en 2), `System time` (écart actuel), `Leap status` (`Normal`).

### Logs

```bash
journalctl -u chrony -n 50 --no-pager
```

Journal systemd de chrony. `-u chrony` : filtre sur l'unité. `-n 50` : 50 dernières lignes. `--no-pager` : sortie directe.

### PREUVE : dialogue avec notre serveur

```bash
tcpdump -ni any 'udp port 123 and host 10.0.2.10'
```

Capture les échanges NTP avec le serveur. `-n` : pas de DNS. `-i any` : toutes les interfaces. Filtre : `udp port 123` (NTP) `and host 10.0.2.10` (notre serveur). Arrêt avec `Ctrl+C`.

```bash
chronyc ntpdata 10.0.2.10
```

Détail de l'échange NTP avec ce serveur : stratum, offset, délai, nombre de paquets TX/RX.

```bash
chronyc sourcestats
```

Statistiques de chaque source : nombre d'échantillons, offset estimé, écart-type.

### Scénario -10 min

```bash
systemctl stop chrony
```

Arrête chrony.

```bash
sudo date -s "-10 minutes"
```

Décale l'horloge de -10 min. `date -s` : règle l'heure système. `"-10 minutes"` : durée relative à l'heure actuelle. Nécessite `sudo`.

```bash
systemctl start chrony
```

Redémarre chrony.

```bash
watch -n 5 'date; chronyc tracking | head -n 6'
```

Suit la resynchronisation. `watch -n 5` : exécute toutes les 5 s. `head -n 6` : garde les 6 premières lignes de `tracking`. `Ctrl+C` pour quitter.

## Client Windows (PowerShell administrateur)

### NTP est un service

```powershell
Get-Service w32time
```

Affiche l'état du service Temps Windows (`Status` = `Running`).

### Fuseau horaire cohérent

```powershell
tzutil /g
```

Affiche le fuseau actif (`W. Europe Standard Time`). `/g` : get.

### Configuration, source, stratum

```powershell
w32tm /query /configuration
```

Affiche la config complète du service. `/query` : mode lecture. `/configuration` : paramètres (`Type`, `NtpServer`, `SpecialPollInterval`…).

```powershell
w32tm /query /source
```

Affiche la source de temps actuelle (doit être `10.0.2.10`).

```powershell
w32tm /query /status
```

Statut : `Stratum` (serveur + 1), `Source`, `Last Successful Sync Time`, `Leap Indicator`.

```powershell
w32tm /query /peers
```

Liste les pairs configurés avec leur état et leur dernière synchro.

### Logs

```powershell
Get-WinEvent -LogName System -ProviderName Microsoft-Windows-Time-Service -MaxEvents 20
```

Derniers événements du service de temps. `-LogName System` : journal Système. `-ProviderName` : filtre sur la source `Microsoft-Windows-Time-Service`. `-MaxEvents 20` : les 20 plus récents.

### PREUVE : dialogue avec notre serveur

```powershell
w32tm /stripchart /computer:10.0.2.10 /samples:5 /dataonly
```

Mesure l'écart avec notre serveur. `/computer:` : serveur interrogé. `/samples:5` : 5 mesures. `/dataonly` : données seules, sans graphique. Des réponses (`d:` délai, `o:` offset) prouvent l'échange.

### Scénario -10 min

```powershell
Stop-Service w32time
```

Arrête le service.

```powershell
Set-Date (Get-Date).AddMinutes(-10)
```

Décale l'horloge de -10 min. `Get-Date` : heure actuelle. `.AddMinutes(-10)` : retire 10 minutes. `Set-Date` : applique la nouvelle heure.

```powershell
Start-Service w32time
```

Redémarre le service.

```powershell
w32tm /resync /force
```

Force la resynchronisation immédiate. `/resync` : demande une synchro. `/force` : même si l'écart est grand.

```powershell
w32tm /query /status
```

Vérifie le résultat : `Last Successful Sync Time` récent et `Phase Offset` proche de 0.

---

# [003] Failover

## Preuve de la configuration (avant le scénario)

```powershell
w32tm /query /configuration | Select-String -Pattern 'Enabled|AnnounceFlags'
```

Client Windows : rôle serveur NTP actif. `Select-String -Pattern` : ne garde que les lignes contenant `Enabled` ou `AnnounceFlags`. `Enabled: 1` = serveur NTP actif.

```powershell
w32tm /query /peers
```

Client Windows : sources primaire et secondaire configurées.

```powershell
Get-NetFirewallPortFilter -Protocol UDP | Where-Object LocalPort -eq 123 | Get-NetFirewallRule | Get-NetFirewallAddressFilter
```

Client Windows : restriction au sous-réseau. Enchaîne : filtres de ports UDP, garde ceux sur le port 123, retrouve les règles associées, puis affiche leurs adresses distantes autorisées (`RemoteAddress`).

```bash
chronyc sources -v
```

Client Linux : primaire (`10.0.2.10`) et secondaire (`10.0.2.11`) configurés.

## Scénario : arrêt du serveur NTP

```bash
systemctl stop ntpsec
```

Sur le serveur : arrête ntpsec.

```bash
systemctl is-active ntpsec
```

Sur le serveur : doit afficher `inactive`.

```bash
watch -n 5 'chronyc sources -v'
```

Client Linux : bascule sur `10.0.2.11`. `Reach` de `10.0.2.10` décroît puis passe à `^?`, `10.0.2.11` passe à `^*`. `watch -n 5` : rafraîchit toutes les 5 s.

```bash
chronyc tracking
```

Client Linux : `Reference ID` doit pointer vers `10.0.2.11`.

```bash
tcpdump -ni any 'udp port 123 and host 10.0.2.11'
```

Client Linux : PREUVE du trafic NTP vers le secondaire. `-n` : pas de DNS. `-i any` : toutes les interfaces. Arrêt avec `Ctrl+C`.

```bash
journalctl -u chrony -n 20 --no-pager
```

Client Linux : les 20 dernières lignes du journal (messages de changement de source).

```powershell
w32tm /resync /rediscover
```

Client Windows : relance la découverte des sources. `/rediscover` : redétecte la configuration réseau et les sources disponibles.

```powershell
w32tm /query /source
```

Client Windows : source actuelle (doit être la source secondaire).

```powershell
w32tm /query /peers
```

Client Windows : état des pairs (primaire en échec, secondaire actif).

```powershell
w32tm /query /status
```

Client Windows : `Source` et `Last Successful Sync Time` confirment la bascule.

## Retour à la normale

```bash
systemctl start ntpsec
```

Sur le serveur : redémarre ntpsec.

```bash
chronyc sources
```

Client Linux : retour de `^*` sur `10.0.2.10`.

```powershell
w32tm /query /source
```

Client Windows : retour au primaire.

---

## Références

- ntpsec : <https://docs.ntpsec.org/> (`ntpq`, `ntp.conf`, `ntpsec-ntpq`, statistiques `loopstats`/`peerstats`)
- chrony : <https://chrony-project.org/documentation.html> (`chronyc`)
- Microsoft Learn : *Windows Time service tools and settings* (`w32tm`)