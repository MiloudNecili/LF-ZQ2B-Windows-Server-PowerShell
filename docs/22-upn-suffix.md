# Übung 22.1.2b – Alternatives UPN-Suffix

## Ziel
In der Gesamtstruktur `it.pro` wird das alternative UPN-Suffix `test.suffix` eingerichtet. Anschließend werden die Anmeldung mit dem neuen UPN und das Namenssuffixrouting zur Gesamtstruktur `gfnlab.test` geprüft.

## 1. Alternatives UPN-Suffix einrichten

**System:** Server3 (`it.pro`)

Das alternative UPN-Suffix wurde über PowerShell zur Gesamtstruktur hinzugefügt:

```powershell
Set-ADForest -Identity "it.pro" -UPNSuffixes @{Add="test.suffix"}
```

Dem Benutzer `Administrator` wurde der neue Benutzerprinzipalname zugewiesen:

```powershell
Set-ADUser -Identity "Administrator" -UserPrincipalName "administrator@test.suffix"
```

Die Überprüfung mit `Get-ADForest` und `Get-ADUser` bestätigte `test.suffix` sowie `administrator@test.suffix`. Die Konfiguration wurde außerdem in den Kontoeigenschaften sichtbar.

![UPN-Suffix des Administrators](../images/22-upn-suffix.png)

## 2. Anmeldung mit alternativem UPN

**System:** Server3

Nach dem Neustart wurde die Anmeldung mit `administrator@test.suffix` erfolgreich durchgeführt. Das Konto gehört weiterhin zur Domäne `it.pro`; lediglich der Anmeldename verwendet das alternative Suffix.

## 3. Namenssuffixrouting aktivieren

**System:** Server1 (`gfnlab.test`)

In **Active Directory-Domänen und -Vertrauensstellungen** wurde unter **gfnlab.test → Eigenschaften → Vertrauensstellungen → it.pro → Eigenschaften → Namenssuffixrouting** die Liste aktualisiert. Das Suffix `test.suffix` ist als **Aktiviert** ausgewiesen.

![Aktiviertes Namenssuffixrouting](../images/22-upn-suffixrouting.png)

## 4. Zugriff auf die andere Gesamtstruktur testen

**System:** Server3

Im Datei-Explorer wurde folgende Adresse geöffnet:

```text
\\server1.gfnlab.test\
```

Der Zugriff gelang. Die Freigaben `Freigabe`, `NETLOGON` und `SYSVOL` wurden angezeigt.

![Erfolgreicher Zugriff auf Server1](../images/22-upn-server1-zugriff.png)

## Ergebnis

Die Aufgabe wurde erfolgreich abgeschlossen:

- `test.suffix` wurde als alternatives UPN-Suffix in `it.pro` eingerichtet.
- `Administrator` besitzt den UPN `administrator@test.suffix`.
- Die Anmeldung mit dem alternativen UPN funktionierte.
- Das Namenssuffixrouting zu `gfnlab.test` ist aktiviert.
- Der Zugriff von Server3 auf die Freigaben von Server1 war erfolgreich.

**Hinweis:** Die Markdown-Datei liegt in `docs/`, die drei Screenshots liegen in `images/` im Repository-Hauptverzeichnis.
