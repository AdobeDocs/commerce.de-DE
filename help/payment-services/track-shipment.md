---
title: Sendungen in [!DNL Payment Services] verfolgen
description: Passen Sie [!DNL Payment Services] Sendungen und Tracking-Informationen an, die im PayPal-Händler-Dashboard angezeigt werden.
feature: Payments, Paas, Saas
exl-id: 17aede1f-56ae-441a-b723-3193e865e469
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
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '228'
ht-degree: 0%
---
# Sendungen in [!DNL Payment Services] verfolgen

[!DNL Payment Services] ermöglicht es Händlern, die Tracking-Informationen für eine Sendung in ihrem PayPal-Händler-Dashboard anzuzeigen.

Weitere Informationen zum Versandraster für Adobe Commerce finden Sie unter [Sendungen](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/shipments){target=_blank}.

## Funktionsweise der Sendungsverfolgung

Diese Funktion hängt davon ab, ob die Bestellung in Rechnung gestellt wurde, da PayPal eine `capture_id` erhalten muss, um die Tracking-Informationen zu verarbeiten. Wenn ein Händler seine Produkte vor der Erfassung ausliefert, werden die Tracking-Informationen nicht an PayPal gesendet.

>[!NOTE]
>
> Es wird empfohlen, pro Tracking-Nummer eine Sendung zu erstellen und der Sendung die richtigen Artikel zuzuordnen.

## Tracking-Nummer hinzufügen

Die folgenden Anweisungen führen Sie durch den Prozess zum Erstellen einer Sendung in Adobe Commerce mit [!DNL Payment Services]:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Orders]**.

1. Klicken Sie in der Spalte **[!UICONTROL Action]** für die ausgewählte Reihenfolge auf **[!UICONTROL View]**.

1. Klicken Sie auf **[!UICONTROL Ship]**.

1. Scrollen Sie nach unten zum Block **[!UICONTROL Payment & Shipping Method]** und klicken Sie auf **[!UICONTROL Add Tracking Number]** in **[!UICONTROL Shipping Information]**.

1. **[!UICONTROL Carrier]** festlegen.

1. Geben Sie **[!UICONTROL Title]** und **[!UICONTROL Number]** ein, um die Sendung zu verfolgen.

1. Klicken Sie auf **[!UICONTROL Submit Shipment]**.

>[!NOTE]
>
> Alternativ können Sie ein Versandmodul verwenden, um die Tracking-Nummer einzugeben. Stellen Sie sicher, dass das Versandmodul die Tracking-Nummer im Feld `tracking_number` speichert.

### Kompatibilität mit Dritten

Jede Erweiterung eines Drittanbieters ist mit der Funktionalität kompatibel, wenn eine Versandentität über die [Commerce-API](https://developer.adobe.com/commerce/webapi/rest/attributes#magentosalesapishipmentrepositoryinterface){target=_blank} erstellt wird.
