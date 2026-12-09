---
title: '[!DNL Live Search] installieren oder aktualisieren'
description: Erfahren Sie mehr über die Systemanforderungen und Schritte zum Installieren oder Aktualisieren von [!DNL Live Search] über Adobe Commerce.
autotag-review: '2026-06-17T15:08:59.000Z'
role: Admin, Developer
exl-id: 45b985f1-9afb-4a07-93e8-f2fe231c5400
badgePaas: label="Nur PaaS" type="Informative" url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."
TQID: https://experienceleague.adobe.com/63Lia0NKyJV2ngoXLlcGkciK3xZWYsmtwzfkyOg5Bfw
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
last-update: 2026-12-08
source-git-commit: 388b13c7da6777f2ab3e240e68db4129a88b9e14
workflow-type: tm+mt
source-wordcount: '2987'
ht-degree: 0%
---
# [!DNL Live Search] installieren oder aktualisieren

Adobe Commerce [!DNL Live Search] und [[!DNL Catalog Service]](../catalog-service/guide-overview.md) arbeiten zusammen, um eine leistungsstarke, relevante und intuitive Suchlösung bereitzustellen. Diese Lösung ermöglicht es Ihren Kunden, schnell genau das zu finden, was sie benötigen. Insbesondere zeigt [!DNL Catalog Service] Ihre Katalogdaten für SaaS-Services an, z. B. [!DNL Live Search], die verwendet werden sollen.

