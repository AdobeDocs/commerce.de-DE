---
title: '[!DNL Adobe Commerce] Katalog mit [!DNL Adobe Brand Visibility] verbinden'
description: Stellen Sie eine Verbindung zwischen einem Adobe Commerce-Katalog in der Cloud-Infrastruktur, On-Premise oder Adobe Commerce as a Cloud Service und [!DNL Adobe Brand Visibility] her, bevor Sie Opportunities prüfen.
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '251'
ht-degree: 0%
---
# [!DNL Adobe Commerce] Katalog mit [!DNL Adobe Brand Visibility] verbinden

Konfigurieren Sie eine Store-Ansichtsverbindung, damit [!DNL Adobe Brand Visibility] auf Ihren [!DNL Adobe Commerce]-Katalog zugreifen kann. Genehmigte Kataloganreicherung wird auf die Produktfelder in diesem Katalog angewendet.

Diese Schritte sind für [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal und für [!DNL Adobe Commerce as a Cloud Service] identisch.

<!-- TBD (SME): Confirm which values Adobe Commerce as a Cloud Service users enter for Environment ID (for example, the tenant ID), API Key, Host Name, and Adobe Commerce Endpoint, and where they find them. -->

<!-- TBD (SME): The previous draft of this page said approved catalog enrichments are "stored in Adobe Commerce Optimizer as a layer" for this source. Other pages say they are applied to the Commerce catalog. Confirm which is correct. -->

## Bevor Sie beginnen {#before-you-begin}

Schließen Sie die [Voraussetzungen](../prerequisites.md) ab und wenden Sie sich an Ihren Commerce-Administrator:

- URL der Store-Ansicht
- Umgebungs-ID
- Website-Code, Store-Code und Store-Ansicht-Code
- API-Schlüssel
- Hostname und Endpunkt [!DNL Adobe Commerce], wenn Ihre Umgebung sie erfordert

<!-- TBD (SME): Explain when Host Name and Adobe Commerce Endpoint are required, and where an administrator creates or finds the API key. -->

## Shop-Ansicht hinzufügen {#add-store-view}

1. Navigieren Sie in [!DNL Adobe Brand Visibility] in der linken Leiste zu **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Suchen Sie die Marke, die Sie konfigurieren möchten, und klicken Sie dann auf ihr Stiftsymbol.

   ![Markenkarte in der Markenverwaltung mit hervorgehobenem Stiftsymbol](../assets/brand-management-edit-icon.png)

1. Klicken Sie auf **[!UICONTROL Manage connections]**.
1. Wählen Sie die Registerkarte **[!UICONTROL Commerce]** aus und klicken Sie dann auf **[!UICONTROL Add Store View]**.

   ![Commerce-Konfigurationsformular mit den erforderlichen Feldern für Store-Ansicht-URL, Umgebungs-ID, Website-Code, Store-Code und Store-Ansicht-Code](../assets/abv-commerce-paas-config.png)

1. Füllen Sie die Felder aus. Siehe [Feldbeschreibungen](#commerce-connection-fields).
1. Klicken Sie auf **[!UICONTROL Save]**.

Um eine Store-Ansichtskonfiguration zu entfernen, öffnen Sie den entsprechenden Eintrag und klicken Sie auf **[!UICONTROL Delete]**.

## Feldbeschreibungen {#commerce-connection-fields}

| Feld | Erforderlich | Beschreibung |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Ja | Storefront-URL für die Store-Ansicht, einschließlich beliebiger Gebietsschemata oder Pfadpräfixe, z. B. `https://brand.example.com/fr/`. |
| [!UICONTROL Environment ID] | Ja | Identifiziert die [!DNL Adobe Commerce]-Umgebung, mit der sich [!DNL Adobe Brand Visibility] verbindet. |
| [!UICONTROL Website Code] | Ja | Code für die Website [!DNL Adobe Commerce]. |
| [!UICONTROL Store Code] | Ja | Code für den [!DNL Adobe Commerce]-Speicher. |
| [!UICONTROL Store View Code] | Ja | Code für die Store-Ansicht [!DNL Adobe Commerce]. |
| [!UICONTROL Host Name] | Nein | Hostname Ihrer [!DNL Adobe Commerce]-Instanz. |
| [!UICONTROL Adobe Commerce Endpoint] | Nein | URL Ihrer [!DNL Adobe Commerce]-Instanz. |
| [!UICONTROL API Key] | Ja | Authentifiziert Anfragen an [!DNL Adobe Commerce] APIs. Klicken Sie auf **[!UICONTROL Copy]**, um den gespeicherten Schlüssel zu kopieren. |

## Nächster Schritt {#next-steps}

[Möglichkeiten der Anreicherung überprüfen](../enrich-products/overview.md).
