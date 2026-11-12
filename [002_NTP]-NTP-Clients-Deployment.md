# [002_NTP] Linux client : install NTP and run it as a service (#9)

**Statut : ✅ Validé**

| | |
|---|---|
| Hôte | `ntp-cli-lin` (Ubuntu Server 26.04.1 LTS) |
| Démon NTP choisi | `chrony` 4.8-2ubuntu1 |
| Date | 12.11.2026 |

## 1. Installation de chrony

```bash
sudo apt update
sudo apt install -y chrony
```

```
chrony is already the newest version (4.8-2ubuntu1).
chrony set to manually installed.
```

## 2. Désactivation des mécanismes concurrents

```bash
sudo systemctl disable --now systemd-timesyncd
sudo systemctl mask systemd-timesyncd
timedatectl set-ntp false
sudo apt purge -y ntp openntpd
```

```
Created symlink '/etc/systemd/system/systemd-timesyncd.service' → '/dev/null'.
Package 'ntp' is not installed, so not removed
Package 'openntpd' is not installed, so not removed
```

## 3. Activation au démarrage et démarrage

```bash
sudo systemctl enable --now chrony
```

```
Created symlink '/etc/systemd/system/multi-user.target.wants/chrony.service' → '/usr/lib/systemd/system/chrony.service'.
```

## 4. Vérifications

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
   Main PID: 8303 (chronyd-starter)
enabled      # chrony
inactive     # systemd-timesyncd
masked       # systemd-timesyncd
```

## 5. Test de survie au reboot

```bash
sudo reboot
# reconnexion SSH
systemctl is-active chrony && systemctl is-enabled chrony
```

```
active
enabled
```

## Remarque

`chronyc tracking` indique `Not synchronised` (Stratum 0) : c'est attendu à ce stade. Cette issue ne couvre que l'installation et le service ; les sources NTP seront définies dans #10 (configuration de `chrony.conf`).