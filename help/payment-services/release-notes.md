---
title: '[!DNL Payment Services] Versionshinweise'
description: Informationen zu allen [!DNL Payment Services] Versionen finden Sie in den Versionshinweisen .
role: Admin, User
level: Intermediate
exl-id: 104aa2c7-7735-4ac2-8ed1-a03cd9911273
feature: Payments, Release Notes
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
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '5695'
ht-degree: 0%
---

# Versionshinweise

In diesen Versionshinweisen werden die neuesten Versionen von [!DNL Payment Services] beschrieben.

Adobe unterstützt die neueste Version der Zahlungs-Services. Versionshinweise für ältere Versionen werden als Referenz bereitgestellt.

Zu den Aktualisierungen gehören:

![Neue](../assets/new.svg) neue Funktionen
![Problem behoben](../assets/fix.svg) Fehlerbehebungen und Verbesserungen
![Bekanntes Problem](../assets/bug.svg) Bekannte Probleme

Informationen zu Funktionsänderungen und -korrekturen, die außerhalb der regulären Funktionsveröffentlichungsversion veröffentlicht wurden, finden Sie in den Abschnitten _Gehostete Service-Updates_.

Weitere Informationen zu kommenden Versionen, zum Produkt-Support und dazu, welche Adobe Commerce-Versionen die Erweiterung [!DNL Payment Services] unterstützen, finden Sie in den Themen zum Adobe Commerce-[Veröffentlichungszeitplan](https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/schedule) und [Produktverfügbarkeit](https://experienceleague.adobe.com/en/docs/commerce-operations/release/product-availability).

## Gehostete Service-Aktualisierungen

In diesen Versionshinweisen werden Funktionsänderungen und -korrekturen beschrieben, die außerhalb der regulären Funktionsversionen für den gehosteten Service stattfanden und veröffentlicht wurden.

+++Gehostete Service-Aktualisierungen

_8. Juni 2026_

![Neues Problem](../assets/new.svg)<!-- Issue PAY-6510 --> Für [!DNL Adobe Commerce as a Cloud Service] ermöglicht die Dashboard-Benutzeroberfläche von [!DNL Payment Services] in [!DNL Commerce Admin] Händlern das direkte Öffnen des [Transaktionsberichts](reporting.md#transactions-report-view) über das Dashboard. Dieses SaaS-Dashboard stellt nur **ausgewählte** Berichte bereit (nicht alle Berichte oder Home-Einstiegspunkte, die in Adobe Commerce in der Cloud und lokal verfügbar sind); siehe [[!DNL Payment Services] Startseite](payments-home.md). Versionshinweise und zeitliche Planung für [!DNL Adobe Commerce as a Cloud Service] finden Sie im [Bericht zu Zahlungsdiensttransaktionen anzeigen](../cloud-service/release-notes.md#view-the-payment-services-transactions-report).

_21. Januar 2026_

![Neues Problem](../assets/new.svg)<!-- Issue PAY-6374 --> Die Schaltfläche **Einstellungen** im Dashboard [!DNL Payment Services] wird jetzt zur Seite „Admin-Konfiguration“ für Zahlungsmethoden weitergeleitet, was einen optimierten Workflow für die Verwaltung von Zahlungseinstellungen bietet.

_19. Januar 2026_

![Neues Problem](../assets/new.svg)<!-- Issue PAY-6325 --> Jetzt können Händler die PayPal-Verkäufer-ID als Spalte im [Transaktionsbericht](reporting.md#transactions-report-view) anzeigen, um Transaktionen zu identifizieren, die ein bestimmter Kunde platziert hat.

_25. April 2025_

![Neues Problem](../assets/new.svg)<!-- Issue PAY-6051 --> Das Dashboard [!DNL Payment Services] zeigt jetzt sowohl die aktuelle Erweiterungsversion als auch die Dashboard-Version an.

_30. August 2024_

![Neues Problem](../assets/new.svg)<!-- Issue PAY-5658 --> Händler können jetzt Transaktionen nach den Zahlungsdetails im [Transaktionsbericht](reporting.md#transactions-report-view) filtern, um detailliertere und genauere Zahlungsmethodendaten zu erhalten.

_15. Juli 2024_

![Neues Problem](../assets/new.svg)<!-- Issue PAY-5571 --> Jetzt können Händler im [Transaktionsbericht](reporting.md#transactions-report-view) Transaktionen nach der E-Mail-Adresse des Commerce-Kunden filtern. Geben Sie die Kunden-E-Mail ein, um Transaktionen für diese spezifische E-Mail zu filtern.

_9. Juli 2024_

![Neues Problem](../assets/new.svg)<!-- Issue PAY-5488 --> Jetzt können Händler die Commerce-Kunden-ID als Spalte im [Transaktionsbericht](reporting.md#transactions-report-view) anzeigen, um Transaktionen zu identifizieren, die ein bestimmter Kunde platziert hat. Darüber hinaus können Händler den Transaktionsbericht nach dieser Commerce-Kunden-ID nach zugehörigen Bestellungen filtern.

_5. März 2024_

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-5252 --> Jetzt können Händler Daten aus den Dashboard-Rastern kopieren, indem sie den Inhalt einer einzelnen Zelle auswählen.

_10. Oktober 2023_

![Neues Problem](../assets/fix.svg)<!-- Issue PAY-4888 --> Händler können jetzt Kredit- und Debitkartentransaktionen nach den letzten vier Ziffern der Kartennummer im [Transaktionsbericht](reporting.md#transactions-report-view) filtern.

_12. Juli 2023_

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-4587 --> Ein in der Version [!DNL Payment Services] 2.1.0 eingeführtes Problem, das verhinderte, dass durch frühere Erweiterungsversionen platzierte Autorisierungs-Leerungen entstanden waren, wurde jetzt behoben. Händler, die eine beliebige Version von [!DNL Payment Services] verwenden, können Autorisierungen ungültig machen.

_9. Juni 2023_

![Neu](../assets/new.svg)<!-- Issue PAY-4288 --> Jetzt können Händler [nur _die PayPal-Zahlungsschaltflächen konfigurieren](payments-options.md#use-only-paypal-payment-buttons) - und_ nicht _die PayPal-Kreditkartenzahlungsoption verwenden._ Dadurch können Händler verschiedene Zahlungsoptionen bereitstellen, einschließlich Venmo und PayPal-Zahlungsschaltflächen, und einen vorhandenen Kreditkartenanbieter anstelle der PayPal-Kreditkartenzahlungsoption verwenden.

![Neu](../assets/new.svg)<!-- Issue PAY-4050 --> Es wurde eine [Datenvisualisierungsansicht](payouts.md#payouts-data-visualization-view) hinzugefügt, die auf der Zahlungsdienst-Startseite für den Bericht zum Status der Bestellzahlung angezeigt wird.

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-4486--> Zuvor wurde die PayPal-Schaltfläche „PayLater“ an der Kasse für Händler in Großbritannien nicht angezeigt. Dieses Problem wurde behoben.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- Issue PAY-4485--> Wenn [!DNL Payment Services] deaktiviert ist, werden jetzt Berichtsdatenvisualisierungsansichten auf der Startseite von [!DNL Payment Services] angezeigt.

_25. Januar 2023_

![Bekanntes Problem](../assets/bug.svg)<!-- Issue PAY-4102 --> Neue Installationen von [!DNL Payment Services] können Commerce Services nicht konfigurieren, wodurch [!DNL Payment Services] nicht mehr funktionsfähig ist. Um dieses Problem zu beheben, aktualisieren Sie Ihre Erweiterung [!DNL Payment Services] auf Version 1.5.3.

_12. September 2022_

![Neu](../assets/new.svg)<!-- Issue PAY-3705 --> Die `increment_id` ist jetzt für die Abstimmung von Auszahlungen in externen ERP-Systemen verfügbar. Sie wird an die `custom_id` _und_ `invoice_id` weitergegeben, die sowohl im PayPal-Webhook als auch in den Details zur Händleraktivität für eine Auszahlung sichtbar sind.

_31. August 2022_

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-3629 --> Wenn ein neuer Händler zum ersten Mal auf die Startseite von [!DNL Payment Services] zugreift, wird die Seite jetzt sofort geladen, um den Inhalt anzuzeigen, anstatt die Seite aktualisiert werden muss.

_9. August 2021_

![Neu](../assets/new.svg)<!-- Issue PAY-3420 --> Apple Pay ist jetzt als PayPal Smart Button verfügbar. Mit dieser [Zahlungsoption](payments-options.md#apple-pay-button) können Kunden die Touch-ID-Funktion auf ihrem iOS- oder macOS-Gerät verwenden, um Apple Pay auszuwählen. Apple Pay verarbeitet die Zahlung mit den auf dem Gerät gespeicherten Zahlungsdaten für Kredit- und Debitkarten.

_28. Juni 2021_

![Neue](../assets/new.svg)<!-- Issue PAY-1720 --> Streitigkeiten über Store-Bestellungen sind jetzt im Bericht [Status der Bestellzahlung](order-payment-status.md#view-disputes) verfügbar. Sie können Streitigkeiten beilegen, indem Sie von [!DNL Payment Services] direkt zum PayPal-Lösungszentrum navigieren.

![Zu den neuen](../assets/new.svg)<!-- Issue PAY-2854 --> Verbesserungen des Benutzererlebnisses auf der [!DNL Payment Services]-Startseite gehören die Möglichkeit, eine Konfiguration auf der aktuellen Vererbungsebene zu ändern, sowie Verbesserungen bei der Anzeige der Kopfzeile und der Navigation.

![Neu](../assets/new.svg)<!-- Issue PAY-2854 --> Es können jetzt Warnungen angezeigt werden, wenn vom Sandbox-Modus zum Produktionsmodus gewechselt wird und versucht wird, eine Ansicht mit nicht gespeicherten Aktualisierungen zu verlassen.

![Neu](../assets/new.svg)<!-- Issue PAY-2761 --> Sie können jetzt die Daten, die im Bericht [Status der Bestellzahlung](order-payment-status.md#show-and-hide-columns) und im Bericht [Auszahlungen](payouts.md#show-and-hide-columns) angezeigt werden, anpassen, indem Sie Spalten mithilfe der Steuerung „Spalteneinstellungen“ ein- oder ausblenden.

+++

>[!NOTE]
>
> Es werden häufig Versionen veröffentlicht, um bei Bedarf neue Funktionen und Fehlerbehebungen bereitzustellen. Der Veröffentlichungszeitplan ist nicht festgelegt.

## v2.17.1

_16. November 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.6 und neuer

![Problem behoben](../assets/fix.svg)<!-- PAY-7254 --> Es wurde ein Problem behoben, bei dem das Kontrollkästchen „Allgemeine Geschäftsbedingungen“ nach der PayPal-Zahlungsgenehmigung deaktiviert wurde, sodass Käufer den Checkout nicht abschließen konnten.

## v2.17.0

_22. Oktober 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.6 und neuer

![Neu](../assets/new.svg)<!-- PAY-6722 --> Händler können jetzt eine optionale Überprüfungsseite für den PayPal Express-Checkout konfigurieren, damit Käufer die endgültigen Mengen und die geltenden Geschäftsbedingungen überprüfen können, bevor sie eine Bestellung aufgeben. Weitere Informationen finden Sie auf der Überprüfungsseite [PayPal Express](payments-options.md#paypal-express-review-page).

![Neue](../assets/new.svg)<!-- PAY-6668 --> berechtigte Händler mit einer PayPal-Übernahmevereinbarung können jetzt bei der Fakturierung einer Bestellung innerhalb des genehmigten Limits von PayPal mehr als den ursprünglich autorisierten Betrag erfassen. Anforderungen und Konfiguration finden Sie unter [Übererfassung](over-capture.md).

![Problem behoben](../assets/fix.svg)<!-- PAY-7062 --> Es wurde ein Problem behoben, bei dem durch die Einstellung von [!DNL Google Pay] **[!UICONTROL Button Type]** die Schaltflächenbeschriftung beim Anzeigen der Schaltfläche Bezahlen in Google auf der Kaufbestätigungsseite nicht geändert wurde.

![Problem behoben](../assets/fix.svg)<!-- PAY-7063 --> Ein Problem wurde behoben, das dazu führte, dass Käufer nach dem Schließen und erneuten Öffnen des Zahlungsfensters den PayPal-, Pay Later- oder Venmo Express-Checkout nicht abschließen konnten.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- PAY-6952 --> Es wurde eine Diskrepanz bei der Versandsteuer behoben, die verhindern konnte, dass der PayPal-Express-Checkout abgeschlossen wurde, wenn Käufer eine kostenpflichtige Versandoption auswählten.

![Problem behoben](../assets/fix.svg)<!-- PAY-6939 --> Es wurde Unterstützung für [Herausforderungen bei der sicheren Authentifizierung von 3D](security.md#3ds) hinzugefügt, wenn Käufer mit einer gespeicherten Kreditkarte bezahlen.

## v2.16.1

_10. August 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.6 und neuer

![Problem behoben](../assets/fix.svg)<!-- PAY-6769 --> Es wurde ein zeitweiliges Problem auf EDS-Storefronts behoben, die PayPal-Smart-Buttons verwenden und dazu führten, dass einige Zahlungsmethoden auf der Kaufbestätigungsseite nicht verfügbar waren.

## v2.16.0

_27. Juli 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.6 und neuer

![Neue Ausgabe](../assets/new.svg)<!-- Issue PAY-6510 --> Händler können sich jetzt das Onboarding eines anderen PayPal-Kontos auf der Website direkt über [!DNL Commerce Admin] selbst bedienen. [!DNL Payment Services] Die Startseite enthält jetzt eine Schaltfläche **[!UICONTROL Connect a different PayPal account for a website]**, die für Zahlungsmethoden zur Seite „Admin-Konfiguration“ weiterleitet. Weitere Informationen finden Sie unter [Verbindung mit einem anderen PayPal-Konto für eine Website herstellen](connect-website-account.md).

## v2.15.0

_15. Juni 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.6 und neuer

![Neu](../assets/new.svg)<!-- PAY-6564 --> Jetzt kann der [!DNL Google Pay] Express-Checkout Versandmethoden im Google-Zahlungsblatt mithilfe von Client-seitigen Versandrückrufen anzeigen, sodass Käufer Versandmethoden auswählen, bevor sie die Zahlung bestätigen. Händler können mit **[!UICONTROL Skip Review]** in der [Pay-Konfiguration für Google](configure-admin.md#google-pay) einen separaten Überprüfungsschritt für Google-Zahlungen ein- oder ausblenden. Wenn der Überprüfungsschritt übersprungen wird, bleiben Versandoptionen im Blatt, wenn sich die Adresse der Brieftasche oder die Versandmethode ändert.

![Neu](../assets/new.svg)<!-- PAY-6565 --> Jetzt können Käufer einen Aktionscode auf dem [!DNL Google Pay]-Express-Lohnbogen anwenden, unabhängig davon, ob der Überprüfungsschritt &quot;Google Pay“ angezeigt wird oder nicht. Pro Lohnzettel kann nur ein Code angewendet werden, auch in Geschäften, in denen mehrere Coupons pro Bestellung möglich sind. Weitere Informationen finden Sie unter [Zahlungsoptionen](payments-options.md#google-pay-button).

![Neu](../assets/new.svg)<!-- PAY-6567 --> Jetzt ist [!DNL Apple Pay] Express-Checkout in Chrome, Firefox und Microsoft Edge verfügbar, zusätzlich zu Safari. Auf Desktop-Computern können Käufer einen QR-Code mit einem iPhone scannen, auf dem iOS 18 oder höher ausgeführt wird, um die Zahlung auf dem Apple-Zahlungsblatt abzuschließen. Express-Platzierungen (z. B. auf der Produktdetailseite) müssen in der [Apple Pay-Konfiguration](configure-admin.md#apple-pay) aktiviert sein.

![Neu](../assets/new.svg)<!-- PAY-6566 --> Jetzt können Käuferinnen und Käufer einen einzelnen Rabattcode in der [!DNL Apple Pay] Express-Lohntabelle anwenden oder entfernen und die Gesamtwerte in der Tabelle aktualisiert werden. Erstellen und aktivieren Sie wie gewohnt Warenkorbpreisregeln im Admin-Bereich.

![Neu](../assets/new.svg)<!-- PAY-6151 --> Jetzt [!DNL Apple Pay] auf den Produktdetailseiten und Checkout-Seiten von Luma wird über die Payments-SDK gerendert, sodass das Erlebnis mit der neuesten PayPal-Integration übereinstimmt, die für den Express-Checkout verwendet wird.

![Neu](../assets/new.svg)<!-- PAY-6611 --> Jetzt zeigt die Seite mit den Bestelldetails für [!DNL Adobe Commerce] zusätzliche Zahlungsdetails für Transaktionen an, die über [!DNL Payment Services] verarbeitet werden, einschließlich [!DNL PayPal] Transaktions-ID, PayPal-Debug-ID, Zahler-E-Mail, Berechtigung für den Handelsschutz und AVS/CVV-Verifizierungs-Codes. Weitere Informationen finden Sie unter [3DS](security.md#3ds).

![Problem behoben](../assets/fix.svg)<!-- PAY-6513 --> Es wurde ein Problem behoben, bei dem eine [!DNL Apple Pay]-Fehlermeldung nach einem fehlgeschlagenen Zahlungsversuch und einem späteren erfolgreichen Checkout weiterhin auf der Seite „Erfolg der Bestellung“ angezeigt werden konnte.

![Problem behoben](../assets/fix.svg)<!-- PAY-6585 --> Es wurde ein Problem behoben, bei dem in der [!DNL Apple Pay]-Express-Lohntabelle ein **[!UICONTROL Please select a state/region]**-Fehler für britische und europäische Adressen angezeigt wurde, bei dem Bundesland/Region kein erforderliches Feld ist.

## v2.14.0

_26. Februar 2026_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-6400 --> hat eine **[!UICONTROL Line Items Enabled]**-Konfiguration hinzugefügt, um den Versand von Zeileneinträgen und die Aufschlüsselung des Betrags an PayPal zu aktivieren oder zu deaktivieren. Diese Einstellung hilft beim Beheben von Checkout-Problemen, wenn Erweiterungen von Drittanbietern benutzerdefinierte Gebühren hinzufügen, die von [!DNL Payment Services] nicht unterstützt werden. Weitere Informationen finden Sie unter [Zeileneinträge](line-items.md).

![Neu](../assets/new.svg)<!-- PAY-6457 --> Am Anfang des Checkouts wurden [Express-Zahlungs-Schaltflächen hinzugefügt](payments-options.md#express-checkout-buttons), um zu schnelleren Checkouts zu ermutigen.

![Neu](../assets/new.svg)<!-- PAY-6458 --> Unterstützung für [Lokale Zahlungsmethoden (LPMs)](payments-options.md#local-payment-methods) für regionsspezifische und lokale Zahlungsoptionen wurde hinzugefügt. Händler können verfügbare LPMs direkt in [Commerce](configure-admin.md#local-payment-methods) aktivieren oder deaktivieren.

![Neu](../assets/new.svg)<!-- PAY-6377 --> Es wurde eine Sandbox-Konfiguration für das [Land des Käufers](sandbox.md#buyers-country) hinzugefügt, um den Standort des Käufers zu simulieren und zu steuern, welche Zahlungsmethoden gerendert werden.

![Problem behoben](../assets/fix.svg)<!-- PAY-6458 --> Verbesserte Kompatibilität mit den Betrugsfiltern von PayPal durch Übergabe von E-Mail-Adressdaten des Käufers und verbesserte Funktionen zum Schutz vor Betrug.

![Problem behoben](../assets/fix.svg)<!-- PAY-6413 --> Es wurde ein Problem behoben, bei dem der PayPal-Checkout für virtuelle Produkte aufgrund einer fehlenden Versandadresse nicht abgeschlossen werden konnte.

![Problem behoben](../assets/fix.svg)<!-- PAY-6450 --> Es wurde ein Problem behoben, bei dem PayPal-Button-Checkout-Fehler auf Produktdetailseiten, im Minicart, Warenkorb und am Anfang des Checkouts nicht korrekt verarbeitet wurden.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- PAY-6453 -->, durch das der serverseitige Versandrückruf-Fluss beim GraphQL-Checkout deaktiviert wurde, um Konflikte beim Checkout zu vermeiden.

![Problem behoben](../assets/fix.svg)<!-- PAY-6456 --> Die Konfigurationsbeschreibung von [Apple Pay](configure-admin.md#apple-pay) wurde aktualisiert, um klarzustellen, dass Apple Zahlungen von nicht verifizierten Domains ablehnt. Händler müssen alle Domains überprüfen, in denen die Apple-Pay-Buttons verwendet werden. Es gelten Länderbeschränkungen.

## v2.13.3

_14. Januar 2026_

![Problem behoben](../assets/fix.svg)<!-- PAY-6399 --> Es wurde ein Problem behoben, bei dem während eines Admin-Checkouts die falsche Vault-Karte verwendet wurde. Jetzt wird die ausgewählte Karte bei der Bestellung korrekt verwendet.

## v2.13.2

_5. Januar 2026_

![Problem behoben](../assets/fix.svg)<!-- PAY-6390 --> Allgemeine Verbesserungen und Optimierungen durch Implementierung verbesserter JS-Minimierung.

## v2.13.1

_18. Dezember 2025_

![Problem behoben](../assets/fix.svg)<!-- PAY-6355 --> Es wurde ein Problem behoben, bei dem Händler beim Checkout keine Versandmethode auswählen konnten.

![Problem behoben](../assets/fix.svg)<!-- PAY-6347 --> Verbesserte Ausfallsicherheit beim Auschecken durch Entfernen unnötiger API-Aufrufe.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- PAY-6368 -->. Es wurde ein Ausweichmechanismus zum Laden der Zahlungs-SDK implementiert, wenn die primäre Domain nicht verfügbar ist, um sicherzustellen, dass Kreditkartenfelder während des Checkouts zugänglich bleiben.

## v2.13.0

_10. November 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-xxxx --> Jetzt unterstützt [!DNL Payment Services] das Modal **One-Time Checkout (OTC)** von PayPal mit integrierten Kontakt- und Versandinformationen.

![Neues](../assets/new.svg)<!-- PAY-xxxx --> verbessertes mobiles Erlebnis durch **PayPal-App-Switch-Authentifizierung** sowie verbesserte API-Integration für reibungslosere Journey-Benutzerinnen und -Benutzer. Diese Funktion ist nur für Kunden mit Sitz in den USA [!DNL Payment Services] verfügbar.

![Neu](../assets/new.svg)<!-- PAY-xxxx --> Hinzugefügte **Sichere 3D-Authentifizierung (3DS)** Unterstützung für Fastlane, um **Anforderungen an eine starke Kundenauthentifizierung (SCA)** zu erfüllen. Dadurch können Händler in Großbritannien und der EU [!DNL Payment Services] Transaktionen mit der **3DS-Authentifizierung** verarbeiten, wodurch die Betrugsprävention verbessert und die Einhaltung regionaler Vorschriften sichergestellt wird.

![Neu](../assets/new.svg)<!-- PAY-xxxx --> Jetzt können [!DNL Payment Services] Händler zwischen **hellen und dunklen Designs** für die Fastlane-Checkout-Komponente wählen, sodass die Checkout-Seiten mit ihrem Site-Design übereinstimmen. Wenn benutzerdefinierte Stile die Barrierefreiheitsstandards nicht erfüllen, wird das System automatisch auf die Standardeinstellungen zurückgesetzt.

![Problem behoben](../assets/fix.svg)<!-- PAY-xxxx --> Problem mit dem Ladeprogramm während des **Admin-Checkouts mit der 3DS-Herausforderung** behoben.

![Problem behoben](../assets/fix.svg)<!-- PAY-xxxx --> Verbesserte **Validierung beim Speichern der Zahlungskonfiguration** über die API.

## v2.12.2

_23. September 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Problem behoben](../assets/fix.svg)<!-- PAY-6275 --> Durch die Ablehnung von [!DNL Fastlane] Transaktionen im Erfassungsmodus werden keine Bestellungen mehr in Commerce erstellt.

## v2.12.1

_18. September 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Problem behoben](../assets/fix.svg)<!-- PAY-6164 --> Jetzt verwendet [!DNL Payment Services] die Basiswährung für die verfügbaren Versandmethoden im Server-seitigen Versandrückruf (SSSC) [&#128279;](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module) von PayPal.

![Problem behoben](../assets/fix.svg)<!-- PAY-6267 --> Der Block **Versand an** ist auf der Kaufbestätigungsseite ausgeblendet, wenn **In-Store-Abholung (ISPU)** ausgewählt ist.

![Problem behoben](../assets/fix.svg)<!-- PAY-6271 --> Jetzt zeigt [!DNL Payment Services] gespeicherte Kreditkartendetails aus dem PayPal-PayFlow im Abschnitt **Kundenkonto** > **Gespeicherte Zahlungsmethoden** an.

## v2.12.0

_20. August 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-6022 --> [Fastlane](https://experienceleague.adobe.com/en/docs/commerce/payment-services/payments-checkout/payments-options) bietet einen schnelleren Kauf während des Gast-Checkouts.

![Neu](../assets/new.svg)<!-- PAY-6168 --> hat die [`addProductsToNewCart`](https://developer.adobe.com/commerce/webapi/graphql/payment-services-extension/mutations/)-Mutation zu [!DNL Payment Services] hinzugefügt, um reibungslosere Übergänge und eine bessere Wiederverwendung des Warenkorbs zu ermöglichen.

![Neu](../assets/new.svg)<!-- PAY-6169 --> hat die [`setCartAsInactive`](https://developer.adobe.com/commerce/webapi/graphql/payment-services-extension/mutations/)-Mutation zu [!DNL Payment Services] hinzugefügt, um die Verwaltung des Angebotslebenszyklus zu verbessern.

![Neu](../assets/new.svg)<!-- PAY-6227 --> Beim Auschecken mit PayPal überspringt [!DNL Payment Services] das Popup-Fenster mit der Bestellbestätigung, um einen schnelleren Kaufvorgang zu ermöglichen. Dies wird durch den [Server-seitigen Versand-Callback](payments-options.md#server-side-shipping-callbacks-for-paypal-payment-buttons) aktiviert, der den Versand und die Gesamtwerte direkt auf der PayPal-Prüfungsseite berechnet.

![Neu](../assets/new.svg)<!-- PAY-6234 --> Es wurde eine neue Funktion für die Zahlungsoption [Später bezahlen](https://experienceleague.adobe.com/en/docs/commerce/payment-services/payments-checkout/payments-options) hinzugefügt. Jetzt bietet der BNPL-Messaging-Konfigurator mehr Flexibilität bei der Anzeige von Pay Later BNPL-Nachrichten auf Kunden-Checkout-Seiten.

![Problem behoben](../assets/fix.svg)<!-- PAY-5505 --> Jetzt legt [!DNL Payment Services] das Angebot als inaktiv fest, wenn ein Google Pay- oder PayPal-Popup auf der Produktseite geschlossen wird.

![Problem behoben](../assets/fix.svg)<!-- PAY-5754 --> [!DNL Payment Services] erlaubt es nicht mehr, Bestellungen aus leeren Anführungszeichen zu erstellen.

## v2.11.1

_14. März 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Problem behoben](../assets/fix.svg)<!-- PAY-5849 --> Es wurde ein Problem behoben, das sich beim Auschecken auf [Zeilenelemente](line-items.md) auswirkte. Jetzt hat [!DNL Payment Services] die Zuverlässigkeit des Checkout-Prozesses für **Zeilenelemente** verbessert. Wenn ein ähnliches Problem auftritt, wenden Sie sich an Ihren [!DNL Payment Services]-Vertriebsmitarbeiter, um Hilfe zu erhalten.

## v2.11.0

_13. März 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer


![Neu](../assets/new.svg)<!-- PAY-5938 --> Jetzt ermöglicht [!DNL Payment Services] Händlern die Verwaltung von Zahlungseinstellungen, um die Flexibilität in ihrem Unternehmen zu maximieren. Diese Version verbessert die Möglichkeit, [mehrere PayPal-Konten](configure-admin.md#use-multiple-paypal-accounts) für die Regionen und Marken anzuhängen, die ein Händler unterstützt. Unser Vertriebsteam kann einen Onboarding-Link bereitstellen, um Ihre Website einzurichten und Ansichtsumfänge zu speichern.

![Neu](../assets/new.svg)<!-- PAY-5968 --> Jetzt aktualisiert [!DNL Payment Services] die Admin-Konfiguration mit den Werten **PayPal-Händler-ID** und **PayPal-Händlerstatus**. Diese Werte bieten Händlern eine bessere Übersicht über ihren PayPal-Kontostatus.

![Problem behoben](../assets/fix.svg)<!-- PAY-5816 --> Die Funktionalität der normalen Reihenfolge in [!DNL Payment Services] wurde wiederhergestellt, indem ein Problem behoben wurde, das bei allen Auftragsplatzierungen mit Version 2.9.0 zu Fehlern führte.

![Problem behoben](../assets/fix.svg)<!-- PAY-5825 --> Es wurde ein Problem behoben, bei dem der Mini-Warenkorb &quot;Apple Pay“ eine falsche geschätzte Gesamtsummen-URL für angemeldete Kunden verwendete. Jetzt stellt [!DNL Payment Services] genaue Gesamtberechnungen sicher.

![Problem behoben](../assets/fix.svg)<!-- PAY-5826 --> Verbesserte Zuverlässigkeit der Bestellverwaltung durch Beheben eines Problems, das beim Ändern des Angebotsstatus in `inactive` einen HTTP 500-Fehler verursachte.

![Problem behoben](../assets/fix.svg)<!-- PAY-5849 --> Es wurde ein Problem behoben, bei dem `LineItemProvider` Ausnahmen für Dezimalzahlen unter 1 gab. Jetzt bietet [!DNL Payment Services] eine bessere Unterstützung für Teilmengen.

![Problem behoben](../assets/fix.svg)<!-- PAY-5868 --> Beim Auschecken wurde ein Fehler bei der Höhe der Geschenkkarte behoben. [!DNL Payment Services] stellt nun während des Checkout-Prozesses genaue Werte sicher.

![Problem behoben](../assets/fix.svg)<!-- PAY-5911 --> Fehler bei der Sendungserstellung für Bestellungen, die mit Online-Zahlungsmethoden ohne [!DNL Payment Services] aufgegeben wurden, wodurch die Zuverlässigkeit insgesamt verbessert wurde.

![Problem behoben](../assets/fix.svg)<!-- PAY-5954 --> [!DNL Payment Services] bietet jetzt ein reibungsloseres Checkout-Erlebnis, indem ein Problem behoben wird, bei dem Apple Pay keine Bestellung aufgeben konnte, wenn eine andere Kreditkarte in der Brieftasche ausgewählt wurde.

![Problem behoben](../assets/fix.svg)<!-- PAY-5971 --> [!DNL Payment Services] leitet Kunden nicht mehr zur Bestellüberprüfungsseite weiter, wenn Apple Pay fehlschlägt, wodurch unnötige Checkout-Unterbrechungen vermieden werden.

## v2.10.3

_24. Februar 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Problem behoben](../assets/fix.svg)<!-- PAY-xxxx --> Verbesserte Gesamtstabilität und Leistung.

![Problem behoben](../assets/fix.svg)<!-- PAY-xxxx --> Allgemeine Verbesserungen und Optimierungen. Es wurden kritische Fehler in Version 2.10.2 behoben.

## v2.10.2

_21. Februar 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Bekanntes Problem](../assets/bug.svg)<!-- PAY-xxxx --> Enthält kritische Fehler, die die Stabilität und Leistung beeinträchtigen können. Adobe empfiehlt, auf Version 2.10.3 zu aktualisieren, anstatt diese Version (v2.10.2) zu verwenden.

## v2.10.1

_5. Februar 2025_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-5813 --> Unterstützung für Adobe Commerce 2.4.8 und PHP 8.4 wurde hinzugefügt.

## v2.10.0

_13. Dezember 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-5702 --> [!DNL Payment Services] unterstützt jetzt GraphQL-Endpunkte für das Vaulting ohne Kauf, sodass Kundinnen und Kunden ihre Zahlungsmethoden speichern können, ohne eine Transaktion abzuschließen.

![Neu](../assets/fix.svg)<!-- PAY-5789 --> [!DNL Payment Services] unterstützt jetzt die [3D-Authentifizierung mit Google Pay](security.md#3ds), wodurch die Sicherheit für Händler und Kunden während Zahlungsvorgängen verbessert wird.

![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5703 --> [!DNL Payment Services] bietet [Kunden die Möglichkeit, Karten direkt in ihrem **eigenen Konto**](vaulting.md#vaulting-without-purchase) zu speichern, wodurch der Komfort verbessert und künftige Checkouts vereinfacht werden. `Vault without purchase functionality might not be 100% compatible with Adobe Commerce 2.4.4 due to a known issue with` [`GraphQL authorization mechanisms`](https://developer.adobe.com/commerce/webapi/graphql/usage/authorization-tokens).

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- PAY-5762 -->, bei dem Couponcodes auf der Seite zur Bestellüberprüfung nicht angewendet wurden, wenn die Bestellung über die Produktdetailseite (PDP) initiiert wurde.

![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5792 --> [!DNL Payment Services] zeigt jetzt Beschreibungen und Abrechnungsadressen für [Tresorkarten auf der Checkout-Seite](vaulting.md) an, sodass Kunden mehr Einblick in ihre gespeicherten Zahlungsmethoden erhalten.

![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5793 --> Mit [!DNL Payment Services] können Händler die Rechnungsadresse für Tresorkarten direkt auf der Kaufbestätigungsseite speichern, sodass genaue und vollständige Zahlungsinformationen verfügbar sind.

## v2.9.0

_7. November 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-5629 --> [!DNL Payment Services] unterstützt jetzt eine **upgegradete SDK-URL für Apple Pay**, wodurch die Integration für Händler, die Apple Pay verwenden, verbessert wird. Diese Funktion ist mit macOS 14 und höher kompatibel. Geräte, auf denen frühere Versionen von macOS ausgeführt werden, zeigen diese Funktion nicht an.

![Neu](../assets/new.svg)<!-- PAY-5630 --> Die Seiten **Checkout**, **Produkt**, **Warenkorb** und **MiniCart** wurden aktualisiert, um die **upgegradete SDK-URL für Apple Pay** zu unterstützen. Dies verbessert das Benutzererlebnis für Händler, die Apple Pay als Zahlungsoption anbieten.

![Neu](../assets/new.svg)<!-- PAY-5635 --> Verbesserte Versandschätzungen **basierend auf der Pay-Adresse von Apple**, sodass Kunden die genauen Versandkosten während des Checkouts anzeigen können.

![Korrektur](../assets/fix.svg)<!-- PAY-5661 --> Es wurden mehrere **[!DNL Payment Services]Probleme an der Kasse** behoben, wodurch die Zuverlässigkeit des Zahlungsprozesses für Händler und Käufer verbessert wurde.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- PAY-5692 -->, bei dem der Vor- und Nachname **des** Kunden bei Verwendung von **Smart-Schaltflächen für den Express-Checkout nicht zur Bestellung hinzugefügt wurde**.

![Behebung](../assets/fix.svg)<!-- PAY-5712 --> Es wurde ein Problem behoben, bei dem Händler **den Checkout nicht mit der Zahlungsoption Null Zwischensumme für Checkout abschließen konnten**, wenn der Gesamtbetrag kostenlos war.

## v2.8.1

_13. September 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Es wurde ein Problem mit dem Cache von SDK-Parametern bei der Verwendung mehrerer Bereiche in [!DNL Payment Services] behoben. &#x200B;](../assets/fix.svg)<!-- PAY-5644 -->Die SDK-Konfiguration wird jetzt für jeden Bereich separat zwischengespeichert, anstatt unter einem einzigen Schlüssel. Dadurch wird sichergestellt, dass der Cache jedes Bereichs unabhängig invalidiert wird, was die Zuverlässigkeit bei der Verwaltung mehrerer Bereiche verbessert.

## v2.8.0

_13. September 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-5499 --> [!DNL Payment Services] unterstützt jetzt das Senden von Tracking-Nummer-Informationen an PayPal, wenn eine [Tracking-Nummer &#x200B;](track-shipment.md) in Adobe Commerce eingegeben wird.

![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5626 --> [!DNL Payment Services] hat den Anfrageprozess für die Händlerregistrierung optimiert, wenn Kundinnen und Kunden die Commerce-Kaufbestätigungsseite besuchen. Zuvor wurden für jede Zahlungsmethode separate Anfragen gestellt (gehostete Felder, Google Pay, Apple Pay und Smart Buttons). Diese Verbesserung reduziert die Anzahl der Aufrufe und verbessert die Leistung und Effizienz während des Checkout-Prozesses.

![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5645 --> [!DNL Payment Services] verhindert jetzt, dass das Popup PayPal/Google Pay geöffnet wird, wenn der Käufer den von Händlern erstellten benutzerdefinierten Bedingungen auf der Kaufbestätigungsseite nicht zugestimmt hat.

![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5648 -->  [!DNL Payment Services] hat ein Problem im Zusammenhang mit der Aufschlüsselung der Steuer nach Zeileneinträgen im PayPal-Portal behoben. Wenn die Versandkosten einer Bestellung mit Steuern verknüpft sind, wird die Steuer als Teil der Versandkosten eingeschlossen und auf diese Weise in den Positionsdetails sichtbar, die im PayPal-Portal angezeigt werden.

## v2.7.0

_2. August 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-4844 --> [!DNL Payment Services] unterstützt jetzt [Zeilendaten auf Auftragsebene](line-items.md). Mit dieser Funktion können Händler detaillierte Informationen zu den Artikeln in einer Bestellung anzeigen, z. B. Produktdetails, Menge und Preis (einschließlich Mehrwertsteuer, Rabatte und andere relevante Informationen).

![Neu](../assets/new.svg)<!-- PAY-5380 --> [!DNL Payment Services] verbessert die [Konfiguration im Admin](configure-admin.md#general-configuration)-Erlebnis für Händler, um das Onboarding zu vereinfachen und intuitiver zu gestalten. Mit dieser Funktion können Händler ihre [!DNL Payment Services]-IDs zurücksetzen.

![Neu](../assets/new.svg)<!-- PAY-5255 --> [!DNL Payment Services] enthält eine [Benachrichtigung über Zahlungsfehler](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-payment-failed-emails). Diese Funktion bietet Händlern nahezu in Echtzeit Benachrichtigungen über Zahlungsfehler, sodass Bestellungen gespeichert werden können, indem Sie sich an den Erstkäufer wenden und möglicherweise die Problemlösung verbessern.

![Fehlerkorrektur](../assets/fix.svg)<!-- PAY-5469 --> Es wurde ein Problem behoben, bei dem das Popup **Google Pay von Safari blockiert wurde**. Käufer können jetzt ihre Google Pay-Zahlungsvorgänge auf Safari abschließen.

![Fehlerkorrektur](../assets/fix.svg)<!-- PAY-5492 --> Es wurde ein Problem behoben, bei dem ein Händler benutzerdefinierte Geschäftsbedingungen zur Checkout-Seite hinzufügt. Während eines [Express-Checkouts](payments-options.md#standard-vs-advanced-payments-experience) kann ein Käufer jetzt diese Geschäftsbedingungen akzeptieren, um den Checkout ohne Probleme abzuschließen.

![Korrigieren](../assets/fix.svg)<!-- PAY-5532 --> Verbesserte ISPU-Funktionen (In-Store Pickup) mit **InstantPurchase**. **ISPU-Versandmethoden** werden nicht mehr angezeigt, wenn ein Käufer eine Bestellung mit **InstantPurchase** aufgibt.

![Fehlerkorrektur](../assets/fix.svg)<!-- PAY-5606 --> Es wurde ein Problem in der Länderauswahl der **Konfigurationsseite** behoben, das auftrat, wenn das Land des Händlers auf **Deutschland** eingestellt war.

## v2.6.0

_4. Juni 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-4877 --> Jetzt unterstützt [!DNL Payment Services] [L2/L3-Preisfunktionen](levels-card-payment-transactions.md#level-2-and-level-3). Diese Funktion ist nur für [!DNL Payment Services] Kunden verfügbar, für die IC++-Preise aktiviert sind. Wenn Sie L2/L3-Verarbeitungsdaten für [!DNL Payment Services] verwenden möchten, wenden Sie sich an Ihren [!DNL Payment Services] Account Manager.

Mit der ![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5455 -->[!DNL Payment Services] können Sie Apple Pay direkt über die Erweiterung aktivieren, ohne die [Domain-Zuordnungsdatei herunterzuladen und zu hosten](https://developer.paypal.com/v5/apple-pay/integrate#register-your-live-domain-on-paypal).

## v2.5.0

_23. April 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Fehlerbehebung](../assets/fix.svg)<!-- Issue PAY-5396 -->[!DNL Payment Services] unterstützt jetzt [Adobe Commerce-Richtlinien für den `--db-prefix`-Parameter](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/advanced#install-from-the-command-line) für Adobe Commerce-Versionen 2.4.7 und höher.

## v2.4.3

_16. April 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Korrektur](../assets/fix.svg)<!-- Issue PAY-5106 --> Es wurde ein Problem behoben, durch das die Bestellsummen beim Checkout zwischen PayPal und Adobe Commerce falsch ausgefüllt wurden. Jetzt können Händler sicherstellen, dass die Bestellsummen bei der Bestellung korrekt sind.

## v2.4.2

_11. April 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- Issue xxx --> Unterstützung für Adobe Commerce 2.4.7 wurde hinzugefügt.

## v2.4.1

_4. April 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Behebung](../assets/fix.svg)<!-- PAY-5322 --> Es wurde ein PCI-Kompatibilitätsproblem mit neueren Adobe Commerce-Versionen behoben. Jetzt ist [!DNL Payment Services] an die Checkout-Anforderungen in Adobe Commerce als Zahlungsoption angepasst.

![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5323 --> PayLater und Venmo werden in Adobe Commerce korrekt angezeigt. Fehlerkorrektur - Der Administrator kann jetzt die Umschalter „PayLater“ und „Venmo“ anzeigen.

## v2.4.0

_20. März 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neue](../assets/new.svg)<!-- PAY-4868 --> Händler können während des gesamten Kauferlebnisses [Google Pay erfolgreich konfigurieren](payments-options.md), ähnlich wie andere Zahlungsschaltflächen in [!DNL Payment Services] über den Administrator.

![Neu](../assets/new.svg)<!-- PAY-4381 --> [Zahlungsdienste unterstützen Google Pay über GraphQL](https://developer.adobe.com/commerce/webapi/graphql/payment-services-extension/), sodass Händler ein Headless-Commerce-Erlebnis mit der Google Pay-Zahlungsmethode haben.

![Neu](../assets/new.svg)<!-- PAY-4878 --> Jetzt ist die grundlegende Checkout-Funktion von [!DNL Payment Services] für Adobe Commerce- und Magento Open Source-Händler gebündelt.[!DNL Payment Services] Kann jetzt Händler mit Unternehmen in 200 Regionen weltweit unterstützen.[!DNL Payment Services] Beim einfachen Checkout stehen die Optionen „Debit/Credit“, „PayPal“, „Venmo“ (falls verfügbar) und „PayLater“ (falls verfügbar) in einem Self-Service-Onboarding zur Verfügung.

![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5291 --> Der Erhalt der Zahlungsbestätigung für einige Transaktionen kann sich verzögern. In diesem Fall können Händler jetzt einen aktualisierten Zahlungsstatus für eine Bestellung erhalten. [Zahlungsdienste erkennen den Status „Ausstehend“ einer Zahlungsoperation](order-payment-status.md#payment-status-updates) in einer Bestellung, indem sie ausstehende Transaktionen erkennen und diese Transaktionen proaktiv überwachen und aktualisieren, wenn der Status „Ausstehend“ erfasst wurde.

## v2.3.4

_1. März 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-5244 --> Behobene Kompatibilität beim asynchronen Auschecken.

![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5253 --> Es wurde ein Fehler behoben, bei dem ein Vault-Token, das nicht zu [!DNL Payment Services] gehört, nicht gelöscht werden konnte.

## v2.3.3

_14. Februar 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-5048 --> Unterstützung für PHP 8.3 hinzugefügt

![Fehlerbehebung](../assets/fix.svg)<!-- PAY-5048 -->: Fehler mit der Markierung `is_deleted` wurden behoben. Jetzt schlagen Bestellungen nicht aufgrund des `Rejected`-Status fehl, der von der Erweiterung gesendet wird.

## v2.3.2

_26. Januar 2024_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Behebung](../assets/fix.svg)<!-- PAY-5183 --> von REST-/GraphQL-Leistungsproblemen. Jetzt wird die Kreditkartenschaltfläche gerendert, wenn sie über die API abgerufen wird.

## v2.3.1

_7. Dezember 2023_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-5047 --> Die Kreditkarten-/Debitkarten-Marke oder der Zahlungsart ist jetzt an folgenden Orten verfügbar:

- Die Seite mit der Kundenbestellung in der Storefront
- Die E-Mail zur Bestellbestätigung, die an den Einkäufer gesendet wurde
- In der Ansicht [Bestelldetails](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/orders/order-processing#view-an-order) im Commerce Admin.

## v2.3.0

_1. Dezember 2023_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-4381 --> [Payment Services unterstützt jetzt die GraphQL-Integration](https://developer.adobe.com/commerce/webapi/graphql/payment-services-extension/). Dank GraphQL-Unterstützung für PayPal-Zahlungsschaltflächen, gehostete Felder und Apple Pay unterstützt [!DNL Payment Services] jetzt eine Headless-Commerce-Einrichtung.

## v2.2.1

_27. September 2023_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

<!-- Issue PAY-4870 --> Es wurde ein Problem behoben, das beim Senden der Erweiterungsversion mit der neuesten Version fälschlicherweise das neue Header-Attribut in Storefront korrekt ausgefüllt hat. Mit der Version `1.3.0` des Commerce Services-Connectors konnten Sie bisher die Erweiterung `User-Agent header` nicht aus der Erweiterung [!DNL Payment Services] erweitern.

## v2.2.0

_30. August 2023_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- PAY-4638 --> hat eine [Integration mit SignifyID](fraud-protection.md) hinzugefügt, die automatisierte Betrugsschutzdienste bereitstellt.

![Neu](../assets/new.svg)<!-- PAY-3981 --> [Apple Pay wurde auf eine separate Zahlungsoption hochgestuft](payments-options.md#apple-pay-button), die außerhalb der PayPal-Zahlungsschaltflächen liegt, um die Sichtbarkeit der Zahlungsoption für Kunden zu erhöhen und es Händlern zu ermöglichen, die Platzierung und Gestaltung von Apple Pay zu steuern.

![Neu](../assets/new.svg)<!-- PAY-4002 --> Verbesserte Benutzerfreundlichkeit bei der Kasse von Kreditkartenfeldern, einschließlich Stilverbesserungen wie dem Hinzufügen von Zahlungssymbolen, um die kognitive Belastung der Käufer zu verringern und die Konversionen zu erhöhen.

![Neue](../assets/new.svg)<!-- PAY-4002 --> Funktion wurde hinzugefügt, mit der Händler [die Reihenfolge ihrer Zahlungsoptionen sortieren können](configure-admin.md#paypal-payment-buttons), um bestimmte Zahlungsoptionen zu priorisieren. Diese Funktion ermöglicht eine höhere Gesprächsrate beim Checkout.

![Neue](../assets/new.svg)<!-- PAY-4035 --> Händler können jetzt mithilfe des neuen [Transaktionsberichts](reporting.md#transactions-report-view), der auf der [!DNL Payment Services] Admin-Startseite verfügbar ist, den Zustand ihrer Stores effizient überwachen und Transaktionsprobleme identifizieren. Der Bericht enthält auch Daten zu den Autorisierungsraten und negativen Trends bei Transaktionen.

## v2.1.0

_9. Juni 2023_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- Issue xxx --> Unterstützung für Adobe Commerce 2.4.7-beta1 wurde hinzugefügt.

![Neu](../assets/new.svg)<!-- Issue xxx --> Hinzugefügte [Verfügbarkeit in folgenden Ländern und zugehörigen Währungen](compatibility.md#standard-vs-advanced-payment-services-experience): Australien, Frankreich, Großbritannien.

![Neu](../assets/new.svg)<!-- Issue PAY-4296 --> Es wurden [erweiterte Ressourcen für Administratorrollen](configure-admin.md#configure-roles) hinzugefügt, um sicherzustellen, dass Admin-Benutzer Bestellungen für Kunden erstellen und verwalten und [!DNL Payment Services] im Menü „Verkauf“ einsehen können.

![Neu](../assets/new.svg)<!-- Issue PAY-4236 --> Hinzugefügt: [Automatische Stornierung für Bestellungen, bei denen beim Checkout Fehler auftreten](checkout.md#order-auto-voided-if-error).

![Neu](../assets/new.svg)<!-- Issue PAY-4183 --> hat eine Funktion erstellt, um [die Schaltfläche für die Zahlungsoption mit Kredit-/Debitkarte anzuzeigen](payments-options.md#paypal-debit-or-credit-card-button) auf der Kasse.

## v2.0.0

_10. März 2023_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Neu](../assets/new.svg)<!-- Issue PAY-4152 --> Unterstützung für PHP 8.2 und Adobe Commerce 2.4.6 wurde hinzugefügt. Nicht kompatibel mit PHP 7.x.

## v1.6.1

_10. März 2023_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.4 und neuer

![Fehlerkorrektur](../assets/fix.svg)<!-- Issue PAY-4226 --> Es wurde ein Problem behoben, das neue [!DNL Payment Services] Händler daran hinderte, den Checkout in der Admin zu verwenden.[!DNL Payment Services] verwendete zuvor die Commerce-Kunden-ID, die für neue Kundinnen und Kunden nicht vorhanden ist.

![Fehlerkorrektur](../assets/fix.svg)<!-- Issue PAY-4205 --> Es wurde ein Problem behoben, das dazu führte, dass der angegebene Status der Versandadresse beim Checkout mit der Option [PayPal](payments-options.md#paypal-payment-buttons) durch den Status in den Standardsteuereinstellungen ersetzt wurde. Jetzt können Kunden ihre Bestellungen in einen anderen als den in den Steuereinstellungen des Händlers als Standard konfigurierten Status senden lassen.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- Issue PAY-4202 -->, das Kundinnen und Kunden daran hinderte, mithilfe von Kartenvaulting einen Kauf abzuschließen oder eine Vault-Zahlungsmethode für einen Store [&#x200B; mithilfe der Zahlungsaktion `Authorize and Capture` zu löschen](production.md#set-payment-services-as-payment-method). Zuvor trat der Fehler „Provider Vault ID nicht gefunden“ auf, wenn der Kunde versuchte, seine Vault-Kreditkarten zu verwenden oder zu ändern.

## v1.6.0

_17. Februar 2023_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Neu](../assets/new.svg)<!-- Issue PAY-3540 --> Hinzugefügte [PCI-3DS-Compliance-Funktion für Händler, die in der Europäischen Union (EU) und Großbritannien Geschäfte tätigen](security.md#3ds). Diese zusätzliche Sicherheitsebene, die von den Käufern verlangt, sich bei ihrem Kreditkartenaussteller zu authentifizieren, trägt dazu bei, Online-Betrug zu verhindern und ist im Rahmen der EU-Compliance-Vorschriften erforderlich.

![Neu](../assets/new.svg)<!-- Issue PAY-3609 --> hat die Möglichkeit hinzugefügt, [das Vaulting von Karten in Admin zu aktivieren](vaulting.md#use-vaulting-in-the-admin). Auf diese Weise können Händler mithilfe ihrer Vault-Zahlungsmethoden eine Bestellung für Kunden in der Admin erstellen.

## v1.5.4

_29. Januar 2023_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-4110 --> Es wurde ein Problem behoben, das Käufer daran hinderte, eine Bestellung mithilfe von Zahlungsschaltflächen auf der Produktseite, im Mini-Warenkorb und im Warenkorb aufzugeben. Einkäufer können jetzt Bestellungen erfolgreich abschließen.

## v1.5.3

_25. Januar 2023_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-4102 --> Es wurde eine Fehlerbehebung für ein abwärtsinkompatibles bekanntes Problem veröffentlicht. Mit dieser Version wird die Version der Service-ID-Erweiterung auf die neueste stabile Version gesperrt, sodass neue [!DNL Payment Services]-Installationen Commerce Services erneut konfigurieren können.

## v1.5.2

_22. Dezember 2022_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-3992 --> Die Fakturierung in [!DNL Payment Services] wurde verbessert, wenn eine Zahlungsmethode abgelehnt wurde.

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-3999 -->[!DNL Payment Services] zeigt jetzt korrekt die PayPal-Zahlungsschaltflächen für Händler an, die die benutzerdefinierte Vorlage [Auslösen der Kasse](https://commercemarketplace.adobe.com/swissup-firecheckout.html){target=_blank} für die Kasse verwenden. Zuvor wurden im Minicart gelegentlich die Tasten angezeigt.

## v1.5.1

_23. November 2022_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Neu](../assets/new.svg)<!-- Issue PAY-3923 -->[!DNL Payment Services] enthält jetzt die Versionsnummer in der Kopfzeile des Benutzeragenten, damit Anfragen nicht verwendete Endpunkte verfolgen, filtern oder verwerfen können.

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-3968 -->[!DNL Payment Services] zeigt jetzt die Bestelldaten korrekt an, wenn eine Bestellung über die Zahlungsschaltflächen von der Produktseite aus aufgegeben wird.

## v1.5.0

_18. November 2022_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Neu](../assets/new.svg)<!-- Issue PAY-3880 --> Ein Käufer kann jetzt seine Kreditkarteninformationen während des Checkouts [tresortieren (speichern)](vaulting.md), um sie in einem späteren Kauf für denselben oder einen anderen Store innerhalb desselben Händlerkontos zu verwenden.

![Neue](../assets/new.svg)<!-- Issue PAY-3950 --> Händler können jetzt die Funktion [Commerce für den Sofortkauf](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/point-of-purchase/checkout-instant-purchase) für ihre Stores aktivieren, damit Käufer (mithilfe von [Vault-Kreditkarteninformationen](vaulting.md)) den Checkout beschleunigen können.

## v1.4.1

_14. Oktober 2022_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Fehlerbehebung](../assets/fix.svg)<!-- Issue PAY-3766 --> Wenn die Zahlungsmethode eines Kunden abgelehnt wird, ist die sichtbare Fehlermeldung beschreibender. Er empfiehlt dem Kunden, die Zahlungsinformationen erneut einzugeben und erneut zu versuchen, eine andere Zahlungsmethode auszuprobieren oder sich bezüglich der abgelehnten Transaktion an seine Bank zu wenden.

## v1.4.0

_30. September 2022_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Neu](../assets/new.svg)<!-- Issue PAY-784 -->[!DNL Payment Services] bietet jetzt die Möglichkeit, ein Händlerkonto einzurichten, um [mehrere PayPal-Geschäftskonten zu verwenden](configure-admin.md#use-multiple-paypal-accounts). Dadurch kann der Händler Ihre Geschäfte in mehreren Ländern mit unterschiedlichen Währungen betreiben oder Adobe Commerce für einen Teil Ihres Geschäfts verwenden.

![Neue](../assets/new.svg)<!-- Issue PAY-3231 --> Händler können [eine [!UICONTROL Soft Descriptor]](configure-admin.md) zu Websites oder einzelnen Store-Ansichten-Konfigurationen hinzufügen, die auf den Kontoauszügen für Kundentransaktionen angezeigt werden, um Marken, Geschäfte oder Produktlinien abzugrenzen.

![Neu](../assets/new.svg)<!-- Issue PAY-3707 --> [Aktivieren oder Deaktivieren von Kreditkartenfeldern und PayPal-Zahlungsschaltflächen](configure-admin.md#paypal-payment-buttons) für den Checkout in den [!DNL Payment Services]-Einstellungen.

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-3546 --> Wenn ein Kunde auf **[!UICONTROL Edit cart]** klickt, wird die Seite zur Warenkorbseite weitergeleitet und zeigt die aktualisierten Artikel an, anstatt einen leeren Warenkorb anzuzeigen.

## v1.3.1

_6. September 2022_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-3663 --> Wenn im Geschäft eines Händlers eine Bestellung erfasst wird, die mit einer nicht-globalen Währung autorisiert wurde, wird der Erfassungsvorgang abgeschlossen und es wird kein Fehler angezeigt.

## v1.3.0

_9. August 2022_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Neue](../assets/new.svg)<!-- Issue PAY-XX --> allgemeine Verfügbarkeitsversion—[!DNL Payment Services] wird jetzt [von [!DNL Adobe Commerce] und [!DNL Magento Open Source] Versionen 2.4.0 bis 2.4.5](https://experienceleague.adobe.com/en/docs/commerce-operations/release/product-availability) unterstützt.

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-x --> Apple Pay ist jetzt mit dem Safari-Browser v15.5 auf Mobilgeräten und Desktop-Computern kompatibel.

## v1.2.0

_29. Juni 2022_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Bekanntes Problem](../assets/bug.svg)<!-- Issue PAY-x --> Apple Pay ist mit dem Safari-Browser v15.5 auf Mobilgeräten und Desktop-Computern inkompatibel. Wenn Sie Safari Version 15.5 verwenden, können Sie den Checkout mit Apple Pay nicht abschließen.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- Issue PAY-3264 -->. Wenn ein angemeldeter Benutzer zuvor eine andere Rechnungs-/Versandadresse als die Standardadresse für sein Konto ausgewählt hat, schlug der Checkout-Vorgang fehl. Jetzt wird die ausgewählte Rechnungs-/Lieferadresse gesendet (anstelle der standardmäßig gespeicherten Adresse) und der Checkout wurde erfolgreich abgeschlossen.

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-3314 --> Wenn Sie die PayPal-Zahlungsschaltflächen für den Checkout deaktivieren, werden keine Fehler angezeigt.

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-3330 --> Zahlungen schlagen beim Checkout nicht mehr fehl, wenn ein Gastbenutzer eine Telefonnummer mit Bindestrichen eingibt.

![Es wurde ein Problem behoben](../assets/fix.svg)<!-- Issue PAY-3338 PAY-2502 -->. Wenn Commerce Services-Anmeldeinformationen ungültig sind,[!DNL Payment Services] warnt Sie jetzt durch die Anzeige eines Anmeldeinformationsfehlers auf der Startseite von [!DNL Payment Services] in Admin.

![Bekanntes Problem](../assets/bug.svg)<!-- Issue PAY-0 --> [!DNL Payment Services] ist nicht kompatibel mit `commerce-data-export` v101.20 und höher, weshalb sie nicht mehr kompatibel mit der [[!DNL Channel manager] Erweiterung](https://experienceleague.adobe.com/en/docs/discontinued/using/commerce-channels) ist (nicht mehr unterstützt).

## v1.1.0

_31. März 2022_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Neue](../assets/new.svg)<!-- Issue PAY-2127 --> allgemeine Verfügbarkeitsversion—[!DNL Payment Services] wird jetzt [von [!DNL Adobe Commerce] und [!DNL Magento Open Source] Versionen 2.4.0 bis 2.4.4](https://experienceleague.adobe.com/en/docs/commerce-operations/release/product-availability) unterstützt.

![Neu](../assets/new.svg)<!-- Issue PAY-2682 --> Die [!DNL Payment Services]-Erweiterung für [!DNL Adobe Commerce] und [!DNL Magento Open Source] ist jetzt für kanadische Händler verfügbar. Händler können die Zahlungskonfiguration entweder auf [Französisch](compatibility.md##standard-vs-advanced-payment-services-experience) oder [Englisch](compatibility.md#standard-vs-advanced-payment-services-experience) anzeigen.

![Neu](../assets/new.svg)<!-- Issue PAY-2681 --> [!DNL Payment Services] unterstützt [Kanadische Dollar (CAD)](compatibility.md#standard-vs-advanced-payment-services-experience) für Kreditkarten und PayPal-Transaktionen.

![Neue](../assets/new.svg)<!-- Issue PAY-2680 --> Händler können die [Erweiterung für das Onboarding [!DNL Payment Services]](onboard.md) in englischer oder französischer Sprache verwenden.

![Neue](../assets/new.svg)<!-- Issue PAY-2678 --> Händler können jetzt Finanzberichte anzeigen, sowohl in den [Zahlungsstatus für Bestellungen](order-payment-status.md) als auch in den [Auszahlungsberichten](payouts.md), in kanadischen Dollar (CAD).

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-2710 -->[!DNL Payment Services] ist jetzt mit [PHP 8.1](https://www.php.net/releases/8.1/en.php) kompatibel.

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-3017 --> Verbesserter Warnhinweis im Sandbox-Modus, um korrekte Warnhinweise mit mehreren Stores anzuzeigen.

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-2742 --> Sie können jetzt verfügbare Zahlungsmethoden wie Venmo auf Store-Ansichtsebene aktivieren und deaktivieren. Zuvor konnten Sie nur Zahlungsmethoden pro Website konfigurieren.

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-2277 --> Sie können jetzt einzelne PayPal-Zahlungsschaltflächen [&#x200B; selektiv aktivieren oder deaktivieren](configure-admin.md#paypal-payment-buttons).

![Problem behoben](../assets/fix.svg)<!-- Issue PAY-2561 --> Zuvor entfernte Produkte werden nicht im Warenkorb auf der Seite _Prüfungsauftrag_ angezeigt.

![Bekanntes Problem](../assets/bug.svg)<!-- Issue PAY-2842 --> Testen von Kreditkartentransaktionen [&#x200B; kann bei der Verarbeitung von Zahlungen in einer Sandbox-Umgebung mit PayPal](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-26825) fehlschlagen.

## v1.0.0

_29. November 2021_

[!BADGE Unterstützt]{type=Informative tooltip="Unterstützt"} Adobe Commerce-Versionen 2.4.0 und neuer

![Neue &#x200B;](../assets/new.svg)<!-- Issue PAY-2127 --> allgemeine Verfügbarkeitsversion—[[!DNL Payment Services]](https://commercemarketplace.adobe.com/magento-payment-services.html) wird jetzt von [!DNL Adobe Commerce] und [!DNL Magento Open Source] Versionen 2.4.0 bis 2.4.3-p1 unterstützt.

![Neu](../assets/new.svg)<!-- Issue PAY-124 --> Die [!DNL Payment Services]-Erweiterung für [!DNL Adobe Commerce] und [!DNL Magento Open Source] kann entweder für [[!DNL Adobe Commerce] Cloud-Infrastrukturen](install.md#adobe-commerce-on-cloud-infrastructure) oder für [On-Premise](install.md#on-premises-and-other-configurations)-Instanzen installiert werden. Diese Methoden erfordern die Verwendung einer Befehlszeilenschnittstelle.

![Neu](../assets/new.svg)<!-- Issue PAY-1986 --> [!DNL Payment Services] unterstützt ein [Sandbox-Konto](sandbox.md), mit dem Händler die Erweiterung im Testmodus bewerten können.

![Neue](../assets/new.svg)<!-- Issue PAY-666 --> Händler können [die Erweiterung Zahlungsdienste](configure-admin.md) mit grundlegenden Zahlungsverhalten konfigurieren, z. B. mit [`Authorize and Capture`](production.md#set-payment-services-as-payment-method) beim Wechsel zwischen Sandbox- oder Produktionsumgebungen.

![Neu](../assets/new.svg)<!-- Issue PAY-780 --> Ihre Kunden können bei [!DNL Payment Services] oder über [manuelle Bestellerstellung](create-order.md) auschecken.

![Neue](../assets/new.svg)<!-- Issue PAY-1856 --> Umfassende Berichte über den [Status der Bestellzahlung](order-payment-status.md) und [Auszahlungsberichte](payouts.md) stehen für [!DNL Payment Services] zur Verfügung, um Ihnen einen klaren Überblick über die Bestellungen Ihres Geschäfts und die damit verbundenen Zahlungen zu geben.

![Neu](../assets/new.svg)<!-- Issue PAY-311 --> [!DNL Payment Services] unterstützt eine flexible Preisstaffelung, die auf dem gesamten Verarbeitungsvolumen basiert und an jeden Händler angepasst ist.

![Neu](../assets/new.svg)<!-- Issue PAY-1443 --> Sie können ganz einfach [das Erscheinungsbild](payments-options.md) der PayPal-Zahlungs-Schaltflächen und Kreditkartenfelder für die Erweiterung [!DNL Payment Services] anpassen.

![Bekanntes Problem](../assets/bug.svg)<!-- Issue PAY-2473 --> Verwendung [falscher Composer-Schlüssel](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-26826) während der Installation der Erweiterung verhindert, dass der Benutzer [sich mit den richtigen `MAGEID` authentifiziert](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/prerequisites/authentication-keys).

![Bekanntes Problem](../assets/bug.svg)<!-- Issue PAY-2474 --> [!DNL Payment Services] Berichte [werden möglicherweise nicht sofort synchronisiert](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-26837).

![Bekanntes Problem](../assets/bug.svg)<!-- Issue PAY-2475 --> Ihr [PayPal-Sandbox-Konto](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-26836) für [!DNL Payment Services] kann nicht verifiziert werden, wenn Sie dieses Konto beim Onboarding erstellen.
