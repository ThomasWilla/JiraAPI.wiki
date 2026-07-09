# ConvertTo-JiraADF

Wandelt Text oder Markdown in ein Atlassian Document Format (ADF) Dokument um. Jira Cloud v3 erwartet für Felder wie `description` oder Kommentar-`body` ADF statt reinem Text/HTML.

## Syntax

```powershell
ConvertTo-JiraADF -InputText <String>
ConvertTo-JiraADF -InputText <String> [-Markdown]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-InputText` | Der umzuwandelnde Text. Nimmt Eingaben auch über die Pipeline entgegen. |
| `-Markdown` | Behandelt `-InputText` als Markdown: Überschriften, Tabellen, Listen und Inline-Formatierung werden in ADF umgewandelt. |

## Verhalten

- **Ohne `-Markdown`**: Jede Zeile (getrennt durch `` `n ``) wird zu einem eigenen ADF-Absatz.
- **Mit `-Markdown`**: Der Text wird anhand von Leerzeilen in Blöcke zerlegt und je Block erkannt:
  - `# Text` bis `###### Text` → ADF `heading` (level 1–6)
  - `- Text` / `* Text` → ADF `bulletList`
  - `1. Text` → ADF `orderedList`
  - Tabellenzeilen (`| A | B |` mit optionaler `|---|---|`-Trennzeile) → ADF `table`
  - Alles andere → ADF `paragraph`, mehrere Zeilen im selben Block mit `hardBreak` verbunden

  Innerhalb von Absätzen, Listenpunkten und Tabellenzellen wird zusätzlich Inline-Markdown umgewandelt: `**fett**`/`__fett__` → `strong`, `*kursiv*`/`_kursiv_` → `em`, `` `code` `` → `code`, `[Text](URL)` → `link`.

## Beispiele

```powershell
# Plain Text
ConvertTo-JiraADF -InputText "Erste Zeile`nZweite Zeile"

# Markdown mit Tabelle und Überschrift
$md = @"
## Antrag

| Feld | Wert |
|---|---|
| Kunde | Firma AG |
| Priorität | **Hoch** |
"@
ConvertTo-JiraADF -InputText $md -Markdown
```

## Hinweise

- Wird intern von [New-JiraIssue](New-JiraIssue), [Update-JiraIssue](Update-JiraIssue) und [Add-JiraComment](Add-JiraComment) verwendet — diese haben jeweils ebenfalls einen `-Markdown` Switch.
