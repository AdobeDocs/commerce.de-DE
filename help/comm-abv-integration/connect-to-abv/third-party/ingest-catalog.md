---
title: 'Schritt 1: Aufnehmen des Katalogs'
description: Erstellen oder stellen Sie ein Aufnahmeprogramm bereit, das einen E-Commerce-Katalog eines Drittanbieters an [!DNL Adobe Commerce Optimizer] sendet, und erstellen Sie dann eine Katalogansicht.
role: Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# Schritt 1: Aufnehmen des Katalogs

Erstellen oder stellen Sie ein Aufnahmeprogramm in [!DNL Adobe App Builder] bereit, das Produktdaten von Ihrer Plattform liest und an [!DNL Adobe Commerce Optimizer] sendet. Erstellen Sie dann eine Katalogansicht, die [!DNL Adobe Brand Visibility] und Ihre Synchronisierungsanwendung verwenden, um den Katalog zu lesen.

Bevor Sie beginnen, [bereiten Sie Ihre Katalogdaten vor](prepare-catalog-data.md).

![Anwendungsmuster für die Katalogaufnahme](../../assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

## Wählen Sie Ihren Ansatz {#choose-approach}

| Ihre Plattform | Annäherung |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | Verwenden Sie das [!DNL Adobe Commerce Optimizer] SFCC-Starter-Kit ([GitHub](https://github.com/adobe-commerce/aco-sfcc-starter-kit)) und die [!DNL Adobe Commerce Optimizer] SFCC-Patrone ([GitHub](https://github.com/adobe-commerce/aco-sfcc-cartridges)), die beide auf GitHub verfügbar sind. |
| [!DNL SAP Commerce] | Ein vorgefertigter Connector ist für Anfang Dezember 2026 geplant. |
| Jede andere Plattform | Erstellen Sie mit der [!DNL Adobe Commerce Optimizer] SDK Ihre eigene Aufnahmeanwendung in App Builder. Verwenden Sie das SFCC Starter Kit als Referenz. |

<!-- TBD: Add GitHub links for the SFCC Starter Kit and cartridge, and the SAP Commerce connector link when available. -->

## Erstellen eines Aufnahmeprogramms {#build-ingestion-app}

1. **SDK konfigurieren.** Verwenden Sie die TypeScript-SDK (`@adobe-commerce/aco-ts-sdk`) oder die Java-SDK. Konfigurieren Sie den Client mit Ihren Anmeldedaten, Mandanten-ID, Region und Umgebung. SDK bietet Methoden zum Erstellen, Aktualisieren und Löschen von Produkten, Produktmetadaten, Kategorien, Preislisten und Preisen.
1. **Daten zuordnen.** Ordnen Sie Platform-Daten dem Schema [!DNL Adobe Commerce Optimizer] zu, einschließlich Feldern, benutzerdefinierten Attributen, Bildrollen, Varianten und `variantReferenceId`, Kategorierouten und Gebietsschemata. Behalten Sie die Zuordnung an einer Stelle im Code, damit sie einfach aktualisiert werden kann.
1. **Entitäten in der richtigen Reihenfolge senden:** Attribut Metadaten, Kategorien, Produkte, Preislisten und Preise.
1. **Implementieren von Synchronisierungsmodi.** Die meisten Aufnahmeanwendungen bieten drei:

   | Modus | Verwenden Sie ihn, um |
   | --- | --- |
   | Vollständige Synchronisierung | Laden Sie den gesamten Katalog beim ersten Mal oder erstellen Sie ihn neu. |
   | Delta-Synchronisation | Nur die Änderungen seit der letzten Ausführung senden. Planen Sie dies mit einem App Builder-Alarm-Trigger, der auf die Häufigkeit der Katalogänderungen abgestimmt ist. Die Salesforce-Referenz wird stündlich mit 15 Minuten nach der vollen Stunde ausgeführt. |
   | On-Demand-Synchronisierung | Senden Sie eine bestimmte Liste von SKUs zum Testen und für Fehlerbehebungen. |

1. **Änderungen für Delta-Synchronisierung erkennen.** Verwenden Sie Zeitstempel der letzten Änderung, einen Änderungsverfolgungsauftrag, eine Exportdatei oder Webhooks. Die Salesforce-Referenz verwendet eine Kassette, die geänderte Objekte verfolgt und über eine benutzerdefinierte API verfügbar macht.

## Aufnahme überprüfen {#verify-ingestion}

1. Gehen Sie in [!DNL Adobe Commerce Optimizer] zu **[!UICONTROL Store setup]** > **[!UICONTROL Data Sync]**.
1. Wählen Sie die Katalogquelle (Gebietsschema) aus, die Sie gesendet haben.
1. Überprüfen Sie die Gesamtzahl der Produkte und die kürzlich erhaltenen Produkte.
1. Suchen Sie nach einer SKU und öffnen Sie deren JSON-Daten, um zu bestätigen, dass die Felder und Attribute erwartungsgemäß eingegangen sind.

## Erstellen einer Katalogansicht {#create-catalog-view}

Erstellen Sie in der Benutzeroberfläche von [!DNL Adobe Commerce Optimizer] eine Katalogansicht für die gesendete Katalogquelle. Schließen Sie die Ebene [!DNL Adobe Brand Visibility] ein, sodass beim Lesen eines Produkts durch die Ansicht der angereicherte Name und die Beschreibung zurückgegeben wird.

Notieren Sie die ID der Katalogansicht. Sie benötigen sie in Schritt 2 und Schritt 3.

## Nächster Schritt {#next-step}

[Schritt 2: Angereicherte Daten zurücksynchronisieren](sync-back.md)
