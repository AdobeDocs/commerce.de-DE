---
source-git-commit: 06042742e80262e45d6f0ccd11036d48a861f267
workflow-type: tm+mt
source-wordcount: '443'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.de-DE/blob/main/help/_includes/ccdm-shared/merchandising/facets/add.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Erstellen und Verwalten von Facetten

Jedes filterbare Produktattribut kann als Facette verwendet werden. Facetten helfen Kunden, Produkte einfacher zu filtern und zu finden. In diesem Artikel wird beschrieben, wie Sie Facetten in Ihrer Storefront hinzufügen, verwalten und konfigurieren.

![Facette erstellen](/help/assets/ccdm-shared/facets/create-facet.png)

## Facette erstellen

1. Wählen Sie im Menü _Merchandising_ > **Facetten** aus und klicken Sie dann auf **Facetten erstellen**.
1. In der Liste *Facetten erstellen* verfügt jedes verfügbare Attribut über eine separate ![Schaltfläche zum Hinzufügen](/help/assets/ccdm-shared/facets/btn-add.png). Führen Sie einen der folgenden Schritte aus:

   - Wählen Sie in der Liste *Facettenattribute* das Produktattribut aus, das Sie als Facette verwenden möchten, und klicken Sie auf **Hinzufügen**.
   - Um ein bestimmtes Produktattribut zu finden, geben Sie die ersten Zeichen des Attributnamens in das Feld *Suchen* ein. Klicken Sie anschließend auf **Hinzufügen**.

   Die Facette wird am Ende der Liste *Dynamische Facetten* hinzugefügt.

1. Wenn die hinzuzufügende Facette nicht gefunden werden kann, verwenden Sie die [Metadaten-API](https://developer.adobe.com/commerce/services/reference/rest/#tag/Metadata){target="_blank"}, um den `filterable`-Parameter festzulegen:

   `"filterable": true`

   Die Facette wird in der Storefront verfügbar, wenn der Katalog das nächste Mal mit der Merchandising Services-Datenschicht synchronisiert wird. Wenn die Facette nach zwei Stunden nicht verfügbar ist, lesen Sie [Datensynchronisierung](../../setup/data-sync.md).

## Facetteneigenschaften bearbeiten (optional)

1. Suchen Sie die Facette, die Sie bearbeiten möchten.
1. Klicken Sie auf den Selektor (![Weitere Auswahl](/help/assets/ccdm-shared/recommendations/btn-more.png)).
1. Klicken Sie im Menü auf **Bearbeiten**. Passen Sie dann die folgenden Eigenschaften nach Bedarf an:

   - Beschriftung - Geben Sie die Facettenbeschriftung ein, die Sie verwenden möchten.
   - Sortiertyp (Sort type) - Wählen Sie eine der folgenden Optionen:
     - Alphabetisch - Sortiert Facetten alphabetisch
     - Anzahl (Count) - Sortiert Facetten nach der Anzahl der gefundenen Übereinstimmungen
   - Maximaler Wert - Geben Sie die maximale Anzahl von Facettenwerten ein, die in der Storefront angezeigt werden. Gültige Einträge: 0 - 100; Standard: 8.

1. Klicken Sie abschließend auf **Speichern**.

## Facetten anheften/lösen

Die Nadel ändert sich, wenn sie angeklickt wird, und wird verwendet, um die Facette entweder in den Abschnitt *Angeheftete Facetten* oder in den Abschnitt *Dynamische Facetten* zu verschieben.

1. Um eine Facette an den Anfang der Liste *Filter* zu setzen, suchen Sie die Facette in der Liste *Dynamische Facetten* und klicken Sie auf den grauen Pin (![Pin-Auswahl](/help/assets/ccdm-shared/facets/btn-pin-gray.png)).

   Die Nadel wird blau und die Facette wird in den Abschnitt *Facetten mit Pins* verschoben.

1. Um eine Facette zu lösen, suchen Sie die Facette in der Liste *Angeheftete Facetten* und klicken Sie auf die blaue Nadel (![Pin-Auswahl](/help/assets/ccdm-shared/facets/btn-pin-blue.png)).

   Der Stift wird grau und die Facette wird zum Abschnitt *Dynamische Facetten* verschoben.

>[!NOTE]
>
>Die fixierte Facettenreihenfolge kann inkonsistent sein, wenn zwei Beschriftungen mit demselben Namen vorhanden sind.

## Facetten löschen

1. Suchen Sie die Facette in der Liste und klicken Sie auf die Auswahl (![Weitere Auswahl](/help/assets/ccdm-shared/recommendations/btn-more.png)).
1. Klicken Sie auf **Löschen**.
1. Klicken Sie nach Aufforderung zur Bestätigung auf **Facette löschen**.

   Die gelöschte Facette verschwindet sofort aus nicht zwischengespeicherten Storefront-Anfragen. Zwischengespeicherte Anfragen können ihn bis zu 15 Minuten lang anzeigen.

## Weitere Informationen

- Informationen zum Konfigurieren von Preisfacettierungsintervallen und Gruppierungen finden Sie unter [Einstellungen](../../settings.md).
- Erfahren Sie mehr über die [Facettentypen](type.md).
