---
title: Katalogdaten vorbereiten
description: Planen Sie, wie Sie Produktdaten von Drittanbietern dem [!DNL Adobe Commerce Optimizer]-Katalog zuordnen, damit [!DNL Adobe Brand Visibility] eine hochwertige Anreicherung generieren kann.
role: Developer, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 3%
---
# Katalogdaten vorbereiten

[!DNL Adobe Brand Visibility] kann nur die von Ihnen gesendeten Daten verwenden. Ein vollständiger Katalog in [!DNL Adobe Commerce Optimizer] liefert eine bessere Anreicherung und hilft KI-Agenten, Produkte mit Kundenanfragen abzugleichen. Senden Sie so viele Produktdaten wie möglich, nicht nur die erforderlichen Felder.

## Zuordnen von drei Arten von Produktinformationen {#map-information}

KI-Agenten suchen nach drei Arten von Produktinformationen. Planen Sie Ihre Zuordnung, um jeden abzudecken:

| Art | Was es abdeckt | Beispiele | [!DNL Adobe Commerce Optimizer] Felder |
| --- | --- | --- | --- |
| Core | Grundlegende Fakten | Name, Preis, Verfügbarkeit, Beschreibung, Marke, Kategorie | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| Bedeutung und Absicht | Wie das Produkt ist und für wen es bestimmt ist | Zielgruppe, Material, Farbe, Passform, Pflege, Kompatibilität, Anwendungsfälle | `attributes` (ein pro Merkmal), `description` |
| Beziehungen | Zusammenhänge zwischen Produkten | Varianten, ähnliche Produkte, Zubehör, Bundles | `configurations`, `links`, `bundles` |

Beginnen Sie mit einem Gebietsschema und einem begrenzten Satz von Produkten in einer [!DNL Adobe Commerce Optimizer]-Sandbox und erweitern Sie dann.

<!-- TBD: The previous draft referenced a mapping worksheet in "Appendix A," which does not exist. Add the worksheet or a link to it. -->

## Organisieren von Katalogdaten mit [!DNL Adobe Commerce Optimizer] {#how-aco-organizes-data}

- Alle Produkt- und Preisdaten werden in einem Basiskatalog gespeichert.
- Jedes Produkt wird einmal pro Katalogquelle gesendet, identifiziert durch `source.locale`, z. B. `en-US`. Wenn Sie in mehreren Sprachen verkaufen, senden Sie eine Version jedes Produkts pro Gebietsschema.
- Definieren Sie vor dem Versand von Produkten die Attribute für jedes Gebietsschema, einschließlich Code, Kennzeichnung, Datentyp und Verhalten bei Suche und Auflistung.
- Kategorien, Preisbücher und Preise werden getrennt von Produkten gesendet.
- Katalogansichten und -richtlinien, die in der [!DNL Adobe Commerce Optimizer]-Benutzeroberfläche erstellt wurden, steuern, welche Katalogquelle, Ebenen und Teilmengen von Daten beim Lesen des Katalogs zurückgegeben werden.
- Die Aufnahme erfolgt asynchron. Die API akzeptiert Ihre Anfrage (`{"status": "ACCEPTED", "acceptedCount": n}`) und verarbeitet sie im Hintergrund. Verwenden Sie die Seite [!UICONTROL Data Sync], um zu bestätigen, dass die Daten eingegangen sind.

>[!IMPORTANT]
>
>Senden Sie Entitäten in dieser Reihenfolge: Attribute, Metadaten, Kategorien, Produkte, Preislisten und Preise. Referenzattribute und -kategorien von Produkten. Preise Referenzpreisbücher.

Weitere Informationen finden Sie in der Dokumentation zur [[!DNL Adobe Commerce Optimizer] Datenaufnahme-API](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api).

## Nächster Schritt {#next-step}

[Schritt 1: Aufnehmen des Katalogs](ingest-catalog.md)
