<html>
<body>
<!--StartFragment--><h1><span> Integration Testing – Failover</span></h1><h2><span>1. Description</span></h2><p><span>L'objectif de ce scénario est de démontrer que notre infrastructure NTP reste fonctionnelle lorsque le serveur de temps principal devient indisponible.</span></p><p><span>Nous allons vérifier la synchronisation des clients Windows et Linux, simuler une panne du serveur principal, observer le basculement vers les sources de secours, puis rétablir le fonctionnement normal.</span></p><h2><span>2. Infrastructure</span></h2>
Machine | Adresse IP | Service | Rôle
-- | -- | -- | --
NTP-SRV-LIN | 10.0.2.10 | NTPsec | Serveur principal
NTP-CLI-WIN | 10.0.2.11 | W32Time | Client et serveur secondaire
NTP-CLI-LIN | 10.0.2.12 | Chrony | Client Linux

<h2><span>8. Conclusion</span></h2><p><span>Ce scénario permet de vérifier le fonctionnement de notre mécanisme de redondance NTP en cas d'indisponibilité du serveur principal.</span></p><p><span>La validation repose sur la sélection effective des sources de secours, les états de synchronisation, les journaux des services et les captures des échanges réseau.</span></p><p><span>Le test sera considéré comme réussi lorsque le fonctionnement pendant la panne et après restauration aura été confirmé par les résultats réels.</span></p><!--EndFragment-->
</body>
</html>