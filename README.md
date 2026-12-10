# AllergyGuard

> **Stand geprüft:** 2026-12-10, README gegen die Dateien im Repo abgeglichen, `node --test` (60 Tests) und `node tools/check-secrets.mjs` laufen grün
> **Status:** läuft (2026-12-10), Version 0.2.0 auf GitHub Pages, Phase 1 fertig, weitere Phasen geplant

## Kurz erklärt

AllergyGuard ist eine kleine App fürs Handy, die Lebensmittel auf Allergene prüft. Man scannt den Strichcode oder fotografiert die Zutatenliste und sieht sofort, ob zum Beispiel Milch drin ist, und warum die App so entscheidet. Dazu gibt es eine Karte in der Landessprache, die man im Restaurant zeigen kann. Die App ist gratis, braucht kein Konto und funktioniert grösstenteils ohne Internet.

<div align="center">

<img src="docs/screenshots/banner.png" alt="AllergyGuard – Schnell wissen, was auf den Teller darf" width="100%">

**Barcode scannen, Zutaten fotografieren, Allergie-Karte zeigen.**<br>
Für Eltern, Familien und alle, die mit einer Lebensmittelallergie unterwegs sind.

[![Tests](https://github.com/GSB-Deleven/AllergyGuard/actions/workflows/ci-pages.yml/badge.svg)](https://github.com/GSB-Deleven/AllergyGuard/actions/workflows/ci-pages.yml)
![100 % gratis](https://img.shields.io/badge/Preis-100%25%20gratis-E8663D)
![Offline](https://img.shields.io/badge/funktioniert-offline-26244A)
![Kein Konto](https://img.shields.io/badge/Konto-nicht%20n%C3%B6tig-237A4B)
![Lizenz MIT](https://img.shields.io/badge/Lizenz-MIT-6E6C88)

### [👉 App öffnen](https://gsb-deleven.github.io/AllergyGuard/)

<sub>Am iPhone in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Fertig.</sub>

</div>

---

## So sieht es aus

<table>
<tr>
<td width="33%" align="center"><img src="docs/screenshots/01-start.png" width="220" alt="Startbildschirm"><br><b>1. Scannen</b><br><sub>Barcode in den Rahmen halten, oder die Zutatenliste fotografieren.</sub></td>
<td width="33%" align="center"><img src="docs/screenshots/04-ergebnis.png" width="220" alt="Ergebnis mit Begründung"><br><b>2. Ergebnis mit Begründung</b><br><sub>Rot, Gelb, Grün oder „Keine Daten“, mit dem Wort, das den Ausschlag gab.</sub></td>
<td width="33%" align="center"><img src="docs/screenshots/05-karte.png" width="220" alt="Allergie-Karte auf Spanisch"><br><b>3. Im Restaurant</b><br><sub>Allergie-Karte in der Landessprache zeigen oder vorlesen lassen.</sub></td>
</tr>
</table>

So hängen die Teile zusammen:

```mermaid
flowchart LR
    A["Barcode scannen<br>oder Zutaten fotografieren"] --> B["Zutatentext<br>(Open Food Facts oder Texterkennung auf dem Handy)"]
    B --> C["Prüflogik<br>(src/core, Wörterlisten in data/)"]
    C --> D["Ergebnis mit Begründung<br>rot, gelb, grün, keine Daten"]
    D --> E["Allergie-Karte<br>in der Landessprache"]
    F["Profile und Verlauf<br>nur auf dem Handy"] --- C
```

## Steckbrief

| | |
|---|---|
| Art | Web-App (PWA), lässt sich wie eine App auf den Home-Bildschirm legen |
| Läuft wo | GitHub Pages, veröffentlicht von der Action «Tests & Veröffentlichen» bei jedem Push auf `main` |
| Adresse | <https://gsb-deleven.github.io/AllergyGuard/> |
| Technik | reines JavaScript, HTML und CSS, kein Framework, kein Build-Schritt. Bibliotheken liegen in `vendor/` (Tesseract.js für die Texterkennung, ZXing für Barcodes) |
| Daten | Profile, Verlauf und Einstellungen nur auf dem Handy (Browser-Speicher). Produktdaten von [Open Food Facts](https://world.openfoodfacts.org). Wörterlisten in `data/` |
| Zugangsdaten | Keine nötig. Es gibt keinen Server und keine Schlüssel im Repo (`node tools/check-secrets.mjs` prüft das) |
| Version | 0.2.0, an drei Stellen: `package.json`, `APP_VERSION` in `sw.js`, `VERSION` in `src/ui/views/info.js` |
| Lizenz | MIT |

## So benutzt du es

### Installieren in 30 Sekunden

1. **[Diesen Link](https://gsb-deleven.github.io/AllergyGuard/) am iPhone in Safari öffnen.** Auf Android: Chrome.
2. Unten auf **Teilen** tippen (Quadrat mit Pfeil), dann **„Zum Home-Bildschirm“**.
3. Die App vom Home-Bildschirm starten und das Profil einrichten.
4. Einmal im WLAN: **Info → „Für unterwegs vorbereiten“**, damit auch das Zutaten-Foto offline klappt.

Die ausführliche Anleitung mit Bildern steht im **[Wiki](https://github.com/GSB-Deleven/AllergyGuard/wiki)**.

### Was die App kann

| | Funktion | Beschreibung |
|---|---|---|
| 📷 | **Barcode-Scan** | Produktdaten aus [Open Food Facts](https://world.openfoodfacts.org), der grössten offenen Lebensmitteldatenbank |
| 📄 | **Zutaten-Foto** | Texterkennung **direkt auf dem Handy**, auch offline. Das Foto verlässt das Gerät nie |
| 🌍 | **Alle Sprachen gleichzeitig** | Über 7'000 Begriffe, davon über 4'000 für Milch, in mehr als 50 Sprachen: *nata, burro, lactosérum, süt tozu …* |
| 🥛 | **Spuren-Stufe pro Allergen** | „Spuren sind okay“, „Auch Spuren meiden“ oder „Schwere Reaktion“, jederzeit änderbar |
| 🗣️ | **Allergie-Karte** | Für Restaurant und Hotel, in 11 Sprachen, mit Vorlese-Funktion, passend zum Ort (z. B. Mallorca → Spanisch + Katalanisch) |
| 🔎 | **Wörter-Check** | „Was heisst *latticello*?“ → Buttermilch |
| 👨‍👩‍👧 | **Mehrere Personen** | Profile für die ganze Familie, Teilen per QR-Code |
| 📴 | **Offline** | Funktioniert in der Tiefgarage, im Flugzeug und im Ausland ohne Daten |
| 🔒 | **Privat** | Kein Konto, keine Werbung, kein Tracking. Alles bleibt auf dem Handy |

<details>
<summary><b>🖼️ Mehr Screenshots</b></summary>
<br>
<p align="center">
<img src="docs/screenshots/02-willkommen.png" width="200" alt="Willkommen">
<img src="docs/screenshots/03-spuren.png" width="200" alt="Spuren-Stufe wählen">
<img src="docs/screenshots/06-woerter.png" width="200" alt="Wörter-Check">
<img src="docs/screenshots/07-foto.png" width="200" alt="Zutaten fotografieren">
<img src="docs/screenshots/08-start-dunkel.png" width="200" alt="Dunkler Modus">
</p>
</details>

### Die fünf Ergebnisse

| Anzeige | Bedeutung |
|---|---|
| ⛔ **Enthält …!** | Das Allergen steht in den Zutaten oder in den Allergen-Angaben. |
| ⚠️ **Achtung, unsicher** | „Kann Spuren enthalten“ (je nach deiner Einstellung) oder ein Wort, das *oft* das Allergen enthält, z. B. Margarine. |
| ✅ **Nichts gefunden** | In den vorhandenen Angaben steht nichts davon. Das ist keine Garantie, und die App sagt es auch so. |
| 🔎 **Im erkannten Text nichts gefunden** | Ergebnis nach einem **Foto**: Die Texterkennung kann Wörter übersehen oder falsch lesen. Darum gibt es nach einem Foto nie Grün, sondern die Bitte, mit der Verpackung zu vergleichen. |
| ❔ **Keine Daten** | Es gibt keine lesbare Zutatenliste, der Text ist keine Zutatenliste („siehe Verpackung“) oder er steht in einer Schrift, die die App nicht sicher prüfen kann (z. B. Chinesisch, Arabisch, Kyrillisch). Die App zeigt dann **nie** Grün. |

> **Grundregel:** Im Zweifel gilt immer das strengere Ergebnis. „Laktosefrei“ ist zum Beispiel nie eine Entwarnung für Milcheiweiss, denn laktosefreie Milch ist immer noch Milch.

## So prüfst du, ob es läuft

- Der Link <https://gsb-deleven.github.io/AllergyGuard/> öffnet die Startseite mit dem Scan-Knopf.
- Unter **Info** steht die Version. Sie muss zur Version in diesem README (0.2.0) passen.
- Auf GitHub unter [Actions](https://github.com/GSB-Deleven/AllergyGuard/actions) muss der letzte Lauf «Tests & Veröffentlichen» grün sein.
- Auf dem eigenen Rechner: `node --test` meldet «fail 0» und `node tools/check-secrets.mjs` meldet keine Schlüssel.

## Wenn es kaputt ist

| Symptom | Ursache | Lösung |
|---|---|---|
| Neue Version kommt nicht aufs Handy | Version nicht an allen drei Stellen erhöht, der Offline-Speicher bleibt alt | `package.json`, `APP_VERSION` in `sw.js` und `VERSION` in `src/ui/views/info.js` gleichsetzen (ein Test prüft das), dann veröffentlichen. In der App erscheint «Neue Version verfügbar», **Neu laden** tippen |
| Zutaten-Foto geht offline nicht | Die Texterkennung wurde noch nie fürs Offline-Arbeiten geladen | Einmal im WLAN **Info, Für unterwegs vorbereiten** |
| Profile weg nach Neuinstallation | Das iPhone löscht mit der App auch ihre Daten | **Profil, Sicherung laden** mit einer früher gespeicherten Sicherungs-Datei |
| Profil-QR wird nicht gelesen | Mit der normalen Kamera gescannt statt in der App | In AllergyGuard **Profil-QR scannen** benutzen (die Home-Bildschirm-App hat einen eigenen Speicher) |
| Vorlesen in falscher Sprache | Dem Gerät fehlt die Stimme | Einstellungen, Bedienungshilfen, Gesprochene Inhalte, Stimmen |
| Ein Test schlägt fehl (`sw.test.js`) | Neue Datei in `src/` oder `data/` nicht in `sw.js` (Liste `PRECACHE`) eingetragen | Datei dort ergänzen |
| Aktion «Tests & Veröffentlichen» rot | Ein Test oder der Schlüssel-Check schlägt an | Im Lauf die Fehlermeldung lesen, lokal `node --test` ausführen |

## Nachbauen ohne KI

Was du brauchst: [Node.js 22](https://nodejs.org) (nur zum Testen), [Python 3](https://www.python.org) (zum lokalen Starten, oder ein anderer einfacher Webserver), [Git](https://git-scm.com), einen Browser und für die Veröffentlichung ein GitHub-Konto. Die App selbst braucht keine Pakete und keinen Build.

1. Das Repo holen. Im Terminal (am Mac das Programm «Terminal»):

   ```bash
   git clone https://github.com/GSB-Deleven/AllergyGuard.git
   cd AllergyGuard
   ```

2. Die App lokal starten. Der Befehl startet einen kleinen Webserver, die App ist dann unter <http://localhost:8765> im Browser erreichbar:

   ```bash
   python3 -m http.server 8765
   ```

3. Die Tests laufen lassen (in einem zweiten Terminal im selben Ordner). Sie prüfen die Erkennung von Allergenen und müssen alle bestehen:

   ```bash
   node --test
   ```

4. Prüfen, dass kein Schlüssel oder Passwort im Code steht:

   ```bash
   node tools/check-secrets.mjs
   ```

5. Wörterliste ändern: Eigene Wörter gehören in `data/synonyms.manual.json`, danach die erzeugte Liste neu bauen und wieder testen:

   ```bash
   node tools/update-synonyms.mjs
   node --test
   ```

6. Bilder für die Doku neu erzeugen (der Webserver aus Schritt 2 muss laufen, Playwright wird gebraucht):

   ```bash
   node tools/screenshots.mjs
   ```

7. Veröffentlichen: eigenes Repo anlegen, Dateien hochladen, unter Settings, Pages als Quelle «GitHub Actions» wählen. Die Datei `.github/workflows/ci-pages.yml` testet bei jedem Push und veröffentlicht von `main` die Ordner `src`, `data`, `vendor`, `css`, `fonts`, `icons` und die Dateien `index.html`, `manifest.webmanifest`, `sw.js`. Die ausführliche Klick-Anleitung steht in [docs/ANLEITUNG.md](docs/ANLEITUNG.md).

## Begriffe

| Wort | Bedeutung |
|---|---|
| PWA | Webseite, die sich wie eine App auf den Home-Bildschirm legen lässt und offline läuft |
| Service Worker (`sw.js`) | Hilfsprogramm im Browser, das Dateien zwischenspeichert, damit die App offline läuft |
| Open Food Facts | freie Datenbank mit Produktdaten und Zutatenlisten, gepflegt von Freiwilligen |
| OCR / Texterkennung | Programm, das aus einem Foto den Text liest (hier Tesseract.js, direkt auf dem Handy) |
| Wörterliste (`data/`) | Liste von Wörtern in vielen Sprachen, die Milch und andere Allergene bedeuten |
| Spuren | «Kann Spuren von … enthalten»: Hinweis auf mögliche Verunreinigung |
| GitHub Pages | Gratis-Webhosting von GitHub für die App |
| Action | Automatik auf GitHub, die bei einem Push Tests und Veröffentlichung erledigt |
| Beta | Allergene ausser Milch und Laktose: Wortlisten noch nicht vollständig |

## Aufbau des Repos

| Ort | Inhalt |
|---|---|
| `index.html`, `manifest.webmanifest`, `sw.js` | Startseite, App-Beschreibung, Offline-Speicher |
| `src/core/` | Prüflogik: `matcher.js`, `normalize.js`, `lexicon.js`, `allergens.js`, `card.js`, `places.js`, `profile.js` |
| `src/services/` | Anbindung an Open Food Facts (`openFoodFacts.js`) und Texterkennung (`ocr.js`) |
| `src/storage/`, `src/ui/` | Speichern auf dem Handy und die Oberfläche (Ansichten in `src/ui/views/`) |
| `data/` | Wörterlisten (`synonyms.manual.json`, `synonyms.generated.json`), Regionen, Allergie-Karten in `cards/` (11 Sprachen) |
| `css/`, `fonts/`, `icons/` | Aussehen, Schriften, App-Symbole |
| `vendor/` | mitgelieferte Bibliotheken (Tesseract.js, ZXing), nie von einem CDN |
| `tests/` | automatische Tests (`node --test`), Testdaten in `tests/fixtures/` |
| `tools/` | Hilfsskripte: Wörterliste bauen, Bilder erzeugen, Schlüssel-Check |
| `docs/` | `ANLEITUNG.md` (Einrichten), `ARCHITEKTUR.md`, `docs/screenshots/` (Beispielbilder), `docs/wiki/` (Wiki-Seiten) |
| `.github/workflows/` | Tests und Veröffentlichung, Labels, Wiki-Abgleich, Portal |
| `CLAUDE.md` | Regeln und Entscheidungen für die KI-Assistenz |

## Verlauf und Links

- Änderungsverlauf: [docs/wiki/Aenderungsprotokoll.md](docs/wiki/Aenderungsprotokoll.md) (auch im [Wiki](https://github.com/GSB-Deleven/AllergyGuard/wiki)).
- Technik im Detail: [docs/ARCHITEKTUR.md](docs/ARCHITEKTUR.md).
- Offene Aufgaben: [Roadmap-Issue #1](https://github.com/GSB-Deleven/AllergyGuard/issues/1) und alle [Issues](https://github.com/GSB-Deleven/AllergyGuard/issues).
- Zentraler Index aller KI-Arbeiten (privat): Repo `GSB-Deleven/ki-doku`.

## Mehr über AllergyGuard

### Warum es AllergyGuard gibt

AllergyGuard entstand im Alltag einer Familie mit einem Kind mit **Milcheiweiss-Allergie**. Jede Packung umdrehen, jede Zutatenliste Wort für Wort lesen und im Ausland raten, ob *suero lácteo*, *latticello* oder *γάλα* Milch bedeutet: Das kostet Nerven. Dazu kommt, dass sich die Empfindlichkeit ändern kann. Eine Zeit lang sind sogar Spuren tabu, später sind sie okay.

AllergyGuard nimmt diese Arbeit ab. Es ist ehrlich, wenn es etwas nicht weiss, und zeigt immer, **warum** es zu seinem Ergebnis kommt.

### 🗺️ Roadmap

Den aktuellen Stand gibt es jederzeit in [📍 Roadmap – wo stehen wir?](https://github.com/GSB-Deleven/AllergyGuard/issues/1).

- [x] **Phase 1: Erste Version:** Barcode, Zutaten-Foto, mehrsprachige Prüfung, Allergie-Karte, Profile, offline
- [ ] **Phase 1b: Mehr offline:** Länderpakete für neue Produkte ohne Netz, weitere Schriften, geprüfte Übersetzungen
- [ ] **Phase 3: KI:** „Ist Tumbet milchfrei?“, regionale Küche, schwierige Fotos lesen
- [ ] **Phase 4: Speisekarten-Scanner:** ganze Karte fotografieren, Ampel pro Gericht

<a id="faq"></a>
### ❓ Häufige Fragen

<details>
<summary><b>Kostet die App etwas?</b></summary>

Nein. Keine Kosten, kein Abo, keine Werbung. Die App liegt gratis auf GitHub Pages, die Produktdaten kommen gratis von Open Food Facts.
</details>

<details>
<summary><b>Ist das eine „echte“ App? Warum nicht im App Store?</b></summary>

Es ist eine Web-App (PWA). Sie läuft im Browser, lässt sich aber wie eine normale App auf den Home-Bildschirm legen, startet im Vollbild und funktioniert offline. Das spart die App-Store-Gebühren (99 USD pro Jahr bei Apple). Updates kommen automatisch, ohne Store.
</details>

<details>
<summary><b>Wo sind meine Daten gespeichert? Brauche ich ein Konto?</b></summary>

Kein Konto. Profile und Verlauf liegen **nur auf deinem Handy**. Beim Barcode-Scan geht nur die Barcode-Nummer an Open Food Facts. Fotos werden auf dem Handy ausgewertet und nirgends hochgeladen.
</details>

<details>
<summary><b>Was passiert, wenn ich die App lösche?</b></summary>

Dann löscht das iPhone auch ihre Daten. Speichere darum unter **Profil → „Sicherung speichern“** eine Datei, am besten in iCloud Drive oder in der Dateien-App. Nach einer Neuinstallation tippst du auf **„Sicherung laden“**, und alles ist wieder da. Die App erinnert dich, wenn die letzte Sicherung zu alt ist.
</details>

<details>
<summary><b>Wie bekommt mein Partner / meine Partnerin dasselbe Profil?</b></summary>

Unter **Profil** bei der Person auf das QR-Symbol tippen. Auf dem anderen Handy in AllergyGuard auf **„Profil-QR scannen“** tippen. Es gibt keinen Server dazwischen. Wichtig beim iPhone: Den Code in der App scannen, nicht mit der normalen Kamera. Die Home-Bildschirm-App hat nämlich einen eigenen Speicher, getrennt von Safari.
</details>

<details>
<summary><b>Funktioniert die App ohne Internet?</b></summary>

Grösstenteils ja: Zutaten-Foto, Allergie-Karte, Wörter-Check, Verlauf und alle schon einmal gescannten Produkte gehen offline. Neue Barcodes brauchen Internet. Ohne Netz merkt sich die App den Barcode und prüft ihn automatisch, sobald du wieder online bist. Offline-Länderpakete sind [geplant](https://github.com/GSB-Deleven/AllergyGuard/issues/17).
</details>

<details>
<summary><b>Kann ich mich zu 100 % auf das Ergebnis verlassen?</b></summary>

Nein, und das sagt die App auch ehrlich. Produktdaten von Freiwilligen können fehlen oder veraltet sein, Rezepturen ändern sich, und Texterkennung kann sich verlesen. AllergyGuard ist deshalb bewusst **streng**: Ohne Daten gibt es nie Grün, im Zweifel Gelb, und jedes Ergebnis zeigt, woher es kommt. Bei einer schweren Allergie gilt immer: Verpackung lesen, nachfragen, ärztliche Anweisungen befolgen.
</details>

<details>
<summary><b>Welche Allergene werden erkannt?</b></summary>

**Milcheiweiss** ist der Schwerpunkt und am gründlichsten gepflegt und getestet, dazu **Laktose** als eigene Unverträglichkeit.

Die 13 anderen EU-Pflichtallergene (Gluten, Eier, Erdnüsse, Schalenfrüchte, Soja, Fisch, Krebstiere, Weichtiere, Sesam, Sellerie, Senf, Lupinen, Sulfite) lassen sich auswählen, sind aber als **Beta** gekennzeichnet: Die Wortlisten kennen die häufigsten Begriffe (Deutsch, Englisch, Französisch, Italienisch und weitere), sind aber noch nicht vollständig. Bitte dort die Zutaten zusätzlich selbst lesen.
</details>

<details>
<summary><b>Ein Produkt wurde falsch bewertet. Was tun?</b></summary>

Im Ergebnis auf **„Falsches Ergebnis melden“** tippen. Das öffnet ein vorausgefülltes Formular hier auf GitHub. Jede Meldung verbessert die Wörterliste für alle. Fehlt ein Produkt ganz, kannst du es direkt bei Open Food Facts eintragen.
</details>

<details>
<summary><b>Warum wird „Kokosmilch“ nicht als Milch gewertet?</b></summary>

Weil sie keine Milch enthält. Die App kennt solche Doppelgänger (Kokosmilch, Kakaobutter, Erdnussbutter, Milchsäure …) und zeigt sie als Hinweis an. Der Rest der Zutatenliste wird trotzdem ganz normal geprüft.
</details>

<details>
<summary><b>Die Vorlese-Funktion spricht nicht in der richtigen Sprache.</b></summary>

Das iPhone nutzt die installierten Stimmen. Unter **Einstellungen → Bedienungshilfen → Gesprochene Inhalte → Stimmen** kannst du weitere Sprachen gratis laden.
</details>

### 🤝 Mitmachen

Du brauchst keine Programmierkenntnisse, um zu helfen:

- **Falsches Ergebnis melden** direkt aus der App
- **Übersetzung prüfen:** Sprichst du Spanisch, Italienisch, Griechisch …? [Hier entlang](https://github.com/GSB-Deleven/AllergyGuard/issues/19)
- **Produkte bei [Open Food Facts](https://world.openfoodfacts.org) ergänzen:** davon profitieren alle
- **Ideen und Fehler** als [Issue](https://github.com/GSB-Deleven/AllergyGuard/issues/new/choose)

Für Entwickler: [Wiki → Für Entwickler](https://github.com/GSB-Deleven/AllergyGuard/wiki/Fuer-Entwickler) und [docs/ARCHITEKTUR.md](docs/ARCHITEKTUR.md).

### ⚖️ Hinweis & Lizenz

AllergyGuard ist ein privates Open-Source-Projekt und **kein Medizinprodukt**. Es ersetzt weder den Blick auf die Verpackung noch ärztlichen Rat.

Quellcode: [MIT-Lizenz](LICENSE) · Produktdaten und Taxonomie: © [Open Food Facts](https://world.openfoodfacts.org), [ODbL](https://opendatacommons.org/licenses/odbl/1-0/) · Texterkennung: [Tesseract.js](https://github.com/naptha/tesseract.js) · Barcode: [ZXing](https://github.com/zxing-js/browser)

<div align="center"><sub>Mit ❤️ für alle, die beim Einkaufen zweimal hinschauen müssen. („Lena“ in den Screenshots ist ein Beispielprofil.)</sub></div>
