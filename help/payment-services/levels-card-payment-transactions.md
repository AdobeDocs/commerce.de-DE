---
title: Verarbeitung der Ebenen 2 und 3
description: Verarbeitungsebenen für Kartenzahlungen innerhalb von [!DNL Payment Services] Transaktionen.
role: Admin
feature: Payments, Paas, Saas
exl-id: db8993fe-dd6f-48b5-9e7b-69a0f2e08552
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
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '363'
ht-degree: 0%
---
# Verarbeitung der Ebenen 2 und 3

[!DNL Payment Services] bietet erweiterte Kartenverarbeitungsfunktionen, mit denen Händler ihre Zahlungsvorgänge optimieren und Interbankenentgelte senken können. Es stehen drei Ebenen der Kartenverarbeitung zur Verfügung, die jeweils unterschiedliche Anforderungen an Transaktionsdaten aufweisen.

>[!CAUTION]
>
> [Fastlane](payments-options.md#fastlane-button)-Bestellungen enthalten keine Daten der Stufe 2/Stufe 3, Zeileneinträge und Aufschlüsselung des Betrags.

## Datenanforderungen pro Verarbeitungsebene

![Transaktionsbericht](assets/level-processing-details.png){width="500" zoomable="yes"}

[!DNL Payment Services] erfasst diese Daten und bietet detaillierte Berichte zu Ihren Zahlungsvorgängen.

## Verfügbare Verarbeitungsstufen nach Kartennetzwerk

![Kartendetails](assets/cards-details-level-processing.png){width="500" zoomable="yes"}

Weitere Informationen finden Sie in der Dokumentation zu PayPal Developer unter [Zahlungsverarbeitung](https://developer.paypal.com/expanded/level2-level3-processing){target=_blank}.

### Stufe 1

Stufe 1 ist die häufigste, erfordert weniger Informationen und verursacht daher im Allgemeinen höhere Interbankenentgelte als Transaktionen, die mit Daten der Stufe 2 oder 3 verarbeitet werden, die in der Regel mit Unternehmens- und Kaufkreditkarten zusammenhängen.

### Ebene 2 und 3

[!DNL Payment Services] Händler auf Interchange Plus (IC++) können sich für die Verarbeitung auf Level 2/Level 3 qualifizieren, wenn sie zusätzliche Transaktionsdetails an Kartennetze liefern und bestimmte Qualifikationskriterien erfüllen. Diese Werte sind besonders für Händler von Vorteil, die große Mengen an Einkaufs- oder Firmenkarten abwickeln, da sie zu erheblichen Kosteneinsparungen führen können. Die Bereitstellung detaillierter Daten der Ebenen 2 oder 3 kann:

* Niedrigere Verarbeitungsgebühren und Optimierung der Gesamtkosten
* Betrug verhindern, Prozessorisiken senken
* Verbesserung der Transaktionssicherheit

Siehe [Was ist IC++?](https://www.paypal.com/us/brc/article/what-is-interchange-plus-plus){target=_blank} Weitere Informationen finden Sie in der Entwicklerdokumentation zu PayPal .

## Zahlungsvorgänge mit Karten der Stufen 2 und 3 in [!DNL Payment Services]

Um sich für die Verarbeitung auf Stufe 2 oder Stufe 3 zu qualifizieren, müssen die Händler die vorherigen Informationen übermitteln, obwohl es die Kartennetzwerke sind, die letztendlich bestimmen, für welche Stufe eine Transaktion bei der Verarbeitung qualifiziert ist.

Weitere Informationen finden Sie in der Entwicklerdokumentation zu PayPal in den häufig gestellten Fragen zur Zahlungsabwicklung [&#128279;](https://www.paypal.com/us/cshelp/article/ts2278?_ga=1.131773126.875104296.1712843492){target=_blank}.

Die Verarbeitung der Ebenen 2 und 3 ist für [!DNL Payment Services] Händler auf Store-Ebene standardmäßig deaktiviert.

Level 2 und Level 3 Verarbeitung sind verfügbar, wenn Sie bereits IC++ Preise verwenden. Um diese Funktion zu aktivieren, können Sie dies über die [Befehlszeilenschnittstelle (CLI](configure-cli.md)) tun.

>[!IMPORTANT]
>
>Bei Fragen wenden Sie sich bitte an Ihren [!DNL Payment Services] Account Manager.
