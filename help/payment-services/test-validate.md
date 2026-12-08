---
title: Testen und Validieren
description: Tests und Validierung helfen sicherzustellen, dass [!DNL Payment Services] erwartungsgemäß funktioniert und die besten Zahlungsoptionen für Ihre Kunden bereitstellt
exl-id: 95b4615e-73b0-41e8-83e2-e65a0b22f10f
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
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 0%
---
# Testen und Validieren

Bevor Sie [!DNL Payment Services] für [!DNL Adobe Commerce] und [!DNL Magento Open Source] Ihren Käufern bereitstellen, sollten Sie es in Ihrer Sandbox-Umgebung _und_ in der Produktion testen. Tests und Validierung helfen sicherzustellen, dass [!DNL Payment Services] erwartungsgemäß funktioniert und die besten Zahlungsoptionen für Ihren Store und Ihre Kunden bereitstellt.

## Testen in Sandbox-Umgebung

Das Testen von [!DNL Payment Services] in einer Sandbox-Umgebung ist ein wichtiger Validierungsschritt, auch wenn es sich um eine simulierte Umgebung handelt, die nur mit der PayPal-Sandbox und nicht mit echten Banken und Händlern verbunden ist.

1. Schließen Sie mit [Kreditkartenfeldern](payments-options.md#credit-card-fields) oder einer der [PayPal-Zahlungsschaltflächen](payments-options.md#paypal-payment-buttons) eine erfolgreiche Kasse in Ihrem Geschäft ab. Weitere Informationen zur Verwendung gefälschter Kreditkarten zum Testen finden Sie unter [Testen von Anmeldeinformationen](#testing-credentials).
1. Erfassen Sie die abgeschlossene Bestellung (wenn Ihre Zahlungsaktion [auf `Authorize and Capture`](production.md#set-payment-services-as-payment-method) gesetzt ist), [erstatten](refunds.md) oder [ungültig](voids.md).

Sie können auch [eine Rechnung](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/order-management/invoices#create-an-invoice){target="_blank"} für eine Bestellung erstellen, wenn Ihre Zahlungsaktion auf `Authorize` statt `Authorize and Capture` gesetzt ist.

1. Zeigen Sie die Transaktion und andere Informationen innerhalb von 24-48 Stunden im Bericht [Auszahlungen](payouts.md) an.

1. Details zur Bestellung finden Sie im Bericht [Status der Bestellzahlung](order-payment-status.md).

### Testen von lokalen Entwicklungsumgebungen

Wenn Sie PayPal-, PayLater- und Venmo-Zahlungsmethoden in lokalen Entwicklungsumgebungen testen möchten, muss Ihre Umgebung über das Internet zugänglich sein. Diese Zahlungsmethoden verwenden einen [Server-seitigen Versand-Callback](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module), bei dem PayPal mit Ihrer Commerce-Instanz kommunizieren muss, um Versandoptionen abzurufen und Gesamtwerte zu berechnen.

>[!INFO]
>
>Um genaue Ergebnisse zu erhalten, testen Sie immer mit einer barrierefreien URL. Wenn Sie keine URL verwenden, auf die über das Internet zugegriffen werden kann, kann der Versandrückruf nicht funktionieren, was zu einem anderen Checkout-Ablauf führt als die Produktion.

So stellen Sie Ihre lokale Umgebung bereit:

1. Verwenden Sie einen Tunneling-Service wie [ngrok](https://ngrok.com/), um eine öffentlich zugängliche URL für Ihre lokale Umgebung zu erstellen.

1. Aktualisieren Sie Ihre Commerce-Basis-URL-Konfiguration, damit sie mit der Netzwerk-URL übereinstimmt:

   ```bash
   bin/magento config:set web/unsecure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento config:set web/secure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento cache:flush
   ```

1. Beenden Sie Ihre Tests mit den Zahlungsmethoden PayPal, PayLater oder Venmo.

1. Stellen Sie nach Abschluss des Tests Ihre ursprüngliche Basis-URL-Konfiguration wieder her.

Wenn die Reaktionszeit des Endpunkts mehr als 5 Sekunden beträgt, zeigt PayPal eine Fehlermeldung im Popup an.

#### Apple Pay Lokale Entwicklung

Apple Pay erfordert eine zusätzliche Konfiguration für die lokale Entwicklung. Apple Pay verwendet die Domain-Registrierung, um zu überprüfen, ob Ihre Website berechtigt ist, Apple Pay-Zahlungen zu akzeptieren. Das bedeutet, dass Apple Ihre Domain erreichen muss, um eine Domain-Überprüfungsdatei unter `/.well-known/apple-developer-merchantid-domain-association` zu validieren.

Für die lokale Entwicklung muss Ihre Umgebung die folgenden Anforderungen erfüllen:

* **Öffentlich zugänglich**. Apple muss Ihre Domain über das Internet erreichen können.
* **HTTPS-Protokoll**, Apple Pay funktioniert nur bei sicheren Verbindungen.

Die Verwendung eines Tunneldienstes wie [ngrok](https://ngrok.com/) erfüllt beide Anforderungen. Nach der oben beschriebenen Einrichtung von ngrok [registrieren Sie Ihre Sandbox-Domain](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains) bei PayPal mithilfe der URL **ngrok**.

### Testen von Anmeldeinformationen

Beim Testen und Validieren Ihrer Sandbox müssen Sie gefälschte Kreditkartennummern verwenden, damit Sie keine echten Gebühren für ein vorhandenes Kreditkartenkonto erstellen.

Verwenden Sie den Kreditkartengenerator von PayPal, um [zufällige Kreditkarteninformationen](https://developer.paypal.com/credit-card-number-generator) zum Testen zu generieren.

So testen Sie Apple Pay im Sandbox-Modus:

* Erstellen Sie ein [Apple Sandbox-Tester-Konto](https://developer.apple.com/apple-pay/sandbox-testing/#create-a-sandbox-tester-account), einschließlich gefälschter Kreditkarten- und Rechnungsinformationen.
* [Sandbox-Domains registrieren](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains).

>[!NOTE]
>
>Die Sandbox-Zahlungsabwicklung von PayPal ist manchmal langsam und der Service kann gelegentlich ausfallen. Diese Situation ist kein Hinweis auf die Geschwindigkeit und Effizienz der Verarbeitung von Live-Produktzahlungen.

## Test in Produktion

Es wird dringend empfohlen, [!DNL Payment Services] in der Produktion mit echten Kreditkarten und Banken zu testen, bevor Sie diese Funktion Käufern offenlegen. Obwohl das Testen von [!DNL Payment Services] in Sandbox wichtig ist, sind Tests in der Produktion die zuverlässigste Methode, um sicherzustellen, dass [!DNL Payment Services] wie erwartet funktioniert.

Sie können [!DNL Payment Services] in der Produktion mit einer der folgenden Methoden testen:

* Wählen Sie einen Zeitpunkt aus, zu dem Sie wissen, dass Käufer keine Bestellungen aufgeben.
* Verwenden Sie einen Webstore, auf den Käufer vorübergehend nicht zugreifen können, der Ihnen jedoch zum Testen zur Verfügung steht.

Testen Sie Ihre Produktion mit echten Kreditkarten und PayPal-Konten und testen Sie den gesamten Lebenszyklus einer Zahlung, einschließlich Erfassung und Rückerstattung. Wenn Sie den gesamten Checkout- und Zahlungsfluss während des Tests abschließen, erhalten Sie ein klares Bild davon, wie Ihre [!DNL Payment Services]-Funktionen funktionieren werden, wenn Live-Käufer sie verwenden.

Stellen Sie sicher, dass die Informationen auf den Kontoauszügen für die Zahlungsmethoden, die Sie in Produktionstests verwenden, korrekt und erwartet sind (einschließlich der Beschreibung Ihres Unternehmens).

### Testen von Apple Pay in der Produktion

Um Apple Pay im Produktionsmodus zu testen, müssen Sie [Ihre Produktions-Domains registrieren](https://developer.paypal.com/v5/apple-pay/integrate#register-your-live-domain-on-paypal).
