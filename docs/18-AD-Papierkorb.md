# Active Directory-Papierkorb

## Aufgabe 21.2.3

**Systeme:** DC, Server1  
**Werkzeug:** Active Directory-Verwaltungscenter

## Durchführung

1. Auf DC den Active Directory-Papierkorb für `gfnlab.test` aktiviert. Der Container `Deleted Objects` war zunächst leer.
2. In der OU `Arbeit` den Benutzer **Otto Maier** mit UPN-Anmeldung `Otto` angelegt. Die Gruppenmitgliedschaft `Richtlinien-Ersteller-Besitzer` war vorgesehen.
3. Den Benutzer gelöscht und unter `Deleted Objects` wiedergefunden.
4. Mit **Wiederherstellen** an den ursprünglichen Speicherort zurückgeführt.
5. Die Wiederherstellung in der OU `Arbeit` kontrolliert. Anschließend zeigte `Mitglied von` nur `Domänen-Benutzer`; auch die PowerShell-Abfrage bestätigte die fehlende zusätzliche Mitgliedschaft.
6. Die Gruppenmitgliedschaft nachträglich manuell ergänzt und erneut geprüft:

   ```powershell
   Get-ADPrincipalGroupMembership -Identity Otto | Select-Object Name
   Add-ADGroupMember -Identity "Richtlinien-Ersteller-Besitzer" -Members "Otto"
   Get-ADPrincipalGroupMembership -Identity Otto | Select-Object Name
   ```

## Ergebnis

- Der AD-Papierkorb wurde aktiviert.
- `Otto Maier` wurde nach dem Löschen in der ursprünglichen OU `Arbeit` wiederhergestellt.
- Die zusätzliche Gruppenmitgliedschaft wurde **nicht automatisch wiederhergestellt**, sondern anschließend manuell gesetzt.
- Abschließend waren `Domänen-Benutzer` und `Richtlinien-Ersteller-Besitzer` nachweisbar.

## Screenshots

![Aktivierter AD-Papierkorb](../images/18-ad-papierkorb-aktiviert.png)

![Gelöschter Benutzer im Papierkorb](../images/18-ad-benutzer-geloescht.png)

![Gruppenmitgliedschaften nach manueller Korrektur](../images/18-ad-gruppenmitgliedschaft.png)
