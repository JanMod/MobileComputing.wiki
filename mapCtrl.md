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

```ruby
  $scope.map = new google.maps.Map(document.getElementById("map"), mapOptions);
    ////Circle
    parkingspotFactory.getUser().GoogleMap.circle = new google.maps.Circle({
      strokeColor: '#000000',
      strokeOpacity: 0.8,
      strokeWeight: 2,
      clickable: false,
      fillColor: '#FFFFFF',
      fillOpacity: 0.3,
      map: $scope.map,
      center: {lat: parkingspotFactory.getUser().loc[0], lng: parkingspotFactory.getUser().loc[1]},
      radius: parkingspotFactory.getUser().mapRadius
    });

    parkingspotFactory.getUser().GoogleMap.marker = new google.maps.Marker({
      map: $scope.map,
      animation: google.maps.Animation.DROP,
      position: {lat: parkingspotFactory.getUser().loc[0], lng: parkingspotFactory.getUser().loc[1]}
    });

    $scope.initialize();
    $scope.updateUseronMap(parkingspotFactory.getUser());
    //$interval($scope.loadMarker, 10000);

    var watchOptions = {
      timeout: 3000,
      enableHighAccuracy: false // may cause errors if true
    };

    var watch = $cordovaGeolocation.watchPosition(watchOptions);
    watch.then(
      null,
      function (err) {
        // error
      },
      function (position) {
        console.log("position changed");
        parkingspotFactory.getUser().loc[0] = position.coords.latitude;
        parkingspotFactory.getUser().loc[1] = position.coords.longitude;
        $scope.updateUseronMap(parkingspotFactory.getUser());
      });


    $scope.showAddParkinspot = true;
  }, function (error) {
    console.log("Could not get location");
  });
```