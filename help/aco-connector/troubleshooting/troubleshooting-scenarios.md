---
title: Fehlerbehebungsszenarien für [!DNL Adobe Commerce Optimizer Connector]
description: Diagnostizieren und beheben Sie unerwartetes Verhalten in [!DNL Adobe Commerce Optimizer Connector], das durch eine falsche Konfiguration oder Interpretation von Synchronisierungsergebnissen verursacht wurde.
autotag-review: '2026-06-17T15:08:59.000Z'
role: Admin, Developer
feature: Integration, Configuration
badgePaas: label="Nur PaaS" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
subfeature_v2:
  - id: a40ebd6b-b542-4432-a730-1803ef74518d
    internal-label: Data Transfer
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 012ab087be50faf10a24cae58a9adc4b46ef7a08
workflow-type: tm+mt
source-wordcount: '703'
ht-degree: 0%
---

# Fehlerbehebungsszenarien für [!DNL Adobe Commerce Optimizer Connector]

Auf dieser Seite werden Verhaltensweisen beschrieben, die Sie bei der Arbeit mit den [!DNL Adobe Commerce Optimizer Connector] beobachten können und die normalerweise durch eine falsche Konfiguration oder Interpretation der Synchronisierungsergebnisse verursacht werden. Verwenden Sie die folgenden Beschreibungen, um die Grundursache zu identifizieren und die entsprechende Lösung anzuwenden.

## Der Feedstatus zeigt „Erfolg“ an, aber die Daten sind in [!DNL Adobe Commerce Optimizer] nicht sichtbar

**Problem:** Die Seite **[!UICONTROL Data Feed Sync Status]** meldet eine erfolgreiche Synchronisierung, aber Produkte, Preise usw. werden in [!DNL Adobe Commerce Optimizer] nicht wie erwartet angezeigt.

**Ursache:** Ein erfolgreicher Feed-Status bedeutet, dass die Daten vom Aufnahme-Endpunkt akzeptiert wurden und nicht, dass die Weiterleitung an [!DNL Adobe Commerce Optimizer] abgeschlossen ist. Nicht zwischengespeicherte Abfragen spiegeln Aktualisierungen in der Regel innerhalb von 3 Minuten wider. Es kann bis zu 20 Minuten dauern, bis über eine Storefront oder einen CDN-Cache bereitgestellte Änderungen angezeigt werden.

**Lösung:**

- Warten Sie bis zu 20 Minuten für die Übertragung und für das Aktualisieren eines Storefront- oder CDN-Cache und laden Sie dann die Ansicht [!DNL Adobe Commerce Optimizer] neu. Nicht zwischengespeicherte Abfragen werden in der Regel innerhalb von 3 Minuten aktualisiert. Wenn die Daten nach 20 Minuten noch fehlen, fahren Sie mit den unten stehenden Prüfungen fort und öffnen Sie ein Support-Ticket, falls das Problem nicht behoben wurde.
- Vergewissern Sie sich, dass die in [!DNL Adobe Commerce] konfigurierte Mandanten-ID mit der [!DNL Commerce Optimizer]-Umgebung übereinstimmt, die Sie überprüfen.
- Überprüfen Sie, ob die richtige [Katalogquelle](../../optimizer/setup/catalog-sources.md) (Shop-Ansicht-Code) oder das richtige Preisbuch in [!DNL Commerce Optimizer] ausgewählt ist.

## Produkte fehlen im exportierten Katalog

**Problem:** Einige Produkte werden nach einer vollständigen Katalogsynchronisierung nicht in [!DNL Adobe Commerce Optimizer] angezeigt.

**Ursache:** Wenn die Validierung von Produkten beim Export fehlschlägt, werden sie nicht synchronisiert. Produkte, die deaktiviert oder im Katalog nicht sichtbar sind, werden von der Produkt-API nicht zurückgegeben.

**Lösung:**

- Vergewissern Sie sich, dass die betroffenen Produkte der Website zugewiesen sind und die Store-Ansicht als Katalogquelle verwendet wird.
- Vergewissern Sie sich, dass die Produkte aktiviert sind und auf eine Sichtbarkeit eingestellt sind, die Kataloglisten enthält.
- Überprüfen Sie die Fehlerdetails pro Element für den Katalog-Feed in **[!UICONTROL System]** > **[!UICONTROL Data Transfer]** > **[!UICONTROL Data Feed Sync Status]**.

## Preise sind falsch oder fehlen in [!DNL Adobe Commerce Optimizer]

