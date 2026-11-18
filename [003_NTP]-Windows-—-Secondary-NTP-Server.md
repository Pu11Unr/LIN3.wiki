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