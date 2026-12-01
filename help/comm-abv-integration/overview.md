---
title: Commerce-Kataloge mit [!DNL Adobe Brand Visibility] integrieren
description: Erfahren Sie, wie die Verbindung eines Adobe Commerce-, Adobe Commerce Optimizer- oder Drittanbieter-Commerce-Katalogs mit [!DNL Adobe Brand Visibility] KI-Assistenten dabei hilft, Ihre Produkte zu finden, zu verstehen und zu empfehlen.
role: Admin, User, Leader, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 1%
---
# Commerce-Kataloge mit [!DNL Adobe Brand Visibility] integrieren

[!DNL Adobe Brand Visibility] ist eine Unternehmenslösung, mit der Marken überwachen, analysieren und optimieren können, wie ihre Inhalte in Antworten von großen Sprachmodellen (LLMs) und KI-Assistenten angezeigt werden. Da Käufer zunehmend KI-Tools verwenden, um Produkte zu recherchieren und zu entdecken, hilft [!DNL Adobe Brand Visibility], sicherzustellen, dass Ihre Marke und Ihr Katalog korrekt zitiert und im Kontext angezeigt werden.

Durch das Verbinden eines Commerce-Katalogs kann [!DNL Adobe Brand Visibility] von Einblicken aus umfangreichen Inhalten zu **Empfehlungen mit Katalogen** wechseln. Sie können:

- **Identifizieren** von Lücken und Inkonsistenzen in Katalogdaten, wie z. B. Titeln, Beschreibungen und strukturierten Attributen, die sich darauf auswirken, wie LLMs Ihre Produkte interpretieren.
- **Überprüfen** empfohlene Verbesserungen mit unterstützendem Kontext, einschließlich Begründungen und Vorher-Nachher-Vergleichen.
- **Genehmigte Optimierungen für Ihren Katalog und Ihre Storefront bereitstellen** und bei Bedarf zurücksetzen.

Ihr Katalog bleibt die Quelle der Wahrheit. Sie können jeden Vorschlag überprüfen und genehmigen, bevor er live geschaltet wird.

>[!NOTE]
>
>In diesem Handbuch wird der Commerce-Teil der Integration behandelt. Allgemeine Informationen zu [!DNL Adobe Brand Visibility] finden Sie in der [[!DNL Adobe Brand Visibility] Dokumentation](https://experienceleague.adobe.com/en/docs/brand-visibility/using/home).

## Für wen ist dieses Handbuch? {#who-this-is-for}

- **Digitale Marketer und Merchandiser**, die möchten, dass Produktdaten in KI-generierten Antworten korrekt und konsistent sind, und eine kontrollierte Methode benötigen, um die Katalogkopie skaliert zu verbessern.
- **Commerce-Administratoren**, die für die Katalogintegrität, die Admin-Prozesse und die Integrationen (API, CSV, PIM) verantwortlich sind, die Produktattribute befüllen.
- **Entwickler**, die die für eine Commerce-Plattform eines Drittanbieters erforderlichen Aufnahme- und Synchronisierungsintegrationen erstellen.

## Anreicherungstypen {#enrichment-types}

Die Integration bietet zwei Arten der Optimierung. Weitere Informationen finden Sie in der [Anreicherungsübersicht](enrich-products/overview.md).

| | Anreicherung des Produktkatalogs | Anreicherung von Produktdetailseiten (PDP) |
| --- | --- | --- |
| Änderungen | Produktnamen und -beschreibungen | Eine KI-orientierte Version der Produktseite mit strukturierten Produktdaten |
| Wer sieht es? | Jeder, auf jedem Kanal, der Ihren Katalog verwendet | Nur KI-Agenten. Käufer sehen keine Änderungen an Ihren Seiten. |
| So wird es bereitgestellt | In den Katalog geschrieben (siehe Tabelle unten) | [Optimieren in Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview), am Edge des Content Delivery Network (CDN) |

## Unterstützte Katalogquellen {#supported-sources}

Wie die genehmigte **Kataloganreicherung** in Ihren Katalog gelangt, hängt davon ab, wo Ihr Katalog verwaltet wird. Die PDP-Anreicherung funktioniert für jede Quelle auf die gleiche Weise.

| Katalogquelle | Wohin die genehmigte Kataloganreicherung führt | Verbindungshandbuch |
| --- | --- | --- |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal, oder [!DNL Adobe Commerce as a Cloud Service] | Auf Produktfelder im Katalog [!DNL Adobe Commerce] angewendet. Admin-Benutzer können die angereicherten Werte überschreiben. | [Verbindung zu einem [!DNL Adobe Commerce] Katalog herstellen](connect-to-abv/cloud-on-prem.md) |
| [!DNL Adobe Commerce Optimizer] (einschließlich Headless) | In [!DNL Adobe Commerce Optimizer] als Katalogschicht mit dem Namen [!DNL Adobe Brand Visibility] gespeichert. Der Basiskatalog bleibt unverändert. | [Verbindung zu einem [!DNL Adobe Commerce Optimizer] Katalog herstellen](connect-to-abv/optimizer.md) |
| Commerce-Plattform eines Drittanbieters, z. B. [!DNL Salesforce B2C Commerce] oder [!DNL SAP Commerce] | In [!DNL Adobe Commerce Optimizer] als Ebene gespeichert. Ihre Synchronisierungs-Back-Integration ruft die Werte ab und schreibt sie auf Ihre Plattform. | [Funktionsweise der Integration von Drittanbietern](connect-to-abv/third-party/overview.md) |

## Datenfluss {#data-flow}

![Übersicht über die Integration](./assets/abv-integration-overview.png)

| Richtung | Was bewegt sich |
| --- | --- |
| **Externer Katalog an[!DNL Adobe Brand Visibility]** | Ihr verbundener Katalog stellt Produkt- und URL-Daten bereit, die [!DNL Adobe Brand Visibility] verwendet, um Chancen und Vorschläge zu generieren. |
| **[!DNL Adobe Brand Visibility]zu Katalog und Storefront** | Die genehmigte Kataloganreicherung wird wie in [Unterstützte Katalogquellen](#supported-sources) beschrieben geschrieben. Genehmigte PDP-Anreicherung wird über Optimieren bei Edge an KI-Agenten in der Storefront bereitgestellt. |

## Erste Schritte {#get-started}

1. Überprüfen Sie die [Voraussetzungen](prerequisites.md).
1. [Wählen Sie einen Verbindungspfad](connect-to-abv/overview.md) und verbinden Sie Ihren Katalog.
1. [Gelegenheiten zur Anreicherung überprüfen und bereitstellen](enrich-products/overview.md).

## Verwandte Themen {#related-topics}

- [Beschränkungen und Grenzen](boundaries-limits.md)
- [Versionshinweise](release-notes.md)