**Problem:** Produkte erscheinen in [!DNL Adobe Commerce Optimizer], zeigen aber keinen Preis an, der mit [Produkten zurückgegeben wurde, die GraphQL-Abfrage](https://developer.adobe.com/commerce/services/reference/graphql/#products){target="_blank"}, oder der Preis stimmt nicht mit dem überein, was in [!DNL Adobe Commerce] konfiguriert ist.

**Ursache:** Der Preisbuchfeed verwendet einen Bereich, der einer bestimmten Website und Kundengruppe zugeordnet ist. Eine falsche Konfiguration der [Katalogansicht](../../optimizer/setup/catalog-view.md) kann zu fehlenden oder falschen Preisen führen.

**Lösung:**

- Stellen Sie sicher, dass die Website in der Exportkonfiguration des Connectors für die Synchronisierung konfiguriert ist. Siehe [Anpassen der Datenexportkonfiguration](../get-started.md#customize-the-commerce-scopes-export-configuration).
- Vergewissern Sie sich, dass die in [!DNL Commerce Optimizer] verwendete Preisbuch-ID in der Konfiguration [Katalogansicht](../../optimizer/setup/catalog-view.md){target="_blank"} vorhanden ist, die zur Durchführung der Produktabfrage verwendet wird.

## Storefront-Anfragen geben einen Fehler „Zugriff verweigert“ zurück oder Katalogdaten verschwinden vollständig

**Problem:** Anfragen an die Merchandising-API für eine Katalogansicht, die zuvor zurückgegebene Daten zurückgegeben hat, schlagen jetzt mit einem `access-key-invalid` Fehler fehl oder eine funktionierende Storefront zeigt keine Katalogdaten mehr an.

**Ursache:** Für die Katalogansicht ist [Katalogschutz](../../optimizer/setup/private-catalog-view.md) aktiviert, und entweder fehlt der Anfrage die erforderliche `AC-Catalog-View-Access-Token`-Kopfzeile oder alle der Ansicht zugewiesenen eingeschränkten Zugriffsschlüssel sind abgelaufen. Das [!DNL Adobe Commerce Optimizer Connector] erstellt, weist eingeschränkte Zugriffsschlüssel nicht automatisch zu und dreht sie nicht. Die Schlüsselverwaltung wird vollständig von Ihrer Client-Anwendung übernommen.

**Lösung:**

- Vergewissern Sie sich, dass der Katalogansicht weiterhin mindestens ein nicht abgelaufener [eingeschränkter Zugriffsschlüssel](../../optimizer/setup/restricted-access-keys.md) zugewiesen ist, und drehen Sie ihn bei Bedarf oder fügen Sie einen Schlüssel hinzu.
- Überprüfen Sie, ob die Storefront oder der Client bei jeder Anfrage eine gültige signierte `AC-Catalog-View-Access-Token`-Kopfzeile sendet. Siehe [Private Katalogansichten](../../optimizer/setup/private-catalog-view.md).

## Daten in [!DNL Adobe Commerce Optimizer] werden nach der Synchronisierung überschrieben oder unerwartet geändert

**Problem:** Datenänderungen, die von einem externen System (z. B. einem PIM oder ERP) direkt in [!DNL Adobe Commerce Optimizer] angewendet werden, gehen verloren oder werden zurückgesetzt, nachdem der Connector eine Synchronisierung ausgeführt hat.

**Ursache:** Wenn andere Systeme als [!DNL Adobe Commerce] direkt in [!DNL Adobe Commerce Optimizer] schreiben, z. B. ein PIM oder ein anderes externes System, können Datenkonflikte auftreten. Der Connector synchronisiert Daten *unidirektional* von [!DNL Adobe Commerce] nach [!DNL Adobe Commerce Optimizer] und synchronisiert keine Änderungen zurück nach [!DNL Adobe Commerce]. Daher werden die direkt in [!DNL Adobe Commerce Optimizer] geschriebenen Daten nicht in [!DNL Adobe Commerce] angezeigt und können bei einer späteren Synchronisierung überschrieben werden.


**Lösung:**

Anstatt Katalogänderungen direkt in [!DNL Adobe Commerce Optimizer] zu schreiben, verwenden Sie [Katalogebenen](../../optimizer/setup/catalog-layer.md){target="_blank"}, um Änderungen außerhalb von [!DNL Adobe Commerce] anzuwenden. Katalogebenen ermöglichen es externen Systemen, Katalogdaten innerhalb von [!DNL Adobe Commerce Optimizer] anzureichern oder zu überschreiben, ohne dass es zu Konflikten mit der Connector-Synchronisierung kommt.

## Fehlerbehebungsszenarien für häufige [!DNL SaaS Data Export] Probleme

Probleme im Zusammenhang mit dem zugrunde liegenden [!DNL SaaS Data Export], die sich auf den Connector auswirken können, finden Sie unter [Fehlerbehebungsszenarien für [!DNL SaaS Data Export]](../../data-export/troubleshooting/troubleshooting-scenarios.md).
