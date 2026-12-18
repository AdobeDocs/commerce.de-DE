---
title: Einrichten der Kundenauthentifizierung
description: Ermöglichen Sie Käufern, sich von einem KI-Agenten bei ihrem [!DNL Adobe Commerce]-Konto anzumelden, damit der MCP-Server von Käufern ihren Warenkorb, ihre Bestellungen und ihr Profil in ihrem Namen verwalten kann.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1591'
ht-degree: 3%
---

# Einrichten der Kundenauthentifizierung

Mit der Shopper-Authentifizierung kann sich ein Käufer über einen KI-Agenten bei seinem [!DNL Adobe Commerce]-Konto anmelden, sodass der Agent als angemeldeter Käufer Anfragen an den MCP-Server des Erstkäufers senden kann.

[!DNL Adobe Commerce] fungiert als OAuth 2.0-Autorisierungs-Server. Der Käufer meldet sich immer an Ihrer Storefront an, sodass der Agent nie das Passwort des Käufers sieht:

1. Der Agent sendet den Einkäufer an die Anmeldeseite Ihrer Storefront.
1. Der Käufer meldet sich an oder erstellt ein Konto.
1. [!DNL Adobe Commerce] gibt einen einmaligen Autorisierungs-Code an den Agenten zurück.
1. Der Agent tauscht den Code gegen ein Zugriffs-Token und ein Aktualisierungs-Token aus.
1. MCP-Server des Erstkäufers ruft die [!DNL Adobe Commerce] GraphQL-API mit dem Zugriffstoken auf. Das Token kann nur die GraphQL-Vorgänge aufrufen, die von seinen Bereichen abgedeckt werden.

Der Fluss verwendet die OAuth 2.0-Autorisierungs-Code-Gewährung mit PKCE (Proof Key for Code Exchange). Die Produkterkennung erfordert keine Kundenauthentifizierung.

>[!NOTE]
>
>Auf [!DNL Adobe Commerce Optimizer] melden sich Käufer auf Ihrem eigenen OAuth 2.0-Autorisierungs-Server an, und nur Ihre benutzerdefinierten Tools erhalten das Token des Käufers. Siehe [Einrichten der Shopper-Authentifizierung für Adobe Commerce Optimizer](authentication/aco-merchant.md) und [Einrichten eines KI-Agenten für die Shopper-Authentifizierung für Agent-Builder](authentication/aco-agent.md).

## Bevor Sie beginnen {#before-you-begin}

