---
title: Installieren des MCP-Authentifizierungsaktivierungsmoduls für Erstkäufer
description: Installieren Sie das Modul zur Aktivierung der Shopper-MCP-Authentifizierung auf [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal, um den OAuth 2.0-Server hinzuzufügen und Ihren Store beim Shopper-MCP-Server zu registrieren.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 4f38353c1d4b900f6452dfe57aba87e0d719965b
workflow-type: tm+mt
source-wordcount: '255'
ht-degree: 0%
---

# Installieren des MCP-Authentifizierungsaktivierungsmoduls für Erstkäufer

[!BADGE Nur PaaS]{type=Informative url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."}

Das Aktivierungsmodul für die MCP-Authentifizierung für Erstkäufer fügt den [!DNL Adobe Commerce] OAuth 2.0-Server hinzu, mit dem sich Erstkäufer über einen KI-Agenten anmelden können, und mit dem Sie Ihren Store beim MCP-Server für Erstkäufer registrieren können. Dies ist der erste Schritt in [Einrichten der Shopper-Authentifizierung](../authentication.md).

## Wenn Sie dieses Modul benötigen {#when-needed}

| Sie möchten, dass Agenten | Modul benötigt? |
| --- | --- |
| Produkte suchen, durchsuchen und vergleichen | Nein |
| Verwalten eines Gästekorbs | Nein |
| Lesen oder aktualisieren Sie den Warenkorb, die Bestellungen, Adressen, das Profil oder die Wunschliste eines angemeldeten Käufers | Ja, auf [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal |

Das Modul stellt keine Katalogdaten bereit. Siehe [Voraussetzungen](../prerequisites.md#catalog-data).

[!DNL Adobe Commerce as a Cloud Service] enthält diese Funktionen, sodass Sie das Modul dort nicht installieren müssen.

<!-- TBD (SME, dilie or Codrina): Confirm that store registration (Activate on the Shopper MCP page) is needed only for shopper authentication, and not for guest product discovery or guest cart connections. If every store must register, update the table above. -->

## Bevor Sie beginnen {#before-you-begin}

- Schließen Sie die [Voraussetzungen](../prerequisites.md) ab.
- Konfigurieren Sie die Commerce Services Connector-API-Schlüssel für die Produktions- oder Sandbox-Umgebung, die Sie verbinden möchten. Siehe [Commerce Services-Connector](https://experienceleague.adobe.com/de/docs/commerce/user-guides/integration-services/saas).

## Installieren des Moduls {#install}

1. Fügen Sie das Modul hinzu. Außerdem wird der [!DNL Adobe Commerce] OAuth 2.0-Server (`adobe-commerce/module-oauth2-server`) installiert:

   ```bash
   composer require adobe-commerce/module-shopper-mcp-enablement
   bin/magento setup:upgrade
   ```

1. Kompilieren Sie im Produktionsmodus den Code und stellen Sie statische Inhalte bereit.

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy
   ```

Der OAuth 2.0-Server ist aktiv, sobald das Modul installiert ist.

## Nächster Schritt {#next-step}

[Einrichten der Kundenauthentifizierung](../authentication.md)
