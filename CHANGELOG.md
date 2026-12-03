# Änderungen

Die Versionsnummer steht in `js/quiz.js` (`APP_VERSION`) und unten in den Einstellungen. In `index.html` bei jedem Update auch `?v=` an CSS/JS-Dateien erhöhen.

## 1.16.38 – 03.12.2026
- Antwortart und Startstelle gelten ab Spielbeginn (mitten im Spiel umstellen zählt erst im nächsten)
- Startstelle „Refrain“/„Zufall“: eigener Rekord, zählt nicht für die Bestenliste
- „Perfekter Tag“ nur mit allen 5 Songs; geteiltes Archiv-Ergebnis ohne heutige Serie

## 1.16.37 – 02.12.2026
- Rekord und Bestenliste nutzen die Einstellungen vom Spielstart (Umstellen mitten im Spiel gilt wirklich erst ab dem nächsten)
- „Alles löschen“ lässt Design und Sprache (gelten für alle Spiele) stehen
- „Nächste Challenge in …“ stimmt auch an Tagen der Zeitumstellung
- Lösch-Rückfragen sagen, dass mit Code auf allen Geräten gelöscht wird

## 1.16.36 – 29.11.2026
- Browser-Kürzel (⌘1–4) wählen keine Antwort mehr; verständliche Meldung statt englischer Browser-Fehler; Hinweise werden vorgelesen; Statistik über mehrere Geräte zählt dieses Gerät mit

## 1.16.35 – 29.11.2026
- Tägliche Challenge: „Explizite Songs ausblenden“ gilt dort nicht mehr – die Challenge ist für alle gleich (wie in der iPhone-App)

## 1.16.34 – 28.11.2026
- Neu: 5 Songs pro Runde als Standard (schneller durch). Die Bestenliste wertet jetzt Runden mit 5 Songs und startet dafür neu. Wer lieber 10, 15 oder 20 Songs spielt, stellt das in den Spielregeln ein – zählt dann aber nicht für die Bestenliste

## 1.16.33 – 28.11.2026
- Töne und Vibration stellst du jetzt einmal in der Jukebox ein – für alle Spiele

## 1.16.32 – 28.11.2026
- Tägliche Challenge kommt jetzt aus einer fertig berechneten Tagesdatei – auf der Website und in der kommenden iPhone-App überall exakt dieselben Songs. Ohne Datei (oder offline) wird sie wie bisher selbst berechnet

## 1.16.31 – 28.11.2026
- Vorbereitung für die Jukebox-App fürs iPhone: Dort fällt „Als App installieren“ weg

## 1.16.30 – 24.11.2026
- Läuft jetzt unter der eigenen Adresse jukeboxquiz.de (alte Links leiten automatisch weiter)

## 1.16.29 – 24.11.2026
- Vorbereitung für die eigene Adresse jukeboxquiz.de: Beim Umzug nimmt das Spiel Profil, Rekorde und Einstellungen von der alten Adresse automatisch mit

## 1.16.28 – 24.11.2026
- Behoben: Die Tägliche Challenge ließ sich durch Neuladen der Seite mittendrin beliebig oft neu versuchen – mit denselben, schon bekannten Songs. Jetzt zählt sie ab dem ersten Song als gespielt: Wird die Seite neu geladen oder geschlossen, gilt sie wie „Abbrechen“ mit den bisherigen Punkten
- Eigene Spotify-Playlist: Bei „Leicht“ und „Normal“ kamen nur die ersten 35 % bzw. 70 % der Playlist dran (Spotify liefert keine Bekanntheit). Jetzt wird aus der ganzen Playlist gewählt

## 1.16.27 – 16.11.2026
- Aus der Jukebox: erst ein Knopf „Challenge starten“ statt sofortigem Start (Abbrechen verbraucht die Challenge nicht)

## 1.16.26 – 16.11.2026
- Aus der Jukebox („Heute noch offen“) startet die Tägliche Challenge direkt

## 1.16.25 – 16.11.2026
- Bestenliste: neue Gesamtwertung „Bester Highscore (alle Kategorien)“ – je Spieler der höchste Rekord, mit Kategorie und Stufe, in der er geholt wurde. Einstellungen → Bestenliste öffnet sie direkt

