---
title: Agent Commerce-Funktionen
description: Erkunden Sie die [!DNL Adobe Commerce] Agent Commerce-Funktionen für KI-Produkterkennung, dialogorientiertes Einkaufen, Produktdatenanreicherung und Markensichtbarkeit.
role: Admin, Developer, Leader, User
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: ec73dddeedc88f1908443740c07f58593cf94c52
workflow-type: tm+mt
source-wordcount: '429'
ht-degree: 0%
---

# Agent Commerce-Funktionen

Agent Commerce verwendet KI-Agenten, um Käufer dabei zu unterstützen, Produkte zu finden und auszuwerten und zu einem Kauf überzugehen. Käufer können Teile einer Aufgabe delegieren und die Kontrolle übernehmen, wenn sie eine Entscheidung treffen müssen. Die [!DNL Adobe Commerce]-Funktionen unterstützen verschiedene Teile dieser Journey durch Agentenverbindungen, dialogorientiertes Einkaufen, Produktdatenanreicherung und Markensichtbarkeit. Die verfügbaren Aktionen hängen vom Produkt und der Bereitstellung ab.

## KI-Agenten verbinden

[!DNL Adobe Commerce] MCP-Server für Erstkäufer, basierend auf dem Model Context Protocol (MCP), stellt [!DNL Adobe Commerce] Katalog- und Storefront-Funktionen als Tools für kompatible KI-Clients bereit. Agenten können diese Tools verwenden, um Produkte zu suchen, Produktdetails abzurufen und Warenkörbe zu verwalten, sofern unterstützt. Dadurch können Clients [!DNL Adobe Commerce] verwenden, ohne die REST- oder GraphQL-APIs direkt aufzurufen. Die verfügbaren Tools hängen von der Bereitstellung und der Mandantenkonfiguration ab.

Weitere Informationen zum [MCP-Server für Erstkäufer](../../shopper-mcp/overview.md).

## Unterstützung von dialogorientiertem Shopping

[!DNL Brand Concierge] kann die MCP-Server-Tools von Shopper für die Produkterkennung und den Produktvergleich verwenden. Die Katalogaufnahme stellt [!DNL Brand Concierge] Produktinformationen zur Verfügung, während der MCP-Server von Shopper Tools zum Durchsuchen des Katalogs und Abrufen von Produktdetails bereitstellt. In der aktuellen [!DNL Adobe Commerce]-Integration fahren Käufer mit der Storefront fort, um Produkte zum Warenkorb hinzuzufügen und den Checkout abzuschließen.

Weitere Informationen zur Integration von [[!DNL Brand Concierge] in Commerce](../../comm-bc-integration/overview.md).

## Markensichtbarkeit verbessern

[!DNL AI Product Discovery] ist eine native [!DNL Adobe Commerce]-Funktion, die die Produktinformationen für die KI-Erkennung erweitert. Die Anreicherung der Produktdetailseite (PDP) bereitet strukturierte Produktfakten wie Attribute, Varianten, Optionen, Kategorienbeziehungen, Preise und Verfügbarkeit für KI-Crawler vor. [!DNL Optimize at Edge] wird verwendet, ohne die Storefront für den Einkäufer zu ändern. Die Kataloganreicherung verbessert Produktnamen und Beschreibungen, um sie an die Kundeninteressen anzupassen. Händler können Vorschläge überprüfen und genehmigen, bevor sie sie auf den Katalog [!DNL Adobe Commerce] anwenden. Die vorgeschlagenen Kopien können dann von den Regeln der Markenverwaltung geleitet werden. Weitere Informationen zu [[!DNL AI Product Discovery]](https://experienceleague.adobe.com/de/docs/commerce-admin/ai-product-discovery/guide-overview).

[!DNL Adobe Brand Visibility] ist eine Integration mit [!DNL Adobe Commerce], die Händlern dabei hilft, Chancen auf Marken- und Produktsichtbarkeit in allen KI-Erkennungserlebnissen zu überprüfen. Die Integration variiert je nach Katalogarchitektur. Händler können einen [!DNL Adobe Commerce]-Katalog direkt verbinden oder [!DNL Adobe Commerce Optimizer] als Vermittler für Drittanbieterkataloge verwenden. Weitere Informationen zur Integration von [[!DNL Adobe Brand Visibility] in Commerce](../../comm-abv-integration/overview.md).

## So passen die Funktionen

Diese Funktionen unterstützen verschiedene Phasen des Kunden-Journey. Die KI-Produkterkennung und [!DNL Adobe Brand Visibility] helfen Händlern bei der Vorbereitung von Produktinformationen und der Verbesserung der Sichtbarkeit von Produkten in den Erlebnissen mit KI-Erkennung. Der MCP-Server von Shopper stellt unterstützte [!DNL Adobe Commerce]-Funktionen für Agenten zur Verfügung, und [!DNL Brand Concierge] verwendet Produktdaten und MCP-Server-Tools von Shopper, um die konversative Produkterkennung zu unterstützen. Gemeinsam unterstützen sie die Erkennung und Interaktion von Kunden, damit diese Produkte in Ihrer Storefront finden und kaufen können.

Eine allgemeine Anleitung zur Architektur finden Sie unter [Entwerfen einer Commerce-Plattform für Käufer und KI-Agenten](../guidance-and-insights/agentic-commerce/architectural-foundations-agentic-commerce.md).
