### Infos 
~~1. Nachricht über Digi-Tools Beginn 2024~~   
~~2. Einzelne Infos zu Aktivitäten + Kursformaten an Lehrende (z.B. Grid)~~ 

### Kursübersicht -> Gelöst über: Plugin Filtered course list
~~1. Kurse nicht nach Semester / Kursbereiche sortiert!~~  
~~2. Kursbilder ausblenden -> neue / alternative Kursübersicht-Blöcke testen!~~
 
### Anpassen
~~1. "Startseite" oben raus (für Nutzer*innen)~~  
   gelöst über: Website-Administration -> Darstellung -> Boost Union | Bedienelemente  
~~2. Dashboard (umbenennen) vs. Meine Kurse (entweder / oder)~~  
   gelöst über: Website-Administration -> Darstellung -> Boost Union | Bedienelemente    
                und Sprachpaket anpassen (de: core | myhome ):    
                Dashboard -> Meine Startseite   
~~3. Symbole oben rechts (Haus / Logout) anpassen~~ (ggf. nochmal anpassen: Website-Administration -> Darstellung -> Navigationsleiste Plus)   
~~4. Blockleiste (rechts) immer einblenden~~  
   Im Theme Boost Union:     
   Website-Administration -> Darstellung -> Boost Union | Bedienelemente -> Blöcke -> Rechtsseitige Blockleiste auf der Startseite  
~~5. "Bearbeiten"-Button farblich anpassen!~~ -> s. SCSS & https://medium.com/@jamiecarter7/how-to-customise-the-colors-of-bootstrap-toggle-switch-element-d80832624b6c (Denken an: !important;)  
~~6. 85% Breite~~  
   Im Theme Boost Union:     
   Website-Administration -> Darstellung -> Erscheinungsbild -> Seitenbreite  
~~7. Aktivitäten-Icons anpassen~~ 
-> s. SCSS & https://codepen.io/sosuke/pen/Pjoqqp (Infos zur Farbberechnung)  
~~8. Aktivitäten-Icons im Kachelformat werden nicht richtig dargestellt~~  
-> im SCSS vom Plugin Kachelformat (Kursformate / Kachelformat / Sonstiges)  
9. Schriftfarbe von "unsichtbaren" Aktivitäten anpassen ?  
10. Meldung "Abschlussverfolgung auf Kursebene eingeschaltet" im Kachelformat ?  
~~11. Uploadgröße von Lehrpersonen anpassbar~~ -> über Administration / Sicherheit / Sicherheitseinstellungen  
~~12. Aktivitäten-Icon "PDF" anpassen~~ -> über SCSS gelöst  
~~13. "Begrüßungshand" entfernen~~  
    gelöst über Sprachpaketanpassung bei core|moodle.php mit Text-ID: welcomeback  
    und Eintrag: "Hallo, {$a->firstname} {$a->lastname}!" für de und  
                 "Hi, {$a->firstname}!" für en