## 1.16.24 – 16.11.2026
- Neu: Bestenliste für Needle Drop – Rekorde je Kategorie und Schwierigkeit in der Jukebox-Bestenliste (Highscores → Needle Drop). Gewertet werden Spiele mit 10 Songs, Leiter „Klassisch“, Antwort „Suchen“ und Modus „Standard“
- Ergebnis: Knopf „Zur Bestenliste“ (öffnet direkt die gespielte Kategorie) – oder ein Hinweis, warum das Spiel nicht zählt. Auch in den Einstellungen und nach der Tages-Challenge
- Suche am iPhone/iPad: Autokorrektur aus (machte z. B. aus Interpreten normale Wörter)
- Suche am iPhone/iPad: Treffer antippen löst keinen zweiten Tipp mehr auf dem Knopf darunter aus (z. B. „Nächster Song“ oder „Auflösen“)
- Suche am iPhone/iPad: Die Tastatur-Taste „Suchen“ schickt nicht mehr ungefragt den obersten Treffer als Antwort ab

## 1.16.23 – 11.11.2026
- Song bleibt stumm, egal wie oft man Play drückt (vor allem iPhone): Die Ton-Ausgabe wird jetzt auch nach Anruf, Sperrbildschirm oder App-Wechsel wieder geweckt. Hängt sie trotzdem, baut das Spiel sie nach 0,8 s neu auf und spielt den Ausschnitt nochmal
- Weniger Speicher: Songs vergangener Runden werden freigegeben (je ~10 MB) – auf dem iPhone verstummte sonst nach einigen Runden die Ausgabe

## 1.16.22 – 09.11.2026
- Neues Spiel in der Jukebox: Piano Rain (Klavier lernen mit fallenden Noten) – im Spiele-Menü (Logo lange drücken) und im Abgleich

## 1.16.21 – 08.11.2026
- Exklusive Avatare aus dem Adventskalender der Jukebox (ab 1. Dezember, hinter Türchen 6, 12, 18 und 24) erscheinen nach dem Freischalten in der Avatar-Auswahl unter „Aus dem Adventskalender“ und werden auf allen Geräten abgeglichen

## 1.16.20 – 08.11.2026
- Neue Avatare: über 100 weitere Emojis – mehr Tiere, Winter & Weihnachten, Essen & Trinken und mehr

## 1.16.19 – 08.11.2026
- App über Nacht offen: Der Knopf der Täglichen Challenge zeigt beim Zurückkehren den neuen Tag (vorher stand noch „erledigt“ vom Vortag da)
- Milliarden-Liste: Karaoke- und Cover-Band-Fassungen ersetzt (Hozier „Take Me to Church“, Bruno Mars „It Will Rain“) und künftig ausgeschlossen

## 1.16.18 – 08.11.2026
- Fenster: Ein Doppeltipp auf „Fertig“ tippt nicht mehr versehentlich, was darunter liegt

## 1.16.17 – 08.11.2026
- Behoben: Direkt nach dem Schließen eines Fensters ging der nächste Tipp verloren, solange das Fenster noch wegglitt

## 1.16.16 – 08.11.2026
- Abgleich: Gelöschte Werte (z. B. „Rekorde löschen“) kommen nicht mehr von anderen Geräten zurück

## 1.16.15 – 08.11.2026
- Abgleich: On-Tour-Sterne zählen jetzt in der Jukebox-Bestenliste

## 1.16.14 – 08.11.2026
- Spiele-Menü (Logo lange drücken): neues Spiel On Tour – eine Reise durch die Musikgeschichte

## 1.16.13 – 07.11.2026
- Endbildschirm: Ergebnis, Details und Knöpfe erscheinen kurz nacheinander

## 1.16.12 – 07.11.2026
- Unnötige Anzeige „Song-Quiz“ auf der Startseite entfernt

## 1.16.11 – 07.11.2026
- Kleine iPhones (z. B. SE): nichts läuft mehr seitlich aus dem Bild, Auswahlknöpfe mit langen Wörtern passen

## 1.16.10 – 07.11.2026
- Punkte am Rundenende zählen kurz hoch

