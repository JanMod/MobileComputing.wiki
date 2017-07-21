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
### Popup-Formular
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
### Deklaration von `Google Maps`-Objekten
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
***
### `Google Maps` Update bei GPS-Veränderungen.
Aktualisiert bei GPS-Veränderung die Position der erstellten `Google Maps`-Objekte 
```ruby
  $scope.updateUseronMap = function (user) {
    user.GoogleMap.marker.setPosition({lat: user.loc[0], lng: user.loc[1]});
    user.GoogleMap.circle.setCenter({lat: user.loc[0], lng: user.loc[1]});
    $scope.map.panTo({lat: user.loc[0], lng: user.loc[1]});
    user.GoogleMap.circle.setRadius(parseFloat(user.mapRadius));
    parkingspotFactory.getMarkerFromRegion();
  }
```
***
### Neuer Parkplatz
`addParkingSlot` erstellt zunächst ein lokales Parkplatz-Objekt, welches auf der Karte entsprechend visualisiert ist. `addingParkingspot` verfügt über ein `Google Map Click Event`, womit beim Klicken auf der Karte die Position des Parkplatz-Objekts zur Klick-Position geändert wird. 

Wichtig ist, dass dieses Objekt aktuell sich nicht auf der Datenbank befindet, sondern nur im `$scope.mapCtrl`.

```ruby
 $scope.addParkingSlot = function () {
    $scope.addingParkingspot = parkingspotFactory.createParkingspotObject(); //Konstruktor
    $scope.addingParkingspot.GoogleMap.marker = new google.maps.Marker({
      map: $scope.map,
      animation: google.maps.Animation.DROP,
      icon: "./icons/addparking.png"
    });
    $scope.showFooter = true; // Footer hinzugefügt
    $scope.showAddParkinspot = false; // Add Button entfernt
    $scope.showButtonNext = true; // 


    $scope.addingParkingspot.GoogleMap.clickevent = google.maps.event.addListener($scope.map, "click", function (event) {
      $scope.showButtonNext = true; // Zu ändern
      $scope.addingParkingspot.loc[0] = event.latLng.lat();
      $scope.addingParkingspot.loc[1] = event.latLng.lng();
      $scope.addingParkingspot.GoogleMap.marker.setPosition(event.latLng);
    })
  }
```
***
### Parkplatz zum Server hinzufügen
Beim Bestätigen des `addparkingspot.html`-Formulars wird `parkingspotFactory.addParkingspotDatabse` zum Versenden des neu erstellten Parkplatzes ausgeführt, welches den Server das Objekt übergibt. Ist die Übergabe erfolgreich, dann werden über `parkingspotFactory.addParkingspotDatabse` die Funktionen 'addMarker' und 'closeAdding' ausgeführt. 
```ruby
$scope.addParkplatz = function () {
    parkingspotFactory.addParkingspotDatabse($scope.addingParkingspot, $scope.addMarker, $scope.closeAdding)
  }
```
***
### Schließen von 'addParkingSlot' Objekten
Die zur Erstellung eines Parkplatzes benötigten Objekte/Variablen werden hiermit entfernt.
```ruby
 $scope.closeAdding = function () {
    $scope.closeModal();
    $scope.showAddParkinspot = true;
    google.maps.event.removeListener($scope.addingParkingspot.GoogleMap.clickevent);
    $scope.showFooter = false;
    $scope.addingParkingspot.GoogleMap.marker.setMap(null);// löscht den previewMarker von der map;
    $scope.addingParkingspot = null;
  }
```

***
### Parkplatz löschen
`parkingspotFactory` führt diese Funktion aus, wenn ein Parkplatz gelöscht werden soll. Dabei wird in `parkingspotFactory.getParking_Map().get(parkingspot_id)` das jeweilige Parkplatz angesprochen welches gelöscht werden soll. `Google Maps`-Objekte werden von der `map` entfernt. Zuletzt löscht die Funktion aus der `ParkplatzMap` den Parkplatz

```ruby
  $scope.deleteParkingspot = function (parkingspot_id) {
    var parkingspot = parkingspotFactory.getParking_Map().get(parkingspot_id);
    if (parkingspot) {
      parkingspot.GoogleMap.marker.setMap(null);
      google.maps.event.removeListener(parkingspot.GoogleMap.clickevent);
      parkingspotFactory.getParking_Map().delete(parkingspot_id);
    }
  }
```
***
### `Google Maps`-Navigation
`$scope.intialize()` initialisiert `Google Map DirectionsService` und `Google Map DirectionsRenderer`, wodurch die notwendige Objekte für eine Navigation von der Nutzerposition zum Parkplatz dargestellt werden.
```ruby
  $scope.initialize = function () {
    {
      $scope.directionsService = new google.maps.DirectionsService();
      $scope.directionsDisplay = new google.maps.DirectionsRenderer({preserveViewport: true});
      $scope.directionsDisplay.setMap($scope.map);
    }
  }
```
***
### $rootScope.$on
Fängt die von `parkingspotFactory` mit Parametern abgefeurten `$emit` auf.
```ruby
  $rootScope.$on('eventCalcRoute', function (event, parkingspot) {
    $scope.calcRoute(parkingspot);
  })

  $rootScope.$on('addMarker', function (event, parkingspot) {
    $scope.addMarker(parkingspot);
  })

  $rootScope.$on('deleteMarker', function (event, parkingspot_id) {
    $scope.deleteParkingspot(parkingspot_id);
  })

  $rootScope.$on('updateUseronMap', function (event, user) {
    $scope.updateUseronMap(user);
  })
```
***
### `Google Map` Parkplatz Navigation
Nutzt das `Google directionsService` zur Berechnung der Navigation von der Userposition zum gewählten Parkplatz. Die Route wird in `$scope.googlemapRoute` gespeichert, um auch die Navigation wiederum von `$scope.map` zu entfernen.

Zusätzlich wird diese Funktion von `ParkingViewCtrl` über `parkingspotFactory` ausgeführt, wodurch ein `$stage.go('main.map')` zu `map.html` navigiert.
```ruby
  $scope.calcRoute = function (parkingspot) {
    var request = {
      origin: {lat: parkingspotFactory.getUser().loc[0], lng: parkingspotFactory.getUser().loc[1]},
      destination: new google.maps.LatLng(parkingspot.data.loc[0], parkingspot.data.loc[1]),
      travelMode: 'DRIVING'
    }
    $scope.googlemapRoute = $scope.directionsService.route(request, function (result, status) {
      if (status == 'OK') {
        $scope.showNavigation = true;
        $scope.showAddParkinspot = false;
        $scope.directionsDisplay.setMap($scope.map);
        $scope.directionsDisplay.setDirections(result);
        $state.go('main.map');
      }
      else {
        console.log(status);
      }
    })
  }
```