---
title: Einrichten der Shopper-Authentifizierung für Adobe Commerce Optimizer
description: Registrieren Sie Ihren OAuth 2.0-Autorisierungs-Server und -Client bei der MCP-Registry, leiten Sie die Anmeldeergebnisse an den MCP-Autorisierungs-Server weiter und lassen Sie Ihre benutzerdefinierten Tools nach der Anmeldung beim Erstkäufer am [!DNL Adobe Commerce Optimizer] fragen.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 22fcfefc59f343a04e289023495023c6b877f90f
workflow-type: tm+mt
source-wordcount: '2542'
ht-degree: 0%
---

# Einrichten der Shopper-Authentifizierung für [!DNL Adobe Commerce Optimizer]

Mit der Shopper-Authentifizierung können KI-Agenten Ihre benutzerdefinierten Tools im Namen eines angemeldeten Käufers aufrufen. Am [!DNL Adobe Commerce Optimizer] meldet sich der Erstkäufer auf **Ihrem eigenen** OAuth 2.0-Autorisierungs-Server an:

- Adobe sieht das Passwort des Kunden nie.
- Adobe ruft die Token des Käufers ab, verschlüsselt, speichert und aktualisiert sie. Agenten erhalten nie Kunden-Token. Sie erhalten nur einen Anmelde-Link.
- Ihr benutzerdefiniertes Tool empfängt das Zugriffstoken des Käufers in der Kopfzeile `X-Tool-Authorization` und validiert es wie jede andere Anfrage an Ihre APIs.

Diese Seite ist für Händler. Agent-Builder folgen [Einrichten eines KI-Agenten für die Shopper-Authentifizierung](aco-agent.md).

## Komponenten {#components}

| Komponente | In Besitz von | Rolle |
| --- | --- | --- |
| MCP-Server des Kunden | Adobe | Der Endpunkt `/mcp`, den Agenten aufrufen. Authentifiziert Agenten, ruft Ihre benutzerdefinierten Tools auf und fragt den MCP-Auth-Server nach Kunden-Token. |
| MCP-Registrierung | Adobe | Speichert Ihre OAuth 2.0-Server- und Client-Registrierung, Ihre benutzerdefinierten Tools-Runtime- und Agent-Registrierungen. Sie rufen die zugehörige GraphQL-API auf. |
| MCP-Authentifizierungsserver | Adobe | Führt den OAuth 2.0-Autorisierungs-Code-Fluss mit PKCE gegen Ihren Autorisierungs-Server aus, speichert, verschlüsselt und aktualisiert Einkäufer-Token und benachrichtigt Agenten. |
| Ihr OAuth 2.0-Autorisierungs-Server | Großhändler | Meldet den Erstkäufer an und stellt Token auf dem MCP-Auth-Server aus. |
| Ihre Umleitungsseite (`redirect_uri`) | Großhändler | Erhält den Autorisierungs-Code und den Status nach der Anmeldung, leitet sie an den MCP-Auth-Server weiter und teilt dem Käufer das Ergebnis mit. |
| KI-Agent | Agent Builder | Ruft den MCP-Server von Shopper auf, sendet den Shopper zur Anmeldung, erhält die Benachrichtigung und versucht es erneut. |

## Funktionsweise {#how-it-works}

1. Der Agent ruft eines Ihrer benutzerdefinierten Tools auf `/mcp` mit seinen Agentenberechtigungen und der Sitzungs-ID des Erstkäufers (`X-Session-Id`) auf.
1. MCP-Server ruft Ihre benutzerdefinierten Tools zur Laufzeit auf. Der Aufruf enthält kein Käufer-Token, sodass Ihre Laufzeit HTTP `401` beantwortet.
1. Der MCP-Server des Erstkäufers fragt den MCP-Auth-Server nach einem Token für diesen Mandanten, Agenten und diese Sitzung. Keine ist noch vorhanden, daher gibt das Tool `auth_required` mit einem Anmelde-Link (`authorizationUrl`) zurück.
1. Der Agent zeigt den Link zum Käufer an, der sich anmeldet und auf Ihrem Autorisierungs-Server zustimmt.
1. Ihr Autorisierungs-Server leitet den Einkäufer zu Ihrem `redirect_uri` weiter. Ihr Backend leitet die Abfragezeichenfolge unverändert an den MCP-Auth-Server-Callback weiter.
1. Der MCP-Auth-Server tauscht den Code an Ihrem Token-Endpunkt aus, speichert die Token und benachrichtigt den Webhook des Agenten (`AUTHORIZED`).
1. Der Agent führt denselben Tool-Aufruf mit demselben `X-Session-Id` erneut aus. Der MCP-Server von Shopper ruft Ihre Laufzeit erneut mit `X-Tool-Authorization: Bearer <shopper-access-token>` auf. Ihre -Laufzeitumgebung validiert das Token und gibt das Ergebnis zurück.

