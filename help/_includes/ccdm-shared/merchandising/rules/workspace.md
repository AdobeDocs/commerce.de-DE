---
source-git-commit: ff83b664230fa36678279aca122f82b2dbbc7f2d
workflow-type: tm+mt
source-wordcount: '1388'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.de-DE/blob/main/help/_includes/ccdm-shared/merchandising/rules/workspace.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Merchandising-Regeln - Workspace

Der Arbeitsbereich *Merchandising-Regeln* listet die aktuelle Auswahl von Regeln und deren Status auf und bietet Zugriff auf Tools, die Sie zum Erstellen und Verwalten von Regeln benötigen. Sie können Regeln auf alle [Katalogansichten](https://experienceleague.adobe.com/de/docs/commerce/optimizer/setup/catalog-view) (global) oder auf eine einzelne Katalogansicht beschränken. Unter [Select-Katalogansicht](#select-catalog-view) finden Sie Informationen zum Filtern nach Katalogansicht und zum Erstellen von Regeln pro Katalogansicht. Im Arbeitsbereich haben Sie folgende Möglichkeiten:

- Nach Regeln suchen
- Regeldetails anzeigen
- Regeln aktivieren/deaktivieren
- Regeln löschen
- Zugriff auf den Regeleditor

Der Arbeitsbereich enthält auch **[Unterdrückungsregeln für Suchen](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules)**. Verwenden Sie dieselben Regelverwaltungssteuerelemente zum Bearbeiten, Planen, Aktivieren oder Deaktivieren dieser Regeln. Informationen zum Konfigurieren von Abfragebedingungen und Veröffentlichungsänderungen finden Sie unter [Erstellen und Verwalten von Unterdrückungsregeln für Suchen](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#search-suppression-rules). Für Unterdrückungsregeln für Suchen wird keine Vorschau angezeigt.

![Merchandising-Regeln - Workspace](/help/assets/ccdm-shared/rules/rules-workspace.png)

## Verwalten der Standardkategorieregel {#default-category-rule}

Die **Standard-Kategorieregel** ist ein separater Regeltyp neben der **Kategorieregel** und der **Standard-Suchregel**. Es bietet eine Ranking- und Merchandising-Logik für alle Kategorien ohne eine bestimmte Kategorieregel. Sie können eine einzelne Standardkategorienregel definieren. Sie müssen keine Kategorien oder eine Adobe Commerce-Stammkategorie auswählen.

Suchen Sie im Arbeitsbereich nach **Standardkategorie** in der Spalte **Bedingungen**, um die Standardkategorieregel zu identifizieren. Kategoriespezifische Regeln zeigen **Kategorie** an, während die Standardsuchregel **Standard** anzeigt.

1. Um die Regel zu erstellen, klicken Sie auf **[!UICONTROL Create rule]** und wählen Sie **Standard-Kategorieregel** unter **[!UICONTROL Rule type & conditions]** aus. [Kategorieregel erstellen und verwalten](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/add#default-category-rule).
1. Um den vorhandenen Standard zu aktualisieren, suchen Sie die Zeile mit der Kennzeichnung **Standardkategorie** und wählen Sie **Mehr** (…) > **Bearbeiten**. Überprüfen Sie Ranking, Merchandising-Aktionen und Details und klicken Sie dann auf **Speichern und veröffentlichen**.
1. Überprüfen Sie nach der Veröffentlichung Kategorieseiten ohne eine bestimmte Regel, um das Standardverhalten zu überprüfen. Überprüfen Sie außerdem eine Kategorie mit einer eigenen Regel, um sicherzustellen, dass ihr vorhandenes Merchandising unverändert bleibt.

Eine kategoriespezifische Regel hat Vorrang vor der standardmäßigen Kategorieregel. Für jede Kategorie gilt nur eine Regel. Die Regeln werden nicht gestapelt. Informationen zum Fallback-Verhalten finden Sie unter [Standard-Kategorieregel](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/rules/overview#default-category-rule).

## Spalten ein-/ausblenden

1. Klicken Sie oben rechts auf **Spalten ein-/ausblenden** ![Spaltenauswahl](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png).

1. Führen Sie im Menü eine der folgenden Aktionen aus:

   - Um eine ausgeblendete Spalte anzuzeigen, klicken Sie auf einen beliebigen Spaltennamen ohne Häkchen.
   - Um eine sichtbare Spalte auszublenden, klicken Sie auf einen beliebigen Spaltennamen mit einem Häkchen.

## Regeln nach Status filtern

1. Wenn Ihr Store viele Regeln hat, können Sie die Regeln nach Status filtern, um die Liste zu verkürzen. Standardmäßig werden in der Liste Regeln alle Regeln angezeigt.

1. Um nur Regeln mit einer bestimmten Statuseinstellung aufzulisten, setzen Sie **Status** auf einen der folgenden Werte:

   - Alle
   - Aktiv
   - Inaktiv
   - Geplant
   - Entwurf

   Sie können auch nach **Bedingungen**, **Startdatum**, **Enddatum** und **Zuletzt aktualisiert** filtern.

## Details anzeigen

Im Detailbereich werden der Regelname, der Status, Bedingungen und Ereignisse, das Start- und Enddatum, die Beschreibung und das Datum der letzten Bearbeitung angezeigt. Regeln können im Detailbereich aktiviert, bearbeitet und gelöscht werden.

1. Suchen Sie im Arbeitsbereich *Merchandising-Regeln* die Regel im Raster, das Sie anzeigen möchten, und klicken Sie auf das Symbol (![Auswahl für weitere Informationen](/help/assets/ccdm-shared/recommendations/btn-more.png)).

   Im Menü können Sie eine der folgenden Aktionen ausführen:

   - Regel bearbeiten
   - Regel löschen
   - Regel aktivieren/deaktivieren

## Aktivieren oder Deaktivieren einer Regel {#enable-disable-rule}

1. Suchen Sie die Regel im Arbeitsbereich *Merchandising-Regeln*.
1. **Weitere** öffnen (…) und wählen Sie **Regel aktivieren** oder **Regel deaktivieren** aus. Sie können auch das Steuerelement **Aktiviert** im Detailbereich verwenden.
1. Bestätigen Sie den aktualisierten Status. Eine aktivierte Regel mit einem zukünftigen Startdatum bleibt bis zu diesem Datum geplant.

Bei einer **Suchunterdrückungsregel** verhindert das Deaktivieren der Regel, dass diese Regel übereinstimmende Abfragen blockiert, ohne ihre Bedingungen zu löschen. Andere aktive Unterdrückungsregeln können diese Abfragen weiterhin blockieren. Um die Bedingungen oder Daten der Regel zu ändern, wählen Sie **Bearbeiten** aus, überprüfen Sie die Änderungen und klicken Sie auf **Speichern und veröffentlichen**.

## Spaltenbeschreibungen

| Spalte | Beschreibung |
|--- |--- |
| Name | Der Name der Regel. |
| Bedingungen | Identifiziert den Regeltyp: **Standardkategorie**, **Kategorie**, **Suche**, **Standard** (Standardsuchregel) oder **Unterdrückung** (Suchunterdrückungsregel). |
| Zuletzt aktualisiert | Das Datum der letzten Aktualisierung der Regel. |
| Startdatum | Das Startdatum einer geplanten Regel. |
| Enddatum | Das Enddatum einer geplanten Regel. |
| Status | Der farbcodierte Status gibt den aktuellen Status der Regel an. Verwenden Sie die Statussteuerung über dem Raster, um Regeln nach Status zu filtern. Werte:<br />Alle Status - Zeigt alle Regeln unabhängig vom Status an.<br />Aktiv (blau) - Zeigt nur aktive Regeln an.<br />Geplant (orange) - zeigt nur geplante Regeln an.<br />Inaktiv (grau) - Zeigt nur inaktive Regeln an. |

## Kontrollen

| Kontrolle | Beschreibung |
|--- |--- |
| Regel hinzufügen | Öffnet den [Regeleditor](add.md). |
| Katalogansicht | Filtert die Tabelle nach Regeln, die für die ausgewählte Katalogansicht gelten. Legt auch den Umfang beim [Erstellen einer Regel](add.md) fest. Optionen: *Alle Ansichten* oder eine bestimmte [Katalogansicht](https://experienceleague.adobe.com/de/docs/commerce/optimizer/setup/catalog-view). Siehe [Select-Katalogansicht](#select-catalog-view). |
| Status | Filtert die Liste der Regeln nach Status. Optionen: Alle, aktiv, inaktiv, geplant |
| ![Spaltenauswahl](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png) | Gibt die im Raster sichtbaren Spalten an. Optionen: Zuletzt aktualisiert, Startdatum, Enddatum, Status |
| Suche | Sucht nach einer Regel anhand des vollständigen Namens oder einer teilweisen Übereinstimmung. |
| ![Auswahl für weitere &#x200B;](/help/assets/ccdm-shared/recommendations/btn-more.png) | Zeigt ein Menü mit weiteren Aktionen an, die auf die ausgewählte Regel angewendet werden können. Optionen: Bearbeiten, Details anzeigen, Löschen |

## Regeldetails

| Feld | Beschreibung |
|--- |--- |
| Status | Der aktuelle Status der Regel. |
| Bedingungen | Die Suchabfrage, die die mit der Regel verknüpften Bedingungen beschreibt. |
| Startdatum | Das Datum, an dem die Regel wirksam wird, falls geplant. |
| Enddatum | Das Datum, an dem die Regel abläuft, falls geplant. |
| Beschreibung | Eine kurze Beschreibung der Regel. |
| Zuletzt aktualisiert | Datum und Uhrzeit der letzten Aktualisierung der Regel. |
| Aktiviert | Ein Steuerelement, das den Status der Regel ändert. Optionen: aktiviert/deaktiviert |

## Select-Katalogansicht

Der **[!UICONTROL Catalog view]**-Selektor auf der Seite „Merchandising-Regeln“ hat zwei Aufgaben:

1. **Filtert die Tabelle** - Zeigt nur Regeln (und deren Details) an, die für die ausgewählte Katalogansicht gelten.
1. **Legt den Umfang für neue Regeln fest** - Wenn Sie [eine Regel erstellen](add.md), wird die ausgewählte Katalogansicht als Umfang der Regel verwendet. Die Optionen sind *Alle Ansichten* oder eine bestimmte [Katalogansicht](https://experienceleague.adobe.com/de/docs/commerce/optimizer/setup/catalog-view).

   - **Alle Ansichten** - Die Regel gilt für alle Katalogansichten. Das Such- und Ranking-Verhalten ist in jeder Storefront, die den Katalog verwendet, identisch.
   - **Katalogansicht** - Die Regel gilt nur für die ausgewählte Katalogansicht (z. B. eine Storefront, Region, Händler oder Marke). Verwenden Sie dies, wenn verschiedene Katalogansichten eine andere Merchandising-Logik benötigen.

Weitere Informationen zum Erstellen einer Regel und Festlegen ihres Umfangs finden Sie unter [Regeln erstellen und verwalten](add.md).

### Warum eine Regel pro Katalogansicht erstellen?

Erstellen Sie Regeln pro Katalogansicht, wenn verschiedene Storefronts, Regionen oder Marken ein unterschiedliches Such- und Ranking-Verhalten benötigen. Beispiele:

- **Händler- oder Händlernetzwerke** - Jeder Händler verfügt über eine eigene Katalogansicht. Sie möchten verschiedene angeheftete, geboosterte oder verschüttete Produkte pro Händler.
- **Multi-Region** - Separate Katalogansichten für die EU, die USA oder andere Regionen mit regionsspezifischen Merchandising-Regeln.
- **Mehrmarken** - Jede Marke verfügt über eine eigene Katalogansicht. Sie benötigen markenspezifische Regeln (z. B. eine unterschiedliche Standard-Rangfolge oder beworbene Produkte pro Marke).

Verhaltensdaten, die den [intelligenten Rang](add.md#intelligent-ranking) unterstützen (z. B. am häufigsten angezeigt, am häufigsten gekauft, Trends), werden standardmäßig pro Katalogansicht berechnet. Regeln, die ein intelligentes Ranking verwenden, spiegeln daher das Käuferverhalten dieser Katalogansicht wider. Wenn Ihr Konto über eine große Anzahl von Katalogansichten verfügt, kann das System Verhaltensdaten global aggregieren, um die Leistung aufrechtzuerhalten. In diesem Fall kann das Ranking stärker durch Katalogansichten mit hohem Traffic beeinflusst werden, und die Relevanz für Ansichten mit niedrigerem Traffic kann reduziert werden. Siehe [Beschränkungen und Grenzen](https://experienceleague.adobe.com/de/docs/commerce/optimizer/boundaries-limits) für aktuelle Beschränkungen.

### Einrichten einer Regel pro Katalogansicht

1. Verwenden Sie im Arbeitsbereich *Merchandising-Regeln* das Dropdown-Menü **[!UICONTROL Catalog view]**, um die Katalogansicht auszuwählen, in der die Regel angewendet werden soll.
1. Klicken Sie auf **[!UICONTROL Create rule]**.

   Die von Ihnen erstellte Regel wird auf die ausgewählte Katalogansicht angewendet.
1. Erstellen Sie Ihre Regel im [Regeleditor](add.md).

   Definieren Sie im Editor die Bedingungen, Ereignisse und Details, die für den Regeltyp gelten. Suchunterdrückungsregeln verwenden Abfragebedingungen, um Ergebnisse nur in der ausgewählten Katalogansicht zu blockieren. Sie ändern die Sichtbarkeit von Produkten nicht durch Kategoriennavigation, Merchandising-Seiten, Empfehlungen oder direkte Produkt-URLs.

Sie können die Katalogansicht (den Umfang) einer Regel nicht ändern, nachdem sie erstellt wurde. Um eine ähnliche Logik auf eine andere Katalogansicht anzuwenden, erstellen Sie eine neue Regel und wählen Sie diese Katalogansicht aus, bevor Sie sie erstellen.
