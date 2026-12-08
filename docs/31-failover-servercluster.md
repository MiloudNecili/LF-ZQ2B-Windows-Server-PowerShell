# Failover-Servercluster

## Ziel

Aufbau eines hochverfügbaren Windows-Server-Clusters mit gemeinsamem iSCSI-Speicher, Disk Witness, Cluster Shared Volume (CSV), geclustertem Dateiserver und Failover-Test. Zusätzlich wurde der Zugriff auf zwei IIS-Webserver über Network Load Balancing (NLB) nachgewiesen.

## Netzwerkvorbereitung

- Private Hyper-V-Switches `SAN` und `Heartbeat` erstellt.
- Netzwerkkarten auf `Server1`, `Server2` und `Server3` hinzugefügt und benannt.
- Tatsächlich verwendete SAN-Adressen: `Server1` = `10.10.10.1/24`, `Server2` = `10.10.10.2/24`, `Server3` = `10.10.10.3/24`.
- Heartbeat-Adressen: `Server2` = `10.10.20.2/24`, `Server3` = `10.10.20.3/24`.
- Bestehende Netzwerke Berlin (`192.168.1.0/24`) und Hamburg (`172.16.1.0/24`) beibehalten.
- Nachträglich alle Adapter im Gastbetriebssystem nach ihrer Funktion benannt. Auf `Server2`: `Privat`, `Berlin`, `Hamburg`, `SAN`, `Heartbeat`; auf `Server3`: `Berlin`, `Hamburg`, `SAN`, `Heartbeat`; auf `Server1`: `Berlin`, `SAN`.

**Abweichung von der Vorlage:** Die bereits vorhandene Labor-Netztopologie wurde nicht umadressiert. Die tatsächliche SAN- und Heartbeat-Funktion liegt daher auf anderen Subnetzen als in den ursprünglichen Abbildungen der Aufgabenstellung.

## iSCSI-Speicher auf Server1

- `FS-iSCSITarget-Server` installiert; Dienst `WinTarget` läuft automatisch.
- Dynamische VHDX `H:\vm\Server1\iSCSIData.vhdx` mit 150 GB erstellt und in `Server1` eingebunden.
- Als GPT-/NTFS-Volume `S:` mit Label `iSCSI-Data` eingerichtet.
- iSCSI-Target `S2S3Cluster` mit Initiatoren `10.10.10.2` und `10.10.10.3` erstellt.
- Virtuelle iSCSI-LUNs: `Quorum.vhdx` (10 GB), `ClusterData1.vhdx` (50 GB), `ClusterData2.vhdx` (50 GB).
- Target auf beiden Clusterknoten verbunden; auf `Server3` wurde die Verbindung explizit an `10.10.10.3` gebunden.
- iSCSI-Target-Portale nachträglich auf `Server1` eingeschränkt: `10.10.10.1:3260` aktiviert, `192.168.1.1:3260` und IPv6-Portale deaktiviert.

## Failovercluster FC

- Feature `Failover-Clustering` auf `Server2` und `Server3` installiert.
- Validierung ausgeführt. Anfangs wurden Fehler bei Active Directory, IP-Konfiguration und Speicher gemeldet; fehlende SPNs für `Server3` wurden ergänzt. Die gemeinsame NLB-IP wurde als doppelte IP erkannt. Ein vollständig fehlerfreier abschließender Validierungsbericht liegt nicht vor.
- Cluster `FC` mit den Knoten `Server2` und `Server3` und Cluster-IP `192.168.1.150` erstellt.
- Beide Knoten wurden als `Up` bestätigt.
- Cluster-Netzwerke entsprechend den in der PDF genannten Bezeichnungen umbenannt: `Domäne` (`192.168.1.0/24`), `SAN` (`172.16.1.0/24`), `Heartbeat` (`10.10.10.0/24`). Das zusätzliche `10.10.20.0/24` heißt `Heartbeat-Extra`; `Clusternetzwerk 1` blieb unverändert. Diese **Cluster-Netzwerknamen** sind von den tatsächlichen Switch-Funktionen zu unterscheiden.

## Quorum, CSV und Volumes

- Die drei iSCSI-Datenträger einmalig auf `Server2` als GPT/NTFS eingerichtet und dem Cluster hinzugefügt.
- 10-GB-Datenträger `Clusterdatenträger 2` als **Disk Witness / Quorum** eingerichtet.
- Zwei 50-GB-Datenträger zunächst als CSV eingebunden.
- Für die klassische Dateiserverrolle wurde `Clusterdatenträger 3` wieder aus CSV herausgenommen und als `Physical Disk` der Rolle `FS` zugewiesen.
- Verbleibendes CSV: `Clusterdatenträger 1`, online, eingebunden unter `C:\ClusterStorage\Volume1`.
- NTFS-/CSVFS-Volumelabels nachträglich gesetzt und bestätigt: `Quorum` (NTFS), `Data1` (CSVFS), `Data2` (NTFS); alle `Healthy`.

