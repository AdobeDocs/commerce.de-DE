---
title: Versionshinweise zur AEM Assets-Integration
description: Informationen zu allen AEM Assets-Integrationsversionen finden Sie in den Versionshinweisen .
feature: CMS, Media, Release Notes
exl-id: 0d639565-812f-481a-afd6-6e6fa54ed70e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 9c8173bb695ca408e0a128ab7315b837cf026fa5
workflow-type: tm+mt
source-wordcount: '2059'
ht-degree: 0%
---
# Versionshinweise zur AEM Assets-Integration

Diese Versionshinweise beschreiben alle Versionen für die AEM Assets-Integration und umfassen:

![Neue](../assets/new.svg) neue Funktionen
![Problem behoben](../assets/fix.svg) Fehlerbehebungen und Verbesserungen
![Bekanntes Problem](../assets/bug.svg) Bekannte Probleme

Informationen zu Funktionsänderungen und -korrekturen, die außerhalb der regulären Funktionsveröffentlichungsversion veröffentlicht wurden, finden Sie in den Abschnitten _Gehostete Service-Updates_.

Weitere Informationen zu kommenden Versionen, zum Produkt-Support und dazu, welche Adobe Commerce-Versionen die AEM Assets-Integrationserweiterung unterstützen, finden Sie in den Themen zum Adobe Commerce [Versionsplan](https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/schedule) und [Produktverfügbarkeit](https://experienceleague.adobe.com/en/docs/commerce-operations/release/product-availability).

## Gehostete Service-Aktualisierungen

In diesen Versionshinweisen werden Funktionsänderungen und -korrekturen beschrieben, die außerhalb der regulären Funktionsversionen für den gehosteten Service stattfanden und veröffentlicht wurden.

+++Gehostete Service-Aktualisierungen

_11. September 2025_

![Neues Problem](../assets/new.svg) aktualisierte die [benutzerdefinierten automatischen Abgleichs](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}-Endpunkte mit einem neuen `asset_matches`-Attribut.

_11. Februar 2025_

![Neues Problem](../assets/new.svg) Jetzt können Händler Bilder für Produkte und Kategorien synchronisieren.

+++

## v1.4.13

_14. Dezember 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.6 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1368 --> Es wurde ein Problem behoben, bei dem das Löschen eines Bildes aus [!DNL AEM Assets] es nicht aus [!DNL Catalog Service] entfernte, wenn dem Bild keine Bildrolle zugewiesen war. Diese Löschungen werden jetzt mit [!DNL Catalog Service] synchronisiert, sodass das Bild nicht mehr in der Storefront angezeigt wird.

## v1.4.12

_28. Oktober 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.6 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1335 --> Die Handhabung von Kategoriebildern beim Wechsel zwischen der Eigentümerschaft von Visualisierungen zwischen Adobe Commerce und AEM Assets wurde behoben. AEM-Asset-Auswahlen werden jetzt in einem dedizierten `asset_role_image`-Attribut gespeichert, sodass sie bei Eigentümeränderungen erhalten bleiben. Beim Lesen und Exportieren von Kategoriebildern wird der AEM-Wert für die Asset-Rolle verwendet, wenn AEM Assets für die Visualisierung verantwortlich ist, einschließlich für die Store-Ansicht spezifischer Werte beim Export. Vorhandene HTTP/HTTPS-URLs für die Bereitstellung von AEM-Assets im Kategorieattribut `image` werden in das neue Attribut migriert, ohne vorhandene Werte für die Asset-Rolle zu überschreiben.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- Issue ACAP-2180 -->. Das Feld für die GraphQL `asset_role_image` der Kategorie wurde korrigiert, sodass `null` zurückgegeben wurde, wenn Adobe Commerce für die Visualisierung verantwortlich ist, und der Wert für die Asset-Rolle der Kategorie, wenn AEM Assets für die Visualisierung verantwortlich ist.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-2180 --> Es wurde ein Problem behoben, bei dem AEM Asset-Rollen im Produkt-Feed nicht korrekt exportiert wurden. Jetzt werden AEM-Asset-Rollen korrekt exportiert.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1338 -->. Paketabhängigkeiten wurden aktualisiert, einschließlich der Wiederherstellung expliziter Anforderungen für Adobe IMS, Commerce Eventing und Services-ID-Pakete und des Entfernens der expliziten `magento/framework`-Anforderung.

## v1.4.9

_7. Oktober 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue CCSAAS-5562 --> Es wurde ein zeitweiliges Problem behoben, bei dem beim Erstellen einer Kategorie in der Admin der Fehler `Deprecated Functionality` angezeigt wurde, da `null` als Array-Offset verwendet wurde. Jetzt wird das Formular **Neue Kategorie** ohne den Hinweis auf veraltete Komponenten geladen, und Kategorien können erfolgreich erstellt werden.

## v1.4.8

_5. Oktober 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1339 --> Es wurde ein Problem behoben, bei dem Kategoriebilder aus AEM Assets nicht in den Katalog exportiert oder in GraphQL-Antworten zurückgegeben wurden, wenn AEM Assets Visualisierungseigentümer war. Um das Bild zu exportieren, weisen Sie das AEM-Asset nach dem Anwenden der Fehlerbehebung der Kategorie neu zu.

## v1.4.7

_18. September 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1317 --> Es wurde ein Problem behoben, bei dem beim Speichern der **[!UICONTROL AEM Assets Integration]**-Konfiguration, einschließlich des `workspace.json`-Uploads, mit aktiviertem `Commerce Async Config Save` (in Adobe Commerce 2.4.7 eingeführt) der Mandant nicht bei ARES registriert oder aktualisiert werden konnte. Die Konfiguration schien erfolgreich gespeichert zu werden, aber die OAuth-Werte von App Builder blieben unverändert. Hochgeladene Anmeldedaten werden nun vom asynchronen Verbraucher korrekt verarbeitet.

>[!IMPORTANT]
>
>Wenn Sie einen benutzerdefinierten Matcher mit aktiviertem Speichern der asynchronen Konfiguration verwenden, laden Sie Ihre `workspace.json`-Datei nach dem Upgrade erneut hoch. Anweisungen finden Sie unter [Async Config Save](synchronize/custom-match.md#async-config-save).

## v1.4.6

_8. September 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg)<!-- Issue ACAP-1272 --> Benutzerdefinierte AEM-Bildrollen werden jetzt während der Synchronisierung beibehalten. Benutzerdefinierte Werte im Metadatenfeld von AEM `commerce:roles` werden zusätzlich zu den vier Standardrollen (`image`, `small_image`, `thumbnail` und `swatch_image`) aufgenommen und den Mediensammlungsdaten des Commerce-Produkts zugeordnet. Weitere Informationen finden Sie unter [Benutzerdefinierte automatische Zuordnung](synchronize/custom-match.md).

![Neues Problem](../assets/new.svg)<!-- Issue ACAP-1272 --> Adobe Commerce kann jetzt asynchron nach Updates der AEM Assets-Integrationserweiterung suchen und Administratoren im Admin benachrichtigen, wenn eine neue Version verfügbar ist. Administratoren können mit `bin/magento aem:assets:check-update` auch eine manuelle Prüfung durchführen. Weitere Informationen finden Sie unter [Nach Erweiterungs-Updates suchen](get-started/check-for-updates.md).

## v1.4.5

_3. August 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1321 --> Es wurde ein Problem mit der Abwärtskompatibilität bei der Sichtbarkeit von Assets in der Store-Ansicht behoben. Vorhandene Asset-Synchronisierungsanfragen, die keine ausgeblendeten Speicheransichten angeben, funktionieren weiterhin ohne Änderungen.

## v1.4.4

_30. Juli 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg) Jetzt können Händler bestimmte Store-Ansichten für ein AEM-Asset ausblenden. Wenn AEM Assets ein Bild für eine oder mehrere Store-Ansichten als ausgeblendet markiert, schließt Commerce dieses Bild in diesen Store-Ansichten aus der Storefront aus. Die Admin-Produktmediensammlung enthält jetzt ein Feld **[!UICONTROL Store View Visibility]**, das anzeigt, in welchen Store-Ansichten das Bild ausgeblendet wird. <!-- Issue ACAP-1308 -->

