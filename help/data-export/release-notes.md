---
title: '[!DNL SaaS Data Export Extension] Versionshinweise'
description: Die neuesten Versionsinformationen für [!DNL Data Export Extension] für Adobe Commerce.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Services, Release Notes
recommendations: noCatalog
exl-id: 8ae51d3d-8c12-4607-b7e5-985033143a84
TQID: 'https://experienceleague.adobe.com/l3Z3-ncMTQ3j-4s6xL9X8ZYtlBHqzhBfMLc2jL4Kv6A'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: f87a3d1cd1e8c0923fcf2dc5a763a5c1da4f1251
workflow-type: tm+mt
source-wordcount: '3867'
ht-degree: 0%
---
# [!DNL SaaS Data Export Extension] Versionshinweise

In diesen Versionshinweisen werden die neuesten Versionen der Erweiterung [!DNL SaaS data export] beschrieben. Unterstützung wird für die aktuelle Hauptversion bereitgestellt. Versionshinweise für ältere Versionen werden als Referenz bereitgestellt.

Zu den Aktualisierungen gehören:

![Neue](../assets/new.svg) neue Funktionen
![Fehlerbehebung](../assets/fix.svg) Fehlerbehebungen und Verbesserungen
![Fehler](../assets/bug.svg) Bekannte Probleme

>[!NOTE]
>
>Die Erweiterung [!DNL SaaS data export] ist eine Sammlung von Modulen, die automatisch mit [!DNL Live Search], [!DNL Product Recommendations] und [!DNL Catalog Service] installiert wird. Sie können die auf Ihrem System installierte Version mithilfe von [!DNL Composer] überprüfen. In einigen Fällen empfiehlt es sich, ein Upgrade der Datenexporterweiterung auf dem System durchzuführen, um Fehlerbehebungen oder neue Funktionen zu erhalten, ohne die Commerce Service-Version zu aktualisieren.

## Versionen 2026 {#release-notes-2026}

### Version 103.6.4

_16. Dezember 2026_

![Korrektur](../assets/fix.svg) Es wurde eine Bedingung korrigiert, die dazu führte, dass die Kompilierung der Abhängigkeitsinjektion fehlschlug. <!--MDEE-1501-->

### Version 103.6.3

_9. Dezember 2026_

![Korrektur](../assets/fix.svg) Es besteht nun die Möglichkeit, benutzerdefinierte Kategorieattribute über den Administrator zu definieren und zu verwalten. <!--MDEE-1463-->
![Korrektur](../assets/fix.svg) der Preisgestaltung der Stufe, wenn verschiedene Rabatttypen angewendet werden. <!--MDEE-1494-->
![Fehlerbehebung](../assets/fix.svg) Fehlerbehebung bei Produktverfügbarkeitsaktualisierungen beim Wechsel der Lager. <!--MDEE-729-->

### Version 103.6.2

_4. Dezember 2026_

![Korrektur](../assets/fix.svg) **Die URL-Validierung für API-Anfragen wurde verbessert.** Mit dieser Fehlerbehebung wird das Risiko reduziert, dass Anmeldeinformationen unbeabsichtigten Zielen ausgesetzt sind. <!--MDEE-1495-->

### Version 103.6.1

_16. November 2026_

![Fehlerbehebung](../assets/fix.svg): Die Module `InventoryDataExporter` und `SaaSInventory` wurden entfernt. Infolgedessen werden einige Bestandsdaten nicht mehr exportiert. <!--MDEE-1482-->
![Fehlerbehebung](../assets/fix.svg) Entfernen veralteter Metapakete. <!--MDEE-1197-->

### Version 103.6.0

_21. Oktober 2026_

![Neue](../assets/new.svg) **Attribute in der Zusammenfassung der Produktüberprüfung**-Systemverwaltete Produktattribute für die Anzahl genehmigter Überprüfungen (`ac_review_count`) und die durchschnittliche Bewertung (`ac_rating_summary`) wurden hinzugefügt. Wenn die Synchronisierung der Überprüfungszusammenfassung aktiviert ist, werden diese Werte in den Katalog-Service exportiert, damit Storefronts Überprüfungszählungen und Sternebewertungen anzeigen können. <!--MDEE-1414-->

### Version 103.5.2

_19. Oktober 2026_

![Fehlerbehebung](../assets/fix.svg) **Konsistente Kategorienkennung**—Die Kategorienfeed-Identifizierung wurde mit der Kategorie-ID und dem Store-Ansichtscode in der [Catalog Service GraphQL-API für Storefront-Services](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/){page="_blank"} wiederhergestellt, die in Adobe Commerce as a Cloud Service, Adobe Commerce on Cloud und On-Premise unterstützt werden. Durch dieses Update wird verhindert, dass Kategorieverschiebungen Kategorien fälschlicherweise als gelöscht kennzeichnen. <!--MDEE-1473-->

![Korrigieren](../assets/fix.svg) **Zuverlässige Attributoptionverarbeitung in PHP 8.5**—Behandlung der Attributoptionenwerte wurde korrigiert, um Fehler beim Export von Produkt-Feeds zu verhindern, wenn Optionsbeschriftungen auf einen fehlenden Speicher verweisen. <!--MDEE-1472-->

![Korrektur](../assets/fix.svg) **Zuverlässige konfigurierbare Produktsynchronisierung in PHP 8.5**. Es wurde ein Problem behoben, bei dem Null-untergeordnete Attributwerte verhinderten, dass konfigurierbare Produkte korrekt synchronisiert wurden. <!--MDEE-1474-->

### Version 103.5.1

_14. Oktober 2026_

![Fehlerbehebung](../assets/fix.svg) **Der Attributtyp „Zahl“ ist jetzt beim Erstellen von Produktattributen in der Admin-Benutzeroberfläche verfügbar**. Dieses Attribut ermöglicht numerische Sortierung und Bereichsfilterung bei der Live-Suche. <!--MDEE-1416 -->

### Version 103.5.0

_13. Oktober 2026_

