# Klangspuren – Malen nach Gehör

Ein browserbasierter Audioplayer für ein gestisches Malexperiment im Kunstunterricht. Die Lernenden übersetzen musikalische Impulse spontan in Malbewegungen, beispielsweise mit einem Pinsel an einem langen Malstab. Die beiden Klangkategorien bleiben in der Benutzeroberfläche bewusst unbenannt.

Konzept und Projekt: **Nils Ullenboom (HerrUllenboom)** · 2026

## Einsatz im Unterricht

1. Die Lernenden öffnen den Player auf einem Gerät, etwa über einen QR-Code.
2. Sie starten Klang A oder B und malen 40 Sekunden lang intuitiv zur Musik.
3. Anschließend wiederholen sie das Experiment mit dem anderen Klang auf einem neuen Blatt und vergleichen beide Ergebnisse.

Klang A enthält dynamische Musik, Klang B ruhige Musik. Je Kategorie werden drei Stücke in zufälliger Reihenfolge abgespielt. Erst nach einem Durchlauf werden sie neu gemischt; nach Möglichkeit gibt es auch an der Zyklusgrenze keine unmittelbare Wiederholung. Die Reihenfolge wird lokal im jeweiligen Browser gespeichert (kein geräteübergreifender Abgleich).

Der zufällige Start liegt frühestens bei Sekunde 20 und spätestens 50 Sekunden vor dem Ende der Aufnahme. Nach 40 Sekunden Wiedergabe stoppt der Player automatisch. Dateien unter 70 Sekunden werden übersprungen. Der Countdown orientiert sich an der Abspielposition, nicht an der Ladezeit.

## GitHub Pages

Den Ordner `Klangspuren_fertig` aus dem ZIP entpacken und **seinen Inhalt** (`index.html`, `README.md`, `audio/`) gemeinsam in ein Repository oder einen Unterordner, z. B. `klangspuren/`, hochladen. Unter Settings → Pages die Veröffentlichung aus dem gewünschten Branch/Ordner aktivieren. Den QR-Code mit der veröffentlichten URL erzeugen. Die HTML-Datei nutzt ausschließlich relative Pfade und benötigt weder externe Bibliotheken noch eine Anmeldung bei einem Musikdienst.

Beispiel bei einem Repository `Kunst` mit Veröffentlichung aus dem Hauptverzeichnis: `https://herrullenboom.github.io/Kunst/klangspuren/` (sofern die Dateien dort liegen und Pages aktiviert ist).

```text
klangspuren/
├── index.html
├── README.md
└── audio/
    ├── a/
    │   ├── a01.mp3
    │   ├── a02.mp3
    │   └── a03.mp3
    └── b/
        ├── b01.mp3
        ├── b02.mp3
        └── b03.mp3
```

Weitere Stücke können in `audio/a/` bzw. `audio/b/` abgelegt und im Abschnitt `TRACKS` der `index.html` ergänzt werden. Lizenz und Quelle bitte entsprechend dokumentieren. Die Konstanten `SECONDS`, `MIN_START` und `END_MARGIN` steuern die Zeitgrenzen; bei einer Änderung müssen die sichtbaren Zeitangaben im HTML ggf. ebenfalls angepasst werden.

## Nutzungsbedingungen für den Player (eigene Regelung)

Die folgenden Bedingungen gelten ausschließlich für die projektbezogenen Inhalte (insbesondere Player-Code, Gestaltung und eigene Begleittexte), **soweit Nils Ullenboom daran Rechte besitzt**. Für die Musik gelten die gesonderten CC0-Hinweise weiter unten. Es handelt sich nicht um eine standardisierte Creative-Commons- oder Open-Source-Lizenz.

