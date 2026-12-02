---
title: Beschränkungen und Grenzen
description: Erfahren Sie, was die [!DNL Adobe Brand Visibility]-Integration für jede Katalogquelle automatisiert, wo Ihr Team weiterhin verantwortlich bleibt und welche Einschränkungen die Abdeckung hat.
role: Admin, User, Leader
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 1%
---
# Beschränkungen und Grenzen

Auf dieser Seite erfahren Sie, was die [!DNL Adobe Brand Visibility]-Integration automatisiert und wo Ihr Team weiterhin verantwortlich ist.

## Was Adobe tut und was sich nicht ändert {#responsibilities}

| Katalogquelle | Adobe-Handles | Ihr Team übernimmt Folgendes |
| --- | --- | --- |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal, oder [!DNL Adobe Commerce as a Cloud Service] | Wendet die genehmigte Kataloganreicherung auf Produktfelder an. | Beheben von Konflikten mit anderen Aufnahmeprozessen Siehe [Katalogüberschreibungen und -aufnahme](enrich-products/enrich-product-catalog.md#overrides-ingestion). |
| [!DNL Adobe Commerce Optimizer] | Speichert die genehmigte Kataloganreicherung als Ebene. Der Basiskatalog bleibt unverändert. | Konfigurieren von Katalogansichten, die die Ebene [!DNL Adobe Brand Visibility] enthalten. |
| Commerce-Plattform eines Drittanbieters | Speichert die genehmigte Kataloganreicherung in [!DNL Adobe Commerce Optimizer] und gibt Aktualisierungsereignisse aus. Adobe schreibt nie direkt auf Ihre Plattform. | Aufnehmen des Katalogs in [!DNL Adobe Commerce Optimizer] und Erstellen der Rücksynchronisierungsintegration, die bestimmt, was wann und in welche Felder geschrieben wird. |

Für jede Quelle wird die PDP-Anreicherung nur KI-Agenten am CDN-Edge bereitgestellt und ändert weder Ihren Katalog noch Ihren Storefront-Code oder Ihr Commerce-Backend.

## Crawlen- und Bot-Lesbarkeit {#crawling}

Catalog and PDP Insights gehen davon aus, dass LLM-relevante Bots auf die gewünschten URLs zugreifen können und dass die Seiten so strukturiert sind, dass die automatisierte Analyse zuverlässig ist. Diese Faktoren können die Abdeckung verringern:

- Roboterregeln, die KI-Crawler blockieren
- Authentifizierungs- oder Login-Wall
- Geoblocking
- Umfangreiche Personalisierung

## Skalierung {#scale-limits}

Große Kataloge und eine hohe URL-Anzahl können die Belastung durch crawlen, Analyse und Edge-Bereitstellung erhöhen.

<!-- TBD (SME): Add specific limits, such as maximum SKUs, URLs per store view, store views per brand, or ingestion rate limits. If none apply, remove this section. -->

## Verwandte Themen {#related-topics}

- [Übersicht über die Integration](overview.md)
- [Voraussetzungen](prerequisites.md)
- [Anreicherungsübersicht](enrich-products/overview.md)
