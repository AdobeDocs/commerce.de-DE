---
title: Vorbereiten einer Anmeldeseite für die Headless-Storefront
description: Implementieren Sie die OAuth 2.0-Übergabe für KI-Agenten auf den Anmelde- und Erstellungskontenseiten einer benutzerdefinierten Headless-Storefront mit der [!DNL Adobe Commerce] GraphQL-API.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '292'
ht-degree: 0%
---

# Vorbereiten einer Anmeldeseite für die Headless-Storefront

Wenn Ihre Storefront nicht auf einer Commerce-Storefront mit [!DNL Edge Delivery Services] basiert, implementieren Sie diesen Vertrag auf Ihren Anmelde- und Erstellungsseite-Kontoseiten. Die Seiten vervollständigen die OAuth 2.0-Anfrage mit der [!DNL Adobe Commerce] GraphQL-API.

1. Lesen Sie die Anfrageparameter in der Abfragezeichenfolge der Anmeldeseite:

   | Parameter | Erforderlich | Beschreibung |
   | --- | --- | --- |
   | `response_type` | Ja | Muss `code` sein. |
   | `client_id` | Ja | ID des im Commerce Admin registrierten OAuth 2.0-Clients. |
   | `redirect_uri` | Ja | Muss genau mit einem für den Client registrierten Umleitungs-URI übereinstimmen. |
   | `code_challenge` | Ja | In: PKCE code Challenge. |
   | `code_challenge_method` | Ja | Muss `S256` sein. |
   | `scope` | Nein | Durch Leerzeichen getrennte Bereiche. Ohne sie gelten die zulässigen Bereiche des Clients. |
   | `state` | Nein | Unverändert an den Client zurückgegeben. |

1. Parameter beibehalten, während der Erstkäufer sich anmeldet oder ein Konto erstellt, z. B. in `sessionStorage` für die aktuelle Browser-Registerkarte. Sie enthalten kein Geheimnis.

1. Melden Sie den Erstkäufer wie gewohnt an, z. B. mit der `generateCustomerToken`-Mutation.

1. Rufen Sie die `issueOauthAuthorizationCode`-Mutation über HTTPS auf, wobei das Kunden-Token in der Kopfzeile `Authorization: Bearer` enthalten ist:

   ```graphql
   mutation {
     issueOauthAuthorizationCode(input: {
       client_id: "<client_id>"
       redirect_uri: "<redirect_uri>"
       scope: "<scope>"
       state: "<state>"
       code_challenge: "<code_challenge>"
       code_challenge_method: "S256"
     }) {
       redirect_url
     }
   }
   ```

1. Senden Sie den Browser an `redirect_url`, z. B. mit `window.location.assign()`. Die URL enthält `code`, `state` und `iss` oder ein OAuth 2.0 `error`, das der Agent verarbeitet. Der Code kann einmal verwendet werden und läuft nach fünf Minuten ab.

Wenn die Mutation einen GraphQL-Fehler zurückgibt, führen Sie nicht um. Den Fehler stattdessen dem Einkäufer anzeigen. Dies geschieht, wenn der Client oder der Umleitungs-URI ungültig ist, die Anfrage kein HTTPS verwendet oder das Token kein Kunden-Token ist.

Verwenden Sie die Abfrage `customerOauthAuthorizations` und die `revokeOauthAuthorization(client_id)`-Mutation, damit Käufer die Agenten, mit denen sie verknüpft sind, sehen und entfernen können, z. B. auf der Kontoseite.

## Nächster Schritt {#next-step}

Kehren Sie zu [Einrichten der Shopper-Authentifizierung](../authentication.md#activate) und Aktivieren der Shopper-MCP.
