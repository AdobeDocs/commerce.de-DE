---
source-git-commit: d437ba8855e08e8bb0303b98bfa329b3416b2ca8
workflow-type: tm+mt
source-wordcount: '1398'
ht-degree: 0%
---
Merchandising-Regeln kombinieren Logik mit Aktionen, um das Aussehen von Produkten in **Suchergebnissen**, in **Standard-Produktlisten** über die **Standard-Suchregel** und auf **Kategorieseiten** zu gestalten. Sie können Produkte erhöhen, vergraben, anheften oder ausblenden und **intelligentes Ranking** anwenden, damit die Angebote Ihre Geschäftsziele widerspiegeln. Verwenden Sie **Unterdrückungsregeln für Suchen**, um zu verhindern, dass übereinstimmende Suchabfragen Ergebnisse zurückgeben.

Jede **Suchregel** besteht aus drei Hauptkomponenten:

- **Bedingungen** - Abfragebasierte Anforderungen, bei denen eine Aktion Trigger macht, wenn die Suche des Käufers übereinstimmt.
- **Ereignisse** - Die Aktionen, die stattfinden, wenn die Bedingungen erfüllt sind (manuelle Rangfolge und verwandte Ereignisse).
- **Details** - Der Name der Regel sowie optionaler Zeitrahmen und Beschreibung.

**Kategorieregeln** verwenden **Kategorieauswahl** anstelle von Suchabfragebedingungen. Intelligente Rangfolgen und manuelle Rangfolgen funktionieren auf die gleiche Weise wie bei der Suche, wobei die Unterschiede in [Regeln erstellen und verwalten](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add) aufgeführt sind.

