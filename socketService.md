Der Service sendet vom `parkingViewCtrl` an `mapCtrl` die Funktion `CalcRoute` auf, womit die `Google Maps` Navigation genutzt werden kann.

```ruby
   $rootScope.$emit('eventCalcRoute', {
      data: parkingspot
    });
  }
```