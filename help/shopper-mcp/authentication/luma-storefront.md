---
title: Vorbereiten der Anmeldeseite der Luma-Storefront
description: Kunden können sich mit einer Anmeldeseite von [!DNL Adobe Commerce] und einem Einverständnisbildschirm für KI-Agenten an einer Luma-Storefront anmelden.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 0%
---

# Konfigurieren der Anmeldung für eine Luma-Storefront

[!BADGE Nur PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."}

An einer Luma-Storefront meldet sich der Erstkäufer auf einer [!DNL Adobe Commerce]-Seite an, daher wird für die Anmeldung die [!DNL Adobe Commerce]-Kundensitzung verwendet:

1. Behalten Sie in den [Storefront-Einstellungen](../authentication.md#storefront-settings) die vorgeschlagene **[!UICONTROL Sign-in URL]**, die native Anmeldeseite (`customer/account/login`) bei oder geben Sie eine andere Anmeldeseite Ihrer Luma-Storefront ein. Die Seite muss den Erstkäufer bei der [!DNL Adobe Commerce]-Kundensitzung anmelden.

1. Nach der Anmeldung kehrt der Käufer zur Autorisierungsanfrage zurück und genehmigt den angeforderten Zugriff auf einem Einverständnisbildschirm. Der Einverständnisbildschirm wird für Bereiche, die der Käufer bereits für den Client genehmigt hat, nicht mehr angezeigt.

## Nächster Schritt {#next-step}

Kehren Sie zu [Einrichten der Shopper-Authentifizierung](../authentication.md#activate) und Aktivieren der Shopper-MCP.
