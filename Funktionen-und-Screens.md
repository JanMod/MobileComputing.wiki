Hier werden die Funktionen der Applikation und deren entsprechenden Screens vorgestellt.

***
## Mainscreen
[[https://github.com/JanMod/MobileComputing/blob/master/wiki/Screen Shot 2017-07-21 at 20.12.58.jpg|alt=mainscreen]]

Die Ionic-App verfügt über 3 Tabs
1. Google Map View (aktuelles Screen)
   * Darunter bietet die Map-Ansicht das Hinzufügen von neuen Parkplätzen
   * Parkplätze sind anklickbar und führen zur einer detaillierten Ansicht.
   * Der Kreis stellt den eingestellten Suchradius dar. (Nicht äquivalent zur MongoDB-Suche)
2. Listenansicht der Parkplätze
   * Parkplätze sind anklickbar und führen zur einer detaillierten Ansicht.
3. Nutzereinstellungen
   * Suchradius umstellbar

***
## Hinzufügen von neuen Parkplätzen
[[https://github.com/JanMod/MobileComputing/blob/master/wiki/giphy.gif|alt=adding]]

Mit dem Anklicken des Add-Button, ist man im `Parkplatz-Hinzufügen-Modus`. Dabei ist es möglich auf der Google Map Karte die neue Parkplatzposition zu wählen. Im Footer gibt es die Option den Modus zu beenden oder ihn weiterzuführen. Beim Weiterführen erscheint ein Popup, um den Parkplatz mit Metainformationen zu füllen. Durch das Betätigen des Hinzufügen-Button, sendet der Client an den Server die Metainformation inkl. Geoposition. Der Parkplatz wird nun auf dem MongoDB gespeichert.  Erst nachdem der Server das Hinzufügen mit einem MongoDB.Object_id bestätigt hat, fügt die App den Parkplatz hinzu.

***
## Parkplatz löschen
[[https://github.com/JanMod/MobileComputing/blob/master/wiki/deleting.gif|alt=deleting]]

Zuallererst wählt man den gewünschten Parkplatz aus, welchen man löschen möchte. Dies muss man nicht nur über Google Map-Tab durchführen (siehe .gif) , sondern auch über die Listenansicht möglich. 
Nachdem der Parkplatz ausgewählt wurde, wählt man `Entfernen` aus. Der Hintergrundprozess ist ähnlich wie beim Hinzufügen, nur dass der Server die Objekt._id zugesendet bekommt und mit `Mongodb.deleteOne` das gewählt Parkplatz aus der Datenbank löscht. Dann folgt die Bestätigung des Server an den Client und erst wieder dann wird der Parkplatz vom Client entfernt.

***
## Parkplatz Navigation
[[https://github.com/JanMod/MobileComputing/blob/master/wiki/listviewnavigation.gif|alt=listnavi]]

Wieder hat man die Option die Liste oder Google Map zum Auswählen eines Parkplatzes zu verwenden. Befindet man sich nun in der detaillierten Ansicht, so kann auf den Button Navigation klicken. Daraus Folgt ein Wechsel auf die Google Map Ansicht mit der entsprechenden Auswertung.

***
## Suchradius ändern
[[https://github.com/JanMod/MobileComputing/blob/master/wiki/radiuschange.gif|alt=listnavi]]

Im Beispiel ist der Suchradius auf 1 km eingestellt. Um dies zu ändern wählt man den Einstellungen-Screen und ändert mit einem Slider den Wert zur Suche. Durch das erhöhen des Wertes, werden weitere Parkplätze gefunden, die im neueingestellten Suchradius gefunden werden.

***
## GPS-Änderungen
[[https://github.com/JanMod/MobileComputing/blob/master/wiki/gpssimulation.gif|alt=gps]]

Bei einer Änderung der GPS-Daten, sendet die App an den Server eine Anfrage mit der Position. Der Server sucht anhand der GPS-Koordinate inkl. Suchradius nach Parkplätzen. Mit einem Algorithmus kann Server dann entscheiden, ob der Parkplatz neuhinzugefügt oder gelöscht werden muss.
