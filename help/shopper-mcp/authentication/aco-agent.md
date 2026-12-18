---
title: Einrichten eines KI-Agenten für die Shopper-Authentifizierung auf Adobe Commerce Optimizer
description: Integrieren Sie Ihren KI-Agenten mit der MCP-Registrierung, senden Sie Agentenanmeldeinformationen und eine Einkaufssession an den MCP-Server von Shopper, bearbeiten Sie Anmeldeanfragen, empfangen Sie Webhook-Benachrichtigungen und wiederholen Sie Tool-Aufrufe für [!DNL Adobe Commerce Optimizer] Händler.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 0%
---

# Einrichten eines KI-Agenten für die Kundenauthentifizierung

Verwenden Sie dieses Handbuch, um die Anmeldung eines Erstkäufers zu einem KI-Agenten hinzuzufügen, der den MCP-Server des Erstkäufers für einen [!DNL Adobe Commerce Optimizer]-Händler aufruft. Sie erfahren, wie Sie den Agenten integrieren und seine Anmeldeinformationen sowie eine Sitzungs-ID für den Erstkäufer in Anfragen aufnehmen. In diesem Handbuch wird auch beschrieben, wie Sie Anmeldeanfragen, Benachrichtigungen und Wiederholungsanrufe verarbeiten

