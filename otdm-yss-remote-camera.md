## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdm-yss-remote-camera-debcontrol)

- [x] [Dependencies](#Dependencies)

 . - [otdm-yss-remote-camera](#otdm-yss-remote-camera)

 . - [status](#status)

 . - [screenshots](#screenshots)

 . - [notes](#notes)






## Automatic information from otdm-yss-remote-camera .deb/control

Package: otdm-yss-remote-camera

Version: 0.0.1

Section: base

Priority: optional

Architecture: all

Maintainer: Bartlomiej Ceglik <yoyoek@wp.pl>

Homepage: https://github.com/yOyOeK1/oiyshTerminal/tree/main/ySS_calibration/sites/remote-camera

Depends: otdm-yss

Description: To source camera from device on which you are at the yss site. So any phone / tablet / laptop can be a camera source for your oiyshTerminal instance



## Dependencies:
    
[otdm-yss](./otdm-yss)


---


## otdm-yss-remote-camera

   Is for having a way to source pictures from devices you have. So if you have something with web browser is able to enter yss site and have camera you can use it with this to source images to your system. 

Then it can be process by other mechanism: image recognition, alarm security, timelaps, ...

There is currently two ways how to use it.

**As master** - so you stay on page and manage or look ...

**As device client** - so you need to have your `device name` and then go to one of the links to change hosting to https This step is allowing us to source sensors data from visiting device. So if device client have yyyy magnetometer, it can be a compass source, if camera then digital eye on something (engine room, back yard fance,...), light sensor to know if .....

Client are **POST**ing there data to https local server running at :4443 port

It's store data as files in `./yss/sites/remote-camera/localHttps/*.base64`

Then request http to node-red api broadcasting new item over webSocket

So in three clicks you have a remote camera.

It use yss/libs and can do https to http bridging.

## status

in progress...

- [x] https server for hosting media sourcing web page

- [x] https POST receiver to process posting data

- [x] pushing info about new file to WebSocket 

- [x] clients identification

- [ ] source sensors from device
  
  - [x] camera
  
  - [ ] cameras
  
  - [ ] accelerometers
  
  - [ ] magnetometer
  
  - [ ] gyroscope
  
  - [ ] ambient light sensor
  
  - [ ] absolute orientation sensor (for scout actions)

- [ ] manager iterations cpu consumption

- [ ] others ...

## screenshots

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/remote-camera/ss_thumb.jpg) [watch on youtube...](https://www.youtube.com/watch?v=OmMZG9lFIm8)

## notes

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-btzoom](./otdm-grafana-btzoom)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-project-manager](./otdm-yss-project-manager)  [yss-packitso](./otdm-yss-packitso)  [yss-shareitso](./otdm-yss-shareitso)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot-v3-svg](./otdm-yss-autopilot-v3-svg)  [yss-remote-camera](./otdm-yss-remote-camera)  [yss-basic-sail](./otdm-yss-basic-sail)  [yss-iloo-nav](./otdm-yss-iloo-nav)  [yss-multisvg](./otdm-yss-multisvg)  [yss-music-sync](./otdm-yss-music-sync)  [yss-iloo-nav-3d](./otdm-yss-iloo-nav-3d)  [yss-3d-compass1](./otdm-yss-3d-compass1)  [yss-test-functions](./otdm-yss-test-functions)  [yss-test-three-js](./otdm-yss-test-three-js)  [yss-test-maedv](./otdm-yss-test-maedv)  [yss-test-mdynoform](./otdm-yss-test-mdynoform)  [yss-imagehistorye](./otdm-yss-imagehistorye)  [yss-test-functionse](./otdm-yss-test-functionse)  [yss-otdme](./otdm-yss-otdme)  [otdmp-nrf-http-api-plc](./otdmp-nrf-http-api-plc)  [tools](./otdm-tools)  