Dieser Artikel enthält schrittweise Anweisungen zur Implementierung von [!DNL Live Search] mit dem [!DNL Catalog Service]. Informationen zum Aktualisieren einer vorhandenen Installation finden Sie unter [Aktualisieren der Live Search](#updating-live-search).

## Zielgruppe

Dieser Artikel richtet sich an Entwicklerinnen und Entwickler oder Systemintegratoren in Ihrem Team, die für die Installation und Konfiguration Ihrer Adobe Commerce-Instanz verantwortlich sind.

## Anforderungen

- [Adobe Commerce](https://business.adobe.com/de/products/magento/magento-commerce.html) 2.4.4+. Weitere Informationen finden Sie unter [Systemanforderungen](https://experienceleague.adobe.com/de/docs/commerce-operations/installation-guide/system-requirements){target="_blank"}.
- Ausführen von Cron-Aufträgen und Indexern

>[!IMPORTANT]
>
>Bevor Sie [!DNL Live Search] implementieren, lesen Sie den Abschnitt [Grenzen und Beschränkungen](boundaries-limits.md), um sicherzustellen, dass [!DNL Live Search] Ihren Geschäftsanforderungen entspricht.

## Wichtige Updates

- Ab [!DNL Live Search] 3.0.2 wird die Erweiterung [!DNL Catalog Service] mit der Installation gebündelt.

- Seit [!DNL Live Search] 4.0.0 wird der Suchadapter [nicht mehr unterstützt](release-notes.md#live-search-400).

## Unterstützte Plattformen

- Adobe Commerce on Cloud (ECE) : 2.4.4+
- Adobe Commerce On-Premise (EE) : 2.4.4+

>[!IMPORTANT]
>
> **HIPAA-Bereitschaft**
>
>Wenn Sie Adobe Commerce mit der HIPAA-fähigen Erweiterung und dem Add-on für das Gesundheitswesen verwenden, verarbeiten Sie keine geschützten Gesundheitsinformationen (Protected Health Information, PHI) über die Live Search. Die Live-Suche ist kein HIPAA-fähiger Service.
>
>Weitere Informationen finden Sie unter [HIPAA-Bereitschaft auf Adobe Commerce](https://experienceleague.adobe.com/de/docs/commerce-admin/start/compliance/hipaa-ready-service/overview) und in der Anleitung für [Vorgänge](https://experienceleague.adobe.com/de/docs/commerce-admin/start/compliance/hipaa-ready-service/operations), in der die Live-Suche unter den nicht HIPAA-fähigen Commerce-Services aufgeführt ist.

## Workflow-Übersicht

Für das Onboarding von [!DNL Live Search] müssen Sie:

1. [Installieren](#install) der Erweiterung [!DNL Live Search]
1. [Konfigurieren](#configure) der API-Schlüssel
1. [Katalogdaten synchronisieren](#sync)
1. [Überprüfen](#verify), ob die Katalogdaten exportiert wurden
1. [Konfigurieren](#configuredata) der Daten
1. [Verbindung testen](#test)
1. [Überprüfen](#capture), ob Ereignisse Daten erfassen
1. [Storefront anpassen](#customize)

## &#x200B;1. Installieren der Erweiterung [!DNL Live Search] {#install}

[!DNL Live Search] wird als Erweiterung vom [Adobe Marketplace](https://commercemarketplace.adobe.com/magento-live-search.html) bis zum [Composer](https://getcomposer.org/) installiert. Nach der Installation und Konfiguration von [!DNL Live Search] beginnt Adobe [!DNL Commerce] mit der Freigabe von Such- und Katalogdaten für SaaS-Services. An dieser Stelle können *Admin*-Benutzer Suchfacetten, Synonyme und Merchandising-Regeln einrichten, anpassen und verwalten.

>[!BEGINTABS]

>[!TAB Neue Commerce-Instanz]

Befolgen Sie diese Anweisungen, wenn Sie [!DNL Live Search] auf einer neuen Commerce-Instanz installieren.

1. Vergewissern Sie sich, dass [Cron-Aufträge](https://experienceleague.adobe.com/de/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) und [Indexer](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/tools/index-management) ausgeführt werden.

1. Verwenden Sie den -Composer, um Ihrem Projekt das Modul Live Search hinzuzufügen:

   ```bash
   composer require magento/live-search --no-update
   ```

1. Aktualisieren Sie die Abhängigkeiten und installieren Sie die Erweiterung:

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. [!DNL OpenSearch] und zugehörige Module deaktivieren und [!DNL Live Search] installieren. [!DNL OpenSearch] und [!DNL Live Search] können nicht beide in derselben Commerce-Instanz aktiviert werden.

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch8 Magento_Elasticsearch7 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   [!DNL Elasticsearch] verwaltet weiterhin Suchanfragen aus der Storefront, während der [!DNL Live Search]-Service Katalogdaten synchronisiert und Produkte im Hintergrund indiziert.

1. Installieren Sie die Updates.

   ```bash
   bin/magento setup:upgrade
   ```

1. Stellen Sie sicher, dass die folgenden [Indexer](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/tools/index-management) auf „Nach Zeitplan aktualisieren“ eingestellt sind:

   - Produkt-Feed
   - Produktvarianten-Feed
   - Feed für Katalogattribute
   - Produktpreise Futtermittel
   - Umfang des Website-Daten-Feeds
   - Umfänge des Kundengruppen-Daten-Feeds
   - Feed-Kategorien
   - Feed für Kategorieberechtigungen

Nach der Überprüfung der Indexer besteht der nächste Schritt darin, [die API-Schlüssel zu konfigurieren](#configure).

>[!TAB Vorhandene Commerce-Instanz]

Befolgen Sie diese Anweisungen, wenn Sie [!DNL Live Search] auf einer bestehenden Commerce-Instanz installieren.

>[!NOTE]
>
>Die Einstellung *Admin* > _[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > **[!UICONTROL Live Search]** > **[!UICONTROL Storefront Features]** > **[!UICONTROL Enable Product Listing Widgets]** steuert nur die Widgets für die Produktauflistung. Es gibt keine *Admin*-Einstellung, um das vollständige [!DNL Live Search] Storefront-Erlebnis zu deaktivieren (z. B. das Such-Popover). Verwenden Sie die CLI-Modulbefehle in diesem Verfahren, um Ihre vorhandene Storefront-Suche während der Konfiguration von [!DNL Live Search] aktiv zu halten.

1. Vergewissern Sie sich, dass [Cron-Aufträge](https://experienceleague.adobe.com/de/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) und [Indexer](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/tools/index-management) ausgeführt werden.

1. Verwenden Sie den -Composer, um Ihrem Projekt das Modul Live Search hinzuzufügen:

   ```bash
   composer require magento/live-search --no-update
   ```

1. Aktualisieren Sie die Abhängigkeiten und installieren Sie die Erweiterung:

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. [!DNL Live Search] Storefront-Module deaktivieren, während `Magento_LiveSearchAdapter` aktiviert bleibt.

   ```bash
   bin/magento module:disable Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   [!DNL Elasticsearch] verwaltet weiterhin Suchanfragen aus der Storefront, während der [!DNL Live Search]-Service Katalogdaten synchronisiert und Produkte im Hintergrund indiziert. Wenn `Magento_LiveSearchAdapter` aktiviert bleibt, wird die Storefront-Suche nicht auf [!DNL Live Search] umgeschaltet. Das Modul muss nur aktiviert bleiben, damit die Commerce-Suchmaschinenabhängigkeiten weiterhin korrekt aufgelöst werden.

   >[!IMPORTANT]
   >
   >`Magento_LiveSearchAdapter` wurde in dieser Phase aktiviert, obwohl es [&#x200B; seit [!DNL Live Search] 4.0.0 &#x200B;](release-notes.md#live-search-400) nicht mehr unterstützt wird. `Magento\Search\Model\EngineResolver` hängt davon ab, dass dieses Modul aktiviert ist. Wenn es deaktiviert wird, wird die vorhandene Storefront-Suche mit einem `500`-Fehler unterbrochen. `Magento_LiveSearchAdapter` kann auch nicht deaktiviert werden, während `Magento_LiveSearchMetrics` aktiviert ist, da der `composer.json` des `Magento_LiveSearchMetrics`-Moduls eine Abhängigkeit von `Magento_LiveSearchAdapter` deklariert. `Magento_LiveSearchMetrics` muss für diesen Workflow nicht deaktiviert werden.

1. Installieren Sie die Updates.

   ```bash
   bin/magento setup:upgrade
   ```

1. Stellen Sie sicher, dass die folgenden [Indexer](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/tools/index-management) auf „Nach Zeitplan aktualisieren“ eingestellt sind:

   - Produkt-Feed
   - Produktvarianten-Feed
   - Feed für Katalogattribute
   - Produktpreise Futtermittel
   - Umfang des Website-Daten-Feeds
   - Umfänge des Kundengruppen-Daten-Feeds
   - Feed-Kategorien
   - Feed für Kategorieberechtigungen

1. Aktivieren Sie die Erweiterung [!DNL Live Search] und deaktivieren Sie [!DNL OpenSearch] (Magento Elasticsearch- und OpenSearch-Module).

   ```bash
   bin/magento module:enable Magento_LiveSearchAdapter Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch6 Magento_Elasticsearch7 Magento_Elasticsearch8 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   >[!NOTE]
   >
   >[!DNL OpenSearch] und [!DNL Live Search] können nicht beide in derselben Commerce-Instanz aktiviert werden. Der Befehl „disable“ enthält eine Liste der Commerce-Module, die OpenSearch unterstützen. Wenn auf Ihrer Commerce-Instanz kein Modul installiert ist, wird ein `module does not exist`-Fehler angezeigt.

1. Installieren Sie die Updates.

   ```bash
   bin/magento setup:upgrade
   ```

Nach der Überprüfung der Indexer besteht der nächste Schritt darin, [die API-Schlüssel zu konfigurieren](#configure).

>[!ENDTABS]

## &#x200B;2. API-Schlüssel konfigurieren {#configure}

Der Adobe Commerce-API-Schlüssel und der zugehörige private Schlüssel sind erforderlich, um [!DNL Live Search] mit einer Installation von Adobe Commerce zu verbinden. Der API-Schlüssel wird im Konto des [!DNL Commerce]-Lizenzinhabers generiert und gepflegt, der ihn mit dem Entwickler oder Systemintegrator teilen kann. Der Entwickler kann dann die SaaS-Datenräume im Auftrag des Lizenzinhabers erstellen und verwalten. Wenn Sie bereits über einen Satz API-Schlüssel verfügen, müssen Sie diese nicht neu generieren.

Im Artikel [Commerce Services Connector](../landing/saas.md) erfahren Sie, wie Sie Ihre API-Schlüssel konfigurieren.

## &#x200B;3. Katalogdaten synchronisieren {#sync}

[!DNL Live Search] verschiebt Katalogdaten in die SaaS-Infrastruktur von Adobe. Die Daten werden indiziert und die Suchergebnisse von diesem Index werden direkt an die Storefront übermittelt. Je nach Größe und Komplexität kann die Indizierung zwischen 30 Minuten und mehreren Stunden dauern.

Führen Sie die folgenden Befehle in dieser Reihenfolge aus, um die erste Synchronisierung Ihrer Katalogdaten mit SaaS-Services zu starten:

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

Wenn Sie diese Befehle ausführen, beginnt die erste Synchronisierung Ihrer Katalogdaten mit SaaS-Services.

>[!WARNING]
>
>Suchvorgänge und Kategoriesuchvorgänge sind während der Synchronisierung nicht verfügbar. Der Vorgang kann je nach Kataloggröße 1 Stunde oder mehr dauern.

### Fortschritt der Synchronisierung überwachen

{{$include /help/_includes/data-export/verify-commerce-service-data-sync.md}}

{{install-data-sync-feed-status}}

### Künftige Produktaktualisierungen

Nach der ersten Synchronisierung kann es bis zu 15 Minuten dauern, bis inkrementelle Produktaktualisierungen für die Storefront-Suche verfügbar werden. Weitere Informationen finden Sie unter [Streaming-Produktaktualisierungen](indexing.md) in der Dokumentation zur Indizierung.

## &#x200B;4. Überprüfen, ob die Daten exportiert wurden {#verify}

Sie können in der Datenbank aus Adobe Commerce exportierte Katalogdaten überprüfen und mithilfe des GraphQL-Arbeitsbereichs [!DNL Live Search] bestätigen, dass Daten erfolgreich mit [!DNL Live Search] synchronisiert wurden.

- Verwenden Sie in der Datenbank SQL-Abfragen, um nach Einträgen in den folgenden Tabellen zu suchen:

  - `cde_products_feed`
  - `cde_product_attributes_feed`

  >[!NOTE]
  >
  >Wenn Sie einen `table does not exist`-Fehler erhalten, suchen Sie in den Tabellen `catalog_data_exporter_products` und `catalog_data_exporter_product_attributes` nach Einträgen. Diese Tabellennamen werden in [!DNL Live Search] Versionen vor 4.2.1 verwendet.

- Verwenden Sie den [GraphQL Playground](https://experienceleague.adobe.com/de/docs/commerce/live-search/live-search-admin/graphql) mit der Standardabfrage (weitere Informationen finden Sie in der [GraphQL-Referenz](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/)), um Folgendes zu überprüfen:

  - Die zurückgegebene Anzahl von Produkten entspricht fast den Erwartungen für die Store-Ansicht.
  - Facetten werden zurückgegeben.

Weitere Hilfe finden Sie unter [[!DNL Live Search] Katalog nicht synchronisiert](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync) in der Support-Wissensdatenbank.

## &#x200B;5. Konfigurieren der Daten {#configuredata}

Die korrekte Konfiguration Ihrer Produktdaten sorgt für gute Suchergebnisse für Ihre Kunden. In diesem Abschnitt aktivieren Sie die Widgets für die Produktliste und weisen Kategorien zu.

### Aktivieren von Produktlisten-Widgets

Bei der Installation von [!DNL Live Search] 4.0.0+ aktiviert das System standardmäßig Produktlisten-Widgets. Wenn Widgets aktiviert sind, wird eine andere UI-Komponente für die Suchergebnisse und die Produktlistenseiten zum Durchsuchen von Kategorien verwendet. Diese UI-Komponente führt direkte Aufrufe an die [Catalog Service-API](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search) durch, was zu schnelleren Antwortzeiten führt.

Wenn Sie eine [!DNL Live Search]-Version älter als 4.0.0 haben, müssen Sie das Produktlisten-Widget manuell aktivieren.

1. Vom *Administrator*, zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;gehen.
1. Wählen Sie unter **[!UICONTROL Live Search]** **[!UICONTROL Storefront Features]** aus.
1. **[!UICONTROL Enable Product Listing Widgets]** auf `Yes` setzen.

   ![Produktlisten-Widgets aktivieren](assets/ls-admin-enable-widget.png)

Wenn Sie diese Konfiguration ändern, wird die Meldung `Page cache is invalidated` angezeigt. Sie müssen den Magento-Cache leeren, um Ihre Änderungen zu speichern.

1. Greifen Sie auf die Seite [Cache-Verwaltung](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/tools/cache-management) zu, indem Sie einen der folgenden Schritte ausführen:

   - Klicken Sie auf den Link **[!UICONTROL Cache Management]** in der Nachricht über dem Arbeitsbereich.
   - Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL System]** > _[!UICONTROL Tools]_>**[!UICONTROL Cache Management]**.

1. Select die **Konfiguration** [!UICONTROL Cache Type] und klicken Sie auf **[!UICONTROL Flush Magento Cache]**.

   Änderungen an der Storefront werden sofort nach der Leerung des Caches wirksam.

### Kategorien zuweisen

In [!DNL Live Search] zurückgegebene Produkte müssen einer [Kategorie](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/categories/categories) zugewiesen werden. In Luma zum Beispiel werden Produkte in Kategorien wie „Männer“, „Frauen“ und „Ausrüstung“ eingeteilt. Unterkategorien sind auch für „Tops“, „Bottoms“ und „Uhren“ eingerichtet. Diese Kategoriezuweisungen verbessern die Granularität beim Filtern.

## &#x200B;6. Testen der Verbindung {#test}

Wenn sich Ihre Katalogdaten jetzt in SaaS befinden, testen Sie, um sicherzustellen, dass in den folgenden Szenarien Produktdaten zurückgegeben werden:

- Das Feld [!UICONTROL Search] gibt die Ergebnisse korrekt zurück
- Kategoriebesuche gibt Ergebnisse korrekt zurück
- Facetten sind als Filter auf Suchergebnisseiten verfügbar

Wenn alles ordnungsgemäß funktioniert, ist [!DNL Live Search] installiert, verbunden und einsatzbereit.

Wenn Sie auf Probleme in der Storefront stoßen, überprüfen Sie die Datei `var/log/system.log` auf API-Kommunikationsfehler oder -Fehler auf der Service-Seite.

Um [!DNL Live Search] das Durchlaufen einer Firewall zu ermöglichen, fügen Sie `commerce.adobe.io` zur Zulassungsliste hinzu.

## &#x200B;7. Überprüfen, ob Ereignisse Daten erfassen {#capture}

Stellen Sie sicher, dass die für Ihre Site bereitgestellten Storefront-Ereignisse funktionieren. Diese Prüfung ist besonders für Headless-Implementierungen wichtig.

- Überprüfen Sie die [Ereignisse](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search), die für [!DNL Live Search] erforderlich sind.
- Stellen Sie sicher, dass im Dashboard [Live-Suche](performance.md) Daten aus Ihren produktionsfremden Umgebungen angezeigt werden.
- [Ereignissammlung überprüfen](https://developer.adobe.com/commerce/services/shared-services/storefront-events/collector/verify).

## &#x200B;8. Für Ihre Storefront anpassen {#customize}

Sie haben die Erweiterung [!DNL Live Search] installiert, synchronisiert, validiert und Ihre Daten konfiguriert. Der nächste Schritt besteht darin, sicherzustellen, dass die [!DNL Live Search]-Widgets dem Erscheinungsbild Ihres Stores entsprechen.

Sie können die Pop-up- und PLP-Widgets nach Bedarf gestalten, indem Sie benutzerdefinierte CSS-Regeln definieren. Siehe [Pop-up-Elemente formatieren](storefront-popover.md#styling-popover-example) und [Widget für die Produktlistenseite](plp-styling.md#styling-example).

Wenn Sie die Funktionalität der Widgets erweitern möchten, ist der Quell-Code für jedes Widget in einem öffentlichen Repository verfügbar.
In diesem Szenario können Sie die JavaScript für Ihre eigenen Anforderungen anpassen und dann Ihren benutzerdefinierten Code in Ihrem CDN hosten. Dieses benutzerdefinierte Skript kommuniziert mit dem [!DNL Live Search]-Service und gibt die Ergebnisse wie normal zurück, sodass Sie die Funktionalität des Widgets steuern können.

- [PLP Widget-Repository](https://github.com/adobe/storefront-product-listing-page)
- [Suchleistenrepo](https://github.com/adobe/storefront-search-as-you-type)

## [!DNL Live Search] wird aktualisiert {#updating-live-search}

Bevor Sie [!DNL Live Search] aktualisieren, überprüfen Sie die Version von [!DNL Live Search], die mit Composer installiert wird.

```bash
composer show magento/module-live-search | grep version
```

Um [!DNL Live Search] zu aktualisieren, führen Sie Folgendes über die Befehlszeile aus:

```bash
composer update magento/live-search --with-dependencies
```

Um auf eine Hauptversion zu aktualisieren, z. B. von 3.1.1 auf 4.0.0, bearbeiten Sie die Stammdatei [!DNL Composer] `.json` des Projekts wie folgt:

1. Wenn Ihre derzeit installierte Version `magento/live-search` `3.1.1` oder niedriger ist und Sie ein Upgrade auf Version `4.0.0` oder höher durchführen, führen Sie vor dem Upgrade den folgenden Befehl aus:

   ```bash
   bin/magento module:enable Magento_AdvancedSearch
   ```

   Um Informationen zur derzeit installierten Version `magento/live-search` zu erhalten, führen Sie den folgenden Befehl aus:

   ```bash
   composer show magento/live-search
   ```

1. Öffnen Sie die Stammdatei `composer.json` und suchen Sie nach `magento/live-search`.

1. Aktualisieren Sie im Abschnitt `require` die Versionsnummer wie folgt:

   ```json
   "require": {
      ...
      "magento/live-search": "^4.0",
      ...
    }
   ```

1. `composer.json` speichern. Führen Sie dann Folgendes über die Befehlszeile aus:

   ```bash
   composer update magento/live-search --with-dependencies
   ```

## [!DNL Live Search] wird deinstalliert

Informationen zum Deinstallieren von [!DNL Live Search] finden Sie unter [Module deinstallieren](https://experienceleague.adobe.com/de/docs/commerce-operations/installation-guide/tutorials/uninstall-modules).

## [!DNL Live Search] Pakete

Die Erweiterung [!DNL Live Search] besteht aus den folgenden Paketen:

| Package | Beschreibung |
| --- | --- |
| `module-live-search` | Ermöglicht Händlern die Konfiguration ihrer Sucheinstellungen für Facetten, Synonyme, Abfrageregeln usw. und bietet Zugriff auf einen schreibgeschützten GraphQL-Playground, um Abfragen vom *Administrator* zu testen. |
| `module-live-search-storefront-popover` | Ein Pop-up „Suche nach Eingabe“ ersetzt die standardmäßige Schnellsuche und gibt Daten und Miniaturansichten der wichtigsten Suchergebnisse zurück. |
| `module-live-search-product-listing` | Bietet Abdeckung für Suchergebnisse und Suchergebnisse (PLP) und umfasst die Bereiche Facettierung, Sortierung und Produktkarte auf der Seite. |
| `module-live-search-adapter` | **(Ab [!DNL Live Search] 4.0.0 wird der Suchadapter [nicht mehr unterstützt](release-notes.md#live-search-400).)** Leitet Suchanfragen von der Storefront zum [!DNL Live Search]-Service weiter und rendert die Ergebnisse in der Storefront. <br />- Kategoriesuche - Leitet Anfragen von der Storefront [obere Navigation](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/catalog/navigation/navigation-top) an den Suchdienst weiter.<br />- Globale Suche - Leitet Anfragen von der [Schnellsuche](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/catalog/search/search) an den [!DNL Live Search]-Dienst weiter. Das Feld Schnellsuche befindet sich in der oberen rechten Ecke der Storefront-Seite. |

## [!DNL Live Search] Abhängigkeiten

Das [!DNL Composer]-Metapaket zur Installation der Erweiterung [!DNL Live Search] enthält die folgenden Modulabhängigkeiten.

- `magento/module-saas-catalog`
- `magento/module-saas-category`
- `magento/module-saas-category-permissions`
- `magento/module-saas-product-override`
- `magento/module-saas-product-variant`
- `magento/module-saas-price`
- `magento/module-saas-scopes`
- `magento/module-bundle-product-data-exporter`
- `magento/module-catalog-inventory-data-exporter`
- `magento/module-catalog-url-rewrite-data-exporter`
- `magento/module-configurable-product-data-exporter`
- `magento/module-parent-product-data-exporter`
- `magento/module-gift-card-product-data-exporter`
- `magento/module-bundle-product-override-data-exporter`
- `data-services`
- `services-id`

## Erweiterte Konzepte

Die folgenden Abschnitte enthalten erweiterte Themen bei Verwendung von [!DNL Live Search] und [!DNL Catalog Service].

### Endpunkt

[!DNL Live Search] kommuniziert über den Endpunkt unter `https://catalog-service.adobe.io/graphql`.

Da [!DNL Live Search] keinen Zugriff auf die vollständige Produktdatenbank hat, weisen die GraphQL- und Commerce-Core-GraphQL-APIs von [!DNL Live Search] keine vollständige Parität auf.

Adobe empfiehlt, die SaaS-APIs direkt aufzurufen - insbesondere den Catalog Service-Endpunkt.

- Leistungssteigerung und Reduzierung der Prozessorlast durch Umgehung des Commerce-Datenbank-/GraphQL-Prozesses
- Um die Leistung zu steigern und die Prozessorlast zu reduzieren, rufen Sie [!DNL Live Search], [!DNL Catalog Service] und [!DNL Product Recommendations] über einen einzelnen Endpunkt mit einem [!DNL Catalog Service]-Verbund auf.

Für einige Anwendungsfälle ist es möglicherweise besser, [!DNL Catalog Service] für Produktdetails und ähnliche Szenarien aufzurufen. Weitere Informationen finden Sie in der GraphQL-Abfrage [refineProduct](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/refine-product).

Wenn Sie über eine benutzerdefinierte Headless-Implementierung verfügen, sollten Sie sich die [!DNL Live Search] Referenzimplementierungen ansehen:

- [PLP-Widget](https://github.com/adobe/storefront-product-listing-page)
- [Feld [!DNL Live Search]](https://github.com/adobe/storefront-search-as-you-type)

Die automatische Erfassung von Benutzerinteraktionsdaten funktioniert standardmäßig nicht, wenn Sie nicht die Standardkomponenten wie den Suchadapter, Luma-Widgets oder AEM CIF-Widgets verwenden. Adobe AI verwendet diese erfassten Daten für intelligentes Merchandising und Leistungsüberwachung. Um dieses Problem zu beheben, müssen Sie eine benutzerdefinierte Lösung entwickeln, um diese Datenerfassung auf Headless-Weise zu implementieren.

Die neueste Version von [!DNL Live Search] verwendet bereits [!DNL Catalog Service].

### Sprachunterstützung

[!DNL Live Search] Widgets unterstützen die folgenden Sprachen:

|  |  |  |  |
|---|---|---|---|
| Sprache | Region | Sprach-Code | Magento-Gebietsschema |
| Bulgarisch | Bulgarien | bg_BG | bg_BG |
| Katalanisch | Spanien | ca_ES | ca_ES |
| Tschechisch | Tschechische Republik | cs_cz | cs_cz |
| Dänisch | Dänemark | da_DK | da_DK |
| Deutsch | Deutschland | de_DE | de_DE |
| Griechisch | Griechenland | el_GR | el_GR |
| Englisch | Vereinigtes Königreich | en_GB | en_GB |
| Englisch | Vereinigte Staaten | en_US | en_US |
| Spanisch | Spanien | es_ES | es_ES |
| Estnisch | Estland | et_EE | et_EE |
| Baskisch | Spanien | eu_ES | eu_ES |
| Persisch | Iran | fa_IR | fa_IR |
| Finnisch | Finnland | fi_FI | fi_FI |
| Französisch | Frankreich | fr_FR | fr_FR |
| Galizisch | Spanien | gl_ES | gl_ES |
| Hindi | Indien | hi_IN | hi_IN |
| Ungarisch | Ungarn | hu_HU | hu_HU |
| Indonesisch | Indonesien | id_ID | id_ID |
| Italienisch | Italien | it_IT | it_IT |
| Japanisch | Japan | ja_JP | ja_JP |
| Koreanisch | Südkorea | ko_KR | ko_KR |
| Litauisch | Litauen | lt_LT | lt_LT |
| Lettisch | Lettland | lv_LV | lv_LV |
| Norwegisch | Norwegen Bokmal | nb_NO | nb_NO |
| Niederländisch | Niederlande | nl_NL | nl_NL |
| Polnisch | Polen | pl_PL | pl_PL |
| Portugiesisch | Brasilien | pt_BR | pt_BR |
| Portugiesisch | Portugal | pt_PT | pt_PT |
| Rumänisch | Rumänien | ro_RO | ro_RO |
| Russisch | Russland | ru_RU | ru_RU |
| Schwedisch | Schweden | sv_SE | sv_SE |
| Thailändisch | Thailand | th_TH | th_TH |
| Türkisch | Türkei | tr_TR | tr_TR |
| Chinesisch | China | zh_CN | zh_Hans_CN |
| Chinesisch | Taiwan | zh_TW | zh_hant_TW |

Wenn das Widget erkennt, dass die Commerce Admin-Spracheinstellung mit einer unterstützten Sprache übereinstimmt, wird standardmäßig diese Sprache verwendet. Andernfalls ist für das Widget standardmäßig Englisch festgelegt. In Admin wird die Spracheinstellung konfiguriert, indem zu _[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > _[!UICONTROL General]_> [!UICONTROL Country Options] navigiert wird.

Admins können auch die Sprache des [Suchindex](settings.md#language) festlegen, um bessere Suchergebnisse sicherzustellen.

### Widget-Code-Repository

Der Code für das Widget „Produktlistenseite“ und das Widget „Feld [!DNL Live Search]&quot; können von GitHub heruntergeladen werden.

Entwickler, die Zugriff auf den Code haben, können seine Funktionsweise und sein Aussehen anpassen. Sie hosten den Code auf ihren eigenen Servern, verwenden jedoch weiterhin den [!DNL Live Search]-Service.

- [PLP-Widget](https://github.com/adobe/storefront-product-listing-page)
- [Suchleiste](https://github.com/adobe/storefront-search-as-you-type)

### Datenexporterweiterung

Nachdem [!DNL Live Search] aktiviert wurde, synchronisiert die Datenexporterweiterung Commerce-Daten zwischen der Commerce-Anwendung und [!DNL Live Search]. Dadurch wird sichergestellt, dass die aktuellen Commerce-Daten in der Storefront verfügbar sind. Im Admin-Bereich können Sie den Synchronisierungsstatus mithilfe des Daten-Management-Dashboards überprüfen. Sie können den Datenexportprozess mithilfe der Commerce-CLI und -Protokolle verwalten und Fehler beheben. Weitere Informationen finden Sie im [Datenexporthandbuch](../data-export/overview.md).

### Inventory management

[!DNL Live Search] unterstützt [Inventory management](https://experienceleague.adobe.com/de/docs/commerce-admin/inventory/introduction)-Funktionen in Commerce. Um die vollständige Unterstützung zu aktivieren, müssen Sie [das Abhängigkeitsmodul `commerce-data-export` auf Version 102.2.0+ aktualisieren](install.md#updating-live-search).

[!DNL Live Search] gibt einen booleschen Wert zurück, der angibt, ob ein Produkt in Inventory management verfügbar ist, aber keine Informationen darüber enthält, welche Quelle den Bestand hat.

### Preisindexierer

[!DNL Live Search] Kunden können den [SaaS-Preisindexer](../price-index/price-indexing.md) verwenden, der schnellere Preisänderungsaktualisierungen und Synchronisierungszeiten ermöglicht.

### Preisstützung

[!DNL Live Search] Widgets unterstützen die meisten, aber nicht alle von Adobe Commerce unterstützten Preistypen.

Derzeit werden Basispreise unterstützt. Nicht unterstützte erweiterte Preise sind:

- Kosten
- Mindestpreis

Unter [API-Mesh](../catalog-service/mesh.md) finden Sie komplexere Preisberechnungen.

Das Preisformat unterstützt die Gebietsschema-Konfigurationseinstellung in der Commerce-Instanz: *Stores* > Settings > *Configuration* > General > *General* > Local Options > Locale.

### Headless-Storefront-Unterstützung

Installieren Sie optional das Modul `module-data-services-graphql`, das die bestehende GraphQL-Abdeckung der Anwendung erweitert, um Felder einzuschließen, die für die Verhaltensdatenerfassung der Storefront erforderlich sind.

```bash
composer require magento/module-data-services-graphql
```

Dieses Modul fügt zusätzliche Kontexte zu GraphQL-Abfragen hinzu:

- `dataServicesStorefrontInstanceContext`
- `dataServicesMagentoExtensionContext`
- `dataServicesStoreConfigurationContext`

### B2B-Unterstützung

[!DNL Live Search] unterstützt [B2B-Funktionen](https://experienceleague.adobe.com/de/docs/commerce-admin/b2b/guide-overview) mit zusätzlichen [Einschränkungen](boundaries-limits.md#b2b-and-category-permissions).

### PWA-Support

[!DNL Live Search] arbeitet mit PWA Studio zusammen, Storefront-Entwicklerinnen und -Entwickler sehen jedoch Unterschiede im Vergleich zu anderen Commerce-Implementierungen, insbesondere in bestimmten von GraphQL gesteuerten Szenarien und Reaktionsmerkmalen.

- Die aktuelle PWA-Implementierung von [!DNL Live Search] benötigt mehr Verarbeitungszeit, um Suchergebnisse zurückzugeben, als [!DNL Live Search] mit der nativen Commerce-Storefront.
- [!DNL Live Search] in PWA unterstützt nicht die [Ereignisverarbeitung](https://developer.adobe.com/commerce/services/shared-services/storefront-events/sdk/). Daher funktionieren Suchberichte und intelligentes Merchandising nicht in PWA-Storefronts.
- Bei Verwendung von [PWA Studio](https://developer.adobe.com/commerce/pwa-studio/) unterstützt GraphQL das direkte Filtern nach `description`, `name`, `short_description` nicht, aber diese Felder können mit einem allgemeineren Filter zurückgegeben werden.

Um [!DNL Live Search] mit PWA Studio verwenden zu können, müssen Integratoren außerdem:

1. [livesearch-storefront-utils](https://www.npmjs.com/package/@magento/ds-livesearch-storefront-utils) installieren.
1. Legen Sie `environmentId` im Objekt `storeDetails` fest.

   ```javascript
   const storeDetails: StoreDetailsProps = {
       environmentId: <Storefront_ID>,
       websiteCode: "base",
       storeCode: "main_website_store",
       storeViewCode: "default",
       searchUnitId: searchUnitId,
       config: {
           minQueryLength: 5,
           pageSize: 8,
           currencySymbol: "$",
           },
       };
   ```

### Cookies

Um die Suchfunktion zu verbessern, erfasst [!DNL Live Search] Benutzerinteraktionsdaten und speichert diese Informationen in Browser-Cookies. Diese Datenerfassung erfordert das Einverständnis des Benutzers, wenn Cookie-Einschränkungen aktiviert sind. [!DNL Live Search] und [!DNL Product Recommendations] verwenden denselben Datenerfassungsmechanismus und dieselbe Cookie-Behandlung. Weitere Informationen zu Cookie-Einschränkungen und zur Einhaltung von Datenschutzbestimmungen finden Sie unter [Cookie-Einschränkungen handhaben](../product-recommendations/setting-cookie.md).
