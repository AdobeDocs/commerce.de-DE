---
title: '[!DNL Payment Services] für Hyvä Checkout installieren'
description: Installieren und konfigurieren Sie das Kompatibilitätsmodul Payment Services für Hyvä Checkout.
role: Admin, Developer
feature: Payments, Checkout, Install, Paas
badgePaas: label="Nur PaaS" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: c6d8e4ba578069e1b3ed22100aa81233d92bdfd4
workflow-type: tm+mt
source-wordcount: '340'
ht-degree: 1%
---

# [!DNL Payment Services] für Hyvä Checkout installieren

Installieren Sie das Kompatibilitätsmodul [!DNL Payment Services], um [!DNL Payment Services] mit Hyvä Checkout auf [!DNL Adobe Commerce] in der Cloud oder lokal oder [!DNL Magento Open Source] zu verwenden.

## Anforderungen

| Komponente | Erforderliche Version |
| --- | --- |
| [!DNL Adobe Commerce] oder [!DNL Magento Open Source] | 2.4.6 oder höher |
| [!DNL Payment Services] (`magento/payment-services`) | 2.17.0 oder höher |
| Hyvä Checkout | 1.3.6 oder höher |
| PHP | Eine von der installierten Commerce-Version unterstützte Version |

Vor der Installation des Kompatibilitätsmoduls:

* [Installieren [!DNL Payment Services]](install.md), [Onboarding](onboard.md) abschließen und [Erweiterung konfigurieren](configure-admin.md).
* Überprüfen Sie, ob Hyvä Checkout aktiv ist.
* Stellen Sie sicher, dass Sie Composer-Zugriff auf die Magento- und Hyvä-Repositorys haben.

## Installieren des Moduls

Führen Sie die folgenden Befehle aus dem Commerce-Projekt-Stammverzeichnis aus.

Für [!DNL Adobe Commerce] in der Cloud-Infrastruktur integrieren Sie diese Änderungen in den Build- und Bereitstellungs-Workflow Ihres Projekts. Siehe [Installieren der [!DNL Payment Services] Erweiterung](install.md) für die Konventionen zur Cloud- und On-Premise-Installation.

1. Installieren Sie das Paket:

   ```bash
   composer require magento/hyva-checkout-adobe-payment-services
   ```

1. Aktivieren Sie das Modul und aktualisieren Sie die Datenbank:

   ```bash
   bin/magento module:enable Magento_PaymentServicesHyvaCheckout
   bin/magento setup:upgrade
   ```

1. Kompilieren Sie nur im Produktionsmodus die Injektion von Abhängigkeiten und stellen Sie statische Inhalte bereit:

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy en_GB
   ```

   Ersetzen Sie `en_GB` durch das Gebietsschema oder die Gebietsschemata, die von Ihrer Bereitstellung verwendet werden.

1. Löschen Sie den Cache:

   ```bash
   bin/magento cache:clean
   ```

## Zahlungsmethoden konfigurieren

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Erweitern Sie im linken Bereich **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]**.
1. Erweitern Sie **[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]** und dann **[!UICONTROL Payment Services]**.
1. Konfigurieren Sie die Zahlungsmethoden und Platzierungen, die Sie auf der Produktseite, im Mini-Warenkorb und auf der Warenkorbseite anbieten möchten. Siehe [Apple Pay](configure-admin.md#apple-pay), [Google Pay](configure-admin.md#google-pay) und [PayPal-Zahlungsschaltflächen](configure-admin.md#paypal-payment-buttons), einschließlich „Später bezahlen“ und „Venmo“.
1. Klicken Sie auf **[!UICONTROL Save Config]**, um Ihre Änderungen zu speichern.
1. Navigieren Sie zu **[!UICONTROL System]** > **[!UICONTROL Cache Management]** und klicken Sie dann auf **[!UICONTROL Flush Cache]**, um alle ungültigen Caches zu aktualisieren.

Sie können **[!UICONTROL Hyvä Checkout Messages]** bei Bedarf auch anpassen. Standardmäßig sind alle Nachrichten aktiviert und die Nachrichtendauer beträgt 5 Sekunden.

## Verfügbarkeit und Einschränkungen

* Fastlane wird von den Hyvä-Kompatibilitätsmodulen nicht unterstützt und wird automatisch aus dem Hyvä Checkout ausgeblendet.
* Die Schaltflächen der digitalen Brieftasche werden nur angezeigt, wenn das Gerät, der Browser, das Land und die digitale Brieftasche des Käufers infrage kommen.
* Apple Pay erfordert die Überprüfung jeder Domain, in der die Schaltflächen verwendet werden. Siehe [Pay-Konfiguration für Apple](configure-admin.md#apple-pay).

Informationen zum Überprüfen der Zahlungseinstellungen finden Sie unter [Testen und Validieren](test-validate.md).
