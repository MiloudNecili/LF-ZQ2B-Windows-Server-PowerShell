# Zertifizierungsstellen verwalten

Die Zertifizierungsstelle `gfnlab-ROOT-CA` auf `Server2` wurde verwendet, um eine EFS-Wiederherstellungsvorlage bereitzustellen und die automatische Registrierung eines Smartcard-Zertifikats zu prüfen. Die Registrierung wurde auf `W11` getestet; die Gruppenrichtlinie und die Sicherheitsgruppe wurden auf `DC` eingerichtet.

## EFS-Wiederherstellungszertifikat

In der Zertifikatvorlagenverwaltung wurden Vorlagen der Schemaversionen 1, 2 und 3 geprüft. Die Vorlage `EFS-Wiederherstellungs-Agent` wurde als `Neuer EFS-Wiederherstellungs-Agent` dupliziert und auf `Server2` veröffentlicht:

```powershell
certutil -SetCATemplates "+Neuer EFS-Wiederherstellungs-Agent"
```

Auf `W11` konnte `gfnlab\Administrator` das Zertifikat erfolgreich registrieren.

![Erfolgreiche Registrierung mit dem Administratorkonto](../images/efs-zertifikat-administrator.png)

Für `gfnlab\kk` war die Vorlage sichtbar, eine Anforderung war jedoch wegen fehlender Registrierungsberechtigung zunächst nicht möglich.

![Vorlage ohne Registrierungsberechtigung](../images/efs-zertifikat-kk-keine-berechtigung.png)

Auf `Server2` wurde für `Authentifizierte Benutzer` die Berechtigung `Registrieren` zugelassen. `Lesen` blieb zugelassen. Danach registrierte `gfnlab\kk` das EFS-Wiederherstellungszertifikat auf `W11` erfolgreich. Im persönlichen Zertifikatspeicher war es neben dem bereits vorhandenen Benutzerzertifikat sichtbar.

![EFS-Wiederherstellungszertifikat nach der Berechtigungsänderung](../images/efs-zertifikat-kk-erfolgreich.png)

## Automatische Registrierung für die Smartcard-Anmeldung

1. Auf `DC` wurde in der OU `Arbeit` die globale Sicherheitsgruppe `Smartcardanmeldung` erstellt. Die Gruppe `Domänen-Benutzer` wurde als Mitglied hinzugefügt.
2. Auf `Server2` wurde die Vorlage `Smartcard-Anmeldung` als `Smartcard-Anmeldung-Autoenrollment` dupliziert. Für `Smartcardanmeldung` wurden `Lesen`, `Registrieren` und `Automatisch registrieren` zugelassen.
3. Die Zertifizierungsstelle bestätigte die Veröffentlichung der Vorlage über Windows PowerShell:

   ```powershell
   certutil -SetCATemplates "+Smartcard-Anmeldung-Autoenrollment"
   ```

4. Das Gruppenrichtlinienobjekt `PKI` wurde mit `gfnlab.test` verknüpft. Unter `Benutzerkonfiguration > Richtlinien > Windows-Einstellungen > Sicherheitseinstellungen > Richtlinien für öffentliche Schlüssel` wurde `Zertifikatdienstclient - Automatische Registrierung` aktiviert. Die Optionen zur Erneuerung und Aktualisierung von Zertifikaten sowie zur Benachrichtigung über ablaufende Zertifikate wurden eingeschaltet.
5. Auf `W11` wurde die Richtlinie mit `gpupdate /force` aktualisiert. Nach der erneuten Anmeldung mit `gfnlab\kk` zeigte `gpresult /r` sowohl `PKI` unter den angewendeten Gruppenrichtlinienobjekten als auch `Smartcardanmeldung` unter den Sicherheitsgruppen.

### Ergebnis

Nach dem Aktualisieren von `Eigene Zertifikate > Zertifikate` waren drei Zertifikate vorhanden. Darunter befand sich das ohne manuelle Anforderung registrierte Zertifikat für `Smartcard-Anmeldung`, ausgestellt von `gfnlab-ROOT-CA` und gültig bis zum **02.12.2027**. Damit wurde die automatische Registrierung nachgewiesen. Eine Anmeldung mit einer physischen Smartcard wurde nicht getestet.

![Automatisch registriertes Zertifikat für die Smartcard-Anmeldung](../images/smartcard-autoenrollment-erfolgreich.png)
