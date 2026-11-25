# Configuration et validation du client NTP Windows

## 1. Objectif

L'objectif est de configurer le client Windows afin qu'il synchronise automatiquement son horloge avec notre serveur NTP principal. En cas d'indisponibilité de celui-ci, une source secondaire est configurée.

## 2. Configuration

| Paramètre | Valeur |
|---|---|
| Service | Windows Time (W32Time) |
| Serveur NTP principal | 10.0.2.10 |
| Serveur NTP secondaire | ie.pool.ntp.org |
| Protocole | NTP |
| Port | UDP 123 |
| Fuseau horaire | W. Europe Standard Time |
| Intervalle de synchronisation configuré | 64 secondes |

## 3. Tests de validation

### 3.1. Vérification du service NTP


```powershell
Get-Service W32Time
```


### 3.2. Vérification du serveur NTP principal


```powershell
w32tm /query /source
```

```powershell
w32tm /query /peers
```

### 3.3. Vérification du stratum

Nous vérifions que le stratum du client correspond au stratum du serveur principal + 1.

```powershell
w32tm /query /status
```

### 3.4. Vérification de la synchronisation

```powershell
w32tm /query /status /verbose
```

Nous contrôlons la source active, la dernière synchronisation et l'indicateur Leap.

Résultat attendu : Leap Indicator = 0 et dernière synchronisation réussie.

### 3.5. Vérification des sources NTP

Nous vérifions que les anciennes sources NTP ont été supprimées.

```powershell
w32tm /query /peers
```

Seules les deux sources suivantes doivent être présentes :

- 10.0.2.10,0x8
- ie.pool.ntp.org,0xA

### 3.6. Vérification de la configuration

```powershell
w32tm /query /configuration
```

Cette commande permet de vérifier la configuration effective du service Windows Time.

L'option `iburst` n'est pas applicable à Windows Time.

### 3.7. Vérification des journaux NTP

```powershell
Get-WinEvent -ProviderName Microsoft-Windows-Time-Service -MaxEvents 10
```

Les journaux permettent de consulter les événements liés à la synchronisation.

| ID | Description |
|---|---|
| 35 | Synchronisation avec une source NTP |
| 37 | Réception de données NTP valides |
| 47 | Absence de réponse d'une source NTP |
| 135 | Conflit entre les sources NTP |

### 3.8. Vérification du fuseau horaire

```powershell
Get-TimeZone
```

```powershell
Get-Date -Format "dd.MM.yyyy HH:mm:ss zzz"
```

Résultat attendu : W. Europe Standard Time, correspondant au fuseau horaire suisse.

Le changement entre l'heure d'été et l'heure d'hiver est automatique.

### 3.9. Preuve de communication avec le serveur NTP

Nous utilisons Pktmon, un outil de capture réseau intégré à Windows, afin de vérifier les échanges entre le client Windows et notre serveur NTP principal.

```powershell
pktmon filter remove
pktmon filter add NTP -i 10.0.2.10 -t UDP -p 123
pktmon start --capture --comp nics --log-mode real-time
```

Nous attendons une synchronisation automatique, sans forcer celle-ci, afin de démontrer le fonctionnement normal du client.

Résultat attendu : des requêtes et des réponses NTP entre le client Windows et le serveur 10.0.2.10 sur le port UDP 123.

Pour arrêter la capture :

```powershell
pktmon stop
```

# Verification de l'etat de la regle
Get-NetFirewallRule -Name "LIN3-NTP-Server" |
Format-List DisplayName, Enabled, Direction, Action

# Verification des adresses IP
Get-NetFirewallRule -Name "LIN3-NTP-Server" |
Get-NetFirewallAddressFilter

# Verification du protocole et des ports
Get-NetFirewallRule -Name "LIN3-NTP-Server" |
Get-NetFirewallPortFilter


## 4. Conclusion

Les différents tests permettent de vérifier que le client Windows utilise notre serveur NTP principal, que son horloge est correctement synchronisée et que les échanges réseau fonctionnent automatiquement.

La validation finale est confirmée lorsque tous les tests applicables à Windows sont réussis.

## 5. Sources

- [Microsoft - Windows Time Service](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [Microsoft - Pktmon](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/pktmon)
