# SettingsCtrl

Dieser Controller sendet an `parkingspotFactory.user` den Radius, welcher vom Nutzer im Screen/Tab `settings.html` geändert werden kann. Beim neu Laden der Applikation wird der Controller aktiviert.

***
### Funktionen/Variablen
Setzt beim Laden des Controllers den Wert der Input Range gleich dem User-Objekt.
```ruby
 $scope.value = parkingspotFactory.getUser().mapRadius;
```

Beim Bewegen des Sliders wird dem `parkingspotFactory.getUser()` die Eigenschaft `mapRadius` aktualisiert. Zusätzlich wird dem `parkingspotFactory.getUser().GoogleMap.circle`-Objekt die aktuelle Änderung hinzugefügt.
```ruby
  $scope.sliderChanged = function (value) {
    parkingspotFactory.getUser().mapRadius = value;
    parkingspotFactory.getUser().GoogleMap.circle.setRadius(parseFloat(parkingspotFactory.getUser().mapRadius));
  }
```
