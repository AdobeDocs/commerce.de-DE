---
title: '[!DNL Commerce Storefront Catalog Service Release Notes]'
description: Die neuesten Versionsinformationen für [!DNL Catalog Service] für Adobe Commerce.
feature: Services, Catalog Service, Release Notes
exl-id: 74f2e46a-5592-4857-a6d7-b95b85d8b4cc
TQID: 'https://experienceleague.adobe.com/-yxW4sTuk7LPjGy5YsQ65phtkBLiByg8SmBaQPHMevM'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
  - id: 4273989f-0bf2-5361-a17a-6909488d18ab
    internal-label: Catalog Service
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 8b963387fd56464fe0f8a87ccff3e3f0151d6338
workflow-type: tm+mt
source-wordcount: '3281'
ht-degree: 0%
---
# [!DNL Commerce Storefront Catalog Service] Versionshinweise

In diesen Versionshinweisen werden die neuesten Aktualisierungen des Commerce Catalog Service behandelt, darunter:

- **[Versionen des Storefront Catalog Service](#storefront-catalog-service)**

  - Verbesserungen des Catalog Service-API-Schemas für einen verbesserten Datenabruf
  - Verbesserungen der Sicherheit, Leistung und Zuverlässigkeit für die Catalog Service-API und die zugrunde liegende Infrastruktur.

  Weitere Informationen zu diesen APIs finden Sie im Schema [Storefront-Services](https://developer.adobe.com/commerce/webapi/graphql/schema/storefront-services/) in der Commerce Developer-Dokumentation.

- **[Catalog Service Metapaket-Versionen](#catalog-service-metapackage)**

  - Abhängigkeiten wurden aktualisiert, um die Leistung, Stabilität und Kompatibilität mit anderen Adobe Commerce-Komponenten zu verbessern.

- **[Installationsprogrammversionen für den Katalog-Service](#catalog-service-installer)**

  - Abhängigkeiten wurden aktualisiert, um die Kompatibilität zwischen dem Katalog-Service und Ihrem Commerce-Stack zu gewährleisten.

>[!NOTE]
>
>Wenn Ihr Commerce-Projekt Adobe Commerce Optimizer verwendet, um Katalogdaten für Commerce Edge Delivery Service oder Headless-Storefronts bereitzustellen, finden Sie in den [Adobe Commerce Optimizer-Versionshinweisen](../optimizer/release-notes.md) die neuesten API-Aktualisierungen.

Aktualisierungen werden nach Typ kategorisiert:

![Neue](../assets/new.svg) neue Funktionen
![Fehlerbehebung](../assets/fix.svg) Fehlerbehebungen und Verbesserungen
![Fehler](../assets/bug.svg) Bekannte Probleme

Unterstützung wird für die neueste Version bereitgestellt. Versionshinweise für ältere Versionen sind als Referenz enthalten.

## Storefront Catalog Service

### Dezember 2026

**Veröffentlichungsdatum**: 22. Dezember 2026

![Neu](../assets/new.svg) **Neues `dataType`-Feld**: Die Catalog Service GraphQL-API enthält jetzt ein Feld `dataType` (`String`) für den Typ `ProductViewAttribute`, damit Storefront-Benutzer den gespeicherten Datentyp eines Attributs beim Rendern von Produktattributen identifizieren können. Anstatt den Typ aus dem Attributwert abzuleiten, gibt das Feld `UNKNOWN_DATA_TYPE` zurück, wenn der Metadatentyp fehlt oder unbekannt ist. Für Adobe Commerce in Cloud-Infrastrukturen (PaaS) ist das Feld verfügbar, aber die Datenaufnahme füllt noch nicht die Metadatentypen, sodass Verbraucher `UNKNOWN_DATA_TYPE` erwarten sollten. Das Zurückgeben gespeicherter Datentypen hängt von der Datenaufnahme beim Ausfüllen dieser Metadaten ab.<!--DATA-7208-->


### August 2026

**Versionsdaten**: 24. August 2026

![Neu](../assets/new.svg) **Unterstützung für die `categoryTree`-Abfrage in Adobe Commerce as a Cloud Service**—Die `categoryTree`-GraphQL-Abfrage ist jetzt für [!DNL Adobe Commerce as a Cloud Service] verfügbar, sodass Storefronts Kategorien nach Slug- und Render-Kategoriestrukturen auflösen können. <!-- DATA-7299 -->

**Veröffentlichungsdatum**: 7. August 2026

!&lbrack;Es wurde ein Problem mit der GraphQL-Abfrage `products` behoben, bei der das Feld `title` für anpassbare Optionen (`inputOptions` und `options`) fälschlicherweise `null` anstelle des eigenen Titels der Option zurückgab, wenn das Feld `sku` der Option leer oder nicht indiziert war. <!--DATA-7304-->&rbrack;(../assets/fix.svg)

### Juli 2026

**Veröffentlichungsdatum**: 1. Juli 2026

![Neu](../assets/new.svg) **Neues `canEditQuantity`-Feld** - `canEditQuantity` zu `ProductViewOptionValueProduct` in Catalog Service GraphQL hinzugefügt. Sie stellt die optionale Mengeneinstellung **Benutzerdefiniert** für die Bundle-Auswahl vom Commerce-Admin zur Verfügung, sodass Storefront-Kunden bestimmen können, ob die Menge einer Bundle-Auswahl bearbeitbar ist.
<!--COMOPT-2050-->

### Mai 2026

**Veröffentlichungsdatum**: 20. Mai 2026
<!-- v1.55 -->

![Neu](../assets/new.svg) Erzwungenes Limit von maximal 100 SKUs pro Anfrage für Adobe Commerce- und Adobe Commerce as a Cloud Service-Clients gemäß [dokumentierten Limits und Limits](https://experienceleague.adobe.com/en/docs/commerce/optimizer/boundaries-limits).
<!--DATA-7163-->

**Veröffentlichungsdatum**: 13. Mai 2026
<!--v1.54-->

![Neu](../assets/new.svg) **Kategoriesortierreihenfolge in GraphQL** - Der GraphQL-Typ `CategoryView` enthält jetzt ein Positionsfeld, sodass Storefronts Kategorien in der Reihenfolge anzeigen können, die Händler in der Kataloghierarchie konfigurieren.
<!--DATA-7166-->

**Veröffentlichungsdatum**: 4. Mai 2026
<!-- v1.53 -->

![Korrektur](../assets/fix.svg) Die Produktpreise der Storefront zeigen jetzt für alle Produkttypen den richtigen Währungscode an (z. B. USD). Zuvor zeigten einige Produkte `NONE` anstelle der erwarteten Währung, was zu fehlenden Preisen führte. Diese Aktualisierung gewährleistet ein konsistentes und genaues Preis-Rendering in der Storefront.<!--DATA-7115-->

### April 2026

**Veröffentlichungsdatum**: 29. April 2026
<!--v1.52-->

![Neu](../assets/new.svg) Erzwungenes Limit von maximal 100 SKUs pro Anfrage für Adobe Commerce Optimizer und Adobe Commerce as a Cloud Service
Clients gemäß [dokumentierten Beschränkungen und Grenzen](https://experienceleague.adobe.com/en/docs/commerce/optimizer/boundaries-limits). <!--DATA-7156-->

**Veröffentlichungsdatum**: 17. April 2026
<!--v1.51-->

![Neu](../assets/new.svg) Es wurde eine neue `searchCategory` GraphQL-Abfrage hinzugefügt, mit der Clients Kategorien nach Namen mit paginierten Ergebnissen suchen können. Die Abfrage akzeptiert die erforderlichen `searchTerm` (mindestens 3 Zeichen) und optionalen `family`-, `pageSize`- und `currentPage`-Parameter. Zu den Ergebnissen gehören das Abgleichen von `CategoryTreeView` Objekten mit vollständigen Kategorienmetadaten, einer `totalCount` und `pageInfo` für die Paginierung. <!--COMOPT-1819-->

Diese Abfrage ist nur für Kunden verfügbar, die Adobe Commerce Optimizer Merchandising Services verwenden. Siehe [searchCategory](https://developer.adobe.com/commerce/services/reference/graphql/).

### März 2026

**Veröffentlichungsdatum**: 24. März 2026
<!--v1.49-->

![Neu](../assets/new.svg) Unterstützung für die Berechnung und Rückgabe der Preisspanne für dynamische Pakete wurde hinzugefügt.
<!--DATA-7115-->

### Dezember 2025

**Veröffentlichungsdatum**: 11. Dezember 2025
<!-- v1.46 -->

![Korrigieren](../assets/fix.svg) Sie die Verbesserungen auf Systemebene und in der Infrastruktur, um die Leistung und Stabilität zu verbessern.
<!--DATA-6852, DATA-6864-->

### November 2025

**Veröffentlichungsdatum**: 17. November 2025
<!-- v1.45 -->

![Neu](../assets/new.svg) **Attributfilterung nach Name**-Die GraphQL-Abfrage `productSearch` unterstützt jetzt das Filtern von Produktattributen mit dem Feld `names`. <!--DATA-6831--> Mit diesem Filter können Sie:

- Verringern der Größe der Antwort-Payload durch die Anforderung nur bestimmter Attribute
- Mit dem vorhandenen Filter `roles` kombinieren, um die Sichtbarkeit nach Rolle und Attributname einzugrenzen
- Beispiele:

  **Nur nach Attributnamen filtern**

  ```graphql
  query {
    products(skus: ["SKU-001"]) {
      attributes(names: ["color", "size", "material"]) {
        name
        label
        value
      }
    }
  }
  ```

  **Nach Rollen und Namen filtern:**

  ```graphql
  query {
    products(skus: ["SKU-001"]) {
      attributes(roles: ["visible in PDP"], names: ["eco_collection", "new"]) {
        name
        label
        value
        roles
      }
    }
  }
  ```

>[!NOTE]
>
>Um alle Attribute ohne Filterung abzurufen, lassen Sie das Argument `names` weg oder geben Sie ein leeres Array an.

**Veröffentlichungsdatum**: 6. November 2025
<!-- v1.44 -->

![Korrigieren](../assets/fix.svg) Sie die Verbesserungen auf Systemebene und in der Infrastruktur, um die Leistung und Stabilität zu verbessern. <!--DATA-6852, DATA-6864-->

![Fehlerkorrektur](../assets/fix.svg) Gruppierte Produkte können jetzt abgefragt werden, wenn das übergeordnete Element keine Preise hat. Untergeordnete Produkte geben ihre eigenen Sichtbarkeitsrollen zurück.<!--DATA-6779-->

![Korrigieren](../assets/fix.svg) Sie die Verbesserungen auf Systemebene und in der Infrastruktur, um die Leistung und Stabilität zu verbessern. <!--DATA-6721, DATA-6864-->

### September 2025

**Veröffentlichungsdatum**: 8. September 2025
<!-- v1.42 -->

![Neu](../assets/new.svg) **Unterstützung für Stufe-Preise hinzugefügt** für Abfrage-Volume-Preise:<!--DATA-6643-->

So rufen Sie die Preisstufe ab:

1. Abfrage `products` mit den gewünschten SKUs verwenden
2. Greifen Sie für **SimpleProductView** auf `price.tiers` zu
3. Greifen Sie für **ComplexProductView** auf `priceRange.minimum.tiers` und `priceRange.maximum.tiers` zu
4. Jede Stufe enthält den reduzierten `tier` Preis und `quantity` Bedingungen
5. Mengenschwellen definieren mit `gte` (größer oder gleich) und `lt` (kleiner als)

**Beispiel:**

```graphql
query {
  products(skus: ["SKU-001"]) {
    ... on SimpleProductView {
      price {
        regular { amount { value currency } }
        tiers {
          tier { amount { value currency } }
          quantity {
            ... on ProductViewTierRangeCondition { gte lt }
          }
        }
      }
    }
  }
}
```

![Preiskorrektur](../assets/fix.svg) **Stufenpreise gefiltert nach dem Mindestendpreis** <!--DATA-6643-->

Die API gibt jetzt nur noch Preisstufen zurück, deren ermäßigter Preis **niedriger als** der minimale Endpreis des Produkts ist. Höhere Ebenen werden weggelassen, da stattdessen der Mindestendpreis für die Storefront gelten würde.

Gilt für:

- **Einfache Produkte**: `price.tiers` umfasst nur Ebenen mit `tier.amount.value` &lt; `price.final.amount.value` (Minimum final).
- **Komplexe Produkte**: `priceRange.minimum.tiers` und `priceRange.maximum.tiers` verwenden beim Erstellen der Preisspanne dieselbe Regel.

**Veröffentlichungsdatum**: 2. September 2025
<!-- v1.41 -->

![Fehlerbehebung](../assets/fix.svg) **Verbesserte Fehlerbehandlung bei fehlenden Preisinformationen**: Wenn die Preisdaten noch nicht eingegangen sind, gibt die API `null` für das Preisfeld zurück, anstatt einen Fehler auszulösen, sodass Kunden fehlende Daten ordnungsgemäß verarbeiten können.<!--DATA-6612-->

![Korrigieren](../assets/fix.svg) Sie die Verbesserungen auf Systemebene und in der Infrastruktur, um die Leistung und Stabilität zu verbessern.<!--DATA-6671-->

### Juli 2025

**Veröffentlichungsdatum**: 30. Juli 2025
<!-- v1.40 -->

![Korrigieren Sie](../assets/fix.svg) Verbesserungen auf Systemebene und in der Infrastruktur, um Sicherheit, Leistung und Stabilität zu verbessern.<!--DATA-6619-->

**Veröffentlichungsdatum**: 24. Juli 2025
<!-- v1.39 -->

![Neu](../assets/new.svg) **Empfehlungseinheiten nach Einheitenkennung abrufen**-Neuer GraphQL-Endpunkt `recommendationsByUnitIds` ruft Empfehlungseinheiten nach ihrer eindeutigen ID ab, um den Zugriff flexibler und zielgerichteter zu gestalten.

- `unitIds` ist erforderlich (Liste der abzurufenden recIds).
- Kontextparameter (`currentSku`, `cartSkus`, `userViewHistory`, `userPurchaseHistory`, `category`) verhalten sich genauso wie in der vorhandenen Recommendations-Abfrage.

- **Beispiel**

  ```graphql
  query {
    recommendationsByUnitIds(
      unitIds: ["11ee89d1-bfae-4582-a921-2ced44ff6bf7"]
      currentSku: "24-MB01"
      cartSkus: ["24-MB01"]
    ) {
      totalResults
      results {
        unitId
        unitName
        totalProducts
        productsView {
          sku
        }
        pageType
        typeId
        storefrontLabel
        displayOrder
      }
    }
  }
  ```

![Korrigieren Sie](../assets/fix.svg) Verbesserungen auf Systemebene und in der Infrastruktur, um Sicherheit, Leistung und Stabilität zu verbessern.<!--DATA-6316-->

**Veröffentlichungsdatum**: 15. Juli 2025
<!-- v1.38 -->

![Neu](../assets/new.svg) **Produkttypen von Geschenkkarten**-Der Catalog Storefront Service unterstützt jetzt Produktattribute als JSON-Objekte oder Arrays und ermöglicht so eine flexible Verwaltung komplexer Typen wie Geschenkkarten.<!--DATA-6573-->

+++Frühere Versionen

### Juni 2025

**Veröffentlichungsdatum**: 20. Juni 2025
<!-- v1.37 -->

![Neu](../assets/new.svg) **Hierarchische Preisbuchkonfiguration** - Präzise Preisbereiche für über- und untergeordnete Preisbücher. Berechnungen berücksichtigen Hierarchie und übernommene Regeln; reduziert Preisfehler, wenn mehrere Preisbücher verknüpft sind. Nur Adobe Commerce Optimizer. Siehe [Preisbücher](https://experienceleague.adobe.com/en/docs/commerce/optimizer/setup/pricebooks).

![Neue](../assets/new.svg) **Schlüssel ohne Unterscheidung der Groß-/Kleinschreibung**—Bei Schlüsselsuchen in Abfragen wird jetzt nicht mehr zwischen Groß-/Kleinschreibung unterschieden, wodurch Fehler durch Schlüsselschreibungen reduziert werden. <!--DATA-6494, DCAT-2495-->

**Veröffentlichungsdatum**: 20. Juni 2025
<!-- v1.36 -->

![Neue](../assets/new.svg) **öffentliche I/O-Ereignisse für die Catalog-Storefront**—Es wurden öffentliche I/O-Ereignisse für die Echtzeit-Integration und Beobachtbarkeit (CSS und EDS) hinzugefügt.<!--DATA-6329-->

![Neu](../assets/new.svg) **Server-seitiges Rendering (SSR)** - Architektonische Verbesserungen zur Unterstützung von SSR für bessere Leistung, SEO und UX bei großen Katalogen.<!--DATA-6278, DATA-6280-->

![Neu](../assets/new.svg) **Infrastruktur und Sicherheit**—Neue AWS-Rollen, ServiceNow-Integration und CI/CD-Pipelines für den Ereignis-Service.

![Neu](../assets/new.svg) **Ereignisformate und Beobachtbarkeit**—Optimierte Payloads, erweiterte Überwachung, verbesserte Variantenereignisdaten.<!--DATA-6332, DATA-6402, -->

![Korrigieren Sie](../assets/fix.svg) Verbesserungen auf Systemebene und in der Infrastruktur, um Sicherheit, Leistung und Stabilität zu verbessern.<!--DATA-6404, DATA-6410, -->

**Veröffentlichungsdatum**: 13. Juni 2025
<!-- v1.35 -->

![Neu](../assets/new.svg) **Nicht zwischengespeicherte Daten abrufen**-Aktivieren Sie die Kopfzeile `Magento-Is-Preview`, um nicht zwischengespeicherte Daten vom Katalog-Endpunkt an den Suchdienst zu übergeben.<!--DATA-6345-->

![Neu](../assets/new.svg) **Mehrfachauswahl-Produktoptionen**-GraphQL-API legt jetzt offen, ob Produktoptionen mehrere Auswahlen zulassen (z. B. Bundle „Mehrere Elemente auswählen„).<!--DATA-6487-->

![Neu](../assets/new.svg) Die Preisvalidierung bei der Datenaufnahme wurde aktualisiert, um Produkte ohne Preise zu unterstützen.<!--DATA-6098-->

![Fehlerbehebung](../assets/fix.svg) Verbesserte Fehlerbehandlung bei einfachen Paketpreisen in Adobe Commerce Optimizer.<!--DATA-6541-->

![Korrigieren Sie](../assets/fix.svg) Verbesserungen auf Systemebene und in der Infrastruktur, um Sicherheit, Leistung und Stabilität zu verbessern.<!--DATA-6273, DATA-6485, -->

### April 2025

**Veröffentlichungsdatum**: 8. April 2025
<!-- v1.34 -->

![Korrigieren Sie](../assets/fix.svg) Verbesserungen auf Systemebene und in der Infrastruktur, um Sicherheit, Leistung und Stabilität zu verbessern.<!--DATA-5732-->

<!-- v1.33 -->
![Die &#x200B;](../assets/fix.svg)-Infrastruktur unterstützt jetzt extrem große Kataloge (bis zu ~440 Millionen SKUs), ohne dass sich dies auf die vorhandene Arbeitslast auswirkt.

### März 2025

**Veröffentlichungsdatum**: 28. März 2025
<!-- v1.32 -->

![Fehlerbehebung](../assets/fix.svg) Attribute ohne Rollen werden für den zusammenstellbaren Katalog nicht mehr standardmäßig indiziert, wodurch die Indizierungszeit verkürzt und der Speicher reduziert wird. Altes Verhalten kann über ein Feature Flag wieder aktiviert werden.

![Korrigieren Sie](../assets/fix.svg) Verbesserungen auf Systemebene und in der Infrastruktur, um Sicherheit, Leistung und Stabilität zu verbessern.
<!--DATA-6348, DATA-6440, DATA-6446, DATA-6641-->

### Februar 2025

**Veröffentlichungsdatum**: 18. Februar 2025
<!-- v1.31 -->

![Korrigieren Sie](../assets/fix.svg) Verbesserungen auf Systemebene und in der Infrastruktur, um Sicherheit, Leistung und Stabilität zu verbessern.<!--DATA-6389, DATA-6367, DATA-6373-->

### Dezember 2024

**Veröffentlichungsdatum**: 9. Dezember 2024
<!-- v1.30 -->

Hauptversion: [Zusammensetzbares Katalogdatenmodell](https://developer.adobe.com/commerce/services/optimizer/) für Headless-Storefronts, Header-Management und die Handhabung von Produktdaten.

![Neu](../assets/new.svg) **CCDM (Composable Catalog Data Model)** - Unterstützt Kunden, die den Composable Catalog für Headless-Storefronts verwenden. Neue Endpunkte akzeptieren Katalogansicht- und Richtlinien-IDs (abwärtskompatibel). Konfigurierbare Produktdetails und Preise mit integrierter Paginierung.<!--DATA-6018, DATA-6288-->

![Neu](../assets/new.svg) **Header-Management**-`AC-Locale` für zusammenstellbare Katalog-API-Vorgänge in `AC-Scope-Locale` umbenannt. Header-Zuordnung und Standardwerte wurden angegeben.<!--DATA-6303, DATA-6078-->

![Neu](../assets/new.svg) **Produktdaten und Preise**-Unterstützung für das zusammensetzbare Katalogdatenmodell und verbesserte Preisverwaltung für konfigurierbare Produkte.<!--DATA-6279-->

`CurrencyEnum` wurde aktualisiert, um `NONE` für Produktsuchabfragen zu unterstützen, und zwar bei der Ausrichtung an der Verbundlogik.<!--DATA-6285-->

![Fehlerbehebung](../assets/fix.svg) **Infrastruktur und Upgrades**—Verbesserungen auf Systemebene für Sicherheit, Leistung und Stabilität.

![Fehlerbehebung](../assets/fix.svg) Bei Bundle-Produktoptionen werden jetzt nur noch aktivierte Produkte angezeigt.<!--DATA-6347-->

**Veröffentlichungsdatum**: 9. Dezember 2024
<!-- v1.29 -->

![Neu](../assets/new.svg) **Bildreihenfolge in Produktabfragen**—Produktbilder im Feld GraphQL `images` folgen jetzt dem Katalogexport `sortOrder`, um ein konsistentes Verhalten bei Storefront und API sicherzustellen.<!--DATA-6258-->

![Korrigieren Sie](../assets/fix.svg) Verbesserungen auf Systemebene und in der Infrastruktur, um Sicherheit, Leistung und Stabilität zu verbessern.<!--DATA-6619-->

**Veröffentlichungsdatum**: Dezember 2024
<!-- v1.28 -->

![Korrigieren Sie](../assets/fix.svg) Verbesserungen auf Systemebene und in der Infrastruktur, um Sicherheit, Leistung und Stabilität zu verbessern.
<!--DATA-6180, DATA-6230, DATA-6254, DATA-6257-->

### Oktober 2024

**Veröffentlichungsdatum**: 22. Oktober 2024
<!-- v1.26 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

Das ![neue](../assets/new.svg) GraphQL-Schema enthält jetzt `lastModifiedAt` in den Produktinformationen für genaue Sitemaps und die Neuindizierung von Suchmaschinen (z. B. Google).
<!--DATA-6209-->

### September 2024

**Veröffentlichungsdatum**: 26. September 2024
<!-- v1.27 -->

![Korrigieren Sie](../assets/fix.svg) Verbesserungen auf Systemebene und in der Infrastruktur, um Sicherheit, Leistung und Stabilität zu verbessern.
<!--DATA-6243-->

### August 2024

**Veröffentlichungsdatum**: 22. August 2024
<!-- v1.23 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Fehlerbehebung](../assets/fix.svg) Produktinformationen können jetzt ohne Produktüberschreibungsdaten (Preise) abgerufen werden. Zuvor haben diese Abfragen Folgendes zurückgegeben: `The following sku does not have product override data in the DB: <SKU value>. Make sure data is synced.`
<!--DATA-6121-->

**Veröffentlichungsdatum**: 13. August 2024
<!-- v1.22 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg) Unterstützung zum Abrufen aller Varianten nach Produkt-SKU hinzugefügt. Siehe die [Catalog Service API-Referenz](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/).
<!--DATA-6067-->

### Mai 2024

**Veröffentlichungsdatum**: 23. Mai 2024
<!-- v1.19 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer


![Fehlerbehebung](../assets/fix.svg) Das `InStock`-Flag für Optionswerte berücksichtigt jetzt den `enabled`-Status der Produktvariante.

<!--DATA-5033-->

![Korrektur](../assets/fix.svg) Es wurde Unterstützung für Produktpreise mit bis zu 16 Stellen und 4 Dezimalstellen hinzugefügt. Synchronisieren Sie über das [Daten-Management-Dashboard](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/data-transfer/data-sync/data-dashboard) oder [CLI](../data-export/data-export-cli-commands.md) neu, um Aktualisierungen anzuwenden.
<!--DATA-5033-->

#### Bekannte Einschränkungen

Die folgenden Funktionen werden noch nicht unterstützt:

- Die maximale Größe für die Payload dynamischer Attribute beträgt 9 MB.
- Der Gruppenproduktpreis kann mit einfachen Produktpreisen berechnet werden.
- In einem Bild-Array enthält nur das erste Bild Rollen.

Verwenden Sie API Mesh und die GraphQL-Kern-API für:

- Mindestpreis
- Preisstufe
- Bundle-Produkte mit Festpreisen

Weitere Informationen und Beispiele finden Sie unter [Katalog-Service und API-Mesh](mesh.md).

### April 2024

**Veröffentlichungsdatum**: 11. April 2024
<!-- v1.18 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg) Unterstützung für PHP 8.3 wurde hinzugefügt.

![Neu](../assets/new.svg) Die [`products`](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/products/)- und [`refineProduct`](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/refine-product/)-Abfragen geben jetzt anpassbare Optionsdaten für einfache und komplexe Produkte zurück.<!--DATA-5538-->

### Februar 2024

**Veröffentlichungsdatum**: 22. Februar 2024
<!-- v1.17 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg) Die [[!DNL Data Management Dashboard]](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/data-transfer/data-sync/data-dashboard) ist jetzt für Datenströme (Produktempfehlungen, Live-Suche, Katalog-Service) verfügbar. Erfordert `catalog-service` Metapaket v3.1.0+.

**Veröffentlichungsdatum**: 13. Februar 2024
<!-- v1.16 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neue](../assets/new.svg) Produktvideos werden jetzt von der Catalog Service-API unterstützt.
![Fehlerbehebung](../assets/fix.svg) Nicht vorrätige Optionen werden jetzt im PDP-Widget angezeigt.

#### Bekannte Einschränkungen

Diese Funktionen werden noch nicht unterstützt:

- Die maximale Größe für die Payload dynamischer Attribute beträgt 9 MB.
- Gruppenproduktpreis. Dieser Wert kann mit einfachen Produktpreisen berechnet werden.
- In einem Bild-Array enthält nur das erste Bild Rollen.

Verwenden Sie API Mesh und die GraphQL-Kern-API für:

- Mindestpreis
- [Preisstufe](mesh.md)

### Oktober 2023

**Veröffentlichungsdatum**: 12. Oktober 2023
<!-- v1.13 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Der neue](../assets/new.svg) Katalog-Service unterstützt die Markierung `inStock` für Produktvarianten.
![Neu](../assets/new.svg) Die Felder `urlKey` und `externalId` wurden zum GraphQL-Schema hinzugefügt.
![Neue](../assets/new.svg) herunterladbare Produkte und Geschenkgutscheine werden jetzt unterstützt.

### September 2023

**Veröffentlichungsdatum**: 19. September 2023
<!-- v1.12 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Der neue](../assets/new.svg) Katalog-Service verwendet jetzt die [SaaS-Preisindizierung](../price-index/price-indexing.md).
![Fehlerbehebung](../assets/fix.svg) Diese Version enthält Fehlerbehebungen und Verbesserungen auf der Service-Seite.

### Juli 2023

**Veröffentlichungsdatum**: 18. Juli 2023
<!-- v1.11 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

Der ![neue](../assets/new.svg) Katalog-Service unterstützt jetzt die [`recommendations`](https://developer.adobe.com/commerce/webapi/graphql/schema/product-recommendations/queries/recommendations/) GraphQL-Abfrage für Produktempfehlungen.

### Juni 2023

**Veröffentlichungsdatum**: 27. Juni 2023
<!-- v1.10 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg) Die Catalog Service-API unterstützt jetzt `related products`.

### April 2023

**Veröffentlichungsdatum**: 12. April 2023
<!-- v1.7 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Der neue](../assets/new.svg) Katalog-Service bereinigt jetzt gelöschte Produktvarianten.
![Fehlerbehebung](../assets/fix.svg) Skalierbarkeit und Leistungsverbesserungen der Infrastruktur.

### März 2023

**Veröffentlichungsdatum**: 28. März 2023
<!-- v1.6 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neue](../assets/new.svg) Farbfelder wurden zur Abfrage [`products`](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/products/) hinzugefügt.
![Neu](../assets/new.svg) hat die Möglichkeit hinzugefügt, `entityId` mithilfe von [API-Mesh](mesh.md) zu erhalten.

**Veröffentlichungsdatum**: 6. März 2023
<!-- v1.5 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neue](../assets/new.svg) Funktionen zu [`categories`](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/categories/) GraphQL wurden hinzugefügt.
![Korrektur](../assets/fix.svg) Verbesserte Leistung und API-Skalierbarkeit.

