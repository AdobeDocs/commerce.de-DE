---
title: Fehlerbehebung beim MCP-Server von Erstkäufern
description: Beheben Sie häufige Probleme mit dem MCP-Server für Kunden, Tools und benutzerdefinierten Tools und Server und erfahren Sie, was Sie bei Bedarf an Adobe senden können.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 8327f2d45cd404f4421e66a48fa8b05d74e328d4
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 0%
---

# Fehlerbehebung

Verwenden Sie diese Prüfungen, um häufige Probleme mit Shopper-MCP-Server-Verbindungen und Servern mit benutzerdefinierten Tools zu beheben.

## Verbindung und Tools {#connection}

| Symptom | Prüfungen |
| --- | --- |
| Fehler bei der Authentifizierung oder Mandanten-Validierung | Überprüfen Sie den Endpunkt, die Umgebung oder Mandanten-ID und die bereitstellungsspezifischen Kopfzeilen. Für [!DNL Adobe Commerce] in der Cloud-Infrastruktur oder lokal bestätigen, dass der API-Schlüssel mit der ausgewählten Umgebung übereinstimmt. |
| Verbindungstest schlägt fehl | Überprüfen Sie Netzwerkzugriff, Firewall-Regeln, TLS-Unterstützung, den Endpunktpfad, das Anfrageformat und die erforderlichen Kopfzeilen. |
| Suchwerkzeuge fehlen oder schlagen fehl | Bestätigen Sie, dass [!DNL Live Search] aktiviert ist und Katalogdaten verfügbar sind. |
| Recommendations-Tool fehlt | Vergewissern Sie sich, dass [!DNL Product Recommendations] für den Mandanten aktiviert ist. |
| Falsche Produkte oder Datenspeicherung | Überprüfen Sie die Umgebungs-ID sowie die Website-, Store- und Store-Ansichts-Codes. |
| Warenkorb- oder Checkout-Aufruf schlägt fehl | Vergewissern Sie sich, dass Ihre Bereitstellung das Tool unterstützt, dass die erforderlichen Warenkorb- oder Adresswerte vorhanden sind und dass gegebenenfalls `X-Magento-Admin-Endpoint` festgelegt ist. |
| **[!UICONTROL OAuth 2.0 Clients]** oder **[!UICONTROL Shopper MCP]** fehlen im Admin-Menü | Gewähren der **[!UICONTROL Agentic Commerce]**-Ressourcen für die Rolle des Benutzers. Benutzerdefinierte Rollen erhalten sie nicht automatisch. Siehe [Administratorberechtigungen](authentication.md#admin-permissions). |
| Benutzerdefinierte Tools fehlen in `tools/list` | Führen Sie `php bin/onboard-custom-tools get` aus, um die Registrierung zu bestätigen, und `refresh`, nachdem Sie Tooländerungen bereitgestellt haben. Siehe [Benutzerdefinierte Tools registrieren](custom-tools/register.md). |

Die vollständige Liste der Kopfzeilen finden Sie unter [Verbinden mit dem MCP-Server des Erstkäufers](connect.md#headers).

## Benutzerdefinierter Tools-Server {#custom-tools}

| Status | Bedeutung | Was zu überprüfen ist |
| --- | --- | --- |
| `401` | Fehlendes oder falsch formatiertes Bearer-Token oder ungültiges oder abgelaufenes Token | Token-Frische |
| `503` | IMS konnte nicht erreicht werden | Wiederholen Sie den Vorgang und überprüfen Sie den Netzwerk- oder IMS-Status. |
| `500` | Unerwarteter Server-Fehler | Die Aktionsprotokolle |

Um Aktionsprotokolle anzuzeigen, listen Sie die letzten Aktivierungen auf und öffnen Sie die gewünschte. Der Server protokolliert die IMS-Ablehnungsursache auf der Ebene `info`.

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

Wenn Sie `.env` oder den Tool-Code ändern, führen Sie `aio app deploy` erneut aus.

## Adobe kontaktieren {#contact}

Wenn ein Problem weiterhin besteht, wenden Sie sich an Ihren [!DNL Adobe Commerce]-Support-Mitarbeiter mit:

- Die Umgebungskennung
- Der Endpunkt
- Die Fehlerantwort
- Beispiel für eine bereinigte Anfrage

Lesen Sie Geheimnisse und Kundendaten, bevor Sie sie senden.
