# Get-JiraWatcher

Ruft die Watcher eines Issues ab.

## Syntax

```powershell
Get-JiraWatcher -IssueKey <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des Issues, z.B. `PROJ-123`. |

## Beispiel

```powershell
Get-JiraWatcher -IssueKey "PROJ-123"
```

## Hinweise

- Nutzt `GET /rest/api/3/issue/{key}/watchers`, gibt das `watchers`-Array zurück (u.a. `accountId`, `displayName`, `active`).
- Siehe auch [Add-JiraWatcher](Add-JiraWatcher), [Remove-JiraWatcher](Remove-JiraWatcher).
