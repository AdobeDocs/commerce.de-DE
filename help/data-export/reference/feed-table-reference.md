---
title: Referenz zum Feed-Tabellenschema
description: Erfahren Sie mehr über das Feed-Tabellenschema, das von [!DNL SaaS Data Export] zur Verfolgung des Status von Feed-Elementen, des Exportstatus und von Fehlerdetails verwendet wird.
autotag-review: '2026-06-17T15:08:59.000Z'
role: Admin, Developer
feature: Services
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 76e77db86adecdbd3be76040970c0d0899c34cdc
workflow-type: tm+mt
source-wordcount: '430'
ht-degree: 0%
---

# Referenz zum Feed-Tabellenschema

Jeder Feed verfügt über eine dedizierte MySQL-Tabelle in der Datenbank [!DNL Adobe Commerce]. Alle Feed-Tabellen verwenden dieselbe Spaltenstruktur. In der folgenden Tabelle sind alle Feeds mit ihrem CLI-Feed-Namen, ihrer Indexer-ID und ihrem Feed-Tabellennamen aufgeführt.

## Unterstützte Feeds

Die tatsächliche Liste der Feeds hängt vom installierten Paket [!DNL SaaS Data Export] ab.


| Feed (`--feed`) | Zweck | Indexer-ID | Vorschubtisch | Exportmodus |
| --- | ------------------------------------------------------------------- | --- | --- | --- |
| `products` | Produktkatalog (Attribute, Kategorien, Bilder usw.) | `catalog_data_exporter_products` | `cde_products_feed` | Immediate |
| `productAttributes` | Attributdefinitionen und Metadaten. Wird zum Definieren des Suchschemas verwendet. | `catalog_data_exporter_product_attributes` | `cde_product_attributes_feed` | Immediate |
| `categories` | Kategoriedaten | `catalog_data_exporter_categories` | `cde_categories_feed` | Immediate |
| `prices` | Produktpreise mit Kundengruppenpreisen und Stufenpreisen | `catalog_data_exporter_product_prices` | `cde_product_prices_feed` | Immediate |
| `variants` | Konfigurierbare Produktvarianten | `catalog_data_exporter_product_variants` | `cde_product_variants_feed` | Immediate |
| `scopesWebsite` | Website mit Shop-Ansichtscodes | `scopes_website_data_exporter` | `scopes_website_data_exporter` | Veraltet |
| `scopesCustomerGroup` | Definitionen der Kundengruppen | `scopes_customergroup_data_exporter` | `scopes_customergroup_data_exporter` | Veraltet |
| `productOverrides` | Berechnete Produktberechtigungen | `catalog_data_exporter_product_overrides` | `cde_product_overrides_feed` | Immediate |
| `categoryPermissions` *(EE)* | Rohdaten für Kategorieberechtigungen | `catalog_data_exporter_category_permissions` | `cde_category_permissions_feed` | Immediate |
| `orders` | Status der Kundenaufträge | `sales_order_data_exporter_v2` | `sales_data_exporter_orders_v2` | Veraltet |

Die Spalte **Exportmodus** gibt an, wie jeder Feed Daten erfasst und übermittelt:

- **Feeds im sofortigen Modus** - Erfassen Sie Daten, überspringen Sie unveränderte Elemente mithilfe von Inhalts-Hashes (Hash-Deduplizierung) und senden Sie Aktualisierungen im selben Indexerlauf.
- **Legacy-Modus-Feeds** (`scopesWebsite`, `scopesCustomerGroup`, `orders`) — Speichern Sie zusammengestellte Daten zuerst in der Feed-Tabelle und senden Sie sie über einen separaten Cron-Auftrag.

