## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdm-cmqtt2mysql-debcontrol)

- [x] [Dependencies](#Dependencies)

- [otdm-cmqtt2mysql](#otdm-cmqtt2mysql)

 . - [CHANGELOG](#CHANGELOG)






## Automatic information from otdm-cmqtt2mysql .deb/control

Package:otdm-cmqtt2mysql

Version: 0.1.50

Section: otdm

Priority: optional

Architecture: all

#Depends: jq, otdm-installer (>=0.1) | otdm-installer-dummy

#Recommends: jq, python (>=3.0) | python3

Depends: otdm-db-init | otdm-db-init-dummy, libmysqlclient-dev, libmosquitto-dev

Maintainer: Bartlomiej Ceglik <yoyoek@wp.pl>

Tag: oiyshTerminal, otdm, mysql, mqtt

Homepage: https://github.com/yOyOeK1/oiyshTerminal/otdm-cmqtt2mysql

Description: Connection app to connect data from mqtt 2 mysql.

## Dependencies:
    
#Depends:
jq
[otdm-installer](./otdm-installer)
(>=0.1)
[otdm-installer-dummy](./otdm-installer-dummy)
[otdm-db-init](./otdm-db-init)
[otdm-db-init-dummy](./otdm-db-init-dummy)
libmysqlclient-dev
libmosquitto-dev


---


# otdm-cmqtt2mysql

A bridge from mqtt to mysql for storing. Implemented in C it's fast. Have option to drop topics. Buffer query to db to reduce traffic. So If you have a mqtt broker and you want to refer to data in the past or use it in grafana you need this.







---
        

## CHANGELOG



dpkg (0.1.1) unstable; urgency=low

  [ B.Ceglik ]
  *  first .deb version release...
    [] ubuntu
    [] termux

  -- B.Ceglik <yoyoek@wp.pl  23-02-01

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot_v3_svg](./otdm-yss-autopilot_v3_svg)  [yss-multiSVG](./otdm-yss-multiSVG)  [yss-basic_sail](./otdm-yss-basic_sail)  [yss-iloo_nav](./otdm-yss-iloo_nav)  [yss-music_sync](./otdm-yss-music_sync)  [yss-iloo_nav_3d](./otdm-yss-iloo_nav_3d)  [yss-3d_compass1](./otdm-yss-3d_compass1)  [yss-test_Three.js](./otdm-yss-test_Three.js)  [yss-test_functions](./otdm-yss-test_functions)  [yss-imageHistoryE](./otdm-yss-imageHistoryE)  [yss-test_functionsE](./otdm-yss-test_functionsE)  [yss-otdmE](./otdm-yss-otdmE)  [tools](./otdm-tools)  