![Failovercluster mit Knoten, Quorum und CSV](../images/failovercluster-quorum-csv.png)

*Hinweis: Der Screenshot zeigt einen früheren Stand mit zwei CSV-Datenträgern. Für die Dateiserverrolle wurde später einer davon aus CSV entfernt. Die später bestätigten Volumelabels sind im Text dokumentiert.*

## Cluster-Aware Updating und Node Fairness

- `Cluster-Aware Updating` geprüft: Auf `FC` war **keine CAU-Clusterrolle konfiguriert**. Es wurden keine Updates ausgeführt.
- `Node Fairness` auf `FC` ausgelesen: `AutoBalancerMode = 2`, `AutoBalancerLevel = 1`. Keine Änderung vorgenommen.
- CSV-Pfad `C:\ClusterStorage\Volume1` bestätigt; das Volume `Data1` wurde als `CSVFS / Healthy` ausgegeben.

## Network Load Balancing und IIS

- Auf `Server2` und `Server3` die Features `NLB` und `Web-Server` installiert.
- Unterschiedliche IIS-Startseiten mit der jeweiligen Serverkennung eingerichtet.
- NLB-Cluster-IP `192.168.1.222`, Betriebsart `Multicast`, DNS-Name `nlb.gfnlab.test`.
- Hostprioritäten korrigiert: `Server3 = 1`, `Server2 = 2`; `Server2` meldete `Converged` und die Clusterhosts `1, 2`.
- Client-Affinity der Portregel auf `None` geändert.
- Im Browser wurden über denselben DNS-Namen die Webseiten von `SERVER2` und `SERVER3` angezeigt. Anschließend wurden beide IIS-Startseiten im Apple-inspirierten Design mit unveränderten Texten gestaltet und erneut als Screenshots dokumentiert.

![NLB-Aufruf von SERVER2](../images/nlb-apple-server2.png)

![NLB-Aufruf von SERVER3](../images/nlb-apple-server3.png)

## Geclusterter Dateiserver und Freigabe

- `FS-FileServer` installiert.
- Klassische Dateiserverrolle `FS` mit IP `192.168.1.151` erstellt und `Clusterdatenträger 3` als Speicher zugewiesen.
- `Server3` als bevorzugten Besitzer eingestellt; `FailoverThreshold = 2` und `FailoverPeriod = 8` Stunden gesetzt.
- Dateiserverrolle war `Online`; die Ressourcen `Dateiserver: FS`, `FS Network Name`, IP-Adresse und Datenträger wurden als `Online` bestätigt.
- SMB-Freigabe `Clustershare` mit `ScopeName = FS` auf `G:\Clustershare` eingerichtet.
- DNS-A-Record `fs.gfnlab.test` auf `192.168.1.151` angelegt. Nach DNS-Klärung konnte `\\fs\clustershare` auf `DC` geöffnet werden.
- Ein zwischenzeitlich fehlerhafter Secure Channel auf `Server3` wurde mit Domänenanmeldedaten repariert (`True`).

## Failover-Test

- Auf `DC` kontinuierlichen Ping mit `ping fs.gfnlab.test -t` gestartet.
- `Windows_Server_2022_German.iso` in die Freigabe `\\fs\clustershare` kopiert.
- Während des Kopierens `FS` von `Server3` nach `Server2` verschoben; `FS` war anschließend `Online` auf `Server2`.
- ISO-Kopiervorgang wurde vollständig abgeschlossen.
- `Server2` heruntergefahren. Danach wurde `FS` auf `Server3` als `Online` bestätigt: automatischer Rollenwechsel erfolgreich.
- Anschließend `Server3`, `Server1` und `DC` heruntergefahren.
- **Nicht belegt:** Ob beim dauerhaften Ping ein kurzer Aussetzer auftrat.

## Abschluss und Abweichungen

- Die drei eingebundenen Screenshots dokumentieren die aktualisierten NLB-Webseiten und einen früheren Quorum-/CSV-Zustand.
- Der laut PDF vorgesehene Prüfpunkt `Tag29` wurde auf ausdrücklichen Wunsch **nicht erstellt**.
- Keine vollständig fehlerfreie abschließende Cluster-Validierung nachgewiesen.
- Die Cluster-Netzwerknamen entsprechen den Bezeichnungen der PDF, die IP-Topologie und die zusätzliche Heartbeat-Verbindung entsprechen jedoch der bestehenden Laborumgebung.
