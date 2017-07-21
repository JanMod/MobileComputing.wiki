Der Server nimmt insgesamt 3 Front-End Anfragen entgegen.
1. Hinzufügen von Parkplätzen
1. Löschen von Parkplätzen  
1. Das übergeben von Parkplätzen in einer bestimmten Umgebung.
***
### NodeJS Module
* `mongodb` Modul zur Verwendung von `Mongodb`
* `cors` Modul, welches das Cross-Origin-Problem verhindert. Alternativ:
```ruby
 app.use(function (req, res, next) {
        res.header("Access-Control-Allow-Origin", "*");
        res.header("Access-Control-Allow-Headers", "*");
        next();
    });
```
* `express` Serverseitiges Webframework
* `body-parser` Ermöglicht zugriff auf `req.body`
```ruby
 var parkplatzTable = db.collection("myMarker");
    var mongodb = require('mongodb');
    var cors = require("cors");
    var express = require('express');
    var bodyParser = require('body-parser'); 
```
***
### Parkplatz hinzufügen
Das Front-End sendet über `HTTP.Post` eine Anfrage mit dem Parkplatzobjekt im `req.body`. Das `parkplatzTable`-Object fügt mit `insertOne` das gesendete Objekt zur MongoDB-Datenbank. Ist das Hinzufügen erfolgreich, so wird mit `res.send(result.insertId)' die Bestätigung gesendet. `result.insertId` ist das Ergebnis vom Hinzufügen in die Datenbank. Die einzigartige Id in MongoDb agiert bei einer `Query`-Anfrage als Suchkriterium.
```ruby
 app.post('/setMarker', function (req, res) {
        parkplatzTable.insertOne(req.body, function (err, result) {
            if (err) throw err;
            console.log("Marker recieved from Client " + req.headers.host);
            res.send(result.insertedId);
        })
    });
```
***
### Parkplatz löschen
Bei `HTTP.delete`-Anfrage sendet das Front-End über den Parameter die Parkplatz_id, womit die `parkplatzTable` über `deletOne` beim erfolgreichen Zutreffen das Objekt löscht. `res.send()` sendet eine Bestätigung.
```ruby
    app.delete('/deleteMarker/:_id', function (req, res) {
        parkplatzTable.deleteOne({_id: new mongodb.ObjectID(req.params._id)}, function (err, obj) {
            if (err) throw err;
            else {
                res.send();
            }
        });
    })
```
***
### Parkplätze nach einer bestimmten Umgebung zum Front-End versenden

Das Front-End bekommt bei einer `http.get`-Anfrage eine Liste mit neuen oder nicht aktuellen Parkplätzen zurück. Dabei wird stetig die GPS-Position vom Front-End übermittelt. Zusätzlich schickt das Front-End alle `Parkplätze`._ids, die sich auf der Anwendungen aktuell befinden. Wodurch der Server die Möglichkeit besitzt zwischen alten und neuen Parkplätzen zu differenzieren.
Mit `Mongodb $geoWithin` wird eine Anfrage an die Datenbank mit Position und Suchradius gesendet. Parkplätzen die dieser Anfrage entsprechen, werden in einem Array gespeichert und im `compare`-Algorithmus mit der Liste von `Front-End-Parkplätzen_id` verglichen. 
```ruby
    app.get('/Marker', function (req, res) {
        var radius = parseFloat(req.query.radius)/1000;
        var array_ids = JSON.parse(req.query.parkingspots);
        parkplatzTable.find({
            loc: {
                $geoWithin: {
                    $centerSphere: [[parseFloat(req.query.loc[0]), parseFloat(req.query.loc[1])],
                        radius / 6378.1]
                }
            }
        }).toArray(function (err, result) {
                res.send(compare(array_ids, result));
        })
    });
```
***
### compare-Algorithmus
Der Algorithmus vergleicht die Liste von den `Front-End-Parkplatz-Ids` und dem Ergebnis der `Mongodb Geospatial Query`.
* Beispiel: 
   * `Parkplatz 1` muss gelöscht werden, da er nicht in der `Mongodb Query` vorkam und somit nicht mehr für den Client notwendig ist
      * Lösung: Parkplatz 1 mit `actionFromServer = 'deleting'` markieren.
   * `Parkplatz 2` stimmt über ein mit den `Front-End-Parkplatz-Ids`und der `Mongodb Geospatial Query`_id
   * 'Parkplatz 3' muss hinzugefügt werden, da im `Front-End-Parkplatz-Ids` keine Übereinstimmung gegeben hat
     * Lösung: Parkplatz 3 mit `actionFromServer = 'adding'` markieren.

```ruby
compare = function (array1, array2) {
    console.log(array1.length);
    console.log(array1);
    if (array2.length === 0 && array1 != null) {
        var array = [];
        for (var i = 0; i < array1.length; i++) {
            parkingspotObj = new Object;
            parkingspotObj._id = array1[i];
            parkingspotObj.actionFromServer = "deleting";
            array.push(parkingspotObj);
        }
        console.log("empty array2");
        return array;
    }

    if (array1 != null) {
        var array = [];
        for (var i = 0; i < array1.length; i++) {
            parkingspotObj = new Object;
            parkingspotObj._id = array1[i];
            parkingspotObj.actionFromServer = "";
            array.push(parkingspotObj);
        }

        for (var i = 0; i < array.length; i++) {
            for (var j = 0; j < array2.length; j++) {
                array2[j].actionFromServer = "adding";
                if (array[i]._id == array2[j]._id.toString()) {
                    console.log("ist gleich");
                    array.splice(i, 1);
                    array2.splice(j, 1);
                    if (array.length === 0) {
                        break;
                    }
                    j = -1;
                    i = 0;
                }

                if (array[i]._id != null) {
                    array[i].actionFromServer = "deleting";
                }
            }
        }
        for (var i = 0; i < array2.length; i++) {
            array2[i].actionFromServer = "adding";
        }
        return (array.concat(array2));
    }
    else {
        for (var i = 0; i < array2.length; i++) {
            array2[i].actionFromServer = "adding";
        }
        return array2;
    }
