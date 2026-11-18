## [004_NTP] NTP Configuration and Security

**Related issues:** #17

#### Verify the server network configuration.

**Input**
```bash
ip -br addr
```

**Output**
```text
lo      UNKNOWN    127.0.0.1/8 ::1/128
ens18   UP         10.229.38.101/20 fe80::be24:11ff:fec4:bc53/64
```

#### Define the authorized NTP subnet.

| Parameter | Value |
| --- | --- |
| Authorized subnet | 10.229.38.96/28 |
| Subnet mask | 255.255.255.240 |
| First usable IP | 10.229.38.97 |
| Last usable IP | 10.229.38.110 |

| Machine | IP address |
| --- | --- |
| NTP-SRV-LIN | 10.229.38.101 |
| NTP-CLI-WIN | 10.229.38.103 |
| NTP-CLI-LIN | 10.229.38.104 |

#### Configure NTP access restrictions.

**Input**
```bash
sudo nano /etc/ntpsec/ntp.conf
```

**Configuration (extrait)**
```ini
restrict default ignore
restrict source nomodify noquery
restrict 127.0.0.1
restrict ::1
restrict 10.229.38.96 mask 255.255.255.240 kod nomodify noquery limited
```

Les requêtes NTP des clients sont limitées au sous-réseau autorisé.

#### Verify NTP sources without iburst.

**Input**
```bash
grep -E '^server|^pool' /etc/ntpsec/ntp.conf
```

**Output**
```text
server ntp11.metas.ch
server ntp12.metas.ch
server ntp13.metas.ch
```

Les trois sources NTP de METAS sont configurées sans l'option iburst.

#### Verify the permanent firewall configuration.

**Input**
```bash
sudo cat /etc/nftables.conf
```

**Output**
```text
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    iif lo accept
    ct state established,related accept
    ip protocol icmp accept
    ip6 nexthdr icmpv6 accept
    tcp dport 22 accept
    ip saddr 10.229.38.96/28 udp dport 123 accept
  }
  chain forward {
    type filter hook forward priority 0; policy drop;
  }
  chain output {
    type filter hook output priority 0; policy accept;
  }
}
```

Les nouvelles requêtes NTP entrantes sur UDP 123 sont autorisées depuis le sous-réseau 10.229.38.96/28.

#### Verify the active firewall rules.

**Input**
```bash
sudo nft list ruleset
```

**Output**
```text
table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;
        iif "lo" accept
        ct state established,related accept
        ip protocol icmp accept
        ip6 nexthdr ipv6-icmp accept
        tcp dport 22 accept
        ip saddr 10.229.38.96/28 udp dport 123 accept
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}
```

#### Verify firewall startup configuration.

**Input**
```bash
sudo systemctl is-enabled nftables
```

**Output**
```text
enabled
```

#### Apply the NTP configuration.

**Input**
```bash
sudo systemctl restart ntpsec
```

#### Verify the NTP service.

**Input**
```bash
systemctl status ntpsec --no-pager
```

**Output (extrait)**
```text
ntpsec.service - Network Time Service
Loaded: loaded (/usr/lib/systemd/system/ntpsec.service; enabled; preset: enabled)
Active: active (running)
Main PID: 5367 (ntpd)
```

#### Verify NTP synchronization.

**Input**
```bash
ntpq -c rv | grep -E 'leap=|stratum='
```

**Output**
```text
leap=00, stratum=2, precision=-23, rootdelay=32.348, rootdisp=440.089,
```

Le serveur NTP principal est synchronisé après l'application de la configuration.

#### Verify access from the authorized Windows client.

**Input**
```cmd
w32tm /stripchart /computer:10.229.38.101 /dataonly /samples:5
```

**Output**
```text
Tracking 10.229.38.101 [10.229.38.101:123].
Collecting 5 samples.
The current time is 18.11.2026 14:51:48.
14:51:48, -00.0026908s
14:51:50, -00.0004488s
14:51:52, -00.0005065s
14:51:54, -00.0004796s
14:51:56, -00.0004843s
```

Le client Windows reçoit correctement les réponses NTP du serveur principal.

#### Verify access from the authorized Linux client.

**Input**
```bash
timedatectl timesync-status
```

**Output**
```text
Server: 10.229.38.101 (10.229.38.101)
Poll interval: 1min 4s (min: 32s; max 34min 8s)
Leap: normal
Version: 4
Stratum: 2
Reference: C3B01ACD
Precision: 1us (-23)
Root distance: 457.328ms (max: 5s)
Offset: +293us
Delay: 762us
Jitter: 0
Packet count: 1
Frequency: -6.152ppm
```

Le client Linux se synchronise correctement avec le serveur principal.

#### Verify access from an unauthorized client.

Test effectué depuis un poste physique du CPNV.

**Input**
```cmd
ipconfig
```

**Output (extrait)**
```text
Adresse IPv4 : 10.229.32.147
Masque de sous-réseau : 255.255.240.0
Passerelle par défaut : 10.229.32.1
```

**Input**
```cmd
w32tm /stripchart /computer:10.229.38.101 /dataonly /samples:5
```

**Output**
```text
Suivi de 10.229.38.101 [10.229.38.101:123].
Collecte de 5 échantillons.
L’heure actuelle est 18.11.2026 14:53:58.
14:53:58, erreur: 0x800705B4
14:54:01, erreur: 0x800705B4
```

Le poste non autorisé ne reçoit aucune réponse NTP.

#### Test results

| Test | Result |
| --- | --- |
| NTP subnet restrictions | Passed |
| NTP configuration cleanup | Passed |
| iburst disabled | Passed |
| UDP 123 firewall configuration | Passed |
| Firewall enabled at startup | Passed |
| Authorized Windows client | Passed |
| Authorized Linux client | Passed |
| Unauthorized client receives no response | Passed |
