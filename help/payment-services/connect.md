---
title: Instanz verbinden
description: Verbinden Sie Ihre Commerce-Instanz mit einem API-Schlüssel und einem privaten Schlüssel und geben Sie den Datenspeicher in der Konfiguration an.
exl-id: 5038fd31-bac5-419e-a172-66919a9b5272
feature: Payments, Checkout, Configuration, Paas
badgePaas: label="Nur PaaS" type="Informative" url="https://experienceleague.adobe.com/de/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."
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
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '710'
ht-degree: 0%
---

# Instanz verbinden

Sie verbinden Ihre Commerce-Instanz mithilfe eines API-Schlüssels und eines privaten Schlüssels und geben den Datenspeicher in der Konfiguration mithilfe des [Commerce Services Connectors](../landing/saas.md) an. **Sie richten diese Verbindung nur einmal ein.**

>[!VIDEO](https://video.tv.adobe.com/v/3448026?captions=ger)

>[!INFO]
>
> Weitere Informationen finden Sie in unserem Video zum [[!DNL Adobe Commerce] Services-Connector](https://experienceleague.adobe.com/de/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector).

* Wenn Sie *bereits eine Verbindung mit Ihrer Instanz hergestellt haben*, indem Sie Ihre API-Anmeldeinformationen abrufen und verwenden und Commerce Services konfigurieren, können Sie [mit dem Einrichten Ihrer Test-Sandbox](sandbox.md) fortfahren.
* Wenn Sie weiterhin *Ihre Instanz verbinden müssen*, lesen Sie die Informationen in diesem Thema über [Abrufen von API-Anmeldeinformationen](#obtain-api-credentials) und [Konfigurieren von Commerce Services](#configure-commerce-services).
* Wenn Sie sich nicht sicher sind *ob Ihre Instanz verbunden ist*, navigieren Sie zu **System** > Services > **Commerce Services Connector** und zeigen Sie die öffentlichen und privaten API-Schlüsselwerte in den Abschnitten [!UICONTROL Sandbox Keys] und [!UICONTROL Production Keys] sowie die Felder *Projekt* und *Datenraum* im Abschnitt [!UICONTROL SaaS Identifier] an. Wenn diese Werte vorhanden sind, ist Ihre Instanz verbunden.

>[!NOTE]
>
>Alle für Payment Services berechtigten Händler können einen Produktionsdatenbereich und zwei Testdatenbereiche nutzen.

## Abrufen von API-Anmeldeinformationen

Um einen Commerce SaaS-Service zu nutzen, müssen Sie die API-Schlüssel Ihrer Instanz (einen öffentlichen Commerce-API-Schlüssel und einen privaten Schlüssel) sowohl für die Sandbox als auch für die Produktion verwenden, die in Ihrem [Dashboard meines Kontos](https://account.magento.com/customer/account/login) erstellt und verwaltet werden. [Das Schlüsselpaar](https://experienceleague.adobe.com/de/docs/commerce-admin/config/services/saas) kann für ein Commerce-Konto erstellt werden - eines für Sandbox und eines für die Produktion. Es kann jedoch jeweils nur ein Schlüsselpaar aktiv verwendet werden.

>[!NOTE]
>
>Benötigen Sie Hilfe beim Zugriff auf Ihr [!UICONTROL My Account]-Dashboard? Siehe [Commerce-Konto erstellen](https://experienceleague.adobe.com/de/docs/commerce-admin/start/commerce-account/commerce-account-create).

Nach der Erstellung ist ein öffentlicher API-Schlüssel immer in Ihrem My Account Dashboard verfügbar. Sie kann bei Bedarf kopiert oder gelöscht werden. Der private API-Schlüssel wird sichtbar, wenn Sie einen öffentlichen API-Schlüssel für die Sandbox oder die Produktion erstellen. Er steht nur zum Kopieren oder Speichern im daraufhin angezeigten Dialogfeld zur Verfügung und kann später nicht mehr aufgerufen werden.

Ein bestimmtes API-Schlüsselpaar gilt für alle Commerce-Services in einer Umgebung. Wenn Sie also bereits Commerce-Services für Ihre Instanz konfiguriert haben, ist Ihr API-Schlüsselpaar bereits im Commerce Services Connector vorhanden.

Wenn Ihr API-Schlüssel verloren geht, muss ein neues API-Schlüsselpaar [generiert](../landing/saas.md#genapikey) und [auf die Commerce Services Connector-Konfiguration in Admin angewendet](../landing/saas.md#createsaasenv) werden. Wenn die falschen Schlüssel konfiguriert sind oder keine in der Konfiguration vorhanden sind, wird in Payment Services ein Fehlerdialogfeld angezeigt, das Sie darüber informiert, dass das Konto nicht verifiziert wurde.

Hier finden Sie eine [Liste der verfügbaren Commerce-Services, die die API verwenden](../landing/saas.md#availableservices).

Informationen zum Generieren eines API-Schlüssels für Sandbox- oder Produktionsumgebungen finden Sie unter [Anmeldeinformationen](../landing/saas.md#apikey).

>[!IMPORTANT]
>
>Es wird empfohlen, kein API-Schlüsselpaar *neu zu generieren und* die SaaS-Kennung und/oder den Datenspeicher in einer aktiven Produktionsinstanz zu ändern. Sie verlieren Daten für Ihre Instanz, wenn sie geändert werden.

## Konfigurieren von Commerce Services

Derselbe API-Schlüssel kann instanzenübergreifend verwendet werden, aber jede Instanz muss über einen eigenen [SaaS-Datenspeicher](../landing/saas.md#saasenv) verfügen.

>[!NOTE]
>
>Händler müssen für ihre Zahlungsansprüche dieselben Schlüssel verwenden, die für die MageID generiert wurden.

Nachdem Sie Ihre Anmeldedaten erhalten haben, können Sie Ihr SaaS-Projekt und Ihren SaaS-Datenspeicher konfigurieren.

1. Navigieren Sie in der Seitenleiste _Admin_ zu **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]**.
1. Klicken Sie auf **[!UICONTROL Configure Commerce Services]**.

   Diese Option ist sichtbar, wenn Sie Commerce Services noch nicht für Ihr Konto konfiguriert haben.

   Sie werden zum Konfigurationsbereich im Admin-Bereich **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Commerce Services Connector]**&#x200B;weitergeleitet, um Ihren Commerce Services-Connector zu konfigurieren.

1. Gehen Sie wie unter [SaaS-Konfiguration](../landing/saas.md#saasenv) beschrieben vor, um Ihre Commerce-Services zu konfigurieren.

   >[!INFO]
   >
   > Weitere Informationen finden Sie in unserem Video zum [[!DNL Adobe Commerce] Services-Connector](https://experienceleague.adobe.com/de/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector#configuration-faqs).

## Endpunkt

[!DNL Payment Services] verwendet den [Commerce Services-Connector](../landing/saas.md), um eine Verbindung zu Commerce Services herzustellen und als SaaS bereitzustellen. Diese [!DNL Commerce Services Connector] kommuniziert über den Endpunkt unter:

* `commerce-beta.adobe.io` für Sandbox-Umgebungen.
* `commerce.adobe.io for` für Live-Umgebungen.
