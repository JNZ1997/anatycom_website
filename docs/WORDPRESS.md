# One-Pager in WordPress einbauen

Die bestehende Seite läuft mit Astra und Elementor (siehe `ANALYSE_AKTUELLE_SEITE.md`).
Der One-Pager wird dort als **eigene Seite** angelegt und als Startseite gesetzt.
Impressum, Datenschutz und Downloads bleiben so erreichbar. Das Impressum ist in Deutschland
Pflicht und wird im One-Pager unten verlinkt.

> Warum nicht der „Coming Soon“-Modus von Elementor? Der sperrt **alle** Seiten für Besucher,
> auch Impressum und Datenschutz.

## Schritte

1. **Code kopieren:** `index.html` öffnen und alles zwischen
   `<!-- WORDPRESS START -->` und `<!-- WORDPRESS END -->` kopieren.
2. **Neue Seite:** WordPress → *Seiten* → *Erstellen*, Titel z. B. „ANATYcom 2.0 Beta“.
3. Rechts unter *Seite* → *Template* die Vorlage **„Elementor Canvas“** wählen.
   Dann gibt es kein Astra-Menü und keinen Footer, nur den One-Pager.
4. **Mit Elementor bearbeiten** klicken, das Widget **„HTML“** in den leeren Bereich ziehen
   und den kopierten Code einfügen. Danach *Veröffentlichen*.
5. **Vorschau prüfen**, auch am Handy.
6. **Als Startseite setzen:** *Einstellungen* → *Lesen* → „Eine statische Seite“ →
   Homepage = „ANATYcom 2.0 Beta“ → *Speichern*.

Die alte Startseite „Home“ bleibt erhalten. Zurück geht es über dieselbe Einstellung.

## Hinweise

- Logo und Screenshot werden direkt aus der Mediathek von anatycom.com geladen.
  Wenn die Bilder dort gelöscht oder umbenannt werden, müssen die Adressen in `index.html`
  angepasst werden.
- Der Knopf „Join the beta“ öffnet eine E-Mail an `contact@anaty.de` mit dem Betreff
  „ANATYcom 2.0 Beta“. Ein Formular (Contact Form 7) kann später ergänzt werden.
- Alle Stile hängen an der Klasse `.anc-beta`. So verändern sie den Rest der Website nicht.

## Lokale Vorschau

Im Ordner `anatycom_website` ausführen und dann http://localhost:5180 öffnen:

```
node scripts/serve.mjs
```
