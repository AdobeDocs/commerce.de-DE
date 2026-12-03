---
title: Benutzerdefinierte Tools definieren
description: Definieren Sie benutzerdefinierte Tools für Ihren Shopper MCP Server Custom Tools Server-Server, einschließlich des Tool-Schemas, des authentifizierten Flags, Beispieltools und Richtlinien.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '464'
ht-degree: 0%
---

# Benutzerdefinierte Tools definieren

Definieren Sie jedes benutzerdefinierte Tool in `actions/mcp-tool/tools.js` mit einem Schema und einem Handler und fügen Sie es dann zum Array `TOOLS` hinzu. Bevor Sie beginnen, [erstellen Sie einen benutzerdefinierten Tools-Server](create-server.md).

## Felder für Tool-Definitionen {#fields}

| Feld | Typ | Erforderlich | Beschreibung |
| --- | --- | --- | --- |
| `name` | Zeichenfolge | Ja | Von `tools/call` verwendeter Name. |
| `title`, `description` | Zeichenfolge | Nein | Wird dem KI-Modell und Client angezeigt. Eine klare Beschreibung hilft dem Modell bei der Auswahl des Tools. |
| `inputSchema` | Zod-Rohform | Nein | Tool-Argumente. Die SDK validiert sie und veröffentlicht das Schema als JSON-Schema. |
| `annotations` | Objekt | Nein | Standard-MCP-Hinweise wie `readOnlyHint`. |
| `authenticated` | Boolesch | Nein (standardmäßig `false`) | Wenn `true`, empfängt der Handler die `{ token, clientId, scopes }` des Aufrufers als `auth`. Siehe [Authentifizierte Markierung](#authenticated). |
| `handler` | Funktion | Ja | `({ args, auth, logger }) => CallToolResult` |

## Beispiel: Benutzerdefiniertes Backend aufrufen {#example}

Das folgende Tool sucht nach einem benutzerdefinierten Geschäftsattribut für eine Produkt-SKU. Ersetzen Sie den Backend-Aufruf durch Ihre eigene Logik.

```js
const { z } = require('zod')

const getCustomAttribute = defineTool({
  name: 'getCustomAttribute',
  title: 'Get custom product attribute',
  description: 'Returns our custom loyalty-tier eligibility for a product SKU.',
  inputSchema: {
    sku: z.string().describe('Product SKU')
  },
  annotations: { readOnlyHint: true, openWorldHint: true },
  authenticated: true,
  handler: async ({ args, auth, logger }) => {
    // auth.token is the caller's IMS access token. Never log or return it.
    const res = await fetch(`https://api.example.com/skus/${encodeURIComponent(args.sku)}`, {
      headers: { Authorization: `Bearer ${auth.token}` }
    })
    if (!res.ok) {
      logger.warn(`lookup failed: ${res.status}`)
      return textResult('Lookup failed.', true)
    }
    return textResult(JSON.stringify(await res.json()))
  }
})

// Register the tool.
const TOOLS = [currentDate, whoAmI, getCustomAttribute]
```

Nachdem Sie das Tool zu `TOOLS` hinzugefügt haben, wird es von `tools/list` in diesem Format veröffentlicht:

```json
{
  "name": "getCustomAttribute",
  "description": "...",
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string", "description": "Product SKU" } },
    "required": ["sku"]
  },
  "_meta": { "authenticated": true }
}
```

## Die authentifizierte Markierung {#authenticated}

Das Feld `authenticated` steuert, ob der Handler den Authentifizierungskontext des Aufrufers erhält:

- Wenn `authenticated` `true` ist, übergibt der Server für benutzerdefinierte Tools die `{ token, clientId, scopes }` des Aufrufers als `auth` an den Handler.
- Wenn `authenticated` `false` ist oder ausgelassen wird, erhält der Handler keinen Authentifizierungskontext.
- Der Server lehnt alle nicht booleschen Werte ab, wenn er die Definition lädt.

Der Server mit benutzerdefinierten Tools veröffentlicht das Flag immer in `tools/list` als `_meta.authenticated` mit dem Wert `true` oder `false`. Dadurch wird dem MCP-Server des Erstkäufers mitgeteilt, welche Tools die Autorisierungskopfzeile des Anrufers weiterleiten müssen. MCP SDK reserviert `_meta` für benutzerdefinierte Daten, sodass SDK-Clients wie `client.listTools()` das Feld behalten.

>[!IMPORTANT]
>
>Wenn Sie das Flag `authenticated` eines Tools auf `false` setzen, bedeutet dies, dass sein Handler den Authentifizierungskontext des Aufrufers nicht erhält. Das Tool wird nicht veröffentlicht: Jede MCP-POST-Anfrage erfordert weiterhin eine IMS-Authentifizierung.

## Beispiel-Tools {#example-tools}

Die generierte Datei `tools.js` enthält zwei Beispiele, die Sie als Modelle und Smoke-Test-Ziele verwenden können:

| Tool | `authenticated` | Beschreibung |
| --- | --- | --- |
| `currentDate` | `false` | Gibt das aktuelle Datum und die aktuelle Uhrzeit der Laufzeituhr zurück, optional formatiert für eine IANA-Zeitzone wie `Europe/Bucharest`. Die Standardzeitzone ist UTC. |
| `whoAmI` | `true` | Gibt die IMS-Client-ID, Benutzer-ID, den Tokentyp und das Ablaufdatum des Aufrufers zurück. Das Token selbst wird nie zurückgegeben. Enthalten, wenn Beispiele aktiviert sind. |

## Richtlinien {#guidelines}

- Legen Sie `authenticated: true` nur für Tools fest, die die Identität des Aufrufers benötigen, z. B. Tools, die `auth.token` an eine andere API weiterleiten.
- Nie protokollieren oder `auth.token` zurückgeben.
- Um ein laufzeitseitiges Geheimnis in einem Handler zu verwenden, fügen Sie es als Aktionseingabe in `app.config.yaml` hinzu und lesen Sie es aus den Aktionsparametern.

## Schützen einer anderen Aktion {#protect-action}

Um denselben IMS-Schutz auf eine andere Aktion in Ihrem Projekt anzuwenden, schließen Sie ihren Handler mit der Middleware-Kette ein:

```js
const { withMiddleware } = require('../middleware')
const { cors } = require('../middleware/cors')
const { imsAuth } = require('../middleware/ims-auth')

async function handler (params, ctx) { /* ... */ }

exports.main = withMiddleware(handler, [cors(), imsAuth()])
```

## Testen und erneut bereitstellen {#redeploy}

1. Fügen Sie in `test/` einen Modultest für Ihr Tool hinzu, wobei die generierten Tests als Modell verwendet werden.
1. `npm test` und `npm run lint` ausführen.
1. `aio app deploy` ausführen.
1. Wenn Ihr Server bereits registriert ist, [aktualisieren Sie die Registrierung](register.md#manage), damit der MCP-Server des Erstkäufers die geänderten Tool-Definitionen aufruft.

## Nächster Schritt {#next-step}

[Benutzerdefinierte Tools registrieren](register.md)
