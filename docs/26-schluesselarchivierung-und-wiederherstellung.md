# Schlüsselarchivierung und Schlüsselwiederherstellung

## Ziel

Sicherung der Zertifizierungsstelle, Einrichtung eines Key Recovery Agents (KRA), Archivierung eines privaten Benutzerschlüssels und erfolgreiche Wiederherstellung über die interne Zertifizierungsstelle `gfnlab-ROOT-CA`.

## Umgebung

- `Server2`: Active Directory-Zertifikatdienste (`gfnlab-ROOT-CA`)
- `DC`: Active Directory und Zertifikatvorlagen
- `Server3`: Konto `GFNLAB\MP` als Key Recovery Agent
- `W11`: Konto `GFNLAB\kk` für Registrierung und Wiederherstellung
- `Host Lab`: Hyper-V und Dateiübertragung zwischen virtuellen Maschinen

## CA-Sicherung

Auf `Server2` wurde die Zertifizierungsstelle mit `Backup-CARoleService` in `C:\CertBackup` gesichert. Die Sicherung enthielt `DataBase` und `gfnlab-ROOT-CA.p12`.

![Erfolgreiche CA-Sicherung](../images/ca-backup-erfolgreich.png)

## Key Recovery Agent einrichten

In `OU=Arbeit` wurden die Sicherheitsgruppe `Schluesselarchivierungsgruppe` und das Benutzerkonto `MP` (Mary Poe) eingerichtet. `MP` wurde der Gruppe hinzugefügt.

![Mitgliedschaft in der Schlüsselarchivierungsgruppe](../images/schluesselarchivierungsgruppe-mitgliedschaft.png)

Die Berechtigungen der Vorlage `Key Recovery Agent` wurden für die Gruppe angepasst. Anschließend wurde die Vorlage auf `gfnlab-ROOT-CA` veröffentlicht. Auf `Server3` beantragte `GFNLAB\MP` ein Zertifikat. Der zunächst ausstehende Antrag mit `RequestID 9` wurde auf `Server2` genehmigt und auf `Server3` installiert.

Die Installation wurde im Benutzerzertifikatsspeicher bestätigt. Das Zertifikat erhielt den Anzeigenamen `KRA`; `HasPrivateKey` war `True`.

![Installiertes Key-Recovery-Agent-Zertifikat](../images/key-recovery-agent-erfolgreich.png)

## Schlüsselarchivierung konfigurieren

Das öffentliche KRA-Zertifikat wurde von `Server3` exportiert und nach `Server2` übertragen. Die Zertifizierungsstelle wurde für einen Wiederherstellungs-Agent konfiguriert.

Beim ersten Registrierungsversuch wurde die Schlüsselarchivierung mit `CERTSRV_E_KEY_ARCHIVAL_NOT_CONFIGURED` abgelehnt. Die Ereignisprotokolle zeigten, dass das KRA-Zertifikat nicht geladen werden konnte (`0x80070057`). Ursache war eine unvollständige, 39 Zeichen lange Zertifikat-Binärkennung in `KRACertHash`. Nach Übernahme des vollständigen 40-stelligen Thumbprints direkt aus `KRA.cer` und Neustart von `CertSvc` funktionierte die Registrierung.

Die Vorlage `Benutzer` wurde als `Benutzer mit archiviertem Schlüssel` dupliziert. Dabei wurde die Archivierung des privaten Verschlüsselungsschlüssels aktiviert, die E-Mail-Angaben im Antragstellernamen deaktiviert und die abgelösten Vorlagen `Benutzer` sowie `Basis-EFS` hinterlegt. Die neue Vorlage wurde veröffentlicht.

Auf `W11` wurde für `GFNLAB\kk` erfolgreich ein Zertifikat aus dieser Vorlage registriert.

![Erfolgreiche Zertifikatregistrierung mit Schlüsselarchivierung](../images/schluesselarchivierung-erfolgreich.png)

## Privaten Schlüssel wiederherstellen

Das Zertifikat von `GFNLAB\kk` wurde als `MyCert.pfx` exportiert und die Lesbarkeit des PFX geprüft. Anschließend wurden das Zertifikat und sein privater Schlüssel gezielt aus dem Benutzerzertifikatsspeicher entfernt.

Auf `Server2` wurde der archivierte Schlüssel anhand der Zertifikatsseriennummer mit `certutil -getkey` als `kk.cert` abgerufen. Die Ausgabe bestätigte einen Wiederherstellungsblob und verwies auf das KRA-Zertifikat von Mary Poe.

Die Blobdatei wurde nach `Server3` übertragen. Unter `GFNLAB\MP` wurde mit `certutil -recoverkey` erfolgreich `User.pfx` erstellt. Nach der Übertragung auf `W11` importierte `GFNLAB\kk` die Datei in `Cert:\CurrentUser\My`.

Die wiederhergestellte Zertifikatskennung lautete `ED6B43F0D73112C9022D9CCB9735202C0B058C55`. Die Prüfung ergab `HasPrivateKey : True`.

![Erfolgreiche Wiederherstellung des privaten Schlüssels](../images/schluesselwiederherstellung-erfolgreich.png)

## Abschluss

Die Archivierung und Wiederherstellung des privaten Benutzerschlüssels wurden erfolgreich nachgewiesen. Abschließend wurde die Rücksetzung der virtuellen Maschinen auf den Hyper-V-Checkpoint `Basis-AD` bestätigt.

**Sicherheit:** PFX-Dateien und CA-Sicherungen enthalten private Schlüssel und gehören nicht in das Git-Repository. Dokumentiert werden ausschließlich die Nachweise als Screenshots.