- **Schulische Nutzung:** Der unveränderte Player darf kostenlos für nichtkommerzielle schulische Bildungszwecke verwendet, vervielfältigt, verlinkt, im Unterricht gezeigt und weitergegeben bzw. auf einem Schulserver oder einer anderen Plattform bereitgestellt werden. Eine Namensnennung auf Arbeitsblättern, im Unterricht oder in der Bedienoberfläche ist dafür nicht erforderlich. Auch die Weitergabe des unveränderten Players für diese Zwecke ist ohne gesonderte Namensnennung erlaubt.
- **Anpassung und Weiterentwicklung:** Nichtkommerzielle schulische Anpassungen, Bearbeitungen und Weiterentwicklungen sind erlaubt. Bei der Nutzung oder Weitergabe einer bearbeiteten Fassung ist die Herkunft in geeigneter Weise kenntlich zu machen, beispielsweise in der README, im Impressum oder im Quellcode. Eine sichtbare Namensnennung im Unterricht ist weiterhin nicht erforderlich. Empfohlener Hinweis: „Basiert auf Klangspuren von Nils Ullenboom (HerrUllenboom); bearbeitet durch [Name/Institution].“ Änderungen sind als solche zu kennzeichnen.
- **Kommerzielle Nutzung:** Eine kommerzielle Nutzung der von diesen Bedingungen erfassten Inhalte, unverändert oder bearbeitet, wird nicht gestattet. Hierzu zählen insbesondere Verkauf, entgeltliche Lizenzierung, werbefinanzierte Angebote sowie die Einbindung in kommerzielle Produkte und Dienstleistungen. Die gewöhnliche Vergütung von Lehrkräften macht den Einsatz im regulären nichtkommerziellen Unterricht nicht zu einer kommerziellen Nutzung.
- **Weitergabe:** Bei Weitergabe des Players oder einer bearbeiteten Fassung sind diese Nutzungsbedingungen beizufügen; für die unveränderte schulische Nutzung ist keine zusätzliche Namensnennung erforderlich. Die Weitergabe darf Empfängern keine kommerziellen Rechte an den projektbezogenen Inhalten einräumen.
- Andere Nutzungen werden durch diese Regelung nicht eingeräumt. Gesetzliche Nutzungsbefugnisse sowie Rechte aus den Nutzungsbedingungen der jeweiligen Hostingplattform bleiben unberührt.

Der Player wird ohne Zusicherung einer bestimmten Funktion oder Eignung bereitgestellt; gesetzlich zwingende Haftung bleibt unberührt.

## Musikquellen und Lizenzen

Alle sechs mitgelieferten Musikstücke sind auf ihren jeweiligen OpenGameArt-Veröffentlichungsseiten als **CC0** ausgewiesen (geprüft am 13.12.2026). Die Dateien wurden lediglich umbenannt; der Audioinhalt ist unverändert. Die Quellen werden freiwillig und zur transparenten Dokumentation angegeben.

**CC0 1.0 Universal:** https://creativecommons.org/publicdomain/zero/1.0/deed.de

Die Musikdateien behalten ihren CC0-Status. Sie dürfen nach Maßgabe von CC0 unabhängig vom Player auch kommerziell genutzt, verändert und weitergegeben werden, ohne Namensnennung. Die vorstehenden Einschränkungen für den Player erstrecken sich ausdrücklich nicht auf die Musik. Die Lizenzangaben beruhen auf den Veröffentlichungsseiten; die tatsächliche Rechteinhaberschaft wurde nicht unabhängig geprüft.

| Datei | Titel | Urheber / veröffentlichender Account | Dauer (ca.) | Originalquelle | Lizenz |
|---|---|---|---:|---|---|
| `audio/a/a01.mp3` | Heavy Battle 2 | MintoDog | 1:23 | [OpenGameArt](https://opengameart.org/content/heavy-battle-2) | CC0 1.0 |
| `audio/a/a02.mp3` | Joyfully | MintoDog | 5:25 | [OpenGameArt](https://opengameart.org/content/joyfully) | CC0 1.0 |
| `audio/a/a03.mp3` | Heat Boss Battle | MintoDog | 1:39 | [OpenGameArt](https://opengameart.org/content/heat-boss-battle) | CC0 1.0 |
| `audio/b/b01.mp3` | Calm Ambient 3 (Lifewave 2k) | cynicmusic / The Cynic Project | 3:07 | [OpenGameArt](https://opengameart.org/content/calm-ambient-3-lifewave-2k) | CC0 1.0 |
| `audio/b/b02.mp3` | At the end of hope | Emma_MA (Emma M. Andersson) | 3:03 | [OpenGameArt](https://opengameart.org/content/at-the-end-of-hope) | CC0 1.0 |
| `audio/b/b03.mp3` | Slowly running | Game_assets_66 | 5:01 | [OpenGameArt](https://opengameart.org/content/slowly-running) | CC0 1.0 |