Siehe [Synchronisierungsmodi](../sync-overview.md#synchronization-modes).

## Schema

| Spalte | Typ | Beschreibung |
| --- | --- | ---------------- |
| `id` | INT (PK) | Primärschlüssel automatisch inkrementieren |
| `source_entity_id` | INT | Entitäts-ID aus der Commerce-Quelltabelle (z. B. `catalog_product_entity.entity_id`) |
| `feed_id` | VARCHAR | Eindeutige Kennung für ein Feed-Element. Wird als Hash der Identitätsfelder des Elements (z. B. `sku + storeViewCode`) und nicht als automatischer Inkrementwert berechnet. |
| `feed_data` | JSON | Feed-Payload für dieses Element. Es werden nur minimale Informationen als Entitätskennung und Umfang ausgefüllt. Wenn `PERSIST_EXPORTED_FEED=1` festgelegt ist, wird die vollständige Payload gespeichert. |
| `feed_hash` | VARCHAR | Für die Änderungserkennung verwendeter Inhaltshash Aus der Payload berechnet, ohne Zeitstempel (`modifiedAt`, `updatedAt`). Wenn der Hash mit dem vorherigen Export übereinstimmt, wird das Element nicht erneut übermittelt. |
| `is_deleted` | TINYINT | Markierung für Soft-Löschen. Festgelegt auf `1`, wenn die Entität in Commerce gelöscht wird. |
| `modified_at` | ZEITSTEMPEL | Letztes Mal, als dieses Feed-Element geändert wurde |
| `status` | INT | Übermittlungsstatus-Code vom letzten Exportversuch. Siehe [Feed-Übermittlung und HTTP-Fehlerbehandlung](../sync-overview.md#feed-submission-and-http-error-handling). |
| `errors` | TEXT | JSON-kodierte Fehlerdetails, die vom SaaS-Service für dieses Element zurückgegeben werden |
| `metadata` | JSON | Interne Synchronisierungs-Flags und Sperr-Metadateninformationen, die vom Export-Framework verwendet werden |

## Häufige Diagnoseabfragen

Verwenden Sie die folgenden SQL-Abfragen, um den Status der Feed-Tabelle direkt zu überprüfen. Ersetzen Sie Platzhalterwerte wie `<SKU>`, `<ATTRIBUTE_CODE>` und `<CATEGORY_ID>` durch tatsächliche Werte aus Ihrer Umgebung. Unter [Unterstützte Feeds](#supported-feeds) finden Sie eine vollständige Liste der Tabellennamen.

**Produkt-Feed - nach SKU:**

```sql
SELECT JSON_EXTRACT(f.feed_data, '$.sku') AS 'SKU',
       JSON_EXTRACT(f.feed_data, '$.storeViewCode') AS 'store view code',
       f.status, f.modified_at, f.is_deleted, f.errors
FROM cde_products_feed f
WHERE JSON_EXTRACT(f.feed_data, '$.sku') IN ('<SKU>');
```

**Feed für Produktattribute - nach Attributcode:**

```sql
SELECT JSON_EXTRACT(f.feed_data, '$.attributeCode') AS 'code',
       JSON_EXTRACT(f.feed_data, '$.storeViewCode') AS 'store view code',
       f.status, f.modified_at, f.is_deleted, f.errors
FROM cde_product_attributes_feed f
WHERE JSON_EXTRACT(f.feed_data, '$.attributeCode') IN ('<ATTRIBUTE_CODE>');
```

**Preise Feed — nach SKU:**

```sql
SELECT JSON_EXTRACT(f.feed_data, '$.sku') AS 'SKU',
       JSON_EXTRACT(f.feed_data, '$.websiteCode') AS 'website code',
       JSON_EXTRACT(f.feed_data, '$.customerGroupCode') AS 'customer group code',
       IFNULL(cg.customer_group_code, '-- (base price)') AS 'AC customer group',
       f.status, f.modified_at, f.is_deleted, f.errors
FROM cde_product_prices_feed f
LEFT JOIN customer_group cg
       ON sha1(cg.customer_group_id) = JSON_EXTRACT(f.feed_data, '$.customerGroupCode')
WHERE JSON_EXTRACT(f.feed_data, '$.sku') IN ('<SKU>');
```

**Produkt-Überschreibungs-Feed - nach SKU:**

```sql
SELECT JSON_EXTRACT(f.feed_data, '$.sku') AS 'SKU',
       JSON_EXTRACT(f.feed_data, '$.websiteCode') AS 'website code',
       JSON_EXTRACT(f.feed_data, '$.customerGroupCode') AS 'customer group code',
       IFNULL(cg.customer_group_code, 'NA (deleted)') AS 'AC customer group',
       f.status, f.modified_at, f.is_deleted, f.errors
FROM cde_product_overrides_feed f
LEFT JOIN customer_group cg
       ON sha1(cg.customer_group_id) = JSON_EXTRACT(f.feed_data, '$.customerGroupCode')
WHERE JSON_EXTRACT(f.feed_data, '$.sku') IN ('<SKU>');
```

**Feed der Kategorien - nach Kategorie-ID:**

```sql
SELECT JSON_EXTRACT(feed_data, '$.categoryId') AS 'Category ID',
       JSON_EXTRACT(f.feed_data, '$.storeViewCode') AS 'store view code',
       f.status, f.modified_at, f.is_deleted, f.errors
FROM cde_categories_feed f
WHERE JSON_EXTRACT(feed_data, '$.categoryId') IN (<CATEGORY_ID>);
```

**Variantenfeed - nach konfigurierbarer Produkt-SKU:**

```sql
SELECT JSON_EXTRACT(feed_data, '$.parentSku') AS 'configurable SKU',
       JSON_EXTRACT(feed_data, '$.productSku') AS 'Variant SKU',
       JSON_EXTRACT(f.feed_data, '$.optionValues') AS 'options',
       f.status, f.modified_at, f.is_deleted, f.errors
FROM cde_product_variants_feed f
WHERE JSON_EXTRACT(feed_data, '$.parentSku') = '<SKU>';
```


>[!MORELIKETHIS]
>
>- [Daten mit SaaS-Datenexport synchronisieren](../sync-overview.md)
>- [Synchronisierung anzeigen und verwalten](../data-sync-manage.md)
>- [Feeds mithilfe der Commerce-CLI synchronisieren](../data-export-cli-commands.md)
