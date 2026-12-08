---
title: Bericht zu Auszahlungen
description: Verwenden Sie die Auswertung „Auszahlungen“ für vollständige Transparenz bezüglich des Zahlungsbetrags, des verarbeiteten Volumens und der detaillierten Berichterstellung auf Transaktionsebene zur finanziellen Abstimmung.
role: User
level: Intermediate
exl-id: f3f99474-cd28-4c8f-b0ea-dca8e014b108
feature: Payments, Checkout, Paas, Saas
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
source-wordcount: '1356'
ht-degree: 0%
---
# Bericht zu Auszahlungen

[!DNL Payment Services] für [!DNL Adobe Commerce] und [!DNL Magento Open Source] bietet Ihnen umfassende Berichte, damit Sie einen klaren Überblick über die Transaktionen, Bestellungen und Zahlungen Ihres Geschäfts erhalten.

>[!NOTE]
>
>Die folgenden Auszahlungsansichten sind verfügbar unter [!DNL Payment Services] **[!UICONTROL Home]** in Adobe Commerce on Cloud und On-Premise. Sie werden im Dashboard [!DNL Payment Services] für [!DNL Adobe Commerce as a Cloud Service] oder [!DNL Adobe Commerce Optimizer] nicht angezeigt. Siehe [[!DNL Payment Services] Startseite](payments-home.md).

Es gibt zwei verfügbare Auszahlungs-Berichtsansichten, mit denen Sie detaillierte Informationen zu allen Ihren Auszahlungen sehen können:

