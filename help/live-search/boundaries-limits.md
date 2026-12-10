---
title: Grenzen und Beschränkungen
description: Erfahren Sie mehr über die Grenzen und Beschränkungen für [!DNL Live Search], um sicherzustellen, dass es den Anforderungen Ihres Unternehmens entspricht.
role: Admin, Developer
exl-id: 28b8d98f-0784-4c4d-b382-81c01838e0de
TQID: https://experienceleague.adobe.com/QIKvaTUGLWd6yw6cEAyDkP9tCgEcJHLdiwpZDtx1-p4
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 972fd39b5fea0a15f33cb9035cc796ff061bf511
workflow-type: tm+mt
source-wordcount: '1471'
ht-degree: 0%
---
# Grenzen und Beschränkungen

Wenn es um die Site-Suche geht, bietet Ihnen Adobe Commerce Optionen. Um sicherzustellen, dass [!DNL Live Search] und [!DNL Catalog Service] den Anforderungen Ihres Unternehmens entsprechen, überprüfen Sie die folgenden Grenzen und Beschränkungen. Wenn Sie erweiterte Suchfunktionen wie Inhaltssuche, BYOA (bring-your-own-algorithm) oder attributbasiertes Merchandising benötigen, sollten Sie eine Suchlösung eines Drittanbieters in Betracht ziehen.

## Allgemein

