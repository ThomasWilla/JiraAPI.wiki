# Set-JiraAssignee

Weist ein Issue einem Nutzer zu (Assignee).

## Syntax

```powershell
Set-JiraAssignee -IssueKey <String> -AccountId <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des Issues, z.B. `PROJ-123`. |
| `-AccountId` | Atlassian Account ID des Nutzers, dem das Issue zugewiesen werden soll. |

## Beispiel

```powershell
Set-JiraAssignee -IssueKey "PROJ-123" -AccountId "5b10a2844c20165700ede21g"
```

## Hinweise

- Nutzt den dedizierten Endpoint `PUT /rest/api/3/issue/{key}/assignee`.
- Gibt danach das aktualisierte Issue zurück ([Get-JiraIssue](Get-JiraIssue)).
- Siehe auch [Remove-JiraAssignee](Remove-JiraAssignee), [Set-JiraReporter](Set-JiraReporter).
