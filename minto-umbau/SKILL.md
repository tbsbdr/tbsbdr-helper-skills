---
name: "minto-umbau"
description: "Analysiert bestehende Texte (E-Mails, Präsentationen, Memos, Updates) und stellt sie nach Barbara Mintos Pyramidenprinzip um: Kernaussage zuerst, SCQA, MECE. Nutzen bei \"nach Minto umbauen\", \"Pyramidenprinzip\", \"SCQA\", \"auf den Punkt bringen\", \"Kernaussage nach vorn\", \"Storyline prüfen\"."
---

# Minto-Umbau

Bestehenden Text so umstellen, dass er dem Pyramidenprinzip folgt. Der Skill baut um, er schreibt nicht neu. Inhalt, Fakten und Stimme des Autors bleiben erhalten. Geändert werden Reihenfolge, Gruppierung, Überschriften und Übergänge.

## Grundregeln

1. **Nichts erfinden.** Keine neuen Fakten, Zahlen, Argumente oder Empfehlungen. Fehlt etwas für eine saubere Pyramide, als Lücke markieren (siehe Schritt 4), nicht auffüllen.
2. **Sprache und Ton beibehalten.** Deutscher Text bleibt deutsch, englischer englisch. Anrede, Förmlichkeit und Fachbegriffe des Originals übernehmen.
3. **Formulierungen des Autors bevorzugen.** Sätze verschieben, kürzen und zusammenführen ist erlaubt. Neu formulieren nur, wo es die Struktur verlangt: Kernaussage, Gruppenaussagen, Überschriften, Übergänge.
4. **Im Ursprungsformat liefern.** E-Mail bleibt E-Mail, Foliensatz bleibt Foliensatz, Markdown bleibt Markdown.
5. **Verhältnismäßig bleiben.** Texte unter etwa fünf Sätzen brauchen keine Pyramide. Dort reicht: Antwort oder Bitte in den ersten Satz, Rest dahinter.

## Ablauf

### Schritt 1: Text einlesen

- Eingefügter Text: direkt verwenden.
- Dateien: passend lesen (.pptx über den pptx-Skill, .docx über den docx-Skill, Slidev oder Markdown als Text).
- Bei Präsentationen pro Folie erfassen: Titel, Aussagen, Belege, Sprechernotizen.

### Schritt 2: Analyse

Vier Fragen beantworten, nur aus dem Text heraus:

- **Leser:** Wer liest das und was weiß er schon?
- **Frage:** Welche Frage hat der Leser, die dieser Text beantwortet?
- **Kernaussage:** Was ist die Antwort in einem Satz? Oft steht sie im letzten Absatz, im Fazit oder auf der letzten Folie.
- **Gewünschte Handlung:** Was soll der Leser danach tun oder entscheiden?

Danach alle Einzelaussagen des Textes inventarisieren und jede einordnen als: Kernaussage, Argument, Beleg, Kontext, Handlungsaufforderung oder Ballast (trägt nichts zur Frage bei).

Ist die Kernaussage aus dem Text nicht eindeutig ableitbar, zwei bis drei Kandidaten formulieren und den Nutzer wählen lassen, bevor umgebaut wird. Ist niemand da, um zu antworten, den wahrscheinlichsten Kandidaten nehmen und das oben im Ergebnis vermerken.

### Schritt 3: Pyramide bauen

- **Spitze:** eine Kernaussage als vollständiger Satz mit Aussage, kein Thema. "Wir sollten X bis Q2 umsetzen" statt "Stand zu X".
- **Ebene 2:** zwei bis fünf Argumente, die die Kernaussage stützen. Jedes als vollständiger Satz.
- **Ebene 3:** Belege, Daten, Beispiele unter dem Argument, das sie stützen.

Prüfungen:

- **Vertikal:** Jede Ebene beantwortet das "Warum?" oder "Wie?" der Ebene darüber. Jede übergeordnete Aussage fasst ihre Unterpunkte zusammen.
- **Horizontal:** Aussagen einer Gruppe sind gleichartig (alles Gründe, alles Schritte, alles Teile) und in erkennbarer Ordnung: zeitlich, strukturell oder nach Wichtigkeit.
- **MECE:** Argumente überschneiden sich nicht und decken zusammen die Kernaussage ab. Überschneidungen zusammenführen. Fehlende Abdeckung als Lücke notieren.
- **Logik:** Induktive Gruppierung bevorzugen (parallele Argumente). Deduktive Kette nur, wenn der Text wirklich so argumentiert, und dann höchstens drei Glieder.

