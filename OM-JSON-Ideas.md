# Core JSON Schema
## Brainstorming from June 2021 TC

https://miro.com/app/board/o9J_l_YiKZY=/

## Standalone observation with references

In the core schema, associations with other classes can be implemented using xlink properties.

```json
{
    "observer": {
        "title": "Water Gage",
        "href": "http://myapi.org/observers/47889225"
    },
    "proximateFeatureOfInterest": {
        "title": "USGS Site #02339455",
        "href": "http://myapi.org/samplingFeatures/558965"
    },
    "observedProperty": {
        "title": "Discharge",
        "href": "http://usgs.gov/def/parameters/Discharge"
    },
    "phenomenonTime": "2014-03-01T13:00:00Z",
    "resultTime": "2014-03-01T13:00:00Z",
    "result": {
        "uom": "m3/s",
        "value": 10.3
    }
}
```

## Standalone observations with inline content

In this example, the proximate feature of interest is a sampling point provided as inline GeoJSON, which itself references the sampled feature.

*Note that the sampled feature property can reference a feature in another service (here an OGC feature API endpoint). This is one of the strength of using xlink rather than relying strictly on an API specific linking mechanism.*

```json
{
    "observer": {
        "title": "Water Gage",
        "href": "http://myapi.org/observers/47889225"
    },
    "proximateFeatureOfInterest": {
        "type": "Feature",
        "geometry": {
            "type": "Point",
            "coordinates": [43.15892, 2.51478]
        },
        "properties": {
            "name": "USGS Site #02339455",
            "sampledFeature": {
                "title": "Allen Creek",
                "href": "http://myfeatureapi.org/collections/45/items/4788"
            }
        }
    },
    ...
}
```

## Observation attached to a parent collection

Below is an example of an observation collection that defines common observation characteristics.

```json
{
    "name": "Observations at Site 02339455",
    "description": "Water observations collected at USGS site #02339455",
    "observer": {
        "type": "Feature",
        "properties": {
            "name": "Water Gage",
            "href": "http://myapi.org/observers/47889225"
        }
    },
    "proximateFeatureOfInterest": {
        "type": "Feature",
        "geometry": {
            "type": "Point",
            "coordinates": [1.5, 1.5]
        },
        "properties": {
            "name": "USGS Site #02339455",
            "sampledFeature": {
                "title": "Allen Creek",
                "href": "http://myfeatureapi.org/collections/45/items/4788"
            }
        }
    },
    "ultimateFeatureOfInterest": {
        "title": "Allen Creek",
        "href": "http://myfeatureapi.org/collections/45/items/4788"
    },
    "observedProperties": [
        {
            "title": "GageHeight",
            "href": "http://usgs.gov/def/parameters/GageHeight"
        },
        {
            "title": "Discharge",
            "href": "http://usgs.gov/def/parameters/Discharge"
        }
    ]
}
```

An observation instance attached to the above collection would be encoded as shown below:

```json
{
    "collection": {
        "title": "Observations at Site 02339455",
        "href": "http://myapi.org/obsCollections/425"
    },
    "phenomenonTime": "2014-03-01T13:00:00Z",
    "resultTime": "2014-03-01T13:00:00Z",
    "result": {
        "uom": "m3/s",
        "value": 10.3
    }
}
```


# SensorThings Profile

Associations to resources stored by SensorThings API can be provided using `navigationLinks`. Can it also be used to point to a separate SensorThings server?

Associations to external resources can be provided using xlink properties.

The following examples assume SensorThings `Datastream` resource will be replaced by the `ObservationCollection` resource in v2:


The collection:

```json
{

}
```

And the associated observation instance:

```json
{
    "collection@iot.navigationLink": "http://example.org/sta/v1.0/ObservationCollections(18)",
        
    "proximateFeatureOfInterest": {
        "title": "USGS Site #02339455",
        "href": "http://example.org/sta/v1.0/FeaturesOfInterest(558965)"
    },
    "proximateFeatureOfInterest@iot.navigationLink": "http://example.org/sta/v1.0/FeaturesOfInterest(558965)",

    "phenomenonTime": "2014-03-01T13:00:00Z",
    "resultTime": "2014-03-01T13:00:00Z",
    "result": 10.3
}
```