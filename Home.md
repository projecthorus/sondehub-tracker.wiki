# SondeHub Tracker
This page provides an attempt to document the many features available within the SondeHub Tracker.

We will endeavour to keep this page up-to-date, however some sections may become out-of-date. If you notice issues, please contact Mark at `vk5qi<at>rfhead.net`

### Acknowledgments
* SondeHub's operating costs are currently funded through a grant from [Amateur Radio Digital Communications](https://www.ampr.org/), along with regular contributions from our [Patreon](https://patreon.com/sondehub) supporters.
* All of the data shown on SondeHub is contributed by hundreds of receiver stations all around the world! A huge thanks to these stations for freely contributing their data.
* The SondeHub Tracker map is based heavily on the [HabHub Tracker](https://tracker.habhub.org), and we thank [Rossen Georgiev](https://github.com/rossengeorgiev/habitat-mobile-tracker) for their excellent work! Our version of the tracker switches to using Leaflet instead of the Google Maps API, and including SondeHub database specific features.
* The [Tawhiri](https://github.com/cuspaceflight/tawhiri) flight-path prediction system used by SondeHub was developed by [Cambridge University Space-Flight](https://github.com/cuspaceflight). We run our own instance of Tawhiri, utilising wind data gathered from the [Global Forecast System S3 mirror](https://registry.opendata.aws/noaa-gfs-bdp-pds/).

## Purpose
The SondeHub Tracker provides live and historical view of the data contained within the [SondeHub Radiosonde telemetry database](https://github.com/projecthorus/sondehub-infra/wiki). This data is openly available, and licensed under [Creative Commons By-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/).



## SondeHub Map Overview
The following shows the basic functions of the SondeHub Tracker.

![SondeHub Map Overview](https://rfhead.net/sondes/docs/sondehub_overview.jpg)

### Map Legend

| Icon  | Description | | Icon | Description |
| ------------- | ------------- |--|--|--|
| ![Receiver](https://rfhead.net/sondes/docs/green_receiver.jpg)  | Receiver Station  | | ![Radiosonde Landed](https://rfhead.net/sondes/docs/payload_icon.png) | Radiosonde (Landed) |
| ![Receiver - Patreon](https://rfhead.net/sondes/docs/bronze_receiver.jpg) ![Receiver - Patreon](https://rfhead.net/sondes/docs/silver_receiver.jpg) | Receiver Station ([Patreon](https://patreon.com/sondehub) Supporter) | | ![Radiosonde Recovered](https://rfhead.net/sondes/docs/payload-recovered.png) | Radiosonde (Recently Recovered) |
| ![Launch Site Icon](https://rfhead.net/sondes/docs/launch_site_icon.jpg) | Launch Site | | ![Radiosonde Not Recovered](https://rfhead.net/sondes/docs/payload-not-recovered.png) | Radiosonde (Recovery Failed)) |
| ![Balloon Ascending](https://rfhead.net/sondes/docs/balloon_icon.png) | Radiosonde (Ascending) | | ![Chase Car](https://rfhead.net/sondes/docs/car-blue.png) | Chase Car |
| ![Balloon Descending](https://rfhead.net/sondes/docs/parachute_icon.png) | Radiosonde (Descending) | | 

Note that multiple colours are used for radiosondes, landed payloads, and chase-cars. 

## Settings Tab
Explain important settings.

## Chase Car Tab

## Recovery Tab

## Weather Tab

## Launch Site Data

### Flight-Path Predictions

### Historical Launch Data
