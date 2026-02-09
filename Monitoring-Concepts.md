## Monitoring Concepts
With the introduction of the classes from the European INSPIRE Environmental Monitoring Facilities model (reduced to Monitoring Facility), some new concepts have been proposed. In this page, we try and further clarify these concepts.

### Monitoring Facility
A georeferenced object directly collecting or processing data about objects whose properties (e.g. physical, chemical, biological or other aspects of environmental conditions) are repeatedly observed or measured. An environmental monitoring facility can also host other environmental monitoring facilities.

Monitoring Facility is well aligned with the OMS:Host concept. It adds additional contextual information, including:
- representative point
- operational activity times
- relations to other Monitoring Facilities, Networks and Activities

In some cases, e.g. air quality, Monitoring Facilities can be actually buildings or containers hosting equipment. In other cases, Monitoring Facilities can be more abstract, e.g. soil monitoring, describing the location of repeated surveys.

### Monitoring Network
Administrative or organisational grouping of MonitoringFacilities managed the same way for a specific purpose, targeting a specific area. Each network respects common rules aiming at ensuring coherence of the observations, especially for purposes of MonitoringFacilities, mandatory parameters selection, measurement methods and measurement regime.

The Monitoring Network class can link to Monitoring Facilities (indicating when the Facility participated within this Network) as well as Monitoring Activities

### Monitoring Programme
Framework based on policy relevant documents defining the target of a collection of observations and/or the deployment of MonitoringFacilities or MonitoringNetworks on the field. 
Usually an Monitoring Programme has a long term perspective over at least a few years.

Examples: ICP Forest, ICP Integrated Monitoring

### Monitoring Activity
Specific set of MonitoringFacilities or MonitoringNetworks used for a given domain in a coherent and concise timeframe, area and purpose. Usually the information collected is treated as one time step in a long term monitoring programme. It is a concrete realisation of a given MonitoringProgramme.

For example a vessel could be equipped with a collection of MonitoringFacilities for a given campaign (= MonitoringActivity) fulfilling an MonitoringProgramme requirements. Then, after a given period this exact same vessel could be equipped with another set of MonitoringFacilities for another campaign fulfilling another MonitoringProgramme requirements.
