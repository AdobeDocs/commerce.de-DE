---
title: Funktionsweise der Commerce-Integration von Drittanbietern
description: Erfahren Sie, wie sich ein Commerce-Katalog eines Drittanbieters über [!DNL Adobe Commerce Optimizer] mit [!DNL Adobe Brand Visibility] verbindet, von der Aufnahme bis zur Rücksynchronisierung.
role: Admin, User, Developer
recommendations: noCatalog
source-git-commit: 0eda6a850438207767f280787a4295806f946405
workflow-type: tm+mt
source-wordcount: '969'
ht-degree: 1%
---
# Funktionsweise der Commerce-Integration von Drittanbietern

Händler auf Plattformen wie [!DNL Salesforce B2C Commerce], [!DNL SAP Commerce] oder einer eigenen Plattform können [!DNL Adobe Brand Visibility] verwenden, ohne die Plattform neu zu erstellen. Sie behalten Ihre Commerce-Plattform, Ihre Storefront und Ihr Katalogsystem und senden Ihren Produktkatalog an [!DNL Adobe Commerce Optimizer]. [!DNL Adobe Brand Visibility] verwendet diesen Katalog, um eine [PDP und Kataloganreicherung](../../enrich-products/overview.md) zu generieren, die Sie überprüfen und genehmigen können.

>[!NOTE]
>
>Diese Funktion ist sowohl bei [!DNL Adobe Commerce Optimizer] als auch bei Headless [!DNL Adobe Commerce Optimizer] verfügbar. In diesem Handbuch wird [!DNL Adobe Commerce Optimizer] verwendet, um auf beide zu verweisen.

## Datenfluss {#data-flow}

Die folgende Abbildung zeigt, wie ein Commerce-Katalog eines Drittanbieters an [!DNL Adobe Brand Visibility] über [!DNL Adobe Commerce Optimizer] gesendet wird.

![Übersicht über die Integration von Drittanbietern](../../assets/abv-integration-overview.png)

