# Remove-JiraWatcher

Entfernt einen Watcher von einem Issue.

## Syntax

```powershell
Remove-JiraWatcher -IssueKey <String> -AccountId <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des Issues, z.B. `PROJ-123`. |
| `-AccountId` | Atlassian Account ID des Nutzers, der als Watcher entfernt werden soll. |

## Beispiel

```powershell
Remove-JiraWatcher -IssueKey "PROJ-123" -AccountId "5b10a2844c20165700ede21g"
```

## Hinweise

- Nutzt `DELETE /rest/api/3/issue/{key}/watchers?accountId={accountId}`.
- Gibt danach die aktuelle Watcher-Liste zurück ([Get-JiraWatcher](Get-JiraWatcher)).
- Siehe auch [Add-JiraWatcher](Add-JiraWatcher).
