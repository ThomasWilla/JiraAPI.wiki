# Add-JiraComment

Fügt einem Issue einen Kommentar hinzu.

## Syntax

```powershell
Add-JiraComment -IssueKey <String> -Body <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des Issues, z.B. `PROJ-123`. |
| `-Body` | Kommentartext als reiner Text. Wird automatisch via [ConvertTo-JiraADF](ConvertTo-JiraADF) ins Atlassian Document Format umgewandelt. |

## Beispiel

```powershell
Add-JiraComment -IssueKey "PROJ-123" -Body "Das ist erledigt."
```

## Hinweise

- Nutzt `POST /rest/api/3/issue/{key}/comment`.
- Siehe auch [Get-JiraComment](Get-JiraComment).