### Februar 2023

**Veröffentlichungsdatum**: 7. Februar 2023
<!-- v1.4 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.x und neuer

![Neues](../assets/new.svg) veröffentlichtes Metapaket für den Katalog-Service, um die Installationsschritte zu vereinfachen.
![Fehlerbehebung](../assets/fix.svg) API-Skalierbarkeit und Leistungsverbesserungen.

### Januar 2023

**Veröffentlichungsdatum**: 17. Januar 2023
<!-- v1.3 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.x und neuer

![Neu](../assets/new.svg) Das Onboarding wurde vereinfacht und verbessert.
![Neue &#x200B;](../assets/new.svg) Kunden-Sandbox-Endpunkte stehen für Vorproduktionstests zur Verfügung.
![Neue](../assets/new.svg) Unterstützung für virtuelle Produkte hinzugefügt.
![Fehlerbehebung](../assets/fix.svg) API-Skalierbarkeit und Leistungsverbesserungen.

### November 2022

**Veröffentlichungsdatum**: 18. November 2022
<!-- v1.1 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.x und neuer

Der ![neue](../assets/new.svg) Katalog-Service unterstützt jetzt das [API-Mesh](https://developer.adobe.com/graphql-mesh-gateway/) von Adobe.
![Korrektur](../assets/fix.svg) Verbesserte API-Skalierbarkeit und Gesamtleistung.

### Oktober 2022

**Veröffentlichungsdatum**: 4. Oktober 2022
<!-- v1.0 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.x und neuer

![Neue](../assets/new.svg) Unterstützung für gebündelte und gruppierte Produkte.
![Neu](../assets/new.svg) hat B2B-Sichtbarkeitsüberschreibungen hinzugefügt. Produkte können jetzt durchsucht und für bestimmte Kundengruppen zum Warenkorb hinzugefügt werden.
![Fehlerbehebung](../assets/fix.svg) Der Service ist jetzt stabiler und hat die Leistung verbessert.

### September 2022

**Veröffentlichungsdatum**: 12. September 2022
<!-- v0.3 -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.x und neuer

![Neue](../assets/new.svg) Variantenbilder: Produktbilder werden basierend auf ausgewählten Optionen zurückgegeben.
![Neue](../assets/new.svg) Preisrollen: Nur Mitglieder bestimmter Kundengruppen können Produktpreise sehen.
![Fehlerbehebung](../assets/fix.svg) Verbesserte Stabilität und Leistung des Service.
![Neue](../assets/new.svg) Aktualisierungen werden empfangen, wenn Produkte aus dem Katalog gelöscht werden.

### August 2022

**Veröffentlichungsdatum**: 9. August 2022
<!-- Beta -->

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.x und neuer

![Neu](../assets/new.svg) Die Abfragen `products` und `refineProduct` geben die folgenden Daten zurück:

- Vordefinierte (System-)Produktattribute.
- Dynamische Produktattribute und deren Filterung nach Rolle (Produktanzeigeseite/Produktlistenseite).
- Produktoptionen.
- Produktbilder und Filtern nach Rolle (PDP/PLP).
- Ein spezifischer Preis für einfache Produkte und Preisspannen für konfigurierbare Produkte.
- Kundengruppenpreise und Preisspannen. Sie geben einen standardmäßigen Fallback-Preis für Käufer ohne Kundengruppe zurück.
- Produkttypen, die B2B-kundenspezifische Preise verwenden.

+++

## Catalog Service-Metapaket

Aktualisierungen des PHP-Metapakets des Katalog-Services (`magento/catalog-service`).

- Für Kunden von Adobe Commerce as a Cloud Service wird die neueste Version in Ihrer Umgebung installiert.

- Für Adobe Commerce in der Cloud oder On-Premise empfiehlt Adobe die Verwendung von Composer , um das Catalog Service-Metapaket in Ihren Cloud-Umgebungen auf die neueste Version zu aktualisieren.

### Version v3.6.0

**Veröffentlichungsdatum**: 31. August 2026

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg) **Export anpassbarer Optionen**—Die Metapaket-Abhängigkeiten des Katalog-Services wurden aktualisiert, um das Modul zum Exportieren anpassbarer Optionen (`magento/module-customizable-options-data-exporter`) einzuschließen. Dieses Modul exportiert die anpassbaren Adobe Commerce-Optionen eines Produkts - sowohl auswählbare Optionen (Dropdown, Optionsschaltfläche, Kontrollkästchen, Mehrfachauswahl) als auch Einkäufer-Eingabeoptionen (Textfeld, Textbereich, Datei, Datum, Datum und Uhrzeit, Uhrzeit) -, sodass sie an den SaaS-Katalog weitergegeben werden, der vom Katalog-Service genutzt wird. <!--DATA-7366-->

![Neue](../assets/new.svg) Abhängigkeiten wurden aktualisiert, um die Kompatibilität zwischen dem Katalog-Service und Ihrem Commerce-Stack zu gewährleisten.

### Version v3.5.0

**Veröffentlichungsdatum**: 10. Juli 2026

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg) **URL-Schlüsselsynchronisierung für bereitgestellte Kategorien**—Die Abhängigkeiten des Catalog Service-Metapakets wurden aktualisiert, sodass sie das Modul „Catalog Staging Data Exporter“ enthalten (`magento/module-catalog-staging-data-exporter`). Dieses Modul exportiert Produkt-Feeds erneut, wenn eine Änderung in der Staging-Kategorie `url_key` angewendet wird, sodass gestaffelte Katalogänderungen korrekt in den SaaS-Katalog übertragen werden (Katalog-Service, Live-Suche und Produktempfehlungen).

