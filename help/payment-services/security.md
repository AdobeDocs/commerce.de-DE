---
title: Sicherheit und Compliance
description: Überprüfen Sie die Sicherheits- und Compliance-Anforderungen für Ihre Site.
exl-id: 083c5a12-1d78-48b5-b9e3-612b104ce7e0
feature: Payments, Checkout, Compliance
redirect_from: https://experienceleague.adobe.com/docs/commerce-merchant-services/payment-services/security.html?lang=de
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
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '727'
ht-degree: 0%
---
# Sicherheit und Compliance

Die Sicherheit ist in [!DNL Payment Services] von größter Wichtigkeit, und es werden keine von der Private oder Payment Card Industry (PCI) regulierten Informationen über Ihre [!DNL Payment Services] weitergeleitet.

## Commerce-Sicherheit

[!DNL Adobe Commerce] und [!DNL Magento Open Source] unterstützen verschiedene Sicherheitsfunktionen.

Siehe [Sicherheit](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/security/security){target="_blank"} im Core-Benutzerhandbuch, um Best Practices für die Sicherheit zu überprüfen und zu erfahren, wie Sie Admin-Sitzungen und Anmeldeinformationen verwalten, CAPTCHA implementieren und Website-Einschränkungen verwalten.

## PCI-Compliance

Die Zahlungskartenbranche (Payment Card Industry, PCI) hat eine Reihe von Anforderungen für Unternehmen festgelegt, die Zahlungen per Kreditkarte über das Internet akzeptieren. Neben der Aufrechterhaltung einer sicheren Umgebung sind Händler, die mit Kreditkarteninformationen von Kunden umgehen, dafür verantwortlich, einige Standardrichtlinien zu erfüllen.

