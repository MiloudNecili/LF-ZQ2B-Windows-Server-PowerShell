# Hochverfügbarkeit

## Ziel

Einrichten und Prüfen der synchronen Storage-Replica-Replikation zwischen `Server2` und `Server3`, Testen des Richtungswechsels und anschließendes Entfernen der Replikationskonfiguration.

## Vorbereitung

- Auf `Server2` und `Server3` jeweils zwei dynamische VHDX-Dateien mit 100 GB erstellt und angeschlossen: `srdata.vhdx` und `srlog.vhdx`.
- Die neuen Datenträger mit GPT und NTFS eingerichtet, ohne die vorhandenen Speicherpool-Volumes zu verändern.
- Auf beiden Servern `U:` als `SRData` und `V:` als `SRLog` konfiguriert. Beide Volumes waren `Healthy`.
- `FS-FileServer` und `Storage-Replica` auf beiden Servern installiert und die Server neu gestartet.

## Prüfung der Replikationsvoraussetzungen

- `Test-SRTopology` auf `Server2` unter `GFNLAB\Administrator` ausgeführt.
- HTML-Bericht erstellt: `C:\SRReports\TestSrTopologyReport-2026-12-07-11-09-31.html`.
- Ergebnis: 20 Tests, 0 Fehler und 2 Warnungen. Die Warnungen betrafen den Arbeitsspeicher von jeweils 2 GB; empfohlen wurden 4 GB.
- RAM von `Server2` und `Server3` auf jeweils 4 GB erhöht.

## Storage Replica

- Replikationspartnerschaft von `Server2` (`SRG01`) nach `Server3` (`DRG01`) erstellt.
- Datenvolume `U:` und Logvolume `V:` verwendet, Loggröße 64 GB.
- Nach einem Ressourcenfehler die Replikation mit `Sync-SRGroup` fortgesetzt.
- Auf beiden Servern den Status `ContinuouslyReplicating` bestätigt.

## Richtungswechsel

- Replikationsrichtung auf `Server3` → `Server2` geändert.
- `Server3 / DRG01`: `IsPrimary = True`, `IsInPartnership = True`, `ReplicationStatus = ContinuouslyReplicating`.
- `Server2 / SRG01`: `IsPrimary = False`, `ReplicationStatus = ContinuouslyReplicating`.

![Erfolgreiche Storage-Replica-Replikation auf Server3](../images/storage-replica-server3-erfolgreich.png)

## Entfernen der Replikation

- Replikationspartnerschaft auf beiden Servern entfernt.
- `DRG01` auf `Server3` und `SRG01` auf `Server2` entfernt.
- Die vier zugehörigen VHDX-Dateien auf dem Hyper-V-Host von den VMs getrennt und anschließend gelöscht:
  - `H:\vm\Server2\srdata.vhdx`
  - `H:\vm\Server2\srlog.vhdx`
  - `H:\vm\Server3\srdata.vhdx`
  - `H:\vm\Server3\srlog.vhdx`
- Abschließende Prüfung: Alle vier Dateien waren nicht mehr vorhanden (`Existiert = False`).
