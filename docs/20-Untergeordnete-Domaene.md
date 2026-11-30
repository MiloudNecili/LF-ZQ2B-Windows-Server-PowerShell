# Untergeordnete Domäne und Vertrauensstellungen

## Übung 22.1.1

**Umgebung:** `gfnlab.test` mit DC und Server1; Server2 als Domänencontroller der neuen untergeordneten Domäne.

## Untergeordnete Domäne einrichten

Server2 wurde aus `gfnlab.test` in die Arbeitsgruppe `WORKGROUP` überführt. Anschließend wurden die Active Directory-Domänendienste installiert und Server2 als erster Domänencontroller der untergeordneten Domäne `sub.gfnlab.test` heraufgestuft. DNS-Server und globaler Katalog wurden aktiviert.

Die Domäneninformationen wurden auf Server2 geprüft:

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, ParentDomain
```

| Eigenschaft | Ergebnis |
| --- | --- |
| DNSRoot | `sub.gfnlab.test` |
| NetBIOSName | `SUB` |
| ParentDomain | `gfnlab.test` |

![Nachweis der untergeordneten Domäne](../images/20-untergeordnete-domaene.png)

## Vertrauensstellungen prüfen

Auf DC wurde unter **Active Directory-Domänen und -Vertrauensstellungen** die automatisch angelegte Beziehung zwischen `gfnlab.test` und `sub.gfnlab.test` geprüft. Sie ist **bidirektional und transitiv**. Die Funktion **Überprüfen** bestätigte: „Die Vertrauensstellung wurde bestätigt. Sie ist aktiv.“

![Automatische Vertrauensstellungen](../images/20-domaenen-vertrauensstellungen.png)

## DNS und Namensauflösung

Auf DC wurde die DNS-Delegierung `sub` in der Zone `gfnlab.test` mit dem Nameserver `server2.sub.gfnlab.test` (`192.168.1.2`) kontrolliert. Auf Server2 waren in `sub.gfnlab.test` die NS- und A-Records vorhanden. Als DNS-Weiterleitung war `192.168.1.200` (DC) eingetragen.

Die Namensauflösung von DC ergab:

| Befehl | Ergebnis |
| --- | --- |
| `ping server2 -4` | Erfolgreich, `192.168.1.2` |
| `ping server2.sub -4` | Name nicht gefunden |
| `ping server2.sub.gfnlab -4` | Name nicht gefunden |
| `ping server2.sub.gfnlab.test -4` | Erfolgreich, `192.168.1.2` |

Auf Server2 löste `ping dc` den Namen `dc.gfnlab.test` zu `192.168.1.200` auf (0 % Paketverlust). Die DNS-Suffixsuchliste enthielt `sub.gfnlab.test` und `gfnlab.test`.

## Ergebnis

Die untergeordnete Domäne wurde erfolgreich eingerichtet. Die automatische Vertrauensstellung wurde als aktiv bestätigt; DNS-Delegierung und Namensauflösung entsprachen den erwarteten Ergebnissen.