## 1.16.9 – 07.11.2026
- Fenster wie auf dem iPhone: am Kopf (oder oben im Inhalt) nach unten wegwischen; beim Schließen gleiten sie nach unten weg
- Knöpfe reagieren schneller beim Drücken, Hover-Effekte nur noch mit Maus
- „Bewegung reduzieren“ und „Transparenz reduzieren“ (iPhone-Bedienungshilfen) werden beachtet

## 1.16.8 – 08.11.2026
- Archiv: Nach einem normalen Spiel ließen sich frühere Challenges nicht öffnen (Klick tat nichts) – behoben
- Tipp-Knopf: Hinweis nennt die richtige Stufe der gewählten Leiter („ab 1 s“ bei Entspannt, „ab 0,2 s“ bei Profi) statt immer „ab 0,5 s“

## 1.16.7 – 07.11.2026
- Suche: bis zu 30 Song-Treffer (Interpreten: 20) statt 6 – die Liste lässt sich mit dem Finger oder Mausrad scrollen, unten blendet sie leicht aus, solange weitere Treffer folgen
- Pfeiltasten in der Trefferliste: der gewählte Treffer bleibt im Bild

## 1.16.6 – 07.11.2026
- Einstellungen: Dein Code steht nicht mehr offen da („✓ Abgeglichen · verwalten in der Jukebox“) – den Code selbst gibt es nur im Fenster „Dein Code“ der Jukebox

## 1.16.5 – 07.11.2026
- Original-Cover: auch bei Best-of-Alben des Interpreten („The Very Best Of · 2009“) jetzt Single/Album aus der Zeit des Songs – mit richtigem Jahr bei Tipp und Auflösung
- Original-Cover: zuverlässiger gefunden (MusicBrainz-Abfragen mit Abstand, z. B. „The Boys of Summer“); Tipp „Genre“ bleibt erhalten
- Einstellungen: Hinweis zum Profil korrigiert („gilt für alle Spiele der Jukebox“)
- Spiele-Menü: Ist es offen, schließt ein Tipp aufs Logo nur das Menü (statt zur Startseite zu springen)

## 1.16.4 – 07.11.2026
- Nach einem Update kommt die neue Version jetzt sofort – vorher konnte der Browser bis zu 10 Minuten lang noch die alte Seite zeigen

## 1.16.3 – 07.11.2026
- Abgleich: gemeinsame Technik aktualisiert (Diamanten aus Gold Record werden mit abgeglichen)

## 1.16.2 – 07.11.2026
- Spiele-Menü: neues Spiel **Hit or Miss** – Stimmt’s oder stimmt’s nicht? Musik-Quiz zum Wischen

## 1.16.1 – 07.11.2026
- Spiele-Menü: Logo oben lange gedrückt halten (am Computer Rechtsklick) – zurück zur Jukebox oder direkt in ein anderes Spiel

## 1.16.0 – 07.11.2026
- Original-Cover statt Sampler-Cover: Liegt ein Song bei Deezer nur auf einem Sampler („Bravo Hits“, „Lieblings... 70er“, späte Soundtracks …), zeigt die Auflösung jetzt das Cover der Original-Single bzw. des Originalalbums (MusicBrainz/Cover Art Archive, sonst Deezer) – samt richtigem Album und Jahr bei den Tipps
- Bestenliste: Machst du mit, landen Tagesergebnis, Serie und Rekorde jetzt direkt nach dem Spielen in der Bestenliste – ohne erst die Jukebox zu öffnen

## 1.15.1 – 07.11.2026
- Mehr Avatare: rund 95 Emojis zur Auswahl, davon über 50 Tiere. Ein Tipp auf den Avatar öffnet jetzt ein Auswahl-Fenster (Tiere, Musik, Sonstiges) – gilt in allen Jukebox-Spielen

