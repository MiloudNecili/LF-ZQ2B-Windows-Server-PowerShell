# Active Directory: Standorte und Replikation

## Standortkonfiguration

In **Active Directory-Standorte und -Dienste** wurden die Standorte **München**, **Bern** und **Wien** angelegt. Der vorhandene Standort `Default-First-Site-Name` blieb zunächst bestehen.

![Angelegte Active Directory-Standorte](../images/ad-standorte.png)

## Subnetzzuordnung

Den Standorten wurden folgende IPv4-Subnetze zugewiesen:

| Standort | Subnetz |
|---|---|
| München | `192.168.1.0/24` |
| Bern | `192.168.2.0/24` |
| Wien | `192.168.3.0/24` |

![Subnetze und Standortzuordnung](../images/ad-subnetze.png)

## Domain Controller und Standortverknüpfung

Der Domain Controller `DC` wurde vom Standardstandort nach **München** verschoben. Unter `Inter-Site Transports > IP` wurde die Standortverknüpfung `Muenchen-Wien` für **München** und **Wien** erstellt.

Für diese Verknüpfung wurde die Replikation täglich ausschließlich im Zeitfenster **21:00 bis 06:00 Uhr** zugelassen.

![Zeitplan der Standortreplikation](../images/ad-replikationszeitplan.png)

## Bevorzugter Bridgeheadserver

Der Domain Controller `DC` am Standort **München** wurde für den Transport **IP** als bevorzugter Bridgeheadserver konfiguriert.

![Bridgeheadserver-Konfiguration](../images/ad-bridgeheadserver.png)

## DNS-SRV-Records

Im DNS-Manager wurden die standortbezogenen SRV-Einträge unter `_msdcs.gfnlab.test` geprüft. Für den Standort **München** waren unter anderem LDAP (`389`) und Kerberos (`88`) sichtbar.

![Standortbezogene DNS-SRV-Records](../images/ad-dns-srv-records.png)

## Wiederherstellung des Ausgangszustands

Nach Abschluss der Konfiguration wurde auf dem Hyper-V-Host der Prüfpunkt `Basis-AD` für `DC`, `Server1`, `Server2`, `Server3` und `W11` wiederhergestellt. Anschließend wurden die virtuellen Maschinen wieder gestartet.

**Ergebnis:** Die Standort-, Subnetz-, Replikations- und DNS-Konfiguration wurde durchgeführt und geprüft. Die Laborumgebung wurde anschließend auf den Prüfpunkt `Basis-AD` zurückgesetzt.
