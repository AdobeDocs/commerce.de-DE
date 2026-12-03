---
title: Erstellen eines Servers mit benutzerdefinierten Tools
description: Mit der Vorlage [!DNL Adobe App Builder] können Sie einen IMS-authentifizierten MCP-Server für den MCP-Server des Erstkäufers generieren, konfigurieren, testen und bereitstellen.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 62592cc7a81ed0c52f9b675f069a1401e60645d6
workflow-type: tm+mt
source-wordcount: '822'
ht-degree: 0%
---

# Erstellen eines Servers mit benutzerdefinierten Tools

Benutzerdefinierte Tools fügen MCP-Server von Käufern geschäftsspezifische Funktionen hinzu, wenn Ihre Anforderungen über die [Standardtools](../tools-reference.md) hinausgehen. Sie erstellen sie auf Ihrem eigenen MCP-Server auf [!DNL Adobe App Builder], stellen sie auf [!DNL Adobe I/O Runtime] bereit und registrieren sie dann [erneut](register.md), damit der MCP-Server von Shopper Ihre Tools neben den eigenen auflistet.

Diese Seite führt Sie durch das Generieren des Servers aus der Vorlage [!DNL Adobe App Builder], das Konfigurieren der Authentifizierung und die Bereitstellung mit den Beispiel-Tools. Informationen zum Hinzufügen eigener Tools finden Sie unter [Benutzerdefinierte Tools definieren](define-tools.md).

Die Unterstützung benutzerdefinierter Tools erfolgt in [frühzeitigem Zugriff](../early-access.md) für [!DNL Adobe Commerce] auf Cloud-Infrastruktur und On-Premise und [!DNL Adobe Commerce as a Cloud Service]. Unterstützung für [!DNL Adobe Commerce Optimizer] ist geplant.

<!-- TBD (SME): Confirm current Adobe Commerce Optimizer support for custom tools with Codrina. The previous draft said "planned for the first half of 2027," which might come from an outdated wiki page. -->

## Was die Vorlage bietet {#template}

Die Vorlage ist im Vorlagenkatalog [!DNL Adobe App Builder] als `@adobe/generator-app-commerce-merchandising-mcp-custom-tools` verfügbar. Er bietet:

- Eine [!DNL Adobe App Builder]-Anwendung mit einer Laufzeitaktion, `mcp-tool`, die statusloses Streamable HTTP für MCP verwendet. Es werden JSON-Antworten zurückgegeben und keine Sitzungen verwendet.
- Token-Validierung von [!DNL Adobe Identity Management Services] (IMS) bei jeder Anfrage.
- Ein `defineTool()`-Helper zum Deklarieren von Tools mit einem Zod-Eingabeschema und einem Handler sowie zwei Beispiel-Tools.
- Modultests, Lint-Konfiguration und ein End-to-End-Feuertest für den bereitgestellten Endpunkt.

## Voraussetzungen {#prerequisites}

