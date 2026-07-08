# Connect-Jira

Stellt eine Verbindung zu Jira Cloud her. Unterstützt API-Token (Basic Auth), OAuth2 Bearer Token und OAuth2 Service Accounts (Client Credentials). Muss vor allen anderen Befehlen aufgerufen werden.

## Syntax

```powershell
# API-Token (Basic Auth)
Connect-Jira -BaseUrl <String> -Email <String> -ApiToken <Object>
    [-ProxyServer <String>] [-ProxyConfigPath <String>]
    [-ProxyUrl <String>] [-ProxyUseDefaultCredentials] [-ProxyCredential <PSCredential>]

# OAuth2 Bearer Token (bereits vorhandener Access Token, z.B. aus 3LO-Flow)
Connect-Jira -BaseUrl <String> -AccessToken <Object>
    [-ProxyServer <String>] [-ProxyConfigPath <String>]
    [-ProxyUrl <String>] [-ProxyUseDefaultCredentials] [-ProxyCredential <PSCredential>]

# OAuth2 Service Account (Client Credentials, 2LO)
Connect-Jira -BaseUrl <String> -ClientId <String> -ClientSecret <Object>
    [-ProxyServer <String>] [-ProxyConfigPath <String>]
    [-ProxyUrl <String>] [-ProxyUseDefaultCredentials] [-ProxyCredential <PSCredential>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-BaseUrl` | z.B. `https://deinedomain.atlassian.net`. Ein angehängtes `/jira` (wie es z.B. in der Adresszeile des Jira-Cloud-Webinterfaces erscheint) wird automatisch entfernt. |
| `-Email` | Atlassian-Account-E-Mail. Nur bei Basic Auth. |
| `-ApiToken` | API-Token ([id.atlassian.com](https://id.atlassian.com/manage-profile/security/api-tokens)) als String oder SecureString. Nur bei Basic Auth. |
| `-AccessToken` | OAuth2 Bearer Access Token als String, SecureString oder PSCredential (Token im Password-Feld). Alternativ zu `-Email`/`-ApiToken`. |
| `-ClientId` | Client ID eines OAuth 2.0 Service-Account-Credentials (Atlassian Administration → Directory → Service accounts). |
| `-ClientSecret` | Client Secret des Service-Account-Credentials, als String, SecureString oder PSCredential (Secret im Password-Feld). |
| `-ProxyServer` | Name eines Proxy-Profils aus der Konfigurationsdatei, z.B. `server-proxy` oder `client-proxy`. Unterstützt Tab-Completion. Siehe [Set-JiraProxyConfig](Set-JiraProxyConfig). |
| `-ProxyConfigPath` | Pfad zur Proxy-Konfigurationsdatei. Standard: `<Modulstamm>\Configurations\ProxyConfig.json`. |
| `-ProxyUrl` | Alternative zu `-ProxyServer`: Proxy-URI direkt angeben. |
| `-ProxyUseDefaultCredentials` | Nur zusammen mit `-ProxyUrl`: aktuelle Windows-Anmeldedaten verwenden. |
| `-ProxyCredential` | Nur zusammen mit `-ProxyUrl`: explizite Proxy-Anmeldedaten. |

## Beispiele

```powershell
# Einfache Verbindung mit API-Token
Connect-Jira -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken (Read-Host -AsSecureString)

# OAuth2 Bearer Token
Connect-Jira -BaseUrl "https://meinefirma.atlassian.net" -AccessToken $BearerToken

# OAuth2 Service Account (Client Credentials)
Connect-Jira -BaseUrl "https://meinefirma.atlassian.net" -ClientId $ClientId -ClientSecret (Read-Host -AsSecureString)

# Mit Proxy-Profil aus der Konfigurationsdatei
Connect-Jira -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyServer "client-proxy"

# Mit direkt angegebenem Proxy
Connect-Jira -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyUrl "http://proxy.firma.ch:8080" -ProxyUseDefaultCredentials
```

## Hinweise

- Wirft einen Fehler, wenn der Verbindungstest (`GET /rest/api/3/myself`) fehlschlägt.
- Für den OAuth2-3LO-Flow (Bezug eines Access Tokens via Authorization Code Grant, für `-AccessToken`) sind folgende Schritte nötig:
  1. Atlassian OAuth 2.0 App unter [developer.atlassian.com](https://developer.atlassian.com/console/myapps/) erstellen
  2. Callback-URL konfigurieren und benötigte Jira-Scopes aktivieren (z.B. `read:jira-user`, `read:jira-work`, `write:jira-work`)
  3. Access Token via Authorization Code / PKCE-Flow beziehen
  4. Token als `-AccessToken` übergeben
- Für **OAuth2 Service Accounts** (`-ClientId`/`-ClientSecret`, kein Browser-Login nötig):
  1. Credential unter **Atlassian Administration → Directory → Service accounts → Create credentials** erstellen (nicht über developer.atlassian.com)
  2. Benötigte Scopes dabei direkt auswählen, u.a. `read:jira-user`/`read:me:jira` (Pflicht für den Verbindungstest gegen `/rest/api/3/myself`), plus je nach Bedarf `read:jira-work`, `write:jira-work`
  3. Der Service Account benötigt zusätzlich Produktzugriff auf Jira auf der jeweiligen Site (wie ein normaler Nutzer)
  4. Token wird intern per `client_credentials`-Grant gegen `https://auth.atlassian.com/oauth/token` geholt und ist 60 Minuten gültig. Es wird **automatisch erneuert**, sobald es abläuft — transparent vor dem nächsten API-Call, ohne erneuten `Connect-Jira`-Aufruf.
- **Wichtig:** OAuth2-Bearer-Tokens (sowohl `-AccessToken` als auch `-ClientId`/`-ClientSecret`) werden nicht gegen die Tenant-Domain selbst validiert. Das Modul ermittelt intern die Cloud-ID über den unauthentifizierten Endpoint `<BaseUrl>/_edge/tenant_info` und leitet alle API-Aufrufe über `https://api.atlassian.com/ex/jira/{cloudId}/...` statt direkt über `<BaseUrl>`. Bei Basic Auth (API-Token) läuft alles weiterhin direkt über die Tenant-Domain.
- **Troubleshooting `404 Not Found` bei Schreibzugriffen**: Funktioniert ein Lese-Call (z.B. `Get-JiraIssue`), scheitert aber `Update-`/`Remove-JiraIssue` mit `404`, liegt das meist an fehlenden Projekt-/Issue-Berechtigungen für den Service Account — unabhängig vom OAuth-Scope.
- Gibt ein Objekt mit `BaseUrl`, `AuthMethod` (`BasicAuth`, `OAuth2` oder `ServiceAccount`), `Email`, `ClientId`, `TokenExpiresAt` und `ProxyUrl` zurück.
- Siehe auch [Disconnect-Jira](Disconnect-Jira).
