---
title: Produktkataloganreicherung
description: Erfahren Sie, wie [!DNL Adobe Brand Visibility] Produktnamen und Beschreibungen anreichert, wie Sie die Aktualisierungen in Ihrem Katalog überprüfen und wie andere Aufnahmeprozesse mit ihnen interagieren.
feature: Opportunities
autotag-review: '2026-05-15T17:45:51.619Z'
TQID: 'https://experienceleague.adobe.com/5ihGQ8L-37uWsZSDo4TVCUPBPqsqqQ5waGbH3VKPIig'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 0%
---

# Anreicherung des Produktkatalogs

Im Rahmen der Möglichkeit zur Produktkataloganreicherung werden Produkte gefunden, deren Namen und Beschreibungen zu generisch, zu technisch oder zu mehrdeutig sind, um von großen Sprachmodellen (LLMs) interpretiert zu werden. [!DNL Adobe Brand Visibility] verwendet Ihre verbundenen Katalogdaten, um klarere, absichtsreiche Vorschläge zu generieren.

<!-- TBD (SME): The previous draft said "Catalog Agent uses product data available through Adobe Commerce Optimizer." Confirm whether "Catalog Agent" is a user-facing name worth introducing, and whether the data source is Adobe Commerce Optimizer for all catalog sources. -->

Informationen zur Überprüfung und Bereitstellung von Vorschlägen finden Sie unter [Produktkatalog anreichern](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog) in der [!DNL Adobe Brand Visibility]-Dokumentation. Auf dieser Seite wird erläutert, was nach der Bereitstellung in Ihrem Katalog geschieht.

## Wohin die bereitgestellte Anreicherung geht {#where-enrichment-goes}

| Katalogquelle | Ergebnis |
| --- | --- |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal, oder [!DNL Adobe Commerce as a Cloud Service] | Der angereicherte Name und die Beschreibung werden auf das Produkt im Katalog [!DNL Adobe Commerce] angewendet. |
| [!DNL Adobe Commerce Optimizer] | Die angereicherten Werte werden in der Ebene [!DNL Adobe Brand Visibility] gespeichert. Der Basiskatalog bleibt unverändert. |
| Commerce-Plattform eines Drittanbieters | Die angereicherten Werte werden in der Ebene [!DNL Adobe Brand Visibility] in [!DNL Adobe Commerce Optimizer] gespeichert. Ihre [Synchronisierungs-Back-Integration](../connect-to-abv/third-party/sync-back.md) schreibt sie auf Ihre Plattform. |

## Überprüfen von Katalogaktualisierungen {#verify-catalog-updates}

Nachdem Sie eine Anreicherung in [!DNL Adobe Brand Visibility] bereitgestellt haben, überprüfen Sie das Produkt in Ihrem Katalog.

### [!DNL Adobe Commerce] Katalog {#verify-commerce}

Diese Schritte gelten für [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal und für [!DNL Adobe Commerce as a Cloud Service].

1. Beim [!DNL Adobe Commerce]-Administrator anmelden.
1. Navigieren Sie zu **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Suchen Sie nach der SKU, indem Sie Filter verwenden und die Store-Ansichtsauswahl nach Bedarf verwenden.
1. Öffnen Sie das Produkt im Bearbeitungsmodus.

   Das Produktformular zeigt den angereicherten Produktnamen an.

   ![Feld für den Produktnamen nach der [!DNL Adobe Brand Visibility]-Anreicherung](../assets/abv-admin-name.png)

1. Erweitern Sie **[!UICONTROL Content]** und suchen Sie das Beschreibungsfeld.

   Wenn sich die bereitgestellte Beschreibung ändert, wird die erweiterte Beschreibung angezeigt.

   ![Beschreibungsfeld nach [!DNL Adobe Brand Visibility] Anreicherung](../assets/abv-admin-description.png)

Um einen manuell eingegebenen Wert anstelle der Anreicherung beizubehalten, wählen Sie **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]** oder **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]** aus.

### [!DNL Adobe Commerce Optimizer] {#verify-optimizer}