## 1.15.0 – 07.11.2026
- **Viel mehr Songs** in allen Kategorien: jede ist jetzt aus vielen Redaktions-Playlists gemischt, ohne doppelte Songs. 2000er, 2010er und 2020er haben je 700 statt 70–125 Songs, 70er bis 90er 560–660, Pop 678, Schlager 569, Rock und EDM je 514
- Die Jahrzehnte nutzen die offiziellen Jahres-Hitlisten von Deezer – damit stimmt das Jahrzehnt
- Sehr unbekannte Songs bleiben draußen; „Leicht“ und „Normal“ nehmen weiter nur die bekanntesten Songs einer Kategorie
- Kategorien laden schneller: eine fertige Liste statt vieler einzelner Playlists
- Aktuelle Hits und TikTok-Hits mischen jetzt mehr aktuelle Charts

## 1.14.3 – 07.11.2026
- „Mehr hören“ ist jetzt als Hauptknopf gefüllt in der Kategoriefarbe – Tipp und Auflösen bleiben dezent daneben

## 1.14.2 – 07.11.2026
- Ruhigerer Hintergrund: die großen farbigen Kreise hinter der Seite sind weg

## 1.14.1 – 07.11.2026
- iPhone/Handy: Ist ein Fenster offen (z. B. Einstellungen), scrollt die Seite dahinter nicht mehr mit; nach dem Schließen steht sie wieder an derselben Stelle

## 1.14.0 – 07.11.2026
- Neu: **Erfolge** – 16 Auszeichnungen, z. B. „Blitzmerker“ (Song in 0,1 s erkannt), „Volltreffer“, „Ohne Hilfe“ oder „Eine ganze Woche“ Tages-Challenge. Neue Erfolge erscheinen nach der Runde, alle stehen in den Einstellungen unter „Erfolge“. Mit dem persönlichen Code auf allen Geräten
- „Deine Statistik“ in den Einstellungen zählt jetzt auch die anderen verbundenen Geräte mit

## 1.13.1 – 07.11.2026
- Einstellungen: „Auf anderen Geräten weiterspielen“ bzw. „Dein Code“ statt „Auf allen Geräten“ – klarer, und mit Hinweis, wenn der Code noch nicht gesichert ist

## 1.13.0 – 07.11.2026
- Neu: **Auf allen Geräten spielen** – mit einem persönlichen Code aus der Jukebox werden Rekorde, Statistik, Tages-Challenge und Profil zwischen Handy, Tablet und PC abgeglichen. Ohne Konto, verschlüsselt mit deinem Code

## 1.12.4 – 07.11.2026
- Kein ungewolltes Zoomen mehr am Handy (Doppeltippen oder Spreizen) – fühlt sich an wie eine App
- Suche am Handy: Das Suchfeld gleitet beim Antippen weich nach oben, statt zu springen

## 1.12.3 – 07.11.2026
- Suche am Handy: Die Vorschläge lassen sich jetzt scrollen und passen über die Tastatur. Beim Antippen des Suchfelds rutscht es nach oben, damit die Liste Platz hat. Wischen wählt keinen Song mehr aus Versehen aus

## 1.12.2 – 07.11.2026
- Rückfragen (Auflösen, Spiel beenden, Löschen) erscheinen jetzt im Stil des Spiels statt als graues Browser-Fenster – mit klaren Knöpfen wie „Auflösen“ oder „Weiterspielen“

## 1.12.0 – 07.11.2026
- **Als App installieren** (Einstellungen): Needle Drop lässt sich als App auf den Home-Bildschirm legen – am Android-Handy und am PC per Knopf, am iPhone/iPad mit kurzer Anleitung. Der Knopf erscheint nur, wo es geht
- Schnellerer Start: Dateien bleiben auf dem Gerät gespeichert, die Seite selbst kommt immer frisch aus dem Netz. Ohne Netz öffnet sich die App trotzdem (Songs brauchen Internet)

## 1.12.1 – 07.11.2026
- Die Knöpfe im Spiel sind dezent eingefärbt: Weiterhören in der Kategoriefarbe, Tipp gold, Auflösen rot – so findet man sie schneller

## 1.11.1 – 07.11.2026
- Die Tägliche Challenge sitzt jetzt oben in der Kopfzeile statt als große Karte – die Startseite ist dadurch aufgeräumter
- Challenge-Archiv zeigt die letzten 30 Tage (auch in den Einstellungen und nach dem Ergebnis erreichbar). Ältere Einträge behalten nur Punkte und Ergebnis-Raster für die Statistik – das hält den Speicher klein

