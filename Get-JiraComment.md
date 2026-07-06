# Get-JiraComment

Ruft Kommentare eines Issues ab.

## Syntax

```powershell
Get-JiraComment -IssueKey <String> [-CommentId <String>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des Issues, z.B. `PROJ-123`. |
| `-CommentId` | ID eines einzelnen Kommentars (optional). Ohne Angabe werden alle Kommentare des Issues zurückgegeben. |

## Beispiele

```powershell
Get-JiraComment -IssueKey "PROJ-123"
Get-JiraComment -IssueKey "PROJ-123" -CommentId 10001
```

## Hinweise

- Nutzt `GET /rest/api/3/issue/{key}/comment` bzw. `GET /rest/api/3/issue/{key}/comment/{id}`.
- Siehe auch [Add-JiraComment](Add-JiraComment).
