---
title: Einrichten der Test-Sandbox
description: Verwenden Sie ein PayPal-Sandbox-Konto und Admin-Onboarding, um [!DNL Payment Services] vor Live-Zahlungen (Adobe Commerce in der Cloud, lokal und SaaS) im Testmodus auszuführen.
role: Admin, User
level: Intermediate
exl-id: 99c14b4e-e6cf-48f9-9546-5c0d5c71464d
feature: Payments, Checkout, Configuration, Install, Paas, Saas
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
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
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
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '774'
ht-degree: 0%
---
# Einrichten der Test-Sandbox

Bevor Sie mit dem Sandbox-Onboarding beginnen, müssen Sie sich für ein kostenloses PayPal-Entwicklerkonto anmelden und sowohl Händler- (zum Onboarding) als auch Kundenkonten erstellen (zum Testen Ihres Checkouts). Sie können bei Bedarf mehrere Entwicklerkonten erstellen.

Mit einem PayPal-Sandbox-Konto können Sie [!DNL Payment Services] im Testmodus verwenden. PayPal erfordert, dass Sie ein vom PayPal-Entwicklerportal generiertes Geschäfts-Sandbox-Testkonto, eine E-Mail-Adresse und ein Passwort für das Sandbox-Onboarding verwenden. *Erstellen Sie während des Sandbox-Onboarding-Prozesses kein weiteres Konto.*

## Sandbox-Onboarding

So schließen Sie das Sandbox-Onboarding ab:

