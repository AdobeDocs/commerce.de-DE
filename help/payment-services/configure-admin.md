---
title: '[!DNL Payment Services] konfigurieren'
description: Nach der Installation können Sie [!DNL Payment Services] im Admin-Bereich in der Store-Konfiguration konfigurieren.
role: Admin, User
level: Intermediate
exl-id: e1a3269d-bdf9-4b0f-972f-e8a0ef469503
feature: Payments, Checkout, Configuration
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '3885'
ht-degree: 0%
---
# [!DNL Payment Services] konfigurieren

Sie können [!DNL Payment Services] mit hilfreichen Konfigurationsoptionen im Admin an Ihre Anforderungen anpassen.

Wenn Sie [!DNL Payment Services] für [!DNL Adobe Commerce] und [!DNL Magento Open Source] im Admin konfigurieren, gelten diese Konfigurationen für die Umgebung, die im Feld _[!UICONTROL Method]_&#x200B;von&#x200B;_[!UICONTROL General Configuration]_ festgelegt ist. Alle Änderungen, die Sie in den Konfigurationsfeldern vornehmen, sind unabhängig davon, ob Sie die _[!UICONTROL Method]_-Auswahl wechseln. Wenn Sie die Methode wechseln, werden Ihre Auswahlen nicht zurückgesetzt.

Wenn Sie eine Commerce-Instanz mit mehreren Websites (und Store-Ansichten) ausführen, benötigen Sie möglicherweise für einige Websites ein anderes PayPal-Händlerkonto. [!DNL Payment Services] unterstützt das Onboarding von PayPal im Admin-Bereich für Websites, nachdem die Instanz eingerichtet und im globalen (Standard-)Bereich integriert wurde. Unter [Verbinden eines anderen PayPal-Kontos für eine Website](connect-website-account.md) finden Sie die Voraussetzungen und Schritte zum Onboarding eines PayPal-Kontos für eine Website.

