# Analyse: aktuelle Seite anatycom.com (Stand 08.12.2026)

## Technik

- WordPress 7.1 mit Theme **Astra** und Seitenbaukasten **Elementor** (plus „Header Footer Elementor“).
- Plugins: Contact Form 7 (Kontaktformular auf „About“), Site Kit by Google, Astra Sites.
- Schrift: Open Sans. Farben: kräftiges Blau mit weißer Schrift, Hero mit Studiofoto.
- Sprache der Seite: Englisch. Kundenkonto-Login verlinkt auf `account.anaty.dev`.

Folge für uns: Neue Inhalte sollten so gebaut werden, dass sie in Astra + Elementor
passen. Ein komplett neues Theme würde die ganze bestehende Seite ersetzen.

## Seitenstruktur

| Seite | Inhalt |
| --- | --- |
| Home | Hero „Next Generation Intercom System“, Beta-Hinweis, 4 Vorteils-Kacheln, „Made by Broadcasters“, Featureliste, Preise (Starter 15 €, Studio 40 €, Max „coming soon“, 30 Tage Testversion) |
| Features | Client, Companion-Modul, NODE, Server & Admin-Panel |
| Purchase | Pakete kaufen |
| Download | Windows-Client 1.1.0, NODE 1.1.0, Companion-Modul; macOS, Android, iOS „coming soon“; Release Notes vom 25.09.2025 |
| Get Help | Hilfe/Doku |
| About | Firmengeschichte, Gründer, Kontaktformular |

## Auffälligkeiten

- **Beta-Hinweis geht unter:** Direkt unter dem Hero steht ein langer Satz
  („We are currently working on ANATYcom 2.0 … contact us, if you want to join the open Beta“),
  ohne Knopf und ohne Formular. Wer mitmachen will, muss selbst die Kontaktseite suchen.
- **Wirkt still:** Letzte Release Notes vom 25.09.2025, Footer „©2025“. Mobile Apps und macOS
  stehen seit Langem auf „coming soon“. Ohne Hinweis auf 2.0 wirkt das wie Stillstand.
- **Die neuen Funktionen fehlen ganz:** Handy-App, Live-Video, Multiview, AES67 und ASIO tauchen
  nirgends auf. Bisher geht es nur um Dante (Virtual Soundcard) und NODE.
- Kleinere Fehler im Text: „directy“, „sort you communication“, „contatins“, „useres“,
  „All right reserved“, „mute funktion“, „Servicey“.

## Idee für die Beta-Seite (ANATYcom 2.0)

Eigene Seite `/beta`, im Menü sichtbar und vom Hero der Startseite verlinkt:

1. Hero: „ANATYcom 2.0 – join the Beta“, ein Satz, ein Knopf zur Anmeldung.
2. Was kommt, je kurz erklärt:
   - **Mobile App** – Intercom auf iOS und Android
   - **Live Video** – Bild zusätzlich zum Ton
   - **Multiview** – mehrere Quellen auf einen Blick
   - **AES67** – Anbindung an AES67-Audionetzwerke, neben Dante
   - **ASIO** – geringe Latenz mit Audio-Interfaces unter Windows
3. Für wen die Beta ist und was wir von Testern erwarten (Feedback, Discord).
4. Anmeldung: kurzes Formular (Name, E-Mail, Produktion/Firma, Interesse an welchen Features).
   Kann mit dem vorhandenen Contact Form 7 umgesetzt werden.

## Offene Fragen

- Nur eine Beta-Seite einbauen oder die gesamte Seite neu gestalten?
- Seite auf Englisch (wie bisher) oder zusätzlich Deutsch?
- Gibt es schon Screenshots oder Videos von 2.0 (Handy-App, Multiview)?
- Wohin gehen Beta-Anmeldungen: E-Mail, Discord oder später ins CRM?
