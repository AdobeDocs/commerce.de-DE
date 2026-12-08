---
title: Fluss beim Onboarding von [!DNL Payment Services]
description: Verbinden Sie Ihre Instanz mit [!DNL Payment Services], indem Sie das Onboarding für Ihre Adobe Commerce-Bereitstellung mit Sandbox- und Produktionsschritten für PaaS, On-Premise und SaaS durchführen.
role: User
level: Intermediate
exl-id: 1ee8c660-0941-4378-a1d7-ae45de3de211
feature: Payments, Checkout, Integration, Paas, Saas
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
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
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
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '650'
ht-degree: 0%
---
# Fluss beim Onboarding von [!DNL Payment Services]

Für die ersten Schritte mit [!DNL Payment Services] müssen Sie einige Onboarding-Schritte ausführen. Wählen Sie als Anleitung die unten stehende Adobe Commerce-Option aus, die am besten mit der Instanz und der Version Ihres Unternehmens übereinstimmt.

Dieses Flussdiagramm zeigt den allgemeinen Prozess für das Onboarding von [!DNL Payment Services] in allen Versionen:

![Onboarding-Fluss](assets/flow-payment-services.png){width="700" zoomable="yes"}

Unten finden Sie Ihre spezifische Adobe Commerce-Version, die Sie mit [!DNL Payment Services] integrieren können.

## Hyvä-Implementierung

Wenn Ihr Geschäft Hyvä verwendet, schließen Sie [!DNL Payment Services] Installation, Onboarding und Konfiguration ab, bevor Sie das Kompatibilitätsmodul installieren. Anforderungen und Installationsanweisungen finden Sie unter [Hyvä-Designs](hyva-themes.md) und [Hyvä-Checkout](hyva-checkout.md).

## Instanz und Version identifizieren

### Adobe Commerce oder Magento Open Source | v2.4.7+

Diese Flussdiagramme zeigen den allgemeinen Prozess des Onboarding von [!DNL Payment Services] mit einem Adobe Commerce oder Magento Open Source, der neuer als v2.4.7 ist.

>[!BEGINTABS]

>[!TAB Sandbox]

Dieses Flussdiagramm zeigt den Onboarding-Sandbox-Prozess mit einer Adobe Commerce oder Magento Open Source, die neuer als v2.4.7 ist, wobei [!DNL Payment Services] in Adobe Commerce enthalten ist.

![Onboarding-Fluss](assets/flow-sandbox-configuration-onboarding-2.4.7.png){width="700" zoomable="yes"}

**Onboarding-Schritte für Versionen v2.4.7+ Teil 1: Sandbox**

