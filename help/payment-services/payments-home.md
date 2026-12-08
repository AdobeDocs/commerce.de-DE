---
title: Startseite
description: Verwenden Sie die Startseite von [!DNL Payment Services] in Admin, um (einschließlich ACS) zu integrieren, Transaktionsberichte zu öffnen, Bestellungen und Auszahlungen in PaaS-Einstiegspunkte zu verwalten und auf Lernen, Hilfe und Einstellungen zuzugreifen.
role: Admin, User
level: Intermediate
exl-id: d7a4c87f-33cb-446a-b442-3cdf05b518a2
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
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '484'
ht-degree: 1%
---
# [!DNL Payment Services] Startseite

[!DNL Payment Services] für Adobe Commerce und Magento Open Source bietet eine Startansicht mit den Informationen, die Sie zum Einrichten und Verwenden der Erweiterung benötigen. Die Optionen oben auf der Startseite hängen von Ihrer Bereitstellung ab: Adobe Commerce on Cloud oder On-Premise (PaaS) oder [!DNL Adobe Commerce as a Cloud Service] oder [!DNL Adobe Commerce Optimizer] (SaaS).

Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]**:

>[!BEGINTABS]

>[!TAB Adobe Commerce in der Cloud und lokal]

![Startansicht](assets/home-view.png){width="700" zoomable="yes"}

>[!TAB Adobe Commerce as a Cloud Service und Commerce Optimizer]

Bis zum Abschluss des Onboarding zeigt **[!UICONTROL Home]** **[!UICONTROL ACCS Onboarding Required]** an. Die Benachrichtigung ist verknüpft mit [Einrichten des Sandbox-Service](sandbox.md#sandbox-onboarding) (mit einem Test-PayPal-Verarbeitungskonto) oder mit [Aktivieren von Live-Zahlungen](production.md#enable-live-payments), wenn Sie bereits in einer anderen Umgebung getestet haben:

![ACCS-Onboarding für Zahlungsdienste erforderlich](assets/payment-services-home-accs-onboarding.png){width="700" zoomable="yes"}

Nach Abschluss des Onboardings (oder in einer bereits konfigurierten Instanz) zeigt **[!UICONTROL Home]** **[!UICONTROL Transactions]** mit **[!UICONTROL View Report]** für den tabellarischen Bericht sowie die Bereiche **[!UICONTROL Learn]** und **[!UICONTROL Help]** an:

![Zahlungsdienste-Startseite auf SaaS](assets/payment-services-home-saas.png){width="700" zoomable="yes"}

>[!ENDTABS]

In dieser Startansicht haben Sie Zugriff auf _Startseite_, _Informationen_ zu [!DNL Payment Services], auf die Konfiguration der Erweiterung _Einstellungen_ oder auf _Hilfe_. Verwenden Sie **[!UICONTROL View Report]** (SaaS) oder die **[!UICONTROL Orders]** und **[!UICONTROL Payouts]** Einstiegspunkte (Adobe Commerce in Cloud und On-Premise), um das Reporting zu öffnen. Siehe [Reporting](reporting.md).

>[!NOTE]
>
>In [!DNL Adobe Commerce as a Cloud Service] und [!DNL Adobe Commerce Optimizer] legt das [!DNL Payment Services] **Dashboard** nur **ausgewählte** Berichte offen: Sie erhalten den Bericht [Transaktionen](reporting.md) von **[!UICONTROL Home]** (siehe die SaaS-Tabelle unten). Die Bereiche **[!UICONTROL Orders]** und **[!UICONTROL Payouts]** auf der Startseite - sowie deren Diagramme und verknüpfte Berichte - gelten nur für Adobe Commerce in der Cloud und lokal ([PaaS](#home)). Einen Überblick über Cashflow-Berichte in verschiedenen Bereitstellungen finden Sie unter [Finanzberichte](financial-reporting.md).

## Startseite

[!BADGE Nur PaaS]{type=Informative url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."}

| Feld | Beschreibung |
|---|---|
| [!UICONTROL Orders] | Diese Berichte ermöglichen es Ihnen, den Zahlungsstatus Ihrer Bestellungen schnell anzuzeigen und mögliche Probleme zu identifizieren. |
| [!UICONTROL Payouts] | Die Auszahlungsberichte zeigen umfassende Auszahlungsinformationen auf einen Blick und ermöglichen Ihnen volle Transparenz in Bezug auf den Zahlungsbetrag, das verarbeitete Volumen und detaillierte Berichte auf Transaktionsebene für die finanzielle Abstimmung. |

[!BADGE Nur SaaS]{type=Positive url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce as a Cloud Service- und Adobe Commerce Optimizer-Projekte (von Adobe verwaltete SaaS-Infrastruktur)."}

| Feld | Beschreibung |
|---|---|
| [!UICONTROL Transactions] | Fasst den Transaktionsbericht zusammen, der Ihnen hilft, das Ergebnis bestimmter Transaktionen zu verstehen. Klicken Sie auf **[!UICONTROL View Report]**, um das Raster der Transaktionen zu öffnen (z. B. Bestell- und PayPal-Transaktions-IDs, Zahlungsmethode, Ergebnis und Antwort-Codes). Siehe [Berichtsansicht für Transaktionen](reporting.md#transactions-report-view). |

## Mehr erfahren

| Feld | Beschreibung |
|---|---|
| [!UICONTROL Read documentation] | Die neuesten Benutzer- und Entwicklerdokumente für [!DNL Payment Services] anzeigen. |
| [!UICONTROL How to onboard] | Hier finden Sie alles, was Sie zum Einrichten und Verwenden der Funktion [!DNL Payment Services] benötigen. |
| [!UICONTROL Understand financial reports] | Ausführliche Erläuterung der Berichte zur Cashflow-Verwaltung in [!DNL Payment Services]. |

## Hilfe

| Feld | Beschreibung |
|---|---|
| [!UICONTROL Visit help center] | Das [!DNL Adobe Commerce]-Hilfezentrum verfügt über Wissensdatenbankartikel zu [!DNL Payment Services]. |
| [!UICONTROL Get support] | Besuchen Sie das [!DNL Adobe Commerce]-Support-Portal, um Hilfe zu [!DNL Payment Services] zu erhalten. |

## Einstellungen

Klicken Sie in der Startansicht auf **[!UICONTROL Settings]**. Weitere Informationen finden Sie unter [[!DNL Payment Services] Konfiguration](configure-admin.md).

In der Fußzeile des Bereichs Zahlungsdienste werden **Zahlungsdienste** und **Zahlungsdienste-Dashboard**-Versionsbezeichnungen angezeigt, z. B. wenn Sie Details für den Support erfassen.