Bei späteren Aufrufen mit derselben Sitzungs-ID wird das Token wiederverwendet. Wenn Ihr Server Aktualisierungstoken ausgibt, aktualisiert der MCP-Auth-Server das Zugriffstoken automatisch, sodass sich der Käufer nicht erneut anmelden muss.

>[!NOTE]
>
>Shopper-Token sind an einen Mandanten, einen Agenten und eine Shopper-Sitzung gebunden.

## Bevor Sie beginnen {#before-you-begin}

- Ihre [!DNL Adobe Commerce Optimizer]-Instanz wurde in den MCP-Server des Erstkäufers integriert. Siehe [Frühzeitiger Zugriff](../early-access.md).
- Sie verfügen über einen OAuth 2.0-Autorisierungs-Server für Ihre Kunden, der die Gewährung des Autorisierungs-Codes mit PKCE (`S256`) und vertraulichen Clients (HTTP-Standard-Client-Authentifizierung) unterstützt.
- Sie haben eine öffentliche HTTPS-Website, auf der Sie die Umleitungsseite hosten können.
- Sie haben Ihre benutzerdefinierten Tools zur Laufzeit bereitgestellt. Siehe [Erstellen eines Servers für benutzerdefinierte Tools](../custom-tools/create-server.md).
- Sie verfügen über die von Adobe bereitgestellten OAuth-Server-zu-Server-Anmeldeinformationen, um ein IMS-Service-Token zu erhalten. Sie senden dieses Token an die MCP-Registrierung und an den MCP-Auth-Server-Callback.

### Erforderliche Informationen {#required-information}

