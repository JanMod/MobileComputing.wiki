Der `navCtrl` ist der Controller der `index.html`. Im `index.hmtl` befindet sich das Menü, sowie auch die Verweisung auf das `mainscreen`. Im diesem Controller ist aktuell die Hauptaufgabe bei `State`-Änderungen die Funktion `parkingspotFactory.getMarkerFromRegion()` auszuführen.

***
 ### `parkingspotFactory.getMarkerFromRegion()` bei `State`-änderungen
Rufe die Funktion bei jeder Zustandsänderung (Screen wird geändert) auf. 
Führe dabei bei `/list` oder `/map` die Funktion `parkingspotFactory.getMarkerFromRegion()` aus.
```ruby
$rootScope.$on('$stateChangeStart',
    function (event, toState, toParams, fromState, fromParams) {
      if (toState.url === "/list") {
        console.log(toState.url);
        parkingspotFactory.getMarkerFromRegion();
      }

      if (toState.url === "/map") {
        console.log(toState.url);
        parkingspotFactory.getMarkerFromRegion();
      }
    })

```
***
### Menü zeigen
Beim Betätigen des Menübuttons in `index.html` wird die Funktion ausgeführt.
```ruby
 $scope.showMenu = function () {
    $ionicSideMenuDelegate.toggleLeft();
  };
```