Informationen zu Shops, die Hyvä verwenden, finden Sie in den Konfigurationsanweisungen und -beschränkungen für [Hyvä-Designs](hyva-themes.md#configure-payment-methods) und [Hyvä Checkout](hyva-checkout.md#configure-payment-methods).

## Allgemeine Konfiguration

Konfigurieren Sie im Abschnitt _[!UICONTROL General Configuration]_&#x200B;das Land des Händlers, aktivieren Sie Zahlungsdienste und wählen Sie Sandbox-Tests oder Produktionszahlungen.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Erweitern Sie im linken Bereich **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]**.

1. Legen Sie das Feld _[!UICONTROL Merchant Country]_&#x200B;im Feld&#x200B;_[!UICONTROL Merchant Location]_ fest. Wenn kein _[!UICONTROL Merchant Country]_&#x200B;angegeben ist, wird das&#x200B;_[!UICONTROL Default Country]_ aus der allgemeinen Konfiguration verwendet.

1. Um auf den Abschnitt _[!UICONTROL Payment Services]_&#x200B;zuzugreifen, erweitern Sie den Abschnitt&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.

1. Erweitern Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;den Abschnitt&#x200B;_[!UICONTROL General Configuration]_.

1. Um [!DNL Payment Services] für Ihren Store zu aktivieren, setzen Sie **Aktivieren** auf `Yes`.

1. Für **Methode** setzen Sie sie auf `Sandbox`, wenn Sie [!DNL Payment Services] noch für Ihren Store testen, oder auf `Production`, wenn Sie bereit sind, Live-Zahlungen zu aktivieren.

1. Stellen Sie sicher, dass die Felder [!UICONTROL Payment Services Sandbox ID] und [!UICONTROL Payment Services Production ID] Werte enthalten.

   [!DNL Payment Services] füllt diese Felder automatisch, nachdem Sie den [Commerce Services Connector](../landing/saas.md){target=_blank} eingerichtet und das [!DNL Payment Services]-Dashboard zum ersten Mal geöffnet haben. Diese IDs verknüpfen Ihren Commerce Services-Datenbereich mit [!DNL Payment Services].

   >[!WARNING]
   >
   > Wenn Sie Ihre Datenspeicher-ID im Commerce Services-Connector ändern müssen, müssen Sie Ihre [!DNL Payment Services]-ID zurücksetzen. Klicken Sie auf **Zahlungsdienste-ID zurücksetzen**, um Ihre Sandbox-ID zurückzusetzen. Wenn Sie Ihre [!DNL Payment Services] Sandbox-ID zurücksetzen, müssen Sie sich erneut anmelden.

1. Stellen Sie sicher, dass die Felder [!UICONTROL PayPal Merchant ID] und [!UICONTROL PayPal Merchant Status] Werte enthalten.

   PayPal stellt diese Werte automatisch bereit, wenn Sie das [!DNL Payment Services]-Dashboard zum ersten Mal öffnen.

1. Geben Sie in **[!UICONTROL Soft Descriptor]** Ihren benutzerdefinierten Text ein (bis zu 22 Zeichen) und ersetzen Sie damit `Soft descriptor` oder den vorhandenen Wert.

   Dieser Text wird auf den Bankauszügen der Kunden angezeigt, um Transaktionen von verschiedenen Geschäften, Marken oder Katalogen zu unterscheiden.

1. Legen Sie **[!UICONTROL Over Capture Enabled]** auf `Yes` fest, um [Übererfassung](over-capture.md) zu aktivieren, wenn Sie ein berechtigter Händler sind, der [!DNL Payment Services] 2.17.0 oder höher verwendet.

   Diese Option erfordert eine PayPal-Übernahmevereinbarung und einen [!UICONTROL Payment Action]-Wert von `Authorize` für die Zahlungsmethode.

1. Klicken Sie auf **[!UICONTROL Save Config]**.
1. Wechseln Sie zu **[!UICONTROL System]** > **[!UICONTROL Cache Management]** und klicken Sie auf **[!UICONTROL Flush Cache]**, um alle ungültigen Caches zu aktualisieren.

### Konfigurationsoptionen

| Feld | Umfang | Beschreibung |
| --- | --- | --- |
| [!UICONTROL Enable] | Website | Aktivieren oder deaktivieren Sie [!DNL Payment Services] für Ihre Website. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Over Capture Enabled] | Website | Aktivieren oder deaktivieren Sie [Übererfassung](over-capture.md) für geeignete Händler mit einer PayPal-Übererfassungsvereinbarung. Erfordert [!DNL Payment Services] 2.17.0 oder höher und eine Zahlungsaktion von `Authorize`. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]`. Standard: `[!UICONTROL No]`. |
| [!UICONTROL Method] | Shop-Ansicht | Legen Sie die Methode oder Umgebung für Ihren Store fest. Optionen: [!UICONTROL Sandbox] / [!UICONTROL Production] |
| [!UICONTROL Payment Services Sandbox ID] | Shop-Ansicht | Ihre Sandbox-Händler-ID, die beim Sandbox-Onboarding automatisch generiert wird. |
| [!UICONTROL Payment Services Production ID] | Shop-Ansicht | Ihre Produktions-Händler-ID, die beim Onboarding in der Produktion (live) automatisch generiert wird. |
| [!UICONTROL PayPal Merchant ID] | Shop-Ansicht | Ihre eindeutige PayPal-Händlerkonto-ID, die beim Erstellen Ihres PayPal-Kontos generiert wird. |
| [!UICONTROL PayPal Merchant Status] | Shop-Ansicht | Status Ihrer PayPal-Händler-ID. |
| [!UICONTROL Soft Descriptor] | Website- oder Store-Ansicht | Fügen Sie Ihren Websites und Store-Ansichten einen Soft-Deskriptor hinzu, um Kundentransaktionen Informationen hinzuzufügen, die Marken, Stores oder Produktlinien abgrenzen. |

## Verbinden eines anderen PayPal-Kontos für eine Website

Wenn Sie eine einzelne Commerce-Instanz mit **mehreren Websites** (und Store-Ansichten) ausführen, benötigen Sie möglicherweise ein **anderes PayPal-Händlerkonto** für einige Websites. Mit [!DNL Payment Services] können Sie das **Onboarding für Websites** von PayPal in der Admin abschließen, nachdem die Instanz eingerichtet und im Bereich **global** (Standard) integriert wurde.

In früheren Versionen mussten Sie sich für die Zuordnung von PayPal-Konten auf Website-Ebene in der Regel [an den Support](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) oder an Ihren Adobe-Support-Mitarbeiter wenden. Verwenden Sie die Aktion **[!UICONTROL Connect different account]**, wenn Sie die folgenden Voraussetzungen erfüllen.

### Voraussetzungen (globaler Umfang)

Das **[!UICONTROL Connect different account]**-Steuerelement ist nur in einem Bereich der **Website** verfügbar und aktiviert, wenn **alle** der folgenden Bedingungen für die Instanz in der Konfiguration **Standard/Global** bereits zutreffen:

1. Die Einrichtung von [Commerce Services Connector](../landing/saas.md) ist abgeschlossen.

1. [Sandbox- und Produktions](connect.md#configure-commerce-services)-API-Schlüssel (öffentlich und privat) werden in der Admin gespeichert.

1. **[!UICONTROL Payment Services Sandbox ID]** und **[!UICONTROL Payment Services Production ID]** werden in der [allgemeinen Konfiguration](#general-configuration) ausgefüllt.

1. Ein globales PayPal-Händlerkonto ist verbunden und Sie haben das PayPal-Onboarding für diesen Standardbereich abgeschlossen (die Felder **[!UICONTROL PayPal Merchant ID]** und „Verknüpfte“ werden für den globalen Bereich ausgefüllt, wie in [Allgemeine Konfiguration](#general-configuration) beschrieben).

   Wenn das globale Onboarding unvollständig ist, ist die Schaltfläche [!UICONTROL Connect different account] in [!UICONTROL Payment Methods] > [!UICONTROL Payment Services] im Bereich [!UICONTROL Website] deaktiviert. Schließen Sie die Einrichtung des Commerce Services-Connectors und das PayPal-Onboarding im globalen (Standard-) Umfang ab, bevor Sie ein anderes Konto verbinden.

## [!UICONTROL Credit Card Fields]

Die Zahlungsoptionen für [!UICONTROL Credit Card Fields] bieten einen einfachen und sicheren Checkout für Kreditkarten- oder Debitkarten-Zahlungsmethoden.

Weitere Informationen finden Sie unter [Zahlungsoptionen](payments-options.md#credit-card-fields).

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Erweitern Sie im linken Bereich **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]**.
1. Erweitern Sie den Abschnitt _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Erweitern Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;den Abschnitt&#x200B;_[!UICONTROL Credit Card Fields]_.
1. Geben Sie für **[!UICONTROL Title]** Text ein (falls erforderlich), um den Namen der Zahlungsmethode wie beim Checkout angezeigt zu ändern.
1. Um [die Zahlungsaktion festzulegen](production.md#set-payment-services-as-payment-method), wählen Sie **[!UICONTROL Authorize]** oder **autorisieren und erfassen**.
1. Um eine Zahlungsmethode auf der Checkout-Seite zu priorisieren, geben Sie einen `Numeric Only`-Wert in das Feld **[!UICONTROL Sort order]** ein.
1. Wählen Sie für **[!UICONTROL Show on checkout page]** `Yes`, um Kreditkartenfelder auf der Kasse zu aktivieren.
1. Wählen Sie für **[!UICONTROL Vault Enabled]** `Yes`, um das Kreditkarten-Vaulting für den Checkout zu aktivieren.
1. Wählen Sie für **[!UICONTROL Vault Enabled in Admin]** `Yes`, damit der Händler mithilfe seiner Tresor-Kreditkarte Bestellungen für Kunden erstellen kann.
1. Um **[!UICONTROL 3D Secure authentication]** (standardmäßig `Off`) zu aktivieren, wählen Sie `Always` oder `When required`.
1. Wählen Sie für **[!UICONTROL Debug Mode]** `Yes`, um den Debugging-Modus zu aktivieren, oder `No`, um ihn zu deaktivieren.
1. Klicken Sie auf **[!UICONTROL Save Config]**, um Ihre Änderungen zu speichern.
1. Navigieren Sie zu **[!UICONTROL System]** > **[!UICONTROL Cache Management]** und klicken Sie dann auf **[!UICONTROL Flush Cache]**, um alle ungültigen Caches zu aktualisieren.

### Konfigurationsoptionen

| Feld | Umfang | Beschreibung |
|---|---|---|
| [!UICONTROL Title] | Shop-Ansicht | Fügen Sie den Text hinzu, der während des Checkouts als Titel für diese Zahlungsoption in der Ansicht „Zahlungsmethode“ angezeigt werden soll. Optionen: [!UICONTROL text field] |
| [!UICONTROL Payment Action] | Website | Die [Zahlungsaktion](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) für die angegebene Zahlungsmethode. Optionen: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Sort order] | Shop-Ansicht | Die Sortierreihenfolge für die angegebene Zahlungsmethode auf der Kasse. `Numeric Only` Wert |
| [!UICONTROL Show on checkout page] | Website | Aktivieren oder Deaktivieren von Kreditkartenfeldern auf der Kasse. Optionen: [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [Kreditkarten-Vaulting](vaulting.md). Optionen: [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled in Admin] | Shop-Ansicht | Möglichkeit für [Händler aktivieren oder deaktivieren, Bestellungen für Kunden in der Admin](vaulting.md) mit einer Tresorzahlmethode abzuschließen. Optionen: [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL 3D Secure authentication] | Website | Aktivieren oder deaktivieren Sie die sichere [3DS-Authentifizierung](security.md#3ds). Optionen: [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | Website | Aktivieren oder Deaktivieren des Debug-Modus. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Fastlane]

Mit [[!DNL Fastlane by PayPal]](https://www.paypal.com/us/cshelp/article/what-is-fastlane-by-paypal-help1096) können Kundinnen und Kunden ihre Karten- und Versanddetails während des Gast-Checkouts speichern, um zukünftige Käufe zu beschleunigen.

Weitere Informationen finden Sie unter [Zahlungsoptionen](payments-options.md#fastlane-button).

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Erweitern Sie im linken Bereich **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]**.
1. Erweitern Sie den Abschnitt _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Erweitern Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;den Abschnitt&#x200B;_[!UICONTROL Fastlane]_.
1. Um sie zu aktivieren, wählen Sie `Yes` für die **[!UICONTROL Enable Fastlane]** aus (`No` deaktiviert sie).

   >[!NOTE]
   >
   > Wenn [!UICONTROL Fastlane] aktiviert ist, ist die Zahlungsoption [!UICONTROL Credit Card Fields] deaktiviert.

1. Geben Sie für **[!UICONTROL Title]** Text ein (falls erforderlich), um den Namen der Zahlungsmethode wie beim Checkout angezeigt zu ändern. Der Standardtitel ist `Credit Card (via Fastlane)`
1. Um [die Zahlungsaktion festzulegen](production.md#set-payment-services-as-payment-method), wählen Sie **[!UICONTROL Authorize]** oder **autorisieren und erfassen**.
1. Um **[!UICONTROL 3D Secure Authentication for Fastlane]** (`Off` standardmäßig zu aktivieren), wählen Sie `When required` aus, um die EU-Vorschriften zu erfüllen, oder `Always`, um eine zusätzliche Betrugsschutzschicht hinzuzufügen.

   >[!NOTE]
   >
   > Wenn der Kartenaussteller eine sichere 3D-Authentifizierung erfordert, kann dieser Schritt unabhängig von der [!UICONTROL Payment Services]-Konfiguration nicht umgangen werden.

1. Um eine Zahlungsmethode auf der Checkout-Seite zu priorisieren, geben Sie einen `Numeric Only`-Wert in das Feld **[!UICONTROL Sort order]** ein.
1. Geben Sie an, ob das Branding [!UICONTROL Fastlane] beim Auschecken in Adobe Commerce aktiviert sein soll, indem Sie das Feld **[!UICONTROL Enable messaging]** auf `Yes` festlegen.
1. Klicken Sie auf **[!UICONTROL Save Config]**, um Ihre Änderungen zu speichern.
1. Navigieren Sie zu **[!UICONTROL System]** > **[!UICONTROL Cache Management]** und klicken Sie dann auf **[!UICONTROL Flush Cache]**, um alle ungültigen Caches zu aktualisieren.

| Feld | Umfang | Beschreibung |
|---|---|---|
| [!UICONTROL Enable Fastlane] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL Fastlane] auf der Kaufbestätigungsseite. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | Shop-Ansicht | Fügen Sie den Text hinzu, der während des Checkouts als Titel für diese Zahlungsoption in der Ansicht „Zahlungsmethode“ angezeigt werden soll. Der Standardwert ist `Credit Card (via Fastlane)`. Optionen: [!UICONTROL text field] |
| [!UICONTROL Payment Action] | Website | Die [Zahlungsaktion](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) für die angegebene Zahlungsmethode. Optionen: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL 3D Secure authentication] | Shop-Ansicht | Aktivieren oder deaktivieren Sie die sichere [3D-Authentifizierung für Fastlane](security.md#3ds). Optionen: [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Sort order] | Shop-Ansicht | Die Sortierreihenfolge für die angegebene Zahlungsmethode auf der Kasse. `Numeric Only` Wert |
| [!UICONTROL Enable messaging] | Shop-Ansicht | Geben Sie an, ob das Branding [!UICONTROL Fastlane] beim Auschecken in Adobe Commerce aktiviert ist. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

### Optional. Erweiterte Stileinstellungen

Mit diesen optionalen Einstellungen kann angepasst werden, wie [!UICONTROL Fastlane] auf Ihrer Website angezeigt wird.

>[!TIP]
>
>Stile, die nicht den Richtlinien für Barrierefreiheit entsprechen, werden auf die Standardeinstellungen zurückgesetzt.

1. Navigieren Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;zum Abschnitt&#x200B;_[!UICONTROL Fastlane]_.
1. Erweitern Sie den Abschnitt _[!UICONTROL Advanced Style Settings (optional)]_.
1. Ändern Sie die Einstellungen nach Bedarf.
1. Klicken Sie auf **[!UICONTROL Save Config]**, um Ihre Änderungen zu speichern.

Weitere Informationen zur Anpassung finden Sie in den [PayPal-Entwicklerdokumenten](https://developer.paypal.com/limited-release/accelerated-checkout-bt/).

#### Root-Einstellungen

Diese optionalen Einstellungen ändern die gesamte [!UICONTROL Fastlane] Checkout-Komponente.

| Feld | Umfang | Beschreibung |
|---|---|---|
| [!UICONTROL Background Color] | Shop-Ansicht | Definiert die Hintergrundfarbe der Komponente. Nur `RGB` Werte |
| [!UICONTROL Border Color] | Shop-Ansicht | Definiert die Rahmenfarbe der Komponente. Nur `RGB` Werte |
| [!UICONTROL Font Family] | Shop-Ansicht | Legt die Schriftart der Komponente fest. Es werden nur die im Design verfügbaren Schriftarten angezeigt |
| [!UICONTROL Font Size Base] | Shop-Ansicht | Definiert die Schriftgröße. Nur `px` (Pixel)-Werte |
| [!UICONTROL Padding] | Shop-Ansicht | Legt den Abstand in der Komponente fest. Nur `px` (Pixel)-Werte |
| [!UICONTROL Primary Color] | Shop-Ansicht | Definiert die Hauptfarbe der Komponente. Nur `RGB` Werte |
| [!UICONTROL Text Color] | Shop-Ansicht | Definiert die Hauptfarbe des Textes in der Komponente. Nur `RGB` Werte |

#### Eingabeeinstellungen

Diese optionalen Einstellungen gelten für die Kundeneingabefelder Ihrer [!UICONTROL Fastlane]-Komponente.

| Feld | Umfang | Beschreibung |
|---|---|---|
| [!UICONTROL Background Color] | Shop-Ansicht | Definiert die Hintergrundfarbe der Komponente. Nur `RGB` Werte |
| [!UICONTROL Border Color] | Shop-Ansicht | Definiert die Rahmenfarbe der Komponente. Nur `RGB` Werte |
| [!UICONTROL Border Radius] | Shop-Ansicht | Definiert den Radius des Rahmens. Nur `px` (Pixel)-Werte |
| [!UICONTROL Border Width] | Shop-Ansicht | Definiert die Breite des Rahmens. Nur `px` (Pixel)-Werte |
| [!UICONTROL Focus Border Color] | Shop-Ansicht | Definiert die Rahmenfarbe des Fokus der Komponente. Nur `RGB` Werte |
| [!UICONTROL Text Color Base] | Shop-Ansicht | Definiert die Hauptfarbe des Textes in der Komponente. Nur `RGB` Werte |

## [!UICONTROL Apple Pay]

Mit [!DNL Apple Pay] können Händler ein sicheres, schnelles und nahtloses Checkout-Erlebnis bieten, das bis zu 99 Domains pro Händlerkonto unterstützt. In **Safari** (macOS und iOS) werden mit der Schaltfläche [!DNL Apple Pay] automatisch Zahlungs-, Kontakt- und Versandinformationen vom Gerät des Kunden ausgefüllt, und zwar sowohl zu Beginn des Checkouts (Express) als auch auf der endgültigen Checkout-Seite. In **Chrome, Firefox oder Microsoft Edge** ist [!DNL Apple Pay] während des **Express-Checkouts** und des **endgültigen Checkout-Schritts** verfügbar. Auf dem Desktop ermöglichen ein QR-Code und eine **iPhone** (iOS 18 oder höher) dem Käufer, die Zahlung in der Apple-Zahlungsliste abzuschließen. Stellen Sie sicher, dass **[!UICONTROL Show Apple Pay on product detail page]** oder andere Platzierungen an den Stellen aktiviert sind, an denen Sie einen Express-Checkout durchführen möchten.

>[!IMPORTANT]
>
> Apple lehnt Zahlungen von nicht verifizierten Domains ab. Händler müssen alle Domains überprüfen, in denen die Apple-Pay-Buttons verwendet werden. Es gelten Länderbeschränkungen. Weitere Informationen zu den Anforderungen für die Domain-Überprüfung finden Sie in der Dokumentation zu Apple Pay [&#128279;](https://developer.apple.com/documentation/applepayontheweb/).

Weitere Informationen finden Sie unter [Zahlungsoptionen](payments-options.md#apple-pay-button).

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Erweitern Sie im linken Bereich **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]**.
1. Erweitern Sie den Abschnitt _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Erweitern Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;den Abschnitt&#x200B;_[!UICONTROL Apple Pay]_.
1. Geben Sie für **[!UICONTROL Title]** Text ein (falls erforderlich), um den Namen der Zahlungsmethode wie beim Checkout angezeigt zu ändern.
1. Um die Zahlungsaktion [&#128279;](production.md#set-payment-services-as-payment-method) festzulegen, wählen Sie **[!UICONTROL Authorize]** oder **[!UICONTROL Authorize and Capture]** aus.
1. Geben Sie an, wo die Option [!DNL Apple Pay] in Adobe Commerce aktiviert sein soll, indem Sie `Yes` in den folgenden Optionen nach Bedarf auswählen:
   * **[!UICONTROL Show Apple Pay on checkout page]**
   * **[!UICONTROL Show Apple Pay at start of checkout]**
   * **[!UICONTROL Show Apple Pay on product detail page]**
   * **[!UICONTROL Show Apple Pay in mini cart preview]**
   * **[!UICONTROL Show Apple Pay on cart page]**
1. Um den Debugging-Modus zu aktivieren, wählen Sie `Yes` für **[!UICONTROL Debug Mode]** aus (`No` deaktiviert ihn).
1. Um Ihre Änderungen zu speichern, klicken Sie auf **[!UICONTROL Save Config]** .
1. Navigieren Sie zu **[!UICONTROL System]** > **[!UICONTROL Cache Management]** und klicken Sie dann auf **[!UICONTROL Flush Cache]**, um alle ungültigen Caches zu aktualisieren.

### Konfigurationsoptionen

| Feld | Umfang | Beschreibung |
|---|---|---|
| [!UICONTROL Title] | Shop-Ansicht | Fügen Sie den Text hinzu, der während des Checkouts als Titel für diese Zahlungsoption in der Ansicht „Zahlungsmethode“ angezeigt werden soll. Optionen: [!UICONTROL text field] |
| [!UICONTROL Payment Action] | Website | Die [Zahlungsaktion](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) für die angegebene Zahlungsmethode. Optionen: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Show Apple Pay on checkout page] | Website | Aktivieren oder deaktivieren Sie [!DNL Apple Pay] auf der Kaufbestätigungsseite. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay at start of checkout] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL Apple Pay] zu Beginn des Checkout-Flusses. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | Shop-Ansicht | Die Sortierreihenfolge für die angegebene Zahlungsmethode auf der Kasse. `Numeric Only` Wert |
| [!UICONTROL Show Apple Pay on product detail page] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL Apple Pay] auf der Produktdetailseite. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay in mini cart preview] | Shop-Ansicht | [!DNL Apple Pay] in der Vorschau des Mini-Warenkorbs aktivieren oder deaktivieren. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay on cart page] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL Apple Pay] in auf der Warenkorbseite. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | Website | Aktivieren oder Deaktivieren des Debug-Modus. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Google Pay]

Mit der Zahlungsoption [!UICONTROL Google Pay] kann der Händler Google Pay an seine Kunden senden, die die Google-Brieftasche auf ihren Geräten verwenden können, um Käufe zu tätigen.

Weitere Informationen finden Sie unter [Zahlungsoptionen](payments-options.md#google-pay-button).

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Erweitern Sie im linken Bereich **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]**.
1. Erweitern Sie den Abschnitt _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Erweitern Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;den Abschnitt&#x200B;_[!UICONTROL Google Pay]_.
1. (Optional) Ändern Sie den Namen der Zahlungsmethode, die während der Kasse angezeigt wird, indem Sie den neuen Namen in das Feld **[!UICONTROL Title]** eingeben.
1. [Legen Sie die Zahlungsaktion fest](production.md#set-payment-services-as-payment-method), indem Sie **[!UICONTROL Authorize]** oder **[!UICONTROL Authorize and Capture]** auswählen.
1. Geben Sie an, wo die Option [!DNL Google Pay] in Adobe Commerce aktiviert sein soll, indem Sie `Yes` in den folgenden Optionen nach Bedarf auswählen:
   * **[!UICONTROL Show Google Pay on checkout page]**
   * **[!UICONTROL Show Google Pay at start of checkout]**
   * **[!UICONTROL Show Google Pay on product detail page]**
   * **[!UICONTROL Show Google Pay in mini cart preview]**
   * **[!UICONTROL Show Google Pay on cart page]**
1. Um festzulegen, ob Käufern eine separate Seite **Google Pay Review** nach dem Google Pay Sheet angezeigt wird, legen Sie **[!UICONTROL Skip Review]** auf `Yes` oder `No` fest. Bei Festlegung auf `Yes` zeigen unterstützte Express-Flüsse **Versandmethoden auf dem Google-Zahlungsblatt** (Client-seitige Versandrückrufe) und können ohne den zusätzlichen Überprüfungsschritt abgeschlossen werden. Bei Festlegung auf `No` können Käufer den Versand und die Gesamtwerte auf der Überprüfungsseite bestätigen, bevor sie bezahlen.
1. Um **[!UICONTROL 3D Secure authentication]** (standardmäßig `Off`) zu aktivieren, wählen Sie `Always` oder `When required`.
1. Um den Debugging-Modus zu aktivieren, wählen Sie `Yes` für **[!UICONTROL Debug Mode]** aus (`No` deaktiviert ihn).
1. Konfigurieren Sie das Erscheinungsbild der Schaltfläche _[!UICONTROL Google Pay]_, indem Sie die Optionen **[!UICONTROL Button Color]**,**[!UICONTROL Button Type]**&#x200B;und **[!UICONTROL Button Style]**&#x200B;nach Bedarf auswählen.
1. Um die Höhe festzulegen, verwenden Sie den Standardwert für die Höhe, die in **[!UICONTROL Button Style]** definiert ist.
1. Um Ihre Änderungen zu speichern, klicken Sie auf **[!UICONTROL Save Config]** .
1. Navigieren Sie zu **[!UICONTROL System]** > **[!UICONTROL Cache Management]** und klicken Sie dann auf **[!UICONTROL Flush Cache]**, um alle ungültigen Caches zu aktualisieren.

### Konfigurationsoptionen

| Feld | Umfang | Beschreibung |
|---|---|---|
| [!UICONTROL Title] | Shop-Ansicht | Gibt die Textbeschriftung an, die für diese Zahlungsoption während des Checkouts in der Zahlungsmethodenansicht angezeigt wird. Optionen: `[!UICONTROL text field]` |
| [!UICONTROL Payment Action] | Website | Die [Zahlungsaktion](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) für die angegebene Zahlungsmethode. Optionen: `[!UICONTROL Authorize]` / `[!UICONTROL Authorize and Capture]` |
| [!UICONTROL Show Google Pay on checkout page] | Website | Aktivieren oder deaktivieren Sie [!DNL Google Pay] auf der Kaufbestätigungsseite. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay at start of checkout] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL Google Pay] zu Beginn des Checkout-Flusses. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | Shop-Ansicht | Die Sortierreihenfolge für die angegebene Zahlungsmethode auf der Kasse. `Numeric Only` Wert |
| [!UICONTROL Show Google Pay on product detail page] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL Google Pay] auf der Produktdetailseite. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay in mini cart preview] | Shop-Ansicht | [!DNL Google Pay] in der Vorschau des Mini-Warenkorbs aktivieren oder deaktivieren. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay on cart page] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL Google Pay] auf der Warenkorbseite. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Skip Review] | Shop-Ansicht | Bei Festlegung auf `[!UICONTROL Yes]` können die geeigneten [!DNL Google Pay] Express-Flüsse die separate Überprüfungsseite nach dem Zahlungsblatt auslassen. Die Versandmethoden werden im Zahlungsblatt von Google angezeigt. Wenn auf `[!UICONTROL No]` festgelegt, gehen Käufer zur Überprüfungsseite, um den Versand und die Gesamtwerte zu bestätigen. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL 3D Secure authentication] | Shop-Ansicht | Aktivieren oder deaktivieren Sie die sichere [3D-Authentifizierung](security.md#3ds). Optionen: [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | Website | Aktivieren oder Deaktivieren des Debug-Modus. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Button Color] | Shop-Ansicht | Farbe der Schaltfläche [!DNL Google Pay] definieren. Optionen: `[!UICONTROL Default]` / `[!UICONTROL Black]` / `[!UICONTROL White]` |
| [!UICONTROL Button Type] | Shop-Ansicht | Typ der Schaltfläche [!DNL Google Pay] definieren. Optionen: `[!UICONTROL buy]` / `[!UICONTROL checkout]` / `[!UICONTROL order]` / `[!UICONTROL pay]` / `[!UICONTROL plain]` |

Weitere Informationen finden Sie in der Dokumentation zu den Optionen für Google-Pay-API-Anfragen[&#128279;](https://developers.google.com/pay/api/web/reference/request-objects).

## [!DNL PayPal Payment Buttons]

Die Zahlungsoptionen von [!DNL PayPal payment buttons] bieten einen einfachen, schnellen und sicheren Checkout-Prozess für Ihren Kunden.

Weitere Informationen finden Sie unter [Zahlungsoptionen](payments-options.md#paypal-payment-buttons).

[!DNL PayPal payment buttons] konfigurieren

Sie können die Zahlungsoptionen der PayPal-Zahlungs-Buttons im Admin-Bereich aktivieren und konfigurieren:

In [!DNL Payment Services] 2.17.0 oder höher steuert **[!UICONTROL Skip Review]**, ob der PayPal-Express-Checkout eine Händler-Bewertungsseite enthält, nachdem der Käufer das PayPal-Zahlungsmodal verlassen hat. Diese Überprüfungsseite ist vom PayPal-Zahlungsmodal getrennt. Weitere Informationen finden Sie auf der Überprüfungsseite [PayPal Express](payments-options.md#paypal-express-review-page).

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Erweitern Sie im linken Bereich **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]**.
1. Erweitern Sie den Abschnitt _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Erweitern Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;den Abschnitt&#x200B;_[!UICONTROL PayPal payment buttons]_.
1. Um den Namen der Zahlungsmethode wie beim Checkout angezeigt zu ändern, bearbeiten Sie das Feld _[!UICONTROL Title]_.
1. Um die Zahlungsaktion [&#128279;](production.md#set-payment-services-as-payment-method) festzulegen, wählen Sie **[!UICONTROL Authorize]** oder **[!UICONTROL Authorize and Capture]** aus.
1. Für den PayPal Express-Checkout setzen Sie **[!UICONTROL Skip Review]** auf `No`, um die Händler-Bewertungsseite anzuzeigen, bevor der Käufer die Bestellung aufgibt, oder auf `Yes`, um sie zu überspringen.
1. Um eine Zahlungsmethode auf der Checkout-Seite zu priorisieren, geben Sie einen `Numeric Only`-Wert in das Feld **[!UICONTROL Sort order]** ein.
1. Um [Später bezahlen](payments-options.md#pay-later-button) zu aktivieren/deaktivieren, wählen Sie `Yes`/`No` für **[!UICONTROL Display Pay Later Message]** aus.

   * Wenn Sie [Später bezahlen](payments-options.md#pay-later-button) aktivieren, wird eine modale Schaltfläche **[!UICONTROL Configure Messaging]** angezeigt, über die Sie die Stile für **[!UICONTROL PayPal Pay Later messaging]** festlegen können.

1. Geben Sie an, wo die PayPal-Zahlungsschaltflächen in Adobe Commerce aktiviert sein sollen, indem Sie `Yes` in den folgenden Optionen nach Bedarf auswählen:
   * **[!UICONTROL Show buttons on checkout page]**
   * **[!UICONTROL Show buttons at start of checkout]**
   * **[!UICONTROL Show buttons on product detail page]**
   * **[!UICONTROL Show buttons in mini cart preview]**
   * **[!UICONTROL Show buttons on cart page]**
1. Um Venmo als Zahlungsoption zu aktivieren, wählen Sie `Yes` für **[!UICONTROL Venmo Enabled]** aus.
1. Um Kredit- und Debitkarten als Zahlungsoption zu aktivieren (PayPal-Smart-Button), wählen Sie `Yes` für **[!UICONTROL Credit and Debit Card Enabled]** aus.
1. Um die Option [PayPal-Zahlung später](payments-options.md#pay-later-button) zu aktivieren/deaktivieren, wählen Sie `Yes`/`No` für **[!UICONTROL PayPal Pay Later Enabled]** aus.
1. Um den Debugging-Modus zu aktivieren, wählen Sie `Yes` für **[!UICONTROL Debug Mode]** aus (`No` deaktiviert ihn).
1. Um Ihre Änderungen zu speichern, klicken Sie auf **[!UICONTROL Save Config]** .
1. Navigieren Sie zu **[!UICONTROL System]** > **[!UICONTROL Cache Management]** und klicken Sie dann auf **[!UICONTROL Flush Cache]**, um alle ungültigen Caches zu aktualisieren.

### Konfigurationsoptionen

| Feld | Umfang | Beschreibung |
|---|---|---|
| [!UICONTROL Title] | Shop-Ansicht | Fügen Sie den Text hinzu, der während des Checkouts als Titel für diese Zahlungsoption in der Ansicht Zahlungsmethode angezeigt werden soll. Optionen: Textfeld |
| [!UICONTROL Payment Action] | Website | Die [Zahlungsaktion](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods#payment-actions){target="_blank"} für die angegebene Zahlungsmethode. Optionen: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Skip Review] | Shop-Ansicht | Steuern Sie in [!DNL Payment Services] 2.17.0 oder höher die Händler-Überprüfungsseite für den PayPal Express-Checkout. Legen Sie dies auf `[!UICONTROL No]` fest, um die Seite nach dem PayPal-Zahlungsmodal anzuzeigen, oder auf `[!UICONTROL Yes]`, um sie zu überspringen. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]`. Standard: `[!UICONTROL Yes]`. |
| [!UICONTROL Display Pay Later Message] | Website | Aktivieren oder deaktivieren Sie die PayPal-Nachricht Pay Later im Warenkorb, auf der Produktseite, im Mini-Warenkorb und während des Checkout-Flusses. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Configure Messaging] | Shop-Ansicht | Ändern Sie die PayPal-Messaging-Stile Später bezahlen . Optionen: `[!UICONTROL Product page]` / `[!UICONTROL Cart]` |
| [!UICONTROL Show buttons on checkout page] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL PayPal payment buttons] auf der Kaufbestätigungsseite. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons at start of checkout] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL PayPal payment buttons] zu Beginn des Checkout-Flusses. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | Shop-Ansicht | Die Sortierreihenfolge für die angegebene Zahlungsmethode auf der Kasse. `Numeric Only` Wert |
| [!UICONTROL Show buttons on product detail page] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL PayPal payment buttons] auf der Produktdetailseite. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons in mini cart preview] | Shop-Ansicht | [!DNL PayPal payment buttons] in der Vorschau des Mini-Warenkorbs aktivieren oder deaktivieren. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons on cart page] | Shop-Ansicht | Aktivieren oder deaktivieren Sie [!DNL PayPal payment buttons] in auf der Warenkorbseite. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL App Switch] | Shop-Ansicht | Diese Option gilt nur für **US**-Händler und -Käufer. Wenn diese Option aktiviert ist, werden alle Express PayPal-Zahlungen über die PayPal-Mobile-App ausgeführt, sofern verfügbar. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Contact Preference] | Shop-Ansicht | Diese Option gilt nur für **US**-Händler und -Käufer. Wenn auf **ja** gesetzt, werden die E-Mail-Adresse und Telefonnummer des Käufers im PayPal-Zahlungsmodal angezeigt. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Venmo Enabled] | Shop-Ansicht | Aktivieren oder deaktivieren Sie die Zahlungsoption Venmo, in der die Zahlungsschaltflächen angezeigt werden. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Credit and Debit Card Enabled] | Shop-Ansicht | Aktivieren oder deaktivieren Sie die Kreditkarten- und Debitkartenoptionen, wenn die Zahlungsschaltflächen angezeigt werden. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL PayPal Pay Later Enabled] | Shop-Ansicht | Aktivieren oder deaktivieren Sie die Option „PayPal Später bezahlen“, wenn die Zahlungsschaltflächen angezeigt werden. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | Website | Aktivieren oder Deaktivieren des Debug-Modus. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Lokale Zahlungsmethoden

