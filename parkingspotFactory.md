`parkingspotFactory` beinhaltet alle `http`-Anfragen zum Server. Dadurch werden Objektveränderung und Controller-Funktionen auf dieser Factory ausgeführt. Zusätzlich dient die Factory zur Kommunikation zwischen einzelner Controller.

***

## Variablen/Funktionen

* `$http` Modul zur http-Kommunikation
* `$rootScope` Modul für globale Objekte und ermöglicht es vom Factory aus auf Controller-Funktionen zu zugreifen.
```ruby
module.factory('parkingspotFactory', function ($http, $rootScope)
```

***

Speichert in der Datenstruktur alle Parkplätze ab, welche vom Server zugesendet werden. Um auf ein Element einer `Map` zuzugreifen benötigt man einen Schlüssel, wodurch sich die Möglichkeit ergab die `Objekt_id` von der Mongodb als Schlüssel zu verwenden.
```ruby
 var parkplatzMap = new Map();
```

***

`user` wird von `MapCtrl` , `SettingsCtrl` und `ListCtrl` zur gemeinsamer Verwendung von Nutzerinformationen genutzt.
* `user.name`: aktuell noch keinen Nutzen.
* `GoogleMap`: speichert Referenzen von `Google Map Javascript API`
  * `marker`: ist ein `google.map.marker`-Objekt und nutzt die aktuelle GPS-Position des Nutzers
  * 'circle': `google.map.circle`-Objekt zur Visualisierung der Suche von Parkplätzen im eingestellten Bereich.
* `loc`: Im Array wird die GPS-Position des Nutzers gespeichert.
* `jwt`: aktuell noch keinen Nutzen
* 'mapRadius': Größe des Radius zur Parkplatz-Suche.
```ruby
var user = {
      name: "",
      GoogleMap: {
        marker: "",
        circle: ""
      },
      loc: [],
      jwt: "",
      mapRadius: "1000"
    };
```

***

Wird von Controllern genutzt, um auf die `parkplatzMap` und deren Parkplätze zuzugreifen oder zu verändern.    
```ruby
getParking_Map: function () {
        return parkplatzMap;
      }
```

***

Controller können auf `user`zugreifen
```ruby
  getUser: function () {
        return user;
      }
```

***
`getMarkerFromRegion` sendet eine Anfrage an den Server, um die Parkplätze zu bekommen. 
`getMarkerFromRegion` wird immer dann ausgeführt, wenn sich die GPS-Position ändert, das Screen `map.html` oder `list.html` ausgeführt wird.


```ruby
   getMarkerFromRegion: function () {
        _id = Array.from(parkplatzMap.keys()); //Wandelt alle Keys (Mongodb_Object_ids) in ein Array um.
        $http({
          method: 'GET',
          url: 'http://localhost:8080/marker',
          params: { //Übergibt alle _ids der Parkplätze, Radius und die Position des Nutzers
            parkingspots: JSON.stringify(_id), 
            radius: user.mapRadius,
            loc: user.loc
          }
        }).then(function successCallback(response) {

          response.data.forEach(function (item) {
            if (item.actionFromServer == "deleting") {
              item.actionFromServer = "";
              $rootScope.$emit('deleteMarker', item._id);
              console.log("deleting request");
            }
            else if (item.actionFromServer == "adding") {
              console.log("adding request");
              item.actionFromServer = "";
              $rootScope.$emit('addMarker', item);
            }
          });

          $rootScope.$emit('onLoad');
        }, function errorCallback(response) {
          console.log("HTTP: Get all Marker error");
        })
      }```
