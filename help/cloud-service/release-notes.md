---
title: '[!DNL Adobe Commerce as a Cloud Service] Versionshinweise'
description: Erfahren Sie mehr über die neuesten Funktionen und Verbesserungen in [!DNL Adobe Commerce as a Cloud Service].
feature-set: Commerce
feature: App Builder, GraphQL, Integration, Saas
role: Admin, Developer, User, Leader
level: Beginner
badgeSaas: label="Nur SaaS" type="Positive" url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce as a Cloud Service- und Adobe Commerce Optimizer-Projekte (von Adobe verwaltete SaaS-Infrastruktur)."
exl-id: cf06dec6-8d6b-413e-9977-df88373c188e
nudge: true
autotag-review: '2026-06-18T16:04:15.842Z'
last-update: 2026-08-07T00:00:00.000Z
TQID: 'https://experienceleague.adobe.com/MmwdYWe5Et9m0BvtrVYNK2jiJ3fZBnUe2K6xMdIbMUk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: adedf3b3-e153-47a3-ae73-b5d65067b544
    internal-label: Build system
  - id: a743e5dc-8f37-4b5d-a848-03c32ca30598
    internal-label: App Builder
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: b0a506bd392994328eb77988beb49add93df482c
workflow-type: tm+mt
source-wordcount: '12686'
ht-degree: 0%
---
# Versionshinweise

Die folgenden Versionshinweise enthalten Aktualisierungen für [!DNL Adobe Commerce as a Cloud Service].