Lokale Zahlungsmethoden (Local Payment Methods, LPMs) unterstützen neben bestehenden kartenbasierten Optionen auch regionsspezifische und lokale Zahlungsmethoden wie Banküberweisungen und lokalisierte Zahlungslösungen. Händler können verfügbare LPMs direkt in der Commerce-Konfiguration aktivieren oder deaktivieren. Weitere Informationen zu verfügbaren Methoden finden Sie unter [Zahlungsoptionen](payments-options.md#local-payment-methods).

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Erweitern Sie im linken Bereich **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]**.
1. Erweitern Sie den Abschnitt _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Erweitern Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;den Abschnitt&#x200B;_[!UICONTROL Local Payment Methods]_.
1. Wählen Sie für **[!UICONTROL Active]** `Yes` aus, um LPMs zu aktivieren, oder `No`, um sie zu deaktivieren.
1. Geben Sie für **[!UICONTROL Title]** den Text ein, der während des Checkouts als Name der Zahlungsmethode angezeigt werden soll. Dieser Titel wird auch im Auftragsraster angezeigt.
1. Wählen Sie für **[!UICONTROL Allowed Payment Methods]** die gewünschten Zahlungsmethoden aus. Die verfügbaren Methoden hängen von der Rechnungsadresse des Käufers und der Basiswährung der Website ab.
1. Geben Sie für **[!UICONTROL Sort Order]** einen numerischen Wert ein, um die Anzeigeposition von LPMs in der Liste der verfügbaren Zahlungsmethoden zu bestimmen.
1. Um Ihre Änderungen zu speichern, klicken Sie auf **[!UICONTROL Save Config]**.
1. Navigieren Sie zu **[!UICONTROL System]** > **[!UICONTROL Cache Management]** und klicken Sie dann auf **[!UICONTROL Flush Cache]**, um alle ungültigen Caches zu aktualisieren.

