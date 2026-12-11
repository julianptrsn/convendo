# Convendo Website

Statische One-Page-Website für convendo.de, gehostet über GitHub Pages (Branch `main`, Ordner `/`).
Jeder Push auf `main` geht nach etwa einer Minute live.

## Aufbau

- `index.html`: die komplette Seite. Alle Styles stehen inline an den Elementen; nur Schriften, Popups und Grundregeln liegen im `<style>` im `<head>`.
- Sections (Reihenfolge): Navigation, Hero (`#top`), Ausgangslage, Leistungen (`#leistungen`), ChatGPT Ads (`#chatgpt`), Warum Convendo, Vorgehen (`#vorgehen`), Reporting (`#reporting`), Pakete (`#pakete`, darin `#pilot`), Kontakt (`#kontakt`), Footer.
- Impressum und Datenschutz sind `<dialog>`-Popups (`#impressum`, `#datenschutz`) am Ende von `index.html`. Geöffnet werden sie über Links mit `data-open="impressum"` bzw. `data-open="datenschutz"`.
- Das Kontaktformular (`#anfrage`) öffnet per JavaScript das E-Mail-Programm mit einer vorbereiteten Mail an info@convendo.de. Es gibt keinen Server.
- `images/`: Bilder. `fonts/`: Red Hat Display und Red Hat Text, lokal eingebunden (keine Google-Fonts-Verbindung). `favicon.svg`: Logo.

## Regeln für Änderungen

- Markenregeln: Convendo Brandbook (Petrol `#163A42`, Mist `#EEF1F2`, Sand `#D4B497`, Mokka `#A27B5C`, kleine Akzentschrift `#7A5A40`; Red Hat Display für Headlines, Red Hat Text für Fließtext; Sie-Ansprache, Klartext, keine Hype-Wörter, jede Zahl mit Quelle).
- Kontakt im Auftritt: info@convendo.de. Keine Telefonnummer.
- Keine externen Ressourcen einbinden (Google Fonts, CDNs, Tracking, Embeds), ohne die Datenschutzerklärung anzupassen. Tracking wie der Meta-Pixel braucht zusätzlich ein Cookie-Banner.
- Ändert sich, was die Seite an Daten verarbeitet, die Datenschutzerklärung im Popup `#datenschutz` mit anpassen und den Stand-Monat aktualisieren.
- Die Seite muss bei 390 px Breite ohne horizontales Scrollen funktionieren.
- Die Sektion „Über mich“ ist vorerst entfernt; ihr Code liegt im Claude-Projekt „Convendo“ unter `Website/Archiv/ueber-mich-sektion.html` (Bild dann als `images/julian-petersen.jpg`).
