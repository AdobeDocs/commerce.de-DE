---
title: Voraussetzungen für MCP-Server
description: Überprüfen Sie die Commerce-Services, Katalogdaten und Zugriffsanforderungen für die Verbindung Ihrer [!DNL Adobe Commerce]-Bereitstellung mit dem MCP-Server von Shopper.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 7d7310758c3dcf9b4564a31e548b3f9dd5bc213b
workflow-type: tm+mt
source-wordcount: '614'
ht-degree: 1%
---

# Voraussetzungen

MCP-Server von Käufern beantwortet Anfragen mit Commerce-Services wie Katalog-, Such- und Recommendations-Services. Welche Services Sie eingerichtet haben und wie, hängt von Ihrer Bereitstellung ab. Für jede Bereitstellung müssen die Services, die für Ihre Anwendungsfälle benötigt werden, konfiguriert und in Verwendung sein. Das Installieren oder Einschließen eines Service reicht nicht aus.

Führen Sie die folgenden Schritte in der richtigen Reihenfolge aus.

## Schritt 1: Bereitstellungstyp identifizieren {#deployment}

| Bereitstellung | Commerce Services | Einrichtung |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | Eingeschlossen | [Schritt 2](#catalog-data) überspringen. [Services konfigurieren](#services), die für Ihre Anwendungsfälle erforderlich sind. |
| [!DNL Adobe Commerce Optimizer] | Eingeschlossen | [Schritt 2](#catalog-data) überspringen. [Services konfigurieren](#services), die für Ihre Anwendungsfälle erforderlich sind. |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal | Separat installiert | [Katalogdaten bereitstellen](#catalog-data), dann [Services konfigurieren](#services), die für Ihre Anwendungsfälle erforderlich sind. |

## Schritt 2: Katalogdaten verfügbar machen {#catalog-data}

Dieser Schritt gilt nur für [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal. Eine Option auswählen:

| Option | Verwendungszeitpunkt |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | Sie verwenden [!DNL Catalog Service] bereits oder planen Folgendes. |
| [Aktivierungsmodul für MCP-Katalog für Erstkäufer](install-enablement-module.md) | Sie möchten Katalogdaten in [!DNL Adobe Commerce] SaaS-Services exportieren, ohne [!DNL Catalog Service] einzurichten. |

>[!IMPORTANT]
>
>Das MCP Catalog Enablement-Modul von Shopper gibt Kataloginformationen, einschließlich Produkte, Attribute, Preise und Kategorien, mit Adobe SaaS-Services frei. Bevor Sie sie installieren, überprüfen Sie, ob Ihr Unternehmen diese Datenfreigabe genehmigt.

## Schritt 3: Konfigurieren Sie die benötigten Dienste {#services}

Bitten Sie Ihren Commerce-Administrator, jeden Service zu konfigurieren, den Sie für Ihre Anwendungsfälle benötigen:

| Service | Was dadurch ermöglicht wird | Verwendet von |
| --- | --- | --- |
| Katalogdaten: [[!DNL Catalog Service]](/help/catalog-service/overview.md) oder das [Modul zur Aktivierung des MCP-Katalogs für Käufer](#catalog-data) ([!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal). Enthalten in [!DNL Adobe Commerce as a Cloud Service] und [!DNL Adobe Commerce Optimizer]. | Produkt-, Kategorie- und Variantendaten | Alle Tools zur Produkterkennung |
| [[!DNL Live Search]](/help/live-search/overview.md) ([!DNL Adobe Commerce]) oder [Produkterkennung](/help/optimizer/merchandising/rules/overview.md) ([!DNL Adobe Commerce Optimizer]) | Produktsuche, Suchfacetten und Kategoriesuche | `product_search`, `searchable_attributes`, `product_facets`, `search_categories`. Siehe [Schritt 4](#live-search). |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) ([!DNL Adobe Commerce]) oder [Recommendations](/help/optimizer/merchandising/recommendations/overview.md) ([!DNL Adobe Commerce Optimizer]) | Produktempfehlungen | `product_recommendations` |
| [[!DNL Payment Services]](/help/payment-services/guide-overview.md) ([!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal, [!DNL Adobe Commerce as a Cloud Service]) | Brieftaschen-Zahlungen, z. B. [!DNL Google Pay] | `get_payment_configuration`, `create_payment_order`, `get_payment_order`. Siehe [Einrichten [!DNL Google Pay]](payments-integration.md). |

## Schritt 4: Einrichten der Suche {#live-search}

Wie sich die Such-Tools verhalten, hängt von Ihrer Sucheinrichtung ab:

| Ihre Sucheinrichtung | Ergebnis |
| --- | --- |
| [!DNL Live Search] oder die Produkterkennung ist konfiguriert | Der MCP-Server von Shopper verwendet Ihre Suchkonfiguration, einschließlich Facetten, Rangfolgen und Merchandising-Regeln. KI-Agenten geben dieselben Ergebnisse zurück, die Kundinnen und Kunden in Ihrer Storefront sehen. |
| Kein Suchdienst konfiguriert | MCP-Server des Erstkäufers greift auf eine einfache Suche zurück. Die Ergebnisse können von denen in Ihrer Storefront abweichen. |
| Sie verwenden einen anderen Suchanbieter, z. B. [!DNL Algolia] | Sie müssen [!DNL Live Search] nicht einrichten. Holen Sie die APIs Ihres Anbieters mit [benutzerdefinierten Tools](custom-tools/create-server.md), auf die [frühzeitig zugegriffen wird](early-access.md), in den MCP-Server von Shopper. |

Um konsistente Ergebnisse zu erzielen, konfigurieren Sie [!DNL Live Search] im Commerce-Admin, selbst wenn Ihre Storefront es nicht verwendet.

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure the search behavior that Shopper MCP Server uses, and whether the basic search fallback also applies to Adobe Commerce Optimizer. -->

## Schritt 5 (optional): Installieren des MCP-Authentifizierungsaktivierungsmoduls für Erstkäufer {#authentication}

Installieren Sie dieses Modul nur, wenn Agenten für angemeldete Käufer handeln müssen, z. B. für einen authentifizierten Checkout, und nur auf [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal. Das Modul stellt keine Katalogdaten bereit. Siehe [Wenn Sie dieses Modul benötigen](authentication/install-module.md#when-needed).

- [!DNL Adobe Commerce as a Cloud Service] enthält die Funktionen des Moduls. Navigieren Sie zu [Einrichten der Shopper-Authentifizierung](authentication.md).
- [!DNL Adobe Commerce Optimizer] verwendet das Modul nicht. Siehe [Einrichten der Shopper-Authentifizierung für Adobe Commerce Optimizer](authentication/aco-merchant.md).

## Zugriff erhalten {#request-access}

Produktsuche und Warenkorbverwaltung sind allgemein verfügbar. Kunden, die am Early-Access-Programm teilnehmen, stehen Checkout- und benutzerdefinierte Tools zur Verfügung. Informationen zum Beitritt finden Sie unter [Frühzeitiger Zugriff](early-access.md).

Adobe weist einen Endpunkt und Verbindungsdetails für Ihren Mandanten und Ihre Umgebung zu. Um sie zu erhalten, wenden Sie sich an Ihren [!DNL Adobe Commerce]-Support-Mitarbeiter. Testen Sie sie in einer Nicht-Produktionsumgebung, bevor Sie sie in der Produktion einsetzen.

## Nächste Schritte {#next-step}

| Bereitstellung | Nächster Schritt |
| --- | --- |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal | Wenn Sie das Modul in Schritt 2 ausgewählt haben, [installieren Sie das Modul zur Aktivierung des MCP-Katalogs für Erstkäufer](install-enablement-module.md). Für angemeldete Kunden: [Installieren Sie das Modul zur Aktivierung der MCP-Authentifizierung für Kunden](authentication/install-module.md). Dann [Verbindung zum MCP-Server des Erstkäufers herstellen](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | Für angemeldete Käufer: [Einrichten der Kundenauthentifizierung](authentication.md). Dann [Verbindung zum MCP-Server des Erstkäufers herstellen](connect.md). |
| [!DNL Adobe Commerce Optimizer] | [Verbindung zum MCP-Server des Erstkäufers herstellen](connect.md). |