| Informationen | Beschreibung | Beispiel |
| --- | --- | --- |
| Mandanten-ID | Die Instanz-ID Ihrer [!DNL Adobe Commerce Optimizer]-Instanz, die Agenten in `X-Environment-Id` senden. Verwenden Sie bei jeder Registrierung denselben Wert. | `89136eae-ac79-40d7-984c-39baa7dd4e9f` |
| Ansichts-ID | Ihre [!DNL Adobe Commerce Optimizer]-Ansichtskennung (`X-View-Id`). | `<your-view-id>` |
| Storefront-URL | Öffentliche HTTPS-URL der Storefront (`websiteUrl`). | `https://www.example.com` |
| Autorisierungsendpunkt | HTTPS-URL, an der sich Käufer anmelden. | `https://login.example.com/oauth2/authorize` |
| Token-Endpunkt | HTTPS-URL, die Token ausgibt, erreichbar über das Internet. | `https://login.example.com/oauth2/token` |
| Client-ID und Client-Geheimnis | Ein vertraulicher Client, den Sie auf Ihrem Autorisierungs-Server für den MCP-Server des Kunden erstellen. | `smcp-client` |
| Umleitungs-URI | Die Seite auf Ihrer Site, die den Einkäufer nach der Anmeldung erhält. Siehe [Schritt 6](#redirect-page). | `https://www.example.com/oauth/smcp-callback` |
| Bereiche (optional) | OAuth 2.0-Bereiche, die Ihre benutzerdefinierten Tools benötigen. | `openid orders:read` |
| Runtime-URL | Der MCP-Endpunkt Ihrer benutzerdefinierten Tools-Laufzeit auf [!DNL Adobe I/O Runtime]. Siehe [Schritt 2](#custom-tools). | `https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>` |
| IMS-Dienstanmeldeinformationen | OAuth-Server-zu-Server-Anmeldeinformationen zum Aufrufen der MCP-Registrierung und des MCP-Auth-Server-Callbacks. | Bildmaterial von Adobe |

### Endpunkte nach Umgebung {#endpoints}

| Service | Produktion | Sandbox |
| --- | --- | --- |
| MCP-Server (Agenten) | `https://commerce-storefront.adobe.io/mcp` | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| MCP Registry GraphQL API | EU: `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql`<br>N.V.: `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP-Authentifizierungsserver-Callback | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

>[!TIP]
>
>Beginnen Sie in der Sandbox-Umgebung. Die Registrierungen erfolgen pro Umgebung. Wiederholen Sie sie in der Produktion, wenn Sie bereit sind, live zu gehen.

## Schritt 1: Abrufen eines IMS-Service-Tokens {#ims-token}

Fordern Sie ein Token mit den OAuth-Server-zu-Server-Anmeldeinformationen an, die Adobe in der [!DNL Adobe Developer Console] bereitstellt:

```bash
curl -X POST 'https://ims-na1.adobelogin.com/ims/token/v3' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=<your-client-id>' \
  --data-urlencode 'client_secret=<your-client-secret>' \
  --data-urlencode 'scope=<your-adobe-scopes>'
```

Senden Sie jede MCP Registry-Anfrage als GraphQL `POST` an die Registrierung Ihrer Umgebung mit dem Token in der Kopfzeile `Authorization: Bearer`. Um Ihren Zugriff zu überprüfen, führen Sie Folgendes aus:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "query { getOAuth2ServerTenant(tenantId: \"<tenant-id>\") { tenantId } }"}'
```

Die Antwort gibt `null` zurück, bis Sie Ihren Autorisierungsserver in [Schritt 3](#register-server) registrieren. Übergeben Sie geheime Daten als GraphQL-Variablen und nicht inline.

## Schritt 2: Benutzerdefinierte Tools registrieren {#custom-tools}

Nur benutzerdefinierte Tools können Kunden um die Anmeldung bei [!DNL Adobe Commerce Optimizer] bitten. Registrieren Sie zunächst den MCP-Endpunkt Ihrer benutzerdefinierten Tools-Laufzeit:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: CustomToolsInput!) { onboardCustomTools(input: $input) { success error } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "runtimeUrl": "https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>",
        "createdBy": "<your-name>"
      }
    }
  }'
