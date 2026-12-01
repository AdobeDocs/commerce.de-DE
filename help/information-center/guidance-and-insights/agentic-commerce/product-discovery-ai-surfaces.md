---
title: Produkterkennung auf KI-Oberflächen
description: Erfahren Sie, wie Adobe Commerce-Produktfakten und kundenorientierte Inhalte KI-Systemen helfen, Produkte zu finden, zu verstehen und zu empfehlen, die den Kundenabsichten entsprechen.
role: Admin, Developer, Leader, User
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 3d590bd443912e9986d5df3f89f8a25d969335de
workflow-type: tm+mt
source-wordcount: '2241'
ht-degree: 0%
---

# Produkterkennung auf KI-Oberflächen

![Produktkatalog-Fakten und kundenorientierte Erzählungen verbinden die PDP-Anreicherung und Kataloganreicherung mit der KI-unterstützten Erkennung](../../assets/guidance-and-insights/agentic-commerce-product-discovery-hero.svg "Produkterkennung auf KI-Oberflächen"){width="800"}

<table style="table-layout:auto">
<tr style="border: 0;">
   <td valign="middle" style="vertical-align: middle;"><img alt="Porträt von Alex Jose" src="../../assets/guidance-and-insights/alex-jose-profile-pic.png" width="96"><br><strong>Alex Jose</strong><br><em>Senior Product Manager</em></td>
</tr>
</table>

## Verwandeln Sie Produktkatalogdaten in ein strategisches Asset für die KI-Erkennung und Kundenakquise

Stellen Sie sich einen Käufer vor, der ein neues Sofa sucht. Anstatt mehrere Möbel-Websites zu besuchen, Kategorien zu navigieren und Produktspezifikationen zu vergleichen, fragen sie einen KI-Assistenten:

>[!BEGINSHADEBOX]

„Ich benötige ein bequemes, schmutzabweisendes Sofa für eine kleine Wohnung, die zwei Hunden standhalten kann, unter $1.500 kostet und in hellgrau erhältlich ist.“

>[!ENDSHADEBOX]

Innerhalb von Sekunden erhält der Käufer eine kuratierte Reihe von Produktempfehlungen.

Ihr Katalog enthält möglicherweise genau das, was dieser Käufer benötigt. Wenn der KI-Assistent jedoch nicht auf die Eigenschaften Ihres Produkts zugreifen oder nicht verstehen kann, wie sie die Bedürfnisse des Käufers erfüllen, kann es sein, dass Ihr Produkt nie in den Berücksichtigungssatz aufgenommen wird.

Die Möglichkeit, eine Kaufentscheidung zu beeinflussen, kann verloren gehen, bevor der Käufer überhaupt Ihre Storefront besucht.

