# ConvertTo-JiraADF

Wandelt reinen Text in ein minimales Atlassian Document Format (ADF) Dokument um. Jira Cloud v3 erwartet für Felder wie `description` oder Kommentar-`body` ADF statt reinem Text/HTML.

## Syntax

```powershell
ConvertTo-JiraADF -InputText <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-InputText` | Der umzuwandelnde Text. Jede Zeile (getrennt durch `` `n ``) wird zu einem eigenen Absatz. Nimmt Eingaben auch über die Pipeline entgegen. |

## Beispiele

```powershell
ConvertTo-JiraADF -InputText "Erste Zeile`nZweite Zeile"
```

```json
{
  "type": "doc",
  "version": 1,
  "content": [
    { "type": "paragraph", "content": [ { "type": "text", "text": "Erste Zeile" } ] },
    { "type": "paragraph", "content": [ { "type": "text", "text": "Zweite Zeile" } ] }
  ]
}
```

## Hinweise

- Wird intern von [New-JiraIssue](New-JiraIssue), [Update-JiraIssue](Update-JiraIssue) und [Add-JiraComment](Add-JiraComment) verwendet, wenn dort reiner Text übergeben wird.
- Unterstützt nur einfache Absätze (kein Markdown/Rich-Text). Für komplexere ADF-Dokumente (Listen, Formatierung, Links) direkt ein ADF-Objekt an `-Fields`/`-Body` übergeben.
