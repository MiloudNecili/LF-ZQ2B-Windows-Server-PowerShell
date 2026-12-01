# Gesamtstrukturvertrauensstellung zwischen gfnlab.test und it.pro

## Übung 22.1.2a

**Systeme:** DC und Server1 (`gfnlab.test`), Server2 (`sub.gfnlab.test`), Server3 (`it.pro`).

## Neue Gesamtstruktur

Server3 wurde aus `gfnlab.test` entfernt und als Domänencontroller der neuen Gesamtstruktur `it.pro` eingerichtet. `Get-ADForest` bestätigte `it.pro` als Gesamtstruktur- und Stammdomänennamen.

## DNS-Namensauflösung

Auf Server3 wurde eine sekundäre DNS-Zone für `gfnlab.test` mit DC (`192.168.1.200`) als Master eingerichtet. Die zunächst gesperrte Zonenübertragung wurde auf DC gezielt für Server3 (`192.168.1.3`) erlaubt:

```powershell
Set-DnsServerPrimaryZone -Name "gfnlab.test" -SecureSecondaries TransferToSecureServers -SecondaryServers 192.168.1.3
```

Danach wurden die DNS-Einträge auf Server3 angezeigt und `dc.gfnlab.test` zu `192.168.1.200` aufgelöst.

![Erfolgreiche DNS-Zonenübertragung](../images/21-dns-zonenuebertragung.png)

Auf DC wurde umgekehrt eine sekundäre Zone `it.pro` mit Server3 als Master eingerichtet. Nach Freigabe der Zonenübertragung auf Server3 löste DC `server3.it.pro` zu `192.168.1.3` auf.

## Gesamtstrukturvertrauensstellung

Zwischen `gfnlab.test` und `it.pro` wurde eine bidirektionale, gesamtstrukturtransitive Vertrauensstellung mit gesamtstrukturweiter Authentifizierung eingerichtet.

![Gesamtstrukturvertrauensstellung](../images/21-gesamtstrukturvertrauensstellung.png)

Nach einer erneuten Einrichtung von `it.pro` waren die Vertrauensstellungsobjekte nicht mehr konsistent. Auf DC wurde die verbliebene lokale Vertrauensstellungsseite entfernt und die Beziehung mit PowerShell neu erstellt:

```powershell
$forest = [System.DirectoryServices.ActiveDirectory.Forest]::GetCurrentForest()
# $target wurde zuvor als Forest-Objekt für it.pro mit gültigen Anmeldeinformationen aufgebaut.
$forest.DeleteLocalSideOfTrustRelationship("it.pro")
$forest.CreateTrustRelationship(
    $target,
    [System.DirectoryServices.ActiveDirectory.TrustDirection]::Bidirectional
)
```

Die anschließende Überprüfung mit `netdom trust ... /verify` meldete: **„Die Vertrauensstellung zwischen gfnlab.test und it.pro wurde überprüft.“**

## Freigaben und Zugriffsprüfung

Auf DC und Server1 wurden SMB-Freigaben für `Authentifizierte Benutzer` mit Freigabe-Vollzugriff eingerichtet. Auf Server1 war die Freigabe zunächst nicht vorhanden und wurde nach Prüfung mit `Get-SmbShare` erstellt:

```powershell
New-Item -Path "C:\Freigabe" -ItemType Directory -Force
New-SmbShare -Name "Freigabe" -Path "C:\Freigabe" -FullAccess "Authentifizierte Benutzer"
```

Von Server3 aus wurden Testdateien auf den Freigaben erstellt, darunter `Test-DC-02.txt` auf DC. Die tatsächlichen Schreibzugriffe waren erfolgreich; Freigabe- und NTFS-Berechtigungen sind dabei getrennt zu betrachten.

Beim Zugriff auf Server2 schlug die Anmeldung über den Kurznamen `\\Server2\SYSVOL` mit `Systemfehler 5` fehl. Mit dem vollständigen Namen und `IT\Administrator` war die Verbindung erfolgreich:

```powershell
net use \\server2.sub.gfnlab.test\SYSVOL /user:IT\Administrator *
net use \\server2.sub.gfnlab.test\NETLOGON
```

Beide Befehle wurden erfolgreich ausgeführt. Die Freigabe- und NTFS-Berechtigungen auf Server2 wurden dabei nicht verändert.

## Ergebnis

Die bidirektionale Gesamtstrukturvertrauensstellung wurde nach der Reparatur erfolgreich verifiziert. DNS-Namensauflösung in beide Richtungen, Schreibzugriff auf die Testfreigaben und Zugriff auf `SYSVOL` sowie `NETLOGON` über den FQDN wurden bestätigt.
