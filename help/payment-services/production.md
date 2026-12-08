---
title: '[!DNL Payment Services] für Produktion aktivieren'
description: Schließen Sie den Onboarding-Prozess ab, indem Sie [!DNL Payment Services] für die Produktion aktivieren.
exl-id: 3b1269e8-127b-47f8-9738-9722a5737c63
feature: Payments, Checkout, Configuration, Install, Paas, Saas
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
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '1110'
ht-degree: 0%
---
# [!DNL Payment Services] für Produktion aktivieren

Sie können den Service in die Produktion übernehmen und den [Onboarding-Prozess](onboard.md) gemäß den Schritten in diesem Thema abschließen, nachdem Sie:

* [!BADGE Nur PaaS]{type=Informative tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur)."} [Installieren](install.md) der Erweiterung „Payment Services“
* Nur [!BADGE PaaS]{type=Informative tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur)."} [Instanz konfigurieren und verbinden](connect.md)
* [Einrichten](sandbox.md) und [Testen](test-validate.md) der Sandbox

## [!DNL Payment Services] als Zahlungsmethode festlegen

Nachdem Sie [Ihre Commerce-Services konfiguriert](connect.md#configure-commerce-services) haben und entweder [Sandbox-Tests](sandbox.md#sandbox-onboarding) oder [Live-Zahlungen](#enable-live-payments) aktiviert haben, müssen Sie [!DNL Payment Services] als Zahlungsmethode festlegen.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Klicken Sie auf **[!UICONTROL Enable Payment Services]**.

   Diese Option ist sichtbar, wenn Sie [!DNL Payment Services] noch nicht als Zahlungsmethode für eine oder mehrere Ihrer Websites konfiguriert haben.

   Sie werden zum Bereich „Einstellungen“ in der Startansicht weitergeleitet, in dem die entsprechenden Optionen erweitert sind (**[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Settings]_). Dort können Sie die [!DNL Payment Services] Optionen als [Zahlungsmethode](https://experienceleague.adobe.com/de/docs/commerce-admin/config/sales/payment-methods/payment-methods){target="_blank"} aktivieren.

1. Legen Sie in _[!UICONTROL General Configuration]_&#x200B;**[!UICONTROL Enable]**&#x200B;auf `Yes` fest.
1. Legen Sie **[!UICONTROL Payment Action]** sowohl für _[!UICONTROL Credit Card Fields]_&#x200B;als auch für&#x200B;_[!UICONTROL PayPal payment buttons]_ auf einen der folgenden Werte fest:

   | Einstellung | Beschreibung |
   |---|---|
   | `Authorize` | Genehmigt den Kauf und hält die Mittel zurück. Der Betrag wird erst abgehoben, wenn er vom Händler „eingezogen“ wurde. |
   | `Authorize and Capture` | Genehmigt den Kauf und der Händler „erfasst“ die Gelder. |

   >[!IMPORTANT]
   >
   >[!DNL Payment Services] unterstützt partielle Aufnahmen. Ein Händler kann Teile einer Bestellung teilweise erfassen (Rechnung). Sie können beispielsweise jedes Element einzeln erfassen oder jetzt ein Element und den Rest später.

   Berechtigte Händler mit einer PayPal-Übernahmevereinbarung können auch [Übererfassung](over-capture.md) in [!DNL Payment Services] 2.17.0 oder höher aktivieren. Für die Übererfassung muss **[!UICONTROL Payment Action]** auf `Authorize` gesetzt sein, wobei die Erfassung später während der Fakturierung durchgeführt wird.

1. Klicken Sie auf **[!UICONTROL Save]**.
1. Klicken Sie auf **[!UICONTROL Go to Payment Services]**, um zur Startseite von [!DNL Payment Services] zurückzukehren.
1. [Cache löschen](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/tools/cache-management).

   Das Löschen sollte nach jeder Konfigurationsänderung erfolgen.

Weitere Informationen zum Konfigurieren von Kreditkartenfeldern und PayPal-Zahlungsschaltflächen finden Sie unter [Konfigurieren [!DNL Payment Services]](configure-admin.md).

## Umfassendes Onboarding von Händlern

Der nächste Schritt bei der Aktivierung Ihrer Stores mit Payment Services besteht darin, das Live-Onboarding abzuschließen.

Payment Services bietet [**erweiterte** (vollständig unterstützt) und **Standard** (Express-Checkout) Zahlungsoptionen](../payment-services/payments-options.md#standard-vs-advanced-payments-experience) und Onboarding-Flüsse, je nach dem Land, in dem Sie tätig sind, und Ihrem bevorzugten Zahlungserlebnis.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Klicken Sie auf **[!UICONTROL Live onboarding]**.

   Diese Option ist sichtbar, wenn Sie das Live-Onboarding für [!DNL Payment Services] noch nicht abgeschlossen haben.

1. Wählen Sie im Modal _Select - Ihr Land_ das Land aus, von dem aus Sie arbeiten.

   Payment Services bietet derzeit vollständige Unterstützung für alle Zahlungsoptionen in [fünf Ländern](compatibility.md#compatibility.md#standard-vs-advanced-payment-services-experience). Payment Services bietet Express Checkout-Funktionen (eine Untergruppe von Zahlungsoptionen) für alle anderen Länder, die in der Länderliste dargestellt sind.

   Das Land, das Sie aus der Liste auswählen, bestimmt die Zahlungsoptionen, und der Onboarding-Ablauf -[Erweitert](#advanced-onboarding) (vollständig unterstützt) oder [Standard](#standard-onboarding) (Express-Checkout) - steht Ihnen zur Verfügung.

>[!TIP]
>
> Sobald Sie sich für eine Onboarding-Option entschieden haben und mit ihr fortfahren - Standard oder Erweitert -, müssen Sie das Onboarding erneut abschließen, um ein Upgrade oder ein Downgrade von Ihrer ursprünglichen Auswahl durchzuführen.

### Erweitertes Onboarding

Dieser Onboarding-Fluss ist für Händler in [&#x200B; vollständig unterstützten Ländern](compatibility.md#accepted-credit-cards-and-currencies) verfügbar.

Nachdem das Land ausgewählt wurde:

1. Wählen Sie im angezeigten Modal **Erweitert** aus.

   Für die Option **Standard** fahren Sie mit dem [Standard-Onboarding-Ablauf](#standard-onboarding) fort.

1. Klicken Sie auf **Weiter**.
1. Fahren Sie mit dem PayPal-Fluss für das vollständig unterstützte erweiterte Onboarding fort und verwenden Sie Ihre PayPal-Kontoanmeldeinformationen (nicht Ihre Sandbox-Kontoanmeldeinformationen) _oder_, um sich für ein neues PayPal-Konto anzumelden.

>[!IMPORTANT]
>
>Für **Erweitertes Onboarding** müssen Händler [Zahlungsansprüche anfordern](#request-payments-entitlement-from-adobe), um das Live-Onboarding zu aktivieren.

### Standard-Onboarding

Dieser standardmäßige Onboarding-Ablauf ist für Händler in verfügbaren Ländern verfügbar, für die [nur Express-Checkout-Support](compatibility.md#accepted-credit-cards-and-currencies) bereitgestellt wird.

Nachdem das Land ausgewählt wurde:

1. Klicken Sie im angezeigten Modal _Zahlungsdienstleistungsvereinbarung_ auf den Link **Zahlungsdienstleistungsvereinbarung**, um die Adobe Commerce-Zahlungsdienstleistungsvereinbarung anzuzeigen.
1. Klicken Sie im Modal _Zahlungsdienstleistungsvereinbarung_ auf **Ich akzeptiere**.
1. Fahren Sie mit dem PayPal-Fluss für das Express-Checkout-Onboarding fort und verwenden Sie Ihre PayPal-Kontoanmeldeinformationen (nicht Ihre Sandbox-Kontoanmeldeinformationen) oder melden Sie sich für ein neues PayPal-Konto an.

>[!IMPORTANT]
>
>[Die Felder für Apple Pay und Kreditkarten](../payment-services/payments-options.md) sind für das **Standard-Onboarding** nicht verfügbar.

## E-Mail-Adresse bestätigen

1. Navigieren Sie in der Admin-Seitenleiste zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**

   Die Schaltfläche _[!UICONTROL Live onboarding]_&#x200B;ist nicht mehr sichtbar, und es wird ein Textfeld &quot;[!UICONTROL Live payments pending]&quot; angezeigt.

   In diesem Textfeld werden Sie möglicherweise auch aufgefordert, Ihre E-Mail-Adresse mit PayPal zu bestätigen, um das Onboarding abzuschließen.

1. Wenn Sie aufgefordert werden, Ihre E-Mail-Adresse zu bestätigen, überprüfen Sie Ihre E-Mail auf die von PayPal gesendete Bestätigungsnachricht und klicken Sie, um Ihre E-Mail-Adresse zu bestätigen.
1. Navigieren Sie in der Admin-Seitenleiste zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Aktualisieren Sie Ihr Browser-Fenster.

   Wenn das Onboarding eines PayPal-Händlers genehmigt wurde, sollte eine Benachrichtigung angezeigt werden, die angibt, dass sich Ihr Zahlungssystem im Sandbox-Modus befindet und keine Live-Zahlungen verarbeitet.

   >[!IMPORTANT]
   >
   >Wenn Sie die Zustimmung zu [!DNL Payment Services] für [!DNL Adobe Commerce] und [!DNL Magento Open Source] zur Verarbeitung Ihrer Zahlungen (in Ihren PayPal-Kontoeinstellungen) widerrufen, können Bestellungen in Ihrem Geschäft nicht von [!DNL Payment Services] verarbeitet werden. Auf Ihrer Zahlungsdienste-Startseite wird ein Warnhinweis zur widerrufenen Einwilligung angezeigt.

## Zahlungsansprüche von Adobe anfordern

Damit Ihre Stores live gehen können, fordern Sie Zahlungsansprüche von Adobe an (nur für [Erweitertes Onboarding](#advanced-onboarding)):

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Klicken Sie auf **[!UICONTROL Get Live Payments]** auf Ihrer Startseite [!DNL Payment Services].

   ![Berechtigungen anfordern](assets/request-entitlements.png){width="500" zoomable="yes"}

1. Füllen Sie das Formular aus.
1. Ein Mitglied des Vertriebsteams wird sich mit Ihnen in Verbindung setzen.

Alternativ können Sie unter [business.adobe.com](https://business.adobe.com/de/resources/payment-services.html) Zahlungsberechtigungen von Adobe anfordern.

>[!IMPORTANT]
>
>**Live-Onboarding** ist erst zugänglich, nachdem die Zahlungsansprüche genehmigt wurden.

## Preisstufe konfigurieren

[!DNL Payment Services] _Händler-ID_ abrufen:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Klicken Sie in der Startansicht auf **[!UICONTROL Settings]**. Weitere Informationen finden Sie unter [Startseite](payments-home.md).
1. Select erhält die erforderliche _Händler-ID_ und sendet sie an Ihren Kundenbetreuer, der die richtige Preisstufe konfiguriert.

Siehe [Verarbeitung von Stufe 2 und Stufe 3](levels-card-payment-transactions.md) für weitere Informationen zu Zahlungsvorgängen.

## Live-Zahlungen aktivieren

Eine _Produktions-Händler-ID_ wird automatisch generiert und in die [Konfiguration](configure-admin.md) eingefügt. Diese ID darf nicht geändert werden.

Live-Zahlungen aktivieren:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Klicken Sie auf der Startseite oben rechts auf der Seite auf **[!UICONTROL Settings]**. Weitere Informationen finden Sie unter [Startseite](payments-home.md).
1. Legen Sie im Abschnitt _[!UICONTROL General Configuration]_&#x200B;**[!UICONTROL Payment mode]**&#x200B;auf `Production` fest.
1. Klicken Sie auf **[!UICONTROL Save]**.
1. [Cache löschen](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/tools/cache-management){target="_blank"}.

   >[!IMPORTANT]
   >
   >Wenn Sie Ihren Cache nicht löschen, können Kunden die PayPal-Zahlungsoptionen während des Checkouts nicht sehen.

Wenn Sie zurück zur Startseite von [!DNL Payment Services] navigieren, wird die Sandbox-Zahlungsmodusmeldung nicht mehr angezeigt, da Sie jetzt Live-Zahlungen verarbeiten.

Informationen zu den Konfigurationsoptionen für ältere Versionen finden Sie unter [Konfigurieren in der Admin](configure-admin.md).

>[!IMPORTANT]
>
>Wenn Sie die Einwilligung zur Verarbeitung Ihrer Zahlungen an [!DNL Payment Services] widerrufen (in den Einstellungen Ihres PayPal-Kontos), können Bestellungen in Ihrem Geschäft nicht von [!DNL Payment Services] bearbeitet werden. Wenn Sie die Zahlungsverarbeitung wieder aktivieren möchten, müssen Sie das Onboarding erneut abschließen. Auf Ihrer Zahlungsdienste-Startseite wird ein Warnhinweis zur widerrufenen Einwilligung angezeigt.

## Test in Produktion

Es wird dringend empfohlen, Zahlungen in der Produktion mit echten Kreditkarten und Banken zu testen, bevor Sie diese Funktion Käufern offenlegen.

Weitere Informationen finden Sie unter [Testen und Validieren](test-validate.md).