- Der Suchadapter ist seit [!DNL Live Search] 4.0.0 [veraltet](release-notes.md#live-search-400). Das Widget Produktlistenseite (PLP) ist die unterstützte Lösung für alle [!DNL Live Search]-Implementierungen, die in Zukunft durchgeführt werden. Der Suchadapter erhält nur sicherheitsbezogene Updates. Informationen zur Migration zum PLP-Widget finden Sie im [Migrationshandbuch](migrate-to-plp.md).
- Das Modul [Erweiterte Suche](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/catalog/search/search) ist deaktiviert, wenn [!DNL Live Search] installiert ist, und der Link Erweiterte Suche in der Storefront-Fußzeile wird entfernt.
- [Preisstufe](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/products/pricing/product-price-tier) wird im Feld [!DNL Live Search] und im Widget „Produktlistenseite“ nicht unterstützt.
- Die Produktpreise enthalten die Mehrwertsteuer (MwSt.), aber [!DNL Live Search] kann die MwSt. nicht als separaten Wert anzeigen.
- Die Inhaltssuche (CMS-Seiten und -Blöcke) wird nicht unterstützt.
- Die maximale Anzahl von Ergebnissen, die paginiert werden können, beträgt 10.000. Um sicherzustellen, dass Käufer keine tiefe Paginierung verwenden müssen, wenn eine Kategorie oder ein Suchergebnis eine große Anzahl von Produkten enthält, bieten Sie aussagekräftige Möglichkeiten, Produkte zu filtern.
- Es gibt eine feste Grenze von 1 MB pro Attribut, einschließlich Beschreibung und benutzerdefinierten Attributen.
- Der Suchadapter unterstützt keine Produktattribute, die mit einem benutzerdefinierten Quellmodell erstellt und als Facetten verwendet werden. Um diese Funktion zu unterstützen, müssen Sie das Widget [Produktauflistungsseite](plp-styling.md) verwenden.
- Benutzerdefinierte Produkttypen werden nicht unterstützt.
- Benutzerdefinierte Attribute, die programmgesteuert mit `"is_user_defined": false` erstellt wurden, werden nicht unterstützt.
- Sie können Ergebnisse mithilfe der Bedingungen „Beginnt mit“ oder „Enthält“ mit einigen Einschränkungen filtern, wie in der [Entwicklerdokumentation](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#limitations) beschrieben.
- Sie können Leistungsmetriken nur innerhalb des letzten Jahres verfolgen.
- Wenn eine Suchabfrage mehrere Wörter enthält, werden diese aufgrund des Leerzeichens zwischen den Wörtern als separate Suchbegriffe behandelt. Verwenden Sie [Synonyme](./synonyms.md), wenn Sie mehrwortige Suchabfragen berücksichtigen möchten.
- [!DNL Live Search] unterstützt [Umleitungen von Suchbegriffen](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/catalog/search/search-terms) nicht nativ. Implementieren Sie Weiterleitungen mithilfe von Fastly oder einer anderen benutzerdefinierten Konfiguration.

## Indizierung

- [!DNL Live Search] [indiziert](indexing.md) bis zu insgesamt 450 Produktattribute pro Shop-Ansicht. Diese Attribute verteilen sich wie folgt:
  - 50 sortierbare Attribute
  - 200 filterbare Attribute
  - 200 durchsuchbare Attribute
- [!DNL Live Search] indiziert nur Produkte aus der Adobe Commerce-Datenbank.
- CMS-Seiten sind nicht indiziert.
- Die Attribute SKU, Name und Kategorie sind standardmäßig durchsuchbar und können nicht von der Suche ausgeschlossen werden. Heben Sie die Zuweisung der Produkte zu den Kategorien auf, wenn sie nicht zu diesen Kategorien gehören sollen.

## Facetten

- Standardmäßig können Sie bis zu 100 filterbare Attribute als Facetten konfigurieren. Geeignete Händler können über den [Adobe-Support](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide){target="_blank"} eine Erhöhung auf maximal 500 Facetten anfordern. Die Genehmigung unterliegt der Eignungs- und Leistungsbewertung.
- Innerhalb einer Facette können maximal 100 Buckets zurückgegeben werden. Wenn Sie mehr als 100 Behälter zurückgeben müssen, [erstellen Sie ein Support-Ticket](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide), damit Adobe die Leistungsauswirkungen analysieren und ermitteln kann, ob es möglich ist, diese Grenze für Ihre Umgebung zu erhöhen.
- Dynamische Facetten können Leistungsprobleme bei großen Indizes und Indizes mit hoher Ordinalität verursachen. Wenn Sie dynamische Facetten erstellt haben und eine Leistungsbeeinträchtigung oder das Laden einer Seite mit Zeitüberschreitungsfehlern bemerken, versuchen Sie, Ihre Facetten zu ändern und anzuheften, um festzustellen, ob dies Ihr Leistungsproblem behebt.
- Der Lagerstatus (`quantity_and_stock_status`) wird nicht als Facette unterstützt. In [!DNL Adobe Commerce] in der Cloud-Infrastruktur und On-Premises können Sie [!UICONTROL Display Out of Stock Products] = [!UICONTROL No] im Admin festlegen, um nicht vorrätige Produkte zu filtern. Diese Funktion wird nativ im Modul [PLP-Widget](plp-styling.md) unterstützt. Die Einstellung ist in [!DNL Adobe Commerce as a Cloud Service] Admin nicht verfügbar, verwenden Sie daher stattdessen einen `inStock`-API-Filter. Weitere Informationen finden Sie unter [Verwalten von nicht vorrätigen Produkten](manage-out-of-stock-products.md).
- Datentypattribute werden nicht als Facette unterstützt.
- Änderungen, die an den Attributmetadaten vorgenommen werden, nachdem dieses Attribut als Facette hinzugefügt wurde, werden in der Facette nicht widergespiegelt.
- Sie können bis zu 50 sortierbare Attribute und 200 durchsuchbare Attribute haben.

## Abfrage

- [!DNL Live Search] verwendet einen eindeutigen [GraphQL-Endpunkt](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/) für Abfragen zur Unterstützung von Funktionen wie dynamisches Facettieren und Suche nach eigener Eingabe. Obwohl es der [GraphQL-API](https://developer.adobe.com/commerce/webapi/graphql/) ähnelt, gibt es einige Unterschiede, und einige Felder sind nicht vollständig kompatibel.
- Die maximale Anzahl von Ergebnissen, die in einer Suchanfrage zurückgegeben werden können, beträgt 10.000.
- Die maximale Anzahl von Ergebnissen pro Seite ist 100.
- Es ist nicht möglich, Ergebnisse mithilfe eines Attributs vom Typ Datum zu filtern.

>[!NOTE]
>
>Für die Sortierung nach Position muss ein gültiger `categoryPath`- oder `categoryIds`-Filter aktiv sein. [Weitere Informationen](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#error-handling-for-categorypath-and-categoryids).

## Merchandising suchen

- Die maximale Anzahl von [Merchandising-Suchregeln](rules.md) pro Store-Ansicht ist 50.
- Die maximale Anzahl von Bedingungen pro Regel ist 10.
- Die maximale Anzahl von Ereignissen pro Regel ist 25.
- Regeln und manuell sortierte Produkte werden auf die Suchergebnisse angewendet, wenn die standardmäßige Sortierreihenfolge „Sortieren nach: Am relevantesten“ ausgewählt ist. Wenn ein Käufer die Sortierreihenfolge ändert, sind Regeln und manuelle Rankings nicht mehr wirksam.
- Um unvorhersehbare Ergebnisse in paginierten Antworten zu vermeiden, sollte die Anzahl der angehefteten Produkte die angeforderte Seitengröße nicht überschreiten.

## Synonyme

- [!DNL Live Search] kann bis zu 200 [Synonyme](synonyms.md) pro Shop-Ansicht verwalten.

## Kategorie-Merchandising

- Sie können für jede Shop-Ansicht eine Regel pro Kategorie erstellen.
- Die maximale Anzahl von Bedingungen pro Regel ist 10.
- Die maximale Anzahl von Ereignissen pro Regel ist 25.
- Regeln werden angewendet, wenn eine bestimmte Kategorie in der Storefront geöffnet wird und eine Regel für diese Kategorie vorhanden ist. Für Kategorie-Merchandising-Regeln lautet die standardmäßige Sortierreihenfolge „Sortieren nach: Position“. Wenn ein Käufer die Sortierreihenfolge ändert, werden alle ausgeblendeten, angehefteten und vergrabenen Produkte nicht mehr sortiert.

## B2B- und Kategorieberechtigungen

- Produkte werden nicht angezeigt, wenn sie nicht zu einem freigegebenen Standardkatalog hinzugefügt werden.
- So beschränken Sie Kundengruppen mithilfe von [Kategorieberechtigungen](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/categories/category-permissions):
  - Produkte müssen der Stammkategorie zugewiesen werden. (**Hinweis:** Sie können diese Einschränkung entfernen, indem Sie die SaaS-Datenexporterweiterung auf Version 103.4.0+ aktualisieren. Siehe [Verwalten der Datenexporterweiterung](../data-export/manage-extension.md).
  - Die Kundengruppe „Nicht angemeldet“ muss über „Erlauben“-Browserberechtigungen verfügen.
  - Um Produkte auf die Kundengruppe „Nicht angemeldet“ zu beschränken, wechseln Sie zu jeder Kategorie und legen Sie die Berechtigung für jede [Kundengruppe](https://experienceleague.adobe.com/de/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage) fest.
- Vorkonfigurierte Unterstützung für B2B mit dem PLP-Widget auf PWA Studio wird derzeit nicht unterstützt. Sie können [jedoch die API](install.md#pwa-support) verwenden, um diese Funktion zu implementieren.
- Kategoriefacetten in [!DNL Live Search] zeigen möglicherweise Kategorien an, die für eine bestimmte [Kundengruppe](https://experienceleague.adobe.com/de/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage) nicht angezeigt werden können.
- [!DNL Live Search] kann bis zu 1.000 Kundengruppen unterstützen.

## [!DNL Storefront popover]

- [[!DNL popover]](storefront-popover.md) ist nur für Stores verfügbar, die das Design *Luma* verwenden, oder für ein benutzerdefiniertes Design, das auf *Luma* basiert. Breadcrumbs auf der Suchergebnisseite haben keinen *Luma*-Stil.
- Das Design *Leer* wird von [!DNL popover] nicht unterstützt.
- [!DNL popover] wird im Schnellbestellungsformular nicht unterstützt.
- Wunschlisten und Produktvergleiche werden nicht unterstützt.
- Das Währungssymbol für den Peruanischen Sol (PEN) wird nicht unterstützt.

## Fehlerbehebung

Hilfe bei der Fehlerbehebung bei häufigen Problemen in [!DNL Live Search] finden Sie in den folgenden Knowledgebase-Artikeln:

- [[!DNL Live Search] Katalog nicht synchronisiert](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync) - Bietet Lösungen für Fälle, in denen Produktkatalogdaten nicht ordnungsgemäß zwischen Ihrem Adobe Commerce-Store und dem Live Search-Service synchronisiert werden. In diesem Artikel wird beschrieben, wie Sie den Synchronisierungsstatus überprüfen, Synchronisierungsfehler identifizieren und Datensynchronisierungsprobleme beheben.
- [[!DNL Live Search] Dashboard und Suchergebnis-Ranking sind falsch](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect) - Behebt Probleme, bei denen die im Dashboard der Live-Suche angezeigten Suchergebnisse oder Leistungsmetriken nicht wie erwartet angezeigt werden. In diesem Artikel wird erläutert, wie Sie bei Ranking-Diskrepanzen und Inkonsistenzen von Dashboard-Daten helfen können.
- [[!DNL Live Search] Facetten sind nicht alphabetisch sortiert](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted) - Löst das Problem, dass Facettenwerte in unerwarteter Reihenfolge statt alphabetisch angezeigt werden. In diesem Artikel finden Sie Schritte zum Konfigurieren und Korrigieren des Facettensortierverhaltens in Ihrer Storefront.

Wenn Sie zusätzliche Hilfe benötigen, wenden Sie sich an den [Support](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).
