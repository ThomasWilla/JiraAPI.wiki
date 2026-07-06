# Connect-Jira

Stellt eine Verbindung zu Jira Cloud her (API-Token-Auth). Muss vor allen anderen Befehlen aufgerufen werden.

## Syntax

```powershell
Connect-Jira -BaseUrl <String> -Email <String> -ApiToken <Object>
    [-ProxyServer <String>] [-ProxyConfigPath <String>]
    [-ProxyUrl <String>] [-ProxyUseDefaultCredentials] [-ProxyCredential <PSCredential>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-BaseUrl` | z.B. `https://deinedomain.atlassian.net`. |
| `-Email` | Atlassian-Account-E-Mail. |
| `-ApiToken` | API-Token ([id.atlassian.com](https://id.atlassian.com/manage-profile/security/api-tokens)) als String oder SecureString. |
| `-ProxyServer` | Name eines Proxy-Profils aus der Konfigurationsdatei, z.B. `server-proxy` oder `client-proxy`. Unterstützt Tab-Completion. Siehe [Set-JiraProxyConfig](Set-JiraProxyConfig). |
| `-ProxyConfigPath` | Pfad zur Proxy-Konfigurationsdatei. Standard: `<Modulstamm>\Configurations\ProxyConfig.json`. |
| `-ProxyUrl` | Alternative zu `-ProxyServer`: Proxy-URI direkt angeben. |
| `-ProxyUseDefaultCredentials` | Nur zusammen mit `-ProxyUrl`: aktuelle Windows-Anmeldedaten verwenden. |
| `-ProxyCredential` | Nur zusammen mit `-ProxyUrl`: explizite Proxy-Anmeldedaten. |

## Beispiele

```powershell
# Einfache Verbindung
Connect-Jira -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken (Read-Host -AsSecureString)

# Mit Proxy-Profil aus der Konfigurationsdatei
Connect-Jira -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyServer "client-proxy"

# Mit direkt angegebenem Proxy
Connect-Jira -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyUrl "http://proxy.firma.ch:8080" -ProxyUseDefaultCredentials
```

## Hinweise

- Wirft einen Fehler, wenn der Verbindungstest (`GET /rest/api/3/myself`) fehlschlägt.
- Siehe auch [Disconnect-Jira](Disconnect-Jira).