![Korrektur](../assets/fix.svg) **Präzise Attributsichtbarkeit in exportierten Metadaten**-Es wurde ein Problem behoben, bei dem das Feld für die Attributsichtbarkeit die Admin-Sichtbarkeitseinstellung anstelle der Storefront-Sichtbarkeitseinstellung exportierte. Connected Commerce-Services erhalten jetzt für jedes Attribut die richtige Sichtbarkeit. <!--MDEE-932-->

![Neu](../assets/new.svg) **Bereichsfilter für numerische Produktattribute**-Aktualisierte Produktattribute zur Unterstützung des Eingabetyps **Zahl**. Dieser Eingabetyp gilt für Attribute, die Dezimalwerte, einschließlich negativer Zahlen, speichern, ohne ein Währungssymbol anzuzeigen. Sie werden mit Metadaten exportiert, mit denen [!DNL Live Search] Facettenbereiche generieren kann, damit Käufer nach Messungen wie Betriebstemperatur filtern können. <!--MDEE-1416-->

![Korrektur](../assets/fix.svg) **Konsistente benutzerdefinierte Preisattributwerte**-Benutzerdefinierte Preisattributwerte werden jetzt mit zwei Dezimalstellen in die Standardwährung des Stores exportiert, sodass die Preisformatierung in der Storefront dem Preisdatenformat entspricht.<!--MDEE-1459-->

### Version 103.4.35

_17. September 2026_

![Fehlerbehebung](../assets/fix.svg) von Aktualisierungen zur Unterstützung der Adobe Commerce Optimizer-Integration mit Adobe Commerce.<!--MDEE-1464-->

### Version 103.4.34

_2. September 2026_

![Fehlerbehebung](../assets/fix.svg) von Aktualisierungen zur Unterstützung der Adobe Commerce Optimizer-Integration mit Adobe Commerce.<!--MDEE-1417-->

### Version 103.4.33

_1. September 2026_

![Fehlerbehebung](../assets/fix.svg) **Schnellere Neusynchronisierung für Kataloge mit mehreren Stores**-Die Feeds für Produkte und Kategorien filtern jetzt nach Store-Ansicht, bevor Daten extrahiert werden, anstatt jede Store-Ansicht zu extrahieren und die irrelevanten Ergebnisse anschließend zu verwerfen. Diese Aktualisierung verbessert die Resynchronisierungsleistung für Kataloge mit vielen Store-Ansichten erheblich, insbesondere bei Verwendung von Adobe Commerce Optimizer. <!--MDEE-1441-->

### Version 103.4.32

_25. August 2026_

![Neue](../assets/new.svg) **Anpassbare Optionen im Produkt-Feed**-Anpassbare Optionen des Produkts, wie Farbfelder, Größenauswahlen oder Personalisierungsfelder, werden jetzt als `customizable_options`-Produktattribut exportiert. Das -Attribut enthält den Titel jeder Option, ob sie erforderlich ist, und ihre verfügbaren Werte, damit verbundene Commerce-Services präzise anpassbare Optionsdaten in der Storefront anzeigen können. <!--MDEE-1029-->

![Fehler beheben](../assets/fix.svg) **Synchronisierung zuverlässiger Kategorieberechtigungen**-Es wurde ein Problem behoben, bei dem der Feed der Kategorieberechtigungen für Konfigurationen, denen eine Website-ID fehlt, nicht vollständig neu synchronisiert werden konnte, was zu Synchronisierungsfehlern führte. <!--MDEE-1411-->

### Version 103.4.31

_7. August 2026_

![Fehlerbehebung](../assets/fix.svg) **Unnötige Verarbeitung reduzieren**-Die SaaS-Datenexporterweiterung überspringt jetzt die Indizierung, um unnötige Verarbeitung zu reduzieren, wenn der Commerce Services-Connector nicht konfiguriert ist. <!--MDEE-1413-->
![Fehlerbehebung](../assets/fix.svg) Verwenden Sie keine row_id. <!--MDEE-830-->

### Version 103.4.30

_10. Juli 2026_

![Fehlerkorrektur](../assets/fix.svg) Der Feed-Status-Rasterfilter nach ID wurde auf der Seite „Synchronisierungsstatus für Daten-Feeds“ in der Commerce Admin behoben, sodass übereinstimmende Feed-Datensätze korrekt angezeigt werden, wenn Sie nach Feed-ID filtern. <!--MDEE-1396-->
![Neu](../assets/new.svg) hat dem Befehl `bin/magento saas:resync` eine Option `--force` hinzugefügt, um alle ausgewählten Daten-Feeds neu zu synchronisieren, selbst wenn sie bereits als synchronisiert angezeigt werden, was eine vollständige Neusynchronisierung und Wiederherstellung erleichtert. <!--MDEE-1334-->

### Version 103.4.29

_6. Juli 2026_

![Es wurde ein Problem behoben](../assets/fix.svg), bei dem die Reihenfolge der zugehörigen Produkt-Links, Upsell- und Crosssell-Produkt-Links im Produkt-Feed zwischen den Ausführungen variieren konnte, was dazu führte, dass unveränderte Produkte bei jeder `bin/magento saas:resync --feed products`-Ausführung erneut übermittelt wurden. Diese Links werden jetzt in einer konsistenten Reihenfolge exportiert, sodass Produkte erst dann neu synchronisiert werden, wenn sie sich tatsächlich ändern. <!--MDEE-1391-->
![Es wurde ein Problem behoben](../assets/fix.svg), bei dem der Preis-Feed für Websites in Zeitzonen hinter UTC (z. B. USA und Kanada) während der frühen Morgenstunden in UTC vollständige Basispreise anstelle von Katalogregelpreisen versendete. Die Katalogregel-Preise werden nun korrekt bereitgestellt, unabhängig von der Zeitzone einer Website. <!--MDEE-1401-->

### Version 103.4.28

_11. Juni 2026_

![Korrigieren](../assets/fix.svg) **Präzise Kategorie-URLs nach geplanten Updates**-Es wurde ein Problem behoben, bei dem geplante Änderungen an Kategorie-URLs doppelte oder veraltete Slugs in verbundenen Commerce-Services hinterlassen konnten. Links zur Kategoriennavigation und zur Produktkategorie zeigen jetzt nach Anwendung der Änderung die aktualisierte URL an.

