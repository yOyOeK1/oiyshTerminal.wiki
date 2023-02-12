
Flow in Node-RED

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-nrf-audio-onhost/data/data/com.termux/files/home/.otdm/nrf-audio-onhost/flow.png)



## Installation / uninstall

This is handle by dpkg / otdm system. If you have it in flows it will tell you that. If you modify it it will not remove it.

---
        

### Automatic information from  otdm-nrf-audio-onhost .deb/control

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

## CHANGELOG

dpkg (0.1.0) unstable; urgency=low

  [ B.Ceglik ]
  * first version

  -- B.Ceglik <yoyoek@wp.pl  23-02-12

---
## otdm family:
    
[otdm-cmqtt2mysql](./otdm-cmqtt2mysql)  [otdm-db-init](./otdm-db-init)  [otdm-db-init-dummy](./otdm-db-init-dummy)  [otdm-grafana-ds-MySql](./otdm-grafana-ds-MySql)  [otdm-installer-dummy](./otdm-installer-dummy)  [otdm-intranetrepo-debianish](./otdm-intranetrepo-debianish)  [otdm-intranetrepo-termux](./otdm-intranetrepo-termux)  [otdm-mqtt-installer](./otdm-mqtt-installer)  [otdm-mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [otdm-mrepo](./otdm-mrepo)  [otdm-termux-wake-lock](./otdm-termux-wake-lock)  [otdm-node-red-installer](./otdm-node-red-installer)  [otdm-node-red-installer-dummy](./otdm-node-red-installer-dummy)  [otdm-nrf-yss](./otdm-nrf-yss)  [otdm-nrf-ot-test](./otdm-nrf-ot-test)  [otdm-nrf-audio-onhost](./otdm-nrf-audio-onhost)  [otdm-nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [otdm-yss](./otdm-yss)  [otdm-tools](./otdm-tools)  