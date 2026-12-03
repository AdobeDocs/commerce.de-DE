---
title: Installieren des MCP Catalog Enablement-Moduls für Käufer
description: Installieren Sie das MCP-Katalog-Aktivierungsmodul für Erstkäufer auf [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal, um Katalogdaten für den MCP-Server für Erstkäufer zu exportieren.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '197'
ht-degree: 0%
---

# Installieren des MCP Catalog-Aktivierungsmoduls für Erstkäufer

Das Modul zur Aktivierung des MCP-Katalogs für Erstkäufer ist eine optionale Möglichkeit für [!DNL Adobe Commerce] in Cloud-Infrastrukturen oder lokalen Bereitstellungen, Katalogdaten für den MCP-Server für Erstkäufer verfügbar zu machen. Er exportiert Katalogdaten aus Ihrer Commerce-Instanz in [!DNL Adobe Commerce] SaaS-Services. Wenn Sie [!DNL Catalog Service] bereits verwenden, benötigen Sie dieses Modul nicht.

Das Modul stellt nur Katalogdaten bereit. Es werden nicht [!DNL Live Search] oder [!DNL Product Recommendations] konfiguriert. Siehe [Konfigurieren der benötigten Dienste](prerequisites.md#services).

## Bevor Sie beginnen {#before-you-begin}

- Bestätigen Sie, dass Ihr Unternehmen die Freigabe von Kataloginformationen, einschließlich Produkten, Attributen, Preisen und Kategorien, mit Adobe SaaS-Services genehmigt.
- Vergewissern Sie sich, dass Cron-Aufträge und Indexer ausgeführt werden.

## Installieren des Moduls {#install}

1. Fügen Sie das Modul hinzu und installieren Sie es:

   ```bash
   composer require magento/module-storefront-mcp-enablement --no-update
   composer update magento/module-storefront-mcp-enablement --with-dependencies
   bin/magento setup:upgrade
   ```

1. Konfigurieren der Commerce Services Connector-API-Schlüssel.

   <!-- TBD (SME): Link to the Commerce Services Connector configuration topic. -->

1. Startet die Erstsynchronisierung des Katalogs:

   ```bash
   bin/magento saas:resync --feed productattributes
   bin/magento saas:resync --feed products
   bin/magento saas:resync --feed scopesCustomerGroup
   bin/magento saas:resync --feed scopesWebsite
   bin/magento saas:resync --feed prices
   bin/magento saas:resync --feed productoverrides
   bin/magento saas:resync --feed variants
   bin/magento saas:resync --feed categories
   bin/magento saas:resync --feed categoryPermissions
   ```

Die anfängliche Synchronisierung kann je nach Kataloggröße und Komplexität etwa 30 Minuten bis mehrere Stunden dauern.

Einzelheiten dazu, wie das Modul benutzerdefinierte Produkttypen verarbeitet, finden Sie unter [Unterstützung für benutzerdefinierte Produkttypen im SaaS-Katalogdatenexport](/help/data-export/custom-product-types.md).

## Nächster Schritt {#next-step}

[Verbindung zum MCP-Server des Kunden herstellen](connect.md)