1. [Instanz verbinden](connect.md#configure-commerce-services) mit Commerce Services. Diese Verbindung darf nur einmal pro Commerce-Instanz hergestellt werden. [!BADGE Nur PaaS]{type=Informative tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur)."}
1. [Einrichten des Sandbox-Service](sandbox.md#sandbox-onboarding)
1. Zahlungen in einer [Sandbox](sandbox.md#test-in-sandbox-environment)-Umgebung testen.

[![Weitere Informationen](assets/learn-more-button.svg)](https://helpx.adobe.com/de/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB Produktion]

Dieses Flussdiagramm zeigt die Produktionsschritte, die zum Aktivieren von [!DNL Payment Services] erforderlich sind.

![Onboarding-Fluss](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**Onboarding-Schritte für Versionen v2.4.7+ Teil 2: Produktion**

1. Um mit der Verarbeitung von Testzahlungen zu beginnen, [legen Sie  [!DNL Payment Services]  als Zahlungsmethode](production.md#set-payment-services-as-payment-method) im Sandbox-Modus fest.
1. [Berechtigung für Zahlungen anfordern](production.md#request-payments-entitlement-from-adobe), um Live-Onboarding zu aktivieren.
1. [Führen Sie das Onboarding von Händlern durch](production.md#complete-merchant-onboarding), um Live-Zahlungen für Ihre Commerce-Websites zu aktivieren.
1. [Rufen Sie Ihre [!DNL Payment Services] Händler-ID](production.md#configure-pricing-tier) ab und stellen Sie sie dem Vertrieb bereit, um die richtige Preisstufe zu konfigurieren.
1. [Aktivieren Sie [!DNL Payment Services] im Live-Modus](production.md#enable-live-payments), um mit der Verarbeitung von Live-Zahlungen zu beginnen.
1. Testen Sie Zahlungen in [Sandbox](sandbox.md#test-in-sandbox-environment)- und [Produktions-](production.md#test-in-production)-Umgebungen.

[![Weitere Informationen](assets/learn-more-button.svg)](production.md)

>[!ENDTABS]

### Adobe Commerce oder Magento Open Source | v2.4.0-2.4.6 [!BADGE Nur PaaS]{type=Informative tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur)."}

Diese Flussdiagramme zeigen den allgemeinen Prozess des Onboarding von [!DNL Payment Services] in den Versionen 2.4.0 bis 2.4.6 von Adobe Commerce oder Magento Open Source. Um mit dem Onboarding zu beginnen, laden Sie [!DNL Payment Services] herunter und installieren Sie es.

>[!BEGINTABS]

>[!TAB Sandbox]

Dieses Flussdiagramm zeigt die Sandbox-Schritte, die für das Onboarding von [!DNL Payment Services] mit Adobe Commerce oder Magento Open Source, Version 2.4.0 bis 2.4.6, erforderlich sind.

![Onboarding-Fluss](assets/flow-sandbox-installation-configuration-onboarding-2.4.0.png){width="700" zoomable="yes"}

**Onboarding-Schritte für Versionen v2.4.0-2.4.6 Teil 1: Sandbox**

1. [Installieren Sie bei Bedarf die  [!DNL Payment Services] Erweiterung](install.md#get-payment-services).
1. [API-Anmeldeinformationen abrufen](connect.md#obtain-api-credentials).
1. [Instanz verbinden](connect.md#configure-commerce-services) mit Commerce Services. Diese Verbindung darf nur einmal pro Commerce-Instanz hergestellt werden.
1. [Einrichten des Sandbox-Service](sandbox.md#sandbox-onboarding)
1. Zahlungen in einer [Sandbox](sandbox.md#test-in-sandbox-environment)-Umgebung testen.

[![Weitere Informationen](assets/learn-more-button.svg)](https://helpx.adobe.com/de/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB Produktion]

Dieses Flussdiagramm zeigt den allgemeinen Prozess für die Aktivierung von [!DNL Payment Services] in einer Produktionsumgebung mit Adobe Commerce oder Magento Open Source 2.4.0 bis 2.4.6.

![Onboarding-Fluss](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**Onboarding-Schritte für Versionen v2.4.0-2.4.6 Teil 2: Produktion**

1. Um mit der Verarbeitung von Testzahlungen zu beginnen, [legen Sie  [!DNL Payment Services]  als Zahlungsmethode](production.md#set-payment-services-as-payment-method) im Sandbox-Modus fest.
1. [Berechtigung für Zahlungen anfordern](production.md#request-payments-entitlement-from-adobe), um Live-Onboarding zu aktivieren.
1. [Führen Sie das Onboarding von Händlern durch](production.md#complete-merchant-onboarding), um Live-Zahlungen für Ihre Commerce-Websites zu aktivieren.
1. [Rufen Sie Ihre [!DNL Payment Services] Händler-ID](production.md#configure-pricing-tier) ab und stellen Sie sie dem Vertrieb bereit, um die richtige Preisstufe zu konfigurieren.
1. [Aktivieren Sie [!DNL Payment Services] im Live-Modus](production.md#enable-live-payments), um mit der Verarbeitung von Live-Zahlungen zu beginnen.
1. Testen Sie Zahlungen sowohl in [Sandbox](sandbox.md#test-in-sandbox-environment)- als auch in [Produktions-](production.md#test-in-production)-Umgebungen.

[![Weitere Informationen](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

>[!NOTE]
>
>Wenn Sie Ihre Commerce-Services nicht im Admin-Bereich (Teil 1) konfigurieren, können Sie keine Sandbox- oder Live-Zahlungen einrichten.

>[!MORELIKETHIS]
>
> * [Fehlerbehebung [!DNL Payment Services] bei der Installation](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-26826)
> * [PayPal-Sandbox-Konto nicht verifiziert](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-26836)
> * [Verzögerte [!DNL Payment Services] Berichtsdaten](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-26837)
> * [Der Test einer Kreditkarte schlägt bei der Verarbeitung von Zahlungen in einer Sandbox-Umgebung mit PayPal fehl](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-26825)
> * [Erweiterung  [!DNL Payment Services] deaktivieren](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/configure-store/extensions#manage-extensions-1)