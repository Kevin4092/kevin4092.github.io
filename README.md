# apps.kstaut.de

Die Seite zu meinen Apps: eine Apps-Seite mit einem Eintrag je App, dazu Impressum und Datenschutz. Schlichtes HTML und CSS, kein Build, keine Skripte, nichts von fremden Servern.

Gestaltet nach meinem Designschema „Kreide“ (`design-system`, dort `DESIGN.md`): Graustufen, die Schrift Hanken Grotesk, Hell und Dunkel nach dem Gerät des Besuchers.

**Achtung: Der Zweig `main` ist live.** GitHub Pages veröffentlicht `main` sofort unter apps.kstaut.de. Entwürfe liegen auf dem Zweig `entwurf` und werden nicht gepusht.

## Aufbau

| Datei | Zweck |
|---|---|
| `index.html`, `en/index.html` | Apps-Seite (Deutsch, Englisch). Eine App = ein `<article class="app">`, in der Gruppe ihres Geräts (`#ios` oder `#mac`). Dazu gibt es die Gruppen Open Source (`#open-source`) und Spiele (`#spiele`, EN `#games`); Browser Harness verlinkt auf das GitHub-Repo; unter Spiele kommt nur, was man am Computer spielt, iPhone-Spiele stehen bei iPhone und iPad; das Mähspiel und das Zombiespiel stehen dort als Platzhalter ohne Bild und ohne Link, bis sie veröffentlicht sind. Die Reiter darüber sind Sprungmarken, ohne Skript; die Zahl im Reiter von Hand anpassen. Reihenfolge je Bereich: erst die veröffentlichten Apps, dann die angekündigten, jeweils alphabetisch. |
| `impressum.html` | Impressum für die Website und alle Apps |
| `datenschutz.html`, `en/privacy.html` | Datenschutzerklärung der Website; verweist auf die Erklärung jeder App |
| `kalender-als-pdf/support/`, `kalender-als-pdf/datenschutz/` | Hilfe und Datenschutzerklärung von „Kalender drucken als PDF“. |
| `calendar-to-pdf/support/`, `calendar-to-pdf/privacy/` | dasselbe auf Englisch |
| `brief-als-pdf/support/`, `brief-als-pdf/datenschutz/` | Hilfe und Datenschutzerklärung von „Brief als PDF“ (EN: Letter to PDF) |
| `letter-to-pdf/support/`, `letter-to-pdf/privacy/` | dasselbe auf Englisch |
| `tourplan/support/`, `tourplan/datenschutz/` | Hilfe und Datenschutzerklärung von „Tourplan“ (im Store „Tourplan – Stopp für Stopp“, EN „Tourplan – Stop by Stop“) |
| `route-planner/support/`, `route-planner/privacy/` | dasselbe auf Englisch |
| `watched-filme-serien/support/`, `watched-filme-serien/datenschutz/` | Hilfe und Datenschutzerklärung von „Watched“ (im Store „Watched – Filme & Serien“, EN „Watched – Movies & TV Shows“) |
| `watched-movies-shows/support/`, `watched-movies-shows/privacy/` | dasselbe auf Englisch |
| `dart-spielstand/support/`, `dart-spielstand/datenschutz/` | Hilfe und Datenschutzerklärung von „Dart“ (im Store „Dart – Spielstand“, EN „Dart – Scoreboard“) |
| `dart-scoreboard/support/`, `dart-scoreboard/privacy/` | dasselbe auf Englisch |
| `plain-fuer-safari/support/`, `plain-fuer-safari/datenschutz/` | Hilfe und Datenschutzerklärung von „Plain“ (Safari-Erweiterung; im Store „Plain für Safari“, EN „Plain Web for Safari“) |
| `plain-web-for-safari/support/`, `plain-web-for-safari/privacy/` | dasselbe auf Englisch |
| `rocket-sprint/support/`, `rocket-sprint/datenschutz/` | Hilfe und Datenschutzerklärung von „Rocket Sprint“ (im Store „Rocket Sprint – Weltraumspiel“, EN „Rocket Sprint – Space Dodge“) |
| `rocket-sprint-space-dodge/support/`, `rocket-sprint-space-dodge/privacy/` | dasselbe auf Englisch |
| `kopfrechnen-60-sekunden/support/`, `kopfrechnen-60-sekunden/datenschutz/` | Hilfe und Datenschutzerklärung von „Kopfrechnen“ (im Store „Kopfrechnen – 60 Sekunden“, EN „Mental Math – 60 Seconds“) |
| `mental-math-60-seconds/support/`, `mental-math-60-seconds/privacy/` | dasselbe auf Englisch |
| `markover-bildschirmfotos/support/`, `markover-bildschirmfotos/datenschutz/` | Hilfe und Datenschutzerklärung von „Markover“ (Mac-App; im Store „Markover – Screenshot-Editor“, EN „Markover – Screenshot Editor“) |
| `markover-screenshots/support/`, `markover-screenshots/privacy/` | dasselbe auf Englisch |
| `bilder/<app>/` | Ein Bild je App im Stil der Store-Grafiken: `de-hell`, `de-dunkel`, `en-hell`, `en-dunkel` (WebP, 1200 × 1000, durchsichtig) |
| `css/fonts.css`, `css/tokens.css`, `css/kreide.css`, `fonts/` | Kreide, unverändert aus `design-system` übernommen. Hier nicht ändern. |
| `css/seite.css` | nur die Anordnung dieser Seiten, keine eigenen Farben oder Schriften |
| `favicon.svg` | Symbol im Browser-Reiter |

