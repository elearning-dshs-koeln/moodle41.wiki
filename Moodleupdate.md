1. Live- und Testsystem in den Wartungsmodus
2. cron auf beiden Systemen anhalten/deaktivieren (systemctl stop cron;systemctl disable cron)
3. Datenbankdump im Livesystem ( moodle41-aktuellen-stand-sichern ) und Dump ins Testsystem kopieren
4. Sync des Moodledata Verzeichnisses vom Live- zum Testsystem
5. im Testsystem "moodle45-aktuellen-stand-sichern"
6. im Testsystem "moodle405-plugins-git-pull" ausführen  
   ~~im Testsystem "git pull" für Moodle und "moodle41-plugins-git-pull" ausführen~~  
   ~~(nach jedem Plugin was eine Änderung enthält in Moolde neu anmelden um Updateprozess fertig zu stellen)~~
7. IP's tauschen zwischen Live- und Testsystem ( /etc/network/interfaces ) 
   (in /etc/hosts auf beiden Systemen 12 und 14 bzw. moodletest und moodlelive tauschen)
8. Livesystem ausschalten
9. Testsystem neu starten
   nach dem Start ist das alte Testsystem nun das Livesystem und erst mal das einzige Moodle das an ist.
   alle weitern Schritte beziehen sich auf das alte Test- bzw. neue Livesystem
10. in Datei "moodle-neue-db" in Zeile 55 den Befehl zum Umbenennen deaktivieren!
   ~~(sudo -u www-data php /var/www/moodle/admin/tool/replace/cli/replace.php --search=//elearning.dshs-koeln.de --replace=//moodle2.dshs-koeln.de --non-interactive --shorten)~~
11. in moodle config.php:  
    $CFG->wwwroot  "moodle2" durch "elearning" ersetzen  
    $CFG->noemailever auskommentieren (ganz unten)
    nginx config anpassen und nginx neu starten
12. in neue-einstellungen.sql "moodle2" durch "elearning" ersetzen
13. moodle-neue-db ausführen
14. in Website-Administration->Darstellung->Boost Union->Inhalt->Slider  
    Animationstyp wechseln speichern und wieder zurück (Die Slides sind nach der Datenbankübernahme defekt)  
    ~~die 6 Slider neu hochladen.~~  
    ~~Sie befinden sich im Dialog "Dateiauswahl" bei "website" (slide1.. bis slide6..)~~  
15. ~~Startseite wiederherstellen~~  
    ~~Sicherung für Startseite wiederherstellen. (Verwaltung->Startseite bearbeiten)~~  
    ~~Datei "moodle_4.1-startseite.mbz" im Dialog "Dateiauswahl" bei "website"~~  
16. ~~in Website-Administration->Plugins->Fragensammlungsplugins->Fragensammlungsplugins verwalten~~  
    ~~Fragen verschlagworten -> deaktivieren~~  
17. cron wieder starten/aktivieren (systemctl start cron;systemctl enable cron)
18. Testen Testen Testen
19. Wartungsmodus deaktivieren
20. Hoffen das alles funktioniert
