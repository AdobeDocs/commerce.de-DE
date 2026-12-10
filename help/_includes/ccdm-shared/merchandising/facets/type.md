---
source-git-commit: 09c4e7afffa9cc12bcd7b61bd0678815093d43e6
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.de-DE/blob/main/help/_includes/ccdm-shared/merchandising/facets/type.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Facettenarten

Facetten gibt es in verschiedenen Typen, und sie werden nur dann in der Liste *Filter* angezeigt, wenn sie relevant sind. Die Liste der verfügbaren Facetten ändert sich je nach den zurückgegebenen Produkten. Die folgenden Merkmale beeinflussen ihre Darstellung und ihr Verhalten:

- Facetten angeheftet - Die am häufigsten verwendeten Facetten können oben in der Liste angeheftet werden. Die verbleibenden Facetten werden in *Sortiertyp* nach den angehefteten Facetten aufgeführt.
- Dynamische Facetten - Produktattribute, die von [Adobe AI](https://business.adobe.com/de/ai.html) am relevantesten für einen Produktsatz und eine Abfrage gefunden werden. Die Berechnung berücksichtigt die Attributmetadaten des gesamten Katalogs und bestimmt zum Zeitpunkt der Abfrage die relevantesten Facetten für die Abfrage.
- Preisfacetten - Rücksendung von Produkten nach Preisbereich. Geben Sie im Arbeitsbereich [*Einstellungen*](https://experienceleague.adobe.com/de/docs/commerce/optimizer/settings) die Anzahl der Auswahlen und den Intervallwert für jede Preisspanne an. Die Standardwerte sind 8 Auswahlen mit einem Intervallwert von 5. Es dauert etwa 15 Minuten, bis aktualisierte Einstellungen in der Storefront angezeigt werden.

## Facettenbeschriftungen

Facettenbeschriftungen können im Facettenarbeitsbereich [&#x200B; bearbeitet werden.](https://experienceleague.adobe.com/de/docs/commerce/optimizer/merchandising/facets/workspace)

## Sortiertyp

Alle für die Storefront gerenderten Facetten werden alphabetisch oder nach Anzahl sortiert.

| Sortiertyp | Beschreibung |
|--- |--- |
| Alphabetisch | In der Liste *Filter* der Storefront werden die Facetten alphabetisch sortiert. |
| Count | Facetten können auch nach der Anzahl der Werte sortiert werden, die pro Facette im aktuellen Satz zurückgegebener Produkte gefunden werden. |
