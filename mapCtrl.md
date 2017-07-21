`MapCtrl` beinhaltet die `Google Map API` zur Visualisierung der Parkplätze.

***
* `$state` Modul zur Änderung der Screens
* `$rootScope` Modul 
* `$cordovaGeolocation` Cordova Plugin zur GPS-Lokalisierung
* `$ionicModal` 
* `$ionicPopover` Ionic Popup Modul
* `parkingspotFactory` Factory mit Serveranfragen und Parkplatzspeicherung
```ruby
module.controller('MapCtrl', function ($scope, $state, $rootScope, $cordovaGeolocation, $ionicModal, $ionicPopover, parkingspotFactory) 
```

***
$ionicModal erzeugt ein Fenster, welches beim Anklicken des `Add`-Buttons in `map.html` erzeugt wird. Zum Schließen ist das Bestätigen des Formulars notwendig, klickt man dennoch nicht auf das Fenster, so schließt es sich.
```ruby
  $ionicModal.fromTemplateUrl('./templates/screen/addparkingspot.html', {
    scope: $scope,
    animation: 'slideInDown'
  }).then(function (modal) {
    $scope.modal = modal;
  });
  $scope.openModal = function () {
    $scope.modal.show();
  };
  $scope.closeModal = function () {
    $scope.modal.hide();
  };
```
*** 
Diese Funktion führt das `cordova-geolocation-plugin` aus und dient dementsprechend als Initialisierungsphase der `Google Maps API`. Die gewonnene GPS-Position wird in das `parkingspotFactory.user` gespeichert. Von da aus wird das Objekt `$scope.map` deklariert, welches die Karte auf `map.html` repräsentiert. 
Zur Visualisierung der Umgebungssuche nach Parkplätzen, wurde ein `Google Map Circle` verwendet (!!Entspricht aktuell nicht der MongoDB-Suche!!). Ein Standard `Google Map Marker` stellt die Position des Nutzers auf der Karte dar. Das dazu erstellte `Google Map Circle` und `Google Map Marker` wird im `parkingspotFactory.user` gespeichert, wodurch der Zugriff Controllerunabhängig sein kann. 

`$scope.intialize()` initialisiert `Google Map DirectionsService` und `Google Map DirectionsRenderer`, wodurch die notwendige Objekte für eine Navigation von der Nutzerposition zum Parkplatz dargestellt werden.

`cordovaGeolocation.watchPosition(watchOptions)` führt bei GPS-Positionsveränderungen das Event aus. Beim Feuern wird die Funktion `$scope.updateUseronMap(user)` ausgeführt, die die Position der erstellten `Google Map`(Marker,Circle) aktualisiert.

```ruby
  var options = {timeout: 10000, enableHighAccuracy: true};
   $cordovaGeolocation.getCurrentPosition(options).then(function (position) {
    parkingspotFactory.getUser().loc[0] = position.coords.latitude;
    parkingspotFactory.getUser().loc[1] = position.coords.longitude;

    latLng = new google.maps.LatLng(position.coords.latitude, position.coords.longitude);
    console.log(parkingspotFactory.getUser().loc);

    var mapOptions = {
      center: {lat: parkingspotFactory.getUser().loc[0], lng: parkingspotFactory.getUser().loc[1]},
      zoom: 15,
      mapTypeId: google.maps.MapTypeId.ROADMAP,
      disableDefaultUI: true,
    };
    $scope.map = new google.maps.Map(document.getElementById("map"), mapOptions);

    parkingspotFactory.getUser().GoogleMap.circle = new google.maps.Circle({
      strokeColor: '#000000',
      strokeOpacity: 0.8,
      strokeWeight: 2,
      clickable: false,
      fillColor: '#FFFFFF',
      fillOpacity: 0.3,
      map: $scope.map,
      center: {lat: parkingspotFactory.getUser().loc[0], lng: parkingspotFactory.getUser().loc[1]},
      radius: parseFloat(parkingspotFactory.getUser().mapRadius)
    });

    parkingspotFactory.getUser().GoogleMap.marker = new google.maps.Marker({
      map: $scope.map,
      animation: google.maps.Animation.DROP,
      position: {lat: parkingspotFactory.getUser().loc[0], lng: parkingspotFactory.getUser().loc[1]}
    });

    $scope.initialize();

    var watchOptions = {
      timeout: 3000,
      enableHighAccuracy: false // may cause errors if true
    };

    var watch = $cordovaGeolocation.watchPosition(watchOptions);
    watch.then(
      null,
      function (err) {
      },
      function (position) {
        console.log("position changed");
        parkingspotFactory.getUser().loc[0] = position.coords.latitude;
        parkingspotFactory.getUser().loc[1] = position.coords.longitude;
        $scope.updateUseronMap(parkingspotFactory.getUser());
      });

    $scope.showAddParkinspot = true; //Add-Button
  }, function (error) {
    console.log("Could not get location");
  });
```