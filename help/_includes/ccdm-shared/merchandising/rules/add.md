---
source-git-commit: ff83b664230fa36678279aca122f82b2dbbc7f2d
workflow-type: tm+mt
source-wordcount: '5284'
ht-degree: 0%
---
Um eine Regel zu erstellen, müssen Sie die Katalogansicht auswählen, für die die Regel gilt, die Regelbeschreibung und den Regeltyp (Suche, Suchunterdrückung, Standardsuche, Kategorie oder Standardkategorie) konfigurieren, ihre Bedingungen und das Ranking definieren, falls zutreffend, die Ergebnisse testen, ob eine Vorschau verfügbar ist, und die Regel veröffentlichen. Suchunterdrückungsregeln zeigen keine Vorschau an.

## Erstellen einer Regel {#create-a-rule}

1. Gehen Sie im Menü zu _Merchandising_ > **Merchandising-Regeln**.
1. (Optional) Select verwendet die Katalogansicht, für die die Regel gilt, mithilfe der **Katalogansicht**-Dropdown-Liste.
Die von Ihnen erstellte Regel wird auf die ausgewählte Ansicht beschränkt (oder auf alle Katalogansichten, wenn **Alle Ansichten** ausgewählt ist). Siehe [Katalogansicht von Select](workspace.md#select-catalog-view), um zu erfahren, wie der Umfang der Katalogansicht funktioniert.

1. Klicken Sie auf **[!UICONTROL Create rule]**, um den Regeleditor zu starten.

   ![Regel erstellen](/help/assets/ccdm-shared/rules/create-rule.png){zoomable="yes"}

### Regeltypen

Jeder Regeltyp verfügt im Editor über ein Informationssymbol mit einer kurzen Erläuterung. Verwenden Sie den Typ, der dem entspricht, in dem Käufer die Merchandising-Logik sehen:

| Regeltyp | Zweck |
| --- | --- |
| **Standardsuchregel** | Standard-Ranking und Merchandising für die Suche, wenn keine spezifischere Suchregel gilt. Sie können nur eine solche Regel erstellen; sie kann keine Bedingungen enthalten. |
| **Standard-Kategorieregel** | Wendet Standard-Ranking und Merchandising auf alle Kategorien ohne spezifische Kategorieregel an. Sie können eine einzelne Standard-Kategorieregel definieren. Es sind keine Kategorieauswahl- oder Suchabfragebedingungen erforderlich. |
| **Kategorieregel** | Wendet Merchandising und Ranking auf ausgewählte Kategorien an und steuert die Produktbestellung auf diesen Kategorieseiten. hat Vorrang vor der standardmäßigen Kategorieregel, ohne die beiden Regeln zu kombinieren. |
| **Suchregel** | Wendet Merchandising und Ranking an, wenn Käufer eine Suche ausführen, die den Abfragebedingungen der Regel entspricht. |
| **Unterdrückungsregel für Suchen** | Verhindert, dass übereinstimmende Suchanfragen Produkte zurückgeben, sodass die Storefront eine Suchergebnisseite mit null Produkten anzeigt. Die Produktansicht durch Kategoriennavigation, Merchandising-Seiten, Empfehlungen und direkte Produkt-URLs ist nicht betroffen. |

Im Abschnitt **Regel erstellen** definieren Sie den Regelnamen, den Zeitplan, den Regeltyp sowie alle anwendbaren Bedingungen und das Ranking. Suchunterdrückungsregeln blockieren übereinstimmende Abfragen, anstatt Produkte zu reihen.

1. Geben Sie im Feld **[!UICONTROL Name]** einen Namen für die Regel ein. Alle Regelnamen müssen eindeutig sein.
1. Geben Sie im Feld **[!UICONTROL Description]** eine Beschreibung für die Regel ein.
1. Geben Sie im Feld **[!UICONTROL Date range]** das Datum oder den Datumsbereich an, zu dem die Regel aktiv sein soll.
1. Wählen Sie im Abschnitt **[!UICONTROL Rule type & conditions]** den [Regeltyp](#rule-types) aus, den Sie verwenden möchten.

>[!BEGINTABS]

>[!TAB Suchregel]

Eine Suchregel wendet eine Merchandising- und Ranking-Logik an, wenn Käufer eine Suche durchführen, die den definierten Bedingungen entspricht.

Die Bedingungen sind die Voraussetzungen für den Trigger eines Ereignisses. Eine Regel kann bis zu zehn Bedingungen und 25 Ereignisse enthalten. Eine Standardregel darf keine Bedingungen enthalten.

![Regelbedingung für Select](/help/assets/ccdm-shared/rules/rule-set-condition.png){zoomable="yes"}

**Einzelne Bedingung**

1. Wählen Sie unter *Regel erstellen* die zu erfüllende **Bedingung** aus und befolgen Sie die Anweisungen, um die Anweisung abzuschließen.

   - Suchanfrage enthält - Geben Sie die Textzeichenfolge ein, die in der Abfrage des Erstkäufers enthalten sein muss. Die Einstellung Übereinstimmung bestimmt das Ausmaß, in dem die Abfrage des Käufers mit dem Katalog übereinstimmt. Optionen:<br /> Beliebig—Jeder Teil des Abfragetextes des Käufers kann mit der Bedingung übereinstimmen.<br />Alle—Alle Abfragen des Käufers müssen mit der Bedingung übereinstimmen.
   - Suchabfrage ist - Geben Sie eine Textzeichenfolge ein, die genau mit der Abfrage des Erstkäufers übereinstimmt. Zum Beispiel: „Yogahose“. Regeln mit `Search query is` und Übereinstimmung `All` können nur eine Bedingung haben.
   - Suchanfrage beginnt mit - Geben Sie ein Zeichen oder eine Textzeichenfolge ein, das bzw. die am Anfang der Abfrage des Erstkäufers stehen muss.
   - Suchanfrage endet mit - Geben Sie ein Zeichen oder eine Textzeichenfolge ein, die am Ende der Abfrage des Erstkäufers stehen muss.

   Im Bereich *Regel testen* werden die Ergebnisse sofort nach Priorität nummeriert angezeigt. Mit dem Schieberegler *Ergebnisse pro Zeile* oben rechts können Sie die Anzahl der Produkte in jeder Zeile ändern.

1. Um andere Abfragen zu testen, ändern Sie den Abfragetext im Suchfeld *Regel testen* und drücken Sie **Return**.
Zunächst rendert der Testbereich die Abfrage aus dem Suchfeld Bedingungen . Die Abfrage wird jetzt jedoch aus dem Feld Testabfrage gerendert. Im Testbereich wird jeweils nur eine Abfrage gerendert.
1. Wenn Ihnen das Ergebnis gefällt, aktualisieren Sie den Text im Suchfeld *Bedingungen*. Klicken Sie dann auf eine beliebige Stelle auf der Seite, um die Ergebnisse im Testbereich zu aktualisieren.
1. Optional können Sie [Intelligente Rangfolge](#intelligent-ranking), [Manuelle Rangfolge](#manual-ranking) oder [Attributrangfolge](#attribute-ranking) wie in den folgenden Abschnitten beschrieben festlegen. Die gleichen Steuerelemente gelten für Kategorieseiten, wobei alle Unterschiede hervorgehoben werden.

**Mehrere Bedingungen**

1. Um eine Regel mit mehreren Bedingungen zu erstellen, klicken Sie auf **Bedingung hinzufügen**.
Eine Regel kann bis zu zehn Bedingungen enthalten. Der logische Operator, der zwei Bedingungen verknüpft, basiert auf der aktuellen Einstellung für *Übereinstimmung*. Standardmäßig ist *Übereinstimmung* `All` und der logische Operator `AND`.

1. Select erstellt die zweite Bedingung und gibt den erforderlichen Abfragetext ein.

1. Um die Logik der Regel zu ändern, ändern Sie die Einstellung **Übereinstimmung**, um zu bestimmen, wie genau die Suchkriterien des Käufers mit der Abfragebedingung übereinstimmen müssen. Legen Sie **Übereinstimmung** auf einen der folgenden Werte fest:

   - Alle—(Standard) Alle logischen Operatoren in der Regel sind auf `OR` festgelegt, und die Ergebnisse werden im Testbereich angezeigt.
   - Alle - Alle logischen Operatoren in der Regel sind auf `AND` festgelegt, und die Ergebnisse werden im Testbereich angezeigt.

   Der Wert *Übereinstimmung* bestimmt den logischen Operator, der zum Verbinden mehrerer Bedingungen verwendet wird. Durch Ändern der Einstellung *Übereinstimmung* werden alle logischen Operatoren in der Regel geändert. `AND` und `OR` können nicht in derselben Regel kombiniert werden.

   In diesem Beispiel gibt es zwei separate Abfragen, die nach „Yoga“ oder „Hose“ suchen, anstatt nach „Yoga-Hose“ zu suchen. Diese Regel ist weniger spezifisch und wird in der Storefront häufiger ausgelöst als in der anderen Regel.

1. Um eine weitere Bedingung hinzuzufügen, klicken Sie auf **Bedingung hinzufügen** und wiederholen Sie den Vorgang.
1. Optional können Sie [Intelligente Rangfolge](#intelligent-ranking), [Manuelle Rangfolge](#manual-ranking) oder [Attributrangfolge](#attribute-ranking) wie in den folgenden Abschnitten beschrieben festlegen. Die gleichen Steuerelemente gelten für Kategorieseiten, wobei alle Unterschiede hervorgehoben werden.

>[!TAB Unterdrückungsregel für Suchen]

Eine Unterdrückungsregel für die Suche blockiert die Ergebnisse für Abfragen, die ihren Bedingungen entsprechen. Es sind keine Rangfolgen auf Produktebene erforderlich. Übereinstimmende Abfragen geben keine Produkte zurück, und die Storefront zeigt eine Suchergebnisseite mit null Produkten an.

>[!NOTE]
>
>Für Unterdrückungsregeln für Suchen wird keine Vorschau angezeigt. Überprüfen Sie die Abfragebedingungen vor der Veröffentlichung und überprüfen Sie dann übereinstimmende und nicht übereinstimmende Suchvorgänge in der Storefront, nachdem die Regel aktiv wird.

1. Wählen Sie in **[!UICONTROL Rule type & conditions]** **Unterdrückungsregel suchen**.
1. Select erstellt eine Abfragebedingung und gibt den zuzuordnenden Text ein:

   | Bedingung | Wenn die Abfrage blockiert wird | Beispiel |
   | --- | --- | --- |
   | **Abfrage ist** | Die gesamte Abfrage entspricht dem angegebenen Text. | `restricted item` blockiert diese exakte Abfrage. |
   | **Abfrage enthält** | Die Abfrage enthält den angegebenen Text. | `restricted brand` Blöcke `buy restricted brand shoes`. |
   | **Abfrage beginnt mit** | Die Abfrage beginnt mit dem angegebenen Text. | `restricted brand` Blöcke `restricted brand accessories`. |
   | **Abfrage endet mit** | Die Abfrage endet mit dem angegebenen Text. | `restricted item` Blöcke `discount restricted item`. |

1. Die Schritte [Zeitplan und Veröffentlichung abschließen](#schedule-publish-search-suppression).

Informationen zu Umfang und Interaktionen mit anderen Regeln finden Sie unter [Unterdrückungsregeln für Suchen](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules).

>[!TAB Kategorieregel]

Kategorieregeln steuern, wie Produkte auf **Kategorieseiten** bestellt werden. Kombinieren Sie **Kategorieregeln** mit **Intelligenten Rangfolgen** und **manuellen** Aktionen, um die Erkennung zu kuratieren, Promotions auszuführen und Kategorieseiten an Ihrer Strategie auszurichten.

**Select-Kategorien**

Wählen Sie unter **Kategorien** eine oder mehrere Kategorien für die Regel aus. Ausgewählte Kategorien werden unter dem Steuerelement angezeigt, sodass Sie den Umfang bestätigen können. Select-Kategorien auf eine der folgenden Arten:

- **Kategoriestruktur durchsuchen** - Um unmittelbar untergeordnete Kategorien zu laden, erweitern Sie eine Kategorie. Um zu einer tieferen Ebene zu navigieren, erweitern Sie die untergeordnete Kategorie. Die Struktur wird jeweils nur eine Ebene geladen.
- **Nach Kategorienamen suchen** - Geben Sie einen Kategorienamen in das Feld **Kategorien suchen und auswählen** ein. Die Suchergebnisse enthalten übereinstimmende Kategorienamen aus dem gesamten Katalog, einschließlich Kategorien außerhalb der aktuell erweiterten Verzweigung. Die Suche stimmt nicht mit dem Kategoriepfadtext überein.

Wenn mehrere Kategorien ähnliche Namen haben, verwenden Sie den mit jedem Ergebnis angezeigten Kategoriepfad (z. B. `brakes/aurora`), um die richtige Kategorie auszuwählen.

>[!NOTE]
>
>Beim Erweitern einer Kategorie werden nur die untergeordneten Kategorien zum Durchsuchen geladen. Die Kategorie wird nicht ausgewählt und die Regel wird nicht auf die Unterkategorien angewendet. Select eine Kategorie, um sie der Regel hinzuzufügen. Um die Regel auf die Unterkategorien einer Kategorie anzuwenden, verwenden Sie **Auf Unterkategorien anwenden** aus dem Aktionsmenü der Kategorie, wie unten beschrieben.

>[!TIP]
>
>Wenn eine untergeordnete Kategorie nicht sichtbar ist, erweitern Sie die übergeordnete Kategorie, um die nächste Ebene zu laden. Wenn Sie den Kategorienamen kennen, verwenden Sie das Suchfeld, anstatt durch die Baumstruktur zu navigieren. Dieses Verhalten ist für große Kataloge nützlich, da Kategorieebenen bei Bedarf geladen werden.

1. Klicken Sie in der Liste der ausgewählten Kategorien auf die drei Punkte neben einer Kategorie und wählen Sie Folgendes aus:

   - **Löschen** - Entfernt die Kategorie aus der Regel.
   - **Auf Unterkategorien anwenden** - Wendet die Regel auf Unterkategorien an, für die noch keine aktive Merchandising-Regel definiert ist.
   - **Vorschau** - Zeigt an, wie die Kategorieseite in Ihrer Storefront angezeigt wird.

1. Optional können Sie [Intelligente Rangfolge](#intelligent-ranking), [Manuelle Rangfolge](#manual-ranking) oder [Attributrangfolge](#attribute-ranking) wie in den folgenden Abschnitten beschrieben festlegen. Die gleichen Steuerelemente gelten für Suchregeln, wobei alle Unterschiede hervorgehoben werden.

   ![Kategorieaktionsmenü](/help/assets/ccdm-shared/rules/category-action-menu.png){zoomable="yes"}

>[!TAB Standard-Kategorieregel]

Eine Standardkategorienregel bietet eine Ranking- und Merchandising-Logik für alle Kategorien ohne eine bestimmte Kategorienregel. Im Gegensatz zu kategoriespezifischen Regeln wird hier keine Kategorieauswahl angezeigt. Sie müssen keine Stammkategorie auswählen oder die Regel auf Unterkategorien anwenden.

Wählen Sie unter **[!UICONTROL Rule type & conditions]** die Option **Standardkategorieregel** aus und konfigurieren Sie dann die Ranking- und Merchandising-Logik. Befolgen Sie [Erstellen und Verwalten einer Standardkategorieregel](#default-category-rule), um die Regel zu veröffentlichen und zu überprüfen.

Pro Kategorie gilt nur eine Regel. Eine explizite Kategorieregel ersetzt die standardmäßige Kategorieregel für diese Kategorie. Ihre Aktionen werden nicht mit den Aktionen der Standardregel gestapelt.

>[!ENDTABS]

### Erstellen und Verwalten einer standardmäßigen Kategorieregel {#default-category-rule}

Verwenden Sie eine einzelne **Standard-Kategorieregel**, um eine gemeinsame Merchandising-Strategie zu erstellen, ohne eine Regel für jede Kategorie beizubehalten. Die QuickInfo des Regeltyps lautet: „Wendet eine globale Standard-Ranking- und Merchandising-Logik auf alle Kategorien an, wenn keine spezifischere Kategorieregel zugeordnet wird.“

1. Öffnen Sie **Merchandising** > **Merchandising-Regeln**.
1. Select **Alle Ansichten** oder die spezifische **Katalogansicht**, für die die Regel gelten soll.
1. Klicken Sie auf **[!UICONTROL Create rule]**.
1. Geben Sie einen eindeutigen **Namen** und eine **Beschreibung** ein, die die Regel als Kategoriestandard identifiziert.
1. Wählen Sie unter **[!UICONTROL Rule type & conditions]** **Standardkategorieregel** aus.

   Es wird keine Kategorieauswahl angezeigt. Die Regel deckt automatisch Kategorien ohne eine bestimmte Kategorieregel ab. Es ist keine Auswahl oder ein Export der Stammkategorie erforderlich.

1. Konfigurieren Sie die Ranking- und Merchandising-Logik, z. B. eine [intelligente Rangfolgestrategie](#intelligent-ranking) oder [manuelle Rangfolgeaktionen](#manual-ranking), um Produkte kategorieübergreifend zu optimieren.
1. Legen Sie den **Datumsbereich** fest, überprüfen Sie die Konfiguration und klicken Sie auf **Speichern und veröffentlichen**.
1. Nachdem die Regel aktiv geworden ist, überprüfen Sie eine Kategorie ohne explizite Regel und eine Kategorie mit einer eigenen Regel in der Storefront. Die erste verwendet die Standardkategorie-Regel, die zweite nur ihre kategoriespezifische Regel. Warten Sie bis zu 15 Minuten, bis die zwischengespeicherten Ergebnisse aktualisiert wurden.

Verwenden Sie beispielsweise die Standardkategorieregel, um Produkte nach **Am häufigsten angezeigten** zu ordnen, während eine saisonale Kategorie ihre eigene Regel verwendet, um Kampagnenprodukte zu bewerben. Die saisonale Kategorie erhält nicht auch die Ranking- oder Merchandising-Aktionen der Standardregel.

Um die Standardkategorie-Regel zu aktualisieren, suchen Sie sie im Arbeitsbereich und wählen Sie **Mehr** (…) > **Bearbeiten**. Rangfolge, Merchandising-Aktionen oder Details ändern und auf **Speichern und veröffentlichen** klicken. Bearbeiten Sie den vorhandenen Standard, anstatt einen weiteren zu erstellen. Vorhandene kategoriespezifische Regeln und ihr Verhalten sind davon nicht betroffen.

### Erstellen und Verwalten von Unterdrückungsregeln für Suchen {#search-suppression-rules}

Verwenden Sie diesen Workflow, um Suchbegriffe zu blockieren, ohne die Sichtbarkeit des Produkts an anderer Stelle in der Storefront zu ändern.

1. Öffnen Sie **Merchandising** > **Merchandising-Regeln**.
1. Select **Alle Ansichten** oder die spezifische **Katalogansicht**, für die die Einschränkung erforderlich ist.
1. Klicken Sie auf **[!UICONTROL Create rule]**.
1. Geben Sie einen eindeutigen **Namen** und eine **Beschreibung** ein, die die Einschränkung erklärt.
1. Wählen Sie unter **[!UICONTROL Rule type & conditions]** **Unterdrückungsregel für die Suche** aus.
1. **Abfrage konfigurieren ist**, **Abfrage enthält**, **Abfrage beginnt mit**, oder **Abfrage endet mit**, wie oben auf der Registerkarte **Suchunterdrückungsregel** beschrieben.
1. Die Schritte [Zeitplan und Veröffentlichung abschließen](#schedule-publish-search-suppression).

#### Planen und Veröffentlichen einer Suchunterdrückungsregel {#schedule-publish-search-suppression}

1. Legen Sie in **[!UICONTROL Date range]** das Startdatum und ggf. das Enddatum für die Einschränkung fest. Verwenden Sie ein künftiges Startdatum, um die Regel zu planen.
1. Überprüfen Sie die Abfragebedingungen.
1. Klicken Sie auf **Speichern und veröffentlichen**.
1. Suchen Sie die Regel im Arbeitsbereich *Merchandising-Regeln* und bestätigen Sie ihren Status und ihre Daten. Eine geplante Regel wird während ihres konfigurierten Datumsbereichs wirksam, wenn sie aktiviert ist.
1. Nachdem die Regel aktiviert wurde, bestätigen Sie, dass eine übereinstimmende Storefront-Suche eine Suchergebnisseite mit null Produkten anzeigt. Die Aktualisierung zwischengespeicherter Abfrageergebnisse kann bis zu 15 Minuten dauern.

#### Bearbeiten einer Suchunterdrückungsregel

1. Suchen Sie im Arbeitsbereich *Merchandising-Regeln* die Regel und öffnen Sie **Mehr** (…) > **Bearbeiten**.
1. Aktualisieren Sie je nach Bedarf die Abfragebedingungen, den Namen, die Beschreibung oder den Datumsbereich.
1. Überprüfen Sie die aktualisierten Abfragebedingungen.
1. Klicken Sie auf **Speichern und veröffentlichen**, um die Änderungen zu veröffentlichen.
1. Nachdem die aktualisierte Regel aktiviert wurde, überprüfen Sie übereinstimmende und nicht übereinstimmende Suchen in der Storefront. Die Aktualisierung zwischengespeicherter Abfrageergebnisse kann bis zu 15 Minuten dauern.

Der Umfang der Katalogansicht kann nach der Erstellung nicht mehr geändert werden. Um die Einschränkung auf einen anderen Bereich anzuwenden, erstellen Sie eine Regel in dieser Katalogansicht.

#### Aktivieren oder Deaktivieren einer Suchunterdrückungsregel

1. Suchen Sie im Arbeitsbereich *Merchandising-Regeln* die Regel und öffnen Sie die **Weitere** (…) Menü.
1. Select **Regel deaktivieren**, um die Sucheinschränkung zu stoppen, oder **Regel aktivieren**, um sie entsprechend den konfigurierten Daten anzuwenden.
1. Bestätigen Sie den Status der Regel im Arbeitsbereich.

Durch Deaktivieren einer Regel wird ihre Konfiguration beibehalten. Um die Bedingungen oder den Zeitplan zu ändern, bearbeiten und veröffentlichen Sie die Regel. Detaillierte Informationen finden Sie unter [Merchandising-Regeln - Workspace](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/workspace).

### Intelligente Rangfolge {#intelligent-ranking}

Intelligente Rangfolgen bestellen Produkte mithilfe von **Verhaltenssignalen** und gegebenenfalls KI. Dies gilt für **Suchregeln**, **Standardsuchregeln**, **Kategorieregeln** und die **Standardkategorieregel** (Kategorieseiten). Für Käufer **Suchvorgänge** gewichtet das Ranking auch die **Textrelevanz** für die Abfrage. **Kategorieseiten** verwenden Abfragetext nicht auf die gleiche Weise. Der Editor konzentriert sich auf Verhaltensstrategien.

Store-Inhaber können Strategien wie die folgenden festlegen. Exakte Beschriftungen und Zeitfenster stimmen mit dem Regeleditor überein und unterscheiden sich geringfügig je nach Regeltyp.

![Intelligente Rankings](/help/assets/ccdm-shared/rules/rule-intelligent-ranking.png){zoomable="yes"}

- **Am häufigsten gekauft** / **Am häufigsten gekauft** - Sortiert nach der Kaufhäufigkeit pro SKU in einem aktuellen Fenster (z. B. in den letzten 7 Tagen für Suchkontexte).
- **Am häufigsten zum Warenkorb hinzugefügt** - Sortiert in einem aktuellen Fenster nach der Gesamtaktivität von Hinzufügungen zum Warenkorb (z. B. in den letzten 7 Tagen für Suchkontexte).
- **Am häufigsten angezeigt** - Sortiert die Ansichten nach SKU in einem aktuellen Fenster (z. B. in den letzten 7 Tagen für Suchkontexte).
- **Empfohlen für Sie** - Verwendet das Signal `viewed-viewed`: Käufer, die diese SKU angesehen haben, haben auch andere SKUs angesehen; unterstützt, sofern verfügbar, die personalisierte Sortierung auf Kategorieseiten.
- **Trends** - Betont die Popularität der letzten Zeit (für Suchen, Seitenansichten über die letzten 72 Stunden für Hintergrundereignisse und 24 Stunden für Vordergrundereignisse).
- **Keine**: Für Such- und Standardauflistungen werden die Produkte nach **Relevanz** sortiert. Für **Kategorieregeln** wird die Standard-Merchandising-Reihenfolge für die Kategorie verwendet, wenn keine andere intelligente Strategie ausgewählt wird.

Select - Die Strategie für Ihre Regel. Der Fensterbereich **[!UICONTROL Test your rule]** zeigt die erwarteten Ergebnisse für suchorientierte Regeln an. **Kategorieregeln** verwenden die Kategorievorschau.

#### Verhaltenssignale für konfigurierbare Produkte und Varianten {#behavioral-signals-variants}

Intelligent Ranking sammelt Verhaltenssignale für das spezifische Produkt, mit dem ein Käufer interagiert. Für ein konfigurierbares Produkt bedeutet dies, dass Signale auf der Ebene **Variante** (einfaches Produkt) aufgezeichnet werden, nicht auf der Ebene des konfigurierbaren übergeordneten Elements.

Beim Ranking eines konfigurierbaren Produkts aggregiert Intelligent Ranking die Verhaltenssignale, die von allen Varianten erfasst werden, und aggregiert sie zum konfigurierbaren übergeordneten Element. Der Ranking-Score eines konfigurierbaren Produkts spiegelt die kombinierten Signale jeder Variante wider.

Diese Aggregation erfolgt innerhalb des Bereichs der durchsuchten Kategorie. Eine Variante trägt ihre Verhaltenssignale nur zum Ranking-Score des konfigurierbaren übergeordneten Elements für Kategorien bei, denen diese **Variante** zugewiesen ist. Wenn eine Variante in einer Kategorie fehlt, werden ihre Signale nicht auf den Rang des übergeordneten Elements in dieser Kategorie angerechnet, auch wenn das konfigurierbare übergeordnete Element selbst dort zugewiesen ist.

**Best Practice:** Prüfen Sie Kategoriezuweisungen für alle Produktvarianten. Vergewissern Sie sich, dass jede Variante jeder Kategorie zugewiesen ist, in der sie das Ranking beeinflusst.

**Beispiel:**

Ein Merchandiser organisiert einen Katalog in größenspezifische Unterkategorien, z. B. **200g** und **500g**. Ein konfigurierbares Produkt hat zwei Varianten, eine für jede Größe. Wenn der Kategorie 200 g nur die Variante 200 g zugewiesen ist, tragen Käufe und Ansichten der Variante 500 g nicht zum Ranking-Wert des konfigurierbaren Produkts auf dieser Seite bei. Dieses Verhalten ist auch dann wahr, wenn sich die 500g-Variante anderswo gut verkauft. Das konfigurierbare Produkt kann dann auf der Kategorieseite 200g einen niedrigeren Rang als erwartet erreichen oder mit der tatsächlichen Verkaufsleistung nicht übereinstimmen. Durch die Zuweisung beider Varianten zu ihren jeweiligen Kategorien wird die Nichtübereinstimmung behoben.

#### Intelligente Ranking-Optimierung {#intelligent-ranking-boost}

Für **Empfohlen für Sie**, **Am häufigsten angezeigt**, **Am häufigsten gekauft**, **Am häufigsten zum Warenkorb hinzugefügt** und **Trend**, zeigt der Editor **[!UICONTROL Intelligent Ranking Boost]** (den Verstärkungsfaktor) an. Er wird nicht verwendet, wenn Sie **Keine** auswählen.

Verwenden Sie diese Steuerung, um abzuwägen, wie **Verhaltenssignale** die Sortierung relativ zur **Textrelevanz** bei der Suche und relativ zu anderen Rangfolgesignalen auf **Kategorieseiten** und **Standardlisten** beeinflussen. Der Boost ist für **Suchregeln**, die **Regel für alle Produkte** und **Kategorieregeln** verfügbar. Jede Regel speichert ihren eigenen Wert.

| Verhalten | Detail |
| --- | --- |
| Standard | `50`. |
| Bereich | Von `1` (sanfterer Verhaltenseinfluss) bis `1000` (stärkerer Einfluss). |
| Umfang | Gilt nur für Abfragen oder Listeneinträge, die das Ziel der Regel sind. Andere Regeln behalten ihre eigenen Verstärkungswerte bei. |
| Vorschau | Die Regelvorschau verwendet denselben Verstärkungsfaktor wie Live-Ergebnisse für diese Regel. |
| Indizierung | Wird zur **Abfragezeit** angewendet. Sie benötigen keinen Katalog, der neu synchronisiert oder vollständig neu indiziert werden muss, nur weil Sie diese Einstellung geändert haben. |

**Wann die Erhöhung erhöht oder verringert werden soll**

- **Erhöhen** Sie den Schub, wenn Strategien wie **Am häufigsten angezeigte** SKUs mit hoher Interaktion aggressiver für mehrdeutige oder umfassende Abfragen aufzeigen sollten, ohne jeden Steckplatz manuell anzuheften.
- **Verringern Sie** den Boost, wenn Sie die Qualität der Textübereinstimmung verbessern möchten, um die Liste strenger zu gestalten und Verhaltensdaten so zu gestalten, dass die Nudge-Reihenfolge nur geringfügig verbessert wird.

**Wann sollte stattdessen die manuelle Rangfolge verwendet werden**

Verwenden Sie **Pin**, **Boost** oder **Bury**, um Produkte unabhängig von katalogweiten Signalen an exakten Positionen zu platzieren oder die Sichtbarkeit zu gewährleisten. **[!UICONTROL Intelligent Ranking Boost]** stimmt eine **globale** Verhaltensgewichtung für diese Regel ab, ersetzt jedoch nicht die Steuerung auf SKU-Ebene.

>[!NOTE]
>
> Ein hoher **[!UICONTROL Intelligent Ranking Boost]** kann einen **manuellen Verstärker** für dasselbe Produkt überwiegen. Wenn eine geboosterte SKU einen niedrigeren Rang als erwartet in der Regelvorschau oder in der Storefront erreicht, senken Sie **[!UICONTROL Intelligent Ranking Boost]** oder **pinnen** Sie das Produkt an eine bestimmte Position. Jede Änderung verschiebt das manuell sortierte Produkt höher in der Liste.

#### Funktionsweise der intelligenten Rangfolgenbewertung (Suche)

Für **Suchergebnisse** (und die Testabfrage im Regeleditor) bestimmt das intelligente Ranking die endgültige Produktreihenfolge, indem zwei Schlüsselfaktoren kombiniert werden: **Textrelevanz** und **Verhaltenssignale**. Wenn Sie verstehen, wie diese Faktoren interagieren, können Sie realistische Erwartungen an Ihre Suchergebnisse stellen.

**Bewertungskomponenten:**

- **Textrelevanz**: Der dominante Faktor bei der Bewertung. Dadurch wird gemessen, wie gut der Name, die Beschreibung und die Attribute eines Produkts mit der Suchanfrage übereinstimmen. Der Textrelevanzwert ist unbegrenzt (hat keine bestimmte Obergrenze), und Faktoren wie diese beeinflussen ihn:

  - Häufigkeit des Auftretens von übereinstimmenden Wörtern.
  - Länge (in Worten) der Produktnamen/-beschreibungen.

- **Verhaltenssignale**: Ein begrenzter Anstieg, der zusätzlich zum Textrelevanzwert angewendet wird. Wenn Sie eine intelligente Rangfolgestrategie wie „Am häufigsten angezeigt“ oder „Am häufigsten gekauft“ auswählen, erhalten Produkte mit höheren Verhaltenssignalen eine höhere relative Gewichtung. Die Stärke dieser Gewichtung wird durch **[!UICONTROL Intelligent Ranking Boost]** gesteuert (siehe [Intelligente Rangverstärkung](#intelligent-ranking-boost)). Die Steigerung bleibt begrenzt, aber Sie können erhöhen, wie viel sie die Reihenfolge verschiebt.

**Warum das am häufigsten angezeigte Produkt nicht zuerst angezeigt wird:**

Die textliche Relevanz dominiert oft das Ranking, da die Punktzahl unbegrenzt ist, während das Boost-Modell den Einfluss auf das Verhalten begrenzt. Produkte mit sehr starken Textübereinstimmungen können SKUs mit höherer Interaktion immer noch übertreffen, es sei denn, Sie erhöhen **[!UICONTROL Intelligent Ranking Boost]** für diese Regel. Selbst bei höheren Verstärkungswerten kann eine extreme Textrelevanzlücke die Liste nicht vollständig umkehren. Die Qualität der Textübereinstimmung bleibt ein Hauptgrund. Bestätigen Sie immer in **[!UICONTROL Test your rule]** die Abfragen, die Sie interessieren.

**Beispiel:**

Ein Händler verwendet die intelligente Rangfolgestrategie „Am häufigsten angezeigt“ und sucht nach **Kerze**. Sie erwarten, dass die Produkt-SKU YAN-K-E-512 an der Spitze der Ergebnisse angezeigt wird, da sie die höchste Ansichtsanzahl aufweist. Andere Produkte sind jedoch höher:

- **Texas Candle** (1. Position): Hat einen kürzeren, saubereren Produktnamen, der einen hohen Textrelevanzwert erzeugt. Auch wenn es weniger Ansichten als **YAN-K-E-512** hat, überwiegt seine überlegene Textübereinstimmung den Verhaltensschub.

- **YAN-K-E-512** (untere Position): Obwohl der Name den höchsten Ansichts-Perzentil in den Verhaltensdaten mit dem Status „Am häufigsten angezeigt“ hat, erzeugt sein komplexer, auf SKU basierender Name einen niedrigeren Textrelevanzwert. Standardmäßig **[!UICONTROL Intelligent Ranking Boost]** (`50`) reicht der Verhaltenseinfluss möglicherweise nicht aus, um diese Textlücke zu schließen. Durch eine Erhöhung der Steigerung kann **YAN-K-E-512** bei Produkten, die bereits mit der Abfrage übereinstimmen, höher verschoben werden. **YAN-K-E-512** muss auch mit der Abfrage übereinstimmen: Mindestens ein durchsuchbares Attribut für diese SKU muss **candle** enthalten, da es sonst nicht in den Ergebnissen angezeigt wird und die Steigerung nicht angewendet werden kann.

**Beispiel (weite Abfrage):**

Bei einer Abfrage wie **Holz** können mehrere Produkte eine ähnliche Textrelevanz aufweisen, während die Anzahl der Ansichten unterschiedlich ist. Wenn **Am häufigsten angezeigt** ausgewählt ist, erhöht sich die Wahrscheinlichkeit, dass die historisch am häufigsten angezeigte relevante SKU höher als leichtere Übereinstimmungen angezeigt wird, wenn **[!UICONTROL Intelligent Ranking Boost]** erhöht wird. Durch das Verringern der Steigerung können die Ergebnisse näher an der reinen Textreihenfolge liegen.

Informationen zur Verbesserung der Auffindbarkeit von Produkten mithilfe von Regeln finden Sie unter [Suchregeln](best-practice.md#tips-to-optimize-search-rules).

#### Einschränkungen

- Apostrophe und Anführungszeichen in Abfragen können zu einigen kleineren Problemen mit Rangfolge und Relevanz in einigen Sprachen führen.
- Wenn intelligente Ranking-Ergebnisse nicht mit dem tatsächlichen Umsatz oder der Ansichtsleistung korrelieren, bestätigen Sie, dass alle relevanten Produktvarianten der zu überprüfenden Kategorie zugewiesen sind. Fehlende Variantenkategoriezuweisungen sind eine häufige und leicht zu übersehende Ursache für unerwartetes Ranking-Verhalten. Siehe [Verhaltenssignale für konfigurierbare Produkte und Varianten](#behavioral-signals-variants).
- Um sicherzustellen, dass das intelligente Ranking für die **Suche** korrekt funktioniert, stellen Sie sicher, dass die **Suchgewichtung** für alle Attribute, die für die Suche oder Filterung (Facetten) verwendet werden, `5` oder weniger beträgt. (Diese Anleitung gilt für die Suchindizierung, nicht für Merchandising-Flüsse, die nur einer Kategorie angehören.)

Informationen zum Festlegen der Suchgewichtung:

- Informationen zu allen Adobe Commerce-Bereitstellungen finden Sie unter [Suchergebnisse](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/catalog/search/search-results) im _Handbuch zur Katalogverwaltung_.
- Informationen zu eigenständigen Adobe Commerce Optimizer-Bereitstellungen finden Sie in der [Metadaten-REST-API](https://developer.adobe.com/commerce/services/reference/rest/#operation/createProductMetadata) im _Merchandising Services-Entwicklerhandbuch_.

### Manuelle Rangfolge {#manual-ranking}

**Manuelle Rangfolge** Ereignisse passen die Produktreihenfolge für **Suchergebnisse** (wenn die Bedingungen Ihrer Regel erfüllt sind), für **standardmäßige Produktlisten** und für **Kategorieseiten** an. Eine einzelne Regel kann bis zu 25 Ereignisse enthalten.

- **[!UICONTROL Boost]** - Verschiebt eine SKU in der Liste nach oben.
- **[!UICONTROL Bury]** - Verschiebt eine SKU in der Liste nach unten.
- **[!UICONTROL Pin a product]** - Korrigiert eine SKU an der ausgewählten Position in der Auflistung.
- **[!UICONTROL Hide a product]** - Schließt eine SKU aus den Ergebnissen aus (suchorientiert; Verhalten für Kategorieregeln im Editor bestätigen).

Die einfachste Möglichkeit, ein Produkt anzuheften, besteht darin, es per Drag-and-Drop zu ziehen.

1. Klicken und ziehen Sie ein Produkt in den Testbereich. Ziehen Sie sie per Drag-and-Drop an die gewünschte Position. Die Felder Produkt und Position werden automatisch im Bereich Ereignisse ausgefüllt.

   Klicken Sie auf das Anheften-Symbol, um ein Produkt an seinen aktuellen Speicherort anzuheften. Verwenden Sie das Kontextmenü mit den Auslassungspunkten, um „Nach oben“ oder „Nach unten“ anzuheften.

>[!NOTE]
>
>**Suchregeln**: Sie können nur Produkte anheften, die in den Suchergebnissen für die konfigurierten Abfrage- und Regelbedingungen angezeigt werden. Produkte müssen indiziert, sichtbar und vorrätig sein und alle Regelfilter erfüllen, damit sie angeheftet werden können. Wenn ein Produkt nicht in der Vorschau oder in den Ergebnissen für Ihre Regel angezeigt wird, hat das Anheften keine Auswirkung.
>
>**Standardsortierung**: Es werden manuelle Positionen angewendet, wenn der Erstkäufer die Standardsortierung verwendet: **Sortieren nach: Am relevantesten** für die Suche oder **Relevanz** / **Position** für Kategorienauflistungen. Wenn der Erstkäufer die Sortierreihenfolge ändert, z. B. nach Name, angeheftet, verstärkt, begraben oder ausgeblendet, stimmt das Verhalten möglicherweise nicht mehr mit der Vorschau überein.

Oder Ereignisse können manuell festgelegt werden:

1. Wählen Sie unter *Ereignisse* das **Ereignis** aus, das stattfinden soll, wenn die zugehörigen Bedingungen erfüllt sind.

   Wählen Sie beispielsweise **[!UICONTROL Hide a product]**. Geben Sie dann die Phrase ein, die mit dem Teil oder dem gesamten Namen oder der SKU des Produkts übereinstimmt, das Sie ausblenden möchten.

1. Wählen Sie für mehrere Ereignisse alle anderen Ereignisse aus, die Sie bei Erfüllung der Bedingungen als Trigger festlegen möchten.

Wenn **[!UICONTROL Hide a product]** in der **Standardsuchregel** konfiguriert ist, werden ausgeschlossene Produkte auch aus **Suchvorschlägen und der automatischen Vervollständigung** entfernt. Verwenden Sie eine [Unterdrückungsregel für die Suche](#search-suppression-rules), um eine ganze Abfrage anstatt ausgewählte Produkte zu blockieren.

### Attribut-Ranking {#attribute-ranking}

>[!AVAILABILITY]
>
>Diese Funktion befindet sich in der [Betaversion](https://experienceleague.adobe.com/en/docs/commerce-operations/release/beta#attribute-ranking-public-beta).

**Das Attribut-Ranking** wendet automatisch eine **[!UICONTROL Boost]**-, **[!UICONTROL Bury]**- oder **[!UICONTROL Hide]**-Aktion auf jedes Produkt an, das einer oder mehreren Attributbedingungen entspricht, ohne dass Sie einzelne SKUs auswählen müssen. Die Attributreihenfolge wird im Regeleditor neben [Intelligente Rangfolge](#intelligent-ranking) und [Manuelle Rangfolge](#manual-ranking) angezeigt und ist für die **Regel für alle Produkte**, **Suchregeln** und **Kategorieregeln** verfügbar. Verwenden Sie diese Option, um das Merchandising auf große Kataloge zu skalieren, z. B. um jedes Produkt einer bestimmten Marke zu steigern oder jedes Produkt in einer nicht mehr unterstützten Farbe zu vergraben.

![Attribut-Ranking](/help/assets/ccdm-shared/rules/attribute-rank-rule.png){zoomable="yes"}

1. Erweitern Sie im Regeleditor **[!UICONTROL Attribute ranking]**.
1. Klicken Sie auf **[!UICONTROL Add attribute]**, um eine Attributbedingung hinzuzufügen.
1. Wählen Sie aus dem Dropdown-Menü oben in der Bedingung die Aktion aus, die auf die entsprechenden Produkte angewendet werden soll: **[!UICONTROL Boost]**, **[!UICONTROL Bury]** oder **[!UICONTROL Hide]**.
1. Wählen Sie unter **[!UICONTROL Attribute]** das entsprechende Produktattribut aus, z. B. **Marke**, **Kategorie**, **Land**, **Hersteller** oder **Modell**. Es sind nur filterbare, textbasierte Attribute verfügbar.
1. Geben Sie unter **[!UICONTROL Value]** einen Wert ein und drücken Sie **Return**, um ihn hinzuzufügen. Um weitere Werte hinzuzufügen, wiederholen Sie den Vorgang. Jeder Wert wird als entfernbares Tag unter **[!UICONTROL Selected values]** angezeigt. Ein Produkt entspricht der Bedingung, wenn es einen der aufgelisteten Werte aufweist.

   >[!NOTE]
   >
   >Das Feld **[!UICONTROL Value]** akzeptiert freien Text und unterscheidet zwischen Groß- und Kleinschreibung. Nachdem Sie einen Wert hinzugefügt haben, überprüfen Sie den Testbereich, um sicherzustellen, dass er mit den erwarteten Produkten übereinstimmt.

1. Um festzulegen, wie stark die Aktion übereinstimmende Produkte verschiebt, ziehen Sie den Regler **[!UICONTROL Boost strength]** für **[!UICONTROL Boost]** und **[!UICONTROL Bury]**.
1. Um eine weitere Bedingung hinzuzufügen, klicken Sie auf **[!UICONTROL Add attribute]** und wiederholen Sie die vorherigen Schritte.

Das Anheften ist in der Attributreihenfolge nicht verfügbar, da beim Anheften ein Produkt an eine exakte Position zugewiesen wird, während eine Attributbedingung vielen Produkten gleichzeitig entsprechen kann. Um ein bestimmtes Produkt anzuheften, verwenden Sie [die manuelle Rangfolge](#manual-ranking) direkt für diese SKU.

Die Bedingungen für die Attribut-Rangliste werden auch als **Attribut-basierte Merchandising-Ereignisse** bezeichnet. Produkte, die durch eine **[!UICONTROL Hide]**-Aktion in der **Standardsuchregel** ausgeschlossen werden, sind ebenso wie manuelle Ausschlüsse in dieser Regel von **Suchvorschlägen und der automatischen Vervollständigung** ausgeschlossen. Diese Ausschlüsse auf Produktebene unterscheiden sich von der [Suchunterdrückung](#search-suppression-rules), die alle Ergebnisse für eine übereinstimmende Abfrage blockiert.

#### Interaktion zwischen Attribut und Ranking mit intelligentem Ranking

Wenn eine Regel eine intelligente Rangfolgestrategie mit einer oder mehreren Attributbedingungen kombiniert, hat die Attributaktion Priorität für jedes Produkt, mit dem sie übereinstimmt. Das intelligente Ranking bestellt weiterhin die restlichen, unübertroffenen Produkte.

#### Wenn Attributbedingungen miteinander in Konflikt stehen

Ein einzelnes Produkt kann mit mehr als einer Attributbedingung übereinstimmen, unabhängig davon, ob dies in derselben Regel oder über verschiedene Regeln hinweg erfolgt. Wenn übereinstimmende Bedingungen widersprüchliche Aktionen für dasselbe Produkt angeben, hat **[!UICONTROL Hide]** Priorität vor **[!UICONTROL Boost]** und **[!UICONTROL Bury]**.

Beispielsweise steigert eine Bedingung alle Produkte mit `season = Christmas`, und eine andere blendet alle Produkte mit `brand = Nike` aus. Ein Produkt mit `season = Christmas` und `brand = Nike` ist ausgeblendet, da **[!UICONTROL Hide]** Priorität vor **[!UICONTROL Boost]** hat.

#### Beschränkungen

Eine einzelne Regel kann bis zu 25 Attributbedingungen haben, dieselbe Grenze wie manuelle Ranking-Ereignisse.

### Regel abschließen {#finalizing-the-rule}

Befolgen Sie für Suchunterdrückungsregeln [Planen und veröffentlichen Sie stattdessen eine Suchunterdrückungsregel](#schedule-publish-search-suppression). Diese Regeln zeigen keine Vorschau an.

Befolgen Sie für die Standardkategorieregel die Anweisungen [Erstellen und Verwalten einer Standardkategorieregel](#default-category-rule), einschließlich der Überprüfung auf Kategorieseiten mit und ohne spezifische Regel.

1. Untersuchen Sie die Ergebnisse der Regel im Testbereich.
1. Wenn die Regel mehrere Abfragen umfasst, testen Sie jede, die von der Regel betroffen sein könnte.
1. Klicken Sie abschließend auf **Speichern und veröffentlichen**.

   Die Regel wird der Liste im Arbeitsbereich *Regeln* hinzugefügt.

1. Obwohl aktive Regeln sofort in Kraft treten, müssen Sie möglicherweise bis zu 15 Minuten warten, bis die zwischengespeicherten Abfrageergebnisse in der Storefront aktualisiert werden.

>[!NOTE]
>
>Rangfolgeregeln und manuell sortierte Produkte werden auf **Suchergebnisse** angewendet, wenn die standardmäßige Sortierreihenfolge „Sortieren nach: Am relevantesten“ ausgewählt ist. Wenn ein Käufer die Sortierreihenfolge ändert, sodass sie in etwa nach Namen sortiert wird, sind die Rangfolgeregeln und die manuellen Rankings nicht mehr wirksam. Dieses Ranking-Verhalten ermöglicht es einer blockierten Abfrage nicht, die Suchunterdrückung zu umgehen. Für **Kategorie**-Einträge wird das Standardsortierverhalten unter [Manuelle Rangfolge](#manual-ranking) beschrieben.

## Regeln bearbeiten, anzeigen und löschen {#edit-view-and-delete-rules}

Gehen Sie wie folgt vor, um die Eigenschaften vorhandener Regeln zu aktualisieren. Sie können die Katalogansicht (den Umfang) einer Regel nicht ändern, nachdem sie erstellt wurde. Der Umfang wird beim Erstellen der Regel festgelegt. Siehe [Select-Katalogansicht](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/workspace#select-catalog-view).

### Regel bearbeiten

1. Suchen Sie im Arbeitsbereich *Merchandising-Regeln* die Regel im Raster, das Sie bearbeiten möchten, und klicken Sie auf **Mehr** (…) Optionen.
1. Klicken Sie auf **Bearbeiten**, um auf den Regeleditor zuzugreifen.
1. Aktualisieren Sie die Bedingungen, Operatoren und Ereignisse entsprechend dem Regeltyp. Suchunterdrückungsregeln verwenden Abfragebedingungen anstelle von Ranking-Ereignissen.
1. Aktualisieren Sie die Felder Name, Start- und Enddatum sowie Beschreibung nach Bedarf. Alle Regelnamen müssen eindeutig sein.
1. Testen Sie die Regel, wenn eine Vorschau verfügbar ist. Überprüfen Sie für Unterdrückungsregeln für Suchen stattdessen die Abfragebedingungen und überprüfen Sie die Storefront-Suche, nachdem die aktualisierte Regel aktiv wird.
1. Veröffentlichen Sie die Änderungen.
Die Regel wird der Liste im Arbeitsbereich *Regeln* hinzugefügt. Obwohl aktive Regeln sofort in Kraft treten, kann es bis zu 15 Minuten dauern, bis zwischengespeicherte Abfrageergebnisse in der Storefront aktualisiert werden.

### Details anzeigen

Diese Option bietet eine schnelle Möglichkeit, alle Regelparameter anzuzeigen, während Sie auf der Tabelle *Regeln* bleiben.

1. Suchen Sie im Arbeitsbereich *Merchandising-Regeln* die Regel im Raster, das Sie bearbeiten möchten, und klicken Sie auf **Mehr** (…) Optionen.
1. Klicken Sie auf **Details anzeigen**, um die Regelparameter anzuzeigen.
1. Wählen Sie **Bearbeiten** oder **Löschen**, oder klicken Sie auf das X, um das Bedienfeld zu schließen.

### Regel löschen

1. Suchen Sie im Arbeitsbereich *Regeln* die Regel im Raster, die Sie bearbeiten möchten, und klicken Sie auf **Mehr** (…) Optionen.
1. Klicken Sie auf **Löschen**.

## Feldbeschreibungen {#field-descriptions}

### Bedingungen (falls)

| Bedingung | Beschreibung |
| --- | --- |
| Suchanfrage enthält | Ein Zeichen oder eine Zeichenfolge, das bzw. die in der Abfrage des Käufers enthalten ist. Die Abfrage des Käufers muss nur einem einzigen Zeichen entsprechen, um diese Bedingung zu erfüllen. |
| Suchabfrage ist | Ein Zeichen oder eine Textzeichenfolge, das bzw. die genau mit der Abfrage des Käufers übereinstimmt. Komplexe Abfragen mit mehreren Bedingungen können nicht erstellt werden, wenn diese Bedingung verwendet wird. |
| Suchanfrage beginnt mit | Die Abfrage des Käufers beginnt mit diesem Zeichen oder dieser Zeichenfolge. |
| Suchanfrage endet mit | Die Abfrage des Käufers endet mit diesem Zeichen oder dieser Zeichenfolge. |

### Logische Operatoren

| Benutzerin oder Benutzer | Beschreibung |
| --- | --- |
| ODER | (Standard) Der logische Operator `OR` vergleicht zwei Bedingungen und erfüllt die Anforderungen für den Trigger eines Ereignisses, wenn mindestens eine Bedingung erfüllt ist. |
| UND | Der logische Operator `AND` vergleicht zwei Bedingungen und erfüllt die Anforderungen für den Trigger eines Ereignisses, wenn beide Bedingungen erfüllt sind. |

### Operatoren abgleichen

| Benutzerin oder Benutzer | Beschreibung |
| --- | --- |
| Beliebig | Ändert alle logischen Operatoren in der Regel in `OR` und gibt den Satz übereinstimmender Produkte zurück. |
| Alle | Ändert alle logischen Operatoren in der Regel in `AND` und gibt den Satz übereinstimmender Produkte zurück. |

### Manuelle Ranking-Ereignisse

| Ereignis | Beschreibung |
| --- | --- |
| [!UICONTROL Boost] | Verschiebt eine SKU oder einen Bereich von SKUs in der Liste nach oben (Suche oder Kategorie). Jede Version ist in den Testergebnissen mit einem „erweiterten“ Vorschau-Badge gekennzeichnet. |
| [!UICONTROL Bury] | Verschiebt eine SKU oder einen Bereich von SKUs in den unteren Bereich der Liste. Jedes wird in den Testergebnissen mit einem „Buried“-Vorschauabzeichen gekennzeichnet. |
| [!UICONTROL Pin a product] | Fügt einer bestimmten Position im Listeneintrag eine einzelne SKU hinzu. Das Produkt ist in den Testergebnissen mit einem „angehefteten“ Vorschauabzeichen gekennzeichnet. |
| [!UICONTROL Hide a product] | Schließt eine SKU oder eine Reihe von SKUs aus den Ergebnissen aus (suchorientiert; Kategorieregeln im Editor bestätigen). |

### Ranking-Bedingungen für Attribute

| Feld | Beschreibung |
| --- | --- |
| Aktion | Die Aktion wurde auf jedes Produkt angewendet, das der Bedingung entspricht: **[!UICONTROL Boost]**, **[!UICONTROL Bury]** oder **[!UICONTROL Hide]**. |
| [!UICONTROL Attribute] | Das filterbare, textbasierte Produktattribut, auf das sich die Bedingung bezieht, z. B. **Marke**, **Kategorie**, **Land**, **Hersteller** oder **Modell**. |
| [!UICONTROL Value] | Ein oder mehrere Attributwerte, die ein Produkt aufweisen muss, um der Bedingung zu entsprechen. Geben Sie einen Wert ein und drücken Sie die Eingabetaste , um ihn als Tag hinzuzufügen. Ein Produkt sucht, wenn es einen der aufgelisteten Werte hat. |
| [!UICONTROL Boost strength] | Für **[!UICONTROL Boost]** und **[!UICONTROL Bury]** ein Schieberegler, der steuert, wie stark die Aktion übereinstimmende Produkte bewegt. Nur für **[!UICONTROL Boost]** und **[!UICONTROL Bury]** angezeigt, nicht für **[!UICONTROL Hide]**. |

### Intelligente Ranking-Steuerelemente

| Feld | Beschreibung |
| --- | --- |
| [!UICONTROL Intelligent Ranking Boost] | Wenn eine andere intelligente Strategie als **Keine** ausgewählt ist, steuert diese Einstellung, wie stark sich Verhaltenssignale auf das Ranking für diese Regel auswirken. Standard `50`; zulässiger Bereich `1`-`1000`. Wird zur Abfragezeit angewendet. Die Regelvorschau entspricht dem Live-Verhalten der konfigurierten Regel. |

### Details

| Feld | Beschreibung |
| --- | --- |
| Name | Der Name der Regel. Regelnamen müssen eindeutig sein. |
| Regeltyp | **Standardsuchregel**, **Standardkategorieregel** (Kategorien ohne eine bestimmte Regel), **Suchregel** (spezifische Suchbedingungen), **Suchunterdrückungsregel** (blockiert übereinstimmende Abfragen) oder **Kategorieregel** (ausgewählte Kategorieseiten), ausgewählt unter **Regeltyp und Bedingungen**. |
| Startdatum | Das Startdatum der Regel, falls geplant. |
| Enddatum | Das Enddatum der Regel, falls geplant. |
| Beschreibung | Eine kurze Beschreibung der Regel. |
