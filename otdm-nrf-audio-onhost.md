## Legend:

- [x] [info from deb package](#Automatic-information-from-otdm-nrf-audio-onhost-debcontrol)

 . - [Depenencies](otdm-nrf-audio-onhost#Depenencies)

- [otdm-nrf-audio-onhost](otdm-nrf-audio-onhost#otdm-nrf-audio-onhost)

 . - [Installation / uninstall](otdm-nrf-audio-onhost#Installation--uninstall)

 . - [CHANGELOG](otdm-nrf-audio-onhost#CHANGELOG)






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

## Depenencies:
    
termux-api
alsa-utils
[otdm-tools](./otdm-tools)
[otdm-node-red-installer](./otdm-node-red-installer)
[otdm-node-red-installer-dummy](./otdm-node-red-installer-dummy)
\n\n---\n\n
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


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [tools](./otdm-tools)  