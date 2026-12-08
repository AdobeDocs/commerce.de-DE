---
title: Zahlungsoptionen
description: Legen Sie die Zahlungsoptionen fest, um die für Ihre Store-Kunden verfügbaren Methoden anzupassen.
role: Admin, User
level: Intermediate
exl-id: 95e648e6-6cb8-4226-b5ea-e1857212f20a
feature: Payments, Checkout, Configuration, Paas, Saas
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
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '2455'
ht-degree: 0%
---
# Zahlungsoptionen

Mit [!DNL Adobe Commerce] und [!DNL Magento Open Source] [!DNL Payment Services] stehen Ihnen mehrere Zahlungsoptionen zur Verfügung.

Sie können diese Zahlungsoptionen in den [Privateinstellungen](payments-home.md) oder der [Store-Konfiguration](configure-admin.md) konfigurieren (empfohlen für veraltete Zahlungsoptionen oder eine Multi-Store-Einrichtung).

Es gibt verschiedene Verhaltensweisen für jede Zahlungsmethode, je nachdem, wo Sie sich im Checkout-Prozess befinden:

* Produktseite - Die Produktseite für ein Element
* Mini-Warenkorb - Erhältlich beim Klicken auf das Warenkorb-Symbol, wenn ein Produkt zum Warenkorb hinzugefügt wurde
* Warenkorb - Verfügbar nach Klick auf _Warenkorb anzeigen und bearbeiten_ aus dem Mini-Warenkorb
* Checkout-Ansicht - verfügbar nach Klick auf _Gehen Sie vom Mini-Warenkorb oder Warenkorb zum Checkout_

>[!IMPORTANT]
>
>Das Onboarding von [!DNL Payment Services] muss abgeschlossen sein, bevor Zahlungen verarbeitet werden können.

## Erlebnis „Standard“ versus „Erweiterte Zahlungen“

[!DNL Payment Services] bietet **Zahlungsoptionen für Fortgeschrittene** (vollständig unterstützt) und **Standard** (Express-Checkout) sowie Onboarding-Flüsse, je nach dem Land, in dem Sie tätig sind.

