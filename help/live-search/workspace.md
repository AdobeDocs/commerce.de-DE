---
title: Einrichten der Live-Suche
description: Der Arbeitsbereich [!DNL Live Search] wird zum Konfigurieren, Verwalten und Überwachen der Suchleistung verwendet.
exl-id: 07c32b26-3fa4-4fae-afba-8a10866857c3
TQID: https://experienceleague.adobe.com/RQ6BKo7AknERkwrXylYHNAuD-FDxLvG74nU1YvuVgwE
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: a962370edc2bb3d4632f87098c4dcbd39254e111
workflow-type: tm+mt
source-wordcount: '2400'
ht-degree: 0%
---
# Einrichten der Live-Suche

Im Arbeitsbereich können Sie die Leistung von [!DNL Live Search] konfigurieren, verwalten und überwachen. Das Menü oben bietet Zugriff auf die Werkzeuge in jedem Funktionsbereich. Die verfügbaren Funktionen spiegeln die aktuelle Menüauswahl wider.

![Workspace](assets/workspace.png)

## Datenerfassung

Um sicherzustellen, dass jeder Funktionsbereich im Arbeitsbereich die richtigen Daten enthält, müssen Sie die Datenerfassung basierend auf der ausgewählten Storefront-Implementierung konfigurieren:

1. Luma - Die Datenerfassung ist standardmäßig verfügbar.
1. Headless - Die Datenerfassung muss je nach Storefront-Implementierung manuell konfiguriert werden.

Eine Einführung in die verknüpften Entwicklerressourcen finden Sie im Handbuch [Adobe Commerce Storefront Events Guide](./developer-documentation.md) in der Dokumentation zu Adobe Developer. In diesem Handbuch werden Storefront-Ereignisse, Ereigniserfassung und Konfiguration erläutert.

Weitere Informationen zu den erforderlichen Ereignissen, die Sie für eine Headless-Storefront hinzufügen müssen, finden Sie in der folgenden Dokumentation:

