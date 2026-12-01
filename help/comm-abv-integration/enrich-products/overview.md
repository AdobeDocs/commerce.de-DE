---
title: Anreicherungsübersicht
description: Erfahren Sie, wie Sie in [!DNL Adobe Brand Visibility] Commerce-Opportunities finden, ihre Metriken und Vorschlagsstatus lesen und die Anreicherung von Produktkatalog und Produktdetailseite vergleichen.
role: Admin, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '275'
ht-degree: 0%
---
# Anreicherungsübersicht

Nachdem Sie [einen Commerce-Katalog verbunden haben](../connect-to-abv/overview.md), bietet [!DNL Adobe Brand Visibility] zwei Commerce-Möglichkeiten:

| Opportunity | Funktion | Wohin genehmigte Änderungen gehen |
| --- | --- | --- |
| [Produktkatalog-Anreicherung](enrich-product-catalog.md) | Schlägt klarere Produktnamen und Beschreibungen vor, wenn die Kopie dünn, vage oder inkonsistent ist. | Ihr Katalog. Das Ziel hängt von Ihrer [Katalogquelle](../overview.md#supported-sources) ab. |
| [Anreicherung der Produktdetailseite](enrich-product-detail-pages.md) | kennzeichnet Produktdetails, auf die KI-Agenten nicht in der Storefront zugreifen können. | Bereitstellung für KI-Agenten am CDN-Edge durch [Optimierung bei Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview). Die Storefront mit Einkaufsbummel ist unverändert. |

## Commerce-Opportunities öffnen {#open-opportunities}

1. Klicken Sie in der linken Leiste von [!DNL Adobe Brand Visibility] auf **[!UICONTROL Opportunities]**.
1. Klicken Sie auf **[!UICONTROL Commerce Opportunity]**.
1. **[!UICONTROL Product Catalog Enrichment]** oder **[!UICONTROL Product Detail Page Enrichment]** auswählen.

![Filter- und Optimierungstypen für Commerce-Opportunities](../assets/abv-opportunities.png)

## Opportunity-Metriken {#metrics}

| Opportunity | Was aufgelistet ist |
| --- | --- |
| Anreicherung des Produktkatalogs | Für Anreicherungsqualität bewertete URLs |
| Anreicherung der Produktdetailseite | Produktseiten mit Lücken in der Sichtbarkeit von Katalogdaten |

Beide Ansichten enthalten **Agent-Traffic**, der von KI-Agenten initiierte Besuche und Interaktionen meldet.

## Vorschlagsstatus {#suggestion-states}

Bei beiden Gelegenheiten werden Vorschläge in diese Ansichten integriert:

| anzeigen | Enthält |
| --- | --- |
| [!UICONTROL Current Suggestions] | Neue oder aktive Elemente zur Überprüfung. |
| [!UICONTROL Fixed Suggestions] | Elemente, die Sie bereitgestellt oder aufgelöst haben. Die Produktkataloganreicherung zeigt den Status **[!UICONTROL Applied]** an. Die Anreicherung der Produktdetailseite zeigt den Status **[!UICONTROL Optimized]** und eine Aktion **[!UICONTROL View Live]** an. |
| [!UICONTROL Ignored Suggestions] | Elemente, die nicht adressiert werden sollen. |

Ein bereitgestellter Katalogvorschlag wird als **[!UICONTROL Stale]** gekennzeichnet, wenn der Live-Katalogwert nicht mehr mit dem Vorschlag übereinstimmt, z. B. nach einem Import oder einer manuellen Bearbeitung in Admin. Siehe [Katalogüberschreibungen und -aufnahme](enrich-product-catalog.md#overrides-ingestion).

<!-- TBD (SME): Confirm which view Stale suggestions appear in, and whether Stale also applies to PDP enrichment. -->

Informationen zu Überprüfungs-, Bereitstellungs- und Rollback-Schritten in der [!DNL Adobe Brand Visibility]-Benutzeroberfläche finden Sie in der Dokumentation zu [[!DNL Adobe Brand Visibility] Opportunities](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog).
