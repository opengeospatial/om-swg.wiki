https://miro.com/app/board/o9J_ltk1Z7Q=/

## Observer
```json
{
    "type": "Feature",
    "id": "observer001",
    "geometry": {
        "type": "Point",
        "coordinates": []
    },
    "where": null,
    "properties": {
      "name": ["ACME River flow Sensor 001"],
      "description": "A really smooth sensor",
      "link": ["https://acme.example/acme_no2_001.html"]
    }
}
```

## Observation

```json
{
    "type": "Feature",
    "id": "obs001",
    "geometry": {
        "type": "Point",
        "coordinates": [
            24.96131,
            60.20307
        ]
    },
    "where": null,
    "when": {
        "interval": [ "2017-08-17T12:00:00Z", "2017-08-17T12:00:00Z" ] 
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
            "@context": "https://foo.bar.org/observationapi/parameter/ld-context/met-surface-observations.json",
            "slidingAveragingTimeSeconds": 10,
            "sampleRatePerMinute": 60
        },
        "phenomenonTime": {
            "interval": [ "2017-08-17T12:00:00Z", "2017-08-17T12:00:00Z" ]
        },
        "resultTime": {
            "instant": "2017-08-17T12:01:25Z"
        },
        "resultQuality": {
            "@context": "https://foo.bar.org/observationapi/qc/ld-context/met-surface-observations.json",
            "what-ever-QC-flag": "pass"
        },
        "validTime": {
            "interval": [ "2017-08-17T12:00:00Z", "2017-08-17T15:00:00Z" ]
        },
        "observingProcedure": {
            "href": "https://foo.bar.org/observationapi/procedures/met-surface-observations",
            "title": "Meteorological surface observations"
        },
        "observedProperty": {
            "href": "http://vocab.nerc.ac.uk/collection/P07/current/CFSN0023/",
            "title": "Air temperature"
        },
        "observer": {
            "href": "https://foo.bar.org/observationapi/sensors/aws310",
            "title" :"Vaisala AWS310"
        },
        "host": {
            "href": "https://foo.bar.org/observationapi/features/collections/stations/item/123345",
            "title": "Helsinki Kumpula weather observation station"
        },
        "ultimateFeatureOfInterest": {
            "href": "http://sws.geonames.org/843429/about.rdf",
            "title": "Helsinki Kumpula"
        },
        "proximateFeatureOfInterest": {
            "href": "https://foo.bar.org/observationapi/features/collections/samples/item/123345",
            "title": "SpatialSample of air bubble with diameter of 10m around the Helsinki Kumpula weather observation station centered at 10m height above the ground"
        },
        "result": {
            "@context": "http://schemas.opengis.net/oms/ld-context/result/measure.json",
            "unitOfMeasure": {
                "href": "http://www.opengis.net/def/uom/UCUM/degC",
                "title": "Degree Celsius"
            },
            "value": 10.1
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