![Problem behoben](../assets/fix.svg) Es wurde ein Problem behoben, bei dem das Page Builder-Integrationspaket fälschlicherweise das Paket `magento/module-page-builder` benötigte, wodurch verhindert wurde, dass das Paket unabhängig installiert wurde.

## v1.4.2

_10. Juli 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg) Es wurde ein Problem behoben, bei dem Asset-Rollenattribute (Bild, kleines Bild, Miniaturansicht und Farbfeld-Bild) leere Werte auf Store-Ansichtsebene ansammeln konnten, was dazu führte, dass Bilder in nicht standardmäßigen Store-Ansichten fehlten. Diese Attribute haben nun einen globalen Umfang und vorhandene leere Speicheransichtszeilen werden entfernt, sodass Bilder korrekt von der standardmäßigen Speicheransicht erben. <!-- Issue ACCS-1401 -->

## v1.4.1

_15. Juni 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg) Es wurde ein Problem behoben, bei dem die Abschnittsüberschrift **[!UICONTROL OBSERVABILITY]** bei aktivierter AEM Assets-Integration im Menü Admin **[!UICONTROL System]** fehlte, sodass der Link **[!UICONTROL Subscription List]** ohne Überschrift angezeigt wurde. <!-- Issue ACAP-1302 -->