![Neue](../assets/new.svg) Abhängigkeiten wurden aktualisiert, um die Kompatibilität zwischen dem Katalog-Service und Ihrem Commerce-Stack zu gewährleisten.

### Version v3.4.0

**Veröffentlichungsdatum**: 8. Juni 2026

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg) **Unterstützung für die Überwachung des Synchronisierungsstatus von Daten-Feeds**—Die Abhängigkeiten des Metapakets für den Katalog-Service wurden aktualisiert, um die Data Exporter Status-Erweiterung (`magento/module-data-exporter-status`) einzuschließen. Dies ermöglicht die [Überwachung des Synchronisierungsstatus von Daten-Feeds](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status) über den Commerce-Administrator, ohne dass zusätzliche Installations- oder Konfigurationsschritte erforderlich sind

![Neue](../assets/new.svg) Abhängigkeiten wurden aktualisiert, um die Kompatibilität zwischen dem Katalog-Service und Ihrem Commerce-Stack zu gewährleisten.

### Version v3.3.0

**Veröffentlichungsdatum**: 14. Oktober 2025

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neue &#x200B;](../assets/new.svg) **Datendienst-Upgrade**-`magento/data-services`-Abhängigkeit aktualisiert auf ^8.0.0. Überprüfen Sie vor dem Upgrade die Verwendung der Umgebung und der benutzerdefinierten Data Services-API auf Kompatibilität mit 8.x.

