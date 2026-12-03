---
title: Vorbereiten der Anmeldeseite der Commerce-Storefront
description: Fügen Sie die OAuth 2.0-Übergabe für KI-Agenten zu den Anmelde- und Kontoblöcken der Commerce-Storefront powered by [!DNL Edge Delivery Services] hinzu.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 0%
---

# Vorbereiten der Anmeldeseite der Commerce-Storefront

Auf der Anmeldeseite sendet der Agent den Einkäufer. Die Seite empfängt die OAuth 2.0-Anfrageparameter (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) in ihrer Abfragezeichenfolge.

Auf der Commerce-Storefront mit [!DNL Edge Delivery Services] wird die OAuth 2.0-Übergabe in den Blöcken `commerce-login` und `commerce-create-account` ausgeführt. Wenn Ihre Storefront auf dem [Commerce-Textbaustein](https://github.com/hlxsites/aem-boilerplate-commerce/tree/agentcom-2491) erstellt wurde, folgen Sie [Anmelden oder erstellen Sie ein Konto für KI-Agenten mit OAuth 2.0](https://experienceleague.adobe.com/en/tools/commerce-storefront/how-tos/sign-in-or-create-account-for-ai-agents/), um diese Bausteine zu aktualisieren.

## Nächster Schritt {#next-step}

Kehren Sie zu [Einrichten der Shopper-Authentifizierung](../authentication.md#activate) und Aktivieren der Shopper-MCP.
