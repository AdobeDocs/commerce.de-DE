---
title: '[!DNL Live Search] Best Practices'
description: Erfahren Sie mehr über die Best Practices zur Implementierung von [!DNL Live Search] in Ihrem Store.
role: Admin, Developer
exl-id: f7700339-fb13-42fe-a249-17cd4ba36e1b
TQID: https://experienceleague.adobe.com/X9zgHooEzDJe-zzmLLXHdVVVFUHVX4be47dOUaJyUXU
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 41eabd906260d2e48fd86f830ae6ca87c6359e22
workflow-type: tm+mt
source-wordcount: '3023'
ht-degree: 0%
---
# Best Practices

Dieser Artikel hilft Merchandisern, ihre Site-Suchfunktion zu verbessern, um ein nahtloses und effizientes Kundenerlebnis zu gewährleisten, das die Konversionsraten maximiert. Wenn Sie die beschriebenen Strategien befolgen, erfahren Sie, wie Sie erweiterte Suchfunktionen implementieren und Ihr Suchwerkzeug kontinuierlich verfeinern, um eine optimale Leistung mit Adobe Commerce [!DNL Live Search] zu erzielen.

Die Relevanz und Effektivität von Suchergebnissen hängt von mehreren Schlüsselfaktoren ab:

- Durch gut strukturierte Produktdaten wird sichergestellt, dass Suchalgorithmen Produkte effektiv Abfragen zuordnen können. Produktdaten von geringer Qualität führen zu weniger relevanten Suchergebnissen. So wirken Sie sich direkt auf den Erfolg Ihrer Merchandising-Strategie aus:
  - Richten Sie die richtigen Attribute als durchsuchbar mit der entsprechenden Gewichtung ein.
  - Stellen Sie sicher, dass die Daten in diesen Attributen relevant sind.
- Ein gut gestaltetes Sucherlebnis schafft Vertrauen bei den Kunden und schafft Vertrauen, dass sie das finden, was sie brauchen.
- Suchregeln sind wichtig, da sie die Sichtbarkeit bestimmter Produkte basierend auf Popularität, Neuankömmlingen, Werbekriterien oder einer anderen Merchandising-Strategie erhöhen können, um Ihre Geschäftsanforderungen zu erfüllen.
- Die Facettennavigation ermöglicht es Kunden, ihre Suche zu verfeinern und schnell relevante Ergebnisse zu erhalten.

Um zu verstehen, wie [!DNL Live Search] **exakte und Beinahe-Übereinstimmungen, Übereinstimmungen mit gleichen Feldern und feldübergreifende Übereinstimmungen** priorisiert und wie diese Faktoren mit Suchgewichten und -regeln interagieren, siehe [Suchen nach Übereinstimmungen und Rangfolgen](search-relevance-matching.md).

Um [!DNL Live Search] zu verwalten, navigieren Sie zu **Marketing** > *SEO und Suche* > **[!DNL Live Search]** in der Admin von Adobe [!DNL Commerce]. 

## Optimieren der Suchfunktion

In diesem Abschnitt erfahren Sie, wie Sie Ihre Suchfunktion optimieren können, indem Sie Funktionen wie automatische Vervollständigung, Synonyme und Facetten verwenden.

### AutoVervollständigen

Die automatische Vervollständigung, auch als automatische Textvervollständigung oder automatische Vervollständigung bezeichnet, ist eine interaktive Suchfunktion, die Käufern bei der Eingabe ihrer Suchbegriffe dynamisch Vorschläge anzeigt. Dies hilft Käufern, Produkte schnell und einfach zu finden, indem es Echtzeitvorschläge basierend auf ihrer Eingabe anbietet.

Das Widget [!DNL Live Search] [[!DNL popover]](storefront-popover.md) ermöglicht Optionen für die automatische Vervollständigung von Suchvorgängen, um beliebte Produkte vorzuschlagen. Mit jedem vom Käufer eingegebenen Zeichen wird das Pop-up mit vorgeschlagenen Produkten und Miniaturbildern der wichtigsten Suchergebnisse aktualisiert.

