## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdm-nrf-audio-onhost-debcontrol)

- [x] [Dependencies](#Dependencies)

- [otdm-nrf-audio-onhost](#otdm-nrf-audio-onhost)

 . - [Installation / uninstall](#Installation--uninstall)

 . - [CHANGELOG](#CHANGELOG)






## Automatic information from otdm-nrf-audio-onhost .deb/control

Package: otdm-nrf-audio-onhost

Version: 0.1.8

Section: base

Priority: optional

Architecture: all

Depends: termux-api | alsa-utils, otdm-tools, otdm-node-red-installer | otdm-node-red-installer-dummy

Maintainer: yoyoek@wp.pl

Description: Node-red flow for playing sound / mp3 on host device.

  !! Important step for termux! You need to install termux-api.apk !!

  It give you a "play audio on host" node. msg.mp3 - variable can be pass to it.

  It need to be full path of a mp3 file to play.

  .wav files are coming from alsa big thenks for there job!

## Dependencies:
    
termux-api
alsa-utils
[otdm-tools](./otdm-tools)
[otdm-node-red-installer](./otdm-node-red-installer)
[otdm-node-red-installer-dummy](./otdm-node-red-installer-dummy)


---


# otdm-nrf-audio-onhost

It will give you a link `play audio on host` to which you can send `msg.mp3` as a `String` path to .mp3 | .wav file.

It handle platform difference debian use mplayer (fast no farts on start), aplay

Termux termux-media-player



Flow in Node-RED

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-nrf-audio-onhost/data/data/com.termux/files/home/.otdm/nrf-audio-onhost/flow.png)

And link geting `msg.mp3`

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-nrf-audio-onhost/data/data/com.termux/files/home/.otdm/nrf-audio-onhost/link.png)

## Installation / uninstall

This is handle by dpkg / otdm system. If you have it in flows it will tell you that. If you modify it it will not remove it.

---
        

## CHANGELOG

dpkg (0.1.0) unstable; urgency=low

  [ B.Ceglik ]
  * first version

  -- B.Ceglik <yoyoek@wp.pl  23-02-12

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-btzoom](./otdm-grafana-btzoom)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-project-manager](./otdm-yss-project-manager)  [yss-packitso](./otdm-yss-packitso)  [yss-shareitso](./otdm-yss-shareitso)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot-v3-svg](./otdm-yss-autopilot-v3-svg)  [yss-remote-camera](./otdm-yss-remote-camera)  [yss-basic-sail](./otdm-yss-basic-sail)  [yss-iloo-nav](./otdm-yss-iloo-nav)  [yss-multisvg](./otdm-yss-multisvg)  [yss-music-sync](./otdm-yss-music-sync)  [yss-iloo-nav-3d](./otdm-yss-iloo-nav-3d)  [yss-3d-compass1](./otdm-yss-3d-compass1)  [yss-test-functions](./otdm-yss-test-functions)  [yss-test-three-js](./otdm-yss-test-three-js)  [yss-test-maedv](./otdm-yss-test-maedv)  [yss-test-mdynoform](./otdm-yss-test-mdynoform)  [yss-imagehistorye](./otdm-yss-imagehistorye)  [yss-test-functionse](./otdm-yss-test-functionse)  [yss-otdme](./otdm-yss-otdme)  [otdmp-nrf-http-api-plc](./otdmp-nrf-http-api-plc)  [tools](./otdm-tools)  