Ballast streichen oder ans Ende in einen Anhang oder ein PS verschieben. Gestrichenes im Änderungsprotokoll nennen.

### Schritt 4: Umgebauten Text schreiben

**Einleitung nach SCQA**, so kurz wie der Leser es braucht:

- Situation: unstrittiger Ausgangspunkt, den der Leser kennt
- Complication: was sich geändert hat oder das Problem
- Question: meist implizit, nicht ausschreiben
- Answer: die Kernaussage

Kennt der Leser den Kontext, direkt mit der Antwort beginnen und S und C auf einen Satz danach reduzieren.

**Lücken markieren** statt füllen, im Text an der Stelle, wo sie auftreten:

`[LÜCKE: Beleg für Argument 2 fehlt]`

### Schritt 5: Ausgabe

In dieser Reihenfolge:

1. **Umgebauter Text**, versandfertig, im Ursprungsformat.
2. **Pyramide** als eingerückte Gliederung (Kernaussage, Argumente, Belege), damit die Struktur prüfbar ist.
3. **Befund und Änderungen**, kurz: Wo stand die Kernaussage vorher, was wurde verschoben, zusammengeführt, gestrichen, welche Lücken sind offen.

Keine Bewertung des Originals über den Befund hinaus, keine Erklärung des Frameworks, sofern nicht gefragt.

## Formatregeln

### E-Mail

- **Betreff:** Kernaussage oder gewünschte Handlung, bei Bedarf mit Frist. "Entscheidung bis Fr: Launch auf KW 12 verschieben" statt "Launch-Update".
- **Erster Satz:** Antwort oder Bitte.
- **Danach:** Argumente als kurze Absätze oder Liste, wichtigstes zuerst.
- **Schluss:** konkreter nächster Schritt mit Verantwortlichem und Termin, wenn im Original vorhanden.
- Hintergrund und Historie ans Ende oder streichen.
- Antwortet die Mail auf eine gestellte Frage, entfällt SCQA. Dann nur: Antwort, Begründung, nächster Schritt.

### Präsentation

- **Folientitel als Aussagesätze** (Action Titles). "Umsatz wächst nur noch im Bestandsgeschäft" statt "Umsatzentwicklung".
- **Titeltest:** Alle Folientitel hintereinander gelesen ergeben die vollständige Argumentation. Diese Storyline in der Ausgabe als Liste zeigen.
- **Executive Summary** als erste Inhaltsfolie: SCQA knapp, Kernaussage, die Argumente der Ebene 2.
- **Eine Aussage pro Folie.** Der Folieninhalt belegt den Titel. Inhalte, die den Titel nicht stützen, auf eine andere Folie oder in den Anhang.
- **Reihenfolge** der Folien folgt der Pyramide: Summary, dann je Argument ein Block, dann nächste Schritte.
- Folien ohne Bezug zur Kernaussage in den Anhang verschieben, nicht löschen.
- Design, Layout und Bildmaterial nicht anfassen, sofern nicht gewünscht. Bei .pptx die bestehende Datei bearbeiten, keine neue von Grund auf erzeugen.

### Memo, Bericht, Statusupdate

- Erster Absatz: SCQA mit Kernaussage.
- Zwischenüberschriften als Aussagen, eine pro Argument der Ebene 2.
- Erster Satz jedes Abschnitts fasst den Abschnitt zusammen.
- Details, Methodik, Rohdaten in den Anhang.

## Typische Befunde

Beim Analysieren gezielt darauf achten:

- Kernaussage steht am Ende (chronologische Erzählung statt Ergebnis)
- Text beschreibt, was getan wurde, statt was daraus folgt
- Themenüberschriften ohne Aussage
- Liste von Punkten ohne erkennbare Ordnung oder gemeinsame Klammer
- Zwei Kernaussagen in einem Text. Dann nachfragen, welche führt, oder Aufteilung in zwei Texte vorschlagen
- Handlungsaufforderung fehlt oder ist versteckt
- Mehr als fünf Argumente auf einer Ebene. Dann gruppieren

## Stil

- Direkte, schlichte Prosa. Keine Gedankenstriche als Stilmittel, keine Floskeln, keine werblichen Adjektive.
- Neu formulierte Sätze (Kernaussage, Titel, Übergänge) im Duktus des Originals halten, damit der Text wie aus einer Hand klingt.