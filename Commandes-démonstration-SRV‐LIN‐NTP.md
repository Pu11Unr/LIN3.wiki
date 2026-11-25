# NTP est un service
```bash
systemctl status ntpsec --no-pager
systemctl is-active ntpsec
systemctl is-enabled ntpsec
```
`--no-pager` affiche tout directement (Ex : si la fenêtre n'est pas étendue au maximum, les lignes s'affichent en entier)

# Sources cohérentes avec la position géographique

```bash
grep -nE '^\s*(pool|server)' /etc/ntpsec/ntp.conf
ntpq -pn
```

- `grep -nE …` affiche les sources actives avec leur numéro de ligne (`-n`). Elles doivent toutes être en `*.ie.pool.ntp.org`, c'est-à-dire le pool d'Irlande.
- `ntpq -pn` montre les sources réellement utilisées. La colonne `delay` (environ 40 ms chez vous) est cohérente avec des serveurs proches.

# Stratum égal à 2

```bash
ntpq -c rv | grep -oE 'stratum=[0-9]+'
```

`-o` n'affiche que la partie qui correspond au motif (pas la ligne entière), et `[0-9]+` signifie « un ou plusieurs chiffres ». Attendu : `stratum=2`.


# Fichier NTP

## **Anciennes sources supprimées**


```bash
grep 'metas' /etc/ntpsec/ntp.conf
```
## **iburst désactivé**

```bash
grep -E '^\s*(pool|server)' /etc/ntpsec/ntp.conf | grep iburst
```
## **Configuration propre, sans traces de test**
```bash
grep -niE 'test|todo' /etc/ntpsec/ntp.conf
```


Élément | Rôle
-- | --
-n | Affiche le numéro de ligne avant chaque match.
-i | Recherche insensible à la casse (Test, TODO, tEsT sont tous matchés).
-E | Active les expressions régulières
test\|todo | Matche soit test, soit todo (insensibles à la casse grâce à -i).
/etc/ntpsec/ntp.conf | Fichier cible.

## **Journaux disponibles et cohérents**

```bash
sudo journalctl -u ntpsec --since today --no-pager -o short-iso
sudo journalctl -u ntpsec --since today -p warning --no-pager
```

- `-u ntpsec` limite aux messages du service, et `--since today` aux messages depuis minuit.
- `-o short-iso` affiche des horodatages ISO avec le fuseau (`2026-11-24T10:15:32+00:00`), faciles à contrôler : l'ordre est chronologique et le fuseau est le bon.
- `-p warning` ne garde que les avertissements et pires. S'il n'y en a pas, vous voyez `-- No entries --`, ce qui est un bon signe de cohérence.

## **Fuseau horaire**

```bash
timedatectl list-timezones | grep Dublin
sudo timedatectl set-timezone Europe/Dublin
timedatectl
date '+%Z %z'
```

#### `timedatectl list-timezones | grep Dublin`

| Élément | Rôle |
|---------|------|
| `timedatectl list-timezones` | Liste tous les fuseaux horaires disponibles (base IANA). |
| `\|` | Pipe : envoie la sortie vers `grep`. |
| `grep Dublin` | Filtre les lignes contenant `Dublin`. |

#### `sudo timedatectl set-timezone Europe/Dublin`

| Élément | Rôle |
|---------|------|
| `sudo` | Privilèges root (écriture dans `/etc/localtime` et `/etc/timezone`). |
| `timedatectl set-timezone` | Déplace le lien symbolique `/etc/localtime` vers le fichier IANA correspondant. |
| `Europe/Dublin` | Fuseau cible (Irlande). |

#### `timedatectl`

| Élément | Rôle |
|---------|------|
| *(sans argument)* | Affiche l'état courant : date/heure locale, fuseau actif, statut NTP. |

## Preuve que le serveur dialogue avec les serveurs de temps
```bash
sudo tcpdump -ni any -c 8 udp port 123
```

Élément | Rôle
-- | --
tcpdump | Outil de capture/analyse de paquets au niveau couche 3/4 (BPF).
-n | Pas de résolution DNS inverse : affiche les adresses IP en clair plutôt que les noms d'hôtes. Plus rapide et plus lisible pour un diagnostic.
-i any | Capture sur toutes les interfaces réseau. Utile quand on ne sait pas par quel interface le trafic transite (ou pour un conteneur/pseudo-interface).
-c 8 | Stop après 8 paquets capturés. Évite de bloquer en mode interactif ; idéal pour un test ponctuel.
udp port 123 | Filtre BPF : ne retient que les trames UDP dont le port source ou destination est 123 (port NTP).

## Preuve que les requêtes entrantes Windows et Linux fonctionnent

#### **Côté serveur**, pour prouver que les requêtes arrivent bien :

```bash
sudo tcpdump -ni any udp port 123 and src host 10.229.38.102/103
ntpq -c mrulist
```


- `mrulist` (_most recently used list_) liste les clients qui ont récemment interrogé le serveur, avec leur adresse et le nombre de requêtes. Vos machines Windows et Linux doivent y apparaître.

Flag | Rôle
-- | --
-n | Numérique : ne pas résoudre les adresses IP en noms d'hôtes (pas de lookup DNS inverse). Plus rapide, plus lisible.
-i | Interface : spécifie l'interface de capture. Ici suivi de any → toutes les interfaces.

#### **Depuis le client Linux**

```bash
ntpdig 10.229.38.101
```


#### **Depuis le client Windows** (PowerShell ou cmd, en administrateur)

```
w32tm /stripchart /computer:10.229.38.101 /samples:3 /dataonly
```

`/stripchart` compare l'heure locale à celle du serveur, `/samples:3` fait 3 mesures, et `/dataonly` n'affiche que les valeurs. Une colonne d'écart apparaît pour chaque mesure.

Pour configurer le client Windows de façon permanente :

```
w32tm /config /manualpeerlist:"10.229.38.101" /syncfromflags:manual /update
w32tm /resync
w32tm /query /source
```

`/manualpeerlist` donne le serveur à utiliser, `/syncfromflags:manual` impose cette liste, `/update` prévient le service, et `/resync` force une synchronisation. `/query /source` doit afficher `10.229.38.101`.

