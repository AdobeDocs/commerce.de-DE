---
title: Fehlerbehebung bei [!DNL Live Search]
description: Beheben Sie häufige [!DNL Live Search] Probleme, einschließlich Rangfolgen, doppelter Ergebnisse, Fehler-Codes, Facetten und Synchronisierungszeitpunkt.
role: Admin, Developer
feature: Services, Search
mini-toc-levels: 3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: a2af43c6096e62da6cdaff9b32b51708923cfe1a
workflow-type: tm+mt
source-wordcount: '1974'
ht-degree: 1%
---
# Fehlerbehebung bei [!DNL Live Search]

In diesem Thema werden die Probleme behandelt, auf die Händler am häufigsten mit [!DNL Live Search] stoßen, warum sie auftreten und wie sie gelöst werden können. Verwenden Sie sie bei der Untersuchung eines Relevanzproblems zusammen mit [Best Practices](best-practice.md) und bei der [Konfiguration von Regeln hinzufügen](rules-add.md) für die Merchandising-Konfiguration.

Jedes Problem folgt demselben Muster: dem Symptom, der Ursache und der Lösung.

## Relevanz und Ranking suchen {#relevance}

Diese Probleme treten auf, wenn die -Suche die richtigen Produkte in der falschen Reihenfolge zurückgibt oder lose verwandte Produkte zurückgibt.

### Ein Primärprodukt rangiert unter dem eigenen Zubehör {#primary-below-accessories}

**Problem:** Ein Käufer sucht nach einem bestimmten Produkt, oft nach SKU oder Modellname, aber verwandtes Zubehör oder Varianten mit niedrigerem Wert rangieren darüber.

**Beispiel:** Ein Händler verkauft eine Leuchtleiste mit Flaggschiff-LED unter der Modellnummer `LH2569`. Die Suche in `LH2569` gibt eine Lichtleistenabdeckung und anschließend ein anderes Lichtleistenmodell vor dem `LH2569` selbst zurück.

**Ursache:** Standardmäßig sortiert [!DNL Live Search] nach der schlüsselwortbasierten Textrelevanz und nicht nach der Käuferabsicht. Verschiedene Faktoren verursachen dies häufig zusammen:

- **Feldlängen-Normalisierung:** Kürzere Produktnamen, die typisch für Zubehör sind, können bis zu oder höher als längere beschreibende Namen punkten, auch wenn der längere Name die bessere Übereinstimmung ist.
- **Keyword-Häufigkeit:** Wenn der Suchbegriff häufiger in Zubehörnamen und -beschreibungen vorkommt als beim Primärprodukt, begünstigt die frequenzbasierte Bewertung das Zubehör.
- **Schlanke Verhaltensdaten:** Wenn sich intelligente Rangfolgesignale, wie z. B. *Am häufigsten gekauft* und *Am häufigsten angezeigt*, noch nicht für die primäre SKU gesammelt haben, steht der Textrelevanz nichts entgegen.
- **Kein Attribut, das Primärprodukte von Zubehör unterscheidet:** Ohne Verstärker, Regel oder dediziertes Attribut hat [!DNL Live Search] kein Signal, das eines gegenüber dem anderen bevorzugt.