## 1.11.0 – 07.11.2026
- Neu: **Spielmodi** – über der Kategorie wählbar, Standard bleibt das gewohnte Spiel
  - **🌀 Verrückt**: Ausschnitte laufen rückwärts, unter Wasser, als Chipmunk oder in Zeitlupe (ein Effekt fest oder jede Runde zufällig). Die Auflösung läuft normal
  - **🎤 Nur Interpret**: Es reicht, den Interpreten zu erkennen – Suche und 4 Antworten zeigen dann Künstler
  - Rekorde werden je Modus getrennt gezählt
- Neu: **Challenge-Archiv** – alle bisherigen Tages-Challenges ansehen und verpasste nachspielen (zählen nicht zur Serie). Link unter der Challenge-Karte
- Neu: **Spielerprofil** mit Name und Avatar in den Einstellungen – gilt für alle Spiele (Jukebox, Musik-Bingo, Needle Drop), steht beim Teilen unter dem Ergebnis und im Bingo schon beim Beitreten drin
- Nach dem Ergebnis gibt es Links zum Song auf Spotify und Deezer
- Statistik der Tages-Challenge ist jetzt auch übersetzt

## 1.10.0 – 07.11.2026
- Kategorien überarbeitet – alle nachgemessen nach Bekanntheit der Songs:
  - **EDM**: Avicii, Guetta, Calvin Harris & Dance-Klassiker statt Underground-Tracks
  - **Latin**: nur Latin-Hits mit über 1 Mrd. Streams (Despacito, Danza Kuduro, Mi Gente …) + Reggaeton-Klassiker
  - **Hip-Hop & Rap**: 90er/2000er-Rap-Hits + 2010er/2020er statt seltener East-Coast-Tracks
  - **R&B**: Klassiker der 90er und 2000er statt aktueller Nischen-Songs
  - **Disney**: die Originale statt deutscher Cover-Versionen
  - **Schlager & Party**: Schlager-Klassiker statt vieler unbekannter Malle-Titel
- Mehr Abwechslung: Jeder Interpret kommt pro Spiel möglichst nur einmal vor

## 1.9.0 – 07.11.2026
- Neu: Nach der Auflösung den Song direkt **auf Spotify oder Deezer anhören**
- Platte lässt sich mit der Tastatur bedienen (Tab, dann Enter/Leertaste)
- Behoben: Fehlermeldung in der Konsole, wenn sich eine Vorschau nicht dekodieren ließ (der Song wurde schon vorher korrekt übersprungen)
- Behoben: Ungültige gespeicherte Einstellungen konnten die Startseite blockieren – sie werden jetzt auf Standard zurückgesetzt
- Behoben: „Ø Stufe“ in der Statistik im Zahlenformat der Sprache
- Billionärs-Liste wird kurz nach Mitternacht aktualisiert, damit die Tägliche Challenge den ganzen Tag für alle gleich bleibt

## 1.8.0 – 07.11.2026
- **Spotify-Import ist live:** Unter „Eigene Playlist“ einen Spotify-Link (Playlist oder Album, bis 100 Songs) einfügen – die Songs werden automatisch bei Deezer gefunden

## 1.7.1 – 07.11.2026
- Neu: „Alle Spiele“ in den Einstellungen führt zur Übersichtsseite **Jukebox** (ku3rb1s.github.io/jukebox – Musik-Bingo, Needle Drop und künftige Spiele)

## 1.7.0 – 07.11.2026
- Neu: **Sprachen** wie bei Musik-Bingo – Englisch, Französisch, Spanisch, Norwegisch (Einstellungen → Sprache, Voreinstellung: Sprache des Geräts). Zahlen und Sekunden im Format der Sprache
- Prüfskript `node scripts/check-lang.js` zeigt fehlende Übersetzungen

