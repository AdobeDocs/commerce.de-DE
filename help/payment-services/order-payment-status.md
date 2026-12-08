---
title: Bericht zum Status der Bestellzahlung
description: Verwenden Sie den Bericht zum Zahlungsstatus von Bestellungen, um den Zahlungsstatus Ihrer Bestellungen einsehen und mögliche Probleme identifizieren zu können.
role: User
level: Intermediate
exl-id: 192e47b9-d52b-4dcf-a720-38459156fda4
feature: Payments, Checkout, Orders, Paas, Saas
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
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '2255'
ht-degree: 0%
---
# Bericht zum Status der Bestellzahlung

[!DNL Payment Services] für [!DNL Adobe Commerce] und [!DNL Magento Open Source] bietet Ihnen umfassende Berichte, damit Sie einen klaren Überblick über [Transaktionen](reporting.md), Bestellungen und Zahlungen Ihres Stores erhalten.

>[!NOTE]
>
>Die folgenden Ansichten zum Status der Bestellzahlung sind ab [!DNL Payment Services] **[!UICONTROL Home]** in Adobe Commerce on Cloud und On-Premise verfügbar. Sie werden im Dashboard [!DNL Payment Services] für [!DNL Adobe Commerce as a Cloud Service] oder [!DNL Adobe Commerce Optimizer] nicht angezeigt. Siehe [[!DNL Payment Services] Startseite](payments-home.md).

Es gibt zwei verfügbare Berichtsansichten zum Zahlungsstatus von Bestellungen, mit denen Sie den Zahlungsstatus Ihrer Bestellungen schnell anzeigen können:

