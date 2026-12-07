---
title: Stoppen von unerwünschtem Traffic mit erweiterter Sicherheit
description: Erfahren Sie mehr über die erweiterte Sicherheit für Adobe Commerce in der Cloud-Infrastruktur, was sie schützt, was sie nicht tut und warum sie konfiguriert werden muss, um effektiv zu sein.
role: Leader, Admin
feature: Cloud, Security
recommendations: noCatalog
badgePaas: label="Nur PaaS" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Gilt nur für Adobe Commerce in Cloud-Projekten (von Adobe verwaltete PaaS-Infrastruktur)."
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2b4f6ca02cb62c9df8a8764765dff6779d98e3bf
workflow-type: tm+mt
source-wordcount: '2193'
ht-degree: 0%
---

# Erweiterte Sicherheit: Stoppen Sie unerwünschten Traffic, bevor er Ihr Geschäft erreicht

Adobe Commerce Advanced Security ist ein optionales Add-on, mit dem Sie Ihre Storefront von Adobe Commerce on Cloud Infrastructure vor automatisiertem und umfangreichem Traffic schützen können. Dieser Traffic kann den Verkauf stören, Ihre Website verlangsamen und Kunden und deren Daten gefährden. Advanced Security bietet drei Schutzmechanismen am Netzwerkrand, bevor der Traffic Ihren Store erreicht: Bot-Management, erweiterte Ratenbegrenzung und Layer 7 (Application-Layer)-DDoS-Schutz. Advanced Security basiert auf Fastly, dem Content Delivery Network (CDN), das Ihre Commerce bereits in der Cloud-Storefront bereitstellt.

Auf dieser Seite wird erklärt, was Advanced Security auf Unternehmensebene tut, was es nicht tut und was Sie tun müssen, um das Beste daraus zu machen. Technische Details finden Sie im Handbuch [Erweiterte Adobe Commerce-Sicherheit](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security).

>[!BEGINSHADEBOX]

**Drei Dinge zu wissen, bevor Sie beginnen**

1. **Erweiterte Sicherheit ist nur für Adobe Commerce on Cloud Infrastructure (PaaS) verfügbar.** Es erfordert ein aktives Commerce on Cloud Infrastructure-Abonnement und ist gegen zusätzliche Kosten verfügbar.

1. **Die Aktivierung ist der erste Schritt, nicht der letzte.** Erweiterte Sicherheit beginnt mit einem grundlegenden Schutz. Um für Ihre Storefront wirksam zu sein, müssen Ihre Regeln für die Bot-Verwaltung und Ratenbegrenzung für Ihren Traffic- und Anwendungsfall konfiguriert werden.

1. **Es handelt sich um eine Sicherheitsebene, nicht um Ihre gesamte Sicherheit.** Die erweiterte Sicherheit schützt Ihre Storefront vor Bot-Traffic, wenn er mit Ratenbegrenzung, dynamischem oder Browser-Problemen basierend auf dem Traffic-Muster konfiguriert ist. Es funktioniert neben Ihren anderen Sicherheitsmaßnahmen und -verfahren und ersetzt sie nicht.

>[!ENDSHADEBOX]

## Funktionsweise von Advanced Security

Die erweiterte Sicherheit konzentriert sich auf den Traffic, der an Ihrer Storefront ankommt, und auf die Entscheidung, was damit gemacht werden soll, bevor er Ihren Store erreicht.

- **Bot-Management** - Unterscheidet hilfreiche automatisierte Crawler-Besucher, wie z. B. Suchmaschinenbesucher, von schädlichen und entscheidet, wie sie mit jedem umgehen: Zulassen, Sperren, Herausforderung oder Limit. Es hilft bei automatisierten Anmeldeversuchen, der Kontoübernahme und der gefälschten Kontoerstellung, Kartentests, dem Content-Scraping, dem Inventar-Hoarding und unerwünschten KI-Crawler.

- **Erweiterte Ratenbegrenzung** - Begrenzt, wie oft ein Besucher Anfragen an bestimmte Seiten, APIs und Ressourcen wiederholen kann. Dies ist besonders dann nützlich, wenn sich unerwünschter Traffic über viele Adressen verteilt und nicht durch die Blockierung einzelner IPs gestoppt werden kann.

