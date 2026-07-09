# New-JiraIssue

Erstellt ein neues Jira-Issue.

## Syntax

```powershell
New-JiraIssue -ProjectKey <String> -IssueType <String> -Summary <String>
    [-Description <String>] [-Markdown] [-Fields <Hashtable>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-ProjectKey` | Key des Ziel-Projekts, z.B. `PROJ`. |
| `-IssueType` | Name des Issue-Typs, z.B. `Task`, `Bug`, `Story`. |
| `-Summary` | Titel des Issues. |
| `-Description` | Beschreibung als reiner Text oder Markdown. Wird automatisch via [ConvertTo-JiraADF](ConvertTo-JiraADF) ins Atlassian Document Format umgewandelt. |
| `-Markdown` | Behandelt `-Description` als Markdown (Überschriften, Tabellen, Listen, Inline-Formatierung). |
| `-Fields` | Zusätzliche/überschreibende Felder als Hashtable, z.B. `@{ priority = @{ name = "High" }; labels = @("foo") }`. |

## Beispiele

```powershell
# Plain Text
New-JiraIssue -ProjectKey "PROJ" -IssueType "Task" -Summary "Neue Aufgabe" -Description "Kurze Beschreibung"

# Markdown mit Tabelle
$md = @"
## Details

| Feld | Wert |
|---|---|
| Kunde | Firma AG |
| Priorität | **Hoch** |
"@
New-JiraIssue -ProjectKey "PROJ" -IssueType "Task" -Summary "Antrag" -Description $md -Markdown

# Mit zusätzlichen Feldern
New-JiraIssue -ProjectKey "PROJ" -IssueType "Bug" -Summary "Fehler XY" -Fields @{ priority = @{ name = "High" } }
```

## Hinweise

- Nutzt `POST /rest/api/3/issue`.
- Werte in `-Fields` überschreiben `-Description`, falls dort ebenfalls ein `description`-Key gesetzt wird.
