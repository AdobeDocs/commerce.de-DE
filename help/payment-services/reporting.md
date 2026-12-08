---
title: Berichterstellung
description: Verwenden Sie den Bericht [!DNL Payment Services] Transaktionen im Admin, um Autorisierungsraten, Transaktionsergebnisse, Antwort-Codes und Trends in Adobe Commerce in Cloud-, On-Premise- und SaaS-Bereitstellungen zu überprüfen.
role: User
level: Intermediate
exl-id: dd1d80f9-5983-4181-91aa-971522eb56fa
TQID: https://experienceleague.adobe.com/G4EOSDBdBepDJG0HyuCcQlq3-megOqpOGzSbEEnT1jc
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
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '1435'
ht-degree: 0%
---
# Berichterstellung

[!DNL Payment Services] für [!DNL Adobe Commerce] und [!DNL Magento Open Source] bietet Ihnen umfassende Berichte, damit Sie einen klaren Überblick über die Transaktionen, Bestellungen und Zahlungen Ihres Geschäfts erhalten.

![Transaktionsbericht](assets/transactions-report.png){width="700" zoomable="yes"}

Der Transaktionsbericht bietet Einblicke in die Autorisierungsraten von Transaktionen und negative Transaktionstrends, sodass Sie den Status Ihres Stores effektiv überwachen und Transaktionsprobleme vorab identifizieren und beheben können.

Sehen Sie sich einzelne Transaktionen für Bestellungen an, die in der Storefront aufgegeben werden, sowie deren Zahlungsmethoden, Ergebnis, Zahlungsantwortcodes und mehr.

Die im Transaktionsbericht enthaltenen Informationen sind nur für die Verwendung durch Händler vorgesehen. Geben Sie diese Informationen nicht an Kunden oder andere potenzielle Betrüger weiter. Transaktionsinformationen können verwendet werden, um Sicherheitsprüfungen zu umgehen oder Bestellungen aufzugeben, die zu Rückbelastungen führen.

Sie können den Transaktionsbericht im CSV-Dateiformat herunterladen, um ihn in bestehender Buchhaltungs- oder Auftragsverwaltungssoftware zu verwenden.

