# Remove-JiraAssignee

Entfernt die Zuweisung (Assignee) eines Issues, das Issue wird unassigned.

## Syntax

```powershell
Remove-JiraAssignee -IssueKey <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des Issues, z.B. `PROJ-123`. |

## Beispiel

```powershell
Remove-JiraAssignee -IssueKey "PROJ-123"
```

## Hinweise

- Nutzt `PUT /rest/api/3/issue/{key}/assignee` mit `accountId: null`.
- Gibt danach das aktualisierte Issue zurück ([Get-JiraIssue](Get-JiraIssue)).
- Siehe auch [Set-JiraAssignee](Set-JiraAssignee).
