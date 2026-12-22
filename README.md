# Hallo! Ich bin Richard – Fullstack-Entwickler in Ausbildung

Junior Frontend Developer · Angular · TypeScript · Sass · Firebase · Steiermark, Österreich

Willkommen auf meinem GitHub-Profil! Ich bin ein motivierter angehender Webentwickler aus Fehring (Steiermark). Ich suche eine Stelle als Junior Fullstack-Entwickler.

Meine Frontend-Ausbildung habe ich abgeschlossen (Prüfung am 27.11.2026). Seit Oktober 2026 mache ich die Java-Backend-Ausbildung. Im Mai 2027 bin ich fertig als Fullstack-Entwickler. Mein offizielles, deutschsprachiges Zertifikat sende ich Ihnen auf Anfrage sehr gerne per E-Mail zu. Da der Unterricht nachmittags stattfindet, stehe ich für Teilzeitstellen am Vormittag zur Verfügung.

## So arbeite ich

Meine aktuellen Projekte sind auf GitHub Schritt für Schritt nachvollziehbar. So arbeite ich so, wie es in einem Team üblich ist:

- **Kleine Commits:** Jede kleine Änderung ist ein eigener Commit mit einer kurzen, klaren Nachricht.
- **Eigene Branches:** Jede neue Funktion entsteht auf einem eigenen Branch. Der Hauptzweig bleibt stabil.
- **Pull Requests:** Änderungen kommen per Pull Request in den Hauptzweig, mit einem kurzen Titel und einer Beschreibung.
- **Dokumentation:** Ich schreibe auf, was ich wann und warum gemacht habe (Entwicklungsprotokoll).
- **Offen beim KI-Einsatz:** Auf meiner Webseite steht, wo mir KI geholfen hat. Den Code und die Entscheidungen verstehe ich selbst.

## Links

- Meine Webseite: https://richard-fullstack.web.app
- LinkedIn: https://www.linkedin.com/in/richard-fullstack-dev
- E-Mail: richard.fullstack.dev@gmail.com

## Tech Stack & Skills

- **Frontend:** Angular, TypeScript, JavaScript, HTML, CSS, Sass, Bootstrap
- **Backend & Datenbanken:** Firebase, Node.js, Java (in Ausbildung)
- **Versionsverwaltung:** Git, GitHub

## Aktuell

- Java-Backend-Ausbildung (bis Mai 2027): Java, objektorientierte Programmierung, Clean Code, Unit-Tests, Git, SQL und Datenbankzugriff, IntelliJ IDEA
- Weiterentwicklung meiner Webseite auf eigenen Branches

## Sprachen

- Ungarisch (Muttersprache)
- Deutsch (B2)
- Englisch (Grundkenntnisse)

## Meine Projekte

### 1. Meine Webseite: richard-fullstack

<a href="https://richard-fullstack.web.app"><img width="1200" height="675" alt="portfolio" src="https://github.com/user-attachments/assets/50591d31-bd31-4822-9757-3ec781050077" /></a>

Online ansehen: https://richard-fullstack.web.app

Meine persönliche Portfolio-Webseite. Hier zeige ich meine Projekte und wie ich arbeite: Schritt für Schritt, sauber und dokumentiert.

- Technologien: Angular 17, TypeScript, Bootstrap, Sass, Firebase Hosting.
- Was es gibt: Startseite, Kundenaufträge, Projekte, Kontakt und Impressum. Die Seite gibt es in Deutsch, Englisch und Ungarisch und mit Hell- und Dunkelmodus.
- Eigenes Logo und eigenes Favicon.
- Jede neue Funktion habe ich auf einem eigenen Branch gebaut und per Pull Request in den Hauptzweig übernommen.

### 2. Lunula Nails – Webseite für ein Nagelstudio

<a href="https://lunula-nails.web.app"><img width="1200" height="675" alt="lunula" src="https://github.com/user-attachments/assets/e345d96a-0bba-4179-bd68-eb7f17418acb" /></a>

Online ansehen: https://lunula-nails.web.app

Quellcode: https://github.com/richard-fullstack-dev/lunulanails

Meine erste fertige Webseite für ein echtes Unternehmen, ein Nagelstudio in Gleisdorf. Ich habe sie kostenlos als Referenzprojekt gemacht. Die Texte und Fotos stammen von der Inhaberin, mit ihrer Zustimmung.

- Technologien: Angular 17, TypeScript, Bootstrap, Bootstrap Icons, Sass, Firebase Hosting.
- Was es gibt: Startseite, Leistungen und Preise, Referenzen, Über mich und Kontakt, als Single-Page-Webseite.
- Arbeitsweise: Jede Änderung ist ein eigener Branch mit Pull Request. So ist die ganze Entwicklung auf GitHub zu sehen.

### 3. Movie Rating App

<a href="https://richard-movies.web.app"><img width="1200" height="675" alt="movie" src="https://github.com/user-attachments/assets/d33cf0b3-8724-4c3f-861a-396efdab08ce" /></a>

Live Demo: https://richard-movies.web.app

Quellcode: https://github.com/richard-fullstack-dev/hosting_movie-rating-app

Eine Echtzeit-Web-App zum Hinzufügen, Bewerten und Verwalten von Filmen. Sie ist eines meiner Referenzprojekte und zeigt den Aufbau einer vollständigen Webanwendung in einem bewusst einfachen Design.

- Technologien: Angular 21, TypeScript, Firebase Realtime Database, Firebase Hosting, Bootstrap, SASS.
- Wie es funktioniert: Alle Filme erscheinen in einer Liste mit Cover, Genre, Jahr, Durchschnittsbewertung und Anzahl der Bewertungen. Neue Filme lassen sich mit Titel, Genre, Erscheinungsjahr und optionaler Bild-URL hinzufügen. Jeder Film kann mit Name, Text und Punkten von 1 bis 10 bewertet werden, der Durchschnitt wird sofort aktualisiert.
- Technische Details: Ein zentraler Service hört mit onValue live auf die Datenbank und meldet jede Änderung sofort an die Oberfläche. Die App ist in Komponenten aufgeteilt und nutzt Routing mit Homepage, Film hinzufügen und Info-Seite. Ist eine Bild-URL fehlerhaft, erscheint automatisch ein Standard-Filmsymbol.
- Admin-Funktion (Testzugang): Der Login mit dem Benutzernamen admin und dem Passwort admin speichert den Status im localStorage. Damit lassen sich nach einer Bestätigung ausschließlich Filme ohne Cover löschen.

### 4. Angular Number Guesser

Live Demo: https://richardnumberguesser.netlify.app/

Ein interaktives Logikspiel, das mein solides Verständnis für Data Binding und die Architektur von Angular-Komponenten demonstriert.

- Technologien: Angular, TypeScript, HTML, CSS.
- Wie es funktioniert: Die Anwendung generiert im Hintergrund eine Zufallszahl. Der Nutzer gibt seinen Tipp über ein Eingabefeld ab, und das Programm liefert sofortiges Feedback (z. B. "zu klein", "zu groß", "richtig").
- Technische Details: Das Projekt nutzt TypeScript-Klassen und Konstruktoren, um die jeweiligen Tipps (Objekte) direkt bei der Erstellung mit Startwerten zu initialisieren. Die Historie der bisherigen Tipps wird dynamisch in einem Array gespeichert und auf der Benutzeroberfläche ausgegeben.