![Problem behoben](../assets/fix.svg) Es wurde ein Problem behoben, bei dem beim Speichern der AEM Assets-Integrationskonfiguration in Instanzen, in denen die Dynamic Media Open API nicht aktiviert ist, eine PHP-Rohwarnung anstelle einer klaren Meldung angezeigt wurde. Jetzt wird eine klare, allgemeine Fehlermeldung angezeigt. <!-- ACAP-1298 -->

## v1.4.0

_12. Juni 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg)<!-- Issue ACAP-1101 --> Verbesserte Gesamtstabilität und Leistung bei der Ereignisverarbeitung durch Batch-Asset-Aktualisierungsaufrufe.

## v1.3.7

_2. Juni 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg)<!-- Issue ACAP-1246 --> Die Commerce-Administratorin bzw. der -Administrator enthält eine Asset-orientierte [!UICONTROL Sync Status]-Liste zum Suchen, Filtern, Sortieren und Überprüfen synchronisierter AEM Assets-Assets nach Asset-Attributen anstelle von Produktzuordnungen. Siehe [Anzeigen des AEM Assets-Synchronisierungsstatus](get-started/sync-status.md){target=_blank}.

## v1.3.6

_14. Mai 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg)<!-- Issue ACAP-1268 --> Wenn Bilder oder Assets aus AEM in eine Mediensammlung eines Commerce-Produkts importiert werden, wird Alternativtext jetzt im Rahmen der Synchronisierung übernommen. Alt-Text kann für jede Store-Ansicht in AEM Assets festgelegt werden. Siehe [Lokalisierten ALT-Text in AEM Assets-Metadaten](metadata.md#localized-alt-text-in-aem-assets-metadata){target=_blank}.

## v1.3.5

_1. April 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1223 --> Es wurde ein Problem behoben, bei dem doppelte Sätze von Produktbildrollen in der Admin-Liste für konfigurierbare Produkte erschienen sind.

![Problem behoben](../assets/fix.svg)<!-- Issue CCSAAS-4769 --> Es wurde ein Problem in `UpdateAssetImageRolesDataPatch` behoben, das zu einer Verletzung der Integritätsbeschränkung während Upgrades oder Daten-Patches führte.

## v1.3.4

_11. März 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg)<!-- Issue PAY-1041 --> Unterstützung für Adobe Commerce 2.4.9-beta1 und PHP 8.5 hinzugefügt.

![Neues Problem](../assets/new.svg)<!-- Issue ACCS-169 --> Die Felder **[!UICONTROL Program ID]**, **[!UICONTROL Environment ID]** und [**[!UICONTROL Domain mapping]**](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/domain-mappings/add-domain-mapping){target=_blank} werden jetzt basierend auf der IMS-Sitzung [&#x200B; des Benutzers automatisch als Dropdown-Listen ausgefüllt](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/permissions#user-permissions-and-ims){target=_blank}.

## v1.2.14

_13. Februar 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACCS-171 --> Es wurde ein [benutzerdefinierter Matcher](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match) behoben, bei dem im Dropdown-Menü „Laufzeitaktionen“ nach dem Neuladen der Seite nicht gespeicherte Arbeitsbereichsdaten angezeigt wurden.

## v1.2.13

_10. Februar 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg)<!-- Issue ACCS-171 --> hat ein Feld **[!UICONTROL Adobe I/O Workspace Configuration]** hinzugefügt, das die Einrichtung des [benutzerdefinierten Abgleichs](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} vereinfacht. Händler können jetzt ihre App Builder-`workspace.json`-Datei hochladen, um automatisch OAuth-Anmeldeinformationen und Laufzeitaktionsendpunkte zu füllen.

## v1.2.12

_29. Januar 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1206 --> Es wurde ein Problem behoben, bei dem veraltete `no_selection`-Werte in benutzerdefinierten Attributen für Asset-Rollen während der Asset-Synchronisierung nicht entfernt wurden, was dazu führte, dass einige Bilder in Edge Delivery Services nicht korrekt angezeigt wurden.

## v1.2.11

_15. Januar 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1180 -->. Die Produktbearbeitungsseite wurde verbessert, indem Dateigröße und -abmessungen für AEM-Assets ausgeblendet wurden, da sie vom CDN dynamisch optimiert werden. Jetzt werden Seiten korrekt vorab gerendert, wenn die AEM Assets-Integration aktiviert ist.

## v1.2.10

