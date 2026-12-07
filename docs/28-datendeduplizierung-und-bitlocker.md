# Datendeduplizierung und BitLocker

## Umgebung und Ziel

Labor in der Domäne `gfnlab.test` mit Hyper-V-Host, `Server1`, `Server2`, `DC` und `W11`. Grundlage: `Datendeduplizierung_und_Bitlocker.pdf`, Übungen 26.1 bis 26.5. Die Konfiguration erfolgte überwiegend über PowerShell. Ergebnisse sind nur dort als erfolgreich ausgewiesen, wo Konsolenausgaben vorliegen.

## 1. Datendeduplizierung auf Server2 (Übung 26.1)

- Auf dem Hyper-V-Host eine dynamische VHDX mit 127 GB erstellt und an `Server2` angeschlossen: `H:\VM\Server2\Festplatte_auf_Server2.vhdx`.
- Neuer Datenträger als `Disk 1` identifiziert (`RAW`, anfangs `Offline` und `ReadOnly`). Anschließend online geschaltet, initialisiert (GPT), als `E:` mit NTFS formatiert; Label `DedupData`.
- Windows-Feature `FS-Data-Deduplication` installiert, Volume `E:` für `Default` aktiviert und `MinimumFileAgeDays` auf `0` gesetzt.
- Vier BMP-Dateien von `\\Server1\IT` nach `E:\DedupTest` kopiert; jede Datei ist 64.000.054 Bytes groß.
- `Start-DedupJob -Volume "E:" -Type Optimization -Wait` ausgeführt.

**Nachgewiesenes Ergebnis:** `LastOptimizationResult = 0`, `OptimizedFilesCount = 4`, `OptimizedFilesSavingsRate = 99 %`, `SavedSpace = 255.996.161 Bytes` (ca. 244,14 MiB). Die volumenweite `SavingsRate` betrug 14 %. Diese beiden Prozentsätze beziehen sich auf unterschiedliche Bezugsgrößen.

## 2. BitLocker auf Server2 (Übung 26.2)

- BitLocker-Feature installiert und erforderlichen Neustart durchgeführt.
- Zunächst kein TPM vorhanden; Wiederherstellungsrichtlinie eingerichtet und Recovery-Information in Active Directory gesichert.
- Da kein entfernbarer Startup-Key-Datenträger verfügbar war, wurde auf der Generation-2-VM `Server2` ein **virtuelles TPM** mit lokalem VM-Key-Protector aktiviert. Damit weicht die tatsächliche Durchführung von der ursprünglichen PDF-Variante „ohne TPM“ ab.
- Installations-ISO aus dem virtuellen DVD-Laufwerk entfernt und VM neu gestartet.
- Recovery-Password-Protector und TPM-Protector eingerichtet; Recovery-Objekt für den maßgeblichen Protector in Active Directory bestätigt. Die Protector-ID laut Prüfung: `{5A4B48C5-0691-4A42-B0B3-0BC8C841E3BC}`.
- Verschlüsselung mit `manage-bde -on C: -usedspaceonly -skiphardwaretest` gestartet und anschließend Schutz aktiviert.

**Nachgewiesenes Ergebnis:** `VolumeStatus = FullyEncrypted`, `ProtectionStatus = On`, `EncryptionPercentage = 100`, `EncryptionMethod = XtsAes256`.

![BitLocker-Verschlüsselung auf Server2](../images/bitlocker-verschluesselung-server2.png)

*Abbildung 1: PowerShell-Nachweis der vollständigen BitLocker-Verschlüsselung auf Server2.*

**Nicht als abgeschlossen belegt:** Die im PDF geforderten Tests der Entsperrung mit richtigem und falschem Wiederherstellungskennwort sowie die Installation des BitLocker-Recovery-Password-Viewers auf `DC`.

## 3. BitLocker auf W11 (Übung 26.4)

