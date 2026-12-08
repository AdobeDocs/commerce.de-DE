---
title: Hohlräume
description: Leerstellen ermöglichen es Ihnen, das Geld auf einem Kredit- oder Debitkartenkonto freizugeben, das durch eine Autorisierung für den Betrag eines Kaufs gesperrt oder beiseite gehalten wird.
exl-id: 029a7038-2812-46ce-b188-929a7a758d89
feature: Payments, Checkout, Paas, Saas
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
source-wordcount: '244'
ht-degree: 0%
---
# Hohlräume

[!DNL Payment Services] unterstützt die in Commerce vorhandenen Funktionen zum Annullieren von Transaktionen. Eine Stornierung gibt Geld auf einem Kredit- oder Debitkartenkonto frei, das von einer Autorisierung für den Kaufbetrag gehalten wird. Transaktionen können nur storniert werden, wenn die Zahlung noch nicht erfasst wurde.

* Wenn Ihr Store [so konfiguriert ist](https://experienceleague.adobe.com/de/docs/commerce-admin/config/sales/payment-methods/payment-methods#payment-actions){target="_blank"}, dass nur (nicht erfasste) Mittel am Point-of-Sale autorisiert werden, führt ein Kauf in Ihrem Store zu einer Bestellung mit dem Status `Processing` in der Commerce-Admin.

* Sie können auch [eine Bestellung](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/point-of-purchase/assist/customer-account-create-order){target="_blank"} stornieren, die nicht in Rechnung gestellt wurde. Nicht erfasste Berechtigungen werden im Rahmen dieses Abbruchs ebenfalls ungültig gemacht.

>[!NOTE]
>
>Die Stornierung einer Bestellung führt auch zur Stornierung, aber die Stornierung einer Bestellung führt nicht zu einem Trigger der Stornierung.

Weitere Informationen zu den grundlegenden Schritten, die eine Bestellung durchläuft, finden Sie unter [Workflow für Bestellungen](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/order-management/orders/order-processing){target="_blank"} im Kern-Benutzerhandbuch.

Weitere Informationen zur Funktion zum Annullieren und zum Annullieren einer Bestelltransaktion finden Sie unter [Verarbeitung einer Bestellung](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/order-management/orders/order-processing#process-an-order){target="_blank"} im Core-Benutzerhandbuch.
