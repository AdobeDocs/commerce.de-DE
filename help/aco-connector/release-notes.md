---
title: '[!DNL Adobe Commerce Optimizer Connector] Versionshinweise'
description: Erfahren Sie mehr über [!DNL Adobe Commerce Optimizer Connector] Versionshinweise, einschließlich neuer Funktionen, Fehlerbehebungen und bekannter Probleme bei der Katalogsynchronisierung und beim Export.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/6NeLAfThvIWIyV4Y6OWtL8V9mC7lPy7UH-Zli8E-WEk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: f08fa0de-a550-4acd-b570-f81cf1d03aaf
    internal-label: Commerce ecosystem
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
subfeature_v2:
  - id: dad884f1-e840-49a1-970e-2f965bdbc410
    internal-label: Extensions
  - id: a40ebd6b-b542-4432-a730-1803ef74518d
    internal-label: Data Transfer
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: d5196ad9e89d07f203b04e5a376c57ba7b18ce77
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 0%
---
# Versionshinweise zum Adobe Commerce Optimizer-Connector

In diesen Versionshinweisen werden alle Versionen für [!DNL Adobe Commerce Optimizer Connector] beschrieben. Sie enthalten:

![Neue](../assets/new.svg) neue Funktionen
![Problem behoben](../assets/fix.svg) Fehlerbehebungen und Verbesserungen
![Bekanntes Problem](../assets/bug.svg) Bekannte Probleme

## Versionen 2026

### Version 1.2.2

_4. Dezember 2026_

![Korrektur](../assets/fix.svg) **Die URL-Validierung für API-Anfragen wurde verbessert.** Mit dieser Fehlerbehebung wird das Risiko reduziert, dass Anmeldeinformationen unbeabsichtigten Zielen ausgesetzt sind. <!--MDEE-1495-->

### Version 1.2.1

_19. Oktober 2026_

![Fehlerbehebung](../assets/fix.svg) **Kategoriesynchronisierungsverhalten beibehalten**-Der Adobe Commerce Optimizer-Connector behält den URL-Pfad bei und speichert Ansichtscode als Kategorie-Feed-IDs, wodurch die korrekte Synchronisierung aufrechterhalten wird. Wenn Kategorien innerhalb einer Kategoriestruktur verschoben werden, werden neue Pfade synchronisiert und vorherige Pfade entfernt.<!--MDEE-1473-->

### Version 1.2.0

_13. Oktober 2026_

![Fehlerbehebung](../assets/fix.svg) Aktivieren des Stores-Feeds für den Zahlungsdienst. <!--MDEE-1459-->
![Fehlerbehebung](../assets/fix.svg) Produktvideos werden jetzt mit [!DNL Adobe Commerce Optimizer] synchronisiert, wobei die konfigurierte Sortierreihenfolge beibehalten wird. <!--DATA-7320-->

### Version 1.1.1

_30. September 2026_

![Korrektur](../assets/fix.svg) Die Reihenfolge der Produktbilder wird in Commerce-Erlebnissen beibehalten. Die [!DNL Adobe Commerce Optimizer Connector] synchronisiert jetzt die Sortierreihenfolge jedes Produktbilds mit Adobe Commerce Optimizer, sodass die Produktbilder in der vorgesehenen Reihenfolge angezeigt werden.<!--MDEE-1468-->

### Version 1.1.0

_2. September 2026_

![Neu](../assets/new.svg) **Kategorieattribute sind jetzt in der Katalogsynchronisierung enthalten**-Die [!DNL Adobe Commerce Optimizer Connector] synchronisiert jetzt Kategorieattribute und ihre Metadaten mit [!DNL Adobe Commerce Optimizer], sodass benutzerdefinierte Kategorieattribute für das Merchandising verfügbar sind. <!--MDEE-1373-->

### Version 1.0.17

_1. September 2026_

![Fehlerbehebung](../assets/fix.svg) **Schnellere Katalogsynchronisierung für Stores mit mehreren Store-Ansichten**-Die [!DNL Adobe Commerce Optimizer Connector] filtert jetzt Produkte und Kategorien nach Store-Ansicht, bevor Feed-Daten extrahiert werden, anstatt jede Store-Ansicht zu extrahieren und die irrelevanten Ergebnisse anschließend zu verwerfen. Diese Aktualisierung reduziert die Zeit für die Synchronisierung und Neusynchronisierung von Katalogen mit vielen Store-Ansichten erheblich. <!--MDEE-1441-->

### Version 1.0.16

_7. August 2026_

![Korrektur](../assets/fix.svg) **Die Katalogsynchronisierung bleibt bei ungültiger Konfiguration nicht mehr stehen**-Es wurde ein Problem behoben, bei dem die Katalogsynchronisierung unbegrenzt ausgeführt werden konnte, wenn die Konfiguration [!DNL Adobe Commerce Optimizer Connector] fehlte oder ungültig war. Die Synchronisierung wird jetzt abgeschlossen und protokolliert eine Warnung, anstatt fortzufahren. <!--MDEE-1413-->

![Fehlerbehebung](../assets/fix.svg) **Zuverlässigere [!DNL Adobe Commerce Optimizer] Admin-Anfragen**-Es wurde ein Problem behoben, bei dem [!DNL Adobe Commerce Optimizer Connector] eine falsche URL für [!DNL Adobe Commerce Optimizer] Admin-Anfragen verwenden konnte, was dazu führen konnte, dass diese Anfragen fehlschlugen. <!--COMOPT-2288-->