### Konfigurationsoptionen

| Feld | Umfang | Beschreibung |
|---|---|---|
| [!UICONTROL Active] | Website | Aktivieren oder Deaktivieren von lokalen Zahlungsmethoden. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | Shop-Ansicht | Der Name der Zahlungsmethode, der beim Checkout und im Auftrags-Raster angezeigt wird. Optionen: [!UICONTROL text field] |
| [!UICONTROL Allowed Payment Methods] | Website | Select welche LPMs zu bieten sind. Die Methoden sind nur für Kunden sichtbar, deren Rechnungsadresse und Website-Währung den Anforderungen der Methode entsprechen. Optionen: `Bancontact` / `BLIK` / `eps` / `iDEAL` / `MyBank` / `Przelewy24` |
| [!UICONTROL Sort Order] | Shop-Ansicht | Die Anzeigeposition der LPM-Gruppe innerhalb der Liste der verfügbaren Zahlungsmethoden. Diese Einstellung gilt für alle LPMs als Gruppe; einzelne LPMs können nicht unabhängig voneinander sortiert werden. `Numeric Only` Wert |

>[!NOTE]
>
>Jede lokale Zahlungsmethode (LPM) hat spezifische Länder- und Währungsanforderungen. Eine Zahlungsmethode wird nur angezeigt, wenn das Land der Rechnungsadresse des Kunden und die Basiswährung der Website diesen Anforderungen entsprechen. Beispielsweise wird Bancontact nur für Kunden mit einer belgischen Rechnungsadresse angezeigt, wenn die Basiswährung EUR ist.