[!DNL Live Search] beginnt mit der Rückgabe von Ergebnissen, wenn der Benutzer zwei Zeichen eingegeben hat. Bei einer Teilübereinstimmung beträgt die maximale Anzahl von Zeichen pro Wort 20. Die Anzahl der Zeichen in einer Abfrage vom Typ „Suche während der Eingabe“ ist nicht konfigurierbar.

Weitere Informationen zum [Pop-up](storefront-popover.md)-Widget.

### Synonyme und Schreibfehler

Die Live Search verwaltet Rechtschreibfehler standardmäßig. Richten Sie Synonyme ein, um Wörter einzubeziehen, die Käuferinnen und Käufer verwenden, und die sich von den in Ihrem Katalog angegebenen Wörtern unterscheiden. Sie wollen keinen Verkauf verlieren, weil jemand nach einem „Sofa“ sucht, während Ihr Produkt als „Couch“ aufgeführt ist. Sie erfassen eine breite Palette von Suchbegriffen, indem Sie alle möglichen Wörter eingeben, die Kunden verwenden, um Ihre Produkte zu finden. Um die Ergebnisse zu verbessern, [legen Sie Synonyme als eine oder zwei Methoden fest](synonyms-add.md#step-2-define-the-synonym-by-type).

#### Tipps zur Optimierung von Synonymen

- Ordnen Sie nun alle Markenbezeichnungen und Abkürzungen ihren vollständigen Namen zu, z. B. „HP“ für „Hewlett-Packard“ und die gebräuchlichen Produktspitznamen, z. B. &quot;iPhone&quot; für &quot;Apple iPhone&quot;.
- Hierzu gehören branchenspezifischer Jargon und Begriffe, die von Käufern austauschbar verwendet werden, z. B. „Sneaker“ und „Laufschuhe“.
- Aktualisieren Sie die Synonym-Liste regelmäßig auf der Grundlage neuer Suchtrends, Produktzusätze und des Käuferverhaltens.
- Testen Sie die Effektivität von Synonym-Zuordnungen durch die Analyse von Suchergebnissen und Kunden-Feedback. Um die Genauigkeit und Relevanz zu verbessern, verfeinern Sie Zuordnungen.

Weitere Informationen zu Synonymen:

- [Arten von Synonymen](synonyms-type.md)
- [Erstellen von Synonymen](synonyms-add.md)
- [Verwalten von Synonymen](synonyms-manage.md)
- [Sprachunterstützung](settings.md#language)

### Facetten

Die Filter- und Facettenfunktionalität ist eine wichtige Komponente Ihrer [!DNL Commerce]-Site, die darauf ausgelegt ist, das Käufererlebnis zu verbessern, indem sie es Käufern ermöglicht, die Suchergebnisse einzugrenzen und Produkte effizienter zu finden. Diese Funktion hilft Käufern, große Kataloge von Artikeln zu sortieren, indem sie bestimmte Kriterien anwendet, was den Einkaufsprozess schneller, einfacher und befriedigender macht. Durch die Implementierung effektiver, käuferfreundlicher Filter und Facetten können Sie Kunden dabei unterstützen, schnell und effizient genau das zu finden, was sie benötigen, was letztendlich die Zufriedenheit und die Konversionsraten steigert.

Um ein Produktattribut als Facette einzurichten, müssen die folgenden [Eigenschaften festgelegt sein](facets-add.md#step-1-add-a-facet):

- **[!UICONTROL Use in Search]** -  `Yes`
- **[!UICONTROL Use in Layered Navigation]** -  `Filterable (with results)`
- **[!UICONTROL Use in Search Results Layered Navigation]** -  `Yes`

#### Tipps zum Optimieren von Facetten

- Bestimmen Sie die relevantesten Attribute für Ihre Produkte und legen Sie sie als [dynamische Facetten](facets-type.md) fest. 
- Legen Sie Produktattribute fest und sortieren Sie sie, die in Ihrem gesamten Katalog konsistent und für Ihre Produkte äußerst relevant sind, um die Relevanz und Filtermöglichkeiten für Ihre Kunden zu verbessern.
- Stellen Sie sicher, dass Facettenbeschriftungen leicht verständlich sind und auf der gesamten Site konsistent benannt werden. Verwenden Sie beispielsweise „Preisspanne“ anstelle von „Kosten“.
- Vermeiden Sie es, Käufer zu überfordern, indem Sie die Anzahl der Facetten auf die wichtigsten beschränken. Zu viele Optionen können zu Entscheidungsermüdung führen. Standardmäßig ist [!DNL Live Search] auf maximal 100 als Facetten konfigurierte Attribute und 30 Buckets beschränkt, die innerhalb jeder Facette zurückgegeben werden. Geeignete Händler können über den [Adobe-Support](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide){target="_blank"} eine Erhöhung auf maximal 500 Facetten anfordern. Die Genehmigung unterliegt der Eignungs- und Leistungsbewertung. Weitere Informationen zu [Facettenbegrenzungen](boundaries-limits.md#facets).
- Kunden ermöglichen, mehrere Filterkriterien gleichzeitig auszuwählen, um die Ergebnisse zu verfeinern. Beispielsweise können Käuferinnen und Käufer sowohl die Farben „Rot“ als auch „Blau“ auswählen.
- Die Anzahl der verfügbaren Produkte neben jeder Facette anzeigen, um Kundinnen und Kunden einen Eindruck von den Suchergebnissen zu vermitteln, die sie erwarten können.
- Implementieren Sie ausblendbare Facettenabschnitte, um die Schnittstelle sauber und verwaltbar zu halten, insbesondere auf mobilen Geräten.
- Kunden ermöglichen, einzelne Facetten oder alle ausgewählten Filter zurückzusetzen, um eine neue Suche zu starten.

Weitere Informationen zu Facetten:

- [Facettentypen](facets-type.md)
- [Facetten hinzufügen](facets-add.md)
- [Facetten verwalten](facets-manage.md) (Bearbeiten, Facetten anheften, löschen, veröffentlichen)
- [Preisfacettierung](settings.md#price-faceting)

## Relevanz der Suchergebnisse verbessern

In diesem Abschnitt wird beschrieben, wie Sie die Relevanz der Suchergebnisse verbessern können, indem Sie effektive Suchregeln implementieren und Produktmetadaten verwenden, um sicherzustellen, dass genaue und detaillierte Attribute durchsuchbar sind.

### Bilder

Stellen Sie sicher, dass die untergeordneten Produkte der konfigurierbaren Produkte Bilder mit den richtigen Rollen enthalten. Fehlende übergeordnete oder untergeordnete Produkte führen dazu, dass das Suchergebnis keine Bilder enthält.

>[!NOTE]
>
>Bilder in Suchergebnissen unterscheiden sich je nach Suchbegriff. Wenn der Suchbegriff bestimmt, dass ein untergeordnetes Produkt relevanter ist, ersetzen Bilder aus dem untergeordneten Produkt die Bilder aus dem übergeordneten Produkt.

### Suchregeln

Um Ihre Konversionsrate und Ihren Umsatz zu optimieren, müssen Sie effektive Suchregeln implementieren. Produkt-Rankings basierend auf Verkaufsdaten, Lagerbeständen und Werbeaktionen mit [Merchandising durchsuchen](rules.md) anpassen.

Es ist von entscheidender Bedeutung, eine gut durchdachte Standard-Suchregel festzulegen. Ihre [Standardregel](rules.md#default-rule) bestimmt, wie Suchergebnisse anfänglich sortiert und Käufern angezeigt werden, wodurch ihr Gesamterlebnis verbessert und die Wahrscheinlichkeit eines Kaufs erhöht wird. Eine regelmäßige Überwachung und Anpassung dieser Regel stellt sicher, dass sie weiterhin den Bedürfnissen der Kunden und den Geschäftszielen effektiv entspricht.

#### Tipps zum Optimieren von Suchregeln

- Produkte mit hohen Verkaufsmengen oder kürzlichen Verkaufsaktivitäten heften oder steigern.
- Priorisieren Sie Produkte mit hohen Bewertungen und positiven Bewertungen.
- Stellen Sie sicher, dass Artikel auf Lager höher eingestuft werden.
- Produkte mit höheren Gewinnspannen leicht priorisieren, ohne die Relevanz zu beeinträchtigen.
- Heben Sie Produkte hervor, die zum Verkauf stehen oder Teil von Sonderaktionen sind.
- Legen Sie Suchregeln während der Promotion oder des Verkaufszeitraums automatisch fest, indem Sie den Datumsbereich während des Promotion-Zeitraums verwenden.
- Verwenden Sie immer das Bedienfeld „Regel testen“, um eine Vorschau anzuzeigen, wie sich Ihre intelligente Rangfolgestrategie auf die tatsächlichen Suchergebnisse für verschiedene Abfragen auswirkt.
- Wenn Sie intelligentes Ranking aktivieren, optimieren Sie **[Intelligente Rangverstärkung](rules-add.md#intelligent-ranking-boost)** im Regeleditor, um Beliebtheitssignale mit Textrelevanz auszugleichen und die Ergebnisse für Zielabfragen in **Testen Sie Ihre Regel**. Die intelligente Ranking-Steigerung ist für die Strategie **Keine** nicht verfügbar.
- Passen Sie Suchergebnisse mithilfe von [intelligentem Ranking](rules-add.md#intelligent-ranking) wie „Für Sie empfohlen“, „Am häufigsten angezeigt“ usw. auf der Grundlage des individuellen Käuferverhaltens an. Um das Kundenverhalten anzupassen, müssen Sie sicherstellen, dass das Eventing korrekt implementiert ist. Für Luma-Händler ist standardmäßig Eventing verfügbar. Bei Headless- oder benutzerdefinierten Implementierungen müssen Sie je nach Ihren spezifischen Anforderungen [Eventing implementieren](https://developer.adobe.com/commerce/services/shared-services/storefront-events/).

Weitere Informationen zu Suchregeln:

- [Merchandising-Arbeitsbereich](rules-workspace.md#set-the-scope)
- [Anforderungen](rules.md#requirements)
- [Standard-Suchregel](rules.md#default-rule)
- Verwalten von Suchregeln
  - [Erstellen](rules-add.md)
  - [Bearbeiten, Anzeigen, Löschen](rules-manage.md)
- Datenerfassung
  - [[!DNL Live Search] Ereignisse](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search)
  - [Adobe Commerce Event Collector](https://developer.adobe.com/commerce/services/shared-services/storefront-events/reference/event-framework)
  - [GitHub-Commerce-Ereignisse](https://github.com/adobe/commerce-events/tree/main/examples) 

### Verwenden von Produktmetadaten

Stellen Sie sicher, dass [&#x200B; genaue und detaillierte Produktattribute als durchsuchbar eingerichtet sind](workspace.md#set-attributes-as-searchable). Beachten Sie, dass die Attribute „SKU“, „Name“ und „Kategorie“ standardmäßig durchsuchbar sind und nicht von der Suche ausgeschlossen werden können. Verwenden Sie für optimale Ergebnisse keine Leerzeichen in Ihren SKUs.

Die Auswahl der Attribute, die durchsuchbar gemacht werden sollen, hat einen großen Einfluss auf die Suchqualität. Wenn Sie zu viele Attribute durchsuchbar machen, kann dies die Relevanz reduzieren und zu unerwarteten Übereinstimmungen führen, selbst wenn es die Anzahl der zurückgegebenen Ergebnisse erhöht. In diesem Abschnitt wird erläutert, wie Sie durchsuchbare Attribute bewusst auswählen, um ein Gleichgewicht zwischen Abdeckung und Relevanz herzustellen.

**Empfohlene durchsuchbare Attribute:**

- **Produktname** - Mit hoher Absicht, beschreibt das Produkt direkt.
- **Primäre Beschreibung** - Präzise Produktdetails, für die Käufer eine Übereinstimmung erwarten.
- **Marke** - Käufer suchen häufig nach Marken.
- **Modellnummer/-stil** - Spezifische Kennungen mit klarem Zweck.
- **Wichtige Funktionen** - Wichtige Unterscheidungsmerkmale (z. B. „wasserdicht“, „drahtlos„).
- **Material/Stoff** - Für Mode- und Möbelkategorien.

**Vermeiden Sie es, diese Attribute durchsuchbar zu machen:**

- **Lange Beschreibungen oder Spezifikationen** - Zu viel Text erzeugt Rauschen und unerwartete Übereinstimmungen.
- **Kategoriepfade** - Kann aufgrund weit gefasster Taxonomiebegriffe zu irrelevanten Ergebnissen führen.
- **Interne SKU-Codes mit gemischten Zeichen** - Erstellt falsch-positive Ergebnisse bei Teilübereinstimmungen.
- **Administrative Felder** - Interne Notizen oder Lagercodes sind für Einkäufer nicht relevant.
- **HTML-Inhalte oder Formatierungs-Tags** - Technische Inhalte verbessern die Relevanz nicht.

#### Häufige Probleme, die durch falsche durchsuchbare Attribute verursacht werden

Wenn Sie die falschen Attribute durchsuchbar machen, kann dies Kundinnen und Kunden frustrieren und zu Support-Eskalationen führen.

| Beispiel | Szenario | Empfehlung |
|---------|----------|----------------|
| **Nebeneffekte beim Eindämmen und automatischen Vervollständigen** | Ein Händler macht lange Produktbeschreibungen durchsuchbar. Ein Käufer sucht nach „can“ (auf der Suche nach Containern). Aufgrund der Wortstampfung und des teilweisen Abgleichs werden Produkte mit „can“ als Teil größerer Wörter in ihren Beschreibungen angezeigt, wie „American“, „canopy“ oder „canvas“. Produkte, die nicht mit der beabsichtigten Oberfläche des Käufers in Zusammenhang stehen, und sie verlieren das Vertrauen in die Suche. | Reduzieren Sie durchsuchbare Felder auf Attribute mit hoher Absicht wie Produktname und primäre Beschreibung. Validieren Sie Ihre wichtigsten Suchbegriffe, um problematische Übereinstimmungen zu identifizieren. Verwenden Sie Merchandising-Suchregeln oder Umleitungen, um bestimmte bekannte Edge-Fälle zu behandeln. |
| **Die Rangfolge nach Popularität verstärkt eine geräuschvolle Übereinstimmung** | Ein Händler setzt das Ranking auf „Am häufigsten gekauft“ und enthält Kategoriepfade und lange Beschreibungen als durchsuchbare Attribute. Ein Käufer sucht nach „Laptoptasche“. Die breite Übereinstimmung gibt Laptoptaschen, Laptopzubehör, Taschen für andere Zwecke und Laptops selbst zurück. Da Notebooks häufiger gekauft werden als Laptoptaschen, rangieren sie an der Spitze. Der Erstkäufer betrachtet das Ranking als falsch, obwohl das System wie konfiguriert funktioniert. | Entfernen Sie laute durchsuchbare Attribute wie Kategoriepfade. Sobald der Übereinstimmungssatz präziser ist, wenden Sie populärbasierte Rangfolgestrategien an. Überwachen Sie die Suchanalyse, um Abfragen zu identifizieren, bei denen dieses Muster auftritt. |
| **Kategoriepfad erstellt falsch-positive Ergebnisse** | Ein Händler macht den vollständigen Kategoriepfad durchsuchbar (z. B. „Startseite > Küche > Geräte > Kleingeräte„). Ein Käufer sucht nach „Home Office Desk“. Produkte aus der Kategorie „Startseite“ stimmen auch dann überein, wenn es sich um Küchenartikel handelt, da „Startseite“ in ihrem Kategoriepfad vorhanden ist. Küchengeräte, Haushaltsdekor und andere nicht verwandte Produkte erscheinen in den Ergebnissen, verwässern Relevanz. | Kategoriepfade nicht durchsuchbar machen. Stattdessen Facetten verwenden, damit Käufer nach Kategorie filtern können. Wenn die Kategoriefilterung für Ihre Suchstrategie wichtig ist, implementieren Sie sie mit Merchandising-Regeln statt mit durchsuchbaren Attributen. |

#### Durchsuchbare Attribute entsprechend gewichten

Um die Suchrelevanz zu erhöhen, weisen Sie jedem durchsuchbaren Attribut eine Gewichtung zu. Attribute mit einer höheren Gewichtung werden in den Suchergebnissen höher angezeigt. Mehrere Kriterien, z. B. die Suchgewichtung, beeinflussen die Relevanzsortierung. Dies bedeutet, dass manchmal Attribute mit niedrigerer Suchgewichtung immer noch mehr Relevanz haben können als Attribute mit höherer Suchgewichtung. Andere Kriterien können die Anzahl der Übereinstimmungen in einem bestimmten Attribut, die Position des gefundenen Suchbegriffs und die Gesamttextstruktur vor und nach einem Suchbegriff sein.

**Gewichtungsprioritäten:**

- **Höchstes Gewicht (9-10):** Produktname, Marke
- **Medium-Gewichtung (6-8):** Modellnummer, primäre Beschreibung, wichtige Funktionen
- **Geringeres Gewicht (3-5):** Sekundäre Beschreibungen, Materialien, Spezifikationen

Stellen Sie sicher, dass jedes Produkt relevanten Inhalt in jedem durchsuchbaren Attribut hat. Es wird nicht empfohlen, ein Attribut als durchsuchbar festzulegen, wenn es große Mengen an Inhalten enthält, die die Relevanz der Suchergebnisse verringern können.

#### Fehlerbehebung

Wenn Suchergebnisse zufällig oder irrelevant sind, verwenden Sie diese Checkliste, bevor Sie als Produktfehler eskalieren. Spezifische Rangfolgeszenarien, z. B. eine primäre Produkt-Rangfolge unter dem Zubehör, finden Sie unter [Fehlerbehebung [!DNL Live Search]](playbook.md#relevance).

1. **Konfiguration durchsuchbarer Attribute überprüfen:**

   - Listet alle Attribute auf, die derzeit als durchsuchbar festgelegt sind.
   - Identifizieren Sie umfassende oder verrauschte Attribute (lange Beschreibungen, Kategoriepfade, administrative Felder).
   - Entfernen Sie durchsuchbare Status aus Attributen, die nicht den Kundenwunsch darstellen.

1. **Abfrageübereinstimmungen mit Kernattributen validieren:**

   - Testen Sie Ihre häufigsten Suchabfragen.
   - Überprüfen Sie, ob die Ergebnisse in erster Linie mit dem Produktnamen und der Marke übereinstimmen und nicht mit dem tangentialen Text.
   - Überprüfen Sie, ob unerwartete Ergebnisse nur schwache Übereinstimmungen im langfristigen Inhalt aufweisen.

1. **Testen mit und ohne verrauschte Felder:**

   - Entfernen Sie vorübergehend den durchsuchbaren Status aus den Feldern Kategoriepfad und lange Beschreibung.
   - Führen Sie problematische Abfragen erneut aus, um zu sehen, ob sich die Relevanz verbessert.
   - Wenn sich die Ergebnisse verbessern, passen Sie Ihre Konfiguration dauerhaft an.

1. **Merchandising-Regeln für Ausnahmen verwenden:**

   - Erstellen Sie zielgerichtete Suchregeln für bestimmte bekannte Abfragen, die eine besondere Verarbeitung erfordern.
   - Versuchen Sie nicht, Randfälle zu lösen, indem Sie mehr Attribute durchsuchbar machen.
   - Verwenden Sie Umleitungen für die Suche nach Markennamen oder häufige Rechtschreibfehler.

1. **Überwachen und Wiederholen:**

   - Verwenden Sie den Arbeitsbereich [Leistung](performance.md), um Null-Ergebnisraten und Clickthrough-Raten zu verfolgen.
   - Sehen Sie sich die wichtigsten Suchabfragen wöchentlich an, um neue Muster zu identifizieren.
   - Passen Sie durchsuchbare Attribute und Gewichtungen basierend auf Daten an, nicht auf Annahmen.

Weitere Informationen zu Produktattributen für die Suche:

- [Festlegen von Attributen als durchsuchbar](workspace.md#set-attributes-as-searchable)
- [Attributen Gewichtung zuweisen](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/catalog/search/search-results#weighted-search)

## Suchergebnisse überwachen

Um Suchergebnisse mit [!DNL Live Search] zu optimieren, überwachen Sie KPIs, um zu verstehen, wie Käufer mit Ihrer Suchfunktion interagieren. Diese Daten helfen Ihnen, Ihre Suchregeln regelmäßig zu aktualisieren und zu verfeinern.

Sie können diese KPIs im [!DNL Live Search] [Leistungsarbeitsbereich](performance.md) überwachen, in dem Sie die folgenden Metriken finden: 

- **Eindeutige Suchvorgänge** - Die Anzahl unterschiedlicher Suchabfragen, die auf Ihrer [!DNL Commerce]-Site durchgeführt wurden. Das System zählt jede einzelne Suche nur einmal, auch wenn dieselben oder verschiedene Käufer sie mehrmals wiederholen. Diese Metrik hilft Ihnen, die Vielfalt der von Kundinnen und Kunden verwendeten Suchbegriffe zu verstehen, und bietet Einblicke in die Produkte oder Informationen, die Kundinnen und Kunden suchen. Das Tracking einzelner Suchvorgänge ermöglicht Folgendes:

  - Identifizieren Sie beliebte Suchtrends und häufig gesuchte Elemente.
  - Erkennung potenzieller Lücken in Ihrem Produktkatalog oder Inhalt.
  - Optimieren Sie Ihre Suchfunktion, indem Sie [Synonyme](synonyms.md) hinzufügen, Suchregeln erstellen oder aktualisieren.

- **Durchschnittliche Klickposition** - Gibt die durchschnittliche Position von Suchergebnissen an, auf die Käufer nach einer Suchanfrage auf Ihrer Site geklickt haben. Diese Metrik bietet Einblicke in die Relevanz und Effektivität Ihrer Suchergebnisse.

  Eine niedrigere durchschnittliche Klickposition (näher an 1) deutet darauf hin, dass Käufer relevante Ergebnisse schnell finden, was darauf hinweist, dass Ihre Suchstrategie effektiv ist. Dies hilft Ihnen, das Verhalten der Käufer zu verstehen und zu erkennen, wie weit sie bereit sind, zu scrollen, um das gewünschte Produkt zu finden. Wenn die durchschnittliche Klickposition hoch ist, kann dies darauf hindeuten, dass die relevantesten Ergebnisse nicht oben angezeigt werden, was eine Überprüfung und Optimierung Ihrer Suchstrategie erfordert.

- **Clickthrough-Rate (CTR)** - Misst den Prozentsatz der Käufer, die nach dem Ausführen einer Suchanfrage auf ein Suchergebnis klicken. Ein hoher CTR-Wert bedeutet, dass die Suchergebnisse relevant und für Kunden attraktiv sind, da sie auf die Ergebnisse klicken, die sie finden. Die CTR-Überwachung kann dabei helfen, Bereiche zu identifizieren, in denen Verbesserungen erforderlich sind. Eine niedrige CTR weist darauf hin, dass die Suchergebnisse nicht mit der Kundenabsicht übereinstimmen. Daher müssen die Suchregeln verfeinert, die Produktdaten verbessert oder die Ergebnisdarstellung verbessert werden.

- **Konversionsrate** - Zeigt die Effektivität Ihrer Suchfunktion bei der Steigerung des Umsatzes und der Erreichung von Geschäftszielen an. Sie spiegelt die allgemeine Effektivität Ihrer Suchfunktion bei der Erfüllung der Kundenanforderungen und der Erleichterung eines reibungslosen Einkaufserlebnisses wider. Eine hohe Konversionsrate bedeutet, dass Ihre Suchergebnisse hochrelevant und überzeugend sind, sodass die Käufer ihre Käufe abschließen. Wenn die Konversionsrate niedrig ist, weist sie auf Probleme mit der Suchrelevanz, der Produktverfügbarkeit oder dem gesamten Käufer-Journey von der Suche bis zum Kauf hin.

- **Keine Ergebnisse** - Misst den Prozentsatz der Suchanfragen auf Ihrer [!DNL Commerce]-Site, die keine Ergebnisse zurückgeben. Diese Metrik ist wichtig, um zu verstehen, wie oft die Suchvorgänge von Käufern erfolglos sind, und kann Einblicke in potenzielle Lücken in Ihrem Produktkatalog oder Ihrer Sucheinrichtung geben. Eine hohe Ergebnisrate von null kann Käuferinnen und Käufer frustrieren, was zu einem schlechten Einkaufserlebnis und potenziellen Kundenverlust führt. Es kann auf fehlende Produkte oder Kategorien in Ihrem Katalog hinweisen, nach denen Käufer suchen, die Inventar- und Produktlisten-Entscheidungen anleiten.

  Um die Nullergebnisrate zu reduzieren, haben Sie folgende Möglichkeiten:

  - Alternative oder verwandte Suchbegriffe anbieten, z. B. [Synonyme](synonyms.md), wenn keine exakten Übereinstimmungen gefunden werden.
  - Überprüfen Sie regelmäßig Nullergebnisabfragen, um Muster zu identifizieren und notwendige Anpassungen an Ihrem Produktkatalog und Ihren Sucheinstellungen vorzunehmen.

- **Beliebte Ergebnisse** - Verbessern Sie Ihre Suchergebnisse, indem Sie sie an den Voreinstellungen und Verhaltensweisen der Käufer ausrichten.

Sie können diese Metrikdaten verwenden, um Ihre Suchfunktion wie folgt zu optimieren:

- Um beliebte Produkte in Suchergebnissen höher zu bewerten, implementieren Sie Regeln. Produkte, auf die häufig geklickt oder gekauft wird, können bevorzugt oben angezeigt werden. Kuratieren Sie Listen beliebter Produkte für bestimmte Suchabfragen manuell und stellen Sie sicher, dass diese Elemente gut sichtbar angezeigt werden.
- Markieren Sie Produkte, die derzeit im Trend liegen oder in letzter Zeit einen Anstieg der Popularität erlebt haben. Diese Strategie ist bei saisonalen Veranstaltungen, Feiertagen oder Werbezeiten wirksam. Verwenden Sie dazu beim Einrichten einer Suchregel das intelligente Ranking, das Ihrem Anwendungsfall und Ihren Geschäftsanforderungen besser entspricht.
- Markieren Sie beliebte Filter oder Facetten. Wenn Käufer häufig nach bestimmten Marken oder Preisbereichen filtern, heben Sie diese Optionen hervor, indem Sie diese Facetten anheften und entsprechend sortieren.
- Wenn eine Suche keine Ergebnisse liefert, verwenden Sie beliebte Ergebnisdaten, um alternative Produkte oder verwandte Kategorien mit hoher Käuferinteraktion vorzuschlagen.
- Um wichtige Keywords zu identifizieren, analysieren Sie beliebte Suchbegriffe und Produktdaten. Um die Suchrelevanz zu verbessern, optimieren Sie Ihre durchsuchbaren Produktattribute mit diesen Keywords.
- Analysieren Sie Ihre Ergebnisdaten regelmäßig, um sich ändernde Trends, Kundenpräferenzen und -verhalten zu verstehen, die wichtigsten Suchbegriffe zu identifizieren und Probleme zu erkennen. Verwenden Sie diese Feedback-Schleife, um Ihre Suchregeln und Produktangebote kontinuierlich zu verfeinern und zu verbessern.

Um korrekte Daten in Ihrem [!DNL Live Search]-Bericht zu erhalten, müssen Sie sicherstellen, dass das Eventing korrekt implementiert ist. Für Luma-Händler ist standardmäßig Eventing verfügbar. Bei Headless- oder benutzerdefinierten Implementierungen müssen Sie je nach Ihren spezifischen Anforderungen [Eventing implementieren](https://developer.adobe.com/commerce/services/shared-services/storefront-events/).
