# Hochverfügbarkeit mit Hyper-V und Failoverclustering

## Ziel

Bereitstellung hochverfügbarer virtueller Maschinen im bestehenden Failovercluster `FC` mit den Knoten `Server2` und `Server3`. Untersucht wurden die Clusterintegration, die gemeinsame Speicherung auf einem Cluster Shared Volume (CSV) und die Live Migration im laufenden Betrieb.

## Ausgangsumgebung

| Komponente | Konfiguration |
|---|---|
| Domäne | `gfnlab.test` |
| Failovercluster | `FC` |
| Clusterknoten | `Server2`, `Server3` |
| Gemeinsamer Speicher | `C:\ClusterStorage\Volume1` |
| Virtueller Switch | `Externes Netzwerk` auf beiden Knoten |
| Virtuelle Maschinen | `VM01` (Generation 2), `PE` (Generation 1) |

Für Nested Virtualization wurden auf beiden Clusterknoten vier virtuelle Prozessoren und 4 GB Arbeitsspeicher bereitgestellt. Hyper-V war auf beiden Knoten installiert. Die externen virtuellen Switches wurden über die jeweilige Berlin-Netzwerkschnittstelle eingerichtet; MAC Address Spoofing wurde für die verschachtelte Virtualisierung aktiviert.

## 1. Hochverfügbare virtuelle Maschine VM01

1. Den Standardpfad für virtuelle Maschinen und virtuelle Festplatten auf beiden Knoten auf `C:\ClusterStorage\Volume1\VM` gesetzt.
2. Das Windows-Server-2022-Installationsmedium unter `C:\ClusterStorage\Volume1\Images\Windows_Server_2022_German.iso` bereitgestellt.
3. `VM01` auf `Server2` als **Generation 2** mit **1 GB RAM** und **40 GB VHDX** auf dem CSV erstellt und mit `Externes Netzwerk` verbunden.
4. **Windows Server 2022 Datacenter Core** installiert, das ISO anschließend ausgeworfen und die virtuelle Festplatte als Startgerät konfiguriert.
5. Die Netzwerkkonfiguration innerhalb von `VM01` eingerichtet:

   | Einstellung | Wert |
   |---|---|
   | Computername | `VM01` |
   | IPv4-Adresse | `192.168.1.160/24` |
   | Gateway | `192.168.1.200` |
   | DNS-Server | `192.168.1.200`, `192.168.1.1` |
   | Domäne | `gfnlab.test` |

6. Den erfolgreichen Domänenbeitritt mit `PartOfDomain = True` bestätigt und eingehende ICMPv4 Echo Requests in der Windows-Firewall erlaubt.
7. `VM01` mit `Add-ClusterVirtualMachineRole` als hochverfügbare Clusterrolle registriert.
8. Die laufende VM per **Live Migration** von `Server2` nach `Server3` verschoben. Die Clusterrolle wurde anschließend auf `Server3` als `Online` angezeigt. Der fortlaufende Ping von `DC` zur VM blieb laut Beobachtung während der Migration erreichbar.
9. Die Clusterrolle `VM01` nach dem Test beendet. Im abschließenden Failovercluster-Manager war die VM auf `Server3` als `Gespeichert` dargestellt.

### Nachweise

**VM01 als Clusterrolle auf Server2:**

![VM01 im Failovercluster auf Server2](../images/01-vm01-cluster.png)

**VM01 nach der Live Migration auf Server3:**

![VM01 nach Live Migration](../images/02-vm01-live-migration.png)

## 2. Hochverfügbare Windows-PE-VM

1. Auf dem LAB-Host `C:\isos\pe.vhd` als dynamische **4-GB-VHD** mit DiskPart erstellt.
2. Den Datenträger mit **MBR** initialisiert, eine primäre **NTFS**-Partition erstellt, temporär als `P:` eingebunden und als **Active** markiert.
3. `C:\ISOs\Tools\WinPE.iso` eingebunden und `boot.wim` (ImageIndex 1, Windows PE x64) mittels **DISM** auf die VHD angewendet.
4. Die BIOS-Startdateien mit **BCDBoot** erzeugt und das Vorhandensein von `bootmgr` sowie des BCD-Eintrags für Windows PE überprüft.
5. Die VHD vom LAB-Host getrennt und nach `C:\VMs\PE\pe.vhd` auf `Server2` kopiert. Nach einer unvollständigen ersten Übertragung wurde die Datei erneut kopiert; die Dateigrößen stimmten danach überein.
6. Die VM `PE` auf `Server2` als **Generation 1** mit **1 GB RAM** erstellt, die bestehende VHD angeschlossen, den Switch `Externes Netzwerk` verwendet und **MAC Address Spoofing** aktiviert. Die IDE-Festplatte wurde als erstes Startgerät eingestellt.
7. Windows PE erfolgreich gestartet und eine statische IPv4-Adresse `192.168.1.161/24` eingerichtet. Der Ping von Windows PE an `192.168.1.200` war mit **4 Antworten und 0 % Paketverlust** erfolgreich.
8. Den Speicher der VM mit **Move-VMStorage** auf das CSV verschoben. Bestätigter VHD-Pfad:

   `C:\ClusterStorage\Volume1\VM\PE\Virtual Hard Disks\pe.vhd`

9. `PE` mit `Add-ClusterVirtualMachineRole` als hochverfügbare Clusterrolle registriert.
10. **Live Migration** von `Server2` nach `Server3` durchgeführt. Die Clusterrolle `PE` wurde anschließend als `Online` auf `Server3` bestätigt.

### Nachweis

**PE als hochverfügbare VM auf Server3:**

![PE im Failovercluster auf Server3](../images/03-pe-high-availability.png)

## 3. Ergebnisse und Abweichungen

- **Erfolgreich nachgewiesen:** Clusterintegration und Live Migration von `VM01` und `PE`; gemeinsamer CSV-Speicher; Windows-PE-Start und IPv4-Ping zum DC.
- **PE-Arbeitsspeicher:** Tatsächlich **1 GB** statt der im Aufgabenblatt genannten **512 MB** konfiguriert. Eine spätere Anpassung ist nicht bestätigt.
- **PE-Speicherpfad:** Die VM liegt unter `C:\ClusterStorage\Volume1\VM\PE` statt direkt unter `C:\ClusterStorage\Volume1\PE`. Der Speicher liegt dennoch auf dem gemeinsamen CSV.
- **DNS in Windows PE:** Die DNS-Konfiguration per `netsh` wurde mit einer Dienstfehlermeldung quittiert; ein erfolgreicher DNS-Namenstest ist nicht belegt. Der für den Konnektivitätsnachweis verwendete Ping zur IPv4-Adresse war erfolgreich.
- **Bereinigung / Basis-AD:** Der im Aufgabenblatt vorgesehene Rücksprung auf den Prüfpunkt `Basis-AD` wurde **bewusst nicht durchgeführt**, um die bestehende Laborumgebung zu erhalten.

## Fazit

Die wesentlichen Hochverfügbarkeitsfunktionen wurden praktisch umgesetzt: Beide virtuellen Maschinen wurden auf gemeinsamem CSV-Speicher als Clusterrollen eingebunden und erfolgreich von `Server2` nach `Server3` live migriert. Die genannten Abweichungen und nicht bestätigten Teilpunkte bleiben ausdrücklich dokumentiert.