Jede App bekommt keine eigene Website, nur einen Eintrag auf der Apps-Seite und zwei Textseiten (Hilfe, Datenschutz), weil der App Store dafür Adressen verlangt.

## Anbieterdaten

Alle Angaben sind eingetragen: Name, Anschrift (virtuelles Büro Postflex in Greven, laut Postflex ladungsfähig fürs Impressum), E-Mail kontakt@kstaut.de, Telefon, USt-IdNr., E-Mail-Anbieter (iCloud Mail, laut MX-Eintrag von kstaut.de) und die zuständige Datenschutzbehörde (Saarland). Ändert sich etwas, in allen HTML-Dateien suchen und ersetzen.

Die Anschrift muss ladungsfähig sein (kein Postfach). Name, Anschrift, Telefon und E-Mail sollten zu den Angaben passen, die bei Apple für den Händlerstatus (Digital Services Act) hinterlegt sind – Apple zeigt sie im App Store ebenfalls an. Die Rechtstexte sind sorgfältig vorbereitet, ersetzen aber keine Rechtsberatung.

## Veröffentlichen

```bash
git switch main
```

```bash
git merge entwurf
```

```bash
git push
```

## Adressen für App Store Connect (Kalender drucken als PDF)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/kalender-als-pdf/support/` | `https://apps.kstaut.de/calendar-to-pdf/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/kalender-als-pdf/datenschutz/` | `https://apps.kstaut.de/calendar-to-pdf/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#kalender-als-pdf` | `https://apps.kstaut.de/en/#calendar-to-pdf` |

Die Seite muss online sein, bevor die App zur Prüfung eingereicht wird.

## Adressen für App Store Connect (Brief als PDF / Letter to PDF)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/brief-als-pdf/support/` | `https://apps.kstaut.de/letter-to-pdf/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/brief-als-pdf/datenschutz/` | `https://apps.kstaut.de/letter-to-pdf/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#brief` | `https://apps.kstaut.de/en/#brief` |

## Adressen für App Store Connect (Tourplan)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/tourplan/support/` | `https://apps.kstaut.de/route-planner/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/tourplan/datenschutz/` | `https://apps.kstaut.de/route-planner/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#tourplan` | `https://apps.kstaut.de/en/#tourplan` |

Bild: `bilder/tourplan/` (hell: Tour planen und Route, dunkel: Route und Live-Tour).

## Adressen für App Store Connect (Watched)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/watched-filme-serien/support/` | `https://apps.kstaut.de/watched-movies-shows/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/watched-filme-serien/datenschutz/` | `https://apps.kstaut.de/watched-movies-shows/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#watched` | `https://apps.kstaut.de/en/#watched` |

Bild: `bilder/watched/` (hell: Merkliste und Filme, dunkel: Filme und Serien).

## Adressen für App Store Connect (Dart)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/dart-spielstand/support/` | `https://apps.kstaut.de/dart-scoreboard/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/dart-spielstand/datenschutz/` | `https://apps.kstaut.de/dart-scoreboard/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#dart` | `https://apps.kstaut.de/en/#dart` |

Bild: `bilder/dart/` (nur 501: Eingabe Dart für Dart und Zahlenfeld, hell und dunkel; eigene Aufnahmen mit `appstore/_release/webseite-bilder/aufnehmen-dart.sh`).

## Adressen für App Store Connect (Cleantxt)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/cleantxt-texteditor/support/` | `https://apps.kstaut.de/cleantxt-text-editor/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/cleantxt-texteditor/datenschutz/` | `https://apps.kstaut.de/cleantxt-text-editor/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#cleantxt` | `https://apps.kstaut.de/en/#cleantxt` |

