## Descriptif du script NTPSEC

---

### En-tête

```bash
#!/usr/bin/env bash
```

Shebang : lance le script avec `bash` trouvé dans le `PATH` (portable).

```bash
set -euo pipefail
```

| Flag | Effet |
|---|---|
| `-e` | Le script s'arrête immédiatement si une commande retourne un code non-zéro |
| `-u` | Erreur si une variable est référencée sans avoir été définie |
| `-o pipefail` | Dans un pipeline (`cmd1 \| cmd2`), le pipeline échoue si n'importe quelle commande échoue (pas seulement la dernière) |

```bash
[[ $EUID -eq 0 ]] || { echo "Il faut root"; exit 1; }
```

Vérifie que l'utilisateur courant est root (`EUID=0`). Sinon, message + exit 1.

---

### Variables

```bash
CONF=/etc/ntpsec/ntp.conf
```

Chemin du fichier de configuration NTPSEC.

```bash
SERVERS="0.ie.pool.ntp.org 1.ie.pool.ntp.org 2.ie.pool.ntp.org 3.ie.pool.ntp.org"
```

Liste des pools NTP irlandais (4 serveurs pour la redondance).

```bash
CLIENT_SUBNET="10.0.1.0"
CLIENT_MASK="255.255.255.0"
```

Plage des clients autorisés à interroger le DC. À adapter.

---

### Installation

```bash
apt-get update
apt-get install -y ntpsec
```

| Flag | Effet |
|---|---|
| `-y` | Répond "yes" automatiquement à tous les prompts (non interactif) |

---

### Écriture de la configuration

```bash
cat > "$CONF" <<EOF
...
EOF
```

`cat` avec here-document (`<<EOF`) : écrit le bloc de texte directement dans `$CONF`. Le `>` (sans `+`) écrase le fichier existant.

> Pourquoi `>` et pas `>>` ? On veut une config propre, sans résidus d'une installation antérieure.

---

#### Section Logging

```c
logfile /var/log/ntpsec/ntp.log
```

Redirige les logs NTPSEC dans un fichier dédié (au lieu du syslog uniquement).

```lua
logconfig = +syspeer +peer +clock +cfgstats +timerall
```

| Flag | Ce qui est loggué |
|---|---|
| `+syspeer` | Événements système liés aux peers (ajout, suppression, changement de statut) |
| `+peer` | Détails par peer (délai, offset, jitter) |
| `+clock` | Événements horloge (discipline, free-run, hold) |
| `+cfgstats` | Changements de configuration |
| `+timerall` | Timers (heartbeat, polling, sélection) |

Le `+` signifie "activer ce canal de log". Sans `+`, c'est désactivé.

---

#### Section Restriction

```c
restrict -4 default kod nomodify notrap nopeer noquery
restrict -6 default kod nomodify notrap nopeer noquery
```

| Élément | Rôle |
|---|---|
| `-4` / `-6` | Applique la règle à IPv4 / IPv6 |
| `default` | S'applique à toute adresse non explicitement listée ensuite |
| `kod` | Envoie un "Keyed Opaque Data" (paquet signé) en réponse aux requêtes suspectes → anti-amplification DDoS |
| `nomodify` | Le client peut interroger l'heure mais ne peut pas modifier la config du serveur |
| `notrap` | Pas de notification "trap" (mécanisme de push NTP) |
| `nopeer` | Le client ne peut pas s'associer en peer (pas de synchro bidirectionnelle) |
| `noquery` | Refuse les requêtes de diagnostic (`ntpq`, `ntpdc`) |

```c
restrict 127.0.0.1
restrict ::1
```

Autorise tout sur localhost (pas de flags restrictifs) → nécessaire pour `ntpq -p` et `ntpdc` locaux.

```c
restrict 10.0.1.0 mask 255.255.255.0 nomodify notrap nopeer
```

| Élément | Rôle |
|---|---|
| `10.0.1.0 mask 255.255.255.0` | Cible le sous-réseau /24 |
| `nomodify` | Les clients peuvent lire l'heure, pas modifier le serveur |
| `notrap` | Pas de trap |
| `nopeer` | Pas d'association peer |
| *(pas de `noquery`)* | Les clients peuvent faire `ntpq` pour diagnostiquer |

> Si vous voulez aussi bloquer `ntpq` depuis les clients, ajoutez `noquery`.

