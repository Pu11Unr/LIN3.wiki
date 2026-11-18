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

Le service NTP est maintenant configuré en tant que client et serveur. Windows conserve le serveur Linux `10.229.38.101` comme source principale.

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

#### Configure the secondary NTP server on the Linux client.

**Input**
```bash
printf '[Time]\nNTP=\nNTP=10.229.38.101 10.229.38.103\nFallbackNTP=\n' | sudo tee /etc/systemd/timesyncd.conf.d/ntp.conf
sudo systemctl restart systemd-timesyncd
```

**Input**
```bash
timedatectl show-timesync -p SystemNTPServers -p ServerAddress
```

**Output**
```text
SystemNTPServers=10.229.38.101 10.229.38.103
ServerAddress=10.229.38.101
```

#### Verify Windows synchronization with the primary NTP server.

**Input**
```cmd
w32tm /resync /rediscover
```

**Output**
```text
Sending resync command to local computer
The command completed successfully.
```

**Input**
```cmd
w32tm /query /status
```

**Output**
```text
Leap Indicator: 0(no warning)
Stratum: 3 (secondary reference - syncd by (S)NTP)
Precision: -23 (119.209ns per tick)
Root Delay: 0.0205107s
Root Dispersion: 8.0678219s
ReferenceId: 0x0AE52665 (source IP: 10.229.38.101)
Last Successful Sync Time: 18.11.2026 13:55:28
Source: 10.229.38.101,0x8
Poll Interval: 10 (1024s)
```

Le client Linux possède désormais deux sources NTP. Windows est synchronisé avec le serveur principal.

#### Configure an external backup NTP source on Windows.

**Input**
```cmd
w32tm /config /manualpeerlist:"10.229.38.101,0x8 ch.pool.ntp.org,0xA" /syncfromflags:manual /update
```

**Output**
```text
The command completed successfully.
```

L'option `0xA` permet d'utiliser le pool NTP suisse uniquement comme source de secours.

**Input**
```cmd
net stop w32time
net start w32time
w32tm /resync /rediscover
```

**Output**
```text
The Windows Time service was stopped successfully.
The Windows Time service was started successfully.
Sending resync command to local computer
The command completed successfully.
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

#### Verify the primary NTP source on Windows.

**Input**
```cmd
w32tm /query /source
w32tm /query /status
```

**Output**
```text
10.229.38.101,0x8

Leap Indicator: 0(no warning)
Stratum: 3 (secondary reference - syncd by (S)NTP)
Precision: -23 (119.209ns per tick)
Root Delay: 0.0098307s
Root Dispersion: 7.8927535s
ReferenceId: 0x0AE52665 (source IP: 10.229.38.101)
Last Successful Sync Time: 18.11.2026 14:09:44
Source: 10.229.38.101,0x8
Poll Interval: 10 (1024s)
```

Windows utilise toujours le serveur Linux principal malgré l'ajout d'une source externe de secours.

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

Cette règle temporaire permet de simuler une panne du serveur principal uniquement pour le client Linux, sans interrompre les autres machines.

**Input**
```bash
sudo journalctl -u systemd-timesyncd -f
```

**Output (extrait)**
```text
Server has too large root distance. Disconnecting.
Server has too large root distance. Disconnecting.
```

**Input**
```bash
timedatectl timesync-status
```

**Output**
```text
Server: 10.229.38.103 (10.229.38.103)
Poll interval: 4min 16s (min: 32s; max 34min 8s)
Packet count: 0
```

Le client Linux sélectionne le serveur Windows, mais refuse ses réponses NTP en raison d'une dispersion supérieure à la limite de 5 secondes.

#### Verify Windows Time synchronization settings.

**Input**
```cmd
w32tm /query /configuration | findstr /I "PollInterval LocalClockDispersion"
```

**Output**
```text
MinPollInterval: 10 (Local)
MaxPollInterval: 15 (Local)
LocalClockDispersion: 10 (Local)
SpecialPollInterval: 16384 (Local)
```

#### Optimize Windows NTP polling intervals.

**Input**
```cmd
reg add "
