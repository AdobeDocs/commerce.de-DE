---
title: Kompatibilität für [!DNL Payment Services]
description: Erfahren Sie, ob [!DNL Payment Services] in Ihrem Land verfügbar ist und mit Ihrer Adobe Commerce-Version kompatibel ist.
role: User
level: Intermediate
feature: Payments, Checkout, Paas, Saas
exl-id: 4bef8429-5053-424d-806a-9e8b96295b1b
TQID: 'https://experienceleague.adobe.com/UUD0IiEiwh0sZKMkclOJtoC2bKYcmDN3WAWD16mfad4'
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '533'
ht-degree: 0%
---
# Kompatibilität für [!DNL Payment Services]

[!DNL Payment Services] ist für [!DNL Adobe Commerce as a Cloud Service], alle unterstützten Versionen von [!DNL Adobe Commerce on Cloud] und On-Premise sowie für Magento Open Source verfügbar. Versionsspezifische Informationen finden Sie auf der Seite [Lebenszyklusrichtlinie](https://experienceleague.adobe.com/de/docs/commerce-operations/release/planning/lifecycle-policy).

## Voraussetzungen

Um [!DNL Payment Services] zu verwenden, müssen Sie zunächst eine Verbindung mit Ihrer Commerce-Instanz herstellen. **Sie führen diese Verbindung nur einmal durch**.

1. Wenn Sie sich nicht sicher sind, ob Ihre Instanz verbunden ist, navigieren Sie zu **System** > Services > **Commerce Services Connector**, um Ihre API-Schlüssel und SaaS-Kennungsdetails anzuzeigen. Wenn diese Werte vorhanden sind, ist Ihre Instanz verbunden.

1. Wenn Sie weiterhin eine Verbindung zu Ihrer Instanz herstellen müssen, lesen Sie die Anweisungen auf der Seite [Commerce Services Connector](../landing/saas.md).

   >[!TIP]
   >
   > Weitere Informationen finden Sie in unserem Anleitungsvideo zum [Adobe Commerce Services Connector](https://experienceleague.adobe.com/de/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector).

1. Wenn Sie bereits eine Verbindung mit Ihrer Instanz hergestellt haben, navigieren Sie für die nächsten Schritte zur Seite [Onboarding](onboard.md).

>[!IMPORTANT]
>
> Alle für [!DNL Payment Services] berechtigten Händler können **einen Produktionsdatenbereich** und **zwei Testdatenbereiche** verwenden.

## Hyvä-Kompatibilität

Kompatibilitätsmodule sind für Hyvä Themes und Hyvä Checkout auf [!DNL Adobe Commerce] und [!DNL Magento Open Source] verfügbar. Unter [Voraussetzungen für Hyvä-Designs](hyva-themes.md#requirements) und [Voraussetzungen für das Auschecken von Hyvä](hyva-checkout.md#requirements) finden Sie unterstützte Versionen und Voraussetzungen.

## Standarderlebnis und erweitertes [!DNL Payment Services]-Erlebnis

[!DNL Payment Services] bietet **Standard** (Express-Checkout) und **Erweitert** (vollständig unterstützt) Zahlungsoptionen und Onboarding-Flüsse, je nach Land, in dem Sie tätig sind.

>[!NOTE]
>
> [!DNL Payment Services] bietet [Express-Checkout-Funktionen](../payment-services/payments-options.md) (eine Untergruppe von Zahlungsoptionen) für andere [verfügbare Länder während des Onboarding](../payment-services/production.md#complete-merchant-onboarding).

### Welche Option [!DNL Payment Services] ist die richtige für Sie?

>[!VIDEO](https://video.tv.adobe.com/v/3447927?captions=ger)

Weitere Informationen zum Einrichten der Erweiterung [!DNL Payment Services] finden Sie unter [Verbinden](connect.md).

>[!BEGINTABS]

>[!TAB Standard (Express-Checkout)]

![Check](assets/icon-check.png) PayPal-Checkout

![Scheck](assets/icon-check.png) PayPal Debit- oder Kreditkartenschaltfläche

![Überprüfen](assets/icon-check.png) benutzerdefinierter Checkout-Konfigurationen

![Überprüfen](assets/icon-check.png) Standardpreise

![check](assets/icon-check.png) **Verfügbar in über 200 Ländern**

[![Weitere Informationen](assets/learn-more-button.svg)](onboard.md)

>[!TAB Erweitert (vollständig unterstützt)]

![Scheck](assets/icon-check.png) Debitkarte

![Scheck](assets/icon-check.png) PayPal-Guthaben

![Scheck](assets/icon-check.png) Kreditkartenfelder

![Scheck](assets/icon-check.png) Apple-Bezahlschaltfläche

![Scheck](assets/icon-check.png) Google-Bezahlschaltfläche

![Scheck](assets/icon-check.png) PayPal-Zahlungs-Buttons

![Giftknopf prüfen](assets/icon-check.png)

![Scheck](assets/icon-check.png) PayPal Debit- oder Kreditkartenschaltfläche

![Scheck](assets/icon-check.png) Schaltfläche „Später bezahlen“

![Überprüfen](assets/icon-check.png) benutzerdefinierter Checkout-Konfigurationen

![Überprüfen](assets/icon-check.png) Angepasste Preise

![Überprüfen](assets/icon-check.png) (Preisfindungsfunktionen für L2/L3 - nur USA)

![Überprüfen](assets/icon-check.png) Verfügbar in 37 Ländern, darunter Australien, Belgien, Bulgarien, Deutschland, Kanada, China, Zypern, Dänemark, Estland, Finnland, Frankreich, Griechenland, Hongkong, Irland, Italien, Japan, Lettland, Liechtenstein, Litauen, Luxemburg, Malta, Mexiko, Niederlande, Norwegen, Österreich, Polen, Portugal, Rumänien, Singapur, Slowakei, Slowenien, Spanien, Schweden, Vereinigtes Königreich und Ungarn. **Verfügbare ausgehandelte Tarife in den Vereinigten Staaten (USA), Kanada (CA), Australien (AU), Frankreich (FR), Großbritannien (GB), Italien (IT), den Niederlanden (NL), Deutschland (DE)**

[![Weitere Informationen](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

Weitere Informationen zu Versionen und versionsspezifischen Informationen finden Sie auf den Seiten [Lebenszyklusrichtlinie](https://experienceleague.adobe.com/de/docs/commerce-operations/release/planning/lifecycle-policy) und [[!DNL Payment Services] Versionshinweise](release-notes.md).

Die vollständigen Anweisungen und den Start des Onboarding-Prozesses finden Sie unter [Erste Schritte mit [!DNL Payment Services]](onboard.md).

### Akzeptierte Kreditkarten und Währungen

[!DNL Payment Services] akzeptiert die Währungen der Länder, in denen es verfügbar ist. Weitere Informationen zum Einrichten von Währungskursen finden Sie unter [Währungskonfiguration](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/site-store/currency/currency-configuration).

Weitere Informationen zu den Währungen und Zahlungsmethoden, die mit PayPal-Produkten und -Services verfügbar sind, finden Sie auf den folgenden Seiten:

* [Dokumentation zu unterstützten Währungen](https://developer.paypal.com/reports/reference/supported-currencies).

* [Dokumentation zu Zahlungsmethoden](https://developer.paypal.com/payment-methods).
