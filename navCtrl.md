Der `navCtrl` ist der Controller der `index.html`. Im `index.hmtl` befindet sich das Menü, sowie auch die Verweisung auf das `mainscreen`. Im diesem Controller ist aktuell die Hauptaufgabe bei `State`-Änderungen die Funktion `parkingspotFactory.getMarkerFromRegion()` auszuführen.

***
 ### `parkingspotFactory.getMarkerFromRegion()` bei `State`-änderungen

```ruby
$rootScope.$on('$stateChangeStart',
    function (event, toState, toParams, fromState, fromParams) {
      if (toState.url === "/history") {
        console.log(toState.url);
        parkingspotFactory.getMarkerFromRegion();
      }

      if (toState.url === "/map") {
        console.log(toState.url);
        parkingspotFactory.getMarkerFromRegion();
      }
    })

```