![Fehlerbehebung](../assets/fix.svg) **Zuverlässigere Aktualisierungs- und Patch-Vorgänge**-Es wurde ein Problem behoben, bei dem Aktualisierungs- und Patch-Vorgänge auf die falsche Umgebung abzielen konnten, was dazu führen konnte, dass die Anfragen fehlschlugen. <!--COMOPT-2288-->

### Version 1.0.15

_10. Juli 2026_

![Korrektur](../assets/fix.svg) Es wurde Sortierunterstützung zum Feed Kategorien hinzugefügt. <!--MDEE-1409-->

### Version 1.0.14

_11. Juni 2026_

![Fehlerbehebung](../assets/fix.svg) **PHP 8.5-Kompatibilität** - Das [!DNL Adobe Commerce Optimizer Connector] unterstützt jetzt PHP 8.5, sodass Sie Ihre [!DNL Adobe Commerce]-Umgebung aktualisieren können, ohne die Connector-Funktionalität oder die Katalogsynchronisierung zu unterbrechen. <!--MDEE-1388-->

![Korrektur](../assets/fix.svg) **Aktualisierung der Preisbücher nach Währungsänderungen** - Aktualisierte Preise werden nach Währungsänderungen automatisch in Adobe Commerce Optimizer übernommen. <!--MDEE-1384-->

![Korrektur](../assets/fix.svg) **Die Navigation berücksichtigt deaktivierte oder ausgeblendete übergeordnete Kategorien** - Produkte aus deaktivierten oder ausgeblendeten Kategoriehierarchien werden in Navigationserlebnissen nicht mehr unerwartet angezeigt.<!--MDEE-1385-->

![Fehlerbehebung](../assets/fix.svg) **Konsistente Kategorie-URLs nach Staging-Updates** - Kategorie-Links und die Navigation bleiben nach der Anwendung von Staging-Updates korrekt. <!--MDEE-1395-->

### Version 1.0.13

_6. Mai 2026_

![Fehlerbehebung](../assets/fix.svg) **Verbesserte [!DNL Adobe Commerce Optimizer Connector]-Konfigurationsanweisungen** - Aktualisierung der Konfigurationsseite [!DNL Adobe Commerce Optimizer] in Commerce Admin mit dem Link zum _[!DNL Adobe Commerce Optimizer Connector]-Integrationshandbuch_.
<!--COMOPT-1922-->

![Fehlerbehebung](../assets/fix.svg) **[!DNL Adobe Commerce Optimizer Connector]Verbesserung der Metadaten** - [!DNL Adobe Commerce Optimizer Connector] fügt nun seine installierte Version in die Metadaten-Kopfzeile ein. Diese Verbesserung ermöglicht es Teams, während der Fehlerbehebung oder bei Support-Interaktionen schnell zu ermitteln, welche Connector-Version verwendet wird.<!--MDEE-1323-->

### Version 1.0.12

_2. April 2026_

![Neu](../assets/new.svg) **Unterstützung für den Kategorien-Feed wurde im Befehl `saas:resync` hinzugefügt**-Mit dem CLI-Befehl `saas:resync` können Sie jetzt Ihre neuesten Kategoriedaten einfach aktualisieren und anzeigen:

```shell
bin/magento saas:resync --feed=categories
```

### Version 1.0.11

_10. März 2026_

![Problem behoben](../assets/fix.svg) Es wurde ein Kompatibilitätsproblem behoben, durch das der Zugriff auf die Konfigurationsseite [!DNL Commerce Services Connector] über die Menüs **[!UICONTROL System]** und **[!UICONTROL Configuration]** von Commerce Admin blockiert wurde, wenn [!DNL Adobe Commerce Optimizer Connector] auf einer [!DNL Adobe Commerce]-Instanz installiert ist.  Jetzt können Sie auf die Konfigurationsseite [!DNL Commerce Services Connector] zugreifen, wenn beide Erweiterungen installiert sind. <!--MDEE-1322-->


### Version 1.0.10

_9. März 2026_

![Fehlerbehebung](../assets/fix.svg) Wenn Sie auf die Seite **[!UICONTROL Data Feed Sync Status]** zugreifen, bevor Sie die Connector-Konfiguration abgeschlossen haben, werden Sie jetzt automatisch zur Seite für die Connector-Konfiguration weitergeleitet. Dieser geführte Fluss stellt sicher, dass die Connector-Einrichtung abgeschlossen ist, und hilft, Fehler zu vermeiden, die durch fehlende Konfigurationseinstellungen verursacht werden, die zu fehlgeschlagenen oder unvollständigen Statuselementen führen könnten.<!--MDEE-1296-->

### Version 1.0.9

_1. März 2026_

Version mit allgemeiner Verfügbarkeit von [!DNL Adobe Commerce Optimizer Connector].

>[!NOTE]
>
>Wenn Sie am Beta-Programm für [!DNL Adobe Commerce Optimizer Connector] teilgenommen haben und eine frühere Version der Erweiterung installiert haben, aktualisieren Sie auf die Version für allgemeine Verfügbarkeit, um die neuesten Aktualisierungen zu erhalten.
