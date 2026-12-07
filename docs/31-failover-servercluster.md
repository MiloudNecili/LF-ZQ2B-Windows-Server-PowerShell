# Failover-Servercluster

## Ziel

Einrichten eines Windows-Failoverclusters mit gemeinsamem iSCSI-Speicher, Quorum, Cluster Shared Volumes und einem hochverfügbaren Dateiserver. Zusätzlich wurde Network Load Balancing (NLB) für zwei IIS-Webserver eingerichtet und getestet.

## Netzwerk und Voraussetzungen

- Auf dem Hyper-V-Host die privaten Switches `SAN` und `Heartbeat` erstellt und den beteiligten VMs zugeordnet.
- SAN-Adressen: `Server1` (`10.10.10.1`), `Server2` (`10.10.10.2`) und `Server3` (`10.10.10.3`).
- Heartbeat-Adressen: `Server2` (`10.10.20.2`) und `Server3` (`10.10.20.3`).
- Bestehende Berlin- und Hamburg-Netzwerke weiterverwendet; die Netzwerkadapter von `Server2` nach der Hyper-V-Installation wiederhergestellt.
- `Failover-Clustering` auf `Server2` und `Server3` installiert.
- Bei der Cluster-Validierung traten zunächst Fehler bei Active Directory, IP-Konfiguration und Speicher auf. Fehlende SPNs für `Server3` wurden ergänzt. Die gemeinsam verwendete NLB-IP `192.168.1.222` wurde von der Cluster-Validierung als doppelte IP erkannt. Eine vollständig fehlerfreie Gesamtvalidierung ist nicht belegt.

## Network Load Balancing und IIS

- `NLB` und `Web-Server` (IIS) auf beiden Servern installiert.
- Individuelle IIS-Startseiten für `SERVER2` und `SERVER3` erstellt.
- NLB-Cluster-IP `192.168.1.222`, Betriebsart `Multicast`.
- Unterschiedliche Hostprioritäten eingerichtet: `Server3 = 1`, `Server2 = 2`. Der NLB-Cluster erreichte den Zustand `Converged` mit beiden Hosts.
- DNS-A-Record `nlb.gfnlab.test` auf `192.168.1.222` eingerichtet.
- Die Webseiten beider Server wurden über dieselbe Adresse in Microsoft Edge angezeigt. Die Client-Affinity wurde dafür auf `None` geändert.

![NLB-Webseite auf SERVER2](../images/nlb-browser-server2.png)

![NLB-Webseite auf SERVER3](../images/nlb-browser-server3.png)

## Failovercluster FC

- Cluster `FC` mit `Server2` und `Server3` erstellt; Cluster-IP `192.168.1.150`.
- Beide Clusterknoten wurden als `Up` bestätigt.
- Die Cluster-Netzwerke entsprechend ihrer tatsächlichen Funktion benannt: `Berlin`, `Hamburg`, `SAN` und `Heartbeat`.

## Gemeinsamer iSCSI-Speicher

- Auf `Server1` eine dynamische VHDX `iSCSIData.vhdx` mit 150 GB erstellt und als NTFS-Volume `S:` (`iSCSI-Data`) eingerichtet.
- iSCSI-Target `S2S3Cluster` mit den Initiator-Adressen `10.10.10.2` und `10.10.10.3` erstellt.
- Drei virtuelle iSCSI-Datenträger bereitgestellt: `Quorum` (10 GB), `ClusterData1` (50 GB) und `ClusterData2` (50 GB).
- `Server2` und `Server3` mit dem Target verbunden. Die drei Datenträger wurden auf `Server2` einmalig mit GPT und NTFS initialisiert und zum Cluster hinzugefügt.
- `Clusterdatenträger 2` (10 GB) als Disk Witness für das Quorum eingerichtet.
- `Clusterdatenträger 1` (50 GB) als CSV beibehalten. `Clusterdatenträger 3` (50 GB) wurde zunächst als CSV eingebunden und später für die Dateiserverrolle aus CSV entfernt.

![Clusterknoten, Quorum und Cluster Shared Volumes](../images/failovercluster-quorum-csv.png)

## Hochverfügbarer Dateiserver

- Dateiserverrolle `FS` mit IP `192.168.1.151` erstellt und `Clusterdatenträger 3` als Rollenspeicher zugeordnet.
- `Server3` als bevorzugten Besitzer festgelegt.
- Failover-Einstellungen: maximal 2 Fehler innerhalb von 8 Stunden.
- Freigabe `Clustershare` mit Scope `FS` auf `G:\Clustershare` erstellt.
- DNS-A-Record `fs.gfnlab.test` auf `192.168.1.151` eingerichtet.
- Nach Behebung eines Secure-Channel-Problems auf `Server3` und der DNS-Auflösung konnte `\\fs\clustershare` auf `DC` geöffnet werden.

## Failover-Test und Abschluss

- Auf `DC` einen dauerhaften Ping auf `fs.gfnlab.test` gestartet.
- Die Datei `Windows_Server_2022_German.iso` in die Clusterfreigabe kopiert.
- Während des Kopiervorgangs die Rolle `FS` von `Server3` auf `Server2` verschoben; anschließend war `FS` auf `Server2` `Online`.
- Der Kopiervorgang wurde nach dem Rollenwechsel vollständig abgeschlossen.
- `Server2` heruntergefahren. Danach war `FS` auf `Server3` weiterhin `Online`: automatischer Failover bestätigt.
- Anschließend `Server3`, `Server1` und `DC` heruntergefahren.
- Der Prüfpunkt `Tag29` wurde als letzter Arbeitsschritt angestoßen und vom Benutzer mit `done` bestätigt; eine Ausgabe mit der Liste aller erstellten Prüfpunkte liegt nicht vor.
