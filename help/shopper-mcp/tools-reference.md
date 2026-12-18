---
title: MCP-Server-Tools-Referenz
description: Sehen Sie sich die Tools für Produkterkennung, Warenkorbverwaltung und Checkout an, die der MCP-Server von Shopper bereitstellt, einschließlich der Abhängigkeiten und der jeweiligen Anrufreihenfolge.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: afadc9ce864a922e23ec7931137ee6442e2d87e5
workflow-type: tm+mt
source-wordcount: '997'
ht-degree: 0%
---

# Tools-Referenz

MCP-Server von Shopper bietet Tools für Produkterkennung, Warenkorbverwaltung, Checkout und Zahlungen. Welche Tools verfügbar sind, hängt von Ihrer Bereitstellung ab. Siehe [Verfügbarkeit nach Bereitstellung](overview.md#availability). Die Live-Antwort `tools/list` für Ihre Verbindung ist autorisierend.

## Produkterkennung {#product-discovery}

| Tool | Zweck | Abhängigkeit oder Hinweis |
| --- | --- | --- |
| `product_search` | Produkte mit Phrase, Filtern, Sortierung und Paginierung suchen. | Erfordert [!DNL Live Search] auf [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal. |
| `searchable_attributes` | Listen Sie die Attributcodes auf, die zum Filtern und Sortieren verfügbar sind. | Erfordert [!DNL Live Search] auf [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal. Verwenden Sie diese Attributcodes in Suchfiltern. |
| `product_facets` | Gibt verfügbare Filterwerte und Zählungen für einen Suchkontext zurück. | Erfordert [!DNL Live Search] auf [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal. |
| `search_categories` | Suche nach Bewerberkategorien für eine Phrase. | Erfordert [!DNL Live Search] auf [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal. |
| `product_data` | Abrufen von Produktdetails nach genauer SKU. | Katalogdaten müssen verfügbar sein. Suchen Sie zuerst, wenn Sie die SKU finden müssen. |
| `product_variants` | Abrufen von Varianten und Optionskombinationen für ein konfigurierbares Produkt. | Katalogdaten müssen verfügbar sein. |
| `categories_data` | Rufen Sie eine Kategorie und bis zu drei Ebenen von untergeordneten Elementen nach Kategorie-ID ab. | Verwendet Commerce-Kategoriedaten. |
| `product_recommendations` | Abrufen von Empfehlungseinheiten für einen Produkt- und Seitenkontext. | Erfordert [!DNL Product Recommendations] auf [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal. |

## Warenkorb-Management {#cart-management}

Warenkorb-Tools, die auf den Warenkorb eines angemeldeten Käufers reagieren, erfordern eine Kundenauthentifizierung. Für Warenkorbflüsse von Gästen ist keine Authentifizierung erforderlich.

Senden Sie für Mandanten mit einem OAuth 2.0-Client in der MCP-Registrierung stattdessen `X-Agent-ID`, `X-Agent-Key` und `X-Session-Id`, und der MCP erhält das Token. Siehe die [vollständige Liste](./authentication/aco-agent.md#headers) der erforderlichen Kopfzeilen. Der MCP kann Folgendes zurückgeben:

- `auth_required`: `authorizationUrl` öffnen und erneut versuchen, nachdem der Webhook die Anmeldung bestätigt hat
- `session_id_required`
- `agent_auth_required`
- `auth_unavailable`

| Tool | Zweck | Abhängigkeit oder Hinweis |
| --- | --- | --- |
| `add_to_cart` | Erstellen Sie bei Bedarf einen Gästekorb und fügen Sie Produkte hinzu. | Speichern Sie die zurückgegebene Warenkorb-ID für spätere Vorgänge. |
| `get_cart` | Rufen Sie den Inhalt des Warenkorbs, Artikeldetails und Gesamtwerte ab. | Erfordert die Warenkorb-ID. |
| `remove_from_cart` | Entfernen Sie einen Artikel aus dem Warenkorb, indem Sie ihn nach UID sortieren. | Erfordert die Warenkorb-ID und den Artikel UID. |
| `update_cart_items` | Ändern Sie die Mengen vorhandener Artikel im Warenkorb. Eine Menge von `0` entfernt das Element. | Erfordert das Kunden-Token. |
| `merge_guest_cart` | Platzieren Sie einen Gästekorb im Warenkorb des Käufers, nachdem dieser sich angemeldet hat. Wenn der aktive Warenkorb des Käufers leer ist, wird der Gästekorb dem Käufer zugewiesen und behält seinen Checkout-Status bei (merge_strategy: „assigned„); andernfalls werden die Gastelemente mit dem Warenkorb des Käufers zusammengeführt und der Gästekorb wird deaktiviert (merge_strategy: „merged„). | Erfordert das Kunden-Token. |

## Checkout und Zahlung {#checkout}

Für den [Early Access](early-access.md) stehen Checkout- und Zahlungs-Tools nur in Nordamerika (NA), der Europäischen Union (EU), Großbritannien (UK), Singapur (SG) und Australien (AU) zur Verfügung. Sie sind in Indien (IN) und Japan (JP) noch nicht verfügbar. Siehe [Regionale Verfügbarkeit](early-access.md#regions).

| Tool | Zweck | Abhängigkeit oder Hinweis |
| --- | --- | --- |
| `set_guest_email` | Legen Sie die E-Mail-Adresse in einem Gastkorb fest. | Wird für den Gast-Checkout verwendet. |
| `set_shipping_address` | Legen Sie die Lieferadresse für den Warenkorb fest. | Erforderlich, bevor Sie Versandmethoden abrufen. |
| `get_available_shipping_methods` | Rufen Sie die Versandmethoden für den Warenkorb ab. | Zuerst die Lieferadresse festlegen. |
| `set_shipping_method` | Select ist eine Versandmethode. | Verwenden Sie eine Methode, die von `get_available_shipping_methods` zurückgegeben wird. |
| `set_billing_address` | Legen Sie die Rechnungsadresse fest oder geben Sie an, dass sie mit der Lieferadresse übereinstimmt. | Erforderlich, bevor Sie Zahlungsmethoden abrufen und eine Bestellung aufgeben. |
| `get_available_payment_methods` | Rufen Sie die für den Warenkorb verfügbaren Zahlungsmethoden ab. | Legen Sie zuerst die Rechnungsadresse fest. |
| `get_payment_configuration` | Listen Sie die [[!DNL Payment Services]](/help/payment-services/guide-overview.md) Zahlungsmethoden auf, die für einen Speicherort in einer Storefront aktiviert sind, z. B. Checkout oder Warenkorb. Schreibgeschützt. Benötigt keinen Warenkorb. | Erfordert [!DNL Payment Services]. Rufen Sie sie vor `create_payment_order` auf, um zu bestätigen, dass eine Wallet-Methode aktiviert ist. Wenn die Antwort einen `capability`-Wert enthält, ist die Methode für diesen Speicherort nicht aktiviert. |
| `create_payment_order` | Erstellen Sie eine [!DNL Payment Services] ([!DNL PayPal])-Bestellung für den Warenkorb. | Erfordert [!DNL Payment Services]. Rufen Sie sie vor `set_payment_method` für eine beliebige Wallet-Methode auf ([!DNL Google Pay], [!DNL Apple Pay] oder [!DNL PayPal] Smart-Buttons). Nicht idempotent: Bei jedem Aufruf wird eine neue [!DNL PayPal]-Reihenfolge erstellt. Wiederholen Sie den Vorgang daher nach einer Zeitüberschreitung oder einem Fehler erst, wenn Sie bestätigen, dass der frühere Aufruf fehlgeschlagen ist. |
| `set_payment_method` | Select ist eine Zahlungsmethode. | Verwenden Sie eine Methode, die für den Commerce-Store konfiguriert ist. Für eine [!DNL Payment Services]-Brieftaschenmethode übergeben Sie die von `create_payment_order` zurückgegebenen `mp_order_id` und `id`. |
| `get_payment_order` | Abrufen des Status einer [!DNL Payment Services] ([!DNL PayPal])-Bestellung. Schreibgeschützt. | Erfordert [!DNL Payment Services]. Bestätigen Sie, dass der Status &quot;`APPROVED`&quot; ist, bevor Sie `place_order` aufrufen. Wenn der Status immer noch `CREATED` ist, hat der Käufer die Zahlung nicht bestätigt und `place_order` schlägt fehl. |
| `place_order` | Senden Sie den Warenkorb als Bestellung. | Irreversibel. Erfordert Warenkorbartikel, eine Rechnungsadresse und eine Zahlungsmethode. Sofern der Warenkorb nicht virtuell ist, erfordert auch eine Versandadresse und eine Versandmethode. |
| `guest_order` | Rufen Sie Details zu Gastbestellungen nach Bestellnummer, E-Mail-Adresse und Nachname der Rechnungsstellung ab. | Die Details müssen mit der Bestellung übereinstimmen. |
| `guest_order_by_token` | Abrufen von Details zur Gastbestellung durch das von `place_order` zurückgegebene Bestellungs-Token. | Verwenden Sie es anstelle von `guest_order`, wenn Sie das Token haben. Es funktioniert in jeder Commerce-Version, während die Suchfelder, die `guest_order` benötigt, in den verschiedenen Versionen unterschiedlich sind. |
| `customer_orders` | Rufen Sie die Bestellungen des angemeldeten Kunden, die neueste zuerst, oder die vollständigen Details einer Bestellung nach Bestellnummer ab. | Erfordert das Kunden-Token. Verwenden Sie sie anstelle von `guest_order` für registrierte Kunden, da bei der Suche nach Gastaufträgen die Bestellungen nicht zurückgegeben werden. Gibt nur Bestellungen aus der verbundenen Store-Ansicht zurück. |

<!-- TBD (SME): The place_order response example shows only order_number and order_date. Confirm that place_order returns the order token used by guest_order_by_token. Also confirm whether create_payment_order requires the shopper token for guest carts (the source says both "requires the shopper token" and "auth_token can be empty for guest carts"). -->

Die Zahlungstools wählen eine Zahlungsmethode aus, die bereits für den Commerce-Store konfiguriert ist. Für [!DNL Payment Services] Brieftaschenmethoden werden zusätzliche Tools verwendet. Siehe [Einrichten [!DNL Google Pay]](payments-integration.md) und [Bestellaufruf für Zahlungen aus der Zahlungsdienste-Brieftasche](#wallet-payments). Wenden Sie sich bei weiteren Integrationen mit Zahlungsprozessoren an Ihren [!DNL Adobe Commerce]-Support-Mitarbeiter.

### Bestellung für den Gast-Checkout {#guest-checkout}

1. Gast-E-Mail auf `set_guest_email` setzen.
1. Lieferadresse auf `set_shipping_address` festlegen.
1. Versandmethoden mit `get_available_shipping_methods` abrufen und dann eine mit `set_shipping_method` auswählen.
1. Rechnungsadresse auf `set_billing_address` setzen.
1. Zahlungsmethoden mit `get_available_payment_methods` abrufen und dann eine mit `set_payment_method` auswählen.
1. Überprüfen Sie den Warenkorb mit dem Käufer und erhalten Sie dessen Bestätigung.
1. Bestellung mit `place_order` senden.

>[!CAUTION]
>
>`place_order` ist irreversibel. Holen Sie sich immer die Bestätigung des Käufers, bevor Sie es anrufen.

### Abrufauftrag für [!DNL Payment Services] Brieftaschenzahlungen {#wallet-payments}

Ersetzen Sie für die Smart-Schaltflächen [!DNL Google Pay], [!DNL Apple Pay] und [!DNL PayPal] Schritt 5 der Bestellung [Gast-Checkout](#guest-checkout) durch die folgenden Schritte:

1. Vergewissern Sie sich, dass die Brieftaschenmethode für `get_payment_configuration` aktiviert ist.
1. Erstellen Sie eine [!DNL Payment Services]-Bestellung mit `create_payment_order` und speichern Sie die zurückgegebenen `id` und `mp_order_id`.
1. Bitten Sie den Käufer, die Zahlung in der Brieftasche zu bestätigen.
1. Zahlungsmethode auf `set_payment_method` festlegen. `mp_order_id` als `payments_order_id` und `id` als `paypal_order_id` übergeben.
1. Bestätigen Sie, dass der Bestellstatus `APPROVED` mit `get_payment_order` ist.

Überprüfen Sie dann den Warenkorb mit dem Käufer und senden Sie die Bestellung mit `place_order`.

Einen vollständigen [!DNL Google Pay]-Fluss, einschließlich der [!DNL PayPal]-Aufrufe, die Ihre Anwendung tätigt, und des Beispiel-Codes, finden Sie unter [Einrichten [!DNL Google Pay]](payments-integration.md).

<!-- TBD (SME): Confirm whether the shopper confirms the payment in the wallet before or after set_payment_method. -->

## Benutzerdefinierte Tools {#custom-tools}

Benutzerdefinierte Tools, die Sie registrieren, werden in `tools/list` neben den Standard-Tools angezeigt. Siehe [Erstellen eines Servers für benutzerdefinierte Tools](custom-tools/create-server.md).
