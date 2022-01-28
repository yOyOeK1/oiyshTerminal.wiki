Small application running on android. Target is to provide sensors from device to use it where you want it.

Sensors:
- gps
- accelerometer
- magnetometer

Supporting:
- reading gps, accelerometer, magnetometer
- sending data to mqtt
- providing simple nmea informations at :19889 tcp. Fix for bug in <5.0 opencpn if you have problem with jumping boat next to .00 of seconds in your location. On new phones I think it's 64 bit arch problem rounding in <5.0 opencpn have bug. Rounding when conversion is made from decimal location no nmea 0182 $xxRMC there is bug. If fractions of seconds in your location is starting from .0054 you will be at .54 location it's happening at latitude and longitude and jump is appearing. This App is making conversion different way and it's hosted at tcp :19889 of the device running this.
- accelerometer, magnetometer rotation correction (setting and data on mqtt for now)
- adjustable refresh speed


Videos:

https://www.youtube.com/watch?v=mAqlO0_Jui0


 
