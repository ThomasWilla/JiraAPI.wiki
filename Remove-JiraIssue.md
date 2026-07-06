# Remove-JiraIssue

Löscht ein Jira-Issue.

## Syntax

```powershell
Remove-JiraIssue -IssueKey <String> [-DeleteSubtasks]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des zu löschenden Issues, z.B. `PROJ-123`. |
| `-DeleteSubtasks` | Löscht auch vorhandene Subtasks. Ohne diesen Switch schlägt das Löschen fehl, falls Subtasks existieren. |

## Beispiel

```powershell
Remove-JiraIssue -IssueKey "PROJ-123"
Remove-JiraIssue -IssueKey "PROJ-123" -DeleteSubtasks
```

## Hinweise

- Nutzt `DELETE /rest/api/3/issue/{key}`.
- Unterstützt `-WhatIf`/`-Confirm` (`SupportsShouldProcess`).