## 1.6.0 – 07.11.2026
- Neu: **Töne & Konfetti** – kurze Töne bei Treffer und Fehler, Konfetti bei Treffern in der ersten Stufe (abschaltbar unter Hilfen & Wiedergabe)
- Neu: **Deine Statistik** in den Einstellungen – Spiele, Trefferquote, Ø Stufe, Stärke, Werte je Kategorie, schnellste Treffer
- Neu: **Ergebnis als Bild teilen** (Story-Format mit Covern, Punkten und Emoji-Raster); am Handy direkt teilen, am PC als Bild speichern
- Billionärs Club aktualisiert sich jetzt monatlich automatisch (GitHub-Action)

## 1.5.1 – 07.11.2026
- Billionärs Club wieder in Gold
- Film & Serien: Kinosaal-Rot und Filmklappe als Icon; TikTok-Hits jetzt in TikTok-Cyan
- Neue Deutsche Welle: Welle statt Blitz als Icon

## 1.5.0 – 07.11.2026
- Kategorien aufgeräumt: Reiter (Jahrzehnte, International, Deutsch, Spezial) statt aller 22 Kategorien auf einmal, kompakte Kacheln
- Neu: Versionsnummer und „Neuerungen“ unten in den Einstellungen

## 1.4.1 – 07.11.2026
- Kategorie-Farben passend zum Inhalt (z. B. 80er Neon-Fuchsia, Hip-Hop Gold, NDW Neon-Gelb, TikTok-Rot); auf hellen Farben dunkle Icons

## 1.4.0 – 07.11.2026
- Einstellungen aufgeräumt: Übersicht mit 5 Bereichen und Unterseiten (Spielregeln, Hilfen & Wiedergabe, Design, Punkte, Daten & Musik)
- Klick auf die Regel-Pills unter dem Spielen-Knopf öffnet direkt die Spielregeln

## 1.3.0 – 07.11.2026
- Spotify-Playlists und -Alben als eigene Playlist (bis 100 Songs) – Songs werden automatisch bei Deezer zugeordnet. Braucht den Cloudflare Worker (siehe README)

## 1.2.0 – 07.11.2026
- 11 neue Kategorien: 70er, R&B, Rock, Latin, Deutsch-Pop, Schlager & Party, Neue Deutsche Welle, TikTok-Hits, Film & Serien, Disney, Eurovision
- **Deutschrap** als eigene Kategorie, getrennt von Hip-Hop & Rap

## 1.1.1 – 07.11.2026
- Doppelklick auf „Nächster Song“ (oder zweimal Leertaste) überspringt keinen Song mehr
- iPhone: Ton auch bei eingeschaltetem Lautlos-Schalter
- Tipp „Leicht“: Jahrzehnt/Genre werden nachgeladen statt „unbekannt“
- Challenge-Karte auf der Startseite aktualisiert sich nach dem Spielen
- Verständliche Meldungen bei ungültigen Playlists und wenn kein Song lädt

## 1.1.0 – 07.11.2026
- Neu: **Tägliche Challenge** – jeden Tag 5 Songs, für alle gleich, mit Serie, Teilen und Countdown
- Statistik zur Challenge: Ø Punkte, Serie, „Erkannt bei …“
- Schrift liegt in der App selbst statt bei Google Fonts; Hinweis zu Deezer und „Alle Daten löschen“

## 1.0.0 – 07.11.2026
- Neuer Name **Needle Drop** und Logo (Plattenspieler, Retro-Gold), neue Adresse ku3rb1s.github.io/needle-drop
- Klick auf die Platte stoppt den Song
- Regel-Pills unter dem Spielen-Knopf, Hinweis-Punkt an den Einstellungen

## 0.3.0 – 07.11.2026
- Startpunkt „Hook“ (lauteste Stelle), Snippet-Leiter wählbar (Entspannt, Klassisch, Profi), Modus „4 Antworten“
- Lautstärkeregler am PC, Logo führt zur Startseite, „Beenden“-Knopf im Spiel

## 0.2.0 – 07.11.2026
- Design wie Musik-Bingo: Platte mit Cover-Flip, Einstellungsmenü, sechs Farbthemen

## 0.1.0 – 07.11.2026
- Erster Prototyp: Snippet-Leiter 0,1–10 s mit Deezer-Vorschauen, Kategorien inkl. Billionärs Club, Suche mit Vorschlägen, Tipps, Punkte