* **[Datenvisualisierungsansicht für Auszahlungen](#payouts-data-visualization-view)**: Das Diagramm ist auf der Zahlungsdienste-Startseite verfügbar und stellt die aggregierten Beträge pro Tag in der Berichtsansicht für Auszahlungen dar
* **[Berichtsansicht für Auszahlungen](#payouts-report-view)** - Bericht verfügbar in Auszahlungen, der detaillierte Auszahlungsinformationen für alle Transaktionen anzeigt

Die Auszahlungsansichten zeigen umfassende Auszahlungsinformationen auf einen Blick, sodass Sie vollständige Transparenz hinsichtlich des Zahlungsbetrags, des verarbeiteten Volumens und eine detaillierte Berichterstellung auf Transaktionsebene für die finanzielle Abstimmung erhalten.

Sie können [Auszahlungstransaktionen](#download-transactions) im .csv-Dateiformat herunterladen, um sie in bestehender Buchhaltungs- oder Auftragsverwaltungssoftware zu verwenden.

>[!NOTE]
>
>Auszahlungsberichte zeigen nur Bestellungen an, die erfasst (Zahlungsaktion ist auf [`Authorize and Capture`](production.md#set-payment-services-as-payment-method) eingestellt) - oder [als `Invoiced`](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/invoices#create-an-invoice) markiert sind.

## Datenvisualisierungsansicht für Auszahlungen

Die Datenvisualisierungsansicht „Auszahlungen“ ist auf der Startseite der Zahlungs-Services verfügbar. Dies ist eine visuelle Darstellung der aggregierten Beträge pro Tag aus der detaillierten tabellarischen Berichtsansicht [Auszahlungen](#payouts-report-view).

Wechseln Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**, um das Diagramm zur Datenvisualisierung von Einnahmen vs. Ausgaben und den angepassten Durchschnittswerten im Zeitverlauf anzuzeigen.

![Visualisierung der Auszahlungsdaten im Administrator](assets/payouts-report.png){width="800" zoomable="yes"}

Klicken Sie auf **[!UICONTROL View Report]**, um zur detaillierten tabellarischen Berichtsansicht [Auszahlungen](#payouts-report-view) zu navigieren.

### Zeitrahmen der Transaktionen anpassen

Standardmäßig werden 30 Tage Transaktionen angezeigt.

In der Datenvisualisierungsansicht „Auszahlungen“ können Sie den Zeitrahmen für die Auszahlungstransaktionen anpassen, die Sie anzeigen möchten, indem Sie einen Datumsbereich auswählen:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**. Die Datenvisualisierungsansicht „Auszahlungen“ ist im Abschnitt „Auszahlungen“ sichtbar.
1. Klicken Sie auf den Auswahlfilter **[!UICONTROL Range]**.
1. Wählen Sie den entsprechenden Datumsbereich aus - 30 Tage, 15 Tage oder 7 Tage.
1. Zeigen Sie die Transaktionsinformationen für Ihre angegebenen Daten an.

### Transaktionsinformationen

Die Transaktionsbeträge für einen ausgewählten Datumsbereich werden links in der Datenvisualisierungsansicht „Auszahlungen“ angezeigt. Die Datumsangaben für den ausgewählten Datumsbereich werden unten in der Ansicht angezeigt. Wenn es an einem bestimmten Datum keine Auszahlungen gab, wird dieses Datum nicht angezeigt.

Die Datenvisualisierungsansicht „Auszahlungen“ enthält die folgenden Informationen.

| Daten | Beschreibung |
| ------------ | -------------------- |
| [!UICONTROL Transaction amount] | Betragsbereich für Transaktionen im angegebenen Zeitrahmen; Daten auf der Y-Achse (links) |
| Datumsbereich | Datumsbereich für den angegebenen Zeitrahmen; Daten auf der X-Achse (unten) |
| Kredit | Zahlungen für den angegebenen Zeitraum |
| Sollseite | Belastungen (Rückerstattungen) für den angegebenen Zeitraum |
| Gleitender Mittelwert | Darstellung der durchschnittlichen Auszahlung für jedes Datum im angegebenen Zeitrahmen |
| Netto für Bereich | Nettoauszahlungsbetrag für den angegebenen Zeitrahmen (Bereich) |

## Berichtsansicht „Auszahlungen“

Die Ansicht Auszahlungen ist in der Ansicht Auszahlungen von Zahlungs-Services verfügbar. Es enthält alle verfügbaren Informationen über Auszahlungen für Ihr Geschäft/Ihre Geschäfte.

Wechseln Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Payouts]_>**[!UICONTROL View Report]**, um die detaillierte Berichtsansicht für tabellarische Auszahlungen anzuzeigen.

![Auszahlungstransaktionen im Administrator](assets/payouts-report-new.png){width="800" zoomable="yes"}

Sie können diese Ansicht gemäß den Abschnitten in diesem Thema so konfigurieren, dass die Daten, die angezeigt werden sollen, am besten dargestellt werden.

In diesem Bericht werden verknüpfte Commerce-Auftrags- und Transaktions-IDs, Transaktionsbeträge, Zahlungsmethoden pro Transaktion und mehr angezeigt.

Sie können [Auszahlungstransaktionen](#download-transactions) im .csv-Dateiformat herunterladen, um sie in bestehender Buchhaltungs- oder Auftragsverwaltungssoftware zu verwenden.

>[!NOTE]
>
>Die in dieser Tabelle angezeigten Daten werden standardmäßig in absteigender Reihenfolge (`DESC`) mithilfe von `TRANS DATE` sortiert. `TRANS DATE` ist das Datum und die Uhrzeit, zu der die Transaktion initiiert wurde.

### Select-Datenquelle

In der Berichtsansicht „Zahlungen“ können Sie die Datenquelle **[!UICONTROL Live]** oder **[!UICONTROL Sandbox]** auswählen, für die Sie Berichtsergebnisse anzeigen möchten.

![Auswahl von Datenquellen](assets/datasource.png){width="300" zoomable="yes"}

Wenn _[!UICONTROL Live]_&#x200B;die ausgewählte Datenquelle ist, können Berichtsinformationen für Stores im Produktionsmodus angezeigt werden. Wenn&#x200B;_[!UICONTROL Sandbox]_ die ausgewählte Datenquelle ist, können Sie die Berichtsinformationsspeicher im Sandbox-Modus sehen.

Die Auswahl von Datenquellen funktioniert wie folgt:

* Wenn Sie keine Stores haben, die sich im Live-Modus befinden, ist für die Datenquellenauswahl standardmäßig _[!UICONTROL Sandbox]_&#x200B;eingestellt.
* Wenn sich Stores (ein oder mehrere) im Live-Modus befinden, ist für die Datenquellenauswahl standardmäßig _[!UICONTROL Live]_&#x200B;eingestellt.
* Berichtsexporte berücksichtigen immer die Auswahl der Datenquelle.

So wählen Sie die Datenquelle für die Auswertung „Zahlungsstatus der Bestellung“ aus:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Payouts]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf **[!UICONTROL Data source]** und wählen Sie **[!UICONTROL Live]** oder **[!UICONTROL Sandbox]**.

   Die Berichtsergebnisse werden basierend auf der ausgewählten Datenquelle neu generiert.

### Buchungen anzeigen

Standardmäßig werden 30 Tage Transaktionen angezeigt.

Die Anzahl der Zeilen, die bei einer Suche zurückgegeben oder in den standardmäßigen 30 Tagen von Transaktionen angezeigt werden, wird über dem Ansichtsraster „Auszahlungen“ neben dem Kalenderauswahlfilter „Transaktionsdaten“ angezeigt.

Scrollen Sie nach links und rechts, um [Informationen für jede Auszahlungstransaktion](#column-descriptions) im täglichen Bericht anzuzeigen, einschließlich Transaktionsdatum, Referenz-ID, Rechnungsnummer und Details zur Zahlungsmethode.

#### Zeitrahmen der Transaktionen anpassen

In der Berichtsansicht „Auszahlungen“ können Sie den Zeitrahmen für die Auszahlungstransaktionen anpassen, die Sie anzeigen möchten, indem Sie bestimmte Daten eingeben oder einen Datumsbereich aus der Datumsauswahl auswählen:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Payouts]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf den Kalenderauswahlfilter _[!UICONTROL Transaction dates]_.
1. Wählen Sie den entsprechenden Datumsbereich aus.
1. Zeigen Sie die Status der Auszahlungen im Raster für Ihre angegebenen Daten an.

### Spalten ein- und ausblenden

Die Berichtsansicht „Auszahlungen“ zeigt standardmäßig die meisten verfügbaren Informationsspalten an. Sie können jedoch anpassen, welche Spalten im Bericht angezeigt werden.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Payouts]_>**[!UICONTROL View Report]**.
1. Klicken Sie auf das Symbol _Spalteneinstellungen_ (![Symbol für Spalteneinstellungen](assets/column-settings.png){width="20" zoomable="yes"}).
1. Um anzupassen, welche Spalten im Bericht angezeigt werden, aktivieren oder deaktivieren Sie die Spalten in der Liste.

   Die Berichtsansicht „Auszahlungen“ zeigt sofort alle Änderungen an, die Sie im Menü Spalteneinstellungen vorgenommen haben. Die Spaltenvoreinstellungen werden gespeichert und bleiben wirksam, wenn Sie die Berichtsansicht verlassen.

### Transaktionen herunterladen

Sie können eine CSV-Datei herunterladen, die alle Transaktionen enthält, die im Raster der Auszahlungsansicht sichtbar sind.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Payouts]_>**[!UICONTROL View Report]**.
1. [Den Zeitrahmen des Datumsbereichs für Ihre Transaktionen anpassen](#customize-transactions-timeframe).
1. Klicken Sie auf das Symbol _Herunterladen_ ( ![Symbol zum Herunterladen](assets/icon-download.png){width="20" zoomable="yes"} ).

Ihre Auszahlungstransaktionen werden im CSV-Format heruntergeladen.

### Spaltenbeschreibungen

Auszahlungsberichte enthalten die folgenden Informationen.

| Spalte | Beschreibung |
| ------------ | -------------------- |
| [!UICONTROL Provider] | Zahlungsdienstleister |
| [!UICONTROL Provider trans] | Transaktions-ID |
| [!UICONTROL Trans date] | Datum und Uhrzeit der Initiierung der Transaktion |
| [!UICONTROL Type] | Transaktionstyp—*[!UICONTROL PAYMENT]*, *[!UICONTROL BONUS]*, *[!UICONTROL CHARGEBACK]*, *[!UICONTROL CORRECTION]*, *[!UICONTROL CURRENCY_CONVERSATION]*, *[!UICONTROL DEPOSIT]*, *[!UICONTROL DISBURSEMENT]*, *[!UICONTROL DISPUTE]*, *[!UICONTROL FEES]*, *[!UICONTROL HOLD]*, *[!UICONTROL HOLD_RELEASE]*, *[!UICONTROL INCENTIVES]*, *[!UICONTROL OTHERS]*, *[!UICONTROL RECOUP]*, *[!UICONTROL REFUND]*, *[!UICONTROL REVERSAL]*, *[!UICONTROL WITHDRAWAL]* <br> <br>Weitere Informationen finden Sie unter [Transaktionstypen](#transaction-types). |
| [!UICONTROL Status] | Aktueller Status der Transaktion—*[!UICONTROL SUCCESS]*, *[!UICONTROL DENIED]*, *[!UICONTROL PENDING]* |
| [!UICONTROL Code] | Transaktionscode, der entweder „Guthaben“ (*CR*) oder „Soll“ (*DR*) angibt |
| [!UICONTROL Reference ID] | Ursprüngliche Transaktions-ID, mit der dieses Ereignis verknüpft ist |
| [!UICONTROL Invoice] | Rechnungskennung (eine pro Bestellung) der Transaktion |
| [!UICONTROL Commerce order] | Commerce-Auftrags-ID <br> <br>Klicken Sie auf die ID, um die zugehörigen [Bestellinformationen](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/orders/orders) anzuzeigen. |
| [!UICONTROL Commerce trans] | Commerce Transaktions-ID |
| [!UICONTROL Pay method] | Kreditkartenart—*[!UICONTROL BANK]*, *[!UICONTROL PAYPAL]*, *[!UICONTROL CREDIT_CARD]*— und verbundener Kartenanbieter (z. B. *Visa* oder *MasterCard*) |
| [!UICONTROL TRANS AMT] | Transaktionsbetrag |
| [!UICONTROL CUR] | Währungseinheit für Transaktionsbetrag |
| [!UICONTROL PENDING] | Auszuzahlender Betrag |
| [!UICONTROL CUR] | Währungseinheit für den ausstehenden Betrag |
| [!UICONTROL SELLER AMT] | Betrag der an oder von einem Kunden übertragenen Gelder <br> <br>Mittel, die aus dem Verkäuferkonto ausgezahlt werden, zeigen ein Bindestrichpräfix (-) an. |
| [!UICONTROL CUR] | Währungseinheit für den Verkäuferbetrag |
| [!UICONTROL PARTNER FEE] | Mit der Transaktion <br> verknüpfte Partnergebühren <br>Mittel, die aus dem Partnergebührenkonto ausgezahlt werden, zeigen ein Bindestrich (-) als Präfix an. |
| [!UICONTROL CUR] | Währungseinheit für die Partnergebühr |
| [!UICONTROL PROV FEES] | Mit der Transaktion <br> verknüpfte Gebühren <br>Mittel, die aus dem Gebührenkonto des Anbieters ausgezahlt werden, weisen das Präfix DASH (-) auf. |
| [!UICONTROL CUR] | Währungseinheit für die Providergebühr |
| [!UICONTROL FEE %] | Prozentsatz des als Gebühr in Rechnung gestellten Transaktionsbetrags |
| [!UICONTROL FIXED FEE] | Fester Provisionsbetrag des Anbieters |
| [!UICONTROL CHBK FEE] | Rückbelastungsgebühr für die Transaktion <br> <br>Ein Bindestrich (-) zeigt an, dass die Rückbelastungsgebühr rückgängig gemacht wurde. |
| [!UICONTROL CUR] | Währungseinheit für die Rückbelastungsgebühr |
| [!UICONTROL HOLD AMT] | Zurückgestellter oder aus der Zurückstellung freigegebener Betrag <br> <br>Ein Bindestrich (-) zeigt an, dass zurückgestellte Mittel freigegeben werden. |
| [!UICONTROL CUR] | Währungseinheit für den Sperrbetrag |
| [!UICONTROL RECOUP AMT] | Aus dem Rückzahlungskonto <br> wieder hereingeholter Betrag <br>Mittel, die aus dem Rückerstattungskonto ausgezahlt werden, zeigen ein Bindestrich (-) als Präfix an. |
| [!UICONTROL CUR] | Währungseinheit für den Rückzahlungsbetrag |

### Transaktionsarten

Diese Transaktionstypen können in den Auszahlungstransaktionen vermerkt werden.

| Bericht | Beschreibung |
| ------------ | -------------------- |
| [!UICONTROL PAYMENT] | Geld zwischen einem Käufer und einem Verkäufer für eine Bestellung verschoben |
| [!UICONTROL AUTH] | Autorisierung und Autorisierung ungültiger Transaktionen |
| [!UICONTROL BONUS] | -- |
| [!UICONTROL CHARGEBACK] | Rückbelastungsgebühren und Rückbelastungsgebühren-Rückbuchungen |
| [!UICONTROL CORRECTION] | -- |
| [!UICONTROL CURRENCY_CONVERSION] | -- |
| [!UICONTROL DEPOSIT] | -- |
| [!UICONTROL DISBURSEMENT] | -- |
| [!UICONTROL DISPUTE] | -- |
| [!UICONTROL FEES] | Partnergebühren, Zahlungsgebühren und Gebührenumkehrtransaktionen |
| [!UICONTROL HOLD] | -- |
| [!UICONTROL HOLD_RELEASE] | -- |
| [!UICONTROL INCENTIVES] | -- |
| [!UICONTROL OTHERS] | -- |
| [!UICONTROL RECOUP] | Rückzahlungen aus Bank- oder Verlustkonten |
| [!UICONTROL REFUND] | -- |
| [!UICONTROL REVERSAL] | -- |
| [!UICONTROL WITHDRAWAL] | -- |
