---
title: Service-Handbücher - Startseite
description: Hier finden Sie die Dokumentation zu Adobe Commerce-Services für Produkterkennung, Zahlungen, Datensynchronisierung und Integrationen. Verfügbarkeits- und Einrichtungshandbücher lesen
recommendations: noCatalog
exl-id: 507af1fa-9f3e-41bc-9aaf-cd89839aae0b
TQID: https://experienceleague.adobe.com/zKL5fNTECsNOKZfEl7OUSYHTo-wrh81z3-C7wB1SoWM
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: ae62cf09-5996-4921-bda8-fbe67b62e470
    internal-label: Storefront configuration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: da3860b0-d637-47df-bef0-273751180266
    internal-label: Digital asset management
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
last-update: 2026-12-01
source-git-commit: eed8a5159edc3878885a5366985b24ef72a0d448
workflow-type: tm+mt
source-wordcount: '1522'
ht-degree: 0%
---
# Adobe Commerce Services-Handbücher

Adobe Commerce-Services bieten zusammensetzbare Funktionen, die Storefront-Erlebnisse erweitern, Adobe und Lösungen von Drittanbietern verbinden und die Verwaltung von Commerce-Daten unterstützen.


>[!NOTE]
>
>Die Verfügbarkeits-, Einrichtungs- und Erweiterungsoptionen für Adobe Commerce Services variieren je nach Commerce-Bereitstellungsmodell und -Service. Die genauesten Informationen finden Sie immer im Service-spezifischen Handbuch .

## Wie stellt Commerce eine Verbindung zu -Services her?

