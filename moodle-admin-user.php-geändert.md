Bei Nutzerliste Spalten Stadt und Land ausgeblendet 
  (in moodle/admin/user.php folgendes geändert: 

    Zeile 184: alt - $requieredcolumns = array('city', 'country, 'lastaccass');
           neu - $requieredcolumns = array('lastaccass');

    auskommentiert:
    Zeile 308:  // $table->head = $city;
    Zeile 309:  // $table->head = $country;

    Zeile 407: // $row[] = $user->city;
    Zeile 408: // $row[] = $user->country;
