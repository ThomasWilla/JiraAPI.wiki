# Add-JiraComment

Fügt einem Issue einen Kommentar hinzu.

## Syntax

```powershell
Add-JiraComment -IssueKey <String> -Body <String> [-Markdown]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-IssueKey` | Key oder ID des Issues, z.B. `PROJ-123`. |
| `-Body` | Kommentartext als reiner Text oder Markdown. Wird automatisch via [ConvertTo-JiraADF](ConvertTo-JiraADF) ins Atlassian Document Format umgewandelt. |
| `-Markdown` | Behandelt `-Body` als Markdown (Überschriften, Tabellen, Listen, Inline-Formatierung). |

## Beispiele

```powershell
# Plain Text
Add-JiraComment -IssueKey "PROJ-123" -Body "Das ist erledigt."

# Markdown
Add-JiraComment -IssueKey "PROJ-123" -Body "## Status`n`n| Schritt | Erledigt |`n|---|---|`n| Deploy | **Ja** |" -Markdown
```

## Hinweise

- Nutzt `POST /rest/api/3/issue/{key}/comment`.
- Siehe auch [Get-JiraComment](Get-JiraComment).
