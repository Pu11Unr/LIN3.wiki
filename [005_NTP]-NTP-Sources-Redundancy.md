## [005_NTP] NTP Sources Redundancy

**Related issues:** #18

#### Configure multiple external NTP sources.

**Input**
```bash
sudo nano /etc/ntpsec/ntp.conf
```

**Configuration (extrait)**
```ini
server ntp11.metas.ch
server ntp12.metas.ch
server ntp13.metas.ch

tos maxclock 11
tos minclock 3 minsane 2
```

Le serveur NTP principal dispose de trois sources externes METAS. Le paramètre minsane 2 permet de maintenir la synchronisation avec deux sources valides.

#### Apply the NTP configuration.

**Input**
```bash
sudo systemctl restart ntpsec
```

#### Verify NTP source availability.

**Input**
```bash
ntpq -pn
```

**Output (extrait)**
```text
*195.176.26.204  .PZF.  1 u  28  64  37  8.3503  0.0905  0.4643
 195.176.26.205  .PZF.  1 u  26  64  37  8.6257  0.2398  4.1330
+195.176.26.206  .PZF.  1 u  26  64  37  8.6042  0.0492  0.6448
```

Les trois sources METAS sont accessibles. La source 195.176.26.204 est sélectionnée.

#### Simulate primary NTP source unavailability.

**Input**
```bash
sudo nft add rule inet filter output ip daddr 195.176.26.204 udp dport 123 counter drop
```

Une règle temporaire bloque les requêtes NTP vers la source actuellement sélectionnée, sans arrêter le service NTPsec.

#### Monitor automatic NTP source failover.

**Input**
```bash
watch -n 10 ntpq -pn
```

**Output (extrait)**
```text
 195.176.26.204  .PZF.  1 u  955  64    0  9.6542  0.4783  0.0000
+195.176.26.205  .PZF.  1 u   34  64  377  8.9085  0.1416  2.2836
*195.176.26.206  .PZF.  1 u   37  64  377  8.5305  0.0888  1.1881
```

La source 195.176.26.204 devient inaccessible. Le serveur sélectionne automatiquement la source 195.176.26.206.

#### Verify synchronization after failover.

**Input**
```bash
ntpq -c rv
```

**Output (extrait)**
```text
leap=00
stratum=2
precision=-23
rootdelay=8.273
rootdisp=2.589
rootdist=5.485
refid=195.176.26.206
reftime=eea83419.1eeeef48 2026-11-18T14:26:33.120Z
offset=0.23533
```

Le serveur reste synchronisé avec un Stratum 2 après le basculement vers une autre source METAS.

#### Verify the temporary firewall rule.

**Input**
```bash
sudo nft -a list chain inet filter output
```

**Output**
```text
table inet filter {
    chain output { # handle 3
        type filter hook output priority filter; policy accept;
        ip daddr 195.176.26.204 udp dport 123 counter packets 16 bytes 1216 drop # handle 10
    }
}
```

Le compteur confirme que 16 paquets NTP ont été bloqués vers la source initialement sélectionnée.

#### Restore normal operation.

**Input**
```bash
sudo nft delete rule inet filter output handle 10
```

**Input**
```bash
sudo nft -a list chain inet filter output
```

**Input**
```bash
ntpq -pn
```


