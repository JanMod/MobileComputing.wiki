`parkingviewCtrl` wird beim Betätigen eines Parkplatzes von 'mapCtrl' oder `listCtrl` ausgeführt. Über `$stateParams` wird die jeweilige `Parkplatz_id`verschickt und abgefangen. Anhand der `Parkplatz_id` kann das Objekt durch `parkingspotFactory.getParking_Map().get(Parkplatz_id)` erstellt werden. Die visuelle Darstellung ist in der Datei `parking_spot.html` beschrieben.

***
### Bestätigungsdialog
Durch das Anklicken des Entfernen-Buttons in `parking_spot.html` erscheint ein Bestätigungsdialog.

Beim Bestätigen wird `parkingspotFactory.deleteParkingspotDatabase($scope.parkingspot._id)` ausgeführt und mit `$ionicHistory.goBack()` einen Schritt zurück im URL-Verzechnis gegangen, wodurch zum vorherigen Screen gewechselt wird.  
```ruby
 $scope.showConfirm = function () {
    var confirmPopup = $ionicPopup.confirm({
      title: $scope.parkingspot.name + ' entfernen.',
      template: 'Bist du da dir sehr sicher?',
      cancelText: 'Abbrechen'
    });

    confirmPopup.then(function (res) {
      if (res) {
        parkingspotFactory.deleteParkingspotDatabase($scope.parkingspot._id);
        $ionicHistory.goBack();
      }
    });
  };
```

***
### Navigieren
Sobald im `parking_spot.html` auf Navigieren geklickt worden ist, wird der Service `SocketService.calcRoute($scope.parkingspot)` ausgeführt. 
```ruby
  $scope.navigate = function () {
    SocketService.calcRoute($scope.parkingspot);
  }
```