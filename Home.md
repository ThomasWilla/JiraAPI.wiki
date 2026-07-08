# JiraAPI

PowerShell-Modul für die Jira Cloud REST API (v3): Issues lesen/suchen/erstellen/bearbeiten/löschen, Kommentare verwalten, ADF-Konvertierung und konfigurierbarer Firmenproxy.

## Installation

```powershell
git clone https://github.com/ThomasWilla/JiraAPI.git
Import-Module "C:\Pfad\zu\JiraAPI\1.0.0\JiraAPI.psd1"
```

## Erste Schritte

```powershell
Connect-Jira -BaseUrl "https://deinefirma.atlassian.net" -Email "du@firma.ch" -ApiToken (Read-Host -AsSecureString)
Get-JiraIssue -IssueKey "PROJ-123"
```

Mit Proxy:

```powershell
Set-JiraProxyConfig -Name "client-proxy" -ProxyUrl "http://client-proxy.firma.ch:8080" -UseDefaultCredentials
Connect-Jira -BaseUrl "https://deinefirma.atlassian.net" -Email "du@firma.ch" -ApiToken $Token -ProxyServer "client-proxy"
```

## Befehle

| Befehl | Kurzbeschreibung |
|---|---|
| [Connect-Jira](Connect-Jira) | Verbindung zu Jira Cloud herstellen (API-Token, optional Proxy) |
| [Disconnect-Jira](Disconnect-Jira) | Aktuelle Verbindung trennen |
| [Get-JiraIssue](Get-JiraIssue) | Issue per Key abrufen, oder Issues per JQL suchen (mit Pagination) |
| [New-JiraIssue](New-JiraIssue) | Neues Issue erstellen |
| [Update-JiraIssue](Update-JiraIssue) | Bestehendes Issue aktualisieren |
| [Remove-JiraIssue](Remove-JiraIssue) | Issue löschen |
| [Get-JiraComment](Get-JiraComment) | Kommentare eines Issues abrufen |
| [Add-JiraComment](Add-JiraComment) | Kommentar zu einem Issue hinzufügen |
| [Get-JiraUser](Get-JiraUser) | Nutzer per Name/E-Mail suchen (liefert Account ID) oder per Account ID abrufen |
| [Get-JiraWatcher](Get-JiraWatcher) | Watcher eines Issues abrufen |
| [Add-JiraWatcher](Add-JiraWatcher) | Watcher zu einem Issue hinzufügen |
| [Remove-JiraWatcher](Remove-JiraWatcher) | Watcher von einem Issue entfernen |
| [Set-JiraAssignee](Set-JiraAssignee) | Issue einem Nutzer zuweisen |
| [Remove-JiraAssignee](Remove-JiraAssignee) | Zuweisung eines Issues entfernen (unassigned) |
| [Set-JiraReporter](Set-JiraReporter) | Reporter eines Issues setzen |
| [ConvertTo-JiraADF](ConvertTo-JiraADF) | Reinen Text ins Atlassian Document Format (ADF) umwandeln |
| [Set-JiraProxyConfig](Set-JiraProxyConfig) | Proxy-Profil in der Konfigurationsdatei anlegen/aktualisieren |

## Struktur

```
JiraAPI/
├── Configurations/
│   └── ProxyConfig.json        # Benannte Proxy-Profile (server-proxy, client-proxy, ...)
└── 1.0.0/
    ├── JiraAPI.psd1
    ├── JiraAPI.psm1
    ├── Public/                 # Eine Funktion pro Datei, wird exportiert
    └── Private/                # Interne Hilfsfunktionen (API-Wrapper, Proxy-Auflösung)
```

## Hinweis

Alle Funktionen nutzen die Jira Cloud REST API v3 (`/rest/api/3/...`). Felder wie `description` und Kommentar-`body` erwarten das Atlassian Document Format (ADF) statt reinem Text/HTML — die entsprechenden Funktionen wandeln übergebenen reinen Text automatisch via [ConvertTo-JiraADF](ConvertTo-JiraADF) um.