```

Die Registrierung verwendet genau die angegebene URL und hängt `/mcp` nicht an. Nachdem Sie Tooländerungen bereitgestellt haben, rufen Sie `refreshCustomTools(tenantId: "<tenant-id>")` auf.

<!-- TBD (SME): Link the ACO custom tools setup guide when it is published. -->

## Schritt 3: Vorbereiten des OAuth 2.0-Autorisierungs-Servers {#prepare-server}

Erstellen Sie einen **vertraulichen Client** für den MCP-Server des Erstkäufers auf Ihrem Autorisierungs-Server und überprüfen Sie die folgenden Anforderungen:

| Anforderung | Details |
| --- | --- |
| Autorisierungsendpunkt | Absolute `https://`-URL, die `response_type=code` mit PKCE `S256` unterstützt. Sie darf noch keinen Parameter enthalten, den der MCP-Auth-Server hinzufügt (`response_type`, `client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method`, `scope`), und darf kein Fragment (`#`) enthalten. |
| Umleitungs-URI | Ihre Umleitungsseite ([Schritt 6](#redirect-page)), genau so, wie Sie sie in [Schritt 5](#register-client) registrieren. |
| Token-Endpunkt | Absolute `https://`-URL auf einem öffentlichen Host. Hosts, die private, Loopback-, Link-lokale oder andere reservierte Adressen enthalten, werden abgelehnt. Akzeptiert die HTTP-Standard-Client-Authentifizierung (`client_secret_basic`) mit einem Formularhauptteil für `grant_type=authorization_code` (mit `code`, `redirect_uri` und `code_verifier`) und `grant_type=refresh_token`. Antworten innerhalb von 5 Sekunden. |
| Token-Antwort | Enthält ein nicht leeres `access_token` und `token_type` `Bearer`. `expires_in` muss länger als 5 Minuten sein, da Token 5 Minuten vor ihrem Ablauf aktualisiert werden. Ohne `expires_in` werden 30 Minuten angenommen. `refresh_token` ist optional, wird aber empfohlen: Ohne diese Option meldet sich der Erstkäufer erneut an, wenn das Zugriffs-Token abläuft. `scope` ist optional und muss, falls vorhanden, eine durch Leerzeichen getrennte Zeichenfolge sein. Gewährte Bereiche werden daraus oder aber aus dem `scope`-Anspruch des Zugriffstokens (JWT) gelesen. Wenn Ihr Server weniger Bereiche als angefordert gewährt, ist die Anmeldung dennoch nur mit den gewährten Bereichen erfolgreich. |
| Bereiche (optional) | Veröffentlichungsautorisierungs-Server-Metadaten (RFC 8414) unter `https://<storefront-host>/.well-known/oauth-authorization-server` mit `scopes_supported`. Die Registrierung liest es, wenn Sie Bereiche registrieren ([Schritt 5](#register-client)). Wenn Ihr Autorisierungs-Server auf einer anderen Domain als der Storefront ausgeführt wird, leiten Sie `/.well-known/oauth-authorization-server` von Ihrem Storefront-CDN an Ihren Autorisierungs-Server weiter. |

## Schritt 4: Registrieren Ihres OAuth 2.0-Autorisierungs-Servers {#register-server}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ServerTenantInput!) { registerOAuth2ServerTenant(input: $input) { tenantId authorizationEndpoint tokenEndpoint createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "authorizationEndpoint": "https://login.example.com/oauth2/authorize",
        "tokenEndpoint": "https://login.example.com/oauth2/token",
        "type": "ACO",
        "storefronts": [
          {
            "viewId": "<view-id>",
            "locale": "en_US",
            "websiteUrl": "https://www.example.com",
            "privacyPolicyUrl": "https://www.example.com/privacy",
            "termsOfServiceUrl": "https://www.example.com/terms"
          }
        ]
      }
    }
  }'
```

| Feld | Erforderlich | Notizen |
| --- | --- | --- |
| `tenantId` | Ja | Ihre Mandanten-ID (`X-Environment-Id`). |
| `authorizationEndpoint` | Ja | Absolute `https://`-URL. Siehe [Schritt 3](#prepare-server). |
| `tokenEndpoint` | Ja | Absolute `https://`-URL auf einem öffentlichen Host. Siehe [Schritt 3](#prepare-server). |
| `type` | mit `storefronts` | `ACO` |
| `storefronts` | Wenn Sie Bereiche verwenden | Ein Eintrag pro [!DNL Adobe Commerce Optimizer] Ansicht. Jeder Eintrag benötigt `viewId`. Alle URLs sind absolute `https://` URLs. Die erste Storefront mit einem `websiteUrl` wird zum Lesen der Metadatenbereiche verwendet. |
| `customerAccountType` | Nein | `GLOBAL` oder `WEBSITE`: Wie Kundenkonten freigegeben werden. |

>[!CAUTION]
>
>Durch die erneute Registrierung für denselben Mandanten werden alle Felder außer `createdAt` ersetzt. Felder, die Sie auslassen, werden gelöscht. Senden Sie daher immer die vollständige Registrierung.

## Schritt 5: Registrieren des OAuth 2.0-Clients {#register-client}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ClientTenantInput!) { registerOAuth2ClientTenant(input: $input) { tenantId redirectUri clientId scopes secretRotatedAt previousSecretExpiresAt createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "redirectUri": "<redirect-uri>",
        "clientId": "<client-id>",
        "clientSecret": "<client-secret>"
      }
    }
  }'
