# Update-JiraIssue

Aktualisiert ein bestehendes Jira-Issue.

## Syntax

```powershell
Update-JiraIssue -IssueKey <String> [-Summary <String>] [-Description <String>] [-Markdown] [-Fields <Hashtable>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des zu aktualisierenden Issues, z.B. `PROJ-123`. |
| `-Summary` | Neuer Titel (optional). |
| `-Description` | Neue Beschreibung als reiner Text oder Markdown (optional). Wird automatisch via [ConvertTo-JiraADF](ConvertTo-JiraADF) umgewandelt. |
| `-Markdown` | Behandelt `-Description` als Markdown (Überschriften, Tabellen, Listen, Inline-Formatierung). |
| `-Fields` | Zusätzliche/überschreibende Felder als Hashtable, z.B. `@{ priority = @{ name = "Low" } }`. |

## Beispiele

```powershell
Update-JiraIssue -IssueKey "PROJ-123" -Summary "Neuer Titel"

Update-JiraIssue -IssueKey "PROJ-123" -Description $md -Markdown

Update-JiraIssue -IssueKey "PROJ-123" -Fields @{ labels = @("dringend") }
```

## Hinweise

- Nutzt `PUT /rest/api/3/issue/{key}` und gibt anschliessend das aktualisierte Issue über [Get-JiraIssue](Get-JiraIssue) zurück.
- Wirft einen Fehler, wenn keiner von `-Summary`, `-Description` oder `-Fields` angegeben wird.
