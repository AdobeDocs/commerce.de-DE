---
name: publish-information-center-article
description: Vorbereitung und Veröffentlichung von Einblicken und Anleitungsartikeln aus Jira Intake-Tickets aus dem Adobe Commerce Information Center, einschließlich Artikeln, die unter einem Epos eingereicht wurden. Wird verwendet, wenn Sie aufgefordert werden, die Pipeline für die Veröffentlichung des Informationszentrums auszuführen, einen Aufnahmeartikel zur Veröffentlichung vorzubereiten oder einen Artikel zu Einblicken und Anleitungen zu veröffentlichen. Gesendete Inhalte beibehalten, Experience League-Richtlinien validieren, Prüfungsberichte generieren, umfassende Änderungen übernehmen und eine Pull-Anfrage mit der Bezeichnung „Neues Thema“ öffnen.
argument-hint: "Jira article ticket URL or key, and optional epic key"
source-git-commit: a1d0cb477b877620a08e5b247837f7114bd1b685
workflow-type: tm+mt
source-wordcount: '1773'
ht-degree: 0%
---

# Pipeline für die Veröffentlichung von Artikeln im Informationscenter

## Eingänge und Sicherheitsmaßnahmen

- Artikelticket-URL oder -Schlüssel verlangen. Lesen Sie die Beschreibung, das Quellmaterial, die Anhänge, die vorgeschlagene Platzierung, die Autorendetails, die Validierungsverantwortlichen und den Veröffentlichungszeitpunkt.
- Wenn ein Epos bereitgestellt wird, identifizieren Sie seine Artikeltickets und führen Sie diese Pipeline für jeden angeforderten Artikel aus. Erfinden Sie kein Epos und verarbeiten Sie keine nicht angeforderten Tickets.
- Überprüfen Sie die Verzweigung, die Repository-Anleitung und den Arbeitsbaum, bevor Sie ihn bearbeiten. Bewahren Sie nicht verwandte Änderungen auf und inszenieren Sie nur Dateien, die zu dieser Veröffentlichung gehören.
- Verwenden Sie eine dedizierte Artikelverzweigung. Bestätigen Sie mit dem Benutzer den Zielzweig oder das Veröffentlichungsdatum, wenn der Artikel eine nicht veröffentlichte Funktion beschreibt.
- Bewahren Sie die gesendeten Inhalte, Ansprüche, Beispiele, Bestellungen und die Stimme des Autors auf. Ohne ausdrückliche Genehmigung dürfen Inhalte nicht für die Gestaltung neu geschrieben, gekürzt, erweitert oder neu organisiert werden.
- Korrigieren Sie klare Grammatik- oder Syntaxfehler. Beheben Sie technische Ungenauigkeiten nur mit stichhaltigen Beweisen; fragen Sie, ob eine Korrektur die Bedeutung ändern könnte oder ob die Beweise nicht schlüssig sind.
- Bevor Sie auf Kommentare zur Überprüfung reagieren, stellen Sie die vorgeschlagenen Änderungen vor und fragen Sie den Benutzer, welche Änderungen angewendet werden sollen. Threads nicht automatisch bearbeiten, beantworten oder auflösen. Lassen Sie aufgeschobene Inhaltsfragen für das KMU offen und zeichnen Sie die Entscheidungen des Benutzers im Inhaltsänderungsbericht auf.
- Fragen Sie nach fehlenden oder mehrdeutigen Informationen. Leiten Sie keine Autorentitel, Fotoberechtigungen, nicht unterstützten Metadaten, Quellgenehmigungen, Launch-Status oder inhaltlichen Korrekturen ab.
- Internes Quellmaterial und Berichte im Sitzungsarbeitsbereich aufbewahren, es sei denn, der Benutzer fordert einen anderen geeigneten Ort an. Fügen Sie niemals interne URLs, Anmeldeinformationen, Aufnahmedetails oder nicht genehmigtes Material in veröffentlichte Inhalte oder öffentliche PR-Beschreibungen ein.
- Verfügbare authentifizierte Tools zum Abrufen von Quellen verwenden. Wenn der Zugriff fehlschlägt, fordern Sie die Anmeldung oder die Quelldatei an. Ersetzen Sie nie eine Anmeldeseite, eine Suchzusammenfassung oder einen rekonstruierten Entwurf für den gesendeten Artikel.
- Laden Sie die entsprechende Adobe-Dokumentstruktur, Markdown-Syntax, den redaktionellen Stil, SEO und Erkennung, Lokalisierung, Inhaltskohärenz und Commerce-Glossarkenntnisse, bevor Sie sie erstellen oder validieren.