- `W11` über PowerShell Direct vom Hyper-V-Host verwaltet: `Enter-PSSession -VMName W11 -Credential (Get-Credential)`.
- TPM als vorhanden, aktiviert und bereit bestätigt.
- Lokale BitLocker-Startup-Richtlinie für `TPM + PIN` korrigiert (`UseTPM = 0`, `UseTPMPIN = 1`, `UseTPMKey = 0`, `UseTPMKeyPIN = 0`).
- Recovery-Password erstellt und dessen Backup in Active Directory ausgeführt; ein früheres Recovery-Objekt wurde dort bestätigt. Nach einem Neustart musste der Protector neu erstellt werden. Der zuletzt verwendete Recovery-Protector hat die ID `{F8851831-2180-4C6D-B685-C87192873434}`. **Eine gesonderte AD-Objektprüfung für genau diese letzte ID ist im Verlauf nicht belegt.**
- ISO aus dem DVD-Laufwerk entfernt, neu gestartet, `TpmPin`-Protector hinzugefügt (ID `{CCD9F1B7-99FD-4664-B02F-AA5F3E3CFE2E}`). Die PIN wird aus Sicherheitsgründen nicht dokumentiert.
- Verschlüsselung mit `manage-bde -on C: -usedspaceonly -skiphardwaretest` gestartet und BitLocker-Schutz aktiviert.

**Nachgewiesenes Ergebnis:** `FullyEncrypted`, `ProtectionStatus = On`, `EncryptionPercentage = 100`, `EncryptionMethod = XtsAes128`; `RecoveryPassword` und `TpmPin` vorhanden. Nach dem Neustart wurde der erfolgreiche Zugriff auf Windows bestätigt.

## 4. BitLocker-Verwaltung (Übung 26.5)

- `Get-BitLockerVolume`, `manage-bde -status C:` und Hilfe zu `manage-bde -protectors -?` ausgeführt.
- Auf `W11` `Suspend-BitLocker -MountPoint "C:" -RebootCount 1` ausgeführt: Schutz vor dem Neustart `Off`, Verschlüsselung weiterhin 100 %.
- Nach Neustart: `VolumeStatus = FullyEncrypted`, `ProtectionStatus = On`, `EncryptionPercentage = 100`. Automatische Wiederaktivierung bestätigt.
- Hilfe zu `manage-bde -WipeFreeSpace -?` angezeigt. **WipeFreeSpace selbst wurde nicht ausgeführt.**

## 5. Offene bzw. bewusst nicht ausgeführte PDF-Schritte

- `manage-bde -WipeFreeSpace C:` nicht ausgeführt: löscht verbliebene Datenfragmente im freien Speicherplatz und ist nicht rückgängig zu machen.
- `manage-bde -off C:` auf `W11` und `Disable-BitLocker -MountPoint "C:"` auf `Server2` nicht ausgeführt: würden die aktivierte Verschlüsselung entfernen.
- Hyper-V-Checkpoint-Restore nicht ausgeführt: würde den aktuellen Laborzustand verändern.
- Recovery-Password-Viewer auf `DC` sowie falsches/richtiges Recovery-Kennwort auf `Server2` nicht nachgewiesen.

Diese Punkte dürfen **nicht** als erfolgreich erledigt bezeichnet werden. Vor destruktiven Schritten ist eine ausdrückliche Freigabe erforderlich.

## 6. Bildnachweis

Es liegt genau ein Screenshot vor:

- `images/bitlocker-verschluesselung-server2.png`: BitLocker-Status von `Server2` (`FullyEncrypted`, `On`, `100 %`, `XtsAes256`).

Der Screenshot enthält keinen Wiederherstellungsschlüssel. Weitere Screenshots wurden nicht hinzugefügt.

## 7. Zusammenfassung

Datendeduplizierung auf `Server2` sowie BitLocker-Verschlüsselung auf `Server2` und `W11` sind anhand der gezeigten Ergebnisse erfolgreich. Der Neustart mit PIN und die temporäre Schutzunterbrechung auf `W11` wurden getestet. Die offenen bzw. risikobehafteten Aufgaben bleiben ausdrücklich als nicht ausgeführt gekennzeichnet.
