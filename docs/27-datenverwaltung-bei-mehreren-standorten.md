# Datenverwaltung bei mehreren Standorten

## Ziel
Einrichtung einer standortübergreifenden Dateiverwaltung in der Domäne `gfnlab.test` mit Active-Directory-Standorten, DFS-Namespace, DFS-Replikation und BranchCache.

## Umgebung

| System | Funktion | Netzwerk |
|---|---|---|
| DC | Domain Controller, DNS, Standort Berlin | `192.168.1.200` |
| Server1 | Domain Controller, DFS-Namespace, DFSR, BranchCache-Contentserver | `192.168.1.1` |
| Server2 | Routing zwischen Berlin und Hamburg | `192.168.1.2`, `172.16.1.2` |
| Server3 | DFS-Namespace, DFSR, Hosted Cache Server | `172.16.1.3` |
| W11 | Testclient, BranchCache Hosted Cache Client | Berlin, anschließend Hamburg (`172.16.1.11`) |

- Domäne: `gfnlab.test`
- Standorte: Berlin (`192.168.1.0/24`) und Hamburg (`172.16.1.0/24`)
- Virtuelle Netzwerke: `Berlin`, `Hamburg`
- Standortverbindung: `DEFAULTIPSITELINK`, Kosten 100, Replikationsintervall 180 Minuten

## 1. Standortübergreifende Kommunikation

Die Netzwerke wurden in Hyper-V eingerichtet. `Server2` übernimmt das IPv4-Routing zwischen den Standorten. Auf `DC` und `Server1` wurden Rückrouten über `192.168.1.2` eingerichtet. Die Standorte und Subnetze wurden in Active Directory zugeordnet. Ping, DNS und DC-Discovery wurden erfolgreich geprüft.

## 2. DFS-Namespace

Ein domänenbasierter Namespace wurde eingerichtet:

```text
\\gfnlab.test\Firmendaten
```

Namespace-Root-Ziele:

- `\\Server1.gfnlab.test\Firmendaten`
- `\\Server3.gfnlab.test\Firmendaten`

Beide Root-Ziele waren online. Access-Based Enumeration wurde aktiviert. Der Namespace enthält die Ordner `Briefe` und `IT`.

## 3. DFS-Replikation: Briefe

- Server1: `C:\Briefe`, Freigabe `Briefe`
- Server3: `C:\Briefe_Server3`, Freigabe `Briefe_Server3`
- Replikationsgruppe: `Briefe`
- Primäres Mitglied: `Server1`
- Verbindungen: bidirektional

Die Datei `Test.txt` wurde von Server1 nach Server3 repliziert. Auf Server3 wurde der DFSR-Zustand `Normal` (`State = 4`) bestätigt.

Ein versehentlich angelegtes DFS-Ordnerziel `\\Server3\Briefe` wurde später aus dem Namespace entfernt. Die lokale Freigabe bzw. der Ordner auf Server3 wurde dabei nicht gelöscht.

## 4. DFS-Replikation: IT

- Server1: `C:\IT`, Freigabe `IT`
- Server3: `C:\IT`, Freigabe `IT`
- Replikationsgruppe: `gfnlab.test\firmendaten\IT`
- Primäres Mitglied: `Server1`
- Verbindungen: bidirektional
- Staging-Quota: `8192 MB` je Mitglied

Auf Server1 wurden vier Bitmap-Dateien mit 4000 × 4000 Pixeln erzeugt. Auf Server3 waren alle vier Dateien vorhanden, jeweils mit `64.000.054 Bytes`.

Ein DFSR-Integritätsbericht wurde erstellt:

```text
C:\dfsreports\IT-Health.html.html
```

Der Bericht zeigte keine Replikationsfehler und keine Replikationswarnungen.

## 5. DFS-Zugriff und Standortprüfung

Für die Namespace-Root-Freigabe auf Server1 erhielten `GFNLAB\Domänen-Benutzer` Leserechte. Für den DFS-Ordner `IT` wurde das Enumerationsrecht auf `GFNLAB\Domänen-Admins` begrenzt.

**Ergebnisse:**