### Version 103.4.27

_4. Juni 2026_

![Fehlerbehebung](../assets/fix.svg) **Bundle-Produkte bleiben nach gleichzeitigen Katalogaktualisierungen sichtbar**-Es wurde ein Problem behoben, bei dem Bundle-Produkte nicht in der Storefront angezeigt wurden, wenn konfigurierbare und Bundle-Produkte gleichzeitig aktualisiert wurden. Nach dem Upgrade von `magento/module-data-exporter` auf Version 103.4.27 wird der Produkt-Feed automatisch für die Neusynchronisierung geplant, um bestehende Inkonsistenzen bei den Bundle-Daten in [!DNL Catalog Service], [!DNL Live Search] und anderen verbundenen Commerce-Services zu korrigieren.
<!--MDEE-1379-->

### Version 103.4.26

_2. Juni 2026_

![Fehlerbehebung](../assets/fix.svg) **Produkt-Feed-Aktualisierungen nach Währungsänderungen**-Wenn Sie die Einstellungen für die Store-Währung ändern, werden die betroffenen Produkte jetzt erneut zum Export in die Warteschlange gestellt, sodass Live Search, Catalog Service, Produktempfehlungen und andere verbundene Commerce-Services aktualisierte Preise anzeigen. <!--MDEE-1376-->

![Korrektur](../assets/fix.svg) **Untergeordnete Kategorien spiegeln den deaktivierten übergeordneten Status wider**-Wenn Sie eine Kategorie der obersten Ebene deaktivieren, werden untergeordnete Kategorien jetzt als inaktiv exportiert, sodass verbundene Commerce-Services Produkte in diesen Kategorien nicht als auffindbar behandeln. <!--MDEE-1369-->

### Version 103.4.25

_19. Mai 2026_

![Fehlerbehebung](../assets/fix.svg) **Optimierte Bereinigung veralteter Feed-Daten**-Feed-Datensätze, die von gelöschten Entitäten zurückgelassen werden, werden jetzt effizienter entfernt, wodurch die Nutzung des Datenbankspeichers reduziert wird.<!--MDEE-1355-->

### Version 103.4.24

_5. Mai 2026_

![Fehlerbehebung](../assets/fix.svg) **Einfachere Fehlerbehebung aus Exportprotokollen**-Viele exportbezogene Fehler und Warnungen enthalten jetzt konsistente Protokollcodes. Diese Codes helfen Ihnen, Probleme beim Arbeiten mit Support oder Dokumentation schneller zu verfolgen. Weitere Informationen finden Sie in der [Referenz zu Log-Codes](troubleshooting/log-codes-reference.md).
<!--MDEE-1276-->

![Fehler beheben](../assets/fix.svg) **Automatische Neusynchronisierung, wenn sich Attributoptionsetiketten ändern**-Ändern von Produktattribut-Optionsbeschriftungen für eine Store-Ansicht (einschließlich Mehrfachauswahlattributen) stellt die betroffenen Produkte jetzt erneut in die Warteschlange für den Export, sodass Live Search, Product Recommendations, Catalog Service und andere verbundene Commerce-Services die aktualisierten Facetten- und Filterbeschriftungen in den Käuferansichten anzeigen. Zuvor konnten SaaS-Kataloge, die nur auf Bezeichnungen bearbeitet wurden, veraltete Formulierungen aufweisen, bis eine umfassendere Produktänderung eine Synchronisierung auslöste.
<!--MDEE-1337-->

![Korrigieren](../assets/fix.svg) **Zuverlässiger Status und Sichtbarkeit, wenn Daten zum Standardbereich fehlen**-Der Produktexport behandelt Lücken im Standard-Admin-Bereich, damit verbundene Services das richtige Aktivierungs-, Deaktivierungs- und Sichtbarkeitsverhalten erhalten. Store-spezifische Werte, die Sie festgelegt haben, haben weiterhin Vorrang.

<!--MDEE-1341-->

![Korrektur](../assets/fix.svg) **Katalogberechtigungen werden über mehrere Store-Gruppen hinweg berücksichtigt**-Bei komplexen Store-Setups bleiben zulässige Produkte für die richtigen Kundengruppen in der Live-Suche und in verwandten Erlebnissen auffindbar, anstatt ausgeblendet zu werden, wenn Berechtigungsregeln in Konflikt stehen.

<!--MDEE-1334-->

![Korrektur](../assets/fix.svg) **Klarere Warnung vor einem vollständigen Feed-Zurücksetzen**-Durch die Verwendung von `saas:resync` mit der Option `--cleanup-feed` wird jetzt erklärt, dass der Status des lokalen Exports zurückgesetzt wird und SaaS mit Ihrem Katalog nicht mehr synchron sind. Verwenden Sie diese Option nur für vollständige Neuaufbauten der Umgebung, nicht für die routinemäßige Fehlerbehebung.


### Version 103.4.23

_20. April 2026_

![Behebung](../assets/fix.svg) **Behobene SQL-Fehler beim Löschen statischer EAV-Attribute**-Das Plug-in ProductAttributeDelete generiert beim Löschen statischer EAV-Attribute keine SQL-Fehler mehr, was eine reibungslosere Attributverwaltung und eine verbesserte Systemzuverlässigkeit gewährleistet. <!--MDEE-1336-->
![Korrigieren](../assets/fix.svg) **Export von Kategoriepfaden nach Kategorieverschiebungen korrigieren**- Stellt sicher, dass der Kategorienfeed `url_path` korrekt aktualisiert, wenn eine Kategorie in ein anderes übergeordnetes Element verschoben wird, um fehlende oder veraltete Kategoriepfade in verbundenen Commerce-Services zu verhindern.<!--MDEE-1331-->
![Fehlerbehebung](../assets/fix.svg) **Verbesserte geplante Kategorieaktualisierungen für verwandte Produkte** Geplante Aktualisierungen der Kategorie-URLs wirken sich jetzt nur noch auf die beabsichtigten Kategorien aus, um die Datenintegrität zu wahren und unbeabsichtigte Änderungen an verwandten Produkten zu verhindern. Jetzt werden geplante Änderungen an Kategorie-URLs korrekt in exportierten Daten übernommen, sodass die Navigation in der Storefront und die verknüpften Services mit Ihrem aktuellen Katalog übereinstimmen.
<!--MDEE-1321-->

