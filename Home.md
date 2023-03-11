![Welcome in oiyshTerminal - Logo](https://github.com/yOyOeK1/oiyshTerminal/blob/main/ySS_calibration/images/otWorld1.png?raw=true)

**Important!** Although oiyshTerminal was created for our boat it is not limited to boats alone. Every time the word boat is used feel free to substitute it with home, RV, car, dinghy or whatever else you choose to use it for. Most of the features currently included are boat specific but you are free to modify them to your needs or create your own. With that out of the way...

# What is oiyshTerminal ?

Imagine your boat has an **onboard computer that has access to all the information about the boat you wish it to have and displays it in the way you wish it too**. For a lot of sailors it sounds futuristic and/or expensive, but this is exactly what oiyshTerminal was created for. The software part is free and open-source and the hardware can be created easily and cheaply* or also for free. The basic functionality requires only a smartphone. We provide the base puzzles that you can either use as is or modify to your liking. 

OiyshTerminal is not a black box solution. Depending on which functionalities you choose to implement you might need to put some of the pieces of the puzzle together. This is done on purpose as we believe that everyone with **minimal amount of effort, regardless of the level of technical knowledge they have,** is able to do it. This approach ensures that you have at least basic knowledge of the system you are using. It will give you at minimum the ability to troubleshoot it if needed and perhaps also enough confidence to explore further and expand the system to your specific needs.

If you are not willing to put in the minimal effort this is probably not a project for you and we hope you can afford 'off the shelve solutions' and their installation fees.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/B0B0DFYGS)

# Practical use cases

_( again some of these are boat specific but the system can be used elsewhere as well )_

* battery monitoring system
* navigation instruments (depth, compass, chart plotter, wind, speed, [basic sail](https://github.com/yOyOeK1/oiyshTerminal/tree/main/ySS_calibration/sites/basic_sail), [iloo Nav](https://github.com/yOyOeK1/oiyshTerminal/tree/main/ySS_calibration/sites/iloo_nav), etc)
* [autopilot](https://github.com/yOyOeK1/oiyshTerminal/tree/main/ySS_calibration/sites/autopilot_v3_svg)
* [music sync player](https://github.com/yOyOeK1/oiyshTerminal/tree/main/ySS_calibration/sites/music_sync)
* [weather radar station](https://github.com/yOyOeK1/oiyshTerminal/wiki/Use-case-03-radar-picture-with-history)
* resource management
* [gps wifi hot spot](https://github.com/yOyOeK1/oiyshTerminal/wiki/Use-case-04-GPS-Access-Point)
* notification/alarm system
* engine controls
* and many more

# Puzzles of oiyshTerminal

## Software side

You can find detailed installation information on respective wiki pages 

* [ySensorsService](https://github.com/yOyOeK1/oiyshTerminal/wiki/installing-09-ySensorsService-manager) - gps, pitch, heel, orientation rotation correction app
* [termux](https://github.com/termux/termux-app) - linux shell provider for android
* [termux:api](https://github.com/termux/termux-api) - gate to some device information
* [mqtt](https://mosquitto.org/) - communication layer for IoT devices (mosquitto)
* [mysql](https://mariadb.org/) - data base storage place. Store long term data for graphana or different analysis
* [Node-red](https://nodered.org/) - :) graphical base programming / logic creator / data processing
* [grafana](https://grafana.com/) - base analysis service, nice graphs
* [cMqtt2Mysql](https://github.com/yOyOeK1/oiyshTerminal/wiki/installing-09-cMqtt2Mysql) - service running in background creating a bridge from mqtt to mysql. Stores traffic from mqtt layer to database
* [yss](https://github.com/yOyOeK1/oiyshTerminal/blob/main/ySS_calibration/README.md) - servs web brawser interface for sites
* [otdm-tools](https://github.com/yOyOeK1/oiyshTerminal/blob/main/otdm-tools/DEBIAN/README.md) - do background work
* otdm family: [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [tools](./otdm-tools)   



## Communication channels and aggregations of data

There is no limits or restriction what communication channels you can use in this project. Supported and preferred protocols are mqtt / websocket. In the core of yss is [Node-RED](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-node-red-installer) which simplify adding new channels of communication. If you use [cMqtt2Mysql](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-cmqtt2mysql) you will have [data base](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-db-init) as a dependency installed so aggregation of data is automatic from mqtt layer to database. If you will use [yss](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-yss) you don't need to make any UI you can use [yss-multisvg](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-yss-multisvg) to make it with no codding if you want. 



## Hardware

### Required:

Android phone is your base here (especially if there is no RasberryPi corner in the shop next to you )
Phones are all around us. Easy thing to buy in nearest shop if you don't have an old one laying in the drawer already. 
It has a screen, build in GPS and UPS, WiFi, no cables no connectors no corrosion. (minimum :P) 
For boat specific needs it should be one with magnetometer (compass)

### Optional:

Depending on the functionalities you might need some jellybean parts e.g.

* esp family development board (esp8266, esp32, wemos, nodeMCU etc)
* relays
* cables 
* servos 
* sensors 
* resistors
* etc

Most of them are extremely cheap ( couple of $) or can be salvaged from things you already have. More details in particular use case descriptions.

***

### Some examples and videos of use cases

- on youtube https://www.youtube.com/results?search_query=oiyshTerminal
- on [SV Oiysh Channel](https://www.youtube.com/@svoiysh)

- - - - 

### Can help

Contact me or [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/B0B0DFYGS)

Wiki is a good place to [start...](https://github.com/yOyOeK1/oiyshTerminal/wiki)