_12. Januar 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1178 --> Es wurde ein Problem behoben, bei dem benutzerdefinierte Produktattribute nicht über die REST-API aktualisiert werden konnten, wenn das Produkt ein Bild hatte und die AEM Assets-Integration aktiviert war. Jetzt werden benutzerdefinierte Produktattribute korrekt über die REST-API aktualisiert.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1172 --> Es wurde ein Problem behoben, bei dem ausgeblendete Produktbilder in der Admin-Benutzeroberfläche auf der Seite zur Produktbearbeitung nicht als ausgeblendet angezeigt wurden. Jetzt wird der Status der Bildsichtbarkeit korrekt angezeigt.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1170 --> Es wurde ein Problem behoben, bei dem Produktbilder aus AEM Assets aufgrund eines Deserialisierungsfehlers nicht mit Adobe Commerce synchronisiert wurden. Jetzt werden alle Bildattribute (`image`, `small_image` und `swatch_image`) korrekt synchronisiert.

## v1.2.7

_6. November 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1169 --> Es wurde ein Problem behoben, bei dem Produktminiaturansichten nach der Aktivierung der AEM Assets-Integration auf den Seiten **Mini-Warenkorb**, **Warenkorb** und **Checkout** inkonsistent angezeigt wurden. Jetzt werden Produktbilder auf allen Seiten konsistent gerendert, auch nach dem Aktualisieren der Seite.

## v1.2.6

_24. Oktober 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1163 --> Es wurde ein Problem behoben, bei dem aufeinander folgende Massen-Produktaktualisierungsanfragen das Status-Tracking-Flag hängen ließen, was die korrekte Verarbeitung nachfolgender Aktualisierungen verhinderte. Jetzt wird der Status zurückgesetzt, selbst wenn ein Fehler auftritt.

## v1.2.5

_22. Oktober 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1161 --> Es wurde ein Problem behoben, bei dem die Aktualisierung der Position einer vorhandenen Imagemap in Adobe Commerce Admin zu einem PHP-Typfehler führte.

## v1.2.4

_17. Oktober 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1155 --> Verbesserte Gesamtstabilität von benutzerdefinierten Attributen. Benutzerdefinierte Attribute werden jetzt bei Verwendung asynchroner APIs korrekt aktualisiert.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1074 --> Jetzt schlägt die [Synchronisierung von Produkt-Assets](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/store-urls#configure-the-base-url){target=_blank} nicht fehl, wenn eine Basis-Link-URL definiert ist.

## v1.2.3

_2. Oktober 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1135 --> Es wurde ein Problem beim Aktualisieren von Produktattributen behoben. Produktattribute werden nun erwartungsgemäß aktualisiert, und bei fehlgeschlagenen Aktualisierungen wird anstelle einer 200-Fehlermeldung ein entsprechender Fehler zurückgegeben.

## v1.2.2

_18. September 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-1110 --> Verbesserte allgemeine Bildstabilität auf Seiten mit Mini-Warenkorb, -Warenkorb und -Checkout. Bilder auf diesen Seiten werden jetzt ordnungsgemäß geladen.

## v1.2.0

_7. August 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg)<!-- Issue ACAP-1018 --> Händler können jetzt die Quelle für Bild- und Medien-Assets auswählen, indem sie bei der Konfiguration der Assets-Integration über den Administrator einen [Visualisierungseigentümer](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization){target=_blank} auswählen.

![Neues Problem](../assets/new.svg)<!-- Issue ACAP-1078 --> aktualisierte die [benutzerdefinierten automatischen Abgleichs](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}-Endpunkte mit einem neuen `asset_matches`-Attribut. Mit dieser Änderung können Sie Ihre eigene übereinstimmende Logik implementieren, um alle mit einer bestimmten `productSku` verknüpften Assets zurückzugeben.

## v1.1.2

_11. Juni 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg)<!-- Issue ACAP-1041 --> Es wurde Unterstützung für Adobe Commerce 2.4.8 und PHP 8.4 hinzugefügt.

## v1.1.0

_23. April 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg)<!-- Issue ACAP-955 --> Anstelle der AEM-Bereitstellungs-URL kann jetzt eine [benutzerdefinierte Domain-URL](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization#optional-configure-the-custom-domain-url) verwendet werden. Wenn ein Händler einen **benutzerdefinierten Domain-Namen** in seinem AEM-Dashboard festlegt, muss diese **benutzerdefinierte Domain-URL** in Commerce hinzugefügt werden.

![Problem behoben](../assets/fix.svg)<!-- Issue ACAP-987 --> Verbesserte Gesamtprotokolle für AEM Assets-Synchronisierungsprozesse.

## v1.0.22

_12. März 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neues Problem](../assets/new.svg)<!-- Issue ACAP-xx --> Der Assets-Selektor benötigt jetzt die [Assets-Selektor-IMS-Client-ID](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization), um die Zuordnung von AEM Assets-Bildern mit Produktkategorien und von Page Builder generierten Inhalten zu aktivieren.

## v1.0.20

_11. Februar 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce Version 2.4.5 und höher.

![Neue &#x200B;](../assets/new.svg)<!-- Issue ACAP-xx --> allgemeine Verfügbarkeitsversion.
