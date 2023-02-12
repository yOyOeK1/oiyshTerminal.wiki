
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
        

### Automatic information from  otdm-nrf-ot-test .deb/control

Package: otdm-nrf-ot-test

Version: 0.1.9

Section: base

Priority: optional

Architecture: all

Depends: otdm-tools, otdm-node-red-installer | otdm-node-red-installer-dummy

Maintainer: yoyoek@wp.pl

Description: Node-red flow for testing oiyshTerminal instance.

## CHANGELOG

dpkg (0.1.0) unstable; urgency=low

  [ B.Ceglik ]
  * detects more states
  * ui layer test pagae
  * first version

  -- B.Ceglik <yoyoek@wp.pl  23-02-10

---
## otdm family:
    
[otdm-cmqtt2mysql](./otdm-cmqtt2mysql)  [otdm-db-init](./otdm-db-init)  [otdm-db-init-dummy](./otdm-db-init-dummy)  [otdm-grafana-ds-MySql](./otdm-grafana-ds-MySql)  [otdm-installer-dummy](./otdm-installer-dummy)  [otdm-intranetrepo-debianish](./otdm-intranetrepo-debianish)  [otdm-intranetrepo-termux](./otdm-intranetrepo-termux)  [otdm-mqtt-installer](./otdm-mqtt-installer)  [otdm-mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [otdm-mrepo](./otdm-mrepo)  [otdm-termux-wake-lock](./otdm-termux-wake-lock)  [otdm-node-red-installer](./otdm-node-red-installer)  [otdm-node-red-installer-dummy](./otdm-node-red-installer-dummy)  [otdm-nrf-yss](./otdm-nrf-yss)  [otdm-nrf-ot-test](./otdm-nrf-ot-test)  [otdm-nrf-audio-onhost](./otdm-nrf-audio-onhost)  [otdm-nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [otdm-yss](./otdm-yss)  [otdm-tools](./otdm-tools)  