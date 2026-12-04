# AFTERDARK · PULSE

Ein Musik-Rhythmusspiel und Lyrics-Tipptrainer als installierbare Web-App. Öffne eine eigene Audiodatei, lasse daraus einen vierstimmigen Chart erzeugen und spiele ihn mit **A · S · D · F**. Die Analyse und Wiedergabe laufen im Browser; die Musikdatei wird nicht an den Server geschickt.

**[App öffnen und spielen](https://harryerdtz.github.io/afterdark-pulse-web/)**

## So spielst du

1. **Song öffnen**: Wähle eine lokale Musikdatei. Ob MP3, M4A, FLAC oder ein anderes Format funktioniert, hängt vom Browser ab.
2. Wähle **Entspannt**, **Normal** oder **Intensiv** und klicke **Analysieren**. Die App sucht Schlaganfänge, schätzt Tempo und dominante Tonklassen und verteilt Noten auf vier Spuren.
3. Klicke **Spielen**. Drücke **A, S, D, F**, wenn eine Note die Trefferlinie erreicht. Auf Touchscreens funktionieren die vier Schaltflächen unter dem Spielfeld.
4. **Haltenote**: Taste gedrückt halten, bis das Ende der Note die Linie erreicht. **Slide**: Ausgangstaste halten, ungefähr in der Mitte zusätzlich die markierte Nachbartaste drücken, dann auf dieser bis zum Ende halten.
5. Nach dem Song erscheinen Rang, erreichte und maximale Punkte, Genauigkeit, Combo sowie Treffer-, Hold- und Slide-Werte.

**Tutorial spielen** funktioniert ohne Song. Sieben fallende Noten üben Treffer, Halten und Slides mit echten Trefferfenstern. Die Spur leuchtet jeweils auf; bei einem Slide wandert das Licht zur Zieltaste. Die Übungen funktionieren mit Tastatur und den Schaltflächen unter dem Spielfeld, auch auf Handy und iPad.

Der Song-Balken zeigt die **Wiedergabezeit**. Punkte gegen die mögliche Maximalpunktzahl stehen separat in der Statistik. Im Visualizer kannst du zwischen Wellenlinie, Neon-Balken und Orbit wechseln.

## Lyrics tippen

Wechsle zu **Lyrics tippen**. Du kannst Songtitel und Künstler von Hand ändern oder mit **↔ Tauschen** wechseln. **Lyrics suchen** fragt [LRCLIB](https://lrclib.net/) ab. Über **Lyrics bearbeiten** kannst du eigenen Text einfügen. Für zeitlich mitlaufende Zeilen nutze LRC-Zeitmarken wie `[01:23.45]`. **Musik abspielen** startet die zuvor geöffnete lokale Datei; Tempo und Liedposition lassen sich darunter einstellen. Klicke eine zeitmarkierte Zeile oder **Nächste Zeile**, um Audio und Übungszeile gemeinsam dorthin zu versetzen. Zeilen ohne Zeitmarke können keine Songposition bestimmen. Beim Tippen zählen richtige Zeichen, Combo und Genauigkeit. Die Lieddatei bleibt lokal; für die Online-Suche werden der eingegebene Titel und Künstler an LRCLIB übertragen.

## Als App installieren

- **Desktop/Android:** Die Seite in einem Browser mit PWA-Unterstützung öffnen und dessen Option **Installieren** oder **Zum Startbildschirm hinzufügen** verwenden.
- **iPhone/iPad:** In Safari die Seite öffnen, auf **Teilen** tippen und **Zum Home-Bildschirm** wählen.

Nach dem ersten vollständigen Laden werden die App-Dateien für den Offline-Start zwischengespeichert. Eigene Lyrics können offline eingegeben werden; die LRCLIB-Suche benötigt Internet. Musikdateien und laufende Spielstände bleiben nur bis zum Neuladen im Speicher. Du musst einen Song nach einem Neustart erneut auswählen.

## Grenzen

- Die automatisch erzeugten Charts sind Schätzungen. Bei komplexen oder wechselnden Rhythmen und mehrstimmigen Instrumenten können Timing und Tonklasse danebenliegen. Das ist keine präzise MIDI-Transkription.
- Spotify-Audio und die native Spotify-Mediensitzung sind im Browser nicht zugänglich. Der Rhythmusmodus verwendet lokale Musikdateien.
- Die LRCLIB-Abfrage kann bei fehlender Verbindung oder durch Browserbeschränkungen fehlschlagen. Eigener Lyrics-Text bleibt dann nutzbar.
- Browser begrenzen den verfügbaren Speicher. Sehr lange oder große Dateien können bei der lokalen Dekodierung scheitern.

## Technik und lokal starten

Die Seite besteht aus statischem HTML, CSS und JavaScript. [Meyda](https://github.com/meyda/meyda) (MIT-Lizenz) wird lokal für Spektraldaten mitgeliefert. Der Service Worker speichert nur die statischen App-Dateien; er speichert keine Songdateien oder LRCLIB-Antworten.

Zum lokalen Testen im Repository-Ordner einen HTTP-Server starten, etwa `python3 -m http.server 8000`, und `http://localhost:8000` öffnen. Service Worker funktionieren auf HTTPS oder localhost. GitHub Pages veröffentlicht den `main`-Branch unter dem oben verlinkten Projektpfad.

Die native macOS-App wird separat im AFTERDARK-Projekt entwickelt; dieses Repository enthält die Browser-Version.