- **Layer 7-DDoS-Schutz**: Absorbiert Flut von Anfragen, die Ihre Storefront überfordern, und arbeitet automatisch am Edge. Dies baut auf dem bereits in Commerce on Cloud Infrastructure enthaltenen Layer 3- und 4-DDoS-Schutz auf.

## Die Aktivierung der erweiterten Sicherheit ist der erste Schritt {#enabling-advanced-security-is-the-first-step}

Wenn Adobe die erweiterte Sicherheit für Ihr Projekt aktiviert, wird der Service aktiviert und eine Grundlinie angewendet. Dazu gehört das Blockieren von Traffic, der in `sigsci_tags` als verdächtiger ungültiger Bot klassifiziert ist und den Sie in New Relic anzeigen können. Wenn basierend auf `sigsci_tags` anderer Traffic blockiert werden muss, müssen zusätzliche Regeln hinzugefügt werden.

Bot-Management und Ratenbegrenzung sind unterschiedlich und müssen angepasst werden. Jede Storefront hat ihren eigenen Traffic, Seiten und Risiken. Um den erwarteten Schutz zu erhalten, müssen diese Regeln auf Ihre Anforderungen zugeschnitten sein, z. B.:

- Welche Seiten und APIs den meisten unerwünschten Traffic anziehen, z. B. Anmeldung, Kontoerstellung, Checkout, Suche oder Produktseiten.

- Welche Art von Aktivität sehen Sie, z. B. wiederholte Anmeldeversuche, Content-Scraping oder gefälschte Kontoanmeldungen.

- Wie jeder Traffic verarbeitet werden soll: blockiert, infrage gestellt, eingeschränkt oder erlaubt.

- Behandlung von KI-Crawler und -Abrufprogrammen, die auf Ihre Inhalte zugreifen.

Bis diese Konfiguration abgeschlossen ist, verfügt Ihr Store nur über einen grundlegenden Schutz und Sie sehen möglicherweise weiterhin unerwünschten Traffic. Erweiterte Sicherheit ist kein Schalter, den man einschaltet und vergisst. Überprüfen Sie sie regelmäßig, da sich die Angriffsmuster im Laufe der Zeit ändern.

Der Layer 7-DDoS-Schutz funktioniert automatisch und muss nicht konfiguriert werden.

>[!NOTE]
>
>**Wie die Konfiguration heute funktioniert und was geplant ist.** Zurzeit fordern Sie Konfigurationsänderungen über ein [Adobe Commerce-Support-Ticket](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket) an, und das Support-Team implementiert sie. Anfang 2027 plant Adobe, eine Self-Service-Schnittstelle im Fastly-Modul für Adobe Commerce zu veröffentlichen, damit Sie Ihre eigenen Bot-Regeln verwalten können.

## Arbeiten mit erweiterter Sicherheit

1. **Bewerten Sie Ihre Anforderungen.** Verwenden Sie die App [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview) in New Relic, um Ihre Traffic- und Bot-Muster zu überprüfen, und besprechen Sie mit Ihrem Adobe-Accountteam, ob erweiterte Sicherheit passt.

1. **Kauf.** Wenden Sie sich an Ihr Adobe-Kundenbetreuerteam oder den Adobe-Kundenbetreuer.

1. **Aktivierungsanfrage.** Senden Sie ein Support-Ticket, das Ihre Commerce on Cloud Infrastructure-Projekt-ID und die zu aktivierenden Umgebungen enthält, z. B. Produktion und Staging. Die Aktivierung erfolgt in der Regel innerhalb weniger Werktage und Adobe bestätigt, welche Schutzmaßnahmen aktiv sind.

1. **Konfiguration für Ihren Anwendungsfall anfordern.** Senden Sie ein Support-Ticket, in dem beschrieben wird, was Sie sehen und was Sie schützen möchten: die betroffenen Seiten oder APIs, die Art der Aktivität und wie Sie sie verarbeiten möchten. Der Support konfiguriert die Regeln mit Ihnen.