Die Textrelevanz dominiert oft das Ranking, da die Punktzahl unbegrenzt ist, während der Einfluss auf das Verhalten begrenzt ist. Siehe [Intelligente Ranking-Steigerung](rules-add.md#intelligent-ranking-boost).

**Auflösung:**

1. Führen Sie die Abfrage im Bereich **[!UICONTROL Test your rule]** aus, um zu sehen, wie die Ergebnisse oben rangieren. Siehe [Regeln hinzufügen](rules-add.md).

   <!-- TBD (SME): The previous draft started with "Run the query with debugOptions/explain output enabled to see the score breakdown." Document how merchants enable debugOptions (or link to the developer documentation), then restore this step. -->

1. Reduzierung der Schlüsselwortduplizierung. Achten Sie darauf, dass Zubehörnamen und Beschreibungen die Modellnummer des übergeordneten Produkts nicht unnötig wiederholen.
1. Erstellen Sie eine zielgerichtete [Merchandising-Suchregel](rules-add.md), um die primäre SKU für ihre eigene Abfrage anzuheften oder zu optimieren.
1. Vergewissern Sie sich, dass intelligente Rangfolgen und Ereignisse korrekt konfiguriert sind, damit sich Verhaltenssignale ansammeln können. Siehe [Nutzen von Produktmetadaten](best-practice.md#leverage-product-metadata) und [[!DNL Live Search] Ereignisse](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search).
1. Testen Sie erneut im Bereich **[!UICONTROL Test your rule]** und überwachen Sie **[!UICONTROL Avg. click position]** im Arbeitsbereich [Leistung](performance.md).

### Übereinstimmungen mit Teilwörtern und Wortstammen geben lose verwandte Produkte zurück {#partial-word-stemming}

**Problem:** Bei Suchvorgängen werden Produkte zurückgegeben, die nur einem Teil eines Worts oder einer anderen Wortform entsprechen.

**Beispiele:**

- **Zusammengesetzte Begriffe:** Bei der Suche nach „Eiscreme“ werden Produkte zurückgegeben, die nur „Eis“ oder nur „Sahne“ enthalten, auch wenn es sich nicht um Eiscremeprodukte handelt.
- **Stemmen:** [!DNL Live Search] reduziert Wörter auf ihre Stammform, sodass „Gehen“ und „Gehen“ beide mit „Gehen“ übereinstimmen. Gelegentlich stammt ein Wort aus einem kurzen Fragment, das auch mit einem nicht verwandten Produkt übereinstimmt.

**Ursache:** [!DNL Live Search] unterteilt zusammengesetzte Wörter in Teile und leitet Wörter in ihre Stammform ein, um Teilübereinstimmungen zu unterstützen. Für einige Begriffe werden dadurch nicht verwandte Produkte dargestellt.

**Auflösung:**

1. Bestätigen Sie das Verhalten mit dem genauen Suchbegriff und den betroffenen Produkten.
1. Wenn ein bestimmter Begriff durchgängig fehlschlägt, fügen Sie ein [Synonym](synonyms-add.md) hinzu, das die aufgeteilten und kombinierten Formulare zuordnet, oder passen Sie eine Suchregel an, um die Auswirkungen zu reduzieren.
1. Wenn sich das Problem auf einen Suchbegriff mit hohem Wert auswirkt, eröffnen Sie ein Support-Ticket mit der genauen Abfrage und den aktuellen und erwarteten Ergebnissen. Der Support kann für bestimmte Begriffe eine gezielte Ausnahme bei der Abwehr anwenden.

### Modellname und Variantennummer geben unerwartete Ergebnisse zurück {#model-variations}

**Problem:** Suchvorgänge geben irrelevante Ergebnisse zurück, wenn Käufer Modellnamen oder Kennungen in einem anderen Format als den Katalogdaten eingeben.

**Beispiel:** Ein Käufer sucht nach `1855pro2`, das Produkt wird jedoch als `18-55 Pro II` gespeichert.

**Ursache:** Unterschiede in Leerzeichen, Satzzeichen und römischen Zahlen können verhindern, dass die Abfrage mit der Kennung übereinstimmt, wie sie im Katalog angezeigt wird. Daher gibt die Suche möglicherweise nicht verwandte Produkte zurück oder lässt das gewünschte Produkt aus.

**Auflösung:**

- Fügen Sie [Synonyme](synonyms-add.md) hinzu, die die Formate zuordnen, z. B. `1855pro2` zu `18-55 Pro II`.
- Wenn viele Produkte Varianten benötigen, erstellen Sie ein durchsuchbares Produktattribut, das allgemeine Aliase enthält, z. B. `1855pro2`, `18-55 Pro II` und `18 55 Pro 2`:

  1. Legen Sie **[!UICONTROL Use in Search]** unter **[!UICONTROL Storefront Properties]** für das Attribut auf **[!UICONTROL Yes]** fest.
  1. Fügen Sie den entsprechenden Produkten die Suchbegriffe hinzu, für die Sie eine Übereinstimmung suchen möchten.
  1. Warten Sie auf den nächsten Synchronisierungs- und Indexzyklus.

  Das Produkt wird nun für die zusätzlichen Begriffe angezeigt.

## Genauigkeit der Suchergebnisse {#accuracy}

Diese Probleme treten auf, wenn die Ergebnisse doppelte Produkte enthalten, Produkte auslassen oder sich zwischen Storefront-Oberflächen unterscheiden.

### Dasselbe Produkt erscheint mehrmals {#duplicate-results}

**Symptom:** Dasselbe Produkt wird mehr als einmal in den Ergebnissen angezeigt.

**Ursache:** In den meisten Fällen wurde die SKU eines Produkts geändert, während das Produkt aktiviert war.

**Auflösung:**

1. Setzen Sie die SKU auf den ursprünglichen Wert zurück.
1. Produkt deaktivieren und speichern.
1. Warten Sie, bis das Produkt nicht mehr in den Suchergebnissen angezeigt wird.
1. Aktualisieren Sie die SKU auf den neuen Wert.
1. Aktivieren Sie das Produkt erneut und speichern Sie es.

Um dies zu verhindern, deaktivieren Sie ein Produkt immer, bevor Sie seine SKU ändern. Warten Sie auf die Synchronisierung, aktualisieren Sie es dann und aktivieren Sie es.

### Produkte fehlen auf den Seiten für Suchen, Kategorien oder Auflistungen {#missing-products}

**Problem:** Es werden weniger Produkte angezeigt als erwartet. Bei einer Seitengröße von 12 werden beispielsweise nur 11 Produkte zurückgegeben.

**Ursachen und Lösungen:**

- Nicht übereinstimmende **Nicht vorrätige Konfigurationen:** Wenn **[!UICONTROL Enable Product Listing Widgets]** auf **[!UICONTROL No]** und **[!UICONTROL Display Out of Stock Products]** auf **[!UICONTROL No]** gesetzt ist, gibt die [!DNL Live Search]-API nicht vorrätige Produkte zurück, aber die Storefront entfernt sie, wenn sie die Seite rendert. Vergewissern Sie sich, dass die Änderungen des Lagerstatus synchronisiert wurden, und leeren Sie den Commerce-Seitencache. Die Ergebnisse werden auch bis zu 15 Minuten lang zwischengespeichert. **[!UICONTROL Display Out of Stock Products]** ist in [!DNL Adobe Commerce as a Cloud Service] Admin nicht verfügbar. Siehe [Verwalten von nicht vorrätigen Produkten](manage-out-of-stock-products.md).
- **Eine SKU wurde geändert, ohne das Produkt zuerst zu deaktivieren:** Siehe [Dasselbe Produkt wird mehr als einmal angezeigt](#duplicate-results).

Führen Sie zur Fehlerbehebung eine GraphQL-Abfrage direkt mit dem Katalogindex aus und vergleichen Sie die Ergebnisse mit dem, was auf der Seite „Storefront“ angezeigt wird. Siehe [GraphQL](graphql.md).

### Das Popup und die Ergebnisseite zeigen unterschiedliche Ergebnisse {#popover-mismatch}

**Problem:** Das Popover und die Suchergebnisseite geben unterschiedliche Ergebnisse für dieselbe Abfrage zurück.

**Ursache:** Das Popover und die Ergebnisseite verwenden unterschiedliche Konfigurationen oder Caches. In Hybrid- oder benutzerdefinierten Bereitstellungen können sie auch verschiedene Suchtechnologien verwenden. Siehe [Storefront-Widgets](storefront-widgets.md).

**Lösung:** Bestätigen Sie, dass beide Aufrufe [!DNL Live Search] auf die gleiche Weise erfolgen und keine ältere oder Fallback-Suchimplementierung weiterhin teilweise aktiv ist.

## Fehler bei der Abfrage {#errors}

Diese Fehler werden bei der Abfrage von [!DNL Live Search] zurückgegeben, aus der Storefront oder direkt über die API.

### Fehlercode 1001: Index nicht gefunden {#error-1001}

**Ursache:** Der Produktindex für die Abfrage wurde noch nicht erstellt, oder die Berechtigung oder Synchronisierung wurde nicht abgeschlossen.

**Auflösung:**

1. Bestätigen Sie, dass Ihre Kontoberechtigung aktiv ist.
1. Bestätigen Sie, dass Katalogdaten und Attributmetadaten erfolgreich synchronisiert wurden.
1. Wenn das Problem nach der erwarteten Synchronisierungszeit weiterhin besteht, wenden Sie sich mit der Umgebungs-ID und der genauen Abfrage an den Support. Informationen zu Synchronisierungszeiten finden Sie unter [Indizierung](indexing.md).

### Fehlercode 1002: Fehler bei der Suchausführung {#error-1002}

**Ursache:** Die Attributmetadaten stimmen nicht mit der Facettenkonfiguration für dieses Attribut überein. Der Datentyp oder Filtertyp unterscheidet sich beispielsweise.

**Auflösung:**

1. Wechseln Sie in der Admin zu **[!UICONTROL Marketing]** > _[!UICONTROL SEO & Search]_>**[!UICONTROL Live Search]**>**[!UICONTROL Faceting]**.
1. Vergleichen Sie die Facettenkonfiguration mit den Attributmetadaten für die beteiligten Attribute.
1. Wenn Sie eine Nicht-Übereinstimmung finden, z. B. beim numerischen Typ, beim Mehrfachauswahl- oder Frontend-Eingabetyp oder beim Datentyp, entfernen Sie das -Attribut aus den Facetten, fügen Sie es erneut hinzu und veröffentlichen Sie es.
1. Warten Sie mindestens 15 Minuten, bevor Sie die Abfrage erneut durchführen.
1. Wenn sich das Problem auf bestimmte Shop-Ansichten auswirkt, wiederholen Sie diese Schritte für jede Shop-Ansicht.

### „Client-ID ist ungültig“ oder API-Schlüsselfehler {#api-key-errors}

**Ursache:** Der API-Schlüssel (`x-api-key`) stimmt nicht mit der aufgerufenen Umgebung überein.

**Auflösung:**

- Verwenden Sie für den Produktions-Endpunkt (`catalog-service.adobe.io/graphql`) Ihre **[!UICONTROL Production Public Key]** aus dem Commerce Services Connector.
- Verwenden Sie für den Sandbox-Endpunkt (`catalog-service-sandbox.adobe.io/graphql`) **[!UICONTROL Sandbox Public Key]**.

Vergewissern Sie sich, dass der Schlüssel mit der Umgebung übereinstimmt, und wiederholen Sie dann den Test.

## Facetten und Filterung {#facets}

Diese Probleme beeinflussen, welche Facetten angezeigt werden und wie viele Optionen sie zurückgeben.

### Ein Attribut wird nicht in der Facettenliste angezeigt {#attribute-missing-from-facets}

**Ursache:** Das Attribut ist nicht filterbar oder seine Metadaten wurden nicht synchronisiert.

**Auflösung:**

- Bestätigen Sie, dass das Attribut über die folgenden Storefront-Eigenschaften verfügt. Für Anweisungen,
Siehe [Facette hinzufügen](facets-add.md).
  - **[!UICONTROL Use in Search]**: `Yes`
  - **[!UICONTROL Use in Layered Navigation]**: `Filterable (with results)`
  - **[!UICONTROL Use in Search Results Layered Navigation]**: `Yes`
- Bestätigen Sie, dass die Attributmetadaten erfolgreich mit [!DNL Catalog Service] synchronisiert wurden.

### Eine Facettenabfrage gibt keine Facetten zurück {#no-facets}

**Ursache:** Facetten sind für die Store-Ansicht nicht konfiguriert oder die Attributmetadaten wurden nicht synchronisiert.

**Auflösung:**

- Bestätigen Sie, dass Facetten für die Store-Ansicht konfiguriert sind.
- Bestätigen Sie, dass die Attributmetadaten mit dem Indizierungs-Service synchronisiert wurden.

### Facettenoptionen sind auf 100 begrenzt {#facet-cap}

**Ursache:** Standardmäßig gibt eine Facette bis zu 100 Optionen zurück.

**Lösung:** Um das Limit zu erhöhen, öffnen Sie ein Support-Ticket, das Ihre Kataloggröße und Ihren Anwendungsfall beschreibt. Adobe bewertet die Auswirkungen auf die Leistung, bevor sie für Ihre Umgebung erhöht wird. Siehe [Grenzen und Beschränkungen](boundaries-limits.md#facets).

## Produktarten {#product-types}

Einige Produktarten erfordern eine Mindestversion des Datenexportmoduls.

### Gebündelte und gruppierte Produkte werden nicht korrekt angezeigt {#bundle-grouped}

**Ursache:** Bundle und gruppierte Produkte werden unterstützt, erfordern jedoch `commerce-data-export` Version 101.3.1 oder höher.

**Lösung:** Überprüfen Sie Ihre Modulversion und aktualisieren Sie sie bei Bedarf, bevor Sie weitere Fehlerbehebungen durchführen.

## Konfigurationsänderungen und Synchronisierungszeitpunkt {#sync-timing}

Änderungen am Administrator oder Katalog benötigen einige Zeit, bis sie zu Suchergebnissen führen. Verwenden Sie diesen Abschnitt, wenn eine Änderung nicht wie erwartet angezeigt wird.

### Eine Änderung wird noch nicht in den Suchergebnissen angezeigt {#change-not-reflected}

**Ursache:**

- Suchergebnisse werden für bis zu 15 Minuten zwischengespeichert.
- Änderungen an Produktattribut-Metadaten, z. B. durchsuchbare, sortierbare oder filterbare Einstellungen, und Änderungen an Synonymen erfordern eine Neuindizierung.

Wie lange jede Änderung dauert, erfahren Sie unter [Indizierung](indexing.md).

**Auflösung:** Führen Sie einen der folgenden Schritte aus, um den Cache beim Testen zu umgehen:

- Verwenden Sie im Administrator von [!DNL Live Search] den Bereich **[!UICONTROL Test your rule]**, wenn Sie eine Regel hinzufügen.
- Übergeben Sie den HTTP-Header `Magento-Is-Preview: true`.

## Limits für Merchandising und Synonyme {#limits}

[!DNL Live Search] begrenzt die Anzahl der Regeln, Synonyme und Attribute, die Sie konfigurieren können.

### Sie haben ein Limit für Merchandising, Synonyme oder Attribute erreicht {#limit-reached}

**Ursache:** [!DNL Live Search] erzwingt Standardbeschränkungen, um die Leistung in großem Umfang zu schützen, z. B. 50 Merchandising-Suchregeln und 200 Synonyme pro Shop-Ansicht. Andere Einschränkungen gelten für manuelle Ranking-Ereignisse pro Regel, für sortierbare, filterbare und durchsuchbare Attribute und für Facettenwerte.

**Lösung:** Wenn Ihre Kataloggröße oder Ihr Anwendungsfall eine höhere Begrenzung erfordert, öffnen Sie ein Support-Ticket, das Ihren Katalog und Ihre Konfiguration beschreibt. Adobe bewertet die Zunahme von Fall zu Fall. Siehe [Grenzen und Beschränkungen](boundaries-limits.md).

## Häufig gestellte Fragen {#faq}

+++Kann ich eine intelligente Rangfolgestrategie, z. B. Am häufigsten gekauft, mit einer manuellen Sortieroption kombinieren?

Anzahl Intelligente Rangfolgestrategien können nicht mit regulären Sortieroptionen kombiniert werden.

+++

+++Kann ich für ein Attribut eine manuelle Sortierreihenfolge festlegen, um beispielsweise Top-Marken zuerst und nicht alphabetisch anzuzeigen?

Anzahl Die manuelle Sortierreihenfolge für ein Attribut wird derzeit nicht unterstützt.

+++

+++Kann ich [!DNL Live Search] auf Kategorieseiten deaktivieren und nur für die Suchseite verwenden?

Anzahl [!DNL Live Search] wendet standardmäßig Kategorie-Merchandising an, wo immer es aktiviert ist. Siehe [Kategorie-Merchandising](category-merch.md).

+++

+++Unterstützt [!DNL Live Search] Bestand aus mehreren Quellen?

Ja. [!DNL Live Search] 4.0.0 und höher unterstützen Inventory management (früher als Multi-Source Inventory oder MSI bezeichnet), wenn `commerce-data-export` Version 102.2.0 oder höher ist. Siehe [Versionshinweise](release-notes.md).

+++

+++Verwenden das PLP-Widget und das Popover dieselbe Datenquelle?

Anzahl Das Popover verwendet den Suchdienst direkt. Das PLP-Widget verwendet den Katalog-Storefront-Service, der mehr Daten wie Kategorienamen und Varianteninformationen bereitstellt, jedoch auf Kosten einer etwas höheren Latenz. Siehe [Storefront-Widgets](storefront-widgets.md).

+++

+++Wie lange dauert das intelligente Ranking, um das Verhalten neuer Kunden widerzuspiegeln?

Intelligente Ranking-Signale, z. B. *Am häufigsten gekauft* und *Am häufigsten angezeigt*, hängen von der Käuferaktivität ab, die durch Eventing erfasst und mehrmals täglich verarbeitet wird. Warten Sie mehrere Tage bis Wochen, bis der repräsentative Traffic abgelaufen ist, bevor Sie die Auswirkungen evaluieren.

+++

## Weitere Hilfe {#more-help}

Weitere Informationen zur Fehlerbehebung finden Sie in den folgenden Knowledge Base-Artikeln:

- [[!DNL Live Search] Katalog nicht synchronisiert](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)
- [Das Dashboard [!DNL Live Search] und die Suchergebnis-Rangfolge sind falsch](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect)
- [[!DNL Live Search] Facetten sind nicht alphabetisch sortiert](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted)

Wenn Sie weitere Hilfe benötigen, wenden Sie sich an den [Adobe Commerce-Support](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).