Für Services, die dies erfordern, verbindet der [Commerce Services Connector](https://experienceleague.adobe.com/de/docs/commerce/user-guides/integration-services/saas) eine Commerce-Instanz mithilfe von API-Schlüsseln und einem SaaS-Datenspeicher mit unterstützten Services. Die Schritte für die Verbindung und Datensynchronisation hängen vom Bereitstellungsmodell und vom Service ab.

Wenn der Commerce Services-Connector konfiguriert ist, haben Sie Zugriff auf die folgenden Funktionen:

* **Storefront-Services** - KI-gestützte Funktionen für Produkterkennung, Empfehlungen und Zahlungen
* **Integrations-Services** - Verbindungen zu Adobe Experience Platform, AEM Assets und anderen Adobe-Lösungen

Diese Services helfen Ihnen, die Konversionen zu steigern, personalisierte Erlebnisse bereitzustellen und Ihre Commerce-Daten im gesamten Adobe-Ökosystem besser zu nutzen.

![Dienstebene](./assets/services-layer.png)

>[!NOTE]
>
>Adobe empfiehlt ein Upgrade auf die neueste unterstützte Version aller Commerce-Services. Siehe [Versionshinweise](release-notes-all.md).

## Verfügbare Services

In der folgenden Liste werden Services nach Funktion gruppiert. Verfügbarkeit, Lizenzierung und Einrichtung können zwischen PaaS und SaaS unterschiedlich sein und sich je nach Service-Version ändern. Befolgen Sie die Kennzeichnungen und Voraussetzungen für das Bereitstellungsmodell in jedem verknüpften Handbuch.

>[!BEGINTABS]

>[!TAB Storefront-Services]

Storefront-Services sind eine Gruppe von KI-gestützten Funktionen, die die Produkterkennung optimieren, Kundeninteraktionen personalisieren und die Zahlungsverarbeitung optimieren, um Interaktion und Konversionen zu steigern. Mit Storefront-Services können Sie das Einkaufserlebnis verbessern und das Geschäftswachstum ankurbeln.

<table style="table-layout:fixed">
<tr style="border: 0;">
   <td valign="top">
      <a href="../catalog-service/overview.md">
      <img alt="Katalogdaten für verbundene Services" src="../assets/icons/DataBook.svg" width="40">
      </a>
      <div>
         <a href="../catalog-service/overview.md">
         <strong>Katalog-Service</strong>
         </a>
      </div>
      <p>
         <em>Bieten Sie Ihren Kundinnen und Kunden ein optimiertes Produkterlebnis und steigern Sie gleichzeitig die Leistung, die Skalierbarkeit und die Konversionen.</em>
      </p>
   </td>
   <td valign="top">
      <a href="../live-search/overview.md">
      <img alt="Suche" src="../assets/icons/Magnify.svg" width="40">
      </a>
      <div>
         <a href="../live-search/overview.md">
         <strong>[!DNL Live Search]</strong>
         </a>
      </div>
      <p>
         <em>Implementieren Sie dieses KI-gestützte Suchtool, das intelligentere, schnellere und relevantere Ergebnisse für B2C-Käufer liefert.</em>
      </p>
   </td>
   <td valign="top">
      <a href="../product-recommendations/overview.md">
      <img alt="Daumen hoch" src="../assets/icons/ThumbUp.svg" width="40">
      </a>
      <div>
         <a href="../product-recommendations/overview.md">
         <strong>Produktempfehlungen</strong>
         </a>
      </div>
      <p>
         <em>Fügen Sie KI-gestützte Empfehlungen hinzu, die auf dem Käuferverhalten, beliebten Trends, Produktähnlichkeit und mehr basieren.</em>
      </p>
   </td>
   <td valign="top">
      <a href="../payment-services/guide-overview.md">
      <img alt="Kreditkartenzahlungen" src="../assets/icons/CreditCard.svg" width="40">
      </a>
      <div>
         <a href="../payment-services/guide-overview.md">
         <strong>Zahlungs-Services</strong>
         </a>
      </div>
      <p>
         <em>Fördern Sie die Kundenzufriedenheit mit verschiedenen Zahlungsmethoden, einschließlich zinsfreier Raten, und optimierten Ansichten der Zahlungsverarbeitung, Bestellungen und Rechnungen.</em>
      </p>
   </td>
</tr>
</table>

>[!NOTE]
>
>
>Adobe Commerce Optimizer bietet native Katalog- und Merchandising-Funktionen, anstatt die separaten Live Search-, Katalog-Service- und Produktempfehlungs-Services zu verwenden. Siehe [Was ist Adobe Commerce Optimizer?](../optimizer/overview.md)
>
>Bei Adobe Commerce-Bereitstellungen, die mit Optimizer integriert sind, übernimmt der Adobe Commerce Optimizer-Connector die Katalog- und Preissynchronisierung, ohne dass für diese Synchronisierung der Commerce Services-Connector erforderlich ist. Für andere Integrationen wie [Zahlungs-Services](../payment-services/compatibility.md) und [Datenverbindung](../data-connection/connect-data.md#configure-the-commerce-services-connector) ist weiterhin der Commerce Services Connector erforderlich. Siehe [Einrichten des Connectors für Adobe Commerce](https://experienceleague.adobe.com/de/docs/commerce/aco-optimizer-connector/get-started/get-started).

>[!TAB Integrations-Services]

Integrations-Services beziehen sich auf Funktionen, die Ihre Commerce-Instanz mit anderen Produkten oder Services in Adobe verbinden.

<table style="table-layout:fixed">
<tr style="border: 0;">
   <td valign="top">
      <a href="../data-connection/overview.md">
      <img alt="Übertragen von Daten an Platform" src="../assets/icons/TransferToPlatform.svg" width="40">
      </a>
      <div>
         <a href="../data-connection/overview.md">
         <strong>[!DNL Data Connection]</strong>
         </a>
      </div>
      <p>
         <em>Nutzen Sie die Verbindung zwischen Adobe Commerce und Adobe Experience Platform Edge, um Commerce-Daten für andere Adobe Experience Cloud-Produkte wie Adobe Analytics und Adobe Target zu verwenden.</em>
      </p>
   </td>
   <td valign="top">
      <a href="../aem-assets-integration/overview.md">
      <img alt="Visuell" src="../assets/icons/images.svg" width="40">
      </a>
      <div>
          <a href="../aem-assets-integration/overview.md">
         <strong>AEM Assets-Integration</strong>
         </a>
      </div>
      <p>
         <em>Vereinfachen Sie die Verwaltung digitaler Assets mithilfe eines Systems, das für die Verwaltung von Rich-Media-Inhalten mit Adobe Experience Manager integriert ist.</em>
      </p>
   </td>
   <td valign="top">
      <a href="../app-management/overview.md">
      <img alt="App-Verwaltung" src="../assets/icons/DataSetting.svg" width="40">
      </a>
      <div>
         <a href="../app-management/overview.md">
         <strong>App-Verwaltung</strong>
         </a>
      </div>
      <p>
         <em>Verknüpfen, konfigurieren und verwalten Sie App Builder-Anwendungen mit Ihrer Commerce-Instanz über die Admin-Benutzeroberfläche.</em>
      </p>
   </td>
</tr>
</table>

>[!TAB Daten-Tools]

Mit Daten-Tools können Sie den Informationsfluss zwischen Ihrer Commerce-Instanz und Connected Services verwalten und optimieren. Diese Tools gewährleisten eine effiziente Datensynchronisation, überwachen Synchronisierungsvorgänge und verbessern die Leistung durch Abladung ressourcenintensiver Prozesse. Ihre Verfügbarkeit und ihr Verhalten variieren je nach Service und Bereitstellungsmodell. Lesen Sie das jeweilige Handbuch, um Anweisungen zur Einrichtung, Synchronisierung, Überwachung der Synchronisierungsvorgänge und Leistungsdetails zu erhalten.

<table style="table-layout:fixed">
<tr style="border: 0;">
   <td valign="top">
       <a href="../data-export/overview.md">
      <img alt="Verwaltung von SaaS-Datenexport-Feeds" src="../assets/icons/FeedManagement.svg" width="40">
      </a>
      <div>
         <a href="../data-export/overview.md">
         <strong>[!DNL SaaS Data Export]</strong>
         </a>
      </div>
      <p>
         <em>Synchronisieren Sie automatisch Katalog-, Auftrags- und Inventardaten von Adobe Commerce mit Connected Services. Verwenden Sie Commerce-CLI-Befehle oder das <strong>Data Management Dashboard</strong>, um die Synchronisierungsverarbeitung zu verwalten.</em>
      </p>
   </td>
   <td valign="top">
      <a href="../price-index/price-indexing.md">
      <img alt="Produktpreise Futtermittel" src="../assets/icons/Feed.svg" width="40">
      </a>
      <div>
          <a href="../price-index/price-indexing.md">
         <strong>SaaS-Preisindizierer</strong>
         </a>
      </div>
      <p>
         <em>Optimieren Sie die Site-Performance, indem Sie ressourcenintensive Aufgaben wie Indexierung und Preisberechnung von der Commerce-Anwendung auf die Cloud-Infrastruktur von Adobe auslagern.</em>
      </p>
   </td>
   <td valign="top">
      <a href="https://experienceleague.adobe.com/de/docs/commerce-admin/systems/data-transfer/data-sync/data-dashboard" target="_blank">
      <img alt="Überwachen der Datensynchronisation" src="../assets/icons/Monitoring.svg" width="40">
      </a>
      <div>
          <a href="https://experienceleague.adobe.com/de/docs/commerce-admin/systems/data-transfer/data-sync/data-dashboard" target="_blank">
         <strong>Dashboard für das Daten-Management</strong>
         </a>
      </div>
      <p>
         <em>Verfolgen Sie ganz einfach die Commerce-Datensynchronisation und die Trigger-Resynchronisation über ein einheitliches Dashboard in Commerce Admin. Erhalten Sie wertvolle Einblicke in die Datenverfügbarkeit, damit Sie sie Ihren Kundinnen und Kunden rechtzeitig anzeigen können.</em>
      </p>
   </td>
</table>

>[!NOTE]
>
>Das Daten-Management-Dashboard ist für Commerce-Händler, die Product Recommendations v6.0.0, Live Search v4.1.0 oder Catalog Service v1.17 mit einer aktiven Lizenz verwenden, ohne zusätzliche Kosten verfügbar. Händler, die frühere Service-Versionen verwenden, können die [Katalogsynchronisierung](../landing/catalog-sync.md) verwenden, um die Datensynchronisierung zu verwalten und zu verfolgen.

>[!ENDTABS]

## Welche Probleme können mit Commerce Services gelöst werden?

Unabhängig davon, ob Sie Ihr Unternehmen skalieren, Kundenerlebnisse verbessern oder datengestützte Entscheidungen treffen möchten, bietet Adobe Commerce Services Lösungen für gängige Commerce-Herausforderungen:

| Problem | Challenge | Lösung |
|---------|-----------|----------|
| Produkterkennung und -konvertierung verbessern | Die Kunden können nicht finden, wonach sie suchen, was zu hohen Absprungraten und Umsatzeinbußen führt. | Verwenden Sie die [Live-Suche](../live-search/overview.md) und [Produktempfehlungen](../product-recommendations/overview.md), um eine KI-gestützte Suche mit Tippfehler-Toleranz, sofortigen Suchergebnissen nach eigener Eingabe, dynamischer Facettierung und personalisierten Produktempfehlungen auf der Grundlage des Echtzeit-Käuferverhaltens bereitzustellen. |
| Erstellen personalisierter Omni-Channel-Erlebnisse | Ihre Commerce-Daten sind isoliert, sodass Sie keine personalisierten Erlebnisse kanalübergreifend bereitstellen können. | Verwenden Sie [Datenverbindung](../data-connection/overview.md), um Verhaltens-, Transaktions- und Profildaten an Adobe Experience Platform zu senden. Erstellen Sie anspruchsvolle Kundensegmente, erstellen Sie Kampagnen mit Transaktionsabbruch, sprechen Sie Lookalike-Zielgruppen an und analysieren Sie saisonale Trends auf Ihrem gesamten Kunden-Journey. |
| Optimierung der Verwaltung digitaler Assets | Die Verwaltung von Produkt-Images und Rich-Media-Inhalten über mehrere Systeme hinweg ist zeitaufwendig und fehleranfällig. | Die [AEM Assets-Integration](../aem-assets-integration/overview.md) bietet zentralisiertes Asset-Management, indem sie Adobe Commerce mit einem Adobe Experience Manager Assets-Projekt verbindet, Workflows vereinfacht und konsistente Markenerlebnisse an allen Berührungspunkten sicherstellt. |
| Optimieren der Zahlungsverarbeitung | Begrenzte Zahlungsoptionen und schlechte Zahlungserfahrungen schaden der Kundenzufriedenheit und der Konversion. | [Zahlungs-Services](../payment-services/guide-overview.md) bietet mehrere Zahlungsmethoden, einschließlich zinsfreier Raten, mit einem einheitlichen Dashboard zur Verwaltung von Zahlungen, Bestellungen und Rechnungen. |
| Datensynchronisierung skaliert verwalten | Die ressourcenintensive Indizierung verlangsamt Ihre Site, und Sie können Probleme bei der Datensynchronisation nicht einfach verfolgen. | [SaaS-Datenexport](../data-export/overview.md), [SaaS-Preisindizierer](../price-index/price-indexing.md) und das [Data Management Dashboard](https://experienceleague.adobe.com/de/docs/commerce-admin/systems/data-transfer/data-sync/data-dashboard) synchronisieren automatisch Katalog-, Auftrags- und Bestandsdaten, entlasten Preisberechnungen auf die Cloud-Infrastruktur von Adobe und bieten Echtzeiteinblicke in den Synchronisierungsstatus. |
| Verlorene Kunden zurückgewinnen und Renditen reduzieren | Hohe Kundenabwanderungs- und Produktrenditen wirken sich negativ auf die Rentabilität aus. | Kombinieren Sie [Datenverbindung](../data-connection/overview.md) mit Adobe Journey Optimizer und Real-Time CDP, um Rückgabemuster zu identifizieren, Win-Back-Kampagnen zu erstellen, Kundinnen und Kunden nach Verhalten zu segmentieren und personalisierte Rückgewinnungskampagnen über E-Mail und SMS zu senden. |
| Treffen von datengesteuerten Merchandising-Entscheidungen | Sie sind sich nicht sicher, welche Produkte beworben werden sollen und wann Werbeaktionen durchgeführt werden sollen. | [Live Search](../live-search/overview.md) bietet Suchleistungseinblicke und Merchandising-Tools, um auf Schlüsselmetriken zuzugreifen, Suchbegriffe zu analysieren und intelligente Merchandising-Regeln zu verwenden, um Produkte basierend auf echtem Kundenverhalten und Geschäftszielen zu fördern oder zu begraben. |
| Einhaltung sensibler Daten | Sie müssen vertrauliche Kundendaten verarbeiten und gleichzeitig die HIPAA-Konformität gewährleisten. | [Datenverbindung](../data-connection/overview.md) ist HIPAA-fähig, sodass Sie Backoffice-Daten mit Experience Platform teilen können, ohne die Einhaltung von Vorschriften zu beeinträchtigen und Datenschutzanfragen systematisch zu verarbeiten. |

## So arbeiten Commerce Services zusammen

Adobe Commerce Services basieren auf einer einheitlichen Plattform und können kombiniert werden, um verbundene Storefront-, Merchandising-, Zahlungs-, Asset- und Kundendaten-Workflows zu unterstützen. Wenn Sie mehrere -Services verwenden, profitieren Sie von folgenden Vorteilen:

* **Einheitliche Daten-Pipeline** - Produkt-, Preis- und Inventardaten werden automatisch über alle Services hinweg synchronisiert, sodass keine doppelte Dateneingabe oder benutzerdefinierte Integrationen mehr erforderlich sind.
* **Echtzeit-Personalisierung** - Das Kundenverhalten bei Suche, Browsen und Käufen ermöglicht intelligente Empfehlungen und eine Rangfolge in der gesamten Storefront.
* **Konsistente Storefront-Integration** - Unabhängig davon, ob Sie Commerce Storefront mit Edge Delivery Services-, PWA Studio- oder Headless-Implementierungen verwenden, können Sie auf Dropdown-Menüs und APIs zugreifen, um Commerce-Erlebnisse konsistent über alle Plattformen hinweg bereitzustellen.
* **Unterstützung für mehrere Stores und mehrere Sprachen** - Alle Services berücksichtigen automatisch Ihre Store-Ansichten, Kundensegmente und B2B-Katalogkonfigurationen ohne zusätzliche Einrichtung.
* **Umfangreiche Produktvisualisierungen** - Bei der Integration mit AEM Assets werden optimierte Produktbilder konsistent in allen Suchergebnissen, Produktseiten und Empfehlungen angezeigt.
* **Verbundene Kundendaten** - Verwenden Sie die Datenverbindung, um das Einkaufsverhalten für Adobe Experience Platform, Real-Time CDP und Journey Optimizer freizugeben und so eine kanalübergreifende Personalisierung und Kampagnenoptimierung zu ermöglichen.

Wenn beispielsweise ein Käufer mithilfe der Live Search nach einem Produkt sucht, es nach der Anzeige einer Produktempfehlung in den Warenkorb legt und den Kauf mit Payment Services abschließt, fließt all diese Aktivitäten nahtlos durch die einheitliche Daten-Pipeline. Diese Verhaltensdaten ermöglichen dann bessere Suchergebnisse und relevantere Empfehlungen für zukünftige Käufer.

>[!NOTE]
>
>Um die Freigabe von Verhaltensdaten mit Adobe Experience Platform zu aktivieren, konfigurieren Sie die Ereignisdatenerfassung in der Datenverbindung. Einrichtungsanweisungen finden Sie unter Datenerfassung für [Datenverbindung](../data-connection/connect-data.md#data-collection).

Jeder Service kann unabhängig verwendet werden, aber durch die Kombination entsteht ein intelligenteres und personalisierteres Einkaufserlebnis.

{{$include /help/_includes/templated/whats-new.md}}

<!-- Last updated from includes: 2026-05-22 20:54:53 -->
