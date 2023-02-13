## Legend:

- [x] [info from deb package](#Automatic-information-from-otdm-nrf-ot-test-debcontrol)

 . - [Depenencies](otdm-nrf-ot-test#Depenencies)

- [otdm-nrf-ot-test](otdm-nrf-ot-test#otdm-nrf-ot-test)

 . - [Installation / uninstall](otdm-nrf-ot-test#Installation--uninstall)

 . - [CHANGELOG](otdm-nrf-ot-test#CHANGELOG)






## Automatic information from otdm-nrf-ot-test .deb/control

Package: otdm-nrf-ot-test

Version: 0.1.9

Section: base

Priority: optional

Architecture: all

Depends: otdm-tools, otdm-node-red-installer | otdm-node-red-installer-dummy

Maintainer: yoyoek@wp.pl

Description: Node-red flow for testing oiyshTerminal instance.

## Depenencies:
    
[otdm-tools](./otdm-tools)
[otdm-node-red-installer](./otdm-node-red-installer)
[otdm-node-red-installer-dummy](./otdm-node-red-installer-dummy)
\n\n---\n\n
# otdm-nrf-ot-test

Node-RED flow for testing oiyshTerminal status. It checks:

- mosquitto is running

- cMqtt2Myqsl is running

- data base helth

- Node-RED is running

- Rgafana is running 

- more is coming..

Node-RED Flow

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-nrf-ot-test/data/data/com.termux/files/home/.otdm/nrf-ot-test/flow.png)

## Installation / uninstall

This is handle by dpkg / otdm system. If you have it in flows it will tell you that. If you modify it it will not remove it.

---
        

## CHANGELOG

dpkg (0.1.0) unstable; urgency=low

  [ B.Ceglik ]
  * detects more states
  * ui layer test pagae
  * first version

  -- B.Ceglik <yoyoek@wp.pl  23-02-10

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [tools](./otdm-tools)  