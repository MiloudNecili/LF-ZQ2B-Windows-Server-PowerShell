# Password Settings Objects

## Aufgabe 21.4

**Umgebung:** Domäne `gfnlab.test`; Konfiguration auf DC über das Active Directory-Verwaltungscenter (ADAC).

## Konfiguration

Im `Password Settings Container` wurden zwei Password Settings Objects (PSOs) erstellt:

| Einstellung | Kennwort-Leicht | Kennwort-Schwer |
| --- | --- | --- |
| Rangfolge | 100 | 100 |
| Mindestlänge | 2 Zeichen | 12 Zeichen |
| Weitere Einstellungen | Übrige aktivierte Optionen deaktiviert | Standardwerte beibehalten |
| Direkt angewendet auf | Karl Klammer (`kk`) | Otto Maier (`Otto`) |

Die resultierenden Kennworteinstellungen wurden in ADAC für beide Benutzer geprüft und jeweils korrekt angezeigt.

## Funktionstest

| Benutzer | Testkennwort | Ergebnis |
| --- | --- | --- |
| Karl Klammer | `12` | Akzeptiert |
| Otto Maier | `12` | Abgelehnt |
| Otto Maier | `Kennw0rt!` | Abgelehnt |
| Otto Maier | `Kennw0rt1234` | Akzeptiert |

Die Ablehnung bei Otto Maier wurde durch eine Fehlermeldung zu Kennwortlänge, Komplexität und Verlauf bestätigt.

## Abschluss

ADAC wurde geschlossen. Anschließend wurden die VMs auf den Hyper-V-Prüfpunkt `Basis-AD` zurückgesetzt und gestartet. Die Statusabfrage bestätigte `Running` für **DC, Server1, Server2, Server3 und W11**. Eine erneute Prüfung der AD-Replikation erfolgte dabei nicht.

Die PSO-Änderungen gehören zum zurückgesetzten Übungszustand und sind daher nicht als weiterhin vorhanden anzusehen.

## Screenshots

![Konfiguration von Kennwort-Leicht](../images/19-kennwort-leicht.png)

![Konfiguration von Kennwort-Schwer](../images/19-kennwort-schwer.png)

![Abgelehnter Kennworttest für Otto Maier](../images/19-kennwort-schwer-abgelehnt.png)