```

- `redirectUri` ist **Ihre** Umleitungsseite ([Schritt 6](#redirect-page)), keine Adobe-URL. Sie muss mit dem Umleitungs-URI übereinstimmen, der für den Client auf Ihrem Autorisierungsserver konfiguriert ist.
- Das Client-Geheimnis wird vor dem Speichern verschlüsselt und niemals zurückgegeben oder protokolliert.
- `scopes` ist optional. Jeder Bereich umfasst 1-256 druckbare ASCII-Zeichen, mit Ausnahme von Leerzeichen, `"` und `\`. Sie können maximal 50 verschiedene Bereiche registrieren. Duplikate werden entfernt, und bei Bereichen wird zwischen Groß- und Kleinschreibung unterschieden. Registrieren Sie den Server zuerst ([Schritt 4](#register-server)) bei einer Storefront `websiteUrl`: Jeder Bereich muss in `scopes_supported` von `https://<websiteUrl-host>/.well-known/oauth-authorization-server` aufgelistet sein, was mit einer Zeitüberschreitung von 5 Sekunden und ohne die folgenden Umleitungen gelesen wird.
- Bereiche sind pro Client-ID festgelegt. Um sie zu ändern, erstellen Sie einen neuen Client auf Ihrem Autorisierungs-Server und registrieren Sie dessen Client-ID und Geheimnis.

### Registrierungsfehler {#registry-errors}

| Code | Bedeutung | Vorgehensweise |
| --- | --- | --- |
| `BAD_REQUEST` | Ein Feld fehlt oder ist ungültig, z. B. keine `https`-URL, kein ungültiger Bereich oder kein nicht unterstützter Bereich. Die Nachricht benennt das Feld, nie die geheimen Daten. | Korrigieren Sie das Feld und senden Sie die Anfrage erneut. Es wurde nichts gespeichert. |
| `INTERNAL_ERROR` | `Secret encryption is temporarily unavailable, try again later` oder einen anderen Server-Fehler. | Später erneut versuchen. Es ist sicher, es erneut zu versuchen. |

## Schritt 6: Umleitungsseite hosten {#redirect-page}

Nach der Anmeldung leitet Ihr Autorisierungs-Server den Browser des Käufers mit `code` und `state` oder mit `error` und `state` zu Ihrem `redirect_uri` weiter. Auf dem Server **&#x200B;**&#x200B;muss die Seite:

