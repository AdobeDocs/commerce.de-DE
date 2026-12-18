---
title: '[!DNL Google Pay] einrichten'
description: Akzeptieren Sie [!DNL Google Pay] über den MCP-Server des Erstkäufers mit [!DNL Payment Services], einschließlich des Zahlungsflusses, der von Ihnen implementierten Komponenten und des Beispiel-Codes.
role: Admin, Developer
feature: Storefront, Integration, Payments
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 0%
---

# [!DNL Google Pay] einrichten

Käufer können mit [!DNL Google Pay] in einer Web- oder Chat-Oberfläche oder über einen Agenten bezahlen, der in ihrem Namen handelt. Der MCP-Server von Shopper übernimmt die Commerce-Seite der Zahlung. Ihr Programm erfasst das Token [!DNL Google Pay], genehmigt es mit [!DNL PayPal] und gibt die Bestellung auf.

>[!NOTE]
>
>Checkout- und Zahlungs-Tools sind in [Early Access](early-access.md). [!DNL Google Pay] über den MCP-Server von Shopper ist für [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal und für [!DNL Adobe Commerce as a Cloud Service] nur in Nordamerika (NA), der Europäischen Union (EU), Großbritannien (UK), Singapur (SG) und Australien (AU) verfügbar. Es ist noch nicht in Indien (IN) und Japan (JP) verfügbar.

## Voraussetzungen {#prerequisites}

- [[!DNL Payment Services]](/help/payment-services/guide-overview.md) ist integriert, wobei [[!DNL Google Pay]](/help/payment-services/payments-options.md#google-pay-button) aktiviert ist.
- Die Zahlungsaktion für [!DNL Google Pay] ist auf **[!UICONTROL Authorize]** oder **[!UICONTROL Authorize and Capture]** (**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Sales]**>**[!UICONTROL Payment Methods]**>_[!UICONTROL [!DNL Payment Services]]_ > _[!UICONTROL Google Pay]_) festgelegt. Siehe [Konfigurieren [!DNL Google Pay]](/help/payment-services/configure-admin.md#google-pay).
- Sie sind dafür verantwortlich, die Nutzungsbedingungen der [!DNL Google Pay]-API, die Richtlinie zur akzeptablen Nutzung und die Markenrichtlinien zu erfüllen.
- Die Checkout-Seite wird über HTTPS bereitgestellt.

## Von MCP-Server des Erstkäufers bereitgestellt {#provided}

| Tool | Verwenden |
| --- | --- |
| `get_payment_configuration` | [!DNL PayPal] Client-ID, Händler-ID und Umgebung |
| `get_cart` | Warenkorb insgesamt; bestätigt, dass Adressen und Versandinformationen festgelegt sind. |
| `create_payment_order` | Erstellt den Zahlungsauftrag. Gibt die Auftrags-ID [!DNL PayPal] und die Zahlungsauftrags-ID zurück. |
| `set_payment_method` | Legt [!DNL Google Pay] als Zahlungsmethode des Warenkorbs fest |
| `place_order` | Platziert die Bestellung. Commerce autorisiert oder erfasst die Zahlung |

Weitere Informationen zu den einzelnen Tools finden Sie in der [Tools-Referenz](tools-reference.md#checkout).

## Was Sie implementieren {#implement}

| Komponente | Zweck |
| --- | --- |
| Konfiguration von [!DNL Google Pay] | [!DNL PayPal] `GetGooglePayConfig` aufrufen, um die Gateway-Einstellungen für die [!DNL Google Pay]-Anfrage zu erhalten |
| Token-Sammlung | Web: Schaltfläche [!DNL Google Pay] und Zahlungsbogen. Agent: Die Agentenplattform gibt `paymentMethodData` zurück. |
| Zahlungsgenehmigung | [!DNL PayPal] `ApproveGooglePayPayment` aufrufen, um das Token an die Bestellung [!DNL PayPal] anzuhängen |
| Abrechnung | Ausführen der Zahlungsschritte in der richtigen Reihenfolge im Anwendungscode |

## Zahlungsstrom {#payment-flow}

1. Legen Sie die Lieferadresse, Rechnungsadresse und Versandmethode für den Warenkorb fest. Siehe [Bestellung aufrufen für den Gast-Checkout](tools-reference.md#guest-checkout).
1. Die [!DNL Google Pay]-Anfrage erstellen: `get_payment_configuration`, dann [!DNL PayPal] `GetGooglePayConfig`, mit der Gesamtsumme des Warenkorbs von `get_cart` als endgültigem Preis (`totalPriceStatus: FINAL`).
1. Ermitteln Sie das Token [!DNL Google Pay] des Käufers (`paymentMethodData`). Im Web die Schaltfläche [!DNL Google Pay] nur anzeigen, wenn `isReadyToPay` erfolgreich ist.
1. `create_payment_order` aufrufen.
1. [!DNL PayPal] `ApproveGooglePayPayment` mit dem Token und der [!DNL PayPal] Bestell-ID aufrufen.
1. `set_payment_method` mit beiden Bestell-IDs aufrufen.
1. `place_order` aufrufen und die Bestellnummer zurückgeben.

>[!IMPORTANT]
>
>Beim ersten Fehler anhalten. Wiederholen Sie die Schritte 4 bis 7 nicht automatisch, da bei jedem Schritt eine Zahlung erstellt oder geändert wird.

## Sicherheit und Zahlungsabwicklung {#security}

- Senden Sie das Token [!DNL Google Pay] nur an [!DNL PayPal]. Protokollieren Sie sie nicht und übergeben Sie sie nicht an ein Sprachmodell.
- Abrechnung im Programm-Code ausführen, nicht als Tool-Aufrufe, die von einem Sprachmodell ausgewählt wurden.
- 3-D sicher handhaben, wenn [!DNL PayPal] `PAYER_ACTION_REQUIRED` zurückgibt. In den Beispielen wird dies nicht behandelt.

## Test läuft {#testing}

- Verwenden der Sandbox [!DNL PayPal]. [!DNL Google Pay] wird im Modus `TEST` ausgeführt. Siehe [Sandbox-Tests](/help/payment-services/sandbox.md).
- [!DNL Google Pay]-Testkarten von [!DNL PayPal] verwenden, z. B. Visa `4566 2015 6284 9481`.
- Browser erlauben `http://localhost` lokale Tests.

## Beispiel-Code {#example-code}

`call_tool(name, args)` ist Ihr MCP-Client-Aufruf und gibt das geparste JSON-Ergebnis zurück. Agenten überspringen das Browser-Beispiel und übergeben `paymentMethodData` von der Agentenplattform an `settle_google_pay`.

### Server (Python) {#server-python}

```python
import httpx

METHOD = "payment_services_paypal_google_pay"
PAYPAL = {"sandbox": "https://www.sandbox.paypal.com", "production": "https://www.paypal.com"}
GOOGLE_ENV = {"sandbox": "TEST", "production": "PRODUCTION"}

GET_CONFIG = """
query getGooglePayConfig($clientId: String!, $merchantId: [String]!,
                         $merchantOrigin: String!) {
  googlePayConfig(clientId: $clientId, merchantId: $merchantId,
                  merchantOrigin: $merchantOrigin) {
    isEligible apiVersion apiVersionMinor countryCode
    allowedPaymentMethods {
      type
      parameters { allowedAuthMethods allowedCardNetworks billingAddressRequired
                   assuranceDetailsRequired billingAddressParameters { format } }
      tokenizationSpecification { type parameters { gateway gatewayMerchantId } }
    }
    merchantInfo { merchantOrigin merchantId }
  }
}"""

APPROVE = """
mutation ApproveGooglePayPayment($paymentMethodData: GooglePayPaymentMethodData!,
    $orderID: String!, $clientID: String!, $productFlow: String) {
  approveGooglePayPayment(paymentMethodData: $paymentMethodData, orderID: $orderID,
    clientID: $clientID, productFlow: $productFlow)
}"""


async def paypal(env, operation, query, variables):
    async with httpx.AsyncClient(timeout=10) as http:
        resp = await http.post(f"{PAYPAL[env]}/graphql?{operation}",
                               json={"query": query, "variables": variables},
                               headers={"x-app-name": "sdk-googlepay"})
    body = resp.json()
    if body.get("errors"):
        raise RuntimeError(f"{operation}: {body['errors'][0].get('message')}")
    return body["data"]


async def merchant(call_tool):
    config = await call_tool("get_payment_configuration", {"location": "CHECKOUT"})
    m = next(m for m in config["methods"] if m["code"] == METHOD)
    return m["provider_config"], m.get("environment") or "sandbox"


async def google_pay_request(call_tool, cart_id, origin):
    provider, env = await merchant(call_tool)
    gp = (await paypal(env, "GetGooglePayConfig", GET_CONFIG, {
        "clientId": provider["client_id"],
        "merchantId": [provider["merchant_id"]],
        "merchantOrigin": origin,  # e.g. "shop.example.com"
    }))["googlePayConfig"]
    if not gp["isEligible"]:
        raise RuntimeError("Merchant is not eligible for Google Pay")

    cart = (await call_tool("get_cart", {"cart_id": cart_id}))["data"]["cart"]
    total = cart["prices"]["grand_total"]
    return {
        "environment": GOOGLE_ENV[env],
        "apiVersion": gp["apiVersion"],
        "apiVersionMinor": gp["apiVersionMinor"],
        "allowedPaymentMethods": gp["allowedPaymentMethods"],
        "merchantInfo": gp["merchantInfo"],
        "transactionInfo": {
            "totalPriceStatus": "FINAL",
            "totalPrice": f"{total['value']:.2f}",
            "currencyCode": total["currency"],
            "countryCode": gp["countryCode"],
        },
    }


async def settle_google_pay(call_tool, cart_id, payment_method_data):
    provider, env = await merchant(call_tool)

    order = await call_tool("create_payment_order", {
        "cart_id": cart_id, "method_code": METHOD,
        "payment_source": "googlepay", "location": "CHECKOUT",
    })

    await paypal(env, "ApproveGooglePayPayment", APPROVE, {
        "paymentMethodData": payment_method_data,
        "orderID": order["id"],
        "clientID": provider["client_id"],
        "productFlow": "CUSTOM_DIGITAL_WALLET",
    })

    await call_tool("set_payment_method", {
        "cart_id": cart_id,
        "payment_method": {"code": METHOD, METHOD: {
            "payments_order_id": order["mp_order_id"],
            "paypal_order_id": order["id"],
            "payment_source": "googlepay",
        }},
    })

    placed = await call_tool("place_order", {"cart_id": cart_id})
    return {"order_number": placed["number"]}
```

### Browser {#browser}

```html
<div id="google-pay"></div>
<script src="https://pay.google.com/gp/p/js/pay.js"></script>
<script>
async function post(url, body) {
  const res = await fetch(url, { method: 'POST',
    headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });
  return res.json();
}

async function showGooglePay(cartId) {
  const req = await post('/payments/google-pay/request', { cart_id: cartId });
  const client = new google.payments.api.PaymentsClient({ environment: req.environment });
  const base = { apiVersion: req.apiVersion, apiVersionMinor: req.apiVersionMinor,
                 allowedPaymentMethods: req.allowedPaymentMethods };

  if (!(await client.isReadyToPay(base)).result) return;

  document.getElementById('google-pay').appendChild(client.createButton({
    buttonType: 'pay',
    allowedPaymentMethods: req.allowedPaymentMethods,
    onClick: async () => {
      const data = await client.loadPaymentData({ ...base,
        merchantInfo: req.merchantInfo, transactionInfo: req.transactionInfo });
      const res = await post('/payments/google-pay/complete',
        { cart_id: cartId, payment_method_data: data.paymentMethodData });
      alert(`Order #${res.order_number} placed`);
    },
  }));
}
</script>
```