- `GFNLAB\kk` sah im Namespace nur `Briefe`.
- `GFNLAB\Administrator` sah `Briefe` und `IT`.
- In Berlin wurde die SMB-Verbindung zu `Server1` (`192.168.1.1`) beobachtet.
- In Hamburg war `Test.txt` über `\\gfnlab.test\Firmendaten\Briefe` sichtbar; es bestand eine SMB-Verbindung zu `Server3` (`172.16.1.3`).

## 6. BranchCache

### Server3: Hosted Cache Server

Die Features `FS-BranchCache` und `BranchCache` wurden installiert. Danach wurde Hosted Cache aktiviert und über einen Service Connection Point in Active Directory registriert.

```powershell
Enable-BCHostedServer -RegisterSCP
```

Bestätigte Werte:

- `HostedCacheServerIsEnabled = True`
- `ClientAuthenticationMode = Domain`
- `HostedCacheScpRegistrationEnabled = True`

### Server1: Content Server

- Feature `FS-BranchCache` installiert.
- Ordner `C:\BCDaten` angelegt und vier Bitmap-Dateien aus `C:\IT` hineinkopiert.
- SMB-Freigabe `BCDaten` erstellt und `CachingMode BranchCache` aktiviert.
- Domänen-Benutzer erhielten NTFS-Lese- und Ausführungsrechte.

### Active Directory und Gruppenrichtlinien

- OU `BC-Gruppen` eingerichtet.
- Sicherheitsgruppe `BC-Contentserver` mit `Server1`.
- Sicherheitsgruppe `BC-Clients` mit `W11`.
- GPO `BC-Contentserver Einstellungen` erstellt und verknüpft.
- GPO `BranchCache-Clients` erstellt und für die Clientgruppe gefiltert.
- Policy-based QoS für das Zielnetz `172.16.1.0/24` mit `1 MB/s` konfiguriert.

Für den Client wurden die passenden Richtlinien anhand von `PeerToPeerCaching.admx` gesetzt:

```text
HKLM\SOFTWARE\Policies\Microsoft\PeerDist\Service
  Enable = 1
HKLM\SOFTWARE\Policies\Microsoft\PeerDist\HostedCache\Discovery
  SCPDiscoveryEnabled = 1
HKLM\SOFTWARE\Policies\Microsoft\Windows\NetCache
  PeerCachingLatencyThreshold = 0
```

### W11: Hosted Cache Client

Nach der Aktualisierung der Gruppenrichtlinien wurden folgende Werte bestätigt:

- `BranchCacheIsEnabled = True`
- `BranchCacheServiceStatus = Running`
- `CurrentClientMode = HostedCacheClient`
- `HostedCacheDiscoveryEnabled = True`
- `HostedCacheServerList = Server3.gfnlab.test`
- `MinimumSmbLatencyInMilliseconds = 0`

Der Zugriff von `GFNLAB\kk` auf `\\Server1\BCDaten` zeigte alle vier Bitmap-Dateien. Damit sind die Clientkonfiguration, die automatische Servererkennung und der Dateizugriff bestätigt. Ein quantitativer Nachweis der tatsächlich eingesparten Übertragungsdaten liegt nicht vor.

## Ergebnis

Die standortübergreifende Dateiverwaltung wurde mit DFS-Namespace, DFS-Replikation, standortbezogenem Zugriff und BranchCache eingerichtet. Die dokumentierten DFS-Tests sowie die BranchCache-Konfiguration waren erfolgreich. Die bestehende Laborumgebung wurde nicht durch ein Checkpoint-Restore zurückgesetzt.

## Screenshots für die Dokumentation

Bis zu fünf aussagekräftige Nachweise können ergänzt werden:

1. Active-Directory-Standorte und Subnetze
2. DFS-Namespace mit den Ordnerzielen
3. DFSR-Integritätsbericht für `IT`
4. DFS-Zugriff aus Hamburg auf `Briefe`
5. BranchCache-Clientkonfiguration und Zugriff auf `BCDaten`

*Bilddateien und konkrete relative Pfade werden erst nach Auswahl der Screenshots ergänzt.*
