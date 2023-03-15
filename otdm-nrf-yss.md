## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdm-nrf-yss-debcontrol)

- [x] [Dependencies](#Dependencies)

- [otdm-nrf-yss](#otdm-nrf-yss)

 . - [Installation / uninstall](#Installation--uninstall)

 . - [CHANGELOG](#CHANGELOG)






## Automatic information from otdm-nrf-yss .deb/control

Package: otdm-nrf-yss

Version: 0.1.24

Section: base

Priority: optional

Architecture: all

Depends: otdm-tools, otdm-node-red-installer | otdm-node-red-installer-dummy

Maintainer: yoyoek@wp.pl

Description: Node-red flow for making yss possible.

## Dependencies:
    
[otdm-tools](./otdm-tools)
[otdm-node-red-installer](./otdm-node-red-installer)
[otdm-node-red-installer-dummy](./otdm-node-red-installer-dummy)


---


# otdm-nrf-yss

This one will install if it's not there a flow for yss back-end. It sets flow with:

http hosting, build index's for dynamic package handling, host webSocket at :1880/yss and :1880/yss_In for communication.

Node link `ws_yss_In` is for you if you want to extend functionality.

Node link  `ws_yss` is for you if you want to extend functionality.



Node-RED flow

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-nrf-yss/data/data/com.termux/files/home/.otdm/nrf-yss/flow.png)



## Installation / uninstall

This is handle by dpkg / otdm system. If you have it in flows it will tell you that. If you modify it it will not remove it.

---
        

## CHANGELOG

dpkg (0.1.18) unstable; urgency=low

  [ B.Ceglik ]
  * for hosting files now fix if requesting file.js?abc=13 as GET. Now can handle :).

  -- B.Ceglik <yoyoek@wp.pl  23-02-15


dpkg (0.1.0) unstable; urgency=low

  [ B.Ceglik ]
  * first version

  -- B.Ceglik <yoyoek@wp.pl  23-02-07

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-btzoom](./otdm-grafana-btzoom)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-project-manager](./otdm-yss-project-manager)  [yss-packitso](./otdm-yss-packitso)  [yss-shareitso](./otdm-yss-shareitso)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot-v3-svg](./otdm-yss-autopilot-v3-svg)  [yss-remote-camera](./otdm-yss-remote-camera)  [yss-basic-sail](./otdm-yss-basic-sail)  [yss-iloo-nav](./otdm-yss-iloo-nav)  [yss-multisvg](./otdm-yss-multisvg)  [yss-music-sync](./otdm-yss-music-sync)  [yss-iloo-nav-3d](./otdm-yss-iloo-nav-3d)  [yss-3d-compass1](./otdm-yss-3d-compass1)  [yss-test-functions](./otdm-yss-test-functions)  [yss-test-three-js](./otdm-yss-test-three-js)  [yss-test-maedv](./otdm-yss-test-maedv)  [yss-test-mdynoform](./otdm-yss-test-mdynoform)  [yss-imagehistorye](./otdm-yss-imagehistorye)  [yss-test-functionse](./otdm-yss-test-functionse)  [yss-otdme](./otdm-yss-otdme)  [otdmp-nrf-http-api-plc](./otdmp-nrf-http-api-plc)  [tools](./otdm-tools)  