## Prozess

### Schritt 1: Markdown-Datei für Artikel erstellen

1. Rufen Sie den tatsächlich gesendeten Artikel ab, nicht nur die Aufnahmebeschreibung. Eine Quellkopie zum Vergleich im Sitzungsarbeitsbereich aufbewahren.
1. Lesen Sie repräsentative Artikel und die internen Governance-Richtlinien in `help/information-center/guidance-and-insights/`.
1. Verwenden Sie die **vorgeschlagene Platzierung** des Tickets, um den Unterordner unter `help/information-center/guidance-and-insights/` auszuwählen. Fragen Sie, ob sie fehlt oder mehrdeutig ist.
1. Wenn die Quelle Markdown ist, erstellen Sie an diesem Speicherort einen neuen Markdown-Artikel. Konvertieren Sie andernfalls die Quelle mithilfe vorhandener Artikelmuster in Markdown, ohne die Bedeutung zu ändern oder den Inhalt abzulegen.
1. Verwenden Sie einen beschreibenden Dateinamen mit Bindestrichen in Kleinbuchstaben. Fügen Sie die erforderlichen Metadaten für Titel und Beschreibung hinzu und fassen Sie einen Satz mit der Groß-/Kleinschreibung H1 an.
1. Befolgen Sie verifizierte Metadatenmuster, ohne die generierten Kennungen wie `exl-id`, `TQID` oder Überprüfungszeitstempel zu kopieren. Verwenden Sie nur verifizierte Taxonomiewerte.

### Schritt 2: Überblick und Inhaltsverzeichnis aktualisieren

1. Fügen Sie einen beschreibenden Artikellink und eine auf der Quelle basierende Zusammenfassung zum **Artikelindex ab** in `help/information-center/guidance-and-insights/overview.md` hinzu. Überschrift und alle vorhandenen Artikeleinträge und Zusammenfassungen beibehalten; den Index nicht ersetzen oder Einträge entfernen, es sei denn, der Benutzer stimmt dem ausdrücklich zu.
1. Fügen Sie den Artikel unter Einblicke und Anleitungen in `help/information-center/TOC.md` hinzu, wobei Sie der vorhandenen Syntax, Einrückung und Reihenfolge folgen.
1. Vorhandene Abschnitts-IDs und -Einträge beibehalten. Bestätigen Sie, dass der Artikel in allen Inhaltsverzeichnissen nur einmal aufgeführt wird und keine fehlerhaften lokalen Links aufweist.
1. Vergleichen Sie den Übersichtsindex mit dem Basiszweig: Alle vorhandenen Einträge müssen bestehen bleiben, und der neue Artikel muss genau einmal erscheinen. Stellen Sie sicher, dass die gepushte Verzweigung auch den vollständigen Index enthält. Unterscheiden Sie die unveröffentlichte PR-Version von der Live-Seite. Der neue Eintrag wird erst dann in der Produktion angezeigt, wenn die Veröffentlichungsänderungen zusammengeführt und bereitgestellt wurden.
1. Fragen Sie vor dem Hinzufügen eines neuen Navigationsbereichs der obersten Ebene, für den die Informationsarchitektur überprüft werden muss.

### Schritt 3: Banner erzeugen und hinzufügen