1. **Überwachen und Verfeinern.** Sicherheitsereignisse werden in den CDN-Protokollen angezeigt, die an Ihr [New Relic-Konto](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/log-management) weitergeleitet werden. Überprüfen Sie sie regelmäßig und reichen Sie ein Ticket ein, wann immer Sie Regeln anpassen müssen. Sobald die Self-Service-Benutzeroberfläche verfügbar ist, können Sie diese Änderungen selbst vornehmen.

>[!TIP]
>
>Wenn Sie eine Konfiguration anfordern, fügen Sie Beispiele aus Ihren New Relic-Protokollen und den betroffenen Datumsangaben und Seiten hinzu. Spezifische Details helfen dem Support beim Einrichten von Regeln, die zu Ihrer Storefront passen.

## Was enthalten ist und was nicht

Erweiterte Sicherheit ist eine Ebene eines umfassenderen Sicherheitsansatzes. In den folgenden Tabellen werden die Funktionen nach erweiterten Sicherheitsmerkmalen, den bereits in Commerce in Cloud-Infrastrukturen enthaltenen Funktionen und den nicht im Angebot enthaltenen Funktionen gruppiert. Sie stellen eine Zusammenfassung dar und sind nicht vollständig.

### Durch erweiterte Sicherheit hinzugefügt (zusätzliche Kosten, nur PaaS)

| Funktion | Was es für Ihr Geschäft tut | Von Ihnen benötigte Aktion |
|---|---|---|
| **Bot-Verwaltung** | Identifiziert automatisierten Traffic, trennt hilfreiche von schädlichen Bots und kann jeden einzelnen Bot zulassen, blockieren, infrage stellen oder einschränken. | **Ja.** Eine Grundlinie, die verdächtige fehlerhafte Bots blockiert, ist standardmäßig AN. Weitere Regeln werden mit Adobe-Unterstützung für Ihre Storefront konfiguriert.<br><br>Die Standardregel blockiert nur Traffic, der an `suspected-bad-bot` gebunden ist. |
| **KI-Bot-Verwaltung** | Ermittelt KI-Crawler und -Abrufe und ermöglicht das Festlegen von Richtlinien für den Umgang mit diesen. | Überprüfen Sie die `sigsci_tags` in den New Relic-Protokollen auf KI-Crawler-zugeordnete Anforderungen und fügen Sie sie als Regel zum Blockieren oder zur Ratenbegrenzung hinzu. |
| **Erweiterte Ratenbegrenzung** | Beschränkt wiederholte Anfragen auf bestimmte Seiten, APIs und Ressourcen, auch wenn der Traffic von vielen Adressen stammt. | Ja. Konfiguriert mit Adobe-Unterstützung für die Seiten und APIs, die Sie schützen möchten.<br><br>Sie müssen die URL oder den Pfad angeben, die bzw. der ratenbegrenzt sein muss. Wenn eine pauschale Ratenbegrenzung erforderlich ist, kann sie auf dem Benutzeragenten, der Domain, dem Pfadregex, der IP usw. basieren. |
| **Dynamische Herausforderungen** | Wählt automatisch eine geeignete Herausforderung für verdächtige Besucher, mit geringer Auswirkung auf echte Käufer. | **Ja, wo erforderlich.** Konfiguriert mit Adobe-Support.<br><br>Der Anwendungsfall für die Entscheidung für eine Browser-Challenge oder eine dynamische Challenge ist, wenn es verteilte Angriffe auf URLs mit unterschiedlichen Abfrageparametern gibt, z. B. `?query=1&size=5`. |
| **Layer 7-DDoS-Schutz** | Absorbiert Flut von Anfragen auf Anwendungsebene am Edge, bevor sie Ihren Store erreichen. | Anzahl Funktioniert automatisch, sobald sie aktiviert ist. |

### Bereits in Adobe Commerce in Cloud-Infrastruktur enthalten

