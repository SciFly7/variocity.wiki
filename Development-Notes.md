While sitting on the devel branch I want to first get the android program structure right.
This will require some attention to what and how sensor data will be used.

The possible sensor to be included are:

* Accelerometer
* Barometer
* Gyroscope
* Magnetic Field (maybe/maybe not since reliability can change based on location)

First off we want to get as much data as quickly as possible and somehow store this data (or at least some of it) for later processing.

## Next

I've decided (though still a little unsure) to set up a service class to manage all the sensors and to write the data to file(s). The reason I chose to use a service is because of the background file writes.

For the completed app the data will be used in real time and there will be less use for stored data. However it maybe that some stored data will be valuable and hece the "service" method for collecting the data may be the better option than running the sensor event listeners in the UI thread.