# NOCH MAL! 🎲

Eine digitale Spieltafel für **NOCH MAL!**, erstellt von **jagro**. Die Web-App dient als interaktiver Spielzettel: Ihr spielt mit euren Würfeln und kreuzt die passenden Felder auf dem Bildschirm an.

## Spielregeln kurz erklärt

1. **Ziel:** Möglichst viele Punkte sammeln, indem ihr Felder, Spalten und Farben vervollständigt.
2. **Würfeln und ankreuzen:** Wählt entsprechend eurem Würfelergebnis eine Farbe und eine Anzahl an Feldern. Die angekreuzten Felder müssen zusammenhängen und den Spielregeln entsprechen. Neue Kreuze müssen an bereits markierte Felder anschließen; zu Beginn startet ihr in der mittleren Spalte.
3. **Spalten:** Eine vollständig angekreuzte Spalte bringt die angezeigten Punkte. Wer sie zuerst abschließt, erhält den höheren Wert; weitere Personen den niedrigeren.
4. **Farben:** Wer sämtliche Felder einer Farbe angekreuzt hat, erhält dafür Bonuspunkte. Auch hier gibt es unterschiedliche Werte für die erste und weitere Personen.
5. **Sterne:** Nicht angekreuzte Sternfelder kosten am Ende **je 2 Minuspunkte**.
6. **Joker:** Nicht verbrauchte Joker bringen am Ende zusätzliche Punkte.

**Hinweis:** Das ist eine Kurzfassung. Für alle Details zu Würfeln, erlaubten Zügen, Jokern und Spielende gelten die Regeln des Brettspiels. Die App überprüft nicht jeden Spielzug automatisch.

## Was kann die App?

- **Sieben klassische Spielpläne** über die farbigen Planeten auswählen.
- **Jana Spezial:** Ein zusätzlicher, fest gestalteter Spielplan.
- **Zufallsplan:** Aus **50 vorbereiteten Spielplänen** auswählen.
- **Spielcodes `01` bis `50`:** Auf zwei Geräten denselben Zufallsplan inklusive Sternen öffnen und unabhängig voneinander spielen.
- **Spielplan teilen:** Einen Link zum ausgewählten Zufallsplan kopieren.
- **Interaktiver Spielzettel:** Felder ankreuzen, Joker markieren und Wertungen verfolgen.
- **Punkteübersicht:** Spalten-, Farb-, Joker- und Sternpunkte sowie Gesamtpunktzahl werden berechnet.
- **Automatisches Speichern:** Der Spielstand bleibt beim Wechsel ins Menü und beim erneuten Öffnen erhalten (lokaler Browserspeicher).
- **Neues Zufallsspiel:** Ein laufender Zufallsplan wird nur nach Bestätigung ersetzt.

## Gemeinsam spielen

1. Beide öffnen dieselbe Version der Webseite.
2. Eine Person wählt den **Zufallsplan** und teilt den zweistelligen Code, z. B. `07`.
3. Die andere Person gibt `07` ein. Beide sehen denselben Plan mit denselben Sternen.
4. Jede Person kreuzt auf ihrem eigenen Gerät an. **Spielstände werden nicht synchronisiert**; nur der Spielplan ist identisch.

## Starten und veröffentlichen

Die App besteht aus HTML, CSS und JavaScript und kann als statische Webseite über **GitHub Pages** bereitgestellt werden. Die Datei `index.html` im Browser öffnen oder in das GitHub-Repository hochladen. Es ist kein eigener Server und keine Python-Installation zum Spielen nötig.

**Speicherung:** Spielstände liegen lokal im jeweiligen Browser (`localStorage`). Beim Löschen von Browserdaten oder auf einem anderen Gerät stehen diese Spielstände nicht automatisch zur Verfügung.

## Projektstatus

Privates Fanprojekt und digitale Spielhilfe. Keine offizielle App des Brettspielverlags.
