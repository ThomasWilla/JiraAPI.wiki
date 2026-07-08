# Add-JiraWatcher

Fügt einem Issue einen Watcher hinzu.

## Syntax

```powershell
Add-JiraWatcher -IssueKey <String> -AccountId <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des Issues, z.B. `PROJ-123`. |
| `-AccountId` | Atlassian Account ID des Nutzers, der als Watcher hinzugefügt werden soll (nicht E-Mail/Anzeigename). |

## Beispiel

```powershell
Add-JiraWatcher -IssueKey "PROJ-123" -AccountId "5b10a2844c20165700ede21g"
```

## Hinweise

- Nutzt `POST /rest/api/3/issue/{key}/watchers`.
- Gibt danach die aktuelle Watcher-Liste zurück ([Get-JiraWatcher](Get-JiraWatcher)).
- Die Account ID findest du z.B. über `https://<deinefirma>.atlassian.net/rest/api/3/user/search?query=<email-oder-name>`.
- Siehe auch [Remove-JiraWatcher](Remove-JiraWatcher).