| Richtung | Was bewegt sich |
| --- | --- |
| **Externer Katalog an[!DNL Adobe Brand Visibility]** | Ihr verbundener Katalog stellt Produkt- und URL-Daten bereit, die [!DNL Adobe Brand Visibility] verwendet, um Chancen und Vorschläge zu generieren. |
| **[!DNL Adobe Brand Visibility]zu Katalog und Storefront** | Die genehmigte Kataloganreicherung wird wie in [Unterstützte Katalogquellen](../../overview.md#supported-catalog-sources) beschrieben geschrieben. Genehmigte PDP-Anreicherung wird über Optimieren bei Edge an KI-Agenten in der Storefront bereitgestellt. |

Das folgende Video zeigt die Integration zwischen Adobe Brand Visibility und Adobe Commerce Optimizer mithilfe einer Salesforce Commerce Cloud-Storefront.

>[!VIDEO](https://video.tv.adobe.com/v/3509190?captions=ger)

## Vorteile {#benefits}

- **Keine erneute Platzierung.** [!DNL Adobe Commerce Optimizer] arbeitet mit Ihrem vorhandenen Plattform-, Storefront- und Katalogsystem zusammen.
- **Ein Feed für beide Optimierungen.** Ein einzelner Katalog-Feed an [!DNL Adobe Commerce Optimizer] ermöglicht die PDP-Anreicherung und Kataloganreicherung.
- **Einmal anreichern, überall verwenden.** Nachdem Sie die Kataloganreicherung wieder synchronisiert haben, erreicht sie Ihre Storefront, Marktplätze, Werbe-Feeds und andere Kanäle, die Ihren Katalog verwenden.
- **Keine Änderungen an der Storefront für die PDP-Anreicherung.** Es wird nur KI-Agenten am CDN-Edge bereitgestellt, sodass Sie den Code oder die Vorlagen der Storefront nicht ändern.
- **Sie behalten die Kontrolle.** Überprüfen und genehmigen Sie jeden Vorschlag, bevor er live geschaltet wird, und setzen Sie ihn jederzeit wieder zurück. Adobe schreibt nie direkt in Ihre Commerce-Plattform.

## Architektur {#architecture}

![Commerce-Architektur von Drittanbietern](../../assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. **Katalog senden an [!DNL Adobe Commerce Optimizer].** Eine Integration, die in [!DNL Adobe App Builder] ausgeführt wird, liest Produktdaten aus Ihrer Plattform und sendet sie an [!DNL Adobe Commerce Optimizer].
1. **Vorschläge überprüfen in [!DNL Adobe Brand Visibility].** [!DNL Adobe Brand Visibility] analysiert Ihre Katalog- und Produktseiten und generiert Vorschläge zur PDP- und Kataloganreicherung. Sie können sie überprüfen, bearbeiten und genehmigen.
1. **Genehmigte Optimierungen bereitstellen.**
   - **PDP-Anreicherung (3a):** [!DNL Adobe Brand Visibility] stellt genehmigte PDP-Optimierungen über „Optimieren bei Edge&quot; für Ihren CDN-Edge bereit. KI-Agenten erhalten die angereicherte Seite. Kunden erhalten Ihre Originalseite.
   - **Kataloganreicherung (3b):** [!DNL Adobe Brand Visibility] schreibt genehmigte Katalogoptimierungen in [!DNL Adobe Commerce Optimizer] als Ebene. Ihr Basiskatalog in [!DNL Adobe Commerce Optimizer] ist unverändert.
1. **Ziehen Sie den optimierten Katalog zurück.** [!DNL Adobe Commerce Optimizer] gibt ein Ereignis aus, wenn ein Produkt optimiert wird. Eine zweite App Builder-Integration überwacht das Ereignis, liest das optimierte Produkt und schreibt es in den Wahrheitskatalog.

### Was ändert sich und wo {#what-changes}

| | PDP-Anreicherung | Kataloganreicherung |
| --- | --- | --- |
| Änderungen | Eine KI-orientierte Version der Produktseite mit strukturierten Produktdaten | Produktname und Beschreibung |
| Wo die Veränderung lebt | Am CDN-Edge | In [!DNL Adobe Commerce Optimizer] als [!DNL Adobe Brand Visibility]-Ebene, dann im Katalog, nachdem Sie ihn wieder synchronisiert haben |
| Wer sieht es? | Nur KI-Agenten | Jeder, auf jedem Kanal, der Ihren Katalog verwendet |
| Änderungen an Ihrem Katalog- oder Commerce-Backend | Keine | Nur das, was Ihre Sync-Back-Integration schreibt |
| Entwicklerarbeit | Katalogaufnahme | Katalogaufnahme und eine Sync-Back-Integration |
| Rollback | Zurücksetzen in [!DNL Adobe Brand Visibility]. Die -Edge bedient die Optimierung nicht mehr. | Zurücksetzen in [!DNL Adobe Brand Visibility]. [!DNL Adobe Commerce Optimizer] entfernt die Ebene, und Ihre Synchronisierungsrückkehlintegration stellt die ursprünglichen Werte wieder her. |

## Schlüsselkonzepte {#key-concepts}

| Begriff | Definition |
| --- | --- |
| Katalogquelle der Wahrheit | Das System, in dem Ihre Produktdaten heute verwaltet werden, z. B. Ihre Commerce-Plattform oder Ihr PIM-System (Produktinformations-Management). |
| Basiskatalog | Die unveränderten Produktdaten, die Sie an [!DNL Adobe Commerce Optimizer] senden. |
| Katalogquelle | Ein Gebietsschema-spezifischer Satz von Produktdaten in [!DNL Adobe Commerce Optimizer], z. B. `en-US`. Sie senden jedes Produkt einmal pro Katalogquelle. |
| Katalogebene | Eine Reihe von Überschreibungen, die über dem Basiskatalog gespeichert werden, ohne ihn zu ändern. [!DNL Adobe Brand Visibility] schreibt die Kataloganreicherung in eine Ebene namens [!DNL Adobe Brand Visibility]. |
| Katalogansicht | Eine konfigurierte Ansicht Ihres [!DNL Adobe Commerce Optimizer]-Katalogs, die definiert, welche Katalogquelle und welche Ebenen zurückgegeben werden. Beim Lesen eines Produkts über eine Katalogansicht wird der Basiskatalog mit den zusammengeführten Ebenen zurückgegeben. |

## Adobe-Technologien {#adobe-technologies}

| Technologie | Rolle in dieser Lösung |
| --- | --- |
| [!DNL Adobe Brand Visibility] | Bietet Einblicke in die KI-Sichtbarkeit. Erstellt, stellt bereit und rollt PDP- und Katalogoptimierungen zurück. |
| [!DNL Adobe Commerce Optimizer] | Software as a Service (SaaS)-Katalog und Merchandising-Service. Speichert Ihren Basiskatalog und die [!DNL Adobe Brand Visibility]-Ebene und stellt die [!UICONTROL Data Sync]-Seite, Katalogansichten und Katalogereignisse bereit. |
| [!DNL Commerce Cloud Manager] | Stellt Ihre [!DNL Adobe Commerce Optimizer] Mandanten-ID, Region und den Umgebungstyp bereit. |
| [!DNL Adobe Commerce Optimizer] Datenaufnahme-API und SDKs | REST-API und TypeScript/JavaScript- und Java-SDKs zum Senden von Produkten, Attributmetadaten, Kategorien, Preislisten und Preisen. |
| [!DNL Adobe Commerce Optimizer] Merchandising-GraphQL-API | Liest das optimierte Produkt durch eine Katalogansicht. |
| [!DNL Adobe Developer Console] | Erstellt das Projekt, Anmeldedaten, API-Services und Ereignisregistrierungen für Ihre Integrationen. |
| [!DNL Adobe App Builder] und [!DNL Adobe I/O Runtime] | Hosten Sie die Aufnahme- und Synchronisierungsintegrationen als Laufzeitaktionen mit Planung und Anwendungsstatusspeicherung. |
| [!DNL Adobe I/O Events] | Stellt [!DNL Adobe Commerce Optimizer] Katalogereignisse für Ihre Aktion „Laufzeitsynchronisierung“ bereit. |

## Voraussetzungen {#prerequisites}

Zusätzlich zu den [allgemeinen Voraussetzungen](../../prerequisites.md) benötigen Sie Folgendes:

| Was Sie benötigen | Warum | Bezugsquellen |
| --- | --- | --- |
| [!DNL Adobe Commerce Optimizer] Mandant (mit einer Sandbox beginnen) | Speichert Ihren Katalog und den optimierten Katalog. | [!DNL Commerce Cloud Manager]. Notieren Sie die Mandanten-ID, die Region (z. B. `na1`) und den Umgebungstyp. |
| [!DNL Adobe Developer Console] Projekt in derselben Adobe-Organisation, erstellt aus der Vorlage [!DNL Adobe App Builder] | hostet Ihre Aufnahme- und Synchronisierungsanwendungen. | [!DNL Adobe Developer Console] |
| API-Services: [!DNL Adobe Commerce Optimizer Ingestion], [!DNL I/O Events] und [!DNL I/O Management API] | Lassen Sie Ihre Anwendungen Daten an [!DNL Adobe Commerce Optimizer] senden und die Ereignisse abonnieren. | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## Implementierungslebenszyklus {#implementation-lifecycle}

![Implementierungslebenszyklus](../../assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| Schritt | Einrichtung | Besitzer | Fertig wenn |
| --- | --- | --- | --- |
| Bevor Sie beginnen: [Katalogdaten vorbereiten](prepare-catalog-data.md) | Eine Feldzuordnung zwischen Ihrer Plattform und [!DNL Adobe Commerce Optimizer] | Entwickler und Merchandiser | Die Zuordnung umfasst Kern-, Intent- und Beziehungsdaten. |
| [Schritt 1: Nehmen Sie den Katalog auf](ingest-catalog.md) | Ein Aufnahmeprogramm und eine Katalogansicht | Entwickler | Produkte werden auf der Seite [!UICONTROL Data Sync] angezeigt und können über die Katalogansicht gelesen werden. |
| [Schritt 2: Angereicherte Daten zurücksynchronisieren](sync-back.md) | Eine Synchronisierungsanwendung, die angereicherte Namen und Beschreibungen in Ihre Plattform schreibt | Entwickler | Die Anwendung wird bereitgestellt und hat [!DNL Adobe Commerce Optimizer] Katalogereignisse abonniert. |
| [Schritt 3: Verbinden [!DNL Adobe Commerce Optimizer]](../optimizer.md) | Die Verbindung zwischen [!DNL Adobe Brand Visibility] und Ihrem Mandanten | [!DNL Adobe Brand Visibility] Administrator | [!DNL Adobe Brand Visibility] zeigt die Verbindung als aktiv an. |

Nachdem Sie diese Schritte abgeschlossen haben, liest [!DNL Adobe Brand Visibility] Ihren Katalog aus [!DNL Adobe Commerce Optimizer], und die genehmigte Kataloganreicherung fließt automatisch in Ihre Katalogquelle zurück.
