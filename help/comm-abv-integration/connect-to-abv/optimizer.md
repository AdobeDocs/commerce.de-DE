---
title: '[!DNL Adobe Commerce Optimizer] Katalog mit [!DNL Adobe Brand Visibility] verbinden'
description: Verbinden Sie [!DNL Adobe Brand Visibility] mit einem Adobe Commerce Optimizer-Katalog, einschließlich eines Katalogs, der einen Commerce-Katalog eines Drittanbieters enthält.
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '287'
ht-degree: 0%
---
# [!DNL Adobe Commerce Optimizer] Katalog mit [!DNL Adobe Brand Visibility] verbinden

Fügen Sie eine Store-Ansicht in [!DNL Adobe Brand Visibility] hinzu und verbinden Sie dann Ihren [!DNL Adobe Commerce Optimizer]-Mandanten mit Ihrem technischen Kundenbetreuer. Die genehmigte Kataloganreicherung wird in [!DNL Adobe Commerce Optimizer] als Ebene mit dem Namen [!DNL Adobe Brand Visibility] gespeichert. Ihr Basiskatalog ist unverändert.

>[!IMPORTANT]
>
>Wenn Ihr Katalog von einer Commerce-Plattform eines Drittanbieters stammt, ist dies der letzte Schritt des [Setups von Drittanbietern](third-party/overview.md#implementation-lifecycle). [Schritt 1: Nehmen Sie den Katalog auf](third-party/ingest-catalog.md) und [Schritt 2: Synchronisieren Sie zuerst die angereicherten Daten](third-party/sync-back.md).

## Bevor Sie beginnen {#before-you-begin}

- Schließen Sie die [Voraussetzungen](../prerequisites.md) ab.
- Überprüfen Sie, ob der Katalog in [!DNL Adobe Commerce Optimizer] verfügbar und synchronisiert ist.
- Mandanten-ID, Region und Umgebungstyp (Sandbox oder Produktion) von [!DNL Commerce Cloud Manager] abrufen.[!DNL Adobe Commerce Optimizer]

<!-- TBD (SME): Confirm whether the catalog view ID is entered anywhere in Adobe Brand Visibility or provided to the Technical Account Manager. -->

## Shop-Ansicht hinzufügen {#add-store-view}

1. Navigieren Sie in [!DNL Adobe Brand Visibility] in der linken Leiste zu **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Suchen Sie die Marke, die Sie konfigurieren möchten, und klicken Sie dann auf ihr Stiftsymbol.

   ![Markenkarte in der Markenverwaltung mit hervorgehobenem Stiftsymbol](../assets/brand-management-edit-icon.png)

1. Klicken Sie auf **[!UICONTROL Manage connections]**.
1. Wählen Sie die Registerkarte **[!UICONTROL Commerce]** aus und klicken Sie dann auf **[!UICONTROL Add Store View]**.

   ![Commerce-Konfigurationsformular](../assets/abv-commerce-config.png)

1. Füllen Sie die Felder aus. Siehe [Feldbeschreibungen](#field-descriptions).
1. Klicken Sie auf **[!UICONTROL Save]**.

Um eine Store-Ansichtskonfiguration zu entfernen, öffnen Sie den entsprechenden Eintrag und klicken Sie auf **[!UICONTROL Delete]**.

## Verbinden des Mandanten {#connect-tenant}

1. Arbeiten Sie mit Ihrem technischen Kundenbetreuer zusammen, um den [!DNL Adobe Commerce Optimizer]-Katalog mit Ihrem [!DNL Adobe Brand Visibility]-Mandanten zu verbinden.
1. Warten Sie, bis der erste Synchronisierungs- oder Validierungsauftrag abgeschlossen ist, bevor Sie sich auf die Katalog- oder Auditergebnisse für die Store-Ansicht verlassen.
1. Stellen Sie sicher, dass Katalog- und Storefront-Daten in [!DNL Adobe Brand Visibility] verfügbar sind.

<!-- TBD (SME): Describe how Adobe Brand Visibility shows that the connection is active. -->

## Feldbeschreibungen {#field-descriptions}

| Feld | Erforderlich | Beschreibung |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Ja | Storefront-URL für die Store-Ansicht, einschließlich beliebiger Gebietsschemata oder Pfadpräfixe wie `https://brand.example.com/` oder `https://brand.example.com/fr/`. [!DNL Adobe Brand Visibility] behandelt diese URL als Teil des Umfangs für Katalog- und Audit-Workflows. |
| [!UICONTROL Environment ID] | Ja | Identifiziert die [!DNL Adobe Commerce Optimizer]-Umgebung, mit der sich [!DNL Adobe Brand Visibility] verbindet. |
| [!UICONTROL Limit maximum characters for product name] | Nein | Maximale Zeichenanzahl für generierte Produktnamen-Vorschläge. |
| [!UICONTROL Limit maximum characters for product description] | Nein | Maximale Zeichenanzahl für generierte Produktbeschreibungsvorschläge. |

<!-- TBD (SME): Confirm that Environment ID here refers to the Adobe Commerce Optimizer environment (the previous draft said "Adobe Commerce on Cloud or on-premises"). Also confirm whether the character-limit options are available only for Adobe Commerce Optimizer. -->

## Nächster Schritt {#next-steps}

[Möglichkeiten der Anreicherung überprüfen](../enrich-products/overview.md).
