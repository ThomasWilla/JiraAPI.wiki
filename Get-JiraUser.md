# Get-JiraUser

Sucht Jira-Nutzer per Name/E-Mail oder ruft einen Nutzer per Account ID ab. Wird vor allem genutzt, um die `accountId` für [Add-JiraWatcher](Add-JiraWatcher), [Set-JiraAssignee](Set-JiraAssignee) und [Set-JiraReporter](Set-JiraReporter) nachzuschlagen.

## Syntax

```powershell
Get-JiraUser -Query <String> [-MaxResults <Int32>]
Get-JiraUser -AccountId <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-Query` | Such-String (Name oder E-Mail-Adresse), z.B. `"Thomas"` oder `"thomas@firma.ch"`. |
| `-MaxResults` | Maximale Trefferanzahl bei der Suche per `-Query`. Standard: 50. |
| `-AccountId` | Atlassian Account ID eines bekannten Nutzers (Direktabruf statt Suche). |

## Beispiele

```powershell
# Nach Nutzer suchen (liefert u.a. accountId, displayName, active)
Get-JiraUser -Query "thomas@firma.ch"

# Bekannten Nutzer per Account ID abrufen
Get-JiraUser -AccountId "5b10a2844c20165700ede21g"
```

## Hinweise

- Nutzt `GET /rest/api/3/user/search?query=...` bzw. `GET /rest/api/3/user?accountId=...`.
- Die zurückgegebene `accountId` wird von [Add-JiraWatcher](Add-JiraWatcher), [Remove-JiraWatcher](Remove-JiraWatcher), [Set-JiraAssignee](Set-JiraAssignee) und [Set-JiraReporter](Set-JiraReporter) benötigt.