Bild: `bilder/cleantxt/` (hell: Editor und Markdown-Vorschau, dunkel: Markdown-Vorschau und JSON-Baum; nur Motive ohne den alten Namen „Reintext“). Sobald es neue Rohbilder der Store-Grafiken gibt, mit `gen.py cleantxt` neu erzeugen. Seit 14.12.2026 im App Store (App-ID 6845968471), der Eintrag verlinkt dorthin.

## Adressen für App Store Connect (Plain)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/plain-fuer-safari/support/` | `https://apps.kstaut.de/plain-web-for-safari/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/plain-fuer-safari/datenschutz/` | `https://apps.kstaut.de/plain-web-for-safari/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#plain` | `https://apps.kstaut.de/en/#plain` |

Bild: `bilder/plain/` (hell und dunkel dasselbe Motiv: Seite mit Cookie-Fenster und aufgeräumt; mit `gen.py plain`). Die Store-Zeile ist auskommentiert und enthält schon die App-ID.

## Adressen für App Store Connect (Markover)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/markover-bildschirmfotos/support/` | `https://apps.kstaut.de/markover-screenshots/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/markover-bildschirmfotos/datenschutz/` | `https://apps.kstaut.de/markover-screenshots/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#markover` | `https://apps.kstaut.de/en/#markover` |

Markover ist eine Mac-App (Mac App Store, 9,99 €). Bild: `bilder/markover/` (Editor-Fenster mit einer kurzen Anleitung: Zwei-Faktor-Anmeldung einschalten). Die Store-Zeile ist auskommentiert und enthält `idXXXXXXXXXX` als Platzhalter für die App-ID.

## Adressen für App Store Connect (Rocket Sprint)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/rocket-sprint/support/` | `https://apps.kstaut.de/rocket-sprint-space-dodge/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/rocket-sprint/datenschutz/` | `https://apps.kstaut.de/rocket-sprint-space-dodge/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#rocket-sprint` | `https://apps.kstaut.de/en/#rocket-sprint` |

Steht im Reiter iPhone und iPad. Bild: `bilder/rocket-sprint/` (Rohbilder aus `appstore/_release/spiele-grafik/`). Die Store-Zeile ist auskommentiert und enthält schon die App-ID.

## Adressen für App Store Connect (Kopfrechnen)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/kopfrechnen-60-sekunden/support/` | `https://apps.kstaut.de/mental-math-60-seconds/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/kopfrechnen-60-sekunden/datenschutz/` | `https://apps.kstaut.de/mental-math-60-seconds/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#kopfrechnen` | `https://apps.kstaut.de/en/#kopfrechnen` |

Steht im Reiter iPhone und iPad. Bild: `bilder/kopfrechnen/` (Rohbilder aus `appstore/_release/spiele-grafik/`). Die Store-Zeile ist auskommentiert und enthält schon die App-ID.

## Wenn die App im App Store ist

In `index.html` und `en/index.html` beim Eintrag die Zeile mit „Erscheint in Kürze im App Store“ löschen und die auskommentierte Zeile darunter einkommentieren. Dann steht dort der Button zum App Store.

## Eine weitere App eintragen

1. In `index.html` und `en/index.html` den Block `<article class="app">` kopieren und anpassen.
2. Den Ordner `kalender-als-pdf` (bzw. `calendar-to-pdf`) kopieren und Hilfe und Datenschutz anpassen.
3. In `datenschutz.html` und `en/privacy.html` unter „Meine Apps“ eine Zeile ergänzen.
4. Das Bild erzeugen: in `appstore/_release/webseite-bilder/gen.py` die App in `APPS` ergänzen und `/usr/bin/python3 gen.py <app>` aufrufen. Es nimmt die Rohbilder der Store-Grafiken (`appstore/_release/<app>/screenshots/grafik/assets/`) und legt die vier Fassungen nach `bilder/<app>/`.

Alle Bilder haben dasselbe Format: Geräte mit Rahmen, unten angeschnitten, ohne Überschrift, Hintergrund durchsichtig. Die Fläche dahinter kommt aus `css/seite.css`. Der Text je App ist ein kurzer Absatz; „ohne Abo, ohne Werbung“ steht schon oben auf der Seite und wird nicht wiederholt.

## Wenn sich das Designschema ändert

Die drei Kreide-Dateien und die Schrift neu aus `design-system` kopieren, im Ordner dieser Website:

```bash
cp ../design-system/css/fonts.css ../design-system/css/tokens.css ../design-system/css/kreide.css css/
```

```bash
cp ../design-system/fonts/*.woff2 ../design-system/fonts/OFL.txt fonts/
```

Danach die Seiten hell und dunkel ansehen. Symbole von Kreide (`js/icons.js`) braucht die Website nicht, sie kommt mit Wörtern aus.

## Lokal ansehen

```bash
python3 -m http.server 8791
```

Dann http://localhost:8791 öffnen.
