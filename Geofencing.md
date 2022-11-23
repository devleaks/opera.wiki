The core of Opera is geofencing.

A stream processor reports when an aircraft or a ground support vehicle enters or exits an area of interest.

Geofencing is applied on numerous areas of interest:
 - Runways
 - Taxiways
 - Aprons
 - Parking positions
 - Service areas
 - Service roads
 - "no man lands" areas
 - ...

We monitor vehicle "movements" by connecting successive geofences
and deduce overall average speed of travels between meaningful areas of interest.

Examples:

 * Taxi in or out times of aircraft from/to a runway to/from their parking position
 * Travel time of a ground support vehicle from one area of the airport to another area.

From average timing information, together with detected repeated patterns,
we compute operational effectiveness.

The operational effectivement is first computed from raw, lower level values,
such as timing information.
Then we progressively aggregate values by different criteria
(vehicles of same type, vehicle going from/to same areas, ...)
to provide a comprehensive overview of the operational effectiveness.

