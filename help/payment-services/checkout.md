---
title: Checkout in [!DNL Payment Services]
description: Passen Sie den [!DNL Payment Services] Checkout an die Anforderungen Ihrer Kunden an.
feature: Payments, Checkout, Paas, Saas
exl-id: 47df165f-2145-4e0e-b272-54b8e768cf19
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
source-wordcount: '359'
ht-degree: 0%
---

# Checkout in [!DNL Payment Services]

Sie können den Checkout für Adobe Commerce [!DNL Payment Services] so konfigurieren, dass er am besten zu Ihren Kundinnen und Kunden passt. Funktionen wie [automatisches Auslöschen von Bestellungen](#order-auto-voided-if-error) und [Tresor mit Kreditkarte](#credit-card-vaulting) stellen sicher, dass Ihre Kunden ein reibungsloses Benutzererlebnis haben.

Wenn Ihr Geschäft Hyvä Checkout verwendet, finden Sie unter [Installieren [!DNL Payment Services] für Hyvä Checkout](hyva-checkout.md) die Kompatibilitätsmodulanforderungen und -einstellungen.

## Bei Fehler automatisch storniert bestellen

Tritt während des Checkouts ein Fehler auf, wird die Bestellung durch [!DNL Payment Services] automatisch ungültig/storniert.

Auf der Kaufbestätigungsseite wird eine Fehlermeldung für den Käufer angezeigt. Die Meldung kann variieren.

![Fehler beim Überprüfen](assets/user-checkout-error.png "Fehler beim Auschecken"){width="600" zoomable="yes"}

Ein Kommentar zur stornierten Bestellung wird auch im Admin für eine bestimmte [Bestellung](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/orders/orders?lang=en) angezeigt.

![Kommentar für stornierte Bestellung in Admin für Bestellung](assets/admin-checkout-error.png "Kommentar für stornierte Bestellung in Admin für Bestellung"){width="600" zoomable="yes"}

Wenn ein Käufer die Genehmigung für eine Bestellung erhält, die Bestellung jedoch nicht erstellt und in eine `Capture` umgewandelt wurde, wird die Bestellung automatisch storniert. Dadurch wird sichergestellt, dass kein Kredit auf der Kreditkarte des Käufers reserviert wird, und die Gebühr des Zahlungsdienstleisters vermieden, die anfällt, wenn die Autorisierung am Ende der standardmäßigen 29-Tage-Frist ungültig wird.

>[!NOTE]
>
>Die automatische Annullierung von Bestellungen tritt nur auf, wenn der Kunde eine Zahlungsmethode verwendet, die auf den Modus `Authorize` und nicht auf den Modus `Authorize and Capture` eingestellt ist.

## Checkout von der Produktseite

Wenn ein Kunde direkt über die Produktseite mit den Schaltflächen PayPal oder [!DNL Pay Later] auscheckt, wird nur der auf der aktuellen Produktseite dargestellte Artikel gekauft. Artikel, die sich bereits im Warenkorb des Kunden befinden, werden nicht zum Checkout-Ablauf hinzugefügt und nicht gekauft.

Mit dieser Funktion kann der Kunde den aktuell angezeigten Artikel schnell erwerben und gleichzeitig Artikel beibehalten, die zuvor zum Warenkorb hinzugefügt wurden.
Wenn der Kunde die Bestellung storniert, wird der Artikel auf der aktuellen Produktseite zum Warenkorb des Kunden hinzugefügt.

Wenn ein Kunde über die Produktseite in den Checkout-Fluss eintritt, wird die Checkout-Seite vereinfacht: Die Ansicht zeigt nur auftragsbezogene Daten und Optionen an.

## Tresor mit Kreditkarte

Käufer können ihre Kreditkarteninformationen für zukünftige Käufe auf der Website-Ebene (jedes Geschäft innerhalb des Kontos desselben Händlers) Vault-nutzen oder „speichern“.

Weitere Informationen finden Sie unter [Kreditkartenabwicklung](vaulting.md)