![Neue](../assets/new.svg) aktualisierte Version und Metadaten für Version 3.3.0.

### Version v3.2.0

**Veröffentlichungsdatum**: 12. April 2024

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neue &#x200B;](../assets/new.svg) Version und Metadaten für 3.2.0 aktualisiert. Keine weiteren Abhängigkeitsänderungen.

### Version v3.1.0

**Veröffentlichungsdatum**: 26. Januar 2024

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg) hat neue Paketabhängigkeiten hinzugefügt:

- **Exporter für Kategorieberechtigungsdaten** (`magento/module-category-permission-data-exporter`) zum Exportieren von Kategorieberechtigungsdaten, die vom Katalog-Service verwendet werden.
- **Administrator für Katalogsynchronisierung** `magento/module-catalog-sync-admin` für Admin-Benutzeroberfläche und Konfiguration im Zusammenhang mit Katalogsynchronisierung.

![Neue](../assets/new.svg) aktualisierte Version und Metadaten für Version 3.1.0.

## Installationsprogramm für den Katalog-Service

Das Installationsprogramm wird mit der Catalog Service-Erweiterung bereitgestellt und verarbeitet Installations- und Umgebungsprüfungen, damit der Katalog-Service mit Ihrem Commerce-Stack übereinstimmt.

- Für **Kunden von Adobe Commerce as a Cloud Service** wird die neueste Installationsprogrammversion in Ihrer Umgebung installiert.

