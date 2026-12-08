---
title: Befehlszeilenkonfiguration
description: Nach der Installation können Sie [!DNL Payment Services] mithilfe der Befehlszeilenschnittstelle (CLI) konfigurieren.
role: Admin, Developer
level: Intermediate
exl-id: 265ab1be-fe52-41f3-85cb-addbc2ddfb17
feature: Payments, Checkout, Configuration, Integration, Paas
badgePaas: label="Nur PaaS" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."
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
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '734'
ht-degree: 0%
---
# Befehlszeilenkonfiguration

Nach der Installation von [!DNL Payment Services] können Sie es einfach über [&#x200B; auf der Startseite](payments-home.md) oder über die Befehlszeilenschnittstelle (Command Line Interface, CLI) konfigurieren.

## Konfigurieren des Datenexports

[!DNL Payment Services] kombiniert aus [!DNL Magento Open Source] und [!DNL Adobe Commerce] exportierte Bestelldaten mit aggregierten Zahlungsdaten von Zahlungsdienstleistern, um nützliche Berichte zu erstellen. Die Erweiterung [!DNL Payment Services] verwendet Indexer, um alle erforderlichen Daten für die Berichte effizient zu erfassen.

Weitere Informationen zu den im Reporting zu [!DNL Payment Services] verwendeten Daten finden Sie unter Bericht zum Zahlungsstatus der Bestellung[2&rbrace;.](order-payment-status.md#data-used-in-the-report)

### Cron für [!DNL Magento Open Source] konfigurieren

Wenn Sie einen `BY SCHEDULE`-Indexmodus für [!DNL Magento Open Source] verwenden möchten, müssen Sie Cron konfigurieren. Siehe [Konfigurieren und Ausführen von cron](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs).

### Festlegen von Indexern

Bestelldaten werden exportiert und im Zahlungsdienst gespeichert, wobei einer von zwei Indexmodi verwendet wird: `ON SAVE` (Standard) oder `BY SCHEDULE` (empfohlen).

Die folgenden Indizes sind für [!DNL Payment Services]:

| Code | Name | Beschreibung |
|    ---    |  ---  |  ---  |
| `sales_order_data_exporter` | Kundenauftrags-Feed | Erstellt einen Index der Bestelldaten |
| `sales_order_status_data_exporter` | Feed für Auftragsstatus | Erstellt einen Index der Auftragsstatusdaten |
| `store_data_exporter` | Speichert Feed | Erstellt einen Index der Speicherdaten |

Um den Indexmodus für alle drei Indexer zu ändern, führen Sie Folgendes aus:

```bash
bin/magento indexer:set-mode schedule sales_order_data_exporter sales_order_status_data_exporter store_data_exporter
```

>[!TIP]
>
>Wenn Sie in Ihrem Befehl keine Indexer angeben, werden alle Indexer auf denselben Wert aktualisiert. Wenn Sie einen bestimmten Indexer ändern möchten, müssen Sie ihn in Ihrem Befehl auflisten.

Weitere Informationen zum manuellen Ändern des Modus eines Indexers finden Sie unter [Konfigurieren von Indexern](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/manage-indexers#configure-indexers){target="_blank"} in der Entwicklerdokumentation. Informationen zum Ändern im Admin-Bereich finden Sie unter [Indexverwaltung](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/tools/index-management#change-the-index-mode){target="_blank"} im Core-Benutzerhandbuch.

### Daten manuell neu indizieren

Sie können Daten manuell neu indizieren, anstatt darauf zu warten, dass sie automatisch auftreten. Weitere Informationen finden Sie unter [Neuindizieren](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/manage-indexers#reindex){target="_blank"} in [Verwalten der Indexer](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/manage-indexers){target="_blank"}.

Wenn der Modus `BY SCHEDULE` festgelegt ist, verfolgt das System geänderte Entitäten und der Cron-Auftrag aktualisiert den Index für sie auf der Grundlage eines festgelegten Zeitplans. Unter [Ausführen von Cron über die Befehlszeile](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs#config-cli-cron-group-run) in [Konfigurieren und Ausführen von Cron](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs)) erfahren Sie, wie Sie die Indizierung mithilfe von Cron-Aufträgen manuell Trigger durchführen.

### Senden von neu indizierten Daten an den Zahlungsdienst

Nachdem die Daten indiziert wurden, werden sie automatisch an [!DNL Payment Services] gesendet. Mit diesem Befehl können Sie auch den Prozess des Versands indizierter Daten manuell als Trigger festlegen:

```bash
bin/magento saas:resync --feed [feedName]
```

Verwenden Sie die folgenden Befehlsoptionen:

| Befehl | Beschreibung |
|  ---  |  ---  |
| `bin/magento saas:resync --feed [feedName]` | Führt eine Neuindizierung des angegebenen Feeds durch und sendet sie an den entsprechenden Service |
| `bin/magento saas:resync --no-reindex` | Überspringt die Indizierung und sendet nicht synchronisierte Daten aus den Indizes |

Mit dem Parameter `--feed` können Sie angeben, welchen Feed Sie senden möchten:

| Futter | Beschreibung |
|  ---  |  ---  |
| `paymentServicesOrdersProduction` | Auftrags-Feed im Produktionsmodus |
| `paymentServicesOrdersSandbox` | Auftrags-Feed im Sandbox-Modus |
| `paymentServicesOrderStatusesProduction` | Auftragsstatus im Produktionsmodus |
| `paymentServicesOrderStatusesSandbox` | Bestellstatus im Sandbox-Modus |
| `paymentServicesStoresProduction` | Stores im Produktionsmodus |
| `paymentServicesStoresSandbox` | Speichert im Sandbox-Modus |

Alle für die Berichte erforderlichen Daten werden automatisch an [!DNL Payment Services] gesendet, wenn Cron konfiguriert und installiert ist. Sie können den Prozess des Sendens von Cron-Daten an [!DNL Payment Services] auch manuell als Trigger ausführen.

```bash
bin/magento cron:run --group payment_services_data_export
```

Weitere Informationen zur Neuindizierung und zu Indexern finden Sie unter [Verwalten der Indexer](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/manage-indexers) in der Entwicklerdokumentation.

## Konfigurieren des Umfangs über CLI

Mit [!DNL Payment Services] können Händler [mehrere PayPal-Konten](configure-admin.md#use-multiple-paypal-accounts) verwenden. Jetzt können Sie die Bereiche für diese Konten über die CLI ändern.

Um den Bereich auf die Ebene `website` festzulegen, führen Sie Folgendes aus:

```bash
bin/magento config:set payment/payment_services/mba_scoping_level website
```

Um den Bereich auf die Ebene `store` festzulegen, verwenden Sie:

```bash
bin/magento config:set payment/payment_services/mba_scoping_level store
```

>[!TIP]
>
> Wenn Sie den Umfang auf Store-Ebene ändern möchten, wenden Sie sich an Ihren [!DNL Payment Services]-Vertriebsmitarbeiter.

Leeren Sie den Cache nach der Änderung des Umfangs, um die Änderungen anzuzeigen:

```bash
bin/magento cache:clean:payment_services_merchant_scopes
```

## Konfigurieren der L2/L3-Verarbeitung

[!DNL Payment Services] kann Daten der Ebenen 2 und 3 aus Kartenzahlungstransaktionen verarbeiten, um zusätzliche Informationen für Händler bereitzustellen.

>[!WARNING]
>
> Die Integration mit Level 2 und Level 3 Verarbeitung mit PayPal ist nur für US Händler verfügbar. Weitere Informationen finden Sie in der Dokumentation zu PayPal Developer unter [Zahlungsverarbeitung](https://developer.paypal.com/expanded/level2-level3-processing){target=_blank}.

Wenn Sie L2/L3-Verarbeitungsdaten für [!DNL Payment Services] verwenden möchten oder Fragen haben, wenden Sie sich bitte an Ihren [!DNL Payment Services] Account Manager.

Weitere Informationen zur in [!DNL Payment Services] verwendeten L2- und L3-Verarbeitung finden Sie unter [Verarbeitung der Ebenen 2 und 3](levels-card-payment-transactions.md).
