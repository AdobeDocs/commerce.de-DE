---
title: Kreditkartenabrechnung
description: Käufer können ihre Kreditkartendetails für zukünftige Käufe Vault-fähig machen (speichern).
exl-id: b4060307-ffcd-41cb-9b9d-a2fef02f23bd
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
source-wordcount: '578'
ht-degree: 0%
---
# Kreditkartenabrechnung

Konvertieren Sie einmalige Kunden mithilfe von Kreditkartenabrechnungen in treue Kunden. Angemeldete Kunden können ihre Kreditkartendaten speichern (oder in einen Tresor umwandeln), um sie in einem späteren Kauf für dasselbe oder ein anderes Geschäft im selben Händlerkonto zu verwenden.

## Vaulting aktivieren

Händler können in den [!DNL Payment Services] [Einstellungen](configure-admin.md#card-vaulting) eine Kreditkartenabhebung für ihre Stores aktivieren.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.

1. Klicken Sie auf **[!UICONTROL Settings]**.

1. Schalten Sie die **[!UICONTROL Vault enabled]**-Auswahl um. Weitere Informationen finden Sie unter [Aktivieren [!DNL Payment Services]](configure-admin.md#enable-payment-services).

## Vaulting ohne Kauf

Angemeldete Kunden können eine Zahlungsmethode wie folgt im Dashboard **Mein Konto** tresoren:

1. Anmeldung bei ihrem **Mein Konto** in der Storefront.

1. Navigieren Sie zu **[!UICONTROL Stored Payment Methods]** im linken Navigationsbereich, um alle darin gespeicherten Zahlungsmethoden anzuzeigen.

   Weitere Informationen finden Sie unter [Gespeicherte Zahlungsmethoden](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/payments/stored-payment-methods).

1. Der Kunde klickt auf **[!UICONTROL Add New Card]**, um eine neue Karte zu speichern.

   ![Neue Karte hinzufügen](assets/add-new-card.png){width="400" zoomable="yes"}

   Der Kunde muss alle erforderlichen Details wie Karten- und Rechnungsinformationen angeben, um die Zahlungsmethode zu tresoren.
   Alle Vault-Zahlungsmethoden verwenden die Rechnungsadresse, die beim Vault der Karte festgelegt wurde und auf dem PayPal-Konto des Käufers gespeichert wird. Der Kunde sieht möglicherweise eine andere Rechnungsadresse als die in Commerce angezeigte.

1. Klicken **[!UICONTROL Save New Card]**

   ![Gespeicherte Zahlungsmethoden in meinem Konto](assets/stored-payment-methods.png){width="400" zoomable="yes"}

Gespeicherte Karten können bei der Bestellung verwendet werden:

![Gespeicherte Anmeldedaten für künftigen Kauf verwenden](assets/use-stored-card.png){width="400" zoomable="yes"}

### Löschen einer gespeicherten Zahlungsmethode

Kunden können Tresorkreditkarten einfach aus den **gespeicherten Zahlungsmethoden** im **Mein Konto** löschen, indem sie auf **Löschen** für eine bestimmte Karte klicken.

## Vaulting einer Zahlungsmethode beim Checkout

Angemeldete Kunden können eine Kreditkarte während des Checkouts für spätere Käufe im aktuellen Geschäft oder anderen Geschäften innerhalb desselben Händlerkontos tresoren:

![Die Kreditkarte für die spätere Verwendung Vault erstellen](assets/save-card-for-later.png){width="400" zoomable="yes"}

Commerce speichert ein Token, mit dem Kunden durch Abrufen ihrer gespeicherten Kreditkarteninformationen zukünftige Checkouts abschließen können. Eine Karte vom Kundenkonto oder während des Checkouts zu entfernen, führt zu unterschiedlichen Zahlungs-Token.

>[!WARNING]
>
> PayPal kann derzeit maximal fünf Tresorkarten speichern.

## Vaulting in der Admin-Instanz verwenden

Wenn ein Kunde über eine zuvor gedeckte Kreditkarte verfügt, kann ein Händler mit einer dieser gedeckten Zahlungsmethoden eine Folgebestellung für diesen Kunden in der Admin erstellen.

Sie können in Admin nur dann Vault-Karten verwenden, wenn der Kunde sowohl über ein bestehendes Konto als auch über ein gültiges Token verfügt, das von einer zuvor abgeschlossenen Zahlung im System gespeichert wurde.

So erstellen Sie in der Admin eine Bestellung für einen Kunden mit seiner Tresor-Kreditkarte:

1. [Bestellung erstellen und Produkte hinzufügen](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/point-of-purchase/assist/customer-account-create-order).
1. Wählen Sie in _[!UICONTROL Payment & Shipping Information]_&#x200B;**[!UICONTROL Stored Cards]**&#x200B;als Zahlungsmethode aus.
1. Select ist die gewünschte Zahlungsmethode mit Vault-Kreditkarte.
1. Nachdem Sie alle anderen erforderlichen Schritte für die Bestellung ausgeführt haben, [senden Sie sie](https://experienceleague.adobe.com/de/docs/commerce-admin/stores-sales/point-of-purchase/assist/customer-account-create-order?lang=en#step-3%3A-submit-the-order).

   ![Verwenden einer Vault-Kreditkarte in Admin für Kunden](assets/admin-vaultedcard.png){width="600" zoomable="yes"}

## Sicherheit

Minimale Kreditkarteninformationen werden mit dem Käufer geteilt; er sieht nur die letzten vier Ziffern, das Ablaufdatum und die Marke seiner Vault-Kreditkarte. Kreditkartenangaben werden beim Zahlungsdienstleister gespeichert, um [PCI](security.md#pci-compliance)-Compliance-Standards zu erfüllen.

In [!DNL Payment Services] 2.17.0 oder höher können Kundinnen und Kunden, die mit einer gespeicherten Kreditkarte zahlen, gebeten werden, eine von ihrem Kartenaussteller benötigte [3D Secure (3DS) Authentication Challenge](security.md#3ds) abzuschließen. Das Speichern einer Karte umgeht die vom Aussteller erforderliche Authentifizierung nicht.
