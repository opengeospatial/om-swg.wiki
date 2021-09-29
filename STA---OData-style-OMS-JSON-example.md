https://miro.com/app/board/o9J_ltk1Z7Q=/

OData / SensorThings can nest entities

## Plain Observation

`GET …/vx.y/Observations('obs001')`
```
{
  "identifier": "obs001",
  "name": "A measurement of waterflow in the Rhine river",
  "description": "",
  "observationType": "http://www.opengis.net/def/observation-type/OGC/0/by-result-type/measurement",
  "parameters": {},
  "phenomenonTime": "2017-08-17T12:00:00Z/2017-08-17T12:00:00Z",
  "resultTime": "2017-08-17T12:05:00Z",
  "resultQuality": "raw sensor measurement",
  "result": 2.73,
  "unit": "liters per second",
  "metadata": "Some Data that is very meta",
  "ProximateFeatureOfInterest: Observations('obs001')/ProximateFeatureOfInterest
  "UltimateFeatureOfInterest: Observations('obs001')/UltimateFeatureOfInterest
  "ObservingProcedure: Observations('obs001')/ObservingProcedure
  "ObservableProperty: Observations('obs001')/ObservableProperty
  "Observer: Observations('obs001')/Observer
  "Host: Observations('obs001')/Host
}
```

## Expanded Observation

`GET …/vx.y/Observations('obs001')?$expand=ProximateFeatureOfInterest,UltimateFeatureOfInterest,ObservingProcedure,ObservableProperty,Observer,Host`
```
{
  "identifier": obs001
  "name": A measurement of waterflow in the Rhine river
  "description"
  "observationType": http://www.opengis.net/def/observation-type/OGC/0/by-result-type/measurement
  "parameter"
  "phenomenonTime": interval: [ "2017-08-17T12:00:00Z", "2017-08-17T12:00:00Z" ]
  "resultTime": "2017-08-17T12:05:00Z"
  "resultQuality" : raw sensor measurement
  "result": 2.73,
  "unit": "liters per second",
  "metadata": "Some Data that is very meta",
  "ProximateFeatureOfInterest: {},
  "UltimateFeatureOfInterest: {},
  "ObservingProcedure: {},
  "ObservableProperty: {},
  "Observer: {},
  "Host: {},
}
```
