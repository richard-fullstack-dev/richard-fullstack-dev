Hallo! Ich bin Richard – Fullstack-Entwickler in Ausbildung

Willkommen auf meinem GitHub-Profil! Ich bin ein motivierter angehender Webentwickler, der seine langjährige, stabile Berufserfahrung und Präzision aus der Logistikbranche nun erfolgreich in der IT-Welt einsetzt.

Im Juli 2026 habe ich meine Weiterbildung zum Junior Frontend-Entwickler erfolgreich abgeschlossen. Mein offizielles, deutschsprachiges Zertifikat sende ich Ihnen auf Anfrage sehr gerne per E-Mail zu. Ab September 2026 starte ich meinen Backend-Kurs, mit dem ich im Frühjahr 2027 meine Ausbildung als Fullstack-Entwickler erfolgreich abschließen werde. Da dieser Unterricht nachmittags stattfindet, stehe ich ab sofort ausschließlich für Vormittagsschichten in Teilzeit zur Verfügung, um tatkräftig in einem Team mitzuwirken.

Tech Stack & Skills
*   **Frontend:** Angular, TypeScript, HTML, CSS
*   **Backend & Datenbanken:** Firebase, Node.js
*   **Versionsverwaltung:** Git, GitHub


Meine Projekte

1. Movie Rating App

   Live Demo:
   https://richard-movies.web.app

   Quellcode:
   https://github.com/richard-fullstack-dev/hosting_movie-rating-app

Eine Echtzeit-Web-App zum Hinzufügen, Bewerten und Verwalten von Filmen. Sie ist eines meiner Referenzprojekte und zeigt den Aufbau einer vollständigen Webanwendung in einem bewusst einfachen Design.
*   Technologien: Angular 21, TypeScript, Firebase Realtime Database, Firebase Hosting, Bootstrap, SASS.
*   Wie es funktioniert: Alle Filme erscheinen in einer Liste mit Cover, Genre, Jahr, Durchschnittsbewertung und Anzahl der Bewertungen. Neue Filme lassen sich mit Titel, Genre, Erscheinungsjahr und optionaler Bild-URL hinzufügen. Jeder Film kann mit Name, Text und Punkten von 1 bis 10 bewertet werden, der Durchschnitt wird sofort aktualisiert.
*   Technische Details: Ein zentraler Service hört mit onValue live auf die Datenbank und meldet jede Änderung sofort an die Oberfläche. Die App ist in Komponenten aufgeteilt und nutzt Routing mit Homepage, Film hinzufügen und Info-Seite. Ist eine Bild-URL fehlerhaft, erscheint automatisch ein Standard-Filmsymbol.
*   Admin-Funktion (Testzugang): Der Login mit dem Benutzernamen admin und dem Passwort admin speichert den Status im localStorage. Damit lassen sich nach einer Bestätigung ausschließlich Filme ohne Cover löschen.

2. Angular Number Guesser
  
   Live Demo:
   https://richardnumberguesser.netlify.app/

Ein interaktives Logikspiel, das mein solides Verständnis für Data Binding und die Architektur von Angular-Komponenten demonstriert.
*   Technologien: Angular, TypeScript, HTML, CSS.
*   Wie es funktioniert: Die Anwendung generiert im Hintergrund eine Zufallszahl. Der Nutzer gibt seinen Tipp über ein Eingabefeld ab, und das Programm liefert sofortiges Feedback (z. B. "zu klein", "zu groß", "richtig"). 
*   Technische Details: Das Projekt nutzt TypeScript-Klassen und Konstruktoren, um die jeweiligen Tipps (Objekte) direkt bei der Erstellung mit Startwerten zu initialisieren. Die Historie der bisherigen Tipps wird dynamisch in einem Array gespeichert und auf der Benutzeroberfläche ausgegeben.
