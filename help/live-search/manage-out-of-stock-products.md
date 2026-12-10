---
title: Verwalten von nicht vorrätigen Produkten in [!DNL Live Search]
description: Erfahren Sie, wie Sie nicht vorrätige Produkte in [!DNL Live Search] für Adobe Commerce verwalten. Konfigurieren Sie die Inventaranzeige, den Lagerfilter und die GraphQL-API-Filterung.
feature: Services, Search
role: Admin, Developer
level: Intermediate
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: a1d22079-48b9-5e69-9ee6-eb236068ef34
    internal-label: Search
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 972fd39b5fea0a15f33cb9035cc796ff061bf511
workflow-type: tm+mt
source-wordcount: '495'
ht-degree: 0%
---
# Verwalten von nicht vorrätigen Produkten

Sie können steuern, wie nicht vorrätige Produkte in [!DNL Live Search] Such- und Kategorieergebnissen angezeigt werden, indem Sie die Inventarkonfiguration, Abfragezeitfilter und optionale Backend-Feature-Flags verwenden. Diese Optionen haben wichtige Einschränkungen, die in diesem Thema erläutert werden.

## Stock-Statusfilter

Das Adobe Commerce-Stock-Attribut `quantity_and_stock_status` wird nicht als Facette unterstützt und wird nicht im Dialogfeld **[!UICONTROL Add Facet]** angezeigt. [!DNL Live Search] legt jedoch ein Feld `inStock` offen, das Sie zum Zeitpunkt der Abfrage als Filter verwenden können.

## Nicht vorrätige Produkte ausblenden

Verwenden Sie einen der folgenden Ansätze, um nicht vorrätige Produkte auszublenden.

### Commerce-Konfiguration {#commerce-configuration}

Verwenden Sie die Inventarkonfiguration, um nicht vorrätige Produkte aus Storefront-Abfragen auszublenden, die das PLP-Widget durchlaufen.

>[!IMPORTANT]
>
>Die Einstellung **[!UICONTROL Display Out of Stock Products]** ist nur in [!DNL Adobe Commerce] in der Cloud-Infrastruktur und lokal verfügbar. Sie ist in der [!DNL Adobe Commerce as a Cloud Service]-Admin nicht verfügbar. Verwenden Sie für [!DNL Adobe Commerce as a Cloud Service] stattdessen den [API-Filter](#api-filter).

1. Vom *Administrator*, zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Catalog]**>**[!UICONTROL Inventory]**&#x200B;gehen.

1. **[!UICONTROL Display Out of Stock Products]** auf **[!UICONTROL No]** setzen.

1. Klicken Sie auf **[!UICONTROL Save Config]**.

Wenn **[!UICONTROL Display Out of Stock Products]** auf `No` gesetzt ist, fügt [!DNL Live Search] über das PLP-Widget einen `inStock` = `true`-Filter zu den Storefront-Abfragen hinzu, damit nicht vorrätige Produkte nicht zurückgegeben werden.

### API-Filter {#api-filter}

Wenn Sie die [!DNL Live Search]-API direkt aufrufen (GraphQL oder REST), filtern Sie nicht vorrätige Produkte explizit, zum Beispiel:

```graphql
query productSearchInStockOnly {
  productSearch(
    phrase: ""
    filter: [
      { attribute: "inStock", eq: "true" }
    ]
  ) {
    total_count
    items {
      productView {
        sku
        name
        inStock
      }
    }
  }
}
```

Verwenden Sie diesen Ansatz, wenn Sie die Anfrage nicht über das [PLP-Widget für die Live-Suche](plp-styling.md) weiterleiten.

### Nicht vorrätige Ergebnisse nach Lagerbestand anzeigen

Um nicht vorrätige Produkte im Ergebnissatz, aber bei der Sortierung nach Relevanz immer nach vorrätigen Produkten zu behalten, kann Adobe eine interne Feature Flag für Ihre Umgebung aktivieren.

- Dieses Feature Flag wird in der Admin-Benutzeroberfläche von [!DNL Live Search] nicht angezeigt.
- Um sie anzufordern, [wenden Sie sich an den Adobe-Support](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide){target="_blank"} und verweisen Sie auf die Funktion, um nicht vorrätige Produkte an das Ende der Suchergebnisse zu verschieben.

>[!NOTE]
>
>Nachdem das Flag aktiviert wurde, werden alle verbleibenden nicht vorrätigen Produkte im Ergebnissatz beim Sortieren nach *Relevanz* nach unten verschoben. Andere Sortierreihenfolgen (z. B. *Preis* oder *Produktname*) sind davon nicht betroffen.

### Merchandising-Regeln und -Lager suchen

Regeln für Such-Merchandising sind abfragebasiert und zielen auf einzelne Produkte ab, nicht auf ganze Gruppen nach Lagerstatus oder Facettenwert:

- Regelbedingungen hängen nur vom Suchbegriff des Käufers ab (`Query is`, `Query contains`, `Query starts with`, `Query ends with`).
- Regelereignisse (Verstärken, Begraben, Anheften, Ausblenden) gelten für eine SKU pro Ereignis.

Aufgrund dieser Einschränkungen:

- Sie können keine Regel erstellen, die alle nicht vorrätigen Produkte allein auf Grundlage des Lagerstatus vergräbt oder ausblendet.
- Sie können bestimmte SKUs, die Sie als Ereignisse in einer Regel hinzufügen, manuell ausblenden oder begraben (mit einer Beschränkung von 50 Regeln und 25 Ereignissen pro Regel).

Um nicht vorrätige Produkte im gesamten Katalog auszublenden oder zu priorisieren, verwenden Sie die Inventarkonfiguration und den `inStock`-Filter (und das optionale Feature Flag), die in diesem Thema beschrieben werden, anstelle der Merchandising-Suchregeln.

>[!MORELIKETHIS]
>
> - [Merchandising-Regeln suchen](rules.md)
> - [Globale Inventory management-Optionen konfigurieren](https://experienceleague.adobe.com/de/docs/commerce-admin/inventory/configuration/configuration)
