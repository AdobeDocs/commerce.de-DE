---
title: Anreicherung der Produktdetailseite
description: Erfahren Sie, wie [!DNL Adobe Brand Visibility] Ihren verbundenen Katalog verwendet, um Produktdetails zu finden, die vor KI-Agenten verborgen sind, und um angereicherte Produktseiten am CDN-Edge bereitzustellen.
feature: Opportunities
autotag-review: '2026-05-15T17:46:41.487Z'
TQID: 'https://experienceleague.adobe.com/l4hTGNNg1NW40ceI00P41KZBSGcqmr-t1RWM-NXtRV4'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 0%
---

# Anreicherung der Produktdetailseite

Die Opportunity der Produktdetailseite (PDP)-Anreicherung findet Produktseiten, auf denen KI-Agenten nicht auf alle Produktdetails zugreifen können, die in Ihrem verbundenen Katalog verfügbar sind. Er vergleicht die Storefront-Inhalte, die KI-Agenten lesen können, mit Ihren Katalogdaten und Oberflächen, auf denen Attribute, Varianten und Produktmerkmale fehlen.

Wenn Sie eine PDP-Optimierung bereitstellen, wird sie über [Optimieren bei Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview) am CDN-Edge bereitgestellt und nur für KI-Agenten bereitgestellt. Kundinnen und Kunden sehen Ihre Seiten unverändert und Ihr Katalog, Ihr Storefront-Code und Ihr Commerce-Backend werden nicht geändert.

Die PDP-Anreicherung funktioniert für jede [Katalogquelle](../overview.md#supported-sources) auf die gleiche Weise.

Informationen zur Überprüfung und Bereitstellung von Vorschlägen finden Sie unter [Produktdetailseiten anreichern](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-detail-pages) in der [!DNL Adobe Brand Visibility]-Dokumentation.

## Überprüfen einer bereitgestellten Optimierung {#verify}

1. Öffnen Sie in [!DNL Adobe Brand Visibility] die Opportunity und wechseln Sie zu **[!UICONTROL Fixed Suggestions]**.
1. Suchen Sie die Seite mit dem Status **[!UICONTROL Optimized]** und klicken Sie auf **[!UICONTROL View Live]**.
1. Überprüfen Sie die Produktseite, die zum Einkäufer zeigt, um sicherzustellen, dass sie unverändert ist.

<!-- TBD (SME): Confirm what View Live shows (the AI-agent version of the page?), and whether there is a recommended way to check the AI-facing response directly. -->

## Rollback und Optimierung {#rollback}

Die Optimierung in [!DNL Adobe Brand Visibility] zurücksetzen. Die Bereitstellung der angereicherten Version wird eingestellt, und die KI-Agenten erhalten die Originalseite.
