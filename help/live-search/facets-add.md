---
title: Facetten hinzufügen
description: Erfahren Sie, wie Sie filterbare Produktattribute als [!DNL Live Search]-Facetten hinzufügen.
exl-id: 80559107-2b2d-411f-8c32-99ff024e7a09
TQID: https://experienceleague.adobe.com/6mX3QWuZRFuDb1eDnUlPj1yvXZ2qGIdQ4oScxfHjNWY
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: fe34f3ea31f9901fb0710012bf2034f624ad1b28
workflow-type: tm+mt
source-wordcount: '620'
ht-degree: 3%
---
# Facetten hinzufügen

Jedes filterbare Produktattribut kann als Facette mit Ausnahme des Lagerstatus (`quantity_and_stock_status`) verwendet werden. Das Bedienfeld *[!UICONTROL Add facets]* listet die aktuellen Facetten auf und erleichtert die Zuweisung zusätzlicher Produktattribute als Facetten. Während dieses dreistufigen Prozesses wird ein Attribut ausgewählt, das als Facette verwendet wird, Eigenschaften bei Bedarf bearbeitet werden und die Änderungen in der Storefront veröffentlicht werden.

![Facetten hinzufügen](assets/facets-add.png)

>[!NOTE]
>
>Informationen zur Verwaltung der Produktanzeige nach Lagerstatus finden Sie unter [Verwalten von nicht vorrätigen Produkten](manage-out-of-stock-products.md).

## Schritt 1: Facette hinzufügen

1. Gehen Sie im Administrator zu **Marketing** > SEO und Suche > **[!DNL Live Search]**.
1. Klicken Sie auf der Registerkarte *Facettierungen* auf **Facetten hinzufügen**.
1. In der Liste *Facetten hinzufügen* verfügt jedes verfügbare Attribut über eine separate ![Schaltfläche zum Hinzufügen](assets/btn-add.png). Führen Sie einen der folgenden Schritte aus:

   * Wählen Sie in der Liste *Facettenattribute* das Produktattribut aus, das Sie als Facette verwenden möchten, und klicken Sie auf **Hinzufügen**.
   * Um ein bestimmtes Produktattribut zu finden, geben Sie die ersten Zeichen des Attributnamens in das Feld *Suchen* ein. Klicken Sie anschließend auf **Hinzufügen**.

     Informationen zum Konfigurieren von Preisfacettierungsintervallen und Gruppierungen finden Sie unter [Einstellungen](settings.md). Weitere Informationen finden Sie unter [Facettentypen](facets-type.md).

Die Facette wird der Liste *Dynamische Facetten* hinzugefügt, die alphabetisch sortiert ist und bei der die Groß-/Kleinschreibung berücksichtigt wird.

1. Wenn die Facette, die Sie hinzufügen möchten, nicht gefunden werden kann, navigieren Sie zu **Stores** > Attribute > **Produkt** und stellen Sie sicher, dass das Attribut über die [erforderlichen Eigenschaften](facets.md) verfügt, die als Facette verwendet werden sollen. Aktualisieren Sie bei Bedarf die folgenden Storefront-Eigenschaften des -Attributs:

   * **[!UICONTROL Use in Search]** -  `Yes`
   * **[!UICONTROL Use in Layered Navigation]** -  `Filterable (with results)`
   * **[!UICONTROL Use in Search Results Layered Navigation]** -  `Yes`

1. Aktualisieren Sie bei Aufforderung den Cache.

   Die Facette wird in der Storefront verfügbar, wenn der Katalog das nächste Mal mit [!DNL Live Search] synchronisiert wird. Wenn die Facette nach zwei Stunden nicht verfügbar ist, finden Sie weitere Informationen unter [Synchronisieren von Katalogdaten](install.md#sync).

## Schritt 2: Facetteneigenschaften bearbeiten (optional)

1. Um die Facetteneigenschaften zu bearbeiten, klicken Sie auf **Weitere** (![Auswahl für weitere](assets/btn-more.png)) Optionen in der Spalte ganz rechts.
1. Klicken Sie im Menü auf **Bearbeiten**. Passen Sie dann die folgenden Eigenschaften nach Bedarf an.

   * Beschriftung - ([Nur Headless](facets-type.md)) Geben Sie die Facettenbeschriftung ein, die Sie verwenden möchten.
   * Sortiertyp - Facetten werden alphabetisch für alle [!DNL Commerce] Storefronts sortiert. Bei Headless-Implementierungen können Facetten entweder alphabetisch oder nach Anzahl sortiert werden. Optionen: Alphabetisch, Anzahl (nur Headless)
   * Maximaler Wert - Geben Sie die maximale Anzahl der in der Storefront angezeigten Facettenwerte ein. Gültige Einträge: 0 - 100; Standard: 8

1. Klicken Sie abschließend auf **Speichern**.

   ![Facetten bearbeiten](assets/facet-edit.png)

1. Um die Facette an den Anfang der Liste *Filter* zu setzen, klicken Sie auf den grauen Push-Pin (![Pin-Auswahl](assets/btn-pin-gray.png)).
1. Um die Reihenfolge der fixierten Facetten zu ändern, klicken Sie auf das Symbol **Verschieben** (![Auswahl verschieben](assets/btn-move.png)) und ziehen Sie die Zeile an eine neue Position im Abschnitt *Facetten fixieren*.

## Schritt 3: Änderungen veröffentlichen

1. Wenn die Facette abgeschlossen ist, klicken Sie auf **Änderungen veröffentlichen**.
1. Warten Sie, bis die Facette im Store angezeigt wird.

   Wenn die Facette nach zwei Stunden nicht verfügbar ist, finden Sie weitere Informationen in den Installationsanweisungen unter [Export überprüfen](install.md#sync).

## Feldbeschreibungen

| Feld | Beschreibung |
|--- |--- |
| Label | ([Nur Headless](facets-type.md)) Die [Facettenbeschriftung](facets-type.md), die in der Storefront sichtbar ist, kann aus Konsistenzgründen mit Ihrer Marke bearbeitet werden. |
| Sortierungstyp | Die Methode, die zum [Sortieren von &#x200B;](facets-type.md) Facetten verwendet wird. Alle [!DNL Commerce] Storefronts sortieren Facetten nur alphabetisch. Headless-Implementierungen können auch nach `Count` sortieren. Optionen:<br />Alphabetisch - Sortiert Facetten alphabetisch.<br />Anzahl - (nur Headless) Sortiert Facetten nach der Anzahl der gefundenen Übereinstimmungen. |
| Maximaler Wert | Die maximale Anzahl von Werten, die für jede Facette in der Storefront angezeigt werden können. Facetten, die einen Wertebereich darstellen, sind gleichmäßig verteilt. Gültige Einträge: 0 - 100; Standard: 8 |

### Kontrollen

| Kontrolle | Beschreibung |
|--- |--- |
| ![Pin-Auswahl](assets/btn-pin-blue.png) | Fixiert oder hebt die Fixierung einer Facette an den Anfang der Liste *Filter* auf. |
| ![Auswahl für weitere &#x200B;](assets/btn-more.png) | Zeigt ein Menü mit weiteren Aktionen an, die auf die ausgewählte Facette angewendet werden können. Optionen: Bearbeiten, Löschen |
| ![Auswahl verschieben](assets/btn-move.png) | Verwenden Sie das Symbol *Verschieben*, um eine fixierte Facette an eine andere Stelle im Abschnitt *Facetten fixieren* zu ziehen. |
