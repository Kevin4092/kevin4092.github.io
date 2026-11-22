# apps.kstaut.de

Die Seite zu meinen Apps: eine Apps-Seite mit einem Eintrag je App, dazu Impressum und Datenschutz. Schlichtes HTML und CSS, kein Build, keine Skripte, nichts von fremden Servern.

Gestaltet nach meinem Designschema „Kreide“ (`design-system`, dort `DESIGN.md`): Graustufen, die Schrift Hanken Grotesk, Hell und Dunkel nach dem Gerät des Besuchers.

**Achtung: Der Zweig `main` ist live.** GitHub Pages veröffentlicht `main` sofort unter apps.kstaut.de. Entwürfe liegen auf dem Zweig `entwurf` und werden nicht gepusht.

## Aufbau

| Datei | Zweck |
|---|---|
| `index.html`, `en/index.html` | Apps-Seite (Deutsch, Englisch). Eine App = ein `<article class="app">`. |
| `impressum.html` | Impressum für die Website und alle Apps |
| `datenschutz.html`, `en/privacy.html` | Datenschutzerklärung der Website; verweist auf die Erklärung jeder App |
| `kalender-als-pdf/support/`, `kalender-als-pdf/datenschutz/` | Hilfe und Datenschutzerklärung von „Kalender als PDF“ |
| `calendar-to-pdf/support/`, `calendar-to-pdf/privacy/` | dasselbe auf Englisch |
| `bilder/<app>/` | Bilder je App: das gedruckte Blatt und die App, hell und dunkel |
| `css/fonts.css`, `css/tokens.css`, `css/kreide.css`, `fonts/` | Kreide, unverändert aus `design-system` übernommen. Hier nicht ändern. |
| `css/seite.css` | nur die Anordnung dieser Seiten, keine eigenen Farben oder Schriften |
| `favicon.svg` | Symbol im Browser-Reiter |

Jede App bekommt keine eigene Website, nur einen Eintrag auf der Apps-Seite und zwei Textseiten (Hilfe, Datenschutz), weil der App Store dafür Adressen verlangt.

## Vor dem Veröffentlichen: Daten eintragen

Alle Stellen sind rot umrandet. Die Platzhalter heißen überall gleich, also am einfachsten im Editor über den ganzen Ordner suchen und ersetzen:

| Platzhalter | steht in |
|---|---|
| `[Vorname Nachname]` | Impressum, alle Datenschutzseiten und die Fußzeile jeder Seite (© 2026 …) |
| `[Straße Hausnummer]`, `[PLZ Ort]` | Impressum und alle Datenschutzseiten |
| `[E-Mail-Adresse]` | zusätzlich auf den Hilfe-Seiten (steht je Stelle zweimal: im Text und im `mailto:`-Link) |
| `[Telefonnummer]` | Impressum |
| `[USt-IdNr.]`, `[W-IdNr.]` | Impressum – nur eine der beiden Zeilen behalten; den ganzen Abschnitt löschen, wenn es keine der beiden Nummern gibt |
| `[E-Mail-Anbieter, Sitz]` | `datenschutz.html` und `en/privacy.html`, z. B. „GMX, United Internet AG, Montabaur“ |
| `[Datenschutzbehörde deines Bundeslands]` | `datenschutz.html` und `en/privacy.html` |

Prüfen, ob noch etwas offen ist (darf nichts mehr ausgeben):

```bash
grep -rn "\[[A-ZÄÖÜ][^]]*\]" --include="*.html" .
```

Zum Schluss in `css/seite.css` die Regel `.todo` löschen, dann verschwindet die rote Umrandung.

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

## Adressen für App Store Connect (Kalender als PDF)

| | Deutsch | Englisch |
|---|---|---|
| Support-URL | `https://apps.kstaut.de/kalender-als-pdf/support/` | `https://apps.kstaut.de/calendar-to-pdf/support/` |
| Datenschutz-URL | `https://apps.kstaut.de/kalender-als-pdf/datenschutz/` | `https://apps.kstaut.de/calendar-to-pdf/privacy/` |
| Marketing-URL (freiwillig) | `https://apps.kstaut.de/#kalender-als-pdf` | `https://apps.kstaut.de/en/#calendar-to-pdf` |

Die Seite muss online sein, bevor die App zur Prüfung eingereicht wird.

## Wenn die App im App Store ist

In `index.html` und `en/index.html` beim Eintrag die Zeile mit „Erscheint in Kürze im App Store“ löschen und die auskommentierte Zeile darunter einkommentieren. Dann steht dort der Button zum App Store.

## Eine weitere App eintragen

1. In `index.html` und `en/index.html` den Block `<article class="app">` kopieren und anpassen.
2. Den Ordner `kalender-als-pdf` (bzw. `calendar-to-pdf`) kopieren und Hilfe und Datenschutz anpassen.
3. In `datenschutz.html` und `en/privacy.html` unter „Meine Apps“ eine Zeile ergänzen.
4. Die Bilder nach `bilder/<app>/` legen: eine Seite aus der App und ein Bildschirmfoto, hell und dunkel.

Die Bilder von „Kalender als PDF“ erzeugt `appstore/_release/calendarpdf/screenshots/grafik/gen.py web`.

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