Lesen Sie das Produkt über eine Katalogansicht, die die [!DNL Adobe Brand Visibility]-Ebene enthält. Die Antwort gibt den Basiskatalog zurück, in dem der angereicherte Name und die Beschreibung zusammengeführt wurden. Eine Beispielabfrage finden Sie unter [Angereichertes Produkt lesen](../connect-to-abv/third-party/sync-back.md#build-sync-back-app).

<!-- TBD (SME): Add steps for viewing the Adobe Brand Visibility layer in the Adobe Commerce Optimizer user interface. The previous draft had a placeholder copy of the Commerce Admin steps here. -->

### Commerce-Plattform eines Drittanbieters {#verify-third-party}

1. Überprüfen Sie die angereicherten Werte in [!DNL Adobe Commerce Optimizer], wie im vorherigen Abschnitt beschrieben.
1. Vergewissern Sie sich, dass Ihre Synchronisierungs-Back-Integration das Katalogereignis erhalten und die angereicherten Werte in das Feld geschrieben hat, das Sie auf Ihrer Plattform ausgewählt haben.

### Schaufenster {#verify-storefront}

Suchen Sie die SKU in Ihrer Storefront und öffnen Sie die zugehörige Produktdetailseite. Vergewissern Sie sich, dass der Name und die Beschreibung mit der genehmigten Anreicherung übereinstimmen. Überprüfen Sie auch nachgelagerte Kanäle, die dieselben Katalogfelder verwenden.

## Zurücksetzen einer Anreicherung {#rollback}

Zurücksetzen der Anreicherung in [!DNL Adobe Brand Visibility].

- **[!DNL Adobe Commerce Optimizer]und Drittanbieter:** [!DNL Adobe Commerce Optimizer] entfernt den Ebenenwert, sodass die Katalogansicht den ursprünglichen Basiswert zurückgibt. Bei einer Plattform eines Drittanbieters schreibt Ihre Synchronisierungs-Back-Integration den ursprünglichen Wert zurück. Siehe [Rollback verarbeiten](../connect-to-abv/third-party/sync-back.md#handle-rollback).
- **[!DNL Adobe Commerce]in der Cloud-Infrastruktur oder lokal, oder [!DNL Adobe Commerce as a Cloud Service]:** <!-- TBD (SME): Describe what happens to the product fields in the Commerce catalog on rollback. -->

## Katalogüberschreibungen und -aufnahme {#overrides-ingestion}

Für einen [!DNL Adobe Commerce]-Katalog können andere Prozesse wie REST-API-Aufrufe, CSV-Importe, PIM-Feeds und manuelle Bearbeitungen im Admin-Bereich dieselben Produktfelder aktualisieren wie [!DNL Adobe Brand Visibility].

| Was passiert? | Ergebnis |
| --- | --- |
| Ein externer Prozess sendet den Wert, der **vor der**-Bereitstellung vorhanden war | Der über [!DNL Adobe Brand Visibility] bereitgestellte Wert bleibt gültig. Die Opportunity wird nicht automatisch rückgängig gemacht. |
| Ein externer Prozess sendet einen **neuen** Wert | [!DNL Adobe Commerce] akzeptiert den neuen Wert. [!DNL Adobe Brand Visibility] markiert die Opportunity normalerweise als **[!UICONTROL Stale]**. |
| Jemand bearbeitet den Wert manuell im Admin-Bereich | Der Wert „Admin“ hat Vorrang. [!DNL Adobe Brand Visibility] kennzeichnet die Opportunity als **[!UICONTROL Stale]**. Wenn die Analyse erneut ausgeführt wird, können Sie die Opportunity neu planen oder einen neuen Vorschlag akzeptieren. |

<!-- TBD (SME): The previous draft said the deployed value stays in effect "according to the integration rules." Confirm the rule (for example, whether ingestion of the original value is ignored only when it exactly matches the pre-deployment value). -->

## Best Practices {#best-practices}

- Dokumentieren Sie, welchem System Produktnamen und Beschreibungen gehören, um Konflikte mit PIM- oder Feed-Aufträgen zu vermeiden.
- Koordinieren Sie Massenbereitstellungen mit SEO- und Brand-Teams.
- Nach umfangreichen Katalogimporten müssen Sie die Synchronisierung bzw. Neuanalyse durchführen, damit die Möglichkeiten dem aktuellen Katalog entsprechen.

## In der Demo ausprobieren {#demo}

Siehe die Opportunity zur Anreicherung von Produktkatalogen in der [Demo-Umgebung von Frescopa](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3).

<!-- TBD: Confirm that the play.llmo.now demo link is intended for public documentation. -->
