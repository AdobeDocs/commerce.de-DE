---
title: Verbindung zum MCP-Server des Kunden herstellen
description: Verbinden Sie einen MCP-Client mit dem MCP-Server von Shopper, indem Sie Ihre Umgebung identifizieren, die erforderlichen Header festlegen, eine Sitzung initialisieren und die Tools überprüfen.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '823'
ht-degree: 1%
---

# Verbindung zum MCP-Server des Kunden herstellen

Verbinden Sie Ihren MCP-Client mit dem MCP Server-Endpunkt von Shopper, der Ihrer Umgebung zugewiesen ist, senden Sie die erforderlichen Kopfzeilen und überprüfen Sie, ob die erwarteten Tools und Katalogdaten zurückgegeben werden.

## Bevor Sie beginnen {#before-you-begin}

- Vergewissern Sie sich, dass Ihre Bereitstellung die [Voraussetzungen](prerequisites.md) erfüllt.
- Richten Sie für die Tools „Warenkorb“, „Bestellung“ und „Konto“ [die Kundenauthentifizierung ein](authentication.md). Richten Sie am [!DNL Adobe Commerce Optimizer] [&#x200B; die Shopper-Authentifizierung für benutzerdefinierte Tools ein](authentication/aco-merchant.md).
- Verwenden Sie einen MCP-Client, der HTTP POST und JSON-RPC 2.0 unterstützt.
- Beginnen Sie in einer Nicht-Produktionsumgebung.

## Schritt 1: Identifizieren der Umgebung {#identify-environment}

Suchen Sie die Kennung für die Commerce-Instanz und -Umgebung, die Sie verbinden möchten. Datenräume und Mandanten sind isoliert, sodass eine Kennung nicht in allen Umgebungen wiederverwendet werden kann.

| Bereitstellung | Kennung | Wo sie zu finden sind |
| --- | --- | --- |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal | Umgebungs-ID oder SaaS-Datenspeicher-ID (eine UUID) | Wechseln Sie in der Commerce-Admin zu **[!UICONTROL System]** > **[!UICONTROL Services]** > **[!UICONTROL Commerce Services Connector]** und wählen Sie dann den Produktions- oder Nicht-Produktionsdatenbereich aus. |
| [!DNL Adobe Commerce as a Cloud Service] | Mandanten-ID oder Instanz-ID (ein kurzer, nicht-UUID-Wert) und Zell-ID | In [!DNL Commerce Cloud Manager] oder im Mandantensegment des GraphQL-Endpunkts für die Storefront oder `config.json`. Zell-ID ist Ihre Region. In Nordamerika ist er beispielsweise `na1` und in Europa `eu1`. |
| [!DNL Adobe Commerce Optimizer] | Kennung des zugewiesenen Mandanten oder der Instanz und Ansichtskennung (`X-View-Id`) | Bestätigen Sie beide Werte mit Ihrem [!DNL Adobe Commerce]-Support-Mitarbeiter. |

## Schritt 2: Endpunkt abrufen {#get-endpoint}

Verwenden Sie den Endpunkt, der Ihrem Mandanten und Ihrer Umgebung zugewiesen ist. Die folgenden Muster dienen nur als Referenz. Ihr zugewiesener Endpunkt ist autorisierend.

| Bereitstellung | Endpunktmuster |
| --- | --- |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal (Produktion) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal (Sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service] (`<cell-id>` ist Ihre Region, z. B. `na1`) | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |
| [!DNL Adobe Commerce Optimizer] (Produktion) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce Optimizer] (Sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |

### Endpunkte nach Region und Umgebung {#endpoints}

[!DNL Adobe Commerce as a Cloud Service] und [!DNL Adobe Commerce Optimizer] verwenden die folgenden MCP-Registry- und MCP-Auth-Server-Endpunkte für die Kundenauthentifizierung. Informationen zum MCP Server-Endpunkt von Shopper finden Sie in der Tabelle in diesem Schritt.

| Service | Produktion | Sandbox |
| --- | --- | --- |
| MCP Registry GraphQL API | `https://<region>1.api.commerce.adobe.com/mcp-registry/api/graphql`, wobei `<region>` der aus zwei Buchstaben bestehende Code Ihrer Region ist. Siehe [MCP-Registry-Endpunkte nach Region](#registry-endpoints). | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP-Authentifizierungsserver-Callback | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

Sandbox-Umgebungen sind nur in Nordamerika (NA) verfügbar, sodass jede Region die Sandbox-Endpunkte in Nordamerika verwendet.

#### MCP Registry-Endpunkte nach Region {#registry-endpoints}

Verwenden Sie den Produktions-Endpunkt für die Region Ihres Mandanten:

| Region | Produktions-MCP-Registry-GraphQL-API |
| --- | --- |
| Nordamerika (NA) | `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Europäische Union (EU) | `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Vereinigtes Königreich (UK) | `https://uk1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Singapur (SG) | `https://sg1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Australien (AU) | `https://au1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Indien (IN) | `https://in1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Japan (MP) | `https://jp1.api.commerce.adobe.com/mcp-registry/api/graphql` |

## Schritt 3: Erfassen Sie die Kopfzeilenwerte {#headers}

Suchen Sie im Commerce Admin unter **[!UICONTROL Stores]** > **[!UICONTROL All Stores]** nach Website-, Store- und Store-Ansichtscodes. Kopieren Sie jeden Wert genau wie konfiguriert.

Wenn Sie Shopper MCP Server mit [!DNL Adobe Brand Concierge] verwenden, werden Website-, Store- und Store-Ansichtscodes automatisch abgerufen.

| Kopfzeile | Beschreibung | Gilt für |
| --- | --- | --- |
| `X-Environment-Id` | Die Kennung aus [Schritt 1](#identify-environment). | Erforderlich für alle Bereitstellungen |
| `X-Website-Code` | Zu kontaktierende Website. Ein gängiger Standard ist `base`. | Erforderlich für alle Bereitstellungen |
| `X-Store-Code` | Speichert die Zielgruppe. | Erforderlich für alle Bereitstellungen |
| `X-Store-View-Code` | Speicheransicht, die das zurückgegebene Gebietsschema und die zugehörigen Speicheransichtsdaten bestimmt. | Erforderlich für alle Bereitstellungen |
| `X-View-Id` | Für das Mandanten-Routing verwendete Kennung anzeigen | Nur [!DNL Adobe Commerce Optimizer] |
| `X-Api-Key` | Öffentlicher Commerce Services Connector-API-Schlüssel für die Produktions- oder Sandbox-Umgebung. | [!DNL Adobe Commerce] nur in der Cloud-Infrastruktur oder lokal |
| `X-Magento-Admin-Endpoint` | Commerce GraphQL-URL, normalerweise die Store-Basis-URL plus `/graphql`. Leitet Warenkorb- und Checkout-Anfragen an das Commerce-Backend weiter. | [!DNL Adobe Commerce] nur in der Cloud-Infrastruktur oder lokal |
| `X-Customer-Group` | Kundengruppen-ID. Die Standardeinstellung ist `0`, wenn ausgelassen. | optional |
| `X-Agent-ID`, `X-Agent-Key`, `X-Session-Id`, `X-Mcp-Registry` | Agent-Anmeldeinformationen, Käufersitzung und Registrierungssuche. `X-Mcp-Registry: true` ist erforderlich, um die benutzerdefinierten Tools des Händlers zu laden. Siehe [Einrichten eines KI-Agenten für die Kundenauthentifizierung](authentication/aco-agent.md#headers). | [!DNL Adobe Commerce Optimizer] Nur Erstkäufer-Authentifizierung |

>[!WARNING]
>
>`X-Api-Key` ist der öffentliche Schlüssel, nicht die private Hälfte des Commerce Services Connector-Schlüsselpaars. Platzieren Sie keine privaten Schlüssel oder andere Geheimnisse in MCP-Anfrage-Headern.

## Schritt 4: Verbindung initialisieren {#initialize}

Senden Sie eine `initialize`-Anfrage mit den erforderlichen Kopfzeilen. Ersetzen Sie die Platzhalter durch die Werte für Ihre Umgebung und fügen Sie `X-Api-Key`, `X-Magento-Admin-Endpoint` oder `X-View-Id` hinzu, wenn Ihre Bereitstellung sie erfordert.

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
X-Environment-Id: <environment-or-tenant-id>
X-Website-Code: <website-code>
X-Store-Code: <store-code>
X-Store-View-Code: <store-view-code>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "your-agent-name",
      "version": "1.0.0"
    }
  }
}
```

Speichern Sie die zurückgegebenen `Mcp-Session-Id` und schließen Sie sie entsprechend den Anforderungen Ihres MCP-Clients in spätere Anfragen ein.

## Schritt 5: Verbindung überprüfen {#verify}

1. `tools/list` aufrufen und bestätigen, dass die erwarteten Tools angezeigt werden.

   Der Toolsatz variiert je nach Bereitstellung, Funktionsaktivierung und Mandantenkonfiguration. Siehe [Verfügbarkeit nach Bereitstellung](overview.md#availability).

1. Eine einfache `product_search`-Anfrage senden.
1. Bestätigen Sie, dass die Antwort Produkte aus der erwarteten Store-Ansicht oder Katalogansicht für [!DNL Adobe Commerce Optimizer] enthält.

Bestätigen Sie außerdem Folgendes:

- Die Umgebungs- oder Mandanten-ID und die Website-, Store- und Store-Ansichtscodes stimmen mit dem beabsichtigten Store überein.
- Die Katalogsynchronisierung ist abgeschlossen.
- Wenn [!DNL Product Recommendations] aktiviert ist, gibt `product_recommendations` Ergebnisse zurück.
- Warenkorb- und Checkout-Tools werden nur in einer Nicht-Produktionsumgebung getestet.

Wenn eine Prüfung fehlschlägt, finden Sie weitere Informationen unter [Fehlerbehebung](troubleshooting.md).

## Optional: Durch eine benutzerdefinierte Domain weiterleiten {#custom-domain}

Sie können einen CDN-Reverse-Proxy verwenden, um den MCP-Endpunkt in einer von Ihnen kontrollierten Domain anzuzeigen, z. B. `https://yourdomain.com/mcp`. Konfigurieren Sie den Proxy, um den Pfad `/mcp` zu dem von Adobe zugewiesenen Endpunkt zu leiten und die erforderlichen Kopfzeilen zu übergeben oder festzulegen.

Koordinieren Sie die Einrichtung mit Ihrem CDN-Anbieter und [!DNL Adobe Commerce]-Vertreter und überprüfen Sie dann den Endpunkt, die Kopfzeilen und die TLS-Konfiguration.

## Nächste Schritte {#next-steps}

- Überprüfen Sie die [Tools-Referenz](tools-reference.md).
- [Erstellen Sie benutzerdefinierte Tools](custom-tools/create-server.md) für geschäftsspezifische Funktionen.