## Positionen

Positionen senden detaillierte Bestellinformationen an PayPal, einschließlich Produktdetails, Mengen und Preise. Das System aktiviert diese Funktion standardmäßig. Weitere Informationen finden Sie unter [Zeileneinträge](line-items.md).

### Konfigurationsoptionen

| Feld | Umfang | Beschreibung |
|---|---|---|
| [!UICONTROL Line Items Enabled] | Website | Senden von Zeileneinträgen und Aufschlüsselung des Betrags an PayPal aktivieren oder deaktivieren. Deaktivieren Sie diese Einstellung, wenn Sie Erweiterungen von Drittanbietern verwenden, die benutzerdefinierte Gebühren hinzufügen, die von [!DNL Payment Services] nicht unterstützt werden. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Schaltflächenstil

Sie können auch die _[!UICONTROL Button style]_&#x200B;Optionen der Zahlungs-Schaltflächen konfigurieren:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Erweitern Sie im linken Bereich **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]**.
1. Erweitern Sie den Abschnitt _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Erweitern Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;den Abschnitt&#x200B;_[!UICONTROL PayPal Smart Button Styling]_.
1. Um das Layout festzulegen, wählen Sie `Vertical` oder `Horizontal` für **[!UICONTROL Layout]**
1. Um die Farbe festzulegen, wählen Sie aus den verfügbaren Farben in **[!UICONTROL Color]**.
1. Um die Form festzulegen, wählen Sie `Rectangular` oder `Pill` für **[!UICONTROL Shape]** aus.
1. Um die Standardhöhe zu verwenden, wählen Sie `Yes` oder `No` für **[!UICONTROL Use Default Height]** aus.
1. Um die benutzerdefinierte Höhe festzulegen, fügen Sie die gewünschte Pixelhöhe für **[!UICONTROL Height]** hinzu.
1. Um den Slogan festzulegen, wählen Sie `Yes` oder `No` für **[!UICONTROL Tagline]** aus.
1. Um Ihre Änderungen zu speichern, klicken Sie auf **[!UICONTROL Save Config]** .
1. Navigieren Sie zu **[!UICONTROL System]** > **[!UICONTROL Cache Management]** und klicken Sie dann auf **[!UICONTROL Flush Cache]**, um alle ungültigen Caches zu aktualisieren.

