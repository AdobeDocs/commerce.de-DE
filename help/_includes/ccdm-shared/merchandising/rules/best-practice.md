---
source-git-commit: d437ba8855e08e8bb0303b98bfa329b3416b2ca8
workflow-type: tm+mt
source-wordcount: '1178'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.de-DE/blob/main/help/_includes/ccdm-shared/merchandising/rules/best-practice.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Best Practices für Merchandising-Regeln

Um die Konversion und den Umsatz zu optimieren, implementieren Sie effektive **Suchregeln**, eine starke **Standardsuchregel**, eine **Standardkategorieregel** und zielgerichtete **[Kategorieregeln](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#rule-types)**. Rankings mit Verkaufsdaten, Lagern, Werbeaktionen und [intelligentem Ranking](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#intelligent-ranking) anpassen.

Verwenden Sie [Unterdrückungsregeln für Suchen](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules) nur, wenn übereinstimmende Kundenabfragen null Produkte zurückgeben müssen - nicht, wenn Produkte ein anderes Ranking benötigen.

Es ist von entscheidender Bedeutung, wohl durchdachte Zahlungsausfälle herbeizuführen. Ihre [Standard-Suchregel](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/overview#default-rule) bestimmt, wie Suchergebnisse anfänglich sortiert werden, wenn keine spezifischere Suchregel mehr gilt. Ihre [Standard-Kategorieregel](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/overview#default-category-rule) bietet Rangfolgen und Merchandising für Kategorien ohne eine bestimmte Regel. Überprüfen Sie beide regelmäßig, damit sie mit den Anforderungen und Kampagnen der Kundschaft Schritt halten.

## Tipps zum Optimieren von Suchregeln

- Produkte mit hohen Verkaufsmengen oder kürzlichen Verkaufsaktivitäten heften oder steigern.
- Priorisieren Sie Produkte mit hohen Bewertungen und positiven Bewertungen.
- Stellen Sie sicher, dass Artikel auf Lager höher eingestuft werden.
- Produkte mit höheren Gewinnspannen leicht priorisieren, ohne die Relevanz zu beeinträchtigen.
- Heben Sie Produkte hervor, die zum Verkauf stehen oder Teil von Sonderaktionen sind.
- Legen Sie Suchregeln während der Promotion oder des Verkaufszeitraums automatisch fest, indem Sie den Datumsbereich während des Promotion-Zeitraums verwenden.
- Passen Sie Suchergebnisse mithilfe von [intelligentem Ranking](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#intelligent-ranking), z. B. „Für Sie empfohlen“, „Am häufigsten angezeigt“ usw., auf das individuelle Kundenverhalten an.
- Wenn eine andere intelligente Strategie als **Keine** ausgewählt ist, optimieren Sie **[Intelligente Rangverstärkung](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#intelligent-ranking-boost)** pro Regel und validieren Sie in **Testen Sie Ihre Regel**, bevor Sie sie veröffentlichen.
- Verwenden Sie immer das Bedienfeld „Regel testen“, um eine Vorschau anzuzeigen, wie sich Ihre intelligente Rangfolgestrategie auf die tatsächlichen Suchergebnisse für verschiedene Abfragen auswirkt.

## Tipps für Kategorieregeln

- Beginnen Sie mit einer **Standard-Kategorieregel** für die freigegebene Strategie und erstellen Sie dann kategoriespezifische Regeln nur dann, wenn eine Kategorie anderes Merchandising benötigt. Die spezifische Regel ersetzt den Standard für diese Kategorie und fügt ihn nicht hinzu.
- Verwenden Sie [Kategorieregeln](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#rule-types) für **Kategorieseiten** mit hohem Traffic oder hoher Marge, bei denen die kuratierte Reihenfolge genauso wichtig ist wie die Suche, z. B. saisonale Sammlungen oder vorgestellte Abteilungen.
- Intelligente Rangfolge **1&rbrace; (z. B. Trend, am häufigsten angezeigt) an der Art und Weise ausrichten, wie Käufer diese Kategorie durchsuchen. Kategorieseiten verwenden nicht den Suchabfragetext, wie Suchregeln das tun.** Siehe [Intelligente Rangfolge](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#intelligent-ranking). Verwenden Sie für andere intelligente Methoden als **Keine** den **[Intelligenten Ranking-Boost](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#intelligent-ranking-boost)** und die Kategorievorschau, um die Verhaltensstärke für diese Kategorieregel anzupassen.
- Wenden Sie **Pin**, **Boost** und **Bury** konsistent mit Ihrem Kampagnenplan an. Denken Sie daran, dass manuelle Positionen in der Regel nur dann gelten, wenn der Einkäufer die **Standardsortierung** für den Eintrag verwendet. Siehe [Manuelle Rangfolge](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#manual-ranking).
- Vorschau im Regelfluss **Kategorie** im Editor und Validierung in der Storefront nach der Veröffentlichung, dieselbe Disziplin, die Sie für das Bedienfeld „Regel testen“ bei der Suche verwenden.

## Best Practices für Standardkategorienregeln {#default-category-rule-best-practices}

- Verwenden Sie die **[Standard-Kategorieregel](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#default-category-rule)** für allgemeine Merchandising-Ziele, z. B. das Verstärken beworbener Produkte über Kategorien hinweg, anstatt dieselbe Regel für jede Kategorie zu erstellen.
- Wählen Sie eine Rangfolgestrategie aus, die über verschiedene Kategoriesortimente hinweg sinnvoll ist. Verwenden Sie beispielsweise **Am häufigsten angezeigte** als Grundlinie und dann eine kategoriespezifische Regel für eine saisonale Sammlung, für die eine kuratierte Reihenfolge erforderlich ist.
- Schließen Sie alle erforderlichen Aktionen in jeder kategoriespezifischen Regel ein. Standardaktionen werden nicht vererbt: Wenn die Standardeinstellung ein beworbenes Produkt steigert, eine Kategorie jedoch ihre eigene Regel hat, wird diese Verbesserung dort nicht angewendet, es sei denn, Sie konfigurieren sie auch in der kategoriespezifischen Regel.
- Verwenden Sie keine Root-Kategorieauswahl als Sammelpunkt. Die standardmäßige Kategorieregel erfordert keine Kategorieauswahl und ist nicht vom Export von Adobe Commerce-Stammkategorien abhängig.
- Geben Sie dem Standardwert einen beschreibenden Namen, z. B. `Default category - Most viewed`, um ihn von der Standardsuchregel und kategoriespezifischen Kampagnen zu unterscheiden.
- Überprüfen Sie nach dem Veröffentlichen von Änderungen mehrere Kategorien ohne spezifische Regeln sowie eine Kategorie mit einer eigenen Regel. Vergewissern Sie sich, dass der Standardwert nur dort angewendet wird, wo er beabsichtigt ist, und dass das vorhandene kategoriespezifische Merchandising unverändert ist.

## Best Practices und Anwendungsfälle für die Suchunterdrückung {#search-suppression-best-practices}

Eine Suchunterdrückungsregel blockiert Ergebnisse für Abfragen, die ihren Bedingungen entsprechen, sodass die Storefront eine Suchergebnisseite mit null Produkten anzeigt. Der Regeleditor stellt keine Vorschau für Unterdrückungsregeln bereit. Verwenden Sie die engste Bedingung, die die Einschränkung erfüllt, und befolgen Sie dann [die Regeln zur Suchunterdrückung erstellen und verwalten](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#search-suppression-rules). Nachdem die Regel aktiviert wurde, überprüfen Sie übereinstimmende und nicht übereinstimmende Suchen in der Storefront. Überprüfen Sie die tatsächliche ergebnislose Präsentation der Storefront.

| Anwendungsfall | Empfohlene Konfiguration | Was zu überprüfen ist |
| --- | --- | --- |
| Einhaltung gesetzlicher Vorschriften für die Suche | Ordnen Sie die Regel der betroffenen Katalogansicht zu und stimmen Sie mit den eingeschränkten Suchbegriffen überein. | Bestätigen Sie die Bedingungen mit Ihrem Compliance-Team. Die Suchunterdrückung allein verhindert nicht den Zugriff über Kategoriennavigation, Merchandising-Seiten, Empfehlungen oder direkte Produkt-URLs. |
| Branding-Beschränkungen | Verwenden Sie **Abfrage enthält**, wenn ein eingeschränkter Markenname in längeren Abfragen blockiert werden muss. | Nachdem die Regel aktiv geworden ist, überprüfen Sie nicht verwandte Storefront-Abfragen, die ähnlichen Text enthalten, um die Unterdrückung legitimer Suchen zu vermeiden. |
| Verhindern, dass ein bestimmter Suchbegriff Ergebnisse zurückgibt | Verwenden Sie **Abfrage ist** für eine exakte Phrase, die keine Produkte zurückgeben sollte. | Verwandte Phrasen separat überprüfen. Eine Bedingung mit exakter Übereinstimmung blockiert nicht jede Abfrage, die diese Phrase enthält. |
| Einschränkungen bei Abfragepräfixen oder -suffixen | Verwenden von **Abfrage beginnt mit** oder **Abfrage endet mit**, wenn die Position des eingeschränkten Texts wichtig ist. | Nachdem die Regel aktiviert wurde, überprüfen Sie die Storefront-Abfragen mit dem Text am Anfang, in der Mitte und am Ende, um den beabsichtigten Umfang zu bestätigen. |
| Temporäre Sucheinschränkungen | Legen Sie ein Start- und Enddatum für eine zeitlich begrenzte Einschränkung fest. | Bestätigen Sie den Zeitplan und den aktivierten Status und überprüfen Sie, ob die Regel nach Ablauf der Einschränkung weiterhin benötigt wird. |

- Geben Sie jeder Regel einen beschreibenden Namen und notieren Sie den Grund für die Einschränkung in der Beschreibung.
- Überprüfen Sie Abfragebedingungen vor dem Veröffentlichen von Änderungen. Nachdem die Regel aktiviert wurde, überprüfen Sie Storefront-Abfragen, die blockiert werden sollen, und Abfragen, die weiterhin Produkte zurückgeben sollen. Die Aktualisierung zwischengespeicherter Abfrageergebnisse kann bis zu 15 Minuten dauern.
- Überprüfen Sie den Status „Keine Ergebnisse“ der Storefront und stellen Sie sicher, dass Käufer eine nützliche Möglichkeit haben, weiter zu browsen, z. B. indem sie die Abfrage überarbeiten oder zu einer Kategorie navigieren, wo dies von der Storefront unterstützt wird.
- Verwenden Sie die Abfrageunterdrückung nicht als Ersatz für Ausschlüsse auf Produktebene. Um Produkte über Suchergebnisse, Suchvorschläge und die automatische Vervollständigung hinweg auszuschließen, verwenden Sie manuelle Ausschlüsse oder **Attribut-basierte Merchandising-Ereignisse** mit einer **Ausblenden**-Aktion in der **Standard-Suchregel**.
- Überprüfen Sie die aktiven Unterdrückungsregeln regelmäßig. Deaktivieren Sie nicht mehr benötigte Regeln oder bearbeiten und veröffentlichen Sie sie, wenn sich die Einschränkungen ändern.