1. Überprüfen Sie vorhandene Insights- und Anleitungsbanner auf Dimensionen, Palette, Komposition und Artikel-Markup.
1. Erstellen Sie ein originelles Banner, das vom gesendeten Artikel inspiriert ist. Ein eigenständiges SVG ist geeignet, wenn es mit vorhandenen Mustern übereinstimmt.
1. Speichern Sie sie in `help/information-center/assets/guidance-and-insights/` mit einem beschreibenden Dateinamen und verweisen Sie aus dem Artikel darauf.
1. Kopieren Sie die bereitgestellten Artikelfiguren in denselben Asset-Ordner, ohne die Originale zu ändern. Umbenennen von Kopien basierend auf ihrem Inhalt unter Verwendung von Namen mit Bindestrichen in Kleinbuchstaben und Aktualisieren jedes Artikelverweises. Byte-identische Kopien vor dem Commit überprüfen. Wenn ein vorhandener Repository-Hook sie verlustfrei optimiert, überprüfen Sie identische Dimensionen und decodierte Pixel danach. Fragen Sie danach, bevor Sie visuelle Änderungen akzeptieren.
1. Fügen Sie einen beschreibenden Alternativtext hinzu. Behalten Sie die Größenbeschränkungen für Assets in Experience League bei, vermeiden Sie externe Abhängigkeiten oder ausführbare SVG-Inhalte und behalten Sie gegebenenfalls bearbeitbare Quellen bei.
1. Rendern Sie das Banner und überprüfen Sie es auf Lesbarkeit, Ausschneiden, Kontrast und Konsistenz. Fordern Sie keine visuelle Validierung an, wenn nur Quell- oder XML-Prüfungen möglich waren.
1. Fragen Sie nach unsicherem Branding, Bildern, Berechtigungen oder Textbehandlung.

### Schritt 4: Hinzufügen der Autorenzeile

1. Befolgen Sie das vorhandene Artikelmuster für die Autorenzeilenplatzierung und die HTML-Tabelle.
1. Verwenden Sie den verifizierten Namen des Autors und den Titel der Veröffentlichung. Fragen Sie nach, ob die angegebene Rolle eine Kurzform oder der beabsichtigte öffentliche Titel unklar ist.
1. Suchen Sie `help/information-center/assets/guidance-and-insights/` nach dem Portrait des Autors.
1. Wenn das Bild fehlt, fordern Sie den Benutzer auf, es hinzuzufügen. Erfinden Sie kein Porträt und ersetzen Sie nicht das Bild einer anderen Person.
1. Wenn die Nachverfolgung des betreffenden Portraits aufgehoben wird oder dessen Validierung unklar ist, stellen Sie sicher, dass es sich um das beabsichtigte Veröffentlichungs-Asset handelt, bevor Sie es einschließen.
1. Verwenden Sie beschreibenden Hochformat-Alternativtext und passen Sie die vorhandenen Bildabmessungen an.

### Schritt 5: Validieren und Erstellen von Berichten

Erstellen Sie einen ersten Experience League-Validierungsbericht, bevor Sie die Ergebnisse korrigieren. Speichern Sie sie im Sitzungsarbeitsbereich und legen Sie sie dem Benutzer offen.

Geben Sie für jeden Fund den Schweregrad, die Datei und die Zeile, die angegebenen Beweise, die entsprechende Regel oder technische Quelle, die vorgeschlagene Korrektur und die Frage an, ob eine Benutzergenehmigung erforderlich ist.

Überprüfen Sie:

- Erforderliche Metadaten, dokumentierte Feldwerte, Beschränkungen für Titel und Beschreibung, H1-Ausrichtung und generierte Kennungen.
- Überschriftenhierarchie, Anker, Markdown- und HTML-Unterstützung, Listenformatierung, Code-Zäune und ExL-Komponentensyntax.
- Navigation, eingehende Links, lokale Pfade, externe Links, Bildverweise, Alternativtext, Asset-Größen und Banner-/Autorenzeilen-Rendering.
- Grammatik, Rechtschreibung, Zeichensetzung, Großschreibung, Terminologie, Lokalisierungsmarken, Klarheit und inhaltliche Kohärenz.
- Technische Behauptungen gegen maßgebliche Produktdokumentation oder genehmigtes Quellmaterial, einschließlich Verfügbarkeit und Launch-Zeiten.
- Treue zur übermittelten Quelle: keine Auslassungen, hinzugefügte Ansprüche, unbeabsichtigte Bedeutungsänderungen oder nicht damit zusammenhängende Bearbeitungen.

Unterscheiden Sie Veröffentlichungsblocker von Ergebnissen im Beratungs-Stil. Melden Sie stilistische Bedenken, ohne den Artikel stumm umzuschreiben. Vorhandene Validierungs-Tools verwenden, sofern verfügbar; manuelle Prüfungen und nicht verfügbare Prüfungen explizit identifizieren. Vorschau-Rendering nicht als Beweis für Experience League-Kompatibilität behandeln.