### Version 103.4.22

_13. April 2026_

![Fehlerbehebung](../assets/fix.svg) **Verbesserte Datensynchronisierung**

- Es wurde ein Problem behoben, bei dem gelöschte Produkte nicht ordnungsgemäß aus den verbundenen Commerce-Services entfernt wurden, wenn der Exportservice beim Löschen nicht verfügbar war. Wiederholungs- und Neusynchronisierungsvorgänge stellen jetzt sicher, dass gelöschte Produkte in SaaS korrekt angezeigt werden. <!--MDEE-1319-->
- Katalogentitäten (Produkte und Kategorien) können jetzt in verbundene Commerce-Services exportiert werden, auch wenn in der Admin Store-Ansicht Attributwerte fehlen. Dies verbessert die Kompatibilität mit Erweiterungen von Drittanbietern und reduziert Exportfehler aufgrund fehlender Standardwerte. <!--MDEE-1333-->

![Behebung](../assets/fix.svg) eines Fehlers auf der Seite „Status der Daten-Feed-Synchronisierung“, der auftreten konnte, wenn Feed-Datensätze unerwartete oder fehlende Daten enthielten. Das System kann nun problemlos mit solchen Fällen umgehen, wodurch die Stabilität verbessert und Abstürze verhindert werden. Wenn Sie den Adobe Commerce Optimizer-Connector zum Synchronisieren von Daten aus Adobe Commerce mit Adobe Commerce Optimizer verwenden, aktualisieren Sie zur Fehlerbehebung auf [Adobe Commerce Optimizer-Connector, Version 1.0.11](https://experienceleague.adobe.com/en/docs/commerce/aco-optimizer-connector/release-notes) oder höher.<!--MDEE-1327-->

### Version 103.4.21

_2. April 2026_

![Fehlerbehebung](../assets/fix.svg) **Verbesserte Zuverlässigkeit der manuellen Neusynchronisierung des Kategorienberechtigungs-Indexers**-Es wurde ein Problem behoben, bei dem das Ausführen von Indexern in einer bestimmten Reihenfolge dazu führen konnte, dass einige Produkte vorübergehend unsichtbar wurden. Das System erzwingt jetzt die richtige Reihenfolge und führt bei Bedarf automatisch eine vollständige Neusynchronisierung durch, sodass alle Produkte nach manuellen Neuindizierungsvorgängen sichtbar bleiben. <!--MDEE-1332-->

### Version 103.4.20

_5. März 2026_

![Korrektur](../assets/fix.svg) Es wurde die Kompatibilität mit zukünftigen PHP-Versionen sichergestellt, indem der Prozess des Produkt-Feed-Index aktualisiert wurde, um die veraltete Verwendung von null als Array-Offset zu vermeiden. Dies verbessert die Stabilität während der Indizierung.<!--MDEE-1306-->

![Fehlerkorrektur](../assets/fix.svg) Verbesserte Synchronisierung von Produkt-Feeds für Kategoriedaten. Wenn Sie jetzt eine Kategorie-URL in der Admin-Benutzeroberfläche von Commerce aktualisieren, wird der Produkt-Feed automatisch aktualisiert, um den neuen Kategoriepfad widerzuspiegeln. Es sind keine manuellen Aktionen erforderlich, und Ihre Produktsuchergebnisse sind nach einer Änderung der Kategorie-URL immer auf dem neuesten Stand.<!--MDEE-1294-->

### Version 103.4.19

_6. Februar 2026_

![Es wurde ein Problem behoben, bei dem der Befehl `di:compile` in PHP 8.5 fehlgeschlagen ist.](../assets/fix.svg) Der Kompilierungsprozess wird jetzt erfolgreich abgeschlossen, um die Kompatibilität mit der neuesten PHP-Version sicherzustellen.<!--MDEE-1299-->

### Version 103.4.18

_2. Februar 2026_

![Es wurde ein Problem behoben](../assets/fix.svg), bei dem Elementstapel während Aktualisierungen das zulässige Limit überschreiten konnten, was zu `items_limit_exceeded` Fehlern beim Synchronisieren von Daten mit [Commerce-Services](https://experienceleague.adobe.com/en/docs/commerce/user-guides/home) oder [Adobe Commerce Optimizer](https://experienceleague.adobe.com/en/docs/commerce/optimizer/setup/data-sync) führte. <!--MDEE-1264-->

![Fehlerbehebung](../assets/fix.svg) Verbesserte Zuverlässigkeit von Produktdatenexporten durch Hinzufügen von Logik zum Registrieren fehlgeschlagener Elemente während der Sammlung von Bundle-Produktoptionen. <!--CCSAAS-4458-->

### Version 103.4.17

_5. Januar 2026_

![Korrektur](../assets/fix.svg) Aktualisierung der Datenexporterweiterung (`magento/module-data-exporter`), um die nicht mehr erforderliche Abhängigkeit `magento/module-analytics` zu entfernen.<!--MDEE-1260-->

![Es wurde ein Problem behoben](../assets/fix.svg), bei dem beim Aktualisieren der Stufenpreise eines Produkts alte Werte nicht entfernt wurden, was zu doppelten oder veralteten Stufenpreiseinträgen führte. Jetzt werden nach Aktualisierungen nur noch die aktuellen Stufenpreise angezeigt. <!--MDEE-1157-->

![Fehlerbehebung](../assets/fix.svg) Es wurde ein Problem behoben, bei dem Produkte mit einem Preis von 0 $ oder 100 % Rabatt nicht als kostenlos in der Storefront angezeigt wurden. Die Preise für Storefront und Warenkorb sind jetzt konsistent. <!--MDEE-1159-->

![Behebung](../assets/fix.svg) Die Datenexporterweiterungen wurden mit Symfony 7.4 LTS-Kompatibilität ergänzt, um zukünftige Upgrades und Integrationen zu unterstützen. <!--MDEE-1272-->

## Ältere Versionen

### Version 103.4.16

_24. November 2025_

![Es wurde ein Problem behoben, bei dem bestimmte Indexer während des Setups oder Upgrades nicht in den `Update On Schedule`-Modus wechseln konnten, da in mehreren Indexern ActionInterface-Implementierungen fehlten.](../assets/fix.svg) Diese Fehlerbehebung stellt sicher, dass die Erweiterung erfolgreich installiert und aktualisiert wird, ohne dass Indexerfehler auftreten. <!--MDEE-1235-->

### Version 103.4.15

_22. Oktober 2025_

![Neu](../assets/new.svg) Unterstützung für die Erweiterung „Status der Daten-Feed-Synchronisierung“ zur Überwachung und Fehlerbehebung bei Datenübertragungen von [!DNL Adobe Commerce] zu verbundenen Services ([!DNL Catalog Service], [!DNL Live Search] und [!DNL Product Recommendations]) wurde hinzugefügt. Weitere Informationen zur Installation und Verwendung dieser Erweiterung finden Sie unter [Überwachung des Synchronisierungsstatus von Daten-Feeds](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status) im *Commerce-Administratorhandbuch*. <!--MDEE-954-->

### Version 103.4.14

_10. Oktober 2025_

![Fehlerkorrektur](../assets/fix.svg) Es wurde ein Problem behoben, bei dem der Vorgang [mview indexer](https://developer.adobe.com/commerce/php/development/components/indexing/#mview) fehlschlagen konnte, wenn die Tabelle `cde_product_overrides_feed_cl` fehlte. Die Fehlerbehebung stellt eine stabile Neuindizierung sicher und verhindert Auftragsfehler in Zusammenhang mit dieser Tabelle in Umgebungen mit mehreren Mandanten. <!--MDEE-1175-->

### Version 103.4.13

_24. September 2025_

![Es wurde ein Problem behoben](../assets/fix.svg), bei dem die Bearbeitung von Web-Konfigurationseinstellungen dazu führte, dass der Produkt-Feed-Index zurückgesetzt wurde. <!--MDEE-1154-->

![Es wurde ein Problem behoben, bei dem gebündelte Produktoptionen und Varianten mehrmals in der Antwort des Katalog-Services angezeigt wurden, insbesondere bei Produkten, die mehreren Stores oder Websites zugewiesen wurden.](../assets/fix.svg) Mit dieser Fehlerbehebung wird jede Bundle-Option/-Variante jetzt nur noch einmal pro Produkt zurückgegeben, wodurch eine genaue und konsistente Storefront-Anzeige sowohl für Händler als auch für Kunden gewährleistet ist. <!--MDEE-1167-->

### Version 103.4.12

_18. September 2025_

![Korrektur](../assets/fix.svg) Es wurde ein Problem behoben, bei dem auf der Produktdetailseite (PDP) keine Rabatte für Katalogpreisregeln angezeigt wurden, wenn die Preisgestaltung für Kundengruppen vorhanden war. Die PDP zeigt jetzt korrekt den niedrigsten Preis an.<!--MDEE-1158-->

### Version 103.4.11

_29. August 2025_

![Neu](../assets/new.svg) [!BADGE Nur PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."}
Es wurde Unterstützung für zusätzliche Produktattribute hinzugefügt, um Steuerklasse-, Attributsatz- und Bestandsdaten aus Commerce-Produktkonfigurationen im Produkt-Feed einzuschließen. Kunden, die diese Attribute in Produktexport-Feeds einbeziehen möchten, müssen das Modul Zusätzliche Produktattribute zu ihrem Adobe Commerce-Projekt hinzufügen. Siehe [Hinzufügen von Steuerklasse, Attributsatz und Inventarattributen](add-tax-attribute-set-inventory-attributes.md).<!--MDEE-1135-->

![Es wurde ein Problem behoben, das zu einer falschen Synchronisierung gelöschter Produktaktualisierungen führte, wenn während eines vollständigen Produktindex ein Fehler auftrat.](../assets/fix.svg) Jetzt werden alle Produktlöschungen korrekt synchronisiert, selbst wenn während des Indizierungsprozesses ein Fehler auftritt. <!--MDEE-1144-->

### Version 103.4.10

_18. August 2025_

![Es wurde ein Problem behoben, bei dem für einige dynamisch erstellte Attribute der falsche Typ (`text` statt `OBJECT`) zurückgegeben wurde. &#x200B;](../assets/fix.svg)Jetzt werden durchgängig die richtigen Typinformationen zurückgegeben, sodass keine manuellen Neusynchronisierungen oder Problemumgehungen mehr erforderlich sind.<!--MDEE-1131-->

![Fehlerkorrektur](../assets/fix.svg) Es wurde ein Problem behoben, bei dem die Erfassung von Produktdaten während partieller Synchronisierungen aufgrund von Fehlern im Lagerplatzanbieter fehlschlagen konnte. Diese Fehlerbehebung stellt sicher, dass Produktdaten zuverlässig exportiert werden und keine Produkt-IDs aufgrund von Fehlern im Zusammenhang mit LowStock übersprungen werden.<!--MDEE-1132-->

### Version 103.4.9

_13. August 2025_

![Fehlerkorrektur](../assets/fix.svg) Es wurde ein Problem behoben, bei dem Produktpreis-Feeds nicht neu generiert wurden, wenn ein Produkt gelöscht oder die Produkt-SKU geändert wurde.<!--MDEE-1125-->

![Korrektur](../assets/fix.svg) Die Verarbeitung von Produktaktualisierungen wurde verbessert, um sicherzustellen, dass Änderungen beim Aktualisieren eines neu erstellten Produkts mit derselben SKU wie ein zuvor gelöschtes Produkt korrekt widergespiegelt werden. Die Produktsynchronisierung verwendet jetzt korrekt aktualisierte Produkt-IDs, um einen genauen und zuverlässigen Datenexport sicherzustellen.<!--MDEE-1126-->

![Es wurde ein Problem behoben](../assets/fix.svg), bei dem der Katalog-Service veraltete Variantendaten für konfigurierbare Produkte zurückgeben konnte, indem sichergestellt wurde, dass Produktaktualisierungsereignisse nach dem Löschen von Attributen veröffentlicht wurden.<!--MDEE-1127-->

### Version 103.4.8

_6. August 2025_

![Neu](../assets/new.svg) Dem Feed „Preise“ wurden Stufenpreisinformationen hinzugefügt. <!--MDEE-1070-->

![Fehlerbehebung](../assets/fix.svg) Die Data Exporter-Erweiterung exportiert jetzt die Paketauswahlpreise für die Website korrekt, um sicherzustellen, dass die Storefront-Preise genaue Werte auf der Grundlage der Konfiguration „Katalogpreisbereich“ widerspiegeln.<!--MDEE-1115-->

![Fehlerbehebung](../assets/fix.svg) Zuvor wurden Produkte mit einem falschen `lowStock=true`-Status synchronisiert, wenn Inventory management (Multi-Source-Inventory management) mit Schwellenwertkonfiguration verwendet wurde. Dieses Problem wurde behoben, um genaue Berichte über niedrige Lagerbestände sicherzustellen.<!--MDEE-1113-->

### Version 103.4.7

_22. Juli 2025_

![Korrektur](../assets/fix.svg) Veraltete Tabellen wurden entfernt, in denen Kategorieberechtigungen für Produkte gespeichert waren. <!--MDEE-1065-->

### Version 103.4.6

_20. Juni 2025_

![Fehlerbehebung](../assets/fix.svg) Exportieren Sie herunterladbare Adobe Commerce-Produktdaten mithilfe des Attributs `ac_downloadable` zur Verwendung mit Adobe Commerce Optimizer. <!--MDEE-1043-->

![Fehlerbehebung bei kritischen Installationsfehlern in &#x200B;](../assets/fix.svg) für Adobe Commerce Version 2.4.4. <!--MDEE-1074-->

### Version 103.4.5

_27. Mai 2025_

Der ![neue](../assets/new.svg) SaaS-Datenexport unterstützt jetzt den Adobe Commerce-`giftcard`-Produkttyp. Im Daten-Feed werden Geschenkkartenprodukte als einfache Produkte mit dem Produktattributtyp `ac_giftcard` exportiert. <!--MDEE-1042-->

![Fehlerbehebung](../assets/fix.svg) Verbesserte Fehlerberichterstattung beim Datenexport. Die Protokolle enthalten jetzt detailliertere Fehlermeldungen, einschließlich originaler technischer Details, um das Debugging und die Verfolgung von Fehlern zu vereinfachen. <!--MDEE-1064-->

### Version 103.4.4

_15. Mai 2025_

![Neu](../assets/new.svg) hat eine Warnmeldung hinzugefügt, die angezeigt wird, wenn das Argument `cleanup-feed` zum CLI-Befehl `saas:resync` hinzugefügt wird. Die Option `--cleanup-feed` sollte vorsichtig und nur in bestimmten Szenarien wie nach der Umgebungsbereinigung oder mit der Option `--dry-run` verwendet werden. Die Verwendung in anderen Fällen kann zu Datenverlust und Synchronisationsproblemen führen. <!--MDEE-1047-->

![Fehlerbehebung](../assets/fix.svg): `x-request-id` wurde aus der Server-Antwort hinzugefügt, um die Rückverfolgbarkeit zu verbessern. <!--MDEE-1041-->

![Fehlerkorrektur](../assets/fix.svg) Es wurde ein Problem behoben, bei dem der Synchronisierungsstatus nicht für den gesamten Feed-Batch gespeichert wurde, was zu einer unnötigen Neusynchronisierung führte. <!--MDEE-1049-->

![Es wurde ein Problem behoben](../assets/fix.svg), bei dem alle Feeds im Feed-Batch während der Synchronisierung übersprungen wurden, wenn ein Feed einen Fehler enthielt. <!--MDEE-976-->

![Korrektur](../assets/fix.svg) Unterstützung für Dimensionen im Kategorienberechtigungs-Indexer wurde hinzugefügt. <!--MDEE-654-->

### Version 103.4.3

_22. April 2025_

![Fehlerkorrektur](../assets/fix.svg) Es wurde ein Problem behoben, bei dem Produkte während des Datenexports aufgrund fehlender EAV-Attribute übersprungen wurden. <!--MDEE-970-->

### Version 103.4.2

_16. April 2025_

![Fehlerbehebung](../assets/fix.svg) Es wurde die Möglichkeit hinzugefügt, Entitäts-Payloads in `saas-export.log` zu erfassen, wenn die Testresynchronisierung mithilfe des Befehls `saas:resync --dry-run` mit der Umgebungsvariablen `EXPORTER_EXTENDED_LOG=1` ausgeführt wird. <!--MDEE-1023-->

### Version 103.4.1

_10. April 2025_

![Fehlerbehebung](../assets/fix.svg) hat QueryXml-Cache-Schlüsseln ein Präfix hinzugefügt, um Namenskonflikte mit anderen Modulen zu verhindern. <!--MDEE-1019-->

### Version 103.4.0

_31. März 2025_

![Fehlerbehebung](../assets/fix.svg) Der Feed „Produkt überschreiben“ sendet keine Berechtigungen mehr, wenn das Produkt keiner Kategorie zugewiesen ist.<!--MDEE-449-->

### Version 103.3.21

_11. März 2025_

![Neue](../assets/new.svg) Funktion wurde hinzugefügt, um `products`-, `productOverrides`- und `productAttributes`-Feeds basierend auf einer angegebenen Liste von Produkt-SKUs teilweise zu synchronisieren. Verwenden Sie die neue Funktion, indem Sie die Option `--by-ids` zum Befehl „CLI neu synchronisieren“ hinzufügen: <!--MDEE-606-->

```shell
bin/magento saas:resync --feed=<FEED_NAME> --by-ids='<SKU1>,<SKU2>,<SKU3>'
```

![Korrektur](../assets/fix.svg) Reduzierte potenzielle Kompatibilitätsprobleme mit PHP 8.4, indem veraltete Funktionen behandelt wurden. <!--MDEE-1002-->

### Version 103.3.20

_28. Februar 2025_

![Behebung](../assets/fix.svg) von nicht nachvollziehbaren `BulkException` Fehlern in `cron.log` durch Verbesserung der Fehlermeldung im Zusammenhang mit Cron-Auftragsfehlern beim Katalogdatenexport.<!--MDEE-966-->

![Korrektur](../assets/fix.svg) Verbesserte Leistung des Prozesses der Neusynchronisierung von Produkten auf Instanzen mit einer hohen Anzahl von Store-Ansichten. <!--MDEE-974-->

### Version 103.3.19

_13. Februar 2025_

![Korrektur](../assets/fix.svg) Die Datenexporterweiterung wurde aktualisiert, um die Erweiterbarkeit von Feeds zu verbessern. <!--MDEE-936-->

![Fehlerbehebung](../assets/fix.svg) Der Datenexportprozessor überprüft jetzt den Indexerstatus vor einer vollständigen Neusynchronisierung, um einen versehentlichen Datenverlust in der Feed-Tabelle zu vermeiden.

### Version 103.3.18

_28. Januar 2025_

![Fehlerkorrektur](../assets/fix.svg) Staging-Aktualisierungen für Produkt- und Kategorienentitäten werden jetzt bei Aktualisierungen von Datenexportdaten korrekt ausgelöst.<!--MDEE-963-->

### Version 103.3.17

_20. Januar 2025_

![Korrektur](../assets/fix.svg) Hinzugefügte Kompatibilität für PHP 8.4. <!--MDEE-941-->

### Version 103.3.16

_6. Januar 2025_

![Fix](../assets/fix.svg) Optionswerte können für konfigurierbare Produkte für mehrere Store-Ansichten leer sein. <!--MDEE-926-->

### Version 103.3.15

_12. Dezember 2024_

![Fehlerbehebung](../assets/fix.svg) hat einen stabilen Betrieb der Integrationstests bei älteren Konfigurationen gewährleistet. <!--MDEE-869-->

![Fehlerbehebung](../assets/fix.svg) Beenden der Übertragung unnötiger Attributoptionen. <!--MDEE-882-->

![Behebung](../assets/fix.svg) Die Fehlermeldung, die an das Datenexportprotokoll gesendet wurde, wenn die Datenserialisierung fehlschlägt, wurde behoben. <!--MDEE-913-->

![Korrektur](../assets/fix.svg) erhöhte die Zuverlässigkeit einfacher Produktaktualisierungen durch zusätzliche Testabdeckung. <!--MDEE-886-->

### Version 103.3.14

_8. Oktober 2024_

![Fehlerbehebung](../assets/fix.svg) Der Exporter-Indexer behält jetzt den richtigen Status für abhängige Indexer. Zuvor wurden diese Indizes fälschlicherweise ungültig gemacht und erforderten zusätzliche Prüfungen und Validierungen, die die Indizierungsleistung verlangsamten. <!--MDEE-866-->

### Version 103.3.13

_1. Oktober 2024_

![Korrektur](../assets/fix.svg) Verbesserte Leistung des Datensynchronisierungsprozesses durch Hinzufügen eines lokalen Cache für Attributoptionendaten.<!--MDEE-864-->

### Version 103.3.12

_25. September 2024_

![Es wurde ein Problem behoben, durch das die Synchronisierungszeit für einfache und virtuelle Produkte verlängert wurde.](../assets/fix.svg) <!--MDEE-861-->

### Version 103.3.11

_9. September 2024_

![Fehlerbehebung](../assets/fix.svg) Der Datenexportdienst sendet jetzt Sonderpreisdaten für Bundle-Produkte als Prozentsatz, um ein vorheriges Problem zu korrigieren, bei dem es als Endpreis gesendet wurde. <!--MDEE-854-->

![Korrektur](../assets/fix.svg) Aktualisierung der Monolog-Implementierung zur Kompatibilität mit Monolog 3. <!--MDEE-858-->

### Version 103.3.10

_26. August 2024_

![Fehlerbehebung](../assets/fix.svg) Es wurde eine mehrfache storeview-Filterung für den Feed für benutzerdefinierte Produktoptionen behoben. <!--MDEE-842-->

![Fehlerbehebung](../assets/fix.svg) Ungültige Feeds werden erst dann erneut übermittelt, wenn sich der Hash-Wert des Feeds geändert hat.<!--MDEE-848-->

### Version 103.3.9

_22. Juli 2024_

![Fehlerbehebung](../assets/fix.svg) Wenn eine Entität gelöscht wird, wird die Markierung `deleted` jetzt für die Scoping-Service-Feeds für die Website (`scopesWebsite`) und die Kundengruppe (`scopesCustomerGroup`) übernommen.<!--MDEE-839-->

### Version 103.3.8

_17. Juli 2024_

![Fehlerbehebung](../assets/fix.svg) Deaktivierte Konfigurationsoptionen werden nicht mehr als aktive Optionen exportiert.<!--MDEE-812-->

![Fehlerbehebung](../assets/fix.svg) Optionen und Werte werden jetzt für ein konfigurierbares Produkt aktualisiert, wenn Änderungen an einem untergeordneten Produkt vorgenommen werden. <!--MDEE-835-->

![Neu](../assets/new.svg) Es wurde die Möglichkeit hinzugefügt, zusätzliche Systemattributdaten in den Feed für Produktattribute aufzunehmen.

### Version 103.3.7

_25. Juni 2024_

![Fehlerkorrektur](../assets/fix.svg): Unnötige Abhängigkeiten wurden aus dem InventoryDataExporter-Modul entfernt.

![Korrektur](../assets/fix.svg) Erforderliche Versionen für im CatalogInventoryDataExporter-Modul enthaltene Inventarmodule wurden geändert, um Adobe Commerce Version 2.4.4 zu unterstützen.

### Version 103.3.6

_20. Juni 2024_

![Behebung](../assets/fix.svg) Es wurden Deadlocks behoben, die während der Feed-Neuindizierung im Multi-Thread-Modus aufgetreten waren. Abfragen sind jetzt in Einfüge- und Aktualisierungsvorgänge unterteilt.

![Korrektur](../assets/fix.svg) Die Preisabfrage für große Kataloge mit vielen Websites wurde optimiert.

![Neu](../assets/new.svg) Es wurde eine Wiederholungslogik hinzugefügt, um fehlgeschlagene Transaktionen erneut auszuführen, wenn Deadlocks auftreten.

### Version 103.3.5

_5. Juni 2024_

![Korrigieren](../assets/fix.svg) Sie die Abhängigkeit für die neueste kompatible Datenexportversion für das gemeinsame SaaS-Modul.

![Fehlerbehebung](../assets/fix.svg) hat `ScopeConfig` Instanz durch `ServiceConfigInterface` ersetzt, um verschiedene Service-Konfigurationen zu unterstützen.

### Version 103.3.4

_31. Mai 2024_

![Fehlerbehebung](../assets/fix.svg) Es wurde Unterstützung für die Datenübertragungs-Auditprotokollierung hinzugefügt, indem ein Mechanismus hinzugefügt wurde, um jedes Mal, wenn Daten von der Commerce-Instanz an einen Commerce-Service übertragen werden, ein `data_sent_outside`-Ereignis zu senden. <!--MDEE-785-->

### Version 103.3.3

_21. Mai 2024_

Der ![neue](../assets/new.svg) SaaS-Datenexport speichert jetzt Entitäts-Attribut-Wert(EAV)-Attribute für die Attributmetadatenabfrage zwischen.

![Es wurde ein Problem behoben, bei dem der Feed `InventoryStockStatus` beim erneuten Versuch nicht gespeichert wurde, wenn das Produkt gelöscht wurde.](../assets/fix.svg)

### Version 103.3.2

_14. Mai 2024_

![Es wurde ein Problem behoben, bei dem das Feld `modifiedAt` in entfernten Entitäts-Feeds fehlte.](../assets/fix.svg)

### Version 103.3.1

_8. Mai 2024_

![Es wurde ein Problem behoben](../assets/fix.svg), das dazu führte, dass bei der Neuindizierung von Produkt-Feeds bei der Installation von Page Builder eine `Invalid Template File`-Nachricht angezeigt wurde.

### Version 103.3.0

_30. April 2024_

![Neu](../assets/new.svg) Migrierte Feed-Tabellen für den sofortigen Export in die einheitliche Struktur:
`id`, `source_entity_id`, `feed_id`, `modified_at`, `is_deleted`, `status`, `feed_data`, `feed_hash`, `errors`

![Neu](../assets/new.svg) Migrierte Katalog- und Inventar-Feeds in die Sofortexportlösung.

![Neu](../assets/new.svg) Umbenannte Cron-Jobs für den sofortigen Export nach `*_feed_resend_failed_items`.

![Neu](../assets/new.svg) Umbenannte sofortige Export-Feeds, Indexeransichts-IDs und Änderungsprotokolltabellen.

- Feed-Tabellen (und Indexeransichts-IDs):

  - `catalog_data_exporter_products` -> `cde_products_feed`
  - `catalog_data_exporter_product_attributes` -> `cde_product_attributes_feed`
  - `catalog_data_exporter_categories` -> `cde_categories_feed`
  - `catalog_data_exporter_product_prices` -> `cde_product_prices_feed`
  - `catalog_data_exporter_product_variants` -> `cde_product_variants_feed`
  - `inventory_data_exporter_stock_status` -> `inventory_data_exporter_stock_status_feed`

- Namen der Protokolltabelle ändern - folgt demselben Benennungsmuster wie die Feed-Tabellen, aber durch Ändern der Protokolltabellennamen wird ein Suffix `_cl` hinzugefügt. Beispiel: `catalog_data_exporter_products_cl`-> `cde-products_feed_cl`

Wenn Sie über benutzerdefinierten Code verfügen, der auf eine dieser Entitäten verweist, aktualisieren Sie die Verweise mit den neuen Namen, um sicherzustellen, dass Ihr Code weiterhin ordnungsgemäß funktioniert.

![Korrigieren](../assets/fix.svg) Sie das Feld `modified_at` in den Feed-Daten nur für Feeds, für die es erforderlich ist.

![Fehlerbehebung](../assets/fix.svg) Ändern Sie die Abfrage `productAttributes`, um nur Produktattribute abzurufen.

### Version 103.2.6

_23. April 2024_

![Fehlerkorrektur](../assets/fix.svg) Es wurde ein Problem behoben, durch das Feeds nicht neu indiziert werden konnten, wenn Tabellen ein Präfix hatten.

### Version 103.2.5

_19. April 2024_

![Korrektur](../assets/fix.svg) hat die Preisabfrage optimiert.

### Version 103.2.4

_12. April 2024_

![Korrektur](../assets/fix.svg) Es wurde ein falscher Lagerstatus behoben, der für ein Produkt angezeigt wurde, wenn Commerce Inventory management aktiviert ist.

### Version 103.2.3

_3. April 2024_

![Fix](../assets/fix.svg) Feste Sonderpreise auf Website-Ebene.

![Korrigieren](../assets/fix.svg) Hinzugefügter Mutex für alle Feeds, die verarbeitet werden.

### Version 103.2.2

_14. März 2024_

![Korrektur](../assets/fix.svg) Verbesserte Strategie für Feeds-Batching für große Kataloge. Die Tabelle Batches ist jetzt mit einer begrenzten Anzahl von IDs gefüllt, um die Speichernutzung zu reduzieren.

![Fehlerbehebung](../assets/fix.svg) beseitigt die Abhängigkeit von CommerceInventoryDataExporter von MSI-Modulen.

![Fehlerbehebung](../assets/fix.svg) Verbesserte `commerce-data-exporter` Protokolle, um weitere Informationen zu erfassen und nach verschiedenen Exportphasen zu organisieren.

### Version 103.2.1

_5. März 2024_

- Aktualisierte Version veröffentlicht.

### Version 103.2.0

_21. Februar 2024_

- Multi-Thread-Datensynchronisation für Produkte und Preise hinzugefügt.



