## [003_NTP] Windows — Secondary NTP Server

#### Enable the NTP server on Windows.

**Input**
```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer" /v Enabled /t REG_DWORD /d 1 /f
```

#### Allow incoming NTP requests on UDP port 123.

**Input**
```cmd
netsh advfirewall firewall add rule name="LIN3 - NTP Server" dir=in action=allow protocol=UDP localport=123 remoteip=LocalSubnet
```

#### Restart the Windows Time service.

**Input**
```cmd
net stop w32time
net start w32time
```

#### Verify the NTP server configuration.

**Input**
```cmd
w32tm /query /configuration
```

**Output (extrait)**
```text
NtpClient (Local)
Enabled: 1 (Local)
InputProvider: 1 (Local)
Type: NTP (Local)
NtpServer: 10.229.38.101,0x8 (Local)

NtpServer (Local)
DllName: C:\WINDOWS\system32\w32time.dll (Local)
Enabled: 1 (Local)
InputProvider: 0 (Local)
AllowNonstandardModeCombinations: 1 (Local)
```

Le service Windows Time est configuré en tant que client et serveur NTP.

#### Verify that the Windows NTP server is listening on UDP port 123.

**Input**
```cmd
netstat -ano -p UDP | findstr ":123"
```

**Output**
```text
UDP    0.0.0.0:123    *:*    8152
```

#### Verify the firewall configuration.

**Input**
```cmd
netsh advfirewall firewall show rule name="LIN3 - NTP Server"
```

**Output (extrait)**
```text
Rule Name: LIN3 - NTP Server
Enabled:   Yes
Direction: In
RemoteIP:  LocalSubnet
Protocol:  UDP
LocalPort: 123
Action:    Allow
```

Le service NTP est accessible sur le port UDP 123 depuis le sous-réseau local.

#### Configure an external backup NTP source on Windows.

**Input**
```cmd
w32tm /config /manualpeerlist:"10.229.38.101,0x8 ch.pool.ntp.org,0xA" /syncfromflags:manual /update
```

**Output**
```text
The command completed successfully.
```

Le serveur Linux `10.229.38.101` est utilisé comme source principale. Le pool NTP suisse `ch.pool.ntp.org` est configuré comme source de secours avec l'option `0xA`.

#### Apply the NTP configuration.

**Input**
```cmd
net stop w32time
net start w32time
w32tm /resync /rediscover
```

#### Verify primary and secondary NTP sources.

**Input**
```cmd
w32tm /query /peers
```

**Output**
```text
#Peers: 2

Peer: 10.229.38.101,0x8
State: Active
Time Remaining: 1020.2296916s
Mode: 3 (Client)
Stratum: 2 (secondary reference - syncd by (S)NTP)
PeerPoll Interval: 17 (out of valid range)
HostPoll Interval: 10 (1024s)

Peer: ch.pool.ntp.org,0xA
State: Active
Time Remaining: 1020.2539416s
Mode: 3 (Client)
Stratum: 2 (secondary reference - syncd by (S)NTP)
PeerPoll Interval: 17 (out of valid range)
HostPoll Interval: 10 (1024s)
```

Les deux sources NTP sont configurées et détectées comme actives.

#### Configure Windows NTP polling intervals.

**Input**
```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Services\W32Time\Config" /v MinPollInterval /t REG_DWORD /d 6 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Services\W32Time\Config" /v MaxPollInterval /t REG_DWORD /d 6 /f
```

L'intervalle de synchronisation NTP est fixé à 64 secondes.

#### Configure Windows clock adjustment.

**Input**
```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Services\W32Time\Config" /v UpdateInterval /t REG_DWORD /d 100 /f
```

#### Apply the Windows Time configuration.

**Input**
```cmd
w32tm /config /update
net stop w32time
net start w32time
w32tm /resync /rediscover
```

#### Verify Windows synchronization with the primary NTP server.

**Input**
```cmd
w32tm /query /status /verbose
```

**Output**
```text
Leap Indicator: 0(no warning)
Stratum: 3 (secondary reference - syncd by (S)NTP)
Precision: -23 (119.209ns per tick)
Root Delay: 0.0093667s
Root Dispersion: 0.0175058s
ReferenceId: 0x0AE52665 (source IP:  10.229.38.101)
Last Successful Sync Time: 18.11.2026 14:30:33
Source: 10.229.38.101,0x8
Poll Interval: 6 (64s)

Phase Offset: -0.0000002s
ClockRate: 0.0156249s
State Machine: 2 (Sync)
Time Source Flags: 0 (None)
Server Role: 0 (None)
Last Sync Error: 0 (The command completed successfully.)
Time since Last Good Sync Time: 59.2413122s
```

Windows est synchronisé avec le serveur principal. La dispersion est de 17,5 millisecondes et l'intervalle de synchronisation est de 64 secondes.

#### Configure the secondary NTP source on the Linux client.

**Input**
```bash
printf '[Time]\nNTP=\nNTP=10.229.38.101 10.229.38.103\nFallbackNTP=\n' | sudo tee /etc/systemd/timesyncd.conf.d/ntp.conf
sudo systemctl restart systemd-timesyncd
```

#### Verify the Linux client NTP sources.

**Input**
```bash
timedatectl show-timesync -p SystemNTPServers -p ServerAddress
```

**Output**
```text
SystemNTPServers=10.229.38.101 10.229.38.103
ServerAddress=10.229.38.101
```

Le client Linux utilise le serveur NTP principal `10.229.38.101` et dispose du serveur Windows `10.229.38.103` comme source secondaire.

#### Simulate primary NTP server unavailability on the Linux client.

**Input**
```bash
sudo apt install -y iptables
```

**Input**
```bash
sudo iptables -I OUTPUT -d 10.229.38.101 -p udp --dport 123 -j DROP
sudo systemctl restart systemd-timesyncd
```

Une règle temporaire permet de bloquer les requêtes NTP vers le serveur principal depuis le client Linux, sans interrompre les autres machines.

#### Verify synchronization with the secondary NTP server.

**Input**
```bash
sudo journalctl -u systemd-timesyncd -f
```

**Output (extrait)**
```text
Nov 18 13:32:17 ntp-cli-lin systemd-timesyncd[8239]: Contacted time server 10.229.38.103:123 (10.229.38.103).
Nov 18 13:32:17 ntp-cli-lin systemd-timesyncd[8239]: Initial clock synchronization to Wed 2026-11-18 13:32:17.453339 UTC.
```

**Input**
```bash
timedatectl timesync-status
```

**Output**
```text
Server: 10.229.38.103 (10.229.38.103)
Poll interval: 1min 4s (min: 32s; max 34min 8s)
Leap: normal
Version: 3
Stratum: 3
Reference: AE52665
Precision: 1us (-23)
Root distance: 22.666ms (max: 5s)
Offset: +11.728ms
Delay: 9.581ms
Jitter: 0
Packet count: 1
Frequency: +78.719ppm
```

Le client Linux se synchronise correctement avec le serveur secondaire Windows lorsque son accès au serveur principal est bloqué. La distance NTP de 22,666 millisecondes respecte la limite de 5 secondes.