```c
restrict 0.ie.pool.ntp.org nomodify notrap nopeer
```

Même logique pour les pools upstream : ils doivent pouvoir échanger avec le DC, mais pas le modifier.

---

#### Section Sources

```text
server 0.ie.pool.ntp.org
server 1.ie.pool.ntp.org
server 2.ie.pool.ntp.org
server 3.ie.pool.ntp.org
```

| Directive | Rôle |
|---|---|
| `server` | Ajoute un serveur NTP comme source de temps |

> `server` vs `pool` : `server` pointe vers une IP/nom unique. `pool` résout un ensemble de serveurs via DNS round-robin. Ici on utilise `server` avec 4 entrées explicites pour un contrôle fin (et pour pouvoir les restreindre individuellement).

---

### Démarrage

```bash
systemctl enable ntpsec
```

Active le service au boot (crée le symlink dans `multi-user.target.wants`).

```bash
systemctl restart ntpsec
```

Redémarre le service (stop + start) pour appliquer la nouvelle config.

---

### Vérifications

```bash
systemctl is-active ntpsec
```

Retourne `active` ou `inactive`. Avec `set -e`, si le service n'est pas actif, le script s'arrête.

```bash
systemctl is-enabled ntpsec
```

Retourne `enabled` ou `disabled`.

```bash
if dpkg -s systemd-timesyncd 2>/dev/null | grep -q "Status: install ok installed"; then
  echo "ECHEC : systemd-timesyncd est encore installé."
  exit 1
fi
```

| Élément | Rôle |
|---|---|
| `dpkg -s systemd-timesyncd` | Statut du paquet |
| `2>/dev/null` | Supprime l'erreur "paquet non trouvé" |
| `\| grep -q` | Recherche silencieuse (`-q` = quiet, pas de sortie) |
| `"Status: install ok installed"` | Confirme que le paquet est bien installé |

`systemd-timesyncd` est le client NTP léger de systemd. S'il est présent, il est en concurrence avec NTPSEC sur le port 123.

```bash
grep -E '^\s*(pool|server)' "$CONF"
```

Affiche les lignes `pool` ou `server` de la config (vérification visuelle).

| Flag | Effet |
|---|---|
| `-E` | Expressions régulières étendues |
| `^\s*` | Début de ligne + espaces optionnels |

```bash
ss -uln | grep -E ':123\b' > /dev/null
```

| Flag | Effet |
|---|---|
| `-u` | Sockets UDP uniquement |
| `-l` | Sockets en listen uniquement |
| `-n` | Noms non résolus (IP numériques) |
| `:123\b` | Port 123 (NTP) + `\b` = boundary de mot (évite de matcher `:1234`) |

Vérifie que NTPSEC écoute bien sur l'UDP/123.

---

### Attente de synchronisation

```bash
synced() { ntpq -pn | grep '^\*' > /dev/null; }
```

Fonction bash : retourne 0 (succès) si `ntpq -pn` montre un peer précédé de `*` (le peer sélectionné, c'est-à-dire celui utilisé pour discipliner l'horloge).

| Flag `ntpq` | Effet |
|---|---|
| `-p` | Format "peer" (tableau compact) |
| `-n` | Noms non résolus (IP numériques) |

```bash
for _ in {1..120}; do synced && break; sleep 5; done
```

Boucle : 120 itérations × 5 s = 10 minutes max. Dès que `synced` réussit, `break`.

> Pourquoi 10 min ? Sans `iburst`, le premier polling NTP peut prendre 64 s (intervalle initial). Avec 4 serveurs et la sélection, 10 min est un upper bound raisonnable.

```bash
ntpq -p
```

Affiche l'état final des peers (visible dans la sortie du script).

```bash
synced || { echo "ECHEC : pas de synchronisation."; exit 1; }
```

Dernière vérification : si toujours pas de `*`, échec explicite.

---

### Stratum

```bash
ntpq -c rv | grep -o 'stratum=[0-9]*'
```

| Flag | Effet |
|---|---|
| `-c rv` | Envoie la commande `rv` (read variables) à ntpq |
| `grep -o` | N'affiche que la partie matchée (`-o` = only matching) |
| `[0-9]*` | Le nombre du stratum |

Le stratum d'un DC synchro sur des pools (stratum 1) sera typiquement 2.