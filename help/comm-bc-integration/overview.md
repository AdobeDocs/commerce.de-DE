---
title: Übersicht über die Integration von [!DNL Adobe Brand Concierge]
description: Erfahren Sie, wie [!DNL Adobe Brand Concierge] den MCP-Server von Shopper verwendet, um Ihren [!DNL Adobe Commerce]-Katalog in die konversative Produktsuche und den Vergleich einzubringen.
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
source-git-commit: 388fee81e7fc03e96b95944e5a851389c9832010
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 1%
---

# Übersicht über die Integration mit [!DNL Adobe Brand Concierge]

[!DNL Adobe Brand Concierge] ist eine Adobe-Anwendung zum Erstellen markenbezogener Gesprächserlebnisse auf Ihrer Website. Käufer stellen Fragen in natürlicher Sprache und [!DNL Adobe Brand Concierge] antwortet mit den Inhalten und Produkten Ihrer Marke. Weitere Informationen finden Sie in der [[!DNL Adobe Brand Concierge] Dokumentation](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home).

[!DNL Adobe Commerce] lässt sich mit [!DNL Adobe Brand Concierge] integrieren, um:

- Stellen Sie große, komplexe Produktkataloge für personalisierte Erkennung und Interaktion zur Verfügung.
- Stellen Sie genaue Preis- und Bestandsdaten in Echtzeit bereit, damit Käufer fundierte Kaufentscheidungen treffen können.
- Reibungslose Konversion durch kontextbezogenes Auschecken fördern ([bevorstehende](#upcoming)).
- Langfristige Markenloyalität mit Support nach dem Kauf und zukünftigen Empfehlungen ([in Kürze](#upcoming)).

Mit dieser Integration können Käufer Produkte in Ihrem Katalog finden und im Gespräch vergleichen, indem sie Ihre Live-Produktdaten verwenden.

>[!IMPORTANT]
>
>Die Composer-Benutzeroberfläche von [!DNL Adobe Brand Concierge] kann die Verbindung nur für [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal konfigurieren. Wenn Sie [!DNL Adobe Commerce as a Cloud Service] oder [!DNL Adobe Commerce Optimizer] verwenden, konfigurieren Sie die Verbindung nicht selbst. Wenden Sie sich an Ihren [!DNL Adobe Commerce] Kundenbetreuer, und das Adobe-Implementierungsteam konfiguriert die Verbindung für Sie.

## Funktionsweise der Integration {#how-it-works}

[!DNL Adobe Brand Concierge] stellt über [MCP-Server für Erstkäufer](/help/shopper-mcp/overview.md) eine Verbindung zu [!DNL Adobe Commerce] her. Brand Concierge verwendet die MCP-Tools (Model Context Protocol) des -Servers zum Abrufen von Katalogdaten. Die zugrunde liegenden REST- oder GraphQL-APIs werden nicht direkt aufgerufen.

[!DNL Adobe Brand Concierge] organisiert, was sein Agent tun kann, in *Fähigkeiten*. Jede Commerce-Qualifikation verwendet ein oder mehrere MCP-Server-Tools von Shopper.

![[!DNL Adobe Commerce] stellt über den MCP-Server des Erstkäufers](assets/comm-smcp-bc.png){width="500" zoomable="yes"} eine Verbindung zu [!DNL Adobe Brand Concierge] her

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

## Verfügbare Fähigkeiten {#skills}

| SKILL | Was es für Kunden tut | MCP-Server-Tools für Kunden |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | Sucht Produkte nach Keyword oder Attribut, sucht Varianten und gibt vollständige Details für ein Produkt zurück. | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | Vergleicht zwei oder mehr Produkte nebeneinander. | `product_data` |

Die Katalogerkennung verwendet Suchwerkzeuge, daher muss [!DNL Live Search] konfiguriert werden. Siehe [Voraussetzungen für MCP-Server für Erstkäufer](/help/shopper-mcp/prerequisites.md#live-search).

Die Katalogerkennungs-Qualifikation verwendet Suchwerkzeuge, um Produkte in Ihrem Commerce-Katalog zu finden. Diese Tools basieren auf [!DNL Live Search], das konfiguriert werden muss, bevor Sie die Kenntnisse verwenden. Siehe [Voraussetzungen für MCP-Server für Erstkäufer](/help/shopper-mcp/prerequisites.md#live-search).

## Kommende Funktionen {#upcoming}

Adobe plant, diese Funktionen zur Commerce-Integration für [!DNL Adobe Brand Concierge] hinzuzufügen:

- In-Conversation-Warenkorb und Checkout
- Support nach dem Kauf
- Produktempfehlungen

Vorerst schließen Käufer Käufe in Ihrer Storefront ab. Wenn sie zum Kauf bereit sind, verknüpft [!DNL Adobe Brand Concierge] sie mit der Produktseite, auf der sie den Artikel zum Warenkorb hinzufügen und auschecken können.

## Nächster Schritt {#next-step}

[&#x200B; [!DNL Adobe Brand Concierge]  mit Commerce verbinden](connect.md)