1. Leiten Sie die Abfragezeichenfolge **unverändert** an den MCP-Auth-Server-Callback `GET https://<mcp-auth-server-host>/oauth2/callback?<original-query-string>` mit `Authorization: Bearer <ims-service-token>` weiter.
1. leitet den Browser (`302`) zu einer Ergebnisseite um, deren URL **nein** `code` oder `state` aufweist, und zeigt eine Nachricht basierend auf dem Ergebnis an. Siehe [Nachrichten für den Erstkäufer](#shopper-messages). Wenn der Käufer die Ergebnisseite aktualisiert, wird der Rückruf nicht erneut gesendet.

Beispiel-Weiterleitungs-Handler (Node.js und Express):

```javascript
// Your redirect_uri, for example https://www.example.com/oauth/smcp-callback
app.get("/oauth/smcp-callback", async (req, res) => {
  const queryStart = req.originalUrl.indexOf("?");
  const query = queryStart >= 0 ? req.originalUrl.slice(queryStart) : "";
  const response = await fetch(`https://<mcp-auth-server-host>/oauth2/callback${query}`, {
    headers: { Authorization: `Bearer ${await getImsServiceToken()}` },
  });
  const result = await response.json();
  const outcome =
    result.status === "AUTHORIZED" ? "signed-in"
    : result.status === "DENIED" ? "declined"
    : result.error === "invalid_state" ? "expired"
    : "failed";
  // The result page URL carries no code or state, so a refresh does not repeat the callback.
  res.redirect(302, `/oauth/smcp-result?outcome=${outcome}`);
});
```

### Callback-Antworten {#callback-responses}

| Situation | HTTP | Antwort | Was es bedeutet |
| --- | --- | --- | --- |
| Angemeldet | `200` | `{"status":"AUTHORIZED"}` | Token werden gespeichert und der Agent wird benachrichtigt. |
| Der Einkäufer oder Ihr Autorisierungsserver hat die Anforderung abgelehnt | `200` | `{"status":"DENIED","error":"access_denied"}` (Beispiel) | Es wird nichts gespeichert und der Agent wird benachrichtigt. `error` ist der von Ihrem Server zurückgegebene OAuth 2.0-Fehler-Code. Er wird weggelassen, wenn es sich bei dem Code nicht um einen standardmäßigen OAuth 2.0-Fehler handelt. |
| Ihr Server gewährt weniger Bereiche als angefordert | `200` | `{"status":"AUTHORIZED"}` | Token werden nur in den zugewiesenen Bereichen gespeichert und der Agent wird benachrichtigt. Das benutzerdefinierte Tool verarbeitet Aufrufe, für die ein fehlender Bereich erforderlich ist ([Schritt 7](#custom-tool-responses)). Überprüfen Sie die Bereiche, die Ihr Server diesem Client gewährt. |
| Fehlend, wiederholt oder zusätzlich `code` oder `error` | `400` | `invalid_request` | Leiten Sie die ursprüngliche Abfragezeichenfolge unverändert weiter. |
| Unbekannter, abgelaufener oder verwendeter Status | `400` | `invalid_state` | Anmelde-Links sind 10 Minuten lang gültig und können einmal verwendet werden. Starten Sie eine neue Anmeldung. |
| Ihr Token-Endpunkt hat den Code abgelehnt | `400` | `invalid_grant` | Starten Sie eine neue Anmeldung. |
| Client falsch konfiguriert | `502` | `server_error` | Korrigieren Sie Ihre Registrierung oder Ihren Autorisierungs-Server und starten Sie eine neue Anmeldung. Siehe [Fehlerbehebung](#troubleshooting). |
| Abhängigkeit nicht verfügbar | `503` | `temporarily_unavailable` | Starten Sie eine neue Anmeldung. Wenn der erneute Versuch `invalid_state` zurückgibt, wurde der Versuch bereits unternommen. |

Fehlerantworten (`4xx` und `5xx`) sind JSON, `{"error": "<code>", "error_description": "..."}`. Die Tabelle zeigt den Code `error`.

### Nachrichten für den Erstkäufer {#shopper-messages}

Dem Käufer für jedes Ergebnis eine Nachricht anzeigen:

| Ergebnis | Callback-Antwort | Empfohlene Nachricht |
| --- | --- | --- |
| Angemeldet | `"status": "AUTHORIZED"` | Sie sind angemeldet. Man kann zum Gespräch zurückkehren. |
| abgelehnt | `"status": "DENIED"` | Zugriff wurde abgelehnt. Sie können es aus der Unterhaltung erneut versuchen. |
| Link abgelaufen oder bereits verwendet | `"error": "invalid_state"` | Dieser Link ist abgelaufen oder wurde bereits verwendet. Fordern Sie eine neue aus der Konversation an. |
| Jeder andere Fehler oder keine Antwort | Anderer Fehler oder eine Zeitüberschreitung | Wir konnten die Anmeldung nicht abschließen. Versuchen Sie es noch einmal mit der Unterhaltung. |

## Schritt 7: Bitten Sie Ihre benutzerdefinierten Tools um die Anmeldung beim Erstkäufer {#custom-tool-responses}

Beantworten Sie jede Anfrage des MCP-Servers des Käufers wie folgt:

| Anfrage | Reagieren mit |
| --- | --- |
| `initialize`, `tools/list` | Eine normale Reaktion. Antworten Sie `401` hier niemals für einen fehlenden Käufer: Ein `401` auf `initialize` bedeutet, dass die Service-Anmeldeinformationen des MCP-Servers des Käufers abgelehnt wurden. |
| `tools/call` für ein Tool, für das ein Käufer ohne `X-Tool-Authorization` oder mit einem ungültigen oder abgelaufenen Token erforderlich ist | HTTP-Status `401`. Der MCP-Server des Erstkäufers startet dann die Anmeldung des Erstkäufers. |
| `tools/call` mit `X-Tool-Authorization: Bearer <shopper-access-token>` | Validieren Sie das Token anhand Ihres Autorisierungs-Servers (Signatur oder Selbstprüfung, Ablauf, Zielgruppe und Bereiche), identifizieren Sie den Käufer daraus und geben Sie das Ergebnis zurück. |
| `tools/call` mit einem gültigen Token, das über keinen vom Tool benötigten Bereich verfügt | Ein normales Tool-Ergebnis, das die fehlende Berechtigung erklärt. Antworten Sie nicht auf `401`, da durch die erneute Anmeldung die gleichen Bereiche gewährt werden. |
| `tools/call` für ein Tool, für das kein Käufer erforderlich ist | Ein normales Ergebnis. |

>[!IMPORTANT]
>
>Identifizieren Sie den Erstkäufer nur über das validierte Token, nie über Tool-Argumente. Wenn Ihre Laufzeit immer noch `401` auf den erneuten Versuch mit einem Token antwortet, erhält der Agent `auth_unavailable`, keinen neuen Anmelde-Link.

## Schritt 8: Überprüfen Sie die Einrichtung {#verify}

1. Fragen Sie Ihre Server-Registrierung ab und überprüfen Sie die Endpunkte und Storefronts:

   ```bash
   curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
     -H 'Content-Type: application/json' \
     -H 'Authorization: Bearer <ims-service-token>' \
     -d '{
       "query": "query($tenantId: String!) { getOAuth2ServerTenant(tenantId: $tenantId) { tenantId authorizationEndpoint tokenEndpoint type storefronts { viewId websiteUrl } } }",
       "variables": { "tenantId": "<tenant-id>" }
     }'
   ```

1. Wenn Sie Bereiche verwenden, überprüfen Sie, ob `https://<storefront-host>/.well-known/oauth-authorization-server` sie auflistet.