* **Erweitert** - Alle verfügbaren [Zahlungsoptionen](../payment-services/payments-options.md) sind für aktuelle [vollständig unterstützte Länder](compatibility.md#standard-vs-advanced-payment-services-experience) verfügbar. Wählen Sie während des Onboardings die Option [Erweitertes Onboarding](../payment-services/production.md#advanced-onboarding) aus, um Live-Zahlungen zu aktivieren.

* **Standard** - Eine Untergruppe von Zahlungsoptionen (Express Checkout) - PayPal-Kredit- und Debitkarten - ist für andere verfügbare unterstützte Länder verfügbar. [Kreditkartenfelder](#credit-card-fields) und [Apple Pay](#apple-pay-button) sind für diese Onboarding-Option nicht verfügbar. Wählen Sie beim Onboarding die Option [Standard-Onboarding](../payment-services/production.md#standard-onboarding) aus, um Live-Zahlungen zu aktivieren.

Informationen zum Abschließen des Erweiterten und Standard-Onboarding finden Sie unter [Aktivieren [!DNL Payment Services]  für die Produktion](../payment-services/production.md#complete-merchant-onboarding).

## [!UICONTROL Credit Card Fields]

[!UICONTROL Credit Card Fields] bietet einen einfachen und sicheren Checkout für Kreditkarten- oder Debitkartenzahlungsmethoden. Wenn ein Käufer mit Kreditkartenfeldern auscheckt, gibt er seinen Namen, seine Rechnungsadresse und Kreditkarteninformationen ein, um seine Bestellung aufzugeben. Ihre Kundeninformationen werden während der Kaufsitzung sicher verwendet, um sie nahtlos durch den Checkout-Ablauf zu führen.

![Kreditkartenfelder an der Kasse](assets/credit-card-fields.png){width="500" zoomable="yes"}

## [!UICONTROL Digital Wallets]

### Schaltfläche [!DNL Fastlane]

[!DNL Fastlane] bietet eine schnelle, sichere und unkomplizierte Möglichkeit, online zu bezahlen. Während eines **Gast-Checkouts** können Sie Ihre Karten- und Versanddetails sicher speichern, um in Zukunft noch schnellere Käufe zu ermöglichen.

>[!NOTE]
>
> Die [Hyvä-Designs](hyva-themes.md#availability-and-limitations) oder [Hyvä-Checkout](hyva-checkout.md#availability-and-limitations)-Kompatibilitätsmodule unterstützen Fastlane nicht.

* **Sofortiger Zugriff für verifizierte Käufer**: Erkennen Sie Millionen wiederkehrender Kunden und ermöglichen Sie nahtlose Zahlungen in Sekunden.
* **Umsatz steigern**: Erhöhen Sie Konversions- und Autorisierungsraten durch abgeschlossene Käufe.
* **Checkout beschleunigen**: Vereinfachen Sie den Checkout-Prozess mit einer sicheren, passwortlosen Anmeldung.

Wenn [!DNL Fastlane] aktiviert ist, deaktiviert das System standardmäßig die Option [!UICONTROL Credit Card Fields].

>[!NOTE]
>
> In Sandbox-Instanzen zeigen Fastlane-Transaktionen in der Ansicht Transaktionsaktivität nicht die Lieferadresse an.

Siehe Thema [Fastlane von PayPal](https://www.paypal.com/us/fastlane){target=_blank} für weitere Informationen.

### Schaltfläche [!DNL Apple Pay]

Mit [!DNL Apple Pay] können Händler ein sicheres, optimiertes Checkout-Erlebnis (für bis zu 99 Domains pro Händlerkonto) bereitstellen, wodurch Konversionen erhöht werden können.

* **Safari (macOS und iOS)** - Mit der Schaltfläche [!DNL Apple Pay] werden gespeicherte Zahlungs-, Kontakt- und Versanddetails direkt vom Apple-Gerät des Kunden ausgefüllt, und zwar sowohl zu Beginn des Checkouts (Express) als auch auf der endgültigen Checkout-Seite.
* **Chrome, Firefox und Microsoft Edge** - Käufer können [!DNL Apple Pay] sowohl während des **Express-Checkouts** als auch beim **endgültigen Checkout-Schritt** verwenden. Auf dem Desktop wird ein **QR-Code** angezeigt, sodass der Erstkäufer die Zahlung auf dem Apple-Zahlungsblatt auf einem **iPhone** (iOS 18 oder höher) mit der Kamera-App abschließt, um den Brieftaschenfluss zu öffnen.

Einen Überblick über diesen Fluss in Apple finden Sie unter [Neue Funktionen in der digitalen Brieftasche und [!DNL Apple Pay]](https://developer.apple.com/videos/play/wwdc2024/10108/?time=35){target=_blank} (Apple Developer, WWDC24).

![Apple-Pay-Schaltfläche im Mini-Warenkorb](assets/applepay-button.png){width="500" zoomable="yes"}

Wenn diese Option aktiviert ist, ist die Schaltfläche [!DNL Apple Pay] in den Ansichten „Produkt“, „Mini-Warenkorb“, „Warenkorb“ und „Checkout“ sichtbar. Sie können [!DNL Apple Pay] in der Store-Konfiguration oder auf der Startseite der Erweiterung konfigurieren.

Kunden können während des [!DNL Apple Pay] Express-Checkouts **einen Code für eine einzelne Warenkorbpreisregel (Couponcode)** anwenden oder entfernen.

>[!NOTE]
>
> Das Verifizierungszertifikat der Apple Pay-Domain ist bereits im Code [!DNL Payment Services] enthalten. Vergewissern Sie sich, dass der Pfad `/.well-known/apple-developer-merchantid-domain-association` den Antwort-Code 200 zurückgibt. Informationen zur Integration mit Apple Pay[&#128279;](https://developer.paypal.com/v5/apple-pay/integrate#download-and-host-sandbox-domain-association-file) finden Sie in der Entwicklerdokumentation zu PayPal.

Weitere Informationen zum Zertifikat **Apple Pay Domain-Überprüfung**.

Weitere Informationen finden Sie unter [Einstellungen](configure-admin.md#apple-pay).

#### Einschränkungen für [!DNL Apple Pay] Express

**Werbe-Codes in der [!DNL Apple Pay]-Lohntabelle**

* Die in der Zahlungsliste [!DNL Apple Pay] angegebenen Werbe-Codes gelten nur für den Express-Fluss. Sie werden nicht angewendet, wenn [!DNL Apple Pay] auf der standardmäßigen Kaufbestätigungsseite ausgewählt ist.
* Nur **ein** Aktionscode kann pro [!DNL Apple Pay] Lohnbogen angewendet werden.
* Es gibt keine [!DNL Apple Pay]-Prüfungsseite. Der Käufer schließt den Kauf direkt aus der Zahlungsliste ab.
* Wenn der Einkäufer die Zahlungsliste [!DNL Apple Pay] schließt und erneut öffnet, wird der zuvor eingegebene Aktionscode nicht gespeichert. Nur der Rabattbetrag bleibt in den Summen erhalten.

**Nicht-Safari-Browser**

* [!DNL Apple Pay] Schaltflächen werden auf Android-Geräten weder im Express- noch im Standard-Checkout-Fluss gerendert.
* Für **virtuelle Produkte** werden auf dem Zahlungsbogen [!DNL Apple Pay] weiterhin Versandadressen angefordert. Die Adresse wird als bestmögliche Schätzung der Rechnungsadresse für die Berechnung der Gesamtsummen verwendet, da Apple die Rechnungsadresse erst dann bereitstellt, wenn der Käufer die Zahlung autorisiert hat.

### Schaltfläche [!DNL Google Pay]

Durch die Integration von [!DNL Google Pay] in Ihr Checkout-Erlebnis können Händler gespeicherte Zahlungs-, Kontakt- und Versandinformationen vom Google-Konto des Käufers erfassen und so einen bequemen, optimierten Checkout über unterstützte Browser und Apps hinweg bieten.

[!DNL Google Pay] ist nur in bestimmten Ländern oder Regionen und auf bestimmten Geräten verfügbar. Siehe [[!DNL Google Pay] Dokumentation](https://developer.paypal.com/v5/google-pay/integrate#link-googlepayintegration) für weitere Informationen.

![Google-Pay-Schaltfläche an der Kasse](assets/google-pay-button.png){width="500" zoomable="yes"}

Wenn diese Option aktiviert ist, ist die Schaltfläche [!DNL Google Pay] in den Ansichten „Produkt“, „Mini-Warenkorb“, „Warenkorb“ und „Checkout“ sichtbar. Weitere Informationen finden Sie unter [Einstellungen](configure-admin.md).

[!DNL Google Pay] **Der Express**-Checkout kann **Versandmethoden in der Google-Pay-Sheet** anzeigen, einen optionalen **Überprüfungsschritt** unterstützen (konfigurieren Sie **[Überprüfung überspringen](configure-admin.md#google-pay)**) und während des Checkouts ein **Werbe-Code**-Feld einfügen.

>[!NOTE]
>
> Die [!DNL Google Pay]-API kann nur auf Websites in einem sicheren Kontext verwendet werden. Weitere Informationen finden Sie in der Dokumentation zur Fehlerbehebung bei [&#128279;](https://developers.google.com/pay/api/web/support/troubleshooting).

#### Einschränkungen für [!DNL Google Pay] Express

**Versand im Lohnbogen**

* Das **Verhalten beim Versand im Blatt** (Client-seitiger Versand-Callback) ist nur verfügbar, wenn **[!UICONTROL Skip Review]** in der [Google Pay-Konfiguration](configure-admin.md#google-pay) auf `Yes` festgelegt ist.

**Werbe-Codes in der [!DNL Google Pay]-Lohntabelle**

* Die in der Zahlungsliste [!DNL Google Pay] angegebenen Werbe-Codes gelten nur für den Express-Fluss. Sie werden nicht angewendet, wenn [!DNL Google Pay] auf der standardmäßigen Kaufbestätigungsseite ausgewählt ist.
* Pro [!DNL Google Pay]-Zahlungsblatt kann nur ein **Promotion-Code angewendet werden, auch wenn Ihr Geschäft mehrere Coupons pro Bestellung zulässt.**(Mehrere Coupons werden im Standardwarenkorb und im Checkout weiterhin unterstützt.)
* Werbecodes können nicht auf Geschenkkartenprodukte angewendet werden.
* Das Feld für den Aktionscode wird auf Android-Geräten **nicht unterstützt.**
* In der Zahlungsliste [!DNL Google Pay] hinzugefügte Codes können nur aus der Zahlungsliste entfernt werden, nicht aber aus der Commerce-Warenkorbseite.
* In Adobe Commerce 2.4.4-2.4.6 zeigt die Rabattposition in der Zahlungsliste [!DNL Google Pay] aufgrund einer Plattformbegrenzung möglicherweise keinen Wert an.
* In Adobe Commerce 2.4.7 wird der Rabattwert möglicherweise aufgrund einer Plattformbegrenzung in der GraphQL-Antwort für einige Produkte (hauptsächlich herunterladbare Produkte) nicht in der Zahlungsaufstellung von [!DNL Google Pay] angezeigt.
* Wenn eine automatische [Warenkorb-Preisregel](https://experienceleague.adobe.com/de/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart) angewendet wird (z. B. &quot;$50 Rabatt bei Ausgaben über $200„), wird sie mit jedem Code kombiniert, den der Einkäufer in der Zahlungsliste anwendet. Die in der Zahlungsaufstellung [!DNL Google Pay] angezeigten Summen können daher von der Auftragszusammenfassung abweichen.

### [!DNL PayPal Payment Buttons]

Mit [!DNL PayPal payment buttons] können Kundinnen und Kunden über eine gespeicherte Zahlungsmethode oder eine andere Option PayPal-Angebote auschecken. PayPal kann seine Versand- und Rechnungsadressen sowie Zahlungsdetails für zukünftige Käufe speichern.

![PayPal-Schaltfläche](assets/paypal-button.png){width="350" zoomable="yes"}

Sie können [!UICONTROL PayPal payment buttons] in der Store-Konfiguration oder auf der [!DNL Payment Services]-Startseite konfigurieren.

Erfahren Sie mehr über die Verfügbarkeit von Zahlungsmethoden nach Land in der [Dokumentation zu Zahlungsmethoden](https://developer.paypal.com/payment-methods) von PayPal.

#### Schaltfläche [!DNL PayPal]

Kunden können die PayPal-Schaltfläche verwenden, um mit Leichtigkeit und Sicherheit auszuchecken

Die Schaltfläche [!DNL PayPal] ist auf der Produktseite sowie in den Ansichten Mini-Warenkorb, Warenkorb und Checkout sichtbar.

#### PayPal Express-Überprüfungsseite

In [!DNL Payment Services] 2.17.0 oder höher können Händler eine optionale Händlerüberprüfungsseite für den PayPal Express-Checkout konfigurieren. Diese Seite ist vom PayPal-Zahlungsmodal getrennt und ermöglicht es Käufern, die endgültige Bestellsumme und die geltenden Bedingungen vor der Bestellung zu überprüfen.

Verwenden Sie **[!UICONTROL Skip Review]** in der Konfiguration der [PayPal-Zahlungs-Schaltflächen](configure-admin.md#paypal-payment-buttons), um diesen Schritt zu steuern:

* `No` - Der Käufer kehrt nach Abschluss des PayPal-Zahlungsmodals zur Händler-Überprüfungsseite zurück und bestätigt die Bestellung, bevor sie aufgegeben wird.
* `Yes` - Die Seite mit der Händlerüberprüfung wird übersprungen.

Die Einstellung der Überprüfungsseite ersetzt nicht die Verantwortung des Händlers, die geltenden gesetzlichen Anforderungen zu erfüllen. Die bestehende Einstellung [Google Pay Review-Page](configure-admin.md#google-pay) wird separat konfiguriert.

#### Schaltfläche [!DNL Venmo]

Kunden können mit der Schaltfläche [Venmo](https://venmo.com/) auschecken, die auf der Produktseite, im Mini-Warenkorb, im Warenkorb und in der Checkout-Ansicht sichtbar ist.

#### PayPal Debit- oder Kreditkarten-Button

Kunden können mit der PayPal Debit- oder Kreditkartenschaltfläche auschecken.

Die Schaltfläche PayPal Debit oder Kreditkarte ist auf der Checkout-Seite sichtbar.

Diese Option kann verwendet werden, um Ihren Kunden eine Debit- oder Kreditkartenzahlungsoption mit einer PayPal-gehosteten Schaltfläche als Alternative zu einer Kreditkartenintegration anzuzeigen.

#### Schaltfläche [!DNL Pay Later]

Bieten Sie Ihren Kunden kurzfristige, zinslose Zahlungen und andere Finanzierungsoptionen, damit sie jetzt kaufen und später mit der Schaltfläche [!DNL Pay Later] bezahlen können.

Die Schaltfläche [!DNL Pay Later] ist auf der Produktseite sowie in den Ansichten Mini-Warenkorb, Warenkorb und Checkout sichtbar.

Weitere Informationen zu den Angeboten für [Pay Later](https://developer.paypal.com/pay-later/overview#us) finden Sie in der Dokumentation für PayPal-Entwickler. Wählen Sie über das Dropdown-Menü **Land oder Region** eine Region aus, die Sie interessieren könnte.

Erfahren Sie, wie Sie die [!DNL Pay Later]-Nachrichten deaktivieren oder aktivieren, indem Sie die [Einstellungen](configure-admin.md#paypal-payment-buttons)-Konfiguration aktualisieren.

##### Optional. Konfigurieren von Pay Later Messaging

**Nachrichten konfigurieren** für [Später bezahlen](configure-admin.md#paypal-payment-buttons) ermöglicht Händlern, die Standardstile für diese Zahlungsoption zu ändern. Wenn Sie **[!UICONTROL Display Pay Later Message]** in Ihrer [Einstellungen](configure-admin.md#paypal-payment-buttons)-Konfiguration auf `Yes` setzen, wird eine modale Schaltfläche **[!UICONTROL Configure Messaging]** angezeigt, damit Sie die Stile für die **[!UICONTROL PayPal Pay Later messaging]** festlegen können.

![Spätere Nachrichten bezahlen](assets/pay-later-messaging.png){width="500" zoomable="yes"}

### Server-seitige Versandrückrufe für PayPal-Zahlungsschaltflächen

Die Zahlungsmethoden PayPal, Pay Later und Venmo verwenden einen [Server-seitigen Versand-Callback](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module), der es PayPal ermöglicht, direkt mit Ihrer Commerce-Instanz zu kommunizieren, um Versandoptionen abzurufen und Gesamtsummen in Echtzeit zu berechnen.

Da Versandkosten und Steuern dynamisch über Callbacks berechnet werden, sieht der Käufer aktualisierte Versandoptionen und -summen direkt im Zahlungsmodal PayPal oder Venmo. Für den PayPal Express-Checkout ist die optionale Seite [Händlerbewertung](#paypal-express-review-page) ein separater Schritt nach dem PayPal-Zahlungsmodal, das von **[!UICONTROL Skip Review]** gesteuert wird.

>[!NOTE]
>
>Der Callback-Endpunkt muss öffentlich verfügbar sein und innerhalb von 5 Sekunden antworten. Wenn die Antwortzeit diese Grenze überschreitet, zeigt PayPal eine Fehlermeldung im Popup an. Informationen zum lokalen Testen dieser Zahlungsmethoden finden Sie unter [Testen in lokalen Entwicklungsumgebungen](test-validate.md#test-on-local-development-environments).

### Nur PayPal-Zahlungs-Buttons verwenden

Um Ihren Shop schnell in den Produktionsmodus zu versetzen, können Sie _nur_ PayPal-Zahlungsschaltflächen (Venmo, PayPal usw.) konfigurieren, anstatt auch die PayPal-Kreditkartenzahlungsoption zu verwenden.

Auf diese Weise können Sie:

* Bieten Sie verschiedene Zahlungsoptionen, einschließlich Venmo und PayPal-Buttons, mit der Option, PayPal-gehostete Kartenfelder zu deaktivieren und einen vorhandenen Kreditkartenanbieter zu verwenden.
* Nutzen Sie Ihren bestehenden Kreditkartenanbieter für Kreditkartenzahlungen und nutzen Sie gleichzeitig die anderen Zahlungsoptionen von PayPal.
* Verwenden Sie die Zahlungs-Buttons von PayPal in Regionen, in denen PayPal keine Kreditkarten als Zahlungsoption unterstützt.

So erfassen Sie **Zahlungen nur mit _den_ PayPal-Zahlungs-Schaltflächen (_nicht_ die PayPal-Kreditkartenzahlungsoption)**:

1. Stellen Sie sicher, dass sich Ihr Store [&#x200B; im Produktionsmodus befindet](configure-admin.md#general-configuration).
1. [Konfigurieren Sie die gewünschten PayPal-Zahlungs-Buttons](configure-admin.md#paypal-payment-buttons) in den Einstellungen.
1. _Deaktivieren_ der Option **[[!UICONTROL Show PayPal Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)** im Abschnitt _[!UICONTROL Payment buttons]_.

So erfassen Sie **Zahlungen mit Ihrem vorhandenen Kreditkartenanbieter _und_ PayPal-Zahlungsschaltflächen**:

1. Stellen Sie sicher, dass sich Ihr Store [&#x200B; im Produktionsmodus befindet](configure-admin.md#general-configuration).
1. [Konfigurieren der gewünschten PayPal-Zahlungs-Buttons](configure-admin.md#paypal-payment-buttons).
1. _Deaktivieren_ der Option **[[!UICONTROL PayPal Show Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)** im Abschnitt _[!UICONTROL Payment buttons]_.
1. _Deaktivieren_ Sie die Option **[[!UICONTROL Show on checkout page]](configure-admin.md#credit-card-fields)** im Abschnitt _[!UICONTROL Credit card fields]_&#x200B;und verwenden Sie Ihr [vorhandenes Kreditkartenanbieter-Konto](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/payments/payments#payments).

## Lokale Zahlungsmethoden

Lokale Zahlungsmethoden (Local Payment Methods, LPMs) unterstützen neben bestehenden kartenbasierten Optionen auch regionsspezifische und lokale Zahlungsmethoden wie Banküberweisungen und lokalisierte Zahlungslösungen. Händler können verfügbare LPMs direkt in der Commerce-Konfiguration aktivieren oder deaktivieren. LPMs erweitern die Zahlungsmöglichkeiten von Adobe, unterstützen die Anforderungen des europäischen Marktes, verbessern die Checkout-Lokalisierung und helfen bei der Steigerung der Konversion, der Akzeptanz von Händlern und der Kundenzufriedenheit.

Zu den verfügbaren LPMs gehören:

| Zahlungsmethode | Länder | Währung |
|----------------|-----------|----------|
| Bancontact | Belgien | EUR |
| SCHLAG | Polen | PLN |
| EPS | Österreich | EUR |
| iDEAL | Niederlande | EUR |
| MyBank | Italien | EUR |
| Przelewy24 | Polen | EUR, PLN |

LPMs werden Kunden basierend auf ihrer Rechnungsadresse und der Basiswährung ihrer Website angezeigt. Eine Zahlungsmethode wird nur angezeigt, wenn beide Bedingungen den Anforderungen der Zahlungsmethode entsprechen.

Weitere Informationen finden Sie unter Konfiguration von [lokalen Zahlungsmethoden](configure-admin.md#local-payment-methods).

## Express-Checkout-Schaltflächen

Um ein schnelleres Checkout-Erlebnis zu fördern, stehen am Anfang des Checkout-Flusses Express-Zahlungsoptionen zur Verfügung. Kunden können ihren Kauf mit PayPal, PayPal Pay Later, Venmo, Apple Pay oder Google Pay abschließen.

Nach der Aktivierung werden die Express-Checkout-Schaltflächen zu Beginn des Checkout-Prozesses angezeigt und bieten einen schnelleren Kaufweg für Kunden, die digitale Geldbörsen-Zahlungsmethoden bevorzugen.

Um die Express-Checkout-Schaltflächen zu aktivieren, konfigurieren Sie jede Zahlungsmethode einzeln:

* **PayPal und Später bezahlen**: Aktivieren Sie **[!UICONTROL Show buttons at start of checkout]** in den Einstellungen für [PayPal-Zahlungsschaltflächen](configure-admin.md#paypal-payment-buttons).

* **Apple Pay**: Aktivieren Sie **[!UICONTROL Show Apple Pay at start of checkout]** in den Einstellungen für [Apple Pay](configure-admin.md#apple-pay).

* **Google Pay**: Aktivieren Sie **[!UICONTROL Show Google Pay at start of checkout]** in den Einstellungen für [Google Pay](configure-admin.md#google-pay).

>[!NOTE]
>
>Die Verfügbarkeit der Zahlungsmethode hängt vom Standort des Käufers ab. Um verschiedene Regionen für Sandbox-Tests zu simulieren, verwenden Sie die Konfiguration [Land des Käufers](sandbox.md#buyers-country). Zum Beispiel ist Venmo nur in den USA verfügbar. Pay Later ist in den USA und Großbritannien verfügbar.

## Checkout-Optionen

Konfigurieren Sie das Adobe Commerce-Kassenerlebnis mit [!DNL Payment Services], damit es mit der Zahlungsweise Ihrer Kunden übereinstimmt. Funktionen wie Kreditkarten-[Vault](vaulting.md) und automatische Bestellabwicklung gewährleisten eine nahtlose, unkomplizierte Transaktion für Ihre Kunden.

Mit Adobe Commerce und Magento Open Source [!DNL Payment Services] stehen Ihnen mehrere Checkout-Erlebnisse zur Verfügung. Es gibt verschiedene Verhaltensweisen für jede Zahlungsmethode, je nachdem, wo Sie sich im Checkout-Prozess befinden:

* Produktseite - Die Produktseite für ein Element

* Mini-Warenkorb - Erhältlich beim Klicken auf das Warenkorb-Symbol, wenn ein Produkt zum Warenkorb hinzugefügt wurde

* Warenkorb - Verfügbar beim Klicken auf „Anzeigen“ und „Warenkorb bearbeiten“ im Mini-Warenkorb

* Checkout-Ansicht - Verfügbar nach Klick auf Zum Checkout aus dem Mini-Warenkorb oder Warenkorb

### Neuberechnung der Bestellung

Wenn ein Kunde den PayPal-Checkout-Fluss über den Mini-Warenkorb, den Warenkorb oder die Produktseite aufruft, kann er die ausgewählte Lieferadresse im PayPal-Zahlungsmodal überprüfen. Nachdem der Kunde die Versandart ausgewählt hat, wird der Bestellbetrag neu berechnet und der Kunde kann die Versandkosten und -steuern sehen. Für den PayPal Express-Checkout können Kunden auf der optionalen [Händler-Überprüfungsseite](#paypal-express-review-page) den endgültigen Gesamtwert und die geltenden Geschäftsbedingungen überprüfen, bevor sie eine Bestellung aufgeben.

Wenn ein Kunde den Checkout-Fluss über die Checkout-Seite betritt, ist das System bereits über die Lieferadresse und den endgültigen berechneten Betrag informiert und die Gesamtsummen werden entsprechend dargestellt.

Steuerferien, Versandkosten und Umsatzsteuer können von Standort zu Standort stark variieren. Nachdem [!DNL Payment Services] die Versandadresse und den Preis erhalten hat, werden alle anwendbaren Kosten schnell neu berechnet und in den letzten Phasen des Checkouts angemessen angezeigt.

Erfahren Sie mehr über die Verfügbarkeit von Zahlungsmethoden nach Land in der Dokumentation zu Zahlungsmethoden[&#128279;](https://developer.paypal.com/payment-methods){target=_blank} von PayPal.