Informationen zur Funktionsweise des Flusses und den Einstellungen des Händlers finden Sie unter [Funktionsweise](aco-merchant.md#how-it-works).

## Bevor Sie beginnen {#before-you-begin}

- Sie verfügen über die von Adobe bereitgestellten OAuth-Server-zu-Server-Anmeldeinformationen, um ein IMS-Service-Token für die MCP Registry-API zu erhalten. Siehe [Abrufen eines IMS-Service-Tokens](aco-merchant.md#ims-token).
- Sie verfügen über einen öffentlichen HTTPS-Endpunkt, der Webhook-Benachrichtigungen empfangen kann.
- Sie haben einen Ort, an dem Sie geheime Daten speichern können (den Agenten-API-Schlüssel), z. B. einen Geheim-Manager.
- Vom Händler erhalten Sie die Mandanten-ID (`X-Environment-Id`) und die Ansicht-ID (`X-View-Id`).

Die URLs für den MCP-Server und die MCP-Registry finden Sie unter [Endpunkte abrufen](../connect.md#get-endpoint) und [Endpunkte nach Region und Umgebung abrufen](../connect.md#endpoints).

## Schritt 1: Registrieren des Agenten {#register-agent}

Rufen Sie `onboardAgent` in der MCP Registry mit Ihrer Webhook-URL auf:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { onboardAgent(input: { webhookUrl: \"https://agent.example.com/smcp/webhook\" }) { agentId apiKey } }"}'
```

- `webhookUrl` ist eine absolute `https://`-URL auf einem öffentlichen Host mit höchstens 2048 Zeichen. Siehe [Schritt 4](#webhook).
- Die Antwort enthält Ihre `agentId` und `apiKey` (64 Kleinbuchstaben). Senden Sie den Schlüssel immer genau wie zurückgegeben.
- Eine Agentenregistrierung ist nicht an einen Händler gebunden. Für jeden [!DNL Adobe Commerce Optimizer]-Mandanten dieselben Anmeldeinformationen verwenden.

>[!WARNING]
>
>Der API-Schlüssel wird nur einmal angezeigt. Speichern Sie sie in einem Geheimnis-Manager. Nie in die Quell-Code-Verwaltung, URLs oder Protokolle einfügen.

## Schritt 2: Agent-Anmeldeinformationen und eine Shopper-Sitzung senden {#headers}

Senden Sie diese Header bei jedem Aufruf an den MCP Server des Erstkäufers:

| Kopfzeile | Erforderlich | Wert |
| --- | --- | --- |
| `X-Agent-ID` | Immer | Ihre `agentId`. |
| `X-Agent-Key` | Immer | Ihre `apiKey`, genau wie bei der Registrierung zurückgegeben. |
| `X-Environment-Id` | Immer | Die Mandanten-ID des Händlers. |
| `X-View-Id` | Immer | Die Ansicht-ID [!DNL Adobe Commerce Optimizer] des Händlers. Erforderlich, um den Aufruf als [!DNL Adobe Commerce Optimizer] weiterzuleiten. |
| `X-Session-Id` | Wenn ein Tool einen Einkäufer benötigt | Ihre ID für die Unterhaltung des Käufers: mindestens 32 Zeichen von `A-Z`, `a-z`, `0-9`, `.`, `_` und `-`. Schick es bei jedem Anruf der Unterhaltung. |
| `X-Mcp-Registry` | Immer | `true`. Der MCP-Server des Käufers liest dann die Registrierung des Händlers aus der MCP-Registrierung. Ohne diese Kopfzeile werden die benutzerdefinierten Tools des Händlers nicht geladen und die Anmeldung beim Erstkäufer ist nicht verfügbar. |

```bash
curl -X POST 'https://commerce-storefront-sandbox.adobe.io/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Agent-ID: <agent-id>' \
  -H 'X-Agent-Key: <agent-api-key>' \
  -H 'X-Environment-Id: <merchant-tenant-id>' \
  -H 'X-View-Id: <merchant-view-id>' \
  -H 'X-Session-Id: <shopper-session-id>' \
  -H 'X-Mcp-Registry: true' \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": { "name": "<custom-tool-name>", "arguments": {} },
    "id": 1
  }'
```

- Sitzungs-IDs mit einem sicheren Zufallsgenerator generieren, z. B. `python3 -c "import secrets; print(secrets.token_urlsafe(32))"` (43 Zeichen).
- Die Sitzungs-ID wie ein Sitzungs-Cookie behandeln: nicht verfügbar, nie in URLs oder Protokollen und nie zwischen Käufern freigegeben.
- Eine Sitzungs-ID gehört zu Ihrem Agenten. Wenn ein anderer Agent dieselbe Sitzungs-ID sendet, erhält er eine separate Sitzung und eine eigene Anmeldung.
- Verwenden Sie dieselbe Sitzungs-ID erneut, um die Anmeldung des Käufers wiederzuverwenden. Wenn das Zugriffs-Token innerhalb von 5 Minuten abläuft, wird es beim nächsten Aufruf aktualisiert oder der Einkäufer wird aufgefordert, sich erneut anzumelden, wenn kein verwendbares Aktualisierungs-Token vorhanden ist. Verwenden Sie eine neue Sitzungs-ID, um von vorne zu beginnen, z. B. wenn sich der Erstkäufer abmeldet oder ein anderer Erstkäufer den Agenten verwendet.
- Fehlende oder falsche Agentenanmeldeinformationen geben HTTP `401` mit `{"error": "unauthorized", "message": "Invalid agent credentials."}` zurück.

## Schritt 3: Handhabung von Anmeldeanfragen {#sign-in-requests}

Wenn ein Tool ohne angemeldeten Käufer nicht ausgeführt werden kann, hat das Tool-Ergebnis `isError: true` und sein Textinhalt ist ein JSON-Objekt:

```json
{
  "error": "auth_required",
  "authorizationUrl": "https://login.example.com/oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&state=Qm9...&code_challenge=E9M...&code_challenge_method=S256",
  "state": "Qm9...",
  "expiresAt": "2026-01-15T10:10:00.000Z",
  "hint": "The shopper must log in. Send the shopper to authorizationUrl, then retry this tool call with the same X-Session-Id after your webhook is notified for this state."
}
```

| `error` | Wenn | Vorgehensweise |
| --- | --- | --- |
| `auth_required` | Der Käufer hat sich noch nicht angemeldet oder muss sich erneut anmelden. | `authorizationUrl` dem Erstkäufer anzeigen. Er läuft um `expiresAt` nach 10 Minuten ab. Denken Sie an `state` für diese Unterhaltung und warten Sie auf den Webhook ([Schritt 4](#webhook)). |
| `session_id_required` | `X-Session-Id` fehlt oder ist fehlerhaft. | Eine gültige `X-Session-Id` senden und erneut versuchen. |
| `auth_unavailable` | Die Anmeldung ist vorübergehend nicht verfügbar oder die Laufzeitumgebung des Händlers hat das Token des Käufers abgelehnt. | Später erneut versuchen. Wenn der Fehler weiterhin auftritt, den Händler kontaktieren. |

>[!NOTE]
>
>Geben Sie die Token des Kunden niemals selbst weiter. Tools akzeptieren kein `auth_token`-Argument, und die von Ihnen gesendete `Authorization`-Kopfzeile wird nie an [!DNL Adobe Commerce] oder benutzerdefinierte Tools weitergeleitet.

## Schritt 4: Empfangen von Webhook-Benachrichtigungen {#webhook}

Nach Abschluss der Anmeldung sendet der MCP-Auth-Server:

```http
POST https://agent.example.com/smcp/webhook
Content-Type: application/json

{"tenantId": "<merchant-tenant-id>", "state": "Qm9...", "status": "AUTHORIZED"}
```

| `status` | Wenn | `error` |
| --- | --- | --- |
| `AUTHORIZED` | Der Käufer hat sich angemeldet und die Token werden gespeichert. | Abwesend |
| `DENIED` | Der Käufer oder der Autorisierungsserver des Händlers hat die Anforderung abgelehnt. | Der OAuth 2.0-Fehler-Code, z. B. `access_denied` oder `invalid_scope`. Fehlend, wenn der Autorisierungs-Server einen nicht standardmäßigen Code zurückgegeben hat. |
| `FAILED` | Die Anmeldung konnte nicht abgeschlossen werden. | `invalid_grant`, `temporarily_unavailable` oder `server_error` |

- Mit beliebiger `2xx` innerhalb von 5 Sekunden antworten. `5xx` Antworten, Zeitüberschreitungen und Verbindungsfehler werden erneut versucht, mit insgesamt 3 Versuchen und einem exponentiellen Backoff von 0,5 Sekunden. Antworten von `3xx` und `4xx` werden nicht erneut versucht, und Weiterleitungen werden nicht befolgt.
- Versand ist der beste Weg. Wenn keine Benachrichtigung eingeht, lassen Sie sich vom Einkäufer mitteilen, dass er fertig ist, und versuchen Sie es trotzdem erneut.
- Verwenden Sie `tenantId` und `state`, um die Konversation zu finden.

>[!IMPORTANT]
>
>Benachrichtigungen sind nicht signiert und enthalten nie Token oder die Sitzungs-ID. Behandeln Sie sie als Signal für einen erneuten Versuch und nicht als Nachweis für die Anmeldung.

## Schritt 5: Wiederholen des Tool-Aufrufs {#retry}

| Benachrichtigung | Nächster Schritt |
| --- | --- |
| `AUTHORIZED` | Wiederholen Sie denselben Tool-Aufruf mit demselben `X-Session-Id` und denselben -Headern. Der MCP-Server des Erstkäufers übergibt jetzt das Token des Erstkäufers an das benutzerdefinierte Tool. |
| `DENIED` | Überprüfen Sie `error`. Für `access_denied` oder keinen Fehler teilen Sie dem Einkäufer mit, dass die Anmeldung abgebrochen wurde. Wenn Sie das Tool erneut aufrufen, wird eine neue Anmeldung gestartet. Für `temporarily_unavailable` versuchen Sie es später erneut. Für jeden anderen Code, z. B. `invalid_scope`, `unauthorized_client` oder `server_error`, muss der Händler zuerst die Konfiguration korrigieren. Versuchen Sie es nicht in einer Schleife erneut. |
| `FAILED` | Für `invalid_grant` oder `temporarily_unavailable` rufen Sie das Tool erneut auf, um eine neue Anmeldung zu starten. Für `server_error` muss der Händler zuerst die Konfiguration korrigieren. |

## Agent-Anmeldeinformationen verwalten {#manage}

Drehen des API-Schlüssels:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { rotateAgentApiKey(agentId: \"<agent-id>\") { agentId apiKey } }"}'
```

Der neue Schlüssel wird nur einmal angezeigt. Der vorherige Schlüssel funktioniert so lange, bis zwischengespeicherte Validierungen ablaufen, d. h. bis zu etwa 2 Minuten (120 Sekunden).

Löschen Sie den Agenten:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteAgent(agentId: \"<agent-id>\") }"}'
```

## Fehlerbehebung {#troubleshooting}

| Problem | Lösung |
| --- | --- |
| Der Agent erhält HTTP `401` `Invalid agent credentials.` | Überprüfen Sie sowohl `X-Agent-ID` als auch `X-Agent-Key`, und stellen Sie sicher, dass der Schlüssel nicht gedreht wurde und der Agent nicht gelöscht wurde. |
| `onboardAgent` oder `rotateAgentApiKey` schlägt mit `Agent key generation is temporarily unavailable` fehl. | Es wurde kein Agent oder Schlüssel erstellt oder geändert. Wiederholen Sie den Aufruf später. |
| Die benutzerdefinierten Tools des Händlers fehlen in `tools/list`. | `X-Mcp-Registry: true` senden. Benutzerdefinierte Tools werden nur aus der MCP-Registrierung geladen. |
| Der Agent erhält `auth_unavailable` anstelle eines Anmelde-Links. | Vergewissern Sie sich, dass Sie `X-Mcp-Registry: true` senden. Wenn Sie dies tun, ist die Registrierung oder die Laufzeit des Händlers falsch konfiguriert. Siehe [Fehlerbehebung für Händler](aco-merchant.md#troubleshooting). |
| Der Webhook kommt nie an. | Vergewissern Sie sich, dass die Webhook-URL eine öffentliche `https://`-URL ist, beantwortet `2xx` innerhalb von 5 Sekunden und leitet sie nicht weiter. Versand ist der beste Aufwand, also versuchen Sie es trotzdem erneut. |

## Beschränkungen {#limits}

| Element | Wert |
| --- | --- |
| Anmelde-Link (`state`) | Gültig für 10 Minuten. Kann einmal verwendet werden. |
| `X-Session-Id` | Mindestens 32 Zeichen ab `A-Z`, `a-z`, `0-9`, `.`, `_` und `-`. |
| Webhook | 3 Versuche, jeweils 5 Sekunden, exponentieller Rückschlag von 0,5 Sekunden. |
| Webhook-URL | `https://`, öffentlicher Host, höchstens 2048 Zeichen. |

## Nächster Schritt {#next-step}

[Verbindung zum MCP-Server des Erstkäufers herstellen](../connect.md) und überprüfen, ob die benutzerdefinierten Tools des Händlers in `tools/list` angezeigt werden.