- Ihre Organisation ist mit dem MCP-Server von Shopper verbunden und hat frühzeitigen Zugriff auf benutzerdefinierte Tools. Benutzerdefinierte Tools erweitern eine vorhandene Verbindung. Sie bieten keinen Zugriff auf den MCP-Server des Erstkäufers. Siehe [Frühzeitiger Zugriff](../early-access.md#request).
- Katalogdaten sind über [!DNL Catalog Service] oder das [Modul zur Aktivierung des MCP-Katalogs für Erstkäufer](../install-enablement-module.md) verfügbar.
- [!DNL Node.js] 22 oder höher ist installiert.
- Sie verfügen über [!DNL Adobe I/O CLI] (`aio`), ein [!DNL Adobe Developer Console]-Projekt mit [!DNL Adobe App Builder]-Zugriff und einen Laufzeitarbeitsbereich (Staging oder Produktion).
- Optional: Ein MCP-fähiger Client zum Testen, z. B. cURL, [!DNL MCP Inspector], [!DNL Cursor] oder [!DNL Claude Desktop].

Allgemeine Informationen finden Sie in der [[!DNL Adobe App Builder] Übersicht](https://developer.adobe.com/app-builder/docs/intro_and_overview/) und [Erste Schritte](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro).

## Erstellen des Projekts {#create-project}

1. Melden Sie sich an und erstellen Sie einen Projektordner:

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   ```

1. Initialisieren Sie die Anwendung über die Vorlage:

   ```bash
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. Antwort auf die Generatoraufforderungen.

   Der Projektname (`--project-name`, Standard `commerce-merchandising-mcp`) muss 1-64 Kleinbuchstaben, Ziffern oder Bindestriche enthalten und mit einem Buchstaben oder einer Ziffer beginnen.

1. Installieren Sie Abhängigkeiten, erstellen Sie Ihre lokale Umgebungsdatei und verknüpfen Sie das Projekt mit Ihrem Runtime Workspace:

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

### Eigenständiges Projekt erstellen {#standalone}

Um ein Projekt ohne `aio app init` zu generieren, installieren Sie das Paket und [Yeoman](https://yeoman.io/learning/){target="_blank"} und führen Sie dann den Generator aus:

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

Die Option `--skip-prompt` verwendet die von Ihnen angegebenen Werte anstelle einer Eingabeaufforderung.

### Hinzufügen der Vorlage zu einem vorhandenen Projekt {#existing-project}

Sie können die Vorlage auch zu einem vorhandenen Projekt [!DNL Adobe App Builder] hinzufügen. Die Vorlage fügt die `mcp-tool`-Laufzeitaktion hinzu, die MCP-Anfragen verarbeitet und als Server-Endpunkt dient. Die erforderlichen Abhängigkeiten werden in das Projekt zusammengeführt und die vorhandenen Aktionen und Konfigurationen werden beibehalten. Wenn eine Aktion mit dem Namen `mcp-tool` bereits vorhanden ist, wird der Generator beendet, anstatt sie zu ersetzen. Der Generator unterstützt auch die Optionen [!DNL Adobe App Builder] „action-folder“, „config-path“ und „full-key-to-manifest“.


## Überprüfen der generierten Dateien {#generated-files}

```text
actions/mcp-tool/      MCP HTTP action, tool definitions, server
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

Das Verzeichnis `actions/mcp-tool/` enthält:

| Datei | Verantwortlichkeit |
| --- | --- |
| `index.js` | HTTP-Routing, Konvertierung von I/O Runtime in Web-Anfragen/Antworten und die Middleware-Kette |
| `server.js` | `createMcpServer()`, der Tools registriert |
| `tools.js` | Tool-Definitionen (`defineTool()`) und `registerTools()` |

### Handhabung von Anfragen durch den Server {#server-behavior}

Der Server verwendet die offizielle MCP TypeScript-SDK (`McpServer` mit `WebStandardStreamableHTTPServerTransport`). Es ist statuslos: Jede Anfrage erstellt einen neuen Server und Transport, die Antworten sind immer JSON und der Server verwendet keine SSE-Streams oder Sitzungen. Die Aktion wird mit `raw-http: true` bereitgestellt, sodass der Anfragetext den Transport unverändert erreicht.

| Methode | Verhalten | Authentifizierung |
| --- | --- | --- |
| `POST` | Verarbeitet eine MCP-JSON-RPC-Nachricht oder einen Batch über die SDK. | IMS-Token erforderlich |
| `GET` | Gibt eine Konsistenzprüfung zurück, z. B. `{ "status": "healthy", ... }`. Eine Anfrage mit `Accept: text/event-stream` gibt `405` zurück. | Keine |
| `OPTIONS` | Verarbeitet eine CORS-Preflight-Anfrage und gibt `204` zurück. | Keine |
| `DELETE` | Gibt `200` zurück. Es gibt keine Sitzung zum Beenden. | IMS-Token erforderlich |

Da der Server zustandslos ist, verlassen Sie sich zwischen den Aufrufen nicht auf den speicherinternen Status.

## Konfigurieren der Authentifizierung {#authentication}

Jede MCP-`POST`-Anfrage muss eine Kopfzeile `Authorization` mit einem IMS-Zugriffs-Token enthalten. Nur die Konsistenzprüfung `GET` und die PreFlight-Anfrage `OPTIONS` sind öffentlich.

Die IMS-Umgebung in `.env` festlegen:

```bash
IMS_ENV=prod
```

<!-- TBD (SME): The previous draft said both "Choose the IMS environment that matches the environment that issues your tokens" and "Set IMS_ENV to prod in all cases." Confirm whether any other value is ever valid. -->

Der Server speichert Token-Validierungsergebnisse für bis zu 5 Minuten zwischen. Er akzeptiert möglicherweise weiterhin ein widerrufenes Token, während sein Validierungsergebnis zwischengespeichert wird. Der Server lehnt abgelaufene Token immer ab.

## Lokaler Test {#test}

Ausführen der Modultests und Linter:

```bash
npm test
npm run lint
```

`npm test` führt die Aktions- und Middleware-Modultests aus und schreibt die Abdeckung für `actions/` bis `coverage/` in den Formaten Textzusammenfassung und LCOV. `npm run lint` führt ESLint aus.

Optional können Sie die Aktion lokal ausführen:

```bash
aio app dev
```

Mit `aio app dev` werden Aktionen standardmäßig lokal auf `localhost:9080` ausgeführt. Mit `aio app run` werden Aktionen von [!DNL Adobe I/O Runtime] bereitgestellt und bereitgestellt, während die Benutzeroberfläche lokal ausgeführt wird. Weitere Informationen finden Sie unter [AIO-App-Entwicklung vs. Ausführung der AIO-App](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run) und [Debugging in [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging).

## Bereitstellen {#deploy}

Erstellen und Bereitstellen des Programms:

```bash
aio app build
aio app deploy
```

`aio app deploy` stellt alle Aktionen für [!DNL Adobe I/O Runtime] und alle statischen Dateien für das CDN bereit. In der Ausgabe wird die Web-Aktions-URL aufgelistet, die Ihr MCP-Endpunkt ist:

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

Diese URL speichern. Sie benötigen ihn, um [Ihren Server zu registrieren](register.md).

Um die Bereitstellung später zu entfernen, führen Sie `aio app undeploy` aus.

## Nächster Schritt {#next-step}

[Benutzerdefinierte Tools definieren](define-tools.md)

## Verweise {#references}

- [Vorlagenquelle](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [Modellkontext ProtokolltypScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