Weitere Informationen finden Sie unter [Richtlinien zur PCI-Konformität](https://experienceleague.adobe.com/de/docs/commerce-admin/start/compliance/payments/compliance-pci){target="_blank"}.

Händler können einen [Selbstbewertungsfragebogen (SAQ)](https://www.pcisecuritystandards.org/merchants/){target="_blank"} ausfüllen, der ein Selbstvalidierungstool zur Bewertung der Sicherheit für Karteninhaberdaten ist.

### Kreditkartenfelder

Bei Kreditkartenfeldern werden keine PCI-regulierten Daten über Ihre Services weitergeleitet. Sie müssen diese Daten nicht speichern oder pflegen, was die Bedenken hinsichtlich der PCI-Compliance erheblich verringert.

### 3DS

PCI 3-D Secure (3DS) ermöglicht die Authentifizierung des Käufers bei seinem Kreditkartenaussteller bei Online-Kreditkartenkäufen. Diese zusätzliche Sicherheitsebene trägt dazu bei, Online-Betrug zu verhindern, und ist im Rahmen der EU-Compliance-Vorschriften erforderlich.

[!UICONTROL Payment Services] bietet 3DS-Funktionen, mit denen Händler die EU-Vorschriften einhalten und Kunden und Händler vor betrügerischen Aktivitäten in ihren Geschäften schützen können.

Wenn Sie ein Händler in der EU oder Großbritannien sind, für den die 3DS-Konformität erforderlich ist, müssen Sie 3DS manuell aktivieren (standardmäßig ist dies `Off`) in der [Konfigurationsverwaltung](configure-admin.md#credit-card-fields).

3DS wird für die **[Kreditkartenfelder](configure-admin.md#credit-card-fields)** und **[[!DNL Google Pay]](configure-admin.md#google-pay)** unterstützt. Jede Zahlungsmethode verfügt im Administrator über eine eigene Einstellung für die sichere 3D-Authentifizierung, die auf `Always`, `When required` oder `Off` festgelegt werden kann.

In [!DNL Payment Services] 2.17.0 oder höher können Kundinnen und Kunden, die mit einer [gespeicherten Kreditkarte](vaulting.md) zahlen, auch die vom Aussteller erforderlichen Herausforderungen bei der 3DS-Authentifizierung abschließen. Eine gespeicherte Karte befreit eine Zahlung nicht von der vom Kartenaussteller geforderten Authentifizierung.

>[!IMPORTANT]
>
>Die 3DS-Anforderung gilt für Transaktionen, bei denen sich das Unternehmen und die Bank des Karteninhabers im [Europäischen Wirtschaftsraum](https://www.efta.int/eea) (EWR) und in Großbritannien befinden. Händler in den Vereinigten Staaten benötigen kein 3DS, können es aber bei Bedarf für ihre Transaktionen aktivieren.

Bestellungen, die vom Händler- oder Ladenpersonal für den Käufer aufgegeben werden, sind nicht mit 3DS-Compliance-Maßnahmen konfiguriert. Wenn der Kartenaussteller jedoch 3DS erfordert, kann dieser Schritt unabhängig von der Konfiguration [!UICONTROL Payment Services] nicht umgangen werden.

>[!MORELIKETHIS]
>
> * Weitere Informationen finden Sie unter [3DS in den Einstellungen](configure-admin.md#3ds).
> * Weitere Informationen zu bestimmten Kreditkarten für 3DS-Tests finden Sie in der Dokumentation für PayPal-Entwickler unter [Testkarten](https://developer.paypal.com/v5/expanded/3d-secure/test-scenarios).

### Kartengewölbe

Wenn ein Käufer [seine Kreditkartendaten tresor- oder „speichert“-](vaulting.md) für zukünftige Käufe in Ihren Stores, werden nur minimale Kreditkartendaten mit dem Käufer geteilt (letzte vier Ziffern, das Ablaufdatum der Karte und die Kartenmarke). Kreditkartenangaben werden beim Zahlungsdienstleister gespeichert. Wenn eine Karte abläuft oder sie die gespeicherten Informationen nicht mehr benötigen, können sie dieses Token löschen, damit die Informationen vom Zahlungsdienstleister nicht mehr gespeichert werden.

Weitere Informationen finden Sie unter [Kreditkartenabwicklung](vaulting.md).

### PayPal-Zahlungstasten

Mit PayPal-Zahlungs-Buttons werden keine PCI-regulierten Daten über Ihre Services weitergeleitet. Sie müssen diese Daten nicht speichern oder pflegen, was die Bedenken hinsichtlich der PCI-Compliance erheblich verringert.

Aus Sicherheitsgründen gibt PayPal die Rechnungsadresse beim Checkout nicht weiter - nur Land, E-Mail und Name werden verwendet. Optional können Sie den PayPal-Checkout Ihrer Website aktivieren, um die vollständige Rechnungsadresse zurückzugeben, indem Sie sich an PayPal wenden und einen Prüfprozess durchführen.

PayPal bietet auch einen integrierten Betrugsschutz, der maschinelles Lernen nutzt, um Sie bei der Betrugsbekämpfung zu unterstützen. Weitere Informationen finden Sie in der [Dokumentation zum Verkäuferschutz von PayPal](https://www.paypal.com/us/webapps/mpp/security/seller-protection).

## Schutz vor Betrug

Mit der [Signifiyd-Erweiterung](https://commercemarketplace.adobe.com/signifyd-module-connect.html) können Sie den automatischen Schutz vor Betrug für Zahlungs-Services aktivieren. Weitere Informationen finden Sie unter [Signifikante Betrugssicherheit](fraud-protection.md).

PayPal bietet in der Entwicklerdokumentation weitere Optionen für den [Schutz vor Betrug](https://www.paypal.com/us/cshelp/article/what-is-fraud-protection-help1014){target=_blank}:

* Weitere Informationen finden Sie unter [Betrugsschutz erweitert](https://www.paypal.com/us/enterprise/fraud-protection-advanced#fraud-protection-advanced){target=_blank}.
* Weitere Informationen finden Sie unter [Chargeback-Schutz](https://www.paypal.com/us/cshelp/article/what-is-chargeback-protection-help608){target=_blank}.
