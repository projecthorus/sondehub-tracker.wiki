The SondeHub Tracker provides live and historical view of the data contained within the [SondeHub Radiosonde telemetry database](https://github.com/projecthorus/sondehub-infra/wiki). This data is openly available, and licensed under [Creative Commons By-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/).

While primarily designed to assist with the tracking, recovery and re-use of meteorological radiosondes, it also provides a view of the meteorological data (for [supported radiosonde types](https://github.com/projecthorus/sondehub-infra/wiki#sondehub-uploading-support)) gathered by these devices. 

We will endeavour to keep this page up-to-date, however some sections may become out-of-date. If you find an error, please contact Mark at `vk5qi<at>rfhead.net`.

### Acknowledgments
* SondeHub's operating costs are currently funded through a grant from [Amateur Radio Digital Communications](https://www.ampr.org/), along with regular contributions from our [Patreon](https://patreon.com/sondehub) supporters.
* All of the data shown on SondeHub is contributed by hundreds of receiver stations all around the world! A huge thanks to these stations for freely contributing their data.
* The SondeHub Tracker map is based heavily on the [HabHub Tracker](https://tracker.habhub.org) (used for tracking hobbyist high-altitude balloon launches), and we thank [Rossen Georgiev](https://github.com/rossengeorgiev/habitat-mobile-tracker) for their excellent work! Our version of the tracker switches to using Leaflet instead of the Google Maps API, and including SondeHub database specific features.
* The [Tawhiri](https://github.com/cuspaceflight/tawhiri) flight-path prediction system used by SondeHub was developed by [Cambridge University Space-Flight](https://github.com/cuspaceflight). We run our own instance of Tawhiri, utilising wind data gathered from the [Global Forecast System S3 mirror](https://registry.opendata.aws/noaa-gfs-bdp-pds/).

### How to access the tracker
* **Default Mode:** `https://tracker.sondehub.org/` or `https://sondehub.org/`
* **Single-Sonde View:** `https://sondehub.org/<serial_number_here>`  (Useful when linking to a particular radiosonde path!)
* **Historical View:** `https://sondehub.org/historical` (Not yet available)

## SondeHub Map Overview
The following diagram shows the basic functions of the SondeHub Tracker in its default operating mode, when accessed via `https://sondehub.org`. 

![SondeHub Map Overview](https://rfhead.net/sondes/docs/sondehub_overview.jpg)

On first page load, all of the radiosondes on the left of the screen will be 'collapsed', only showing the radiosonde type and serial number. Clicking on an entry will expand it, showing detailed telemetry data. The map will automatically be panned and zoomed to show the selected radiosonde. Clicking a radiosonde on the map will also select and expand the corresponding list entry.

Like any other browser-based mapping system, you can pan around the map by clicking and dragging, and zoom using either the zoom controls at the bottom-right of the map, or by scrolling. The map layer can be changed using the control at the top-left of the map. If browser location services are enabled, you can pan to your own location by clicking the coordinates to the right of the search box, at the top-left of the map.

By default, only the last 3 hours of telemetry data is shown (along with any live data received since the page was loaded). Up to 12 hours of data can be loaded via this selection (a limitation designed to avoid too many datapoints appearing on the map). When requesting data for longer time periods, data will be ['decimated'](https://en.wikipedia.org/wiki/Downsampling_(signal_processing)) to limit download sizes. Clicking on a particular radiosonde will load in the full-resolution data for that radiosonde.

To search for data from older radiosondes, either enter the serial number (if known) in the search box at the top-left of the map, or use the Historical Launch Site Data feature (described further below).

### Map Legend
The following table provides some description of the different icons visible on the map.

| Icon  | Description | | Icon | Description |
| ------------- | ------------- |--|--|--|
| ![Receiver](https://rfhead.net/sondes/docs/green_receiver.jpg)  | Receiver Station  | | ![Radiosonde Landed](https://rfhead.net/sondes/docs/payload_icon.png) | Radiosonde (Landed) |
| ![Receiver - Patreon](https://rfhead.net/sondes/docs/bronze_receiver.jpg) ![Receiver - Patreon](https://rfhead.net/sondes/docs/silver_receiver.jpg) | Receiver Station ([Patreon](https://patreon.com/sondehub) Supporter) | | ![Radiosonde Recovered](https://rfhead.net/sondes/docs/payload-recovered.png) | Radiosonde (Recently Recovered) |
| ![Launch Site Icon](https://rfhead.net/sondes/docs/launch_site_icon.jpg) | Launch Site | | ![Radiosonde Not Recovered](https://rfhead.net/sondes/docs/payload-not-recovered.png) | Radiosonde (Recovery Failed)) |
| ![Balloon Ascending](https://rfhead.net/sondes/docs/balloon_icon.png) | Radiosonde (Ascending) | | ![Chase Car](https://rfhead.net/sondes/docs/car-blue.png) | Chase Car |
| ![Balloon Descending](https://rfhead.net/sondes/docs/parachute_icon.png) | Radiosonde (Descending) | | 

Note that multiple colours are used to distinguish different radiosondes, landed payloads, and chase-cars. 


### Settings Tab
The Settings Tab contains various adjustments to what and how data is shown on the map. These options are mostly self-explanatory, and may assist with de-cluttering the map in cases where lots of data is shown.

A few important settings are:
* 

### Chase Car Tab


### Recovery Tab

### Weather Tab



## Accessing Launch Site Data

### Flight-Path Predictions

### Historical Launch Data
