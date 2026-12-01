---
title: 'Schritt 2: Angereicherte Daten zurücksynchronisieren'
description: Erstellen Sie eine Synchronisierungsanwendung, die auf [!DNL Adobe Commerce Optimizer] Katalogereignisse wartet und angereicherte Produktnamen und Beschreibungen in Ihre Drittanbieterplattform schreibt.
role: Developer
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 0%
---
# Schritt 2: Angereicherte Daten zurücksynchronisieren

Wenn Sie die Kataloganreicherung in [!DNL Adobe Brand Visibility] genehmigen, wird sie in eine Ebene mit dem Namen [!DNL Adobe Brand Visibility] in [!DNL Adobe Commerce Optimizer] geschrieben. Ihr Basiskatalog ist unverändert. Eine Synchronisierungsanwendung, eine [!DNL Adobe I/O Runtime]-Aktion in [!DNL Adobe App Builder], überwacht Katalogereignisse, liest das angereicherte Produkt und schreibt geänderte Felder in Ihre Plattform.

![Anwendungsmuster für die Katalogsynchronisierung](../../assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

## Entscheiden, wohin angereicherte Daten gehen sollen {#decide-destination}

Beantworten Sie diese Fragen, bevor Sie Folgendes erstellen:

| Question | Warum es wichtig ist |
| --- | --- |
| Welches Feld erhält die angereicherte Beschreibung? | Viele Plattformen verfügen über kurze, lange und Meta-Beschreibungen. Wählen Sie das Feld aus, das Ihre Storefront auf der Produktseite anzeigt. |
| Wie werden die Gebietsschemata gespeichert und werden sie durch eine Aktualisierung ersetzt oder zusammengeführt? | Legt fest, ob bei jedem Schreibvorgang alle Gebietsschemata zurückgesendet werden müssen. |

## Erstellen der Synchronisierungsanwendung {#build-sync-back-app}

1. **Katalogereignisse abonnieren.** Fügen Sie in Ihrem Projekt [!DNL Adobe Developer Console] im selben Arbeitsbereich wie Ihre Laufzeitaktion eine Ereignisregistrierung hinzu:

   - Ereignisanbieter: `Commerce SaaS Catalog Events`
   - Ereignis: `Product Events ACO/CCDM` (`com.adobe.commerce.storefront.events.product.ccdm`)
   - Bereitstellungsmethode: Laufzeitaktion, die auf Ihre Synchronisierungsaktion verweist

   Das Ereignis ist nur eine Benachrichtigung. Es identifiziert die SKU, die Katalogquelle und den Änderungstyp, enthält jedoch keinen Produktinhalt.

1. **Ereignisse filtern.** Der Feed deckt jede Produktänderung auf Ihrem Mandanten ab, nicht nur die Anreicherung. Verarbeiten Sie ein Ereignis nur, wenn `instanceId` mit Ihrer Mandanten-ID übereinstimmt und die Ebene [!DNL Adobe Brand Visibility] ist. Alle anderen ignorieren.

1. **Lesen des angereicherten Produkts.** Fragen Sie die [!DNL Adobe Commerce Optimizer] Merchandising-GraphQL-API über Ihre Katalogansicht ab. Die Kopfzeile `AC-View-ID` wählt die Ansicht aus, die das Gebietsschema und die zurückgegebenen Ebenen bestimmt:

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>
   
   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. **Zuordnen, Vergleichen und Schreiben.**

   - Ordnen Sie das Gebietsschema und die Felder [!DNL Adobe Commerce Optimizer] dem ausgewählten Platform-Gebietsschema und den ausgewählten Feldern zu.
   - Lies die aktuellen Werte aus deiner Plattform. Nur Felder schreiben, die sich unterscheiden. Wenn nichts anders ist, tu nichts.
   - Nur das betroffene Gebietsschema schreiben. Wenn Ihre Platform-API bei der Aktualisierung ein ganzes lokalisiertes Feld ersetzt, senden Sie alle anderen Gebietsschemawerte unverändert zurück, damit sie nicht gelöscht werden.
   - Formatieren oder maskieren Sie den Text entsprechend den Erwartungen Ihrer Plattform, z. B. HTML in Beschreibungsfeldern.

## Handle-Rollback {#handle-rollback}

Wenn Sie die Anreicherung in [!DNL Adobe Brand Visibility] zurücksetzen, entfernt [!DNL Adobe Commerce Optimizer] die Ebene und sendet ein Löschereignis. Behandeln Sie es wie eine Aktualisierung: Lesen Sie das Produkt erneut durch die Katalogansicht, die jetzt Ihre ursprünglichen Basiswerte zurückgibt, und schreiben Sie diese Werte zurück.

## Nächster Schritt {#next-step}

[Schritt 3:  [!DNL Adobe Commerce Optimizer] mit [!DNL Adobe Brand Visibility] verbinden](../optimizer.md)