* **[Visualisierungsansicht für den Status der Bestellzahlung](#order-payment-status-data-visualization-view)**: Das Diagramm ist auf der Zahlungsdienste-Startseite verfügbar und stellt die aggregierten Zahlungsstatus pro Tag in der Berichtsansicht zum Status der Bestellzahlung dar
* **[Berichtsansicht zum Status der Bestellzahlung](#order-payment-status-report-view)**—Bericht verfügbar im Status der Bestellzahlung, der detaillierte Zahlungs-, Rechnungs-, Versand-, Rückerstattungs- und Streitfallstatus für alle Transaktionen anzeigt

Mithilfe der Statusansichten für die Bestellzahlung können Sie leicht erkennen, wo sich eine bestimmte Bestellung innerhalb des Order-to-Cash-Prozessflusses befindet. Diese Berichte ermöglichen es Ihnen, Bestellungen anhand ihres Zahlungsstatus und Zahlungsdatums schnell anzuzeigen und potenzielle Probleme zu identifizieren.

Sie können [Status der Bestellzahlung](#download-order-payment-statuses) im .csv-Dateiformat herunterladen, um sie in bestehender Buchhaltungs- oder Auftragsverwaltungssoftware zu verwenden.

>[!NOTE]
>
>Sie können keine Finanzberichte anzeigen, wenn Sie [den Live-Modus](production.md#enable-live-payments) für [!DNL Payment Services] nicht integriert und aktiviert haben.

## Visualisierungsansicht für Zahlungsstatus der Bestellung

Die Datenvisualisierungsansicht für den Status der Bestellzahlung ist auf der Zahlungsdienste-Startseite verfügbar. Es ist eine visuelle Darstellung der aggregierten Zahlungsstatus pro Tag aus der detaillierten tabellarischen Berichtsansicht [Status der Bestellzahlung](#order-payment-status-report-view).

Wechseln Sie in der Seitenleiste _Admin_ zu **Verkauf** > **Zahlungs-Services** > _Bestellungen_, um die Datenvisualisierung [Diagramm der Zahlungsstatus](#statuses-information) anzuzeigen.

![Visualisierung der Auszahlungsdaten im Administrator](assets/orderpayment-dataviz.png){width="800" zoomable="yes"}

Klicken Sie auf **[!UICONTROL View Report]**, um zur detaillierten tabellarischen Berichtsansicht [Bestellzahlungsstatus](#order-payment-status-report-view) zu navigieren.

### Anpassen des Zeitrahmens für Status

Standardmäßig werden 30 Tage Zahlungsstatus angezeigt.

In der Visualisierungsansicht für den Zahlungsstatus der Bestellung können Sie den Zeitrahmen für die Zahlungsstatus, die Sie anzeigen möchten, anpassen, indem Sie einen Datumsbereich auswählen:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**. Die Datenvisualisierungsansicht für den Status der Bestellzahlung ist im Abschnitt _Bestellungen_ sichtbar.
1. Klicken Sie auf den Auswahlfilter **[!UICONTROL Range]**.
1. Wählen Sie den entsprechenden Datumsbereich aus - 30 Tage, 15 Tage oder 7 Tage.
1. Statusinformationen für die angegebenen Daten anzeigen.

### Statusinformationen

Die Zahlungsstatus für einen ausgewählten Datumsbereich werden links neben der Datenvisualisierungsansicht für den Zahlungsstatus der Bestellung angezeigt. Die Datumsangaben für den ausgewählten Datumsbereich werden unten in der Ansicht angezeigt. Wenn zu einem bestimmten Datum keine Bestellungen vorhanden waren, wird dieses Datum nicht angezeigt.

Die Datenvisualisierungsansicht für den Status der Bestellzahlung enthält die folgenden Informationen.

| Daten | Beschreibung |
| ------------ | -------------------- |
| [!UICONTROL Orders] | Betragsbereich für Bestellungen im angegebenen Zeitrahmen; Daten auf der Y-Achse (links) |
| Datumsbereich | Datumsbereich für den angegebenen Zeitrahmen; Daten auf der X-Achse (unten) |
| Zugelassen | Bestellung genehmigt |
| Erfassung angefordert | Erfassung für Bestellung angefordert |
| Erfassung bestätigt | Auftragserfassung abgeschlossen |
| Teilweise Erfassung | Teilweise erfasste Bestellung |
| Erfassung fehlgeschlagen | Auftragserfassung fehlgeschlagen |
| annulliert | Bestellung storniert |

## Berichtsansicht zum Status der Bestellzahlung

Die Berichtsansicht zum Status der Bestellzahlung ist in der Startansicht von Payment Services verfügbar. Es enthält detaillierte Status - Zahlung, Fakturierung, Versand, Rückerstattung, Streitigkeiten und mehr - für alle Transaktionen.

Wechseln Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**, um die detaillierte Berichtsansicht zum tabellarischen Status der Bestellzahlung anzuzeigen.

![Zahlungsstatustransaktionen in der Admin bestellen](assets/orders-report-data.png){width="800" zoomable="yes"}

Sie können diese Ansicht gemäß den Abschnitten in diesem Thema so konfigurieren, dass die Daten, die angezeigt werden sollen, am besten dargestellt werden.

Sie können [Auszahlungstransaktionen](#download-order-payment-statuses) im .csv-Dateiformat herunterladen, um sie in bestehender Buchhaltungs- oder Auftragsverwaltungssoftware zu verwenden.

>[!NOTE]
>
>Die in dieser Tabelle angezeigten Daten werden standardmäßig in absteigender Reihenfolge (`DESC`) mithilfe von `TRANS DATE` sortiert. `TRANS DATE` ist das Datum und die Uhrzeit, zu der die Transaktion initiiert wurde.

### Aktualisierungen des Zahlungsstatus

Bestimmte Zahlungsmethoden erfordern einen bestimmten Zeitraum, um die Zahlung zu erfassen. [!DNL Payment Services] erkennt jetzt den Status „Ausstehend“ einer Zahlungstransaktion in einer Bestellung durch:

* `pending capture` Transaktionen werden synchron erkannt
* Asynchrone Überwachung von `pending capture` Transaktionen

>[!NOTE]
>
>Die Erkennung der ausstehenden Status von Zahlungsvorgängen in einer Bestellung verhindert, dass Bestellungen versehentlich versendet werden, wenn die Zahlung noch nicht eingegangen ist. Dies kann bei E-Check- und PayPal-Transaktionen auftreten.

#### Synchrone Erkennung ausstehender Erfassungstransaktionen

Erkennen Sie erfasste Transaktionen automatisch in einem `Pending`-Status und verhindern Sie, dass Bestellungen einen `Processing`-Status erhalten, wenn eine solche Transaktion erkannt wird.

Während des Kunden-Checkouts oder wenn ein Administrator eine Rechnung für eine zuvor autorisierte Zahlung erstellt, erkennt [!DNL Payment Services] automatisch Erfassungstransaktionen mit dem Status `Pending` und wechselt die entsprechenden Bestellungen in den Status `Payment Review`.

#### Asynchrone Überwachung ausstehender Erfassungstransaktionen

Erkennen, wann eine ausstehende Erfassungstransaktion in den Status `Completed` wechselt, damit Händler die Verarbeitung der betroffenen Bestellung fortsetzen können.

>[!NOTE]
>
>Die asynchrone Überwachung ist standardmäßig deaktiviert. Wenn diese Option deaktiviert ist, werden Bestellungen mit einer `Pending`-Erfassungstransaktion nicht automatisch nach `Payment Review` verschoben. Um dieses Verhalten zu aktivieren, aktivieren Sie die asynchrone Überwachung, indem Sie die folgenden Schritte ausführen.

Asynchrone Überwachung aktivieren: nur [!BADGE PaaS]{type=Informative tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."}

1. Aktivieren Sie die Einstellung `async_status_updates`. Da diese Einstellung in Admin nicht verfügbar ist, aktivieren Sie sie über die Befehlszeile:

   ```bash
   bin/magento config:set payment/payment_services/async_status_updates 1
   ```

1. Aktivieren und planen Sie den Cron-Auftrag `sync_order_payment_status`, damit Statusaktualisierungen automatisch abgerufen werden. Siehe [Cron-Aufträge konfigurieren](https://experienceleague.adobe.com/de/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs).

Sobald die Einstellung und der Cron-Auftrag aktiviert sind, wird der Cron-Auftrag alle 10 Minuten ausgeführt, um Aktualisierungen für Bestellungen mit dem Status `Payment Review` abzurufen. Nach der Einrichtung ist im Normalbetrieb keine weitere Aktion des Händlers erforderlich.


Händler können den aktualisierten Zahlungsstatus über die Berichtsansicht „Bestellzahlungsstatus“ überprüfen.

### Im Bericht verwendete Daten

[!DNL Payment Services] verwendet Bestelldaten und kombiniert sie mit aggregierten Zahlungsdaten aus anderen Quellen (einschließlich PayPal), um aussagekräftige und äußerst nützliche Berichte bereitzustellen.

Bestelldaten werden exportiert und im Zahlungsdienst gespeichert. Wenn Sie [den Bestellstatus ändern oder hinzufügen](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/order-management/orders/order-status#custom-order-status) oder [eine Store-Ansicht bearbeiten](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/site-store/store-views#edit-a-store-view), [store](https://experienceleague.adobe.com/de/docs/commerce-admin/start/setup/store-details#store-information) oder den Website-Namen, werden diese Daten mit Zahlungsdaten kombiniert und der Bericht zum Status der Bestellzahlung wird mit den kombinierten Informationen ausgefüllt.

Dieser Prozess umfasst zwei Schritte:

1. Der Index wird für die Daten entweder `ON SAVE` (jedes Mal, wenn Bestellinformationen oder Speicherinformationen geändert werden) oder `BY SCHEDULE` (nach einem vorkonfigurierten Cron-Zeitplan) geändert, je nachdem, wie er in der [Indexverwaltung](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/tools/index-management) in der Admin konfiguriert ist.

   Standardmäßig erfolgt die Datenindizierung `ON SAVE`. Das bedeutet, dass der Neuindizierungsprozess sofort ausgeführt wird, wenn sich etwas in der Bestellung, im Bestellstatus, in der Store-Ansicht, im Store oder auf der Website ändert.

1. Die indizierten Daten werden an den Zahlungsdienst gesendet, der dann in den Bericht zum Status der Bestellzahlung eingefügt wird.

Die einzigen Daten, die zu Berichtszwecken exportiert und sortiert werden, sind Daten, die vom Bericht „Zahlungsstatus für Bestellungen“ verwendet werden.

>[!NOTE]
>
>Die in dieser Tabelle angezeigten Daten werden standardmäßig in absteigender Reihenfolge (`DESC`) mithilfe von `ORDER DATE` sortiert. `ORDER DATE` ist der Datums-/Zeitstempel, an dem die Bestellung erstellt wurde.

#### Konfigurieren des Datenexports

Obwohl die Neuindizierung standardmäßig im Modus `ON SAVE` erfolgt, wird empfohlen, die Indizierung im Modus `BY SCHEDULE` durchzuführen. Der `BY SCHEDULE`-Index wird nach einem Cron-Zeitplan von einer Minute ausgeführt, und alle geänderten Daten werden innerhalb von zwei Minuten nach einer Datenänderung in Ihrem Bestellstatusbericht angezeigt. Diese geplante Neuindizierung hilft Ihnen, die Belastung Ihres Geschäfts zu reduzieren, insbesondere wenn Sie eine große Menge an eingehenden Bestellungen haben, da sie nach einem Zeitplan erfolgt (nicht bei jeder Bestellung).

Sie können den Indexmodus—`ON SAVE` oder `BY SCHEDULE`—[&#x200B; im Administrator](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/tools/index-management#change-the-index-mode) ändern.

Informationen zum Konfigurieren des Datenexports finden Sie unter [Befehlszeilenkonfiguration](configure-cli.md#configure-data-export).

### Select-Datenquelle

In der Berichtsansicht zum Status der Bestellzahlung können Sie die Datenquelle -**[!UICONTROL Live]** _ oder **[!UICONTROL Sandbox]** - auswählen, für die Sie Berichtsergebnisse anzeigen möchten.

![Auswahl von Datenquellen](assets/datasource.png){width="300" zoomable="yes"}

Wenn _[!UICONTROL Live]_&#x200B;die ausgewählte Datenquelle ist, können Sie Berichtsinformationen für Ihre Stores anzeigen, die [!DNL Payment Services] im Produktionsmodus verwenden. Wenn&#x200B;_[!UICONTROL Sandbox]_ die ausgewählte Datenquelle ist, können Berichtsinformationen für den Sandbox-Modus angezeigt werden.

Die Auswahl von Datenquellen funktioniert wie folgt:

* Wenn Sie keine Stores haben, die [!DNL Payment Services] im Live-Modus verwenden, ist für die Datenquellenauswahl standardmäßig _[!UICONTROL Sandbox]_&#x200B;eingestellt.
* Wenn Sie Stores (einen oder mehrere) haben, die [!DNL Payment Services] im Live-Modus verwenden, ist für die Datenquellenauswahl standardmäßig _[!UICONTROL Live]_&#x200B;eingestellt.
* Berichtsexporte berücksichtigen immer die Auswahl der Datenquelle.

Datenquelle für Ihren Bericht [!UICONTROL Order Payment Status] auswählen:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > **[!UICONTROL Orders]** > **[!UICONTROL View Report]**.
1. Klicken Sie auf den Auswahlfilter _[!UICONTROL Data source]_&#x200B;und wählen Sie **[!UICONTROL Live]**&#x200B;oder **[!UICONTROL Sandbox]**&#x200B;aus.

   Die Berichtsergebnisse werden basierend auf der ausgewählten Datenquelle neu generiert.

### Zeitrahmen für Bestelldaten anpassen

In der Berichtsansicht zum Status von Bestellungen können Sie den Zeitrahmen der Statusergebnisse anpassen, die Sie anzeigen möchten, indem Sie bestimmte Daten auswählen. Standardmäßig werden 30 Tage Zahlungsstatus im Raster angezeigt.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf den Kalenderauswahlfilter _[!UICONTROL Order dates]_.
1. Wählen Sie den entsprechenden Datumsbereich aus.
1. Zeigen Sie die Status der Bestellzahlungen für Ihre angegebenen Daten im Raster an.

### Berichtinformationen filtern

In der Berichtsansicht zum Status der Bestellzahlung können Sie die anzuzeigenden Statusergebnisse filtern, indem Sie Filterkriterien auswählen.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf die Auswahl **[!UICONTROL Filter]**.
1. Schalten Sie die _Zahlungsstatus_-Optionen ein, um Berichtsergebnisse nur für ausgewählte Zahlungsstatus anzuzeigen.
1. Berichtsergebnisse innerhalb eines Bereichs für Bestellbeträge anzeigen, indem Sie einen _[!UICONTROL Min Order Amount]_&#x200B;oder _[!UICONTROL Max Order Amount_] eingeben.
1. Klicken Sie auf **[!UICONTROL Hide filters]**, um den Filter auszublenden.

### Spalten ein- und ausblenden

Die Auswertung „Zahlungsstatus der Bestellung“ zeigt standardmäßig alle verfügbaren Spalten mit Informationen an. Sie können jedoch anpassen, welche Spalten in Ihrem Bericht angezeigt werden.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf das Symbol _Spalteneinstellungen_ (![Symbol für Spalteneinstellungen](assets/column-settings.png){width="20" zoomable="yes"}).
1. Um anzupassen, welche Spalten im Bericht angezeigt werden, aktivieren oder deaktivieren Sie die Spalten in der Liste.

   Der Bericht zum Status der Bestellzahlung zeigt sofort alle Änderungen an, die Sie im Menü Spalteneinstellungen vorgenommen haben. Die Spaltenvoreinstellungen werden gespeichert und bleiben wirksam, wenn Sie die Berichtsansicht verlassen.

### Anzeigen von Status

Die Berichtsansicht „Bestellzahlungsstatus“ zeigt umfassende Zahlungsstatusinformationen für jede Bestellung an.

Standardmäßig werden 30 Tage Zahlungsstatus im Raster angezeigt.

Scrollen Sie nach links und rechts, um [Informationen zum Bestellzahlungsstatus](#column-descriptions) anzuzeigen, einschließlich Bestelldatum, autorisiertem Datum, Fakturierung, Versand, Zahlungsstatus und mehr.

Die Anzahl der Zeilen, die bei einer Suche zurückgegeben oder standardmäßig in den Status von 30 Tagen für die Bestellzahlung angezeigt werden, wird über dem Ansichtsraster für den Status der Bestellzahlung zusammen mit dem Auswahlfilter für den Bestelldatums-Kalender angezeigt.

#### Lohnstatus

Die Spalte Zahlungsstatus zeigt den aktuellen Status für jede Zahlung an. Eine `Capture failed`-Zahlung zeigt einen roten Warnstatus und eine `Voided`-Zahlung einen grauen Warnstatus an.

#### Erstattungsstatus

Die Spalte Erstattungsstatus zeigt den aktuellen Status für jede Erstattung an. Eine `Capture failed`-Zahlung zeigt einen roten Warnstatus und eine `Voided`-Zahlung einen grauen Warnstatus an.

### Berichtsdaten aktualisieren

Die Berichtsansicht zum Status der Bestellzahlung zeigt einen Zeitstempel _[!UICONTROL Last updated]_&#x200B;an, der das letzte Mal anzeigt, dass die Berichtsinformationen aktualisiert wurden. Standardmäßig werden die Berichtsdaten zum Status der Bestellzahlung alle drei Stunden automatisch aktualisiert.

Sie können auch manuell eine Aktualisierung der Berichtsdaten zum Status der Bestellzahlung erzwingen, um die aktuellsten Berichtsinformationen anzuzeigen.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf das Symbol _Aktualisieren_ (![Aktualisierungssymbol](assets/refresh-button-med.png){width="20" zoomable="yes"}).

   Die Berichtsdaten zum Status der Bestellzahlung werden aktualisiert, eine *[!UICONTROL Update complete]*-Bestätigung wird angezeigt, und die neuesten Informationen sind im Raster vorhanden.

### Streitigkeiten anzeigen

Sie können alle Streitigkeiten über die Bestellungen in Ihrem Geschäft anzeigen und zum PayPal-Lösungszentrum navigieren, um entsprechende Maßnahmen zu ergreifen, und zwar über den Bericht zum Status der Bestellzahlung.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Navigieren Sie zu **[!UICONTROL Disputes column]**.
1. Zeigen Sie alle Streitigkeiten für eine bestimmte Bestellung an und sehen Sie sich [den Streitstatus an](#statuses-information).
1. Überprüfen Sie die Details der Streitigkeit über das [PayPal-Lösungszentrum](https://www.paypal.com/us/cshelp/article/what-is-the-resolution-center-help246), indem Sie auf den Link für die Streitigkeit-ID klicken, der mit _PP-D-_ beginnt.
1. bei Bedarf geeignete Maßnahmen in Bezug auf die Streitigkeit zu ergreifen.

   Um Streitigkeiten nach Status zu sortieren, klicken Sie auf die Spaltenüberschrift [!UICONTROL Disputes].

### Zahlungsstatus für Bestellung herunterladen

Sie können eine CSV-Datei herunterladen, deren Status im Ansichtsraster „Zahlungsstatus“ der Bestellung angezeigt werden, unabhängig davon, ob Sie die standardmäßigen Statuswerte von 30 Tagen oder einen benutzerdefinierten Zeitrahmen anzeigen.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Wenn Sie Status für einen anderen Zeitraum als die letzten 30 Tage anzeigen möchten, [passen Sie den Datumsbereich-Zeitrahmen für Ihre Status an](#customize-order-dates-timeframe).
1. Klicken Sie auf das Symbol _Herunterladen_ (![Download-Symbol](assets/icon-download.png){width="20" zoomable="yes"}).

Der Status der Bestellzahlung wird im CSV-Format heruntergeladen.

### Spaltenbeschreibungen

Die Berichte zum Status der Bestellzahlung enthalten die folgenden Informationen.

| Spalte | Beschreibung |
| ------------ | -------------------- |
| [!UICONTROL Order ID] | Commerce-Auftrags-ID<br> <br>Klicken Sie auf die ID, um die zugehörigen [Bestellinformationen](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/order-management/orders/orders){target="_blank"} anzuzeigen. |
| [!UICONTROL Order Date] | Zeitstempel des Bestelldatums |
| [!UICONTROL Authorized Date] | Datum/Zeitstempel der Zahlungsermächtigung |
| [!UICONTROL Order Status] | Aktueller Commerce-[Bestellstatus](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/order-management/orders/order-status){target="_blank"} |
| [!UICONTROL Invoiced] | Rechnungsstatus der Bestellung-*[!UICONTROL No]*, *[!UICONTROL Partial]* oder *[!UICONTROL Yes]* |
| [!UICONTROL Shipped] | Versandstatus der Bestellung—*[!UICONTROL No]*, *[!UICONTROL Partial]* oder *[!UICONTROL Yes]* |
| [!UICONTROL Order Amt] | Gesamtbetrag der Bestellung |
| [!UICONTROL Cur] | Währungstyp des Auftrags |
| [!UICONTROL Pay Status] | Status der Zahlung für einen bestimmten Auftrag |
| [!UICONTROL Paid Amt] | Für eine Bestellung gezahlter Betrag |
| [!UICONTROL Cur] | Währungstyp des für eine Bestellung gezahlten Betrags |
| [!UICONTROL Refund Status] | Status einer Rückerstattung bei einer Bestellung (z. B. Informationen aus Rücksendungen, Rücksendungen und Gutschriften) - *[!UICONTROL Requires refund]*, *[!UICONTROL Refund requested]*, *[!UICONTROL Refunded]*, *[!UICONTROL Refund failed]* oder *[!UICONTROL Voided]* |
| [!UICONTROL Refund Amount] | Summe des zurückerstatteten Betrags für eine Bestellung |
| [!UICONTROL Cur] | Währungstyp des für eine Bestellung zurückgezahlten Betrags |
| [!UICONTROL Disputes] | Status aller Streitigkeiten bei einer Bestellung (Informationen aus Streitigkeiten und Rückbelastungen)—*[!UICONTROL Open]*, *[!UICONTROL Waiting for buyer response]*, *[!UICONTROL Waiting for seller response]*, *[!UICONTROL Under review]*, *[!UICONTROL Resolved]* oder *[!UICONTROL Other]* |
| [!UICONTROL Payment Method] | In der Commerce-Transaktion für eine Bestellung verwendete Zahlungsmethode |
| [!UICONTROL Website] | Website, von der aus die Bestellung aufgegeben wurde |
| [!UICONTROL Store] | Store, aus dem die Bestellung aufgegeben wurde |
| [!UICONTROL Store View] | Store-Ansicht, von der aus die Bestellung aufgegeben wurde |
