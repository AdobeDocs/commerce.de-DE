---
title: Deutlicher Schutz vor Betrug
description: Automatisierten Betrugsschutz für [!DNL Payment Services] mit Signify aktivieren.
role: Admin, User
level: Intermediate
feature: Payments, Checkout, Configuration, Security, Paas, Saas
exl-id: 440296bb-a6ff-408b-8195-3027916e4f84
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
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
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
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 0%
---
# Deutlicher Schutz vor Betrug

Sie können den automatischen Betrugsschutz für [!DNL Payment Services] mit der Erweiterung [Signifyd](https://commercemarketplace.adobe.com/signifyd-module-connect.html) aktivieren.

Adobe Commerce unterstützt Signifyd-Versionen 5.4.0 und höher. [!DNL Payment Services] unterstützt Signifikante Flüsse vor und nach der Authentifizierung.

Die Signifyd/[!DNL Payment Services]-Integration deckt Kreditkarten, Debitkarten, Tresorkarten, den Checkout über den Admin sowie PayPal- und Apple-Zahlungsmethoden ab. Während einige Details der Transaktionen nicht zwischen Payment Services und Signifyd geteilt werden, bietet Signifyd eine umfassende Risikoabdeckung für alle Zahlungsmethoden und gewährleistet so einen hohen Schutz.

>[!CAUTION]
>
> [Fastlane](payments-options.md#fastlane-button) ist nicht mit Signifyd kompatibel.

Weitere Informationen zum Installieren und Konfigurieren der Erweiterung finden Sie in der [Signifyd-Dokumentation](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#downloadandinstallingmagento2extension).

## Onboarding

Kommunizieren Sie direkt mit Signifyd, um die Erweiterung für die Verwendung mit [!DNL Payment Services] zu integrieren. Es ist keine [!DNL Payment Services]-Konfiguration erforderlich. Sie können die Significed-Erweiterung in Admin konfigurieren, sobald sie installiert ist. Signify verwaltet jeden Support im Zusammenhang mit dieser Erweiterung.

Beim Onboarding mit Signified müssen Sie:

1. Kontakt Angegeben, um ein neues Konto einzurichten.
1. Standardmäßig ist Signifyd [auf die Zulassungsliste gesetzt](https://github.com/signifyd/magento2/blob/main/docs/RESTRICT-PAYMENTS.md), um sicherzustellen, dass Signifyd keinen Trigger für andere Zahlungsoptionen bildet, die es derzeit nicht unterstützt. Wenn Sie eine bestimmte Zahlungsmethode einschränken möchten, müssen Sie Änderungen vornehmen.
1. Bestätigen Sie mit Signifyd, dass PayPal keine Bestellungen zurückweist, die von Signifyd genehmigt werden könnten. Dies erfolgt über die Betrugsschutzeinstellung des Händlers in PayPal.
1. Aktivieren Sie die Signify-Erweiterung, um kompatibel mit [!DNL Payment Services] zu sein:
   * Bei Verwendung von [!DNL Payment Services] im Modus _Live_ muss sich SignifyID im Produktionsmodus befinden.
   * Bei Verwendung von [!DNL Payment Services] im Modus _Sandbox_ muss sich SignifyID im Testmodus befinden.

## Konfiguration

Da Signifyd einige Aktionen bei Ihren Bestellungen durchführt, muss die Erweiterung so konfiguriert werden, dass sie sich entsprechend der Zahlungsaktion verhält, die Sie für [!DNL Payment Services] festgelegt haben.

Diese Konfigurationsoptionen sind nicht mit den Zahlungsdiensten und der Signified-Integration kompatibel:

* Wenn [!DNL Payment Services] mit der Zahlungsaktion _`Authorize` konfiguriert ist und_ Signifyd sich im Modus `PostAuth` befindet, wobei die Option _[!UICONTROL Decline Guarantees]_&#x200B;auf **gesetzt ist: Gutschrift erstellen**.

  Grund: [!DNL Payment Services] erstellt eine Autorisierungstransaktion, die Signifyd dann versucht, zurückzuerstatten.


* [!DNL Payment Services] ist für die `Authorize and Capture` Zahlungsaktion _konfiguriert und_ Signifyd befindet sich im Modus `PostAuth`, wobei die Option _[!UICONTROL Decline Guarantees]_&#x200B;auf **gesetzt ist, um die Bestellung zu stornieren**.

  Grund: [!DNL Payment Services] erstellt eine Erfassungstransaktion, die Signifyd dann zu annullieren versucht.


Weitere Informationen zum [Konfigurieren der Erweiterung](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#configuringmagento2extension) finden Sie in der SignifyID-Dokumentation.

Weitere Informationen zu den Auftrags-Workflows [&#128279;](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#howmagento2works) finden Sie in der SignifyID-Dokumentation .
