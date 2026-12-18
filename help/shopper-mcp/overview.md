---
title: MCP-Server-Übersicht
description: Erfahren Sie, wie der MCP-Server es KI-Assistenten ermöglicht, Ihren [!DNL Adobe Commerce]-Katalog zu durchsuchen, Warenkörbe zu verwalten und Käufer auszuchecken sowie zu ermitteln, welche Tools jede Bereitstellung unterstützt.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 006b1c7eca1622f6e8eb4695a8df175de262fa99
workflow-type: tm+mt
source-wordcount: '725'
ht-degree: 0%
---

# MCP-Server-Übersicht

Mit dem [!DNL Adobe Commerce] Shopper-MCP-Server können kompatible KI-Assistenten MCP-Tools (Model Context Protocol) für die Katalogerkennung, die Warenkorbverwaltung und den Checkout verwenden. Dadurch werden vorhandene Commerce-Funktionen für kompatible Agenten oder Clients verfügbar gemacht, einschließlich [[!DNL Adobe Brand Concierge]](/help/comm-bc-integration/overview.md), sodass der Client die zugrunde liegenden REST- oder GraphQL-APIs nicht direkt aufrufen muss.

MCP-Server für Käufer unterstützt [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal, [!DNL Adobe Commerce as a Cloud Service] und [!DNL Adobe Commerce Optimizer].

## Funktionsweise {#how-it-works}

Ein MCP-Client sendet JSON-RPC 2.0-Anfragen über HTTP an den MCP Server-Endpunkt von Shopper, der für die Zielumgebung konfiguriert ist. Anforderungskopfzeilen identifizieren den Mandanten und die Umgebung und geben den Datenbereich an: Website-, Store- und Store-Ansicht für [!DNL Adobe Commerce] in der Cloud oder lokal oder Katalogansicht für [!DNL Adobe Commerce as a Cloud Service with CCDM] und [!DNL Adobe Commerce Optimizer]. Der MCP-Server des Erstkäufers verwendet diesen Kontext, um die Anfrage zu verarbeiten, und dann:

- Beantwortet Anfragen zur Produkterkennung von Commerce-Services wie Katalog-, Such- und Recommendations-Services.
- Leitet Warenkorb- und Checkout-Anfragen an Ihr Commerce-Backend weiter.
- leitet Anfragen für [benutzerdefinierte Tools](custom-tools/create-server.md) an den [!DNL Adobe App Builder]-Server weiter, den Sie registrieren.

## Anwendungsszenarien {#use-cases}

Kompatible Agenten können die verfügbaren Tools verwenden, um diese Storefront-Szenarien zu unterstützen:

- **Produkte suchen.** Interpretieren Sie die Anfrage eines Käufers, durchsuchen Sie den Katalog und verfeinern Sie die Ergebnisse mit Filtern oder Kategoriekontext.
- **Produkte auswerten.** Rufen Sie Produktdetails und konfigurierbare Varianten ab, fassen Sie Unterschiede zwischen Produkten zusammen und schlagen Sie, falls Empfehlungen konfiguriert sind, verwandte Produkte vor.
- **Warenkorb verwalten.** Fügen Sie Produkte zu einem Gästekorb hinzu, zeigen Sie Inhalte und Summen an, ändern Sie Mengen und entfernen Sie Artikel.
- **Als Gast auschecken** ([Early Access](early-access.md)). Sammeln Sie Details zur Gast-Kasse, bieten Sie Versand- und Zahlungsoptionen an und platzieren Sie die Bestellung, nachdem der Käufer dies bestätigt hat. Siehe [Bestellung aufrufen für den Gast-Checkout](tools-reference.md#guest-checkout). Zum Akzeptieren von [!DNL Google Pay] siehe [Einrichten [!DNL Google Pay]](payments-integration.md).
- **Als angemeldeter Käufer auschecken** ([Early Access](early-access.md)). Nachdem sich der Käufer vom Agenten angemeldet hat, verwenden Sie seinen Warenkorb, seine Adressen und sein Konto zum Auschecken und Nachschlagen seiner Bestellungen. Siehe [Einrichten der Shopper-Authentifizierung](authentication.md).

Die Tools und Abhängigkeiten der einzelnen Szenarien finden Sie in der [Tools-Referenz](tools-reference.md).

Das folgende Video zeigt einen Demo-Shopping-Assistenten, der den Shopper-MCP-Server verwendet, um die Produkterkennung, die Warenkorbverwaltung und den Checkout in einem Gespräch zusammenzuführen.

>[!VIDEO](https://video.tv.adobe.com/v/3492321?captions=ger)

## Verfügbarkeit nach Bereitstellung {#availability}

| Tool-Gruppe | [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal | [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce Optimizer] |
| --- | --- | --- | --- |
| [Produkterkennung](tools-reference.md#product-discovery) | Allgemein verfügbar | Allgemein verfügbar | Allgemein verfügbar |
| [Warenkorb-Verwaltung](tools-reference.md#cart-management) | Allgemein verfügbar | Allgemein verfügbar | Nicht verfügbar ([!DNL Adobe Commerce Optimizer] hat kein Commerce Transaction Backend). Verwenden Sie [benutzerdefinierte Tools](custom-tools/create-server.md) (geplant), die auf den APIs Ihres Drittanbieter-Commerce-Systems basieren. |
| [Checkout](tools-reference.md#checkout) | [Frühzeitiger Zugriff](early-access.md) | [Frühzeitiger Zugriff](early-access.md) | Nicht verfügbar ([!DNL Adobe Commerce Optimizer] hat kein Commerce Transaction Backend). Verwenden Sie [benutzerdefinierte Tools](custom-tools/create-server.md) (geplant), die auf den APIs Ihres Drittanbieter-Commerce-Systems basieren. |
| [Benutzerdefinierte Tools](custom-tools/create-server.md) | [Frühzeitiger Zugriff](early-access.md) | [Frühzeitiger Zugriff](early-access.md) | Geplant |

Die Verfügbarkeit der Tools hängt auch von der Aktivierung der Funktionen und der Mandantenkonfiguration ab. Die Live-Antwort `tools/list` für Ihre Verbindung ist autorisierend. Die Funktionen für den frühzeitigen Zugriff und das Anfordern einer Einladung finden Sie unter [Frühzeitiger Zugriff](early-access.md).

## Regionale Verfügbarkeit {#regions}

| Bereitstellung | Unterstützte Regionen | Andere Regionen |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | Nordamerika (NA), Europäische Union (EU), Australien (AU), Großbritannien (UK), Singapur (SG), Indien (IN) und Japan (JP) | Demnächst verfügbar |
| [!DNL Adobe Commerce Optimizer] | Nordamerika (NA), Europäische Union (EU), Australien (AU), Großbritannien (UK), Singapur (SG), Indien (IN) und Japan (JP) | Demnächst verfügbar |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal | Nordamerika (NA) | Alle Regionen führen nach Nordamerika |

Checkout- und Zahlungstools sind nur in Nordamerika (NA), der Europäischen Union (EU), Großbritannien (UK), Singapur (SG) und Australien (AU) für den frühzeitigen Zugang verfügbar. Sie sind in Indien (IN) und Japan (JP) noch nicht verfügbar, auch nicht für einen frühen Zugang. Siehe [Frühzeitiger Zugriff](early-access.md#regions).

## Erste Schritte {#get-started}

Folgen Sie dem Pfad für Ihre Bereitstellung. Details zu den einzelnen Schritten finden Sie unter [Voraussetzungen](prerequisites.md).

| Bereitstellung | Pfad |
| --- | --- |
| [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal | &#x200B;1. Die [Voraussetzungen](prerequisites.md).<br>2 erfüllen. Optional, für den authentifizierten Checkout: [Installieren Sie das Modul zur Aktivierung der Shopper-MCP-Authentifizierung](authentication/install-module.md), und [richten Sie dann die Shopper-Authentifizierung ein](authentication.md).<br>3. [Verbindung zum MCP-Server des Erstkäufers herstellen](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | &#x200B;1. Die [Voraussetzungen](prerequisites.md).<br>2 erfüllen. Optional, für authentifizierten Checkout: [Einrichten der Shopper-Authentifizierung](authentication.md).<br>3. [Verbindung zum MCP-Server des Erstkäufers herstellen](connect.md). |
| [!DNL Adobe Commerce Optimizer] | &#x200B;1. Die [Voraussetzungen](prerequisites.md).<br>2 erfüllen. [Verbindung zum MCP-Server des Erstkäufers herstellen](connect.md).<br>3. Optional für den Checkout: Erstellen Sie [benutzerdefinierte Tools](custom-tools/create-server.md), die die Checkout-APIs Ihres Drittanbietersystems für den Handel aufrufen, und [richten Sie dann die Kundenauthentifizierung für benutzerdefinierte Tools ein](authentication/aco-merchant.md) und [richten Sie Ihren KI-Agenten ein](authentication/aco-agent.md). Benutzerdefinierte Tools für [!DNL Adobe Commerce Optimizer] sind geplant. |

Auf [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder On-Premise und [!DNL Adobe Commerce as a Cloud Service] können Sie auch [benutzerdefinierte Tools](custom-tools/create-server.md) für geschäftsspezifische Funktionen erstellen.

## Verwandte Dokumentation {#related}

- [&#x200B; [!DNL Adobe Brand Concierge]  mit Commerce integrieren](/help/comm-bc-integration/overview.md)
- [Einrichten von Commerce-Services](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [Schaufenster](/help/information-center/storefronts/overview.md)