>[!NOTE]
>
> Sie können keine Finanzberichte anzeigen, wenn Sie [den Live-Modus](production.md#enable-live-payments) für [!DNL Payment Services] nicht integriert und aktiviert haben.

## Ansicht der Transaktionsberichte

Die Berichtsansicht „Transaktionen“ ist in der Ansicht „Transaktionen“ von Payment Services verfügbar. Es enthält alle verfügbaren Informationen über Transaktionen für Ihren Shop/Ihre Geschäfte.

Wechseln Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**, um die detaillierte Berichtsansicht für tabellarische Transaktionen anzuzeigen. Von **[!UICONTROL Home]**&#x200B;können Sie auch **[!UICONTROL View Report]**&#x200B;unter **[!UICONTROL Transactions]**&#x200B;in [!DNL Adobe Commerce as a Cloud Service] und [!DNL Adobe Commerce Optimizer] auswählen.

>[!BEGINTABS]

>[!TAB Adobe Commerce in der Cloud und lokal]

![Berichtsansicht für Transaktionen](assets/transactions-report-view.png){width="800" zoomable="yes"}

>[!TAB Adobe Commerce as a Cloud Service und Commerce Optimizer]

Bei diesen SaaS-Bereitstellungen entspricht der tabellarische Transaktionsbericht im Dashboard den in diesem Thema beschriebenen Funktionen (Filter, Spalten, Datenquelle, Downloads usw.). Breadcrumbs zeigen **[!UICONTROL Home]** > **[!UICONTROL Transactions]**, und das Raster enthält Spalten wie **[!UICONTROL Order ID]**, **[!UICONTROL PayPal Transaction ID]**, **[!UICONTROL Customer ID]**, **[!UICONTROL Transaction Date]**, **[!UICONTROL Payment Method]**, **[!UICONTROL Payment Detail]**, **[!UICONTROL Card Last Four]**, **[!UICONTROL Result]** und **[!UICONTROL Response Code]**.

![Ansicht des Transaktionsberichts zu SaaS](assets/transactions-report-view-saas.png){width="800" zoomable="yes"}

>[!NOTE]
>
>Das SaaS-[!DNL Payment Services]-Dashboard enthält nicht jeden Bericht oder Startpunkt, der für Adobe Commerce in der Cloud und lokal angezeigt wird. Unter [[!DNL Payment Services] Startseite](payments-home.md) finden Sie Informationen dazu, was pro Bereitstellung verfügbar ist.

>[!ENDTABS]

Sie können diese Ansicht gemäß den Abschnitten in diesem Thema so konfigurieren, dass die Daten, die angezeigt werden sollen, am besten dargestellt werden.

In diesem Bericht werden verknüpfte Commerce-Auftrags- und PayPal-Transaktions-IDs, Transaktionsbeträge, Zahlungsmethoden pro Transaktion und mehr angezeigt.

Nicht alle Zahlungsmethoden bieten die gleiche Granularität von Informationen. Kreditkartentransaktionen geben beispielsweise die Antwort-, AVS- und CCV-Codes sowie die letzten vier Ziffern der Karte im Transaktionsbericht an. Bei den PayPal-Zahlungstasten ist dies nicht der Fall.

Sie können [Transaktionen](#download-transactions) im CSV-Dateiformat herunterladen, um sie in bestehender Buchhaltungs- oder Auftragsverwaltungssoftware zu verwenden.

>[!WARNING]
>
> Der Transaktionsbericht enthält keine Erfassung, die außerhalb von [!DNL Payment Services] vorgenommen wurde.

### Select-Datenquelle

In der Berichtsansicht „Transaktionen“ können Sie die Datenquelle **[!UICONTROL Live]** oder **[!UICONTROL Sandbox]** auswählen, für die Sie Berichtsergebnisse anzeigen möchten.

![Auswahl von Datenquellen](assets/datasource.png){width="300" zoomable="yes"}

Wenn _[!UICONTROL Live]_&#x200B;die ausgewählte Datenquelle ist, können Sie Berichtsinformationen für Ihre Stores anzeigen, die [!DNL Payment Services] im Produktionsmodus verwenden. Wenn&#x200B;_[!UICONTROL Sandbox]_ die ausgewählte Datenquelle ist, können Berichtsinformationen für Ihren Sandbox-Modus angezeigt werden.

Die Auswahl von Datenquellen funktioniert wie folgt:

* Wenn Sie keine Stores haben, die [!DNL Payment Services] im Produktionsmodus verwenden, ist für die Datenquellenauswahl standardmäßig _[!UICONTROL Sandbox]_&#x200B;eingestellt.
* Wenn Sie über Stores (einen oder mehrere) verfügen, die [!DNL Payment Services] im Produktionsmodus verwenden, ist für die Datenquellenauswahl standardmäßig _[!UICONTROL Live]_&#x200B;festgelegt.
* Berichtsexporte berücksichtigen immer die Auswahl der Datenquelle.

Datenquelle für Ihren Bericht [!UICONTROL Transactions] auswählen:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf **[!UICONTROL Data source]** und wählen Sie **[!UICONTROL Live]** oder **[!UICONTROL Sandbox]**.

   Die Berichtsergebnisse werden basierend auf der ausgewählten Datenquelle neu generiert.

### Anpassen des Zeitrahmens für Daten

In der Berichtsansicht Transaktionen können Sie den Zeitrahmen der Transaktionen, die Sie anzeigen möchten, anpassen, indem Sie bestimmte Daten auswählen. Standardmäßig werden 30 Tage Transaktionen im Raster angezeigt.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf den Kalenderauswahlfilter **[!UICONTROL Transaction dates]**.
1. Wählen Sie den entsprechenden Datumsbereich aus.
1. Zeigt die Transaktionen für die angegebenen Daten im Raster an.

### Berichtinformationen filtern

In der Berichtsansicht Transaktionen können Sie die anzuzeigenden Statusergebnisse filtern, indem Sie Filterkriterien auswählen.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf die Auswahl **[!UICONTROL Filter]**.
1. Schalten Sie die _[!UICONTROL Transaction Result]_&#x200B;Optionen ein, um Berichtsergebnisse nur für ausgewählte Auftragstransaktionen anzuzeigen.
1. Schalten Sie die _[!UICONTROL Payment Method]_-Optionen ein, um Berichtsergebnisse für den für die Transaktion verwendeten Zahlungstyp anzuzeigen.
1. Schalten Sie die _[!UICONTROL Payment Detail]_-Optionen um, um zusätzliche Informationen für die verwendete Zahlungsart anzuzeigen, sofern verfügbar.
1. Geben Sie einen _Min. Bestellbetrag_ oder _Max. Bestellbetrag_ ein, um die Berichtsergebnisse innerhalb dieses Bestellbetragsbereichs anzuzeigen.
1. Eine _[!UICONTROL Order ID]_&#x200B;eingeben, um nach einer bestimmten Transaktion zu suchen.
1. Einführung in _[!UICONTROL Card Last Four]_, um nach einer bestimmten Kredit- oder Debitkarte zu suchen.
1. Geben Sie eine _[!UICONTROL Customer ID]_&#x200B;ein, um alle Transaktionen eines bestimmten Kunden anzuzeigen.
1. Geben Sie _[!UICONTROL Customer Email]_&#x200B;ein, um Transaktionen für diese E-Mail zu filtern.
1. Klicken Sie auf **[!UICONTROL Hide filters]**, um den Filter auszublenden.

### Spalten ein- und ausblenden

Der Transaktionsbericht zeigt standardmäßig alle verfügbaren Informationsspalten an. Sie können jedoch anpassen, welche Spalten in Ihrem Bericht angezeigt werden.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf das Symbol **[!UICONTROL Column settings]** Symbol ![Spalteneinstellungen](assets/column-settings.png){width="20" zoomable="yes"}.
1. Um anzupassen, welche Spalten im Bericht angezeigt werden, aktivieren oder deaktivieren Sie die Spalten in der Liste.

   Der Transaktionsbericht zeigt sofort alle Änderungen an, die Sie im Menü Spalteneinstellungen vorgenommen haben. Die Spaltenvoreinstellungen werden gespeichert und bleiben wirksam, wenn Sie die Berichtsansicht verlassen.

### Berichtsdaten aktualisieren

Die Berichtsansicht Transaktionen zeigt einen Zeitstempel _[!UICONTROL Last updated]_&#x200B;an, der das letzte Mal anzeigt, dass die Berichtsinformationen aktualisiert wurden. Standardmäßig werden die Daten des Transaktionsberichts alle drei Stunden automatisch aktualisiert.

Sie können auch manuell eine Aktualisierung der Berichtsdaten erzwingen, um die aktuellsten Berichtsinformationen anzuzeigen.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf das Symbol _Aktualisieren_ (![Aktualisierungssymbol](assets/refresh-button-med.png){width="20" zoomable="yes"}).

   Die Daten des Transaktionsberichts werden aktualisiert, eine *[!UICONTROL Update complete]*-Bestätigung wird angezeigt, und die neuesten Informationen sind im Raster vorhanden.

### Transaktionen herunterladen

Sie können eine CSV-Datei herunterladen, in der alle Transaktionen im Raster der Transaktionsansicht sichtbar sind, unabhängig davon, ob Sie die standardmäßige 30-Tage-Transaktionsansicht oder einen benutzerdefinierten Zeitrahmen anzeigen.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > **[!UICONTROL Transactions]**.
1. Wenn Sie Transaktionen für einen anderen Zeitraum als die letzten 30 Tage anzeigen möchten, [passen Sie den Datumsbereich-Zeitrahmen für Ihre Status an](#customize-dates-timeframe).
1. Klicken Sie auf das Symbol _Herunterladen_ ![Herunterladen](assets/icon-download.png){width="20" zoomable="yes"}.

Ihre Transaktionen werden im CSV-Format heruntergeladen.

### Spaltenbeschreibungen

Transaktionsberichte enthalten die folgenden Informationen.

| Spalte | Beschreibung |
| ------------ | -------------------- |
| [!UICONTROL Order ID] | Commerce-Auftrags-ID (enthält nur Werte für erfolgreiche Transaktionen und ist leer für abgelehnte Transaktionen)<br> <br>Klicken Sie auf die ID, um die zugehörigen [Bestellinformationen](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/order-management/orders/orders){target="_blank"} anzuzeigen. |
| [!UICONTROL PayPal Transaction ID] | Transaktions-ID vom Zahlungsdienstleister; enthält nur Werte für erfolgreiche Transaktionen und einen Bindestrich für abgelehnte Transaktionen. Sie können auf diese ID klicken, um auf die Seite mit den PayPal-Transaktionsdetails zuzugreifen. |
| [!UICONTROL Customer ID] | Commerce-Kunden-ID einer Bestellung<br> <br>Weitere Informationen finden Sie unter [Kundeninformationen](https://experienceleague.adobe.com/de/docs/commerce-admin/customers/customer-accounts/account-create){target="_blank"}. |
| [!UICONTROL Transaction Date] | Zeitstempel des Transaktionsdatums |
| [!UICONTROL Payment Method] | Art der Zahlung, die für die Transaktion verwendet wird, mit Informationen über Marke und Kartentyp. Siehe [Kartentypen](https://developer.paypal.com/api/orders/v2/definitions/card_type) für weitere Informationen; verfügbar für Payment Services-Versionen 1.6.0 und höher |
| [!UICONTROL Payment Detail] | Enthält zusätzliche Informationen zur Art der Zahlung, die für die Transaktion verwendet wird, sofern verfügbar. |
| [!UICONTROL Card Last Four] | Letzte vier Stellen der für die Transaktion verwendeten Kredit- oder Debitkarten |
| [!UICONTROL Result] | Das Ergebnis der Transaktion—*[!UICONTROL OK]* (erfolgreiche Transaktion), *[!UICONTROL Rejected by Payment Provider]* (von PayPal abgelehnt), *[!UICONTROL Rejected by Bank]* (von der Bank, die die Karte ausgegeben hat, abgelehnt) |
| [!UICONTROL Response Code] | Fehler-Code, der den Ablehnungsgrund vom Zahlungsanbieter oder von der Bank angibt. Siehe Liste möglicher Antwort-Codes und Beschreibungen für den Status [`Rejected by Bank` &#x200B;](https://developer.paypal.com/api/orders/v2/definitions/processor_response) und den Status [`Rejected by Payment Provider`](https://developer.paypal.com/api/orders/v2/error-messages). |
| [!UICONTROL AVS Code] | Adressverifizierungs-Service-Code; die Antwortinformationen des Prozessors für Zahlungsanfragen. Siehe [Liste möglicher Codes und Beschreibungen](https://developer.paypal.com/api/orders/v2/definitions/processor_response) für weitere Informationen. |
| [!UICONTROL CVV Code] | Kartenprüfwert-Code für Kredit- und Debitkarten; siehe [Liste möglicher Codes und Beschreibungen](https://developer.paypal.com/api/orders/v2/definitions/processor_response) für weitere Informationen. |
| [!UICONTROL Amount] | Bestellbetrag der Transaktion |
| [!UICONTROL Currency] | Für Bestellung in Transaktion verwendete Währung |
| [!UICONTROL Type] | [Zahlungsaktion](../payment-services/production.md#set-payment-services-as-payment-method) für Transaktion—`Authorize` oder `Authorize and Capture` |

### Fehlerantwort-Codes

Die Spalte _Antwort-Code_ zeigt einen bestimmten Fehler- oder Erfolgs-Code im Zusammenhang mit der Transaktion an. Zu den häufigen Fehlercodes, die angezeigt werden, gehören:

* `PAYMENT_DENIED` - Die Transaktion wurde von PayPal abgelehnt, da der Verdacht auf Betrug bestand.
* `INTERNAL_SERVER_ERROR` - Transaktion wurde von PayPal abgelehnt und führte zu einem PayPal-Server-Fehler. Die Transaktion kann wiederholt werden.
* `INSTRUMENT_DECLINED` - Der Kunde wurde von PayPal pro ausgewählter Zahlungsmethode abgelehnt. Die Transaktion kann mit einer anderen Zahlungsmethode wiederholt werden.
* `9500` - Die Transaktion wurde von der zugehörigen Bank abgelehnt, da der Verdacht auf Betrug bestand.
* `5120` - Die Transaktion wurde von der zugehörigen Bank abgelehnt, da der Kunde nicht über ausreichende Mittel für die Zahlung verfügte.
* `5650` - Die Transaktion wurde von der zugehörigen Bank abgelehnt, da die Bank eine starke Kundenauthentifizierung erfordert ([3DS](security.md#3ds)).

Detaillierte Fehler-Antwort-Codes für fehlgeschlagene Transaktionen sind für Transaktionen verfügbar, die neuer als der 1. Juni 2023 sind. Daten eines Teilberichts werden für Transaktionen angezeigt, die vor dem 1. Juni 2023 stattgefunden haben.