### Schritt 6: Ergebnisse beheben

1. Korrigieren Sie eindeutige Grammatik-, Syntax-, Formatierungs-, Link-, Metadaten- und Asset-Verkabelungsfehler, ohne die Bedeutung zu ändern.
1. Fragen Sie den Benutzer nach inhaltlichen Bearbeitungen, unsicheren technischen Korrekturen, fehlenden Beweisen oder stilistischen Neuschreibungen.
1. Überprüfen Sie die betroffenen Oberflächen erneut und vergleichen Sie sie mit der gespeicherten Quelle.
1. Aktualisieren Sie den Bericht mit behobenen, genehmigten, zurückgestellten und blockierten Ergebnissen. Markieren Sie den Artikel nicht als veröffentlichungsbereit, solange die Blocker bestehen bleiben.

### Schritt 7: Bestätigen des vorbereiteten Artikels

1. Überprüfen Sie, ob die Artikeländerungen in ihrem Umfang bereit sind und ob nicht verwandte Arbeiten ausgeschlossen werden.
1. Staging Sie nur den Artikel, die Übersicht, das Inhaltsverzeichnis, genehmigte Assets und die Veröffentlichungsfähigkeiten, wenn er für diese Aufgabe erstellt oder aktualisiert wurde.
1. Bestätigen Sie mit der Artikelticket-ID und einer beschreibenden Nachricht. Binden Sie den erforderlichen Co-Autoren-Trailer ein.
1. Vorhandene Repository-Hooks abschließen lassen. Überprüfen Sie die Ergebnisse und validieren Sie die umgewandelten Assets, bevor Sie fortfahren.

### Schritt 8: Überprüfen der zugesagten Änderungen

1. Überprüfen Sie alle bestätigten Änderungen für diese Veröffentlichung, einschließlich des vollständigen Artikels, der Übersicht, des Inhaltsverzeichnisses, der Autorenzeile, des Banners und der Workflow-Änderungen.
1. Überprüfen Sie dies anhand der beibehaltenen Quelle und der anwendbaren ExL-Anleitungen, nicht nur anhand der Vergleichsübersicht.
1. Erstellen Sie im Sitzungsarbeitsbereich einen Überprüfungsbericht mit zugesagten Änderungen mit Hinweisen, Fehlern und Validierungsbeschränkungen.
1. Darstellen der Ergebnisse und vorgeschlagenen Änderungen für den Benutzer, bevor Korrekturen zur Überprüfung angewendet werden. Nur genehmigte Korrekturen anwenden; nicht davon ausgehen.
1. Fehlerbehebungen erneut überprüfen und den Bericht aktualisieren.

### Schritt 9: Korrekturen bei der Überprüfung bestätigen

Binden Sie alle neuen Korrekturen im Umfang mit einer beschreibenden Nachricht und dem erforderlichen Co-Autoren-Trailer. Wenn keine Korrekturen erforderlich sind, notieren Sie dieses Ergebnis, anstatt einen leeren Commit zu erstellen.

### Schritt 10: Erstellen des PR-Bodys

1. `create-pr-body` aufrufen.
1. Vergleichen Sie bestätigte Änderungen der Verzweigung mit der bestätigten Basis und schließen Sie nicht verknüpfte Änderungen des Arbeitsbaums aus.
1. Befolgen Sie die Repository-PR-Vorlage und die Beitragsanforderungen. `exl-construct-product-url` für betroffene Experience League-Seiten aufrufen.
1. Geben Sie einen auf der Quelle basierenden Zweck, vollständige URLs der betroffenen Seite, die bloße Ticket-ID, den Validierungsstatus und alle ausstehenden Launch- oder Reviewer-Gates an.
1. Schließen Sie die erforderliche `new-topic`-Label-Checkliste ein und qualifizieren Sie die Zusammenfassung für neue Funktionen. Interne URLs dürfen nicht im PR-Hauptteil enthalten sein.
1. Speichern Sie den generierten Text im Sitzungsarbeitsbereich.

### Schritt 11: Bestätigen der verbleibenden Änderungen und Push-Benachrichtigung