1. Führen Sie mit dem Agent Builder den End-to-End-Test in der Sandbox aus:

   1. Rufen Sie ein benutzerdefiniertes Tool mit einem neuen `X-Session-Id` auf, für das ein Käufer erforderlich ist. Erwarten Sie `auth_required`.
   1. Öffnen Sie `authorizationUrl` in einem Browser und melden Sie sich bei einem Testkäufer an.
   1. Vergewissern Sie sich, dass auf Ihrer Umleitungsseite die Erfolgsmeldung angezeigt wird und dass der Callback `AUTHORIZED` zurückgegeben hat.
   1. Vergewissern Sie sich, dass der Webhook des Agenten `{"status": "AUTHORIZED"}` mit demselben `state` erhält.
   1. Wiederholen Sie den Tool-Aufruf mit demselben `X-Session-Id`. Erwarten Sie die Daten des Kunden.
   1. Rufen Sie das Tool später erneut mit derselben `X-Session-Id` auf. Es ist keine neue Anmeldung erforderlich.

   Ihre Laufzeit erhält `X-Tool-Authorization` nur bei der Wiederholung, und der Agent sieht nie ein Shopper-Token.

## Registrierung verwalten {#maintain}

| Aufgabe | Wie |
| --- | --- |
| Rotieren des Client-Geheimnisses (einmal jährlich empfohlen) | &#x200B;1. Fügen Sie dem Client auf Ihrem Autorisierungsserver ein neues Geheimnis hinzu und behalten Sie das alte.<br>2. Rufen Sie `rotateOAuth2ClientSecret` auf, wie nach dieser Tabelle gezeigt. Die vorherigen geheimen Daten werden weiterhin 7 Tage lang als Fallback verwendet.<br>3. Entfernen Sie das alte Geheimnis innerhalb dieser 7 Tage von Ihrem Autorisierungs-Server. |
| Bereiche ändern | Erstellen Sie einen neuen Client auf Ihrem Autorisierungsserver und registrieren Sie dessen Client-ID und Geheimnis ([Schritt 5](#register-client)). An den alten Client ausgestellte Token funktionieren bis zu ihrem Ablauf. |
| Aktualisieren von Endpunkten oder Storefronts | Registrieren Sie sich erneut mit der vollständigen Eingabe ([Schritt 4](#register-server)). |
| Authentifizierung beim Erstkäufer entfernen | Rufen Sie die Löschmutationen auf, wie nach dieser Tabelle gezeigt. |

Rotieren des Client-Geheimnisses:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($secret: String!) { rotateOAuth2ClientSecret(input: { tenantId: \"<tenant-id>\", clientSecret: $secret }) { tenantId clientId secretRotatedAt previousSecretExpiresAt } }",
    "variables": { "secret": "<new-client-secret>" }
  }'
```

Entfernen Sie die Kundenauthentifizierung und die Registrierung mit den benutzerdefinierten Tools:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteOAuth2ClientTenant(tenantId: \"<tenant-id>\") deleteOAuth2ServerTenant(tenantId: \"<tenant-id>\") deleteCustomTools(tenantId: \"<tenant-id>\") { success error } }"}'
```

## Beschränkungen und Zeitüberschreitungen {#limits}

| Element | Wert |
| --- | --- |
| Anmelde-Link (`state`) | Gültig für 10 Minuten. Kann einmal verwendet werden. |
| Aktualisierung des Zugriffstokens | 5 Minuten vor Ablauf. 30 Minuten werden ohne `expires_in` angenommen. |
| Aufbewahrung von Aktualisierungstoken | 365 Tage nach der letzten Lagerung. |
| Token-Endpunkt | 5 Sekunden pro Anfrage. Muss sich auf einem öffentlichen Host befinden. |
| Client-Geheimnis nach der Rotation | Das vorherige Geheimnis wird als Ausweichlösung 7 Tage lang aufbewahrt. |
| Bereiche | Maximal 50 verschiedene Bereiche, jeweils 1-256 Zeichen. |
| Erkennung benutzerdefinierter Tools | 15 Sekunden, 4 MB pro Antwort, insgesamt 8 MB und 1000 Tools. |

## Fehlerbehebung {#troubleshooting}

| Problem | Lösung |
| --- | --- |
| Die Registrierung von Bereichen schlägt mit `BAD_REQUEST` fehl. | Registrieren Sie zuerst den Server mit einer Storefront, die über eine `websiteUrl` verfügt. `https://<websiteUrl-host>/.well-known/oauth-authorization-server` muss innerhalb von 5 Sekunden ohne Umleitungen antworten und alle Bereiche in `scopes_supported` auflisten. Die Registrierung derselben Client-ID mit unterschiedlichen Bereichen wird abgelehnt. Verwenden Sie einen neuen Client. |
| Der Callback gibt `502` `server_error` zurück. | Die Client-Registrierung oder der Autorisierungsserver ist falsch konfiguriert. Vergewissern Sie sich, dass die Client-ID und das Geheimnis mit Ihrem Autorisierungs-Server übereinstimmen und dass der Token-Endpunkt öffentlich ist und mit `access_token`, `token_type` `Bearer` und einer `expires_in` von mehr als 5 Minuten antwortet. |
| Der Agent erhält `auth_unavailable` anstelle eines Anmelde-Links. | Überprüfen Sie, ob sowohl der Autorisierungsserver ([Schritt 4](#register-server)) als auch der Client ([Schritt 5](#register-client)) für diesen Mandanten registriert sind und ob der Autorisierungsendpunkt kein Fragment (`#`) hat und noch keine OAuth 2.0-Parameter wie `client_id` oder `scope` enthält. Vergewissern Sie sich auch, dass Ihre Laufzeit das Shopper-Token bei der Wiederholung akzeptiert. |
| Der Callback gibt `invalid_state` zurück. | Der Link ist abgelaufen (10 Minuten), wurde bereits verwendet oder die Anfrage wurde zweimal weitergeleitet. Der Agent soll das Tool erneut aufrufen, um einen neuen Link zu erhalten. |

### FAQs {#faq}

**Sehen Kundendienstmitarbeiter jemals das Passwort oder die Token des Käufers?**

Anzahl Der Käufer meldet sich auf Ihrem Autorisierungs-Server an. Adobe speichert die Token verschlüsselt und sendet sie nur an Ihre benutzerdefinierten Tools.

**Welche Tools fragen nach der Anmeldung beim Einkäufer?**

Nur benutzerdefinierte Tools, die HTTP `401` auf `tools/call` beantworten. Siehe [Schritt 7](#custom-tool-responses).

**Muss ich Token aktualisieren?**

Nein, aber ohne sie meldet sich der Käufer jedes Mal wieder an, wenn das Zugriffstoken abläuft.

**Kann sich mein Token-Endpunkt in einem privaten Netzwerk befinden?**

Anzahl Sie darf nur zu öffentlichen Adressen aufgelöst werden, `https://` verwenden und vom Internet aus erreichbar sein.

## Nächster Schritt {#next-step}

Geben Sie Ihre Mandanten-ID, Ansicht-ID und den MCP-Server-Endpunkt für Erstkäufer für die Agentenersteller frei, die [einem KI-Agenten für die Kundenauthentifizierung folgen](aco-agent.md).
