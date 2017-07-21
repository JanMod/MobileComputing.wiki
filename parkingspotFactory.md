Da ein Angular Factory ein Singleton ist, bietet es sich an alle Objekte in einer Factory abzuspeichern.
`parkingspotFactory` beinhaltet alle `http`-Anfragen zum Server, dadurch werden Objektveränderung und Controller-Funktionen auf dieser Factory ausgeführt. Zusätzlich dient die Factory als eine Schnittstelle zur Kommunikation zwischen Controllern.

***

## Variablen/Funktionen

* `$http` Modul zur http-Kommunikation
* `$rootScope` Modul für globale Objekte und ermöglicht es vom Factory aus auf Controller-Funktionen zu zugreifen.
```ruby
module.factory('parkingspotFactory', function ($http, $rootScope)
```

***
### Parkplatz Datenstruktur
Speichert in der Datenstruktur alle Parkplätze ab, welche vom Server zugesendet werden. Um auf ein Element einer `Map` zuzugreifen benötigt man einen Schlüssel, wodurch sich die Möglichkeit ergab die `Objekt_id` von der Mongodb als Schlüssel zu verwenden.
```ruby
 var parkplatzMap = new Map();
```

***
### User Objekt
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
### Parkplätze vom Server bekommen
`getMarkerFromRegion` sendet eine Anfrage an den Server, um in der Umgebung liegende Parkplätze zu bekommen. Der Server sendet bei einer erfolgreichen Verarbeitung ein `response`-Array. `response.data` beinhaltet die Parkplätze, die hinzugefügt oder gelöscht werden. Dazu werden die Parkplatz-Objekte bzw. 'response.data.actionFromServer' mit der entsprechender Aktion markiert.
* Wenn `response.data.actionFromServer === "deleting"`
  * Dann führe die Funktion aus `MapCrtl.deleteMarker` mit der `response.data_id` als Parameter
* Wenn `response.data.actionFromServer === "adding"`
  * Dann ruf die Funktion `MapCtrl.addMarker` mit `response.data` als Parameter

$rootScope.$emit('functionname') feuert ein Event an $rootScope$on('functionname'). Dabei sucht `$emit` abwärts in der `Scope`-Hierarchie.

`getMarkerFromRegion` wird immer dann ausgeführt, wenn sich die GPS-Position oder das Screen `map.html`/ `list.html` ausgeführt wird.

```ruby
   getMarkerFromRegion: function () {
        _id = Array.from(parkplatzMap.keys()); //Wandelt alle Keys (Mongodb_Object_ids) in ein Array um.
        $http({
          method: 'GET',
          url: 'http://localhost:8080/marker',
          params: { /*Übergibt alle _ids der Parkplätze, Radius und die Position des Nutzers*/
            parkingspots: JSON.stringify(_id), 
            radius: user.mapRadius,
            loc: user.loc
          }
        }).then(function successCallback(response) {

          response.data.forEach(function (item) {
            if (item.actionFromServer === "deleting") {
              $rootScope.$emit('deleteMarker', item._id);
              console.log("deleting request");
            }
            else if (item.actionFromServer === "adding") {
              console.log("adding request");
              item.actionFromServer = "";
              $rootScope.$emit('addMarker', item);
            }
          });

          $rootScope.$emit('onLoad');
        }, function errorCallback(response) {
          console.log("HTTP: Get all Marker error");
        })
      }
```

***
### Parkplatz-Objekt
Parkplatzobjekt-Konstruktor 
* `GoogleMap` Google Map Objekte Referenz
  * `marker` Google Map Marker Objekt
  * `clickevent` Clickevent vom jeweiligen `GoogleMapMarker` 
* `type` kein Nutzen aktuell
* `actionFromServer` Der Server markiert den Parkplatz, ob er hinzugefügt oder gelöscht werden soll. 
* `name` Name vom Parkplatz
* `loc` Speichert die Geo-Position im Array
* `price` Preis 
* `other` kein Nutzen aktuell
* `spotMax` die maximale Kapazität 
* `sporCurrent` kein Nutzen aktuell
* `time` kein Nutzen aktuell

```ruby
  createParkingspotObject: function () {
        Parkingspot = {
          GoogleMap: {
            marker: "",
            clickevent: ""
          },
          type: "myMarker",
          actionFromServer: "",
          name: "",
          loc: [],
          price: "",
          others: "",
          spotMax: "",
          spotCurrent: "0",
          time: ""
        }
        return Parkingspot;
     }
```

***
### Parkplatz zum Server hinzufügen
`MapCtrl` sendet eine Anfrage mit zwei Callback-Funktionen an `addParkingspotDatabse`.  
`addParkingspotDatabse` sendet an den Server `JSON.stringify(parkingspot)`. Bei einer erfolgreichen Antwort, sendet der Server die `Object_id` von der MongoDB zum Clienten. Dabei wird in das `parkingspot._id` die `response.data` hinzugefügt. `addMarkerCallback(parkingspot)` ist eine Funktion im `MapCtrl` und fügt den Parkplatz zu `Google Map API` und `parkplatzMap` hinzu
```ruby
  addParkingspotDatabse: function (parkingspot, addMarkerCallback, closeAddingCallback) {
        closeAddingCallback();
        parkingspot.GoogleMap.marker = "";
        parkingspot.GoogleMap.clickevent = "";
        $http.post('http://localhost:8080/setMarker', JSON.stringify(parkingspot)).then(function 
        successCallback(response) {
          parkingspot._id = response.data;
          addMarkerCallback(parkingspot);

        }, function errorCallback(response) {
          console.log("Not able to insert a parking spot into the  database");
        })}
```

***
### Parkplatz im Server löschen
`parkingviewCtrl` übergibt beim Entfernen die jeweilige Object_id an `deleteParkingspotDatabase`. Von `deleteParkingspotDatabase` aus wird eine `http.delete` Anfrage mit der jeweiligen _id versendet. Sendet der Server eine `response` dann ruft er mit `$rootScope.$emit` die Funktion `MapCtrl.deleteMarker` auf. In `deleteMarker` wird das Objekt von `parkingplatzMap` entfernt. Der entsprechende `Google Marker` und `Marker.clickevent` werden auch von `Google Map Api` entfernt.
```ruby
 deleteParkingspotDatabase: function (parkingspot_id) {
        $http.delete('http://localhost:8080/deleteMarker/' + parkingspot_id).then(function successCallback(response) {
          $rootScope.$emit('deleteMarker', parkingspot_id);
        }, function errorCallback(response) {

          console.log("Not able to delete a this parking spot");
        })
      }
```
