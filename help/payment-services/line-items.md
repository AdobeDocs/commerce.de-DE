---
title: Zeileneinträge für [!DNL Payment Services]
description: Erfahren Sie mehr über Zeileneinträge für [!DNL Payment Services] und wie Sie Zeileneinträge im Händler-Dashboard anzeigen können.
feature: Payments, Paas, Saas
role: User
exl-id: f690ff94-f83d-4525-9d52-1dea25a71060
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '685'
ht-degree: 0%
---
# Zeileneinträge für [!DNL Payment Services]

Zeileneinträge für [!DNL Payment Services] sind die Elemente, die in einer Bestellung enthalten sind. Diese Zeileneinträge enthalten u. a. folgende Informationen:

* Produktdetails
* Menge
* Preis (einschließlich Steuern, Rabatte und andere relevante Informationen)

Diese Informationen sind für den Kundendienst, die Auftragsverwaltung und die ordnungsgemäße Rechnungsstellung nützlich.

## Konfigurieren von Zeileneinträgen

[!DNL Payment Services] aktiviert Zeilenelemente standardmäßig. Führen Sie die folgenden Schritte aus, um ihre Einstellungen zu konfigurieren:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Wechseln Sie zu **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]** aus.

1. Erweitern Sie den Abschnitt _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.

1. Erweitern Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;den Abschnitt&#x200B;_[!UICONTROL Line Items]_.

1. Wählen Sie für **[!UICONTROL Line Items Enabled]** `Yes` aus, um (Standard) zu aktivieren, oder `No`, um Zeilenelemente zu deaktivieren.

1. Klicken Sie auf **[!UICONTROL Save Config]**, um Ihre Änderungen zu speichern.

>[!IMPORTANT]
>
> Wenn Sie Erweiterungen von Drittanbietern haben, die Ihren Bestellungen benutzerdefinierte Gebühren hinzufügen (z. B. Bearbeitungsgebühren), müssen Sie möglicherweise Zeileneinträge deaktivieren. [!DNL Payment Services] berechnet Zeileneinträge anhand der standardmäßigen Commerce-Bestellkomponenten (Artikel, Steuern, Versand und Rabatte). Gebühren von Drittanbietern, die von [!DNL Payment Services] nicht erkannt werden, können zu einer Diskrepanz zwischen der Gesamtsumme des Zeileneintrags und der Bestellsumme führen, was verhindern kann, dass der Checkout abgeschlossen wird.

## Zeileneinträge anzeigen

So zeigen Sie Zeileneinträge an:

