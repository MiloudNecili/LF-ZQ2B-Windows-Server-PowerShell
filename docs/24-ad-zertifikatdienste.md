# Active Directory-Zertifikatdienste

## Zertifizierungsstelle einrichten

Auf `Server2.gfnlab.test` wurden die Rollendienste **Zertifizierungsstelle**, **Zertifizierungsstellen-Webregistrierung** und **Online-Responder** installiert. Die Stammzertifizierungsstelle `gfnlab-ROOT-CA` wurde konfiguriert.

![Erfolgreiche Konfiguration der Zertifizierungsstelle](../images/ad-cs-konfiguration-erfolgreich.png)

## Stammzertifikat überprüfen

Auf `W11` wurde das Stammzertifikat `gfnlab-ROOT-CA` unter **Zertifikate (Lokaler Computer) → Vertrauenswürdige Stammzertifizierungsstellen → Zertifikate** nachgewiesen.

![Stammzertifikat im lokalen Zertifikatspeicher](../images/ad-cs-stammzertifikat-w11.png)

Auf `DC` wurden die Zertifikatrichtlinien in der **Default Domain Policy** eingesehen. Im **ADSI-Editor** wurde der Eintrag `CN=gfnlab-ROOT-CA` unter **CN=Configuration → CN=Services → CN=Public Key Services → CN=Certification Authorities** bestätigt.

![Stammzertifikat in Active Directory](../images/ad-cs-stammzertifikat-adsi.png)

## Stammzertifikat exportieren

Auf `Server2` wurde das Stammzertifikat im Format **DER-codiert-binär X.509 (.CER)** nach `C:\cert\gfnlab-root-ca.cer` exportiert. Anschließend wurde die Datei über die administrative Freigabe `\\Server2\c$\cert` nach `C:\cert\` auf `W11` kopiert. Die Datei wurde dort nachgewiesen.

## Benutzerzertifikat ausstellen

Auf `W11` wurde für den Domänenbenutzer `gfnlab\kk` (Karl Klammer) über **MMC → Zertifikate – Aktueller Benutzer → Eigene Zertifikate → Neues Zertifikat anfordern** ein Zertifikat mit der Vorlage **Benutzer** registriert.

- Ausgestellt für: `Karl Klammer`
- Ausgestellt von: `gfnlab-ROOT-CA`
- Gültigkeit: `01.12.2026` bis `01.12.2027`
- Privater Schlüssel vorhanden

![Ausgestelltes Benutzerzertifikat](../images/ad-cs-benutzerzertifikat-w11.png)

## Zertifizierungsstellen-Webregistrierung

Auf `Server2` wurde **Zertifizierungsstellen-Webregistrierung** konfiguriert. Auf `W11` wurde `http://Server2/certsrv` geöffnet. Unter **Ein Zertifikat anfordern** waren die Optionen **Benutzerzertifikat** und **erweiterte Zertifikatanforderung** verfügbar. Ein weiterer Zertifikatantrag wurde nicht gestellt.

![Webregistrierung und Zertifikatanforderung](../images/ad-cs-webregistrierung.png)

## Zertifikatsperrung und Sperrliste

Auf `Server2` wurde das Benutzerzertifikat von `kk` in der Zertifizierungsstellenverwaltung mit dem Sperrgrund **Zertifikat blockiert** gesperrt. Anschließend wurde unter **Gesperrte Zertifikate → Alle Aufgaben → Veröffentlichen** eine **Neue Sperrliste** erstellt.

Die Zertifikatsanzeige bestätigte den Status **Dieses Zertifikat wurde durch seine Zertifizierungsstelle gesperrt**.

![Gesperrtes Benutzerzertifikat](../images/ad-cs-zertifikat-gesperrt.png)

Danach wurde die Sperrung über **Alle Aufgaben → Sperrung des Zertifikats aufheben** aufgehoben. Das Zertifikat erschien wieder unter **Ausgestellte Zertifikate**.

## Online-Responder aktivieren

Auf `Server2` wurde der bereits installierte Rollendienst **Online-Responder** über **Active Directory-Zertifikatdienste auf dem Zielserver konfigurieren** aktiviert.

Die weiterführende OCSP-Konfiguration, Sperrkonfiguration sowie CDP-/AIA-Konfiguration wurden nicht durchgeführt.

## Abschluss

Die Zertifizierungsstelle, das Stammzertifikat, die Benutzerzertifikatausstellung, die Webregistrierung, die Sperrlistenveröffentlichung und die Aktivierung des Online-Responders wurden bearbeitet. Es wurden keine Hyper-V-Prüfpunkte angewendet oder neu erstellt.