- [Erforderliche Ereignisse](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search) für das Dashboard der Live-Suche.
- [Ereigniskollektor für die Storefront](https://developer.adobe.com/commerce/services/shared-services/storefront-events/reference/event-framework/), der als Voraussetzung hinzugefügt werden muss.
- [Beispiele](https://github.com/adobe/commerce-events/tree/main/examples) der Ereignisstruktur.

### Healthcare-Kunden

Wenn Sie Kunde im Gesundheitswesen sind und die [Data Services HIPAA-Erweiterung](../data-connection/hipaa-readiness.md#installation) installiert haben, die Teil der [Datenverbindung](../data-connection/overview.md) ist, erfasst [!DNL Live Search] keine Storefront-Ereignisdaten mehr. Dies liegt daran, dass Storefront-Ereignisdaten Client-seitig generiert werden. Um weiterhin Storefront-Ereignisdaten zu erfassen und zu senden, aktivieren Sie die Ereigniserfassung für [!DNL Live Search] erneut. Weitere Informationen finden Sie unter [Allgemeine Konfiguration](https://experienceleague.adobe.com/de/docs/commerce-admin/config/general/general#data-services).

## Festlegen des Umfangs

Anfangs ist der [Umfang](https://experienceleague.adobe.com/de/docs/commerce-admin/start/setup/websites-stores-views#scope-settings) aller [!DNL Live Search] Einstellungen auf `Default Store View` festgelegt. Wenn Ihre [!DNL Commerce]-Installation mehrere Store-Ansichten enthält, legen Sie **Bereich** auf die [Store-Ansicht](https://experienceleague.adobe.com/de/docs/commerce-admin/start/setup/websites-stores-views) fest, für die Ihre Facetteneinstellungen gelten.

## Menüoptionen

| Option | Beschreibung |
|--- |--- |
| [Leistung](performance.md) | Das Dashboard ermöglicht insight die Suche nach Produkten. |
| [Facetten](facets.md) | Leistungsstarke Filterung, die mehrere Dimensionen von Attributwerten verwendet, um Suchkriterien zu verfeinern. |
| [Synonyme](synonyms.md) | Erweitern Sie die Reichweite der Suche, um Wörter einzuschließen, die Kunden möglicherweise verwenden, um Produkte zu finden, die sich von denen in Ihrem Katalog unterscheiden. |
| [Merchandising durchsuchen](rules.md) | Gestalten Sie das Sucherlebnis mit logischen Regeln, die den Trigger geplanter Aktionen festlegen. Produkte optimieren, vergraben, anheften oder ausblenden, um Suchergebnisse zu kalibrieren und so Ihre Geschäftsziele zu unterstützen. |
| [Kategorie-Merchandising](category-merch.md) | Wenden Sie Regeln und intelligentes Merchandising auf Kategorieebene an. |
| [GraphQL](graphql.md) | Entwickler, die beim Administrator Ihres Stores angemeldet sind, können Abfragen mit tatsächlichen Katalogdaten erstellen und testen. Weitere Informationen finden Sie in der [!DNL Live Search] Entwicklerdokumentation unter [Übersicht über GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/). |
| [Einstellungen](settings.md) | Verwalten Sie die semantische Suche (standardmäßig für [!DNL Adobe Commerce as a Cloud Service] aktiviert), konfigurieren Sie die Preisfacetten-Gruppierung für die Storefront und legen Sie die Indizierungssprache fest. |

## Festlegen von Attributen als durchsuchbar

Um zielgerichtete Ergebnisse zu erzielen, überprüfen Sie den Satz der [durchsuchbaren](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/product-attributes/product-attributes) (`searchable=true`) Produktattribute. Um Relevanz zu gewährleisten, sollten Attribute nur durchsuchbar sein, wenn sie Inhalte mit einer klaren und knappen Bedeutung enthalten. Vermeiden Sie die Verwendung von Attributen, die weniger präzisen, langen Text enthalten, z. B. `description`. Obwohl diese Funktion standardmäßig aktiviert ist, kann die Genauigkeit der Suchergebnisse dadurch reduziert werden. Wenn eine Person beispielsweise nach „kurzen Hosen“ sucht und es Hemden mit einer Beschreibung gibt, die den Begriff „kurze Ärmel“ enthält, werden die Hemden in den Suchergebnissen angezeigt.

Führen Sie die folgenden Schritte aus, damit Attribute durchsuchbar sein können:

1. Wechseln Sie in der Admin zu **Stores** > *Attribut* > **Produkt**.
1. Select : Das Attribut, das durchsuchbar sein soll, z. B. `color`.
1. Select **Storefront-Eigenschaften** und **Verwendung bei der Suche** auf `yes` setzen.

[!DNL Live Search] berücksichtigt auch die [Gewichtung](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/catalog/search/search-results#weighted-search) eines Produktattributs, wie in Adobe Commerce festgelegt. Attribute mit einer höheren Gewichtung werden in den Suchergebnissen höher angezeigt.

Die folgenden Attribute sind immer durchsuchbar:

- `sku`
- `name`
- `categories`

>[!TIP]
>
>Die Auswahl der Attribute, die durchsuchbar gemacht werden sollen, hat eine erhebliche Auswirkung auf die Suchqualität. Detaillierte Anleitungen zur Auswahl durchsuchbarer Attribute und zur Vermeidung gängiger Konfigurationsprobleme finden Sie unter [Nutzen von Produktmetadaten](best-practice.md#leverage-product-metadata) im _Handbuch zu Best Practices_.

### Attributverhalten in komplexen Produkten

Bei komplexen Produkttypen (konfigurierbare, gebündelte und gruppierte Produkte) indiziert [!DNL Live Search] Attributwerte von übergeordneten und untergeordneten Produkten, sodass ein übergeordnetes Produkt mit mehreren Werten für dasselbe Attribut verknüpft werden kann. Dies ermöglicht eine variantenbasierte Filterung. Beispielsweise wird beim Filtern nach „blau“ ein konfigurierbares Hemd angezeigt, wenn eine Variante blau ist, auch wenn das übergeordnete Produkt keinen Farbsatz hat.

Dieses Verhalten funktioniert gut bei Attributen wie Farbe und Größe, kann jedoch unerwartete Ergebnisse bei Attributen liefern, die das Produkt als Ganzes beschreiben, z. B. `new_arrival`, `product_ranking`, `promotion_label` und benutzerdefinierte Preise.

Angenommen, das konfigurierbare Produkt (SKU-001) hat `new_arrival = true`, während seine untergeordnete Variante SKU-001-01 `new_arrival = false` hat. Wenn Variantenwerte für das übergeordnete Produkt aggregiert werden, wird SKU-001 sowohl mit `new_arrival = true` als auch mit `new_arrival = false` indiziert. Daher kann das übergeordnete Produkt für beide Werte in den Suchergebnissen angezeigt werden, auch wenn jeder Wert für eine andere Variante gilt.

### Mehrschichtige Suche und Erweiterung von Suchtypen

Die mehrschichtige Suche oder Suche innerhalb einer Suche ist ein leistungsstarkes, attributbasiertes Filtersystem, das die herkömmliche Suchfunktion um zusätzliche Suchparameter erweitert. Diese zusätzlichen Suchparameter ermöglichen eine präzisere und flexiblere Produktsuche.

>[!NOTE]
>
>Die mehrschichtige Suche ist in Live Search 4.6.0 verfügbar.

Mit der mehrschichtigen Suche können Sie:

- Ermöglichen Sie es Käufern, innerhalb der Suchergebnisse zu suchen.
- Um die Ergebnisse weiter zu verfeinern, verwenden Sie die Suchindizierung `startsWith` und `contains` in der zweiten Ebene der mehrschichtigen Suche.

Die erweiterten Suchfunktionen werden über den Parameter `filter` in der [`productSearch`-Abfrage](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search) mit bestimmten Operatoren implementiert:

- **Mehrschichtige Suche** - Suche in einem anderen Suchkontext - Mit dieser Funktion können Sie bis zu zwei Suchebenen für Ihre Suchanfragen durchführen. Beispiel:

  - **Layer-1-Suche** - Suchen Sie nach „motor“ auf `product_attribute_1`.
  - **Layer-2-Suche** - Suchen Sie nach „Part Number 123“ auf `product_attribute_2`. In diesem Beispiel wird in den Ergebnissen nach „Motor“ nach „Teilenummer 123“ gesucht.

  Die mehrschichtige Suche ist sowohl für die `startsWith`-Suchindizierung als auch für die `contains`-Suchindizierung in der zweiten Ebene der mehrschichtigen Suche verfügbar, wie unten beschrieben:

- **startetMit Suchindizierung** - Suche mit `startsWith` Indizierung. Diese neue Funktion ermöglicht Folgendes:

  - Suchen nach Produkten, bei denen der Attributwert mit einer angegebenen Zeichenfolge beginnt.
  - Konfigurieren der Suche „endet mit“, damit Käufer nach Produkten suchen können, bei denen der Attributwert mit einer bestimmten Zeichenfolge endet. Um eine Suche „endet mit“ zu aktivieren, muss das Produktattribut in umgekehrter Reihenfolge aufgenommen werden und der API-Aufruf sollte auch eine umgekehrte Zeichenfolge sein. Wenn Sie beispielsweise nach einem Produktnamen suchen möchten, der mit „pants“ endet, müssen Sie dies als „stnap“ senden.

- **enthält Suchindizierung** - Suchattribut mit enthält Indizierung. Diese neue Funktion ermöglicht Folgendes:

  - Suchen nach einer Abfrage innerhalb einer größeren Zeichenfolge. Beispiel: Ein Käufer sucht in der Zeichenfolge „HAPE-123“ nach der Produktnummer „PE-123“.

    >[!NOTE]
    >
    >Dieser Suchtyp unterscheidet sich von der vorhandenen [Phrasensuche](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#phrase), die die automatische Vervollständigung durch Abgleichen der Wortanfänge unterstützt. Wenn ein Produktattributwert beispielsweise „Outdoor Pants“ ist, gibt eine Phrasensuche Ergebnisse für „out pan“ zurück, da „out“ und „pan“ mit den Anfängen der Wörter im Wert übereinstimmen. Es werden keine Ergebnisse für „Arme Ameisen“ zurückgegeben, da diese Zeichenfolgen innerhalb der Wörter auftreten. Eine Suche sucht Text an einer beliebigen Stelle innerhalb eines Wortes, gibt also Ergebnisse für „oder Ameisen“ zurück.

Diese neuen Bedingungen verbessern den Filtermechanismus für Suchanfragen, um Suchergebnisse zu verfeinern. Diese neuen Bedingungen wirken sich nicht auf die Hauptsuchabfrage aus.

#### Implementierung

1. Damit ein Produktattribut durchsuchbar ist, wechseln Sie zum Administrator und legen Sie [ein Produktattribut fest](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/product-attributes/product-attributes-add#step-5-describe-the-storefront-properties).

   Anzeigen der Liste der durchsuchbaren [Attribute](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/product-attributes/attributes-input-types).

1. Geben Sie die Suchfunktion für dieses Attribut an, z. B. **Enthält** (Standard) oder **Beginnt mit**. Es können maximal sechs Attribute angegeben werden, die für **Enthält** und sechs Attribute, die für **Beginnt mit** aktiviert werden sollen. Darüber hinaus ist für die **Enthält**-Indizierung die Zeichenfolgenlänge auf maximal 50 Zeichen begrenzt.

   ![Suchfunktion angeben](./assets/search-filters-admin.png)

1. In der [Entwicklerdokumentation](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#filtering-using-search-capability) finden Sie Beispiele, wie Sie Ihre [!DNL Live Search]-API-Aufrufe mithilfe der neuen Suchfunktionen `contains` und `startsWith` aktualisieren können.

   Sie können diese neuen Bedingungen auf Ihrer Suchergebnisseite implementieren. Sie können beispielsweise einen neuen Abschnitt auf der Seite hinzufügen, in dem der Erstkäufer seine Suchergebnisse weiter verfeinern kann. Sie können Käufern die Auswahl bestimmter Produktattribute ermöglichen, z. B. „Hersteller“, „Teilenummer“ und „Beschreibung“. Von dort aus suchen sie mithilfe der `contains`- oder `startsWith`-Bedingungen innerhalb dieser Attribute.

### Verwendung der mehrschichtigen Suche anstelle von Facetten

Die mehrschichtige Suche und Facetten dienen verschiedenen Zwecken der Produktsuche. Die Auswahl zwischen ihnen hängt von Ihrem spezifischen Anwendungsfall ab:

**Ebenensuche verwenden, wenn:**

- Sie müssen anhand mehrerer Kriterien in den Suchergebnissen suchen.
- Arbeiten mit Teilenummern, SKUs oder technischen Spezifikationen, bei denen Benutzende nur teilweise Informationen kennen.
- Käufer müssen die Ergebnisse Schritt für Schritt anhand verschachtelter Kriterien eingrenzen.
- Sie möchten die Anzahl der API-Aufrufe reduzieren, indem Sie mehrere Suchkriterien in einer einzigen Abfrage kombinieren.
- Sie müssen geschäftsspezifische Suchmuster implementieren, die über die standardmäßige Facettennavigation hinausgehen.

**Facetten verwenden, wenn:**

- Bereitstellung typischer Filter für Kategorien, Preise, Marken und Attribute
- Intuitive Filteroptionen, die Benutzerinnen und Benutzer leicht verstehen und auswählen können
- Verfügbare Optionen basierend auf aktuellen Suchergebnissen anzeigen
- Anzeigen von Filterzählungen und -bereichen, die Benutzern das Verständnis der verfügbaren Optionen erleichtern
- Arbeiten mit allgemeinen Produktmerkmalen wie Farbe, Größe, Material usw.

**Best Practice:** Verwenden Sie die mehrschichtige Suche nach komplexen, technischen Suchen, bei denen Benutzer bestimmte Kriterien haben, und verwenden Sie Facetten für die standardmäßige E-Commerce-Filterung, bei der Benutzer Optionen visuell untersuchen und eingrenzen möchten.

## Facetten und Synonyme

Facetten und Synonyme sind eine weitere Möglichkeit, das Sucherlebnis für Ihre Kundinnen und Kunden zu verbessern.

[Facetten](facets.md) sind Produktattribute, die in [!DNL Live Search] als filterbar definiert sind. Sie können in [!DNL Live Search] jedes filterbare Attribut als Facette festlegen, es gibt jedoch [Beschränkungen](boundaries-limits.md) für die Anzahl der Facetten, nach denen Sie gleichzeitig suchen können.

>[!NOTE]
>
>Ein Produktattribut kann nur gefiltert werden, wenn es die erforderlichen Eigenschaften aufweist: *In der Suche verwenden = Ja*, *In den Suchergebnissen verwenden, geschichtete Navigation=Ja*, und *In geschichteter Navigation verwenden=Filterbar (mit Ergebnissen)*. Wenn diese Eigenschaften fehlen oder nicht korrekt festgelegt sind, ist das Attribut in der Facettenkonfiguration nicht sichtbar. Konfigurationsanweisungen finden Sie unter [Facette hinzufügen](facets-add.md#step-1-add-a-facet).

[Synonyme](synonyms.md) sind Begriffe, die Sie definieren können, um Benutzende zum richtigen Produkt zu führen. Benutzer, die nach Hosen suchen, geben möglicherweise „Hosen“ oder „Hosen“ ein. Sie können Synonyme so einstellen, dass diese Suchbegriffe die Benutzer zu den „Hosen“-Ergebnissen führen.

## Commerce-Konfigurationseinstellungen

Im folgenden Abschnitt werden die unterstützten und nicht unterstützten Commerce-Konfigurationseinstellungen für [!DNL Live Search] beschrieben.

### Unterstützte Konfigurationswerte

>[!IMPORTANT]
>
>Adobe empfiehlt, die Widgets für die Produktliste zu verwenden, die standardmäßig in Live Search 4.0.0 aktiviert sind. Die Widgets sollen die Adapterimplementierung in zukünftigen Versionen ersetzen. Weitere Informationen finden Sie unter [Produktlisten-Widgets aktivieren](install.md#enable-product-listing-widgets).

| Commerce-Konfigurationseinstellung | Beschreibung | Unterstützt von Popover | Unterstützt durch Adapter |
|---|---|---|---|
| Stores > Konfiguration > Katalog > Katalog > Katalogsuche > Alle Produkte pro Seite zulassen | Ist hierfür `Yes` festgelegt, wird die Option `ALL` in das Steuerelement „Pro Seite anzeigen“ einbezogen. | Ja. Max. 100 Produkte | Ja. Max. 100 Produkte |
| Stores > Konfiguration > Katalog > Katalog > Katalogsuche > Minimale Abfragelänge | Die bei einer Katalogsuche zulässige Mindestanzahl von Zeichen. | Ja | Ja |
| Stores > Konfiguration > Katalog > Katalog > Katalogsuche > Produkte pro Seite für zulässige Rasterwerte | Bestimmt die Anzahl der in der Rasteransicht angezeigten Produkte. | Ja | Ja |
| Stores > Konfiguration > Katalog > Katalog > Katalogsuche > Produkte pro Seite im Raster Standardwert | Bestimmt die Anzahl der Produkte, die standardmäßig in der Rasteransicht pro Seite angezeigt werden. | Ja. Max. 100 Produkte | Ja. Max. 100 Produkte |
| Stores > Konfiguration > Katalog > Inventar > Nicht vorrätige Produkte anzeigen | Zeigt nicht vorrätige Produkte an. In der [!DNL Adobe Commerce as a Cloud Service]-Admin nicht verfügbar. Siehe [Verwalten von nicht vorrätigen Produkten](manage-out-of-stock-products.md#api-filter). | Ja | Ja |
| Stores > Konfiguration > Währung > Standardanzeigewährung | Die primäre Währung zur Anzeige von Preisen. | Ja | Ja |
| Filialen > Konfiguration > Allgemein > Währungseinstellungen > Währungsoptionen > Basiswährung | Die primäre Währung, die für alle Online-Zahlungsvorgänge verwendet wird. | Ja | Ja |

Die Preise auf der Widget-Produktlistenseite und im Pop-up werden mithilfe der konfigurierten Währungskurse in die standardmäßige Anzeigewährung umgerechnet.

### Nicht unterstützte Konfigurationswerte

| Commerce-Konfigurationseinstellung | Beschreibung | Notizen |
|---|---|---|
| Stores > Konfiguration > Katalog > Storefront > Listenmodus | Bestimmt das Format der Suchergebnisliste. | Wird korrekt dargestellt, bei einigen Seiteninteraktionen werden jedoch keine Ereignisse gesendet |
| Stores > Konfiguration > Katalog > Katalog > Katalogsuche > Maximale Abfragelänge | Die maximale Anzahl von Zeichen, die bei einer Katalogsuche zulässig ist. | Nicht implementiert; Search Services akzeptiert bis zu 255 Zeichen |
| Konfiguration > Verkauf > Steuer > Preisanzeigeeinstellungen > Produktpreise im Katalog anzeigen | Bestimmt, ob im Katalog veröffentlichte Produktpreise Steuern enthalten oder ausschließen oder zwei Versionen des Preises anzeigen, eine mit und die andere ohne Steuer |  |
| Stores > Konfiguration > Katalog > Storefront > Produktliste Sortieren nach | Bestimmt die Sortierreihenfolge der Suchergebnisliste. | Gilt nicht für das [!DNL Live Search] [Widget „Produktlistenseite“](plp-styling.md) |

## Standard-Attributwerte

Die folgenden Produktattribute haben [Storefront-Eigenschaften](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/product-attributes/product-attributes), die [!DNL Live Search] standardmäßig verwendet und aktiviert.

| Eigenschaft | Storefront-Eigenschaft | Attribut |
|---|---|---|
| sortierbar | Wird zum Sortieren in der Produktliste verwendet | `price` |
| durchsuchbar | In Suche verwenden | `price` <br />`sku`<br />`name` |
| filterableInSearch | Verwendung in der mehrschichtigen Navigation - Filterbar (mit Ergebnissen) | `price`<br />`visibility`<br />`category_name` |

## Standardmäßige Nicht-Systemattribut-Eigenschaften

Die folgende Tabelle zeigt die standardmäßigen suchbaren und filterbaren Eigenschaften von Nicht-Systemattributen, einschließlich derjenigen, die für die Luma-Beispieldaten spezifisch sind. Damit das Attribut sowohl in [!DNL Live Search] als auch im nativen Adobe Commerce durchsuchbar ist, setzen Sie die Attributeigenschaft *In der Suche verwenden* auf `Yes`.

| Attributcode | durchsuchbar | Verwendung in der mehrschichtigen Navigation |
|--- |--- |--- |
| Aktivität | Ja | Filterbar (mit Ergebnissen) |
| attributes_brand | Ja | Nein |
| Marke | Ja | Nein |
| Klima | Ja | Filterbar (mit Ergebnissen) |
| Kragen | Ja | Filterbar (mit Ergebnissen) |
| Farbe | Ja | Filterbar (mit Ergebnissen) |
| Kosten | Ja | Nein |
| eco_collection | Ja | Filterbar (mit Ergebnissen) |
| Geschlecht | Ja | Filterbar (mit Ergebnissen) |
| Hersteller | Ja | Filterbar (mit Ergebnissen) |
| Material | Ja | Filterbar (mit Ergebnissen) |
| Zweck | Ja | Filterbar (mit Ergebnissen) |
| strap_bags | Ja | Filterbar (mit Ergebnissen) |
| style_general | Ja | Filterbar (mit Ergebnissen) |

## Standardattribut-Eigenschaften

Die folgende Tabelle zeigt die standardmäßigen durchsuchbaren und filterbaren Eigenschaften von Systemattributen.

| Attributcode | durchsuchbar | Verwendung in der mehrschichtigen Navigation |
|--- |--- |--- |
| allow_open_amount | Ja | Filterbar (mit Ergebnissen) |
| Beschreibung | Ja | Nein |
| name | Ja | Nein |
| Preis | Ja | Filterbar (mit Ergebnissen) |
| short_description | Ja | Nein |
| SKU | Ja | Nein |
| Status | Ja | Nein |
| TAX_CLASS_ID | Ja | Nein |
| url_key | Ja | Nein |
| Gewichtung | Ja | Nein |
