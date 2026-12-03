---
title: Benutzerdefinierte Tools registrieren
description: Registrieren Sie den bereitgestellten Server mit benutzerdefinierten Tools beim MCP-Server von Shopper mithilfe des Skripts „onboard-custom-tools“ und aktualisieren oder entfernen Sie dann die Registrierung.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 2%
---

# Benutzerdefinierte Tools registrieren

Nachdem Sie [Ihren benutzerdefinierten Tools-Server bereitgestellt haben](create-server.md#deploy), registrieren Sie dessen MCP-Endpunkt beim MCP-Server des Erstkäufers. Durch die Registrierung wird Ihr Endpunkt zur Commerce Shopper MCP Server Registry für Ihre [!DNL Adobe Commerce]-Instanz hinzugefügt. Der MCP-Server des Erstkäufers listet dann Ihre Tools zusammen mit den Standardtools auf und ruft Ihren Endpunkt auf, wenn ein Agent ein benutzerdefiniertes Tool verwendet.

Sie registrieren den Endpunkt mit dem von Adobe bereitgestellten `bin/onboard-custom-tools`-Skript, das Sie von Ihrer Commerce-Instanz aus ausführen.

## Bevor Sie beginnen {#before-you-begin}

- Stellen Sie Ihren benutzerdefinierten Tools-Server bereit und notieren Sie sich die MCP-Endpunkt-URL. Der Endpunkt muss HTTPS für `<namespace>.adobeioruntime.net` oder `runtime.adobe.io` verwenden. Das Script lehnt andere Hosts ab.
- Laden Sie das Skript `onboard-custom-tools` in den Ordner `bin` in Ihrem Stammordner [!DNL Adobe Commerce] hoch.
- Bestätigen Sie, dass der Commerce Services-Connector [!DNL Adobe Commerce] JWT-Anmeldeinformationen verwendet (`Magento_JWT`-Modus). Das Skript signiert Anfragen mit diesen Anmeldeinformationen. Wenn der Connector Anmeldeinformationen für das technische IMS-Konto verwendet, warnt das Skript, dass die Registrierung die Anfrage ablehnen könnte.

<!-- TBD (SME): Say where to get the onboard-custom-tools script (for example, from your Adobe Commerce representative or a repository). -->

## Registrieren des Endpunkts {#register}

Führen Sie diese Befehle aus dem Stammordner [!DNL Adobe Commerce] aus. Ersetzen Sie die URL durch den Endpunkt aus Ihrer eigenen -Bereitstellung. Die Registrierung verwendet genau die angegebene URL und hängt `/mcp` nicht an.

1. Zeigen Sie eine Vorschau der Registrierungsanfrage an, ohne sie zu senden:

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. Registrieren Sie den Endpunkt:

   ```bash
   php bin/onboard-custom-tools onboard --env=production --created-by="<your-name>" \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

   Um den Server mit benutzerdefinierten Tools zur Sandbox-Registrierung hinzuzufügen, verwenden Sie `--env=sandbox`.

1. Bestätigen Sie die Registrierung und die erkannten Tools:

   ```bash
   php bin/onboard-custom-tools get
   ```

1. Rufen Sie in Ihrem MCP-Client `tools/list` auf und bestätigen Sie, dass Ihre benutzerdefinierten Tools angezeigt werden.

## Registrierung verwalten {#manage}

| Aufgabe | Befehl |
| --- | --- |
| Werkzeugdefinitionen nach der Bereitstellung von Werkzeugänderungen aktualisieren | `php bin/onboard-custom-tools refresh` |
| Aktuelle Registrierung und gespeicherte Tools anzeigen | `php bin/onboard-custom-tools get` |
| Ersetzen des registrierten Endpunkts | `onboard` erneut mit dem neuen `--runtime-url` ausführen |
| Registrierung entfernen | `php bin/onboard-custom-tools delete` |

## Befehlsreferenz {#reference}

### Befehle {#commands}

| Befehl | Beschreibung |
| --- | --- |
| `onboard` | Registriert oder ersetzt die Runtime-URL und ruft ihre Tools ab. Erfordert `--runtime-url`. |
| `refresh` | Ruft aktualisierte Tooldefinitionen aus der registrierten Laufzeit ab. |
| `get` | Zeigt die aktuelle Registrierung und die gespeicherten Tools an. |
| `delete` | Entfernt die Registrierung. |

### Optionen {#options}

| Option | Beschreibung |
| --- | --- |
| `--env=production\|sandbox` | Wählt die Schlüssel und die Registrierung des Services-Connectors aus. Standardwert ist `magento_saas/environment`, dann `production`. |
| `--runtime-url=<url>` | Vollständige MCP-Endpunkt-URL von `onboard` verwendet. Das Skript hängt `/mcp` nicht an. |
| `--created-by=<text>` | Optionaler Autorenname, der mit der Registrierung gespeichert wird. |
| `--tenant-id=<id>` | Überschreibt die Mandanten-ID. Der Standardwert ist die Umgebungs-ID des Services-Connectors. |
| `--registry-url=<url>` | Überschreibt den Registrierungs-GraphQL-Endpunkt. |
| `--dry-run` | Zeigt den Endpunkt, die Payload und maskierte Kopfzeilen an, ohne eine Anfrage zu senden. |
| `-h`, `--help` | Zeigt die Nutzung an. |

### Registrierungsendpunkte {#registry-endpoints}

| Umgebung | GraphQL-Endpunkt |
| --- | --- |
| Produktion | `https://commerce-storefront.adobe.io/mcp-registry/graphql` |
| Sandbox | `https://commerce-storefront-sandbox.adobe.io/mcp-registry/graphql` |

## Verwandte Themen {#related}

- [Fehlerbehebung](../troubleshooting.md#custom-tools)
