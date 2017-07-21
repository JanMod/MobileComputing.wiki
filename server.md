Der Server nimmt insgesamt 3 Front-End Anfragen entgegen.
1. Hinzufügen von Parkplätzen
1. Löschen von Parkplätzen  
1. Das übergeben von Parkplätzen in einer bestimmten Umgebung.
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