Sie können mehrere Bedingungen und Aktionen für Suchregeln kombinieren und Regeln planen, damit sie für einen Zeitraum aktiv sind. Suchunterdrückungsregeln verwenden Abfragebedingungen, um Ergebnisse zu blockieren, anstatt Produkte zu reihen. Verwenden Sie eine **Standardsuchregel** für das Standard-Such-Ranking und eine **[Standardkategorie-Regel](#default-category-rule)** für Kategorien ohne eine bestimmte Kategorieregel.

## Unterdrückungsregeln suchen {#search-suppression-rules}

Suchunterdrückungsregeln sind ein Merchandising-Regeltyp, der Ergebnisse für übereinstimmende Kundenabfragen blockiert. Bei diesen Suchen werden keine Produkte in der Storefront zurückgegeben. Nachdem die Regel aktiviert wurde, überprüfen Sie die tatsächliche ergebnislose Darstellung der Storefront.

Verwenden Sie die Suchunterdrückung für regulatorische Sucheinschränkungen, Branding-Einschränkungen oder bestimmte Begriffe, die keine Ergebnisse zurückgeben sollten. Bedingungen unterstützen **Abfrage ist**, **Abfrage enthält**, **Abfrage beginnt mit**, und **Abfrage endet mit**. Konfigurations- und Verwaltungsschritte finden Sie unter [Erstellen und Verwalten von Unterdrückungsregeln für Suchen](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add#search-suppression-rules). Beispiele finden Sie unter [Best Practices](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/best-practice#search-suppression-best-practices).

Die Suchunterdrückung wirkt sich nur auf das Sucherlebnis aus. Die Sichtbarkeit des Produkts wird durch Kategoriennavigation, Merchandising-Seiten, Empfehlungen oder direkte Produkt-URLs nicht geändert. Dies ist kein Ersatz für die katalogweite Produktsichtbarkeit oder Zugriffskontrolle.

### Interaktion mit anderen Merchandising-Funktionen

| Funktion | Interaktion mit Suchunterdrückung |
| --- | --- |
| Suchregeln | Bei einer Abfrage, die von einer aktiven Suchunterdrückungsregel abgeglichen wird, zeigt die Storefront eine Suchergebnisseite mit null Produkten an. Rangfolgeaktionen in einer Suchregel überschreiben die Unterdrückung nicht. Nicht blockierte Abfragen verwenden weiterhin die geltenden Merchandising-Regeln. |
| Kategorieregeln | Die Kategoriennavigation und das Kategorie-Merchandising sind von der Suchunterdrückung nicht betroffen. Ein Produkt kann auch dann in einer Kategorie sichtbar bleiben, wenn eine Suchanfrage dafür blockiert wird. |
| Standard-Suchregel | Die Suchunterdrückung blockiert übereinstimmende Abfragen, während die standardmäßige Suchregel standardmäßige Ranking- und Produktausschlüsse definiert. Das Standard-Ranking stellt die Ergebnisse für eine blockierte Abfrage nicht wieder her. |
| Attributbasierte Merchandising-Ereignisse | Diese Ereignisse wenden Aktionen auf Produkte an, die den Attributbedingungen entsprechen, wie unter [Attribut-Ranking](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add#attribute-ranking) beschrieben. Die Suchunterdrückung blockiert stattdessen die Ergebnisse für eine übereinstimmende Abfrage, unabhängig davon, welche Produkte ansonsten übereinstimmen würden. |

Produkte, die durch die **Standardsuchregel** entweder durch manuelle Ausschlüsse oder durch **Attribut-basierte Merchandising-Ereignisse** mit einer **Ausblenden**-Aktion ausgeschlossen sind, sind auch von **Suchvorschlägen und automatischer Vervollständigung** ausgeschlossen. Dadurch werden Produktausschlüsse über das gesamte Sucherlebnis hinweg konsistent gehalten, und es wird getrennt von der Blockierung einer Abfrage mit einer Suchunterdrückungsregel.

## Kategorieregeln {#category-rules}

**Kategorieregeln** steuern die Produktreihenfolge auf **Kategorieseiten**. Sie wählen eine oder mehrere Kategorien aus und wenden dann intelligentes Ranking (z. B. am häufigsten angezeigt, Trend) und manuelle Aktionen wie Pin, Boost und Bury an. Sie verwenden keine Suchabfragebedingungen. Informationen zu Setup-Schritten, Regeltypen und der Art und Weise, wie die Rangfolge für Kategorie und Suche gilt, finden Sie unter [Regeln erstellen und verwalten](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add).

### Standardkategorienregel {#default-category-rule}

Eine **Standard-Kategorieregel** wendet die Ranking- und Merchandising-Logik auf alle Kategorien an, die keine bestimmte Kategorieregel haben. Sie können eine einzelne Standardkategorienregel definieren, anstatt für jede Kategorie eine separate Regel zu erstellen und zu pflegen. Es wird kein Kategorieselektor angezeigt, und Sie müssen keine Kategorien auswählen oder Suchabfragebedingungen konfigurieren.

Wenn eine Kategorie eine explizite Kategorieregel hat, hat diese Regel Vorrang. Pro Kategorie gilt nur eine Regel: Die Standard-Kategorieregel und eine kategoriespezifische Regel werden nicht gestapelt oder kaskadiert. Bestehende Kategorieregeln behalten ihr Verhalten bei.

Die Standardkategorienregel ist getrennt von der **Standardsuchregel** und erfordert nicht das Auswählen oder Exportieren einer Adobe Commerce-Stammkategorie. Verwenden Sie ihn für eine katalogweite Kategoriestrategie, z. B. die Steigerung der Produktanzahl über Kategorien hinweg, während Sie gleichzeitig kategoriespezifische Regeln für Ausnahmen beibehalten. Anweisungen zum Setup finden Sie unter [Erstellen und Verwalten einer Standardkategorieregel](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add#default-category-rule).

## Anforderungen

Eine einfache **Suchregel** kann eine einzelne Bedingung und ein einzelnes Ereignis enthalten, während eine komplexe Regel bis zu zehn Bedingungen enthalten kann, die bis zu 25 Trigger umfassen. **Kategorieregeln** folgen denselben Ereignisbeschränkungen für die manuelle Rangfolge; sie verwenden keine Abfragebedingungen.

Regeln können Folgendes enthalten:

- Bis zu zehn **Bedingungen** (nur Suchregeln)
- Bis zu 25 **Ereignisse**

Abfragetext kann Folgendes enthalten:

- Alphanumerische Zeichen (Buchstaben und Zahlen)
- Großbuchstaben oder Kleinbuchstaben. Groß-/Kleinschreibung wird ignoriert.

## Logische Operatoren

Die logischen Operatoren `AND` und `OR` verbinden zwei Bedingungen und geben verschiedene Ergebnisse zurück. Alle logischen Operatoren, die in einer Regel mit mehreren Bedingungen verwendet werden, sind identisch. Es ist nicht möglich, `AND` und `OR` in derselben Regel zu verwenden.

### Operatoren abgleichen

Die Übereinstimmungsoperatoren `All` und `Any` bestimmen den logischen Operator, der zum Verbinden mehrerer Bedingungen in der Regel verwendet wird, und können verwendet werden, um den vorhandenen Operator zu ändern.

- `All` - Verwendet den logischen Operator `AND`, um mehrere Bedingungen miteinander zu verbinden. Eine Regel, die den Operator `All` Übereinstimmung verwendet, kann nur eine `Search query is`-Bedingung haben.
- `Any` - Verwendet den logischen Operator `OR`, um mehrere Bedingungen miteinander zu verbinden.

Beim Erstellen einer komplexen Regel kann es hilfreich sein, sie mit Einzügen auszuschreiben, um die Bedingungen, zugehörigen Ereignisse und Produktnamen oder SKUs zu beschreiben, die zum Zurückgeben der gewünschten Ergebnisse erforderlich sind. Erstellen Sie dann die Regel und testen Sie das Ergebnis.

## Standardregel

Sie können eine **Standard-Suchregel** festlegen, die angewendet wird, wenn kein Suchbegriff angegeben wird, oder es kann keine andere Suchregel angewendet werden. Wenn Sie die Standardregel auf „Am häufigsten gekauft“ setzen, wird für Abfragen standardmäßig dieser Rangfolgetyp verwendet, es sei denn, sie werden durch einen spezifischeren Suchbegriff ersetzt. Für die Standardregel kann kein Suchbegriff festgelegt werden.

Verwenden Sie für Kategorieseiten eine **[Standard-Kategorieregel](#default-category-rule)**, um das Fallback-Ranking und die Merchandising-Logik zu definieren. Eine kategoriespezifische Regel hat Vorrang vor diesem Standard für die zugewiesenen Kategorien.

## Rangfolge mit mehreren Regeln

In diesem Abschnitt wird erläutert, wie die Regeln für die Ranking-Suche auf die Abfrage eines Käufers angewendet werden und miteinander interagieren. Das Suchregel-Ranking überschreibt die Suchunterdrückung nicht: Wenn eine aktive Unterdrückungsregel mit einer Abfrage übereinstimmt, gibt die Storefront keine Produkte für diese Suche zurück. Kategorieregeln verwenden eine separate Priorität: Eine explizite Kategorieregel hat Vorrang vor der standardmäßigen Kategorieregel, und die beiden Regeln werden nicht kombiniert. Weitere Informationen zu Regeltypen finden Sie unter [Regeln erstellen und verwalten](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add).

Auf einen Suchbegriff wird immer nur eine Suchregel angewendet.
Wenn mehrere Regeln für einen Suchbegriff gefunden werden, werden alle diese Regeln angewendet. Wenn es zu einer Kollision zwischen zwei Regeln kommt -`rule 1`, die die SKU1 erhöhen, aber `rule 2` dieselbe SKU ausblendet - hat die zuletzt angewendete Regel (`rule 2`) Vorrang.

- Regeln werden nach dem Zeitstempel „Zuletzt geändert“ sortiert. Die zuletzt geänderte Regel wird zuerst und danach die älteren Regeln in der Zeitstempelreihenfolge angewendet.
- Die Bedingung `query is` hat Vorrang vor anderen Bedingungen. Wenn eine neuere Regel eine `query contains`-Bedingung enthält, eine ältere Regel jedoch eine `query is`-Bedingung hat, wird die `query is`-Regel angewendet.

### Storefront-Anfragen

Wenn eine aktive Regel, die eine `query is`-Bedingung enthält, mit der Suchphrase übereinstimmt, wird sie angewendet. Wenn mehrere übereinstimmende Regeln mit einer `query is`-Bedingung vorhanden sind, wird die zuletzt aktualisierte aktive Regel angewendet.
Andernfalls wird die zuletzt aktualisierte aktive Regel angewendet.

### Anfragen in der Vorschau anzeigen

In der Vorschau ausgeführte Anfragen funktionieren etwas anders. Bei der Vorschau werden alle Regeln angewendet, einschließlich der abgelaufenen und geplanten.

- Wenn die Regel, die in der Vorschau angezeigt wird, eine `query is`-Bedingung aufweist, wird sie angewendet.
- Wenn die in der Vorschau angezeigte Regel keine `query is`-Bedingung hat und eine nachfolgende aktive, übereinstimmende Regel mit einer `query is`-Bedingung gefunden wird, wird die `query is`-Regel angewendet.
- Wenn die Regel, die in der Vorschau angezeigt wird, keine `query is`-Bedingung hat und keine andere Regel mit einer `query is`-Bedingung gefunden wird, wird die Regel, die in der Vorschau angezeigt wird, angewendet.