1. Navigieren Sie zur Seite [PayPal-Entwicklerkonto](https://developer.paypal.com/developer/accounts/).
1. Klicken Sie auf **[!UICONTROL Log in to Dashboard]** und melden Sie sich mit Ihrem vorhandenen PayPal Developer Portal-generierten Geschäfts-Sandbox-Testkonto an oder klicken Sie auf **Registrieren**, um ein Konto zu erstellen.
1. Erstellen Sie ein PayPal-Sandbox-Konto:
   1. Navigieren Sie zu _[!UICONTROL Testing Tools]_>**[!UICONTROL Sandbox Accounts]**.
   1. Klicken Sie auf **[!UICONTROL Create account]**.

      Wenn Sie während des PayPal-Onboarding-Prozesses ein PayPal-Sandbox-Konto erstellt haben, müssen Sie [Ihre Onboarding-Sandbox zurücksetzen](#reset-your-sandbox-account), da Sie sonst Ihre E-Mail nicht verifizieren können.

   1. Select **[!UICONTROL Business]** als Kontotyp und klicken Sie auf **[!UICONTROL Create]**.
   1. Klicken Sie im Abschnitt _[!UICONTROL Sandbox Accounts]_&#x200B;auf die drei Punkte in der Spalte&#x200B;_[!UICONTROL Manage accounts]_ für das von Ihnen erstellte Sandbox-Konto.
   1. Klicken Sie auf **[!UICONTROL View/edit account]**.

      ![PayPal - Sandbox-Konto anzeigen/bearbeiten](assets/onboarding-viewedit-sandbox.png){width="300" zoomable="yes"}

   1. Kopieren Sie die E-Mail-ID und das systemgenerierte Kennwort und speichern Sie sie zur späteren Verwendung.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Klicken Sie auf **[!UICONTROL Sandbox onboarding]**.

   Diese Option ist sichtbar, wenn Sie das Sandbox-Onboarding für [!DNL Payment Services] noch nicht abgeschlossen haben.

   Eine Sandbox-Händler-ID wird automatisch generiert und in [Einstellungen](configure-admin.md) eingefügt. Diese ID darf nicht geändert werden.

   Es wird ein PayPal-Fenster angezeigt, in dem Sie ein PayPal-Konto verbinden können, um mit der Annahme von Zahlungen zu beginnen.

1. Geben Sie die E-Mail-Adresse und das Passwort des PayPal-Sandbox-Kontos ein, das Sie in Schritt 3 generiert haben (nicht Ihre PayPal-Geschäftskontoinformationen), sowie Ihr Land oder Ihre Region.
1. Klicken Sie auf **[!UICONTROL Next]**.

   ![PayPal - PayPal-Konto für Zahlungen verbinden](assets/paypal-connectacct.png){width="300" zoomable="yes"}

1. Folgen Sie weiterhin dem PayPal-Fluss und verwenden Sie Ihre zuvor gespeicherten Sandbox-Kontoanmeldeinformationen.
1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.

   Die Schaltfläche **[!UICONTROL Sandbox onboarding]** ist nicht mehr sichtbar, und es wird der Text „Sandbox-Zahlungen ausstehend“ angezeigt.

   Wenn das Onboarding Ihrer PayPal-Sandbox genehmigt wurde, sollte eine Benachrichtigung angezeigt werden, die besagt, dass sich Ihr Zahlungssystem derzeit im Sandbox-Modus befindet und keine Live-Zahlungen verarbeitet.

>[!IMPORTANT]
>
>Wenn Sie die Zustimmung zu [!DNL Payment Services] für [!DNL Adobe Commerce] und [!DNL Magento Open Source] zur Verarbeitung Ihrer Zahlungen (in Ihren PayPal-Kontoeinstellungen) widerrufen, können Bestellungen in Ihrem Geschäft nicht von [!DNL Payment Services] verarbeitet werden. Auf Ihrer Zahlungsdienste-Startseite wird ein Warnhinweis zur widerrufenen Einwilligung angezeigt. Um den Warnhinweis zu schließen, klicken Sie auf **[!UICONTROL Do not show again]**.

### Sandbox-Konto zurücksetzen

Wenn Sie während des PayPal-Onboarding-Prozesses ein PayPal-Sandbox-Konto erstellt haben, müssen Sie Ihre Onboarding-Sandbox zurücksetzen, da Sie Ihre E-Mail nicht verifizieren können.

So setzen Sie Ihr Sandbox-Konto zurück:

1. Klicken Sie auf **[!UICONTROL Reset sandbox]**. [PayPal-Geschäfts-Sandbox-Konto erstellen](https://developer.paypal.com/sandbox-testing/accounts#create-a-sandbox-account).
1. Klicken Sie auf **[!UICONTROL Sandbox onboarding]** und führen Sie die nächsten Schritte aus.

## Telefonnummer des Kontakts aktivieren

Mit der Telefonnummer des Kontakts können Sie die Telefonnummern des Kontakts abrufen, die PayPal von Ihren Kunden sammelt. PayPal sammelt immer Kontakt-Telefonnummern von PayPal-Kontoinhabern, um ihre Identität zu bestätigen und sie zu kontaktieren, um Probleme mit ihren Konten zu lösen oder ihre Erfüllungsprozesse abzuschließen. PayPal rät jedoch davon ab, Kontaktnummern direkt vom Händler zu verwenden, da dies negative Auswirkungen auf den Umsatz haben kann. Weitere Informationen finden Sie in der Dokumentation [Telefonnummern von PayPal abrufen](https://www.sandbox.paypal.com/unifiedsettings/webPreferences).

Diese Funktion ist standardmäßig `off`. Wenn Sie diese Option aktivieren, können Store-Administratoren Telefonnummern sehen, wenn ein Kunde einen markenspezifischen Checkout-Fluss außerhalb der Checkout-Seite abschließt.

>[!IMPORTANT]
>
>Diese Einstellung gilt nicht für andere Checkout-Flüsse.

## Land des Käufers

In der Produktion verwendet PayPal die Geolokalisierung des Käufers, um zu bestimmen, welche Zahlungsmethoden in Checkout- und Express-Flüssen verfügbar sind. Da der Sandbox-Modus keine Geolokalisierung unterstützt, simulieren Sie mit der Konfiguration **Land des Käufers** den Standort des Käufers und steuern Sie, welche Zahlungsmethoden gerendert werden.

Diese Einstellung ist nützlich, um regionsspezifische Zahlungsmethoden wie Venmo (nur USA), Pay Later (USA und Großbritannien) oder [Lokale Zahlungsmethoden](payments-options.md#local-payment-methods) (Europa) zu testen, ohne dass ein VPN erforderlich ist.

So konfigurieren Sie das Land des Käufers:

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Erweitern Sie im linken Bereich **[!UICONTROL Sales]** und wählen Sie **[!UICONTROL Payment Methods]** aus.

1. Erweitern Sie den Abschnitt _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.

1. Erweitern Sie im Abschnitt _[!UICONTROL Payment Services]_&#x200B;den Abschnitt&#x200B;_[!UICONTROL General Configuration]_.

1. **[!UICONTROL Method]** auf `Sandbox` setzen.

1. Select : Das gewünschte Land aus dem Dropdown-Menü **[!UICONTROL Buyer's country]**.

1. Klicken Sie auf **[!UICONTROL Save Config]**, um Ihre Änderungen zu speichern.

   >[!NOTE]
   >
   >Die Einstellung **[!UICONTROL Buyer's country]** wird nur angezeigt, wenn die Methode auf `Sandbox` festgelegt ist. Dies hat keine Auswirkungen auf die Produktionsumgebungen.

## Testen in Sandbox-Umgebung

Es wird dringend empfohlen, Testdatenräume für Integrations- und Staging-Umgebungen zu verwenden und Zahlungen in der Produktion mit echten Kreditkarten und Banken zu testen, bevor Sie diese Funktion Käufern bereitstellen.

Weitere Informationen finden Sie unter [Testen und Validieren](test-validate.md).