- Für **Adobe Commerce in der Cloud-Infrastruktur** oder **On-Premise** sollten Sie die Ausrichtung des Installationsprogramms am [Metapaket für den Katalog-Service](#catalog-service-metapackage) beibehalten.

Jedes Mal, wenn Sie Composer zum Aktualisieren von `magento/catalog-service` verwenden, wird das Installationspaket automatisch auf die neueste Version aktualisiert. Sie können Composer auch verwenden, um `magento/catalog-service-installer` separat zu aktualisieren, wenn diese Versionshinweise eine Änderung beschreiben, die Sie benötigen, z. B. Unterstützung für eine neue PHP-Version. Auf diese Weise bleiben Ihre Installations-Tools mit der von Ihnen ausgeführten Version des Katalog-Service kompatibel.

### Version v1.0.6

**Veröffentlichungsdatum**: 25. März 2026

![Neu](../assets/new.svg) **PHP 8.5**—Stellt die Kompatibilität sicher, wenn der Katalog-Service auf PHP 8.5 ausgeführt wird.

## Verwandte Dokumentation

- Informationen zu Projekten, die in **Adobe Commerce in der Cloud, lokal oder in Adobe Commerce as a Cloud Service bereitgestellt werden, finden Sie in der folgenden Dokumentation:

  - [Handbuch zum Katalog-Service](overview.md)
  - [Catalog Service GraphQL-API-Referenz](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/)
  - [Adobe Commerce-Administratorhandbuch](https://experienceleague.adobe.com/en/docs/commerce-admin/user-guides/home)
  - [Handbuch zu Adobe Commerce as a Cloud Service](../cloud-service/overview.md)
  - [Handbuch zu Adobe Commerce in Cloud Manager](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/overview)

- Für Projekte, die **Adobe Commerce Optimizer** oder **Adobe Commerce Optimizer Connector** verwenden, lesen Sie bitte die folgende Dokumentation:

  - [Entwicklerhandbuch für Merchandising-Services](https://developer.adobe.com/commerce/services/optimizer/)
  - [Merchandising GraphQL API-Referenz](https://developer.adobe.com/commerce/services/reference/graphql/)
  - [Handbuch zu Adobe Commerce Optimizer](../optimizer/overview.md)
