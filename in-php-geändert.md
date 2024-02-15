Bei Nutzerliste Spalten Stadt und Land ausgeblendet 
  (in moodle/admin/user.php folgendes geändert: 

    Zeile 184: alt - $requieredcolumns = array('city', 'country, 'lastaccass');
           neu - $requieredcolumns = array('lastaccass');

    auskommentiert:
    Zeile 308:  // $table->head = $city;
    Zeile 309:  // $table->head = $country;

    Zeile 407: // $row[] = $user->city;
    Zeile 408: // $row[] = $user->country;

~~Bei Report von quizzes Mail ausblenden in /var/www/moodle/mod/quiz/report/attemptsreport_table.php~~  
~~bei Zeile 427~~  
~~excluding('id', 'idnumber', 'picture', 'imagealt', 'institution', 'department', 'email');~~  
~~ersetzt durch~~  
~~excluding('id', 'idnumber', 'picture', 'imagealt');~~  

~~ab Zeile 438~~  
                 ~~u.imagealt,~~  
                 ~~u.institution,~~  
                 ~~u.department,~~  
                 ~~u.email,' . $userfields->selects . ',~~  
~~ersetzt durch~~  
                 ~~u.imagealt,' . $userfields->selects . ',~~  
