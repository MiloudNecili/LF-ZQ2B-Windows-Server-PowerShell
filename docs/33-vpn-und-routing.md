# VPN und Routing auf Windows Server

## Ziel

Einrichtung und Erprobung von LAN-Routing, Network Address Translation (NAT), Remote Access VPN und richtlinienbasierten VPN-Zugriffsberechtigungen in der Domäne `gfnlab.test`.

## Laborumgebung

| System | Aufgabe |
|---|---|
| LAB-Host | Hyper-V-Host und Verwaltung der virtuellen Netzwerkswitches |
| Server2 | RRAS-Router, NAT- und VPN-Server, NPS-Richtlinien |
| DC | Domänencontroller, DNS und Routing-/NAT-Testclient |
| W11 | Routing- und VPN-Testclient |

## 1. Routing zwischen VPN und Domänennetz

Auf dem LAB-Host wurde ein privater Hyper-V-Switch `VPN` eingerichtet. `Server2` und `W11` erhielten zusätzliche virtuelle Netzwerkadapter an diesem Switch.

- Server2, Adapter `VPN`: `172.16.0.1/16`, DNS `192.168.1.200`.
- W11, Adapter `VPN`: `172.16.0.2/16`, Gateway `172.16.0.1`, DNS `192.168.1.200`.
- Server2, Berlin: `192.168.1.2/24`.
- DC: `192.168.1.200/24`.

Auf Server2 wurden die Rollen `RemoteAccess`, `Routing` und `DirectAccess-VPN` installiert. RRAS wurde eingerichtet und gestartet. Die IPv4-Routingtabellen wurden mit `route print`, `route print -4` und `Get-NetRoute` untersucht.

Der Ping von W11 zu `172.16.0.1` war erfolgreich. Der erste Ping zu DC scheiterte zunächst am Rückweg. Auf DC wurde deshalb die persistente Route `172.16.0.0/16` über `192.168.1.2` eingerichtet. Anschließend antwortete DC auf vier von vier Ping-Anfragen; `tracert` zeigte den Weg über Server2 zum DC.

## 2. NAT mit Routing und RAS

Für den NAT-Versuch wurde der VPN-Adapter von Server2 vorübergehend an `External Network` angeschlossen und per DHCP konfiguriert:

- Externe IPv4-Adresse: `10.100.27.66/24`.
- Externes Gateway: `10.100.27.254`.
- RRAS-NAT: Adapter `VPN` als öffentliche Schnittstelle mit NAT; `vEthernet (Externes Netzwerk)` als private Schnittstelle.

Auf DC wurde `192.168.1.2` als Default Gateway eingetragen. Der externe Verbindungstest zu `1.1.1.1:443` ergab `TcpTestSucceeded = True`. Zusätzlich waren Ping zu `8.8.8.8` und die DNS-Auflösung von `www.gfn.de` über `8.8.8.8` erfolgreich. In RRAS wurden aktive NAT-Sitzungszuordnungen beobachtet.

**Nachweis: NAT und Routing**

![Erfolgreicher NAT- und Routingtest](../images/01-nat-routing-erfolgreich.png)

## 3. VPN-Server und VPN-Client

Nach dem NAT-Versuch wurde Server2s VPN-Adapter wieder an den privaten Switch `VPN` angeschlossen und mit `172.16.0.1/16` sowie DNS `192.168.1.200` konfiguriert.

RRAS wurde als VPN-Server mit Windows-Authentifizierung eingerichtet. Die bestätigte statische Adressvergabe lautet `172.16.0.100–172.16.0.150`. Auf W11 wurde die VPN-Verbindung `Vpn01` mit dem Serverziel `172.16.0.1` erstellt.

Der Domänenbenutzer `GFNLAB\kk` (Karl Klammer) erhielt zunächst eine ausdrückliche Einwahlberechtigung. Die VPN-Verbindung wurde erfolgreich aufgebaut (`RasDial ExitCode 0`, `Connected`); W11 erhielt `172.16.0.101/32`. Der Zugriff auf Server2 und DC über `Vpn01` gelang. Der VPN-Server zeigte eine aktive Verbindung für `GFNLAB\kk`, Client-IP `172.16.0.101`, Tunneltyp `PPTP`.

**Nachweis: erfolgreiche VPN-Verbindung**

![Erfolgreiche VPN-Verbindung auf W11](../images/02-vpn-verbindung-erfolgreich.png)

## 4. NPS-Netzwerkrichtlinien und Zugriffsbeschränkung

Die direkte Einwahlberechtigung für `GFNLAB\kk` wurde entfernt, sodass die Netzwerkrichtlinien den Zugriff steuern. Ein anschließender Verbindungsversuch wurde mit `RAS-Fehler 812` abgelehnt.

Auf Server2 wurde NPS (`NPAS`) installiert. Die vorhandene Richtlinie `Verbindungen mit Microsoft-Routing- und Remotezugriffsserver` wurde zunächst auf `NP-Allow-Dial-in = TRUE` gesetzt. Damit war der VPN-Verbindungsaufbau für `GFNLAB\kk` erneut erfolgreich.

Anschließend wurde die Netzwerkrichtlinie `Nur Admins` eingerichtet:

- Status: `Aktiviert`.
- Verarbeitungsreihenfolge: `1`.
- Bedingung: Mitgliedschaft in `Domänen-Admins`, SID `S-1-5-21-2291510139-2047810851-174218835-512`.
- Zugriff: `NP-Allow-Dial-in = TRUE`.
- Die vorherige allgemeine RRAS-Freigaberichtlinie wurde deaktiviert.

**Berechtigungstest:** `GFNLAB\kk` wurde mit Fehler `812` abgewiesen; `GFNLAB\Administrator` konnte sich erfolgreich verbinden (`RasDial ExitCode 0`). Zusätzlich wurde `AdminVPN` auf W11 erstellt, erfolgreich verbunden und anschließend getrennt.

**Nachweis: aktive VPN-Verbindung am Server**

![Aktive VPN-Verbindung und Benutzerzuordnung auf Server2](../images/03-vpn-aktive-verbindung.png)

## 5. Ergebnis und verbleibende Punkte

Die Routing-, NAT- und VPN-Verbindungstests sowie die Zugriffssteuerung für die getesteten Konten waren erfolgreich. Die verwendete PPTP-Verbindung ist nur für das Labor geeignet und keine Empfehlung für produktive VPN-Bereitstellungen.

Die in der Aufgabe genannten EAP-Methoden `EAP-MSCHAP v2` und `Smartcard/Zertifikat` wurden nicht als vollständig konfigurierte und getestete NPS-Methoden nachgewiesen. Bei der Zertifikatsprüfung war `CN=CLIUSR` nicht vertrauenswürdig (`UntrustedRoot`); ein anderes Zertifikat `CN=Server2.gfnlab.test` zeigte eine gültige Kette, seine Eignung für die vollständige EAP-TLS-Konfiguration wurde jedoch nicht abschließend bestätigt.

Vor Beginn der Arbeiten wurden Checkpoints `Vor-Tag31` für `DC`, `Server1`, `Server2`, `Server3` und `W11` erstellt. Die abschließende Erstellung der Checkpoints `Tag31` wurde angewiesen, aber ein erfolgreicher Ausführungsnachweis liegt in diesem Gespräch noch nicht vor. Es wurde kein Checkpoint zurückgesetzt.
