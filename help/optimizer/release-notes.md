---
title: Versionshinweise zu Adobe Commerce Optimizer
description: Monatliche Versionsinformationen für [!DNL Adobe Commerce Optimizer], einschließlich Aktualisierungen der Datenaufnahme-REST-API und der GraphQL-API für den Datenabruf im Storefront-Katalog.
feature: Release Notes
role: Admin, Developer, User, Leader
recommendations: noCatalog
badgeSaas: label="Nur SaaS" type="Positive" url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce as a Cloud Service und [!DNL Adobe Commerce Optimizer] Projekte (von Adobe verwaltete SaaS-Infrastruktur)."
exl-id: e420d461-9ea2-4e32-aa37-230b14a297d7
TQID: 'https://experienceleague.adobe.com/apcpxN0AOniRcHDCa5MMAVWysxRO5mTcudXXXjET-Lo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8b9f3f5798a3d5068b9f0e8ca3df78d7f677893
workflow-type: tm+mt
source-wordcount: '2030'
ht-degree: 0%
---
# Versionshinweise

Die folgenden Versionshinweise enthalten Aktualisierungen für [!DNL Adobe Commerce Optimizer], einschließlich:

* Neue Funktionen und Verbesserungen in [[!DNL Adobe Commerce Optimizer Studio]](overview.md#quick-tour).
* Aktualisierungen der [Datenaufnahme-REST-API](https://developer.adobe.com/commerce/services/reference/rest/) und der [GraphQL-API für den Datenabruf im Storefront-Katalog](https://developer.adobe.com/commerce/services/reference/graphql/).

{{aco-api-updates-and-dropins}}

## Dezember 2026

>[!BEGINSHADEBOX]

_22. Dezember 2026_

![Neu](../assets/new.svg) **Produktattributdatentypen abfragen**: Die Catalog Service GraphQL-API für CCDM enthält jetzt ein Feld `dataType` (`String`) für den Typ `ProductViewAttribute`, damit Storefront-Kunden den gespeicherten Datentyp eines Attributs identifizieren und auswählen können, wie die Werte analysiert und formatiert werden sollen. Der Typ wird nicht aus dem Attributwert abgeleitet. Das Feld gibt `UNKNOWN_DATA_TYPE` zurück, wenn Metadatentypen fehlen oder unbekannt sind. Schließen Sie daher einen Fallback in Ihren Code ein. <!--DATA-7208-->

{{aco-release}}

>[!ENDSHADEBOX]

## November 2026

>[!BEGINSHADEBOX]

_2. November 2026_

![Fehlerbehebung](../assets/fix.svg) **Empfehlungsfilter-Gebietsschema** - Es wurde klargestellt, dass die Attributliste die Katalogquelle verwendet, die mit der ersten Katalogansicht verknüpft ist, wenn Sie **[!UICONTROL All Views]** auswählen. Siehe [Empfehlungsfilter](./merchandising/recommendations/filters.md).

_6. November 2026_

![Neue](../assets/new.svg) **Warenkorb- und Checkout-Integrationen von Drittanbietern**—Es wurde eine Anleitung zur Integration der Warenkorb- und Checkout-Services von Drittanbietern mit [!DNL Adobe Commerce Optimizer] hinzugefügt. Siehe [Integrationen](./integrations/integrations-overview.md#third-party-cart-and-checkout-integration).

![Fehlerbehebung](../assets/fix.svg) **Speicher für visuelle Produktinformationen**: Es wurde klargestellt, dass Sie die Speicherkapazität für [!DNL Product Visuals] erweitern können, indem Sie Ihre [!DNL AEM Assets]-Lizenz aktualisieren. Siehe [Beschränkungen und Grenzen](./boundaries-limits.md#product-visuals-limits).

![Fehlerbehebung](../assets/fix.svg) **AEM Assets-Einrichtungsanleitung** - Der eigenständige [!DNL Adobe Commerce Optimizer]-Einrichtungsfluss für [!DNL AEM Assets] wurde entfernt und die Einrichtungsanleitung wurde an die allgemeine [!DNL AEM Assets]-Konfigurationsdokumentation weitergeleitet. Siehe [Integrationen](./integrations/integrations-overview.md#product-visuals), [Katalogebenen](./setup/catalog-layer.md) und [Produktvisualisierungen](./setup/product-visuals.md).

![Neu](../assets/new.svg) **Empfehlungs-Referenzschlüssel** - dokumentiert **[!UICONTROL Reference Key]** als Alternative zur Empfehlungs-ID beim Konfigurieren eines Storefront-Empfehlungsblocks. Siehe [Empfehlungen erstellen und verwalten](./merchandising/recommendations/create.md#get-the-storefront-reference-key).

_16. November 2026_

![Neu](../assets/new.svg) **Facettenkapazität** - Es wurde dokumentiert, dass Sie die Facettenbegrenzung über eine Kundensupportanfrage erhöhen können. Siehe [Beschränkungen und Grenzen](./boundaries-limits.md#catalog-views-and-policies).

{{aco-release}}

>[!ENDSHADEBOX]

## Oktober 2026

>[!BEGINSHADEBOX]

_1. Oktober 2026_

![Neu](../assets/new.svg) **B2B-freigegebene Katalogansichten** - Dokumentation, wie freigegebene B2B-Kataloge automatisch als private Katalogansichten bereitgestellt werden können, zusammen mit der manuellen Einrichtungsoption für andere Anwendungsfälle. Es wurde auch klargestellt, dass die Rotation von eingeschränkten Zugriffsschlüsseln nicht automatisiert ist. Siehe [Private Katalogansichten](./setup/private-catalog-view.md), [Schlüssel mit eingeschränktem Zugriff](./setup/restricted-access-keys.md), [Datensynchronisierung](./setup/data-sync.md) und die [Launch-Checkliste](./launch/launch-checklist.md).

_12. Oktober 2026_

![Neu](../assets/new.svg) **Filter für nicht vorrätige Empfehlungen** - Es wurde der Filter für den Ausschluss von nicht vorrätigen Produkten hinzugefügt, mit dem Sie verhindern können, dass nicht vorrätige Produkte in Empfehlungseinheiten angezeigt werden. Siehe [Empfehlungsfilter](./merchandising/recommendations/filters.md#out-of-stock).

_14. Oktober 2026_

![Fehler beheben](../assets/fix.svg) **Intelligente Ranking-Verstärkungswerte** - Der dokumentierte Standardwert wurde auf `50` und der maximale Wert auf `1000` korrigiert. Siehe [Erstellen und Verwalten von Merchandising-Regeln](./merchandising/rules/add.md#intelligent-ranking-boost).

_16. Oktober 2026_

![Fehlerbehebung](../assets/fix.svg) **Name der Standardsuchregel** - Der Name der Merchandising-Regel wurde von [!UICONTROL All product listings] auf [!UICONTROL Default search rule] geändert, damit er mit der Admin-Benutzeroberfläche übereinstimmt. Siehe [Übersicht über Merchandisingregeln](./merchandising/rules/overview.md) und [Erstellen und Verwalten von Merchandisingregeln](./merchandising/rules/add.md).

_21. Oktober 2026_

![Korrektur](../assets/fix.svg) **Einschränkungen bei Zugriffsschlüsseln** - Die Anzahl der eingeschränkten Zugriffsschlüssel für die einzelnen Umgebungen wurde aus den dokumentierten Beschränkungen entfernt. Siehe [Beschränkungen und Grenzen](./boundaries-limits.md#catalog-views-and-policies).

_22. Oktober 2026_

![Neu](../assets/new.svg) **Empfehlungsattributfilter**—Es wurde eine Anleitung zur Aktivierung von Attributfiltern über die Metadaten-API hinzugefügt. Siehe [Empfehlungsfilter](./merchandising/recommendations/filters.md#attributes).

{{aco-release}}

>[!ENDSHADEBOX]

## September 2026

>[!BEGINSHADEBOX]

_3. September 2026_

### Attribut-Ranking (Betaversion)

[!DNL Adobe Commerce Optimizer] Merchandising-Regeln unterstützen jetzt [**Attribut-Ranking**](./merchandising/rules/add.md#attribute-ranking) für die **Standard-Suchregel**, **Kategorieregel** und **Suchregel**. Eine **[!UICONTROL Boost]**-, **[!UICONTROL Bury]**- oder **[!UICONTROL Hide]**-Aktion automatisch auf jedes Produkt anwenden, das einer oder mehreren Attributbedingungen entspricht, z. B. Marke oder Kategorie, ohne einzelne SKUs auszuwählen. Das Attribut-Ranking befindet sich in der Beta-Phase. [Weitere Informationen](./merchandising/rules/add.md#attribute-ranking).

_9. September 2026_

![Neue](../assets/new.svg) **HTTP-Header-Trigger-Richtlinien mit mehreren Werten**—Trigger-Richtlinien, die den Transporttyp `HTTP_HEADER` verwenden, können jetzt mehrere kommagetrennte Werte in einer einzigen Kopfzeile empfangen (z. B. `AC-Policy-Vehicle: UNIVERSAL,veh-bolt-mammoth-limited-2025`). Richtlinienfilter, die `IN` verwenden, werten die Werte mit der Semantik `OR` aus. Filter, die `EQUALS`, `GREATER_THAN_EQUAL` oder `LESS_THAN_EQUAL` verwenden, lehnen die Anfrage mit einem Validierungsfehler ab, wenn die Kopfzeile mehrere Werte enthält. Dieses Verhalten gilt nur für Trigger-Richtlinien, die den Transport `HTTP_HEADER` verwenden. [Weitere Informationen](./setup/policies.md#multi-value-http-header-triggers).
<!--COMOPT-2439-->

{{aco-release}}

>[!ENDSHADEBOX]

## August 2026

>[!BEGINSHADEBOX]

_7. August 2026_

![Neu](../assets/new.svg) **Neues `externalIds`-Feld** - Dem Catalog Service GraphQL wurden `externalIds` hinzugefügt. Dadurch wird die mit einem Produkt verknüpfte externe Datenquelle verfügbar gemacht, damit Storefront- und Integrationsnutzer die Ursprungsdatenquelle identifizieren können. Siehe [Rückgabe externer IDs für ein Produkt](https://developer.adobe.com/commerce/services/optimizer/merchandising-services/use-cases#return-external-ids-for-a-product){target="_blank"}
<!--DATA-7307-->

![Fehlerbehebung](../assets/fix.svg) **Richtige `refineProduct`-Antwort für konfigurierbare Produkte**. Es wurde ein Problem behoben, bei dem die Abfrage `refineProduct` `priceRange: null` und `roles: ["hidden"]` für bestimmte konfigurierbare Produkte zurückgab, um genaue Preis- und Sichtbarkeitsinformationen für Storefront-Kunden sicherzustellen.
<!--COMOPT-2367-->

{{aco-release}}

>[!ENDSHADEBOX]

## Juli 2026

>[!BEGINSHADEBOX]

_20. Juli 2026_

![Korrektur](../assets/fix.svg) **Kategoriennavigationsleistung**: Auf den Kategoriendienst wurden Leistungsoptimierungen angewendet, was zu einem höheren Durchsatz und einer niedrigeren P99-Latenz für die Abfrage `CategoryNavigation` führte. Dies verbessert die Reaktionsfähigkeit des Dienstes und das Gesamterlebnis des Benutzers unter hoher Last.
<!--DATA-7131 DATA-7250-->

{{aco-release}}

>[!ENDSHADEBOX]

## Juni 2026

>[!BEGINSHADEBOX]

_24. Juni 2026_

<!-- v1.3 -->

![Neu](../assets/new.svg) **Neues `canEditQuantity`-Feld** - `canEditQuantity` zu `ProductViewOptionValueProduct` in Catalog Service GraphQL hinzugefügt. Sie stellt die optionale Mengeneinstellung **Benutzerdefiniert** für die Bundle-Auswahl vom Commerce-Admin zur Verfügung, sodass Storefront-Kunden bestimmen können, ob die Menge einer Bundle-Auswahl bearbeitbar ist.
<!--COMOPT-2050-->

### Semantische Suche

[!DNL Adobe Commerce Optimizer] unterstützt jetzt die **[semantische Suche]** auf der Registerkarte [**Erweiterte Suche**](./settings.md#advanced-search) in **[!UICONTROL Settings]**. Die semantische Suche verwendet KI, um Produkte anhand von Bedeutung und Kontext neben der Keyword-Suche abzugleichen, wodurch die Anzahl leerer Suchseiten für Abfragen in natürlicher Sprache reduziert wird. Sie ist standardmäßig für geeignete englische Kataloge aktiviert. Sie können optional **[!UICONTROL Semantic boost]**, **[!UICONTROL Similarity threshold]** und **[!UICONTROL Fuzzy search]** auf derselben Registerkarte abstimmen. Es sind keine Änderungen an der Attributeinrichtung oder der Storefront erforderlich. [Weitere Informationen](./setup/semantic-search.md).

### Preisfilter für Empfehlungen (Betaversion)

Einheiten für Produktempfehlungen unterstützen jetzt [**Preisfilter**](./merchandising/recommendations/filters.md#price) im Schritt **[!UICONTROL Filter products]**. Schließen Sie Kandidaten mit **statischen** Mindest- und Höchstbereichen oder **dynamischen** Regeln auf der Produktdetailseite ein, die empfohlene Produkte mit dem aktuell angezeigten **endgültigen berechneten Preis** des Produkts aus dem aktiven Preisbuch der Storefront vergleichen. Preisregeln filtern das Kandidatenset. Produkte werden nicht neu eingestuft. [Weitere Informationen](./merchandising/recommendations/filters.md#price).

{{aco-release}}

>[!ENDSHADEBOX]

## Mai 2026

>[!BEGINSHADEBOX]

### Intelligente Ranking-Optimierung

[Merchandising-Regeln](./merchandising/rules/add.md#intelligent-ranking-boost) für Suche, Standardproduktlisten und [Kategorieseiten](./merchandising/rules/add.md#rule-types) enthalten jetzt **[!UICONTROL Intelligent Ranking Boost]**. Sie können anpassen, wie stark Strategien wie **Am häufigsten angezeigt** oder **Trends** die Produktreihenfolge in Bezug auf die Textrelevanz bei Such- und Verhaltenssignalen in Kategorielisten beeinflussen. Die Regelvorschau spiegelt Ihre Einstellung wider. Die Steigerung wird zur Abfragezeit angewendet, sodass Sie keine erneute Synchronisierung des Katalogs benötigen, wenn Sie Änderungen daran vornehmen.

### API-Aktualisierungen

_28. Mai 2026_

<!-- v1.2 -->

![Fehlerbehebung](../assets/fix.svg) **Vollständige Navigationsbäume**: Getaggte untergeordnete Kategorien sind jetzt korrekt in familiengefilterten `navigation`-Bäumen enthalten, wenn ein nicht getaggter Zwischenknoten im Pfad vorhanden ist. Diese Fehlerbehebung stellt sicher, dass Käufern alle relevanten Kategorien in der Navigation angezeigt werden, sodass sie leichter durchsuchen und Artikel finden können.
<!--DATA-7183-->

![Fehlerbehebung](../assets/fix.svg) **Leere Slug-Behandlung in `categoryTree` Anfragen**: Es wurde ein Problem behoben, bei dem die Abfrage [`categoryTree`](https://developer.adobe.com/commerce/services/reference/graphql/#categorytree) einen internen Server-Fehler zurückgab, wenn das Argument `slugs` eine leere Zeichenfolge enthielt. Leere Slug-Werte werden jetzt ignoriert, sodass Storefronts und Integrationen Kategoriedaten ohne fehlgeschlagene Anfragen auflösen können.
<!--DATA-7184-->

![Fehlerbehebung](../assets/fix.svg) **`searchCategory`-Anfragen geben Ergebnisse zurück, bei denen nicht zwischen Groß- und Kleinschreibung unterschieden wird**. Die Abfrage `searchCategory` sortiert Suchergebnisse jetzt alphabetisch ohne Unterscheidung der Groß-/Kleinschreibung, was eine konsistente und vorhersehbare Reihenfolge gewährleistet. Kategorien mit kürzeren Präfixen werden zuerst angezeigt, wenn die Namen ansonsten identisch sind.
<!--COMOPT-2142-->

_4. Mai 2026_

<!--v1.53-->

**Korrekte Währungsanzeige**: Die Storefront-Produktpreise zeigen jetzt für alle Produkttypen den korrekten Währungscode an (z. B. USD). Zuvor zeigten einige Produkte `NONE` anstelle der erwarteten Währung, was zu fehlenden Preisen führte.

<!--DATA-7115-->

{{aco-release}}

>[!ENDSHADEBOX]

## April 2026

**Veröffentlichungsdatum**: 7. April 2026

>[!BEGINSHADEBOX]

### Katalogregeln

[Kategorieregeln](./merchandising/rules/add.md) Erweitern Sie die Merchandising-Regeln, damit Sie Kategorien auswählen und die Produktreihenfolge auf Kategorieseiten mit demselben Ranking und denselben Aktionen (Pin, Boost, Bury) wie bei der Suche steuern können.

### Preisfilter (Beta)

Empfehlungsfilter enthalten jetzt einen [Preisbereichsfilter](./merchandising/recommendations/filters.md#price) (Minimum und Maximum).

### API-Aktualisierungen

_29. April 2026_

<!--v1.52 release-->

**Anfrage-Batching erforderlich** - Die GraphQL-API erzwingt jetzt maximal 100 SKUs pro Anfrage, wenn Sie Katalogdaten abrufen. Siehe [dokumentierte Beschränkungen und Grenzen](https://experienceleague.adobe.com/de/docs/commerce/optimizer/boundaries-limits#product-discovery).

<!--DATA-7156-->

_17. April 2026_

<!--v1.51 release-->

**Kategorien nach Namen mit GraphQL suchen** — Die neue Abfrage [`searchCategory`](https://developer.adobe.com/commerce/services/reference/graphql/) gibt übereinstimmende Kategorien mit Paginierung für Storefronts und Integrationen zurück. Parameter und Antwortfelder finden Sie in der API-Referenz. <!--COMOPT-1819-->

_7. April 2026_

<!--v1.50 release-->

**Einfachere Kategoriesuche** - Die Abfrage [categoryTree](https://developer.adobe.com/commerce/services/reference/graphql/#categorytree) behandelt `family` als optional, sodass Sie Kategorien durch einen Slug auflösen können, ohne eine Familie anzugeben.

{{aco-release}}

>[!ENDSHADEBOX]

## März 2026

In diesem Monat gab es keine [[!DNL Adobe Commerce Optimizer Studio]](overview.md#quick-tour) Versionen. Siehe API-Aktualisierungen unten.

>[!BEGINSHADEBOX]

### API-Aktualisierungen

_24. März 2026_

Dynamische Pakete geben jetzt eine berechnete Preisspanne zurück. <!--DATA-7014-->

{{aco-release}}

>[!ENDSHADEBOX]

## Februar 2026

**Veröffentlichungsdatum**: 19. Februar 2026

>[!BEGINSHADEBOX]

### Katalogansicht für Merchandising-Regeln und -Empfehlungen

Sie können jetzt eine Katalogansicht angeben, wenn Sie [Empfehlungseinheiten erstellen](./merchandising/recommendations/create.md) oder [Merchandising-Regeln](./merchandising/rules/add.md).

### API-Aktualisierungen

_19. Februar 2026_

<!--v1.48-->

**Inhalte mit umfangreicheren Kategorien für Storefronts** — Die Abfrage [categoryTree](https://developer.adobe.com/commerce/services/reference/graphql/#categorytree) gibt jetzt Beschreibungen, Bilder und SEO-Meta-Tags zurück, damit Storefronts Seiten mit umfangreicheren Kategorien rendern können.<!--DATA-6933-->

_12. Februar 2026_

<!--v1.49-->

**Erweiterte Produktdaten nach Kategorie** - Die GraphQL-API fügt den Typ [`CategoryProductView`](https://developer.adobe.com/commerce/services/reference/graphql/#categoryproductview){target="blank"} hinzu, damit Sie Produkte nach Kategorie mit weniger Umläufen abfragen und filtern können.

{{aco-release}}

>[!ENDSHADEBOX]

## Januar 2026

In diesem Monat gab es keine [[!DNL Adobe Commerce Optimizer Studio]](overview.md#quick-tour) Versionen. Siehe API-Aktualisierungen unten.

>[!BEGINSHADEBOX]

### API-Aktualisierungen

_19. Januar 2026_

* **Unterstützung umfangreicherer Kategorien mit der REST-API** — [API-Kategorien](https://developer.adobe.com/commerce/services/reference/rest/#operation/createCategories)-Vorgänge akzeptieren jetzt zusätzlich zu `families` optionale `metaTags`-, `images`- und `description`-Werte, sodass Sie umfangreichere Merchandising- und SEO-Details für Kategorien bereitstellen können.

{{aco-release}}

>[!ENDSHADEBOX]

## Dezember 2025

**Veröffentlichungsdatum**: 10. Dezember 2025

>[!BEGINSHADEBOX]

### Möglichkeiten

Merchandiser können jetzt KI-gestützte Empfehlungen über [Adobe Sites Optimizer](./manage-results/opportunities.md) erhalten, um Site-Probleme zu erkennen und Leistungskorrekturen vorzuschlagen.

### Katalogebenen

Merchandiser können jetzt [Katalogebenen](./setup/catalog-layer.md) verwenden, um Produktdaten zu überlagern, ohne den Quellkatalog zu bearbeiten, die Ebenenpriorität zu verwalten und die automatische Fehlerbehebung in Adobe Sites Optimizer zu verwenden.

{{aco-release}}

>[!ENDSHADEBOX]

## November 2025

In diesem Monat gab es keine [[!DNL Adobe Commerce Optimizer Studio]](overview.md#quick-tour) Versionen. Siehe API-Aktualisierungen unten.

>[!BEGINSHADEBOX]

### API-Aktualisierungen

_21. November 2025_

**Aktualisierte Authentifizierungsanweisungen für die Datenaufnahme-REST-API** — Die Anweisungen verweisen jetzt auf OAuth-Zugriffstoken und die richtigen Developer Console-Berechtigungsbereiche für den Datenaufnahme-Service. Wenn Ihre Berechtigungsbereiche veraltet sind, generieren Sie sie neu, um den Zugriff zu behalten.

_3. November 2025_

<!-- v1.43 -->

**Mehrschichtige, lokalisierte Produktinhalte in GraphQL** — Sie können jetzt kanalspezifische, gebietsschemaspezifische Produktinhalte von [!DNL Adobe Commerce Optimizer] bereitstellen.

* Anpassen von Produktinhalten nach Kundensegment
* Anwenden von gebietsschemaspezifischen Überschreibungen ohne Duplizieren von Basiskatalogdaten
* Überschreibungen auf Feldebene mit Ebenenmasken steuern
* Verwenden von Premium-, saisonalen und für Mobilgeräte optimierten Inhaltsebenen

Keine Änderung des GraphQL-API-Schemas: Ebenen werden über die vorhandenen Abfrage- und Anfrage-Header `products` angewendet. Siehe [Katalogebene](./setup/catalog-layer.md).

{{aco-release}}

>[!ENDSHADEBOX]

## Oktober 2025

**Veröffentlichungsdatum**: 14. Oktober 2025

>[!BEGINSHADEBOX]

### Commerce Optimizer Salesforce Commerce Connector

[!DNL Commerce Optimizer Salesforce Commerce Connector] ist ein neues App Builder-Starter-Kit, das Salesforce B2C Commerce-Katalogdaten mit [!DNL Commerce Optimizer] synchronisiert.<!--COMOPT-536-->

**Für Administratoren:**

* Salesforce-Katalogänderungen (Produkte, Preise, Metadaten, Preislisten) werden automatisch mit [!DNL Commerce Optimizer] synchronisiert.
* Läuft außerhalb von [!DNL Adobe Commerce] für weniger Integrations-Touchpoints.
* Geplante Aktualisierungen halten [!DNL Commerce Optimizer]-Daten für Merchandising und Recommendations auf dem neuesten Stand.

**Für Entwickler:**

* Erweiterbares Framework für die Aufnahme des Salesforce-Katalogs in SaaS-Merchandising-Services.
* Referenzimplementierungen, Designdokumente und Code-Beispiele für schnellere Builds und die Fehlerbehebung.

### Mehrschichtige Suche

* **Mehrschichtige Suche (GA)** — Die Produktsuche unterstützt jetzt die `startsWith`- und `contains`-Zuordnung. Siehe [Mehrschichtige Suche und erweiterte Suchtypen](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search/#layered-search-and-expansion-of-search-types).

### API-Aktualisierungen

* _17. Oktober 2025_

  **REST-API-Unterstützung für die Aufnahme von Produktebenen hinzufügen** — Verwenden Sie die [Catalog Layers-API](https://developer.adobe.com/commerce/services/reference/rest/#tag/Product-Layers), um Basisproduktdaten für bestimmte Kontexte, Gebietsschemata oder Geschäftsanforderungen anzupassen und zu überschreiben. Nachdem Sie Ebenen erstellt haben, können Sie sie über [Adobe Commerce Optimizer Studio](./setup/catalog-layer.md) anwenden und verwalten.<!--DATA-6632-->

* _14. Oktober 2025_

  **Programmgesteuerte Kategoriestrukturen** — Erstellen, Aktualisieren und Verwalten von Kategoriestrukturen für Navigation und Gruppierung über REST (global oder kanalspezifisch) im benötigten Maßstab - bis zu 10.000 Bäume und 500 Kategorien pro Baum. Siehe [Kategorien](https://developer.adobe.com/commerce/services/reference/rest/#tag/Categories){target="blank"} in der _Referenz zur Catalog Data Ingestion REST API_.<!--DCAT-2649-->

* _8. Oktober 2025_

  **Klarere Kategoriezuordnung für die Datenaufnahme** — In neuen Richtlinien werden das Kategorie-Slug-Format und die Hierarchieregeln erläutert und klargestellt, dass die `routes.path`-Produktwerte mit einem vorhandenen Kategorie-Slug übereinstimmen müssen (z. B. `men/clothing`).

{{aco-release}}

>[!ENDSHADEBOX]

## September 2025

In diesem Monat gab es keine [[!DNL Adobe Commerce Optimizer Studio]](overview.md#quick-tour) Versionen. Siehe API-Aktualisierungen unten.

>[!BEGINSHADEBOX]

### API-Aktualisierungen

_23. September 2025_

* **Kategorien mithilfe der REST-API verwalten** — Verwenden Sie die [Kategorien-API](https://developer.adobe.com/commerce/services/reference/rest/#operation/createCategories), um Kategorien zu erstellen und zu verwalten. Kategorien organisieren Produkte in logische Gruppen und unterstützen verschachtelte Hierarchien über Slug-basierte Pfade. Nachdem Sie den Produkten Kategorien zugewiesen haben, rufen Sie sie mit den GraphQL-`[navigation](https://developer.adobe.com/commerce/services/reference/graphql/#navigation)` und `[categoryTree](https://developer.adobe.com/commerce/services/reference/graphql/#categorytree)` Abfragen ab, um Storefront-Menüs und Kategoriestrukturen zu rendern.<!--DCAT-2626-->

{{aco-release}}

>[!ENDSHADEBOX]

## August 2025

**Veröffentlichungsdatum**: 28. August 2025

>[!BEGINSHADEBOX]

### EU-Region jetzt verfügbar

Für IMS-Organisationen steht die EU-Produktionsregion (**eu1**) zur Verfügung. Wenn Sie [eine [!DNL Commerce Optimizer] Instanz](./get-started.md#step-1-create-an-instance) in Cloud Manager hinzufügen, wählen Sie **[!UICONTROL European Union]** als **[!UICONTROL Region]** aus (nur Produktion).

Die Basis-Produktions-URLs für die Region der Europäischen Union lauten:

* Administrator: `https://eu1.admin.commerce.adobe.com`
* REST und GraphQL: `https://eu1.api.commerce.adobe.com`

![Dialogfeld &quot;Cloud Manager-Instanz erstellen“ mit dem Feld „Region“](./assets/create-instance.png){width="600" align="center" zoomable="yes"}

{{aco-release}}

>[!ENDSHADEBOX]
