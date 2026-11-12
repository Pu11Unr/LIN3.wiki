# [002_NTP] Windows Client Deployment

#### Create a Windows 11 Pro virtual machine on Proxmox.

Machine virtuelle créée sur Proxmox avec les paramètres suivants :

- Nom : NTP-CLI-WIN
- Système : Windows 11 Pro
- CPU : 2 cœurs
- RAM : 4096 Mo
- Disque : 64 Go
- Carte réseau : VirtIO

Installation de Windows 11 Pro et des pilotes VirtIO.

#### Verify network connectivity with the NTP server.

**Input**
```cmd
ipconfig
```

**Output**
```text
IPv4 Address : 10.229.38.103
```

**Input**
```cmd
ping 10.229.38.101
```

**Output**

Ping réussi vers le serveur NTP Linux.

#### Configure the Windows Time service.

**Input**
```cmd
sc config w32time start= auto
net start w32time
```

**Input**
```cmd
w32tm /config /manualpeerlist:"10.229.38.101,0x8" /syncfromflags:manual /update
net stop w32time
net start w32time
w32tm /resync
```

#### Verify the NTP synchronization.

**Input**
```cmd
w32tm /query /source
```

**Output**
```text
10.229.38.101,0x8
```

**Input**
```cmd
w32tm /query /status
```

**Output**
```text
Leap Indicator: 0 (no warning)
Stratum: 3
ReferenceId: 0x0AE52665 (source IP: 10.229.38.101)
Last Successful Sync Time: 12.11.2026 14:09:42
Source: 10.229.38.101,0x8
Poll Interval: 10 (1024s)
```

#### Verify the configured NTP sources.

**Input**
```cmd
w32tm /query /peers
```

**Output**
```text
#Peers: 1

Peer: 10.229.38.101,0x8
State: Active
Mode: 3 (Client)
Stratum: 2
```

#### Verify the NTP logs.

**Input**
```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Microsoft-Windows-Time-Service'
} -MaxEvents 15
```

**Output**
```text
Id 35 : Synchronization with 10.229.38.101,0x8
Id 37 : Receiving valid time data from 10.229.38.101,0x8
```

Les événements 35 et 37 confirment la synchronisation avec le serveur Linux.