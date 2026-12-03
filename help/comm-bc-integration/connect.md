---
title: '[!DNL Adobe Brand Concierge] mit Commerce verbinden'
description: Verbinden Sie [!DNL Adobe Brand Concierge] mit Ihrem [!DNL Adobe Commerce]-Store in der Composer-Benutzeroberfläche, überprüfen Sie die vorkonfigurierten Commerce-Kenntnisse und testen Sie die Ergebnisse in der Vorschau.
role: Admin, Developer
feature: Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---

# [!DNL Adobe Brand Concierge] mit Commerce verbinden

[!DNL Adobe Brand Concierge] mit dem [!DNL Adobe Commerce] Shopper MCP Server in der [!DNL Adobe Brand Concierge] Composer-Benutzeroberfläche verbinden. Überprüfen Sie dann die Commerce-Kenntnisse und testen Sie sie in der Vorschau.

>[!IMPORTANT]
>
>Über die Composer-Benutzeroberfläche von [!DNL Adobe Brand Concierge] können Sie die Verbindung nur für [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal konfigurieren. Wenden Sie sich bei Commerce-Projekten, die [!DNL Adobe Commerce as a Cloud Service] oder [!DNL Adobe Commerce Optimizer] verwenden, an Ihren [!DNL Adobe Commerce] Account Manager und das Adobe-Implementierungsteam, um eine Konfiguration anzufordern.

## Voraussetzungen {#prerequisites}

- Ihre Organisation ist für [!DNL Adobe Brand Concierge] vorgesehen. Wenden Sie sich an Ihr Adobe-Accountteam, um Zugriff zu erhalten. Siehe die [[!DNL Adobe Brand Concierge] Dokumentation](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home){target="_blank"}.
- Für Ihre Commerce-Bereitstellung sind sowohl [!DNL Catalog Service] als auch [!DNL Live Search] konfiguriert und sie erfüllt die übrigen [Voraussetzungen für Shopper MCP Server](/help/shopper-mcp/prerequisites.md).
- Sie verfügen über die Umgebungs-ID und den öffentlichen Commerce Services Connector-API-Schlüssel für die Commerce-Umgebung, die Sie verbinden möchten. Ein Commerce-Administrator kann beides bereitstellen. Siehe [Identifizieren Ihrer Umgebung](/help/shopper-mcp/connect.md#identify-environment).

## Wählen Sie Ihren Konfigurationspfad {#deployment}

Der Konfigurationspfad hängt davon ab, wo Ihr Adobe Commerce-Projekt bereitgestellt wird:

- **[!DNL Adobe Commerce]in der Cloud-Infrastruktur oder lokal:** Mit [MCP-Server des Erstkäufers verbinden](#connect).
- **[!DNL Adobe Commerce as a Cloud Service]oder [!DNL Adobe Commerce Optimizer]:** Wenden Sie sich an Ihren [!DNL Adobe Commerce] Account Manager, um die Verbindungskonfiguration anzufordern.  Nachdem die Verbindung konfiguriert ist, fahren Sie mit dem [Überprüfen der Commerce-Kenntnisse fort](#review-skills).

## Verbindung zum MCP-Server des Kunden herstellen {#connect}

1. Öffnen Sie **[!UICONTROL Browse integrations]** in der Composer-Benutzeroberfläche von [!DNL Adobe Brand Concierge].

   <!-- TBD (SME): Add the navigation path to Browse integrations in the composer UI. -->

1. Klicken Sie auf die Karte **[!UICONTROL Commerce MCP]**.

   Der Konfigurationsbereich **[!UICONTROL Commerce MCP]** wird geöffnet.

   ![Bedienfeld für die Commerce MCP-Konfiguration auf der Seite „Integrationen durchsuchen“ der Composer-Benutzeroberfläche](assets/cfg-comm-bc.png){width="600" zoomable="yes"}

   <!-- TBD: Replace this screenshot with a sharper capture from the demo environment (Poornima). -->

1. Füllen Sie die Felder aus und klicken Sie dann auf **[!UICONTROL Done]**. Siehe [Verbindungsfelder](#fields).

### Verbindungsfelder {#fields}

| Feld | Erforderlich | Beschreibung |
| --- | --- | --- |
| [!UICONTROL Instance name] | Ja | Ein Name, der diese Commerce-Verbindung in [!DNL Adobe Brand Concierge] identifiziert, z. B. `Commerce MCP`. |
| [!UICONTROL Environment ID] | Ja | Die Commerce-Umgebungs-ID. Klicken Sie nach der Eingabe auf **[!UICONTROL Fetch details]**, um die Ansichtsoptionen für Website, Store und Store zu laden. |
| [!UICONTROL Website code] | Ja | Die zu verbindende Website. Select it from the list. |
| [!UICONTROL Store code] | Ja | Der zu verbindende Store. Select it from the list. |
| [!UICONTROL Store view code] | Ja | Die zu verbindende Store-Ansicht. Es bestimmt das Gebietsschema und die zugehörigen Daten, die Käufer sehen. Select it from the list. |
| [!UICONTROL API key] | Ja | Der öffentliche Commerce Services Connector-API-Schlüssel für dieselbe Umgebung. Geben Sie den privaten Schlüssel nicht ein. |
| [!UICONTROL Magento endpoint] | Nein | Die Commerce GraphQL-URL, normalerweise die Store-Basis-URL plus `/graphql`. |

<!-- TBD (SME): Confirm the definition of Instance name and when Magento endpoint is needed for Brand Concierge (it is used for cart and checkout requests in Shopper MCP Server, which Brand Concierge does not use yet). -->

## Überprüfen der Commerce-Kenntnisse {#review-skills}

Nach dem Verbinden fügt [!DNL Adobe Brand Concierge] die beiden Commerce-Kenntnisse hinzu. Beide sind aus Vorlagen vorkonfiguriert, sodass Sie in den meisten Fällen nur jede Kenntnis überprüfen und akzeptieren müssen.

![Kompetenzkarten für Adobe Commerce-Katalogerkennung und Adobe Commerce-Produktvergleich auf der Seite „Fähigkeiten durchsuchen“](assets/commerce-skills.png){width="600" zoomable="yes"}

<!-- TBD: Replace this screenshot with sharper captures of the two skill cards from the demo environment (Poornima). -->

### Kenntnisse zur Katalogerkennung überprüfen {#catalog-discovery}

1. Klicken Sie auf der Seite **[!UICONTROL Browse skills]** auf **[!UICONTROL Adobe Commerce Catalog Discovery]**.
1. Überprüfen Sie die Beschreibung der Kenntnisse und die Anweisungen und bearbeiten Sie sie, wenn Ihr Erlebnis ein anderes Verhalten erfordert.
1. Akzeptieren Sie die Konfiguration.

### Kenntnisse zum Produktvergleich überprüfen {#product-comparison}

1. Klicken Sie auf der Seite **[!UICONTROL Browse skills]** auf **[!UICONTROL Adobe Commerce Product Comparison]**.
1. Überprüfen Sie die Beschreibung der Kenntnisse und die Anweisungen und bearbeiten Sie sie, wenn Ihr Erlebnis ein anderes Verhalten erfordert.
1. Akzeptieren Sie die Konfiguration.

<!-- TBD (SME): Add the exact label of the accept action, and note any skill settings that merchants commonly change. -->

## Testen der Integration {#test}

Verwenden Sie die Vorschau, um zu bestätigen, dass [!DNL Adobe Brand Concierge] die richtigen Produkte aus Ihrem Katalog zurückgibt.

1. Öffnen Sie die Vorschau.
1. Geben Sie eine Produktfrage ein, z. B. `Show me running shoes under $100`.
1. Vergewissern Sie sich, dass die zurückgegebenen Produkte in der verbundenen Store-Ansicht vorhanden sind und dass ihre Namen und Preise korrekt sind.

<!-- TBD (SME, Codrina): Confirm the preview workflow and labels, and add screenshots when the demo environment is ready. -->

Wenn die Suche keine Ergebnisse zurückgibt, überprüfen Sie, ob [!DNL Live Search] aktiviert ist und Katalogdaten verfügbar sind. Wenn die Ergebnisse falsche Produkte oder Speicherdaten anzeigen, überprüfen Sie die Umgebungs-ID und die Website-, Speicher- und Speicheransichts-Codes. Weitere Prüfungen finden Sie unter [Verbindung und Tools](/help/shopper-mcp/troubleshooting.md#connection).

## Verwandte Themen {#related}

- [Übersicht über die Integration mit [!DNL Adobe Brand Concierge]](overview.md)
- [MCP-Server-Übersicht](/help/shopper-mcp/overview.md)
- [Dokumentation zu [!DNL Adobe Brand Concierge]](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home)