1. Navigieren Sie zu Ihrem [PayPal-Händler-Dashboard](https://www.paypal.com/merchant/){target=_blank}.

1. Klicken Sie auf **Aktivität** > **Alle Transaktionen**.

1. Select zeigt die gewünschte Reihenfolge an und zeigt die zugehörigen Zeileneinträge an:

   > Beispiel für Zeileneinträge in der Dashboard-Ansicht „Einkäufer“

   ![Ansicht der Zeilenelemente](assets/paypal-shopper-dashboard-line-items-view.png){width="500" zoomable="yes"}

## Attribute für Zeileneinträge

Zeileneinträge werden generiert, wenn die Bestellung über Adobe Commerce aufgegeben wird und Informationen mit den folgenden Attributen an PayPal gesendet werden:

| Attribut | Datentyp | Beschreibung |
| --- | --- | --- |
| `name` | Zeichenfolge! | Der Elementname. Wenn ein Artikel aufgrund mehrerer Mengen oder eines Problems der Steuerrundung mehr als eine Position hat, bleibt die Artikelbezeichnung für alle Positionen gleich, aber der angezeigte Preis kann aufgrund der Rundung leicht variieren. |
| `unit_amount` | Objekt! | Der Artikelpreis oder -satz pro Einheit. Enthält die folgenden Attribute: `currency_code` und `value`. |
| `tax` | Objekt | Die Artikelsteuer für jede Einheit. Enthält die folgenden Attribute: `currency_code` und `value`. |
| `quantity` | Zeichenfolge! | Die Artikelmenge. Wird eine ganze Zahl sein. |
| `description` | Zeichenfolge | Die detaillierte Artikelbeschreibung. |
| `sku` | Zeichenfolge | Die Lagerungseinheit (oder SKU) für den Artikel. |
| `url` | Zeichenfolge | Die `URL` für den gekauften Artikel. Für den Käufer sichtbar und in Käufererlebnissen verwendet. |
| `upc` | Objekt | Der universelle Produkt-Code (oder UPC) des Artikels. |
| `category` | Zeichenfolge | Der Typ der Elementkategorie. |

### `unit_amount` Attribute

Das Objekt `unit_amount` enthält die folgenden Attribute:

| Attribut | Datentyp | Beschreibung |
| --- | --- | --- |
| `currency_code` | Zeichenfolge! | Der [dreistellige ISO-4217-Währungscode](https://developer.paypal.com/api/codes/currency), der die Währung angibt. |
| `value` | Zeichenfolge! | Gibt den Wert des Elements an. `currency_code` bestimmt die erforderliche Anzahl von Dezimalstellen, falls vorhanden. |

### `tax` Attribute

Das Objekt `tax` enthält die folgenden Attribute:

| Attribut | Datentyp | Beschreibung |
| --- | --- | --- |
| `currency_code` | Zeichenfolge! | Der [dreistellige ISO-4217-Währungscode](https://developer.paypal.com/api/codes/currency), der die Währung angibt. |
| `value` | Zeichenfolge! | Gibt den Wert des Elements an. Hängt von jedem `currency_code` für die erforderliche Anzahl von Dezimalstellen ab. |

### `upc` Attribute

Das Objekt `upc` enthält die folgenden Attribute:

| Attribut | Datentyp | Beschreibung |
| --- | --- | --- |
| `type` | Zeichenfolge! | Der UPC-Typ. |
| `code` | Zeichenfolge! | Der UPC-Produktcode des Artikels. |

+++Beispiel für Zeileneinträge

```json
{
    "name": "Crown Summit Backpack - 1",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD"
        "value": "3.13"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
},
{
    "name": "Crown Summit Backpack - 2",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD",
        "value": "3.14"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
}
```

+++

Weitere Informationen zu diesen Feldern und deren Einschränkungen finden Sie in der [PayPal-Entwicklerdokumentation zu Zeileneinträgen](https://developer.paypal.com/api/orders/v2/definitions/line_item){target=_blank}.

## Zeileneinträge verwalten

Adobe Commerce [berechnet die Steuer auf der Grundlage des Gesamtbetrags für jede Zeile](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/taxes/taxes#warning-messages){target=_blank}, was zu Rundungsproblemen führen kann, wenn mehrere Mengen desselben Artikels bestellt werden oder wenn im Katalog steuerinklusive Preise angezeigt werden. In solchen Fällen kann die Gesamtmenge in zwei Zeilen aufgeteilt werden, aber die Menge entspricht der Gesamtzahl der bestellten Artikel.

> Beispiel für Zeileneinträge mit Rundungsproblemen in der Ansicht „Händler-Dashboard“

![Ansicht der Zeilenelemente](assets/line-items-example.png){width="600" zoomable="yes"}

+++Wie Adobe Commerce ein Rundungsproblem in Zeileneinträgen berechnet

Zeileneinträge für [!DNL Payment Services] lösen dieses Rundungsproblem, sodass der Wert für `unit_amount` oder `unit_tax` dem Gesamtbetrag für die Bestellung entspricht. Ein Artikel kann zur Lösung dieses Rundungsproblems in zwei Zeilen aufgeteilt werden:

* Wenn das Rundungsproblem für `unit_amount` auftritt, sieht der Händler einen Preisunterschied bei dieser zusätzlichen Zeile.
* Wenn das Rundungsproblem bei `unit_tax` auftritt, wird kein Unterschied bei den einzelnen Zeileneinträgen angezeigt, da `tax` nicht im Raster, sondern nur als Summe am unteren Rand angezeigt wird.

+++
