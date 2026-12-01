---
title: Voraussetzungen für die Integration von [!DNL Adobe Brand Visibility]
description: Überprüfen Sie die Zugriffs-, Umgebungs- und Storefront-Anforderungen zum Verbinden eines Commerce-Katalogs mit [!DNL Adobe Brand Visibility].
role: Admin, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '234'
ht-degree: 0%
---
# Voraussetzungen für die Integration von [!DNL Adobe Brand Visibility]

Bestätigen Sie diese Anforderungen, bevor Sie einen Katalog verbinden. Wenden Sie sich an Ihren Technical Account Manager, um Zugriff auf die Commerce-Katalogintegration zu erhalten.

## Alle Katalogquellen {#all-sources}

- **Bereitstellung:** Ihre Organisation ist für [!DNL Adobe Brand Visibility] vorgesehen und Sie sind berechtigt, Markenverbindungen zu verwalten.
- **Umfang:** Sie wissen, welche Marke und welche Store-Ansicht verbunden werden sollen, einschließlich der Storefront-URL und etwaiger Gebietsschema- oder Pfadpräfixe.
- **Umgebung:** Sie wissen, ob Sie eine Sandbox- oder eine Produktionsumgebung konfigurieren. Verbinden Sie Sandbox-Projekte nur dann mit Commerce-Produktionsdaten, wenn dies beabsichtigt ist.
- **Rollen:** Benutzerrollen in [!DNL Adobe Experience Cloud] und Commerce geben den Personen, die Bereitstellungen genehmigen, die Berechtigungen, die sie in beiden Systemen benötigen.
- **Crawlability:** LLM-orientierte und agentische Bots können die zu analysierenden Storefront-URLs crawlen werden. Roboterregeln, Authentifizierung, Geoblocking und umfassende Personalisierung können die Abdeckung verringern. Siehe [Beschränkungen und Grenzen](boundaries-limits.md#crawling).

## Source-spezifische Anforderungen {#source-specific}

| Katalogquelle | Zusätzliche Anforderungen |
| --- | --- |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal, oder [!DNL Adobe Commerce as a Cloud Service] | Die erforderlichen Commerce-Services und die Katalogkonnektivität sind aktiviert und funktionieren ordnungsgemäß. Ein Commerce-Administrator kann die Umgebungs-ID, die Website, die Store- und Store-Ansichtscodes sowie einen API-Schlüssel bereitstellen. |
| [!DNL Adobe Commerce Optimizer] | Der Katalog ist in [!DNL Adobe Commerce Optimizer] verfügbar und synchronisiert. Ihr technischer Kundenbetreuer steht zur Verfügung, um die Mandantenverbindung abzuschließen. |
| Commerce-Plattform eines Drittanbieters | Einen [!DNL Adobe Commerce Optimizer]-Mandanten, ein [!DNL Adobe Developer Console]-Projekt und die erforderlichen API-Services. Siehe [Voraussetzungen von Drittanbietern](connect-to-abv/third-party/overview.md#prerequisites). |

## Nächster Schritt {#next-step}

[Verbindungspfad auswählen](connect-to-abv/overview.md).