### Weitere Anpassungen  
1. Aktivitäten-Icons in Größe angepasst (über SCSS) ~~-> noch einmal optimieren~~  
2. Hintergrund und Schriftfarbe für unsichtbare Themenbereiche geändert (über SCSS)  
3. Box "Für Teilnehmer/innen verborgen" Hintergrund angepasst(über SCSS) ~~-> noch einmal optimieren~~
4. ~~Hintergrundfarben der Aktivitäten-Icons in DSHS-Farben (Im Theme Boost Union: Website-Administration -> Darstellung -> Erscheinungsbild -> Aktivitäten)~~ -> noch einmal angepasst / invertiert  
5. Unter Website-Administration -> Zusatzoptionen die Option "Abschlussverfolgung aktivieren" (Standard: Ja) deaktiviert  
6. Unter Website-Administration -> Kurse -> Grundeinstellungen die Option "Abschlussbedingungen anzeigen" (Standard: Ja) deaktiviert  
7. "Doktorhut"-Icons in Kursübersicht durch "Minus" ersetzt (über SCSS)  
8. Icons in Navigationsleiste (oben) ausgefüllt und angepasst (über SCSS)  
9. Im Sprachpaket "Thema hinzufügen" in "+ Abschnitt hinzufügen" geändert  
10. Unter Website-Administration -> Darstellung -> Boost Union -> Funktionalität -> Hinweis bei Rollenwechsel anzeigen & -> Hinweis in verborgenen Kursen anzeigen auf "Ja" gestellt  
11. Haken weg bei: Administration -> Kurse -> Sicherung -> Einstellungen für die Sicherung -> Kalender einbeziehen  
12. Haken weg bei: Administration -> Kurse -> Sicherung -> Einstellungen für den Import -> Kalender einbeziehen  
13. Haken weg bei: Administration -> Kurse -> Sicherung -> Automatische Sicherungen -> Kalender einbeziehen  
14. Haken weg bei: Administration -> Darstellung -> Kalender -> Kalender-Export aktivieren  
15. Haken weg bei: Administration -> Darstellung -> Kalender -> Eigenen Datumsbereich beim Kalenderexport aktivieren  
16. Administration -> Darstellung -> Boost Union-> Inhalt -> Fußbereich -> Suppress 'Services and support' link: Ja  
17. Administration -> Darstellung -> Boost Union-> Inhalt -> Fußbereich -> Suppress footer output by plugin 'Schutz personenbezogener Daten': Ja  

### Testen
1. Was können Nutzer*innen sehen?  
2. ~~Boost oder Boost Union ?~~ -> Boost Union !  
3. ~~Webex~~
4. educast / Opencast
5. Kursformate (insb. Kachelformat)
6. ~~H5P~~
7. Ansicht in verschiedenen Browsern (insb. auf mobilen Geräten)
8. Systemnachrichten  
   Website-Administration -> Mitteilungen -> Einstellungen für Systemnachrichten  
   (insb. Systemnachricht bei neuem Login)  

### Moodle 4.1 Testgruppe Feedback To Do:
1. Position / Darstellung „Neue Themen“ (Nennungen: II)  
- Position und die Darstellung, um neue „Themen“ anzulegen nicht optimal. ~~Früher hieß es glaube ich auch „Abschnitt“. Den Begriff finde ich glaube ich auch passender. Zumal er auch angezeigt wird, wenn man dann ein neues „Thema“ anlegt. Hier würde ich mir glaube ich aber auch irgendetwas wie ein „PLUS“ wünschen, damit man es direkt findet.~~  
- Besteht die Möglichkeit aus Benutzer*innenperspektive das Anlegen von Aktivitäten/Material am Anfang vom Abschnitt zu legen. Für mich ist es komisch, wenn dies am Ende ist, aber kann auch nur subjektiv sein. Wäre nett, wenn man nicht an 10 Dokumenten vorbeiscrollen muss, um eine Datei im Bereich anzufügen.   
2. Unter Reiter Teilnehmer*innen: Alle / mehr Teilnehmer (min. 30) einblenden + Suche  
3. Darstellung von Videos ~~und H5P~~ --> Größe von H5P-Inhalten über SCSS angepasst (nochmal überprüfen?)    
4. ~~Farbe vom Bearbeiten-Button umstellen (Nennungen: II)~~ 
5. Bereich / Spacing für Dateien zu groß (nehmen zu viel Platz ein)  
6. ~~Block-Leiste (rechts) nicht ausblendbar machen~~ --> rechts und links (Kursindex) nicht ausblendbar     
7. Kursindex (links) anpassbar ? --> nichts gefunden 


### Vorbereitung  
~~1. Welche Funktionen sind neu?~~  
~~2. Welche E-Days wird es geben?~~  
~~3. Was müssen die Lehrenden / Studierenden wissen?~~  