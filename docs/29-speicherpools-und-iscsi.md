# Speicherpools und iSCSI

## Ziel

Einrichten von Speicherpools und gespiegelten virtuellen Datenträgern auf `Server2`, Wiederherstellen eines ausgefallenen Datenträgers sowie Bereitstellen von iSCSI-Speicher für `Server3` mit MPIO und Failover.

## Speicherpools

- Auf dem Hyper-V-Host fünf dynamische VHDX-Dateien mit jeweils 80 GB erstellt und an `Server2` angeschlossen: `Pooldisk1.vhdx` bis `Pooldisk5.vhdx`.
- Auf `Server2` zwei Speicherpools mit jeweils zwei Datenträgern erstellt: `Pool1` und `Pool2`.
- Ein 80-GB-Datenträger blieb zunächst als Ersatz verfügbar.
- Beide Pools wurden als `Healthy / OK` bestätigt.

## Virtuelle Datenträger

- `SP1` in `Pool1` und `SP2` in `Pool2` eingerichtet.
- Beide mit `Mirror` und `Fixed Provisioning` erstellt.
- `SP1` als Laufwerk `S:` mit NTFS und Label `SP1Volume` formatiert.
- `SP2` als Laufwerk `T:` mit NTFS und Label `SP2Volume` formatiert.
- Beide Volumes wurden als `Healthy` bestätigt.

## SP2-Reparatur

- `Pooldisk4.vhdx` (`LUN 6`) auf dem Hyper-V-Host von `Server2` getrennt, ohne die VHDX-Datei zu löschen.
- Ersatzdatenträger `DeviceId 4` zu `Pool2` hinzugefügt.
- `Repair-VirtualDisk -FriendlyName "SP2"` ausgeführt; Reparaturauftrag mit `Completed 100 %` abgeschlossen.
- Anschließend den nicht mehr erreichbaren Datenträgereintrag (`Lost Communication`) aus `Pool2` entfernt.

**Ergebnis:** `SP2` wieder `Healthy / OK`; die beiden verbliebenen Datenträger in `Pool2` ebenfalls `Healthy / OK`.

## iSCSI

- Auf `Server2` die Rolle `FS-iSCSITarget-Server` eingerichtet.
- iSCSI-Target `S2S3` erstellt, IQN: `iqn.1991-05.com.microsoft:server2-s2s3-target`.
- Zwei virtuelle iSCSI-Datenträger auf `S:\iSCSIVirtualDisks` bereitgestellt: `iSCSIDisk1.vhdx` und `iSCSIDisk2.vhdx`, jeweils 500 MB.
- Beide Datenträger dem Target als `LUN 0` und `LUN 1` zugeordnet.
- Auf `Server3` den iSCSI-Initiator eingerichtet und dauerhaft mit `S2S3` verbunden.
- Datenträger als NTFS-Volumes `I:` (`iSCSIDisk1`) und `J:` (`iSCSIDisk2`) eingerichtet.

**Ergebnis:** iSCSI-Target verbunden; beide Volumes `Healthy / OK`.

## MPIO und Failover

- Auf `Server3` `Multipath-IO` installiert und `Enable-MSDSMAutomaticClaim -BusType iSCSI` aktiviert.
- Zweiten Netzwerkadapter `MPIO-Berlin` mit dem Hyper-V-Switch `Berlin` verbunden.
- Zwei Netzwerkpfade konfiguriert:
  - Berlin: `192.168.1.3` → `192.168.1.2:3260`
  - Hamburg: `172.16.1.3` → `172.16.1.2:3260`
- Beide Verbindungen zum iSCSI-Target erfolgreich hergestellt.
- `mpclaim -s -d` zeigte `MPIO Disk0` und `MPIO Disk1`, jeweils mit `RR (Round Robin)` und `Microsoft DSM`.
- Für den Failover-Test den Netzwerkadapter `Ethernet` (Hamburg) vorübergehend deaktiviert und danach wieder aktiviert.

**Ergebnis:** Während des Tests blieben `I:` und `J:` `Healthy / OK`. Anschließend waren `Ethernet` und `Ethernet 2` wieder `Up`; beide MPIO-Datenträger wurden weiterhin erkannt.