### Konfigurationsoptionen

| Feld | Umfang | Beschreibung |
|--- |--- |--- |
| [!UICONTROL Layout] | Shop-Ansicht | Definieren Sie den Stil des Layouts für PayPal-Zahlungsschaltflächen. Optionen: `[!UICONTROL Vertical]` / `[!UICONTROL Horizontal]` |
| [!UICONTROL Color] | Shop-Ansicht | Farbe der PayPal-Zahlungs-Buttons definieren. Optionen: [!UICONTROL Blue] / `[!UICONTROL Gold]` / `[!UICONTROL Silver]` / `[!UICONTROL White]` / `[!UICONTROL Black]` |
| [!UICONTROL Shape] | Shop-Ansicht | Definieren Sie die Form der PayPal-Zahlungsschaltflächen. Optionen: `[!UICONTROL Rectangular]` / `[!UICONTROL Pill]` |
| [!UICONTROL Use Default Height] | Shop-Ansicht | Definiert, ob die PayPal-Zahlungs-Schaltflächen eine Standardhöhe verwenden. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Height] | Shop-Ansicht | Definieren Sie die Höhe der PayPal-Zahlungs-Schaltflächen. Standardwert: keiner |
| [!UICONTROL Label] | Shop-Ansicht | Definieren Sie den Titel, der in den PayPal-Zahlungs-Schaltflächen angezeigt wird. Optionen: `[!UICONTROL PayPal]` / `[!UICONTROL Checkout]` / `[!UICONTROL Buynow]` / `[!UICONTROL Pay]` / `[!UICONTROL Installment]` |
| [!UICONTROL Tagline] | Shop-Ansicht | Aktiviert das Slogan. Optionen: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Leeren des Cache

