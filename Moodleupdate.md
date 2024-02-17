1. Live- und Testsystem in den Wartungsmodus
2. Datenbankdump im Livesystem und Dump ins Testsystem kopieren
3. Sync des Moodledata Verzeichnisses vom Live- zum Testsystem
4. im Testsystem "moodle41-aktuellen-stand-sichern"
5. im Testsystem "git pull" für Moodle,boost_union und ivs
6. IP's tauschen zwischen Live- und Testsystem
7. Livesystem ausschalten
8. Testsystem neu starten
   nach dem Start ist das alte Testsystem nun das Livesystem und erst mal das einzige Moodle das an ist.
   alle weitern Schritte beziehen sich auf das alte Test- bzw. neue Livesystem
9. in Datei "moodle41-neue-db" in Zeile 55 den Befehl zum Umbenennen deaktivieren!
   (sudo -u www-data php /var/www/moodle/admin/tool/replace/cli/replace.php --search=//elearning.dshs-koeln.de --replace=//moodle2.dshs-koeln.de --non-interactive --shorten)
10. in moodle config.php:  
    $CFG->wwwroot  "moodle2" durch "elearning" ersetzen  
    $CFG->noemailever auf "false" setzen (ganz unten)
11. moodle41-neue-db ausführen
12. Testen Testen Testen
13. Wartungsmodus deaktivieren
14. Hoffen das alles funktioniert