- Vergewissern Sie sich, dass Ihre Bereitstellung die [Voraussetzungen](prerequisites.md) erfüllt.
- Stellen Sie sicher, dass Ihre Storefront und Ihre [!DNL Adobe Commerce]-Instanz über HTTPS bereitgestellt werden.
- [!BADGE Nur PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."} [Installieren Sie das Aktivierungsmodul für die MCP-Authentifizierung beim Erstkäufer](authentication/install-module.md).
- Stellen Sie sicher, dass Ihre Admin-Rolle auf die MCP-Seiten des Einkäufers zugreifen kann. Rollen mit Zugriff auf alle Ressourcen, z. B. **[!UICONTROL Administrators]**, haben bereits Zugriff. Benutzerdefinierte Rollen erhalten die neuen Ressourcen nicht automatisch. Siehe [Administratorberechtigungen](#admin-permissions).

## Administratorberechtigungen {#admin-permissions}

Der Einkäufer-MCP fügt eine **[!UICONTROL Agentic Commerce]**-Ressource auf der obersten Ebene der Ressourcenstruktur der Rolle hinzu. Um sie einer benutzerdefinierten Rolle zu gewähren, gehen Sie zu **[!UICONTROL System]** > _[!UICONTROL Permissions]_>**[!UICONTROL User Roles]**, öffnen Sie die Rolle und wählen Sie die Ressourcen auf der Registerkarte **[!UICONTROL Role Resources]**&#x200B;aus. Siehe [Benutzerrollen](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/user-accounts/permissions-user-roles).

>[!NOTE]
>
>[!BADGE Nur SaaS]{type=Positive url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce as a Cloud Service-Projekte (von Adobe verwaltete SaaS-Infrastruktur)."} Jede Instanz enthält Standardrollen. **[!UICONTROL Administrators (Default)]** und **[!UICONTROL Integrations (Default)]** haben Zugriff auf alle Ressourcen, einschließlich **[!UICONTROL Agentic Commerce]**. **[!UICONTROL Developers (Default)]** und **[!UICONTROL Users (Default)]** enthalten nicht die **[!UICONTROL Agentic Commerce]** Ressourcen. Sie können die Standardrollen nicht umbenennen oder löschen, aber Sie können ihre Ressourcen auf dieselbe Weise bearbeiten. Bevor Sie auf **[!UICONTROL Save Role]** klicken, öffnen Sie die Registerkarte **[!UICONTROL Role Info]** und klicken Sie auf **[!UICONTROL Confirm Identity]** neben **[!UICONTROL Verify Identity with Adobe IMS]**. Die Rolle wird erst gespeichert, nachdem Ihre Adobe-Identität überprüft wurde.

| Ressource | Gewährt Zugriff auf | Ressourcen-ID |
| --- | --- | --- |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | Die Seite **[!UICONTROL OAuth 2.0 Clients]** | `AdobeCommerce_Oauth2Server::clients` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** | Die Seite **[!UICONTROL Shopper MCP]** und **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]** | `AdobeCommerce_ShopperMcpEnablement::shopper_mcp` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** | **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** | `AdobeCommerce_Oauth2Server::config` |

Die Ressourcen **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** und **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** zeigen die Abschnitte MCP für Erstkäufer und OAuth2 auf der Commerce-Konfigurationsseite an, gewähren jedoch keinen Zugriff auf die Seite selbst. Zum Öffnen der Konfigurationsseite (**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**) benötigt die Rolle außerdem die Kernressource mit demselben Namen. Select beide in der Ressourcenstruktur der Rolle .

Rollenänderungen werden wirksam, wenn sich ein Benutzer das nächste Mal anmeldet. Bitten Sie nach dem Ändern einer Rolle Benutzer mit dieser Rolle, sich abzumelden und erneut anzumelden.

Die Seiten sind je nach Admin-Benutzeroberfläche in verschiedenen Menüs verfügbar:

| Admin-Benutzeroberfläche | OAuth 2.0-Clients | MCP-Einkäufer |
| --- | --- | --- |
| Nur Unified Shell-Benutzeroberfläche [!BADGE SaaS]{type=Positive tooltip="Gilt nur für Adobe Commerce as a Cloud Service- und Adobe Commerce Optimizer-Projekte (von Adobe verwaltete SaaS-Infrastruktur)."} | **[!UICONTROL System]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Shopper MCP]** |
| Klassische Benutzeroberfläche | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** |

## Schritt 1: Registrieren eines OAuth 2.0-Clients {#register-client}

Ein OAuth 2.0-Client identifiziert die Anwendung, die den Zugriff für den Erstkäufer anfordert.

1. Öffnen Sie in Commerce Admin die Seite **[!UICONTROL OAuth 2.0 Clients]**. Siehe [Administratorberechtigungen](#admin-permissions) für den Menüpfad.

1. Klicken Sie auf **[!UICONTROL New Client]**.

1. Eine **[!UICONTROL Name]** eingeben. Neue Clients sind aktiv.

1. Geben Sie in **[!UICONTROL Redirect URIs]** einen URI pro Zeile ein. Der Umleitungs-URI jeder Anfrage muss genau mit einem dieser Werte übereinstimmen.

   Jeder URI muss absolut sein und darf kein Fragment (`#`) enthalten. Verwenden Sie `https`, `http` auf `localhost`, `127.0.0.1` oder `[::1]` für lokale Tests oder ein Schema zur privaten Verwendung wie `com.example.app:` für native Apps.

1. Wählen Sie in **[!UICONTROL Allowed Scopes]** die Bereiche aus, die der Client anfordern kann. Siehe [Bereiche](#scopes).

1. Klicken Sie auf **[!UICONTROL Save Client]**.

   ![OAuth 2.0-Client-Formular](assets/oauth2-client-form.png){width="500" zoomable="yes"}

1. Kopieren Sie **[!UICONTROL Client ID]** und das Client-Geheimnis aus der Bestätigungsnachricht.

>[!WARNING]
>
>Das Client-Geheimnis wird nur einmal angezeigt. Speichern Sie sie in einem Geheimnis-Manager. Speichern Sie sie nie im Storefront-Code, in MCP-Anfrage-Headern oder in der Quell-Code-Verwaltung.

>[!IMPORTANT]
>
>Kundinnen und Kunden werden bei der Anmeldung über eine Headless-Storefront nicht aufgefordert, den Client auf einem Einverständnisbildschirm zu genehmigen. Durch die Registrierung eines Kunden wird er für jeden Kunden genehmigt, der sich anmeldet. Registrieren Sie nur vertrauenswürdige Kunden und gewähren Sie nur die benötigten Bereiche.

<!-- TBD (SME): How the client ID, client secret, and redirect URI are provided to Shopper MCP Server (MCP Registry), and which redirect URI Shopper MCP Server requires. -->

### Bereiche {#scopes}

| Umfang | Ermöglicht dem Agenten Folgendes |
| --- | --- |
| `cart_read` | Den Warenkorb des Käufers lesen |
| `cart_write` | Hinzufügen, Aktualisieren und Entfernen von Artikeln aus dem Warenkorb und Auschecken |
| `customer_orders_read` | Bestellung des Einkäufers lesen |
| `customer_profile_read` | Kontoinformationen des Käufers lesen |
| `customer_profile_write` | Kontoinformationen des Einkäufers aktualisieren |
| `customer_addresses_read` | Adressen des Kunden lesen |
| `customer_addresses_write` | Hinzufügen, Aktualisieren und Löschen der Käuferadressen |
| `wishlist_read` | Wunschliste des Einkäufers lesen |

Ein Zugriffs-Token kann nur die an seine Bereiche gebundenen GraphQL-Vorgänge aufrufen. Jeder zweite Vorgang wird mit einem `graphql-authorization`-Fehler abgelehnt. Katalog-, Store- und CMS-Abfragen benötigen keinen Umfang.

## Schritt 2: Storefront-Einstellungen konfigurieren {#storefront-settings}

Der MCP-Server des Erstkäufers empfängt für jede Shop-Ansicht die Storefront-URL und die Richtlinien-URLs. Commerce verwendet die Anmelde-URL, um Käuferinnen und Käufer zur richtigen Anmeldeseite zu senden.

1. Wechseln Sie in Commerce Admin zu **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]**.

1. Die Store-Ansicht in der **[!UICONTROL Scope]**-Auswahl in Select.

1. Erweitern Sie den Abschnitt **[!UICONTROL Storefront]** und überprüfen Sie die Werte. Leere Felder zeigen einen vorgeschlagenen Wert an.

   | Feld | Beschreibung |
   | --- | --- |
   | **[!UICONTROL Storefront URL]** | Startseite der Storefront, auf der Käufer ihren Warenkorb fortsetzen. |
   | **[!UICONTROL Sign-in URL]** | Storefront-Seite, auf der sich Käufer anmelden, um ihr Konto mit einem KI-Agenten zu verknüpfen. Siehe [Schritt 3](#sign-in-page). [!BADGE Nur PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."} Der vorgeschlagene Wert ist die native Anmeldeseite (`customer/account/login`) oder `customer/login`, wenn das CDN-Modul [!DNL Fastly] mit einer Service-ID und einem API-Token konfiguriert ist und der [!DNL Fastly]-Service an [!DNL Edge Delivery Services] weitergeleitet wird. |
   | **[!UICONTROL Privacy Policy URL]** | Seite mit den Datenschutzrichtlinien der Storefront. |
   | **[!UICONTROL Terms of Service URL]** | Seite mit den Nutzungsbedingungen der Storefront. |

   Alle Werte müssen absolute `https` URLs sein.

   ![Einstellungen für MCP-Storefront-Kundschaft](assets/shopper-mcp-storefront-settings.png){width="500" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Save Config]**.

   Bis zum Speichern verwenden die Storefront-URL und die Anmelde-URL die vorgeschlagenen Werte. Die Datenschutzrichtlinie und die URLs der Nutzungsbedingungen werden erst nach dem Speichern veröffentlicht.

## Schritt 3: Anmeldeseite vorbereiten {#sign-in-page}

Auf der Anmeldeseite sendet der Agent den Einkäufer. Die Seite empfängt die OAuth 2.0-Anfrageparameter (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) in ihrer Abfragezeichenfolge.

Befolgen Sie die Anleitung für Ihre Storefront:

| Schaufenster | Handbuch |
| --- | --- |
| Commerce Storefront powered by [!DNL Edge Delivery Services] | [Anmeldeseite der Commerce-Storefront vorbereiten](authentication/eds-storefront.md) |
| Andere Headless-Storefront | [Headless-Storefront-Anmeldeseite vorbereiten](authentication/headless-storefront.md) |
| Nur Luma-Storefront [!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."} | [Anmeldeseite der Luma-Storefront vorbereiten](authentication/luma-storefront.md) |

### Routing der OAuth 2.0-Pfade in [!DNL Fastly] {#fastly}

[!BADGE Nur PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."}

Sie können den Aussteller des Autorisierungsservers unter **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** > **[!UICONTROL Issuer]** festlegen. Wenn Sie das Feld leer lassen, verwendet der Server die sichere Basis-URL der Store-Ansicht.

Wenn [!DNL Fastly] sowohl Ihre [!DNL Edge Delivery Services] Storefront als auch [!DNL Adobe Commerce] in derselben Domain bereitstellt, konfigurieren Sie Fastly so, dass Anfragen für die folgenden Pfade an [!DNL Adobe Commerce] weitergeleitet werden:

- `/oauth2ac/*`: Autorisierungsendpunkt
- `/rest/V1/oauth2ac/*`: Token-, Sperr- und Introspektions-Endpunkte
- `/.well-known/oauth-authorization-server`: Autorisierungs-Server-Metadaten
- `/.well-known/oauth2ac/jwks`: Signierschlüssel

Wenn [!DNL Adobe Commerce] in einer anderen Domain als der Storefront ausgeführt wird, setzen Sie **[!UICONTROL Issuer]** auf die Storefront-Domain und leiten Sie dieselben Pfade vom Storefront CDN zu [!DNL Adobe Commerce] weiter. Die Metadaten erstellen jeden Endpunkt des Herausgebers.

Die Cache-Kopfzeilen, die [!DNL Adobe Commerce] sendet, beibehalten: Token-Antworten sind nicht zwischenspeicherbar, und die Metadaten und Signaturschlüssel sind für eine kurze Zeit zwischenspeicherbar.

## Schritt 4: Einkäufer-MCP aktivieren {#activate}

Activation registriert Ihren Shop beim Shopper MCP Server, damit KI-Agenten Ihre Storefronts finden und sich bei Ihren Shoppern anmelden können.

1. Öffnen Sie in Commerce Admin die Seite **[!UICONTROL Shopper MCP]**. Siehe [Administratorberechtigungen](#admin-permissions) für den Menüpfad.

1. Klicken Sie auf **[!UICONTROL Activate]**.

   **[!UICONTROL Status]** ändert sich in **[!UICONTROL Active]**, und **[!UICONTROL Last published]** zeigt das Datum und die Uhrzeit der Aktivierung an. Die **[!UICONTROL Registry entry]** listet die veröffentlichten Endpunkte und Store-Ansichten auf.

   ![MCP-Seite für Erstkäufer](assets/shopper-mcp-activate.png){width="500" zoomable="yes"}

Um Aktualisierungen anzuwenden, nachdem Sie Store-Ansichten hinzugefügt oder geändert oder die StoreFront-Einstellungen geändert haben, klicken Sie auf **[!UICONTROL Republish]**.

Um den MCP für Erstkäufer zu deaktivieren, klicken Sie auf **[!UICONTROL Deactivate]**.  Durch Deaktivieren wird Ihr Store nicht aus der Registrierung entfernt.

Die Commerce Services-Connector-Umgebung bestimmt die Registrierung: Produktionsschlüssel werden in der Produktion veröffentlicht, Sandbox-Schlüssel werden in der Sandbox veröffentlicht. Die Registrierungsendpunkte finden Sie unter [Endpunkte nach Region und Umgebung](connect.md#endpoints).

## Schritt 5: Überprüfen Sie die Einrichtung {#verify}

1. Öffnen Sie die Autorisierungs-Server-Metadaten und bestätigen Sie, dass sie `200` mit Ihrem Aussteller, Endpunkten und Bereichen zurückgeben:

   | Bereitstellung | Metadaten-URL |
   | --- | --- |
   | [!DNL Adobe Commerce] nur in der Cloud-Infrastruktur oder lokal [!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur) und lokale Projekte."} | `https://<store-domain>/.well-known/oauth-authorization-server` |
   | [!DNL Adobe Commerce as a Cloud Service] [!BADGE Nur SaaS]{type=Positive url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce as a Cloud Service-Projekte (von Adobe verwaltete SaaS-Infrastruktur)."} | `https://<tenant-base-url>/public/oauth2ac/metadata` |

   <!-- TBD (SME): Confirm the production public endpoint pattern for Adobe Commerce as a Cloud Service. -->

1. Bestätigen Sie, dass auf der MCP-Seite des Erstkäufers **[!UICONTROL Active]** angezeigt wird.

1. Verbinden Sie in einer produktionsfremden Umgebung einen KI-Agenten, bitten Sie ihn, Ihren Warenkorb anzuzeigen, und melden Sie sich an, wenn er Sie zur Storefront sendet. Bestätigen Sie, dass der Agent Ihren Warenkorb zurückgibt.

Die Metadaten listen die Endpunkte für Token, Sperrung und Selbstprüfung, die Signaturschlüssel (JWKS) und die unterstützten Client-Authentifizierungsmethoden (`client_secret_basic`, `client_secret_post`) auf.

## Nächster Schritt {#next-step}

[Verbindung zum MCP-Server des Kunden herstellen](connect.md)