Adobes Untersuchung vom [Oktober 2026](https://business.adobe.com/de/blog/ai-traffic-higher-revenue-per-visit-retail-holiday) zeigt, dass der von KI bezogene Traffic auf Einzelhandels-Websites in den USA im September 2026 im Jahresvergleich um 71 % gestiegen ist. Diese Besuche generierten 83 % mehr Umsatz pro Besuch als der Traffic aus Nicht-KI-Quellen.

Für Handelsunternehmen stellt dies mehr als nur eine aufstrebende Traffic-Quelle dar. Es führt ein neues Wettbewerbsumfeld ein, in dem die Fähigkeit von KI-Systemen, Produkte zu entdecken, zu verstehen und zu empfehlen, für die Kundenakquise immer wichtiger wird.

## Käufer beschreiben Probleme. KI entdeckt Produkte

Bei der herkömmlichen Produktsuche müssen Kunden ihre Anforderungen häufig in Produktterminologie übersetzen. Sie identifizieren eine Kategorie, suchen nach Keywords, wenden Filter an und bewerten einzelne Produkte.

Konversationelle KI ändert diese Dynamik. Käufer können ihr gewünschtes Ergebnis, ihre persönlichen Umstände, Vorlieben und Einschränkungen beschreiben, ohne unbedingt zu wissen, welche Produkte oder technischen Spezifikationen darauf zutreffen.

![Eine zweispaltige Vergleichs-Infografik kontrastiert die traditionelle schlüsselwortbasierte Produktentdeckung mit der KI-gesteuerten Entdeckung für wasserdichte Trailschuhe. Blaue und orangefarbene Felder zeigen einen manuellen Produktvergleich im Vergleich zu einem KI-Assistenten, der nach Abdichtung, Trail-Eignung, Knöchelunterstützung und einem Preis unter 150 $ filtert, wobei ein unteres Banner eine wachsende Verantwortung für die Produkteignung angibt.](../../assets/guidance-and-insights/agentic-commerce-keyword-vs-intent-discovery.png){width="800" zoomable="yes"}

*Abbildung 1. Von der Keyword-Suche zur zielgesteuerten Erkennung.*

Man bedenke, wie sich dies in den verschiedenen Branchen manifestiert:

- Jede Abfrage kombiniert mehrere Dimensionen der Absicht: funktionale Anforderungen, vorgesehene Verwendung, Umgebungsbedingungen, persönliche Vorlieben und kommerzielle Einschränkungen.
- Der Käufer muss den Produktkatalog nicht mehr verstehen, um das richtige Produkt zu finden. Stattdessen muss der KI-Assistent den Produktkatalog verstehen, um den Käufer zu bedienen.

Dadurch wird ein wesentlicher Teil der Produktbewertung vom Käufer zum KI-Assistenten verlagert.

## Erkennung von Produkten ohne Branding: Erweiterung der adressierbaren Zielgruppe

Eine der wichtigsten kommerziellen Möglichkeiten bei der KI-gestützten Produkterkennung liegt in markenlosen Abfragen.

Wenn ein Käufer nach einer bestimmten Marke oder einem bestimmten Produkt sucht, hat er bereits ein gewisses Maß an Bekanntheit erlangt. Wenn ein Problem beschrieben wird, ohne eine Marke anzugeben, bleibt der Berücksichtigungssatz offen.

Betrachten Sie die beiden folgenden Abfragen:

- Marke: „Welches Sofa von Marke A ist am besten für Haustierbesitzer?“
- Ungebrandeter: „Was ist das beste modulare Sofa für einen Haushalt mit zwei großen Hunden?“

Die zweite Abfrage schafft eine Gelegenheit für Marken, von denen der Käufer möglicherweise noch nie etwas gehört hat.

![Infografik vergleicht Markenaufdeckung (blau) mit Markenaufdeckung (peach), um zu zeigen, wie breit angelegte Sofa-Suchen Kundinnen und Kunden dabei helfen können, Optionen zu finden, die über bekannte Marken hinausgehen. Pfeile verfolgen jeden Pfad: Suchvorgänge von Marke A zeigen drei Sofas mit einem Preis von 1.299 $ bis 1.699 $, während eine Abfrage mit modularem Sofa für einen Haushalt mit zwei großen Hunden haustierfreundliche Optionen von mehreren Marken mit einem Preis von 1.399 $ bis 1.599 $ aufzeigt.](../../assets/guidance-and-insights/agentic-commerce-branded-vs-unbranded-discovery.png){width="800" zoomable="yes"}

*Abbildung 2. Erkennung mit oder ohne Branding.*

Für aufstrebende Marken entstehen dadurch Chancen, über die etablierte Markenwahrnehmung hinaus zu konkurrieren. Für etablierte Unternehmen eröffnet es Möglichkeiten, neue Kundensegmente zu erreichen und bestehende Produkte in Kaufszenarien einzuführen, die sie bisher möglicherweise nicht anvisiert haben.

Ein Hersteller, der beispielsweise langlebige Betriebsmittel verkauft, könnte für einen Kleinunternehmer relevant werden, der seine betrieblichen Anforderungen versteht, aber nicht mit den Herstellern vertraut ist, die diesen Markt bedienen.

Produkteigenschaften und ihre Relevanz für die Kundenabsicht werden zu wichtigen Wettbewerbsvorteilen.

Doch um diese Chance wahrnehmen zu können, müssen zwei grundlegende Lücken in der Art und Weise geschlossen werden, wie Produktinformationen an KI übermittelt werden.

## Zwei Herausforderungen, die die Produkterkennung auf KI-Oberflächen einschränken

### Produktinformationen sind für Käufer sichtbar, aber nicht unbedingt für KI

Commerce-Unternehmen investieren viel in die Erstellung vielfältiger, interaktiver Storefronts. Produktdetailseiten enthalten häufig umfassende Informationen, die über Variantenselektoren, erweiterbare Abschnitte, Anleitungen zur Dimensionierung, Konfigurations-Tools, Popup-Fenster und verknüpfte Ressourcen verteilt sind.

Diese Erlebnisse eignen sich gut für Kunden. KI-Crawler interagieren jedoch möglicherweise nicht mit diesen Komponenten oder rufen dynamisch geladene Informationen nicht auf die gleiche Weise ab.

Stellen Sie sich einen konfigurierbaren kommerziellen Konvektionsofen vor.

Die Produktdetailseite enthält Informationen zu elektrischen Konfigurationen, kompatiblen Blechwannengrößen, Kapazität, Abmessungen und verfügbarem Zubehör. Einige Informationen werden nur angezeigt, nachdem Sie eine Konfiguration ausgewählt haben, während andere Spezifikationen über erweiterbare Abschnitte verfügbar sind.

Eine KI-Crawler ruft möglicherweise den Produktnamen, die Beschreibung und den Preis ab, ohne auf die konfigurationsspezifischen Details zuzugreifen.

![Ein Modell, das Produktinformationen vergleicht, die für Käufer mit Daten sichtbar sind, die eine KI-Crawler für einen kommerziellen Konvektionsofen im Wert von 1.499 USD abrufen kann. In der Käuferansicht wird die Kapazität von 208 V und halben Bogenfenstern aufgelistet. Die Daten werden mit „Nicht gefunden“ gekennzeichnet, und es wird eine Warnung crawlen, dass wichtige Details fehlen.](../../assets/guidance-and-insights/agentic-commerce-product-information-ai-accessibility.png){width="800" zoomable="yes"}

*Abbildung 3. Wenn Produktinformationen für Käufer sichtbar sind, aber nicht für KI.*

Wenn ein Café-Besitzer einen Arbeitsplattenofen benötigt, der mit einem elektrischen Anschluss mit 208 V kompatibel ist, kann der Assistent ein ansonsten geeignetes Produkt übersehen, weil er nicht feststellen kann, ob die erforderliche Konfiguration vorhanden ist.

Der Händler hat kein Problem mit dem Sortiment. Sie haben ein Problem mit der Barrierefreiheit von Produktinformationen.

Herkömmliche strukturierte Daten bleiben wichtig. Händler sollten jedoch auch in Betracht ziehen, ob die Tiefe der bereitgestellten Informationen die Komplexität ihrer Produkte genau widerspiegelt.

Diese Komplexität wird für Unternehmen mit konfigurierbaren Produkten, umfangreichen Variantenkombinationen oder spezifikationsintensiven Katalogen erheblich.

### Produktspezifikationen vermitteln nicht immer den Produktwert

Selbst wenn KI-Systeme auf Produktinformationen zugreifen können, bleibt eine zweite Herausforderung bestehen: zu verstehen, warum das Produkt für einen bestimmten Käufer relevant ist.

Produktkataloge sind häufig nach technischen Merkmalen, betrieblichen Klassifizierungen und standardisierten Attributen organisiert. Käufer drücken ihre Nachfrage jedoch durch Probleme, Erfahrungen und gewünschte Ergebnisse aus.

Betrachten Sie das folgende Möbelprodukt:

Originalproduktname: 3-sitziges modulares Sofa

Produktattribute:

- Breite: 82 Zoll
- Polsterung: Hochleistungs-Gewebe
- Abdeckungen: Abnehmbar und maschinenwaschbar
- Konfiguration: modular
- Farbe: hellgrau

Ein Käufer kann fragen:

>[!BEGINSHADEBOX]

„Ich ziehe in eine kleine Wohnung und brauche ein Sofa, das sich leicht reinigen lässt und sich anpassen lässt, wenn ich in ein größeres Haus ziehe.“

>[!ENDSHADEBOX]

Eine Produktbeschreibung, die diese Beziehung kommuniziert, könnte wie folgt lauten:

>[!BEGINSHADEBOX]

„Ein kompaktes, modulares Sofa für kleinere Wohnräume mit abnehmbaren, maschinenwaschbaren Abdeckungen für eine einfachere tägliche Reinigung. Die modulare Konfiguration bietet Flexibilität bei der Neuanordnung von Sitzplätzen, wenn sich Ihr Wohnraum ändert.“

>[!ENDSHADEBOX]

![Diese dreispaltige Infografik zeigt, wie sich die Produktattribute eines hellgrauen modularen Sofas in den Kundenwert übersetzen lassen, angefangen von „Produktattributen“ über „Was diese Attribute bedeuten“ bis hin zu „Kundenabsicht“. Blaue und orangefarbene Platten verbinden Details wie die Breite von 82 Zoll, Leistungsgewebe, abnehmbare Abdeckungen, Maschinenwaschbarkeit und modulare Konfiguration zu Vorteilen wie der Anpassung kleiner Räume und an wechselnde Bedürfnisse, die mit einem Käufer enden, der ein leicht zu reinigendes Sofa für eine kleine Wohnung sucht.](../../assets/guidance-and-insights/agentic-commerce-product-attributes-shopper-value.png){width="800" zoomable="yes"}

*Abbildung 4. Vom technischen Attribut zum Kundenwert.*

Das zugrunde liegende Produkt hat sich nicht geändert. Geändert hat sich, wie explizit der Wert kommuniziert wird.

Diese Unterscheidung ist wichtig. KI-Systeme sollten sich nicht nur auf Schlussfolgerungen verlassen müssen, um zu bestimmen, welche Probleme ein Produkt löst. Klare, sachlich fundierte Produktbeschreibungen können Unklarheiten verringern und die Abstimmung von Produkten auf relevante Bedürfnisse verbessern.

Das Ziel besteht nicht darin, längere Beschreibungen zu generieren oder mehr Keywords hinzuzufügen. Es ist wichtig, aussagekräftige Beziehungen zwischen den Produktmerkmalen, den Vorteilen und dem Verwendungszweck zu kommunizieren.

## Ein zweigleisiger Ansatz zur KI-gestützten Produkterkennung mit Adobe Commerce

Eine effektive Produktsuchstrategie erfordert sowohl zugängliche Produktfakten als auch aussagekräftige Produkterzählungen.

Adobe Commerce erfüllt diese komplementären Anforderungen durch zwei native Funktionen: Anreicherung von Produktdetailseiten (PDP) und Kataloganreicherung.

![Eine Infografik mit drei Bedienfeldern erklärt, wie die blaue PDP-Anreicherung die Produktbarrierefreiheit verbessert und die orangefarbene Kataloganreicherung das Produktverständnis für die KI-gesteuerte Produktsuche verbessert, wobei ein Adobe Commerce-Katalog im Mittelpunkt steht. Blaue und orangefarbene Karten führen Produktfakten, Attribute, Varianten, Preise, Inventar, kundenorientierte Beschreibungen, Vorteile und Überprüfungsaktualisierungen auf. Ein unteres Banner weist darauf hin, dass barrierefreie Fakten und aussagekräftige Erzählungen die Erkennung verbessern.](../../assets/guidance-and-insights/agentic-commerce-product-discovery-enrichment.png){width="800" zoomable="yes"}

*Abbildung 5. Zwei komplementäre Ansätze zur KI-gestützten Produkterkennung.*

### PDP-Anreicherung: Machen Sie Ihre Produktmerkmale erkennbar

[Die Anreicherung von Produktdetailseiten](https://experienceleague.adobe.com/de/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment) hilft KI-Crawler, auf eine vollständigere Darstellung der in Ihrem Commerce-Katalog verfügbaren Informationen zuzugreifen.

Adobe Commerce generiert eine strukturierte Produktdaten-Payload, die Informationen wie Produktattribute, Spezifikationen, Varianten, Optionen und Kategorienbeziehungen enthält.

Durch die Technologie von Optimize bei Edge werden diese Informationen für KI-Crawlers zugänglich gemacht, ohne dass das für Menschen sichtbare Storefront-Erlebnis geändert wird.

Stellen Sie sich einen Schuhhändler vor, der einen Trail-Laufschuh mit mehreren Größen-, Farb- und Materialkonfigurationen verkauft.

Anstatt sich für die Interaktion mit individuellen Variantenselektoren auf eine KI-Crawler zu verlassen, bietet die PDP-Anreicherung eine strukturierte Darstellung der relevanten Produktmerkmale und -konfigurationen.

![Eine Infografik mit drei Bedienfeldern zeigt, wie die PDP-Anreicherung Adobe Commerce-Produktdaten für KI zugänglich macht und gleichzeitig das Storefront-Erlebnis menschlicher Käufer wahrt. Blau- und orangefarbene Bedienfelder verfolgen TrailGuard Running Shoe-Fakten - von ausgeblendeten Produktdaten bis zu strukturierten Produktdetails - mithilfe von Pfeilen, um unveränderte Käuferansichten und einen Zugriff einer KI-Crawler auf Attribute wie Preis, Material und Inventar anzuzeigen.](../../assets/guidance-and-insights/agentic-commerce-pdp-enrichment-ai-accessibility.png){width="800" zoomable="yes"}

*Abbildung 6. Die PDP-Anreicherung macht Produktfakten für KI zugänglich.*

Für Händler ist dies hilfreich:

- Maximieren Sie den Zugriff auf Produktinformationen für KI-Crawler.
- Verbesserung der Darstellung komplexer Produkte und ihrer verfügbaren Konfigurationen.
- Ermöglichen Sie KI-Systemen, Produkte anhand detaillierterer Kundenanforderungen zu bewerten, ohne die Storefront neu zu gestalten.

### Kataloganreicherung: Verbinden von Produktmerkmalen mit dem Kundenwunsch

[Die Kataloganreicherung](https://experienceleague.adobe.com/de/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment) hilft Händlern, das Verständnis von Produkten zu verbessern, indem sie vorhandene Produktinformationen in kundenorientierte Namen und Beschreibungen umwandelt.

Die Funktion verwendet Kataloginformationen, um Inhalte zu generieren, die Produktvorteile, Funktionen und reale Anwendungen kommunizieren.

Nehmen wir einen Händler, der einen kommerziellen Konvektionsofen verkauft. Zu den technischen Eigenschaften gehören ein Countertop-Formfaktor, die Kompatibilität mit halbgroßen Blechwannen und eine elektrische Konfiguration mit 208 V.

Eine erweiterte Beschreibung kann ausdrücklich ihre Eignung für gewerbliche Küchen mit begrenztem Einbauraum und kompatibler elektrischer Infrastruktur kommunizieren.

Dadurch wird die potenzielle Anwendung des Produkts sowohl für Käufer als auch für KI-Assistenten klarer, ohne dass nicht unterstützte Produktansprüche eingeführt werden.

Im Gegensatz zur PDP-Anreicherung werden genehmigte Änderungen der Kataloganreicherung direkt in den Adobe Commerce-Katalog geschrieben. Storefronts und andere Vertriebskanäle, die diese Felder nutzen, kommunizieren denselben verbesserten Produktinhalt.

Händler behalten die Kontrolle über den Prozess, indem sie die vorgeschlagenen Änderungen vor der Bereitstellung überprüfen, bearbeiten und genehmigen.

![Diese Infografik vergleicht eine Produktliste vor und nach der Kataloganreicherung und zeigt einen halbgroßen Konvektionsofen mit 208 V Leistung, halber Blechpfannenkapazität und Edelstahlkonstruktion. Blau- und orangefarbene Tafeln kontrastieren spärliche Spezifikationen mit einer detaillierten Beschreibung für Küchen mit beschränktem Platzangebot, wobei hervorgehoben wird, wie klarere Produktdetails die Bedürfnisse der Käufer mit dem Produktwert verbinden.](../../assets/guidance-and-insights/agentic-commerce-catalog-enrichment-shopper-intent.png){width="800" zoomable="yes"}

*Abbildung 7. Die Kataloganreicherung verbessert das Verständnis von Produkten.*

## Produkterkennung zu einer fortlaufenden Merchandising-Disziplin machen

Die Bedürfnisse der Käufer sind nicht statisch. Saisonale Ereignisse, sich ändernde Vorlieben, neue Anwendungsfälle und neue Produkte schaffen kontinuierlich neue Entdeckungsmöglichkeiten.

Ein Möbelhändler, der sich auf die Schulzeit vorbereitet, kann kompakte Schreibtische und Sitzgelegenheiten für die Unterbringung von Schülern priorisieren. Ein Schuhhändler, der sich auf den Winter vorbereitet, kann sich auf Produkte mit nachgewiesenen witterungsbeständigen Eigenschaften konzentrieren.

Mit [Brand Governance](https://experienceleague.adobe.com/de/docs/commerce-admin/ai-product-discovery/catalog-enrichment/brand-governance) können Händler Anforderungen für generierte Kataloginhalte definieren, einschließlich Ton, Terminologie, Groß-/Kleinschreibung und kampagnenspezifische Regeln. Adobe Commerce ermöglicht es Händlern, die Anreicherung durch agentische Traffic-Signale zu priorisieren oder Produkte für bestimmte Geschäftsinitiativen manuell auszuwählen.

Dadurch wird die Produktanreicherung zu einer fortlaufenden, von Händlern kontrollierten Aktivität und nicht zu einer einmaligen Inhaltsoptimierung.

![Das Infografikdiagramm stellt den Lebenszyklus der Produkterkennung als kontinuierlichen, von Händlern gesteuerten Workflow für die KI-gesteuerte Produkterkennung dar. Die blauen Pfeile verbinden sechs Phasen (Identifizieren, Generieren, Überprüfen, Bearbeiten, Bereitstellen und Validieren), während die Seitenbedienfelder die agenten Traffic-Signale, die Anreicherung, die Markenverwaltung und die Priorisierung von Händlern für saisonale Kampagnen und leistungsstarke SKUs hervorheben.](../../assets/guidance-and-insights/agentic-commerce-product-discovery-lifecycle.png){width="800" zoomable="yes"}

*Abbildung 8. Produkterkennung als laufende Merchandising-Disziplin.*

## Vorbereiten der Storefront auf die KI-gesteuerte Produkterkennung

Erste Schritte mit den [Funktionen in Adobe Commerce](https://experienceleague.adobe.com/de/docs/commerce-admin/ai-product-discovery/guide-overview):

- [Anreicherung der Produktdetailseite](https://experienceleague.adobe.com/de/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment): Gestalten Sie AI-Crawler den Zugriff auf strukturierte Produktmerkmale.
- [Kataloganreicherung](https://experienceleague.adobe.com/de/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment): Verbessern Sie Produktnamen und Beschreibungen, um sie besser an die Kundeninteressen anzupassen.

Commerce-Unternehmen können ihre Kataloge anhand von drei grundlegenden Fragen bewerten:

- *KI-Sichtbarkeit*: Können KI-Crawler die Produktfakten und -konfigurationen abrufen, die Ihr Sortiment unterscheiden? Um zu überprüfen, wie viel Ihres PDP-Inhalts KI-Crawlbar ist, installieren Sie [[!DNL AI Content Visibility Checker powered by Adobe Brand Visibility]](https://chromewebstore.google.com/detail/ai-content-visibility-che/jbjngahjjdgonbeinjlepfamjdmdcbcc?hl=en).
- *Relevanz*: Kommunizieren Produktnamen und -beschreibungen klar die Probleme, die Ihre Produkte lösen, und die Käufer, die sie bedienen?
- *Betriebsbereitschaft*: Kann Ihr Unternehmen die Produktinhalte kontinuierlich skaliert verbessern und dabei Genauigkeit und Markenkonsistenz gewährleisten?
