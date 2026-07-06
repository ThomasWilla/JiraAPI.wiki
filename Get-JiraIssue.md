# Get-JiraIssue

Ruft ein einzelnes Issue per Key/ID ab, oder sucht Issues per JQL (paginiert automatisch über alle Treffer).

## Syntax

```powershell
Get-JiraIssue -IssueKey <String> [-Fields <String[]>]
Get-JiraIssue -Jql <String> [-MaxResults <Int32>] [-Fields <String[]>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID eines einzelnen Issues, z.B. `PROJ-123`. |
| `-Jql` | JQL-Suchausdruck, z.B. `project = PROJ AND status = Open`. |
| `-MaxResults` | Seitengrösse pro Anfrage bei einer JQL-Suche. Standard: 50. |
| `-Fields` | Einzuschliessende Felder, z.B. `"summary","status","assignee"`. Standard: alle Felder der API. |

## Beispiele

```powershell
# Einzelnes Issue
Get-JiraIssue -IssueKey "PROJ-123"

# JQL-Suche mit Feldauswahl
Get-JiraIssue -Jql "project = PROJ AND status = Open" -Fields "summary","status"
```

## Hinweise

- Bei `-IssueKey` wird `GET /rest/api/3/issue/{key}` genutzt.
- Bei `-Jql` wird `POST /rest/api/3/search/jql` genutzt (Nachfolger des seit August 2025 abgeschalteten `/rest/api/3/search`) und automatisch über `nextPageToken` paginiert, bis `isLast` `true` ist.
- Wird intern auch von [Update-JiraIssue](Update-JiraIssue) verwendet, um das aktualisierte Issue zurückzugeben.