Wenn Sie die Konfiguration in _Einstellungen_ ändern, leeren Sie den Cache manuell, damit Ihr Store die neuesten Konfigurationen anzeigt.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL System]** > **[!UICONTROL Cache Management]**.
1. Klicken Sie auf **[!UICONTROL Flush Cache]**, um alle ungültigen Caches zu aktualisieren.

Wenn ein Cache-Typ in der Cache-Management-Tabelle den Status `INVALIDATED` hat, zeigt Ihr Store möglicherweise nicht die neueste Konfiguration für dieses Element an. Leeren Sie den Cache, um Ihren Store zu aktualisieren und die neueste Konfiguration anzuzeigen.

Um sicherzustellen, dass Ihr Store die richtige Konfiguration anzeigt, löschen Sie regelmäßig den Cache[&#128279;](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/tools/cache-management).

## Rollen konfigurieren

Um sicherzustellen, dass Admin-Benutzerinnen und -Benutzer Bestellungen in Commerce Admin erstellen und verwalten können, aktivieren Sie [!DNL Payment Services]-spezifische Ressourcen für Benutzerrollen.

Informationen zum Verwalten von Rollen finden Sie unter [Benutzerrollen](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/user-accounts/permissions-user-roles).

Beim Zuweisen von Ressourcen zur Rolle müssen Sie Folgendes auswählen:

* **Mit[!DNL Payment Services]** bezahlen: Diese Ressource stellt sicher, dass bei der Erstellung einer Bestellung in der Admin [!DNL Payment Services] Kreditkarten als Zahlungsmethode verfügbar sind. Wenn Sie die übergeordnete Ressource **Aktionen** auswählen, wird diese Ressource ebenfalls ausgewählt.

* **[!DNL Payment Services]** - Diese Ressource umfasst die Ressourcen **Dashboard** und **SaaS Services Proxy**, die ebenfalls ausgewählt werden müssen. Sie stellen sicher, dass [!DNL Payment Services] im Menü _Verkauf_ angezeigt wird.

  ![Zahlungsdienstressourcen](assets/roles-payments.png){width="400" zoomable="yes"}


## Kartengewölbe

Sie können eine Funktion aktivieren, mit der Ihre Kunden ihre Kreditkarteninformationen in ihrem eigenen Konto speichern können, um sie für zukünftige Käufe zu verwenden.

Sie können in der Admin-Instanz auch das Vaulting von Karten verwenden, um nachfolgende Bestellungen für Bestandskunden abzuschließen.

Aktivieren oder deaktivieren Sie das Vaulting von Karten in den [Einstellungen für Kreditkartenfelder](#credit-card-fields).

Weitere Informationen finden Sie unter [Kreditkartenabwicklung](vaulting.md).

## 3DS

3DS schützt Kunden und Händler vor betrügerischen Aktivitäten in ihren Geschäften und ermöglicht die Einhaltung von EU-Standards.

Aktivieren oder deaktivieren Sie 3DS in den Einstellungen [Kreditkartenfeld](#credit-card-fields).

Weitere Informationen finden Sie unter [3DS in Sicherheit](security.md#3ds).

## Mehrere PayPal-Konten verwenden

In [!UICONTROL Payment Services] können Sie mehrere PayPal-Konten innerhalb von **einem** Händlerkonto auf Website-Ebene verwenden. Wenn Sie beispielsweise Geschäfte in mehreren Ländern betreiben (die unterschiedliche [Währungen](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/currency/currency) verwenden) oder Adobe Commerce für einige Teile Ihres Unternehmens, aber nicht für _alle_ verwenden möchten, können Sie Ihr Händlerkonto so einrichten, dass mehrere PayPal-Konten verwendet werden.

Weitere Informationen zur Hierarchie von Websites, Stores und Store-Ansichten finden Sie unter [Site, Store und View Scope](https://experienceleague.adobe.com/en/docs/commerce-admin/start/setup/websites-stores-views).

Um ein **anderes PayPal-Konto mit einer einzelnen Website** vom Administrator zu verbinden, nachdem **global** Commerce Services und PayPal-Onboarding abgeschlossen sind, verwenden Sie **[!UICONTROL Connect different account]** unter **[!UICONTROL Website]** Bereich. Siehe [Ein anderes PayPal-Konto für eine Website verbinden](#connect-a-different-paypal-account-for-a-website).

Weitere Informationen zum Konfigurieren von Bereichen für mehrere PayPal-Konten über CLI finden Sie unter [Befehlszeilenkonfiguration](configure-cli.md#configure-scope-via-cli).
