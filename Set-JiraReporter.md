# Set-JiraReporter

Setzt den Reporter eines Issues.

## Syntax

```powershell
Set-JiraReporter -IssueKey <String> -AccountId <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des Issues, z.B. `PROJ-123`. |
| `-AccountId` | Atlassian Account ID des Nutzers, der als Reporter gesetzt werden soll. |

## Beispiel

```powershell
Set-JiraReporter -IssueKey "PROJ-123" -AccountId "5b10a2844c20165700ede21g"
```

## Hinweise

- Nutzt das allgemeine Issue-Update (`PUT /rest/api/3/issue/{key}` mit `fields.reporter.accountId`), da es für den Reporter (anders als beim Assignee) keinen dedizierten Endpoint gibt.
- Jira kennt für den Reporter keinen "unassigned"-Zustand — es gibt daher kein `Remove-JiraReporter`, nur das Ändern auf einen anderen Nutzer.
- Gibt danach das aktualisierte Issue zurück ([Get-JiraIssue](Get-JiraIssue)).
- Siehe auch [Set-JiraAssignee](Set-JiraAssignee).