| Funktion | Was es für Ihr Geschäft tut | Von Ihnen benötigte Aktion |
|---|---|---|
| **Layer 3- und 4-DDoS-Schutz** | Schützt vor Angriffen auf Netzwerkebene. Automatisch mit dem Fastly CDN aktiviert. | Anzahl |
| **Web Application Firewall (WAF)** | Verwalteter Schutz vor häufigen Webanwendungsangriffen, einschließlich der Top 10 der OWASP. Verfügbar in Produktionsumgebungen. | Anzahl Verwaltet von Adobe. |
| **Vorhandene Fastly VCL-Steuerelemente** | Benutzerdefinierte Regeln wie IP-, geografische und Benutzeragenten-Blockierung. Die erweiterte Sicherheit ändert sie nicht, und sie arbeiten mit ihr zusammen. | Optional. Sie verwalten Ihre eigenen Regeln. |

### Nicht Teil der erweiterten Sicherheit

| Funktion | Was es für Ihr Geschäft tut | Von Ihnen benötigte Aktion |
|---|---|---|
| **Betrugsbekämpfung** | Advanced Security schützt Traffic am Edge. Zahlungen und Transaktionen werden nicht auf Betrug hin geprüft. | Verwenden Sie eine dedizierte Lösung zur Betrugsbekämpfung. |
| **Kundenidentität und Zugriffsverwaltung** | Die Verwaltung, wie sich Kunden und Administratoren anmelden und auf was sie zugreifen können, bleibt Teil der Einrichtung Ihres Stores. | Verwenden Sie Ihre Identitäts- und Zugriffsverwaltungspraktiken und -tools. |
| **Best Practices für die Anwendungssicherheit und Compliance** | Programme für sichere Entwicklung, Schwachstellentests und die Einhaltung behördlicher Auflagen fallen nicht in den Bereich der erweiterten Sicherheit. | Verwenden Sie spezielle Tools und Prozesse. |

