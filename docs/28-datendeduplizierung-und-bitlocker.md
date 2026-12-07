# Datendeduplizierung und BitLocker

## Ziel

Einrichten der Datendeduplizierung auf `Server2` und der BitLocker-Laufwerkverschlüsselung auf `Server2` und `W11` in der Domäne `gfnlab.test`.

## Datendeduplizierung auf Server2

- Dynamische virtuelle Festplatte mit 127 GB erstellt und an `Server2` angeschlossen.
- Datenträger initialisiert und als Laufwerk `E:` mit NTFS und dem Namen `DedupData` eingerichtet.
- Windows-Feature `FS-Data-Deduplication` installiert.
- Datendeduplizierung für allgemeine Dateiserver aktiviert und `MinimumFileAgeDays` auf `0` gesetzt.
- Vier BMP-Dateien von `\\Server1\IT` nach `E:\DedupTest` kopiert.
- Optimierung mit `Start-DedupJob -Volume "E:" -Type Optimization -Wait` erfolgreich ausgeführt.

**Ergebnis:** Vier Dateien optimiert, `OptimizedFilesSavingsRate = 99 %`, `SavedSpace = 255.996.161 Bytes` (ca. 244,14 MiB). `LastOptimizationResult = 0`.

## BitLocker auf Server2

- BitLocker installiert und die Wiederherstellungsrichtlinie konfiguriert.
- Virtuelles TPM auf der Hyper-V-VM `Server2` aktiviert.
- Recovery-Password-Protector erstellt und in Active Directory gesichert; zugehöriges AD-Objekt bestätigt.
- TPM-Protector hinzugefügt und BitLocker mit `XTS-AES 256` aktiviert.
- Verschlüsselung vollständig abgeschlossen und Schutz aktiviert.

**Ergebnis:** `VolumeStatus = FullyEncrypted`, `ProtectionStatus = On`, `EncryptionPercentage = 100`.

![BitLocker auf Server2](../images/bitlocker-verschluesselung-server2.png)

## BitLocker auf W11

- TPM geprüft und die Richtlinie für `TPM + PIN` konfiguriert.
- Recovery-Password-Protector erstellt und Backup-Befehl für Active Directory erfolgreich ausgeführt.
- `TpmPin`-Protector hinzugefügt.
- BitLocker mit `XTS-AES 128` aktiviert.
- Verschlüsselung abgeschlossen und Schutz aktiviert.
- Neustart mit PIN erfolgreich durchgeführt.

**Ergebnis:** `VolumeStatus = FullyEncrypted`, `ProtectionStatus = On`, `EncryptionPercentage = 100`.

## BitLocker-Verwaltung

- BitLocker-Status mit `Get-BitLockerVolume` und `manage-bde -status C:` erfolgreich geprüft.
- Schutz auf `W11` mit `Suspend-BitLocker -MountPoint "C:" -RebootCount 1` für einen Neustart ausgesetzt.
- Nach dem Neustart automatische Wiederaktivierung bestätigt: `FullyEncrypted`, `ProtectionStatus = On`, `100 %`.
