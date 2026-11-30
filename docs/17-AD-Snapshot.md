# Active Directory-Snapshot und Benutzervergleich

## Aufgabe 21.1

**Umgebung:** DC (`gfnlab.test`), Server1 eingeschaltet  
**Benutzer:** Karl Klammer (`kk`)

## Durchführung

1. Beim Benutzer `kk` die private Rufnummer `987654321` hinterlegt.
2. Mit `ntdsutil` einen Snapshot der NTDS-Instanz erstellt und eingebunden:

   ```text
   ntdsutil
   snapshot
   activate instance ntds
   create
   list all
   mount 1
   ```

3. Die Snapshot-Datenbank unter `C:\$SNAP_202611300830_VOLUMEC$\Windows\NTDS\ntds.dit` geprüft und mit `dsamain` auf LDAP-Port `51389` bereitgestellt:

   ```powershell
   dsamain -dbpath 'C:\$SNAP_202611300830_VOLUMEC$\Windows\NTDS\ntds.dit' -ldapport 51389
   ```

4. In **Active Directory-Benutzer und -Computer** die Snapshot-Instanz über `localhost:51389` geöffnet. Die gespeicherte private Rufnummer lautete `987654321`.
5. In der produktiven AD-Instanz die Rufnummer auf `123456789` geändert und mit PowerShell kontrolliert:

   ```powershell
   Set-ADUser -Identity kk -HomePhone "123456789"
   Get-ADUser -Identity kk -Properties HomePhone | Select-Object Name,HomePhone
   ```

6. `dsamain` beendet und den Snapshot mit `ntdsutil` / `snapshot` / `unmount 1` ausgehängt.

## Ergebnis

- **Snapshot:** `987654321` (gespeicherter Stand)
- **Aktuelles Active Directory:** `123456789` (durch `Get-ADUser` bestätigt)
- Snapshot erfolgreich erstellt, eingebunden und wieder ausgehängt.

## Nachweise

![Rufnummer im AD-Snapshot](../images/17-ad-snapshot-vergleich.png)

![Aktuelle Rufnummer in Active Directory](../images/17-ad-rufnummer-aktuell.png)