1. Übergeben Sie alle verbleibenden Änderungen am Umfang. Erstellen Sie keine leeren Commit- oder Commit-Sitzungsberichte, nur um diesen Schritt zu erfüllen.
1. Falls übermittelte Inhalte nach der Erstellung des Textkörpers geändert wurden, muss der Textkörper neu generiert werden.
1. Überprüfen Sie den endgültigen Inhalt der Verzweigung und schieben Sie die dedizierte Verzweigung ohne Zwang an die entsprechende Remote-Adresse.
1. Nicht verknüpfte nicht verfolgte Dateien nicht einbeziehen oder vorhandene Commits ohne ausdrückliche Genehmigung ändern.

### Schritt 12: Erstellen des PR

1. Rufen Sie `create-pull-request` auf und erstellen Sie den PR mit dem generierten Hauptteil und der bestätigten Basisverzweigung.
1. Fügen Sie die exakte Bezeichnung `new-topic` hinzu und überprüfen Sie, ob sie vorhanden ist.
1. Überprüfen Sie den Kopf, die Basis, den Hauptteil, die Kennzeichnungen und den Validierungsstatus des Remote-PR. Ausstehende oder fehlgeschlagene Prüfungen genau melden.
1. Gibt den PR-Link, Validierungs- und Prüfungsbericht-Links und alle verbleibenden Veröffentlichungs-Gates zurück.
1. Nicht automatisch zusammenführen oder die PR-Erstellung als Produktionsveröffentlichung darstellen.

### Schritt 13: Veröffentlichungsberichte an Jira anhängen

1. Erstellen Sie zwei separate Markdown-Berichte für das Artikelticket:
   - **ExL-Validierungskorrekturen:** Listenfehler, die tatsächlich korrigiert wurden, mit Beweisen vor/nach der Überprüfung und Verifizierung. Unterscheidung zwischen manuellen Richtlinienprüfungen und automatisierten Link- oder Pipeline-Ergebnissen. Nicht gelöste Ergebnisse getrennt halten; ein verzögertes Problem niemals als behoben auflisten.
   - **Inhaltsänderungen und SME-Fragen:** Vergleichen Sie die gesendete Quelle mit dem aktuellen Artikel. Prosa-, Metadaten-, Überschriften-, Formatierungs-, Autorenzeilen-, Bild- und Alternativtext-Änderungen aufzeichnen. Pipeline-Bearbeitungen von späteren Änderungen durch Mitwirkende unterscheiden und Bedeutungsänderungen und nicht aufgelöste Überprüfungskommentare zur SME-Genehmigung kennzeichnen.
1. Schließen Sie den PR-Link, den Artikelpfad, den überprüften Commit, den Validierungsstatus, Benutzerentscheidungen und ausstehende Veröffentlichungs-/GA-Akzeptanztests ein. Behaupten Sie nicht, dass der Artikel unverändert oder vollständig genehmigt ist, wenn später ein Commit seine Bedeutung geändert hat.
1. Speichern Sie die Berichte im Sitzungsarbeitsbereich. Speichern Sie keine internen Prüfungsberichte in veröffentlichte Inhalte.
1. Überprüfen Sie vorhandene Ticketanhänge und Kommentare, um das Duplizieren von Berichten zu vermeiden. Fügen Sie beide Berichte mithilfe eines authentifizierten Jira-Tools dem Artikelticket hinzu.
1. Fügen Sie einen Jira-Kommentar hinzu, in dem der Zweck jedes Berichts erläutert, die Anhänge benannt und Antworten auf die noch offenen Fragen zu SME angefordert werden. Geben Sie explizit an, dass die Zusammenführung beibehalten werden soll.
1. Überprüfen Sie, ob sowohl Anlagen als auch der erläuternde Kommentar gespeichert wurden. Wenn beim Hochladen eine Zeitüberschreitung auftritt, überprüfen Sie die Anlagen, bevor Sie es erneut versuchen.
1. Wenn sich spätere Änderungen auf die Berichte auswirken, fügen Sie eindeutig versionierte Aktualisierungen an und ermitteln Sie, welche früheren Berichte sie ersetzen. Zeigen Sie die Berichtverknüpfungen und die verbleibenden Fragen für den Benutzer an.