>[!NOTE]
>
>Wenn Sie Adobe Commerce On-Premise oder Adobe Commerce in der Cloud-Infrastruktur verwenden, lesen Sie die [Versionshinweise zu Adobe Commerce](https://experienceleague.adobe.com/de/docs/commerce-operations/release/notes/overview).

## Änderungen an der Admin-Benutzeroberfläche

Der [!DNL Adobe Commerce as a Cloud Service]-Administrator funktioniert jetzt wie die anderen Adobe-Produkte, die Sie bereits verwenden, mit derselben oberen Navigation, demselben Produktwechsel und demselben Organisationswechsel. Melden Sie sich einmal an, um nahtlos zwischen Produkten und Commerce-Instanzen zu wechseln, ohne dass Sie sich für Commerce Cloud Manager und jede Instanz separat anmelden müssen. Ein Instanzwechsel und eine durchsuchbare Commerce-Navigation helfen Ihnen, schneller an den gewünschten Ort zu gelangen.

Jedes Admin-Erlebnis verfügt über eine eigene URL. Instanzlinks in Commerce Cloud Manager öffnen standardmäßig das neue Commerce Admin-Erlebnis mit **[!UICONTROL Admin URL (Unified Shell UI)]**. Die klassische Benutzeroberfläche wird weiterhin unterstützt, sodass Sie weiterhin vertraute Workflows verwenden können, während Sie sich an die neue Benutzeroberfläche anpassen. Um die klassische Benutzeroberfläche zu verwenden, öffnen Sie das Bedienfeld mit den Instanzdetails und wählen Sie **[!UICONTROL Admin URL (Classic UI)]** aus. Vorhandene Admin-URLs und Lesezeichen öffnen weiterhin die klassische Benutzeroberfläche.

Weitere Informationen finden Sie unter [Commerce-Admin in Adobe Unified Experience](https://experienceleague.adobe.com/de/docs/commerce-admin/start/admin/admin-unified-experience).

## Januar 2027 - #1 {#latest}

[!BADGE Sandbox]{type=Caution tooltip="Die aufgelisteten Elemente sind derzeit nur in Sandbox-Umgebungen verfügbar. Adobe stellt neue Versionen zunächst in Sandbox-Umgebungen zur Verfügung, um Zeit zum Testen bevorstehender Änderungen zu haben, bevor die Version in Produktionsumgebungen verfügbar ist."}

<!-- [!BADGE Production]{type=Neutral tooltip="The items listed are currently available in Production environments."} -->

Die folgenden Elemente wurden am 5. Januar 2027 in Sandbox-Umgebungen veröffentlicht.

>[!BEGINSHADEBOX]


### Hinzufügen eigener öffentlicher Schlüssel für private Katalogansichten

Auf der neuen Seite **[!UICONTROL Public Access Keys]** können Sie Ihren eigenen öffentlichen Schlüssel hinzufügen und einer Katalogansicht zuweisen. So können Sie ein RSA-Schlüsselpaar verwenden, das Sie außerhalb von Commerce generieren und verwalten, um auf [private Katalogansichten](https://experienceleague.adobe.com/de/docs/commerce/optimizer/setup/restricted-access-keys) zuzugreifen. <!-- COMOPT-2946 -->

### Zulassen von nicht vorrätigen Produkten in Wunschlisten

Die neue Einstellung **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** ermöglicht es Käufern, nicht vorrätige Produkte auf ihrer Wunschliste zu speichern, ohne dass nicht vorrätige Produkte an anderer Stelle in der Storefront angezeigt werden. <!-- ACCS-2409 -->

Um diese Einstellung zu aktivieren, navigieren Sie zu [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Wish List] > [!UICONTROL General Options] und setzen **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** auf **Ja**.

### Ausgewählte Bestellungen in der Storefront stornieren

Mit der neuen `cancelOrderItems` GraphQL-Mutation können angemeldete Kunden ausgewählte Elemente in ihren eigenen Bestellungen stornieren: <!-- ACCS-2447 -->

Für diese Mutation müssen Sie die [Stornierung von Bestellungen](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/shopper-tools/cancel-allow) für den Store aktivieren.

### Nicht bezahlte Rechnungen erstellen und externe Zahlungen erfassen

Sie können jetzt eine Rechnung im Status **Ausstehend** erstellen, ohne die Zahlung zu erfassen, und die Zahlung dann erfassen, nachdem Sie sie außerhalb von Commerce erfasst haben. <!-- ACCS-2227 -->

* Um eine nicht bezahlte Rechnung zu erstellen, setzen Sie `deferred_payment` in einer `POST /V1/order/:orderId/invoice`-Anfrage auf `true`. Diese Einstellung überschreibt `capture: true`.

  ```json
  {
    "capture": true,
    "arguments": {
      "extension_attributes": {
        "deferred_payment": true
      }
    }
  }
  ```

* Nachdem Sie die Zahlung eingezogen haben, senden Sie eine `POST /V1/invoices/:invoiceId/capture`-Anfrage ohne Betrag. Commerce erfasst die Zahlung für den vollständigen Rechnungsbetrag und aktualisiert die Rechnungen, Bestellungen und Zahlungssummen, ohne sich an einen Zahlungsanbieter zu wenden.

### Admin-Benutzer in der Reihenfolge der Ereignisse identifizieren

Ereignisabonnements können jetzt den Benutzernamen und die E-Mail-Adresse des Admin-Benutzers enthalten, der eine Änderung vorgenommen hat. Verwenden Sie `context_admin_user.get_username` und `context_admin_user.get_email` als [Kontextfeld](https://developer.adobe.com/commerce/extensibility/events/context-fields)-Quellen, z. B. in `observer.sales_order_save_after`- und `observer.sales_order_status_history_save_after`-Abonnements. <!-- ACCS-1889 -->

### Abrufen von Auftragsbearbeitungsketten über GraphQL

Die GraphQL-Abfrage `customer.order_chains` gibt die Auftragsbearbeitungsketten eines Kunden zurück. Eine Kette ist eine Originalbestellung und jede Bestellung, die daraus bearbeitet wird. <!-- ACCS-2226 -->

`OrderChain` enthält Folgendes:

* `anchor_number`, `order_count` und `order_numbers` identifizieren die ursprüngliche Bestellung und listen die Bestellungen in der Kette auf.
* `items` konsolidiert die Zeileneinträge für jede Bestellung in der Kette mit den bestellten, fakturierten, versendeten und zurückerstatteten Mengen. <!-- ACCS-2248 -->
* `current_order_number` und `current_order` geben die neueste Reihenfolge in der Kette zurück, `original_order` gibt die ursprüngliche Reihenfolge zurück und `orders` gibt jede Reihenfolge in der Kette zurück, die älteste zuerst. <!-- ACCS-2318 -->
* `totals` gibt die aggregierten Verkaufssummen für jede Bestellung in der Kette zurück. <!-- ACCS-2226 -->

Für Benutzer von B2B-Unternehmen befolgen `order_chains` und `chain_totals` dieselben Regeln für die Sichtbarkeit der Firmenreihenfolge wie die Abfrage `customer.orders`. <!-- ACCS-2318, ACCS-2362 -->

>[!IMPORTANT]
>
>Diese Funktion ist standardmäßig deaktiviert. Wenden Sie sich zur Aktivierung an Ihren Adobe Commerce Customer Success Manager oder erstellen Sie ein Support-Ticket.

### Den anderen Rückgabegrund über REST speichern

Die REST-Endpunkte `POST /V1/returns` und `PUT /V1/returns/:id` akzeptieren jetzt und geben `reason_other` bei zurückgegebenen Elementen zurück. In diesem Feld wird der Text gespeichert, der die Rückgabe erklärt, wenn der Grund des Elements **Sonstige** ist. <!-- ACCS-2348 -->

### Kunden von KI-Agenten an die richtige Anmeldeseite senden

Die [!DNL Commerce Shopper MCP Server] erhält jetzt die Anmelde-URL jeder Store-Ansicht, sodass KI-Agenten Käufern die Anmeldeseite der Website senden, auf der ihr Konto vorhanden ist. Siehe [Storefront-Einstellungen konfigurieren](/help/shopper-mcp/authentication.md#storefront-settings). <!-- AGENTCOM-2780 -->

### Festlegen benutzerdefinierter Mengen für Kontrollkästchen- und Mehrfachauswahl-Bundle-Optionen

In [!DNL Commerce Admin] können Sie jetzt **[!UICONTROL User Defined]** für Auswahlen in den Bundle-Optionen **[!UICONTROL Checkbox]** und **[!UICONTROL Multiple Select]** auswählen. Käufer können dann die Menge jedes ausgewählten Produkts festlegen, wenn sie das Bundle mit der `addProductsToCart` GraphQL-Mutation zum Warenkorb hinzufügen. <!-- ACCS-2500 -->

>[!IMPORTANT]
>
>Diese Funktion ist standardmäßig deaktiviert. Wenden Sie sich zur Aktivierung an Ihren Adobe Commerce Customer Success Manager oder erstellen Sie ein Support-Ticket.

### Benutzerdefinierte Attribute für Gutschriften in Admin-Rastern anzeigen

[!DNL Admin UI SDK] Apps können jetzt [benutzerdefinierte Spalten für Gutschriften-Memos](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/extension-points/v2/credit-memo/custom-attribute-grid-columns) verwenden, um benutzerdefinierte Attribute für Gutschriften im Gutschriften-Memo-Raster anzuzeigen. <!-- ACCS-2157 -->

Das Filtern dieser Spalten erfordert die Filterung benutzerdefinierter Attribute für Gutschriften, die standardmäßig deaktiviert ist. Wenden Sie sich zur Aktivierung an Ihren Adobe Commerce Customer Success Manager oder erstellen Sie ein Support-Ticket.

### Abonnieren von Newsletter-Abonnementereignissen

Sie können jetzt das Ereignis `observer.newsletter_subscriber_save_after` abonnieren, um Änderungen an Newsletter-Abonnenten zu erhalten. Die Ereignis-Payload umfasst `subscriber_id`, `store_id`, `customer_id`, `subscriber_email`, `subscriber_status` und `change_status_at`. <!-- ACCS-2186 -->

Sensible Werte in Ereignis-Payloads wie Kennwörter und Token werden [maskiert](https://developer.adobe.com/commerce/extensibility/events/module-development#mask-sensitive-data-in-event-payloads) genauso wie in [!DNL Adobe Commerce] in der Cloud-Infrastruktur und lokal.

### Wechseln der Warenkorbwährung für Admin-Bestellungen

Der neue Admin-REST-Endpunkt `PUT /V1/carts/:cartId/currency` wechselt einen Warenkorb in eine andere Währung, die für seinen Speicher zulässig ist, z. B. die Währungsauswahl auf der Admin-**[!UICONTROL Create New Order]**-Seite. <!-- ACCS-2316 -->

```json
{
  "currencyCode": "EUR"
}
```

### Benutzerdefinierte Attribute für Auftragspositionen aktualisieren

Der neue `POST /V1/orders/items/:itemId/customAttributes` REST-Endpunkt fügt benutzerdefinierte Attribute für ein vorhandenes Bestellelement hinzu, aktualisiert oder entfernt sie. <!-- ACCS-2304 -->

* Die Attribute in einem `customAttributes`-Array senden. Attribute werden durch `attribute_code` abgeglichen und Attribute, die nicht in der Anfrage enthalten sind, werden beibehalten.
* Senden Sie einen leeren Wert, um ein Attribut zu entfernen.

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Der GraphQL-Typ `ProductReview` umfasst jetzt `product_sku`, `product_name` und `product_url_key`. <!-- ACCS-2291 -->

* Die `subscribeProductAlertStock`- und `subscribeProductAlertPrice` GraphQL-Mutationen geben jetzt einen Fehler zurück, wenn Warnhinweise für Lagerbestände oder Preise für den Store deaktiviert sind. <!-- ACCS-2450 -->

* Die Leistung von GraphQL-Bestellabfragen, z. B. `customer.orders` und `guestOrder`, die viele Bestellungen oder Elemente zurückgeben, wurde verbessert. <!-- ACCS-2531 -->

* Es wurde ein Problem beim Speichern von Website-, Store- und Store-Ansichtsnamen, die Sonderzeichen enthalten, behoben. <!-- ACCS-2558 -->

* Das Hinzufügen eines Produkts zu einem Warenkorb über die REST-API schlägt jetzt fehl, wenn das Produkt keiner Website zugewiesen ist.

* Es wurde ein Problem behoben, bei dem beim Ändern der Stammkategorie eines Stores ein Fehler zurückgegeben wurde. <!-- PR #2196 (no ticket) -->

* Es wurde ein Problem behoben, bei dem das Speichern eines Produktpakets mit vielen Optionen und Auswahlmöglichkeiten fehlgeschlagen ist. <!-- ACCS-2553 -->

* Es wurde ein Problem behoben, bei dem das Löschen eines konfigurierbaren Produkts Warenkörbe mit ausgeblendeten Elementen und falschen Mengen und Summen hinterlassen konnte, die den Checkout blockierten. <!-- ACCS-2585, AC-20513 -->

* Das Löschen eines Produkts, das in verhandelbaren Anführungszeichen enthalten ist, wurde verbessert. <!-- ACCS-2585, AC-20514 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Dezember 2026 - #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 8. Dezember 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Anhängen von PDF-Dateien an benutzerdefinierte E-Mails

Der [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email#attach-files-to-an-email) REST-Endpunkt akzeptiert jetzt ein optionales `attachments`-Array, mit dem Sie Dateien wie eine Rückgabekennzeichnung mit einer E-Mail senden können. <!-- ACCS-2224 -->

1. Laden Sie die Datei mit den [&#x200B; vordefinierten Upload-Endpunkten](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads) hoch, wobei Sie `mediaResourceType` auf `CUSTOM_EMAIL_ATTACHMENT` festlegen.
1. Senden Sie die vom Upload zurückgegebene `key` im Array `attachments` mit einer optionalen `filename`, die dem Empfänger angezeigt werden soll.

### Ausgewählte Bestellungen stornieren

Der neue REST-Endpunkt [`POST /V1/orders/:orderId/cancel-items`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#cancel-selected-order-items) bricht ausgewählte Bestellelemente ab, ohne den Rest der Bestellung zu beeinflussen. <!-- ACCS-2379, ACCS-2380 -->

Durch Stornieren ausgewählter Artikel werden Zahlungen oder Webhooks für die Stornierung ganzer Bestellungen des Triggers nicht ungültig.

### Identifizieren nicht gespeicherter Artikel im Warenkorb in Webhooks

Die Webhooks [Gesamtsummen-Sammler](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/totals-collector-development-considerations#identify-cart-items) und [Steuererhebung](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/tax-use-cases#identify-cart-items) für prozessfremde Vorgänge verwenden jetzt die in [Adobe Commerce Webhooks 1.23.0](https://developer.adobe.com/commerce/extensibility/webhooks/release-notes) hinzugefügten Zeilenschlüssel des Warenkorbs, sodass Apps mit Artikeln des Warenkorbs arbeiten können, bevor sie gespeichert werden:

* Die Gesamt-Webhook-Payloads für Sammler (Rabatte, benutzerdefinierte Gebühren und Artikelpreise) enthalten `line_key` und `parent_line_key` jedes Warenkorbartikels.
* Produktzeilen in `oopQuote.items` der Webhook-Payload für den Steuereinzug enthalten die `line_key` des entsprechenden Warenkorbelements. <!-- CEXT-7102, ACCS-2275 -->
* Verweisen Sie in den Artikelpreis- und Rabattantworten auf ein nicht gespeichertes Element, indem Sie auf `line_key` verweisen. Verwenden Sie `line_key` anstelle von `item_id` in einem `price_updates`-Eintrag oder Listenzeilenschlüssel in `discount_item_id_array`.
* Warenkorbelemente in den Webhook-Payloads für nicht verarbeitete Gesamtsummen enthalten jetzt `is_virtual`, d. h. Elemente, die nicht gespeichert werden. <!-- ACCS-2383 -->

### Versandraten als nicht verfügbar markieren

Eine Webhook-Antwort `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` kann jetzt eine `error_message` für eine Rate enthalten. Die Storefront zeigt den Provider mit der Nachricht und `available: false` an. Die anderen Tarife der Fluggesellschaft sind weiterhin verfügbar. Um eine Rate ohne Nachricht auszublenden, verwenden Sie weiterhin `remove: true`. <!-- ACCS-2359 -->

### Nicht verarbeitete Zahlungen online zurückerstatten

Abgelaufene Zahlungsmethoden können jetzt die Schaltfläche **[!UICONTROL Refund Online]** anzeigen, wenn Sie eine Gutschrift aus einer Rechnung erstellen. Um sie für eine Zahlungsmethode anzuzeigen, fügen Sie `{"key": "allow_online_refunds", "value": "true"}` zu `custom_config` der Zahlungsmethode hinzu. <!-- ACCS-2200 -->

Der neue synchrone Webhook `plugin.magento.out_of_process_payment_methods.api.refund_request.execute` sendet Rückerstattungsdetails an Ihre Zahlungs-App, bevor Commerce die Gutschrift speichert, einschließlich der Angabe, ob die Rückerstattung online oder offline ist. Ihre App kann die Rückerstattung ablehnen oder eine `comment` zurückgeben, die Commerce als internen Kommentar zur Gutschrift hinzufügt. Siehe [Abgelaufene Zahlungsrückerstattungen](https://developer.adobe.com/commerce/extensibility/webhooks/use-cases/oope-refunds).

### Abrufen vergleichbarer Produkte für die Erstellung von Admin-Aufträgen

Neue [Admin-REST-Endpunkte](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-compare-lists) geben die verglichenen Produkte eines Kunden zurück, sodass eine benutzerdefinierte Seite „Auftrag erstellen“, die mit [!DNL Admin UI SDK] erstellt wurde, diese zum Warenkorb hinzufügen kann.

* `GET /V1/customers/:customerId/compare-list/items` gibt die Produkte in der Vergleichsliste des Kunden zurück. <!-- ACCS-2331 -->

* `GET /V1/customers/:customerId/recently-compared/items` gibt die kürzlich verglichenen Produkte des Kunden zurück. <!-- ACCS-2332 -->

Die `createCompareList`-, `addProductsToCompareList`- und `assignCompareListToCustomer` GraphQL-Mutationen zeichnen jetzt kürzlich verglichene Produkte für angemeldete Kunden auf, sodass diese Produkte auch in der Reihenfolge der Administratorerstellung angezeigt werden. <!-- ACCS-2333 -->

Für diese Funktion müssen [Berichte aktiviert werden](https://experienceleague.adobe.com/de/docs/commerce-admin/config/general/reports). Navigieren Sie zu [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL General] > [!UICONTROL Reports] > [!UICONTROL General Options] und überprüfen Sie die folgenden Einstellungen:

* **[!UICONTROL Enable Reports]** auf **[!UICONTROL Yes]** festlegen
* **[!UICONTROL Enable "Add Product To Compare List" Report]** auf **[!UICONTROL Yes]** festlegen

### Festlegen des Ablaufdatums für einzelne Gutscheine

Regeln zum Warenkorbpreis, die einen bestimmten Coupon verwenden, können jetzt für jeden Couponcode ein Ablaufdatum von [&#x200B; festlegen](https://experienceleague.adobe.com/de/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#coupon-expiration-dates). <!-- CCSAAS-5883 -->

Um die Couponablaufdaten zu verwenden, aktivieren Sie **[!UICONTROL Use individual coupon expiration dates]** in der Warenkorbpreisregel. Diese Option ist für [!UICONTROL Specific Coupon]-Regeln verfügbar, die keine Gutscheincodes automatisch generieren.

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Die REST-API für Unternehmensadressen gibt jetzt `is_default` in `GET` Antworten zurück und akzeptiert diese, wenn Sie eine Adresse erstellen oder aktualisieren. <!-- USF-4552 -->

* Die `addProductsToRequisitionList` GraphQL-Mutation bestätigt jetzt, dass die Anforderungsliste zum Kunden gehört, bevor Produkte hinzugefügt werden. <!-- CCSAAS-5854 -->

* Es wurde ein Problem behoben, bei dem die REST-API des B2B-Unternehmens Firmennamen und Straßenadressen abgeschnitten hat, während eine erfolgreiche Antwort zurückgegeben wurde. Firmennamen unterstützen jetzt bis zu 255 Zeichen. <!-- CCSAAS-5581 -->

* Es wurde ein Problem behoben, bei dem das Verschieben einer Kategorie über die REST-API zu einem Erfolg führte, die Kategorie jedoch nicht an der richtigen Position platzierte. <!-- ACCS-2203 -->

* Es wurde ein Problem behoben, bei dem Adressvalidierungsfehler, einschließlich der von Webhooks für die Adressvalidierung zurückgegebenen Fehler, durch eine generische Nachricht „Die Adresse konnte nicht gespeichert werden“ ersetzt wurden. <!-- CEXT-7068 -->

* Es wurde ein Problem behoben, bei dem `company.addresses.items.custom_attributes` ein leeres Array in GraphQL-Antworten zurückgab. <!-- USF-4541 -->

* Es wurde ein Problem behoben, bei dem die Standardbenutzerrolle für neu erstellte Unternehmen keine Berechtigung zum Anzeigen von Unternehmensadressen enthielt. <!-- USF-4556 -->

* Es wurde ein Problem behoben, bei dem sich Kunden nicht anmelden konnten, nachdem ein Admin-Benutzer eine verkäuferunterstützte Kaufsitzung beendet hatte. <!-- USF-4160 -->

* Es wurde ein Problem behoben, bei dem Produktlinks in E-Mails mit Warnhinweisen zu Lagervorräten und Preisen die falsche URL verwenden konnten. <!-- ACCS-2347 -->

* Es wurde ein Problem behoben, bei dem das Bearbeiten oder Löschen eines Webhooks in der Datei [!DNL Commerce Admin] fehlschlagen konnte. <!-- CEXT-6965 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Dezember 2026 - #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 2. Dezember 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Senden von Kopien benutzerdefinierter E-Mails

Der [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) REST-Endpunkt akzeptiert jetzt optionale `ccEmails`- und `bccEmails`-Arrays zum Senden von Kopien einer E-Mail an zusätzliche Empfänger. <!-- ACCS-2225 -->

### Nominieren von Inventarquellen durch REST

Die folgenden neuen Admin-REST-Endpunkte bieten [Quellnennungen](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/inventory-source-nomination) und Verfügbarkeitsfunktionen: <!-- ACCS-1884 -->

* `GET /V1/carts/:cartId/nominated-sources` und `PUT /V1/carts/:cartId/nominated-sources` lesen und legen die für jeden Artikel im Warenkorb nominierte Inventarquelle fest.
* `GET /V1/inventory/source-availability` gibt die Verfügbarkeit pro Quelle für einen Store zurück.
* `GET /V1/inventory/stock-availability` Gibt die verkaufbare Menge auf Lagerebene für einen Store zurück.

### Benutzerdefinierte Warenkorbartikelpreise zurücksetzen

Sie können jetzt einen [benutzerdefinierten Preis](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price) aus einem Warenkorbartikel entfernen, ohne den Artikel zu löschen und erneut hinzuzufügen. Das Erweiterungsattribut `reset_custom_price` in einer `PUT /V1/carts/:cartId/items/:itemId`-Anfrage auf `true` festlegen. <!-- ACCS-2189 -->

```json
{
  "cartItem": {
    "item_id": 8,
    "quote_id": "17",
    "sku": "hat",
    "qty": 1,
    "extension_attributes": { "reset_custom_price": true }
  }
}
```

### Artikel im Warenkorb von Rabatten ausschließen

Sie können jetzt einzelne Warenkorbartikel aus den Rabatten für Warenkorbpreisregeln ausschließen, indem Sie das `apply_discounts`-Erweiterungsattribut in `POST /V1/carts/:quoteId/items`- und `PUT /V1/carts/:cartId/items/:itemId`-Anfragen auf `false` festlegen. <!-- ACCS-2190 -->

### Abrufen von Kundenwunschlisten

Mit den folgenden neuen REST-Endpunkten können Sie [Kundenwunschlisten abrufen](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-wishlists): <!-- ACCS-2330 -->

* `GET /V1/customers/:customerId/wishlists` gibt die Wunschlisten des Kunden zurück.
* `GET /V1/customers/:customerId/wishlists/:wishlistId/items` gibt die Artikel in einer Wunschliste mit ihren gespeicherten Produktoptionen zurück.

### Zollgebühren besteuern

Vom `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.custom_fees`-Webhook zurückgegebene benutzerdefinierte Gebühren werden jetzt zu Besteuerungszwecken als Elemente mit dem Code `oope_custom_fee_<fee code>` an den `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes`-Webhook gesendet. <!-- ACCS-2274 -->

### Ereignisse und Webhooks in Admin suchen

Die Seiten **[!UICONTROL Events List]** ([!UICONTROL System] > [!UICONTROL Events] > [!UICONTROL Events List]) und **[!UICONTROL Webhooks List]** ([!UICONTROL System] > [!UICONTROL Webhooks] > [!UICONTROL Webhooks List]) in [!DNL Commerce Admin] haben ein neu gestaltetes, durchsuchbares Layout. Sie können nach Modul-, Ereignis- oder Webhook-Namen suchen, ein Element auswählen, um sein Payload-Schema (Feldnamen und -typen) in einem Bereich neben der Liste anzuzeigen, und das Schema als JSON kopieren. <!-- CEXT-6999 -->

### Anwenden der Adressbucheinstellungen des Unternehmens bei der Registrierung der Storefront

Die [`createCompany`-GraphQL-Mutation](https://developer.adobe.com/commerce/webapi/graphql/schema/b2b/company/mutations/create#create-a-company-with-address-book-settings) akzeptiert jetzt eine optionale `config`-Eingabe, die bei der Erstellung des Unternehmens die Einstellungen des Unternehmensadressbuchs (`address_book_enabled` und `custom_shipping_address_enabled`) anwendet. <!-- USF-4527 -->

Standardmäßig ist diese Option deaktiviert. Um sie zu aktivieren, navigieren Sie zu [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Company Configuration] > [!UICONTROL General] und setzen **[!UICONTROL Allow Company Configuration on Storefront Registration]** auf **Ja**. Dieses Feld wird nur angezeigt, wenn **[!UICONTROL Allow Company Registration from the Storefront]** auf **Ja** gesetzt ist.

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Eine optionale Einstellung ist verfügbar, um wiederholte Aufrufe an den Webhook `collect_taxes` zu reduzieren. Wenden Sie sich an Ihren Adobe Commerce Customer Success Manager, um sie zu aktivieren.

* Die Webhook-Payload `collect_taxes` enthält jetzt `is_virtual` für jedes Element und `parent_code` für untergeordnete Elemente von Paketen mit dynamischem Preis. <!-- CEXT-7035, CEXT-7049 -->

* Es wurde ein Problem behoben, bei dem die `addProductsToCart`-GraphQL-Mutation den ursprünglichen Preis für neue Elemente anstelle der vom Webhook zurückgegebenen Elementpreise zurückgeben konnte. <!-- CEXT-7019 -->

* Es wurde ein Problem behoben, bei dem der Webhook `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` keine Tarife entfernte, die von nicht verarbeiteten Versanddienstleistern bereitgestellt wurden. <!-- ACCS-2251 -->

* Es wurde ein Problem behoben, bei dem Änderungen am Webhook `observer.rma_save_before`, die vorgenommen wurden, nicht über REST gespeichert wurden, wenn benutzerdefinierte Attribute verwendet wurden. <!-- CCSAAS-5728 -->

* Es wurde ein Problem behoben, bei dem der Administrator nach dem Erstellen eines verhandelbaren Angebots einen 404-Fehler zurückgab. <!-- CCSAAS-5864 -->

{{accs-release}}

>[!ENDSHADEBOX]

## November 2026 - #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 18. November 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Produktbewertungen

[Produktbewertungen](https://experienceleague.adobe.com/de/docs/commerce-admin/marketing/merchandising/product-reviews/product-reviews) sind jetzt verfügbar für [!DNL Adobe Commerce as a Cloud Service]. <!-- ACCS-2277, ACCS-432 -->

Produktbewertungen sind standardmäßig deaktiviert. Um Reviews zu aktivieren, navigieren Sie zu [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL Catalog] > [!UICONTROL Catalog] > [!UICONTROL Product Reviews], deaktivieren Sie das Kontrollkästchen [!UICONTROL Use System Value] und setzen Sie [!UICONTROL Enabled] auf **Ja**.

Verwenden Sie die Abfrage von [`reviews`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/reviews) GraphQL zum Abrufen von Überprüfungen und der Mutation [`createProductReview`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/mutations/create-review), um Überprüfungen zu erstellen.

### Benutzerdefinierte Attribute

Diese Version führt mehrere neue REST- und GraphQL-Funktionen für die Verarbeitung von benutzerdefinierten Attributen ein:

* **Gutschriften**
  * Der REST-Endpunkt `GET /V1/creditmemos` kann jetzt Gutschriften nach benutzerdefinierten Attributwerten filtern. Verwenden Sie den Feldnamen `custom_attributes.<code>` in den Suchkriterien, z. B. `searchCriteria[filter_groups][0][filters][0][field]=custom_attributes.is_appeasement`. <!-- ACCS-2158, ACCS-1915, ACCS-2159, ACCS-2221 -->

  >[!IMPORTANT]
  >
  >Diese Funktion ist standardmäßig deaktiviert. Wenden Sie sich zur Aktivierung an Ihren Adobe Commerce Customer Success Manager oder erstellen Sie ein Support-Ticket.

* **Bestellungen**
  * Der neue `POST /V1/orders/:orderId/customAttributes` REST-Endpunkt fügt benutzerdefinierte Attribute für eine vorhandene Bestellung hinzu oder aktualisiert sie. <!-- ACCS-2137 -->
* **Gibt** zurück
  * Warenrücksendeberechtigungen (Return Merchandise Authorization, RMAs) unterstützen jetzt neben den zurückgegebenen Artikeln auch benutzerdefinierte Attribute für die Rückgabe selbst. <!-- CEXT-6925 -->
    * Die `/V1/returns` REST-Endpunkte speichern und geben `custom_attributes` bei der Rückgabe zurück.
    * Der Typ GraphQL `Return` enthält ein Feld `custom_attributes`.
  * Wenn eine Rücksendung ein benutzerdefiniertes Attribut `return_address` aufweist, verwendet Commerce diese Adresse anstelle der konfigurierten Rücksendeadresse. Sie können dieses Attribut über die `/V1/returns` REST-Endpunkte oder den `observer.rma_save_before`-Webhook festlegen. <!-- ACCS-2184 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Es wurde ein Problem behoben, bei dem beim Speichern der [!DNL AEM Assets] Integrationseinstellungen über den `PUT /V1/system/config` REST-Endpunkt die Produktbilder nicht synchronisiert wurden. <!-- ACCS-2282 -->

* Es wurde ein Problem behoben, bei dem der Geschenk-SKU-Selektor in einer Preisregel für ein freies Geschenk-Warenkorb nicht geöffnet wurde, wenn mehrere Inventarquellen aktiviert waren. <!-- ACCS-2208 -->

* Fehlerkorrektur - B2B-Käufer können jetzt versandte Artikel in der Storefront zurücksenden, wenn die Produkte aus dem freigegebenen Katalog ihres Unternehmens entfernt wurden. <!-- ACCS-2283, AC-19727 -->

* Es wurde ein Problem behoben, bei dem Kundinnen und Kunden eine zusätzliche E-Mail mit der Mitteilung „Sie wurden mit einem Unternehmen verknüpft“ erhielten. <!-- ACCS-2292, ACCS-856 -->

* Verhandlbare Angebote und Angebotsvorlagen enthalten jetzt ein GraphQL-Feld `created_by`, das den Namen des Verkäufers und den Namen des Käufers enthält. <!-- USF-4511 -->

* Es wurde ein Problem behoben, bei dem der REST-Endpunkt `POST /V1/customers` einen 400-Fehler zurückgab. <!-- CCSAAS-5786 -->

* Beim Speichern eines Kunden werden unveränderte Adressen nicht mehr erneut gespeichert. <!-- CCSAAS-5599 -->

* Es wurde ein Problem behoben, bei dem gleichzeitige Bestellungen für dasselbe Produkt mit ausgeschalteter [!UICONTROL Manage Stock] fehlschlugen. <!-- CCSAAS-5778, ACP2E-5457 -->

* Es wurde ein Problem behoben, bei dem der REST-Endpunkt `POST /V1/invoice/:invoiceId/refund` einen Fehler zurückgab, wenn die verbleibende fakturierte Menge vollständig zurückerstattet wurde. <!-- CCSAAS-5794, AC-16056 -->

* Die Leistung des REST-Endpunkts `GET /V1/products` wurde verbessert. <!-- CCSAAS-4664 -->

* Produkt-CSV-Importe unterstützen jetzt Bild-URLs, die nicht mit einer Dateinamenerweiterung enden. <!-- CCSAAS-5605 -->

{{accs-release}}

>[!ENDSHADEBOX]

## November 2026 - #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 10. November 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Anwenden benutzerdefinierter Attribute beim Hinzufügen von Produkten zum Warenkorb

Sie können jetzt benutzerdefinierte Attribute auf Warenkorbelemente mit der [`addProductsToCart`-Mutation](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/add-products) anwenden, indem Sie im Feld `CartItemInput.custom_attributes` ein Array von Schlüssel/Wert-Paaren angeben. <!-- ACCS-1980 -->

### Zurückgegebene Artikelattribute ändern

Der neue `observer.rma_save_before` [Webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) ermöglicht es Ihnen, eine Rückgabe und ihre Elemente zu lesen, bevor die Rückgabe gespeichert wird, und dann Attributwerte zu ändern. <!-- ACCS-2062 -->

* Die Payload enthält Rückgabeelemente, wenn beim Speichern Elemente erstellt oder bearbeitet werden, z. B. wenn in der [!DNL Commerce Admin] eine Rückgabe erstellt wird, durch REST oder durch die `requestReturn` GraphQL-Mutation.
* Der Webhook wird im Rahmen der Speicherung der Rückgabe ausgeführt. Wenn ein erforderlicher Webhook fehlschlägt, wird die Rückgabe nicht gespeichert.

### Artikel aus Lieferungen ausschließen

Mit dem neuen `plugin.magento.out_of_process_shipping_methods.api.shipment_item_filter.filter` [Webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) können Sie Bestellelemente von neuen Sendungen ausschließen, z. B. von Artikeln, die ein Drittanbieter erfüllt. <!-- ACCS-2088 -->

### Lieferadressen einschließen

Für neue nicht virtuelle Bestellungen, die über die `POST /V1/orders`- und `PUT /V1/orders/create` REST-Endpunkte erstellt wurden, ist jetzt eine [Versandadresse](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#shipping-address-requirement-for-new-orders) erforderlich. Anfragen ohne Versandadresse geben einen HTTP-400-Fehler zurück. Durch diese Änderung wird verhindert, dass Bestellungen ohne Versandinformationen zu E-Mail-Fehlern bei Bestellungen führen. <!-- CCSAAS-5351 -->

So erstellen Sie eine Bestellung ohne Versandadresse:

* Legen Sie `is_virtual` auf `1` fest, wenn die Bestellung nur digitale Produkte enthält.
* Bestellung aus einem Warenkorb mithilfe des Endpunkts `PUT /V1/carts/:cartId/order` aufgeben.

### [!DNL AEM Assets] Kategoriebilder abrufen

Die GraphQL-Typen `CategoryInterface` und `CategoryTree` enthalten jetzt ein Feld [`asset_role_image`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/interfaces/category#aem-assets-category-images), das das Kategoriebild zurückgibt, das von [!DNL AEM Assets] zugewiesen wurde. <!-- ACCS-2180 -->

### Debitorenspeicher-Habensalden abrufen

Der neue REST-Endpunkt [`GET /V1/customers/:customerId/balance`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit#retrieve-a-customers-store-credit-balance) gibt den Speicherguthaben eines Kunden zurück. Dieser Endpunkt erfordert die Berechtigung [!UICONTROL Manage Store Credit Balances]. <!-- CCSAAS-5274 -->

### Abrufen der Zeilensummen der Rechnungselemente

Der GraphQL-Typ [`InvoiceItemInterface`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/interfaces/invoice-item#invoice-item-row-totals) enthält jetzt ein Feld `row_total`, das die gespeicherte Zeilenzwischensumme für einen Rechnungsartikel zurückgibt. <!-- USF-4460 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Es wurde ein Problem behoben, bei dem [!DNL AEM Assets] Produktbilder ohne Bildrollen in GraphQL-Produktabfragen zurückgegeben wurden. Um Bildrollen für Produkte wiederherzustellen, die vor dieser Fehlerbehebung exportiert wurden, [synchronisieren Sie den Produktdaten-Feed erneut](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports). <!-- ACCS-2180 -->

* Es wurde ein Problem behoben, bei dem konfigurierbare Produktoptionen wie Farbe oder Größe in `selected_options` in GraphQL-Bestellantworten fehlten, wenn das Bestellelement auch benutzerdefinierte Optionen hatte. <!-- CCSAAS-5722 -->

* Es wurde ein Problem behoben, bei dem Regeln für das Firmenadressbuch auf Firmenbenutzer auf Websites angewendet wurden, auf denen Unternehmen deaktiviert sind. <!-- ACCS-2138 -->

* Es wurde ein Problem behoben, bei dem der REST-Endpunkt `POST /V1/orders/:orderId/edit/start` beim Bearbeiten einer Bestellung mit einer geänderten Versandadresse einen 404-Fehler zurückgab. <!-- ACCS-2220 -->

* Es wurde ein Problem behoben, bei dem die `requestReturn`-GraphQL-Mutation fehlschlug, wenn ein optionales benutzerdefiniertes Rückgabeelement mit einem leeren Wert gesendet wurde. <!-- CCSAAS-5628 -->

* Es wurde ein Problem behoben, bei dem die Inventarverarbeitung gestoppt werden konnte, wenn Produkte nach einer Massenaktion von [!UICONTROL Update attributes] gelöscht wurden. <!-- CCSAAS-5713 -->

* Fehlerkorrektur - E-Mails zu Warenkorbabbrüchen können jetzt zusätzliche Erinnerungs-E-Mails senden. <!-- CCSAAS-5707 -->

* Es wurde ein Problem behoben, bei dem keine E-Mails zu Preisen und Lagervorräten gesendet wurden. <!-- ACCS-2268 -->

* Es wurde ein Problem behoben, bei dem der Webhook `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` `custom_attributes` auslassen konnte. <!-- CEXT-6870, CEXT-6959 -->

* Es wurde ein Problem behoben, bei dem die `addProductsToCart`-GraphQL-Mutation bei Verwendung des Nicht-Prozess-Gesamtkollektors einen Fehler zurückgeben konnte. <!-- ACCS-2263, CEXT-6986 -->

* Es wurde ein Problem behoben, bei dem Abfragen und Mutationen des GraphQL-Warenkorbs einen Fehler zurückgeben konnten, nachdem ein konfigurierbares Produkt aus einem Warenkorb gelöscht wurde.<!-- CCSAAS-5721 -->

* Es wurde ein Problem behoben, bei dem das Speichern oder Abrufen eines Kunden mit vielen gespeicherten Adressen zu einer Zeitüberschreitung führen konnte. <!-- CCSAAS-5599 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Oktober 2026 - #3

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 28. Oktober 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Hinzufügen benutzerdefinierter Variablen zur Bestellung von Kommentar-E-Mails

Der `observer.email_order_comment_set_template_vars_before` [Webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) ist jetzt verfügbar. Verwenden Sie sie, um Vorlagenvariablen in der E-Mail mit dem Kommentar in der Reihenfolge hinzuzufügen oder zu ändern, bevor die E-Mail gerendert wird. <!-- ACCS-2087 -->

### Gutschriftsrückerstattung speichern

Der [`POST /V1/creditmemo/refund`-REST-Endpunkt](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit) akzeptiert jetzt ein optionales Feld `extension_attributes.refund_to_store_credit_amount`, mit dem eine Gutschrift ganz oder teilweise an das Guthaben des Kunden im Geschäft zurückerstattet wird.<!-- ACCS-2068 -->

Zwei [neue Administratorrollenberechtigungen](https://experienceleague.adobe.com/de/docs/commerce-admin/customers/customer-accounts/store-credit/store-credit-using#store-credit-role-resources) kontrollieren den Zugriff auf Speicherguthaben: <!-- ACCS-1961 -->

* [!UICONTROL Customers] > [!UICONTROL All Customers] > [!UICONTROL Manage Store Credit Balances]
* [!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Orders] > [!UICONTROL Actions] > [!UICONTROL Create] > [!UICONTROL Can Spend Store Credit]

### Transaktions-E-Mails senden

Sie können jetzt die folgenden Ereignisse in [!DNL Adobe I/O Events] abonnieren und [!DNL App Builder] verwenden, um Transaktions-E-Mails von einer E-Mail-Plattform eines Drittanbieters zu senden: <!-- ACCS-1929 -->

* `observer.company_customer_assign_email_send_after` - Eine Kundin oder ein Kunde erhält die E-Mail für die Unternehmenszuweisung. Die Payload enthält Unternehmens- und Kundendetails.
* `plugin.inventory_in_store_pickup_sales_api.api.notify_orders_are_ready_for_pickup.execute` - Bestellungen werden als bereit für die Abholung im Geschäft markiert.
* `plugin.purchase_order.api.purchase_order_management.reject_purchase_order` - Eine Bestellung wird abgelehnt.

<!-- Not including AGENTCOM-2023 (epic incomplete)  -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Es wurde ein Problem behoben, bei dem es länger dauern konnte, bis neue Bestellungen, Rechnungen und Lieferungen in den [!DNL Commerce Admin] Verkaufsrastern angezeigt wurden. <!-- ACCS-2122 -->

* Fehlerkorrektur - Beim Speichern eines Produkts konnte die verkaufsfähige Menge der zugehörigen Produkte nicht mehr auf 0 festgelegt werden. <!-- ACCS-2139 -->

* Es wurde ein Problem behoben, bei dem Produkte ohne Kategoriezuweisung über GraphQL ohne entsprechende Kategorieberechtigungen zum Warenkorb hinzugefügt werden konnten. <!-- CCSAAS-5560 -->

* Es wurde ein Problem behoben, bei dem das Verschieben einer Kategorie zu einer doppelten Kategorie führen konnte. <!-- MDEE-1473 -->

* Es wurde ein Problem behoben, bei dem die `/V1/products/external-media` REST-Endpunkte fehlschlugen. <!-- ACCS-1776 -->

* Es wurde ein Problem behoben, bei dem der REST-Endpunkt `PUT /V1/companyCredits/:id` einen 400-Fehler zurückgab, wenn das Feld `credit_comment` nicht leer war. Der Kommentar wird jetzt gespeichert. <!-- ACCS-2141 -->

* PHP-Veraltungen, -Hinweise und -Warnungen führen nicht mehr dazu, dass -Anfragen fehlschlagen. Diese Nachrichten werden protokolliert und die Anfrage wird abgeschlossen. <!-- CCSAAS-5602 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Oktober 2026 - #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 20. Oktober 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

<!-- CCSAAS-5510, ACCS-1756, ACCS-432, MDEE-1415, PAY-6085 not included due to pending epics and other dependencies -->

### Benutzerdefinierte Länderregionen verwalten

Mit den neuen [REST-API-Endpunkten](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-regions) können Integrationen benutzerdefinierte Regionen wie Bundesstaaten oder Provinzen für Länder verwalten, die nicht von den Standardregionsdaten abgedeckt werden.

Standardbereiche (System) können nicht geändert oder entfernt werden. Diese Endpunkte erfordern die Berechtigung [!UICONTROL Manage Country Regions]. <!-- ACCS-1937 -->

* `GET /V1/directory/countries/:countryId/regions` - Listet die Regionen auf und sucht nach einem Land.
* `POST /V1/directory/countries/:countryId/regions` - Erstellen von bis zu 500 benutzerdefinierten Regionen in einer einzigen Anfrage. Wenn die Validierung einer Region fehlschlägt, werden keine Regionen erstellt.
* `PUT /V1/directory/countries/:countryId/regions/:regionId` - Benutzerdefinierte Region aktualisieren.
* `DELETE /V1/directory/countries/:countryId/regions/:regionId` - Benutzerdefinierte Region löschen.

### Abonnieren von Kundenadressereignissen

Integrationen können jetzt die folgenden Ereignisse über [!DNL Adobe I/O Events] abonnieren, um Änderungen an registrierten Kundenadressbüchern zu synchronisieren. An den Gast-Checkout-Adressen werden diese Ereignisse nicht Trigger. <!-- ACCS-2095 -->

* `observer.customer_address_delete_commit_after` - Eine Kundenadresse wird gelöscht.
* `observer.customer_address_save_commit_after` - Eine Kundenadresse wird erstellt oder aktualisiert.

### Hochgeladene und importierte Dateien validieren

Sie können jetzt eine optionale SHA-256-Prüfsumme bereitstellen, wenn Sie eine vordefinierte Upload-URL anfordern. Senden Sie beim Hochladen der Datei denselben Wert in der Kopfzeile `x-amz-checksum-sha256`. <!-- ACCS-1464 -->

* GraphQL - Geben Sie das Feld `checksum_sha256` als Eingabe für die [`initiateUpload`-Mutation an](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#checksum-validation).
* REST - Verwenden Sie den neuen Endpunkt [`POST /V1/media/initiate-upload-with-checksum`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads#initiate-the-upload-with-a-checksum) mit dem Feld `checksumSha256`.

### Anzeigen der Bestellsummen in einer Kette zur Bearbeitung von Bestellungen

Der GraphQL-Typ `Customer` enthält jetzt ein Feld `chain_totals(filter: CustomerChainTotalsFilterInput)`, das aggregierte Summen für jede Bestellung in einer Reihenfolge-Bearbeitungskette zurückgibt. Mit `original_number` nach einer beliebigen Bestellnummer in der Kette filtern. Es wird nur die Bedingung `eq` unterstützt. Dieses Feld verwendet dasselbe Feature Flag wie der Bestellungsfilter `original_number`, das standardmäßig deaktiviert ist. <!-- ACCS-1443 -->

[!DNL Commerce Admin] kann auch konsolidierte Summen über eine Auftragsbearbeitungskette hinweg im Raster [!UICONTROL Order Chains] ([!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Order Chains]) und in einer [!UICONTROL Order Chain Totals]-Zusammenfassung in der Auftragsketten-Detailansicht anzeigen.

Wenden Sie sich zur Aktivierung dieser Felder an Ihren Adobe Commerce Customer Success Manager oder erstellen Sie ein Support-Ticket.

### Verfügbarkeit auf Lagerebene überprüfen

Die neue GraphQL-Abfrage [`stockAvailability(skus: [String!]!)`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/stock-availability) gibt die Verfügbarkeit auf Lagerebene für bis zu 100 SKUs zurück. <!-- ACCS-2079 -->

>[!IMPORTANT]
>
>Diese Version enthält Änderungen an der GraphQL-Abfrage [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/source-availability).
>
>* Die Felder `is_saleable` und `backorder_message` werden aus `sourceAvailability` entfernt. Fordern Sie sie stattdessen über die Abfrage `stockAvailability` an.

### Bestand und Menge an Produkt-Feeds

Produkt-Feeds exportieren jetzt Lagerbestand- und Warenkorbmengeneinstellungen über das benutzerdefinierte Produktattribut `ac_inventory` sowie die Steuerklasse und das Attribut, die über die benutzerdefinierten Produktattribute `ac_tax_class` und `ac_attribute_set` festgelegt wurden. <!-- ACCS-1981, MDEE-1129 -->

<!-- needs link pending COMDOX-1862 -->

Da sich diese externen Endpunkte geändert haben, müssen Sie den Daten-Feed [manuell neu synchronisieren](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports).


### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Es wurde ein Problem behoben, bei dem Kategoriebilder nicht in GraphQL zurückgegeben wurden, wenn [!DNL AEM Assets] Visualisierungsbesitzer war. <!-- ACCS-1943 -->

* Es wurde ein Problem behoben, bei dem das Erstellen einer Kategorie bei Verwendung von [!DNL AEM Assets] einen Fehler zurückgeben konnte. <!-- CCSAAS-5562 -->

* Fehlerkorrektur - E-Mails zur Freigabe der Geschenkregistrierung können jetzt gesendet werden. <!-- CCSAAS-5312 -->

* Es wurde ein Problem behoben, bei dem die Mutation `placeOrder` GraphQL einen Fehler zurückgeben konnte, wenn Versandsteuertitel angefordert wurden. <!-- CCSAAS-5569 -->

* Es wurde ein Problem behoben, bei dem die Synchronisierung von Produkt-Feeds beendet werden konnte, wenn Attributoptionen Beschriftungen für gelöschte Stores oder keine Beschriftungen hatten. <!-- ACCS-2097 -->

* Es wurde ein Problem behoben, bei dem die Platzierung einer Bestellung aus einem Warenkorb, der über `PUT /V1/carts/:cartId/order` erstellt wurde, nach der Zahlungsautorisierung fehlschlagen konnte. <!-- ACCS-2091, PAY-6857 -->

* Es wurde ein Problem behoben, bei dem das Erstellen einer Bestellung aus dem Warenkorb eines Kunden in der [!DNL Commerce Admin] die Zahlungsautorisierungssumme ändern und die Adressen aus dem Warenkorb der Storefront des Kunden entfernen konnte. <!-- ACCS-2100 -->

* Wird ein Versandrabatt über die REST-API angewendet oder entfernt, während eine Bestellung über denselben Warenkorb aufgegeben wird, wird jetzt ein wiederholbarer Fehler zurückgegeben. <!-- ACCS-2077 -->

* Produktspeicherereignisse (`observer.catalog_product_save_commit_after` und `observer.catalog_product_save_after`) enthalten jetzt aktuelle verwandte, Upsell- und Crosssell-Produkte, wenn Produktlinks hinzugefügt, aktualisiert oder entfernt werden. <!-- ACCS-2049 -->

* Die `/V1/returns` REST-Endpunkte speichern jetzt benutzerdefinierte Attribute und geben sie zurück. <!-- CCSAAS-5588 -->

* Es wurde ein Problem behoben, bei dem das Feld `telephone` in der GraphQL-Eingabe `CartAddressInput` erforderlich war, was verhindern konnte, dass Versandmethoden an der Kasse angezeigt wurden. <!-- ACCS-1944 -->

* Es wurde ein Problem behoben, bei dem Sonderpreise mit einem Datumsbereich unter Verwendung der standardmäßigen Zeitzone anstelle der Website-Zeitzone exportiert wurden. <!-- ACCS-2101 -->

* Fehlerkorrektur - Bei Bestellungen über GraphQL interagieren Versandkosten und Steuern jetzt korrekt. <!-- ACCS-1995 -->

* Es wurde ein Problem behoben, bei dem das Aktivieren von [!UICONTROL Company] und [!UICONTROL Shared Catalog] im Website-Umfang fehlgeschlagen ist. <!-- ACCS-1999 -->

* Es wurde ein Problem behoben, bei dem einige konfigurierbare Produkte die Synchronisierung mit dem Katalog beendeten, wenn ein untergeordnetes Produkt einen leeren Wert für ein konfigurierbares Attribut hatte. <!-- ACCS-2107 -->

* Es wurde ein Problem behoben, bei dem [!UICONTROL New Return] E-Mails ohne die zurückgegebenen Elemente gesendet werden konnten, die aufgelistet waren, wenn die Bedingung, Auflösung oder der Grund eines Elements nicht festgelegt war. <!-- CCSAAS-5585 -->

* Es wurde ein Problem behoben, bei dem die Seite [!UICONTROL Catalog] > [!UICONTROL Categories] in [!DNL Commerce Admin] nicht für Stores mit Kategorieattributen geladen werden konnte, die keinen Eingabetyp haben. <!-- CCSAAS-5582 -->

* Es wurde ein Problem behoben, bei dem der Bereich [!UICONTROL Global] nicht in [!UICONTROL Content] > [!UICONTROL Design] > [!UICONTROL Configuration] geöffnet werden konnte. <!-- CCSAAS-5583 -->

* Es wurde ein Problem behoben, bei dem Admin-Benutzer ohne Berechtigung zum Bearbeiten des Produktpreises oder des Status die Seite [!UICONTROL Add Product] nicht öffnen konnten. <!-- CCSAAS-5584 -->

* Es wurde ein Problem behoben, bei dem das Steuersatzformular nicht im Multi-Store-Modus geöffnet werden konnte. <!-- ACCS-2102 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Oktober 2026 - #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 7. Oktober 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Firmendetails im Webhook zu Versandraten abrufen

Die Payload des Webhooks `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` enthält jetzt die benutzerdefinierten Attribute `company_id` und des Unternehmens, sodass [!DNL App Builder] Versandintegrationen die Berechtigung ermitteln können, z. B. den kostenlosen Versand, ohne [!DNL Commerce] aufzurufen. Ordnen Sie die `rateRequest.company` Felder in der [!UICONTROL Hook Fields]-Konfiguration des Webhooks zu. <!-- CCSAAS-5485 -->

### Verwalten von Katalogpreisregeln in REST

Mit den neuen [REST-API-Endpunkten](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/catalog-price-rules) können Integrationen [Katalogpreisregeln](https://experienceleague.adobe.com/de/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog) programmgesteuert verwalten und durchsuchen. <!-- ACCS-1621 -->

Die folgenden Endpunkte sind durch die Berechtigung `Magento_CatalogRule::promo_catalog` geschützt, die auch den Bildschirm „Preisregel für den Admin-Katalog“ schützt. Zugriff auf Admin- oder Integrationsebene ist erforderlich, um diesen Endpunkt zu verwenden.

* `GET /V1/catalogPriceRules/metadata` - Entdecken Sie die zulässigen Rabattaktionen und die Bedingungsattribute mit ihren Operatoren und Wertquellen.
* `GET /V1/catalogPriceRules/search` - Listen- und Suchregeln mit den standardmäßigen Suchkriterien (Filter, Sortieren, Paging).
* `GET /V1/catalogPriceRules/:ruleId` - Erhalten Sie eine Regel, einschließlich der vollständigen Bedingungsstruktur.
* `POST /V1/catalogPriceRules` - Regel erstellen.
* `PUT /V1/catalogPriceRules/:ruleId` - Aktualisieren einer Regel. Senden Sie nur die Felder, die Sie ändern möchten.
* `DELETE /V1/catalogPriceRules/:ruleId` - Regel löschen.

### Schutz vordefinierter Uploads mit reCAPTCHA

Sie können jetzt eine [!DNL Google reCAPTCHA]-Validierung der [`initiateUpload` GraphQL-Mutation](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload) verlangen, um Uploads vordefinierter Dateien zu schützen. Um diese Einstellung in der [!DNL Admin] zu aktivieren, navigieren Sie zu [!UICONTROL **Für vorab erstellten Upload aktivieren**] in [!UICONTROL **Stores**] > [!UICONTROL **Konfiguration**] > [!UICONTROL **Sicherheit**] > [!UICONTROL **Google reCAPTCHA-Storefront**]. <!-- CCSAAS-5490 -->

### Erstellen benutzerdefinierter Attribute für Rückgaben mit REST

Die `/V1/returns` REST-API-Endpunkte akzeptieren benutzerdefinierte Rückgabeattribute (RMA)-Elemente, sodass Backend-Integrationen wie Order Management-Systeme Rückgabefelder synchronisieren können, ohne die GraphQL-API der Storefront zu verwenden.

Legen Sie Datei- und Bildattributwerte mit einem Schlüssel aus dem Fluss `/V1/media/initiate-upload` und `finish-upload` fest. <!-- CCSAAS-5502 -->

### Registrierung für Gastunternehmen einschränken

Mit einer neuen Konfigurationsoption können Sie verhindern, dass nicht authentifizierte Gastkunden ein Unternehmen über die `createCompany` GraphQL-Mutation im Storefront registrieren.

Diese Option ist in [!DNL Commerce Admin] nicht verfügbar. Um sie zu aktivieren, setzen Sie das Konfigurations-Flag `btob/company/restrict_guest_company_registration` mit dem REST-API-Endpunkt [`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) auf `1`:

```json
{
  "config": {
    "btob/company/restrict_guest_company_registration": "1"
  }
}
```

Wenn diese Option aktiviert ist, blockiert [!DNL Commerce] Gastaufrufer sowohl aus der `createCompany`-Mutation als auch aus der `isCompanyEmailAvailable`-Abfrage. <!-- ACCS-1823 -->

### Prüfen einer Bestellung über GraphQL

Das GraphQL-Eingabeobjekt `CustomerOrdersFilterInput` unterstützt jetzt ein Feld `original_number`, mit dem Sie nach einer beliebigen Bestellnummer in einer Kette zur Bearbeitung von Bestellungen filtern können. Die Antwort gibt die ursprüngliche Reihenfolge und alle Bestellungen zurück, die aus nachfolgenden Bearbeitungen als einzelne Kette erstellt wurden, wobei der `order_original_id`-Filter in REST übereinstimmt. <!-- ACCS-1442 -->

Wenden Sie sich zur Aktivierung dieser Funktion an Ihren Adobe Commerce Customer Success Manager oder erstellen Sie ein Support-Ticket.

### Planen von Katalogpreisregeln nach Datum und Uhrzeit

Sie können jetzt die Tageszeit für eine [Katalogpreisregel](https://experienceleague.adobe.com/de/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog) festlegen, die in der [!DNL Commerce Admin] beginnen oder enden soll. <!-- ACCS-1762 -->

### Anwenden benutzerdefinierter Versandrabatte über die Admin-REST-API

Sie können jetzt über die Admin-REST-API einen beliebigen [Versandrabatt](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/shipping-discounts) auf einen Warenkorb anwenden, für Fälle, die nicht zu einer Warenkorb-Preisregel passen.

Rabatt mithilfe von `POST /V1/carts/:cartId/shipping-discount` festlegen. Zugriff auf Admin- oder Integrationsebene ist erforderlich, um diesen Endpunkt zu verwenden. <!-- ACCS-1156 -->

### Hinzufügen von Artikeln zum Warenkorb zu einem benutzerdefinierten Preis

Sie können jetzt einen [benutzerdefinierten Preis für einen Warenkorbartikel](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price) festlegen, indem Sie das `custom_price`-Erweiterungsattribut zu den REST-Endpunkten für das standardmäßige Hinzufügen oder Aktualisieren des Warenkorbartikels (`POST /V1/carts/:cartId/items` und `PUT /V1/carts/:cartId/items/:itemId`) hinzufügen. Sie müssen ein Admin- oder Integrations-Token angeben, um einen benutzerdefinierten Preis festzulegen. Anfragen mit einem negativen Preis oder einem nicht unterstützten Produkttyp, z. B. einem Produktpaket mit dynamischer Preisgestaltung, werden abgelehnt. <!-- ACCS-1155 -->

```json
{
  "cartItem": {
    "sku": "t-shirt",
    "qty": 1,
    "quote_id": 17,
    "extension_attributes": { "custom_price": 15.00 }
  }
}
```

Die Endpunkte `GET /V1/carts/:cartId` und `GET /V1/carts/:cartId/items` geben auch den Wert `custom_price` zurück.

### Vom Administrator erstellte Warenkörbe von Warenkörben in der Storefront isolieren

Eine standardmäßig deaktivierte Opt-in-Funktion isoliert Warenkörbe, die Administratoren und Integrationen über die REST-API erstellen können, vom aktiven Warenkorb der Kunden. Wenn diese Option aktiviert ist, erstellt `POST /V1/customers/:customerId/carts` immer einen neuen inaktiven Warenkorb, den Admin- und Integrationsaufrufer über die REST-Endpunkte des Warenkorbs verwalten können, ohne den Warenkorb des Käufers zu ändern. <!-- ACCS-1153 -->

Wenden Sie sich zur Aktivierung an Ihren Adobe Commerce Customer Success Manager oder erstellen Sie ein Support-Ticket.

### Senden von Transaktions-E-Mails über Plattformen von Drittanbietern

Mit neuen Ereignissen können Sie über [!DNL App Builder] Transaktions-E-Mails von einer E-Mail-Plattform eines Drittanbieters wie [!DNL Salesforce Marketing Cloud] senden. Folgende Ereignisse über [!DNL Adobe I/O Events] abonnieren: <!-- ACCS-1929 -->

* `observer.customer_balance_save_after` - Ein Kontostand wird gespeichert. Fügen Sie eine Abonnementregel hinzu, bei der `notify_by_email` gleich `1` ist, um ein Ereignis pro E-Mail für die Gutschrift eines Stores zu erhalten.
* `observer.giftcard_item_email_send_after` - Für einen Bestellartikel wird eine E-Mail mit einer Geschenkkarte gesendet. Die Payload enthält alle Geschenkkartencodes für den Artikel.
* `plugin.customer.api.account_management.activate` - Ein Kunde bestätigt sein Konto.
* `plugin.negotiable_quote.api.negotiable_quote_management.decline` - Ein verhandelbares Angebot wird abgelehnt.

### Bulk-API-Beschränkungen

Die [Bulk-API](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints) erzwingt jetzt eine maximale Anzahl von Entitäten pro Anfrage. Anfragen, die das Limit überschreiten, geben einen Fehler zurück. Das nicht konfigurierbare Feld [!UICONTROL Maximum Entities Per Bulk Request] in der [Konfigurationsreferenz](https://experienceleague.adobe.com/de/docs/commerce-admin/config/general/bulk-api) zeigt das Limit an. Weitere Informationen finden Sie unter [API-Sicherheit](https://developer.adobe.com/commerce/webapi/get-started/api-security#input-limit-for-rest-endpoints). <!-- ACCS-703 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Die [!DNL Commerce Admin] zeigt jetzt eine Warnung an, wenn Sie einen Webhook erstellen oder bearbeiten, der die Adobe I/O Runtime `X-OW-EXTRA-LOGGING`-Kopfzeile enthält, die auf `on` gesetzt ist. Die Kopfzeile ist für das Debugging vorgesehen und wird in der Produktion nicht empfohlen. <!-- CCSAAS-5486 -->

* Dateien, die über vordefinierte S3-Upload-URLs hochgeladen wurden, werden jetzt zusätzlich auf Malware überprüft. <!-- ACCS-1463 -->

* Es wurde ein Problem behoben, bei dem die verkaufbare Menge für Produkte nicht gemeldet wurde, was fälschlicherweise die Lagerprüfungen „Zum Warenkorb hinzufügen“, „REST“ und &quot;GraphQL&quot; blockierte. <!-- ACCS-1908 -->

* Es wurde ein Problem behoben, bei dem im Kundenraster [!DNL Commerce Admin] doppelte Zeilen für B2B-Kunden angezeigt wurden, die zu einem Unternehmen gehörten. <!-- ACCS-1143 -->

* Es wurde ein Problem behoben, bei dem beim Speichern der Integrationskonfiguration [!DNL AEM Assets] der Mandant nicht registriert wurde. <!-- ACAP-1317 -->

* Es wurde ein Problem behoben, bei dem ein Sonderpreis das Ablaufdatum überdauern konnte. <!-- CCSAAS-5499 -->

* Es wurde ein Problem behoben, bei dem das Raster [!UICONTROL Return Items] für eine ausstehende Rückgabe nicht geladen werden konnte. <!-- CCSAAS-5514 -->

* Es wurde ein Problem behoben, bei dem die Anforderung von Warenkorbpreisen oder -summen einen Fehler zurückgeben konnte, wenn der Warenkorb einen nicht vorrätigen Artikel enthielt. <!-- CEXT-6776 -->

* Es wurde ein Problem behoben, bei dem der Inventarbenutzer die Nachrichtenwarteschlange überfordern konnte, wenn er versuchte, eine fehlende SKU zu finden. <!-- ACCS-1976 -->

* Die GraphQL-Abfrage `customerDownloadableProducts` gibt jetzt Dateimetadaten für herunterladbare Produkte zurück, die mit einer externen URL konfiguriert sind, sodass Storefronts den Dateityp bestimmen können und feststellen können, ob das Asset geöffnet oder heruntergeladen werden soll. <!-- ACCS-1735 -->

* Die GraphQL-Abfrage `sourceAvailability` wendet jetzt Berechtigungen für freigegebene B2B-Kataloge und -Kategorien an, sodass Käufer nur für Produkte pro Quelle erhalten, die sie sehen dürfen. <!-- ACCS-1888 -->

* Es wurde ein Problem behoben, bei dem Kundinnen und Kunden kein Kennwort über den Begrüßungs-E-Mail-Link festlegen konnten und neu erstellte Kundinnen und Kunden nicht im Kundenraster [!DNL Commerce Admin] angezeigt wurden. <!-- ACCS-1979 -->

* Es wurde ein Problem behoben, bei dem über die Auftrags-Bearbeitungs-REST-API bearbeitete Bestellungen Artikel mit dem falschen Preis speichern konnten. <!-- ACCS-1982 -->

* Es wurde ein Problem behoben, bei dem Produkte, die aus dem freigegebenen Katalog eines Unternehmens entfernt wurden, weiterhin in der Storefront sichtbar blieben und unbeaufsichtigt aus dem Warenkorb entfernt wurden. <!-- CCSAAS-5544 -->

* Es wurde ein Problem behoben, bei dem ein freigegebenes Katalogprodukt in einer Kategorie, die der Kundengruppe verweigert wurde, in der Storefront auftauchte, aber nicht zum Warenkorb hinzugefügt werden konnte. Eine Berechtigung zum Ablehnen von Kategorien hat jetzt Vorrang vor der Mitgliedschaft in einem freigegebenen Katalog. <!-- CCSAAS-5549 -->

* Fehlerkorrektur - Bei einer Bestellung über GraphQL tritt jetzt kein Fehler mehr auf, wenn ein Versandsteuerartikel keinen Titel hat. <!-- CCSAAS-5552 -->

* Es wurde ein Problem behoben, bei dem der REST-Endpunkt `GET /V1/customers/:customerId/companyRoles` leere Berechtigungen für einen Unternehmensadministrator zurückgab. <!-- ACCS-1998 -->

{{accs-release}}

>[!ENDSHADEBOX]

## September 2026 - #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 22. September 2026 zu Produktionsumgebungen hinzugefügt.

>[!BEGINSHADEBOX]

### Anhängen von Dateien und Bildern an Rückgabeanforderungen

Kunden können jetzt Dateien und Bilder hochladen, wenn sie eine Rückgabeanfrage über die GraphQL-Mutation [`requestReturn`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/mutations/request-return/#request-a-return-with-an-image-attachment) der Storefront senden. Verwenden Sie die [`initiateUpload`-Mutation](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#recaptcha-validation), um die Datei hochzuladen, und weisen Sie dann den zurückgegebenen Schlüssel einem benutzerdefinierten Rückgabeelement-Attribut zu. <!-- CCSAAS-5410 -->

### Darstellung der Lagerbestandsquelle steuern

Jede Inventarquelle enthält jetzt auf der [Seite zur Quellbearbeitung](https://experienceleague.adobe.com/de/docs/commerce-admin/inventory/sources/sources-add) in den [!DNL Commerce Admin] einen Umschalter [!UICONTROL **Sichtbar auf Storefront**] ([!UICONTROL **Stores**] > [!UICONTROL **Inventar**] > [!UICONTROL **Quellen**]). Die GraphQL-Abfrage [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) gibt nur Stock-Informationen für Quellen zurück, die Sie als sichtbar kennzeichnen. Quellen sind standardmäßig ausgeblendet. <!-- ACCS-1645 -->

### Anleitung für Sendungen aus mehreren Quellen

Wenn eine Bestellung Artikel enthält, die für verschiedene Inventarquellen nominiert sind, werden Sie jetzt automatisch von der Seite [!DNL Commerce Admin] [!UICONTROL **Source-Auswahl**] durch die Auswahl der entsprechenden Quelle für jeden Artikel geleitet. <!-- ACCS-1832 -->

### Verfügbarkeitsdetails der Abfragenquelle für die Storefront

Die GraphQL-Abfrage [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) gibt jetzt zusätzliche Informationen für Storefronts zurück:

* Jede Quelle enthält ihre `name`- und eine `is_pickup_location_active`-Markierung, sodass Storefronts Quellnamen anzeigen und aktive Abholorte im Laden identifizieren können. <!-- ACCS-1614 -->

* Der Typ `SourceAvailability` enthält jetzt die Felder `is_saleable` und `backorder_message`, sodass Storefronts [!UICONTROL Add to Cart] auf die tatsächliche Verkaufsfähigkeit anstatt auf den physischen Bestand auswerten können. <!-- ACCS-1858 -->

### Abrufen von Kundenberechtigungen

Ein neuer [!DNL Commerce] REST-Endpunkt (`GET /V1/customers/:customerId/companyRoles`) gibt alle Unternehmensrollen und -berechtigungen zurück, die einem Kunden zugewiesen sind. Der GraphQL-`CompanyBasicInfo`-Typ enthält jetzt auch `role_id`-, `role_name`- und Berechtigungsdaten, sodass Integrationen die Unternehmensrollenzuweisungen einer Benutzerin oder eines Benutzers für alle zugehörigen Konten in einer einzigen Anfrage abrufen können. <!-- ACCS-1617 -->

### Webhook zum Speichern einer Rechnung abonnieren

Mit dem Webhook `observer.sales_order_invoice_save_after` können Sie nach dem Speichern einer Rechnung eine Logik ausführen. <!-- CEXT-6706 -->

### Informationen zu nominierten Quellen anzeigen

Wenn ein Auftrag Artikel mit einer nominierten Lagerquelle enthält, kennzeichnet [!DNL Commerce Admin] diese Artikel jetzt auf der Auftragsansichtsseite und im Bildschirm zur Auswahl der Lieferquelle, sodass Händler Bestellungen aus der richtigen Quelle ausführen können. <!-- ACCS-941 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Das Laden des Warenkorbs und der Checkout-Preisstufe wurde optimiert, um Probleme mit einer großen Anzahl freigegebener Kataloge zu vermeiden. <!-- ACCS-1150 -->

* Es wurde ein Problem behoben, bei dem Änderungen an Dateiattributen nicht berücksichtigt wurden. <!-- CCSAAS-5395 -->

* Es wurde ein Problem behoben, bei dem Produktüberschreibungsdaten inkonsistent sein konnten. <!-- ACCS-1844 -->

* Es wurde ein Problem behoben, bei dem gleichzeitige REST-API-Anfragen zeitweise einen 401-Fehler verursachen konnten. <!-- CCSAAS-5417 -->

* Es wurde ein Problem behoben, bei dem das Start- oder Enddatum einer Warenkorbpreisregel unerwartet funktionieren konnte, wenn keine explizite Zeit festgelegt wurde. <!-- ACCS-1856 -->

* Es wurde ein Problem behoben, bei dem eine Warenkorb-Preisregel nicht vorhandene Start- oder Enddaten akzeptierte. <!-- ACCS-1902 -->

* Ein Problem wurde behoben, das dazu führte, dass die Konfiguration [!UICONTROL Catalog] nicht gespeichert wurde. <!-- CCSAAS-5436 -->

* Fehlerkorrektur - Bei gleichzeitigen Anfragen an die Import-API (`POST /V1/import/json`) tritt jetzt kein Fehler mehr auf. <!-- ACCS-1053 -->

* Es wurde ein Problem behoben, bei dem die Verkaufsmenge die Verfügbarkeit von Produkten mit einer nominierten Lagerquelle überbewerten konnte. <!-- ACCS-1103 -->

* Es wurde ein Problem behoben, bei dem die Order Comment-API (`POST /V1/orders/{id}/comments`) die Groß-/Kleinschreibung nicht berücksichtigte. <!-- ACCS-1752 -->

{{accs-release}}

>[!ENDSHADEBOX]

## September 2026 - #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Artikel wurden am 8. September 2026 in der Produktionsumgebung veröffentlicht.

>[!BEGINSHADEBOX]

### Adobe Commerce as a Cloud Service auf 2.4.9 aktualisiert

[!DNL Adobe Commerce as a Cloud Service] enthält jetzt alle Änderungen ab [!DNL Adobe Commerce] Version 2.4.9.

Weitere Informationen finden Sie in den Versionshinweisen zu [Adobe Commerce 2.4.9](https://experienceleague.adobe.com/de/docs/commerce-operations/release/notes/adobe-commerce/2-4-9).

### Synchronisieren von Sandbox- und Produktionskonfigurationen über die REST-API

Mit den neuen [`GET`- und `PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) REST-API-Endpunkten können Integrationen Commerce-Systemkonfigurationswerte lesen und aktualisieren, darunter:

* Informationen speichern
* Versand- und Steuereinstellungen
* Einstellungen für Zahlungsmethoden
* B2B- und Unternehmenseinstellungen

Diese Endpunkte ermöglichen es Admins, die Konfiguration in allen Umgebungen programmgesteuert zu synchronisieren, anstatt [!DNL Commerce Admin] manuell neu zu konfigurieren. Wenn Sie `GET /V1/system/config` in Ihrer Sandbox-Umgebung ausführen und dann `PUT /V1/system/config` mit der zuvor abgerufenen Sandbox-Konfiguration ausführen, können Sie Konfigurationsänderungen von Sandbox mit der Produktion synchronisieren. <!-- ACCS-607, CCSAAS-5346 -->

### Verfügbarkeit des Abfrageinventars über GraphQL

Eine neue GraphQL-Abfrage [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) gibt die Lagerverfügbarkeit pro Quelle für eine oder mehrere SKUs zurück, sodass Storefronts wie Produkt- und Kategorieseiten genaue Lagerinformationen für jede Lagerquelle anzeigen können.

[Verfügbarkeit für **pro Source aktivieren**](https://experienceleague.adobe.com/de/docs/commerce-admin/inventory/configuration/global-options). <!-- ACCS-933 -->

### Lesen persistenter Wunschlisten- und Kontofreigabeeinstellungen über GraphQL

Die GraphQL-Abfrage [`storeConfig`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/store-config/#query-a-stores-persistent-cart-and-account-sharing-configuration) gibt jetzt die Konfigurationswerte `persistent_enabled`, `persistent_shopping_cart`, `persistent_options_wishlist` und `share_customer_accounts_scope` zurück, sodass Storefronts auf die Einstellungen für den beständigen Warenkorb und die Wunschliste von Händlern zugreifen können, ohne den Support zu kontaktieren. <!-- USF-4051 -->

### Kundenbestellungen nach Produkt, SKU oder Auftrags-ID suchen

Die GraphQL-Eingabe [`CustomerOrdersFilterInput`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/queries/customer) unterstützt jetzt ein optionales Feld `search`, das mit der Bestellnummer, der Artikel-SKU oder dem Elementnamen in Kombination mit anderen von Ihnen bereitgestellten Filtern übereinstimmt. <!-- USF-4290 -->

### Aktualisieren und Löschen benutzerdefinierter E-Mail-Vorlagen über die API

Mit den neuen `PUT` und `DELETE` [benutzerdefinierten E-Mail](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)-Vorlagen-Endpunkten können Integrationen benutzerdefinierte E-Mail-Vorlagen aktualisieren und löschen. <!-- CCSAAS-5091 -->

### Anzeigen von Produktoptionengruppen und -kennungen über die REST-API

Der `GET /V1/products/:sku/options`-REST-Aufruf gibt jetzt für jede Option die Felder `group` und `option_uids` zurück, wobei die bereits über GraphQL verfügbaren Kennungen übereinstimmen. <!-- ACCS-1370 -->

### Neue freigegebene Katalogereignisse

Die folgenden freigegebenen Katalogereignisse können jetzt mit [!DNL Adobe I/O Events] abonniert werden:<!-- ACCS-1532 -->

* Kategoriezuweisung (`observer.shared_catalog_assign_categories`)
* Zuweisung von Kategorie aufheben (`observer.shared_catalog_unassign_categories`)
* Unternehmenszuweisung (`plugin.magento.shared_catalog.api.company_management.assign_companies`)
* Zuweisung von Firma aufheben (`plugin.magento.shared_catalog.api.company_management.unassign_companies`)
* Zuweisung von Firma für alle aufheben (`plugin.magento.shared_catalog.api.company_management.unassign_all_companies`)
* Freigegebener Katalog gespeichert (`plugin.magento.shared_catalog.api.shared_catalog_repository.save`)
* Freigegebener Katalog gelöscht (`plugin.magento.shared_catalog.api.shared_catalog_repository.delete`)

### Verwenden von Unternehmensadressen für Bestellungen, Angebote und Rücksendungen

Die Adressbücher des Unternehmens sind jetzt in zusätzliche B2B-Workflows integriert. Unternehmen, die ein freigegebenes Adressbuch verwenden, sehen konsistente Adressen für das gesamte Unternehmen:

* Bestellungen
* Sofortiger Kauf
* Geschenkgutschein
* nachbestellen
* Rückgaben und RMAs
* Rechnungen
* Sendungen
* Gutschriften
* Verhandelbare Angebote
* Angebotsvorlagen

Detaillierte Informationen, einschließlich GraphQL-Mutationen und REST-Endpunkten, finden Sie im Änderungsprotokoll zum [Storefront-Kompatibilitätspaket für B2B](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/#storefront-compatibility-b2b-package-v1-0-24-2026-07-20).

<!-- USF-3629, USF-4187, USF-4188, USF-4189, USF-4191, USF-4192, USF-4193, USF-4194, USF-4195 -->

### Bilder aus Store-Ansichten in [!DNL AEM Assets] ausblenden

Die [!DNL AEM Assets]-Integration unterstützt jetzt einen `hiddenStoreViews`-Parameter, sodass importierte Bilder in bestimmten Store-Ansichten als ausgeblendet erfasst werden können. Auf diese Weise können Sie verschiedene Produktbilder für verschiedene regionale oder demografische Storefronts anzeigen. <!-- ACAP-1308 -->

### Onboarding von PayPal-Konten im Website-Umfang

Händler können jetzt das Onboarding eines anderen PayPal-Kontos auf der Website direkt über [!DNL Commerce Admin] selbst durchführen. Die Zahlungsdienste-Startseite enthält jetzt die Schaltfläche **Mit einem anderen PayPal-Konto für eine Website verbinden**, die zur Admin-Konfigurationsseite für Zahlungsmethoden weiterleitet. Weitere Informationen finden Sie unter [Verbindung mit einem anderen PayPal-Konto für eine Website herstellen](https://experienceleague.adobe.com/de/docs/commerce/payment-services/configure/connect-website-account). <!-- PAY-6961 -->

### Kostenlose Preisregeln für Geschenkwagen

Die Preisregel [**Geschenk kostenlos** für den Warenkorb](https://experienceleague.adobe.com/de/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-free-gift) ist jetzt in der [!DNL Commerce Admin] für Storefronts verfügbar.
<!-- AC-17678 -->

Mit dieser Regel können Sie ein kostenloses Geschenkprodukt zum Warenkorb hinzufügen, wenn die Regelbedingungen erfüllt sind. Wenn eine Regel eine Auswahl erfordert, können Käufer eine Geschenk-SKU mit der neuen [`selectFreeGiftForCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift) GraphQL-Mutation auswählen, die konfigurierbare und gebündelte Geschenkprodukte unterstützt.

### Planen von Warenkorbpreisregeln nach Datum und Uhrzeit

Sie können jetzt die Tageszeit festlegen, zu der eine [Warenkorb-Preisregel](https://experienceleague.adobe.com/de/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-create#rule-information) in der [!DNL Commerce Admin] beginnen oder enden soll. Im Raster „Warenkorbpreisregeln“ werden die geplanten Zeiten angezeigt und die REST-API berücksichtigt eine am `from_date` und `to_date` eingereichte Zeit, anstatt die Regel auf Mitternacht festzulegen. <!-- ACCS-970 -->

<!-- commenting this out until the B2B compatibility package version is live. -->

<!-- ### Use a temporary shipping address at B2B checkout -->

<!-- B2B company customers can now enter a custom, temporary shipping address during checkout without saving it to the Company Address Book, when custom shipping addresses are allowed. For detailed information, see the [Storefront Compatibility B2B Package changelog](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/) and view the **Storefront Compatibility B2B Package v1.0.28** section. USF-4310 -->

### Bestellbearbeitungen im Bestellverlauf erfassen

>[!IMPORTANT]
>
>Diese Funktion ist standardmäßig deaktiviert. Wenden Sie sich zur Aktivierung an Ihren Adobe Commerce Customer Success Manager oder erstellen Sie ein Support-Ticket.

Wenn eine Bestellung bearbeitet wird, kann Commerce jetzt einen für Menschen lesbaren Kommentar zum Verlauf der neuen Bestellung hinzufügen, der zusammenfasst, was sich in Bezug auf die ersetzte Bestellung geändert hat. <!-- ACCS-1157 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Fehlerkorrektur - Es tritt jetzt kein Fehler mehr auf, wenn mit der E-Mail-Adresse eines registrierten Kunden Gastbestellungen aufgegeben werden. <!-- CCSAAS-5313 -->

* Es wurde ein Problem behoben, bei dem wiederholte Datenexportausführungen zu Ressourcenproblemen führen konnten. <!-- CCSAAS-5275 -->

* Es wurde ein Fallback-Problem mit GraphQL-Mediensammlungs-Beschriftungen in der [!DNL AEM Assets]-Integration behoben. <!-- ACAP-1308 -->

* Es wurde ein Problem mit [!DNL PayPal] SDK-Parametern behoben, das sich auf das Checkout-Rendering auswirken konnte. <!-- PAY-6961 -->

* Es wurde ein Problem behoben, bei dem nicht unterstützte [!DNL Payment Services] Zahlungsmethoden an der Kasse angezeigt wurden. <!-- PAY-6976 -->

* Es wurde ein Problem behoben, bei dem Ereignis-Payloads mit Feldern mit Array-Werten, wie freigegebene Katalogkategorie- und Unternehmenszuweisungsereignisse, leere Objekte anstelle der erwarteten Daten enthalten konnten. <!-- CEXT-6554 -->

* Es wurde ein Problem behoben, bei dem die Konfiguration mehrerer durchsuchbarer Kunden- oder Kundenadressenattribute zu Anzeigefehlern führen konnte. Das Kundenraster benachrichtigt Sie jetzt, wenn Sie das Limit erreichen. <!-- CCSAAS-5303 -->

* Es wurde ein Problem behoben, bei dem Kategoriebild-URLs im Kategoriedaten-Export-Feed beschädigt wurden. <!-- ACCS-1571 -->

* Es wurde ein Problem behoben, bei dem die gleichzeitige Zuweisung oder das Aufheben der Zuweisung von Produkten in verschiedenen freigegebenen Katalogen gelegentlich fehlschlagen konnte. <!-- CCSAAS-5287 -->

* Wenn Sie **In Suchoptionen verwenden** auf „Nein“ setzen, bleibt das Attribut als Rasterspalte sichtbar, zählt jedoch nicht zum 16-Spalten-Limit. <!-- CCSAAS-5370 -->

* Es wurde ein Problem behoben, das sich auf die Admin-Navigation auswirken konnte. <!-- CCSAAS-5232 -->

* Es wurde ein Problem behoben, bei dem leere Warenkörbe Gesamtwerte ungleich null melden konnten. <!-- ACCS-1730 -->

>[!ENDSHADEBOX]

## August 2026 - #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Artikel wurden am 12. August 2026 in der Produktionsumgebung veröffentlicht.

>[!BEGINSHADEBOX]

### Abonnieren eines Ereignisses für Rechnungszahlungen

Bei der Aufzeichnung einer Rechnungszahlung wird ein neues `observer.sales_order_invoice_pay`-Ereignis ausgegeben, sodass Integrationen das Ereignis abonnieren können, anstatt nach Änderungen des Rechnungsstatus abzurufen. <!-- CEXT-5983 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Es wurde ein Problem behoben, bei dem das Abrufen der einem Kunden zugewiesenen Unternehmen über GraphQL langsam sein konnte. <!-- ACCS-1425 -->

>[!ENDSHADEBOX]

## Juli 2026

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Ab dem 28. Juli 2026 sind die folgenden Elemente in Produktionsumgebungen verfügbar.

>[!BEGINSHADEBOX]

### Bestellungen mit REST bearbeiten

>[!IMPORTANT]
>
>Diese Funktion ist standardmäßig deaktiviert. Wenden Sie sich zur Aktivierung an Ihren Adobe Commerce Customer Success Manager oder erstellen Sie ein Support-Ticket.

Neue [REST-API-Endpunkte](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/) replizieren die Funktion [!DNL Commerce Admin] [!UICONTROL **Bestellung bearbeiten**], sodass Integrationen eine Bestellung programmgesteuert bearbeiten können:

| Methode | Endpunkt | Beschreibung |
| --- | --- | --- |
| `POST` | `/V1/orders/{orderId}/edit/start` | Kopieren Sie die Bestellung in einen neuen bearbeitbaren Warenkorb und geben Sie die Warenkorb-ID zurück. |
| `POST` | `/V1/orders/{orderId}/edit/submit` | Senden Sie den geänderten Warenkorb als neue Bestellung und stornieren Sie die ursprüngliche Bestellung. |

Ändern Sie nach dem Aufruf von `edit/start` den zurückgegebenen Warenkorb mit den standardmäßigen Warenkorb-REST-Endpunkten und rufen Sie dann `edit/submit` auf. Die neue Bestellung übernimmt die Zahlungsmethode der ursprünglichen Bestellung, es sei denn, Sie überschreiben sie über den Warenkorb, und sie wird als verknüpfter Ersatz für das stornierte Original erstellt. Für beide Endpunkte ist die ACL-Ressource `Magento_Sales::actions_edit` erforderlich. <!-- ACCS-1284 -->

### Bestellungen und Rechnungen nach Firma filtern

Die `GET /V1/orders`- und `GET /V1/invoices` REST-API-Endpunkte unterstützen jetzt das Filtern nach `company_id` und `company_name`, sodass B2B-Integrationen in einer einzigen Anfrage Bestellungen oder Rechnungen für ein bestimmtes Unternehmen abrufen können. <!-- ACCS-1111, CCSAAS-5076 -->

### Importieren Sie mehr Couponcodes pro Datei

Die Obergrenze für den Massenimport von Gutscheinen pro Datei kann angepasst werden, indem Sie sich an Ihren Adobe Commerce Customer Success Manager wenden oder ein Support-Ticket erstellen. <!-- CCSAAS-5176 -->

### Verwalten von benutzerdefinierten E-Mail-Vorlagen über die API

Mit den folgenden neuen REST-API-Endpunkten können Integrationen [benutzerdefinierte E-Mail-Vorlagen](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) auflisten, abrufen und erstellen:

| Methode | Endpunkt | Beschreibung |
| --- | --- | --- |
| `GET` | `/V1/custom-email/templates` | Listen Sie Ihre benutzerdefinierten E-Mail-Vorlagen auf und geben Sie die ID, den Code, den Betreff und den Typ jeder Vorlage zurück. |
| `GET` | `/V1/custom-email/templates/{id}` | Rufen Sie eine einzelne Vorlage ab, einschließlich ihres Textkörpers und Stils. |
| `POST` | `/V1/custom-email/templates` | Erstellen Sie eine benutzerdefinierte E-Mail-Vorlage und geben Sie deren Server-zugewiesene ID zurück. |

Anstatt die ID manuell zu suchen, eine zurückgegebene Vorlagen-ID mit dem Endpunkt `POST /V1/custom-email/send` verwenden.

Alle `custom-email` Endpunkte erfordern Zugriff auf die `Marketing > Communications > Email template` [Rollenressource](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/user-accounts/permissions-user-roles#step-2assign-resources). <!-- CCSAAS-5089, CCSAAS-5090 -->

### Verwalten der vollständigen Bestellsequenz über die REST-API

>[!IMPORTANT]
>
>Diese Funktion ist experimentell und muss aktiviert werden, indem Sie sich an Ihren Adobe Commerce Customer Success Manager wenden oder ein Support-Ticket erstellen.

Neue [`orderChain` REST-API-Endpunkte](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/) ermöglichen es Integrationen, eine Bestellung anhand ihrer ID zu ändern und automatisch die gesamte Kette bearbeiteter Bestellungen aufzulösen:

| Methode | Endpunkt | Beschreibung |
| --- | --- | --- |
| `POST` | `/V1/orderChain/{orderId}/invoice` | Erstellen Sie eine Rechnung für die Bestellung, wobei die Artikel über die Bestellkette hinweg zur Rechnung aufgelöst werden. |
| `POST` | `/V1/orderChain/{id}/cancel` | Bricht die aktuelle Bestellung ab. |
| `POST` | `/V1/orderChain/{id}/hold` | Bestellung zurückstellen. |
| `POST` | `/V1/orderChain/{id}/unhold` | Entfernen Sie die Sperre aus der Bestellung. |
| `POST` | `/V1/orderChain/{id}/emails` | Senden Sie eine E-Mail-Benachrichtigung zur Bestellung. |
| `POST` | `/V1/orderChain/{id}/comments` | Fügen Sie der Bestellung einen Kommentar hinzu. |
| `GET` | `/V1/orderChain/{id}/comments` | Abrufen der Bestellkommentare. |
| `GET` | `/V1/orderChain/{id}/statuses` | Abrufen des aktuellen Bestellstatus. |

`GET` Endpunkte, die das Filtern von Rechnungen, Sendungen, Gutschriften und Rücksendungen unterstützen, unterstützen jetzt das Filtern nach `order_original_id`. Die Filterung nach `order_original_id` gibt Details zur gesamten Bestellkette zurück, nicht nur zur einzelnen Bestellung. Ein Beispielendpunkt, der diese Funktion unterstützt, ist `GET /V1/invoices`. <!-- ACCS-1004, ACCS-1005 -->

### Suchen des Sortierrasters nach benutzerdefinierten Attributwerten

>[!IMPORTANT]
>
>Diese Funktion ist standardmäßig deaktiviert. Wenden Sie sich zur Aktivierung an Ihren Adobe Commerce Customer Success Manager oder erstellen Sie ein Support-Ticket.

Händler können jetzt das Bestellraster [!DNL Commerce Admin] nach den Werten filtern, die in den benutzerdefinierten Sortierattributen gespeichert sind. In der Filterzeile für das Sortierraster ist ein Filter für [!UICONTROL **benutzerdefinierte Attribute**] verfügbar.<!-- ACCS-923 -->

### Eine nominierte Lagerquelle für Warenkorbartikel festlegen

Die neue `setNominatedSourceOnCartItems` GraphQL-Mutation weist Warenkorbelementen eine bestimmte Inventarquelle zu und unterstützt Szenarien wie Ladenaufnahme (BOPIS) und Versand aus dem Geschäft. Die Mutation akzeptiert eine `cart_id` und eine Liste von Elementen mit jeweils einer `cart_item_uid` und einer `source_code` und gibt alle `rejected_items` mit dem strukturierten Fehler-Code `UNKNOWN_SOURCE`, `SOURCE_DISABLED`, `NOT_ENOUGH_QTY` oder `SKU_SOURCE_CONFLICT` zurück. Jede SKU in einem Warenkorb wird in eine einzelne nominierte Quelle aufgelöst. Die Übergabe einer null oder leeren `source_code` löscht die Nominierung. <!-- ACCS-932 -->

### Ereignis für Warenkörbe abonnieren, die mit Erinnerungsregeln übereinstimmen

Ein neues `observer.reminder_matched_carts`-Ereignis wird ausgegeben, nachdem die E-Mail-Erinnerungsregeln ihre entsprechende Logik ausgeführt haben und Informationen zu den übereinstimmenden Warenkörben enthalten. Integrationen können dieses Ereignis abonnieren und die Daten an ein externes System wie eine Marketing-Plattform weiterleiten, anstatt sich auf die nativen Erinnerungs-E-Mails zu verlassen. <!-- CCSAAS-5173 -->

### Transaktions-E-Mails nach Bereich oder Vorlage unterdrücken

Eine neue Konfiguration für [E-Mail-Unterdrückung](https://experienceleague.adobe.com/de/docs/commerce-admin/config/services/email-suppression) ([!UICONTROL **Speichert**] > [!UICONTROL **Konfiguration**] > [!UICONTROL **Adobe Services**] > [!UICONTROL **E-Mail-Unterdrückung**]) ermöglicht es Admins, [!DNL Commerce] selektiv daran zu hindern, Transaktions-E-Mails zu senden. E-Mails können nach Funktionsbereich (Kundenkonto, Order Management, Rückgabe, Checkout, Marketing oder B2B) oder nach einer exakten Liste von Vorlagenkennungen unterdrückt werden.<!-- ACCS-1025 -->

### Anzeigen des Auftragsänderungsverlaufs in der Admin Console

Auf der Seite mit den Bestelldetails [!DNL Commerce Admin] wird nun die vollständige Änderungssequenz für eine Bestellung angezeigt, die die ursprüngliche Bestellung und alle durch nachfolgende Bearbeitungen erstellten untergeordneten Bestellungen enthält. Händler können in der Sequenzansicht zwischen Bestellungen navigieren, die Sichtbarkeit stornierter Bestellungen umschalten und auf alle zugehörigen Rechnungen, Lieferungen, Gutschriften und Bestellkommentare zugreifen.<!-- ACCS-968 -->

>[!NOTE]
>
>Wenden Sie sich zur Aktivierung dieser Funktion an Ihren Adobe Commerce Customer Success Manager.

### Anzeigen synchronisierter Assets in [!DNL AEM Assets]

Die [!DNL AEM Assets]-Integration enthält jetzt eine [!UICONTROL **Synchronisierungsstatus**]-Seite ([!UICONTROL **Stores**] > [!UICONTROL **AEM Assets**] > [!UICONTROL **Synchronisierungsstatus**]) mit einer Asset-orientierten Listenansicht aller synchronisierten Assets, einschließlich Filterung, sortierbarer Spalten wie letztes Synchronisierungsdatum und Fehlerdetails für fehlgeschlagene Synchronisierungen.<!-- ACAP-1246 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Große freigegebene Kataloge sind jetzt im Admin-Bereich einfacher zu verwalten, mit verbesserten Ladezeiten und geringerer Wahrscheinlichkeit von Zeitüberschreitungen. <!-- CCSAAS-4946, CCSAAS-4925, CCSAAS-1245, CCSAAS-1246 -->

* Fehlerkorrektur - Bei der Erstellung von Lieferungen für Bestellungen mit konfigurierbaren Produkten tritt jetzt kein Fehler mehr bei der Sendungserstellung auf. <!-- ACCS-1095 -->

* Es wurde ein Problem in [!DNL Commerce Admin] behoben, bei dem das linke Navigationsmenü verschwinden konnte. <!-- ACCS-1035 -->

* Die Leistung beim Zuweisen und Aufheben der Zuweisung in freigegebenen Katalogen wurde verbessert. <!-- ACCS-1324, CCSAAS-5177, CCSAAS-5190, CCSAAS-5192 -->

* Verbesserte Integrationsleistung von [!DNL AEM Assets]. <!-- ACAP-1242 -->

* Fehlerkorrektur - Beim Hinzufügen einer einfachen Produkt-SKU zu einem konfigurierbaren Produkt in der [!DNL Commerce Admin] tritt jetzt kein Fehler mehr auf. <!-- ACCS-1132 -->

* Fehlerkorrektur - Die Nachrichtenwarteschlange verarbeitet jetzt keine neuen Nachrichten mehr, wenn zu viele veraltete Datensätze gesammelt werden. <!-- ACCS-1292 -->

* Es wurde ein Problem behoben, bei dem die Erstellung eines Admin-Auftrags mit dem Fehler „SKU nicht im freigegebenen Katalog verfügbar“ fehlschlug. <!-- ACCS-1318 -->

* Es wurde ein Absturz behoben, der beim Erstellen oder Bearbeiten gebündelter Produkte auftrat. <!-- CCSAAS-5211 -->

* Es wurde ein Problem behoben, bei dem bei der Bestellplatzierung kein Inventar an der angegebenen Quelle für Artikel reserviert wurde, die eine Ladenabholung oder einen Versand aus dem Geschäft verwendeten. <!-- ACCS-1374 -->

* Veraltete benutzerdefinierte Gebühren werden jetzt aus der Antwort auf die Warenkorbabfrage gelöscht. <!-- ACCS-1400 -->

* Es wurde ein Problem in der [!DNL AEM Assets]-Integration behoben, bei dem Produkt-Asset-Rollenattribute Gebietsschemadaten beim Katalogexport verloren haben. <!-- ACCS-1401 -->

* Die beim Speichern einer Integration erhaltene Warnung, die angibt, dass [!DNL Dynamic Media] nicht aktiviert ist, wurde verbessert. <!-- ACAP-1298 -->

* Die Felder Ereignisname und Alias werden jetzt beim Abonnieren eines Ereignisses in Kleinbuchstaben überprüft. <!-- CEXT-6164 -->

* Webhook-Regex-Regelmuster werden jetzt beim Speichern eines bedingten Webhooks validiert. <!-- CEXT-6287 -->

>[!ENDSHADEBOX]

## Juni 2026 - #1

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Die folgenden Elemente wurden am 4. Juni 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Hinzufügen und Bearbeiten von benutzerdefinierten Gutscheincodes in der Admin Console

Händler können jetzt [benutzerdefinierte Gutscheincodes](https://experienceleague.adobe.com/de/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#method-3-custom-coupon-codes) direkt über [!DNL Commerce Admin] für manuelle Warenkorbpreisregeln erstellen und bearbeiten. Eine neue Schaltfläche [!UICONTROL **Benutzerdefinierten Gutschein hinzufügen**] ist im Abschnitt [!UICONTROL **Gutscheincodes verwalten**] beim Bearbeiten einer Warenkorb-Preisregel verfügbar. <!-- CCSAAS-4508 -->

### Verfolgen von Sendungen mit standardmäßigen und benutzerdefinierten Spediteuren

Die Nachverfolgung von Bestellungen ist jetzt für standardmäßige und benutzerdefinierte Versanddienstleister in den [!DNL Commerce Admin] zuverlässig, sodass Händler konsistente Tracking-Erlebnisse nach dem Kauf bereitstellen können. Zuvor konnte die Auswahl eines Providers wie UPS oder FedEx und die Anwendung einer Tracking-ID verhindern, dass der Tracking-Link angezeigt wurde. Es ist keine Händleraktion erforderlich, um dieses Verhalten wiederherzustellen. Die Unterstützung für Tracking-Links ist auch für [benutzerdefinierte Provider](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-reference) verfügbar, die mit dem [!DNL App Builder Integration Starter Kit] erstellt wurden. <!-- ACCS-891 -->

### Anzeigen von Attributeingabetypen im Raster „Produktattribute“

Eine neue Spalte vom Typ [!UICONTROL **Attribut**] ist jetzt im Raster „Produktattribute“ in ([!UICONTROL **Stores**] > _[!UICONTROL Attributes]_>[!UICONTROL **Produkt**]) sichtbar, das den Eingabetyp (z. B. Textfeld, Dropdown oder Ja/Nein) für jedes Produktattribut anzeigt, einschließlich der von Erweiterungen bereitgestellten Typen. Dies erleichtert die Identifizierung und Verwaltung von Attributen bei der Arbeit mit großen Attributsätzen. <!-- ACCS-925 -->

### Anpassen der Antwortkopfzeile für benutzerdefinierte E-Mails

Händler können jetzt die Kopfzeile [!UICONTROL **Antwort an**] konfigurieren, die vom Endpunkt [POST /rest/V1/custom-email/send](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) verwendet wird, sodass Antworten von Kunden an eine andere Adresse als den Absender weitergeleitet werden können. <!-- ACCS-1037 -->

### Zeigen Sie die Stufenpreise auf der Seite „Produktbearbeitung“ in großen freigegebenen Katalogumgebungen an.

Händler mit einer großen Anzahl freigegebener Kataloge können jetzt auf die schreibgeschützte Registerkarte [!UICONTROL **Preisstufe**] auf der Seite zur Produktbearbeitung in [!DNL Commerce Admin] zugreifen. <!-- CCSAAS-4922 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Es wurde ein Problem behoben, bei dem der REST-Endpunkt POST `V1/async/custom-email/send` einen `UnstructuredArray`-Validierungsfehler zurückgab. Der asynchrone Endpunkt funktioniert jetzt konsistent mit dem synchronen POST-Endpunkt `V1/custom-email/send`. <!-- ACCS-921 -->

* Es wurde ein Problem behoben, bei dem benutzerdefinierte serialisierbare Attribute für Entitäten wie Unternehmen unbeabsichtigt gelöscht wurden, wenn die Entität über REST aktualisiert wurde, ohne die benutzerdefinierten Attribute in die Payload einzubeziehen. Benutzerdefinierte Attribute werden jetzt beibehalten, wenn sie nicht angegeben werden. <!-- ACCS-946 -->

* Der Fehler „Verbraucher ist nicht autorisiert“ wurde behoben, der dazu führen konnte, dass Gastanmeldungen bei GraphQL nicht möglich waren, wenn die Kopfzeile `X-Adobe-Company` in der Anfrage vorhanden war. <!-- ACCS-949 -->

* Fehlerkorrektur - Das Bearbeiten oder Löschen einer Firma in der [!DNL Commerce Admin] schlägt jetzt nicht mehr mit dem Fehler „Keine derartige Entität“ fehl, nachdem dem Unternehmen über den REST-Endpunkt PUT `V1/customers/companies` ein Kunde zugewiesen wurde. <!-- ACCS-856 -->

* Es wurde ein Problem mit veralteten Auftragsrasterstatus behoben. <!-- CCSAAS-4915 -->

* Es wurde ein Problem in [!DNL Commerce Admin] behoben, bei dem Dateien, die als Beispiele und Links für herunterladbare Produkte angehängt waren, den Fehler `404` zurückgaben, wenn die Seite zur Produktbearbeitung aufgerufen wurde. <!-- CCSAAS-4394 -->

* Fehlerkorrektur - Beim Erstellen einer Sendung für eine Bestellung, die konfigurierbare Produkte enthält, tritt jetzt kein Fehler mehr wegen des „Undefined Array Key &#39;simple_sku&#39;&quot; mehr auf. <!-- CCSAAS-4877 -->

* Die GraphQL-Abfrage `guestOrderByToken` gibt jetzt eine aussagekräftigere Fehlermeldung zurück, wenn sie mit einem falsch formatierten Token statt mit einem internen Server-Fehler aufgerufen wird. <!-- CCSAAS-4921 -->

* Die Abfrage von `customer` GraphQL gibt jetzt eine informativere Fehlermeldung zurück, wenn Kundenbestellungen nicht geladen werden können. <!-- ACCS-867 -->

* Der GET-`V1/customers/{customerId}` REST-Endpunkt gibt jetzt das Konfigurationsfeld `assistance_allowed` zurück. <!-- USF-4132 -->

>[!ENDSHADEBOX]

## #1 Mai 2026

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 7. Mai 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### reCAPTCHA für programmgesteuerte OTP-Authentifizierung überspringen

Mit einer neuen Konfigurationsoption können Sie die reCAPTCHA-Validierung für die [`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token) GraphQL-Mutation überspringen. Dies ermöglicht B2B-Punchout-Workflows. Der einmalige Passwortaustausch (One-Time Password, OTP) wird programmgesteuert ohne Formulareingabe initiiert, wodurch eine reCAPTCHA-Validierung nicht erforderlich ist. Diese Funktion baut auf der Funktion [einmalige Code-Anmeldung](https://experienceleague.adobe.com/de/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer){target="_blank"} auf, die mit der Version vom März 2026 eingeführt wurde. Die `exchangeOtpForCustomerToken`-Mutation erfordert standardmäßig weiterhin reCAPTCHA, wenn reCAPTCHA für die Kundenanmeldung aktiviert ist. Wenden Sie sich an Ihren Adobe Commerce Customer Success Manager, um diese Option zu aktivieren. <!-- ACCS-850 -->

### Teilweise fakturierte Bestellungen bearbeiten

Die Schaltfläche [!UICONTROL **Bearbeiten**] ist jetzt auf dem Bildschirm [!UICONTROL **Bestellansicht**] für teilweise fakturierte Bestellungen verfügbar, sodass Händler mehr Flexibilität haben, noch laufende Bestellungen zu ändern. Zuvor konnten Bestellungen mit Rechnungen nicht bearbeitet werden, auch wenn nicht fakturierte Artikel übrig blieben. Solange ein beliebiger Artikel in der Bestellung noch fakturiert werden kann, kann die Bestellung bearbeitet werden. Händler mit benutzerdefinierten Integrationen, die sich auf die vorherige Bearbeitungsbeschränkung stützen, sollten ihre Workflows überprüfen. <!-- ACCS-849 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Es wurde ein Problem behoben, bei dem das `stock_item`-Erweiterungsattribut im `GET /V1/products` REST-API-Listenendpunkt nicht zurückgegeben wurde. Die Antwort stimmt jetzt mit dem dokumentierten API-Vertrag überein. <!-- ACCS-819 -->

* Es wurde ein Problem behoben, bei dem Links zum Zurücksetzen des Kennworts in E-Mails einen 404-Fehler zurückgaben. <!-- ACCS-797 -->

* Verbesserte Abfrageleistung für den Auftragsverlauf für Unternehmen, die Datumsbereichsfilter verwenden. <!-- ACCS-859 -->

* Es wurde ein Problem behoben, bei dem Benutzer von B2B-Unternehmen Peer-Bestellungen von sehen konnten, bevor ein Benutzer dem Unternehmen beitrat. <!-- ACCS-859 -->

* Es wurden Checkout-Timeout-Probleme behoben, die sich beim Laden von Anführungszeichen mit aktiviertem `trigger_recollect` auf die REST-API-Leistung auswirken konnten. <!-- CCSAAS-4904 -->

* Es wurden Seitenladeprobleme behoben, die nach dem Senden einer Bestellung in der [!DNL Commerce Admin] auftreten konnten. <!-- CCSAAS-4413 -->

* Es wurde ein Problem behoben, bei dem Bestellungen mit demselben Zeitstempel veraltete Bestellstatusinformationen im Auftragsraster anzeigen konnten. <!-- CCSAAS-4890 -->

>[!ENDSHADEBOX]

## April 2026 - #3

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 27. April 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Der Endpunkt `GET /V1/order-statuses` REST-API zum Abrufen aller konfigurierten Bestellstatus mit ihren Statuszuweisungen wurde hinzugefügt. <!-- CEXT-6100 -->

* Es wurde ein Problem behoben, das dazu führte, dass `custom_attributes` für Entitäten wie Bestellung, Warenkorb, Rechnung, Gutschrift und Firma nicht im REST-Schema angezeigt wurden. <!-- CCSAAS-4818 -->

* Doppelte Nachrichtenverarbeitungsfehler (`MessageLockException`) im asynchronen Bulk-API-Verbraucher wurden behoben. <!-- CCSAAS-4805 -->

* Die Anzahl der Produktattribute wird jetzt im Produktraster [!DNL Commerce Admin] als Von-/Bis-Bereich-Filter gerendert, wenn das Attribut für Filteroptionen aktiviert ist. <!-- ACCS-761 -->

* Es wurde ein Problem behoben, bei dem in E-Mails zu Warenkorbabbruch keine Produktbilder angezeigt wurden, wenn [!DNL AEM Assets] verwendet wurde. <!-- ACCS-798 -->

* Fehlerkorrektur - Beim Hinzufügen von Dateien, Beispielen oder Links zu herunterladbaren Produkten tritt jetzt der Fehler „Max. Upload-Größe“ nicht mehr auf. <!-- ACCS-813 -->

* Fehlerkorrektur - Beim Speichern eines Produkts, das mehreren freigegebenen Katalogen zugewiesen ist, tritt jetzt kein Fehler mehr auf. <!-- ACCS-788 -->

* Es wurde ein Problem behoben, bei dem die Abfrage zum Auftragsverlauf langsam sein und zu Fehlern wegen unzureichendem Arbeitsspeicher in der Datenbank für Unternehmen mit vielen Bestellungen führen konnte. <!-- ACCS-808 -->

* Fehlerkorrektur - Die Validierung der Importdatei kann jetzt fehlschlagen. <!-- CCSAAS-4364 -->

* Die Konfiguration **[!UICONTROL Recently Viewed/Compared Products]** wurde aus dem Abschnitt **[!UICONTROL Catalog]** in **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;entfernt, da sie in der Admin [!DNL Adobe Commerce as a Cloud Service] nicht unterstützt wird. <!-- ACCS-793 -->

>[!ENDSHADEBOX]

## April 2026 - #2

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Die folgenden Elemente wurden am 16. April 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Implementieren benutzerdefinierter Angebotsumfänge mit Webhooks

Der `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.execute` [Webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) ist jetzt in [!DNL Adobe Commerce as a Cloud Service] verfügbar. Verwenden Sie sie, um Änderungen an benutzerdefinierten Anführungssummen durch prozessexterne Erweiterbarkeit zu implementieren. <!-- CEXT-5896 -->

### Wiederverwendbare E-Mail-Erinnerungsregeln (experimentell)

>[!IMPORTANT]
>
>Diese Funktion ist experimentell und muss aktiviert werden, indem Sie sich an Ihren Adobe Commerce Customer Success Manager wenden oder ein Support-Ticket erstellen.

[E-Mail-Erinnerungsregeln](https://experienceleague.adobe.com/de/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules#rule-repeatability) unterstützen jetzt eine optionale Wiederverwendbarkeitseinstellung für Regeln, mit der dieselbe Regel erneut auf einen Kunden angewendet werden kann, nachdem die ursprüngliche Trigger-Bedingung nicht mehr gilt.

Wenn beispielsweise ein Kunde einen Warenkorb verlässt, den Kauf abschließt und später einen neuen Warenkorb aufgibt, kann die Regel erneut in Trigger treten. Ohne diese Einstellung wird ein Kunde, der den ursprünglichen Trigger löscht, dauerhaft von zukünftigen Übereinstimmungen derselben Regel ausgeschlossen.

### Auswertung „Zahlungsdienste-Transaktionen“ anzeigen

Wenn Sie [[!DNL Payment Services]](https://experienceleague.adobe.com/de/docs/commerce/payment-services/get-started/production) aktiviert haben, ist die [Dashboard-Benutzeroberfläche](../payment-services/payments-home.md) jetzt in [!DNL Commerce Admin] verfügbar, sodass Sie zum Anzeigen und Verwalten von Zahlungstransaktionen auf den [Transaktionsbericht](../payment-services/reporting.md#transactions-report-view) zugreifen können. <!-- PAY-6510 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Fehlerkorrektur - Auf der Seite „Freigegebene Kataloge - Firmen zuweisen“ tritt jetzt kein 500-Fehler mehr auf, wenn große freigegebene Kataloge mit der Admin-Benutzeroberfläche von SDK verwendet werden. <!-- CCSAAS-4783 -->

* Es wurde ein Problem behoben, bei dem Firmenkunden keine eigenen Bestellungen sehen konnten, wenn diese Bestellungen aufgegeben wurden, bevor der Kunde dem Unternehmen zugewiesen wurde. <!-- ACCS-746 -->

>[!ENDSHADEBOX]

## April 2026

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 1. April 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Hinzufügen von Dateien zu Produkten

[!DNL Adobe Commerce as a Cloud Service] unterstützt jetzt das [Hinzufügen von Dateien zu Produkten](./product-files.md) mithilfe von Dateityp-Produktattributen. Sie können Dateien manuell auf der Seite zur Produktbearbeitung, programmgesteuert über die REST-API oder stapelweise hochladen, indem Sie externe URLs in CSV bereitstellen. <!-- ACCS-535, ACCS-565 -->

### Überprüfen Sie den Preis und den Status des Warnhinweis-Abonnements über GraphQL.

Mit den neuen GraphQL-Abfragen [`isSubscribedProductAlertStock`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-stock){target="_blank"} und [`isSubscribedProductAlertPrice`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-price){target="_blank"} können Storefronts ermitteln, ob ein Käufer bereits Lager- oder Preiswarnhinweise für ein Produkt abonniert hat. <!-- ACCS-334 -->

### Erstellen numerischer Produktattribute zur Unterstützung negativer Werte

Ein neuer `numeric` [Eingabetyp für Produktattribute](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/product-attributes/attributes-input-types) ermöglicht Händlern das Erstellen von Dezimalattributen, die negative Werte unterstützen. <!-- ACCS-600 -->

### Abfrage einer reCAPTCHA-Konfiguration für mehrere Formulare in einer GraphQL-Anfrage

Die Abfrage [`recaptchaFormConfigs`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/recaptcha-form-configs) kann Konfigurationsdetails für mehrere Formulartypen in einer einzigen Anfrage zurückgeben. <!-- ACCS-628 -->

### Alle Firmenbestellungen mit neuer B2B-Berechtigung anzeigen

Eine neue `view_all_company_orders` [Unternehmensrolle](https://developer.adobe.com/commerce/webapi/rest/b2b/roles) ermöglicht es B2B-Unternehmenskunden, alle Bestellungen innerhalb ihrer Firma anzuzeigen, einschließlich historischer Bestellungen, die von Admin-Benutzern erstellt wurden. <!-- ACCS-675 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Sie können jetzt die Ergebnisse der Auftrags- und Unternehmens-REST-API mit entsprechenden benutzerdefinierten Attributen filtern, um Szenarien wie Suchvorgänge für unternehmensweite Aufträge zu unterstützen. <!-- ACCS-633 -->

* Es wurde ein Fehler behoben, der in der Browser-Entwicklerkonsole angezeigt werden konnte. <!-- CCSAAS-4650 -->

* Fehlerkorrektur - Beim Stornieren einer Gastbestellung mit Bestellkommentaren tritt jetzt kein Fehler mehr auf. <!-- ACCS-674 -->

* Fehlerkorrektur - Jetzt tritt kein Fehler mehr auf, wenn ein gruppiertes Produkt mit vielen zugehörigen Artikeln zu einer Anforderungsliste hinzugefügt wird. <!-- ACCS-627 -->

>[!ENDSHADEBOX]

## März 2026 - #2

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 24. März 2026 in Produktionsumgebungen veröffentlicht.

>[!BEGINSHADEBOX]

### Melden Sie sich als Kunde mit einmaligen Codes an

Admins können jetzt [Einmalcodes](https://experienceleague.adobe.com/de/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer) für den Kundidentitätswechsel über die [!DNL Commerce Admin]- und REST-API generieren. Der einmalige Code kann über die `generateCustomerToken`- oder `exchangeOtpForCustomerToken`-GraphQL-Mutationen in ein Kunden-Zugriffs-Token umgetauscht werden, sodass für verkäuferunterstützte Einkaufsszenarien passwortlose Abläufe „Als Kunde anmelden“ ermöglicht werden. <!-- ACCS-404 -->

Anleitungen zur Implementierung dieser Funktion mithilfe von APIs finden Sie in der Dokumentation zur [REST-API](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/login-as-customer/) und [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token).

### Verwalten von Geschenkkartenkonten über die REST-API

[Geschenkkartenkonten](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/gift-card-accounts/) können jetzt über die REST-API erstellt, aktualisiert, gelöscht und abgefragt werden. Darüber hinaus ist die Unterstützung für den JSON-Massenimport über den Endpunkt `/V1/import/json` verfügbar, sodass bei Drittanbieterintegrationen Geschenkkarten programmgesteuert synchronisiert werden können. <!-- ACCS-476 -->

### Trigger-Transaktions-E-Mails über die REST-API

Ein neuer REST-API-Endpunkt (`POST /V1/custom-email/send`) ermöglicht es Ihnen, bei Bedarf [Trigger-Transaktions-E-Mails](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) zu senden, indem Sie eine E-Mail-Vorlagen-ID, eine Empfänger-E-Mail und Vorlagenvariablen angeben. Die API unterstützt verschachtelte Arrays als Vorlagenvariablen für komplexe E-Mail-Inhalte. <!-- ACCS-325, ACCS-481 -->

### Abonnieren Sie den Webhook „Out-of-Process Shipping Get-Rates“

Der Webhook `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` ist jetzt in der Liste „Admin Webhooks“ in [!DNL Adobe Commerce as a Cloud Service] verfügbar. Verwenden Sie sie, um [benutzerdefinierte Versandmethoden](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#shipping-methods) zu implementieren. <!-- ACCS-478 -->

### Hochladen von PDFs und anderen Dateien über Produktattribute

Ein neuer „Datei“-[Attributeingabetyp](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/product-attributes/attributes-input-types) ermöglicht das Erstellen von Attributsätzen, in die Sie Dateien wie PDFs in einzelne Produkte hochladen können. Sie können die zulässigen Dateierweiterungen und die maximale Dateigröße konfigurieren, indem Sie zu [!UICONTROL **Stores**] > [!UICONTROL **Konfiguration**] > [!UICONTROL _Katalog_] > [!UICONTROL **Produktdateiattribute**] navigieren. <!-- ACCS-535, ACCS-565 -->

### Benutzerdefinierte Unternehmensattribute konfigurieren

Administratoren können jetzt benutzerdefinierte Attribute für Unternehmen auf der Seite „Unternehmen bearbeiten“ in der [!DNL Commerce Admin] verwalten. Benutzerdefinierte Attribute können über die Admin-Benutzeroberfläche für [!DNL Adobe Commerce as a Cloud Service] konfiguriert, gespeichert und validiert werden.

Um die benutzerdefinierten Attribute eines Unternehmens zu konfigurieren, navigieren Sie zu [!UICONTROL **Kunden**] > [!UICONTROL **Firmen**] und wählen Sie ein Unternehmen aus, um die Bearbeitungsseite zu öffnen. Wählen Sie dann die Registerkarte [!UICONTROL **Benutzerdefinierte Attribute**], um neue Attribute hinzuzufügen.
<!-- ACCS-294 -->

### Abonnieren von Preis- und Aktienwarnhinweisen über GraphQL

EDS-Storefronts funktionieren jetzt mit [Preis- und Stock-Warnhinweisen](https://experienceleague.adobe.com/de/docs/commerce-admin/inventory/configuration/product-alerts/alert-setup). <!-- ACCS-334 -->

Darüber hinaus gibt es mehrere neue GraphQL-Mutationen, um Preis- und Aktienwarnungen zu abonnieren oder zu kündigen:

+++Neue GraphQL-Mutationen

```graphql
mutation {
  subscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStockAll {
    success
    message
  }
}
```

```graphql
mutation {
  subscribeProductAlertPrice(input: { sku: "ADB112" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPrice(input: { sku: "ADB115" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPriceAll {
    success
    message
  }
}
```

+++

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Die Unternehmensrolle [!UICONTROL Sales] > [!UICONTROL View Orders] funktioniert jetzt erwartungsgemäß. <!-- ACCS-604 -->

* Das Kundenerweiterungsattribut `last_login_at` ist jetzt über die REST-API verfügbar, sodass Integrationen das neueste Anmeldedatum für jeden Kunden abrufen können. <!-- ACCS-555 -->

* Es wurde ein Problem mit den Vorschlägen für [!DNL AEM Assets] Integrationsformulare behoben. <!-- ACCS-209 -->

* Es wurde ein Problem behoben, bei dem Massenzuweisungen von Unternehmen und Aufhebungen von Zuweisungen im freigegebenen Katalograster einen Fehler verursachen konnten. <!-- CCSAAS-4614 -->

* Es wurde ein Problem behoben, bei dem benutzerdefinierte Warenkorbpreise überschrieben wurden, wenn dasselbe Produkt erneut mit einer anderen Menge oder einem anderen benutzerdefinierten Preis zum Warenkorb hinzugefügt wurde. <!-- ACCS-529 -->

* Die UIDs der Anforderungslistenelemente stimmen jetzt mit den UIDs der Warenkorb- und Wunschlistenelemente überein. <!-- ACCS-349 -->

* Fehlerkorrektur - Bei der Produktbearbeitung tritt jetzt kein Timeout mehr auf, wenn große freigegebene Kataloge verwendet werden. <!-- CCSAAS-4657 -->

* Die Endpunkte GET `/V1/directory/countries` und GET `/V1/directory/countries/:countryId` REST API für Admin-Integrationen wurden erneut aktiviert, sodass Clients gültige Länder- und Regionsdaten nachschlagen können. <!-- ACCS-518 -->

* Fehlerkorrektur - In der REST-API tritt jetzt kein Timeout mehr auf, wenn ein Benutzer über einen großen freigegebenen Katalog verfügt. <!-- ACCS-4657 -->

* Es wurde ein Problem behoben, bei dem blockierte B2B-Unternehmen weiterhin Produkte zum Warenkorb hinzufügen konnten. <!-- ACCS-552 -->

* Wenn Sie über eine große Datenmenge in den Kunden- oder Firmenrastern verfügen, sind die Exportschaltflächen nicht mehr verfügbar, um Fehler zu vermeiden. <!-- ACCS-320 -->

* Es wurde ein Problem behoben, bei dem angehängte Dateigrößen nicht korrekt angezeigt wurden. <!-- ACCS-566 -->

* Es wurde ein Problem beim Erstellen und Löschen von „Datei“-Attributtypen in [!DNL Commerce Admin] behoben. <!-- ACCS-605, ACCS-606 -->

>[!ENDSHADEBOX]


## März 2026 - #1

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 9. März 2026 in Produktionsumgebungen von [!DNL Adobe Commerce as a Cloud Service] veröffentlicht.

>[!BEGINSHADEBOX]

### App Builder AI-Kodierungstools und -Tutorials

Sie können jetzt die Entwickler-Tools für die [KI-Codierung](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/){target="_blank"} verwenden, um neue [!DNL App Builder] Anwendungen zu erstellen und bestehende [!DNL Adobe Commerce] PHP-Erweiterungen in [!DNL App Builder] Anwendungen zu konvertieren. Die folgenden Tutorials zeigen, wie Sie die Tools verwenden:

* [Voraussetzungen für das Tutorial](./tutorials/tutorial-prerequisites.md)
* [Tutorial zur Bewertungserweiterung](./tutorials/ratings-extension.md)
* [Tutorial zur Erweiterung der Versandmethode](./tutorials/shipping-method-extension.md)

### Zugriff auf die App Builder-App-Verwaltung über den Administrator

[!DNL Commerce Admin] enthält jetzt ein Menüelement, das mit [App Management](https://developer.adobe.com/commerce/extensibility/app-management/){target="_blank"} verknüpft ist, einer einheitlichen Shell für die Verwaltung von [!DNL App Builder] Apps, die mit der Commerce-Instanz verknüpft sind. Dieser Zusatz basiert auf dem neuesten SDK-Update der Admin-Benutzeroberfläche. <!-- CEXT-5755 -->

### Änderung des Erstellungslimits der Anforderungsentität

Die Anzahl der Websites, Stores und Store-Ansichten war zuvor auf 50 begrenzt. Sie können jetzt eine [Support-Anfrage](https://experienceleague.adobe.com/home?lang=de&support-tab=home#support) senden, um diese Limits bei Bedarf zu ändern. <!-- ACCS-398 -->

### Anpassen von Storefront-Authentifizierungsnachrichten mit strukturierten Fehler-Codes

Die [`generateCustomerToken` GraphQL-Mutation](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token){target="_blank"} gibt jetzt typisierte Fehler-Codes zusammen mit Fehlermeldungen zurück, sodass Storefronts bestimmte Benutzeroberflächenmeldungen pro Fehlerursache anzeigen können. Verfügbare Fehlercodes sind: `CUSTOMER_MISSING_EMAIL`, `CUSTOMER_MISSING_PASSWORD`, `CUSTOMER_SIGN_IN_INCORRECT_OR_LOCKED`, `CUSTOMER_ACCOUNT_NOT_CONFIRMED` und `CUSTOMER_GENERIC_ERROR`. <!-- ACCS-301 -->

### Senden automatischer E-Mail-Erinnerungen für Inaktivität bei Warenkorb und Wunschliste

Das [E-Mail-Erinnerungsmodul](https://experienceleague.adobe.com/de/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules) (`Magento_Reminder`) ist jetzt in [!DNL Adobe Commerce as a Cloud Service] aktiv. Sie ermöglicht Händlern die Erstellung automatisierter Erinnerungsregeln, mit denen Trigger-E-Mails an Kunden auf der Grundlage von Inaktivität bezüglich Warenkorb und Wunschliste gesendet werden. <!-- CCSAAS-4597 -->

### Webhook zum Abonnieren von Ereignissen zum Löschen von Kategorien

Der Webhook `observer.catalog_category_delete_before` ist jetzt in [!DNL Adobe Commerce as a Cloud Service] verfügbar. Verwenden Sie sie, um Logik auszuführen, bevor eine Kategorie gelöscht wird. <!-- CEXT-5862 -->

### Verfolgen von Gastbestellungen mit einer registrierten E-Mail

Eine neue optionale Konfiguration auf Store-Ebene ermöglicht Kunden die [Verfolgung von Gastbestellungen](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-guest#allow-guest-order-access-for-registered-emails), die sie getätigt haben. Dies gilt, wenn die Bestellung über eine E-Mail-Adresse aufgegeben wurde, die mit einem registrierten Kundenkonto übereinstimmt. <!-- ACCS-289 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Es wurde ein Problem behoben, bei dem einige Organisations-Admins fälschlicherweise ohne Berechtigung für Einzelmandanten auf Mandanteninstanzen zugreifen konnten. <!-- ACCS-335 -->

* Es wurde ein Problem behoben, durch das ein Benutzer bei Änderungen an einem freigegebenen Katalog von [!DNL Commerce Admin] abgemeldet werden konnte. <!-- ACCS-318 -->

* Es wurde ein Problem behoben, das dazu führte, dass einige Webhooks-Felder in der Benutzeroberfläche [!DNL Commerce Admin] falsch angezeigt wurden. <!-- CEXT-5874 -->

>[!ENDSHADEBOX]

## Februar 2026 - #2

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 24. Februar 2026 in Produktionsumgebungen von [!DNL Adobe Commerce as a Cloud Service] veröffentlicht.

>[!BEGINSHADEBOX]

### Kontextfelder mit Commerce-Ereignissen senden

[!DNL Adobe Commerce as a Cloud Service] unterstützt jetzt [Kontextfelder](https://developer.adobe.com/commerce/extensibility/events/context-fields) in Ereignis-Payloads, sodass Sie Daten einbeziehen können, die standardmäßig nicht Teil des Ereignisses sind. <!-- CEXT-5713 -->

### Speichern von Angebotselementen mit einem neuen Webhook abonnieren

Der Webhook `observer.sales_quote_item_save_before` ist jetzt in [!DNL Adobe Commerce as a Cloud Service] verfügbar. Verwenden Sie sie, um Logik auszuführen, bevor ein Angebotselement gespeichert wird. <!-- ACCS-346 -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Es wurde ein Fehler behoben, der zu Anzeigeproblemen in der Produktliste [!DNL Commerce Admin] führen konnte. Die Produktliste begrenzt jetzt die Anzahl der angezeigten freigegebenen Kataloge, um die Leistung zu verbessern. <!-- CCSAAS-1242 -->

* Es wurde ein GraphQL-Fehler behoben, der das Hinzufügen anpassbarer Geschenkkarten zum Warenkorb verhindern konnte. <!-- ACCS-313 -->

>[!ENDSHADEBOX]

## Februar 2026 - #1

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 10. Februar 2026 in Produktionsumgebungen von [!DNL Adobe Commerce as a Cloud Service] veröffentlicht.

>[!BEGINSHADEBOX]

### Versandmethoden anpassen und Admin-Berichte anzeigen

Die folgenden Verbesserungen wurden an [!DNL Commerce Admin] vorgenommen:

* Verbesserte prozessexterne [Webhook-Payloads für den Versand](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#payload), um benutzerdefinierte Attribute für Versandadressen einzuschließen. Durch diese Änderung können Händler benutzerdefinierte Versandmethoden implementieren. <!-- ACCS-235 -->

* Zugriff auf Admin-Berichte hinzugefügt, einschließlich Berichte für [Kunden](https://experienceleague.adobe.com/de/docs/commerce-admin/start/reporting/customer-reports), [Marketing](https://experienceleague.adobe.com/de/docs/commerce-admin/start/reporting/marketing-reports), [Produkte](https://experienceleague.adobe.com/de/docs/commerce-admin/start/reporting/product-reports) und [Verkäufe](https://experienceleague.adobe.com/de/docs/commerce-admin/start/reporting/sales-reports). <!-- CCSAAS-3085 -->

>[!NOTE]
>
>Berichte, die in [!DNL Adobe Commerce as a Cloud Service] nicht verfügbar sind, werden nur als PaaS gekennzeichnet ([!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."}).

### Benutzerdefinierte Rechnungsbeträge über die REST-API erfassen

Die Rechnung-API unterstützt jetzt [benutzerdefinierte Erfassungsbeträge](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/order-management/invoices#custom-capture-amounts) unter Verwendung von Erweiterungsattributen. <!-- ACCS-186, ACCS-197, ACCS-143 -->

>[!NOTE]
>
>Aufgrund rechtlicher Einschränkungen ist der benutzerdefinierte Erfassungsbetrag nur in der Region Nordamerika (NA) und anderen Regionen verfügbar, in denen eine Übererfassung von Zahlungen zulässig ist.

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Der Filter Couponraster wurde korrigiert, sodass alle benutzerdefinierten Coupons angezeigt werden, die über die API oder durch Importieren erstellt wurden. <!-- CCSAAS-4509 -->

* Es wurde ein Problem in [!DNL Storefront Compatibility B2B Package] behoben, bei dem die `setNegotiableQuoteShippingAddress`-Mutation die manuell eingegebenen Adressen nicht im Adressbuch des Kunden speicherte, selbst wenn `save_in_address_book` auf `true` gesetzt war. <!-- LYNX-1031 -->

<!-- The above change will also be covered by the B2B changelog published on February 13, 2026. -->

* Es wurde ein Problem behoben, bei dem Produktbilder in [!DNL Edge Delivery Services] aufgrund beschädigter `no_selection`-Werte in benutzerdefinierten Attributen im Zusammenhang mit Asset-Rollen nicht richtig angezeigt wurden. <!-- ACAP-1206 -->

* Es wurde ein Problem behoben, das den Zugriff von zusammengeführten Benutzerkonten mit null Vornamen- oder Nachnamenwerten auf den Commerce-Admin verhinderte. <!-- ACCS-200 -->

* Die Konfiguration des Asset-Wählers wurde vereinfacht, indem automatisch regionsspezifische IMS-Client-IDs bereitgestellt wurden. Händler müssen keine Support-Tickets mehr senden, um den Asset-Selektor für die Zuordnung von Produktkategoriebildern zu Assets zu konfigurieren. Das System verwendet jetzt automatisch dedizierte IMS-Client-IDs, die auf der Commerce-Region basieren. <!-- ACCS-175 -->

* Verschiedene Leistungs- und Optimierungsverbesserungen. <!-- CCSAAS-4485, CCSAAS-4497, ACCS-196 -->

>[!ENDSHADEBOX]

## Januar 2026

[!BADGE Produktion]{type=Neutral tooltip="Die aufgelisteten Elemente sind derzeit in Produktionsumgebungen verfügbar."}

Die folgenden Elemente wurden am 20. Januar 2026 in Produktionsumgebungen von [!DNL Adobe Commerce as a Cloud Service] veröffentlicht.

>[!BEGINSHADEBOX]

### B2B-Drop-ins

An den B2B-Drop-in-Komponenten wurden die folgenden Änderungen vorgenommen:

* [!DNL Commerce Storefront on Edge Delivery Services] enthält jetzt [B2B-Dropdown-Komponenten](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). Die folgenden B2B-Drop-ins sind jetzt verfügbar:

  * **[Unternehmensverwaltung](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-management/)** - Ermöglicht die Verwaltung von Unternehmensprofilen und rollenbasierte Berechtigungen für Adobe Commerce-Storefronts.
  * **[Unternehmens-Umschalter](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-switcher/)** - Bietet eine UI-Komponente, mit der Benutzende zwischen mehreren Unternehmen wechseln können, denen sie zugeordnet sind.
  * **[Bestellungen](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/purchase-order/)** - Verwaltet Bestellungen-Workflows, Genehmigungsregeln und den Bestellverlauf für B2B-Transaktionen.
  * **[Angebotsverwaltung](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/quote-management/)** - Ermöglicht verhandelbare Angebote für B2B-Kunden mit Angebotsanfrage-, Verhandlungs- und Genehmigungs-Workflows.
  * **[Anforderungslisten](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/requisition-list/)** - Bietet Tools zum Erstellen und Verwalten von Anforderungslisten für Wiederholungskäufe und Massenbestellungen.

* Das Kompatibilitätspaket für die B2B-Storefront wurde veröffentlicht. Dieses Paket erweitert das Schema [!DNL Adobe Commerce] B2B GraphQL , um die Entwicklung auf B2B-Systemen zu verbessern.

<!-- 
* [!DNL Commerce Storefront on Edge Delivery Services] now includes [B2B drop-in components](http://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). For a complete list of available B2B drop-in blocks, refer to the [storefront documentation](http://experienceleague.adobe.com/en/tools/commerce-storefront/merchants/b2b-commerce-blocks/).

* Released the [B2B Storefront Compatibility Package](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/storefront-compatibility-b2b/). This package enhances the [!DNL Adobe Commerce] B2B GraphQL schema to help improve development on B2B systems. 
-->

### Klickbare Links zu externen Versandtrackern

Wandeln Sie die in den Kunden-E-Mails enthaltenen Sendungsverfolgungsnummern vom Klartext in anklickbare Links um, indem Sie [benutzerdefinierte Tracking-URLs aktivieren](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/delivery/shipping-settings#shipment-tracking-urls). Diese Funktion wird für USPS, UPS, FedEx und DHL unterstützt. <!-- See PR #716 in commerce-admin -->

### Google reCAPTCHA Enterprise-Support

[!DNL Adobe Commerce as a Cloud Service] Storefronts unterstützen jetzt [reCAPTCHA Enterprise](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/security/captcha/security-google-recaptcha-enterprise). Diese Funktion bietet erweiterten Bot-Schutz durch die Verwendung von adaptiver Risikoanalyse und maschinellem Lernen, um menschliche Benutzer genau von automatisierten Bots zu unterscheiden. Es erhöht die Website-Sicherheit, verhindert betrügerische Aktivitäten und reduziert Spam und Missbrauch, um ein vertrauenswürdiges Einkaufserlebnis zu erhalten. <!-- CCSAAS-4242 -->

### Instanzspezifischer Admin-Zugriff

Sie können jetzt [Benutzenden Zugriff](./user-management.md#add-users) zu einzelnen [!DNL Adobe Commerce as a Cloud Service] Instanzen in der Admin Console zuweisen. <!-- CCSAAS-4337 -->
<!-- See PR #332 -->

### Beobachtbarkeit

Durch die Verwendung von [!DNL App Builder] können Sie mit der jetzt automatisch verfügbaren [OpenTelemetry-Beobachtbarkeit](https://developer.adobe.com/commerce/extensibility/observability/) einen tieferen Einblick in Ihre [!DNL Adobe Commerce as a Cloud Service]-Instanz erhalten. OpenTelemetry bietet Metriken, Protokolle und Traces, mit denen Sie die Leistung überwachen, Probleme schneller beheben und Ihre Storefront optimieren können. Diese Funktion ermöglicht proaktive Einblicke in den Systemzustand und verbessert die Zuverlässigkeit für Ihre Kunden.

>[!NOTE]
>
>Die OpenTelemetry-Beobachtbarkeit erfordert die Verwendung von [!DNL App Builder] oder anderen OOPE-Angeboten (Out-of-Process-Erweiterbarkeit).

### Preisstufe für Katalogpreisregeln

Sie können jetzt Preisnachlässe auf Stufenebene mit Rabatten auf Katalogregeln kombinieren, indem Sie [Katalogpreisregeln](https://experienceleague.adobe.com/de/docs/commerce-admin/catalog/products/pricing/product-price-tier#enable-tier-pricing-for-catalog-price-rules) verwenden. Diese Verbesserung ermöglicht es Ihnen, dynamischere und wettbewerbsfähigere Preisstrategien zu entwickeln, die Masseneinkäufe belohnen und gleichzeitig Aktionsrabatte anwenden. Das Ergebnis ist eine größere Flexibilität, um Kunden zu gewinnen, den Bestellwert zu erhöhen und Konversionen zu steigern.<!-- See PR #708 in commerce-admin -->

### Verbesserungen und Fehlerbehebungen

Die folgenden ausgewählten Verbesserungen, Optimierungen und Fehlerbehebungen sind in dieser Version enthalten:

* Fehlerkorrektur - Beim Hochladen einer Datei auf S3 tritt jetzt kein Fehler mehr auf. <!-- CCSAAS-4189 -->

* Es wurde ein `User is not entitled to access this instance`-Fehler behoben, der beim Anmelden bei Commerce Admin oder beim Zugriff auf die REST-API auftreten konnte. <!-- CCSAAS-4324 -->

* Fehlerkorrektur - Bei der Vorschau eines Newsletters aus dem Newsletter-Vorlagenraster oder beim Einreihen in die Warteschlange tritt jetzt kein Fehler mehr auf. <!-- CCSAAS-4398 -->

* Fehlerkorrektur - Beim Klicken auf die Schaltfläche [!UICONTROL **Daten neu laden**] im Admin-Dashboard tritt jetzt kein Fehler mehr auf `404`. <!-- CCSAAS-4468 -->

* Es wurde ein Problem behoben, bei dem benutzerdefinierte Produktattribute nicht über die REST-API aktualisiert wurden, wenn [!DNL AEM Assets integration] aktiviert war und das Produkt Bilder hatte. <!-- ACAP-1178 -->

* Verschiedene Leistungs- und Optimierungsverbesserungen.
<!-- CCSAAS-4255 -->
<!-- CCSAAS-4233 -->
<!-- CCSAAS-4220 -->
<!-- CCSAAS-4252 -->
<!-- CCSAAS-4330 -->
<!-- CCSAAS-3669 -->
<!-- CCSAAS-4462 -->

>[!ENDSHADEBOX]

## November 2025

>[!BEGINSHADEBOX]

### Verbesserungen

* [Benutzerverwaltung](./user-management.md) — hat die Rolle **Produktadministrator** in der Admin Console geändert, um den Benutzerzugriff automatisch auf den Commerce-Administrator zu aktualisieren. <!-- CCSAAS-3012 -->

* Es wurde die Möglichkeit hinzugefügt, verhandelbare Angebotsanhänge sowie Dateien und Bilder, die mit Kunden und Kundenadressen verknüpft sind, mithilfe von vordefinierten URLs in [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/) und [REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads/) in Amazon S3 hochzuladen und abzurufen. Mit REST können Sie auch Kategoriebilder hochladen. <!-- CCSAAS-3250 -->

* Die Endpunkte `POST /V1/customers` und `PUT /V1/customers/{customerId}` wurden zur [REST-API](https://developer.adobe.com/commerce/webapi/rest/reference/) hinzugefügt, um Kunden zu erstellen und zu aktualisieren. Diese Endpunkte erfordern eine IMS-Autorisierung. <!-- CCSAAS-3112 -->

* Die [`exchangeOtpForCustomerToken`-Mutation](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token) wurde hinzugefügt, die die E-Mail-Adresse eines Käufers und ein einmaliges Kennwort (One-Time Password, OTP) erfordert und im Austausch ein Kunden-Token erhält. Diese Mutation wird normalerweise in Szenarien verwendet, in denen sich ein Kunde mithilfe eines OTP authentifizieren muss, der an seine E-Mail oder sein Telefon gesendet wird.

* Wenn eine im Konfigurationsbildschirm [!UICONTROL **E-Mail-Adressen speichern**] im Administrator definierte Adresse einen Wert enthält, der auf `example.com` endet, sendet Commerce keine E-Mails an diese Adresse. Stattdessen protokolliert das System, dass die E-Mail nicht gesendet wurde.  <!-- CCSAAS-3533 -->

#### Benutzerdefinierte Bestellattribute

* Admin-Benutzer können jetzt [benutzerdefinierte Bestellattribute](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/order-management/orders/order-processing#custom-order-attributes) direkt in den Bildschirmen „Bestellansicht“, „Bearbeiten“ und „Erstellen“ im Admin-Bedienfeld anzeigen und bearbeiten. Diese Verbesserung verbessert die Verwaltung von benutzerdefinierten Bestelldaten, die über GraphQL erstellt wurden. <!-- CEXT-5044 -->

>[!ENDSHADEBOX]