>[!NOTE]
>
>Kein Sicherheitsprodukt stoppt jede Bedrohung. Die erweiterte Sicherheit reduziert die Auswirkungen von automatisiertem und umfangreichem Traffic auf Ihre Storefront. Es ist kein Ersatz für ein vollständiges Sicherheitsprogramm. Einen vollständigen Überblick darüber, wofür Adobe und Kundinnen und Kunden jeweils verantwortlich sind, finden Sie im [Modell der gemeinsamen Verantwortung](https://experienceleague.adobe.com/en/docs/commerce-operations/security-and-compliance/shared-responsibility).

## Beispiele für Traffic- und Optimierungsoptionen für Bots

Im Folgenden finden Sie einige Beispiele für die Verwendung von Optimierungsoptionen, die auf dem beobachteten Traffic-Muster basieren.

| Verkehrsverlauf | Was zu überprüfen ist | Verfügbare Funktionen | Verweis |
|---|---|---|---|
| Einzelne IP-Adresse oder Satz identifizierbarer IPs, die eine große Anzahl von Anfragen senden | Wenn es sich um eine einzelne IP handelt, überprüfen Sie, ob eine Überprüfung stattfindet. Ist dies nicht legitim, verwenden Sie den Ländercode-Block oder IP-Block mit normalen VCLs. | VCL-Update<br>Ländercodeblöcke<br>Spezifische Signalblockregel | [Regelbedingungen definieren](https://www.fastly.com/documentation/guides/next-gen-waf/rules/defining-rule-conditions/)<br>[Systemsignale verwenden](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |
| Automatisierte Angriffe auf REST-API-Endpunkte ohne ordnungsgemäße Authentifizierung | Überprüfen Sie die API-Endpunkte und die spezifischen Pfad-Endpunkte. | Ratenbegrenzung basierend auf:<br>IP<br>Benutzeragenten<br>Region<br>Pfad | [Arbeiten mit erweiterten Regeln zur Ratenbegrenzung](https://www.fastly.com/documentation/guides/next-gen-waf/rules/working-with-advanced-rate-limiting-rules/) |
| Cache-Busting-Angriffe mithilfe von manipulierten Abfrageparametern | Überprüfen Sie, ob die Cache-Bereinigung auf gefilterte Navigations- oder Abfrageparameter-Änderungen zurückzuführen ist, z. B. `?size=9&color=red`. | Browser-Herausforderung oder dynamische Herausforderung | [Challenge-Typen](https://www.fastly.com/documentation/guides/security/client-challenges/how-client-challenges-work/#challenge-types) |
| Unerwünschte KI-Crawler oder -Abrufprogramme, die auf Ihre Inhalte zugreifen | Überprüfen Sie, ob der Traffic als AI-Crawler, verifizierter Bot usw. gekennzeichnet ist. | Block basierend auf Signal mit `sigsci_tags` markiert | [Systemsignale verwenden](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |

>[!NOTE]
>
>**Headless-Storefronts.** Wenn Ihre Storefront von einem separaten Storefront-Anbieter gehostet oder bereitgestellt wird, prüfen Sie gemeinsam mit diesem Anbieter die für Storefront-Seiten verfügbaren Bot-Management- und Sicherheitsfunktionen. Die erweiterte Sicherheit gilt für den Traffic, der über Ihr Commerce in einem Cloud-Infrastrukturprojekt bereitgestellt wird.

## Häufig gestellte Fragen

**Ist Advanced Security für alle Adobe Commerce-Angebote verfügbar?**

Anzahl Sie ist nur für Adobe Commerce on Cloud Infrastructure (PaaS)-Projekte verfügbar.

**Wird mein Store vollständig geschützt, sobald die erweiterte Sicherheit aktiviert ist?**

Sie erhalten Grundschutz und automatischen Layer 7 DDoS-Schutz. Damit sowohl die Verwaltung als auch die Ratenbegrenzung für Ihren Anwendungsfall effektiv sind, müssen sie für Ihre Storefront konfiguriert werden. Siehe [Die Aktivierung der erweiterten Sicherheit ist der erste Schritt](#enabling-advanced-security-is-the-first-step).

**Kann ich die Einstellungen selbst ändern?**

Noch nicht. Heute werden Konfigurationsänderungen vom Adobe Commerce-Support über ein Support-Ticket vorgenommen. Adobe plant, Anfang 2027 eine Self-Service-Schnittstelle im Fastly-Modul für Adobe Commerce zu veröffentlichen.

**Ersetzt Advanced Security die Firewall der Web-Anwendung?**

Anzahl Es funktioniert zusammen mit WAF und dem bereits in Commerce enthaltenen Layer 3- und 4-DDoS-Schutz in der Cloud-Infrastruktur.

**Verhindert Advanced Security Betrug?**

Anzahl Advanced Security schützt Ihre Storefront vor unerwünschtem automatisiertem Traffic. Sie umfasst keine Prävention von Zahlungsvorgängen oder Transaktionsbetrug. Verwenden Sie daher eine spezielle Lösung für die Betrugsbekämpfung.

**Kann ich sehen, welche erweiterte Sicherheit blockiert?**

Die Aktivitäten aus den Regeln zur Bot-Verwaltung und Ratenbegrenzung werden in den CDN-Protokollen angezeigt, die an Ihr New Relic-Konto weitergeleitet werden. Details zum durch Layer 7 DDoS-Schutz blockierten Traffic erhalten Sie auf Anfrage beim Adobe Commerce-Support.

## Zusätzliche Ressourcen

In den folgenden Ressourcen finden Sie weitere Informationen zu erweiterten Sicherheitsanleitungen und entsprechenden Sicherheitsanleitungen.

### Erweiterte Sicherheit

- [Adobe Commerce Advanced Security](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security)
- [Erweiterte Sicherheit anfordern](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security#request-advanced-security)
- [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)

### Verwandte Sicherheitsleitfäden

- [Web Application Firewall-Dienst (WAF)](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/fastly-waf-service)
- [Schutz durch Layer 3 und 4-DDoS](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/fastly#ddos-protection)
- [Modell der gemeinsamen Verantwortung](https://experienceleague.adobe.com/en/docs/commerce-operations/security-and-compliance/shared-responsibility)

### Support

- [Senden eines Adobe Commerce-Support-Tickets](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)
