https://miro.com/app/board/o9J_ltk1Z7Q=/

## Observer
```json
{
    "type": "Feature",
    "links": [
    {
      "href": "https://acme.example/oms/observers/observer001?f=json",
      "rel": "self",
      "type": "application/geo+json",
      "title": "This document"
    },
    {
      "href": "https://acme.example/oms/observers/observer001?f=html",
      "rel": "alternate",
      "type": "text/html",
      "title": "This document as HTML"
    },
    {
      "href": "https://acme.example/schema/oms/observer",
      "rel": "describedby",
      "type": "application/schema+json",
      "title": "JSON Schema of this document"
    },
    {
      "href":"https://geojson.org/schema/Feature.json",
      "rel":"describedby",
      "type":"application/schema+json",
      "title":"This a document is a GeoJSON Feature"
    }
  ],
    "featureType": "[oms-json:Observer]",
    "id": "observer001",
    "geometry": {
        "type": "Point",
        "coordinates": []
    },
    "coordRefSys": "http://www.opengis.net/def/crs/EPSG/0/5555",
    "where": {
      "type": "Point",
      "coordinates": []
    },
    "properties": {
      "name": ["ACME River flow Sensor 001"],
      "description": "A really smooth sensor"
    }
}
```
### Requirements class Observer

Conforms to
* OMS requirements class ```http://www.opengis.net/spec/om/3.0/conf/obs-basic/Observer```.
* FG-JSON Feature requirements class "feature types"
* FG-JSON Feature requirements class "spatial geometry"
* FG-JSON Feature requirements class "coordinate reference system"

**Requirement 1**:

The ```link``` attribute defined by OMS requirement ```http://www.opengis.net/spec/om/3.0/req/gen/link-sem``` SHALL be implemented using the an OGC API Link Object with relation ```alternate``` included in the ```links``` array.


**Requirement 2**:

The ```location``` attribute defined by OMS requirement ```http://www.opengis.net/spec/om/3.0/req/gen/location-sem``` SHALL be implemented using either of the following two options depending on the coordinate reference system used:
1. If the ```location``` geometry of the Observer can be represented as a valid GeoJSON geometry (one of the GeoJSON geometry types, in WGS84), it SHALL be encoded as the value of the ```geometry``` member. There SHALL additionally be a ```where``` member with the value ```null```.
2. If the ```location``` geometry of the Observer cannot be represented as a valid GeoJSON geometry, it is encoded as the value of the ```where``` member. There MAY additionally be a ```geometry``` member with a valid GeoJSON geometry value in the coordinate reference system WGS84 as specified in the GeoJSON standard representing an approximation of the ```location``` geometry. If such approximation is not available, the ```geometry``` member SHALL be provided with value ```null```.
.


**Recommendation 1**
If the ```location``` geometry of the Observer is encoded as the value of the ```where``` member, a valid GeoJSON geometry MAY additionally be provided in the ```geometry``` member in the coordinate reference system WGS84 as specified in the GeoJSON standard. (otherwise "geometry" is set to null).

## Observation

```json
{
    "type": "Feature",
    "id": "obs001",
    "geometry": {
        "type": "Point",
        "coordinates": []
    },
    "where": null,
    "when": {
        "interval": [ "2017-08-17T12:00:00Z", "2017-08-17T12:01:00Z" ] 
    },
    "properties": {
        "featureType": "Observation",
        "observationType": [
            {
                "title": "Measurement",
                "href": "http://www.opengis.net/def/observation-type/OGC/0/by-result-type/measurement"
            }
        ],
        "parameter": {
           "sensorOption1": "aValue",
           "sensorOption2": 2.5
        },
        "phenomenonTime": "2017-08-17T12:00:00Z/PT1M",
        "resultTime": "2017-08-17T12:01:25Z",
        "resultQuality": "raw sensor measurement",
        "validTime": "2017-08-17T12:01:25Z/P1D",
        "observingProcedure": {
            "href": "obsProc1",
            "title": "stream gauge"
        },
        "observedProperty": {
            "href": "obsProp1",
            "title": "stream flow"
        },
        "observer": {
            "href": "observer001",
            "title" :"ACME River flow Sensor 001"
        },
        "host": {
            "href": "A060005050",
            "title": "Le Rhin en Allemagne [Kehl Kronenhof]"
        },
        "ultimateFeatureOfInterest": {
            "href": "A---0000",
            "title": "the Rhine in France"
        },
        "proximateFeatureOfInterest": {
            "href": "sample001",
            "title": "Point sample around Le Rhin en Allemagne [Kehl Kronenhof]"
        },
        "result": {
            "unitOfMeasure": {
                "href": "http://qudt.org/vocab/unit/L-PER-SEC",
                "title": "Litre Per Second"
            },
            "value": 2.73
        }
    }
}
```

## Host

## Deployment

## ObservedProperty

## ObservingProcedure

## SpatialSample

## GenericDomainFeature



